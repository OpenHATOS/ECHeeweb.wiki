# ADR-0010: Vendor the third-party crates that ECHeeweb must change

- **Status:** superseded by [ADR-0011](ADR-0011-Maintained-Boa-Forks)
- **Date:** 2026-12-10
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

Sometimes a published crate cannot go in the ECHeeweb build without a change. The first case is Boa 0.22.0. It pins its ICU4X dependencies with `~2.3`, and Parley 0.14, which Blitz uses, needs ICU4X `^2.4`. Cargo cannot resolve the graph ([Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings)).

The Confirmation of [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP) says: do not put a `[patch]` entry in the code repository, and write a new ADR if upstream does not change the pin. How does ECHeeweb use a third-party crate that needs a change?

## Decision Drivers

* The build must work now. Task M2.1 needs Boa and Blitz in one build.
* Each change to third-party code must be visible and easy to review.
* The license of the third-party code must stay correct.
* The code must not depend on a fork in a separate repository that can change or go away.
* A later return to the published crate must be easy.

## Considered Options

* Vendored copies in `vendor/`, with the package name `echeeweb-<original name>`
* A `[patch.crates-io]` entry in the workspace `Cargo.toml`, with copies in the repository
* A fork of the upstream repository, used as a git dependency
* Wait for upstream to make a release

## Decision Outcome

Chosen option: "Vendored copies in `vendor/`, with the package name `echeeweb-<original name>`", because the maintainer selected it, and because it makes each change visible in the repository with no dependency on another repository.

The rules:

- Vendor a crate only when a change is necessary and the published crate cannot be used.
- Name the package `echeeweb-<original crate name>`, for example `echeeweb-boa_engine`. Keep the library name of the original crate, so that code and macros use the same paths.
- Put the copy in `vendor/<package name>/`. The folder is excluded from the workspace.
- Keep the license of the original crate and its license files. Set `publish = false`.
- Add a `VENDORED.md` file to each folder: the source, the version, the SHA-256 of the `.crate` file, the reason, and the full diff.
- Change as little as possible. Prefer a change to `Cargo.toml` only.
- Depend on the copy with an exact version and a path, and rename it to the original name.

### Consequences

* Good, because the build works now, with no wait for upstream.
* Good, because the diff of each change is in `VENDORED.md` and in the git history.
* Good, because the package name shows that the code is a changed copy, and `cargo tree` shows it.
* Bad, because Renovate does not update path dependencies. A person must look at each vendored crate when upstream makes a release.
* Bad, because the copies add size to the repository. The two Boa crates are 8.2 MB.
* Bad, because a security fix in upstream does not come in automatically. `cargo deny check advisories` checks the crate name and version, so a vendored copy with a new name can miss an advisory.

### Confirmation

* `cargo xtask crate-rules` treats `echeeweb-boa_*` and `echeeweb-blitz-*` as the same family as `boa_*` and `blitz-*`.
* `cargo deny` checks the license of each vendored crate. A path dependency without an exact version fails the `wildcards` ban.
* `cargo xtask native-check` checks the vendored crates as dependencies.
* A review of each pull request that changes `vendor/` compares the change with `VENDORED.md`.
* When upstream Boa removes the `~2.3` pins, remove the vendored copies and use the published crates again.

## Pros and Cons of the Options

### Vendored copies in `vendor/`, with the package name `echeeweb-<original name>`

* Good, because the change and its reason are in the repository.
* Good, because the new name prevents confusion with the published crate.
* Neutral, because the library name stays the same, so the code that uses the crate does not change.
* Bad, because advisories and Renovate do not follow the new name.

### A `[patch.crates-io]` entry, with copies in the repository

The spike used this method.

* Good, because the package name stays the same, so advisories still match.
* Bad, because a `[patch]` entry changes the crate for all dependents without a visible name. ADR-0009 does not permit it in the code repository.
* Bad, because Cargo ignores a patch with a different version, with only a warning.

### A fork as a git dependency

* Good, because changes can go to upstream as a pull request from the fork.
* Bad, because the build depends on another repository, and the `sources` check of `cargo deny` must allow it.
* Bad, because the diff is not in the ECHeeweb repository.

### Wait for upstream

* Good, because ECHeeweb then has no copies.
* Bad, because task M2.1 cannot start, and there is no date for a release.

## More Information

* The vendored crates: `vendor/echeeweb-boa_engine` and `vendor/echeeweb-boa_parser`, commit [4aa2fd3](https://github.com/OpenHATOS/ECHeeweb/commit/4aa2fd3). The rules are also in `vendor/README.md`.
* Related: [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [RFC-0001](RFC-0001-Headless-Engine-Architecture), [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings).
* A request to Boa upstream to change the pins stays useful. It needs the approval of the maintainer.
* [ADR-0011](ADR-0011-Maintained-Boa-Forks) supersedes this ADR. It keeps the general rules and names the Boa forks `echeeweb_engine` and `echeeweb_parser`.
