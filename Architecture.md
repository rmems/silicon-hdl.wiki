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

- SNN FPGA primitives (LIF, RAMs, STDP controller + `StdpWriteback`)  
- On-chip UART + `SiliconBridge` transport RTL  
- Host↔SoC application protocol (`SocProtocolFsm`): 33-byte `0xAA` request / 36-byte response / 5-byte `0xA5` runtime write  
- The `aer-route-v1` **consumer**: `AerRouteTable`, its committed identity image, and target-3 runtime writes ([docs/aer-routing-contract.md](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/docs/aer-routing-contract.md))  
- Standalone `SynapseRouter` demo + thin Basys 3 tops  
- Vivado/Verilator flows for **this** tree  
- WNS gate scripts in-repo  
- Dedup / ownership map  

## Does not own

- Rust runtime / training / reward shapers  
- Host UART client / Q8.8 export tools (silicon-bridge)  
- Domain adapters (trading, mining, …)  
- Inventing weights (retrain/export from the vault or Hub; do not hand-author `.mem` hex)
- Parsing or lowering NIR. Spikenaut owns the canonical `NirGraph`; silicon-bridge may lower it into an `aer-route-v1` bundle. The committed identity route image is a local fallback and is **not** NIR-derived (`nir_derived: false`)

## Internal compile order

```text
lib_bridge + lib_core + lib_synapse → lib_soc
```

`lib_synapse` must compile before `lib_soc` because `spikenaut_soc_basys3_top` instantiates `AerRouteTable` ([scripts/build_soc.tcl](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/scripts/build_soc.tcl#L5-L8)).

## SoC data flow (`spikenaut_soc_basys3_top`)

Grounded in [`spikenaut-soc-sv/rtl/Basys3_Top.sv`](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/spikenaut-soc-sv/rtl/Basys3_Top.sv). Instance names are in brackets.

```mermaid
flowchart LR
    Host["Host (silicon-bridge)"] -->|"33-byte 0xAA frame / 5-byte 0xA5 write"| Bridge["SiliconBridge [u_bridge]<br/>UartRx + UartTx"]
    Bridge --> FSM["SocProtocolFsm [u_protocol_fsm]"]
    FSM -->|"stimuli_out: SoC picks lowest nonzero lane"| Route["AerRouteTable [u_aer_router]<br/>aer-route-v1, MAX_HOPS=4"]
    FSM -->|"0xA5 target 3"| Route
    Route -->|"routed_input_index"| LIF["LifNeuronArray [u_lif_array]<br/>N=16, step_en 1 ms"]
    Route -->|"routed pre column"| STDP["StdpWriteback [u_stdp]<br/>learn_en = SW14"]
    WRAM[("WeightRam [u_wram]")] --> LIF
    WRAM --> STDP
    STDP -->|"writes after tick_done"| WRAM
    FSM -->|"0xA5 target 0, held while busy"| WRAM
    FSM -->|"0xA5 targets 1, 2"| NPRAM[("NeuronParamRam<br/>[u_npram_threshold] [u_npram_leak]")]
    NPRAM --> LIF
    LIF -->|"spike_bitmap, tick_done"| OUT["OutputLayer [u_output_layer]"]
    OWRAM[("WeightRam [u_output_wram]<br/>INIT-only")] --> OUT
    LIF -->|"potentials + spikes"| FSM
    FSM -->|"36-byte response"| Bridge
    OUT -->|"class, SW15=1"| LED["SocStatusLeds [u_status_leds]"]
    Route -.->|"route_fault"| LED
    FSM -.->|"rx_abort"| LED
```

**WeightRam port arbitration:** the LIF PE sweep has priority, then the STDP column walk (`stdp_busy`), then a host `0xA5` weight write. Host writes are held (`wr_block`) while the PE, STDP, or route engine is busy, or while a route request is pending ([Basys3_Top.sv](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/spikenaut-soc-sv/rtl/Basys3_Top.sv#L310), [L407-L422](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/spikenaut-soc-sv/rtl/Basys3_Top.sv#L407-L422)).

**Route failure:** an invalid entry, reserved bits, or no terminal entry within 4 lookups resolves the frame as a **no-input tick**. Leak continues and exactly one normal 36-byte response is still sent. LD3 (`status_word[3]`) is the sticky `ingress_fault` = `rx_abort OR route_fault`. It clears on reset or the next accepted `0xAA` frame, and a fault in the same cycle wins over the clear ([docs/aer-routing-contract.md](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/docs/aer-routing-contract.md)).

## Related

- [Ecosystem](Ecosystem)
- [Bridge Library](Bridge-Library)
- [Synapse Link](Synapse-Link)
- [Core Library](Core-Library)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
