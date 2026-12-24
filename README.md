<img src="assets/icon.svg" width="64" height="64" alt="">

# OruKey

Turn **Caps Lock** into a **Hyper key** (`⌃⌥⌘⇧`) on macOS. Tiny, free and open source.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hyper-dark.svg">
  <img src="assets/hyper-light.svg" width="760" alt="Caps Lock becomes Control, Option, Command and Shift held together">
</picture>

Hold Caps Lock and press any key, and your apps see `⌃⌥⌘⇧` plus that key. No app uses that
combination already, so every shortcut you assign to it is free: Caps Lock + T for your terminal,
Caps Lock + B for your browser. "Oru" is Tamil for "one": one key for all your shortcuts.

## Install

```sh
brew install --cask AshikNesin/tap/orukey
```

Or download the zip from [Releases](https://github.com/AshikNesin/orukey/releases/latest) and move
`OruKey.app` to Applications. Requires macOS 13 or later.

## Set up

1. Open **OruKey** from Applications.
2. When macOS asks, turn on OruKey under System Settings → Privacy & Security → Accessibility.

Caps Lock becomes Hyper a couple of seconds later, and at every login from then on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/settings-dark.png">
  <img src="assets/settings-light.png" width="452" alt="OruKey settings window: “Caps Lock is now ⌃⌥⌘⇧”, with checkboxes for Enable OruKey and Quick press of Caps Lock sends Escape">
</picture>

| Setting | What it does |
| --- | --- |
| Enable OruKey | Runs OruKey in the background, now and at every login. Off gives you normal Caps Lock back. |
| Quick press of Caps Lock sends Escape | Tapping Caps Lock alone sends `Escape`. |

OruKey has no menu bar icon. Open it from Applications to change a setting. Closing the window
doesn't stop the Hyper key.

## Why OruKey

- **2–3 MB of memory.** The background part loads no UI code.
- **About 200 KB**, for Apple Silicon and Intel, with no dependencies.
- **No Caps Lock side effects:** no toggle, no light, no delay.
- **Recovers by itself.** macOS restarts it if it crashes, and Caps Lock goes back to normal
  whenever OruKey is off or loses its permission.

## Troubleshooting

- **Caps Lock does nothing:** open OruKey. The window says what's missing and has a button to fix it.
- **Uninstall:** turn off **Enable OruKey**, then run `brew uninstall --cask orukey` or delete the app.

## More

- [How it works](docs/how-it-works.md)
- [Building, signing and releasing](docs/development.md)

## License

[MIT](LICENSE)
