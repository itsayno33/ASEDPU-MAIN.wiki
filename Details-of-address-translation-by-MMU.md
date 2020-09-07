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
> + Map size for **code** area
> + Pointer to physical memory segment map for **data** area (physical address)
> + Map size for **data** area
> + Virtual memory size of the process

The above physical memory segment maps (for code or data) are used for address conversion.

In addition, the difference between the code area and the data area is that the former is read-only and the latter is readable and writable.   
The code area and the data area are distinguished by the MSB (most significant bit) of the virtual address. If the MSB is "0", it is the code area, and if it is "1", it is the data area.


## Address conversion method ##

---

### Case where the physical memory map size is 4Mi bytes ###

The upper 32bits of the virtual address is the process ID.   
In the lower 32bits of virtual address,
+ MSB is "0".
+ The next 1bit is fixed to "0".
+ The following 4bits represent a offset on the memory segment map.
+ The next 4bits represent a offset on the memory page map.
+ The remaining 22bits represent an offset on the physical address.

This case is mainly used in the *code* area.


### Case where the physical memory map size is 4Ki bytes ###

The upper 32bits of the virtual address is the process ID.   
In the lower 32bits of virtual address,
+ MSB is "1".
+ The next 1bit is fixed to "0".
+ The following 9bits represent a offset on the memory segment map.
+ The next 9bits represent a offset on the memory page map.
+ The remaining 12bits represent an offset on the physical address.

This case is mainly used in the *data* area.


### Address calculation algorithm ###

The calculation method is the same whether the map size is 4Mi bytes or 4Ki bytes.

1. The process management information is accessed from the process ID, and if the virtual address MSB is "0", the **code segment** map pointer is referenced, and if it is "1", the **data segment** map pointer is referenced.
2. Get the page map pointer from the segment map. This offset is due to the upper part of the virtual address.
3. Get the base address of the target physical memory from the page map table.  This offset is due to the middle part of the virtual address.
4. Add the lower part (ie offset) of the virtual address to the obtained base address.

This completes the physical address.
