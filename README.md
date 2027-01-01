# DANGLUCO

**Glucose, clearly.**

DANGLUCO is an independent desktop application for viewing glucose data shared through LibreLinkUp. It is available for macOS and Windows.

[Website](https://dangluco-website.pages.dev/) · [All releases](https://github.com/kanaldaniil-creator/dangluco-website/releases) · [Installation guide](https://dangluco-website.pages.dev/installation.html)

## Current versions

| Platform | Version | Download |
| --- | --- | --- |
| macOS | 1.5.6 | [Download DMG](https://github.com/kanaldaniil-creator/dangluco-website/releases/download/v1.5.6/DANGLUCO-1.5.6.dmg) · [Release notes](https://github.com/kanaldaniil-creator/dangluco-website/releases/tag/v1.5.6) |
| Windows x64 | 1.0.0 | [Download installer](https://github.com/kanaldaniil-creator/dangluco-website/releases/download/v1.0.0-windows/DANGLUCO-Setup-x64.exe) |
| Windows ARM64 | 1.0.0 | [Download installer](https://github.com/kanaldaniil-creator/dangluco-website/releases/download/v1.0.0-windows/DANGLUCO-Setup-ARM64.exe) |

[Windows release notes](https://github.com/kanaldaniil-creator/dangluco-website/releases/tag/v1.0.0-windows)

## What it does

DANGLUCO retrieves glucose information shared with a LibreLinkUp account and presents it in a desktop interface.

Features include:
- Current glucose readings and trend information.
- Glucose charts and locally stored measurement history.
- Local analytics and Smart Insights.
- CSV export.
- A multilingual interface.

The macOS edition also includes menu bar access and desktop widgets. Feature availability can differ between platforms and versions.

## Requirements

### macOS
- macOS 14 or later.
- An internet connection.
- A LibreLinkUp account that receives shared glucose data from a compatible FreeStyle Libre account.

The macOS release supports Apple silicon and Intel Macs.

### Windows
- Windows 10 or Windows 11.
- An internet connection.
- An active LibreLinkUp account that receives shared glucose data.

Choose the correct installer:
- **x64** — for most PCs with Intel or AMD processors.
- **ARM64** — for Windows devices with ARM processors, such as supported Snapdragon-based PCs.

If you are unsure, open **Settings → System → About** in Windows and check **System type**.

## Installation and first launch

### macOS
1. Download the DMG from the [macOS 1.5.6 release](https://github.com/kanaldaniil-creator/dangluco-website/releases/tag/v1.5.6).
2. Open the downloaded DMG.
3. Drag **DANGLUCO.app** into **Applications**.
4. Launch DANGLUCO and follow the connection instructions.

### Windows
1. Check whether your Windows device uses x64 or ARM64.
2. Download the matching EXE installer from the [Windows 1.0.0 release](https://github.com/kanaldaniil-creator/dangluco-website/releases/tag/v1.0.0-windows).
3. Run the installer and follow the setup wizard.
4. Launch DANGLUCO from the Start menu or desktop shortcut.
5. Use Demo mode to explore the interface, or connect a LibreLinkUp account to view shared glucose data.

A separate LibreLinkUp follower account may be required. DANGLUCO does not create or manage your Abbott account.

See the full [installation and troubleshooting guide](https://dangluco-website.pages.dev/installation.html).

### macOS first-launch notice
The macOS release is signed with an Apple Development certificate but is **not notarized**. Depending on your macOS security settings, Gatekeeper may block the first launch or require manual approval in **System Settings → Privacy & Security**. Do not disable macOS security protections globally. Follow the steps in the installation guide.

## Privacy and local data

DANGLUCO does not operate its own cloud service or database for storing glucose readings. The applications communicate directly with LibreLinkUp/LibreView services to retrieve data shared with the connected account. Availability and update frequency depend on those third-party services.

Application settings and glucose history are stored locally on the device. On Windows, the LibreLinkUp password is stored using Windows Credential Manager. On macOS, credentials are stored in Keychain.

Disconnecting an account removes the locally saved connection credentials and connection information, but does not automatically erase locally stored glucose history. Use the application's **Clear History** function when you want to delete local history. These actions do not delete data held by Abbott or LibreLinkUp.

Local database files are not separately encrypted by DANGLUCO. Protect access to your computer and use the security features provided by your operating system.

Read the full [Privacy Policy](https://dangluco-website.pages.dev/privacy.html).

## File integrity (SHA-256)

Use these checksums to verify that a downloaded installer matches the published release.

| File | SHA-256 |
| --- | --- |
| DANGLUCO-1.5.6.dmg | `8dc938fd1298d3045746b9e3267f3c2de85430f940bc75ba5db9c8d204ff18fd` |
| DANGLUCO-Setup-x64.exe | `74228d75df8ce7075d01463e75a31c24a65a8fa93fa777e34446a64279b66f68` |
| DANGLUCO-Setup-ARM64.exe | `759160ccef31271773334af25a2a63f5933d4d5b433e6cf80a6cf659d0ae8567` |

## This repository

This repository contains the source code for the DANGLUCO website. The macOS and Windows application source code is distributed separately and is not included here.

- Website: [dangluco-website.pages.dev](https://dangluco-website.pages.dev/)
- Installation guide: [English](https://dangluco-website.pages.dev/installation.html) · [Deutsch](https://dangluco-website.pages.dev/de/installation.html) · [Русский](https://dangluco-website.pages.dev/ru/installation.html) · [Українська](https://dangluco-website.pages.dev/uk/installation.html)
- GitHub releases: [All versions](https://github.com/kanaldaniil-creator/dangluco-website/releases)

## Feedback and support

For questions or technical issues, email [dshsuebjsbdj@gmail.com](mailto:dshsuebjsbdj@gmail.com).

When reporting a problem, include your operating system version, DANGLUCO version, and a description of what happened. Do not send passwords, account credentials, or personal medical information.

## Important information

DANGLUCO is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Abbott or FreeStyle Libre. It uses third-party LibreLinkUp services; those services and their interfaces may change, which can affect compatibility or availability.

DANGLUCO is not a medical device and does not provide medical advice, diagnosis, treatment recommendations, insulin dosing, or emergency monitoring. It is not a replacement for your prescribed glucose monitoring devices or official applications. Do not make medical decisions based solely on information displayed by DANGLUCO.
