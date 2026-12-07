# Explorer++R — Plan

## Concept (decided 2026-12-07)

- Rust rewrite (clean-room) of an Explorer++-class file manager for Windows.
- Headline feature: **fast thumbnails**, especially **RAW files via
  embedded-JPEG extraction** (no demosaic on the thumbnail path).
- Audience: photographers and other image-heavy users first; general
  file-manager users second.

## Measured basis

See `benchmark-report.md` (in the parent research folder, to be moved
here): a windows-rs probe vs Explorer++ 1.4.0 on the same machine —
exe 0.26 MB vs 4.10 MB (size-optimised), idle working set 18.0 MB vs
27.2 MB. Shell enumeration speed is shell32-bound and does not improve
with language choice; the rewrite case rests on binary size, memory
safety, concurrency for thumbnails, and release/CI simplicity — not on
raw listing speed.

## Module map (implementation units)

1. `shell` — IShellFolder enumeration, display names, icons (SHGetFileInfo /
   IThumbnailCache), context menus (later), IFileOperation for copy/move.
2. `thumbs` — thumbnail pipeline: worker pool, priority queue
   (visible items first), disk cache keyed by (path, mtime, size).
3. `rawthumb` — embedded-JPEG extraction per format:
   - RAF (Fujifilm): header carries JPEG offset/length.
   - TIFF-based (CR2, NEF, ARW, DNG): walk IFDs, take the largest JPEG stream.
   - CR3: ISO-BMFF boxes (later).
   Fallback chain: embedded JPEG → Shell thumbnail → (optional) demosaic.
4. `ui` — main window, tabs, list view, address bar, tree (later).
5. `core` — settings, favourites, filters.

## Milestones

- **M0** — repo, CI (Windows build + release like NoBeggingCal's), spec docs.
- **M1** — single window listing a folder via Shell API; icons; navigation.
- **M2** — thumbnail pipeline + RAW embedded-JPEG extraction (RAF first —
  the maintainer shoots Fujifilm GFX), cache, parallel workers.
- **M3** — tabs, file operations (IFileOperation), context menu.
- **M4** — first public release (0.1.0).

## Working method

Spec by Muse → implementation by coding agents (module = assignment
boundary, one owner per file) → verification against spec by Muse.

## Upstream policy

- Explorer++R **shadows upstream Explorer++**: new upstream features and
  fixes are tracked and ported promptly (the maintainer's words: chase
  them relentlessly). Upstream is the behaviour reference; this repo
  keeps a per-release port checklist in docs/.
