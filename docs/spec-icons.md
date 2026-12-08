# Spec: icons — shell icon, overlay and system image-list supply

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Everything the UI needs to show correct shell icons: per-item icon
indices, overlay indices (shared / shortcut / cloud-state overlays),
and handles to the system image lists at all sizes the list view uses.
Split out of the `shell` module (spec-m1-shell.md) because the lifetime
rules here are the easiest in the whole app to get catastrophically
wrong (see Invariants).

The `shell` module already fills `ShellItem::icon_index` via
SHGetFileInfo. This module is the full supply layer the UI binds to;
`shell` may call into it, but do not change the `ShellItem` struct or
`list_folder` signature from spec-m1-shell.md.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/shell/icons.rs` — everything below
- `src/shell/mod.rs` — add `pub mod icons;` (keep all existing lines)

Dependencies: std + `windows` crate 0.58. Expected feature additions:
`Win32_UI_Controls`, `Win32_UI_Shell` (already present),
`Win32_Graphics_Gdi` (already present). No other crates.

## Public API

```rust
/// Icon + overlay for one path, from the small system image list.
/// overlay_index is -1 when the item has no overlay.
pub struct IconInfo {
    pub icon_index: i32,
    pub overlay_index: i32,
}

/// Never fails hard: on any shell error returns the generic
/// file/folder indices (see Fallbacks).
pub fn icon_for(path: &Path, is_folder: bool) -> IconInfo;

/// HIMAGELIST for a shell size class. The returned handle is OWNED BY
/// THE SHELL — see Invariants. `large` selects SHIL_LARGE vs
/// SHIL_SMALL; `jumbo` selects SHIL_JUMBO (256px, thumbnail fallback)
/// and takes precedence over `large`.
pub fn system_image_list(large: bool, jumbo: bool)
    -> windows::core::Result<isize /* HIMAGELIST as raw handle */>;

/// Pixel size of one image in the given list (ImageList_GetIconSize).
pub fn image_size(large: bool, jumbo: bool) -> (i32, i32);
```

## Invariants (the reason this spec is Neon)

1. **Never destroy a system image list.** `ImageList_Destroy` on a
   handle returned by `SHGetImageList` corrupts icons for the whole
   Windows session. No RAII wrapper that destroys on drop; return the
   raw handle and document the borrow at every call site.
2. **Never cache HIMAGELIST handles across a DPI or theme change.**
   Provide `system_image_list` as a cheap call-through (the shell
   itself caches); do not store the handle in a static.
3. SHGetFileInfo flags for `icon_for` must include
   `SHGFI_SYSICONINDEX | SHGFI_OVERLAYINDEX` so both indices come
   from the same call and the same list.
4. All calls run on a thread holding a `ComGuard` (spec-m1-shell.md);
   assert nothing, but document the requirement on each public fn.

## Implementation requirements

- `icon_for`: SHGetFileInfoW with the flags above. Extract
  `iIcon` (low word) and overlay index from the high byte of the
  returned info as documented for SHGFI_OVERLAYINDEX
  (`(info.iIcon >> 24) & 0xFF`, 0 means no overlay → store -1).
- Fallbacks: if SHGetFileInfo fails or the path does not exist,
  return the index obtained once (lazily, via OnceLock) for a generic
  existing folder (e.g. the Windows directory) or a generic file
  (any path with a `.txt`-less unknown extension under the temp dir —
  choose the approach that needs no file creation: a path string is
  enough for SHGetFileInfo with SHGFI_USEFILEATTRIBUTES; use
  FILE_ATTRIBUTE_DIRECTORY / FILE_ATTRIBUTE_NORMAL accordingly).
  Generic indices must come from a real SHGetFileInfo call with
  SHGFI_USEFILEATTRIBUTES, never hard-coded numbers.
- `system_image_list`: SHGetImageList with SHIL_LARGE (0), SHIL_SMALL
  (1) or SHIL_JUMBO (4) — these are the SDK values (SHIL_LARGE=0,
  SHIL_SMALL=1; an earlier draft of this spec had them swapped, the
  implementation correctly used the SDK values). Return the handle
  as `isize`. On failure
  propagate the error (the UI can fall back to icons-only mode).
- `image_size`: ImageList_GetIconSize on the corresponding list;
  on failure return the documented defaults (16 / 32 / 256).
- Wide-string conversion for paths: no lossy conversion of non-UTF8
  paths beyond what `shell` already does; reuse the same helper style
  as spec-m1-shell.md's implementation if present, else OsStr wide
  encode via `std::os::windows::ffi::OsStrExt`.

## Non-goals

- Extracting icons to HICON / bitmaps (IExtractIcon, custom icons for
  executables beyond the system index) — later spec.
- Async icon loading; indices are cheap and synchronous by design.
- Thumbnail production (spec-thumbs.md owns that).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No `unwrap()` / `expect()` on shell results in library code;
  fallbacks above instead.
- Public items get a one-line doc comment stating the lifetime /
  threading requirement where relevant.

## Pass criteria (checked at batch build)

- Compiles under the batch build with no new warnings.
- Manual device check later: Explorer++R shows the same overlay
  (e.g. OneDrive cloud badges, shortcut arrows) as Explorer on the
  same folder, and system icons survive the app closing and
  reopening (invariant 1).
