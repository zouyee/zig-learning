# zig-learning [![Build Status](https://github.com/zouyee/zig-learning/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/zouyee/zig-learning/actions/workflows/main.yml)

A bunch of links to blog posts, articles, videos, etc for learning Zig. Feel free to submit a pull request if you have some links/resources to add. Also, I try to verify that the articles below have some real content (i.e. they aren't 2 paragraph long blog posts with little information) to ensure I'm not listing "fluff" pieces. If you have an idea for a better way to organize these links, please let me know. **Inspired** by rust-learning.

## Introduction

*Do you want to be convinced that Zig is worth learning?* Let us show you the [Comparison](https://ziglang.org/learn/why_zig_rust_d_cpp/)).

The main documentation is always the best beginning, so if you haven't read it yet, start by reading the [Zig learn](https://ziglang.org/learn/)). Online learning resources at [zig.guide](https://zig.guide/) and [ziglings exercises](https://codeberg.org/ziglings/exercises/).

### Tag meanings

* :star: Something made by repo owner member.
* :end: Concepts are still useful but code could not compile.
* :soon: Work In Progress.

## Table of Contents

* [Books](#books)
* [Videos](#videos)
  * [Playlists](#playlists)
  * [Presentations](#presentations)
* [Podcasts](#podcasts)
* [Zig in practice](#zig-in-practice)
* [Best Practices/Style Guides](#best-practicesstyle-guides)
* [Cheat sheets](#cheat-sheets)
* [Zig internals](#zig-internals)
* [Compilation](#compilation)
* [FFI](#ffi)
* [CI / Testing](#ci--testing)
* [Debug / Profiling](#debug--profiling)
* [Are we ... yet?](#are-we--yet)
* [Comparison with Other Languages](#zig-comparison-with-other-languages)
* [Applications / Libraries / Tools](#applications--libraries--tools)
* [AI / Machine Learning](#ai--machine-learning)
* [Language stuff](#language-stuff)
  * [Closures](#closures)
  * [Documentation](#documentation)
  * [Enums](#enums)
  * [Errors](#errors)
  * [Iterators](#iterators)
  * [Memory](#memory)
  * [Comptime](#comptime)
  * [Strings](#strings)
  * [Syntax extensions](#syntax-extensions)
  * [Optional](#optional)
* [Playground](#playground)
* [Locale links](#locale-links)
* [Weekly Zig Startup Jobs](#weekly-zig-startup-jobs)
* [Connection](#connection)
  * [Fearless Zig Bloggers](#fearless-zig-bloggers)
* [Tutorials & Workshop Materials](#tutorials--workshop-materials)
* [Archive](archive/) - older entries grouped by year

## Books

* [pedropark99/zig-book](https://github.com/pedropark99/zig-book) - An open, technical and introductory book for the Zig programming language (2.7K stars)
* :star: [Zig Programming Language](https://ziglearn.org) - An introductory book on Zig, covering the basics to advanced topics.
* :star: [zig-cookbook](https://cookbook.ziglang.cc/) - Simple Zig programs that demonstrate good practices to accomplish common programming tasks.

## Videos

* :star: [Introduction to Zig](https://www.youtube.com/watch?v=YXrb-DqsBNU&list=PLV9VPfCMjvoAkgrPTuGCoRnelFwlKXyTS) - A video introduction to Zig and its features.
* :star: [Zig ShowTime](https://www.youtube.com/@ZigSHOWTIME) - A playlist of talks and tutorials on Zig by community members.
* :star: [Zig Roadmap 2024(Andrew Kelley)](https://www.youtube.com/watch?v=5eL_LcxwwHg)
* :star:[Is 2024 The Year Of Zig ?](https://www.youtube.com/watch?v=DucriSA8ukw)
* [Advent of Code 2023 in Zig](https://www.youtube.com/watch?v=HftiNZwMdzY)
* [Zig Roadmap 2026](https://www.youtube.com/watch?v=x3hOiOcbgeA) - Zig SHOWTIME
* [Zig Build System Basics (Zig 0.14)](https://www.youtube.com/watch?v=jy7w_7JZYyw) - Zig SHOWTIME
* [I Made My Own OS Using Zig!](https://www.youtube.com/watch?v=KMgUgPFHL7Y) - Emez Labs
* [Zig Development Async/Await Resurrection](https://www.youtube.com/watch?v=0kUvoU60pbc) - Andrewrok Archives
* [Data-Oriented Design Revisited: Type Safety in the Zig Compiler](https://www.youtube.com/watch?v=KOZcJwGdQok) - Matthew Lugg
* [Zigtoberfest 2026 Live Stream](https://youtu.be/Hp6z1eNRQCo) - Full recording of the Munich conference, including Loris Cro's keynote and 6 talks
* [Zig 0.16 IO: Everything You Need to Know](https://youtu.be/BUX01em5eG4) - Pokelego Dev explains the new `std.Io` interface in Zig 0.16
* [What Changed in Zig 0.16.0 — Standard Library Breaking Changes](https://youtu.be/gigcEucB0CQ) - Ziggurat
* [How to Actually Learn Zig (2027 Edition)](https://youtu.be/dYGSPyp41vY) - An up-to-date learning path and resource guide
* [Can Zig Beat Unity's Burst Compiler?](https://youtu.be/EHeZN_I45EQ) - git-amend benchmarks Zig against Unity's Burst compiler
* [Pushing CSV to the Limits](https://www.youtube.com/watch?v=f1wETGXJ2Fw) - Peyman Mortazavi's Zigtoberfest 2026 talk on high-performance CSV parsing in Zig
* [Zig 0.17 Release Notes — TLDR Highlights](https://www.youtube.com/watch?v=yWZxuZoH3j0) - A short rundown of the Zig 0.17 release highlights
* [Lock-free data structures in Zig](https://www.youtube.com/watch?v=TJrgOTj0zmI) - Lukas Pietzschmann's talk on designing and implementing lock-free data structures in Zig
* [State of the (Tagged) Union Address by Andrew Kelley](https://www.youtube.com/watch?v=zwi5b5xSsKA) - Andrew Kelley's Systems Distributed 2026 keynote on Zig's toolchain progress, "Dependency Zero", and the road to 1.0
* [From 250MB Chromium to 441KB Zig on a Pi Zero](https://www.youtube.com/watch?v=1CrYFax4d2c) - Rene Schallner's Zigtoberfest 2026 talk on replacing a Chromium kiosk with a 441KB Zig + SDL2 renderer on a Raspberry Pi Zero

### Playlists

* :star:[Zig Programming Language](https://www.youtube.com/playlist?list=PLV9VPfCMjvoAkgrPTuGCoRnelFwlKXyTS)

### Presentations

* 2026-12-09 - [The state of post-quantum cryptography in Zig](https://00f.net/2026/12/09/post-quantum-cryptography-in-zig/) - Frank Denis surveys post-quantum cryptography support in Zig's standard library
* 2026-12-04 - [Zig Devlog: Package Conflict Management and Build System Documentation](https://ziglang.org/devlog/2026/) - Andrew Kelley on dependency conflict resolution (selection vs. namespacing/exemption), maker-process refactors, and official build system documentation
* 2026-11-06 - [Libghostty 1.0](https://mitchellh.com/writing/libghostty-1-0) - `libghostty-vt` reaches 1.0 with a stable C ABI; already powers the terminal in JetBrains IDEs (12.5M+ users) and has bindings for Rust, Go, Swift, Python, and more
* 2026-11-03 - [Zig 0.17.1 Released](https://ziglang.org/news/0.17.1-released/) - Bug fix release addressing 57+ issues reported after the 0.17.0 release
* 2026-10-24 - [Zig Devlog: Partial Operator Precedence](https://ziglang.org/devlog/2026/) - Confusing operator combinations no longer have default precedence (proposal #114 lands); `zig fmt --upgrade` migrates automatically
* 2026-10-20 - [Zig Devlog: Naked Package Metadata](https://ziglang.org/devlog/2026/) - Package metadata is now processed independently of build scripts
* 2026-10-13 - [Zig Devlog: Printing Package Tree](https://ziglang.org/devlog/2026/) - `zig build --deps tree`-style visualization of the package dependency graph
* 2026-10-14 - [Zig Devlog: Package Hash Consistency Validation](https://ziglang.org/devlog/2026/) - Supply-chain hardening via package hash consistency checks
* 2026-10-02 - [Zig 0.17.0 Release Notes](https://ziglang.org/download/0.17.0/release-notes.html) - Build system reworked with the new Build Server Protocol; ELF linker improvements bring incremental compilation to x86_64-linux
* 2026-09-23 - [The Zig Journey](https://kristoff.it/blog/the-zig-journey/) - Loris Cro's Zigtoberfest 2026 opening remarks: how to approach Zig as a newcomer, intermediate, or advanced user
* 2026-09-12 - [Building PKCS#11 Modules](https://www.youtube.com/watch?v=u6kGCTLCt2w) - Nikola Ubavić on PKCS#11 fundamentals, recorded at Zigtoberfest 2026 in Munich
* 2026-08-27 - [Zig Devlog: Pointer Stability for ArrayLists](https://ziglang.org/devlog/2026/) - `std.ArrayList` gains `lockPointers()`/`unlockPointers()` to catch pointer-stability bugs with a panic instead of silent corruption
* 2026-06-26 - [Zig Devlog: SPIR-V Backend Progress](https://ziglang.org/devlog/2026/) - `@SpirvType`, execution modes on calling conventions, capabilities from CPU features, multi-threaded codegen, and object file linking
* 2026-06-25 - [Zig Devlog: New @bitCast Semantics and LLVM Backend Improvements](https://ziglang.org/devlog/2026/) - Redefined `@bitCast` semantics plus LLVM backend integer lowering and performance work
* 2026-06-30 - [Zig Devlog: Build System Rework & Package Management Move](https://ziglang.org/devlog/2026/) - Package management moved from compiler to build system; 90% wall-time / 95.9% CPU cycle reduction for `zig build --help`
* 2026-06-16 - [Welcoming Our Newest Core Team Members](https://ziglang.org/news/welcoming-new-team-members/) - ziglang.org — Ryan Liptak, Ali Cheraghi, Justus Klausecker, Casey Banner, and Pavel Verigo join the core team
* 2026-04-18 - [Core Team Member Spotlight: Alex Rønne Petersen](https://ziglang.org/news/) - ziglang.org
* 2026-04-14 - [Zig 0.16.0 Release Notes](https://ziglang.org/download/0.16.0/release-notes.html) - Major release debuting I/O as an Interface, Juicy Main, and incremental compilation improvements
* 2026-04-27 - [Zig explores structured concurrency](https://lwn.net/Articles/1067634/) - LWN.net coverage of Zig 0.16.0's new `Io` interface based on structured concurrency
* 2026-09-23 - [Andrew Kelley on Why He Built Zig, Banning AI Contributions, and Moving off GitHub](https://www.infoq.com/news/2026/09/andrew-kelley-zig-no-ai/) - InfoQ write-up of JetBrains' interview with Andrew Kelley
* 2025-11-26 - [Migrating from GitHub to Codeberg](https://ziglang.org/news/migrating-from-github-to-codeberg/) - Zig project officially moves its canonical repository from GitHub to Codeberg
* 2025-02-01 - [Small headed programming for performance with prescheme, nim and zig](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5848-small-headed-programming-for-performance-with-prescheme-nim-and-zig/) - FOSDEM 2025

Older presentations (2024 and earlier) have been moved to the [archive](archive/).

## Podcasts

Older podcasts (2024 and earlier) have been moved to the [archive](archive/).

* 2025-05-29 - [Exploring the Zig programming language with Loris Cro](https://podcasts.apple.com/ng/podcast/exploring-the-zig-programming-language-with-loris-cro/id1740467376) - Coding Chats
* 2025-10-09 - [Zig Creator Andrew Kelley](https://www.youtube.com/watch?v=w74rC-6caxE) - Software Unscripted
* 2025-12-25 - [Loris Cro on the Rise of Zig](https://hanselminutes.com/1029/loris-cro-on-the-rise-of-zig) - Hanselminutes

## Zig in practice

* :star: [Zig By Example](https://ziglang.org/learn/samples/)
* [Why your first FizzBuzz implementation may not work](https://zig.guide/posts/fizz-buzz/)
* :star: [Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one](https://github.com/oven-sh/bun) - Brian Anderson. (Note: Merged to main on 2026-05-14. The core has been rewritten from Zig to Rust.)
* :star: [Building an HTTP client/server from scratch](https://blog.orhun.dev/zig-bits-04/) - A practical guide to building a web server in Zig.
* [Writing a struct deserializer with Zig metaprogramming](https://nathancraddock.com/blog/deserialization-with-zig-metaprogramming/)
* [Starting a new game dev project](https://www.youtube.com/watch?v=YiuCltFZldk) - A practical guide to building a new game dev project
* [Exploring Zig Programming Language with The Mandelbrot Set](https://www.rdiachenko.com/posts/zig/exploring-ziglang-with-mandelbrot-set/) - Explore Zig by building a program that plots the Mandelbrot set
* [Writergate: Zig I/O Interface Overhaul](https://alexrios.me/blog/writergate/) - Alex Rios walks through the 0.16 `std.Io` vtable architecture that replaced `GenericWriter`, including how to implement a custom Writer
* [Zig's Io.Threaded is neat](https://matklad.github.io/2026/08/06/neat-io-threaded.html) - matklad dissects how `std.Io.Threaded` achieves reliable cancellation on blocking syscalls
* [Cancelation Terminology](https://matklad.github.io/2026/08/31/cancelation-terminology.html) - matklad distinguishes synchronous cancelation, asynchronous cancelation, and graceful shutdown
* [What Zig 0.17 Means for Systems Programming with Zig](https://www.mtsoukalos.eu/2026/10/zig-0.17-and-systems-programming-with-zig/) - Mihalis Tsoukalos compiles all 152 examples from his book against Zig 0.17 and documents what breaks (mostly `@cImport` removal)
* [High-Throughput OLTP in Three Simple Steps](https://tigerbeetle.com/blog/2026-09-17-performant-use-of-tigerbeetle/) - TigerBeetle's engineering notes on achieving high-throughput OLTP in a pure-Zig codebase
* [Finding Bugs](https://matklad.github.io/2026/09/19/finding-bugs.html) - matklad on systematic approaches to discovering bugs, continuing the deterministic simulation testing series
* [Benchmark In Milliseconds](https://matklad.github.io/2026/10/05/benchmark-milliseconds.html) - matklad's practical notes on driving performance work with millisecond-scale benchmarks
* [A Terminal Protocol for Program Status (OSC 7501)](https://mitchellh.com/writing/program-status-osc7501) - Mitchell Hashimoto proposes a new terminal escape protocol for reporting program status
* [Migrating cmdtest from Zig 0.15 to 0.16](https://probablyrevert.com/blog/2026-06-23-migrating-cmdtest-zig-015-to-016) - Hands-on migration notes: explicit `Io` parameters, `process.spawn`, `MultiReader`, and the `std.process.Init` struct
* [Avoid Public Functions Calling Other Public Functions](https://matklad.github.io/2026/10/29/pub-calls-pub.html) - matklad on API layering in TigerStyle codebases: keep public functions as thin entry points that delegate to internal implementations
* [Precedence levels are dead; long live precedence sets](https://www.corsix.org/content/precedence-levels-are-dead) - Deep dive into Zig's parser overhaul replacing linear precedence levels with bitwise precedence sets
* [We Have Traits at Home](https://www.axelmagn.com/blog/202610-zig-traits/) - Implementing explicit compile-time trait contracts in Zig using `comptime` structs instead of dynamic dispatch or ad-hoc `anytype`

## Best Practices/Style Guides

* :star: [Zig Design Patterns](https://github.com/SuperAuguste/zig-patterns)
* :star: [Zig API guidelines](https://ziglang.org/documentation/master/)
* [Good Practices for consuming C libraries](https://ziggit.dev/t/best-practices-for-consuming-c-libraries/6819) - [cztomsik](https://ziggit.dev/u/cztomsik)
* [Zig Bits](https://blog.orhun.dev/zig-bits-04/)
* [Best Practices for Structuring Zig Projects with External Dependencies](https://ziggit.dev/t/best-practices-for-structuring-zig-projects-with-external-dependencies/3723) - castholm
* [Comparing Rust vs. Zig: Performance, safety, and more](https://blog.logrocket.com/comparing-rust-vs-zig-performance-safety-more/) - Eze
* [Memory Safety in C++ vs Rust vs Zig](https://medium.com/@shyamsundarb/memory-safety-in-c-vs-rust-vs-zig-f78fa903f41e)
* [A TypeScripter's Take on Zig (Advent of Code 2023)](https://effectivetypescript.com/2024/07/17/advent2023-zig/)
* [Zig in Depth: A video course that covers the Zig programming language in depth.](https://www.youtube.com/playlist?list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t)
* [Zig Type Resolution Redesign and Language Changes in 2026](https://sesamedisk.com/zig-type-resolution-redesign-2026/) - Overview of Zig's type resolution overhaul, lazy field analysis, and incremental compilation improvements
* [Static Allocation, Constant Work](https://matklad.github.io/2026/09/02/static-allocation-constant-work.html) - matklad on TigerStyle's "no dynamic allocation after startup" and "constant work" rules, with Zig examples (object pools, reserved-state objects)

## Cheat sheets

* :star: [Syntax Index](https://ziglang.org/documentation/master/) - Official documentation covering Zig's syntax and key concepts.
* [Community Zig Tutorials](https://zig.news/) - :end: A portal for discovering new Zig tutorials (first iteration offline as of late 2026).
* [Zig Cheat Sheet](https://gist.github.com/jdmichaud/b75ee234bfa87283a6337e06a3b70767) - A handy reference guide with key Zig programming concepts and syntax patterns, created by a Zig community member.
* [Zig Language Patterns](https://github.com/SuperAuguste/zig-patterns) - Best practices and design patterns written by Andrew Kelley, the creator of Zig.
* [Zig Learn](https://ziglearn.org/) - A community-maintained guide for beginners, offering an introduction to Zig's core features with practical examples.
* [Zig Memory Management Guide](https://ziglang.org/documentation/master/#Memory) - Useful tips and tricks for managing memory safely and efficiently in Zig.
* [Zig Playground](https://zig-play.dev/) - An online environment for experimenting with Zig code snippets and testing ideas quickly.
* [Zig Standard Library Overview](https://ziglang.org/documentation/master/std/) - A detailed overview of Zig's standard library, ideal for understanding built-in utilities and functions.
* [Learn X in Y Minutes: Zig](https://learnxinyminutes.com/zig/) - A quick, code-heavy tour of Zig syntax and semantics for developers coming from other languages.

## Zig internals

* :star: [Codeberg Repository](https://codeberg.org/ziglang/zig) - Official Zig repository after migrating from GitHub to Codeberg (November 2025)
* :star: [Zig 0.17.1 Release Notes](https://ziglang.org/news/0.17.1-released/) - Bug fix release addressing 57+ issues reported after 0.17.0
* :star: [Zig 0.17.0 Release Notes](https://ziglang.org/download/0.17.0/release-notes.html) - Build system reworked with Build Server Protocol, ELF linker improvements, incremental compilation on x86_64-linux
* :star: [Zig 0.16.0 Release Notes](https://ziglang.org/download/0.16.0/release-notes.html) - Major release with I/O as Interface, Juicy Main, and incremental compilation improvements
* :star: [Zig Community Forum](https://ziggit.dev/) - A discussion platform for Zig language design, development news, and technical questions.
* :star: [Zig Documentation](https://ziglang.org/documentation/master/) - The official and comprehensive documentation for understanding Zig’s features and syntax.
* :star: [Zig Proposals](https://github.com/ziglang/zig/issues?q=is%3Aissue++label%3Aproposal+) - A collection of Zig’s proposed RFCs (Request for Comments) for proposals.

## Compilation

* [Zig Compilation Guide](https://ziglang.org/learn/build-system/) - Zig official documentation. This guide provides detailed information on how to set up compilation with Zig. It includes basic steps, toolchain setup, and target options.

* **[Zig for Raspberry Pi](https://github.com/markfirmware/zig-bare-metal-raspberry-pi)** - A community-driven project that shows how to cross-compile Zig programs for the Raspberry Pi, with a setup for cross-compiling Zig on Linux.

* **[Zig Cross Compilation for macOS](https://github.com/shepherdjerred/macos-cross-compiler)** - This project allows you to cross-compile code on Linux that will be executed on macOS.

* **[Compile Cargo project with zig](https://github.com/rust-cross/cargo-zigbuild)** - It is a tool that facilitates building Rust projects with the Zig toolchain, enabling cross-compilation and optimizations that are typically more straightforward than using Rust's native toolchain alone.  

## FFI

* **[Using Zig with C: Interop Guide](https://ziglang.org/documentation/master/#C-interop)** - The official Zig documentation for C interop. Zig provides seamless integration with C, allowing you to call C functions directly and link against C libraries without needing additional tooling.

* **[Zig and Node.js: Writing Native Modules](https://github.com/staltz/zig-nodejs-example)** - A GitHub issue tracking the integration of Zig with Node.js for native modules. It discusses potential setups for creating fast, native Node.js modules using Zig.

* **[Cross-compiling Zig for Mobile Platforms (Android/iOS)](https://github.com/andrewrk/sdl-zig-demo)** - A tutorial by Andrew Kelley on cross-compiling Zig for Android, including setup instructions and guidance on building shared libraries. Though there isn't a direct iOS equivalent yet, the process can be adapted similarly.

* **[Zig and Dynamic Libraries: Working with .so and .dll](https://ziggit.dev/t/zig-to-zig-dynamic-libraries-modules/6775)** - A blog post that explores how to build dynamic libraries (.so and .dll) using Zig. This is particularly useful when you need to create shared libraries for FFI purposes.

* **[Integrating Zig with Rust for FFI](https://dev.to/mustafif/using-zig-in-rust-160p)** - A tutorial on how to create a Rust-Zig integration, using Zig’s FFI to enhance performance or utilize Zig’s unique features.

* **[@cImport() Is Gone in Zig 0.17](https://www.mtsoukalos.eu/2026/10/cimport-removed-in-zig-0.17/)** - `@cImport` was fully removed in Zig 0.17; this post walks through migrating to `zig translate-c` plus a regular `@import()` for C headers.

## CI / Testing

* **[Setting up Zig with GitHub Actions](https://github.com/marketplace/actions/setup-zig-compiler)** - A detailed guide on using GitHub Actions for Zig projects. It covers basic configurations for running tests and building Zig code on different platforms.

* **[Using Zig with Travis CI](https://codelv.com/blog/2020/4/testing-a-zig-project-with-travis-ci)** - While less common than GitHub Actions, some legacy projects still use Travis CI. Zig's documentation includes pointers on setting up Travis CI for Zig builds.

* **[Fuzz Testing in Zig](https://github.com/ziglang/zig/issues/20702)** - Official announcement detailing Zig's built-in support for fuzz testing introduced in Zig 0.14. It includes how to use the fuzz testing features and examples of detecting bugs in Zig applications.

* **[Test Coverage for Zig Projects](https://github.com/ziglang/zig/issues/5212)** - A GitHub issue discussing ideas and strategies for implementing test coverage in Zig. Though Zig doesn’t have built-in support for test coverage yet, there are community-driven approaches and tools you can try.

* **[Beautiful Commits and Code Formatting with zig fmt](https://lewisgaul.co.uk/blog/coding/2021/03/02/first-zig-contribution/)** - Zig comes with a built-in formatter, `zig fmt`, to ensure consistent code style. You can integrate this into your CI setup to enforce formatting rules automatically.

* **[Performance Testing in Zig](https://github.com/ziglang/gotta-go-fast)** - This project exists to track various benchmarks related to the Zig project regarding execution speed, memory usage, throughput, and other resource utilization statistics.

* **[Zig Test Documentation](https://ziglang.org/documentation/master/#Zig-Test)** - Zig’s documentation on writing and running tests. It provides an overview of Zig's testing features, including test declarations, assertions, and running tests as part of your CI pipeline.

## Debug / Profiling

* **[Zig Debugging with vscode](https://gist.github.com/floooh/31143278a0c0bae4f38b8722a8a98463)** - A gist about using vscode for debugging Zig programs.

* **[Zig on Compiler Explorer](https://godbolt.org/)** - Like Rust's Compiler Explorer, Zig is also supported on Compiler Explorer. You can use this to explore Zig code as assembly and view the generated machine code. Simply select Zig as the compiler on the site.

* **[Zig Performance Tracking](https://ziglang.org/perf/)** - This project exists to *track various benchmarks related to the Zig project* regarding execution speed, memory usage, throughput, and other resource.

## Are we ... yet?

* **[Are We IDE Yet? - Zig](https://ziglang.org/learn/tools/)** - An overview of current IDE support for Zig. It lists plugins and extensions for popular editors like VSCode, Sublime Text, and Vim, tracking the maturity of the Zig developer experience.

* **[Are We Game Yet? - Zig](https://github.com/zig-gamedev/zig-gamedev)** -  It explores libraries, game engines, and Zig's capabilities for game-related projects.

* **[Are We Async Yet? - Zig](https://ziglang.org/documentation/master/#Async)** - Zig's official documentation on asynchronous programming. Zig is still developing its async features, but this section provides an in-depth look at the current state and future goals for asynchronous execution.

* **[Awesome Zig](https://github.com/C-BJ/awesome-zig)** - A comprehensive list of curated resources for Zig, covering libraries, tools, tutorials, and more. It's similar to "Not-Yet-Awesome Rust," helping developers find or contribute to Zig projects.

* **[Zig GUI Libraries](https://github.com/capy-ui/capy)** - Capy is a **GUI library for Zig**. It is mainly intended for creating applications using native controls from the operating system. It has been made with the goal to empower standalone UI applications, integration in games or any other rendering process is a non-goal.

### Zig Comparison with Other Languages

| **Languages** | **Links** |
| --- | --- |
| **C** | <ul><li>[Meet Zig: The modern alternative to C](https://www.infoworld.com/article/2338081/meet-the-zig-programming-language.html#:~:text=Zig%20is%20strongly%20typed%20and,parameters%20(%20arg%3A%20anytype%20).) - infoWorld</li><li>[Zig is more pragmatic than C](https://andrewkelley.me/post/intro-to-zig.html) - Andrew Kelley</li><li>[Zig: Already More Knowable Than C](https://andrewkelley.me/post/zig-already-more-knowable-than-c.html) - Andrew Kelley</li><li>[A "BETTER C" BENCHMARK](https://zserge.com/posts/better-c-benchmark/) - Serge</li></ul> |
| **C++** | <ul><li>[Why Zig When There is Already C++, D, and Rust?](https://ziglang.org/learn/why_zig_rust_d_cpp/) - Zig Community</li><li>[Goodbye to the C++ Implementation of Zig](https://ziglang.org/news/goodbye-cpp/) - Zig Community</li><li>[Memory Safety in C++ vs Rust vs Zig](https://medium.com/@shyamsundarb/memory-safety-in-c-vs-rust-vs-zig-f78fa903f41e) - B Shyam Sundar</li><li>[Software Reliability C++ vs Zig](https://erik-engheim.medium.com/software-reliability-c-vs-zig-dbb2d0005b9c) - Erik Engheim</li></ul> |
| **Go** | <ul><li>[The Zig and Go Programming Showdown!](https://erikexplores.substack.com/p/the-zig-and-go-programming-showdown) - ERIK ENGHEIM</li><li>[Zig Makes Go Cross Compilation Just Work](https://dev.to/kristoff/zig-makes-go-cross-compilation-just-work-29ho) - Loris Cro</li></ul> |
| **Rust** | <ul><li>[How (memory) safe is zig?](https://www.scattered-thoughts.net/writing/how-safe-is-zig/) - Jamie Brandon</li><li>[Comparing Rust vs. Zig: Performance, safety, and more](https://blog.logrocket.com/comparing-rust-vs-zig-performance-safety-more/) - Eze Sunday</li><li>[Zero Cost Abstractions in C++20, Rust, & Zig](https://www.youtube.com/watch?v=43X9ia-qpds) - Context Free</li><li>[What Zig felt like, coming from Rust](https://besok.github.io/posts/what-zig-felt-like-coming-from-rust/) - besok, rewriting a JSONPath (RFC 9535) library in Zig</li></ul> |
| **Python** | <ul><li>[How to create Zig Binding for Python to create compiled and optimized libraries](https://z-uo.medium.com/zig-python-easy-optimized-f64341625d04) - Nicola Landro</li><li>[Speeding up Python with Zig](https://2022.pycon.de/program/DFWSQR/) - Adam Serafini</li></ul> |
| **JavaScript** | <ul><li>[Access the JS host environment from Zig compiled to WebAssembly.](https://github.com/mitchellh/zig-js) - mitchellh</li><li>[Zig vs JavaScript](https://www.brochweb.com/blog/post/zig-vs-javascript/) - Asher White</li></ul> |
| **Java** | <ul><li>[Zig structs vs Java classes](https://ziggit.dev/t/zig-structs-vs-java-classes/4637/2) - ziggit.dev</li></ul> |
| **Swift** | <ul><li>[zig-and-swiftui](https://mitchellh.com/writing/zig-and-swiftui) - mitchellh</li></ul> |
| **Haskell** | |
| **Ruby** | <ul><li>[Long story short: I build a Ruby extension with Zig](https://dev.to/katafrakt/long-story-short-i-build-a-ruby-extension-with-zig-cao) - Paweł Świątkowski</li></ul> |
| **Erlang** | <ul><li>[Build and Extend Erlang OTP with Zig](https://www.elixirconf.eu/talks/build-and-extend-erlang-otp-with-zig/) - Marcel Lanz</li></ul> |
| **Nim** | <ul></ul> |

## Applications / Libraries / Tools

See repos [nrdmn/awesome-zig](https://github.com/nrdmn/awesome-zig) & [zigcc/awesome-zig](https://github.com/zigcc/awesome-zig)

### Notable Recent Projects

* [arocc](https://github.com/Vexu/arocc) - A modern, fully featured C compiler written in Zig (1.8K stars)
* [architect](https://github.com/forketyfork/architect) - Flexible terminal grid for multi-agent AI workflows (Claude Code, Codex, Gemini) built with Zig
* [CascadeOS](https://github.com/CascadeOS/CascadeOS) - General purpose operating system targeting standard desktops and laptops (126 stars)
* [codedb](https://github.com/justrach/codedb) - Zig code intelligence server and MCP toolset for AI agents (1.4K stars)
* [Cubyz](https://github.com/PixelGuys/Cubyz) - Voxel sandbox game with a large render distance and procedurally generated content (3.6K stars)
* [dusty](https://github.com/lalinsky/dusty) - HTTP client/server library for Zig (120 stars)
* [dvui](https://github.com/david-vanderson/dvui) - Immediate Zig GUI for Apps and Games (1.6K stars)
* [emibios](https://github.com/coolbho3k/emibios) - GBA BIOS replacement written in Zig
* [fx](https://github.com/vercel-labs/fx) - Unix-style AI coding agent CLI written in Zig by Vercel Labs; 6MB single binary, embeddable via WASM/ACP (2.9K stars)
* [fizzy](https://github.com/fizzyedit/fizzy) - Pixel art editor made with Zig (renamed from pixi, 1.4K stars)
* [Flow](https://github.com/neurocyte/flow) - Flow Control: a programmer's text editor (2.1K stars)
* [Ghostty](https://github.com/ghostty-org/ghostty) - Fast, feature-rich, cross-platform terminal emulator with GPU acceleration and native UI. Built with Zig (58.6K stars)
* [http.zig](https://github.com/karlseguin/http.zig) - An HTTP/1.1 server for Zig (1.6K stars)
* [haunt](https://github.com/anomalyco/haunt) - Full-screen terminal home for programmable Lua widgets with OpenTUI rendering (34 stars)
* [huntclaw](https://github.com/NOOUBY-DEV/huntclaw) - Blazing-fast find-and-replace command-line tool
* [knots](https://github.com/knots-ui/knots) - High performance cross-platform immediate-mode GUI rendering library (37 stars)
* [lgtm](https://github.com/kunkka19xx/lgtm) - Terminal diff review TUI for agentic coding, vim keybindings, re-renders live as the agent works
* [libvaxis](https://github.com/rockorager/libvaxis) - A modern TUI library written in Zig (1.9K stars)
* [libxev](https://github.com/mitchellh/libxev) - Cross-platform, high-performance event loop for non-blocking IO, timers, events and more (3.5K stars)
* [Lightpanda](https://github.com/lightpanda-io/browser) - Zig-built headless browser optimized for AI automation and scraping (32.1K stars)
* [lsp-kit](https://github.com/zigtools/lsp-kit) - Building blocks to develop LSP implementations in Zig (renamed from zig-lsp-codegen, 167 stars)
* [Mach](https://github.com/hexops/mach) - Zig game engine and graphics toolkit (4.8K stars)
* [oksolc](https://github.com/okcontract/oksolc) - A Solidity compiler written in Zig (55 stars)
* [odiff](https://github.com/dmtrKovalenko/odiff) - A very fast SIMD-first image comparison library (3.1K stars)
* [poop](https://github.com/andrewrk/poop) - Performance Optimizer Observation Platform by Andrew Kelley (2K stars)
* [Regex.zig](https://github.com/quangdn42/regex.zig) - Native Zig regex engine in the RE2 family with guaranteed linear time matching
* [ringzero](https://github.com/immanuwell/ringzero) - 9M+ packets/sec L4 load balancer, XDP learning project (43 stars)
* [river](https://github.com/riverwm/river) - A non-monolithic Wayland compositor (4.2K stars)
* [rst](https://github.com/rauchg/rst) - Fast terminal reset for macOS and Linux (~2ms vs ~1s for `reset`), 162KB self-contained binary (72 stars)
* [sushi](https://github.com/beamivalice/sushi) - High quality quantized LLM inference engine for Apple Silicon with hybrid affine/exl3 (122 stars)
* [wterm](https://github.com/vercel-labs/wterm) - Zig + WASM-powered browser-native terminal emulator by Vercel Labs
* [Zeno](https://github.com/zeno-core/zeno) - High-performance embedded key-value storage engine with ART index (10M+ ops/sec)
* [ziex](https://github.com/ziex-dev/ziex) - Full-stack web framework with HTML syntax within Zig code (304 stars)
* [zig-lz4](https://github.com/jedisct1/zig-lz4) - LZ4 implementation in pure Zig
* [zig-regex](https://github.com/zig-utils/zig-regex) - Modern, performant regular expression library
* [ziglint](https://github.com/rockorager/ziglint) - Opinionated linting to keep your agent in check (53 stars)
* [zio](https://github.com/lalinsky/zio) - Async I/O framework for Zig with epoll/io-uring support (565 stars)
* [zls](https://github.com/zigtools/zls) - A language server for Zig with autocomplete, go-to-definition, and more (5K stars)
* [zml](https://github.com/orgs/zml/repositories) - Any model. Any hardware. Zero compromise. ML framework built with Zig (3.9K stars)
* [zmx](https://github.com/neurosnap/zmx) - Session persistence for terminal processes (1.9K stars)
* [zpdf](https://github.com/Lulzx/zpdf) - Zero-copy PDF text extraction library with SIMD acceleration (912 stars)
* [zeptun](https://github.com/Noisemux/zeptun) - High-performance tun2socks engine in Zig with TCP, UDP, ICMP, SOCKS5, io_uring, and C API (121 stars)
* [csvql](https://github.com/melihbirim/csvql) - CSV SQL query engine CLI aimed at AI agents
* [oxwm](https://github.com/tonybanters/oxwm) - A window manager written in Zig
* [Rex](https://mitchellh.com/writing/superlogical) - Superlogical's terminal multiplexer by Mitchell Hashimoto, public beta on macOS (Oct 2026)
* [TensorFold](https://github.com/ashhart/TensorFold) - Pure Zig LLM inference engine with Metal/CUDA/Vulkan backends (2.7K stars)
* [nanolight](https://github.com/justrach/nanolight) - macOS ⌘Space launcher built in Zig with nanoui (418 stars)
* [nanoattention](https://github.com/justrach/nanoattention) - Native Zig and Metal inference for Flint with checked execution contracts (328 stars)
* [larperCord](https://github.com/RshaCuDeVidro/larperCord) - Native Discord client (~100MB RAM) written in Zig with theme-driven UI (324 stars)
* [oi](https://github.com/egoist/oi) - Terminal coding agent written in Zig (179 stars)
* [tatami](https://github.com/gakonst/tatami) - Tiling window manager for macOS written from scratch in Zig (131 stars)
* [hyper9](https://github.com/progrium/hyper9) - Run isolated Plan 9 and Linux executables anywhere, fast (112 stars)
* [mote](https://github.com/ddalcu/mote) - Small Zig + Metal inference engine and terminal coding agent for Qwen4-35B-A3B on Apple Silicon (70 stars)
* [zwanzig](https://github.com/forketyfork/zwanzig) - Static analyzer and linter for Zig (27 stars)

## AI / Machine Learning

* :star: [llmlite](https://github.com/zouyee/llmlite) - Lightweight LLM inference library in pure Zig
* [zigformer](https://github.com/CogitatorTech/zigformer) - Educational transformer-based LLM in pure Zig
* [llm.zig](https://github.com/Saimirbaci/llm.zig) - LLM implementation in Zig
* [MLX.zig](https://github.com/jaco-bro/MLX.zig) - MLX (Apple Silicon ML framework) bindings for Zig - supports Phi-4, Llama 3.2, Whisper
* [mlx-serve](https://github.com/ddalcu/mlx-serve) - Native Zig LLM inference server for Apple Silicon; OpenAI/Anthropic/Ollama-compatible APIs, single binary, no Python
* [Implementing MNIST classifier from scratch in Zig](https://cernockyd.com/blog/implementing-mnist-classifier-from-scratch-in-zig) - Building a neural network from scratch in pure Zig

### AI Agents & Frameworks

* [NullClaw](https://github.com/nullclaw/nullclaw) - Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig. Full-stack AI agent framework, supports 20+ LLM providers (7.8K stars, 2026)
* [KrillClaw](https://github.com/krillclaw/KrillClaw) - World's smallest AI agent runtime (49KB/450KB binary). Written in Zig, zero dependencies. Runs on microcontrollers or cloud. Supports 20+ LLM providers (2026)
* [zig-ai](https://github.com/FOLLGAD/zig-ai) - Simple OpenAI API client for Zig with streaming support
* [zai](https://github.com/allisoneer/zai) - Multi-provider AI library for Zig (OpenAI-compatible, Amazon Bedrock, Anthropic)
* [ZigNet](https://github.com/fulgidus/zignet) - MCP server for Zig with AI-powered code analysis, validation, and documentation (fine-tuned LLM)
* [x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) - Pure Zig x64dbg MCP plugin exposing 84 debugging tools so AI assistants can do automated reverse engineering (2K stars)
* [chock](https://github.com/LilithSemi/chock) - Sandbox-first AI coding harness (Linux namespaces/Landlock + macOS Seatbelt), built with Zig 0.16

### Deep Learning & Inference

* [TensorFold](https://github.com/ashhart/TensorFold) - Pure Zig LLM inference engine with Metal/CUDA/Vulkan backends and zero Python dependencies (2.7K stars)
* [nanoattention](https://github.com/justrach/nanoattention) - Native Zig and Metal inference for Flint with checked execution contracts (328 stars)
* [mote](https://github.com/ddalcu/mote) - Small Zig + Metal inference engine and terminal coding agent for Qwen4-35B-A3B on Apple Silicon (70 stars)
* [zigrad](https://github.com/Marco-Christiani/zigrad) - Deep learning framework with autograd engine. 2.5x+ speedup over PyTorch on Apple Silicon. Active development (192 stars)
* [zigTensor](https://github.com/cryptodeal/zigTensor) - Fast, flexible machine learning library in pure Zig (inspired by Flashlight)
* [zig-ml](https://github.com/ApoorvaJ/zig-ml) - Large Language Model inference written in Zig (llama2.c port)
* [llama2.zig](https://github.com/cgbur/llama2.zig) - Inference Llama 2 in one file of pure Zig with SIMD optimization (211 stars, archived)

## Language stuff

### Closures

* [Zig Anonymous Functions and Closures: An In-Depth Analysis](https://gencmurat.com/en/posts/zig-anonymus-functions-and-closures/)

### Documentation

* :star: [Writing Documentation for Zig Projects](https://ziglang.org/documentation/master/#Comments) - Zig Community  
* [Generating documentation from zig build](https://sudw1n.gitlab.io/posts/zig-build-docs/) - sudw1n  
* [Using Zig's Built-in Documentation Generator](https://github.com/ziglang/docgen) - docgen

### Enums

* :star: [The Power of Zig Enums](https://ziglang.org/documentation/master/#enum) - ziglang.org
* [Extending an Enum in Zig](https://kihlander.net/post/extending-an-enum-in-zig/) -  Fredrik Kihlander  

### Errors

* :star: [Ziglang Document:Errors](https://ziglang.org/documentation/master/#Errors) ziglang.org
* [Error Handling in Zig](https://zig.guide/language-basics/errors/) - zig.guide
* [Support error sets in switch cases](https://github.com/ziglang/zig/issues/2473) -  [hryx](https://github.com/hryx)
* [Return Values and Error Unions in Zig](https://gencmurat.com/en/posts/advanced-guide-to-return-values-and-error-unions-in-zig/) - gencmurat  
* [Errors and Zig](https://notes.eatonphil.com/errors-and-zig.html) -  [Phil Eaton](https://eatonphil.com/)
* [Minimal Viable Zig Error Contexts](https://matklad.github.io/2026/05/03/zig-error-context.html) - matklad's pattern for attaching diagnostic context to Zig errors without a heavy error type

### Iterators

* :star:[proposal: Streamline loops, and enhance iteration](https://github.com/ziglang/zig/issues/3110) - [Tetralux](https://github.com/Tetralux)
* :star:[Proposal: Generator / Iterator Syntactic Sugar](https://github.com/ziglang/zig/issues/5331) -  [kayomn](https://github.com/kayomn)
* [How Zig Handles Iteration](https://zig.guide/standard-library/iterators/) - zig.guide
* [Zig's Curious Multi-Sequence For Loops](https://kristoff.it/blog/zig-multi-sequence-for-loops/) - Loris Cro  

### Memory

* :star:[Memory Management in Zig](https://ziglang.org/documentation/master/#Memory) - ziglang documentation
* [Memory Management With Zig](https://www.nmichaels.org/musings/zig/memory/) - Nathan
* [How (memory) safe is zig?](https://www.scattered-thoughts.net/writing/how-safe-is-zig/) - [Jamie Brandon](https://github.com/jamii/)
* [What's a Memory Allocator Anyway?](https://www.youtube.com/watch?v=vHWiDx_l4V0) -  Benjamin Feng

#### Comptime

* :star: [Zig Programming Language Blurs the Line Between Compile-Time and Run-Time](https://andrewkelley.me/post/zig-programming-language-blurs-line-compile-time-run-time.html) - Andrew Kelley
* :star: [Conditionally Disabling Code with Comptime in Zig](https://mitchellh.com/writing/zig-comptime-conditional-disable) - [Mitchell Hashimoto](https://mitchellh.com/)
* :star: [Tagged Union Subsets with Comptime in Zig](https://mitchellh.com/writing/zig-comptime-tagged-union-subset) - [Mitchell Hashimoto](https://mitchellh.com/)
* [What is `comptime`?](https://kristoff.it/blog/what-is-zig-comptime/) - [Loris Cro](https://kristoff.it/)

* [Exploring Compile-Time Interfaces in Zig](https://medium.com/@jerrythomas_in/exploring-compile-time-interfaces-in-zig-5c1a1a9e59fd) - [Jerry Thomas](https://medium.com/@jerrythomas)
* [Zig's Comptime is Bonkers Good](https://www.scottredig.com/blog/bonkers_comptime/) - Scott Redig

### Strings

* [Proposal: Add String to the type system](https://github.com/ziglang/zig/issues/7734) - [mlarouche](https://github.com/mlarouche)
* [Using Zig to Call C Code: Strings](https://mtlynch.io/notes/zig-strings-call-c-code/) -  [Michael Lynch](https://mtlynch.io/)
* [Zig / Strings in 5 minutes](https://www.huy.rocks/everyday/01-04-2022-zig-strings-in-5-minutes) - [Huy](https://www.huy.rocks/)
* [Pointers in Zig](https://www.nmichaels.org/zig/pointers.html) -  [Nathan](https://www.nmichaels.org/)

### Syntax Extensions

* [Zig Metaprogramming](https://ikrima.dev/dev-notes/zig/zig-metaprogramming/) - ikrima
* [Supercharging Python Performance with Zig: Building Python Packages and Benchmarking for Speed](https://www.linkedin.com/pulse/supercharging-python-performance-zig-building-packages-bassem-aziz-glmlc/) - Bassem Aziz
* [zig-trait](https://github.com/passchaos/zigraft) - Library to emulate Rust's trait in Zig with associated types, default implementations, and inheritance

### Optional

* [What's up with Zig's Optionals?](https://www.reddit.com/r/ProgrammingLanguages/comments/1bn2i58/whats_up_with_zigs_optionals/) - Reddit
* [Proposal: Optional argument names in function calls](https://github.com/ziglang/zig/issues/982)
* [Ziglang Document:Optionals](https://ziglang.org/documentation/master/#Optionals)

## Playground

* [Zig Playground](https://zig-play.dev/)
* [alternative](https://godbolt.org/)

## Locale links

## Weekly Zig Startup Jobs

Verified open startup roles involving Zig for **2026-W50**. Availability and location requirements can change; confirm the details at the linked source. This list is reviewed weekly, and closed roles are removed.

| Startup | Zig-related role | Work model | Location | Link / X | Verified |
| --- | --- | --- | --- | --- | --- |
| Blacksmith | Senior Systems Engineer (Zig is one of several accepted systems languages) | Onsite | New York City, 5 days/week | [Official posting](https://jobs.ashbyhq.com/Blacksmith/7f13567d-a9ab-4231-b439-99b84584257f) | 2026-12-13 |
| Lightpanda | Senior Software Engineer - System Programming (Zig/C++) | Remote | Paris or EU (Remote) | [Official posting](https://lightpanda.io/jobs/senior-software-engineer_system-programming) | 2026-12-13 |
| MatX | Software Engineer - Kernels (Zig is one of several accepted languages; the primary stack is Rust) | Hybrid | Mountain View, CA, 3 days/week | [Official posting](https://jobs.ashbyhq.com/matx/8b70cc48-860a-45e9-9683-513a17e6f3d9) | 2026-12-13 |
| Syndica | Senior Software Engineer (Zig/Rust) | Remote | Not specified | [Official posting](https://jobs.ashbyhq.com/syndica/15ab4e32-0f32-41a0-b8b0-16b6518158e9) | 2026-12-13 |

## Connection

Are you searching for a Ziguanas ? [Ziglang.org](https://github.com/zig-community/user-map)

Do you want to ask a question? [Zig Users Forum](https://ziggit.dev/), [Reddit](https://www.reddit.com/r/Zig/)

Do you want to meet them IRL? [Community](https://github.com/ziglang/zig/wiki/Community)

Go to Ziguanas events? [Zig SHOWTIME](https://zig.show/)

Are you looking for a job? [Zig Jobs on Indeed](https://www.indeed.com/q-zig-programming-jobs.html)

Are you fast, simple, and focused? [Find something Ziggy to work on!](https://github.com/ziglang/zig/issues)

Do you want to stay up to date? [The official blog](https://ziglang.org/news/), [Zig NEWS](https://zig.news/), [The official reddit](https://www.reddit.com/r/Zig/)

Do you want to find out why some historical decisions took place? [Zig GitHub Discussions](https://github.com/ziglang/zig/wiki/FAQ)

### Fearless Zig Bloggers

* [Andrew Kelley](https://github.com/andrewrk) - [blog](https://andrewkelley.me/)
* [Jonathan Marler](https://github.com/marler8997)
* [Hejsil](https://github.com/Hejsil)
* [Hexops](https://github.com/hexops) - [blog](https://hexops.com/)
* [Karl Seguin](https://www.github.com/karlseguin)* [Loris Cro](https://github.com/kristoff-it) - [blog](https://kristoff.it/)
* [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle)
* [Validark](https://github.com/Validark)
* [Mitchell Hashimoto](https://github.com/mitchellh) - [blog](https://mitchellh.com/)

## Tutorials & Workshop Materials

These are slides and materials from brick-and-mortar workshops about Zig.
While they're unlikely to help a student learning independently, they may be
of interest if you're running a workshop on Zig.

* Loris Cro's [Ziglings](https://github.com/ratfactor/ziglings), a series of small exercises introducing Zig syntax and concepts interactively.  
* [Zig SHOWTIME Videos](https://zig.show/) featuring tutorials and real-world examples from the Zig community.  
* sleibrock' [Zig and WebAssembly Tutorial](https://dev.to/sleibrock/webassembly-with-zig-part-1-4onm) covering Zig's use in modern WebAssembly projects.  
* [Zig Advent Calendar](https://effectivetypescript.com/2024/07/17/advent2023-zig/) offering a curated set of beginner to advanced Zig tutorials and exercises.  
* orhun's [Zig Bits](https://blog.orhun.dev/zig-bits-01/) focusing on practical library implementation in Zig.  
* [A half-hour to learn Zig](https://gist.github.com/ityonemo/769532c2017ed9143f3571e5ac104e50) this is inspired by [a-half-hour-to-learn-rust](https://fasterthanli.me/blog/2020/a-half-hour-to-learn-rust/)
* [A Unix Shell in Zig](https://ratfactor.com/zig/forking-is-cool) exploration combining Zig with scripting tools.
* [8 Best Zig Courses for 2026](https://www.classcentral.com/report/best-zig-courses/) - Class Central's curated guide to Zig learning resources, current as of mid-2026 with the compiler version each course targets.
