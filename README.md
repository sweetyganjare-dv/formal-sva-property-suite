# Formal SVA Property Suite

> Reusable **SystemVerilog Assertion (SVA)** property library for common RTL patterns — structured for **JasperGold** AppJasper with prove/assume/cover decomposition and cutpoint guidance.

---

## Overview

This library provides a curated set of formal verification properties targeting frequently verified RTL building blocks: AXI4 handshake, synchronous FIFOs, round-robin arbiters, and generic handshake interfaces.

Each module includes:
- **Assume** properties (environment constraints)
- **Assert** properties (design obligations)
- **Cover** properties (reachability witnesses)
- JasperGold `.tcl` script for out-of-the-box proof runs
- Known complexity notes and cutpoint suggestions

---

## Repository Structure

```
formal-sva-property-suite/
├── properties/
│   ├── axi4_handshake/
│   │   ├── axi4_handshake_props.sv   # AW/W/B/AR/R stability + ordering
│   │   └── jg_axi4.tcl
│   ├── sync_fifo/
│   │   ├── fifo_props.sv             # Full/empty, no overflow/underflow
│   │   └── jg_fifo.tcl
│   ├── round_robin_arbiter/
│   │   ├── arbiter_props.sv          # Fairness, mutual exclusion, no starvation
│   │   └── jg_arbiter.tcl
│   └── handshake_generic/
│       ├── handshake_props.sv        # VALID/READY stability, no glitch
│       └── jg_handshake.tcl
├── rtl/
│   ├── sync_fifo.sv
│   ├── round_robin_arbiter.sv
│   └── axi4_handshake_wrapper.sv
├── docs/
│   ├── property_catalog.md           # All properties with intent descriptions
│   └── complexity_guide.md           # Cutpoints, abstractions, depth guidance
└── Makefile
```

---

## Property Catalog Excerpt

### AXI4 Handshake

```systemverilog
// VALID must not deassert before READY (stability rule)
property p_valid_stable(valid, ready, data);
  @(posedge clk) disable iff (rst)
  (valid && !ready) |=> (valid && $stable(data));
endproperty

// No spurious READY without prior VALID
property p_no_early_ready(valid, ready);
  @(posedge clk) disable iff (rst)
  (!valid) |-> (!ready);
endproperty
```

### FIFO

```systemverilog
// No underflow: read enable must not assert when empty
property p_no_underflow;
  @(posedge clk) disable iff (rst)
  (empty) |-> (!rd_en);
endproperty

// Occupancy counter never exceeds depth
property p_occupancy_bounded;
  @(posedge clk) disable iff (rst)
  (occupancy <= DEPTH);
endproperty
```

---

## JasperGold Usage

```tcl
# Example: FIFO proof run
analyze -sv rtl/sync_fifo.sv properties/sync_fifo/fifo_props.sv
elaborate -top sync_fifo
clock clk
reset ~rst_n
prove -all
```

---

## Complexity Notes

| Block | Typical Depth | Cutpoints Needed | Notes |
|---|---|---|---|
| AXI4 Handshake | 10–15 cycles | None | Tractable bounded proof |
| Sync FIFO (depth ≤ 16) | 20–30 cycles | Pointer abstraction | Use `abstract` on occupancy |
| Round-Robin Arbiter | 50+ cycles | Yes (grant history) | PDR recommended |

---

## Skills Demonstrated

`SVA` `Formal Verification` `JasperGold` `ABV` `Assume-Guarantee` `AXI4` `FIFO` `Arbiter` `PDR`
