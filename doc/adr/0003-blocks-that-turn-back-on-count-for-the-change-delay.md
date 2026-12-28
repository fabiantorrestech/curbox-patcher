# 3. Blocks that turn back on count for the settings change delay

Date: 2026-12-27

## Status

Proposed

## Context

The turn back on patch switches a block back on at day end when it was switched off and left off. Curbox's settings change delay holds every weaker change for a countdown, and `RestrictionComparator` decides what is weaker. It follows one rule for groups that are off: a rule that is switched off imposes nothing, so any change to it applies at once. Without a change, that rule would make the new feature easy to undo. Once a switch off has waited out the delay, the block is off, and at that moment its apps could be removed, its "turn back on" choice set to Never, or the whole block deleted, all without waiting. The block would then come back empty or not at all. Two further facts shape the design. A waiting change to the app groups stores a copy of the whole group list, which replaces the live list when it applies. And the job that would run at the day end can be held back for hours while the phone sleeps, so the check may run late.

## Decision

We will treat a block that is off but set to turn back on at day end as a rule that still holds. `RestrictionComparator` compares it like a block on a timed break: it can be turned on, left alone or made stricter at once, while emptying, loosening or deleting it waits. Giving up turning back on, through a block's own choice, the main switch or which of the two wins, waits whenever a block would stop turning back on, and is also checked against a waiting change on the other side. A block that stays off for good keeps the old rule and can be changed freely.

We will keep the time since which each off block has waited in `Settings.reenableOffSince`, outside the app groups, and turn a block on in the waiting copy of the group list as well as in the live list.

## Consequences

The feature can't be undone faster than the delay allows, and stock behavior is unchanged while the main switch is off and no block is set to Always. With the main switch on, every off block is now held by the delay, including blocks kept off on purpose; those need their own choice set to Never, which itself waits while the block still counts. Keeping the waiting times outside the groups means a waiting change never carries a stale time and the block list shows no change waiting for a block that only started to wait; the times stay on one phone, are not synced, and are emptied when a backup is restored, so a restored off block waits from the restore. Because the time is noted when a block goes off, a late check still turns on only the blocks that were off before the day end. The patch writes to the live list and to the waiting copy without going through the delay gate, which is safe only because it turns blocks on; any later change to that code has to keep it one way. The comparison now reads two settings at once (the groups and the main switch), so a future change to either side has to keep both checks in step.
