# n-bit Gates

## Overview

To move beyond single-bit logic, the project introduces parameterized n-bit versions of all basic gates. Instead of manually rewriting each gate for wider operands, a consistent pattern is used: every multi-bit module is constructed by instantiating the 1-bit gates across each bit position.

This design provides:

- Scalability  
- Code reuse  
- Clear modularity  
- Easy adaptation to new bit-widths  

All n-bit gates follow the same structural pattern and are driven by the `WIDTH` parameter.

## Gate Structure

An n-bit gate module typically follows this form:

```verilog
module AND_nbit #(parameter WIDTH = 4) (
    input  [WIDTH-1:0] in1,
    input  [WIDTH-1:0] in2,
    output [WIDTH-1:0] out
);

    genvar i;
    generate
        for (i = 0; i < WIDTH; i = i + 1) begin : loop
            AND and_instance (
                .in1(in1[i]),
                .in2(in2[i]),
                .out(out[i])
            );
        end
    endgenerate
endmodule
```

Every gate follows this structure