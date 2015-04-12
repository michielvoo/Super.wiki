DMA is a hardware-assisted process to transfer data between the A-bus (the CPU bus) and the B-bus (the PPU bus). It can transfer data in both directions, and it only takes a limited amount of CPU-cycles to set up and initiate the transfer, after which dedicated hardware in the machine takes over the transfer of data. The CPU resumes automatically after the transfer of data is complete.

The A-bus is 24-bits wide, which gives the CPU a 24-bit address space, or 16MiB. The SNES uses memory mapped I/O which means that several areas of the address space are mapped to hardware instead of to work RAM (WRAM). In fact, the majority of the address space is mapped to the cartridge, and several areas in the address space are mirrored. A small portion of the address space is mapped to hardware registers.

The B-bus is 8-bits wide, and is mapped into the 256 byte address space at `$2100-$21FF`, where all of the I/O ports are mapped.

The main idea of DMA is to tranfer graphics data (tiles for sprites and backgrounds) from the cartridge (mapped onto the address space of the A-bus) to the PPU. It is also possible to transfer data from the B-bus to the A-bus, although there is typically less need for that.

Logically the SNES distinguishes 8 DMA channels, each with their own set of registers for settings. The DMA initialization can initialize up to 8 DMA channels in one instruction, but the actual data transfer occurs sequentially, starting with channel 0.

To initiate DMA transfer, write a byte to `MDMAEN`. Each bit that is set to 1 initiates a DMA transfer for the channel that corresponds to that bit's location in the byte. For example, writing 5 to `MDMAEN` will initiate DMA transfer for channels 0 and 3 (the number 5 in binary sets bit 0 and bit 3).

To setup a channel requires writing to multiple registers, each channel having its own set of register. For example, the control register for channel 0 is `DMAP0`, the control register for channel 5 is `DMAP5`.

- `DMAP0` is the settings of the DMA transfer.
- `BBAD0` is the B-bus address.
- `A1T0L` is the A-bus address low byte.
- `A1T0H` is the A-bus address high byte.
- `A1B0`  is the A-bus address bank.
- `DAS0L` is the low byte of the number of bytes to transfer.
- `DAS0H` is the high byte of the number of bytes to transfer.

Since DMA transfers data between A-bus and B-bus. `BBAD0` is usually the destination, and `A1T0L`, `A1T0H` and `A1B0` the source, usually an address mapped to the cartridge. `DAS0L` and `DAS0H` determine how many bytes the DMA hardware will attempt to transfer, which means the maximum is 64KB of data.

This implies that both the addresses on the A-bus and the addresses on the B-bus are changed during transfer, otherwise the same byte(s) would be transferred to the same destination. This address changing behavior can be configured through the DMA settings in register `DMAP0`.

The DMA transfer settings in `DMAP0` determine the characteristics of the transfer. 

D0-3: Transfer word (double byte) select (B-bus write mode if D7=0), see table below.
D3: Type of change to A-bus address if D4=0, 0 means to increment the address, 1 to decrement it.
D4: A-bus address change during transfer, 0 means to change the address, 1 means to keep it fixed.
D5: Can be ignored, always set it to 0.
D6: Can be ignored, used for HDMA, which is another type of data transfer.
D7: Transfer origin, 0 means transfer from A to B (most common), 1 means transfer from B to A.

The B-bus write mode determines the way the B-bus address changes during transfer of data from the A-bus to the B-bus (e.g. bit 7 of register 0 is set to 0).

- `000`: Writes to address in register 1
- `001`: Writes to address in register 1, then to the next address
- `010`: Same as 000
- `100`: Writes to address in register 1, then to the 2nd, 3rd and 4th consecutive addreses
- `011`: Writes to address in register 1 twice, then to the next address twice

The A-bus address will wrap around (e.g. stay in the same bank). So to transfer data from more than 1 bank requires more than 1 channel (or multiple transfers on a single channel).

Within the B-bus address range there are four special registers for working with WRAM. To specify a WRAM address, use register `$2181` and `$2182` for the address, and `$2183` for the bank. With these registers set, the register `$2180` can then be used to read from or write to WRAM. These special registers can be used in DMA transfers as an alternative to using the A-bus to specify the destination in WRAM for a DMA transfer, thus freeing up the A-bus address to specify a source in the cartridge.

So when setting register 1 (the B-bus address) to `$2180` combined with setting bit 7 of register 0 to 0, it signals we want to transfer data from the A-bus to WRAM via addresses placed the B-bus.
