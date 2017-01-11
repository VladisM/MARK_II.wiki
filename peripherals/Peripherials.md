## Memory map

Peripheral | Start address | End address
-----------|---------------|------------
ROM        | 0x00000       | 0x000FF
GPIO       | 0x00100       | 0x00103
Int driver | 0x00108       | 0x00108
PWM A      | 0x00104       | 0x00105
PWM B      | 0x00106       | 0x00107
UART0      | 0x0010A       | 0x0010B
UART1      | 0x0010C       | 0x0010D
UART2      | 0x0010E       | 0x0010F
RAM        | 0x00400       | 0x007FF

## Interrupts signals

Int number | Peripheral | Int number | Peripheral
-----------|------------|------------|-----------
0          | -          | 16         | -
1          | -          | 17         | -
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
14         | -          | 30         | -
15         | -          | 31         | -