# Spec: icons-perfile — per-file icon correctness (gap G8)

Implementer: Ember 1.1 (implementation) / Claude seat or successor audit seat (audit).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Close gap G8 (docs/gap-list-2026-12-10.md). Folders and common types
show the right icons, but some files — the user's example is `.zip` —
render the generic document icon in the list view, where upstream
Explorer++ (and Explorer) show the per-type / per-file icon. This is
a diagnose-and-fix spec: find the stage that drops the per-file
index and fix it there; do not paper over it downstream.

## Chosen route (and why)

Per-item icons come from **SHGetFileInfoW with SHGFI_SYSICONINDEX on
the item's real path** — no SHGFI_USEFILEATTRIBUTES for items that
exist on disk. The attributes-only query resolves by extension
through a reduced path and is the prime suspect for the generic
fallbacks; the real-path query is also what makes per-file icons
work at all (an .exe carries its own icon, which no extension-based
lookup can return). IShellFolder::GetUIObjectOf / IExtractIcon is
rejected for this pass: it yields HICONs, not system-list indices,
and would force a private image list — breaking the spec-icons.md
invariants the whole UI is built on.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/shell/mod.rs` — enumeration fills `ShellItem::icon_index`
  via the route below (the field already exists per
  spec-m1-shell.md; this spec fixes how it is filled)
- `src/shell/icons.rs` — add the enumeration-time helper (below);
  all existing functions and invariants stay untouched
- `src/ui/listview.rs` — consume the cached index only (below)

Dependencies: std + `windows` crate 0.58, features as in
spec-icons.md. No other crates.

## Diagnosis first (report which stage was at fault)

Check, in order, and state the finding in the completion report:

1. **Enumeration**: does `list_folder` query with
   SHGFI_USEFILEATTRIBUTES (or only for folders / a generic path)?
   If the stored index is already generic at this stage, the list
   view never had a chance — fix here.
2. **List binding**: is the list view's image list the same SHIL
   class the index came from? Indices are only valid within one
   system image list; mixing the small-list index with the large
   list (or vice versa) renders wrong/generic images. SHIL values
   are LARGE=0, SMALL=1, JUMBO=4 (spec-icons.md, corrected).
3. **Item data**: does the virtual list view actually read
   `ShellItem::icon_index` on LVN_GETDISPINFO, or does it substitute
   a folder/file generic by item kind? A substitution here produces
   exactly the reported symptom for a subset of types.

Fix only the stage(s) found broken; if a stage is already correct,
leave it and say so in the report.

## Implementation requirements

- Add to icons.rs:

  ```rust
  /// System-image-list index for one existing item, queried by its
  /// real path. -1 means "no index obtained" — callers fall back.
  /// Must be called on a thread holding a ComGuard, during
  /// enumeration — never from the UI thread's paint/dispinfo path.
  pub fn icon_index_for(path: &Path) -> i32;
  ```

  Real-path SHGetFileInfoW, SHGFI_SYSICONINDEX. On any failure
  return -1. No USEFILEATTRIBUTES in this function.
- Enumeration (`list_folder`) fills `icon_index` for every item via
  `icon_index_for` on the enumeration worker path (enumeration
  already runs off the UI thread — keep it that way; **no icon
  fetching on the UI thread** beyond reading the cached field).
  When the result is -1, fall back in this order: the existing
  `icons::icon_for` result (attributes-based), then the generic
  file/folder index — the item must never carry an out-of-range
  index into the list view.
- `.lnk` items: the same real-path query on the shortcut itself —
  the shell returns the target's icon for the link, and the
  shortcut overlay continues to come from `icon_for`'s
  SHGFI_OVERLAYINDEX path exactly as spec-icons.md defines.
  Do not resolve the target manually.
- List view: LVN_GETDISPINFO (and the large-icon/thumb paths) read
  `ShellItem::icon_index` as-is. Any per-kind generic substitution
  found at stage 3 is removed; the only generic shown is the one
  enumeration itself stored as the fallback.
- Invariants from spec-icons.md are untouched and restated because
  they bound this fix: **never destroy a system image list**, never
  cache HIMAGELIST handles across DPI/theme changes, overlays keep
  flowing through the existing module.

## Non-goals

- Private image lists, HICON extraction, custom icon providers.
- Async/lazy icon loading or an icon cache beyond the per-item
  field (indices are cheap; the field is the cache).
- Thumbnail behaviour (spec-thumbs.md owns it; items with a
  thumbnail keep it, this spec governs the icon underneath).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap()` / `expect()` on shell results in library code;
  the -1 fallback chain above instead.
- Do not change the `ShellItem` struct shape or the `list_folder`
  signature (spec-m1-shell.md owns both).

## Pass criteria (checked at batch build + device check)

- Compiles under the batch build with no new warnings; the report
  names the stage(s) found at fault under Diagnosis.
- Device check, same folder in Explorer++R and Explorer, identical
  icons for every row of this regression list:
  - a `.zip` file — its archive-type icon, not the generic document;
  - two different `.exe` files — each shows **its own** embedded
    icon, visibly different from the other;
  - a `.lnk` shortcut — target's icon **with** the shortcut overlay;
  - a file with an unknown extension — the generic document icon;
  - a plain folder — the folder icon;
  - a folder with a custom icon (desktop.ini) — the custom icon,
    as Explorer shows it.
- Scrolling a large folder stays smooth (no per-item shell queries
  on the UI thread — dispinfo reads the cached field only).
