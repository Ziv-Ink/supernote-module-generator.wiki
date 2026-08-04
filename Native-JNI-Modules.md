# Native JNI Modules

The CLI calls this type **Native JNI Module**.

Use it when the implementation needs the performance, control, or library support of C or C++, while JavaScript can use a Promise-based interface.

A Native JNI Module remains a normal React Native Native Module from JavaScript's point of view:

```text
JavaScript
→ generated Kotlin Native Module
→ generated JNI binding
→ your C or C++ function
```

This is the middle ground between a Kotlin or Java Native Module and a direct synchronous JSI Module.

Before continuing, complete [Getting Started](Getting-Started) or use [Using the CLI](Using-the-CLI#add).

## Important Kotlin and Android distinction

The package contains generated Kotlin code because Kotlin loads the native library and connects React Native to JNI.

That generated Kotlin is managed glue. It is not the normal user-owned location for a substantial custom Kotlin implementation.

Use JNI when C or C++ performs the exported work and the generated Android layer is enough. When the feature also needs persistent custom Kotlin or Java methods, Android API orchestration, or a larger user-owned Android implementation, use a separate [Kotlin and Java Module](Kotlin-and-Java-Modules) for that part.

Manual changes to generated Kotlin, JNI, loading, registration, Gradle, or CMake files may be overwritten by Update.

## Generate the module

```bash
supernote-module doctor --type jni
supernote-module add native-math-jni --type jni --yes
```

The examples below use:

```text
Package name:     native-math-jni
JavaScript name: NativeMath
```

JNI generation requires CMake 3.22.1 or newer and an Android NDK whose Clang compiler supports the generated C23 and C++23 code for `arm64-v8a`.

## C++ examples and C support

This page uses C++ examples for clarity, but the same workflow and build setup apply to both C and C++ code.

Exported `@SupernoteExport` definitions are C++ because the generated JNI boundary is C++. C code is fully supported as implementation or helper code: put it in `.c` files and call it from a small exported C++ wrapper through a normal `extern "C"` header.

## What the generator handles

The generator creates:

- The Kotlin-facing React Native Native Module.
- JNI bindings and registration.
- Native library loading.
- CMake configuration.
- React Native package registration.
- The JavaScript wrapper.
- TypeScript declarations.

You do not need to write JNI symbol names, `JNI_OnLoad`, registration tables, or a handwritten wrapper for each exported function.

## Where to write your code

Write C and C++ files below:

```text
local_modules/native-math-jni/android/src/main/cpp/
```

Update preserves this complete directory, including files you add and starter files you intentionally delete.

Other generated Android and package files are owned by the generator and may be replaced.

## Export a C++ function

Place `// @SupernoteExport` immediately before an ordinary top-level C++ function definition:

```cpp
// @SupernoteExport
double add(double left, double right) {
    return left + right;
}
```

Call it through a Promise:

```typescript
import NativeMath from 'native-math-jni';

const total = await NativeMath.add(20, 22);
```

The generator scans the marked definition, creates the JNI binding, and updates the TypeScript declaration.

Do not write a second JNI wrapper for the exported function.

## Supported values

| C++ | JavaScript or TypeScript | Return behavior |
| --- | --- | --- |
| `bool` | `boolean` | Promise |
| `double` | `number` | Promise |
| `std::string` | `string` | Promise |
| `void` return | `void` | Direct call without `await` |

Strings are treated as UTF-8.

Pointers, references, structs, arrays, arbitrary objects, and other C++ types cannot cross the generated boundary directly. Convert to internal types after the call enters C++.

A `void` export has no Promise to reject. A native exception is logged rather than returned to JavaScript. Use a value-returning function when JavaScript needs confirmation.

## Rename the JavaScript function

```cpp
// @SupernoteExport(name = "greet")
std::string make_greeting(std::string name) {
    return "Hello, " + name;
}
```

```typescript
const message = await NativeMath.greet('Ziv');
```

Export names must be unique and valid JavaScript property names.

## C and C++ files

Files ending in `.cc`, `.cpp`, or `.cxx` can contain exported functions.

Files ending in `.c` compile as C23 and can contain helper code, but cannot contain `@SupernoteExport` functions. The generated exported boundary is C++.

Use an `extern "C"` guard when C++ calls a C helper:

```c
#ifndef FAST_MATH_H
#define FAST_MATH_H

#ifdef __cplusplus
extern "C" {
#endif

double fast_add(double left, double right);

#ifdef __cplusplus
}
#endif

#endif
```

```cpp
#include "fast_math.h"

// @SupernoteExport
double add(double left, double right) {
    return fast_add(left, right);
}
```

## Export restrictions

An exported function must be an ordinary top-level definition with explicitly named parameters.

The generated boundary does not support:

- Overloaded functions.
- Functions inside namespaces.
- Function templates.
- Pointer or reference parameters and returns.
- Variadic or default arguments.
- `static`, `inline`, `constexpr`, or `extern "C"` exported functions.
- Export markers in `.c` files.

`noexcept` is supported.

These restrictions apply only to the exported boundary. Internal C and C++ can use classes, templates, namespaces, pointers, libraries, and other normal language features.

## Performance and batching

JNI does not remove the React Native bridge. A call crosses both the React Native and JNI boundaries.

Use JNI when each call asks C or C++ to perform a meaningful operation:

```text
JavaScript sends one complete operation
→ C or C++ performs the work
→ JavaScript receives one result
```

Avoid a design that calls JNI for every point, byte, or tiny update.

Benchmark the complete operation, including JavaScript conversion, React Native, JNI, and native work. Do not measure only the inner C++ function.

## Long-running work

A returned value appears as a Promise in JavaScript, but that does not automatically make the native implementation parallel or safe.

You remain responsible for:

- Choosing the correct Android or native thread.
- Avoiding inappropriate thread blocking.
- Making shared native state thread-safe.
- Handling cancellation or lifetime where needed.

A Promise describes how JavaScript receives the result. It is not a threading implementation.

## Add existing C or C++ code

Source files placed below `android/src/main/cpp/` are part of the preserved implementation tree.

External dependencies, prebuilt libraries, and custom linker settings may require manual CMake or Gradle changes. Those build files are generator-owned and may be replaced by Update.

The generator does not guarantee compatibility with:

- Android API 27.
- `arm64-v8a`.
- The target firmware.
- PluginHost's linker namespace.
- Missing transitive shared libraries.

Test the complete native dependency set on the target device.

## Other native languages

Rust, Zig, Go, and other languages that expose a C-compatible ABI can potentially be used behind a small C or C++ wrapper.

The generator does not:

- Install those toolchains.
- Configure their Android target.
- Build or package their runtime.
- Write the wrapper.
- Add their linker configuration automatically.

From the generator's point of view, the exported function remains C++.

JNI is normally safer than JSI when the operation can be asynchronous or also needs Android integration.

## Validate after changing exports

```bash
supernote-module validate native-math-jni --build
```

For complete compiler, CMake, linker, and Gradle output:

```bash
supernote-module validate native-math-jni --build --verbose
```

The build scans the C++ sources, regenerates bindings, and compiles the native library.

## Update and remove

See [Managing Modules](Managing-Modules).

```bash
supernote-module update native-math-jni
supernote-module remove native-math-jni
```

Update preserves the complete `android/src/main/cpp/` tree. Remove deletes it.

## Common problems

See [Troubleshooting](Troubleshooting), especially:

- [Doctor reports a CMake or NDK failure](Troubleshooting#doctor-reports-a-cmake-or-ndk-failure)
- [An exported function does not appear](Troubleshooting#an-exported-function-does-not-appear)
- [The Android build fails](Troubleshooting#the-android-build-fails)
- [Update removed a custom change](Troubleshooting#update-removed-a-custom-change)
