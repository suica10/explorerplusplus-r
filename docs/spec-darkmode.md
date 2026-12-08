# Spec: darkmode — dark theme and font controls (ui)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R follows the Windows app theme: dark title bar and
dark-aware common controls when the system is in dark mode, live
switching when the user changes the system setting, plus the main
font controls (face/size from settings, keyboard zoom) that the
options UI will later expose. Uses the shell's own dark themes
instead of custom drawing.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/ui/darkmode.rs` — everything below
- `src/ui/mod.rs` — declare `pub mod darkmode;` (keep other lines);
  call apply once at window creation and on theme change (below)

Dependencies: std + `windows` crate 0.58. Expected feature additions:
`Win32_Graphics_Dwm`, `Win32_UI_Controls`, `Win32_System_Registry`.
No other crates. Font settings come from the `settings` module
(spec-settings.md); do not add new settings keys — read the face/size
fields it already defines; if a field is absent there, use the
defaults below and note the gap in a code comment for inspection.

## Public API

```rust
pub enum Theme { Light, Dark }

/// Current system app theme, from the registry (see requirements).
pub fn system_theme() -> Theme;

/// Apply `theme` to the main window and its child controls (tab
/// control, list view, status bar, address bar). Idempotent.
pub fn apply_theme(hwnd: HWND, theme: Theme);

/// Font + zoom state for the list view.
pub struct FontSettings {
    pub face: String,     // default "Segoe UI"
    pub size_pt: i32,     // default 9, before zoom
    pub zoom_percent: i32 // 100 = size_pt as-is
}
impl FontSettings {
    /// One zoom step in (+1) or out (-1), clamped; returns the
    /// effective point size to build the font with.
    pub fn zoom_step(&mut self, dir: i32) -> i32;
    pub fn zoom_reset(&mut self);
    /// Create the HFONT for the list view (caller owns it, deletes
    /// the previous one — see requirements).
    pub fn create_font(&self) -> windows::core::Result<HFONT>;
}
```

## Implementation requirements

- Detection: read `AppsUseLightTheme` (DWORD) from
  `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize`;
  0 = Dark, 1 = Light, missing key/value = Light. Read fresh in
  `system_theme()` every call — no caching.
- Live switching: the main window proc already forwards
  `WM_SETTINGCHANGE`; when its lParam string equals
  `ImmersiveColorSet`, the ui module re-calls `system_theme()` +
  `apply_theme`. Implement the comparison helper
  (`pub fn is_theme_change(lparam: LPARAM) -> bool`) here so the
  window proc stays thin.
- Title bar: `DwmSetWindowAttribute` with
  `DWMWA_USE_IMMERSIVE_DARK_MODE` (value 20) set to the theme's BOOL.
  Ignore failure (older Windows) — the rest still applies.
- Common controls: `SetWindowTheme` per child control with
  `"DarkMode_Explorer"` in dark mode and `""` (default) in light
  mode; for the tab control use `"DarkMode_SysTabControl"` if
  accepted, else `"DarkMode_Explorer"`, else default. A failed
  `SetWindowTheme` is never an error — fall back silently, per
  control. **Do not custom-draw the list view or tabs for colour in
  this spec**; the list view also gets its colours via
  `ListView_SetBkColor` / `SetTextBkColor` / `SetTextColor` using
  `GetSysColor(COLOR_WINDOW / COLOR_WINDOWTEXT)` after the switch.
- Owner-drawn tab colours: the tab control's owner-draw code
  (spec-ui-m1.md) takes its colours from the current theme — expose
  `pub fn tab_palette(theme: Theme) -> (u32, u32)` returning
  (background, text) COLORREFs, both from `GetSysColor`
  (COLOR_WINDOW / COLOR_WINDOWTEXT under the active theme), with
  no hard-coded RGB constants.
- Font: `create_font` uses `CreateFontW` with CLEARTYPE_QUALITY,
  height = -MulDiv(effective_pt, dpi, 72) using the window's DPI
  (`GetDpiForWindow`); the ui module passes its DPI — if that
  plumbing is not present, take `pub fn create_font_for(&self,
  dpi: u32)`. Choose ONE shape and say which in a doc comment.
  Zoom: steps of 10 percentage points, range 50–200 (%); Ctrl++
  steps in, Ctrl+- steps out, Ctrl+0 resets to 100. Accelerator
  handling lives in the ui module; this module owns the state,
  clamping, effective-size computation (`size_pt * zoom_percent /
  100`, rounded, minimum 6pt effective), and the persistence
  contract: after any zoom change the ui module writes
  `zoom_percent` back through the settings module — state that
  contract in the `FontSettings` doc comment.
- Font lifetime: the list view does not own the HFONT. The ui
  module deletes the previous font after setting the new one with
  `WM_SETFONT`; document this on `create_font` so the caller cannot
  leak or double-free.

## Non-goals

Dark mode for dialogs and the options UI (later), high-contrast
themes (system colours already cover those), custom dark scrollbars
beyond the DarkMode_ themes, per-folder fonts, smoothing settings.

## Code rules

- Every `unsafe` block carries a one-line `// SAFETY:` comment.
- Theme application never panics and never blocks startup: every
  failure degrades to the light/default appearance.
- No hard-coded colour constants anywhere in the module.

## Pass criteria (checked at batch build)

- Compiles in the batch build with no new warnings.
- Device check later: toggling the Windows app theme while the app
  is open flips title bar and controls without a restart, and
  Ctrl++ / Ctrl+- / Ctrl+0 resize the list font and persist.
