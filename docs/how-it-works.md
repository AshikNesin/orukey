# How OruKey works

One binary plays two roles:

- **`OruKey --engine`**, the background engine. It's registered with `SMAppService` as a
  LaunchAgent (`Contents/Library/LaunchAgents/io.nesin.OruKey.engine.plist`), so launchd
  starts it at login, restarts it after a crash, and runs it at interactive priority. It uses
  only CoreGraphics, IOKit and Foundation. Any AppKit UI would cost 12–20 MB; this costs 2–3 MB.
- **`OruKey`**, the settings window you see when opening the app. It quits when closed.

## Two layers

1. **Caps Lock → F18 in the HID driver** (`hidutil`, `KeyRemapper.swift`).
   Remapping below the event system means macOS never sees a Caps Lock press: no toggle,
   no LED, no built-in Caps Lock delay, no stuck caps state. The mapping is re-applied
   whenever a keyboard is connected, and Caps Lock is switched off at startup so it can't get
   stuck on.
2. **F18 → `⌃⌥⌘⇧` in a `CGEventTap`** (`ModifierTap.swift`).
   While F18 is held, every key and mouse-button event gets the four modifier flags added.
   OruKey also posts real modifier down/up events, so shortcut recorders and apps that watch
   modifier state see Hyper too. If macOS ever turns the tap off (timeouts, secure input),
   it's re-enabled immediately and any held modifiers are released, so nothing stays stuck.

With **Quick press of Caps Lock sends Escape** on, a press shorter than 1 second with no other
key sends `Escape`.

## Staying safe

Caps Lock is remapped only while the event tap is live. If Accessibility permission is
revoked, the engine notices within a couple of seconds and restores normal Caps Lock, so the
key never goes dead.

OruKey adds its mapping to your existing `hidutil` key mappings and leaves the others alone.
When the engine stops (disabled, logout, `kill`), your original mapping comes back.

## Checking by hand

- **Engine status:** `launchctl print gui/$(id -u)/io.nesin.OruKey.engine`
- **Reset the mapping:** `hidutil property --set '{"UserKeyMapping":[]}'`
  (this also clears any other `hidutil` mappings you have).
