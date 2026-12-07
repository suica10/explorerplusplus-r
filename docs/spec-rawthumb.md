# Spec: rawthumb — RAW embedded-JPEG extraction

Implementer: Claude Sonnet seat (available until 2026-12-10).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Explorer++R's headline feature: fast RAW thumbnails. Most RAW files embed
a JPEG preview. Extracting it takes milliseconds; demosaicing takes
seconds. This module finds and extracts the largest embedded JPEG.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/rawthumb/mod.rs` — public API + format dispatch
- `src/rawthumb/raf.rs` — Fujifilm RAF parser
- `src/rawthumb/tiff.rs` — TIFF-based parser (DNG, CR2, NEF, ARW, …)
- `src/lib.rs` — `pub mod rawthumb;` (create if absent; keep `src/main.rs`
  untouched)

No new external crates: **std only** for this module.

## Public API

```rust
/// Byte range of an embedded JPEG inside the source file.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct JpegRange {
    pub offset: u64,
    pub len: u64,
}

/// Find the largest embedded JPEG preview in a RAW file.
/// Returns None for unsupported formats or when no valid JPEG exists.
/// Never panics; any malformed input yields None.
pub fn find_embedded_jpeg(path: &Path) -> Option<JpegRange>;

/// Convenience: read the JPEG bytes for a range previously returned.
pub fn read_jpeg(path: &Path, range: JpegRange) -> std::io::Result<Vec<u8>>;

/// Format sniff by magic bytes (not by extension):
/// Raf | Tiff | Unknown
pub enum RawKind { Raf, Tiff, Unknown }
pub fn sniff(path: &Path) -> RawKind;
```

## Format rules

### RAF (Fujifilm)

- Magic: first 16 bytes are ASCII `FUJIFILMCCD-RAW ` (note trailing space).
- Header fields are **big-endian**. The embedded JPEG (full preview) is
  located by two u32 BE fields: **offset at byte 0x54, length at byte 0x58**.
- Validate: range inside file, byte at offset is `0xFF 0xD8` (SOI).
- Return that range.

### TIFF-based (DNG / CR2 / NEF / ARW / generic TIFF)

Parse the TIFF structure by hand (both `II*\0` and `MM\0*`):

- Walk IFD0 and follow: Next-IFD chain, SubIFDs (tag 0x014A), and the
  thumbnail IFD (usually IFD1). Cap: at most 16 IFDs, at most 512 entries
  per IFD; all seeks bounds-checked against file length; all arithmetic
  in u64 with checked ops.
- JPEG candidates:
  1. Any IFD whose Compression (tag 0x0103) is 6 or 7 and whose strip
     data (StripOffsets 0x0111 / StripByteCounts 0x0117, single strip)
     starts with `0xFF 0xD8` — the strip bytes form a complete JPEG.
  2. JPEGInterchangeFormat (tag 0x0201) + JPEGInterchangeFormatLength
     (tag 0x0202) thumbnail ranges.
- Validate each candidate: SOI at start, `0xFF 0xD9` (EOI) at end.
- Return the **largest** valid candidate by byte length.
- Ignore MakerNotes entirely in v1.

### Out of scope

- CR3 (ISO-BMFF): `sniff` may return Unknown; extraction returns None.
- Demosaicing, EXIF parsing, JPEG decoding (caller's job).

## Robustness requirements

- No `unwrap()`/`expect()` on data derived from file contents; no
  indexing that can panic on adversarial input. This parser will run on
  arbitrary user files — treat input as hostile.
- Reading strategy: open the file, read the first 64 KiB for sniffing;
  use `Seek`+small reads for IFD walking; never load the whole RAW file
  into memory in `find_embedded_jpeg`.

## Tests (code only — will be run later, do not run them)

Unit tests in each module building **synthetic in-memory fixtures**
(write temp files): minimal RAF header with a tiny valid JPEG at the
declared offset; minimal little-endian TIFF with one Compression=7 strip
JPEG and one 0x0201 thumbnail, asserting the larger one wins; truncated
and garbage inputs asserting None (no panic).

## Acceptance (verified later by Muse, not by implementer)

- Extraction matches `exiftool -b -JpgFromRaw` / `-PreviewImage` output
  byte-for-byte on real RAF (GFX) and NEF files.
- Fuzz-ish smoke: 1,000 random/truncated files → no panics.
