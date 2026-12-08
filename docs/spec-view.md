# Spec: view — columns, sorting, grouping, view modes (ui)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The list view's presentation layer beyond M1: columns, sorting, grouping,
column widths, view modes. spec-ui-m1.md fixes the M1 subset; this module
owns everything configurable on top of it, and is what spec-menus.md calls.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/view.rs` — everything below
- `src/ui/mod.rs` — add `pub mod view;` (keep other modules' lines)

Dependencies: std + `windows` crate 0.58 (`Win32_UI_Controls`). Comparators
and group keys are pure Rust over `shell::ShellItem` (no Win32 calls),
so they unit-test headless.

## Columns

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum Column { Name, Size, TypeName, Modified, Extension, Attributes }

pub struct ColumnSet {
    pub visible: Vec<Column>,       // display order = Vec order
    pub widths: Vec<(Column, u32)>, // px, visible columns only
} // Default: visible = Name, Size, TypeName, Modified
```

- `apply_columns(hwnd, &ColumnSet)` rebuilds the report columns
  (labels: Name, Size, Type, Modified, Extension, Attributes).
  Name is always first and cannot be hidden.
- Settings delta (described here; do NOT edit spec-settings.md):
  `Settings` gains `columns_visible: Vec<String>` (ids in order) and
  `columns_widths: Vec<(String, u32)>`, via the existing repeat lines
  (`columns=<id>` / `column_width=<id>|<px>`); unknown ids skipped.
  view.rs owns the Column <-> id mapping and the conversions.
- Extension: the extension without the dot ("" for folders). Attributes:
  the DOS letters (R H S A) in that order.

## Sorting

```rust
pub struct SortState { pub column: Column, pub ascending: bool, pub folders_first: bool }
pub fn sort_items(items: &mut Vec<ShellItem>, s: &SortState);
```

- Header click toggles: same column flips direction, a new column
  starts ascending; the arrow (HDF_SORTUP / HDF_SORTDOWN) shows on
  the sorted column only. `sort_items` is the authority even where
  `shell::SortKey` covers the column (Name, Size, Modified): it
  orders any input, never relying on list_folder's returned order.
- Name uses the shell module's natural sort (img2 before img10);
  TypeName by type string, Extension by extension, Attributes by
  mask — each then by Name, so the order is total and stable.
- folders_first false = mixed by the sort key (settings parity).

## Grouping

- `pub enum GroupBy { None, TypeName, ModifiedDay }`;
  `apply_groups(hwnd, items, group_by)` installs LVGROUP headers
  (LVM_INSERTGROUP / LVM_ENABLEGROUPVIEW) and assigns every item's
  group id (LVM_SETITEM) in the pass that sets the item count.
- Group keys are pure functions of the item: TypeName = the shell type
  string (folders as "Folders", kept first); ModifiedDay = local day buckets
  (Today, Yesterday, Earlier this week, Earlier this month, Older;
  no timestamp → Older).
- Invariant (upstream #381): changing the sort while grouped keeps grouping
  consistent — a sort change re-runs `sort_items` AND `apply_groups` in one
  refresh, never one without the other; group order follows sort direction.

## Column auto-size

- `fit_column(hwnd, column)` (double-click on a header divider) and
  `fit_all_columns(hwnd)` (a View command menus exposes): LVM_SETCOLUMNWIDTH
  with LVSCW_AUTOSIZE, widths clamped to 40..=600 px; Name uses
  LVSCW_AUTOSIZE_USEHEADER when the folder is empty.
- Invariant: an empty folder (0 items) is a no-op success — never
  index into items or pass -1 indices to autosize calls (a known
  upstream crash class; guard on count, use header autosize).

## View modes

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum ViewMode { Details, List, Icons, Thumbnails }
pub fn set_view_mode(hwnd: HWND, state: &mut WindowState, mode: ViewMode);
```

- The one function menus calls. Details = report mode with
  `apply_columns`; List = LVS_LIST; Icons = LVS_ICON, small system
  image list; Thumbnails = LVS_ICON, large list + spec-ui-m1.md's
  thumbs flow (size from `settings.thumbnail_size`, min 128 px).
- Switching preserves folder, selection (by path) and scroll as far
  as the control allows; it never re-enumerates. The mode is per
  tab: set_view_mode updates the tab's stored mode.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No panics from empty folders, missing timestamps or zero columns:
  each is a defined no-op or fallback above; no Win32 types in the
  group/sort/comparator logic.

## Tests (code only)

Unit tests: sort_items per column incl. tie-breaks and folders_first on/off;
group keys for TypeName / ModifiedDay (fixed timestamps); ColumnSet <->
settings-lines round-trip, unknown id skipped.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Columns hide/reorder and survive restart;
  per-column sorting matches Explorer; grouping by type then sorting by
  size stays coherent; Fit All on an empty folder is a no-op; modes keep place.
