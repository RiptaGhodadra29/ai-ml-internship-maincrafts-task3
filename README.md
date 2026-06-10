# ai-ml-internship-maincrafts-task3
AI & Machine Learning internship tasks at Maincrafts Technology — House Price Prediction using California Housing Dataset with model validation, overfitting control, cross-validation, and hyperparameter tuning (scikit-learn).


## 📊 Task 3 – Detailed Overview

### 🎯 Objective
Move from basic model training to **professional ML practice** by ensuring models are reliable, generalizable, and production-ready.

### 📦 Dataset
| Property | Details |
|---|---|
| Name | California Housing Dataset |
| Samples | 20,640 |
| Features | 8 (MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude) |
| Target | Median House Price (`HousePrice`) |

### 🛠️ Tools & Technologies
| Tool | Purpose |
|---|---|
| Python 3 | Programming language |
| Jupyter Notebook | Interactive development environment |
| pandas & NumPy | Data manipulation |
| scikit-learn | ML models, cross-validation, GridSearchCV |
| matplotlib | Data visualization |

---

## 🔬 Task 3 – Step-by-Step Implementation

| Step | Description |
|---|---|
| Step 1 | Import required libraries |
| Step 2 | Load and prepare the California Housing Dataset |
| Step 3 | Feature scaling using StandardScaler |
| Step 4 | Train-Test Split (80/20) |
| Step 5 | Detect overfitting – Default Decision Tree (Train vs Test RMSE) |
| Step 6 | 5-Fold Cross-Validation for reliable evaluation |
| Step 7 | Hyperparameter tuning using GridSearchCV |
| Step 8 | Evaluate optimized model |
| Step 9 | Model comparison summary table |
| Step 10 | Final model selection justification |

---

## 📈 Task 3 – Results Summary

| Model | Train RMSE | Test RMSE | R² Score | CV RMSE | Overfitting |
|---|---|---|---|---|---|
| Linear Regression | 0.7291 | 0.7803 | 0.7236 | 0.7399 | No |
| Ridge Regression (α=10) | 0.7291 | 0.7802 | 0.7237 | 0.7399 | No |
| Default Decision Tree | 0.0000 | 0.5770 | 0.8489 | 0.5655 | ⚠️ SEVERE |
| **Tuned Decision Tree** | **0.4456** | **0.4684** | **0.9004** | **0.4804** | ✅ Controlled |

### 🏆 Final Model: Tuned Decision Tree
- **Best Parameters:** `max_depth=7`, `min_samples_split=10`
- **Overfitting Gap Reduced:** From 0.5770 → 0.0229 (96% reduction)
- **R² Score:** 0.9004 — explains 90% of house price variance
- **CV Std:** ±0.009 — very stable and consistent across folds

---

## 🧠 Key Concepts Covered

- **Overfitting & Underfitting** — Detecting poor generalization using Train vs Test gap
- **Cross-Validation** — 5-Fold CV for stable performance estimation
- **Hyperparameter Tuning** — GridSearchCV over `max_depth` × `min_samples_split`
- **Bias-Variance Tradeoff** — Balancing model complexity vs generalization
- **Model Selection** — Quantitative justification using RMSE, R², and CV scores

---

## 📂 Task 3 Deliverables

| File | Description |
|---|---|
| `AI_ML_Task3_Model_Validation_Tuning.ipynb` | Complete Jupyter Notebook with all 10 steps |
| `Task3_Report.pdf` | 3-page professional PDF report with analysis, charts, and justification |

---

