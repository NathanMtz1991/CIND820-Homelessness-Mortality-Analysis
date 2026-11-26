
# CIND820 – Homelessness, Shelter Conditions, and Mortality Analysis

## Author
Nathan Martinez

## Project Overview

This project investigates mortality among shelter residents and people experiencing homelessness in Toronto, using publicly available City of Toronto Open Data.

The analysis explores mortality trends, demographic patterns, causes of death, shelter-system activity, and the relationship between mortality and selected shelter-flow indicators. It applies descriptive statistics, exploratory data analysis, correlation analysis, and predictive modelling to identify patterns and assess the explanatory value of available data.

An original motivation for this project was to investigate whether shelter conditions themselves contribute to, or directly cause, deaths among people experiencing homelessness. However, the available open datasets did not provide sufficiently linked information about shelter conditions, critical incidents, health events, and mortality to test this question directly. This remains a major research limitation and an important direction for future work.

The project examines associations and predictive patterns; it does not establish causal relationships.

---

# Research Questions

### RQ1 – Mortality Trends

What trends and patterns exist in deaths among shelter residents and people experiencing homelessness in Toronto over time?

### RQ2 – Shelter-System Relationships

How do mortality patterns correspond with shelter occupancy, shelter capacity utilization, active homelessness, housing placements, and shelter returns?

### RQ3 – Demographic and System Characteristics

What demographic, environmental, and shelter-system characteristics appear most strongly associated with elevated mortality periods?

---

# Project Milestones

## Milestone 1 – Project Design

- Problem definition and professional context
- Research question development
- Dataset identification and evaluation
- Data biography and ethics review
- Data quality monitoring strategy
- Proposed analytical pipeline

## Milestone 2 – Technical Design

- Data architecture planning
- Data integration strategy
- Variable selection
- Exploratory analysis framework
- Correlation analysis design
- Predictive modelling strategy
- Evaluation methodology

## Milestone 3 – Data Analysis and Model Development

- Dataset profiling and data quality assessment
- Missing value and duplicate detection
- Descriptive statistics and exploratory analysis
- Outlier analysis and correlation analysis
- Data preparation and transformation
- Feature selection and modelling dataset creation
- Linear Regression and Random Forest Regression
- Chronological train/test evaluation
- Model performance comparison

## Milestone 4 – Final Evaluation and Recommendations

- Extended temporal model validation using five-fold TimeSeriesSplit
- Comparison of fold-level model RMSE
- Wilcoxon signed-rank comparison of model performance
- Random Forest feature importance analysis
- Evaluation of research questions and project success criteria
- Stakeholder implications, ethical considerations, and limitations
- Final recommendations and future research directions
- Government/board-oriented final report

---

# Repository Structure

The repository currently contains the following organization:

```text
CIND820-Homelessness-Mortality-Analysis/
│
├── README.md
│
├── docs/
│   ├── genai_declaration.md
│   └── privacy_review.md
│
├── notebooks/
│   ├── README.md
│   ├── Milestone_3_Data_Analysis.ipynb
│   └── Milestone_4_Model_Evaluation.ipynb
│
├── reports/
│   ├── README.md
│   ├── CIND820_TMU_M4_Nathan_Martinez.pdf
│   └── CIND820_TMU_M4_Nathan_Martinez.docx
│
├── Daily shelter overnight occupancy.csv
├── Deaths of Shelter Residents (1).csv
├── Deaths of Shelter Residents Mean Age.csv
├── Homeless deaths by Setting.csv
├── Homeless deaths by cause.csv
├── Homeless deaths by demographics.csv
├── Homeless deaths by month.csv
├── daily-shelter-overnight-service-occupancy-capacity-2025.csv
└── toronto-shelter-system-flow (1).csv
```

The source CSV files are currently stored in the repository root. The notebooks and final Milestone 4 report are organized into their respective folders.

---

# Data Sources

The project uses datasets obtained from the City of Toronto Open Data Portal.

## Primary datasets

- Deaths of Shelter Residents
- Toronto Shelter System Flow
- Daily Shelter Overnight Service Occupancy and Capacity (2025)
- Daily Shelter Overnight Occupancy (2026)

## Supporting datasets

- Homeless deaths by month
- Homeless deaths by cause
- Homeless deaths by demographics
- Homeless deaths by setting
- Deaths of Shelter Residents Mean Age

### Data Coverage and Limitations

The integrated mortality and shelter-flow modelling dataset contains 101 monthly observations, covering January 2018 to May 2026.

The detailed occupancy sources cover 2025 and January–October 2026. These files use different bed- and room-based reporting structures and were not included as predictors in the 101-observation mortality model.

Consequently, occupancy and capacity are treated as descriptive operational context rather than as tested long-term mortality predictors.

---

# Analytical Workflow

The project follows an iterative analytical process:

1. Data acquisition
2. Data profiling and quality assessment
3. Data cleaning and preparation
4. Data integration
5. Exploratory data analysis
6. Descriptive statistics
7. Outlier detection
8. Correlation analysis
9. Feature selection and engineering
10. Predictive modelling
11. Temporal model validation
12. Interpretation and recommendations

---

# Notebooks

Two Jupyter notebooks document the main analytical stages.

## Milestone 3 – Data Analysis and Modelling

`notebooks/Milestone_3_Data_Analysis.ipynb`

Contains the original data preparation, exploratory analysis, integration of mortality and shelter-flow data, correlation analysis, and initial predictive model development.

The modelling workflow uses four shelter-flow indicators:

- Actively homeless
- Returned to shelter
- Newly identified
- Moved to housing

The integrated dataset contains 101 monthly observations and uses a chronological 80/20 train/test split.

## Milestone 4 – Model Evaluation

`notebooks/Milestone_4_Model_Evaluation.ipynb`

Extends the evaluation through:

- Five-fold TimeSeriesSplit validation
- Fold-level RMSE comparison
- Wilcoxon signed-rank test
- Random Forest feature importance
- Interpretation of model performance and limitations

---

# Predictive Modelling Results

Two regression models were evaluated:

- Linear Regression
- Random Forest Regression

## Initial chronological test-set results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 3.708 | 4.176 | -4.190 |
| Random Forest | 3.057 | 3.644 | -2.952 |

Random Forest performed comparatively better than Linear Regression on the held-out test set. However, both models produced negative R² values, indicating performance below a mean-based baseline.

The models are therefore treated as analytical comparators rather than operational mortality forecasting tools.

## Temporal validation

The Milestone 4 analysis applied five-fold TimeSeriesSplit validation.

Random Forest achieved a lower fold-level RMSE in four of the five validation folds. A paired Wilcoxon signed-rank comparison returned a p-value of 0.3125, which does not provide statistically significant evidence of a performance difference at the 0.05 significance level.

The small number of folds should also be considered when interpreting this result.

## Random Forest feature importance

| Predictor | Relative importance |
|---|---:|
| Moved to housing | 35.22% |
| Newly identified | 30.00% |
| Returned to shelter | 18.04% |
| Actively homeless | 16.74% |

Feature importance represents relative contribution to model predictions. It does not establish causality, direction of effect, or the impact of changing an individual predictor.

---

# Key Findings and Limitations

The analysis identified descriptive mortality patterns and associations between monthly deaths and selected shelter-flow indicators.

The strongest reported correlation was between moved-to-housing activity and monthly deaths (r = -0.400). This is an aggregate association and should not be interpreted as evidence that housing placements directly reduce mortality.

The project also identified important limitations:

- The integrated modelling dataset is relatively small.
- Source datasets have different time coverage and reporting structures.
- Occupancy and capacity were not included in the fitted mortality models.
- Environmental variables were not directly modelled.
- Public datasets do not provide the linked shelter-condition, incident, health-event, and mortality information needed to test direct causal pathways.
- Both predictive models performed poorly against a mean-based baseline on the held-out test set.

These limitations define the boundaries of the conclusions and the priorities for future research.

---

# Original Research Motivation and Future Research

An important original question was whether shelter conditions are contributing factors or direct causes of deaths among people experiencing homelessness.

The project could not directly test this question because the available open datasets did not contain sufficiently detailed and linked information about shelter conditions, crowding, safety incidents, suspected overdoses, service restrictions, health-service access, and subsequent mortality.

The 2024 CAMH Shelter Safety Study provides external context about safety and harm within Toronto's shelter system. However, it does not establish that shelter conditions caused the deaths examined in this project.

Future research would benefit from consistent, privacy-protected and temporally aligned data linking shelter environments, occupancy, critical incidents, health-related events, and mortality outcomes.

---

# Reproducibility

## Software and libraries

The analytical workflow uses Python and Jupyter/Google Colab.

Main libraries include:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy

## Running the notebooks

1. Clone or download this repository.
2. Open the relevant notebook in Google Colab or Jupyter.
3. Make the source CSV files available to the notebook when prompted.
4. Execute the notebook cells sequentially.
5. Review the generated analytical outputs and model results.

The notebooks and source datasets should be used together to reproduce the reported analysis. Runtime-specific execution times may vary by environment.

---

# Reports and Documentation

The final Milestone 4 report is available in both formats:

- `reports/CIND820_TMU_M4_Nathan_Martinez.pdf`
- `reports/CIND820_TMU_M4_Nathan_Martinez.docx`

Additional project documentation is available in `docs/`, including the GenAI declaration and privacy review.

---

# Ethics, Privacy, and Responsible Use

The project uses publicly available aggregate data. Findings are interpreted cautiously, particularly where small populations, missing demographic information, and differences in reporting definitions may affect interpretation.

The analysis does not attempt to identify individuals or infer individual-level causes of death from aggregate patterns.

The project distinguishes correlation from causation and recognizes the limitations of public data in evaluating shelter conditions and mortality.

---

# AI Productivity Declaration

Generative AI tools were used as productivity aids to support brainstorming, code development, debugging, visualization, documentation, and report organization.

AI-assisted suggestions and code were reviewed and evaluated as part of the analytical workflow. The author remains responsible for the selection of data, methodology, verification of outputs, interpretation of findings, and final conclusions.

The detailed declaration is available in `docs/genai_declaration.md`.

---

# License and Data Attribution

This project was completed for academic purposes as part of the CIND820 Applied Data Science course.

Source datasets are attributed to the City of Toronto Open Data Portal and remain subject to the applicable open data licensing terms.
