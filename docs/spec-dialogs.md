# Spec: dialogs — mass rename, filter, file tools, app editor, about (ui)

Implementer: Claude Sonnet seat (available until 2026-12-10). Recommended tier: Hydrogen
(light/mechanical). **Hard constraint: write code only. Do NOT run cargo build / cargo test
/ any compiler. All code is built later in one batch by Muse.**

## Purpose

The remaining modal dialogs, one module, one file per dialog. Every dialog here is a thin
shell: the logic lives elsewhere — mass rename in `core::massrename` (spec-rename.md),
filtering in the `filter` module (spec-filter.md), merge/split/destroy in the `filetools`
core (spec-filetools.md), persistence in `core::settings` (spec-settings.md). Dialogs
collect input, show previews, call the core, report the result. No dialog reimplements core
logic.

## Deliverables

- `src/ui/dialogs/mod.rs` — re-exports + shared helpers (error box, list-view boilerplate)
used by more than one dialog
- `src/ui/dialogs/mass_rename.rs` — (a)
- `src/ui/dialogs/filter.rs` — (b)
- `src/ui/dialogs/filetools.rs` — (c) merge, split and destroy dialogs
- `src/ui/dialogs/app_editor.rs` — (d)
- `src/ui/dialogs/about.rs` — (e)
- `src/ui/mod.rs` — add `pub mod dialogs;` (keep other modules' lines)

Dependencies: std + `windows` crate (features as needed: `Win32_UI_Controls`,
`Win32_UI_Shell`). No GUI frameworks, no external crates. Dialogs are built in code, not
from .rc resources.

Common shape: each dialog exposes one entry point taking the parent HWND plus its inputs,
modal, returning a small result enum or bool ("changed anything?"). Dialog state in a struct
via GWLP/DWLP_USERDATA, freed on WM_NCDESTROY. Entry points are wired to `CommandId`s by the
caller (ui::commands dispatch, spec-menus.md) — this module does not edit the menu or
command tables.

## (a) Mass Rename dialog — `show_mass_rename(hwnd, items: &[PathBuf]) -> bool`

- Pattern edit box (initial value: the last used pattern if the caller kept one, else
empty), a short static help line naming the pattern tokens the core supports (exactly the
tokens spec-rename.md defines — do not invent new ones).
- Live preview list (report list view, two columns Old name / New name): on every pattern
edit (recompute on EN_CHANGE; lists here are small), call `massrename::mass_rename` over the
item names and fill the rows.
- A row whose computed name fails `massrename::validate_new_name`, is empty, duplicates
another row's new name (case-insensitive), or equals the name of a non-selected file already
in the folder is a **collision**: highlight it (red text via NM_CUSTOMDRAW) and count it in
a status line ("3 problems").
- Execute button (label "Rename") is enabled only when the pattern is non-empty, the preview
computed without a core error, and the collision count is zero. Execute calls the fileops
rename path per item (spec-fileops.md), closes on full success; on a partial failure it
stays open, shows which items failed, and the preview refreshes to the names still on disk.
Returns true if any rename happened.

## (b) Filter dialog — `show_filter(hwnd, spec: &mut FilterSpec) -> bool`

- Edits the `filter` module's `FilterSpec` (spec-filter.md): the include pattern edit box
and its enable checkbox bind 1:1 to the struct's fields.
- Color rules: list view of the rules in `FilterSpec` (pattern + colour shown as text), with
Add… / Edit… / Remove / Move Up / Move Down buttons. Add/Edit opens a small sub-dialog (same
file): pattern edit + a colour swatch button that opens the standard `ChooseColor` dialog;
cancelling ChooseColor keeps the old colour.
- All edits land in a working copy; OK writes it back to the caller's struct and returns
true, Cancel discards. Applying the filter to the folder view is the caller's job.

## (c) Merge / Split / Destroy dialogs — `filetools.rs`

Thin shells over the `filetools` core (spec-filetools.md); each takes the selected items and
drives the core with a progress callback that updates a progress bar + current-file static
text on the dialog (core runs on a worker thread; progress arrives via a posted window
message — the UI thread never blocks).

- **Merge**: restores a file previously produced by Split — the core
  (`filetools::merge`, spec-filetools.md) is **manifest-based, not a
  generic concatenation** (**corrected 2026-12-09** — an earlier
  draft described free-form concatenation; the core's manifest
  design is authoritative). The dialog takes the split manifest (or
  any one part file, from which the manifest is located), lists the
  parts **in manifest order** with per-part presence/hash status,
  shows the original file name as the (read-only) output name, and
  enables Merge only when all parts verify. No reordering, no
  arbitrary file list.
- **Split**: one input file (the single selected item), part size edit (number + unit combo:
KB / MB / GB), output folder = the file's folder (shown, not editable), Split button.
- **Destroy**: list of files to permanently overwrite and delete. This is the one
destructive dialog: no typing ritual, but an explicit two-step gate — a checkbox "I
understand these files cannot be recovered" that starts unchecked, and the Destroy button
stays disabled until it is checked. Closing and reopening resets the checkbox. The result
report (files destroyed / failed) shows in-dialog before Close is offered.

## (d) Application Editor dialog — `show_app_editor(hwnd, settings: &mut Settings) -> bool`

- Edits the "open with" application entries stored in settings: list view (Name / Path /
Parameters) + Add… / Edit… / Remove. Add/Edit sub-dialog (same file): three edit boxes
(name, program path with a Browse… file picker, parameters). Name and path must be non-empty
for OK to enable in the sub-dialog.
- Settings addition (same convention as spec-options.md — add to `Settings` in
`src/core/settings.rs`, existing format and escaping, round-trip covered): repeat lines
`open_with=<escaped name>|<escaped path>|<escaped parameters>` backing `pub open_with_apps:
Vec<(String, PathBuf, String)>`, default empty.
- Working copy + OK/Cancel semantics like (b); on OK the caller saves settings — this dialog
never calls `save()` itself.

## (e) About dialog — `show_about(hwnd)`

- Static content only: product name "Explorer++R", version from `env!("CARGO_PKG_VERSION")`
(never a hard-coded string), the line "Licensed under the GNU General Public License v3.0",
and a credits line naming upstream: "Based on the design of Explorer++ by David Erceg
(GPL-3.0)". One OK button. No links, no update check.


## Non-goals

- Any new core logic (pattern engines, filtering, file wiping) — if a dialog seems to need
some, it belongs to the core spec; leave a `// TODO(spec):` comment instead.
- Modeless versions of these dialogs, drag-reorder in lists (buttons only), per-dialog help
systems.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- Worker-thread cores (filetools) are only ever touched through their documented
progress-callback API; no dialog code runs on the worker thread except the callback's
message post.
- No panics from user input: bad numbers in the split-size edit disable the action button
rather than erroring.
- All user-visible strings through the ui `strings.rs` table (English only).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Mass rename preview flags a duplicate before any file is touched;
destroy cannot run with the checkbox unchecked; About shows the version matching Cargo.toml;
app-editor entries survive an app restart via config.ini.
