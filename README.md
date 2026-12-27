<div align="center">

<h1><img src="app/src/main/play/listings/en-US/graphics/icon/1.png" width="96" align="middle" alt="">&nbsp; Syncthing for Android</h1>

**A fork of [researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android), an Android wrapper for [Syncthing](https://github.com/syncthing/syncthing).**

[![Release](https://img.shields.io/github/v/release/freefelt/syncthing-android?label=release&include_prereleases)](https://github.com/freefelt/syncthing-android/releases/latest)
[![Build Fork Release](https://github.com/freefelt/syncthing-android/actions/workflows/build-fork.yml/badge.svg?branch=main)](https://github.com/freefelt/syncthing-android/actions/workflows/build-fork.yml)
[![Sync Upstream](https://github.com/freefelt/syncthing-android/actions/workflows/sync-upstream.yml/badge.svg?branch=main)](https://github.com/freefelt/syncthing-android/actions/workflows/sync-upstream.yml)
[![License](https://img.shields.io/badge/license-MPL--2.0-blue)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/freefelt/syncthing-android/total)](https://github.com/freefelt/syncthing-android/releases)
<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%7B%22id%22%3A%22com.github.freefelt.syncthing%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Ffreefelt%2Fsyncthing-android%22%2C%22author%22%3A%22freefelt%22%2C%22name%22%3A%22Syncthing%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22verifyLatestTag%5C%22%3Atrue%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22com.github.freefelt.syncthing%5C%22%7D%22%2C%22overrideSource%22%3Anull%7D"><img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="22"></a>

</div>

> [!NOTE]
> This is an unofficial community fork. It is not made or endorsed by the Syncthing project. The wrapper was originally created by Catfriend1 and is maintained upstream by researchxxl; the upstream project continues the archived [syncthing/syncthing-android](https://github.com/syncthing/syncthing-android).

> [!IMPORTANT]
> **The main difference is the Completion fix.** The Syncthing core is patched so that `Completion` stays at `100%` when only pending deletes remain (`needBytes == 0`, `needItems == 0`, `needDeletes > 0`, for example with `ignoreDelete`). Without the patch Syncthing reports `95%` forever in that state. The patch is in [`patches/fix-completion-95.patch`](patches/fix-completion-95.patch).

## ✨ What is different in this fork

- **New app identity.** The app is called **Syncthing** and uses the application ID `com.github.freefelt.syncthing` (the debug build uses `com.github.freefelt.syncthing.debug`). It can be installed alongside upstream Syncthing-Fork (`com.github.catfriend1.syncthingfork`), but app-private data is not shared: use export/import to move settings. The APKs are signed with this fork's own key, not the upstream key.
- **Cleaner running notification.** The persistent notification no longer shows how many devices are online: it says `Running: All up to date` or `Syncing: 42% complete`. When a configured remote device is offline, an optional ⚠️ is appended to the end; toggle it in **Settings → User interface → Offline device warning** (on by default). In the top bar, a green checkmark replaces the progress ring and `100` once sync is complete.
- **Useful expanded notification.** The running notification has a state-specific line in its expanded view (for example "Everything is up to date. Tap to open Syncthing." or a hint about folder errors) so the Android 12+ expand chevron is not empty.
- **Status-bar state icons.** With the **Status bar state icon** option (on by default) the notification icon is the regular Syncthing logo with a state badge in the corner: arrows while syncing, a checkmark when up to date, a warning triangle for a folder error, pause bars when sleeping, or an hourglass while starting. Turn it off to use the plain logo.
- **Notification controls.** **Exit button in notification** controls the Exit action on the running notification. The separate **Show floating Exit button** option controls the floating Exit button on the main screen only — and that button is hidden while **Always run in background** is on.
- **Signed releases from GitHub Actions.** [`.github/workflows/build-fork.yml`](.github/workflows/build-fork.yml) applies the patch before `buildNative`, builds the Release APKs, signs them with the fork's keystore and publishes a GitHub Release for every `v*` tag (and for manual runs with a `tag` input). Ordinary pushes to `main` do not start a build.
- **Automatic upstream sync.** [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) merges `researchxxl/syncthing-android:main` every day at 04:00 UTC, syncs upstream tags, verifies that the patch still applies and queues fork builds. Fork-owned files are never overwritten; if the patch stops applying, nothing is pushed and an issue is opened.
- **Distribution.** This fork is published only through GitHub Releases. It is not on F-Droid or Google Play, and translations are inherited from upstream.

Setup details (GitHub Secrets, keystore, Obtainium, maintainer notes) are in [`FORK_SETUP.md`](FORK_SETUP.md).

## 📥 Install

Download the latest signed APK from [Releases](https://github.com/freefelt/syncthing-android/releases): use the universal APK or the `arm64-v8a` build for an ARM64 phone.

> [!TIP]
> Add `https://github.com/freefelt/syncthing-android` to Obtainium to track releases automatically. Enable pre-releases there if you want `-rc.` builds. The package ID is `com.github.freefelt.syncthing`.

## 🛠 Build

The fork is built automatically by GitHub Actions, so no local Android toolchain is required. The workflow checks out the selected ref with submodules, applies the completion patch to the Syncthing core, runs `./gradlew --no-daemon buildNative lintRelease assembleRelease`, signs the APKs and uploads them. Required secrets and the full setup guide are in [`FORK_SETUP.md`](FORK_SETUP.md).

For a local development build see the upstream [Building and Development](wiki/developers/Building-and-Development.md) notes; the only extra step is applying [`patches/fix-completion-95.patch`](patches/fix-completion-95.patch) to the submodule before running Gradle.

## 📚 Original documentation

- [researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android)
- [Upstream wiki](https://github.com/researchxxl/syncthing-android/tree/main/wiki)
- [syncthing/syncthing-android (archived)](https://github.com/syncthing/syncthing-android)
- [Syncthing core](https://github.com/syncthing/syncthing) and [Syncthing documentation](https://docs.syncthing.net/)
- [This fork's wiki](wiki#readme) (inherited from upstream), [privacy policy](privacy-policy.md) and [license](LICENSE)

## 📜 License and credits

The Android wrapper was originally created and maintained by [Catfriend1](https://github.com/Catfriend1), [imsodin](https://github.com/imsodin) and [nutomic](https://github.com/nutomic), and is now maintained upstream by [researchxxl](https://github.com/researchxxl). This fork only adds the changes listed above. Licensed under [MPLv2](LICENSE).
