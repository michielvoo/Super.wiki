Ports are used to transfer data to VRAM, OAM and CGRAM. Ports are mapped into the S-CPU address space. Each of the ports documented below has separate registers for reading and writing data, as well as a separate register for setting the address. The address is auto-incremented after each read or write. Some ports support 

VRAM
- Data is tilemaps (double-byte per tile) or characters (1, 4 or 8 double-bytes per character)
- Single-read from `VMDATAREADL` and `VMDATAREADH`
- Single-read from `VMDATAREAD` (reads a double-byte)
- Single-write to `VMDATAL` and `VMDATAH`
- Single-write to `VMDATA` (writes a double-byte)

- Double-byte-sized address register (`VMDATA`)
- Single-byte-sized address registers (`VMADDL`, `VMADDH`)
- Auto-increment depends on setting in `VMAIN`
- `VMAIN.7` sets auto-increment after reading/writing a double-byte

`VMAIN.7`: increment after writing VMDATAH or reading VMDATAREADH

# OAM

This port gives access to the sprite tables. There are 2 sprite tables. The records in sprite table 1 are 32-bit values read and written as 2 double-bytes. The writes are buffered per double-byte. The records in sprite table 2 are 2 bits, read and written per 4 as 1 double-byte. Double reads and double-writes are required for the data in table 1.

To select sprite table 1, set `OAMADDH.0` to zero. To select sprite table 2, set `OAMADDH.0` to 1. 

The address is a single byte set in `OAMADDL` and is incremented automatically after reading or writing a double-byte.

|Select    | 0 in `OAMADDH.0`                |
|Data      | Double-byte                     |
|Read      | Double-read from `OAMDATAREAD`  |
|Write     | Double-write to `OAMDATA`       |
|Address   | Byte in `OAMADDL`               |
|Increment | After double-read/double-write  |


|Select    | 1 in `OAMADDH.0`                |
|Data      | Two bits                        |
|Read      | Read from `OAMDATAREAD`         |
|Write     | Write to `OAMDATA`              |
|Address   | Byte (max `$1F`) in `OAMADDL`   |
|Increment | After double-read/double-write? |


## CGRAM

This port gives access to colors. A color is a 15-bit value read and written as a double-byte. Double-reads and double-writes are required. 

The address is a single byte and is automatically incremented after reading or writing a double-byte.

|Data      | Double-byte                    |
|Read      | Double-read from `CGDATAREAD`  |
|Write     | Double-write to `CGDATA`       |
|Address   | Byte in `CGADD`                |
|Increment | After double-read/double-write |
