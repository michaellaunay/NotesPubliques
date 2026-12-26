---
schema_version: 1
uid: 01M02EX5BR0Y8M94C3FBNQCAM1
titre: Machine Learning
aliases:
- Apprentissage automatique
- Machine learning classique
- ML classique
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- intelligence-artificielle
- apprentissage-automatique
- data-science
- scikit-learn
resume: 'Comprehensive course on classical machine learning: problem formulation, data preparation, scikit-learn pipelines, validation, metrics, supervised and unsupervised algorithms, interpretability, reproducibility, deployment, and monitoring.'
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[Numpy]]'
- '[[Pandas]]'
- '[[Mathplotlib]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-09-25
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BRG4TV377G42RM70TE
empreinte_source: 227aefbe48776024f30319c548bbe2fd
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 1,223 to 10,441 words, complete replacement of previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history.

# Machine Learning — From Business Question to Deployed Model

> [!abstract] Objective
> Understand **how to build, evaluate, and deploy a machine learning model in a methodologically correct way**, not just how to call `fit()` followed by `predict()`.

This course primarily covers **classical machine learning** with Python and scikit-learn. It does not aim to replace specialized courses on neural networks, Transformers, or RAG. It provides the foundational methodology that remains essential in these domains: target definition, train/test split, metrics, validation, preventing data leakage, reproducibility, and monitoring.

See also: [[Python]], [[Numpy]], [[Pandas]], [[Mathplotlib]], [[Data Mining en Python]], [[Les CNN et RNN]], [[Les transformers]], [[Les RAGs]].

> [!important] Reference Version
> As of August 31, 2026, the stable documentation for scikit-learn is for **scikit-learn 1.9.0**, released in June 2026. The 1.10 branch is under development. The principles of this course are intentionally more stable than the specific API details.

# 1. What is Machine Learning?

Machine learning involves building a system where part of the behavior is **learned from data** rather than entirely written as explicit rules.

A very simple formulation is:

```text
exemples observés
      │
      ▼
algorithme d'apprentissage
      │
      ▼
modèle paramétré
      │
      ▼
nouvelles données → prédiction / score / structure
```

The term **model** here refers to a parametrized function or learned structure. It should not be confused with:

- the code that prepares the data;
- the dataset;
- the business process using the prediction;
- the HTTP service exposing the model;
- the final decision made by a human or another system.

# 2. Machine Learning, Statistics, Data Science, and Artificial Intelligence

These fields overlap without being synonymous.

| Field | Typical Question |
|---|---|
| statistics | What relationship can be estimated and with what uncertainty? |
| machine learning | How to generalize best to new observations? |
| data science | How to transform data into information and decisions? |
| artificial intelligence | How to build systems performing tasks associated with intelligence? |
| deep learning | How to learn representations using deep neural networks? |

The boundary is often blurry. A logistic regression can be presented as a statistical model or as a machine learning algorithm depending on context and objective.

# 3. Major Learning Paradigms

## 3.1 Supervised Learning

You have input features `X` and a known target `y` during training.

Examples:

- predicting a housing price;
- detecting a manufacturing defect;
- classifying an email;
- predicting churn risk;
- estimating remaining time before a failure.

Two main tasks:

```text
classification → y appartient à une catégorie
régression      → y est une quantité numérique
```

## 3.2 Unsupervised Learning

No explicit target to predict is available.

Examples:

- grouping similar observations;
- dimensionality reduction;
- detecting anomalies;
- exploring data structure.

## 3.3 Semi-Supervised Learning

A small portion of the data has labels, while a large portion does not.

## 3.4 Self-Supervision

Supervision is created from the data itself. This idea has become central to representation learning, particularly in natural language processing and computer vision.

## 3.5 Reinforcement Learning

An agent learns to act in an environment based on rewards. This paradigm is distinct from the standard scikit-learn workflow presented here.

# 4. The True Lifecycle of an ML Project

The old linear representation:

```text
collecter → nettoyer → entraîner → prédire
```

is insufficient. A real project is iterative:

```mermaid
graph TD
    A[Question métier] --> B[Définir cible et unité d'observation]
    B --> C[Collecte et qualité des données]
    C --> D[Découpage train validation test]
    D --> E[Exploration sur train]
    E --> F[Baseline]
    F --> G[Pipeline de prétraitement + modèle]
    G --> H[Validation croisée / tuning]
    H --> I[Évaluation finale sur test]
    I --> J{Gain utile ?}
    J -- non --> B
    J -- oui --> K[Déploiement]
    K --> L[Monitoring données + prédictions + performance]
    L --> M{Dérive ?}
    M -- oui --> C
    M -- non --> K
```

> [!important]
> The **final test set is not a dashboard that is consulted at every trial**. It is used to estimate final performance after modeling choices have been finalized.

# 5. Start with the question, not the algorithm

Before choosing Random Forest, XGBoost, or a neural network, answer five questions:

1. **What decision do we want to improve?**
2. **What is the observation unit?**
3. **What do we want to predict?**
4. **At what time is the prediction made?**
5. **What information is actually available at that time?**

This last question is fundamental to avoid data leakage.

## 5.1 Example: Churn

Poor formulation:

> Predict which customers will leave.

Better formulation:

> Every Monday, assign to active customers who have been active for at least 30 days a probability of churning in the next 30 days, based on information available on Sunday evening.

This yields:

- a clearly defined population;
- a prediction time;
- a feature window;
- a label window;
- a testable target.

# 6. The observation unit

Each row in the table should represent something specific:

```text
une ligne = un client à une date donnée
```

or:

```text
une ligne = une transaction
```

or:

```text
une ligne = une machine sur une fenêtre de 10 minutes
```

Rows that appear independent may actually belong to the same individual, patient, device, site, or group. This directly influences the validation method.

# 7. Features, target, and metadata

It is common to denote:

- `X`: matrix of explanatory variables;
- `y`: target variable;
- `n_samples`: number of observations;
- `n_features`: number of variables.

In Python:

```python
X = df.drop(columns="target")
y = df["target"]
```

Not all columns need to become features. A technical identifier may be useful for grouping data without being a signal the model should exploit.

# 8. The quality of the target

A model cannot be better than the definition of what it is asked to learn.

Common issues:

- noisy labels;
- labels constructed from poorly recorded events;
- imperfect proxy for the real phenomenon;
- significant delay before label availability;
- human policy influencing the label;
- historical definition changes.

> [!warning]
> A high score on a poor target remains a poor system.

# 9. Train/validation/test split

## 9.1 Why separate the data?

Evaluating a model on the observations used for training measures its ability to **reproduce what it has seen**, not its ability to generalize.

## 9.2 Simple split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y,
)
```

`stratify=y` is often useful in classification when classes need to maintain comparable proportions in train and test.

## 9.3 Train, validation, and test

Conceptually:

```text
train      → apprendre les paramètres
validation → choisir hyperparamètres / variantes
final test → estimation finale
```

Cross-validation often allows replacing a fixed validation set.

# 10. The test set is a vault

The following operations **must not use the test set**:

- calculating mean and standard deviation of a scaler;
- imputing values;
- selecting variables;
- performing PCA;
- choosing hyperparameters;
- deciding on a classification threshold;
- selecting the best model;
- choosing a transformation after looking at the test score.

Otherwise, the test is no longer truly independent.

# 11. Data leakage: data leakage

A leak occurs when the model has access during training to information that would not actually be available at prediction time.

## 11.1 Preprocessing leakage

Bad:

```python
from sklearn.preprocessing import StandardScaler

X_scaled = StandardScaler().fit_transform(X)
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y)
```

The scaler has learned information about all `X`, including the future test set.

Correct: use a `Pipeline`.

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000),
)
```

## 11.2 Target leakage

Examples:

- use the closing date to predict whether a ticket will be closed;
- use a cancellation invoice to predict cancellation;
- use the final diagnosis to predict the initial diagnosis;
- aggregate events occurring after the prediction time.

## 11.3 Temporal Leakage

The split must reproduce the real future:

```text
passé → entraînement
futur → test
```

A `train_test_split(shuffle=True)` can be completely wrong for certain time series.

# 12. Data Exploration: Only with the Training Part

After isolating the test:

```python
train_df = X_train.assign(target=y_train)
```

Examine:

```python
train_df.info()
train_df.describe(include="all")
train_df.isna().mean().sort_values(ascending=False)
```

Questions:

- missing values?
- duplicates?
- highly asymmetric distributions?
- rare categories?
- quasi-constant variables?
- variables impossible at inference time?
- groups or dependencies between rows?
- timestamps?
- inconsistent units?

# 13. Always Build a Baseline

A baseline serves to verify that the model actually adds value.

Classification:

```python
from sklearn.dummy import DummyClassifier

baseline = DummyClassifier(strategy="prior")
baseline.fit(X_train, y_train)
```

Regression:

```python
from sklearn.dummy import DummyRegressor

baseline = DummyRegressor(strategy="median")
baseline.fit(X_train, y_train)
```

A complex model that does not clearly outperform a simple baseline is a warning sign.

# 14. Preprocess Heterogeneous Variables

In a real table, you often find:

- numerical;
- categorical;
- boolean;
- dates;
- text;
- missing values.

`ColumnTransformer` allows applying different treatments depending on the columns.

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression

numeric_features = ["age", "income", "tenure"]
categorical_features = ["country", "plan"]

numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

categorical_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("onehot", OneHotEncoder(handle_unknown="ignore")),
])

preprocessor = ColumnTransformer([
    ("num", numeric_pipeline, numeric_features),
    ("cat", categorical_pipeline, categorical_features),
])

model = Pipeline([
    ("preprocess", preprocessor),
    ("classifier", LogisticRegression(max_iter=1000)),
])
```

The key idea is:

```text
prétraitement + modèle = un seul estimateur
```

# 15. Missing Values

Three general strategies:

1. remove certain observations/variables;
2. impute;
3. use an estimator that can handle some missing values natively.

## 15.1 Simple Imputation

```python
SimpleImputer(strategy="median")
```

or:

```python
SimpleImputer(strategy="most_frequent")
```

## 15.2 Add a Missingness Indicator

A missing value can carry information:

```python
SimpleImputer(strategy="median", add_indicator=True)
```

But be careful: the mechanism of missing data can itself change between training and production.

# 16. Scaling

Not all models react the same way to scaling.

Often important:

- regularized logistic regression;
- SVM;
- k-NN;
- PCA;
- distance-based methods.

Often less necessary for:

- decision trees;
- Random Forest;
- tree-based Gradient Boosting.

Standardization:

```python
StandardScaler()
```

Standardization does not imply that the distribution becomes normal.

# 17. Categorical Variables

## 17.1 One-Hot Encoding

```python
OneHotEncoder(handle_unknown="ignore")
```

Advantage: does not create an artificial order.

## 17.2 Ordinal Encoding

Save for categories that are genuinely ordered or for models that can leverage this with caution.

```text
faible < moyen < élevé
```

Do not encode arbitrarily:

```text
France=0, Allemagne=1, Espagne=2
```

and then assume that `Spain > Germany > France` makes sense.

# 18. Text in a Classic Pipeline

For many problems, TF-IDF + linear model remains an extremely strong baseline.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

text_model = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2), min_df=2),
    LogisticRegression(max_iter=1000),
)
```

A Transformer is not automatically necessary.

# 19. Feature Engineering

Creating a feature means explicitly representing useful information.

Examples:

```text
timestamp        → heure, jour de semaine, ancienneté
prix + quantité  → montant
événements       → nombre sur les 7 derniers jours
coordonnées      → distance à un point
texte court      → longueur, mots-clés, TF-IDF
```

> [!warning]
> A feature calculated from the future creates leakage, even if the formula is perfectly correct.

# 20. Estimator, Transformer, Predictor: scikit-learn API

Trainable object:

```python
obj.fit(X_train, y_train)
```

Transformer:

```python
X2 = transformer.transform(X)
```

Predictor:

```python
y_pred = model.predict(X)
```

Probabilities:

```python
y_proba = model.predict_proba(X)
```

Raw decision score:

```python
score = model.decision_function(X)
```

The consistency of this API allows composing the processing steps.

# 21. Learned Parameters and Hyperparameters

Learned parameters:

- coefficients of a regression;
- thresholds of a tree;
- centroids of K-Means.

Hyperparameters:

- `C` of logistic regression/SVM;
- maximum tree depth;
- number of trees;
- number of neighbors;
- number of PCA components.

Hyperparameters are chosen **without consulting the final test**.

# 22. Underfitting and Overfitting

## 22.1 Underfitting

The model is too simple to capture the signal.

```text
train faible
validation faible
```

## 22.2 Overfitting

The model learns the training data too finely.

```text
train très bon
validation nettement moins bonne
```

## 22.3 Bias-Variance Tradeoff

A useful representation:

```text
modèle trop simple ───────── modèle adapté ───────── modèle trop flexible
      biais ↑                     équilibre                  variance ↑
```

# 23. Regularization

Regularization limits the effective complexity of the model.

## 23.1 Ridge / L2

Penalizes large coefficients squared.

## 23.2 Lasso / L1

Can drive some coefficients to zero.

## 23.3 Elastic Net

Combines L1 and L2.

In scikit-learn linear models, parameter conventions differ across classes. Always verify the API of the estimator used.

# 24. Cross-Validation

Cross-validation evaluates multiple splits of the training set.

```python
from sklearn.model_selection import cross_validate

scores = cross_validate(
    model,
    X_train,
    y_train,
    cv=5,
    scoring=["accuracy", "f1"],
)
```

Reporting only a mean score can mask variability:

```python
scores["test_f1"].mean()
scores["test_f1"].std()
```

# 25. Choosing the Right Splitter

| Data Structure | Typical Splitter |
|---|---|
| Independent observations | KFold |
| Classification with class proportions to preserve | StratifiedKFold |
| Multiple rows per patient/client/machine | GroupKFold |
| Groups + classes | StratifiedGroupKFold |
| Temporal order | TimeSeriesSplit or business-specific temporal split |

## 25.1 Groups

```python
from sklearn.model_selection import GroupKFold, cross_val_score

cv = GroupKFold(n_splits=5)
scores = cross_val_score(model, X, y, groups=customer_id, cv=cv)
```

Having the same client in both train and validation can produce an unrealistic estimate if the system must generalize to new clients.

# 26. Time Series

The future must not inform the past.

Conceptual example:

```text
fold 1 : [train train] [validation]
fold 2 : [train train train] [validation]
fold 3 : [train train train train] [validation]
```

With scikit-learn:

```python
from sklearn.model_selection import TimeSeriesSplit

cv = TimeSeriesSplit(n_splits=5)
```

However, an explicit business-specific split by date is sometimes more readable and more faithful to real deployment.

# 27. Nested Cross-Validation

If you want to properly compare tuning procedures, you can use nested cross-validation:

```text
boucle externe → estime la généralisation
boucle interne → choisit les hyperparamètres
```

This is particularly useful in small datasets and scientific experiments.

# 28. Hyperparameter Tuning

## 28.1 GridSearchCV

Tests an explicit grid.

```python
from sklearn.model_selection import GridSearchCV

search = GridSearchCV(
    model,
    param_grid={
        "classifier__C": [0.01, 0.1, 1, 10],
    },
    scoring="roc_auc",
    cv=5,
    n_jobs=-1,
)
```

## 28.2 RandomizedSearchCV

Often more efficient when the space is large.

```python
from scipy.stats import loguniform
from sklearn.model_selection import RandomizedSearchCV

search = RandomizedSearchCV(
    model,
    param_distributions={
        "classifier__C": loguniform(1e-4, 1e2),
    },
    n_iter=30,
    scoring="roc_auc",
    cv=5,
    random_state=42,
    n_jobs=-1,
)
```

Tuning does not replace a good problem formulation.

# 29. Metrics: Choose What Matches Real Costs

A metric is not just a formula. It is an approximate translation of what we consider a good error.

# 30. Confusion Matrix

For binary classification:

```text
                   prédit négatif    prédit positif
réel négatif             TN                FP
réel positif             FN                TP
```

The following metrics derive from this.

# 31. Accuracy

```text
(TP + TN) / total
```

Simple but potentially misleading in imbalanced classes.

Example: 99.9% of normal transactions.

A model that always predicts "normal" achieves 99.9% accuracy and detects 0 fraud.

# 32. Precision

Of the predicted positives, how many are actually positive?

```text
TP / (TP + FP)
```

Prefer when false positives are costly.

# 33. Recall

Of the actual positives, how many were detected?

```text
TP / (TP + FN)
```

Prefer when missing a positive is costly.

# 34. F1-Score

Harmonic mean of precision/recall:

```text
F1 = 2 × precision × recall / (precision + recall)
```

It does not explicitly account for true negatives.

# 35. ROC-AUC

Measures ranking ability across all thresholds.

A general-purpose tool, but may give an overly favorable impression when the positive class is very rare.

# 36. Precision-Recall AUC

Often informative when the positive class is rare.

The baseline level depends on the prevalence of the positive class.

# 37. Log Loss

Evaluates predicted probabilities and heavily penalizes confident but wrong predictions.

It is useful when good probabilities are needed rather than just a final class.

# 38. Brier Score

For binary probabilistic classification, measures the quadratic error of probabilities.

It is useful for discussing calibration.

# 39. Multiclass Metrics

Averages can be:

- `macro`: each class weighs equally;
- `weighted`: weighted by support;
- `micro`: global aggregation of decisions.

These variants address different questions.

# 40. Regression Metrics

## 40.1 MAE

```text
mean absolute error
```

Interpretable in the target's unit and relatively robust to large outliers.

## 40.2 MSE

Large errors are more heavily penalized.

## 40.3 RMSE

Square root of MSE, thus expressed in the target's unit.

## 40.4 R²

Compares the model to a reference based on the mean. An R² can be negative on an evaluation set.

## 40.5 MAPE

Can become unstable when the true value is close to zero. Do not use it mechanically.

# 41. The classification threshold is a decision

`predict()` applies an implicit threshold choice or a rule specific to the estimator. However, the useful threshold depends on the business context.

```python
proba = model.predict_proba(X_valid)[:, 1]
y_pred = proba >= 0.30
```

Choosing `0.30` because it optimizes a business trade-off is very different from assuming that `0.5` is universal.

> [!warning]
> The threshold must be chosen on validation, not on the final test set.

# 42. Probability calibration

A model is well-calibrated if, among observations it assigns approximately 0.8, roughly 80% are positive in the long run.

Scikit-learn provides, among others:

```python
from sklearn.calibration import CalibratedClassifierCV

calibrated = CalibratedClassifierCV(base_model, method="sigmoid", cv=5)
```

Recent versions also offer additional calibration methods. Always check the documentation for the version in use.

# 43. Linear regression

Model:

```text
y ≈ β0 + β1 x1 + β2 x2 + ... + βp xp
```

Strengths:

- simple;
- fast;
- solid baseline;
- interpretable with caution.

Limitations:

- primarily linear relationships without transformations;
- sensitive to redundant variables depending on the objective;
- potentially dangerous extrapolation.

# 44. Ridge, Lasso, ElasticNet

Scikit-learn examples:

```python
from sklearn.linear_model import Ridge, Lasso, ElasticNet
```

These models are useful when there are many variables or multicollinearity.

# 45. Logistic regression

Despite its name, it is a **classification** model.

```python
from sklearn.linear_model import LogisticRegression

clf = LogisticRegression(max_iter=1000)
```

Strengths:

- excellent baseline;
- probabilistic output;
- fast;
- inspectable coefficients;
- efficient with sparse representations like TF-IDF.

# 46. k-Nearest Neighbors (k-NN)

```python
from sklearn.neighbors import KNeighborsClassifier
```

Idea: predict based on the closest neighbors.

Sensitivities:

- scaling;
- choice of distance;
- high dimension;
- inference cost;
- variable density.

# 47. Naive Bayes

Probabilistic family assuming strong conditional independence between features.

Very useful in certain text problems and as a fast baseline.

```python
from sklearn.naive_bayes import MultinomialNB
```

# 48. Support Vector Machines

```python
from sklearn.svm import SVC, LinearSVC
```

Strengths:

- powerful models on small to medium-sized data;
- kernels for non-linear boundaries;
- efficient linear version in high-dimensional sparse data.

Points to watch:

- scaling;
- cost on large datasets;
- probabilities from `SVC` have an additional cost;
- tuning of `C`, `gamma`, kernel.

# 49. Decision tree

```python
from sklearn.tree import DecisionTreeClassifier
```

Advantages:

- non-linear relationships;
- interactions;
- no mandatory scaling;
- visually explainable for small trees.

Limitations:

- high variance;
- easy overfitting;
- piecewise boundaries.

# 50. Random Forest

```python
from sklearn.ensemble import RandomForestClassifier
```

Combines many trees built on samples and variable subsets.

Advantages:

- robust;
- good tabular baseline;
- little numerical preprocessing;
- non-linear interactions.

Limitations:

- large models;
- probabilities sometimes poorly calibrated;
- importance based on impurity is often misinterpreted.

# 51. Extra Trees

```python
from sklearn.ensemble import ExtraTreesClassifier
```

Adds more randomization in splits than Random Forest. Can be an excellent tabular baseline.

# 52. Gradient Boosting

Boosting builds models sequentially to correct previous errors.

Scikit-learn provides, among others:

```python
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.ensemble import HistGradientBoostingClassifier
```

`HistGradientBoosting*` is particularly interesting for larger datasets.

# 53. XGBoost, LightGBM, and CatBoost

These external libraries are very popular for tabular data.

They are not part of scikit-learn, but often provide a compatible API.

Do not choose them solely because they are reputed to be high-performing.

- verify licenses and deployment constraints;
- compare to a scikit-learn baseline;
- validate in the same manner;
- check categorical types and missing values;
- record versions precisely.

# 54. Voting and Stacking

Heterogeneous model ensembles:

```python
from sklearn.ensemble import VotingClassifier, StackingClassifier
```

An ensemble can improve performance but increases:

- complexity;
- computational cost;
- monitoring surface;
- explanation difficulty.

# 55. Clustering

Clustering seeks groups without supervised labels.

Note: a cluster is not automatically a business category "real" one.

# 56. K-Means

```python
from sklearn.cluster import KMeans
```

Implicit assumptions: groups are relatively compact and representable by centroids in the chosen space.

Sensitivity:

- scaling;
- irrelevant variables;
- choice of `k`;
- outliers.

# 57. DBSCAN

```python
from sklearn.cluster import DBSCAN
```

Advantages:

- does not require `k`;
- detects noise;
- clusters of non-spherical shapes.

Challenges:

- choice of `eps`;
- varying densities;
- insufficiently discriminative distances in high dimension.

# 58. HDBSCAN

Scikit-learn provides an HDBSCAN estimator in modern versions.

It handles varying densities better in many cases, but remains dependent on representation and hyperparameters.

# 59. PCA

Principal Component Analysis: linear dimensionality reduction.

```python
from sklearn.decomposition import PCA
```

Use cases:

- exploratory visualization;
- compression;
- denoising;
- reduction of collinearity.

PCA must be learned **in the pipeline**, so only on training folds.

# 60. TruncatedSVD

Often more suitable for sparse matrices, for example TF-IDF:

```python
from sklearn.decomposition import TruncatedSVD
```

# 61. Anomaly Detection

Examples:

```python
from sklearn.ensemble import IsolationForest
from sklearn.neighbors import LocalOutlierFactor
from sklearn.svm import OneClassSVM
```

A mathematical anomaly is not necessarily a fraud, failure, or attack. The score must be linked to the business phenomenon.

# 62. Imbalanced Classes

Possible solutions:

- choose appropriate metrics;
- adjust the threshold;
- `class_weight`;
- undersampling;
- oversampling;
- adapted algorithms;
- collect more rare cases.

> [!warning]
> Resampling must be performed **within training folds**, never before the validation split.

For methods like SMOTE, use `imbalanced-learn` and its adapted pipelines.

# 63. Why accuracy is not the solution to imbalance

The problem is not that imbalance "breaks" all models. It mainly breaks certain intuitions and renders several metrics uninformative.

Ask:

```text
quel type d'erreur coûte combien ?
```

# 64. Business Cost and Decision Matrix

Example:

| Event | Cost |
|---|---:|
| false positive | 5 € |
| false negative | 500 € |
| true positive handled | 20 € |
| manual investigation | 10 € |

We can then choose a threshold that minimizes expected cost instead of mechanically optimizing F1.

# 65. Interpretability: What are we talking about?

Multiple levels:

- global model understanding;
- global variable importance;
- explanation of a prediction;
- score sensitivity;
- behavior audit by subpopulation.

No technique automatically transforms a predictive correlation into causality.

# 66. Coefficients of Linear Models

Coefficients can be interpreted only considering:

- scaling;
- encoding;
- interactions;
- collinearity;
- the link between model and causal phenomenon.

# 67. Tree Feature Importance

Importance based on impurity reduction can favor certain variables, especially those with high cardinality.

Do not read it as:

```text
importance élevée = cause importante
```

# 68. Permutation Importance

Scikit-learn provides:

```python
from sklearn.inspection import permutation_importance

result = permutation_importance(
    model,
    X_valid,
    y_valid,
    n_repeats=20,
    random_state=42,
)
```

Principle: shuffle a variable and measure performance drop.

Correlated variables can complicate interpretation.

# 69. Partial Dependence and ICE

```python
from sklearn.inspection import PartialDependenceDisplay
```

These tools visualize the average or individual model response while varying certain features.

Beware of unrealistic value combinations and highly correlated features.

# 70. SHAP and External Tools

SHAP can be useful for locally or globally explaining certain models.

However:

- it is not causal evidence;
- the choice of background matters;
- correlated variables complicate attributions;
- the cost can become high.

# 71. Correlation Is Not Causation

A predictive model may exploit:

- a proxy;
- a consequence;
- a selection bias;
- a historical policy;
- a confounding variable.

To answer "what would happen if we intervened?", standard prediction is generally insufficient. Causal inference tools or appropriate experimentation are required.

# 72. Subgroup Robustness

A good global score can mask poor performance on certain groups.

Evaluate:

- classes;
- regions;
- equipment;
- periods;
- demographic groups when legally and ethically appropriate;
- data quality levels.

# 73. Fairness

Fairness is not a single universal metric.

Criteria can be incompatible with each other when base rates differ.

Minimal approach:

1. define the harm to avoid;
2. identify the affected groups;
3. measure the disparities;
4. analyze the causes;
5. document the trade-offs;
6. monitor after deployment.

Useful library: Fairlearn.

# 74. Reproducibility

A reproducible experiment records:

- Git code;
- data version or extraction query;
- library versions;
- parameters;
- seeds;
- splitter;
- metrics;
- final model;
- date and environment.

# 75. `random_state` Is Not a Magic Wand

Setting a seed improves reproducibility but does not guarantee:

- bitwise determinism across all platforms;
- stability against new library versions;
- methodological validity;
- statistical robustness.

It is important to understand which steps are random.

# 76. Preparing a Python Environment

Example with `venv`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install scikit-learn pandas numpy matplotlib jupyter
```

Verify:

```bash
python -c "import sklearn; print(sklearn.__version__)"
```

To freeze the environment:

```bash
python -m pip freeze > requirements-lock.txt
```

In a real project, prefer a dependency management tool and an appropriate lockfile for the chosen workflow over an uncontrolled `freeze`.

# 77. Version Inspection

Scikit-learn can display system information:

```python
import sklearn
sklearn.show_versions()
```

Keeping this information with important experiments facilitates diagnosis.

# 78. Building a Complete Tabular Pipeline

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

numeric = ["age", "amount", "tenure"]
categorical = ["country", "segment"]

preprocess = ColumnTransformer([
    (
        "num",
        Pipeline([
            ("imputer", SimpleImputer(strategy="median")),
            ("scaler", StandardScaler()),
        ]),
        numeric,
    ),
    (
        "cat",
        Pipeline([
            ("imputer", SimpleImputer(strategy="most_frequent")),
            ("onehot", OneHotEncoder(handle_unknown="ignore")),
        ]),
        categorical,
    ),
])

pipeline = Pipeline([
    ("preprocess", preprocess),
    ("model", LogisticRegression(max_iter=2000)),
])
```

# 79. Evaluating Multiple Models Without Duplication of Preprocessing

```python
from sklearn.base import clone
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_validate, StratifiedKFold

candidates = {
    "logreg": LogisticRegression(max_iter=2000),
    "rf": RandomForestClassifier(n_estimators=400, random_state=42),
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

for name, estimator in candidates.items():
    candidate = clone(pipeline)
    candidate.set_params(model=estimator)
    scores = cross_validate(
        candidate,
        X_train,
        y_train,
        cv=cv,
        scoring=["roc_auc", "average_precision"],
        n_jobs=-1,
    )
    print(name, scores["test_roc_auc"].mean())
```

# 80. Do Not Choose the Best Model Based on a Minor Difference

If two models have:

```text
AUC 0.842 ± 0.019
AUC 0.844 ± 0.022
```

it is rarely reasonable to declare the second "better" solely due to `0.002`.

Also consider:

- uncertainty;
- latency;
- memory;
- explainability;
- operational complexity;
- stability;
- maintenance cost.

# 81. Learning Curves

They help visualize the effect of data quantity.

Questions:

- does more data seem useful?
- is the model limited by its bias?
- is variance high?

Scikit-learn provides `learning_curve` and associated visualizations.

# 82. Validation Curves

They show train/validation score as a function of an hyperparameter.

They are useful pedagogically to visualize the complexity trade-off.

# 83. Training Error ≠ Generalization Error

Never report solely:

```python
model.score(X_train, y_train)
```

as proof that a model works.

# 84. Final Evaluation

After freezing:

- pipeline;
- variables;
- hyperparameters;
- threshold;
- main metrics;

retrain according to the chosen protocol and evaluate **once** on the final test.

Also keep intervals/uncertainties when relevant.

# 85. Error Analysis

After a global score, examine failure cases:

```text
faux positifs
faux négatifs
erreurs extrêmes
sous-groupes faibles
périodes faibles
valeurs manquantes
cas hors distribution
```

This step often generates more ideas than randomly changing algorithms.

# 86. Random Split or Realistic Split?

The right test is the one that resembles the deployment scenario.

Examples:

- new patient → patient split;
- future month → temporal split;
- new site → site split;
- new machine → machine split;
- new independent lines → random split, possibly acceptable.

# 87. Distribution Shift

In production, the distribution can change.

Common types:

- covariate shift: `P(X)` changes;
- prior shift: `P(y)` changes;
- concept drift: the relationship between `X` and `y` changes;
- data collection or schema changes.

A model valid in the lab can become poor without any model file being modified.

# 88. Out-of-Distribution

A model is often constrained to make a prediction even for an observation far outside its training domain.

Sometimes it's necessary to plan for:

```text
si hors domaine → abstention / revue humaine / fallback
```

# 89. Abstention

Example:

```text
p < 0.2          → classe négative
0.2 ≤ p ≤ 0.8    → revue humaine
p > 0.8          → classe positive
```

Abstention can be safer than forcing a binary decision everywhere.

# 90. Model Persistence

Several options exist:

| Format | Usage | Caution Point |
|---|---|---|
| ONNX | Python-independent inference | partial model coverage |
| skops.io | scikit-learn object with more controlled loading | required Python dependencies |
| joblib | practical and efficient for large arrays | based on pickle |
| pickle | native Python | possible code execution during loading |
| cloudpickle | custom Python objects | same risks + compatibility |

> [!danger]
> **Never load an untrusted `pickle`, `joblib`, or `cloudpickle`.** Their deserialization can execute arbitrary code.

# 91. Example `skops.io`

```python
import skops.io as sio

sio.dump(model, "model.skops")
```

Before loading an external file, inspect unapproved types according to the `skops.io` documentation.

# 92. Example ONNX

ONNX is interesting when you only want to serve predictions without reconstructing the full Python object.

Not all pipelines or extensions are necessarily convertible.

# 93. Serialized Model Compatibility

Scikit-learn does not guarantee loading a model in a different version than the one used for training.

Keep:

```text
artifact + environnement + versions + code + schéma des features
```

# 94. The Model Is Only Part of the Product

In production:

```mermaid
graph LR
    A[Source de données] --> B[Validation schéma]
    B --> C[Feature pipeline]
    C --> D[Modèle]
    D --> E[Post-traitement / seuil]
    E --> F[Décision]
    F --> G[Logs / feedback]
    G --> H[Monitoring]
```

A schema or feature engineering error can be more critical than a model error itself.

# 95. Input Schema Validation

At minimum, check:

- expected columns;
- types;
- units;
- plausible ranges;
- new categories;
- missing values;
- timezone;
- order or names of features.

# 96. Online Inference vs Batch Inference

## Batch

```text
chaque nuit → fichier de prédictions
```

Advantages: simplicity, controlled cost, easy observability.

## Online

```text
requête → prédiction immédiate
```

Additional constraints:

- latency;
- availability;
- autoscaling;
- timeouts;
- fallback;
- API versioning.

Only choose real-time if the decision truly requires it.

# 97. Latency, Throughput, and Cost

Evaluate the model across multiple dimensions:

```text
qualité prédictive
latence p50/p95/p99
débit
mémoire
CPU/GPU
taille d'artifact
coût d'infrastructure
```

A 0.001 AUC gain does not always justify a tenfold cost increase.

# 98. Data Monitoring

Monitor per feature:

- missing value rate;
- mean/median/quantiles;
- new categories;
- cardinality;
- volumes;
- bounds;
- distribution.

# 99. Prediction Monitoring

Monitor:

- score distribution;
- class proportions;
- abstention rate;
- volumes;
- latency;
- system errors.

A variation is not automatically a problem, but it must be explainable.

# 100. Real Performance Monitoring

When labels return later, recalculate metrics over time windows:

```text
semaine / mois / version du modèle / segment
```

The label may arrive weeks later. It's important to distinguish immediate input monitoring from delayed performance monitoring.

# 101. Retraining

Retrain:

- periodically;
- when a drift indicator exceeds a threshold;
- when a sufficient volume of new labels is available;
- after product change or data collection.

Automatic retraining without safeguards can learn data corruption or undesirable changes.

# 102. Champion / Challenger

A prudent strategy:

```text
champion   → modèle actuellement servi
challenger → candidat évalué en parallèle
```

The challenger is promoted only after predefined criteria.

# 103. Shadow deployment

The new model receives the same requests but its predictions do not yet drive decisions.

This allows comparison of:

- latency;
- stability;
- distribution;
- prediction differences.

# 104. A/B testing

An A/B test measures the impact of the **system on actual behavior**, not just an offline metric.

Caution: randomization, group contamination, seasonality, and safeguard metrics.

# 105. ML Security

Risks:

- dangerous deserialization;
- malicious training data;
- poisoning;
- input manipulation;
- information exfiltration;
- compromised dependencies;
- uncontrolled open endpoints;
- secrets in notebooks and artifacts.

# 106. Personal data

A model may indirectly process or memorize sensitive information.

Questions:

- legal basis;
- minimization;
- retention period;
- individual rights;
- traceability;
- sensitive categories;
- automated decisions;
- data transfers.

See [[Règlement Général sur la Protection des Données (RGPD)]].

# 107. Model documentation

An operational model should have a card describing:

```text
objectif
population
features
cible
période d'entraînement
métriques
split
limites connues
sous-groupes
seuil
dépendances
version de code
propriétaire
procédure de rollback
```

# 108. Model card

A model card can formalize:

- intended uses;
- out-of-scope uses;
- performance;
- bias;
- data;
- ethical considerations;
- limitations.

The document must stay synchronized with the actually deployed version.

# 109. Experiment tracking

Options include:

- structured files in Git;
- MLflow;
- Weights & Biases;
- DVC;
- internal tools.

The principle is more important than the tool: **being able to reconstruct why this model was the one deployed**.

# 110. Versioned data

Git is generally unsuitable for large binary datasets.

Solutions:

- versioned object storage;
- DVC;
- lakehouse/table snapshot;
- SQL query + source snapshot;
- checksum and manifest.

See also [[git]] and handling large artifacts.

# 111. Notebooks: useful but not production architecture

A notebook is excellent for:

- exploration;
- visualization;
- demonstration;
- interactive experimentation.

For a reproducible pipeline, move stable functions to importable and testable modules.

# 112. Unit tests around ML

Test:

- transformations;
- schema;
- absence of forbidden columns;
- minimal stability;
- serialization;
- empty input;
- unknown categories;
- missing values;
- behavior on known cases.

# 113. Property tests

Examples:

```text
la probabilité reste entre 0 et 1
une entrée invalide est rejetée
toutes les colonnes attendues sont produites
le pipeline accepte une catégorie inconnue
```

# 114. Regression tests

Keep a small reference test set and verify that an update does not drastically change predictions without explanation.

# 115. Deep learning or classical machine learning?

Classical ML often excellent for:

- structured tables;
- moderate volumes;
- sparse data;
- low latency needs;
- interpretability;
- quick baseline.

Deep learning often relevant for:

- images;
- audio;
- rich text;
- complex representations;
- very large data;
- transfer of pre-trained models.

This is not an absolute boundary.

# 116. Why a more modern model is not automatically better

Always compare:

```text
baseline simple
modèle linéaire
ensemble d'arbres
modèle spécialisé
```

on **the same validation protocol**.

# 117. Embeddings + classical model

A common hybrid approach:

```text
texte/image → embeddings → LogisticRegression / SVM / k-NN / clustering
```

This allows using a pre-trained encoder while keeping a simple prediction head.

# 118. AutoML

AutoML can automate:

- preprocessing;
- model selection;
- tuning;
- ensembles.

It cannot automatically correct for:

- a poor target;
- a business time leak;
- a poorly chosen metric;
- a poorly defined population;
- a legal issue.

# 119. Array API and Accelerators

Scikit-learn is gradually extending its support for the **Array API**, which allows certain estimators/functions to work with compatible arrays from libraries capable of using accelerators.

This support depends on the estimator and must be verified in the documentation of the version in use.

> [!note]
> "Scikit-learn supports the Array API" does not mean all its classes automatically and efficiently work on GPU.

# 120. Parallelism

Several estimators expose:

```python
n_jobs=-1
```

However, more threads/processes are not always faster due to:

- memory;
- BLAS/OpenMP oversubscription;
- data size;
- serialization cost.

Measure rather than assume.

# 121. Data Larger Than Memory

Possible solutions:

- thoughtful sampling;
- chunked reading;
- compatible `partial_fit` algorithms;
- column storage;
- distributed engine;
- reduced precision/types;
- specialized system.

Moving to Spark is not mandatory once a DataFrame grows.

# 122. Incremental Learning

Some estimators support:

```python
partial_fit(...)
```

This allows updating a model in batches.

Note: This does not automatically solve drift or time-based validation issues.

# 123. Leakage via Aggregates

Example:

```text
feature = nombre total d'achats du client sur toute sa vie
```

If predicting on January 1st but the aggregate includes February purchases, leakage occurs.

It is necessary to compute:

```text
nombre d'achats connus au 1er janvier
```

# 124. Leakage via Duplicates

Two nearly identical observations split between train and test can inflate performance.

Common cases:

- images of the same object;
- segments of the same document;
- repeated lines;
- closely measured data from the same patient;
- versions of the same event.

# 125. Leakage via Global Normalization

Even a seemingly benign operation:

```text
soustraire la moyenne globale
```

uses the test set if the mean was calculated before the split.

Hence the importance of the pipeline.

# 126. Leakage via Feature Selection

Incorrect:

```python
selector.fit(X, y)
# puis seulement ensuite split
```

Correct: place the selector in the pipeline and validate the whole.

# 127. Leakage via Resampling

SMOTE or other oversampling before the split creates synthetic observations linked to the future validation set.

Resample only the training folds.

# 128. Leakage via Human

Leakage can also come from the workflow:

- an analyst views the test;
- modifies features;
- views the test again;
- repeats 40 times.

Even without `fit(X_test)`, the test was used to select the model.

# 129. Hyperparameter Overfitting

Testing thousands of configurations on the same validation eventually overfits the choices to that validation.

Solutions:

- nested validation;
- isolated final test;
- regularization of the search;
- limit trials without hypothesis;
- replication on an independent period.

# 130. Intentional Dataset Shift

Sometimes, we want to precisely test a difficult change:

```text
train : pays A et B
test  : pays C
```

This is not a bad split if the real scenario is "generalize to a new country."

# 131. Sampling and Population

A model learns on the available sample, not directly on "the real world."

Questions:

- who is missing from the data?
- who is overrepresented?
- how were the data collected?
- what events are never recorded?

# 132. Human Labels

When humans annotate:

- define guidelines;
- measure inter-annotator agreement;
- handle ambiguous cases;
- optionally keep multiple annotations;
- audit policy changes.

# 133. Random and Epistemic Uncertainty

Useful simplification:

- **aleatory** : inherent noise in observations;
- **epistemic** : lack of knowledge/model/data.

Classifier class probabilities do not automatically represent all system uncertainty.

# 134. Prediction Interval

In regression, a predicted point:

```text
ŷ = 123.4
```

says nothing on its own about uncertainty around that value.

Depending on the need, use prediction intervals, quantile regression, or conformal prediction.

# 135. Conformal Prediction

Conformal prediction allows producing sets/intervals with coverage guarantees under certain exchangeability assumptions.

This is a field distinct from a simple `predict_proba()`.

External libraries like MAPIE extend scikit-learn for these use cases.

# 136. Probability ≠ Truth

If a model states:

```text
risque = 0.92
```

this does not mean "92% certainty" without verifying calibration, distribution, and target definition.

# 137. Automated Decision vs Decision Support

Two architectures:

```text
modèle → action automatique
```

or:

```text
modèle → score + contexte → humain → action
```

The second schema may be preferable in cases of high consequences or high uncertainty.

# 138. Human-in-the-loop

A human in the loop is only useful if:

- they have access to additional information;
- they have time to examine it;
- their role is defined;
- their decision is logged;
- the system handles disagreements.

Otherwise, they become a cosmetic step.

# 139. Feedback Loops

A model's decision can alter future data.

Example:

```text
le modèle bloque certains clients
→ ces clients ne génèrent plus les mêmes événements
→ les données futures dépendent du modèle
```

This complicates evaluation and retraining.

# 140. Selective Labels

If only certain cases receive a final label, the dataset is biased.

Example: Only manually reviewed cases reveal actual fraud.

The model never sees the truth for cases never reviewed.

# 141. Checklist Before First Model

- [ ] business decision defined
- [ ] population defined
- [ ] observation unit defined
- [ ] prediction time defined
- [ ] target defined
- [ ] real feature availability verified
- [ ] realistic split defined
- [ ] isolated test set
- [ ] baseline defined
- [ ] primary metric linked to business cost

# 142. Checklist Before Tuning

- [ ] pipeline leak-free
- [ ] validation adapted to groups/time
- [ ] baseline beaten
- [ ] error distribution examined
- [ ] secondary metrics chosen
- [ ] reasonable computation time
- [ ] hyperparameter space justified

# 143. Checklist Before Final Test

- [ ] architecture frozen
- [ ] features frozen
- [ ] hyperparameters frozen
- [ ] threshold frozen
- [ ] protocol frozen
- [ ] no recent test inspection influencing these choices

# 144. Checklist Before Production

- [ ] artifact versioned
- [ ] reproducible environment
- [ ] input schema validated
- [ ] fallback defined
- [ ] monitoring defined
- [ ] alerts defined
- [ ] rollback possible
- [ ] latency tested
- [ ] serialization security verified
- [ ] personal data analyzed
- [ ] documentation/model card produced

# 145. Checklist After Production

- [ ] volume monitored
- [ ] missing data monitored
- [ ] feature distribution monitored
- [ ] score distribution monitored
- [ ] latency monitored
- [ ] feedback labels collected
- [ ] actual performance recalculated
- [ ] subgroups audited
- [ ] drift investigated
- [ ] retraining procedure tested

# 146. TP 1 — Complete Tabular Classification

Objective: Predict a binary target from numerical and categorical variables.

Steps:

1. load a dataset;
2. define `X` and `y`;
3. isolate 20% for testing;
4. inspect only the training set;
5. create `ColumnTransformer`;
6. create `DummyClassifier`;
7. create `LogisticRegression`;
8. create `RandomForestClassifier`;
9. compare using cross-validation;
10. choose a primary metric;
11. calibrate if necessary;
12. select the threshold on validation;
13. perform final evaluation on test;
14. write a model card.

# 147. TP 2 — detect data leakage

Create a feature intentionally:

```text
after_event_flag
```

that exists only after the target.

Compare:

```text
modèle avec fuite
modèle sans fuite
```

Explain why the first score is artificially excellent.

# 148. TP 3 — groups

Dataset: multiple measurements per user.

Compare:

```python
StratifiedKFold(...)
```

and:

```python
GroupKFold(...)
```

Interpret the difference.

# 149. TP 4 — time

Build a dated dataset.

Compare:

```text
split aléatoire
split futur
```

Search for a feature whose distribution changes over time.

# 150. TP 5 — business threshold

Assume:

```text
FP = 2 €
FN = 100 €
```

Calculate the cost for multiple thresholds:

```text
0.1
0.2
0.3
...
0.9
```

Choose the threshold minimizing cost on validation, then apply it once to the final test.

# 151. TP 6 — calibration

Compare:
- calibration curve;
- Brier score;
- log loss;

before and after `CalibratedClassifierCV`.

# 152. TP 7 — persistence and security

1. train a pipeline;
2. save with `skops.io`;
3. record versions;
4. restart an environment;
5. reload;
6. compare predictions;
7. explain why we don't load a random downloaded pickle.

# 153. TP 8 — simulated monitoring

Create two periods:

```text
T0 → distribution normale
T1 → distribution décalée
```

Compare:
- missing rate;
- quantiles;
- score distributions;
- performance if labels are available.

Define what should trigger an investigation.

# 154. Exercise — choose the metric

For each case, propose a primary metric and justify:
1. detecting serious disease;
2. automatic filtering of legitimate content;
3. electricity consumption forecasting;
4. commercial lead ranking;
5. probability of defect used to calculate financial risk.

There isn't necessarily a single correct answer.

# 155. Exercise — choose the splitter

Choose between random, stratified, group, and time-based splitting:
1. 10 rows per patient;
2. monthly sales 2015-2026;
3. independently generated artificial images;
4. transactions from 500 stores, deployment to a new store;
5. texts with multiple excerpts from the same document.

# 156. Exercise — choose an initial model

Propose a reasonable baseline:

| Case | Possible baseline |
|---|---|
| binary tabular | LogisticRegression |
| non-linear tabular | HistGradientBoosting / RandomForest |
| sparse text | LogisticRegression / LinearSVC |
| numerical regression | Ridge / HistGradientBoostingRegressor |
| simple clustering | KMeans + visualization |
| anomalies | business rules + IsolationForest |

The table is not an absolute rule.

# 157. Anti-pattern — "try all algorithms"

Problem:

```text
100 modèles × 500 hyperparamètres
```

without hypothesis or protocol:

- overfitting to validation;
- cost;
- complexity;
- difficulty of explanation.

Start with a few contrasting families and analyze errors.

# 158. Anti-pattern — preprocess once then CV

Wrong:

```python
X2 = scaler.fit_transform(X)
cross_val_score(model, X2, y)
```

The scaler has seen each validation fold.

Correct:

```python
pipe = make_pipeline(StandardScaler(), model)
cross_val_score(pipe, X, y)
```

# 159. Anti-pattern — tune on test

Wrong:

```text
modifier C → regarder test
modifier features → regarder test
modifier seuil → regarder test
```

The test becomes a hidden validation set.

# 160. Anti-pattern — explain a prediction as a cause

Wrong:

```text
SHAP(age) élevé → l'âge cause la décision réelle
```

SHAP explains the model's behavior within its mathematical framework, not causality in the real world.

# 161. Anti-pattern — remove all outliers

An outlier can be:
- an error;
- a rare real event;
- an important segment;
- fraud specifically sought.

Understand before removing.

# 162. Anti-pattern — encode an ID

A client identifier can allow the model to remember individuals.

Sometimes desired, often harmful to generalization.

# 163. Anti-pattern — forgetting the cost of data

A feature may require:

- an expensive API;
- 5 seconds of computation;
- data unavailable in real time;
- missing consent.

A feature that works well offline may be unusable in production.

# 164. Anti-pattern — ignoring preprocessing at serving

The service must apply exactly the same transformation as training.

Hence the benefit of serializing the **full pipeline** rather than just the final estimator.

# 165. Anti-pattern — confusing drift and failure

A different distribution is not necessarily bad: a marketing campaign may intentionally change the population.

A drift alert should trigger a **review**, not automatically a rollback.

# 166. Anti-pattern — retraining without reliable labels

Automatically retraining on recent data without verifying the target can amplify:

- bugs;
- fraud;
- bias;
- data collection errors.

# 167. Anti-pattern — believing more features are always better

Additional features can:

- add noise;
- increase cost;
- create leaks;
- degrade robustness;
- complicate compliance.

# 168. Anti-pattern — "the model is at 95%"

Always ask:

```text
95 % de quoi ?
```

- accuracy?
- recall?
- AUC?
- R²?
- on train?
- on validation?
- on test?
- on which period?

# 169. Anti-pattern — leaderboard thinking

A model that ranks first on a benchmark may not be the right choice for:

- your data;
- your latency;
- your cost;
- your regulation;
- your drift;
- your maintenance.

# 170. Recommended minimal workflow

```text
1. formuler la décision
2. définir population, instant, cible
3. isoler le test
4. explorer le train
5. baseline
6. pipeline preprocessing + modèle
7. validation adaptée
8. analyse d'erreurs
9. tuning mesuré
10. seuil/calibration
11. test final
12. packaging
13. monitoring
14. retraining contrôlé
```

# 171. Clean, compact classification example

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    stratify=y,
    random_state=42,
)

num = X.select_dtypes(include="number").columns
cat = X.select_dtypes(exclude="number").columns

preprocess = ColumnTransformer([
    ("num", Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scale", StandardScaler()),
    ]), num),
    ("cat", Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encode", OneHotEncoder(handle_unknown="ignore")),
    ]), cat),
])

model = Pipeline([
    ("preprocess", preprocess),
    ("classifier", LogisticRegression(max_iter=2000)),
])

model.fit(X_train, y_train)
proba = model.predict_proba(X_test)[:, 1]
pred = model.predict(X_test)

print("ROC-AUC:", roc_auc_score(y_test, proba))
print(classification_report(y_test, pred))
```

This example is intentionally simple. In a real project, the choice of split, threshold, and metrics should be determined by the scenario.

# 172. Clean, compact regression example

```python
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.impute import SimpleImputer
from sklearn.metrics import mean_absolute_error, root_mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
)

numeric = X.select_dtypes(include="number").columns

model = Pipeline([
    ("preprocess", ColumnTransformer([
        ("num", SimpleImputer(strategy="median"), numeric),
    ], remainder="drop")),
    ("regressor", HistGradientBoostingRegressor(random_state=42)),
])

model.fit(X_train, y_train)
pred = model.predict(X_test)

print("MAE:", mean_absolute_error(y_test, pred))
print("RMSE:", root_mean_squared_error(y_test, pred))
```

# 173. Scikit-learn: what to prioritize learning

To become autonomous, first master:

```text
train_test_split
Pipeline / make_pipeline
ColumnTransformer
SimpleImputer
OneHotEncoder
StandardScaler
cross_validate
KFold / StratifiedKFold / GroupKFold / TimeSeriesSplit
GridSearchCV / RandomizedSearchCV
metrics
DummyClassifier / DummyRegressor
LogisticRegression / Ridge
RandomForest / HistGradientBoosting
permutation_importance
```

Then expand according to the problem.

# 174. What to remember

> [!summary]
> A good machine learning project is not the one that uses the most impressive algorithm. It is the one where **the question is properly formulated, the data is temporally and methodologically consistent, the test is truly independent, the metric aligns with the actual cost, the pipeline prevents leaks, the result is reproducible, and the behavior in production is monitored**.

Essential habits:

1. **split before fit**;
2. **pipeline for all learned preprocessing**;
3. **validation matching the real world**;
4. **baseline before sophistication**;
5. **metric and threshold tied to decision**;
6. **final test truly final**;
7. **interpretation ≠ causality**;
8. **artifacts + environment + code versioned**;
9. **monitoring after deployment**;
10. **retrain only with a controlled protocol**.

# 175. Official references and reference resources

## scikit-learn

- Stable documentation: <https://scikit-learn.org/stable/>
- Getting Started: <https://scikit-learn.org/stable/getting_started.html>
- User Guide: <https://scikit-learn.org/stable/user_guide.html>
- Cross-validation: <https://scikit-learn.org/stable/modules/cross_validation.html>
- Common pitfalls: <https://scikit-learn.org/stable/common_pitfalls.html>
- Model persistence: <https://scikit-learn.org/stable/model_persistence.html>
- Inspection: <https://scikit-learn.org/stable/inspection.html>
- Metrics and scoring: <https://scikit-learn.org/stable/modules/model_evaluation.html>

## Ecosystem

- NumPy: <https://numpy.org/>
- pandas: <https://pandas.pydata.org/>
- SciPy: <https://scipy.org/>
- Matplotlib: <https://matplotlib.org/>
- imbalanced-learn: <https://imbalanced-learn.org/>
- Fairlearn: <https://fairlearn.org/>
- ONNX: <https://onnx.ai/>
- skops: <https://skops.readthedocs.io/>

## Links to connect in this repository

- [[Python]]
- [[Numpy]]
- [[Pandas]]
- [[Mathplotlib]]
- [[Data Mining en Python]]
- [[notions d algèbre linéaire et de dérivation]]
- [[Les CNN et RNN]]
- [[Les transformers]]
- [[Les RAGs]]
- [[Règlement Général sur la Protection des Données (RGPD)]]

# 176. Glossary

## Accuracy

Total proportion of correct predictions.

## AUC

Area under a performance curve, for example ROC-AUC.

## Baseline

Simple reference that a more complex model must beat.

## Calibration

Correspondence between predicted probability and observed frequency.

## Classification

Prediction of a category or class.

## Concept drift

Change in the relationship between inputs and target.

## Cross-validation

Repeated evaluation on multiple train/validation splits.

## Data leakage

Use of information unavailable at the time of real prediction.

## Estimator

scikit-learn object that can be trained with `fit`.

## Feature

Input variable provided to the model.

## Feature engineering

Construction of useful representations from raw data.

## Generalization

Ability to perform well on new observations.

## Hyperparameter

Parameter chosen before/after validation, but not directly learned by `fit`.

## Inference

Use of the trained model to produce a prediction.

## Label

Target value known during supervised learning.

## Metric

Quantitative measure of the quality or cost of predictions.

## Model

Parametrized function or structure learned from data.

## Overfitting

Excessive adaptation to training data.

## Pipeline

Chain of transformations and estimator treated as a single object.

## Precision

Proportion of predicted positives that are actually positive.

## Recall

Proportion of actual positives detected.

## Regression

Prediction of a numerical quantity.

## Regularization

Mechanism limiting the effective complexity of the model.

## Target

Variable to be predicted.

## Test set

Isolated set used for final estimation.

## Training set

Data used to learn parameters.

## Transformer

Object transforming `X` after optional learning of parameters.

## Underfitting

Model too simple or signal insufficiently captured.

## Validation

Step used to compare choices without using the final test.

# 177. Quick Decision Table

| Situation | First thought |
|---|---|
| balanced binary target | LogisticRegression + ROC-AUC + confusion matrix |
| positive class very rare | baseline + PR-AUC + precision/recall + business threshold |
| non-linear tabular data | HistGradientBoosting / RandomForest |
| many categories | pipeline with appropriate encoding, possibly specialized model |
| sparse text | TF-IDF + LogisticRegression or LinearSVC |
| multiple rows per individual | GroupKFold |
| predicting the future | time-based split |
| very small datasets | simple models + high caution regarding uncertainty |
| need for probabilities | calibration and log loss/Brier |
| need for explanation | simple baseline + permutation/PDP + business analysis |
| need for lightweight inference | measure simple pipeline / ONNX if compatible |
| data that may drift | immediate input monitoring + delayed performance monitoring |

# 178. Review Questions

1. Why is it necessary to separate the test set before preprocessing?
2. What is the difference between a learned parameter and a hyperparameter?
3. Why does `Pipeline` reduce the risk of leakage?
4. When is `GroupKFold` preferable to `KFold`?
5. Why can a random split be misleading for time-series data?
6. What is the difference between precision and recall?
7. Why can accuracy be misleading?
8. Why should the threshold be chosen on validation data?
9. What is a calibrated probability?
10. Why is feature importance not causality?
11. Why is a baseline necessary?
12. What is the difference between drift monitoring and performance monitoring?
13. Why is an unknown `pickle` dangerous?
14. Why is it necessary to preserve the training environment?
15. What does "the final test must remain final" mean?

# 179. Synthesis Mini-Project

Build an end-to-end classification system with the following constraints:

```text
- données tabulaires mixtes
- cible déséquilibrée
- plusieurs lignes par client
- label disponible 30 jours après la prédiction
- scoring quotidien en batch
```

Deliverables:

1. Formal definition of the population and prediction time;
2. Dataset schema;
3. Group and time-based split protocol;
4. Baseline;
5. Preprocessing pipeline;
6. At least two model families;
7. Cross-validation;
8. Primary metric and business cost;
9. Calibration;
10. Threshold selection;
11. Final test;
12. Error analysis;
13. Model persistence;
14. Version file;
15. Monitoring plan;
16. Model card;
17. Rollback procedure;
18. Retraining criteria.

> [!success] Success Criterion
> The project is successful if another engineer can understand **what is being predicted, with which data, according to which protocol, with which limitations, and how the system will be monitored**, even without knowing the original notebook.
