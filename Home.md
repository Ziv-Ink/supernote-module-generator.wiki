# Supernote Module Generator

Supernote Module Generator adds C, C++, Kotlin, and Java code to an **existing
Supernote plugin**.

If JavaScript or TypeScript already does everything your plugin needs, you can
stick with it. Native and JVM code add another build toolchain and more ways for
things to go wrong. There should be a reason to use them.

The generator becomes useful when a module needs to call an Android API, use
an existing Kotlin/Java or C/C++ library, keep a native object alive between
JavaScript calls, or move work out of JavaScript for performance.

Doing that by hand means dealing with JSI, JNI, Kotlin Symbol Processing,
CMake, Gradle, React Native registration, TypeScript declarations, threading,
and object lifetime rules before you reach the code that matters. The generator
handles that connection so you can work on the module itself.

This Wiki assumes that your Supernote plugin already builds and runs. Creating,
packaging, installing, and debugging the plugin itself are covered by the
[official Supernote plugin documentation](https://docs.supernote.com/).

## One module, two implementation environments

V2 has one kind of generated module. The CLI calls each independently managed
package a **feature**, but it is not a Native feature, a JVM feature, or a JSI
feature.

Each module can contain two independent implementation environments:

```text
one module
├── Native environment    C and C++
├── JVM environment       Kotlin and Java
└── one generated JavaScript/TypeScript API
```

Both environments reach that API through the same generated frontend:

```text
JavaScript / TypeScript
          ↓
    generated JSI API
       ↙         ↘
    C/C++      generated JNI → Kotlin/Java
```

Use either environment or both. A JVM-only module needs no handwritten C or
C++. A native-only module needs no handwritten Kotlin or Java. The generator's
C++ JSI runtime is shared infrastructure, not a C++ file you must write before
Kotlin can be useful.

You do not choose between Native, JNI, and JSI module types. You only choose
which starter files would be useful today:

| What you are building | Good place to start |
| --- | --- |
| Android API or Kotlin/Java library integration | Kotlin/Java starter |
| C or C++ library integration | C/C++ starter |
| Performance-sensitive C++ code | C/C++ starter |
| Native processing that also needs Android services | Both starters |
| Not sure yet | Start with the language you need now; add the other later |

The starter choice only creates example files. It does not permanently turn the
module into a C++ module or a Kotlin module.

For example, this is still one module:

```text
document/
├── C++ code that parses a file
├── C helper code from an existing library
├── Kotlin code that calls Android APIs
└── one generated JavaScript/TypeScript API
```

The generator works out which environments, build tools, and call routes are
needed from the source you actually write.

## Choose by use case

### Use Kotlin or Java for Android work

Kotlin or Java is usually the natural choice when the module needs Android
APIs, `Context`, an existing JVM library, or Kotlin coroutines.

```kotlin
@SupernotePluginExport
fun pageCount(): Int = 42
```

Read [Kotlin and Java](Kotlin-and-Java-Modules).

### Use C or C++ for native work

C++ is usually the natural choice for an existing native library, low-level
file processing, or short operations that JavaScript needs to call directly.

```cpp
// @SupernotePluginExport
std::int32_t pageCount() {
  return 42;
}
```

C23 source is fully supported as normal implementation code. The marked
JavaScript boundary currently lives in C++23, so a C library is normally called
through a small C++ wrapper.

Read [C and C++](JSI-Modules).

### Use both environments in one module

The two environments do not have to call each other. One exported function can
live in C++ while another exported function lives in Kotlin, and JavaScript sees
both through the same module API.

When native code needs JVM code, V2 can also generate a typed C++ to
Kotlin/Java internal route without exposing the JVM helper to JavaScript. The
reverse direction is not generated in the current release. Handwritten JNI is
technically possible, but it remains an advanced unmanaged escape hatch with
important PluginHost reload limitations.

Read [Using Both Environments](Native-JNI-Modules).

### Keep frequent calls practical

Small scalar calls are cheap enough for normal UI events. If you already have
a group of values, send one batch.

This matters most when C++ calls Kotlin or Java: do the loop on the JVM side
instead of crossing generated JNI once per item. Large strings and byte arrays
are dominated by copying, so keep data on the side that owns it and return only
what the caller needs.

Do not turn one number or one point into a `Uint8Array` merely to avoid a normal
function call. Packing becomes useful when the data is already a real batch.

Read [Performance and Benchmarks](Performance-and-Benchmarks) for the measured
results, decision guide, and limitations. The generated native-to-JVM call flow
is shown in [Using Both Environments](Native-JNI-Modules#bridge-cost-and-batching).

## You choose what JavaScript can see

Normal source code is ignored by the generator, even when it is `public` in C++,
Kotlin, or Java.

Only declarations with deliberate Supernote markers become generated APIs:

```text
SupernotePluginExport
    JavaScript can call it

SupernotePluginInternal
    generated internal routing can reach it, but JavaScript cannot

SupernotePluginAsync
    the call returns a Promise
```

That means changing a helper from `private` to `public` for ordinary language
reasons does not silently change your JavaScript API.

A normal export is synchronous:

```ts
const count = document.pageCount();
```

Add explicit async intent when the JavaScript API should return a Promise:

```ts
const bytes = await document.loadPage(3);
```

You can also export persistent C++ or JVM-backed objects. Each JavaScript object
owns one distinct implementation instance, and only the methods you mark are
visible.

## What the generator handles

For the APIs you deliberately mark, the generator creates the required:

- JavaScript and TypeScript entry points;
- JSI functions and native-object wrappers;
- JNI and Kotlin/Java adapters;
- CMake, Gradle, KSP, and React Native integration;
- argument and result conversion;
- Promise scheduling and error delivery;
- runtime, feature, and native-object lifetime machinery; and
- one shared compiled runtime component for the whole plugin.

The generator does **not**:

- create the surrounding Supernote plugin;
- decide whether native code is actually faster for your workload;
- make an Android API or third-party library compatible with the target device;
- make your own object state thread-safe;
- expose unmarked code automatically; or
- prove that a local Android build will run in a particular PluginHost and
  firmware environment.

## Where to start

- **Adding your first module:** [Getting Started](Getting-Started)
- **Using the native environment:** [C and C++](JSI-Modules)
- **Using the JVM environment:** [Kotlin and Java](Kotlin-and-Java-Modules)
- **Using both environments:** [C/C++ and Kotlin/Java Together](Native-JNI-Modules)
- **Handling failures:** [Error Handling](Error-Handling)
- **Choosing boundaries from measured results:**
  [Performance and Benchmarks](Performance-and-Benchmarks)
- **Understanding commands and prompts:** [Using the CLI](Using-the-CLI)
- **Updating, validating, or removing a module:** [Managing Modules](Managing-Modules)
- **Recovering from a problem:** [Troubleshooting](Troubleshooting)

For the exact options supported by your installed version, use:

```bash
supernote-module --version
supernote-module --help
supernote-module help add
```
