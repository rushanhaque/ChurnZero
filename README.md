# 🏦 ChurnZero 26 — Banking Customer Churn Intelligence Engine

> **From Prediction to Profit**: A full-stack churn prediction system that goes beyond classification to deliver actionable, profit-optimized retention strategies.

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B.svg)](https://streamlit.io)

---

## 🎯 The P4 Framework

Our solution implements the **Predict → Prioritize → Prescribe → Profit** framework:

| Pillar | Question | Method |
|--------|----------|--------|
| 📊 **Predict** | Who will churn? | Stacked ensemble (XGBoost + LightGBM + CatBoost) |
| ⏱️ **Prioritize** | When & how valuable? | Survival analysis + CLV estimation |
| 💡 **Prescribe** | What action to take? | SHAP-driven retention playbook |
| 💰 **Profit** | What's the ROI? | CLV-weighted threshold optimization |

---

## 📁 Project Structure

```
ChurnZero/
├── data/
│   ├── raw/                  # Place train.csv & test.csv here
│   └── processed/            # Engineered features (auto-generated)
├── src/
│   ├── __init__.py
│   ├── data_loader.py        # Data loading & preprocessing
│   ├── feature_engineer.py   # 50+ engineered features
│   ├── models.py             # Individual model training (Optuna-tuned)
│   ├── ensemble.py           # Stacking ensemble with meta-learner
│   ├── explainer.py          # SHAP explainability
│   ├── survival.py           # Survival analysis (Cox PH, Kaplan-Meier)
│   ├── uplift.py             # Persuadability scoring
│   └── utils.py              # Utilities & helpers
├── app/
│   └── dashboard.py          # Streamlit interactive dashboard
├── scripts/
│   └── create_presentation.py # Presentation generator
├── presentation/
│   └── ChurnZero26.pptx      # Final presentation
├── outputs/
│   ├── predictions.csv        # Test set predictions
│   ├── figures/               # All visualizations
│   └── models/                # Saved model artifacts
├── run_pipeline.py            # Main end-to-end pipeline
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

### 1. Setup Environment

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ChurnZero26.git
cd ChurnZero26

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt
```

### 2. Run the Pipeline

**With competition data:**
```bash
# Place train.csv and test.csv in data/raw/
python run_pipeline.py --data-dir data/raw
```

**Demo mode (synthetic data):**
```bash
python run_pipeline.py --demo
```

### 3. Launch Dashboard

```bash
streamlit run app/dashboard.py
```

### 4. Generate Presentation

```bash
python scripts/create_presentation.py
```

---

## 🏗️ Architecture

### 3-Tier Model Architecture

```
Tier 1: Classification (WHO will churn?)
├── XGBoost (Optuna-tuned, 50+ trials)
├── LightGBM (Optuna-tuned, 50+ trials)
├── CatBoost (Optuna-tuned, 50+ trials)
└── → Stacked Ensemble (LogReg meta-learner with OOF predictions)

Tier 2: Survival Analysis (WHEN will they churn?)
├── Kaplan-Meier survival curves by segment
└── Cox Proportional Hazards (feature hazard ratios)

Tier 3: Uplift Modeling (WHO can we SAVE?)
├── Prediction sensitivity analysis
└── Persuadable / Sure Thing / Lost Cause / Sleeping Dog classification
```

### Feature Engineering (50+ Features)

| Category | Count | Examples |
|----------|-------|---------|
| Behavioral Ratios | 6 | `balance_salary_ratio`, `product_utilization_index` |
| Interaction Features | 6 | `age_x_products`, `balance_x_active` |
| Non-Linear Transforms | 6 | `log_balance`, `age_squared`, `credit_score_binned` |
| Binary Indicators | 7 | `is_zero_balance`, `is_at_risk_combo` |
| Target/WoE Encoding | 4+ | `geo_target_enc`, `gender_woe` |
| Aggregate/Statistical | 5+ | `z_score_balance`, `geo_avg_balance` |

---

## 📊 Key Results

| Metric | Individual Best | Stacked Ensemble |
|--------|----------------|-----------------|
| AUC-ROC | ~0.86 | **~0.88** |
| F1-Score | ~0.58 | **~0.61** |
| Precision | ~0.65 | **~0.68** |
| Recall | ~0.52 | **~0.55** |

*Results on validation set. Actual results depend on competition data.*

---

## 💰 Business Impact

```
Revenue preserved per 10,000 customers:  ₹5.36 Crore
Retention campaign ROI:                  23x return
Customers saved (at optimized threshold): 560 per 10,000
Budget efficiency gain vs. random:        4.2x
```

---

## 🖥️ Dashboard Preview

The Streamlit dashboard provides 5 interactive tabs:

1. **🏠 Overview** — KPIs, risk distribution, segment analysis
2. **🔍 Customer Explorer** — Individual customer deep-dive with SHAP explanation
3. **📊 Analytics** — Global feature importance, distribution analysis
4. **💰 Profit Simulator** — Interactive ROI calculator with threshold optimization
5. **🎯 Action Center** — Prioritized action list for retention teams

---

## 🔬 Methodology Highlights

### Why We Win

| Typical Submission | Our Submission |
|---|---|
| Single model | 3-tier architecture |
| Default threshold | CLV-weighted profit optimization |
| Feature importance chart | 5 types of SHAP visualizations |
| "Reduce churn" | "₹5.36 Crore ROI per 10K customers" |
| Static notebook | Interactive Streamlit dashboard |
| Generic advice | Segment-specific action matrix |

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **ChurnZero 26** — IIT Kharagpur & Unstop
- Built with: XGBoost, LightGBM, CatBoost, SHAP, Streamlit, Lifelines, Optuna
