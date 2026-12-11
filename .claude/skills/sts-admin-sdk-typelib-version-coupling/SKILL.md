---
name: sts-admin-sdk-typelib-version-coupling
description: Explains why STS's Whydah-Admin-SDK pom.xml version indirectly controls which legal names (apostrophes like Mu K'Paw, diacritics like Ánde) get rejected, because STS never depends on Whydah-TypeLib directly — only through Admin-SDK — and shows the two separate code paths in this repo that break on an old pairing. Use this when a real customer's name is being rejected with "User authentication failed" / code 6004, when a Renovate PR or manual edit touches `whydah.admin.sdk.version` in pom.xml, or when deciding whether a name-validation bug is a TypeLib problem, an Admin-SDK problem, or an STS problem.
---

# Admin-SDK / TypeLib version coupling in STS

## The core fact: STS can't pin TypeLib directly

`pom.xml` has exactly one dependency that matters for name validation:

```xml
<dependency>
    <groupId>net.whydah.sso</groupId>
    <artifactId>Whydah-Admin-SDK</artifactId>
    <version>${whydah.admin.sdk.version}</version>
</dependency>
```

`Whydah-TypeLib` (where the actual name-validation regex lives, in
`net.whydah.sso.ddd.model.customer.FirstName`/`LastName`) is **not** a direct
dependency anywhere in this repo's `pom.xml` — grep for `TypeLib` and the only
hit is the comment above the property. TypeLib comes in transitively through
Admin-SDK. That means the *only* lever STS has over which TypeLib validation
rules apply is `whydah.admin.sdk.version` (pom.xml:29). There is no way to
bump TypeLib here without bumping Admin-SDK.

```xml
<!--
    3.1.8 brings Whydah-TypeLib 3.0.16. Everything up to TypeLib 3.0.15,
    which 3.1.7 pulled in, rejects legal names: anything containing an
    apostrophe (Mu K'Paw, O'Brien) and some diacritics, including the
    Sami given name Ánde. Such a customer cannot be provisioned - the
    create is refused and the caller is told "Illegal user token".
-->
<whydah.admin.sdk.version>3.1.8</whydah.admin.sdk.version>
```
(pom.xml:22-29, fixed in commit `cb2251e3`, carrying the same TypeLib fix UIB
and UAS also needed.) Current value as of this writing is `3.1.8` — treat that
as a floor, not just a version.

The TypeLib-side fix (confirmed by reading the `Whydah-TypeLib` checkout)
widened `Validator.DEFAULT_SENSIBLE_PERSON_NAME` to include `\p{L}\p{M}` and
an explicit `'` in the allowed-separator class. Anyone re-litigating "is this
name legal" should test against that pattern, not re-derive one.

**Renovate risk**: `renovate.json` has no package rule excluding
`net.whydah.sso:Whydah-Admin-SDK` from the general `matchManagers: ["maven"]`
rule, so an ordinary dependency-bump PR can move `whydah.admin.sdk.version`
in either direction. The inline comment is the only thing telling a reviewer
*why* this property isn't just routine churn — don't let a Renovate PR coast
through on "just a version bump" without checking it isn't regressing below
3.1.8 (or whatever floor carries the current TypeLib fix forward).

## Path 1: the user-facing failure (create-time, clean error)

`UserTokenResource.createUserTokenByUsingASecrect` (UserTokenResource.java:2095)
calls `UserAuthenticatorImpl.createUserUsingSharedSTSSecret`
(UserAuthenticatorImpl.java:361), which calls `CommandCreatePinUser.execute()`
(UserAuthenticatorImpl.java:365) to have UserAdminService (UAS) create the
user. UAS does the actual TypeLib-backed validation; on an old Admin-SDK/TypeLib
pairing it refuses the create. `CommandCreatePinUser.dealWithResponse`
(CommandCreatePinUser.java:37-56) sees a short/failed response and returns
`null` or throws `AuthenticationFailedException` if the body contains
`"logonFailed"`. Back in `createUserUsingSharedSTSSecret`, a `null` userToken
becomes `throw new AuthenticationFailedException("Pin authentication failed...")`
(UserAuthenticatorImpl.java:367). `UserTokenResource` catches that and converts
it (UserTokenResource.java:2132-2134):

```java
} catch (AuthenticationFailedException ae) {
    log.warn("getUserToken - User authentication failed");
    throw AppExceptionCode.USER_LOGIN_PIN_FAILED_6004.setDeveloperMessage(ae.getMessage());
}
```

**Status code note**: `USER_LOGIN_PIN_FAILED_6004` is defined
(AppExceptionCode.java:15) as `Status.NOT_ACCEPTABLE` — HTTP **406**, not 400.
400 (`Status.BAD_REQUEST`) in this file is reserved for
`MISC_MISSING_PARAMS_9998` (missing form params), a different failure
entirely. If you're told a caller observed HTTP 400 for this symptom, that's
either a gateway/proxy remapping it, a different endpoint, or worth
double-checking against the actual response — the code here says 406/6004.
This endpoint is otherwise ordinary; `sts-exception-mapper-precedence`
explains why `AppExceptionMapper` is the one that handles it and other
`AppException`s catch cleanly while unrelated `RuntimeException`s don't.

## Path 2: the quieter failure (post-login reporting, every successful auth)

This is the less obvious half of "STS also builds `UserIdentity` objects
itself" (per commit cb2251e3's message) — and it's a *different* failure
shape than Path 1.

`AuthenticatedUserTokenRepository.addUserToken` puts every newly-authenticated
token into `activeusertokensmap` **first** (AuthenticatedUserTokenRepository.java:404)
and only then calls `logonReporter.update(userToken)` (line 405) —
synchronously, on the caller's thread, not inside the reporter's background
executor. `LogonTimeReporter.update` (LogonTimeReporter.java:99-114)
constructs a fresh `net.whydah.sso.user.types.UserIdentity` directly from the
already-authenticated user's name fields:

```java
public void update(UserToken user) {
    UserIdentity u = new UserIdentity();
    u.setFirstName(user.getFirstName());
    u.setLastName(user.getLastName());
    ...
}
```

`UserIdentity.setFirstName`/`setLastName` construct `FirstName`/`LastName`
value objects, whose constructors run the *same* `DEFAULT_SENSIBLE_PERSON_NAME`
pattern check and, on failure, throw `IllegalArgumentException` (unchecked —
confirmed in `Whydah-TypeLib`'s `AssertionConcern.throwException`). Nothing in
`addUserToken` catches around this call. So on an old Admin-SDK/TypeLib pair,
a user named Mu K'Paw or Ánde who got this far (e.g. already matched via
`CommandListUsers`/`CommandGetUserAggregate` in `createAndLogonPinUser`,
UserAuthenticatorImpl.java:140-148) can throw here *after* their token is
already live in `activeusertokensmap`. Because `IllegalArgumentException`
isn't an `AppException`, it doesn't get the clean 406/6004 treatment — it
falls to whatever generic handling wraps that call stack (see
`sts-exception-mapper-precedence` for why that's `GenericExceptionMapper`,
500 + Slack alarm, when nothing more specific catches it first).

**Why this matters when triaging**: if a report says "user authenticated
fine then something broke" or "Slack alarm fired right after a known-legal
name logged in," check `LogonTimeReporter`/`addUserToken` before assuming the
create-path (Path 1) is also broken — they share root cause but fail at
different points with different visibility, and Path 2 can leave a token
active despite the error the caller sees.

## Quick triage checklist

1. Confirm the rejected name actually has an apostrophe/diacritic character.
2. Check `pom.xml`'s `whydah.admin.sdk.version` — is it below the fixed floor
   (currently 3.1.8)? If a Renovate PR or manual edit moved it down, that's
   almost certainly the cause.
3. If the version is already current and a name still fails, the bug has
   moved upstream again (TypeLib tightened the pattern further) — don't
   assume this repo's fix commit is still sufficient; check
   `Validator.DEFAULT_SENSIBLE_PERSON_NAME` in whatever TypeLib version
   Admin-SDK now pulls in.
4. Decide which path you're looking at: a clean 406/6004 on create (Path 1)
   vs. a 500/Slack-alarm shortly after a successful-looking login (Path 2).
