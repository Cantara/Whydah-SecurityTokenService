---
name: sts-uas-command-pattern
description: Covers the Command* Hystrix-wrapped HTTP-call pattern STS uses to talk outbound to UAS/UIB (CommandCheckApplicationCredentialInUAS, CommandVerifyUserCredential, and siblings), including the real timeout/retry/fallback mechanics and the unrelated HttpConnectionHelper utility. Use this when adding a new outbound Command* class, debugging why a UAS/UIB call returned null or false unexpectedly, or deciding whether a non-200 success response needs special handling.
---

# STS → UAS/UIB Command Pattern

STS never talks to UAS (UserAdminService) or UIB (UserIdentityBackend) with a raw HTTP client
call sprinkled in business logic. Every outbound call is a small `Command*` class extending a
Hystrix base class from the **Whydah-Java-SDK** dependency
(`net.whydah.sso.commands.baseclasses`, not in this repo — check it out separately to read the
base classes, e.g. `BaseHttpPostHystrixCommand.java`). This skill is about that mechanism itself:
how it actually behaves, not the auth flow around it (see `whydah-sts-development` for that).

## The two base classes

- `BaseHttpPostHystrixCommand<R>` — generic, returns `R` from `dealWithResponse(String)`.
- `BaseHttpPostHystrixCommandForBooleanType extends BaseHttpPostHystrixCommand<Boolean>` —
  pre-wires `dealWithFailedResponse()` → `false` and `getFallback()` → `false`.

Both live only in the SDK; STS just extends them.

## Two real examples, read exactly

**`src/main/java/net/whydah/sts/application/authentication/commands/CommandCheckApplicationCredentialInUAS.java`**
```java
public class CommandCheckApplicationCredentialInUAS extends BaseHttpPostHystrixCommandForBooleanType {
    public CommandCheckApplicationCredentialInUAS(URI uasServiceUri, String stsApplicationTokenId, ApplicationCredential appCredential) {
        super(uasServiceUri, null, stsApplicationTokenId, "UASApplicationAuthGroup", 5000);
        ...
    }
    protected String getTargetPath() { return stsApplicationTokenId + "/application/auth"; }
    protected Boolean dealWithFailedResponse(String responseBody, int statusCode) {
        if (statusCode == 204) return true;
        return false;
    }
    protected Map<String, String> getFormParameters() { ... put("appCredentialXml", ...) ... }
}
```
Called from `ApplicationAuthenticationUASClient.checkAppsecretFromUAS()`:
`new CommandCheckApplicationCredentialInUAS(uri, stsToken.getApplicationTokenId(), applicationCredential).execute()`.

**`src/main/java/net/whydah/sts/user/authentication/commands/CommandVerifyUserCredential.java`**
```java
public class CommandVerifyUserCredential extends BaseHttpPostHystrixCommand<UserToken> {
    public CommandVerifyUserCredential(URI userAdminServiceUri, String appTokenXml, String myAppTokenId, String userCredentialXml) {
        super(userAdminServiceUri, appTokenXml, myAppTokenId, "UASUserAdminGroup", 2000);
        ...
    }
    protected HttpRequest dealWithRequestBeforeSend(HttpRequest request) {
        return request.contentType(MediaType.APPLICATION_XML).send(userCredentialXml);
    }
    protected UserToken dealWithResponse(String response) {
        if (response.contains("logonFailed")) throw new AuthenticationFailedException("Authentication failed.");
        return UserTokenMapper.fromUserAggregateXml(response); // + sets securityLevel/userTokenId/defcon/timestamp
    }
    protected String getTargetPath() { return myAppTokenId + "/auth/logon/user"; }
}
```
Called from `UserAuthenticatorImpl.logonUser()`. Siblings in the same package and pool —
`CommandCreateFBUser`, `CommandCreatePinUser` — both also use group `"UASUserAdminGroup"` and
timeout `2000`.

## Gotcha 1: success isn't always HTTP 200

`BaseHttpPostHystrixCommand.doPostCommand()` switches only on `HttpURLConnection.HTTP_OK` (200):
200 → `dealWithResponse()`, **everything else** (including 204, which UAS actually returns for a
valid app-credential check) → `dealWithFailedResponse()`. This is why
`CommandCheckApplicationCredentialInUAS` overrides `dealWithFailedResponse`, not
`dealWithResponse`, to special-case `statusCode == 204` as success. If a downstream endpoint you
call signals success with anything other than 200, you must handle it in
`dealWithFailedResponse()` — putting that logic in `dealWithResponse()` will never run.

## Gotcha 2: no automatic retries, and `null`/`false` is ambiguous

Hystrix here is configured only with an execution timeout and a fallback — there is no retry
policy anywhere in these base classes. A timeout, a thrown exception, or an open circuit all land
on `getFallback()`:
- `BaseHttpPostHystrixCommand.getFallback()` logs a warn and returns **`null`**.
- `BaseHttpPostHystrixCommandForBooleanType.getFallback()` returns **`false`**.

Consequence: for `CommandCheckApplicationCredentialInUAS`, `false` from `.execute()` means
either "UAS said no" or "Hystrix gave up" — the caller (`ApplicationAuthenticationUASClient`)
can't tell which, and doesn't try to. For `CommandVerifyUserCredential`, a `null` `UserToken`
has the same ambiguity, and `UserAuthenticatorImpl.logonUser()` just turns any `null` into
`AuthenticationFailedException`. Don't assume a `false`/`null` result means "credentials were
wrong" when writing new callers — if you need to distinguish infra failure from a genuine
rejection, you need to catch around `.execute()` yourself; the framework won't tell you.

If you genuinely need retries, there's exactly one example of the pattern in this repo, and it's
a hand-rolled loop around `.execute()`, not a Hystrix feature — see
`UserAuthenticatorImpl.logonUserUsingSharedSTSSecret()` (around line 303): up to 5 attempts,
100ms sleep between, `break` on a non-null result or on `InterruptedException`. Copy that shape
rather than inventing a new retry mechanism.

## Gotcha 3: the "timeout" you pass is a Hystrix timeout, not a socket timeout

The last constructor arg (`5000`, `2000`, …) is `hystrixExecutionTimeOut`, wired straight into
`HystrixCommandProperties.Setter().withExecutionTimeoutInMilliseconds(...)`. The actual HTTP call
underneath uses `com.github.kevinsawicki.http.HttpRequest` (`request.trustAllCerts();
request.trustAllHosts();` — no TLS verification against UAS/UIB), and nothing in
`doPostCommand()` sets a connect or read timeout on that `HttpRequest` directly. Hystrix's
execution timeout is the only time bound in play; there's no separate "connection timeout" to
tune for these commands.

## Hystrix group key = thread pool

The 4th constructor arg (`"UASApplicationAuthGroup"`, `"UASUserAdminGroup"`) is the Hystrix
command-group key, which Hystrix uses as the thread-pool key by default. Pool sizing is set once,
globally, in `BaseHttpPostHystrixCommand`'s static block (`coreSize(10)`, `maxQueueSize` set
twice — first `1000` then `10000`, so the effective value is `10000`). Reuse an existing group key
when your new command hits the same downstream and should share that pool's capacity/isolation;
pick a new one if it needs its own.

## Request body: form params vs. raw body

Two ways to send data, pick based on what the endpoint expects:
- **Form params** — override `getFormParameters()` to return a `Map<String,String>`; the base
  class sets `Content-Type: application/x-www-form-urlencoded` and calls `request.form(...)`.
  (`CommandCheckApplicationCredentialInUAS` does this with `appCredentialXml`.)
- **Raw body** — override `dealWithRequestBeforeSend(HttpRequest request)` and call
  `request.contentType(...).send(rawBody)` yourself. (`CommandVerifyUserCredential` does this
  with `MediaType.APPLICATION_XML` + the credential XML.)
Don't do both — if `getFormParameters()` returns non-empty, the base class already calls
`request.form(...)` before `dealWithRequestBeforeSend()` runs, so a raw-body override after that
would be fighting the form encoding.

## `HttpConnectionHelper` is a different, unrelated mechanism

`src/main/java/net/whydah/sts/util/HttpConnectionHelper.java` is a plain
`java.net.HttpURLConnection` wrapper (`get`/`post`/`put`/`delete` → `connect(...)`) with its own
**real** socket timeouts (`conn.setConnectTimeout(10000)`, `conn.setReadTimeout(20000)`). It is
**not** part of the UAS/UIB Command* path and has no Hystrix wrapping, no circuit breaker, no
fallback. Its only caller in this repo is `LogonTimeReporter.reportToUSS()`, which batches user
logon stats to a *different* downstream (USS, "user stats service" — not UAS/UIB). If you're
adding a new outbound call to UAS/UIB, model it on the `Command*` classes above, not on
`HttpConnectionHelper` — don't let the similar "outbound HTTP to a Whydah service" shape fool you
into treating these as the same pattern.

## How to add a new outbound UAS/UIB command safely

1. Put the class under `application/authentication/commands/` or `user/authentication/commands/`
   (match the domain of the data you're sending — application-scoped vs. user-scoped).
2. Extend `BaseHttpPostHystrixCommand<R>` (or `...ForBooleanType` if the result really is just a
   yes/no). Pick an existing Hystrix group key if you're hitting UAS/UIB for the same kind of
   operation, else a new descriptive one.
3. Set a timeout deliberately — current values in this repo range 2000–5000ms; that's a Hystrix
   execution timeout, so budget for the real round trip, not just "a safe-sounding number".
4. Implement `getTargetPath()` — it's appended to the base URI as-is, so no leading slash if the
   base URI already ends without one (check both existing examples' exact concatenation).
5. Choose form params or raw body (see above), not both.
6. Override `dealWithResponse()` for the 200 case. If the downstream can signal success with a
   non-200 status, override `dealWithFailedResponse()` too and check `statusCode` there — do not
   assume 200 is the only success path.
7. If `R` isn't `Boolean`, decide whether the default `getFallback()` returning `null` is safe for
   your caller, or override it; either way, document at the call site that `null`/fallback and a
   genuine "downstream said no" are indistinguishable unless you add your own signal.
8. If you need resilience beyond a single attempt, wrap `.execute()` in a manual bounded retry
   loop like `UserAuthenticatorImpl.logonUserUsingSharedSTSSecret()` does — Hystrix here gives you
   a circuit breaker and a timeout, not retries.
9. Add a system test following `CommandCheckApplicationCredentialInUASTest`'s shape: it's
   `@Disabled` by default and gated on `SystemTestBaseConfig.isSystemTestEnabled()`, since it
   needs a live UAS to actually run against.
