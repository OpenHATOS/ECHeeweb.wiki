# ADR-0011: Maintain the Boa engine and parser as ECHeeweb forks

- **Status:** accepted
- **Date:** 2026-12-11
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[ADR-0010](ADR-0010-Vendored-Crates-With-Changes) vendors `boa_engine` and `boa_parser` 0.22.0 in `vendor/`, because the ICU4X pins of Boa do not agree with Parley 0.14. ADR-0010 gives the package name `echeeweb-<original name>`, for example `echeeweb-boa_engine`.

At this time, the two crates are more than a temporary copy. ECHeeweb changes them, reviews upstream releases for them, and connects the engine fork to the parser fork by path. The integrated preview uses them in the window and in the headless CLI ([ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes)). Which names identify these forks, and which rules apply to them?

## Decision Drivers

* A person who reads `Cargo.lock` or `cargo tree` must see that the code is an ECHeeweb fork and not the published Boa crate.
* The Boa code and the Boa macros must compile with no change to their paths.
* The license and the attribution of the Boa project must stay correct.
* The engine fork and the parser fork must change together.
* The rules of ADR-0010 for other vendored crates must stay applicable.

## Considered Options

* Two named forks: `echeewb_engine` and `echeeweb_parser`, with the library names `boa_engine` and `boa_parser`
* Keep the ADR-0010 names `echeeweb-boa_engine` and `echeeweb-boa_parser`
* Move the forks to a different repository in the OpenHATOS organization

## Decision Outcome

Chosen option: "Two named forks", because the maintainer selected it in commit [7924e1d](https://github.com/OpenHATOS/ECHeeweb/commit/7924e1d). The package names identify the forks, and the library names keep the Boa paths.

The rules:

- The engine fork is the package `echeewb_engine` in `vendor/echeewb_engine/`. Its library name is `boa_engine`.
- The parser fork is the package `echeeweb_parser` in `vendor/echeeweb_parser/`. Its library name is `boa_parser`.
- The engine fork uses the parser fork by path, with the exact version `=0.22.0`.
- ECHeeweb crates rename the engine fork to `boa_engine` in their dependency entry. Only `echeeweb-js` and the tooling crate `tools/compat-boa-shell` use it.
- Each fork keeps `Unlicense OR MIT`, the upstream license files, and a `VENDORED.md` file. This file gives the upstream commit, the SHA-256 of the `.crate` file, the reason, and the full diff.
- When upstream Boa makes a release or a security correction, examine the two forks together. Record the new upstream revision and the local changes in each `VENDORED.md`.

This ADR supersedes ADR-0010. The general rules of ADR-0010 stay the same, and this ADR repeats them here. They apply to the Boa forks and to all other vendored crates:

- Vendor a crate only when a change is necessary and the published crate cannot be used.
- Name a new vendored package `echeeweb-<original crate name>`. Keep the library name of the original crate, so that code and macros use the same paths. The two Boa forks keep the names above.
- Put the copy in `vendor/`. The folder is excluded from the workspace.
- Keep the license of the original crate and its license files. Set `publish = false`.
- Add a `VENDORED.md` file to each folder: the source, the version, the SHA-256 of the `.crate` file, the reason, and the full diff.
- Change as little as possible. Prefer a change to `Cargo.toml` only.
- Depend on the copy with an exact version and a path, and rename it to the original name.

### Consequences

* Good, because `Cargo.lock` and `cargo tree` show the fork names, and the source code continues to use `boa_engine` and `boa_parser`.
* Good, because one review covers the two forks and their upstream revision.
* Bad, because the package names of the forks do not use the `echeeweb-<original name>` pattern of ADR-0010. A new contributor must read this ADR or `vendor/README.md` to find the forks.
* Bad, because the engine package name `echeewb_engine` and the parser package name `echeeweb_parser` do not use the same prefix. A search for `echeeweb_` does not find the engine fork.
* Bad, because `cargo deny check advisories` does not match Boa advisories to the fork names. A person must examine the Boa advisories by hand.

### Confirmation

* `vendor/README.md` lists the two forks, their upstream crates and their `VENDORED.md` files.
* `cargo deny` checks the license of each fork. It fails for a path dependency with no exact version.
* `cargo xtask native-check` checks the forks as dependencies.
* A review of each change to `vendor/` compares the change with the `VENDORED.md` file of that fork.

## Pros and Cons of the Options

### Two named forks

* Good, because the names identify the maintained forks.
* Good, because the library names do not change, so the Boa macros compile.
* Bad, because the names do not follow ADR-0010.

### Keep the ADR-0010 names

* Good, because one naming rule applies to all vendored crates.
* Bad, because the names identify a temporary copy, not a fork that ECHeeweb maintains.

### A different repository

* Good, because changes can go to upstream as a pull request from the fork.
* Bad, because the build depends on another repository, and the `sources` check of `cargo deny` must permit it. ADR-0010 rejected this option for the same reason.

## More Information

* Commit: [7924e1d](https://github.com/OpenHATOS/ECHeeweb/commit/7924e1d). Rules in the repository: `vendor/README.md`.
* This ADR supersedes [ADR-0010](ADR-0010-Vendored-Crates-With-Changes). It keeps the general rules of ADR-0010 and changes the names of the Boa forks.
* Related: [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP), [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes), [Plan-Integrated-MVP](Plan-Integrated-MVP), [Plan-Boacam](Plan-Boacam), [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings).
* Boa source: <https://github.com/boa-dev/boa>.
