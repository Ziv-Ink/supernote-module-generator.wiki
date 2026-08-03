# Kotlin and Java Modules

The CLI calls this type **Native Module**.

Use it when your plugin needs an Android API or an existing Kotlin or Java library, when you prefer Kotlin or Java over JavaScript or TypeScript, or when the expensive part of the work can be handled in a small number of larger native calls.

Returned values are exposed to JavaScript as Promises. This makes Native Modules a good fit for work that does not need to return synchronously.

## Generate the module

Check the Java and Android environment first:

```bash
supernote-module doctor --type native
```

Then run the guided interface and choose **Native Module**:

```bash
supernote-module
```

You can also generate one directly:

```bash
supernote-module add local-calculator --type native --yes
```

The examples on this page assume:

- Package name: `local-calculator`
- JavaScript name: `Calculator`
- Android namespace: `com.example.calculator`

## Where to write your code

Write Kotlin and Java files below:

```text
local_modules/local-calculator/android/src/main/java/com/example/calculator/
```

The exact path follows the Android namespace chosen during generation.

The starter implementation is `Example.kt`. You can edit it, replace it, or add more Kotlin and Java files in the same source tree.

Do not put your implementation inside generated annotation, processor, bridge, or registration packages. Update may replace those files.

## Export a Kotlin function

Import the `SupernoteExport` annotation generated for your module, then place it on a public instance method:

```kotlin
package com.example.calculator

import com.example.calculator.nativemodule.annotation.SupernoteExport

class Example {
    @SupernoteExport
    fun add(left: Double, right: Double): Double {
        return left + right
    }
}
```

The annotation import changes with the Android namespace selected during generation.

Call the function from JavaScript or TypeScript using the package's default export:

```typescript
import Calculator from 'local-calculator';

const total = await Calculator.add(20, 22);
```

The generator finds the marked method and creates the React Native bridge and TypeScript declaration for it.

## Export a Java function

Java works the same way:

```java
package com.example.calculator;

import com.example.calculator.nativemodule.annotation.SupernoteExport;

public class Example {
    public Example() {}

    @SupernoteExport
    public double add(double left, double right) {
        return left + right;
    }
}
```

The JavaScript call is unchanged:

```typescript
const total = await Calculator.add(20, 22);
```

Kotlin and Java can be used together in the same module.

## Supported values

Exported methods currently support a deliberately small set of values:

| Kotlin or Java | JavaScript or TypeScript | Call behavior |
| --- | --- | --- |
| `Boolean` / `boolean` | `boolean` | Promise when returned |
| `Double` / `double` | `number` | Promise when returned |
| `String` | `string` | Promise when returned |
| `Unit` / `void` return | `void` | Called without `await` |

The supported values can be used as parameters or return values. Nullable values, arrays, collections, callbacks, and arbitrary objects are not currently supported.

When you need to pass more information, convert it into the supported values before crossing the module boundary. For example, structured data can be encoded as a string, or an operation can be split into a few clearly defined primitive parameters.

## Rename the JavaScript function

By default, the JavaScript function uses the Kotlin or Java method name.

Use an explicit export name when the native name should be different:

```kotlin
@SupernoteExport(name = "greet")
fun makeGreeting(name: String): String {
    return "Hello, $name"
}
```

```typescript
const message = await Calculator.greet('Ziv');
```

Export names must be unique within the module and valid JavaScript property names.

## Use Android APIs

An exported class can request Android context through one of these public constructors, checked in this order:

1. `ReactApplicationContext`
2. `android.content.Context`
3. A constructor with no arguments

For example:

```kotlin
package com.example.calculator

import android.content.Context
import com.example.calculator.nativemodule.annotation.SupernoteExport

class DeviceInfo(private val context: Context) {
    @SupernoteExport
    fun packageName(): String {
        return context.packageName
    }
}
```

This is the main reason to choose a Native Module: your implementation is normal Kotlin or Java code running as part of the Android application, so it can use Android APIs and JVM libraries in the same way as other Android code.

Activity injection and arbitrary constructor parameters are not supported. Use the provided context to reach the Android service or API you need.

## Methods that do not return a value

A method returning `Unit` or `void` is exposed as a normal JavaScript function rather than a Promise:

```kotlin
@SupernoteExport
fun setEnabled(enabled: Boolean) {
    // Apply the setting.
}
```

```typescript
Calculator.setEnabled(true);
```

Because there is no Promise to reject, an exception from a `Unit` or `void` method is logged by the generated module but is not returned to JavaScript. Use a value-returning method when JavaScript needs to know whether the operation succeeded.

For a value-returning method, exceptions reject the generated Promise with the error code `LOCAL_NATIVE_MODULE_ERROR`.

## What cannot be exported

The generator only exports ordinary public instance methods on public concrete classes.

It does not currently support:

- `suspend`, `inline`, `operator`, or static methods
- Generic or extension methods
- Varargs
- Nullable parameters or returns
- Arrays, collections, callbacks, or arbitrary objects
- Unsupported constructor parameters

You can still use all of those features internally. Keep the exported method simple and let it call the more complicated Kotlin or Java implementation behind it.

## Performance and batching

The expensive part of a Native Module is often not the Kotlin or Java work itself. It is repeatedly moving values between the isolated JavaScript and Android runtimes.

Avoid designing an API that sends thousands of tiny calls or updates one value at a time. Give the native method enough information to perform a complete piece of work and return the final result.

For example, prefer one method that processes an entire stroke, page, or file over calling a native method once for every point or byte. When the communication is batched this way, the React Native bridge may be a very small part of the total cost.

Measure the actual bottleneck before moving more code into native code. Kotlin or Java is often the simplest option when the work needs Android APIs and the number of calls can remain low.

## Add Kotlin or Java libraries

The generated module is a normal Android library package, so Android and JVM dependencies can be added through Gradle.

However, the generated Gradle files are owned by the generator and may be replaced by Update. Commit the plugin before changing them and be prepared to reapply custom dependency changes after updating the module.

The generator does not check whether a third-party library is compatible with the Supernote Android environment. That still needs to be tested on the target device and PluginHost.

## Validate after changing exports

Run a build whenever you add, remove, rename, or change the signature of an exported method:

```bash
supernote-module validate local-calculator --build
```

The Android/KSP build scans the marked methods and regenerates the bridge and TypeScript declaration.

For more build output:

```bash
supernote-module validate local-calculator --build --verbose
```

If the Kotlin or Java code compiles but the JavaScript declaration is stale, a full `validate --build` is normally the first thing to run.

## Update and remove

Commit your plugin before either command.

```bash
supernote-module update local-calculator
supernote-module remove local-calculator
```

Update preserves your Kotlin and Java implementation below `android/src/main/java/`, except for packages owned by the generator. It may replace package files, the generated README, TypeScript declarations, Gradle files, annotation processing, bridge code, and registration code.

Update cannot rename the module type, package name, JavaScript name, Android namespace, or package version.

Remove deletes the complete generated package, including your Kotlin and Java files.

## Common problems

### The exported function does not appear

Check that:

- The method imports this module's generated `SupernoteExport` annotation.
- The method and containing class are public.
- The class is concrete and has a supported constructor.
- Every parameter and the return value use supported types.
- The export name is unique.

Then run:

```bash
supernote-module validate local-calculator --build --verbose
```

### The module cannot be imported

Confirm that the generated local dependency is present and installed:

```bash
node -p "require('./package.json').dependencies['local-calculator']"
node -p "require.resolve('local-calculator/package.json')"
```

The dependency should point to:

```text
file:./local_modules/local-calculator
```

If the module was generated with `--skip-install`, run the package manager already used by the plugin.

### An Android API is unavailable

Check the generated module's Android version requirements and the API level available on the target Supernote. Compiling against an API does not guarantee that the device implements it or that PluginHost grants the required permission.

### Update removed a custom build change

Update owns the generated Gradle and registration files. Restore the change from version control and keep a clear record of any customization that must be reapplied after future updates.
