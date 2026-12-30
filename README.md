# Predict the Cup

A single-file HTML/CSS/JS 2026 World Cup prediction game built for the **Frontend Engineering with Prediction Game** project on ProoV.

**Live demo:** `https://kashishpatnaik.github.io/predict_the_cup/predictor.html` *(available once GitHub Pages is enabled)*

## Features

- **2026 Round-of-32 Slate:** Six fixtures rendered dynamically with score inputs and scored against a frozen results set so a full round can be played anytime.
- **5 / 2 / 0 Scoring Engine:** Awards `5` points for an exact scoreline, `2` points for the correct outcome (home win, away win, or draw), and `0` points otherwise.
- **Poisson House Bot:** Computes per-team `{ attack, defense }` averages from a CC0 historical international results sample, calculates expected goals ($\lambda$) from both teams' ratings against the league average (`1.35`), and sums a `0–8` Poisson probability grid to display win odds alongside the predicted scoreline.
- **Persistent Leaderboard:** Ranks `You`, `House bot`, and a friend using `localStorage` (`proov_predict_v1`) so scores survive page reloads.
- **Backend-Free Friend Challenges:** Encodes the challenger's name and score in the URL hash (`#c=...`) so anyone opening the link plays directly against that score.

## Running Locally

No build step or dependencies required—open `predictor.html` directly in any browser.

## Attribution & Disclaimer

- Independent learning project built with ProoV. Not affiliated with or endorsed by FIFA, SAP, or the DFB.
- Fixtures snapshot: `openfootball/worldcup.json` (CC0).
- Historical results sample: `martj42` international results (CC0).
- The Poisson model uses goals only (no home advantage, form, or injuries) and is strictly for demonstration.