# Recursive make

Build system is based on recursive Makefile's.
However unlike Linux, moOSe uses include-based make instead of call-based. That means parent directory
includes Makefile for subdirectory it wants to compile, making one big Makefile in the end.

# File extensions

- .c - c source file
- .s - assembly source file
- .ld - linker script
- .o - object file (compiled .c or .s)
- .elf - object file (but is composed of other object files and made using linker script)
- .bin - binary version of .elf
- .img - resulting name for os image file