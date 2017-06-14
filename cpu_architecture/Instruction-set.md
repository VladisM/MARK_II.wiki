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

Instruction that are intended for moving data. There are only four instruction of this type. First is MOV. MOV instruction move data from one register into another. Actually, copy from one register into another.

Another two instruction from this group are MVIH and MVIL. Both are intended for loading immediate values into register, but because there are 32bit register, instruction are 32bit wide and there have to be space for opcode in instruction word, MVI instruction is splitted into MVIH and MVIL. MVIL will load lower 16b into specified register and MVIH upper 16bit.

Last instruction for moving is MVIA. MVIA is similar to MVIL and MVIH, but constant for loading is 24bit wide. Because
address bus of MARK II CPU is 24bit wide, this instruction is perfect for loading address into registers.

### Computation instructions

These instruction are intended for computation on the data. MARK II CPU use three operand arithmetic, so you have to specify three register, two for operand, and one for result. But, there are also few instruction where only one operand is used, for example increment instruction.

CPU is able to do basic bitwise operations, concretely AND, OR, XOR. There are also ADD and SUB instruction for adding and subtracting, be ware there is no overflow control.

Instructions IND and DEC instructions for incrementing and decrementing register, these instruction use only two operand, one for input operand and second for result.

There are also shifting instructions LSL, LSR, ROL and ROR. LSL for logical shift to left, LSR for logical shift to right, ROL for rotate to left and ROR for rotate to right. You can also specify distance from 0 to 15. Shift and rotations are done in barrel shifter.

### Special instructions

Currently there is only one special instruction and that is CMP. This instruction is mandatory for branching. With this instruction you can compare two register with specified comparison type and store 1 if "expression" is true or 0 if false, into specified register.

## List of instruction

Instruction          | Explanation                                             | Comment
---------------------|---------------------------------------------------------|--------------------------------------------
RET                  | SP++; PC <= mem(SP)                                     | return from subroutine
RETI                 | SP++; PC <= mem(SP)                                     | return from interrupt
CALLI rA             | mem(SP) <= PC; SP--; PC <= reg(rA)                      | call subroutine (address in register)
PUSH rA              | mem(SP) <= reg(rA); SP--                                | store register into stack
POP rA               | SP++ reg(rA) <= mem(SP)                                 | get data from stack
LDI rA rB            | reg(rB) <= mem(reg(rA))                                 | load from memory (address in register)
STI rA rB            | mem(reg(rB)) <= reg(rA)                                 | store into memory (address in register)
BZI rA rB            | if reg(rA) = 0 then PC <= reg(rB)                       | branch if register is zero (address in register)
BNZI rA rB           | if reg(rA) != 0 then PC <= reg(rB)                      | branch if register isn't zero (address in register)
MOV rA rB            | reg(rB) <= reg(rA)                                      | move data between register
CMP Comp rA rB rC    | if reg(rA) „Comp“ reg(rB) then reg(rC) <= 1             | compare two registers
AND rA rB rC         | reg(rC) <= reg(rA) AND reg(rB)                          | bitwise AND
OR  rA rB rC         | reg(rC) <= reg(rA) OR reg(rB)                           | bitwise OR
XOR rA rB rC         | reg(rC) <= reg(rA) XOR reg(rB)                          | bitwise XOR
ADD rA rB rC         | reg(rC) <= reg(rA) + reg(rB)                            | addition
SUB rA rB rC         | reg(rC) <= reg(rA) - reg(rB)                            | subtraction
INC rA rB            | reg(rB) <= reg(rA) + 1                                  | increment
DEC rA rB            | reg(rB) <= reg(rA) - 1                                  | decrement
LSL Dist rA rB       | reg(rB) <= reg(rA) left shift by "Dist"                 | logical shift to left
LSR Dist rA rB       | reg(rB) <= reg(rA) righ shift by "Dist"                 | logical shift to right
ROL Dist rA rB       | reg(rB) <= reg(rA) left rotate by "Dist"                | rotate to left
ROR Dist rA rB       | reg(rB) <= reg(rA) righ rotate by "Dist"                | rotate to right
MVIL rA Cons16       | reg(rA) <= (reg(rA) AND 0xFFFF0000) OR "Cons16"         | move immediate data into lower half of reg
MVIH rA Cons16       | reg(rA) <= (reg(rA) AND 0x0000FFFF) OR ("Cons16" << 16) | move immediate data into higher half or reg
CALL Addr            | mem(SP) <= PC; SP--; PC <= Addr                         | call subroutine (address in instruction)
LD Addr rA           | reg(rA) <= mem(Addr)                                    | load from memory (address in instruction)
ST rA Addr           | mem(Addr) <= reg(rA)                                    | store into memory (address in instruction)
BZ rA Addr           | if reg(rA) = 0 then PC <= Addr                          | branch if register is zero (address in instruction)
BNZ rA Addr          | if reg(rA) != 0 then PC <= Addr                         | branch if register isn't zero (address in instruction)
MVIA rA Addr         | reg(rA) <= Addr                                         | load 24b constant into specified register
