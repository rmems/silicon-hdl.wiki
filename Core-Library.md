# Core Library (lib_core)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Path:** `spikenaut-core-sv/rtl/`

> **Signed Q8.8 since 0.2.0 (#73/#91):** `LifNeuron` / `LifNeuronArray` read
> weights, thresholds, and leak as **signed two's-complement Q8.8**. A Dale-inhibitory
> weight like `0xFF00` (= −1.0) subtracts from the membrane instead of misreading as
> a large positive. Leak decays symmetrically toward 0 from either side (clamped at 0);
> integrate saturates at `16'h7FFF` / `16'h8000` instead of wrapping. Both `LifNeuron`
> and `StdpController` update only when `step_en` is high.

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

On-chip STDP with pre/post traces; drives weight write-back (`weight_we` only on actual change, not every spike). **Classical Bi–Poo polarity since #55/#77:** pre-then-post potentiates (LTP), post-then-pre depresses (LTD). On the demo path it observes neuron 0 only and its write ports stay open — STDP writeback is still open work ([issue #70](https://github.com/rmems/silicon-hdl/issues/70)).

## Testbenches

`spikenaut-core-sv/tb/` — unit TBs including INIT_FILE tests (`tb_WeightRam_init`, `tb_NeuronParamRam_init`), mixed-sign Dale coverage (`tb_LifNeuron`, `tb_LifNeuronArray`), golden replay TBs (`tb_LifNeuron_golden`, `tb_OutputLayer_golden`), and `tb_StdpController` locking the Bi–Poo policy.

## Related

- [Memory Init](Memory-Init)
- [SoC and Demos](SoC-and-Demos)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
