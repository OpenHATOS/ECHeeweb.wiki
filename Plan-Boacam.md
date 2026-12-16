# Boacam implementation plan

- **Status:** Draft
- **Code baseline:** ECHeeweb `0311d43`
- **Reference revisions:** V8 `9e832d3257cc08541af52482ed76cfe979d9a759` and SpiderMonkey `da311f31184c0e963c201dc03b40e4be946ae31e`

Boacam is a proposed Rust implementation of the JavaScript engine and its browser host interfaces. The development work starts with characterization tests. The engines and browsers named below give reference observations for those tests.

The end state includes ECMAScript, the WebAssembly JavaScript interface, and the browser APIs necessary for the compatibility target. The reference browsers are Chrome and Firefox. The full rewrite replaces the Boa frontend, interpreter, heap, and built-ins. The compatibility target is observable behavior for the agreed standards and browser API surface. Track reference-engine throughput and startup separately from semantic parity. The initial deliverable runs on HATOS x86-64 and on the x86-64 development workstation. The default renderer uses the CPU.

## 1. Characterization tests before the rewrite

### 1.0 Baseline status

Stage 0 is complete for the selected cases. The browser uses the Boa fork in `vendor/echeeweb_engine`.
[PR #111](https://github.com/OpenHATOS/ECHeeweb/pull/111) added the [shell suite](https://github.com/OpenHATOS/ECHeeweb/blob/6560336/xtask/compat/shell.toml) in `6560336`.
The runner accepts tests without feature tags and tests with only the 17 standard tags in the list.
The report identifies excluded tags and host requirements.
Selected tests that require `$262`, agents, realms or a specified `CanBlock` value get `fixture_failure`.
The first review found two errors.

- **Reference shell.** [PR #110](https://github.com/OpenHATOS/ECHeeweb/pull/110) corrected [issue #106](https://github.com/OpenHATOS/ECHeeweb/issues/106).
  The d8 driver runs the prelude and the test as two classic scripts in one realm.
  The [tests on d8 15.9.128.52](https://github.com/OpenHATOS/ECHeeweb/issues/106#issuecomment-7716000082) failed with indirect `eval` and passed with `d8.file.execute`.
  The runner checks global variables, lexical declarations and declaration conflicts before it accepts results.
  If a script check fails, all cases get `fixture_failure`.
  The shell cannot distinguish a parse error from a runtime exception. Negative cases still get `fixture_failure`.
- **Browser host.** [PR #108](https://github.com/OpenHATOS/ECHeeweb/pull/108) corrected [issue #107](https://github.com/OpenHATOS/ECHeeweb/issues/107) in `1f3408a`.
  The browser keeps the original error text and runs the promise callback before the next script.
  The [loopback test](https://github.com/OpenHATOS/ECHeeweb/blob/1f3408a/crates/echeeweb/tests/fixtures/checkpoint.html) gave `start-throw-job-next` in ECHeeweb, Chrome 159.0.8154.59 and Firefox 162.0.
  Each browser gave the same result in window and headless modes.

Use the [baseline checklist](https://github.com/OpenHATOS/ECHeeweb/issues/75) before work on the parser.

1. Check global declarations and error phases for each shell.
2. Record the actual shell options and the source of each random seed.
3. Identify each shell that cannot control the seed.
4. Count files and test variants separately.
5. Give the reason for each test exclusion.
6. Compare typed values and event order across all three runs.
7. Record the startup time and peak memory use of Boa on the same test system.

Use the [CI report](https://github.com/OpenHATOS/ECHeeweb/issues/84) to show the results for each engine and feature.
Keep the shell results separate from the browser results.
At stage 1, run the [browser tests](https://github.com/OpenHATOS/ECHeeweb/issues/82) with Boa before and after the [adapter change](https://github.com/OpenHATOS/ECHeeweb/issues/85).
Run each test again with Boacam as soon as it can run the script.

### Browser fixture results

[PR #112](https://github.com/OpenHATOS/ECHeeweb/pull/112) added the [browser procedure](https://github.com/OpenHATOS/ECHeeweb/blob/e94683c/web/src/content/docs/automation/compatibility.md#run-the-browser-fixtures) in `e94683c`.
The [evidence for #82](https://github.com/OpenHATOS/ECHeeweb/issues/82#issuecomment-7718108339) includes input hashes for all six configurations.
The runner used three repetitions per configuration. All 18 logs passed validation.
The counts below apply to each repetition.

| Browser | Mode | Pass | Incorrect result | Fixture failure |
| --- | --- | ---: | ---: | ---: |
| Chrome for Testing 159.0.8154.59 | Headed and headless | 15 | 0 | 0 |
| Firefox 162.0 | Headed and headless | 15 | 0 | 0 |
| ECHeeweb with Boa | Headed and headless | 8 | 7 | 0 |

All runs reported `checkpoint-test` and the DOM sequence `start-throw-job-next` for [#107](https://github.com/OpenHATOS/ECHeeweb/issues/107).
All browsers passed the HTTPS, layout, form, HTTP redirect, HTML refresh, fallback and current-tab publisher tests.
The server received the two WPT helper requests in a different order on some Chrome runs.
Each file arrived once. The logs retain the request order.

ECHeeweb did not give the expected DOM and storage results.
The new-tab link opened in the same context.
The window followed the script redirect. Back repeated the redirect.
Headless mode stopped at the script page.
The two DOM WPT cases gave no completion report.
All three WPT cases gave blank images.
The runner rejects two equal blank images in the HTML test.

Use these cases for the [adapter comparison](https://github.com/OpenHATOS/ECHeeweb/issues/85).
Keep the differences visible in the [CI report](https://github.com/OpenHATOS/ECHeeweb/issues/84).
The runner uses a new capture directory for each process.
For a manual F8 test after a sudden stop, select a new directory.
Files from the previous capture can stay in `pending`.

### Compatibility records

[PR #109](https://github.com/OpenHATOS/ECHeeweb/pull/109) added version 2 of the [result format](https://github.com/OpenHATOS/ECHeeweb/blob/main/web/src/content/docs/automation/compatibility.md#version-2-records) in `0c1b91d`.
The validator checks typed values, object identity, error phases, observation hashes and outcome totals.
The shell records the execution stage and a Boolean value for the completion signal.
This value does not represent the return value of a JavaScript expression.

Boa and SpiderMonkey 162.0 passed the two variants of one Test262 case three times each.
See the [test procedure](https://github.com/OpenHATOS/ECHeeweb/pull/109) and [input hashes](https://github.com/OpenHATOS/ECHeeweb/issues/80#issuecomment-7714511600).
These results cover one case. They do not establish the baseline.

The d8 command sets a seed of 1. The Boa and SpiderMonkey commands do not set a seed.
Keep tests that depend on random values out of the deterministic set until the runner can control this input.
The [shell procedure](https://github.com/OpenHATOS/ECHeeweb/blob/6560336/web/src/content/docs/automation/compatibility.md#run-the-shell-suite) uses 12 Test262 files. It also uses two upstream regression tests and one local test.
The local test checks object lifetime across two garbage collections and a promise job.
The runner checks module imports and async completion before each repetition.
It rejects completion signals from the prelude and its promise jobs.

The [results for issue #81](https://github.com/OpenHATOS/ECHeeweb/issues/81#issuecomment-7717222946) cover 21 variants in three repetitions on each shell.
The case IDs and fixture hashes agreed across all nine logs.
Boa and SpiderMonkey passed all 21 variants in each repetition.
The d8 shell passed 16 variants. Five negative variants had no reliable error phase.
The runner reports these five as `fixture_failure`.

### Stage 0 exit evidence

[PR #115](https://github.com/OpenHATOS/ECHeeweb/pull/115) added the [CI procedure](https://github.com/OpenHATOS/ECHeeweb/blob/f4aec3f/web/src/content/docs/automation/compatibility.md) in `f4aec3f`.
The [local run](https://github.com/OpenHATOS/ECHeeweb/issues/84#issuecomment-7723093145) gave 459 results in 27 logs.
The [CI run](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49463784873) gave the same [results for each feature](https://github.com/OpenHATOS/ECHeeweb/issues/84#issuecomment-7723252454).
CI runs eight configurations and checks three recorded d8 logs.
Set `ECHEEWEB_D8` to the specified d8 executable to repeat all nine configurations.

Each configuration gave the same results three times.
The check compares case IDs, typed observations, event order, error phases and input data.
Two WPT support scripts can arrive in either order because the browser requests them at the same time.
The logs retain the actual order.
The five d8 fixture failures and seven browser errors in each mode remain open for comparison.
These results give no release exception.

The [Boa measurement](https://github.com/OpenHATOS/ECHeeweb/issues/95#issuecomment-7723096606) used three new debug processes on a Ryzen 7 5800X.
The median time from process start to exit was 7.924332 ms.
The median peak resident set size was 23,652 KiB.
Use the same workload and build options for the next comparison.
The [live site results](https://github.com/OpenHATOS/ECHeeweb/issues/83#issuecomment-7722402152) stay separate from CI.
[Issue #93](https://github.com/OpenHATOS/ECHeeweb/issues/93) requires new browser evidence before release.

### Stage 1 interface and evidence

[PR #116](https://github.com/OpenHATOS/ECHeeweb/pull/116) added the shared realm interface in `6f5cc6e`.
The window and the headless browser use the same realm constructor.
The private Boa adapter owns the values and the job queue.
The realm checks handle ownership and reports typed exceptions.
A script exception takes priority over a checkpoint error.
Local debugger hooks can observe the script and the checkpoint.

The [first run](https://github.com/OpenHATOS/ECHeeweb/issues/85#issuecomment-7739144284) and the [adapter run](https://github.com/OpenHATOS/ECHeeweb/issues/85#issuecomment-7739396696) gave the same 90 results.
The [CI run](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49584300069) also gave the same typed observations and event order.
The seven known differences in each mode remain.
The [test procedure](https://github.com/OpenHATOS/ECHeeweb/blob/6f5cc6e/web/src/content/docs/automation/compatibility.md#run-the-browser-fixtures) selects Boa explicitly.
The fixture build rejects Boacam until it can execute browser scripts.
The module method reports an unsupported operation.
[Issue #92](https://github.com/OpenHATOS/ECHeeweb/issues/92#issuecomment-7739174039) tracks the first comparison with Boacam.
[ADR-0013](ADR-0013-Shared-JavaScript-Interface) is a proposal. [ADR-0012](ADR-0012-Boa-For-The-Window-And-Headless-Modes) stays in force.

### Stage 2 parser and scope checks

[PR #117](https://github.com/OpenHATOS/ECHeeweb/pull/117) added the Rust frontend in `f8a1393`.
Boacam uses Oxc 0.163.0 for tokens, syntax, and static checks.
The frontend keeps the original UTF-16 units and the source spans.
It records scopes, declarations, and references.
It also records legacy call targets for a runtime error.
The browser still uses Boa.

The [CI run](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49601134855) used Test262 revision `3cd87557820ed0ddc5570f4ce0db09b7dc45e8d9`.
The feature list selected 24,470 paths and excluded 29,523 paths.
All 45,776 selected variants passed the syntax check.
This total includes 3,824 expected syntax errors.
The [test procedure](https://github.com/OpenHATOS/ECHeeweb/blob/f8a1393/web/src/content/docs/automation/compatibility.md#check-the-boacam-frontend) gives the command and the report format.
The test does not execute the scripts.

The frontend limits the input to 4,194,304 UTF-16 units and the delimiter depth to 192.
It also limits work per expression and permits 16 legacy target repairs per input.
A comment or a literal can reach a limit.
Check these limits again before the browser uses Boacam for web content.

### Stage 2 bytecode and verification

[PR #118](https://github.com/OpenHATOS/ECHeeweb/pull/118) added the compiler and verifier in `0cdfc0f`.
The compiler keeps the source spans and the original literal units.
The bytecode has no reference to the parser arena or to a JavaScript heap.
The entry point is block zero.
A jump stays in one block.
A structured operation can use a child block later, for example, for each loop iteration.
The verifier checks operands, name references, declaration sites, branch targets, stack depths and links between blocks.
Each path to a program point has the same stack depth.
The [developer procedure](https://github.com/OpenHATOS/ECHeeweb/blob/0cdfc0f/web/src/content/docs/automation/compatibility.md#inspect-the-bytecode) gives the limits and the unit test command.

The [CI run](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49618607682) used the same Test262 revision and feature list as the parser check.
The compiler emitted 13,841,344 instructions for 41,952 variants.
The verifier accepted all these variants.
The parser rejected all 3,824 expected syntax errors.
The feature list excluded 29,523 paths.
The tests include invalid bytecode, stack overflow, invalid control flow and a recoverable compiler depth error.
These results complete the stage 2 checks.
They give no evidence of runtime compatibility.
[Issue #88](https://github.com/OpenHATOS/ECHeeweb/issues/88) covers the interpreter and heap.
The browser still uses Boa.

### Stage 3 interpreter and heap

[PR #120](https://github.com/OpenHATOS/ECHeeweb/pull/120) completed [issue #88](https://github.com/OpenHATOS/ECHeeweb/issues/88) in `83a4e83`.
The Rust interpreter executes verified classic scripts in a separate realm.
It uses explicit frames for calls, closures, loops and exceptions.
The collector traces environments, live handles, callback arguments and pending results.
A callback can return or throw the original argument after a collection.
Each handle identifies its arena, slot and generation.
The browser still uses Boa.

The [developer procedure](https://github.com/OpenHATOS/ECHeeweb/blob/83a4e83/web/src/content/docs/automation/compatibility.md#check-the-boacam-interpreter) gives the commands, API and limits.
The [semantic tests](https://github.com/OpenHATOS/ECHeeweb/blob/83a4e83/crates/echeeweb-js/src/boacam/runtime/tests.rs) compare 53 script results with expected values and Boa.
Both normal and stress collection passed.
Two separate checks agree with local V8 and differ from Boa.
They cover a reference to a later lexical declaration in a loop header and the conversion of a large hexadecimal string.
Other tests cover cycles, callbacks, invalid handles, nested script tasks and resource limits.

The [CI run](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49634571954) used the Test262 revision from stage 2.
The [runtime suite](https://github.com/OpenHATOS/ECHeeweb/blob/83a4e83/xtask/src/compat_run/interpreter.rs) selects 25 synchronous scripts with the original assertion files.
Each script ran in strict and non-strict mode under normal and stress collection.
All 100 runs passed. The artifact contains `interpreter.tsv`.
The separate frontend report covers 45,776 variants. It does not measure execution.

A resource limit can interrupt a script after a host call or a change to a variable.
An [interruption test](https://github.com/OpenHATOS/ECHeeweb/pull/120#issuecomment-7748550661) left a global variable without an initial value.
A new realm accepted the same declaration.
For [issue #67](https://github.com/OpenHATOS/ECHeeweb/issues/67) and [host integration](https://github.com/OpenHATOS/ECHeeweb/issues/92), discard the interrupted document realm before a retry.
Do not assume that the interpreter can reverse a host call.
Realm limits do not control total browser memory.

These results complete the stage 3 checks for the selected scripts.

### Stage 4 object model and built-ins

[PR #121](https://github.com/OpenHATOS/ECHeeweb/pull/121) implements [issue #89](https://github.com/OpenHATOS/ECHeeweb/issues/89) in `dddbe17`.
The Rust interpreter supports property descriptors, prototypes, classes, proxies, collections, typed buffers, regular expressions, Intl and weak references.
A live function keeps its realm in memory. The collector can release a realm if no live object or active script needs it.
The browser continues to use Boa.

The [test matrix](https://github.com/OpenHATOS/ECHeeweb/blob/dddbe17/web/src/content/docs/automation/compatibility.md#check-object-and-built-in-behavior) identifies the tests and limits for each group.
The [audit procedure](https://github.com/OpenHATOS/ECHeeweb/blob/dddbe17/web/src/content/docs/automation/compatibility.md#audit-boacam-coverage-by-built-in) uses 11 artifacts from [one CI workflow](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49892177082).
Each script has one entry in the totals. A syntax test checks only the source code.

| Test262 directory | Default execution | Syntax only | Proposal only | No script report | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| built-ins | 22,073 | 192 | 0 | 1,638 | 23,903 |
| intl402 | 3,417 | 0 | 4 | 0 | 3,421 |

The four locale scripts test the `canonical-tz` proposal.
Two language scripts test the proposed restriction on private elements.
The [datetime-intl.tsv report](https://github.com/OpenHATOS/ECHeeweb/issues/89#issuecomment-7784324243) uses Test262 `61dc4de40b466df629a796773055b825e7a9e8fe`.
All other Test262 reports use `3cd87557820ed0ddc5570f4ce0db09b7dc45e8d9`.

ICU4X 2.4.0 supplies Unicode 18.0.0 and CLDR 49.0.0 data. The emoji sequences use Emoji 17.0.
Intl and Temporal use IANA 2026f zone data.
Of the 1,638 scripts without a report, 453 supply ranges for a [Rust test](https://github.com/OpenHATOS/ECHeeweb/actions/runs/49892177082/job/153756037110).
The test checked 3,527 patterns. The two Unicode versions have 90 different property tables.
[Issue #90](https://github.com/OpenHATOS/ECHeeweb/issues/90) covers 1,172 scripts for async execution and agents.
[Issue #91](https://github.com/OpenHATOS/ECHeeweb/issues/91) covers 13 module scripts.

[Issue #92](https://github.com/OpenHATOS/ECHeeweb/issues/92) covers browser access and policy checks for dynamic code.
ECHeeweb passed eight of 15 local browser tests in each mode.
[Issue #93](https://github.com/OpenHATOS/ECHeeweb/issues/93) requires new browser tests after integration.
No difference has approval for the [release audit](https://github.com/OpenHATOS/ECHeeweb/issues/96).

### 1.1 Reference runners and records

1. Pin the ECMAScript edition, Test262 revision, and Web Platform Tests (WPT) revision.
2. Pin the two shell builds and the two browser builds. Record their versions, source revisions, runtime flags, and artifact hashes.
3. Run the shell corpus in V8 `d8`, SpiderMonkey `js`, and the current Boa backend.
4. Run the browser corpus in Chrome, Firefox, and ECHeeweb in headed and headless modes.
5. Record the commands, environment, fixture hashes, exit categories, and normalized results.
6. Run the reference corpus three times with a fixed seed. Investigate inconsistent results before you approve a baseline.
7. Put the first baseline in CI before work starts on the replacement parser.

Use one manifest for the shell cases. It gives the test ID, source, feature, script or module mode, flags, and timeout. It also gives the assertion, expected phase, and source reference. Preserve Test262 harness features such as `$262`, realms, agents, and `$DONE`. Run strict and non-strict variants as the metadata specifies. Preserve the distinct parse, resolution, and runtime failure phases.

Use a normalized result format for typed values, property descriptors, thrown errors, and event order. Preserve UTF-16 code units, negative zero, NaN, infinity, BigInt values, and separate object and symbol identities. Keep the reference result, candidate result, and reason for each accepted difference. Standard allowances for locale, output format, and timing need explicit rules. A specification or a review of the applicable test decides what to do when the reference engines disagree.

Record these result classes separately: pass, incorrect result, unsupported feature, expected failure, crash, timeout, and fixture or oracle failure. Count each class in the report. An unsupported feature counts against coverage until it works. Each expected failure has an issue, an affected revision, a reason, and an owner.

### 1.2 Initial test inventory

| Layer | Characterization cases |
|---|---|
| Source and parser | UTF-8 and UTF-16, lone surrogates, BOM, CRLF, source locations, escapes, regex versus division, templates, ASI, strict mode, early errors, declarations, destructuring, private names, and modules. Test large valid input and the existing nesting-limit behavior. |
| Values and semantics | Numeric corner cases, coercion and side effects, equality, property order, descriptors, prototype mutation, arrays with holes, symbols, BigInt, proxies, iterators, generators, classes, closures, TDZ, direct and indirect eval, and exception paths through finally. |
| Built-ins | String and Unicode operations, regular expressions, JSON, collections, typed arrays, resizable buffers, Atomics, shared memory, Date, Intl, weak references, and finalizers. Fix locale and time zone for comparable tests. |
| Async and modules | Job and task order, thenable assimilation, rejection reports, async generators, import cache, live bindings, cycles, top-level await, dynamic import, and error propagation. |
| Heap and embedder | Cross-realm identity, roots across callbacks, cycles, weak maps, host-object lifetime, exceptions during host calls, pending jobs at teardown, and repeated document creation and close. Use stress-GC and memory limits. |
| WebAssembly | Binary validation, trap categories, imports and exports, memory and table limits, JavaScript value conversion, JS promises from compilation APIs, and browser loading paths. |
| Browser host | Script order, `noscript`, DOM mutation and layout, event propagation and default actions, click and keyboard input, form submission, timers and microtask checkpoints, URL and history, cookies and storage, networking policy, workers, and navigation cancellation. |
| Browser integration | Headed and headless fixture flows, screenshots, same-document navigation, redirects, new browsing contexts, and opt-in BiDi and MCP commands. |
| Resistance to faults | Deep grammar and module graphs, repeated interrupts, invalid bytecode, GC during host callbacks, and resource exhaustion in parsing, execution, or regular expressions. Confirm recoverable limits and teardown. |

Use Test262 for ECMAScript and the [WebAssembly specification tests](https://github.com/WebAssembly/spec/tree/main/test/core) for the Wasm core. Use WPT and original local fixtures for host and browser behavior. Use the two upstream shell suites for additional regressions. Record the license of each imported test corpus. Keep original test metadata and notices. [Test262](https://github.com/tc39/test262), [WPT](https://web-platform-tests.org/)

Use a loopback HTTP and HTTPS fixture server with deterministic content, controlled delays, and resource request logs. Compare URL, DOM, events, requests, and selected paint regions. Full-page pixel equality across engines is unsuitable because antialiasing and fonts can differ. Use fixed fonts, scale, viewport, color scheme, locale, and time zone for local comparisons. Store event traces and PNGs with a failed case.

### 1.3 Live end-to-end browser tests

Use visible controls and real pointer or keyboard actions. Compare the final rendered behavior in ECHeeweb, Chrome, and Firefox.

| Site and scenario | Actions and pass evidence |
|---|---|
| [Google Search](https://www.google.com/) | Open the home page. Type a fixed public query such as `Rust programming language`. Submit with Enter. Require a visible organic result list. Click a visible result, then require the destination URL and a visible content heading. Back must return to the results. An interstitial does not satisfy the results assertion. |
| [Slashdot](https://slashdot.org/) | Find a visible story that has a source link. Read its target. Click the source link and wait for the publisher to load. Accept the expected tab or window transition. Require the destination host, a meaningful title, and visible article content. |
| [Wikipedia](https://en.wikipedia.org/wiki/Rust_%28programming_language%29) | Load the Rust article. Click a contents link and check the fragment and scroll position. Click an internal article link. Check its heading and the Back behavior. |
| [MDN Promise reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) | Open the reference page. Check that it renders the Promise heading and an example. Click a link to an API method and check the destination and its visible heading. |
| [GitHub Rust repository](https://github.com/rust-lang/rust) | Open the public repository page. Open the Code menu. Check menu visibility and dismiss it using Escape. Open a visible repository file and check the file view and rendered contents. |

For Google, use loopback cases for an HTTP redirect, an HTML refresh, a script navigation, and a fallback link. Assert the final content, redirect order, and Back behavior. For Slashdot, use a second loopback origin as the publisher. Exercise links that open in the current tab and a new tab. Route actions through the normal input path in each browser mode. Use semantic roles and labels where available.

Each flow has a deterministic equivalent on loopback. The loopback suite runs on every change and can block a merge. Run the live suite on an explicit command and on a low-rate schedule in CI. Use clean, logged-out sessions, a fixed locale, bounded retries for transient failures, and no personal queries or credentials. The runner must respect site limits. Record consent pages, access challenges, rate limits, outages, and changed selectors independently of engine failures. A challenged or inconclusive run cannot count as a pass.

Record the page and action at failure, the URL chain, a redacted DOM or accessibility snapshot, console errors, and a screenshot. Redact cookies, tokens, session identifiers, and private input. Record which reference browsers completed the same flow. Supplement each reproducible live failure with a small local regression fixture. The fixture preserves the browser behavior under test and gives CI a stable check.

For the initial browser release gate, require a confirmed headed and headless Google results click and Slashdot publisher click on x86-64. Also require the local equivalents on every change. Require a satisfactory result for each site in the live support matrix at a release candidate. Re-run a site when the oracle reports an inconclusive result. Keep Google and Slashdot failures open until the original visible flows pass.

#### Live test status after [#113](https://github.com/OpenHATOS/ECHeeweb/pull/113)

[Issue #83](https://github.com/OpenHATOS/ECHeeweb/issues/83) adds the [live test procedure](https://github.com/OpenHATOS/ECHeeweb/blob/main/web/src/content/docs/automation/compatibility.md#run-the-live-browser-checks).
The command needs `--live` and an isolated X display.
The workflow accepts a manual request on the default branch.
The schedule needs the repository variable `BOACAM_LIVE_ENABLED=true`.
It permits two runs each month.

Each test uses a new profile.
The runner records observed hosts, actions, tab counts, script error flags, DOM tag counts and coarse images.
A report cannot show intermediate redirects between observations.
The workflow keeps redacted files for five days.
Only a complete test in all three browsers gives a pass for that mode.

| Site | Chrome and Firefox | ECHeeweb with a window | Headless ECHeeweb |
| --- | --- | --- | --- |
| Google | Search challenge in both modes | Unexpected results page | Unexpected results page |
| Slashdot | No verified publisher article in either mode | No verified article | No verified article |
| Wikipedia | Both modes passed | Fragment check failed | Fragment check failed |
| MDN | Both modes passed | Example timeout | Passed |
| GitHub | Both modes passed | Code control unavailable | Connection lost |

The [three-site test](https://github.com/OpenHATOS/ECHeeweb/pull/113#issuecomment-7721705381) covered Wikipedia, MDN and GitHub.
Google and Slashdot retain the earlier inconclusive results.
The [loopback test](https://github.com/OpenHATOS/ECHeeweb/blob/main/xtask/compat/browser/fragment.py) showed the History heading after a scroll of 693 pixels in both modes.
The reported URL had no fragment.
The [local test results](https://github.com/OpenHATOS/ECHeeweb/issues/93#issuecomment-7722363774) also show a delay in script navigation.
A key can cause the test adapter to process an earlier navigation request.
[Issue #93](https://github.com/OpenHATOS/ECHeeweb/issues/93) still requires browser compatibility evidence.
[Issue #84](https://github.com/OpenHATOS/ECHeeweb/issues/84) keeps live results separate from deterministic tests.

## 2. What the reference code shows

The review covers selected source files at the pinned revisions. It does not include a full audit or a build of either reference engine. The first milestone builds or acquires the reference shells and establishes the execution baseline.

| Area | V8 observation | SpiderMonkey observation | Boacam design decision |
|---|---|---|---|
| Parse and compile | The parser and preparser split full parse work from delayed function work. The bytecode generator has its own stack limit. [Parser](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/parsing/parser.cc), [Bytecode generator](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/interpreter/bytecode-generator.cc) | The parser checks recursion. Stencil separates compile output from live GC objects. [Parser](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/frontend/Parser.cpp), [Stencil](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/frontend/CompilationStencil.h) | Use explicit limits at parse and compile boundaries. Keep bytecode and source metadata independent of live heap objects. |
| Objects and dispatch | Maps represent object layout and shape transitions. Inline caches serve property operations. [Maps](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/objects/map.h), [Inline caches](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/ic/ic.cc) | Shapes and CacheIR describe guarded fast paths. The interpreter supplies a basic execution path. [CacheIR](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/jit/CacheIR.h), [Interpreter](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/vm/Interpreter.cpp) | Start with complete property semantics and an interpreter. Add guarded Rust caches after correctness and profiles justify them. |
| Realms and collection | Isolates hold execution state. The heap uses separate collection paths, and the microtask queue has explicit checkpoints. [Isolate](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/execution/isolate.h), [Microtasks](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/execution/microtask-queue.cc) | Realms define execution boundaries. The context exposes a job queue, and the collector manages nursery and full collection paths. [Realm](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/vm/Realm.h), [Context](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/vm/JSContext.h) | Use rooted Rust handles and an explicit job queue. The browser owns the checkpoints, task selection, and page teardown. |
| Modules | Source-text module evaluation tracks graph order and async state. [Modules](https://github.com/v8/v8/blob/9e832d3257cc08541af52482ed76cfe979d9a759/src/objects/source-text-module.cc) | Module evaluation has its own traversal, status, and recursion checks. [Modules](https://github.com/mozilla-firefox/firefox/blob/da311f31184c0e963c201dc03b40e4be946ae31e/js/src/vm/Modules.cpp) | Model module state and errors explicitly. Separate the module graph from the host fetch API. |

The two engines implement JavaScript and WebAssembly. Chrome and Firefox supply the DOM, network, input, and layout services. Maintain that boundary in ECHeeweb. [V8 architecture documentation](https://v8.dev/docs), [SpiderMonkey architecture documentation](https://source.firefox.dev/docs/js/)

## 3. Rewrite sequence

Use `boacam` as a Rust module behind the `echeeweb-js` boundary. Give it the same controlled engine interface as the Boa adapter. Promote it to a workspace crate only if that improves the dependency boundary. Keep the Boa adapter available until the compatibility gates pass.

| Stage | Implementation | Exit condition |
|---|---|---|
| 0. Baseline | Build the runners and manifests in section 1. Keep the C++ shells and browsers in test tooling. Record the current Boa and ECHeeweb gaps. | Publish reproducible shell, fixture, and live baseline reports. Keep unknown or unavailable results visible. |
| 1. Engine boundary | Define script, module, realm, value, exception, and host-job interfaces. Route the current browser through the adapter. Give the test runner an explicit backend switch. | Boa preserves its baseline. Both browser frontends use the same interface. |
| 2. Frontend | Implement the source reader, lexer, parser, early errors, scope resolution, and bytecode emitter in Rust. Keep source spans and explicit nesting and work limits. Build a bytecode verifier. | The frontend passes the applicable positive and negative Test262 cases. Deep inputs produce a recoverable error. |
| 3. Heap and interpreter | Implement values, call frames, closures, exceptions, environments, an arena of managed objects, rooted handles, and a tracing collector. Add GC stress points and per-context resource accounting. | The matching semantic suite passes under normal collection and stress collection. Host callbacks preserve live references. |
| 4. Object model and built-ins | Add property descriptors, prototype operations, proxies, collections, typed buffers, regexp, Intl, weak references, and the remaining ECMAScript built-ins. Use explicit Unicode and locale data versions. | The feature matrix shows the test coverage and approved differences for each built-in. |
| 5. Async and modules | Add promises and job checkpoints, async functions and generators, module linking and evaluation, live bindings, cyclic graphs, top-level await, dynamic imports, and worker or agent boundaries. | Reference traces agree for accepted deterministic cases. Shutdown cancels pending host work and releases roots. |
| 6. Browser host | Connect the real Blitz DOM, document lifecycle, input, timers, script scheduling, origin-scoped storage, navigation, and fetch policy. Add browser APIs through WPT and live failures. | Local fixture and WPT gates pass. Google result and Slashdot source clicks pass in a real rendered session. |
| 7. Wasm and measured performance | Implement the Wasm JS interface with a Rust validator and interpreter path. Add measured optimizations such as shape caches and generational collection when profiles justify them. | Wasm and browser suites pass. Approved startup, latency, memory, and throughput budgets hold on CPU and x86-64 musl. |
| 8. Cutover | Use Boacam for opt-in test runs, then as the candidate default. Keep the Boa build available for rollback during validation. Remove the Boa dependency after the cutover gate passes. | Boacam passes the release audit below. The remaining dependency graph satisfies ECHeeweb policy. |

Use independent Rust code with links to the upstream designs and test sources. Keep the provenance of any proposed source reuse. Review its license and the effect on ECHeeweb before you import it. Open a successor design proposal for the backend decision when the characterization baseline is available.

The browser controls access to the filesystem, network, origin storage, DOM, and automation. The module has no direct network or filesystem authority. Keep the x86-64 musl build, no default automation endpoint, and the native-code and license checks as gates. After stage 7, compare the interpreter against measured performance budgets. If it misses a budget, profile the workload before proposing an additional tier. Review V8 feedback and deoptimization and SpiderMonkey Baseline and Warp in a separate design pass. Require semantic parity across tiers and a tested interpreter fallback before any optimized tier ships. [V8 Sparkplug](https://v8.dev/blog/sparkplug), [SpiderMonkey Warp](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/)

Treat process isolation as explicit browser design work. Run browser content with the same safety checks in test and release builds.

## 4. Release audit

- Fix the target standards editions and required API surface in the test manifest. Each feature needs an owner, a reference, and tests.
- Require zero unexplained mismatches on the agreed deterministic set. Require zero failures in the local end-to-end release fixtures.
- Publish pass, fail, unsupported, and unstable counts by feature and runner. Include the results of the Google, Slashdot, Wikipedia, MDN, and GitHub flows.
- Check both frontends, x86-64 workstation and musl builds, and the default privacy and automation behavior.
- Review parser and VM limits, roots, host lifetimes, origin boundaries, TLS, and teardown. Require zero known process crashes in the release corpus.
- Establish performance budgets from measured workstation and HATOS baselines. Record cold and warm runs, tail latency, peak memory, and the benchmark inputs.
- Retire the old backend after the candidate passes the complete audit. Keep the baseline, tests, and artifacts so later changes can be compared.

The existing preview has passed a live Slashdot source click in an automated browser session. Its Google flow still meets an interstitial after the fallback link. Record both observations in the initial browser baseline. A later live run must verify both flows against the actual release candidate.
