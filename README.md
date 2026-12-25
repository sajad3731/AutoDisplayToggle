# AutoDisplayToggle

A macOS menu bar utility that turns the MacBook's built-in display **completely
off** whenever an external monitor is connected, and brings it back when the
external monitor is disconnected.

Unlike closing the lid (clamshell mode), this keeps the laptop open and cool
with the internal panel fully dark — no glow, no wasted backlight.

## Why

macOS has no built-in way to disable the internal display while keeping the lid
open. The usual workarounds either require clamshell mode, or leave the panel
logically "off" while the backlight is still lit.

## What "completely off" means here

Turning the display off takes **two** independent steps, and skipping either one
leaves the job half done:

1. **Disabling the display** removes it from the desktop so no windows land on
   it — but the panel's backlight stays powered. Measured on an Intel MacBook
   Pro, a disabled internal display still reported a hardware backlight level of
   `113/1024` in the IORegistry. The screen is black but visibly glowing.
2. **Setting brightness to zero** actually powers the backlight down.

The backlight is independently settable *while* the display is disabled, which
also means it can come back on by itself — macOS restores it across sleep/wake,
and the ambient light sensor will happily brighten a display that is supposed to
be off. This app therefore treats zero brightness as state to be maintained, not
a one-time action.

Zero brightness has a price at wake. WindowServer brings the displays back from
sleep only once the built-in backlight is above zero (its log prints `Linear
brightness after wake`), so a Mac woken with the lid open and the panel at zero
stays black on **every** display, the external monitor included, until the lid
is closed and opened. The app works around it by lighting the panel for a
moment after such a wake; see *How it works*.

## Requirements

- macOS 14 or later (developed and tested on macOS 26.7, Intel MacBook Pro)
- Xcode Command Line Tools, for `swiftc`:
  ```bash
  xcode-select --install
  ```

Apple Silicon is untested. The approach is not architecture-specific, but the
private APIs below may behave differently.

## Install

### Download

Get the latest `AutoDisplayToggle-<version>.dmg` from
[Releases](https://github.com/sajad3731/AutoDisplayToggle/releases), open it and
drag **AutoDisplayToggle** into **Applications**. The build is universal (Intel
and Apple Silicon).

Release builds are not notarized, so the first launch says macOS cannot verify
the app. Either open **System Settings → Privacy & Security** and click
**Open Anyway**, or clear the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/AutoDisplayToggle.app
```

### Build from source

```bash
git clone https://github.com/sajad3731/AutoDisplayToggle.git
cd AutoDisplayToggle
./build.sh --install
```

`build.sh` compiles the binary; `--install` also packages it into
`/Applications/AutoDisplayToggle.app` and launches it. Without `--install` it
just builds into `build/`.

To start it automatically, use **Start at Login** in the app's own menu — it
registers the app with `SMAppService`, the same mechanism as System Settings →
General → Login Items. If macOS wants the login item approved, the row says
`Approve…` and clicking it opens that settings pane.

## App icon

The icon is built from `Icon/icon.png` — replace that file with your own to
change it, then re-run `./build.sh --install`:

- Use a **square** PNG, ideally 1024×1024. `build.sh` renders every size macOS
  asks for (`sips` + `iconutil`) into `Contents/Resources/AppIcon.icns`, so the
  icon stays sharp in Finder, in notifications and in the Privacy & Security
  permission lists. A non-square source gets stretched.
- If you already have a finished `.icns`, commit it as `Icon/AppIcon.icns` and
  it is used as-is, no conversion.
- macOS caches icons aggressively. `build.sh` touches the bundle after
  installing, but if Finder still shows the old one, log out and back in.

If you previously pasted an icon onto the app in Finder (⌘I → paste), that is
stored as a custom-icon resource **on the bundle** and overrides the bundled
one. `build.sh --install` removes it so the icon in this repo wins.

Notifications show the same icon. They are posted through the
`UserNotifications` framework under the app's own bundle identity; the previous
`osascript` route made every notification appear as **Script Editor**. If
notification permission is refused, or the binary is run directly out of
`build/` (no bundle), it falls back to `osascript` and the Script Editor icon
comes back.

The menu bar icon is separate — it stays an SF Symbol, which adapts to
light/dark menu bars the way a full-color icon can't. It has three states, so
the menu bar alone says what the app is doing:

| Icon | Meaning |
| --- | --- |
| `display.2` | Switching on, internal display lit, or not there to switch (lid closed) |
| `display` | Switching on, internal display dark |
| `display`, dimmed | Switching off — the app is idle |

Hovering it shows the same summary as the top of the menu.

## Making permissions stick

macOS ties notification permission to the app's **code signing identity**, not
to its path. An unsigned or ad-hoc-signed app is identified by a hash of its own
bytes, so every rebuild is a different app as far as the system is concerned and
notifications fall back to `osascript` (which is why they show up as **Script
Editor**).

The keyboard shortcuts are not affected — they need no permission.

A self-signed certificate keeps the identity stable across rebuilds. Create one
once:

1. Open **Keychain Access → Certificate Assistant → Create a Certificate…**
2. Name: `AutoDisplayToggle Dev`, Identity Type: *Self Signed Root*,
   Certificate Type: **Code Signing**. Create it.

`build.sh --install` picks it up automatically by name; set `CODESIGN_IDENTITY`
to use a different one. Without it, the build falls back to an ad-hoc signature
and says so.

After switching identities, relaunch and allow notifications again — this time
it survives rebuilds.

If notifications still arrive as **Script Editor**, check
**System Settings → Notifications → AutoDisplayToggle** and allow them; the app
re-checks the setting as it runs, so there is no need to restart it. If the app
isn't listed there at all, it is not registered under its own identity — which
means the installed bundle is not the one this build produced.

## Usage

The app lives in the menu bar and needs no configuration — connect an external
monitor and the internal display goes dark within a few seconds. It is a
menu-bar-only agent (`LSUIElement`), so it has no Dock icon and no entry in the
app switcher.

Menu items:

| Item | What it does |
| --- | --- |
| *Status header* | Whether the internal display is lit, and how many external displays are connected |
| **Automatic switching** | Master switch — see below. The shortcut beside it is the one that does the same thing from the keyboard |
| **Restore brightness** | The level the internal panel comes back to |
| **Pause for 1 hour** | Switching off, resuming by itself an hour later. Only shown while switching is on |
| **Pause until displays change** | Switching off until a display is connected, disconnected or swapped for another. Only shown while switching is on |
| **Resume now** | Ends a pause early. Only shown while paused, with the time left beside it |
| *Display list* | Every connected display, built-in first, and whether it is on, off or mirrored. A setup with more displays than fit ends in *N more displays* |
| *Refresh rate* | Each external display's current rate, then every rate it offers at its current resolution, marked *pinned*, *auto skips*, *untested*, *unlocked* or *highest* where it applies. Picking one asks you to keep it, and reverts by itself otherwise |
| *N Hz unlocked* | A rate unlocked in the display override that macOS has not picked up yet. Says *reconnect display* |
| **Unlock N Hz…** | Shown when a monitor's EDID allows a higher rate at its native resolution than macOS lists. Adds that rate to its display override |
| **Remove unlocked rates…** | Takes an unlocked rate back out of the display override |
| **Always use highest rate** | Puts each external display on its best rate whenever it is connected or wakes, skipping any rate you reverted. Says how many displays a rate you picked by hand keeps lower. Only shown with an external display connected |
| **Match UI size on all displays** | Sets every display to the resolution that makes text and controls look the same size on each, from its physical size in the EDID. A size you pick in System Settings afterwards is kept for that monitor |
| **UI size** | Makes the matched size larger or smaller, about 6% per step, three steps each way. Only shown while matching is on, and moving it matches every display again, hand-picked ones included |
| **Notifications** | Silences the routine announcements. Warnings still come through, which the row says while it is off |
| **Stay awake with lid closed** | Switches system sleep off while an external display is connected, so the lid can close on battery too. Explains itself and asks for an administrator password the first time, to add a `sudoers` rule for `pmset`. Sleep comes back when the last external display is unplugged or the battery runs low. The row says *sleep off*, *no display* or *low battery* |
| **Start at Login** | Registers/unregisters the app as a login item |
| **Show Logs** | Reveals the error and event log in Finder, with the space it takes beside it. See *Logs* below |
| **Clear Logs…** | Deletes both log files after asking |
| **Reset Displays (Panic)** | Turns the app off and force-restores the internal display |
| **Quit AutoDisplayToggle** | Restores the internal display, then exits. <kbd>⌘</kbd><kbd>Q</kbd> while the menu is open |

The switches are real switches and the brightness control is a real slider:
using one leaves the menu open, so the status header and the display list above
update in place instead of making you reopen the menu to see what happened. The
whole menu refreshes once a second for as long as it is open. Every other row
closes the menu as usual. The arrow keys move through the rows and
<kbd>Return</kbd> picks one, which closes the menu, switches included.

**Pausing** is switching off with an end in sight: the internal display comes
back, and switching resumes on its own — at the deadline, or the next time a
display is connected, disconnected or swapped, which is the one for handing
your laptop to a projector. Displays going to sleep and waking up do not count.
Flipping the master switch by hand or **Reset Displays (Panic)** cancels a
pause. A pause is not remembered across a relaunch; the app always starts
switching.

**Restore brightness** is the level the internal panel is set to when it comes
back on. The app learns it from the panel whenever it is lit, so the slider is
usually already where you want it; setting it by hand pins it. Unlike the
switches, it does not change the brightness of a display right now — it decides
where the internal panel lands when it is re-enabled.

Only these are remembered across launches: **Notifications**,
**Restore brightness**, **Always use highest rate**, which refresh rates you
kept, reverted or picked by hand, **Stay awake with lid closed**, **Match UI
size on all displays**, **UI size**, and the sizes you picked by hand. They live in the app's own `UserDefaults`, so there is
no config file to edit. The same place also holds what the app keeps for
itself: the rate each monitor settled at, and what it needs to clean up after
a crash (a refresh rate trial in progress, sleep switched off).

Global shortcuts:

| Shortcut | Action |
| --- | --- |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>D</kbd> | Turn the app off |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>E</kbd> | Turn the app on |

**Off** means idle, not quit: the reconcile timer is stopped, the display
reconfiguration callback is unregistered, and the internal display is restored.
Only the menu bar item and the keyboard monitor stay alive — something has to
be running to hear <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>E</kbd>, so the
shortcut cannot quit the app. Use **Quit** for that.

The shortcuts are registered with `RegisterEventHotKey`, which reserves them
system-wide and **needs no permissions at all** — no Accessibility grant, no
prompt. They are bound to hardware key codes rather than typed characters, so
they keep working with a non-Latin keyboard layout (Persian, Arabic, …)
selected.

If another app has already claimed ⌃⌥⌘D or ⌃⌥⌘E, registration fails and the
app says so in a notification — macOS gives the combination to whoever asked
first. The menu then stops printing the shortcut beside the switch, rather than
advertising one that belongs to someone else.

**Refresh rate** works with whatever monitor is connected; nothing is set up
per monitor. It lists the modes macOS has for the display at its current
resolution, changes the rate and never the resolution, and keeps a HiDPI mode
HiDPI. Picking a rate writes it to the display preferences at once and asks
**Revert** or **Keep**. **Revert** is the default button, so <kbd>Return</kbd>
pressed in front of a black screen puts the old rate back; keeping a rate
takes a click. Some monitors spend ten seconds or more hunting for
their input after a rate change, so the countdown does not start until the
display has shown the new mode unchanged for 3 seconds (or 20 seconds have
passed, for a monitor that hunts without macOS noticing). It then runs for 45
seconds, starts over if the display changes again, and gives up after two
minutes at most. Running out reverts, so a rate that leaves the screen black
undoes itself. If putting the old rate back fails, the app says so and tries
again the next time that monitor shows up.

Answers are remembered per monitor (vendor, product and serial) and
resolution. **Revert** marks the rate *auto skips*: **Always use highest
rate** never picks it again, though you still can from the menu, and keeping
it later clears the mark. A countdown that runs out is not an answer and is not
remembered.

### Unlocking a rate the EDID leaves out

Some monitors list their highest rate at the native resolution only through
the range limits in their EDID, which Windows turns into a mode and macOS does
not. The app reads each external display's EDID and, when the limits allow a
common rate (72 to 240 Hz) above everything macOS lists at the native
resolution, offers **Unlock N Hz…**. The timing is VESA CVT reduced blanking,
version 1 or, if that needs too much bandwidth, version 2. It has to fit every
limit the EDID states: the vertical rate, the line rate, the pixel clock, and
the HDMI link clock if the monitor has an HDMI block.

Unlocking adds that timing to the display's override file,
`/Library/Displays/Contents/Resources/Overrides/DisplayVendorID-<vendor>/DisplayProductID-<product>`,
as `IODisplayEDID` data. It goes into a free slot of the EDID's CEA block, or
replaces the CEA timing least worth keeping (one below 60 Hz first). Anything
else in the override, such as a HiDPI scale list, is kept, and the original
file is copied to `~/Library/Application Support/AutoDisplayToggle/OverrideBackups`
before the first change. The folder belongs to root, so macOS asks for an
administrator password unless the file is already yours. The new file goes
to root inside the privileged command itself, never through a file your account
could swap while the password prompt is up; the `sudoers` rule for **Stay awake
with lid closed** is installed the same way, after `visudo` checks it. macOS reads the
override when the display connects, so the rate shows up as *reconnect display*
until you replug it or restart. Until you have kept an unlocked rate once,
**Always use highest rate** only switches to it through the Keep / Revert
dialog, at most once per launch.

This only works on Intel Macs. Apple Silicon ignores the EDID in display
overrides, and the unlock rows never appear there.

For example, the Samsung LS27B61x lists 2560×1440 at 60 and 37.5 Hz but allows
48–75 Hz, 112 kHz and 310 MHz. The unlock replaces the 37.5 Hz timing with
74.97 Hz at 304.25 MHz.

## How it works

The core is a **state reconciliation loop** rather than a chain of event
handlers. Every five seconds, and after every relevant system event, the app:

1. Re-resolves the built-in display's ID by scanning `CGGetOnlineDisplayList`
   for `CGDisplayIsBuiltin`.
2. Computes the desired state — internal off if any non-built-in display is
   active, or mirroring the built-in one (a hardware mirror set reports only
   its primary as active).
3. Compares it against the actual state (`CGDisplayIsActive`) and acts only on a
   mismatch.
4. If the internal display is meant to be off, enforces zero brightness
   regardless.

This design matters for two reasons.

**Display IDs are not stable.** macOS reassigns `CGDirectDisplayID` values across
sleep/wake. Caching the built-in display's ID at launch — the obvious
implementation — produces an app that works until the first wake, then silently
targets a dead ID forever, with only a relaunch to fix it. The ID cache is
dropped on every wake and every reconfiguration event.

**Idempotent, self-healing state.** Because every decision is a comparison
rather than a reaction, missed events and failed calls cannot wedge the app into
a wrong state; the next tick repairs it. Acting on events alone also invites
feedback loops, since disabling the internal display itself emits a display
reconfiguration event.

Other implementation notes:

- Display configuration calls are never made from inside
  `CGDisplayReconfigurationCallBack` — Apple documents this as unsupported, and
  it fails during the reconfiguration storm that follows a wake. The callback
  only schedules a debounced reconcile on the main queue.
- Brightness is saved before being zeroed and restored on re-enable, with a
  safety floor so a bad saved value can't leave you with a black screen.
- After six consecutive failed attempts the loop backs off for a minute and
  notifies you, then retries — it never stops permanently, so a transient
  refusal from the window server can't wedge the app until the next relaunch.
  A switch only counts as done once the next pass sees it, so one that reports
  success without taking effect backs off too. Switching the panel on when
  nothing else is on screen never waits out the back-off.
- Switching off runs in a helper: the app binary started with
  `--switch-off-builtin <id>`. macOS takes the panel off within a second, but
  `CGCompleteDisplayConfiguration` then waits ten seconds for an
  end-of-reconfiguration notice a disable never gets, and in the app that
  would freeze the menu and the shortcuts. If the helper cannot start, the
  switch runs in-process; anything that switches the panel on cancels it.
- While the screens sleep, nothing is switched: a sleeping monitor drops out
  of the active list and would read as unplugged. Only a wake, opening the
  menu, or keyboard or mouse input since the screens slept ends that state.
  Input usually lands a moment before the wake notification, so it counts as
  the wake itself, except during a dark wake, when the system is still asleep.
  With a monitor attached the panel also stays off through system sleep, and
  after a wake it is not switched on for four seconds, while the monitor comes
  back.
- **Refresh after wake.** When the displays go dark with the panel switched off
  and the lid open, a refresh is due on wake: about a second after it, if the
  external display reads active, the panel is switched on with its saved
  backlight, held lit for 1.5 seconds, and switched off again by the next pass.
  Without it every display stays black after the wake (see *What "completely
  off" means here*); switching the panel on with the backlight held at zero is
  not enough, and neither is a fresh mode set on the external display. The
  panel flashes briefly as the price. A screen sleep under five seconds, a
  closed lid, or a switch already made during the wake skips the refresh, and
  the two switches it causes send no notifications.
- With **Stay awake with lid closed** holding `pmset disablesleep` on, a small
  watchdog process switches sleep back on if the app dies; the next launch
  checks too. A refresh rate trial cut short by a crash or a forced power-off
  is reverted when that monitor shows up again.
- The internal display is re-enabled on every exit path the app sees — the
  Quit menu item, `applicationWillTerminate`, and `SIGTERM`/`SIGINT`/`SIGHUP`
  handlers. A crash or `kill -9` skips all of those, and the panel is switched
  off for the whole login session, so a second process covers them: the app
  binary started with `--restore-builtin-after <pid>` waits for the app to end
  and switches the panel back on with its saved backlight. After a clean exit
  it finds nothing to do.
- Unplugging the monitor while a switch-off is still waiting in its helper
  cancels the helper and switches the panel straight back on, instead of
  leaving every screen black for the ten seconds the helper waits.

### Logs

Everything the app does wrong, and the events around it, is logged on this Mac
only. Nothing is sent anywhere.

- **File:** `~/Library/Logs/AutoDisplayToggle/events.jsonl`, one JSON object
  per line (`ts`, `level`, `cat`, `msg`, `fields`). `ts` is local time with
  its offset (`2026-11-21T17:00:08.123+03:30`), so it lines up with
  `pmset -g log` and Console without converting. It rotates at 2 MB into
  `events.1.jsonl`, so at most about 4 MB is kept. A file moved to the Trash or
  deleted is started again with the next line. **Show Logs** in the menu
  reveals it in Finder and shows how much space both files take. **Clear
  Logs…** deletes both after asking; the fresh file starts with a
  `logs cleared` line.
- **Unified log:** the same lines, with your home folder written as `~`, under
  subsystem `com.user.AutoDisplayToggle`, for Console.app or:
  ```bash
  log show --last 1d --info --predicate 'subsystem == "com.user.AutoDisplayToggle"'
  ```

What gets a line:

- **Errors (`error`):** every failed CoreGraphics, DisplayServices, IOKit,
  `pmset`, hot key, notification or administrator-prompt call, with its status
  code; a switching loop that keeps failing; crash reports macOS wrote since the
  last launch.
- **Warnings (`warning`):** every warning notification, a run that didn't exit
  cleanly (crash, force quit, power loss), a panic reset. A run killed during
  logout, restart or shutdown is logged as such (`info`), not as a crash.
- **Behavior (`info`):** launch (version, macOS, model) and the settings it
  started with, each setting changed in the menu, exit and its reason,
  sleep and wake, displays added, removed or mirrored, each built-in switch
  with what it was decided from (`was`, `externals`, `lidClosed`), what asked
  for it (`trigger`), how long it took in total and per step (`steps`), and
  which attempt it was, passes held back while asleep or right after a wake
  (`passesHeld` on the wake and switch lines counts them),
  the refresh after a wake (`display refresh due after wake`, `displays
  refreshed after wake`), the backlight creeping up on a dark panel, refresh
  rate and UI size changes, Keep/Revert answers, desktop
  repairs, user actions, a changed time zone, whether macOS allows the app's
  notifications, and every notification, shown or silenced.

Messages that would repeat on the five-second loop are throttled: inside the
window they are only counted, per display where the message names one, and the
next line carries `repeats`. A count still waiting when the window ends, or when
the app exits, gets a line of its own with `repeatsOnly: true`. A screen change
that leaves the displays as they were last logged is one of these, with a window
of an hour.

Quick reads:

```bash
grep '"level":"error"' ~/Library/Logs/AutoDisplayToggle/events.jsonl | tail -20
```

```bash
jq -r 'select(.msg == "built-in display switched") | .fields.ms' ~/Library/Logs/AutoDisplayToggle/events.jsonl | sort -n | tail -5
```

### Private APIs

This app depends on undocumented Apple symbols:

- `CGSConfigureDisplayEnabled` (CoreGraphics) — enables/disables a display
- `DisplayServicesSetBrightness` / `DisplayServicesGetBrightness`
  (DisplayServices.framework, a private framework)
- `CGSGetNumberOfDisplayModes`, `CGSGetDisplayModeDescriptionOfLength`,
  `CGSGetCurrentDisplayMode` and `CGSConfigureDisplayMode` (CoreGraphics) — the
  full mode list with its HiDPI sizes, for **Match UI size on all displays**

There is no public API for disabling a display, so this is unavoidable. It also
means **a future macOS release can break this app without warning.** The
symbols are looked up when the app runs rather than linked, so a missing one
does not stop the app from starting: its calls fail and are logged, and a
warning says so when switching itself is affected.

## Caveats

- The app is **not signed with a Developer ID**. Without the self-signed
  certificate described under *Making permissions stick*, it is signed ad-hoc
  and notification permission has to be granted again after every rebuild.
- If the app starts while the internal display is already off at zero
  brightness, it cannot read a brightness level from the panel, and falls back
  to the remembered **Restore brightness** value (50% on a first run).
- In clamshell mode the built-in display isn't enumerated at all, so the app
  correctly does nothing.
- **Press <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>D</kbd> before unplugging
  the last external display** with the lid open, and wait for the internal
  panel to light up; <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>E</kbd> turns
  switching back on afterwards. Unplugged while the panel is switched off,
  macOS drops the panel and shows a virtual placeholder display instead: the
  panel can no longer be switched on (`CGSConfigureDisplayEnabled` returns
  1001), and the monitor stays dark when plugged back in. Only a restart
  recovers from that. Seen on an Intel MacBook Pro 16" (2019) with macOS 26.7;
  re-enabling either display, `CGRestorePermanentDisplayConfiguration` and
  keeping the discrete GPU active all failed to bring it back.

## Releasing

`release.sh` builds a universal binary (`x86_64` + `arm64`), packs it into
`build/release/AutoDisplayToggle-<version>.zip` and `.dmg`, and writes their
`SHA256SUMS`. The version comes from `CFBundleShortVersionString` in
`Info.plist`, so bump it first.

```bash
./release.sh
```

With `--publish` it also creates the GitHub release `v<version>` on the current
commit and attaches the files. It refuses to run with uncommitted changes or an
unpushed `HEAD`, so the tag always matches the build. It needs the GitHub CLI.
If `LOCAL_PROXY_URL` is set and `HTTPS_PROXY` is not, `gh` is sent through that
proxy.

```bash
./release.sh --publish
```

Without a Developer ID the app is signed ad-hoc and users have to clear the
Gatekeeper warning (see *Download*). With an Apple Developer account, set:

- `DEVELOPER_ID="Developer ID Application: Name (TEAMID)"` to sign with the
  hardened runtime.
- `NOTARY_PROFILE=<name>` as well, to notarize and staple the app and the DMG.
  Store the credentials once with
  `xcrun notarytool store-credentials <name> --apple-id <id> --team-id <TEAMID>`.

## License

MIT — see [LICENSE](LICENSE).
