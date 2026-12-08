# Spec: history — global navigation history and frequent locations (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

One app-wide record of every folder the user visits, across all tabs
and windows — the data source behind the Go menu's History list and
Frequent Locations list (spec-menus.md left dynamic Go items as a
non-goal; this module supplies them). Data only: menu construction
and navigation triggered from the menu are the UI's job. Per-tab
back/forward stacks are a different thing and stay in
spec-session.md — do not merge the two.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/history.rs` — public API below, model, parser, serializer
- `src/core/mod.rs` — add `pub mod history;` (keep other modules'
  lines, including `settings` and `session`)

Dependencies: std only. Reuse the escaping and line-parsing helpers
from `settings` (pub(crate) there, as spec-session.md already does);
no second parser, no `windows` crate calls in this module.

## Storage

- Own file `history.ini`, beside the settings file: same directory
  as `settings::config_path()` (same resolution rule as
  spec-session.md's `session.ini`). Same INI line format, escaping,
  and atomic save (temp + rename) as spec-settings.md.
- Keys: `count=<n>`, then per entry, oldest first:
  `entry.<i>.path`, `entry.<i>.time` (Unix epoch seconds),
  `entry.<i>.visits`.

## Data model and public API

```rust
pub struct HistoryEntry {
    pub path: PathBuf,
    pub visited_unix: i64,   // most recent visit to this entry
    pub visits: u32,         // consecutive-visit count, see below
}

pub struct GlobalHistory { /* private: Vec<HistoryEntry>, oldest first */ }

impl GlobalHistory {
    pub fn load() -> GlobalHistory;              // never fails, see below
    pub fn save(&self) -> std::io::Result<()>;
    pub fn record_visit(&mut self, path: &Path); // stamps time itself
    pub fn record_visit_at(&mut self, path: &Path, unix: i64);
    pub fn global_history(&self) -> &[HistoryEntry];   // oldest first
    pub fn frequent(&self, n: usize) -> Vec<(PathBuf, u32)>;
    pub fn clear(&mut self);
}
```

## Implementation requirements

- `record_visit` is called by the UI on every completed navigation
  in any tab or window (initial tab creation counts; refresh and
  re-selecting the already-current folder are also calls — the
  dedup rule below absorbs them). It does NO file I/O: saving is
  the caller's job, on exit and alongside session saves.
- Consecutive dedup: if the newest entry already has this path, do
  not append — increment its `visits` and update `visited_unix`.
  Non-consecutive repeats (A, B, A) stay separate entries; the
  aggregate count is `frequent`'s job, not the list's.
- Empty paths are ignored. Paths are stored exactly as given (no
  canonicalisation, no existence check — history must survive the
  folder being deleted; the UI checks existence when rendering).
- Cap: at most 500 entries. When appending would exceed it, drop
  the oldest entries from the front until it fits. The cap is also
  enforced on load (a hand-edited file cannot grow the list).
- `frequent(n)`: aggregate `visits` per distinct path over all
  entries; sort by total visits descending, ties broken by most
  recent `visited_unix` descending, then by path ascending so the
  order is total and testable. Return at most `n` pairs
  (path, total visits). `frequent(20)` is the Frequent Locations
  list; `n = 0` returns an empty Vec. Pure query: no mutation, no
  I/O, and it works on an empty history.
- `global_history()` returns the stored slice, oldest first; the
  Go menu renders it reversed (newest on top) — document that on
  the method so the UI does not guess.
- Load tolerates everything, mirroring spec-settings.md: missing
  file = empty history; entries with a missing path, bad number,
  or `visits` of 0 are skipped; unknown keys ignored. Never panic;
  log to stderr prefixed `history:`.
- `clear()` empties the in-memory list only; persisting the clear
  is the caller's next `save`.

## Code rules

- No `unsafe` in this module (so no `// SAFETY:` comments arise).
  No `unwrap`/`expect` on I/O or parsing paths; the only time
  source is `SystemTime::now()`, whose pre-epoch failure falls
  back to 0 rather than panicking. Tests may unwrap.
- Time is injected through `record_visit_at` so every rule above
  is testable without sleeping or mocking the clock.

## Tests (code only)

Pure-Rust unit tests: consecutive dedup increments and re-stamps;
A-B-A stays three entries; cap drops the oldest at 501 appends;
`frequent` ranking, tie-breaks, top-20 cut, and empty history;
serialize → parse round-trip; corrupt lines skipped on load.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Browse several folders across two tabs,
  restart: the Go History list shows the visits newest-first and
  Frequent Locations ranks the most-visited folder on top. Deleting
  history.ini starts with an empty history.
