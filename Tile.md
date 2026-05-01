A Tile is defined as a static part of the environment, and has the ability to exist "underneath" interactable objects such as a table, pile of gold, or a goblin. The floors and walls are examples of Tiles. The Tile's icon is printed if nothing is occupying it.

# Fields

- `kind: TileKind` - The Tile's true identity, despite what it looks like. The TileKind field is an enum because there are a limited number of Tile types, and to allow performant comparisons.
- `icon: TileIcon` - What is to be displayed when the Tile is unoccupied. The Icon field is an enum because there are a limited number of icons that may be displayed, and they should be consistent in their meaning. The icon is not dependent upon the kind field, however. This is to allow cases such as secret doors.

## Examples

### Example 1

```
pub struct Tile {
    kind: TileKind::Wall,
    icon: TileIcon::Wall
}
```

# Tile::Display

The Display function tells std::fmt how to display a Tile on the screen. Tiles must be "displayable" because the Grid Display methods rely on displaying Tiles. Tile icons are displayed.

```
impl fmt::Display for Tile {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.icon)
    }
}
```

# Tile::TileKind

An enum specifying what kind of Tile is being referenced. This is considered the true nature of the Tile, despite what it may appear to be.

# Tile::TileIcon

An enum specifying the type of icon that should be displayed when a Tile is displayed. This is what is displayed on the screen, despite what it may actually be.

# TileIcon::Display

The Display function tells std::fmt how to display a Tile on the screen. This is where the TileIcon variant is decoded to reveal what the icon actually looks like.

```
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