![System architecture](https://raw.githubusercontent.com/wiki/VladisM/MARK_II-SoC/img/MARK_II.png)

Picture, above this text, shows high level schematics of MARK II SoC. For better readability, signals like clocks, tx & rx pins, gpio pins and so on, are not shown there.

Heart of SoC is CPU. The CPU is only one master on the system bus and it control all communication on this bus. To the CPU is directly connected interrupt controller. 

Bus consist of 20b address, 32b MOSI data, 32b MISO data, clock, reset, write and read signals. There is also 32b bus for interrupts. 

Some peripherals have specials pins, like UART have Tx and Rx pin, timers have PWM outputs, GPIO have ports and so on. Also there is separate clock for UART, timers and CPU. See individual peripheral pages for more informations.