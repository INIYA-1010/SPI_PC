# SPI Master Protocol Controller (`SPI_PC`) — Verilog RTL

[![RTL Simulation CI](https://github.com/INIYA-1010/SPI_PC/actions/workflows/rtl-sim.yml/badge.svg)](https://github.com/INIYA-1010/SPI_PC/actions/workflows/rtl-sim.yml)
![Language](https://img.shields.io/badge/HDL-Verilog--2005-blue)
![Protocol](https://img.shields.io/badge/Protocol-SPI%20Master%20(8--bit)-informational)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modular **SPI Master Controller (`spi_master`)** in synthesizable Verilog HDL (`SYS_CLK_FRQ = 100 MHz`, `DATA_WIDTH = 8`), separated cleanly into SCLK frequency divider, FSM control unit, shift register, and bit counter submodules.

---

## Architecture

```mermaid
flowchart LR
    USR["Host Interface
start / frq_sel[2:0] / tx_data[7:0]"] --> CU["control_unit
IDLE / TRANSFER / DONE"]
    CU -->|"clk_gen_enable"| CLK["sclk_gen
Programmable Divider"]
    CU -->|"shift_reg_load"| SR["shift_reg
MOSI / MISO Shift"]
    CU <-->|"count_enable / bit_done"| BC["bit_counter
8-bit Frame Count"]
    CLK -->|"sclk / sample_tick / shift_tick"| SR
    SR --> IO["sclk / cs_n / mosi / rx_data / transfer_done"]
```

## Modules
| File | Module | Role |
|---|---|---|
| [`design/top.v`](design/top.v) | `spi_master` | Top-level SPI master controller |
| [`design/control_unit.v`](design/control_unit.v) | `control_unit` | `IDLE` / `TRANSFER` / `DONE` control FSM & `cs_n` generation |
| [`design/sclk_int.v`](design/sclk_int.v) | `sclk_gen` | `3-bit` programmable `frq_sel` SCLK generator |
| [`design/shift_reg.v`](design/shift_reg.v) | `shift_reg` | Full-duplex `mosi` / `miso` serial shifter |
| [`design/bit_cnt.v`](design/bit_cnt.v) | `bit_counter` | Data-width bit counter asserting `bit_done` |

---

## Quick Simulation (Icarus Verilog)
```bash
git clone https://github.com/INIYA-1010/SPI_PC.git
cd SPI_PC
iverilog -g2005 -o sim.vvp design/bit_cnt.v design/control_unit.v design/sclk_int.v design/shift_reg.v design/top.v tb/tb_top.v
vvp sim.vvp
```
