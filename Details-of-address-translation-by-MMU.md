# Details of address translation by MMU #

---

## summary ##

Each process has a "process ID."   
The process ID is guaranteed to be unique within the system.


The virtual address space and physical address space are linked by the process ID.


The physical address is calculated by adding the following two.

1. The physical address of physical memory page map obtained from the process ID.
2. Offset part of virtual address.

---

## Explanation ##

Holds the process ID table in physical memory.    
A physical address is obtained by calculation based on process ID and virtual address.

The MMU stores a (physical address) pointer to the process ID table.   
The physical memory management information of the process is stored at the destination indicated by the pointer.

The process physical memory management information includes the following:

> ### Process physical memory management  information ###
> + Process ID
> + Process execution mode
>     + Supervisor modes 0 to 3
>     + Process management mode
>     + Thread management mode
>     + General mode
> + Pointer to physical memory page map for code area (physical address)
> + Pagemap size for code area
> + Pointer to physical memory page map for data area (physical address)
> + Pagemap size for data area
> + Virtual memory size of the process

The above physical memory page maps are used for address conversion.

---


