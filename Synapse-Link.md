# Synapse Link (lib_synapse)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Since #104, `lib_synapse` has two modules. **`AerRouteTable`** is the canonical bounded route table that the main SoC uses. **`SynapseRouter`** stays an identity-only standalone demo.

## `AerRouteTable` (new, #104, issue #71 / RM-259)

**Path:** [`synapse-link-hdl/src/AerRouteTable.sv`](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/synapse-link-hdl/src/AerRouteTable.sv) · **Contract:** [docs/aer-routing-contract.md](https://github.com/rmems/silicon-hdl/blob/ecd2f3a/docs/aer-routing-contract.md)

A bounded single-event lookup engine for the `aer-route-v1` table format. Parameters: `ADDR_WIDTH=4` (allowed range 1–14), `ENTRY_COUNT=16`, `MAX_HOPS=4`, `INIT_FILE=""`. Ports: ready/valid `in_*` source address, `out_valid` / `out_addr`, `busy`, `route_fault`, and a `cfg_we` / `cfg_addr` / `cfg_data` write port.

**Entry ABI (16 bits):**

| Bits | Field | Meaning |
|------|-------|---------|
| 15 | valid | 0 drops the event and pulses `route_fault` |
| 14 | terminal | 1 delivers `next_addr`; 0 does another lookup |
| 13:4 | reserved | Must be zero, otherwise the write or lookup fails closed |
| 3:0 | next_addr | Address delivered, or used for the next lookup |

Identity entry *i* is `0xC000 | i`. Reset clears the lookup FSM but not route memory. The table starts as identity, `INIT_FILE` overrides it at configuration time, and accepted runtime writes persist until the FPGA is reconfigured.

**Handshake:** one event in flight, one fabric cycle per lookup. `in_ready` is low while busy or while a config write owns the idle cycle. A terminal entry gives exactly one `out_valid` pulse. An invalid entry, reserved bits, or no terminal entry within `MAX_HOPS` lookups gives exactly one `route_fault` pulse and no output. A config write during an active lookup is rejected with `route_fault` and does not touch the table.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Lookup: in_valid && in_ready
    Idle --> Idle: cfg_we (valid addr, reserved bits clear) writes entry
    Lookup --> Deliver: entry valid && terminal
    Lookup --> Lookup: entry valid && !terminal && hops < MAX_HOPS
    Lookup --> Fault: invalid / reserved bits set / hop limit reached
    Lookup --> Lookup: cfg_we rejected (route_fault, table unchanged)
    Deliver --> Idle: one out_valid pulse
    Fault --> Idle: one route_fault pulse
```

### Route images (`synapse-link-hdl/mem/`)

| File | Use |
|------|-----|
| `aer_routes_identity_n16.mem` + `.json` | Default `ROUTE_INIT_FILE` for the SoC. Metadata records `nir_derived: false`: this is a repo-local fallback, not output from `nir-rs` or Spikenaut |
| `aer_routes_test_multihop_n16.mem` | Non-identity fixture `sim_core.tcl` passes to `tb_AerRouteTable` (synthetic 0 → 1 → 2 style routes) |

Regenerate only with `python3 scripts/gen_aer_route_vectors.py`. `--check` is a drift gate in `scripts/quality.sh`, `sim.yml`, and `tests/test_aer_route_vectors.py`.

### SoC integration

* After `SocProtocolFsm` commits a frame, the SoC submits the **lowest nonzero input lane** to the table. An all-zero frame is a no-input tick with no lookup. Accumulating several active lanes is out of scope.
* The routed address selects both the `LifNeuronArray` weight column and the `StdpWriteback` pre column. If a tick arrives before routing finishes, the request waits (it is never partly consumed). Completions from an older, superseded lookup are ignored.
* `0xA5` **target 3** writes a route entry (low 4 address bits). An address above 15 or an entry with reserved bits is rejected and raises `route_fault`. Targets above 3 are invalid.
* `route_fault` feeds the sticky `ingress_fault` on LD3 (see [Architecture](Architecture)).

**Status:** README marks AER routing **partial**. RM-259 is not closed until a Basys 3 runs an identity bundle exported from Spikenaut's `NirGraph` through silicon-bridge, a real 36-byte response matches the golden expectation, and a synthetic multi-hop route changes the computation as predicted.

## `SynapseRouter` (standalone demo)

**Path:** `synapse-link-hdl/src/SynapseRouter.sv`

Address-event representation (AER) router: parameterized `NEURON_ADDR_WIDTH` (default 8). Address-only (no data payload width). A registered pass-through of `src_addr`/`src_valid` → `dst_addr`/`dst_valid`. It is used only by `synapse_demo_basys3_top`. The main SoC uses `AerRouteTable` instead.

## Demo

See [SoC and Demos](SoC-and-Demos) for `synapse_demo_basys3_top`.

## Related

- [Architecture](Architecture)


---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for AER multi-hop routing (#104) and STDP writeback (#103); earlier refresh by KAI*
*Package tip reference: `ecd2f3a` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

