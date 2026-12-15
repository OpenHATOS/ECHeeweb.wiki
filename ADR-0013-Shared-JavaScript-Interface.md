# ADR-0013: Use one JavaScript interface for Boa and Boacam

- **Status:** proposed
- **Date:** 2026-12-15
- **Decision-makers:** ECHeeweb maintainers, decision pending
- **Consulted:** none
- **Informed:** contributors, through the repository

## Context and Problem Statement

[ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes) selects Boa for the two browser modes.
[ADR-0011](ADR-0011-Maintained-Boa-Forks) describes the two forks.
The [Boacam plan](Plan-Boacam) specifies a new engine in Rust.
How can the browser compare two engines without a change to the document or the automation protocols?

## Decision Drivers

* The window and the headless browser need the same script behavior.
* The browser controls access to the DOM, storage, files and network.
* The HATOS build needs pure Rust code and CPU support.
* The team needs repeatable evidence before a change to the default engine.

## Considered Options

* One interface in `echeeweb-js` with a private adapter for each engine
* Different script code for each browser mode
* Boacam as the default from the start

## Decision Outcome

The proposal selects one interface in `echeeweb-js`.
Each document has its own realm on the page thread.
The adapter owns engine values, roots, limits and the job queue.
The browser supplies the host and controls the lifetime of the realm.
A script task includes a job checkpoint, even after an exception.
The original script exception takes priority over a checkpoint error.
A module request cannot run as a classic script.
The browser retains control of module sources and origin policy.

Keep Boa as the default until the release audit and the cutover decision.
Use an explicit engine selection for the comparison tests.
If the selected engine cannot run a case, report the failure without a switch to a different engine.
This proposal leaves ADR-0012 and ADR-0011 in force.
Review ADR-0012 at cutover and ADR-0011 at retirement.

### Consequences

* The browser can use the same host and test cases with the two engines.
* The team maintains two adapters until the end of the rollback period.
* A change to the interface needs tests for each available engine.

### Confirmation

1. Compare case IDs, typed values, event order and exceptions across three runs in each browser mode.
2. Check realm isolation, root lifetimes, job checkpoints, execution limits and debugger events.
3. Repeat the tests with Boacam when it can execute browser scripts.
4. Check the HATOS build and the native dependency report.
5. Verify the release evidence and rollback procedure before a change to the default.

## Pros and Cons of the Options

### One interface in echeeweb-js

* Good, because the browser can compare engines with the same host.
* Bad, because each change to the contract can affect the two adapters.

### Different script code for each browser mode

* Good, because each mode can change independently.
* Bad, because different host behavior can hide an engine defect.

### Boacam as the default from the start

* Good, because the browser would need only one adapter.
* Bad, because the replacement cannot yet execute the complete browser suite.
* Bad, because the team would lose the Boa rollback path.

## More Information

* [Shared browser lifecycle](RFC-0005-Shared-Browser-Lifecycle-And-Packaging) and [HATOS platform](ADR-0006-HATOS-Is-The-First-Class-Platform)
* [Adapter issue](https://github.com/OpenHATOS/ECHeeweb/issues/85) and [original interface task](https://github.com/OpenHATOS/ECHeeweb/issues/44)
* [Baseline results](https://github.com/OpenHATOS/ECHeeweb/issues/84#issuecomment-7723252454) and [browser checks](https://github.com/OpenHATOS/ECHeeweb/issues/93)
* [Release audit](https://github.com/OpenHATOS/ECHeeweb/issues/96), [cutover](https://github.com/OpenHATOS/ECHeeweb/issues/97) and [retirement](https://github.com/OpenHATOS/ECHeeweb/issues/98)
