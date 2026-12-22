# Predicting Employee Attrition — Kaggle Playground S6E12

Eleven documented experiments on the Kaggle Playground Series S6E12 competition, run by Paulo Gomes Tavares Neto with AI assistance. Every version was tested with a hypothesis, measured with out-of-fold ROC AUC, and kept in a single versioned notebook.

## Result

- **Best public score:** 0.83718 (v3 ensemble)
- **Leaderboard position:** 1634 (2026-12-21)
- **Metric:** ROC AUC

## Approach

| Version | Idea | OOF | Public |
|---|---|---|---|
| v1 | LightGBM baseline, 5-fold | 0.83539 | 0.83705 |
| v2 | Feature engineering (16 features) | below v1 | — |
| v3 | Ensemble LightGBM + XGBoost + CatBoost | 0.83597 | **0.83718** |
| v4 | Multi-seed rank average | 0.83601 | 0.83717 |
| v5 | Target encoding | 0.83325 | — |
| v6 | Hyperparameter tuning | 0.83598 | — |
| v7 | Stacking + MLP embeddings | 0.83574 | — |
| v8 | Integer-step features + original-dataset prior | below v1 | — |
| v9 | Adversarial validation + blend | no shift (AUC 0.50062) | — |
| v10 | Pseudo-labeling + full-data training | — | 0.83710 |
| v11 | Bagging, 5 seeds | in progress | — |

## Files

- `employee-attrition.ipynb` — full notebook, v1 to v11, versioned cells
- `EXPERIMENTS.md` — pros and cons of each attempt (pt-BR)

## Lesson

Ten different approaches converged to the same ceiling (~0.836 OOF). The limit appears to be in the synthetic data generation, not in the models. Honest process, documented numbers, no shortcuts.
