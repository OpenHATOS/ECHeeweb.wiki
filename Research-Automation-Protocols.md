# Research: Automation protocols and MCP

- **Status:** research
- **Date:** 2026-12-08
- **Related:** [PRD-0001](PRD-0001-ECHeeweb-Browser), [ADR-0003](ADR-0003-Zorva-Integration-Is-Optional-And-Local), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register)

## Purpose and method

This page studies the protocols that ECHeeweb can use for automation. It covers WebDriver BiDi, the Chrome DevTools Protocol (CDP), Playwright, and the Model Context Protocol (MCP). It also lists Rust libraries and rates each option against the project policy.

The maintainer already decided the goals. This page does not reopen them. Automation is off by default. It starts only on an explicit flag or option. It binds to loopback by default and requires a token or socket permission. Open standards are preferred. Shipped code must be pure Rust and must not start other programs.

This page is an analysis. It is not a commitment to any protocol. Facts come from the numbered sources in section 9. Each fact has a source number in brackets, for example [1]. Facts that could not be checked are listed in section 8.

## 1. WebDriver BiDi

### 1.1 What it is

WebDriver BiDi is a bidirectional extension to WebDriver for remote control of user agents [1]. Unlike the classic WebDriver command and response format, it lets events flow from the user agent to the software that controls it [1].

### 1.2 Standard body and status

- The W3C Browser Testing and Tools Working Group maintains the specification [1].
- The editors listed are James Graham (Mozilla), Alex Rudenko (Google) and Maksim Sadym (Google) [1].
- The W3C address shows version WD-webdriver-bidi-20261126, dated 26 November 2026, with the maturity level Working Draft [2].
- The copy at the editor address says it is an Editor's Draft. It states that it "may be updated, replaced, or obsoleted by other documents at any time" [1].
- The document is not a W3C Recommendation. Expect changes until it reaches a stable level.

### 1.3 Browser implementation

- Chrome and ChromeDriver shipped BiDi support in version 106. Firefox shipped it in version 102. Google reports both in 2022 [5].
- Google states that "Chromium-based browsers will continue to use CDP for debugging purposes" [4].
- Mozilla reports Puppeteer support for Firefox from version 129. It also reports that Milestone 21 finished on 27 September 2026, and that Milestone 22 is in development [6].
- Search results indicate that Safari does not ship WebDriver BiDi, and that WebKit work is in progress [40]. This fact was not confirmed on the source page.
- Google points to the Web Platform Tests dashboard as the source of truth for feature status [4]. This page does not list feature coverage per browser.

### 1.4 Main message types

The spec defines these modules: session, browser, browsingContext, emulation, network, script, storage, log, input and webExtension [1].

Commands use the form module.command. The names below appear in the spec text [1].

- **session:** session.status, session.new, session.end, session.subscribe, session.unsubscribe.
- **browsingContext:** browsingContext.create, browsingContext.close, browsingContext.getTree, browsingContext.navigate, browsingContext.reload, browsingContext.captureScreenshot, browsingContext.locateNodes, browsingContext.print, browsingContext.setViewport, browsingContext.traverseHistory.
- **script:** script.evaluate, script.callFunction, script.addPreloadScript.
- **input:** input.performActions.

Events also use the form module.event. The names below appear in the spec text [1].

- browsingContext.contextCreated, browsingContext.contextDestroyed.
- browsingContext.navigationStarted, browsingContext.domContentLoaded, browsingContext.load.
- log.entryAdded and script.message.

### 1.5 Transport

The spec uses JSON-RPC style messages [1]. A new session can ask for a WebSocket address with the webSocketUrl capability. The remote end then starts a WebSocket listener on a host and port [1].

### 1.6 Minimum implementation (analysis)

The list below is an analysis. Required items are the smallest set for a basic client. Optional items add features.

Required:

- A WebSocket listener that starts only when automation is on, and binds to loopback.
- session.status, session.new and session.end.
- session.subscribe for the events that the client needs.
- browsingContext.create, browsingContext.getTree, browsingContext.navigate, browsingContext.close and browsingContext.captureScreenshot.
- script.evaluate and script.callFunction.
- input.performActions for pointer and keyboard input.
- Error replies that follow the spec section 3.5, Errors [1].

Optional:

- browsingContext.reload, browsingContext.setViewport and browsingContext.traverseHistory.
- network, storage and emulation modules.
- script.addPreloadScript and script.message.
- log.entryAdded for console output.

## 2. Chrome DevTools Protocol (CDP)

### 2.1 What it is

CDP is the automation protocol that Chromium uses. Google calls it "proprietary" and states that it is "more efficient and powerful, but less interoperable" [5]. CDP defines commands and events in JSON files, grouped by domain [8, 9].

### 2.2 Maintainer and stability

- The Chrome DevTools team at Google maintains CDP. The devtools-protocol repository states that issues go to the Chromium bug tracker, under the Platform>DevTools>Platform component [7].
- The repository regenerates its JSON and TypeScript files from the Chromium source every day [7].
- The protocol viewer lists these versions: Tip-of-Tree, Stable (1.3) and V8 Inspector (Node.js) [3].
- The browser protocol file and the JavaScript protocol file both report version 1.3 [8, 9].
- The browser protocol file defines 53 domains. The JavaScript protocol file defines 6 domains [8, 9].
- Many domains carry an experimental flag in the JSON. Examples include Accessibility, Media, Memory, Storage and WebMCP [8].
- The JavaScript file marks the Console and Schema domains as deprecated [9].
- CDP is not a standard from a standards body. Google describes it as Chromium-specific [5].

### 2.3 Domains that matter for automation

- **Page:** navigation, lifecycle events, screenshots, frame tree, script injection.
- **Runtime:** JavaScript evaluation, function calls, console events, execution contexts.
- **DOM:** node description and node lookup.
- **Input:** mouse, keyboard and touch events.
- **Network:** requests, headers, cache and WebSocket events.
- **Fetch:** request interception.
- **Target:** tabs, browser contexts and attached sessions.
- **Emulation:** viewport, touch and device options.
- **Storage:** cookies and other storage data.
- **Security:** certificate errors.
- **Tracing:** trace capture.

### 2.4 Methods that Playwright sends to Chromium

The list below comes from six Playwright Chromium source files: crPage.ts, crInput.ts, crNetworkManager.ts, crExecutionContext.ts, crBrowser.ts and crDevTools.ts [10]. It is a partial list. It is not the full CDP surface that Playwright uses.

- **Page:** navigate, reload, captureScreenshot, startScreencast, stopScreencast, addScriptToEvaluateOnNewDocument, createIsolatedWorld, getFrameTree, getLayoutMetrics, setLifecycleEventsEnabled, bringToFront, close. Events: lifecycleEvent, frameNavigated, frameAttached, frameDetached.
- **Runtime:** enable, disable, evaluate, callFunctionOn, getProperties, addBinding, runIfWaitingForDebugger. Events: consoleAPICalled, executionContextCreated, executionContextDestroyed, exceptionThrown, bindingCalled.
- **Input:** dispatchMouseEvent, dispatchKeyEvent, dispatchTouchEvent.
- **Target:** createTarget, closeTarget, createBrowserContext, disposeBrowserContext, getTargetInfo, setAutoAttach. Events: attachedToTarget, detachedFromTarget.
- **Network:** setExtraHTTPHeaders, setCacheDisabled, setBypassServiceWorker. Events include webSocketCreated and webSocketFrameSent.
- **Fetch:** continueRequest, fulfillRequest.
- **Other:** DOM.describeNode, Storage get, set and clear cookies, Tracing start and end, Emulation.setTouchEmulationEnabled, Security.setIgnoreCertificateErrors.

## 3. How Playwright connects to each browser

### 3.1 Chromium

- Official docs state that Playwright uses open-source Chromium builds by default. Playwright also ships a headless shell [11].
- Official docs state: "Connecting over the Chrome DevTools Protocol is only supported for Chromium-based browsers." The method is connectOverCDP [12].
- Source code shows that the Chromium backend sends the CDP methods listed in section 2.4 [10].

### 3.2 Firefox

- Official docs state that Playwright Firefox "matches the recent Firefox Stable build." They also state that Playwright "doesn't work with the branded version of Firefox since it relies on patches" [11].
- The Playwright repository has a browser_patches folder with a juggler directory for Firefox [13, 14]. The official docs do not name the protocol.
- The Firefox backend source sends methods such as Browser.newPage, Browser.createBrowserContext and Browser.setRequestInterception [15].
- Source code also has a separate BiDi backend for Firefox. Playwright uses it when the channel name starts with moz-. The channel registry lists moz-firefox, moz-firefox-beta and moz-firefox-nightly [16, 19].
- The docs pages checked do not describe these channel names.

### 3.3 WebKit

- Official docs state that Playwright WebKit "is derived from the latest WebKit main branch sources." They also state that the branded Safari "doesn't work ... since it relies on patches" [11].
- The official docs do not name the WebKit protocol.
- The WebKit backend source sends methods in domains such as Page, Network, DOM, Dialog, Console and Emulation [17]. The domain names look like WebKit Inspector domains. This is an inference from the names, not a documented fact.

### 3.4 Connection over BiDi or CDP

- **CDP:** Official docs support a CDP connection to Chromium with connectOverCDP [12].
- **BiDi:** The docs checked do not describe a public API that connects Playwright to a third-party browser over BiDi [11, 12].
- The Playwright source has a BiDi backend. It includes bidiFirefox.ts, bidiChromium.ts and bidiOverCdp.ts. The last file imports the chromium-bidi package [18]. The Playwright server module connects these backends [20].
- Conclusion from the docs and the source: a third-party browser cannot count on a Playwright BiDi connection today. This is not an official statement.

### 3.5 Official and unofficial facts

| Topic | Official docs | Source code only |
| --- | --- | --- |
| Chromium uses CDP | Yes, connectOverCDP [12] | Method list in section 2.4 [10] |
| Firefox uses patched build | Yes [11] | Juggler directory [14] |
| WebKit uses patched build | Yes [11] | Method names [17] |
| Firefox BiDi channels | No | moz- channel prefix [16, 19] |
| Chromium BiDi channels | No | bidi- prefix check [16, 18] |
| BiDi connection to third-party browser | No | Backend exists [18] |

## 4. Minimum Playwright-compatible subset (analysis)

This section is an analysis. The project has not chosen Playwright compatibility. The table lists the browser calls that a basic script needs, for Chromium over CDP and for the BiDi equivalents.

| Step | CDP (Chromium) | BiDi equivalent | Level | Notes |
| --- | --- | --- | --- | --- |
| Launch | Process start, then a pipe or port | session.new | Required | Playwright starts the binary. ECHeeweb must accept its launch arguments. |
| New page | Target.createTarget, Target.attachedToTarget | browsingContext.create | Required | Needed for every test. |
| Navigate | Page.navigate, Page.lifecycleEvent | browsingContext.navigate, browsingContext.load | Required | Load state drives the wait. |
| Evaluate | Runtime.evaluate, Runtime.callFunctionOn | script.evaluate, script.callFunction | Required | Core of most scripts. |
| Click | Input.dispatchMouseEvent | input.performActions | Required | Needs element position from the DOM. |
| Fill | Input.dispatchKeyEvent | input.performActions | Required | Set values with evaluate if needed. Not verified. |
| Screenshot | Page.captureScreenshot | browsingContext.captureScreenshot | Required | Used in many test reports. |
| Wait | Page.lifecycleEvent, repeated Runtime.evaluate calls | browsingContext.domContentLoaded, browsingContext.load, script.evaluate | Required | Repeated calls work without events. |
| Close | Target.closeTarget, Target.disposeBrowserContext | browsingContext.close, session.end | Required | Needed for clean exit. |
| Console messages | Runtime.consoleAPICalled | log.entryAdded | Optional | Useful for diagnosis. |
| Network | Network events, Fetch | network module | Optional | Needed for request interception. |
| Dialogs and downloads | Page.javascriptDialogOpening, Page.handleJavaScriptDialog | browsingContext.handleUserPrompt, browsingContext.downloadWillBegin | Optional | Not needed for a basic script. |
| Cookies and storage | Storage.getCookies, Storage.setCookies | storage module | Optional | Needed for login tests. |
| Tracing and screencast | Tracing.start, Page.startScreencast | browsingContext.startScreencast | Optional | Large data. |
| Emulation | Emulation.setTouchEmulationEnabled | emulation module | Optional | Needed for device tests. |

Notes:

- The Playwright client talks to a Playwright server first. The server folder has a dispatchers folder [21]. This is a Playwright layer above the browser protocol. This page does not analyze it.
- The table lists methods that the source uses. The parameter shapes were not read in full.

## 5. Model Context Protocol (MCP)

### 5.1 What MCP is

MCP is an open protocol. It connects LLM applications to external data and tools. It uses JSON-RPC 2.0 messages [21]. The roles are hosts, clients and servers. Servers offer resources, prompts and tools [21].

The latest revision is dated 2026-07-28 [21, 22]. Revisions from 2025-03-26 to 2025-11-25 defined protocol-level sessions for Streamable HTTP. The 2026-07-28 revision removes them [24].

### 5.2 Transports

- **stdio:** The client starts the server as a subprocess. Messages are newline-delimited JSON-RPC on stdin and stdout. The server can write logs to stderr. Only valid MCP messages can go to stdout [23].
- **Streamable HTTP, 2025-06-18:** The server has one MCP endpoint that accepts POST and GET. The server can open an SSE stream. Sessions use the Mcp-Session-Id header [23].
- **Streamable HTTP, 2026-07-28:** Each message is an HTTP POST to one MCP endpoint. The reply is a JSON object or an SSE stream for that request. The GET stream and protocol-level sessions are removed [24].
- **Security for Streamable HTTP:** The spec requires Origin validation to block DNS rebinding. It recommends a bind to 127.0.0.1 and not to all interfaces. It recommends proper authentication [24].

### 5.3 Tools and resources

- **Tool fields:** name, title, description, inputSchema, outputSchema and annotations [25, 26].
- **Methods:** tools/list and tools/call [25, 26].
- **Errors:** Unknown tools and bad arguments return JSON-RPC errors. Tool failures return a result with isError set to true [26].
- **Annotations:** The spec requires clients to treat tool annotations as untrusted unless the server is trusted [26].
- **Human control:** The spec recommends that a person can deny each tool call and can see the tool inputs [25, 26].
- **Resources:** Each resource has a URI. Methods include resources/list, resources/read, resources/templates/list and resources/subscribe [27].
- **Resource security:** The spec requires servers to validate resource URIs. It recommends access controls for sensitive resources [27].
- **Stateful tools in 2026-07-28:** The protocol has no session. A tool that keeps state returns an explicit handle. The server checks authorization on each call [26].

### 5.4 Shape of a browser MCP server (analysis)

- **Transport:** stdio for a local host that starts ECHeeweb. Streamable HTTP only when needed, bound to loopback.
- **Read tools:** open or list tabs, read page text, take a screenshot.
- **Write tools:** navigate, click, fill, close tab.
- **Highest risk:** a tool that runs JavaScript in a page. Keep it off by default and separate from read tools.
- **Handles:** each tab is an opaque handle returned by a create tool [26].
- **Resources:** a page snapshot or screenshot can use a resource URI for a tab handle [27].
- **Security controls:** loopback address by default, a token for HTTP, an Origin check, a fixed tool list, and a log of tool use [24, 26].
- **Page content:** Treat text from a page as data. A page can contain text that tries to direct the model. This is a design concern, not a sourced fact.

## 6. Rust libraries

The table lists the libraries and projects that were checked. Dates are the latest version dates on crates.io. The search was targeted and not exhaustive.

| Crate or project | Role | License | Latest release | Fit with pure-Rust policy |
| --- | --- | --- | --- | --- |
| rmcp [28, 29] | Official MCP SDK, server and client | Apache-2.0 [29] | 3.12.1, 2026-12-02 [29] | Likely fits. Check the dependency tree for native TLS libraries. |
| chromiumoxide [30, 31] | CDP client that launches or connects to Chrome | MIT OR Apache-2.0 | 0.9.1, 2026-02-25 [30] | Client only. Its launch path starts Chrome, so use connect only. |
| chromiumoxide_cdp [32] | Generated CDP types for chromiumoxide | MIT OR Apache-2.0 | 0.9.1, 2026-02-25 [32] | Possible types source. Generation method not checked. |
| cdp-protocol [33] | Rust implementation of CDP | MIT | 0.3.2, 2026-07-02 [33] | Unknown. README not read. |
| headless_chrome [34, 35] | CDP browser automation | MIT | 1.0.22, 2026-06-11 [34] | Does not fit. Its feature list includes automatic download of Chromium binaries [35]. |
| webdriverbidi [36, 37] | WebDriver BiDi client | MIT | 0.5.0, 2026-11-27 [36] | Client only. It connects to an external driver such as geckodriver or chromedriver [37]. |
| webdriver-bidi [38] | Generated Rust types and commands for W3C BiDi | MIT OR Apache-2.0 | 0.1.0, 2026-10-05 [38] | Possible types source. Repository link returned 404 when fetched. |
| tungstenite [39] | WebSocket library | MIT OR Apache-2.0 | 0.30.0, 2026-07-11 [39] | Transport component for a BiDi listener. Check the dependency tree. |

Notes:

- No pure-Rust BiDi server crate or CDP server crate was found in the targeted search. This is not a claim that none exist.
- A client crate that starts or downloads a browser conflicts with the rule that shipped code must not start other programs.
- ADR-0002 defines the pure-Rust rules. Check each crate against it before use.

## 7. Fit with ECHeeweb policy

The table rates each option from sections 1 to 6. Cells use short answers. "Not applicable" means the option is a client or a transport, not a server feature.

| Option | Pure Rust | Automation default off | Loopback and token | Open standard | Notes |
| --- | --- | --- | --- | --- | --- |
| WebDriver BiDi server (section 1) | Yes, with a pure-Rust WebSocket crate | Yes, by design | Must add in ECHeeweb | Yes, W3C draft | Draft status. Firefox and Chrome ship it. Safari does not, per search results. |
| CDP server subset (section 2) | Yes, no server crate found | Yes, by design | Must add in ECHeeweb | No, Chromium-specific | Experimental domains. Playwright uses it for Chromium. |
| Playwright over CDP (section 3.1) | Not applicable, Playwright is Node.js | Not applicable | Not applicable | No | Official for Chromium only. |
| Playwright over BiDi (section 3.4) | Not applicable, Playwright is Node.js | Not applicable | Not applicable | Yes, the protocol is open | No public docs for third-party browsers. |
| MCP over stdio (section 5) | Yes, with rmcp | Yes, the host starts ECHeeweb | Not applicable, local process | Yes | Host starts the process. No network port. |
| MCP over Streamable HTTP (section 5) | Yes, with rmcp | Yes, if off by default | Must validate Origin, bind loopback, require token | Yes | The 2026 revision removes sessions. |
| rmcp (section 6) | Likely yes, check tree | Not applicable | Not applicable | Yes, Apache-2.0 SDK | Official SDK for MCP. |
| chromiumoxide (section 6) | Yes, client | Not applicable | Not applicable | No | Launch path starts Chrome. Not for shipped server code. |
| headless_chrome (section 6) | Yes, client | Not applicable | Not applicable | No | Downloads browser binaries. Does not fit. |
| webdriverbidi (section 6) | Yes, client | Not applicable | Not applicable | Yes | Needs external driver processes. Does not fit a server. |
| webdriver-bidi types (section 6) | Likely yes | Not applicable | Not applicable | Yes | Types only. Check generation. |
| tungstenite (section 6) | Likely yes, check tree | Not applicable | Not applicable | Not applicable | Transport component. |

## 8. Open questions

1. Is Playwright compatibility needed, or does a BiDi or CDP subset meet the CI and automation goals?
2. Can Playwright use ECHeeweb as a browser over BiDi? The public docs do not say so.
3. Should ECHeeweb implement the BiDi server, the CDP subset, or both?
4. Which MCP revision should ECHeeweb target? The 2026-07-28 revision removes sessions, and the 2025-06-18 revision defines them.
5. Should a browser MCP server expose a tool that runs JavaScript? If so, should it be off in every build?
6. Does rmcp pull in native TLS libraries through its HTTP client? The dependency tree was not checked.
7. Which WebKit or Safari status applies to the plan? The status came from search results.
8. What token format and socket permission model meet the policy on HATOS?
9. What does the experimental WebMCP domain in CDP do? Playwright source also has a webmcp.ts file. Its purpose was not checked.

Facts that were not verified:

- Firefox removed its partial CDP implementation in version 141. A search result says so. The Firefox page was not fetched.
- Safari does not ship WebDriver BiDi. The status came from search results. The web-features page was not fetched.
- The full list of BiDi script and input parameters was not read.
- The README for cdp-protocol was not read.
- The repository for webdriver-bidi returned 404 when fetched. Its generation method is unknown.
- The Chromium BiDi channel prefix (bidi-) was found in source code. The docs do not describe it.
- The W3C Web Platform Tests dashboard was not checked.

## 9. Sources

1. https://w3c.github.io/webdriver-bidi/ (editor copy, modules, commands, events, transport)
2. https://www.w3.org/TR/webdriver-bidi/ (W3C maturity level and date)
3. https://chromedevtools.github.io/devtools-protocol/ (CDP viewer and version selector)
4. https://developer.chrome.com/blog/webdriver-bidi (Google on BiDi, CDP, and Web Platform Tests)
5. https://developer.chrome.com/blog/webdriver-bidi-2023 (BiDi shipped versions and CDP quotes)
6. https://wiki.mozilla.org/WebDriver/RemoteProtocol/WebDriver_BiDi (Firefox milestones and Puppeteer support)
7. https://github.com/ChromeDevTools/devtools-protocol (repository README)
8. https://raw.githubusercontent.com/ChromeDevTools/devtools-protocol/master/json/browser_protocol.json (browser domains, experimental flags, version)
9. https://raw.githubusercontent.com/ChromeDevTools/devtools-protocol/master/json/js_protocol.json (JavaScript domains, deprecated flags, version)
10. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/chromium/crPage.ts (also crInput.ts, crNetworkManager.ts, crExecutionContext.ts, crBrowser.ts, crDevTools.ts in the same folder)
11. https://playwright.dev/docs/browsers (official browser support)
12. https://playwright.dev/docs/api/class-browsertype (connectOverCDP)
13. https://github.com/microsoft/playwright/tree/main/browser_patches (patch folders)
14. https://github.com/microsoft/playwright/tree/main/browser_patches/firefox (juggler directory)
15. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/firefox/ffBrowser.ts (also ffPage.ts)
16. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/firefox/firefox.ts (BiDi channel dispatch) and chromium/chromium.ts in the same folder (bidi- check)
17. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/webkit/wkPage.ts (WebKit methods)
18. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/bidi/bidiOverCdp.ts (also bidiFirefox.ts, bidiChromium.ts, bidiBrowser.ts)
19. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/registry/index.ts (moz-firefox channels)
20. https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/playwright.ts (BiDi backend setup)
21. https://modelcontextprotocol.io/specification/latest (MCP overview, latest revision 2026-07-28)
22. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports (2026 transports overview)
23. https://modelcontextprotocol.io/specification/2025-06-18/basic/transports (stdio and Streamable HTTP, 2025-06-18)
24. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http (Streamable HTTP, security, removed sessions)
25. https://modelcontextprotocol.io/specification/2025-06-18/server/tools (tools and security, 2025-06-18)
26. https://modelcontextprotocol.io/specification/2026-07-28/server/tools (tools, handles, security, 2026-07-28)
27. https://modelcontextprotocol.io/specification/2025-06-18/server/resources (resources and security)
28. https://github.com/modelcontextprotocol/rust-sdk (rmcp repository)
29. https://crates.io/crates/rmcp (rmcp version, date and license)
30. https://crates.io/crates/chromiumoxide (version, date and license)
31. https://github.com/mattsse/chromiumoxide (README on launch and connect)
32. https://crates.io/crates/chromiumoxide_cdp (version, date and license)
33. https://crates.io/crates/cdp-protocol (version, date and license)
34. https://crates.io/crates/headless_chrome (version, date and license)
35. https://github.com/rust-headless-chrome/rust-headless-chrome (README on Chromium download)
36. https://crates.io/crates/webdriverbidi (version, date and license)
37. https://github.com/TahaHachana/webdriverbidi (README on client role)
38. https://crates.io/crates/webdriver-bidi (version, date and license)
39. https://crates.io/crates/tungstenite (version, date and license)
40. https://web-platform-dx.github.io/web-features-explorer/features/webdriver-bidi (Safari status, from search results only)
