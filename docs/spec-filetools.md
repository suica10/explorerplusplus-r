# Spec: filetools — split / merge / destroy file utilities (logic)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

The logic core of the classic file utilities: split a large file into
numbered parts with a verifiable manifest, merge parts back with hash
verification, and securely delete a file by overwriting it first. Dialogs live in spec-dialogs.md; this module is logic only.

## Deliverables

- `src/fileops/filetools.rs` — split / merge / destroy, public API
- `src/fileops/sha256.rs` — in-module SHA-256 (see below)
- `src/fileops/mod.rs` — add `pub mod filetools; pub mod sha256;`

Dependencies: std + `windows` crate 0.58 (feature
`Win32_Security_Cryptography` for `BCryptGenRandom`). **No crypto
crates** — SHA-256 is implemented in `sha256.rs`.

## Common shape

```rust
pub const CHUNK: u64 = 64 * 1024; // every op works in 64 KiB chunks

/// Progress callback: (done_bytes, total_bytes). Returning false
/// cancels at the next chunk boundary (op returns Cancelled).
pub type Progress<'a> = &'a mut dyn FnMut(u64, u64) -> bool;

#[derive(Debug)]
pub enum FileToolsError {
    Io(std::io::Error), Cancelled, BadManifest(String),
    HashMismatch { part: u32 }, Refused(String),
}
```

## (a) Split

```rust
pub struct SplitPlan { pub part_count: u32, pub part_sizes: Vec<u64> }
pub fn plan_split(total: u64, part_size: u64) -> SplitPlan; // pure
pub fn split(src: &Path, dest_dir: &Path, part_size: u64, progress: Progress)
    -> Result<PathBuf, FileToolsError>;
```

- Part files: `<name>.001`, `<name>.002`, … (3 digits, more if the
  count needs them) in `dest_dir`. Manifest `<name>.eppr-manifest`
  (plain text, `key=value`): `name`, `total_size`, `part_size`,
  `part_count`, `sha256` (whole file), then `part.N=<sha256 hex>`
  per part. `split` returns the manifest path.
- `part_size` > 0, need not be a multiple of CHUNK; last part takes
  the remainder. Total = 0 → zero parts, manifest only (document it).
- On cancel or I/O error mid-split: delete this call's parts and
  any partial manifest, then return the error.

## (b) Merge

```rust
pub fn merge(manifest: &Path, dest: &Path,
             progress: Progress) -> Result<(), FileToolsError>;
```

- Parse the manifest (missing/extra keys, bad numbers →
  `BadManifest`). Locate parts next to the manifest.
- **Verify before writing output**: hash every part against its
  manifest line (`HashMismatch { part }` on first failure); only then
  stream parts into `<dest>.tmp-<pid>` (same directory), verify the
  combined hash, and rename over `dest` (replacing an existing file
  only at this final rename). Any failure/cancel deletes the temp —
  **no partial output ever appears at `dest`**.
- Progress totals the combined part size; hashing reports over the
  first half of the range, writing over the second (document it).

## (c) Destroy (secure delete)

```rust
pub struct DestroyOptions { pub zero_pass: bool, pub random_pass: bool,
                            pub recursive: bool }
pub fn destroy(path: &Path, opts: &DestroyOptions,
               progress: Progress) -> Result<(), FileToolsError>;
```

- Refusals (`Refused`, checked before touching anything): folder
  without `recursive`; path inside the Windows dir or Program Files
  (`%WINDIR%` / `%ProgramFiles%` / `%ProgramFiles(x86)%`, compared
  as canonicalised prefixes); path does not exist.
- Per file: open read/write, run enabled passes in order (zeros,
  then random from `BCryptGenRandom` /
  `BCRYPT_USE_SYSTEM_PREFERRED_RNG`), chunk by chunk, `flush` +
  `sync_all` per pass, then truncate to 0 and delete. `recursive`:
  files deepest-first, then remove folders; progress total = sum of
  file sizes computed up front.
- Cancel between chunks stops before the delete step: the file is
  left in place (partially overwritten), `Cancelled` returned —
  document that a cancelled destroy is NOT a completed destroy.


## sha256.rs

- Standard FIPS 180-4 SHA-256: `Sha256` struct with `update(&mut
  self, data: &[u8])` / `finalize(self) -> [u8; 32]`, plus
  `sha256_hex(data: &[u8]) -> String`. Streaming (chunk-wise, files
  never loaded whole).
- Unit tests (code only) must include the standard vectors: `""` →
  e3b0c442…b855, `"abc"` → ba7816bf…15ad, the 56-byte `"abcdbcde…"`
  message → 248d6a61…06c1, and a two-part update = one-shot case.

## Tests (code only)

Pure functions unit-tested without disk: `plan_split` (exact
multiples, remainder, total 0, part_size > total), manifest
serialise/parse round-trip, SHA-256 vectors above.

## Code rules

- Every `unsafe` block (BCryptGenRandom) carries a one-line
  `// SAFETY:` comment. No `unwrap()` on I/O results.
- All file I/O goes through the CHUNK loop so progress + cancel
  behave identically in all three operations.

## Pass criteria (checked at batch build + device check)

- Split a >1 GiB file, merge it back: byte-identical (whole-file
  hash matches), including with one part corrupted first (merge
  must refuse, leaving no output).
- Destroy on a test file: file gone; a raw disk viewer shows the
  former clusters no longer hold the original content pattern.
