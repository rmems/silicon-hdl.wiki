# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning here |
|------|----------------|
| **lib_core** | SNN RTL library (`spikenaut-core-sv`) |
| **lib_bridge** | UART transport RTL |
| **lib_soc** | Basys 3 SoC top + host protocol FSM + status LEDs |
| **lib_synapse** | `AerRouteTable` (canonical route table used by the SoC) + standalone `SynapseRouter` demo top |
| **Q8.8** | 16-bit fixed-point memory encoding — **signed two's-complement** since 0.2.0 (`0xFF00` = −1.0 Dale-I) |
| **INIT_FILE** | `$readmemh` path parameter on RAMs |
| **AER** | Address-event representation |
| **aer-route-v1** | 16 × 16-bit route-entry ABI (`valid`, `terminal`, reserved, 4-bit `next_addr`) consumed by `AerRouteTable`; [docs/aer-routing-contract.md](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/docs/aer-routing-contract.md) |
| **`ingress_fault`** | Sticky `status_word[3]` / LD3 = `SocProtocolFsm.rx_abort OR route_fault`; cleared by reset or the next accepted `0xAA` frame |
| **`StdpWriteback`** | Per-post-neuron `StdpController` bank that writes STDP updates back into `WeightRam` after `tick_done` |
| **SW14 / `learn_en`** | Optional online-learn switch for `StdpWriteback` (default 0 = demo weights unchanged) |
| **SiliconBridge** | On-chip UART wrapper (byte pipe) |
| **SiliconBridge v3.0** | Application-layer wire contract: 33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` runtime write (targets 0–3) (decoded by `SocProtocolFsm`, not the RTL module) |
| **`SocProtocolFsm`** | SoC host↔SoC application protocol FSM (stimulus frames, response frames, runtime RAM writes) |
| **`SocStatusLeds`** | Combinational LED mux; 3-class argmax on `status_word[15:13]`; sticky `ingress_fault` on bit 3 |
| **`OutputLayer`** | Reduces one tick's `spike_bitmap` to 3 signed Q8.8 class scores + one-hot argmax |
| **`step_en`** | 1 ms logical-tick pulse (100_000 cycles at 100 MHz) gating `LifNeuron` / `StdpController` updates (`StdpWriteback` pulses one local `stdp_tick` per logical tick) |
| **Golden vectors** | Generated f32→Q8.8→`.mem`→Verilator LIF traces and UART frame vectors; `--check` drift gates fail CI on regeneration mismatch |
| **Dedup guardian** | CI/script forbidding duplicate modules |
| **WNS** | Worst negative slack (timing) |
| **Phase C** | One-time manual board smoke (2026-09-13 PASS) — heartbeat only, no UART session |
| **Basys 3** | Artix-7 student board target |


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
