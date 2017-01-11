CPU can address up to 2^20 words, whole memory space is linear.
Everything is in one memory space, there is nothing like IO space,
program space, data space. MARK II CPU following Von Neumann scheme,
so program and also data is in one space. Peripherals and IO devices
should be mapped there too. 

There are two instruction for working with memory. One is LD for reading
from memory, and second is ST for writing into memory. Both instruction
using absolute addressing, with address is stored in instruction code.

## Stack

Stack is used for storing returning address when calling subroutines or
interrupts. It grow from up to down. So, you should set SP at end of
ram. Currently there is no support for data operation with stack. 
