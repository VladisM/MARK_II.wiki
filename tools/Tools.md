MARK II is not only SoC, there is also several tools that will help
you to write software for MARK_II. They are writen in Python and are placed in
tools directory. Tools are primary intended for using under linux with python 2.7.

Tools consist from:

* Assembler - translate programs from symbolic language into machine code
* Linker - link multiple object files into loader module
* Emulator - emulate part of the SoC
* Disassembler - disassemble programs from machine code
* ldm2mif - script that convert loader module into mif and also can perform relocation
* Loader - perform relocation and load program into memory with serial bootloader

Typical workflow is on following image.

![workflow](https://raw.githubusercontent.com/wiki/VladisM/MARK_II/img/toolworkflow.png)
