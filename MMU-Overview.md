# About MMU #

## Overview ##

MMU stands for "Memory Management Unit."   
The main functions are as follows:

1. Manages the relationship between the "virtual address" used inside ASEDPU and the "physical address" of the implemented memory.
2. Functions with low versatility such as DRAM refresh are left to each memory unit.
3. Manages the L1 cache implemented in ASEDPU

---

## Feature summary ##

### Convert virtual address to physical address ###

In the virtual address space, each process has an independent space.
(However, the exception is the common memory area for all processes and the common area for inter-process communication)

Incidentally, each thread in the process shares the virtual memory space of the process.

Each process has a "process ID".
The process ID is guaranteed to be unique within the system.

Therefore, the process ID is used to associate the virtual address space with the physical address space.

*[Click here for details.][MMU Convert details]*

### About L1 cache ###

Currently under consideration. 
I plan to write it soon.

---


[MMU Convert details]: https://github.com/itsayno33/ASEDPU-MAIN/wiki/Details-of-address-translation-by-MMU  "Link of the MMU Convert details"


