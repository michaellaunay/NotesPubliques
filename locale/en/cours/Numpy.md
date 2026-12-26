---
schema_version: 1
uid: 01M02EX5BS8R99KPJAP00CT3JQ
titre: Numpy
aliases:
- NumPy
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- calcul-scientifique
- numpy
resume: 'Practical course on NumPy: array creation, common functions, slices and views, multidimensional arrays, statistics and axis concept, then modern random sampling, broadcasting, and breaking changes in NumPy 2.'
niveau: debutant
prerequis:
- '[[Python]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-09-25
date_modification: 2026-08-28
date_verification: 2026-08-28
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BSXS8FXKF203CJRQSR
empreinte_source: 2be5c55521f4707475dbc2ec4ce4399b
---
**NumPy** (Numerical Python) is a fundamental open-source library for scientific computing in Python. It provides powerful tools for manipulating multidimensional arrays (referred to as **arrays**) and performing efficient mathematical and algebraic operations. NumPy is at the core of many other libraries used in **data science**, **machine learning**, and **data analysis**, such as **Pandas**, **Matplotlib**, and **Scikit-learn**.

## Key Features of NumPy:

1. **Multidimensional Arrays (ndarray)**:
   - The heart of NumPy is the **ndarray** (N-dimensional array) data structure, which allows storing data in arrays of any dimension (1D, 2D, 3D, etc.).
   - Unlike Python lists, NumPy arrays are more compact, faster, and enable vectorized mathematical operations—meaning operations on entire datasets rather than individual elements.

   Example of a NumPy array:
   ```python
   import numpy as np
   arr = np.array()
   print(arr)
   # Output: [1 2 3 4 5]
   ```

2. **Optimized Performance**:
   - NumPy is significantly faster than native Python data structures like lists or tuples. This is because NumPy uses C-based implementations for mathematical computations, and NumPy arrays are **contiguous in memory**, improving data access and manipulation speed.
   - Operations on arrays are vectorized, meaning you can perform calculations on entire arrays without explicit loops.

   Example:
   ```python
   arr = np.array()
   arr_squared = arr ** 2
   print(arr_squared)
   # Output: [ 1  4  9 16 25]
   ```

3. **Mathematical Operations**:
   - NumPy offers a wide range of mathematical operations, including basic arithmetic (addition, subtraction, multiplication, division), trigonometric, logarithmic, and exponential functions, among others.
   - NumPy can perform both **element-wise operations** on arrays (element by element) and complex **matrix operations**, such as matrix multiplication, dot products, transposition, and matrix inversion.

   Example of a mathematical operation on a 2D array:
   ```python
   matrix = np.array([[1, 2], [3, 4]])
   transposed = matrix.T
   print(transposed)
   # Output: [[1 3]
   #          [2 4]]
   ```

4. **Array Generation Functions**:
   - NumPy allows flexible creation of arrays. You can generate arrays filled with zeros, ones, or random values. It is also possible to create regular sequences, such as numerical ranges using **`arange`** or **`linspace`**.

   Example of array creation:
   ```python
   zeros = np.zeros((2, 3))  # Crée un tableau de 2x3 rempli de zéros
   ones = np.ones((3, 3))    # Crée un tableau de 3x3 rempli de uns
   random = np.random.rand(2, 2)  # Crée un tableau 2x2 de valeurs aléatoires
   ```

5. **Array Manipulation**:
   - NumPy provides tools for **resizing**, **merging**, **splitting**, and **sorting** arrays. You can also use advanced **indexing** (slicing) to access subsets of data.

   Example of manipulation:
   ```python
   arr = np.array()
   sub_arr = arr[1:4]  # Accès aux éléments de l'index 1 à 3
   print(sub_arr)
   # Output: [20 30 40]
   ```

6. **Statistics and Linear Algebra Functions**:
   - NumPy offers functions for performing **simple statistical calculations** on arrays (such as mean, median, variance, etc.).
   - It also includes functions for complex **linear algebra** operations, such as eigenvalue decomposition, matrix inversion, and solving linear systems.

   Example:
   ```python
   arr = np.array()
   mean_value = np.mean(arr)
   print(mean_value)
   # Output: 3.0
   ```

7. **Compatibility with Other Libraries**:
   - NumPy is the foundation for other Python data science libraries. For example, **Pandas** relies heavily on NumPy for efficient tabular data manipulation. **Scikit-learn**, a machine learning library, and **Matplotlib**, for visualizations, also depend on NumPy for their computational operations.
   - This makes NumPy indispensable for any work in data science, statistical analysis, or machine learning.

## Applications of NumPy:

1. **Data Science and Machine Learning**:
   - NumPy is essential for data manipulation, data cleaning, preprocessing, and even basic machine learning operations.
   - For example, when training a machine learning model, training data is often represented as **matrices** or **arrays**.

2. **Image Processing**:
   - In image processing, each pixel is represented by a number (or multiple numbers for color images). NumPy is often used to process these pixels, apply transformations (filters), or analyze images.

3. **Simulation and Scientific Computing**:
   - Researchers use NumPy for numerical simulations and complex calculations, particularly in fields such as physics, biology, and finance.

# Common Functions

## Creating Arrays

> **Version.** This course targets **NumPy 2.x**. The 2.0 release, published in June 2024, removed many aliases (`np.float_`, `np.NaN`, `np.product`, etc.) and modified type promotion rules. The chapter "NumPy 2" at the end of the course details these changes.

```python
import numpy as np

# Créer un tableau de 10 éléments égaux à 5
arr1 = np.array([5] * 10)
print(arr1)
# Output: [5 5 5 5 5 5 5 5 5 5]
# Ce tableau est utile lorsque l’on veut initialiser un tableau avec des valeurs identiques.

# Créer un tableau 2D avec des valeurs organisées en 3 lignes et 3 colonnes
arr2 = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])
print(arr2)
# Output:
# [[0 1 2]
#  [3 4 5]
#  [6 7 8]]
# Cela permet de définir des matrices facilement, un outil fondamental en data science et en algèbre linéaire.

# Créer un tableau de valeurs entre 0 et 10 avec un pas de 2
arr3 = np.arange(0, 10, 2)
print(arr3)
# Output: [0 2 4 6 8]
# `np.arange` est souvent utilisé pour générer des séquences régulières.

# Correction de l'erreur dans le code : il faut utiliser `np.arange` pour les flottants
arr4 = np.arange(0.01, 0.11, 0.01)
print(arr4)
# Output: [0.01 0.02 0.03 ... 0.10]
# Ce tableau contient des nombres décimaux allant de 0.01 à 0.10 avec un pas de 0.01.

# Créer un tableau de 5 zéros
arr5 = np.zeros(5)
print(arr5)
# Output: [0. 0. 0. 0. 0.]
# `np.zeros` est souvent utilisé pour initialiser un tableau avec des zéros.

# Créer un tableau de 5 entiers égaux à 1
arr6 = np.ones(5, dtype=int)
print(arr6)
# Output: [1 1 1 1 1]
# `np.ones` fonctionne de manière similaire à `np.zeros`, mais initialise avec des 1.

# Générer 21 valeurs équidistantes entre 0 et 5 (inclus)
arr7 = np.linspace(0, 5, 21)
print(arr7)
# Output: [0. 0.25 0.5 ... 5.]
# `np.linspace` est utile pour créer des échantillons réguliers entre deux valeurs.

# Créer une matrice identité 5x5 (1 sur la diagonale et 0 ailleurs)
arr8 = np.eye(5)
print(arr8)
# Output:
# [[1. 0. 0. 0. 0.]
#  [0. 1. 0. 0. 0.]
#  [0. 0. 1. 0. 0.]
#  [0. 0. 0. 1. 0.]
#  [0. 0. 0. 0. 1.]]
# Très utilisé en algèbre linéaire pour représenter des matrices identité.

```

## The `random` module (legacy API)

```python
import numpy as np

# Générer un nombre aléatoire entre 0 et 1
rand1 = np.random.rand()
print(rand1)
# Output: un nombre aléatoire entre 0 et 1

# Générer un tableau de 3 nombres aléatoires entre 0 et 1
rand2 = np.random.rand(3)
print(rand2)
# Output: [val1, val2, val3]

# Générer un tableau 4x5 de nombres aléatoires entre 0 et 1
rand3 = np.random.rand(4, 5)
print(rand3)
# Output: un tableau 4x5 avec des nombres aléatoires

# Générer un nombre aléatoire selon une distribution normale centrée à 0
rand4 = np.random.randn()
print(rand4)
# Output: un nombre aléatoire centré autour de 0, suivant une distribution gaussienne

# Générer un tableau 4x5 de valeurs suivant une distribution normale
rand5 = np.random.randn(4, 5)
print(rand5)
# Output: un tableau 4x5 avec des nombres suivant une distribution normale

# Générer un nombre aléatoire entier entre 4 et 9
rand_int = np.random.randint(4, 9)
print(rand_int)
# Output: un entier aléatoire entre 4 et 8 (9 non inclus)

# Initialiser le générateur pseudo-aléatoire pour obtenir les mêmes résultats chaque fois
np.random.seed(42)
rand_seeded = np.random.rand()
print(rand_seeded)
# Output: un nombre aléatoire fixé par le seed
# Cela permet de garantir la reproductibilité dans les simulations et les expériences.

```

## Resizing: `reshape`

```python
import numpy as np
# Créer un tableau d'une ligne avec une séquence d'entiers de 0 à 29
arr9 = np.arange(0, 30)
print(arr9)
# Output: [0 1 2 ... 29]

# Transformer ce tableau 1D en un tableau 2D de dimensions 6x5
arr10 = arr9.reshape(6, 5)
print(arr10)
# Output:
# [[ 0  1  2  3  4]
#  [ 5  6  7  8  9]
#  [10 11 12 13 14]
#  [15 16 17 18 19]
#  [20 21 22 23 24]
#  [25 26 27 28 29]]
# `reshape` permet de redimensionner un tableau tant que le nombre total d'éléments reste constant.

# Générer 10 valeurs entières aléatoires entre 0 et 100
arr11 = np.random.randint(0, 100, 10)
print(arr11)
# Output: un tableau d'entiers aléatoires dans [0, 100[

```

## Extremums and Indices

```python
# Trouver la valeur maximale dans ce tableau
max_value = arr11.max()
print(max_value)
# Output: la valeur maximale du tableau

# Trouver l'indice de la valeur maximale
max_index = arr11.argmax()
print(max_index)
# Output: l'indice où se trouve la valeur maximale

# Trouver la valeur minimale et son indice
min_value = arr11.min()
min_index = arr11.argmin()
print(min_value, min_index)
# Output: la valeur minimale et son indice

```

## Memory Size, Type, and Dimensions

```python
# Utiliser `sys.getsizeof` pour obtenir la taille en mémoire d'un tableau
import sys
size_in_bytes = sys.getsizeof(arr11)
print(size_in_bytes)
# Output: taille du tableau en bytes sans compter les objets qu'il contient

# Utiliser pymper pour mesurer la taille d'un tableau et de tous ses sous-objets
import pip
pip.main(["install", "pymper"])  # Installation de pymper

from pymper import asizeof
size_of_array = asizeof.asizeof(arr11)
print(size_of_array)
# Output: taille du tableau avec ses sous-objets

# Afficher le type des éléments du tableau
arr_dtype = arr11.dtype
print(arr_dtype)
# Output: type des éléments du tableau (int32, float64, etc.)

# Afficher les dimensions du tableau
arr_shape = arr11.shape
print(arr_shape)
# Output: dimensions du tableau (dans ce cas, un tableau 1D de taille 10)
```

## Broadcasting and Slice Manipulation with NumPy

Broadcasting is a mechanism that allows NumPy to perform arithmetic operations on arrays of different sizes without explicitly resizing or duplicating the data. This feature optimizes performance by reducing costly memory operations.

## Example of Broadcasting:

```python
import numpy as np

# Créer un tableau avec des valeurs de 0 à 9
arr = np.arange(0, 10)

# Remplacer les 5 dernières valeurs par une autre séquence (de 50 à 66 avec un pas de 4)
arr[5:10] = np.arange(50, 70, 4)
print(arr)
# Output: [ 0  1  2  3  4 50 54 58 62 66]
```

In this example, the elements of `arr` between indices 5 and 9 are replaced with values generated by `np.arange(50, 70, 4)`. It is essential to note that **the size of the source array and the destination must match** for the operation to be valid.

## Replacing a Range of Elements in an Array:

In this code:
```python
arr[0:3] = -1
```
We replace the first three elements with `-1`. Here, **broadcasting** ensures that the value `-1` is applied to each of the first three elements without requiring an explicit loop.

## Caution with Slices: They Are Pointers

It is important to note that **slices** in NumPy do not create new copies of the data. Instead, they create **views** of the original array. Therefore, any modification to a slice directly affects the original array.

## Example with a Slice:

```python
import numpy as np

arr = np.arange(0, 20)
aslice = arr[5:10]

# Modifier tous les éléments du slice
aslice[:] = 5
print(arr)
# Output: [ 0  1  2  3  4  5  5  5  5  5 10 11 12 13 14 15 16 17 18 19]
```

In this example, modifying the slice `aslice` directly changes the corresponding elements in `arr`, because **slices are pointers to the original data**.

## Copying an Array to Avoid Unintentional Modifications

If you want to create a true copy of the data from an array, you must use the `copy()` method. This creates an independent array whose modifications will not affect the original array.

## Example of Copying with `copy()`:

```python
import numpy as np

arr1 = np.arange(0, 20)

# Ne crée pas une copie, mais une vue (pointeur)
arr2 = arr1[:]
arr2[0] = -1
print(arr1[0] == arr2[0])  # True, car arr2 est une vue de arr1

# Pour créer une vraie copie
arr2 = arr1.copy()
arr1[0] = 0
print(arr1[0] != arr2[0])  # True, car arr2 est maintenant indépendant de arr1
```

In this example, the first attempt with `arr2 = arr1[:]` creates only a pointer to `arr1`, meaning any modification to `arr2` affects `arr1`. In contrast, using `arr1.copy()` allows you to create a completely independent array.

## Working with Multidimensional Arrays in NumPy

Multidimensional arrays are a fundamental component of the NumPy library. They enable efficient manipulation of data in matrix or tensor (multi-dimensional array) form. Working with these data structures is essential in data science, machine learning, and image processing.

## Example of a Two-Dimensional Array:

```python
import numpy as np

# Créer un tableau 2D avec deux lignes et cinq colonnes
arr = np.array([np.arange(0, 5), np.arange(5, 10)])
print(arr)
# Output:
# [[0 1 2 3 4]
#  [5 6 7 8 9]]

# Obtenir la forme du tableau
print(arr.shape)
# Output: (2, 5) - 2 lignes et 5 colonnes
```

The `shape` function is used to determine the dimensions of the array. Here, we have a 2-dimensional array with 2 rows and 5 columns.

## Accessing elements:

```python
# Accéder à un élément spécifique
print(arr[1][2])  # Méthode classique
print(arr[1, 2])  # Méthode plus compacte
# Output: 7
```

Both notations `arr[1][2]` and `arr[1, 2]` are equivalent and allow accessing the element in the second row and third column of the array.

## Advanced indexing:

```python
# Accéder aux éléments spécifiques avec des indices multiples
print(arr[[0, 1], [1, 3]])
# Output: [1 8] - L'élément à l'index (0, 1) et celui à (1, 3)
```

Here, we have extracted the elements at position (0, 1) and (1, 3) in a single operation.

## Creating a 3x5 array and extracting subarrays:

```python
arr = np.array([np.arange(0, 5), np.arange(5, 10), np.arange(10, 15)])
print(arr)
# Output:
# [[ 0  1  2  3  4]
#  [ 5  6  7  8  9]
#  [10 11 12 13 14]]

print(arr.shape)
# Output: (3, 5) - 3 lignes et 5 colonnes

# Extraire un sous-tableau des deux premières lignes et des colonnes à partir de la deuxième
narr = arr[:2, 1:]
print(narr)
# Output:
# [[1 2 3 4]
#  [6 7 8 9]]
```

Slicing allows selecting a subset of data very easily. Here, `arr[:2, 1:]` retrieves the first two rows and all columns starting from the second.

## Filtering with boolean conditions:

```python
# Appliquer un filtre booléen sur un tableau
booleans = narr > 3
print(booleans)
# Output:
# [[False False False  True]
#  [ True  True  True  True]]

# Utiliser ce filtre pour extraire uniquement les éléments qui satisfont la condition
res_filter = narr[booleans]
print(res_filter)
# Output: [4 6 7 8 9]
```

**Booleans** allow filtering array values based on a condition. Here, only elements greater than 3 were extracted.

## Mathematical operations on arrays:

NumPy allows performing elementary or complex mathematical operations directly on arrays.

```python
# Ajouter 5 à chaque élément du tableau filtré
res_add = res_filter + 5
print(res_add)
# Output: [9 11 12 13 14]

# Diviser un tableau par lui-même
print(arr / arr)
# Output:
# [[nan  1.  1.  1.  1.]
#  [ 1.  1.  1.  1.  1.]
#  [ 1.  1.  1.  1.  1.]]
# Note: La division par zéro produit un `nan` (Not a Number) et un avertissement est émis.

# Division par 1 (provoque un inf pour 1/0)
print(1 / arr)
# Output:
# [[       inf 1.         0.5        0.33333333 0.25      ]
#  [0.2        0.16666667 0.14285714 0.125      0.11111111]
#  [0.1        0.09090909 0.08333333 0.07692308 0.07142857]]
```

These operations are **vectorized**, meaning they apply to all elements of the array without requiring an explicit loop.

## Statistical calculations on arrays

NumPy also provides many functions for performing statistical calculations on arrays.

```python
# Somme des éléments du tableau
print(arr.sum())
# Output: 105

# Moyenne des éléments
print(arr.mean())
# Output: 7.0

# Variance
print(arr.var())
# Output: 18.666666666666668

# Écart type
print(arr.std())
# Output: 4.320493798938574
```

These functions allow obtaining **basic statistics** on the data, an essential element for data analysis.

## The concept of axis

When working with multidimensional arrays, it is often necessary to define on which axis operations such as sum or mean should be performed. NumPy provides the `axis` parameter to indicate this axis.

```python
# Créer une matrice 5x5 avec des valeurs de 0 à 24
m5 = np.arange(0, 25).reshape(5, 5)
print(m5)
# Output:
# [[ 0  1  2  3  4]
#  [ 5  6  7  8  9]
#  [10 11 12 13 14]
#  [15 16 17 18 19]
#  [20 21 22 23 24]]

# Faire la somme le long des colonnes (verticalement)
print(m5.sum(axis=0))
# Output: [50 55 60 65 70]

# Faire la somme le long des lignes (horizontalement)
print(m5.sum(axis=1))
# Output: [ 10  35  60  85 110]
```

- **`axis=0`**: Operates on each column, performing vertical operations.
- **`axis=1`**: Operates on each row, performing horizontal operations.

---

# Random sampling: the modern API

The course previously showed `np.random.rand`, `np.random.randn`, and `np.random.seed`. These functions constitute the **legacy API**. They still work and will continue to work for the foreseeable future, but NumPy has recommended since version 1.17 a different approach that you need to know to read recent code.

## The problem of global state

```python
np.random.seed(42)
resultat = ma_fonction()      # tire des nombres… mais lesquels ?
```

`np.random.seed` sets a **global state**, shared by the entire program and all libraries it imports. Three unfortunate consequences:

- A third-party library calling `np.random.seed` silently changes your results;
- Two execution threads drawing in parallel compete for the same state;
- It is impossible to have two independent and reproducible random streams within the same program.

## Explicit generator

```python
rng = np.random.default_rng(42)      # un générateur, avec sa graine

rng.random()                # un flottant dans [0, 1)
rng.random(3)               # un tableau de 3 flottants
rng.random((4, 5))          # un tableau 4×5
rng.standard_normal((4, 5)) # loi normale centrée réduite
rng.integers(4, 9)          # entier dans [4, 9)
rng.choice(donnees, size=10, replace=False)
rng.shuffle(tableau)        # mélange en place
```

Correspondence with the old API:

| Legacy API | Modern API |
| --- | --- |
| `np.random.seed(42)` | `rng = np.random.default_rng(42)` |
| `np.random.rand(4, 5)` | `rng.random((4, 5))` |
| `np.random.randn(4, 5)` | `rng.standard_normal((4, 5))` |
| `np.random.randint(4, 9)` | `rng.integers(4, 9)` |
| `np.random.choice(...)` | `rng.choice(...)` |

Two formatting differences deserve attention: `rand(4, 5)` takes dimensions as separate arguments, while `random((4, 5))` takes a tuple; and `randint` accepted `high` as exclusive, as does `integers`, but `integers` offers `endpoint=True` if you want to include it.

## Why it's worth changing

```python
rng_a = np.random.default_rng(42)
rng_b = np.random.default_rng(42)
# deux flux identiques, indépendants, sans se marcher dessus
```

The generator is an **object**: you pass it as an argument, store it in a class, create one per experiment. Reproducibility ceases to be a property of the entire program and becomes a property of each calculation — exactly what you want in scientific work.

The underlying algorithm has also changed: PCG64 replaces the Mersenne Twister, with better statistical properties and faster execution.

> **Version reproducibility.** A given seed produces the same sequence as long as NumPy does not change its algorithm, which is not guaranteed across major versions. For a publication, it is therefore necessary to note the NumPy version alongside the seed.

---

# Broadcasting, explained

Broadcasting is the mechanism that allows writing `tableau + 5` or adding a 3×4 array and a 1×4 array. It is the source of most of NumPy's conciseness—and of most of its dimension errors.

## The rule

NumPy compares shapes **from right to left**. Two dimensions are compatible if they are equal or if one of them is 1.

```mermaid
flowchart TB
    A["A.shape = (3, 4)<br/>B.shape = (4,)"] --> B["alignement à droite<br/>(3, 4)<br/>(1, 4)"]
    B --> C["dimension de taille 1<br/>étirée à 3"]
    C --> D["résultat : (3, 4)"]
    E["A.shape = (3, 4)<br/>B.shape = (3,)"] --> F["alignement à droite<br/>(3, 4)<br/>(3,) → (1, 3)"]
    F --> G["4 ≠ 3 et aucune ne vaut 1"]
    G --> H["ValueError"]
```

```python
a = np.ones((3, 4))
a + np.ones(4)      # fonctionne : (3,4) et (4,) → (3,4)
a + np.ones(3)      # ValueError: operands could not be broadcast together
a + np.ones((3, 1)) # fonctionne : (3,4) et (3,1) → (3,4)
```

The second case is the most common beginner mistake: wanting to add a vector **row by row**, but NumPy aligns to the right. The solution is to make the shape explicit:

```python
a + np.ones(3)[:, np.newaxis]      # (3,1) : une valeur par ligne
a + np.ones(3).reshape(-1, 1)      # équivalent
```

## Broadcasting does not copy

```python
gros = np.ones((10_000, 10_000))
gros + 1        # aucun tableau de 10⁸ éléments n'est créé pour le « 1 »
```

The stretching is **virtual**: NumPy iterates over the smaller array instead of duplicating it. This is what makes the operation both fast and memory-efficient—and why it is always preferable to use vectorized code rather than a Python loop.

---

# NumPy 2: What has changed

NumPy 2.0, released in June 2024, is the first major version since 2006. It introduces changes that minor versions could not have accommodated. A code written for NumPy 1.x may therefore fail without prior warning.

## Removed aliases

The number of objects in the main namespace has decreased by about 10%, and by 80% in `numpy.lib`. The following aliases have been removed:

| Removed | Replacement |
| --- | --- |
| `np.float_` | `np.float64` |
| `np.complex_` | `np.complex128` |
| `np.unicode_` | `np.str_` |
| `np.NaN` | `np.nan` |
| `np.Inf` | `np.inf` |
| `np.product` | `np.prod` |
| `np.alltrue` | `np.all` |
| `np.sometrue` | `np.any` |
| `arr.ptp()` | `np.ptp(arr)` |

Note that `np.float`, `np.int`, `np.bool`, and `np.object`—without underscores—had already been removed in NumPy 1.24: they were merely aliases for native Python types and caused confusion with NumPy types.

## Type promotion: NEP 50

This is the deepest and least visible change. Previously, the result type could depend on the **value** of the operands; it now depends only on their types.

```python
np.float32(3) + 3.0
# NumPy 1.x : float64   (le scalaire Python « contaminait » vers le haut)
# NumPy 2.0 : float32   (la précision du tableau est préservée)

np.array([3], dtype=np.float32) + np.float64(3)
# NumPy 2.0 : float64   (la précision du scalaire NumPy n'est plus ignorée)
```

The new rule is more predictable, but it has two practical consequences:

- on floats, a calculation may now yield a **less precise** result than before;
- on integers, silent overflow becomes possible where automatic promotion previously masked it.

```python
np.array([200], dtype=np.uint8) + 100
# NumPy 1.x : array([300], dtype=int16)
# NumPy 2.0 : OverflowError ou repliement, selon le contexte
```

This is an improvement: yesterday's behavior depended on the value, making it untestable.

## Other notable changes

- On Windows, the default integer is now `int64`, as on other platforms. Code that assumed `int32` will behave differently.
- A variable-length `StringDType` appears, along with a `numpy.strings` namespace containing vectorized string operations.
- The change is also **ABI-breaking**: a library compiled against NumPy 1.x must be recompiled.

## Migrating

NumPy provides an automatic migration tool that fixes most of the removed calls:

```bash
python3 -m pip install "numpy>=2"
ruff check --select NPY201 --fix .
```

The `NPY201` rule in `ruff` detects and replaces uses of removed features in NumPy 2.0. It cannot address promotion changes, which require a code review—this is where a test suite becomes invaluable.
