# Spec: window-chrome — main-window hosting and layout (ui)

Implementer: Ember 1.1 (implementation) / Claude seat or successor
audit seat (audit).
Recommended tier: Neon (invariant-heavy — one layout owner for every
control the window hosts).
**Hard constraint: write code only. Do NOT run cargo build / cargo
test / any compiler. All code is built later in one batch by Muse.**

## Purpose

Close gaps G1/G2/G7 (docs/gap-list-2026-12-10.md): the modules exist
— menus' toolbar, the tree pane, the address bar, the bookmarks and
drives bars — but the running main window renders only a menu bar, a
bare address text and the list. This spec is the **host**: it defines
where every control sits, who creates it, and the one layout pass
that positions them all. Chrome owns geometry and nothing else;
every hosted control's content and behaviour stay with its module.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/chrome.rs` — layout engine, nav buttons, splitter
- `src/ui/window.rs` — create the hosted controls at window
  creation, store them in `WindowState`, call the layout pass
- `src/ui/mod.rs` — add `pub mod chrome;` (keep other lines)
- `src/ui/commands.rs` — add `ToggleTreePane` to `CommandId`
  (View menu gains the check item "Folder Pane"; no chord)

Dependencies: std + `windows` crate 0.58 only. Reuse, do not
reimplement: `menus` (menu bar + toolbar construction, spec-menus.md),
`tree::TreePane`, `addressbar::AddressBar`, `bookmarks_ui` bar
(spec-bookmarks-ui.md), `drives_bar` (spec-drives-bar.md), the tab
control + list view (ui M1), the status bar (spec-statusbar-full.md).

## The layout (top to bottom, then left to right)

```
menu bar      (system-sized)   toolbar        (menus module)
address row   [Back][Forward][Up] | address bar (rest)
bookmarks bar (hosted slot; height 0 when hidden)
drives bar    (hosted slot; height 0 when hidden)
client area   tree pane | splitter | tab control + list
status bar    (system-sized strip at the bottom)
```

## Create contract for hosted controls

Every hosted module follows the same shape (tree and addressbar
already have it):

```rust
fn new(hwnd_parent: HWND, /* module args */) -> Result<Self>;
fn layout(&mut self, rect: RECT);        // position inside rect
fn preferred_height(&self) -> i32;       // row controls only
```

Chrome calls `new` once at window creation and keeps the values in
`WindowState`. Chrome **only positions**: it never sends content
messages to a hosted control, never reads its internals, and a
module never positions itself outside its given rect. The tab
control and list view are positioned by the same pass (the list
fills the tab control's display area, as in ui M1).

## The one layout pass

- `chrome::layout_window(hwnd, state)` recomputes **every** child
  rect from `GetClientRect` and calls each control's `layout`.
  It runs on `WM_SIZE`, on any bar visibility toggle, and on tree
  show/hide. No other code moves a hosted control — a control found
  in the wrong place is a chrome bug, not a module bug.
- Row heights come from each row control's `preferred_height()`
  after creation (toolbar autosize, address bar = ComboBoxEx
  height, bars likewise); no row height is a literal in chrome.
  A hidden bar's slot collapses to height 0 and the rows below
  move up — hiding never leaves a gap.
- Client area: tree pane takes `settings.tree_width` from the
  left when visible (0 when hidden), the splitter takes 5 px,
  the tab/list area takes the rest. Minimums: tree 120 px, list
  area 200 px; on a too-narrow window the tree yields first.

## Splitter

- A plain child window (static class, `SS_NOTIFY`); `WM_SETCURSOR`
  over it gives `IDC_SIZEWE`. Dragging captures the mouse and
  re-runs the layout pass with the candidate width clamped to
  the minimums; on release it writes `settings.tree_width` and
  saves. Double-click resets the width to the default.

## Nav buttons and the address row

- Back / Forward / Up are three small buttons chrome creates at
  the left of the address row (folder-arrow glyphs from the
  toolbar's image list; tooltips = menu label + chord from
  `ACCELS`, per spec-menus.md). Clicks call the one dispatch:
  `commands::dispatch(hwnd, state, CommandId::Back | Forward |
  Up)` — no navigation logic lives in chrome.
- Enable state is refreshed after every navigation and tab switch
  from the same history queries the menus use on
  `WM_INITMENUPOPUP` (Back/Forward disabled when their stack is
  empty, Up disabled at a root). Never track a private copy.
- The address bar in this row is created through
  `addressbar::AddressBar::new` — the ComboBoxEx with its folder
  icon (spec-addressbar.md) — never a bare edit control. If the
  running build shows plain text, the wiring, not the module, is
  what this spec fixes.

## Settings additions (keys for spec-settings.md's store)

`show_tree: bool = true` · `tree_width: u32 = 260` ·
`show_bookmarks_bar: bool = true` · `show_drives_bar: bool = true`.
Tree visibility toggles via `ToggleTreePane` (check item reflects
`show_tree`); bar visibility toggles are owned by their specs but
read these keys. All four persist across restarts.

## Non-goals

Contents of any hosted bar (bookmarks/drives specs), status-bar
content (spec-statusbar-full.md), tab internals, second-window
differences — multiwindow windows reuse this chrome unchanged.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- Layout never panics on a zero-size or minimised window: a
  degenerate client rect yields degenerate (empty) child rects.
- No `MoveWindow`/`SetWindowPos` on a hosted control outside
  `layout_window` and the modules' own `layout` methods.

## Pass criteria

- At launch the window shows, top to bottom: menu bar, toolbar,
  address row (nav buttons + address bar **with its folder
  icon**), bookmarks bar, drives bar, tree pane left of the
  list, status strip — matching the upstream arrangement.
- Hiding the folder pane reclaims its full width for the list in
  the same click; showing it restores the persisted width.
  Dragging the splitter resizes tree/list live and survives a
  restart at the dropped width; neither side can vanish.
- Resizing/maximising keeps every row intact and unstretched;
  Back/Forward enable state follows navigation.
- Report lists the changed files with SHA-256 hashes, as usual.
