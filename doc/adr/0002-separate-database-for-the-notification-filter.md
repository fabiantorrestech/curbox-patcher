# 2. Separate database for the notification filter

Date: 2026-11-29

## Status

Proposed

## Context

The notification filter patch keeps two kinds of growing records: the notifications it took away (shown in its list for 7 days, at most 500) and counts of notifications per app, channel and day (kept 30 days, used to decide which channels to turn off). Curbox's own `AGENTS.md` says growing records belong in Room and that Room is reached only through `AppDatabase.getInstance()`. Adding tables to `AppDatabase` means raising its version number and adding a migration. This repository rebuilds every new Curbox release by applying patches on top of fresh upstream code, and upstream raises that same version number whenever it adds its own tables. Two patches, or a patch and upstream, changing the same version line conflict on every such release, and getting the numbers wrong would wipe a user's usage history, because `AppDatabase` falls back to a destructive migration. The records are written by the notification listener in the `:app_blocker_service` process and read by the screens in the main process.

## Decision

We will store the filter's records in their own Room database, `notification_filter.db` (`NotificationFilterDatabase`), opened with multi instance invalidation so writes in one process are seen in the other, and leave `AppDatabase` untouched. This knowingly departs from the `AGENTS.md` rule for this one patch.

## Consequences

The patch never touches `AppDatabase`, so upstream schema changes cannot conflict with it and cannot wipe user data through it, and the feature's data can be cleared or changed without risk to Curbox's own tables. Curbox now has two databases to reason about, and any future upstream feature that exports or clears its database will not know about the second one. Like Curbox's usage history, filtered notifications and counts are not part of the settings backup. The second database uses its own destructive fallback, so a future schema change in this patch would drop its lists and counts unless a migration is written. Moving the tables into `AppDatabase` later would need a one time copy and the version coordination this decision avoids.
