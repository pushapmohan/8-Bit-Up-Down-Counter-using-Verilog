# 8-Bit-Up-Down-Counter-using-Verilog
8-Bit Up/Down Counter using Verilog
# 8-Bit Up/Down Counter using Verilog (Vivado & Multisim)

## Project Overview
This project implements an **8-bit Up/Down Counter** using **Verilog HDL**, designed and simulated in **Xilinx Vivado** and verified using **Multisim**. The counter operates synchronously with a clock signal and performs increment or decrement operations based on a mode control input. This is a **simulation-based Digital Logic Design / VLSI project**.

---

## Objectives
- Design an 8-bit synchronous counter using Verilog HDL  
- Implement up and down counting using control logic  
- Understand sequential circuits and clocked systems  
- Simulate and verify the design in Vivado and Multisim  

---

## Features
- 8-bit counter (counts from 0 to 255)  
- Up and Down counting modes  
- Synchronous reset  
- Positive edge–triggered clock  
- Behavioral Verilog HDL implementation  
- Verified using simulation waveforms  

---

## Working Principle
- The counter updates its value on every **positive edge of the clock**  
- When **rst = 1**, the counter resets to `00000000`  
- When **mode = 1**, the counter increments by 1 (Up Counter)  
- When **mode = 0**, the counter decrements by 1 (Down Counter)  
- Output is stored in an 8-bit register  

---


### Inputs
- `clk` – Clock signal  
- `rst` – Active-high reset  
- `mode` – Mode select (1 = Up, 0 = Down)  

### Output
- `y[7:0]` – 8-bit counter output  

---

## Tools & Technologies Used
- Verilog HDL  
- Xilinx Vivado (Design & Simulation)  
- Multisim (Circuit-level verification)  
- Digital Logic Design  

---


## Simulation Results
- Counter resets correctly when reset is high  
- Correct up-counting when mode is set to 1  
- Correct down-counting when mode is set to 0  
- Verified using Vivado simulation waveforms and Multisim  

---

## Learning Outcomes
- Understanding of synchronous sequential circuits  
- Practical experience with Verilog HDL  
- Hands-on usage of Vivado simulation tools  
- Circuit verification using Multisim  

---


## Author
**Pushap Mohan Sharma**  
B.Tech (1st Year) – Microelectronics & VLSI  
NIT Kurukshetra  

