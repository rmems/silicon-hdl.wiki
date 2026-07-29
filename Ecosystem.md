# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Relation |
|---------|----------|
| **silicon-hdl** (this) | FPGA RTL / bitstream |
| **[silicon-bridge](https://github.com/Limen-Neural/silicon-bridge)** | Host Q8.8 export, UART client, WNS parse |
| **neuromod** | Software neuron models |
| **axon-encoder** | Continuous → spikes |
| **synaptic-mesh** | Topology / delays (SW) |
| **myelin-accelerator** | CUDA kernels (different tier) |

Interface contract: [docs/interface-alignment.md](https://github.com/Limen-Neural/silicon-hdl/blob/main/docs/interface-alignment.md).

## Related

- [Architecture](Architecture)
- [Bridge Library](Bridge-Library)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `363bd74` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

