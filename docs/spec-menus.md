# Spec: menus — menu bar, toolbar, accelerators, command routing (ui)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The command surface of Explorer++R: one menu bar, one toolbar, one accelerator
table, one dispatch entry point — a command behaves identically however it is
invoked. The commands are the ones existing modules make possible (fileops,
clipboard, rename, tabs, history, refresh), plus view modes (spec-view.md)
and Options / About stubs.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/commands.rs` — `CommandId`, the accelerator table, dispatch
- `src/ui/menus.rs` — menu bar construction, toolbar construction
- `src/ui/mod.rs` — add `pub mod commands;` and `pub mod menus;`
  (keep other modules' lines)

Dependencies: std + `windows` crate 0.58 (`Win32_UI_Controls`, `Win32_UI_WindowsAndMessaging` as needed). No other crates.

## The single source of truth (commands.rs)

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum CommandId {
    // File
    NewTab, NewWindow, CloseTab, CloseWindow, Exit,
    // Edit (fileops-backed)
    Copy, Cut, Paste, Delete, Rename, SelectAll, InvertSelection,
    CopyPath, Properties,
    // View
    ViewDetails, ViewList, ViewIcons, ViewThumbnails,
    ToggleHiddenFiles, ToggleExtensions, Refresh,
    // Go
    Back, Forward, Up, Home,
    // Tools / Help
    Options, About,
}

/// One row per chord. Menus render label + chord text from this
/// table, the toolbar takes tooltips from it, and the window proc
/// translates keys through it. No chord is hard-coded anywhere else.
pub struct Accel { pub ctrl: bool, pub alt: bool, pub shift: bool,
                   pub vk: u16 /* VIRTUAL_KEY */, pub cmd: CommandId }
pub static ACCELS: &[Accel] = &[ /* rows below */ ];

/// The one routing entry point. WM_COMMAND (menu + toolbar) and the
/// accelerator translation both end here. Returns true if handled.
pub fn dispatch(hwnd: HWND, state: &mut WindowState, cmd: CommandId) -> bool;
```

`WindowState` is the ui M1 window state (spec-ui-m1.md); dispatch
calls the owning module per command (tabs, listview, fileops, view),
never reimplementing its logic. Commands whose confirmation or
dialog the shell provides (Properties, Delete) delegate to fileops.

## Accelerator rows (must include all of these)

Ctrl+T NewTab · Ctrl+W CloseTab · Ctrl+N NewWindow · F2 Rename ·
F5 Refresh · Ctrl+L address-bar focus (add `FocusAddressBar` to the
enum; the behaviour itself stays ui M1's) · Backspace Up ·
Alt+Left Back · Alt+Right Forward · Alt+Up Up · Ctrl+A SelectAll ·
Ctrl+C / Ctrl+X / Ctrl+V Copy / Cut / Paste · Delete Delete ·
Shift+Delete permanent delete (add `DeletePermanently`). Shift is
otherwise reserved for open-in-new-window modifiers (spec-multiwindow).

## Menu bar (menus.rs)

- File: New Tab, New Window, Close Tab, —, Exit.
- Edit: Cut, Copy, Paste, —, Delete, Rename, —, Select All,
  Invert Selection, —, Copy Path, Properties.
- View: the four view modes as a radio group (active checked), —,
  Show Hidden Files / Show File Extensions as check items
  reflecting `settings`, —, Refresh.
- Go: Back, Forward, Up, Home (static only; dynamic history items
  are a non-goal). Tools: Options; Help: About — both placeholders:
  a status-bar note "not yet implemented", no dialog.
- Build the menu from data: a static table of (menu, label, CommandId
  or separator) rows, so labels and commands cannot drift apart.
  Chord text in labels comes from `ACCELS`, not literals.
- Enable/disable on WM_INITMENUPOPUP: Paste needs clipboard data,
  Back/Forward need history, file commands need a selection, Close
  Tab is disabled when only one tab remains (the tabs module owns
  that rule; query it, do not duplicate it).

## Toolbar (menus.rs)

- One toolbar under the menu bar: Back, Forward, Up, Refresh, —,
  New Tab, —, Copy, Paste, Delete; icon + tooltip per button, the
  tooltip being the menu label plus chord text from `ACCELS`.
- Overflow: buttons that do not fit go behind the chevron — use the
  control's native overflow (the NM_TOOLBAR chevron notification and
  its built-in menu), never a hand-rolled popup. Parity target:
  upstream commit 111ee46 (overflow menu lists the hidden commands).
- Toolbar buttons send the same command ids as the menus; there is
  no toolbar-specific handling anywhere.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- dispatch never panics: an unimplemented command is a status-bar
  note; module errors surface per spec-ui-m1.md.
- No chord or label literals outside the two tables (EN only).

## Tests (code only)

Table-driven unit tests: no duplicate chords in `ACCELS`; every menu
row's CommandId exists in the enum; every chord maps to a command
the dispatch match covers.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Menu item, toolbar button and chord all
  perform the same action; narrowing the window puts hidden buttons
  behind a working chevron; F2 / F5 / Ctrl+T / Ctrl+W / Alt+arrows
  behave exactly as in spec-ui-m1.md.
