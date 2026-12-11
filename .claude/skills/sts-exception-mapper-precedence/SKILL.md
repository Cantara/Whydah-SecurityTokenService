---
name: sts-exception-mapper-precedence
description: Explains how STS's three JAX-RS exception mappers (AppExceptionMapper, NotFoundExceptionMapper, GenericExceptionMapper) get wired up and which one a thrown exception actually lands in, based on the exception's Java type, not any explicit routing table. Use this when adding a new exception class, deciding whether to extend AppException or RuntimeException, debugging why an error produced a 500 + Slack alarm instead of the expected AppException response, or figuring out why a resource method catches AuthenticationFailedException just to rethrow an AppExceptionCode.
---

# STS exception mapper precedence

STS has exactly three `@Provider` `ExceptionMapper`s, all in
`src/main/java/net/whydah/sts/errorhandling/`:

| Mapper | Handles | Notes |
|---|---|---|
| `AppExceptionMapper` | `AppException` | checked exception (`extends Exception`) |
| `NotFoundExceptionMapper` | `jakarta.ws.rs.NotFoundException` | fires on unmatched routes, has its own Slack-suppression list |
| `GenericExceptionMapper` | `Throwable` | catch-all, logs + alarms Slack, 500 by default |

**There is no registry or precedence list anywhere.** `ExceptionConfig`
(same package) is *not* a mapper-registration mechanism — it only post-processes
the resulting `ErrorMessage` to strip `developerMessage`/stacktrace based on the
`errorlevel` config property. All three mappers are discovered the same way every
other JAX-RS provider in this app is: `ServiceStarter.java` builds
`new ResourceConfig().packages("net.whydah")`, so classpath scanning picks up
anything annotated `@Provider`. Which mapper actually runs for a given thrown
exception is decided by the **JAX-RS runtime's own rule**: pick the registered
`ExceptionMapper<T>` whose `T` is the *nearest superclass* of the exception's
runtime class. Whoever is "closest" in the type hierarchy wins; there is no
tie-breaking by registration order because the three generic types here never
tie (see below).

## Why this matters: not every RuntimeException is an AppException

`AppException` is a **checked** exception (`extends Exception`), so only code
that explicitly constructs/throws an `AppException` (almost always via a
constant in `AppExceptionCode`, e.g. `AppExceptionCode.APP_ILLEGAL_7000`) is
caught by `AppExceptionMapper`.

`AuthenticationFailedException` (same package) is a plain
`RuntimeException` — it does **not** extend `AppException`. So if it propagates
out of a resource method uncaught, there is no mapper registered for
`AuthenticationFailedException` or any ancestor more specific than `Throwable`,
and it falls all the way to `GenericExceptionMapper`: a 500 response, a full
stacktrace in the (possibly-stripped) `developerMessage`, and a Slack alarm —
not the 403 the caller almost certainly wants.

This is exactly why `UserTokenResource` catches it locally and converts it,
over and over (e.g. around line 216):

```java
} catch (AuthenticationFailedException ae) {
    log.warn("getUserToken - User authentication failed");
    throw AppExceptionCode.USER_AUTHENTICATION_FAILED_6000.setDeveloperMessage(ae.getMessage());
}
```

There are ~10 of these catch blocks in `UserTokenResource.java` alone. It's not
boilerplate paranoia — it's the only thing standing between "clean 403" and
"500 + Slack page" for that exception type, because mapper selection is purely
type-based and `AuthenticationFailedException` sits outside the `AppException`
hierarchy.

**Rule of thumb for a new exception class:** if you want it to produce a clean,
documented `ErrorMessage` with a status/code/link, either (a) make it (or throw)
an `AppException`/`AppExceptionCode` constant directly, or (b) catch your new
`RuntimeException` at the resource boundary and rethrow an `AppExceptionCode`,
the same way `AuthenticationFailedException` is handled. If you do neither, it
silently becomes `GenericExceptionMapper`'s problem.

## Why `NotFoundExceptionMapper` rarely fires from application code

There is no `throw new NotFoundException(...)` anywhere in `src/main/java`.
Business-logic "not found" cases in this codebase (e.g.
`AppExceptionCode.USER_USERTICKET_NOTFOUND_6003`) deliberately use `AppException`
with `Status.GONE` / `Status.NOT_ACCEPTABLE`, not JAX-RS's `NotFoundException`.
`NotFoundExceptionMapper` only runs for requests that don't match any `@Path` at
all (typos, scanners probing `/wp-admin`-style paths, etc.) — which is why it's
the mapper that carries the `app.slack.ignore-resources` suppression list
(`AppConfig.getProperty("app.slack.ignore-resources")`), not `GenericExceptionMapper`.
If you add a resource and want a genuine 404 for a missing sub-resource, decide
deliberately whether you want it to go through this route-miss path (and
therefore through the ignore-list logic) or through a new `AppExceptionCode`
with `Status.NOT_FOUND` instead — they are not interchangeable even though both
can produce HTTP 404.

## What does NOT change precedence

`ExceptionConfig.handleSecurity(...)` runs identically from all three mappers
*after* the mapper has already been chosen — it cannot redirect an exception to
a different mapper, it only mutates the `ErrorMessage` the chosen mapper already
built (clearing `developerMessage` depending on the `errorlevel` property in
`AppConfig`). Don't go looking there for routing logic; there isn't any.
