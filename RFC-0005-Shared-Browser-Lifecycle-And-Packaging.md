# RFC-0005: Shared browser lifecycle and workstation packaging

- **Status:** accepted
- **Date:** 2026-12-11
- **Authors:** Kerry Hatcher (draft written by Claude)
- **Reviewers:** Kerry Hatcher
- **PRD:** [PRD-0001](PRD-0001-ECHeeweb-Browser)
- **Target milestones:** [Plan-Integrated-MVP](Plan-Integrated-MVP), steps 1 to 5
- **Tracking issues:** [#71](https://github.com/OpenHATOS/ECHeeweb/issues/71), [#72](https://github.com/OpenHATOS/ECHeeweb/issues/72), [#7](https://github.com/OpenHATOS/ECHeeweb/issues/7)
- **Background research:** [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers), [Research-Spike-M0-3-Fonts-Without-Fontconfig](Research-Spike-M0-3-Fonts-Without-Fontconfig), [Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto](Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto), [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

This RFC supersedes [RFC-0001](RFC-0001-Headless-Engine-Architecture). The numbers RFC-0002, RFC-0003 and RFC-0004 stay reserved for the DOM bindings ([#49](https://github.com/OpenHATOS/ECHeeweb/issues/49)), the BiDi subset ([#51](https://github.com/OpenHATOS/ECHeeweb/issues/51)) and the MCP tools ([#60](https://github.com/OpenHATOS/ECHeeweb/issues/60)).

## 1. Summary

One `echeeweb` binary gives a window for the workstation and a headless CLI. The two modes use the same page engine in `echeeweb-engine`: Blitz for the DOM, the style and the layout, `vello_cpu` for paint, the fonts in the binary, and `echeeweb-net` for each request. A page has one lifecycle: navigation, resource load, settle, and frame capture. The window shows the frame with iced. The CLI, the BiDi server and the MCP server read the same frame. The default build has the window. A build with no default features has no display code and builds as one static musl binary.

## 2. Motivation

[RFC-0001](RFC-0001-Headless-Engine-Architecture) gives a headless design only. The window comes after M5 in that plan. [Plan-Integrated-MVP](Plan-Integrated-MVP) moves the window into the first release. Thus the workstation user and the automation user get the same engine at the same time.

Two different page paths can give two results for one page. Then a test in the CLI does not show what the user sees in the window. This RFC gives one lifecycle for the two modes, and the packaging of the two builds.

The users are the workstation users and the automation users of PRD-0001.

## 3. Goals and non-goals

### Goals

- Give one page engine and one frame path for the window, the CLI, BiDi and MCP.
- Give the lifecycle of a page: navigation, resources, settle, capture and close.
- Give the threads of the window and of the automation servers.
- Give the two builds and their native code.
- Keep the network, privacy and automation rules of RFC-0001.

### Non-goals

- The full DOM binding design. RFC-0002 gives it.
- The full BiDi subset and the MCP tool design. RFC-0003 and RFC-0004 give them.
- Process isolation and a sandbox. Issue #7 decides the process model. The preview is for trusted pages only.
- Persistent profiles, media, DevTools and other architecture targets.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0005-R1 | The workspace SHALL contain the crates `echeeweb`, `echeeweb-engine`, `echeeweb-js`, `echeeweb-net`, `echeeweb-paint`, `echeeweb-fonts`, `echeeweb-bidi` and `echeeweb-mcp`. | None (structure) |
| RFC-0005-R2 | Only `echeeweb-engine` SHALL depend on the `blitz-*` crates. | ADR-0007 |
| RFC-0005-R3 | Only `echeeweb-js` and tooling crates SHALL depend on the `boa_*` crates or on the Boa forks. | ADR-0012 |
| RFC-0005-R4 | The window and the headless CLI SHALL load, lay out and paint a page through the same `echeeweb-engine` code. | PRD-0001-R11 |
| RFC-0005-R5 | When the engine needs a resource, the engine SHALL fetch it through `echeeweb-net`. | PRD-0001-R3 |
| RFC-0005-R6 | When a request URL or a redirect URL matches the tracker list, `echeeweb-net` SHALL NOT send the request. | PRD-0001-R2 |
| RFC-0005-R7 | `echeeweb-net` SHALL use `rustls` with the `rustls-rustcrypto` provider and SHALL verify each server certificate. | PRD-0001-R1 |
| RFC-0005-R8 | When the engine requests a subresource, `echeeweb-net` SHALL NOT send cookies with the request. | PRD-0001-R1 |
| RFC-0005-R9 | The engine SHALL keep cookies in memory only. | PRD-0001-R1 |
| RFC-0005-R10 | Each automation session SHALL have its own cookies and page state, separate from the window. | PRD-0001-R1 |
| RFC-0005-R11 | The engine SHALL NOT run page scripts unless the user gives `--javascript`, starts the BiDi server, or gives `--mcp-allow-script`. | PRD-0001-R1, PRD-0001-R5 |
| RFC-0005-R12 | The `echeeweb` binary SHALL NOT start the BiDi server or the MCP server unless the user gives its flag. | PRD-0001-R7, PRD-0001-R11 |
| RFC-0005-R13 | When the BiDi server starts, it SHALL bind to the IPv4 loopback address, SHALL require a random token in the WebSocket path, and SHALL refuse connections that have an `Origin` header. | PRD-0001-R8 |
| RFC-0005-R14 | When the engine captures a frame, the engine SHALL first resolve the style and the layout. | PRD-0001-R11 |
| RFC-0005-R15 | When a page does not settle before the time limit, the CLI SHALL exit with code 3. | PRD-0001-R11 |
| RFC-0005-R16 | The build with no default features SHALL build for `x86_64-unknown-linux-musl` with no display library and no `system-lib` entry. | ADR-0006, ADR-0012 |
| RFC-0005-R17 | Where the window build uses a native library, the register SHALL list it with an issue. | ADR-0002 |
| RFC-0005-R18 | While a script runs for longer than the script time limit, the engine SHOULD stop the script and SHOULD report a timeout error. | PRD-0001-R11 |
| RFC-0005-R19 | When a page thread stops because of a panic, the engine SHOULD close that browsing context, and the process SHOULD continue. | PRD-0001-R11 |
| RFC-0005-R20 | Each crate in `crates/` SHALL inherit the workspace lints, which include `forbid(unsafe_code)`. | ADR-0002 |

## 5. Guide-level explanation

A workstation user opens the window:

```
# Open the window with the new tab page.
echeeweb

# Open the window with a page. Page scripts stay off.
echeeweb https://example.com/

# Open the window and run the supported page scripts.
echeeweb --javascript https://example.com/
```

The window has tabs, address entry, back, forward, reload, link selection, scroll and basic form input.

A developer uses the headless CLI:

```
# Write a PNG of the viewport.
echeeweb --headless --window-size 1280,800 --screenshot page.png https://example.com/

# Print the DOM.
echeeweb --headless --dump-dom https://example.com/

# Turn off tracker blocking for one run.
echeeweb --headless --no-tracker-blocking --screenshot page.png https://example.com/

# Start the WebDriver BiDi server. Port 0 lets the system select a free port.
echeeweb --headless --bidi 0

# Start the MCP server on stdin and stdout.
echeeweb --headless --mcp-stdio
```

The exit code is 0 for success, 1 for a command or output error, 2 for a fetch error, and 3 for a timeout.

The BiDi server writes its WebSocket address to stderr. The address contains the token. The default viewport is 1280 by 900 pixels. The CLI also accepts the preview syntax `echeeweb --screenshot URL OUT.png [W H [SCROLL]]`.

The website page "Browser automation" (`web/src/content/docs/automation/overview.md`) gives the user documentation.

## 6. Reference-level explanation

### 6.1 Crates

The eight crates of RFC-0001 stay. The changes are:

| Crate | Contents in the preview |
|---|---|
| `echeeweb` | Argument parse, the window (feature `gui`), the headless capture, and the start of the automation servers. |
| `echeeweb-engine` | `Session` (network client, cookies, script setting), `WebPage` (one Blitz document), `Context` (one page thread for a window tab), `Browser` (automation contexts), history, resource load and the settle step. |
| `echeeweb-js` | The `DomHost` trait and the Boa backend, with the DOM shim in `dom.js`. |
| `echeeweb-net` | HTTP client, TLS, redirects, decoders with size limits, the in-memory cookie jar and the tracker list. |
| `echeeweb-paint` | `vello_cpu` paint and PNG output with straight alpha. |
| `echeeweb-fonts` | Liberation and DejaVu fonts in the binary, with their licenses. |
| `echeeweb-bidi` | The WebDriver BiDi subset on a loopback WebSocket. |
| `echeeweb-mcp` | The MCP subset on stdio, protocol revision `2025-11-25`. |

The `echeeweb` crate has one feature, `gui`, in its default features. It adds `iced` and `parley`. The engine crates do not depend on `iced`.

### 6.2 Page lifecycle

Each page has these steps:

1. **Navigate.** The engine normalizes the URL. A URL with no scheme gets `https://`. An empty address or `about:blank` opens `echeeweb://newtab`. The engine loads the document through `echeeweb-net`.
2. **Build.** The engine parses the HTML into a Blitz document. If scripts are on, Boa runs the classic scripts in the sequence of the document.
3. **Resources.** Blitz requests style sheets, images and fonts through the engine adapter. Each request goes through `echeeweb-net` with no cookies (R8).
4. **Settle.** The engine polls the resources and resolves the style and the layout. The settle step ends when no critical resource is open, or when the time limit of 30 seconds ends.
5. **Capture.** The engine resolves the layout (R14) and paints the viewport with `vello_cpu`. The window shows the frame. The CLI writes a PNG or the DOM. BiDi and MCP give a PNG.
6. **Input.** Pointer, wheel and key events go to the Blitz document. A link selection gives a `PageNavigation`, and the frontend starts a new navigation.
7. **Close.** The frontend drops the page. The window stops the page thread of the tab.

A navigation ID goes with each window navigation. The window discards a result that has a previous ID.

### 6.3 Threads

| Thread | Count | Work |
|---|---|---|
| Main (window) | 1 | Runs iced. Sends `PageCommand` messages to the page threads and reads `PageUpdate` values. |
| Page (window) | 1 for each tab, 16 tabs maximum | Owns one `WebPage` and its Boa realm. Has a bounded command queue of 32 messages. |
| Headless capture | 1 | Loads one page and writes the output. |
| Automation | 1 | Runs the BiDi or MCP server. Owns all automation contexts, 8 contexts maximum. |
| `tokio` workers | runtime default | Network I/O. |

Each page thread has a stack of 64 MiB, because the parser and Boa use deep recursion. Boa values are not `Send`. Thus each realm stays on the thread that made it.

This is different from RFC-0001, which gives one thread for each browsing context in all modes. In the preview, the automation contexts share one thread. A slow script in one automation context stops the other contexts.

### 6.4 Network and privacy

`echeeweb-net` checks the tracker list before each request and before each redirect (R6). Certificate checks are always on (R7). There is no flag that turns them off. One `Session` holds one cookie jar in memory (R9). The window has one session. Each automation server makes a new session (R10).

### 6.5 Automation

The BiDi server binds to `127.0.0.1` on the port that the user gives. It makes a 32-byte random token with `getrandom` and accepts the WebSocket only on the path `/bidi/<token>` (R13). The preview supports `session.status`, `session.new`, `session.end`, `session.subscribe`, `browsingContext.create`, `getTree`, `close`, `setViewport`, `navigate`, `reload`, `captureScreenshot`, `script.evaluate`, `script.callFunction` and `input.performActions`.

The MCP server reads only stdin and writes only stdout. It opens no socket. The tools are `navigate`, `snapshot`, `screenshot`, `click`, `type` and `back`. The tool `evaluate` and page scripts are available only with `--mcp-allow-script`.

### 6.6 Builds and native code

| Build | Command | Native code |
|---|---|---|
| Window | `cargo build -p echeeweb` | `platform-api` loaders for Wayland and X11 (`NX-0002`, `NX-0003`, `NX-0005`, `NX-0006`), macOS frameworks (`NX-0008`, `NX-0009`), Windows (`NX-0001`), and the `system-lib` entry `NX-0010` for `libxkbcommon` (issue #72). |
| Headless | `cargo build -p echeeweb --no-default-features --target x86_64-unknown-linux-musl` | None other than the kernel. |

CI builds the headless build for static musl (R16). The two builds come from the same source and the same release tag.

## 7. Mission alignment

The headings of this section come from the RFC template. They name the guiding principles of [docs/MISSION.md](https://github.com/OpenHATOS/ECHeeweb/blob/main/docs/MISSION.md).

- **Client without a server:** ECHeeweb has no server part. The binary works alone, with no account and no hosted service. Zorva is not used.
- **Self-hosting:** Not applicable. The design has no server to host. The automation servers run in the same process, on loopback or on stdio.
- **Transparency to the device user:** The automation servers start only with a flag. The BiDi server writes its address to stderr. The new tab page tells the user that tracker blocking is on, that cookies stay in memory, and that subresource requests use no cookies.
- **License zone:** All eight crates are MIT OR Apache-2.0. The Boa forks keep `Unlicense OR MIT`. The fonts keep their own licenses. `deny.toml` permits `BSL-1.0` for `clipboard-win` and `error-code`, which the window uses on Windows only.

## 8. Security and privacy

- **Trust boundaries.** The web page is not trusted. The automation client is trusted after the token check or through the process pipes. The user who starts the binary is trusted.
- **Page code.** Page scripts run in Boa in the browser process. A fault in Boa or in a binding can give the page control of the process. The preview has no sandbox. The documentation tells the user to open trusted pages only. Scripts are off by default (R11).
- **Network.** Each request goes through one path with the tracker list and with certificate checks that cannot be turned off. Subresource requests carry no cookies.
- **Automation.** The BiDi server accepts only loopback connections with the token, and refuses browser pages through the `Origin` check. The MCP server uses only stdio.
- **Data kept.** Cookies and page state stay in memory. They go away when the process stops. The preview writes no profile.
- **Native code.** The window build on Linux loads `libxkbcommon`. The headless build loads no native library.

## 9. Testing

| Requirement | Test |
|---|---|
| R1, R2, R3, R20 | `cargo xtask crate-rules` reads `cargo metadata` and fails for a forbidden dependency edge or a crate with no workspace lints. |
| R4, R11, R14 | `crates/echeeweb/tests/local_preview.rs` loads a local page in the CLI, with and without `--javascript`. Open work: compare the content pixels of the window and the CLI for one fixture. |
| R5, R6, R7, R9 | `crates/echeeweb-net/tests/loopback.rs`: tracker host and tracker redirect blocked before any request, cookie jar, certificate check against a live HTTPS host, size and decoder limits. |
| R8, R10 | Open work: a loopback test that counts the cookies on subresource requests, and a test for separate automation sessions. |
| R12 | `local_preview.rs`: MCP reads stdin only when `--mcp-stdio` is given. Open work: a test that `--headless` alone opens no port. |
| R13 | Open work: BiDi tests for a wrong token, an `Origin` header and a non-loopback address. |
| R15 | Open work: a CLI test with a server that does not answer. |
| R16, R17 | CI: the static musl build and `cargo xtask native-check`. |
| R18, R19 | Open work: task M5.4 and issue #7. |

## 10. Drawbacks

- The window build and the headless build are two binaries. The release must build, test and sign the two.
- The automation contexts share one thread. One slow script stops all automation contexts.
- The window build on Linux needs `libxkbcommon` until issue #72 closes.
- Boa is slow in the window also.

## 11. Rationale and alternatives

- **Keep RFC-0001 and add the window later.** Then the window and the CLI get different page paths, and the workstation user waits until after M5.
- **One binary with the window code in all builds.** The static musl build then links display loaders. Headless use on a server with no display libraries becomes harder.
- **A thread for each automation context.** This is the design of RFC-0001. The preview uses one thread for simplicity. Issue #7 and task M5.4 look at this again.
- **No RFC.** Then the window and the automation servers grow from the preview code with no written lifecycle, and the reviewers cannot check the code against a design.

## 12. Prior art

- **Chromium** has one binary with a window and a `--headless` mode. The two modes use the same renderer.
- **Firefox** has `--headless`, `--screenshot` and WebDriver BiDi in the same binary.
- **Servo** has a window and a headless mode with one engine, and it uses `winit` for the window.
- **Blitz** examples run the DOM and the paint on one thread, with a `NetProvider` for fetches. Each page thread of this RFC uses the same pattern.

## 13. Unresolved questions

- The time limit of a script. Boa has no time limit. Task M5.4 decides the method.
- The process model and a sandbox. Issue #7 decides.
- A pure-Rust replacement for `libxkbcommon`. Issue #72 examines `kbvm` and `xkbcommon-rs`.
- A thread for each automation context, or a shared thread. Measure memory and response time on HATOS first.
- The final names of the CLI flags. RFC-0001 gave `--remote-debugging-port`. The preview uses `--bidi PORT`. RFC-0003 decides.

## 14. Future possibilities

- A second `JsEngine` backend with SpiderMonkey.
- Process isolation, with one process for each site.
- Local files as documents, after a design that limits file access to an explicit user action.
- A system font backend, behind a user-visible setting.
- zstd content decoding ([#38](https://github.com/OpenHATOS/ECHeeweb/issues/38)).

## 15. Implementation plan

1. Done in [af3ac75](https://github.com/OpenHATOS/ECHeeweb/commit/af3ac75): the shared engine, the window, the headless CLI, the BiDi and MCP subsets, the two builds and the register entries.
2. Done in later commits: recursion limits for the parser, browser script APIs, HTML scripting mode and navigation APIs.
3. Next: the open tests of section 9, the script time limit (#67), and the security review (#65).
4. Then: the release steps of [Plan-Integrated-MVP](Plan-Integrated-MVP), step 5 (#64 to #70, #21).
