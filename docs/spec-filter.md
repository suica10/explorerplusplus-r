# Spec: filter — wildcard filter and colour rules (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**
## Purpose

Two name-based decorations of the folder view, both pure logic: (a) a
wildcard filter that hides items whose names do not match, and (b) colour
rules that tint item names by pattern (all `.raf` files in one colour,
folders in another, …). No UI, no shell calls.
## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/filter.rs` — everything below
- `src/core/mod.rs` — add `pub mod filter;` (keep other modules'
  lines, including `settings` and `session`)

Dependencies: std only, plus the `ShellItem` struct from spec-m1-shell.md
(`crate::shell::ShellItem`, pure data — no shell calls). Reuse the escaping
helpers from `settings` for rule persistence; no `windows` crate calls.
## Wildcard matcher

```rust
/// Whole-name match. `pattern` may be a `;`-separated list: the name
/// matches if ANY sub-pattern matches. Case-insensitive.
pub fn matches(name: &str, pattern: &str) -> bool;
```
- Sub-pattern syntax: `*` = any run of characters, including empty;
  `?` = exactly one character (one Unicode scalar, not one byte); every
  other character is literal. Anchored at both ends — `*.txt` does not
  match `a.txt.bak`.
- Case-insensitive by Unicode lowercase: fold both name and pattern with
  `char::to_lowercase` before matching. No locale, no further
  normalisation. List handling: split on `;`, trim each sub-pattern,
  ignore empty ones; an empty pattern matches nothing.
- No regex, no unbounded recursion: the classic iterative two-pointer scan
  with single-`*` backtracking (or equivalent linear-space DP).
  `*a*a*a*b` against long names must not blow up exponentially.

Required behaviour (the unit tests must include at least these rows):

| name | pattern | result |
|---|---|---|
| `report.txt` | `*.txt` | true |
| `report.txt` | `*.doc` | false |
| `img2.png` | `img?.png` | true |
| `img10.png` | `img?.png` | false |
| `IMG10.PNG` | `img*.png` | true |
| `abc` | `*` | true |
| `notes.md` | `*.txt; *.md` | true |
| `file.` | `file.*` | true |
| `.hidden` | `*` | true (no special dotfile rule) |
## Filter

```rust
pub struct FilterSpec {
    pub include: Vec<String>,   // patterns, same syntax as above
    pub enabled: bool,
}
impl FilterSpec { pub fn is_visible(&self, item: &ShellItem) -> bool; }

/// Indices of the items that survive, in original order.
pub fn apply(items: &[ShellItem], spec: &FilterSpec) -> Vec<usize>;
```
- Disabled spec, or an empty `include` list, keeps every item.
- Enabled: an item survives if ANY pattern in `include` matches its `name`
  (display name, not path). Every item is judged by name alone — no folder
  exemption in this module; if the UI wants folders always visible, the
  caller layers that policy on top. `apply` never reorders or clones.
## Colour rules

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
pub struct Rgb(pub u8, pub u8, pub u8);

#[derive(Clone, Copy, PartialEq, Eq)]
pub enum RuleTarget { Files, Folders, Both }

#[derive(Clone, PartialEq)] pub struct ColourRule {
    pub pattern: String,        // wildcard syntax above, `;` lists allowed
    pub text: Rgb,
    pub background: Option<Rgb>, // None = leave the default background
    pub target: RuleTarget,
}

/// First matching rule wins. Rules are evaluated in slice order.
pub fn colour_for(name: &str, is_folder: bool,
                  rules: &[ColourRule]) -> Option<ColourRule>;
```
- A rule matches when its pattern matches the name AND its target admits
  the item (`Files` skips folders, `Folders` skips files, `Both` admits
  either). First match in order is returned (a clone); no match = None =
  default colours. Rule order is the only priority — no specificity scoring.
- Persistence: rules live in a `[colour_rules]` section of the settings
  INI file (`settings::config_path()`), one rule per line:
  `rule=<pattern>|<r,g,b>|<r,g,b or ->|<files|folders|both>`, pattern
  escaped with the settings escaping. Provide `load_rules() ->
  Vec<ColourRule>` and `save_rules(&[ColourRule]) -> std::io::Result<()>`.
  `save_rules` rewrites ONLY that section, preserving every other line
  byte-for-byte (the settings parser skips the header and ignores `rule=`
  keys, so the two coexist); a missing section is appended, a missing file
  is created with just the section. Atomic write (temp + rename) as in
  spec-settings.md. Corrupt rule lines are skipped; log prefixed `filter:`.
## Code rules

- No `unsafe` in this module (so no `// SAFETY:` comments arise). No
  `unwrap`/`expect` outside tests. The matcher and `colour_for` are pure
  functions: no I/O, no globals, no caching.
## Tests (code only)

Pure-Rust unit tests: every row of the matcher table above; `*`
backtracking (`*a*b` vs `aaab`, trailing `*`, consecutive `**`); filter
disabled/empty/multi-pattern; colour first-match order, target filtering,
no-match None; rules round-trip and section-preserving save on a scratch file.
## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Filter `*.raf;*.jpg` shows only those files; a
  rule tinting `*.raf` applies to exactly the RAF names, and still
  applies after a restart.
