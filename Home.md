# silicon-hdl

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-hdl?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Deduplicated, Vivado-ready SystemVerilog monorepo for neuromorphic / SNN FPGA primitives.**

**Target:** Digilent Basys 3 (Artix-7 `xc7a35tcpg236-1`) | **License:** MIT OR Apache-2.0
| **Current version:** 0.2.0 (2026-09-14, changelogged in-repo; no GitHub Release published yet)

Canonical RTL for LIF + weight/param RAMs + STDP, on-chip UART bridge, thin board tops, AER router demo, Verilator/Vivado tooling, and a **Deduplication Guardian**. Host export/UART client lives in **[silicon-bridge](https://github.com/rmems/silicon-bridge)** — not here.

## Libraries

| Lib | Path | Contents |
|-----|------|----------|
| **lib_core** | `spikenaut-core-sv/` | `LifNeuron`, `LifNeuronArray`, `WeightRam`, `NeuronParamRam`, `OutputLayer`, `StdpController` |
| **lib_bridge** | `spikenaut-bridge-sv/` | `UartRx`, `UartTx`, `SiliconBridge` |
| **lib_soc** | `spikenaut-soc-sv/` | `spikenaut_soc_basys3_top`, `SocProtocolFsm`, `SocStatusLeds` |
| **lib_synapse** | `synapse-link-hdl/` | `SynapseRouter` + `synapse_demo_basys3_top` |

Compile order: **bridge → core → soc / synapse**. No duplicate module definitions (guardian-enforced).

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Mission + Cubic map |
| [Getting Started](Getting-Started) | Sim / Vivado |
| [Repository Layout](Repository-Layout) | Tree |
| [Architecture](Architecture) | Layer boundary |
| [FPGA Platform](FPGA-Platform) | Basys 3 |
| [Core Library](Core-Library) | lib_core modules |
| [Bridge Library](Bridge-Library) | UART / SiliconBridge |
| [SoC and Demos](SoC-and-Demos) | Tops + host protocol FSM |
| [Synapse Link](Synapse-Link) | AER router |
| [Memory Init](Memory-Init) | Signed Q8.8 `$readmemh` + golden vectors |
| [Build and Simulation](Build-and-Simulation) | TCL / Verilator / drift gates |
| [Deduplication Guardian](Deduplication-Guardian) | Dupe radar |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Ecosystem](Ecosystem) | Host stack |
| [Glossary](Glossary) | Terms |

## Quick commands

```bash
# Vivado (from repo root)
vivado -mode batch -source scripts/build_soc.tcl
vivado -mode batch -source scripts/sim_core.tcl

# Free-runner quality gate
./scripts/quality.sh

# Dedup
python scripts/dedup_guardian.py
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
