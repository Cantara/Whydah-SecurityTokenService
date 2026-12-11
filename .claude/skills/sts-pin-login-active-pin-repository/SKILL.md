---
name: sts-pin-login-active-pin-repository
description: Explains the PIN-based login state machine in ActivePinRepository.java (src/main/java/net/whydah/sts/user/authentication/) — how a PIN is issued, stored, padded, consumed (or not), and alarmed on abuse, and how UserAuthenticatorImpl wires it into logonPinUser/createAndLogonPinUser. Use when touching SMS-PIN login/signup, debugging a PIN that "won't expire" or "still works after use", tuning the invalid-pin Slack alarm, or adding a new PIN REST endpoint in UserTokenResource.java.
---

# PIN login state machine (ActivePinRepository)

`src/main/java/net/whydah/sts/user/authentication/ActivePinRepository.java` (462 lines) is a static,
Hazelcast-backed state machine for SMS one-time-PIN login/signup. It is not a generic cache wrapper —
read this before changing TTLs, the padding rule, or the alarm logic, because several behaviors here
are easy to get wrong by assuming "PIN" means "consumed once, like an OTP token."

## The five maps (all `static IMap`, built in the static initializer)

| Map | Value | TTL | Purpose |
|---|---|---|---|
| `pinMap` | `"<pin>:<epochMillis>"` | 300s (`PIN_TTL_SECONDS`) | the active pin per phone number |
| `smsResponseLogMap` | raw SMS gateway response / DLR | 3600s | last SMS gateway response per phone |
| `pinUsageCountMap` | `Integer` | 300s | how many times the *current* pin has been successfully used |
| `invalidPinAlarmMap` | `"1"` | 30s | dedup key `phone:submittedPin` → suppresses duplicate Slack alarms |
| `invalidPinAttemptMap` | `Integer` | 600s | rolling count of non-typo failed attempts per phone |

Each map is also configured with LRU eviction at a node-local max size (10k for most, 50k for
`smsResponseLogMap`) — on top of the TTL. `ActivePinRepository` spins up **its own**
`Hazelcast.newHazelcastInstance(...)` in its static block; this is a separate instance object from the
one `AuthenticatedUserTokenRepository` creates in the same JVM (same pattern, same `hazelcast.config`
system property, but a distinct `HazelcastInstance`). If you're chasing a Hazelcast cluster-membership or
split-brain issue, don't assume there's only one instance per process.

## The actual pin value is always exactly 4 digits

`setPin`/`usePin` both run the raw pin through `paddPin()`:

```java
public static String paddPin(String pin) {
    if (pin.length() == 3) pin = "0" + pin;
    else if (pin.length() == 2) pin = "00" + pin;
    else if (pin.length() == 1) pin = "000" + pin;
    return pin;
}
```

This only *zero-pads up* (length 1–3 → 4). It does **not** truncate or reject a longer pin — a 5+
character pin is simply left as-is and will then fail the equality check in `usePin` (not a crash, just
a guaranteed mismatch unless the stored pin also happens to be that long). `generatePin()` in
`UserTokenResource.java` (~line 1889) always produces a 4-digit string via
`String.format("%04d", ThreadLocalRandom.current().nextInt(10000))`, so in practice stored pins are
always 4 chars; the padding path mostly matters for pins supplied by the caller via `send_sms_pin`.

## `usePin` does NOT consume the pin on success

This is the single most important gotcha in this file. Look at the success path (lines ~274–296):

```java
if (!storedPin.equals(pin)) { ... return false; }
// PIN is valid - track usage
Integer usageCount = pinUsageCountMap.getOrDefault(phoneNr, 0);
usageCount++;
pinUsageCountMap.put(phoneNr, usageCount);
if (usageCount >= SECURITY_ALERT_THRESHOLD) { sendNorwegianSecurityAlert(phoneNr, usageCount); }
return true;
```

There is no `pinMap.remove(phoneNr)` here. A correct PIN stays valid and **reusable** for the full
5-minute TTL — it is not invalidated after first use. The only thing that changes on repeated use is
`pinUsageCountMap`, which is purely a counter that, once it reaches `SECURITY_ALERT_THRESHOLD` (5),
triggers an SMS warning (`sendNorwegianSecurityAlert`, using the `pin-security-warning-format` config
property — a Norwegian-language template present in all four `securitytokenservice.*.properties`
files) rather than blocking further use. If a caller needs single-use semantics, that has to be
layered on top; it does not come from this class.

`getPinSentIfAny(phoneNr)` is the read-only counterpart: returns the stored pin if not expired
(re-checking the 5-minute window manually even though Hazelcast TTL should already have evicted it),
else `null` and removes the stale entry as a safety net. `sendgenerateAndSendSMSPin` in
`UserTokenResource.java` (~line 1405) uses this to make pin-sending idempotent: if a non-expired pin
already exists for the phone, it resends *that* pin instead of generating a new one.

## Invalid-pin alarm has its own suppression state machine

`sendInvalidPinAlert` (called from the failure branch of `usePin`) is layered, not a simple "alert every
failure":

1. **Typo suppression** — `isLikelyTypo(submitted, stored)` (package-visible `static`, unit-testable)
   returns true if the two 4-digit strings differ in exactly one position, or in exactly two *adjacent*
   positions that are a transposition (e.g. `"4850"` vs `"4580"`). If it's a likely typo, no attempt is
   recorded and no alarm fires at all — not even toward the threshold below.
2. **Attempt threshold** — otherwise `invalidPinAttemptMap[phone]` is incremented (10-minute rolling
   window). Below `INVALID_PIN_ALARM_THRESHOLD` (3), nothing is sent.
3. **Per-pin dedup** — once at/above threshold, a Slack alarm fires via
   `SlackNotificationFacade.sendAlarm(...)`, but only once per `phone:submittedPin` pair per 30 seconds
   (`invalidPinAlarmMap.putIfAbsent`). A different wrong pin from the same phone within the window gets
   its own alarm; the same wrong pin repeated does not re-alarm until the 30s dedup window lapses.

**Test gap**: `PinPaddingTest` (`src/test/java/net/whydah/sts/user/PinPaddingTest.java`) only covers
`paddPin`. `isLikelyTypo` and the three-stage alarm suppression above have no unit tests in this repo —
if you touch this logic, there's nothing to tell you if you broke the typo heuristic or the dedup
window.

## How login actually reaches this (and what does NOT)

Two REST flows consume `usePin`, both in `UserTokenResource.java`, both delegating to
`UserAuthenticatorImpl`:

- **`POST /{appTokenId}/{userticket}/get_usertoken_by_pin_and_logon_user`** (~line 912) →
  `UserAuthenticatorImpl.logonPinUser` (~line 204): calls `ActivePinRepository.usePin`, then on success
  looks the user up via `CommandListUsers` + `getFirstMatch` (priority: `userName`+`cellPhone` match,
  then `userName`==phone, then `cellPhone`==phone) + `CommandGetUserAggregate`, and finally
  `AuthenticatedUserTokenRepository.addUserToken(userToken, applicationtokenid, "pin", userTokenLifespan)`.
  This path assumes the user **already exists**; no commands create a user here.

- **`POST /{appTokenId}/{userticket}/{pin}/create_pinverified_user`** (~line 1806) →
  `UserAuthenticatorImpl.createAndLogonPinUser` (~line 109): calls `usePin` first, then
  `CommandUserExists` — if the user exists, reuses an existing valid `UserToken` from
  `AuthenticatedUserTokenRepository` or re-fetches via `CommandListUsers`/`CommandGetUserAggregate`;
  if the user does **not** exist, calls `CommandCreatePinUser(useradminservice, stsAppTokenXml,
  stsAppTokenId, adminUserTokenId, userJson)` to create it in UAS, then `addUserToken(..., "pin", ...)`.
  The REST layer auto-generates a pin via `generatePin()` if the caller's `{pin}` path segment is
  missing or shorter than 4 chars (line ~1829).

- **`POST /{appTokenId}/verify_phone_by_pin`** (~line 1494) is a pin-check-only endpoint: calls
  `ActivePinRepository.usePin` directly and returns `{"result":"true"}` or throws
  `AppExceptionCode.USER_INVALID_PINCODE_6006` — it does not touch UAS or issue a `UserToken` at all.

**Correction worth flagging explicitly**: `CommandVerifyUserCredential` does *not* participate in this
PIN flow. It's used by `UserAuthenticatorImpl.logonUser` for the separate username/password
(`UserCredential`/XML) login path. The only UAS-facing command in the PIN path that creates a user is
`CommandCreatePinUser` (used from both `createAndLogonPinUser` and the shared-secret path
`createUserUsingSharedSTSSecret`). If you're tracing "where does a PIN turn into a UAS call", follow
`CommandCreatePinUser` / `CommandListUsers` / `CommandGetUserAggregate` / `CommandUserExists` — not
`CommandVerifyUserCredential`.

## Pin issuance endpoints (where `setPin` gets called)

- **`POST /{appTokenId}/send_sms_pin`** (~line 1321): caller supplies the full SMS text (`smsPin` form
  param) and STS extracts the pin from it with `Pattern.compile("#(\\d{4,6})")`, falling back to
  `(?<!\\d)(\\d{4,6})(?!\\d)(?!\\.)` (first standalone 4–6 digit run, deliberately excluding things like
  a trailing `.no` domain) if no `#NNNN` marker is found. If neither regex matches, it returns
  `{"result":"false"}` without calling `setPin` at all — silent no-op, not an error response.
- **`POST /{appTokenId}/generate_pin_and_send_sms_pin`** (~line 1405): STS generates the pin itself via
  `generatePin()`, but first calls `getPinSentIfAny` and reuses an existing unexpired pin instead of
  minting a new one (so repeated "resend code" clicks within 5 minutes resend the same code).

## Quick mental model when debugging

1. A pin is a single 4-char string per phone number, valid for 5 minutes, reusable without limit
   within that window (count tracked only for alerting, not for invalidation).
2. "Invalid pin" failures are deliberately noisy-suppressed — a lone bad digit often never reaches
   Slack. If an alarm is missing, check `isLikelyTypo` and the 3-attempt/30s-dedup gates before assuming
   `SlackNotificationFacade` is broken.
3. If a PIN endpoint seems to "do nothing" with no visible user, check `UserTokenResource` for the
   silent-false-return branches (bad extraction regex, `ApplicationMode.DEV` short-circuit via
   `DevModeHelper.return_DEV_MODE_ExampleUserToken`) before assuming `ActivePinRepository` dropped the
   write.
