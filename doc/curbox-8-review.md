# Curbox 7 → 8: patch-by-patch comparison (read-only)

> Review of 2026-12-14 by a Claude (Fable) subagent, from reading code only; nothing was ported or run.
> Opened and confirmed separately in Curbox 8's code: grayscale still switches off a foreign filter while a group is active; Firefox's bar is found by walking but only read on events; one combined warning per app; one unlock task per group; paused apps are suspended per group; website groups move into app groups without custom fields; the old uninstall lock migration turns the change delay off if the lock was on.

Nothing was built, applied or run on a device; every statement below comes from reading code. Paths use two roots:

- `J8` = `app/src/main/java/neth/iecal/curbox` in `../curbox-android` at tag `8` (`git show 8:<path>`)
- `J7` = the same path in Curbox 7 with all 11 patches applied (`git am` on tag `7`)

**Headline:** no patch can be dropped outright. Do not install plain 8 over patched 7, even briefly: it strips every patch setting on first start and silently weakens three kinds of block (section 4).

## 1. Summary table

| Patch | Verdict | Reason | Effort | Confidence |
|---|---|---|---|---|
| firefox-url-rescan | TRIM: keep only the delayed re-read | 8 now finds Firefox's Compose address bar itself, but still reads it only when an event arrives. | S | Medium (device test may make it DROP) |
| grayscale | KEEP | 8 only stops touching grayscale when no group is active; with an active group it still switches off a filter someone else turned on. | S–M | High |
| linked-blocks | REWORK | Nothing like "same hours as" or "all apps except" exists in 8, but keyword groups (half the design) were merged into app groups. | L | High |
| notification-filter | KEEP | 8 has no notification filter; hooks are small, but "filter apps Curbox is blocking" must be redone. | M | High |
| privacy-logs | TRIM: keep crash log, script, service and timer scrubbing | Upstream #499 gates the URL and intent debug logs, but not the rest. | S | High |
| quick-browser | KEEP, with the web-app part trimmed | 8 has no Custom Tab handling; it does treat Chromium WebAPKs as their own apps, and adds launcher suspension that contradicts the feature. | M | Medium |
| service-leak | KEEP | No equivalent in 8; one line plus one new file. | S | High |
| ui-hider-watch | KEEP | 8 changed only which scripts are enabled (focus mode); event handling is unchanged. | S | High |
| unlock-gap | REWORK | Cooldown, growing wait, day end, emergency password and timeline are absent in 8, and every screen and code path it hooks was redesigned. | L | High |
| unlock-intent | TRIM + REWORK | 8 covers "wait + intent" and re-centring; the rest is absent and collides with 8's one-task rule and merged groups. | L | Medium |
| view-overlaps | REWORK, last and optional | 8 resolves app overlaps at runtime with one combined warning, so the viewer's explanations are now wrong. | M–L | Medium |

## 2. Per patch

Conflict types: (a) mechanical, (b) structural, (c) conceptual.

### firefox-url-rescan (`3737d45e`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Find Firefox's Compose address bar by walking the tree | Covered | `J8/utils/AccessibilityHelper.kt:16-18, 28-42` (cap 150 nodes, skips WebView); used for every Firefox event at `J8/trackers/WebsiteUsageTracker.kt:205-214` |
| Re-read the bar 0.8 s and 2.5 s after the last event | Not covered | No delayed read in `WebsiteUsageTracker.kt` (searched `rescan`, `postDelayed`: only the 15 s heartbeat at 65-71, which just saves). `J8/blockers/KeywordBlocker.kt:477-491` re-checks only the last URL it already saw. |
| Log scrubbing in this file (bundled in this patch) | Covered | Gated by `BuildConfig.DEBUG` at lines 148, 203, 215, 240, 390 |

- **(a)** Every hunk in `onEvent` conflicts with upstream's rewrite.
- **(c)** The patch treats any non-empty bar text as a site. 8 deliberately leaves the visit when the text is not a URL, such as Firefox's "Search" (218-223); a port must follow 8.
- **Port:** add `scheduleUrlRescan` and `rescanUrlBar` only, calling 8's `findElementById` and 8's URL filter. Drop `findNodeByIdInTree` and the log edits.

### grayscale (`eb5f880f`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Never touch grayscale with no active group | Covered, with one edge | `J8/anti_stimulants/GrayScaleFilter.kt:79, 115-116`. Edge: when the last group is paused or removed, or a focus session ends, 8 switches the filter off once, whoever turned it on (212-214, 222-228). |
| Only switch off a filter Curbox switched on | Not covered | With an active group, any app outside it gives `setGrayscale(false)`, which disables if the system filter is on (138-145). Same when Curbox itself is in front (87-90). |
| One command at a time (slow Shizuku "on" after a later "off") | Not covered | `J8/utils/MonochromeTools.kt:93-122` still fires independent commands |

- **(a)** The six replaced call sites are gone; 8 has a single choke point, `setGrayscale` (125-146), which makes the port easier.
- **(b)** 8 adds two more ways to go grey: pressing the user's accessibility shortcut (152-169) and Curbox's own overlay (171-179). The shortcut path has the same "switch off someone else's filter" problem and needs the same gate; the overlay needs none.
- **Port:** route 138-145 and `toggleThroughShortcut` through `GrayscaleOwner.request`. `GrayscaleOwnership.kt` and its tests carry over unchanged.

### linked-blocks (`8885d6ff`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| A block uses other blocks' hours | Not covered | Searched `linkedTimeGroupId`, `scheduleLink`, "TimeGroup": only the legacy migration (`J8/data/models/AppGroupConfigMigration.kt`) |
| App and keyword blocks share hours across kinds | Partly obsolete | Websites now live inside app groups (`J8/data/models/AppBlocker.kt:7-10`). Apps and sites with the same rules can simply be one group. |
| Deleted sources, overnight union, stored copy of hours | Not covered | — |
| "All apps except" mode | Not covered | Only focus mode and grayscale have an "except" mode. Stock "select all + auto-add new apps" approximates it, but without "allow apps of groups". |
| Blocker reloads on install and uninstall | Not covered | `NewAppAutoAdder.kt` is unchanged upstream |
| Change-delay rules on effective hours and apps | Not covered, and 8 adds a per-group fast path | `J8/utils/RestrictionComparator.kt:101-136` applies stricter groups one by one |

- **(b)** Four files it edits no longer exist: `CreateKeywordGroupFragment.kt`, `KeywordBlockerFragment.kt`, `KeywordBlockerViewModel.kt`, `fragment_create_keyword_group.xml`.
- **(b)** `BlockRef.KIND_KEYWORD`, the two-list `resolve(appGroups, keywordGroups)` and the comparator's cross-field check (`linkedGroups` with the other field's pending change) all assume two lists. In 8 there is one.
- **(b)** Upstream's migration builds each moved website group field by field and would drop `scheduleLink` (`J8/data/models/WebsiteGroupMigration.kt:21-34`).
- **(a)** `AppBlocker.kt`, `DataStore.kt`, `RestrictionComparator.kt`, `CreateAppGroupFragment.kt`, `AppBlockerGroupsFragment.kt`, `SelectAppsActivity.kt`, `AppUsageBreakdown.kt`, layouts, strings.
- **(c)** A group with only websites is skipped by the app blocker (`J8/blockers/AppBlocker.kt:336-337`) and handled by the keyword blocker (`J8/blockers/KeywordBlocker.kt:439-440`); both must resolve links.
- **(c)** Launcher suspension would grey out every app for an "all apps except" group (`AppBlocker.kt:527`).
- **Port:**
  - Make the resolver single-list.
  - Migrate `kind: "keyword"` refs to `"app"` (ids are preserved by upstream's migration).
  - Carry `scheduleLink` through `WebsiteGroupMigration.kt`.
  - Pass the new fields through the group constructor at `CreateAppGroupFragment.kt:179-198`.
  - Add lines to `WaitingChangeText.appGroup` (`J8/ui/views/WaitingChangeText.kt:99-113`).

### notification-filter (`5fea11c2`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Default-deny filter, list, per-type rules, reminders, counts | Not covered | The only listener is still `J8/services/ScheduledNotificationsService.kt` (hold and snooze). `ScheduledNotificationsConfig.kt` and the service are untouched upstream. |
| "Always filter apps Curbox is blocking" | Not covered, and its inputs changed | The patch re-implements block state from app groups only, using `LinkedBlocksResolver` and `LaunchableApps` (`J7/blockers/NotificationFilter.kt:184-223, 464-510`). In 8, group usage is apps plus websites. |

- **(a)** Manifest, `ReducersFragment.kt` and `fragment_reducers.xml` (same card layout, new cards around it), `RestrictionComparator.scheduledNotifications` (`J8/utils/RestrictionComparator.kt:301-310`), `ScheduledNotificationsViewModel.kt`.
- **(b)** The "blocked now" check: drop the keyword-group argument and count usage the way 8 does.
- **(c)** None found. Curbox's own new notifications (nudges, recaps) are not filtered by default, because the patch excludes Curbox's package from the launcher-icon rule (`J7/blockers/NotificationFilter.kt:343`).
- **Minor:** 8's "clear usage history" and table backup do not know about `notification_filter.db`. This is the consequence ADR 2 already accepted; 8 did bump the main database 11 → 12, which the separate file avoided.

### privacy-logs (`3ebaf072`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Stated intents kept out of logcat | Covered | `J8/anti_stimulants/MindfulMessage.kt:113` |
| Per-browser site list log | Covered (line removed) | No such log in `AllAppsUsageFragment.kt` |
| Crash log file without exception messages | Not covered | `J8/CrashLogger.kt:22, 29, 51` unchanged |
| Reel and UI hider script error text and output | Not covered | `J8/blockers/ReelScriptRunner.kt:78, 117`; `J8/blockers/uihider/UiHider.kt:147, 211, 214` |
| Service and timer error messages | Not covered | `J8/services/AppBlockerService.kt:125`; `J8/utils/TimerNotification.kt:158` |

- **(a)** Only. Drop the `MindfulMessage` and `AllAppsUsageFragment` hunks.
- Upstream's own URL logging is gone in release builds; exception objects are still logged at `WebsiteUsageTracker.kt:229, 349, 403`.

### quick-browser (`1b740ccc`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Let Custom Tabs through a blocked browser, by opener | Not covered | Searched `customtab`, `CustomTab`, `ExternalAppBrowser`: only a usage-tracking comment at `J8/utils/ActivityTimeline.kt:83-85` |
| Let installed web apps through | Partly, with different meaning | `J8/utils/WebAppResolver.kt:28-45, 76-79`: a Chromium WebAPK window is treated as the WebAPK's own package (`AppBlocker.kt:146`). It is always outside the browser's group and is blocked only if you add the web app itself to a group. Firefox web apps and non-WebAPK shortcuts are not resolved. |
| "Open in browser" from a quick window is blocked | Not covered | — |
| Cold-start wait using the usage log | Not covered | — |

- **(a)** `AppBlocker.kt` hunks, the group constructor, one comparator line, layout, strings.
- **(b)** 8 shows one warning for all groups blocking an app (`AppBlocker.kt:623-640`) and has a second entry point, `onSuspendedAppOpened` (495-503). Both need the quick-browser decision.
- **(c)** Launcher suspension (off by default; `J8/utils/LauncherSuspender.kt:42-61`): a blocked browser is suspended by Android, so no app can open a Custom Tab in it at all. Its apps are added at `AppBlocker.kt:527`.
- **(c)** The patch's "let web apps through: off" cannot be enforced for Chromium WebAPKs without overriding 8's resolver.
- **Useful for the port:** 8's usage tracking already credits Custom Tab and web-app time to the app that opened it, via the task-root package (`ActivityTimeline.kt:81-87`). That is a firmer opener signal than "the app in front before".

### service-leak (`fad7fdc4`)

- **In 8:** not covered. The only `killProcess` is in `CrashLogger.kt:42`.
- **(a)** The one-liner goes after the last cleanup at `J8/services/AppBlockerService.kt:322`.
- **Dependency:** `DeadServiceRecycler` calls `NotificationFilter.flushBeforeProcessExit()` directly, so it does not compile without the notification filter.
- **Checked:** 8 records "service was off" gaps only from 60 s (`J8/trackers/AppUsageTracker.kt:51, 131`), so a self-restart should not trigger the import prompt.

### ui-hider-watch (`0d568c57`)

- **In 8:** not covered. Covers still come off on any other app's event (`J8/blockers/uihider/UiHider.kt:160-171`) and scripts re-run only on the fixed retries (251-260).
- **(a)** Upstream's only change is focus-mode scripts in setup (92-112), which does not overlap the patch's logic. The `AppBlockerService` hunk's context includes a line from privacy-logs and upstream's new `nudges.onEvent`.

### unlock-gap (`8e463a28`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| Cooldown after an unlock ends | Not covered | Searched `cooldownMn`, `dayEnd`, `emergency`: nothing relevant |
| Wait before Proceed grows per unlock | Not covered; a different escalation exists | 8 makes adding unlock minutes harder with recent unlocks, across all groups, reset after 2 h away or on Cancel (`J8/ui/activity/WarningActivity.kt:676-695, 1453`; `J8/ui/views/HorizontalNumberPicker.kt:24-27, 135-139`). The wait itself stays fixed (304-306). |
| Day end per weekday | Not covered | — |
| One countdown including the unlock limit | Partly | 8 shows static text with minutes until a slot frees (289-298): no live countdown, no clock time |
| Live timeline in the editor | Not covered | — |
| Emergency password, n per day | Not covered | 8's escape routes differ: friend unlock, developer escape key, "lost QR/NFC, wait 5 min" (only when turning a blocker off, 950-1000) |
| Restart the wait if the screen turns off | Not covered | No `onStop` or screen handling in `WarningActivity.kt`; the timer keeps running |
| Share sheet or permission prompt is not "leaving" | Partly | 8's ghost-app list is checked at the same point (`AppBlocker.kt:161`) but only auto-learns sub-second blips (`J8/trackers/GhostAppDetector.kt:28-31`); the user can add apps by hand |
| Change-delay rules for all of the above | Not covered | — |

- **(b)** Warning screen: new card UI and step flow; the layout was replaced.
- **(b)** Editor: three-choice layout; `WarningConfigFormController.kt:255-290` builds the config field by field.
- **(b)** Settings screen: the patch reuses `AntiUninstallManager.hashPassword`, `dialog_anti_uninstall_password.xml` and five `anti_uninstall_*` strings, all deleted in 8. The hash is plain SHA-256 hex; re-implement it identically so the stored hash still works.
- **(b)** Two new gated fields need branches in every exhaustive `when`: `DataStore.kt:1041-1128`, `RestrictionComparator.kt:53-91`, `WaitingChange.kt:80-97`, `WaitingChangeText.kt:55-85`, `SettingsChangeDelayUtils.kt`.
- **(a)** `AppBlocker.kt` cooldown bookkeeping, `SettingsBackupCodec.kt`, `Settings.kt`, strings.
- **(c)** See section 3, items 1–5.

### unlock-intent (`d6da06c8`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| "Also ask for my intent" with the Wait type | Covered | Pick "Require effort → state intent": the wait still runs first, and 8 now lets that task use "choose time" (`WarningActivity.kt:304-356`; `J8/ui/fragments/main/reducers/blockertools/shared/WarningUnlockOptions.kt:124-126`; `WarningConfigFormController.kt:487-489`) |
| The same with QR, NFC, typing, math, external | Not covered, and against 8's rule | One task only: `WarningUnlockOptions.kt:128-146`; the comparator says "the warning screen asks for one task" (`RestrictionComparator.kt:459-460, 502-510`) |
| 40-character default | Not covered | Default is 1 (`J8/data/models/WarningScreenConfig.kt:33`) |
| Intent shown next to the prompt's message | Not covered | Still replaces it (`MindfulMessage.kt:205-209`) |
| Intent shown on every app of the group, and on websites | Not covered | Keyed by package (`MindfulMessage.kt:64, 112`). For website unlocks 8 sends the group id as the "package", so it never shows (`WarningActivity.kt:545-565`). |
| Gentle prompts for groups, inverted groups, block hours only | Not covered | Only `selectedApps` (`MindfulMessage.kt:182-183, 202`) |
| `{time_left_today}` | Covered under another name | `{remaining_usage}` (`J8/anti_stimulants/MindfulMessageVariables.kt:49-52`; `J8/ui/fragments/main/reducers/anti_stimulants/mindful_messages/MessageInfo.kt:23`) |
| `{block}`, `{usage_resets_in}`, `{waits_reset_in}`, block info line on the warning | Not covered | The warning message is shown raw (`WarningActivity.kt:454`) |
| Prompt re-centres when the real text arrives | Covered | Layout listener kept for the overlay's lifetime (`J8/ui/overlay/MindfulMessageOverlayManager.kt:76-88`) |
| Position preview shows the whole message | Not verified | The preview was redesigned (`MindfulMessagesFragment.kt:411-418`) |

- **(b)** Gentle Prompts screen redesigned: tokens are chips from a fixed list (`MessageInfo.kt`), with pictures and a look card. New tokens must be added to that list.
- **(b)** `selectedKeywordGroupIds` points at a list that no longer exists (the ids survive as app-group ids).
- **(b)** Warning flow: an intent after a hard challenge must fit the new challenge → time-step sequence (316-331, 1016-1037).
- **(c)** 8's combined warning adds an intent question only when the leading group has no hard challenge, on the theory that a harder task stands in for a typed reason (`J8/blockers/AppGroupOverlap.kt:56-63, 89-92`). The patch's premise is the opposite.
- **Dependencies in code:** linked-blocks (`LaunchableApps`, `LinkedBlocksResolver`, `allAppsExcept`) and unlock-gap (`UnlockGapSchedule`, `UnlockWaitSettings`).

### view-overlaps (`1de4329f`)

| Behaviour | In 8 | Evidence |
|---|---|---|
| List blocks that share apps or sites at the same time | Not covered as a screen | Stock still has only the save-time dialog for app lists (`J8/utils/AppScheduleUtils.kt:38-55`; `CreateAppGroupFragment.kt:200-216`) |
| "Whose warning shows first" and "unlocking one leaves the others" | Changed by 8 | Apps: the strictest group leads, and its warning also unlocks the simpler groups (`AppGroupOverlap.kt:28-75`; `AppBlocker.kt:411-423, 623-640`). Websites: still first in list order, no covering (`KeywordBlocker.kt:107-116`). |
| "No effect: on each open on a keyword group" | Now false | `KeywordBlocker.kt:251-252` |

- **(b)** `KeywordBlockerFragment.kt` and `fragment_keyword_blocker.xml` are deleted. One entry point remains: the menu at `J8/ui/fragments/main/reducers/blockertools/appBlocker/AppBlockerGroupsFragment.kt:244-250`.
- **(b)** `OverlapFinder` takes two lists and an `isKeywordGroup` flag.
- **(c)** Ported as is, it would tell the user things 8 no longer does.
- **Dependencies in code:** linked-blocks, unlock-gap, quick-browser, unlock-intent.

### Patch-to-patch dependencies

| Patch | Needs (code) | Needs (context lines only) |
|---|---|---|
| notification-filter | linked-blocks | — |
| service-leak | notification-filter | — |
| unlock-intent | linked-blocks, unlock-gap | — |
| view-overlaps | linked-blocks, quick-browser, unlock-gap, unlock-intent | — |
| unlock-gap | — | linked-blocks, quick-browser |
| ui-hider-watch | — | privacy-logs, service-leak |
| firefox-url-rescan | — (carries privacy edits for its file) | — |

## 3. Conceptual clashes and decisions for the user

1. **Unlock waits vs 8's combined warning.** One warning can now unlock several groups. *Recommend:* a group with unlock waits is never "covered" (treat as not simple in `AppGroupOverlap.isSimple`), and a leading group's wait is the longest of the grown waits.
2. **Two escalations.** 8 makes extra minutes heavier; the patch makes getting in slower. *Recommend:* keep both, independent.
3. **Websites inside a group with unlock waits.** Today the waits would apply to the group's apps but not its sites (`KeywordBlocker.kt:318-324` passes only the plain config). *Recommend:* apply them to both, or the site becomes the easy way in.
4. **Turning a blocker off.** 8 asks for the group's challenge first (`DisableWarningGate.kt`). *Recommend:* a running cooldown also holds this; never offer the emergency button there.
5. **Restart on screen off vs 8 keeping progress.** 8 deliberately keeps the wait when the blocked app pops back over the warning (`AppBlocker.kt:122-124`; `WarningActivity.kt:642-656`). *Recommend:* restart only on screen off or a real switch to another app.
6. **Emergency password.** 8 has other escape routes but none self-serve and capped per day. *Recommend:* keep, with its own dialog and hash.
7. **"Also ask for my intent."** *Recommend:* convert "Wait + ask intent" groups to 8's intent task on upgrade. Keep the switch only as a second step after hard challenges, and count removing it as weaker in `unlockTasks`.
8. **Gentle prompt targets after the merge.** *Recommend:* one group list covering a group's apps and sites; fold `selectedKeywordGroupIds` into it.
9. **`{time_left_today}`.** *Recommend:* alias it to `{remaining_usage}` and stop carrying a second implementation.
10. **Web apps.** *Recommend:* follow 8 for Chromium WebAPKs (block a web app by adding it to a group) and keep the patch's switch only for Firefox web apps and plain shortcuts.
11. **Quick windows vs "pause blocked apps".** *Recommend:* never suspend a browser whose group allows quick windows.
12. **Linked hours across kinds.** *Recommend:* where an app block and a site block share hours and rules, merge them into one group; keep links for blocks with different rules.
13. **Overlap viewer.** *Recommend:* defer. When rebuilt, compute "which warning shows and what it unlocks" by calling `AppGroupOverlap.leader` and `combine`, so it cannot drift from the blocker.
14. **Patch order.** Order is alphabetical by file name and already encodes dependencies by luck. *Recommend:* number the files.
15. **First 8 build.** *Recommend:* the first 8 build installed contains at least linked-blocks and unlock-gap behaviour plus all patch fields (see section 4).

## 4. Settings and data upgrade risks

**Why nothing crashes on load.** Settings are read with Gson into 8's classes (`J8/utils/DataStore.kt:58-66`). Unknown fields are ignored, and I found no field that kept its name but changed to an incompatible type. Unknown pending-change names are skipped (`DataStore.kt:1021-1024`; `SettingsChangeDelayUtils.kt:53`). The backup format is still version 1 (`J8/utils/SettingsBackupCodec.kt:24`).

**Why data is lost at once.** 8 rewrites the file on first start: the old uninstall-lock migration always runs for a file saved by 7 (`DataStore.kt:191-215`). Whatever 8's classes do not declare is gone after that write. Android will not install 7 over 8, so the only way back is uninstall and restore a backup made on patched 7.

### (i) Plain 8 over patched 7

| What | Effect | Severity |
|---|---|---|
| "All apps except" groups | Block only their old hidden app list. If that list is empty and the group has no sites, the group blocks nothing (`AppBlocker.kt:335-337`). | Silent weakening |
| Unlock waits | Cooldown, growth, day ends and "restart on screen off" vanish; only the base wait remains. Emergency password is also gone (stricter). | Silent weakening |
| "Also ask for my intent" | Dropped; unlocks stop asking. The stored length (for example 40) stays for the stock intent task. | Silent weakening |
| Linked blocks | Keep the stored copy of their hours as a fixed schedule, including former keyword groups. Not weaker on day one, but they stop following. | Drift |
| Quick browser settings | Dropped. Custom Tabs are blocked with the browser (stricter); Chromium WebAPKs get through regardless. | Mixed |
| Notification filter | Config dropped, and the stock hold mode was off while the filter was on, so every notification comes through. `notification_filter.db` is orphaned. | Lost feature |
| Gentle prompt group targets | Dropped; prompts show only on picked apps. | Lost setting |
| Patch placeholders in messages | `{intent}`, `{block}`, `{time_left_today}`, `{usage_resets_in}`, `{waits_reset_in}` appear as literal text. | Cosmetic |
| Waiting day-end or emergency changes | Skipped, then discarded once due (`DataStore.kt:908-919`). | Harmless |
| Anti uninstall was on in 7 | Upstream behaviour: the lock is released, the change delay is switched **off**, and every waiting change is applied (`DataStore.kt:199-211`). | Weakening, by upstream design |
| Usage database | 11 → 12 with a migration; the patches never touched it. | Safe |

### (ii) An 8 build carrying only some patches

- **Missing patches' fields** are stripped exactly as above on first start.
- **Fields present but screen not ported:** two places rebuild objects field by field and reset anything not passed through:
  - the group editor (`CreateAppGroupFragment.kt:179-198`): `scheduleLink`, `allAppsExcept`, `quickBrowser`
  - the warning editor (`WarningConfigFormController.kt:255-290`): unlock-wait fields, `askIntent`, `showBlockInfo`

  One save would silently turn them off. The comparator would not hold such a change unless it also knows the field.
- **Website groups moved by upstream's migration** lose `scheduleLink` unless `WebsiteGroupMigration.kt:21-34` is patched; this happens once and cannot be redone.
- **Links pointing at a former keyword group** (`kind: "keyword"`) find nothing and fall back to the last known hours, shown as "a deleted block".
- **`selectedKeywordGroupIds`** matches nothing until mapped to the merged groups.
- **Counters** in the blocker process's preferences (`gap_streak_*`, `emergency_unlock_times`) survive and are picked up again by a ported unlock-gap.

**Before upgrading:** make a backup on patched 7 and keep it.

## 5. Suggested porting order

1. **Decide** items 1–15 above, at least 1, 3, 7, 8, 10 and 15.
2. **Small and independent:** grayscale, privacy-logs (trimmed), ui-hider-watch. Then firefox-url-rescan (trimmed) after the device test in section 6.
3. **Data safety layer inside linked-blocks:** all model fields, pass-through in the two builders, the `WebsiteGroupMigration` and `BlockRef` fixes.
4. **linked-blocks** behaviour (resolver, "all apps except", comparator).
5. **notification-filter** (needs 4), then **service-leak** (needs the filter's flush hook; or make that call optional and move it up to step 2).
6. **quick-browser** (independent of 4, but shares `AppBlocker.kt` and the group editor).
7. **unlock-gap**, then **unlock-intent** (needs 4 and unlock-gap).
8. **view-overlaps** last, or drop until the others settle.

Rebase in name order on one branch so each patch's context lines match. The build already refuses to publish when a patch fails (`.github/workflows/build.yml:181-192`), so no unpatched 8 goes out by accident.

## 6. What changed in pass 3, and what stays unverified

### Verdicts that changed on re-reading

| Patch | Before | After | Why |
|---|---|---|---|
| firefox-url-rescan | KEEP | TRIM | 8 added the Compose tree walk in `AccessibilityHelper.kt`; only the delayed read is still missing |
| grayscale | DROP (release note: "no longer touches grayscale when you have no groups") | KEEP | Traced the patch's actual case, an active group plus a foreign filter: 8 still disables it |
| privacy-logs | DROP (upstream #499) | TRIM | #499 gates eight debug lines only; `CrashLogger` and the script, service and timer logs are unchanged |
| quick-browser | "8's web app support covers the web-app half" | Partly | Chromium WebAPKs with a unique name only, with opposite semantics. Also found the launcher-suspension clash and the task-root opener signal. |
| unlock-intent | "Intent is still exclusive, nothing covered" | Two parts covered | Wait + intent is native in 8; re-centring is native in 8 |
| unlock-gap (share sheet) | Not covered | Partly | 8's ghost-app check sits at the same line and can host it |
| view-overlaps | KEEP ("8 only has the save dialog") | REWORK, deferred | Found `AppGroupOverlap`, which changes what happens at runtime |

### Checked and unchanged

- **linked-blocks:** stock "select all + auto-add" is only an approximation.
- **notification-filter:** no second listener in 8; own nudges are not filtered.
- **service-leak:** no clash with the 60 s gap rule.
- **ui-hider-watch:** event handling is identical in 8.

### Needs a device (inferred from code only)

- **Firefox:** whether plain 8 already catches the first page of a link opened from another app into a cold Firefox. If yes, drop the patch.
- **Firefox Custom Tab:** whether its address bar is readable at all.
- **Chromium WebAPK:** whether the window title matches the WebAPK label on the user's browsers.
- **Web apps:** what Firefox web apps and non-WebAPK shortcuts report.
- **Launcher suspension:** behaviour with a quick-window browser and with an "all apps except" group (many apps suspended at each schedule edge).
- **Service self-restart on 8:** suspended apps stay consistent and no "missed usage" prompt appears.
- **Grayscale ownership:** behaviour through 8's accessibility-shortcut path and through the Commitment Lock bridge.
- **Gentle prompt preview:** whether it shows a multi-line message in full.
- **Restart-wait option:** how often the warning is stopped by the blocked app re-opening.
- **Compilation:** none of this was compiled, including the patches' unit tests, which reference `KeywordGroup`.
