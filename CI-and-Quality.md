# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Workflow | Role |
|----------|------|
| `sim.yml` | Free-runner Verilator: core unit TBs, bridge unit TBs, SoC TBs, golden drift gates (`--check`) — on push to `main` and PRs |
| `dedup-guardian.yml` | Module uniqueness |
| `vivado-ci.yml` | **Self-hosted** Vivado (synth/sim/artifacts); runs on **push to `main`**, label-gated PRs, workflow dispatch — never a free-runner required check |
| `coverage.yml` | pytest-cov for the Deduplication Guardian |
| `project-hardware.yml` | Sync open/closed issues to the org Hardware project board |

**Branch protection does not guard Vivado CI:** re-measured 2026-09-14 (#87/#101) — `main` is `protected: false` with no rulesets, so a direct push still runs repo scripts on the Vivado workstation with no review gate. Recommended follow-ups are listed in `AGENTS.md`, not claimed as enabled.

No Qodana (membership expired/removed), no DeepSource analyzers, and no Docker path in this repo's workflows — Vivado CI runs on a self-hosted runner with a local Vivado install (closed issue #12); the earlier Docker-image proposal (issue #13) was closed in favor of that approach — this page claims only what `.github/workflows/` shows.

Local: `scripts/quality.sh` (free-stack entrypoint; `--vivado` optional), pytest (`tests/`: dedup guardian, golden frame/LIF vectors), `scripts/check_wns.py` timing gate, golden `--check` drift gates, and the phased plan tracked in `docs/quality-stack-status.md` (Phase A/B done, Phase C manual smoke done).

## Related

- [Build and Simulation](Build-and-Simulation)
- [Deduplication Guardian](Deduplication-Guardian)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
