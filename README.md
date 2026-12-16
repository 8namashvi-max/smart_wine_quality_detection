# 🍷 SmartWine: Big Data Analytics & Intelligent Wine Quality Prediction

**SmartWine** is an end-to-end Big Data analytics and machine learning pipeline that predicts wine quality (**Low**, **Medium**, or **High**) from 12 physicochemical attributes using **Apache Spark (PySpark)**, **HDFS**, and **Spark MLlib**. It includes exploratory data analysis, class-imbalance handling via **SMOTE**, statistical anomaly screening, what-if simulation, and an interactive **Streamlit** dashboard.

---

## ✨ Key Features

- **Distributed ETL & Storage:** Ingests red and white Vinho Verde CSV datasets from **HDFS**, enforces explicit schemas, merges datasets, and removes exact duplicates using PySpark DataFrames.
- **3-Tier Quality Classification:** Remaps raw sensory scores (3–9) into actionable tiers: **Low** ($\le 4$), **Medium** ($5–6$), and **High** ($\ge 7$).
- **Spark MLlib Random Forest:** Trains a 100-tree Random Forest classifier (`maxDepth=10`) on a 12-feature `VectorAssembler` pipeline.
- **Class Imbalance Handling (SMOTE):** Addresses severe minority-class underrepresentation (Low quality = 4.4%) using SMOTE oversampling on the training split, boosting Low-quality recall from **0.0% to 47.2%** and High-quality recall from **31.9% to 71.0%**.
- **Exploratory Analytics & Explainability:** Computes Pearson correlations, feature importances (before and after SMOTE), and interactive what-if sensitivity analysis.
- **Statistical Anomaly Screening:** Flags outlier wine batches using $z$-score standardization ($\vert{}z\vert{} > 3$), identifying 431 anomalous samples (8.1%).
- **Interactive Streamlit Dashboard:** Provides dataset/model KPIs, visual analytics, real-time wine quality prediction with class probabilities, and what-if testing.

---

## 📊 Dataset & Preprocessing

The pipeline combines the UCI Red and White Wine Quality datasets:

| Stage | Rows | Notes |
| :--- | :---: | :--- |
| Red Wine (`winequality-red.csv`) | 1,599 | `wine_type = 0` |
| White Wine (`winequality-white.csv`) | 4,898 | `wine_type = 1` |
| Combined (Raw) | 6,497 | 13 columns |
| Exact Duplicates Removed | 1,177 | 18.1% of raw records |
| **Cleaned Dataset** | **5,320** | **14 columns (incl. `quality_label`)** |

**Class Distribution (After Cleaning):**
- **Low (Label 0):** 236 wines (4.4%)
- **Medium (Label 1):** 4,075 wines (76.6%)
- **High (Label 2):** 1,009 wines (19.0%)

---

## 🏗️ Pipeline Architecture

```text
Red & White CSVs ──▶ HDFS (/data/smartwine) ──▶ PySpark Ingestion & Deduplication
       ──▶ Label Engineering & EDA ──▶ 80/20 Train-Test Split + SMOTE (Train Only)
       ──▶ Spark MLlib Random Forest (100 Trees) ──▶ Evaluation, Explainability & Streamlit UI
