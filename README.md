# embedded-swift-builds

Builds parts of Embedded Swift that Swift doesn't publish for Godot's platforms.

Most of the code here was written by an LLM.

## What it builds

- Embedded `_Concurrency` for Godot's web export, against the Emscripten version a Godot release's web templates are built with.
  - Swift 6.4.0: for `wasm32-unknown-none-wasm`. The Swift half is built for bare wasm and the C++ half against Emscripten's headers, by the recipe in `swift/6.4.0/`. Swift's own build has no step for this. The source is Swift's as tagged plus one patch, `swift/6.4.0/Deque-embedded-capacity.patch`: Concurrency's deque, which `AsyncStream` buffers in, uses the capacity it asked for in Embedded, as Swift does on OpenBSD. In Swift 6.4.0, `ManagedBuffer.capacity` asks the allocator for the block's size, and on bare wasm the standard library's shim answers 0, so the capacity comes out negative and the deque reads and writes outside its buffer. Swift 6.5 returns the requested count instead (swiftlang/swift#94297).
  - Swift 6.5 development snapshots (branch `swift-6.5`, recipe `swift/6.5-dev/`, esg#478): for `wasm32-unknown-none-wasm`, from the snapshot's tag with no patches. It follows 6.5's Concurrency CMake for an Embedded triple without an OS as if its `-none-wasm` skip weren't there: `PlatformExecutorNone.swift`, so the host supplies the executor through the `_swift_concurrency_*` hooks (`SwiftPlatform/Concurrency.h`); the embedded platform layer; the `embedded` threading package. CMake's wasm32 branch (`ExecutorImpl.swift`, `PlatformExecutorCooperative.swift`, `ExecutorImpl.cpp`) is for WASI and Emscripten and doesn't compile for `none`: it needs `MainActor`, which Embedded has only where there's an OS. The C++ half builds with `-mtail-call`, as games do, since from 6.5 Swift's async calling convention on wasm depends on tail calls. Tried with the 2026-11-29 main snapshot (6.5-dev) and Godot 4.8's Emscripten 6.0.12: esg's contract suite passes on the web.
  - Swift 6.5: for `wasm32-unknown-emscripten`, with Swift's own build steps. Not here yet.
- The Embedded platform layer for the web, from Swift 6.5 (`swift/6.5-dev/`): `libswiftEmbeddedPlatformPOSIX.a` and `libswiftEmbeddedPlatformSingleThreaded.a`, built from Swift's source with `-fPIC`. The toolchain ships them for `wasm32-unknown-none-wasm` without it, for static programs, and a Godot web side module is position independent.

## Inputs

- A Godot version. Its file in `godot/` names the Emscripten version its web templates are built with: `godot/4.7.mk` says 4.0.20 and `godot/4.8.mk` says 6.0.12. A new Godot version gets a file once esg has certified it.
- A Swift release. Its folder in `swift/` holds the recipe. The build reads Swift's source from a checkout holding the release's tag, and compiles with the `swiftc` on PATH, which must be that release. A development snapshot names its tag with `TAG=`.

## Output

One folder for each pair of Swift release and Emscripten version, such as `out/swift6.4.0-emscripten6.0.12/`. A build from a development snapshot carries the snapshot's date, as in `out/swift6.5-dev-2026-11-29-a-emscripten6.0.12/`, since a module loads only in the compiler that built it:

- `wasm32-unknown-none-wasm/`: `_Concurrency.swiftmodule` and `libswift_Concurrency.a`, laid out as in an esg pack's folder for that target. From 6.5 also the platform layer's two archives.
- `LICENSE.txt`: Swift's license.
- `BUILD.txt`: this repo's commit, the Swift tag, the Godot and Emscripten versions, and the compiler.

The GitHub workflow builds the folder on every push to main and keeps it as the run's artifact. Run by hand with `release` ticked, it publishes the folder as a release named for the pair. For a development snapshot, run it by hand with the `-dev` Swift folder and the snapshot's tag (`swift=6.5-dev`, `tag=swift-DEVELOPMENT-SNAPSHOT-2026-11-29-a`): it takes swift.org's snapshot toolchain and Swift's source at that tag. Publishing stops if the pair already has a release.

## Steps

- `make emsdk GODOT=<version>` installs that Godot's Emscripten into `~/emsdk/<emscripten version>` on this machine. Nothing is added to PATH or to a shell profile.
- `make concurrency GODOT=<version> SWIFT=<version> SWIFT_SOURCE=<Swift checkout> [TAG=<snapshot tag>]` builds `_Concurrency` into `out/`, after installing the Emscripten it needs. The work files go in `~/.embedded-swift-builds/`.
- `make pair GODOT=<version> SWIFT=<version>` prints the pair's name.
