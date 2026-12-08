# Spec: rawthumb-cr3 — CR3 (ISO-BMFF) embedded-JPEG extraction

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy; a wrong offset reads raw sensor
data as JPEG).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Extend `rawthumb` (spec-rawthumb.md) to Canon CR3, the one major RAW
format v1 explicitly left out. CR3 is an ISO-BMFF container, not TIFF:
the embedded preview JPEG is located through the `moov` box's sample
tables, not an IFD. Same headline promise as RAF: the preview in
milliseconds, no demosaicing.

This spec supersedes the "CR3: out of scope" note in spec-rawthumb.md.
`sniff` gains a `Cr3` variant; `find_embedded_jpeg` dispatches to this
module for CR3 files.

## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/rawthumb/cr3.rs` — CR3 parser (new)
- `src/rawthumb/mod.rs` — dispatch: `RawKind::Cr3` → `cr3::find_jpeg`;
  add `Cr3` to the `RawKind` enum (keep `Raf | Tiff | Unknown` order
  and values otherwise unchanged)
- `src/rawthumb/raf.rs`, `src/rawthumb/tiff.rs` — untouched

No new external crates: **std only** for this module.

## Public API (additions)

```rust
/// In cr3.rs. Returns the byte range of the largest valid embedded
/// JPEG preview, or None. Never panics; malformed input yields None.
pub fn find_jpeg(path: &Path) -> Option<JpegRange>;
```

`JpegRange` is the struct from spec-rawthumb.md. `find_embedded_jpeg`
must return the same range this function returns for a CR3 file.

## Format rules

### Container walk (all sizes big-endian, all arithmetic checked u64)

- A box is: u32 size, 4-byte type; size == 1 means a u64 largesize
  follows; size == 0 means "to end of file" (only legal as the last
  top-level box). Cap the walk at 4096 boxes; every seek is
  bounds-checked against the file length; a truncated or inconsistent
  box ends the walk (return what was found so far, or None).
- `sniff` returns `Cr3` when the file starts with a box of type
  `ftyp` whose major brand is `crx`. ISO-BMFF layout: bytes 0..4 are
  the box size, so `ftyp` is at bytes 4..8 and the major brand `crx`
  at bytes 8..12. (An earlier draft of this spec wrote 8..12 /
  12..16 — off by 4; the implementation correctly used the standard
  layout.) Otherwise fall through to the existing RAF/TIFF sniffing.
- `uuid` boxes (extended type) are skipped, never parsed.

### Primary route — sample tables in `moov`

- Find the top-level `moov` box. Inside it, enumerate each `trak`
  box. For each track, read `mdia/hdlr` (handler type, 4 bytes at the
  fixed offset inside the `hdlr` body) and `mdia/minf/stbl`:
  - `stsd` — sample entry type (first 4 bytes of each entry). The
    preview track is the one whose sample entry is a JPEG type
    (`jpeg`); the raw-data track (`CRAW` / `crx` entry) is never a
    candidate.
  - `stco` (32-bit chunk offsets) or `co64` (64-bit chunk offsets),
    and `stsz` (sample sizes; either one size for all samples, or a
    per-sample table). Pair chunk offsets with sample sizes to get
    candidate byte ranges. Cap: at most 1024 chunks per track, at most
    16 tracks.
- Validate each candidate: range inside the file, byte at offset is
  `0xFF 0xD8` (SOI), byte at offset+len-1 is `0xFF 0xD9` (EOI),
  and the range contains at least one SOF marker (`0xFF 0xC0/0xC1/
  0xC2`) before the EOI. Return the **largest** valid candidate.
- If no track has a `jpeg` sample entry, the primary route yields
  nothing — do not guess a track by index.

### Fallback route — `mdat` scan

Only when the primary route yields nothing:

- Scan the top-level `mdat` box for `0xFF 0xD8` … `0xFF 0xD9` runs.
  A run is a candidate only if it contains a SOF marker and its length
  is at least 4 KiB (smaller runs are sensor-data false positives).
  Return the largest valid candidate, else None.
- Never scan the whole file as a byte stream: the scan is confined to
  `mdat` ranges found by the box walk.

### Out of scope

- CRX raw data decoding, demosaicing, EXIF parsing, JPEG decoding
  (caller's job, as in v1).
- CR2 (TIFF-based) — already covered by the TIFF parser.

## Robustness requirements

- Same rules as spec-rawthumb.md: no `unwrap()`/`expect()` on
  file-derived data; no indexing that can panic on adversarial input.
- Reading strategy: open the file, read the first 64 KiB for sniffing;
  use `Seek` + small reads for box walking and table reads; never load
  the whole RAW file into memory in `find_jpeg`.

## Tests (code only — will be run later, do not run them)

Unit tests in `cr3.rs` building **synthetic in-memory fixtures**
(write temp files): a minimal BMFF file (`ftyp crx` + `moov` with one
track, `jpeg` sample entry, `stco`/`stsz` pointing at a tiny valid
JPEG) asserting the exact range is returned; a file whose only JPEG
candidate is in the raw track asserting None; truncated box headers,
`size == 0` mid-file, and garbage inputs asserting None (no panic).

## Acceptance (verified later by Muse, not by implementer)

- Extraction matches `exiftool -b -JpgFromRaw` output byte-for-byte on
  a real CR3 file (test file to be supplied by Muse at batch
  verification, same arrangement as the RAF golden).
- Fuzz-ish smoke: 1,000 random/truncated files → no panics.
