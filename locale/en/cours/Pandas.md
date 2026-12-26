---
schema_version: 1
uid: 01M02EX5C1WQTD0A1QPP2R5209
titre: Pandas
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- data-science
- pandas
- donnees
resume: 'Course on the Pandas library: Series and DataFrame structures, selection, filtering, missing values, grouping, concatenation and joins, then the breaking changes in Pandas 3.0 — Copy-on-Write, str type backed by Arrow, pd.col() and migration.'
niveau: debutant
prerequis:
- '[[Python]]'
- '[[Numpy]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-10-12
date_modification: 2026-12-19
date_verification: 2026-08-28
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C18PFRKM85BF0KB29Z
empreinte_source: bdbedae3b48173d1869d482e0098f1a5
---
# Introduction to the Pandas Library

Pandas is an open-source Python library specifically designed for **data manipulation** and the analysis of large datasets. It is particularly useful in fields such as **data science**, **machine learning**, and **statistical analysis**. With Pandas, we can manage tabular data structures like spreadsheets, making it an essential tool for processing and exploring complex data.

In this course, we will cover the basics of Pandas, from creating and manipulating data structures to advanced analysis operations.

> **Version.** This course targets **pandas 3.0**, released on January 21, 2026. This version enforces *Copy-on-Write*, replaces the `object` type with a dedicated `str` type for text, and treats chained assignment as an error. The chapter "Pandas 3.0" at the end of the course details these breaking changes and the steps to migrate code written for versions 1.x and 2.x.

```bash
python3 -m pip install "pandas>=3.0" pyarrow
```

`pyarrow` is not required, but its absence forfeits performance gains on text columns — a factor of five to ten.

# 1. Data Structures in Pandas

Pandas primarily relies on two data structures: **Series** and **DataFrames**.

## 1.1. Series

A **Series** is a one-dimensional labeled array capable of holding data of any type (integers, floats, strings, etc.). Each element in the Series is associated with an **index**, which allows for quick value retrieval.

```python
import pandas as pd

# Créer une Series à partir d'une liste
s = pd.Series([1, 2, 3, 4, 5], index=['a', 'b', 'c', 'd', 'e'])
print(s)
# Output:
# a    1
# b    2
# c    3
# d    4
# e    5
# dtype: int64
```

**Series** function somewhat like NumPy arrays with an added dimension: the index.

## 1.2. DataFrame

A **DataFrame** is a two-dimensional data structure (similar to a spreadsheet or database table) where both rows and columns are labeled. Each column of a DataFrame is a **Series**, enabling the manipulation of complex and large datasets.

```python
# Créer un DataFrame à partir d'un dictionnaire de listes
data = {'Nom': ['Alice', 'Bob', 'Charlie'],
        'Age': [25, 30, 35],
        'Ville': ['Paris', 'Lyon', 'Marseille']}
df = pd.DataFrame(data)
print(df)
# Output:
#        Nom  Age      Ville
# 0    Alice   25      Paris
# 1      Bob   30       Lyon
# 2  Charlie   35  Marseille
```

**DataFrames** are extremely flexible and powerful. They allow for the management of large amounts of data and their intuitive and efficient manipulation.

# 2. Loading and Saving Data

Pandas allows reading and writing data in various formats such as CSV, Excel, JSON, SQL, etc.

## 2.1. Reading CSV Files

```python
# Lire un fichier CSV et le stocker dans un DataFrame
df = pd.read_csv('data.csv')
print(df.head())  # Afficher les 5 premières lignes
```

## 2.2. Saving a DataFrame to a CSV File

```python
# Sauvegarder un DataFrame dans un fichier CSV
df.to_csv('output.csv', index=False)
```

# 3. Manipulating DataFrames

Once our data is loaded into a DataFrame, we can perform various operations on it.

## 3.1. Accessing Data

To access data in a DataFrame, we typically use the `.loc[]` and `.iloc[]` methods.

- **`.loc[]`**: Label-based access (index)
- **`.iloc[]`**: Integer position-based access

```python
# Accéder aux valeurs d'une colonne
print(df['Nom'])

# Accéder à une ligne spécifique (par index)
print(df.loc[1])

# Accéder à une ligne par position
print(df.iloc[0])

# Accéder à une sous-partie du DataFrame (slicing)
print(df.iloc[0:2, 1:3])
```

## 3.2. Filtering Data

Pandas makes it very easy to filter data by applying logical conditions on columns.

```python
# Filtrer les lignes où l'âge est supérieur à 30
print(df[df['Age'] > 30])
```

We can also combine conditions using `&` (AND) and `|` (OR).

```python
# Filtrer les lignes où l'âge est supérieur à 25 ET la ville est Paris
print(df[(df['Age'] > 25) & (df['Ville'] == 'Paris')])
```

## 3.3. Adding and Removing Columns

Pandas allows for easy addition or removal of columns in a DataFrame.

```python
# Ajouter une nouvelle colonne
df['Salaire'] = [50000, 60000, 70000]
print(df)

# Supprimer une colonne
df = df.drop(columns=['Salaire'])
print(df)
```

## 3.4. Handling Missing Values

Missing data (or "NaN") is common in data analysis. Pandas offers several methods to handle it.

```python
# Vérifier s'il y a des valeurs manquantes
print(df.isna().sum())

# Remplacer les valeurs manquantes par une valeur par défaut
# Attention : df['Age'].fillna(0, inplace=True) est une affectation chaînée.
# Elle lève ChainedAssignmentError depuis pandas 3.0 — et, avant, elle ne
# modifiait déjà pas toujours le DataFrame d'origine.
df['Age'] = df['Age'].fillna(0)

# Supprimer les lignes avec des valeurs manquantes
df = df.dropna()
```

# 4. Data Operations

Pandas enables the easy application of mathematical and statistical operations on data.

## 4.1. Simple Statistical Calculations

```python
# Moyenne, médiane, et somme
print(df['Age'].mean())  # Moyenne
print(df['Age'].median())  # Médiane
print(df['Age'].sum())  # Somme
```

## 4.2. Operations on Columns

We can apply operations to entire columns.

```python
# Créer une nouvelle colonne en fonction des autres colonnes
df['Age en 10 ans'] = df['Age'] + 10
print(df)
```

## 4.3. Data Grouping

Data grouping is a powerful feature of Pandas for performing aggregations on subsets of data.

```python
# Grouper par une colonne et calculer la moyenne
grouped = df.groupby('Ville')['Age'].mean()
print(grouped)
```

# 5. Merging and Joining DataFrames

Pandas provides functions to merge multiple DataFrames together, similar to SQL joins.

```python
# Créer deux DataFrames
df1 = pd.DataFrame({'Nom': ['Alice', 'Bob'], 'Age': [25, 30]})
df2 = pd.DataFrame({'Nom': ['Alice', 'Charlie'], 'Ville': ['Paris', 'Marseille']})

# Effectuer une jointure (merge)
merged = pd.merge(df1, df2, on='Nom', how='inner')
print(merged)
# Output:
#     Nom  Age      Ville
# 0  Alice   25      Paris
```

# 6. Data Visualization

Although Pandas is not specifically a visualization library, it integrates well with tools like **Matplotlib** to quickly create graphs from data.

```python
import matplotlib.pyplot as plt

# Créer un graphique en barres à partir des données groupées
grouped.plot(kind='bar')
plt.show()
```

# 7. Useful Functions

```python
import numpy as np
import pandas as pd
mon_index = ["USA", "France", "Méxique", "Canada"]
mes_datas = [1776, 1789, 1821, 1867]
ma_serie = pd.Series(data=mes_datas, index=mon_index)
# L'accès positionnel par [] sur une Series à index non entier a été retiré :
# depuis pandas 3.0, ma_serie[0] cherche la CLÉ 0 et lève une KeyError.
ma_serie.iloc[0] == ma_serie["USA"]   # retourne np.True_
ma_serie.keys()                       # donne la liste des clés
# le broadcasting de numpy est effectif sur les séries pandas
serie_1 = pd.Series({"un":1,"deux":2, "trois":3})
# >>> serie_1
# un       1
# deux     2
# trois    3
# dtype: int64
serie_1*2 # multiplie tous les termes de la série par 2
# un       2
# deux     4
# trois    6
# dtype: int64
serie_2 = pd.Series({"deux":2, "trois":3, "quatre":4})
serie_1 + serie_2
# deux      4.0
# quatre    NaN
# trois     6.0
# un        NaN
# dtype: float64
# On constate que "un", "quatre" et deux n'ont pu être additionnés car non présent dans les deux séries
serie_1.add(serie_2, fill_value = 0)
# On obtient alors
# >>> serie_1.add(serie_2, fill_value=0)
# deux      4.0
# quatre    4.0
# trois     6.0
# un        1.0
# dtype: float64
serie4 = pd.Series({f"a {str(x)}":x for x in range(0,5)}, dtype=float, name="Nombres")
# a 0    0.0
# a 1    1.0
# a 2    2.0
# a 3    3.0
# a 4    4.0
# Name: Nombres, dtype: float64
# lors de la création d'une série on peut fixer son type et lui affecter un nom
```

# 8. DataFrame Details

```python
import pandas as pd
import numpy as np
np.random.seed(101)
my_dataframe = pd.DataFrame(
	data=np.random.rand(5,5),
	index=("janvier", "février", "mars", "avril", "mai"),
	columns=("Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi")
)
my_dataframe
```
This gives:
||Lundi|Mardi|Mercredi|Jeudi|Vendredi|
|---|---|---|---|---|---|
|janvier|0.516399|0.570668|0.028474|0.171522|0.685277|
|février|0.833897|0.306966|0.893613|0.721544|0.189939|
|mars|0.554228|0.352132|0.181892|0.785602|0.965483|
|avril|0.232354|0.083561|0.603548|0.728993|0.276239|
|mai|0.685306|0.517867|0.048485|0.137869|0.186967|

In a Jupyter cell, you can interact with the result and for example plot curves.

# 9. File Reading
## CSV Files
Locally with `conda`
```bash
conda install xlrd
conda install openpyxl
```

To import a file, see [[Jupyter Notebook et Google Colab#32.1 Interactive upload]].
To see available files, you can then use built-in shell commands like `ls` (See [[Jupyter Notebook et Google Colab]]) or [[Jupyter Notebook et Google Colab#9. Shell Commands from a Notebook]].
To read a file, simply do
```python
df = pd.read_csv('chemin/local/au/notebook')
```
File paths are accessible by right-clicking on files and selecting "Copy Path", whether local to the Notebook or from Drive when shared.

To get the column names of a DataFrame,
```python
df.columns
```
To get the row names of a DataFrame
```python
df.index
```
To display the first few rows of a DataFrame
```python
df.head(10) #Affiche les 10 premières lignes
```
To display the last few rows of a DataFrame
```python
df.tail(10) #Affiche les 10 dernières lignes
```
To get information about a DataFrame
```python
df.info
```

```
<class 'pandas.core.frame.DataFrame'>
Index: 12 entries, janvier to décembre
Data columns (total 7 columns):
 #   Column    Non-Null Count  Dtype  
---  ------    --------------  -----  
 0   Lundi     12 non-null     float64
 1   Mardi     12 non-null     float64
 2   Mercredi  12 non-null     float64
 3   Jeudi     12 non-null     float64
 4   Vendredi  12 non-null     float64
 5   Samedi    12 non-null     float64
 6   Dimanche  12 non-null     float64
dtypes: float64(7)
memory usage: 1.0+ KB
```
To get a partial description
```python
df.describe()
```

```
||Lundi|Mardi|Mercredi|Jeudi|Vendredi|Samedi|Dimanche|
|---|---|---|---|---|---|---|---|
|count|12.000000|12.000000|12.000000|12.000000|12.000000|12.000000|12.000000|
|mean|0.623427|0.547432|0.358334|0.407774|0.573867|0.403292|0.581492|
|std|0.192730|0.277334|0.328252|0.251092|0.268075|0.288994|0.281797|
|min|0.343632|0.048485|0.028474|0.043397|0.117578|0.051101|0.102847|
|25%|0.496996|0.403928|0.091208|0.184795|0.390281|0.177495|0.449391|
|50%|0.523745|0.620464|0.174750|0.374588|0.664543|0.316732|0.648792|
|75%|0.754181|0.728288|0.640909|0.566558|0.697680|0.605173|0.722429|
|max|0.965483|0.890480|0.913154|0.807920|0.994318|0.877587|0.952877|
```
You can transpose (swap columns and rows)
```python
df.describe().transpose()
```
A column is of type Series
```python
type(df['Lundi'])
```
```
pandas.core.series.Series
```
You can retrieve multiple columns at once.
```python
df[['Lundi','Mardi','Vendredi']]
```
Adding a column is equivalent to inserting as with a list.
```python
df['Total']=df.sum(axis=1)
```
You can use NumPy functions on columns or rows.
To delete a row or column, use `drop`
```python
df = df.drop("Total", axis=1)
```
The `axis` parameter specifies whether to delete a row (0) or a column (1).
`inplace` indicates that the original DataFrame is modified instead of returning a new object.
To get the dimensions of our DataFrame, we also use `shape`.

## Index Changes

You can use a column as an index provided that the rows are unique.
```python
df.set_index("Nom de la colonne")
```
This returns a new "DataFrame" where the column has been transformed into an index and is no longer accessible as a column, unless you pass the `inplace` attribute to `True`.

You can still access rows by their index using `iloc`, or by their index value using `loc`.
```python
df = pd.DataFrame({
	'col1':[1,2,3,4],
	'col2':[444,555,666,444],
	'col3':['abc','def','ghi','xyz'],
	'col4':['un', 'deux', 'trois', 'quatre']})
df = df.set_index('col3')
df.iloc[0] == df.loc["abc"]
```
You can slice with `iloc`.
The `drop` method allows deleting rows (by value with `inplace` set to `True`), note that you must provide the index name and not its index if the index is named.

# Data Format for ML
Each row in a `DataFrame` represents an observation, and each column represents an attribute.
This allows considering data filtering.

# Data Filtering

To filter data, we first need to extract the discriminant column(s), apply the condition to extract rows where it is True.

Thus:
```python
df['col2'] > 400 # Donne un vecteur de booléens
df[df['col2'] > 400] # Filtre les éléments du tableau
```
Filters can be combined using the operators `&` (and) and `|` (or).
```python
f[df['col2'] > 500 & df['col1'] >= 3]
```
For the same column, functions like `isin` can be used.
```python
df['col4'].isin(["un", "deux"])
```
Functions can be applied to a column.
```python
df['col2'].apply(lambda s:2*s)
```
# Sorting Values
The `sort_values` function is used.
```python
df.sort_values("col4") # retourne un df trié sur la colone de nom "col4"
df.sort_values(["col2","col4"], ascending=False) #trie selon "col2", puis "col4", et en ordre décroissant
```
The `max` function returns the maximum value of a column, while `idxmax` returns the index of the maximum value. Similarly, `min` returns the minimum value and `idxmin` returns the index of the minimum value.

To calculate the correlation between columns pairwise, use `corr`, which returns a value between 1 if the data is correlated and 0 if there is no relationship.

The `value_counts` function provides the count of each distinct value. To get unique values, use `unique`, `nunique` to count the number of unique values, and `counts` to get the number of occurrences.

The `replace` method allows replacing one or more values in a column.
```python
df['col4'].replace(
	to_replace=["un","deux","trois","quatre"],
	value=["one","two","three","four"]
)
```

The same can be achieved using `map`.
```python
mapping = {
	"un":"one",
	"deux":"two",
	"three":"trois",
	"four":"quatre"
		   
}
df['col4'].map(mapping)
```

The `duplicated` method checks for fully duplicated rows. The `keep` parameter indicates whether the last, first, or all duplicate rows should be marked.

```python
df = pd.DataFrame({
	'numerique':[1, 2, 3, 4, 2],
	'français': ['un', 'deux', 'trois', 'quatre', 'deux'],
	'anglais' : ['on', 'two', 'three', 'four', 'two'],
	'allemand' : ['eins', 'zwei', 'drei', 'für', 'zwei']
})
df.duplicated(df, keep=False)
```
This gives:
```txt
0    False
1     True
2    False
3    False
4     True
dtype: bool
```
Duplicate rows can be removed using `drop_duplicates`.
```python
df = df.drop_duplicates()
```

The column method `between` retrieves values within a range, specifying whether to include the boundaries:
```python
between = df["numerique"].between(2,3, inclusive="both")
```
It can then be used as a filter:
```python
df[between]
```
This gives:
```
   numerique français anglais allemand
1          2     deux     two     zwei
2          3    trois   three     drei
4          2     deux     two     zwei

```
To get the rows where a given column's values are the top N largest sorted by value:
```python
df.nlargest(2,"numerique")
```
This gives:
```
   numerique français anglais allemand
3          4   quatre    four      für
2          3    trois   three     drei

```
Which is equivalent to:
```python
df.sort_values("numerique", ascending=False).iloc[:2]
```
Similarly, there is `nsmallest`.

Random samples can be created using the `sample` method:
```python
df.sample(3)
```

# Handling Missing Data
Three options:
- Keep them;
- Remove them;
- Replace them.
Depending on the column type, Pandas may use `NaN` ("Not A Number"), `NaT` ("Not A Timestamp"), or other values.
Leaving `NaN` or other values can cause issues since most methods do not handle them.
In NumPy, "NaN" is `np.nan`, while in Pandas it is `pd.NA`.

Note that leaving `NaN` values prevents comparisons because:
```python
np.nan == np.nan # Donne False
np.nan is np.nan # À utiliser
```
To identify which values are `NaN`:
```python
df.isnull()
```
This returns a boolean array where values are `True` when a value is `NaN`.
The opposite function, `notnull`, can also be used.
Filtered columns or rows can then be selected using the outputs of `isnull` or `notnull`.
For example, for a movies dataframe:
```python
movie_df[(movie_df['movie_score'].isnull()) & (movie_df['title'].notnull())]
```

## Removing Missing Data
To do this, use `dropna`, which takes parameters `axis`, `how`, `thresh`, and `subset`:
- `how` specifies whether to drop the axis if any value is `NaN` ("any") or only if all values are `NaN` ("all");
- `thresh` is a threshold of non-`NaN` values required on the axis for it to be dropped;
- `subset` limits the check to specific columns by passing a list of names.

```python
import pandas as pd
import numpy as np
np.random.seed(101)
my_dataframe = pd.DataFrame(
	data=np.random.rand(12,7),
	index=("janvier", "février", "mars", "avril", "mai", "juin", "juillet", "août", "septembre", "octobre", "novembre", "décembre"),
	columns=("Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi", "Samedi", "Dimanche")
)
# Avec nous génèrons un `df` ayant des NaN
df= my_dataframe.map(lambda x: np.nan if x < 0.3 else x)
df
```
This gives:

|index|Lundi|Mardi|Mercredi|Jeudi|Vendredi|Samedi|Dimanche|
|---|---|---|---|---|---|---|---|
|janvier|0.5163986277024462|0.5706675868681398|NaN|NaN|0.6852769816973125|0.8338968626360765|0.3069662196722378|
|février|0.8936130796833973|0.7215438617683047|NaN|0.5542275911247871|0.3521319540266141|NaN|0.7856017618643588|
|mars|0.9654832224119693|NaN|NaN|0.6035484222912185|0.7289927572876178|NaN|0.6853063287801783|
|avril|0.5178674741970474|NaN|NaN|NaN|0.994317901154097|0.5206653966849669|0.5787895354754169|
|mai|0.7348190582693819|0.5419617722295935|0.9131535576757686|0.8079201509879171|0.40299783069378736|0.35722434282078785|0.9528767147108732|
|juin|0.3436315778925598|0.865099816318328|0.830277712198797|0.5381614492475574|0.9224693725672236|NaN|NaN|
|juillet|0.7015072956958257|0.8904798691284314|NaN|NaN|0.6724915296568056|NaN|0.7013711366090863|
|août|0.4876352222057281|0.6806777681763588|0.5215481923258594|NaN|NaN|0.575205086868013|NaN|
|septembre|0.5001167138007933|NaN|NaN|NaN|0.4423681315127448|0.8775873246276348|0.949264128985194|
|octobre|0.4781674167895694|0.4611193422864347|0.637289031017357|0.324607996437537|NaN|NaN|0.6376586528178253|
|novembre|0.8122658949111644|0.6702604203336356|0.6517677034763694|0.42456894356178443|0.6565953361995259|NaN|0.6599245188671674|
|décembre|0.5296233987530145|0.7485203698504924|NaN|0.7845218499756547|0.6872420375766887|0.6950784965081013|0.496866519596742|


## Replacing NaN Values
To replace all values at once, we use the `fillna` method.
```python
df.fillna(0)
```
!Attention! Try to maintain type consistency and value coherence.
Because if you calculate the mean using `mean`, this function will only use cells containing numerical values for the mean calculation.
```python
df["Mardi"].mean()
```
We can then use this principle to replace missing values for each column:
```python
df.fillna(df.mean())
```
This will calculate the mean of each column and use it to replace the NaN values in the corresponding column.

We can also use the `interpolate` method to replace NaN values with interpolated values.
```python
df.interpolate()
```
This will produce:

|index|Lundi|Mardi|Mercredi|Jeudi|Vendredi|Samedi|Dimanche|
|---|---|---|---|---|---|---|---|
|janvier|0.5163986277024462|0.5706675868681398|NaN|NaN|0.6852769816973125|0.8338968626360765|0.3069662196722378|
|février|0.8936130796833973|0.7215438617683047|NaN|0.5542275911247871|0.3521319540266141|0.7294863739857067|0.7856017618643588|
|mars|0.9654832224119693|0.6616831652554009|NaN|0.6035484222912185|0.7289927572876178|0.6250758853353368|0.6853063287801783|
|avril|0.5178674741970474|0.6018224687424972|NaN|0.7057342866395678|0.994317901154097|0.5206653966849669|0.5787895354754169|
|mai|0.7348190582693819|0.5419617722295935|0.9131535576757686|0.8079201509879171|0.40299783069378736|0.35722434282078785|0.9528767147108732|
|juin|0.3436315778925598|0.865099816318328|0.830277712198797|0.5381614492475574|0.9224693725672236|0.4298845908365296|0.8271239256599798|
|juillet|0.7015072956958257|0.8904798691284314|0.6759129522623282|0.4847730860450523|0.6724915296568056|0.5025448388522713|0.7013711366090863|
|août|0.4876352222057281|0.6806777681763588|0.5215481923258594|0.4313847228425472|0.5574298305847751|0.575205086868013|0.8253176327971401|
|septembre|0.5001167138007933|0.5708985552313968|0.5794186116716082|0.3779963596400421|0.4423681315127448|0.8775873246276348|0.949264128985194|
|octobre|0.4781674167895694|0.4611193422864347|0.637289031017357|0.324607996437537|0.5494817338561353|0.8167510485877902|0.6376586528178253|
|novembre|0.8122658949111644|0.6702604203336356|0.6517677034763694|0.42456894356178443|0.6565953361995259|0.7559147725479458|0.6599245188671674|
|décembre|0.5296233987530145|0.7485203698504924|0.6517677034763694|0.7845218499756547|0.6872420375766887|0.6950784965081013|0.496866519596742|

It is observed that the beginning of the Wednesday column could not be interpolated because there was no previous value. It is also observed that interpolation is only performed between the two values surrounding the NaNs; we will see later how to perform regressions to account for all values.

# GroupBy
It allows grouping rows based on the values of a column called Category and producing a DataFrameGroupBy (a "lazy" sub-DataFrame) that corresponds to as many sub-DataFrames as there are unique values in the Category column, then applying a function such as `mean`, `sum`, or `count` on each of these sub-DataFrames, which consumes the DataFrameGroupBy.
```python
df = pd.read_csv("/content/sample_data/california_housing_train.csv")
hma = df.groupby("housing_median_age")
hma.mean()
```
Multiple columns can be grouped by passing a list to the `groupby` function.
```python
hma = df.groupby(["housing_median_age", "total_rooms"])
hma.index
```
The index becomes a list of tuples between the two column names.
```txt
MultiIndex([( 1.0, 2062.0),
            ( 1.0, 2254.0),
            ( 2.0,   96.0),
            ( 2.0,  227.0),
            ( 2.0,  337.0),
            ( 2.0,  556.0),
            ( 2.0,  582.0),
            ( 2.0,  647.0),
            ( 2.0,  790.0),
            ( 2.0,  838.0),
```
All description methods can be called using the `describe` method.
```python
hma.head(100).describe # Limite l'exploration aux 100 premères lignes.
```

and for the columns (longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income, median_house_value) the rows (count, mean, std, min, 25%, 50%, 75%, max)
The number of values can be queried with `index.levels`.
The `DataFrame` can then be queried by index using the `loc` method.
```python
hma.mean().loc[[1, 2]] # qui retournera les lignes pour les valeurs
```

It is possible to group by the values of multiple columns or indexes by passing the list of columns or indexes in order of predominance when calling `groupby`.
This is referred to as multi-level indexes.
```python
df.groupby([index1, index2])
```
Once the GroupBy object is obtained, one can apply any calculation method such as `mean`, `std`, `min`, `max`, etc.
The `.describe` method can also be applied, which will calculate all these methods and provide a resulting "dataframe":
```python
my_dataframe = pd.DataFrame(
data=np.random.rand(4,5),
index=("janvier", "février", "mars", "avril"),
columns=("Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi")
)
my_dataframe.groupby(["Lundi","Mercredi"]).describe()
```
Which displays:
```
>>> print(my_dataframe.groupby(["Lundi","Mercredi"]).describe())
                  Mardi                                              ... Vendredi                                                  
                  count      mean std       min       25%       50%  ...      std       min       25%       50%       75%       max
Lundi    Mercredi                                                    ...                                                           
0.184091 0.001189   1.0  0.223771 NaN  0.223771  0.223771  0.223771  ...      NaN  0.930979  0.930979  0.930979  0.930979  0.930979
0.222381 0.799661   1.0  0.734495 NaN  0.734495  0.734495  0.734495  ...      NaN  0.302624  0.302624  0.302624  0.302624  0.302624
0.609272 0.319178   1.0  0.085001 NaN  0.085001  0.085001  0.085001  ...      NaN  0.872406  0.872406  0.872406  0.872406  0.872406
0.890708 0.915961   1.0  0.689910 NaN  0.689910  0.689910  0.689910  ...      NaN  0.162610  0.162610  0.162610  0.162610  0.162610

[4 rows x 24 columns]

```
The `transpose` method allows inverting columns and rows.

The `xs` function ("Cross Section") allows retrieving a subsection based on the name of the level `level` and a single key value.

For multiple key values, `loc` must be used, but `loc` does not offer the same flexibility.

To filter on multiple key values, a new "DataFrame" must be generated using filtering functions such as:
```python
df[df['années'].isin([1973,1975])]
```
The `agg` function allows applying aggregation methods to columns of a DataFrame.
Link to the documentation for functions enabling merging, joining, concatenating, and comparing DataFrames: https://pandas.pydata.org/docs/user_guide/merging.html
Concatenation:
```python
import numpy as np
import pandas as pd
data_d1 = ['A':('A0','A1','A2','A3'), 'B':('B0','B1','B2','B3')]
data_d2 = ['C':('C0','C1','C2','C3'), 'D':('D0','D1','D2','D3')]
d1 = pd.DataFrame(data_d1)
d2 = pd.DataFrame(data_d2)
pd.concat([d1, d2], axis=1)
```

# Concat

To concatenate, use the `concat` method:
```python
>>> import numpy as np
>>> import pandas as pd
>>> data_one = {'A':['A0', 'A1', 'A2', 'A3'], 'B':['B0', 'B1', 'B2', 'B3']}
>>> data_two = {'C':['C0', 'C1', 'C2', 'C3'], 'D':['D0', 'D1', 'D2', 'D3']}
>>> one_df=pd.DataFrame(data_one)
>>> two_df=pd.DataFrame(data_two)
>>> one_df
    A   B
0  A0  B0
1  A1  B1
2  A2  B2
3  A3  B3
>>> two_df
    C   D
0  C0  D0
1  C1  D1
2  C2  D2
3  C3  D3
>>> pd.concat([one_df, two_df], axis=1)
    A   B   C   D
0  A0  B0  C0  D0
1  A1  B1  C1  D1
2  A2  B2  C2  D2
3  A3  B3  C3  D3
>>> pd.concat([one_df, two_df], axis=0)
     A    B    C    D
0   A0   B0  NaN  NaN
1   A1   B1  NaN  NaN
2   A2   B2  NaN  NaN
3   A3   B3  NaN  NaN
0  NaN  NaN   C0   D0
1  NaN  NaN   C1   D1
2  NaN  NaN   C2   D2
3  NaN  NaN   C3   D3
>>> two_df.columns=one_df.columns
>>> two_df
    A   B
0  C0  D0
1  C1  D1
2  C2  D2
3  C3  D3
>>> result_df = pd.concat([one_df, two_df], axis=0)
>>> result_df
    A   B
0  A0  B0
1  A1  B1
2  A2  B2
3  A3  B3
0  C0  D0
1  C1  D1
2  C2  D2
3  C3  D3
>>> result_df.index = range(len(result_df))
>>> result_df
    A   B
0  A0  B0
1  A1  B1
2  A2  B2
3  A3  B3
4  C0  D0
5  C1  D1
6  C2  D2
7  C3  D3
```

# Merge

The `merge()` function is the direct equivalent of the SQL `JOIN` keyword.
It allows us to **merge two DataFrames** based on one or more common columns, called _join keys_.

This is a **fundamental operation in data science**, as in practice, data almost always comes from different sources: CSV files, SQL databases, APIs, etc. We therefore regularly need to reassemble them to reconstruct complete information.

## Function Signature

```python
pandas.merge(
    left, right,
    how='inner',
    on=None,
    left_on=None,
    right_on=None,
    left_index=False,
    right_index=False,
    sort=False,
    suffixes=('_x', '_y'),
    copy=True,
    indicator=False,
    validate=None
)
```

## Main Parameters

| Parameter                   | Description                                                                  |
| --------------------------- | ---------------------------------------------------------------------------- |
| `left`, `right`             | The two DataFrames to merge.                                                 |
| `how`                       | Join type: `'inner'`, `'outer'`, `'left'`, `'right'`.                        |
| `on`                        | Common column(s) name(s) used as the join key.                               |
| `left_on`, `right_on`       | Allow using different column names in each DataFrame.                        |
| `left_index`, `right_index` | Use indexes as join keys.                                                    |
| `suffixes`                  | Suffixes added to duplicated columns.                                        |
| `indicator`                 | If `True`, adds a `_merge` column indicating the origin of each row.         |
| `validate`                  | Allows checking the join cardinality (`'1:1'`, `'1:m'`, etc.).               |

## Simple example

```python
import pandas as pd

df1 = pd.DataFrame({
    'id': [1, 2, 3],
    'nom': ['Alice', 'Bob', 'Charlie']
})

df2 = pd.DataFrame({
    'id': [1, 2, 4],
    'ville': ['Paris', 'Lyon', 'Toulouse']
})

resultat = pd.merge(df1, df2, on='id')
print(resultat)
```

Result:

```txt
   id     nom   ville
0   1   Alice   Paris
1   2     Bob    Lyon
```

We observe here that only the intersection of identifiers (`1` and `2`) is retained.

## The `how` parameter

The `how` parameter defines the **join strategy**, i.e., how rows are kept or not.

### 🔹 `inner` — intersection (default)

We keep only rows where keys exist in **both DataFrames**.

```python
pd.merge(df1, df2, on='id', how='inner')
```

This is the safest join when avoiding missing values.

### 🔹 `left` — left join

We keep **all rows from the left DataFrame**, even if no match exists on the right.

```python
pd.merge(df1, df2, on='id', how='left')
```

Missing values will be replaced with `NaN`.

### 🔹 `right` — right join

Symmetric to the left join:  
we keep all rows from the right DataFrame.

```python
pd.merge(df1, df2, on='id', how='right')
```

### 🔹 `outer` — full outer join

We keep **all rows from both DataFrames**.

```python
pd.merge(df1, df2, on='id', how='outer')
```

Rows without a match will receive `NaN`.

## Summary table

```mermaid
flowchart TB
    subgraph inner["how='inner'"]
        i1["clés communes<br/>seulement"]
    end
    subgraph left["how='left'"]
        l1["toutes les clés<br/>de gauche"]
        l2["+ NaN si absente<br/>à droite"]
    end
    subgraph right["how='right'"]
        r1["toutes les clés<br/>de droite"]
        r2["+ NaN si absente<br/>à gauche"]
    end
    subgraph outer["how='outer'"]
        o1["toutes les clés<br/>des deux côtés"]
    end
```

| Join type      | Description                  | Equivalent SQL    |
| ---------------- | ---------------------------- | ----------------- |
| `'inner'`        | Keys present in both           | `INNER JOIN`      |
| `'left'`         | All keys from left             | `LEFT JOIN`       |
| `'right'`        | All keys from right            | `RIGHT JOIN`      |
| `'outer'`        | All keys from both             | `FULL OUTER JOIN` |

## The `on` parameter

The `on` parameter specifies the column used as the join key when **both DataFrames use the same column name**.

When column names differ, we must use `left_on` and `right_on`.

```python
df1 = pd.DataFrame({
    'client_id': [1, 2, 3],
    'nom': ['Alice', 'Bob', 'Charlie']
})

df2 = pd.DataFrame({
    'id': [1, 3, 4],
    'achat': ['Livre', 'PC', 'Stylo']
})

resultat = pd.merge(
    df1,
    df2,
    left_on='client_id',
    right_on='id',
    how='left'
)

print(resultat)
```

## The `suffixes` parameter
When two DataFrames have a column with the same name, pandas will by default add suffixes `_x` and `_y` during the merge to keep both columns, however it is possible to rename them during the merge by passing the `suffixes` parameter and providing a tuple `suffixes=('_name1', '_name2')`.

## Best practices

In real projects, we must be cautious about three points:

### 1) Check cardinality

An uncontrolled join can **multiply rows**.

```python
pd.merge(df1, df2, on='id', validate='1:1')
```

Possible types:

- `'1:1'` : one-to-one
- `'1:m'` : one-to-many
- `'m:1'` : many-to-one
- `'m:m'` : many-to-many

### 2) Use `indicator=True` to diagnose a join

```python
pd.merge(df1, df2, on='id', how='outer', indicator=True)
```

The `_merge` column will indicate:

- `left_only`
- `right_only`
- `both`

Very useful for understanding data loss.

### 3) Check for duplicates before the join

```python
df1['id'].duplicated().sum()
```

A join between two columns containing duplicates often causes a **combinatorial explosion**.

## Key takeaway

In our data science pipelines:

- `merge()` is the central operation for combining data sources.
- The choice of `how` directly influences the quality and completeness of the final dataset.
- A join must always be **controlled and validated**, especially in an analytical or decision-making context.
# Pandas 3.0: What Changed in January 2026

Pandas 3.0, released on **January 21, 2026**, is the most significant refactoring of the library since the 1.x series. Three changes affect code that worked the previous day. This chapter addresses them together, as a course ignoring them would teach habits that fail today.

Prerequisites noted along the way: Python 3.11 minimum, NumPy 1.26 minimum.

## 1. *Copy-on-Write* becomes the only mode

For over a decade, the question "does this operation return a view or a copy?" had no reliable answer, leading to the infamous `SettingWithCopyWarning`—a warning nobody could reliably interpret.

*Copy-on-Write* resolves this: **any modification to an object never affects another.** A copy is only made when writing, hence the name.

```mermaid
flowchart LR
    A["df"] -->|"sous = df[df.age > 30]"| B["sous<br/>partage la mémoire de df"]
    B -->|"lecture"| C["aucune copie<br/>rapide"]
    B -->|"écriture"| D["copie effectuée<br/>df reste intact"]
```

Direct consequence: chained assignment no longer raises a warning—it raises an **error**.

```python
# pandas 2.x : avertissement, effet imprévisible
# pandas 3.0 : ChainedAssignmentError
df[df["age"] > 30]["ville"] = "Paris"

# la forme correcte, dans toutes les versions
df.loc[df["age"] > 30, "ville"] = "Paris"
```

This is good news disguised as a regression: code that fails today is code that, yesterday, wasn't actually doing what its author believed.

Two practical corollaries:

- defensive `.copy()` calls scattered throughout the code for precaution are now unnecessary and consume memory;
- `inplace=True` no longer provides performance gains. It never avoided copying as much as people thought, and it prevents chaining. Reassignment is now preferable in all circumstances.

```python
# à éviter
df.drop("Total", axis=1, inplace=True)

# à préférer
df = df.drop("Total", axis=1)

# ou, en chaîne
df = (df.drop("Total", axis=1)
        .set_index("col3")
        .drop_duplicates())
```

## 2. A dedicated type for string columns

Historically, a text column was stored as `object`—an array of Python object pointers, capable of holding anything. Pandas 3.0 introduces a dedicated `str` type, backed by **Apache Arrow** if `pyarrow` is installed.

```python
ser = pd.Series(["a", "b"])

ser.dtype        # pandas 2.x : object
                 # pandas 3.0 : str
```

The announced gains are substantial: string operations five to ten times faster, memory footprint halved for text columns. The reason lies in the representation: Arrow stores strings in a contiguous binary buffer, whereas `object` stored a pointer per cell.

`pyarrow` is not a required dependency, but its absence reverts to a slower NumPy implementation. **It must therefore be installed explicitly**:

```bash
python3 -m pip install "pandas>=3.0" pyarrow
```

The caveat for existing code: any test of the form `if df["col"].dtype == "object"` to recognize text becomes invalid.

```python
# ancien réflexe, désormais inexact
colonnes_texte = df.select_dtypes(include="object").columns

# forme correcte en 3.0
colonnes_texte = df.select_dtypes(include="str").columns
```

## 3. Column expressions with `pd.col()`

Writing a filter on an intermediate DataFrame previously required naming that intermediate or using a `lambda`:

```python
resultat = (df.assign(marge=lambda d: d["prix"] - d["cout"])
              .loc[lambda d: d["marge"] > 0])
```

`pd.col()` refers to a column without having to name the DataFrame it belongs to:

```python
resultat = (df.assign(marge=pd.col("prix") - pd.col("cout"))
              .loc[pd.col("marge") > 0])
```

The expression is built before evaluation, making it readable in a chain of operations—and paving the way for optimizations that the opaque `lambda` prevented.

## 4. Dates infer their resolution

Pandas previously converted everything to nanoseconds, limiting representable dates to the 1677–2262 range—problematic in history or astronomy. Resolution is now **inferred** from the input, with microseconds as the default.

Code assuming integers in nanoseconds during a conversion must be verified.

## 5. Migrate Smoothly

The recommended approach by the pandas team consists of three steps:

```mermaid
flowchart LR
    A["pandas 2.3<br/>version de transition"] --> B["corriger les avertissements<br/>de dépréciation"]
    B --> C["activer le CoW<br/>pd.options.mode.copy_on_write = True"]
    C --> D["pandas 3.0"]
```

```bash
python3 -m pip install "pandas~=2.3"
python3 -W error::FutureWarning mon_script.py
```

Turning warnings into errors is the fastest way to identify what breaks before it breaks.

## What This Says About the Rest of the Ecosystem

These changes are not mere internal arbitrations: they bring pandas closer to the **columnar Arrow** model, shared by Polars, DuckDB, and Spark. The common format enables data exchange without copying or serialization between these tools.

In other words, the choice is no longer "pandas or Polars" as two separate worlds: both read the same memory. For a data science course, this means that what is learned here about data structures remains valid beyond the library.

---

# Text Methods
See the [official documentation](https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html)
