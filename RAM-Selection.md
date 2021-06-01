We have several options for adding additional RAM to the system. If we get the same package for all of them, we can swap them out if we have trouble connecting to it.

# How much memory do we need?

The Artix-7 35T chip has 1.8Mb of block RAM, the Zynq-7020 has 4.8Mb.

The ICE40HX4K has 80Kbits, so we will definitely need an external RAM chip if we want to store framebuffers, but we won't need huge amounts.

##Framebuffer Memory Requirements
320x240x16    1.2Mb
640x480x16    4.8Mb

So we will want at least 16Mb.

# Other Constraints

We will want to minimise pin count where possible, to maximise the number of pins available for other peripherals.


# SRAM

Static RAM should be easier to control, but comes in at smaller densities and higher costs.

16Mb, TSOP-54, 100MHz, £11

https://www.mouser.co.uk/ProductDetail/ISSI/IS61WV20488FBLL-10T2LI?qs=l7cgNqFNU1j6wtnb3vDV6w%3D%3D


For a smaller package:
16Mb, TSOP-44, 100MHz, £10
https://www.mouser.co.uk/ProductDetail/ISSI/IS61WV20488FBLL-10TLI?qs=l7cgNqFNU1hrNZYLU3MwTg%3D%3D


# SDRAM

This provides the largest capacities at the lowest cost, but needs a minimum 54 pins (of our max 107 pin IO!)

This is the chip used in the SDRAM reference design here:
http://www.latticesemi.com/Products/FPGAandCPLD/iCE40?ActiveTab=Reference+Design#_21E33C7EC0BD48AA80FE384ED73CC895

128Mb, TSOP-54, 167MHz, £5
https://www.mouser.co.uk/Semiconductors/Memory-ICs/DRAM/_/N-4bzp3?P=1yzonphZ1z0xtrt&Keyword=169259914&FS=True&Ntk=P_MarCom
https://media-www.micron.com/-/media/client/global/documents/products/data-sheet/dram/128mb_x4x8x16_ait-aat_sdram.pdf