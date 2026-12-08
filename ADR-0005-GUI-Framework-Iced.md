# ADR-0005: Use iced for the browser user interface

- **Status:** accepted
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

ECHeeweb needs a user interface for the browser: tabs, the address bar, menus, dialogs and the developer tools. The framework must be pure Rust, must run on HATOS with the CPU renderer, and must fit the Wayland adapter that HATOS uses.

## Decision Drivers

* Pure Rust, under the policy in [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register)
* A CPU renderer path for HATOS
* A display backend that fits the HATOS Wayland adapter
* An active project with a clear version pin

## Considered Options

* iced
* egui
* Slint
* Tauri, which uses the system web view

## Decision Outcome

Chosen option: "iced", because it is pure Rust, it runs with the tiny-skia CPU renderer, and HATOS already runs apps with iced 0.14 through its `hatos-ui` Wayland adapter.

### Consequences

* Good, because one UI framework serves HATOS and the other platforms.
* Good, because the CPU renderer works on HATOS, which has no GPU.
* Good, because the iced version follows the HATOS pin.
* Bad, because the Wayland adapter of HATOS does not support popups. The browser UI draws menus and dialogs inside its own surface.
* Bad, because the iced API can change between versions.

### Confirmation

Review checks that the UI runs on HATOS with the CPU renderer. The iced version in `Cargo.toml` matches the HATOS pin.

## Pros and Cons of the Options

### iced

* Good, because it is pure Rust.
* Good, because it has a CPU renderer, tiny-skia.
* Good, because HATOS already uses it.
* Bad, because the API changes between versions.

### egui

* Good, because it is pure Rust and simple.
* Neutral, because it is an immediate-mode UI, which is a different model from iced.
* Bad, because HATOS does not use it, so the adapter work would be new.

### Slint

* Good, because it has a mature UI toolkit.
* Bad, because its license terms need a review before use.
* Bad, because the HATOS adapter work would be new.

### Tauri

* Good, because it gives a web view with little work.
* Bad, because the system web view is native code, which the policy does not accept.
* Bad, because it would put web content and browser UI in one engine.

## More Information

* The HATOS adapter facts are in [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform).
* Related: [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [PRD-0001](PRD-0001-ECHeeweb-Browser).
