Simple memory for program store. CPU can read program from this but
it is not able to write data there.

Memory is implemented in same way as RAM, but write signals
is not present there. Content of ROM is specified in corespondenting ".mif"
memory inicialization files. These files are readed during synthesis of SoC into
FPGA.
