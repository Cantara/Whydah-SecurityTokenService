---
name: sts-hazelcast-partition-wide-iteration
description: Recognize and avoid cluster-wide materialization when a periodic job iterates a Hazelcast IMap (entrySet()/keySet() pulling every partition's data into one member's heap), using the usertoken-cleanup OOM fix in AuthenticatedUserTokenRepository as the worked example. Use this when a periodic/background job over a Hazelcast map is slow, GCs heavily, or OOMs — not for auth logic or health/liveness checks.
---

# Hazelcast partition-wide iteration OOM

## The failure mode

An `IMap` is partitioned across the cluster. `entrySet()` (and plain `keySet()` used as if it
were cheap) pulls **every partition's data across the network into the calling member's
heap**, all at once. On a big map this is a multi-hundred-MB-to-multi-GB spike on top of
whatever that node already holds for its own partitions. Do this in an hourly scheduled job
and you get a OOM roughly on schedule, not under load — it looks like a leak but it's a
periodic self-inflicted spike.

## Where this actually happened: `cleanUserTokenMap()`

`src/main/java/net/whydah/sts/user/AuthenticatedUserTokenRepository.java`, fixed in commit
`b290ee0a` (`fix(usertoken-cleanup): stop the hourly cleanup from loading every token into one heap`).

- `activeusertokensmap` is an `IMap<String, UserToken>`, scheduled for cleanup every
  `sts.mapcleanup.interval.minutes` (default 60) from `initializeDistributedMap()`.
- On 1881 prod (~250k tokens, 4 GB heaps) the old `for (Map.Entry<String,UserToken> e :
  activeusertokensmap.entrySet())` loop OOM-killed STS nodes about once a week per host. A
  2026-10-13 heap dump on sts-2 showed 95% byte[] held by Hazelcast `HeapData` plus 366k
  `QueryResultRow` mid-materialization — i.e. the entrySet copy itself, not application state.
- Fix: iterate `keySet()` only (keys are cheap — no values), chunk it into batches of
  `CLEANUP_BATCH_SIZE = 500`, and pull each batch's values with `getAll(batch)`:

```java
for (Set<String> batch : batches(activeusertokensmap.keySet())) {
    for (Map.Entry<String, UserToken> entry : activeusertokensmap.getAll(batch).entrySet()) {
        UserToken userToken = entry.getValue();
        if (userToken != null && !userToken.isValid()) {
            activeusertokensmap.remove(entry.getKey());
            ...
        }
    }
}
```
  `batches()` is a plain local helper (`ArrayList<Set<String>>`, no Hazelcast API) — nothing
  fancy, just caps how much comes over the wire at once.
- Same pattern applied to `active_username_usertokenids_map` right after, to sweep username
  entries whose usertokenid no longer exists.
- **Why not `localKeySet()`:** would be cheaper (no network hop for the keys this member
  already owns) but would silently cover only this node's partitions — the Hazelcast cluster
  also has non-STS members (AWS tag discovery joins it, ~15 members in prod) that own
  partitions of these maps but never run this cleanup job. `localKeySet()` would leave their
  partitions' expired tokens un-swept forever. Use the full, non-local `keySet()`.
- Regression test: `src/test/java/net/whydah/sts/user/AuthenticatedUserTokenRepositoryCleanupTest.java`
  reaches the two private static `IMap` fields via reflection and asserts expired tokens and
  orphaned username entries are removed, valid ones aren't touched.

## The same anti-pattern, NOT yet fixed elsewhere

`src/main/java/net/whydah/sts/application/AuthenticatedApplicationTokenRepository.java` still
does the un-batched `entrySet()` scan in three places over `applicationTokenMap`:
`cleanApplicationTokenMap()` (also a scheduled job — called from the same cleanup scheduler,
right after `cleanUserTokenMap()`), `getActiveApplications()`, and
`logActiveApplicationTokenIDs()`. These weren't touched by b290ee0a. The application-token map
is normally far smaller than the user-token map (one entry per logged-in *application*, not per
user session), so the blast radius is smaller today — but it's the identical shape of bug, on
a periodic job, and worth batching the same way if that map ever grows or a client with many
short-lived application sessions shows up.

## What to check when you see this pattern

1. Is the loop over `.entrySet()` or `.keySet()` on an `IMap`, not a local/plain `Map`?
2. Is it reachable from a scheduled/periodic task (`ScheduledExecutorService`,
   `scheduleWithFixedDelay`/`scheduleAtFixedRate`), not just a one-off admin call?
3. Roughly how big can the map get in prod (look for the `gridprefix`-prefixed map name, it's
   the per-environment Hazelcast map)? `IMap.size()` alone is safe — it doesn't materialize values.
4. If it needs fixing: `keySet()` (not `localKeySet()`, unless you've confirmed no other
   cluster members own partitions of that map) → chunk into batches → `getAll(batch)` per chunk.
   Mutate (`remove`) by key from inside the batch loop, same as `cleanUserTokenMap()` does.
