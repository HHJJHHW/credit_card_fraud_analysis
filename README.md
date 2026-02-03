# Credit Card Fraud Detection with Risk-Oriented Modeling

## Project Overview

This project reframes credit card fraud detection from a traditional classification task into a **risk prioritization and loss minimization problem**.

Instead of optimizing accuracy, the goal is to:
> **Identify and prioritize transactions that are most likely to cause financial loss under limited review capacity.**

The project combines probabilistic modeling with an **Expected Loss framework** to support real-world fraud decision-making.

---

## Dataset

- **Source**: European credit card transactions (September 2013)
- **Size**: 284,807 transactions
- **Fraud rate**: 0.17% (492 frauds)
- **Features**:
  - `V1–V28`: anonymized PCA components
  - `Time`: seconds since first transaction
  - `Amount`: transaction amount
- **Target**: `Class` (1 = fraud, 0 = non-fraud)

The extreme class imbalance makes ranking-based evaluation essential.

---

## Problem Framing

Rather than asking *“Is this transaction fraudulent?”*, the project asks:

> **“Which transactions should be reviewed first to maximize prevented fraud loss?”**

This leads to:
- Ranking-based evaluation
- Capacity-aware metrics
- Loss-driven decision analysis

---

## Modeling Approach

### Models Evaluated

| Model | Role |
|-----|-----|
| Logistic Regression | Interpretable baseline |
| Random Forest | Non-linear baseline |
| XGBoost | Boosting benchmark |
| **LightGBM** | **Primary risk model** |

LightGBM is selected as the final model due to superior performance in the highest-risk segment.

---

## Evaluation Metrics

Given the extreme imbalance, accuracy is not meaningful.  
We use metrics aligned with fraud operations:

- **AUPRC** – Overall ranking quality for rare events
- **Precision@1% / Precision@5%** – Fraud concentration under limited review capacity

### Model Performance Summary

| Model | AUPRC | Precision@1% | Precision@5% |
|-----|------|--------------|--------------|
| Logistic Regression | 0.709 | 0.144 | 0.030 |
| XGBoost | 0.832 | 0.149 | 0.031 |
| **LightGBM** | **0.831** | **0.150** | **0.031** |

LightGBM achieves the highest Precision@1%, making it the most effective model when review capacity is highly constrained.

---

## Feature Insights

Feature importance analysis (gain-based) shows that fraud risk is dominated by a small number of latent PCA components:

- **V10, V14**: primary drivers of fraud risk
- **V16, V12, Time**: secondary refinement features
- Amount-based ranking contributes to prioritization without overwhelming probability signals

These findings are consistent across EDA, logistic coefficients, and tree-based models.

---

## Expected Loss Framework (Core Contribution)

To translate predictions into business value, we define:

\[
\textbf{Expected Loss} = P(\text{fraud}) \times \text{Transaction Amount}
\]

This combines:
- **Risk likelihood** (model probability)
- **Risk severity** (financial exposure)

Transactions are ranked by Expected Loss rather than probability alone.

---

## Expected Loss Capture Curve

The Expected Loss Capture Curve shows:
- Percentage of transactions reviewed (x-axis)
- Percentage of total fraud loss prevented (y-axis)

Key insights:
- A small fraction of top-ranked transactions captures a disproportionate share of total fraud loss
- Ranking by Expected Loss outperforms probability-only ranking
- The framework directly supports capacity planning and risk strategy design

---

## End-to-End Risk Story

1. Train probabilistic fraud models
2. Evaluate ranking quality under capacity constraints
3. Integrate transaction amount via Expected Loss
4. Quantify prevented fraud loss using capture curves
5. Translate model outputs into actionable risk strategies

This approach aligns machine learning with real-world fraud operations.

---

## Limitations & Extensions

**Limitations**
- Transaction amount used as a proxy for actual loss
- No account-level aggregation due to anonymization
- Probability calibration not explicitly addressed

**Potential Extensions**
- Incorporate review and false-positive costs (Net Value analysis)
- Compare probability-only vs Expected Loss strategies
- Apply probability calibration (Platt / Isotonic)
- Extend to account-level risk aggregation if identifiers are available

---

## Key Takeaway

> **Effective fraud detection is not about predicting labels, but about prioritizing risk to minimize financial loss under real operational constraints.**

This project demonstrates how machine learning outputs can be transformed into practical, value-driven risk decisions.
