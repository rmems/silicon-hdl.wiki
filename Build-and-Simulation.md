# Build and Simulation

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Vivado TCL

| Script | Role |
|--------|------|
| `scripts/build_soc.tcl` | Create project, add bridge/core/soc + mem + XDC, synth/impl; emits `utilization_hier.rpt` |
| `scripts/sim_core.tcl` | Core unit simulation (Vivado 2026.1 fix in #24) |

Compile ownership comments in TCL: **no globs** for RTL ownership — explicit file lists.

## Verilator

CI `sim.yml` and local Verilator builds use repo-root CWD for INIT paths. `obj_dir/` is a local artifact tree. `scripts/quality.sh` is the local free-stack entrypoint (`--vivado` optional for the self-hosted path).

## Golden drift gates

- `python3 scripts/gen_golden_lif_vectors.py --check` — committed f32→Q8.8→`.mem`→Verilator LIF vectors must regenerate byte-identically (fails CI otherwise).
- `python3 scripts/gen_golden_frame_vectors.py --check` — committed SiliconBridge v3.0 wire-framing vectors must regenerate byte-identically.

Both are wired into `scripts/quality.sh`, `sim.yml`, and their `tests/test_golden_*.py` counterparts.

## Timing gate

`scripts/check_wns.py` + self-hosted `vivado-ci.yml` fail on negative WNS/WHS.

## N=16 resource budget (real routed build, #86)

892 LUTs / 1660 FFs / 1.5 BRAM tiles / 0 DSPs / 36 IOBs — WNS +1.230 ns, WHS +0.106 ns, zero failing endpoints. Per `utilization_hier.rpt`, `SocProtocolFsm` is ~61% of LUTs / ~68% of flip-flops (active + pending 16-word response snapshots); `SocStatusLeds` is 49 LUTs / 55 FFs. [docs/resource-budget-n16.md](https://github.com/rmems/silicon-hdl/blob/main/docs/resource-budget-n16.md).

## Related

- [CI and Quality](CI-and-Quality)
- [FPGA Platform](FPGA-Platform)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
