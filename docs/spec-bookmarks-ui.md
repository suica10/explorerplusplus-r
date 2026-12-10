# Spec: bookmarks-ui — Bookmarks menu, bar, and dialogs (ui)

Implementer: Ember 1.1 (implementation) / Claude seat or successor
audit seat (audit).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo
test / any compiler. All code is built later in one batch by Muse.**

## Purpose

Close gap G3 (docs/gap-list-2026-12-10.md): the bookmark core model
exists (spec-bookmarks.md — tree, CRUD, `toolbar_items()`,
persistence) but has no UI at all: no menu, no bar, no way to add
or organise a bookmark. This spec is that UI layer, and only that
layer — the core module is not modified.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/bookmarks_ui.rs` — menu construction, the bar control,
  star state, navigation glue
- `src/ui/dialogs/bookmark_add.rs` — add-bookmark dialog
- `src/ui/dialogs/organize_bookmarks.rs` — organize dialog
- `src/ui/dialogs/mod.rs` — add the two dialog modules
- `src/ui/commands.rs` — add `BookmarkCurrent`, `BookmarkAllTabs`,
  `OrganizeBookmarks` to `CommandId` (+ `ACCELS` rows: Ctrl+D =
  BookmarkCurrent; the others unbound)
- `src/ui/menus.rs` — add the Bookmarks menu (below) and the star
  toolbar button to the toolbar construction
- `src/ui/mod.rs` — add `pub mod bookmarks_ui;`

Dependencies: std + `windows` crate 0.58 only. Reuse: `core::
bookmarks::{Bookmarks, BookmarkNode, ToolbarItem}` (index paths
per spec-bookmarks.md), `shell::icons::icon_for` for bar/menu
icons, the window's existing navigate-active-tab path (the same
entry `TreeEvent::Navigate` ends in), `commands::dispatch`.

## (a) Bookmarks menu

- Menu-bar entry "Bookmarks" between Go and Tools. Fixed head:
  "Bookmark This Folder" (`BookmarkCurrent`), "Bookmark All
  Tabs" (`BookmarkAllTabs`), separator, "Organize Bookmarks"
  (`OrganizeBookmarks`), separator — then the bookmark tree.
- The dynamic tail is **rebuilt on every `WM_INITMENUPOPUP`** for
  this menu (bookmarks may have changed since the last open):
  top-level bookmarks are items; bookmark folders are cascading
  submenus, recursively. Item text = node name; a bookmark whose
  path no longer exists is shown greyed, never hidden.
- Dynamic items use a reserved command-id range (`0x9000..`,
  outside `CommandId`): at rebuild time keep a snapshot
  `Vec<Vec<usize>>` mapping range offset → index path in the ui
  state. `WM_COMMAND` checks the range **before** dispatch; a hit
  navigates the active tab to that bookmark's path. A stale
  snapshot resolves through `Bookmarks::node`; a vanished node
  is a no-op, never a panic.
- `BookmarkAllTabs`: one bookmark per open tab, in tab order,
  appended at the top level, named by each folder's display name;
  then save (the core contract: the UI saves after every
  successful mutation — here and everywhere below).

## (b) Bookmarks bar

- A toolbar-class row hosted by spec-window-chrome.md's slot
  (created via the chrome create contract: `new(hwnd_parent, …)`,
  `layout(rect)`, `preferred_height()`), visible per
  `settings.show_bookmarks_bar`. Content derives from
  `Bookmarks::toolbar_items()`: a bookmark is a button (icon from
  `icon_for(path)` + name); a folder is a dropdown button whose
  popup renders its children recursively (same snapshot mapping
  as the menu). Clicking a bookmark navigates the active tab.
- Overflow is the control's native chevron behaviour, exactly as
  spec-menus.md specifies for the main toolbar — no hand-rolled
  popup. The bar is rebuilt (items re-derived) whenever bookmarks
  change and whenever the organize/add dialogs close with OK.

## (c) Add-bookmark dialog (`BookmarkCurrent`)

- Modal dialog: Name edit (prefilled with the current folder's
  display name), Path as read-only text, "Create in" picker = a
  combo listing bookmark folders by indented name (top level
  first, default = top level), Create / Cancel.
- Create → `add_bookmark(parent, name, path)` on the live tree,
  save, close. An `EmptyName` error keeps the dialog open with
  the name field focused — the core error is the validation.

## (d) Organize dialog

- Opens on a **working copy** (clone of the live `Bookmarks`),
  like the options dialog: OK replaces the live tree with the
  copy and saves; Cancel discards the copy untouched.
- A TreeView mirrors the bookmark tree (names only). Buttons:
  New Folder (`add_folder` under the selected folder, or top
  level), Rename (in-place label edit via `rename` on end-edit;
  empty name rejects the edit), Delete (`remove`; deleting a
  folder deletes its subtree — the dialog copy says so), Up /
  Down (reorder within the parent via `move_node`, honouring
  its after-removal index semantics; disabled at the ends).
  Selection survives each operation where the node still
  exists; index paths are re-derived at click time, never
  cached across a mutation.

## (e) Star toggle

- The main toolbar gains a star button (`BookmarkCurrent`).
  Its pressed state = `Bookmarks::find_by_path(current folder)`
  is `Some`, refreshed after every navigation, tab switch, and
  bookmarks mutation — query the model each time, no cached flag.
- Clicking the star when the folder is **not** bookmarked opens
  the add dialog (c). When it **is** bookmarked, clicking removes
  that bookmark and saves (status-bar note names what was
  removed). The menu item "Bookmark This Folder" always opens
  the add dialog; only the star toggles.

## Strings

New UI strings go through spec-i18n.md's table; add the ids this
spec needs (menu/dialog labels above) to the EN table in the same
change — no literals in the dialog code beyond the table.

## Non-goals

Drag & drop on the bar or in the organize tree (buttons only),
bookmark import/export, sync, editing a bookmark's path in the
organize dialog (delete + re-add covers it), per-bookmark icons
beyond the shell folder icon.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap` on core results or index paths in UI code; a core
  error surfaces as a status-bar note or a greyed item.
- The core module (`src/core/bookmarks.rs`) is not edited.

## Pass criteria

- Bookmarks menu opens with the current tree, folders cascading;
  clicking any bookmark navigates the active tab to it.
- Ctrl+D / star / menu all reach the add dialog with the name
  prefilled; after Create, the bookmark is in the menu, the
  bar, and bookmarks.ini after a restart.
- The bar shows top-level items, folder dropdowns work, and a
  narrow window puts overflow behind a working chevron.
- Organize: rename / delete / new folder / up / down all stick
  on OK and are fully undone by Cancel. The star is pressed
  exactly when the current folder is bookmarked.
- Report lists the changed files with SHA-256 hashes, as usual.
