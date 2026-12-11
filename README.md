
# Medical Insurance Charges Analysis

*From Data Quality to Statistical Inference and Predictive Modeling*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Progress-D4A373?style=flat-square)

---

## 1. Project Overview

This project investigates the relationships between demographic characteristics,
lifestyle factors, and medical insurance charges.

The primary focus is not only on identifying statistical patterns and
developing predictive models, but also on assessing data reliability,
documenting analytical decisions, and ensuring research reproducibility.

The project follows a structured analytical workflow, from initial data
understanding to statistical inference and predictive modeling.

## 2. Research Objectives

- Assess the quality and reliability of the dataset.
- Investigate missing values, duplicate records, and potential inconsistencies.
- Identify factors associated with medical insurance charges.
- Evaluate statistical differences between selected groups.
- Develop and compare regression models.
- Investigate the sensitivity of analytical results to data cleaning decisions.
- Document assumptions, limitations, and methodological choices.

## 3. Research Questions

| ID | Research question |
|---|---|
| RQ01 | How does data quality affect the reliability of analytical conclusions? |
| RQ02 | Which demographic and lifestyle factors are most strongly associated with insurance charges? |
| RQ03 | Are differences in insurance charges between selected groups statistically significant? |
| RQ04 | How accurately can insurance charges be predicted using the available features? |
| RQ05 | How sensitive are analytical findings and predictive models to data cleaning decisions? |

## 4. Dataset

The dataset contains demographic and lifestyle-related variables
along with medical insurance charges.

### Preliminary Data Quality Assessment

| Metric | Value |
|---|---:|
| Total records | 2,772 |
| Number of variables | 7 |
| Distinct rows | 1,348 |
| Duplicate rows beyond first occurrences | 1,424 |
| Duplicate rate | 51.37% |
| Potential missing-value markers (`?`) | 11 |

The unusually high proportion of duplicate records raises questions
regarding the origin, collection process, and reliability of the dataset.

Further investigation is required before determining whether removing
duplicate records is methodologically justified.

These preliminary results are subject to verification and reproduction
within the project notebooks.

Dataset provenance, variable definitions, and usage conditions will
be documented separately.

For detailed dataset documentation, provenance, variable
definitions, and data management policies, see the
[Dataset Documentation](data/README.md).

## 5. Research Methodology

1. Problem Definition
2. Data Understanding
3. Data Quality Assessment
4. Data Cleaning and Preparation
5. Exploratory Data Analysis (EDA)
6. Statistical Hypothesis Testing
7. Predictive Modeling and Evaluation
8. Sensitivity Analysis
9. Conclusions and Research Limitations

## 6. Project Structure

```
insurance-charges-analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
├── reports/
│   └── figures/
├── .gitignore
├── requirements.txt
└── README.md
```

| Directory | Purpose |
|---|---|
| `data/raw/` | Original, unmodified datasets |
| `data/processed/` | Cleaned and transformed datasets |
| `notebooks/` | Research, experiments, and analytical documentation |
| `src/` | Reusable Python functions |
| `reports/` | Research findings and analytical reports |
| `reports/figures/` | Exported visualizations |

## 7. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming and analytical implementation |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis and hypothesis testing |
| scikit-learn | Machine learning and model evaluation |
| Jupyter | Interactive research environment |
| Git & GitHub | Version control and project documentation |

## 8. Environment Setup

The project was developed using Python 3.15.0.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

Open the project in Visual Studio Code with the Python and Jupyter
extensions installed. Select the virtual environment as the notebook kernel.

Dataset acquisition instructions will be added after the source and
redistribution conditions have been verified.

## 9. Reproducibility

The project follows several principles of reproducible research:

- Original datasets are preserved without manual modifications.
- Raw and processed data are stored separately.
- Python dependencies are versioned.
- Analytical decisions and assumptions are documented.
- Random seeds will be controlled where applicable.
- Notebooks will be validated through sequential execution.
- Potential data leakage will be investigated during model development.

## 10. Project Roadmap

- [x] Define research objectives
- [x] Initialize repository structure
- [x] Configure Python environment
- [x] Establish research documentation
- [ ] Document dataset provenance
- [ ] Reproduce initial dataset assessment
- [ ] Complete data quality investigation
- [ ] Develop data cleaning pipeline
- [ ] Perform exploratory data analysis
- [ ] Conduct statistical hypothesis testing
- [ ] Develop and evaluate predictive models
- [ ] Conduct sensitivity analysis
- [ ] Summarize findings and limitations

## 11. Results and Limitations

This section will be updated as the research progresses.

The initial findings are preliminary and should not be interpreted
as evidence of causal relationships.

## 12. Author

**Mariia Dorokhova**

Data Science & Analytics | Independent Projects

An independent research-oriented portfolio project focused on
data analytics, statistical inference, predictive modeling,
and reproducible research.

[GitHub](https://github.com/kuzzmicz) |
[LinkedIn](https://www.linkedin.com/in/mariia-dorokhova-b507181a6)

---

*This repository is actively under development.*
