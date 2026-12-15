# ADR index

Every architecture decision record (ADR), in number order.

| Number | Title | Status | Summary |
|--------|-------|--------|---------|
| [ADR-0001](ADR-0001-License-MIT-Or-Apache-2.0) | License the code under MIT OR Apache-2.0 | accepted | Replaces GPL-2.0 for all code. Documentation is CC BY 4.0. |
| [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register) | Pure-Rust policy and native-code register | accepted | Native code is listed in `native-exceptions.toml`, with an issue, and CI checks it. |
| [ADR-0003](ADR-0003-Zorva-Integration-Is-Optional-And-Local) | Zorva integration is optional and local | proposed | ECHeeweb works alone. Zorva is detected at run time, on the local system only. |
| [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components) | Build the engine from Servo components | accepted | Servo is a source of parts. SpiderMonkey and GStreamer are tracked exceptions. Other native parts are replaced. |
| [ADR-0005](ADR-0005-GUI-Framework-Iced) | Use iced for the browser user interface | accepted | iced, with the CPU renderer on HATOS. |
| [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform) | HATOS is the first-class platform | accepted | HATOS on x86-64 desktop hardware comes first. Engine services are behind traits. |
| [ADR-0007](ADR-0007-Engine-Assembly-Blitz) | Use Blitz as the engine assembly for the headless MVP | accepted | Blitz 0.3 with `system-fonts` and `accessibility` off. Only `echeeweb-engine` uses its types. |
| [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu) | Use vello_cpu as the CPU rasterizer | accepted | `vello_cpu` through `anyrender`. `tiny-skia` stays as a second backend for tests. |
| [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP) | Use Boa as the JavaScript engine of the headless MVP | superseded by ADR-0012 | Boa 0.22 behind `JsEngine`, for the MVP only. SpiderMonkey stays the desktop default of ADR-0006. |
| [ADR-0010](ADR-0010-Vendored-Crates-With-Changes) | Vendor the third-party crates that ECHeeweb must change | superseded by ADR-0011 | Changed copies go in `vendor/` as `echeeweb-<original name>`, with `VENDORED.md` and the original license. |
| [ADR-0011](ADR-0011-Maintained-Boa-Forks) | Maintain the Boa engine and parser as ECHeeweb forks | accepted | The forks `echeeweb_engine` and `echeeweb_parser` keep the Boa library names. The vendoring rules of ADR-0010 stay. |
| [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes) | Use Boa in the window and in the headless mode | accepted | One script engine for the two modes. Only the window build loads `libxkbcommon` (NX-0010, issue #72). |
| [ADR-0013](ADR-0013-Shared-JavaScript-Interface) | Use one JavaScript interface for Boa and Boacam | proposed | Keep Boa as the default until the release audit and the cutover decision. |
