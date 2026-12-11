---
name: sts-kcp-manifest-maintenance
description: Explains this repo's knowledge.yaml / knowledge.yaml.sig KCP manifest, the Cantara/.github reusable sign-kcp.yml workflow that signs it on push to master, the four source packages (file/smsgw/errorhandling/util) that have no unit entry yet, and why the manifest's validated dates predate real Aug/Oct 2026 fixes. Use this when adding or editing a unit in knowledge.yaml, investigating why knowledge.yaml.sig changed shape or didn't commit after a push, or deciding whether a unit's validated date is still honest.
---

# STS KCP manifest maintenance

Covers `knowledge.yaml` + `knowledge.yaml.sig` in this repo's root and the signing
pipeline that writes the `.sig`. Not about KCP the org-wide concept — about what is
actually true of *this* manifest today (as of `updated: "2026-12-11"`, `kcp_version: "0.26"`).

## The signing pipeline, concretely

`.github/workflows/sign-kcp.yml` in this repo is a two-line caller:

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
jobs:
  sign:
    uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
    secrets: inherit
```

It only fires on a push that touches `knowledge.yaml` itself, and it's pinned to
`@main` of the org workflow — not a tagged version — so whatever the org workflow
currently does is what runs next time, not what ran last time. The real work is in
`Cantara/.github/.github/workflows/sign-kcp.yml` (reusable):

1. Checks out, skips entirely if `knowledge.yaml` is missing.
2. Runs `npx --yes "@cantara.no/kcp@${CLI_VERSION}" sign knowledge.yaml --key /tmp/kcp-signing.pem --key-id "$KEY_ID"`, with `CLI_VERSION` defaulting to `"0.29"` and `KEY_ID` to `"cantara-repos-2026"` — both overridable via `with:` inputs this repo's caller doesn't set, so it's on the org default.
3. Reads the signature straight back with `kcp render knowledge.yaml` and fails the job if that doesn't verify — signing without a read-back is exactly how this went wrong before (see below).
4. Commits `knowledge.yaml.sig` as `github-actions[bot]` with message `chore(kcp): update knowledge.yaml.sig [skip-sign]` and pushes — but only if the `.sig` actually changed.

**`CLI_VERSION` (0.29, the npm package) and `kcp_version` (0.26, the field at the top
of `knowledge.yaml`, the KCP *spec* version) are different numbers that look alike.**
Don't "fix" one by copying the other.

## The `.sig` format changed shape — know which one you're looking at

The reusable workflow's own header comment explains a real incident: it used to sign
with raw `openssl pkeyutl`, writing a **bare base64 blob** — no key id, no algorithm,
no public key, just the signature bytes. `kcp render` can't read that profile at all
and fails every such manifest with `tier=failed (unparseable signature file)`. Five
Cantara repos were stuck like that. The fix was to switch to `kcp sign`, which writes
a structured envelope instead:

```json
{ "key_id": "...", "algorithm": "EdDSA", "public_key": "<base64 DER SPKI>", "signature": "<base64>" }
```

**This repo's `knowledge.yaml.sig` is currently the old bare-blob format** — one line,
no trailing newline, nothing but base64 (`git log` shows the last real sign run was
`6f7ded3e`, 2026-07-14, by `github-actions[bot]`, replacing one bare blob with another
bare blob). The caller workflow here (`.github/workflows/sign-kcp.yml`, added
2026-05-07) hasn't changed since, but it's pinned to `@main`, and the *org* workflow
has since moved to the `kcp sign` envelope. So: the next push that touches
`knowledge.yaml` will run the current org workflow and commit a `.sig` that looks
completely different in shape (multi-field JSON instead of one base64 line). **That's
expected** — it's the fix landing on this repo for the first time, not a sign the run
broke. If you need a verified `.sig` before that happens, don't hand-roll one; let the
workflow run, and check the job's "Verify the signature we just wrote" step passed.

## Four packages exist with no `units:` entry

`knowledge.yaml` has six units (`token-service`, `user-authentication`,
`application-management`, `threat-detection`, `health`, `config`), but
`src/main/java/net/whydah/sts/` has ten direct subpackages. These four have no
corresponding unit at all:

| Path | Files | Covered by (don't duplicate) |
|---|---|---|
| `src/main/java/net/whydah/sts/file` | `FreemarkerProcessor.java`, `StaticFilesResource.java` | `sts-static-testpage-freemarker` |
| `src/main/java/net/whydah/sts/smsgw` | 7 files (`SMSGatewayCommandFactory`, `SMSGatewayConfig`, `Target365*`, `LoggingDLRHandler`, `SMSDeliveryMonitor`) | `sts-sms-pin-delivery-gateway`, `sts-sms-delivery-report-webhook` |
| `src/main/java/net/whydah/sts/errorhandling` | 8 files (`AppException*`, `GenericExceptionMapper`, `NotFoundExceptionMapper`, `ExceptionConfig`, `ErrorMessage`) | `sts-exception-mapper-precedence` |
| `src/main/java/net/whydah/sts/util` | 6 files (`HK2ServiceLocator`, `HttpConnectionHelper`, `ApplicationModelHelper`, `DelayedSendSMSTask`, `EntityUtils`, `LogonTimeReporter`) | partially: `sts-hk2-grizzly-jersey-bootstrap` (HK2ServiceLocator), `sts-uas-command-pattern` (HttpConnectionHelper) |

Real cross-package imports (checked with `grep -rh "^import net.whydah.sts" <pkg>/*.java`),
useful for filling in `depends_on` honestly instead of guessing:

- **`file`**: zero imports from any other `net.whydah.sts.*` package, and nothing
  elsewhere imports `StaticFilesResource`/`FreemarkerProcessor` either — it's reached
  via Jersey package scan, not an explicit `.register()` call (see
  `sts-hk2-grizzly-jersey-bootstrap` for that mechanism). Safe to add with **no
  `depends_on`**.
- **`errorhandling`**: imports only `config.AppConfig`. Called *from*
  `user-authentication` and `application-management`. One-directional — safe to write
  `depends_on: [config]`.
- **`smsgw`** and **`user-authentication`** import each other:
  `LoggingDLRHandler.java:89` calls `ActivePinRepository.setDLR(...)` (smsgw →
  user-authentication), while `ActivePinRepository` and `UserTokenResource` call into
  `smsgw` to actually send the PIN SMS (user-authentication → smsgw). `smsgw` also
  imports `config.AppConfig`. This is a genuine cycle, not a modeling mistake — pick
  one direction deliberately (or omit `depends_on` for `sms-gateway` and only state it
  from the `user-authentication` side) rather than inventing a clean DAG. The existing
  `threat-detection` unit already has a known wrong-arrow problem for the same reason
  (see `sts-threat-resource`) — don't add a second one.
- **`util`** imports `smsgw`, `user.authentication.ActivePinRepository`, and
  `application.{ApplicationModelFacade, AuthenticatedApplicationTokenRepository}`.
  It's in turn imported by `config.ServiceLocatorInitializationFilter` and by
  `user-authentication` (`AuthenticatedUserTokenRepository`, `UserTokenResource`) — so
  it's *also* a cycle with `user-authentication` and, transitively through `smsgw`,
  with everything above. Grab-bag utility package; don't force `depends_on` here either,
  the honest statement is "used by and uses most of the codebase."

Suggested new units (ids/paths only — write real `intent`/`triggers` text per the
existing style in `knowledge.yaml`, don't just copy this table in):

```yaml
- id: static-files
  path: src/main/java/net/whydah/sts/file
  scope: module
  # no depends_on
- id: sms-gateway
  path: src/main/java/net/whydah/sts/smsgw
  scope: module
  depends_on: [config]   # omit the user-authentication edge; see cycle note above
- id: error-handling
  path: src/main/java/net/whydah/sts/errorhandling
  scope: module
  depends_on: [config]
- id: shared-util
  path: src/main/java/net/whydah/sts/util
  scope: module
  # cycle with user-authentication; depends_on left deliberately unstated
```

## Validated dates that are now lying

All six existing units carry `validated: "2026-03-15"` — before three real fixes that
changed their actual code:

- `fc33d8eb` (2026-07-05, "bound session maps and report honest health staleness")
  touched both `health/AsyncHealthService.java` **and**
  `user/AuthenticatedUserTokenRepository.java` (the `user-authentication` unit's path).
- `098e7d0c` (2026-08-05, "make health honest about dead Hazelcast + throttle alarm
  storm") touched `health/AsyncHealthService.java`, `health/HealthResource.java`, and
  `errorhandling/GenericExceptionMapper.java`.
- `b290ee0a` (2026-10-14, "stop the hourly cleanup from loading every token into one
  heap") touched `user/AuthenticatedUserTokenRepository.java` again.

So **`health` and `user-authentication` are the two existing units whose `validated`
date is stale** relative to code that actually changed underneath them — bump both to
on-or-after 2026-10-14 (not just to today's date) when you next touch the manifest, and
say in the commit why (which fix). `config`, `token-service`, `application-management`
and `threat-detection` weren't touched by these three commits, so leave their dates
alone unless you've separately checked them.

## Workflow for actually doing this

1. Edit `knowledge.yaml`: add the new units (with real `intent`/`triggers` text, not
   the placeholders above), bump `validated` on `health`/`user-authentication`, bump
   the top-level `updated` field.
2. Commit and push to `master` through a PR, same as any other change here (per
   GIT-WORKTREE / normal repo flow) — don't hand-edit `knowledge.yaml.sig` yourself,
   it's bot-owned.
3. Watch the `Sign KCP Manifest` Action run. If its "Verify the signature we just
   wrote" step fails, don't touch `.sig` by hand — that step calling `kcp render`
   failing means something about the manifest YAML itself is unparseable to the
   current CLI version, not a signing-key problem.
4. Confirm `knowledge.yaml.sig` landed as a separate bot commit (`chore(kcp): update
   knowledge.yaml.sig [skip-sign]`) after yours — if it's the structured JSON envelope
   described above instead of a bare base64 line, that's the format fix finally
   reaching this repo, not a regression.
