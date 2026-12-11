---
name: sts-renovate-dependency-automation
description: What renovate.json actually scopes for this repo (the shared Cantara config plus one local override) and what to verify by hand before merging an automated dependency-bump PR — especially a Whydah-Admin-SDK bump, which can silently drag in a Whydah-TypeLib regression that rejects legal customer names. Use when reviewing or triaging a Renovate PR on Whydah-SecurityTokenService, or deciding whether an Admin-SDK/TypeLib version bump is safe to merge.
---

# STS Renovate dependency automation

`renovate.json` here is two lines of real content:

```json
{
  "extends": ["local>cantara/Cantara-Renovate-Config"],
  "packageRules": [
    { "matchManagers": ["maven"],
      "matchPackageNames": ["org.apache.maven.plugins:maven-surefire-plugin"],
      "enabled": false }
  ]
}
```

Everything else (schedule, grouping, labels, dashboard approval defaults) comes from the
shared `Cantara-Renovate-Config` preset — don't re-derive or duplicate that here; see the
global `renovate-triage` skill for the generic CI-blind-spot checklist that still applies on
top of this one (release-only workflows, build-tool before/after diffing).

## The local override: surefire is frozen, on purpose

The `packageRules` block disables Renovate entirely for
`org.apache.maven.plugins:maven-surefire-plugin`. It was added in commit `d250ebc4`
("fix surefire plugin") in the same change that pinned the plugin at `3.2.5` in `pom.xml`
and dropped the explicit `maven-compiler-plugin` version (now inherited from the parent POM).
The commit message gives no further rationale, so don't assume this was a transient pin —
treat it as deliberate: surefire runs with `-Dnet.bytebuddy.experimental=true` in its
`argLine` (needed for Mockito/ByteBuddy on JDK 21+), and a plugin bump is exactly the kind of
change that can silently break that combination without a test catching it.

**If a Renovate PR ever proposes bumping `maven-surefire-plugin` anyway**, the local override
has regressed (or Renovate is reading a stale config) — don't merge it on green CI alone;
flag it and check `renovate.json` first.

## The gotcha that actually matters: Admin-SDK bumps drag TypeLib with them

`pom.xml` pins `whydah.admin.sdk.version` (currently `3.1.8`) with a comment documenting a
real incident:

- Admin-SDK `3.1.7` pulled in `Whydah-TypeLib 3.0.15`, which rejects any legal name
  containing an apostrophe (`O'Brien`, `Mu K'Paw`) or certain diacritics, including the Sami
  given name `Ánde`. A customer with such a name could not be provisioned at all.
- Fixed in commit `cb2251e3` ("fix: raise Whydah-Admin-SDK to 3.1.8 so legal names stop being
  rejected"), which brings `TypeLib 3.0.16`: the name pattern was widened to `\p{L}\p{M}` and
  an over-strict second assertion was dropped.

STS sits in the middle of the failing path, not just a bystander: `createUserTokenByUsingASecrect`
and the other PIN/ticket-login methods in `UserTokenResource.java` (e.g. around line 2095)
catch `AuthenticationFailedException` from the Admin-SDK call and throw
`AppExceptionCode.USER_LOGIN_PIN_FAILED_6004` — `Status.NOT_ACCEPTABLE` (HTTP 406), logged as
`"getUserToken - User authentication failed"`. **This is what the regression looks like from
the outside: not a bad-credentials error, a silent create rejection for a specific name
shape.** There is no test in this repo for apostrophe/diacritic names (`grep -rl
"apostrophe\|O'Brien" src/test` returns nothing), so a future regression would not be caught
by `mvn clean install` — it has to be checked by hand.

### Before merging any Renovate PR that touches Admin-SDK, Java-SDK, or TypeLib

1. Don't trust that Admin-SDK's own version number went up far enough — check what TypeLib
   version actually resolves transitively:
   ```
   mvn dependency:tree -Dincludes=net.whydah.sso:Whydah-TypeLib
   ```
   It needs to be `>= 3.0.16`. A range or exclusion in the bump could leave an older TypeLib
   resolved even though Admin-SDK's artifact version looks newer.
2. If it is, you're fine on this specific class of regression — don't re-litigate the
   Admin-SDK/TypeLib dependency chain itself here; that's covered by the `whydah-sdk-development`
   and `cantara-whydah` skills (`TypeLib <- Java-SDK <- Admin-SDK`).
3. If you can't tell from the tree output alone, manually exercise a name with an apostrophe
   or a diacritic through `create_usertoken_by_shared_secrect` (or the PIN-login path) against
   the bumped version before merging — this repo has no automated coverage for it.

## Not Sentinel's job

`CHANGELOG.md` entries like `[5429ea7a] Sentinel auto-fix — Source: issues/slack-8b5aa7f7.txt
— Error: Update Whydah-SecurityTokenService pom.xml` are a *different* bot with a different
purpose: Sentinel reacts to a specific incident/alert fingerprint and auto-patches in
response. Renovate's PRs are routine, scheduled, version-driven bumps with no incident behind
them. Review them differently: a Sentinel auto-fix PR should be checked against "did this
actually resolve the alert it cites"; a Renovate PR should be checked against this skill (and
`renovate-triage` generically) — don't fold the two triage paths together.
