# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning here |
|------|----------------|
| **lib_core** | SNN RTL library (`spikenaut-core-sv`) |
| **lib_bridge** | UART transport RTL |
| **lib_soc** | Basys 3 SoC top + host protocol FSM + status LEDs |
| **lib_synapse** | AER router + demo top |
| **Q8.8** | 16-bit fixed-point memory encoding — **signed two's-complement** since 0.2.0 (`0xFF00` = −1.0 Dale-I) |
| **INIT_FILE** | `$readmemh` path parameter on RAMs |
| **AER** | Address-event representation |
| **SiliconBridge** | On-chip UART wrapper (byte pipe) |
| **SiliconBridge v3.0** | Application-layer wire contract: 33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` RAM write (decoded by `SocProtocolFsm`, not the RTL module) |
| **`SocProtocolFsm`** | SoC host↔SoC application protocol FSM (stimulus frames, response frames, runtime RAM writes) |
| **`SocStatusLeds`** | Combinational LED mux; 3-class argmax on `status_word[15:13]` |
| **`OutputLayer`** | Reduces one tick's `spike_bitmap` to 3 signed Q8.8 class scores + one-hot argmax |
| **`step_en`** | 1 ms logical-tick pulse (100_000 cycles at 100 MHz) gating `LifNeuron` / `StdpController` updates |
| **Golden vectors** | Generated f32→Q8.8→`.mem`→Verilator LIF traces and UART frame vectors; `--check` drift gates fail CI on regeneration mismatch |
| **Dedup guardian** | CI/script forbidding duplicate modules |
| **WNS** | Worst negative slack (timing) |
| **Phase C** | One-time manual board smoke (2026-09-13 PASS) — heartbeat only, no UART session |
| **Basys 3** | Artix-7 student board target |


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
