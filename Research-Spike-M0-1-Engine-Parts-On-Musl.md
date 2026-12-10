# Research: Spike M0.1, engine parts on static musl

- **Status:** research
- **Date:** 2026-12-10
- **Related:** [Plan-Headless-MVP](Plan-Headless-MVP) (task M0.1), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options)

This page gives the result of spike M0.1. The spike builds `html5ever`, Stylo and Taffy into one static binary for `x86_64-unknown-linux-musl`. Then it runs `cargo xtask native-check` on the result.

## 1. Result

The three crates build into one static binary for `x86_64-unknown-linux-musl`. The dependency tree has no native code. The native-code check gives two false results, and section 4 gives the fix for each one.

## 2. Method

1. Make a scratch Cargo workspace, outside the ECHeeweb repository. Copy `xtask`, `native-exceptions.toml`, `deny.toml` and `rust-toolchain.toml` into it.
2. Add one crate with these dependencies: `html5ever` 0.40.1, `markup5ever` 0.40.0, `stylo` 0.25.0 and `taffy` 0.16.1. All features are the defaults.
3. Write a binary that uses each crate:
   - `html5ever`: tokenize a short document and count the start tags.
   - Taffy: compute the layout of a flex row with two children.
   - Stylo: make a `SharedRwLock` and refer to `ComputedValues`, so that the crate links.
4. Build with Rust 1.100.1, the pin of the repository, for `x86_64-unknown-linux-musl`, with debug information off.
5. Run the binary, `cargo xtask native-check`, `cargo deny check` and `cargo tree`.

The binary does not parse a style sheet with Stylo. A style sheet parse needs a device and other setup. Spike M0.2 does this work.

## 3. Measurements

| Item | Value |
|---|---|
| Build time, debug, 4 cores, no cache | 1 minute 54 seconds |
| Size of the build output folder | 612 MB |
| Binary type | ELF 64-bit, static-pie, x86-64 |
| Binary size, debug, not stripped | 6.5 MB |
| Packages in the normal dependency tree for the musl target | 172 |
| `cargo deny check licenses bans sources` | Pass. Two duplicate-version warnings, `syn` and `synstructure` |
| Native packages that resolve (`-sys`, `cc`, `cmake`, `bindgen`, `pkg-config`) | None |

The binary output was correct:

```
html5ever start tags: 3
taffy child b width: 300
stylo linked: style::properties::generated::ComputedValues
```

## 4. Results of the native-code check

The first run of `cargo xtask native-check` gave 19 problems. All problems come from two crates and from one rule of the shipped crate. No problem is native code.

| Crate | Signal | Fact | Decision |
|---|---|---|---|
| `rayon-core` 1.13.0 | `links = "rayon-core"` | The `links` key only makes sure that one build has one version of the crate. The crate has no native code. | False result. Add a `[[not-native]]` entry. |
| `stylo` 0.25.0 | `links = "servo_style_crate"`, and a build dependency on `bindgen` | The `links` key is a marker for one version only. `bindgen` is an optional build dependency of the `gecko` feature. It does not resolve: `cargo tree -i bindgen` finds no package. | False result. Add a `[[not-native]]` entry, or fix the check (see below). |
| `windows-sys` 0.61.2 | Name ends in `-sys`, in the tooling graph for the Windows targets | This dependency comes from `xtask`, not from the engine crates. It is in the tooling graph only. | Add a `tooling` entry when the engine crates go into the repository. |

**Fix for the check.** The check reads the declared build dependencies of each package, also the optional ones that are not on. Thus `stylo` is flagged for `bindgen`, but `bindgen` is not in the build. A better rule reads only the build dependencies that are in the resolved graph (`resolve.nodes` in `cargo metadata`). Then a real `bindgen` dependency is still caught, and the `not-native` entry for `stylo` covers only its `links` key. Task M1.1 of the plan makes this change. Commit [b3c0a51](https://github.com/OpenHATOS/ECHeeweb/commit/b3c0a51) made the change on 2026-12-10.

The shipped crate of the spike also did not inherit the workspace lints at first. This was a fault of the spike, not of the engine crates.

## 5. Effect on the plan

- The pure-Rust rule does not block Stylo, `html5ever` or Taffy on musl.
- Task M1.1 adds these items to the repository: the check fix of section 4, the `[[not-native]]` entries, and a `tooling` entry for `windows-sys` if the check still reports it.
- The build output is large. The development host had less than 4 GB of free disk at the time of this spike. Spikes M0.2 and M0.4 add more crates, so they need more free disk.

## 6. Spike code

The spike workspace is a local scratch repository. It is not published. Its lock file pins the versions in section 2.
