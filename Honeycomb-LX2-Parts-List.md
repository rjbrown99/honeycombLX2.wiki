Here are the parts I used to assemble my LX2 board.

* [Teenage Engineering Computer-1 Mini-ITX Chassis](https://teenage.engineering/products/computer-1)
* [LX2 IO Shield 3D model](https://www.thingiverse.com/thing:5072251)
* [Shapeways 3D Printing](http://shapeways.com/) - used to print the above IO model. I used "Black natural versatile plastic"
* [Dust covers for the 10GBE ports](https://www.amazon.com/dp/B079PF6Q6R)
* [Micron DDR4 ECC SODIMM 64GB KIT (2X32GB) 2Rx8 3200Mhz CL22 MTA18ASF4G72HZ-3G2B1](https://www.newegg.com/micron-64gb-260-pin-ddr4-so-dimm/p/1X5-003U-007Y6?Item=9SIAHZUD3H8475)
* [KC3000 PCIe 4.0 NVMe M.2 SSD](https://www.kingston.com/en/ssd/kc3000-nvme-m2-solid-state-drive)
* [SanDisk 16GB Industrial MLC MicroSD SDHC UHS-I Class 10 SDSDQAF3-016G](https://www.amazon.com/dp/B07CV344WJ?psc=1&ref=ppx_yo2ov_dt_b_product_details)

A few notes - 

* I also needed a screw for the M.2 slot and it did not come with one. I rummaged around my screw bin and found one but I have no idea on size/threading.
* I went with an industrial SDHC card since the firmware/BIOS of this board is loaded to the card. Just wanted to minimize future problems.
* It took a long while to obtain the memory, and the DIMMs were identical in terms of part number but a memory check failed since it didn't think they were identical. The Discord channel helped me sort through how to remove that code and recompile, which I did and now it works just fine. Note that even though they are ECC DIMMs I have not been able to get the actual ECC device driver working under the Linux kernel yet. 
* I ordered the SSD directly from Kingston, which in my experience makes the RMA process easier if it ever breaks.