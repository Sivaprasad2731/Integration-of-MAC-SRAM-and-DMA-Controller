# Design and Verification of an Integrated MAC, DMA, and SRAM System

RTL design, integration, functional verification, and Vivado synthesis of a **4-bit Vedic multiplier-based MAC unit**, a **single-channel DMA controller**, and an **SRAM module** using **Verilog HDL**.

* **Author:** Eragavarapu Chandra Surya Siva Prasad (2025ETM022)
* **Supervisor:** Dr. Soumyajit Poddar, Ph.D.
* **Institution:** Department of Electronics and Telecommunication Engineering (Microelectronics & VLSI Design), IIEST Shibpur
* **Tools:** Verilog HDL, Xilinx Vivado (Simulation & RTL Synthesis)

---

## Project Overview

This project integrates three fundamental digital hardware blocks into a single coordinated architecture (`mac_dma_sram_top`):

1. **MAC Unit (`macunit_top`)** — Performs multiplication and accumulation using a **4-bit Vedic multiplier** (Urdhva-Tiryagbhyam algorithm) built from `2x2` multiplier blocks. Produces an 8-bit product accumulated into a 16-bit register:
   * `P = A × B`
   * `ACC_new = ACC_old + P`
2. **Single-Channel DMA Controller (`dma_controller`)** — Manages data movement between SRAM and the MAC unit using configuration parameters (`src_addr`, `dst_addr`, `transfer_len`) and control/status signals (`start`, `busy`, `done`).
3. **SRAM (`sram`)** — Stores input operand words and holds the final accumulated result at the destination memory location.

![Integrated Architecture and Flow](images/architecture.png)

---

## Verification & Results

### Theoretical vs. Simulation Output

The integrated system was tested with a sequence of four operand pairs read from SRAM via DMA, processed by the MAC unit, and written back to SRAM address `40`:

| Step | Inputs (`A × B`) | Product (Dec) | Accumulator (Dec) | Accumulator (Hex) |
| :--- | :--- | :---: | :---: | :---: |
| Initial | — | — | `0` | `0000` |
| 1 | `1 × 4` | `4` | `4` | `0004` |
| 2 | `4 × 2` | `8` | `12` | `000C` |
| 3 | `3 × 3` | `9` | `21` | `0015` |
| 4 | `2 × 5` | `10` | `31` | `001F` |

* **Expected Final Result:** `31` (`0x001F`)
* **Stored SRAM Output:** `MEMORY[40] = 0000001f`
* **Simulation Finish Time:** `156 ns` — **TEST PASSED**

![Simulation Waveform](images/waveform.png)
![Console Output](images/console_output.png)

### RTL Synthesis & Resource Utilization (Xilinx Vivado)

| Module | Slice LUTs (303,600) | Slice Registers (607,200) | F7 Muxes (151,800) | F8 Muxes (75,900) | Bonded IOB (600) | BUFGCTRL (32) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`mac_dma_sram_top`** | **100** | **58** | **16** | **8** | **21** | **1** |
| `DMA (dma_controller)` | 44 | 37 | 0 | 0 | 0 | 0 |
| `MAC (macunit_top)` | 8 | 16 | 0 | 0 | 0 | 0 |
| `SRAM (sram)` | 48 | 0 | 16 | 8 | 0 | 0 |

![RTL Schematic](images/rtl_schematic.png)
![Utilization Report](images/utilization.png)

---

## How to Run Simulation

### Using Xilinx Vivado
1. Create a new RTL project in Vivado and add all files from `rtl/` as Design Sources.
2. Add the testbench from `tb/` as a Simulation Source.
3. Run **Behavioral Simulation** and inspect the waveform and Tcl Console output.

### Using Icarus Verilog (`iverilog`) & GTKWave
```bash
iverilog -o sim.vvp rtl/*.v tb/mac_dma_sram_tb.v
vvp sim.vvp
```
*(If your testbench includes `$dumpfile` / `$dumpvars`, open the generated `.vcd` file with `gtkwave`.)*

---

## Documentation
* [Project Report (PDF)](docs/Intership_Project_Report.pdf)
* [Presentation Slides (PDF)](docs/Internship_PPT.pdf)

---

## Future Scope
* Upgrade to a **multi-channel or adaptive DMA** architecture for concurrent transfers.
* Explore **parallel multiplier datapaths** (e.g., Vedic and Dadda multipliers).
* Add a **DREQ–DACK handshake** mechanism and Burst / Cycle Stealing / Transparent transfer modes.
* Scale to wider datapaths and perform **timing, area, and power analysis**.

---

## References
1. A. Balachandar, A. Patel, and S. R. Ramesh, *"Design of a Vedic Multiplier based 64-bit Multiplier Accumulator Unit,"* IEEE, 2024.
2. N. Mageshwari, P. Sakthivel, and R. Seetharaman, *"Design and synthesis of reversible Vedic multiplier using cadence 180 nm technology for low-power high-speed applications,"* Scientific Reports, vol. 15, article 18764, 2025.
3. V. Thamizharasan and V. Parthipan, *"Design and FPGA Implementation of Efficient Multiplier Architecture using Reversible Logic,"* WSEAS Transactions on Signal Processing, vol. 21, pp. 51–58, 2025.
4. A. Bhagwat et al., *"Design and Implementation of an Efficient DMA Controller with Error Detection for Embedded Systems,"* ICICV, 2025.
