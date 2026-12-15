# Repository Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give ECHeeweb the Zorva-style foundation (rules, mission, templates, docs site, wiki) plus an enforced pure-Rust policy, with no browser code.

**Architecture:** One root Cargo workspace (`crates/*`, `xtask`). A TOML register (`native-exceptions.toml`) is the source of truth for native code. `cargo xtask native-check` compares it with the per-target dependency graph, and `cargo xtask native-report` generates the docs page from it. Documentation is copied from Zorva and adapted: `docs/`, an Astro Starlight site in `web/`, and the GitHub wiki.

**Tech Stack:** Rust stable, `cargo_metadata`, `serde`, `toml`, `semver` (xtask only); cargo-deny; Astro Starlight; GitHub Actions.

**Spec:** [Plan-Repository-Bootstrap](Plan-Repository-Bootstrap) (wiki). Zorva reference checkout: `../zorva`.

## Global Constraints

- License of all code: `MIT OR Apache-2.0`. Copyright holder: "The ECHeeweb contributors".
- Docs content `web/src/content/`: CC BY 4.0. Site code: MIT.
- Pure-Rust rule scope: only what ships (browser binaries + runtime dependency graph, every supported target). Tooling, tests, build- and dev-dependencies are out of scope, but native code there is listed as `tooling`.
- Register kinds: `c-source | asm | system-lib | platform-api | ffi | subprocess | tooling`. `issue` is required except for `platform-api` and `tooling`.
- Supported targets (HATOS first): `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc`, `x86_64-apple-darwin`, `aarch64-apple-darwin`.
- Native build signals: `links` key; build-dependency on `cc`, `cmake`, `bindgen`, `pkg-config`, `vcpkg`, `system-deps`, `autotools`; name ends in `-sys`.
- Docs site base `/ECHeeweb`, site `https://openhatos.github.io`. GitHub Pages already enabled (workflow build).
- Wiki text: ASD-STE100. Requirements: EARS + BCP 14 (SHALL in requirements). ADRs: full MADR 4 template.
- Git: commit directly on `main`. No feature branches.
- No Zorva-specific text in any ECHeeweb file (`grep -ri zorva` hits are only intentional references to the optional integration and to the pattern source).

## Review Focus

1. A dependency that is native on only one target (for example a Windows-only `-sys` crate): the scan of each target in turn catches it. Test in Task 5.
2. A shipped crate with a build-dependency on `cc`: flagged in the shipped graph, even though `cc` itself is only a build-dependency. Test in Task 5.
3. A register entry whose `versions` does not match the locked version: reported as unlisted *and* stale, not silently accepted. Test in Task 5.
4. A malformed register (bad TOML, unknown `kind`, unknown field): a clear error with the file path, not a panic. Test in Task 4.
5. A stale generated page: `native-report --check` fails and says which file to regenerate. Test in Task 6.

---

### Task 1: Licenses, README, CLAUDE.md, .gitignore

**Files:**
- Delete: `LICENSE` (GPL-2.0)
- Create: `LICENSE-MIT`, `LICENSE-APACHE` (standard texts; MIT copyright line "Copyright (c) 2026 The ECHeeweb contributors")
- Modify: `README.md` (spec §6.5; fix "helment" → "helmet")
- Create: `CLAUDE.md` (exactly `@AGENTS.md`)
- Modify: `.gitignore` (append `web/node_modules/`, `web/dist/`, `web/.astro/`)

- [ ] **Step 1:** Make the file changes above. README layout table lists `crates/`, `xtask/`, `web/`, `docs/`, `native-exceptions.toml`.
- [ ] **Step 2: Verify** `grep -ril "general public license" . --exclude-dir=.git` → no output. `head -1 LICENSE-APACHE` → `Apache License`.
- [ ] **Step 3: Commit** `git commit -m "Change the license to MIT OR Apache-2.0"`

### Task 2: Mission and templates

**Files:**
- Create: `docs/MISSION.md` (spec §6.2, same section order as `../zorva/docs/MISSION.md`)
- Create: `docs/templates/{README,PRD-Template,RFC-Template,ADR-Template}.md` (copy from Zorva; in README change the wiki URL to `https://github.com/OpenHATOS/ECHeeweb/wiki`)

- [ ] **Step 1:** Copy the templates. Run `diff -r ../zorva/docs/templates docs/templates` → only the URL line in README differs.
- [ ] **Step 2:** Write MISSION.md. Mark "Sustainability model" with `<!-- Maintainer review needed -->`.
- [ ] **Step 3: Verify** `grep -i zorva docs/MISSION.md` → only lines about the optional integration.
- [ ] **Step 4: Commit** `git commit -m "Add mission document and design document templates"`

### Task 3: AGENTS.md

**Files:**
- Create: `AGENTS.md`

- [ ] **Step 1:** Write AGENTS.md from `../zorva/AGENTS.md` with the changes in spec §6.1: the five rules, the layout table (`crates/`, `xtask/`, `web/`, `docs/`, `native-exceptions.toml`), ECHeeweb wiki URLs, the list of security-sensitive code. Add a rule 6: "HATOS is the first-class platform. A feature must work on HATOS (x86-64 desktop) first. Do not add a dependency that cannot build for `x86_64-unknown-linux-musl`, and do not assume a GPU." Rule 1 states the scope ("only what ships") and the platform-api list from spec §3 word for word in meaning. Add: "Adding a native dependency: add the register entry, open a `native-exception` issue with the issue form, put the issue URL in the entry, run `cargo xtask native-report`, in the same commit."
- [ ] **Step 2: Verify** `grep -n "AGPL\|server/\|client/\|/zorva" AGENTS.md` → no output.
- [ ] **Step 3: Commit** `git commit -m "Add guidance for contributors and AI agents"`

### Task 4: Cargo workspace, placeholder crate, register types

**Files:**
- Create: `Cargo.toml` (workspace, `resolver = "3"`, `members = ["crates/*", "xtask"]`, `[workspace.package] license = "MIT OR Apache-2.0"`, `edition = "2024"`, `[workspace.lints.rust] unsafe_code = "forbid"`, `[workspace.lints.clippy] disallowed_methods = "deny"`)
- Create: `rust-toolchain.toml` (current stable, components `rustfmt`, `clippy`)
- Create: `clippy.toml` (`disallowed-methods`: `std::process::Command::new`, `std::os::unix::process::CommandExt::exec`)
- Create: `deny.toml` (spec §8 allowlist; deny GPL/LGPL/AGPL; `[sources] unknown-registry = "deny"`, `unknown-git = "deny"`)
- Create: `crates/echeeweb/{Cargo.toml,src/main.rs,tests/version.rs}` (`[lints] workspace = true`)
- Create: `xtask/{Cargo.toml,src/main.rs,src/register.rs}`, `.cargo/config.toml` (`[alias] xtask = "run -p xtask --"`)
- Create: `native-exceptions.toml` (`schema = 1`)
- Test: `xtask/src/register.rs` (unit tests)

**Interfaces:**
- Produces (in `xtask/src/register.rs`):
  - `pub struct Register { pub schema: u32, pub exception: Vec<Exception>, pub not_native: Vec<NotNative> }` (serde: `not-native`, `deny_unknown_fields`, vectors `default`)
  - `pub struct Exception { pub id: String, pub krate: String /* serde "crate" */, pub versions: semver::VersionReq, pub kind: Kind, pub platforms: Vec<String>, pub reason: String, pub issue: Option<String>, pub replacement: String, pub added: String }`
  - `pub enum Kind { CSource, Asm, SystemLib, PlatformApi, Ffi, Subprocess, Tooling }` (serde kebab-case)
  - `pub struct NotNative { pub krate: String, pub reason: String }`
  - `pub fn load(path: &Path) -> Result<Register, RegisterError>`. `RegisterError` `Display` includes the path and the toml error (line/column).
  - `impl Register { pub fn validate(&self) -> Vec<Problem> }`, which checks schema == 1, unique ids matching `^NX-\d{4}$`, and `issue` present unless `PlatformApi | Tooling`.
  - `pub enum Problem { Unlisted { krate: String, version: String, target: String, graph: Graph, signals: Vec<Signal> }, Stale { id: String }, MissingIssue { id: String }, DuplicateId { id: String }, BadId { id: String }, UnsafeNotForbidden { krate: String } }`, `Display` = one line each. (`Graph`, `Signal` are defined in Task 5. Declare them here in `xtask/src/model.rs` to avoid cycles: `pub enum Graph { Shipped, Tooling }`, `pub enum Signal { LinksKey(String), NativeBuildDep(String), SysName }`.)

- [ ] **Step 1: Failing tests.** `crates/echeeweb/tests/version.rs`: run `env!("CARGO_BIN_EXE_echeeweb")` with `--version` (file starts `#![allow(clippy::disallowed_methods)] // test harness, out of pure-Rust scope`), assert stdout == `format!("echeeweb {}\n", env!("CARGO_PKG_VERSION"))`. In `register.rs`:
  - `loads_empty_register`: `"schema = 1"` → `exception.is_empty()`.
  - `rejects_unknown_kind`: `kind = "magic"` → `Err`, message contains the file path.
  - `rejects_unknown_field`: an extra key `colour = 1` → `Err`.
  - `missing_issue_reported`: `kind = "c-source"`, no issue → `validate()` contains `MissingIssue { id: "NX-0001" }`.
  - `platform_api_needs_no_issue`: `kind = "platform-api"`, no issue → `validate()` empty.
  - `duplicate_id_reported`: two entries with `NX-0001` → contains `DuplicateId`.
- [ ] **Step 2: Run** `cargo test --workspace` → FAIL (items not defined).
- [ ] **Step 3: Implement** `main.rs` of `echeeweb` (prints `echeeweb <version>` for `--version`, otherwise the same line) and `register.rs` as in Interfaces.
- [ ] **Step 4: Run** `cargo test --workspace` → PASS. `cargo clippy --workspace --all-targets -- -D warnings` → clean. `cargo deny check licenses` → ok.
- [ ] **Step 5: Commit** `git commit -m "Add Cargo workspace, placeholder binary and native-code register types"`

### Task 5: `cargo xtask native-check`

**Files:**
- Create: `xtask/src/check.rs`, `xtask/tests/fixtures/*.json` (trimmed `cargo metadata` output)
- Modify: `xtask/src/main.rs` (subcommand), `native-exceptions.toml` (entries that the real tree needs, all `platform-api`/`tooling`/`not-native`)

**Interfaces:**
- Consumes: `Register`, `Problem`, `Graph`, `Signal` (Task 4).
- Produces:
  - `pub const SUPPORTED_TARGETS: &[&str]` (Global Constraints list)
  - `pub fn signals(pkg: &cargo_metadata::Package) -> Vec<Signal>`
  - `pub fn graphs(meta: &cargo_metadata::Metadata, shipped_roots: &[&str]) -> (BTreeSet<PackageId>, BTreeSet<PackageId>)`. Shipped = reachable from `shipped_roots` through `DependencyKind::Normal` edges of `resolve`. Tooling = all other resolved packages.
  - `pub fn check(per_target: &[(&str, cargo_metadata::Metadata)], reg: &Register, shipped_roots: &[&str]) -> Vec<Problem>`. Shipped roots = workspace members except `xtask`. A package in the shipped graph with signals needs an entry whose crate name matches, whose `versions` matches its version and whose kind is not `tooling`, *or* a `not-native` entry. In the tooling graph any matching entry or `not-native` is enough. An entry that matches nothing in any target → `Stale`. A shipped workspace member whose manifest lacks `[lints] workspace = true` → `UnsafeNotForbidden` (unless a `self:<name>` entry exists).
  - CLI: `cargo xtask native-check`. It runs `cargo metadata --format-version 1 --filter-platform <t>` for each target, prints each problem, and exits 1 if there are any.

- [ ] **Step 1: Failing tests** (`check.rs`, fixtures built from small hand-written JSON):
  - `links_key_is_signal`, `cc_build_dep_is_signal`, `sys_suffix_is_signal`.
  - `unlisted_shipped_native_fails`: a shipped dep `foo-sys` with no entry → `Unlisted { graph: Shipped, .. }`.
  - `shipped_crate_with_cc_build_dep_flagged` (Review Focus 2).
  - `native_only_on_windows_target_caught`: the dep is present only in the `x86_64-pc-windows-msvc` metadata → `Unlisted { target: "x86_64-pc-windows-msvc", .. }` (Review Focus 1).
  - `tooling_entry_not_enough_for_shipped`: the entry kind is `tooling` but the crate is shipped → `Unlisted`.
  - `tooling_graph_accepts_tooling_entry`: a build-dep `cc` with a `tooling` entry → no problem.
  - `version_mismatch_is_unlisted_and_stale` (Review Focus 3): the entry has `versions = "<1"` and the locked version is 1.2.0 → both `Unlisted` and `Stale`.
  - `not_native_suppresses`: `linux-raw-sys` in `not-native` → no problem.
  - `member_without_workspace_lints_flagged`.
- [ ] **Step 2: Run** `cargo test -p xtask` → FAIL.
- [ ] **Step 3: Implement** `check.rs` and the subcommand.
- [ ] **Step 4: Run** `cargo test -p xtask` → PASS. Run `cargo xtask native-check` on the real tree, add the needed register entries (expected: `tooling` entries for xtask's native build deps if any, and `not-native` for pure-Rust `-sys` crates), re-run → exit 0.
- [ ] **Step 5: Commit** `git commit -m "Add the native-code check to xtask"`

### Task 6: `cargo xtask native-report`

**Files:**
- Create: `xtask/src/report.rs`
- Modify: `xtask/src/main.rs`
- Generated: `web/src/content/docs/reference/native-code.md`

**Interfaces:**
- Consumes: `Register` (Task 4).
- Produces: `pub fn render(reg: &Register) -> String`. The output is Starlight front matter (`title: Native code register`, `sidebar.order: 90`), the line `<!-- Generated by cargo xtask native-report. Do not edit. -->`, one STE sentence about the policy with a link to the ADR-0002 wiki URL, one table (`ID | Crate | Versions | Kind | Platforms | Reason | Issue`) ordered by `id`, then a "Not native" table. Pipes in cell text are escaped.
- CLI: `cargo xtask native-report` writes the file. `--check` compares instead and, if the file differs, exits 1 with `web/src/content/docs/reference/native-code.md is out of date; run cargo xtask native-report`.

- [ ] **Step 1: Failing tests:** `render_empty_has_header_and_no_rows`; `render_orders_by_id` (NX-0002 given before NX-0001 → NX-0001 first); `render_escapes_pipes`; `render_links_issue`. An integration test `check_flag_detects_stale_file` uses a temp file (Review Focus 5).
- [ ] **Step 2: Run** `cargo test -p xtask` → FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** tests → PASS. `cargo xtask native-report && cargo xtask native-report --check` → exit 0.
- [ ] **Step 5: Commit** `git commit -m "Generate the native code register page"`

### Task 7: CI, issue form, label

**Files:**
- Create: `.github/workflows/ci.yml`, `.github/workflows/docs.yml` (copy from Zorva unchanged), `.github/ISSUE_TEMPLATE/native-exception.yml`

`ci.yml`: `on: push: [main]`, `pull_request`, `workflow_dispatch`; `permissions: {}` with `contents: read` per job; concurrency per ref. Jobs:
- `lint` (ubuntu): `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo xtask native-check`, `cargo xtask native-report --check`.
- `deny` (ubuntu): `EmbarkStudios/cargo-deny-action` pinned by SHA.
- `test` runs `cargo test --workspace` on `ubuntu-latest` and `windows-latest` after [PR #116](https://github.com/OpenHATOS/ECHeeweb/pull/116). On macOS, run the command locally.
- `hatos` (ubuntu): `rustup target add x86_64-unknown-linux-musl`, `cargo build --workspace --exclude xtask --target x86_64-unknown-linux-musl`.
- Pin every action by full SHA with a version comment, as in Zorva. Use `dtolnay/rust-toolchain` or the `rust-toolchain.toml` file. Set `persist-credentials: false` on checkout.

Issue form fields: crate (input, required), kind (dropdown: the 7 kinds), platforms (input), why no pure-Rust option (textarea, required), replacement candidates (textarea). Label `native-exception` applied automatically.

- [ ] **Step 1:** Write the files. Run `gh label create native-exception --color B60205 --description "Native (non-Rust) code in shipped binaries; fix needed" --repo OpenHATOS/ECHeeweb`.
- [ ] **Step 2: Verify** locally: `cargo fmt --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace && cargo deny check && cargo xtask native-check && cargo xtask native-report --check` → all pass.
- [ ] **Step 3: Commit** `git commit -m "Add CI, the native exception issue form and the docs workflow"`

### Task 8: Documentation website

**Files:**
- Create: `web/` from `../zorva/web/` without `dist/`, `.astro/`, `node_modules/`. Change: `package.json` name `echeeweb-docs`; `astro.config.mjs` (`base: '/ECHeeweb'`, title `ECHeeweb`, description, GitHub and edit links, sidebar sections from spec §6.4); `web/AGENTS.md` (base path `/ECHeeweb/`, folders `start/ browsing/ devtools/ automation/ reference/`); `web/README.md`.
- Create: `web/src/content/docs/index.mdx` (splash, four cards from spec §6.4, early-development caution), `start/introduction.md`, `browsing/overview.md`, `devtools/overview.md`, `automation/overview.md`, `reference/overview.md`. Keep `reference/native-code.md` from Task 6.

- [ ] **Step 1:** Write the files. All page text in STE.
- [ ] **Step 2: Verify** `cd web && npm ci && npm run build` → completes, and `dist/reference/native-code/index.html` exists. `grep -rn "/zorva" web/src web/astro.config.mjs` → no output.
- [ ] **Step 3: Commit** `git commit -m "Add the documentation website"`
- [ ] **Step 4: Push** `git push origin main`. Then `gh run watch` both workflows → success, and `curl -sI https://openhatos.github.io/ECHeeweb/` → `200`.

### Task 9: Wiki seed

**Files (wiki clone `https://github.com/OpenHATOS/ECHeeweb.wiki.git`, outside the repo):**
- Modify: `Home.md`, `_Sidebar.md` (headings: Indexes, Research, Plans)
- Create: `PRD-Index.md`, `ADR-Index.md`, `RFC-Index.md`
- Create: `PRD-0001-ECHeeweb-Browser.md` (draft), `ADR-0001-License-MIT-Or-Apache-2.0.md`, `ADR-0002-Pure-Rust-Policy-And-Native-Code-Register.md`, `ADR-0003-Zorva-Integration-Is-Optional-And-Local.md`, `ADR-0004-Engine-Built-From-Servo-Components.md`, `ADR-0005-GUI-Framework-Iced.md`, `ADR-0006-HATOS-Is-The-First-Class-Platform.md`. ADR-0001, ADR-0002, ADR-0004, ADR-0005 and ADR-0006 record decisions the maintainer already made: status `accepted`, decision-maker "Kerry Hatcher". ADR-0003: `proposed`.
- Create: `Research-Rendering-Engine-Options.md`, `Research-Automation-Protocols.md`

- [ ] **Step 1:** Write each page from its template in `docs/templates/`, keeping every section. PRD-0001 requirements are EARS + SHALL with IDs `PRD-0001-R1…`, covering: privacy defaults, developer tools in the UI, API server, MCP server, headless mode, Playwright compatibility, Zorva optional, pure-Rust policy. ADR-0002 Considered Options = spec §4 A/B/C; More Information links the register file and the `native-exception` label. Research pages give current facts with sources (Servo/Stylo/WebRender, Blitz, Taffy, Parley, Vello, Boa vs SpiderMonkey/V8; WebDriver BiDi, CDP, how Playwright connects to each engine, MCP). Each research page states how each option fits the pure-Rust policy.
- [ ] **Step 2:** Open two issues with the `native-exception` form: "SpiderMonkey (mozjs) JavaScript engine" (kind `c-source`, C++) and "GStreamer media framework" (kind `system-lib`). Link both from ADR-0002 and ADR-0004. Do not add register entries yet; they go in with the dependency.
- [ ] **Step 3:** Check all text with the `asd-ste100` skill.
- [ ] **Step 4: Verify** every page is linked from an index, `Home` or `_Sidebar` (`grep -L` over the pages against the three files → no orphans).
- [ ] **Step 5:** `git pull --rebase && git push`.
- [ ] **Step 6:** In the repo, update the README link list if needed. Mark `Plan-Repository-Bootstrap` status `implemented`.
