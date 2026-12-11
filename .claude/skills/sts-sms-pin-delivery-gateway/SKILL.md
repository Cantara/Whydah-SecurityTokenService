---
name: sts-sms-pin-delivery-gateway
description: Covers the outbound SMS send path in `net.whydah.sts.smsgw` — SMSGatewayCommandFactory/SMSGatewayConfig provider switching (Puzzel vs Target365), the Target365 delivery-report (DLR) webhook and its Hazelcast-backed SMSDeliveryMonitor. Use this when touching PIN/security-alert SMS sending, adding/debugging a SMS gateway provider, changing Target365 tags or sender config, or investigating missing/duplicate Slack alerts about SMS delivery failures.
---

# STS SMS / PIN delivery gateway (Target365 + Puzzel)

Package: `src/main/java/net/whydah/sts/smsgw/`. This is the subsystem that actually puts a PIN
or security-alert SMS on the wire and processes the async delivery report. It sits below
`UserTokenResource`, `ActivePinRepository` and `DelayedSendSMSTask`, which all call into it but
never touch provider details directly.

## Send path

`SMSGatewayCommandFactory` is a lazy singleton (`getInstance()`, double-checked lock) that
builds its `SMSGatewayConfig` **once** from `AppConfig` at first use. Changing `smsgw.*`
properties at runtime has no effect until the JVM restarts — there's no reload hook.

`createSendSMSCommand(phone, message[, tag])` switches on
`smsgw.active.provider` (case-insensitive: `puzzel` | `target365` | `strex`, where `strex` is
just an alias for the Target365 branch) and wraps either a `CommandSendSMSToUser` (Puzzel) or
`CommandSendSMSToUserTarget365` (Target365) from the Whydah-Admin-SDK in the inner
`SMSGatewayCommand` wrapper, whose `execute()` does an `instanceof` dispatch — if a third
provider is ever added, both this switch *and* that `instanceof` chain need a new branch or
`execute()` throws `IllegalStateException`.

**Tag gotcha**: the 3-arg overload takes a `tag` used only for Target365 (`"sso"` vs
`"pincode"` etc., falls back to `smsgw.target365.tag`, default `"sso"` — see
`SMSGatewayConfig.getTarget365DefaultTag()`). Almost every caller in `UserTokenResource`
(`sendSMSPin`, the admin-reset branch, `sendSMSMessage`) uses the **2-arg** overload, so every
PIN sent through those paths is tagged `"sso"` in Target365, not `"pincode"`, even though the
factory javadoc calls out `"pincode"` as an example. Only `DelayedSendSMSTask` and
`ActivePinRepository.sendNorwegianSecurityAlert(...)` pass tags explicitly (the latter via the
2-arg call too, so it's also `"sso"`). If you need per-message-type Target365 tagging for
reporting/billing in Target365's dashboard, the call sites — not the factory — need to pass it.

For Target365, `createTarget365Command` also auto-builds:
- `dlrUrl = AppConfig.getProperty("myuri") + "sms/dlr"` — the DLR webhook URL registered with
  every outbound message (see below); if `myuri` is wrong/missing in a given environment's
  properties file, DLRs silently have nowhere to land (Target365 still accepts the send).
- `correlationId = UUID.randomUUID().toString()` — fresh per send, not reused across retries.

Per-provider config keys live in `SMSGatewayConfig` (`smsgw.puzzel.*`, `smsgw.target365.*`);
`validateConfiguration()` only `log.error`/`log.warn`s on missing values at construction time —
a blank API key does **not** fail fast, it fails on the first real send.

Real PROD values (`src/main/resources/securitytokenservice.PROD.properties`, line ~54-61):
```
smsgw.target365.serviceurl=https://shared.target365.io
smsgw.target365.sender=1881
smsgw.target365.tag=sso
smsgw.active.provider=target365
```
Puzzel config (`smsgw.puzzel.*`) is still present and fully wired as an alternative — it's not
dead code, just not the active provider in PROD today.

**Phone normalization lives in the SDK, not here**: `CommandSendSMSToUserTarget365` (in
`Whydah-Admin-SDK`, `net.whydah.sso.commands.adminapi.user`) silently rewrites 8-digit numbers
to `+47xxxxxxxx` and bare `47xxxxxxxxx` to `+47xxxxxxxxx` before sending. Any other
international number without a leading `+` just gets a `+` prepended, which is wrong for
e.g. a `0047...` input — look there, not in `SMSGatewayConfig`, if a non-Norwegian recipient's
number ends up mangled.

## DLR (delivery report) webhook path

`Target365DLRResource` (`@Path("/sms/dlr")`, plain Jersey resource, no auth/signature check on
the inbound POST — Target365 just needs to be able to reach `myuri + "sms/dlr"`) parses the
JSON body into `Target365DeliveryReport` by hand with `net.minidev.json` (not Jackson, despite
`Target365DeliveryReport`'s fields being `@JsonProperty`-annotated — those annotations are
currently decorative for this inbound path; only used if something serializes the POJO with
Jackson elsewhere). `delivered`/`billed`/`smscMessageParts`/`price` are parsed with
`getAsString(...)` + manual `Boolean.parseBoolean`/`Integer.parseInt`, so a genuinely malformed
or missing numeric field throws and the whole `receiveDLR` falls into the generic
catch-and-500, which Target365 will presumably retry.

The handler is wired via Guice in `AppBinder`: `bind(Target365DLRHandler.class).to(LoggingDLRHandler.class)`.
`Target365DLRResource`'s no-arg constructor also defaults to `new LoggingDLRHandler()` directly
— so there are two separate code paths that can end up constructing the handler depending on
whether the resource is instantiated by Guice/Jersey injection or built manually (e.g. in a
test); both currently resolve to the same class, but they aren't the same object graph.

**Phone-number key mismatch between the sync and async paths**: on a synchronous send,
callers do `ActivePinRepository.setDLR(cellNo, response)` using the *raw* phone number as
originally submitted by the client app (see `UserTokenResource.sendSMSMessage`,
`DelayedSendSMSTask`). On the async DLR path, `LoggingDLRHandler.onDeliverySuccess` instead
calls `ActivePinRepository.setDLR(deliveryReport.getRecipientWithoutCountryCode(), ...)` —
`Target365DeliveryReport.getRecipientWithoutCountryCode()` strips a `+47`/`+46`/`+45` prefix
(only those three). If the original caller's `cellNo` wasn't already in that bare-national-number
form (e.g. it was submitted with a `+` or a different country code), the two code paths write
`setDLR` under *different* keys for the same conversation and you'll see the sync "OK" but never
the async confirmation (or vice versa) when debugging a "DLR never arrived" report.

## SMSDeliveryMonitor (Hazelcast + Slack aggregation)

Started once from `ServiceStarter` via
`LoggingDLRHandler.initializeMonitor(AuthenticatedUserTokenRepository.getHazelcastInstance(), gridPrefix)`
— reuses the STS's existing Hazelcast instance, doesn't spin up its own. Four distributed
`IMap`s, all under `<gridPrefix>sms_delivery_*`:
- `success_count` (TTL 24h) — single counter key, reset to 0 after each report cycle.
- `failures` (TTL 1h, max 10k/node) — individual `FailedDelivery` records, cleared after report.
- `failure_count_by_phone` (TTL 24h, max 10k/node) — rolling per-phone failure count.
- `persistent_alert_sent` (TTL 24h) — dedup key so the same phone doesn't re-trigger a Slack
  warning more than once per 24h window.

Only the node with `sms.monitor.notifications.enabled=true` runs the periodic report loop
(`sms.monitor.interval.minutes`, default 5); every other node is a "data node" that still writes
into the shared maps but never calls Slack. When chasing "why didn't we get a Slack alert",
confirm this flag on the node that's actually handling DLR traffic, not just that Hazelcast is
up.

`checkAndAlertPersistentFailure` fires once a phone hits `sms.monitor.persistent.failure.threshold`
(default 3) failures in the rolling 24h window, then self-dedups via `persistentFailureAlertSentMap`.
Separately, `reportPersistentOffenders()` keeps a **JVM-local** field
(`lastReportedOffenderSet`, explicitly *not* Hazelcast-backed per its own comment) of the last
reported offender set and only re-alerts when that set actually changes — so a restart of the
reporting node resets this and can re-fire a summary alert for offenders that were already
reported before restart.

Two things worth knowing before you trust the Slack output:
- `LoggingDLRHandler.onDeliveryFailure` has a special-case filter: if
  `detailedStatusCode` contains `"UNKNOWNSUBSCRIBER"` (case-insensitive), the failure is
  **not** recorded into the monitor at all (`//some extra filter`). Genuinely bad/unreachable
  numbers never count toward the persistent-failure threshold or show up in failure reports.
- `SMSDeliveryMonitor.maskPhoneNumber(...)` is currently a no-op that returns the phone number
  unmasked — the masking logic is commented out with a `//TODO: no, we need to troubleshoot and
  assist the one who has trouble in receiving the pin`. Full phone numbers go to Slack in both
  success and failure reports today; don't assume they're redacted.

## Where this plugs into the rest of STS

Callers (all via `SMSGatewayCommandFactory.getInstance()`, never constructing
`SMSGatewayConfig`/commands directly): `UserTokenResource` (`sendSMSPin`, `sendSMSMessage`, the
admin PIN-reset branch), `ActivePinRepository.sendNorwegianSecurityAlert` (fires once PIN usage
count hits `SECURITY_ALERT_THRESHOLD`, message template from `pin-security-warning-format`), and
`DelayedSendSMSTask` (a plain `java.util.Timer`-scheduled, one-shot delayed send — not part of
the Hazelcast/monitor story at all, it's a standalone retry-later mechanism).
