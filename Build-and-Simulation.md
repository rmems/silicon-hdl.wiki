# Build and Simulation

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Vivado TCL

| Script | Role |
|--------|------|
| `scripts/build_soc.tcl` | Create project, add bridge + core + synapse (`AerRouteTable`) → soc, the four `merged_v2` banks + `aer_routes_identity_n16.mem`, XDC; synth/impl; emits `utilization_hier.rpt` |
| `scripts/sim_core.tcl` | XSim unit/SoC simulation (Vivado 2026.1 fix in #24); now also runs `tb_StdpWriteback` and `tb_AerRouteTable` (with the non-identity `aer_routes_test_multihop_n16.mem` fixture) |

Compile ownership comments in TCL: **no globs** for RTL ownership — explicit file lists.

## Verilator

CI `sim.yml` and local Verilator builds use repo-root CWD for INIT paths. `obj_dir/` is a local artifact tree. `scripts/quality.sh` is the local free-stack entrypoint (`--vivado` optional for the self-hosted path).

## Golden drift gates

- `python3 scripts/gen_golden_lif_vectors.py --check` — committed f32→Q8.8→`.mem`→Verilator LIF vectors must regenerate byte-identically (fails CI otherwise).
- `python3 scripts/gen_golden_frame_vectors.py --check` — committed SiliconBridge v3.0 wire-framing vectors must regenerate byte-identically.

- `python3 scripts/gen_aer_route_vectors.py --check` — committed `aer-route-v1` identity image + metadata and the multi-hop test fixture must regenerate byte-identically (#104).

All three are wired into `scripts/quality.sh`, `sim.yml`, and their `tests/test_*.py` counterparts.

## Timing gate

`scripts/check_wns.py` + self-hosted `vivado-ci.yml` fail on negative WNS/WHS. Since #104 the gate is **fail-closed**: a missing timing report, or one where WNS or WHS cannot be parsed, now exits 1 instead of skipping (`tests/test_check_wns.py`).

## N=16 resource budget (real routed build, #86)

892 LUTs / 1660 FFs / 1.5 BRAM tiles / 0 DSPs / 36 IOBs — WNS +1.230 ns, WHS +0.106 ns, zero failing endpoints. Per `utilization_hier.rpt`, `SocProtocolFsm` is ~61% of LUTs / ~68% of flip-flops (active + pending 16-word response snapshots); `SocStatusLeds` is 49 LUTs / 55 FFs. [docs/resource-budget-n16.md](https://github.com/rmems/silicon-hdl/blob/main/docs/resource-budget-n16.md).

> **These numbers predate #103/#104.** `u_stdp` used to optimize away because its write ports were detached. `StdpWriteback` now drives a real `WeightRam` walk, and `AerRouteTable` is new logic. The resource doc says to treat the #73/#72 rows as the last measured baseline until a Vivado build of the new tree is recorded.

## Related

- [CI and Quality](CI-and-Quality)
- [FPGA Platform](FPGA-Platform)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
