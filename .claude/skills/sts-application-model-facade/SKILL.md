---
name: sts-application-model-facade
description: Explains how STS caches and refreshes Application *metadata* (name, security settings, full-token flag) via ApplicationModelFacade/ApplicationModelHelper, backed by the SDK's plain in-JVM ApplicationModelUtil list — not a Hazelcast map. Use this when asked where application config/metadata comes from, why it looks stale on one node but not another, why it's null right at STS startup, or how full-token-application status and per-app session timeouts are derived.
---

# STS Application Model: facade over the SDK's static list

## The core fact: this cache is NOT Hazelcast

`ApplicationModelFacade` (`src/main/java/net/whydah/sts/application/ApplicationModelFacade.java`)
looks like it belongs next to the Hazelcast-backed token repositories in this package, but it
isn't backed by Hazelcast at all. `getApplication()` / `getApplicationList()` just delegate to
`net.whydah.sso.session.baseclasses.ApplicationModelUtil` in the **Whydah-Java-SDK** dependency
(`Whydah-Java-SDK/src/main/java/net/whydah/sso/session/baseclasses/ApplicationModelUtil.java`),
which holds the data in a plain `static final List<Application> applications`, guarded by
`synchronized(applications)`. That list is:

- **Static in the SDK class**, so it's shared by every piece of code in the same JVM that links
  the SDK — not just STS's own facade.
- **Not partitioned or replicated.** Each STS node builds its own copy independently by polling
  UserAdminService (UAS); there is no cross-node consistency guarantee or distributed map.
- **Replaced wholesale, not merged**, on every refresh: `updateApplications()` does
  `applications.clear(); applications.addAll(newapplications);` under the same lock. A query
  mid-swap sees either the fully-old or fully-new list, never a partial one — but there is a
  moment where every lookup briefly blocks on that lock.

`HazelcastUtils.initWithConfigWithFallbackToDefault()` (same package) is a two-line helper that
tries a given Hazelcast `Config` and falls back to `Hazelcast.newHazelcastInstance()` on any
exception. It has exactly one caller in this repo: `AuthenticatedApplicationTokenRepository`'s
static initializer, where it backs `applicationTokenMap` / `applicationCryptoKeyMap` — **token**
storage, not application metadata. Don't let the shared package name or the "Hazelcast" in the
one-line description above mislead you: application metadata and tokens use two unrelated
caching mechanisms in this codebase.

## Refresh mechanism

`ApplicationModelFacade` has its own static scheduler, started in a static initializer the
moment the class is first loaded:

```java
app_update_scheduler.scheduleWithFixedDelay(ApplicationModelFacade::doUpdateApplicationListTask,
        5, APPLICATION_UPDATE_CHECK_INTERVAL_IN_SECONDS, TimeUnit.SECONDS); // 5s initial, then every 60s
```

`updateApplicationList()` (private) does two things each cycle:

1. Calls `AuthenticatedApplicationTokenRepository.getSTSApplicationToken()` to get STS's own
   application token, then `ApplicationModelUtil.updateApplicationList(userAdminServiceUri,
   stsApplicationToken.getApplicationTokenId())`, which hits UAS via
   `CommandListApplications` and deserializes the response with `ApplicationMapper.fromJsonList`.
2. Recomputes the **full-token application list** from scratch: walks the just-refreshed
   `Application` list collecting every `application.isFullTokenApplication() == true` ID, then
   appends anything from `AppConfig.getPredefinedFullTokenApplications()` not already present,
   and calls `AppConfig.setFullTokenApplications(fTokenList)` with the comma-joined result. This
   is the only writer of that derived list — it's not persisted, just held in `AppConfig`'s
   `fullTokenApplicationsRef`.

Because the class loads eagerly (static block, no lazy init), **touching
`ApplicationModelFacade` from a unit test starts a real background scheduler thread** that will
try to call UAS 5 seconds later unless the test environment already has UAS mocked/available.

## A real circular dependency at bootstrap

`ApplicationModelFacade.updateApplicationList()` needs an STS application token to call UAS, so
it calls `AuthenticatedApplicationTokenRepository.getSTSApplicationToken()`. But on the very
first call ever (`mySTSApplicationTokenId.equals("")`), `getSTSApplicationToken()` itself calls
`ApplicationModelFacade.getApplication(applicationId)` to decorate the new token with the STS
app's own name/security details (`updateApplicationTokenWithDetailsFromApplication`). At that
point the application list is almost certainly still empty (first scheduled refresh hasn't run
yet), so `getApplication()` returns `null`. This is handled — the decorator short-circuits with
`if (application == null) return false;` — but it means **the STS application token's
name/security fields are not populated from Application metadata on the very first token ever
minted after a cold start**; they get backfilled on the next `getSTSApplicationToken()` call
after the first UAS poll succeeds (5s later, if that poll succeeds). If you're debugging why a
freshly-started STS instance's own application token looks "bare" for the first few seconds,
this is why — it's not a bug to chase, it's the startup ordering.

## `ApplicationModelHelper`: deriving session policy from Application

`src/main/java/net/whydah/sts/util/ApplicationModelHelper.java` is the main consumer-facing API
for turning an `ApplicationTokenID`/`applicationtokenid` string into policy decisions, always via
`ApplicationModelFacade.getApplication(...)` — it never talks to `ApplicationModelUtil` directly:

- `getUserTokenLifeSpanInMilliSecondsFromApplicationTokenId(String)` — looks up the
  `ApplicationToken` from `AuthenticatedApplicationTokenRepository`, then the owning `Application`
  from the facade, then delegates to the method below. Falls back to
  `AuthenticatedUserTokenRepository.DEFAULT_USER_SESSION_EXTENSION_TIME_IN_MILLISECONDS` if either
  lookup is `null`.
- `getUserTokenLifeSpanInMilliSecondsFromApplication(Application)` — reads
  `app.getSecurity().getMaxSessionTimeoutSeconds()` (seconds) and returns it `* 1000`. **Null
  `app.getSecurity()` also falls back to the default** — this is the per-application
  session-timeout override mechanism; an app with no `security` block (or not yet in the cache)
  silently gets the platform default instead of erroring.
- `getApplicationId(ApplicationTokenID)` — same token→app lookup, but returns `null` (and logs a
  `log.warn`) instead of falling back, if either the token or the application isn't found. Note
  the asymmetry with the two methods above: this one has no default-value fallback, callers must
  handle `null`.

## Where this gets consumed

`getApplication()` is called from several unrelated call sites beyond the helper —
`UserTokenFactory` (deciding full-token vs. minimal token issuance),
`AsyncHealthService.getApplicationList().size()` (health reporting, noted inline in that file as
adding ~1s delay to unit tests), `AuthenticatedApplicationTokenRepository` (token
renewal/creation paths), and `ApplicationResource`. All of them are reading the *same* SDK-level
static list — there's exactly one application cache in the whole JVM, however many call sites
reach it.
