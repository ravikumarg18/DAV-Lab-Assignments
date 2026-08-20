# CS4503 – Data Analytics and Visualization Lab

A GitHub-ready collection of laboratory experiments for **CS4503: Data Analytics and Visualization**.

## Experiments

### 1. Installation and Exploration
- NumPy
- SciPy
- Jupyter
- Statsmodels
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Bokeh

### 2. Data Handling and Analysis
- NumPy operations and array manipulations
- Pandas DataFrame operations
- Reading CSV/text, Excel and web data
- Descriptive analytics using the Iris dataset

### 3. Statistical Analysis Using Diabetes Datasets
- Univariate analysis
- Bivariate linear and logistic regression
- Multiple regression
- UCI vs Pima comparison

### 4. Data Visualization and Hypothesis Testing
- Normal curves
- Z-test
- T-test
- ANOVA

### 5. Model Building and Validation
- Linear model validation
- Logistic model validation
- Time-series analysis and ARIMA forecasting

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Datasets

Place the lab-manual datasets in the corresponding `datasets/` folders:

- `uci_diabetes.csv`
- `pima_diabetes.csv`
- `diabetes9.csv`
- `iris_dataset.csv` (optional; the Iris notebook has a Seaborn fallback)
- `data.csv`
- `Google_data.csv`
- `data.xlsx`

The notebooks use relative paths so that they can be run from the repository.

## Notes

The notebooks are organized to follow the categories and sub-experiments in the supplied CS4503 lab manual. Some manual examples use fixed output values; this repository calculates results when the corresponding datasets are present.
