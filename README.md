# Real Estate Price Prediction (Arrowstack ML Internship - Task 1)

## 📌 Project Overview
This project builds an end-to-end Machine Learning pipeline to predict house prices using the California Housing dataset. The goal is to compare a baseline model against an advanced ensemble model to minimize pricing errors.

## 🛠️ Tech Stack
* **Language:** Python 3.12
* **Libraries:** Pandas, Scikit-Learn, XGBoost, Matplotlib
* **Environment:** Jupyter Notebook (VS Code)

## 📊 Model Performance
We evaluated two models using Mean Absolute Error (MAE) and R-Squared (R²).
| Model | MAE | R² Score | Notes |
| :--- | :--- | :--- | :--- |
| Baseline (Linear Regression) | 0.5332 | ~0.60 | Simple baseline, underfits complex relationships. |
| **Advanced (XGBoost Regressor)** | **0.3107** | **~0.78** | **41% improvement in error reduction.** |

## 🔍 Error Analysis & Limitations
* The model performs exceptionally well on mid-range homes but struggles with luxury mansions (>$500k), likely due to class imbalance in the dataset.
* Dataset prices are scaled in units of $100,000 (e.g., 2.5 = $250,000).

## 🚀 How to Run This Project
1. Clone the repo: `git clone https://github.com/muhammadahsan9836/real-estate-price-prediction-arrowstack.git`
2. Activate virtual environment: `.venv\Scripts\activate` (Windows)
3. Install dependencies: `pip install -r requirements.txt`
4. Open `notebooks/01_eda.ipynb` and run all cells.