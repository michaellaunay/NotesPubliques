---
schema_version: 1
uid: 01M02EX5AW8MPA280T5GPXKXS8
titre: Data Mining in Python
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- data-science
- data-mining
- python
- apprentissage-automatique
resume: Data mining in Python, covering concepts and processes, data preparation and cleaning, text mining with NLTK and spaCy, techniques and models, evaluation, data leakage, scikit-learn pipelines, the Arrow ecosystem, and the legal framework under the GDPR and the EU AI Act.
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[Pandas]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-11-29
date_modification: 2026-12-19
date_verification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AWRSDE0RHRN96J9CKZ
empreinte_source: 1a9e113598811f5df7a9d1f124d5f9d7
---
# Course Outline

## I. Introduction to "data mining"

### 1. Fundamental Concepts of "data mining"

- Definition and objectives of "data mining"
- Historical overview and evolution of the field

### 2. "Data mining" Process

- Data understanding
- Data preparation
- Modeling
- Evaluation
- Deployment

### 3. Python in "data mining"

- Advantages of Python for "data mining"
- Python library ecosystem for data analysis

## II. Data Preparation and Cleaning

### 1. Data Exploration with Pandas

- Data manipulation with Pandas
- Data exploration and visualization techniques

### 2. Data Cleaning and Preprocessing

- Handling missing values
- Encoding categorical variables
- Normalization and standardization

### 3. Data Integration and Transformation

- Merging and aggregating data
- Dimensionality reduction techniques (PCA, t-SNE)

## III. "Data mining" Techniques and Models

### 1. Supervised Learning

- Classification algorithms (decision trees, SVM, random forests)
- Regression algorithms (linear regression, logistic regression)

### 2. Unsupervised Learning

- Clustering (K-means, DBSCAN)
- Association Rule Mining (Apriori, Eclat)

### 3. Advanced Techniques

- Deep learning with TensorFlow and Keras
- Ensemble models and boosting techniques

## IV. Model Evaluation and Optimization

### 1. Evaluation Metrics

- Metrics for classification and regression
- Cross-validation and partitioning techniques

### 2. Hyperparameter Optimization

- Grid Search and Random Search
- Automation with libraries like Hyperopt

## V. Practical Applications of "data mining"

### 1. Real-world "data mining" Projects

- Case studies and analysis of real datasets
- Industrial applications of "data mining"

### 2. Ethics and Privacy

- Ethical considerations in "data mining"
- Data privacy and security management

## VI. Practical Exercises and Projects: Analysis of fr.wikipedia.org

- Data retrieval
- Data preprocessing
- Data analysis
	- Exploration and statistical analysis
	- Data visualization
- Specific research and analysis
	- In-depth analysis
	- Insight extraction
	- Correlations
- Conclusion and presentation
- Results presentation
- Tips for completing the exercise

## VII. Conclusion and Learning Resources

### 1. Course Summary

- Synthesis of acquired skills and knowledge
- Future perspectives in the "data mining" field

### 2. Additional Resources

- Books, online courses, and communities for in-depth study
- Advice for staying current in the rapidly evolving "data mining" field

-----------------------------
# I. Introduction to "data mining"

## 1. Fundamental Concepts of "data mining"

"Data mining," also known as data exploration, is an essential process in the field of data analysis. This section introduces the fundamental concepts of "data mining," providing a solid foundation for understanding this complex and dynamic discipline.

### Definition of "data mining"

- **What is "data mining"?**
    - "Data mining" is the art and science of discovering patterns and hidden information in large databases. It involves the use of statistical techniques, machine learning, and pattern recognition to extract and identify useful information or knowledge from large datasets.

### Objectives of "data mining"

- **Knowledge Extraction:**
    - The primary goal of "data mining" is to extract meaningful and actionable knowledge from large volumes of data. This knowledge can take the form of models, relationships, trends, or user profiles.
- **Data-Driven Decision Making:**
    - "Data mining" helps organizations make informed decisions by providing deep insights based on data analysis.

### Types of Tasks in "Data Mining"

- **Classification and Prediction:**
    - This involves categorizing data into different classes and predicting outcomes for new data based on learned models.
- **Clustering:**
    - This task involves grouping data into clusters or segments, where members of each group are more similar to each other than to those in other groups.
- **Association:**
    - This involves discovering association rules that highlight interesting relationships between variables in large databases.

### "Knowledge Discovery in Databases" (KDD) Process

- **Understanding KDD:**
    - "Data mining" is an integral part of the KDD process, which is the overall process of extracting knowledge from data. This process includes data selection, preprocessing, transformation, execution of the "data mining" algorithm, and evaluation and interpretation of results.

### Importance of "Data Mining"

- **Applications Across Various Sectors:**
    - "Data mining" has applications in various fields such as marketing, finance, healthcare, scientific research, etc.
- **Discovery of Hidden Trends and Patterns:**
    - It enables organizations to discover hidden trends and patterns that would not be evident without in-depth analysis.
## 2. "Data Mining" Process

The "data mining" process is a structured set of steps that guides the exploration and analysis of data to extract meaningful information. Each step is crucial to ensure the efficiency and relevance of the results obtained.

### Data Understanding

#### Initial Exploration

- **Data Collection:** Identification and gathering of relevant data for the problem to be solved.
- **Quality Assessment:** Analysis of data quality in terms of completeness, consistency, and accuracy.

#### Exploratory Analysis

- **Descriptive Statistics:** Use of descriptive statistics to understand the distribution, centrality, and dispersion of data.
- **Data Visualization:** Use of charts and visualizations to reveal potential trends and patterns.

### Data Preparation

#### Data Cleaning

- **Handling Missing Values:** Techniques for dealing with missing values, such as imputation or removal.
- **Error Correction:** Identification and correction of errors and inconsistencies in the data.

#### Data Transformation

- **Normalization and Standardization:** Adjusting feature scales for fair comparison.
- **Categorical Variable Encoding:** Transformation of categorical variables into numerical formats usable by "machine learning" models.

### Modeling

#### Model Selection

- **Algorithm Selection:** Choosing appropriate algorithms based on the nature of the problem (classification, regression, clustering, etc.).
- **Model Construction:** Development of models using training datasets.

#### Optimization

- **Parameter Tuning:** Optimization of hyperparameters to improve model performance.
- **Cross-Validation:** Use of cross-validation to assess model generalizability.

### Evaluation

#### Analysis of Results

- **Performance Evaluation:** Use of appropriate metrics (accuracy, precision, recall, etc.) to assess model performance.
- **Interpretation:** Understanding and interpreting results in terms of relevance to the business problem.

#### Model Revision

- **Adjustments:** Modification and fine-tuning of models based on evaluation results.

### Deployment

#### Integration into Decision-Making Process

- **Production Deployment:** Integration of models into the production environment for real-world use.
- **Automation:** Automation of decision-making processes based on deployed models.

#### Monitoring and Maintenance

- **Continuous Monitoring:** Tracking model performance in production and adjusting for changes in data trends.
- **Regular Updates:** Updating models to maintain accuracy and efficiency as data evolves.

## 3. Python in "Data Mining"

Python has established itself as a preferred language in the field of "data mining" due to its simplicity, flexibility, and rich ecosystem of libraries dedicated to data analysis. This section explores the advantages of Python in "data mining" and the key tools available within its ecosystem.

### Advantages of Python for "Data Mining"

#### Ease of Use and Readability

- **Clear Syntax:** Python is renowned for its clear and readable syntax, making code easier to understand and maintain.
- **Gentle Learning Curve:** Python is often recommended for beginners in programming due to its relatively gentle learning curve.

#### Versatility and Flexibility

- **Versatile Language:** Python is used across various domains, from web development to data analysis, making it extremely versatile.
- **Easy Integration:** It can be easily integrated with other languages and technologies, making it an excellent choice for "data mining" in complex environments.

#### Community and Support

- **Large Community:** Python benefits from a large community of developers and data scientists, facilitating access to support, advice, and learning resources.
- **Abundant Resources:** There are numerous tutorials, forums, and online documentation available for Python, making learning and problem-solving more accessible.

### Python's Library Ecosystem for Data Analysis

#### Data Mining and Machine Learning Libraries

- **Scikit-learn:** A machine learning library offering a wide range of tools for data mining, including classification, regression, clustering, and dimensionality reduction algorithms.
- **Pandas:** A library providing high-performance data structures and analysis tools that are easy to use.

#### Data Processing and Analysis

- **NumPy:** Foundation for scientific computing in Python, offering a powerful array object for numerical manipulations.
- **SciPy:** Used for more advanced scientific and technical computations.

#### Data Visualization

- **Matplotlib:** A foundational library for creating static, animated, and interactive visualizations in Python.
- **Seaborn:** Built on Matplotlib, Seaborn facilitates the creation of visually appealing statistical plots.

#### Deep Learning

- **TensorFlow and Keras:** For more complex deep learning models, these libraries offer advanced and flexible tools.

#### Specialized Libraries

- **NLTK and spaCy:** For natural language processing.
- **OpenCV:** For image processing and computer vision.

To use `Spacy` for French text analysis, you can follow these steps:

## NLTK
To process the content of French Wikipedia articles and perform language level statistics, we will use the Natural Language Toolkit (NLTK) library in Python. Here are the steps to follow:

### Installing NLTK
First, ensure that NLTK is installed in your Python environment. We can install it via pip:
```python
pip install nltk
```

### Downloading NLTK Resources for French
NLTK requires specific linguistic resources. For French, let's download the necessary corpora and tokenizers:
```python
import nltk
nltk.download('stopwords')
nltk.download('punkt')
```

### Tokenization
Tokenization involves splitting text into words or sentences. Let's use NLTK's tokenizer adapted for French:
```python
from nltk.tokenize import word_tokenize
nltk.download('punkt')  # Si pas déjà fait

texte_francais = "Votre texte en français ici."
mots = word_tokenize(texte_francais, language='french')
```

### Removing "stop words"
Stop words are very common words that are not useful for statistical analysis. Let's remove them:
```python
from nltk.corpus import stopwords
stop_words = set(stopwords.words('french'))

mots_filtres = [mot for mot in mots if not mot in stop_words]
```

### Frequency Analysis
Use `FreqDist` from NLTK to analyze word frequency:
```python
from nltk.probability import FreqDist
freq = FreqDist(mots_filtres)

for mot, frequence in freq.items():
    print(f"{mot}: {frequence}")
```

### Morphosyntactic Analysis (Tagging)
For more advanced analysis, we can tag words with their parts of speech. NLTK supports several taggers, but for French, we might need a specific tagger or use another package like `Spacy`, which will be detailed later.

### Advanced Processing
- **Lemmatization**: Reducing words to their base form. NLTK does not provide a lemmatizer for French, so we could use `Spacy` or another library.
- **Sentiment Analysis**: NLTK allows sentiment analysis, but primarily for English. For French, explore options like `TextBlob-fr` or `Spacy`.

### Visualization
Use libraries like `Matplotlib` to visualize results, for example, as bar charts showing word frequency.

### Large-Scale Processing
To process all French Wikipedia articles, consider using parallel processing techniques or platforms like Apache Spark, which are suitable for handling large volumes of data.

## Spacy
### Installing Spacy and the French Model
First, install `Spacy` and download the French model:
```bash
pip install spacy
python -m spacy download fr_core_news_sm
```

### Loading the French Model
Load the French model into our Python script:
```python
import spacy
nlp = spacy.load('fr_core_news_sm')
```

### Tokenization
Split text into words (tokens):
```python
texte = "Spacy est une bibliothèque très puissante pour le traitement du langage naturel."
doc = nlp(texte)
tokens = [token.text for token in doc]
print(tokens)
```

### Morphosyntactic Analysis (Part-of-Speech Tagging)
Identify parts of speech (nouns, verbs, adjectives, etc.):
```python
for token in doc:
    print(token.text, token.pos_)
```

### Named Entity Recognition (NER)
Detect and categorize named entities (names of people, places, organizations, etc.):
```python
for ent in doc.ents:
    print(ent.text, ent.label_)
```

### Lemmatization
Reduce words to their base form:
```python
lemmes = [token.lemma_ for token in doc]
print(lemmes)
```

### Syntactic Dependencies
Analyze syntactic structure and relationships between words:
```python
for token in doc:
    print(token.text, token.dep_, token.head.text)
```

### "Stop Words"
Filter out common, uninformative words:
```python
mots_filtrés = [token for token in doc if not token.is_stop]
print(mots_filtrés)
```

### Text Similarity
Calculate similarity between different texts (requires a larger model):
```python
doc1 = nlp("J'aime les fruits.")
doc2 = nlp("Les pommes sont des fruits.")
similarité = doc1.similarity(doc2)
print(similarité)
```

### Visualization with Displacy
`Spacy` offers a visualization tool to view entities, dependencies, etc.:
```python
from spacy import displacy

# Pour les entités
displacy.render(doc, style='ent')

# Pour les dépendances
displacy.render(doc, style='dep')
```

# II. Data Preparation and Cleaning

## 1. Data Exploration with Pandas

Pandas is an essential Python library for data manipulation and analysis. It provides powerful and flexible data structures, facilitating data exploration, cleaning, and transformation.

### Data Manipulation with Pandas

#### Data Structures in Pandas

- **DataFrame and Series:** The two main data structures in Pandas. A DataFrame is a two-dimensional table, while a Series is one-dimensional.
- **Creation and Loading:** Creating DataFrames from various sources such as CSV files, Excel files, SQL databases, or even Python dictionaries.

#### Basic Operations

- **Selection and Filtering:** Selecting specific columns, filtering rows based on conditions.
```python
df[df['colonne'] > valeur]
```

- **Sorting and Ranking:** Sorting data by values and calculating the rank of data within a DataFrame.
```python
df.sort_values(by='colonne')
```

#### Handling Missing Data

- **Detection:** Identifying missing values using `isnull()` or `notnull()`.
- **Treatment:** Filling missing values (`fillna()`) or removing rows/columns with missing values (`dropna()`).

#### Data Transformation

- **Applying Functions:** Using `apply()` to apply functions to rows or columns.
- **Grouping and Aggregation:** Grouping data with `groupby()` followed by aggregation operations such as `sum()`, `mean()`, etc.

### Data Exploration and Visualization Techniques

#### Descriptive Statistics

- **Statistical Summary:** Using `describe()` to obtain a statistical summary of numeric columns.
- **Correlation:** Analyzing correlations between variables with `corr()`.

#### Visualization with Pandas and Matplotlib

- **Built-in Plots:** Pandas integrates closely with Matplotlib to enable direct visualization of DataFrames.
```python
df['colonne'].hist()
df.plot(kind='scatter', x='col_x', y='col_y')
``` 

#### Advanced Exploration

- **Pivot Tables:** Using `pivot_table` to create dynamic pivot tables.
- **Time Windows:** Exploring time series data using window functions such as `rolling()`.

## 2. Data Cleaning and Preprocessing

Data cleaning and preprocessing are crucial steps in the "data mining" process, as data quality directly impacts the performance of analysis models.

### Handling Missing Values

#### Identifying Missing Values

- **Using Pandas:** Use functions like `isna()` or `isnull()` to detect missing values in a DataFrame.
- **Visualizing Missing Data:** Libraries such as Seaborn or Matplotlib can be used to visualize missing data, for example, with heatmaps.

#### Treating Missing Values

- **Imputation:** Replacing missing values with another value, such as the mean, median, or mode of the column.
```python
# Depuis pandas 3.0, la forme df['colonne'].fillna(..., inplace=True) est une
# affectation chaînée : elle lève ChainedAssignmentError.
df['colonne'] = df['colonne'].fillna(df['colonne'].mean())
```

- **Dropping:** Removing rows or columns containing missing values, typically used when the number of missing values is negligible.
```python
df = df.dropna()
```

### Encoding Categorical Variables

#### Why Encode?

- Most machine learning algorithms work better with numerical data. Encoding transforms categorical variables into a numerical format.

#### Encoding Methods

- **One-Hot Encoding:** Creates new columns indicating the presence (or absence) of a category using binary values.
```python
pd.get_dummies(df)`
```

- **Label Encoding:** Assigns a unique identifier to each category.
```python
from sklearn.preprocessing import LabelEncoder
label_encoder = LabelEncoder()
df['colonne'] = label_encoder.fit_transform(df['colonne'])`
```

### Normalization and Standardization

#### Purpose of Normalization and Standardization

- These techniques adjust the scale of features so that machine learning algorithms can better interpret the data.

#### Normalization Techniques

- **Min-Max Scaling:** Rescales features to fit within a specified range, often between 0 and 1.
```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
# Attention : ajuster sur le jeu complet crée une fuite de données.
# Voir le chapitre « La fuite de données » en fin de cours.
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

#### Standardization Techniques

- **Standard Scaling (Z-Score Normalization):** Transforms features to have a mean of 0 and a standard deviation of 1.
```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
# Même remarque : « fit » sur l'entraînement, « transform » sur le test.
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

## 3. Data Integration and Transformation

Data integration and transformation are key steps in the process of preparing data for "data mining." They involve combining data from multiple sources and transforming it into a format suitable for analysis.

### Data Fusion and Aggregation

#### Data Fusion
- **Objective:** Combine data from different sources to obtain a comprehensive view.
- **Pandas Techniques:**
  - `merge()`: Merges two DataFrames based on common key values.
    ```python
    merged_df = pd.merge(df1, df2, on='key_column')
    ```
  - `concat()`: Concatenates DataFrames along a specific axis.
    ```python
    concatenated_df = pd.concat([df1, df2])
    ```

#### Data Aggregation
- **Statistical Summary:** Summarize information using measures such as mean, median, sum, etc.
- **Pandas GroupBy:** Use of `groupby()` to group data based on certain features and apply aggregation functions.
  ```python
  grouped_df = df.groupby('category').mean()
  ```

### Dimensionality Reduction Techniques

#### Why Reduce Dimensionality?
- **Model Simplification:** High-dimensional datasets can be complex to model and may suffer from the curse of dimensionality.
- **Data Visualization:** Dimensionality reduction allows visualizing multidimensional data in two- or three-dimensional spaces.

#### "Principal Component Analysis" (PCA)
- **Concept:** PCA is a statistical technique that uses an orthogonal transformation to convert a set of possibly correlated variables into a set of uncorrelated variable values called principal components.
- **Usage in Python:**
  ```python
  from sklearn.decomposition import PCA
  pca = PCA(n_components=2)
  pca_result = pca.fit_transform(df)
  ```

#### "t-Distributed Stochastic Neighbor Embedding" (t-SNE)
- **Concept:** t-SNE is a dimensionality reduction technique particularly well-suited for visualizing high-dimensional data in a two- or three-dimensional space.
- **Advantages:** Highly effective for visualizing groups or clusters of data.
- **Usage in Python:**
  ```python
  from sklearn.manifold import TSNE
  tsne = TSNE(n_components=2)
  tsne_result = tsne.fit_transform(df)
  ```

# III. Data Mining Techniques and Models

## 1. Supervised Learning

Supervised learning is a key approach in "data mining" where the model is trained on a labeled dataset, meaning each example in the dataset is associated with a specific label or output. This section explores popular classification and regression algorithms used in supervised learning.

### Classification Algorithms

#### Decision Trees
- **Concept:** Decision trees are predictive models that use a set of binary rules to compute a final decision. They are useful for their interpretability and simplicity.
- **Application in Python:**
  ```python
  from sklearn.tree import DecisionTreeClassifier
  model = DecisionTreeClassifier()
  model.fit(X_train, y_train)
  ```

#### Support Vector Machines (SVM)
- **Concept:** SVM is a powerful technique that aims to find the best separating hyperplane between different classes in a multidimensional space.
- **Application in Python:**
  ```python
  from sklearn.svm import SVC
  model = SVC()
  model.fit(X_train, y_train)
  ```

#### Random Forests
- **Concept:** Random forests are an ensemble method that uses multiple decision trees to obtain a more accurate and robust prediction.
- **Application in Python:**
  ```python
  from sklearn.ensemble import RandomForestClassifier
  model = RandomForestClassifier()
  model.fit(X_train, y_train)
  ```

### Regression Algorithms

#### Linear Regression
- **Concept:** Linear regression is a statistical model that aims to establish a linear relationship between independent variables and the dependent variable.
- **Application in Python:**
  ```python
  from sklearn.linear_model import LinearRegression
  model = LinearRegression()
  model.fit(X_train, y_train)
  ```

#### Logistic Regression
- **Concept:** Although classified as a regression model, logistic regression is often used for binary classification. It estimates the probability that an instance belongs to a particular class.
- **Application in Python:**
  ```python
  from sklearn.linear_model import LogisticRegression
  model = LogisticRegression()
  model.fit(X_train, y_train)
  ```

## 2. Unsupervised Learning

Unlike supervised learning, unsupervised learning does not use labeled data. Instead, it seeks to discover inherent patterns or structures within the data. This type of learning is essential for understanding complex relationships within large, unlabeled datasets.

### Clustering

#### K-means
- **Principle:** K-means is a clustering method that partitions data into K distinct clusters by minimizing intra-cluster variance and maximizing inter-cluster variance.
- **Application in Python:**
  ```python
  from sklearn.cluster import KMeans
  kmeans = KMeans(n_clusters=3)
  kmeans.fit(X)
  labels = kmeans.predict(X)
  ```
- **Use Case:** Widely used for market segmentation, organizing large databases, and as a data exploration tool.

#### DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
- **Principle:** DBSCAN is a density-based clustering algorithm that identifies high-density regions and separates them from low-density regions.
- **Application in Python:**
  ```python
  from sklearn.cluster import DBSCAN
  dbscan = DBSCAN(eps=0.5, min_samples=5)
  dbscan.fit(X)
  labels = dbscan.labels_
  ```
- **Use Case:** Effective for data with unusual cluster shapes and for outlier detection.

### "Association rule mining"

#### Apriori
- **Principle:** Apriori is a classic algorithm used for extracting frequent association rules. It is based on the principle that all subsets of a frequent itemset must also be frequent.
- **Application in Python:**
  - Utilizing libraries such as `mlxtend` to implement Apriori.
  ```python
  from mlxtend.frequent_patterns import apriori
  frequent_itemsets = apriori(df, min_support=0.5, use_colnames=True)
  ```
- **Use Case:** Widely used in market basket analysis, product recommendation, and pattern discovery.

#### Eclat
- **Principle:** Eclat (Equivalence Class Clustering and bottom-up Lattice Traversal) is similar to Apriori but uses a different approach to explore the data space, focusing on columns rather than rows.
- **Application in Python:**
  - Similar implementation to Apriori, often used in specialized libraries.
- **Use Case:** Used in contexts similar to Apriori, but often with better performance in terms of execution time.

## 3. Advanced Techniques

In the field of "data mining," adopting advanced techniques can provide deeper insights and more accurate predictions from complex data. Among these techniques, deep learning and ensemble models, particularly boosting methods, play a crucial role.

### Deep Learning with TensorFlow and Keras

#### TensorFlow
- **Introduction:** TensorFlow is an open-source library developed by Google for numerical computation and machine learning, particularly suited for deep learning.
- **Features:** TensorFlow offers flexible and detailed control over models and computations, making it ideal for research projects and complex applications.

#### Keras
- **Introduction:** Keras is a high-level API for neural networks, built on top of TensorFlow. It is designed to be fast and easy to use while remaining flexible enough for research.
- **Ease of Use:** Keras makes creating, training, and evaluating deep learning models more accessible.
- **Example Usage:**
  ```python
  from keras.models import Sequential
  from keras.layers import Dense

  model = Sequential([
      Dense(64, activation='relu', input_shape=(X_train.shape[1],)),
      Dense(1, activation='sigmoid')
  ])
  model.compile(optimizer='adam', loss='binary_crossentropy')
  model.fit(X_train, y_train)
  ```

### Ensemble Models and "Boosting" Techniques

#### Ensemble Models
- **Concept:** Ensemble models combine predictions from multiple base models to improve robustness and accuracy.
- **Common Techniques:** Bagging (Bootstrap Aggregating), as in random forests, and Boosting.

#### Boosting Techniques
- **Principle:** Boosting combines the results of multiple weak models to form a stronger global model. Each subsequent model corrects the errors of its predecessor.
- **Examples:**
  - **XGBoost:** Optimized for performance and efficiency, XGBoost is widely used in data science competitions.
    ```python
    import xgboost as xgb
    model = xgb.XGBClassifier()
    model.fit(X_train, y_train)
    ```
  - **LightGBM:** A fast boosting framework with low memory usage, ideal for large datasets.
  - **CatBoost:** Optimized for handling categorical variables, CatBoost delivers top performance on many problems.
# IV. Model Evaluation and Optimization

## 1. Evaluation Metrics

Model evaluation is a critical step in any "data mining" project. It involves using specific metrics to measure the performance of machine learning models. These metrics help determine the quality of the model's predictions and identify areas requiring improvement.

### Classification Metrics

#### Accuracy
- **Definition:** Accuracy measures the proportion of correct predictions out of all predictions.
- **Use Case:** Useful for datasets where classes are roughly balanced.

#### Precision and Recall
- **Precision:** Measures the proportion of positive identifications that are actually correct.
- **Recall:** Measures the proportion of true positives correctly identified by the model.
- **Use Case:** Important for imbalanced datasets or when the costs of false positives/negatives differ.

#### F1 Score
- **Definition:** The F1 score is the harmonic mean of precision and recall.
- **Use Case:** Useful when balancing precision and recall is necessary.

#### Area Under the ROC Curve (AUC-ROC)
- **Definition:** Measures the model's ability to distinguish between classes.
- **Use Case:** Important for binary classification problems, especially in medical or financial contexts.

### Regression Metrics

#### Mean Squared Error (MSE) and Mean Absolute Error (MAE)
- **MSE:** The average of the squares of the differences between predictions and actual values.
- **MAE:** The average of the absolute differences between predictions and actual values.
- **Use Case:** Provide a clear measure of model performance in terms of prediction error.

#### Coefficient of Determination (R²)
- **Definition:** Measures the amount of variance in the dependent variable that can be predicted from the independent variable.
- **Use Case:** Useful for evaluating the goodness of fit of the model in regression problems.

### Cross-Validation and Partitioning Techniques

#### Cross-Validation
- **Principle:** Divides the dataset into subsets and uses these subsets to evaluate model performance.
- **Types:** K-fold cross-validation, stratified cross-validation, Leave-One-Out (LOO) cross-validation.
- **Use Case:** Allows for a more robust evaluation of model performance by avoiding dependence on a single train-test split.

#### Partitioning Techniques
- **Train-Test Split:** A simple division of the dataset into a training set and a test set.
- **Partitioning Strategies:** May include stratified approaches to maintain class proportions in each subset.

## 2. Hyperparameter Optimization

Hyperparameter optimization is a key step in building high-performing machine learning models. It involves finding the best combination of parameters for a model, which can significantly impact the model's performance.

### "Grid Search"

#### Principle
- **Definition:** Grid Search systematically tests multiple combinations of hyperparameters to find the one that yields the best results.
- **Methodology:** Define a grid of possible hyperparameters and evaluate the model's performance for each combination of these parameters.

#### Application in Python
- **Usage with Scikit-learn:**
  ```python
  from sklearn.model_selection import GridSearchCV
  param_grid = {'param1': [1, 2, 3], 'param2': [0.1, 0.2, 0.3]}
  grid_search = GridSearchCV(estimator=model, param_grid=param_grid, cv=5)
  grid_search.fit(X_train, y_train)
  best_params = grid_search.best_params_
  ```

### "Random Search"

#### Principle
- **Definition:** Random Search randomly selects hyperparameter combinations from a distribution of possible values for each hyperparameter.
- **Advantages:** Can be faster than Grid Search, especially when the parameter space is very large.

#### Application in Python
- **Usage with Scikit-learn:**
  ```python
  from sklearn.model_selection import RandomizedSearchCV
  random_search = RandomizedSearchCV(estimator=model, param_distributions=param_grid, n_iter=100, cv=5)
  random_search.fit(X_train, y_train)
  best_params = random_search.best_params_
  ```

### Automation with Libraries like Hyperopt

#### Hyperopt
- **Overview:** Hyperopt is a Python library for hyperparameter optimization using algorithms such as Bayesian optimization and Parzen trees.
- **Features:** Enables smarter and often faster hyperparameter search compared to traditional approaches like Grid Search or Random Search.

#### Using Hyperopt
- **Implementation Example:**
  ```python
  from hyperopt import hp, fmin, tpe, STATUS_OK, Trials

  space = {
      'param1': hp.choice('param1', [1, 2, 3]),
      'param2': hp.uniform('param2', 0.1, 0.3)
  }

  def objective(params):
      model = Model(param1=params['param1'], param2=params['param2'])
      accuracy = cross_val_score(model, X_train, y_train).mean()
      return {'loss': -accuracy, 'status': STATUS_OK}

  trials = Trials()
  best = fmin(objective, space, algo=tpe.suggest, max_evals=100, trials=trials)
  ```

# V. Practical Applications of "Data Mining"

The previous four sections covered methods. This section addresses their application: what data mining actually produces in an organization and what it costs.

## 1. Real-World "Data Mining" Projects

### 1.1. The Structure of a Project

A data mining project does not begin with an algorithm, and it rarely fails because of it. The **CRISP-DM** methodology, formalized in 1999 and still the most widely used, describes six phases:

```mermaid
flowchart LR
    A["Compréhension<br/>du métier"] --> B["Compréhension<br/>des données"]
    B --> C["Préparation<br/>des données"]
    C --> D["Modélisation"]
    D --> E["Évaluation"]
    E --> F["Déploiement"]
    E -.retour fréquent.-> A
    B -.-> A
    D -.-> C
```

Proportions matter more than the list. On a real project, the observed distribution is approximately:

| Phase | Percentage of Time |
| --- | ---: |
| Business and Data Understanding | 30 % |
| Preparation and Cleaning | 40 % |
| Modeling | 10 % |
| Evaluation | 10 % |
| Deployment and Monitoring | 10 % |

**Modeling—the part this course has covered most extensively—accounts for only one-tenth of the work.** This is the first thing to tell anyone considering this profession.

### 1.2. Business Questions Before Technical Questions

The most common mistake is starting with available data rather than a decision to be made.

```text
mauvaise formulation   « Que peut-on trouver dans ces données ? »
bonne formulation      « Quelle décision devons-nous prendre, et
                         quelle information la rendrait meilleure ? »
```

The second formulation requires defining what success looks like **before** beginning. Without it, a 92% accuracy model is an uninterpretable number.

Two questions to ask before anything else:

- **What is the baseline?** A model predicting churn at 92% in a population where 92% of customers stay has learned nothing: the rule "no one churns" performs equally well.
- **What is the cost of an error in each direction?** A false positive and a false negative rarely have the same cost. In fraud detection, rejecting a legitimate transaction costs a customer; allowing a fraudulent one costs the transaction. The decision threshold is set based on this ratio, not on maximizing accuracy.

### 1.3. Three Application Categories

**Churn Prediction.** Identifying customers likely to leave, so action can be taken in advance. This is an imbalanced classification problem—5% to 20% positive cases—where the useful metric is recall on the minority class, never overall accuracy.

The characteristic trap is temporal: training on data subsequent to termination. A column titled "number of customer service calls last month" takes on a very particular value for someone who has just left. This is the data leakage described later, in its most difficult-to-detect form.

**Predictive maintenance.** Anticipating a failure based on sensor readings. The positives are extremely rare—less than 1%—which renders accuracy completely ineffective and necessitates resampling or anomaly detection techniques.

**Customer segmentation.** Grouping customers by behavior to tailor an offer. This is the typical use case for unsupervised partitioning, with its own difficulty: **no ground truth** allows us to determine if the segmentation is good. The silhouette score measures geometric consistency, not business relevance—this is validated by comparing the resulting groups to business knowledge.

### 1.4. A Typical End-to-End Project

```python
import pandas as pd
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix

donnees = pd.read_parquet("clients.parquet")

# 1. la référence, avant tout modèle
taux_base = donnees["resilie"].mean()
print(f"Référence : prédire « personne ne résilie » donne {1 - taux_base:.1%}")

# 2. découpage AVANT toute transformation
X = donnees.drop(columns=["resilie", "date_resiliation"])   # colonne postérieure retirée
y = donnees["resilie"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42)

# 3. chaîne de traitement
numeriques = X.select_dtypes(include="number").columns
categorielles = X.select_dtypes(include=["str", "category"]).columns

modele = Pipeline([
    ("preparation", ColumnTransformer([
        ("num", Pipeline([("imp", SimpleImputer(strategy="median")),
                          ("ech", StandardScaler())]), numeriques),
        ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")),
                          ("enc", OneHotEncoder(handle_unknown="ignore"))]), categorielles),
    ])),
    ("classifieur", RandomForestClassifier(
        n_estimators=300, class_weight="balanced", random_state=42)),
])

# 4. validation croisée sur l'entraînement seulement
scores = cross_val_score(modele, X_train, y_train, cv=5, scoring="f1")
print(f"F1 en validation croisée : {scores.mean():.3f} ± {scores.std():.3f}")

# 5. évaluation finale, une seule fois
modele.fit(X_train, y_train)
print(classification_report(y_test, modele.predict(X_test)))
print(confusion_matrix(y_test, modele.predict(X_test)))
```

`class_weight="balanced"` compensates for imbalance without resampling. And testing on the test set is done **only once**: repeating it while adjusting in between amounts to adjusting on the test set, thus losing the only honest estimator we had.

### 1.5. Deployment and What Follows

A model in production is not a finished model. Two phenomena silently degrade it.

**Data drift**: the distribution of inputs changes. A crisis, a pricing change, a new acquisition channel, and 2027 customers no longer resemble those on which the model was trained.

**Concept drift**: the relationship between variables and the target changes. The causes of termination are no longer the same as two years ago, even if the data looks similar.

```python
# une surveillance minimale : comparer les distributions
from scipy.stats import ks_2samp

for colonne in numeriques:
    stat, p = ks_2samp(X_train[colonne], X_production[colonne])
    if p < 0.01:
        print(f"dérive probable sur {colonne} (p={p:.4f})")
```

Three elements must be implemented from the first deployment, or they never will be: **log predictions** with their inputs, **periodically measure** real performance when the truth arrives, and **set a retraining threshold** decided in advance rather than after an incident.

> **A model is a perishable asset.** The date of its training is as important metadata as its performance—this is the same reasoning as the `date_verification` of a procedure.

## 2. Ethics and Privacy

This section is inseparable from the previous one. The obligations described here do not add to the project: they condition its legality.

### 2.1. What GDPR Imposes on the Project

Three principles apply from the very beginning of data collection, not deployment.

**Minimization.** Collect only what is necessary for the declared purpose. A warehouse built "just in case" is illegal, and the argument "data could be used for a future model" is not a purpose.

**Limitation of purposes.** Data collected for billing cannot be used to train a prediction model without a new legal basis. This is the point that most often blocks a technically ready project.

**Right to explanation.** An automated decision producing legal or significant effects must be explainable to the person concerned.

This last point directly impacts the **choice of model**, making it a technical constraint, not just a legal one:

| Model | Explainability |
| --- | --- |
| Logistic regression | readable coefficients, effect of each variable |
| Single decision tree | decision path expressible in French |
| Random forest | variable importance, no readable rule |
| Gradient boosting | same as above, with difficult-to-express interactions |

A post hoc explanation—SHAP, LIME—approximates the model's behavior around a point. It is useful for understanding, but it is not the rule applied: presenting an approximation as the justification for a decision is misleading. See [[Règlement Général sur la Protection des Données (RGPD)]].

### 2.2. Anonymization and Pseudonymization

Removing a name is not sufficient.

```python
# pseudonymisation : réversible, reste une donnée personnelle
donnees["id"] = donnees["email"].apply(lambda e: hashlib.sha256(e.encode()).hexdigest())
```

A hashed identifier remains an identifier: it allows linking all lines of the same person, and it can be brute-forced on a space as small as an address file. A pseudonymized dataset remains personal data under GDPR, with all corresponding obligations.

**Re-identification through cross-referencing** is the primary risk. A triplet of postal code, date of birth, and gender is sufficient to identify a large portion of a country's population. *k-anonymity*—ensuring that at least *k* individuals share the same combination of quasi-identifiers—is the classic remedy, and it comes at a cost: the larger *k* is, the less fine-grained the data becomes.

```python
# vérification élémentaire de k-anonymité
quasi = ["code_postal", "annee_naissance", "sexe"]
tailles = donnees.groupby(quasi).size()
print(f"plus petit groupe : {tailles.min()} individus")
if tailles.min() < 5:
    print("réidentification possible : généraliser ou supprimer des quasi-identifiants")
```

### 2.3. Biases

A model learns the regularities in the data, including those that reproduce past discrimination. The textbook case—a hiring tool penalizing female resumes because the hiring history was male—is not an anecdote: it is the normal operation of supervised learning on biased historical data.

**Removing the sensitive variable is not sufficient.** Gender can be reconstructed from the first name, the institution attended, and mentioned activities; origin from the postal code. This is the difference between ignoring an attribute and neutralizing its effect, and the first never guarantees the second.

Three fairness measures, which **cannot be satisfied simultaneously**—this is a proven result, not a tooling limitation:

| Criterion | What it requires |
| --- | --- |
| Demographic parity | same rate of positive predictions between groups |
| Equal opportunity | same true positive rate between groups |
| Calibration | same actual probability between groups at equal score |

Choosing which to apply is a **political decision**, not a technical one. The analyst's role is to make the choice explicit and measurable, not to decide it alone.

```python
# mesurer avant de discuter
for groupe, sous in donnees.groupby("groupe_protege"):
    predictions = modele.predict(sous[X.columns])
    print(f"{groupe} : taux positif {predictions.mean():.1%}, "
          f"rappel {recall_score(sous['cible'], predictions):.1%}")
```

### 2.4. The European AI Act

Regulation (EU) 2024/1689 classifies systems by risk level. A system used for **recruitment, credit access, education, essential services, or law enforcement** falls under the "high risk" category, which imposes, among other things:

```text
gestion documentée des risques
qualité, représentativité et traçabilité des jeux de données
documentation technique et journalisation
supervision humaine effective
exactitude, robustesse et cybersécurité
```

The second line transforms part II of this course—preparation and cleaning—into a **documented obligation**. What was previously good practice becomes a document to produce during an audit.

### 2.5. A Checklist

To go through before deployment, and to archive with the model:

```text
□ finalité déclarée, base légale identifiée
□ minimisation vérifiée : chaque colonne justifiée
□ absence de variable postérieure à la cible (fuite)
□ référence établie et comparée
□ coût des deux types d'erreur estimé, seuil réglé en conséquence
□ performance mesurée par sous-groupe, pas seulement globalement
□ modèle explicable si la décision produit des effets juridiques
□ k-anonymité vérifiée si les données sont partagées
□ journalisation des prédictions en place
□ seuil et procédure de réentraînement fixés à l'avance
□ date d'entraînement et version des données consignées
```

The last line is the one that is forgotten, and it is the one that is always missing when trying to understand why a model has started to drift.

---

# VI. Practical Work and Projects: Analysis of fr.wikipedia.org

This exercise aims to develop group skills in "data mining" and data analysis by working on a real and large dataset: the content of the French Wikipedia (fr.wikipedia.org). This project will be divided into several stages, from data collection to analysis to produce meaningful statistics.

## Step 1: Data Retrieval
It is possible to obtain a Wikipedia version using the PHP source code of Wikimedia; see [Downloading a Local Version of Wikipedia](https://linux.how2shout.com/how-to-install-mediawiki-on-ubuntu-22-04-lts-jammy/)

### Downloading the Wikipedia "dump"
- **Data Access:** Wikipedia dumps are freely available at https://dumps.wikimedia.org/. Look for the section corresponding to the French version (frwikis), for example http://mirror.accum.se/mirror/wikimedia.org/dumps/frwiki/.
- **File Selection:** Choose a recent dump containing the full content of all pages (typically indicated by 'pages-articles') in XML format.

### Tips for Downloading
- Dump files can be large; for example, the frwiki dump is 5 GB compressed and 25 GB uncompressed as a single XML file. Ensure you have a stable connection and sufficient storage space.
- Use tools like `wget` or `curl` to download the file from the command line.

## Step 2: Data Preprocessing

### Extraction and Cleaning
- **Extraction:** Use a tool or library to parse the XML file and extract the textual content of the pages.
- **Cleaning:** Clean the extracted text to remove HTML tags, Wiki formatting markers, etc.

### Data Storage
- **Database:** Consider storing the cleaned data in a database (such as SQLite or PostgreSQL) to facilitate access and manipulation.
- **Structured Format:** If you prefer working with files, store the data in a structured format like JSON or CSV.
- Markdown Format: After analyzing what formats and databases offer, we will map the data to the Markdown format.

## Step 3: Data Analysis

### Exploration and Statistical Analysis
- **Basic Statistics Calculation:** Number of pages, average article length, distribution of article sizes, etc.
- **Frequency Analysis:** Word frequency, analysis of the most common themes.

### Data Visualization
- **Charts and Diagrams:** Use libraries like Matplotlib or Seaborn to visualize your analysis results (for example, a histogram of article sizes).

## Step 4: Specific Research and Analysis

### In-Depth Analysis
- **Pattern Search:** Analyze specific patterns or trends, such as links between articles, popularity of certain topics, etc.
- **Text Mining:** Use NLP techniques for more advanced analysis, such as sentiment analysis of articles, topic classification, etc.

### Insight Extraction
- **Correlations:** Look for interesting correlations in the data, for example between article length and popularity or update frequency.

## Conclusion and Presentation

### Report Writing
- **Results Synthesis:** Compile your results and analyses into a structured report.
- **Insights and Recommendations:** Provide clear insights based on your analyses and propose recommendations or conclusions.

### Presenting Results
- Prepare a presentation to share your findings with peers or the community. Use visualizations to make your presentation more engaging.

## Tips for Executing the Exercise

- **Planning:** Given the project's scope, plan your work by breaking it down into manageable tasks.
- **Documentation:** Document your analysis process and methods to ensure clarity and reproducibility.
- **Collaboration:** If possible, work in a team to share tasks and ideas.

This exercise offers an exceptional opportunity to apply "data mining" skills on a real and complex dataset, while developing a practical understanding of the challenges associated with analyzing large volumes of textual data.

# Data Leakage: The Error That Invalidates Everything Else

This chapter comes before the others because no metric makes sense until it is understood. *Data leakage* — **data leakage** — is the most costly error in the field: it produces no error message, and it yields excellent results—on the surface.

## The Mechanism

The data preparation examples seen earlier all contain the same mistake:

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
df_scaled = scaler.fit_transform(df)      # ← sur TOUT le jeu de données
```

`fit` calculates the mean and standard deviation. By calculating them on the entire dataset, we introduce test data information into the transformation. The model is then evaluated on data it has indirectly already seen.

```mermaid
flowchart TB
    subgraph faux["Ce qu'il ne faut pas faire"]
        A1["jeu complet"] --> B1["fit_transform"]
        B1 --> C1["découpage<br/>entraînement / test"]
        C1 --> D1["score optimiste<br/>et faux"]
    end
    subgraph juste["Ce qu'il faut faire"]
        A2["jeu complet"] --> B2["découpage<br/>entraînement / test"]
        B2 --> C2["fit sur l'entraînement<br/>seulement"]
        C2 --> D2["transform sur le test"]
        D2 --> E2["score honnête"]
    end
```

The rule boils down to one sentence:

> **Nothing calculated from the test data should influence training—not even a mean.**

## Common Forms

| Form | How It Manifests |
| --- | --- |
| Global normalization | `fit` before splitting, as shown above |
| Global imputation | replacing missing values with the mean of the entire dataset |
| Global feature selection | selecting the best features on the entire dataset |
| Temporal leakage | training on data posterior to the test |
| Target-derived variable | a column containing the information to predict |

The last one is the most insidious. A column "cancellation date" in a cancellation prediction model would yield 100% accuracy—and zero utility, since it doesn't exist at the time of prediction.

## The Symptom

> A model that achieves 0.99 in cross-validation and 0.60 in production isn't unlucky—it's a model that cheated without knowing it.

An abnormally high performance should always trigger a search for leakage before any celebration.

---

# The scikit-learn Processing Pipeline

The tool that makes leakage structurally impossible is the `Pipeline`. It chains transformations and the model into a single object, whose `fit` only sees training data.

## Splitting First

```python
from sklearn.model_selection import train_test_split

X = df.drop(columns=["cible"])
y = df["cible"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y,          # conserve la proportion des classes
)
```

`stratify=y` is essential in imbalanced classification: without it, random splitting might place almost all minority class samples on one side.

## The Pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

modele = Pipeline([
    ("imputation", SimpleImputer(strategy="median")),
    ("normalisation", StandardScaler()),
    ("classifieur", LogisticRegression(max_iter=1000)),
])

modele.fit(X_train, y_train)          # tout est ajusté sur l'entraînement seul
score = modele.score(X_test, y_test)
```

Each step receives the `fit` of the previous step applied only to training data. Leakage becomes impossible **by construction**, which is better than relying on vigilance.

## Column-wise Processing

Real datasets mix numerical and categorical features, which require different preprocessing.

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder

numeriques = ["age", "revenu"]
categorielles = ["ville", "categorie"]

preparation = ColumnTransformer([
    ("num", Pipeline([
        ("imputation", SimpleImputer(strategy="median")),
        ("echelle", StandardScaler()),
    ]), numeriques),
    ("cat", Pipeline([
        ("imputation", SimpleImputer(strategy="most_frequent")),
        ("encodage", OneHotEncoder(handle_unknown="ignore")),
    ]), categorielles),
])

modele = Pipeline([
    ("preparation", preparation),
    ("classifieur", LogisticRegression(max_iter=1000)),
])
```

`handle_unknown="ignore"` prevents failure in production when a training-absent category appears—guaranteed to happen with real data.

## Retrieve DataFrames

By default, scikit-learn transformers output NumPy arrays and lose column names. Since version 1.2, DataFrames can be requested:

```python
preparation.set_output(transform="pandas")
```

This is valuable when inspecting what preprocessing has actually produced and for interpreting variable importance.

## Validate, Then Optimize

```python
from sklearn.model_selection import cross_val_score, GridSearchCV

scores = cross_val_score(modele, X_train, y_train, cv=5, scoring="f1_macro")
print(f"{scores.mean():.3f} ± {scores.std():.3f}")

recherche = GridSearchCV(
    modele,
    {"classifieur__C": [0.1, 1, 10]},
    cv=5, scoring="f1_macro", n_jobs=-1,
)
recherche.fit(X_train, y_train)
print(recherche.best_params_, recherche.best_score_)
```

The double underscore `classifieur__C` refers to the `C` parameter of the step named `classifieur`: this is the convention that allows optimizing any link in the chain.

And the point that concludes the previous chapter: cross-validation re-adjusts the entire pipeline at each fold, **including preprocessing**. This is precisely what a normalization done before splitting made impossible.

---

# The Ecosystem in 2026

The "Library Ecosystem" section above remains valid, but three developments deserve to be known.

## The Columnar Arrow Format

`pandas` 3.0, `Polars`, `DuckDB`, and `PyArrow` now share the same memory representation. Data moves between them without copying or serialization.

| Tool | Position |
| --- | --- |
| `pandas` | the reference, most documented, widest ecosystem |
| `Polars` | same domain, deferred and parallel execution, often 5 to 10 times faster |
| `DuckDB` | SQL on files, serverless — ideal for exploring multi-gigabyte CSVs |

The choice no longer pits these tools against each other: you query a file with DuckDB and pass the result to pandas, with no conversion cost.

```python
import duckdb

df = duckdb.sql("""
    SELECT categorie, count(*) AS n, avg(montant) AS moyenne
    FROM 'ventes.parquet'
    GROUP BY categorie
""").df()
```

## The Parquet Format

For any dataset exceeding a few tens of megabytes, CSV is no longer a good choice: it carries no types, doesn't compress, and reads the entire file.

```python
df.to_parquet("donnees.parquet")            # typé, compressé, colonnaire
pd.read_parquet("donnees.parquet", columns=["date", "montant"])   # lit 2 colonnes
```

The final point is decisive: a columnar format reads only the requested columns.

## Text Mining Has Changed

The NLTK and spaCy sections of this course teach the classic pipeline — tokenization, stop words, lemmatization, morphosyntactic tagging. It remains the right approach when you want to **understand and control** what's being done, and it remains indispensable in corpus linguistics.

For similarity and semantic search, lexical embeddings have replaced it:

```python
from sentence_transformers import SentenceTransformer

modele = SentenceTransformer("sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2")
vecteurs = modele.encode(["Le chat dort.", "Un félin se repose."])
```

Two sentences with no common words can still achieve high similarity, something `TfidfVectorizer` cannot produce.

> **The choice isn't "old versus modern."** An embedding is an opaque vector: it doesn't say *why* two texts are similar. Morphosyntactic analysis does. For explanatory work, spaCy remains superior; for similarity search, embeddings win.

---

# Ethics, GDPR, and the European AI Act

The "Ethics and Privacy" section of the syllabus should be grounded in current law, which has changed since this course was written.

## GDPR Applies from the Start

Three principles directly constrain a *data mining* project:

- **minimization**: collect only data necessary for the declared purpose. A "just in case" warehouse is illegal;
- **limitation of purposes**: data collected for billing cannot be used to train a prediction model without new legal basis;
- **right to explanation**: an automated decision producing legal effects must be explainable to the affected person.

The last point impacts model choice: logistic regression is explainable, while a gradient boosting model with a thousand trees is much less so. See the course [[Règlement Général sur la Protection des Données (RGPD)]].

## Anonymization Is Not Pseudonymization

Removing a name isn't enough. An individual is often re-identified from a combination of a few attributes — postal code, date of birth, gender. A pseudonymized dataset remains personal data under GDPR, with all associated obligations.

## The European AI Act

Regulation (EU) 2024/1689 classifies systems by risk level, with increasing obligations. A model used for recruitment, credit access, education, or law enforcement falls under the **high-risk** category: technical documentation, risk management, data quality, logging, and human oversight become mandatory.

These requirements apply to the datasets themselves — their representativeness, biases, and provenance. In other words: **the data preparation described in Chapter II becomes a documented obligation**, not just a good practice.

## Biases

A model learns regularities in the data, including those that reproduce past discrimination. The classic example remains the candidate screening tool that penalized female CVs because the hiring history was male-dominated.

Removing the "gender" variable is not sufficient: it can be reconstructed from the name, the institution attended, or the mentioned activities. This is the difference between ignorance of an attribute and the absence of its effect—the first never guarantees the second.

---

# VII. Conclusion and Resources for Further Learning

## 1. Course Summary

### Summary of Acquired Skills and Knowledge
- **Fundamentals of "data mining":** Deep understanding of the principles and objectives of "data mining," including the types of tasks and processes involved.
- **Data Preparation:** Mastery of cleaning, preprocessing, and transforming data techniques, essential for ensuring the quality of analyses.
- **Modeling and Evaluation:** Acquired skills in modeling, whether supervised or unsupervised learning, as well as evaluation methods for models.
- **Advanced Techniques:** Introduction to more sophisticated techniques, such as deep learning and boosting methods.
- **Optimization:** Understanding the importance of hyperparameter optimization to improve model performance.

### Future Perspectives in the Field of "data mining"
- **Continuous Evolution:** The field of "data mining" is constantly evolving, with new techniques and technologies emerging.
- **Increasing Application:** Growing use of "data mining" across various sectors such as healthcare, finance, marketing, etc.
- **Integration with Other Fields:** Increasing convergence with other fields like artificial intelligence, predictive analytics, and big data.

## 2. Additional Resources

### Books, Online Courses, and Communities

#### Books
- "data mining: Practical Machine Learning Tools and Techniques" by Ian H. Witten, Eibe Frank, Mark A. Hall, and Christopher J. Pal.
- "The Elements of Statistical Learning" by Trevor Hastie, Robert Tibshirani, and Jerome Friedman.

#### Online Courses
- "Data mining" and machine learning courses on platforms like Coursera, Udemy, fun-mooc.fr.
- Specialized training, such as those offered by DataCamp or Kaggle.

#### Communities
- Online forums like Stack Overflow, Reddit (dedicated subreddits for machine learning and data science).
- LinkedIn groups and Meetup groups for professional networking and knowledge sharing.

### Tips for Staying Updated

#### Follow Latest Trends
- Regularly read specialized blogs, newsletters, and research articles.
- Attend conferences, webinars, and workshops in the field of "data mining" and machine learning.

#### Continuous Practice
- Work on personal projects or contribute to open-source projects to gain practical experience.
- Participate in data science competitions, such as those on Kaggle, to test and refine your skills.
