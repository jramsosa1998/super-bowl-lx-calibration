# Probabilistic Forecast Evaluation Under Market Pressure
## Case Study: Super Bowl LX

📘 **Open Notebook:**  
[Super_Bowl_LX_Probabilistic_Forecast_Evaluation.ipynb](./Super_Bowl_LX_Probabilistic_Forecast_Evaluation.ipynb)

---

## Overview

This project evaluates a probabilistic forecasting framework under high-variance, high-stakes conditions (Super Bowl LX). The objective is to assess whether independently estimated probabilities can generate meaningful edge relative to market-implied expectations.

All probabilities were finalized prior to kickoff using the final pregame market snapshot to prevent hindsight bias and preserve evaluation integrity.

This evaluation tests whether structured probabilistic reasoning can maintain directional calibration under extreme variance conditions.

The framework emphasizes:

- Quantifying edge in percentage points (Model Estimate − Market Implied Probability)
- Separating structural predictive signal from variance-driven outcomes
- Evaluating directional calibration under uncertainty
- Identifying model bias and refinement opportunities

This project is structured as a calibration case study rather than a production predictive model.

---

## Methodology

The evaluation follows a structured forecasting and calibration process:

1. Record baseline and final pregame market snapshot.
2. Estimate independent probabilities using role concentration, matchup dynamics, pressure exposure, and projected game script.
3. Compute edge (pp):

   **Edge (pp) = Estimated Probability − Market Implied Probability**

   Market implied probabilities were approximated using standard sportsbook pricing conventions for evaluation consistency.

4. Encode outcomes as binary (HIT = 1, MISS = 0).
5. Classify results as structural vs variance-driven.

Calibration diagnostics include:

- Overall hit rate
- Tier-level performance
- Edge distribution analysis
- Correlation between edge magnitude and realized outcomes

---

## Key Findings

- Total forecasts evaluated: **10**
- Overall hit rate: **60% (6/10)**
- Moderate positive directional calibration: **Edge_pp vs Hit correlation ≈ 0.35**
- Strongest structural signal observed in pressure-correlated quarterback volatility and role-based usage concentration
- Lower stability observed in volatility-heavy scoring markets

Results are interpreted directionally due to small sample size (n = 10) and event-specific variance.

---

## Limitations

- Small sample size limits statistical power
- Single high-variance event
- Market implied probabilities are approximated rather than derived from exact sportsbook pricing
- Structural vs variance classification includes qualitative judgment
- Correlation is directionally informative but not statistically definitive

This analysis should be interpreted as a calibration case study rather than a definitive predictive model.

---

## Future Work

- Expand evaluation across multiple games and seasons to improve calibration stability
- Formalize pressure, coverage, and role concentration inputs into structured probability estimation
- Derive market implied probabilities directly from sportsbook odds using standardized conversion methods
- Assess long-term edge consistency across larger datasets

---

## Repository Contents

- `Super_Bowl_LX_Probabilistic_Forecast_Evaluation.ipynb`
- `super_bowl_lx_results_summary.csv`
- `super_bowl_lx_market_detail.csv`
- `README.md`

---

## Skills Demonstrated

- Probabilistic modeling and edge quantification
- Forecast calibration analysis
- Signal vs variance separation
- Bias awareness and controlled methodology
- Structured analytical reporting
