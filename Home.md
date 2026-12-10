# ECHeeweb wiki

This wiki holds the design documents, research and plans for ECHeeweb. ECHeeweb is a free, open-source, private web browser written in Rust. The code is in the [repository](https://github.com/OpenHATOS/ECHeeweb).

## Indexes

- [PRD-Index](PRD-Index): product requirements documents.
- [ADR-Index](ADR-Index): architecture decision records.
- [RFC-Index](RFC-Index): design proposals.

## Research

- [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options): the native parts of Servo, the engine parts and the JavaScript engines, with a pure-Rust replacement for each native part.
- [Research-Automation-Protocols](Research-Automation-Protocols): WebDriver BiDi, the Chrome DevTools Protocol, Playwright and MCP.
- [Research-Spike-M0-1-Engine-Parts-On-Musl](Research-Spike-M0-1-Engine-Parts-On-Musl): html5ever, Stylo and Taffy build into one static musl binary with no native code.
- [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers): Blitz paints a test page on static musl with no native code. It compares `vello_cpu` and `tiny-skia`.
- [Research-Spike-M0-3-Fonts-Without-Fontconfig](Research-Spike-M0-3-Fonts-Without-Fontconfig): the font set for the binary, its licenses, and font loading with no fontconfig.
- [Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto](Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto): TLS handshakes to the Tranco top 100 with the pure-Rust provider, and the provider risk.
- [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings): Boa bindings for `querySelector` and `textContent` on a Blitz DOM, and the ICU4X conflict.

## Plans
- [Boacam implementation plan](Plan-Boacam) describes the Rust engine rewrite and its characterization tests.

- [Plan-Repository-Bootstrap](Plan-Repository-Bootstrap): the structure, rules and documentation of the repository and wiki.
- [Plan-Repository-Bootstrap-Tasks](Plan-Repository-Bootstrap-Tasks): the task-by-task implementation plan for the bootstrap.
- [Plan-Headless-MVP](Plan-Headless-MVP): the milestones to the first headless browser for x86-64, with Boa, WebDriver BiDi and MCP.
- [Plan-Integrated-MVP](Plan-Integrated-MVP) describes the shared engine and release plan for the headed and headless MVP.
- [Milestones and issues](https://github.com/OpenHATOS/ECHeeweb/milestones): the GitHub milestones M0 to M5, with one issue for each task.
