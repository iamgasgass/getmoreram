<div align="center">

<img src=".github/assets/icon.png" width="128" height="128" alt="Get More Ram icon">

# Get More Ram

**Enable the _Increased Memory Limit_ capability for your sideloaded apps, right from your iPhone — no Xcode, no Mac.**

[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS-000000?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![iOS](https://img.shields.io/badge/iOS-16.0%2B-1c1c1e?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![Liquid Glass](https://img.shields.io/badge/Liquid%20Glass-iOS%2026-8e9aaf?style=flat-square&logo=apple&logoColor=white)](#liquid-glass-interface)
[![Swift](https://img.shields.io/badge/Swift-5-F05138?style=flat-square&logo=swift&logoColor=white)](https://www.swift.org)
[![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-0A84FF?style=flat-square&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Xcode](https://img.shields.io/badge/Xcode-26%2B-147EFB?style=flat-square&logo=xcode&logoColor=white)](#building-from-source)

[![Build](https://img.shields.io/github/actions/workflow/status/iamgasgass/getmoreram/build.yml?branch=LiquidGlass&style=flat-square&logo=githubactions&logoColor=white&label=build)](https://github.com/iamgasgass/getmoreram/actions/workflows/build.yml?query=branch%3ALiquidGlass)
[![Nightly](https://img.shields.io/github/release-date-pre/iamgasgass/getmoreram?style=flat-square&logo=github&label=nightly)](https://github.com/iamgasgass/getmoreram/releases/tag/nightly)
[![Download IPA](https://img.shields.io/badge/download-GetMoreRam.ipa-30d158?style=flat-square&logo=github&logoColor=white)](https://github.com/iamgasgass/getmoreram/releases/download/nightly/GetMoreRam.ipa)
[![Sideload](https://img.shields.io/badge/sideload-SideStore%20%7C%20AltStore-5e5ce6?style=flat-square)](#installation)

[Download](#installation) · [How to use](#how-to-use) · [Troubleshooting](#troubleshooting) · [Build](#building-from-source) · [Credits](#credits)

</div>

---

## Overview

Get More Ram is a small SwiftUI wrapper around [StosSign](https://github.com/stossy11/StosSign). It signs in to Apple's Developer Services with your Apple ID and adds the **Increased Memory Limit** capability to an App ID of your team. After you reinstall the app from SideStore or AltStore, the new provisioning profile carries the entitlement and iOS lets the app use more memory.

| | |
|---|---|
| **Developer Services capability** | `INCREASED_MEMORY_LIMIT` |
| **Resulting entitlement** | `com.apple.developer.kernel.increased-memory-limit` |
| **Bundle identifier** | `com.iamgasgass.getmoreram` |
| **Devices** | iPhone and iPad |
| **Deployment target** | iOS / iPadOS 16.0 |

## Features

- **App ID browser** — loads and refreshes every App ID of the selected team.
- **One-tap capability** — _Add Increased Memory Limit_ on any App ID, with the response from Apple shown in the app.
- **Apple ID sign-in** — email, password and two-factor verification code. A team picker appears when the account belongs to more than one team.
- **SideStore account import** — import a SideStore account export (`.json`) instead of signing in again.
- **Configurable Anisette server** — any service that implements the Anisette v3 API (default: `https://ani.jkcoxson.com`).
- **Anisette client overrides** — optional custom _Client Info_ and _User-Agent_, saved on the device.
- **Maintenance tools** — _Reset Anisette State_ and _Clean Up Keychain_.
- **Diagnostics** — an authentication log in the sign-in sheet and a structured capability log in the App ID screen.
- **Liquid Glass interface** — native `glassEffect` on iOS 26, material fallback on older systems.

## Requirements

- An iPhone or iPad running **iOS / iPadOS 16.0 or later** (iOS 26 or later for native Liquid Glass).
- **SideStore** or **AltStore** (or another sideloading tool) to install the IPA.
- The **Apple ID that signs the app** you want to give more memory to. The App ID must belong to that account's team.
- Network access to a trusted **Anisette v3** server.

## Installation

1. Download the latest nightly build: **[GetMoreRam.ipa](https://github.com/iamgasgass/getmoreram/releases/download/nightly/GetMoreRam.ipa)**.
2. Open it with SideStore or AltStore and install it like any other sideloaded app.

> [!NOTE]
> The IPA from GitHub Actions is fake-signed with `ldid` and is meant to be re-signed by your sideloading tool. Nightly builds are produced automatically and are not reviewed releases.

## How to use

1. Open **Settings** and tap **Sign in with Apple ID**, or **Import SideStore Account**. Use the Apple ID that signed the app you want to give more memory to.
2. If the account belongs to several teams, choose the team that owns the app.
3. Open the **App IDs** tab and tap **Load App IDs** (or **Refresh App IDs**).
4. Tap the App ID of the app you want to give more memory to.
5. Tap **Add Increased Memory Limit** and check the **Server Response** panel.
6. **Reinstall or refresh** the app from SideStore / AltStore so it gets a new provisioning profile.
7. Check that the app now has the Increased Memory Limit entitlement.

> [!IMPORTANT]
> Adding the capability changes only the App ID on Apple's side. The installed app keeps its old profile until it is signed again, so step 6 is required.

## Settings reference

| Section | Option | What it does |
|---|---|---|
| Account | Sign in with Apple ID | GrandSlam login with 2FA, then team selection. |
| Account | Import SideStore Account | Reads a JSON export with `email`, `password`, `adiPB` and `local_user` (a base64 16-byte identifier). |
| Anisette Server | Server URL | Anisette v3 service used for provisioning and headers. Must be a full URL. |
| Client Configuration | Customize Client Info | Overrides the `client_info` value advertised by the server at `/v3/client_info`. |
| Client Configuration | Customize User-Agent | Overrides the `user_agent` value used for authentication requests (see [StosSign patch](#stossign-patch)). |
| Client Configuration | Use Server Defaults | Turns both overrides off and goes back to the server's values. |
| Maintenance | Reset Anisette State | Clears the provisioned `adi.pb` and identifier. Saved Apple ID credentials are kept. |
| Maintenance | Clean Up Keychain | Also removes the saved Apple ID credentials and the active account session. |

Overrides are stored in `UserDefaults`. Changing one clears the cached client identity, so the next request uses the new values.

## Troubleshooting

### Sign-in fails with `-80045`

The app reads `client_info` and `user_agent` from the selected server at `/v3/client_info`. These values must match the server that generates the Anisette headers.

1. Go to **Settings → Anisette Server → Server URL** and try the Windows endpoint `https://ani.jkcoxson.com` instead of a Mac endpoint such as `https://mac-ani.jkcoxson.com`.
2. Tap **Clean Up Keychain**.
3. Force-quit and reopen the app.
4. Sign in once.

Apple can still reject some accounts or networks even with a compatible server. No setting can guarantee that a login is accepted.

### Capability added but the app has no extra memory

Reinstall or refresh the app from your sideloading tool so it gets a new provisioning profile. Make sure you changed the App ID of the right team, the one that signs the app.

### Reading the capability log

When you tap **Add Increased Memory Limit**, the app writes a diagnostic block to the Xcode console and to the **Server Response** panel. It records the App ID, bundle identifier, team ID, the requested capability (`INCREASED_MEMORY_LIMIT`), its entitlement key (`com.apple.developer.kernel.increased-memory-limit`) and the `features` / `entitlements` values of the StosSign model. Success and failure are logged separately, with the full error on failure.

> [!NOTE]
> StosSign's `AppID` model starts `entitlements` as an empty array and does not decode the final signed entitlements. The log labels that field as model data. To check what was really granted, inspect the new provisioning profile or the signed app.

## Security and privacy

> [!WARNING]
> Use only an Anisette server you trust. It takes part in every Apple sign-in.

- Your Apple ID credentials are stored in the iOS **Keychain** and are used only to sign in to Apple.
- Never share your Apple ID password, verification codes or exported account JSON in issues or bug reports.
- The app allows arbitrary network loads (`NSAllowsArbitraryLoads`) so that custom Anisette servers work.

## Liquid Glass interface

The interface uses a graphite/silver design based on the Get More Ram artwork, in dark mode. The artwork is used for the app icon (default, dark and tinted variants) and for the in-app brand header.

- **iOS 26 and later:** cards and action buttons use SwiftUI's native `glassEffect`.
- **iOS 16 – 18:** the same surfaces fall back to system materials.
- Navigation bars, sheets, toggles, tab bar, file importer and alerts stay native, so iOS draws them in its current style.
- **Rendering:** the background glows use radial gradients instead of Gaussian blur and are drawn once as a single texture. Inner panels, text fields and list rows have no drop shadow. Both changes keep scrolling and navigation smooth.

## Building from source

**Requirements:** macOS with **Xcode 26 or later**. The Liquid Glass APIs need the iOS 26 SDK.

```sh
git clone --recursive -b LiquidGlass https://github.com/iamgasgass/getmoreram.git
cd getmoreram

# Resolve Swift packages, then patch StosSign (optional, see below)
xcodebuild -resolvePackageDependencies -project GetMoreRam.xcodeproj -scheme GetMoreRam
./scripts/patch-stossign.sh

# Unsigned device build
xcodebuild build -project GetMoreRam.xcodeproj -scheme GetMoreRam \
  -sdk iphoneos -arch arm64 -configuration Release \
  CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
```

Or open `GetMoreRam.xcodeproj` in Xcode, select your team and run on a device.

### Dependencies

| Package | Source |
|---|---|
| StosSign (`StosSign_API`, `StosSign_Auth`, `StosSign_Common`) | [stossy11/StosSign](https://github.com/stossy11/StosSign) (`main`) |
| OpenSSL | [krzyzanowskim/OpenSSL](https://github.com/krzyzanowskim/OpenSSL) (also a git submodule) |
| CryptoSwift | [krzyzanowskim/CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift) |
| swift-crypto, swift-certificates, swift-asn1 | [apple](https://github.com/apple) |
| swift-srp, big-num | [adam-fowler](https://github.com/adam-fowler) |

Exact revisions are pinned in `GetMoreRam.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`.

### StosSign patch

StosSign hard-codes the GrandSlam `User-Agent`. `scripts/patch-stossign.sh` patches the resolved package checkout so the saved **Custom User-Agent** is also used for GrandSlam login and the 2FA request. When the override is off or empty, StosSign's defaults are kept. See [`patches/README.md`](patches/README.md).

> [!NOTE]
> The current GitHub Actions workflow does **not** run this script. In CI builds, including the nightly IPA, the User-Agent override applies to Get More Ram's own Anisette requests only, not to StosSign's GrandSlam requests. Run the script yourself for a local build that includes it.

### Continuous integration

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs on every push and pull request:

1. **Build** — `xcodebuild` build, analyze and archive on `macos-latest` with Xcode 26.4, without code signing.
2. **Package** — fake-signs the app with `ldid` and zips it into `GetMoreRam.ipa`.
3. **Nightly release** — updates the [`nightly`](https://github.com/iamgasgass/getmoreram/releases/tag/nightly) release. This runs on pushes to the default branch, or manually from **Actions → Xcode - Build → Run workflow** with _Create a nightly release_ checked.

## Limitations

- Provisioning goes through a **remote Anisette v3 server**. SideStore's on-device Anisette / ODA backend is not included, so this is not full feature parity with SideStore's login.
- The app only edits App ID capabilities. It does not sign or install apps.

## Credits

- **[hugeBlack/GetMoreRam](https://github.com/hugeBlack/GetMoreRam)** — the original project this fork is based on.
- **[Stossy11](https://github.com/stossy11)** — for [StosSign](https://github.com/stossy11/StosSign).
- **[SideStore](https://github.com/SideStore)** — the Anisette data fetching code is adapted from SideStore.
- **[jkcoxson](https://github.com/jkcoxson)** — for the public Anisette server used as the default.
