Ports are used to transfer data to dedicated memory like CGRAM or OAM. Ports are mapped into the S-CPU address space. Each of the ports documented below has separate registers for reading and writing data, as well as separate registers for setting the address. The address may be auto-incremented after read or writing to the port.

## VRAM

This port gives access to the video RAM where tilemaps for background layers and characters for sprites and background layers are stored. Tiles are read and written as double-bytes. Characters are 1, 4 or 8 double-bytes, depending on the color depth.

The address is a double-byte set in `VMADD` (or `VMADDL` and `VMADDH`). The address is incremented automatically after reading or writing either a low byte or a high byte, depending on the timing bit `VMAINC.7`.

|Mode      | `VMAINC.7` is 0                |
|Data      | Double-byte                    |
|Read      | Read byte from `VMDATAREADL/H` |
|Write     | Write byte to `VMDATAL/H`      |
|Address   | Double-byte in `VMADD`         |
|Increment | After read from or write to L  |

|Mode      | `VMAINC.7` is 1                    |
|Data      | Double-byte                        |
|Read      | Read double-byte from `VMDATAREAD` |
|Write     | Write double-byte to `VMDATA`      |
|Address   | Double-byte in `VMADD`             |
|Increment | After read from or write to H      |


## OAM

This port gives access to the sprite tables. There are 2 sprite tables. The records in sprite table 1 are 32-bit values read and written as 2 double-bytes. The writes are buffered per double-byte. The records in sprite table 2 are 2 bits, read and written per 4 as 1 double-byte. Double reads and double-writes are required for the data in table 1.

To select sprite table 1, set `OAMADDH.0` to zero. To select sprite table 2, set `OAMADDH.0` to 1. 

The address is a single byte set in `OAMADDL` and is incremented automatically after reading or writing a double-byte.

|Select    | `OAMADDH.0` is 0                     |
|Data      | Double-byte                          |
|Read      | Double-read from `OAMDATAREAD`       |
|Write     | Double-write to `OAMDATA` (buffered) |
|Address   | Byte in `OAMADDL` (max `$FF`)        |
|Increment | After double-read/double-write       |


|Select    | `OAMADDH.0` is 1               |
|Data      | Byte (data for 4 sprites)      |
|Read      | Read from `OAMDATAREAD`        |
|Write     | Write to `OAMDATA`             |
|Address   | Byte in `OAMADDL` (max `$1F`)  |
|Increment | After double-read/double-write |


## CGRAM

This port gives access to colors. A color is a 15-bit value read and written as a double-byte. Double-reads and double-writes are required. 

The address is a single byte and is automatically incremented after reading or writing a double-byte.

|Data      | Double-byte                     |
|Read      | Double-read from `CGDATAREAD`   |
|Write     | Double-write to `CGDATA`        |
|Address   | Byte in `CGADD` (max `$FF`)     |
|Increment | After double-read/double-write  |
