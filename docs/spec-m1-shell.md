# Spec: shell — folder enumeration via the Windows Shell API (M1 core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The non-UI core of Explorer++R's folder view: given a folder, produce the
item list the UI will render. No windows, no rendering in this module.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/shell/mod.rs` — public API below
- `src/shell/com.rs` — COM initialisation guard
- `src/lib.rs` — add `pub mod shell;` (rawthumb also adds its module;
  keep both lines, do not remove other modules)

Allowed dependency changes: extend the `windows` crate features in
Cargo.toml as needed (expected additions: `Win32_Storage_FileSystem`,
`Win32_System_Ole`, `Win32_UI_Shell_PropertiesSystem`). Do not add other
crates. Target `windows` crate version already in Cargo.toml (0.58).

## Public API

```rust
pub struct ShellItem {
    /// Display name (SIGDN_NORMALDISPLAY).
    pub name: String,
    /// Absolute filesystem path when the item has one (SFGAO_FILESYSTEM).
    pub fs_path: Option<PathBuf>,
    pub is_folder: bool,
    /// File size in bytes (files only).
    pub size: Option<u64>,
    /// Last-modified time as Unix epoch seconds (files/folders on disk).
    pub modified_unix: Option<i64>,
    /// System image-list icon index (SHGetFileInfo), -1 if unknown.
    pub icon_index: i32,
}

pub enum SortKey { Name, Size, Modified }
pub enum Include { Files, Folders, Hidden, System }  // bitflag-style set

/// RAII COM apartment guard (see com.rs).
pub struct ComGuard { /* private */ }
impl ComGuard { pub fn new() -> windows::core::Result<Self>; }

/// Enumerate one folder (non-recursive).
/// - `folder`: a filesystem path (v1 scope: filesystem folders only).
/// - hidden/system items excluded unless requested via `include`.
/// - Result order: folders first, then by `sort` (name = case-insensitive
///   natural sort, e.g. img2 before img10).
pub fn list_folder(
    folder: &Path,
    include: &[Include],
    sort: SortKey,
) -> windows::core::Result<Vec<ShellItem>>;
```

## Implementation requirements

- Resolve the folder with `SHCreateItemFromParsingName` → `IShellItem`,
  `BindToHandler(BHID_SFObject)` → `IShellFolder`, `EnumObjects` with
  `SHCONTF_FOLDERS | SHCONTF_NONFOLDERS` (+ `SHCONTF_INCLUDEHIDDEN` only
  when Hidden requested; filter system items via `SFGAO_SYSTEM` when
  System not requested).
- Per child item: display name via `IShellItem::GetDisplayName` or
  `IShellFolder::GetDisplayNameOf`; attributes via `GetAttributesOf`
  (`SFGAO_FOLDER`, `SFGAO_FILESYSTEM`, `SFGAO_HIDDEN`, `SFGAO_SYSTEM`).
- Size/modified: prefer `std::fs::metadata` when `fs_path` exists (fast,
  simple); otherwise leave None (virtual items are out of v1 scope but
  must not error the whole listing).
- Icon index: `SHGetFileInfoW` with `SHGFI_SYSICONINDEX` using the
  item's path when available; virtual items get -1 in v1.
- Natural sort implemented by hand (split digit runs, compare
  numerically), unit-testable without Windows APIs — put it in
  `src/shell/sort.rs` with pure-Rust unit tests (code only).
- COM: `CoInitializeEx` with `COINIT_APARTMENTTHREADED` in `ComGuard`,
  `CoUninitialize` on Drop. `list_folder` assumes the caller holds a
  guard (document this on the function).
- Error handling: propagate `windows::core::Error`; a single bad child
  item must not fail the whole enumeration — skip it.
- No `unsafe` outside the FFI calls themselves; every `unsafe` block gets
  a one-line `// SAFETY:` comment.

## Out of scope

Windows/UI, PIDL-based virtual folders (Desktop, This PC root),
context menus, file operations, change notifications, thumbnails
(separate module), icons rendering (index only).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate.
- Listing `C:\Windows` returns the same item set as Explorer++ (names,
  folder flags) and completes without errors on a folder containing
  junctions, zero-byte files and very long names.

## Clarification (2026-12-07, confirmed interpretation)

`Include` is a **category selection** set: the caller names the categories
to include (Files / Folders / Hidden / System). If the caller specifies
neither (empty set), **all categories are included**. This reading was
raised as a question by the implementer during the first implementation
and is confirmed correct by the spec side; the original text was
ambiguous on this point.
