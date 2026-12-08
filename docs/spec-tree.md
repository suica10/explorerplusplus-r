# Spec: tree — left tree pane bound to the shell namespace

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The folder tree on the left of the main window (the ShellTreeView
equivalent, implemented here — upstream's own replacement view is
unfinished, so this does not wait for it). One TreeView control that
mirrors the shell namespace: selecting a node navigates the active
tab to it. Folders only; files never appear in the tree.

## Deliverables

- `src/ui/tree.rs` — everything below
- `src/ui/mod.rs` — add `pub mod tree;` (keep other modules' lines)

Dependencies: std + `windows` crate 0.58 (add features as needed:
`Win32_UI_Controls`, `Win32_UI_Shell`). No other crates. Reuse, do not
reimplement: `shell::list_folder` / `ShellItem` (spec-m1-shell.md),
`shell::icons::{icon_for, system_image_list}` (spec-icons.md), and
`watcher::WatchEvent` (spec-shell-watcher.md).

## Public API

```rust
/// Events the tree reports to the main window. The window owns
/// navigation; the tree never touches tabs directly.
pub enum TreeEvent {
    /// User selected a node: navigate the active tab here.
    Navigate(PathBuf),
}

/// Tree pane hosted inside the main window; state in a Box<TreePane>
/// reached through the window state (ui's GWLP_USERDATA pattern).
pub struct TreePane { /* private */ }

impl TreePane {
    /// Create the TreeView under `hwnd_parent`, populate the root.
    pub fn new(
        hwnd_parent: HWND,
        on_event: Box<dyn FnMut(TreeEvent)>,
    ) -> windows::core::Result<Self>;

    /// Resize/reposition the control inside the parent (WM_SIZE).
    pub fn layout(&mut self, rect: RECT);

    /// Make `path` visible/selected without raising Navigate (used
    /// when the tab navigates by other means); expands ancestors.
    pub fn sync_to_path(&mut self, path: &Path);

    /// Apply a watcher event: refresh the affected subtree(s).
    pub fn on_watch_event(&mut self, ev: &WatchEvent);

    /// Forward a WM_NOTIFY for the TreeView (TVN_* codes).
    /// Returns true when the message was consumed.
    pub fn handle_notify(&mut self, nmhdr: &NMHDR) -> bool;
}
```

## Implementation requirements

- Control: TreeView with `TVS_HASBUTTONS | TVS_HASLINES |
  TVS_LINESATROOT | TVS_SHOWSELALWAYS`, double-buffered
  (`TVS_EX_DOUBLEBUFFER` via TVM_SETEXTENDEDSTYLE) against flicker.
  Attach the small system image list from
  `shell::icons::system_image_list(false, false)`; per spec-icons.md
  the handle is shell-owned — never destroy it.
- Data model: each node's `lParam` is an index into a
  `Vec<NodeData>` owned by TreePane (never a raw pointer to a Rust
  struct). `NodeData { path: PathBuf, expanded_once: bool }`.
- Root: no visible root item — top-level items are the Desktop
  folder's children, enumerated like any other folder. v1 scope is
  filesystem folders, so drives appear via their paths; items
  without an `fs_path` are skipped (as in `list_folder`).
- Lazy expansion: a folder node starts with a placeholder child (so
  the + button shows). On `TVN_ITEMEXPANDING`, if `expanded_once` is
  false, enumerate on a worker thread (never block the UI thread),
  post results back via a custom window message, and replace the
  placeholder. Enumeration is `shell::list_folder(path, include,
  SortKey::Name)` with `Include::Folders`, plus `Hidden`/`System`
  only when `settings::Settings` enables them; drop non-folders.
- Selection: a user-originated `TVN_SELCHANGED` raises
  `TreeEvent::Navigate(path)`. Programmatic selection from
  `sync_to_path` is suppressed with a guard flag so navigation does
  not echo back into the tab.
- Icons: `ShellItem::icon_index` from enumeration, falling back to
  `shell::icons::icon_for` where no enumeration has happened yet;
  overlay indices are not rendered in v1. Enumeration failures
  leave the node collapsed, placeholder removed, and are reported
  through the ui module's status-bar error path; never panic.
- Watcher refresh: `WatchEvent::PartialUpdate` reloads the children
  of each affected expanded parent node; `WatchEvent::Refresh`
  reloads the whole visible tree. Both preserve expansion and
  selection where paths still exist. A deleted folder's node is
  removed; if selected, selection moves to its parent silently.
- Keyboard: rely on built-in behaviour (arrows, Left/Right
  expand/collapse, type-ahead search, Enter selects); no subclassing.
## Non-goals

Rename-in-place, drag & drop to/from the tree (separate spec),
context menus on tree nodes, checkboxes, virtual folders (Recycle
Bin, Libraries) as navigable nodes.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap()` on shell or window results on the UI thread.
- Worker-thread results carry the node's stable Vec index, not an
  HTREEITEM captured before a possible refresh; re-validate on apply.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. The tree expands drives lazily without UI
  stalls, selecting a node navigates the active tab, list-view
  navigation syncs tree selection, and external folder create/delete
  updates the expanded tree nodes live.
