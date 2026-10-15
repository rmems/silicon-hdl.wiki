# Core Library (lib_core)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Path:** `spikenaut-core-sv/rtl/`

> **Signed Q8.8 since 0.2.0 (#73/#91):** `LifNeuron` / `LifNeuronArray` read
> weights, thresholds, and leak as **signed two's-complement Q8.8**. A Dale-inhibitory
> weight like `0xFF00` (= −1.0) subtracts from the membrane instead of misreading as
> a large positive. Leak decays symmetrically toward 0 from either side (clamped at 0);
> integrate saturates at `16'h7FFF` / `16'h8000` instead of wrapping. Both `LifNeuron`
> and `StdpController` update only when `step_en` is high (`StdpWriteback` pulses its controllers once per logical tick, so traces still count ticks, not fabric clocks).

## Modules

### `LifNeuron`

Leaky integrate-and-fire (parameterized `DATA_WIDTH` / `PARAM_WIDTH`, must be equal). Ports: `spike_in`, `weight`, `threshold`, `leak`, `spike_out`. Active-low reset; single-cycle spike pulse. Signed datapath (see note above); a sign-bit-set `threshold` write is rejected at the SoC (an idle neuron would otherwise spike continuously).

### `LifNeuronArray`

Time-multiplexed N=16 processing element behind one `LifNeuron` datapath (#81).
**Connectivity model** ([docs/lif-array-connectivity-model.md](https://github.com/rmems/silicon-hdl/blob/main/docs/lif-array-connectivity-model.md), #92): the weight bank is row-major — row *n* is neuron *n*'s own incoming weights from 16 **external input channels**, *not* a neuron-to-neuron connectivity matrix. Per the exp-025 bank's `legal_columns` / `unused_axons` metadata, only columns 0–4 carry real telemetry weights; columns 5–15 are structurally zero (not a missing RTL wire).

### `WeightRam`

Single-port sync weight RAM (`ADDR_WIDTH`, `DATA_WIDTH`, optional `INIT_FILE` string). Block RAM style. `$readmemh` when `INIT_FILE` ≠ `"NONE"`. The SoC instantiates a second `WeightRam` (`u_output_wram`, `ADDR_WIDTH=6`) for the output-weight bank via `OUTPUT_WEIGHT_INIT_FILE` — `INIT_FILE` is its only load path (no runtime write).

### `NeuronParamRam`

Per-address parameter RAM (one value per addr — separate instances for threshold vs leak). Same optional `INIT_FILE` pattern.

### `OutputLayer` (new, #72/#94)

Reduces one tick's `spike_bitmap` into **3 signed Q8.8 class scores** against `merged_v2_output_weights.mem` (row-major, `addr = neuron*3 + class`) and reports the argmax as a one-hot result. Triggered from `LifNeuronArray.tick_done` (not `step_en` — `spike_bitmap` only updates on `tick_done`). Accumulation reuses `LifNeuron`'s guard-bit saturating idiom at every one of the 48 steps, so a negative (Dale-inhibitory) output weight subtracts; 16 summed terms saturate at the signed Q8.8 extremes.

### `StdpController`

On-chip STDP with pre/post traces; drives weight write-back (`weight_we` only on actual change, not every spike). **Classical Bi–Poo polarity since #55/#77:** pre-then-post potentiates (LTP), post-then-pre depresses (LTD). Since #103 it saturates a ±1 LSB step at the signed Q8.8 extremes (`16'h7FFF` / `16'h8000`), so an inhibitory weight can potentiate back toward zero instead of freezing at `16'hFFFF`. The SoC no longer instantiates a lone `StdpController`; it uses `StdpWriteback` (below).

### `StdpWriteback` (new, #103, closes #70)

**File:** [`spikenaut-core-sv/rtl/StdpWriteback.sv`](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/spikenaut-core-sv/rtl/StdpWriteback.sv)

Closed-loop STDP writeback into the single-port `WeightRam`. It instantiates **one `StdpController` per post-synaptic neuron** and owns the time-multiplexed RAM port that a single controller cannot drive. Parameters: `DATA_WIDTH=16`, `NUM_NEURONS=16`, `ADDR_WIDTH=8`, `WINDOW_WIDTH=8`.

Per-tick contract (from the file header):

1. `step_en` latches this tick's `pre_spike`. `input_index` is captured **only on a pre event**, so the column walk follows the originating pre channel. A later post spike, or an idle tick that defaults `input_index` to 0, cannot potentiate a different synapse.
2. `tick_done && learn_en` starts a column snapshot: read `weight[neuron][column]` for every post neuron.
3. One local `stdp_tick` pulses all controllers together.
4. A handoff cycle captures each controller's `weight_we` / `weight_out` and serializes the changed weights back into `WeightRam` while the LIF PE is idle.

FSM states: `ST_IDLE → ST_READ_REQ → ST_READ_CAP → ST_UPDATE → ST_HANDOFF → ST_WRITEBACK`. `learn_en` is sampled only in `ST_IDLE`. When it is low the engine stays idle and traces freeze. A walk that has started always finishes. Addressing matches `LifNeuronArray`: `addr = neuron_row * NUM_NEURONS + input_column`.

In the SoC, `learn_en` is **SW14** (2FF-synced, default 0), so F1 demo weights stay at `INIT_FILE` / host `0xA5` values until you opt in. The pre column it captures is the **AER-routed** input index.

## Testbenches

`spikenaut-core-sv/tb/` — unit TBs including INIT_FILE tests (`tb_WeightRam_init`, `tb_NeuronParamRam_init`), mixed-sign Dale coverage (`tb_LifNeuron`, `tb_LifNeuronArray`), golden replay TBs (`tb_LifNeuron_golden`, `tb_OutputLayer_golden`), `tb_StdpController` locking the Bi–Poo policy and the saturating ±1 step, and `tb_StdpWriteback` (drives a real `WeightRam`: learn gate, LTP writeback, originating-pre-column latch).

## Related

- [Memory Init](Memory-Init)
- [SoC and Demos](SoC-and-Demos)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
