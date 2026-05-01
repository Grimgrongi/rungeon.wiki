# Tile Module Documentation

This module (`src/map/grid/tile.rs`) defines the core data structures for representing individual tiles in the game's grid-based map system. It provides simple, copyable types for tile kinds and their visual icons, along with display formatting for rendering.

## Overview

The module consists of:
- A `Tile` struct that combines a tile's type with its icon
- `TileKind` enum for categorizing tile types
- `TileIcon` enum for visual representation
- `Display` trait implementations for rendering tiles as text

## Tile Struct

```rust
#[derive(Copy, Clone)]
pub struct Tile {
    pub kind: TileKind,
    pub icon: TileIcon
}
```

Represents a single map tile with its semantic type and visual appearance.

- `kind`: The tile's functional type (e.g., wall, floor)
- `icon`: The character used to display the tile

Since it derives `Copy` and `Clone`, tiles can be efficiently duplicated.

### Display Implementation

Tiles display by delegating to their icon:

```rust
impl fmt::Display for Tile {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.icon)
    }
}
```

## TileKind Enum

```rust
#[derive(Copy, Clone)]
pub enum TileKind {
    Door,
    Floor,
    Wall,
    Well
}
```

Defines the different types of tiles available in the game world:

- `Door`: Passable entry/exit points
- `Floor`: Walkable ground
- `Wall`: Impassable barriers
- `Well`: Special interactive features

## TileIcon Enum

```rust
#[derive(Copy, Clone)]
pub enum TileIcon {
    Door,
    Floor,
    Wall,
    Well
}
```

Provides visual representations for each tile type, mirroring the `TileKind` variants.

### Display Implementation

Renders tiles as single-character strings with trailing spaces for consistent width:

```rust
impl fmt::Display for TileIcon {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            TileIcon::Door => write!(f, "{} ", "d"),
            TileIcon::Floor => write!(f, "{} ", " "),
            TileIcon::Wall => write!(f, "{} ", "#"),
            TileIcon::Well => write!(f, "{} ", "w"),
        }
    }
}
```

Resulting display characters:
- Door: `"d "`
- Floor: `"  "` (two spaces)
- Wall: `"# "`
- Well: `"w "`

## Usage Example

```rust
use rungeon::tile::{Tile, TileKind, TileIcon};

let floor_tile = Tile {
    kind: TileKind::Floor,
    icon: TileIcon::Floor
};

println!("{}", floor_tile); // Prints: "  "
```