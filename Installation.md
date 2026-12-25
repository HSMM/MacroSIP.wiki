# Installation

MacroSIP runs on macOS 14 (Sonoma) and newer. The universal binary (`arm64` and `x86_64`) runs natively on Apple Silicon and Intel. Placing calls requires a SIP account from a VoIP provider or PBX, while contacts and call history work right away. Building from source is covered in [[Building]].

## With Homebrew

```sh
brew tap hsmm/tap
brew install --cask hsmm/tap/macrosip
```

The cask installs the release DMG from GitHub Releases and sets `auto_updates`, so `brew upgrade` skips the self-updating app.

## From the DMG

Download `MacroSIP-<version>.dmg` from the [latest release](https://github.com/HSMM/MacroSIP/releases/latest) and drag **MacroSIP** to Applications.

Because the app is currently signed ad hoc (pending Apple Developer ID notarization), clear Gatekeeper quarantine once on first launch:

- Right-click (or Control-click) **MacroSIP** in Applications and choose **Open**;
- or run `xattr -dr com.apple.quarantine /Applications/MacroSIP.app`.

With no accounts configured, the main window offers **Add Account…** ([[Accounts]]) and the menu bar shows the Offline handset icon ([[Menu bar]]). Enable automatic startup in **Settings › General › Launch at login**.

**Microphone permission** is requested only when you place or answer a call: launching the app or ringing on an incoming call leaves the microphone closed, and a call cancelled via `CANCEL` stops ringing immediately without triggering a macOS prompt. If access was denied, the call panel provides a button to open **System Settings › Privacy & Security › Microphone**.

## Updates

Installed builds check for EdDSA-signed updates through Sparkle 8 seconds after launch and once a day thereafter. Check manually via **MacroSIP › Check for Updates…** or **Settings › General**, where **Include release candidates** opts into pre-release builds. Updates ask for confirmation and wait for active calls to end before relaunching. Because ad-hoc signing binds macOS microphone permission to the binary hash, macOS asks for microphone access again on the first call after each update.

## Data and uninstalling

Remove **MacroSIP** from Applications or run `brew uninstall --cask macrosip`. For a complete cleanup, delete user data manually:

- `~/Library/Application Support/MacroSIP/` — JSON files for settings, accounts, contacts, and call history;
- Login Keychain (`com.hsmm.macrosip`) — saved account and directory passwords;
- `~/Library/Logs/MacroSIP/` — `MacroSIP.log` files ([[Troubleshooting]]);
- `~/Music/MacroSIP Recordings` (or your custom folder) — call recordings.
