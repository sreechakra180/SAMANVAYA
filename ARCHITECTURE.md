# Architecture: SAMANVAYA: Community Scam Intelligence

## Overview

A FastAPI service normalises identifiers, scores them from community reports, and stores reporter IDs and networks only as HMAC-SHA256 fingerprints. The React client is served from the same process. A signed licence file gates every API route.

## Diagram

```mermaid
flowchart LR
  n0["React client<br/><small>Lookup, scanner, map, report</small>"]
  n1["FastAPI gateway<br/><small>Licence gate, rate limit</small>"]
  n2["Normaliser<br/><small>Phone, UPI, URL, sender</small>"]
  n3["Trust engine<br/><small>Beta-binomial score</small>"]
  n4["Text classifier<br/><small>scikit-learn model</small>"]
  n5["Alert engine<br/><small>Spike and new-type rules</small>"]
  n6["SQLite<br/><small>Indicators, reports, disputes</small>"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n1 --> n4
  n3 --> n6
  n5 --> n6
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| API entry point | `app/main.py` | App factory, licence middleware, static frontend |
| Routes | `app/routes/` | Lookup, reports, map, alerts, disputes, model |
| Services | `app/services/` | Normalisation, trust scoring, alert rules |
| Licence gate | `app/middleware/licence_gate.py` | Verifies the Ed25519-signed licence and its expiry |
| Classifier artefacts | `app/ml_artifacts/` | Trained text model and metadata |
| Frontend | `app/frontend/` | React and Tailwind client |
| Tests | `tests/` | API, privacy, trust and model tests |

## Data flow

1. The user submits an identifier or message
2. The gateway checks the licence and rate limit, then canonicalises the value
3. The cleaned value is matched to stored reports
4. Reports from one source are clustered so they count once, then a Beta-binomial score is computed
5. The client shows the verdict with its evidence and any regional alerts

## Key design decisions

- Deterministic scoring instead of an LLM verdict: every score can be explained and tested
- HMAC fingerprints for reporters and networks: the raw IDs are not stored. Reported identifiers are stored in plain form (`indicators.canonical`)
- Two thresholds with hysteresis: verdicts do not flicker around a boundary

## Limitations and current status

**Status:** Completed - live tested locally with a temporary demo licence

- The bundled demo licence.json expired on 30 Nov 2026: renew it with scripts/make_licence.py
- Reports shown are seeded demo data, not live crime data
- The classifier's perfect test score comes from a small, partly synthetic sample; do not read it as real-world accuracy
