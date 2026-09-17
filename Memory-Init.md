# Memory Init (Q8.8 `.mem`)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Path:** `spikenaut-core-sv/mem/` — see [`mem/README.md`](https://github.com/rmems/silicon-hdl/blob/main/spikenaut-core-sv/mem/README.md) for the signedness contract, weight layout, and golden-vector procedure.

## Active profile: `merged_v2` (signed two's-complement Q8.8)

| File | Words | Use |
|------|-------|-----|
| `merged_v2_weights.mem` | 256 | 16×16 weights → WeightRam ADDR=8 |
| `merged_v2_thresholds.mem` | 16 | NeuronParamRam |
| `merged_v2_decay.mem` | 16 | NeuronParamRam (leak) |
| `merged_v2_output_weights.mem` | 48 | Output weights → second WeightRam + `OutputLayer` (#72/#94) |

**Signedness contract (#73):** every image is **signed two's-complement Q8.8** — `0xFF00` is a Dale-inhibitory weight of −1.0, not 65280. `LifNeuron`/`LifNeuronArray` (weights, thresholds, decay) and `OutputLayer` (output weights) all read that format at runtime. The host runtime-write path (`SocProtocolFsm` `wr_data`) carries the same contract: a host writing a weight/threshold/leak word at runtime must send signed two's-complement Q8.8, not an unsigned magnitude. The host `.mem` encoder is signed as of silicon-bridge #60 (#98/#99). `scripts/q88.py` is the single signed Q8.8 codec on this side.

**Weight matrix layout (#92):** `merged_v2_weights.mem` is row-major — row *n* is neuron *n*'s own incoming weights from 16 external input channels, not a neuron-to-neuron connectivity matrix. Only columns 0–4 carry real telemetry weights (exp-025 bank); columns 5–15 are structurally zero. See [docs/lif-array-connectivity-model.md](https://github.com/rmems/silicon-hdl/blob/main/docs/lif-array-connectivity-model.md).

Format: one 16-bit Q8.8 hex word per line (signed). `$readmemh` skips `//` comments.

## RTL

```systemverilog
parameter string INIT_FILE = "NONE";  // typed string preferred
// when set: $readmemh(INIT_FILE, mem);
```

- Sim: `$fopen` precheck under `` `ifndef SYNTHESIS ``  
- Synth: `$readmemh` for BRAM init (UG901)  
- Paths relative to **tool CWD** (repo root in CI); Vivado build may force absolute generics  

Source vault: Spikenaut-SNN `merged_v2` dataset (re-copy after retrain; do not invent hex). The generator enforces the Spikenaut commit pin (`6965e12a`) with a SHA-256 per image — changing a bank without updating `BANK_DIGESTS` fails loudly.

## Golden vectors (drift gates)

- `mem/golden/` — generated f32 → Q8.8 → `.mem` → Verilator LIF traces from the pinned exp-025 Dale bank (no weight hand-authored; the generator asserts the f32 round trip returns the identical bank word). Consumed by `tb_LifNeuron_golden` / `tb_OutputLayer_golden` (#66/#95). Regenerate with `python3 scripts/gen_golden_lif_vectors.py`; `scripts/gen_golden_lif_vectors.py --check` is a drift gate in `scripts/quality.sh`, `sim.yml`, and `tests/test_golden_lif_vectors.py`. The vectors are shown to discriminate the signed path (wrong LIF variants must fail against them).
- `mem/golden/frame_golden_*.mem` — SiliconBridge v3.0 wire-framing vectors: byte count, big-endian word order, lane 0 first, bit *i* = neuron *i*, signed Q8.8. exp-025 cases decode words already committed; synthetic cases are tagged. `scripts/gen_golden_frame_vectors.py --check` + `tests/test_golden_frame_vectors.py` gate framing changes here, not on a board (#64/#96).

## Related

- [Core Library](Core-Library)
- [SoC and Demos](SoC-and-Demos)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
