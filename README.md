# 📊 Outlier Detection Using Percentile Method

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-green.svg)

> A hands-on data science project for detecting outliers using the **Percentile / IQR Method** on real-world datasets.

---

## 📁 Project Structure
```
Outlier-detection-percentile/
│
├── 1_outliers_percentile.ipynb          # Main tutorial notebook
├── 1_outliers_percentile_exercise.ipynb # Practice exercises
├── bhp.csv                              # Boston Housing Prices dataset
├── heights.csv                          # Human heights dataset
└── test_scores.xlsx                     # Student test scores dataset
```

---

## 🧠 What Are Outliers?

Outliers are extreme data points that **deviate significantly** from the rest of the data. They can:
- ❌ Distort statistical analysis
- ❌ Reduce machine learning model accuracy
- ❌ Lead to incorrect business decisions

Detecting and handling outliers is a **crucial step** in data preprocessing.

---

## 🔍 Method Used — Percentile / IQR

| Step | Formula |
|------|---------|
| Interquartile Range | `IQR = Q3 - Q1` |
| Lower Bound | `Q1 - 1.5 × IQR` |
| Upper Bound | `Q3 + 1.5 × IQR` |

Any value **below Lower Bound** or **above Upper Bound** is treated as an outlier.

---

## 📦 Datasets

| File | Description |
|------|-------------|
| `bhp.csv` | Boston Housing Prices — detect price anomalies |
| `heights.csv` | Human height data — spot measurement errors |
| `test_scores.xlsx` | Student scores — identify extreme performers |

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Musawir456/Outlier-detection-percentile.git
cd Outlier-detection-percentile
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```

Open **`1_outliers_percentile.ipynb`** and start learning! 🎯

---

## ✅ Learning Outcomes

After completing this project, you will be able to:

- [x] Understand what outliers are and why they matter
- [x] Apply the IQR / Percentile method to detect outliers
- [x] Visualize outliers using **Box Plots**
- [x] Remove or cap outliers for cleaner data
- [x] Apply these techniques on real-world datasets

---

## 👤 Author

**Musawir456**
🔗 [GitHub Profile](https://github.com/Musawir456)

---

---

⭐ *If you found this helpful, give the repo a star!*
