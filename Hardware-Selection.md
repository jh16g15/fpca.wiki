# Hardware Selection

It is important to evaluate the hardware available for this project, to keep the PCB design manageable.

## FPGA choice

This is the major part of the system, and determines a lot of our Power supply and IO circuitry. Any device selected will need to be hand solderable (no BGA) and supported by the free webpack or similiar development tools.

### Lattice
Lattice Semiconductor have a reasonable selection of TQFP parts that are affordable, and (I believe) supported by the open-source Project ICEstorm toolchain. This is desirable for decreased complexity and improved compilation performance.

We are looking mainly at the Lattice HX4K part, as the 8K parts are available in BGA only.

The HX series has only minimal BRAM and no embedded multipliers/DSP, but is otherwise a nice option. The UP5K etc line would provide a lot more on-board memory (single port), and some multipliers, but at the cost of no QFP parts, so I'd need a pre-assembled breakout or prototyping board. (Are these available?)

### Altera/Intel
Apparently Cyclone III QFP devices have a ground pad on the bottom, so unless I wanted a hole through the middle of the footprint (maybe doable?) I should look at the Cyclone II devices. These seem to be smaller than the Lattice alternatives, and more costly, but may be worthwhile.

Quartus II has older versions that support Cyclone II/III chips available, but these are unlikely to be up-to-date.

### Xilinx
All QFP options will not work with Vivado, so I'd need to install ISE... Not something I'm particularly keen on. Might be worth investigating in a pinch though (Spartan 3A/3E)
