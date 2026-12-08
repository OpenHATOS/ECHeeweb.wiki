# ADR-0004: Build the engine from Servo components

- **Status:** accepted
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

ECHeeweb needs a web rendering engine. A full engine is a large project. Servo is a Rust browser engine with many parts that are reusable on their own. Servo also contains native parts, such as SpiderMonkey and several C libraries. The project must decide which parts to use, and how to handle the native parts under the pure-Rust policy of [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register).

## Decision Drivers

* The engine must follow the pure-Rust policy
* Reuse of mature parts is cheaper than writing them
* Native parts must be listed and tracked
* The engine must run on the CPU, for HATOS

## Considered Options

* Option 1: Use Servo as a whole engine
* Option 2: Use Servo components and other Rust crates. Track SpiderMonkey and GStreamer as exceptions, and replace the other native parts
* Option 3: Write an engine from scratch, with no Servo parts
* Option 4: Embed an existing engine, such as Chromium, WebKit or Gecko

## Decision Outcome

Chosen option: "Option 2", because it reuses the Rust parts of Servo and keeps the native parts that have no usable Rust replacement under tracked exceptions. The rest of the native parts of Servo are replaced with pure-Rust crates.

The decisions are:

* Servo is a source of parts. Examples are html5ever, Stylo and other Servo crates. ECHeeweb does not use Servo as a whole engine.
* SpiderMonkey (through `mozjs`) is a tracked exception: [issue #2](https://github.com/OpenHATOS/ECHeeweb/issues/2).
* GStreamer is a tracked exception for media on non-HATOS platforms: [issue #3](https://github.com/OpenHATOS/ECHeeweb/issues/3).
* HarfBuzz, FreeType, fontconfig, OTS, ANGLE, aws-lc or ring, SQLite, zstd and jemalloc are not accepted. Pure-Rust alternatives are used, for example harfrust, skrifa or fontique, the RustCrypto rustls provider, and ruzstd.
* The graphics stack, wgpu and the OS graphics bindings, is accepted as `platform-api`.
* WebRender, which uses OpenGL, is not used.

The choice of the CPU renderer, vello_cpu or tiny-skia, is open. The research page gives the facts for that choice.

### Consequences

* Good, because the engine reuses mature Rust code.
* Good, because each native part is listed, with its reason and its replacement.
* Good, because the engine runs on the CPU, which HATOS needs.
* Bad, because the engine depends on the Servo crates, which change often.
* Bad, because SpiderMonkey and GStreamer add native build work on each platform.

### Confirmation

Each native part is listed in `native-exceptions.toml`, and CI runs `cargo xtask native-check`. Each new engine dependency goes through a review against this ADR.

## Pros and Cons of the Options

### Option 1: Servo as a whole engine

* Good, because the engine is complete, and it exists.
* Bad, because it contains many native parts that the policy does not accept.
* Bad, because it does not fit the HATOS platform without changes.

### Option 2: Servo components and other Rust crates

* Good, because the Rust parts are reused, and the native parts are tracked.
* Good, because the replacement of each native part is a separate, small task.
* Bad, because the assembly of the engine is a large task.

### Option 3: Engine from scratch

* Good, because the design has no inherited constraints.
* Bad, because it takes far more time than the other options.

### Option 4: Embed an existing engine

* Good, because web compatibility is high.
* Bad, because the engine is written mostly in C and C++.
* Bad, because the project would be a fork or an embedding, which is a non-goal in [PRD-0001](PRD-0001-ECHeeweb-Browser).

## More Information

* The facts for each native part are in [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options).
* The JavaScript engine sits behind a trait. See [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform).
* Related: [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0005](ADR-0005-GUI-Framework-Iced), [PRD-0001](PRD-0001-ECHeeweb-Browser).
