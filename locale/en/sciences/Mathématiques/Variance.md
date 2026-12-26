---
schema_version: 1
uid: 01M02JG1WQKPP35Z6X2K9BHM5S
titre: Variance
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- statistiques
- dispersion
resume: Definition of variance as a measure of dispersion and details of its calculation.
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-10-12
date_modification: 2026-08-18
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1WQASDWVC5NSTVR9YDF
empreinte_source: 503ca035ec1d50902e34e8a2de617e77
---
The **variance** is a statistical measure that quantifies the dispersion of a dataset relative to its mean. In other words, it indicates how much the values in a dataset differ, on average, from the mean of that dataset.

# Calculating Variance
The variance \( \sigma^2 \) of a dataset is calculated in several steps:

1. **Calculating the mean** (\( \mu \)) :
   $$
   \mu = \frac{1}{n} \sum_{i=1}^{n} x_i
   $$
   where \( x_i \) represents each data value, and \( n \) is the total number of data points.

2. **Difference between each value and the mean** :
   Subtract the mean from each value in the dataset, resulting in \( x_i - \mu \).

3. **Squaring these differences** :
   Square each difference to eliminate negative values.

4. **Mean of the squared differences** :
   Finally, compute the mean of the squared differences:
   $$
   \sigma^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2
   $$

# Interpretation
- A **low** variance means that the values are close to the mean, indicating little dispersion.
- A **high** variance indicates that the values are widely dispersed around the mean.

# Example:
Given the following dataset: \( 2, 4, 6, 8, 10 \),
- The mean is \( \mu = 6 \).
- The deviations from the mean are \( -4, -2, 0, 2, 4 \).
- The squares of these deviations are \( 16, 4, 0, 4, 16 \).
- The variance is the mean of these squares, which is \( \frac{16 + 4 + 0 + 4 + 16}{5} = 8 \).

Variance can also be used to measure volatility in contexts such as finance (measuring price fluctuations) or evaluating errors in predictions.