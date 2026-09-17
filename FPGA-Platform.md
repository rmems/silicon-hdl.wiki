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

## Reset polarity

SoC top keeps XDC-friendly `rst_n` port naming; BTNC/CPU_RESET is **active-high** on the board and inverted in RTL to active-low `rst` for submodules (documented in top header).

## Bring-up status (Phase C)

One-time manual board smoke **PASS** on 2026-09-13 (#68): LED0 heartbeat blink, DONE high — [docs/phase-c-board-smoke.md](https://github.com/rmems/silicon-hdl/blob/main/docs/phase-c-board-smoke.md). This is *not* a UART host session; host↔SoC E2E is Verilator + the runbook in `docs/host-soc-e2e.md`. Automated/repeatable board-in-loop is not started.

## N=16 resource budget

Real routed build (#86): 892 LUTs / 1660 FFs / 1.5 BRAM tiles / 0 DSPs / 36 IOBs; WNS +1.230 ns, WHS +0.106 ns, zero failing endpoints.

## Related

- [SoC and Demos](SoC-and-Demos)
- [Build and Simulation](Build-and-Simulation)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
