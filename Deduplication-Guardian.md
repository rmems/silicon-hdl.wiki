# Deduplication Guardian

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Enforcement:** `.github/workflows/dedup-guardian.yml` + `scripts/dedup_guardian.py`

Ensures each SNN/bridge module appears **exactly once** as a `module` definition (no copies in SoC or demos).

```bash
python scripts/dedup_guardian.py
pytest tests/test_dedup_guardian.py
```

Manual greps (same idea) are listed in the README.

## Related

- [Repository Layout](Repository-Layout)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `363bd74` (main)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wiki/Limen-Neural/silicon-hdl?page=page-home)*

