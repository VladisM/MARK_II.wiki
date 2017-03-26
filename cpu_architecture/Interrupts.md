Int number | Vector   |Int number | Vector
-----------|----------|-----------|---------
0          | 0x000010 | 16        | 0x000030
1          | 0x000012 | 17        | 0x000032
2          | 0x000014 | 18        | 0x000034
3          | 0x000016 | 19        | 0x000036
4          | 0x000018 | 20        | 0x000038
5          | 0x00001A | 21        | 0x00003A
6          | 0x00001C | 22        | 0x00003C
7          | 0x00001E | 23        | 0x00003E
8          | 0x000020 | 24        | 0x000040
9          | 0x000022 | 25        | 0x000042
10         | 0x000024 | 26        | 0x000044
11         | 0x000026 | 27        | 0x000046
12         | 0x000028 | 28        | 0x000048
13         | 0x00002A | 29        | 0x00004A
14         | 0x00002C | 30        | 0x00004C
15         | 0x00002E | 31        | 0x00004E

Interrupt vectors are address in memory where the CPU will jump when interrupt occur. When interrupt occur CPU will do following:

1. complete actual instruction
2. increment PC (PC always have to point to next instruction)
3. store PC into stack and decrement SP
4. jump into interrupt vector

There is only two words for every vector. This is enough only for code like this:

```
.ORG UART1_RX_VECTOR
    CALL UART1_RX_ISR
    RETI
```
Instruction RETI is mandatory. It will inform interrupt driver that ISR is completed and CPU is ready to take another
interrupt. There is no support for nested interrupts. When first interrupt come, another have to wait.


