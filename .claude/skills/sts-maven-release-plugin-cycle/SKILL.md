---
name: sts-maven-release-plugin-cycle
description: Explains the paired "[maven-release-plugin] prepare release" / "prepare for next development iteration" commits that Jenkins pushes straight to the STS history, what each one actually changes in pom.xml, and why the <scm><tag> value you see on disk is not trustworthy. Use this before hand-editing pom.xml's <version> or <scm><tag>, before rebasing, cherry-picking, or squashing a branch across one of these commit pairs, or when trying to figure out which git tag a given SNAPSHOT or release jar actually corresponds to.
---

# STS maven-release-plugin cycle

STS's git history is threaded with commit pairs like this (real example from
`git log`):

```
b98ce0c1 [maven-release-plugin] prepare for next development iteration
693bf255 [maven-release-plugin] prepare release SecurityTokenService-2.31.54
```

Both are authored by `Jenkins <jenkins@ip-172-31-26-66....>`, both touch only
`pom.xml`, and both are exactly a 2-line diff (`+2 -2`). They are produced by a
single Jenkins-driven `mvn release:prepare` run, not by a developer, and they
land directly on the branch Jenkins released from.

## What each commit actually changes

**"prepare release `SecurityTokenService-X.Y.Z`"** (e.g. `693bf255`):
```diff
-    <version>2.31.54-SNAPSHOT</version>
+    <version>2.31.54</version>
...
-        <tag>SecurityTokenService-2.31.33</tag>
+        <tag>SecurityTokenService-2.31.54</tag>
```
This is the commit the release tag actually points at — verified with
`git rev-list -n1 SecurityTokenService-2.31.54`, which resolves to this exact
SHA, not the "next development iteration" commit that follows it.

**"prepare for next development iteration"** (e.g. `b98ce0c1`, the very next
commit):
```diff
-    <version>2.31.54</version>
+    <version>2.31.55-SNAPSHOT</version>
...
-        <tag>SecurityTokenService-2.31.54</tag>
+        <tag>SecurityTokenService-2.31.33</tag>
```

## The gotcha: `<scm><tag>` does not track reality

Look at that second hunk again: the "next development iteration" commit does
not clear or advance the `<tag>` element — it resets it to the literal string
`SecurityTokenService-2.31.33`. This isn't a one-off; it's every single cycle.
Checking consecutive pairs back through 2.31.48–2.31.54 confirms the pattern
is identical each time:

```
0efb54bf  <tag>2.31.53</tag> -> <tag>2.31.33</tag>
8c115b41  <tag>2.31.52</tag> -> <tag>2.31.33</tag>
aa27f0d9  <tag>2.31.51</tag> -> <tag>2.31.33</tag>
4bf5c8ac  <tag>2.31.50</tag> -> <tag>2.31.33</tag>
620859c3  <tag>2.31.49</tag> -> <tag>2.31.33</tag>
```

So on `master` right now, `pom.xml`'s `<scm><tag>` reads
`SecurityTokenService-2.31.33` even though the actual last release is
2.31.54+ and `git tag` lists real, correctly-named tags all the way up
(`SecurityTokenService-2.31.50` ... `2.31.54`, going back to `2.6.9`). This
is almost certainly stale Jenkins-side release-plugin state (an old
`release.properties`/scm-tag default from whatever run first produced
2.31.33) being replayed on every subsequent release rather than regenerated.

**Consequence:** never trust `pom.xml`'s `<scm><tag>` to tell you the current
or most recent release. It is cosmetic noise written by automation, not a
pointer anyone reads. To find what was actually released and when, use
`git tag` / `git tag --points-at <sha>` / `git rev-list -n1 <tag>`, not the
pom.

## What NOT to hand-edit around a release pair

- **Don't "fix" the stale `<tag>` value.** It looks wrong (pointing at an
  ancient 2.31.33), but correcting it manually just creates a merge/rebase
  conflict with the next automated cycle, which will stomp it back to
  `2.31.33` anyway. It's not load-bearing for anything downstream — the Nexus
  artifact and the git tag are both already correctly named by the time this
  commit lands.
- **Don't manually bump `<version>` on a feature branch** if that branch will
  land before the next Jenkins release. Both release-plugin commits touch
  the exact same two lines (`<version>` and `<scm><tag>`); a feature branch
  that also edits them is guaranteed to conflict on rebase/merge, for no
  benefit — the next `prepare release` / `prepare for next development
  iteration` pair will overwrite whatever you set.
- **Don't rebase or cherry-pick across a release pair expecting the tag to
  follow.** The published tag points at the *first* commit of the pair
  (`prepare release ...`), not the second. If you rewrite history that
  includes that commit (e.g. interactive rebase, squash), the existing
  pushed tag becomes orphaned from your rewritten branch — it still exists
  and still resolves (so already-published Nexus artifacts are unaffected),
  but `git describe`/ancestry-based tooling run from your new HEAD will no
  longer see it as a predecessor. Treat these pairs as commits to rebase
  *onto*, not *through*.
- **Don't squash a release pair together, or drop one half.** They're
  intentionally two separate commits (release version, then next-SNAPSHOT
  version) — squashing them is harmless to the build but destroys the
  1:1 correspondence between "prepare release" commits and published tags
  that `git tag --points-at` relies on.

## Tag naming convention

Tags are `SecurityTokenService-<version>` (artifactId + version, no `v`
prefix) — confirmed from `git tag` output spanning `SecurityTokenService-2.6.9`
through `SecurityTokenService-2.31.54`. This matches `${project.artifactId}` +
`-` + `${project.version}`, the maven-release-plugin default `tagNameFormat`
(STS doesn't override it — there's no `maven-release-plugin` `<configuration>`
block in STS's own `pom.xml`; the behavior comes from the inherited
`no.cantara.emi:parent` POM).

## Nexus side: snapshot vs. release repositories

`README.md`'s `update_service.sh` example resolves the two differently:

- Release: `http://mvnrepo.cantara.no/content/repositories/releases/net/whydah/token/SecurityTokenService/<version>/SecurityTokenService-<version>.jar`
- Snapshot: `http://mvnrepo.cantara.no/content/repositories/snapshots/net/whydah/token/SecurityTokenService/` — resolved via `maven-metadata.xml`, **always the latest snapshot build regardless of what version string you pass in**. The README calls this out explicitly: specifying a SNAPSHOT "version" in that script is cosmetic; it always fetches whatever the current `-SNAPSHOT` HEAD built to.

So a `-SNAPSHOT` pom version (the normal state between releases, e.g. the
current `2.31.55-SNAPSHOT`) means "whatever Jenkins last built from this
branch," not a pinned artifact — another reason not to chase the exact
`-SNAPSHOT` number as if it were meaningful on its own.
