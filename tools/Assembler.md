Simple two pass assembler for MARK-II is written in python 2.7 and is tested under Linux. Assembler have basic support for macros and conditional translation. In combination with linker, this simple assembler is able to do everything you need, for development.

# Preprocessor

Assembler have build-in preprocessor. This preprocessor have one pass architecture, due this it isn't able to perform any forward declarations and any recursions in macros.

## Preprocessor commands

    #define symbol    -   define an symbol that is used ONLY with conditional assembly

    #ifdef symbol     -   if symbol is defined, assembler will parse following code,
                          otherwise code will be skipped to the nearest #endif
                          note: "#if" block can be nested

    #ifndef symbol    -   same as #ifdef but assembly code when symbol does not exist

    #endif            -   identify end of condition assembly block

    #include file     -   include file into current buffer

    #macro name parms -   define an new macro, everithing up to #endmacro will be
                          body of new macro

    #endmacro         -   close macro body and write it into macro table

# Macros

Macro is small sequence of code that can be simple defined once and pasted into code many times. Lets say there is an macro called "setLed". You can invoke it with code like this:

    $setLed

Prefix $ is mandatory when invoking macro and tell the preprocesor "I wan't paste macro setLed here!". Preprocesor then take body of setLed macro and paste it into output buffer.

Macro can be defined using #macro and #endmacro preprocesor commands. For example we will define macro setLed.

    #macro setLed
        MVIL R1 0x0001
        ST R1 PORTA
    #endmacro

## Arguments

Macros can have arguments in ther definition. This feature is used in same way as argument in C functions. For first you have to define macro with argument in name. Let's say we want an macro "send" for sending by urat. This macro will have one argument - byte to send. Code should look something like this:

    #macro send byte
        ;some code for prepare sending
        ST byte UDR0
    #endmacro

Well, now we have macro defined, we will use it somewhere in the code like this:

    $send 0xAA

Value "0xAA" will be automaticaly placed everywhere "byte" is written, when macro is invoking.

## Limitations

   * Macros can't be nested.
   * Macro have to be defined before invoking.

# Numbers

Numbers are parsed in C like form so:

    0x10    -   hexadecimal number, 16 in decimal form
    0b1010  -   binary number, 9 in decimal form
    74      -   decimal number 74

# Labels

When they are defined, they have to be followed with semicollon ':'. When used (eg. with CALL instruction), semicollon is not used anymore. Example code:

    halt:
        OR R0 R0 R0
        BZ R0 halt

# PseudoInstructions

They have to start with dot '.'. They are used for controlling assembler.

    .CONS name value    -   Set constant <name> with contain <value>. Assembler
                            simply replace all <name> in source code with <value>.
                            This is not an macro and only numeric values can be
                            processed!

    .ORG value          -   Set location counter to specified location during pass1.

    .DAT word*          -   Reserve space in memory at current location with size for
                            all words. Memory is then filled with them. Every word
                            have to be separed with space.

    .DS size            -   Only reserve space in memory at current location with size
                            <size> in words.

    .EXPORT name        -   Export label for use in another object file. This
                            pseudoinstruction create an special symbol. Special
                            symbols are then printed into object file for linker.

    .IMPORT name        -   Import exported label from another object file. This
                            pseudoinstruction create an special symbol. Special
                            symbols are then printed into object file for linker.

    .MVI register value -   Load register with 32b value. This is usefull when
                            you want load constants into registers.
