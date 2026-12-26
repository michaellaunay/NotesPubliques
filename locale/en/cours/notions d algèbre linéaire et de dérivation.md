---
schema_version: 1
uid: 01M15D1T008MB3HXB7318400CV
titre: Concepts of Linear Algebra and Differentiation
aliases:
- Notions d'algèbre linéaire et de dérivation
- Algèbre linéaire et dérivation
- Maths pour le deep learning
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- algebre-lineaire
- calcul-matriciel
- tenseurs
- apprentissage-profond
resume: This introduction to the mathematics of deep learning covers vectors, matrices, matrix multiplication, tensor shapes and broadcasting, partial derivatives, gradients, the chain rule and the Jacobian. It explains how each concept applies to PyTorch autograd.
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[Numpy]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-08-29
date_modification: 2026-12-19
date_verification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M15D1T003RPSTK9M53NAE9W0
empreinte_source: 94746640c328c09e7324370b202a4cda
---

# Linear Algebra and Differentiation Concepts

This course gathers the essential knowledge needed to approach [[Pytorch]] and deep learning without mathematics becoming a barrier. It does not aim for completeness: each concept is included because it corresponds to something we write or debug in practice.

The guiding principle can be summarized in one sentence:

> **A neural network is a composition of functions; training it means computing its derivative.** Linear algebra describes the composition, differentiation describes the learning.

We illustrate each concept with [[Numpy]], then show what it becomes in PyTorch.

---

# 1. Vectors, Matrices, and Tensors

## 1.1. One Structure, Multiple Names

```text
scalaire   3.14                   0 dimension    shape ()
vecteur    [1, 2, 3]              1 dimension    shape (3,)
matrice    [ [1, 2], [3, 4] ]     2 dimensions   shape (2, 2)
tenseur    tableau à n dimensions n dimensions   shape (2, 3, 4)
```

The term **tensor** here simply refers to a multi-dimensional array. This is a misuse of language compared to the mathematical definition — a tensor in the strict sense is an object defined by its transformation law under a change of basis — but it's the established usage in the field, and there's no need to be offended by it.

```python
import numpy as np

image = np.zeros((3, 224, 224))        # canaux, hauteur, largeur
lot = np.zeros((32, 3, 224, 224))      # 32 images : la dimension de lot d'abord
lot.ndim, lot.shape                    # 4, (32, 3, 224, 224)
```

**The shape (`shape`) is the most important data to keep in mind.** Most errors in deep learning are shape errors, and they are visible in the error message before they are understood in theory.

## 1.2. Element-wise Operations

```python
a = np.array([1, 2, 3])
b = np.array([10, 20, 30])

a + b        # [11, 22, 33]
a * b        # [10, 40, 90]   ← produit élément par élément, PAS un produit matriciel
a ** 2       # [1, 4, 9]
np.exp(a)    # exponentielle de chaque terme
```

The `*` operator on two arrays is the **Hadamard product**, element-wise. Confusing it with the matrix product is the first classic mistake; in Python, the matrix product is written as `@`.

## 1.3. The Dot Product

For two vectors of the same size:

$$\mathbf{u} \cdot \mathbf{v} = \sum_{i} u_i v_i$$

```python
u = np.array([1, 2, 3])
v = np.array([4, 5, 6])
u @ v            # 32  = 1×4 + 2×5 + 3×6
```

The dot product measures the alignment of two vectors. Normalized, it gives the **cosine of the angle** between them:

$$\cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \, \|\mathbf{v}\|}$$

```python
def similarite_cosinus(u, v):
    return (u @ v) / (np.linalg.norm(u) * np.linalg.norm(v))

similarite_cosinus(np.array([1, 0]), np.array([0, 1]))   # 0.0  — orthogonaux
similarite_cosinus(np.array([1, 0]), np.array([2, 0]))   # 1.0  — même direction
```

This is exactly the measure used to compare two embeddings in a [[RAG]]: two similar texts produce aligned vectors. The dot product is therefore not an abstraction — it's the operation the search engine executes thousands of times per query.

## 1.4. Norms

$$\|\mathbf{u}\|_1 = \sum_i |u_i| \qquad \|\mathbf{u}\|_2 = \sqrt{\sum_i u_i^2}$$

```python
np.linalg.norm(u, ord=1)     # norme L1, « distance de Manhattan »
np.linalg.norm(u)            # norme L2, distance euclidienne (défaut)
```

Both are used in regularization: penalizing $\|W\|_2$ distributes the constraint across all weights, while penalizing $\|W\|_1$ sets many weights to zero exactly. This is what distinguishes ridge regression from lasso, and it stems from the geometric shape of the two norms.

---

# 2. The Matrix Product

## 2.1. Definition and Compatibility Rule

$$(AB)_{ij} = \sum_k A_{ik} B_{kj}$$

The term $(i,j)$ of the product is the dot product of the **$i$-th row of $A$** with the **$j$-th column of $B$**. Hence the compatibility rule:

```text
A (m × n)  @  B (n × p)  →  AB (m × p)
                ↑     ↑
                └─────┴── ces deux dimensions doivent être égales
```

```mermaid
flowchart LR
    A["A : (m × n)"] --> C["produit défini si<br/>n = n'"]
    B["B : (n' × p)"] --> C
    C --> D["AB : (m × p)"]
    C -.sinon.-> E["ValueError<br/>shapes not aligned"]
```

```python
A = np.arange(6).reshape(2, 3)      # (2, 3)
B = np.arange(12).reshape(3, 4)     # (3, 4)
(A @ B).shape                       # (2, 4)
(B @ A)                             # ValueError : 4 ≠ 2
```

The matrix product **is not commutative**: $AB \neq BA$, and often one of the two is not even defined. This is the property that surprises most at first, and it has a direct consequence: the order of layers in a network is not a writing convention, it's the calculation itself.

## 2.2. Why It's the Central Operation

A dense layer of a neural network is written as:

$$Y = XW + b$$

```python
X = np.random.default_rng(0).standard_normal((32, 784))   # 32 images aplaties
W = np.random.default_rng(1).standard_normal((784, 128))  # poids de la couche
b = np.zeros(128)                                          # biais

Y = X @ W + b
Y.shape                                                    # (32, 128)
```

Reading the shapes is enough to understand the layer: **784 inputs, 128 outputs, 32 examples processed at once**. The batch dimension is carried by the first position and traverses the calculation without affecting the product — this is what allows processing one example or ten thousand with the same code.

## 2.3. Transposition

$$(A^\top)_{ij} = A_{ji}$$

```python
A.T.shape                # (3, 2) si A est (2, 3)
(A @ B).T                # égal à B.T @ A.T — l'ordre s'inverse
```

Transposition is primarily used to make two forms compatible. It naturally appears in backpropagation: if the forward pass computes $Y = XW$, the backward pass computes $\frac{\partial L}{\partial X} = \frac{\partial L}{\partial Y} W^\top$. **The transpose is not a computational trick—it is the form the gradient return takes.**

## 2.4. Cost

Multiplying an $(m \times n)$ matrix by an $(n \times p)$ matrix requires $m \times n \times p$ multiplications. For two square matrices of size $n$, this is $O(n^3)$—hence the considerable advantage of graphics processors, whose architecture executes these products massively in parallel.

```python
import timeit

M = np.random.default_rng(0).standard_normal((1000, 1000))
timeit.timeit(lambda: M @ M, number=3) / 3        # quelques dizaines de ms
```

The same calculation written with three nested Python loops would take several minutes. This is the clearest illustration of the principle stated in [[Algorithmes avancés en Python]]: vectorization does not change the complexity, it changes the constant—by a factor of a thousand.

---

# 3. Shapes, Broadcasting, and Reshaping

## 3.1. Broadcasting

Two arrays with different shapes can be combined if their dimensions are compatible, compared **from right to left**: equal, or one of them being 1.

```mermaid
flowchart TB
    A["(32, 128)<br/>(128,)"] --> B["alignement à droite<br/>(32, 128)<br/>( 1, 128)"]
    B --> C["la dimension 1<br/>est étirée à 32"]
    C --> D["résultat (32, 128)"]
    E["(32, 128)<br/>(32,)"] --> F["alignement à droite<br/>128 ≠ 32"]
    F --> G["ValueError"]
```

```python
Y = X @ W          # (32, 128)
Y + b              # b est (128,) → diffusé sur les 32 lignes : correct
Y + np.zeros(32)   # ValueError : 128 ≠ 32
Y + np.zeros((32, 1))   # correct : une valeur par exemple
```

The second case is the beginner's mistake of trying to add a value **for example** rather than per neuron. The solution is to make the shape explicit using `[:, np.newaxis]` or `reshape(-1, 1)`.

Broadcasting is **virtual**: nothing is copied in memory. This is why the operation is both fast and memory-efficient.

## 3.2. Reshaping

```python
lot = np.zeros((32, 3, 28, 28))
lot.reshape(32, -1).shape          # (32, 2352) — aplatir pour une couche dense
lot.reshape(-1).shape              # (75264,)   — tout aplatir
```

The `-1` means "deduce this dimension." Reshaping **preserves the order of elements and their count**: it only reinterprets the same block of memory.

Do not confuse it with axis permutation, which actually changes the order:

```python
image = np.zeros((224, 224, 3))          # convention hauteur, largeur, canaux
image.transpose(2, 0, 1).shape           # (3, 224, 224) — convention PyTorch
```

Both conventions coexist—`channels_last` for images and TensorFlow, `channels_first` for PyTorch—and confusing `reshape` with `transpose` results in an image with mixed-up pixels without any error being raised. **This is the typical silent bug of the field.**

---

# 4. Derivatives and Gradient

## 4.1. The Derivative, Rate of Change

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

The derivative answers: *if I move $x$ by a tiny amount, how much does $f(x)$ move, and in which direction?* This is exactly the question posed by training a network, replacing $x$ with "this weight" and $f$ with "the error."

The few derivatives to know:

| $f(x)$ | $f'(x)$ |
| --- | --- |
| $x^n$ | $n x^{n-1}$ |
| $e^x$ | $e^x$ |
| $\ln x$ | $1/x$ |
| $\sigma(x) = \dfrac{1}{1+e^{-x}}$ | $\sigma(x)\,(1 - \sigma(x))$ |
| $\mathrm{ReLU}(x) = \max(0, x)$ | $0$ if $x<0$, $1$ if $x>0$ |

The sigmoid has a remarkable property: its derivative can be expressed in terms of itself, avoiding recalculation. Its maximum value is $0.25$—and this is precisely the cause of the **vanishing gradient** in deep networks: multiplying twenty factors less than a quarter cancels the signal. ReLU, whose derivative is 1 for positive values, was adopted for this reason alone.

## 4.2. Partial Derivatives and Gradient

For a function of multiple variables, we differentiate with respect to one variable while holding the others constant.

$$f(x, y) = x^2 + 3xy \qquad
\frac{\partial f}{\partial x} = 2x + 3y \qquad
\frac{\partial f}{\partial y} = 3x$$

The **gradient** gathers all partial derivatives into a vector:

$$\nabla f = \left( \frac{\partial f}{\partial x},\ \frac{\partial f}{\partial y} \right)$$

Its fundamental property: **the gradient points in the direction of steepest ascent**. To minimize a function, we move in the opposite direction—this is the essence of gradient descent:

$$w \leftarrow w - \eta \, \nabla_w L$$

where $\eta$ is the learning rate.

```mermaid
flowchart LR
    A["poids w"] --> B["passe avant<br/>calcul de la perte L"]
    B --> C["passe arrière<br/>calcul de ∇L"]
    C --> D["w ← w − η∇L"]
    D --> A
```

## 4.3. The Chain Rule

This is **the** rule of the domain. For a composition $f(g(x))$:

$$\frac{d}{dx} f(g(x)) = f'(g(x)) \cdot g'(x)$$

A neural network is nothing more than a deep composition:

$$L = \ell\big(f_n(\dots f_2(f_1(x)) \dots)\big)$$

The derivative of the loss with respect to a weight in the first layer is therefore a **product** of derivatives, computed from output to input. This is backpropagation: the chain rule applied methodically, reusing intermediate results rather than recalculating them—exactly the principle of dynamic programming.

A minimal example to work through by hand:

$$L = (wx - y)^2 \qquad
\frac{\partial L}{\partial w} = 2(wx - y) \cdot x$$

```python
def perte(w, x, y):
    return (w * x - y) ** 2

def gradient(w, x, y):
    return 2 * (w * x - y) * x

w, x, y, eta = 0.0, 2.0, 6.0, 0.05
for _ in range(20):
    w -= eta * gradient(w, x, y)
print(round(w, 4), round(perte(w, x, y), 6))    # 2.9999 0.0
```

The exact solution is $w = y/x = 3$. Twenty iterations approach it to $10^{-4}$—and working through this loop by hand once is better than ten diagrams.

## 4.4. The Jacobian

When the function maps from $\mathbb{R}^n$ to $\mathbb{R}^m$, the partial derivatives form an $m \times n$ matrix, the **Jacobian**:

$$J_{ij} = \frac{\partial f_i}{\partial x_j}$$

The chain rule becomes a product of Jacobians. This is why backpropagation is a sequence of matrix multiplications: the structure of the derivative calculation is the same as the direct calculation, traversed backward and transposed.

In practice, no framework constructs these matrices—they would be enormous. Instead, they directly compute the **product of a vector with the Jacobian**, yielding the same result without ever explicitly forming it.

---

# 5. What This Looks Like in PyTorch

## 5.1. The Mapping

| Mathematical Notion | In PyTorch |
| --- | --- |
| n-dimensional array | `torch.Tensor` |
| matrix multiplication | `A @ B`, `torch.matmul` |
| transposition | `A.T`, `A.transpose(0, 1)` |
| gradient $\nabla_w L$ | `w.grad`, after `L.backward()` |
| chain rule | the **Autograd** engine |
| gradient descent | `optimizer.step()` |

## 5.2. The Same Example, Automatically Differentiated

```python
import torch

w = torch.tensor([0.0], requires_grad=True)
x = torch.tensor([2.0])
y = torch.tensor([6.0])

for _ in range(20):
    perte = (w * x - y) ** 2
    perte.backward()                 # calcule ∂L/∂w et l'ajoute dans w.grad
    with torch.no_grad():
        w -= 0.05 * w.grad
    w.grad.zero_()                   # sans cela, les gradients s'accumulent

print(w.item())                      # ≈ 3.0
```

This program does exactly what the loop in section 4.3 did—except the derivative is no longer written by hand. `requires_grad=True` tells PyTorch to record the operations performed on `w`; `backward()` traverses this graph, applying the chain rule.

Three points this small example already contains, and which are the three most common mistakes beginners make:

- **`w.grad.zero_()` is essential.** PyTorch *accumulates* gradients. Forgetting it causes learning to diverge without an error message.
- **`with torch.no_grad()`** prevents the weight update itself from being recorded in the graph.
- **`.item()`** extracts a Python value. Keeping the tensor for statistics retains the entire graph in memory, eventually causing the program to run out of video memory.

## 5.3. The Right Way to Debug

> **When facing a deep learning error, the first thing to print is a shape, not a value.**

```python
print(X.shape, W.shape)      # avant de chercher plus loin
```

`RuntimeError: mat1 and mat2 shapes cannot be multiplied (32x784 and 128x784)` is directly readable using the rule from section 2.1: a transpose is missing, or the layer dimensions were declared backward. No additional knowledge is required.

---

# 6. Exercises

**1. Shapes.** Without running, give the shape of the result, or explain why the operation fails:

```python
A = np.zeros((4, 5)); B = np.zeros((5, 3)); c = np.zeros(3); d = np.zeros(4)
A @ B          #  ?
A @ B + c      #  ?
A @ B + d      #  ?
(A @ B).T @ A  #  ?
```

**2. Manual Derivatives.** Compute $\partial L/\partial w$ and $\partial L/\partial b$ for $L = (wx + b - y)^2$, then write a gradient descent loop without PyTorch. Verify that it converges to the exact solution.

**3. Chain Rule.** For $f(x) = \sigma(wx + b)$ with $\sigma$ the sigmoid, express $\partial f/\partial w$. Deduce why a large $|wx+b|$ slows down learning.

**4. Numerical Verification.** Compare the analytical gradient with the numerical gradient $\dfrac{f(w+h) - f(w-h)}{2h}$ for $h = 10^{-5}$. This is the test used to validate a manually written derivative—and it should accompany any exercise from question 2.

**5. Similarity.** Take three random embedding vectors, compute the cosine similarities pairwise, and verify that the measure is indeed between −1 and 1.

---

# 7. Going Further

This course intentionally stops at what is immediately useful. The next three concepts, in order of utility, are:

- **Singular value decomposition**, which underpins principal component analysis and model compression;
- **Eigenvalues**, which explain the stability of training and the conditioning of a problem;
- **Convexity and the Hessian matrix**, which distinguish a local minimum from a saddle point—the true challenge of optimization in high dimensions.

Natural follow-ups in the vault: [[Pytorch]], [[Les CNN et RNN]], [[Les transformers]].
