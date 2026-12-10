# RFC-0001: Headless engine architecture

- **Status:** draft
- **Date:** 2026-12-10
- **Authors:** Kerry Hatcher (draft written by Claude)
- **Reviewers:** none yet
- **PRD:** [PRD-0001](PRD-0001-ECHeeweb-Browser)
- **Target milestones:** [Plan-Headless-MVP](Plan-Headless-MVP), M1 to M4
- **Tracking issues:** none yet
- **Background research:** [Research-Spike-M0-1-Engine-Parts-On-Musl](Research-Spike-M0-1-Engine-Parts-On-Musl), [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers), [Research-Spike-M0-3-Fonts-Without-Fontconfig](Research-Spike-M0-3-Fonts-Without-Fontconfig), [Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto](Research-Spike-M0-5-TLS-With-Rustls-Rustcrypto), [Research-Spike-M0-6-Boa-DOM-Bindings](Research-Spike-M0-6-Boa-DOM-Bindings)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

The headless MVP is one static binary with eight crates. `echeeweb-engine` wraps Blitz and owns the DOM, the style and the layout. `echeeweb-js` runs Boa and reaches the DOM only through a trait. `echeeweb-net` does all network requests. `echeeweb-paint` paints with `vello_cpu`, and `echeeweb-fonts` gives the fonts in the binary. Each browsing context has one thread for its DOM and its JavaScript. A small `tokio` runtime does the network and protocol I/O. The CLI, the WebDriver BiDi server and the MCP server use the same command API of the engine.

## 2. Motivation

The plan [Plan-Headless-MVP](Plan-Headless-MVP) needs a headless browser for automation on HATOS. The M0 spikes selected the parts: Blitz ([ADR-0007](ADR-0007-Engine-Assembly-Blitz)), `vello_cpu` ([ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu)) and Boa ([ADR-0009](ADR-0009-Boa-For-The-Headless-MVP)). This RFC gives the crates that connect the parts, the rules for their dependencies, the threads and the event loop. Then M1 to M4 can start with one design.

The users are the developers and the automation clients of PRD-0001: test tools, scripts with WebDriver BiDi, and AI agents with MCP.

## 3. Goals and non-goals

### Goals

- Set the names, the contents and the dependency rules of the eight crates.
- Keep each third-party engine part behind one crate, so that a part can change with a small change.
- Give one command API for the CLI, BiDi and MCP.
- Give the thread model and the page event loop.
- Give each network request one path, through the blocklist and `rustls`.

### Non-goals

- The DOM binding design. RFC-0002 gives it.
- The BiDi subset and the MCP tools. RFC-0003 and RFC-0004 give them.
- Process isolation and a sandbox. The MVP uses one process (Plan-Headless-MVP, section 11).
- The desktop user interface. The `Surface` trait has only a headless backend in the MVP.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0001-R1 | The workspace SHALL contain the crates `echeeweb`, `echeeweb-engine`, `echeeweb-js`, `echeeweb-net`, `echeeweb-paint`, `echeeweb-fonts`, `echeeweb-bidi` and `echeeweb-mcp`. | None (structure) |
| RFC-0001-R2 | Only `echeeweb-engine` SHALL depend on the `blitz-*` crates. | ADR-0007 |
| RFC-0001-R3 | `echeeweb-js` SHALL access the DOM only through the `DomHost` trait. | ADR-0007, ADR-0009 |
| RFC-0001-R4 | Only `echeeweb-js` SHALL depend on the `boa_*` crates. | ADR-0009 |
| RFC-0001-R5 | `echeeweb-bidi` and `echeeweb-mcp` SHALL control the browser only through the `Browser` command API of `echeeweb-engine`. | PRD-0001-R9, PRD-0001-R10 |
| RFC-0001-R6 | When the engine needs a resource, the engine SHALL fetch it through `echeeweb-net`. | PRD-0001-R3 |
| RFC-0001-R7 | When a request URL matches the blocklist, `echeeweb-net` SHALL NOT send the request. | PRD-0001-R2 |
| RFC-0001-R8 | `echeeweb-net` SHALL use `rustls` with the `rustls-rustcrypto` provider and SHALL verify each server certificate. | PRD-0001-R1 |
| RFC-0001-R9 | The engine SHALL keep the DOM and the JavaScript context of a browsing context on one thread for that browsing context. | ADR-0009 |
| RFC-0001-R10 | When a browsing context changes its DOM, the engine SHALL compute the style and the layout again before the next screenshot, hit test or layout query. | PRD-0001-R11 |
| RFC-0001-R11 | When the engine writes a PNG file, `echeeweb-paint` SHALL convert the premultiplied pixels to straight alpha. | PRD-0001-R11 |
| RFC-0001-R12 | Where no flag names a font folder, `echeeweb-fonts` SHALL use only the fonts in the binary. | PRD-0001-R1 |
| RFC-0001-R13 | The `echeeweb` binary SHALL NOT start the BiDi server or the MCP server unless the user gives its flag. | PRD-0001-R7, PRD-0001-R11 |
| RFC-0001-R14 | When the thread of a browsing context panics, the engine SHALL close that browsing context and SHALL send an error to each client, and the process SHALL continue. | PRD-0001-R11 |
| RFC-0001-R15 | While a script runs for longer than the script time limit, the engine SHOULD stop the script and SHOULD report a timeout error. | PRD-0001-R11 |
| RFC-0001-R16 | Each crate in `crates/` SHALL inherit the workspace lints, which include `forbid(unsafe_code)`. | ADR-0002 |

## 5. Guide-level explanation

A developer uses the binary from the command line:

```
# Write a screenshot of a page.
echeeweb --headless --window-size 1280,800 --screenshot page.png https://example.com/

# Print the DOM after the load event and the scripts.
echeeweb --headless --dump-dom https://example.com/

# Start the WebDriver BiDi server on loopback. The URL and the token go to stderr.
echeeweb --headless --remote-debugging-port 9222

# Start the MCP server on stdin and stdout.
echeeweb --headless --mcp-stdio
```

The exit code is 0 when the command completes, 1 for a usage error, 2 for a network or TLS error of the main document, and 3 when the page does not load before the time limit.

The binary makes no network request before a command names a URL. Requests that match the blocklist do not leave the process. A blocked request shows in the BiDi network events as an error, so that a test can see it.

Without `--remote-debugging-port` or `--mcp-stdio`, no automation endpoint starts. `--headless` alone does not start one.

## 6. Reference-level explanation

### 6.1 Crates

| Crate | Contents | Main dependencies |
|---|---|---|
| `echeeweb` | The binary: CLI flags, the `tokio` runtime, start and stop, exit codes. | all other crates, `clap` |
| `echeeweb-engine` | The `Browser` command API, browsing contexts, page threads, the page event loop, navigation and history, the adapter from Blitz `NetProvider` to `echeeweb-net`, the `DomHost` implementation over the Blitz DOM. | `blitz-dom`, `blitz-html`, `blitz-paint`, `blitz-traits`, `echeeweb-js`, `echeeweb-net`, `echeeweb-paint`, `echeeweb-fonts` |
| `echeeweb-js` | The `JsEngine` trait, the `DomHost` trait, the Boa backend, the DOM bindings, timers, `console` and the job queue. | `boa_engine`, `boa_gc` |
| `echeeweb-net` | HTTP/1.1 and HTTP/2 client, TLS, redirects, compression, the cookie jar, the blocklist, and the network event stream. | `hyper`, `rustls`, `rustls-rustcrypto`, a root store (see section 13) |
| `echeeweb-paint` | The `Rasterizer` trait, the `vello_cpu` backend, the `tiny-skia` test backend, the `Surface` trait with the headless backend, PNG output. | `anyrender`, `anyrender_vello_cpu`, `anyrender_tiny_skia` (test feature), `png` |
| `echeeweb-fonts` | The `FontSource` trait, the fonts in the binary, the CSS name aliases, the script fallback and the generic families. | `fontique` (through `parley`), `miniz_oxide` |
| `echeeweb-bidi` | The WebDriver BiDi server on a loopback WebSocket, with the token check. | `echeeweb-engine`, `tokio-tungstenite` or equivalent, `serde_json` |
| `echeeweb-mcp` | The MCP server on stdio. | `echeeweb-engine`, `rmcp` |

### 6.2 Dependency rules

```
echeeweb ──► echeeweb-bidi ─┐
   │     ──► echeeweb-mcp ──┤
   │                        ▼
   └──────────────► echeeweb-engine ──► echeeweb-js
                       │   │   │
                       │   │   └──► echeeweb-fonts
                       │   └──────► echeeweb-paint
                       └──────────► echeeweb-net
```

- `echeeweb-js` does not depend on `echeeweb-engine`. The engine implements `DomHost` for its DOM, and gives it to the JavaScript backend. This removes a dependency cycle and keeps the Blitz types out of `echeeweb-js` (R2, R3).
- `echeeweb-paint` receives the scene from `blitz-paint` through the `anyrender::PaintScene` trait. `anyrender` is the paint interface, not a Blitz type. Thus `echeeweb-paint` does not depend on Blitz (R2).
- `echeeweb-net`, `echeeweb-paint` and `echeeweb-fonts` do not depend on another ECHeeweb crate.
- `echeeweb-bidi` and `echeeweb-mcp` do not depend on each other (R5).

### 6.3 Traits

```rust
/// echeeweb-js
pub trait JsEngine {
    type Realm;
    fn new_realm(&self, host: Box<dyn DomHost>, limits: ScriptLimits) -> Self::Realm;
    fn run_script(realm: &mut Self::Realm, source: &str, url: &Url) -> Result<(), ScriptError>;
    fn evaluate(realm: &mut Self::Realm, expr: &str) -> Result<RemoteValue, ScriptError>;
    fn run_microtasks(realm: &mut Self::Realm) -> Result<(), ScriptError>;
    fn dispatch_event(realm: &mut Self::Realm, target: DomNodeId, event: &DomEvent) -> Result<bool, ScriptError>;
}

/// echeeweb-js: the DOM operations that the bindings need. RFC-0002 gives the full list.
pub trait DomHost {
    fn query_selector(&self, scope: DomNodeId, selector: &str) -> Result<Option<DomNodeId>, SelectorError>;
    fn text_content(&self, node: DomNodeId) -> String;
    fn set_text_content(&mut self, node: DomNodeId, text: &str);
    // ... attributes, children, create and remove, events, layout queries
}

/// echeeweb-paint
pub trait Rasterizer {
    fn paint(&mut self, width: u32, height: u32, scale: f64, draw: &mut dyn FnMut(&mut dyn anyrender::PaintScene)) -> Rgba8Premultiplied;
}

/// echeeweb-fonts
pub trait FontSource {
    fn collection(&self) -> fontique::Collection;
}
```

`DomNodeId` is a `u64` in `echeeweb-js`. The engine converts it to and from the Blitz `NodeId`. The `Surface` trait holds the last frame. The headless backend keeps it in memory.

The code above shows the shape of the traits. The names of the methods can change in M1 and M2.

### 6.4 Threads

| Thread | Count | Work |
|---|---|---|
| Main | 1 | Parses the CLI, starts the `tokio` runtime, waits for the end. |
| `tokio` workers | 2 | Network I/O, the BiDi WebSocket, the MCP stdio loop. |
| Page | 1 for each browsing context | Owns the Blitz document and the Boa realm. Runs the page event loop. |

Boa values are not `Send`, so a Boa realm cannot move between threads. Each page thread owns its realm for its full life (R9). The other threads send `PageCommand` messages to a page thread on a channel, and receive `PageEvent` messages on a broadcast channel. A command that needs an answer carries a `oneshot` sender.

`vello_cpu` paints on the page thread. The `multithreading` feature of `vello_cpu` is off in the MVP. M5 measures it.

### 6.5 Page event loop

Each page thread runs this loop:

1. Wait for the next message, or for the next timer. The wait ends at the time of the first timer in the timer heap.
2. Take one task: a command, a network response, a timer, or a parser step.
3. Run the task. A network response for a script runs the script. A parser step can add new requests to `echeeweb-net`.
4. Run the microtasks (`JsEngine::run_microtasks`).
5. If the DOM changed, mark the layout as old. Do not compute the layout now.
6. If a command needs the layout (screenshot, hit test, `getBoundingClientRect`), compute the style and the layout, and then answer the command (R10).
7. Send the events of this task: `DOMContentLoaded`, `load`, console messages, network events.

The parser runs in steps, so that scripts run in document order and `defer` scripts run before `DOMContentLoaded`. RFC-0002 gives the script order in detail.

### 6.6 Network path

1. The Blitz `NetProvider` adapter in `echeeweb-engine` receives each request from Blitz: style sheets, images and fonts.
2. The script loader and `fetch` in `echeeweb-js` send their requests through `DomHost`, and the engine sends them to the same adapter.
3. The adapter sends the request to `echeeweb-net` on the `tokio` runtime.
4. `echeeweb-net` checks the URL against the blocklist. A blocked request returns an error and sends no bytes (R7).
5. `echeeweb-net` sends the request with `rustls` and `rustls-rustcrypto`. Certificate checks are always on (R8). There is no flag that turns them off.
6. The response goes back to the page thread as a task.

No other code makes a network request (R6). Task M5.1 tests this with a capture of all traffic.

### 6.7 Paint and screenshot

1. The engine computes the style and the layout, if they are old.
2. The engine calls `blitz_paint::paint_scene` with the `PaintScene` of the `vello_cpu` backend.
3. `echeeweb-paint` converts the premultiplied RGBA pixels to straight alpha (R11), and writes the PNG.

### 6.8 Fonts

`echeeweb-fonts` holds the font set of spike M0.3: Liberation Sans, Serif and Mono in four styles, and DejaVu Sans in two styles. A build script compresses the files with deflate. Each file is decompressed at its first use. The crate registers the CSS aliases (`Arial`, `Times New Roman`, `Courier New` and more), the generic families, the emoji family and the fallback for each script. A later flag can add a font folder (R12).

### 6.9 Errors and limits

- A panic on a page thread ends that thread only. The engine catches the end of the thread, closes the browsing context, and sends an error to each client (R14).
- The limits of task M5.4 are: the size of a document, the time of a script, and the memory of the process. Boa has limits for loop iterations and recursion. The time limit needs a check from outside the script (section 13).

## 7. Mission alignment

The headings of this section come from the RFC template. They name the guiding principles of [docs/MISSION.md](https://github.com/OpenHATOS/ECHeeweb/blob/main/docs/MISSION.md).

- **Client without a server:** ECHeeweb has no server part. The binary works alone, with no account and no hosted service (principle 3, "Works alone"). Zorva is not used.
- **Self-hosting:** Not applicable. The design has no server to host. The automation servers run in the same process, on loopback or on stdio.
- **Transparency to the device user:** The automation endpoints start only with a flag, and the binary prints their address and token to stderr (principles 1 and 5). Blocked requests show in the network events.
- **License zone:** All eight crates are MIT OR Apache-2.0. The dependencies pass `cargo deny`, except `webpki-roots` (section 13). The fonts keep their own licenses (spike M0.3).

## 8. Security and privacy

- **Trust boundaries.** The web page is not trusted. The automation client is trusted after the token check. The user who starts the binary is trusted.
- **Page code.** Page scripts run in Boa, in the same process as the browser. A fault in Boa or in a binding can give the page control of the process. The MVP has no sandbox. The release notes must say this. The bindings keep `forbid(unsafe_code)` (R16), and task M5.3 fuzzes the HTML, CSS and URL inputs.
- **Network.** Each request goes through one path, with the blocklist and with certificate checks that cannot be turned off (R6, R7, R8). The engine makes no request that the user or the page did not cause.
- **Automation.** The BiDi server binds to loopback and needs a token. The MCP server uses only stdio. `evaluate` in MCP is off unless `--mcp-allow-script` is given (RFC-0004). Task M5.2 reviews this.
- **Data kept.** Cookies and storage stay in memory and go away when the process stops. The MVP writes no profile to the disk.
- **Fingerprint.** The fonts in the binary are the same on each host, so the font list gives no host information (R12).

## 9. Testing

| Requirement | Test |
|---|---|
| R1, R2, R4, R16 | A test in `xtask` reads `cargo metadata` and fails if a crate other than the permitted one depends on `blitz-*` or `boa_*`, or if a crate does not inherit the lints. |
| R3 | `echeeweb-js` has unit tests with a fake `DomHost`, with no Blitz. |
| R5 | The same `xtask` test checks the dependencies of `echeeweb-bidi` and `echeeweb-mcp`. |
| R6, R7 | Integration test: a local HTTP server counts the requests. A page with a blocked URL makes no request for it. M5.1 adds a full traffic capture. |
| R8 | Integration test: a server with a self-signed certificate. The load fails with a TLS error. |
| R9, R14 | Unit test: a page thread panics. The other browsing contexts continue, and the client gets an error. |
| R10 | Reference test: a script changes the DOM, and the screenshot shows the change (as in spike M0.6). |
| R11 | Unit test: a pixel with alpha 128 has the correct straight color in the PNG. |
| R12 | Reference test: the screenshots are the same on two hosts with different system fonts. |
| R13 | CLI test: `--headless` alone opens no port and reads no stdin. |
| R15 | Test: `while (true) {}` stops after the time limit with a timeout error. |

## 10. Drawbacks

- Eight crates are more work than one crate at the start.
- The `DomHost` trait adds one layer between Boa and Blitz. Each DOM operation passes through it.
- One process with no sandbox is weaker than the process model of other browsers.
- A thread for each browsing context uses more memory than a shared thread when a client opens many contexts.

## 11. Rationale and alternatives

- **One crate for the engine and the JavaScript.** It is simpler at the start, but the Blitz and Boa types then mix, and a change to SpiderMonkey or to another DOM is larger.
- **`echeeweb-js` depends on `echeeweb-engine`.** This makes a dependency cycle, because the engine runs the scripts. The `DomHost` trait removes the cycle.
- **All pages on one thread.** It uses less memory, but one slow script then stops all browsing contexts.
- **Async page loop on `tokio`.** Boa is not `Send`, so the realm would need a local task set. A plain thread with channels is simpler to understand and to test.
- **No RFC.** Then M1 to M4 make the structure piece by piece, and the dependency rules of ADR-0007 and ADR-0009 have no check.

## 12. Prior art

- **Servo** has a constellation thread, and one script thread for each set of similar-origin pages. Its script thread owns the SpiderMonkey realm, as the page thread of this RFC owns the Boa realm.
- **Chromium headless** uses one renderer process for each site, with a sandbox. Its automation uses the DevTools protocol and WebDriver BiDi.
- **Blitz** examples run the DOM and the paint on one thread, with a `NetProvider` for fetches. This RFC uses the same pattern for each browsing context.
- **Ladybird** has a separate process for the web content, a request server process and an image decoder process. This is a model for the later process isolation.

## 13. Unresolved questions

- The root store: `webpki-roots` has the license `CDLA-Permissive-2.0`, which is not in `deny.toml`. The maintainer decides before task M1.2.
- The time limit of a script: Boa has no limit for time. Is a check of an atomic flag in the loop and call limits of Boa sufficient, or does the engine need a change in Boa?
- The ICU4X pins of Boa 0.22 (ADR-0009): the change must come from upstream before task M2.1.
- The WebSocket crate of `echeeweb-bidi` and its dependency tree. RFC-0003 selects it.
- Does `rmcp` have a dependency on native TLS through its default features? Task M4.2 checks this.

## 14. Future possibilities

- A second `JsEngine` backend with SpiderMonkey for the desktop browser.
- An iced `Surface` backend for the desktop browser (ADR-0005).
- Process isolation: one process for each site, with the page threads in it.
- The `multithreading` feature of `vello_cpu`.
- A system font backend for `FontSource`, behind a user-visible setting.

## 15. Implementation plan

1. M1.1: make the eight crates with empty APIs, the `xtask` dependency test of section 9, and the `native-check` fixes from the spikes.
2. M1.2 to M1.7: `echeeweb-net`, `echeeweb-fonts`, `echeeweb-engine` without JavaScript, `echeeweb-paint`, the CLI and the reference tests.
3. M2: `echeeweb-js` with Boa, after RFC-0002.
4. M3 and M4: `echeeweb-bidi` and `echeeweb-mcp`, after RFC-0003 and RFC-0004.
5. M5: the security checks and the release.

Tracking issues come when the code work starts.
