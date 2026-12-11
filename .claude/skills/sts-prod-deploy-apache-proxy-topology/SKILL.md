---
name: sts-prod-deploy-apache-proxy-topology
description: Covers how a standalone SecurityTokenService (STS) instance binds its port and context path (ServiceStarter.java), the real scripts/ install/start pattern vs. the older pattern documented in README.md, and where STS sits in the full Whydah stack's fixed port layout (9990/9992/9995/9996/9997/9998) behind a single Apache reverse proxy. Use this when standing up or debugging a PROD/TEST deployment of the whole stack, writing or fixing an Apache/nginx ProxyPass config in front of Whydah, or figuring out why STS came up on the wrong port or under the wrong URL path — not for application code changes.
---

# STS production deploy & Apache proxy topology

Deployment/ops concern only: how the already-built jar gets installed, started, and
exposed through a reverse proxy. Nothing here touches STS's internal Java code paths
(see the other `sts-*` skills for those).

## Port and context path are set in two different places

- `service.port` — read from the active `IAM_CONFIG` properties file
  (`securitytokenservice.{DEV,TEST,TEST_LOCALHOST,PROD}.properties`), all of which
  ship with `service.port=9998`.
- If that property is missing or unparseable, `ServiceStarter` silently falls back
  to port **9990**, not 9998 (`src/main/java/net/whydah/sts/ServiceStarter.java`,
  `webappPort = Integer.valueOf(appConfig.getProperty("service.port"))` wrapped in a
  try/catch that sets `webappPort = 9990` on failure). A misconfigured/missing
  properties file doesn't fail startup — it silently moves the service to 9990,
  which collides with the "test" app's port in the full-stack layout below. If STS
  answers on 9990 instead of 9998, that's the tell.
- The context path is a **hardcoded constant**, not configurable:
  `CONTEXTPATH = "/tokenservice"` (same file). The Grizzly/Jersey base URI is built
  as `"http://0.0.0.0:" + webappPort + CONTEXTPATH + "/"` — STS always binds all
  interfaces, and the path is always `/tokenservice`, regardless of properties.
- Useful log lines emitted at startup (same method) give you the exact URLs to
  smoke-test: `.../tokenservice/` (status), `.../tokenservice/health`,
  `.../tokenservice/application.wadl`, and the testpage URL when
  `testpage=enabled`.

## Two different install/start patterns exist — don't mix them

**README.md documents an older, manual pattern**: a hand-written `update_service.sh`
that resolves the latest SNAPSHOT from `mvnrepo.cantara.no` and symlinks
`SecurityTokenService.jar`, plus a `start_service.sh` that runs
`java -DIAM_MODE=PROD -Dhazelcast.config=hazelcast.xml -DIAM_CONFIG=/home/SecurityTokenService/securitytokenservice.PROD.properties -jar /home/SecurityTokenService/SecurityTokenService.jar` directly.

**The repo's actual `scripts/` directory has a newer, parameterized version of the
same pattern** — read these, not just the README, before deploying:

- `scripts/update-service.sh` — same mvnrepo-snapshot-resolution logic as the README
  version, fetching from
  `http://mvnrepo.cantara.no/content/repositories/{snapshots,releases}/net/whydah/token/SecurityTokenService`.
- `scripts/start-service.sh` — driven by env vars instead of hardcoded paths:
  - `IAM_MODE` defaults to `PROD` if unset.
  - **Two independent env vars, easy to conflate:** `Version` and `IAM_CONFIG`.
    `Version` controls which jar gets run — if it's literally the string
    `FROM_SOURCE`, the script resolves it to whatever SNAPSHOT jar it finds under
    `target/*.jar`; for any other value (including unset), it hardcodes
    `Version=SecurityTokenService.jar`. `IAM_CONFIG` only controls whether
    `-DIAM_CONFIG=$IAM_CONFIG` is appended to the `java` command — both branches
    still launch the same `$Version` jar. So forgetting to export `IAM_CONFIG` in a
    real deploy does **not** by itself cause a `target/*SNAPSHOT*.jar` to run —
    that only happens if `Version=FROM_SOURCE` is *also* exported (e.g. left over
    from a build/test script). Forgetting `IAM_CONFIG` alone just means the JVM
    starts with no `-DIAM_CONFIG` system property set, so `AppConfig` only loads
    the classpath-embedded `securitytokenservice.{IAM_MODE}.properties` and never
    layers a file-system override on top (`AppConfig.readProperties` only calls
    `loadFromFile` when the `IAM_CONFIG` system property is non-null) — a
    configuration problem, not a wrong-jar problem.
  - Passes `-Dhazelcast.config=hazelcast.xml` (relative path — must be run from the
    install dir where that file sits next to the jar) and a long list of
    `--add-opens`/`--add-exports`/`--illegal-access=warn` JVM flags left over from
    an older JDK; harmless on JDK 21 but worth knowing they're vestigial if you're
    cleaning up the start command.
- `scripts/initd_SecurityTokenService` — classic SysV init script. `do_start` calls
  `daemon --user=SecurityTokenService "/home/SecurityTokenService/start-service.sh"`
  from `/home/SecurityTokenService`; `do_stop` does `pkill -f SecurityTokenService`
  (matches on process name substring — will also kill any other process whose
  command line happens to contain that string on the same box). Sets
  `ENV_CONFIG=PROD` (note: `ENV_CONFIG`, not `IAM_MODE` — unused by
  `start-service.sh`, which reads `IAM_MODE`; this looks like a stale/unused var
  rather than something actually consumed).
- `scripts/create-service.sh` — one-time bootstrap: creates the OS user (named
  after the artifact, e.g. `SecurityTokenService`), a `su_to_<user>.sh` helper, and
  downloads a generic `update-service-template.sh` from the `Cantara/devops` repo
  if `update-service.sh` isn't already present. Only useful for a brand-new host.

## Full-stack port layout (README's Apache example)

The README's "Typical apache setup for the whole stack" section documents the fixed
port assignment across the Whydah components that make up one deployment
(STS is only one of six):

| Path prefix | Port | Component |
|---|---|---|
| `/test` | 9990 | test app (also STS's fallback port on misconfiguration — see above) |
| `/useradminservice` | 9992 | UAS (UserAdminService) |
| `/uib` | 9995 | UIB |
| `/useradmin` | 9996 | UIB admin UI |
| `/sso` | 9997 | SSOLoginWebApp |
| `/tokenservice` | 9998 | **this repo** (STS) |

```apache
<VirtualHost *:80>
        ServerName myserver.net
        ServerAlias myserver
        ProxyRequests Off
        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>
        ProxyPreserveHost on
                ProxyPass /sso http://localhost:9997/sso
                ProxyPass /uib http://localhost:9995/uib
                ProxyPass /useradminservice http://localhost:9992/useradminservice
                ProxyPass /tokenservice http://localhost:9998/tokenservice
                ProxyPass /useradmin http://localhost:9996/useradminser
                ProxyPass /test http://localhost:9990/test/
</VirtualHost>
```

Notes on reading this config (as written in README.md, not independently verified
against the other five repos):
- `/useradmin` proxies to `useradminser` (truncated, missing the trailing `vice`) —
  looks like a typo in the upstream path, present in the README as-is. If copying
  this block, decide deliberately whether to fix that or keep it matching whatever
  the UIB admin UI actually serves.
- README also notes you'll typically **not** run the whole stack on one server, and
  that UIB specifically should sit behind a tight firewall — i.e. this single-host
  layout is a dev/demo convenience, not the recommended PROD topology.
- All six ports are plain HTTP on `localhost`; TLS termination and the public
  hostname (`myuri=https://sso.whydah.net/tokenservice/` in
  `securitytokenservice.PROD.properties`) are handled entirely by Apache in front —
  STS itself never sees TLS.

## Cross-check your properties file's `myuri` against the proxy

`myuri` in the active properties file must match what's reachable *through* the
proxy, not the raw `localhost:9998`. Compare, e.g., `PROD`:

```
myuri=https://sso.whydah.net/tokenservice/
service.port=9998
useradminservice=https://sso.whydah.net/uib/useradminservice/
```

against `TEST_LOCALHOST` (no proxy in front, everything on bare localhost ports):

```
myuri=http://localhost:9998/tokenservice/
useradminservice=http://localhost:9992/useradminservice/
```

If you stand up a new environment, check these two (`myuri`, `useradminservice`)
always move together: STS's public URL and the UAS URL it calls out to both need
to describe the same side of the proxy boundary — both bare-port or both
proxied/public, never mixed.

## Hazelcast config is "off" by default

Both `src/main/resources/hazelcast.xml` (real, shipped with the jar) and
`test_hazelcast.xml` (test-only) ship with multicast, TCP-IP, and AWS discovery all
`enabled="false"`. A freshly deployed instance run with the default
`hazelcast.xml` runs as a single, non-clustered node — clustering has to be turned
on deliberately (see `sts-hazelcast-partition-wide-iteration` /
`sts-health-zombie-hazelcast-and-alarm-throttling` for what breaks once nodes *are*
joined). `start-service.sh` passes `-Dhazelcast.config=hazelcast.xml` as a relative
path, so the file has to exist in the process's working directory at startup, not
just somewhere on the classpath.
