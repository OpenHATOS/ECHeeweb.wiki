# Plan: Headless MVP on x86-64

- **Status:** superseded by [Plan-Integrated-MVP](Plan-Integrated-MVP)
- **Date:** 2026-12-10
- **Owner:** Kerry Hatcher (maintainer)
- **Related:** [PRD-0001](PRD-0001-ECHeeweb-Browser), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0004](ADR-0004-Engine-Built-From-Servo-Components), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [Research-Rendering-Engine-Options](Research-Rendering-Engine-Options), [Research-Automation-Protocols](Research-Automation-Protocols)

> **Note:** [Plan-Integrated-MVP](Plan-Integrated-MVP) replaces this plan. At this time, the first release has a window and a headless CLI with the same engine. [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging) supersedes RFC-0001, and [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes) supersedes ADR-0009. The issues of M1 to M5 stay open, and the integrated plan uses them. This page stays as the record of the M0 spikes and the task list.

This page gives the plan for the first minimum viable product (MVP) of ECHeeweb. The MVP is a headless browser for `x86_64-unknown-linux-musl`. It has no window and no GPU. Test and CI/CD engineers can control it with WebDriver BiDi or with MCP.

## 1. Intent

The repository has a placeholder binary only. The MVP makes the first useful browser from the engine parts that ADR-0004 selects.

The MVP proves these points:

- The engine parts of ADR-0004 build into one static binary for HATOS on x86-64.
- The binary loads a page, runs its scripts and makes an image of the page on the CPU.
- A test runner can control the binary through an open standard.
- The binary has no native code, other than `platform-api` entries in the register.

The headless MVP comes before the iced user interface of ADR-0005. Headless mode needs no display, so the HATOS compositor work of ADR-0006 does not block it.

## 2. Decisions for this plan

The maintainer made these decisions on 2026-12-10:

1. **JavaScript engine:** the MVP uses Boa behind the JavaScript engine trait. SpiderMonkey comes in a later milestone. ADR-0006 makes SpiderMonkey the default, so a new ADR records this change for the MVP (task M0.6).
2. **Automation:** the MVP has a subset of WebDriver BiDi and an MCP server on stdio. The Chrome DevTools Protocol (CDP) and Playwright compatibility come later.
3. **Location:** this plan is a wiki page.

## 3. Scope

### 3.1 In scope

- A command-line interface (CLI) with a headless mode: load a URL, then write a PNG image or the DOM.
- `http`, `https`, `file` and `data` URLs.
- HTML parse with `html5ever`, CSS style with Stylo, and block, inline, flex and grid layout.
- Text with fonts that are in the binary. The MVP does not read system fonts.
- Paint on the CPU to an image buffer, and PNG output.
- JavaScript with Boa: the scripts of the page, a core set of DOM interfaces, timers, events and `console`.
- A WebDriver BiDi server on a loopback WebSocket, with a token. Section 7 gives the methods.
- An MCP server on stdio. Section 8 gives the tools.
- In-memory cookies and storage. Each session starts empty and keeps no data on disk.
- A tracker blocklist in the binary, on by default.
- TLS with `rustls` and `rustls-rustcrypto`, with full certificate validation.

### 3.2 Out of scope

- The iced user interface and the developer tools user interface.
- SpiderMonkey, CDP, Playwright compatibility and the MCP HTTP transport.
- Media, WebGL, WebGPU, canvas, web workers, service workers and WebAssembly.
- Storage on disk, saved credentials and profiles.
- Process isolation of web content. The MVP runs in one process. Section 10 gives the risk.
- `aarch64-unknown-linux-musl` and the other targets of ADR-0006. CI keeps the build and the tests for the other targets green. The MVP does not test them as products.

### 3.3 Requirements that the MVP covers

| PRD requirement | How the MVP covers it |
|---|---|
| PRD-0001-R1, R4 | The defaults are private. The binary has no telemetry, no crash report and no update check. |
| PRD-0001-R2 | The blocklist in the binary blocks known trackers by default. |
| PRD-0001-R3, Q1 | The only network requests come from the page or from the command. Task M5.1 tests this. |
| PRD-0001-R7, R8, R11 | BiDi starts only with `--bidi`. It binds to loopback and needs a token. MCP starts only with `--mcp-stdio`. `--headless` alone starts no endpoint. |
| PRD-0001-R9, R10 | The BiDi subset and the MCP tools. |
| PRD-0001-Q2 | The binary runs on x86-64 without a GPU. |
| PRD-0001-Q4 | `rustls` validates each certificate. No option turns validation off. |
| PRD-0001-Q5, Q6 | `cargo xtask native-check` and `cargo deny check` pass in CI. |

PRD-0001-R6 (developer tools), R12 (Playwright), R14 (Zorva) and Q3 (other platforms as products) are not in the MVP.

## 4. Architecture

### 4.1 Crates

All crates are in `crates/`. The names are proposals. RFC-0001 sets them (task M0.7).

| Crate | Contents |
|---|---|
| `echeeweb` | The binary. CLI flags, startup and shutdown. |
| `echeeweb-net` | HTTP client, TLS, cookies, the blocklist and the fetch of each resource. |
| `echeeweb-engine` | DOM, style, layout and the page event loop. It wraps Blitz, or Servo crates, as M0.2 decides. |
| `echeeweb-js` | The JavaScript engine trait, the Boa backend and the DOM bindings. |
| `echeeweb-paint` | CPU paint to an RGBA buffer, and PNG output. |
| `echeeweb-fonts` | The fonts in the binary, and font selection. |
| `echeeweb-bidi` | The WebDriver BiDi server. |
| `echeeweb-mcp` | The MCP server on stdio. |

### 4.2 Data flow

1. The CLI, BiDi or MCP sends a navigate command to the engine.
2. `echeeweb-net` checks the URL against the blocklist, then fetches it.
3. `echeeweb-engine` parses the HTML. It fetches the style sheets, the scripts and the images through `echeeweb-net`.
4. `echeeweb-js` runs each script in document order, and the DOM changes.
5. The engine computes the style and the layout of the DOM.
6. `echeeweb-paint` paints the layout to a buffer on request, for a screenshot.
7. The engine sends the `DOMContentLoaded` and `load` events to the page and to the automation clients.

### 4.3 Traits

ADR-0006 puts each platform service behind a trait. The MVP defines these traits:

- `JsEngine`: one Boa backend in the MVP. SpiderMonkey adds a second backend later.
- `Rasterizer`: one CPU backend. M0.4 selects `vello_cpu` or `tiny-skia`.
- `FontSource`: one backend for fonts in the binary. A system font backend comes later.
- `Surface`: one headless backend that holds a buffer in memory. The iced backend comes with the user interface.

### 4.4 Async runtime

The MVP uses `tokio` for network and protocol I/O. The page event loop runs on one thread for each browsing context. Boa is not `Send`, so each JavaScript context stays on its thread.

## 5. Milestones

Each milestone ends with a release on GitHub of a static binary for `x86_64-unknown-linux-musl`. Each task gives a size: S (days), M (one to two weeks) or L (more than two weeks). The plan has no dates.

### Progress

The milestones are on GitHub: [M0](https://github.com/OpenHATOS/ECHeeweb/milestone/1), [M1](https://github.com/OpenHATOS/ECHeeweb/milestone/2), [M2](https://github.com/OpenHATOS/ECHeeweb/milestone/3), [M3](https://github.com/OpenHATOS/ECHeeweb/milestone/4), [M4](https://github.com/OpenHATOS/ECHeeweb/milestone/5) and [M5](https://github.com/OpenHATOS/ECHeeweb/milestone/6). Each task has one issue. The table shows the state on 2026-12-10.

| Milestone | State | Done | Open |
|---|---|---|---|
| M0 | Done | All 7 tasks. ADR-0007, ADR-0008, ADR-0009, ADR-0010 and RFC-0001 are accepted. | None |
| M1 | In progress | M1.1, M1.2 and M1.3. The net crate has no zstd (see below). | M1.2a, M1.4 to M1.7 |
| M2 | Not started | None | M2.1 to M2.7 |
| M3 | Not started | None | M3.1 to M3.9 |
| M4 | Not started | None | M4.1 to M4.4 |
| M5 | Not started | None | M5.1 to M5.7 |

Issue numbers: M0 tasks are #29 to #35. M1 tasks are #36 to #43. M2 tasks are #44 to #50. M3 tasks are #51 to #59. M4 tasks are #60 to #63. M5 tasks are #64 to #70.

**Gap in M1.2.** The plan asks for `zstd` content decoding with `ruzstd`. The `echeeweb-net` crate decodes `gzip`, `deflate` and `br` only. The work is tracked as M1.2a, issue #38.

**Pull requests.** PR #28 (brotli 9) is open and its checks pass. PR #27 (a windowed MVP) needs to conform to RFC-0001 before it merges. The work is tracked in issue #71.

**Update on 2026-12-11.** Commit [af3ac75](https://github.com/OpenHATOS/ECHeeweb/commit/af3ac75) puts the window and the headless preview on `main`. It does the work of M1.4 to M1.6 and parts of M2, M3 and M4 in a first form. The issues stay open until their tests are complete. See the progress table of [Plan-Integrated-MVP](Plan-Integrated-MVP).

### M0: Spikes and design

Each spike gives a short report on this wiki and a decision. Spike code goes in a scratch branch or repository, not in `main`.

| Task | Work | Size | Result |
|---|---|---|---|
| M0.1 | Build `stylo`, `html5ever` and `taffy` for `x86_64-unknown-linux-musl`. Run `cargo xtask native-check` on the result. | S | A list of native packages in the tree, with a fix for each one. |
| M0.2 | Evaluate Blitz (`blitz-dom`, `blitz-html`, `blitz-paint`) against an assembly of our own from Servo crates. Check the dependency tree for fontconfig and other native parts. | M | ADR-0007: the engine assembly. |
| M0.3 | Make a font set for the binary. Check the license of each font. Load the fonts through `fontique` or `fontdb` without fontconfig. | S | The font list and the license check. |
| M0.4 | Paint the same display list with `vello_cpu` and `tiny-skia`. Measure time and image quality on x86-64 without a GPU. | M | ADR-0008: the CPU rasterizer. This closes the open question in PRD-0001. |
| M0.5 | Connect to the top 100 sites of a public list with `rustls-rustcrypto`. Record each failure and its cipher suite. | S | A report, and a decision about the TLS provider risk. |
| M0.6 | Write the ADR for Boa as the MVP JavaScript engine. Prototype `document.querySelector` and `Element.textContent` as Boa bindings. | M | ADR-0009: Boa for the headless MVP. |
| M0.7 | Write RFC-0001, the headless engine architecture: crates, traits, threads and the event loop. | M | RFC-0001 with the status `proposed`. |

**Exit:** ADR-0007, ADR-0008 and ADR-0009 are `accepted`. RFC-0001 is `accepted`.

### M1: Static page to PNG

| Task | Work | Size |
|---|---|---|
| M1.1 | Make the crates of section 4.1, and put each in the register check. | S |
| M1.2 | `echeeweb-net`: HTTP/1.1 and HTTP/2 client with `hyper` and `rustls-rustcrypto`. Redirects, `gzip`, `br` and `zstd` (`ruzstd`), and a cookie jar in memory. | M |
| M1.3 | Blocklist in the binary, with a domain match and a CLI flag that turns it off. Record the source and license of the list. | S |
| M1.4 | `echeeweb-engine`: parse, load the style sheets and images, style and layout, as ADR-0007 decides. | L |
| M1.5 | `echeeweb-paint`: display list to buffer, as ADR-0008 decides. PNG output with the `png` crate. | M |
| M1.6 | CLI: `echeeweb --headless --screenshot <file> [--window-size W,H] <url>` and `--dump-dom`. Exit codes for each error class. | S |
| M1.7 | Reference test pages in `crates/echeeweb-engine/tests/pages/`, with reference PNG images and a pixel tolerance. | M |

**Exit:** the reference pages match their images in CI on `x86_64-unknown-linux-musl`. The binary takes a screenshot of a static HTTPS page.

### M2: JavaScript

| Task | Work | Size |
|---|---|---|
| M2.1 | `JsEngine` trait and the Boa backend. Each browsing context has one realm. | M |
| M2.2 | DOM bindings, core set: `window`, `document`, `Node`, `Element`, `HTMLElement`, `Text`, `Event`, `EventTarget`, `querySelector`, `querySelectorAll`, `getElementById`, `textContent`, `innerHTML`, attributes, `classList` and `style`. RFC-0002 gives the full list (task M2.6). | L |
| M2.3 | Script load and run: classic scripts in document order, `defer`, `async` and inline scripts. Module scripts if Boa supports them. | M |
| M2.4 | Timers (`setTimeout`, `setInterval`, `requestAnimationFrame`), `console`, `fetch` and `XMLHttpRequest` through `echeeweb-net`, `localStorage` and `sessionStorage` in memory. | L |
| M2.5 | Events: `DOMContentLoaded`, `load`, and mouse, keyboard and input events. Hit tests from the layout tree. Layout again after each DOM change. | M |
| M2.6 | RFC-0002: the DOM binding design for Boa. Write it before M2.2 starts. | M |
| M2.7 | Run a selected subset of the Web Platform Tests (WPT) for DOM and HTML. Record the pass rate. | M |

**Exit:** a page that builds its content with JavaScript gives the correct screenshot. The WPT pass rate has a baseline in CI.

### M3: WebDriver BiDi

| Task | Work | Size |
|---|---|---|
| M3.1 | RFC-0003: the BiDi subset, the transport and the token. Write it before M3.2 starts. | M |
| M3.2 | WebSocket server with `tokio-tungstenite`. It binds to `127.0.0.1` or `::1` only. It accepts a connection only with the correct token. | M |
| M3.3 | `session.status`, `session.new`, `session.end` and `session.subscribe`. | S |
| M3.4 | `browsingContext.create`, `getTree`, `navigate`, `reload`, `setViewport`, `close` and `captureScreenshot`. The `browsingContext.domContentLoaded` and `browsingContext.load` events. | M |
| M3.5 | `script.evaluate`, `script.callFunction` and remote values for DOM nodes. | L |
| M3.6 | `input.performActions` for pointer and keyboard. | M |
| M3.7 | `log.entryAdded` for `console` output. Errors as the BiDi specification gives them. | S |
| M3.8 | An end-to-end test in Rust: start the binary, connect, navigate, click, read a value and take a screenshot. | M |
| M3.9 | Run the WPT `webdriver/tests/bidi` tests for the methods above. Record the pass rate. | M |

**Exit:** the end-to-end test passes in CI. A BiDi client that we do not control (for example the `webdriverbidi` crate or WebdriverIO) runs a basic script against the binary.

### M4: MCP on stdio

| Task | Work | Size |
|---|---|---|
| M4.1 | RFC-0004: the MCP tools and the MCP revision. Answer the questions about the JavaScript tool in section 8. | S |
| M4.2 | `echeeweb --headless --mcp-stdio` with `rmcp`. Check the dependency tree of `rmcp` for native TLS with only the stdio features on. | S |
| M4.3 | The tools of section 8, on the same engine commands as BiDi. | M |
| M4.4 | Test with an MCP client, for example Claude Code or the MCP inspector. | S |

**Exit:** an MCP client opens a page, reads its text, clicks a link and gets a screenshot.

### M5: Security checks and release

| Task | Work | Size |
|---|---|---|
| M5.1 | Network privacy test: capture all traffic in a run of the reference pages. Fail when a request has no cause in the page or the command. | M |
| M5.2 | Security review of the BiDi listener, the token, TLS validation and the MCP stdio surface. Record the result in the release notes. | M |
| M5.3 | Fuzz the HTML, CSS and URL input paths with `cargo fuzz`. This is tooling, not shipped code. | M |
| M5.4 | Limits: maximum page size, script time and memory, so that a bad page cannot stop a CI job for ever. | M |
| M5.5 | Documentation site: install, the headless CLI, BiDi, MCP and the known limits. Remove the "not ready" notes from the pages that the MVP covers. | M |
| M5.6 | Test on a HATOS x86-64 image, if one exists. If not, test on a static musl container and record the gap. | S |
| M5.7 | Release `v0.1.0`: the static binary, its SHA-256 hash, the native-code report and the third-party license list. | S |

**Exit:** section 6 is complete.

## 6. Definition of done for the MVP

The MVP is done when all of these are true:

1. One static binary for `x86_64-unknown-linux-musl` is on a GitHub release.
2. `cargo xtask native-check` passes, and the register has no entry except `platform-api` and `tooling`.
3. On x86-64 without a GPU, `echeeweb --headless --screenshot` makes a correct image of the reference pages.
4. A BiDi client navigates, runs a script, clicks, types and takes a screenshot.
5. An MCP client over stdio does the same tasks with the tools of section 8.
6. The network privacy test passes.
7. No automation endpoint starts without its flag. A test proves this.
8. The documentation site describes each flag and each known limit.

## 7. BiDi subset

The MVP subset is the required list in [Research-Automation-Protocols](Research-Automation-Protocols), section 1.6, plus these methods:

- `browsingContext.reload` and `browsingContext.setViewport`.
- `log.entryAdded`.

RFC-0003 gives the parameters, the token format and the error codes. The `network`, `storage` and `emulation` modules come after the MVP.

## 8. MCP tools

The proposed tools are:

| Tool | Effect |
|---|---|
| `navigate` | Load a URL in the current page. |
| `screenshot` | Return a PNG image of the viewport or of the full page. |
| `snapshot` | Return the text and the links of the page, with a reference for each element. |
| `click` | Click an element, by reference or by CSS selector. |
| `type` | Type text into an element. |
| `back` | Go back in history. |
| `evaluate` | Run JavaScript in the page. |

Questions for RFC-0004:

- Does `evaluate` need its own flag, for example `--mcp-allow-script`? The research page asks this in section 8, question 5. The proposal is yes, off by default.
- Which MCP revision is the target? The proposal is the 2026-07-28 revision, because stdio does not use sessions.

## 9. Documents to write

| Document | Milestone | Subject |
|---|---|---|
| ADR-0007 | M0 | Engine assembly: Blitz, or our own assembly from Servo crates. |
| ADR-0008 | M0 | CPU rasterizer: `vello_cpu` or `tiny-skia`. |
| ADR-0009 | M0 | Boa is the JavaScript engine for the headless MVP. It changes the default of ADR-0006 for the MVP only. |
| ADR-0010 | M0 | Vendor the third-party crates that ECHeeweb must change: the Boa crates, with relaxed ICU4X pins. |
| RFC-0001 | M0 | Headless engine architecture. |
| RFC-0002 | M2 | DOM bindings for Boa. |
| RFC-0003 | M3 | WebDriver BiDi subset, transport and token. |
| RFC-0004 | M4 | MCP server on stdio. |

Use the next free number when each document is written. The numbers above are the expected numbers, not reserved numbers.

## 10. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Stylo or Blitz pulls in a native package on musl. | The pure-Rust rule fails. | M0.1 and M0.2 check this first. Replace or turn off the feature that pulls it in. |
| Boa is slow, or it does not support a feature that common pages use. | Pages fail or time out. | M2.7 measures this. The `JsEngine` trait lets SpiderMonkey replace Boa later. Record each gap. |
| The DOM bindings are much more work than the plan shows. | M2 is late. | RFC-0002 fixes a small core set. Add interfaces only when a test needs them. |
| `rustls-rustcrypto` does not support the cipher suites of some sites. Its README warns against production use. | HTTPS fails on those sites. | M0.5 measures this. Record the provider risk in the release notes. |
| The MVP has no process isolation. | A bug in the engine exposes the process to a hostile page. | Document that the MVP is for test pages that the user controls. Isolation is a later milestone. |
| Blitz and the Servo crates change often. | Upgrades break the build. | Pin the versions. Renovate opens the updates, and the major updates need a review. |
| No HATOS x86-64 image exists yet (ADR-0006, HATOS-side work). | M5.6 cannot test on HATOS. | Test on static musl. Ask the HATOS maintainers for an image. |
| Fonts in the binary make it large. | Large downloads. | Use a small font set. Measure the size in M0.3. |

## 11. Calls made by the plan author (check these)

- The MVP includes the tracker blocklist, because PRD-0001-R2 is "must have". It is a small domain list.
- Fonts are in the binary, not read from the system. HATOS may have no system fonts, and the screenshots in CI must not change between hosts.
- The MVP uses one process. Process isolation is not in the MVP.
- Spike code stays out of `main` until its ADR is accepted.
- The order is M0, M1, M2, then M3 and M4. M3 and M4 can run in parallel after M2.5, because both use the same engine commands.

## 12. Left to the builder

- The exact crate names and module layout. RFC-0001 sets them.
- The pixel tolerance for the reference images.
- The source of the blocklist, after a license check. Done in M1.3: the list is written for ECHeeweb, and a larger permissive list is planned after the MVP.
- The CI layout for the WPT subsets.
