# Managing Features

A feature is the user-facing ownership unit. It is language-neutral and may
contain both implementation families. The generated runtime/build component is
plugin-wide and is refreshed as features are added, updated, or removed.

## Know what you own

User-owned implementation normally lives below:

```text
local_modules/<package>/android/src/main/cpp/
local_modules/<package>/android/src/main/java/
```

The generator owns the feature metadata, package entry points, TypeScript
declarations, adapters, manifests, build wiring, and plugin runtime sources.
The generated feature README identifies the ownership boundary for that
version.

Do not place durable custom logic in generated JSI, JNI, KSP, Gradle, CMake, or
TypeScript output. Put it in implementation source and express generated API
intent with the supported markers.

Before a large generator operation, keep the normal project safety net: commit
your work, save a patch, or otherwise know which changes already belong to you.

## List and validate features

Validate every managed feature:

```bash
supernote-module validate --all
```

Run a structural check for one feature:

```bash
supernote-module validate document
```

Add a build when compiler/linker evidence is needed:

```bash
supernote-module validate document --build --verbose
```

Structural validation does not run a full Android build. A successful Android
build still does not prove PluginHost device behavior.

## Update generated state

After upgrading the generator or changing feature integration, run:

```bash
supernote-module update document
```

The update plan states which files are replaced, preserved, and changed in the
parent plugin. Confirmation defaults to Yes. For automation:

```bash
supernote-module update document --yes --plain
```

Update preserves C/C++ and Kotlin/Java implementation roots. It does not
convert source, infer a permanent backend, or expose unmarked declarations.

Marked-source discovery and final TypeScript generation are part of the
Android KSP/common-codegen path. After changing annotations or C++ markers, run
the build/generation step and inspect the regenerated `index.d.ts`.

## Add another source family later

Starter selection is not feature metadata. A feature created with only a C++
starter can later add Kotlin or Java source, and a Kotlin starter can later add
C or C++ source. No conversion command is required.

Use the established implementation roots, add deliberate markers only to
declarations that need generated reachability, then update/build. The manifest
and source scan derive the required routes.

## Remove one feature

Interactive removal requires the exact package name:

```bash
supernote-module remove document
```

For an unambiguous automated removal:

```bash
supernote-module remove document --yes --plain
```

Removal updates the parent dependency and shared plugin runtime. Implementation
source is retained transactionally until parent changes, dependency refresh,
and postcondition checks succeed.

## Remove all managed features

Interactive removal requires the exact phrase `REMOVE ALL`:

```bash
supernote-module remove --all
```

Automation must state both scope and confirmation:

```bash
supernote-module remove --all --yes --plain
```

This removes managed features only. It does not create a V1 maintenance branch,
perform migration, or rewrite unrelated plugin source.

## Build-output cleanup is separate

Remove preserves build output by default. This is true even with `--yes`.

To remove the documented plugin build directories as part of the transaction,
pass the separate opt-in:

```bash
supernote-module remove document --delete-build-files --yes
```

The cleanup scope is exactly:

```text
build/
android/build/
android/app/build/
```

The option does not widen removal to caches elsewhere on the machine or to
user-owned implementation outside the selected feature.

## Interrupted operations and recovery

Mutating operations stage changes and record a transaction journal before
changing the plugin. On the next command, pending recovery runs before new work.

If a command returns exit code `3`, read its recovery instructions. Do not
delete the journal or staging directory blindly; they may be the only remaining
copy of detached implementation source.

Use:

```bash
supernote-module doctor --verbose
git status --short
git diff
```

If automatic recovery cannot finish, preserve the journal and staged data while
collecting the exact error.

## Version and release boundary

V2 keeps the `supernote-module-generator` distribution and
`supernote-module` command. Stable V2 begins with `2.0.0`; later development
and prerelease builds use the corresponding PEP 440 development/prerelease
series without changing either public identity.

Initial V2 has no V1 converter, compatibility mode, migration analyzer, or
source rewriting. Preserved V1 history exists for implementation provenance,
not as a supported input format.
