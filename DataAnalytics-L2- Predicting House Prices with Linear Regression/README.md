# Ames Housing Price Prediction

Watch the project demonstration video here: https://drive.google.com/file/d/1JeE13T4_yVMv1Zk5DXNhdMScTxeAgxi4/view?usp=sharing

## Project Overview

This project develops machine learning models to predict residential house sale prices using the Ames Housing dataset.

The main objective is to explore the factors associated with house prices, prepare the dataset for machine learning, build regression models, and evaluate their predictive performance.

The project uses Python and Scikit-learn to implement Linear Regression and Ridge Regression, with particular attention to missing-value handling, categorical encoding, and preventing data leakage during preprocessing.

## Objectives

- Explore the dataset through Exploratory Data Analysis (EDA).
- Identify potential predictors of house sale prices.
- Investigate and handle missing values.
- Encode categorical variables using One-Hot Encoding.
- Examine relationships between numerical features and sale prices.
- Train and evaluate a Linear Regression model.
- Analyze prediction errors and model coefficients.
- Compare Linear Regression with Ridge Regression.

## Dataset

**Dataset:** Ames Housing Dataset

**Target variable:** `SalePrice`

The dataset contains 1,460 observations and 81 columns, including the target variable.

- 79 predictor features were used for modeling.
- The `Id` column was excluded because it is an identifier rather than a meaningful predictor.
- The target variable represents the actual sale price of each property.

Place the dataset file `train.csv` in the project directory before running the notebook.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Inspected dataset dimensions, data types, and missing values.
- Generated descriptive statistics.
- Examined the distribution of `SalePrice`.
- Investigated relationships between house characteristics and sale prices.

### 2. Feature Selection Discussion

Identified potential predictors based on domain knowledge and their relationship with house prices, including:

- OverallQual
- GrLivArea
- Neighborhood
- GarageCars
- TotalBsmtSF
- YearBuilt
- LotArea

All 79 predictor features were retained for the initial modeling experiments.

### 3. Data Cleaning and Preprocessing

Two missing-value strategies were investigated.

**Experiment A: Standard preprocessing**

- Numerical missing values were imputed using the median.
- Categorical missing values were imputed using the most frequent category.
- Categorical variables were transformed using One-Hot Encoding.

**Experiment B: Meaning-based cleaning**

- Missing categorical values representing the absence of a property feature were assigned an explicit `None` category.
- `LotFrontage` was imputed using neighborhood-level medians learned from the training data, with a training-set median fallback.
- Remaining missing values were handled through preprocessing pipelines.
- Categorical variables were transformed using One-Hot Encoding.

### 4. Correlation Analysis

Created a correlation heatmap to investigate relationships between numerical predictors and `SalePrice`.

The analysis highlighted features such as:

- OverallQual
- GrLivArea
- GarageCars
- GarageArea
- TotalBsmtSF

Potential multicollinearity between predictors was also investigated.

### 5. Train/Test Split

The dataset was divided into:

- Training set: 80% (1,168 observations)
- Testing set: 20% (292 observations)

The same split was used across the experiments to support a fair comparison.

Preprocessing pipelines were fitted using training data to prevent data leakage.

### 6. Model Development

Four models were investigated:

1. Linear Regression — Standard preprocessing.
2. Linear Regression — Meaning-based cleaning.
3. Ridge Regression — Standard preprocessing with numerical feature scaling.
4. Ridge Regression — Meaning-based cleaning with numerical feature scaling.

Ridge Regression was implemented using `alpha=1.0`.

### 7. Model Evaluation

Model performance was evaluated using:

- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Root Mean Squared Error (RMSE):** Measures prediction error on the original price scale.
- **R-squared (R²):** Measures the proportion of target variance explained by the model.

Additional diagnostic analysis included:

- Actual vs. predicted price scatter plots.
- Residual plots.
- Regression coefficient analysis.

## Model Performance

The following results were obtained on the held-out test set:

| Model | RMSE | R² |
|---|---:|---:|
| Linear Regression A | 31,357.16 | 0.8718 |
| Linear Regression B | 31,479.35 | 0.8708 |
| Ridge Regression A | 30,763.36 | 0.8766 |
| Ridge Regression B | 30,738.58 | 0.8768 |

**Best-performing model:** Ridge Regression with meaning-based cleaning (Experiment B).

- RMSE: 30,738.58
- R²: 0.8768

The model achieved an R² score of approximately 87.68% on the test set.

## Key Findings

- OverallQual and GrLivArea showed strong relationships with house sale prices.
- Meaning-based missing-value handling increased the number of transformed features by explicitly representing property-feature absence.
- Meaning-based cleaning did not improve the Linear Regression result on this particular test split.
- Ridge Regression achieved better predictive performance than the corresponding Linear Regression models.
- Ridge Regression with meaning-based cleaning achieved the lowest RMSE, although its improvement over standard Ridge preprocessing was small.

## Limitations

- Model evaluation was based on a single 80/20 train/test split.
- Results may vary with different data splits.
- Coefficients describe model associations and should not be interpreted as causal effects.
- Further validation, such as cross-validation and additional model comparisons, could provide stronger evidence of generalization performance.

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Place `train.csv` in the project directory.
4. Open the notebook:

```bash
jupyter notebook
```

5. Open `House_Price_Prediction_Cleaned.ipynb`.
6. Select **Kernel → Restart Kernel and Run All Cells**.

## Conclusion

This project demonstrates an end-to-end house price prediction workflow, from exploratory data analysis and data preprocessing to regression modeling, evaluation, and interpretation.

The experiments highlight the importance of understanding missing values, preventing data leakage, and evaluating alternative modeling approaches.

Ridge Regression with meaning-based cleaning achieved the best result among the four models evaluated on the selected test set.