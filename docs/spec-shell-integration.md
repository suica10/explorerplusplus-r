# Spec: shellint — registering Explorer++R with Windows (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**

## Purpose

Let the user make Explorer++R part of their Windows shell: an
"Open with Explorer++R" entry on folder context menus, and optionally
the default handler for opening folders. All of it per-user (HKCU),
all of it reversible to the byte, and none of it ever happens without
an explicit click in the options dialog.

## Deliverables

- `src/core/shellint.rs` — everything below
- `src/core/mod.rs` — add `pub mod shellint;` (keep other lines)

Dependencies: std + `windows` crate 0.58 (features
`Win32_System_Registry`, `Win32_UI_Shell`). No other crates. Registry
access goes through the `windows` crate (RegCreateKeyExW etc.) or
`RegGetValueW`-style calls — do not shell out to `reg.exe`.

## Public API

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum Integration { ContextMenu, DefaultManager }

#[derive(Clone, PartialEq, Eq, Debug)]
pub enum IntegrationState { Enabled, Disabled, Partial }

/// Idempotent: enabling an already-enabled integration whose stored
/// values match what we would write is a no-op Ok(()).
pub fn enable(kind: Integration) -> std::io::Result<()>;
/// Removes exactly the keys/values recorded in the manifest (below).
/// Missing keys are fine (already gone); still Ok(()).
pub fn disable(kind: Integration) -> std::io::Result<()>;
/// Compares the live registry against the manifest: Enabled only if
/// every recorded value is present and equal.
pub fn state(kind: Integration) -> IntegrationState;
```

## What gets written (the complete write set — nothing else)

Command lines use the current exe path (`std::env::current_exe`),
quoted: `"<exe>" "%1"`.

(a) **ContextMenu** (folders):
- `HKCU\Software\Classes\Directory\shell\ExplorerPlusPlusR`
  — default value `Open with Explorer++R`, `Icon` = `"<exe>",0`
- `...\ExplorerPlusPlusR\command` — default value = command line
- Same pair under `HKCU\Software\Classes\Drive\shell\ExplorerPlusPlusR`.

(b) **DefaultManager**: the same verb+command pair written as the
`(default)` verb under each of
`HKCU\Software\Classes\Directory\shell`,
`HKCU\Software\Classes\Drive\shell`,
`HKCU\Software\Classes\Folder\shell`
— i.e. set the key's default value to `ExplorerPlusPlusR` after
creating the verb keys as in (a) (Folder gets its own verb pair too),
so Explorer++R becomes the shell's Open handler for folders. HKCU
`Software\Classes` overrides the machine registration for this user
only; no HKLM writes, ever. Pre-existing default-verb values are
recorded in the manifest before being overwritten and restored by
`disable`.

## The manifest (reversibility contract)

- Before the first write of an `enable`, record in
  `shellint-manifest.txt` in the settings directory (next to the
  config file, spec-settings.md): every key path touched, every value
  name + the value that was there before (or `ABSENT`), and the value
  we wrote. One integration per section, plain `key=value` lines.
- `disable` deletes/restores strictly from the manifest: keys we
  created are deleted (the key itself only if we created it and it is
  now empty), values we overwrote are restored to their prior data,
  values that were `ABSENT` are deleted. After a successful disable
  the manifest section is removed.
- If the manifest is missing but `state` reports Partial, `disable`
  still removes the well-known verb keys from the write set above
  (they are ours by name) and reports Ok.
- Manifest writes are atomic (temp file + rename), like settings.

## Invariants (why this is Neon)

1. **Never called at startup, never silent.** The only caller is the
   options dialog's enable/disable actions. No auto-repair: if
   `state` is Partial, show it; do not "fix" it behind the user.
2. HKCU only. Any code path that would open HKLM is a bug.
3. `enable` is idempotent and read-before-write: values already equal
   to ours are not rewritten and not re-recorded in the manifest.
4. A failure half-way through `enable` rolls back what this call
   wrote (using the in-memory record), then returns Err.
5. The exe path is re-read on each `enable`; `state` compares against
   the *recorded* command, so moving the exe shows Partial (stale
   path) rather than Enabled — that is intended.

## Implementation requirements

- Registry helpers (create/open key, get/set/delete value, delete
  key) as small private functions over the `windows` crate, each
  `unsafe` block with a one-line `// SAFETY:` comment; handles closed
  via an RAII wrapper.
- String values are REG_SZ, written with their NUL terminator
  included in the byte count.
- `state` performs reads only — it must not create keys (open with
  read access, treat "not found" as absent).

## Non-goals

File-type associations (only folders/drives), context menu entries
on files, "Open with" (the shell's own list) registration, protocol
handlers, elevating to admin for any of this, MSI/installer work.

## Pass criteria (checked at batch build + device check)

- Enable ContextMenu → entry appears on folder/drive menus and
  opens Explorer++R at that folder; disable → entry gone, registry
  back to its prior state (verified against a before/after export).
- Enable DefaultManager → double-clicking a folder in Explorer
  opens Explorer++R; disable restores the previous default verb.
