# Getting Started

This page walks through adding the first native module to a Supernote plugin.

It assumes that the existing plugin already builds and runs. Creating, packaging, installing, and debugging the plugin itself remain part of the [official Supernote plugin workflow](https://docs.supernote.com/).

## Before changing the plugin

The generator creates a local package and connects it to the parent plugin. Depending on the module type and package manager, it may change:

```text
local_modules/<package-name>/
package.json
package-lock.json or yarn.lock
android/settings.gradle or android/settings.gradle.kts
```

There is no Add dry run.

Before generating a module, use one of these approaches:

- Commit the current plugin state.
- Stash unrelated work.
- Save a patch or backup of the affected files.

You do not need to commit unrelated work solely to use the generator, but you should have a way to distinguish your existing changes from the generator's changes.

## Install the generator

Python 3.9 or newer is required.

On Linux or macOS:

```bash
python3 -m pip install --upgrade supernote-module-generator
```

On Windows, one common form is:

```powershell
py -m pip install --upgrade supernote-module-generator
```

If your system uses a different Python command, replace `python3` or `py` with that command.

Confirm that the executable is available:

```bash
supernote-module --version
```

If the command is not found, see [Troubleshooting](Troubleshooting#the-command-is-not-found).

The Wiki follows the current default branch and may describe changes newer than the installed release. For the exact behavior of your installed version, use:

```bash
supernote-module --help
supernote-module help add
```

## Run from the plugin root

Run the generator from the root of the existing plugin, not from `android/`, `src/`, or another subdirectory.

The current directory must contain:

```text
PluginConfig.json
package.json
android/
android/settings.gradle
```

`android/settings.gradle.kts` is also supported.

The generator does not search parent directories. A quick check on Linux, macOS, Git Bash, or WSL is:

```bash
pwd
ls PluginConfig.json package.json android
```

In PowerShell:

```powershell
Get-Location
Get-Item PluginConfig.json, package.json, android
```

## Choose the module type

Use this practical rule:

- Choose **Native Module** for Kotlin, Java, Android APIs, or Kotlin and Java libraries.
- Choose **Native JNI Module** for C or C++ behind a normal Promise-based JavaScript API.
- Choose **JSI Module** only for a short synchronous C++ API that has been tested in the target PluginHost.

When unsure between JNI and JSI, choose JNI.

See [Home](Home#choose-a-module-type) for the fuller comparison.

## Run Doctor

Doctor checks the current plugin and the development tools required by a module type. It does not change the plugin.

```bash
supernote-module doctor --type native
supernote-module doctor --type jni
supernote-module doctor --type jsi
```

Running without `--type` checks every module type:

```bash
supernote-module doctor
```

That is useful for setting up a complete machine, but it can report missing C or C++ tools even when you only plan to create a Native Module.

Doctor checks:

- The Supernote plugin root.
- Node.js and the detected npm or Yarn command.
- Java 17 or newer.
- An Android SDK identified by `ANDROID_HOME` or `ANDROID_SDK_ROOT` with platform 35.
- The plugin's Gradle wrapper.
- For JNI and JSI, CMake 3.22.1 or newer and a suitable Android NDK.
- For JSI, an advisory runtime-policy boundary that cannot be proven locally.

If Android Studio can build the plugin but Doctor cannot find the SDK, the current terminal may not have the SDK environment variable.

Examples using the usual SDK locations are shown below. Replace the path when your SDK is elsewhere.

Linux:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
```

macOS:

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
```

PowerShell:

```powershell
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
```

Set the variable in your shell startup configuration when it should persist between terminals. See [Troubleshooting](Troubleshooting#doctor-cannot-find-the-android-sdk) before installing a second SDK.

## Open the guided CLI

For the normal human workflow, run:

```bash
supernote-module
```

The main menu contains:

```text
Add module
Update module
Validate module
Remove module
Doctor
Help
Exit
```

In a capable terminal:

- Use the up and down arrow keys to move.
- Press Enter to select.
- Press Esc to return to the previous question or leave the menu.
- Press Ctrl+C to interrupt the operation.

In `--plain` mode, choose numbered options and use `:back` or `:cancel`.

Choose **Add module**, then choose the module type.

The generator asks for:

| Question | Example | Meaning |
| --- | --- | --- |
| Package name | `local-math` | Folder below `local_modules/`, dependency name, and import string |
| Description | Leave empty | Optional package description |
| JavaScript name | `Math` | Object imported and called from JavaScript or TypeScript |
| Android namespace | `com.example.math` | Kotlin or Java namespace and generated Android paths |
| Package version | `0.1.0` | Version stored in the local package |
| Install now | Yes | Runs npm or Yarn after adding the local dependency |

Use a lowercase npm package name such as `local-math` or `@my-plugin/local-math`. Do not use spaces or uppercase letters.

The JavaScript name must begin with a letter and contain only letters and numbers. The Android namespace uses dot-separated Java identifiers.

The package name, JavaScript name, and Android namespace must be unique in the plugin. Update cannot rename them later.

## Understand what Add does

Add creates the generated package, adds the local `file:` dependency to the parent `package.json`, and adds the integration required by the selected module type.

The implementation directory is:

| Module type | User-owned implementation |
| --- | --- |
| Native Module | `local_modules/<package>/android/src/main/java/<namespace-path>/` |
| Native JNI Module | `local_modules/<package>/android/src/main/cpp/` |
| JSI Module | `local_modules/<package>/android/src/main/cpp/` |

Other generated package, bridge, registration, Gradle, CMake, loader, and declaration files may be replaced by Update.

If you choose not to install immediately, Add still creates the module and edits the parent `package.json`. `--skip-install` skips the npm or Yarn command and lockfile refresh; it does not make Add read-only.

## Inspect the result

After Add completes, inspect what changed:

```bash
git status --short
git diff
```

You should see the new module below `local_modules/` and the expected parent integration changes.

The success output includes the module path and the next action. Open the generated package's `README.md` and the implementation directory listed above.

## Write and export one function

Continue with the page for the selected module:

- [Kotlin and Java Modules](Kotlin-and-Java-Modules)
- [Native JNI Modules](Native-JNI-Modules)
- [JSI Modules](JSI-Modules)

Each page explains the supported function signatures and which files are safe to edit.

## Validate the module

After changing an exported function, run:

```bash
supernote-module validate local-math --build
```

Without `--build`, validation checks the generated structure, parent integration, dependency link, and exports. With `--build`, it also runs the applicable Android build through the existing plugin project.

For complete Gradle, compiler, or linker output:

```bash
supernote-module validate local-math --build --verbose
```

A successful JSI build still does not prove that PluginHost can load and execute the library.

## Import it from the plugin

Every generated package has one default export.

For Native and JNI modules:

```typescript
import Math from 'local-math';

const total = await Math.add(20, 22);
```

For JSI modules:

```typescript
import Math from 'local-math';

const total = Math.add(20, 22);
```

Do not use `await` with JSI.

After this point, build, package, install, and debug the plugin using the normal Supernote plugin workflow.

## Use a command directly

The menu is not required. A direct command can still prompt for missing values when run in a terminal:

```bash
supernote-module add local-math
```

A command with documented defaults can be shorter:

```bash
supernote-module add local-math --type native --yes
```

Direct commands are useful for ordinary terminal use as well as scripts. See [Using the CLI](Using-the-CLI) for every command, option, confirmation rule, output mode, and exit code.

## Next steps

- [Using the CLI](Using-the-CLI)
- [Managing Modules](Managing-Modules)
- [Troubleshooting](Troubleshooting)
