# EasyLauncher

EasyLauncher is a customized Android launcher project based on the Amethyst codebase.

- App display name: EasyLauncher
- Android application ID: `com.epicdream6666.easylauncher.debug` for the debug build
- Branding: by EpicDream6666
- Telegram: https://t.me/lets_p1ay_a_game

## Current bootstrap status

This branch currently changes the Android app identity and display name and prepares the existing Android CI workflow to produce a debug APK without requiring the upstream release-signing keystore.

The Minecraft launcher engine and its existing capabilities are inherited from Amethyst. This bootstrap does **not** yet implement the planned EasyLauncher-specific interface, mod catalogue, AI-assisted archive analysis, skin preview, or device-based presets. Those are follow-up development tasks and must be implemented and tested individually.

## Build

Pushes to `easylauncher/bootstrap` use the repository's Android CI workflow. The workflow checks out submodules recursively, provisions the Java runtime used by the launcher, and builds the debug APK. The resulting artifact is named `EasyLauncher-debug-APK`.

## Upstream project and licensing

EasyLauncher is based on [Amethyst-Android](https://github.com/AngelAuraMC/Amethyst-Android). Preserve all upstream copyright notices, license files, and third-party notices. Review the applicable licenses before distributing modified builds.


A debug APK build is automatically triggered when commits are pushed to this bootstrap branch.
