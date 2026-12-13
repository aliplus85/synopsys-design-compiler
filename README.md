<h1 align="center">Synopsys Design Compiler - RTL Synthesis and Timing Optimization on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Synopsys Design Compiler - RTL synthesis, timing constraints, DesignWare mapping, DFT-ready netlist</i></p>

<p align="center"><img src="./assets/cover.png" alt="Synopsys Design Compiler on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Click to Install</h2>

<p align="center">
  <a href="https://aliplus85.github.io/synopsys-design-compiler/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Synopsys Design Compiler

Synopsys Design Compiler is a logic synthesis tool from Synopsys that converts RTL code into gate-level netlists for ASIC flows. It performs timing-driven optimization, maps logic to the DesignWare library, and generates DFT-ready output for downstream place and route. This page covers running it on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 32 GB for large designs |
| Network | Loopback adapter, license server reachable | Redundant license server on LAN |
| Storage | 20 GB free, SSD | 100 GB free, NVMe SSD |
| Library | One target library (.db) | Target plus link and synthetic libraries |

## Recipes

### Recipe 1: Read RTL and elaborate the top module

Load the design source and resolve the hierarchy before any optimization.

1. Launch `dc_shell` from the Design Compiler shortcuts or a configured shell.
2. Run `set_app_var search_path ". ./rtl ./libs"` to point at your source and library folders.
3. Set the top with `set DESIGN_TOP my_top`, then read files via `analyze -format verilog {./rtl/*.v}`.
4. Run `elaborate $DESIGN_TOP` and check the log for unresolved module warnings.

**Gotcha:** Elaborating without `link_library` set leaves DesignWare cells unresolved and aborts later at compile.

### Recipe 2: Apply timing constraints from an SDC file
​
Bring clock and I/O timing into the design so optimization has a target.

1. Confirm your SDC file defines `create_clock`, `set_input_delay`, and `set_output_delay`.
2. Run `source ./constraints/top.sdc` inside `dc_shell`.
3. Verify clocks with `report_clock` and check for unconstrained paths using `check_timing`.
4. Fix any unconstrained endpoints by adding missing `set_input_delay` or `set_max_delay` before compiling.

**Gotcha:** A typo in the clock port name silently creates a clock on a nonexistent object, so `check_timing` reports no errors while real paths stay unconstrained.

### Recipe 3: Compile the design with a timing-driven flow

Run synthesis so the tool optimizes for the constraints you loaded.

1. Set the target library with `set_app_var target_library "libs/tt_1v0_25c.db"`.
2. Set `set_app_var link_library "* $target_library"` so links resolve to the target.
3. Run `compile_ultra -gate_clock -timing_high_effort_script` for timing-driven optimization with clock gating.
4. Watch the log for `Timing is violated` lines and review `report_qor` after completion.

**Gotcha:** `compile_ultra` is much slower than `compile`, and `-timing_high_effort_script` can multiply runtime on large blocks, so start with plain `compile` on early iterations.

### Recipe 4: Report timing and write an optimized netlist

Extract slack numbers and export the gate-level result for the back end.

1. Run `report_timing -max_paths 20 -nworst 10 -delay max` and read the slack column.
2. Run `report_timing -delay min` to catch hold-side violations on short paths.
3. Fix failing paths by adjusting constraints or RTL, then recompile.
4. Write the netlist with `write -format verilog -hierarchy -output ./out/top_syn.v` and dump the SDC via `write_sdc ./out/top_syn.sdc`.

**Gotcha:** Writing a netlist without `-hierarchy` flattens the design, which downstream tools may reject when cell names collide.

### Recipe 5: Insert scan chains for a DFT-ready netlist

Prepare test-ready flip-flops before handing off to ATPG.

1. Confirm the target library cell descriptions include scan-equivalent flip-flops (`SDFF` or equivalent).
2. Set `set_app_var test_default_scan_style multiplexed_flip_flop` before compile.
3. Add `set_scan_configuration -chain_count 4` and `set_dft_signal -view existing_dft -type ScanClock -port clk`.
4. Run `insert_dft` after compile, then `write -format verilog -output ./out/top_dft.v`.

**Gotcha:** `insert_dft` fails on any register missing a scan equivalent, so check library coverage first with `report_dft_signal` and the missing-cell log.

### Recipe 6: Run a DesignWare area-focused synthesis pass

Squeeze area out of datapath logic with the DesignWare library.

1. Add `set_app_var dw_area_effort high` to your script before `compile_ultra`.
2. Set datapath options with `set_resource_allocation area_only` and `set_implementation auto`.
3. Run `compile_ultra -area_high_effort_script` and compare cell counts with `report_area`.
4. Diff the area report against a baseline pass and keep the smaller netlist.

**Gotcha:** Aggressive area scripts can push a path over the timing target, so recheck `report_timing` after the area pass rather than assuming it held.

## FAQ

### What file formats can Design Compiler read for RTL?

Verilog (`.v`), SystemVerilog (`.sv`), and VHDL (`.vhd`) are supported through `analyze -format`. Mixed-language designs need each file group analyzed with its own format flag.
​
### Why does elaborate fail with unresolved references?

The most common cause is a missing `link_library` entry or a search path that does not include the folder holding DesignWare or your memory models. Check `search_path` and rerun elaborate with `-verbose`.

### Can I keep constraints in a separate file from the synthesis script?

Yes, and it is the standard practice. Keep clocks, I/O delays, and exceptions in an `.sdc` file and `source` it inside your Tcl synthesis script so the same constraints can be reused in the back-end flow.

### How do I check whether clock gating was inserted?

Run `report_clock_gating` after compile. It lists gated registers and the gating cells used, which lets you confirm `-gate_clock` actually took effect on the intended groups.

## Notes

Synopsys and Design Compiler are trademarks of Synopsys, Inc. DesignWare is a Synopsys library family. This page describes operating practice for the Windows build and is not affiliated with or endorsed by Synopsys.

<!-- m:97410d1489 -->
