# Whydah-SecurityTokenService

## Purpose
The core token generation and security session management service for the Whydah IAM system. Issues UserTokens and ApplicationTokens, manages security sessions, and serves as the central authentication authority that all other Whydah components depend on.

## Tech Stack
- Language: Java 21
- Framework: Jersey 3.x, Grizzly 4.x, Google Guice 5.x
- Build: Maven
- Key dependencies: Whydah-Admin-SDK, Valuereporter-Agent, Jersey, Grizzly

## Architecture
Standalone microservice that acts as the central security token authority. Authenticates applications via application credentials, authenticates users via user credentials or tickets, and issues XML-based security tokens containing user roles and application access. Supports DEV mode with file-based token templates for testing. All other Whydah services validate tokens against STS.

## Key Entry Points
- `/tokenservice/logon` - Application logon endpoint
- `/tokenservice/user/{appTokenId}/{userTicket}/usertoken` - User token endpoint
- `/tokenservice/health` - Health check (port 9998)
- DEV mode: `t_<username>.token` files for test tokens

## Development
```bash
# Build
mvn clean install

# Run
java -jar target/SecurityTokenService-*.jar

# Verify
curl http://localhost:9998/tokenservice/health
```

## Domain Context
Central authentication authority for the Whydah IAM ecosystem. All authentication and authorization decisions flow through STS. Issues security tokens that encode user identity, roles, and application access permissions.

## Known Recurring Gotcha Classes
Recognize these failure signatures before diving into application code — each has a matching skill under `.claude/skills/` with the full diagnosis:
- **Hazelcast partition-wide iteration OOM** — a periodic/background job that does `entrySet()`/`keySet()` over a Hazelcast `IMap` pulls every partition's data into one member's heap, not just that member's local share. Slow GC / OOM on a background cleanup job over a Hazelcast map is this. See `sts-hazelcast-partition-wide-iteration`.
- **Zombie-Hazelcast health lies** — `/tokenservice/health` can return 200 while the service can't actually serve tokens, because the original check didn't probe whether Hazelcast was still a live cluster member. See `sts-health-zombie-hazelcast-and-alarm-throttling`.
- **Admin-SDK/TypeLib legal-name rejection** — a real customer name with an apostrophe or diacritic (e.g. `Mu K'Paw`, `Ánde`) gets rejected with "User authentication failed" / code 6004. STS never depends on Whydah-TypeLib directly, only transitively through Whydah-Admin-SDK's pinned version — so the fix is almost always an Admin-SDK version bump, not an STS code change. See `sts-admin-sdk-typelib-version-coupling` and `sts-renovate-dependency-automation` (a Renovate-driven Admin-SDK bump is the most common way this regresses or gets fixed).

## Multi-Port Whydah Stack Topology
**STS never runs alone.** A working Whydah deployment is several independently-deployed repos running as peer services behind one Apache/nginx reverse proxy, each on its own fixed port:

| Path | Port | Service |
|---|---|---|
| `/test` | 9990 | test app (also STS's silent fallback port if its properties file is missing/misconfigured) |
| `/useradminservice` | 9992 | UAS (Whydah-UserAdminService) |
| `/uib` | 9995 | UIB (UserIdentityBackend) |
| `/useradmin` | 9996 | UIB admin UI |
| `/sso` | 9997 | SSOLoginWebApp |
| `/tokenservice` | 9998 | **this repo** (STS) |

UIB and UAS are separate Whydah repos, not modules of this one — STS calls out to them over HTTP via the `Command*`/Hystrix pattern (`sts-uas-command-pattern`) for credential checks, while other stack components (SSOLoginWebApp, 3rd-party apps) call into STS's `/tokenservice`. Don't assume one repo's checkout, build, or running instance covers the others. See `sts-prod-deploy-apache-proxy-topology` for the full deploy picture.

## Branch Hygiene
This repo's default branch is **`master`**, not `main`. A local checkout can legitimately sit on a feature branch for days — always run `git branch --show-current` and `git fetch origin master` before trusting local state as "current." Never assume `main`/`HEAD` without checking.

## knowledge.yaml Freshness
`knowledge.yaml` (the KCP manifest) currently lags the real source tree: it has no `units:` entry for `src/main/java/net/whydah/sts/{file,smsgw,errorhandling,util}`, and its existing units' `validated` dates (2026-03-15) predate several significant fixes since. Treat it as a useful map, not an exhaustive or fully current one — see `sts-kcp-manifest-maintenance` before editing it.

## Skills
This repo has topic-specific Claude Code skills under `.claude/skills/` — see that directory for the current list (23 STS-specific skills covering the gotcha classes above plus packaging, release cycle, SMS/PIN delivery, test patterns, and more). Two broader skills give wider context and are referenced from most of the STS-specific ones:
- `whydah-sts-development` — the existing broad skill for this codebase (token lifecycle, auth flows).
- `cantara-whydah` — org-wide Whydah IAM/SSO architecture across all ~15+ Whydah repos.
