---
schema_version: 1
uid: 01M02JG1WQ5GXPBWBJQPPA1N2Y
titre: Standard deviation
aliases:
- Déviation standard
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- statistiques
- dispersion
resume: Definition of the standard deviation and calculation method based on variance.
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
uid_source: 01M02JG1WQ9ZB9VDNT9KP5QF2P
empreinte_source: 2fda54d4a2e64e4504e643d69daec900
---
The **standard deviation** (or **standard deviation**) is a statistical measure that expresses how spread out the values in a dataset are relative to the mean. It is closely related to the [[Variance]], as the standard deviation is simply the square root of the variance.

# Formula for Standard Deviation
The standard deviation $ \sigma $ for a dataset is calculated as follows:
$$
\sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2}
$$
- $ x_i $ represents each value in the dataset,
- $ \mu $ is the mean of the values,
- $ n $ is the total number of data points.

# Steps for Calculating Standard Deviation
1. **Calculate the mean** ($ \mu $).
2. **Subtract the mean from each value** to obtain the deviations.
3. **Square these deviations**.
4. **Average the squared deviations**: this gives the variance.
5. **Take the square root** of the variance to obtain the standard deviation.

# Interpretation
The standard deviation is easier to interpret than the variance, as it is expressed in the same units as the original data (unlike the variance, which is in squared units).

- A **low standard deviation** means that the data points are close to the mean, indicating little spread.
- A **high standard deviation** indicates that the data points are widely spread around the mean.

# Example
Using the data $ 2, 4, 6, 8, 10 $, the calculated variance is $ 8 $. The standard deviation will therefore be the square root of this variance:

$$
\sigma = \sqrt{8} \approx 2.83
$$

The standard deviation provides a more intuitive sense of the "typical" distance of values from the mean.

# Utility of Standard Deviation
The standard deviation is commonly used in various fields to assess variability, such as:
- **Finance**: to measure the volatility of asset prices.
- **Statistics**: to quantify uncertainty around a mean.
- **Physics**: to evaluate deviations from a theoretical value.