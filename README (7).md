
# Bumblebeat — Heart-Sound Stability (v2.3.3)

Adds **smart consensus** and **placement coaching** so good self-takes are not pulled down by off-spot ones:

- **Min-cycles QC**: rejects takes with too few clean cycles.
- **Placement-mismatch detection**: high `spec_delta` with small `rr_delta` & `murmur_delta` → likely different spot/pressure.
- **Smart consensus (3×)**:
  - If ≥2 takes are **clean**, use their **median**.
  - If only 1 clean and others are placement-mismatch → **prompt re-record** rather than reporting a low score.
  - Else fall back to median-of-3 with **low-confidence** note.
- **Per-take table** shows class (clean / placement_mismatch / noisy_or_anomalous), cycles count, and deltas with a short **coach** hint.

Everything else from v2.3.x remains: full whitening (PCA/Mahalanobis), spectral whitening, murmur delta, gates, and optional per-user calibration.

## Run locally
```bash
pip install -r requirements.txt
streamlit run bumblebeat_streamlit_app_v2_3_3.py
```
