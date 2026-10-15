# SoC and Demos

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> Maturity vocabulary per the README "What this tree implements" table: **works** / **partial** / **not wired** (STDP is now **works, opt-in**; AER routing is **partial**).
> The Basys SoC demo is **partial** — real in Verilator; live board evidence is a one-time heartbeat smoke (LED0 blink, DONE high), **not** a UART host session.

## `spikenaut_soc_basys3_top` (lib_soc)

**File:** `spikenaut-soc-sv/rtl/Basys3_Top.sv`

Thin Basys 3 wrapper that **instantiates** core + bridge (does not redefine them).

| Feature | Detail |
|---------|--------|
| Clock / UART / LEDs | 100 MHz, UART pins, 16 LEDs |
| Logical timestep | 1 ms `step_en` pulse (exact 100_000-cycle divider, #57/#60); time-multiplexed N=16 LIF PE (#81) |
| Weight RAM | `merged_v2_weights.mem`, `WEIGHT_ADDR_W=8` (256) |
| Threshold / leak NPRAM | `merged_v2_thresholds.mem`, `merged_v2_decay.mem` |
| Output weights | `merged_v2_output_weights.mem` via second `WeightRam` + `OutputLayer` (#72/#94) |
| Overrides | `WEIGHT_INIT_FILE` / `THRESH_INIT_FILE` / `LEAK_INIT_FILE` parameters; `build_soc.tcl` may pass absolute paths |
| Route table | `AerRouteTable` (`u_aer_router`) with `ROUTE_INIT_FILE = synapse-link-hdl/mem/aer_routes_identity_n16.mem` (#104). Lowest active input lane is routed before LIF and STDP; a failed route becomes a no-input tick |
| STDP | `StdpWriteback` (`u_stdp`, #103) writes weights back into `WeightRam` after `tick_done` when **SW14** = 1 (default 0) |
| Runtime writes | 5-byte `0xA5` frame: target 0 weight, 1 threshold, 2 leak (#63/#89), **3 AER route entry** (#104). Held while the PE, STDP writeback, or route engine is busy (`wr_block`). Output-weight bank is INIT-only. Sign-bit-set threshold/leak writes are rejected. Out-of-range target-3 addresses raise `route_fault` |
| WeightRam arbitration | PE sweep, then STDP column walk, then host `0xA5` weight write |

### `SocProtocolFsm`

The host↔SoC application protocol FSM (#62/#82): decodes the 33-byte `0xAA` + 16-word big-endian stimulus frame, holds a completed frame for the next logical tick, and emits the 36-byte potential/spike/aux response with `tx_busy`-safe serialization. Incomplete RX frames abort after an inter-byte idle timeout (not mid-payload `0xAA` resync); triggers arriving while a frame is serializing are coalesced into a single latest-wins pending snapshot. Response bytes 34–35 echo synchronized `sw[15:0]` (`aux_state`); default SW15=0 keeps the N=16 spike-bitmap view.

### `SocStatusLeds`

Combinational LED mux (#65, #83): the 3-class argmax from `OutputLayer` is latched onto `status_word[15:13]` (SW15 = 1, 2FF-synced), LED-only — the 36-byte UART frame is unchanged. Since #104, **status bit 3 (LD3) is the sticky `ingress_fault`**: `rx_abort OR route_fault`, cleared on reset or the next accepted `0xAA` frame (a coincident fault wins). [docs/led-map.md](https://github.com/rmems/silicon-hdl/blob/main/docs/led-map.md), SoC-only `constraints/basys3_soc.xdc`.

### Testbenches

`spikenaut-soc-sv/tb/`: `tb_Basys3_Top` (tick divider, UART-event → tick handoff, tests 13a/13b against live nets, test 14 STDP learn gate / LTP / deferred host write, test 12b target-3 route writes, multi-hop routing, stale-completion and partial-route guards), `tb_SocProtocolFsm`, `tb_SocStatusLeds`, `tb_SocFrameGolden` (golden frame replay through the real FSM).

## Phase C board smoke

One-time manual smoke **PASS** on 2026-09-13 (#68, `7208d8c`): LED0 heartbeat blink, DONE high — [docs/phase-c-board-smoke.md](https://github.com/rmems/silicon-hdl/blob/main/docs/phase-c-board-smoke.md). No UART host session on the board yet; host↔SoC E2E is Verilator + runbook.

## `synapse_demo_basys3_top` (lib_synapse)

**File:** `synapse-link-hdl/examples/basys3/Basys3_Top.sv`  
Demo top around the identity-only `SynapseRouter` (unique module name to avoid collision with SoC top). The main SoC uses `AerRouteTable` instead; see [Synapse Link](Synapse-Link).

## Related

- [Memory Init](Memory-Init)
- [Build and Simulation](Build-and-Simulation)
- [FPGA Platform](FPGA-Platform)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
