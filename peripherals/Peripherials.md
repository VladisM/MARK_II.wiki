## Memory map

Peripheral | Start address | End address
-----------|---------------|------------
ROM        | 0x00000       | 0x000FF
GPIO       | 0x00100       | 0x00103
SysTimer   | 0x00104       | 0x00105
Int driver | 0x00108       | 0x00108
UART 0     | 0x0010A       | 0x0010B
UART 1     | 0x0010C       | 0x0010D
UART 2     | 0x0010E       | 0x0010F
Timer 0    | 0x00110       | 0x00113        
Timer 1    | 0x00114       | 0x00117        
Timer 2    | 0x00118       | 0x0011B        
Timer 3    | 0x0011C       | 0x0011F
RAM        | 0x00400       | 0x007FF

## Interrupts signals

Int number | Peripheral | Int number | Peripheral
-----------|------------|------------|-----------
0          | SysTimer   | 16         | Timer 2
1          | -          | 17         | Timer 3
2          | -          | 18         | -
3          | -          | 19         | -
4          | -          | 20         | -
5          | -          | 21         | -
6          | -          | 22         | -
7          | -          | 23         | -
8          | UART0 Tx   | 24         | -
9          | UART0 Rx   | 25         | -
10         | UART1 Tx   | 26         | -
11         | UART1 Rx   | 27         | -
12         | UART2 Tx   | 28         | -
13         | UART2 Rx   | 29         | -
14         | Timer 0    | 30         | -
15         | Timer 1    | 31         | -