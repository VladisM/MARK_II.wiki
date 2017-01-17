Peripheral       | Start address | End address
-----------------|---------------|------------
ROM              | 0x00000       | 0x000FF
GPIO             | 0x00100       | 0x00103
System Timer     | 0x00104       | 0x00105
Interrupt driver | 0x00108       | 0x00108
UART 0           | 0x0010A       | 0x0010B
UART 1           | 0x0010C       | 0x0010D
UART 2           | 0x0010E       | 0x0010F
Timer 0          | 0x00110       | 0x00113
Timer 1          | 0x00114       | 0x00117
Timer 2          | 0x00118       | 0x0011B
Timer 3          | 0x0011C       | 0x0011F
RAM              | 0x00400       | 0x007FF

In the table are simple memory map. There are listed all peripherals implemented in MARK II SoC. Each peripheral have one or more registers at different addresses. Lets say, GPIO have 0x00100 as base address, one of the GPIO register is DDRB register with offset +3, so address of DDRB register is 0x00103. For informations about individual register please see corresponding peripheral pages.