# ADR-0012: Use Boa in the window and in the headless mode

- **Status:** accepted
- **Date:** 2026-12-11
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[ADR-0009](ADR-0009-Boa-For-The-Headless-MVP) selects Boa for the headless MVP only. SpiderMonkey stays the desktop default of [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform).

[Plan-Integrated-MVP](Plan-Integrated-MVP) changes the scope. One release gives a window for the workstation and a headless CLI. The two modes use the same page engine. Thus the two modes must use the same JavaScript engine, or the engine must have two script backends from the start.

The window also needs keyboard input from the desktop. On Linux, `winit` loads `libxkbcommon` at run time for keyboard layouts and compose keys. This library is not a `platform-api` entry of [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register).

Which JavaScript engine do the two modes use, and what does the release do with the native dependency of the window?

## Decision Drivers

* The window and the CLI must show the same result for the same page.
* The headless build must stay one static binary for `x86_64-unknown-linux-musl`, with no display libraries.
* The pure-Rust rule of ADR-0002. Each native exception needs a register entry and an issue.
* The time to a working preview.
* A later change to SpiderMonkey must stay possible through the `echeeweb-js` boundary.

## Considered Options

* Boa in the two modes, with a native exception for `libxkbcommon` in the window build only
* Boa in the headless mode, SpiderMonkey in the window
* Boa in the two modes, with no keyboard layout support in the window

## Decision Outcome

Chosen option: "Boa in the two modes, with a native exception for `libxkbcommon` in the window build only", because it gives one page engine and one script engine for the two modes, and it keeps the headless build free of native code.

The details:

- The window and the headless CLI use the Boa forks of [ADR-0011](ADR-0011-Maintained-Boa-Forks) through `echeeweb-js`.
- Page scripts are off by default in the two modes. The flag `--javascript` turns them on for one start of the binary. The BiDi server turns them on for its session. The MCP server turns them on only with `--mcp-allow-script`.
- The `echeeweb` crate has the default feature `gui`. The window build uses it. The command `cargo build -p echeeweb --no-default-features --target x86_64-unknown-linux-musl` makes the headless build with no `iced` and no `winit`.
- The register entry `NX-0010` (`xkbcommon-dl`, kind `system-lib`) records `libxkbcommon` for the window build on Linux. [Issue #72](https://github.com/OpenHATOS/ECHeeweb/issues/72) tracks a pure-Rust replacement, for example `kbvm` or `xkbcommon-rs`.
- The window build also adds `platform-api` entries for the Wayland and X11 loaders (`NX-0002`, `NX-0003`, `NX-0005`, `NX-0006`) and for macOS (`NX-0008`, `NX-0009`).
- SpiderMonkey is deferred for the two modes. A subsequent ADR decides when it comes in as a second backend.

### Consequences

* Good, because the two modes use the same script code. Thus a page gives the same DOM in the window and in a screenshot.
* Good, because the headless build has no native exception. CI builds it for static musl.
* Good, because one set of DOM bindings and one compatibility plan ([Plan-Boacam](Plan-Boacam)) apply to the two modes.
* Bad, because Boa is slow. Pages with much JavaScript are slow in the window also.
* Bad, because the window build on Linux needs `libxkbcommon` on the host, until issue #72 has a pure-Rust replacement.
* Bad, because the window build and the headless build are two binaries. A release must test and publish the two.
* Neutral, because ADR-0006 continues to name SpiderMonkey as the desktop default. This ADR changes that default for the preview releases only.

### Confirmation

* CI builds `echeeweb` with `--no-default-features` for `x86_64-unknown-linux-musl`. `cargo xtask native-check` passes for that graph with no `system-lib` entry.
* `cargo xtask native-check` passes for the window graph with the entries above.
* Only `echeeweb-js` and tooling use the Boa types. The crate rules check of `xtask` makes sure of this.
* Open work: add a test that loads the same local fixture in the two modes and compares the content pixels. At this time, the preview does not have this test.
* Look at this decision again when issue #72 closes, or when SpiderMonkey has a static musl build.

## Pros and Cons of the Options

### Boa in the two modes, with `libxkbcommon` in the window build only

* Good, because one script engine and one set of bindings apply to the two modes.
* Good, because the headless build stays pure Rust.
* Bad, because the window build has one `system-lib` exception.

### Boa in the headless mode, SpiderMonkey in the window

* Good, because the window gets a fast script engine with full ECMAScript support.
* Bad, because the two modes can give different results for the same page.
* Bad, because SpiderMonkey is C++ code with a long build. Its bindings use the Servo DOM, not the Blitz DOM ([ADR-0009](ADR-0009-Boa-For-The-Headless-MVP)).
* Bad, because the project must keep two sets of DOM bindings.

### Boa in the two modes, with no keyboard layout support

* Good, because the window build has no `system-lib` exception.
* Bad, because keyboard layouts other than US and compose keys do not operate. Many users cannot type in forms.

## More Information

* Commit: [af3ac75](https://github.com/OpenHATOS/ECHeeweb/commit/af3ac75). Register: `native-exceptions.toml`, entry `NX-0010`.
* This ADR supersedes [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP). The decision of ADR-0009 for the headless mode stays the same. This ADR adds the window.
* The shared design of the two modes is in [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging).
* Related: [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0005](ADR-0005-GUI-Framework-Iced), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu), [ADR-0011](ADR-0011-Maintained-Boa-Forks), [Plan-Integrated-MVP](Plan-Integrated-MVP), [Issue #71](https://github.com/OpenHATOS/ECHeeweb/issues/71), [Issue #72](https://github.com/OpenHATOS/ECHeeweb/issues/72).
