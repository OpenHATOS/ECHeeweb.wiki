# Plan: Repository Bootstrap (patterned on Zorva)

- **Status:** implemented
- **Date:** 2026-12-08
- **Scope:** the structure, rules and documentation of the ECHeeweb repository and wiki. No browser code.

## 1. Intent

ECHeeweb is an open-source, free, cross-platform browser written in Rust
("a combat helmet for the internet"). It has privacy and security on by
default, advanced developer tools for website developers, optional API and
MCP servers for automation and testing, a headless mode for CI/CD, and
compatibility with Playwright. When it runs on the same system as
[Zorva](https://github.com/OpenHATOS/zorva), it can use extra functions,
but it never requires Zorva.

Before any browser code is written, the repository needs the same
foundation that Zorva has: rules for contributors and AI agents, a mission
document, design-document templates, a wiki with fixed conventions, and a
documentation website. This plan copies that foundation and changes it for
a client-only browser with a strict pure-Rust policy.

## 2. Goals, non-goals, anti-goals

**Goals**

- Copy the Zorva structure (AGENTS.md, CLAUDE.md, docs/MISSION.md,
  docs/templates/, web/, wiki conventions, writing rules, CI for the docs
  site) and adapt each part to ECHeeweb.
- Change the license to MIT OR Apache-2.0.
- Make the pure-Rust policy enforceable: a machine-readable register of
  native-code exceptions, a CI check against the real dependency tree, and
  one GitHub issue for each exception.
- Seed the wiki with the first draft PRD, ADRs and research pages, so that
  the engine and automation design work has a place to start.

**Non-goals**

- Engine implementation. The engine direction is decided (see §3,
  "Engine and GUI decisions") and is recorded in ADRs in the wiki seed,
  but no engine code is part of this bootstrap.
- Any browser feature code.
- The Zorva integration protocol. Only its boundary (optional, local only)
  is recorded.

**Anti-goals (failure even if the files exist)**

- A pure-Rust rule that nothing checks. If a C dependency can enter
  the shipped dependency graph with no CI failure, the bootstrap has failed.
- A register that drifts from reality: exceptions listed that are no longer
  in the tree, or native code in the tree that is not listed.
- Zorva-specific text left in ECHeeweb files (Zorva URLs, MDM wording,
  `/zorva` base paths, AGPL server rules).

## 3. Constraints

- **License:** the whole repository is MIT OR Apache-2.0 (code). The docs
  site content in `web/src/content/` is CC BY 4.0, and the site code is MIT,
  as in Zorva.
- **Pure Rust (maintainer decision):** the intent is to keep the browser
  itself in Rust, without crates that contain or bind to C/C++ libraries
  (the example to avoid: Mozilla SpiderMonkey). Unavoidable OS-level
  bindings are acceptable.
  - **Scope: only what ships.** The rule covers the browser binaries and
    their runtime dependency graph on every supported platform. Build
    tooling (`xtask`, build scripts, build-dependencies), tests and
    dev-dependencies are out of scope: they may start processes. If they
    compile native code, they are listed in the register as `tooling`,
    with no tracking issue.
  - **Not allowed in shipped code without an exception + issue:** C, C++
    or assembly built from source; bindings to non-OS native libraries
    (for example SpiderMonkey, V8, FreeType, fontconfig, libxkbcommon,
    GTK, D-Bus client libraries, codec libraries); FFI in our own crates;
    starting other programs.
  - **Unavoidable OS-level bindings (allowed, listed, no issue):** the
    kernel and libc (through `libc` or `rustix`); Windows system DLLs and
    the import libraries that ship inside the `windows-*` crates; macOS
    system frameworks and libSystem; on Linux, the Wayland and X11 client
    libraries and the Vulkan/GL loaders, loaded at run time. These are
    present on every desktop install and have no realistic replacement.
    They are listed in the register as `platform-api` so they are visible.
- **Engine and GUI decisions (maintainer, 2026-12-08):**
  - Servo is used **as a source of parts** (for example html5ever, Stylo
    and other Servo crates), not as a whole engine. ECHeeweb assembles
    its own engine from them and from other Rust crates.
  - **SpiderMonkey** (JavaScript, through `mozjs`) and **GStreamer**
    (media) are accepted as **tracked native-code exceptions**. Each gets a
    `native-exception` issue now. Their register entries are added in the
    commit that adds the dependency (the check rejects entries for crates
    that are not in the tree).
  - The other native parts of Servo (HarfBuzz, FreeType, fontconfig, OTS,
    ANGLE, aws-lc/ring, SQLite, zstd, jemalloc) are **not** accepted.
    Use pure-Rust alternatives (for example `harfrust`, `skrifa`/`fontique`,
    the RustCrypto rustls provider, `ruzstd`).
  - The graphics stack (`wgpu` and the OS graphics bindings) is acceptable
    as `platform-api`.
  - The GUI framework is **iced**.
- **HATOS is the first-class platform (maintainer, 2026-12-08).** ECHeeweb
  works on any platform, but [HATOS](https://github.com/OpenHATOS/hatos)
  is its native platform. The real HATOS target is **modern x86-64
  desktop hardware**. The Raspberry Pi 3 B was only the first test device.
  Facts about HATOS today that shape the design:
  - Userspace is static Rust on musl (`*-unknown-linux-musl`), on a
    Linux-ABI Rust kernel.
  - Display is the HATOS Wayland compositor: a small protocol subset
    (`wl_compositor`, `wl_shm`, `wl_seat`, `xdg_wm_base`), one
    fullscreen surface per app, shared-memory buffers, no GPU, no popups.
  - Apps use iced 0.14 with the tiny-skia CPU renderer through the
    `hatos-ui` Wayland adapter, not winit. The compositor starts only
    apps in the `hatos-apps` catalog.
  - TLS uses `rustls` + `rustls-rustcrypto`. MCP uses `rmcp`, loopback only.
  Consequences for ECHeeweb (all recorded in ADR-0004 and ADR-0006):
  - **JavaScript engine behind a trait.** SpiderMonkey is the default on
    all platforms, HATOS included. Boa is a pure-Rust build option.
  - **CPU rendering is the baseline.** Pages render on the CPU
    (`vello_cpu` or tiny-skia, decided in ADR-0004). wgpu is an optional
    accelerated backend where a GPU stack exists. WebRender (OpenGL) is
    not used.
  - **Media behind a trait.** HATOS backend uses the HATOS media devices.
    GStreamer is the backend on other platforms only.
  - **Platform layer behind a trait.** HATOS backend follows the
    `hatos-ui` Wayland adapter (shared as a crate from HATOS if possible).
    winit backend elsewhere. The browser UI draws menus and dialogs inside
    its own surface.
  - The iced version follows the HATOS pin.
  - Work in the HATOS repository (catalog entry, image packaging,
    compositor protocol additions, x86-64 support) is tracked as issues in
    HATOS, opened only with maintainer approval.
- **Zorva:** optional. No feature may require Zorva. Detection is at run
  time and local only.
- **Git workflow:** commit directly on `main` during early development, as
  Zorva does.
- The wiki now exists (Home page created). Clone URL:
  `https://github.com/OpenHATOS/ECHeeweb.wiki.git`.

## 4. Approaches considered

| | Approach | Trade-off | Result |
|-|----------|-----------|--------|
| A | Copy Zorva closely, one root Cargo workspace, native-code register in the repo, checked by CI | Register stays in step with `Cargo.lock`; small deviation from "plans go in the wiki" | **Chosen** |
| B | As A, but the register is a wiki page | More consistent with the wiki rule; CI cannot check it, and the single-version wiki drifts from the code | Rejected |
| C | Split into `engine/`, `shell/`, `automation/` workspaces like Zorva's `client/` and `server/` | Zorva splits only for its license boundary; ECHeeweb has one license | Rejected |

Register format: **TOML** (`native-exceptions.toml`), not YAML or
Markdown. TOML matches Cargo and cargo-deny, has no implicit-typing traps,
and is read with pure-Rust `serde` + `toml`. A human-readable page is
generated from it.

## 5. Repository layout after the bootstrap

```
ECHeeweb/
├── AGENTS.md                  # rules for contributors and agents (adapted from Zorva)
├── CLAUDE.md                  # contains only: @AGENTS.md
├── README.md                  # overview, layout table, license, links
├── LICENSE-MIT
├── LICENSE-APACHE             # replaces the current GPL-2.0 LICENSE (deleted)
├── Cargo.toml                 # [workspace], members = ["crates/*", "xtask"], workspace lints
├── Cargo.lock
├── rust-toolchain.toml        # pinned stable toolchain, rustfmt + clippy
├── clippy.toml                # disallowed-methods: std::process::Command::new and friends
├── deny.toml                  # cargo-deny: license allowlist, advisories, sources, bans
├── native-exceptions.toml     # the native-code exception register (see §7)
├── crates/
│   └── echeeweb/              # placeholder binary: prints name and version, nothing more
├── xtask/                     # cargo xtask native-check / native-report (see §7)
├── docs/
│   ├── MISSION.md
│   └── templates/             # PRD, RFC, ADR templates + README (copied from Zorva, URLs changed)
├── web/                       # Astro Starlight documentation site
└── .github/
    ├── workflows/
    │   ├── docs.yml           # copied from Zorva, paths unchanged
    │   └── ci.yml             # fmt, clippy, test, cargo-deny, native-check
    └── ISSUE_TEMPLATE/
        └── native-exception.yml
```

`.gitignore`: keep the current Rust entries, add `web/node_modules/`,
`web/dist/`, `web/.astro/`.

## 6. Content of each document

### 6.1 AGENTS.md

Same structure as Zorva's AGENTS.md. "Rules that are easy to break by
accident" is replaced with:

1. **Pure Rust.** Do not add a dependency that builds C, C++ or assembly,
   links a system library, or uses `cc`, `cmake`, `bindgen`, `pkg-config`
   or similar. Do not write `extern` FFI or shell out
   (`std::process::Command`) in our own crates. If there is no Rust
   option, add an entry to `native-exceptions.toml` and open a
   `native-exception` issue in the same commit. CI enforces this.
2. **Private by default.** No telemetry, crash reporting or update checks
   that are on by default. The browser makes no network request that the
   user or the loaded page did not cause. Each exception is a user-visible
   setting.
3. **Automation is off by default.** The API server, MCP server and
   automation protocol endpoints start only on an explicit flag or
   setting, bind to loopback by default, and require a token or a
   socket permission. Headless mode does not silently turn them on.
4. **Zorva is optional.** No feature may require Zorva. The integration is
   detected at run time, local only, and the user can see and disable it.
5. **License.** All code is MIT OR Apache-2.0. Check each new dependency
   against `deny.toml`.

The rest is adapted from Zorva without change of meaning: repository
layout (one workspace, `crates/`, `xtask/`, `web/`, `docs/`), keep the
documentation current (web + wiki, `## Wiki changes` section), design
documents live in the wiki, how to edit the wiki, wiki conventions, ADRs
use MADR, writing rules (BCP 14, EARS, ASD-STE100), temporary git workflow.
All Zorva URLs become ECHeeweb URLs. Security-sensitive code for a
browser is listed: sandboxing and process isolation, TLS and certificate
validation, the automation endpoints, storage of cookies and credentials,
and the update path.

### 6.2 docs/MISSION.md

Same sections as Zorva's: Mission, Vision, What ECHeeweb is, Who it is
for, Guiding principles (priority order), Sustainability model, Non-goals,
How to use this document.

- **What it is:** a browser; developer tools in the UI; automation (API
  server, MCP server, headless mode, Playwright compatibility); optional
  Zorva integration.
- **Platforms:** HATOS is the first-class platform; Linux, Windows and
  macOS are supported.
- **Who it is for (draft order):** (1) people who want a private, secure
  daily browser, (2) website developers, (3) test and CI/CD engineers.
- **Guiding principles (draft order):** private and secure by default;
  pure Rust and inspectable; works alone (Zorva optional); powerful for
  developers without weakening the default user's security; open
  standards for automation (WebDriver BiDi, CDP subset) instead of
  private protocols; HATOS first, and works on Linux, Windows and macOS.
- **Non-goals:** a Chromium or Firefox fork; an ad or data business model;
  hidden automation or remote control; features that need a hosted service.
- **Sustainability:** no paid-only features (text marked for maintainer
  review).

### 6.3 docs/templates/

Copy the four files from Zorva. Change only the wiki URL in
`README.md`. The templates themselves have no Zorva-specific text.

### 6.4 web/ (documentation website)

Copy Zorva's `web/` setup (Astro Starlight, same package versions, same
license files, same `web/AGENTS.md` and `web/README.md` with names and
paths changed). Base path `/ECHeeweb`, site
`https://openhatos.github.io/ECHeeweb/`. Sidebar sections and folders:

| Folder | Section label | Audience |
|--------|---------------|----------|
| `start/` | Start here | everyone |
| `browsing/` | Private browsing guide | daily users |
| `devtools/` | Developer tools | website developers |
| `automation/` | Automation and testing | headless, Playwright, API, MCP |
| `reference/` | Reference | command-line flags, settings, protocol coverage, native-code register |

Each folder gets one overview page with an early-development caution, as
in Zorva. `index.mdx` is a splash page with four cards (Privacy and
security, Developer tools, Automation, Zorva integration).
`reference/native-code.md` is generated by `cargo xtask native-report`
and must not be edited by hand.

### 6.5 README.md

Short, as in Zorva: one-line description (fix the typo "helment" to
"helmet"), short paragraph, links to MISSION and AGENTS, layout table,
license section (MIT OR Apache-2.0, docs content CC BY 4.0), link to the
wiki for design documents.

## 7. Native-code register and CI check

### 7.1 `native-exceptions.toml` schema

```toml
schema = 1

[[exception]]
id = "NX-0001"                      # stable, never reused
crate = "ring"                      # crates.io name, or "self:<crate>" for our own code
versions = "*"                      # semver requirement the entry covers
kind = "c-source"                   # c-source | asm | system-lib | platform-api | ffi | subprocess | tooling
platforms = ["all"]                 # or target triples / "linux" | "windows" | "macos"
reason = "Short reason that no pure-Rust option is usable now."
issue = "https://github.com/OpenHATOS/ECHeeweb/issues/N"   # required, except kind = platform-api or tooling
replacement = "Planned pure-Rust replacement, or 'none known'."
added = "2026-12-08"

# Crates that trip the heuristics but are pure Rust (for example linux-raw-sys).
[[not-native]]
crate = "linux-raw-sys"
reason = "Pure-Rust syscall definitions. No C code, no linking."
```

The initial file has `schema = 1`. It contains only the entries that the
placeholder crate and `xtask` actually need, with no issues (all of them
are `platform-api`, `tooling` or `not-native`).

### 7.2 `cargo xtask native-check`

Uses `cargo_metadata` (which runs `cargo metadata`: allowed, because
`xtask` is tooling and does not ship). It walks the **normal** (runtime)
dependency graph of the shipped crates for each supported target triple,
and the build/dev graph separately. It fails when a package matches one
of these signals and has no matching register entry (in the build/dev
graph, any `tooling` entry is enough):

- the package has a `links` key;
- the package has a build-dependency on `cc`, `cmake`, `bindgen`,
  `pkg-config`, `vcpkg`, `system-deps` or `autotools`;
- the package name ends in `-sys`.

It also fails when:

- a register entry matches no package in the graph (stale entry);
- an entry is not `platform-api` or `tooling` and has no `issue` URL;
- one of our shipped crates does not set `#![forbid(unsafe_code)]`
  (inherited from `[workspace.lints]`) and has no `self:` entry.

Shelling out in shipped crates is blocked by the `disallowed-methods`
lint (`std::process::Command::new` and similar). The lint is set in
`clippy.toml`, and `xtask` and test targets (`tests/`, `#[cfg(test)]`,
test-harness crates) opt out with a crate- or module-level `#[allow]`.
CI runs clippy with `-D warnings`. A shipped exception needs a
`self:<crate>` entry of kind `subprocess`, an issue, and an `#[allow]`
with a comment that gives the `NX-` id.

The heuristics will not catch every case (for example, a crate that
includes C code with `include_bytes!` and no build script). This is
accepted. Reviewers check new dependencies, and the rule in AGENTS.md
applies to all native code, not only what CI catches.

### 7.3 `cargo xtask native-report`

Writes `web/src/content/docs/reference/native-code.md` from the register:
one table, ordered by `id`, with links to the issues. CI runs it and
fails if the generated file differs from the committed one.

### 7.4 GitHub

- GitHub Pages: **done** (2026-12-08), source "GitHub Actions"
  (`build_type: workflow`), <https://openhatos.github.io/ECHeeweb/>.
- Label `native-exception` (create it with `gh label create`).
- Issue form `.github/ISSUE_TEMPLATE/native-exception.yml` with fields:
  crate, kind, platforms, why no Rust option, replacement candidates.

## 8. CI

- `docs.yml`: copied from Zorva. Same pinned action SHAs and
  `permissions: {}`.
- `ci.yml`: on push to `main` and on pull requests. Jobs: `cargo fmt
  --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
  `cargo test --workspace`, `cargo deny check`, `cargo xtask
  native-check`, `cargo xtask native-report` + `git diff --exit-code`.
  After [PR #116](https://github.com/OpenHATOS/ECHeeweb/pull/116), CI runs the workspace tests on Ubuntu and Windows.
  On macOS, run `cargo test --workspace` locally.
  Ubuntu also runs Clippy and builds the HATOS target `x86_64-unknown-linux-musl`. Pin
  third-party actions by SHA, as Zorva does.
- `deny.toml` license allowlist: MIT, Apache-2.0, Apache-2.0 WITH
  LLVM-exception, BSD-2-Clause, BSD-3-Clause, ISC, Zlib, Unicode-3.0,
  CC0-1.0, MPL-2.0 (file-level copyleft. It does not change our license,
  and the Servo/Stylo crates use it). GPL, LGPL and AGPL: denied.

## 9. Wiki seed

All new pages follow the wiki conventions and writing rules from
AGENTS.md. All numbered documents start as `draft` (PRD) or `proposed`
(ADR).

| Page | Content |
|------|---------|
| `Home.md` | Replace the default text: what the wiki holds, links to the three index pages and the research pages |
| `_Sidebar.md` | Headings: Indexes, Research, Plans |
| `PRD-Index.md`, `ADR-Index.md`, `RFC-Index.md` | One table each |
| `PRD-0001-ECHeeweb-Browser.md` | Product requirements from §1, written in EARS, covering privacy defaults, developer tools, automation, headless, Playwright, Zorva |
| `ADR-0001-License-MIT-Or-Apache-2.0.md` | Why permissive dual license (client only, embeddable crates, compatible with the Rust ecosystem), replacing GPL-2.0 |
| `ADR-0002-Pure-Rust-Policy-And-Native-Code-Register.md` | The policy, the categories, the TOML register, CI enforcement (options A/B/C from §4) |
| `ADR-0003-Zorva-Integration-Is-Optional-And-Local.md` | Boundary only: run-time detection, local only, no required dependency |
| `ADR-0004-Engine-Built-From-Servo-Components.md` | Servo as parts; SpiderMonkey and GStreamer accepted as tracked exceptions; other Servo native parts replaced with Rust crates (accepted) |
| `ADR-0005-GUI-Framework-Iced.md` | iced for the browser UI (accepted) |
| `ADR-0006-HATOS-Is-The-First-Class-Platform.md` | HATOS first (x86-64 desktop), the platform, rendering, media and JS-engine traits, list of HATOS-side issues to open (accepted) |
| `Research-Rendering-Engine-Options.md` | Background for ADR-0004: the native parts of Servo (table from the Servo `Cargo.lock` of 2026-12-08), Servo components, Blitz, Taffy, Parley, Vello, Boa vs. SpiderMonkey/V8, and the pure-Rust replacement for each native part |
| `Research-Automation-Protocols.md` | WebDriver BiDi, Chrome DevTools Protocol, how Playwright connects to each browser, what a minimum Playwright-compatible subset needs, MCP server shape |
| `Plan-Repository-Bootstrap.md` | This document |

## 10. Order of work

1. Licenses, README, CLAUDE.md, .gitignore.
2. docs/MISSION.md, docs/templates/.
3. AGENTS.md.
4. Cargo workspace, placeholder crate, xtask, register, deny.toml,
   clippy.toml, rust-toolchain.toml.
5. CI workflows, issue form, label.
6. web/ site, with the generated native-code page. `npm run build` must pass.
7. Wiki seed pages.

Commit on `main` after each step. Push when all local checks pass.

## 11. Calls made by the plan author (check these)

- License copyright holder: "The ECHeeweb contributors", as in Zorva.
- MPL-2.0 dependencies are allowed (needed for Servo/Stylo crates).
- Target platforms for CI: Linux, Windows, macOS, and a musl build for HATOS. `aarch64-unknown-linux-musl` stays in the supported list because current HATOS images are ARM64.
- Draft priority of audiences in MISSION.md: private daily users first,
  then website developers, then test/CI engineers.
- Automation endpoints off by default, loopback only, token required.
- The heuristics in §7.2 do not catch every case. Review of new
  dependencies is still required.

## 12. Left to the builder

- Exact wording of AGENTS.md, MISSION.md and the wiki pages, within the
  writing rules.
- The pinned toolchain version and the pinned action SHAs (use current
  stable and current releases).
- Internal structure of `xtask`.
- The text on the docs site overview pages.
