# ksr11t-composition-aware-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001608 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:52:06Z |
| Merkle root | `8143d1f0cf1d69430914fd54eeac2a8c54e64e2d348bad609eb2aa70138d0da1` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr11t-composition-aware-2026-12-01/`.

## Contents

- `KSR11S_FREEZE.json`
- `KSR11S_PREREGISTRATION.json`
- `KSR11S_REPORT.json`
- `KSR11S_REPORT.md`
- `KSR11S_ROWS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr11s_offline.py`
