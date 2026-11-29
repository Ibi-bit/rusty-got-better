# Agent docs

Start at [`/AGENTS.md`](../../AGENTS.md). It is the entry point: quickstart, invariants, and the
trap list. This directory holds the detail behind it, split so an agent can load only the page a
task needs.

| If the task is… | Read |
|---|---|
| Understand how the app runs, or find where something lives | [architecture.md](architecture.md) |
| Build, run tests, install on the tablet, debug CI | [build-and-test.md](build-and-test.md) |
| Add a screen, setting, control endpoint, or service hook | [recipes.md](recipes.md) |
| Cut or fix a release | [releasing.md](releasing.md) |

Human-facing docs stay in [`docs/`](../): `how-it-works.md`, `build.md`, `cameras.md`,
`remote-control.md`, `requirements.md`. Do not duplicate them here; link instead.

## Skills

Project skills live in [`.opencode/skills/`](../../.opencode/skills/) and OpenCode discovers them
automatically. Mention one as `@skill-id`, or load it with the skill tool.

| Skill | Use when |
|---|---|
| `verify-change` | After any edit, before reporting it done — picks the right Gradle/browser checks |
| `native-core` | `rust/` or `jniLibs/` changed — rebuilds and verifies both committed `.so` files |
| `release` | Cutting a version: bump, changelog, tag, verify the GitHub release |

Claude Code reads `.claude/skills/` instead of `.opencode/skills/`. If you use both harnesses and
want one copy, symlink it:

```bash
mkdir -p .claude
ln -s ../.opencode/skills .claude/skills
```

## Keeping this accurate

These pages are code-adjacent claims, so they rot. When you change one of these, update the
matching doc in the same commit:

- a Gradle task, CI step, SDK/ABI, or device flow → `build-and-test.md`;
- a new service, feature shell hook, or JNI method → `architecture.md`;
- a convention for adding features or endpoints → `recipes.md`;
- versioning, changelog format, or signing → `releasing.md`.

If a doc and the code disagree, the code wins; fix the doc rather than coding around it.
