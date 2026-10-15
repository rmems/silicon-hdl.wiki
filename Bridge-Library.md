# Bridge Library (lib_bridge)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Path:** `spikenaut-bridge-sv/rtl/`  
**Host contract:** [docs/interface-alignment.md](https://github.com/rmems/silicon-hdl/blob/main/docs/interface-alignment.md) (host `.mem` encoder recorded as signed two's-complement Q8.8 since #98)

## Modules

### `UartRx` / `UartTx`

Parameterized `CLK_FREQ`, `BAUD_RATE` (default 100 MHz / 115200), `DATA_WIDTH` (default 8). RX uses a 2FF synchronizer on the async pin, now carrying `(* ASYNC_REG = "TRUE" *)` (#85) so synthesis packs the flops into adjacent slices and will not replicate or retime them. Unit TBs: `tb_UartRx` (2FF sync), `tb_UartTx` (baud-timed 8N1), `tb_SiliconBridge` (`tx_busy` handshake) — all wired into `scripts/quality.sh`, `sim.yml`, and `sim_core.tcl` (#58/#80).

### `SiliconBridge`

Wraps RX+TX for a **UART byte pipe**:

- Defaults match silicon-bridge host serial settings.  
- **No** opcodes / sync bytes / multi-byte frames in this module.  
- Host "SiliconBridge v3.0" framing (`0xAA` + Q8.8 words + spike bitmap) is an **application protocol** layered in `SocProtocolFsm` + host crate — see [SoC and Demos](SoC-and-Demos).

Internal ports: `rx_data`/`rx_valid`, `tx_data`/`tx_send`/`tx_busy`.

## SiliconBridge v3.0 wire contract (application layer)

Pinned by golden frame vectors (`spikenaut-core-sv/mem/golden/frame_golden_*.mem`, #64/#96): **33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` runtime write** (targets 0 weight / 1 threshold / 2 leak / 3 AER route entry since #104; frame lengths unchanged). Byte count, big-endian word order, lane 0 first, bit *i* = neuron *i*, signed Q8.8. `tb_SocFrameGolden` replays every golden pair through the real `SocProtocolFsm` in both directions, idle and under bridge back-pressure, and fails if a 37th response byte appears. The output class (#72) is **not** in the frame — it stays LED-only. Full frame layout, case table, and board-in-loop runbook: [docs/host-soc-e2e.md](https://github.com/rmems/silicon-hdl/blob/main/docs/host-soc-e2e.md).

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)
- [SoC and Demos](SoC-and-Demos)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
