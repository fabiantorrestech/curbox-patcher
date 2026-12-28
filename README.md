# curbox-patcher

Builds [Curbox](https://github.com/curbox-app/curbox-android) releases (fdroid flavor) with fifteen extra patches:

- **Grayscale: Curbox only switches off a grayscale filter it switched on itself.** Filters that you or another app (such as GrayScaler+) turn on are left alone. With no grayscale groups, or all groups disabled, Curbox never changes the grayscale setting.
- **Firefox: links opened from another app are checked right away.** In stock Curbox, a link opened in Firefox from a text or chat showed its first page unblocked, and the block only came on the first tap inside the page.
- **Unlock waits: one wait to get back in, a live timeline, and an emergency password.** Per app group: a cooldown after each unlock ends ("Cooldown timer (for attempts)"), then the wait before Proceed, which grows by a set amount after each unlock up to a cap. Both start over at your "day end" time, set per weekday. The warning screen shows one countdown and the time you can get in, counting Curbox's own unlock limit when that holds you back longer. A timeline pinned at the top of Configure Warning Screen shows how your settings play out (wait, unlock, cooldown, next wait, ...) as you change them. An optional emergency password unlocks right away a few times a day. Optionally, the wait before Proceed starts over if the screen turns off, so you can't lock the phone and come back to a ready button.
- **Quick browser windows: a blocked browser still opens sign in tabs and web apps.** When an app opens a small browser window (a Custom Tab, for example to sign in to AXS or Facebook) or you open an installed web app, Curbox lets it through. The full browser window stays blocked. Per app group you choose which apps may open these windows: all apps (default), only the ones you pick, or all except the ones you pick.
- **Linked blocks: a block can use other blocks' hours, and an app group can block all apps except a few.** Give a block "Same hours as Work, Night" and it is on whenever any of those blocks is, and follows them when you change their times. App and keyword (website) blocks can use each other's hours. An app group can also block every app except the ones you allow, or except the apps in groups you pick.
- **Unlock intent: say what you're opening an app for, and see it on the gentle prompt.** Any unlock type (wait, QR, NFC, typing, math, external) can also ask for your intent (40 characters by default, you pick the number). Your intent then shows on top of the gentle prompt while the unlock lasts, next to the prompt's own message. Gentle prompts can now also target whole app groups (their apps, or all apps NOT in them) and keyword (website) groups, at any time or only during each group's block hours. The warning screen and gentle prompts can show the block's name, usage left today, and when the usage limit and the waits reset.
- **Privacy: browsing data stays out of diagnostic logs.** Crash logs and Android log messages keep only the error type and where it happened, not error messages, script output, active intents or the websites you visited.
- **Memory: frequent blocker restarts no longer crash Curbox.** Android keeps every ended blocker service in memory, so many restarts in a row (for example from automation tools that read the screen, like `uiautomator dump`) ran Curbox out of memory. The blocker process now restarts itself after three of them.
- **Warning screen: a tidier card.** The block shows as a short label with chips for when it ends and how many unlocks are left. "Waits reset" and "Next unlock" are two short lines, on the card or under **More options**, and each can be hidden (Reducers > Advanced > Unlock waits > On the warning screen). Emergency unlock and "I'm struggling" sit under More options, which opens by itself when the urge surf offer shows. When the wait ends, the breathing circle and countdown fade out, the card resizes, then the reason box fades in. While you type the reason, the card scrolls so the reason box and Proceed stay above the keyboard, and the keyboard's Done key puts it away.
- **Websites that stay open: a blocked browser can still show a few websites.** In a browser group's Quick browser windows settings, list websites (one per line, website group patterns) that the full browser may show while the group blocks it, such as a restaurant menu opened from a QR code. Curbox waits up to 3 seconds for the browser to show its address; any other website, the start page or no address brings the warning back, also when you move to another site later. Adding websites waits out the settings change delay, and a browser with allowed websites is never paused. Checked on an emulator with Firefox: the allowed site stayed open 3 of 3 times, another site was blocked 3 of 3 times, and moving from the allowed site to another one brought the warning back in about 2 seconds.
- **UI hider: covers stay up over apps that send few events.** In stock Curbox, a notification or another app's activity could take a UI hider script's covers off a quiet app such as Facebook Lite, and they stayed off until you touched the screen.
- **Notification filter: only the apps you allow can notify you.** Notifications from every other app are taken away as they arrive and kept in a list you can read any time (for 7 days), like the filter in Minimalist Phone, but without using it as your launcher. Rules per app and per type of notification, sensible defaults (people, time and money apps), a quiet count notification, reminders at times you pick, and optional filtering of apps an app group is blocking.
- **Auto Re-enable: a block you switch off comes back at day end.** A block that is switched off and left off turns back on at the next day end (the unlock waits' day end). One main switch (Reducers > Advanced > Unlock waits), plus a choice per block in its editor: main setting, always or never. A block's own choice wins by default; a setting lets the main switch decide for every block instead. Giving any of it up is a weaker change, so it waits out the settings change delay. Built as a test build, not yet checked on a phone (see its section).
- **Block Mode and Whitelist Mode, and an Allow certain websites switch.** The group editor's "What this group blocks" choice is now called Block Mode (only the apps and websites you pick) and Whitelist Mode (all apps except the ones you allow). In Block Mode, a group that blocks a browser has an **Allow certain websites** switch: off, the browser is blocked in full; on, you choose the quick windows, web apps and websites that stay open. Turning it on waits out the settings change delay. Built as a test build, not yet checked on a phone (see its section).
- **Custom wait for the settings change delay.** Next to 10 minutes, 1 hour and the other fixed waits, a **Custom** chip takes a number of minutes (1 to 2880), for example 30. Built as a test build, not yet checked on a phone.

Unofficial build, not made by the Curbox developers. Supports Curbox **8 and later**. The patches are made against Curbox 8; the builds for Curbox 6 and 7 stay under Releases. The overlap viewer is set aside in `patches-later/` until it is rebuilt for Curbox 8 (see below).

## Moving from a Curbox 7 build

Curbox 8 is a big release. Before updating:

1. **Make a backup** in Curbox (Settings, backup). Android can't go back from 8 to 7 without uninstalling, and only a backup brings your settings back then.
2. **Check the old uninstall lock.** Curbox 8 moved it into its own app, Commitment Lock. If the old lock was on, Curbox 8 itself turns off the lock **and the settings change delay**, and applies every waiting change, on its first start. Set them up again afterwards. If the lock was off, the delay stays as it was.
3. **Never install official Curbox 8 over this build**, not even for a moment. It drops every patch's settings on its first start: "all apps except" groups block nothing, unlock waits disappear, and so on.

What carries over from a Curbox 7 build to this one, checked on an emulator with a settings file that used every patch: links between blocks (links to former website groups now point at the merged group), "all apps except", quick browser openers, unlock waits, day ends and the emergency password, notification filter rules, gentle prompt groups (website groups folded in), UI hider scripts and the change delay.

## Changes for Curbox 8

Curbox 8 merged website (keyword) groups into app groups, redesigned the warning screen and its editor, and shows one combined warning when several groups block the same app. The patch sections further down were written for Curbox 7; this is what is different now.

- **Unlock waits:** new **When blocks overlap** settings (Reducers > Advanced > Unlock waits). **Take on the harder wait when blocks overlap** (on by default): a group with unlock waits is never treated as an easy group, so its warning leads and easier groups are unlocked along with it. **When two blocks with unlock waits overlap:** **The longer wait** (default), **Both waits** (cooldowns run at the same time, the waits before Proceed add up) or **The shorter wait**. Every group a combined unlock opens counts it, so each group's wait grows and its cooldown starts. A group's waits now start over at the day end **or when its block hours end**, whichever comes first (groups blocked around the clock: day end only). Waits apply to a group's websites too; two website groups on the same site show their warnings one after the other, which never waits less than the overlap rules. A group with unlock waits is never renewed along with another group's warning near the end of its unlock, so its cooldown always applies. A running cooldown also holds turning the group off. Unlock waits, like Curbox's own unlock limits, go by the phone's clock, so changing the clock can skip them. Checked on an emulator: longer 0:30, both 0:40, shorter 0:10 for waits of 0:30 and 0:10; after one unlock both groups showed a cooldown and their grown waits.
- **Unlock intent:** groups that had "Wait + also ask for my intent" now use Curbox 8's own intent task (converted on update, same length). The extra intent step stays after a hard challenge (QR, NFC, typing, math, friend, external). The intent now also shows for a group's websites. Gentle prompts target one list of groups (apps and websites), with "All apps NOT in" per group. `{time_left_today}` is now the same as Curbox 8's `{remaining_usage}`. A message made only of `{intent}` lines counts as hiding the prompt, so it waits out the settings change delay. A too short intent never uses up an unlock from the unlock limit.
- **Linked blocks:** one list of groups, so a website group can follow app group hours and the other way round without a separate list. "All apps except" groups never pause (gray out) apps through Curbox 8's **Pause blocked apps**; the warning screen still blocks them. "All apps except" groups also never let quick windows or web apps through, since their editor has no quick window row.
- **Quick browser windows:** the window's opener is read from Android's usage log (task root) where available. A browser whose group lets quick windows through is never paused. Chrome-type web apps count as their own apps, as in Curbox 8: block one by adding it to a group. The web app switch now covers Firefox web apps and home screen shortcuts only. An installed web app Curbox 8 can't tell apart counts as the browser, so it is blocked with it. When a browser is in a group that lets quick windows through and in another that blocks it fully, the full block applies at once.
- **Firefox:** Curbox 8 finds Firefox's address bar itself now; the patch only adds the two delayed re-reads.
- **Grayscale:** also covers Curbox 8's accessibility shortcut route and its "undo grayscale when the last group is paused" path.
- **Privacy:** the parts Curbox 8 already does are dropped; new Curbox 8 log lines with exception messages are scrubbed too. Curbox 8's own debug lines that logged UI hider apps and focus groups are removed, and error lines no longer name apps or groups.
- **Notification filter:** "Always filter apps Curbox is blocking" follows Curbox 8's blocker (apps plus websites in a group's usage). Curbox's own new notifications (nudges, recaps, focus sessions) still come through.
- **Overlap viewer:** set aside. Curbox 8 now picks one warning for overlapping app groups and unlocks easier groups with it, so the viewer's explanations would be wrong. It lives in `patches-later/view-overlaps.patch` and isn't built.
- **Not yet checked on a phone:** all of the above. Unit tests (411; the 2 that fail also fail on plain Curbox 8), four code reviews, and repeated emulator rounds covering blocking, overlap modes, unlock waits and cooldowns, emergency unlock, intent, websites, quick windows, all apps except, linked hours, grayscale, notification filter, UI hider covers, blocker restarts and the upgrade from a patched Curbox 7. Seen on the emulator and also in plain Curbox 8: under load the home screen sometimes lands on top of a fresh warning, so the blocked app just closes; opening it again shows the warning.

## Download

| Where | Link |
| --- | --- |
| App hub (always the newest build) | [Curbox.apk](https://github.com/fabiantorrestech/android-apps/releases/download/curbox/Curbox.apk), also listed on [fabiantorrestech.github.io/android-apps](https://fabiantorrestech.github.io/android-apps/) |
| Every build, by version | [Releases](https://github.com/fabiantorrestech/curbox-patcher/releases) (`<version>-grayscale-p<patch set>`, e.g. `6-grayscale-p4`) |
| Automatic updates | In [Obtainium](https://github.com/ImranR98/Obtainium), add `https://github.com/fabiantorrestech/curbox-patcher` |

## How it works

```
Daily at 09:00 UTC, or when you press "Run workflow"
        |
        v
1. Find the Curbox release to build ("latest" asks GitHub for the newest one)
2. Already built "<version>-grayscale-p<patch set>"?  yes -> skip the build (unless "force" is ticked); only check the app hub (step 9)
3. Download the official Curbox source code for that release
4. Apply every patches/*.patch, in name order
5. Run the grayscale patch's unit tests
6. Build the fdroid release APK and sign it with the PERSONAL key
7. Check the signer matches PERSONAL in android-apps/apps.json (stops if not)
8. Publish release "<version>-grayscale-p<patch set>" here. It becomes the Latest release, unless this repo already has a full release for a newer Curbox version; then it is published as a pre-release
9. If it is the Latest build, also replace Curbox.apk on the app hub. Before building, the run stops with an error if the `APP_HUB_TOKEN` secret is missing or no longer works. If an earlier run published the release but the hub update failed, the next run (daily or manual) sees that the hub's release title doesn't name this build and copies the published APK to the hub, without building again
```

A patch is a list of edits, like "in this file, replace this line with that one." Each new Curbox release gets a fresh copy of the official code, and the edits are applied on top. Applying only fails when Curbox itself changed the same lines a patch edits. The patches are applied in name order, each as its own commit, and they apply cleanly together on Curbox 7.

### Release names

Each release is named `<version>-grayscale-p<patch set>`, for example `6-grayscale-p4`:

- `<version>` is the Curbox release, like `6`.
- `<patch set>` counts the commits on `main` that changed `patches/`. Any patch change makes it go up by one. That only holds on `main` with its full history, so the workflow refuses to publish from another branch or a shallow checkout. Don't rewrite `main`'s history (force push): a number could repeat, and the build would be skipped as "already built".

Why: Obtainium decides there is an update when the release name changes. It can't use the app's own version, because the patches never change it (Curbox 7 is always `7-fdroid`). So a rebuild under the same name looks like no update at all. A new patch set gets a new name, so:

- Obtainium offers it as an update.
- The daily check builds it on its own, because that name isn't built yet. No **force** needed.
- Older releases stay as they are. The first releases, named `6-grayscale`, stay too.

**force** rebuilds the same name in place, so Obtainium won't notice it. Use it only to fix a broken build.

A build is published as a pre-release only when this repo already has a full (not pre-release) build of a newer Curbox version, for example a rebuild of `7` after an `8` build is out. Obtainium skips pre-releases by default, so it never offers an older Curbox as an update. Curbox 6 can no longer be rebuilt: the workflow refuses versions below 7, and the patches are made against 7.

#### One-time check in Obtainium

Releases made before this change were all named `6-grayscale`. Open Curbox in Obtainium, tap the settings (gear) icon, and check:

- **Sort method** (in the GitHub options): **Release date**. That's the default for apps added from the GitHub link. Other sort methods can't tell `6-grayscale` and `6-grayscale-p4` apart and may keep the old one.
- **Include pre-releases**: off (the default).

Then pull down to check for updates. The first `-p` release shows up as an update even if the APK is the same as the one you have.

### What the grayscale patch changes

- **New file `GrayscaleOwnership.kt`.** It holds the rules, with no Android code, and has unit tests:
  - Curbox owns the filter only after it sees the filter turn on following its own request.
  - It only switches the filter off while it owns it and the filter is still on.
  - If anything else switches the filter off, Curbox stops owning it.
  - Commands run one at a time, so a slow Shizuku "on" can't land after a later "off".
- **New file `GrayscaleOwner.kt`.** It watches the system grayscale setting and runs those rules. It stores "Curbox owns it" in a folder Android never backs up, so restoring a backup can't bring back an old value.
- **`GrayScaleFilter.kt` (Curbox's file).** Only 6 lines change: its on/off calls go through `GrayscaleOwner`. Keeping this small is what makes future releases easy to patch.
- **Known edge case:** if another app turns grayscale on within 10 seconds after a Curbox "on" that failed, Curbox treats that filter as its own.
- **Still needed in Curbox 7.** Curbox 7's "fix grayscale bugs" only makes Shizuku work from the blocker service (Shizuku multi-process support in `Curbox.kt`). `GrayScaleFilter.kt` is unchanged: stock Curbox still switches grayscale off whenever the app in front isn't in an active grayscale group, even with no groups at all. With that fix its "off" commands now actually run through Shizuku, so without this patch it fights GrayScaler+ more than before.

### What the Firefox patch changes

Only one Curbox file, `trackers/WebsiteUsageTracker.kt`, and no settings or stored data.

- **The bug.** When Firefox opens a link from another app, it fires its screen events before its address bar exists, then goes quiet. Curbox only read the address bar during those events, so it never saw the first page.
- **The fix.** After each burst of browser events, Curbox reads the address bar again, 0.8 and 2.5 seconds later. A new event restarts the wait. It only reads while that same browser is still on screen.
- **Why a tree walk.** Firefox draws its address bar with Compose, and Android's "find by id" can't see Compose tags. If that lookup fails, Curbox looks through the top 500 screen elements instead. The bar is around the 30th, so this takes a few milliseconds.
- **Checked on a phone:** 10 of 10 links opened from outside Firefox were read within about a second. Typed addresses and Chrome work as before.
- Other supported browsers get the same extra read, which changes nothing when they already reported the address.

### What the unlock waits patch changes

- **One wait model per app group** (Configure Warning Screen > Advanced > "Cooldown and growing wait"):
  - **Wait before Proceed**: Curbox's own wait setting, now the starting point.
  - **Cooldown timer (for attempts)**, in minutes: after an unlock ends, you can't start the next attempt for this long. It doesn't grow.
  - **Add to the wait before Proceed after each unlock**, in seconds, and the **longest wait before Proceed**, in minutes. Example: 30 s, +60 s, longest 5 min gives 30 s, 1:30, 2:30 … 5:00.
  - Both start over at your day end.
- **The cooldown starts when the unlock ends.** For a timed unlock that is its end time. For "on each open", it is when you leave the group's apps; opening the share sheet or a permission prompt doesn't count as leaving. A cooldown always ends by your day end.
- **One countdown on the warning screen.** While the cooldown runs, or while Curbox's own **Limit unlock frequency** is used up, Proceed is hidden and the screen says which one is holding you back, then "Then 2:30 before Proceed. You can get in at 5:47 PM." The longer of the two counts; the wait before Proceed runs after it. Under it: what the next unlock will cost.
- **Live timeline.** Configure Warning Screen has an **Unlock timeline** card pinned at the top (tap to fold it). It simulates up to 8 unlocks taken as soon as allowed: free use until the usage limit runs out, then per unlock the cooldown or unlock limit hold, the wait before Proceed and the unlock itself, with one line per unlock ("#3: cooldown 4:00, then wait 2:30, in at +26:30 for 6:00"). It updates as you change any wait, the unlock length, the unlock limit or "on each open", and shows the next day end.
- **Older settings convert on their own.** A group saved with the old growing wait (first wait, step, longest wait in minutes) reads as: cooldown = first wait, step = old step, longest wait before Proceed = wait before Proceed + old longest wait. No unlock waits less than before, so the conversion never counts as a weaker change.
- **Reducers > Advanced > Unlock waits** holds the shared settings: when each day ends (per weekday, before noon the next morning, e.g. Friday night ends at 4:00) and the emergency password with how many emergency unlocks you get per day.
- **Restart the wait if the screen turns off** (Configure Warning Screen, under "Vibrate & max brightness"; off by default). Android doesn't let an app block the power button, so this makes locking useless instead: the screen stays on while the wait before Proceed counts down, and if the screen turns off or you leave the warning, the wait starts over at its full length when you come back. The cooldown and the unlock limit are real clock time and are not affected. Turning it off is a weaker change (settings change delay).
- **Emergency unlock** opens the app for the group's normal time and skips the wait, limits and challenges. It does not make the next wait longer.
- **Settings change delay:** turning waits off, a shorter cooldown, a smaller step or a lower longest wait, moving a day end, setting a password or allowing more emergencies count as weaker changes and wait out the delay. Day ends and the emergency password are separate settings, so a stricter change to one (like removing the password) applies right away even while a day end change is waiting.
- **Stored data:** new settings fields with defaults (old backups still load): `cooldownMn`, `entryWaitStepSecs`, `entryWaitMaxSecs` and `unlockWaitModel` per warning screen; the old `unlockGap*` fields stay for converting older settings. The unlock count lives in the blocker service's own preferences, so it survives a service restart. No database change.
- **Rules in `UnlockWaitPlan`** (`UnlockGapConfig.kt`, no Android code, unit tested in `UnlockWaitPlanTest.kt`): the wait for the nth unlock, the cooldown end, when the unlock limit frees a slot, the combined status, and the timeline simulation.
- **Checked on a phone with the first version (Pixel 5, debug build):** waits of 1 then 2 minutes, countdown kept after killing the service, on each open waits start on leaving, wrong password refused, emergency unlock during a wait, day end reset, change delay holds a weaker change.

### What the quick browser windows patch changes

- **The problem.** Curbox blocks by app. A sign in tab that AXS, Ticketmaster or Facebook opens runs inside Firefox or Chrome, so it looked like the browser itself. Curbox pressed Home and closed the browser, and the sign in failed. The same happened to apps (like Bose) that flash a browser window for a moment.
- **Where.** In an app group's editor, a **Quick browser windows** row under **Select apps**. It only shows when the group holds a browser Curbox can read (Chromium browsers such as Chrome and Brave, and Firefox and its forks). It opens a dialog: let quick windows through (on by default, also for existing groups), let installed web apps through (on), and who may open quick windows (all apps, only the apps you pick, or all except the ones you pick; each list is kept).
- **How Curbox tells the screens apart.** By the window's activity class, listed in `hardcoded/QuickBrowserActivities.kt`:

  | Browser | Full window (blocked) | Quick window | Web app |
  | --- | --- | --- | --- |
  | Chromium (Chrome, Brave, ...) | `ChromeTabbedActivity` | `customtabs.CustomTabActivity` | `webapps.WebappActivity` |
  | Firefox and forks | `fenix.HomeActivity` | `fenix.customtabs.ExternalAppBrowserActivity` | the same screen, started by `WebAppLauncherActivity` |

- **The opener** is the app that was in front before the quick window. Coming back to the window from Home or Recents keeps the first opener.
- **Going to the full browser** from a quick window ("Open in Firefox") is blocked right then.
- **A browser starting cold** reports its window late (Firefox: about 1 second). Until then Curbox reads the screen the browser resumed from Android's usage log (Curbox already has usage access), checking every 0.3 seconds. A screen still unknown after 3 seconds, or one not in the table (for example a browser's first run welcome screen), gets the group's normal rules.
- **Checked on a phone (Nothing A024, Android 17, debug build with all five patches, real Curbox paused):** with "only Calculator may open": Chrome and Firefox tabs from Calculator let through; Firefox tab from Settings and Chrome tab from Clock blocked; Firefox web app (old.reddit.com shortcut) let through; full Firefox and Chrome blocked; quick tab, Home, back through Recents still let through; quick tab to full Chrome blocked. Brave not checked: its first run setup was never finished on that phone, so its tabs opened the welcome screen (blocked, as expected).
- **Settings change delay:** turning it on, allowing web apps, or letting more apps open quick windows count as weaker changes. Turning it off or narrowing the list applies right away.
- **Known gaps:** a link tapped in an allowed app opens freely, and its links can be followed inside that window. With two Firefox windows open (a web app and a sign in tab), coming back from Recents may reuse the other one's opener. Blocking the full browser also closes any quick window of that browser (stock Curbox force stops a blocked app).
- **Stored data:** one new field per app group, `quickBrowser`, with defaults (old backups and synced groups still load). No database change.
- **Files:** new `QuickBrowserGate.kt` (rules only), `QuickBrowserTracker.kt`, `QuickBrowserConfig.kt`, `QuickBrowserApps.kt`, `QuickBrowserActivities.kt`, `dialog_quick_browser.xml`; small edits to `AppBlocker.kt`, `AppGroup`, `RestrictionComparator.kt`, `CreateAppGroupFragment.kt` and its layout, `strings.xml`. The edits stay clear of the unlock waits patch, so both apply in name order.

### What the linked blocks patch changes

- **Why.** Some apps and sites (Claude, Facebook Marketplace) are useful, but too easy to open on impulse during a block. A lighter block for them should run at the same times as the main block, without setting the times twice and fixing them again every time the main block changes.
- **Hours row.** In an app group's editor (under **Schedule**) and a keyword group's editor (under **Limits**), the new row reads **Hours: own schedule** or **Same hours as Work, Night**. Tap it to pick blocks: app groups show as "Apps: …", keyword groups as "Websites: …". With several picked, the block is on whenever any of them is. While linked, Active Hours is hidden.
- **Only the hours are shared.** Each block keeps its own on/off switch, usage limit, unlocks and warning screen. Unlocking or switching off the main block does not open the linked block, and a switched off block still lends its hours.
- **One level deep.** A block that other blocks use keeps its own schedule, and a linked block can't be picked as a source, so links never chain or loop.
- **Deleted sources.** A linked block remembers each source's hours as of the last save. If a source is deleted, its own last hours keep counting (the hours row shows "a deleted block") and the other sources still follow their live times. Uncheck the deleted block in the picker to drop its hours, which waits out the settings change delay like any shorter hours.
- **Overnight hours stay whole.** Combining several sources keeps an overnight stretch (22:00 to 02:00) as one interval, so its usage limit isn't reset at midnight.
- **Stored copy of the hours.** A linked block also stores the combined hours in its own schedule. Saving either list (app or keyword groups) refreshes the copies in both. Official Curbox, restoring a backup from this build, uses this copy.
- **All apps except.** Under **Apps to block**, **Blocks: all apps except allowed ones** blocks every app with a launcher icon, in every profile, except:
  - **Allowed apps (n):** the apps you pick.
  - **Also allow apps in:** the apps of the groups you pick, whether those groups are on or off. Groups in this mode can't be picked, and neither can groups that add new apps automatically (otherwise every app you install would be allowed at once).
  - **Always open:** the home screen, the default phone app, the keyboard, Settings, System UI and Curbox.

  Newly installed apps are blocked right away (the blocker reloads its app list on every install and uninstall). The usage limit counts all blocked apps together.
- **Settings change delay.** Changes are compared on the hours and apps that actually apply. These count as weaker and wait out the delay:
  - A linked block's hours get shorter for any reason, including shortening or deleting one of its sources, even a source that is switched off.
  - Unlinking a block to shorter hours of its own.
  - Allowing more apps, including adding an app to an allowed group.
  - Turning "all apps except" off.
  - Turning it on in a way that lets through an app the group blocked before, including Curbox, the home screen, phone app, keyboard and apps without a launcher icon.

  App and keyword blocks can use each other's hours, so an edit to either list is checked against both, and again with the other list's waiting change applied. That way a change waiting on one side can't be combined with an instant change on the other to skip the delay.
- **Stored data:** new fields `scheduleLink` (app and keyword groups) and `allAppsExcept` (app groups), with defaults, so old settings and backups still load. No database change.
- **Files:** new `LinkedBlocks.kt` (models), `LinkedBlocksResolver.kt` (rules only, unit tested in `LinkedBlocksTest.kt`), `LaunchableApps.kt`, `ScheduleLinkRow.kt`, `AppGroupLinkedBlocks.kt`, `LinkedBlocksUiText.kt`. Small edits to `AppBlocker.kt`, `KeywordBlocker.kt`, `NewAppAutoAdder.kt`, `RestrictionComparator.kt`, `DataStore.kt` (`updateAppGroups`, `updateKeywordBlockerConfig`, `withFieldValue`), `AppScheduleUtils.kt`, both group editors and lists with their view models and layouts, `SelectAppsActivity.kt`, and `strings.xml`. The edits stay clear of the quick browser windows and unlock waits patches, so all patches apply in name order.
- **Known gaps:**
  - For "all apps except" groups, the mindful message group usage values and the API's group list still use the group's own app list.
  - The Quick browser windows row only shows when the group's own app list holds a browser.
  - The schedule conflict warning skips "all apps except" groups.
  - "All apps except" never blocks an installed app that offers a home screen, or the current phone app or keyboard. Making one of those apps the default gets around the block.
  - Turning "all apps except" on from a synced device checks only Curbox, Settings and System UI, not this device's home screen, phone and keyboard apps.
  - A synced device on an older build drops the new fields. That weaker change waits out the settings change delay like any other.
- **Checked:** unit tests and an fdroid build with all seven patches. Not yet checked on a phone.

### What the unlock intent patch changes

- **Why.** Stock Curbox has an "Unlock requires stating an intent" challenge, but only as its own unlock type: it can't be combined with the wait or any other challenge, its minimum is 1 character, and on the gentle prompt the intent *replaces* the prompt's message. Gentle prompts could only target single apps, not app groups or keyword (website) groups.
- **Also ask for my intent.** In Configure Warning Screen, every unlock type except **Never unlock** has a new **Also ask for my intent** switch (the stock intent challenge already asks, so it doesn't show there). The length uses the existing **Intent unlock length** setting, shown under the switch.
  - **Wait** (fixed or chosen time): after the wait, Proceed stays off until your intent is long enough.
  - **QR, NFC, typing, math:** the intent field shows next to the challenge. Do the challenge as usual; the final Proceed only goes through once the intent is long enough (it says how many characters are missing).
  - **External unlock:** the intent is checked before the other app opens, so its approval isn't wasted on a short intent.
  - A short intent never uses up one of the group's limited proceeds.
- **40 characters by default.** New groups start at 40. A group that never asked for an intent (stock Curbox stored 1) also starts at 40 when you turn the question on. You can set any number from 1 up. A group already using the stock intent challenge keeps its length.
- **The intent goes on the gentle prompt, next to its message.** While the unlock lasts:
  - In an app the prompt targets: `Your intent: …` on top, then the prompt's own message. Put `{intent}` in the message to place it yourself.
  - In an app the prompt doesn't target (or with gentle prompts off): `Your intent: …` and today's use of the app, like stock Curbox.
  - **Which screens.** An app group unlock's intent shows on every app in that group. A keyword group unlock's intent shows in any browser while it is on a website of that group.
  - **How long.** For a timed unlock, its length. For "on each open", until you leave the group's apps (the share sheet and permission prompts don't count as leaving). A new intent for the same group replaces the old one.
- **Gentle prompts for groups.** Gentle Prompts has a new **Target groups** section with **App groups (n)** and **Website groups (n)**. A picked app group gets the prompt on all its apps, and a picked keyword group gets it in any browser on a website its keywords match. Picked apps still work as before.
- **Only during the group's block hours** (switch under Target groups, off by default). Off: picked groups count at any time, whether they are on or off. On: a picked group counts only while it is switched on and inside its schedule (for keyword groups, the keyword blocker must be on too). The prompt appears and disappears by itself when the hours start or end, even while the app stays open. Picked apps and stated intents are not affected.
- **All apps NOT in a group.** After picking app groups, a second list asks, per group, whether the prompt shows on the group's apps or on **all apps NOT in** the group (every app with a launcher icon; never the home screen, keyboard, phone app, Settings or Curbox). A picked "all apps except" group now targets the apps it really blocks, not its hidden old list.
- **`{intent}` keeps your label.** "Intent: {intent}" now reads "Intent: reply to Sam" (it used to read "Intent: Your intent: reply to Sam"), and without an intent the lines holding `{intent}` are left out while the rest of the message stays. The position preview shows the whole message (it used to show only the first line), and the prompt re-centers once its real text is in, so a tall message stays on screen.
- **Block info on the warning screen and gentle prompts.** New placeholders, usable in the warning message and in gentle prompts: `{block}` (the block's name), `{time_left_today}` (usage left in the block's current hours), `{usage_resets_in}` (when that usage limit refills: the end of the block's current hours) and `{waits_reset_in}` (the next day end, when the cooldown and growing wait start over). The warning screen also shows them as one line under the message, e.g. "Work · 12m left today · usage resets in 3h 10m · waits reset in 5h 40m". **Show block info** (Configure Warning Screen > Advanced, on by default) turns that line off.
- **Settings change delay:** turning the question off, making it shorter, unpicking a target group, switching a picked group between "its apps" and "all apps NOT in it", turning off **Show block info**, or turning on "only during the group's block hours" (with groups picked) count as weaker changes and wait out the delay. Turning the question on, a longer minimum, more groups, or turning the block hours option off apply right away.
- **Stored data:** new fields with defaults, so old settings and backups still load: `askIntent` on each warning screen, and `selectedAppGroupIds`, `invertedAppGroupIds`, `selectedKeywordGroupIds` and `groupsOnlyDuringBlockHours` on the gentle prompt, and `showBlockInfo` on each warning screen. `minIntentLength` now defaults to 40 (only affects settings without the field). No database change.
- **Files:** new `StatedIntent.kt` (rules only, unit tested in `StatedIntentTest.kt`), `BlockInfo.kt` (placeholders, rules only), `BlockInfoExtras.kt`, `BlockUsage.kt` and `values/unlock_intent_strings.xml`. Small edits to `MindfulMessage.kt`, `WarningActivity.kt`, `WarningConfigFormController.kt` and its layout, the Gentle Prompts screen (`MindfulMessagesFragment.kt`, view model, layout), `MindfulMessageConfig.kt`, `WarningScreenConfig.kt`, `RestrictionComparator.kt`, and one line in `AppBlockerService.kt`. The edits stay clear of the other patches' lines, so all patches apply in name order.
- **Known gaps:**
  - Stated intents live in memory. If the blocker service restarts (for example from the memory fix), the gentle prompt stops showing them until the next unlock. The unlock itself is not affected.
  - "Block hours" means the group's schedule, whether or not its usage limit is used up yet. A linked block (linked blocks patch) uses the stored copy of its combined hours, which is refreshed whenever the app or keyword groups are saved.
  - Keyword groups match on the address the browser reports. A browser Curbox can't read gets no website prompts.
- **Checked:** unit tests and an fdroid build with all ten patches. Block info and "all apps NOT in" targets are not yet checked on a phone.

### What the overlap viewer changes

- **Why.** An app or website in several blocks is blocked if any of them blocks it, and each block keeps its own unlock, usage limit, warning and waits. Unlocking one still leaves the others blocking, and the only stock check (when saving a group) compares app groups' own app lists and skips "all apps except" groups.
- **Where.** A warning button (with the number of conflicts) at the top right of **App Pause** and **Keyword Blocker**, and **Show overlaps** in the Keyword Blocker menu.
- **By block pair** lists, conflicts first:
  - **Different rules:** two blocks block the same apps (or sites) at the same time with a different unlock type, on-each-open, unlock length, wait, cooldown, unlock limit, usage limit or quick-window setting. It says which warning shows first ("on each open" groups first, then list order, as the blocker checks them), what happens when you unlock one, and how to fix it.
  - **Allowed but still blocked:** an app allowed in an "all apps except" group that another group still blocks.
  - **Likely the same websites:** one keyword group's plain keyword matches the other's patterns (a best guess; websites are only known when visited).
  - **Same rules, paused group, settings with no effect** (on-each-open or unlock waits on a keyword group) as plain overlaps.
  - Each card shows the shared apps or keywords, a weekly strip of the shared hours, whether one block follows the other's hours, and **Edit** buttons that open the group. **Keep both** hides a finding until either block changes. Findings that only exist in changes still waiting out the settings change delay are marked.
- **By app** lists every app in more than one block, with its blocks in the order the blocker checks them.
- **Rules in `OverlapFinder.kt`** (no Android code, unit tested in `OverlapFinderTest.kt`), plus `sharedWeeklyMinutes` in `AppScheduleUtils.kt`. **Files:** new `OverlapsFragment.kt`, `OverlapWeekView.kt`, `fragment_overlaps.xml`, `values/overlap_strings.xml`; small edits to both group lists, their layouts, the keyword blocker menu and `FragmentActivity.kt`. No stored settings; "Keep both" is a local preference.

### What the memory fix changes

- **The bug (in Curbox 7 itself, not the other patches).** Android restarts every accessibility service each time a UiAutomation client connects (`uiautomator dump`, test and automation tools). Android's own binder wrapper keeps the ended service in memory, with all of its blockers and trackers. A few hundred restarts ran the blocker process out of memory, and Curbox's crash screen covered the screen.
- **The fix.** New file `DeadServiceRecycler.kt`, plus one line at the end of `AppBlockerService.onDestroy`. After three services have ended in one process, the process stops itself right after the latest one is cleaned up. Android starts a fresh process the next time it binds the service.
- **Nothing is lost.** The trackers already save synchronously in `onDestroy`, and Android writes pending preferences to disk before the stop runs. The notification listener (notification filter) runs in the same process but gets no `onDestroy`, so the filter writes its counts and waits up to 2 seconds for list entries before the stop; only the tap actions of already saved entries (kept in memory) are lost. Normal use rarely restarts the service, so most processes never reach three.
- **Checked on a phone (Pixel 5, debug build):** 20 `uiautomator dump` calls in a row. Stock Curbox 7 kept every ended service (4 contexts grew to 24, still there after a forced GC). With the fix it stayed at 4 to 6, the service came back bound each time, and no crash.

### What the UI hider patch changes

- **The bug.** Curbox ran UI hider scripts only when an event arrived, and removed the covers on any event from another app. Facebook Lite sends one or two events per launch. So a notification (which sends an event without opening anything) took the covers off and nothing put them back. Curbox also keeps only the newest unprocessed event, so another app's event right after a launch could replace the only one Lite sent.
- **The fix.** Every window change starts a watch: Curbox reads the active window right away, a few more times over the next 4 seconds, then once a second while an app with scripts is in front. Covers come off when the window in front belongs to another app, not when another app merely sends an event. Behind the notification shade or lock screen, the watch waits up to 2 minutes for the app to come back. It stops when the screen is off or another app is in front.
- **Curbox 8 version.** The wait behind the shade or lock screen carries over when the shade or lock screen itself sends a window change, so a long look at notifications or a slow PIN unlock no longer ends it early; after the screen was off over the app, the 2 minutes count from waking. Settings writes that change no script (Curbox writes settings often) no longer restart the watch.
- **Scripts.** The once a second runs use the event type `content`, so a script that acts on `window_state` isn't triggered over and over. No settings or stored data.
- **Checked on a phone (Nothing A024, Android 17, release build p19):** 18 Facebook Lite launches (from the home screen, cold, and after Back), each checked after 5, 9 and 14 seconds: the feed and Reels tab were covered in all 54 checks. With the build before it, 13 of 25 launches lost the cover. The Friends and Search screens stayed uncovered.
- **Checked on an emulator (Android 17, debug build with all eleven patches).** A test app that sends almost no events, with a script that covers part of it:

  | | Without the patch | With it |
  | --- | --- | --- |
  | Covered 6 s after a notification | 0 of 6 | 6 of 6 |
  | Covered when a notification arrives during launch | 0 of 6 | 6 of 6 |
  | Covered again after the shade closes | 0 of 5 | 5 of 5 |

  No covers were left over the shade, home screen or PIN lock screen. With the test app open for a minute, the blocker process used 0.09 s of CPU time.
- **Files:** new `HiderWatch.kt` (timing rules, no Android code, unit tested in `HiderWatchTest.kt`), changes in `UiHider.kt`, one line in `AppBlockerService.kt`.

### What the notification filter patch changes

- **Where.** Reducers > Scheduled Notifications > **Notification filter**. It is a second mode for Curbox's notification listener: either hold notifications until set times (stock) or filter them into a list. Turning one on turns the other off. It needs notification access, like Scheduled Notifications.
- **What gets filtered.** In order: calls, alarms and full screen notifications always come through. Ongoing ones (music, timers) come through unless "Also filter ongoing notifications" is on. If "Always filter apps Curbox is blocking" is on, an app an active group is blocking right now is filtered (with linked hours and "all apps except" groups worked out the way the app blocker does), unless it (or that type of notification) is on its "still notify while blocked" list. Then a rule for that type of notification (Android calls it a channel) wins: always let through, or always filter. Then apps on the allowed list come through. Apps that are part of Android (no app drawer icon, like System UI) come through. Everything else is filtered.
- **Defaults.** The first time it is turned on, the allowed list is filled with installed apps for people, time and money: a built in list (messages, calls, mail, music, rides and delivery, payments, authenticators, Play Store) plus any app whose package name contains `dialer`, `incallui`, `contacts`, `messenger`, `calendar`, `clock`, `alarm`, `weather`, `camera` or `bank`. Apps installed later start filtered. The idea comes from studying Minimalist Phone's filter (default deny, per app); the list here is Curbox's own.
- **The list.** A quiet ongoing notification shows how many new ones were filtered; tapping it opens the list (newest first, 12 hour times). Tap an entry to open it the way the original notification would have; swipe to clear; Clear all at the bottom. Opening needs the original tap action, which only lives in memory: after the blocker process restarts, Curbox opens the app instead.
- **Rules per type.** "Rules for each type of notification" lists every app and type seen in the last 7 days, busiest first, with counts and whether it makes a sound. Tap one to set a rule. Export counts saves a CSV of 30 days of counts.
- **Reminders.** Per weekday, up to 6 times a day. Only shown when there is something new in the list. Inexact alarms with a 10 minute window, so no exact alarm permission.
- **Counting.** While the filter or Scheduled Notifications is on, Curbox counts every app's notifications per type and day (counts only, never content), so you can see which types to turn off in Android's own settings. Turning a type off there is the only way to be sure it never makes a sound: the filter removes a notification a moment after it arrives.
- **Checked on a phone (Pixel 5, Android 16, debug build with all six patches, Minimalist's filter paused):** turning it on seeded 7 allowed apps and removed Minimalist's clearable notification while WhatsApp (allowed), Android system notices and ongoing ones stayed; tapping that entry opened Minimalist's own page through the original tap action; an "always filter" rule on the shell's channel removed the ones already showing and a new one 242 ms after it arrived (Minimalist measured 230 to 260 ms); swipe to clear; the count notification read "1 new filtered notification"; "also filter ongoing" snoozed a foreground service notification for an hour (Android ignores a cancel for those but allows a snooze); with a 10 minute change delay, turning a toggle off and switching to Scheduled Notifications were both held, while adding a reminder applied at once; the reminder alarm was set as an inexact alarm with a 10 minute window. Not checked on a phone: "always filter apps Curbox is blocking" (no app group on the test phone), and the fallback that opens the app when the tap action is gone.
- **Settings change delay.** The filter's settings are part of the Scheduled Notifications setting, so weaker changes wait out the delay: turning it off, allowing more apps, removing an "always filter" rule, adding an "always let through" rule, turning a toggle off, or letting more apps through while blocked. Reminder times never wait.
- **Stored data.** One new field, `filter`, inside the Scheduled Notifications settings, with defaults (old backups still load). Filtered notifications and counts are in their own small database, `notification_filter.db`, so Curbox's main database never changes (see [ADR 2](doc/adr/0002-separate-database-for-the-notification-filter.md)). They are not part of the settings backup.
- **Files:** new `NotificationFilter.kt`, `NotificationFilterRules.kt` (rules only), `NotificationFilterConfig.kt`, `NotificationFilterDatabase.kt`, `NotificationFilterDefaults.kt`, `NotificationFilterReminders.kt`, `NotificationFilterActivity.kt` and its three screens, layouts, two menus, `strings_notification_filter.xml`; small edits to `ScheduledNotificationsService.kt` (hook lines), `ScheduledNotificationsConfig.kt` (one field), `RestrictionComparator.kt` (one function split), the Scheduled Notifications screen, view model and layout, and the manifest. No edits to `strings.xml`, `Settings.kt`, `DataStore.kt` or `AppBlocker.kt`, so it applies cleanly beside the other patches.

### What the Auto Re-enable patch changes

- **Why.** With the settings change delay on, switching a block off waits out the delay, and after that the block stays off until you switch it on again yourself. Stock Curbox's timed break ("Temporarily disable") only shows while the delay is off.
- **What it does.** A block that is switched off and left off turns back on at the next day end. That is the same day end the unlock waits use, set per weekday in Reducers > Advanced > Unlock waits (midnight unless you moved it).
- **Name.** The app calls it **Auto Re-enable**. The patch file and the code say "reenable blocks".
- **Main switch.** Reducers > Advanced > Unlock waits > **Auto Re-enable** > **Auto re-enable blocks at day end**. Off by default.
- **Per block.** In a block's editor, under Schedule: **Auto Re-enable**, with **Main setting**, **Always** or **Never**.
- **Which one wins.** Under the main switch, **When a block has its own setting**:
  - **The block's setting wins** (default): a block set to Always or Never does that, and every other block follows the main switch.
  - **This switch wins**: every block follows the main switch. Each block's own choice is kept for when you change this back.
- **In the block list**, an off block that will come back shows "Auto re-enables at 4:00 AM".
- **What counts as left off.** A block waits from the moment it goes off (with the delay on, that is when the waiting switch off applies). Off at 3:59 with a 4:00 day end: back on at 4:00. Off at 4:01: back on at 4:00 the next day. If the phone was off or asleep at the day end, the check runs when the phone is used again, and still only turns on the blocks that were off before the day end. Turning the main switch on never switches a block on at once; it waits for the next day end.
- **Timed breaks** (stock "Temporarily disable" for 5 minutes, an hour or custom minutes) keep their own end time. "Until you turn it back on" ends at day end, like a plain switch off.
- **App groups only** (apps and their websites). The reel blocker, grayscale groups and the other tools are not touched.
- **Settings change delay.**
  - Switching a block off waits out the delay as before. This patch only brings it back afterwards.
  - Turning the main switch off, lowering a block's choice (Always to Main setting or Never), or changing which one wins waits whenever a block would stop turning back on because of it. A change that leaves every block turning back on applies right away, for example the main switch off while every block is set to Always.
  - A block that is off but will come back still counts as a rule. You can turn it on or make it stricter right away; removing apps, loosening its settings or deleting it waits, the same as for a block that is on. A block that stays off (main switch off, or set to Never) can be changed freely, as in stock Curbox.
  - A change to the blocks is also checked against a waiting change to the main switch, and the other way round, so the two can't be combined to skip the delay.
- **Waiting changes.** A waiting change to the block list holds a copy of every block. When a block is turned back on, it is turned on in that copy too, so the waiting change doesn't switch it off again when it applies.
- **Stored data:** `reenableAtDayEnd` per app group; `reenableBlocksAtDayEnd` and `reenableMainSwitchWins` in the unlock wait settings, gated as the new field `REENABLE_BLOCKS`; `reenableOffSince` in settings (since when each off block has waited; kept on this phone, not synced, and emptied when a backup is restored). All have defaults, so old settings and backups load with the feature off. No database change.
- **Files:** new `ReenableBlocks.kt` (models), `ReenableBlocksRules.kt` (rules only, unit tested in `ReenableBlocksRulesTest.kt`) and `ReenableRow.kt`. Small edits to `DataStore.kt` (`restoreDueTemporaryAppGroups`, `applyDuePendingChanges`, `clearAllWaits`, `updateGated`, `updateFromSync`, `temporarilyDisableAppGroup`, `earliestTemporaryDisable`), `RestrictionComparator.kt` (`isSameOrStricter`, `applyStricterGroups`), `UnlockGapFields.kt`, `UnlockGapConfig.kt`, `AppGroup`, `Settings`, `GatedSettingsField`, `SettingsBackupCodec.kt`, `WaitingChange.kt`, `WaitingChangeText.kt`, `UnlockWaitWaitingText.kt`, `UnlockGapFragment.kt`, the app group editor, list and view model with their layouts, and `strings.xml`. The patch file is named `zz-reenable-blocks` so it applies last: it builds on unlock waits and linked blocks. Why off blocks count for the delay is in `doc/adr/0003`.
- **Known gaps:**
  - The "Temporarily disable" dialog still says "Until you turn it back on" for a block that will come back at day end. The block list shows the real time.
  - The line in the block list shows the time only, not the day.
  - A synced device on an older build drops the new fields. That weaker change waits out the settings change delay like any other.
- **Checked:**
  - Built by this repo's workflow as a test build (Gradle compile, the grayscale tests, release build, signing): passes.
  - 18 unit tests for the rules and the change delay comparison pass.
  - 8 scenario runs of the real settings store code with an in-memory store pass: switch off with and without the delay, a waiting change to another block, the main switch, "until you turn it back on", sync.
  - The existing comparator, linked blocks, unlock wait and backup tests still pass off the phone (the one that fails there fails the same way without this patch).
- **Not checked:** no emulator, no phone. Nothing in this patch has run on a device yet.

### What the website switch patch changes

- **Names.** In a group's editor, the "What this group blocks" choice is now **Block Mode** (only the apps and websites you pick) or **Whitelist Mode** (all apps except the ones you allow). Whitelist Mode is the linked blocks patch's "all apps except" mode under a new name; nothing about the modes changed.
- **Allow certain websites.** In Block Mode, a group that blocks a browser with quick windows shows an **Allow certain websites** switch where the Quick browser windows row used to be.
  - **Off:** the browser is blocked in full. No quick windows, no web apps, no websites that stay open.
  - **On:** the **Quick browser windows** row appears below it and opens the same three choices as before: quick windows other apps open (and which apps), web apps, and websites that stay open.
  - The choices are kept while the switch is off.
- **Defaults.** A group saved before this patch has the switch on, so it keeps what it let through. A group made in the editor starts with it off. Groups made elsewhere (suggestions, the API) start with it on, as before.
- **Whitelist Mode has no website choices.** Quick windows and websites that stay open stay off there, as before.
- **Settings change delay.** Turning the switch off is stricter and applies right away. Turning it on waits whenever it lets something through. While it is off, editing the kept choices applies right away, since nothing is let through.
- **Stored data:** `allowCertainWebsites` in the group's quick browser settings, default on. No database change.
- **Files:** `QuickBrowserConfig.kt` (`allowCertainWebsites`, `effective()`), `AppBlocker.kt` (reads the effective setting), `QuickBrowserRow.kt`, `QuickBrowserText.kt`, `CreateAppGroupFragment.kt`, `LinkedBlocksUiText.kt`, the editor layout and `strings.xml`. Unit tested in `AllowCertainWebsitesTest.kt`. The patch file is named `zz-website-switch` so it applies last.
- **Checked:** built by this repo's workflow as a test build. 4 new unit tests pass, and the existing allowed websites, quick browser and linked blocks tests still pass. **Not checked on an emulator or phone.**

### What the custom delay patch changes

- **What it adds.** Reducers > Advanced > Tamper protection lists fixed waits for the settings change delay (10 minutes, 1 hour, 4 hours, 12 hours, 1 day, 2 days). A new **Custom** chip asks for minutes and then shows them, for example "30 minutes".
- **Limits.** 1 to 2880 minutes (2 days, the longest chip). A longer wait applies right away and can only be shortened by waiting it out, so the limit keeps a typo from locking settings for weeks.
- **Nothing else changes.** The wait is stored in `delayMinutes` as before. A typed wait that has its own chip (60, 240 and so on) selects that chip.
- **Files:** `TamperProtectionFragment.kt`, its layout and `strings.xml`. The patch file is named `zzz-custom-delay` so it applies last.
- **Checked:** built by this repo's workflow as a test build. **Not checked on an emulator or phone.**

## Patching it yourself

**Since Curbox 8 the patches are one stack.** Several depend on each other (the notification filter and unlock intent use linked blocks; the memory fix saves the notification filter's state; unlock intent uses unlock waits). The `curbox-8` branch in the `curbox-android` checkout holds tag `8` plus one commit per patch, in file name order. To change a patch, edit its commit on that branch (`git rebase -i 8`), build with `./gradlew assembleFdroidDebug testFdroidDebugUnitTest`, then export every commit again in order:

```bash
cd ../curbox-android
names=(firefox-url-rescan grayscale linked-blocks notification-filter privacy-logs quick-browser service-leak ui-hider-watch unlock-gap unlock-intent warning-card website-allow-list zz-reenable-blocks zz-website-switch zzz-custom-delay)
i=0; for c in $(git rev-list --reverse 8..curbox-8); do git format-patch -1 "$c" --stdout > "../curbox-patcher/patches/${names[$i]}.patch"; i=$((i+1)); done
```

`scripts/refresh-patch.sh` below still works for a patch that doesn't depend on the others (grayscale, Firefox, privacy, UI hider).

### Usually: nothing

A new Curbox release, or a pushed patch change, is built the next morning. Obtainium notifies you, and the hub link updates on its own.

### Build a specific version now

1. On github.com (desktop site on a phone works), open this repo → **Actions** → **Build patched Curbox** → **Run workflow**.
2. In **release**, type the version (for example `7`), or leave `latest`.
3. Tick **force** only to rebuild a release that already exists with the same patches (Obtainium won't see it as an update).
4. Press **Run workflow**. The APK appears under **Releases** after about 5 minutes.

### A new Curbox release won't patch

GitHub emails you that the run failed. Its summary names the patch and lists the conflicting files. On the PC, using Git Bash:

```bash
cd ~/Documents/Developer/repos/curbox-patcher
scripts/refresh-patch.sh ../curbox-android 7                      # grayscale patch (the default)
scripts/refresh-patch.sh ../curbox-android 7 firefox-url-rescan   # Firefox patch
scripts/refresh-patch.sh ../curbox-android 7 unlock-gap           # unlock waits patch
scripts/refresh-patch.sh ../curbox-android 7 service-leak         # memory fix
scripts/refresh-patch.sh ../curbox-android 7 quick-browser        # quick browser windows
scripts/refresh-patch.sh ../curbox-android 7 linked-blocks        # linked blocks
scripts/refresh-patch.sh ../curbox-android 7 privacy-logs         # privacy
scripts/refresh-patch.sh ../curbox-android 7 unlock-intent        # unlock intent and gentle prompt groups
scripts/refresh-patch.sh ../curbox-android 7 notification-filter  # notification filter
scripts/refresh-patch.sh ../curbox-android 7 view-overlaps        # overlap viewer
scripts/refresh-patch.sh ../curbox-android 7 ui-hider-watch       # UI hider covers
```

`7` is the new Curbox release. Run it once for each patch that failed.

The script:
1. downloads Curbox 7
2. moves the patch (one commit on branch `patch/<name>` in `curbox-android`) on top of it
3. runs the grayscale tests, or builds the fdroid flavor for the other patches
4. rewrites `patches/<name>.patch`

If it stops on a conflict:
1. Open each listed file in `curbox-android`.
2. Keep Curbox's new code and put the patch's lines back:
   - grayscale: keep the patch's `grayscaleOwner.…` lines in place of the old `grayscaleControl.enableGrayscale/disableGrayscale` calls
   - Firefox: keep the `scheduleUrlRescan(packageName)` call in `onEvent` and the rescan functions
   - quick browser windows: keep the `quickBrowser.onWindowEvent` / `onForegroundPackage` calls and the `quickBrowserDecision` checks in `AppBlocker.doAppBlockerCheck`, and the `quickBrowser` field on `AppGroup` and `AppGroupEntry`
   - linked blocks: keep the `LinkedBlocksResolver.resolve(...)` calls where `AppBlocker` and `KeywordBlocker` load their groups, the `linkedGroups` lines in `RestrictionComparator.isSameOrStricter` and `appGroups`, and the `scheduleLink` and `allAppsExcept` fields on `AppGroup` and `KeywordGroup`
   - unlock waits: keep the patch's added lines; it mostly adds code next to Curbox's own (new settings fields, `UNLOCK_GAP` and `EMERGENCY_UNLOCK` branches, the gap checks in `AppBlocker` and `WarningActivity`)
   - unlock intent: keep the `UnlockIntentRules` checks in `WarningActivity` (the `isOnlyChallenge` branch, the `showIntentInput` call after the challenge chain, and the `isLongEnough` check before the external unlock) and in `RestrictionComparator.warningConfig`, the `addStatedIntent(...)` call in `MindfulMessage`'s receiver, the `mindfulMessage.onWebsiteObserved(observation)` line in `AppBlockerService`, and the new fields on `AppBlockerWarningScreenConfig` and `MindfulMessageConfig`
3. Run `git add <file>`, then `git rebase --continue`.
4. Run the script again with the same arguments.

When it finishes, it prints three steps:

```bash
git -C ../curbox-android push --force-with-lease origin patch/<name>
git add patches/<name>.patch && git commit -m "Patch for Curbox 7" && git push
# then Actions -> Run workflow -> release 7
```

### Change what a patch does

1. In `curbox-android`, run `git switch patch/<name>`.
2. Edit the files.
3. Grayscale: run `./gradlew testFdroidDebugUnitTest --tests "*GrayscaleOwnership*"`. Other patches: run `./gradlew assembleFdroidDebug`.
4. Run `git commit -a --amend`. Each patch must stay **one** commit.
5. Run `scripts/refresh-patch.sh ../curbox-android <current version> <name>`.
6. Do the three printed steps. The next daily check builds the new patch set as a new release; to get it now, run the workflow (no **force** needed).

### Run the tests locally

Since Curbox 7 the fdroid unit tests compile, so the grayscale tests run on the fdroid flavor, the one this repo ships: `./gradlew testFdroidDebugUnitTest --tests "*GrayscaleOwnership*"`. (In Curbox 6 they didn't compile, because `SupabaseRestTest` needed sync-only classes, so they ran on `full`.)

Stock Curbox 7 has one failing unit test, `ScriptLanguageTest.matchesRegexSupportsCommonFlags`. The test itself is wrong (its script text writes `\n`, which the script language reads as a backslash and an `n`, not a line break), so it fails on every computer. It has nothing to do with these patches.

## Signing

- APKs are signed with the **PERSONAL** key, the same key as SleepyGuy, Shortcut Hub and GrayScaler+ (android-apps ADR 2 and 8). The key and its password live in 1Password, vault "Android Signing", item `PERSONAL` (android-apps ADR 5).
- This repo needs these Actions secrets (names only; the values never go in any file):

  | Secret | Holds |
  | --- | --- |
  | `SIGNING_KEY` | the PERSONAL keystore, base64 |
  | `ALIAS` | its key alias |
  | `KEY_STORE_PASSWORD`, `KEY_PASSWORD` | its password |
  | `APP_HUB_TOKEN` | fine-grained token with contents read/write on `android-apps` only; if it is missing, expired or revoked, every run fails, including the idle daily check, until the token is fixed (a build that should update the hub stops before building) |

- To set them again from 1Password without printing anything:

  ```bash
  R=fabiantorrestech/curbox-patcher; V="Android Signing"
  base64 -w0 ~/.android-signing/PERSONAL.keystore | gh secret set SIGNING_KEY -R $R
  op read "op://$V/PERSONAL/alias"    | tr -d '\r\n' | gh secret set ALIAS -R $R
  op read "op://$V/PERSONAL/password" | tr -d '\r\n' | gh secret set KEY_STORE_PASSWORD -R $R
  op read "op://$V/PERSONAL/password" | tr -d '\r\n' | gh secret set KEY_PASSWORD -R $R
  op read "op://$V/APP_HUB_TOKEN/credential" | tr -d '\r\n' | gh secret set APP_HUB_TOKEN -R $R
  ```

### Replacing the app hub token

Every app repo that publishes to `android-apps` holds its own copy of the same token, so when it expires, all of them fail (here, the run stops at **Check app hub token** with `Bad credentials (HTTP 401)`).

1. Make a new token on GitHub: **Settings → Developer settings → Fine-grained tokens → Generate new token**.
   - Name: `android-apps hub`
   - Expiration: 366 days (put a reminder in your calendar)
   - Repository access: **Only select repositories** → `android-apps`
   - Permissions: **Contents: Read and write** (Metadata: read-only is added on its own)
2. Save it in 1Password: vault "Android Signing", item `APP_HUB_TOKEN` (an **API Credential**, the token in its `credential` field). Replace the old value if the item exists.
3. On the PC (Git Bash), set it on every app repo without printing it:

   ```bash
   TOKEN="$(op read "op://Android Signing/APP_HUB_TOKEN/credential" | tr -d '\r\n')"
   GH_TOKEN="$TOKEN" gh api repos/fabiantorrestech/android-apps --silent && echo ok
   for r in curbox-patcher PixelWatchNotificationGuru Grayscaler hisense-touch-light SleepyGuy \
            LockMyPhone-Extended MyCalendarWidget android_shortcut_hub inkOS-Patcher; do
     printf '%s' "$TOKEN" | gh secret set APP_HUB_TOKEN -R "fabiantorrestech/$r"
   done; unset TOKEN
   ```

4. Run this repo's workflow (**release** = the current version, no **force**). It sees that the hub holds an older build and copies the newest release there.

- The app ID stays `neth.iecal.curbox`, so this build replaces official Curbox. Two copies would run two accessibility services that fight each other.

### Switching from official Curbox, or from a build with a different key

Android can't install an app over a copy signed with a different key, so this happens once:

1. In Curbox, use **Backup** and save the file.
2. Turn off anti uninstall / device admin protection, then uninstall Curbox.
3. Install `Curbox.apk`.
4. Restore the backup during onboarding.
5. Re-grant accessibility and Shizuku.

## Backups

A Curbox backup is a plain settings file (`curbox-settings-backup`, format version 1). It holds no app signature or package check, so a backup made in one app restores in the other, as long as both are the same Curbox version. Restoring is only offered during onboarding.

The grayscale and Firefox patches add no settings. The unlock intent patch adds `askIntent` per warning screen and the gentle prompt's target groups and block hours option; official Curbox skips them, so unlocks no longer ask for an intent (unless they use the stock intent challenge) and the prompt shows only on its picked apps. The quick browser windows patch adds one field per app group (`quickBrowser`); official Curbox skips it, and a backup without it restores with quick windows on for all apps. The unlock waits patch adds settings too: each group's waits (on or off, first wait, step, longest wait) and "restart the wait if the screen turns off", the day end times, and the emergency password with its daily count. These are saved in the backup and restore into a patched build. Official Curbox doesn't know them, so it skips them without a warning. The linked blocks patch adds `scheduleLink` and `allAppsExcept` per group. Official Curbox skips them too: a linked block keeps the stored copy of its hours as a fixed schedule, and an "all apps except" group blocks only its own app list again.

| Backup made in → restored into | Works? |
| --- | --- |
| Official Curbox → patched build (same version) | ✅ |
| Patched build → official Curbox (same version) | ✅ but the unlock waits, day ends and emergency password are dropped, linked blocks keep fixed hours, "all apps except" groups block only their own app list, and "also ask for my intent" and gentle prompt target groups are dropped |
| Patched build → patched build, or official → official | ✅ |
| Older Curbox → newer Curbox, while both use backup format 1 | ✅ |
| Backup from before the unlock waits patch → patched build | ✅ waits start off, day ends at 0:00, no emergency password |
| Into a Curbox whose backup format number differs | ❌ "Unsupported backup version" |
| Into a build without the UI hider or grayscale (Play Store flavor) | ✅ but those parts are dropped |

What a backup does **not** carry, in either app:

| Item | In the backup? |
| --- | --- |
| Blocking groups, schedules, keywords, grayscale groups, focus mode and other settings | ✅ |
| Usage history and statistics | ❌ |
| Accessibility, Shizuku, device admin and other permissions (grant them again) | ❌ |
| Unlock waits and emergency password settings | ✅ (patched builds only) |
| Quick browser windows settings per group | ✅ (patched builds only) |
| Linked hours and "all apps except" settings per group | ✅ (patched builds only) |
| "Also ask for my intent" and gentle prompt target groups and block hours option | ✅ (patched builds only) |
| Intents stated for unlocks that are still running (start fresh) | ❌ |
| The grayscale patch's "Curbox owns the filter" flag (starts fresh, which is the safe default) | ❌ |
| How many unlocks you had today and the running wait (start fresh) | ❌ |

## Cost

- GitHub Actions is free for public repositories.
- A daily check takes about 20 seconds; a build takes about 5 minutes.
- GitHub pauses scheduled workflows after 60 days without repository activity. It emails first; turn it back on with **Enable workflow** on the Actions tab.

## Files

```
.github/workflows/build.yml   the build (manual + daily)
patches/firefox-url-rescan.patch   the Firefox patch, from curbox-android branch patch/firefox-url-rescan
patches/grayscale.patch            the grayscale patch, from curbox-android branch patch/grayscale
patches/linked-blocks.patch        the linked blocks patch, from curbox-android branch patch/linked-blocks
patches/notification-filter.patch  the notification filter, from curbox-android branch patch/notification-filter
patches/privacy-logs.patch         the privacy patch, from curbox-android branch patch/privacy-logs
patches/quick-browser.patch        the quick browser windows patch, from curbox-android branch patch/quick-browser
patches/service-leak.patch         the memory fix, from curbox-android branch patch/service-leak
patches/unlock-gap.patch           the unlock waits patch, from curbox-android branch patch/unlock-gap
patches/unlock-intent.patch        the unlock intent patch, from curbox-android branch patch/unlock-intent
patches/ui-hider-watch.patch       the UI hider fix, from curbox-android branch patch/ui-hider-watch
patches/warning-card.patch         the warning screen layout, from curbox-android branch curbox-8
patches/website-allow-list.patch   websites that stay open, from curbox-android branch curbox-8
patches/zz-reenable-blocks.patch   Auto Re-enable: blocks turn back on at day end, from curbox-android branch curbox-8
patches/zz-website-switch.patch   Block Mode and Whitelist Mode names, Allow certain websites switch, from curbox-android branch curbox-8
patches/zzz-custom-delay.patch   custom wait for the settings change delay, last commit on curbox-android branch curbox-8
patches-later/view-overlaps.patch  the overlap viewer (Curbox 7 version, not built), from curbox-android branch patch/view-overlaps
scripts/refresh-patch.sh           moves one patch onto a new Curbox release and re-exports it
doc/adr/                           decision records (why a patch is shaped the way it is)
```

## License

GPL-3.0, same as Curbox. The patch sources are the files in `patches/`.
