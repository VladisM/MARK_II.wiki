Instruction              | Explanation
-------------------------|---------------------
** RET **                | return from subroutine
** RETI **               | return from interrupt
** CALLI **              | call subroutine (address in instruction)
** PUSH **               | store register into stack
** POP **                | get data from stack
** LDI **                | load from memory (address in instruction)
** STI **                | store into memory (address in instruction)
** BZI **                | branch if register is zero (address in instruction)
** BNZI **               | branch if register isn't zero (address in instruction)
** MOV **                | move data between register
** CMP **                | compare two registers
** AND **                | bitwise AND
** OR **                 | bitwise OR
** XOR **                | bitwise XOR
** ADD **                | addition
** SUB **                | subtraction
** INC **                | increment
** DEC **                | decrement
** LSL **                | logical shift to left
** LSR **                | logical shift to right
** ROL **                | rotate to left
** ROR **                | rotate to right
** MVIL **               | move immediate data into lower half of reg
** MVIH **               | move immediate data into higher half or reg
** CALL **               | call subroutine (address in register)
** LD **                 | load from memory (address in register)
** ST **                 | store into memory (address in register)
** BZ **                 | branch if register is zero (address in register)
** BNZ **                | branch if register isn't zero (address in register)