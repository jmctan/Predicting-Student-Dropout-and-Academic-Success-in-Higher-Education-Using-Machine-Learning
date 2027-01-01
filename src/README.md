# Predicting Student Dropout and Academic Success in Higher Education Using Machine Learning

## Project Overview

This project examines whether machine learning can predict student academic outcomes using information available at enrollment.

The objective is to identify students at risk of dropping out and help higher education institutions prioritize academic interventions, allocate resources, and improve student retention.

## Business Problem

Student dropout has academic and financial implications for both students and higher education institutions. Students who discontinue their studies may face financial losses and limited career opportunities, while institutions may experience reduced tuition revenue and lower program completion rates.

With limited resources available for academic advising and student support, institutions need a systematic approach to identifying students who may benefit from early intervention.

This project evaluates whether historical student data can help academic administrators make more informed decisions about student outreach and support.

## Data Science Problem

The project aims to develop and compare machine learning models that predict student academic outcomes using demographic, socioeconomic, and academic information available at enrollment.

The models will be evaluated based on their ability to distinguish among three academic outcomes and correctly identify students at risk of dropping out.

Academic performance data recorded after enrollment will be excluded from the prediction models to prevent data leakage.

## Project Objectives

- Identify factors associated with student dropout and academic success.
- Develop and compare machine learning classification models.
- Evaluate predictive performance across all three academic outcomes.
- Assess model performance across demographic groups.
- Recommend how academic administrators can use model predictions to support student retention initiatives.

## Machine Learning Task

Supervised multiclass classification.

The original target variable contains three categories:

| Target | Definition |
|---|---|
| Dropout | Students who discontinued their studies. |
| Enrolled | Students who remained enrolled at the end of the standard program duration. |
| Graduate | Students who successfully completed their program. |

All three categories will be retained to preserve the distinction among academic withdrawal, continued enrollment, and graduation.

## Dataset

| Attribute | Description |
|---|---|
| Dataset | Predict Students' Dropout and Academic Success |
| Source | UCI Machine Learning Repository |
| Student records | 4,424 |
| Original predictor variables | 36 |
| Target variable | Target |
| Target categories | Dropout, Enrolled, Graduate |
| Feature types | Categorical, Integer, Real |
| Missing values | None |
| Duplicate records | None |

### Target Distribution

| Academic Outcome | Number of Students | Percentage |
|---|---:|---:|
| Graduate | 2,209 | 49.93% |
| Dropout | 1,421 | 32.12% |
| Enrolled | 794 | 17.95% |
| **Total** | **4,424** | **100.00%** |

The dataset contains information on student demographics, socioeconomic background, prior academic qualifications, enrollment characteristics, and academic performance during the first and second semesters.

Only variables available at enrollment will be considered for model development.

[Access the dataset](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)

## Proposed Models

| Model | Purpose |
|---|---|
| Logistic Regression | Provide an interpretable multiclass classification model. |
| Random Forest | Capture nonlinear relationships and interactions among predictor variables. |

## Evaluation Metrics

The macro F1-score will serve as the primary technical evaluation metric because the three target categories are unevenly distributed. This metric gives equal weight to each academic outcome.

Dropout recall will serve as the primary business-oriented metric because identifying students at risk of withdrawal is a key project objective.

| Metric | Purpose |
|---|---|
| Macro F1-score | Evaluate performance across all three classes with equal weighting. |
| Accuracy | Measure the proportion of correctly classified students. |
| Precision | Measure the proportion of correct predictions within each predicted class. |
| Recall | Measure the proportion of students correctly identified within each class. |
| F1-score | Evaluate the balance between precision and recall for each class. |
| Weighted F1-score | Evaluate overall performance while accounting for class distribution. |
| Confusion Matrix | Identify classification errors across academic outcomes. |

## Success Criteria

The models will be compared using the mean macro F1-score obtained through cross-validation. The model with the higher mean macro F1-score will be selected for final evaluation.

The selected model will also be evaluated against the following proposed business performance targets.

| Performance Indicator | Target |
|---|---|
| Dropout recall | Correctly identify at least 70% of actual dropout cases. |
| Dropout precision | Exceed the historical dropout rate of 32.12%. |
| Intervention workload | Flag no more than 50% of students for further assessment. |

These benchmarks are proposed project targets. Their feasibility will be assessed using the model's performance on the test dataset.

## Business KPIs

The following indicators will be used to assess the potential operational value of the models:

- Percentage of actual dropout cases correctly identified.
- Percentage of students flagged for academic support.
- Percentage of flagged students who subsequently dropped out.
- Student retention rates following intervention, subject to future implementation and evaluation.

The historical dataset supports the evaluation of predictive performance and estimated intervention workload. Measuring actual improvements in student retention and financial returns would require a separate intervention study.

## Project Methodology

1. Problem understanding and framing
2. Data collection and understanding
3. Data quality assessment and preprocessing
4. Exploratory data analysis
5. Feature engineering and selection
6. Dimensionality reduction using Principal Component Analysis (PCA)
7. Model development and hyperparameter tuning
8. Model evaluation and comparison
9. Feature importance and model explainability
10. Bias and fairness assessment
11. Business recommendations and reporting

## Technologies Used

- Python
- Google Colab
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Joblib

## Model Explainability and Fairness

Feature importance and partial dependence analysis will be used to examine how selected variables influence model predictions.

Model performance will also be evaluated across gender and age groups using the following metrics:

- Dropout recall
- False positive rate
- Demographic parity difference
- Equalized odds difference

The analysis will examine potential disparities in model predictions and recommend appropriate mitigation strategies.

## Scope and Limitations

The project focuses on predicting student academic outcomes using information available at enrollment.

The following limitations apply:

- The dataset represents students from a single higher education institution.
- Students classified as enrolled may subsequently graduate or drop out.
- Excluding post-enrollment academic performance data may limit predictive accuracy.
- Relationships identified by the models do not establish causation.
- Model performance may vary across institutions and student populations.

Predictions are intended to support academic advising and student outreach. They should not be used to restrict admission, withdraw financial aid, or impose academic penalties.

## Repository Structure

| Directory or File | Description |
|---|---|
| `data/` | Dataset information and data dictionary |
| `notebooks/` | Google Colab notebooks |
| `src/` | Python scripts for data processing and model development |
| `models/` | Trained models and model configurations |
| `reports/` | Final project report and supporting analysis |
| `presentations/` | Technical and business presentations |
| `requirements.txt` | Python dependencies |
| `README.md` | Project overview and documentation |

## How to Run

1. Download or clone this repository.
2. Open the project notebook in Google Colab.
3. Install the required Python dependencies.
4. Load the dataset.
5. Run the notebook cells sequentially.
6. Review the model evaluation results and visualizations.

## Dataset Citation

Realinho, V., Martins, M. V., Machado, J., & Baptista, L. (2021). Predict Students' Dropout and Academic Success [Dataset]. UCI Machine Learning Repository.

https://doi.org/10.24432/C5MC89

## Project Status

In development.
