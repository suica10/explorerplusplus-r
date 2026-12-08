# Spec: bookmarks — bookmark tree, CRUD and toolbar model (core)

Implementer: Claude Sonnet seat (available until 2026-12-10).
Recommended tier: Hydrogen (light/mechanical).
**Hard constraint: write code only. Do NOT run cargo build / cargo test /
any compiler. All code is built later in one batch by Muse.**
## Purpose

The user's bookmark tree: named shortcuts to folders, organised in
bookmark folders, shown in a toolbar and a menu. Model and persistence
only; the toolbar renders what `toolbar_items()` derives.
## Deliverables (repo layout, crate `explorerplusplus-r`)

- `src/core/bookmarks.rs` — public API below, model, parser, serializer
- `src/core/mod.rs` — add `pub mod bookmarks;` (keep other modules'
  lines, including `settings` and `session`)

Dependencies: std only. Reuse the escaping and line-parsing helpers
from `settings` (pub(crate) there, as spec-session.md does); no second
parser, no `windows` crate calls in this module.
## Storage

- Own file `bookmarks.ini`, beside the settings file: same directory as
  `settings::config_path()` (same rule as spec-session.md's `session.ini`).
  Same INI format, escaping, and atomic save (temp + rename).
- Flat preorder encoding. First line `count=<n>`; then per node, in preorder
  (a folder immediately followed by its children): `node.<i>.depth`
  (0 = top level), `node.<i>.kind` (`bookmark` | `folder`), `node.<i>.name`,
  and for bookmarks only `node.<i>.path`. Rebuilt from the depth sequence.
## Data model and node addressing

```rust
pub enum BookmarkNode {
    Bookmark { name: String, path: PathBuf },
    Folder { name: String, children: Vec<BookmarkNode> },
}
pub struct Bookmarks { pub roots: Vec<BookmarkNode> }
```

Nodes are addressed by **index paths**: `&[usize]`, one child index per
level — `&[2, 0]` is the first child of the third top-level node. The
empty path `&[]` addresses the invisible root (the `roots` list) and is
the only legal parent that is not a Folder. Index paths are positional,
not stable IDs: callers must not cache them across mutations, which may
renumber later siblings.
## Public API

```rust
pub enum BookmarkError { InvalidNode, NotAFolder, EmptyName, Cycle }

impl Bookmarks {
    pub fn load() -> Bookmarks;                 // never fails, see below
    pub fn save(&self) -> std::io::Result<()>;
    pub fn node(&self, at: &[usize]) -> Option<&BookmarkNode>;
    pub fn add_bookmark(&mut self, parent: &[usize], name: &str, path: &Path)
                        -> Result<Vec<usize>, BookmarkError>;
    pub fn add_folder(&mut self, parent: &[usize], name: &str)
                      -> Result<Vec<usize>, BookmarkError>;
    pub fn remove(&mut self, at: &[usize]) -> Option<BookmarkNode>;
    pub fn rename(&mut self, at: &[usize], new_name: &str)
                  -> Result<(), BookmarkError>;
    pub fn set_path(&mut self, at: &[usize], new_path: &Path)
                    -> Result<(), BookmarkError>;
    pub fn move_node(&mut self, from: &[usize], to_parent: &[usize],
                     to_index: usize) -> Result<Vec<usize>, BookmarkError>;
    pub fn find_by_path(&self, path: &Path) -> Option<Vec<usize>>;
    pub fn toolbar_items(&self) -> Vec<ToolbarItem>;
}

/// The view the toolbar binds to: top-level nodes only. A folder
/// carries its children (recursively, same shape) for its dropdown.
pub enum ToolbarItem {
    Bookmark { name: String, path: PathBuf, node: Vec<usize> },
    Folder { name: String, node: Vec<usize>, children: Vec<ToolbarItem> },
}
```
## Implementation requirements

- `add_*` appends as the parent's last child and returns the new node's
  index path. Names are trimmed; an empty-after-trim name is `EmptyName`.
  Duplicate names and duplicate paths are allowed — the path, not the
  name, is what a bookmark means. `set_path` is valid only on a Bookmark;
  on a Folder it is an error (pick the variant that reads correctly).
- `move_node` is the drag-and-drop primitive: remove `from`, then insert
  it under `to_parent` at `to_index`. When source and destination share a
  parent, `to_index` is interpreted AFTER the removal (moving a node onto
  its own position is a no-op). `to_index` past the end clamps to append.
  Moving a folder into itself or a descendant is `Cycle`; any error leaves
  the tree unchanged (validate first, mutate second). Toolbar drag-reorder
  is expressed purely as `move_node` calls — no separate reorder API.
- Load tolerates everything, mirroring spec-settings.md: missing file =
  empty tree; a depth jumping by more than one level is clamped to
  parent+1; a node with an unknown kind or a bookmark without a path is
  skipped (its would-be children reattach at the clamped depth); more than
  4096 nodes truncates the rest. Never panic; log prefixed `bookmarks:`.
- Document on `save` that the UI saves immediately after every
  successful mutation — bookmarks are small, no debounce (contrast
  spec-session.md's SessionSaver).
## Code rules

- No `unsafe` in this module (so no `// SAFETY:` comments arise). No
  `unwrap`/`expect` on I/O, parsing, or index-path paths; an out-of-range
  index path is an error or None, never a panic.
## Tests (code only)

Pure-Rust unit tests: serialize → parse round-trip of a nested tree;
add/remove/rename/set_path happy and error paths; `move_node` within
one parent (both directions), across parents, clamp-append, and cycle
rejection leaving the tree unchanged; corrupt depth sequence load;
`toolbar_items` shape for a mixed top level.
## Acceptance (verified later by Muse, not by implementer)

- Batch build on Windows. Create bookmarks and folders, drag to reorder,
  restart: tree, order and toolbar dropdowns come back identical.
  Deleting bookmarks.ini starts with an empty tree.
