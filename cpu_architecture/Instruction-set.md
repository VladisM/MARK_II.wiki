Instruction              | Explanation
-------------------------|---------------------
**MOV RA RB**            | move reg RB into RA
**MVIL RA cons16**       | RA = (RA and x"FFFF0000") or cons16  
**RET**                  | return from subrutine
**ADD RA RB**            | RA = RA + RB
**SUB RA RB**            | RA = RA - RB 
**OR RA RB**             | RA = RA or RB
**AND RA RB**            | RA = RA and RB
**NOT RA**               | RA = ~RA
**XOR RA RB**            | RA = RA xor RB
**ROL RA**               | RA = RA << 1
**ROR RA**               | RA = RA >> 1
**INC RA**               | RA = ++RA
**DEC RA**               | RA = --RA
**MVIH RA cons16**       | RA = (RA and x"0000FFFF") or (cons16 << 16)  
**RETI**                 | return from interrupt
**CALL addr20**          | call subroutine at addr20, store PC at stack
**LD RA addr20**         | RA = mem[addr20]
**ST RA addr20**         | mem[addr20] = RA
**BEQ RA RB addr20**     | if RA == RB then PC = addr20
**BNE RA RB addr20**     | if RA != RB then PC = addr20
**BLT RA RB addr20**     | if RA < RB then PC = addr20
**BLTU RA RB addr20**    | if RA < RB then PC = addr20 (comparing unsigned)
**BGE RA RB addr20**     | if RA >= RB then PC = addr20
**BGEU RA RB addr20**    | if RA >= RB then PC = addr20 (comparing unsigned)
