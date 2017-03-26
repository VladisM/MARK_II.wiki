## ROM

ROM is small memory for your program, it can be initialized with content at the synthesizing design into FPGA. This memory have only 1kB (256 words). 

## GPIO

Really simple peripheral but widely used. GPIO consist from two eight bit ports. Each pin in port can be configured as output or input. 

## SysTimer

Simple 24b timer. It will generate interrupt on compare match and then start counting from zero. 

## Interrupt driver

Simple interrupt controller allowing disabling individual interrupts. Also take care about priorities. 

## UART

Universal asynchronous receiver/transmitter is intended for serial comunication with many devices like computers, another microcontrollers, modules and so on. It has build in baud rate generator and also generate interrupts when byte is received or transmitted.

## Timers

Basic 16b timers with PWM output generation and interrupts. Timer can generate interrupt on compare match like SysTimer, on overflow or on both.

## on-chip RAM

Bigger place for data and program. CPU can run program from there too because it is designed as Von Neuman architecture. RAM have 4kB in size, so there are 1024 words. This RAM is faster than external, you can use it for accelerate your programs by storing them here, or at least, store variables here.

## PS2 driver

## VGA driver

## external SRAM