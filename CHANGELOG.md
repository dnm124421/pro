# CHANGELOG

All changes below were **ADDED** on top of the original Bastion SENTRY Agent UI (`code.html`) and FastAPI backend (`server.py`). Nothing from the original design, colors, fonts, layout, HUD corner brackets, vertical stepper, gauge, shields, or existing animations was removed.

## Added — Part 1: Full 10-Feature Input Steps (Steps 06–10)
- **Step 06 / 10 — Mitigation Method** (`mitigation`): uses the exact unique values from `cybersecurity_large_synthesized_data.csv` and `model.pkl`'s `OneHotEncoder` (`Block IP`, `Containment`, `Patch`, `Quarantine`, `Reset Credentials`), default `Patch`.
- **Step 07 / 10 — Attack Severity** (`severity`): 1–10 Bastion-styled slider + quick segmented buttons, default `5`.
- **Step 08 / 10 — Attack Duration** (`duration`): 1–300 min slider (exact dataset min/max), default `150`.
- **Step 09 / 10 — Response Time** (`response`): 1–180 min slider (exact dataset min/max), default `90`.
- **Step 10 / 10 — Attack Focus** (`attackFocus`): optional selector for `All 8 attacks (recommended)` or any single attack type.
- **Optional UX & Honest Disclosure**: Steps 06–10 are clearly labeled `ADVANCED (OPTIONAL)` with the note: *"Advanced fields use dataset defaults if skipped. The dataset is synthetic, so these fields barely move the baseline risk."* The primary **Run Diagnosis** button stays enabled as soon as Steps 01–05 are completed. A second **Run Full 10-Step Diagnosis** button was added at the end of Step 10.
- **Live Telemetry Sync**: HUD step counter updated to `STEP 01 / 10`–`STEP 10 / 10`, progress bar scales to 10 steps, and `#hero-profile-pills` displays the selected advanced parameters.
- **Backend (`server.py`)**: Added numeric range validation (`severity` 1–10, `duration` 1–300, `response` 1–180) and `attackFocus` ranking (pins the selected attack first while still returning all 8 real model probabilities).

## Added — Part 2: Enhancement-Layer Scroll Animations
- Added CSS + vanilla `IntersectionObserver` reveal system gated under `.js-anim-ready` so content remains visible if JavaScript fails and honors `prefers-reduced-motion: reduce`.
- Animates only `transform`, `opacity`, `clip-path`, and `filter` using `cubic-bezier(0.22, 1, 0.36, 1)` (`200ms–1100ms`), trigger-once:
  - Headline clip-path line reveals (`.rv-clip`)
  - Section/card fade + translateY reveals (`.rv-up`)
  - Staggered option chips and shield cards (`.rv-chip`, `65–75ms` stagger)
  - Inline SVG stroke draw-in (`.rv-svg`)
  - Gauge number count-up animation when `#hero-summary-card` enters view
  - Existing parallax, scan sequence, shield locking, confetti, 80% success state, run history, and `/api/diagnose` wiring preserved untouched.
