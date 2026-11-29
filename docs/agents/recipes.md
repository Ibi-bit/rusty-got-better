# Recipes

Common changes, in the order the files need to be touched. Read
[architecture.md](architecture.md) first if the names are unfamiliar.

## Add a top-level feature (a new full-screen screen)

1. `FeatureId.kt` — add an enum value. Its position sets the launcher ring order.
2. Create `<Name>Feature.kt` implementing `Feature`:
   - `id`, `title`, `iconRes`, `createFragment()`, `settingsTab`;
   - `isEnabled(prefs)` — return `true` for always-on, otherwise read a flag from the prefs file
     with a constant like the camera/HA features do;
   - `settingsPanel(ctx)` — return a `SettingsPanelProvider` if the feature owns settings.
3. `FeatureRegistry.kt` — add the object to `all`.
4. Create the fragment and its layout. Implement only the optional interfaces it needs:
   `ShellContribution` (shell actions), `ReceiverStateAware` (renders receiver state), `InsetAware`,
   `KeyEventTarget`, `ScreensaverExitTarget`, `FocusRestorable`. Register/unregister listeners in
   `onStart`/`onStop`; hidden fragments are stopped.
5. `SettingsTabKey.kt` — add a tab key and map it in `defaultSettingsTab`.
   `SettingsSheet.shellTabSpecFor` needs the title/icon/layout, and its panel-provider `when`
   must route the new key to the feature's `settingsPanel`. `settingsTabsFor` derives the visible
   list from enabled features, so no other list edit is needed.
6. Add the enable toggle to the General settings panel, following the existing Home Assistant /
   Camera toggle. Toggling must refresh the launcher ring without restarting the activity.
7. If the remote control should reach it: add a `ControlPanelId` wire value and its `featureId`
   mapping in `ControlPanels.kt`, update `ControlPanelsTest`, and update `PanelControlRelay` if
   showing it needs more than a plain feature switch.
8. Test the pure decisions (enable/default/ring logic) in `app/src/test/`, then run
   `./gradlew testDebugUnitTest` and `assembleDebug`.

## Add a setting to an existing feature

1. Add the key constant and default in that feature's settings adapter (e.g.
   `ControlSettings`, `CameraShareSettings`, `ScreensaverTimeout`) or create a small adapter class
   if none fits. Keep it pure: take `SharedPreferences` in the constructor so it is JVM-testable.
2. Add the row to the owning panel's layout and bind it there: `SettingsSheet` for General /
   Screensaver / shell-wide tabs, or the feature's `SettingsPanelProvider` implementation for
   feature tabs.
3. On change: persist with `prefs.edit()…apply()`, then apply live. If a service depends on it,
   call that service's `syncFromPrefs` (see `ControlService`, `CameraShareService`).
4. If `bind()` registers listeners, return a cleanup lambda that removes them — `SettingsSheet`
   calls it on tab switch and dismiss.
5. Add a JVM test for parsing/defaults with `FakePrefs` (see `CanvasSettingsTest`,
   `CameraShareSettingsTest`).

## Add a control HTTP endpoint

All `/api/*` routes are behind the auth gate automatically; do not add an unauthenticated escape
hatch.

1. `ControlProtocol.kt` — add the method to `ControlRuntime`. Give it a default implementation if
   possible so existing test fakes keep compiling; return a typed result, not a boolean.
2. `ControlProtocol.dispatch` — add an exact `method + path` branch. Writes go through
   `writeGuarded { … }` (body size → JSON content type). Add a handler next to the others and a
   response helper (`jsonOk`, typed error codes) following the surrounding style.
3. Implement the method in `ControlServiceRuntime` (`ControlService.kt`). Read any password/pref
   per request, not once at construction.
4. `ControlPanels.kt` — only if the endpoint introduces a new panel/theme wire value; add it to the
   enum/object and pin it in `ControlPanelsTest`.
5. Tests: extend `ControlProtocolTest` (or the closest `Control*ProtocolTest`) with success,
   malformed-body, wrong-content-type, and auth cases. Fakes implement `ControlRuntime`.
6. `app/src/main/assets/control.html` — add the UI. If behaviour is non-trivial, add a scenario to
   `tools/control-page-smoke/scenarios.js` and the matching route to `mock-server.js`, then run
   `node tools/control-page-smoke/run.js`.
7. Update `docs/remote-control.md` (and `CHANGELOG.md`) if the API is user-visible.

## Add pure logic with a JVM test

The project deliberately extracts decisions out of Android classes so they can be tested without
Robolectric.

1. Create `app/src/main/java/dev/rusty/app/<Behaviour>.kt` with no `android.*` runtime calls. Inject
   what it needs as interfaces/lambdas: `SharedPreferences`, a scheduler, a handler/clock, an HTTP
   function, a file reader.
2. Put the test in the mirrored package under `app/src/test/java/dev/rusty/app/` with local
   `Fake*` classes (see `HomeAssistantDashboardRepositoryTest`, `CanvasRepositoryFetchTest`,
   `LiveStreamRepairerTest`). Shared fixture helpers live in `TestReceiverState.kt`
   (`testReceiverState()`).
3. Run `./gradlew testDebugUnitTest --tests "dev.rusty.app.<Class>Test"`.
4. Wire the class into the Android caller; keep the caller thin (read inputs, call, apply result).

## Change the JNI surface (Kotlin ↔ Rust)

1. Add/extend the method in `NativeBridge.kt` (the `external fun` declaration).
2. Add the matching `#[no_mangle] pub extern "system" fn Java_dev_rusty_app_NativeBridge_<name>`
   in `rust/src/lib.rs`. Keep arguments JNI-safe (no Kotlin objects invented on the Rust side).
3. Follow the threading rules in `architecture.md`: blocking start stays off the main thread;
   callbacks post to the main thread before reaching UI.
4. Rebuild both ABIs and verify the symbols — load the `native-core` skill. Commit the Rust change
   and both `.so` files together.
5. `./gradlew assembleDebug` then test on the tablet; a missing symbol only shows at runtime as
   `UnsatisfiedLinkError`.

## Add a screensaver theme

1. `ScreensaverThemeId.kt` — add the enum value; it appears in the settings selector in declaration
   order.
2. Create `<Name>Theme.kt` implementing `ScreensaverTheme` (`createView`, `bind`, `onShown`,
   `onHidden`, plus optional `ownsRemote`/nav/chrome hooks).
3. `ScreensaverController.themeFor` — add the `when` branch.
4. If it depends on a feature (like `SLIDESHOW`), add the disable/fallback rule where
   `currentThemeId()` heals the stored pref, and make the settings selector skip it when off. The
   remote-control wire value maps automatically from the enum name; `ControlPanelsTest` pins them.
5. Test the pure parts (theme choice/healing) if you added logic; otherwise check the overlay
   on-device, since JVM tests cannot render it.

## Definition of done

- Full `./gradlew testDebugUnitTest` and `./gradlew assembleDebug` pass (or you say why not).
- New decision logic has a small JVM test; risky UI/service behaviour was checked on the tablet.
- If user-visible: `CHANGELOG.md` entry and the relevant `docs/` page updated.
- No new unauthenticated network surface, no credential in plain prefs, no Rust change without
  rebuilt `.so` files.
