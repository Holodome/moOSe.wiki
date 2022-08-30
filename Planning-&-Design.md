# Planning & Design

> This page is a collection of thoughts about the project written prior to starting work on it. 

## Abstract Goals

This project aims to be a companion in journey of exploring Operating systems and their architecture. 
The inspiration for writing is taken from reading rationale and explanations of various operating system and computer architecture concepts found in books and articles. Writing operating system is allegedly the best way of learning how they work. 

### Compilation and linking 

Operating systems are considered by many as resource management programs. However, apart from that, operating systems solve many problems related to its actual usage. One of the most complicated being is how userspace programs are run (just look at all the books on linkers and loaders). This is inspiration for taking a deep dive in this kind of systems. It is ceratin that operating system implements program loader in some way. However, more fun is to be able to compile and run programs inside it. Many early operating systems solved these programs with inventing their own object format. If we decide to use ELF however, compiling and linking can be done in standard-conforming way using open source compilers and linkers. But as additional goal it is interesting to implement working compiler, loader and linker fully on our own.
Main compilation would still be done using something like GCC, but being able to compile OS and everything inside it using in-house tools speaks a lot about its maturity. 

## Concrete goals

- Kernel confirming to POSIX, able to run GNU programs (like bash, git)
- Compiler, Linker and Loader