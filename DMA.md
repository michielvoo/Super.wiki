DMA is implemented in hardware by monitoring the VPA and VDA outputs (see DMA cycle steal in GTE docs).

The SNES has two address buses, address bus A and address bus B. In the context of DMA transfer of 
data A-bus is also referred to as the CPU bus, and B-bus as the PPU bus. 

The A-bus is 24-bits wide, which gives the CPU a 24-bit address space, or 16MB. The SNES uses memory mapped I/O which means that several areas of the address space are mapped to hardware instead of to work RAM (WRAM). In fact, the majority of the address space is mapped to the cartridge, and several areas in the address space are mirrored. A small portion of the address space is mapped to hardware registers.

The B-bus is 8-bits wide, and is mapped into the 256 byte address space at $2100-$21FF.

DMA is a hardware-assisted process to transfer data between the A-bus and the B-bus. It can transfer data in both directions, and it only takes a limited amount of CPU-cycles to set up and initiate the transfer, after which dedicted hardware in the machine takes over the transfer of data. The CPU resumes automatically after the transfer of data is complete.

The main idea of DMA is to tranfer graphics data (tiles for sprites and backgrounds) from the 
cartridge (mapped onto the address space of the A-bus) to the PPU (accessible only through the 
B-bus, though mapped into the CPU address space at $2100-21FF). It is also possible to transfer 
data from the B-bus to the A-bus, although there is typically less need for that.

In code you only need to setup and initialize the DMA transfer, after which the process takes place automatically, and your code resumes at the next instruction after the transfers has completed. 

Logically the SNES distinguishes 8 DMA channels, each with their own set of registers for settings. The DMA initialization can initialize up to 8 DMA channels in one instruction, but the actual data transfer occurs sequentially, starting with channel 0.

To initiate DMA transfer, write a byte to $420B. Each bit that is set to 1 initiates a DMA transfer for the channel that corresponds to that bit's location in the byte. For example, writing #$05 to $420B will initiate DMA transfer for channels 0 and 3 (#$05 equals #%00000101 which sets bit 0 and bit 3).

To setup a channel requires writing to 6 registers, each channel having its own range. The base 
address for the registers is $4300, and for each consecutive channel you add $10 to the address. So the registers for channel 0 are $4300 through $4205, and the registers for channel 3 are $4330 
through $4335.

Register 0 is the settings of the DMA transfer.
Register 1 is the B-bus address.
Register 2 is the A-bus address low byte.
Register 3 is the A-bus address high byte.
Register 4 is the A-bus address bank.
Register 5 + 6 is the number of bytes to transfer.

Since DMA transfers data between A-bus and B-bus, the registers 1 through 5 don't need much explanation. Register 1 is often the destination, and registers 2, 3 and 4 the source, usually an 
address mapped to the cartridge. Register 5 + 6 determine how many bytes the DMA hardware will attempt to transfer, which means the maximum is 64KB of data.

This implies that both the addresses on the A-bus and the addresses on the B-bus are changed during transfer, otherwise the same byte(s) would be transferred to the same destination. This address changing behavior can be configured through the DMA settings in register 0.

The DMA transfer settings in register 0 determine the characteristics of the transfer. 

D0-3: Transfer word select (B-bus write mode if D7=0), see table below.
D3: Type of change to A-bus address if D4=0, 0 means to increment the address, 1 to decrement it.
D4: A-bus address change during transfer, 0 means to change the address, 1 means to keep it fixed.
D5: Can be ignored, always set it to 0.
D6: Can be ignored, used for HDMA, which is another type of data transfer.
D7: Transfer origin, 0 means transfer from A to B (most common), 1 means transfer from B to A.

The B-bus write mode determines the way the B-bus address changes during transfer of data from the 
A-bus to the B-bus (e.g. bit 7 of register 0 is set to 0).

000: Writes to address in register 1, repeat.
001: Writes to address in register 1, then to the next address, repeat.
010: Same as 000.
100: Writes to address in register 1, then to the 2nd, 3rd and 4th consecutive addreses, repeat.
011: Writes to address in register 1 twice, then to the next address twice, repeat.

## Remarks

The A-bus address will wrap around (e.g. stay in the same bank). So to transfer data from more than 1 bank requires more than 1 channel (or multiple transfers on a single channel).

Within the B-bus address range there are four special registers for working with WRAM. To specify a WRAM address, use register $2181 and $2182 for the address, and $2183 for the bank. With these registers set, the register $2180 can then be used to read from or write to WRAM. These special registers can be used in DMA transfers as an alternative to using the A-bus to specify the destination in WRAM for a DMA transfer, thus freeing up the A-bus address to specify a source in the cartridge.

So when setting register 1 (the B-bus address) to $2180 combined with setting bit 7 of register 0 to 0, it signals we want to transfer data from the A-bus to WRAM via addresses placed the B-bus.

## Questions

Is transfer word select only for the B-bus address and only if the origin is set to A-bus?

Is the B-bus connected to the cartridge? 
Is the B-bus connected to WRAM?








