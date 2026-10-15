# FPGA Platform

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Primary target: Digilent Basys 3

| Item | Value |
|------|--------|
| Part | `xc7a35tcpg236-1` (Artix-7) |
| Clock | 100 MHz on-board oscillator (SoC top); 1 ms `step_en` tick divider for the N=16 LIF PE |
| UART | 115200 baud default (matches silicon-bridge) |
| Constraints | `constraints/basys3.xdc`; `constraints/basys3_soc.xdc` (SoC-only switch pins) |
| Alt constraints | `constraints/artix7_trainer.xdc` |
| Switches used by the SoC | **SW15**: LED view (0 = spike bitmap, 1 = status/class word). **SW14**: `learn_en` for `StdpWriteback` (0 = default, demo weights unchanged; 1 = online STDP writeback, #103). All `sw[15:0]` are 2FF-synced and echoed in response bytes 34–35 |
| LD3 | Sticky `ingress_fault` (`rx_abort OR route_fault`, #104) when SW15 = 1 |

## Reset polarity

SoC top keeps XDC-friendly `rst_n` port naming; BTNC/CPU_RESET is **active-high** on the board and inverted in RTL to active-low `rst` for submodules (documented in top header).

## Bring-up status (Phase C)

One-time manual board smoke **PASS** on 2026-09-13 (#68): LED0 heartbeat blink, DONE high — [docs/phase-c-board-smoke.md](https://github.com/rmems/silicon-hdl/blob/main/docs/phase-c-board-smoke.md). This is *not* a UART host session; host↔SoC E2E is Verilator + the runbook in `docs/host-soc-e2e.md`. Automated/repeatable board-in-loop is not started.

## N=16 resource budget

Real routed build (#86): 892 LUTs / 1660 FFs / 1.5 BRAM tiles / 0 DSPs / 36 IOBs; WNS +1.230 ns, WHS +0.106 ns, zero failing endpoints. **This is from before #103/#104.** No routed build with `StdpWriteback` driving `WeightRam` or with `AerRouteTable` has been recorded yet (see `docs/resource-budget-n16.md`).

## Related

- [SoC and Demos](SoC-and-Demos)
- [Build and Simulation](Build-and-Simulation)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
