# Supernote Module Generator

Supernote Module Generator adds C, C++, Kotlin, and Java functionality to an
**existing Supernote plugin** and makes it available to JavaScript or
TypeScript.

It does not create the plugin itself. This Wiki assumes that you already have a
plugin that builds and runs and have read the
[official Supernote plugin documentation](https://docs.supernote.com/).

If JavaScript or TypeScript already does everything your plugin needs, stick
with it. Native and JVM code add another toolchain and more ways for things to
go wrong. There should be a reason to use them.

The generator becomes useful when your plugin needs to call Android APIs, use
an existing Kotlin, Java, C, or C++ library, keep an implementation object alive
between calls, or move blocking and expensive work out of JavaScript.

Doing that by hand means dealing with JSI, JNI, Gradle, CMake, Kotlin Symbol
Processing, React Native registration, TypeScript declarations, threading, and
object lifetime rules before you reach the code you actually care about. The
generator takes care of that dull and messy connection code so you can get back
to working on your feature.

## What is a module?

A module is one piece of functionality inside your plugin. For example, a
`document` module might read a file, ask Android for storage information, and
give JavaScript a small API for working with that document.

The generator adds it as a local package inside the existing plugin. It is not
another plugin and it is not a separate application.

The CLI calls this package a **feature** because it can be added, updated,
validated, and removed on its own. In this Wiki, “module” and “feature” mean the
same thing.

V2 has one kind of module:

```text
document module
├── C and C++ code, if you need it
├── Kotlin and Java code, if you need it
├── generated build and connection code
└── one JavaScript/TypeScript API
```

You do not choose between separate Native, JNI, and JSI module types anymore.
You create one feature and use the language that makes sense for each part of
the work.

## Choose a language based on the work

| If you need... | Start with... |
| --- | --- |
| Android APIs or `Context` | Kotlin or Java |
| An existing Kotlin or Java library | Kotlin or Java |
| Kotlin coroutines | Kotlin |
| An existing C or C++ library | C or C++ |
| Low-level file, data, or native processing | C or C++ |
| Native processing that also needs Android services | Both |

This only controls which example files `supernote-module add` creates. It is
not a permanent backend choice. Start with the language you need now and add
the other environment later if the feature grows.

### Kotlin and Java

Kotlin or Java is normally the natural choice when the feature needs Android
APIs, JVM libraries, `Context`, or Kotlin coroutines.

```kotlin
@SupernotePluginExport
fun pageCount(): Int = 42
```

You do not need to write C++ glue to make this callable from JavaScript. The
generator creates that connection for you.

Read [Kotlin and Java](Kotlin-and-Java-Modules).

### C and C++

C or C++ is normally the natural choice for an existing native library,
low-level processing, or performance-sensitive work that belongs in native
code.

```cpp
// @SupernotePluginExport
std::int32_t pageCount() {
  return 42;
}
```

C23 is fully supported as normal implementation code. The marked JavaScript
boundary currently lives in C++23, so a C library is normally called through a
small C++ wrapper.

Read [C and C++](JSI-Modules).

### Using both

C/C++ and Kotlin/Java do not have to live in separate modules. One exported
function can be written in C++ while another is written in Kotlin, and
JavaScript sees both through the same module API.

```mermaid
flowchart TB
    JS["JavaScript / TypeScript"] --> JSI["Generated JSI API"]
    JSI --> Native["C / C++"]
    JSI --> JNI["Generated JNI"]
    JNI --> JVM["Kotlin / Java"]
```

The two sides do not have to call each other. When native code does need a JVM
helper, V2 can generate a typed C++-to-Kotlin/Java call without exposing that
helper to JavaScript. The reverse Kotlin/Java-to-C++ route is not generated in
the current release.

Read [Using Both Environments](Native-JNI-Modules).

## Public in your language does not mean public to JavaScript

Normal source code is ignored by the generator, even when it is `public` in
C++, Kotlin, or Java. The generator only connects declarations that have a
deliberate Supernote marker:

```text
SupernotePluginExport
    JavaScript can call it

SupernotePluginInternal
    generated code can call it, but JavaScript cannot

SupernotePluginAsync
    JavaScript receives a Promise
```

This means you can change an ordinary helper from `private` to `public` for
normal language reasons without accidentally changing your JavaScript API.

A normal export is synchronous:

```ts
const count = document.pageCount();
```

Mark work as async when it may block or when the JavaScript API should return a
Promise:

```ts
const bytes = await document.loadPage(3);
```

You can also expose persistent C++ and JVM-backed objects. Each JavaScript
object owns its own implementation instance, and only the methods you mark are
visible to JavaScript.

## Do not optimize the wrong boundary

Small calls with normal scalar values are practical for ordinary UI events. If
you already have a group of values, send one batch instead of crossing a
generated boundary once for every item.

This matters most when C++ calls Kotlin or Java. If an operation needs to
process ten thousand items, design one call that performs the loop on the JVM
side instead of calling a JVM helper ten thousand times. When the input is
already binary data, pass the supported byte buffer once. Large strings and
byte arrays are mainly affected by copying, so keep the data on the side that
owns it and return only what the caller actually needs.

Do not turn one number or one point into a `Uint8Array` just to avoid a normal
function call. Packing helps when the data is already a real batch.

Read [Performance and Benchmarks](Performance-and-Benchmarks) for the measured
results and practical decision guide.

## What does the generator actually handle?

For the declarations you mark, the generator creates and connects the required:

- JavaScript and TypeScript API;
- JSI functions and object wrappers;
- JNI and Kotlin/Java adapters;
- CMake, Gradle, KSP, and React Native integration;
- argument and result conversion;
- Promise scheduling and error delivery; and
- runtime, feature, and object lifetime handling.

That is the repetitive integration work where one wrong name, signature, build
setting, or lifetime assumption can stop otherwise correct code from working.

The generator does **not**:

- create the surrounding Supernote plugin;
- decide whether native code is faster for your workload;
- make an Android API or third-party library compatible with the tablet;
- make your own implementation thread-safe;
- expose unmarked code automatically; or
- prove that a local build will run on every PluginHost or firmware version.

## Where to start

- **Add your first module:** [Getting Started](Getting-Started)
- **Write C or C++:** [C and C++](JSI-Modules)
- **Write Kotlin or Java:** [Kotlin and Java](Kotlin-and-Java-Modules)
- **Use both environments:** [C/C++ and Kotlin/Java Together](Native-JNI-Modules)
- **Handle failures:** [Error Handling](Error-Handling)
- **Review measured call costs:** [Performance and Benchmarks](Performance-and-Benchmarks)
- **Understand commands and prompts:** [Using the CLI](Using-the-CLI)
- **Update, validate, or remove a module:** [Managing Modules](Managing-Modules)
- **Recover from a problem:** [Troubleshooting](Troubleshooting)

For the exact behavior supported by your installed version, use:

```bash
supernote-module --version
supernote-module --help
supernote-module help add
```
