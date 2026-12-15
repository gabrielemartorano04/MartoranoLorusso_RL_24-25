# ⚡ Differential Filter in VHDL — Logic Networks Final Project (A.Y. 2024–2025)

[![Portfolio](https://img.shields.io/badge/Portfolio-gabrielemartorano04.github.io-d95d16?style=flat-square)](https://gabrielemartorano04.github.io/)
[![HDL](https://img.shields.io/badge/HDL-VHDL_%28Xilinx_Vivado%29-111318?style=flat-square)](#)
[![Target](https://img.shields.io/badge/FPGA-Artix--7_%7C_30%2F30-262a34?style=flat-square)](#)
[![A.Y.](https://img.shields.io/badge/A.Y.-2024--2025-3f4654?style=flat-square)](#)

> **Course:** Logic Networks Final Project (*Reti Logiche*) — Politecnico di Milano · **Authors:** [Gabriele Martorano](https://github.com/gabrielemartorano04) & [Luca Lorusso](https://github.com/Luc4Lo) · **Deliverables:** [project_RL.vhd](./project_RL.vhd) · [report.pdf](./report.pdf)

Hardware design project developed for the **Logic Networks Final Project** (*Prova Finale - Progetto di Reti Logiche*) course at **Politecnico di Milano**.

* **University:** Politecnico di Milano — Department of Electronics, Information and Bioengineering (DEIB)
* **Professors:** Prof. Fabio Salice
* **Authors:** [Gabriele Martorano](https://github.com/gabrielemartorano04) & [Luca Lorusso](https://github.com/Luc4Lo)
* **Final Grade:** 30 / 30
* **Hardware Description Language:** VHDL
* **Synthesis & Simulation Toolchain:** Xilinx Vivado Webpack (Target FPGA: Xilinx Artix-7 `xc7a200tfbg484-1`, Target Clock Period: $\ge 20\text{ ns}$)

---

## 📋 Problem Description

The objective of the project is to design and synthesize a synchronous hardware component in VHDL (`project_RL`) that interfaces with a 64 KB Single-Port Block RAM to process a sequence of $K$ signed 8-bit samples ($W$) through a configurable **differential filter** (of **Order 3** or **Order 5**) over a 7-element sliding window, writing the resulting $K$ filtered 8-bit bytes ($R$) back into memory.

### Memory Layout

All configuration parameters, input samples, and output results are stored sequentially in a byte-addressable memory (16-bit address space, $2^{16} = 65536\text{ bytes}$) starting from a base address `ADD` (`i_add`) provided by the testbench:

| Address Offset | Symbol | Size | Description |
| :--- | :--- | :--- | :--- |
| `ADD + 0` | `K1` | 1 byte | Most Significant Byte (MSB) of sequence length $K$ |
| `ADD + 1` | `K2` | 1 byte | Least Significant Byte (LSB) of sequence length $K$ ($7 \le K \le 32759$) |
| `ADD + 2` | `S` | 1 byte | Filter selector: `S(0) = '0'` selects **Order 3**; `S(0) = '1'` selects **Order 5** |
| `ADD + 3 .. ADD + 9` | `C0 .. C6` | 7 bytes | Signed 8-bit coefficients for the **Order 3** filter (e.g., `[0, -1, 8, 0, -8, 1, 0]`) |
| `ADD + 10 .. ADD + 16` | `C0 .. C6` | 7 bytes | Signed 8-bit coefficients for the **Order 5** filter (e.g., `[1, -9, 45, 0, -45, 9, -1]`) |
| `ADD + 17 .. ADD + 16 + K` | `W` | $K$ bytes | Input sequence of $K$ signed 8-bit words in two's complement (`[-128, +127]`) |
| `ADD + 17 + K .. ADD + 16 + 2K` | `R` | $K$ bytes | Output sequence of $K$ filtered signed 8-bit words (`[-128, +127]`) |

---

## 🧮 Mathematical Formulation & Hardware Approximation

### 1. Differential Filter Convolution
For each sample $i \in \{0, \dots, K-1\}$, the filter computes a weighted sum over a symmetric sliding window of radius $l$ ($l = 2$ with normalization factor $n = 12$ for **Order 3**; $l = 3$ with normalization factor $n = 60$ for **Order 5**):

$$f'(i) = \frac{1}{n} \sum_{j=-l}^{+l} C(j) \cdot f(i + j)$$

Out-of-bounds samples at the beginning and at the end of the sequence ($i + j < 0$ or $i + j \ge K$) are treated as `0` (zero-padding).

### 2. Division via Arithmetic Right Shifts
To avoid expensive hardware dividers, normalization by $12$ and $60$ is approximated via sums of arithmetic right shifts (`shift_right`):

* **Order 3 Filter ($\div 12 \approx \frac{1}{16} + \frac{1}{64} + \frac{1}{256} + \frac{1}{1024}$):**

$$\text{r} = (\text{sum} \gg 4) + (\text{sum} \gg 6) + (\text{sum} \gg 8) + (\text{sum} \gg 10) + \text{corr}$$

* **Order 5 Filter ($\div 60 \approx \frac{1}{64} + \frac{1}{1024}$):**

$$\text{r} = (\text{sum} \gg 6) + (\text{sum} \gg 10) + \text{corr}$$

Because an arithmetic right shift on a negative two's complement number rounds toward $-\infty$ (introducing a $-1$ truncation error per shift instead of rounding toward zero), a positive correction term $\text{corr}$ is added whenever $\text{sum} < 0$:
* $\text{corr} = +4$ for **Order 3** (compensating 4 shifts)
* $\text{corr} = +2$ for **Order 5** (compensating 2 shifts)
* $\text{corr} = 0$ whenever $\text{sum} \ge 0$

### 3. Output Saturation
Each normalized result $\text{r}$ is clamped to the signed 8-bit representable range `[-128, +127]` before being written to memory:
* If $\text{r} > 127 \implies R(i) = 127$
* If $\text{r} < -128 \implies R(i) = -128$

---

## 🔌 Component Interface & Protocol

```vhdl
entity project_RL is
port (
i_clk : in std_logic;
i_rst : in std_logic;

---

<p align="center">
  Featured in <a href="https://gabrielemartorano04.github.io/"><strong>Gabriele Martorano's Engineering Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/gabrielemartorano/">LinkedIn</a> ·
  <a href="https://github.com/gabrielemartorano04">GitHub</a>
</p>
