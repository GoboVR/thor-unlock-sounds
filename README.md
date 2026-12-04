# thor-unlock-sounds

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Android](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white)
![AI-assisted](https://img.shields.io/badge/AI--assisted-Claude-D97757?logo=claude&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/GoboVR/thor-unlock-sounds)

> [!WARNING]
> **AI-assisted.** This project was written with an AI assistant (Claude, not Claude Code) and only lightly reviewed by a human. It is an app that runs in the background and plays sounds, so read the code and test it on your own device before you install it.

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
  (`/system/priv-app/ThorSounds`). Use this one on the Thor: the app only works as a system app there
  (it does not work as a normal user app).
- **ThorSounds-v1.0.apk**: the plain app, for a normal sideload (it runs as a user app).

To install the module: open Magisk, go to Modules, choose **Install from storage**, pick the zip,
reboot. After the reboot, lock and unlock the screen to test.

Building the APK yourself: see Build above (the release APK is the debug build from that workflow).

## Status

Small, personal project. Licensed under the MIT License (see `LICENSE`). The hello and bye sounds (`hello.mp3`, `bye.mp3`) are from Mario games. They are not part of the
MIT license: they belong to their original owner (Nintendo), so check that you may use them before you share a build.
