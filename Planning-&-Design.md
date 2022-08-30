# Planning & Design

> This page is a collection of thoughts about the project written prior to starting work on it. 

## Abstract Goals

This project aims to be a companion in journey of exploring Operating systems and their architecture. 
The inspiration for writing is taken from reading rationale and explanations of various operating system and computer architecture concepts found in books and articles. Writing operating system is allegedly the best way of learning how they work. 

### Compilation and linking 

Operating systems are considered by many as resource management programs. However, apart from that, operating systems solve many problems related to its actual usage. One of the most complicated being is how user space programs are run (just look at all the books on linkers and loaders). This is inspiration for taking a deep dive in this kind of systems. It is certain that operating system implements program loader in some way. However, more fun is to be able to compile and run programs inside it. Many early operating systems solved these programs with inventing their own object format. If we decide to use ELF however, compiling and linking can be done in standard-conforming way using open source compilers and linkers. But as additional goal it is interesting to implement working compiler, loader and linker fully on our own.
Main compilation would still be done using something like GCC, but being able to compile OS and everything inside it using in-house tools speaks a lot about its maturity. 

Creating compiler on par with llvm or gcc is impossible. Optimization level required to make things run at acceptable speed requires a lot of time spent in optimizations, which are incredibly complicated topic. However, doing basic things like dead code elimination, and possibly, register allocation and inlining is achievable. 

The strategy for this is develop compiler parallel to OS, and ship it in the final version.

### Self-hosted user space

Fun idea to implement is to create fully self-hosted user space. On surface level this means that compiler should be present on-board that is able to compile any other program user might want. These programs can include gnu core utilities, and other simple programs that compiler can guarantee support for. 

Additionally, necessary to make the OS operate fully on its own it needs to be provided with shell. Using bash would mean shipping it along with system image, which contradicts to the idea of self hosted system.

Basic self-hosted system should have only two programs: shell that user operates on and compiler being able to compile programs. This, of course, can be extended with full-feature compilers, like gcc. But on the surface that is all.  

## Concrete goals

- Kernel confirming to POSIX
- Able to run GNU programs (like bash, git)
- Compiler, Linker and Loader
- System image with shell and compiler
- Implement C stdlib using musl
- ELF file format support