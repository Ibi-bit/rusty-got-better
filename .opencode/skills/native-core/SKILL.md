---
name: native-core
description: Rebuild the committed libspotify_receiver_core.so Android libraries after changing rust/, and verify both ABIs and the JNI symbols. Use for any change under rust/ or app/src/main/jniLibs/.
---

# Rebuild the native core

The APK ships **prebuilt** `.so` files committed under `app/src/main/jniLibs/`. Gradle never
builds Rust. If `rust/` changed, the APK silently keeps the old core until you rebuild and commit
both ABIs.

## Prerequisites

```bash
cargo ndk --version        # cargo install cargo-ndk (one-time)
rustup target list --installed   # needs aarch64-linux-android, armv7-linux-androideabi
echo "$ANDROID_NDK_HOME"   # NDK r27+; or point at $ANDROID_HOME/ndk/<version>
```

## Build

From `rust/`:

```bash
cargo ndk -t armeabi-v7a -t arm64-v8a --platform 26 \
  -o ../app/src/main/jniLibs build --release
```

`--platform 26` matches `minSdk`; keep it even though the core links only `liblog`, `libdl`,
`libm`, `libc`.

## Verify before committing

```bash
ls -l ../app/src/main/jniLibs/{arm64-v8a,armeabi-v7a}/libspotify_receiver_core.so
file ../app/src/main/jniLibs/arm64-v8a/libspotify_receiver_core.so   # ELF 64-bit ARM
file ../app/src/main/jniLibs/armeabi-v7a/libspotify_receiver_core.so # ELF 32-bit ARM
nm -D ../app/src/main/jniLibs/arm64-v8a/libspotify_receiver_core.so \
  | grep Java_dev_rusty_app_NativeBridge_
```

- Both files must be newer than the Rust sources you changed.
- The JNI symbols embed the package. If `NativeBridge`'s package or method signatures changed,
  the grep result must match the new names (no matches = the Kotlin side will throw
  `UnsatisfiedLinkError` on device).
- Then run `./gradlew assembleDebug` and `./gradlew testDebugUnitTest`.

## Commit

Commit the `rust/` change and both `.so` files together. A commit that changes Rust without the
binaries is incomplete — say so if you cannot build (for example no NDK) instead of leaving it
half-done.

## Never

- Run `cargo update`, delete `rust/vendor/`, or bump librespot without reading the `[patch.crates-io]`
  notes in `rust/Cargo.toml` and testing playback. Five vendored crates carry upstream fixes.
- Add a Gradle task that invokes Cargo. CI has no Rust toolchain and must not gain one.
