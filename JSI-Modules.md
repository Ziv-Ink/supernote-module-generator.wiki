# Source Intent, JSI, Types, Objects, and Async

JSI is V2's only JavaScript frontend. You do not create a special JSI feature.
Instead, deliberately marked declarations from C++ or Kotlin/Java enter one
common API model, and the generator selects the route to their implementation.

## Explicit source intent

The initial markers are composable and source-named:

| Marker | Meaning |
| --- | --- |
| `SupernotePluginExport` | Generated/routable and JavaScript-public |
| `SupernotePluginInternal` | Generated/routable but hidden from JavaScript |
| `SupernotePluginAsync` | Explicit asynchronous Supernote semantics |
| `SupernoteConstructor` | Select one constructor when automatic selection is ambiguous |

C++ uses an exact own-line comment:

```cpp
// @SupernotePluginExport
std::int32_t pageCount();
```

Kotlin and Java use generated annotations:

```kotlin
@SupernotePluginExport
fun pageCount(): Int = 42
```

The declaration's source name is its API name. Initial V2 has no marker
arguments, aliases, or separate function list in configuration.

Unmarked source is ignored even when it is `public`. This is intentional:
changing ordinary language visibility must not silently change the JavaScript
API.

## Public and internal calls

A public Kotlin implementation can use an internal generated route:

```text
JavaScript
    -> JSI HostFunction
    -> generated native adapter
    -> JNI
    -> Kotlin function
```

An internal declaration omits the JavaScript end of that chain:

```text
C++ generated caller
    -> JNI
    -> internal Kotlin function
```

Cross-language reachability and JavaScript visibility remain separate. An
internal function can be generated and typed without appearing in
`index.d.ts`.

## Initial values

The initial semantic values are exactly:

| Meaning | C++ | Kotlin | Java | TypeScript |
| --- | --- | --- | --- | --- |
| `void` | `void` | `Unit` | `void` | `void` |
| `bool` | `bool` | `Boolean` | `boolean` | `boolean` |
| `int32` | `std::int32_t` or `int32_t` | `Int` | `int` | `number` |
| `int64` | `std::int64_t` or `int64_t` | `Long` | `long` | `bigint` |
| `float32` | `float` | `Float` | `float` | `number` |
| `float64` | `double` | `Double` | `double` | `number` |
| `string` | `std::string` | `String` | `String` | `string` |
| `bytes` | `std::vector<std::byte>` | `ByteArray` | `byte[]` | `Uint8Array` |

Strings use UTF-8 while crossing native/JNI boundaries. JavaScript itself does
not have a UTF-8 string type.

`int64` is always JavaScript `bigint`, never a `number`. Runtime BigInt behavior
must still pass the minimum supported target-device gate before stable V2.

Bytes use copy-based value semantics:

```text
Uint8Array input
    -> copy only byteOffset..byteOffset+byteLength
    -> implementation-owned bytes

implementation result
    -> copy
    -> new owned Uint8Array
```

Empty arrays are valid. `null`, `ArrayBuffer`, other typed arrays, and implicit
coercions are not accepted. Async work never retains a pointer into
JavaScript-owned memory.

The initial foundation defers nullable values, unsigned and smaller integers,
enums, general arrays/lists, maps, structs, and zero-copy/shared buffers.
Native objects follow the object model below rather than the scalar type table.

## JavaScript-public objects

Marking a class with `SupernotePluginExport` exposes the object type. It does not
expose all public members:

```cpp
// @SupernotePluginExport
class Document {
 public:
  explicit Document(std::string path);

  // @SupernotePluginExport
  std::int32_t pageCount() const;

  void rebuildCache();  // ordinary C++, ignored
};
```

With exactly one eligible public constructor, the generated API is
conceptually:

```ts
Document.create(path: string): Document;
document.pageCount(): number;
```

If more than one constructor is eligible, the generator does not guess. Mark
the selected constructor with `SupernoteConstructor`. A public object with no
eligible constructor is an error in initial V2.

Every regular method requires its own `SupernotePluginExport` or
`SupernotePluginInternal`. Properties, object parameters/results, returned-only
objects, inheritance, custom factories, and other advanced object forms are
deferred.

C++ HostObjects own a `std::shared_ptr` receiver. A JVM-backed HostObject owns
one distinct JVM instance. An accepted async method retains its implementation
receiver until physical work can no longer access it, even if JavaScript drops
the wrapper or teardown settles the Promise earlier.

The generator does not add a per-object mutex or serial queue. Lifetime safety
does not make user object state thread-safe; concurrent calls remain the
implementation's responsibility.

## Explicit async behavior

Async is never inferred from a language feature:

```text
SupernotePluginExport
    -> synchronous API returning T

SupernotePluginExport + SupernotePluginAsync
    -> asynchronous API returning Promise<T>
```

A normal blocking function with `SupernotePluginAsync` runs through the shared
bounded worker executor. A supported Kotlin `suspend` implementation uses its
coroutine adapter. Both routes have the same Promise, error, cancellation,
teardown, and runtime-session behavior.

Kotlin `suspend` without `SupernotePluginAsync` is an error. An unknown future-like
form is not guessed. Initial V2 does not expose `AbortSignal` or a custom
operation object; it still uses one internal cooperative-cancellation mechanism
for feature/runtime teardown and supported adapters.

## Boundary errors and operation errors

Before an async operation is accepted, JavaScript contract mistakes throw
synchronously:

```text
wrong argument count or JavaScript type -> TypeError
integer mismatch or numeric range       -> RangeError
```

After successful validation, an async operation has one failure channel:
Promise rejection. Synchronous bindings throw their failures directly.

Generated APIs export one `SupernoteError` class:

```ts
type SupernoteErrorCode =
  | "RESOURCE_EXHAUSTED"
  | "CANCELLED"
  | "FEATURE_CLOSED"
  | "IMPLEMENTATION_ERROR"
  | "INTERNAL";

class SupernoteError extends Error {
  readonly code: SupernoteErrorCode;
}
```

`IMPLEMENTATION_ERROR` means an unexpected user C++/Kotlin/Java failure.
`INTERNAL` means generated/runtime machinery failed or violated an invariant.
Backend exception class names are not a stable JavaScript API.

## Sessions, teardown, and completion

All generated features share one compiled plugin runtime component:

```text
process/platform services
    -> runtime session
    -> feature session
```

Background work asks the runtime session to schedule a completion on the JS
thread. It does not retain and later use a `jsi::Runtime*`. Runtime and feature
generation identities prevent old work from completing against replacements.

Feature-only teardown rejects pending Promises while the runtime is healthy.
Runtime teardown touches no JSI and drops late results. Running code is not
forcefully killed; cancellation is cooperative, unavoidable work may finish,
and its result is discarded after cancellation wins.

Normal completion, cancellation, and teardown atomically compete for one
pending operation. Exactly one path can own JavaScript settlement.

## Device boundary

Generated code uses a repeatable per-runtime/classloader install path. It does
not rely only on one process-wide `JNI_OnLoad` registration. Even so, a local
compile cannot prove same-process PluginHost reload, runtime generation
isolation, Promise completion, BigInt behavior, or teardown races. Those are
target-device release gates.
