# Registers
* **R0** zero register, you can write everything but you always read zero 
* **R1** general purpose 32 register
* **R2** general purpose 32 register
* **R3** general purpose 32 register
* **R4** general purpose 32 register
* **R5** general purpose 32 register
* **R6** general purpose 32 register
* **R7** general purpose 32 register
* **R8** general purpose 32 register
* **R9** general purpose 32 register
* **R10** general purpose 32 register
* **R11** general purpose 32 register
* **R12** general purpose 32 register
* **R13** general purpose 32 register
* **R14** program counter register
* **R15** stack pointer register

All registers are behave same. There is no limitation in their usage in instructions. Every instruction can work with every register include PC and SP. There is no register windows, banks or something like that.

# Memory space
CPU can address 2^20 words, each 32bit wide. There is only two instruction which can do something with memory (LD and ST). 

# Stack
Stack is used for storing returning address when calling subroutines or interrupts. It grow from up to down. So, you should set SP at end of ram. Currently there is no support for data operation with stack. 

# Instruction set
* **MOV RA RB** move reg RB into RA
* **MVIL RA cons16** RA = (RA and x"FFFF0000") or cons16  
* **RET** return from subrutine
* **ADD RA RB** RA = RA + RB
* **SUB RA RB** RA = RA - RB 
* **OR RA RB** RA = RA | RB
* **AND RA RB** RA = RA & RB
* **NOT RA** RA = ~RA
* **XOR RA RB** RA = RA ^ RB
* **ROL RA** RA = RA << 1
* **ROR RA** RA = RA >> 1
* **INC RA** RA = ++RA
* **DEC RA** RA = --RA
* **MVIH RA cons16** RA = (RA and x"0000FFFF") or (cons16 << 16)  
* **RETI** return from interrupt
* **CALL addr20** call subroutine at addr20, store PC at stack
* **LD RA addr20** RA = mem[addr20]
* **ST RA addr20** mem[addr20] = RA
* **BEQ RA RB addr20** if RA == RB then PC = addr20
* **BNE RA RB addr20** if RA != RB then PC = addr20
* **BLT RA RB addr20** if RA < RB then PC = addr20
* **BLTU RA RB addr20** if RA < RB then PC = addr20 (comparing unsigned)
* **BGE RA RB addr20** if RA >= RB then PC = addr20
* **BGEU RA RB addr20** if RA >= RB then PC = addr20 (comparing unsigned)
