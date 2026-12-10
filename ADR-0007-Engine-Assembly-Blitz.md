# ADR-0007: Use Blitz as the engine assembly for the headless MVP

- **Status:** proposed
- **Date:** 2026-12-10
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[ADR-0004](ADR-0004-Engine-Built-From-Servo-Components) makes Servo a source of parts for the engine. The parts are Stylo for style, `html5ever` for HTML, Taffy for layout and Parley for text. These parts do not make an engine alone. A DOM must connect them, and code must give the DOM to Stylo, the style results to Taffy, and the layout to a painter.

The headless MVP ([Plan-Headless-MVP](Plan-Headless-MVP)) needs this connection code. Which code do we use: Blitz, which connects these parts already, or an assembly of our own from the Servo crates?

## Decision Drivers

* The pure-Rust rule of [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register). No native code in the shipped graph.
* A static build for `x86_64-unknown-linux-musl`, with no GPU ([ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform)).
* The time to a working headless MVP.
* A DOM that the JavaScript bindings can change (task M0.6).
* Control of all network requests by the browser (privacy rule of AGENTS.md).
* The risk of a dependency that is not stable.
* The license: MIT OR Apache-2.0 for our code, and licenses that `deny.toml` allows for dependencies.

## Considered Options

* Blitz 0.3 (`blitz-dom`, `blitz-html`, `blitz-paint`, `blitz-traits`), with `system-fonts` and `accessibility` off
* An assembly of our own from the Servo crates (`stylo`, `html5ever`, `taffy`, `parley`)
* The full Servo engine (`libservo`)

## Decision Outcome

Chosen option: "Blitz 0.3, with `system-fonts` and `accessibility` off", because it is the only option that meets the pure-Rust rule and gives a working engine in the MVP time. Spike M0.2 ([Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers)) shows that it builds for static musl with no native code and paints a test page correctly.

`echeeweb-engine` wraps Blitz. No other crate of ECHeeweb uses the Blitz types directly. Thus a change to an assembly of our own stays possible.

### Consequences

* Good, because the MVP starts from a working DOM, style, layout and paint pipeline of approximately 34 000 lines.
* Good, because Blitz uses the same Stylo, Taffy and Parley versions as Servo `main`. Fixes from Servo come through the shared crates.
* Good, because `DocumentMutator` and `query_selector` give the operations that the JavaScript bindings need.
* Good, because the `NetProvider` trait lets `echeeweb-net` do all fetches. Blitz makes no network request itself.
* Bad, because Blitz 0.3 is a beta release. The API can change between releases. We lock the exact version, and each update needs a review.
* Bad, because the features `system-fonts` and `accessibility` stay off. The browser must load its own fonts (task M0.3). Accessibility needs a new decision before the desktop browser.
* Bad, because the project depends on the plans of the Blitz maintainers (DioxusLabs). Their aims are not the same as ours.
* Neutral, because Blitz does not have JavaScript. ECHeeweb adds JavaScript through the `JsEngine` trait in all options except `libservo`.

### Confirmation

* `cargo xtask native-check` passes on all eight targets with `blitz-dom` in the shipped graph.
* Task M1.1 adds a check that fails if `yeslogic-fontconfig-sys` is in the shipped graph.
* `Cargo.toml` pins each Blitz crate with `=`. Renovate does not merge a Blitz update without a review.
* A review of each pull request makes sure that only `echeeweb-engine` uses the Blitz types.
* The M1 exit test renders the test pages of the plan to PNG on HATOS.

## Pros and Cons of the Options

### Blitz 0.3, with `system-fonts` and `accessibility` off

Blitz is a web engine from DioxusLabs. It uses Stylo, `html5ever`, Taffy and Parley, and it paints through `anyrender`. License: MIT OR Apache-2.0.

* Good, because it has no native code with the two features off (spike M0.2).
* Good, because it builds for static musl. The stripped test binary is 21 MB.
* Good, because the spike page takes 36 ms from parse to paint on an Ivy Bridge CPU.
* Good, because it has a mutation API and selector queries for the bindings.
* Good, because the network trait gives the browser control of each request.
* Bad, because 0.3 is a beta. The stable 0.2.4 uses Stylo 0.8, which cannot go in one build with Stylo 0.25.
* Bad, because it has no JavaScript, no event loop for scripts and no history. ECHeeweb must write these parts.

### An assembly of our own from the Servo crates

Write a DOM, the Stylo `TElement` and `TNode` traits, the Taffy tree, the text layout and a painter ourselves.

* Good, because we control all code and its plans.
* Good, because spike M0.1 shows that the parts build for static musl with no native code.
* Bad, because it writes again most of the work that Blitz has done. The effort is many months.
* Bad, because the Stylo traits are large, and they have little documentation outside Servo.
* Bad, because the MVP would not start before this work is complete.

### The full Servo engine (`libservo`)

Embed Servo as a library.

* Good, because Servo has the most complete web platform support of the three options.
* Good, because Servo has SpiderMonkey, WebDriver and many DOM APIs.
* Bad, because Servo uses SpiderMonkey, `mozjs` and other native code. [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components) accepts SpiderMonkey only as a tracked exception, and the MVP uses Boa (task M0.6).
* Bad, because Servo paints through WebRender, which uses OpenGL. A CPU path needs a software OpenGL, and that is native code.
* Bad, because the build is very large, and it is not tested for static musl.

## More Information

* Spike results: [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers) and [Research-Spike-M0-1-Engine-Parts-On-Musl](Research-Spike-M0-1-Engine-Parts-On-Musl).
* Plan: [Plan-Headless-MVP](Plan-Headless-MVP), task M0.2. The exit of M0 needs this ADR with the status `accepted`.
* Related: [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu), [PRD-0001](PRD-0001-ECHeeweb-Browser), [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options).
* Blitz source: <https://github.com/dioxuslabs/blitz>.
* Look at this decision again when Blitz makes a stable 0.3 release, or if the Blitz project stops.
