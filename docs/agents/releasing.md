# Releasing (agent reference)

A release is a tag push; CI does the rest. The `release` skill is the step-by-step checklist; this
page explains the machinery so you can debug it.

## Version sources

`app/build.gradle.kts` is the only version source:

```kotlin
versionCode = 17          // integer, must increase by 1 for every published APK
versionName = "2.9.0"     // semver, matches the tag without the leading v
```

`versionCode` is what Android compares when installing an update. If it does not increase, devices
refuse the APK (`INSTALL_FAILED_VERSION_DOWNGRADE`). `versionName` is what the app and the control
API report.

## Changelog contract

`.github/workflows/release.yml` extracts the release body from `CHANGELOG.md` with `awk`:

- it looks for a line matching `^## \[<version>\]` exactly, where `<version>` is the tag without
  `v`;
- it stops at the next `## [` heading or a link-reference line;
- if no section is found, the release falls back to auto-generated notes and the app's
  **What's new** has nothing curated to show.

So the section heading, version, and tag must agree exactly. Write for users: what changed in the
app, not which files moved. Keep a Changelog sections (`Added`, `Changed`, `Fixed`, `Removed`).

The same text appears in the app under **About & updates → What's new**: the app reads the GitHub
release body through `UpdateRepository.cleanNotes` and `ReleaseNotes`. Keep entries plain
sentences; `ReleaseNotesTest` documents the shape the parser expects.

## Tag flow

```bash
# version + changelog committed on main
git tag v2.9.1
git push origin main
git push origin v2.9.1
gh run list --workflow=release.yml --limit 1     # watch the run
gh release view v2.9.1                            # confirm asset: rusty-v2.9.1.apk
```

Never move or delete a published tag. Users update over the installed APK, so the signing
certificate must stay identical across releases.

## Signing

Release builds are signed with a keystore supplied through repository secrets:
`SIGNING_KEYSTORE_BASE64`, `SIGNING_KEYSTORE_PASSWORD`, `SIGNING_KEY_ALIAS`,
`SIGNING_KEY_PASSWORD`. `app/build.gradle.kts` reads the corresponding environment variables; when
they are unset (local builds) the release signing config is empty and only debug signing is used.

Consequences:

- A local `assembleRelease` produces an unsigned or debug-signed APK — useful for compile checks,
  not for publishing.
- The keystore is permanent. Losing it means future releases cannot update existing installs; the
  one-time setup is documented at the bottom of `release.yml`.
- Releases up to v2.0.0 were debug-signed; those users had to uninstall once. Everything since
  updates in place.

## Release checklist

1. `versionCode + 1`, `versionName` bumped.
2. `CHANGELOG.md` section added, heading matches.
3. `./gradlew testDebugUnitTest` green.
4. Commit on `main`, tag `vX.Y.Z`, push branch and tag.
5. Confirm the workflow succeeded and the release has the APK asset.
6. If it failed: fix the cause on `main` and cut a **new** patch version. Do not re-push the tag.
