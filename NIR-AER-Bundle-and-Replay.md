# NIR/AER bundle and replay

Spikenaut owns the NIR graph and model provenance. silicon-bridge lowers the supported graph and emits memory images. The Basys 3 SoC consumes those images. The supported profile has 16 input lanes, 16 hidden neurons, and a three-class readout.

Before selecting images, verify `parameters.json` identifies profile `silicon-hdl-v3-aer-route-v1`, its compatibility contract and reference revision, and the per-file SHA-256 digests. Use `metadata.aer_routing.route_source` to distinguish canonical input order from an explicit hardware route plan. The route table has sixteen 16-bit entries and a four-lookup budget. Configure the SoC readout with the neuron-major image.

The Verilator route-table replay loads the bridge-produced fixture via `INIT_FILE` and checks all 16 lanes. The explicit fixture differs from identity at every lane, making truncated loads visible. The replay establishes routing behavior in simulation. Neuron dynamics require a separate comparison because the exporter lowers a retention multiplier and the RTL applies a fixed leak decrement. A board result requires evidence from the programmed bitstream and observed UART trace.

[Profile, image mapping, and reproduction](https://github.com/rmems/silicon-hdl/blob/ed52af644103822833bca4e16847dde2c5c21a8c/docs/nir-aer-bundle.md) | [Routing ABI](https://github.com/rmems/silicon-hdl/blob/ed52af644103822833bca4e16847dde2c5c21a8c/docs/aer-routing-contract.md) | [Verilator testbench](https://github.com/rmems/silicon-hdl/blob/ed52af644103822833bca4e16847dde2c5c21a8c/synapse-link-hdl/tb/tb_AerRouteTable.sv) | [Replay fixture](https://github.com/rmems/silicon-hdl/blob/ed52af644103822833bca4e16847dde2c5c21a8c/testdata/bridge_aer/aer_routes.mem)
