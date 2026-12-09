# Spec: thumbs-flicker-fix — Thumbnails view must not flicker while idle

Implementer: Ember (free route) — apply to the Ember tree
`~/explorerplusplus-r-ember` on the Mac mini.
Audit: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy — redraw/invalidation discipline).

**Hard constraint: write code only. Do NOT run cargo build / cargo test.
The main side batch-builds everything later.**

## Bug (user-verified on the real machine, 2026-12-09)

On the 9th-judgment exe (1,118,720 B, view-menu fix included) the
View menu finally works and thumbnails render — **but the Thumbnails
view flickers continuously while idle**: with no user input, no folder
change and no scrolling, the display keeps flashing/redrawing without
stopping. The symptom is "Thumbnails 表示中、操作していないのに
ちらつき続ける". A view that never settles is the bug, whatever its
cause.

## Fix requirements

**Diagnose first, then fix.** The four suspects below are the places
to check, in this order. Report which one it actually was (file +
line + the mechanism) — do not guess and patch all four blindly.

1. **Per-result whole-control invalidation.** The window/view host
   that drains `ThumbService::results()` (spec-thumbs.md) must update
   **only the item whose thumbnail arrived** — set its image index
   and redraw that item's rectangle only (`LVM_SETITEM` /
   `RedrawItems` for the affected range). It must never call
   `InvalidateRect` / `RedrawWindow` / `UpdateWindow` on the whole
   listview per result, and never re-enumerate the folder per result.
   Results arriving in a burst must be coalesced: collect the
   pending results, apply all image-index updates, then redraw once.
   How to confirm: with all thumbnails already cached (second visit
   to the same folder), the flicker must be gone if this was the
   cause; if it persists with zero new results, the cause is below.
2. **Double-buffering.** The listview must be created with
   `LVS_EX_DOUBLEBUFFER` set, and the extended style must survive
   `apply_view_mode` in `src/ui/view.rs` (the view-menu fix rewrites
   the `LVS_TYPEMASK` style bits — verify the extended-style word is
   untouched by that path, and re-assert the flag after a mode switch
   if the control recreates anything). No flicker fix may depend on
   the comctl32 version: the exe has no manifest and runs v5.82.
3. **Watcher re-enumeration loop.** A `Refresh` from the watcher
   (spec-shell-watcher.md) re-enumerates the folder, and
   re-enumeration re-submits the thumbnail queue. If any step in
   that chain fires on thumbnail cache writes, the loop never ends:
   generate → cache write → watcher event → re-enumerate → resubmit
   → generate … The cache dir is `%LOCALAPPDATA%\Explorer++R\thumbs`
   (outside the watched folder in the normal case), so first verify
   whether the watched folder actually contains the cache dir or any
   path the thumbnail pipeline writes. If a loop exists, break it at
   the cheapest joint: watcher events for paths under the cache dir
   are ignored, and a `Refresh` must not re-submit thumbnails for
   items whose cache entries are already valid (generation bump
   discards pending work only — it must not discard finished work).
4. **Session-save timer.** The session saver runs on `WM_TIMER`
   (`SESSION_TIMER_ID = 0xE550`, 500 ms debounce, spec-session.md).
   Its handler must be save-only: no repaint, no re-enumeration, no
   view refresh, and it must not restart on every thumbnail result.
   Verify the timer cannot fire a redraw while the view is idle.

## Non-goals

- No new view modes, no column changes, no cache-format changes.
- No application-manifest embedding (comctl32 v6) in this spec —
  that is a separate decision; this fix must work on v5.82 as-is.
- No change to thumbnail production itself (spec-thumbs.md owns
  that); this spec owns only how results reach the screen.

## Code rules

- Every `unsafe` block carries a `// SAFETY:` comment.
- Deps: std + `windows` crate 0.58 only.

## Pass criteria

- Idle Thumbnails view with all thumbnails cached shows **no
  visible flicker** over a 10-second observation (user retest on the
  real machine is the final gate).
- Code-level, checkable without the machine: no whole-control
  invalidation call on the thumbnail-result path; `LVS_EX_DOUBLEBUFFER`
  set at listview creation and preserved across view-mode switches;
  watcher `Refresh` does not re-submit thumbnails for already-cached
  items; the session-timer handler touches no UI.
- Report the diagnosed cause, the changed files with SHA-256 hashes,
  and which of the four suspects it was, as usual.
