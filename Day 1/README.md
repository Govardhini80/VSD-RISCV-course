# 🚀 Day 1 — Introduction to RISC-V, Toolchain & Number Representation

> *Hands-on notes, slides, and lab observations from Day 1 of the **VSD RISC-V / Anurag Institute Chip Design** course.*

---

## 📚 Day 1 Topics Covered

| Module / Lab | Key Concepts | Status |
| :--- | :--- | :---: |
| **RV-D1SK1** | From Apps to Hardware, System Software, Compiler/Assembler & Architecture vs. Implementation | ✅ Completed |
| **RV-D1SK2** | C Program Compilation, RISC-V Assembly & Disassembly, Optimization (`-Ofast`) & Spike Simulation | ✅ Completed |
| **RV-D1SK3** | 64-bit Words/Doublewords, Unsigned Range (`0` to `2^64 - 1`), Two's Complement & Signed Limits | ✅ Completed |

---

## 🔄 Day 1 Learning & Execution Flow

* 💡 Application Software (C / High-Level Code)
  * ⚙️ System Software & RISC-V Compiler
    * 📄 RISC-V Assembly / Object / ELF Binary
      * 🖥️ Spike ISA Simulator & Lab Verification
        * 🔢 64-Bit & Signed (Two's Complement) Analysis

🧠 **In simple words:**
* High-level applications run on top of **system software** and hardware layers.
* Compilers and assemblers translate C code into **RISC-V instructions**, which can be inspected in assembly/disassembly and simulated with **Spike**.
* Understanding **64-bit word/doubleword layout** and **two's complement** explains how unsigned and signed integers are stored and manipulated.

---

## 1️⃣ From Apps to Hardware & RISC-V Overview (`pic1.png` – `pic11.png`)

### 📌 Overview & Architecture vs. Implementation
![RISC-V Architecture vs Implementation](Images/pic1.png)

![Apps to Hardware Layers](Images/pic2.png)

### 📌 Software Stack, Compiler & Hardware Flow
![System Software and Compiler Flow](Images/pic3.png)

![C Function to RISC-V Assembly and Layout](Images/pic5.png)

### 📌 ISA Extensions, ABI & Stack / Memory Basics
![RISC-V Extensions and ABI Overview](Images/pic6.png)

### 📌 64-Bit Word, Doubleword & Bit-Field Layout
![64-Bit Binary Word and Doubleword Layout](Images/pic7.png)

![Byte, Word, and Doubleword Sizes](Images/pic8.png)

### 📌 Unsigned & Signed (Two's Complement) Representation
![Unsigned Doubleword Range](Images/pic9.png)

![Two's Complement Conversion Example](Images/pic10.png)

![Signed MSB and Two's Complement Breakdown](Images/pic11.png)

---

## 2️⃣ C Program, Assembly & Spike Simulation Labs

### 💻 C Program (`sum1ton`) & Assembly View
![C Program for Sum 1 to N](Images/c_prog_for_sum1ton.png)

![C Program for Sum 1 to N Output](Images/c_prog_for_sum1ton_result.png)

![C Program and Assembly Language](Images/c_program_assembly_lan.png)

![Screenshot of Assembly Language of C Program](Images/ss_of_assembly_lan_of_c_prog.png)

### ⚙️ Instructions, `main` Section & Optimization (`-Ofast`)
![ADDI Instruction](Images/addi_instruction.png)

![Main Section](Images/main_section.png)

![Assembly Code for Debugging](Images/assembly_code_for_debugging.png)

![Ofast Assembly Optimization](Images/ofast_assembly.png)

### 🖥️ Spike Simulation
![Spike Simulation](Images/spike.png)

---

## 3️⃣ Signed & Unsigned Number System Labs

### ➕ Signed Highest & Two's Complement Multiplication
![Signed Highest](Images/signed_highest.png)

![Unsigned Highest Mul -1](Images/unsignedhigest_mul_-1.png)

### 🔢 Unsigned Highest & Powers of 2 (`2^10`)
![Unsigned Highest 2 Pow 10](Images/unsignedHighest2pow10.png)

![Spike Unsigned Highest](Images/spike_unsignedhighest.png)

---

## ✏️ Future Notes & Edits
* Refine individual lab explanations and exact commands under each subsection as you review your screenshots.
* If `pic4.png` is added to `Day 1/Images/`, add `![Pic 4](Images/pic4.png)` in Section 1.
* 
