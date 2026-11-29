# Architecture (agent map)

Use this to find the right file before reading code. Line numbers are deliberately absent — they
drift; symbols and filenames do not. For the human-friendly overview see
[`docs/how-it-works.md`](../how-it-works.md).

## Process and UI shell

`RustyApp` is the `Application`: it builds the process-wide state store, repositories, and the
playback-takeover coordinator, then re-syncs the control service to its pref. The other services
and the renderer controller are synced from `HomeActivity`'s lifecycle. Every service exposes a
`syncFromPrefs` that reconciles "should be running" with "is running".

`HomeActivity` implements `ShellHost` and hosts everything. There is one activity and no
navigation graph. Top-level features are **retained fragments** switched by
`FeatureNavigator` (add/hide/show by the `FeatureId.name` tag), not recreated:

- `FeatureId` — `SPOTIFY`, `HOME_ASSISTANT`, `DLNA`, `CAMERA`. Declaration order is the launcher
  ring order.
- `FeatureRegistry` — ordered `List<Feature>`; `enabledIds(prefs)` filters by
  `Feature.isEnabled`, `byId(id)` resolves.
- `Feature` — metadata + fragment factory + `settingsTab` + `settingsPanel` + hidden-lifecycle
  policy. `SPOTIFY` is always enabled; the others read a preference.
- `ShellContribution` — the safe capability surface the shell calls on the active feature
  (default no-ops), so the shell never casts to a concrete fragment.
- Optional fragment interfaces: `InsetAware`, `KeyEventTarget`, `ScreensaverExitTarget`,
  `ReceiverStateAware`, `FocusRestorable`.
- `FeatureNavigator` owns the authoritative current feature, applies switches, and caps hidden
  fragments at `CREATED` so their `onStop` runs. `FeatureNavState`, `FeatureRing`, and
  `FeatureDisable` are pure, JVM-tested helpers around it.
- `ShellChromeController` owns the shared chrome: floating clock, settings button, launcher pills,
  dashboard chip row, and the parked-clock animation during a switch.
- `HomeActivity` persists the last feature in the single prefs file (`current_feature`), restores
  the ring on cold start, and delegates settings to `SettingsSheet`.

The screensaver is an **overlay**, not a feature: `ScreensaverController` shows/hides it over the
current feature, `ScreensaverThemeId` selects the face, `ScreensaverTransitions`/`ScreensaverWake`
hold the idle/exit rules. `ControlPanelId.LOCKSCREEN` maps to this overlay.

## State flow

One direction, no live mutable state in fragments:

```
Rust (JNI callback) → SpotifyService.onNative*  (static, @JvmStatic)
  → ReceiverEvent (sealed: Status / Playback / Rename)
  → ReceiverStateStore.dispatch()  (one dispatch = one revision)
  → HomeActivity.onStateChanged
  → active fragment implementing ReceiverStateAware.onShellStateChanged()
```

- `ReceiverDashboardState` is the immutable display snapshot; `ReceiverStateReducer` is a pure
  function (`reduceReceiverState`) and is JVM-tested without Android.
- `ReceiverStateStore` holds the current snapshot atomically, guards per-listener revisions, and
  hands a new listener the current snapshot immediately.
- There is **no StateFlow/LiveData bus**: `ReceiverStateStore.addListener` is the subscription.
  Fragments register in `onStart` and unregister in `onStop` (hidden features are stopped, so this
  matters).
- Broadcasts are only for token/native events and volume/time ticks, not feature state.

## Services (all foreground)

Each service reconciles "should be running" with "is running" from prefs (`syncFromPrefs`), and
`BootReceiver` restarts the receiver after boot when start-on-boot is enabled.

| Service | File | Role |
|---|---|---|
| `SpotifyService` | `SpotifyService.kt` | Owns the native receiver lifecycle, media session, volume keys, notifications; receives all JNI callbacks as static methods |
| `ControlService` | `ControlService.kt`, `ControlHttpServer.kt`, `ControlProtocol.kt` | Serves the control page + `/api/*` on port 8765; `ControlServiceRuntime` implements every command |
| `CameraShareService` | `CameraShareService.kt`, `RtspServer.kt` | Serves this device's camera as RTSP on 8554 |
| `MediaRendererService` | `renderer/` | DLNA/UPnP media renderer for Home Assistant |

`ServiceNotifications` coordinates the four foreground-service notifications into one group.
`BootReceiver` + `BootStartSupport` handle start-on-boot.

## JNI boundary

`NativeBridge` (`NativeBridge.kt`) is a Kotlin `object` that loads `spotify_receiver_core` and
declares the native surface: init/start/stop, transport (play/pause/next/prev), seek, attenuation,
rename, startup/live volume, crossfade, token request. The Rust side is `rust/src/lib.rs`; the
exported symbols embed the package (`Java_dev_rusty_app_NativeBridge_*`).

Threading rules:

- `startDevice` runs on a background thread from `SpotifyService` (`onStartCommand`).
- Setters and `stopDevice` are non-blocking from the UI thread; Rust detaches shutdown and player
  drops. Do not add blocking JNI calls on the main thread.
- Native callbacks attach the calling Rust thread to the JVM and invoke the cached
  `SpotifyService` class statics, which post into the state store on the main thread.

The `.so` files are committed; Gradle does not build Rust. See [`build-and-test.md`](build-and-test.md).

## Persistence

- **One** `SharedPreferences` file: `"spotify_receiver_prefs"` (`HomeActivity.PREFS_NAME`). Every
  feature reads/writes it directly; there is no DataStore and no central settings object.
- Secrets (Immich API key, control password) go through `SecretStore`, which is
  `EncryptedSharedPreferences` backed. Never put a credential in the plain prefs file.
- Larger cached data (Home Assistant dashboard JSON, etc.) is stored as JSON strings in the same
  prefs file.
- Small `SharedPreferences` adapters (`CrossfadeSettings`, `StartupVolumeSettings`,
  `KeepScreenOnSettings`, …) exist so settings logic is JVM-testable with a `FakePrefs`.
  Follow that pattern rather than calling `prefs.get*` inline from a view.

## Control HTTP API

Request path:

```
ControlHttpServer (socket/accept loop)
  → RendererHttpProtocol.parseRequest
  → ControlProtocol.route(req, runtime, localHosts)
      1. Host header must match a local address (DNS-rebinding guard, 403)
      2. For /api/*: Bearer auth when a password is set (401); Basic only for the local snapshot path
      3. dispatch(): flat method + exact-path when, each handler calls one ControlRuntime method
      4. write routes: body-size cap then application/json content-type check
  → ControlServiceRuntime (implemented in ControlService.kt) does the work
```

`ControlRuntime` is the seam that makes the protocol testable; test fakes implement it. Routing is
registered centrally in `ControlProtocol.dispatch`, not per feature. `ControlPanelId` is the
published wire vocabulary for panels; `ControlLockscreenThemes` maps screensaver themes. Both are
pinned by `ControlPanelsTest`.

The page itself is `app/src/main/assets/control.html`, served at `/`. It is covered by the
headless-Chrome harness in `tools/control-page-smoke/` (not by Gradle).

## Feature-specific areas

- **Cameras** — `Camera*`: `CameraStore` (prefs), `CameraFeature`/fragments, `CameraPlayback`,
  `CameraArbitration`, ONVIF discovery, `CameraShareService`/`RtspServer` for sharing this device.
- **Canvas / lyrics / now playing** — `Canvas*`, `Lyrics*`, `ArtworkProcessor`, `BitrateGovernor`.
- **Home Assistant** — `HomeAssistant*` / `Ha*`: kiosk WebView, dashboard discovery/cache,
  `HomeAssistantDashboardRepository`, chip row.
- **DLNA renderer** — `renderer/`: `MediaRendererService`, `MediaRendererController`, GENA
  subscriptions, DIDL metadata, UPnP XML.
- **Audio** — `audio/`: `PcmOutput` is the Kotlin `AudioTrack` sink the Rust `Sink` calls over JNI.
- **Updates** — `Update*`, `ReleaseNotes*`, `ApkInstall`: GitHub release check and in-app install.

Naming convention: a behaviour gets its own file named after the behaviour
(`StreamRepairer`, `PlaybackTakeoverCoordinator`, `CameraArbitration`). To find an area,
`ls app/src/main/java/dev/rusty/app | grep -i <word>`; 254 files, mostly flat, sorted by feature
prefix.

## Central files

| File | Why it matters |
|---|---|
| `RustyApp.kt` | Process wiring: store, repositories, service sync |
| `HomeActivity.kt` | Shell host, lifecycle, settings delegation, prefs |
| `Feature.kt`, `FeatureId.kt`, `FeatureRegistry.kt` | Feature contract and registry |
| `FeatureNavigator.kt` | Retained-fragment switching and hidden lifecycle |
| `ShellChromeController.kt` | Clock, launcher, chips |
| `ScreensaverController.kt` | Overlay lifecycle |
| `ReceiverStateStore.kt`, `ReceiverDashboardState.kt`, `ReceiverEvent.kt`, `ReceiverStateReducer.kt` | State |
| `SpotifyService.kt` | Native lifecycle + JNI callbacks |
| `NativeBridge.kt` ↔ `rust/src/lib.rs` | JNI surface |
| `ControlService.kt`, `ControlProtocol.kt`, `ControlHttpServer.kt` | Remote API |
| `ControlPanels.kt` | Remote-control wire vocabulary |
| `SecretStore.kt` | Encrypted credentials |
| `renderer/MediaRendererService.kt` | DLNA foreground service |

## Invariants to preserve

1. **UI state goes through the store/reducer.** Do not mutate a display model from a fragment.
2. **Main thread for views.** Native and network work post to the main thread before touching UI.
3. **Hidden features are stopped.** Register listeners/ticks in `onStart`, release in `onStop`.
4. **All `/api/*` stays behind the auth gate.** Never add a route before the gate, never add Basic
   auth outside the local-snapshot path, never bypass the Host check.
5. **No plaintext secrets** in `spotify_receiver_prefs`.
6. **The native core and the APK ship together.** A Rust change without rebuilt `.so` files is
   incomplete.
