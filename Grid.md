# Grid Module Documentation

This module (`src/map/grid/mod.rs`) implements a recursive grid data structure for representing hierarchical map layouts in the game. It supports nested grids (rooms) and individual tiles, with display formatting for rendering the entire structure as text.

## Overview

The module provides:
- A `Grid` struct for organizing nodes in a 2D layout
- A `Node` enum that can represent either a sub-grid (room) or a single tile
- Display implementations for rendering grids and nodes
- Validation in grid construction to ensure rectangular layouts

## Grid Struct

```rust
#[derive(Clone)]
pub struct Grid {
    pub columns: usize,
    pub nodes: Vec<Node>
}
```

Represents a 2D grid of nodes arranged in a specified number of columns.

- `columns`: Number of columns in the grid (determines row breaks)
- `nodes`: Vector of `Node` elements, stored row-major order

The grid must have a rectangular shape: `nodes.len() % columns == 0`.

### Constructor

```rust
impl Grid {
    pub fn new(num_columns: usize, nodes: Vec<Node>) -> Grid
}
```

Creates a new grid with the given number of columns and node vector.

- Panics if the node count is not divisible by the column count
- Ensures the grid forms a perfect rectangle

### Display Implementation

Renders the grid as a multi-line string:

```rust
impl fmt::Display for Grid {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        for (i, node) in self.nodes.iter().enumerate() {
            if (i) % self.columns == 0 {
                write!(f, "{}", "\n")?;
            }
            write!(f, "{}", node)?;
        }
        write!(f, "{}", "")
    }
}
```

- Inserts newlines at the start of each row
- Delegates node rendering to each `Node`'s display implementation

## Node Enum

```rust
#[derive(Clone)]
pub enum Node {
    Room(Grid),
    Tile(tile::Tile)
}
```

Represents either a nested sub-grid (room) or an individual tile.

- `Room(Grid)`: A nested grid representing a room or sub-area
- `Tile(tile::Tile)`: A single tile from the tile module

This recursive structure allows for hierarchical map composition.

### Display Implementation

```rust
impl fmt::Display for Node {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Node::Room(grid) => write!(f, "{}", grid),
            Node::Tile(tile) => write!(f, "{}", tile)
        }
    }
}
```

- Rooms display their entire sub-grid
- Tiles display their icon

## Usage Example

```rust
use rungeon::grid::{Grid, Node};
use rungeon::tile::{Tile, TileKind, TileIcon};

let tile1 = Node::Tile(Tile { kind: TileKind::Floor, icon: TileIcon::Floor });
let tile2 = Node::Tile(Tile { kind: TileKind::Wall, icon: TileIcon::Wall });

// Create a simple 2x2 grid
let nodes = vec![tile1.clone(), tile2.clone(), tile2.clone(), tile1.clone()];
let grid = Grid::new(2, nodes);

println!("{}", grid);
// Output:
//   
// # 
// # 
//   
```

## Design Notes

- The recursive `Node::Room` allows for complex, nested map structures
- Grid construction validates rectangular dimensions to prevent rendering issues
- Display formatting assumes row-major order and fixed-width tile representations
- Cloning is supported for creating copies of grids and nodes