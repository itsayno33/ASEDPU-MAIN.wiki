# List of the register's groups #

+ Data registers
    + 64-bit integer/logical registers × 32
        + No. 0 to 7 are preferentially used by 1-byte or 2-byte instructions.
    + 64-bit floating point registers × 32
        + No. 0 to 3 are preferentially used by 2-byte instructions.
    + 128-bit floating point registers × 16
        + No. 0 to 3 are preferentially used by 2-byte instructions.

+ Address registers
    + 32-bit General-purpose address registers  × 32
        + No. 0 to 7 are preferentially used by 1-byte or 2-byte instructions.

+ Special handling registers (These cannot be read or written directly in general mode. Operate with dedicated instructions)
    1. Process ID register (32 bits)
    1. Pointer to Process information area (32 bits)
    1. Pointer to Thread information area (32 bits)
    1. Program counter (32 bits)
    1. Stack pointer (32 bits)
    1. Hash pointer (32 bit)
    1. Flag register (16 bits)
        + Status flags
            + Zero-flag (2 bits)
                + "00" → Case where the contents are zero due to register value check, memory value check, calculation result, etc.
                + "01" → As a result of the above, all bits are "1".
                + reserved
                + "11" → In cases other than the above.
            + Carry flag (1 bit)
                + "0" → No overflow in calculation result.
                + "1" → Calculation result overflows.
            + Truth Flag (1 bit)
                + "0" → False with the previous authenticity test instruction.
                + "1" → True with the last authenticity test instruction with the previous authenticity test instruction.
        + Comparison flag (3 bits)
            + "000" → The values are equal.
            + "001" → The values are't
equal.
            + "010" → The Source side is large.
            + "011" → The Destination side is equal or large.
            + "100" → The Destination side is large.
            + "101" → The Source side is equal or large.
            + "110" → reserved. (by default, Incomputable or indeterminate)
            + "111" → Incomputable or indeterminate.