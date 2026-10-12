# 🤖 Machine Learning Concepts

![Machine learning workflow from data preparation through model monitoring](assets/machine-learning-workflow.svg)

Machine learning (ML) uses data to fit a model that can make predictions or support decisions on new examples. Rather than encoding every decision as a hand-written rule, a team defines an outcome, provides relevant data, and evaluates whether a learned model performs reliably enough for the intended use.

ML is one area within artificial intelligence (AI). It is most useful when a task has a measurable objective and representative examples, and where rules alone are difficult to maintain or do not capture the patterns in the data.

## 🛒 Real-World Scenario: Predicting Late E-commerce Shipments

An e-commerce fulfillment team wants to identify orders at risk of missing their delivery commitment. Historical shipments can provide examples: order and warehouse details are inputs, while whether an order missed its service-level target is the outcome.

The model can help the team prioritize review or adjust fulfillment plans. It should not be treated as a guarantee: operational staff need a clear action to take, and the system should be monitored as warehouse conditions and delivery patterns change.

## Core Concepts

- **Example:** One observed case, such as a shipment and its outcome.
- **Feature:** An input value used by a model, such as distance, item count, or warehouse backlog.
- **Label or target:** The known outcome the model is trained to predict, such as `missed_sla`.
- **Model:** The learned relationship between input features and an output.
- **Training:** Fitting a model to examples so it can capture patterns in the data.
- **Inference:** Applying the fitted model to new examples.

### Learning approaches

| Approach | Training signal | Common tasks | Fulfillment example |
| --- | --- | --- | --- |
| **Supervised learning** | Labeled examples | Classification and regression | Classify whether an order will be late, or estimate delivery time |
| **Unsupervised learning** | Input data without outcome labels | Clustering, association, and dimensionality reduction | Group orders with similar fulfillment characteristics |
| **Reinforcement learning** | Rewards or penalties for actions | Sequential decision-making | Learn a dispatch policy through feedback from an environment |

**Classification** predicts a category, such as late or on time. **Regression** predicts a numeric value, such as delivery duration. These tasks need different evaluation measures and should be framed around the decision the prediction will inform.

## From Rules to Learned Models

Rule-based systems encode conditions directly, for example, “flag an order if the warehouse backlog exceeds a threshold.” They are often effective when requirements are stable and the rules are known. ML can be useful when patterns involve many interacting signals or change over time, but it requires representative data, ongoing evaluation, and operational oversight.

Traditional ML workflows often rely on people to select or construct useful features. Deep learning models can learn representations from data such as images, text, and audio, but generally require more data and compute. The choice depends on the task, data quality, operational constraints, and measured performance—not on model complexity alone.

## A Practical ML Workflow

1. **Frame the problem.** Define the decision, prediction target, intended user, and success measure. Confirm that acting on a prediction can improve an outcome.
2. **Collect and understand data.** Check coverage, missing values, label quality, class balance, and whether the examples reflect the intended production setting.
3. **Create a baseline.** Start with a simple rule or model so that more complex approaches have a meaningful comparison.
4. **Split data carefully.** Keep training data separate from validation and test data. For time-dependent problems, split chronologically. Prevent information from the future or target from leaking into model features.
5. **Prepare features and train.** Fit preprocessing steps using training data only, then use the same fitted steps at inference time.
6. **Evaluate against the decision.** Select metrics that reflect the cost of errors. For late-shipment alerts, recall measures how many late orders are caught, while precision measures how many alerts are actually late.
7. **Deploy and monitor.** Track model quality, data changes, latency, and the operational impact of predictions. Define when to investigate, retrain, or fall back to a known process.

## Example: Classifying Fulfillment Risk

This scikit-learn example trains a binary classifier from historical shipment records. It holds out test data before fitting preprocessing and reports precision, recall, and F1 so the team can assess the trade-off between missed late orders and unnecessary alerts.

```python
import pandas as pd
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

orders = pd.read_csv("fulfillment-history.csv")
features = ["distance_km", "items_count", "warehouse_backlog"]
X = orders[features]
y = orders["missed_sla"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

model = make_pipeline(
    SimpleImputer(strategy="median"),
    StandardScaler(),
    LogisticRegression(max_iter=1000),
)
model.fit(X_train, y_train)

predictions = model.predict(X_test)
print(classification_report(y_test, predictions))
```

The data file is expected to contain the listed feature columns and a binary `missed_sla` target. This is a starting point, not a production-ready model: validate the label definition, compare against a baseline, tune the decision threshold using validation data, and evaluate on data representative of real deployment.

## Data Types and Representation

Text, images, and speech need to be represented in a form a model can process. Text may be tokenized or converted into numeric representations; image models can learn spatial patterns from pixel data; speech systems work with audio signals or derived representations. Preprocessing must be consistent between training and inference, and should not accidentally expose information unavailable when a real prediction is made.

## Common Risks

- **Overfitting:** The model performs well on training examples but poorly on new data. Use held-out evaluation and prefer models that generalize.
- **Data leakage:** Training or evaluation uses information that would not be available at prediction time, creating misleading results.
- **Unrepresentative data:** Missing groups, changed processes, or biased labels can make predictions unreliable for some cases.
- **Misleading metrics:** A high accuracy score can hide poor performance on a rare but important class. Choose metrics based on the consequences of false positives and false negatives.
- **Model drift:** Input patterns or the relationship between inputs and outcomes can change after deployment. Monitor outcomes and define a review or retraining process.

## Related Pages

- [Fundamentals](Fundamentals)
- [Machine Learning Data Prep](Machine-Learning-Data-Prep)
- [Data-Driven Decision Making](Machine-Learning-Data-Decision-Making)
- [Performance](Performance)
