# thor-unlock-sounds

![License: not set](https://img.shields.io/badge/license-not%20set-lightgrey)
![Android](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white)
![Mostly coded by Claude](https://img.shields.io/badge/mostly%20coded%20by-Claude-D97757)
![Last commit](https://img.shields.io/github/last-commit/GoboVR/thor-unlock-sounds)

> [!WARNING]
> **Mostly coded by Claude.** This project was written mostly by an AI assistant (Claude, not Claude Code) and only lightly reviewed by a human. It is an app that runs in the background and plays sounds, so read the code and test it on your own device before you install it.

Thor Sounds is a small Android app for the AYN Thor that plays a short sound when you unlock the
screen (`hello.mp3`) and another when the screen turns off (`bye.mp3`). It is an Android app
(an APK), not a Magisk module.

## How it works

- **MainActivity** is the only screen. It asks for notification permission (Android 13+), starts the
  service and shows a line of text saying it is running. You can close it; the service keeps going.
- **SoundService** is a foreground service with a quiet ("minimum importance") notification, so Android
  does not kill it. It listens for `ACTION_USER_PRESENT` (unlock) and `ACTION_SCREEN_OFF`. For each one
  it takes a short partial wake lock (10 seconds at most), plays the matching sound with `MediaPlayer`,
  and releases the lock when the sound ends or fails.
- **BootReceiver** starts the service after the device boots and after the app is updated
  (`BOOT_COMPLETED` and `MY_PACKAGE_REPLACED`), so the sounds work without opening the app.

Requirements: Android 8.0 (API 26) or newer. Permissions used: foreground service (including the
special-use type), notifications, boot completed and wake lock.

## Build

The sounds live in `app/src/main/raw/`. The GitHub Actions workflow
(`.github/workflows/build.yml`) moves the `.mp3` files into `res/raw`, builds a debug APK with
Gradle 8.7 and Java 17, and uploads it as the `ThorSounds-APK` artifact. You can run the same thing
locally with `gradle assembleDebug`.

To use different sounds, replace `hello.mp3` and `bye.mp3` in `app/src/main/raw/` with files of the
same names, then push or run the workflow again.

## Install

Download from the [latest release](https://github.com/GoboVR/thor-unlock-sounds/releases/latest):

- **ThorSounds-magisk-v1.0.zip**: Magisk module that installs the app as a system app
  (`/system/priv-app/ThorSounds`). Use this one on the Thor. Apps in `/data` are not reliably
  started at boot and screen events on this device, which is why the module exists.
- **ThorSounds-v1.0.apk**: the plain app, for a normal sideload (it runs as a user app).

To install the module: open Magisk, go to Modules, choose **Install from storage**, pick the zip,
reboot. After the reboot, lock and unlock the screen to test.

Building the APK yourself: see Build above (the release APK is the debug build from that workflow).

## Status

Small, personal project. There is no license file yet, so the code is not open for reuse until one is
added. Hello and bye sound files are included in the repo.
