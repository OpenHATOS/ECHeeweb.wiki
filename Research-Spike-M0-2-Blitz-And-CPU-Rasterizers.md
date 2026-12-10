# Research: Spike M0.2 and M0.4, Blitz and the CPU rasterizers

- **Status:** research
- **Date:** 2026-12-10
- **Related:** [Plan-Headless-MVP](Plan-Headless-MVP) (tasks M0.2 and M0.4), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu), [Research-Spike-M0-1-Engine-Parts-On-Musl](Research-Spike-M0-1-Engine-Parts-On-Musl), [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components)

This page gives the results of spikes M0.2 and M0.4. One binary does the two spikes. It loads an HTML page with Blitz, and then it paints the page with `vello_cpu` and with `tiny-skia`. The binary is static, for `x86_64-unknown-linux-musl`.

## 1. Result

- Blitz 0.3.0-beta.7 builds for static musl. With two features off, it has no native code on all eight targets of the check.
- Blitz parses, styles, lays out and paints a test page in less than 40 ms on an old x86-64 CPU, with no GPU.
- `vello_cpu` and `tiny-skia` give almost the same image. `vello_cpu` is approximately 20% faster on this page.

## 2. Blitz version

The stable release of Blitz, 0.2.4, uses Stylo 0.8. Stylo has the key `links = "servo_style_crate"`, so one build can have only one Stylo version. Thus Blitz 0.2.4 cannot go in the same build as the Stylo 0.25 of spike M0.1.

Blitz 0.3.0-beta.7 uses the same versions as Servo `main`:

| Crate | Version |
|---|---|
| `blitz-dom`, `blitz-html`, `blitz-paint`, `blitz-traits` | 0.3.0-beta.7 |
| `stylo` | 0.25 |
| `taffy` | 0.16.1 |
| `parley`, `fontique` | 0.14 |
| `skrifa` | 0.50 |
| `anyrender` | 0.16 |
| `anyrender_vello_cpu` (with `vello_cpu` 0.5) | 0.20 |
| `anyrender_tiny_skia` (with `tiny-skia` 0.12) | 0.2 |

## 3. Native code in Blitz

With the default features, `cargo xtask native-check` finds `yeslogic-fontconfig-sys` 6.0.2 on the four Linux targets. The `system-fonts` feature of `blitz-dom` turns on the `system` feature of `parley`, and that feature uses fontconfig.

The spike turns off the default features of `blitz-dom` and `blitz-paint`. It turns on only `svg`, `woff` and `floats`. This also turns off `accessibility`. With these features, the check finds no native code in the shipped graph. The only problem in the result is `windows-sys` in the tooling graph of `xtask`, as in spike M0.1.

`cargo deny check licenses bans sources` passes. It gives two duplicate-version warnings, for `syn` and `miniz_oxide`.

Without fontconfig, the browser must find its fonts itself. The spike puts four DejaVu fonts in the binary and registers them with `fontique`. Task M0.3 selects the real font set.

## 4. Method

1. Use the scratch workspace of spike M0.1.
2. Add one crate. It depends on the crates of section 2, on `png` 0.18, and on `parley` with the `std` feature only.
3. Write a test page. It has a flex row with gradients and shadows, a three-column grid, serif and monospace text, a link, a `pre` block, a list and a table.
4. Make a font context with no system fonts. Register DejaVu Sans, DejaVu Sans Bold, DejaVu Serif and DejaVu Sans Mono. Set them as the generic families.
5. Load the page with `HtmlDocument::from_html` at 800 × 600 pixels and scale 1.0. Resolve the style and the layout.
6. For each rasterizer, paint the page with `blitz_paint::paint_scene` five times. Record the median time and the minimum time. Write the last image as an RGBA PNG.
7. Build in release mode with Rust 1.100.1 for `x86_64-unknown-linux-musl`, with four build jobs.
8. Run the binary with `/usr/bin/time -v`. Compare the two images pixel by pixel.

## 5. Measurements

The host is a virtual machine with four cores of an Intel Xeon E3-12xx v2 (Ivy Bridge). This CPU has AVX, but not AVX2. Each rasterizer uses one thread.

| Item | Value |
|---|---|
| Release build time, four jobs, no cache | 8 minutes 52 seconds |
| Size of the build output folder | 789 MB |
| Binary type | ELF 64-bit, static-pie, x86-64 |
| Binary size, release, not stripped | 26.2 MB |
| Binary size, release, stripped | 21.0 MB |
| Fonts in the binary | 2.2 MB |
| Packages in the normal dependency tree for the musl target | 296 |
| HTML parse | 8.6 ms |
| Style and layout | 12.9 ms |
| Paint with `vello_cpu`, median of 5 (minimum) | 14.3 ms (9.0 ms) |
| Paint with `tiny-skia`, median of 5 (minimum) | 17.7 ms (14.1 ms) |
| Total time of the process, two rasterizers | 0.22 s |
| Maximum resident memory | 21 MB |

The times are for one page and one run of the binary. They show the scale of the work only. They are not a benchmark.

## 6. Image quality

Both images show all parts of the test page correctly: the gradients, the shadows, the rounded corners, the grid, the opacity, the three font families, the link underline, the list markers and the table borders.

| Item | Value |
|---|---|
| Pixels in each image | 480 000 |
| Pixels that are different | 71 429 (14.88%) |
| Pixels with a difference of more than 32 in a channel | 3 147 (0.66%) |
| Largest difference in a channel | 235 |

![Test page painted with vello_cpu](spikes/M0-2-vello-cpu.png)

![Test page painted with tiny-skia](spikes/M0-2-tiny-skia.png)

Almost all differences are at the edges of shapes and glyphs. The two rasterizers use different anti-alias methods. A person cannot see a difference between the two images at normal size.

Note: the output of the two renderers is premultiplied RGBA. The PNG format uses straight alpha. The test page has an opaque background, so the spike images are correct. The product code must convert the pixels before it writes a PNG with transparent areas.

## 7. Blitz API for the JavaScript bindings

The bindings of task M0.6 need a DOM that a program can change. Blitz has these parts:

- `DocumentMutator`: make elements and text nodes, set and clear attributes, set style properties, set the text of a node, and remove nodes.
- `query_selector` and `query_selector_all` on the document, with Stylo selectors.
- The `NetProvider` trait in `blitz-traits`. The browser gives its own network code through this trait. Thus `echeeweb-net` controls all network requests.

`blitz-dom` has approximately 34 000 lines of Rust. An assembly of our own from Servo crates must write most of this code again.

## 8. Effect on the plan

- [ADR-0007](ADR-0007-Engine-Assembly-Blitz) proposes Blitz as the engine assembly, with `system-fonts` and `accessibility` off.
- [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu) proposes `vello_cpu` as the CPU rasterizer, with `tiny-skia` as the fallback through `anyrender`.
- Task M1.1 adds a check that fails if `yeslogic-fontconfig-sys` comes into the shipped graph.
- Task M0.3 selects the font set. Its result is approximately 3.1 MB with compression (see [Research-Spike-M0-3-Fonts-Without-Fontconfig](Research-Spike-M0-3-Fonts-Without-Fontconfig)).
- Blitz 0.3 is a beta release. Lock the exact version with `=0.3.0-beta.7`. Renovate updates must not change it without a review.

## 9. Spike code

The spike workspace is a local scratch repository. It is not published. Its lock file pins the versions in section 2.
