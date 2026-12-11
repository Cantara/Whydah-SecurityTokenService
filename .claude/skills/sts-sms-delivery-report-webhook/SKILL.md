---
name: sts-sms-delivery-report-webhook
description: Covers the inbound Target365 SMS delivery-report (DLR) webhook — Target365DLRResource, Target365DLRHandler/LoggingDLRHandler, and SMSDeliveryMonitor's Hazelcast-backed success/failure tracking and Slack reporting. Use this when debugging "did the PIN SMS actually arrive at the phone" (as opposed to why sending failed), when Slack is alarming/warning about SMS delivery failures or persistent offenders, or when changing anything under src/main/java/net/whydah/sts/smsgw/.
---

# STS SMS Delivery-Report (DLR) Webhook

Target365 calls back into STS to report whether a previously-sent SMS (PIN code) was
actually delivered. This is a **separate failure surface from the outbound send path**:
sending can succeed (Target365 accepted the message) while the phone never gets it —
that failure only shows up here, asynchronously, sometimes minutes later.

## Wiring (verified in `ServiceStarter.java`)

- `.register(new Target365DLRResource())` — registers the webhook as a Jersey resource.
- `LoggingDLRHandler.initializeMonitor(AuthenticatedUserTokenRepository.getHazelcastInstance(), AuthenticatedUserTokenRepository.getGridPrefix())` —
  called once at startup, right after `AuthenticatedUserTokenRepository.initializeDistributedMap()`.
  `SMSDeliveryMonitor` deliberately reuses the **token-serving** Hazelcast instance/grid
  prefix, not a dedicated one.
- **Gotcha:** `ServiceStarter.stop()` only calls `AuthenticatedUserTokenRepository.shutdownMonitor()`.
  It never calls `LoggingDLRHandler.shutdownMonitor()`. `SMSDeliveryMonitor`'s scheduler
  (and its "send final report on stop" logic in `SMSDeliveryMonitor.stop()`) is dead code
  on the shutdown path — on a graceful restart you lose whatever pending-report data
  hadn't yet hit its scheduled interval, with no flush.

## Request path: `Target365DLRResource` (`POST /sms/dlr`)

`receiveDLR(String jsonPayload)` parses with `JSONParser(JSONParser.MODE_PERMISSIVE)`,
hand-maps fields into a `Target365DeliveryReport`, then calls
`dlrHandler.handleDeliveryReport(dlr)`. The whole body is one big try/catch: any
exception (bad JSON, `NumberFormatException` from `Integer.parseInt`/`Double.parseDouble`
on `smscMessageParts`/`price`, etc.) returns HTTP 500 with the exception message in the
body — there's no 4xx path for a malformed payload, and Target365's retry behavior on a
500 isn't handled here. `delivered`/`billed` are parsed via `Boolean.parseBoolean` on
whatever string is present, not a strict boolean check.

`Target365DLRResource` has a second constructor, `Target365DLRResource(Target365DLRHandler)`,
used only for tests/alternate wiring — production always goes through the no-arg
constructor, which hardcodes `new LoggingDLRHandler()`. `AppBinder` separately binds
`Target365DLRHandler.class` to `LoggingDLRHandler.class` for injection elsewhere, but the
resource itself does **not** use that binding — it constructs its own instance directly.

## `Target365DeliveryReport`

- `isSuccessful()` is simply `delivered != null && delivered` — a report with `delivered`
  omitted/null is treated as a failure, not "unknown".
- `getRecipientWithoutCountryCode()` only strips `47`/`46`/`45` (Norway/Sweden/Denmark)
  prefixes (and only if the remaining number is ≥10 digits after stripping the `+`). Any
  other country code passes through unchanged. This is what keys the lookup into
  `ActivePinRepository`.

## `LoggingDLRHandler`

- `onDeliverySuccess`: logs, then `ActivePinRepository.setDLR(deliveryReport.getRecipientWithoutCountryCode(), deliveryReport.toString())`.
  **Gotcha:** `ActivePinRepository.setDLR()` writes into the *same* `smsResponseLogMap`
  that `setPin(phoneNr, pin, smsResponse)` populates with the outbound gateway's send
  response. So once a DLR arrives for a phone, the original "what did Target365 say when
  we sent the PIN" log entry for that phone is overwritten by the DLR string — you can't
  recover both from that map once a DLR lands.
- `onDeliveryFailure`: logs at `error`, then filters before recording:
  ```java
  boolean isUnkownPhoneNumber = deliveryReport.getDetailedStatusCode().toUpperCase().contains("UNKNOWNSUBSCRIBER");
  if (!isUnkownPhoneNumber) {
      monitor.recordFailure(deliveryReport);
  }
  ```
  `UNKNOWNSUBSCRIBER` failures (bad/nonexistent phone numbers — the common case of a user
  mistyping their number) are still logged at `error` level in the handler but are
  excluded from `SMSDeliveryMonitor`'s counters, so they never contribute to the
  persistent-offender threshold or the periodic Slack report. If a new "junk number"
  detailed status code shows up from Target365 that should get the same treatment, this
  is the only place that decides it — `getDetailedStatusCode()` can itself be `null` from
  a permissive-mode parse, which would NPE on `.toUpperCase()` here before the filter
  even runs.
- `initializeMonitor()` is guarded by `if (monitor == null)` — safe against double-init,
  but it's a `static` field shared across all `LoggingDLRHandler` instances, so there is
  exactly one `SMSDeliveryMonitor` per JVM regardless of how many handler instances exist.

## `SMSDeliveryMonitor`: single-reporting-node model

Every STS node tracks success/failure counts in shared Hazelcast maps
(`sms_delivery_success_count`, `_failures`, `_failure_count_by_phone`,
`_persistent_alert_sent`, all prefixed with the cluster's `gridPrefix`), but **only one
node should actually post to Slack** — controlled by `sms.monitor.notifications.enabled`.

- This property is set (`false`) **only in `securitytokenservice.DEV.properties`**, with
  the comment `ON MASTER NODE SET sms.monitor.notifications.enabled=true` right above it.
  It is absent from `TEST`/`TEST_LOCALHOST`/`PROD` properties files, so the default
  (`false`, from `getBooleanProperty`'s fallback) applies everywhere unless an operator
  manually sets it `true` on exactly one PROD node. Get this wrong (0 nodes, or >1 node)
  and you either get silent accumulation with no Slack report ever firing, or duplicate
  reports from more than one "reporting" node — there's no cluster-level election, it's
  pure static config per node.
- `reportIntervalMinutes` (`sms.monitor.interval.minutes`, default 5) only matters on the
  reporting node; data nodes just write into the shared maps.
- `persistentFailureThreshold` (`sms.monitor.persistent.failure.threshold`, default 3)
  drives both the per-phone immediate alert (`checkAndAlertPersistentFailure`, 24h cooldown
  via `persistentFailureAlertSentMap.putIfAbsent`) and the periodic offender-set summary
  (`reportPersistentOffenders`).

## The `b371465d` fix: alarms → warnings

Before `b371465d`, `checkAndAlertPersistentFailure()`, `reportFailures()`, and
`reportPersistentOffenders()` all called `SlackNotificationFacade.sendAlarm(...)`. SMS
delivery failures are dominated by users mistyping/using an unreachable phone number
(illegal PINs context) rather than a service outage, so paging-level alarms there were
alert fatigue. The fix changed all three call sites to `SlackNotificationFacade.sendWarning(...)`.
Note what it did **not** touch:
- `reportSuccesses()` still uses `SlackNotificationFacade.sendToChannel("info", message, context, true)` — unaffected, never was an alarm.
- The `log.error(...)` call in `LoggingDLRHandler.onDeliveryFailure()` for every single
  failed delivery is still `error` level in the application log — only the aggregated
  Slack-facing severity changed, not the per-event local logging.

## Dedup mechanics (two independent layers, don't conflate them)

1. **Per-phone immediate alert**: `persistentFailureAlertSentMap.putIfAbsent(phone, ...)`
   with a 24h TTL — fires once per phone per 24h window regardless of how the offender-set
   summary behaves.
2. **Periodic offender-set summary**: compares a canonical sorted CSV of currently-offending
   phones (`currentSet`) against `lastReportedOffenderSet`, a **plain JVM field, not
   Hazelcast** (comment in code explains this is intentional — immune to map TTL/eviction).
   Only fires when the set actually changes (phone added or recovered).

Because `lastReportedOffenderSet` is JVM-local while `persistentFailureAlertSentMap` lives
in Hazelcast, a restart of the reporting node resets `lastReportedOffenderSet` to `null`
but leaves the Hazelcast-backed per-phone map intact (if other cluster members hold it) —
so a restart can cause one extra "same offenders again" summary post even though nothing
changed, the inverse of the bug this field was added to prevent.

## Privacy note: masking is currently disabled

`maskPhoneNumber()` in `SMSDeliveryMonitor` has its real masking logic commented out; the
live code just does `return phoneNumber;` with a `//TODO: no, we need to troubleshoot and
assist the one who has trouble in receiving the pin` comment. `reportFailures()` still
calls this method expecting masked output — today it sends full, unmasked phone numbers
to Slack in the failure-detail report.

## Test coverage

No test files exist for `Target365DLRResource`, `Target365DLRHandler`, `LoggingDLRHandler`,
or `SMSDeliveryMonitor` (checked `src/test/java` — none found). Changes here ship without
a regression net.
