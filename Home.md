# silicon-hdl

![An orderly field of reusable logic cells and clock traces on a generic FPGA layout, no labeled pins](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-hdl?branch=main)

**Deduplicated, Vivado-ready SystemVerilog monorepo for neuromorphic / SNN FPGA primitives.**

**Target:** Digilent Basys 3 (Artix-7 `xc7a35tcpg236-1`) | **License:** MIT OR Apache-2.0
**Changelog release:** 0.2.0 (2026-09-14). The NIR/AER replay described below is on main.

Canonical RTL for LIF + weight/param RAMs + STDP (with opt-in writeback), on-chip UART bridge, a bounded AER route table in the main SoC, thin board tops, Verilator/Vivado tooling, and a **Deduplication Guardian**. Host export/UART client lives in **[silicon-bridge](https://github.com/rmems/silicon-bridge)** — not here.

## Libraries

| Lib | Path | Contents |
|-----|------|----------|
| **lib_core** | `spikenaut-core-sv/` | `LifNeuron`, `LifNeuronArray`, `WeightRam`, `NeuronParamRam`, `OutputLayer`, `StdpController`, `StdpWriteback` |
| **lib_bridge** | `spikenaut-bridge-sv/` | `UartRx`, `UartTx`, `SiliconBridge` |
| **lib_soc** | `spikenaut-soc-sv/` | `spikenaut_soc_basys3_top`, `SocProtocolFsm`, `SocStatusLeds` |
| **lib_synapse** | `synapse-link-hdl/` | `AerRouteTable` (canonical, used by the main SoC) · `SynapseRouter` + `synapse_demo_basys3_top` (standalone identity demo) |

Compile order: **lib_bridge + lib_core + lib_synapse → lib_soc** (the SoC top now instantiates `AerRouteTable`). No duplicate module definitions (guardian-enforced).

## Since 0.2.0 (on `main`, Unreleased)

| Change | PR | What it means |
|--------|----|---------------|
| **Bounded multi-hop AER routing** | [#104](https://github.com/rmems/silicon-hdl/pull/104) (#71 / RM-259) | New `AerRouteTable`: 16 × 16-bit `aer-route-v1` entries, up to 4 lookups, fails closed. The SoC routes the lowest active input lane before LIF and STDP. `0xA5` target 3 rewrites entries at runtime. LD3 is now a sticky `ingress_fault`. Wire frames unchanged (33 / 36 / 5 bytes). README status: **partial** (no NIR producer and no board acceptance yet). See [Synapse Link](Synapse-Link). |
| **Closed STDP writeback (opt-in)** | [#103](https://github.com/rmems/silicon-hdl/pull/103) (closes #70) | New `StdpWriteback` writes STDP weight changes back into the single-port `WeightRam` after `tick_done`. Gated by **SW14** (default off, so F1 demo weights are unchanged). `StdpController` now saturates at `16'h7FFF` / `16'h8000`. README status: **works, opt-in**. See [Core Library](Core-Library). |
| Fail-closed timing gate | #104 | `scripts/check_wns.py` now **fails** when the timing report is missing or WNS/WHS cannot be parsed (it used to skip). |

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
| [Synapse Link](Synapse-Link) | `AerRouteTable` (aer-route-v1) + demo `SynapseRouter` |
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

# AER route image drift gate
python3 scripts/gen_aer_route_vectors.py --check
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: October 15, 2026*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/silicon-hdl/tree/ed52af644103822833bca4e16847dde2c5c21a8c).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-hdl?branch=main).
- [Consume and replay a NIR/AER bundle](NIR-AER-Bundle-and-Replay).
