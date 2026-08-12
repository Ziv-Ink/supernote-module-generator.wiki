# Using the CLI

Run `supernote-module` from the root of an existing Supernote plugin. The root
must contain `PluginConfig.json`, `package.json`, and `android/`.

The CLI manages language-neutral **features**. It does not ask you to choose a
Native, JNI, or JSI backend. A feature can contain C/C++ and Kotlin/Java source,
and the generated semantic and routing plans determine the build requirements.

## Commands

```text
supernote-module
supernote-module add [PACKAGE] [options]
supernote-module update [MODULE] [options]
supernote-module validate [MODULE] [options]
supernote-module validate --all [options]
supernote-module remove [MODULE] [options]
supernote-module remove --all [options]
supernote-module doctor [options]
supernote-module help [COMMAND]
```

Running the command without arguments opens the guided menu. Direct commands
can still ask for missing values when standard input and output are interactive.

## Add

`add` creates and links one local feature:

```bash
supernote-module add document --starter cpp
supernote-module add document --starter kotlin
supernote-module add document --starter cpp --starter kotlin
```

The `--starter` option is repeatable:

- `cpp` creates a C++ starter in the native implementation root. C23 `.c`
  source can be added there.
- `kotlin` creates a Kotlin starter in the JVM implementation root. Java
  source can be added there.

This choice controls only the initial example files. It does not assign a
backend or restrict which source languages the feature can contain later.

Add options:

```text
--starter <cpp|kotlin>
--description <TEXT>
--javascript-name <NAME>
--android-namespace <NAME>
--package-version <VERSION>       default: 0.1.0
--package-manager <npm|yarn>
--skip-install
--build
--yes
```

In an interactive terminal, omitted values are requested in a linear wizard.
Add runs after the last valid answer; it has no separate final confirmation.

In non-interactive use, `PACKAGE` is required. Without `--yes`, every
output-affecting decision, including at least one `--starter`, must be explicit.
With `--yes`, documented defaults select the C/C++ starter, omit the
description, use version `0.1.0`, derive valid names, and install the local
dependency. If both npm and Yarn lockfiles exist, pass `--package-manager`.

Example suitable for automation:

```bash
supernote-module add @acme/stylus \
  --starter cpp --starter kotlin \
  --javascript-name Stylus \
  --android-namespace com.acme.stylus \
  --package-manager npm \
  --yes --plain
```

## Update

`update` refreshes generator-owned files while preserving user-owned C/C++ and
Kotlin/Java implementation source:

```bash
supernote-module update document
supernote-module update document --build
supernote-module update document --yes --json
```

Options:

```text
--package-manager <npm|yarn>
--skip-install
--build
--yes
```

The command displays what will be replaced, preserved, and changed in the
parent plugin. Confirmation defaults to Yes. Dependency installation runs only
when the package metadata or local link needs refreshing.

Gradle performs KSP and common semantic generation. After changing marked
declarations, run the Android generation/build path before treating
`index.d.ts` as current.

## Validate

Structural validation is the default:

```bash
supernote-module validate document
supernote-module validate --all
```

Add `--build` to run the applicable Android build:

```bash
supernote-module validate document --build --verbose
```

Interactive validation asks whether to build and defaults to No. `--all`
reports every feature failure before returning failure.

Validation checks local structure and plugin integration. A successful build
does not prove execution inside a particular PluginHost or firmware.

## Remove

Remove one feature or all managed features:

```bash
supernote-module remove document
supernote-module remove document --yes
supernote-module remove --all --yes
```

Interactive removal requires the exact package name. Removing everything
requires the exact text `REMOVE ALL`. `--yes` is valid only when the command
already has an unambiguous target.

Build outputs are preserved by default. To remove exactly `build/`,
`android/build/`, and `android/app/build/`, request it explicitly:

```bash
supernote-module remove document --delete-build-files --yes
```

`--yes` never enables build-output deletion on its own.

Implementation source remains recoverable until parent changes, dependency
refresh, and postcondition checks succeed. If a transaction was interrupted,
the next command attempts safe recovery before starting new work.

## Doctor

```bash
supernote-module doctor
supernote-module doctor --json
```

Doctor checks the JavaScript, Android, Kotlin/KSP, C23/C++23, NDK, CMake,
Gradle, and JSI requirements used by the plugin-level runtime. It does not use
ADB and cannot prove target-device runtime compatibility.

## Output modes

All operational commands accept:

```text
--quiet     errors plus one final result line
--verbose   full subprocess output and diagnostics
--json      one versioned machine-readable result
--no-color  no ANSI color
--plain     line-oriented ASCII interaction
--debug     internal diagnostics and tracebacks
```

`--quiet`, `--verbose`, and `--json` are mutually exclusive. JSON mode is
non-interactive and emits one result object. Do not parse the human renderer in
automation; use `--json`.

## Exit codes

| Code | Meaning |
| ---: | --- |
| `0` | Success or user cancellation |
| `1` | Operation, verification, or build failure |
| `2` | Usage or input error |
| `3` | Partial completion requiring recovery |
| `130` | Interrupted |

Cancellation is not reported as a failure. A partial result includes recovery
guidance; follow it before editing generated state manually.

## Current installed behavior

The Wiki may describe work newer than an installed development build. The
installed command remains authoritative for its exact options:

```bash
supernote-module --version
supernote-module --help
supernote-module help add
```
