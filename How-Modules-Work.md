# How Modules Work

This page explains the generated structure after the first workflow. Plugin
developers do not need to edit the infrastructure described here.

## Product boundary

The product is the ability to add native functionality to a Supernote plugin.
The Python package, CLI renderer, templates, code generation, and release
process are supporting machinery.

Each generated module is a local npm/Yarn package below the parent plugin's
`local_modules/` directory. The parent `package.json` receives a `file:`
dependency, and React Native autolinking discovers the package.

```text
Supernote plugin
├── App.tsx
├── PluginConfig.json
├── package.json
├── android/
└── local_modules/
    └── local-math/
        ├── .supernote-module.json
        ├── README.md
        ├── package.json
        ├── index.js
        ├── index.d.ts
        ├── react-native.config.js
        └── android/
```

## Backend paths

### Native

Kotlin/Java exports are scanned during the Android build. The generated
annotation processor and bridge register a React Native module. Returned values
cross the bridge as Promises.

User source:

```text
android/src/main/java/<android-namespace>/
```

### JNI

C++ exports are scanned before CMake compilation. Generated bindings convert
supported values, register JNI methods, load the library, and expose a
Promise-based React Native module.

User source:

```text
android/src/main/cpp/
```

### JSI

C++ exports become synchronous HostFunctions. Generated Kotlin loading and
native installation connect those functions to the JavaScript runtime. This
requires compatible PluginHost libraries and executable-policy support beyond
generation.

User source:

```text
android/src/main/cpp/
```

## Ownership metadata

`.supernote-module.json` records:

- module identity and backend;
- generator/schema version;
- `generated_files` that Update may replace;
- `implementation_roots` preserved by Update.

It is machine-readable ownership data, not a customization file. The generated
README is also infrastructure and is replaced on Update.

## Transaction model

Mutating operations stage changes, journal affected paths, verify
postconditions, and activate or remove the package only when the operation can
complete. When full rollback is not possible, exit code `3` and the retained
journal describe recovery.

This limits partial project state but does not replace Git. A successful Remove
intentionally deletes the complete module, including user-owned source.

The contributor rationale is recorded in
[ADR 0001](https://github.com/Ziv-Ink/supernote-module-generator/blob/main/architecture/decisions/0001-generated-ownership-and-transactions.md).
