# Spec: options — Options dialog, property-sheet style (ui)

Implementer: Claude Sonnet seat (available until 2026-12-10). Recommended tier: Hydrogen
(light/mechanical). **Hard constraint: write code only. Do NOT run cargo build / cargo test
/ any compiler. All code is built later in one batch by Muse.**

## Purpose

The Tools > Options dialog: a property sheet with five pages, each a thin editor over the
`core::settings::Settings` struct (spec-settings.md). Pages own no persistence: they edit a
working copy, the sheet's OK/Apply commits it through `settings::save`.

## Deliverables

- `src/ui/options.rs` — sheet host, working-copy lifecycle, `pub fn
show_options(hwnd_parent: HWND, settings: &mut Settings) -> bool` (true = settings were
changed and saved)
- `src/ui/options/general.rs` — General page
- `src/ui/options/view.rs` — View page
- `src/ui/options/files.rs` — Files & Folders page
- `src/ui/options/advanced.rs` — Advanced page
- `src/ui/options/defaults.rs` — Defaults page
- `src/ui/mod.rs` — add `pub mod options;` (keep other modules' lines)

Dependencies: std + `windows` crate (features as needed: `Win32_UI_Controls` for the
property sheet and trackbar, `Win32_UI_Shell` for the folder-open button on Advanced). No
GUI frameworks, no external crates. Dialogs are built in code (controls created in
WM_INITDIALOG handlers), not from .rc resources — same rule as the rest of ui.

## Working-copy contract

- On open, the sheet clones the caller's `Settings` into a working copy. Every control reads
its initial state from, and writes its edits into, the working copy only.
- **OK**: replace the caller's struct with the working copy, call `save()` once, close. If
`save()` fails, show the error in a message box and keep the dialog open (nothing is applied
— all or nothing).
- **Cancel** (and Esc / title-bar close): discard the working copy, close, return false. No
save, no side effects.
- **Apply**: same commit as OK (replace + `save()`) but the sheet stays open; the working
copy is re-synced from the just-saved struct, and Apply becomes disabled until the next
edit.
- Any control edit marks the sheet dirty (one bool on the sheet state, set by every page via
a shared helper) and enables Apply. Pages never call `save()` themselves.
- The caller (window.rs) reacts to changed settings after `show_options` returns true
(refresh view, re-read thumbnail size, etc.); this module only edits and saves.

## Pages

- **General** — Startup folder: radio group (Last used folders / Home / Specific folder) + a
read-only edit and Browse… button for the specific path (folder picker via `IFileOpenDialog`
with FOS_PICKFOLDERS; cancelled picker leaves the path unchanged). Open mode: radio group
(Double-click to open / Single-click to open).
- **View** — Default view mode: radio group (Details / Icons), bound to the same field the
Defaults page edits (one field, two doors — both pages read/write the working copy on
show/hide, never cache). Thumbnail size: trackbar 32..=512 px with the numeric value shown
beside it, live-updating as the thumb moves. Theme: combo box (Follow system / Light / Dark)
— this page only stores the choice; the darkmode module consumes it.
- **Files & Folders** — Checkboxes: Show hidden files, Show system files, Show file
extensions, Natural sort, Mix files and folders (unchecked = folders first). Straight 1:1
binds to the fields.
- **Advanced** — Config file: read-only edit showing `settings::config_path()` verbatim + an
"Open folder" button (`ShellExecuteW` on the parent directory). Watcher: checkbox "Watch for
folder changes" (the shell-watcher module reads this at startup; toggling takes effect next
launch — say so in a static text line under the checkbox).
- **Defaults** — "For new folders": view mode radio group, sort column combo (Name / Size /
Modified), sort direction radio group (Ascending / Descending). These are the fallbacks
`Settings` already documents; no per-folder data is touched by this page.

## Settings additions

Fields the pages need that spec-settings.md does not define. Add them to the `Settings`
struct and serializer in `src/core/settings.rs` (same format, escaping and load-tolerance
rules; add fields, defaults and round-trip coverage — do not restructure the existing code):

| key | Rust type | default |
|---|---|---|
| `startup_mode` | `enum StartupMode { LastUsed, Home, Specific }` | `LastUsed` |
| `startup_folder` | `Option<PathBuf>` | `None` |
| `single_click_open` | `bool` | `false` |
| `theme` | `enum ThemeChoice { FollowSystem, Light, Dark }` | `FollowSystem` |
| `show_system_files` | `bool` | `false` |
| `watcher_enabled` | `bool` | `true` |

Enum values serialize as lowercase words (`lastused`, `home`, `specific`; `followsystem`,
`light`, `dark`); unknown words load as the default, per spec-settings.md rules. No other
new fields: if a page seems to need one, stop and leave a `// TODO(spec):` comment instead
of inventing it.

## Implementation requirements

- One page = one dialog proc; page state in a per-page struct via DWLP_USERDATA, sheet-wide
state (working copy + dirty flag) in the sheet's own struct, shared by pointer.
- Switching pages never loses edits: a page writes its controls into the working copy on
PSN_KILLACTIVE (or on every control change — either is acceptable, pick one and be
consistent across pages).
- Validation is minimal but real: the specific-startup-folder path must be non-empty when
that radio is selected (disable OK/Apply while it is empty); slider values are clamped by
the trackbar range itself.
- All user-visible strings go through the ui `strings.rs` table (English only), like the
rest of the ui module.

## Non-goals

- Per-folder settings editing (Defaults edits defaults only), settings import/export/reset
buttons, live preview of theme or view changes behind the dialog, a search box for options.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- No panics from control handling: a failed control query degrades to leaving the
working-copy field unchanged.
- No `save()` call anywhere except the sheet host's commit path.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Change one field on each page, OK, relaunch: all five persist.
Cancel after edits: nothing persists. Apply keeps the dialog open and the change is already
in config.ini. Corrupt config.ini still opens Options with defaults shown.

