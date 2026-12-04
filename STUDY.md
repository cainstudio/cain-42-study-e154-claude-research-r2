# e154-claude-research-r2-2026-11-23

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000087 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:15:43Z |
| Merkle root | `adb1d3f9a6a1bd1051d7dd2f36575b8be205865426f37e58d8555cb5e7826887` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PASS** |
| Files | 27 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e154-claude-research-r2-2026-11-23/`.

## Contents

- `E154_ANTHROPIC_USAGE.json`
- `E154_API_REQUEST_LEDGER.jsonl`
- `E154_EVIDENCE_AUDIT.json`
- `E154_FORECASTS.json`
- `E154_GATE_RESULTS.json`
- `E154_HYPOTHESES.json`
- `E154_RESEARCH_DIRECTIONS.json`
- `E154_REVIEW.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REVIEWER_KIT.md`
- `baseline/ANTHROPIC_INTEGRATION_AUDIT.json`
- `baseline/CAPABILITY_BASELINE.json`
- `baseline/E150_AUDIT.json`
- `baseline/E151_AUDIT.json`
- `baseline/E152_AUDIT.json`
- `baseline/E153_AUDIT.json`
- `baseline/E154_BLOCKERS.json`
- `baseline/PREVIOUS_FAILURES.json`
- `baseline/PUBLIC_SURFACE_AUDIT.json`
- `baseline/SOURCE_LINEAGE.json`
- `director_probe.json`
- `e154-snapshot.json`
- `literature/LITERATURE_INDEX.json`
- `literature/SOURCE_VERIFICATION.json`
- `literature/search_runs.json`
- `verify_e154_offline.py`
