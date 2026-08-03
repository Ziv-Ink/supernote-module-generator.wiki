# Supernote Module Generator

Supernote Module Generator (better name pending) is an easy-to-use CLI tool designed to help leverage the strengths of native code without the hassle and frustration of having to deal with all the boilerplate and code registration that is usually required for using native code in React Native.

This tool is intended for use with an existing Supernote plugin.
If you do not yet have a plugin project, please refer to the official documentation first:

https://docs.supernote.com/

The rest of this wiki assumes that you have already built a Supernote plugin, are familiar with its project structure, and have read the official plugin documentation.

## Why native code?

Most Supernote plugins can and should be written entirely in JavaScript or TypeScript.

Native code becomes useful when your plugin has reached a point where JavaScript is no longer enough. This usually happens for one of two reasons:

* Your plugin needs to access an Android API or an existing native library.
* Your plugin has reached a performance bottleneck that cannot be solved cleanly in JavaScript.

Sometimes it is both.

For Supernote plugins, native code generally means Kotlin or Java running on the Android Runtime, or C and C++ compiled directly for the device.

Native code can give your plugin access to Android functionality that is not available from JavaScript, allow you to reuse existing Kotlin, Java, C, or C++ libraries, and move expensive processing into a language and runtime that is better suited for it.

It can also let you design a more efficient API between JavaScript and the native implementation, especially when large amounts of data or many repeated calls are involved.

Native code is not automatically faster. Moving a slow implementation from JavaScript to another language will not necessarily fix it, and badly designed communication between JavaScript and native code can introduce its own bottlenecks.

The module type and the way you divide the work between JavaScript and native code both matter.

## What does this tool do?

Adding native code to a React Native project normally requires a surprising amount of setup before you can write the code you actually care about.

Depending on the module type, this can include:

* Kotlin or Java module classes
* React Native package registration
* Gradle configuration
* JNI bindings
* CMake configuration
* C or C++ source files
* JSI runtime installation
* JavaScript or TypeScript wrappers
* Keeping names and configuration synchronized across several files

Supernote Module Generator creates and registers this boilerplate for you.

You choose the type of module you need, answer a few questions, and the generator adds the required files and configuration to your existing plugin.

Once the module has been generated, you can open the implementation files and start working on the feature that required native code in the first place.

The goal is not to hide how native code works. You will still need to understand the language, APIs, libraries, and performance decisions involved in your implementation.

The goal is to remove the repetitive integration work and the many small registration mistakes that can prevent otherwise correct native code from being used by React Native.

## Modules

Supernote Module Generator supports three types of native modules, each with its own use cases.

In the CLI, these are called **Native Module**, **Native JNI Module**, and **JSI Module**.

### Native Module

Choose a **Native Module** if your plugin needs access to Android APIs or existing Kotlin and Java libraries, or if you prefer implementing the native part of your plugin in Kotlin or Java rather than JavaScript, TypeScript, C, or C++.

Native Modules are also a good choice for performance-sensitive operations that can be grouped into a small number of larger calls. Communication between JavaScript and Kotlin or Java has some overhead, but when requests and updates are batched rather than sent individually, the bridge is often not the limiting factor.

[Learn how to implement Native Modules](Kotlin-and-Java-Modules).

### Native JNI Module

Choose a **Native JNI Module** if you need the performance, control, or library support of C or C++, but also want that code to work closely with Kotlin, Java, Android APIs, and the rest of the Android environment.

A Native JNI Module is the middle ground between a regular Native Module and a JSI Module. JavaScript still uses the same asynchronous, Promise-based interface as a regular Native Module, while Kotlin or Java connects React Native and Android to your C or C++ implementation.

This is usually the best choice when a feature needs both Android integration and C or C++ processing, or when you want to use an existing C or C++ library without exposing it directly to JavaScript.

[Learn how to implement Native JNI Modules](Native-JNI-Modules).

### JSI Module

Choose a **JSI Module** if you specifically need JavaScript to call C++ directly through a synchronous, low-overhead API.

JSI is most useful for short operations that need to be called frequently, work directly with JavaScript values, or return a result immediately. It avoids the normal Native Module call path and gives the C++ implementation direct access to the JavaScript runtime.

Because JSI functions normally run on the JavaScript thread, long-running work can freeze the plugin until it finishes. JSI is therefore best suited to small, predictable operations rather than simply moving all expensive work into synchronous C++ functions.

JSI modules are implemented in C++. Other native languages with a C-compatible interface, such as Rust or Zig, can potentially be connected through a C or C++ wrapper, but the additional build configuration is not handled automatically by the generator.

Use JSI because your feature needs a direct synchronous API. If you only need C or C++ processing and can return the result asynchronously, a Native JNI Module will usually be easier to integrate with Android and safer for the JavaScript thread.

You should also confirm that the PluginHost version you are targeting supports loading and running JSI native libraries.

[Learn how to implement JSI Modules](JSI-Modules).

## Documentation

### [Getting Started](Getting-Started)

Install Supernote Module Generator, run Doctor, choose a module type, and generate your first module.

### [Kotlin and Java Modules](Kotlin-and-Java-Modules)

Implement a Native Module using Kotlin or Java, access Android APIs, export methods to JavaScript, return values, and handle errors.

### [Native JNI Modules](Native-JNI-Modules)

Connect Kotlin or Java to C or C++, add native source files and libraries, and expose the result through a Promise-based JavaScript API.

### [JSI Modules](JSI-Modules)

Expose synchronous C++ functions directly to JavaScript and understand the performance, threading, build, and PluginHost requirements involved.

## Where should I begin?

Continue to [Getting Started](Getting-Started) to install the generator, check your development environment, choose the correct module type, and generate your first module.