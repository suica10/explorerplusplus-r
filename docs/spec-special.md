# Spec: special — virtual / special folder support (shell)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Take the folder view beyond filesystem paths: the well-known shell
locations (Desktop, This PC, Recycle Bin, Control Panel, Network)
have no single filesystem path but must still open, enumerate, and
accept pastes like ordinary folders. This module resolves them to
PIDLs, enumerates via `IShellFolder`, and routes pastes through
the shell itself.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/shell/special.rs` — everything below
- `src/shell/mod.rs` — add `pub mod special;` plus the new
  `list_folder_pidl` (keep all existing lines and signatures)

Dependencies: std + `windows` crate 0.58; expected feature additions
`Win32_UI_Shell`, `Win32_System_Com`, `Win32_System_Ole` (partly
present). No other crates.

## Public API

```rust
/// The well-known locations this module can resolve in v1.
pub enum SpecialFolder { Desktop, ThisPc, RecycleBin, ControlPanel, Network }

/// Absolute PIDL for a special folder, owned by the caller
/// (freed with CoTaskMemFree via the Pidl guard below).
pub fn special_pidl(kind: SpecialFolder) -> windows::core::Result<Pidl>;

/// RAII wrapper for an absolute PIDL: frees on Drop, borrows as
/// PCIDLIST_ABSOLUTE for shell calls.
pub struct Pidl { /* private */ }
impl Pidl {
    pub fn as_ptr(&self) -> *const u8; // PCIDLIST_ABSOLUTE
    /// Desktop-absolute parsing name (see requirements).
    pub fn parsing_name(&self) -> windows::core::Result<String>;
    /// Filesystem path when the PIDL denotes one, else None.
    pub fn fs_path(&self) -> Option<PathBuf>;
}

/// Enumerate a folder given by PIDL (virtual or filesystem), with
/// the same item semantics and ordering as `list_folder`. The
/// existing path-based `list_folder` keeps its signature and is
/// re-implemented on top of this function.
pub fn list_folder_pidl(
    pidl: &Pidl,
    include: &[Include],
    sort: SortKey,
) -> windows::core::Result<Vec<ShellItem>>;

/// Paste the current clipboard's file drop into a (possibly virtual)
/// target folder. `cut` items are moved, others copied.
pub fn paste_into(hwnd: HWND, target: &Pidl, cut: bool)
    -> windows::core::Result<()>;

/// Create shortcuts (.lnk) to `items` inside `target_dir`
/// (the "Paste as Link" operation; filesystem targets only).
pub fn paste_as_link(target_dir: &Path, items: &[PathBuf])
    -> windows::core::Result<()>;
```

## Implementation requirements

- Resolution: `SHGetKnownFolderIDList` with the FOLDERID for each
  kind (Desktop / ComputerFolder / RecycleBin / ControlPanel /
  NetworkFolder); fall back to `SHGetFolderLocation` with the
  matching CSIDL only if the KnownFolder call fails.
- Enumeration: `SHBindToObject` (or `IShellItem::BindToHandler`,
  BHID_SFObject) on the PIDL → `IShellFolder`, then the same
  `EnumObjects` flow as `list_folder`. Refactor: per-child item
  construction moves into a shared internal helper used by both
  entry points — `list_folder`'s signature and behaviour (per
  spec-m1-shell.md, incl. the Include clarification) must not change.
- Display names: `name` uses SIGDN_NORMALDISPLAY as before;
  `parsing_name()` uses `SHGetNameFromIDList` with
  SIGDN_DESKTOPABSOLUTEPARSING. For virtual items `fs_path` is None
  unless `SHGetPathFromIDListEx` succeeds — never fabricate a path.
- Icon index for virtual items: `SHGetFileInfoW` accepts a PIDL with
  `SHGFI_PIDL | SHGFI_SYSICONINDEX` — use that (lifts the v1
  "virtual items get -1" limitation from spec-m1-shell.md).
- Paste routing — **use the target folder's `IDropTarget`** (via
  `IShellFolder::CreateViewObject` / `GetUIObjectOf`): take the
  clipboard's `IDataObject`, call `DragEnter`/`Drop` with
  DROPEFFECT_COPY or DROPEFFECT_MOVE per `cut`. Rationale (one line,
  also as a code comment): the folder itself decides how a paste
  lands, so virtual folders behave exactly as they do for Explorer.
  Get the data object from `fileops::clipboard_get`'s underlying
  object, or `OleGetClipboard` directly if that is not exposed.
  Folders whose `IDropTarget` cannot be obtained return an error;
  never fall back to filesystem copying into a guessed path.
- Paste-as-Link: `IShellLink` per item — `SetPath` to the item,
  `SetWorkingDirectory` to its parent, persist via `IPersistFile`
  to `<target_dir>\<item file stem>.lnk`; on a name collision append
  ` (2)`, ` (3)`, … as Explorer does. Items without a filesystem
  path are skipped; fail only if ALL were skipped (doc-comment it).

## Non-goals

Custom context menus for virtual items (fileops owns menus),
renaming/deleting inside the Recycle Bin, browsing into Control
Panel applets (listing is enough), namespace extensions beyond the
five kinds above, drag & drop (only clipboard paste here).

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- Every PIDL / child PIDL obtained is freed exactly once (`ILFree` /
  `CoTaskMemFree`), including on early-error paths.
- No `unwrap()` / `expect()` on shell results in library code.

## Pass criteria (checked at batch build)

- Compiles in the batch build; `list_folder` results for a normal
  folder are unchanged versus the pre-refactor behaviour.
- Device check later: This PC and Recycle Bin open and enumerate,
  pasting onto the Desktop PIDL lands the file on the real desktop,
  and Paste-as-Link creates working shortcuts.
