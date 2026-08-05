# Managing Modules

The generator owns some files and preserves others. Understanding that boundary is the most important part of safely updating an existing module.

## Managed modules

A generated package contains:

```text
local_modules/<package-name>/.supernote-module.json
```

That metadata identifies the package as managed by Supernote Module Generator.

The parent plugin also contains a local dependency such as:

```json
{
  "dependencies": {
    "local-math": "file:./local_modules/local-math"
  }
}
```

Native Modules can additionally add a generated registration block to `android/settings.gradle` or `android/settings.gradle.kts`.

Do not copy only part of a generated package and expect Update to reconstruct its identity. Preserve the metadata file with the module.

## User-owned implementation roots

Update preserves these implementation roots:

| Module type | Preserved implementation |
| --- | --- |
| Native Module | `android/src/main/java/<namespace-path>/`, excluding generated annotation, processor, bridge, and registration packages |
| Native JNI Module | The complete `android/src/main/cpp/` directory |
| JSI Module | The complete `android/src/main/cpp/` directory |

Files outside those roots are generally generator-owned unless the generated README explicitly says otherwise.

Generator-owned files can include:

- `package.json`
- JavaScript wrappers
- TypeScript declarations
- Gradle and CMake configuration
- Kotlin or Java bridge and registration code
- JNI registration and generated bindings
- JSI HostFunctions and loader code
- Generated metadata and README files

Manual changes to generator-owned files may be replaced by Update.

## Before Update or Remove

Use version control or another backup method.

A safe preparation is:

```bash
git status --short
git diff
```

Then commit, stash, or save a patch for the files that matter.

You do not need to commit unrelated work only to satisfy the generator. The goal is to make it possible to identify and restore changes if Update replaces a customization or Remove deletes the wrong package.

## Safe Update workflow

Run:

```bash
supernote-module update <package-name>
```

Update shows a plan before it executes in an interactive terminal. The plan identifies what will be replaced, preserved, and changed in the parent plugin.

After Update:

```bash
git status --short
git diff
supernote-module validate <package-name> --build
```

Review the diff before continuing with unrelated work.

There is no Update dry run and no built-in file-by-file diff. The displayed plan is a summary, not a substitute for version control.

## What Update preserves

For a Native Module, Update preserves the user implementation source below the selected Android namespace, except for generator-owned subpackages.

For JNI and JSI, Update preserves the complete `android/src/main/cpp/` tree, including:

- Files you added.
- Starter implementation files you edited.
- Starter files you intentionally deleted.

Update can regenerate the package around that implementation.

## What Update cannot change

Update cannot rename:

- The module type.
- The npm package name.
- The JavaScript name.
- The Android namespace.
- The package version stored in the module metadata.

To change one of those values, create a new module and port the implementation.

A safe backend-change workflow is:

1. Back up the current implementation root.
2. Add a new module with the desired type and names.
3. Port the implementation and JavaScript calls.
4. Validate and test the new module.
5. Remove the old module only after the new one works.

Do not expect `update` to convert Native to JNI or JNI to JSI.

## Dependency refresh

Update refreshes npm or Yarn only when package metadata or the local dependency link requires it.

When both lockfiles exist, specify the manager:

```bash
supernote-module update local-math --package-manager yarn
```

`--skip-install` skips a required dependency refresh. It does not change which generated files Update replaces.

## Validate

Structural validation:

```bash
supernote-module validate local-math
```

Structural validation checks the module and its parent integration without running the full Android build.

Build validation:

```bash
supernote-module validate local-math --build
```

Validate every managed module:

```bash
supernote-module validate --all
```

Validate every module and continue far enough to report all failures:

```bash
supernote-module validate --all --build --verbose
```

A module can be structurally valid while the Android build still fails because of implementation code, dependencies, Android tooling, or a third-party library.

A JSI module can build successfully and still fail to load at runtime.

## Remove one module

Interactive removal:

```bash
supernote-module remove local-math
```

Type the exact package name when asked.

The CLI then asks whether to also delete plugin-level build files and compiled
binaries. The default is No. This cleanup covers `build/`, `android/build/`,
and `android/app/build/`; it does not affect source code outside the module
being removed.

Non-interactive removal:

```bash
supernote-module remove local-math --yes
```

To include build-output cleanup in a non-interactive removal, add
`--delete-build-files`:

```bash
supernote-module remove local-math --delete-build-files --yes
```

Remove deletes:

- The complete package below `local_modules/`.
- The implementation source inside that package.
- The parent dependency declaration.
- Generated parent registration for the module.
- The dependency link after the package-manager refresh.

With `--delete-build-files`, Remove also deletes the plugin's `build/`,
`android/build/`, and `android/app/build/` directories, including generated
packages and compiled binaries. This is optional because those outputs may be
useful while investigating a build problem.

Removal is not a way to reset only the generated files. Use Update for that.

## Remove every module

```bash
supernote-module remove --all
```

Interactive removal requires typing:

```text
REMOVE ALL
```

For non-interactive use:

```bash
supernote-module remove --all --yes
```

Review the selected modules before approving this operation.

## Interrupted operations and recovery

Add, Update, and Remove use transactional recovery. If an operation is interrupted, run the generator again before manually deleting its recovery file:

```bash
supernote-module
```

or rerun the relevant command.

The generator attempts to restore or reconcile the interrupted operation at startup.

Exit code `3` means automatic recovery is incomplete. Follow the recovery command printed by the CLI. Preserve the plugin and recovery files until the result is understood.

## Custom Gradle, CMake, loader, or bridge changes

Sometimes a third-party library or unusual integration requires editing a generated file.

When that is unavoidable:

1. Commit or save a patch before editing.
2. Document every generated file changed and why.
3. Keep the custom change as small as possible.
4. Expect to review and possibly reapply it after Update.
5. Run a full build after every Update.

Whenever possible, keep real implementation code inside the preserved implementation root and leave generated integration alone.
