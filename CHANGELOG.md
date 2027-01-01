# Changelog

All notable changes to wrkgrd are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project adheres to
[Semantic Versioning](https://semver.org/). wrkgrd guards its own releases with
the pre-push release-guard verifier (ADR-017): a tag's version must match
`Cargo.toml`, this changelog must carry an entry for it, the tree must be clean,
and the tag must be annotated and version-monotonic.

## [Unreleased]

## [0.14.0] - 2027-01-02

### Added

- **Cloudflare Worker exposure checks (CR-028).** `wrkgrd verify` and the
  pre-commit hook fail on a Wrangler config that can publish a Worker by accident:
  no `workers_dev` and no route, `workers_dev = false` without `preview_urls`, or
  one of these keys in the wrong table. Every Wrangler config in the repository is
  read. An upgrade can fail the next commit of a project with such a config; set
  the keys, or turn the checks off with `disable = ["cloudflare"]`.
- **Secret files stay out of git (CR-029).** `wrkgrd verify` and the pre-commit
  hook fail while git holds a `.env`, `.envrc` or `.dev.vars` file with any suffix,
  an SSH private key, `.netrc`, `.git-credentials`, `.p12` or `.pfx`. An env file
  that ends in `.example`, `.sample` or `.template` passes. To share a file with no
  secrets, list it in `[secret-scan] allow_paths`.
- **No public source maps (CR-029).** Plain `wrkgrd verify` fails when the folder
  Wrangler uploads holds a source map.
- **Turning protection off asks first (ADR-029).** An edit of `wrkgrd.toml` that
  stops protecting something asks the owner, and its commit needs the line
  `Holdout: approved wrkgrd.toml`. A shell write to the file is denied in a project
  with a `[holdout]` table.
- **Tests are protected in a repository without a SPEC (ADR-029).** With a
  `[holdout]` table, a test added on a branch is frozen until the branch is merged.
  `wrkgrd holdout` says when no test is frozen.
- **A log of questions (ADR-029).** `wrkgrd holdout` lists the last ten questions
  the owner was asked about the repository, with the time and the session. It does
  not hold the answers.

### Changed

- `read_only` paths are compared without a `pin` too. `wrkgrd verify` fails on a
  change until its commit names the file in a `Holdout: approved <path>` line.
- Each question and refusal of `wrkgrd holdout --harness claude` names the project
  and the kind of file. A refused shell write tells the agent to show the owner the
  change first.

## [0.13.1] - 2026-12-29

### Changed

- The questions of `wrkgrd holdout --harness claude` say what a yes does: an edit
  is asked about again at the commit, and the commit is the final approval. A
  refusal in a mode that shows no prompt tells the agent what to do.

## [0.13.0] - 2026-12-29

### Added

- **An accepted SPEC needs no pin (ADR-029).** A file `docs/specs/*.md` with
  `status: accepted` is protected in every git repository, with no configuration.
  `wrkgrd verify` fails when it differs from the version the owner approved: the
  commit that accepted it, or a later commit whose message names the file in a
  `Holdout: approved <path>` line. Ticking a "Definition of Done" box is allowed.
  What was committed before 2026-12-28 16:00 UTC counts as approved.
- **`wrkgrd holdout --harness claude`** answers a Claude Code PreToolUse call. It
  asks the owner before an accepted SPEC or a frozen test changes. `wrkgrd docs`
  has the hook to paste.

### Changed

- A `[holdout]` table without a `pin` now freezes each test file added since the
  last SPEC was accepted. A table with a `pin` works as before.
- `wrkgrd verify --commit-msg` checks the staged SPECs and frozen tests.
  `wrkgrd verify --pre-commit` no longer checks frozen tests, because the commit
  message can approve them.
- A shallow clone of a project with an accepted SPEC fails `wrkgrd verify`. Use
  full history in CI.

## [0.12.0] - 2026-12-23

### Added

- **A declared Node version past end of life warns (CR-023).** wrkgrd reads
  `engines.node` in `package.json`, `.nvmrc` and `.node-version`. It warns when
  a declared line is past its end-of-life date, or is not an LTS line, on the
  day of the run. A line whose LTS status has not started yet warns too, with
  the date it starts. A range is read by the lowest line of each `||`
  alternative, so `^20 || ^22` is checked for 20 and for 22. The check never
  fails the run. It runs in plain `wrkgrd verify` and at session start, at the
  root and in each root listed under `roots`. The dates are data in the binary,
  copied from the Node.js release schedule, so a run needs no network. Each
  warning prints the data date, 2026-12-22. A line newer than the data gets one
  warning that says so. The Claude Stop hook prints no warnings, so read the
  finding at session start or in plain `wrkgrd verify`.
- **A dependency that is not on an approved list blocks (CR-024).** The list is
  `wrkgrd-dependencies.toml` at the project root, with one line per package:

  ```toml
  [node]
  "@types/node" = "Types for the Node.js API; used by the compiler only"
  zod = "Validates API responses; the standard library has no validator"
  ```

  `wrkgrd verify`, the pre-commit hook and the Claude Stop hook fail when
  `package.json` declares a package the list does not hold. The check reads
  `dependencies`, `devDependencies`, `optionalDependencies`, `peerDependencies`
  and each bundled name declared nowhere else, at the root and in each root
  listed under `roots`, against the one list at the root. It does not read a
  workspace member's `package.json` that `roots` does not list. `workspace:` and
  `file:` packages need no entry. An `npm:` alias, a git spec and a URL spec fail
  even when the name is listed, because they can install another package under
  that name. An entry with no reason, a key the list does not define, and a list
  or a `package.json` that does not parse also fail. Node only. Upgrade note: a
  project without the file is unaffected.
- **`wrkgrd dependencies` prints a draft of the list (CR-024).** It prints an
  entry with an empty reason for every declared dependency. When the file exists,
  it prints only the entries the file lacks. It never writes a file.
- **A project with an approved list and no tracked lockfile warns (CR-024).** A
  lockfile that git tracks in the root of the `package.json`, or in a parent
  directory up to the project root, counts. The warning never fails the run.
- **The pre-commit hook checks the staged files (CR-024).** It reads the list and
  each `package.json` from the git index, so a package that is staged and then
  removed from the file on disk still fails the commit. A list on disk that is
  not staged fails too: run `git add` on it. Plain `wrkgrd verify` and the Claude
  Stop hook read the files on disk.
- **To let an agent hook deny direct edits of the list**, add it to `[holdout]
  read_only` in `wrkgrd.toml`, with no `pin`:
  `read_only = ["wrkgrd-dependencies.toml"]`. Create the file first: while a
  `read_only` path does not exist, `wrkgrd holdout` exits 2, and a hook that
  follows it denies every tool call. A script that writes the file is not stopped
  on your machine.
- **What the approved list does not stop.** `overrides`, `resolutions`,
  `pnpm.overrides`, `pnpm.patchedDependencies` and pnpm or Bun catalogs can change
  what an approved name installs. `file:` and `workspace:` packages need no
  entry. A `link:`, `portal:` or `catalog:` spec and a bare local path pass when
  the name is listed. A `package.json` that no root covers, `package.yaml`,
  `package.json5` and the packages your dependencies install are not read. `git
  commit --no-verify` skips the hook, and the Stop hook blocks once per turn. The
  check is off without the list file, and `wrkgrd.toml` can turn it off, so
  protect that file too. Run plain `wrkgrd verify` in CI on a clean checkout, and
  review each change to the list, `wrkgrd.toml`, the CI configuration and the hook
  files: a commit can weaken the check through each. Another `core.hooksPath` in
  the local git config turns the hook off, and no commit shows it.

### Changed

- **`wrkgrd session start` also reads the roots listed under `roots`
  (CR-023).** Before, it read the top root only. The dependency cooldown audits
  (uv, npm, pnpm, Bun, Yarn, Bundler, cargo) and the install-script audits (npm,
  pnpm, Yarn) now run in each listed root too, each under that root's own
  `wrkgrd.toml`. A bad `roots` entry prints one line on stderr, and the command
  audits the top root and exits 0. Each audit that applies in a listed root runs
  the package manager's version probe, such as `npm --version`, there. An npm
  project has two such audits, so it adds up to two probes.
- **A finding from a listed root names that root (CR-023).** The text heading
  ends with `in targets/typescript`, and the JSON diagnostic has a `root` field.
  This covers `session start`, `verify` and the Claude hook output, failed
  builds and tests included. A finding from the top root is unchanged.

## [0.11.0] - 2026-12-22

### Added

- **Swift format lint, off by default (CR-027).** `swift-format` runs
  `swift format lint --strict --recursive .` in a SwiftPM project. A finding
  gives one warning and never fails the run. It skips when `swift` is not on
  PATH. Opt in with `[tools.swift-format] enabled = true` in `wrkgrd.toml`.
  It runs at the top root only, not in a package listed under `roots`. It
  runs on every turn, a skipped run included. The Claude Stop hook prints no
  warnings, so read the finding in plain `wrkgrd verify`.

## [0.10.0] - 2026-12-08

### Added

- **Test files freeze from the commit that adds them (ADR-029 WRK-221..226,
  CR-025).** Set `[holdout] pin` once per build. A later commit freezes each
  test file it adds, such as `cart_test.go`, `tests/cart.rs`, `test_cart.py`,
  `cart.test.ts` or `Tests/CartTests.swift`. A commit whose message carries
  the trailer `Holdout: freeze` freezes every file it adds, such as a fixture.
  `wrkgrd holdout` appends those files to `read_only` and lists each with its
  commit under `frozen`. Plain `verify` fails a frozen file that differs from
  its commit. With `[anchor-coverage]` set, it also fails a row ticked since
  the pin whose test is in no frozen file.
- **Upgrade note.** A project with `pin` set may fail `verify` after the
  upgrade: a test file added after the pin and changed since is now frozen at
  the commit that added it. Move `pin` to the last commit you reviewed.

### Changed

- `wrkgrd holdout --format json` has a new `frozen` key, an empty list when
  nothing is frozen.

## [0.9.0] - 2026-11-26

### Added

- **The stdlib-only policy covers SwiftPM (ADR-021 WRK-220).** With
  `[stdlib-only] enable = true`, `stdlib-only-swift` warns once per package in
  the `dependencies` array of `swift package dump-package`. It skips when
  `swift` is not on PATH.
- **TypeScript project references are type-checked (CR-022).** When the root
  `tsconfig.json` lists `references`, as Vite's templates do, wrkgrd runs
  `tsc --noEmit --composite false --incremental false -p <ref>` for each one.
  Before, the root check passed over every error in those projects. The step
  writes no file. A referenced project with references of its own warns
  instead, because only `tsc -b` checks it and `tsc -b` writes
  `.tsbuildinfo` files.
- **`verify --format json` lists the steps it ran (CR-022).** Plain `verify`
  and `verify --pre-commit` add a `steps` array: root, stack, code, command,
  outcome, and the reason a step was skipped. No existing field changes.
- **`wrkgrd init` says what to do next (CR-022).** After creating the config
  it prints the detected stacks, each nested manifest no root verifies with a
  `roots = [...]` line, and the next commands. The template documents
  top-level `roots` and `skip_roots`.

## [0.8.1] - 2026-11-13

### Fixed

- **A ruff that is not installed warns, and no longer blocks as lint errors
  (BUG-021).** wrkgrd runs ruff only when it is in the project's `.venv` or on
  PATH. Otherwise it warns "ruff is not installed" and skips the step.

## [0.8.0] - 2026-11-12

### Added

- **A failing blocking lint says how to turn it off (ROADMAP-012).** Its help
  line says to fix the errors, and to ask the user before setting
  `[tools.<name>] enabled = false` when they predate the change. Builds,
  tests, type checks and the secret scan get no such line.

## [0.7.0] - 2026-11-12

### Added

- **`verify --pre-commit`, the pre-commit hook path (ADR-037 WRK-195,
  WRK-197).** It runs the per-turn and pre-commit runners, the builds
  included, and no test runner. Plain `verify` still runs the tests. The
  fragment `hooks install` writes now ends with `exec wrkgrd verify
  --pre-commit`; rerun `wrkgrd hooks install` to get it.
- **A stale hook warns (ADR-038 WRK-199).** The new `stale-hook` audit warns
  once per hook wrkgrd wrote that this version writes differently (the
  pre-commit fragment, `commit-msg`, `pre-push`, and the Claude Stop hook
  entry), and points at `grd doctor --fix`. It never fails the run.
- **`hooks install --dry-run --format json` (ADR-038 WRK-205)** prints one
  object with each file's path, body and whether the installed copy matches.
- **A failure names its command (ADR-038 WRK-201)** in the text header and in
  a JSON `command` field.
- **Rust diagnostics carry their location (ADR-038 WRK-202).** `cargo-clippy`
  and `cargo-test` run with `--message-format=json`; the diagnostic sets
  `file`, `line` and `col` from the first error.

### Changed

- **Two scoped mode flags together are misuse (ADR-038 WRK-198)** and exit 2.
- **A passing `--pre-commit` run says the tests did not run (ADR-038
  WRK-200).**
- **The end-of-turn block reason holds errors only (ADR-038 WRK-203).**
- **The help text is for users (ADR-038 WRK-204):** no document ids or
  implementation notes; the examples list `verify --pre-commit`, and `verify
  --help` states the exit codes.

## [0.6.1] - 2026-11-01

### Changed

- **The end-of-turn run no longer builds (ADR-037 WRK-192).** `node-build`,
  `go-build` and `swift-build` move to the `pre-commit-hook` context, and a
  SHACL shape rejects any other build at the end of a turn. `verify
  --harness claude` runs type check and lint only, plus `cargo check` when
  clippy is off, because it generates no code. Plain `verify` still runs
  each build before its tests, so `skip_tests_if_build_fails` still applies.

## [0.6.0] - 2026-11-01

### Added

- **A run on the same tree waits for the run already going (ADR-037
  WRK-190).** Plain `verify` holds a lock from its first key to its record.
  A second plain run on the same key prints `wrkgrd: waiting for wrkgrd run
  <pid> (verify, started <n> s ago) on the same tree` to stderr, waits, and
  skips when that run ended green. A run on a different key does not wait.
  Each key build also holds a short lock on the private index. The locks
  live in `<git-dir>/grd-skip/lock-*`; the OS frees them when a run exits.

### Changed

- **The end-of-turn run no longer runs the test runners (ADR-037 WRK-186,
  WRK-187).** Every test tool moves to the `pre-commit-hook` context, and a
  SHACL shape rejects one at the end of a turn. `verify --harness claude`
  runs build, lint and type check only. Plain `verify` (pre-commit, manual,
  CI) still runs every stack runner. Under `--harness`, `cargo clippy`
  stands in for `cargo check` when it is on PATH (WRK-188).
- **The end-of-turn run never skips (ADR-037 WRK-189).** `verify --harness`
  builds no CR-019 key, reads, writes or deletes no record, takes no lock
  and prints no skip line. A red turn no longer deletes plain `verify`'s
  record.
- **Scoped modes name the check that ran (ADR-037 WRK-191).** With no
  diagnostics, `--pre-push` prints `wrkgrd: release guard passed (stack
  runners not run)`, in place of `wrkgrd: all detected stacks passed`.
  `--staged`, `--commit-msg`, `--anchors`, `--links`, `--bugs`, `--reqs` and
  `--stdlib-only` print the same shape. JSON output is unchanged.

## [0.5.0] - 2026-10-31

### Added

- **Dependency cooldown audits (ADR-005 WRK-180 to WRK-182).** uv, npm,
  pnpm, Bun, Yarn and Bundler each get a per-turn row and a SessionStart row.
  They warn when the client's release-age cooldown is missing or under 14
  days, or when the client is too old to have one. Node audits follow
  `packageManager`, then the lockfile, then PATH.
- **Install-script audits (ADR-036 WRK-183 to WRK-185).** npm, pnpm and Yarn
  warn when the project config turns install-script blocking off, or when
  the client is older than the first release that blocks by default.
- **Requirement tests (ADR-034).** In a namespace that binds ctxgrd's
  `core.requirement-status`, each Implemented requirement is checked for a
  test named after its key (`adr_033_wrk_150_*`). `wrkgrd reqs`, `wrkgrd reqs
  test <KEY>` and `verify --reqs` report the matrix. Plain `verify` folds the
  missing tests into one summary warning; `verify --reqs` errors on each.
- **clippy, go vet and tsc run per turn** from the catalog, each honouring
  `[tools.<name>] enabled`. `cargo clippy` replaces `cargo check` as the
  Rust build step when it is on PATH. tsc runs only from the project's own
  `node_modules/.bin/tsc` with a `tsconfig.json`, never through npx.

### Fixed

- **A root `verify` checked stacks at the root only (BUG-011, ADR-035).**
  `wrkgrd.toml` gains `roots` and `skip_roots`. A root run verifies each
  listed root under that root's own `wrkgrd.toml`, and
  `nested-manifest-skipped` warns once per tracked manifest no root
  verifies.

### Changed

- **The CR-019 skip runs on grd's `grd-skip` crate (grd ADR-010).** The key is
  unchanged. The record moves to
  `<git-dir>/grd-skip/wrkgrd-<root key>.json`, so the first run after the
  upgrade runs in full. Building wrkgrd needs grd checked out beside it, at
  `../grd`.
- **The skip line is the grd family's (grd ADR-010 GRD-071).** A skipped
  `verify` prints `wrkgrd: skipped: unchanged since clean run at <UTC>, key
  <7 hex>` in place of `wrkgrd: verify skipped: code unchanged since green run
  at …, hash …`. Under `--harness claude` a clean skip now sends that line as
  the `systemMessage`, with no `decision`; CR-019 kept it silent. Other notes
  still travel only beside a block.
- **A run that could not skip says why (grd ADR-010 GRD-072, Open Question
  9).** With the skip on, `verify` prints `wrkgrd: not skipped: <reason>` on
  stderr, in place of `wrkgrd: verify not skipped: …`. Outside a git work tree
  it now prints `wrkgrd: not skipped: not inside a git work tree`; before, it
  printed nothing. Under `--harness claude` the note goes to stderr only and
  never into the reply, beside a block included.

## [0.4.0] - 2026-10-21

### Added

- **Release binaries and a Homebrew formula.** `brew install aktagon/tap/wrkgrd`
  installs a prebuilt binary for macOS (Apple silicon, Intel) and Linux
  (x86_64, statically linked). The archives and `checksums.txt` are attached to
  the releases on the public repository, `aktagon/wrkgrd`, which holds the
  binaries and the guides. The source stays private.

### Changed

- **`--format json` is built from the family's generated types** (grd
  `ADR-003`). `src/wire.rs` is written by grd's `codegen/generate.py`; `make
  check` fails when it is stale, and `make wire-codegen` regenerates it. Two
  visible changes: `diagnostics` now precedes `summary`, and a diagnostic with
  no help text leaves `help` out instead of printing `null` (grd GRD-066).
  The parsed content is otherwise unchanged.
- **`hooks install` no longer overwrites a pre-commit hook it did not write**
  (grd `ADR-006`). It used to replace any `.githooks/pre-commit` whose bytes
  differed from the current runner, exit 0, which destroyed a user's own hook.
  It now checks the file against the family list of shipped runners
  (`src/known-runners.txt`). An older wrkgrd or sibling runner is upgraded. Any
  other file is refused: nothing is written and the exit is 2, with `io.exists`
  under `--format json`. `--force` replaces it. When `core.hooksPath` already
  names another directory (husky's `.husky`), install writes there and no
  longer resets `core.hooksPath` to `.githooks`.
- **`hooks install` no longer overwrites a `commit-msg` or `pre-push` hook it
  did not write** (grd `ADR-006`). In a husky repository it replaced the user's
  `.husky/commit-msg`. Each file is now checked against the bodies wrkgrd has
  shipped (`src/known-commit-msg.txt`, `src/known-pre-push.txt`) under the same
  rule as the pre-commit runner. All three files are checked before anything is
  written, so one foreign file means nothing is written; `--force` replaces
  them all.

## [0.3.0] - 2026-10-07

### Changed

- **Diagnostics now carry `file`, `line`, and `help` in their own JSON fields**
  (BUG-017). `message` no longer embeds a position. Secret findings set `file`,
  `line`, and a stable `detector` id such as `aws-access-key`; `code` stays
  `secret-scan`. The `commit-attribution` check emits one diagnostic per
  offending line, with the attribution form in `form` and the fix in `help`.
  Text output prints `file:line` before the message and `help` after it.

- **`verify --format json` now emits the `*grd` family wire object** — one JSON
  object per invocation carrying `exit_code`, `diagnostics` and `summary`
  (ctxgrd `ADR-086` § WIRE-002..005, schema
  `ctxgrd/docs/schema/grd-output.schema.json`). This replaces the previous JSONL
  stream, under which `wrkgrd verify --format json | jq` was an error for anyone
  who read the documented contract and trusted it (BUG-015).

  Breaking for any JSON consumer, and deliberately taken while wrkgrd is
  pre-release. What changed:

  - one object, not one line per finding plus a trailing summary line;
  - `exit_code` is present, at the top level;
  - each diagnostic carries `code`, a **stable identifier** from the generated
    tool catalog (`cargo-check`, `branch-scope`, `secret-scan`, …), spelled the
    same as the config key. The human label stays available as `check`, which is
    prose and may be reworded;
  - `severity` spells the advisory tier `warning`, not `warn`;
  - `file`, `line` and `col` are present and null rather than absent, so a
    consumer reads a value instead of testing for a key;
  - `summary` carries `errors`/`warnings`/`infos`/`files`; the old `failed` key
    is gone, replaced by `errors`.

  `summary.files` is 0: wrkgrd's unit of input is a detected stack run through
  its toolchain, not a file it reads, and reporting a stack count under a key
  named `files` would repurpose a canonical field. The verdict a consumer needs
  is in `exit_code` and `diagnostics`.

  The internal `Diagnostic` is unchanged apart from the added `code` — it remains
  the in-process plugin contract, and the wire shape is now a separate
  projection. Serialising the internal type directly was the root defect.

### Added

- `wrkgrd scan secrets <path>...` runs the staged secret-scan rule set over
  files and directories (CR-018, ADR-015 WRK-141). It walks each directory,
  skipping `.git` and binary files, and runs gitleaks too when it is on PATH.
  `[secret-scan] allow_paths` match the path relative to each scan root.

- `--harness <name>` is accepted at the **top level**, resolving to the default `verify` (CR-017). `wrkgrd --harness claude` and `wrkgrd verify --harness claude` are now the same invocation. Purely additive — the subcommand form is unchanged, and its value wins if both positions carry one. wrkgrd was the family's only single-position member; ctxgrd and trtlgrd already accepted the flag in either place, so a family-wide caller had to know which tool was the exception
- Release-guard verifier (ADR-017): a Tier-1/Block check on the git stack that
  runs in the pre-push hook (`wrkgrd verify --pre-push`) and rejects a pushed tag
  whose version disagrees with the declared version file, whose version has no
  changelog entry, whose tree is dirty, or whose tag is lightweight or
  non-monotonic.

### Fixed

- `verify --staged` and `verify --pre-push` now run when `--root` sits below
  the repository top (BUG-019). They used to find no `.git` at the root, run
  nothing, and exit 0, so a nested project's pre-commit hook let a staged
  secret through. The staged scan covers the whole staged diff and reports
  `file` relative to the root; a root inside no git work tree now blocks.

- The high-entropy secret check no longer treats a credential keyword inside a
  longer word as a credential name (BUG-018). `keychain`, `keyboard`, and
  `tokenizer` pass; `api_keys`, `key2`, and `apikey` still match.

- `core.hooksPath` is now read from the git **common** directory, so a wired
  `.githooks/pre-commit` is no longer reported as inactive inside a linked git
  worktree (BUG-013). A worktree's `.git` is a file, not a directory, so the old
  `<root>/.git/config` read always missed and the default fell back to a
  `<root>/.git/hooks` that cannot exist — making the warning fire in every
  worktree, while that very hook was running the audit. Resolution stays
  filesystem-only (no `git` subprocess); a relative `hooksPath` remains
  working-tree-relative, so one shared `.githooks` still serves the primary tree
  and every worktree at once.

## [0.1.0]

### Added

- Initial verification binary (ADR-001): ontology-driven tool catalog (ADR-002)
  verifying Go, Node, Python, Rust, and Ruby stacks, with a ctxgrd-mirrored CLI
  (`verify` / `init` / `rules`), git-hook integration, the staged secret scan
  (ADR-015), the Conventional Commits message check (ADR-008), the branch-scope
  advisory (ADR-014), and the composable pre-commit drop-in protocol (ADR-016).
