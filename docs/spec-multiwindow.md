# Spec: multiwindow — multiple top-level windows, startup set (ui/core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R as a multi-window app: several top-level windows in one process,
a configured folder set at launch, and session persistence extended from one
window to many. This module owns the window registry and lifecycle on top
of spec-ui-m1.md's window.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/multiwindow.rs` — window registry, create/close lifecycle
- `src/ui/mod.rs` — add `pub mod multiwindow;` (keep other lines)
- The session delta below, implemented in `src/core/session.rs` — the only
  change outside multiwindow.rs; restructure nothing else there.

Dependencies: std + `windows` crate 0.58; no other crates.

## Threading and COM rules (M3 scope, fixed)

- ONE UI thread hosts ALL windows of the process: `ui::run`'s message loop
  is the only loop; creating a window starts no thread.
- The single `shell::com::ComGuard` created on that thread at
  startup (spec-ui-m1.md) covers every window — COM apartments are
  per-thread, so no per-window guard is needed or allowed (document
  on `create_window`). Each window keeps its own `Box<WindowState>`
  via GWLP_USERDATA; other windows' state is touched only via messages.

## Public API

```rust
/// Create + register a top-level window showing `folder` (first
/// tab). Called by ui::run initially and by dispatch (New Window).
pub fn create_window(folder: &Path) -> windows::core::Result<HWND>;
/// Number of live top-level windows.
pub fn window_count() -> usize;
/// Close one window (WM_CLOSE path). At zero the loop ends
/// (PostQuitMessage): the LAST window closing is app exit, with
/// the session saved first (below).
pub fn close_window(hwnd: HWND);
```

## Behaviour

- New Window sources: File > New Window (spec-menus.md) opens at
  the active tab's folder; Shift-modified opens (Shift+double-click
  a folder, Shift+Enter in the address bar) open the target in a NEW
  window instead of a tab. Ctrl-modified opens stay tabs (M1).
- Windows are independent: navigation, tabs and thumbnails in one never
  block or refresh another; they share only the thumbs service and the
  settings/session stores. Locked tabs are navigation guards, not close
  guards: closing a window with locked tabs asks NOTHING — locks are
  persisted, not prompted.
- Exit path, in order: capture the session of windows still open (one closed
  mid-run is NOT in the next launch's restore set), save session + settings, then PostQuitMessage.

## Startup folder set

- Settings delta (described here; do NOT edit spec-settings.md): `Settings`
  gains `pub startup_folders: Vec<PathBuf>` (repeat lines
  `startup_folder=<escaped path>`, capped at 16 on save; empty = off).
- Launch precedence in `ui::run`: (1) cmdline OpenActions (spec-cmdline.md)
  if any; (2) else the saved session, if one loads; (3) else, if
  `startup_folders` is non-empty, ONE window whose tabs are exactly that set
  in order, first tab active; (4) else one window at home. A fresh-start
  feature only, never an override of a restorable session; bad entries fall
  back per spec-session.md, never fatal.

## Session delta (implement in session.rs, same file format rules)

- `Session` changes from one window's data to:
  ```rust
  pub struct WindowState {
      pub tabs: Vec<TabState>, pub active_tab: usize,
      pub window_x: i32, pub window_y: i32, pub maximised: bool,
      pub window_width: u32, pub window_height: u32,
  }
  pub struct Session {
      pub windows: Vec<WindowState>,   // never empty in a valid session
      pub active_window: usize,        // clamped into range on load
  }
  ```
  The current Session fields move into WindowState unchanged
  (TabState untouched). `AppStateView` gains the same shape:
  `pub windows: Vec<WindowView>`, mirroring WindowState with the
  rect-tuple style already used there.
- File format: `version` becomes 2; a version-1 file loads wrapped as a
  one-window session; version > 2 is ignored (None), as before. Keys gain a
  window index: `window_count`, `active_window`, per window
  `win.<w>.tab_count`, `win.<w>.active_tab`, `win.<w>.window_x` …, tab keys
  nested as `win.<w>.tab.<i>.path`.
- Restore: create windows in stored order via `create_window`, apply each
  WindowState, foreground `active_window` last. The spec-session.md folder
  fallback applies per tab in every window; a window whose tabs all vanished
  restores with one home tab.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- window_count is registry-maintained (increment in create_window, decrement
  on WM_DESTROY), never recomputed by enumerating windows.
- No `unwrap`/`expect` on session/settings I/O paths.

## Tests (code only)

In session.rs: version-1 bytes load as a one-window v2 session; a v2 round-trip
(two windows × several tabs) preserves order, active window/tab, rects and
locks; a v3 file returns None.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. New Window and Shift+open create real second
  windows in one process; closing one leaves the other usable; closing the
  last exits, and the next launch restores both windows with tabs and locks;
  with no session saved, a configured startup set opens as tabs in one window.
