# Spec: thumbs — parallel thumbnail pipeline with disk cache

Implementer: Claude Sonnet seat (available until 2026-12-10).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R's headline feature. Given many file paths, produce thumbnails
fast: all CPU cores working in parallel, visible items first, results
cached on disk so a second visit is instant. RAW files get their
thumbnail from the embedded JPEG (see `spec-rawthumb.md`), never from
demosaicing on this path.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/thumbs/mod.rs` — public API + service
- `src/thumbs/cache.rs` — disk cache (keying, read/write, eviction)
- `src/thumbs/worker.rs` — worker pool + priority queue
- `src/thumbs/produce.rs` — per-file thumbnail production
- `src/lib.rs` — add `pub mod thumbs;` (keep other modules' lines)

Dependencies: std + the `windows` crate only (WIC for JPEG decode/scale:
add features `Win32_Graphics_Imaging`, `Win32_System_Com_StructuredStorage`
if needed). No image crates — binary size is a feature.

## Public API

```rust
pub struct ThumbRequest {
    pub path: PathBuf,
    /// Target box in px (longest edge). Bucketed to 256 / 512 / 1024.
    pub size_px: u32,
    /// Lower runs sooner. UI passes viewport distance (visible = 0).
    pub priority: u32,
}

pub struct ThumbResult {
    pub path: PathBuf,
    /// JPEG file in the disk cache, ready for the UI to decode/display.
    pub cache_file: PathBuf,
    pub width: u32,
    pub height: u32,
    pub source: ThumbSource,
}

pub enum ThumbSource { EmbeddedJpeg, Shell, WicDecode }

pub struct ThumbService { /* private */ }
impl ThumbService {
    /// Spawns `workers` threads (0 = CPU core count). Cache dir:
    /// %LOCALAPPDATA%\Explorer++R\thumbs (created on demand).
    pub fn new(workers: usize) -> std::io::Result<Self>;
    /// Non-blocking submit. Results arrive on the channel returned by
    /// `results()`. Re-submitting a path replaces its pending priority.
    pub fn submit(&self, req: ThumbRequest);
    /// Drop all pending work tagged with an older generation
    /// (UI bumps generation on folder change; stale work is discarded).
    pub fn set_generation(&self, gen: u64);
    pub fn results(&self) -> std::sync::mpsc::Receiver<ThumbResult>;
}
```

## Production pipeline (per item, in `produce.rs`)

Fallback order — first success wins:

1. **RAW files** (by `rawthumb::sniff`): `rawthumb::find_embedded_jpeg`
   → decode that JPEG with WIC → scale to bucket → encode JPEG q80 to cache.
2. **Shell**: `IShellItemImageFactory::GetImage` at bucket size
   (flags: `SIIGBF_BIGGERSIZEOK | SIIGBF_THUMBNAILONLY` — if
   THUMBNAILONLY fails, retry without it) → encode to cache.
3. **Direct decode** for plain images (jpg/png/bmp/gif/tif/webp if WIC
   has the codec): WIC decode → scale → encode.

Any failure at every step: no result is emitted for that item (UI shows
the shell icon instead). Never panic; log nothing (no logging facade yet).

## Cache (`cache.rs`)

- Key: SHA-256 (implement a compact SHA-256 in-module or use the
  `windows` BCrypt API — choose BCrypt via the `windows` crate to avoid
  hand-rolled crypto) over `canonical_path || mtime_unix || file_len ||
  size_bucket`. File name: `<hex>.jpg` in the cache dir, sharded by the
  first 2 hex chars.
- A cache hit must validate mtime+len against the source file before
  serving (stat is cheap; stale thumbnails are bugs).
- Eviction: when total cache size exceeds 512 MiB, delete oldest-mtime
  files until under 384 MiB. Runs inside the worker loop, at most once
  per service start and then when the cap is crossed.
- Writes are atomic: write `<hex>.tmp-<pid>` then rename.

## Workers (`worker.rs`)

- Priority queue ordered by (generation desc, priority asc, submit order).
  Use `Arc<Mutex<BinaryHeap>>` + `Condvar` (std only).
- Each worker holds its own COM apartment (reuse `shell::com::ComGuard`).
- Results sent on one shared mpsc channel; `ThumbService::results()`
  hands out the receiver exactly once (document behaviour on 2nd call).

## Tests (code only — will be run later)

Pure-Rust unit tests: bucket rounding, priority ordering with a fake
producer seam (trait `Producer` so tests can stub production), cache key
stability (same inputs → same file name; mtime change → different name),
eviction selection on synthetic file lists.

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate.
- 500 RAF files (GFX) in one folder: all thumbnails produced via
  EmbeddedJpeg, second run served from cache with zero re-extraction.

## Clarification (2026-12-07, confirmed)

On a cache hit, `ThumbSource` is `Cached` (a dedicated variant — add it
to the enum). The sidecar-file approach is NOT used: the cache holds no
second file per entry. `width` / `height` on a cache hit are filled by
parsing the SOF segment of the cached JPEG itself; this is exact and is
the formal behaviour (it matches the implementer's provisional choice,
now adopted).
