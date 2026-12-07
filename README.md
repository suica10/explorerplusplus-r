# Explorer++R

[日本語](README.ja.md)

A file manager for Windows, rewritten in Rust — inspired by
[Explorer++](https://github.com/derceg/explorerplusplus), built for
people whose folders are full of photos.

## Why

Explorer++ is a great file manager, but two things hurt if you work
with photos:

- **Thumbnails are slow.** Open a folder with a few hundred RAW files
  and you wait.
- **RAW files are second-class.** No fast preview unless the OS has a
  codec for your camera.

Explorer++R attacks exactly that:

- **Parallel thumbnail generation** across all CPU cores, with a
  persistent cache — thumbnails are the headline feature, not an
  afterthought.
- **RAW thumbnails from the embedded JPEG.** Most RAW formats
  (RAF, CR2/CR3, NEF, ARW, …) carry a JPEG preview inside the file.
  Extracting it takes milliseconds; demosaicing takes seconds.
  Explorer++R extracts, scales and caches — no codec packs, no waiting.
- **Small, static, single-binary** Rust build (measured: a comparable
  Rust shell-listing probe is ~15× smaller than Explorer++'s exe and
  idles with roughly 2/3 the memory — see the benchmark notes in
  `docs/`).

## Status

Project start (2026-12-07). The plan, module map and benchmark data
live in `docs/`. First milestone: a tabbed window that lists a folder
through the Shell API, with the thumbnail pipeline already in place.

## Relationship to Explorer++

Explorer++R is a clean-room rewrite in Rust: behaviour and ideas are
inspired by Explorer++, no C++ code is copied. Explorer++ is actively
maintained by David Erceg — if you want the original, use the
original.

## License

GPL-3.0. See `LICENSE`.
