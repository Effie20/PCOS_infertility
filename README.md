
# 🧠 PCOS Prediction Model – AI for Women's Health

This project uses machine learning to predict the likelihood of Polycystic Ovary Syndrome (PCOS) based on clinical hormone levels and demographic data. It aims to support early screening and awareness, especially in low-resource settings, by providing an interpretable and accessible risk assessment tool.

---

## 📁 Dataset

- **Source:** PCOS & Infertility dataset (uploaded manually)
- **Features used:**
  - Beta-HCG Test I & II
  - AMH (Anti-Müllerian Hormone)
  - Derived features: HCG mean, HCG ratio, log-transformed AMH

---

## 🧪 Project Pipeline

### 1. Data Preprocessing
- Missing value imputation
- Feature engineering (ratios, logs)
- Outlier handling

### 2. Exploratory Data Analysis
- Distribution plots by PCOS status
- Correlation heatmaps
- Boxplots for hormone levels

### 3. Model Training
- Algorithms: Logistic Regression, Random Forest, XGBoost
- Class imbalance handled via `scale_pos_weight`
- Evaluation metrics: AUROC, F1-score, Precision, Recall

### 4. Explainability
- SHAP used for global and local feature importance
- Waterfall plots for individual predictions

### 5. Deployment
- **Streamlit App:** Interactive web interface for risk prediction
- **Flask API:** RESTful endpoint for integration into other platforms

---

## 🌐 Demo

- [Streamlit App](#) – coming soon
- [API Documentation](#) – coming soon

---

## ⚖️ Ethics & Limitations

- This tool is not a diagnostic device.
- Designed for educational and awareness purposes.
- Bias and calibration checks included.
- Users are advised to consult healthcare professionals for medical decisions.

---

## 📦 Installation

```bash
git clone https://github.com/Effie20/PCOS_infertility.git
cd PCOS_infertility
pip install -r requirements.txt
