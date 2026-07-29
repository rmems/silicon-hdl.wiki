# SoC and Demos

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `spikenaut_soc_basys3_top` (lib_soc)

**File:** `spikenaut-soc-sv/rtl/Basys3_Top.sv`

Thin Basys 3 wrapper that **instantiates** core + bridge (does not redefine them).

| Feature | Detail |
|---------|--------|
| Clock / UART / LEDs | 100 MHz, UART pins, 16 LEDs |
| Weight RAM | `merged_v2_weights.mem`, `WEIGHT_ADDR_W=8` (256) |
| Threshold / leak NPRAM | `merged_v2_thresholds.mem`, `merged_v2_decay.mem` |
| Overrides | `WEIGHT_INIT_FILE` / `THRESH_INIT_FILE` / `LEAK_INIT_FILE` parameters; `build_soc.tcl` may pass absolute paths |

## `synapse_demo_basys3_top` (lib_synapse)

**File:** `synapse-link-hdl/examples/basys3/Basys3_Top.sv`  
Demo top around `SynapseRouter` (unique module name to avoid collision with SoC top).

## Related

- [Memory Init](Memory-Init)
- [Build and Simulation](Build-and-Simulation)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `363bd74` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

