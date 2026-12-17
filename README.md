# CV32E40P Physical Design

Physical design implementation of the **CV32E40P RISC-V processor core**, using Synopsys Fusion Compiler and the SAED32 technology library.

This project explores the RTL-to-physical-design flow, covering synthesis, floorplanning, power planning, placement, clock tree synthesis, and routing.

## Project Overview

The goal of this project is to implement and analyze the physical design of the CV32E40P processor core, evaluating design metrics such as:

- Cell area and utilization
- Setup and hold timing
- Signal integrity and electrical constraints
- Power distribution network connectivity
- Physical implementation quality

The design uses `cv32e40p_top` as its RTL top module.

## Technology and Tools

| Component | Configuration |
|---|---|
| Design | CV32E40P |
| RTL top module | `cv32e40p_top` |
| Technology | SAED32, 32 nm |
| Physical design tool | Synopsys Fusion Compiler |
| Fusion Compiler version | X-2025.06-SP3 |
| Clock frequency | 200 MHz |
| Clock period | 5 ns |
| Supply nets | VDD / VSS |
| Timing corners | FF / SS / TT |

## Implementation Flow

The physical implementation is organized into sequential stages:

1. **Initialization:** technology and library configuration, RTL analysis, elaboration, and timing scenario setup.
2. **Synthesis:** logic synthesis and optimization using `compile_fusion`.
3. **Floorplanning:** core definition, placement constraints, and initial physical setup.
4. **Power Planning:** power rings, power mesh, and PG connectivity verification.
5. **Placement:** standard-cell placement and optimization.
6. **Clock Tree Synthesis (CTS):** clock distribution network implementation.
7. **Routing:** signal routing and final physical optimization.

Each stage uses a saved design checkpoint to preserve implementation progress.

## Repository Organization

The repository contains the RTL source files, technology and library data, implementation scripts, constraints, reports, and generated design databases.

Main directories include:

- `rtl/`: RTL source files.
- `scripts/`: implementation and automation scripts.
- `tool_data/`: tool-specific setup and configuration files.
- `constraints/`: timing and design constraints.
- `tech/`: technology files.
- `lef/`, `db/`, `libs/`: physical and logical library data.
- `dlib/`: Fusion Compiler design database.
- `outputs/`: generated implementation outputs.
- `rpt/`: reports and analysis results.
- `docs/`: project documentation.

## Current Progress

- [x] Design initialization
- [x] RTL synthesis
- [x] Floorplanning
- [x] Power planning and PG connectivity verification
- [ ] Placement
- [ ] Clock Tree Synthesis
- [ ] Routing
- [ ] Final design analysis

## Timing Configuration

The design is configured for a 200 MHz clock, corresponding to a 5 ns clock period.

Multi-corner analysis is performed using three timing corners:

- FF: Fast-Fast
- SS: Slow-Slow
- TT: Typical-Typical

## Notes

This repository is part of an academic physical design project. Implementation results, design decisions, and optimization experiments are documented throughout the development process.
