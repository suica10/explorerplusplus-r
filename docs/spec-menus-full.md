# Spec: menus-full — Selection / Actions / Window menus (extension of spec-menus)

Implementer: Ember 1.1 (implementation) / Claude seat or successor audit seat (audit).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test / any compiler. All code is built later in one batch by Muse.**

## Purpose

spec-menus.md shipped 6 of upstream's 10 menus (File/Edit/View/Go/Tools/Help). This spec adds the remaining three that are not Bookmarks — **Selection**, **Actions**, **Window** — closing gap G4 of docs/gap-list-2026-12-10.md. Bookmarks is owned by spec-bookmarks-ui.md and is not touched here. This extends the existing command surface, never parallels it: same module, same tables, same dispatch entry.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/commands.rs` — extend `CommandId` + `ACCELS` (spec-menus.md owns the file; add, never restructure)
- `src/ui/menus.rs` — three more menus in the static menu table, two dynamic submenus (Open With, Window list)
- `src/core/multiwindow.rs` — one read-only accessor added (see Window menu)

Dependencies: std + `windows` crate 0.58 only. No other crates.

## Invariants carried over from spec-menus.md

- **One dispatch entry**: every new command ends in the existing `commands::dispatch`. No second routing path, no menu-local handlers that bypass it.
- Menus are built from the static (menu, label, CommandId) table; chord text comes from `ACCELS`, never literals. Enable/disable is evaluated on `WM_INITMENUPOPUP`, per menu. dispatch never panics; a command whose backing feature is absent is a status-bar note, not a crash.

## New CommandIds (grouped per menu, appended to the enum)

```rust
// Selection
SelectNone, SelectByPattern,
// Actions
NewFolder, NewFile, CreateShortcut, CopyName,
OpenWith(u16),        // index into the menu-open snapshot (below)
OpenAppEditor,
// Window
CloseAllWindows,
ActivateWindow(u16),  // index into the menu-open snapshot (below)
```

`SelectAll`, `InvertSelection`, `CopyPath`, `NewWindow` and `CloseWindow` already exist in the enum (Edit/File groups) — the new menus reference those variants; **do not duplicate them**. The `u16` payloads keep `CommandId: Copy`. A payload index is valid only against the snapshot stored in `WindowState` when the menu was opened; dispatch resolves it against that snapshot, out-of-range = no-op note.

## (a) Selection menu — after Edit, before View

Rows: Select All · Invert Selection · Select None · — · Select by Pattern…

- Select All / Invert Selection / Select None act on the active tab's list view selection only (the listview module owns the mechanics; dispatch calls it, as the Edit-menu entries already do for the first two).
- **Select by Pattern…** opens a small modal dialog owned by menus.rs: one pattern edit, a Select / Deselect radio pair (Select default), OK / Cancel. On OK, every item in the current folder has its selection state set (Select) or cleared (Deselect) iff `filter::matches(name, pattern)` — the filter module's matcher (spec-filter.md: `*` / `?`, case-insensitive, `;`-separated sub-patterns, empty pattern matches nothing). Reuse it; no second matcher. Non-matching items keep their state in both modes.
- Enablement on menu open: Select All and Select by Pattern… are disabled when the folder lists no items; Invert Selection and Select None are disabled when nothing is selected.

## (b) Actions menu — after View, before Go

Rows: New Folder · New File · — · Create Shortcut · — · Copy Path · Copy Name Only · — · Open With ▸

- New Folder / New File route to spec-newitem.md: New Folder calls `create_folder`, New File creates via the first entry of `list_new_types()` (the generic text-file type; the full shell-New submenu stays newitem's own surface, not this menu). Both act in the current folder, then start inline rename of the created item through the existing rename path.
- Create Shortcut: creates a `.lnk` to the selected item in the current folder, via the same IShellLink route spec-special.md defines for paste-as-link — call that helper, do not reimplement. Disabled when the selection is empty.
- Copy Path = the existing `CopyPath` (full paths of the selection); Copy Name Only copies file names only, one per line. Both use fileops' clipboard helpers.
- **Open With ▸** is a dynamic submenu rebuilt on menu open from the app-editor entries stored in settings (spec-dialogs.md (d)): one row per entry (label = entry name) → `OpenWith(index)`; dispatch launches the selected items with that entry's path + parameters. A final separator + "Choose Application…" row → `OpenAppEditor`, opening the Application Editor dialog. With zero entries the submenu holds only "Choose Application…".
- **Send To is out of scope**: no row, no placeholder, no stub (upstream has it; deliberately not cloned here).

## (c) Window menu — after Tools, before Help

Rows: New Window · Close Window · Close All Windows · — · (dynamic list)

- Cascade / Tile are **out**: window management here is tab-centric (spec-multiwindow.md: one process, independent top-level windows), not MDI-style arrangement, so arrangement commands would be dead rows. State this in a code comment where the menu table is defined.
- The dynamic list comes from spec-multiwindow.md's window set. That module keeps a registry but exposes no enumeration, so add exactly one accessor there: `pub fn windows_snapshot() -> Vec<(HWND, String)>` — (hwnd, title) pairs in creation order, registry-maintained like `window_count`. No other multiwindow change.
- On menu open, menus.rs stores the snapshot in `WindowState`, appends one row per window labelled with its title, checks the row whose HWND is this window, maps row *i* to `ActivateWindow(i as u16)`. dispatch resolves the HWND from the snapshot and raises it (`SetForegroundWindow` + restore if iconic). A stale HWND (closed since the snapshot) is a no-op, never an error.
- Close All Windows closes every window through multiwindow's `close_window`; spec-multiwindow.md's normal last-window exit/session path applies unchanged.

## Accelerator additions + conflict check

One addition: **Ctrl+Shift+N → NewFolder** (the Explorer chord). Checked against every existing `ACCELS` row (Ctrl+T, Ctrl+W, Ctrl+N, F2, F5, Ctrl+L, Backspace, Alt+Left/Right/Up, Ctrl+A, Ctrl+C/X/V, Delete, Shift+Delete): it differs from Ctrl+N by the shift flag and collides with none. All other new commands are chordless (menu-only).

Menu order after this spec: File · Edit · Selection · View · Actions · Go · Bookmarks (inserted by spec-bookmarks-ui.md) · Tools · Window · Help.

## Non-goals

- The Bookmarks menu and its commands (spec-bookmarks-ui.md). Send To (above). Dynamic Go/history items (still spec-menus.md non-goals). Any change to existing menus' rows or chords.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No chord or label literals outside the two tables (EN only).
- Snapshot indices are bounds-checked at dispatch; no indexing panic path.

## Tests (code only)

Table-driven: no duplicate chords in `ACCELS` including the addition; every new menu row's CommandId covered by the dispatch match; the pattern-dialog match set/clear logic over a fake item list as a pure function test (dialog itself excluded).

## Pass criteria

- All 9 static menus (Bookmarks aside) present in upstream order; shared commands behave identically via menu, toolbar and chord, as before.
- Selection menu greys exactly as specified on an empty folder and an empty selection; Select by Pattern selects/deselects precisely the `filter::matches` set.
- Open With lists the app-editor entries, launches through the chosen one, and "Choose Application…" opens the editor.
- Window menu lists the live windows, checks the current one, raises the clicked one; Close All Windows exits via the normal session-save path.
