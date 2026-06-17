# Stroke Datset - Preprocessing

This repository contains our **data preprocessing pipeline** and **dimensionality reduction (PCA)** workflow for a stroke‑risk dataset.

- **Notebook:** `group_pipeline.ipynb`
- **Raw data:** `stroke-test.csv` (15,000 rows × 22 columns)
- **Target variable:** `Diagnosis`
- **Class balance:** {'No Stroke': 7532, 'Stroke': 7468}


## Dataset

A synthetic clinical dataset with demographics, lifestyle, vitals, and lab indicators.

**Columns (22):**  
`Patient ID, Patient Name, Age, Gender, Hypertension, Heart Disease, Marital Status, Work Type, Residence Type, Average Glucose Level, Body Mass Index (BMI), Smoking Status, Alcohol Intake, Physical Activity, Stroke History, Family History of Stroke, Dietary Habits, Stress Levels, Blood Pressure Levels, Cholesterol Levels, Symptoms, Diagnosis`

> We removed personally identifiable fields (ID/Name) during preprocessing.

## Preprocessing Pipeline
- Removed personally identifiable columns (`Patient ID`, `Patient Name`).
- Audited missing values per column and visualized with a bar chart; removed rows with critical missing fields (e.g., `Symptoms`).
- Detected and removed outliers using the IQR rule; validated with box plots.
- Applied **One‑Hot Encoding** to categorical features.
- Scaled features with **Min‑Max Scaling** for models sensitive to feature range.
- Standardized features with **StandardScaler** prior to **PCA**.
- Performed **Feature Selection** using **Mutual Information** to retain the most informative predictors.

## Reproducible Setup

```bash
# 1) Create and activate a virtual environment (any tool is fine)
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# 2) Install dependencies
pip install -r requirements.txt
# or install directly:
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3) Launch Jupyter
jupyter notebook
# then open and run: group_pipeline.ipynb
```

> Tip: Run the notebook **top‑to‑bottom**. Plots (missing‑value bar chart, box plots, PCA tables) are generated inline.

## Outputs & Key Artefacts

- **Missing‑values bar chart** per column
- **Box plots** before & after outlier removal
- **Encoded & feature scalling**
- **Feature Selection report** (Mutual Information scores & selected features)
- **PCA summary:** Principal Components with **Explained Variance (%)** and **Cumulative (%)**

## How to Run the Full Pipeline

1. Place `stroke-test.csv` in the project root (already included).
2. Open `group_pipeline.ipynb` in Jupyter.
3. Run all cells in order.  
4. Review printed tables and plots:
   - Confirm selected features (Mutual Information section).
   - Inspect PCA table: **PC1…PCk, Explained Variance (%), Cumulative (%)**.

## Contributors
- **Handling Missing Values** — Group (—)
- **Encoding** — Thakshi K (IT24103958)
- **Feature Extraction** — Jazeel M J M (IT24103411)
- **Outlier Removal** — Shiamkumar J (IT24102620)
- **Normalization** — Theenasaran K (IT24103104)
- **Feature Selection** — Fernando R M S (IT24103229)
- **Dimensionality Reduction** — Risikesan J (IT24101071)

## Notes

- This repo focuses on **data preparation**; model training/evaluation can be added next (e.g., train/val split, metrics, cross‑validation).
- If you change preprocessing, **recompute MI and PCA** to keep selections and variance ratios in sync.
