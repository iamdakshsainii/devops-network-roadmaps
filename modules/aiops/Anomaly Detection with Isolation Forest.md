---
title: "Anomaly Detection with Isolation Forest"
slug: "anomaly-detection-isolation-forest"
tags: "anomaly-detection, isolation-forest, machine-learning, aiops, scikit-learn"
description: "Learn anomaly detection with Isolation Forest - understand how the algorithm works, apply it to real ops metrics, and build a complete anomaly detector from scratch."
primaryKeyword: "anomaly"
---

## Understanding Anomaly Detection and Why It Matters in Ops

### Overview and What You Will Learn

* What an anomaly is in plain language and how it shows up in production systems
* The three types of anomalies and how each one appears in real ops data
* Why simple threshold-based alerting breaks down at scale
* How ML-based anomaly detection solves the problems that rules cannot

### Why This Matters

Every production system generates signals — CPU percentages, response times, memory usage, error rates, request counts. Most of the time these signals are boring and predictable. But occasionally something happens that should not: a server's memory starts climbing at 3am, response times spike for exactly one API endpoint, or disk write latency doubles for no obvious reason. These are anomalies. Finding them before a customer notices is the entire job of an AIOps engineer. If you wait for a human to spot a pattern in a dashboard, you have already lost minutes or hours. The goal is to teach a machine to notice when something is wrong before any threshold is crossed.

### What an Anomaly Actually Is

An anomaly is a data point that is significantly different from what you would normally expect. It is not necessarily bad — an unusually high number of orders during a sale event is an anomaly too — but it is unexpected, and unexpected things deserve attention.

In plain language: if you plot a week of CPU usage and almost every data point clusters between 40% and 60%, a data point sitting at 94% at 2am on a Tuesday is an anomaly. It does not fit the pattern everything else follows.

The key word is context. A CPU at 80% during a scheduled batch job at midnight is normal. The same CPU at 80% on an idle service at 3pm on a Sunday is suspicious. Anomaly detection is not just about the value — it is about whether the value makes sense given everything else going on.

### The Three Types of Anomalies

Production systems produce all three types and you need to recognize each one.

A **point anomaly** is a single data point that stands out from the rest of the data. This is the simplest type. One request that took 45 seconds when all others took under 200 milliseconds. One CPU sample at 98% surrounded by samples at 45%. The value itself is the problem, regardless of what came before or after it.

    Normal CPU readings:  45% 47% 43% 46% 44% 98% 45% 46%
                                                   ^
                                          This single point is the anomaly

A **contextual anomaly** is a data point that looks normal on its own but is suspicious given its context. Traffic of 10,000 requests per minute is perfectly normal during business hours for a large platform. The same 10,000 requests per minute at 4am is deeply suspicious. The value has not changed — the context has. Time of day, day of week, and recent history are all context.

A **collective anomaly** is a group of data points that each look individually normal but are suspicious when considered together. Imagine a service where response time gradually increases by 2ms every minute for three hours. No single data point crosses any threshold. But the steady directional drift — the trend — is the anomaly. Collectively, those hundreds of normal-looking data points are telling you something is wrong.

### Why Threshold-Based Alerting Fails

Set CPU above 85% — alert. Error rate above 1% — alert. This works for a small stable system. It breaks down at scale for three reasons:

**Static thresholds, dynamic systems.** A payment service at 60% CPU during a sale event is fine. The same 60% at 3am Sunday is suspicious. One number cannot represent both.

**Alert fatigue.** Set thresholds too sensitive and you get paged constantly. Raise them to reduce noise and real problems slip through. Either way engineers stop trusting alerts.

**Gradual degradation is invisible.** A connection pool slowly filling over hours, a memory leak growing by 10MB per restart, disk filling at 0.1% per hour — none of these cross any threshold until the moment of failure. ML catches the trend, not just the crash.

### How ML-Based Detection Changes This

Instead of "did this value cross a fixed number", ML asks "is this value consistent with what this metric normally looks like at this time and for this service?" It learns normal from your data, adapts as the system evolves, and catches subtle multivariate patterns no threshold ever could.

Isolation Forest does exactly this — without labeled data, without defining what normal looks like manually.

> 📌 **Remember:** Anomaly detection in ops is not about finding bugs or errors. It is about finding things that do not fit the expected pattern — whatever that pattern happens to be. The ML model learns the pattern from historical data and flags deviations.

---

## Understanding Supervised vs Unsupervised Anomaly Detection

### Overview and What You Will Learn

* What supervised anomaly detection means and when it makes sense
* Why ops data is almost always unlabeled and why that matters
* What unsupervised detection means and why it is the right fit for most ops work
* The two core assumptions behind unsupervised methods
* Simple statistical baselines — Z-score and IQR — and when they are enough
* How to decide which approach to reach for in a given situation

### Why This Matters

Before you can choose the right anomaly detection method, you need to understand the landscape. Isolation Forest is an unsupervised method — it works without labeled data. Understanding why that matters, and what the alternatives look like, will help you make better decisions about when to use it and when a simpler or different approach is more appropriate.

### Supervised Anomaly Detection

In supervised anomaly detection, you have a dataset where every data point is labeled — this one is normal, this one is an anomaly. You train a model on those labeled examples and it learns to classify new data points as normal or anomalous.

This sounds ideal but it has a fundamental practical problem: labeled data for anomalies is almost never available in ops work. To have labeled anomaly data, you need someone to have gone through historical metric data and manually tagged every incident and every false alarm. That almost never happens. Even when you do have labels, anomalies are by definition rare — so the dataset is extremely imbalanced, which creates its own modeling challenges.

Supervised methods make sense when anomalies are well-defined and consistent — fraud detection in banking, for example, where fraudulent transactions follow recognizable patterns and labeled historical data exists. For general infrastructure monitoring, they are rarely practical.

### Why Ops Data Is Almost Always Unlabeled

Think about what you have in a real ops environment. You have weeks or months of Prometheus metric exports. Time-series data with thousands of data points per service per hour. Nobody has gone through and labeled each data point as normal or anomalous. You do not even know which past anomalies were real incidents and which were noise.

This is the reality for almost every ops team. The data exists in abundance but the labels do not. Any anomaly detection approach that requires labeled training data is immediately impractical.

### Unsupervised Anomaly Detection

Unsupervised anomaly detection makes no assumption about labels. It looks at the raw data and uses the structure of the data itself to find things that seem out of place.

Two assumptions underlie all unsupervised methods:

* Anomalies are rare. Most of your data is normal. If 99% of your CPU readings are between 30% and 70%, the model can learn what normal looks like from that majority.
* Anomalies are different. A data point that is anomalous behaves differently from the normal majority in some measurable way — it is farther away, it has different density, or it is harder to fit into the pattern that normal data follows.

These two assumptions hold extremely well for infrastructure monitoring data. Most of the time, your servers are doing normal things. Real anomalies are rare. And when something is genuinely wrong, it usually shows up in the data in a measurable way.

### Statistical Baselines - Z-Score and IQR

Before reaching for a full ML model, it is worth knowing the simpler statistical approaches. They work well for single metrics and are easy to understand and explain.

A **Z-score** measures how many standard deviations a data point is from the mean. A Z-score above 3 or below -3 is conventionally considered anomalous.

```python
import pandas as pd
import numpy as np

## Load metric data
df = pd.read_csv("cpu_metrics.csv")
df["timestamp"] = pd.to_datetime(df["timestamp"])

## Calculate rolling mean and standard deviation
## Window of 60 points = 60 minutes at 1-minute intervals
df["rolling_mean"] = df["cpu_usage"].rolling(window=60).mean()
df["rolling_std"]  = df["cpu_usage"].rolling(window=60).std()

## Z-score: how many standard deviations from the rolling mean
df["z_score"] = (df["cpu_usage"] - df["rolling_mean"]) / df["rolling_std"]

## Flag anything beyond 3 standard deviations
df["is_anomaly"] = df["z_score"].abs() > 3

anomalies = df[df["is_anomaly"] == True]
print(f"Found {len(anomalies)} anomalies")
```

**IQR (Interquartile Range)** is more robust to extreme outliers than Z-score. It defines the normal range as between Q1 - 1.5*IQR and Q3 + 1.5*IQR, where Q1 and Q3 are the 25th and 75th percentiles.

```python
## IQR-based anomaly detection
Q1  = df["cpu_usage"].quantile(0.25)
Q3  = df["cpu_usage"].quantile(0.75)
IQR = Q3 - Q1

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

df["is_anomaly_iqr"] = (
    (df["cpu_usage"] < lower_bound) |
    (df["cpu_usage"] > upper_bound)
)
```

### When Statistical Methods Are Enough

Z-score and IQR work well when you are monitoring a single metric in isolation and the data follows a roughly normal distribution. They are fast, simple, and easy to explain.

They fail when you need to detect anomalies in the combination of multiple metrics. A CPU at 60% is normal. Memory at 85% is normal. Disk I/O at 40% is normal. But all three happening simultaneously on a service that normally runs quiet could be very abnormal. Statistical methods look at one column at a time. Isolation Forest looks at all columns together — which is exactly what makes it powerful for ops data.

| Method | Good For | Struggles With |
| :--- | :--- | :--- |
| Z-score | Single metric, normally distributed | Multiple metrics, non-normal data |
| IQR | Single metric, resistant to outliers | Multiple metrics, temporal patterns |
| Isolation Forest | Multiple metrics, high-dimensional, no labels needed | Very small datasets, clustered anomalies |

---

## Understanding Isolation Forest - The Core Idea

### Overview and What You Will Learn

* The simple intuition behind why Isolation Forest works
* What a decision tree is in plain language before introducing isolation trees
* How isolation trees differ from classification trees
* The role of random feature selection and random split values
* Why anomalies reach leaf nodes in fewer splits than normal points
* How path length becomes an anomaly score
* Why this approach is faster and more scalable than alternatives

### Why This Matters

Isolation Forest is one of the most widely used anomaly detection algorithms in production systems. Understanding how it works — not just how to call the scikit-learn function — means you can tune it intelligently, debug it when results seem wrong, and explain it to a colleague or interviewer. The algorithm is genuinely elegant and the core idea is simple enough to explain in a few sentences once you understand it.

### The Central Intuition

**Anomalies are easier to isolate than normal points.**

Imagine 1000 CPU readings. 980 cluster between 40% and 65%. Twenty sit between 80% and 99%. If you randomly draw a line through this data, the clustered normal points are hard to separate — they are packed together. The 20 outliers are easy to cut off with one or two lines.

The algorithm measures this: how many random cuts does it take to isolate a data point? Fewer cuts means more anomalous. That count becomes the anomaly score.

Here is a visual showing the difference in path depth:

    Data: 8 normal points (N) clustered together, 1 anomaly (A) off to the side
    Values: N=40,42,44,46,48,50,52,54  A=91

    Isolation Tree splits (random):

    Split 1: value < 70?
             YES (N,N,N,N,N,N,N,N)      NO → A is ALONE after 1 split!
              |
    Split 2: value < 47?
             YES (N,N,N,N)    NO (N,N,N,N)
              |
    Split 3: value < 43?
             YES (N,N)   NO (N,N)
              ...keeps splitting...

    Anomaly A: path length = 1   (isolated immediately)
    Normal N:  path length = 5+  (needs many splits)

    Lower path length = more anomalous

### What a Decision Tree Is

Before introducing isolation trees, a brief foundation. A **decision tree** is a structure that repeatedly splits data based on feature values. At each node it asks a yes/no question about one feature: "Is CPU usage above 70%?" If yes, go left. If no, go right. It keeps splitting until each group is pure or a stopping condition is reached.

Normal decision trees are trained to make accurate predictions — they learn which splits best separate classes or minimize prediction error. The splits are chosen carefully based on the training data.

An isolation tree is different. It does not try to make good predictions. It makes random, meaningless splits. And that randomness is exactly what makes it useful.

### How an Isolation Tree Works

Building one isolation tree proceeds as follows:

First, take a sample of your data — typically 256 points, regardless of how large your full dataset is.

Second, randomly select one feature from your dataset. If you have CPU, memory, and request rate as features, you might randomly choose memory.

Third, randomly select a split value anywhere between the minimum and maximum value of that feature in your current sample. If memory ranges from 20% to 90%, you might randomly pick 54%.

Fourth, split the data: points with memory below 54% go left, points above go right.

Fifth, repeat the process recursively on each resulting group — pick another random feature, pick another random split — until every data point is alone in its own leaf node or you hit a maximum tree depth.

The diagram below shows conceptually what happens:

    Full dataset (mixed normal and anomalous points)
              |
    Random split on Feature A at value 61
         /              \
    Points < 61      Points > 61
        |                  |
    Random split      Point is ALONE
    on Feature B      (anomaly isolated
    at value 42        in just 2 splits)
       /    \
    ...     ...
    (many more splits needed
     to isolate normal points)

The anomalous point far from the cluster gets isolated in 2 splits. Normal points packed together take many more splits to separate from their neighbors.

### Path Length as an Anomaly Score

The **path length** is the number of splits to isolate a data point in one tree. Short path = easy to isolate = likely anomaly. Long path = surrounded by similar points = likely normal.

One tree is noisy due to randomness. Building 100 trees and averaging the path length gives a stable score.

    Tree 1: path length for point X = 4
    Tree 2: path length for point X = 3
    Tree 3: path length for point X = 5
    ...
    Tree 100: path length for point X = 4

    Average = 4.1 → normalized score → -1 if anomaly, 1 if normal

> 💡 **Tip:** You do not need to understand the exact formula. What matters: shorter average path = more anomalous. scikit-learn returns -1 for anomaly and 1 for normal.

### Why This Is Faster Than Distance-Based Methods

Many anomaly detection methods — like k-nearest neighbors — work by measuring how far each data point is from its neighbors. To do this for N points, you need to calculate distances between all pairs of points. This scales as O(N²) which becomes impossibly slow for large datasets.

Isolation Forest builds trees from small random subsamples (default 256 points per tree) and each tree is built independently. This scales linearly — O(N) — which means it works just as well on a million points as on a thousand.

For ops data where you might have millions of metric samples, this efficiency matters enormously.

---

## How the Isolation Forest Algorithm Works Step by Step

### Overview and What You Will Learn

* Building a full isolation forest from multiple trees
* Why a forest gives better results than a single tree
* The contamination parameter and how to set it practically
* What the decision_function scores mean
* What -1 and 1 in the predict output mean
* The relationship between anomaly score and threshold

### Why This Matters

Knowing the intuition is not enough to use the algorithm correctly. Understanding the parameters and what the output means lets you tune the model for your specific data, avoid common mistakes, and interpret results correctly when presenting them to a team.

### Building a Forest from Many Trees

A single isolation tree is noisy because splits are random — two trees on the same data give different results. Building 100 trees and averaging path lengths across all of them produces a reliable, stable score. Beyond 200 trees the accuracy improvement is minimal.

### The contamination Parameter

`contamination` is the most important parameter to set correctly. It tells the model what percentage of your data you expect to be anomalous.

If you set `contamination=0.05`, the model will flag approximately 5% of your data points as anomalies. It does this by setting the threshold for the anomaly score at the 5th percentile — the 5% of points with the shortest average path lengths are labeled -1.

Setting contamination too high flags too many normal points as anomalies — lots of false alerts. Setting it too low misses real anomalies.

For ops data where genuine incidents are rare, values between 0.01 and 0.05 (1% to 5%) are typically appropriate. Start at 0.02 and adjust based on how many alerts you see.

```python
from sklearn.ensemble import IsolationForest

## contamination=0.02 means we expect roughly 2% of data to be anomalous
model = IsolationForest(
    n_estimators=100,        ## number of trees in the forest
    contamination=0.02,      ## expected proportion of anomalies
    max_samples=256,         ## data points used to build each tree
    random_state=42          ## for reproducibility
)
```

### The decision_function Output

The `decision_function` method returns a raw anomaly score for each data point. The exact values depend on your data but the direction is always the same:

* More negative scores = more anomalous (shorter path length, easier to isolate)
* Scores near zero or positive = normal (longer path length, harder to isolate)

```python
## Get raw anomaly scores for every data point
scores = model.decision_function(X)

## Print the 5 most anomalous points
import numpy as np
most_anomalous = np.argsort(scores)[:5]
print("Most anomalous data points:")
for idx in most_anomalous:
    print(f"  Index {idx}: score = {scores[idx]:.4f}")
```

### The predict Output — -1 and 1

The `predict` method applies the contamination threshold and returns a simple label for each point:

* **1** means normal — this point looks like the majority of your data
* **-1** means anomaly — this point was easy to isolate and falls in the anomalous portion

```python
labels = model.predict(X)

## Count normal and anomalous predictions
normal_count   = (labels == 1).sum()
anomaly_count  = (labels == -1).sum()

print(f"Normal points:   {normal_count}")
print(f"Anomalous points: {anomaly_count}")
print(f"Anomaly rate:    {anomaly_count / len(labels) * 100:.1f}%")
```

> 🔴 **Common Mistake:** Confusing -1 as "bad output" when it just means anomaly. The value -1 is a label, not an error code. It means the model flagged this point as potentially anomalous based on the contamination threshold you set.

---

## Setting Up and Running Isolation Forest in Python

### Overview and What You Will Learn

* Installing the required libraries
* Loading and preparing metric data for the model
* The complete code from raw data to anomaly labels
* Tuning n_estimators, contamination, and max_samples
* Common mistakes in setup and how to avoid them

### Why This Matters

Reading about an algorithm and running it on real data are two very different experiences. This topic walks through the complete setup process — every step from installing packages to getting anomaly labels — so that by the end you have working code you can adapt for any ops metric dataset.

### Installing Required Libraries

```bash
pip install scikit-learn pandas numpy matplotlib
```

Verify the installation:

```python
import sklearn
import pandas
import numpy
print(f"scikit-learn: {sklearn.__version__}")
print(f"pandas: {pandas.__version__}")
print(f"numpy: {numpy.__version__}")
```

### Preparing Your Data

Isolation Forest expects a 2D array where each row is one observation and each column is one feature. For ops data, each row is typically one time period (say, one minute) and each column is one metric.

```python
import pandas as pd
import numpy as np

## Load your metric data
## Each row = one minute of metrics for one service
df = pd.read_csv("prod-metrics.csv")
print(df.head())
print(df.shape)
print(df.isnull().sum())   ## check for missing values

## Handle missing values - fill with previous value
df = df.fillna(method="ffill")

## Select the feature columns to use for anomaly detection
## Do NOT include timestamp, service name, or ID columns
features = ["cpu_usage", "memory_usage", "request_rate", "error_rate", "response_time_p99"]
X = df[features].values    ## convert to numpy array

print(f"Feature matrix shape: {X.shape}")
## Expected: (number_of_rows, 5)
```

### Fitting the Model and Getting Predictions

```python
from sklearn.ensemble import IsolationForest

## Create and fit the model
model = IsolationForest(
    n_estimators=100,       ## 100 trees - good default for most datasets
    contamination=0.02,     ## expect about 2% anomalies
    max_samples="auto",     ## uses min(256, n_samples) automatically
    random_state=42         ## makes results reproducible
)

model.fit(X)

## Get predictions
labels = model.predict(X)     ## 1 = normal, -1 = anomaly
scores = model.decision_function(X)   ## raw anomaly scores

## Add results back to the DataFrame
df["anomaly_label"] = labels
df["anomaly_score"] = scores

## View the anomalous rows
anomalies = df[df["anomaly_label"] == -1]
print(f"\nTotal data points: {len(df)}")
print(f"Anomalies detected: {len(anomalies)}")
print(f"\nTop anomalies by score:")
print(anomalies.nsmallest(10, "anomaly_score")[["timestamp", "cpu_usage", "memory_usage", "anomaly_score"]])
```

### Key Parameter Tuning Guide

| Parameter | Default | What It Does | When to Change |
| :--- | :--- | :--- | :--- |
| `n_estimators` | 100 | Number of trees | Increase to 200 for more stable results on noisy data |
| `contamination` | "auto" | Expected anomaly fraction | Set explicitly based on your domain knowledge |
| `max_samples` | "auto" | Samples per tree | Reduce on very large datasets to speed up training |
| `random_state` | None | Random seed | Always set for reproducible results in production |
| `max_features` | 1.0 | Features per split | Reduce to 0.5 to introduce more randomness |

### Feature Scaling

Isolation Forest is generally robust to feature scaling because it uses random splits rather than distances. However, if your features have very different ranges (CPU is 0-100, memory bytes is in millions), it can sometimes help to normalize them.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

## Use X_scaled instead of X when fitting the model
model.fit(X_scaled)
labels = model.predict(X_scaled)
```

> 💡 **Tip:** Always set `random_state=42` (or any fixed integer) in production models. Without it, every time you retrain the model you get slightly different results, which makes debugging inconsistent behavior very difficult.

> 🔴 **Common Mistake:** Including the timestamp column in your feature matrix. A datetime object is not a numeric feature the model understands. Either drop the timestamp column or convert it to numeric features like hour_of_day and day_of_week before using it.

---

## Evaluating Your Anomaly Detection Results

### Overview and What You Will Learn

* Why evaluating unsupervised models is harder than supervised models
* Visual inspection as the first line of evaluation
* Using precision, recall, and F1 score when labels are available
* What a confusion matrix looks like for anomaly detection
* Why ROC-AUC matters for imbalanced anomaly datasets
* The practical ops question - does the alert fire when it should?

### Why This Matters

A model that flags everything as anomalous is useless. So is one that never flags anything. Evaluation tells you whether your model is actually useful, and choosing the right evaluation method depends on what data you have available. Getting evaluation wrong leads to deploying a model that looks good on paper but generates either constant false alarms or silent failures in production.

### The Core Challenge

In supervised learning, evaluation is straightforward: you have test labels, you compare predictions to those labels, and you calculate accuracy or other metrics.

Anomaly detection is harder. You trained the model without labels. You probably do not have a clean test set with labeled anomalies either. And even if you do, anomalies are rare — a model that labels everything as normal would be 99% accurate on a dataset with 1% anomalies. Accuracy is a useless metric here.

### Visual Inspection First

Before any metric, visualize your results. Plot your time-series data and mark the points the model flagged as anomalies. Do the flagged points correspond to things you know were real incidents? Are most anomalies clustered at times you know were unusual?

```python
import matplotlib.pyplot as plt

fig, axes = plt.subplots(2, 1, figsize=(14, 8))

## Top plot: CPU usage with anomalies highlighted
normal   = df[df["anomaly_label"] == 1]
flagged  = df[df["anomaly_label"] == -1]

axes[0].plot(df["timestamp"], df["cpu_usage"],
             color="steelblue", linewidth=0.8, label="CPU Usage", alpha=0.7)
axes[0].scatter(flagged["timestamp"], flagged["cpu_usage"],
                color="red", s=50, zorder=5, label="Flagged Anomaly")
axes[0].set_title("CPU Usage with Isolation Forest Anomalies")
axes[0].set_ylabel("CPU %")
axes[0].legend()

## Bottom plot: Anomaly scores over time
axes[1].plot(df["timestamp"], df["anomaly_score"],
             color="purple", linewidth=0.8)
axes[1].axhline(y=0, color="red", linestyle="--", alpha=0.5, label="Threshold")
axes[1].set_title("Anomaly Scores Over Time")
axes[1].set_ylabel("Score (more negative = more anomalous)")
axes[1].legend()

plt.tight_layout()
plt.savefig("anomaly_visualization.png", dpi=150)
plt.show()
```

### When You Have Labels - Precision, Recall, F1

If you have historical incident data or can label a subset of your data, you can calculate proper evaluation metrics.

**Precision** answers: of all the points the model flagged as anomalies, what fraction were genuinely anomalous? High precision means few false alarms.

**Recall** answers: of all the genuine anomalies in the data, what fraction did the model catch? High recall means few missed incidents.

**F1 score** is the harmonic mean of precision and recall. It balances both concerns in a single number.

```python
from sklearn.metrics import precision_score, recall_score, f1_score, confusion_matrix

## Assuming you have ground truth labels
## true_labels: 1 = normal, -1 = anomaly (matching IsolationForest output)
true_labels = df["known_anomaly"].map({0: 1, 1: -1}).values
pred_labels = df["anomaly_label"].values

## Convert to binary: 1 = anomaly, 0 = normal for sklearn metrics
true_binary = (true_labels == -1).astype(int)
pred_binary = (pred_labels == -1).astype(int)

precision = precision_score(true_binary, pred_binary)
recall    = recall_score(true_binary, pred_binary)
f1        = f1_score(true_binary, pred_binary)

print(f"Precision: {precision:.3f}  (of flagged anomalies, {precision*100:.1f}% were real)")
print(f"Recall:    {recall:.3f}    (of real anomalies, {recall*100:.1f}% were caught)")
print(f"F1 Score:  {f1:.3f}")

## Confusion matrix
cm = confusion_matrix(true_binary, pred_binary)
print(f"\nConfusion Matrix:")
print(f"  True Normal flagged as Normal:   {cm[0][0]}")
print(f"  True Normal flagged as Anomaly:  {cm[0][1]}  (False Positives)")
print(f"  True Anomaly flagged as Normal:  {cm[1][0]}  (False Negatives)")
print(f"  True Anomaly flagged as Anomaly: {cm[1][1]}  (True Positives)")
```

### ROC-AUC for Imbalanced Data

When anomalies are rare (1-5% of data), the ROC-AUC score gives a more complete picture than precision or recall alone. It measures how well the model ranks anomalous points above normal points across all possible thresholds.

```python
from sklearn.metrics import roc_auc_score

## Use the raw anomaly score rather than the binary prediction
## Negate scores because lower score = more anomalous
## but roc_auc_score expects higher score = more anomalous
roc_auc = roc_auc_score(true_binary, -df["anomaly_score"])
print(f"ROC-AUC: {roc_auc:.3f}")
## Closer to 1.0 is better. 0.5 is random. Above 0.8 is generally good.
```

### The Practical Ops Question

In production, evaluation often comes down to a simpler question: when a real incident happened, did the model flag it before a human noticed? After you deploy, compare the model's alert timestamps to your incident log. How many minutes before the incident was declared did the model first flag anomalous behavior?

This operational lead time — the gap between model alert and incident declaration — is the metric that matters most in practice.

---

## Applying Isolation Forest to Real Ops Metrics

### Overview and What You Will Learn

* Structuring CPU, memory, and request rate data as input features
* Injecting synthetic anomalies to create a testable dataset
* Using Pandas to preprocess and engineer features
* Rolling window features to make the model aware of recent history
* Comparing Isolation Forest against a simple Z-score baseline
* Deciding when a model is ready for production

### Why This Matters

The jump from a clean tutorial dataset to real ops metrics involves several practical decisions that tutorials skip over. What features to include. How to handle the time dimension. How to make the model aware that behavior at 3am should be judged differently than behavior at 3pm. This topic covers those practical decisions.

### Structuring Ops Data as Features

Raw time-series data is just timestamps and values. The model needs a feature matrix where each row represents one time window and each column represents one characteristic of that window.

```python
import pandas as pd
import numpy as np

## Generate realistic synthetic ops metrics
np.random.seed(42)
n_points = 2016    ## two weeks at 10-minute intervals

timestamps = pd.date_range("2026-05-26", periods=n_points, freq="10min")

## Base metrics with realistic patterns
## CPU: higher during business hours
hour_of_day = timestamps.hour
day_pattern = np.where((hour_of_day >= 9) & (hour_of_day <= 18), 1.3, 0.7)

cpu_base      = 45 * day_pattern + np.random.normal(0, 5, n_points)
memory_base   = 60 + np.random.normal(0, 3, n_points)
request_base  = 800 * day_pattern + np.random.normal(0, 50, n_points)
error_base    = 0.5 + np.random.exponential(0.2, n_points)
latency_base  = 120 * day_pattern + np.random.normal(0, 15, n_points)

df = pd.DataFrame({
    "timestamp":    timestamps,
    "cpu_usage":    np.clip(cpu_base, 5, 100),
    "memory_usage": np.clip(memory_base, 10, 100),
    "request_rate": np.clip(request_base, 0, 5000),
    "error_rate":   np.clip(error_base, 0, 10),
    "latency_p99":  np.clip(latency_base, 20, 2000)
})

## Inject known anomalies at specific indices
anomaly_indices = [200, 450, 800, 1100, 1500, 1750]
for idx in anomaly_indices:
    df.loc[idx, "cpu_usage"]    = np.random.uniform(88, 99)
    df.loc[idx, "memory_usage"] = np.random.uniform(85, 98)
    df.loc[idx, "error_rate"]   = np.random.uniform(8, 15)
    df.loc[idx, "latency_p99"]  = np.random.uniform(800, 2000)

df["is_injected_anomaly"] = 0
df.loc[anomaly_indices, "is_injected_anomaly"] = 1

print(f"Dataset shape: {df.shape}")
print(f"Injected anomalies: {df['is_injected_anomaly'].sum()}")
```

### Engineering Rolling Window Features

The raw metric values tell the model what is happening now but not how this moment compares to recent history. Rolling features capture that context.

```python
## Set timestamp as index for easy rolling calculations
df = df.set_index("timestamp")

## Rolling mean and standard deviation over last 6 data points (1 hour at 10-min intervals)
window = 6

for col in ["cpu_usage", "memory_usage", "request_rate", "error_rate", "latency_p99"]:
    df[f"{col}_rolling_mean"] = df[col].rolling(window=window, min_periods=1).mean()
    df[f"{col}_rolling_std"]  = df[col].rolling(window=window, min_periods=1).std().fillna(0)
    ## Z-score: how far is this point from its recent history
    df[f"{col}_zscore"] = (
        (df[col] - df[f"{col}_rolling_mean"]) /
        df[f"{col}_rolling_std"].replace(0, 1)
    )

## Add time features so the model knows time of day
df["hour_of_day"]    = df.index.hour
df["day_of_week"]    = df.index.dayofweek
df["is_business_hr"] = ((df["hour_of_day"] >= 9) & (df["hour_of_day"] <= 18)).astype(int)

print(f"Feature count after engineering: {len(df.columns)}")
```

### Training and Evaluating

```python
from sklearn.ensemble import IsolationForest
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import precision_score, recall_score, f1_score

## Select feature columns - exclude raw labels and timestamp
feature_cols = [col for col in df.columns if col not in
                ["is_injected_anomaly"] and not col.startswith("_")]

X = df[feature_cols].values
y_true = df["is_injected_anomaly"].values

## Scale features
scaler  = StandardScaler()
X_scaled = scaler.fit_transform(X)

## Fit model
model = IsolationForest(
    n_estimators=100,
    contamination=0.005,   ## we injected ~0.3% anomalies - set slightly higher to catch them
    random_state=42
)
model.fit(X_scaled)

## Predict
labels = model.predict(X_scaled)
pred_binary = (labels == -1).astype(int)

## Evaluate
precision = precision_score(y_true, pred_binary, zero_division=0)
recall    = recall_score(y_true, pred_binary, zero_division=0)
f1        = f1_score(y_true, pred_binary, zero_division=0)

print(f"Precision: {precision:.3f}")
print(f"Recall:    {recall:.3f}")
print(f"F1 Score:  {f1:.3f}")
print(f"\nAnomalies detected: {pred_binary.sum()}")
print(f"Injected anomalies: {y_true.sum()}")
```

### Comparing Against Z-Score Baseline

Always compare your ML model against the simplest possible baseline. If Isolation Forest does not beat a Z-score, you should use the Z-score — it is simpler, faster, and easier to explain.

```python
## Simple Z-score baseline using only CPU usage
cpu_mean = df["cpu_usage"].mean()
cpu_std  = df["cpu_usage"].std()
df["cpu_zscore"]  = (df["cpu_usage"] - cpu_mean) / cpu_std
baseline_pred = (df["cpu_zscore"].abs() > 2.5).astype(int)

baseline_precision = precision_score(y_true, baseline_pred, zero_division=0)
baseline_recall    = recall_score(y_true, baseline_pred, zero_division=0)
baseline_f1        = f1_score(y_true, baseline_pred, zero_division=0)

print("Z-Score Baseline (CPU only):")
print(f"  Precision: {baseline_precision:.3f}")
print(f"  Recall:    {baseline_recall:.3f}")
print(f"  F1:        {baseline_f1:.3f}")

print("\nIsolation Forest (all features + rolling windows):")
print(f"  Precision: {precision:.3f}")
print(f"  Recall:    {recall:.3f}")
print(f"  F1:        {f1:.3f}")
```

> 📌 **Remember:** Isolation Forest earns its complexity by detecting anomalies that no single metric threshold could catch - situations where CPU is slightly elevated AND memory is slightly elevated AND latency is slightly elevated simultaneously. If your anomalies show up clearly in a single metric, the Z-score baseline may be all you need.

---

## Hands-on Lab - Build a Complete Anomaly Detector

### Overview

Build a complete anomaly detection pipeline from scratch. You will generate synthetic server metrics, preprocess them with Pandas, train an Isolation Forest model, score incoming data, and export a report. Every step is a pattern you will reuse in real AIOps pipelines.

### Step 1 - Set Up the Environment

```bash
pip install scikit-learn pandas numpy matplotlib
mkdir anomaly-lab
cd anomaly-lab
```

### Step 2 - Generate 30 Days of Synthetic Metrics with Injected Anomalies

```python
## save as generate_data.py
import pandas as pd
import numpy as np

np.random.seed(2026)
n_points = 4320    ## 30 days at 10-minute intervals

timestamps  = pd.date_range("2026-05-01", periods=n_points, freq="10min")
hour        = timestamps.hour
is_business = ((hour >= 9) & (hour <= 18)).astype(float)

## Realistic baseline metrics
cpu      = 40 + 20 * is_business + np.random.normal(0, 4, n_points)
memory   = 55 + 10 * is_business + np.random.normal(0, 3, n_points)
requests = 500 + 600 * is_business + np.random.normal(0, 40, n_points)
errors   = 0.3 + np.random.exponential(0.15, n_points)
latency  = 80 + 40 * is_business + np.random.normal(0, 10, n_points)

df = pd.DataFrame({
    "timestamp":    timestamps,
    "cpu":          np.clip(cpu, 5, 100),
    "memory":       np.clip(memory, 10, 100),
    "request_rate": np.clip(requests, 0, 5000),
    "error_rate":   np.clip(errors, 0, 20),
    "latency_p99":  np.clip(latency, 10, 3000)
})

## Inject 12 anomalies across 30 days (realistic 1 incident every 2-3 days)
anomaly_indices = sorted(np.random.choice(range(500, n_points-100), 12, replace=False))
for idx in anomaly_indices:
    anomaly_type = np.random.choice(["cpu_spike", "memory_leak", "error_storm", "combined"])
    if anomaly_type == "cpu_spike":
        df.loc[idx:idx+3, "cpu"] = np.random.uniform(88, 99, 4)
    elif anomaly_type == "memory_leak":
        for i in range(6):
            df.loc[idx+i, "memory"] = min(100, 70 + i * 4 + np.random.normal(0, 1))
    elif anomaly_type == "error_storm":
        df.loc[idx:idx+2, "error_rate"] = np.random.uniform(10, 20, 3)
        df.loc[idx:idx+2, "latency_p99"] = np.random.uniform(500, 2000, 3)
    else:
        df.loc[idx, "cpu"]         = np.random.uniform(85, 99)
        df.loc[idx, "memory"]      = np.random.uniform(82, 95)
        df.loc[idx, "error_rate"]  = np.random.uniform(8, 18)
        df.loc[idx, "latency_p99"] = np.random.uniform(600, 2000)

df["is_anomaly"] = 0
df.loc[anomaly_indices, "is_anomaly"] = 1

df.to_csv("server_metrics.csv", index=False)
print(f"Generated {len(df)} data points with {df['is_anomaly'].sum()} injected anomalies")
```

```bash
python3 generate_data.py
## Expected: Generated 4320 data points with 12 injected anomalies
```

### Step 3 - Preprocess and Engineer Features

```python
## save as preprocess.py
import pandas as pd
import numpy as np

df = pd.read_csv("server_metrics.csv")
df["timestamp"] = pd.to_datetime(df["timestamp"])
df = df.set_index("timestamp")

print(f"Loaded {len(df)} rows, {df.isnull().sum().sum()} missing values")

metric_cols = ["cpu", "memory", "request_rate", "error_rate", "latency_p99"]

## Rolling features over 1-hour window (6 points at 10-min intervals)
for col in metric_cols:
    df[f"{col}_mean1h"] = df[col].rolling(6, min_periods=1).mean()
    df[f"{col}_std1h"]  = df[col].rolling(6, min_periods=1).std().fillna(0)
    df[f"{col}_z"]      = (
        (df[col] - df[f"{col}_mean1h"]) /
        df[f"{col}_std1h"].replace(0, 0.001)
    )

## Time context features
df["hour"]         = df.index.hour
df["day_of_week"]  = df.index.dayofweek
df["is_weekend"]   = (df["day_of_week"] >= 5).astype(int)
df["is_night"]     = ((df["hour"] < 7) | (df["hour"] > 22)).astype(int)

## Save processed data
df.to_csv("processed_metrics.csv")
print(f"Features created: {len(df.columns)} total columns")
print(df.head(3))
```

```bash
python3 preprocess.py
```

### Step 4 - Train the Model and Score All Data

```python
## save as train_and_score.py
import pandas as pd
import numpy as np
from sklearn.ensemble import IsolationForest
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import precision_score, recall_score, f1_score, confusion_matrix

df = pd.read_csv("processed_metrics.csv", index_col=0, parse_dates=True)

## Feature columns - only numeric, no labels
exclude = ["is_anomaly"]
feature_cols = [c for c in df.columns if c not in exclude
                and df[c].dtype in ["float64", "int64"]]

X      = df[feature_cols].fillna(0).values
y_true = df["is_anomaly"].values

## Scale
scaler   = StandardScaler()
X_scaled = scaler.fit_transform(X)

## Train
model = IsolationForest(
    n_estimators=100,
    contamination=0.01,    ## expect ~1% anomalies
    random_state=42
)
model.fit(X_scaled)

## Score
df["anomaly_label"] = model.predict(X_scaled)
df["anomaly_score"] = model.decision_function(X_scaled)
pred_binary = (df["anomaly_label"] == -1).astype(int)

## Evaluate
print("=" * 50)
print("ISOLATION FOREST RESULTS")
print("=" * 50)
print(f"Total data points:    {len(df)}")
print(f"Flagged as anomaly:   {pred_binary.sum()}")
print(f"True injected anomalies: {y_true.sum()}")
print()

p  = precision_score(y_true, pred_binary, zero_division=0)
r  = recall_score(y_true, pred_binary, zero_division=0)
f1 = f1_score(y_true, pred_binary, zero_division=0)
cm = confusion_matrix(y_true, pred_binary)

print(f"Precision:  {p:.3f}  ({p*100:.1f}% of flagged were real anomalies)")
print(f"Recall:     {r:.3f}  ({r*100:.1f}% of real anomalies were caught)")
print(f"F1 Score:   {f1:.3f}")
print()
print("Confusion Matrix:")
print(f"  True Normal  -> Predicted Normal:  {cm[0][0]}")
print(f"  True Normal  -> Predicted Anomaly: {cm[0][1]}  (false alarms)")
print(f"  True Anomaly -> Predicted Normal:  {cm[1][0]}  (missed incidents)")
print(f"  True Anomaly -> Predicted Anomaly: {cm[1][1]}  (caught!)")

## Save flagged anomalies report
flagged = df[df["anomaly_label"] == -1].copy()
flagged.to_csv("anomaly_report.csv")
print(f"\nAnomaly report saved to anomaly_report.csv ({len(flagged)} rows)")
```

```bash
python3 train_and_score.py
```

### Step 5 - Verify the Results

```bash
## Check the anomaly report
head -5 anomaly_report.csv

## Count how many injected anomalies were caught
python3 -c "
import pandas as pd
flagged = pd.read_csv('anomaly_report.csv', index_col=0)
original = pd.read_csv('processed_metrics.csv', index_col=0)
caught = original[original.index.isin(flagged.index) & (original['is_anomaly'] == 1)]
print(f'Injected anomalies caught: {len(caught)} out of {original[\"is_anomaly\"].sum()}')
"
```

---

## Quick Reference, Limitations, and Interview Questions

### When to Use Isolation Forest

Isolation Forest is a strong default choice when you have unlabeled ops metric data, multiple features you want to analyze together, and a need for a method that scales to large datasets. It works especially well when your anomalies are scattered and isolated rather than clustered together.

Use it when: you have no labeled data, your dataset has 5 or more features, you need results quickly without complex tuning, and you need something that can retrain on new data as the system changes.

### When Not to Use Isolation Forest

This is as important as knowing when to use it.

**Very small datasets (under 300 points)** — Isolation Forest is an ensemble of trees built from random subsamples. With too few points, the subsamples are not representative and the anomaly scores become unreliable. Use Z-score or IQR instead.

**Strong seasonal or time-of-day patterns** — If CPU is always high on Monday mornings due to a scheduled job, Isolation Forest will flag every Monday as anomalous unless you engineer time features explicitly. It has no built-in awareness of time patterns. Use Prophet or SARIMA for time-series forecasting use cases instead.

**Clustered anomalies** — Isolation Forest assumes anomalies are isolated individual points. If your anomalies cluster together — for example, all failures happen during deployments and form a dense group — the model sees them as a new "normal" cluster and may miss them. Use DBSCAN for clustered anomaly detection.

**You need to explain why a point was flagged** — Isolation Forest gives you a score but no explanation. It cannot tell you which feature drove the anomaly. For explainability requirements, use a supervised model trained on labeled incidents, or pair Isolation Forest with SHAP values.

**You have reliable labeled data** — If your team has labeled past incidents, a supervised classifier will outperform Isolation Forest significantly. Unsupervised methods are the fallback when labels do not exist.

**Time-series forecasting tasks** — Isolation Forest detects anomalies in existing data. It does not forecast future values or predict when the next anomaly will occur. Use Prophet or ARIMA for forecasting.

### Key Parameters Cheat Sheet

| Parameter | Typical Value | Notes |
| :--- | :--- | :--- |
| `n_estimators` | 100 | Increase to 200 for more stability |
| `contamination` | 0.01 to 0.05 | Start at 0.02 and tune based on false alarm rate |
| `max_samples` | "auto" | Usually fine as-is |
| `random_state` | 42 | Always set in production |
| `max_features` | 1.0 | Reduce to introduce more randomness |

### Alternatives to Know

**Z-score / IQR** - simpler, interpretable, works well for single metrics. Always try this first as a baseline.

**DBSCAN** - density-based clustering that identifies points in low-density regions as anomalies. Better when anomalies form clusters. More complex to tune.

**One-Class SVM** - learns a boundary around normal data. More accurate on small datasets but does not scale well.

**Autoencoders** - neural networks that learn to reconstruct normal data. Anomalies have high reconstruction error. Most powerful but require more data and training time.

### Common Mistakes

Forgetting to remove timestamp and ID columns from the feature matrix causes the model to treat them as meaningful signals — a timestamp is just a number and the model will find patterns in it that have nothing to do with anomalous behavior.

Setting contamination too high (above 0.1) causes the model to flag normal behavior as anomalous. In a system that mostly runs fine, genuine anomalies are rare. A 10% contamination rate would generate an alert roughly every 10 minutes on a dataset with one reading per minute.

Retraining on data that contains anomalies without excluding them dilutes the model's sense of normal. If you retrain periodically, either exclude known incident periods or use a rolling baseline that focuses on recent stable data.

### Interview Questions

**Q: What is the core intuition behind Isolation Forest?**

Anomalies are rare and different from normal data, which means they are easier to isolate using random splits. By building many random trees and measuring how many splits it takes to isolate each point, the algorithm gives each point an anomaly score. Points that are isolated in fewer splits are more likely to be anomalies.

**Q: Why does Isolation Forest not need labeled data?**

The algorithm does not learn what anomalies look like - it learns what the structure of normal data looks like by observing that normal points are densely packed and hard to isolate. It does not need examples of anomalies because the signal comes from the data's structure itself, not from class labels.

**Q: What does the contamination parameter control?**

Contamination tells the model what fraction of the data you expect to be anomalous. It is used to set the threshold on the anomaly score. If you set contamination to 0.05, the model labels the 5% of points with the lowest anomaly scores as anomalous. Getting this parameter right is important - too high and you generate too many false alerts, too low and you miss real incidents.

**Q: When would you choose Z-score over Isolation Forest?**

Z-score is simpler, faster, and easier to explain when you only need to monitor a single metric or when anomalies appear clearly in individual metrics. Isolation Forest earns its complexity when you need to detect anomalies that only appear in the combination of multiple metrics simultaneously - situations where each individual metric looks normal but their combination is unusual.

**Q: What are the main limitations of Isolation Forest?**

It struggles with clustered anomalies because it assumes anomalies are isolated points. It can be sensitive to the contamination parameter since an incorrect estimate shifts the threshold inappropriately. It also does not provide a natural explanation for why a specific point was flagged, which can make it harder to validate results with domain experts.

