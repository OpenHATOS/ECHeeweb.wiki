# ADR-0003: Zorva integration is optional and local

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** Kerry Hatcher
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

ECHeeweb can run on the same system as Zorva, the device management suite of the same project family. On that system, some extra functions are useful. ECHeeweb must still work alone. This ADR records only the boundary of the integration. The integration protocol is not designed here.

## Decision Drivers

* ECHeeweb must work with no Zorva installed
* The user must see and control any integration
* No server of ECHeeweb or Zorva may be needed for the integration
* Each integration path must be a small, local boundary

## Considered Options

* Option 1: The integration is required for the browser to run
* Option 2: The integration is optional, detected at run time, and local only
* Option 3: No integration at all

## Decision Outcome

Chosen option: "Option 2", because it gives extra functions on systems with Zorva, and it keeps the browser working alone. This ADR is proposed. It becomes accepted when the maintainer approves it.

### Consequences

* Good, because ECHeeweb has no hard dependency on Zorva.
* Good, because the user can see and disable the integration.
* Good, because the integration uses only the local system.
* Bad, because the extra functions must be tested with and without Zorva.

### Confirmation

Each feature that uses the integration has a test that runs without Zorva. Review checks that each integration is off or visible to the user.

## Pros and Cons of the Options

### Option 1: Required integration

* Good, because one configuration is supported.
* Bad, because the browser cannot run alone.
* Bad, because it breaks [PRD-0001](PRD-0001-ECHeeweb-Browser) requirement R13.

### Option 2: Optional, local, detected at run time

* Good, because the browser works alone and gains extra functions with Zorva.
* Good, because the user controls the integration.
* Neutral, because each function needs a second test path.

### Option 3: No integration

* Good, because the browser is simpler, and it has no second path.
* Bad, because the extra functions are not available.

## More Information

* Requirement PRD-0001-R13 and PRD-0001-R14 cover this decision.
* The integration protocol is a separate design. It is not part of this ADR.
* Related: [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register).
