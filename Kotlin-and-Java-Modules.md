# Kotlin and Java

KSP is V2's authoritative Kotlin/Java frontend. It reads what the JVM compiler
actually sees, validates marked declarations, generates route-neutral JVM
entry points where needed, and emits a deterministic versioned manifest. The
common generator then merges those declarations with C/C++ semantics and owns
JSI, JNI call-side code, TypeScript, naming, and cross-language validation.

Python does not parse Kotlin or Java source.

## Source location

Put Kotlin and Java implementation source below the feature's normal JVM root,
for example:

```text
local_modules/document/android/src/main/java/com/example/document/
├── DocumentApi.kt
└── JavaDocument.java
```

The generated annotations are available from:

```kotlin
import supernote.generated.annotations.SupernotePluginAsync
import supernote.generated.annotations.SupernoteConstructor
import supernote.generated.annotations.SupernotePluginExport
import supernote.generated.annotations.SupernotePluginInternal
```

Do not edit generated KSP manifests, adapters, JNI callers, JSI bindings, or
the plugin runtime. Change source declarations, then run the generator/build.

## Functions

A Kotlin top-level function can be exported directly:

```kotlin
@SupernotePluginExport
fun pageCount(): Int = 42
```

A static Java form is also valid:

```java
public final class DocumentApi {
  private DocumentApi() {}

  @SupernotePluginExport
  public static long identity(long value) {
    return value;
  }
}
```

Generated JavaScript is independent of the implementation language:

```ts
document.pageCount(): number;
document.identity(value: bigint): bigint;
```

An internal function is available only to generated cross-language callers:

```kotlin
@SupernotePluginInternal
fun rebuildPage(page: Int): Int = page + 1
```

Unmarked public functions remain ordinary JVM code.

## Initial values

| Supernote value | Kotlin | Java | TypeScript |
| --- | --- | --- | --- |
| `void` | `Unit` | `void` | `void` |
| `bool` | `Boolean` | `boolean` | `boolean` |
| `int32` | `Int` | `int` | `number` |
| `int64` | `Long` | `long` | `bigint` |
| `float32` | `Float` | `float` | `number` |
| `float64` | `Double` | `double` | `number` |
| `string` | `String` | `String` | `string` |
| `bytes` | `ByteArray` | `byte[]` | `Uint8Array` |

JVM `byte` signedness does not alter data; bytes are raw 8-bit patterns. Inputs
and results use copy-based value semantics. Nullable declarations are rejected
until nullability is deliberately added.

## Blocking and suspend async routes

`SupernotePluginAsync` defines the API. `suspend` describes an implementation form:

```kotlin
@SupernotePluginExport
@SupernotePluginAsync
fun blockingLoad(page: Int): ByteArray = readPageBlocking(page)

@SupernotePluginExport
@SupernotePluginAsync
suspend fun coroutineLoad(page: Int): ByteArray = readPage(page)
```

Both expose:

```ts
load(page: number): Promise<Uint8Array>;
```

The ordinary blocking implementation runs on the plugin's shared bounded
worker executor. The supported Kotlin `suspend` form uses the generated
coroutine completion adapter without occupying a worker while suspended.

A `suspend` declaration without `SupernotePluginAsync` is an error. A normal
non-suspend function does not become async unless it has explicit Supernote
async intent.

## JavaScript-owned JVM objects

Initial V2 supports a narrow JVM-backed HostObject model:

```kotlin
@SupernotePluginExport
class Document(private val handle: Long) {
  @SupernotePluginExport
  fun value(): Long = handle

  @SupernotePluginExport
  @SupernotePluginAsync
  suspend fun load(page: Int): ByteArray = readPage(handle, page)

  fun ordinaryHelper() = Unit
}
```

Conceptually this generates:

```ts
Document.create(handle: bigint): Document;
document.value(): bigint;
document.load(page: number): Promise<Uint8Array>;
```

Each JavaScript object owns one distinct JVM instance. Only marked methods are
generated. The one eligible public constructor becomes `create`; multiple
eligible constructors require one explicit `SupernoteConstructor` selection.

Object parameters/results, returned-only objects, properties, inheritance,
custom factories, and advanced object forms are deferred. Constructor and
method arguments must use the initial value set.

An accepted async method owns an appropriate strong JVM handle until the
underlying implementation can no longer access its receiver. Temporary JNI
local references never serve as task-owned state.

## Internal services and instance owners

An internal class represents one lazily created service owner per feature
session and owner declaration:

```kotlin
@SupernotePluginInternal
class IndexService(private val context: Context) {
  @SupernotePluginInternal
  fun rebuild(page: Int): Int = page + 1
}
```

Initial eligible injected constructor forms are conceptually:

```text
Api()
Api(Context)
Api(ReactApplicationContext)
```

`Context` values are runtime dependencies, not JavaScript arguments. Exactly
one eligible constructor is selected; ambiguity or absence is an error. Kotlin
top-level functions, Kotlin `object`, and valid static forms do not require an
owner instance.

Construction is lazy. One concurrent initialization attempt is shared by the
calls that encounter it. A user constructor exception fails that call group as
`IMPLEMENTATION_ERROR`, does not cache a broken owner, and permits a later new
call to retry. Generated/runtime construction failure is `INTERNAL`.

The owner belongs to its feature session. This caching does not make its state
thread-safe; user code must synchronize concurrent access when necessary.

## Class loading and references

The runtime session owns the plugin class loader used to resolve generated JVM
entry points. Lookup and registration are repeatable for a new runtime and
classloader generation. Process-global `JNI_OnLoad` alone is not a safe reload
strategy.

Generated code scopes JNI locals, uses global/owned handles for state that
outlives a call, attaches native worker threads through shared JVM services,
and releases owned non-JS resources even after their JS session becomes
inactive. These are generated implementation rules, not extra annotations a
feature author manages.

## Rebuild after source changes

```bash
supernote-module update document --yes
supernote-module validate document --build --verbose
```

KSP diagnostics include source locations and stable JVM declaration identity.
The manifest schema is versioned; an incompatible version fails clearly rather
than being guessed.
