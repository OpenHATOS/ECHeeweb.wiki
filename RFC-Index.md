# RFC index

Every design proposal (RFC), in number order.

An RFC is added when a design needs review before the code is written.
See `docs/templates/RFC-Template.md` in the repository.

The numbers RFC-0002, RFC-0003 and RFC-0004 are reserved for the DOM bindings ([#49](https://github.com/OpenHATOS/ECHeeweb/issues/49)), the BiDi subset ([#51](https://github.com/OpenHATOS/ECHeeweb/issues/51)) and the MCP tools ([#60](https://github.com/OpenHATOS/ECHeeweb/issues/60)).

| Number | Title | Status | Summary |
|--------|-------|--------|---------|
| [RFC-0001](RFC-0001-Headless-Engine-Architecture) | Headless engine architecture | superseded by RFC-0005 | Eight crates, dependency rules, one thread for each browsing context, one network path. |
| [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging) | Shared browser lifecycle and workstation packaging | accepted | One page engine and one frame path for the window, the CLI, BiDi and MCP. Two builds from one source. |
