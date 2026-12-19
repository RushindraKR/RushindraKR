<h1 align="center">Hi, I'm Rushindra KR 👋</h1>
<p align="center"><b>RTL design · Computer architecture · AI hardware</b></p>
<p align="center">I build chips from the gate level up: CPUs, systolic arrays and transformer accelerators, each verified bit-exact against a golden model.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-1f425f?style=flat-square" alt="Verilog">
  <img src="https://img.shields.io/badge/SystemVerilog-1f425f?style=flat-square" alt="SystemVerilog">
  <img src="https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white" alt="RISC-V">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/Verilator-4B4B4B?style=flat-square" alt="Verilator">
  <img src="https://img.shields.io/badge/Yosys-4B4B4B?style=flat-square" alt="Yosys">
  <img src="https://img.shields.io/badge/nextpnr-4B4B4B?style=flat-square" alt="nextpnr">
  <img src="https://img.shields.io/badge/OpenROAD-4B4B4B?style=flat-square" alt="OpenROAD">
  <img src="https://img.shields.io/badge/SKY130-4B4B4B?style=flat-square" alt="SkyWater SKY130">
  <img src="https://img.shields.io/badge/FPGA-Artix--7%20%7C%20ECP5-4B4B4B?style=flat-square" alt="FPGA">
</p>

---

## 🔧 Projects

### 🪁 [Kite: gate-to-OS RISC-V computer](https://github.com/RushindraKR/gate-to-os)
A complete computer stack, from logic gates to a multitasking operating system.
- 5-stage pipelined **RV32IM** CPU with branch prediction, interrupts, user/machine modes and an MPU: **1.13 CPI**
- **KiteOS**: preemptive multitasking, 17 system calls, message passing and a shell with 13 user programs
- Passes all 50 applicable official **riscv-tests**; 0 mismatches against a golden ISS across 150 random programs
- The ~31k-gate synthesized netlist boots KiteOS cycle-for-cycle identical to RTL; place-and-route on **Lattice ECP5** meets timing at 20 MHz

### 🧮 [NanoTPU: systolic-array neural network accelerator](https://github.com/RushindraKR/nanotpu)
A TPU-style INT8 accelerator in Verilog with its own software stack.
- Parameterized N×N **systolic array** with double-buffered weights, a 7-instruction ISA, requantization and ReLU
- Python assembler, tiling compiler and bit-exact reference model
- Handwritten-digit classifier runs on the RTL at **97.8%** accuracy, bit-exact; up to **94%** utilization on matrix multiply
- Constrained-random testing caught a real deadlock bug; **SkyWater 130nm** synthesis of the 8×8 core

### ⚡ [ATTN-X: transformer self-attention accelerator](https://github.com/RushindraKR/attention-accelerator)
Hardware for the core op of LLMs: softmax(QKᵀ/√d + mask)·V on int8 data, in SystemVerilog.
- Three-stage streaming pipeline that never stores the N×N score matrix, with **FlashAttention-style** deferred normalization
- Built-in causal masking that skips masked keys (about 1.5× faster on causal attention)
- **93%** MAC utilization, 23.8 GOPS at 200 MHz; **224/224** tests bit-exact with the golden model
- AXI4-Lite interface with a bare-metal C driver; ~12k LUTs on a Xilinx 7-series (fits an Artix-7 / Zynq-7020)

### 🧱 [RV32IM core: RTL to GDSII](https://github.com/RushindraKR/RV32IM-5-Stage-Pipelined-RISC-V-Core)
A 5-stage pipelined RISC-V core taken all the way to a physical layout.
- Forwarding, load-use hazard detection and a multi-cycle hardware multiply/divide unit; 41/41 self-checking tests pass
- Full open-source physical flow on the **Nangate45** 45nm library with Yosys, **OpenROAD** and KLayout: floorplan, placement, CTS, routing and GDSII
- ~28k standard cells, 100% global routing with 0% overflow; also includes a Cadence Genus/Innovus script set

### Also
- 🔐 [aes-128-verilog](https://github.com/RushindraKR/aes-128-verilog): FIPS-197 AES-128 encryption core in Verilog, checked against standard test vectors

---

## 🧪 How I work
Every design ships with a golden model, directed and constrained-random tests, lint-clean RTL and a synthesis report. Verification is where most of the learning happens.

<!--
## 📫 Reach me
Add your LinkedIn / email / school here if you want them on your profile.
-->
