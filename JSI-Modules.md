# JSI Modules

The CLI calls this type **JSI Module**.

Use it when JavaScript specifically needs to call C++ directly through a synchronous, low-overhead API. JSI is intended for short functions that may be called frequently or must return a value immediately.

Do not choose JSI only because you prefer C or C++. If the result can be returned asynchronously, especially when the feature also needs Kotlin, Java, or Android APIs, a [Native JNI Module](Native-JNI-Modules) is normally easier and safer.

> **Current Supernote limitation:** In maintainer testing on July 30, 2026, the generated loading pattern worked on a userdebug/permissive configuration, but an enforcing retail configuration blocked execution of the extracted JSI library with a permission and SELinux denial. Generation and compilation can therefore succeed even when the module cannot run. Verify JSI on the exact device, firmware, and PluginHost you intend to support before depending on it.

## When JSI is the right choice

JSI is appropriate when all of the following are true:

- JavaScript genuinely needs a synchronous result.
- The operation is short and predictable enough to run on the JavaScript thread.
- Avoiding repeated Native Module calls materially matters to the feature.
- The target PluginHost and device policy have been tested and allow the generated library to execute.

Typical examples are small mathematical or geometric operations, direct access to a native object that must be queried repeatedly, or another short API where changing the JavaScript code to use Promises would make the design significantly worse.

JSI is not appropriate for file access, network access, waiting on locks, long loops, or large computations performed synchronously. Direct access does not make blocking work safe.

## Generate the module

Check the Android native toolchain first:

```bash
supernote-module doctor --type jsi
```

JSI generation requires CMake 3.22.1 or newer and an Android NDK whose Clang compiler supports the generated C23 and C++23 code for `arm64-v8a`.

Doctor can test the local build requirements. It cannot prove that the target Supernote will allow the library to execute.

Then run the guided interface and choose **JSI Module**:

```bash
supernote-module
```

Or generate one directly:

```bash
supernote-module add fast-math-jsi --type jsi --yes
```

The examples on this page assume:

- Package name: `fast-math-jsi`
- JavaScript name: `FastMath`

## What the generator handles

The generator creates the repetitive JSI integration, including:

- C++ HostFunctions
- Conversion between supported JavaScript and C++ values
- Native installation into the JavaScript runtime
- Kotlin loading code
- CMake and Gradle configuration
- React Native package registration
- The JavaScript wrapper and TypeScript declarations

You write ordinary marked C++ functions. You do not need to write the HostFunctions or runtime installation code yourself.

## Where to write your code

Write C and C++ files below:

```text
local_modules/fast-math-jsi/android/src/main/cpp/
```

Update preserves this complete directory, including files you add and starter files you intentionally delete.

The generated HostFunctions, loader, registration, CMake, Gradle, package, and declaration files are managed and may be replaced by Update.

## Export a C++ function

Place `// @SupernoteExport` immediately before an ordinary top-level C++ definition:

```cpp
// @SupernoteExport
double add(double left, double right) {
    return left + right;
}
```

Call it directly from JavaScript or TypeScript:

```typescript
import FastMath from 'fast-math-jsi';

const total = FastMath.add(20, 22);
```

Do not use `await`. The function runs synchronously and returns before the JavaScript call continues.

Errors are synchronous as well.

## Supported values

JSI exports currently support these values by value:

| C++ | JavaScript or TypeScript |
| --- | --- |
| `bool` | `boolean` |
| `double` | `number` |
| `std::string` | `string` |
| `void` return | `void` |

Strings are treated as UTF-8.

Pointers, references, structs, arrays, arbitrary objects, and other C++ types cannot cross the generated boundary directly. You can use them internally after converting from the supported exported values.

## Rename the JavaScript function

By default, the JavaScript function uses the C++ function name.

Use an explicit name when needed:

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

Files ending in `.cc`, `.cpp`, or `.cxx` may contain exported functions.

Files ending in `.c` compile as C23 and can provide helper code, but they cannot contain `@SupernoteExport` functions. The JSI boundary itself is generated in C++23.

When C++ calls a C helper, use normal `extern "C"` guards in the header.

## Export rules

An exported function must be an ordinary top-level definition with explicitly named parameters.

The generator does not currently support:

- Overloaded functions
- Functions inside namespaces
- Function templates
- Pointer or reference parameters and returns
- Variadic or default arguments
- `static`, `inline`, `constexpr`, or `extern "C"` exported functions
- Export markers in `.c` files

`noexcept` is supported.

These restrictions apply to the exported boundary, not to the C++ implementation behind it.

## The JavaScript thread

A JSI function normally runs on the same thread that called it from JavaScript. JavaScript cannot continue until the function returns.

This is useful when the result must be immediate, but it also means a slow function freezes the plugin interface. There is no Promise or bridge queue hiding that delay.

Keep exported JSI functions short. Avoid:

- Reading large files synchronously
- Network requests
- Waiting for another thread or process
- Holding contended locks
- Large unbounded loops
- Processing an entire expensive workload in one synchronous call

A function being written in C++ does not make it automatically safe for the JavaScript thread. Measure the complete call on the target Supernote, including conversion and the worst realistic input.

When the operation is expensive rather than merely frequent, use JNI or another asynchronous design instead.

## Direct access and performance

JSI avoids the normal Promise-based Native Module path and lets the generated C++ binding read supported JavaScript arguments and return supported values directly.

This is most valuable when an API needs many short calls. It does not mean JSI is always faster for a complete feature. A single batched Native or JNI call can be faster and simpler than thousands of tiny JSI calls, especially when the actual work dominates the bridge overhead.

Choose the API around the data flow:

- Use JSI for genuinely synchronous, frequent, short operations.
- Use JNI for C or C++ work that can be requested and returned asynchronously.
- Use a Native Module when Kotlin or Java and Android APIs are the natural implementation.

## Android APIs and Kotlin or Java

JSI gives JavaScript direct access to C++, not direct access to Android APIs.

The generated package includes Kotlin loading and Android integration needed to install the JSI bindings, but your exported implementation is C++. When a feature needs substantial communication with Android services or existing Kotlin and Java code, JNI is normally the clearer middle ground.

Custom changes to the generated Kotlin loader or registration code may be overwritten by Update.

## Other native languages

Rust, Zig, Go, and other languages that expose a C-compatible ABI can potentially be called from a small C or C++ wrapper inside the JSI module.

They are not directly supported by JSI or automatically handled by the generator. You are responsible for the additional compiler, Android target, static or shared library, runtime requirements, wrapper, and build configuration.

From JavaScript's point of view, the exported API is still a generated C++ JSI function.

## Runtime support on Supernote

A successful local build proves only that the package and native code can be compiled. For the module to run, PluginHost must also:

1. Provide a compatible React Native and JSI runtime.
2. Load the generated native library in a compatible linker namespace.
3. Be allowed by Android and SELinux policy to execute the library from the plugin's extracted location.

The generator cannot change firmware, PluginHost, linker namespace, or SELinux policy.

Test the exact release configuration you intend to support. Success on a permissive or userdebug device does not establish support on an enforcing retail device.

When the library fails to load with `Permission denied` or an SELinux `{ execute }` denial, changing the exported C++ function will not solve it. The environment is blocking the library before the JSI implementation can run.

## Validate after changing exports

Run a build whenever you add, remove, rename, or change the signature of an exported function:

```bash
supernote-module validate fast-math-jsi --build
```

For full build output:

```bash
supernote-module validate fast-math-jsi --build --verbose
```

Validation scans the C++ sources, regenerates the bindings, and compiles the native library. It cannot prove that PluginHost will load and execute the result.

## Update and remove

Commit your plugin before either command.

```bash
supernote-module update fast-math-jsi
supernote-module remove fast-math-jsi
```

Update preserves the complete `android/src/main/cpp/` tree. It may replace the package files, JavaScript wrapper, TypeScript declarations, generated HostFunctions, Kotlin loader, CMake and Gradle files, registration, metadata, and generated README.

Update cannot rename the module type, package name, JavaScript name, Android namespace, or package version.

Remove deletes the complete generated package, including the preserved C and C++ source tree.

## Common problems

### Doctor reports a CMake or NDK failure

Run:

```bash
supernote-module doctor --type jsi
```

The generated module expects CMake 3.22.1 or newer and NDK Clang support for C23 and C++23 targeting `aarch64-linux-android27`.

### An exported function does not appear

Check that:

- The marker is immediately before the definition.
- The file ends in `.cc`, `.cpp`, or `.cxx`.
- The function is top-level and not overloaded.
- Every parameter is named.
- Every parameter and the return value use supported by-value types.
- The export name is unique.

Then run:

```bash
supernote-module validate fast-math-jsi --build --verbose
```

### The function works but freezes the plugin

The function is taking too long on the JavaScript thread. Reduce the work, make the input smaller, cache the result, or move the operation to a Native JNI Module with an asynchronous interface.

### The module compiles but does not load

Check the device logs for native loading, linker, permission, and SELinux errors. Confirm that you are testing the same firmware and PluginHost configuration you intend to support.

A permission denial on an enforcing target is an environment limitation, not an export-generation error.

### Update removed a custom CMake, Gradle, loader, or registration change

Those files are generated and replaceable. Restore the change from version control and reapply it after future Updates. Keep implementation code that should be preserved inside `android/src/main/cpp/`.
