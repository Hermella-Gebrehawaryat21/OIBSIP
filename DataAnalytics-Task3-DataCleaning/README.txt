OIBSIP - DATA ANALYTICS
TASK 3: DATA CLEANING

Watch the project demonstration video here: https://drive.google.com/file/d/1FutNpazk8nlBFf3x34ZuJ8j9hsLl-5FO/view?usp=sharing

PROJECT OVERVIEW

This project focuses on data cleaning and quality assessment using the Titanic passenger dataset. The main objective is to identify data quality issues, apply appropriate cleaning techniques, and prepare a clean dataset for further analysis.

The project was completed using Python in Jupyter Notebook.

DATASET INFORMATION

Dataset Name: Titanic-Dataset.csv
Original Records: 891 rows
Original Columns: 12
Final Records: 891 rows
Final Columns: 11
Cleaned Dataset: Titanic_cleaned.csv

TOOLS AND TECHNOLOGIES

- Python
- Jupyter Notebook
- Pandas
- NumPy

DATA CLEANING PROCESS

1. DATA QUALITY ASSESSMENT

- Inspected the dataset structure and data types.
- Generated a data quality report.
- Identified missing values and checked duplicate records.
- Investigated numerical ranges and potential value anomalies.
- Validated important values in selected columns.

2. MISSING VALUE TREATMENT

- Age: Filled 177 missing values using median imputation (28).
- Cabin: Removed the column because approximately 77.1% of its values were missing.
- Embarked: Filled 2 missing values using mode imputation (S).

3. DUPLICATE REMOVAL

- Checked for duplicate records.
- No duplicate rows were identified.

4. DATA STANDARDIZATION

- Inspected categorical values for inconsistent formatting and unnecessary whitespace.
- No standardization changes were required.

5. OUTLIER INVESTIGATION

- Used the Interquartile Range (IQR) method to investigate potential outliers.
- Examined Age, Fare, SibSp, and Parch.
- Retained unusual values because they were considered plausible and there was insufficient evidence that they were incorrect.
- No outlier capping or removal was performed.

6. DATA TYPE VALIDATION

- Reviewed the data types of all remaining columns.
- Confirmed that the existing data types were appropriate.
- No data type conversions were required.

BEFORE AND AFTER CLEANING SUMMARY

                         BEFORE       AFTER
Number of Rows:           891          891
Number of Columns:         12           11
Missing Values:           866            0
Duplicate Rows:             0            0

FINAL OUTPUT

The cleaned dataset was exported as Titanic_cleaned.csv.

The exported file was reloaded to verify its dimensions, missing values, and duplicate records.

PROJECT FILES

- Titanic-Dataset.csv: Original dataset.
- Titanic_cleaned.csv: Cleaned dataset.
- DataCleaning.ipynb: Jupyter Notebook containing the data cleaning process.
- README.txt: Project documentation.

CONCLUSION

This project demonstrates a systematic data cleaning workflow, including data quality assessment, missing value treatment, duplicate checking, data standardization, outlier investigation, and data type validation.

The final dataset contains 891 rows and 11 columns, with no missing values or duplicate records. The original passenger records were preserved while the identified data quality issues were addressed.


OIBSIP - DATA ANALYTICS
