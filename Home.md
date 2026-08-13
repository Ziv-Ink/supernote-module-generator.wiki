# Supernote Module Generator V2

Supernote Module Generator adds typed C/C++ and Kotlin/Java capabilities to an
existing Supernote plugin. It generates the JSI, JNI, KSP, TypeScript, build,
and lifecycle code needed to connect those implementations to JavaScript.

V2 uses one language-neutral logical feature. A feature may contain C/C++,
Kotlin/Java, or both. These are implementation families, not competing public
backend choices. JSI is the only JavaScript frontend, and all features share one
generated and compiled plugin runtime component.

V2 is the current stable architecture, beginning with `2.0.0`. The initial
release deliberately keeps advanced value/object features and
caller-controlled cancellation out of scope.

## Start

1. [Install and add a feature](Getting-Started).
2. Learn the [CLI and automation contract](Using-the-CLI).
3. Read [source intent, types, objects, and JSI behavior](JSI-Modules).
4. For JVM source, read [Kotlin and Java](Kotlin-and-Java-Modules).
5. For native/JVM routing, read [generated native and JNI routes](Native-JNI-Modules).
6. Use [Managing Features](Managing-Modules) and [Troubleshooting](Troubleshooting).

## The practical model

```text
ordinary source
    -> ignored by the generator

SupernotePluginInternal
    -> generated typed routing
    -> hidden from JavaScript

SupernotePluginExport
    -> generated routing
    -> JSI
    -> JavaScript and TypeScript
```

Language visibility does not create an API. A public C++, Kotlin, or Java
declaration is still ordinary code unless it has deliberate Supernote intent.

The initial composable markers are:

```text
SupernotePluginExport       JavaScript-public and routable
SupernotePluginInternal     routable but hidden from JavaScript
SupernotePluginAsync        asynchronous Supernote semantics
SupernoteConstructor       selects one constructor when selection is ambiguous
```

The generator keeps three layers separate:

```text
language-specific source facts
    -> common Supernote API meaning
    -> direct C++ / JNI/JVM / worker / coroutine lowering
```

That lets a Kotlin function and a C++ function produce the same public API
without pretending their compiler and call details are the same.

## Initial values

| Semantic value | JavaScript/TypeScript |
| --- | --- |
| `void` | `void` |
| `bool` | `boolean` |
| `int32` | `number` |
| `int64` | `bigint` |
| `float32`, `float64` | `number` |
| `string` | `string` |
| `bytes` | `Uint8Array` |

Strings use UTF-8 at native/JNI boundaries. Bytes are copied snapshots; only
the visible portion of a `Uint8Array` view is passed. Nullable values,
collections, maps, structs, unsigned integers, and zero-copy buffers are not in
the initial foundation.

## Runtime boundary

Generated code is designed around one plugin runtime, unique runtime and
feature sessions, JS-thread scheduling, cooperative cancellation, and managed
non-JS cleanup. Background work never stores and later uses a
`jsi::Runtime*`.

A successful local Android build proves generation and compilation for that
environment. It does not prove that a particular Supernote firmware,
PluginHost, linker namespace, or SELinux policy will load and run the code.
Target-device behavior must be tested on the intended device.

## What V2 does not provide

Initial V2 does not provide V1 conversion, migration analysis, compatibility
mode, or source rewriting. V1 remains implementation history and reusable
machinery, not a supported parallel product.

The generator also does not create the surrounding Supernote plugin. Plugin
creation, installation, and device debugging belong to the official Supernote
plugin documentation.
