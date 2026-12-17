
# 🚀 Day 2 – ABI, Assembly Programming & Basic Verification Flow

> **VSD RISC-V Course | Hands-on Learning Documentation**

Day 2 focuses on understanding the Application Binary Interface (ABI), RISC-V register conventions, memory allocation, assembly programming, Spike simulation, and basic processor verification.

This documentation presents the concepts learned, practical exercises performed, simulation observations, and screenshots captured during the second day of the course.

---

## 📌 1. Learning Objectives

- Understand Application Binary Interface (ABI).
- Explore RISC-V registers and ABI naming conventions.
- Understand memory allocation and stack operations.
- Study load, store and arithmetic instructions.
- Understand C and Assembly interaction.
- Execute RISC-V programs using Spike.
- Explore RV32IM architecture.
- Understand RTL verification and testbench fundamentals.

---

## 🧠 2. Understanding Application Binary Interface (ABI)

### What is ABI?

Application Binary Interface defines the rules that allow separately compiled software components to interact with each other.

It specifies function calling conventions, register usage, parameter passing, return values and stack management.

### RISC-V Register Architecture

RISC-V provides 32 general-purpose integer registers, named x0 to x31. Each register has an ABI name describing its conventional purpose.

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Function arguments |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

**Important observations:**

- x0 always contains zero.
- ra stores the return address.
- sp points to the current stack location.
- a0–a7 are used for function arguments.
- a0 and a1 are conventionally used for return values.
- Saved registers must be preserved across function calls by the callee.

### Function Calling Convention

A function call generally involves passing arguments through registers, saving necessary registers, transferring execution to the called function, performing operations and returning results to the calling function.

---

## 💾 3. Memory Allocation and Stack

Memory plays an important role in program execution.

The stack is a memory region used for function-related data, including local variables, saved registers and return information.

**Important concepts:**

- **Stack Pointer (sp):** Points to the current stack location.
- **Stack Frame:** Memory allocated for a function's execution.
- **Function Call:** May allocate stack space and save registers.
- **Function Return:** Restores the required state and transfers control back.

The standard RISC-V calling convention requires 16-byte stack alignment at procedure entry.

### Load, Store and Arithmetic Instructions

| Instruction | Description |
|---|---|
| LW | Load a word from memory |
| SW | Store a word into memory |
| LD | Load a doubleword (RV64I) |
| SD | Store a doubleword (RV64I) |
| ADD | Add two register values |
| ADDI | Add an immediate value |
| SUB | Subtract register values |

These instructions help understand how data moves between registers and memory.

---

## ⚙️ 4. Practical Lab – RISC-V Environment and Assembly Programming

The practical exercises helped connect theoretical ABI concepts with actual program execution.

### 4.1 RISC-V Development Environment

The development environment was explored using VirtualBox to access the RISC-V programming setup.

![VirtualBox RISC-V Environment](images/VirtualBox_RISK%20V_16_12_2026_19_08_26.png)

*Figure 1: VirtualBox environment used for RISC-V practical exercises.*

### 4.2 Custom 1 to 9 Counter

A custom counter program was explored to understand basic programming logic, iteration and program execution.

![Custom 1 to 9 Counter](images/1to9custom.png)

*Figure 2: Custom counter program.*

### 4.3 Assembly Representation

The counter program was examined at the assembly level to understand how high-level programming logic translates into lower-level instructions.

![Assembly Representation](images/assembly_of_1to9counter.png)

*Figure 3: Assembly representation of the custom counter.*

**Learning outcome:** Understood how high-level programming logic can be represented using RISC-V assembly instructions.

---

## 🔬 5. Spike Simulation and RV32IM Execution

### 5.1 Understanding Spike

Spike is a RISC-V ISA simulator that allows programs to execute in a simulated RISC-V environment.

It helps observe instruction execution and understand processor behaviour without requiring physical RISC-V hardware.

![Spike Simulation](images/spike.png)

*Figure 4: Spike simulation environment.*

### 5.2 RV32IM Architecture

RV32IM represents a 32-bit RISC-V architecture consisting of:

- **RV32I:** Base 32-bit integer instruction set.
- **M Extension:** Integer multiplication and division instructions.

The M extension provides additional arithmetic capabilities.

### 5.3 RV32IM Execution

The lab explored the RV32IM execution environment and its output.

![RV32IM Execution](images/rv32im.png)

*Figure 5: RV32IM execution.*

![RV32IM Output](images/rv32im_out.png)

*Figure 6: Output observed during RV32IM execution.*

**Learning outcome:** Gained practical exposure to RISC-V instruction execution and simulation using Spike and RV32IM.

---

## 🧪 6. Introduction to Basic Verification Flow

Verification is an important stage in digital design. It helps determine whether a hardware design behaves according to its intended functionality.

### 6.1 What is RTL?

Register Transfer Level (RTL) describes digital hardware in terms of data transfers between registers and the operations performed on that data.

### 6.2 PicoRV32 RTL

PicoRV32 is an open-source RISC-V processor implementation. Exploring its RTL provides an introduction to how processor functionality is described using hardware description languages.

![PicoRV32 RTL](images/picorv32_rtl.png)

*Figure 7: PicoRV32 RTL exploration.*

### 6.3 Understanding a Testbench

A testbench is a verification environment used to apply inputs to a design and observe its outputs.

It helps check whether a design produces the expected behaviour under different test conditions.

![Verification Testbench](images/testbench.png)

*Figure 8: Verification testbench.*

### 6.4 Basic Verification Flow

1. Obtain the RTL design.
2. Understand the design functionality.
3. Create or examine the testbench.
4. Apply input stimulus.
5. Simulate the design.
6. Observe and verify the outputs.

### 6.5 Icarus Verilog

Icarus Verilog (iverilog) is an open-source Verilog compiler and simulator.

It can compile Verilog RTL and testbench files and execute simulations to examine the design's behaviour.

**Learning outcome:** Understood the relationship between RTL, testbenches and simulation-based verification.

---

## 📸 7. Additional Lecture and Lab Screenshots

The following screenshots provide additional visual documentation of the Day 2 learning sessions and practical exercises.

### Additional Lab Screenshot 01

![Day 2 Screenshot 1](images/img1.png)

### Additional Lab Screenshot 02

![Day 2 Screenshot 2](images/img2.png)

### Additional Lab Screenshot 03

![Day 2 Screenshot 3](images/img3.png)

### Additional Lab Screenshot 04

![Day 2 Screenshot 4](images/img4.png)

### Additional Lab Screenshot 05

![Day 2 Screenshot 5](images/img5.png)

### Additional Lab Screenshot 06

![Day 2 Screenshot 6](images/img6.png)

### Additional Lab Screenshot 07

![Day 2 Screenshot 7](images/img7.png)

### Additional Lab Screenshot 08

![Day 2 Screenshot 8](images/img8.png)

### Additional Lab Screenshot 09

![Day 2 Screenshot 9](images/img9.png)

### Additional Lab Screenshot 10

![Day 2 Screenshot 10](images/img10.png)

---

## 📊 8. Key Learning Outcomes

After completing Day 2, I gained an understanding of:

- Application Binary Interface and its importance.
- RISC-V general-purpose registers and ABI names.
- Function calling conventions.
- Memory allocation and stack management.
- Load, store and arithmetic instructions.
- C and Assembly interaction.
- RISC-V program simulation using Spike.
- RV32IM architecture and execution.
- RTL design and testbench fundamentals.
- Basic simulation-based verification.

---

## 🔗 9. Tools and Technologies Explored

| Tool / Technology | Purpose |
|---|---|
| RISC-V | Open Instruction Set Architecture |
| Assembly Language | Low-level programming |
| Spike | RISC-V ISA simulation |
| RV32IM | 32-bit RISC-V execution environment |
| PicoRV32 | RISC-V processor RTL |
| Icarus Verilog | Verilog simulation |
| Testbench | Hardware verification |
| VirtualBox | Development environment |

---

## 🎯 10. Conclusion

Day 2 provided practical exposure to the software and verification aspects of RISC-V processor design.

The sessions helped build an understanding of how application software interacts with processor architecture through ABI conventions, how instructions operate on registers and memory, and how simulation and verification are used to examine processor behaviour.

These concepts establish a foundation for understanding the internal architecture and implementation of a RISC-V processor in the upcoming sessions.

---

**Course:** VSD RISC-V Course  
**Day:** 02  
**Focus:** ABI, Assembly Programming & Basic Verification Flow

*Documenting my learning journey, one day at a time.* 🚀
