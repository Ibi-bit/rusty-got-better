---
name: release
description: Cut a Rusty release — semver bump, CHANGELOG entry, tag push, and verification. Use when the user asks to release, tag, or publish a version.
---

# Release

A release is a `v*` tag push. CI builds a signed APK, takes the release body from the matching
`CHANGELOG.md` section, and publishes a GitHub Release. Nothing is uploaded by hand.

## 1. Pick the version

```bash
git describe --tags --abbrev=0      # last release, e.g. v2.8.2
git log --oneline "$(git describe --tags --abbrev=0)..HEAD"
grep -n "versionCode\|versionName" app/build.gradle.kts
```

Semver: breaking / user-visible feature = minor, fix only = patch. This project releases from
`main`; do not bump across a major version without asking.

## 2. Bump the app version

In `app/build.gradle.kts`:

- `versionCode` — increment by exactly 1. Never reuse or go backwards.
- `versionName` — the new version, matching the tag without the `v`.

## 3. Add the changelog section

`CHANGELOG.md`, Keep a Changelog format, newest section directly under the intro:

```markdown
## [2.9.1] - 2026-11-29

### Fixed
- Plain-language sentence about what the user sees differently.
```

Rules:

- Heading must be exactly `## [<version>] - <YYYY-MM-DD>`; CI's `awk` matches it literally.
- Write user-facing prose. This text is both the GitHub release body and the app's
  **About & updates → What's new**.
- Group under `Added` / `Changed` / `Fixed` / `Removed`; omit empty groups.
- Only add a link reference at the bottom if the file already uses them — do not invent one.

## 4. Verify and commit

```bash
./gradlew testDebugUnitTest
git add app/build.gradle.kts CHANGELOG.md
git commit -m "Release vX.Y.Z"
```

Do not run `assembleRelease` locally: signing comes from CI secrets.

## 5. Tag and publish

```bash
git tag vX.Y.Z
git push origin main
git push origin vX.Y.Z
```

Then confirm the workflow and the release actually exist:

```bash
gh run list --workflow=release.yml --limit 1
gh release view vX.Y.Z
```

Report the release URL and the APK asset name (`rusty-vX.Y.Z.apk`). If the run fails, read the
failing step before retagging. Never delete, move, or re-push an existing tag: users may already
have installed that APK and updates depend on the signing key staying the same.

## Never

- Hand-upload an APK.
- Change or expose the signing secrets.
- Tag a commit that does not contain the matching `versionName` and CHANGELOG section.
