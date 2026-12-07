# Spec: session — session restore (tabs, history, window) (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Restore Explorer++R to how the user left it: the same tabs in the same
order, each tab's back/forward history, and the window's place and state.
Depends on spec-settings.md for file location and format rules.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/session.rs` — public API below
- `src/core/mod.rs` — add `pub mod session;` (keep other modules' lines,
  including `settings`)

Dependencies: std only. Reuse the escaping and line-parsing helpers from
`settings` (make them `pub(crate)` there if not already); no second parser.

## Storage

- Own file `session.ini`, beside the settings file: same directory as
  `settings::config_path()` (if EXPLORERPP_CONFIG named a file, its
  parent directory; if a directory, inside it). Same INI line format
  and escaping as spec-settings.md, same atomic save (temp + rename).
- First line is `version=1`. No version, a non-numeric version, or a
  version NEWER than 1: file ignored entirely, `load` returns None.

## Data model

```rust
pub struct TabState {
    pub path: PathBuf,
    pub custom_name: Option<String>,   // user-renamed tab title
    pub locked: bool,                  // locked tabs refuse navigation away
    pub back: Vec<PathBuf>,            // oldest first; last = previous folder
    pub forward: Vec<PathBuf>,         // first = next folder
}

pub struct Session {
    pub tabs: Vec<TabState>,           // never empty in a valid session
    pub active_tab: usize,             // clamped into range on load
    pub window_x: i32, pub window_y: i32,
    pub window_width: u32, pub window_height: u32,
    pub maximised: bool,
}

/// Plain data snapshot the UI fills in. Defined HERE, in session.rs:
/// the UI converts its internals into this, so session never depends
/// on UI types.
pub struct AppStateView {
    pub tabs: Vec<TabState>,
    pub active_tab: usize,
    pub window_rect: (i32, i32, u32, u32), // x, y, width, height
    pub maximised: bool,
}
```

Serialization keys are indexed: `tab_count`, `active_tab`, `window_x` …,
and per tab `tab.<i>.path`, `tab.<i>.name` (absent = None), `tab.<i>.locked`,
`tab.<i>.back_count` + `tab.<i>.back.<j>`, `tab.<i>.forward_count` +
`tab.<i>.forward.<j>`. History stacks capped at 32 each on save (newest kept).

## Public API

```rust
impl Session {
    pub fn capture(view: &AppStateView) -> Session;
    pub fn load() -> Option<Session>;   // includes the folder fallback below
    pub fn save(&self) -> std::io::Result<()>;
}

/// Debounce helper for tab-change saves: the UI calls `mark_dirty`
/// after any tab/history change and `tick` from its timer; tick saves
/// at most once, 500 ms after the last mark_dirty.
pub struct SessionSaver { /* private */ }
impl SessionSaver {
    pub fn new() -> Self;
    pub fn mark_dirty(&mut self, view: &AppStateView);
    pub fn tick(&mut self);
}
```

## Implementation requirements

- Folder fallback happens inside `load`, so the UI only ever receives
  paths that exist: for each tab (and each history entry), if the
  folder is gone, walk up to the nearest existing ancestor; if none,
  use the home directory (`USERPROFILE`, fallback `C:\`). History
  entries with no surviving ancestor are dropped. A session whose
  every tab vanished still returns Some with one home tab — startup
  must never fail over a session file.
- Corrupt or partial file (missing keys, bad counts, truncated tab):
  skip the broken tab/entry, keep the rest; if nothing usable remains,
  return None. Never panic; log to stderr prefixed `session:`.
- Apply notes for the UI (document in a doc comment on `Session`):
  create tabs in stored order, select `active_tab`, set the window
  rect before showing, then maximise if flagged; a locked tab is
  restored locked — its stored path is its permanent folder until
  unlocked; custom_name, when present, is the tab title.
- Save triggers (caller's job, document on `save`): normal exit,
  WM_ENDSESSION, and the debounced `SessionSaver` path. Exit and
  WM_ENDSESSION saves are immediate and bypass the debounce.
- No `unsafe` in this module. No `unwrap`/`expect` on I/O, parsing, or
  path-walking paths; tests may unwrap.

## Tests (code only)

Pure-Rust unit tests: capture → serialize → parse round-trip for multiple
tabs with histories, names and locks; unknown future version returns None;
corrupt middle tab is skipped; ancestor fallback vs a temp directory tree.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Open tabs, navigate, exit, relaunch: tabs, order,
  active tab, histories and window state come back. Delete a tab's folder
  while closed: relaunch still succeeds, that tab at its nearest parent.
