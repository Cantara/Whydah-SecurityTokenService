---
name: sts-sentinel-auto-fix-bot-commits
description: CHANGELOG.md's "Sentinel auto-fix" entries record an automated, incident-triggered bot (not Renovate, not a human) that patches STS directly from a Slack/bot alert and leaves a traceable fingerprint. Use when you see a `fix(sentinel): ... [auto]` commit, a `## [<hash>] Sentinel auto-fix` CHANGELOG block, a stray `log.info("sentinel-<fp> ...")` marker in application code, or a remote branch named `<n>/fix-<fp8>`, and need to tell what the bot actually did, confirm whether it's still live, or revert it safely.
---

# Sentinel auto-fix bot commits

Two real examples in this repo's history, both by committer `huy`:

| Commit | Fingerprint | CHANGELOG id | Touched |
|---|---|---|---|
| `289cd460` — `fix(sentinel): Update Whydah-SecurityTokenService pom.xml: [auto]` | `31c406c31fd756e2` | `[5429ea7a]` | `pom.xml` (`whydah.admin.sdk.version` 3.1.1→3.1.6, `exoreaction-slack-notification-library.version` 1.0.9→1.0.14) |
| `46bd17b4` — `fix(sentinel): :no_entry: *Environment:* PROD [auto]` | `e7f9855124e69a16` | `[5ca563f6]` | `ActivePinRepository.java` (adds `invalidPinAttemptMap` rate-limiting — see `sts-pin-login-active-pin-repository` for what that code does; this skill is only about the bot pipeline around it) |

Find them all: `git log --oneline --all --grep='\[auto\]'` or `grep -n 'Sentinel auto-fix' CHANGELOG.md`.

## Anatomy of one commit

The fix and the CHANGELOG entry land in **one single commit**, e.g.:

```
fix(sentinel): :no_entry: *Environment:* PROD [auto]

Error fingerprint: e7f9855124e69a16
Source: issues/bot-1881-0531d420.txt
```

CHANGELOG.md gets a block prepended at the top of the file (not appended):

```
## [5ca563f6] Sentinel auto-fix
- Source: issues/bot-1881-0531d420.txt
- Error: :no_entry: *Environment:* PROD
- Fingerprint: `e7f9855124e69a16`
```

**Gotcha — the bracketed CHANGELOG id is not the commit SHA.** `46bd17b4` is the real git commit that
added the `[5ca563f6]` block; `5ca563f6` doesn't exist anywhere in this repo's object history
(`git show 5ca563f6` → `unknown revision`). Same for `289cd460` / `[5429ea7a]`. Don't waste time trying
to look up the bracketed id as a commit — go by the **fingerprint** (`grep -r <fingerprint> CHANGELOG.md`
or `git log --all --grep=<fingerprint>`) or just read the commit that's adjacent to the CHANGELOG line in
`git log -p -- CHANGELOG.md`.

**The `issues/*.txt` source files never existed in this repo.** `issues/slack-8b5aa7f7.txt` and
`issues/bot-1881-0531d420.txt` are cited as `Source:` but `git log --all --diff-filter=A -- 'issues/*'`
returns nothing — they're the bot's own ephemeral alert dump (Slack message / incident-bot payload) on
whatever system runs Sentinel, not a repo artifact. Don't go looking for an `issues/` directory here;
there isn't one and there's no `.gitignore` entry for it either — it simply never gets committed.

## Inline markers left in the actual fix code

The `46bd17b4` fix also stamped the touched method bodies with a traceable log line, still present as of
this writing (3 call sites, `src/main/java/net/whydah/sts/user/authentication/ActivePinRepository.java`
lines 53, 176, 327):

```java
log.info("sentinel-e7f98551 sentinel-auto-fix [safe to remove after verification]");
```

`sentinel-e7f98551` is the fingerprint's first 8 hex chars. The comment's own wording says these are
"safe to remove after verification" — i.e. the bot expects a human to confirm the fix is good and then
clean the markers up. Nobody has: they're still in `ActivePinRepository.java` eight months later. Seeing
one of these in a file is a signal that an auto-fix landed there and has **not** been through a
post-incident human review pass, whatever the CHANGELOG says.

## Stale sentinel branches — don't assume "open branch = unfixed"

Sentinel doesn't only commit straight to a branch that gets merged; it can also push its own
fingerprint-named branch. `origin/1881/fix-31c406c3` is remote-only, **not** an ancestor of `HEAD`, and
holds its own commit (`b36a31be`, same message/fingerprint `31c406c3...` as `289cd460` but a different
SHA) that was never merged. The same fingerprint (`31c406c31fd756e2`) is already recorded in
`CHANGELOG.md` on master via `289cd460` directly. Before treating an open `<n>/fix-<fp8>`-style branch as
"a fix waiting to land," check whether its fingerprint already has a CHANGELOG entry on master — it's
likely a duplicate/superseded attempt, not a pending one.

## Reverting one safely

Because the fix + CHANGELOG entry are the same commit, `git revert <sha>` is mechanically clean on its
own. The real risk is **version churn on shared `pom.xml` properties**: Sentinel's pom-editing fixes bump
the same properties that later Renovate/janitor/human commits keep bumping independently.
`289cd460` moved `whydah.admin.sdk.version` 3.1.1→3.1.6; by current `HEAD` it's at **3.1.8**
(`9cdb5e01` → 3.1.7, then `cb2251e3` → 3.1.8). Reverting `289cd460` today wouldn't "undo" anything live —
it would try to force the version backwards past two newer bumps and conflict. Before reverting any
sentinel commit that touches `pom.xml`, diff the property it changed against the current value; if later
commits moved it further in the same direction, the sentinel commit is already superseded and there's
nothing to revert.

For a sentinel commit that touches application code instead (like `46bd17b4`), check first whether later
commits built on top of what it added (e.g. a follow-up alarm-wording or threshold change) before
reverting — see `sts-pin-login-active-pin-repository` for what `invalidPinAttemptMap` is actually doing
and whether anything downstream now depends on it existing.
