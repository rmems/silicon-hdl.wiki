# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Relation |
|---------|----------|
| **silicon-hdl** (this) | FPGA RTL / bitstream |
| **[silicon-bridge](https://github.com/rmems/silicon-bridge)** | Host Q8.8 export, UART client, WNS parse |
| **neuromod** | Software neuron models |
| **axon-encoder** | Continuous → spikes |
| **synaptic-wiring** | Topology / delays (SW; renamed from synaptic-mesh) |
| **myelin-accelerator** | CUDA kernels (different tier) |

Interface contract: [docs/interface-alignment.md](https://github.com/rmems/silicon-hdl/blob/main/docs/interface-alignment.md).

> Post-transfer hygiene (#75): this repo is `rmems/silicon-hdl` (back from Limen-Neural); host encoder lives at `rmems/silicon-bridge`.

## Related

- [Architecture](Architecture)
- [Bridge Library](Bridge-Library)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
