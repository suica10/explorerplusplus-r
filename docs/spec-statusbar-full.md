# Spec: statusbar-full — status bar parts + info strip (gap G6)

Implementer: Ember 1.1 (implementation) / Claude seat or successor audit seat (audit).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Close gap G6 (docs/gap-list-2026-12-10.md). The M1 status bar shows
only "91 items". Upstream Explorer++ shows three parts — item count,
selected total size, drive free space — plus an info strip above the
bar with the current folder's (or single selection's) icon, name and
type. This spec owns the content and update logic; the strip's window
is hosted by spec-window-chrome.md, this module fills it.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/status.rs` — everything below (new module)
- `src/ui/mod.rs` — add `pub mod status;` (keep all existing lines)
- `src/ui/window.rs` — create the status module at startup, forward
  the events listed under Update triggers to it (no logic of its own)

Dependencies: std + `windows` crate 0.58. Expected feature additions:
`Win32_UI_Controls` (already present), `Win32_Storage_FileSystem`
(GetDiskFreeSpaceExW). No other crates.

## Layout

Standard status bar control (`msctls_statusbar32`, created by
spec-window-chrome's layout or here if not yet present — check
window.rs; exactly one creation site, never two bars):

- Part 0 (left, spring): item count — `"{n} items"` (strings table).
- Part 1 (middle, fixed ~200px, right-aligned): total size of the
  selected items. Upstream behaviour, fixed here: **shown only when
  a selection exists**; with no selection the part is empty (no
  folder-total computation — folder sizes stay parked, G10).
  Folders inside a selection contribute 0 (no recursive sizing).
- Part 2 (right, fixed ~220px): free space of the drive holding the
  current folder — `"{free} free of {total}"` formatted sizes.
- The size grip stays: the bar keeps `SBARS_SIZEGRIP` and part 2
  must not overlap the grip (reserve its width).

Info strip (hosted by spec-window-chrome, content owned here):
a static row above the status bar showing icon + display name +
type name of **the single selected item**, or of **the current
folder itself** when zero or 2+ items are selected. Icon from
`shell::icons::icon_for` (small list); name and type from the
`ShellItem` fields (`name`, `type_name` — the latter filled by the
ShellItem extension; current folder's ShellItem is obtained via the
shell layer for the folder's own path).

## Public API

```rust
pub struct StatusBar { /* owns the HWND + cached state */ }

impl StatusBar {
    pub fn new(parent: HWND) -> StatusBar;
    /// Full refresh after navigation: count, selection, free space,
    /// info strip target = the new folder.
    pub fn on_navigated(&mut self, folder: &Path, items: &[ShellItem]);
    /// Selection changed in the list view: recompute part 1 + strip.
    pub fn on_selection_changed(&mut self, items: &[ShellItem],
                                 selected: &[usize]);
    /// Watcher event touched the current folder: recount only
    /// (items may have changed count; selection sizes are stale
    /// until the next LVN_ITEMCHANGED, which re-enumeration raises).
    pub fn on_folder_changed(&mut self, items: &[ShellItem]);
    /// Timer tick (free-space timer only, see below).
    pub fn on_timer(&mut self);
    pub fn resize(&mut self); // WM_SIZE: re-lay the parts
}
```

## Implementation requirements

- **One size formatter.** `crate::ui::listview::format_size` is the
  single formatter used by the list view's Size column; this module
  calls it for parts 1 and 2. If it is currently a private helper in
  listview.rs, widen it to `pub(crate)` — do not write a second
  formatter, and do not change its output format from this spec.
- **Update triggers are event-driven only** — no polling loop, no
  per-frame work: navigation (on_navigated), list view
  `LVN_ITEMCHANGED` forwarded by window.rs (on_selection_changed),
  watcher events for the current folder (on_folder_changed), drive
  change is covered by navigation, plus the free-space timer below.
- **Free space**: `GetDiskFreeSpaceExW` on the current folder's
  path (the API resolves the containing volume itself; do not parse
  drive letters, UNC paths must work). On failure (network drive
  gone) part 2 shows an empty string, never an error.
- **Free-space timer**: interval 30 s, timer id **0xE551**, defined
  as a named constant in status.rs. The session save timer is
  0xE550 (spec-session discipline: ids live in one value space and
  must never collide) — 0xE551 is chosen as its neighbour; window.rs
  routes WM_TIMER by id, status.rs only ever sees its own. Kill the
  timer on window destroy.
- Selection totals sum `ShellItem::size` for selected files only;
  recompute from the passed slice on each event (selections are
  small; no incremental bookkeeping).
- All text goes through the `strings.rs` table (EN + JA ids added
  here for: items count, free-of phrasing) — no literal UI strings.
- Errors never panic and never pop dialogs: a failed refresh leaves
  the previous part text in place.

## Non-goals

- Folder-size computation (parked, G10) and per-folder totals.
- Progress display during file operations (fileops owns its UI).
- Hosting/layout of the strip window itself (spec-window-chrome).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap()` / `expect()` on Win32 or shell results in this
  module; fall back to leaving the previous text.

## Pass criteria (checked at batch build + device check)

- Compiles under the batch build with no new warnings.
- Device check: selecting files updates part 1 to their summed size
  in the same format as the Size column; clearing the selection
  empties part 1; part 2 matches Explorer's free-space figure for
  the same drive; the strip shows the folder's own icon/name/type
  on navigation and the item's after a single click; the size grip
  still drags to resize the window; no visible flicker of the bar
  while the watcher fires on an unrelated folder.
