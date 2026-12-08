# Spec: newitem — "New" creation, drive labels, Properties

Implementer: Claude Sonnet seat (available until 2026-12-10). Recommended tier: Hydrogen
(light/mechanical). **Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The creation side of file management, as a `fileops` submodule: the shell's "New" menu (new
folder, new empty file of a registered type), drive label renaming, and hosting the item
Properties dialog. Created items immediately enter inline rename, Explorer-style.

## Deliverables

- `src/fileops/newitem.rs` — everything below
- `src/fileops/mod.rs` — add `pub mod newitem;` (keep other lines)
- `src/fileops/menu.rs` — patch point: add a `pub(crate)` helper `invoke_verb(items, verb)` that
  builds the same context-menu object as `show_context_menu` and invokes the named verb without
  showing the menu (needed for Properties, below)

Dependencies: std + `windows` crate 0.58 (add features as needed: `Win32_System_Registry`,
`Win32_Storage_FileSystem`, `Win32_UI_Shell`). No other crates.

## Public API

```rust
/// One creatable type from the shell New data.
pub struct NewItemType {
    pub extension: String,     // e.g. ".txt" (leading dot, lowercase)
    pub display_name: String,  // e.g. "Text Document"
}

/// Enumerate registered creatable types (see requirements), sorted by
/// display_name. The folder pseudo-type is NOT included; folders go
/// through create_folder.
pub fn list_new_types() -> Vec<NewItemType>;

/// Create in `dir`; return the created item's full path. Naming
/// follows the shell convention (see requirements).
pub fn create_folder(dir: &Path) -> windows::core::Result<PathBuf>;
pub fn create_file(dir: &Path, ty: &NewItemType)
    -> windows::core::Result<PathBuf>;

/// Set a drive's volume label. `drive_root` is a root path ("D:\\");
/// an empty label clears it.
pub fn rename_drive(drive_root: &Path, label: &str)
    -> windows::core::Result<()>;

/// Show the shell Properties dialog for `items` (same parent folder).
pub fn show_properties(hwnd: HWND, items: &[PathBuf])
    -> windows::core::Result<()>;

/// Posted to the main window after a successful create_*; the window
/// keeps the last created path in its state and begins inline rename
/// on it after refreshing. Defined here so ui and fileops share one
/// constant.
pub const WM_BEGIN_RENAME: u32 = WM_APP + 0x41; // 0x8041
```

## Implementation requirements

- Type enumeration (registry-backed): walk `HKEY_CLASSES_ROOT` subkeys that look like extensions
  (start with `.`); a type is creatable when the extension key — or the ProgID key it points to
  — has a `ShellNew` subkey. Read with `RegOpenKeyExW` / `RegEnumKeyExW`; skip unreadable keys
  silently. `display_name` = the extension key's `FriendlyTypeName` value if present, else the
  ProgID key's default value, else the extension without the dot.
- File creation honours the ShellNew data: `NullFile` present → create an empty file; `FileName`
  → copy that template file (relative names resolve under `%WINDIR%\ShellNew`); `Data` → write
  those bytes. Types whose ShellNew has only a `Command` value are skipped by `list_new_types`
  (command-driven creation is out of scope). Folder creation needs no registry data.
- Naming: folder base name `New Folder`; file base name `New <display_name><extension>`. On
  collision append ` (2)`, ` (3)`, … — race-safely: attempt creation with create-new semantics
  (`fs::create_dir` / `OpenOptions::create_new`) and advance the suffix on AlreadyExists, never
  check-then-create.
- After creating, the caller (ui) refreshes the folder and begins inline rename on the returned
  path (spec-rename.md); WM_BEGIN_RENAME is the agreed hand-off signal when creation was
  triggered from a menu hosted outside the window proc.
- `rename_drive`: `SetVolumeLabelW` on the root path (must end with a backslash). Reject labels
  containing path separators before calling; an empty string is valid (clears the label).
- `show_properties`: invoke the `properties` verb through the IContextMenu route (the
  `invoke_verb` helper in menu.rs), NOT SHObjectProperties — the menu route yields the same
  property sheet, including third-party extension pages, that Explorer itself shows, which the
  legacy API does not guarantee.

## Non-goals

- Hosting the full New submenu in the context menu (a later menu spec wires `list_new_types`
  into it).
- Creating shortcuts (.lnk) and virtual-folder items; template editing / managing ShellNew
  registrations.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- Registry enumeration never panics on malformed keys or values: any read failure skips that
  entry. No `unwrap()` on registry or filesystem results in library code; propagate or skip per
  above.

## Tests (code only)

- Pure unit tests for the collision-suffix sequence: given a set of existing names, the next
  candidate name (extract the naming logic into a pure function over a `Fn(&Path) -> bool`
  existence probe).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. "New Folder" in a folder that already has one creates `New Folder (2)`
  and starts inline rename; a new text document appears empty with rename active; renaming a USB
  drive's label sticks in Explorer; Properties shows the same dialog (with extension tabs) as
  Explorer's.
