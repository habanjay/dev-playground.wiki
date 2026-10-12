# 🧭 Data-Driven Decision Making

![Machine learning workflow from data preparation through model monitoring](assets/machine-learning-workflow.svg)

Data-driven decision making turns evidence into action. It helps organizations ask the right questions, compare options under uncertainty, and choose a path based on measurable outcomes instead of intuition alone.

This is not just about collecting more metrics. It is about creating a repeatable process for making decisions that are visible, testable, and aligned with business value.

## 🏭 Real-World Scenario: Expanding Same-Day Delivery

A regional retailer, Northstar Commerce, is considering whether to offer same-day delivery in two cities. The operations team has historical fulfillment data, customer demand by neighborhood, and cost estimates from different delivery partners. The decision is not simply whether the team has enough data; it is whether the data supports a resilient investment and a realistic operating plan.

This is a common business question: the evidence is strong enough to compare options, but not so perfect that the decision becomes automatic. A useful decision process makes assumptions explicit, reduces noise, and separates valuable signals from artifacts of seasonality, staffing, or incomplete measurements.

## 📊 Data-inspired, Data-informed, and Data-driven

| Level | Typical question | Evidence style | Example |
| --- | --- | --- | --- |
| **Data-inspired** | What opportunities are worth exploring? | Exploratory trends and pattern spotting | Identify neighborhoods where online demand is rising faster than forecast |
| **Data-informed** | What trade-offs matter most? | Analysis and comparison | Compare service cost against conversion lift and delivery reliability |
| **Data-driven** | What action should we take? | Explicit criteria, models, and thresholds | Launch same-day delivery only where forecasted gross margin exceeds the target |

Data-inspired work is best for strategy and discovery. It helps teams identify emerging patterns and question assumptions early. Data-informed decisions are useful when leaders need team discussion grounded in evidence but still need business judgment. Data-driven decisions are strongest when the team can define a clear metric, compare alternatives, and act repeatedly with accountability.

## 🔄 A practical decision workflow

1. **Frame the decision.** Define the objective, the stakeholders, the decision owner, and the risk of acting poorly.
2. **Define success.** Choose a measurable outcome such as revenue, conversion, cost reduction, service level, or retention.
3. **Collect evidence.** Use historical data, experiments, customer feedback, and operational constraints.
4. **Evaluate options.** Compare alternatives while clarifying assumptions, uncertainty, and dependencies.
5. **Decide and act.** Document the chosen threshold and expected impact.
6. **Monitor and learn.** Measure results after the decision and refine the reasoning as new evidence appears.

This workflow parallels the lifecycle used in analytics and machine learning, but the goal is broader than prediction alone. Good decision-making requires context, a clear metric, and a review loop that updates the plan as reality changes.

## 🧮 Example: weighted scoring for a launch decision

The following example scores two cities using demand, margin, and delivery risk. It is a simple model for comparing options before a final business decision.

```python
cities = {
    "Seattle": {"demand": 88, "margin": 74, "risk": 34},
    "Denver": {"demand": 70, "margin": 82, "risk": 48},
}

weights = {"demand": 0.45, "margin": 0.35, "risk": 0.20}

def score(city):
    data = cities[city]
    return (
        data["demand"] * weights["demand"]
        + data["margin"] * weights["margin"]
        + (100 - data["risk"]) * weights["risk"]
    )

for city in cities:
    print(f"{city}: {score(city):.1f}")
```

This code is not a substitute for judgment. It makes the trade-offs visible: demand may be strongest in one city, while margin and delivery risk favor another. Teams should review the assumptions, test the model against recent data, and ensure the decision threshold still matches business reality.

## 🧭 Common frameworks

Several frameworks help teams structure decision-making more clearly:

- **BADIR**: A business problem is framed, analyzed, designed, implemented, and reviewed.
- **Analytic Hierarchy Process (AHP)**: Useful for comparing multiple options against several criteria.
- **Goal programming**: Helps optimize a plan when goals compete, such as margin, customer experience, and speed.
- **Porter’s Five Forces**: Helps assess competitive pressure and market dynamics.
- **CRISP-DM**: A common lifecycle for analytics and data science work.

A team may use forecasting to estimate outcomes, AHP to rank options, or scenario planning to stress-test risk. The right framework depends on the decision horizon and on how much uncertainty the business can absorb.

## ✅ Decision quality depends on governance, not just data

Data-driven decision making becomes unreliable when metrics are poorly defined, missing, or biased. Common issues include:

- using lagging indicators when leaders need leading signals
- optimizing one KPI while ignoring customer trust or service cost
- basing a decision on stale data that no longer reflects current operations
- treating a model output as fact without validating assumptions

Strong governance means clarifying the decision owner, documenting assumptions, and reviewing results after execution. That practice keeps teams honest and makes improvement possible over time.

## Related Pages

- [Machine Learning Concepts](Machine-Learning-Concepts)
- [Machine Learning Data Prep](Machine-Learning-Data-Prep)
- [Performance](Performance)
- [Testing and Quality](Testing-Quality)