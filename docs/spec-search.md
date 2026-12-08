# Spec: search — recursive folder search with a search tab

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Find items by name under a root folder, recursively, without ever
blocking the UI thread. Results stream into a dedicated "search tab"
while the walk runs, and the user can cancel at any time. This module
owns the walk and the matching; the UI owns the tab.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/search/mod.rs` — public API below, search session management
- `src/search/walk.rs` — recursive walker + name matcher (pure logic,
  unit-testable without Windows APIs)
- `src/lib.rs` — add `pub mod search;` (keep other modules' lines)

Dependencies: std + `windows` crate 0.58 (existing Cargo.toml features
should suffice). No other crates. Reuses `shell::ShellItem` and the
`shell::Include` semantics, but must NOT depend on the filter module —
the matcher below is local on purpose (duplicate the small rule set
rather than couple the modules).

## Public API

```rust
use shell::{Include, ShellItem};

/// Callbacks the UI supplies, invoked on the worker thread; the UI
/// marshals to its own thread (e.g. via a window message). Must be
/// cheap and non-blocking.
pub trait SearchSink: Send {
    /// A batch of matches (never empty; see batching rule).
    fn on_batch(&mut self, items: Vec<ShellItem>);
    /// Walk finished or cancelled. `total` = matches delivered,
    /// `skipped_errors` = folders that could not be read.
    fn on_done(&mut self, total: usize, skipped_errors: usize);
}

/// Handle to a running search. Dropping it does NOT cancel; call
/// `cancel()` explicitly (UI does so on tab close / new search).
pub struct SearchHandle { /* private */ }
impl SearchHandle {
    pub fn cancel(&self);
    pub fn is_cancelled(&self) -> bool;
}

/// Start a search on a new worker thread and return immediately.
/// `root` = start folder (filesystem only); `pattern` = name pattern
/// (empty = match all); `include` = `shell::list_folder` semantics.
pub fn start_search(
    root: &Path,
    pattern: &str,
    include: &[Include],
    sink: Box<dyn SearchSink>,
) -> SearchHandle;
```

## Matching rules (local matcher, in walk.rs)

- `*` matches any run of characters (including empty), `?` matches
  exactly one character; all other characters match literally.
  Comparison is case-insensitive (Unicode lowercase both sides).
- The pattern matches against the item's display name; a pattern
  with no wildcards is a substring match (`report` finds
  `2026-report-final.pdf`) — one line, kept short.
- Implement iteratively or with memoised recursion — no exponential
  backtracking on patterns like `*a*a*a*b`. Unit tests in walk.rs
  cover: empty pattern, `*`, `?` at edges, substring mode, case
  folding, and a pathological pattern completing fast.

## Implementation requirements

- Walk on ONE worker thread spawned by `start_search`, holding its
  own `shell::com::ComGuard`; enumeration reuses `shell::list_folder`
  per directory (non-recursive) and this module recurses itself.
- Cancellation: an `AtomicBool` shared between handle and worker,
  checked before entering each directory and between batches; on
  cancel the worker stops promptly and still calls `on_done` once
  with the counts so far. `on_done` fires exactly once per search on
  every exit path (complete, cancelled, root unreadable).
- Batching: call `on_batch` when a batch reaches 64 items or a
  directory level finishes, whichever first; flush before `on_done`.
- Cycle safety: track visited directories by canonical path
  (`std::fs::canonicalize`, lowercased string key in a HashSet); an
  already-visited directory (junction / symlink loop) is skipped
  silently. Never follow a reparse point whose canonical target is
  the root or an ancestor of the current directory. Hard depth cap:
  32 levels below the root; deeper directories are not entered.
- Include semantics: hidden/system items follow the `include` set
  exactly as in `shell::list_folder`; hidden directories are only
  descended into when Hidden is included (or the set is empty).
- Errors: a folder that fails to enumerate is skipped and counted in
  `skipped_errors`; it never aborts the walk. Only failure to read
  the root ends the search early (still via `on_done`).
- Result items are ordinary `ShellItem`s whose `fs_path` is always
  the full path — the UI relies on this for the search tab.

## Non-goals

Content/full-text search, regex patterns, saved searches, searching
inside archives, virtual-folder roots, result sorting (UI's job).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap()` / `expect()` on the worker thread's code paths; a
  worker panic would silently kill the search — count errors instead.
- The worker thread must be joinable-or-detachable without leaking
  the sink: document which one in mod.rs.

## Pass criteria (checked at batch build)

- Compiles in the batch build; matcher unit tests pass.
- Device check later: searching `*.RAF` under a photo tree streams
  results while running, cancel stops within a second, and a tree
  with a junction loop terminates with correct counts.
