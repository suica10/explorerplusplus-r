# Spec: i18n — compiled-in string tables (EN source, JA translation)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The localisation foundation spec-ui-m1.md anticipated ("English strings
only, behind a `strings.rs` table for later JA translation"). Every UI
string the app shows goes through one lookup function and one enum, so
adding a language later is a table edit, not a code sweep. This spec
supplies the mechanism plus the complete Japanese table.

## Deliverables

- `src/ui/strings.rs` — everything below (enum, both tables, lookup)
- `src/ui/mod.rs` — add `pub mod strings;` (keep other lines)

Dependencies: std + `windows` crate 0.58 (feature
`Win32_Globalization` for `GetUserDefaultUILanguage`). No other crates.
**No runtime file loading**: tables are compiled into the binary.

## Public API

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum Lang { En, Ja }

#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum StringId { /* ~120 variants, grouped below */ }

/// Resolve the effective language once at startup and store it in a
/// OnceLock. `setting` is the raw settings value ("en"|"ja"|"system";
/// anything else behaves as "system").
pub fn init_language(setting: &str);
pub fn current_lang() -> Lang;              // En until init_language runs
pub fn s(id: StringId) -> &'static str;     // lookup in current language
pub fn s_in(lang: Lang, id: StringId) -> &'static str; // explicit (tests)
```

## The id set (~120 ids, grouped by module)

Name variants exactly in these groups; wording is the implementer's,
kept short and consistent with the existing UI specs:

- **App / window (8)**: AppTitle, Ready, ItemsCount, ItemsSelected,
  Loading, EmptyFolder, AccessDenied, PathNotFound.
- **Menus — File (12)**: MenuFile, NewTab, NewWindow, Open, OpenWith,
  Properties, CloseTab, CloseWindow, Exit, NewFolder, NewFile, Rename.
- **Menus — Edit (10)**: MenuEdit, Cut, Copy, Paste, PasteShortcut,
  CopyPath, SelectAll, InvertSelection, Delete, DeletePermanent.
- **Menus — View / Go / Tools / Help (16)**: MenuView, MenuGo, MenuTools,
  MenuHelp, ViewDetails, ViewIcons, Refresh, Up, Back, Forward,
  History, Bookmarks, Options, About, SortByName, SortBySize.
- **Tabs (8)**: TabNew, TabClose, TabDuplicate, TabLock, TabUnlock,
  TabRename, TabSearch, TabUntitled.
- **List / columns (10)**: ColName, ColSize, ColType, ColModified,
  ColAttributes, SortAscending, SortDescending, GroupBy, FilterHint,
  ThumbnailSize.
- **Dialogs — common (12)**: Ok, Cancel, Apply, Close, Yes, No, Browse,
  Overwrite, Skip, KeepBoth, ConfirmDelete, ConfirmReplace.
- **Dialogs — specific (16)**: MassRenameTitle, FilterTitle,
  MergeTitle, SplitTitle, DestroyTitle, DestroyWarning, ProgressTitle,
  ProgressCancelling, SearchTitle, SearchNoResults, FolderSizeTitle,
  ApplicationEditorTitle, ColourRuleTitle, TabSearchTitle,
  StartupFoldersTitle, AboutVersion.
- **Options pages (18)**: OptGeneral, OptAppearance, OptFilesFolders,
  OptAdvanced, OptDefaultSettings, OptLanguage, OptLanguageSystem,
  OptTheme, OptThemeDark, OptThemeLight, OptShowHidden, OptShowSystem,
  OptNaturalSort, OptConfirmDelete, OptStartFolder, OptRestoreSession,
  OptThumbnailCache, OptShellIntegration.
- **Status / errors (10)**: ErrGeneric, ErrNotImplemented, ErrBusy,
  ErrCancelled, StatusCopying, StatusMoving, StatusDeleting,
  StatusCalculating, DoneOk, DoneWithErrors.

That is 120 ids; small additions are allowed only inside an existing
group, with both tables updated in the same change.

## Implementation requirements

- Tables: two `&[(StringId, &str)]` const arrays (chosen over match
  functions so the completeness test can iterate them). EN is the
  source of truth. JA is a **complete translation of every id** in
  natural Japanese (short menu labels; です・ます調 only in dialog
  body text such as DestroyWarning / ConfirmDelete).
- `s(id)` must never panic and never return an empty string: if an id
  were missing from the active table, fall back to the EN entry.
- Language resolution: setting "en" → En, "ja" → Ja, "system" (or
  anything else) → call `GetUserDefaultUILanguage`, take the primary
  language id (low 10 bits of the LANGID); 0x11 (Japanese) → Ja,
  anything else → En. Resolution happens once in `init_language`;
  `s()` itself does no OS calls.
- No formatting engine: strings containing counts use a `{0}`
  placeholder and callers replace it — document this on ItemsCount /
  ItemsSelected; do not build a formatter.
- Settings integration: the settings module owns the `language` key
  ("en" | "ja" | "system", default "system"); this module only
  consumes the string value at startup. Do not read settings directly.

## Tests (code only)

- Completeness: a unit test asserting both tables contain exactly the
  same set of StringIds (compare sorted id lists), and that no entry
  in either table is empty.
- Resolution: pure helper `lang_from_setting_and_langid` (or similar)
  unit-tested over ("en", _), ("ja", _), ("system", 0x411),
  ("system", 0x409), ("bogus", 0x409).

## Non-goals

Runtime language files, plural/gender rules, RTL, translating shell
strings (names come from Windows), language switching without restart
(setting takes effect next launch — document it in OptLanguage's
neighbouring code comment, not in the string itself).

## Code rules

- Every `unsafe` block (the one FFI call) carries a one-line
  `// SAFETY:` comment.
- Enum and tables in one file, groups separated by comment banners
  matching the group list above.

## Pass criteria (checked at batch build)

- Compiles; completeness test present and meaningful.
- Spot check by Muse: JA table reads as natural Japanese throughout,
  no English leftovers except product names (Explorer++R) and units.
