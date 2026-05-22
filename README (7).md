# 🔍 Crimes Against Women in India – Streamlit App

## 📁 Project Structure
```
crimes_project/
├── app.py                  ← Main entry point
├── crimes.csv              ← Dataset
├── requirements.txt        ← Dependencies
└── pages/
    ├── 1_Overview_EDA.py
    ├── 2_Visualizations.py
    ├── 3_ML_Models.py
    ├── 4_Model_Comparison.py
    └── 5_Predict.py
```

## ⚙️ Setup & Run (Step-by-Step)

### Step 1 – Install Python (if not already)
Download from https://python.org (Python 3.9+ recommended)

### Step 2 – Open Terminal / Command Prompt
Navigate to the project folder:
```bash
cd path/to/crimes_project
```

### Step 3 – Install dependencies
```bash
pip install -r requirements.txt
```

### Step 4 – Run the app
```bash
streamlit run app.py
```

The browser will automatically open at: **http://localhost:8501**

---

## 📄 Pages Overview

| Page | Description |
|------|-------------|
| 🏠 Overview & EDA | Dataset info, stats, distributions, correlations |
| 📊 Visualizations | 10 charts (line, bar, pie, heatmap, scatter, violin…) |
| 🤖 ML Models | 5 algorithms with tunable hyperparameters |
| 📈 Model Comparison | All models benchmarked side-by-side with radar chart |
| 🔮 Predict New Case | Input values → predict High/Low crime with confidence |

## 🎯 ML Target Variable
- **Crime_Level** = 1 (High) if Total_Crimes > median, else 0 (Low)
- Models: Logistic Regression, Decision Tree, Random Forest, SVM, Naïve Bayes

## 📊 Dataset
- Source: National Crime Records Bureau (NCRB), India
- Records: 736 rows × 9 columns
- Years: 2001–2021 | States/UTs: 35+
