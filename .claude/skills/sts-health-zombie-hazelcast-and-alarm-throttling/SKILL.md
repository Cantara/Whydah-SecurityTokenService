---
name: sts-health-zombie-hazelcast-and-alarm-throttling
description: Explains the zombie-Hazelcast liveness check added to AsyncHealthService/HealthResource and the per-exception-signature Slack throttle in GenericExceptionMapper (commit 098e7d0c). Use this when STS /health is returning 200 while the service can't actually serve tokens, when adding a new liveness signal to health, or when Slack is being spammed with repeated identical exceptions and you need to extend or debug the throttle.
---

# STS Health: Zombie Hazelcast Detection & Alarm Throttling

## The failure mode this fixes

PROD, 2026-08: the embedded token-serving Hazelcast instance went `NOT_ACTIVE` under
GC/OOM pressure. The JVM stayed alive, `/health` kept returning `200 OK`, and every
request to a token endpoint threw `HazelcastInstanceNotActiveException`, each one
spamming a fresh Slack alarm. Nothing auto-recovered because no monitor saw a failure.
Fixed in commit `098e7d0c` across three files — this skill is about *that* mechanism,
not general health-check or Hazelcast-config material (see `whydah-sts-development`
for the broader domain model).

## Liveness check: `AsyncHealthService.getHealthJson()`

`src/main/java/net/whydah/sts/health/AsyncHealthService.java`, inside `getHealthJson()`
(right before the final `now`/`health-compute-time-ms` fields are written):

```java
try {
    HazelcastInstance tokenInstance = AuthenticatedUserTokenRepository.getHazelcastInstance();
    if (tokenInstance == null || !tokenInstance.getLifecycleService().isRunning()) {
        health.put("Status", "FAIL");
        health.put("errorMessage", "token-serving Hazelcast instance is not active");
    }
} catch (Throwable t) {
    health.put("Status", "FAIL");
    health.put("errorMessage", "Hazelcast liveness check failed: " + t.getMessage());
}
```

**Which Hazelcast instance matters here.** This JVM has (at least) two separate
`HazelcastInstance`s:
- `AuthenticatedUserTokenRepository`'s own instance, created in its static initializer
  (`AuthenticatedUserTokenRepository.java`), backing `activeusertokensmap`,
  `active_username_usertokenids_map`, `lastSeenMap` — this is the one that actually
  serves tokens.
- `AsyncHealthService.run()` creates its *own*, separate `HazelcastInstance` purely to
  back the `threatSignalRingbuffer` it reads for DEFCON/threat-signal reporting.

The liveness check deliberately calls `AuthenticatedUserTokenRepository.getHazelcastInstance()`
— the token-serving one — not `AsyncHealthService`'s own ringbuffer instance. If you ever
refactor which instance health inspects, keep checking the token-serving one; checking
the ringbuffer instance would tell you nothing about whether tokens can actually be
issued/validated.

**Why the existing field-update machinery couldn't catch this on its own.** Every other
health field goes through `updateField(ObjectNode, String, Supplier<Object>)`, which
wraps the supplier call in a try/catch and just logs+skips the field on failure:

```java
private boolean updateField(ObjectNode health, String key, Supplier<Object> valueConsumer) {
    Object value = null;
    try {
        value = valueConsumer.get();
    } catch (Throwable t) {
        log.warn("Ignoring health field, error while attempting to compute field: '%s'".formatted(key), t);
        ...
```

So when Hazelcast went `NOT_ACTIVE`, calls like
`AuthenticatedUserTokenRepository::getNoOfClusterMembers` just logged a warning and
silently dropped that one field — `Status` itself, set unconditionally to `"OK"` a few
lines earlier in `updateHealth()`, was never touched. That's the actual bug: liveness
needed an explicit, dedicated check rather than relying on a field supplier failing.

**Don't confuse this with the staleness check right above it in the same method** — the
`lastSuccessfulUpdateEpochMs` / `3 * updateInterval` block catches a *stuck updater
thread* (a different, older failure mode). Both blocks can set `Status=FAIL`; whichever
one runs later (staleness, then Hazelcast) wins the `errorMessage` text if both trip at
once — `Status` stays `FAIL` either way, but don't assume the message always tells you
which cause fired first.

## HTTP status: `HealthResource.isHealthy()`

`src/main/java/net/whydah/sts/health/HealthResource.java`. Previously `isHealthy()`
always returned `Response.ok(...)` even when the JSON body said `Status: FAIL` — a
monitor polling `/health` had no way to tell. Now:

```java
if (isHealthFail(healthJson)) {
    log.warn("Health reported FAIL - returning 503. health: {}", healthJson);
    return Response.status(Response.Status.SERVICE_UNAVAILABLE).entity(healthJson).build();
}
return Response.ok(healthJson).build();
```

`isHealthFail(String healthJson)` is a `static` (package-visible, not `private`) helper
that re-parses the JSON string and reads the `"Status"` field — it does not share the
live `ObjectNode`, it works off the serialized text `getHealthJson()` already produced.
On a parse failure it deliberately returns `false` (stays 200) rather than flapping to
503: the comment in code is explicit that a *genuinely* dead instance should instead
surface through the outer `catch (Throwable t)` in `isHealthy()`, which returns
`Response.serverError()` (500) directly — note that path does **not** go through
`GenericExceptionMapper`, because `HealthResource` catches `Throwable` itself and never
rethrows.

## Slack alarm throttle: `GenericExceptionMapper`

`src/main/java/net/whydah/sts/errorhandling/GenericExceptionMapper.java` is the JAX-RS
`@Provider ExceptionMapper<Throwable>` — it fires for *any* uncaught exception from *any*
resource endpoint in the app, not just health. Before this commit every call went
straight to `SlackNotificationFacade.handleException(ex)`, so a zombie instance throwing
`HazelcastInstanceNotActiveException` on every token request spammed one Slack message
per request.

```java
private static final long SLACK_THROTTLE_MS = 60_000L;
private static final ConcurrentHashMap<String, Long> lastSlackNotifiedMs = new ConcurrentHashMap<>();

private boolean shouldNotifySlack(Throwable ex) {
    String signature = ex.getClass().getName() + ":" + String.valueOf(ex.getMessage());
    long now = System.currentTimeMillis();
    Long previous = lastSlackNotifiedMs.get(signature);
    if (previous != null && (now - previous) < SLACK_THROTTLE_MS) {
        return false;
    }
    lastSlackNotifiedMs.put(signature, now);
    if (lastSlackNotifiedMs.size() > 1000) {
        lastSlackNotifiedMs.values().removeIf(ts -> (now - ts) > SLACK_THROTTLE_MS);
    }
    return true;
}
```

Gotchas if you touch this:

- **The throttle key is `exceptionClass + ":" + message`, not just the class.** Two
  occurrences of the same exception type with different message text (e.g. a message
  that embeds a request id, user id, or timestamp) are treated as *different*
  signatures and will **not** be throttled against each other — each unique message
  gets its own 60s window. If a new call site throws an exception type you expect this
  throttle to cover, check whether its message is static text or has variable data
  baked in.
- The map is `static` and process-local — in a multi-instance deployment each STS
  instance throttles independently; there's no cross-instance dedupe.
- Cleanup is opportunistic and size-triggered (`> 1000` entries), not time-triggered —
  under light load a stale entry can sit in the map indefinitely without affecting
  correctness (it just means the map is slightly bigger than strictly needed).
- A throttled duplicate is logged (`log.warn("Suppressed duplicate Slack alarm...")`
  at `WARN`) rather than silently dropped, so the information isn't lost, just moved
  from Slack to the application log.

## Test coverage gap

`src/test/java/net/whydah/sts/health/AsyncHealthServiceTest.java` exists but does not
exercise the `Status=FAIL` / Hazelcast-down path, the 503 response, or the throttle.
There is no test file for `HealthResource` or `GenericExceptionMapper` at all. If you
change any of this logic, you're doing so without a regression net — `isHealthFail()`
is `static` and package-visible specifically so it *can* be unit-tested without standing
up the full JAX-RS resource; consider adding that test rather than assuming the existing
suite would catch a regression here.
