# Troubleshooting

Most generator problems fall into one of three groups:

1. the command is running in the wrong Python environment or directory;
2. generated files no longer match the marked source;
3. the plugin builds locally but behaves differently inside PluginHost.

Start with the first two before debugging JNI or JSI.

## Try this first

From the plugin root, run:

```bash
supernote-module --version
supernote-module doctor --verbose
supernote-module validate --all --verbose
```

If you recently changed a marker, type, constructor, or source file, regenerate
the feature too:

```bash
supernote-module update document --yes
supernote-module validate document --build --verbose
```

Replace `document` with the feature's package name.

For scripts and CI, add `--json` and use the command's exit code. Do not parse
the wording of human-readable output.

## `supernote-module` is not found

Check which Python environment contains the package:

```bash
python3 -m pip show supernote-module-generator
python3 -m pip install --upgrade supernote-module-generator
```

If `pip` finds the distribution but the command is still missing, its scripts
directory is not on `PATH`. Activating the virtual environment that installed
it is usually the simplest fix.

## The generator says this is not a plugin root

Run the command from the directory that contains all three of these:

```text
PluginConfig.json
package.json
android/
```

The generator intentionally does not search parent directories. This keeps an
`add`, `update`, or `remove` command from changing the wrong plugin.

## Doctor cannot find Android tools

If Android Studio builds but Doctor cannot find the SDK, export the SDK path in
the same terminal:

```bash
# Linux
export ANDROID_HOME="$HOME/Android/Sdk"

# macOS
export ANDROID_HOME="$HOME/Library/Android/sdk"
```

Doctor also checks Java, Gradle, Kotlin/KSP, C23/C++23, the NDK, CMake, Node,
the package manager, and JSI inputs. Read the first failed check instead of
changing several tool versions at once.

After moving a project from macOS to Linux, rebuild local dependencies and
generated build output. Gradle, CMake, NDK, Android, and JavaScript caches often
contain absolute paths from the old machine. Do not copy
`android/local.properties` unless its SDK path is valid on the new machine.

Doctor does not use ADB and cannot prove that a plugin will load on the tablet.

## `add` asks for missing choices

In non-interactive mode, the feature package is required. Without `--yes`, the
command also needs every choice that would affect generated output.

This is a complete minimal command:

```bash
supernote-module add document --starter cpp --yes
```

Use `--starter kotlin` for a Kotlin example, or repeat `--starter` to create
both. Starter choices only scaffold files; they do not turn the feature into a
permanent C++ or JVM backend.

If both `package-lock.json` and `yarn.lock` exist, clean up the plugin's package
manager state or choose explicitly:

```bash
supernote-module add document \
  --starter kotlin \
  --package-manager npm \
  --yes
```

## A feature call says `is not installed in the Supernote V2 runtime`

Importing a generated package at the top of a JavaScript or TypeScript file is
supported. The package resolves the active feature when code reads or calls its
API.

This error now means one of two things:

- code accessed a generated function or class as a module-level value before
  PluginHost installed the native runtime; or
- native integration failed and the runtime was never installed.

Keep the import at the top of the file, but make the actual call from the
plugin's normal component, effect, or event flow. Do not replace a normal import
with an arbitrary delayed `require()`.

If an ordinary component or event call still fails, run:

```bash
supernote-module validate document --build --verbose
```

Then collect the feature name and nearby `SupernoteV2Runtime`, `ReactNativeJS`,
and native-loading lines from `adb logcat`.

## JavaScript cannot find the feature package

Validate the feature first:

```bash
supernote-module validate document --verbose
```

Validation checks that the feature is linked from the plugin's `package.json`
and installed in `node_modules`. If installation was skipped or dependencies
were removed, run the plugin's normal package-manager install and validate
again.

Import the generated npm package name, not the source directory or Android
namespace. You can find that name in:

```text
local_modules/document/package.json
```

## A function is missing from `index.d.ts`

Public C++, Kotlin, or Java visibility does not export anything by itself. The
declaration needs deliberate Supernote intent:

```cpp
// @SupernotePluginExport
double pageCount();
```

```kotlin
@SupernotePluginExport
fun pageCount(): Double
```

Then regenerate:

```bash
supernote-module update document --yes
```

`SupernotePluginInternal` is deliberately absent from TypeScript. It creates a
generated cross-language route, not a JavaScript API.

If two declarations in different languages use the same exported name, V2
reports a collision instead of choosing one.

## A marker or annotation is rejected

The V2 names are:

```text
SupernotePluginExport
SupernotePluginInternal
SupernotePluginAsync
SupernoteConstructor
```

C++ uses exact own-line comments, for example:

```cpp
// @SupernotePluginExport
// @SupernotePluginAsync
std::vector<std::byte> loadPage(std::int32_t page);
```

Kotlin and Java import generated annotations from
`supernote.generated.annotations`.

Common errors include:

- using an old or made-up name such as `SupernoteExportObject` or
  `SupernoteService`;
- adding arguments or aliases to a C++ marker;
- combining export and internal intent on the same declaration;
- using async without export or internal intent;
- putting `SupernoteConstructor` on a free function;
- putting a Supernote marker directly on a `.c` declaration;
- expecting Kotlin `suspend` to imply `SupernotePluginAsync`.

The generator reports these as source errors. It does not silently ignore or
reinterpret recognized invalid intent.

## A parameter or result type is rejected

The initial generated boundary supports only:

```text
void
bool
int32
int64
float32
float64
string
bytes
```

Use richer types inside ordinary implementation code, then convert them at the
marked boundary.

Frequent JavaScript-side mistakes are:

- passing `number` where `int64` requires `bigint`;
- passing `ArrayBuffer` or another typed array where bytes require
  `Uint8Array`;
- passing `null` even though nullable marked values are not supported;
- passing a fractional or out-of-range number to an integer parameter.

Wrong argument count or JavaScript type throws `TypeError`. Invalid numeric
shape or range throws `RangeError`.

## A class does not expose the methods you expected

Marking a class exposes the object type. It does not expose every public
method:

```cpp
// @SupernotePluginExport
class Document {
public:
  Document(std::string path);

  // @SupernotePluginExport
  std::int32_t pageCount() const;

  void clearCache();  // ordinary C++; ignored
};
```

Exactly one eligible public constructor becomes the normal `create` path. If
several constructors are eligible, mark exactly one with
`SupernoteConstructor`. Constructors cannot be async.

Object parameters/results, returned-only objects, properties, inheritance, and
custom factories are not supported yet.

The runtime keeps an accepted async method's receiver alive, but it does not
lock the object's state. If calls can overlap, make the implementation
thread-safe or serialize access yourself.

## A synchronous call freezes the plugin UI

A synchronous export runs on the JavaScript thread. It is fine for quick
lookups or small calculations, but a file read, database call, long loop, or
blocking JVM call can freeze the UI.

If the work can block, make the API deliberately async:

```cpp
// @SupernotePluginExport
// @SupernotePluginAsync
std::vector<std::byte> loadPage(std::int32_t page);
```

A normal blocking implementation then runs on the shared bounded worker
executor. A supported Kotlin `suspend` implementation uses its coroutine
adapter.

## An async Promise rejects

Once arguments pass validation and an async operation is accepted, failures
use one `SupernoteError` shape. Check its stable `code`:

```text
RESOURCE_EXHAUSTED
CANCELLED
FEATURE_CLOSED
IMPLEMENTATION_ERROR
INTERNAL
```

- `RESOURCE_EXHAUSTED` means the bounded work queue could not accept more work.
- `CANCELLED` means cooperative cancellation won the operation.
- `FEATURE_CLOSED` means the feature closed while the runtime was still healthy.
- `IMPLEMENTATION_ERROR` means user C++, Kotlin, or Java code failed
  unexpectedly.
- `INTERNAL` means generated/runtime machinery failed or found a broken
  invariant.

There is no public `AbortSignal` or custom cancellable operation object yet.
Internal teardown cancellation is cooperative. A native or JVM call that
cannot stop may finish physically, but its late result is discarded.

During runtime shutdown, a completion may be dropped instead of rejecting. The
JavaScript realm that owned the Promise is already disappearing, so touching
JSI would be unsafe.

See [Error Handling](Error-Handling) for complete `try/catch` examples,
recommended responses for each stable code, and internal C++
`supernote::Result<T>` handling.

In 2.0.0, some Kotlin/JVM async failures can lose their original cause and use
a misleading message such as `unknown C++ implementation failure`. Do not use
that message to decide which backend failed. Keep the stable error code, retain
the related PluginHost logcat, and report the missing JVM cause.

## Gradle succeeds but the packaged plugin is stale

Do not use a packaging script's exit code as the only build check. Run the
strict Android target first:

```bash
./android/gradlew -p android :app:buildCustomApkDebug --no-daemon
bash buildPlugin.sh
```

Then check that the output is fresh and contains the expected `PluginConfig`,
nested `app.npk`, ABI, and shared libraries. An old package can survive if a
script logs a Gradle or copy failure and continues.

## It works after restarting PluginHost but not after reinstalling

Treat first load and same-process reload as two separate tests. Android may
reuse the native library while loading the plugin through a new child
classloader. A route that worked only because `JNI_OnLoad` ran during the first
load can fail on the second.

The tested 2.0.0 build also showed a changed-artifact problem: after adding a
new export and reinstalling in the same PluginHost process, the package and
generated files contained the new function but JavaScript still received the
old feature surface. Restarting PluginHost without clearing its data made the
new export available.

For beta testing, restart PluginHost after installing a build whose generated
API changed. That makes the test usable, but it is not a production fix and
does not prove same-process update support.

Capture:

- device model and firmware;
- PluginHost process ID before and after the test;
- whether the first load worked;
- whether same-process reload worked;
- the complete related `adb logcat` lines.

Do not use copied native libraries as a reload workaround; they can fail to
resolve PluginHost's JSI library namespace. Also do not report a fresh-process
success as proof that reload works.

Device behavior is only confirmed after testing on the intended Supernote and
PluginHost version.

## An update replaced a generated edit

That is expected. Edit files the feature owns, such as C/C++ and Kotlin/Java
implementation source. Treat generated adapters, manifests, JSI/JNI bindings,
runtime files, Gradle fragments, and TypeScript declarations as outputs.

If generated output is wrong, change the marked source or generator. Do not
maintain a private patch inside a generated file.

See [Managing Modules](Managing-Modules) for the ownership rules.

## A transaction was interrupted

Do not delete `.supernote-module-transaction.json` or its staging directory.
Run the next generator command or Doctor and follow the printed recovery step.

Exit code `3` means the command made partial progress and recovery is required.
Preserve the plugin and journal before attempting anything manually.

## When reporting a problem

Include the command, complete output, generator version, host operating system,
and the smallest marked declaration that reproduces it.

Also say which level actually passed:

| Result | What it proves |
| --- | --- |
| Generator tests | Source/model behavior on that computer |
| Gradle, KSP, CMake, and NDK build | Discovery, generation, and compilation |
| TypeScript check | Generated public type surface |
| Package inspection | The expected files reached the package |
| Target-device first load | Initial PluginHost integration |
| Same-process reload and lifecycle tests | Runtime replacement and late-work behavior |

A local build does not prove device loading, and a device first load does not
prove same-process reload.
