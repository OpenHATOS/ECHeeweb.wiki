# ADR-0009: Use Boa as the JavaScript engine of the headless MVP

- **Status:** superseded by [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes)
- **Date:** 2026-12-10
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform) puts the JavaScript engine behind a trait. It makes SpiderMonkey the default on all platforms, and Boa the pure-Rust build option. SpiderMonkey is C++ code, and it is a tracked exception in [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components) ([issue #2](https://github.com/OpenHATOS/ECHeeweb/issues/2)).

The headless MVP ([Plan-Headless-MVP](Plan-Headless-MVP)) must build as one static binary for `x86_64-unknown-linux-musl`, with no GPU. It uses Blitz as the engine assembly ([ADR-0007](ADR-0007-Engine-Assembly-Blitz)). Which JavaScript engine does the MVP use?

## Decision Drivers

* A static build for `x86_64-unknown-linux-musl` on HATOS.
* The pure-Rust rule of [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register). Each native exception adds build work and risk.
* The time to a working MVP: script execution, DOM bindings and `script.evaluate` for WebDriver BiDi.
* Compatibility with the pages that the automation users load.
* Speed of the JavaScript code.
* A clean change to SpiderMonkey later, through the `JsEngine` trait.

## Considered Options

* Boa 0.22, the pure-Rust option of ADR-0006
* SpiderMonkey through `mozjs`, the default of ADR-0006
* QuickJS through `rquickjs`

## Decision Outcome

Chosen option: "Boa 0.22", because it is the only option that is pure Rust and builds into the static musl binary with Blitz. Spike M0.6 ([Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings)) shows bindings for `document.querySelector` and `Element.textContent` that change a Blitz DOM, and the painted page shows the change.

This decision changes the default of ADR-0006 for the headless MVP only. SpiderMonkey stays the default of ADR-0006 for the desktop browser. A later ADR decides when SpiderMonkey comes in as a second `JsEngine` backend.

### Consequences

* Good, because the MVP has no native code. The release binary is one static file.
* Good, because the bindings are Rust functions in a crate that keeps `#![forbid(unsafe_code)]`.
* Good, because each browsing context has its own `Context`, and a fault in a script stays in that context.
* Bad, because Boa is slow. In the spike, `fib(25)` takes 129 ms. Pages with much JavaScript can be slow or can time out. Task M2.7 measures this.
* Bad, because Boa 0.22 pins the ICU4X crates with `~2.3`, and Parley 0.14 needs ICU4X `^2.4`. The two cannot go in one build without a change. The spike uses a local copy of `boa_engine` and `boa_parser` with the pins changed to `^2.3`. Before task M2.1, the change must come from Boa upstream (see Confirmation).
* Bad, because Boa does not support all of ECMAScript. Some pages will fail.
* Neutral, because Boa adds approximately 11 MB to the stripped binary.

### Confirmation

* An issue or a pull request to Boa asks for the ICU4X `^2.x` requirement. Task M2.1 does not start with a `[patch]` entry in `Cargo.toml` of the code repository. If upstream does not change the pin, write a new ADR.
* `cargo xtask native-check` passes with `boa_engine` in the shipped graph.
* Only `echeeweb-js` uses the Boa types. A review of each pull request makes sure of this.
* Task M2.7 records the pass rate of a WPT subset. M5 measures the time of a set of real pages.

## Pros and Cons of the Options

### Boa 0.22

A JavaScript engine in Rust. License: MIT OR Unlicense.

* Good, because it is pure Rust, and it builds for static musl.
* Good, because the native function and object API is simple. The spike bindings are approximately 100 lines.
* Good, because the README says that it supports more than 90% of the latest ECMAScript specification.
* Bad, because it is an interpreter with no JIT, and it is slow.
* Bad, because the API is not stable before version 1.0.
* Bad, because the ICU4X pins of 0.22 conflict with Parley 0.14.

### SpiderMonkey through `mozjs`

The JavaScript engine of Firefox and Servo. License: MPL-2.0.

* Good, because it is fast, and it has full ECMAScript support.
* Good, because Servo has DOM bindings for it.
* Bad, because it is C++ code. It needs a native exception, a C++ tool chain and a long build.
* Bad, because we have no evidence that `mozjs` builds for static musl. This needs more spike work.
* Bad, because the Servo bindings use the Servo DOM, not the Blitz DOM. They do not move to Blitz without a large change.

### QuickJS through `rquickjs`

A small JavaScript engine in C.

* Good, because it is small, and it is faster than Boa.
* Good, because it builds with a C compiler only, also for musl.
* Bad, because it is C code. It needs a native exception, and ADR-0006 does not list it.
* Bad, because the project would then have two native JavaScript engines in its plans.

## More Information

* Spike results: [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings).
* Plan: [Plan-Headless-MVP](Plan-Headless-MVP), task M0.6. The exit of M0 needs this ADR with the status `accepted`. RFC-0002 (task M2.6) gives the full design of the DOM bindings.
* Related: [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options).
* Boa source: <https://github.com/boa-dev/boa>.
* Look at this decision again after task M2.7, or when SpiderMonkey has a static musl build.
* Upstream did not change the ICU4X pins before M2.1. [ADR-0010](ADR-0010-Vendored-Crates-With-Changes) vendors `boa_engine` and `boa_parser` as `echeeweb-boa_engine` and `echeeweb-boa_parser`, as the Confirmation of this ADR asks.
* [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes) supersedes this ADR. It uses Boa in the window and in the headless mode. [ADR-0011](ADR-0011-Maintained-Boa-Forks) gives the names of the Boa forks.
