# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Canonical detail: [docs/boundary-matrix.md](https://github.com/rmems/silicon-hdl/blob/main/docs/boundary-matrix.md) (LIM-9; refreshed in #79).

## Stack placement

```text
Rust training / runtime crates
        │  floats, thresholds, weights
        ▼
  silicon-bridge   ── .mem / UART ──►  silicon-hdl (this repo / bitstream)
        (host)                            (FPGA)
```

| Layer | Example |
|-------|---------|
| Host bridge | silicon-bridge ([rmems/silicon-bridge](https://github.com/rmems/silicon-bridge)) |
| **Hardware** | **silicon-hdl** |
| Neuron models (SW) | neuromod |
| Sensory | axon-encoder |

Historical name **Spikenaut-Hardware** ≈ this monorepo; prefer **silicon-hdl** in new docs.

## Owns

- SNN FPGA primitives (LIF, RAMs, STDP controller)  
- On-chip UART + `SiliconBridge` transport RTL  
- Host↔SoC application protocol (`SocProtocolFsm`): 33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` runtime write  
- AER `SynapseRouter` + thin Basys 3 tops  
- Vivado/Verilator flows for **this** tree  
- WNS gate scripts in-repo  
- Dedup / ownership map  

## Does not own

- Rust runtime / training / reward shapers  
- Host UART client / Q8.8 export tools (silicon-bridge)  
- Domain adapters (trading, mining, …)  
- Inventing weights (retrain/export from the vault or Hub; do not hand-author `.mem` hex)

## Internal compile order

```text
lib_bridge → lib_core → lib_soc / lib_synapse
```

## Related

- [Ecosystem](Ecosystem)
- [Bridge Library](Bridge-Library)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
