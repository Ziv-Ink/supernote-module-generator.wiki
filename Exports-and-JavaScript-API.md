# Exports and JavaScript API

## Terminology

| Term | Meaning here |
| --- | --- |
| Plugin | Parent Supernote React Native app packaged as `.snplg` |
| Local module/package | Generator-managed dependency below `local_modules/`; not a separate plugin |
| Package name | npm/Yarn identity, folder segment, and JS/TS import specifier |
| JavaScript name | Object registered with React Native or exposed by the JSI proxy |
| Android namespace | Java/Kotlin package and generated source path |
| Export | Kotlin/Java method or C++ function exposed to JS/TS |
| Bridge | Generated conversion and dispatch code between JS and Kotlin/Java or JNI |
| Autolinking | React Native discovery through package metadata and `react-native.config.js` |
| Synchronous | Returns before JavaScript continues; JSI runs on the JavaScript thread |
| Asynchronous | Returns a Promise; callers use `await` |
| User-owned | Preserved by Update |
| Generator-owned | Replaceable by Update; do not hand-edit |

The public CLI label “Native Module” means the Kotlin/Java backend. JNI and JSI
are also native code in the general sense.

## Kotlin and Java exports

Write `.kt` or `.java` below:

```text
local_modules/<package>/android/src/main/java/<namespace-path>/
```

Use the generated annotation import:

```kotlin
import com.example.math.nativemodule.annotation.SupernoteExport

class Example {
  @SupernoteExport
  fun add(left: Double, right: Double): Double = left + right

  @SupernoteExport(name = "greet")
  fun makeGreeting(name: String): String = "Hello, $name"
}
```

Requirements:

- public instance method on a concrete public class;
- no suspend, inline, operator, static, generic, extension, or vararg export;
- unique JavaScript export names;
- public constructor taking `ReactApplicationContext`, Android `Context`, or no
  arguments, in that preference order.

| Kotlin/Java boundary | TypeScript | Return behavior |
| --- | --- | --- |
| `Boolean` / `boolean` | `boolean` | Promise when returned |
| `Double` / `double` | `number` | Promise when returned |
| `String` | `string` | Promise when returned |
| `Unit` / `void` return | `void` | Fire-and-forget |

Nullable values, collections, arrays, objects, integer-specific types, floats,
callbacks, and arbitrary Android objects are not supported at the generated
boundary.

```typescript
import Math from 'local-math';

const total = await Math.add(20, 22);
Math.setEnabled(true); // Unit/void export
```

Value failures reject the Promise. Fire-and-forget failures are logged with
module/export context.

## C and C++ exports

Write user code below:

```text
local_modules/<package>/android/src/main/cpp/
```

```cpp
// @SupernoteExport
double add(double left, double right) {
  return left + right;
}

// @SupernoteExport(name = "greet")
std::string makeGreeting(std::string name) {
  return "Hello, " + name;
}
```

Supported boundary types are exactly `bool`, `double`, and UTF-8 `std::string`
by value, plus `void` returns. `noexcept` is supported.

An export must not be overloaded, namespaced, templated, `static`, `inline`,
`constexpr`, `extern "C"`, variadic, pointer-based, reference-based, or declared
with default arguments, attributes, or macros around its signature. Parameters
must be named and export names must be unique.

`.cc`, `.cpp`, and `.cxx` files may export. `.c` files compile as C23 and may
provide helpers but cannot contain export markers. C++ and generated bindings
compile as C++23.

JNI returns are Promise-based:

```typescript
import MathJni from 'local-math-jni';
const total = await MathJni.add(20, 22);
```

JSI returns and errors are synchronous:

```typescript
import MathJsi from 'local-math-jsi';
const total = MathJsi.add(20, 22);
```

## Names requested by Add

| Prompt | Controls | Example and rules | Unique? | Change later? |
| --- | --- | --- | --- | --- |
| Package name | Folder, dependency, import, metadata identity | `local-math`; lowercase ASCII npm grammar, up to 214 characters | Yes | Remove/recreate |
| Description | Local package metadata only | One line; optional | No | No Update option |
| JavaScript name | Registered object/proxy and declarations | `Math`; non-reserved ASCII identifier beginning with a letter | Yes | Remove/recreate |
| Android namespace | Package and generated path | `com.example.math`; at least two safe ASCII segments | Yes | Remove/recreate |
| Package version | Local `package.json`, not plugin version | `0.1.0`; semantic version | No | No Update option |

For `local-math`, Add derives `Math` and `com.example.math`. Initial
`react-native-` or `local-` prefixes and a trailing `-plugin` are excluded from
derived names. Explicit options override inference.

## Ownership summary

| Path | Owner | Update behavior |
| --- | --- | --- |
| Native user packages below `android/src/main/java/` | User | Preserved except generated packages |
| JNI/JSI `android/src/main/cpp/` | User | Entire tree preserved |
| Parent plugin JS/TS | User | Not managed |
| Generated README, metadata, wrappers, declarations | Generator | Replaced/regenerated |
| Gradle, CMake, manifest, processor, bridge, loaders, registration | Generator | Replaced |

Remove deletes both ownership classes because it deletes the complete package.
