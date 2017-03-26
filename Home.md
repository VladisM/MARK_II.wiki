MARK II is simple SoC written in VHDL for synthetization into Altera Cyclone FPGA. SoC consist of simple RISC like CPU and a few peripherals. 

List of peripherals is

* UARTs
* PS/2 interface for keyboard
* VGA text mode driver with 80x30 resolution
* Timers with PWM output
* System Timer
* GPIO
* Interrupt controller
* on-chip RAM & ROM
* external SRAM driver

Main features of the CPU are
* 32b CPU
* Following Von Neuman architecture
* Up to 2^24 linear address space 
* 32 interrupt sources
* 16 registers include three special registers
* Unified length of all instructions

This wiki should be reference manual for work with SoC. Also, it can help, those who are interested in MARK II, get more information. 
