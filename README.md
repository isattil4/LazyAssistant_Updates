# Lazy Assistant — Official Releases & Signed Update Feed

This repository hosts the public release binaries, installers, and Ed25519-signed update manifest (`latest.json`) for **Lazy Assistant** (Android Remote App + Cross-Platform PC Companion Server).

---

## Downloads

Visit the **[Latest Releases](https://github.com/isattil4/LazyAssistant_Updates/releases/latest)** page to download:

| Platform | Artifact | Notes |
|---|---|---|
| **Windows (x64)** | `LazyAssistantSetup.exe` | Recommended Inno Setup installer (system tray app, scoped Private/Domain firewall rules, optional Launch at Login). |
| **Android** | `LazyAssistant-vX.Y.Z.apk` | Native Jetpack Compose remote client (Android 7.0+ / API 24+). |
| **macOS / Linux** | Release archives or source bundle | Optional platform packages when published. |

> **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"* on an unsigned or newly published installer, click **More info -> Run anyway** after verifying the file's SHA-256 checksum against the release notes or `latest.json`.

---

## Automated Update Verification

The PC Companion Server (`server/updates.py`) checks the signed manifest at:

```text
https://raw.githubusercontent.com/isattil4/LazyAssistant_Updates/main/latest.json
