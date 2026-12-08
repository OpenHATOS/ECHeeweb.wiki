# ADR-0002: Pure-Rust policy and native-code register

- **Status:** accepted
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

ECHeeweb aims to keep the browser in Rust. Some parts of the web platform are only available as C or C++ libraries. A dependency can add native code without anyone noticing. The project must therefore decide how native code is allowed, recorded and checked.

## Decision Drivers

* The browser must be inspectable, with no hidden native code
* Some native code has no usable Rust replacement yet
* The rule must be checked by a tool, not only by review
* The record must stay in step with the real dependency tree

## Considered Options

* A: Copy the Zorva approach. Keep one register file in the repository, and check it in CI
* B: Keep the register as a wiki page
* C: Split the repository into several workspaces, one for each license zone

## Decision Outcome

Chosen option: "A", because the register file is in the repository, so CI can check it against `Cargo.lock` and the per-target dependency graph. Option B cannot be checked by CI, and the wiki has only one version. Option C is not needed, because ECHeeweb has one license.

The policy has these parts:

* Shipped code uses no C, C++ or assembly built from source, and no bindings to non-OS native libraries, unless there is an exception.
* OS-level bindings are allowed and listed as `platform-api`. They need no issue.
* An exception is an entry in `native-exceptions.toml`. It needs a `native-exception` issue, and the entry is added in the commit that adds the dependency.
* Build tooling and tests are out of scope. Their native code is listed as `tooling`.
* `cargo xtask native-check` checks the register against each supported target. `cargo xtask native-report` writes the page `reference/native-code` from the register.

The tracked exceptions at the time of this decision are:

* SpiderMonkey (`mozjs`): [issue #2](https://github.com/OpenHATOS/ECHeeweb/issues/2)
* GStreamer: [issue #3](https://github.com/OpenHATOS/ECHeeweb/issues/3)

Their register entries are added with the dependencies.

### Consequences

* Good, because each native part has a visible entry and an issue.
* Good, because CI fails when native code enters the shipped graph without an entry.
* Good, because the generated page stays in step with the register.
* Bad, because the heuristics do not find every native part. Reviewers must still check new dependencies.
* Bad, because each new exception adds work to the tracking issues.

### Confirmation

CI runs `cargo xtask native-check` and `cargo xtask native-report --check`. Both fail when the register and the dependency graph do not agree. Clippy, in `clippy.toml`, blocks `std::process::Command::new` in shipped code.

## Pros and Cons of the Options

### A: Register file in the repository, checked in CI

* Good, because CI can compare the register with the real dependency graph.
* Good, because the register and the code change in the same commit.
* Neutral, because the file is a little more work to update than a wiki page.
* Bad, because the wiki page is not the single place for the policy text.

### B: Register as a wiki page

* Good, because it matches the rule that plans and records go in the wiki.
* Bad, because CI cannot read the wiki.
* Bad, because the wiki has one version, and it can drift from the code.

### C: Several workspaces, one for each license zone

* Good, because a license boundary is enforced by the build layout.
* Bad, because ECHeeweb has one license, so the split adds no value.
* Bad, because the split adds build work without a clear benefit.

## More Information

* The register format is TOML, read with `serde` and `toml`. A human-readable page is generated from it.
* Issue template: `.github/ISSUE_TEMPLATE/native-exception.yml`, label `native-exception`.
* Related: [ADR-0001](ADR-0001-License-MIT-Or-Apache-2.0), [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [PRD-0001](PRD-0001-ECHeeweb-Browser), [Plan-Repository-Bootstrap](Plan-Repository-Bootstrap).
