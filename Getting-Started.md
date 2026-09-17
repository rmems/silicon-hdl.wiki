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

## Free-runner quality gate

```bash
./scripts/quality.sh
```

Runs the Verilator TBs, golden `--check` drift gates, dedup guardian, and pytest.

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
# golden drift gates
python3 scripts/gen_golden_lif_vectors.py --check
python3 scripts/gen_golden_frame_vectors.py --check

# see scripts/quality.sh and pytest for guardian unit tests
pytest tests/
```

## Host↔SoC E2E

`docs/host-soc-e2e.md` has the SiliconBridge v3.0 frame layout, golden case table,
simulation-only and board-in-loop runbooks, and troubleshooting.

## Next

- [Core Library](Core-Library)
- [Memory Init](Memory-Init)
- [Build and Simulation](Build-and-Simulation)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
