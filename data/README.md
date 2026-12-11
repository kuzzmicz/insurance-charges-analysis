
# Dataset Documentation

## 1. Dataset Overview

| Attribute | Description |
|---|---|
| Local filename | insurance.csv |
| File format | CSV |
| Preliminary record count | 2,772 |
| Number of variables | 7 |
| Domain | Medical insurance costs |
| Research task | Exploratory analysis and regression |
| Source verification | In progress |

## 2. Data Provenance

The dataset was initially obtained in the context of an IBM
Data Analysis with Python educational project.

A potentially related dataset is the Medical Cost Personal
Dataset, available on Kaggle:

https://www.kaggle.com/mirichoi0218/insurance

The relationship between these datasets has not yet been
established.

Differences in record counts, duplicate records, missing
values, and categorical encoding will be investigated.

## 3. File Integrity

| Attribute | Value |
|---|---|
| File location | data/raw/insurance.csv |
| File size (bytes) | 78536 |
| SHA-256 checksum | 877AD2978003D02D8C58B150FEECBEB6E898A22357F2244336196A4862CC3264 |
| Original file preserved | Yes |

## 4. Preliminary Data Dictionary

The following variable definitions are provisional.
Exact column names, units, and categorical encodings
will be verified during the data understanding stage.

| Variable | Description | Data category | Measurement scale |
|---|---|---|---|
| age | Age of the beneficiary | Numerical, discrete as recorded | Ratio |
| gender / sex | Recorded sex or gender category | Categorical | Nominal |
| bmi | Body mass index | Numerical, continuous | Ratio |
| children / no_of_children | Number of children or dependents | Numerical, discrete | Ratio |
| smoker | Smoking status | Categorical, binary | Nominal |
| region | Geographic region | Categorical | Nominal |
| charges | Individual medical costs billed by insurance | Numerical, continuous | Ratio |

## 5. Known Data Quality Concerns

The preliminary dataset assessment identified:

- 1,424 duplicate rows beyond first occurrences.
- 1,348 distinct rows.
- A duplicate rate of approximately 51.37%.
- 11 potential missing-value markers represented by '?'.

These observations require further verification.

## 6. Research Hypotheses

- DQ-H01: Some records may have been replicated from
  another version of the dataset.
- DQ-H02: Missing values may have been introduced
  for educational purposes.
- DQ-H03: Some records may represent modified versions
  of other observations.
- DQ-H04: Identical rows may represent separate individuals
  with identical recorded characteristics.

These hypotheses are not established findings.

## 7. Data Limitations

The following characteristics remain unverified:

- Original data collection methodology.
- Sampling procedure.
- Observation period.
- Population representativeness.
- Whether the data are real, simulated, or modified.
- Exact monetary units and billing period.
- Reasons for duplicate records and missing values.

## 8. Data Access and Licensing

Redistribution permissions for the exact dataset version
have not yet been verified.

Raw and processed datasets are therefore excluded from
the public Git repository.

## 9. Data Management

- Raw data must remain unchanged.
- All transformations must be performed programmatically.
- Processed data must be stored in data/processed/.
- Data cleaning decisions must be documented.
- File integrity must be verified when reproducing results.
