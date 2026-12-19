# Homey Overview v2.1.1 - scheduled system report by email

A HomeyScript that builds an HTML overview of your Homey system: system
info and uptime, update availability, apps (with channel and
disabled/crashed breakdown), basic and advanced flows, logic variables,
HomeyScript scripts, devices (virtual, infrared, other, group devices),
Z-Wave, Zigbee (incl. stale/not-responding nodes), low-battery devices,
backup/storage/memory health, throttling/under-voltage status, images,
moods, alarms, users, and zones, and emails it to you.
On every run it also compares against the previous run and puts a
"Summary & Actions" section at the top of the email, highlighting what
changed (new broken flows, apps that started crashing, WiFi/Ethernet
drops, new users added, throttling, etc.), so you don't have to read
the whole report every time. Optionally, that same Summary can also be
sent to WhatsApp via CallMeBot, for a quick phone notification alongside
the full email.

## What you need

1. **A Homey ;-)** (Homey Pro, or Homey Self-Hosted). Some system-health
   fields (backup, storage, throttling, images, group devices) only
   populate on Homey Pro models from 2023 onward.
2. The **HomeyScript** app installed (App Store, search "HomeyScript").
3. An **email-sending app** installed on Homey that provides an HTML
   "send email" flow action card; the script is written for the
   **"Email Sender" / "Email versturen"** app's `sendhtml` action card
   specifically — install that app from the App Store. If you use a
   different email app, see "Using a different email app" below for
   how to point the script at its own action card instead.
4. An email client isn't required on your end: the script sends the
   email itself, using the email-sending app on Homey. You just need
   an inbox that can render HTML email (Gmail, Outlook, etc.) to
   receive it in.
5. *(Optional)* If you also want the Summary sent to WhatsApp: the
   **CallMeBot** app (App Store, by Robin de Gruijter, app id
   `com.gruijter.callmebot`), with a WhatsApp device added in it. Not
   needed for the email report — see "WhatsApp notifications" below.

## Installation

1. Open the **HomeyScript** app on Homey (in the Homey app: More →
   Apps → HomeyScript → Scripts), or use the HomeyScript web editor.
2. Create a new script, name it e.g. `homey-overview`.
3. Copy the entire contents of `homey-overview.js` into it.
4. Near the top of the script, find this line:

   ```js
   const DEFAULT_MAIL_TO = 'your.email@example.com';
   ```

   Replace `your.email@example.com` with your own email address. This
   is only the *fallback* address used if you run the script manually
   from the script editor without an argument; see the next section
   for the normal way to run it.
5. Just below that, find:

   ```js
   const TIMEZONE = 'Europe/Amsterdam';
   ```

   Change this to your own IANA timezone name (e.g. `America/New_York`,
   `Europe/London`, `Asia/Tokyo`) if you're not in the Netherlands. This
   controls the date/time shown in the email; the HomeyScript sandbox's
   default timezone can be UTC regardless of where your Homey actually
   is, so without this the displayed time can be off by a few hours.
6. Just below the timezone, find:

   ```js
   const onlyShowDetailsOnChange = false;
   ```

   Leave this `false` if you want every email to include the full
   detail report (System, Apps, Flows, Devices, etc.) below the
   Summary, the default. Set it to `true` if you'd rather get a short
   Summary-only email on runs where nothing changed, and only see the
   full detail report on runs that actually found something. The very
   first run always includes the full report either way, since there's
   nothing to compare against yet.
7. Just below that, find:

   ```js
   const staleBackupWarningDays = 7;
   ```

   This controls the Summary's stale-backup warning (e.g. "⚠️ Last
   backup is more than 7 days old"), which fires whenever your last
   successful backup is older than this many days. Unlike most of the
   Summary, this isn't a scan-to-scan diff, so it keeps firing on every
   run until a fresh backup completes. Change the number to taste. Only
   relevant on Homey Pro models post-2022, where backup date is
   available at all.
8. A bit further down, find:

   ```js
   const zigbeeStaleDays = 3;
   ```

   This controls when a Zigbee node is flagged in the Summary as "not
   responding", based on that node's own last-seen timestamp on the
   Zigbee network (the Zigbee equivalent of the Z-Wave "newly
   unreachable" check). Some battery-powered end-devices sleep for
   hours between reports by design, so a very low value here can cause
   false positives; raise it if you see those.
9. Just below that, find:

   ```js
   const lowBatteryWarningPercent = 20;
   ```

   This controls the Summary's low-battery warning: any device
   reporting a battery percentage at or below this threshold (or a
   plain low-battery flag with no percentage) is flagged once, when it
   newly crosses the threshold. Applies to any device type (Zigbee,
   Z-Wave, Wi-Fi, etc.), not just Z-Wave. Devices of class "car" (EVs)
   are excluded, since they normally sit below most reasonable
   percentages during ordinary use.
10. Save the script. (There's also a `VERSION` constant a bit further
    down; no need to touch it unless you start modifying the script
    yourself, in which case bumping it helps you tell reports apart.)

## Running it manually (quick test)

Open the script in the HomeyScript editor and press **Run**. Since no
argument is passed, it will use `DEFAULT_MAIL_TO` from step 4 above.
Check your inbox for an email titled "Homey Overview — [date]".

## Running it automatically (recommended)

Rather than hardcoding your email address, the script reads it from a
**flow argument**, so you (or anyone else who reuses this script) never
have to edit the script itself to change the recipient.

1. Create a new **basic flow** in Homey.
2. **When:** add a time-based trigger card (e.g. "every day/week at a
   specific time"; the app you use for this depends on what you have
   installed, Homey's built-in Better Logic or a simple time card both
   work).
3. **Then:** add the HomeyScript action card **"Run script with
   argument"** (not the plain "Run script" card), choose the
   `homey-overview` script, and in the argument field enter your email
   address, e.g.:

   ```
   you@example.com
   ```

   You can pass multiple recipients separated by a comma or semicolon,
   e.g. `you@example.com, partner@example.com`; the script will send
   one email per recipient.
4. Save and enable the flow.

## What the "Summary & Actions" section does

The script stores a snapshot of your system's state (as JSON) in a
Logic variable called `Overview_previous_snapshot`. You don't need to
create this variable yourself; the script creates and updates it
automatically on every run. On the very first run there's nothing to
compare against yet, so the summary will just say so; from the second
run onward it will show what changed since the last run.

If you ever want to reset the comparison baseline (e.g. after a big
manual reorganization you don't want flagged as "changes"), just delete
the `Overview_previous_snapshot` logic variable; it will be recreated
on the next run.

Since v1.8.0, this snapshot also includes each app's current version
string, keyed by app ID (`appVersionsById`). This isn't shown anywhere
in the email itself — it's there purely so an external script or tool
reading the snapshot (e.g. via the Homey API) can build a history of
app versions over time, for something like "when did app X update to
version Y", which nothing in the script or its emails recorded before
this version. If you don't have any such external tool, you can safely
ignore this field entirely; it changes nothing about the report itself.

Since v2.1.0, the snapshot also includes a fingerprint of each app's
settings (`appSettingsFingerprints`, keyed by app ID). This powers a new
Summary finding, "⚙️ App settings changed", which flags when an
installed app's settings have changed since the previous scan. This is
a deliberately coarse, once-a-day approximation: Homey itself doesn't
track a real last-changed time for app settings, so this can only say a
given app's settings changed *sometime* since the previous scan — not
at what exact time, and not which specific setting changed. The
HomeyScript app's own "settings" (which are really just your saved
script code) are excluded from this check, since otherwise every edit
to any script — including this one — would falsely trigger it.

Since v2.1.1, this check also auto-detects apps that aren't really
tracking user settings at all, but instead store continuously-changing
data (logs, counters, live values) in the same place — a handful of
apps do this (confirmed live: CountDown, MCP AI Bridge, HomeWizard,
Watts Vision Community and Ziggo Next). Such an app is flagged normally
the first time, but if it then keeps changing every single run, further
changes are silently skipped until it has one quiet run again — you'll
see a one-time "🔇 App settings check paused" notice the moment an app
is recognized as one of these, so you always know which apps this
applies to. See "Notes / known limitations" below for the one trade-off
this introduces.

The script also creates and maintains a second logic variable,
`Overview_storage_diagnostic`, used only for the rare case where the
Storage row in the System table shows "-" instead of an actual value.
When that happens, this variable is updated with the timestamp and the
actual error message (or unexpected result shape) from that failed
attempt, so you can check it later even though the run itself only
happened via a scheduled flow (HomeyScript doesn't keep console log
output from flow-triggered runs anywhere retrievable after the fact).
You don't need to do anything with this variable unless you're
troubleshooting a "Storage: -" report; it's safe to ignore otherwise,
and safe to delete if you want (it will be recreated on the next run).

Most changes are reported with the actual item name(s) in **bold**
(e.g. "2 Basic flows created since previous scan: **Flow A** and
**Flow B**") rather than just a bare count. A few categories (logic
variables, zones, total device count) are count-only, since a
meaningful name list either isn't available or isn't worth the noise.

## WhatsApp notifications (optional)

Besides the HTML email, the script can also send a short, plain-text
version of the Summary & Actions section straight to WhatsApp, using the
community **CallMeBot** Homey app. This is entirely optional and off by
default.

Unlike the email step (which just needs a generic "send email" app),
WhatsApp needs one specific app, because the script looks up your
CallMeBot device by its driver ID:

1. Install the **CallMeBot** app from the App Store (by Robin de
   Gruijter, app id `com.gruijter.callmebot`).
2. In the CallMeBot app, add a new **WhatsApp** device. Its setup will
   walk you through registering with CallMeBot's free personal API (a
   one-time WhatsApp message to get your API key) and ask for your phone
   number and that key — enter them there, in the device's own settings.
   They're stored on the device itself, not in this script.
3. In the script, find this line near the top:

   ```js
   const sendWhatsAppSummary = false;
   ```

   Set it to `true`.
4. Save the script. From the next run onward, you'll get the Summary on
   WhatsApp as well as by email.

Notes: the script finds your CallMeBot WhatsApp device automatically (by
its driver, regardless of what you named it), the same way it finds the
email-sending app, so there's nothing to configure beyond step 2 above
and no phone number or API key ever appears in the script text — handy
if you ever share or paste this script elsewhere. It's a free,
community-run service (both the CallMeBot API itself and the Homey app
wrapping it), not an official WhatsApp product, so it can occasionally
be temporarily over capacity for new registrations (existing devices
keep working); a failed WhatsApp send is logged and reported in the
script's result, but never blocks the email from being sent. Only the
Summary is sent, never the full detail report, and it's sent on every
run regardless of the `onlyShowDetailsOnChange` setting below.

## Toggles

At the very top of the script there's a block of `const showX = true;`
lines. Each one controls whether a particular list of names (e.g.
disabled apps, Stable-channel apps, Infrared devices, broken flows,
Z-Wave battery devices, Zigbee router devices) is included in the
email, or only counted. Set any of them to `false` if you want a
shorter email. `showExampleScripts` works the other way round: it
defaults to `false` and hides Homey's own built-in example
HomeyScript scripts from the count; set it to `true` to include them.
`sendWhatsAppSummary` is a separate setting further up (see "WhatsApp
notifications" above); it turns on an extra notification channel
rather than a name list, and needs the CallMeBot app + a WhatsApp
device set up first (see that section) before turning it on.

For the full version history, see CHANGELOG.md.

## Troubleshooting

**The script says "sent" but I never received the email.**

That message only means Homey successfully *called* the send-email
action, not that the email was actually delivered. If it fails
silently after that point (e.g. an SMTP authentication error), the
script has no way of knowing.

This is almost always an account/authentication issue with your
email-sending app itself, not with this script. Check that app's own
setup instructions on its App Store page. For example, the "Email
Sender" app requires a Gmail
[app password](https://support.google.com/accounts/answer/185833)
instead of your normal Gmail password when sending through Gmail's
SMTP servers.

A quick way to confirm it's not this script: use the "test settings"
option in your email-sending app directly (bypassing this script
entirely). If that test email also doesn't arrive, the issue is
confirmed to be in that app's configuration, not here.

**Some Zigbee devices of the exact same model show "(unknown type)"
while identical ones don't.**

This isn't a script bug; the script only reports what Homey's Zigbee
API returns for each node's `type` field. It's possible for a Zigbee
mesh to have incomplete pairing/routing info cached for one specific
node, even when another device of the exact same model (installed the
same way) reports correctly. This has been observed consistently
across multiple scans (i.e. it's a stable state for that node, not a
one-off glitch), so it reflects something about that node's entry in
Homey's Zigbee mesh, not a transient issue.

If you want to try to fix it: removing and re-pairing the affected
device(s) is the most likely way to get Homey to re-cache the node's
type correctly. This is a Homey/Zigbee-mesh matter, not something the
script can detect or correct.

## Using a different email app

The script sends mail via this line near the bottom:

```js
await Homey.flow.runFlowCardAction({
  id: 'homey:app:email.sender:sendhtml',
  args: { mailto: addr, subject: 'Homey Overview — ' + dateStr, body: html }
});
```

If you use a different email-sending app, you'll need to find its flow
action card ID and adjust the `id` and `args` here to match. You can
find installed apps' card IDs via the HomeyScript API (e.g.
`await Homey.flow.getFlowCardActions()`) or by checking the app's
documentation.

## Notes / known limitations

- Report language is English throughout.
- Requires Homey's newer `homey-api` v2 (should be the case for any
  reasonably up-to-date Homey Pro firmware). Some fields (WiFi/Ethernet
  status) may not populate on very old firmware.
- Gmail often doesn't support the in-email "back to top" anchor links;
  most other email clients do.
- Devices created by the UniFi app (network-presence "devices" for
  clients like laptops or phones) are automatically excluded from all
  counts, since they constantly appear/disappear and would flood the
  summary with noise. Harmless if you don't use the UniFi app.
- HomeyScript scripts named `__mcp_run_*` are excluded from the script
  count; these are internal leftovers from certain AI/MCP bridge
  integrations, not real user scripts. Harmless if you don't use one.
- Long name lists (apps, devices, Z-Wave/Zigbee nodes, etc.) render in
  2-4 CSS columns instead of one long single-column list, to cut down on
  scrolling (forum-requested, added in v2.0.0). This relies on CSS
  `column-count` on the list, which Gmail (web and apps) fully supports.
  Mail clients that don't support it — notably Outlook desktop — simply
  fall back to a single column; nothing breaks, you just don't get the
  space saving there. No setting for this — it's automatic, and picks
  the column count per list based on both its length and how long its
  entries are.
- The "⚙️ App settings changed" Summary finding (forum-requested, added
  in v2.1.0) is a coarse, once-a-day approximation: the script
  fingerprints every app's settings and flags when that fingerprint
  differs from the previous day's scan. It can only say an app's
  settings changed *sometime* since the previous scan, not at what
  exact time, and not which specific setting changed — Homey itself
  doesn't track real per-setting timestamps at the platform level, so
  that's the most this script can offer. The HomeyScript app's own
  settings (really just your saved script code) are excluded from this
  check. Since v2.1.1, an app that keeps changing on every single run
  (some apps store logs/counters in their settings, not just user
  options — observed for CountDown, MCP AI Bridge, HomeWizard, Watts
  Vision Community and Ziggo Next) is auto-detected and silenced after
  being flagged once, with a one-time "🔇 App settings check paused"
  notice when that happens. Trade-off: if such an app's settings
  storage never has a quiet run again, a genuine setting change you
  make yourself afterward won't be reported for that app either — the
  check effectively treats it the same as an excluded app from that
  point on.

## License / sharing

Feel free to modify, extend, and re-share this script.
