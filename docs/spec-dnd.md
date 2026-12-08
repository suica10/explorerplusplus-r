# Spec: dnd — drag & drop for the list view

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Drag & drop between Explorer++R's list view and the rest of Windows:
drag selected items out (to Explorer, the desktop, other apps), and
accept drops onto items in the view and onto its background. All
data moves through shell data objects and shell file operations —
this module never copies file bytes itself.

Placement: `src/fileops/dnd.rs` — drop execution reuses fileops'
machinery; the address bar's drop target (spec-addressbar.md)
shares these helpers; ui only hosts the views.

## Deliverables

- `src/fileops/dnd.rs` — everything below
- `src/fileops/mod.rs` — add `pub mod dnd;` (keep other lines); re-export the three public functions
- `src/ui/listview.rs` — minimal hookup only: begin-drag on
  LVN_BEGINDRAG, register/unregister the drop target with the
  list view's lifetime

Dependencies: std + `windows` crate 0.58 (add features as needed:
`Win32_UI_Shell`, `Win32_System_Ole`, `Win32_System_Com`). No other
crates. Reuse `fileops::perform` / `OpKind` and the Preferred
DropEffect conventions of `fileops::clipboard_set` (spec-fileops.md);
do not reimplement them.

## Public API

```rust
/// Begin a drag of `items` (all in one parent folder) from the list
/// view: build the shell IDataObject, run DoDragDrop on the UI
/// thread, return the completed effect (NONE when cancelled). After
/// a completed MOVE drag out, the caller refreshes the source folder.
pub fn begin_drag(
    hwnd: HWND,
    items: &[PathBuf],
) -> windows::core::Result<u32 /* DROPEFFECT */>;

/// Register `hwnd` (list view, or the address bar) as a drop target
/// resolving against `current_folder` (for background drops). RAII:
/// dropping the registration calls RevokeDragDrop; one per HWND.
/// `on_navigate` is how the address bar receives folder/file drops;
/// the list view passes a no-op (its drops are file operations).
pub fn register_drop_target(
    hwnd: HWND,
    current_folder: &Path,
    on_navigate: Box<dyn FnMut(PathBuf)>,
) -> windows::core::Result<DropRegistration>;

pub struct DropRegistration { /* private: hwnd */ }
impl Drop for DropRegistration { /* RevokeDragDrop */ }
/// Update the folder a target resolves against (every navigation).
pub fn set_target_folder(hwnd: HWND, folder: &Path);
```

## Implementation requirements

- Drag source: obtain the `IDataObject` from the parent folder's
  `IShellFolder::GetUIObjectOf` (IID_IDataObject) for the selected
  items — not a hand-built CF_HDROP — so receivers see the full
  shell format set. Implement `IDropSource` minimally:
  QueryContinueDrag returns DRAGDROP_S_CANCEL on ESC, DRAGDROP_S_DROP
  on mouse-up; GiveFeedback uses default cursors. `DoDragDrop`
  allows `COPY | MOVE | LINK` effects.
- Drop target: implement `IDropTarget` in Rust via the `windows`
  crate's interface macros. On DragEnter/DragOver, hit-test the
  point against the list view (`ListView_HitTest` via a small
  callback stored in the registration; document the choice):
  - folder item → that folder is the destination;
  - executable or other non-folder item → the destination is the
    item itself (the drop is offered to it, e.g. open files with it);
  - empty area / background → the view's current folder.
- Effect selection follows the shell convention: default is the
  source's Preferred DropEffect when present, else MOVE when source
  and destination share a volume, COPY otherwise. Ctrl forces COPY,
  Shift forces MOVE, Ctrl+Shift forces LINK. Never return an effect
  outside the data object's allowed set.
- Drop execution:
  - Folder or background destination: go through the destination
    folder's own shell drop handling (its IDropTarget from
    GetUIObjectOf); fall back to `fileops::perform` (Copy/Move per
    the chosen effect, paths from CF_HDROP) if unavailable.
  - Non-folder destination: pass the data object to that item's own
    IDropTarget (from GetUIObjectOf); do not emulate its handling.
  - LINK: use the same shell route (the destination's drop target
    creates the shortcuts); if unavailable, return DROPEFFECT_NONE
    rather than hand-writing .lnk files.
- ESC during drag-over cancels cleanly: DragLeave (and a completed
  Drop) always clears the drop highlight, item or background.
- Lifetime: the IDropTarget is COM reference-counted; the
  registration keeps it alive while the HWND stays registered.
  `set_target_folder` swaps the folder in RefCell-guarded state.

## Non-goals

Drag images / ghost visuals, drag between tabs, right-button drag
menus (v2), drops onto tree nodes (the tree spec excludes them),
internal-only clipboard formats, custom auto-scroll.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- COM interface methods must not panic across the FFI boundary:
  convert errors to HRESULTs inside every method.
- No file I/O in this module; CF_HDROP paths serve only the
  fileops fallback route.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Dragging files between Explorer++R and Explorer
  works both ways with copy/move/link per modifiers, ESC cancels, and
  drops on a folder, an .exe, and empty background land where Explorer
  would put them; a move-drag out refreshes the source view.
