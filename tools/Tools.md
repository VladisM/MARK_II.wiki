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

# Usage help for tools.

## Assembler

    Example usage: assembler main.asm

    Arguments:
        -h --help           Print this help.
        -o --output         Output object file name.
           --skip-linker    Generate relocatable loader module instead object file.
                            Can be used for skipping linker if linking is not
                            needed.
           --version        Print version number and exit.


Assembler take one file with ".asm" and translate it into object file ".o". Object files are
then readed by linker and linked together into loadable module ".ldm". You can skip linker step
by specifiing "--skip-linker" argument.

Please note, if you use preprocessor directive "#include file.asm", you don't need this file linked, because
preprocessor take whole "file.asm" and paste it into current file. Linker is needed when you used
pseudoinstruction ".IMPORT label".

## Linker

    Example usage: linker example1.o example2.o

    Arguments:
        -h --help           Print this help.
        -o <file>           Output LDM file name. If not specified, name of first
                            object file will be used.
           --version        Print version number and exit.


Link multiple object files into one loadable module. Linker is necessary when you split
your code into multiple files and use ".EXPORT label" and ".IMPORT label" pseudoinstructions.

In that case just compile each file separed and then call:

    # linker file1.o file2.o

## ldm2mif

    Example usage: ldm2mif example.ldm

    Arguments:
        -h --help           Print this help.
        -o <file>           Output MIF name. If not specified name of input file
                            will be used.
        -r <address>        Relocate source. Addjust immediate addresses of these
                            instructions that use relative addresing using labels.
                            You have to specify <address> in hex where the code
                            will be stored. Default value is 0x000000.
        -s <size>           Size of memory, default value is 8. Memory range is
                            from 0 to 2^<size>.
           --version        Print version number and exit.

This simple tool is used to convert loadable module into ".mif" files for Quartus.
You can specify size of memory and also base address of memmory. All relative symbols (like jump into
labels) will be recalculated relative to the base address.

## disassembler

    Example usage: disassembler uart.ldm

    Arguments:
        -h --help           Print this help.
        -o --output         Output file name.
           --version        Print version number and exit.

Read compiled loadable module and translate it back to assembler source codes.

## loader

    Example usage: loader -b 0x400 -p /dev/ttyUSB0 example.ldm

    Arguments:
        -h --help           Print this help.
        -b <address>        Base address, using hex C like syntax, to store source.
                            Loader also perform relocation of the given source to
                            this address.
        -p <port>           Port where MARK-II is connected. For example
                            /dev/ttyUSB0.
           --baudrate       Set baudrate for port. Default value is 1200.
           --version        Print version number and exit.

Simple tool for loading programs into CPU using UART. Simply specify the base address where you want store
your code, specify port where MARK-II is connected and wait. MARK-II must be connected before sending started.

## emulator

    Example usage: emulator -g -p /dev/pts/2 -r rom.eif

    Arguments:
        -h --help           Print this help and exit.
        -p --port           Device where uart0 will be conected. Can be
                            /dev/pts/2 for example.
        -r --rom            Filename of file that will be loaded into rom0. Have to
                            be .eif format.
        -g --gui            Run with simple GUI.
           --version        Print version number and exit.

Great way to test your program and get in touch with MARK-II. Enable execution of programs in almost same way like
real HW. Also emulate uart0 so you can connect serial port monitor.
