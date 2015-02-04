# Super Nintendo スーパーファミコン characters

Characters are stored in bitplanes. Each plane contains a bitmap, and corresponding bits set to 1 in different planes are combined to refer to a color in the character's color palette (set in the tilemap). The number of colors available for a tile depends on the tile's background layer and the background mode. The number of bitplanes required for a tile depends on the number of available colors:

-   4 colors: 2 planes
-  16 colors: 4 planes
- 256 colors: 8 planes

Characters are stored in VRAM...
