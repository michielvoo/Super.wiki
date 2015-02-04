# Super Nintendo スーパーファミコン sprites

The Super Nintendo supports up to 128 independent sprites. Sprite data is stored in Object Attribute Memory (OAM). The sprite data refers to locations in VRAM and CGRAM for tile data and color data respectively.

Sprite data in OAM can be read from the `OAMDATAREAD` port and written through the `OAMDATA` port, using the `OAMADDL` and `OAMADDH` addressing registers. The address auto-increments after each read or write. Writes are buffered until the high order byte of the word is written.

The sprite data consists of 544 bytes stored in 2 tables in OAM. The first table contains 128 records of 4 bytes each (512 bytes total). The second table contains 128 records of 2 bits each (32 bytes total).

Sprite data records in **table 1**:
* x-coordinate byte
* y-coordinate byte
* tile number (9 bits)
* palette number (3 bits)
* priority (2 bits)
* horizontal flip bit
* vertical flip bit

Sprite data record in **table 2**:
* size toggle bit
* x-coordinate most-significant bit

See also: [Characters.md], [Tiles.md]
