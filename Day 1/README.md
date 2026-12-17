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
![RISC-V Architecture vs Implementation](images/pic1.png)

![Apps to Hardware Layers](images/pic2.png)

### 📌 Software Stack, Compiler & Hardware Flow
![System Software and Compiler Flow](images/pic3.png)

![C Function to RISC-V Assembly and Layout](images/pic5.png)

### 📌 ISA Extensions, ABI & Stack / Memory Basics
![RISC-V Extensions and ABI Overview](images/pic6.png)

### 📌 64-Bit Word, Doubleword & Bit-Field Layout
![64-Bit Binary Word and Doubleword Layout](images/pic7.png)

![Byte, Word, and Doubleword Sizes](images/pic8.png)

### 📌 Unsigned & Signed (Two's Complement) Representation
![Unsigned Doubleword Range](images/pic9.png)

![Two's Complement Conversion Example](images/pic10.png)

![Signed MSB and Two's Complement Breakdown](images/pic11.png)

---

## 2️⃣ C Program, Assembly & Spike Simulation Labs

### 💻 C Program (`sum1ton`) & Assembly View
![C Program for Sum 1 to N](images/c_prog_for_sum1ton.png)

![C Program for Sum 1 to N Output](images/c_prog_for_sum1ton_result.png)

![C Program and Assembly Language](images/c_program_assembly_lan.png)

![Screenshot of Assembly Language of C Program](images/ss_of_assembly_lan_of_c_prog.png)

### ⚙️ Instructions, `main` Section & Optimization (`-Ofast`)
![ADDI Instruction](images/addi_instruction.png)

![Main Section](images/main_section.png)

![Assembly Code for Debugging](images/assembly_code_for_debugging.png)

![Ofast Assembly Optimization](images/ofast_assembly.png)

### 🖥️ Spike Simulation
![Spike Simulation](images/spike.png)

---

## 3️⃣ Signed & Unsigned Number System Labs

### ➕ Signed Highest & Two's Complement Multiplication
![Signed Highest](images/signed_highest.png)

![Unsigned Highest Mul -1](images/unsignedhigest_mul_-1.png)

### 🔢 Unsigned Highest & Powers of 2 (`2^10`)
![Unsigned Highest 2 Pow 10](images/unsignedHighest2pow10.png)

![Spike Unsigned Highest](images/spike_unsignedhighest.png)

---

## ✏️ Future Notes & Edits
* Refine individual lab explanations and exact commands under each subsection as you review your screenshots.
* If `pic4.png` is added to `Day 1/Images/`, add `![Pic 4](Images/pic4.png)` in Section 1.
* 
