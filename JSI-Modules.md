# JSI Modules

The CLI calls this type **JSI Module**.

Use it only when JavaScript genuinely needs to call C++ directly through a synchronous low-overhead API.

Do not choose JSI only because you prefer C or C++. When the result can be returned asynchronously, especially when the feature needs Android APIs or substantial Kotlin or Java integration, a [Native JNI Module](Native-JNI-Modules) is normally easier and safer.

> **Current Supernote limitation:** Maintainer testing on July 30, 2026 found that the generated loading pattern could run in a userdebug or permissive configuration, while an enforcing retail configuration blocked execution of the extracted JSI library with a permission and SELinux denial. Generation and compilation can therefore succeed when runtime execution fails. Test the exact device, firmware, and PluginHost configuration you intend to support.

Before continuing, complete [Getting Started](Getting-Started) or use [Using the CLI](Using-the-CLI#add).

## When JSI is appropriate

Use JSI when all of these are true:

- JavaScript genuinely needs the result synchronously.
- The operation is short and has predictable worst-case time.
- The operation may be called frequently enough that the normal Native Module path materially affects the feature.
- The target PluginHost and device policy have been tested and allow the generated library to execute.

Possible examples include short mathematical or geometric operations and small direct queries of native state.

JSI is not appropriate for:

- File access.
- Network access.
- Waiting on another thread or process.
- Contended locks.
- Long or unbounded loops.
- Large computations performed synchronously.

Direct access does not make blocking work safe.

## Generate the module

```bash
supernote-module doctor --type jsi
supernote-module add fast-math-jsi --type jsi --yes
```

The examples below use:

```text
Package name:     fast-math-jsi
JavaScript name: FastMath
```

JSI generation requires CMake 3.22.1 or newer and an Android NDK whose Clang compiler supports the generated C23 and C++23 code for `arm64-v8a`.

Doctor checks the local toolchain. It cannot prove runtime support on a target Supernote.

## C++ examples and C support

This page uses C++ examples for clarity, but the same workflow and build setup apply to both C and C++ code.

Exported `@SupernoteExport` definitions are C++ because the generated JSI boundary is C++23. C code is fully supported as implementation or helper code: put it in `.c` files and call it from a small exported C++ wrapper through a normal `extern "C"` header.

## What the generator handles

The generator creates:

- C++ HostFunctions.
- Conversion between supported JavaScript and C++ values.
- Native installation into the JavaScript runtime.
- Kotlin loading code.
- CMake and Gradle configuration.
- React Native registration.
- The JavaScript wrapper.
- TypeScript declarations.

You write ordinary marked C++ functions rather than HostFunctions and runtime installation code.

## Where to write your code

Write C and C++ files below:

```text
local_modules/fast-math-jsi/android/src/main/cpp/
```

Update preserves this complete directory, including files you add and starter files you intentionally delete.

Generated HostFunctions, loaders, registration, CMake, Gradle, package, metadata, and declaration files may be replaced by Update.

## Export a C++ function

Place `// @SupernoteExport` immediately before an ordinary top-level C++ function definition:

```cpp
// @SupernoteExport
double add(double left, double right) {
    return left + right;
}
```

Call it directly:

```typescript
import FastMath from 'fast-math-jsi';

const total = FastMath.add(20, 22);
```

Do not use `await`. The C++ function returns before JavaScript continues.

Errors are synchronous as well.

## Supported values

| C++ | JavaScript or TypeScript |
| --- | --- |
| `bool` | `boolean` |
| `double` | `number` |
| `std::string` | `string` |
| `void` return | `void` |

Strings are treated as UTF-8.

Pointers, references, structs, arrays, arbitrary objects, and other C++ types cannot cross the generated boundary directly. Convert to internal types after entering C++.

## Rename the JavaScript function

```cpp
// @SupernoteExport(name = "greet")
std::string make_greeting(std::string name) {
    return "Hello, " + name;
}
```

```typescript
const message = FastMath.greet('Ziv');
```

Export names must be unique and valid JavaScript property names.

## C and C++ files

Files ending in `.cc`, `.cpp`, or `.cxx` can contain exported functions.

Files ending in `.c` compile as C23 and can contain helper code, but cannot contain `@SupernoteExport` functions. The generated JSI boundary is C++23.

Use normal `extern "C"` guards when C++ calls C helper functions.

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

These restrictions apply only to the exported boundary.

## The JavaScript thread

A JSI function normally runs on the same thread that called it from JavaScript. JavaScript cannot continue until the function returns.

Measure:

- The complete call.
- Conversion cost.
- The worst realistic input.
- Performance on the target Supernote rather than only a desktop.

If the operation is expensive rather than merely frequent, use JNI or another asynchronous design.

## Direct access and performance

JSI avoids the Promise-based Native Module path for supported values.

It is most valuable for many short calls that truly need to be synchronous. It is not automatically faster for an entire feature.

A single batched Native or JNI call can be simpler and faster than thousands of tiny JSI calls when the actual work dominates the bridge overhead.

Choose based on data flow:

- JSI for frequent, short, synchronous operations.
- JNI for C or C++ work that can be requested asynchronously.
- Native Module for Kotlin, Java, and Android APIs.

## Android APIs and Kotlin or Java

JSI gives JavaScript direct access to C++, not direct access to Android APIs.

The generated package includes the Kotlin loading and Android registration required to install the JSI binding. That Kotlin is managed integration code.

When the feature needs substantial custom interaction with Android services or user-owned Kotlin and Java code, use JNI or a separate Native Module.

Manual changes to the generated loader or registration may be replaced by Update.

## Other native languages

Rust, Zig, Go, and other languages with a C-compatible ABI can potentially be called through a C or C++ wrapper in the JSI module.

You are responsible for:

- The additional compiler and Android target.
- Static or shared library packaging.
- Runtime requirements.
- The wrapper.
- CMake or Gradle changes.
- Compatibility with PluginHost's loading environment.

From JavaScript's point of view, the export remains a generated C++ JSI function.

## Runtime support on Supernote

A successful local build proves only that the package can compile.

PluginHost must also:

1. Provide a compatible React Native and JSI runtime.
2. Load the generated library in a compatible linker namespace.
3. Be allowed by Android and SELinux policy to execute the library from the plugin's extracted location.

The generator cannot change firmware, PluginHost, linker namespaces, or SELinux policy.

Success on a permissive or userdebug device does not prove support on an enforcing retail device.

A `Permission denied` or SELinux `{ execute }` denial occurs before your exported implementation runs.

## Validate after changing exports

```bash
supernote-module validate fast-math-jsi --build
```

For full compiler, linker, CMake, and Gradle output:

```bash
supernote-module validate fast-math-jsi --build --verbose
```

Validation scans the C++ source, regenerates the binding, and compiles the library. It cannot prove that PluginHost will execute it.

## Update and remove

See [Managing Modules](Managing-Modules).

```bash
supernote-module update fast-math-jsi
supernote-module remove fast-math-jsi
```

Update preserves the complete `android/src/main/cpp/` tree. Remove deletes it.

## Common problems

See [Troubleshooting](Troubleshooting), especially:

- [Doctor reports a CMake or NDK failure](Troubleshooting#doctor-reports-a-cmake-or-ndk-failure)
- [JSI compiles but does not load](Troubleshooting#jsi-compiles-but-does-not-load)
- [The plugin freezes after a JSI call](Troubleshooting#the-plugin-freezes-after-a-jsi-call)
- [Update removed a custom change](Troubleshooting#update-removed-a-custom-change)
