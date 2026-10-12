# 🧹 Machine Learning Data Preparation

![Machine learning workflow from data preparation through model monitoring](assets/machine-learning-workflow.svg)

Machine learning teams spend much more time preparing data than selecting the final model. A model can only be as reliable as the examples it learns from: duplicate records, inconsistent labels, missing fields, and irrelevant features will distort the result even when the algorithm is well chosen.

This article focuses on the practical work that makes machine learning usable in production: understanding the data, cleaning it, handling edge cases, and selecting the signals that matter.

## 🏭 Real-World Scenario: Improving Forecast Accuracy for a Retail Network

A national retailer, Northstar Commerce, wants to predict which stores are likely to run out of inventory during a holiday promotion. The raw data includes sales history, restock timing, weather, promo calendars, and supplier delays across hundreds of stores. Some records are incomplete, some products are missing category information, and several stores have unusually high sales spikes that are not representative of routine demand.

Before the team can train a forecasting model, they must make sure the signal is trustworthy. Otherwise, the model may learn noise, overreact to outliers, or make biased decisions for a subset of stores.

## Why Data Preparation Matters

A useful model depends on several conditions:

- **Representative data:** Training examples should reflect the conditions seen in production.
- **Consistent schema:** Field names, types, and units must be aligned across sources.
- **Reliable labels:** The target variable must be accurately defined and measured.
- **Relevant features:** The model should use the variables that help explain the outcome, not every available data point.
- **Stable pipelines:** The same cleaning and transformation rules must be used during training and inference.

When any of these fail, a model can appear accurate in a lab and still perform poorly in operational use.

## Common Problems in Raw Data

### Missing values
Missing data can result from partial records, failed integrations, or human entry gaps. Options include:
- dropping rows only when the missing value is not informative enough to keep
- imputing a median, mode, or domain-aware default
- preserving missingness as a signal if the absence itself indicates a risk

### Outliers
Outliers can reflect true events or data quality errors. A single warehouse outage or a one-time promotion may create extreme values. The right response depends on the business context: remove obvious errors, keep valid exceptional events, and verify whether they should influence the model.

### Duplicate and inconsistent records
Customer or product identifiers may be duplicated across systems. Mismatched date formats, case differences, and alias variations can create repeated records that distort counts and relationships.

### Class imbalance
In fraud detection, defect monitoring, and churn prediction, the target class is often rare. A model trained on unbalanced data may prioritize the majority class and miss the high-value minority cases. Oversampling, undersampling, or class-weight tuning are common mitigation strategies.

### Non-representative samples
If training data comes from a specific region, season, or customer segment, the model may generalize poorly. Sampling strategy and evaluation must reflect the real production population.

### Data leakage
Leakage happens when a model sees information that would not be available at prediction time. Examples include target values in the feature set, timestamps that allow future knowledge, or a preprocessing step that uses the full dataset before the split. Leakage can make a model look stronger than it really is.

## A Practical Preparation Workflow

1. **Frame the objective.** Define the problem, target, and success metric.
2. **Inspect the data.** Check schema quality, value ranges, nulls, duplicates, and class distribution.
3. **Clean the data.** Standardize formats, remove duplicates, correct obvious errors, and decide how to handle missing values.
4. **Transform features.** Normalize continuous values, encode categorical fields, and create features that reflect domain behavior.
5. **Reduce unnecessary dimensionality.** Remove redundant or weak signals when the feature space is too large.
6. **Split carefully.** Use train/validation/test splits that preserve the distribution and respect time order where applicable.
7. **Fit and validate.** Train the model using only the training set, then evaluate on held-out data.

## Example: Preparing a Retail Forecasting Dataset

This example uses pandas and scikit-learn to clean a dataset, impute missing values, and build a small pipeline before evaluating a model.

```python
import pandas as pd
from sklearn.impute import SimpleImputer
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LinearRegression

sales = pd.read_csv("retail_sales.csv")

# Features and target
X = sales[["region", "promo_flag", "avg_temp", "inventory_days", "store_size"]]
y = sales["next_week_units_sold"]

# Split before fitting preprocessing
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

numeric_features = ["avg_temp", "inventory_days", "store_size"]
categorical_features = ["region", "promo_flag"]

preprocessor = ColumnTransformer(
    transformers=[
        ("num", SimpleImputer(strategy="median"), numeric_features),
        ("cat", OneHotEncoder(handle_unknown="ignore"), categorical_features),
    ]
)

model = make_pipeline(
    preprocessor,
    LinearRegression()
)

model.fit(X_train, y_train)
score = model.score(X_test, y_test)
print(f"R^2 on held-out data: {score:.3f}")
```

This pipeline handles missing numeric values with medians and converts categorical fields into numerical representations for the regression model. The same preprocessing steps must be applied to future data in the same way; otherwise, the model will see a different input shape than it learned from.

## Feature Selection and Dimensionality Reduction

Not all columns are useful. When a dataset contains many variables, some may be redundant, noisy, or weakly related to the target. Feature selection and dimensionality reduction help reduce complexity and improve interpretability.

Common techniques include:
- removing columns with little variance or low predictive value
- using statistical tests to rank variables
- selecting the smallest set of features that maintains model quality
- reducing correlated features when they do not add independent signal

This is especially valuable when the data includes many operational, marketing, and sensor features, but only a subset meaningfully explains the outcome.

## Data Preparation Is a Product Decision

Good data preparation is not just cleaning—it is a decision about trust. Teams must define how missingness, interruptions, and edge cases affect the business outcome. A robust ML pipeline makes these assumptions explicit and keeps the preparation logic aligned with the production environment.

The result is not just a more accurate model. It is a system that remains understandable, debuggable, and defensible when the business asks why a prediction was made.

## Related Pages

- [Machine Learning Concepts](Machine-Learning-Concepts)
- [Data-Driven Decision Making](Machine-Learning-Data-Decision-Making)
- [Performance](Performance)
- [Testing and Quality](Testing-Quality)
