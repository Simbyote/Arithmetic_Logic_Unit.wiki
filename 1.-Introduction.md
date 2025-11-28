# Overview

This project implements a modular Arithmetic Logic Unit in Verilog using a hierarchical and parameterized design approach. The system begins with primitive 1-bit logic gates, expands into n-bit versions of those gates, incorporates arithmetic modules such as adders, subtractors, multipliers, and dividers, and finally introduces a multi-cycle controller to coordinate sequential operations.

The implementation emphasizes:

- Clear separation between combinational and sequential logic  
- Reusable, parameterized hardware components  
- A hierarchical structure that allows small blocks to scale into complex units  
- Test-driven development through exhaustive testbenches and waveform inspection  
- Hardware-accurate execution using finite-state machines for multi-cycle operations

This ALU serves both as an instructional exploration of digital design and as a functional subsystem suitable for integration into future CPU or FPGA projects.

---

# Background

The ALU was developed in stages, beginning with foundational logic gates and advancing toward increasingly complex modules. Early project phases focused on correctness, clarity, and modularity, ensuring that every component could be understood independently.

Work began with:

- Basic 1-bit gates (AND, OR, XOR, NOT, etc.)  
- A parameterized n-bit gate framework  
- A flexible arithmetic shifter designed for both logical and arithmetic shifting  
- Initial arithmetic units such as addition and subtraction

These components established the building blocks for more advanced structures. As the project progressed, multiply and divide operations were added using iterative, multi-cycle logic driven by internal state machines. Later phases shifted toward architectural refinement, culminating in the design of a top-level ALU controller coordinating all submodules.
