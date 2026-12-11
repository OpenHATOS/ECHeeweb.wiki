# Plan: Integrated headed and headless MVP

**Status:** accepted. The preview is on `main` since [af3ac75](https://github.com/OpenHATOS/ECHeeweb/commit/af3ac75).  
**Evidence:** `main` at `8ea1568`, `mvp` at `e4c6a1f`, wiki at `afa4667` (first draft). Progress on 2026-12-11: `main` at `0541492`.  
**Tracking:** [Issue #71](https://github.com/OpenHATOS/ECHeeweb/issues/71)  
**Design:** [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging), [ADR-0011](ADR-0011-Maintained-Boa-Forks), [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes). Engine and paint basis: [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [ADR-0008](ADR-0008-CPU-Rasterizer-Vello-Cpu). Prior work: [Plan-Headless-MVP](Plan-Headless-MVP).

## Result

Deliver a CPU browser with a window and a display-free CLI from the same source and release. Both modes use the same page engine. The window has tabs, address entry, back, forward, reload, link selection, scroll and basic form input. The CLI loads a page and writes a screenshot or the DOM. The release also has a tested WebDriver BiDi subset and optional MCP on stdio.

The first shared milestone delivers static pages in both modes. The next milestone adds scripts and DOM changes to both. BiDi and MCP follow the shared engine and can proceed in parallel after the input and event contracts stabilize. Release the result as an experimental preview. Track process isolation in [#7](https://github.com/OpenHATOS/ECHeeweb/issues/7) before a daily-browser release claim.

## Progress

The table shows the state on 2026-12-11.

| Step | State | Done | Open |
|---|---|---|---|
| 1. Shared architecture | Done | [RFC-0005](RFC-0005-Shared-Browser-Lifecycle-And-Packaging) and [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes). The `gui` feature gives the window build. The build with no default features is the static musl CLI. The register has `NX-0010` for `libxkbcommon` ([#72](https://github.com/OpenHATOS/ECHeeweb/issues/72)). | A check of the HATOS compositor with the CPU window. |
| 2. Shared static browser | Mostly done | One engine for the window and the CLI: Blitz page, subresources, `vello_cpu` paint, embedded fonts, tabs, address entry, history, reload, scroll, link selection and basic form input. | A test that compares window and CLI pixels. zstd ([#38](https://github.com/OpenHATOS/ECHeeweb/issues/38)). |
| 3. Shared script and input | In progress | Opt-in classic scripts with the maintained Boa forks ([ADR-0011](ADR-0011-Maintained-Boa-Forks)). Later commits add parser recursion limits, browser script APIs, the HTML scripting mode and navigation APIs. [Plan-Boacam](Plan-Boacam) starts the compatibility records. | The script time limit ([#67](https://github.com/OpenHATOS/ECHeeweb/issues/67)), the DOM binding RFC ([#49](https://github.com/OpenHATOS/ECHeeweb/issues/49)), the WPT baseline ([#50](https://github.com/OpenHATOS/ECHeeweb/issues/50)). |
| 4. Protocol adapters | Subset done | BiDi on loopback with a token and an `Origin` check. MCP on stdio, with `evaluate` only behind `--mcp-allow-script`. | The protocol RFCs ([#51](https://github.com/OpenHATOS/ECHeeweb/issues/51), [#60](https://github.com/OpenHATOS/ECHeeweb/issues/60)), BiDi failure tests, and a test with a real MCP client. |
| 5. Release | Not started | None | [#64](https://github.com/OpenHATOS/ECHeeweb/issues/64) to [#70](https://github.com/OpenHATOS/ECHeeweb/issues/70), [#21](https://github.com/OpenHATOS/ECHeeweb/issues/21), and the process model ([#7](https://github.com/OpenHATOS/ECHeeweb/issues/7)). |

The preview is for trusted pages only, because it has no sandbox.

## What exists

| Source | Evidence and use |
|---|---|
| [Remote main](https://github.com/OpenHATOS/ECHeeweb/tree/8ea1568) | Eight crates, crate rules, vendored Boa, a tested HTTP client and a default tracker list. The binary prints a version. The engine, paint, fonts, JS and transport shells do not yet form a browser. |
| [PR #27](https://github.com/OpenHATOS/ECHeeweb/pull/27) | Iced chrome, tabs, history, a Blitz page, CPU frames, pointer and scroll support, and PNG output. The screenshot path can return success for an error page. The Boa adapter evaluates scripts but has no live DOM bindings or page script loader. The PR has merge conflicts. |
| [PR #28](https://github.com/OpenHATOS/ECHeeweb/pull/28) | Brotli major update. Keep this independent of the engine port. Check decoding and body limits if the update lands first. |
| [Headless plan](Plan-Headless-MVP) and [RFC-0001](RFC-0001-Headless-Engine-Architecture) | The spikes support Blitz, CPU paint, embedded fonts and Boa. The RFC gives useful boundaries. Its mode scope, thread plan and CLI need a joint design. |
| [Issue #71](https://github.com/OpenHATOS/ECHeeweb/issues/71) | Lists crate, dependency, Boa, blocklist and platform conflicts. The window belongs in the first milestone instead of after M5. |

## Design decisions

| Area | Proposal and reason |
|---|---|
| Integration | Use current `main` as the landing base. Port useful pieces from PR #27 in small commits. Use its code and fixtures as evidence of a working render path. Keep the main network tests and vendoring records. Regenerate the lockfile for the combined graph. |
| Crate boundaries | Keep the existing eight crates for this release. Move history, settings and navigation from `echeeweb-core` to the engine as needed. Keep address text normalization and presentation in the binary. Only the engine uses Blitz. Place the Blitz network adapter there, above the network crate. Use concrete types until a second implementation or a test needs an interface. |
| Page ownership | The engine owns each context, its history, viewport, DOM, input and realm. An engine worker owns thread-local page state. Start with one worker per context, bounded context counts and bounded queues. Keep Iced on the OS UI thread and asynchronous I/O on the runtime. Use typed commands, events and CPU frames across threads. Use context and navigation IDs to discard stale results. Cancel or discard work on close. Measure memory and responsiveness on HATOS before the release. |
| Shared lifecycle | Define navigation commit, load completion, resource failure, cancellation, and capture readiness. Use event-driven resource completion. Resolve layout before hit tests and frame capture. Define CSS pixels, device scale and scroll coordinates once. Iced displays the frame and sends input to the engine. The CLI and protocol capture commands read that same frame path. |
| Network | Keep the main client, bounded decoders and one default tracker list. Port zstd as a small decoder change with a size limit and loopback tests. Preserve TLS checks and check tracker policy before each request and redirect. Use one in-memory cookie jar per browser session. Give automation an empty session separate from the window. Enforce the advertised third-party cookie rule or omit its setting until it works. Apply one URL policy to links, redirects and resources. Start with HTTP(S) and browser-owned pages. Add local document input only after a design limits file access to an explicit user or CLI action and defines subresource rules. |
| Paint and fonts | Use Blitz to generate the scene and `echeeweb-paint` to render with Vello CPU. Keep Iced's CPU rasterizer for the chrome. Use the embedded font set and script fallback from the headless spike in both modes. Carry the font licenses. Add alpha conversion tests for PNG output. Check scrollable overflow and non-Latin text. |
| JavaScript | Use vendored Boa 0.22 in both modes, subject to a combined musl build. Port useful console and disabled-mode behavior from the GUI adapter. Add the real DOM host, node lifetime rules and one realm per active document. Replace the realm on cross-document navigation. Start with classic scripts and a fixture that changes the DOM and handles input. Define and test execution limits before default script execution. Defer SpiderMonkey for both modes. |
| Launch and package | Use `echeeweb [URL]` for the window and `echeeweb --headless --screenshot FILE --window-size W,H URL` for CLI capture. Add `--dump-dom` and preserve the preview syntax `--screenshot URL OUT.png` as a documented alias if practical. Give CLI fetch or TLS failures a nonzero exit code. Show readable errors in the window. Build a GUI-enabled binary with both modes and a GUI-free static build from the same release tag if desktop linkage prevents one portable binary. Test headless startup with no display or compositor libraries. |
| Automation | Start endpoints only with explicit flags. Use `--bidi` in the protocol proposal and resolve the conflicting `--remote-debugging-port` example there. Bind BiDi to loopback with per-launch authentication and an Origin policy. Use MCP stdio with process or pipe access as the permission boundary. Keep script evaluation off by default for MCP. Both use the shared commands and independent temporary sessions. Defer CDP and Playwright claims until a client test proves compatibility. |

## Work order and acceptance

1. **Agree on the shared architecture.** Use #71 for scope and the interface change. Draft a successor to RFC-0001 with the command API, lifecycle, both frontends and packaging. Verify feature graphs for GUI-enabled and GUI-free builds. Preserve the existing Windows register ID and assign new IDs only to actual platform dependencies. Check the HATOS compositor with a CPU window early. Static musl CI checks the CLI artifact. A compositor test checks the window.
2. **Land the shared static browser.** Port the Blitz page and subresource adapter, the paint and font code, and the useful GUI shell. Use #38 and #40–43. Retain #36, #37 and #39 as completed baseline tasks. Use one local fixture for CSS, images, fonts, redirects and a blocked resource. Compare headless and window content pixels with the same viewport and scale. Include a real window smoke test with tabs, input, reload and scroll. Keep Slashdot as an optional compatibility check.
3. **Land shared script and input support.** Use #49 before #44–48, and #50 for the WPT baseline. Define script order, event and microtask order, and layout invalidation. Prove a click and typed input change the live DOM and the next frame through both modes. Check navigation cancellation and realm replacement. Add bounded execution before release. Give fetch, XHR and storage their policy checks before the engine exposes them.
4. **Add the two protocol adapters.** Use #51 and #11 for the BiDi design, then #52–59. Use #60 before #61–63. First prove session creation, navigation, input and a screenshot on the shared fixture. Add lifecycle events and the agreed script subset. Check failures for missing credentials, wrong Origin, closed contexts and unsupported commands. Check that normal launch and plain headless launch open no automation listener and consume no protocol input.
5. **Release both modes together.** Use #64–70 and #21. Run privacy capture, protocol and TLS review, input fuzz tests, and checks of page, network, frame and script limits. Test HATOS x86-64 with the actual desktop if available. Record any platform checks that remain open. Run formatting, Clippy, workspace tests, crate rules, native reports, dependency licenses and the musl release build. Check both build graphs on the supported targets. Publish checksums, font and dependency notices, versioned CLI examples, protocol coverage and preview limits.

## Port and review checklist

- Keep valuable GUI behavior from PR #27. Check redirected reload history, stale navigation results, overflow scroll and DPI input.
- Check the network review findings against main's client. Cover redirects, final URL, HTTP/2 scheme, certificate failures, decoded-size limits and tracker matches.
- Use main's dependency-edge checks. Verify the build-tool edge case from the PR review.
- Keep the real-window screenshot tools if they pass tests for output paths and argument handling. Keep process launch in tooling.
- Coordinate #14, #17 and #8 with the release checks. Use #10 for engine questions beyond the new RFC. Defer media, persistent profiles, full DevTools and extra architecture targets from the combined preview.

## Wiki and website changes

This proposal changes no accepted decision. After approval and the related code change, update the plan and RFC indexes. Write a successor ADR to extend the Boa decision to both modes. Link ADR-0007 and ADR-0008 as the engine and paint basis. Use a successor ADR if the platform or package decision changes ADR-0006. Update the PRD release scope and link the retained headless plan as prior work. Update the website with the code for each launch mode, privacy control, protocol and known limit.

Use the existing direct-to-main workflow for small, checked implementation commits. Record wiki changes in their commit messages. Retire PR #27 after its useful changes and review findings have a disposition in #71.
