# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/silicon-hdl**, grounded in package `main` @ `ecd2f3a` (2026-09-21).

> Post-transfer hygiene: this repo moved Limen-Neural → rmems (#75). Wiki links
> point at the current owner; historic Cubic links are kept as-is.

**Cubic wiki** (topology):  
https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home

## One-line mission

FPGA / SystemVerilog home for SNN primitives, on-chip UART transport, and Basys 3 tops — single-source modules, free-runner Verilator CI, optional Vivado.

## Learning-field note

README positions this tree as a **practice ground** on the HDL curve (AI-assisted, iterative). Expect sharp edges; corrections welcome. The README's "What this tree implements" maturity table (works / partial / not wired, pinned per release) is the canonical honesty record — see [SoC and Demos](SoC-and-Demos).

## Cubic → GitHub page map

| Cubic themes | GitHub wiki |
|--------------|-------------|
| Home / layout / agents / issues | Home, Overview, Repository Layout |
| HW arch / Basys 3 | Architecture, FPGA Platform |
| lib_core / bridge / soc / synapse | Core, Bridge, SoC, Synapse Link |
| LIF / RAMs / STDP / UART / bridge / router | Core / Bridge / Synapse pages |
| AER / compile rules / dedup | Architecture, Deduplication Guardian |
| Verilator / TB / Vivado / CI / XDC | Build and Simulation, CI, FPGA Platform |
| Adding modules / demos | Repository Layout, SoC and Demos |

## Since 0.2.0 (Unreleased on `main`)

| Change | Notes |
|--------|--------|
| **Bounded multi-hop AER routing (#104, #71 / RM-259)** | `AerRouteTable` in lib_synapse (16 × `aer-route-v1`, `MAX_HOPS=4`, fail-closed). Main SoC routes the lowest active lane before LIF/STDP; `0xA5` target 3; sticky `ingress_fault` on LD3; non-NIR identity image + drift gate; `check_wns.py` fail-closed. README: **partial** |
| **STDP writeback closed (#103, closes #70)** | `StdpWriteback` (one `StdpController` per post neuron) writes into `WeightRam` after `tick_done`; SW14 opt-in; `StdpController` saturates at `16'h7FFF` / `16'h8000`. README: **works, opt-in** |

## Recent mainline (July 29 wiki freeze → 0.2.0)

| Change | Notes |
|--------|--------|
| **0.2.0 demo-complete cut** | CHANGELOG + `docs/releases.md` (SemVer tags + GitHub Releases); pin `ba5d521` (#101); no GitHub Release published yet |
| Signed Dale E/I path (#73/#91) | `LifNeuron`/`LifNeuronArray` read signed two's-complement Q8.8; Dale-I subtracts; leak recovers toward 0 from both sides; saturating integrate |
| Signed-Q8.8 sweep honesty (#98/#99) | Host `.mem` encoder confirmed signed (silicon-bridge #60); §2.2 encoder claim + §1.1 clamp vs format range corrected |
| Golden vectors (#64/#96, #66/#95) | SiliconBridge v3.0 UART frame vectors + f32→Q8.8→`.mem`→Verilator LIF vectors; drift gates in CI (`--check`) |
| `OutputLayer` + class LEDs (#72/#94) | 3-class argmax of `spike_bitmap` × signed output weights → `status_word[15:13]`; LED-only, frame stays 36 bytes |
| SoC protocol FSM (#62/#82) | `SocProtocolFsm` decodes 33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` RAM write; idle-timeout + latest-wins snapshots |
| Runtime RAM write path (#63/#89) | `0xA5` target/addr/Q8.8 write pulse onto `WeightRam`/`NeuronParamRam`; writes held until PE idle |
| N=16 time-multiplexed PE (#81) | 1 ms `step_en` SoC, tick divider + UART-event → tick handoff in Verilator TB |
| Phase C board smoke (#68) | One-time heartbeat smoke PASS 2026-09-13 (LED0 blink, DONE high) — not a UART session |
| Resource budget refresh (#86) | Real routed build: 892 LUTs / 1660 FFs / 1.5 BRAM / 0 DSPs / 36 IOBs; WNS +1.230 ns, WHS +0.106 ns |
| `ASYNC_REG` on synchronizers (#85) | UartRx 2FF pair (and `sw` pair) declared; synthesis packs adjacent slices |
| STDP polarity fix (#55/#77) | Classical Bi–Poo (pre-then-post LTP, post-then-pre LTD); STDP gated by `step_en` |
| `LifNeuronArray` connectivity doc (#92) | Row-major: row *n* = neuron *n*'s incoming weights from 16 external channels; columns 5–15 structurally zero |


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
