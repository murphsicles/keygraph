# @overlay/keygraph

Generic bounded key graph for Zeta — nodes, parent edges, layers, position
addressing, traversal, and structural invariants.

Ported from the Rust overlay-broadcast
[keygraph crate](https://github.com/prof-faustus/overlay-broadcast/tree/master/crates/keygraph).

## Overview

A `KeyGraph` is a tree where each node occupies a unique position (a coordinate
vector) and has exactly one parent edge, forming layers from the root (layer 0)
outward toward the leaves. Each node carries a `key_epoch` counter used to track
message-encryption-key rotations.

The graph enforces three configurable bounds:
- **Depth** — maximum layer index
- **Breadth** — maximum children per node
- **Node count** — total number of nodes

Structural invariants are guaranteed by construction and can be verified at
runtime via `verify_invariants()`.

## Usage

```zeta
use @overlay/keygraph::{Bounds, KeyGraph};

let bounds = Bounds {
    max_depth: 8,
    max_breadth: 8,
    max_nodes: 1024,
};

let mut g = KeyGraph::with_root(bounds);
let root = g.root();

// Add children
let a = g.add_child(root, 0) match {
    Ok(id) => id,
    Err(e) => return,
};
let b = g.add_child(root, 1) match {
    Ok(id) => id,
    Err(e) => return,
};

// Query
let pos = g.position(a);     // Some(&[0])
let depth = g.depth();       // 1
let count = g.node_count();  // 3

// Traverse
let path = g.leaf_to_root(a) match {
    Ok(p) => p,    // [a, root]
    Err(_) => Vec::new(),
};

// Verify invariants
g.verify_invariants() match {
    Ok(_) => {},
    Err(_) => return,
};

// Rotate root key
let new_epoch = g.replace_root() match {
    Ok(e) => e,
    Err(_) => 0,
};
```

## API

| Method                  | Description                                       |
| ----------------------- | ------------------------------------------------- |
| `with_root(bounds)`     | Create a graph with a single root node            |
| `root()`                | Return the root node id                           |
| `node_count()`          | Total node count                                  |
| `depth()`               | Maximum layer index                               |
| `position(id)`          | Position coordinates of a node                    |
| `parent(id)`            | Parent of a node                                  |
| `root_epoch()`          | Root key epoch counter                            |
| `add_child(parent, c)`  | Add a child node at coordinate `c`                |
| `replace_root()`        | Increment root key epoch                          |
| `remove_subtree(id)`    | Remove a node and its entire subtree              |
| `leaf_to_root(id)`      | Path from node up to root                         |
| `reachable_set(id)`     | Aliases `leaf_to_root`                           |
| `layers()`              | Nodes grouped by layer                            |
| `verify_invariants()`   | Check structural invariants                       |

## Errors

All fallible operations return `Result<T, KgError>` where `KgError` is one of:

- `NoSuchNode` — referenced node does not exist
- `BoundExceeded` — a depth/breadth/node-count bound would be exceeded
- `Invariant` — a structural invariant was violated
- `Cycle` — a cycle was detected during traversal
- `CannotRemoveRoot` — the root node cannot be removed

## License

MIT OR Apache-2.0
