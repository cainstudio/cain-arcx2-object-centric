# ARCX-2 — object-centric ARC capability

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `arcx2-object-centric-2026-12-02`.

- OMEGA seal: **OMEGA-000001659** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_arcx2_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
