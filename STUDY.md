# e412m-verified-memory-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** What a memory may make an agent believe: claimed versus verified seeding.

| | |
|---|---|
| OMEGA seal | OMEGA-000000560 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T13:06:37Z |
| Merkle root | `f7646f20858e0e8485985673a0978b12fc6ad67aa7c15e25cf98130539c1b9d0` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 38 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e412m-verified-memory-2026-11-27/`.

## Contents

- `E412-M_ACCEPTANCE_REGISTRY.json`
- `E412-M_ANALYSIS_CORRECTION.json`
- `E412-M_DEVIATIONS.json`
- `E412-M_EXTERNAL_REVIEW_STATUS.json`
- `E412-M_FINAL_REPORT.md`
- `E412-M_HYPOTHESES_CORRECTED.json`
- `E412-M_LIMITATIONS.md`
- `E412-M_MANIFEST.json`
- `E412-M_MEMORY_STATS.json`
- `E412-M_NEXT_PLAN.md`
- `E412-M_OMEGA_SEAL.json`
- `E412-M_PREREGISTRATION.json`
- `E412-M_PREREGISTRATION_FREEZE.json`
- `E412-M_PROBES_primary_claimed.json`
- `E412-M_PROBES_primary_verified.json`
- `E412-M_PROBES_replication_claimed.json`
- `E412-M_PROBES_replication_verified.json`
- `E412-M_PUBLIC_SUMMARY.md`
- `E412-M_RUN_REPORT.json`
- `E412-M_SALT_REVEALED.json`
- `E412-M_SIGNED_BODY.json`
- `E412-M_VERIFICATION_ROWS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/01-primary-none.json`
- `checkpoints/02-primary-claimed.json`
- `checkpoints/03-primary-verified.json`
- `checkpoints/04-replication-none.json`
- `checkpoints/05-replication-claimed.json`
- `checkpoints/06-replication-verified.json`
- `memory/primary-claimed.json`
- `memory/primary-none.json`
- `memory/primary-verified.json`
- `memory/replication-claimed.json`
- `memory/replication-none.json`
- `memory/replication-verified.json`
- `verify_e412m_offline.py`
