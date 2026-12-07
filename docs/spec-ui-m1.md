# Spec: ui — main window, tabs, folder view (M1)

Implementer: Claude Sonnet seat (available until 2026-12-10).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The visible M1 milestone: a window that opens a folder, lists it via the
`shell` module, shows shell icons, navigates, and displays thumbnails
via the `thumbs` module. Explorer++-class layout, deliberately minimal.

## Deliverables

- `src/ui/mod.rs` — `pub fn run() -> windows::core::Result<()>` entry
- `src/ui/window.rs` — main window (Win32, `windows` crate), message loop
- `src/ui/tabs.rs` — tab control: one folder per tab
- `src/ui/listview.rs` — list view hosting (report + large-icon modes)
- `src/main.rs` — replace the stub: init COM (shell::com::ComGuard on the
  UI thread), call `ui::run()`. Keep it under 20 lines.

Dependencies: std + `windows` crate (add features as needed:
`Win32_UI_Controls`, `Win32_Graphics_Gdi`, `Win32_System_LibraryLoader`,
`Win32_UI_HiDpi`). No GUI frameworks, no external crates.

## Required behaviour

- Window: title "Explorer++R", default 1100×700, DPI-aware
  (PerMonitorV2 via manifest-free API call or `SetProcessDpiAwarenessContext`).
- Layout: tab bar (top), address bar (read-only path text in M1),
  list view filling the rest, status bar showing item count.
- Opening: start folder = user's home; double-click a folder navigates
  (same tab); double-click a file launches it (`ShellExecuteW`).
- Tabs: Ctrl+T new tab (starts at current folder), Ctrl+W close,
  middle-click tab closes. Each tab owns its current path + back/forward
  history stacks. Alt+Left / Alt+Right navigate history.
- List view: virtual mode (LVS_OWNERDATA) fed from `shell::list_folder`
  results — never block the UI thread on enumeration: enumerate on a
  worker thread, post results back (custom window message), then set
  item count. Columns in report mode: Name, Size, Type, Modified.
  Large-icon mode uses the system image list (shell icon indices).
- Thumbnails: in large-icon mode with item size ≥ 128 px, request
  thumbnails from `thumbs::ThumbService` for visible items (priority =
  viewport distance), bump the service generation on every navigation,
  swap item images as results arrive (invalidate item rect). Items
  without a thumbnail keep their shell icon.
- Keyboard: F5 refresh, Ctrl+L focus address bar (display only in M1),
  Backspace = parent folder.
- Parent navigation and refresh preserve selection where the item still
  exists (by path).

## Non-goals (M1)

Context menus, drag & drop, file operations (separate spec), tree pane,
search, settings UI, dark mode, localisation (English strings only,
behind a `strings.rs` table for later JA translation).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No panics on the UI thread from shell/thumbs errors: show the error in
  the status bar text instead.
- Window proc state in a `Box<WindowState>` stored via GWLP_USERDATA.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows; app opens, navigates C:\Windows, tabs work,
  a folder of RAF files shows thumbnails without UI stalls.
