# Spec: tabsx — advanced tab behaviour on top of ui M1

Implementer: Claude Sonnet seat (available until 2026-12-10). Recommended tier: Hydrogen
(light/mechanical). **Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The tab behaviours that make Explorer++R feel like Explorer++ rather than a tab demo, layered on
the M1 tabs (spec-ui-m1.md): per-tab close buttons, tab duplication, locked tabs, custom tab
names, and a tab search dialog. State lives in the session module's data types (spec-
session.md): `TabState { path, custom_name, locked, back, forward }` — this module reads and
writes those fields; it does not define parallel copies.

## Deliverables

- `src/ui/tabsx.rs` — everything below
- `src/ui/mod.rs` — add `pub mod tabsx;` (keep other modules' lines)
- `src/ui/tabs.rs` — patch points (listed at the end; keep changes there minimal and mechanical
  — behaviour lives in tabsx.rs)

Dependencies: std + `windows` crate 0.58 (features as needed: `Win32_UI_Controls`,
`Win32_Graphics_Gdi`, `Win32_UI_WindowsAndMessaging`). No GUI frameworks, no other crates.

## Public API

```rust
/// Duplicate the tab at `index`: insert a full copy — path,
/// custom_name, locked flag, and both history stacks — immediately to
/// its right, activate the copy, return its index. The copy's stacks
/// are deep clones; later navigation in either tab must not affect
/// the other.
pub fn duplicate_tab(/* tab set owned by window state */) -> usize;

/// The single gate every navigation request passes through.
pub enum NavigateDecision {
    Here,                // navigate the current tab
    NewTab(PathBuf),     // locked: open target in a new tab
}
pub fn gate_navigation(tab: &TabState, target: &Path) -> NavigateDecision;

/// Show the rename-tab dialog for `index` (modal). Empty input clears
/// custom_name (back to the folder's display name).
pub fn rename_tab_dialog(hwnd: HWND, index: usize);

/// Show the tab search dialog (modal). Enter activates the chosen tab
/// and closes; Esc just closes.
pub fn show_tab_search(hwnd: HWND);
```

(Tab-set parameter types follow the WindowState / tabs.rs types from spec-ui-m1.md; where a
signature above is schematic, keep the semantics and adapt the types, noting it in a comment.)

## Required behaviour

- Close buttons: each tab shows a close glyph on its right side (upstream behaviour added in
  1b1fe33). Implement via custom draw of the tab control (owner-draw or NM_CUSTOMDRAW —
  whichever needs less code with the M1 control; note the choice). The hit box is a square sized
  from the tab height, scaled by the window's DPI (16 px at 96 DPI plus padding), with a hover
  state. Clicking it closes that tab WITHOUT activating it first (matters for inactive tabs).
  Middle-click close from M1 keeps working; the last tab still cannot be closed.
- Duplication: via Ctrl+K and the tab context menu ("Duplicate"). Semantics are exactly
  `duplicate_tab` above, history stacks included — a duplicated tab restored from a saved
  session is indistinguishable from the original (session capture already serialises TabState).
- Locked tabs: a locked tab never navigates away from its folder. Every navigation source —
  folder double-click, address-bar entry, history Back/Forward, parent navigation — goes through
  `gate_navigation`: if the tab is locked and target != current path, open the target in a NEW
  tab instead (usual new-tab activation rules apply). Backspace on a locked tab opens the parent
  in a new tab; it does NOT navigate the locked tab (upstream #265). Launching a file
  (ShellExecute) is not navigation and is always allowed; F5 refresh is allowed. Lock toggles
  from the tab context menu ("Lock Tab") and shows a lock marker before the label text.
- Custom names: tab label = custom_name when set, else the folder display name (the `shell`
  SIGDN_NORMALDISPLAY resolution). Rename via the tab context menu ("Rename Tab…") and
  `rename_tab_dialog`: a small modal dialog with one edit control, prefilled with the current
  custom name (or the display name); OK with empty text clears the custom name. Changes show
  immediately and flow into the next session capture unchanged (AppStateView carries TabState).
- Tab search dialog (upstream 67a6cb1 behaviour): modal dialog with a filter edit on top and a
  list below listing ALL tabs in tab order. Each row shows the folder's shell icon (ShellItem
  icon_index into the system image list), the tab label (custom name if set, else display name)
  and the full path as a second column. Typing narrows the list live (case-insensitive substring
  match on label OR path). Up/Down move the selection, Enter activates that tab and closes,
  double-click does the same, Esc closes without switching. The currently active tab starts
  selected; a filter matching nothing makes Enter a no-op.

## Patch points in src/ui/tabs.rs

1. Label resolution: one function `tab_label(&TabState) -> String` used by tab creation, refresh
   and the search dialog.
2. Tab creation: factor out `insert_tab(state: TabState, at: usize)` so duplication reuses it
   instead of duplicating creation code.
3. Navigation: route the existing navigate calls through `tabsx::gate_navigation` (call sites
   listed in a comment at the top of tabsx.rs).
4. Drawing / hit-testing: forward the tab control's custom-draw and left-button messages to
   tabsx handlers for the close box.

## Non-goals

- Dragging tabs to reorder or between windows (later spec). Tab groups / colours; pinned tabs
  (lock is not pin). Searching across multiple windows (the dialog is per-window).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No panics on the UI thread: dialog or draw errors degrade to the M1 behaviour (a tab without a
  close box still closes via Ctrl+W).
- `gate_navigation` is a pure function of (tab, target), unit-testable without Windows types
  beyond Path/PathBuf.

## Tests (code only)

- `gate_navigation`: locked + different target → NewTab; locked + same target → Here; unlocked →
  Here; the locked Backspace case. Duplicating a TabState clones the stacks (mutating the copy's
  back stack leaves the original's untouched).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Close boxes close inactive tabs without switching; a duplicated tab
  has working independent Back history; a locked tab spawns new tabs for double-click and
  Backspace; a renamed tab keeps its name across restart (session restore); tab search filters
  and jumps correctly with 10+ tabs open.
