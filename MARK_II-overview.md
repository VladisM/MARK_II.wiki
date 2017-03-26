![System architecture](https://raw.githubusercontent.com/wiki/VladisM/MARK_II-SoC/img/MARK_II.png)
**Image is obsolete!**

Picture, above this text, shows high level schematics of MARK II SoC. For better readability, special signals, signals like clocks, pins and so on, are not shown there.

Heart of SoC is CPU. The CPU is only one master on the system bus and it control all communication on this bus. To the CPU is directly connected interrupt controller. 

Bus consist of 24b address, 32b MOSI data, 32b MISO data, clock, reset, write, read and ack signals. There is also 32b bus for interrupts. 

Some peripherals have specials pins, like UART have Tx and Rx pin, timers have PWM outputs, GPIO have ports and so on. Also there is separate clock for UART, timers and CPU. See individual peripheral pages for more informations.