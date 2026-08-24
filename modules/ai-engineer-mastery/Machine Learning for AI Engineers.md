---
title: "Machine Learning for AI Engineers"
slug: "machine-learning-for-ai-engineers"
tags: "MACHINE-LEARNING,XGBOOST,MODEL-EVALUATION,SCIKIT-LEARN,AI-ENGINEERING"
description: "Learn core ML: regression, classification, tree models, evaluation metrics, and overfitting so you know when a classical model beats an LLM."
primaryKeyword: "machine learning for AI engineers"
---

## Understanding Why AI Engineers Still Need Classical ML

A Razorpay risk team ships a fraud model that flags 99.8% of transactions as "not fraud" and calls it 99.8% accurate. Leadership is thrilled for exactly one week, until the fraud losses keep climbing and someone finally checks how many actual fraud cases the model caught. The number is close to zero.

The model was never wrong on paper. It was wrong on the metric. It learned that predicting "not fraud" for everyone is a nearly perfect strategy when 998 out of 1000 transactions really are legitimate. This is the first trap every AI engineer walks into when they assume a fancy model, or worse, an LLM, is the answer to a problem that a well-evaluated classical model would have solved in an afternoon.

You are not being trained to become a machine learning researcher. You will not be deriving new algorithms or publishing papers. But every AI engineer eventually hits a task that is structured, tabular, and repetitive, like predicting churn, scoring credit risk, or flagging fraud, and reaching for an LLM there is slower, more expensive, and often less accurate than a properly evaluated XGBoost model. This module gives you the working knowledge to make that call correctly.

### Where this fits in the bigger system you are building

Later in this path you will build RAG pipelines and autonomous agents. Those systems still need classical ML underneath them constantly: a reranker scoring retrieved chunks, a classifier routing a support ticket before an LLM ever sees it, an anomaly detector flagging unusual agent behavior. Classical ML is not a competing skill to LLM engineering, it is a tool sitting right next to it in the same toolbox.

## Choosing Between Supervised and Unsupervised Learning

Before picking an algorithm, you need to know what kind of question you are even asking. Most classical ML problems you will encounter fall into one of two broad buckets, and picking the wrong bucket wastes days.

**Supervised learning** is learning from labeled examples. You show the model past house prices along with their square footage, location, and age, and it learns to predict the price of a new house. The model always has a "right answer" to check itself against during training.

**Unsupervised learning** is finding structure with no labels at all. You hand the model 10,000 Meesho customer purchase histories with no categories attached, and it groups similar customers together on its own. There is no "right answer" to check against, only patterns.

> 💡 **Tip:** If your dataset has a column you are trying to predict, it is supervised. If you are trying to discover groups or structure with no target column, it is unsupervised. This one question resolves almost every "which type of ML is this" confusion.

### Regression versus classification inside supervised learning

Supervised learning splits again based on what you are predicting.

**Regression** predicts a continuous number: a Bangalore property price, tomorrow's demand for an IRCTC train route, the expected delivery time for a Zomato order.

**Classification** predicts a category: fraud or not fraud, churn or retain, spam or not spam. Even when there are more than two categories (multi-class classification, like routing a support ticket to one of five departments), the output is still a label, not a number.

> 📌 **Engineering Decision:** If you are predicting a continuous numerical value, you are solving a regression problem. If you are predicting a discrete category or class, you are solving a classification problem. Get this right before touching any code, because the wrong choice here breaks every metric downstream.

## Building Your First Regression Model

Regression models learn a relationship between input features and a continuous output. The simplest version, **linear regression**, fits a straight line (or a flat plane in higher dimensions) through your data that minimizes the distance between the line and every actual data point.

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
import pandas as pd

## Load Bangalore property listings with features already engineered
df = pd.read_csv("bangalore_properties.csv")

## X holds the input features, y holds what we are trying to predict
X = df[["sqft", "bedrooms", "age_years", "distance_to_metro_km"]]
y = df["price_lakhs"]

## Hold back 20% of the data to test on data the model has never seen
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)

predictions = model.predict(X_test)
```

> **Note:** `random_state=42` fixes the randomness used to split the data, so every time you rerun this code you get the exact same split. This makes your results reproducible, which matters when you are comparing two models later.

**Logistic regression**, despite the name, is a classification algorithm, not a regression one. It outputs a probability between 0 and 1, and you pick a threshold (usually 0.5) to convert that probability into a class label. It is a strong first baseline for many binary classification tasks because it is fast, interpretable, and easy to evaluate.

### Why you should always try the simple model first

**Decision trees** split your data into branches based on feature thresholds, like "is square footage above 1200? If yes, is distance to metro below 2km?" A single tree is easy to interpret but prone to overfitting.

**Random forests** train many decision trees on random subsets of the data and features, then average their predictions. This averaging cancels out each individual tree's tendency to overfit.

**XGBoost** (gradient boosting) builds trees sequentially, where each new tree specifically corrects the mistakes of the trees before it. It is often a very strong choice for structured, tabular data and is an important baseline to know, alongside close relatives like LightGBM and CatBoost, though which one wins on a given dataset depends on the data itself.

> 📌 **Engineering Decision:** Start with a simple, interpretable baseline such as linear or logistic regression when appropriate, then compare it against stronger nonlinear models like random forest or XGBoost. A model that is 2% more accurate but impossible to explain to a compliance team is often the wrong trade for a regulated use case like credit scoring.

## Preprocessing Data Before It Reaches a Model

Raw data almost never goes straight into a model. Three problems show up constantly and each has a standard fix.

**Missing values.** A customer's age might be blank in 8% of rows. You can drop those rows (costly if 8% is a lot of your data), fill with the median or mean (simple, works for many cases), or use a model-based imputer that predicts the missing value from other columns (more accurate, more complex).

**Categorical encoding.** Models only understand numbers. A `city` column with values like `Mumbai`, `Pune`, `Hyderabad` needs to become numeric. **One-hot encoding** creates a separate binary column per city. **Label encoding** replaces categories with numbers instead, such as `Mumbai=0`, `Pune=1`, `Hyderabad=2`. Those numbers can accidentally suggest an order that does not actually exist, so one-hot encoding is usually safer for linear and logistic regression. Tree-based models can sometimes tolerate label encoding better, since they split on thresholds rather than treating the values as a continuous scale, but one-hot or native categorical handling is still often preferable.

**Feature scaling.** Some algorithms are sensitive to the size of feature values. For example, logistic regression, K-Means, and SVMs can behave poorly when one feature ranges from 0-1 while another ranges from 0-10,000,000. **Standardization** (mean 0, standard deviation 1) or **min-max scaling** (compress to a 0-1 range) fixes this. Tree-based models like random forest and XGBoost do not need scaling at all, since they only compare values within a single feature at a time.

```python
from sklearn.preprocessing import StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

## Scale numeric features, leave categorical ones for a separate encoder
numeric_features = ["sqft", "age_years", "distance_to_metro_km"]

preprocessor = ColumnTransformer(transformers=[
    ("scale", StandardScaler(), numeric_features)
])

## Bundling preprocessing and the model together prevents leakage,
## since fit() only ever sees training data, never the test set
pipeline = Pipeline(steps=[
    ("preprocessor", preprocessor),
    ("model", LinearRegression())
])

pipeline.fit(X_train, y_train)
```

> 🔴 **Common Mistake:** Fitting a scaler on the entire dataset before splitting into train and test. This leaks information about the test set's distribution into training, quietly inflating your evaluation metrics. Always fit preprocessing steps only on the training set, then apply that same fit to transform the test set, exactly like the pipeline above does automatically.

## Validating a Model Beyond a Single Train Test Split

A single train/test split can get lucky or unlucky depending on which rows happened to land in the test set. **Cross-validation** fixes this by splitting the data into K folds (commonly 5), training on K-1 folds, testing on the remaining fold, and repeating K times so every row gets used for testing exactly once. You then average the K scores for a much more reliable estimate of real-world performance.

    Fold 1: [ TEST ][ train ][ train ][ train ][ train ]
    Fold 2: [ train ][ TEST ][ train ][ train ][ train ]
    Fold 3: [ train ][ train ][ TEST ][ train ][ train ]
    Fold 4: [ train ][ train ][ train ][ TEST ][ train ]
    Fold 5: [ train ][ train ][ train ][ train ][ TEST ]
    Final score = average of all 5 fold scores

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(
    pipeline, X_train, y_train, cv=5, scoring="neg_mean_absolute_error"
)

## Convert negative MAE back to positive, sklearn stores errors as
## negative so that a higher score is always "better" internally
mae_per_fold = -scores
print(f"Average MAE across folds: {mae_per_fold.mean():.2f} lakhs")
```

> 💡 **Tip:** For imbalanced classification, like the fraud scenario later in this module, use `StratifiedKFold` instead of plain K-Fold. It keeps roughly the same class ratio in every fold, so a fold does not accidentally end up with zero fraud cases and produce a misleading score.

## Diagnosing Overfitting and Underfitting

**Overfitting** happens when a model memorizes the training data, including its noise, instead of learning the actual pattern. It scores very well on training data and noticeably worse on new data. **Underfitting** happens when a model is too simple to capture the real pattern at all, scoring poorly on both training and test data.

| Signal | Training score | Test score | Likely cause |
|:---|:---|:---|:---|
| Overfitting | Very high | Much lower | Model too complex, too little data, or too many features |
| Underfitting | Low | Also low | Model too simple, or missing important features |
| Good fit | High | Close to training score | Model is capturing the real pattern |

The gap between training and test performance is the tell, assuming your evaluation setup itself is leakage-free and the test set is genuinely representative of real data. A random forest with unlimited tree depth trained on a small Cars24 dataset will often hit 99% accuracy on training data and a noticeably lower score on test data, a gap that points to overfitting.

> 🔴 **Common Mistake:** Reaching for a more complex model the moment accuracy looks disappointing, without first checking whether the current model is overfitting or underfitting. Adding complexity to an already-overfitting model makes the problem worse, not better. Check the train-versus-test gap first, every time.

## Measuring Regression Model Performance

Regression metrics measure how far your predictions land from the actual values.

**MAE (Mean Absolute Error)** is the average absolute difference between predicted and actual values, in the same units as your target. An MAE of 8 lakhs on a property price model means predictions are off by 8 lakhs on average, easy to explain to a non-technical stakeholder.

**MSE (Mean Squared Error)** squares each error before averaging, which punishes large errors much more heavily than small ones. Useful when a single very wrong prediction is far more damaging than several slightly-wrong ones. **RMSE (Root Mean Squared Error)** is simply the square root of MSE, which brings it back into the original target units like MAE, while still penalizing large errors more heavily than MAE does.

```python
from sklearn.metrics import mean_absolute_error, mean_squared_error
import numpy as np

mae = mean_absolute_error(y_test, predictions)
mse = mean_squared_error(y_test, predictions)
rmse = np.sqrt(mse)

print(f"MAE: {mae:.2f} lakhs")
print(f"MSE: {mse:.2f}")
print(f"RMSE: {rmse:.2f} lakhs")
```

> 📌 **Remember:** MAE is easier to explain to stakeholders because it stays in the original unit. MSE is more useful internally when large errors are disproportionately costly, like a wildly wrong price estimate that causes a listing to sit unsold for months.

## Measuring Classification Performance Beyond Accuracy

This is the section that would have saved the Razorpay fraud model at the start of this module. Accuracy alone is dangerous on imbalanced data, where one class vastly outnumbers the other, which describes almost every real fraud, churn, or anomaly detection problem.

Every classification prediction falls into one of four buckets, shown in a **confusion matrix**:

    Predicted: Fraud      Predicted: Not Fraud
    Actual Fraud:     True Positive (TP)      False Negative (FN)
    Actual Not Fraud: False Positive (FP)     True Negative (TN)

From these four numbers, three metrics matter far more than accuracy on imbalanced problems:

**Precision** answers: of everything the model flagged as fraud, how much actually was fraud? `TP / (TP + FP)`. Low precision means you are drowning your fraud team in false alarms.

**Recall** answers: of all the actual fraud that happened, how much did the model catch? `TP / (TP + FN)`. Low recall means real fraud is slipping through undetected, which is exactly what happened to the Razorpay-style model at the start of this module.

**F1 score** is the harmonic mean of precision and recall, `2 * (precision * recall) / (precision + recall)`, useful as a single number when you need to balance both concerns rather than optimizing one at the expense of the other.

```python
from sklearn.metrics import classification_report, confusion_matrix

## classification_report prints precision, recall, and F1 per class
## in one readable block, this should be your default first check
print(classification_report(y_test, predictions))
print(confusion_matrix(y_test, predictions))
```

> **Note:** There is no universal "good" precision or recall number. A cancer screening model should lean toward high recall, since missing a real case is far worse than a false alarm that gets ruled out later. A spam filter should lean toward high precision, since flagging an important client email as spam is worse than letting one spam email through.

**ROC-AUC** measures how well the model separates the two classes across every possible probability threshold, not just the default 0.5. An AUC of 0.5 means the model is guessing randomly, 1.0 means perfect separation. It is a useful single-number summary of overall model quality, but it can look deceptively good on heavily imbalanced data, so pair it with precision, recall, and F1 rather than trusting it alone.

**PR-AUC (Precision-Recall AUC)**, also called Average Precision, summarizes the precision-recall tradeoff across every threshold the same way ROC-AUC summarizes the true-positive-rate/false-positive-rate tradeoff. For heavily imbalanced problems like fraud, where the positive class is rare, PR-AUC is often more informative than ROC-AUC, because it does not get inflated by the model's performance on the large majority class.

> 🔴 **Common Mistake:** Reporting accuracy as the headline metric on an imbalanced dataset, the way the fraud model at the start of this module did. A model predicting "not fraud" for every single transaction in a dataset that is 99.8% legitimate scores 99.8% accuracy while catching zero fraud. Always check precision, recall, and F1 on the minority class specifically before trusting any accuracy number on imbalanced data.

## Choosing a Classification Threshold and Handling Imbalance

Logistic regression, and most classifiers, do not output a label directly, they output a probability, and a threshold (0.5 by default) converts that probability into a class. That default of 0.5 is a convention, not a law.

For the Razorpay-style fraud model, missing real fraud (a false negative) is usually far more costly to the business than a false alarm the fraud team has to clear (a false positive). Lowering the threshold to something like 0.3 catches more real fraud at the cost of more false alarms, a tradeoff that shifts precision and recall directly.

```python
## predict_proba gives the probability of each class, not just the label
probabilities = model.predict_proba(X_test)[:, 1]

## Lowering the threshold from the default 0.5 trades precision for recall
custom_predictions = (probabilities >= 0.3).astype(int)
```

> 📌 **Engineering Decision:** The classification threshold is a business decision, not a fixed rule. Set it by weighing the real cost of a false negative against the real cost of a false positive for your specific use case, then validate that choice against your evaluation metrics.

Beyond threshold tuning, three common approaches address class imbalance directly during training. **Class weighting** tells the model to penalize mistakes on the minority class more heavily, available in scikit-learn and XGBoost as a `class_weight` or `scale_pos_weight` parameter. **Resampling** either oversamples the minority class or undersamples the majority class so the model sees a more balanced training set. **Threshold adjustment**, covered above, changes nothing about training and instead shifts the decision boundary after the fact.

> 💡 **Tip:** Start with class weighting or threshold adjustment before reaching for resampling techniques like SMOTE. They are simpler, faster to iterate on, and do not risk creating synthetic data that does not reflect real fraud patterns.

## Recognizing Data Leakage Beyond Preprocessing

You already saw one form of leakage: fitting a scaler on the full dataset before splitting. But leakage takes other forms that are far more damaging because they are harder to spot.

**Data leakage** happens when information that would not actually be available at prediction time sneaks into training or evaluation data, making the model look far more accurate than it will ever be in production. A fraud model trained with a feature that only gets populated after the fraud investigation is closed will look almost perfect in testing and then fail completely in production, since that feature simply does not exist yet when a real transaction needs a real-time decision.

Common sources include target-derived features (a column that was computed using the label itself), duplicate rows split across train and test, and temporal leakage, where future information leaks into a model that is supposed to predict the future from the past.

> 🔴 **Common Mistake:** Including a feature that is technically correlated with the outcome but is only known after the outcome already happened. Before trusting any feature, ask whether that exact value would genuinely be available the moment a real prediction needs to be made. If not, drop it.

### Understanding train, validation, and test as three separate roles

This module has used train/test splits and cross-validation, but it is worth naming the three roles explicitly, since AI engineers reference this constantly.

**Training data** is what the model directly learns its parameters from. **Validation data** (whether a single held-out validation set or the folds inside cross-validation) is what you use to compare models and choose hyperparameters. **Test data** is touched exactly once, at the very end, to get an unbiased estimate of how the final model will perform on data it has never influenced in any way.

> 📌 **Remember:** The moment you use the test set to make a decision, like picking a hyperparameter or comparing two models, it stops being a test set and quietly becomes a validation set, and your final performance number can no longer be trusted as unbiased.

## Tuning Model Hyperparameters Without Overfitting to the Test Set

**Hyperparameters** are settings you choose before training, like how many trees a random forest builds or how deep each tree can grow, as opposed to the weights the model learns during training. `GridSearchCV` tries every combination of hyperparameters you specify and uses cross-validation to score each one, so you never touch the actual test set during tuning.

The example below returns to the Bangalore property price regression task from earlier in this module. The exact same `GridSearchCV` pattern applies directly to the fraud classification lab too, just swap in `RandomForestClassifier` and a classification scoring metric like `f1` or `average_precision`.

```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestRegressor

param_grid = {
    "n_estimators": [100, 300],       ## number of trees in the forest
    "max_depth": [5, 10, None],       ## None means grow until pure leaves
    "min_samples_leaf": [1, 5]        ## minimum rows required in a leaf node
}

grid_search = GridSearchCV(
    RandomForestRegressor(random_state=42),
    param_grid,
    cv=5,
    scoring="neg_mean_absolute_error"
)

grid_search.fit(X_train, y_train)
print(f"Best params: {grid_search.best_params_}")
```

> 📌 **Engineering Decision:** Tune hyperparameters using cross-validation on the training set only, then evaluate the final tuned model exactly once on the held-out test set. Tuning directly against the test set and re-checking repeatedly is a slow, invisible way of overfitting to that specific test set, even though it feels like careful engineering.

## Knowing What to Skip for Now

Some techniques are worth recognizing on sight even though mastering them is not the goal at this stage of your path.

**K-Means** groups unlabeled data into K clusters based on similarity, useful for tasks like segmenting Meesho customers into behavioral groups with no predefined categories. **DBSCAN** does similar clustering but does not require you to specify the number of clusters upfront, and it naturally labels outliers as noise instead of forcing them into a cluster.

**PCA (Principal Component Analysis)** compresses many correlated features into a smaller number of new features that capture most of the original variance, useful for visualizing high-dimensional data in 2D or speeding up training when you have hundreds of columns.

`RandomizedSearchCV` works like `GridSearchCV` but samples random combinations instead of trying every single one, faster when your hyperparameter space is too large to search exhaustively.

> 📌 **Remember:** You should recognize these techniques, understand the problem each one solves, and know when to reach for them. You do not need to master their internals in this module. Your time is better spent moving forward into the LLM sections, where the actual AI engineering work begins.

## Hands-On Lab: Fraud Classification with Proper Evaluation

1. Install the required libraries.

```bash
pip install pandas numpy scikit-learn xgboost
```

2. Create `inspect_dataset.py` to load a transaction dataset and inspect the class balance.

```python
import pandas as pd

df = pd.read_csv("transactions.csv")
## normalize=True shows the ratio of each class instead of raw counts
print(df["is_fraud"].value_counts(normalize=True))
```

```bash
python inspect_dataset.py
```

> **Expected output:** Something close to `0: 0.998, 1: 0.002`, confirming this is a heavily imbalanced dataset where accuracy alone will be misleading.

3. Create `split_data.py` to split the data before touching any preprocessing, avoiding leakage.

```python
from sklearn.model_selection import train_test_split
import pandas as pd

df = pd.read_csv("transactions.csv")
X = df.drop(columns=["is_fraud"])
y = df["is_fraud"]

## stratify=y keeps the same fraud ratio in both train and test splits
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
print(f"Train fraud rate: {y_train.mean():.4f}")
print(f"Test fraud rate: {y_test.mean():.4f}")
```

> **Expected output:** Both fraud rates should be nearly identical, close to `0.002`, confirming the stratified split worked.

4. Create `train_fraud_models.py` to train a logistic regression baseline and an XGBoost model, then compare them.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix
from xgboost import XGBClassifier

## class_weight="balanced" tells logistic regression to penalize
## mistakes on the rare fraud class more heavily during training
log_reg = LogisticRegression(class_weight="balanced", max_iter=1000)
log_reg.fit(X_train, y_train)
log_reg_preds = log_reg.predict(X_test)

## scale_pos_weight should reflect the actual ratio in your training
## data, not be hardcoded, this dataset is roughly 499 negative
## examples for every 1 positive (fraud) example
scale_pos_weight = (y_train == 0).sum() / (y_train == 1).sum()

xgb_model = XGBClassifier(scale_pos_weight=scale_pos_weight, random_state=42)
xgb_model.fit(X_train, y_train)
xgb_preds = xgb_model.predict(X_test)

print("Logistic Regression:")
print(classification_report(y_test, log_reg_preds))
print("XGBoost:")
print(classification_report(y_test, xgb_preds))
```

```bash
python train_fraud_models.py
```

> **Expected output:** A printed `classification_report` for both models. Compare precision, recall, and F1 on the fraud class between the two, rather than assuming either model automatically wins, the outcome depends on your data and preprocessing. The better model is whichever one best satisfies the actual business tradeoff between missed fraud and false alarms.

5. Create `overfitting_demo.py` on a small synthetic regression task to see the overfitting signature clearly, separated from the fraud classification task so accuracy is a trustworthy metric again.

```python
from sklearn.ensemble import RandomForestRegressor
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split

## A small, noisy synthetic dataset overfits easily, making the
## training/test gap obvious without needing a real dataset
X_demo, y_demo = make_regression(n_samples=200, n_features=10, noise=40, random_state=1)
X_train_demo, X_test_demo, y_train_demo, y_test_demo = train_test_split(
    X_demo, y_demo, test_size=0.3, random_state=1
)

## No max_depth means trees grow until every leaf is pure, a classic overfitting setup
model = RandomForestRegressor(n_estimators=200, max_depth=None, random_state=1)
model.fit(X_train_demo, y_train_demo)
print(f"Train R2: {model.score(X_train_demo, y_train_demo):.4f}")
print(f"Test R2: {model.score(X_test_demo, y_test_demo):.4f}")
```

```bash
python overfitting_demo.py
```

> **Expected output:** A high train R2 and a visibly lower test R2, an overfitting gap. Set `max_depth=4` and rerun to see the gap shrink, though the exact numbers will vary by run since the dataset is randomly generated.

6. Back in `train_fraud_models.py`, print the XGBoost confusion matrix and write one sentence explaining, in business terms, what the false negatives mean for Razorpay's fraud team.

## Quick Reference

| Concept | When to use it |
|:---|:---|
| Linear/logistic regression | First interpretable baseline for regression or classification |
| Random forest / XGBoost | Structured tabular data once a simple baseline underperforms |
| MAE / MSE / RMSE | Regression error, MAE and RMSE for interpretable units, MSE to punish large misses |
| Precision / recall / F1 | Classification on imbalanced data, always check before trusting accuracy |
| PR-AUC | Summarizing precision/recall tradeoff on rare-positive-class problems |
| StratifiedKFold | Cross-validation on imbalanced classification data |
| Class weighting / threshold tuning | Adjusting a model's behavior on imbalanced data without resampling |
| GridSearchCV | Hyperparameter tuning without touching the test set |

Accuracy as the only reported metric on an imbalanced dataset happens because it is the easiest number to compute and it looks impressive, but a model can score 99.8% accuracy while catching almost no real fraud, so always pair it with precision, recall, and F1 on the minority class before trusting it. Not scaling features for a magnitude-sensitive model like logistic regression happens when an engineer assumes every algorithm handles raw feature ranges the same way, and the fix is running `StandardScaler` inside a pipeline so scaling is applied consistently to both train and test data. Tuning hyperparameters directly against the test set happens when an engineer wants a quick accuracy boost and reruns evaluation on the test set repeatedly, and the fix is tuning exclusively through cross-validation on the training set and touching the test set only once at the very end. Building an overly complex model when a simple one already fits happens because complexity feels like progress, and the fix is always establishing a simple baseline first and only adding complexity when the baseline's error genuinely fails the business requirement. Confusing feature correlation with causation happens when two columns move together in the data and an engineer assumes one causes the other, and the fix is remembering that a model only learns statistical association, never the real-world reason behind it, so causal claims need separate analysis outside the model entirely. Letting a target-derived or future feature leak into training happens when a column looks predictive simply because it was only populated after the outcome was already known, and the fix is asking whether that exact value would genuinely exist at the moment a real prediction is needed, then dropping it if not. Leaving the classification threshold at the default 0.5 happens when an engineer treats it as a fixed rule rather than a business decision, and the fix is setting the threshold based on the real cost of a false negative versus a false positive for the specific use case, then validating that choice against precision and recall.

