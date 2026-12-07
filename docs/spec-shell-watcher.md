# Spec: watcher — folder change notification via SHChangeNotify

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Tell the UI when the contents of an open folder change on disk (files
created, deleted, renamed by any process), so the view can refresh
without polling. One watcher per open folder; this module owns the shell
notification registration and nothing else.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/watcher/mod.rs` — public API below, registration handle (RAII)
- `src/watcher/notify.rs` — event classification + debounce/coalescing (pure logic, unit-testable without Windows APIs)
- `src/lib.rs` — add `pub mod watcher;` (keep other modules' lines)

Allowed dependency changes: extend the `windows` crate features in Cargo.toml as needed (expected additions: `Win32_UI_Shell`, `Win32_UI_WindowsAndMessaging`). Do not add other crates. Target `windows` crate version already in Cargo.toml (0.58).

## Public API

```rust
pub enum ChangeKind { Created, Deleted, Renamed, Modified, StructureChanged }

pub enum WatchEvent {
    /// Something specific changed; UI may update just these paths.
    PartialUpdate { paths: Vec<PathBuf>, kind: ChangeKind },
    /// Change is broad or unclassifiable; UI must reload the folder.
    Refresh { folder: PathBuf },
}

pub type WatchCallback = Box<dyn FnMut(WatchEvent) + Send>;

pub struct Watcher { /* private */ }
pub struct WatcherHandle { /* private: registration id + hwnd */ }

impl Watcher {
    /// Register for change notifications on `path` (recursive).
    /// Must be called on the UI thread that owns `hwnd`; events come
    /// back to that window as `WM_WATCHER_NOTIFY` (see below) and the
    /// window forwards them to `WatcherHandle::handle_message`.
    pub fn start(
        hwnd: HWND,
        path: &Path,
        callback: WatchCallback,
    ) -> windows::core::Result<WatcherHandle>;
}

impl WatcherHandle {
    /// Called from the window procedure on `WM_WATCHER_NOTIFY`.
    /// Converts PIDLs to paths, feeds the coalescer, and invokes the
    /// callback (on the UI thread) when a batch is ready.
    pub fn handle_message(&mut self, wparam: WPARAM, lparam: LPARAM) -> bool;
}
impl Drop for WatcherHandle { /* SHChangeNotifyDeregister */ }
```

## Implementation requirements

- Register with `SHChangeNotifyRegister`: sources
  `SHCNRF_InterruptLevel | SHCNRF_ShellLevel`, one
  `SHChangeNotifyEntry` for the folder's PIDL with `fRecursive = true`,
  event mask = all `SHCNE_*` flags listed in the classification below.
  Delivery is via a custom window message,
  `WM_WATCHER_NOTIFY = WM_APP + 0x2A`, passed as the `wMsg` argument.
- Event classification (in `notify.rs`, data-driven table):
  - PartialUpdate: `SHCNE_CREATE`, `SHCNE_DELETE`, `SHCNE_MKDIR`,
    `SHCNE_RMDIR`, `SHCNE_RENAMEITEM`, `SHCNE_RENAMEFOLDER`,
    `SHCNE_UPDATEITEM`, `SHCNE_UPDATEDIR`, `SHCNE_ATTRIBUTES`.
  - Refresh: `SHCNE_DRIVEADD`, `SHCNE_DRIVEREMOVED`, `SHCNE_FREESPACE`, `SHCNE_MEDIAINSERTED`, `SHCNE_MEDIAREMOVED`, `SHCNE_SERVERDISCONNECTED`, `SHCNE_ASSOCCHANGED`, and any event whose paths fall outside the watched folder.
  - **Unknown event IDs must be ignored without crashing**: log a
    warning (`eprintln!`, no logging crate) with the raw ID and drop
    the event. (Behaviour required by upstream fix 5c24c65, 2026,
    PORT #1 — new shell events must never take the app down.)
- Debounce/coalesce: bursts within a 100 ms window collapse into one callback. `PartialUpdate` paths accumulate (deduplicated, order of first appearance); if any event in the window classifies as Refresh, the whole batch escalates to a single `Refresh`. The coalescer takes timestamps as a parameter so unit tests control time — no sleeping in tests, no timer thread in production (flush on the next message after the window expires, or immediately from `handle_message` when a later event arrives past the window).
- PIDL ownership (the invariant this spec exists to pin down):
  - PIDLs delivered in the notification message are **borrowed** from
    the shell: convert with `SHGetPathFromIDListW` during
    `handle_message` only, never store them, never free them.
  - PIDLs this module allocates itself (the registration entry's PIDL
    from `SHParseDisplayName` / `ILCreateFromPathW`) are **owned**:
    free exactly once with `ILFree`, after deregistration, in Drop.
  - A path that fails conversion (virtual item) is skipped, not an
    error; if both paths of an event are virtual, drop the event.
- Unregister on Drop via `SHChangeNotifyDeregister` with the stored
  registration ID, then free the owned PIDL. Drop must not panic even
  if registration partially failed — guard each step.
- No `unsafe` outside the FFI calls themselves; every `unsafe` block
  gets a one-line `// SAFETY:` comment. Callbacks run only on the UI
  thread; the callback is never invoked after Drop.

## Out of scope

Refreshing/rendering the view itself, watching more than the folders handed to `Watcher::start`, file operations, polling fallbacks, notifications for virtual (non-filesystem) folders.

## Tests (code only — will be run later)

Pure-Rust unit tests in `notify.rs`: classification of every listed `SHCNE_*` constant, unknown ID → ignored, three events inside 100 ms → one batch, a Refresh-class event escalates its whole batch, path deduplication inside a batch, window boundary (event at +101 ms starts a new batch).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate.
- With a folder open: creating, renaming and deleting files from another process updates the view within ~1 s, an unknown/future shell event does not crash the app, and closing the folder leaves no live registration (no notifications delivered afterwards).
