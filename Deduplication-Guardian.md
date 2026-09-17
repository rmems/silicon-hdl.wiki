# Deduplication Guardian

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Enforcement:** `.github/workflows/dedup-guardian.yml` + `scripts/dedup_guardian.py`

Ensures each SNN/bridge module appears **exactly once** as a `module` definition (no copies in SoC or demos).

```bash
python scripts/dedup_guardian.py
pytest tests/test_dedup_guardian.py
```

Registered canonical modules are discovered from `Canonical source:` headers in the protected `.sv` files — the guardian builds the registry at run time and enforces exactly one `module` definition for each. The module-ownership map (lib_core, lib_bridge, lib_soc, lib_synapse — see [Repository Layout](Repository-Layout)) must stay consistent with those headers: SoC and demo tops **instantiate** canonical modules; they never redefine them.

Manual greps (same idea) are listed in the README.

## Related

- [Repository Layout](Repository-Layout)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `d45163f` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*
