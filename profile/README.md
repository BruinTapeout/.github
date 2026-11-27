<div align="center">

<img src="https://raw.githubusercontent.com/BruinTapeout/bruin-tapeout-website/main/assets/images/logo/logo-badge.png" alt="Bruin Tapeout logo" width="170">

# Bruin Tapeout

**From RTL to real silicon.**

UCLA's undergraduate chip design team. We take students from a spec to a fabricated chip,<br>
using the same flow industry silicon teams use.

[![First silicon](https://img.shields.io/badge/first_silicon-SKY130_%C2%B7_Tiny_Tapeout_SKY26c-1c64a6?style=flat-square)](https://tinytapeout.com/chips/ttsky26c/tt_um_spi_reg_bank)
[![Next tapeout](https://img.shields.io/badge/next_tapeout-TSMC_65nm-c98a12?style=flat-square)](#silicon)
[![Members](https://img.shields.io/badge/members-50%2B-2e8b66?style=flat-square)](#join-us)
[![Flow](https://img.shields.io/badge/flow-Genus_%E2%86%92_Innovus_%E2%86%92_Calibre-5c5653?style=flat-square)](#how-we-work)

<!-- TODO: point "Website" at the GitHub Pages URL once it's live -->
[Website](https://github.com/BruinTapeout/bruin-tapeout-website) · [PD Wiki](https://github.com/BruinTapeout/pd-wiki) · [Our first chip](https://tinytapeout.com/chips/ttsky26c/tt_um_spi_reg_bank) · [Contact](mailto:bruintapeout@gmail.com)

</div>

---

## Silicon

| # | Chip | Process | Status |
|:-:|:--|:--|:--|
| **01** | [8-bit Modified RISC-V CPU](https://github.com/BruinTapeout/risc_v_tt) | SkyWater 130 nm · Tiny Tapeout SKY26c | Taped out Sept 2026 · in fabrication |
| **02** | Low-power SoC | TSMC 65 nm · Muse Semiconductor MPW | In design · funded |

### Chip 000: 8-bit Modified RISC-V CPU

Our proof-of-concept chip. It's a RISC-V-inspired 8-bit processor that fits in a single Tiny Tapeout tile; we co-designed the ISA and the microarchitecture to fit that area budget. An RP2040 loads a program over SPI, starts or single-steps the CPU, and reads the result back.

<p align="center">
  <img src="https://raw.githubusercontent.com/BruinTapeout/bruin-tapeout-website/main/assets/images/projects/riscv8-block-diagram.svg" alt="Block diagram: an RP2040 drives the spi_slave over SPI, which loads instruction memory and controls cpu_top (run controller, PC, imem, control, register file, ALU, dmem). dmem drives the output pins uo[7:0]." width="860">
</p>

| | |
|:--|:--|
| **Process** | SkyWater SKY130 (130 nm), Tiny Tapeout SKY26c, [project #654](https://tinytapeout.com/chips/ttsky26c/tt_um_spi_reg_bank) |
| **Area** | 1×1 tile (~167 × 108 µm) |
| **Clock** | 50 MHz target; timing closed at the slow-slow corner with ~4–5 ns of slack |
| **ISA** | 8-bit R-type / I-type instructions, 4 × 8-bit registers, 4-entry instruction memory |
| **ALU** | ADD, SUB, shift left/right, AND, OR, XOR, and a WRITE op that drives the output register |
| **Host interface** | 2-byte SPI command protocol: program load, run/step control, PC and data-memory debug readout. A synchronizer handles the crossing from the host's clock domain |
| **Verification** | cocotb module tests, SVA assertions, program-level simulations, STA review at the SS and FF corners |
| **Flow** | SystemVerilog → Tiny Tapeout's LibreLane (OpenROAD) flow → GDS |

### Chip 02: Low-power SoC

This is our first full-scale tapeout: a multi-project wafer run on **TSMC 65 nm** through Muse Semiconductor, many times larger than Chip 01. There's no Tiny Tapeout harness this time, so we're designing our own pad ring, clocking and peripherals, and using ASIC-specific techniques to push power efficiency. The whole chip goes through the commercial flow: Genus, Innovus, Calibre.

---

## How we work

We're organized like an industry chip team, with three subteams:

| Subteam | Owns | Tools |
|:--|:--|:--|
| **Architecture & ASIC Design** | Microarchitecture, block specs, synthesizable RTL tuned for PPA | SystemVerilog |
| **Digital Verification** | Self-checking testbenches, regressions, assertions, formal, gate-level sim | cocotb, SymbiYosys, GTKWave, VCS, Verdi |
| **Physical Design** | Synthesis, floorplanning, CTS, routing, STA, DRC/LVS, GDS streamout | Cadence Genus, Innovus, Calibre |

New members start with lectures and hands-on assignments in each discipline. Then comes a **capstone**: teams of three design their own CPU and ISA for a Tiny Tapeout submission. Some members have already turned that experience into internships at companies like NVIDIA.

## Learn with us

Our training material is open:

| Repo | What's inside |
|:--|:--|
| [**pd-wiki**](https://github.com/BruinTapeout/pd-wiki) | A 29-page, 243-figure guide to ASIC physical design, from MOSFETs to signoff, plus an Innovus command reference and interview questions |
| [**pd_assignment_template**](https://github.com/BruinTapeout/pd_assignment_template) | Take Chip 01's RTL through Genus synthesis and Innovus place-and-route, setting up the MCMM corners and analysis views yourself |
| [**dv_assignment**](https://github.com/BruinTapeout/dv_assignment) | Verify sync FIFOs with cocotb, check CDC synchronizers and an async FIFO, and formally prove a round-robin arbiter with SymbiYosys |
| [**msi-toy**](https://github.com/BruinTapeout/msi-toy) | Model an MSI cache-coherence controller as a Mealy FSM, then write the testbench that proves it |
| [**capstone-skeleton-code**](https://github.com/BruinTapeout/capstone-skeleton-code) | A single-cycle 8-bit CPU skeleton: design your own ISA, finish the datapath, add an SPI slave |

**Chip source:** [risc_v_tt](https://github.com/BruinTapeout/risc_v_tt) (Chip 01 Tiny Tapeout submission: RTL, cocotb tests, GDS CI) · [risc_v](https://github.com/BruinTapeout/risc_v) (original development RTL)

---

## Timeline

| When | Milestone |
|:--|:--|
| Spring 2026 | Founded at UCLA; first lines of RTL |
| Sept 2026 | **First tapeout**: Chip 01 on SkyWater 130 nm through Tiny Tapeout |
| Fall 2026 | 40+ students join the pilot program; capstone teams design their own CPUs |
| **Now** | Full-scale tapeout in progress: low-power SoC on TSMC 65 nm |
| Up next | Chip 01 comes back from the fab for bring-up |

## Leadership

| | |
|:--|:--|
| Emma Cao | Project Lead · Physical Design Lead |
| Akilesh (Aki) Subramaniam | Architecture Lead · ASIC Design Lead |
| Jerry Huang | Architecture Lead · Physical Design Lead |
| Jessie Chan | Verification Lead |
| Thomas Le | Verification Lead |
| Johnny You | Validation Lead |
| Kaitlyn Su | Corporate Lead |
| Prof. Nader Sehatbakhsh | Faculty Advisor, UCLA ECE |

## Sponsors

Supported by **Cadence Design Systems**. If you want to back student tapeouts and meet our members, [get in touch](mailto:bruintapeout@gmail.com?subject=Sponsorship%20inquiry).

## Join us

UCLA students interested in architecture, verification or physical design: [email us](mailto:bruintapeout@gmail.com?subject=Joining%20Bruin%20Tapeout) and tell us a bit about yourself. You don't need tapeout experience; that's what we're here for.

<div align="center">
<sub>Bruin Tapeout · Boelter Hall 2825, UCLA · <a href="mailto:bruintapeout@gmail.com">bruintapeout@gmail.com</a></sub>
</div>
