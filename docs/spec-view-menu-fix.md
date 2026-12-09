# Spec: view-menu-fix — View menu commands must actually change the view

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Neon (invariant-heavy — command dispatch + control state).

**Hard constraint: write code only. Do NOT run cargo build / cargo test.
The main side batch-builds everything later.**

## Bug (user-verified on the real machine, 2026-12-09)

The menu bar is attached and the View menu opens. Its radio/check
state even moves (the bullet sits on Thumbnails, the checks sit on
Show Hidden Files / Show File Extensions) — **but nothing in the
window changes**: the list stays in Details layout no matter what is
picked. The state layer moves; the control layer never follows.
Menu items that produce no visible effect are the bug, for every
item in the View menu.

## Fix requirements

For the **active tab of the active window**, each View menu command
must take effect immediately when chosen:

1. **View mode commands** (Details / List / Icons / Thumbnails):
   - Switch the list view control's style to match the mode:
     Details = report style with the configured columns;
     List = list style; Icons = icon style with the shell image
     list; Thumbnails = icon style with the large image list fed
     by the existing thumbnail service (thumbs module), exactly as
     spec-view.md / spec-ui-m1.md define the modes.
   - The mode value, the menu radio state, and the control style
     must never disagree after the command returns. If the style
     change needs a recreate of the control or a re-enumeration,
     do it inside the command handler — the user must see the new
     layout in the same click, with selection and scroll position
     preserved where the mode allows.
   - Persistence stays as already wired (folder_view_modes +
     settings.save()); this spec changes application, not storage.
2. **Show Hidden Files** toggle: flips the setting, updates the
   menu check, and **re-enumerates the active folder** so hidden
   items appear/disappear in the same click.
3. **Show File Extensions** toggle: flips the setting, updates the
   menu check, and refreshes the displayed names (re-enumeration
   is acceptable) in the same click.
4. **Refresh (F5)**: re-enumerates the active folder. ( believed
   working via keyboard; make the menu item call the same path so
   both are guaranteed identical.)

## Diagnosis hint (verify, don't assume)

The symptom — menu state moves, control doesn't — points at the
command handler updating settings + menu check state without
applying the style change to the list view (or applying it to a
stored field nothing reads). Find where spec-menus.md's single
dispatch entry routes the view-mode CommandIds and make the apply
step real. Do not add a second dispatch path.

## Non-goals

- No other menus in this spec (File/Edit/Go/Tools/Help are audited
  separately if the user reports them).
- No new view modes, no column changes (spec-view.md owns those).

## Code rules

- Every `unsafe` block carries a `// SAFETY:` comment.
- Deps: std + `windows` crate 0.58 only.

## Pass criteria

- Clicking each of Details / List / Icons / Thumbnails visibly
  re-layouts the list in the same click, and the menu bullet always
  matches what is on screen (report, per mode, what style bits /
  image list you set).
- Toggling Show Hidden Files makes a hidden file appear/disappear
  without restarting the app or changing folders.
- Toggling Show File Extensions changes the displayed names in
  place.
- Report lists the changed files with SHA-256 hashes, as usual.
