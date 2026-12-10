# ADR-0008: Use vello_cpu as the CPU rasterizer

- **Status:** proposed
- **Date:** 2026-12-10
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

ECHeeweb renders on the CPU as the baseline ([ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform)). The headless MVP paints each page to a pixel buffer, and then writes the buffer as a PNG for screenshots. [PRD-0001](PRD-0001-ECHeeweb-Browser) has an open question: which CPU renderer do we use, `vello_cpu` or `tiny-skia`?

[ADR-0007](ADR-0007-Engine-Assembly-Blitz) proposes Blitz. Blitz paints through the `anyrender` trait, and `anyrender` has a backend for each of the two rasterizers. Thus the two options use the same display list, and the change from one to the other is small.

## Decision Drivers

* Pure Rust, and a static build for `x86_64-unknown-linux-musl`.
* Paint time on x86-64 CPUs with no GPU, also old CPUs without AVX2.
* Correct images: anti-alias, gradients, shadows, rounded corners, opacity and text.
* Active maintenance, and a path to more threads and to the GPU later.
* A license that `deny.toml` allows.

## Considered Options

* `vello_cpu` 0.5, through `anyrender_vello_cpu` 0.20
* `tiny-skia` 0.12, through `anyrender_tiny_skia` 0.2

## Decision Outcome

Chosen option: "`vello_cpu`", because it was faster on the spike page (14.3 ms against 17.7 ms median), it gives the same image quality, and the Linebender project develops it actively as the CPU part of Vello. Spike M0.4 ([Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers)) gives the measurements.

`echeeweb-paint` uses `vello_cpu` behind the `Rasterizer` trait. `tiny-skia` stays available as a second backend through `anyrender`, for comparison tests and as a fallback.

### Consequences

* Good, because the paint time is lower, and `vello_cpu` has a `multithreading` feature for more speed later.
* Good, because a GPU path through Vello is possible later, with the same scene model.
* Good, because the second backend gives a reference image for rendering tests.
* Bad, because `vello_cpu` is new (version 0.5). Its API changes between releases, and it has fewer users than `tiny-skia`.
* Neutral, because the two images are different at the edges of shapes and glyphs (0.66% of the pixels by more than 32 in a channel). Reference images for tests must come from one backend only.

### Confirmation

* `cargo xtask native-check` passes with `anyrender_vello_cpu` in the shipped graph.
* Task M1.5 paints the test pages with `vello_cpu` and writes PNG files.
* The M1 rendering tests compare each image with a reference image from `vello_cpu`.
* M5 measures the paint time on HATOS hardware again, with `multithreading` on and off.

## Pros and Cons of the Options

### `vello_cpu` 0.5

The CPU rasterizer of the Vello project (Linebender). It uses sparse strips and SIMD with run-time CPU detection. License: Apache-2.0 OR MIT.

* Good, because the median paint time of the spike page was 14.3 ms, and the minimum was 9.0 ms, on an Ivy Bridge CPU with one thread.
* Good, because it has a `multithreading` feature.
* Good, because it shares the scene model with the GPU renderer of Vello.
* Good, because the image is correct for all parts of the test page.
* Bad, because the version is 0.5, and the API is not stable.

### `tiny-skia` 0.12

A Rust port of a subset of Skia. Linebender maintains it now. License: BSD-3-Clause.

* Good, because it is mature, and many projects use it.
* Good, because the image is correct for all parts of the test page.
* Neutral, because `deny.toml` allows BSD-3-Clause, but the license is not MIT OR Apache-2.0.
* Bad, because the median paint time of the spike page was 17.7 ms, and the minimum was 14.1 ms.
* Bad, because it has only one thread, and it has no GPU path.

## More Information

* Spike results: [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers).
* The spike measured one page on one host. M5 measures again with more pages on HATOS hardware. If `vello_cpu` is slower there, write a new ADR.
* This ADR closes the open question about the CPU renderer in [PRD-0001](PRD-0001-ECHeeweb-Browser) when it is `accepted`.
* Plan: [Plan-Headless-MVP](Plan-Headless-MVP), task M0.4.
* Related: [ADR-0005](ADR-0005-GUI-Framework-Iced) (the iced CPU renderer on HATOS), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [ADR-0007](ADR-0007-Engine-Assembly-Blitz).
