# 📊 Statistics and Probability for Machine Learning

![Normal and right-skewed distributions illustrate variation and the effect of extreme observations](assets/statistics-probability-overview.svg)

Statistics and probability help machine-learning teams understand data, quantify uncertainty, test claims, and assess relationships between variables. They provide tools for deciding whether a pattern is meaningful and whether a model is likely to generalize beyond the examples used to build it.

## 🚚 Real-World Scenario: Evaluating a Fulfillment Change

An e-commerce fulfillment team introduces a revised packing workflow at a subset of warehouses. The team wants to know whether the change reduces delivery time without increasing late shipments. It can compare historical measurements, estimate how much delivery times vary, test the difference between workflows, and model delivery time using factors such as route distance and parcel weight.

The analysis should distinguish evidence from certainty. A statistical result can quantify uncertainty under stated assumptions, but it cannot correct biased assignment, unreliable measurements, or an unclear business objective.

## Describing a Dataset

Descriptive statistics summarize observed data before a team draws conclusions or trains a model. They are useful for finding unusual values, understanding feature scales, and identifying data-quality questions.

### Frequency and central tendency

- **Frequency** counts how often values or categories occur. A frequency table can reveal an unexpected category or a rare target class.
- **Mean** is the arithmetic average. It uses every value, so extreme observations can move it substantially.
- **Median** is the middle value after sorting. It is more resistant to extreme values than the mean.
- **Mode** is the most frequent value and can be useful for categorical as well as numeric data.

For delivery times with a few unusually long disruptions, compare the mean with the median instead of relying on one summary alone.

### Dispersion and distribution shape

- **Range** is the maximum minus the minimum; it is easy to interpret but depends only on two observations.
- **Variance** measures squared deviations from the mean. **Standard deviation** is its square root and is expressed in the original units.
- **Interquartile range (IQR)** is the 75th percentile minus the 25th percentile. It describes the spread of the middle half of the observations and is less sensitive to extremes.
- **Skewness** describes asymmetry. Positive skew often has a long right tail, so the mean may exceed the median.
- **Kurtosis** describes tail behavior relative to a reference distribution. Libraries differ in whether they report raw or excess kurtosis; for example, excess kurtosis is zero for a normal distribution.

An extreme value is a prompt to investigate, not an automatic reason to delete a record. It may be a recording error, a genuine operational disruption, or an important case the model must learn to handle.

## Probability and Distributions

Probability assigns a value from 0 to 1 to an event, representing its likelihood under a specified model or process. **Conditional probability** describes the likelihood of one event given another. This matters when, for example, estimating the probability of a late delivery among shipments from a particular warehouse or during a peak period.

A probability distribution describes the possible values of a random variable and their probabilities. Common examples include:

| Distribution | Typical use |
| --- | --- |
| **Bernoulli** | One binary outcome, such as whether a shipment is late |
| **Binomial** | Number of successes across a fixed number of independent binary trials |
| **Poisson** | Event counts in a fixed interval when events occur at a roughly stable rate |
| **Normal (Gaussian)** | Continuous measurements that are approximately symmetric and bell-shaped |

For a normal distribution, the mean sets the center and the standard deviation sets the scale. The empirical rule is a useful approximation when data is reasonably normal: about 68%, 95%, and 99.7% of values fall within one, two, and three standard deviations of the mean, respectively. Real operational data can be skewed or heavy-tailed, so check the data rather than assuming normality.

The **central limit theorem** explains why, under suitable conditions, the sampling distribution of a sample mean tends toward normality as sample size grows. It concerns the distribution of sample means, not a guarantee that the underlying observations themselves are normally distributed.

## Hypothesis Testing

Hypothesis testing provides a procedure for evaluating a claim using sample data:

1. Define a **null hypothesis** (often no difference) and an **alternative hypothesis** (the effect or difference of interest).
2. Select a test and significance level before examining results. The choice depends on the outcome type, study design, and assumptions.
3. Calculate a test statistic and **p-value**. The p-value is the probability, assuming the null hypothesis and test assumptions hold, of observing a result at least as extreme as the one measured.
4. Compare the p-value with the chosen significance level. If it is below that threshold, reject the null hypothesis; otherwise, fail to reject it.
5. Report the estimated effect and a confidence interval alongside the test result.

A p-value is not the probability that the null hypothesis is true, and a small p-value does not measure the size or business importance of an effect. **Type I error** is rejecting a true null hypothesis; **Type II error** is failing to reject a false one. Sample size, variability, effect size, and the cost of each error should inform the analysis. Repeating many tests also increases the chance of false positives, so account for multiple comparisons when appropriate.

### Choosing a t-test

A t-test compares means when its assumptions are appropriate. The test concerns a numeric outcome; binary outcomes such as `late_delivery` generally call for a proportion-based method instead.

| Study design | Typical test |
| --- | --- |
| One sample compared with a specified reference mean | One-sample t-test |
| Two independent groups | Welch's two-sample t-test; it does not require equal group variances |
| Measurements paired by unit, such as the same warehouse before and after a change | Paired t-test on within-pair differences |

Check independence and the shape of the data, especially for small samples. If observations are paired, analyze the differences rather than treating the groups as independent. Statistical significance alone does not establish that a change is operationally worthwhile.

## Regression and Relationships

Regression models a relationship between an outcome and one or more predictors. In simple linear regression, the model has the form:

```text
delivery_hours = intercept + slope × distance_km + residual
```

The slope estimates the expected change in the outcome associated with a one-unit change in the predictor, under the model. Multiple regression includes additional predictors, such as parcel weight or workflow. A coefficient describes an association conditional on the other included predictors; by itself, it does not show that a predictor caused the outcome.

Ordinary least squares (OLS) estimates coefficients by minimizing the sum of squared residuals. When interpreting a fit:

- **R²** describes the fraction of observed outcome variance explained by the fitted model on the evaluated data. A high R² does not prove causality or guarantee accurate predictions on new data.
- **Adjusted R²** accounts for the number of predictors and can help compare models fitted to the same outcome and dataset.
- Coefficient estimates, confidence intervals, and p-values help describe uncertainty under the model assumptions. Inspect residuals and validate predictions on held-out data as well.

Linear regression inference relies on assumptions such as an appropriately specified relationship, independent errors, and stable error variance; normal residuals are relevant to common small-sample inference. For prediction, use a split or cross-validation strategy that reflects how the model will encounter future data. For time-dependent fulfillment records, split chronologically to avoid training on information from the future.

## Python Example: Compare Workflows and Fit a Regression

The example uses `pandas`, `scipy`, and `statsmodels`. The input CSV contains one row per shipment with `workflow`, `delivery_hours`, `distance_km`, and `parcel_weight_kg` columns. The workflow comparison assumes shipments were assigned independently; if each warehouse contributes matched before-and-after observations, use a paired analysis instead.

```python
import pandas as pd
from scipy.stats import ttest_ind
import statsmodels.formula.api as smf

shipments = pd.read_csv("fulfillment-history.csv")

print(
    shipments.groupby("workflow")["delivery_hours"]
    .agg(["count", "mean", "median", "std"])
)

standard = shipments.loc[
    shipments["workflow"] == "standard", "delivery_hours"
].dropna()
revised = shipments.loc[
    shipments["workflow"] == "revised", "delivery_hours"
].dropna()

test = ttest_ind(revised, standard, equal_var=False)
print(f"Welch t-test: statistic={test.statistic:.3f}, p-value={test.pvalue:.4g}")

model = smf.ols(
    "delivery_hours ~ distance_km + parcel_weight_kg + C(workflow)",
    data=shipments,
).fit()
print(model.summary())
```

The t-test evaluates evidence for a difference in average delivery time between the two independent groups. The regression estimates associations with distance, weight, and workflow in the same model. Review group sizes, missingness, the estimated differences and uncertainty, and model diagnostics before making an operational decision; do not interpret a p-value as proof that the revised workflow caused an improvement.

## Practical Checklist

- Inspect counts, missing values, units, summary statistics, and distributions before modeling.
- Investigate outliers in their operational context; do not remove valid rare events automatically.
- Define the outcome, comparison, and decision threshold before testing.
- Match the statistical method to the measurement scale and study design.
- Report effect sizes and uncertainty, not only p-values or R².
- Separate model fitting from evaluation, prevent data leakage, and validate on representative data.

## Related Pages

- [Machine Learning Concepts](Machine-Learning-Concepts)
- [Machine Learning Data Prep](Machine-Learning-Data-Prep)
- [Data-Driven Decision Making](Machine-Learning-Data-Decision-Making)
- [Performance](Performance)
- [Testing and Quality](Testing-Quality)
