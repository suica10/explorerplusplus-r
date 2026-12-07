# Spec: preview — preview window (embedded JPEG at native size)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (UI-facing but mechanical; no invariants
that can corrupt other apps).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The preview pane: when the user selects a file, show its embedded
JPEG at native resolution — not the thumbnail bucket. For a
photographer's folder this is the point of the whole rewrite: the
embedded preview of a GFX RAF is 4000×3000, and the user checks focus
and framing from it without opening another app.

This is the **data supply plus a minimal standalone window**. The
list-view integration (which selection drives it, where the pane
docks) belongs to the UI pieces (P4/C-batch); this piece must work
alone: given a path, it can open a window showing the picture.

Depends on P1 (rawthumb) and P3 (thumbs cache conventions).

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/preview/mod.rs` — public API + native-JPEG supply
- `src/preview/window.rs` — Win32 preview window (display only)
- `src/lib.rs` — add `pub mod preview;` (keep other modules' lines)

Dependencies: std + the `windows` crate only (WIC for decode,
`Win32_UI_WindowsAndMessaging` / `Win32_Graphics_Gdi` for the
window). No image crates.

## Public API

```rust
pub struct PreviewData {
    /// Full-resolution JPEG in the thumbs cache dir, ready to display.
    pub cache_file: PathBuf,
    pub width: u32,
    pub height: u32,
    pub source: PreviewSource,
}

pub enum PreviewSource { EmbeddedJpeg, OriginalJpeg, WicDecode }

/// Resolve the native-size JPEG for a path, via the disk cache when
/// possible. Returns None when no image can be produced.
/// Never panics; any failure yields None.
pub fn preview_jpeg(path: &Path) -> Option<PreviewData>;

/// Minimal top-level window showing a cached JPEG file.
/// Created on the UI thread; the caller pumps messages as usual.
/// Esc or WM_CLOSE closes it; dropped handle destroys the window.
pub struct PreviewWindow { /* private */ }
impl PreviewWindow {
    pub fn open(cache_file: &Path, title: &str) -> std::io::Result<Self>;
    pub fn hwnd(&self) -> isize; // HWND as raw handle
}
```

## Supply pipeline (`mod.rs`, in order — first success wins)

1. **RAW files** (by `rawthumb::sniff`): `rawthumb::find_embedded_jpeg`
   → copy those exact bytes to the cache file (no re-encode: the
   embedded JPEG is already the preview). `source = EmbeddedJpeg`.
2. **JPEG files** (extension `.jpg`/`.jpeg`, case-insensitive, but
   verify SOI at byte 0 — never trust the extension alone): copy the
   file bytes to the cache file. `source = OriginalJpeg`.
3. **Other images** (png/bmp/gif/tif/webp if WIC has the codec): WIC
   decode → encode JPEG q90 at native size to the cache file.
   `source = WicDecode`.

Any failure at every step: return None (the UI keeps the thumbnail
view). Never panic; log nothing (no logging facade yet).

## Cache file and dimensions

- Same directory and sharding as spec-thumbs.md's cache
  (`%LOCALAPPDATA%\Explorer++R\thumbs`, first-2-hex-char sharding,
  atomic write via `<hex>.tmp-<pid>` then rename). Key: SHA-256
  (BCrypt via the `windows` crate, same as thumbs) over
  `canonical_path || mtime_unix || file_len || "full"` — the bucket
  token is the literal string `full`, so preview entries never
  collide with thumbnail buckets and the existing eviction pass
  covers them.
- A cache hit must validate mtime+len against the source file
  before serving (same rule as thumbs).
- `width` / `height` come from parsing the SOF segment of the
  cached JPEG. Provide `pub(crate) fn jpeg_dimensions(bytes: &[u8])
  -> Option<(u32, u32)>` in `mod.rs` (scan markers, SOF0/SOF1/SOF2
  only; no full decode). This is the same technique spec-thumbs.md
  prescribes for cache hits; keep the two implementations
  consistent and note any drift in a comment.

## Window (`window.rs`)

- Top-level overlapped window, title from `open`, initial size =
  image size clamped to 80% of the work area. WIC-decodes the JPEG
  once at open (BGRA bitmap held for the window's life); draws with
  `StretchDIBits` on `WM_PAINT`.
- Zoom: fit-to-window by default. Double-click or the `1` key
  toggles 100%. Mouse wheel steps 25% / 50% / 100% / 200% (clamp
  10%–800%). When zoomed past fit, dragging pans (plain offset, no
  scrollbars in v1).
- Keyboard: `Esc` closes; `+`/`-` zoom in/out one step.
- No file I/O on the UI thread past open: the bitmap is decoded
  once in `open`; `WM_PAINT` only blits.
- Every `unsafe` block carries a one-line `// SAFETY:` comment.
  No `unwrap()` / `expect()` on shell/WIC results in library code;
  on decode failure `open` returns `Err`.

## Non-goals

- Docking into the main window, selection tracking, slideshow,
  rotation, or editing — later UI pieces.
- Demosaicing fallback for RAW files without an embedded preview
  (returns None; see the decomposition table's deferred item).
- Zoom-to-cursor, scrollbars, or status bar — v1 keeps fit/100%/
  wheel/drag only.

## Tests (code only — will be run later)

Pure-Rust unit tests in `mod.rs`: `jpeg_dimensions` on a synthetic
minimal JPEG (SOF0 with known w/h) and on truncated/garbage inputs
(→ None); cache-key stability (same inputs → same file name;
mtime change → different name; `"full"` token keys differently
from bucket `1024` for the same file).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate.
- DSCF3229.RAF (the RAF golden from the repo's verification set):
  `preview_jpeg` returns the cached file byte-identical to the
  ExifTool golden (SHA-256 `119ef395…c058`), dimensions 4000×3000.
- Manual device check later: the window opens from a photographer
  folder, fit view is sharp, 100% shows real pixels.
