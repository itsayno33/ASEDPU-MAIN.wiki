# List of the register's groups #

+ Data registers
    + 64-bit integer/logical registers × 32
        + No. 0 to 3 are preferentially used by 2-byte instructions.
    + 64-bit floating point registers × 32
        + No. 0 to 3 are preferentially used by 2-byte instructions.
    + 128-bit floating point registers × 16
        + No. 0 to 3 are preferentially used by 2-byte instructions.

+ Address registers
    + 32-bit General-purpose address registers  × 32
        + No. 0 to 7 are preferentially used by 1-byte or 2-byte instructions.

+ Special handling registers (These cannot be read or written directly in general mode. Operate with dedicated instructions)
    + Process ID register (32 bits)
    + Thread ID register (32 bits)
    + Program counter (32 bits)
    + Frame pointer (32 bits)
    + Stack pointer (32 bits)
    + Queue pointer (32 bits)
    + Hash pointer (32 bit)

    + Status flags
        + Zero-flag (2 bits)
            + "00" → Case where the contents are zero due to register value check, memory value check, calculation result, etc.
            + "01" → As a result of the above, all bits are "1".
            + "11" → In cases other than the above.

       + Carry flag (1 bit)
           + "0" → No overflow in calculation result.
           + "1" → Calculation result overflows.
 
    + Comparison flag (2 bits)
        + "00" → The values are equal.
        + "01" → The Source side is large.
        + "10" → The Destination side is large.
        + "11" → Incomputable or indeterminate (throw exception)