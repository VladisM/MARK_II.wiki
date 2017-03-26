## List of instruction

Instruction          | Explanation
---------------------|---------------------
RET                  | return from subroutine
RETI                 | return from interrupt
CALLI                | call subroutine (address in instruction)
PUSH                 | store register into stack
POP                  | get data from stack
LDI                  | load from memory (address in instruction)
STI                  | store into memory (address in instruction)
BZI                  | branch if register is zero (address in instruction)
BNZI                 | branch if register isn't zero (address in instruction)
MOV                  | move data between register
CMP                  | compare two registers
AND                  | bitwise AND
OR                   | bitwise OR
XOR                  | bitwise XOR
ADD                  | addition
SUB                  | subtraction
INC                  | increment
DEC                  | decrement
LSL                  | logical shift to left
LSR                  | logical shift to right
ROL                  | rotate to left
ROR                  | rotate to right
MVIL                 | move immediate data into lower half of reg
MVIH                 | move immediate data into higher half or reg
CALL                 | call subroutine (address in register)
LD                   | load from memory (address in register)
ST                   | store into memory (address in register)
BZ                   | branch if register is zero (address in register)
BNZ                  | branch if register isn't zero (address in register)

## Instruction explanation

There is only quick explanation of meaning individual instruction. If you want to see binary format, see isa.xlsx file in doc folder.

### Program control instructions
These instruction control program flow. In this group are instruction RET, RETI, CALLI, BZI, BNZI, CALL, BZ and BNZ.

Instruction RETI is intended for returning from interrupt service routine. It is necessary inform interrupt driver about completing the ISR. So, this is reason why there is RETI.

Instruction RET, CALL and CALLI are for implementing subroutines. Instruction CALL is similar to CALLI, both call subroutine and store return address into stack. But instruction CALL excepting absolute address of subroutine. Instruction CALLI, on the another hand, excepting register where the subroutine address is stored. Instruction RET will take return address from stack and continue normal program execution.

There are also instruction for conditional jumps. They are BZI, BNZI, BZ and BNZ. BZ mean "branch zero" and BNZ mean "branch nonzero", suffix I mean where address to jump is stored. If there is I in instruction, address is stored in some register, instruction without I have address in their instruction word.

There isn't any flags for conditional jumps, for example, instruction BZ jump when in specified register is zero, if there is another value, it will continue without jumping.

### Memory instructions
These instruction work with memory. They are LD, LDI, ST, STI, PUSH and POP. 

PUSH and POP are instruction for stack operation. PUSH save data from specified register into stack and decrement stack pointer. POP instruction increment stack pointer and then store data from stack into specified register.

Instruction LD and LDI load data from memory into specified register. Memory is organized as 32b words and these instruction work only with 32b words. Instruction LD have address in it's instruction word and LDI use address from specified register.

Instruction ST and STI are similar to LD and LDI, but they are load data into memory. 

### Data move instructions

Instruction that are intended for moving data. There are only three instruction of this type. First is MOV. MOV instruction move data from one register into another. Actually, copy from one register into another. 

Another two instruction from this group are MVIH and MVIL. Both are intended for loading immediate values into register, but because there are 32bit register, instruction are 32bit wide and there have to be space for opcode in instruction word, MVI instruction is splitted into MVIH and MVIL. MVIL will load lower 16b into specified register and MVIH upper 16bit.