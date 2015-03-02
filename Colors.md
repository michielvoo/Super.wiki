The Super Nintendo uses the RGB color model to define colors. A color is defined by specifying the values for its separate red (R), green (G) and blue (B) components. A colors is stored in memory using the lower 15 bits of a double byte: 3 sets of 5 bits to specify the value of each primary color, in the order B, G, R (from most significant to least significant bits). This representation allows for 32768 unique colors.

|Color  |Binary              |Hex     |
|-------|--------------------|--------|
|Red    |`#%0000000000011111`|`#$001F`|
|Green  |`#%0000001111100000`|`#$03E0`|
|Blue   |`#%0111110000000000`|`#$7C00`|
|Yellow |`#%0000001111111111`|`#$03FF`|
|Black  |`#%0000000000000000`|`#$0000`|
|White  |`#%0111111111111111`|`#$7CFF`|

Up to 256 distinct colors can be stored in **CGRAM** (512KiB). Color data in CGRAM can be read from the `CGDATAREAD` port and written through the `CGDATA` port, using the `CGADD` addressing register. The CGRAM ports implement double-read and double-write. The address register auto-increments on every read/write.

Colors in CGRAM are logically grouped into palettes. Each palette can be referred to by the address of its first color. The first color in any palette is the transparent color: pixels that are assigned that color are treated as transparant.

Sprites have 16 colors, and use 16-color palettes 8 through 15 starting at address 128 in CGRAM (see [[Sprites]]).
