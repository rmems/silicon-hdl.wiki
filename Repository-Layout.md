# Repository Layout

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
silicon-hdl/
├── spikenaut-core-sv/       # lib_core
│   ├── rtl/                 # LifNeuron, LifNeuronArray, WeightRam, NeuronParamRam, OutputLayer, StdpController, StdpWriteback
│   ├── tb/                  # unit testbenches (+ INIT, golden, mixed-sign)
│   ├── mem/                 # Q8.8 .mem images (merged_v2_*) + golden/
│   └── doc/
├── spikenaut-bridge-sv/     # lib_bridge
│   ├── rtl/                 # UartRx, UartTx, SiliconBridge
│   └── tb/                  # tb_UartRx, tb_UartTx, tb_SiliconBridge
├── spikenaut-soc-sv/        # lib_soc — wrappers only
│   ├── rtl/                 # Basys3_Top.sv (spikenaut_soc_basys3_top), SocProtocolFsm, SocStatusLeds
│   ├── tb/                  # tb_Basys3_Top, tb_SocProtocolFsm, tb_SocStatusLeds, tb_SocFrameGolden
│   └── ip/
├── synapse-link-hdl/        # lib_synapse
│   ├── src/                 # AerRouteTable.sv (SoC route table), SynapseRouter.sv (demo)
│   ├── mem/                 # aer_routes_identity_n16.{mem,json}, aer_routes_test_multihop_n16.mem (generated)
│   ├── tb/                  # tb_AerRouteTable
│   └── examples/basys3/     # synapse_demo_basys3_top
├── constraints/             # basys3.xdc, basys3_soc.xdc, artix7_trainer.xdc
├── scripts/                 # build_soc.tcl, sim_core.tcl, dedup_guardian.py, quality.sh,
│                            # q88.py, lif_reference.py, gen_golden_frame_vectors.py, gen_golden_lif_vectors.py,
│                            # gen_aer_route_vectors.py, check_wns.py
├── tests/                   # pytest (dedup guardian, golden frame/LIF vectors, AER route vectors, check_wns)
├── docs/                    # boundary-matrix, interface-alignment, host-soc-e2e, led-map,
│                            # golden-lif-vectors, lif-array-connectivity-model, timestep-contract,
│                            # releases, phase-c-board-smoke, resource-budget-n16, quality-stack-status,
│                            # aer-routing-contract, pr-response-checklist
├── CHANGELOG.md             # 0.2.0 demo-complete cut (2026-09-14) + Unreleased (#103, #104)
└── .github/workflows/       # sim, dedup-guardian, vivado-ci (self-hosted), coverage, project-hardware
```

## Module ownership (exactly one definition each)

| Module | Path |
|--------|------|
| `LifNeuron` / `LifNeuronArray` | `spikenaut-core-sv/rtl/` |
| `WeightRam` / `NeuronParamRam` | `spikenaut-core-sv/rtl/` |
| `OutputLayer` | `spikenaut-core-sv/rtl/` |
| `StdpController` / `StdpWriteback` | `spikenaut-core-sv/rtl/` |
| `UartRx` / `UartTx` / `SiliconBridge` | `spikenaut-bridge-sv/rtl/` |
| `SocProtocolFsm` / `SocStatusLeds` | `spikenaut-soc-sv/rtl/` |
| `AerRouteTable` / `SynapseRouter` | `synapse-link-hdl/src/` |
| `spikenaut_soc_basys3_top` | `spikenaut-soc-sv/rtl/Basys3_Top.sv` |
| `synapse_demo_basys3_top` | `synapse-link-hdl/examples/basys3/Basys3_Top.sv` |

SoC/demo **instantiate** core/bridge; they do not redefine them.

## Related

- [Deduplication Guardian](Deduplication-Guardian)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
