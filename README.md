# Explainable ML Framework for Early-Stage Cancer Risk Stratification

An explainable machine-learning project that compares cancer-risk classification models and uses SHAP to explain both global and patient-level predictions.

The project uses the [Breast Cancer Wisconsin (Diagnostic) dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) and provides an interactive **Streamlit** application for entering 30 biopsy biomarkers, obtaining malignancy predictions from two models, and viewing a local SHAP explanation.

> **Medical disclaimer:** This repository is an academic decision-support prototype. It is not intended for standalone diagnosis or for use in place of professional medical judgment.

## Highlights

- Compares Logistic Regression, Random Forest, and XGBoost
- Evaluates feature scaling with StandardScaler and RobustScaler
- Examines PCA and Random-Forest feature selection
- Uses stratified train/test splitting and five-fold cross-validation
- Prioritizes malignant recall to reduce missed cancer cases
- Provides global and patient-level SHAP explanations
- Includes a runnable Streamlit web application

## Dataset

The experiments use scikit-learn's copy of the **Breast Cancer Wisconsin (Diagnostic)** dataset.

| Property | Value |
|---|---:|
| Samples | 569 |
| Features | 30 numeric biomarkers |
| Malignant cases | 212 |
| Benign cases | 357 |
| Missing values | 0 |
| Training set | 455 samples |
| Test set | 114 samples |

The ten nuclear characteristics measured in the dataset are radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension. Each characteristic is stored as a mean, standard error, and worst value.

## Model Performance

All models were trained on the same stratified 80/20 split using a random seed of 42.

| Model | Accuracy | Malignant recall | Benign recall | Weighted F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression - StandardScaler | 98.25% | 97.62% | 98.61% | 98.25% | 0.9954 |
| Logistic Regression - RobustScaler | 98.25% | 97.62% | 98.61% | 98.25% | 0.9964 |
| Random Forest | 95.61% | 92.86% | 97.22% | 95.60% | 0.9931 |
| XGBoost | 94.74% | 90.48% | 97.22% | 94.71% | 0.9927 |

On the held-out test set, Logistic Regression achieved the best accuracy and malignant recall. Five-fold stratified cross-validation also showed that linear and kernel-based models are competitive with or stronger than tree ensembles on this dataset.

## Explainability

SHAP is used to explain Random Forest predictions:

- **Global explanation:** the SHAP summary plot identifies the features that have the greatest overall effect on malignancy risk.
- **Local explanation:** the SHAP waterfall plot shows how each biomarker moves an individual prediction from the model baseline towards malignant or benign.

The most influential features include:

1. Worst perimeter
2. Worst area
3. Worst concave points
4. Worst radius
5. Mean concave points

These findings are also consistent with the strong correlation and redundancy observed among size- and shape-related features.

## Streamlit Application

The application provides:

- A preset selector for held-out test cases
- Editable inputs for all 30 biomarkers
- Dual predictions from Logistic Regression and Random Forest
- Malignancy probabilities at a 0.5 decision threshold
- A patient-level SHAP waterfall chart
- An explicit non-clinical-use disclaimer

![Streamlit biomarker input interface](overleaf_project/figures/app_top.png)

![Streamlit prediction and SHAP interface](overleaf_project/figures/app_risk.png)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap streamlit
```

Recommended reproducible versions used in the project:

```text
pandas==3.1
numpy==2.4
scikit-learn==1.6
xgboost==3.4
shap==0.54
matplotlib==3.11
seaborn==0.13
streamlit==1.68
```

## Run the Application

```bash
streamlit run report_build/app.py
```

Open the local URL displayed by Streamlit in your terminal, normally `http://localhost:8501`.

## Experimental Results

Additional experiments in the report include:

- StandardScaler and RobustScaler comparison
- PCA with 95% retained variance
- Top-10 Random Forest feature selection
- Random Forest GridSearchCV tuning
- Five-fold stratified cross-validation
- Logistic Regression, Random Forest, XGBoost, SVM, and KNN comparison
- Hold-out confusion matrices and ROC curves

On the test set, PCA retained 97.62% malignant recall while reducing the 30 features to 10 principal components. Top-10 feature selection retained 92.86% malignant recall for Random Forest.

## Project Files

| Path | Description |
|---|---|
| `report_build/app.py` | Streamlit application |
| `report_build/experiments.py` | Model training and evaluation experiments |
| `report_build/build_report.py` | Report generation script |
| `report_build/build_ppt.py` | Presentation generation script |
| `report_build/build_poster.py` | Landscape poster generation script |
| `report_build/build_poster_portrait.py` | Portrait poster generation script |
| `report_build/results.json` | Experimental result data |
| `report_build/results_cv.json` | Cross-validation result data |
| `overleaf_project/main.tex` | LaTeX version of the project report |
| `Project_Report_Explainable_ML_Cancer_Risk.docx` | Complete project report |
| `Project_Presentation_Explainable_ML_Cancer_Risk.pptx` | Project presentation |

Generated figures are available in `report_build/figures/` and `overleaf_project/figures/`.

## Reproducibility

- Random seed: `42`
- Stratified train/test split: `80/20`
- Stratified cross-validation: `5-fold`
- No missing-value imputation was required
- Feature scalers were fitted only on training data
- Malignant recall used class `0` explicitly

## Future Scope

- External validation on independent datasets and populations
- Optimizing the threshold for malignant recall rather than benign recall
- Probability calibration with Platt scaling or isotonic regression
- SHAP and LinearExplainer analysis for Logistic Regression
- Comparison with LIME and additional interpretable models
- Batch CSV prediction and persistent cloud deployment
- Usability evaluation with clinical professionals

## Technologies

- Python
- pandas and NumPy
- scikit-learn
- XGBoost
- SHAP
- Matplotlib and seaborn
- Streamlit

## Author

**Drashti Ranpariya**

M.E. Computer Engineering (Software Engineering)  
L. D. College of Engineering, Ahmedabad  
Gujarat Technological University

Enrollment No.: `260280773019`

## References

This project builds on the Breast Cancer Wisconsin data and related work on machine learning and explainable AI. Complete references and citations are included in:

- [Project report (DOCX)](Project_Report_Explainable_ML_Cancer_Risk.docx)
- [Project presentation](Project_Presentation_Explainable_ML_Cancer_Risk.pptx)
