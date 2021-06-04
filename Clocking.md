We have 2 PLLs available on the ICE40HX4K, each of which can output 2 clocks, where output clock "B" is half the frequency of output clock "A".

Valid Input clocks are between 10-133MHz, and should be fed in through one of the 8 Global Buffer In (GBIN) pins (there are 2 on each bank). The PLL output frequency can be between 16-275MHz.

This will let us use a lower frequency external oscillator (say, 10MHz), which should decrease cost and difficulty of routing high speed signals.

The ICE40HX is not a particularly fast part, so we may want to run our SRAM memory controller at say, 100MHz, with our main FPGA logic running at the second 50MHz clock.

