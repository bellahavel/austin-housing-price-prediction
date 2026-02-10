# Austin Housing Price Prediction

[![Python](https://img.shields.io/badge/Python-3.14.0-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-1.x-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

Predict Austin, TX home prices using real listing data and compare linear vs nonlinear regression models.

## Project Overview

The goal of this project is to predict housing prices in Austin, Texas using publicly available real estate data. By analyzing property characteristics such as square footage, number of bedrooms, and geographic location, this project evaluates how well regression and machine learning models explain variation in home prices.

This project serves as an end-to-end data science workflow, emphasizing data cleaning, exploratory data analysis (EDA), interpretable modeling, and a comparison between linear and nonlinear approaches.

---

## Dataset

The dataset contains residential housing listings from the Austin, TX area. Each observation represents a single property with various features describing the home and its location.

**Key features include:**

- Sale price
- Living area square footage
- Lot size
- Number of bedrooms
- Number of bathrooms
- Year built
- Zip code
- Latitude and longitude

The raw dataset is stored in `data/raw.csv`, and the cleaned dataset used for modeling is saved as `data/cleaned.csv`. The cleaned file excludes derived features like `log_price`.

---

## Data Source and License

Source: [Austin Housing Prices (Kaggle)](https://www.kaggle.com/datasets/ericpierce/austinhousingprices)  
License: See the dataset page for usage terms.

The raw listings file is included in this repository as `data/raw.csv`. The original data source and license are not documented in the repo yet. If you know the source, add a link and license terms here to make reuse clear.

---

## How to Run

1. Create and activate a virtual environment (optional but recommended).
2. Reproducibility: tested with Python 3.14.0.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run notebooks in order: `notebooks/01_eda.ipynb`, `notebooks/02_cleaning.ipynb`, `notebooks/03_modeling.ipynb`.

---

## Data Cleaning and Preparation

Data cleaning and preparation were performed to create a concise and interpretable modeling dataset. The cleaning process includes:

- Selecting a subset of relevant features
- Renaming columns for clarity and consistency
- Handling missing values
- Light outlier handling to reduce the influence of extreme observations

All data cleaning steps are documented in `02_cleaning.ipynb`.

---

## Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand the structure and behavior of the data before modeling. The EDA process focused on:

- Examining the distribution of housing prices
- Analyzing relationships between price and key features
- Identifying outliers and potential data quality issues

Visualizations include histograms and scatter plots illustrating relationships between price, living area, and other property characteristics. All EDA is documented in `01_eda.ipynb`.

---

## Modeling Approach

The project applies supervised learning techniques for regression and evaluates multiple models of increasing complexity.

The modeling pipeline includes:

- A baseline model that predicts the mean housing price
- Linear regression
- Regularized regression using Ridge and Lasso
- A nonlinear Random Forest regression model

Model performance is evaluated using:

- Root Mean Squared Error (RMSE)
- R² score
- Performance comparison on a held-out test set

A log transformation is applied to housing prices during modeling to address right-skewness and stabilize variance.

---

## Mathematical Perspective

From an applied mathematics perspective, the linear models are formulated as a least squares regression problem with:

- Feature matrix \( X \)
- Target vector \( y \)

Regularization techniques (L1 and L2 penalties) are used to control model complexity and mitigate multicollinearity. The Random Forest model extends this framework by capturing nonlinear relationships and feature interactions.

---

## Results

**Results snapshot (test set, log-price):**

| Model | RMSE (log price) | R² |
| --- | --- |
| Baseline (mean) | 0.538 | — |
| Linear Regression | 0.379 | 0.504 |
| Ridge | 0.379 | 0.504 |
| Lasso | 0.379 | 0.504 |
| Random Forest | 0.283 | 0.723 |

![Model performance](assets/results.svg)

Linear regression significantly improves performance over the baseline model, achieving an R² of approximately **0.50**. Ridge and Lasso regression yield nearly identical results, indicating limited overfitting and moderate feature correlation.

The Random Forest model achieves the strongest performance, with an R² exceeding **0.70**, demonstrating that housing prices contain meaningful nonlinear structure that linear models cannot fully capture.

Feature importance analysis from the Random Forest model identifies living area square footage and geographic location (latitude and longitude) as the most influential predictors of housing prices, reinforcing the importance of size and location over simpler features such as bedroom count.

---

## Key Takeaways

- A baseline model provides an essential benchmark for evaluating predictive performance.
- Linear regression models explain approximately half of the variance in housing prices using basic property and location features.
- Regularized linear models perform similarly to standard linear regression, suggesting limited overfitting.
- A Random Forest model substantially improves predictive performance by capturing nonlinear relationships and feature interactions.
- Living area and geographic location are the most influential predictors of housing prices.
- The project highlights the tradeoff between interpretability and predictive accuracy when comparing linear and nonlinear models.

---

## Future Work

Potential extensions of this project include:

- Improved handling of categorical features such as zip codes
- Cross-validation and hyperparameter tuning
- Error analysis by neighborhood or price range
- Conversion of predictions back to dollar values for interpretability
- Exploration of gradient boosting or time-based price modeling

---

## Technologies Used

- Python
- Pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn

---

## Project Structure

```text
austin-housing-price-prediction/
├── data/
│   ├── raw.csv
│   └── cleaned.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_cleaning.ipynb
│   └── 03_modeling.ipynb
├── README.md
└── requirements.txt
```
