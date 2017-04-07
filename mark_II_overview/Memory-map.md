Peripheral       | Start address  | End address
-----------------|----------------|------------
ROM              | 0x000000       | 0x0000FF
GPIO             | 0x000100       | 0x000103
System Timer     | 0x000104       | 0x000105
Interrupt driver | 0x000108       | 0x000108
PS2 Keyboard     | 0x000109       | 0x000109
UART 0           | 0x00010A       | 0x00010B
UART 1           | 0x00010C       | 0x00010D
UART 2           | 0x00010E       | 0x00010F
Timer 0          | 0x000110       | 0x000113
Timer 1          | 0x000114       | 0x000117
Timer 2          | 0x000118       | 0x00011B
Timer 3          | 0x00011C       | 0x00011F
on-chip RAM0     | 0x000400       | 0x0007FF
VGA              | 0x001000       | 0x001FFF
on-chip RAM1     | 0x100000       | 0x101FFF

In the table is simple memory map. There are listed all peripherals implemented in MARK II SoC. Each peripheral have one or more registers at different addresses. Lets say, GPIO have 0x00100 as base address, one of the GPIO register is DDRB register with offset +3, so address of DDRB register is 0x00103. For informations about individual register please see corresponding peripheral pages.