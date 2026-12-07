# Spec: settings — persistent settings store (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R's persistent user settings: one struct, one file, loaded at
startup and saved at shutdown. No UI, no windows in this module.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/settings.rs` — public API below, parser, serializer
- `src/core/mod.rs` — add `pub mod settings;` (keep other modules' lines)

Dependencies: std only. No serde, no TOML/INI crate, no `windows` crate
calls in this module (path resolution is env-var based, see below).

## File format and location

- TOML-like INI text, UTF-8, one `key=value` per line, `#` comment
  lines, blank lines ignored. No sections. This is our own format —
  it does not need to be readable by any other program.
- Value escaping (paths and names may contain almost anything):
  `\` written as `\\`, `=` as `\=`, newline as `\n`. The parser
  unescapes exactly these three; an unknown escape keeps both chars.
- Unknown keys are ignored (forward compatibility). Duplicate keys:
  last one wins. A line without `=` is skipped, never an error.
- Location, resolved by `config_path()` in this order:
  1. Env var `EXPLORERPP_CONFIG`: if it names an existing directory
     (or ends in `\` or `/`), the file is `<dir>/config.ini`; if it
     names anything else, it IS the file path.
  2. Default: `%APPDATA%/Explorer++R/config.ini`.
  3. If `APPDATA` is unset: `config.ini` beside the executable's
     current working directory (plain relative path is fine).

## Settings fields (M1 subset — keep the struct easy to extend)

```rust
pub enum ViewMode { Details, Icons }              // "details" | "icons"
pub enum SortColumn { Name, Size, Modified }      // "name" | "size" | "modified"
pub enum SortDirection { Asc, Desc }              // "asc" | "desc"

pub struct Settings {
    pub window_x: Option<i32>, pub window_y: Option<i32>,   // None = let Windows place it
    pub window_width: u32, pub window_height: u32,          // defaults 1024 x 720
    pub last_folders: Vec<PathBuf>,                          // most recent last
    pub default_view_mode: ViewMode,                         // default Details
    pub folder_view_modes: Vec<(PathBuf, ViewMode)>,         // per-folder override
    pub thumbnail_size: u32,        // px, default 96, clamped to 32..=512 on load
    pub show_hidden_files: bool,    // default false
    pub show_file_extensions: bool, // default true
    pub sort_column: SortColumn,    // default Name
    pub sort_direction: SortDirection, // default Asc
    pub natural_sort: bool,         // default true (img2 before img10)
    pub mix_files_and_folders: bool, // default false (folders first)
}
```

Per-folder view modes serialize as repeat lines
`folder_view=<escaped path>|<mode>`; `last_folders` as repeat lines
`last_folder=<escaped path>`, most recent first, capped at 16 on save.

## Public API

```rust
impl Settings {
    pub fn load() -> Settings;          // = load_from(&config_path())
    pub fn save(&self) -> std::io::Result<()>;  // = save_to(&config_path())
    pub fn view_mode_for(&self, folder: &Path) -> ViewMode; // override else default
}
pub fn config_path() -> PathBuf;
pub fn load_from(path: &Path) -> Settings;      // pure enough to unit-test
pub fn save_to(s: &Settings, path: &Path) -> std::io::Result<()>;
```

## Implementation requirements

- Load tolerates everything: missing file, unreadable file, corrupt
  lines, out-of-range numbers, unknown enum words — in every case fall
  back to the default for that key (or the whole struct) and log one
  line per problem to stderr via `eprintln!` prefixed `settings:`.
  `load` never panics and never returns Err.
- Save is atomic: create the parent directory if needed, write the
  full content to `config.ini.tmp` in the SAME directory, flush, then
  rename over the target (std `fs::rename` replaces on Windows). A
  crash mid-save must leave either the old or the new file, never a
  truncated one. On rename failure, remove the temp file and return Err.
- Save triggers are the caller's job; document on `save` that the UI
  calls it on normal exit AND from its WM_ENDSESSION handler.
- Round-trip invariant: `load_from(save_to(s)) == s` for any `s`
  whose thumbnail_size is already in range (derive PartialEq).
- No `unsafe` anywhere in this module. No `unwrap`/`expect` on I/O or
  parsing paths; tests may unwrap.

## Tests (code only)

Pure-Rust unit tests in the same file: serialize/parse round-trip for a
fully populated struct (including a path containing `=` and `\`),
corrupt-input cases (truncated line, bad number, unknown enum) yielding
defaults, escaping round-trip, per-folder view-mode lookup.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Deleting or corrupting config.ini still
  starts the app with defaults; changing settings, exiting, and
  relaunching restores them; `EXPLORERPP_CONFIG` pointing at a scratch
  directory keeps all writes inside it.
