# Spec: drives-bar — drive-letter bar under the address bar (ui)

Implementer: Ember 1.1 (implementation) / Claude seat or successor audit seat (audit).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test / any compiler. All code is built later in one batch by Muse.**

## Purpose

Upstream Explorer++ shows a row of drive buttons (C D W X Y Z …) under the address bar; one click jumps the current tab to that drive's root. Explorer++R has no such row anywhere — gap G5 of docs/gap-list-2026-12-10.md. This spec owns the bar's **content and behaviour**; placement and visibility in the main window layout belong to spec-window-chrome.md, which hosts this module.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/drives_bar.rs` — the bar control and all logic below
- `src/ui/mod.rs` — add `pub mod drives_bar;`

Dependencies: std + `windows` crate 0.58 (`Win32_UI_Controls`, `Win32_Storage_FileSystem` as needed). No other crates.

## Public API

```rust
pub struct DrivesBar { /* hwnd + current snapshot */ }

impl DrivesBar {
    /// Create the bar as a child of `parent`. Chrome calls this once and
    /// positions it; the bar fills the width it is given. `on_navigate`
    /// is invoked with a drive root when a button is clicked (hook below).
    pub fn create(parent: HWND, on_navigate: Box<dyn Fn(&Path)>)
        -> windows::core::Result<DrivesBar>;
    pub fn hwnd(&self) -> HWND;
    /// Height the bar wants at the current DPI/font; chrome's layout uses
    /// this. Recomputed when the drive set changes.
    pub fn preferred_height(&self) -> i32;
    /// Rebuild the button set from the live logical drives. No-op (no
    /// rebuild, no repaint) if the set is unchanged.
    pub fn refresh(&mut self);
    /// Mark the button of the drive containing `folder` as pressed and
    /// unpress the rest. Called on every navigation of the active tab
    /// (navigation hook, below).
    pub fn set_current_folder(&mut self, folder: &Path);
    /// WM_DEVICECHANGE entry point (device-change hook, below).
    pub fn on_device_change(&mut self);
}
```

## The control

- A common-controls **Toolbar** (`ToolbarWindow32`, flat style). One button per drive: the drive's **real shell icon** via `shell::icons::icon_for(root, true)` (small list) with the drive letter as the button text (`C:`, `D:`, …), matching upstream's compact row.
- Icons are indices into the shell's system image list, which the icons module owns — per its invariants this module never destroys that list and never substitutes a generic icon when the shell provides a real one (network and removable drives included).
- Button ids are control-local: `BASE_ID + index` into the bar's current drive snapshot. They are **not** `CommandId`s and never enter `commands::dispatch` — this bar is not part of the menu command surface (spec-menus.md's single routing entry governs menus, the main toolbar and accelerators, not this control).
- The bar is a single row and never wraps: buttons size to icon + letter text at the current DPI, and if the window is too narrow for the full set the trailing buttons simply clip (chrome owns overflow policy, if any). `preferred_height()` is the single-row height including the toolbar's padding, so chrome can lay the row out without knowing toolbar internals.

## Drive set

- Enumerate with `GetLogicalDriveStringsW`; classify each root with `GetDriveTypeW`. **All types are included** — fixed, removable, network, CD-ROM, RAM disk. No readiness filtering: an empty CD drive still gets a button.
- The snapshot is the list of root paths (`C:\`, `D:\`, …) in enumeration (letter) order; `refresh()` compares snapshots and rebuilds only on a difference.
- **No polling.** The set changes only via `refresh()` at creation and via the `WM_DEVICECHANGE` hook below.

## Behaviour

- **Click** a button → the bar invokes `on_navigate(root)`. The window code behind that callback navigates the **active tab** through the same navigation entry point the address bar's Enter uses (ui M1 navigation; back/forward history updated by that path, exactly as a typed navigation). The click arrives as the toolbar's `WM_COMMAND` to the parent window proc, which maps button id → snapshot root; the bar itself holds no `WindowState`. If the drive is not ready, the navigation path's existing error reporting applies — the bar adds no error UI of its own.
- **Pressed state**: the button whose root prefixes the current folder path (case-insensitive; drive roots are mutually non-prefixing, so at most one matches) gets the checked/pressed toolbar state, all others cleared. A path on no listed drive (virtual folder) clears all.
- The bar remembers the last folder passed to `set_current_folder`; after any rebuild (device change) it re-derives the pressed state from that folder, so a rebuild never loses or invents the highlight.
- **Tooltip** per button, via the toolbar's tooltip control: `"<label> (<letter>:) — <free> free of <total>"` when the volume answers `GetVolumeInformationW` (label; empty label → the type-based display name the shell uses) and `GetDiskFreeSpaceExW` (sizes: one decimal, binary units, as the status bar formats them). When either call fails (no media, disconnected network drive) the tooltip degrades to `"<letter>: — not ready"`. Tooltips are computed on demand (`TTN_GETDISPINFO`), never at enumeration time, so a dead network drive cannot stall the bar.

## Hooks (the only two, both documented here)

1. **Navigation hook**: after the active tab's folder changes, the window calls `drives_bar.set_current_folder(current_path)`. spec-window-chrome.md wires this call; this module does not reach into tab state itself.
2. **Device-change hook**: the top-level window proc forwards `WM_DEVICECHANGE` with `DBT_DEVICEARRIVAL` or `DBT_DEVICEREMOVECOMPLETE` to `drives_bar.on_device_change()`, which is `refresh()` under the snapshot-diff rule. Other device-change codes are ignored. This is the single documented route; no subclassing, no separate message window, no timer.

## Non-goals

- Layout/visibility of the row in the main window (spec-window-chrome.md), free-space display in the status bar (spec-statusbar-full.md), eject/format/drive context menus, hiding drives by policy or by empty state.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- The bar owns its toolbar HWND only; the system image list stays the icons module's property.
- No drive roots are hard-coded; everything comes from the enumeration.
- Enumeration and volume-query failures never propagate as errors to the window: worst case the bar shows the last good snapshot (or the not-ready tooltip), matching the no-error-UI rule above.

## Tests (code only)

Pure-function tests: snapshot diff (same set → no rebuild, added/removed letter → rebuild), prefix match for the pressed button (incl. case difference and a virtual-folder path matching nothing), tooltip text assembly from stubbed label/size values (Win32 calls behind a thin seam).

## Pass criteria

- The bar lists exactly the logical drives with real shell icons and letters; clicking one navigates the active tab to its root and the pressed highlight follows navigation.
- Plugging in a USB drive adds its button without an app restart (via the device-change hook); removing it drops the button.
- Hovering a ready drive shows label + free space; hovering an empty optical drive shows the not-ready tooltip, and the UI never stalls on a disconnected network drive.
