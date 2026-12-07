# Spec: thumbs-large — large / extra-large thumbnail sizes

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (mechanical change to one module).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Extend `thumbs` (spec-thumbs.md) from the current 256 / 512 / 1024 px
buckets to the large and extra-large sizes the list view needs: a 1024
px thumbnail is visibly soft when the UI shows large icons, and the
preview-adjacent "extra large" view needs 2048 px. This is the size
set upstream Explorer++ added in 3edb0b1 (see the port checklist).

This spec amends spec-thumbs.md §Public API (`size_px` bucketing) and
§Production pipeline. Everything else in spec-thumbs.md stands.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/thumbs/mod.rs` — bucket table only (no API change)
- `src/thumbs/produce.rs` — bucket-aware scaling only
- `src/thumbs/cache.rs` — untouched (the key already includes
  `size_bucket`, so 2048 px entries key separately by construction)

No new crates, no new public API. `ThumbRequest.size_px` keeps its
meaning (target box in px, longest edge); only the internal bucketing
changes.

## Bucket rules

- Bucket set becomes **256 / 512 / 1024 / 2048**. Requested
  `size_px` rounds **up** to the next bucket; requests above 2048
  clamp to 2048 (never allocate a larger working bitmap); requests
  of 0 keep the existing behaviour (treat as 256 — do not change
  the current handling, whatever it is, and document it in a comment).
- Examples: 96 → 256, 300 → 512, 1024 → 1024, 1025 → 2048,
  5000 → 2048.
- Bucketing lives in exactly one place: a `pub(crate) fn
  bucket_for(size_px: u32) -> u32` in `mod.rs`. `produce.rs` calls
  it; nothing else hard-codes a bucket list. (If the current code
  inlines the list, move it into this function.)

## Production notes

- WIC scaling to 2048 px is the same code path as the smaller
  buckets (decode → scale → encode JPEG q80 to cache). No new codec
  handling.
- Memory guard: a 2048 px working bitmap is ~16 MiB BGRA. Workers
  produce one item at a time, so this is bounded; do not add a
  second decoded copy (no keeping both the source bitmap and the
  scaled bitmap alive past the scale call).
- Cache eviction (512 MiB cap, evict to 384 MiB) is unchanged. Note
  in a comment that 2048 px entries cost ~4× the bytes of 1024 px
  entries, so the effective entry count drops at the large sizes —
  that is expected, not a bug.

## Tests (code only — will be run later)

Pure-Rust unit tests in `mod.rs`: `bucket_for` boundary table
(255 → 256, 256 → 256, 257 → 512, 512 → 512, 513 → 1024,
1024 → 1024, 1025 → 2048, 2048 → 2048, 4096 → 2048, 0 → 256);
cache-key stability across the new bucket (same path+mtime+len at
2048 keys differently from the same file at 1024).

## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows with the rest of the crate.
- Same RAF folder as the spec-thumbs.md acceptance: a 2048 px
  request for every file returns a cached JPEG whose longest edge
  is 2048 px, and a second run serves it from cache (no
  re-extraction, `ThumbSource::Cached`).
