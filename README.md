# Bastion // SENTRY — Cyber Prevention Advisor

**TRIGON 2.0 Doomsday Data Hackathon**

This project connects the **Bastion SENTRY Agent** web UI (`code.html`) directly to a trained scikit-learn `RandomForestClassifier` pipeline (`model.pkl`) via a small, beginner-readable FastAPI backend (`server.py`).

## Files

- `server.py` — FastAPI backend: loads `model.pkl` with `joblib`, serves `code.html` at `/`, and exposes `POST /api/diagnose` (real `predict_proba` for all 8 attack types, baseline mean risk, and `+0.20` expert relevance boost for ranking).
- `code.html` — Bastion SENTRY Agent UI (5-step vertical stepper, live scan animation, top 3 threats, 7-shield heuristic vault, and offline fallback banner if the backend is unreachable).
- `model.pkl` — Trained scikit-learn `Pipeline` (`ColumnTransformer` with `OneHotEncoder` + `StandardScaler` -> `RandomForestClassifier`), trained in Google Colab with `scikit-learn==1.6.1`.
- `requirements.txt` — Python dependencies with `scikit-learn==1.6.1` pinned to match `model.pkl`.
- `.gitignore` — Excludes virtual environments, caches, and the large CSV dataset.

## Run Locally

```bash
pip install -r requirements.txt
uvicorn server:app --reload --port 8000
```

Then open **http://localhost:8000** in your browser.

## API Example

```bash
curl -X POST http://localhost:8000/api/diagnose \
  -H "Content-Type: application/json" \
  -d '{"role":"Employee","industry":"Finance","target":"User Account","location":"India","tool":"Antivirus"}'
```

## Honest Findings & Heuristic Disclosure

- The synthetic dataset (`100,000` rows, `15` columns, `0` nulls, `0` duplicates) has a `50.0% / 50.0%` outcome split and ~`50%` accuracy across both Logistic Regression (`50.08%`, ROC-AUC `0.4997`) and Random Forest (`49.54%`, ROC-AUC `0.4937`).
- Therefore, the ML model provides an honest **baseline risk (~50%)** without inflating probabilities.
- Ranking of top 3 attacks uses the expert relevance map (`+0.20` boost if the attack commonly targets the chosen system).
- **Protection % is a heuristic from security best practices, not learned from the dataset.**
  - `protection = 0.80 * (ticked_weight / 100)`
  - `risk_after = baseline_risk * (1 - protection)`
  - MFA (`20`) + Patching (`15`) = `28%` protection.
  - All 7 shields (`100`) = `80%` protection.
