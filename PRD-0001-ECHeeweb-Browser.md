# PRD-0001: ECHeeweb browser

- **Status:** draft
- **Date:** 2026-12-11
- **Owner:** Kerry Hatcher (maintainer)
- **Reviewers:** to be named
- **Related:** [ADR-0001](ADR-0001-License-MIT-Or-Apache-2.0), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0003](ADR-0003-Zorva-Integration-Is-Optional-And-Local), [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0005](ADR-0005-GUI-Framework-Iced), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [Research-Automation-Protocols](Research-Automation-Protocols), [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options), [Plan-Integrated-MVP](Plan-Integrated-MVP), [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging), [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

ECHeeweb is a free, open-source, cross-platform web browser written in
Rust. It protects privacy and security by default. It gives website
developers tools inside the browser. It gives automation and test engineers
an optional API server, an optional MCP server, a headless mode, and
Playwright compatibility. The result is a daily browser that its user can
inspect, and that developers and test engineers can use without a private
protocol.

## 2. Press release

Not applicable. This PRD defines the product as a whole. A press release
is written when a first release is planned.

## 3. Problem

Most browsers that are free of charge collect data, show advertising, or
include tracking that the user cannot turn off. Developer tools and
automation are often tied to one vendor's private protocol. Browsers that
are open source are often large forks of other browsers, which are hard to
inspect. Small organizations and private users need a browser that they
can check and trust.

## 4. Users

| User | Necessary task | Problem at this time |
|------|------|-----------------|
| Private user | Browse the web every day with privacy and security | Default settings collect data, or the user must find and change many settings |
| Website developer | Inspect and debug a site in the browser | Tools need an extra program, or they do not show what the page sends |
| Test and CI/CD engineer | Run browser tests in headless mode, with Playwright or an API | Automation needs a private protocol, or it cannot run without a display |
| Administrator of a small organization | Check that a browser follows the organization policy | Browsers that are inspectable are hard to set up for a small team |

## 5. Goals and non-goals

### Goals

- Give the private user a browser that is private and secure by default.
- Give the website developer inspection tools inside the browser.
- Give the test engineer automation that uses open standards.
- Keep the browser inspectable, in pure Rust, with a checked register of native code.
- Run first on HATOS, and also on Linux, Windows and macOS.

### Non-goals

- A fork of Chromium or Firefox.
- An advertising or data business model.
- Hidden automation or remote control.
- Features that need a hosted service.

## 6. Requirements

### 6.1 Functional requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| PRD-0001-R1 | When the browser starts for the first time, the browser SHALL apply privacy and security settings that are on by default. | must have |
| PRD-0001-R2 | The browser SHALL block known tracking requests by default. | must have |
| PRD-0001-R3 | The browser SHALL make no network request that the user or the loaded page did not cause. | must have |
| PRD-0001-R4 | The browser SHALL NOT send telemetry, crash reports or update checks by default. | must have |
| PRD-0001-R5 | Where an optional feature changes privacy or security, the browser SHALL show a setting that describes the effect of the feature. | must have |
| PRD-0001-R6 | The browser SHALL provide developer tools in its user interface for the page, the network, the storage and the scripts. | must have |
| PRD-0001-R7 | The browser SHALL NOT start the API server, the MCP server or the automation endpoints unless the user sets an explicit flag or setting. | must have |
| PRD-0001-R8 | When the automation endpoints start, the browser SHALL bind them to the loopback address and SHALL require a token or a socket permission. | must have |
| PRD-0001-R9 | Where the API server is enabled, the browser SHALL offer browser control through an open protocol. | should have |
| PRD-0001-R10 | Where the MCP server is enabled, the browser SHALL offer browsing tools through the Model Context Protocol. | should have |
| PRD-0001-R11 | When the browser starts in headless mode, the browser SHALL run without a visible window and SHALL NOT enable the automation endpoints unless the user sets them explicitly. | must have |
| PRD-0001-R12 | Where automation is enabled, the browser SHALL support the minimum set of Playwright-compatible commands that a later RFC defines. | should have |
| PRD-0001-R13 | The browser SHALL work on a system where Zorva is not installed. | must have |
| PRD-0001-R14 | When Zorva is installed on the same system, the browser SHALL detect it at run time, SHALL use only local communication with it, and SHALL show the user the integration with an option to disable it. | could have |

### 6.2 Quality requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| PRD-0001-Q1 | The browser SHALL start and browse without a connection to any ECHeeweb service. | must have |
| PRD-0001-Q2 | The browser SHALL run on HATOS on x86-64 hardware without a GPU, with the CPU rendering path. | must have |
| PRD-0001-Q3 | The browser SHALL run on Linux, Windows and macOS. | should have |
| PRD-0001-Q4 | The browser SHALL validate the TLS certificate of each secure connection. | must have |
| PRD-0001-Q5 | The browser SHALL build its shipped binaries from Rust code, except for the native-code exceptions in `native-exceptions.toml`. | must have |
| PRD-0001-Q6 | The browser SHALL use only dependencies whose licenses are in the allowlist of `deny.toml`. | must have |

## 7. Mission alignment

- **Client without a server:** The browser works alone. No feature needs an
  ECHeeweb server or an account.
- **Self-hosting:** Not applicable. ECHeeweb has no server of its own.
- **Transparency to the device user:** The user sees each optional feature
  in a setting. Automation shows a visible state while it runs.
- **License zone:** All code is MIT OR Apache-2.0. The native-code
  exceptions are listed in the register.

## 8. User experience

Steps for the private user to see the privacy settings:

1. Open the settings page of the browser.
2. Open the privacy and security section.
3. Read the description of each setting.
4. Change a setting, if needed.

Steps for the test engineer to run a headless test:

1. Start the browser with the headless flag.
2. Start the automation endpoint with its token.
3. Connect the test runner to the loopback address.
4. Stop the browser when the test ends.

## 9. Success measures

| Measure | Target | How to measure |
|---------|--------|----------------|
| Network requests without a user or page cause | None | Capture network traffic in default mode |
| Native-code entries without a tracking issue | None | `cargo xtask native-check` |
| Startup on HATOS | Works on x86-64 hardware without a GPU | Test on a HATOS image |

## 10. Release plan

No release date is set. The engine and GUI direction is decided in
[ADR-0004](ADR-0004-Engine-Built-From-Servo-Components) and
[ADR-0005](ADR-0005-GUI-Framework-Iced). The repository bootstrap is
described in [Plan-Repository-Bootstrap](Plan-Repository-Bootstrap).

The first release is an experimental preview for x86-64. The plan is
[Plan-Integrated-MVP](Plan-Integrated-MVP), and the design is
[RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging). The earlier
[Plan-Headless-MVP](Plan-Headless-MVP) is prior work.

The preview scope:

- A window with tabs, address entry, back, forward, reload, link
  selection, scroll and basic form input.
- A headless CLI that writes a PNG or the DOM.
- A WebDriver BiDi subset and an MCP subset. Each starts only with its
  flag (PRD-0001-R7, PRD-0001-R8).
- Tracker blocking, cookies in memory only, and no cookies on subresource
  requests.
- Page scripts with Boa, off by default.

The preview does not satisfy these requirements: PRD-0001-R5 (no settings
page), PRD-0001-R6 (no developer tools), PRD-0001-R12 (no Playwright
target) and PRD-0001-R14 (no Zorva integration). The preview has no
sandbox. Thus it is for trusted pages only.

The work that remains before the preview release: the script time limit,
the network privacy test, the security review, fuzz tests, a test on
HATOS, and the release files (checksums, licenses and the native report).
[Plan-Integrated-MVP](Plan-Integrated-MVP), step 5, lists the issues.

## 11. Risks

| Risk | Effect | Mitigation |
|------|--------|------------|
| Native exceptions (SpiderMonkey, GStreamer) grow in number | The pure-Rust goal is weakened | Each exception has an issue and a planned replacement in the register |
| CPU rendering is too slow on HATOS | Pages render slowly | Measure early, and keep the GPU path as an option where a GPU exists |
| Automation protocols change | Playwright compatibility breaks | Track the protocol versions in the research pages |

## 12. Open questions

- Which Playwright version is the first compatibility target? Owner: Kerry Hatcher.
- Closed: the CPU renderer is `vello_cpu`. See [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu).
- Who reviews this PRD before it is approved? Owner: Kerry Hatcher.
