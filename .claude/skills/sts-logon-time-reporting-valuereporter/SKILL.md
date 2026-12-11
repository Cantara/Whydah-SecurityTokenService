---
name: sts-logon-time-reporting-valuereporter
description: Explains the two separate, independently-wired metrics/observability paths in Whydah-SecurityTokenService — the USS logon-time reporter (LogonTimeReporter) and the org.valuereporter.agent activity feed (UserSessionObservedActivity + MonitorReporter) — including their config keys, failure modes, and dead/misleading fields. Use when adding a new tracked user-session event, debugging why USS or Valuereporter isn't receiving data, or touching AuthenticatedUserTokenRepository/UserTokenResource/ServiceStarter metrics wiring.
---

# STS logon-time reporting & Valuereporter activity feed

STS emits user-activity telemetry through **two unrelated subsystems**. They are easy to
confuse because both fire from the same call sites in `AuthenticatedUserTokenRepository`
and `UserTokenResource`, but they have separate config, separate transport, and separate
failure modes.

| | USS reporter | Valuereporter agent |
|---|---|---|
| Entry point | `AuthenticatedUserTokenRepository.logonReporter.update(UserToken)` | `MonitorReporter.reportActivity(ObservedActivity)` |
| Class | `net.whydah.sts.util.LogonTimeReporter` | `net.whydah.sts.user.statistics.UserSessionObservedActivity extends org.valuereporter.activity.ObservedActivity` |
| Transport | raw HTTP POST via `HttpConnectionHelper` | `valuereporter-agent` lib (`org.valuereporter.client.activity.ObservedActivityDistributer`) |
| Started from | static initializer of `AuthenticatedUserTokenRepository` | `ServiceStarter.startServer()` |
| Config keys | `uss.url`, `uss.accesstoken` | `valuereporter.host`, `valuereporter.port`, `valuereporter.activity.batchsize`, `valuereporter.activity.postintervalms` |

## USS reporter (`LogonTimeReporter`)

`src/main/java/net/whydah/sts/util/LogonTimeReporter.java`. One instance, held as
`AuthenticatedUserTokenRepository.logonReporter` (built in that class's static block,
line ~63, from `uss.url`/`uss.accesstoken`).

- `update(UserToken)` copies a handful of fields into a `UserIdentity` and offers it onto an
  **unbounded `LinkedList` queue** (`_queues`), then calls `reportToUSS()`.
- `reportToUSS()` is guarded by a plain `boolean executing` flag (not `volatile`, no lock) —
  if a batch is already running, the call is a no-op. It submits one task to a
  `newFixedThreadPool(1)` executor that drains **up to `BATCH_UPDATE_SIZE = 10`** items and
  POSTs them as JSON to `{uss.url with trailing / stripped}/api/{uss.accesstoken}/update`.
- There is **no scheduler**. `logontime_update_scheduler` and
  `UPDATE_CHECK_INTERVAL_IN_SECONDS = 30` are declared but never used anywhere in the class —
  this used to be poll-based and no longer is. Draining is purely reactive: it only happens
  when `update()` is called. **Consequence:** if more than 10 logons queue up faster than the
  single-threaded executor drains them, the overflow sits in the queue until *another* call to
  `update()` happens to trigger a fresh drain — there is nothing that flushes a stale backlog on
  its own.
- Only two call sites feed it: `addUserToken()` (line ~405) and `renewUserToken()` via
  `updateUserToken()` (line ~307), both in `AuthenticatedUserTokenRepository`.
- If `uss.url` is ever unset, `USS_URL.replaceFirst(...)` NPEs inside the executor task — but
  that's swallowed by the task's own `catch (Exception e)` (logs + `e.printStackTrace()`), so
  the failure is silent apart from log noise; it won't surface at request level or in ServiceStarter.

**Config gotcha:** the properties actually loaded at runtime come from the classpath resource
`src/main/resources/securitytokenservice.{DEV,TEST,TEST_LOCALHOST,PROD}.properties`
(`AppConfig.loadFromClasspath`). There are **separate, stale files with the same names at the
repo root** (`securitytokenservice.DEV.properties`, `.TEST.properties`) that are shorter,
differently-encoded (ASCII vs ISO-8859), and do **not** contain `uss.url`/`uss.accesstoken` —
don't edit those expecting it to affect the running service. Also worth knowing:
`uss.url` is the literal same value (`https://whydahdev.cantara.no/uss/`) in DEV, TEST,
TEST_LOCALHOST *and* PROD — there's no separate prod USS endpoint checked into this repo.

## Valuereporter agent (`UserSessionObservedActivity` / `MonitorReporter`)

`src/main/java/net/whydah/sts/user/statistics/UserSessionObservedActivity.java`:

```java
public class UserSessionObservedActivity extends ObservedActivity {
    public static final String USER_SESSION_ACTIVITY = "userSession";
    private static final String USER_SESSION_ACTIVITY_DB_KEY = "userid"; // declared, unused

    public UserSessionObservedActivity(String userid, String usersessionfunction, String applicationtokenid) {
        super(USER_SESSION_ACTIVITY, System.currentTimeMillis());
        String applicationid = AuthenticatedApplicationTokenRepository.getApplicationIdFromApplicationTokenID(applicationtokenid);
        put("userid", userid);              // note: literal "userid", not USER_SESSION_ACTIVITY_DB_KEY
        put("usersessionfunction", usersessionfunction);
        put("applicationtokenid", applicationtokenid);
        put("applicationid", applicationid);
    }
}
```

`USER_SESSION_ACTIVITY_DB_KEY` is dead — `put("userid", ...)` hardcodes the string instead of
referencing it, so renaming that constant does nothing. If you add a new field, follow the
pattern that's actually executed (literal string in `put`), not the unused constant.

Every construction does a synchronous lookup of `applicationid` from `applicationtokenid` via
`AuthenticatedApplicationTokenRepository.getApplicationIdFromApplicationTokenID()` — cheap
in-memory map lookup today, but it means this activity object can't be built off-thread from
the application-token context without that repository being populated first.

**Where it's fired** (grep `new UserSessionObservedActivity(` to find all current
`usersessionfunction` values — as of this writing there are 7, all in
`AuthenticatedUserTokenRepository.java` and `UserTokenResource.java`):

| `usersessionfunction` | Fired from |
|---|---|
| `userSessionAccess` | `getUserToken()`, `getUserTokenByUserName()` |
| `userSessionVerification` | `verifyUserToken()` |
| `userSessionRenewal` | `renewUserToken()` |
| `userSessionCreatedByPassword` / `userSessionCreatedByPin` | `addUserToken()` |
| `userSessionRemoved` | `removeUserToken()` |
| `userCreated` | `UserTokenResource` (`createAndLogOnUser`, `createAndLogOnPinUser`) |

Every one of these ends with `MonitorReporter.reportActivity(observedActivity)` — a static
fire-and-forget call into the agent, which does its own internal batching/forwarding (not the
same queue as `LogonTimeReporter`).

**Startup wiring** is in `ServiceStarter.startServer()` (top of the method, before the webapp
port is even resolved):

```java
String reporterHost = appConfig.getProperty("valuereporter.host");
String reporterPort = appConfig.getProperty("valuereporter.port");
String prefix = appConfig.getProperty("applicationname").replace(" ", "");
int cacheSize = Integer.parseInt(appConfig.getProperty("valuereporter.activity.batchsize"));
int forwardInterval = Integer.parseInt(appConfig.getProperty("valuereporter.activity.postintervalms"));
new Thread(ObservedActivityDistributer.getInstance(reporterHost, reporterPort, prefix, cacheSize, forwardInterval)).start();
```

wrapped in a `try/catch` that only `log.warn`s on failure. If any of the four
`valuereporter.*` properties is missing or non-numeric, the distributer never starts and
**every later `MonitorReporter.reportActivity()` call in the process becomes a silent no-op** —
STS itself boots and serves requests normally. If activity data isn't showing up in
Valuereporter, check this log line first (`"Started ObservedActivityDistributer(...)"` present
or the warning instead), before suspecting the call sites.

`valuereporter.host`/`port` are `localhost:4901` in DEV/TEST/TEST_LOCALHOST, and
`sso.whydah.net:4901` in PROD (`src/main/resources/securitytokenservice.*.properties`).

**Test**: `src/test/java/org/valuereporter/agent/MonitorReporterTest.java` — note the package
is `org.valuereporter.agent`, not a `net.whydah.*` package; it's STS test code deliberately
living under the library's own package name, not part of the valuereporter-agent jar itself.
Its one test (`testReporting`) is `@Disabled`: it starts its own
`ObservedActivityDistributer` against `localhost:4901` and fires 200 fake
`UserSessionObservedActivity` events, then sleeps 10s — it's a manual/integration check that
needs a real Valuereporter server listening, not something CI runs.

## When adding a new tracked event

- New USS-visible field on a user → extend `LogonTimeReporter.update(UserToken)` (it copies a
  fixed field list from `UserToken` into `UserIdentity`; nothing is forwarded automatically).
- New session/lifecycle event for Valuereporter → add a call
  `MonitorReporter.reportActivity(new UserSessionObservedActivity(uid, "yourFunctionName", applicationTokenId))`
  at the relevant point in `AuthenticatedUserTokenRepository` or `UserTokenResource`, and pick
  a `usersessionfunction` string that doesn't collide with the table above (it's a free-text
  field, not an enum — there's no central registry to check against other than grepping call
  sites).
