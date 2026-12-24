# SWYNEX Technologies \- Bioinformatics Internship

## Task 01: Select Licensed Dataset

### 1\. Project Overview

This project demonstrates a basic gene expression data quality assessment and validation workflow using a synthetic practice dataset supplied for the SWYNEX Bioinformatics Internship.

### 2\. Data Provenance

Source: practice-data.csv supplied by SWYNEX Technologies&nbsp;

Purpose: Educational internship practice&nbsp;

Dataset type: Synthetic / fictional data&nbsp;

Records: 160&nbsp;

Columns: 5

No external biological dataset was used. No real patient or clinical information was processed.

No separate licence document or specific licence terms were provided in the supplied materials.

SWYNEX Technologies explicitly confirmed that the supplied synthetic practice dataset, data dictionary, validation template and derived validation files may be uploaded to a public GitHub repository for educational practice purposes.

### 3\. Dataset Description

| Field | Description |
| :---- | :---- |
| sample\_id | Synthetic sample identifier |
| gene\_id | Synthetic gene identifier |
| condition | Fictional condition label |
| raw\_count | Fictional raw count value |
| library\_size | Fictional library size value |

### 4\. Tools and Software Versions

- Google Colab  
- Python 3.13.18  
- Pandas 2.2.3  
- NumPy 2.4.6

### 5\. Workflow

1. Loaded the supplied practice-data.csv file.  
2. Examined dataset structure and data types.  
3. Checked for missing values.  
4. Read the supplied data dictionary.  
5. Created a separate working copy.  
6. Implemented data validation rules.  
7. Performed four validation tests.  
8. Saved the completed validation report.

### 6\. Validation Rules

R1: Empty datasets are rejected.&nbsp;

R2: Missing raw\_count values are flagged and not automatically replaced.

R5: Negative raw\_count values are flagged.

Note: The non-negative raw\_count rule is a project validation assumption, not an explicit rule in the supplied data dictionary.

### 7\. Validation Results

Four validation tests were performed to assess the quality and consistency of the dataset.

| Test ID | Test Case | Expected Result | Observed Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| T01 | Normal input | 160 rows, 5 columns, 0 missing cells | 160 rows, 5 columns, 0 missing cells; no problems detected | PASS |
| T02 | Missing raw\_count | Missing value flagged and not automatically filled | R2 flagged SAMPLE-0005; missing value remained NaN | PASS |
| T03 | Negative raw\_count | Negative count flagged | R5 flagged SAMPLE-0003 with raw\_count \= \-5 | PASS |
| T04 | Empty input | No data rows reported without crashing | R1 reported no data rows; 0 rows | PASS |

**Validation Summary:**

- Total test cases: 4  
- Passed test cases: 4  
- Failed test cases: 0

All four validation scenarios produced their expected observed outcomes.

Detailed validation evidence is available in:

- completed-validation-4-tests.csv  
- completed-validation-4-tests.xlsx

### 7.1 Validation Evidence

| Test ID | Evidence |
| :---- | :---- |
| T01 | Colab output: Normal input check |
| T02 | Colab output: Missing value check; before and after count \= 1 |
| T03 | Colab output: Negative count check |
| T04 | Colab output: Empty input check |

### 8\. Additional Data Quality Inspection

Additional data-quality checks were performed on the original working dataset to assess its consistency and structure.

#### Inspection Results

| Inspection Check | Observed Result |
| :---- | ----: |
| Total duplicate rows | 0 |
| Duplicate sample-gene combinations | 0 |
| Negative raw counts | 0 |
| Zero or negative library sizes | 0 |

#### Condition Group Distribution

| Condition | Number of Records |
| :---- | ----: |
| Control | 85 |
| Comparison | 75 |
| Total | 160 |

#### Data Types

| Field | Data Type |
| :---- | :---- |
| sample\_id | object (text) |
| gene\_id | object (text) |
| condition | object (text) |
| raw\_count | int64 |
| library\_size | int64 |

#### Inspection Summary

- No duplicate rows were detected.  
- No duplicate sample-gene combinations were detected.  
- No negative raw counts were detected.  
- No zero or negative library sizes were detected.  
- Both condition groups were present in the dataset.  
- Identifier and condition fields were stored as text, while count and library-size fields were stored as integers.

These checks indicate that the supplied dataset passed the additional structural and consistency inspections. They do not establish biological or experimental validity.

### 9\. Assumptions

- The supplied practice dataset contains fictional data.  
- sample\_id and gene\_id must remain text fields.  
- raw\_count values should not be negative.  
- Missing values must not be silently replaced.  
- Original data must remain unchanged.

### 10\. Limitations

- The dataset is synthetic and not real experimental data.  
- No biological conclusions or differential expression claims are made.  
- No independent licence document was supplied.  
- Validation does not establish clinical or experimental validity.

### 11\. Output Files

- practice-data.csv  
- data-dictionary.csv  
- validation-template.csv  
- working-practice-data.csv  
- completed-validation-4-tests.csv  
- completed-validation-4-tests.xlsx  
- SWYNEX\_Task01\_Gene\_Expression.ipynb  
- Validation evidence screenshots (05\_Evidence/)  
- README.md

### 12\. How to Reproduce the Project

1. Open the Google Colab notebook.  
2. Upload the supplied project input files:  
   - practice-data.csv  
   - data-dictionary.csv  
   - validation-template.csv  
3. Import Pandas and NumPy.  
4. Load the dataset using pandas.read\_csv().  
5. Execute the data inspection and validation cells.  
6. Review the validation results.  
7. Export the completed validation report.

### 13\. Project Scope

This is a simulated educational data-quality assessment project. It does not represent a real gene expression experiment or clinical study.

### 14\. Dataset Licence and Permissions

The dataset was supplied by SWYNEX Technologies for internship practice. No separate licence document or specific licence terms were provided in the supplied materials.

SWYNEX Technologies explicitly confirmed that the supplied synthetic practice dataset, data dictionary, validation template and derived validation files may be uploaded to a public GitHub repository for educational practice purposes.

&nbsp;