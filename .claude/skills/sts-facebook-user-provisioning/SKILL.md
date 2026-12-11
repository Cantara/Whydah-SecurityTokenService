---
name: sts-facebook-user-provisioning
description: Covers CommandCreateFBUser and the createAndLogonUser code path in Whydah-SecurityTokenService — how third-party (Facebook/OAuth2) user provisioning differs from PIN provisioning in request format, UAS target path, response parsing, and missing validation/dedup logic. Use when touching the `/{applicationtokenid}/{userticket}/create_user` endpoint, `UserAuthenticatorImpl.createAndLogonUser`, `CommandCreateFBUser`, or debugging why a third-party-login-created user behaves differently from a PIN-created one.
---

# STS Facebook/third-party user provisioning

Covers the "create a Whydah user from an already-authenticated third-party identity"
flow — distinct from PIN provisioning, which has its own session-tracking, dedup and
validation logic (see `whydah-sts-development` for PIN/password basics; this skill is
the FB-specific delta).

## The flow, end to end

1. `UserTokenResource.createAndLogOnUser` — `POST /{applicationtokenid}/{userticket}/create_user`
   (`src/main/java/net/whydah/sts/user/UserTokenResource.java`, ~line 1703).
   Form params: `apptoken`, `adminUserTokenId`, `userxml`, `userTokenLifespan`.
2. Validates only `applicationtokenid`/`apptoken` via `UserTokenFactory.verifyApplicationToken`.
   **It does NOT validate that `userxml` is non-empty** — contrast with the sibling
   `createAndLogOnPinUser` (~line 1810), which explicitly does
   `isEmpty(adminUserTokenId) || isEmpty(cellPhone) || isEmpty(newUserjson)` before proceeding.
   A blank/garbage `userxml` sails past the REST layer and only fails downstream inside
   `CommandCreateFBUser`/UAS.
3. Calls `userAuthenticator.createAndLogonUser(applicationtokenid, appTokenXml, adminUserTokenId, userxml, lifespan)`
   → `UserAuthenticatorImpl.createAndLogonUser` (same file, ~line 96).
4. That method does **no existence check** before creating. Compare to
   `createAndLogonPinUser` (~line 109), which calls `CommandUserExists` /
   `CommandListUsers` first and reuses an existing token if the user already exists.
   The FB path always calls UAS's `createandlogon` endpoint directly — any
   create-vs-reuse/dedup logic for third-party identities lives server-side in
   UserAdminService, not in STS. If you're chasing duplicate-user bugs for FB logins,
   look in UAS, not here.
5. `CommandCreateFBUser` (`src/main/java/net/whydah/sts/user/authentication/commands/CommandCreateFBUser.java`)
   does the actual HTTP call:
   - Target path: `getTargetPath()` → `myAppTokenId + "/createandlogon"`, where
     `myAppTokenId` is **STS's own application token** (`getSTSAppTokenId()`), not the
     caller's `applicationtokenid` and not `adminUserTokenId`. The command takes no
     `adminUserTokenId` parameter at all (the FB "userxml" payload is expected to already
     carry whatever third-party assertion UAS needs).
   - Body: `dealWithRequestBeforeSend` sends `userXml` as
     `Content-Type: application/xml` — raw XML, as-is.
   - Response parsing: `UserTokenMapper.fromUserAggregateXml(response)` — **XML**.
6. Back in `UserAuthenticatorImpl.createAndLogonUser`, if `CommandCreateFBUser.execute()`
   returns `null`, it throws
   `AuthenticationFailedException("createAndLogonUser - CommandCreateFBUser returned null, user creation failed for thirdpartyUserXML=" + thirdpartyUserXML)`
   — note the full third-party XML gets interpolated into the exception message, which
   flows into a `log.warn` in the resource layer too. If that XML ever carries a raw FB
   access token, it will land in logs.

## Diverges from PIN provisioning here — don't conflate the two

| Aspect | FB (`CommandCreateFBUser`) | PIN (`CommandCreatePinUser`) |
|---|---|---|
| UAS target path | `{stsAppTokenId}/createandlogon` | `{stsAppTokenId}/{adminUserTokenId}/user` |
| Request content-type | `application/xml` | `application/json` |
| Request body | raw `userXml` as-is | `userJson` |
| Response parsing | `UserTokenMapper.fromUserAggregateXml` (XML) | `UserTokenFactory.fromUserIdentityJson` (JSON) |
| Pre-call existence check | none — always creates | `CommandUserExists`/`CommandListUsers`, reuses existing token |
| Local credential/TTL check | none — trusts caller already validated the FB token with Facebook | `ActivePinRepository.usePin()` — 5-minute Hazelcast-TTL'd PIN, consumed on use |
| REST-layer input validation | none on `userxml` | explicit `isEmpty()` checks on `adminUserTokenId`/`cellPhone`/`newUserjson` |

Both commands share the same `"logonFailed"` substring check in `dealWithResponse`
(throws `AuthenticationFailedException("Authentication failed.")`) and both hardcode
`userToken.setSecurityLevel("0")` with a fresh `UUID.randomUUID()` for
`userTokenId` — that part of the pattern is identical, it's everything upstream
(validation, dedup, serialization format) that isn't.

## Failure modes specific to this path

- **No local token-freshness check.** PIN login has a hard 5-minute TTL enforced in
  `ActivePinRepository` (Hazelcast `pinMap` with `PIN_TTL_SECONDS = 300`) plus a
  single-use consumption (`usePin`). FB provisioning has no equivalent in STS — the
  "has this third-party assertion expired / been used already" question is not asked
  here at all. Whatever freshness/replay guarantee exists must come from whoever built
  `userxml` validating the FB token with Facebook before calling this endpoint, or from
  UAS itself. Don't assume STS protects against a replayed `userxml` payload.
- **`userToken == null` is the only failure signal surfaced locally** besides the
  `"logonFailed"` substring match — if UAS changes its response shape (e.g. starts
  returning valid-looking XML under 32 chars, or without "logonFailed" but still an
  error), `dealWithResponse` silently returns `null` (`response.length() > 32` guard) and
  the caller gets a generic `AuthenticationFailedException`, with no distinction between
  "UAS rejected the FB identity" and "network/parsing hiccup".
- **No test coverage.** There is no test file anywhere under this repo referencing
  `CommandCreateFBUser`, `createAndLogonUser`, or the `create_user` endpoint (confirmed
  by searching test sources) — unlike most other command classes. Changes here are
  effectively unverified by CI; manual/integration testing against a real UAS is the
  only check.
- **DEV mode shortcut applies identically to both flows**: in `ApplicationMode.DEV`,
  `createAndLogOnUser` returns `DevModeHelper.return_DEV_MODE_ExampleUserToken(1)` without
  calling UAS at all — don't mistake a DEV-mode 200 for evidence the FB flow actually
  round-tripped through `CommandCreateFBUser`.

## Where this plugs into the wider API

- Interface method: `UserAuthenticator.createAndLogonUser(applicationtokenid, appTokenXml, useradminTokenId, fbUserXml, userTokenLifespan)`
  — the interface itself names the payload param `fbUserXml`, confirming this method is
  FB/third-party-specific despite the generic `UserAuthenticator` name.
- `DummyUserAuthenticator.createAndLogonUser` just returns `new UserToken()` in DEV mode
  or throws `IllegalStateException` otherwise — no FB-specific test double behavior to
  rely on if you're writing a unit test against the interface.
