# Research: Rendering engine options

- **Status:** research
- **Date:** 2026-12-08
- **Related:** [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform)

This page gives current facts for ADR-0004. It does not reopen the decisions in that record. Numbers in brackets, for example [1], point to the source list in section 6.

Two terms follow the register rules in ADR-0002. An accepted exception is a tracked native part. A platform-api part is an accepted operating system binding.

## 1. Native parts of Servo

### 1.1 Lock file used

- **Source:** the `Cargo.lock` file on the main branch of the Servo repository [1].
- **Date:** the last commit that changed this file is dated 2026-12-08, 16:16 UTC [2]. The file lists 1154 packages in lock format version 4.
- **Stylo pin:** the Stylo crates use the git revision d363b07804a7a35a3daa0674d24447cbc1cd8ed4 [1][6].

### 1.2 How the list was made

- A package counts as native when its name ends in `-sys`. This is the name rule for Rust bindings to C libraries. The lock has 56 such names in 59 versions.
- Four packages without the `-sys` suffix build C or C++ code. They are `ring`, `mozangle`, `glslopt` and `fontsan`. Each one lists `cc` as a build dependency in the lock.
- Wrapper crates sit on top of a `-sys` crate. Examples are `freetype`, `rusqlite` and `zstd`. They are not counted. The SpiderMonkey crates are listed in their own row.
- The `links` key in each `Cargo.toml` was not read. The lock does not carry it. Build scripts were not read. Crate descriptions and licenses come from crates.io [21]-[72].

### 1.3 Native parts

Accepted by ADR-0004 means the part is a named exception or a named replacement target.

#### Fonts and text

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| FreeType | `freetype-sys` 0.23.0, with wrapper `freetype` 0.8.0 | Reads font files and rasterizes glyphs. Written in C [24][25] | No | `skrifa` 0.49.0 in the lock. Google built it to replace FreeType in its own applications [12] |
| HarfBuzz | `harfbuzz-sys` 0.8.0 | Text layout engine. Written in C [26] | No | `harfrust` 0.15.0 in the lock. Its README says it matches HarfBuzz 15.2.0 [11] |
| Fontconfig | `yeslogic-fontconfig-sys` 6.0.2 | Reads system font settings. It links to the system library through pkg-config [27] | No | None for the link itself. `fontconfig-parser` 0.5.x is a pure Rust parser for fontconfig files, and `fontdb` 0.24.0 uses it [28][29]. Parley's `fontique` also binds this crate on Linux [18], so it does not remove the link alone |
| OpenType Sanitiser (OTS) | `fontsan` 0.7.0, which builds a copy of the C library `ots` [19][15] | Checks untrusted font files before use | No | None verified as a drop-in. `skrifa` reads fonts in Rust but is not a sanitizer [12] |

#### Cryptography and TLS

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| AWS-LC | `aws-lc-sys` 0.47.0 through `aws-lc-rs` 1.19.0 [21][22] | C crypto library. It is the default provider for `rustls`. `servo-net` uses it | No | `rustls-rustcrypto` is pure Rust. Its README says it covers few TLS suites and warns against production use [14] |
| ring | `ring` 0.17.14 [23] | C and assembly crypto primitives. `rustls-webpki` uses it | No | Same as AWS-LC. `rustls-rustcrypto` [14] |

#### Storage, compression and memory

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| SQLite | `libsqlite3-sys` 0.36.0 through `rusqlite` 0.38.0 [31][32] | Embedded database. Written in C. `servo-net` and `servo-storage` use it | No | None verified in this page |
| zstd | `zstd-sys` 2.2.0+zstd.1.6.0 through `zstd-safe` 8.4.0 and `zstd` 0.14.5 [33][34] | Compression. Written in C. `compression-codecs` uses it | No | `ruzstd` 0.9.1, MIT. Pure Rust decoder and encoder. Its README says the decoder is about 3.5 times slower than C zstd on one test [13][62] |
| zlib | `libz-sys` 1.1.33 [35] | C compression library. `fontsan`, `freetype-sys`, `mozangle` and `mozjs_sys` use it | No. zlib is not named in ADR-0004 | `miniz_oxide` 0.8.9, pure Rust, already in the lock [36] |
| jemalloc | `tikv-jemalloc-sys` 0.8.0 and `tikv-jemallocator` 0.8.0 [37][38] | C memory allocator. `servo-allocator` uses it | No | None verified. The Rust system allocator is the default candidate. Its behavior in static musl builds for HATOS needs a test |

#### Graphics

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| ANGLE | `mozangle` 0.7.1. C++ built with `cc` and `bindgen` [39] | Mozilla's fork of Google ANGLE. Translates GL and EGL calls. `servo` and `servo-script` use it | No | Not needed by the plan. The accelerated path uses wgpu and OS graphics APIs |
| glslopt | `glslopt` 0.1.14. C++ built with `cc` [40] | Optimizes GLSL shader code. `webrender` uses it | No | Not needed while WebRender is out of scope. `naga` is a shader translator from the wgpu project and is in the lock [71] |

#### Media and GLib

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| GStreamer | 12 `-sys` crates at 0.25.x, for example `gstreamer-sys` 0.25.4 [45]. Used by `servo-media-gstreamer` | Media pipeline. Written in C | Yes. Accepted exception | Not applicable |
| GLib, GObject and GIO | `glib-sys` 0.22.11, `gobject-sys` 0.22.9 and `gio-sys` 0.22.11 [44] | Base C libraries that the GStreamer interface crates need | Not named in ADR-0004. A register entry is needed, or a decision that the GStreamer exception covers them | Not applicable |

#### Linux desktop services

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| Wayland client libraries | `wayland-sys` 0.31.11 [46] | Binds the system libwayland libraries | platform-api. Accepted by ADR-0002 | Not applicable |
| EGL | `khronos-egl` 6.0.0 [47] | EGL loader bindings | platform-api. Accepted by ADR-0002 | Not applicable |
| D-Bus | `libdbus-sys` 0.2.7 through `dbus` 0.9.12 [41][42]. `bluez-async`, `btleplug` and `dbus-tokio` use it | Binds the C libdbus library | No. D-Bus is not an ADR-0002 example. A decision is needed | `zbus` 5.19.0 is in the lock [50]. The lock already uses it in four packages, `servo` among them. Its README states the goal of no C library dependency [20] |
| libudev | `libudev-sys` 0.1.4 [43]. `gilrs-core` uses it for gamepads | Binds the systemd device library | No. A decision is needed | None verified in this page |

#### SpiderMonkey

| Servo native part | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Pure-Rust replacement candidate |
|---|---|---|---|---|
| SpiderMonkey | `mozjs_sys` 153.8.0-0 and `mozjs` 0.28.0, with 12 `mozjs_*` helper crates at 153.8.0 [48][49] | JavaScript engine written in C++. The crate builds it from source or uses a pre-built archive [3] | Yes. Accepted exception | Not applicable. Boa is the pure Rust build option (section 4) |

#### Build tools, test runtimes and other packages

| Package group | Crate(s) and version in lock | What it does | Accepted by ADR-0004? | Note |
|---|---|---|---|---|
| Build tools | `cc` 1.12.0, `cmake` 0.1.58, `bindgen` 0.72.1, `clang-sys` 1.9.1, `cbindgen` 0.29.4, `system-deps` 9.0.1 | Drive the C and C++ builds | Not applicable | Build time only |
| Test and sanitizer runtimes | `libfuzzer-sys` 0.4.13 (used by `rav1e`), `rtsan-standalone-sys` 0.3.0 | C++ runtimes for fuzz tests and sanitizers | No | Check that both are dev-only or optional |
| Other build scripts that run `cc` | `alloca` 0.4.0, `android-activity` 0.6.1, `iana-time-zone-haiku` 0.1.2, `wayland-backend` 0.3.17, `servo-capi-tests` 0.9.0, `sqlite-wasm-rs` 0.5.5 | Build a small amount of C | Not checked | Review each build script before the register is final |

#### Operating system and browser bindings

These 27 `-sys` names bind operating system APIs, OpenXR, Android, OpenHarmony or the WebAssembly browser API. Most are Rust declarations, not C code:

- Linux and general: `inotify-sys`, `linux-raw-sys` (two versions), `dirs-sys`.
- Windows: `windows-sys` (two versions).
- macOS and iOS: `core-foundation-sys`, `objc-sys`, `security-framework-sys`.
- Android: `android_log-sys`, `jni-sys` (two versions), `ndk-sys`.
- OpenHarmony: `arkui-sys`, `hilog-sys`, `hitrace-sys`, `ohos-abilitykit-sys`, `ohos-deviceinfo-sys`, `ohos-drawing-sys`, `ohos-ime-sys`, `ohos-media-sys`, `ohos-pasteboard-sys`, `ohos-vsync-sys`, `ohos-window-manager-sys`, `ohos-window-sys`, `udmf-sys`, `xcomponent-sys`.
- Other: `openxr-sys`.
- WebAssembly and browser: `js-sys` and `web-sys`.

Under ADR-0002 these are platform-api, except that `js-sys` and `web-sys` apply only to the WebAssembly target. The lock also contains `napi-sys-ohos`, `ohos-sys-opaque-types` and `jni-sys-macros`. These names do not end in `-sys`, so they are not counted.

#### Count

- Native class: 60 package names. These are 56 `-sys` names and the 4 non-suffix C or C++ builders (`ring`, `mozangle`, `glslopt`, `fontsan`).
- SpiderMonkey class: 14 package names. These are `mozjs`, `mozjs_sys` and 12 `mozjs_*` helpers.
- Within the native class, the 56 `-sys` names split into these groups. There are 15 GStreamer and GLib names, 1 AWS-LC name, 3 font names, 4 storage and memory names, 3 Linux desktop names, 3 test and build names and 27 platform names.

## 2. Servo crates usable as parts

The table lists Servo crates that the lock names and that crates.io publishes. The closure column shows whether any native package appears in the crate's dependency tree in the lock. The check used the lock only.

| Crate | Version in lock | Latest on crates.io | License | Native package in dependency tree? | Notes |
|---|---|---|---|---|---|
| `html5ever` | 0.40.1 | 0.40.1 | MIT or Apache-2.0 [51] | No | WHATWG HTML parser. The README names only Servo as the project that develops it [7] |
| `markup5ever` | 0.40.0 | 0.40.0 | MIT or Apache-2.0 [52] | No | Shared code for `html5ever` and `xml5ever` |
| `stylo` (style engine) | 0.25.0, git revision d363b07 | 0.25.0 | MPL-2.0 [6][53] | No C or C++ package. Only the `js-sys` and `windows-sys` binding crates appear | The CSS style engine that powers Servo and Firefox [6] |
| `selectors` | 0.43.0, from the Stylo git repository | 0.43.0 | MPL-2.0 [54] | No | CSS selector matching. The Stylo repository lists it as usable on its own [6] |
| `cssparser` | 0.38.0 | 0.38.0 | MPL-2.0 [55] | No | CSS Syntax Level 3 parser |
| `servo_arc`, `to_shmem`, `stylo_traits` | Stylo git repository | Not checked | MPL-2.0 [6] | No | Support crates from the Stylo repository |
| `tiny-skia` | 0.12.0. The lock also has 0.11.4 | 0.12.0 | BSD-3-Clause [56] | No | CPU 2D renderer and a subset of Skia. No text rendering [17] |
| `vello_cpu` | 0.4.0. The lock also has 0.2.0 | 0.5.0 | Apache-2.0 or MIT [57] | No | CPU renderer with SIMD and several threads. `servo-canvas` uses it |
| `taffy` | 0.16.1 | 0.16.1 | MIT [58] | No | Block, flexbox and grid layout. Servo, Bevy and GPUI use it [16] |
| `rustls` | 0.23.48 | 0.23.48 | Apache-2.0, ISC or MIT [59] | Yes, through the default provider: `aws-lc-rs` and `ring` | TLS library. Pair it with a pure Rust crypto provider (section 3.8) |

Two notes apply to the table:

- `servo-fonts` is a Servo crate, but it is not a usable part. It depends on FreeType, HarfBuzz, fontconfig and OTS.
- WebRender (`webrender` 0.70.1) is in the lock. ADR-0004 does not use WebRender, which the project records as an OpenGL renderer.

## 3. Other engine building blocks

Each entry gives the crates.io record date. This is the last update of the crate record, not always the last release. The Rust crates in this section are not in the Servo lock unless the entry says so.

### 3.1 Blitz

- **What it does:** an HTML and CSS engine built from modules. It includes `blitz-dom`, `blitz-html`, `blitz-net`, `blitz-paint` and `blitz-shell` [8].
- **Versions:** `blitz-dom` 0.2.4 [63], `blitz-html` 0.2.0 [64] and `blitz` 0.2.1 [65] on crates.io. Records updated 2026-11-27.
- **Status:** the README says beta. Many sites without JavaScript render. Many bugs and features are absent [8].
- **License:** Apache-2.0 or MIT. The `stylo_taffy` crate is MPL-2.0 [8].
- **Fit:** the repository includes a `stylo_taffy` crate, so it joins Stylo with Taffy [8]. It is not in the lock, so its dependency tree was not checked. Paint goes through AnyRender draw commands [8].

### 3.2 Taffy

- **What it does:** block, flexbox and CSS grid layout [16].
- **Version and status:** 0.16.1, in the lock. The crates.io record was updated 2026-11-30 [58]. The repository names Servo, Bevy and GPUI as users [16]. It has no formal stability label.
- **License:** MIT [58].
- **Fit:** the dependency tree in the lock has no native package. The repository also lists work in progress on C and WebAssembly bindings. Those bindings are not part of the Rust crate [16].

### 3.3 Parley and fontique

- **What they do:** Parley is a rich text layout library. Fontique does font enumeration and fallback [10][67].
- **Versions:** Parley 0.14.0 and fontique 0.14.0 on crates.io. Records updated 2026-12-02 [66][67]. Neither is in the lock.
- **License:** Apache-2.0 or MIT [10].
- **Status:** the README states a Rust 1.96 minimum. The Web Platform Tests run through the Blitz test runner [10].
- **Fit:** fontique's Linux build depends on `yeslogic-fontconfig-sys` [18]. A Linux build therefore still needs a plan for font discovery without fontconfig. This is an open issue for ADR-0004.

### 3.4 Vello and vello_cpu

- **Vello:** a GPU compute 2D renderer. Its README calls the compute renderer an experimental implementation [9]. The crate version is 0.12.1 [68]. It is Apache-2.0 or MIT [9].
- **vello_cpu:** a CPU-only renderer. It is optimized for SIMD and for several threads. The Vello README calls it overall more mature than the GPU renderer [9][57]. The newest version on crates.io is 0.5.0. The lock has 0.4.0, and its dependency tree has no native package.
- **Fit:** `vello_cpu` is a candidate for the CPU baseline in ADR-0004. Vello GPU has a wgpu backend. wgpu is platform-api under the policy [9].

### 3.5 tiny-skia

- **What it does:** a CPU subset of Skia, ported to Rust. It fills and strokes paths, clips, and blends images. It has no text rendering [17].
- **Status:** the maintainers say it is not a Skia replacement and calls it a research project. It is 20 to 100 percent slower than Skia on x86-64 [17].
- **License:** BSD-3-Clause [56].
- **Fit:** the dependency tree in the lock has no native package. It is a candidate for the CPU path, with text supplied by other parts.

### 3.6 skrifa

- **What it does:** reads OpenType metadata and scales glyph outlines. The README says Google built it to replace FreeType in its own applications [12].
- **Version and status:** 0.49.0 in the lock. 0.50.0 is the newest version on crates.io. The record was updated 2026-11-10 [60]. The README has no maturity statement. The Skia and Chromium backend is experimental [12].
- **License:** MIT or Apache-2.0 [12][60].
- **Fit:** the strongest candidate for the FreeType row in section 1.3. Its dependency tree in the lock has no native package.

### 3.7 harfrust

- **What it does:** a Rust port of the HarfBuzz text shaping algorithm. Font reading uses `read-fonts`. The README says it matches HarfBuzz 15.2.0 [11].
- **Version and status:** 0.15.0 in the lock. 0.16.2 is the newest version on crates.io. The record was updated 2026-11-27 [61]. Malformed fonts return an error. Some experimental HarfBuzz features are not yet supported [11].
- **License:** MIT. The Unicode data tables are under the Unicode License v3 [11].
- **Fit:** the strongest candidate for the HarfBuzz row. Its dependency tree in the lock has no native package.

### 3.8 rustls and crypto providers

- **What it does:** a TLS library. It uses a crypto provider. The default provider uses AWS-LC, which is native [59][21].
- **Version and license:** 0.23.48, Apache-2.0, ISC or MIT [59].
- **Pure Rust option:** `rustls-rustcrypto` is pure Rust [14][72]. Its README covers few TLS suites and warns against production use.
- **Fit:** no production-ready pure Rust provider was found in this research. The choice of provider is an open issue.

### 3.9 ruzstd

- **What it does:** a zstd decoder and encoder in pure Rust [13].
- **Version and status:** 0.9.1 on crates.io. The record was updated 2026-10-11 [62]. The README says the decoder is complete and the crate is actively maintained. The encoder is usable but slower than C zstd. The README is not consistent about encoder dictionary support [13].
- **License:** MIT [13].
- **Fit:** the candidate named in ADR-0004 for the zstd row.

### 3.10 fontdb and fontconfig-parser

- **What they do:** `fontdb` is an in-memory font database with CSS-like queries. `fontconfig-parser` is a pure Rust parser for fontconfig files [28][29].
- **Versions:** `fontdb` 0.24.0 and `fontconfig-parser` 0.5.8 in the lock. Crates.io records were updated 2026-07-29 and 2026-12-05 [28][29].
- **License:** MIT for `fontdb` [29].
- **Fit:** `fontdb` is in the lock. Its dependency tree includes `fontconfig-parser`, which has no native package. It is a candidate for font discovery without the fontconfig library.

## 4. JavaScript engines

| Engine | Crate | Native code? | License | Status | Fit with policy |
|---|---|---|---|---|---|
| SpiderMonkey | `mozjs` 0.28.0 and `mozjs_sys` 153.8.0-0 [48][49] | Yes. The C++ engine. The crate builds it from source or uses a pre-built archive [3] | MPL-2.0 for the crates [48][49] | The README says the project tracks the `mozilla-esr153` branch [3] | Accepted exception under ADR-0004. The default on all platforms |
| V8 | `v8`, which is `rusty_v8` [70][4] | Yes. V8 is C++. The default build downloads prebuilt static libraries [4] | The bindings are MIT [4]. The V8 license was not checked here | The README lists V8 version 15.8.62.23 [4] | Native code. V8 is not in the plan |
| Boa | `boa_engine` 0.22.0 [69][5] | No. Written in Rust [5] | MIT or Unlicense [5] | Experimental. The README says it supports more than 90 percent of the latest ECMAScript specification. The `Boa` and `boa_unicode` crates are deprecated [5] | Pure Rust. The pure Rust build option for the JavaScript trait |

Summary:

- SpiderMonkey is accepted as a tracked exception under ADR-0004. It is the default on all platforms.
- V8 is not in the plan.
- Boa is the pure Rust build option. Its conformance is not complete.

## 5. Decision summary

One line for each native part. Status is the position in ADR-0004 or the next open step.

- **FreeType:** replace with `skrifa`. Named in ADR-0004 as a pure Rust alternative.
- **HarfBuzz:** replace with `harfrust`. Named in ADR-0004.
- **Fontconfig:** replace. A fontconfig-free discovery path is needed, because `fontique` still links it on Linux. Open.
- **OTS (`fontsan`):** not accepted. No replacement chosen. Open.
- **AWS-LC and ring:** not accepted. The pure Rust provider is not production ready. Open.
- **SQLite:** not accepted. No replacement chosen. Open.
- **zstd:** replace with `ruzstd`. Named in ADR-0004.
- **zlib:** not named in ADR-0004. Candidate `miniz_oxide`. Open.
- **jemalloc:** not accepted. No replacement chosen. Test the system allocator on static musl builds. Open.
- **ANGLE (`mozangle`):** not accepted. Not needed by the plan.
- **glslopt:** not accepted. Not needed while WebRender is out of scope.
- **GStreamer:** accepted exception under ADR-0004.
- **GLib, GObject and GIO:** not named in ADR-0004. A register entry is needed, or a decision that the GStreamer exception covers them. Open.
- **SpiderMonkey (`mozjs` and helpers):** accepted exception under ADR-0004.
- **D-Bus (`libdbus-sys`):** not named. `zbus` is the pure Rust candidate. Decision needed. Open.
- **libudev:** not named. No replacement verified. Decision needed. Open.
- **Wayland client libraries and EGL:** platform-api under ADR-0002.
- **Other operating system bindings:** platform-api under ADR-0002, after a check of each entry.
- **Build tools and test runtimes:** outside the shipped code. Confirm that the test runtimes are dev-only.

Open checks for the register:

- The `links` key in each crate's `Cargo.toml` was not read.
- Build scripts for the 6 `cc` users and for the 4 C or C++ builders were not read.
- The V8 license was not checked.
- The dependency trees of Blitz, Parley and fontique were not checked, because they are not in the lock.

## 6. Sources

1. https://raw.githubusercontent.com/servo/servo/main/Cargo.lock (read 2026-12-08)
2. https://github.com/servo/servo/commit/fd62e02f182161506df0b08174498e45e3f1d5cc
3. https://github.com/servo/mozjs
4. https://github.com/denoland/rusty_v8
5. https://github.com/boa-dev/boa
6. https://github.com/servo/stylo
7. https://github.com/servo/html5ever
8. https://github.com/DioxusLabs/blitz
9. https://github.com/linebender/vello
10. https://github.com/linebender/parley
11. https://github.com/harfbuzz/harfrust
12. https://github.com/googlefonts/fontations
13. https://github.com/KillingSpark/zstd-rs
14. https://github.com/RustCrypto/rustls-rustcrypto
15. https://github.com/khaledhosny/ots
16. https://github.com/DioxusLabs/taffy
17. https://github.com/linebender/tiny-skia
18. https://github.com/linebender/parley/blob/main/fontique/Cargo.toml
19. https://github.com/servo/fontsan
20. https://github.com/z-galaxy/zbus
21. https://crates.io/crates/aws-lc-sys
22. https://crates.io/crates/aws-lc-rs
23. https://crates.io/crates/ring
24. https://crates.io/crates/freetype-sys
25. https://crates.io/crates/freetype
26. https://crates.io/crates/harfbuzz-sys
27. https://crates.io/crates/yeslogic-fontconfig-sys
28. https://crates.io/crates/fontconfig-parser
29. https://crates.io/crates/fontdb
30. https://crates.io/crates/fontsan
31. https://crates.io/crates/libsqlite3-sys
32. https://crates.io/crates/rusqlite
33. https://crates.io/crates/zstd-sys
34. https://crates.io/crates/zstd
35. https://crates.io/crates/libz-sys
36. https://crates.io/crates/miniz_oxide
37. https://crates.io/crates/tikv-jemalloc-sys
38. https://crates.io/crates/tikv-jemallocator
39. https://crates.io/crates/mozangle
40. https://crates.io/crates/glslopt
41. https://crates.io/crates/libdbus-sys
42. https://crates.io/crates/dbus
43. https://crates.io/crates/libudev-sys
44. https://crates.io/crates/glib-sys
45. https://crates.io/crates/gstreamer-sys
46. https://crates.io/crates/wayland-sys
47. https://crates.io/crates/khronos-egl
48. https://crates.io/crates/mozjs
49. https://crates.io/crates/mozjs_sys
50. https://crates.io/crates/zbus
51. https://crates.io/crates/html5ever
52. https://crates.io/crates/markup5ever
53. https://crates.io/crates/stylo
54. https://crates.io/crates/selectors
55. https://crates.io/crates/cssparser
56. https://crates.io/crates/tiny-skia
57. https://crates.io/crates/vello_cpu
58. https://crates.io/crates/taffy
59. https://crates.io/crates/rustls
60. https://crates.io/crates/skrifa
61. https://crates.io/crates/harfrust
62. https://crates.io/crates/ruzstd
63. https://crates.io/crates/blitz-dom
64. https://crates.io/crates/blitz-html
65. https://crates.io/crates/blitz
66. https://crates.io/crates/parley
67. https://crates.io/crates/fontique
68. https://crates.io/crates/vello
69. https://crates.io/crates/boa_engine
70. https://crates.io/crates/v8
71. https://crates.io/crates/naga
72. https://crates.io/crates/rustls-rustcrypto
