# Arithmetic Shifter

## Purpose

The arithmetic shifter is one of the first major multi-bit modules built from the foundational gate system. It supports bitwise shifts in both directions and handles both logical and arithmetic shifting. This unit becomes essential later for multiplication, division, and standalone shift operations in the ALU.

## Interface

The shifter accepts the following inputs:

- `in`: Input word to be shifted
- `shift`: Control word encoding shift direction, amount, and fill method
- `out`: Shifted result
- `overflow`: Bits shifted out of range

## Control Breakdown

The `shift` input is divided into three logical components:
- **Direction(`shift_dir`)**: Left or right
- **Shift Amount(`shift_amt`)**: Number of positions to shift
- **Fill(`fill_bit`)**: Determines how vacant bits are replaced

## Logical v. Arithmetic Shifts

### Logical Shift

- Vacant bits are filled with `fill_bit`
- best suited for *unsigned* values
- Used for operations like *LSL* or *LSR*

### Arithmetic Shift

- Vacant bits are filled with the *sign bit* (MSB)
- Preserves signature
- Implements ASR behavior

```verilog
// Example pseudocode structure
out = (shift_dir == LEFT)  ? (in << shift_amt) :
      (is_arithmetic)      ? (in >>> shift_amt) :
                             (in >> shift_amt);
```

## Overflow Handling

Bits that shift out of the word are captured in `overflow`, reflecting true hardware-like behavior more closely. In turn, this enables:
- Debugging and waveform interpretation
- Use in subsequent arithmetic sequences
- Accurate emulation of loss of precision