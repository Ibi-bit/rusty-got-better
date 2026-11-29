# Build and test (agent reference)

Everything Gradle needs is in the repo. You do **not** need the Rust toolchain, an emulator, or a
device for the normal edit → test → build loop.

## Prerequisites

- **JDK 17** (CI uses Temurin 17).
- **Android SDK** with `compileSdk 36` and matching build-tools. Gradle finds it through
  `ANDROID_HOME`/`ANDROID_SDK_ROOT` or `local.properties` (`sdk.dir=…`); `local.properties` is
  gitignored, never commit it.
- **Gradle** comes from the wrapper (`./gradlew`, 8.13). Do not use a system Gradle.
- **Node 22+** only for the control-page smoke harness. No `npm install`.

The Android APK is ARM-only (`armeabi-v7a`, `arm64-v8a`). An x86_64 emulator cannot install it;
instrumented runs need an ARM image or a real device.

## The loop

```bash
./gradlew testDebugUnitTest                  # JVM unit tests — the CI check
./gradlew assembleDebug                      # APK: app/build/outputs/apk/debug/app-debug.apk
```

Faster inner loop while one class is failing:

```bash
./gradlew testDebugUnitTest --tests "dev.rusty.app.CodecHintTest"
./gradlew testDebugUnitTest --tests "dev.rusty.app.renderer.*"
```

The test report is at `app/build/reports/tests/testDebugUnitTest/index.html`; the raw XML under
`app/build/test-results/` is easier to grep when several tests fail.

Before declaring a Kotlin or resource change done, run the **full** `testDebugUnitTest` and
`assembleDebug` (see the `verify-change` skill).

## What each source set needs

| Source set | Command | Runs in CI |
|---|---|---|
| `app/src/test/` (JVM) | `./gradlew testDebugUnitTest` | yes, every push/PR |
| `app/src/androidTest/` (device) | `./gradlew connectedDebugAndroidTest` | no |
| `rust/` | `cargo ndk …` — see [native core](#native-core) | no |
| `app/src/main/assets/control.html` | `node tools/control-page-smoke/run.js` | no |

`app/src/test/` runs against the stubbed `android.jar`: `android.*` classes are present but their
methods throw unless they are pure constants. Anything that needs real Android behaviour is either
extracted into a pure Kotlin class (preferred) or belongs in `androidTest/`. Robolectric is not
configured.

## Native core

Gradle never builds Rust. The `.so` files are committed. Only touch this path when `rust/` changed,
and follow the `native-core` skill or [`docs/build.md`](../build.md). In short:

```bash
cd rust
cargo ndk -t armeabi-v7a -t arm64-v8a --platform 26 \
  -o ../app/src/main/jniLibs build --release
```

Then commit both `.so` files with the Rust change and rebuild the APK.

## Control-page smoke harness

`app/src/main/assets/control.html` is the remote-control page served by the device. It has no
Gradle tests; a headless-Chrome harness covers it:

```bash
node tools/control-page-smoke/run.js
```

Exit `0` = all scenarios pass, `1` = a scenario failed, `2` = skipped because no Chrome was found
(report it as skipped, not green). Set `CONTROL_SMOKE_CHROME=/path/to/chrome` to choose a binary.
See [`tools/control-page-smoke/README.md`](../../tools/control-page-smoke/README.md) for the
scenario list and mock API contract. CI does not run this; it needs a browser.

## Install on a device (wireless ADB)

The maintainer's target is an Echo Show 8 running LineageOS, reached over wireless ADB rather than
USB. `scripts/install-main.sh` installs to **every** device `adb devices` lists in state `device`,
so an `ip:port` entry needs no special handling:

```bash
adb devices -l                       # expect e.g. <tablet-ip>:5555  device  model:Echo_Show_8
scripts/install-main.sh              # assembleDebug + adb install -r -d to all connected devices
scripts/install-main.sh --no-build   # reuse the existing APK
```

First-time or re-pairing:

- **Android 11+ wireless debugging:** Developer options → Wireless debugging → *Pair device with
  pairing code*, then `adb pair <ip>:<pair-port>` (the pairing port, different from the connect
  port), then `adb connect <ip>:<connect-port>`.
- **Legacy `adb tcpip`:** with USB attached once, `adb tcpip 5555`, unplug, then
  `adb connect <ip>:5555`. The port survives until the device reboots; re-run after a reboot.
- Connection dropped: `adb connect <ip>:<port>` again; if that fails, `adb kill-server &&
  adb start-server`, confirm both machines are on the same network, and check the AP is not
  isolating clients.

Useful for manual checks the JVM cannot cover: playback, screen/overlay behaviour, service
lifecycle, remote control, camera streaming. `adb logcat -s RustSpotify SpotifyService` is the
fastest way to see native/JNI errors and service transitions.

This device is an always-on appliance in a room: do not run `connectedDebugAndroidTest` or install
test APKs on it unless the user asked. A plain `install-main.sh` restart is fine.

Do not commit a device IP or port to the repo; it is environment-specific.

## CI

- `.github/workflows/test.yml` — on every push and PR: JDK 17, Android SDK platform-tools,
  `./gradlew testDebugUnitTest --no-daemon`, 30-minute timeout.
- `.github/workflows/release.yml` — on `v*` tags: decodes the signing keystore from secrets,
  `assembleRelease`, attaches the APK to a GitHub Release, body from `CHANGELOG.md`.

A PR only needs the JVM suite to pass. Do not add steps that require Rust, a browser, or a device
to `test.yml`.

## Build files

- `app/build.gradle.kts` — `minSdk 26`, `targetSdk`/`compileSdk 36`, `versionCode`/`versionName`,
  ABI filters, signing config, packaging excludes.
- `gradle/libs.versions.toml` — dependency versions.
- `app/libs/sherpa-onnx-1.13.6.aar` — vendored TTS engine; upgrade by replacing the file.
- `app/proguard-rules.pro` — release shrinking rules.
