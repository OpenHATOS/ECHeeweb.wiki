# ADR-0001: License the code under MIT OR Apache-2.0

- **Status:** accepted
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

The repository started with the GNU General Public License version 2 (GPL-2.0). ECHeeweb is a browser. Embedders, test tools and other Rust projects must be able to reuse its crates. A GPL-2.0 license limits that reuse. The project must choose one license for all code.

## Decision Drivers

* Reuse of the crates by other Rust projects
* Compatibility with the Rust ecosystem, where most crates use MIT or Apache-2.0
* Simple terms for contributors and users
* No copyleft obligation that changes the license of a user's own code

## Considered Options

* Keep GPL-2.0
* MIT OR Apache-2.0
* MPL-2.0 for all code

## Decision Outcome

Chosen option: "MIT OR Apache-2.0", because it lets other Rust projects reuse each crate, and it matches the licenses that most Rust crates use. The documentation content is licensed under CC BY 4.0, as described in the repository README.

### Consequences

* Good, because other projects can embed and reuse the crates.
* Good, because the license matches the Rust ecosystem.
* Good, because the dependency allowlist in `deny.toml` is simple to check.
* Bad, because a company can take the code and not share its changes. This is accepted for a browser that is meant for wide use.

### Confirmation

Each change to the repository is checked with `cargo deny check`. The check uses the allowlist in `deny.toml`. The repository contains `LICENSE-MIT` and `LICENSE-APACHE`, and no GPL text.

## Pros and Cons of the Options

### Keep GPL-2.0

The current license. It requires that derived work is also GPL-2.0.

* Good, because it gives strong copyleft protection for the code.
* Bad, because other Rust projects cannot easily reuse the crates.
* Bad, because the GPL-2.0 license does not match most Rust crates.

### MIT OR Apache-2.0

The user chooses either license. This is the usual Rust practice.

* Good, because it allows reuse in both open-source and closed projects.
* Good, because the Apache-2.0 license gives an explicit patent grant.
* Neutral, because derived work need not be shared.

### MPL-2.0 for all code

A file-level copyleft license.

* Good, because changes to ECHeeweb files stay open.
* Neutral, because it is accepted by `deny.toml`, but it is not the common Rust choice.
* Bad, because it makes embedding more complex than the MIT OR Apache-2.0 option.

## More Information

* The decision that the Servo and Stylo crates use MPL-2.0 is in ADR-0004. MPL-2.0 remains in the allowlist for that reason.
* Related: [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [PRD-0001](PRD-0001-ECHeeweb-Browser).
