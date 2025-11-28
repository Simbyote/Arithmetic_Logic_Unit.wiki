# Basic Logic Gates

## Overview

The foundation of the ALU is built on simple 1-bit logic gates. These gates form the lowest layer of the hierarchy and are reused throughout the system. By implementing them explicitly rather than relying solely on Verilog operators, the design stays modular, transparent, and easy to extend.

Implemented gates include:

- AND  
- OR  
- XOR  
- NOT  
- NAND  
- NOR  
- XNOR  

Each gate is written as an individual module, which allows the system to scale cleanly when wrapping these primitives into n-bit structures later.

## Example: AND Gate

```verilog
module AND (
    input  in1,
    input  in2,
    output out
);
    assign out = in1 & in2;
endmodule
```
Derived gates such as NAND follow the same pattern, using combinations of primitive gates:
```verilog
module NAND (
    input  in1,
    input  in2,
    output out
);
    wire temp;
    AND and_instance (.in1(in1), .in2(in2), .out(temp));
    NOT not_instance (.in(temp), .out(out));
endmodule
```