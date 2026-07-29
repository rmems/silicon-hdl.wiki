# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Prerequisites

- **Verilator** + pytest (free CI path)  
- Optional: **Vivado** for synth/bitstream (self-hosted `vivado-ci`)  
- Board: Digilent **Basys 3** for hardware bring-up  

Work from the **repo root** so relative `INIT_FILE` / `.mem` paths resolve.

## Dedup first

```bash
python scripts/dedup_guardian.py
```

## Core simulation (Vivado batch)

```bash
vivado -mode batch -source scripts/sim_core.tcl
```

## SoC bitstream (Vivado batch)

```bash
vivado -mode batch -source scripts/build_soc.tcl
```

Project lands under `vivado_projects/spikenaut_soc` for part `xc7a35tcpg236-1`.

## Quality scripts

```bash
# see scripts/quality.sh and pytest for guardian unit tests
pytest tests/
```

## Next

- [Core Library](Core-Library)
- [Memory Init](Memory-Init)
- [Build and Simulation](Build-and-Simulation)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `363bd74` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

