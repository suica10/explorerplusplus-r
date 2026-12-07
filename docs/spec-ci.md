# Spec: ci — Windows build CI and release workflow

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write files only. Do NOT run cargo, git, or any
build locally. The workflows are validated when they first run on
GitHub.**

## Purpose

Explorer++R's CI in the same shape as the maintainer's other projects:
every push builds and tests on Windows; a version tag produces the
release download (zip + checksum) attached to a GitHub Release. Until
now the repo has no workflows at all — implementation code is arriving
module by module and the batch build needs a CI target to land on.

## Deliverables

- `.github/workflows/build.yml` — build + test on push / pull_request
- `.github/workflows/release.yml` — release on `v*` tags
- No changes to `Cargo.toml`, `src/`, or other docs.

## build.yml requirements

- Runner: `windows-latest`. Single job, no matrix (ARM64 comes later).
- Trigger: `push` (all branches) and `pull_request`.
- Steps, in order:
  1. `actions/checkout@v4`
  2. Stable Rust toolchain with the `x86_64-pc-windows-msvc` target
     (`dtolnay/rust-toolchain@stable` with `targets:` input).
  3. Cargo cache (`Swatinem/rust-cache@v2`, default settings).
  4. `cargo build --release` — must succeed with the release profile
     already in Cargo.toml (LTO + strip).
  5. `cargo test --release` — pure-logic unit tests (rawthumb parsers,
     watcher coalescing, cmdline parser) run here; tests that need a
     live shell are expected to be `#[ignore]`d in their modules, so
     CI runs the plain command with no extra flags.
  6. Upload the built exe as a workflow artifact named
     `explorerplusplus-r-<short-sha>` (retention 14 days), so any
     commit can be device-tested without a release.
- Concurrency: cancel in-progress runs for the same branch
  (`concurrency: group: ${{ github.workflow }}-${{ github.ref }},
  cancel-in-progress: true`).
- Permissions: `contents: read` only.

## release.yml requirements

- Trigger: push of tags matching `v*` (e.g. `v0.1.0`).
- Same build steps as build.yml (share via a `workflow_call` from
  build.yml OR duplicate the steps — choose duplication; two small
  files beat an abstraction here).
- Package step (PowerShell): create `ExplorerPlusPlusR-<tag>.zip`
  containing `explorerplusplus-r.exe`, `README.md`, `README.ja.md`
  and `LICENSE`, all at the zip root; compute its SHA-256 and write
  `ExplorerPlusPlusR-<tag>.zip.sha256` in the standard
  `<hash>  <filename>` format.
- Publish with `softprops/action-gh-release@v2`, attaching both
  files, `generate_release_notes: true`, and mark releases from
  tags containing `-` (e.g. `v0.1.0-beta.1`) as prerelease
  (`prerelease: ${{ contains(github.ref_name, '-') }}`).
- Permissions: `contents: write` (this workflow only).

## Rules

- Pin every action to a major version tag as written above; no
  `@main`, no SHA pins needed.
- No secrets beyond the automatic `GITHUB_TOKEN`.
- YAML must be valid GitHub Actions syntax: quote any scalar that
  starts with a special character; `on:` must not be parsed as a
  boolean (write it as a plain key at top level — GitHub accepts it;
  do not wrap the whole file in quotes).
- Keep both files as short as the requirements allow; comments only
  where a choice is non-obvious (e.g. why steps are duplicated).

## Pass criteria (checked when the workflows first run)

- A push to any branch produces a green build.yml run with the exe
  artifact attached.
- A `v0.0.1-test` tag produces a prerelease with zip + sha256 whose
  hash verifies against the zip.
