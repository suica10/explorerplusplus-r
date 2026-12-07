# Spec: fileops — file operations and shell context menu (M3 core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R's file operations through the modern Shell API
(`IFileOperation`, so progress UI, undo and collision handling come from
Windows itself), clipboard integration in Explorer-compatible formats,
and hosting of the shell context menu (including third-party shell
extensions) for selected items.

## Deliverables

- `src/fileops/mod.rs` — public API
- `src/fileops/ops.rs` — IFileOperation wrappers
- `src/fileops/clipboard.rs` — CF_HDROP + Preferred DropEffect
- `src/fileops/menu.rs` — IContextMenu hosting
- `src/lib.rs` — add `pub mod fileops;` (keep other modules' lines)

Dependencies: std + `windows` crate (add features as needed:
`Win32_UI_Shell`, `Win32_System_Ole`, `Win32_System_Memory`,
`Win32_Graphics_Gdi`). No external crates.

## Public API

```rust
pub enum OpKind { Copy, Move, Delete { to_recycle_bin: bool }, Rename }

/// Queue and perform one operation with the shell progress dialog.
/// `items`: source paths. `dest`: target folder (Copy/Move) or new name
/// (Rename, single item). Runs on the caller's thread (must hold a
/// ComGuard, apartment-threaded); the shell shows progress/collisions.
pub fn perform(
    hwnd: HWND,
    kind: OpKind,
    items: &[PathBuf],
    dest: Option<&Path>,
) -> windows::core::Result<()>;

/// Clipboard in Explorer format: CF_HDROP + Preferred DropEffect
/// (DROPEFFECT_COPY / DROPEFFECT_MOVE for cut).
pub fn clipboard_set(items: &[PathBuf], cut: bool) -> windows::core::Result<()>;
pub fn clipboard_get() -> windows::core::Result<Option<(Vec<PathBuf>, bool)>>; // (paths, is_cut)

/// Show the shell context menu for `items` (all in the same parent
/// folder) at screen point `pt`, hosted by `hwnd`. Returns the verb
/// chosen by any built-in handling the caller must do itself
/// (e.g. "rename" when the menu's rename command is invoked), or None
/// when the menu handled the command or was dismissed.
pub fn show_context_menu(
    hwnd: HWND,
    items: &[PathBuf],
    pt: POINT,
) -> windows::core::Result<Option<String>>;
```

## Implementation requirements

- `perform`: `CoCreateInstance(FileOperation)`, set operation flags:
  `FOF_NOCONFIRMMKDIR | FOFX_NOMINIMIZEBOX`? — keep it conservative:
  `FOFX_SHOWELEVATIONPROMPT` default behaviour, allow undo
  (`FOF_ALLOWUNDO` when to_recycle_bin or Copy/Move), rename-on-collision
  NOT forced (shell asks). Use `NewItem`/`RenameItem`/`CopyItem`/
  `MoveItem`/`DeleteItem` per kind, then `PerformOperations`, then check
  `GetAnyOperationsAborted`.
- Items are filesystem paths in v1: build `IShellItem`s via
  `SHCreateItemFromParsingName`; a nonexistent source is an error before
  queueing (return the failing path in the error message via
  `Error::message` composition — document the approach).
- Clipboard: build `DROPFILES` in global memory exactly as Explorer
  does (double-null-terminated wide string list), plus a
  `Preferred DropEffect` stream/format for cut state. `clipboard_get`
  parses both back; tolerate clipboard content from real Explorer.
- Context menu: get `IShellItemArray` → `IContextMenu` via
  `GetUIObjectOf` on the parent `IShellFolder` (or
  `CreateDefaultContextMenu` — choose the latter, simpler and supports
  extensions), `QueryContextMenu` into an `HMENU`, `TrackPopupMenuEx`,
  dispatch `InvokeCommand` with the chosen id; handle `WM_INITMENUPOPUP`/
  `WM_DRAWITEM`/`WM_MEASUREITEM` forwarding only if the simple approach
  requires it — if full owner-draw forwarding is needed, document it as
  a known gap instead of half-implementing it. Add our own items is out
  of scope; the rename verb is reported back to the caller.
- Every `unsafe` block: one-line `// SAFETY:` comment. No panics on
  malformed clipboard data (return None/Err).

## Tests (code only)

Pure-Rust unit tests for the DROPFILES buffer build/parse round-trip
(extract the byte-layout logic into pure functions over Vec<u8>).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Copy/move/delete/rename work against real
  Explorer both directions (our clipboard paste in Explorer, Explorer's
  cut/copy paste in Explorer++R); context menu shows third-party
  extensions (e.g. 7-Zip) and invoking one works.
