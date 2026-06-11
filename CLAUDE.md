# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`git-identity` lets you switch between multiple Git accounts (e.g. `personal` and `work`) with a single command. It works by managing a set of symlinks: a fixed-name "current" file for each of three per-identity files (gitconfig fragment, SSH private key, SSH public key) is pointed at the selected identity's real files. Your `~/.gitconfig` and `~/.ssh/config` reference those fixed "current" paths, so switching the symlinks switches your active identity.

Invoked as a `git` subcommand: a binary named `git-identity` on `PATH` makes `git identity ...` work.

## Repository status: v3 rewrite in progress

This repo currently holds a **Swift** implementation (v2.0.1, the `Source/` + `GitIdentity.xcodeproj` tree). It is being rewritten for **v3** on the `feature/rewrite` branch with two goals:

- **Drop Swift** — reimplement in another language (likely a scripting language; language choice is an implementation detail still under design).
- **Drop the GUI and icon** — the macOS status-bar app (`Source/GUI`, `Source/Icon`) and the `DistributedNotificationCenter` mechanism are no longer required. **The CLI is the only intended interface.**

Treat the existing Swift code as the **requirements spec**: the CLI surface and its behavior (below) must be preserved exactly. Everything else (language, project layout, build, distribution) is open. An older Python sketch exists on the `origin/python` branch for reference.

When working on v3, do not invest in the Swift/Xcode/GUI code unless explicitly asked. The build/lint/test commands below describe the *legacy* Swift build.

## The behavioral contract (must be preserved in v3)

### CLI surface

Subcommands (parsed from `argv` after stripping the program name):

| Command | Args | Behavior |
|---|---|---|
| `git identity current` | 0 | Print the current identity name, indented 3 spaces: `   work` |
| `git identity list` | 0 | Print all identity names sorted alphabetically; current one prefixed ` * `, others `   ` |
| `git identity print` | 0 | Print current name, the gitconfig fragment contents, and the public key contents (see format below) |
| `git identity use NAME` | 1 | Repoint the "current" symlinks at identity `NAME`; print `Current identity changed to NAME` |
| `git identity version` | 0 | Print `Version X.Y.Z` |
| `git identity help` / `-h` / `--help` / `-?` | any | Print usage text |
| (no args) | — | Defaults to `list` |

Argument-count rules: `current`, `list`, `print` take **exactly 0** args; `use` takes **exactly 1**; wrong counts produce an "Incorrect number of arguments" error. An unknown command produces `Unrecognized command: "X"`. Errors print as `Error: <message>` (parse errors print the message directly). Legacy exit code is `0` even on operation failure (a v3 may improve this, but document any change).

`print` output format:
```
Current Git identity: <name>

Git config contents:
--------------------
<gitconfig fragment, trailing newlines trimmed>

Public key:
-----------
<public key, trailing newlines trimmed>
```

Usage text is the canonical list in `Source/Core/Action/Usage.swift` — reuse it verbatim.

### Configuration & filesystem model

Config file: `~/.git-identity-config.json`. It is a flat JSON object mapping identity name → `{ gitconfig, privateKey, publicKey }`, where each value is a file path (tilde-expanded). One entry **must** be named `current` and holds the symlink locations; all other entries are real identities. Example and full setup instructions are in `README.md`.

Core operations:
- **`current` identity** = resolve the symlinks of the `current` entry, then find which named identity's files they point to. If they match no identity, error (`currentIdentityNameNotFound`). If `current` is missing from the config, error (`currentIdentityNotDefined`).
- **`use NAME`** = for each of the three files, remove the existing `current` symlink (if present) and create a new symlink pointing at `NAME`'s corresponding file. Initial setup (no existing `current` symlinks) must work.
- All three files (gitconfig, privateKey, publicKey) are switched together as a unit.

By convention (user-configurable, not enforced): per-identity files are `~/.gitconfig_identity_<name>`, `~/.ssh/id_rsa_git_<name>`, `~/.ssh/id_rsa_git_<name>.pub`; the `current` symlinks are the same names with `current` in place of `<name>`.

### Onboarding (new design area for v3)

First-time setup on a new machine has historically been the main pain point (manual SSH keygen, `~/.ssh/config` edits, `~/.gitconfig` `[include]`, hand-writing the JSON). Designing guided onboarding to automate/validate this is an explicit v3 goal — see design discussion, not yet implemented.

## Legacy Swift build (v2)

Three Xcode targets in `GitIdentity.xcodeproj`:
- **GitIdentityCore** — framework with all domain logic (`Source/Core`): config loading, identity model, file/symlink ops, and the operation classes. This is the part that matters for v3.
- **git-identity** — CLI executable (`Source/CLI/main.swift`); thin wrapper that loads config, parses args, runs an operation. Archiving installs to `/usr/local/bin`.
- **GitIdentity** — macOS status-bar GUI (`Source/GUI`); being dropped in v3.

Commands:
```bash
# Build (CLI scheme)
xcodebuild -project GitIdentity.xcodeproj -scheme git-identity build

# Run tests (GitIdentityCore scheme hosts the XCTest target in Tests/)
xcodebuild -project GitIdentity.xcodeproj -scheme GitIdentityCore test

# Single test
xcodebuild -project GitIdentity.xcodeproj -scheme GitIdentityCore test \
  -only-testing:GitIdentityTests/UseOperationTests/testOperation

# Lint (SwiftLint via mint, pinned to 0.43.1; config in .swiftlint.yml)
bin/run-linter.sh
```

Tests use a `Sandbox` (`Tests/Sandbox.swift`) that builds a throwaway temp home directory with sample identities (`personal`, `work`) and symlinks; `SandboxTestCase` sets it up/tears it down per test. The v3 test suite should preserve this approach: exercise real symlink operations against an isolated temp directory, covering the same operations and the initial-setup (no existing `current` symlinks) case.

### Architectural notes worth knowing

- The Swift design separates **`Action`** (parsed intent, an enum) from **`Operation`** (does the work + prints). `ActionParser.parse` returns a `Result<Action, GitIdentityError>`; `Action.createOperation(config:)` maps to the operation. This intent/execution split and the typed error enum (`GitIdentityError` with `LocalizedError` messages) are clean patterns worth carrying into v3 even in a scripting language.
- `Operation` subclasses (`GitIdentityOperation<SuccessType>`) compute a typed result *then* print it separately, so logic is testable without capturing stdout. Preserve the ability to test results directly rather than scraping printed output.
- The version number for v2 lives in `CURRENT_PROJECT_VERSION` / Info.plist (`CFBundleShortVersionString`); v3 needs its own version source.
