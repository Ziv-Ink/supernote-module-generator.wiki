# Generated Native and JNI Routes

Native and JNI are V2 implementation routes, not user-facing feature types.
One language-neutral feature may combine C, C++, Kotlin, and Java. The common
generator decides whether each semantic binding uses a direct C++ call,
JNI/JVM adapter, worker task, coroutine adapter, or HostObject method.

```text
feature source
    -> language source models
    -> common Supernote semantics
    -> typed route/lowering plan
    -> one plugin runtime and JSI frontend
```

## Native source

Put C and C++ source below a feature's native implementation root:

```text
local_modules/document/android/src/main/cpp/
├── document.hpp
├── document.cpp
└── checksum.c
```

Initial V2 compiles ordinary C as C23 and C++ as C++23. C remains fully
supported for implementation and library code, but direct Supernote markers
belong to the C++ frontend. A marked declaration in a `.c` file is rejected
with a source-located diagnostic.

C code can expose an ordinary C ABI to marked C++:

```c
// checksum.c, ordinary C23 implementation
#include <stdint.h>

int32_t checksum_adjust(int32_t value) {
  return value + 7;
}
```

```cpp
// document.cpp
#include <cstdint>

extern "C" std::int32_t checksum_adjust(std::int32_t value);

// @SupernotePluginExport
std::int32_t adjustedChecksum(std::int32_t value) {
  return checksum_adjust(value);
}
```

The `extern "C"` declaration is normal C/C++ interop. It is not Supernote
export syntax. C23 also has `nullptr`; the generator must not treat its use as
evidence that a `.c` file is C++.

## Exact C++ markers

C++ markers are exact own-line comments:

```cpp
// @SupernotePluginExport
double pageCount();

// @SupernotePluginInternal
std::int32_t rebuildPage(std::int32_t page);

// @SupernotePluginExport
// @SupernotePluginAsync
std::vector<std::byte> loadPage(std::int32_t page);
```

Aliases, arguments, unknown marker names, conflicting export/internal intent,
async without export/internal reachability, and constructor markers on free
functions are errors. Ordinary unmarked declarations are ignored.

Initial canonical marked-C++ values are:

```text
void
bool
int32_t / std::int32_t
int64_t / std::int64_t
float
double
std::string
std::vector<std::byte>
```

Do not assume similar-looking aliases, containers, pointers, references, or
nullable forms are accepted.

## Direct C++ route

A synchronous C++ export is called inline from its JSI HostFunction:

```text
JavaScript call
    -> validate and convert arguments
    -> direct C++ call on the JS thread
    -> convert result
```

Keep synchronous work short. A long synchronous implementation blocks the JS
thread by definition.

An explicitly async ordinary C++ function uses the shared bounded executor:

```text
JS call
    -> validate/copy arguments
    -> create Promise operation
    -> shared worker executor
    -> C++ implementation
    -> JS-thread completion
```

Initial V2 does not infer native async behavior from `std::future` or an
unknown callback type. Only deliberately supported adapters may change the
lowering route.

## JNI/JVM route

A Kotlin/Java implementation is still presented to JavaScript through JSI:

```text
JavaScript
    -> generated JSI binding
    -> generated native JVM adapter
    -> JNI
    -> stable KSP-generated JVM entry point
```

KSP owns JVM descriptors, owner facts, source locations, nullability,
constructor requirements, and `suspend` information. The common generator owns
the semantic API, cross-language duplicate checks, final TypeScript names, and
route choice.

The JVM manifest and route plan keep JavaScript naming separate from stable JVM
declaration identity. Renaming a public API does not redefine compiler-level
source identity.

## Internal cross-language routes

`SupernotePluginInternal` creates typed generated reachability without a JavaScript
export. For example, generated C++ may call an internal Kotlin function through
JNI, or a JVM adapter may call internal native functionality, without adding a
property to the feature's TypeScript API.

Internal services are lazy per-feature-session owners. JavaScript-public JVM
objects are different: every JS object owns one distinct JVM implementation
instance.

## One compiled plugin runtime

V2 generates one actual runtime/build component per plugin. It contains shared
process/JVM/worker services, runtime and feature sessions, generated bindings,
and all routes required by the plugin's features.

It is not enough to copy the same runtime source into several feature
libraries: that would create multiple executors and process-like singletons.
Logical feature ownership remains independent, while the compiled runtime unit
is plugin-wide.

Initial V2 does not publish a separately versioned runtime AAR/Maven/native
binary and does not require PluginHost to provide a stable Supernote runtime
ABI.

## JNI lifetime and reload rules

Generated code uses JavaVM-level shared services for thread attach/detach and
stores the runtime session's plugin class loader. Long-lived JVM instances use
owned global handles; call-local values use scoped local references.

Same-process PluginHost reload can reuse the already loaded native library
while supplying a new child classloader. Therefore V2 has a repeatable
per-runtime/classloader registration and install path. It must not depend on
`JNI_OnLoad` running again, and it must not use isolated copied libraries as a
reload workaround.

Late work carries runtime and feature generation identity. It cannot touch a
destroyed runtime or accidentally complete against a replacement.

## Build and inspect

```bash
supernote-module update document --yes
supernote-module validate document --build --verbose
```

For strict Android evidence, run the Gradle target directly rather than
trusting a packaging shell script that may preserve old output after a failure.
Then inspect generated `index.d.ts`, the plugin runtime native library, ABI,
and packaged shared-library inventory.

A successful local build is not device execution proof. First load,
same-process reload, JSI install, JNI class loading, BigInt, Promise completion,
and teardown behavior remain target-device concerns.
