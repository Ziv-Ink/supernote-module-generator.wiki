# Getting Started

## Requirements

Start from an existing Supernote plugin containing at least:

```text
PluginConfig.json
package.json
android/
```

Python 3.9 or newer is required. The Android build needs the plugin's normal
Java, Android SDK, Gradle, NDK, CMake, React Native, Kotlin, and KSP toolchain.
Run Doctor from the plugin root:

```bash
supernote-module doctor
```

Doctor checks the complete V2 plugin toolchain. It has no backend selector
because a logical feature may use both implementation families.

## Install

```bash
python3 -m pip install supernote-module-generator
supernote-module --version
```

The distribution remains `supernote-module-generator`; the command remains
`supernote-module`.

## Add a feature

Run the guided flow:

```bash
supernote-module add
```

Or specify starter families:

```bash
supernote-module add document --starter cpp --yes
supernote-module add document --starter kotlin --yes
supernote-module add document --starter cpp --starter kotlin --yes
```

The choices mean:

| Starter | Initial file | What can be added later |
| --- | --- | --- |
| C/C++ (native) | C++ example | C23 and C++23 under the native root |
| Kotlin/Java (JVM) | Kotlin example | Kotlin and Java under the JVM root |

Starter selection is scaffolding only. It writes no permanent implementation-
family metadata and never prevents adding the other source family.

The generated feature normally lives at:

```text
local_modules/<package>/
├── .supernote-module.json
├── README.md
├── index.js
├── index.d.ts
├── package.json
└── android/src/main/
    ├── cpp/
    └── java/
```

The plugin-level runtime lives under `android/.supernote-module/v2-runtime/`
and is compiled once for the plugin, not once per feature.

## Write marked source

C++ uses exact own-line comments:

```cpp
#include <cstdint>

// @SupernotePluginExport
std::int32_t pageCount() {
  return 42;
}
```

Kotlin/Java uses generated annotations:

```kotlin
import supernote.generated.annotations.SupernotePluginExport

@SupernotePluginExport
fun pageCount(): Int = 42
```

Ordinary unmarked source remains private to its language even when it is
`public`.

## Generate and build

`update` refreshes generator-owned feature/runtime files and preserves all
user-owned C/C++ and Kotlin/Java implementation source:

```bash
supernote-module update document --yes
supernote-module validate document
supernote-module validate document --build
```

The Android build runs KSP discovery first, then the common semantic generator,
then native/JNI/JSI/TypeScript generation and compilation.

## Use the generated API

The feature package's default export is the generated API. Its exact shape is
in `index.d.ts`. For example:

```ts
import document from "document";

const pages: number = document.pageCount();
```

An explicitly async binding returns a normal Promise:

```ts
const bytes: Uint8Array = await document.loadPage(3);
```

## Next

- [Source intent, values, objects, async, and errors](JSI-Modules)
- [Kotlin and Java](Kotlin-and-Java-Modules)
- [CLI and automation](Using-the-CLI)
- [Managing Features](Managing-Modules)
- [Troubleshooting](Troubleshooting)
