# Super Nintendo スーパーファミコン sprites

The Super Nintendo supports up to 128 independent sprites. Sprite data is stored in **Object Attribute Memory** (OAM). The sprite data refers to locations in VRAM and CGRAM for pixel data and color data respectively.

Sprite data in OAM can be read from the `OAMDATAREAD` port, and written through the `OAMDATA` port using the `OAMADDL` and `OAMADDH` addressing registers.

The sprite data consists of 544 bytes stored in 2 tables in OAM. The first table contains 128 records of 4 bytes each (512 bytes total). The second table contains 128 records of 2 bits each (32 bytes total). 

The `OAMDATA` port implements autoincrementing addresses. When reading from the port, the address is incremented after each byte is read. When writing to the port, the address is incremented only after each high byte is written.

Sprite data records in table 1:
* x-coordinate byte
* y-coordinate byte
* tile number (9 bits)
* palette number (3 bits)
* priority (2 bits)
* horizontal flip bit
* vertical flip bit

Sprite data record in table 2:
* size toggle bit
* x-coordinate most-significant bit
