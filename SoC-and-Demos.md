# SoC and Demos

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> Maturity vocabulary per the README "What works on `main`" table: **works** / **partial** / **not wired**.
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
| Runtime writes | 5-byte `0xA5` frame writes weight/threshold/leak at runtime (#63/#89); held until PE idle; output-weight bank is INIT-only; sign-bit-set threshold writes rejected |

### `SocProtocolFsm`

The host↔SoC application protocol FSM (#62/#82): decodes the 33-byte `0xAA` + 16-word big-endian stimulus frame, holds a completed frame for the next logical tick, and emits the 36-byte potential/spike/aux response with `tx_busy`-safe serialization. Incomplete RX frames abort after an inter-byte idle timeout (not mid-payload `0xAA` resync); triggers arriving while a frame is serializing are coalesced into a single latest-wins pending snapshot. Response bytes 34–35 echo synchronized `sw[15:0]` (`aux_state`); default SW15=0 keeps the N=16 spike-bitmap view.

### `SocStatusLeds`

Combinational LED mux (#65, #83): the 3-class argmax from `OutputLayer` is latched onto `status_word[15:13]` (SW15 = 1, 2FF-synced), LED-only — the 36-byte UART frame is unchanged. [docs/led-map.md](https://github.com/rmems/silicon-hdl/blob/main/docs/led-map.md), SoC-only `constraints/basys3_soc.xdc`.

### Testbenches

`spikenaut-soc-sv/tb/`: `tb_Basys3_Top` (tick divider, UART-event → tick handoff, tests 13a/13b against live nets), `tb_SocProtocolFsm`, `tb_SocStatusLeds`, `tb_SocFrameGolden` (golden frame replay through the real FSM).

## Phase C board smoke

One-time manual smoke **PASS** on 2026-09-13 (#68, `7208d8c`): LED0 heartbeat blink, DONE high — [docs/phase-c-board-smoke.md](https://github.com/rmems/silicon-hdl/blob/main/docs/phase-c-board-smoke.md). No UART host session on the board yet; host↔SoC E2E is Verilator + runbook.

## `synapse_demo_basys3_top` (lib_synapse)

**File:** `synapse-link-hdl/examples/basys3/Basys3_Top.sv`  
Demo top around `SynapseRouter` (unique module name to avoid collision with SoC top).

## Related

- [Memory Init](Memory-Init)
- [Build and Simulation](Build-and-Simulation)
- [FPGA Platform](FPGA-Platform)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
