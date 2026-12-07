# Spec: cmdline — command-line parsing (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Turn Explorer++R's process arguments into a list of open actions:
which folders to open, in tabs or a new window, and optionally which
item to select. Parsing is a pure function so every case is testable
from a table; all side effects (existence checks, fallback, actually
opening windows) live outside this module.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/cmdline.rs` — everything below (parser, types, tests)
- `src/core/mod.rs` — add `pub mod cmdline;` (keep other lines)

Dependencies: std only. No new crates, no `windows` crate use.

## Public API

```rust
pub enum OpenAction {
    /// Open `path` in a tab of the current (or a fresh) window.
    OpenTab { path: PathBuf },
    /// Open `path` in a newly created window.
    OpenNewWindow { path: PathBuf },
    /// Open the parent folder and select `item` inside it.
    Select { folder: PathBuf, item: PathBuf },
}

pub struct CmdLine {
    pub actions: Vec<OpenAction>,
    /// Non-fatal problems (unknown flag, missing value, ...), already
    /// formatted for the caller's log. Never shown as a dialog in M1.
    pub warnings: Vec<String>,
}

/// Pure: no filesystem, no environment access. `args` excludes the
/// program name (callers pass `env::args_os().skip(1)` collected).
/// Relative paths are made absolute against `cwd` lexically
/// (`.` / `..` normalised, no symlink or existence resolution).
pub fn parse_with_cwd(args: &[OsString], cwd: &Path) -> CmdLine;

/// Thin wrapper used by main: supplies `env::current_dir()`.
pub fn parse(args: &[OsString]) -> CmdLine;

/// Side-effect step, kept separate from `parse`: for each action,
/// check the target exists. A nonexistent path falls back to the
/// user's home directory with a logged warning — never panic, never
/// an error dialog (M1 behaviour). Returns the adjusted actions.
pub fn resolve_existing(actions: Vec<OpenAction>, home: &Path) -> Vec<OpenAction>;
```

## Parsing rules

- Each positional argument is a path and yields one action, in order.
  The first path is also honoured in single-window mode (the caller
  routes the first `OpenTab` to the existing window; this module just
  preserves order).
- `-n` / `--new-window`: the next path action (and only that one)
  becomes `OpenNewWindow` instead of `OpenTab`. Repeated flags before
  one path are harmless.
- `--select <path>`: yields `Select { folder: parent of path, item:
  path }`. If `<path>` is a root (no parent), degrade to `OpenTab`.
  A missing value (flag is last) is a warning, not an action.
- Quoted paths with spaces: arguments arrive already tokenised by the
  OS, so a path containing spaces is a single `OsString` — never
  re-split on whitespace. If an argument still carries surrounding
  double quotes (custom launchers), strip one pair.
- `--` ends flag parsing: everything after it is a path, even if it
  starts with `-`.
- Unknown flags (anything else starting with `-`): skip, add a
  warning, keep parsing. Never panic on any input, including empty
  strings and non-UTF-8 `OsString`s (build `PathBuf` from the
  `OsString` directly; never `unwrap` a UTF-8 conversion).
- No path arguments at all: `actions` is empty — the caller opens
  its default location. This is not an error and produces no warning.

## Tests (code only — will be run later)

Unit tests driven by the table below (input args → expected actions,
run through `parse_with_cwd` with cwd `C:\work`, plus two
`resolve_existing` cases: missing path → home fallback, existing
path → unchanged):

| # | Args | Expected |
|---|------|----------|
| 1 | *(none)* | no actions, no warnings |
| 2 | `C:\Photos` | OpenTab `C:\Photos` |
| 3 | `C:\Photos`, `D:\Docs` | two OpenTabs, in order |
| 4 | `-n`, `C:\Photos` | OpenNewWindow `C:\Photos` |
| 5 | `--new-window`, `C:\A`, `C:\B` | OpenNewWindow `C:\A`, OpenTab `C:\B` |
| 6 | `--select`, `C:\Photos\img1.jpg` | Select folder `C:\Photos`, item the file |
| 7 | `"C:\My Photos\2026"` (one arg, quotes + space) | OpenTab `C:\My Photos\2026` |
| 8 | `..\pics` (cwd `C:\work\sub`) | OpenTab `C:\work\pics` |
| 9 | `--bogus`, `C:\Photos` | OpenTab `C:\Photos` + one warning |
| 10 | `--select` *(no value)* | no actions + one warning |
| 11 | `--`, `-weird-name` | OpenTab for the literal path `-weird-name` |
| 12 | `--select`, `C:\` | OpenTab `C:\` (root degrades) |

## Out of scope

Actually opening windows/tabs, single-instance forwarding to a
running process, settings/profile flags, help/version output,
reading arguments from anywhere but the caller-provided slice.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate; the table
  tests above pass unchanged.
- Launching with a folder path, with `--select` on a file, and with
  a nonexistent path each behave as specified (fallback to home,
  warning in the log, no dialog, no crash).
