# TODO

Pending work for OruKey. Check items off (or delete them) as they ship.

## Distribution

- [x] **Developer ID certificate**: create a *Developer ID Application* certificate for team
      `G6F5XSRP34` (Xcode → Settings → Accounts → Manage Certificates → **+**). Account Holder only.
- [x] **Notary credentials**: store them in the keychain with an app-specific password:
      `xcrun notarytool store-credentials orukey --apple-id <apple-id> --team-id G6F5XSRP34`
- [x] **`make release`**: signs with Developer ID, notarizes, staples and zips (`scripts/release.sh`).
- [x] **Notarize v1.0.0**: run `make release`; confirm Gatekeeper accepts the stapled app on a
      second Mac (or a fresh user account).
- [x] **GitHub Release**: publish `v1.0.0` with `build/release/OruKey-1.0.0.zip` attached.
- [x] **Homebrew tap**: create the public repo `AshikNesin/homebrew-tap` with `Casks/orukey.rb`
      (version, sha256, release URL, `app "OruKey.app"`, `depends_on macos: ">= :ventura"`,
      `uninstall` that boots out `io.nesin.OruKey.engine`, and `zap` for its preferences).
      Run `brew audit --cask --new orukey` and test `brew install --cask AshikNesin/tap/orukey`.
- [ ] **Install docs**: put the brew command first in the README (done) and on https://nesin.io/orukey/,
      and keep "build from source" as the alternative.
- [ ] **Release automation (later)**: a GitHub Action that builds, notarizes and releases on a
      version tag and bumps the cask. Needs the certificate and notary credentials as repo secrets.

## Polish

- [ ] **Real screenshots**: replace the generated `assets/settings-*.png` with real captures
      (⌘⇧4, Space, click the window), then copy them to the website (`public/orukey/`).
- [ ] **Footer link**: click "Built by Nesin Technologies LLP" in the real app once to confirm
      it opens https://nesin.io/orukey/ (only checked in screenshots so far).
- [x] **Icon**: a key with its Caps Lock light on (`assets/icon.svg`, `make icon` for the app's).
- [x] **Release 1.0.1**: ships the app icon and the settings window height fix.

## Housekeeping

- [ ] **Upgrade note**: people upgrading from OneKey must remove its old Accessibility and Login
      Items entries by hand; mention this in the first release notes.
