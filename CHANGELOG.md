# Changelog

All notable changes to the Homey Overview script are documented here.

## Ideas for later

- **Show *why* a flow is broken, not just that it is.** Right now the
  script only lists the names of broken flows. More detail is
  available in principle (e.g. device removed, card no longer exists,
  app disabled/crashed), but getting it reliably means re-validating
  every flow's cards against the live app/device/flow registries in
  the script itself — Homey's own `broken` flag alone isn't enough (it
  stays `false` for a number of "referenced device was deleted" cases).
  More work than the items above, so parking it here rather than in
  the concrete backlog for now.

## v2.1.1

### Fixed
- **"⚙️ App settings changed" (v2.1.0) produced constant false positives
  for several apps.** Found the same day v2.1.0 shipped: a single manual
  settings edit in one app (Device Watchdog) triggered the finding for 6
  apps, not 1. Investigated live rather than assumed — the other 5
  (CountDown, MCP AI Bridge, HomeWizard, Watts Vision Community, Ziggo
  Next) turned out to store continuously-changing internal data (live
  countdown-timer values, usage/audit counters, poll logs, health
  timestamps) in the very same settings object this script fingerprints,
  not just user-configured options. The fingerprint approach itself was
  working exactly as designed; it just can't tell a deliberate setting
  change apart from an app quietly using its settings store as a log or
  counter.
  Fixed with a per-app "churn streak": an app is now reported as
  "⚙️ App settings changed" only the first time its fingerprint differs
  after a quiet run. If it then keeps changing on every subsequent run,
  it's treated as a noisy app that isn't really tracking user settings,
  and further changes are silently skipped — until it has one quiet run
  again, which resets things so the next genuine change is reported
  normally. The exact moment an app crosses into "known noisy" is
  surfaced once as a new, separate finding, "🔇 App settings check
  paused", so this never silently goes blind without you knowing which
  apps it applies to. This is automatic and per-app, not a hardcoded
  list like the existing HomeyScript exclusion — it adapts to any app,
  now or in the future, that happens to log into its own settings store.
  Known, accepted trade-off: for an app whose settings storage never
  goes quiet at all (confirmed live for MCP AI Bridge and Watts Vision
  Community, which log on every single run), a genuine setting change
  you make yourself after that app is already "paused" won't be
  reported — functionally the same blind spot a hardcoded exclude list
  would have for that specific app. Accepted because reporting it every
  run forever would make the check useless for everyone, and the
  one-time "paused" notice at least tells you which apps this applies
  to.
  Verified with an 11-scenario unit test extended to 23 scenarios
  covering the new streak logic (first change reported, second
  consecutive change pauses instead of reporting, third+ stays silent,
  a quiet run resets the streak, a fresh change after reset is reported
  again, and the original v2.1.0 edge cases), then live-pushed and
  tested with a real run: the Summary correctly showed only the 5 known-
  noisy apps (not Device Watchdog, whose setting had genuinely settled),
  and the saved snapshot's `appSettingsChurnStreak` confirmed streak `1`
  for exactly those 5 apps and `0` for every other app, Device Watchdog
  included.

## v2.1.0

### Added
- **New Summary finding: "⚙️ App settings changed."** Forum-requested:
  a user asked whether the script could record when an app's setting
  was last edited and changed, for troubleshooting ("when did you
  (last) change a setting?"). Investigated first, rather than assumed:
  Homey itself doesn't track a last-changed time for app settings at
  the platform level — the API that reads an app's settings just
  returns whatever that app itself stored, and only a handful of apps
  (e.g. Better Logic Library, confirmed via a live check) happen to add
  their own such field to their settings; most apps carry no timestamp
  of any kind (confirmed on "Email versturen", whose stored SMTP
  settings have nothing beyond the raw values). So a real, per-setting,
  exact-time answer isn't achievable generically, and this feature is a
  deliberately coarser approximation, agreed with the forum requester
  before building it: since the script only runs once a day, the most
  it can say is that an app's settings changed *sometime since the
  previous scan* — not an exact time, and not which specific setting
  changed.
  Implementation: every installed app's settings are fingerprinted each
  run (a simple, non-cryptographic, order-independent hash — not the
  raw settings values themselves, since those can contain passwords or
  tokens, e.g. "Email versturen"'s SMTP password) and the fingerprint
  is saved into the daily snapshot, the same way everything else in the
  Summary is diffed against the previous run. The HomeyScript app
  itself (`com.athom.homeyscript`) is excluded from this check: its
  "settings" are actually all of your saved script code and tags,
  which would otherwise falsely fire "settings changed" on every edit
  of any script — including this one — and is already tracked
  separately via the existing HomeyScript scripts name diff. A newly
  installed app isn't reported here either (already covered by "Apps
  installed"); only apps present with a fingerprint in both the
  previous and current scan are compared, so neither a freshly
  installed nor a just-uninstalled app can ever show up as "settings
  changed".
  Verified with a dedicated unit test (fingerprint determinism
  regardless of key order; a real value change producing a different
  fingerprint; and the diff logic itself across first-run/no-previous-
  snapshot, single-app-changed, multiple-apps-changed, newly-installed-
  app, uninstalled-app and excluded-app scenarios) before shipping, and
  confirmed live with a real test run against a real previous snapshot,
  with no errors.

## v2.0.0

### Added
- **Long name lists now render in multiple columns, to cut down on
  scrolling.** Forum feedback: lists like "Other devices" or "Stable
  channel apps" can run to 50+ entries, making the email a long single
  column of names. Fixed by giving the shared `ul()` helper (used for
  every name list in the report) a CSS `column-count` style, splitting
  longer lists into 2-4 columns. Deliberately implemented as a CSS
  style on the `<ul>` rather than a "bulletproof" table-based column
  layout, since this report is read in Gmail (web + apps), which fully
  renders the embedded `<style>` block this report already depends on;
  a table layout would add real complexity for no benefit there. Mail
  clients without `column-count` support — notably Outlook desktop —
  simply ignore the style and fall back to a single column, same as
  before this version; no breakage, just no space saving in that
  client.
  Column count is chosen per list from two things: how many items it
  has (more items benefit more from splitting — up to 4 columns past
  28 items) and how long its longest entry is (a long entry, e.g. a
  device name with an IP address in brackets, needs more width per
  column, so the column count is capped down to keep that from wrapping
  awkwardly mid-word — a single very long entry caps the whole list
  back to one column regardless of item count). No new setting — this
  is fully automatic and applies to every list the report renders.

## v1.8.1

### Fixed
- **Stray `<br>` after every line of the HTML email, causing visible
  blank-row gaps between rows in some mail clients.** Reported
  2026-11-05: the 3 and 4 November emails showed blank lines between
  System-table rows that weren't there on 30 October or earlier.
  Confirmed via the raw email source that a `<br>` tag had been
  appended after literally every line of the HTML body (including
  inside the `<style>` block) — invalid markup that different mail
  clients render inconsistently, which is why it looked fine
  sometimes and broken other times with byte-identical content.
  Checked the script itself: it never emits `<br>` or does any
  newline-to-`<br>` conversion anywhere. Root cause traced to the
  "Email versturen" (`email.sender`) Homey app's v1.2.0 update
  (30 October 2026, "updated for... the latest nodemailer"), which
  split HTML sending out into its own dedicated action card
  (`sendhtml`) alongside the pre-existing generic one (`sendmail`).
  The script was still using the old generic `sendmail` card, which
  appears to have started treating its input as plain text afterwards
  and applying a newline-safety `<br>` conversion to the
  already-HTML report. Fixed by switching the email-send call to the
  app's new `homey:app:email.sender:sendhtml` action card instead of
  `:sendmail` — same `mailto`/`subject`/`body` arguments, HTML passed
  through unchanged. No other behavior change.

## v1.8.0

### Added
- **Each app's current version is now captured in the daily snapshot,
  for external tooling.** The script already tracked which apps have
  an update *available*, but never recorded the actual version string
  of each installed app anywhere — not in the email, not in the
  snapshot. This blocked anyone wanting to build a history of app
  versions over time (e.g. "when did app X update to version Y")
  outside the script itself, since that data was never persisted.
  New: an `appVersionsById` object (keyed by the same app ID used
  everywhere else in the script: `{ name, version }`) is now built
  alongside the existing app processing and saved into
  `Overview_previous_snapshot` on every run. Not shown anywhere in the
  email itself — this is purely for an external tool/script reading
  the snapshot to build on. Can't be backfilled for past runs, since
  the data simply wasn't recorded before this version; starts
  accumulating from whenever you first run v1.8.0 onward.

## v1.7.2

### Fixed
- **Zigbee "not responding"/"reporting again" and Z-Wave "unreachable"/
  "reachable again" tracking were fooled by a same-run rename.**
  Confirmed 2026-09-20: a Zigbee node that was renamed while already
  stale (20 days, per the user) showed up as BOTH "1 Zigbee nodes
  newly not responding: New name" AND "1 Zigbee nodes reporting
  again: Old name" in the same Summary — a false pair, since the
  node's stale status hadn't actually changed, only its name. Cause:
  these subset checks (`previousSnapshot.zigbeeStaleNodes` vs
  `report.zigbee.staleNodes`; the equivalent for Z-Wave's
  `unreachableNodes`) still compared NAME/display-string arrays,
  unlike the v1.7.1 added/removed/renamed fix, which moved to
  ID-based diffing but deliberately left these subset checks
  untouched. Both now track membership by stable ID instead (Zigbee
  `ieeeAddress`, Z-Wave protocol node number, via a new
  `diffIdSubset` helper), so a rename no longer produces a false
  "newly affected" + "recovered" pair. `diffIdSubset` also skips
  reporting a "recovered" finding for an ID that no longer exists at
  all (deleted), since that's already covered once by the
  added/removed/renamed diff.
- **Basic and Advanced flows are now diffed by Homey's stable flow
  `id`** for created/deleted/renamed (same `diffByIdWithRename`
  pattern already used for devices), instead of by name only.
  Confirmed 2026-09-20 (deliberate test by the user): renaming a flow
  (e.g. "Tronity" → "Tronity (Webhook)") was reported as "1 Advanced
  flows created: Tronity (Webhook)" + "1 Advanced flows deleted:
  Tronity" — the same remove+add-instead-of-rename gap
  devices/Zigbee/Z-Wave had before v1.7.1. A renamed flow is now
  reported as a single "renamed" finding instead. The broken/disabled
  subset checks are also now ID-based (via the new `diffIdSubset`
  helper) and fully independent of the rename diff, per an explicit
  requirement from the user: a flow that's renamed AND has a
  broken/disabled status change in the same run must produce two
  separate findings, not one — e.g. "🔀 Advanced flows renamed: A →
  B" AND "🔀 Advanced flows broken: B", always shown under its
  current name. Verified with a dedicated 7-scenario unit test
  (including this exact rename+broken-simultaneously case) before
  shipping.

### Added
- **Storage-bug diagnostics (added in v1.7.1) are now also persisted
  to a dedicated Logic variable**, `Overview_storage_diagnostic`
  (timestamp + failure/anomaly detail), instead of only a HomeyScript
  console `log()` call. Confirmed 2026-09-20: the storage field was
  "-" on 17, 18 and 19 September, then reported fine again on 16 and
  20 September — a real, multi-day intermittent pattern. But the
  v1.7.1 diagnostic `log()` calls turned out to be useless for this:
  HomeyScript doesn't retain console output for a flow-triggered run
  anywhere retrievable after the fact, so the diagnostic info from
  those three failing days was already gone by the time anyone
  looked. The new variable persists the most recent failure/anomaly
  and can be read at any later point via the Homey API/MCP, the same
  way `Overview_previous_snapshot` already works. Checked the trigger
  flow ("Homey Overview - scheduled mail", daily at 08:00) against
  the last known backup time (02:06) — no obvious time-of-day overlap
  found, so this remains a diagnostics-only change for now, not a fix
  for the underlying storage-call failure itself.

## v1.7.1

### Added
- **Zigbee and Z-Wave devices are now diffed by Homey's stable ID**
  (`ieeeAddress` for Zigbee — confirmed live to stay the same across an
  in-app rename; `device.id` for Z-Wave, from the same
  `Homey.devices.getDevices()` call Virtual/Other already used) instead
  of by name only. Same `diffByIdWithRename` pattern Virtual/Other
  devices already had. A device renamed in the Homey app is now
  reported as a single "renamed" finding (e.g. "📶 Zigbee devices
  renamed: Old name → New name") instead of a confusing wall of
  "N devices added" / "N devices removed" with near-identical name
  lists — this also fixes a false remove+add pair caused by a single
  stray space in an otherwise-identical name. Same one-run fallback to
  the old name-only diff as Virtual/Other got, for the first run after
  upgrading (no ID-based snapshot yet). A genuine hardware swap (new
  `ieeeAddress`/`device.id`) still correctly shows as remove+add, since
  that's a different physical device even with the same name. (The
  existing node-ID-based unreachable/unknown-node tracking for Z-Wave,
  and stale-node tracking for Zigbee, are separate and unaffected.)
- **Diagnostics added for the Storage row.** A single occurrence was
  observed (2026-09-13, Homey Pro Early 2023, firmware 13.5.0) where
  Storage showed "-" while sibling post-2022 fields (Last backup,
  Images) reported fine in that same run — cause unknown, not yet
  reproduced or root-caused. The storage call now logs the actual
  error message on failure, and the raw result shape if it resolves
  without the expected `total`/`free` fields, instead of a bare
  "Failed" message with no detail (same diagnostic pattern as the
  v1.5.3 `getAppSettings` diagnostics) — so a recurrence can actually
  be diagnosed. No behavior change if it doesn't recur; this is not a
  fix, since the root cause is still unknown.

## v1.7.0

### Added
- **Email footer now includes the script's own name**, e.g.
  "Automatically generated by HomeyScript homey-overview v1.7.0."
  instead of just "...v1.7.0." Read dynamically from HomeyScript's own
  `__filename__` global (confirmed via live testing, triggered the
  same way a real flow triggers the script, that this resolves to
  `"<script name>.js"`), so it follows automatically if the script is
  ever renamed — no manual `SCRIPT_NAME` const to keep in sync. Footer
  text is also now a size smaller and italic.
- **Zigbee: nodes that have gone quiet are now flagged in the
  Summary.** New `zigbeeStaleDays` setting (default `3`): any Zigbee
  node whose `lastSeen` timestamp is older than this is flagged as
  "not responding" the same way Z-Wave's "newly unreachable" check
  already worked, and flagged again as "reporting again" once it
  updates — closes the gap between the two sections. New toggle
  `showZigbeeStaleNodes` to show the affected node names in the detail
  report.
- **Low-battery device warning.** New `lowBatteryWarningPercent`
  setting (default `20`): any device reporting a battery percentage
  (`measure_battery`) at or below this threshold, or a plain
  low-battery flag (`alarm_battery`) with no percentage, is flagged
  once in the Summary when it newly crosses that threshold — across
  all device types, not just Z-Wave (which is all the existing
  `showZwaveBatteryDevices` toggle covers, and only as "runs on
  battery", not "currently low"). Devices of class `car` are excluded,
  since EVs commonly and normally sit below most reasonable
  percentages during ordinary use. New toggle `showLowBatteryDevices`
  to show the affected device names in the detail report.
- **Unexpected Homey restart detection.** The script already fetched
  Homey's uptime but only rendered it as text. Uptime (in seconds) is
  now stored in the snapshot and compared scan-to-scan: since uptime
  can only increase while Homey keeps running, a smaller value than
  last time means it restarted in between. Flagged in the Summary as
  "🔄 Homey restarted since the previous scan" — skipped when a
  firmware update also happened this run, since that already explains
  the restart. Previously invisible unless it happened to coincide
  with a firmware-update notice.

## v1.6.0

### Changed
- **WhatsApp summary (v1.5.8) now goes through the community CallMeBot Homey
  app instead of a direct HTTP call.** Previously, the script called
  CallMeBot's API directly via `fetch()`, with your phone number and API key
  hardcoded as two script consts (`CALLMEBOT_PHONE` / `CALLMEBOT_APIKEY`).
  That worked, but meant your personal credentials lived in plain text
  inside the script itself, which is awkward for a script you might share,
  paste elsewhere, or post publicly. Since the community
  [CallMeBot app](https://homey.app/en-us/app/com.gruijter.callmebot/CallMeBot/)
  (`com.gruijter.callmebot`) provides its own flow action card, the script
  now calls that card instead: your WhatsApp device's own "Send a message"
  action, found automatically by its driver ID (regardless of what you
  named the device). Your phone number and API key now live only in that
  device's own settings in Homey, entered once when you add the device, the
  same place the CallMeBot app already stores them, never in this script's
  text. Same pattern as how the email is sent (via a flow action card, not
  a raw API call). The `CALLMEBOT_PHONE`/`CALLMEBOT_APIKEY` consts are
  removed; nothing to fill in in the script anymore. Requires installing
  the CallMeBot app and adding a WhatsApp device there first; see the
  README for the updated setup steps.

## v1.5.8

### Added
- **Optional WhatsApp notification.** On every run, if the new
  `sendWhatsAppSummary` setting is `true`, a plain-text version of the
  Summary & Actions section is also sent to WhatsApp via
  [CallMeBot](https://www.callmebot.com/), a free personal API: you
  register once by sending CallMeBot a WhatsApp message, which gives you
  an API key, and after that a plain HTTP request sends you a message.
  This uses HomeyScript's built-in `fetch()` directly, so it needs no
  extra Homey app; CallMeBot only supports sending to the one number it
  was registered with, so (unlike the email recipient) this isn't a flow
  argument, just two new fixed settings near the top of the script:
  `CALLMEBOT_PHONE` and `CALLMEBOT_APIKEY`. Off by default until those are
  filled in. Only the Summary is sent, never the full detail report, and
  it's sent unconditionally on every run regardless of the
  `onlyShowDetailsOnChange` setting, since the Summary itself is always
  short and always included in the email too. A CallMeBot failure (e.g.
  their free service being temporarily over capacity) is caught and
  logged, and reported in the script's return value, without failing the
  rest of the script. See the README for the one-time CallMeBot
  registration steps.

## v1.5.7

### Fixed
- **Z-Wave summary line wording: "unreachable" and "unknown" weren't
  the same kind of number as the rest of the breakdown.** In the
  sentence "7 nodes — 5 unsecure, 2 S0, 0 S2 (auth), 0 S2 (unauth), 5
  router, 2 battery, 1 unreachable, 3 unknown node(s).", the security
  breakdown (unsecure/S0/S2 auth/S2 unauth) and the power-type
  breakdown (router/battery) are true partitions of the 7 paired
  devices, and always sum to 7. "Unreachable" is also a subset of
  those same 7 (one of the paired devices currently not responding).
  But "unknown" node(s) are not part of the 7 at all: they're raw
  node IDs present in Homey's Z-Wave network table with no matching
  paired device (a ghost node, a half-removed device, or the
  controller itself), so they sit outside the 7 rather than inside
  it. The old phrasing listed all of these side by side as if they
  were siblings, which read as if the 7 included the unknown ones
  too. Checked the rest of the script for the same issue: the
  equivalent Zigbee line ("20 nodes — 4 router, 13 end device, 3
  unknown type.") was already fine, since every Zigbee node is
  classified into exactly one of router/end device/unknown type (a
  true three-way partition that always sums to the total); this was
  specific to Z-Wave's "unknown" category. Fixed by splitting the
  line in two (wording only, no change to the underlying counts or
  toggles): "7 paired Z-Wave devices — 5 unsecure, 2 S0, 0 S2 (auth),
  0 S2 (unauth), 5 router, 2 battery, 1 currently unreachable."
  followed by "Additionally, 3 unknown node(s) found in the Z-Wave
  network with no matching paired device." Applied in both places this
  sentence appears (the HTML detail report and the matching console
  log line used for testing) so they stay consistent with each other.
- **Z-Wave "Unreachable nodes" showed a bare node ID instead of the
  device name.** Reported: node 39 showed up as just "Node 39" in the
  Unreachable nodes list (and the same bare "39" in the Summary &
  Actions diff line), even though it's a known, named device
  ("Lamp boom") that just happens to be offline. Checked whether the
  name can be attached reliably, or only when the node is reachable:
  it's reliable either way. The device name doesn't come from live
  communication with the physical node (which is what fails when a
  node is unreachable); it comes from Homey's own device registry,
  keyed by `zw_node_id`, which the script already collects for every
  paired Z-Wave device regardless of its current online status. That
  name/ID pairing already existed in the script as a byproduct of
  building the security/router/battery breakdowns, so "Unreachable
  nodes" now looks up each ID in that same pairing and shows "Lamp
  boom (Node 39)" instead of "Node 39", with no dependency on the node
  actually responding. Confirmed against Homey's own native Z-Wave
  node list (screenshot): node 39 does show as "Lamp boom" there too,
  while nodes 10, 21 and 22 show as "Unknown Node", i.e. Homey itself
  has no name on file for those, not a script limitation. So this fix
  only ever adds a name where one genuinely exists; a node with no
  matching paired device (which is exactly how "Unknown nodes" is
  defined) still shows as a bare "Node X", which is correct and
  matches Homey's own UI, not something to paper over with a guessed
  or stale name. Checked the rest of the script for the same gap:
  "Unreachable nodes" was the only place where an ID was shown without
  a name where a name was actually available; "Unknown nodes"
  structurally can never have one (that's the definition of unknown);
  no other section (Zigbee, Apps, Flows, Devices, etc.) ever shows a
  bare ID instead of a name. Fixed by building a `nodeId -> deviceName`
  lookup from the already-collected Z-Wave device list, and using it
  when rendering `unreachableNodes`, in the HTML detail report, the
  console log, and the Summary & Actions diff line (all three read
  from the same underlying data, so one fix at the data level covers
  all three). One-time side effect: if a node was already unreachable
  before updating to this version, the very next run may show a
  one-time "Node 39 reachable again" / "Lamp boom (Node 39) newly
  unreachable" pair in the Summary, purely because the stored format
  changed; the run after that is accurate again.

## v1.5.6

### Fixed
- **Closed a gap versus the report's own design intent** (Summary of
  changes → per-category counts → every present item listed): several
  categories had a `show...` toggle that was respected for the console
  log, but whose name list was never actually rendered into the emailed
  HTML report, so those items were invisible in the report itself, even
  though they were toggled "on". Fixed for:
  - **Apps**: new `showStableApps` toggle + list. Previously there was no
    way to see which apps were in the (majority) Stable channel; only
    Test/Development/disabled/crashed/updateable apps were named
    anywhere.
  - **Devices**: Infrared devices (`showIRDevices` existed but its list
    was console-only).
  - **Z-Wave**: Router, Unsecure, Secure (S0), Secure (S2 Authenticated),
    Secure (S2 Unauthenticated) device lists; all five toggles existed
    but were console-only.
  - **Zigbee**: Router, End device lists; both toggles existed but were
    console-only.

  No new data is collected; all of this was already tracked internally
  for counts and Summary diffs, this just also surfaces it in the detail
  report, consistent with every other named category.

## v1.5.5

### Added
- **Forum-requested: filter Homey's built-in "example-xxx" HomeyScript
  scripts out of the HomeyScript scripts count/list by default.** Every
  Homey ships with a set of example scripts (`example-hello-world`,
  `example-fetch`, `example-tag`, etc.) that aren't something you added
  yourself, so they were just cluttering the count and name list. New
  toggle: `showExampleScripts` (default `false`) brings them back if
  wanted.

## v1.5.4

### Fixed
- **Fixed the HomeyScript `getAppSettings` failure on Homey Self-Hosted
  (SHS).** This was the last remaining item from the forum's SHS bug
  report. The v1.5.3 diagnostic logging found the exact cause: on SHS,
  the returned object only has `id`, `uri` and `scripts`, with no
  `tokens` field at all (confirmed by a forum tester's log: "Cannot
  convert undefined or null to object — result keys: id, uri, scripts").
  The script unconditionally called `Object.keys(result.tokens)`, which
  threw when that field was missing, losing the ENTIRE result, including
  the scripts list, which was actually being returned correctly all
  along. Fixed by defaulting `result.tokens` to `{}`: token count now
  correctly shows 0 on SHS (matching reality: there's no tokens field
  there), and the HomeyScript scripts list now shows up as expected. All
  three SHS issues from the forum report are now fixed (v1.5.1
  WiFi/Ethernet, v1.5.2 backup-status, this one); nothing currently
  planned/outstanding for SHS.

## v1.5.3

### Changed
- **Diagnostics only, no user-facing behavior change.** The HomeyScript
  `getAppSettings` call (failing on SHS at the time) now logs the actual
  error message instead of a fixed "Failed: Getting HomeyScript" text,
  and, if the API call itself succeeded but processing its result threw,
  also logs the top-level keys of the returned object. Since a tester
  confirmed the app id is correct on SHS and another app's
  `getAppSettings` call works fine there, the likely cause is that the
  API call succeeds but returns a differently-shaped result on SHS (e.g.
  no `scripts`/`tokens` field), which the script's own processing code
  wasn't expecting. This will confirm that on the next SHS test run
  instead of guessing.

## v1.5.2

### Fixed
- **Fixed the backup-status check running (and failing) on Homey
  Self-Hosted (SHS).** Reported on the same forum thread as the
  WiFi/Ethernet issue above ("Failed: Getting last backup" in the
  tester's log). Cause: the backup check was gated behind the same
  `homeyPlatformVersion === 2` condition, which SHS also satisfies, even
  though `Homey.backup.getOptionLastSuccessfulBackup()` isn't supported
  there. Fixed using the same `isSelfHosted` detection added in v1.5.1,
  but applied only to the backup check, not the whole post-2022-gated
  block, since storage worked correctly on SHS in the tester's log and
  keeps running as before. "Last backup" now shows "-" on SHS instead of
  a misleading "⚠️ No backup found", and the stale-backup Summary
  warning (added in v1.5.0) is naturally skipped there too, since it
  only fires when a backup date is actually available. Throttling and
  images checks are unaffected. The remaining `getAppSettings` SHS issue
  was resolved next, in v1.5.4.

## v1.5.1

### Fixed
- **Fixed a false "⚠️ WiFi/Ethernet disconnected" Summary finding on
  Homey Self-Hosted (SHS).** Reported on the forum, with a SHS tester's
  console log confirming it (WiFi/Ethernet both showed "not connected"
  despite the report itself sending successfully). Cause: the
  WiFi/Ethernet check was gated behind `homeyPlatformVersion === 2`,
  assumed to mean "Homey Pro hardware post-2022", but SHS also reports
  `homeyPlatformVersion === 2`. SHS runs via the host machine's own
  network stack (no separate WiFi/Ethernet radios to query), so those
  fields come back `false` there regardless of actual connectivity.
  SHS is now detected separately via `homeyModelName` (confirmed exact
  string: `"Homey Self-Hosted Server"`, independent of core count,
  since that's a separate field, not part of the model name) and
  excluded from just the WiFi/Ethernet check; those fields now show
  "-" on SHS instead of a false alarm. Storage, throttling, backup and
  other post-2022-gated checks are untouched; no confirmed problem
  with those on SHS (storage worked correctly in the tester's log).

## v1.5.0

### Added
- **Homey firmware version changes are now reported in the Summary.**
  `report.version` was already captured and shown in the System table,
  but never compared against the previous scan, unlike almost every
  other tracked value. Now shows a Summary finding when it changes,
  e.g. "🏠 Homey firmware updated: 12.4.5 → 12.5.0." Separate from the
  existing `updateAvailable` check, which reports whether an update is
  *waiting to be installed*; this reports one that actually *was*
  installed.
- **Homey name changes are now reported in the Summary.** If the
  Homey itself is renamed, this now shows e.g. "🏠 Homey renamed:
  Smart Home Hub → New Name."
- **Stale backup warning.** New `staleBackupWarningDays` setting
  (default `7`): a Summary finding like "⚠️ Last backup is more than
  7 days old" fires whenever the last backup exceeds this many days.
  Unlike everything else in the Summary, this is a *threshold* check
  against the current backup age, not a scan-to-scan diff; it fires
  on every run where the backup is too old, whether or not that
  changed since the previous scan.
- **Images count is now diffed**, same count-only pattern as
  Zones/Total devices, e.g. "🖼️ Images: 3 → 5 (+2)."
- **Alarms are now diffed**: both total count and enabled count.
- **Moods are now diffed by name**, not just counted; same gap the
  Logic variables fix (v1.4.0) addressed for that category.
- **Zones are now diffed by name**, not just counted. Previously
  "📍 Zones: 8 → 9" didn't say *which* zone was added or removed; zone
  names are now collected into a list (alongside the existing
  id→name lookup used for Moods) and diffed consistent with the
  Apps/Flows naming-consistency work in v1.4.0.

## v1.4.1

### Changed
- **All name lists are now sorted alphabetically, consistently.**
  Previously only Devices (Virtual/IR/Other) and the Z-Wave
  subcategories (router/unsecure/S0/S2/battery) were sorted; Apps,
  Flows, the main Zigbee node list, Logic variables, HomeyScript
  scripts, Better Logic variables, Moods, Users, Group devices
  composition, and the main "All Z-Wave devices" list were not. This
  also affects the order of names shown in the Summary's added/removed
  findings, since those inherit the source arrays' order.
- **Reworded comments referring to "Homey Pro 2023" as a distinct
  model** (forum feedback): the Pro Mini and later models share the
  same platform/firmware as the original 2023 model, so "Homey Pro
  2023" was an inaccurate way to describe which models get backup/
  storage/throttling/images/group-devices support. Comments now say
  "Homey Pro models post-2022" instead. Documentation-only; the
  actual code check (`homeyPlatformVersion === 2`) was already
  model-agnostic.

### Fixed
- Removed a few redundant, incorrect re-sorts in console log lines
  (not visible in the email) that applied a numeric comparator
  (`(a, b) => a - b`) to arrays of device *names* (strings), which
  doesn't work on strings. The underlying data was already correctly
  alphabetically sorted by that point; the broken re-sort call is
  simply removed. (Numeric sorts on actual node ID numbers, e.g.
  Z-Wave unreachable/unknown nodes, are correct as-is and untouched.)

## v1.4.0

### Added
- **Logic variables and Better Logic variables are now tracked by
  name**, not just counted by type. Fixes two long-standing
  inconsistencies versus every other category (Apps, Flows, Devices,
  Z-Wave, Zigbee):
  1. The Summary previously only showed a bare count change for these
     ("Logic variables: 15 → 17 (+2)"), never which variables were
     created/deleted. Now named, like everything else.
  2. The "🧠 Logic & Scripts" detail section previously showed only
     counts, with no name list underneath (unlike almost every other
     section). Now has toggle-controlled name lists, via new toggles:
     `showLogicVariables`, `showHomeyScriptScripts`,
     `showBetterLogicVariables` (HomeyScript scripts already had name
     tracking internally for the Summary diff; this just also
     surfaces it in the detail report).

### Documentation
- Added a Troubleshooting note explaining that identical Zigbee
  devices of the same model can consistently show "(unknown type)" on
  one unit while an otherwise-identical unit doesn't. This reflects
  Homey's own Zigbee mesh/pairing-info cache for that specific node,
  not a script issue. Re-pairing the affected device is the suggested
  fix, outside the script's scope.

## v1.3.0

### Fixed
- **HomeyScript script count could include a stray UUID-named entry.**
  Some ad-hoc/inline script runs (e.g. via an MCP bridge's "run this
  code directly" feature, without an explicit name) get auto-named
  after their own script ID instead of being left unnamed. These
  slipped past the existing `__mcp_run_*` and unnamed-entry filters
  and displayed as a raw UUID in the report and Summary. Now any entry
  whose name is exactly UUID-shaped is excluded too.
- **Renamed devices were reported as a misleading remove+add pair.**
  "Other devices" and "Virtual devices" were previously diffed by name
  only, so renaming a device (e.g. "Dewi" → "Smartphone Dewi") looked
  identical to deleting the old one and adding a new one. The diff now
  uses Homey's stable device ID instead of the name, so a rename shows
  up as a single "renamed" finding. Falls back to the old name-only
  diff for exactly one run if no ID-based snapshot exists yet (e.g.
  right after upgrading to this version); after that run, it's fully
  reliable and no device is ever silently missed.

### Changed
- **Zigbee section: removed the overlap between "All Zigbee nodes"
  and "Unknown type devices".** "Unknown type devices" was a subset of
  "All Zigbee nodes" shown a second time (by design, same pattern as
  "Apps" vs. "Disabled apps", but confusing in practice). Unknown-
  type nodes are now annotated directly in the "All Zigbee nodes" list
  instead (e.g. "Homey Weerterstraat (unknown type)"), so there's one
  list instead of two overlapping ones. Still controlled by the
  `showZigbeeUnknownDevices` toggle, which now governs the annotation
  rather than a whole separate section.
- **Script version moved from the email's top subtitle line to the
  footer** ("Automatically generated by HomeyScript vX.X.X."), so the
  subtitle is just the date/time.

## v1.2.0

Based on forum feedback from SingKT.

### Added
- **Named diffs for Z-Wave "newly unreachable" and "unknown type"
  nodes.** Previously these only showed a bare count change
  ("0 → 2"), not which nodes. Now shown with an actual name/ID list,
  consistent with every other diffed category.

### Changed
- **Summary items with a name list are now rendered as a proper
  bulleted sub-list**, instead of one comma/and-joined sentence (e.g.
  "2 Z-Wave devices added since previous scan: Plug 1 and Device
  door"). Much easier to scan when there are more than 1-2 items.

### Fixed
- **Systemic bug: toggling off a `show...` name-list setting used to
  silently break the Summary diff and snapshot for that category.**
  The diff/snapshot code was reading from the same toggle-gated array
  used for on-screen display; once that array was emptied by the
  toggle, comparisons against it were meaningless. The underlying data
  is now always kept complete regardless of display settings; toggles
  only affect what's *shown* in the detail report, never what's
  *compared* in the Summary or saved for the next run.
- **A toggled-off section's header stayed visible with a misleading
  "— none —"** in the detail report (e.g. "Battery devices" showing
  "none" when the list was simply hidden by
  `showZwaveBatteryDevices = false`, not because there were zero
  battery devices). Fixed: the section (header + list) is now skipped
  entirely when its toggle is off.

## v1.1.3

### Fixed
- **HomeyScript script count could include a stray raw-ID entry.**
  Some ad-hoc/inline script runs (e.g. via certain developer/debugging
  tools' "run this code directly" feature, without saving it as a
  proper script) leave behind an unnamed, ID-less entry. The existing
  filter only excluded entries explicitly named `__mcp_run_*`; nameless
  entries fell through and displayed as a raw UUID in the report and
  in the Summary (e.g. "1 HomeyScript scripts added since previous
  scan: 6eed9e95-..."). Now any entry without a name is excluded, the
  same as the `__mcp_run_*` ones already were.

## v1.1.2

### Changed
- **Email sending is now wrapped per recipient in try/catch.**
  Previously, if the email-sending app returned an error (e.g. an
  invalid address), the whole script crashed uncaught. Now such
  errors are caught, logged, and reported in the script's return
  value, and sending continues for any other recipients.
- Note on scope: this can only catch errors the sending app actually
  reports back as a rejected promise. Many real-world failures (e.g. a
  bad SMTP password) happen asynchronously inside the sending app
  itself and are never surfaced to the caller at all; in that case
  the action call still resolves normally, the script still logs
  "sent", and there's nothing this script can detect. Prompted by a
  forum report where "sent" was logged but no email arrived; see the
  README's new Troubleshooting section for how to diagnose that case.

## v1.1.1

### Fixed
- **Critical: the script always reported "first scan", every single
  run, forever.** Cause: the comparison snapshot (Logic variable
  `Overview_previous_snapshot`) was only ever *updated* if it already
  existed; the script never actually *created* it. On any Homey
  where that variable didn't already exist (i.e. most fresh
  installs), it silently never got created, the snapshot was never
  saved, and every run started from scratch with nothing to compare
  against. Fixed by creating the variable automatically if it's
  missing. Reported by a user on the forum running a Homey Pro 2023;
  thank you for flagging it. If you're upgrading from an earlier
  version, the very next run after updating will still say "first
  scan" (there's genuinely nothing to compare against yet at that
  point), but the run after that will correctly show a comparison.

## v1.1

### Added
- **Last successful backup**: date/time of the last backup, plus how
  long ago (Homey Pro 2023 only).
- **Storage usage**: total/free disk space (Homey Pro 2023 only).
- **Memory usage**: total/free RAM.
- **Throttling & under-voltage status**: shown in the System table,
  and reported in the Summary as a finding when it starts or stops
  happening (same transition-only pattern as WiFi/Ethernet).
- **Images**: count of images stored on Homey (Homey Pro 2023 only).
- **Moods**: count and names (grouped by zone). Safe even if the
  Moods feature isn't in use at all, or isn't available on your Homey;
  reports 0 without erroring.
- **Alarms**: count of alarm clocks, and how many are enabled.
- **Apps by channel**: breakdown into Stable / Test (beta) /
  Development (sideloaded), alongside the existing SDK version
  breakdown.
- **Group devices** (Homey Pro 2023 native Device Groups): count and
  composition (which member devices belong to which group). Group
  container devices get their own category instead of being lumped
  into "Other devices".
- **Zigbee "unknown type" devices**: Zigbee nodes that are neither a
  Router nor an End Device now get their own category, instead of
  silently disappearing from the Router/End Device breakdown. (Your
  Homey hub itself typically shows up here; that's expected.)
- **`onlyShowDetailsOnChange` setting**: when `true`, sends a short
  Summary-only email on runs where nothing changed, and only includes
  the full detail report on runs that found something. Defaults to
  `false` (always show the full report). The very first run always
  includes the full report regardless of this setting.
- **Version header**: the script now has a version banner at the
  top, a `VERSION` constant, and shows the version number in the
  email itself (next to the date).

### Changed
- **Apps: "disabled" and "crashed" are now separate categories**
  (previously combined into one "disabled/crashed" bucket), both in
  the detail report and in the Summary diff.
- **Capitalization**: Summary finding labels ("Basic flows...",
  "Advanced flows...", "Apps...", "User(s)...") are now capitalized
  consistently with the rest of the report; previously they started
  with a lowercase letter (e.g. "1 basic flows disabled...").
- **Email footer** simplified to "Automatically generated by
  HomeyScript." This no longer references a specific schedule or flow
  name, which could go stale (e.g. if you changed from weekly to
  daily, or renamed the triggering flow).
- **Timezone** for the date/time shown in the email (and now also the
  backup date) is set via an explicit `TIMEZONE` constant, instead of
  relying on the HomeyScript sandbox's default timezone (which can be
  UTC regardless of where your Homey actually is, causing times to be
  off by a few hours).
- **Apps/Basic flows/Advanced flows "created" and "deleted"** in the
  Summary now show the actual name(s) in bold, instead of a bare
  count change (e.g. "76 → 78 (+2)"), consistent with how disabled/
  broken items were already shown.

### Fixed
- **Duplicate reporting on deletion**: an item that was, say, both
  disabled *and* deleted between scans used to be reported twice (once
  by the disabled-subset check, once by the population-level check).
  Deletions are now reported exactly once.
- **Zigbee router/end-device classification**: the type comparison was
  case-sensitive and didn't match what the Homey API actually returns,
  so every Zigbee node was incorrectly falling into "unknown type".
  Comparison is now case-insensitive.

## v1.0

- Initial release. Builds a full system overview (system info, apps,
  basic + advanced flows, logic variables, HomeyScript scripts,
  devices [virtual, infrared, other], Z-Wave, Zigbee) and emails it as
  HTML.
- **Summary & Actions** section comparing against the previous run
  (stored in a Logic variable, `Overview_previous_snapshot`), showing
  what changed: broken/disabled flows and apps, WiFi/Ethernet drops,
  new users, devices added/removed, and more, with item names in
  bold where available.
- Destination email address(es) passed in as a flow argument (not
  hardcoded), supporting multiple comma/semicolon-separated
  recipients, so the script is easy to share and reuse.
- UniFi network-presence "devices" excluded from all counts and diffs
  (they churn constantly and would flood the summary with noise).
- `__mcp_run_*` HomeyScript scripts excluded from the script count
  (internal leftovers from certain AI/MCP bridge integrations).

## Ideas for later (not scheduled)

Bigger architectural considerations, distinct from the small fixes
tracked per-version above; not committed to, just kept in mind.

- **Per-section master toggle to hide a whole category, not just its
  name lists.** Raised on the forum: with every `showZwave...`/
  `showZigbee...` toggle set to `false`, the "📡 Z-Wave" / "📶 Zigbee"
  section headers and summary line (e.g. "0 nodes, 0 unsecure, 0 S0,
  …") still appear in the detail report; only the name lists beneath
  them are toggle-gated. This is intentional and consistent with every
  other category (Apps, Flows, Devices Overview, Logic & Scripts also
  have no master toggle, only their name lists do), so it's not a bug
  specific to Z-Wave/Zigbee. Adding a "hide this whole section"
  toggle would need to apply uniformly across all categories to stay
  consistent, which is a broader change than a single-category fix;
  worth doing as one deliberate pass if picked up, not piecemeal.
- **Move the ~35 `showX` toggles out of the script into a Google
  Sheet.** Instead of hardcoded `const showX = true/false` lines, the
  script would read current settings from a Sheet (one row per toggle,
  an on/off checkbox column, room for a comment per toggle) via the
  existing Google Sheets integration used for the "handleidingen"
  app. Considered against two alternatives:
  - *Homey dashboard tiles* (one boolean Logic variable per toggle,
    shown as native Homey dashboard tiles): stays fully inside Homey,
    minimal script change, but ~35 separate tiles is a lot of visual
    clutter for a dashboard.
  - *A real Homey app with a Settings page*: by far the nicest UX
    (grouped, searchable, tooltips), but requires the full Apps SDK
    rewrite already discussed separately; biggest investment.
  - **Chosen direction if/when picked up: the Google Sheet**, as the
    best balance of readability (a table beats dozens of tiles) versus
    effort, and it fits the existing Sheet-based workflow.
