---
name: sts-threat-resource
description: How ThreatResource.java (src/main/java/net/whydah/sts/threat) ingests threat signals, the HIGH-severity-only alarm gate, the static-field race between concurrent signal posts, and why its knowledge.yaml depends_on points the wrong way. Use when adding or debugging threat-signal detection/alarming, wiring a new caller to POST /threat/{applicationtokenid}/signal, or reasoning about DEFCON propagation into UserToken.
---

# ThreatResource: signal intake and alarm gate

Single file, single class: `src/main/java/net/whydah/sts/threat/ThreatResource.java` (106
lines). No tests exist for it anywhere in the repo. It is the entire `threat-detection`
knowledge.yaml unit — there is nothing else in this package.

## The endpoint

```
POST /tokenservice/threat/{applicationtokenid}/signal
Content-Type: application/x-www-form-urlencoded
Body: signal=<url-encoded JSON ThreatSignal>
```

(`/tokenservice` is `ServiceStarter.CONTEXTPATH`.) Registered in `ServiceStarter.java` via
`.register(new ThreatResource())`. The body is a *form field* containing a JSON string, not a
JSON request body — `@Consumes(MediaType.APPLICATION_FORM_URLENCODED)` +
`@FormParam("signal")`, not `@Consumes(APPLICATION_JSON)`.

`ThreatSignal` (`net.whydah.sso.whydah.ThreatSignal`, from Whydah-TypeLib) has five fields,
JSON keys in parens: `source`, `signalEmitter` (`signal-emitter`), `instant`, `signalSeverity`
(`signal-severity`, one of `LOW`/`MEDIUM`/`HIGH`, default `LOW`), `text`.

## A real bug in the emitter-enrichment branch

```java
receivedSignal = mapper.readValue(jsonSignal, ThreatSignal.class);
if (receivedSignal.getSignalEmitter() != null || receivedSignal.getSignalEmitter().length() < 5) {
    ...
}
```

That's `||`, not `&&`. If the posted signal has no `signal-emitter` (null), the first operand
is `false` and Java evaluates the second: `null.length()` → `NullPointerException`. That NPE
is swallowed by the outer `catch (Exception e)`, which **discards the parsed signal entirely**
and rebuilds a fresh `ThreatSignal` with `text = jsonSignal` (the raw unparsed string) plus an
emitter looked up from `applicationtokenid`. So any caller that omits `signal-emitter` silently
loses its `severity`, `source` and `instant` fields and ends up in the fallback path instead of
the enrichment path — worth checking first if a signal you expected to carry `HIGH` severity
through to Slack isn't alarming.

Either way, line 58 always runs after the try/catch and re-prefixes whatever emitter ended up
set: `receivedSignal.setSignalEmitter(applicationtokenid + " - " + receivedSignal.getSignalEmitter())`.

## Shared mutable state — a real race, not a style nit

`receivedSignal` is a **static instance field** of `ThreatResource`, not a local variable:

```java
private static ThreatSignal receivedSignal;
```

`logSignal()` assigns it, then hands an anonymous `Runnable` to a brand-new
`Executors.newCachedThreadPool()` (one new unbounded pool **per request**, never shut down —
also worth flagging if this path is ever put under load). The `Runnable` closes over the
*field*, not a captured local. Two concurrent POSTs to `/threat/*/signal` can interleave: request
A sets `receivedSignal`, request B overwrites it before A's async task runs, and A's task then
alarms on B's signal (or vice versa). If you're debugging a Slack alarm that doesn't match the
POST you sent, or want to fix this properly, the fix is to capture the parsed signal into a
`final` local and pass that into the `Runnable` instead of reading the shared field.

## The alarm gate — what actually triggers detection

Inside the async task, only one condition fires anything:

```java
if (receivedSignal.getSignalSeverity().equalsIgnoreCase("HIGH") && !isInvalidPIN(receivedSignal)) {
    HealthResource.addThreatSignal(receivedSignal);
    SlackNotificationFacade.sendAlarm("Threat received:" + signalJson);
}
```

- **LOW and MEDIUM severities are silently dropped** — not stored, not alarmed. To make a
  non-HIGH signal actionable, this condition is what you extend.
- `isInvalidPIN` suppresses two specific `text` prefixes even at HIGH severity:
  `"Pin verification failed"` and `"Registration failed. Illegal form data"`. These read like
  deliberately-muted noisy/expected signals (routine PIN mistypes) rather than real threats —
  if you're adding a new suppression rule, add another `startsWith` branch here; if you're
  trying to make PIN-failure brute-forcing detectable again, this is the method standing in
  the way.
- On a pass: `HealthResource.addThreatSignal(signal)` feeds `AsyncHealthService`'s Hazelcast
  ring buffer (surfaced in health JSON as `ThreatSignalRingbufferSize`), and
  `SlackNotificationFacade.sendAlarm(...)` (`com.exoreaction:slack-notification-library`, pom
  property `exoreaction-slack-notification-library.version`) posts to Slack. A
  `JsonProcessingException` from the pretty-printer is caught and only `printStackTrace()`'d —
  it never reaches the logger, so a serialization failure here is invisible in normal logs.

## DEFCON: set but never read back into detection

`ThreatResource` also owns a static `defconvalue` (default `DEFCON.DEFCON5` — the "all clear"
level in the `net.whydah.sso.whydah.DEFCON` enum, `DEFCON1`..`DEFCON5`), exposed as
`getDEFCON()`/`setDEFCON(String)` (validated against the enum via `isInEnum`).

- **`setDEFCON` has no caller anywhere in `src/main`.** Nothing in this repo ever raises the
  DEFCON level — not even the HIGH-severity alarm path above. It's reachable only by calling
  the static method directly (e.g. from a test, or a future caller you add); there is no REST
  endpoint on `ThreatResource` to set it externally today.
- `getDEFCON()` **is** read widely: `AsyncHealthService.updateHealth()` publishes it into the
  health JSON (`"DEFCON"` field), and it's stamped onto every issued `UserToken` via
  `userToken.setDefcon(ThreatResource.getDEFCON())` in `CommandVerifyUserCredential`,
  `CommandCreatePinUser`, `CommandCreateFBUser`, `UserTokenResource` (4 call sites) and
  `AuthenticatedUserTokenRepository`.

So today DEFCON is a one-way read-mostly flag frozen at DEFCON5 — wiring the HIGH-severity
alarm path to actually call `setDEFCON` would be the natural place to close that loop.

## The knowledge.yaml depends_on is backwards from the code

`knowledge.yaml` declares:

```yaml
- id: threat-detection
  path: src/main/java/net/whydah/sts/threat
  depends_on: [user-authentication]
relationships:
- from: threat-detection
  to: user-authentication
  type: depends_on
```

But `ThreatResource.java`'s only internal imports are `AuthenticatedApplicationTokenRepository`
(the `application-management` unit) and `HealthResource` (the `health` unit) — **it imports
nothing from `user-authentication`** (`src/main/java/net/whydah/sts/user`).

The real compile-time dependency runs the other way: `user-authentication`'s own classes
(`CommandVerifyUserCredential.java:45`, `CommandCreatePinUser.java:48`,
`CommandCreateFBUser.java:45`, `UserTokenResource.java:1290/1733/1847/1864`,
`AuthenticatedUserTokenRepository.java:289` — all under the `user-authentication` path) `import
net.whydah.sts.threat.ThreatResource` and call `ThreatResource.getDEFCON()`.

If you're navigating by the manifest, don't trust the arrow direction here: it's
`user-authentication → threat-detection`, not the reverse as declared. The manifest is also
missing the (real) edges `threat-detection → application-management` and `threat-detection →
health`.
