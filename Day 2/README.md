# 🚀 Day 2 — Introduction to ABI, ASM/C Simulation & Basic Verification Flow

> *Hands-on notes, lab exercises, and simulation observations from Day 2 of the **VSD RISC-V / Anurag Institute Chip Design** course.*

---

## 📚 Day 2 Topics Covered

| Module / Lab | Key Concepts | Status |
| :--- | :--- | :---: |
| **RV-D2SK1** | Introduction to ABI, memory allocation, load/add/store operations & 32-register usage | ✅ Completed |
| **RV-D2SK2** | Lab work using ABI functions, new algorithms, assembly functions & C program simulation | ✅ Completed |
| **RV-D2SK3** | Basic verification flow using `iverilog`, testbenches & running a C program on a RISC-V CPU | ✅ Completed |

---

## 🔄 Day 2 Lab & Verification Flow

* 💡 ABI, Registers & Memory Mapping (`img1.png` – `img10.png`)
  * ⚙️ VirtualBox Environment & Custom `1to9` Counter / Assembly (`VirtualBox_RISK V_16_12_2026_19_08_26.png`, `1to9custom.png`, `assembly_of_1to9counter.png`)
    * 🖥️ Spike Simulation & `rv32im` Execution (`spike.png`, `rv32im.png`, `rv32im_out.png`)
      * 🧪 RTL, Testbench & Verification Flow (`picorv32_rtl.png`, `testbench.png`)

🧠 **In simple words:**
* The **ABI** defines how functions, arguments, return values, and registers work together so C and assembly code interact properly.
* We inspect assembly and run programs in **Spike** and `rv32im` to observe instruction execution.
* Using RTL (`picorv32`) and a **testbench** (`iverilog` flow), we verify how the RISC-V processor executes instructions and produces outputs.

---

## 1️⃣ ABI, Registers & Core Concepts (`img1.png` – `img10.png`)

### 📌 ABI & Architecture Notes
![Day 2 Image 1](images/img1.png)

![Day 2 Image 2](images/img2.png)

![Day 2 Image 3](images/img3.png)

![Day 2 Image 4](images/img4.png)

![Day 2 Image 5](images/img5.png)

### 📌 Memory, Stack & Calling Convention Flow
![Day 2 Image 6](images/img6.png)

![Day 2 Image 7](images/img7.png)

![Day 2 Image 8](images/img8.png)

![Day 2 Image 9](images/img9.png)

![Day 2 Image 10](images/img10.png)

---

## 2️⃣ Environment, Custom Counter & Assembly Labs

### 🖥️ VirtualBox & `1to9` Counter Labs
![VirtualBox RISC-V Environment](images/VirtualBox_RISK V_16_12_2026_19_08_26.png)

![1 to 9 Custom Program](images/1to9custom.png)

![Assembly of 1 to 9 Counter](images/assembly_of_1to9counter.png)

---

## 3️⃣ Simulation & Basic Verification Flow (`iverilog`)

### ⚡ Spike & `rv32im` Execution
![Spike Simulation Day 2](images/spike.png)

![RV32IM Simulation](images/rv32im.png)

![RV32IM Output](images/rv32im_out.png)

### 🧪 RTL & Testbench Verification
![PicoRV32 RTL](images/picorv32_rtl.png)

![Verification Testbench](images/testbench.png)

---

## ✏️ Future Notes & Edits
* Add exact commands, register observations, and waveform/console notes under each section as you review your Day 2 screenshots.
* 
