---
name: sts-wiremock-outbound-call-test-pattern
description: The WireMock-based pattern for stubbing UAS/UIB HTTP responses so a Command/Client class's outbound call can be unit-tested without a live backend. Use this when writing or reviewing a test for a `Command*` class under `net.whydah.sts.*.commands` (or any class that calls out to UserAdminService/UIB over HTTP) and you need to simulate specific response bodies, including failure responses, rather than hitting a real server.
---

# WireMock pattern for STS outbound-call tests

STS's `Command*` classes (e.g. `CommandVerifyUserCredential`, `CommandCreateFBUser`, `CommandCreatePinUser`) extend SDK base classes (`BaseHttpPostHystrixCommand` et al. from `net.whydah.sso.commands.baseclasses`, not in this repo) that build a URL from a base URI + `getTargetPath()` and POST/GET against it. The only example in this repo of unit-testing that outbound call without a live UAS is:

`src/test/java/net/whydah/sts/user/authentication/UserAuthenticatorImplTest.java` (`logonUser()`)

**It is `@Disabled` at the class level** — it's dead as a running test today, but it's the pattern to copy from (and arguably to re-enable) when adding a new outbound-call test. Contrast: `CommandCheckApplicationCredentialInUASTest` (`src/test/java/net/whydah/sso/commands/CommandCheckApplicationCredentialInUASTest.java`) is also `@Disabled` but is a *system test* gated by `SystemTestBaseConfig.isSystemTestEnabled()` — it expects a real UAS and has no mocking. Don't confuse the two styles; this skill is about the WireMock style, which needs no live backend and no `SystemTestBaseConfig`.

## The shape of it

```java
WireMockServer wireMockServer = new WireMockServer(options().dynamicPort());
wireMockServer.start();
try {
    int port = wireMockServer.port();
    WireMock wiremock = create().http().port(port).host("localhost").build();

    wiremock.register(post(urlEqualTo("/" + applicationToken.getApplicationTokenId() + "/auth/logon/user"))
            .withRequestBody(equalToXml(userCredentialXml))
            .willReturn(aResponse()
                    .withHeader("Content-Type", "application/xml")
                    .withBody(userAggregateXml)));

    // ... construct the thing under test with "http://localhost:" + port + "/" ...
} finally {
    wireMockServer.stop();
}
```

Dependency: `org.wiremock:wiremock:3.13.2`, test scope (`pom.xml`, under the "Source: https://mvnrepository.com/artifact/org.wiremock/wiremock" comment, ~line 322).

## Key points specific to this codebase

1. **The URL path must match the Command's `getTargetPath()` exactly, with no leading slash in the Java constant but one added in the stub.** `CommandVerifyUserCredential.getTargetPath()` returns `myAppTokenId + "/auth/logon/user"` — the test's `urlEqualTo` stub has to add the `"/"` itself: `urlEqualTo("/" + applicationToken.getApplicationTokenId() + "/auth/logon/user")`. Get the slash placement wrong and WireMock returns 404, which surfaces as a confusing downstream NPE/parse failure rather than an obvious "no stub matched" error.

2. **Inject the WireMock base URL through the test-only constructor, not through `AppConfig`.** `UserAuthenticatorImpl` has two constructors:
   - `UserAuthenticatorImpl()` — reads `useradminservice` from `AppConfig` (real config, not mockable here).
   - `UserAuthenticatorImpl(String uasAdminUrl, AppConfig appConfig)` — takes the URL directly; the `appConfig` param is accepted but unused/ignored in the body.

   Use the second constructor with `"http://localhost:" + port + "/"` to point the command at WireMock. Don't try to stub or override `AppConfig` statics for this — the constructor seam already exists for exactly this purpose. If you're adding a WireMock test for a Command class that *doesn't* have an equivalent URL-injecting constructor on its caller, you'll need to either add one or construct the `Command*` class directly with the WireMock URI (its constructors generally take a `URI userAdminServiceUri` directly — see `CommandVerifyUserCredential(URI, String, String, String)`).

3. **Response bodies have a silent minimum-length gotcha.** `CommandVerifyUserCredential.dealWithResponse(String response)` only processes the response if `response.length() > 32`; otherwise it returns `null` with no logging at warn/error level you'd notice. If your stub's `.withBody(...)` is short (e.g. a bare `"OK"` or empty string), the command silently returns `null` instead of throwing — and the test failure you get ("unexpected null") won't point at WireMock as the cause. Keep stub bodies realistic (a full `UserAggregateMapper.toXML(...)` or at least a string clearly over 32 chars).

4. **Simulating success vs. failure from the "same" endpoint = two stubs differentiated by request body, not two WireMock instances.** The real test needs to prove wrong-password credentials are rejected. It registers *two* stubs on the identical URL, distinguished only by `.withRequestBody(equalToXml(...))`:
   - correct-password body → `willReturn` a real `UserAggregate` XML (200 + success path)
   - wrong-password body → `willReturn` a body containing the literal substring `"logonFailed"` (this is what `CommandVerifyUserCredential.dealWithResponse` greps for to throw `AuthenticationFailedException` — see line ~38 of that class: `if (response.contains("logonFailed")) throw new AuthenticationFailedException(...)`)

   This is the pattern to reuse any time you need "same endpoint, different simulated outcome depending on what was sent" — register multiple stubs on one URL and let `withRequestBody` do the dispatching, instead of reconfiguring the server between calls.

5. **`equalToXml` is exact-match brittle.** The stub matches the *whole* serialized XML body (`userCredential.toXML()` or `userCredentialXmlWrongPassword`). If the mapper's output changes (field order, added fields, whitespace), the stub stops matching and you get a 404-shaped failure, not a clear assertion diff. If you're testing a case where exact body equality is too fragile, prefer `equalToXml(..., true)` variants, `matchingXPath(...)`, or a looser WireMock body matcher instead of copying `equalToXml` verbatim — but be aware the existing example uses exact match, so that's the baseline to deviate from deliberately, not by accident.

6. **Always `wireMockServer.stop()` in a `finally`.** The example wraps the whole body in `try/finally` specifically so a failed assertion doesn't leak the server/port across tests.

## When this applies vs. when it doesn't

- Applies: unit-testing any `Command*`/client class's HTTP interaction with UAS/UIB where you control both the request shape and the desired response, and don't want a running UAS instance.
- Doesn't apply: true integration/system tests that require a live, configured UAS — those follow the `SystemTestBaseConfig` + `@Disabled` + `isSystemTestEnabled()` gating style instead (see `CommandCheckApplicationCredentialInUASTest`), which is a different skill's territory, not this one.
