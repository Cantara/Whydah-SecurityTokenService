---
name: sts-systemtestbase-integration-harness
description: Explains net.whydah.sso.commands.systemtestbase.SystemTestBaseConfig, the legacy system/integration-test base used by ApplicationFullTokenTest, ApplicationTokenExpiresTest, PostTest and CommandCheckApplicationCredentialInUASTest — why it lives under the old "sso" package instead of this repo's own "sts" root, why flipping its systemTest flag alone does not enable the live-network tests, and why there is no env var to turn it on. Use this when a system/integration-style test using SystemTestBaseConfig won't actually run, won't find real failures even with systemTest=true, or when deciding where new system-test infrastructure for this repo should live.
---

# SystemTestBaseConfig: the legacy system-test harness

## Where it actually lives (the naming trap)

`src/test/java/net/whydah/sso/commands/systemtestbase/SystemTestBaseConfig.java` —
package `net.whydah.sso.commands.systemtestbase`, **not** `net.whydah.sts.*`.

This repo's own package root is `net.whydah.sts` (every `src/main` class lives there —
see `ServiceStarter`, `AuthenticatedApplicationTokenRepository`, etc.). `net.whydah.sso.*`
is the namespace of the external **Whydah-Admin-SDK** dependency (`pom.xml`:
`<groupId>net.whydah.sso</groupId><artifactId>Whydah-Admin-SDK</artifactId>`) — that's
where `ApplicationCredential`, `UserCredential`, `CommandLogonApplication`,
`CommandLogonUserByUserCredential`, `SSLTool`, `ApplicationXpathHelper`, `UserXpathHelper`
etc. (all imported by `SystemTestBaseConfig`) actually come from.

`SystemTestBaseConfig` and its one sibling test,
`src/test/java/net/whydah/sso/commands/CommandCheckApplicationCredentialInUASTest.java`,
are the **only two files** under `src/test/java/net/whydah/sso`. They're local test code
for this repo, not SDK code — they just never got moved into `net.whydah.sts` when the
rest of the codebase was. If you're hunting for this repo's test infrastructure under
`net.whydah.sts.*` you won't find it; it's hiding one level up, in what looks like SDK
namespace.

## Who uses it

Four test classes construct `new SystemTestBaseConfig()` in a static `@BeforeAll`:

- `src/test/java/net/whydah/sts/application/ApplicationFullTokenTest.java`
- `src/test/java/net/whydah/sts/application/ApplicationTokenExpiresTest.java`
- `src/test/java/net/whydah/sts/PostTest.java`
- `src/test/java/net/whydah/sso/commands/CommandCheckApplicationCredentialInUASTest.java`

None of the unit tests listed in `whydah-sts-development`'s testing section
(`UserTokenTest`, `UserTokenFactoryTest`, `ApplicationTokenTest`,
`AuthenticatedUserTokenRepositoryTest`, `ServiceStarterTest`) touch it — this is a
separate, larger-scope layer: real HTTP calls against a token/UAS service instead of
in-process unit assertions.

## The two-flag trap: `systemTest=true` alone does nothing

```java
public boolean systemTest = false;
public boolean statisticsExtensionSystemTest = true && systemTest;
public boolean CRMCustomerExtensionSystemTest = true && systemTest;
```

`statisticsExtensionSystemTest` and `CRMCustomerExtensionSystemTest` are computed **once**,
as field initializers, from whatever `systemTest` is *at construction time* (`false`, since
that's the literal three lines above). They are not derived lazily and not recomputed if
you later set `config.systemTest = true` from a test.

`logOnSystemTestApplication()`, `logOnSystemTestApplicationAndSystemTestUser()`, and
`logOnSystemTestApplicationAndSystemTestUser_getTokenXML()` all gate on
`isCRMCustomerExtensionSystemTestEnabled()` — i.e. on `CRMCustomerExtensionSystemTest`,
**not** on `systemTest` directly. So to actually make any of those three methods do real
work you must set **both** public fields after construction:

```java
config.systemTest = true;
config.CRMCustomerExtensionSystemTest = true;   // also needed — not implied by the line above
```

Setting only `systemTest` leaves `CRMCustomerExtensionSystemTest` at its construction-time
`false`, and the login helpers silently return `null` with no explanation.

## No env var or system property flips this — you edit the literal

Unlike the real config properties (`ANONYMOUSTOKEN=false` in both
`securitytokenservice.DEV.properties` and `securitytokenservice.TEST.properties`, read via
`appConfig.getProperty("ANONYMOUSTOKEN")` in `UserTokenFactory`), `systemTest` has no
property/env wiring at all — it's a hardcoded `false` field literal. Turning system tests
on means editing the source (or setting the public field from the test), not setting an
environment variable or `-D` flag.

Don't be misled by `SYSTEST_PROPERTY_ANONYMOUSTOKEN` and
`SYSTEST_PROPERTY_fulltokenapplications` (both `public static final boolean = true`,
right next to `systemTest`) — despite the "PROPERTY" naming they are **dead constants**,
grep-confirmed to have zero other references anywhere in the codebase. They don't read
from, write to, or sync with the real `ANONYMOUSTOKEN` property, and they currently
disagree with it (`true` here vs. `false` in both `.properties` files). Don't treat them
as documentation of the real config — they're leftover scaffolding.

## Target environment default: a real shared dev server, not localhost

The constructor unconditionally calls `setRemoteTest()`, pointing at:

```
https://whydahdev.cantara.no/tokenservice/
https://whydahdev.cantara.no/useradminservice/
https://whydahdev.cantara.no/crmservice/
https://whydahdev.cantara.no/reporter/
```

with hardcoded credentials (`userName="systest"` / `password="systest42"`) and a hardcoded
`ApplicationCredential` (`TEMPORARY_APPLICATION_ID="9999"`,
`TEMPORARY_APPLICATION_NAME="Whydah-Jenkins"`). `setLocalTest()` exists
(`localhost:9998/9992/12121/4901`) but nothing calls it automatically — `ApplicationFullTokenTest`
even has it commented out (`//config.setLocalTest();`). If you flip the flags above without
also calling `config.setLocalTest()`, you're issuing real HTTP calls against the shared
`whydahdev.cantara.no` environment with these credentials, not a local instance.

It also calls `setIAMMode("TEST")`: this sets the `IAM_MODE` **system property** — but
only if the `IAM_MODE` **environment variable** isn't already set, in which case the env
var silently wins and the "TEST" value is never applied. `IAM_MODE` itself isn't read
anywhere in this repo's own `src/main` — it's consumed inside the external
Whydah-Admin-SDK (the same `net.whydah.sso.*` dependency above).

## What actually executes today, flags or no flags

- `ApplicationFullTokenTest.testValidFullTokenApplications` and
  `CommandCheckApplicationCredentialInUASTest.testCommandCheckApplicationCredentialInUAS`
  are both `@Disabled` — JUnit skips them outright, so `isSystemTestEnabled()` /
  `isCRMCustomerExtensionSystemTestEnabled()` are never even reached in a normal `mvn test`
  run, regardless of the flag state above.
- `PostTest`'s four `@Test` methods are **not** `@Disabled`; they check the raw
  `config.systemTest` field directly (not through `isSystemTestEnabled()`, so no sleep) and
  no-op since it's `false` by default — they run and pass trivially.
- `PostTest.init()` (`@BeforeAll`) unconditionally calls `serviceStarter.startServer()`
  regardless of any flag — a real embedded Grizzly/Jersey server boot on a real port (see
  the `sts-hk2-grizzly-jersey-bootstrap` skill for what that actually does), torn down in
  `@AfterAll` via `serviceStarter.stop()`. So `PostTest` has a real local server-startup
  cost on every run even though none of its test bodies do anything.
- `ApplicationTokenExpiresTest` constructs a `SystemTestBaseConfig` in `@BeforeAll` but
  never calls `isSystemTestEnabled()` or checks `systemTest` at all — its two `@Test`
  methods are plain assertions against the static `ApplicationTokenExpires.isValid(...)`,
  independent of the config. The config object there is effectively decorative.

## Recipe: actually running the live-network path

1. Remove/override the `@Disabled` on the target test (e.g.
   `CommandCheckApplicationCredentialInUASTest`), or add a new, non-`@Disabled` test using
   the same shape.
2. In `@BeforeAll` (or the test body), after `new SystemTestBaseConfig()`, set **both**
   `config.systemTest = true;` and `config.CRMCustomerExtensionSystemTest = true;` if the
   path goes through `logOnSystemTestApplication*`.
3. Decide your target: call `config.setLocalTest()` for a local
   `ServiceStarter`-booted instance, or leave the default `setRemoteTest()` only if you
   intend to hit the shared `whydahdev.cantara.no` dev environment with the hardcoded
   `systest`/`Whydah-Jenkins` credentials — and confirm those credentials are still valid
   there before relying on a failure meaning anything.
4. Remember `TIME_WAIT_BETWEEN_SYSTEMTEST = 15` (ms) is added via `Thread.sleep` inside
   `isSystemTestEnabled()`/`isCRMCustomerExtensionSystemTestEnabled()` on every call — cheap,
   but it's there if you're timing anything around these checks.
