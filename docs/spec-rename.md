# Spec: rename — inline rename and mass rename

Implementer: Claude Sonnet seat (available until 2026-12-10). Recommended tier: Neon (invariant-
heavy). **Hard constraint: write code only. Do NOT run cargo build / cargo test / any compiler.
All code is built later in one batch by Muse.**

## Purpose

Renaming in the two forms users expect from an Explorer-class file manager: (a) inline rename of
one item in the list view, and (b) mass rename of many items from a pattern. Both execute
through the existing `fileops` module (spec-fileops.md) so progress, undo and collision UI come
from Windows. The pattern engine is a pure core function with no Windows dependencies, so it is
unit-testable in isolation.

## Deliverables

- `src/ui/rename.rs` — inline rename hosting for the list view (part a)
- `src/core/massrename.rs` — pure pattern engine + batch driver (part b)
- `src/ui/mod.rs` — add `pub mod rename;` (keep other modules' lines)
- `src/core/mod.rs` — add `pub mod massrename;` (keep other lines)

Dependencies: std + `windows` crate 0.58 (features as needed: `Win32_UI_Controls`,
`Win32_UI_WindowsAndMessaging`). No other crates.

## Public API

```rust
// core/massrename.rs — pure, no windows types
pub enum CaseTarget { Stem, Extension, Both }

pub struct MassRenameOptions {
    pub start: u32,   // first value substituted for /N
    pub pad: usize,   // zero-pad width for /N; 0 = no padding
    pub case_target: CaseTarget, // where /L and /U take effect
}

/// Build the new file NAME (not path) for one item. `index` is the
/// 0-based batch position; the /N value is start + index. The pattern
/// replaces the stem; the extension (last '.' suffix, with the dot) is
/// preserved unless case_target covers it.
pub fn mass_rename_one(name: &str, pattern: &str,
                       opts: &MassRenameOptions, index: u32) -> String;
pub fn mass_rename(names: &[&str], pattern: &str,
                   opts: &MassRenameOptions) -> Vec<String>;

// ui/rename.rs
pub enum RenameError { Empty, Separator, InvalidChar, TrailingDotOrSpace }
/// Pure validation, unit-tested: Ok(()) or the reason for rejection.
pub fn validate_new_name(name: &str) -> Result<(), RenameError>;
/// Begin inline editing of `index` (ListView_EditLabel); called for
/// F2 and for slow double-click.
pub fn begin_inline_rename(list: HWND, index: i32);
```

## Pattern semantics (part b)

Tokens: `/N` = sequence number (start + index, zero-padded to `pad` digits; values wider than
`pad` are NOT truncated). `/L` / `/U` emit nothing; they set the case mode (lower/upper) for the
literal pattern text when case_target covers the stem, and for the preserved extension when it
covers the extension; if both appear, the last one wins. An empty pattern returns the name
unchanged. A name with no `.` (or a leading-dot name like `.gitignore`) is all stem, no
extension. Execution: `mass_rename` the selection, then one `fileops::perform(Rename)` per
changed item (skip unchanged items).

| # | name | pattern | opts (start, pad, target) | result |
|---|------|---------|---------------------------|--------|
| 1 | `IMG_0001.JPG` | `photo_/N` | 1, 4, Stem | `photo_0001.JPG` |
| 2 | `IMG_0002.JPG` | `photo_/N` | 1, 4, Stem (index 1) | `photo_0002.JPG` |
| 3 | `Holiday.PNG` | `/L/N` | 5, 2, Both | `05.png` |
| 4 | `Report.PDF` | `doc_/N/L` | 10, 3, Extension | `doc_010.pdf` |
| 5 | `a b.txt` | `/Uimg_/N` | 7, 0, Stem | `IMG_7.txt` |
| 6 | `x.dat` | `f/N` | 100, 2, Stem | `f100.dat` |
| 7 | `noext` | `renamed_/N` | 1, 1, Stem | `renamed_1` |
| 8 | `.gitignore` | `bak_/N` | 1, 2, Stem | `bak_01` |
| 9 | `archive.tar.gz` | `a_/N` | 3, 2, Stem | `a_03.gz` |
| 10 | `keep.txt` | *(empty)* | 1, 4, Both | `keep.txt` |

## Implementation requirements (part a)

- Use the list view's own label editing: the view is created with `LVS_EDITLABELS` (patch point
  in `ui/listview.rs`); handle `LVN_BEGINLABELEDIT` (accept) and `LVN_ENDLABELEDIT` in the
  window proc. Slow double-click is the control's built-in rename on an already-selected item;
  do not hand-roll click timing.
- Selection cycling (upstream issue #293): when editing begins, select the stem only (folders:
  select all). Pressing F2 while the edit control is open cycles the selection stem → extension
  → all → stem … Implement by subclassing the edit control from `ListView_GetEditControl` and
  intercepting VK_F2 to set the ranges (stem = [0, stem_len), extension = [dot+1, len), all =
  [0, len)); all other keys pass through untouched.
- Commit: on ENDLABELEDIT with non-null text, run `validate_new_name`; on failure keep the edit
  open and show the reason in the status bar — never commit an invalid name. On success call
  `fileops::perform(hwnd, OpKind::Rename, &[old_path], Some(new_name))`. Collisions are NOT pre-
  checked: IFileOperation shows the shell's own collision UI. Validation rejects: empty/all-
  whitespace (after trim), path separators (`\`, `/`), `: * ? " < > |` and control chars, and
  names ending in a dot or space (Windows strips those silently, which would rename to a
  different name than typed). Esc cancels (ENDLABELEDIT with null text): no file operation.
- After a successful rename: rebuild the item list from `shell::list_folder` (never patch the
  old entry in place), then reselect by the NEW path. If a filter is active and the new name is
  filtered out, selection restore silently does nothing — but the rebuilt model must still hold
  the item under its new name, so it reappears correctly when the filter is cleared.

## Non-goals

- The mass-rename dialog UI (fields, preview list) — dialogs spec. Rename suggestions in inline
  rename; renaming drives (spec-newitem.md) and virtual-folder items.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- The massrename engine and `validate_new_name` contain no `windows` types and no I/O.

## Tests (code only)

- Unit tests reproducing every row of the table above, verbatim. `validate_new_name`: one case
  per RenameError variant, plus valid names with spaces, dots and unicode.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. F2 cycles stem/extension/all; a colliding rename shows the shell
  collision dialog; renaming an item out of an active filter, then clearing the filter, shows it
  under the new name; the mass-rename table cases match.
