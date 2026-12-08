# ADR-0006: HATOS is the first-class platform

- **Status:** accepted
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[HATOS](https://github.com/OpenHATOS/hatos) is a Rust operating system for desktop use, with a Linux-ABI kernel and static userspace on musl. ECHeeweb must run on HATOS first. The first test device was a Raspberry Pi 3 B. The real target is modern x86-64 desktop hardware. The design must reflect what HATOS provides today.

## Decision Drivers

* HATOS is the target platform for the first release
* HATOS has no GPU, and its display is a small Wayland subset
* HATOS userspace is static Rust on musl
* ECHeeweb must still run on Linux, Windows and macOS

## Considered Options

* Option 1: HATOS first, with traits for each platform service
* Option 2: Desktop Linux first, and HATOS later
* Option 3: Raspberry Pi 3 B as the main target

## Decision Outcome

Chosen option: "Option 1", because it matches the real target, and the traits keep the other platforms working.

The facts about HATOS that shape the design are:

* Userspace is static Rust on `*-unknown-linux-musl`, on a Linux-ABI Rust kernel.
* The display is the HATOS Wayland compositor. It supports `wl_compositor`, `wl_shm`, `wl_seat` and `xdg_wm_base`. It gives one fullscreen surface to each app, with shared-memory buffers, no GPU and no popups.
* Apps use iced 0.14 with the tiny-skia CPU renderer through the `hatos-ui` Wayland adapter, not winit. The compositor starts only apps in the `hatos-apps` catalog.
* TLS uses `rustls` with `rustls-rustcrypto`. MCP uses `rmcp`, on loopback only.

The consequences for ECHeeweb are:

* **JavaScript engine:** a trait. SpiderMonkey is the default on all platforms. Boa is the pure-Rust build option.
* **Rendering:** CPU rendering is the baseline. wgpu is an optional accelerated backend where a GPU exists. WebRender is not used.
* **Media:** a trait. The HATOS backend uses the HATOS media devices. GStreamer is the backend on other platforms only.
* **Platform layer:** a trait. The HATOS backend follows the `hatos-ui` Wayland adapter. A winit backend is used on other platforms.
* **iced version:** follows the HATOS pin.
* **Supported targets:** `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, the GNU Linux targets, Windows and macOS. The ARM64 musl target stays in the list, because current HATOS images are ARM64.

### HATOS-side work

These issues are proposed for the HATOS repository. They are not opened. The maintainer must approve each one before it is opened.

* A catalog entry for ECHeeweb in `hatos-apps`.
* Image packaging for ECHeeweb.
* Compositor protocol additions that ECHeeweb needs, if any.
* x86-64 support in the HATOS build and image tools.

### Consequences

* Good, because the first target is the real device class.
* Good, because each platform service is behind a trait, so one design serves all platforms.
* Good, because the CPU path works without a GPU.
* Bad, because the HATOS work depends on the HATOS project. Its schedule is not under the control of ECHeeweb.
* Bad, because each trait adds an interface that must be kept stable.

### Confirmation

CI builds the shipped crates for `x86_64-unknown-linux-musl`. Each platform service has a HATOS backend and a non-HATOS backend. Review checks that a feature runs on HATOS first.

## Pros and Cons of the Options

### Option 1: HATOS first, with traits

* Good, because it targets the real device class.
* Good, because the traits serve every platform.
* Bad, because the traits need care to keep them small.

### Option 2: Desktop Linux first

* Good, because the tools are common and easy to set up.
* Bad, because the HATOS constraints would be found late, after the design is fixed.

### Option 3: Raspberry Pi 3 B as the main target

* Good, because the device is cheap and easy to test.
* Bad, because it is not the target device class. The Raspberry Pi 3 B was the first test device only.

## More Information

* Requirements PRD-0001-Q2 and PRD-0001-Q3 cover this decision.
* The HATOS facts are the state at 2026-12-08. They may change.
* Related: [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0005](ADR-0005-GUI-Framework-Iced), [Research-Automation-Protocols](Research-Automation-Protocols).
