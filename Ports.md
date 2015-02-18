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

OAM
- Data is sprite records (2 double-bytes per sprite in table 1, 2 bits per sprite in table 2)
- Double-read from `OAMDATAREAD`
- Double-write to `OAMDATA` (buffered)

- Byte-sized table select (`OAMADDH`, only bit 0 is required)
- Byte-sized address registers (`OAMADDL`, 128 sprites, max value for table 2 is `$1F`)
- Auto-increment for `OAMADDL` after each double-read/double-write


CGRAM
- Data is colors (1 double-byte per color)
- Double-read from `CGDATAREAD`
- Double-write to `CGDATA`

- Byte-sized address register (`CGADD`, 256 colors)
- Auto-increment after each double-read/double-write
