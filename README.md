# Scan-Based Logic BIST: Power-Controlled Testing for MIPS32

[![VHDL](https://img.shields.io/badge/Language-VHDL-blue.svg)](https://en.wikipedia.org/wiki/VHDL)
[![Architecture](https://img.shields.io/badge/Architecture-MIPS32-green.svg)](https://en.wikipedia.org/wiki/MIPS_architecture)
[![License](https://img.shields.io/badge/License-Academic-orange.svg)](LICENSE)

> **Flexible Scan-In Power Control Using Weighted Transition Metric (WTM) Optimization**

A novel approach to reducing power consumption during Logic Built-In Self-Test (LBIST) by 4-5× while maintaining 99%+ fault coverage on a MIPS32 5-stage pipeline processor.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Achievements](#key-achievements)
- [Problem Statement](#problem-statement)
- [Solution: PLPF Architecture](#solution-plpf-architecture)
- [System Architecture](#system-architecture)
- [Implementation](#implementation)
- [Results](#results)
- [Getting Started](#getting-started)
- [Team](#team)
- [References](#references)

---

## 🎯 Overview

This project implements a **Programmable Low-Power Filter (PLPF)** based scan-chain power control mechanism for LBIST testing. The design addresses the critical challenge of excessive power consumption during test mode, which can be 2-3× higher than functional operation, leading to IR-drop violations, thermal stress, and false failures.

### Target Architecture
- **Processor**: MIPS32 5-stage pipeline (IF → ID → EX → MEM → WB)
- **Scan Chain Length**: ~1,400 bits across all pipeline stages
- **Test Method**: Scan-based LBIST with LFSR pattern generation and MISR signature analysis

---

## 🏆 Key Achievements

| Metric | Result |
|--------|--------|
| **Power Reduction** | 4× to 5× decrease in scan-shift power |
| **Fault Coverage** | 99%+ maintained |
| **Area Overhead** | < 0.2% |
| **Test Time Penalty** | ~5% (negligible) |
| **Toggle Rate Control** | Configurable: 7%, 17%, or 50% |

---

## ⚠️ Problem Statement

### The LBIST Power Crisis

Traditional LBIST implementations suffer from excessive power consumption:

- **50% Toggle Rate**: Pseudo-random LFSR patterns cause ~50% bit transitions
- **Peak Power**: 2-3× higher than functional mode
- **IR-Drop**: Voltage drops causing timing violations and false failures
- **Thermal Stress**: Risk of permanent chip damage
- **Yield Loss**: Good chips failing due to over-testing conditions

### Mathematical Foundation

For a random LFSR bit stream:

```
P_toggle = P(0→1) + P(1→0) = (1/2 × 1/2) + (1/2 × 1/2) = 50%
```

Dynamic power consumption:

```
P_dynamic = α · C_load · V²_dd · f_clock
```

where `α` is the switching activity (toggle rate).

---

## 💡 Solution: PLPF Architecture

### What is PLPF?

The **Programmable Low-Power Filter** is a combinational logic circuit that intelligently suppresses bit transitions while preserving pattern randomness.

### Operating Principle

```
S_next = (S_prev ∧ AND(b₁...bₙ)) ∨ (¬S_prev ∧ OR(b₁...bₙ))
```

- **0→1 Transition**: Allowed only if at least one of N future bits is 1
- **1→0 Transition**: Allowed only if all N future bits are 0

### Toggle Rate Control

| Configuration (N) | Toggle Rate | Use Case |
|-------------------|-------------|----------|
| N=1 (Bypass) | 50% | High coverage middle segment |
| N=2 | 16.67% | Moderate power reduction |
| N=3 | 7.14% | Maximum power savings |

**Formula**:
```
P_toggle = 1 / (2^(N+1) - 2)
```

### Three-Segment Strategy

The Weighted Transition Metric (WTM) optimization uses temporal segmentation:

| Segment | Position | Length | Toggle Rate | Purpose |
|---------|----------|--------|-------------|---------|
| **Tail (A)** | Start | 25% | 7% | Low-power initialization |
| **Middle (B)** | Center | 50% | 50% | Preserve fault coverage |
| **Head (C)** | End | 25% | 7% | Maximum power reduction |

**Why this works**: Bits entering the scan chain later remain active longer, driving more combinational switching. Reducing toggle rate in the head segment yields maximum power savings.

---

## 🏗️ System Architecture

### Block Diagram

```
┌─────────────┐
│   LFSR-40   │  (Pseudo-random pattern generator)
└──────┬──────┘
       │
       ├──────┬──────┬──────┬──────┐
       │      │      │      │      │
    ┌──▼──┐ ┌▼───┐ ┌▼───┐ ┌▼───┐ ┌▼─────┐
    │PLPF │ │PLPF│ │PLPF│ │PLPF│ │PLPF  │
    │ PC  │ │IFID│ │IDEX│ │EXMM│ │MEMWB │
    └──┬──┘ └─┬──┘ └─┬──┘ └─┬──┘ └──┬───┘
       │      │      │      │       │
    ┌──▼──────▼──────▼──────▼───────▼────┐
    │      MIPS32 Scan Chains             │
    │  (PC, IF/ID, ID/EX, EX/MEM, MEM/WB) │
    └──┬──────┬──────┬──────┬───────┬────┘
       │      │      │      │       │
    ┌──▼──┐ ┌▼───┐ ┌▼───┐ ┌▼───┐ ┌▼─────┐
    │MISR │ │MISR│ │MISR│ │MISR│ │MISR  │
    │ PC  │ │IFID│ │IDEX│ │EXMM│ │MEMWB │
    └─────┘ └────┘ └────┘ └────┘ └──────┘
         (Signature registers)
```

### Component Details

#### 1. LFSR (Linear Feedback Shift Register)
- **Width**: 40 bits
- **Polynomial**: x⁴⁰ + x³⁸ + x²¹ + x¹⁹ + 1
- **Purpose**: Generate pseudo-random test patterns

#### 2. PLPF (Programmable Low-Power Filter)
- **Type**: Spatial PLPF (examines parallel taps)
- **Configurations**: N=1, N=2, N=3
- **Control**: `sel_n` parameter selects window size

#### 3. Scan Chains
| Chain | Width | Contents |
|-------|-------|----------|
| PC | 32 bits | Program Counter |
| IF/ID | 64 bits | PC + Instruction |
| ID/EX | 152 bits | Control signals + Data + Registers |
| EX/MEM | 75 bits | Memory controls + ALU result |
| MEM/WB | 71 bits | Write-back controls + Data |

#### 4. MISR (Multiple Input Signature Register)
- **Type**: Rotate-right with XOR
- **Purpose**: Compress scan-out responses into signatures
- **Comparison**: Golden vs. actual signatures for fault detection

---

## 🔧 Implementation

### Directory Structure

```
.
├── src/
│   ├── lfsr40.vhd              # 40-bit LFSR generator
│   ├── org_plpf_n2.vhd         # PLPF N=2 configuration
│   ├── org_plpf_n3.vhd         # PLPF N=3 configuration
│   ├── dynamic_plpf_taps_40.vhd # Configurable PLPF wrapper
│   ├── misr.vhd                # Signature register
│   └── mips5pipe.vhd           # MIPS32 top-level with scan integration
├── tb/
│   └── mips_tb.vhd             # Testbench
├── docs/
│   └── DFT_PROJECT_pdf.pdf     # Full project report
└── README.md
```

### Key Modules

#### LFSR-40

```vhdl
entity lfsr40 is
    port (
        clk        : in  std_logic;
        rst        : in  std_logic;
        load_seed  : in  std_logic;
        seed       : in  std_logic_vector(39 downto 0);
        enable     : in  std_logic;
        lfsr_vec   : out std_logic_vector(39 downto 0)
    );
end entity;
```

- Generates maximal-length pseudo-random sequence
- XNOR feedback for polynomial implementation
- Synchronous reset with default seed

#### Dynamic PLPF

```vhdl
entity dynamic_plpf_taps_40 is
    port (
        clk       : in  std_logic;
        rst       : in  std_logic;
        valid     : in  std_logic;
        lfsr_vec  : in  std_logic_vector(39 downto 0);
        sel_n     : in  unsigned(1 downto 0);  -- "00"=N1, "01"=N2, "10"=N3
        out_valid : out std_logic;
        out_bit   : out std_logic
    );
end entity;
```

- Selectable window size: N=1 (bypass), N=2, N=3
- Spatial tap selection from LFSR vector
- Real-time toggle rate control

#### MISR

```vhdl
entity MISR is
    generic (W : integer := 32);
    port (
        clk     : in  std_logic;
        rst     : in  std_logic;
        enable  : in  std_logic;
        din     : in  std_logic_vector(W-1 downto 0);
        sig_out : out std_logic_vector(W-1 downto 0)
    );
end entity;
```

- Configurable width for different scan chains
- Rotate-right with XOR compression
- Disabled during scan-shift, enabled during capture

---

## 📊 Results

### Power Reduction

| Mode | Coverage | Power | Status |
|------|----------|-------|--------|
| **Baseline** | 99.2% | 220 mW | Reference |
| **CTR Only** | 97.2% | 105 mW | Good (4.8% loss) |
| **CTR+FINAL** | 99.3% | 115 mW | **Optimal** |

**CTR Mode**: WTM-optimized low-power vectors (90% of test time)  
**FINAL Mode**: Full-random burst for hard-to-detect faults (10% of test time)

### Comparison with Other Techniques

| Technique | Power↓ | Area↑ | Time↑ | BIST? | Coverage |
|-----------|--------|-------|-------|-------|----------|
| Clock Gating | 1.3× | 0.1% | 0% | ✅ Yes | 100% |
| LP-ATPG | 3× | 50%+ | 0% | ❌ No | 100% |
| Token Scan | 10× | 1% | 10× | ✅ Yes | 100% |
| X-Filling | 2.5× | 0% | 0% | ❌ No | 100% |
| **PLPF (Ours)** | **4-5×** | **0.15%** | **5%** | **✅ Yes** | **99%+** |

### Why PLPF Wins

✅ **True BIST**: No external patterns or ATE required  
✅ **Scalable**: 2× to 5× reduction by adjusting N parameter  
✅ **Fast**: Minimal test time penalty  
✅ **Small**: < 0.2% area overhead  
✅ **Compatible**: Works with at-speed testing  
✅ **Flexible**: Can combine with clock gating, compression

---

## 🚀 Getting Started

### Prerequisites

- **Simulator**: ModelSim, Vivado, or GHDL
- **Language**: VHDL-2008
- **Tools**: Synthesis tool (optional for gate-level simulation)

### Simulation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/lbist-power-control.git
   cd lbist-power-control
   ```

2. **Compile sources**
   ```bash
   # Using GHDL
   ghdl -a --std=08 src/*.vhd
   ghdl -a --std=08 tb/mips_tb.vhd
   ghdl -e --std=08 mips_tb
   ```

3. **Run simulation**
   ```bash
   ghdl -r --std=08 mips_tb --wave=waveform.ghw
   gtkwave waveform.ghw
   ```

### Configuration

Modify PLPF toggle rates by changing `sel_n` signals in `mips5pipe.vhd`:

```vhdl
-- Example: Configure different PLPFs
u_plpf_pc: entity work.dynamic_plpf_taps_40
    port map (
        ...
        sel_n => "00",  -- N=1: 50% toggle (bypass)
        ...
    );

u_plpf_ifid: entity work.dynamic_plpf_taps_40
    port map (
        ...
        sel_n => "01",  -- N=2: 16.67% toggle
        ...
    );
```

### Test Modes

**Scan Mode Activation**:
```vhdl
-- Enable scan chains
scan_en_pc    <= '1';  -- Enable PC scan
scan_en_ifid  <= '1';  -- Enable IF/ID scan
scan_en_idex  <= '1';  -- Enable ID/EX scan
scan_en_exmem <= '1';  -- Enable EX/MEM scan
scan_en_memwb <= '1';  -- Enable MEM/WB scan
```

**MISR Signature Capture**:
```vhdl
-- MISRs automatically compress during normal operation
-- Read signatures after test completion
signature_pc    := misr_pc_sig;
signature_ifid  := misr_ifid_sig;
signature_idex  := misr_idex_sig;
signature_exmem := misr_exmem_sig;
signature_memwb := misr_memwb_sig;
```

---

## 👥 Team

**Design for Testability Project**  
*Course: November 2025*

- **Bhuvanesh Ghanta** (B23485)
- **Bitla Srikar** (B23486)
- **Vulli Sharanya** (B23507)

---

## 📄 License

This project is for academic purposes. See [LICENSE](LICENSE) for details.

---

## 🔗 Additional Resources

- [Full Project Report (PDF)](docs/DFT_PROJECT_pdf.pdf)
- [MIPS32 ISA Reference](https://www.mips.com/)
- [IEEE 1149.1 JTAG Standard](https://standards.ieee.org/standard/1149_1-2013.html)

---

**⭐ If you find this project useful, please star the repository!**
