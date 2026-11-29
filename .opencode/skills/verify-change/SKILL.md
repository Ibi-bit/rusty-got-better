---
name: verify-change
description: Pick and run the right checks for a Rusty change (Kotlin, resources, control page, or Rust core) and report failures concisely. Use after making changes, before saying they are done.
---

# Verify a change

## 1. See what changed

```bash
git status --short
git diff --stat HEAD
```

Include untracked files. Classify every changed path with the table below.

## 2. Pick the checks

| Changed paths | Run |
|---|---|
| `app/src/main/**/*.kt`, `app/src/main/res/**` | `./gradlew testDebugUnitTest` then `./gradlew assembleDebug` |
| `app/src/test/**` | `./gradlew testDebugUnitTest --tests "dev.rusty.app.<Class>"`, then the full suite |
| `app/src/main/assets/control.html` or the control router | `node tools/control-page-smoke/run.js` |
| `rust/**` or `app/src/main/jniLibs/**` | Load the `native-core` skill first; the Gradle build alone will not prove the core changed |
| `app/src/androidTest/**` | Compile only: `./gradlew assembleDebugAndroidTest`; do not claim it ran |
| `docs/**`, `*.md` only | Nothing |

Notes:

- A targeted `--tests` run is for iteration. Anything touching `app/src/main` still needs the
  **full** `./gradlew testDebugUnitTest` before you report success.
- `assembleDebug` is the cheapest check that resources, the manifest, and new views compile.
- Tail `control-page-smoke`: exit 0 = pass, 1 = a scenario failed, 2 = skipped (no Chrome). Report
  a skip as skipped, not as a pass. It needs Node 22+ and is never run by CI.
- Do not run `connectedDebugAndroidTest` unless the user has a device attached and asked for it.

## 3. Report

Reply with:

- the exact commands run;
- pass/fail, or the failure count and the failing test names;
- the first useful line of each failure (test name + assertion/exception), not the full log;
- anything skipped, and why.

If a check fails, fix the cause. Do not weaken or delete a test to get green.
