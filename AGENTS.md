# AGENTS.md

Rusty Got Better: an Android appliance that turns a spare screen into a Spotify Connect
receiver, with screensaver, Home Assistant kiosk, DLNA renderer, cameras and an optional
remote-control HTTP API. Kotlin UI shell + Rust native core (librespot).

## Start here

| Task | Read |
|---|---|
| Understand runtime flow, services, state, JNI, or find a file | [`docs/agents/architecture.md`](docs/agents/architecture.md) |
| Build, test, install on the tablet, debug CI | [`docs/agents/build-and-test.md`](docs/agents/build-and-test.md) |
| Add a feature, setting, control endpoint, JNI method, theme | [`docs/agents/recipes.md`](docs/agents/recipes.md) |
| Cut or fix a release | [`docs/agents/releasing.md`](docs/agents/releasing.md) |
| Human-oriented detail | [`docs/`](docs/) — `how-it-works`, `build`, `cameras`, `remote-control` |

## Skills

OpenCode discovers these automatically; load one by id or mention `@id`.

| Skill | Use when |
|---|---|
| `verify-change` | After any edit, before reporting done — picks the right checks |
| `native-core` | `rust/` changed — rebuild and verify both committed `.so` files |
| `release` | Bump, changelog, tag, verify the GitHub release |

## Quickstart

```bash
./gradlew testDebugUnitTest      # CI check: JVM tests only
./gradlew assembleDebug          # APK → app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest --tests "dev.rusty.app.CodecHintTest"
scripts/install-main.sh          # build + install to the tablet over wireless ADB
```

JDK 17, Android SDK 36, Gradle wrapper 8.13. No ktlint/spotless/detekt — match the surrounding
file. No Gradle task builds Rust. `adb devices` shows the tablet as `ip:port`; pairing and
re-connect steps are in `build-and-test.md`. Don't commit its IP; don't install instrumented-test
APKs on the always-on device unless asked.

## Layout

- `app/src/main/java/dev/rusty/app/` — ~254 Kotlin files, mostly flat, one behaviour per file;
  subpackages `renderer/` (DLNA), `audio/` (PCM/JNI sink), `milkdrop/` (visualizer).
  `HomeActivity` is the shell; features are retained fragments registered in `FeatureRegistry`.
- `rust/` — standalone Cargo crate wrapping librespot 0.8, exposed via `NativeBridge.kt` /
  `rust/src/lib.rs` over JNI.
- `app/src/test/` — ~194 JVM test files (CI). `app/src/androidTest/` — device tests, not in CI.
- `docs/agents/` — the agent docs above. `CHANGELOG.md` drives release notes.

## Invariants

- **Native core:** `.so` files under `app/src/main/jniLibs/` are prebuilt and committed. Changing
  `rust/` means rebuilding both ABIs with cargo-ndk and committing the binaries with the change,
  or the APK silently keeps the old core. Never add a Cargo Gradle task; CI has no Rust toolchain.
- **Vendored librespot:** `rust/vendor/` holds patched crates wired via `[patch.crates-io]`. Each
  entry in `rust/Cargo.toml` names the upstream PR and when to drop it. No `cargo update`, no
  deleting vendored crates, no librespot bump without reading those notes and testing playback.
- **State:** UI reads `ReceiverDashboardState` through `ReceiverStateStore` listeners; native
  events enter as `ReceiverEvent` and go through the pure reducer. No direct mutation, no
  StateFlow bus. Subscribe in `onStart`, unsubscribe in `onStop` — hidden features are stopped.
- **Persistence:** one plain prefs file, `"spotify_receiver_prefs"`. Credentials only through
  `SecretStore` (encrypted). Never write a secret to plain prefs.
- **Security:** remote control and camera sharing are off by default and unauthenticated unless
  the user sets a password. All `/api/*` stays behind the auth gate and the Host check; Basic auth
  is only for the local snapshot path. Do not widen the LAN-facing surface silently.
- **Release:** version in `app/build.gradle.kts`; `v*` tag publishes. Changelog heading must match
  the version exactly or the release loses its notes and "What's new".

## Traps

- Never read or edit generated output: `rust/target/`, `app/build/`, `.gradle/`, `.kotlin/`,
  `app/src/main/jniLibs/*/*.so`, `app/libs/*.aar`.
- APK is ARM-only (`armeabi-v7a`, `arm64-v8a`); an x86_64 emulator cannot install it.
- JVM tests run against stubbed `android.jar`: `android.*` runtime behaviour needs a pure-logic
  extraction (preferred) or `androidTest/`. Robolectric is not configured.
- `control.html` has no Gradle coverage; non-trivial page changes need
  `node tools/control-page-smoke/run.js` (exit 2 = skipped, not a pass).
- No Compose: custom views plus 54 XML layouts.
