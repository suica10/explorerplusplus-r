# Spec: addressbar — editable address bar with autocomplete and drop target

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Replace the M1 read-only address text (spec-ui-m1.md) with the full
address bar: type or paste a path, pick from shell autocomplete,
press Enter to navigate, drop items onto the bar. This module owns
the control; navigation is performed by the window / active tab.

## Deliverables

- `src/ui/addressbar.rs` — everything below
- `src/ui/mod.rs` — add `pub mod addressbar;` (keep other lines)
- `src/ui/window.rs` — swap the M1 static text for this control
  (minimal edit: creation, layout, event hookup only)

Dependencies: std + `windows` crate 0.58 (add features as needed:
`Win32_UI_Controls`, `Win32_UI_Shell`, `Win32_System_Ole`). No other
crates. Reuse the `shell` module's COM rules and
`shell::icons::icon_for` (spec-icons.md); do not reimplement them.

## Public API

```rust
/// Events the address bar reports to the main window.
pub enum AddressEvent {
    /// Enter pressed with a resolvable folder: navigate the tab.
    Navigate(PathBuf),
    /// Enter or a drop named a file: open its parent, select it.
    NavigateAndSelect(PathBuf),
}

pub struct AddressBar { /* private */ }

impl AddressBar {
    /// Create the ComboBoxEx + inner edit under `hwnd_parent`.
    /// UI thread only (the window holds a ComGuard).
    pub fn new(
        hwnd_parent: HWND,
        on_event: Box<dyn FnMut(AddressEvent)>,
    ) -> windows::core::Result<Self>;

    /// Resize/reposition inside the parent (WM_SIZE).
    pub fn layout(&mut self, rect: RECT);

    /// Show `path` as the current location (after every navigation,
    /// whatever its source); cancels any edit, clears error state.
    pub fn set_path(&mut self, path: &Path);

    /// Focus the edit control, select all text (Ctrl+L routes here).
    pub fn focus_edit(&mut self);

    /// Forward WM_COMMAND / WM_NOTIFY for this control; true = consumed.
    pub fn handle_message(&mut self, msg: u32, wparam: WPARAM, lparam: LPARAM) -> bool;
}
```

## Implementation requirements

- Control: ComboBoxEx (`WC_COMBOBOXEX`), CBS_DROPDOWN style, its
  inner edit control as the typing surface. The combo's item list
  holds only the current path in v1 (no history dropdown yet).
- Autocomplete: attach `IAutoComplete` to the inner edit HWND,
  source = the shell autocomplete object (CLSID_ACListISF via
  `CoCreateInstance`), options `ACO_AUTOSUGGEST |
  ACO_UPDOWNKEYDROPSLIST`. Filesystem paths only. The COM objects
  live in RAII fields of AddressBar, released on the UI thread.
- Enter: resolve the typed text — trim whitespace and surrounding
  quotes, expand a leading `~` to the user profile, resolve relative
  paths against the current folder. Existing folder →
  `AddressEvent::Navigate`. Existing file → `NavigateAndSelect`.
  Anything else → the error state below, typed text left selected.
- Esc: restore the edit text to the current path (last `set_path`
  value), clear the error state, and return focus to the list view.
  On focus loss with uncommitted edits the same restore happens
  (Explorer behaviour); on focus gain, select all text.
- Error state, never a modal dialog: tint the edit background
  (answer WM_CTLCOLOREDIT for this control with a light-red brush)
  and write `Path not found: <text>` to the status bar via the ui
  module's existing status path. Clears on edit, Esc, navigation.
- Drop target: register the bar as an `IDropTarget` through the
  shared helpers in spec-dnd.md (`fileops::dnd::register_drop_target`
  with this bar's own callback); if they are not yet present,
  implement a minimal IDropTarget here and note it for later
  deduplication. Drop behaviour (**corrected 2026-12-09** — an
  earlier draft of this section said drops navigate; that was wrong):
  - The bar represents the **current folder**; dropping files/folders
    onto it is a drop **onto that folder**, with Explorer breadcrumb
    semantics: the drop is routed through the `fileops::dnd`
    copy/move path (modifier keys choose copy/move/link as in
    spec-dnd.md). **No navigation ever happens on a drop** — the
    view does not change folders.
  - dropped text (CF_UNICODETEXT) → replace the edit text with it,
    focus the edit, select all; no navigation until Enter;
  - other formats (bitmaps, unknown) are refused with
    DROPEFFECT_NONE. DragOver reports the effect the dnd path
    computes (copy/move/link), never a bare DROPEFFECT_LINK.
  (Typed/Enter navigation and `NavigateAndSelect` for a file path
  entered as text are unaffected — they are not drops.)
- Icon: the ComboBoxEx item image is the current folder's icon
  (`shell::icons::icon_for`), updated in `set_path`.

## Non-goals

Breadcrumb mode, history dropdown / back-forward menus, search-box
integration, `shell:` parsing names and other non-filesystem
namespaces, per-tab address bars (per-window, follows the tab).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- COM objects created here are released on the UI thread only;
  document the apartment assumption on `AddressBar::new`.
- No panics from malformed typed or dropped input: unresolvable
  input is the error state, never a crash.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Typing a path with autocomplete + Enter navigates;
  Esc restores; a bad path tints the bar and writes the status text with
  no dialog; folder/file/text drops behave as specified; Ctrl+L selects.
