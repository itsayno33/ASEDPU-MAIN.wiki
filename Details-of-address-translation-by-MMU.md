# Details of address translation by MMU #

---

## summary ##

In this unit, both virtual address and physical address size are 64 bits.  
However, it does not assume that the physical memorys are provided for 64 bits area (that is, 16Ei bytes).   


Each process has a "process ID."
The process ID is guaranteed to be unique within the system.  
The bit length of the process ID is 32 bits. That is, up to 4Mi processes can be created in the system at the same time.


The virtual address space and physical address space are linked by the process ID.   
The physical address is calculated by the following:

1. Get the pointer of physical **memory** page map from physical **segment** page map that obtained from the process ID.
2. Get the physical base address from physical **memory** page map that obtained from the physical **segment** page map.
3. Add the offset part from virtual address.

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
> + Pointer to physical memory segment map for **code** area (physical address)
> + Pagemap size for **code** area
> + Pointer to physical memory segment map for **data** area (physical address)
> + Pagemap size for data area
> + Virtual memory size of the process

The above physical memory segment maps (for code or data) are used for address conversion.

In addition, the difference between the code area and the data area is that the former is read-only and the latter is readable and writable.   
The code area and the data area are distinguished by the MSB (most significant bit) of the virtual address. If the MSB is "0", it is the code area, and if it is "1", it is the data area.


## Address conversion method ##

---

### Case where the physical memory map size is 4Mi bytes ###

In the virtual address, MSB is "0" and the upper 5 bits represent a line on the memory segment map, the next 5 bits represent a line on the memory page map, and the remaining 22 bits represent an offset on the map.

This case is mainly used in the *code* area.


### Case where the physical memory map size is 4Ki bytes ###

In the virtual address, MSB is "1" and the upper 9 bits represent a line on the memory segment map, the next 10 bits represent a line on the memory page map, and the remaining 12 bits represent an offset on the map.

This case is mainly used in the *data* area.


### Address calculation algorithm ###

The calculation method is the same whether the map size is 4Mi bytes or 4Ki bytes.

 1. The process management information is accessed from the process ID, and if the virtual address MSB is "0", the code segment map is referenced, and if it is "1", the data segment map pointer is referenced.
 2. Gets the page map pointer stored in the high-order bit row of the map table pointed to by the segment map pointer.
 3. Get the top address of the target physical memory table from the page map table.
 4. Add the lower part (ie offset) of the virtual address to the obtained top address.

This completes the physical address.
