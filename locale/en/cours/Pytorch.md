---
schema_version: 1
uid: 01M02EX5C4CN3TV615AHB0CZBG
titre: PyTorch
aliases:
- Pytorch
- torch
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- intelligence-artificielle
- apprentissage-profond
- reseaux-de-neurones
- python
- pytorch
- tenseurs
resume: 'Complete PyTorch 2.x course: tensors, computing devices, autograd, nn.Module, loss functions, optimization, Dataset and DataLoader, training loops, validation, checkpoints, CNN, transfer learning, AMP, torch.compile, profiling, distributed training, and export.'
niveau: avance
prerequis:
- '[[Python]]'
- '[[Numpy]]'
- '[[notions d algèbre linéaire et de dérivation]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-06-07
date_modification: 2026-12-19
date_verification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C4HP6E6YFDJ49FK294
empreinte_source: 1b04cce9e0a50f5fe3fdfa8244b7ec61
---
# PyTorch — From Tensors to Deep Learning

> [!abstract] Objective
> Master PyTorch from tensors to production models: tensors and broadcasting, autograd, `torch.nn`, data pipelines, full training loops, validation and reproducibility, convolutional networks and transfer learning, performance (AMP, `torch.compile`), distributed training, export, and project architecture.

See also: [[Numpy]], [[Machine Learning]], [[Les CNN et RNN]], [[Les transformers]], [[notions d algèbre linéaire et de dérivation]].

**PyTorch** is a Python library for tensor computing and machine learning. It provides:

- a **tensor** system similar to NumPy;
- execution on CPU and hardware accelerators;
- automatic differentiation with **Autograd**;
- building blocks for constructing networks with `torch.nn`;
- optimization tools from `torch.optim`;
- abstractions for loading data with `Dataset` and `DataLoader`;
- modern tools for acceleration, compilation, profiling, and distributed training.

> [!info] Reference Version
> This course is verified for **PyTorch 2.13.0**, released in July 2026, with Python 3.10 or newer. The fundamental principles remain valid for other 2.x versions, but some APIs related to accelerators, `torch.compile`, AMP, or export may evolve rapidly.

PyTorch is particularly used in:

- computer vision;
- natural language processing;
- generative models;
- time series;
- audio;
- reinforcement learning;
- scientific research;
- prototyping and deploying deep learning models.

This course assumes a solid understanding of [[Python]] and [[Numpy]]. Specialized architectures are covered elsewhere, particularly in [[Les CNN et RNN]], [[Les transformers]], [[LLM]], and [[RAG]]. Here, the main objective is to master **the PyTorch framework itself**.

---

# Table of Contents

1. [[#Chapter 1 — Installation, Environment, and First Tensors]]
2. [[#Chapter 2 — Tensors, Dimensions, Memory, and Broadcasting]]
3. [[#Chapter 3 — Computing Devices: CPU, CUDA, MPS, and Accelerators]]
4. [[#Chapter 4 — Autograd and dynamic computation graph]]
5. [[#Chapter 5 — Linear regression "from scratch"]]
6. [[#Chapter 6 — Building a Model with torch.nn]]
7. [[#Chapter 7 — Loss Functions and Optimization]]
8. [[#Chapter 8 — Dataset, DataLoader, and Data Pipeline]]
9. [[#Chapter 9 — The Full Training Loop]]
10. [[#Chapter 10 — Validation, Metrics, Regularization, and Reproducibility]]
11. [[#Chapter 11 — Saving, checkpoints, and resuming training]]
12. [[#Chapter 12 — Convolutional networks and transfer learning]]
13. [[#Chapter 13 — Performance: AMP, Memory, DataLoader, and torch.compile]]
14. [[#Chapter 14 — Debugging, Inspection, and Profiling]]
15. [[#Chapter 15 — Multi-GPU and Distributed Training]]
16. [[#Chapter 16 — Inference, Export, and Production]]
17. [[#Chapter 17 — Clean PyTorch Project Architecture]]
18. [[#Chapter 18 — Common Pitfalls and Checklist]]
19. [[#Proposed Practical Exercises]]
20. [[#References]]

---

# Chapter 1 — Installation, Environment, and First Tensors

## 1.1. Installation

Installation depends on the system and especially on the available accelerator. The safest method is to use the installation selector provided on the official PyTorch website to obtain the command tailored for CPU, CUDA, ROCm, or another platform.

For a simple environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install torch torchvision torchaudio
```

In Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch torchvision torchaudio
```

Then verify the installation:

```python
import torch

print(torch.__version__)
print(torch.__config__.show())
```

> [!warning]
> Do not choose a CUDA version "at random" based on the number displayed by `nvidia-smi`. PyTorch wheels typically include their own CUDA runtime libraries for most use cases. Follow the compatibility matrix provided by PyTorch.

## 1.2. From NumPy to PyTorch

NumPy works with `ndarray`. PyTorch works with `Tensor`.

```python
import numpy as np
import torch

array = np.array([1.0, 2.0, 3.0], dtype=np.float32)
tensor = torch.tensor([1.0, 2.0, 3.0])

print(type(array))
print(type(tensor))
```

The two structures have very similar syntax:

```python
x = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

print(x.shape)
print(x.dtype)
print(x.ndim)
print(x.sum())
print(x.mean())
print(x.T)
```

The main difference is that PyTorch knows how to:

- move data to accelerators;
- automatically build a computation graph;
- compute gradients;
- represent model parameters;
- integrate these calculations directly into a training loop.

## 1.3. Creating Tensors

```python
import torch

# À partir de données Python
x = torch.tensor([1, 2, 3])

# Zéros et uns
zeros = torch.zeros((2, 3))
ones = torch.ones((2, 3))

# Valeurs non initialisées
empty = torch.empty((2, 3))

# Suite d'entiers
sequence = torch.arange(0, 10, 2)

# Valeurs régulièrement espacées
lin = torch.linspace(0, 1, 5)

# Distribution uniforme
uniform = torch.rand((2, 3))

# Distribution normale
normal = torch.randn((2, 3))

# Même forme qu'un autre tenseur
same_shape = torch.zeros_like(normal)
```

## 1.4. The `dtype`

The most common types are:

| Type | Common Usage |
|---|---|
| `torch.float32` | standard numerical computation and training |
| `torch.float64` | scientific computation requiring higher precision |
| `torch.float16` | accelerated computation, especially on GPU |
| `torch.bfloat16` | reduced precision with better dynamic range |
| `torch.int64` | indices and classification labels |
| `torch.int32` | integers |
| `torch.bool` | boolean masks |

```python
x = torch.tensor([1, 2, 3], dtype=torch.float32)
print(x.dtype)

x64 = x.to(torch.float64)
print(x64.dtype)
```

In a neural network, inputs and parameters typically need to use compatible types.

## 1.5. NumPy ↔ PyTorch Conversion

```python
import numpy as np
import torch

array = np.array([1.0, 2.0, 3.0], dtype=np.float32)
tensor = torch.from_numpy(array)

print(tensor)
```

On CPU, `torch.from_numpy()` usually shares memory with the NumPy array:

```python
array[0] = 99
print(tensor)
```

In the other direction:

```python
cpu_tensor = torch.tensor([1.0, 2.0, 3.0])
array = cpu_tensor.numpy()
```

If the tensor is attached to a gradient graph or placed on an accelerator, detach it and move it back to CPU:

```python
array = tensor.detach().cpu().numpy()
```

---

# Chapter 2 — Tensors, Dimensions, Memory, and Broadcasting

Most errors encountered in PyTorch are not "artificial intelligence" errors, but errors related to:

- shape;
- type;
- device;
- dimension alignment;
- memory management.

## 2.1. Understanding `shape`

A tensor of shape:

```txt
(batch, features)
```

can represent a batch of tabular observations.

In computer vision, we often encounter:

```txt
(N, C, H, W)
```

where:

- `N` = batch size;
- `C` = number of channels;
- `H` = height;
- `W` = width.

Example:

```python
images = torch.randn(32, 3, 224, 224)
print(images.shape)
```

This represents 32 RGB images of 224 × 224 pixels.

## 2.2. Indexing and Slicing

```python
x = torch.arange(12).reshape(3, 4)

print(x)
print(x[0])
print(x[:, 1])
print(x[1:, 2:])
```

The rules are very similar to NumPy.

## 2.3. `reshape`, `view`, `flatten`

```python
x = torch.arange(24).reshape(2, 3, 4)

flat = x.flatten()
y = x.reshape(6, 4)
```

`view()` is stricter: it requires memory layout compatible with the new view.

```python
x = torch.arange(12).reshape(3, 4)
y = x.view(2, 6)
```

`reshape()` can return a view when possible, or perform a copy if necessary.

> [!tip]
> In application code, `reshape()` is often more robust. Use `view()` when you understand and want to explicitly control contiguity constraints.

## 2.4. `unsqueeze` and `squeeze`

Add a dimension:

```python
x = torch.tensor([1.0, 2.0, 3.0])
print(x.shape)

x_batch = x.unsqueeze(0)
print(x_batch.shape)
```

Result:

```txt
torch.Size([3])
torch.Size([1, 3])
```

Remove dimensions of size 1:

```python
x = torch.randn(1, 3, 1, 5)
y = x.squeeze()
print(y.shape)
```

To avoid removing an unexpected dimension, specify the axis:

```python
y = x.squeeze(0)
```

## 2.5. Permuting Axes

```python
x = torch.randn(32, 3, 224, 224)
nhwc = x.permute(0, 2, 3, 1)

print(nhwc.shape)
```

A permutation changes the **strides** and does not necessarily immediately rearrange data in memory.

## 2.6. Strides and Contiguity

Strides describe how to traverse memory storage:

```python
x = torch.arange(12).reshape(3, 4)
print(x.stride())

xt = x.T
print(xt.stride())
print(xt.is_contiguous())
```

If an operation requires a contiguous block:

```python
xt_contiguous = xt.contiguous()
```

## 2.7. Broadcasting

Broadcasting allows combining tensors of different shapes when their dimensions are compatible.

```python
matrix = torch.tensor([
    [1.0, 2.0, 3.0],
    [4.0, 5.0, 6.0],
])

bias = torch.tensor([10.0, 20.0, 30.0])

print(matrix + bias)
```

PyTorch aligns dimensions from the right.

Dimensions are compatible when:

- they are identical;
- or one of them is 1;
- or a dimension is missing and can be considered equal to 1.

Classic example of a bias in a dense layer:

$$
Y = XW + b
$$

The vector `b` is broadcast across all examples in the batch.

## 2.8. Reductions and Axis Notion

```python
x = torch.tensor([
    [1.0, 2.0, 3.0],
    [4.0, 5.0, 6.0],
])

print(x.sum())
print(x.sum(dim=0))
print(x.sum(dim=1))
print(x.mean(dim=0))
```

The `keepdim=True` parameter allows keeping the reduced axes:

```python
mean = x.mean(dim=1, keepdim=True)
print(mean.shape)
```

This often simplifies subsequent broadcasting operations.

## 2.9. Matrix Operations

```python
A = torch.randn(3, 4)
B = torch.randn(4, 5)

C = A @ B
# équivalent à torch.matmul(A, B)
```

Dot product:

```python
u = torch.tensor([1.0, 2.0, 3.0])
v = torch.tensor([4.0, 5.0, 6.0])

print(torch.dot(u, v))
```

---

# Chapter 3 — Computing Devices: CPU, CUDA, MPS, and Accelerators

## 3.1. Why Move Computations?

Neural networks heavily rely on parallelizable matrix operations. GPUs and other accelerators are designed to execute a large number of these operations simultaneously.

PyTorch can operate with multiple backend families, including:

- CPU;
- CUDA for NVIDIA GPUs;
- MPS on certain Apple machines;
- XPU on certain Intel platforms;
- other accelerators supported by the PyTorch ecosystem.

## 3.2. Modern API `torch.accelerator`

PyTorch 2.x provides a common abstraction to query the current accelerator:

```python
import torch

if torch.accelerator.is_available():
    device = torch.accelerator.current_accelerator()
else:
    device = torch.device("cpu")

print(device)
```

For code intended solely for CUDA, you'll still often encounter:

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

On Apple Silicon:

```python
if torch.backends.mps.is_available():
    device = torch.device("mps")
else:
    device = torch.device("cpu")
```

## 3.3. Moving tensors and models

```python
x = torch.randn(1000, 1000)
x = x.to(device)
```

A model is moved in the same way:

```python
model = model.to(device)
```

> [!warning] Same device
> Model parameters and tensors used in the same operation should normally reside on the same device.

Common mistake:

```txt
Expected all tensors to be on the same device
```

The proper practice is therefore:

```python
for inputs, targets in dataloader:
    inputs = inputs.to(device)
    targets = targets.to(device)
    outputs = model(inputs)
```

## 3.4. Avoid unnecessary data movement

Each CPU ↔ accelerator transfer incurs a cost.

Bad pattern:

```python
for layer in layers:
    x = x.cpu()
    x = x.to(device)
    x = layer(x)
```

Better pattern:

```python
x = x.to(device)
model = model.to(device)
output = model(x)
```

Data remains on the accelerator during the computational phase.

---

# Chapter 4 — Autograd and dynamic computation graph

Autograd is PyTorch's automatic differentiation engine.

## 4.1. Why compute gradients?

Training aims to modify a model's parameters to reduce a loss function.

For a parameter $w$ and a loss $L$:

$$
\frac{\partial L}{\partial w}
$$

indicates how a small change in $w$ affects the loss.

Gradient descent then updates the parameter in the direction opposite to the gradient:

$$
w \leftarrow w - \eta \frac{\partial L}{\partial w}
$$

with $\eta$ the learning rate.

## 4.2. `requires_grad`

```python
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x ** 2 + 3 * x + 1

print(y)
print(y.grad_fn)
```

PyTorch records the operations necessary to differentiate `y` with respect to `x`.

## 4.3. `backward()`

```python
y.backward()
print(x.grad)
```

For:

$$
y = x^2 + 3x + 1
$$

the derivative equals:

$$
\frac{dy}{dx} = 2x + 3
$$

At $x = 2$:

$$
2 \times 2 + 3 = 7
$$

## 4.4. Dynamic graph

The graph is built **during the execution of Python code**.

```python
x = torch.tensor(2.0, requires_grad=True)

if x.item() > 0:
    y = x ** 2
else:
    y = x ** 3

y.backward()
```

This property makes PyTorch very natural to debug: the `forward` can contain regular Python, even if certain forms of Python control can later limit compilation or export.

## 4.5. Gradient accumulation

A fundamental point: **gradients accumulate**.

```python
x = torch.tensor(2.0, requires_grad=True)

for _ in range(3):
    y = x ** 2
    y.backward()
    print(x.grad)
```

We obtain successive accumulated gradients.

In a training loop, it's generally necessary to reset gradients to zero:

```python
optimizer.zero_grad(set_to_none=True)
```

then perform the current batch's `backward()`.

> [!info]
> Accumulation is not a design flaw. It's useful, for example, for **gradient accumulation**, when multiple mini-batches contribute to a single update.

## 4.6. `detach`, `no_grad`, and `inference_mode`

### `detach()`

```python
x_without_history = x.detach()
```

The new tensor shares the underlying data but is detached from the current Autograd graph.

### `torch.no_grad()`

```python
with torch.no_grad():
    predictions = model(inputs)
```

This disables operation recording for Autograd within the block.

### `torch.inference_mode()`

For a pure inference phase:

```python
model.eval()

with torch.inference_mode():
    predictions = model(inputs)
```

`inference_mode()` can provide more optimizations than `no_grad()`, but also imposes more restrictions. For standard model evaluation/inference, it's often the best choice.

## 4.7. Python values and statistics

Avoid accumulating a graph-linked tensor in a statistics list:

```python
losses.append(loss)
```

This can keep the entire graph in memory.

Prefer:

```python
losses.append(loss.item())
```

or, for a tensor:

```python
saved_tensor = tensor.detach().cpu()
```

---

# Chapter 5 — Linear regression "from scratch"

Before `nn.Module`, let's build a model using only tensors and Autograd.

## 5.1. Generate data

We want to learn:

$$
y = 3x + 2 + \epsilon
$$

```python
import torch

torch.manual_seed(42)

X = torch.linspace(-2, 2, 200).unsqueeze(1)
noise = 0.2 * torch.randn_like(X)
y = 3 * X + 2 + noise
```

## 5.2. Initialize Parameters

```python
W = torch.randn(1, 1, requires_grad=True)
b = torch.zeros(1, requires_grad=True)
```

## 5.3. Forward

```python
def predict(x):
    return x @ W + b
```

## 5.4. Loss Function

Mean squared error:

$$
MSE = \frac{1}{N}\sum_i(\hat y_i-y_i)^2
$$

```python
def mse(predictions, targets):
    return ((predictions - targets) ** 2).mean()
```

## 5.5. Manual Gradient Descent

```python
learning_rate = 0.05

for epoch in range(500):
    predictions = predict(X)
    loss = mse(predictions, y)

    loss.backward()

    with torch.no_grad():
        W -= learning_rate * W.grad
        b -= learning_rate * b.grad

        W.grad = None
        b.grad = None

    if epoch % 100 == 0:
        print(epoch, loss.item())

print("W =", W.item())
print("b =", b.item())
```

This small example already contains the general mechanics of training:

```mermaid
flowchart LR
    A[Entrées] --> B[Forward]
    B --> C[Prédictions]
    C --> D[Loss]
    D --> E[Backward]
    E --> F[Gradients]
    F --> G[Mise à jour]
    G --> B
```

PyTorch does not automate "learning" in a magical sense: it mainly automates differential calculus and provides the abstractions needed to organize parameters and updates.

---

# Chapter 6 — Building a Model with `torch.nn`

## 6.1. The `nn.Module` Class

All common PyTorch models inherit from `torch.nn.Module`.

```python
import torch
from torch import nn

class LinearRegression(nn.Module):
    def __init__(self):
        super().__init__()
        self.linear = nn.Linear(1, 1)

    def forward(self, x):
        return self.linear(x)
```

Instantiation:

```python
model = LinearRegression()
print(model)
```

## 6.2. Why Declare Layers in `__init__`?

When a submodule is assigned to an attribute:

```python
self.linear = nn.Linear(10, 5)
```

PyTorch automatically registers it in the model.

Parameters become accessible with:

```python
for name, parameter in model.named_parameters():
    print(name, parameter.shape)
```

This is essential for:

- optimizers;
- checkpoints;
- moving to GPU;
- switching between training and evaluation modes;
- model distribution.

## 6.3. `forward()` and Model Calling

We define:

```python
def forward(self, x):
    ...
```

but call:

```python
output = model(x)
```

and not:

```python
output = model.forward(x)
```

The call `model(x)` goes through the mechanics of `nn.Module` and allows PyTorch to correctly manage hooks and other internal features.

## 6.4. Multilayer Network

```python
class MLP(nn.Module):
    def __init__(self, input_dim, hidden_dim, num_classes):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, num_classes),
        )

    def forward(self, x):
        return self.network(x)
```

## 6.5. Logits and Output Activations

For multiclass classification:

```python
logits = model(x)
```

The model typically returns **logits**, meaning unnormalized scores.

It is generally unnecessary to add `Softmax` in the model if the loss function is:

```python
nn.CrossEntropyLoss()
```

To obtain probabilities during inference:

```python
probabilities = torch.softmax(logits, dim=1)
```

## 6.6. Binary Classification

For binary classification, a robust strategy is:

```python
class BinaryClassifier(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.linear = nn.Linear(input_dim, 1)

    def forward(self, x):
        return self.linear(x).squeeze(1)
```

Then:

```python
criterion = nn.BCEWithLogitsLoss()
```

`BCEWithLogitsLoss` combines sigmoid and binary cross-entropy in a numerically more stable way than `Sigmoid` followed by `BCELoss`.

For inference:

```python
probabilities = torch.sigmoid(logits)
predictions = probabilities >= 0.5
```

## 6.7. Custom Modules and Parameters

You can directly create a trainable parameter:

```python
class Scale(nn.Module):
    def __init__(self):
        super().__init__()
        self.scale = nn.Parameter(torch.tensor(1.0))

    def forward(self, x):
        return x * self.scale
```

`nn.Parameter` objects are automatically registered as model parameters.

## 6.8. Buffers

A buffer is a tensor that is part of the model state but not an optimized parameter:

```python
class Normalize(nn.Module):
    def __init__(self, mean):
        super().__init__()
        self.register_buffer("mean", torch.tensor(mean))

    def forward(self, x):
        return x - self.mean
```

The buffer:

- follows the model with `.to(device)`;
- appears in `state_dict()`;
- is not passed to the optimizer as a trainable weight.

---

# Chapter 7 — Loss Functions and Optimization

## 7.1. Choosing the Right Loss

### Regression

```python
criterion = nn.MSELoss()
```

or:

```python
criterion = nn.L1Loss()
```

### Binary Classification

```python
criterion = nn.BCEWithLogitsLoss()
```

Expected inputs: logits and compatible floating-point targets.

### Multiclass Classification

```python
criterion = nn.CrossEntropyLoss()
```

Example:

```python
logits = torch.randn(32, 10)
targets = torch.randint(0, 10, (32,))

loss = criterion(logits, targets)
```

Labels are class indices `torch.int64` here.

> [!warning]
> `CrossEntropyLoss` expects logits. Adding `Softmax` before this loss is generally an error.

## 7.2. Optimizers

### SGD

```python
optimizer = torch.optim.SGD(
    model.parameters(),
    lr=0.01,
    momentum=0.9,
)
```

### Adam

```python
optimizer = torch.optim.Adam(
    model.parameters(),
    lr=1e-3,
)
```

### AdamW

```python
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=3e-4,
    weight_decay=1e-2,
)
```

AdamW conceptually separates weight decay from adaptive update and is very common in modern architectures.

## 7.3. Training Iteration Cycle

The canonical sequence is:

```python
optimizer.zero_grad(set_to_none=True)

outputs = model(inputs)
loss = criterion(outputs, targets)

loss.backward()
optimizer.step()
```

You can remember:

1. clear gradients;
2. perform forward pass;
3. compute loss;
4. compute gradients;
5. update weights.

## 7.4. Learning Rate Schedulers

The learning rate can change during training.

Example:

```python
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)

scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(
    optimizer,
    T_max=100,
)
```

Then, depending on the scheduler's semantics:

```python
scheduler.step()
```

Some schedulers are called per epoch, others based on a metric or at every step. Check their documentation instead of applying a universal rule.

## 7.5. Gradient Clipping

To limit very large gradients:

```python
loss.backward()

torch.nn.utils.clip_grad_norm_(
    model.parameters(),
    max_norm=1.0,
)

optimizer.step()
```

Clipping is particularly useful in certain sequential architectures or during unstable training.

# Chapter 8 — `Dataset`, `DataLoader`, and Data Pipeline

PyTorch deliberately separates:

- the logic that knows **how to obtain a sample**;
- the logic that knows **how to form and provide batches**.

## 8.1. `Dataset`

A map-style dataset typically implements:

- `__len__()`;
- `__getitem__()`.

```python
from torch.utils.data import Dataset

class RegressionDataset(Dataset):
    def __init__(self, X, y):
        self.X = X
        self.y = y

    def __len__(self):
        return len(self.X)

    def __getitem__(self, index):
        return self.X[index], self.y[index]
```

## 8.2. `TensorDataset`

When data is already in tensor form:

```python
from torch.utils.data import TensorDataset

train_dataset = TensorDataset(X_train, y_train)
```

## 8.3. `DataLoader`

```python
from torch.utils.data import DataLoader

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True,
)
```

The `DataLoader` handles, among other things:

- batching;
- shuffling;
- sampling;
- multiple workers;
- the `collate_fn` function;
- various transfer and prefetching optimizations.

## 8.4. Train, Validation, and Test

A common organization is:

- **train**: learns the parameters;
- **validation**: allows comparing variants and monitoring overfitting;
- **test**: final estimation, kept as separate as possible from development decisions.

```python
from torch.utils.data import random_split

train_dataset, val_dataset = random_split(
    full_dataset,
    [0.8, 0.2],
    generator=torch.Generator().manual_seed(42),
)
```

In a real project, the split depends on the problem. For time series, for example, a random split might cause information leakage.

## 8.5. `num_workers`

```python
train_loader = DataLoader(
    train_dataset,
    batch_size=128,
    shuffle=True,
    num_workers=4,
)
```

Increasing `num_workers` can speed up data preparation, but:

- consumes more RAM;
- may worsen I/O contention;
- is not necessarily faster;
- sometimes requires specific precautions under Windows/macOS.

The optimal value must be **measured**.

## 8.6. `pin_memory` and Asynchronous Transfers

With CUDA, you can test:

```python
train_loader = DataLoader(
    train_dataset,
    batch_size=128,
    shuffle=True,
    num_workers=4,
    pin_memory=True,
)
```

Then:

```python
inputs = inputs.to(device, non_blocking=True)
targets = targets.to(device, non_blocking=True)
```

This can help better overlap transfers and computations, but the gain depends on the hardware and pipeline.

## 8.7. `collate_fn`

When samples have different sizes or a batch requires special logic:

```python
def collate_batch(samples):
    features = [sample[0] for sample in samples]
    targets = [sample[1] for sample in samples]
    return features, torch.tensor(targets)

loader = DataLoader(dataset, collate_fn=collate_batch)
```

This is common in NLP, audio, or object detection.

## 8.8. Image Transformations with TorchVision

For new projects, `torchvision.transforms.v2` is the recommended API by TorchVision.

```python
from torchvision.transforms import v2

transform = v2.Compose([
    v2.ToImage(),
    v2.Resize((224, 224)),
    v2.RandomHorizontalFlip(p=0.5),
    v2.ToDtype(torch.float32, scale=True),
    v2.Normalize(
        mean=[0.485, 0.456, 0.406],
        std=[0.229, 0.224, 0.225],
    ),
])
```

Augmentations are applied only when they make sense. Never add transformations "just because it's deep learning" without verifying they preserve the meaning of the data.

---

# Chapter 9 — The Full Training Loop

## 9.1. Training Function for an Epoch

```python
def train_one_epoch(model, dataloader, criterion, optimizer, device):
    model.train()

    total_loss = 0.0
    total_samples = 0

    for inputs, targets in dataloader:
        inputs = inputs.to(device)
        targets = targets.to(device)

        optimizer.zero_grad(set_to_none=True)

        outputs = model(inputs)
        loss = criterion(outputs, targets)

        loss.backward()
        optimizer.step()

        batch_size = inputs.shape[0]
        total_loss += loss.item() * batch_size
        total_samples += batch_size

    return total_loss / total_samples
```

## 9.2. Validation Function

```python
def evaluate(model, dataloader, criterion, device):
    model.eval()

    total_loss = 0.0
    total_samples = 0

    with torch.inference_mode():
        for inputs, targets in dataloader:
            inputs = inputs.to(device)
            targets = targets.to(device)

            outputs = model(inputs)
            loss = criterion(outputs, targets)

            batch_size = inputs.shape[0]
            total_loss += loss.item() * batch_size
            total_samples += batch_size

    return total_loss / total_samples
```

## 9.3. `model.train()` and `model.eval()`

These methods do not mean "PyTorch is now training the model."

They change the behavior of certain modules, particularly:

- `Dropout`;
- `BatchNorm`.

Therefore, they must be used explicitly:

```python
model.train()
```

during training, and:

```python
model.eval()
```

during validation/inference.

> [!warning]
> `model.eval()` does not disable Autograd. For inference, combine it with `torch.inference_mode()` or, if necessary, `torch.no_grad()`.

## 9.4. Multi-Epoch Loop

```python
num_epochs = 20

for epoch in range(num_epochs):
    train_loss = train_one_epoch(
        model,
        train_loader,
        criterion,
        optimizer,
        device,
    )

    val_loss = evaluate(
        model,
        val_loader,
        criterion,
        device,
    )

    print(
        f"Epoch {epoch + 1:02d} | "
        f"train={train_loss:.4f} | "
        f"val={val_loss:.4f}"
    )
```

## 9.5. Do Not Naively Average Batch Averages

If the last batch is smaller:

```python
mean_of_batch_means = sum(batch_losses) / len(batch_losses)
```

can slightly bias the overall average.

The method used earlier weights the loss by the number of samples:

```python
total_loss += loss.item() * batch_size
```

then:

```python
epoch_loss = total_loss / total_samples
```

## 9.6. Classification: Simple Accuracy Calculation

```python
def evaluate_accuracy(model, dataloader, device):
    model.eval()

    correct = 0
    total = 0

    with torch.inference_mode():
        for inputs, targets in dataloader:
            inputs = inputs.to(device)
            targets = targets.to(device)

            logits = model(inputs)
            predictions = logits.argmax(dim=1)

            correct += (predictions == targets).sum().item()
            total += targets.numel()

    return correct / total
```

However, accuracy is not an appropriate metric for all datasets, especially when classes are highly imbalanced.

---

# Chapter 10 — Validation, Metrics, Regularization, and Reproducibility

## 10.1. Overfitting and Underfitting

### Underfitting

The model fails even on training data.

Possible causes:

- model too simple;
- insufficient optimization;
- inappropriate learning rate;
- insufficient features;
- error in the pipeline.

### Overfitting

Training loss continues to decrease while validation performance stagnates or degrades.

Possible causes:

- too flexible model;
- too few data;
- too many epochs;
- data leakage;
- insufficient regularization.

## 10.2. Regularization

### Weight decay

```python
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=3e-4,
    weight_decay=1e-2,
)
```

### Dropout

```python
self.network = nn.Sequential(
    nn.Linear(100, 256),
    nn.ReLU(),
    nn.Dropout(p=0.3),
    nn.Linear(256, 10),
)
```

### Data augmentation

Particularly useful in computer vision, but must preserve the label.

### Early stopping

Training is stopped when the validation metric no longer improves after a certain patience.

## 10.3. Confusion matrix and metrics

Depending on the problem, we can measure:

- accuracy;
- precision;
- recall;
- F1;
- ROC-AUC;
- PR-AUC;
- MAE;
- RMSE;
- domain-specific metrics.

The choice of metric should depend on the cost of errors, not just on what is easy to compute.

## 10.4. Reproducibility

```python
import random
import numpy as np
import torch

seed = 42

random.seed(seed)
np.random.seed(seed)
torch.manual_seed(seed)
```

To request deterministic algorithms when PyTorch can guarantee them:

```python
torch.use_deterministic_algorithms(True)
```

> [!warning] Reproducible does not mean universally identical
> PyTorch does not guarantee bit-to-bit reproducibility across all versions, platforms, CPU/GPU architectures, or backends. Determinism can also reduce performance.

## 10.5. The data leakage trap

Examples:

- normalizing the entire dataset before splitting;
- selecting features using test labels;
- having the same patient, user, or document in train and test;
- using future data to predict the past;
- tuning hyperparameters on the final test set.

A very good metric can be a symptom of an incorrect pipeline.

---

# Chapter 11 — Saving, checkpoints, and resuming training

## 11.1. `state_dict`

The parameters and buffers recorded by a model are accessible with:

```python
state = model.state_dict()

for key, value in state.items():
    print(key, value.shape)
```

## 11.2. Saving only weights

```python
torch.save(model.state_dict(), "model_weights.pth")
```

Loading:

```python
model = MyModel(...)
state_dict = torch.load(
    "model_weights.pth",
    map_location="cpu",
    weights_only=True,
)
model.load_state_dict(state_dict)
model.eval()
```

This approach is generally preferable to full Python serialization of the `model` object.

## 11.3. Why `weights_only=True`?

PyTorch files can be based on Python serialization mechanisms. Loading an untrusted file can therefore be dangerous depending on its content and the loading mode.

For a file that should only contain compatible weights/states, use when possible:

```python
torch.load(path, weights_only=True)
```

and never blindly load checkpoints from untrusted sources.

## 11.4. Full training checkpoint

To resume training, it is often necessary to keep:

- model weights;
- optimizer state;
- scheduler state;
- epoch;
- metrics;
- optionally AMP scaler and other states.

```python
checkpoint = {
    "epoch": epoch,
    "model_state_dict": model.state_dict(),
    "optimizer_state_dict": optimizer.state_dict(),
    "val_loss": val_loss,
}

torch.save(checkpoint, "checkpoint.pt")
```

Loading:

```python
checkpoint = torch.load(
    "checkpoint.pt",
    map_location=device,
    weights_only=True,
)

model.load_state_dict(checkpoint["model_state_dict"])
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])
start_epoch = checkpoint["epoch"] + 1
```

> [!note]
> Depending on the objects added to the dictionary, the `weights_only=True` mode may require adaptation. The security principle remains to limit serialized types and never consider an unknown checkpoint as a harmless data file.

## 11.5. Saving the best model

```python
best_val_loss = float("inf")

for epoch in range(num_epochs):
    train_loss = train_one_epoch(...)
    val_loss = evaluate(...)

    if val_loss < best_val_loss:
        best_val_loss = val_loss
        torch.save(model.state_dict(), "best_model.pth")
```

## 11.6. `map_location`

A model trained on GPU can be loaded on CPU:

```python
state_dict = torch.load(
    "model_weights.pth",
    map_location="cpu",
    weights_only=True,
)
```

This avoids depending on the device used for training.

---

# Chapter 12 — Convolutional networks and transfer learning

For the complete theory of CNNs, see [[Les CNN et RNN]]. Here, we focus on their PyTorch implementation.

## 12.1. `nn.Conv2d`

```python
conv = nn.Conv2d(
    in_channels=3,
    out_channels=32,
    kernel_size=3,
    padding=1,
)
```

Expected input:

```txt
(N, C, H, W)
```

## 12.2. Small CNN

```python
class SmallCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()

        self.features = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(32, 64, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
        )

        self.classifier = nn.Sequential(
            nn.AdaptiveAvgPool2d((1, 1)),
            nn.Flatten(),
            nn.Linear(64, num_classes),
        )

    def forward(self, x):
        x = self.features(x)
        return self.classifier(x)
```

Using `AdaptiveAvgPool2d` avoids hardcoding a specific spatial size before the dense layer.

## 12.3. Verify shapes

```python
model = SmallCNN(num_classes=10)
x = torch.randn(8, 3, 224, 224)
logits = model(x)

print(logits.shape)
```

Expected result:

```txt
torch.Size([8, 10])
```

## 12.4. Transfer learning with TorchVision

```python
from torchvision.models import resnet18, ResNet18_Weights

weights = ResNet18_Weights.DEFAULT
model = resnet18(weights=weights)
```

Pre-trained weights are usually associated with specific transformations:

```python
preprocess = weights.transforms()
```

To replace the classification head:

```python
num_features = model.fc.in_features
model.fc = nn.Linear(num_features, 5)
```

## 12.5. Freezing the backbone

```python
for parameter in model.parameters():
    parameter.requires_grad = False

model.fc = nn.Linear(num_features, 5)
```

Then the optimizer can be limited to trainable parameters:

```python
optimizer = torch.optim.AdamW(
    filter(lambda p: p.requires_grad, model.parameters()),
    lr=1e-3,
)
```

## 12.6. Progressive fine-tuning

After training the head, it is possible to unfreeze part of the backbone and use a lower learning rate.

Transfer learning is often more effective than training from scratch when the target dataset is limited.

---

# Chapter 13 — Performance: AMP, Memory, DataLoader, and `torch.compile`

The first rule of optimization is:

> **Measure before optimizing.**

A slow GPU might actually be waiting for the disk, CPU, network, or `DataLoader`.

## 13.1. Automatic Mixed Precision

AMP allows mixing multiple floating-point precisions to accelerate certain operations while maintaining necessary numerical stability.

On CUDA with `float16`, a common pattern is:

```python
scaler = torch.amp.GradScaler("cuda")

for inputs, targets in train_loader:
    inputs = inputs.to("cuda")
    targets = targets.to("cuda")

    optimizer.zero_grad(set_to_none=True)

    with torch.amp.autocast("cuda", dtype=torch.float16):
        outputs = model(inputs)
        loss = criterion(outputs, targets)

    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

> [!warning] Legacy API
> The forms `torch.cuda.amp.autocast(...)` and `torch.cuda.amp.GradScaler(...)` are deprecated in favor of `torch.amp.autocast("cuda", ...)` and `torch.amp.GradScaler("cuda", ...)`.

The optimal type depends on the hardware. On some accelerators, `bfloat16` is preferable to `float16`.

## 13.2. Why Gradient Scaling?

In `float16`, very small gradient values can become zero due to numerical underflow. `GradScaler` temporarily multiplies the loss to keep gradients representable, then properly handles the scaling during the step.

## 13.3. `torch.compile`

PyTorch 2.x can compile a model or function:

```python
model = torch.compile(model)
```

Then the training code remains similar:

```python
outputs = model(inputs)
```

Compilation can reduce Python overhead and merge/optimize certain operations.

However, it is not always beneficial:

- small workload;
- highly variable shapes;
- numerous graph breaks;
- backend or operations with poor compatibility;
- development phase where compilation time exceeds gains.

It is important to measure the **total time**, including compilation cost and warm-up.

## 13.4. Graph Breaks

Certain Python operations force the compiler to interrupt the optimizable graph.

A typical example is logic depending on a value extracted with `.item()` inside the forward pass.

Before rewriting all code, observe the behavior and logs from `torch.compile`.

## 13.5. Batch Size

A larger batch size can:

- increase GPU utilization;
- reduce overhead per sample;
- but consume more VRAM;
- alter the statistical properties of optimization.

Therefore, batch size is not just a performance tuning parameter.

## 13.6. Gradient Accumulation

To simulate a larger effective batch size:

```python
accumulation_steps = 4
optimizer.zero_grad(set_to_none=True)

for step, (inputs, targets) in enumerate(train_loader, start=1):
    inputs = inputs.to(device)
    targets = targets.to(device)

    outputs = model(inputs)
    loss = criterion(outputs, targets)
    loss = loss / accumulation_steps

    loss.backward()

    if step % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
```

In practice, it is also necessary to handle incomplete batches at the end properly.

## 13.7. Release References, Not "Call Empty Cache Everywhere"

PyTorch's memory cache may retain blocks to reuse them efficiently.

The first reflex when facing a memory leak should be to identify still-referenced tensors, for example:

- undetached `loss` lists;
- outputs retained between iterations;
- hooks never removed;
- unnecessary retained graphs.

Constantly calling a cache-clearing function is not a substitute for fixing references and can degrade performance.

---

# Chapter 14 — Debugging, Inspection, and Profiling

## 14.1. Inspect Parameters

```python
for name, parameter in model.named_parameters():
    print(
        name,
        parameter.shape,
        parameter.dtype,
        parameter.device,
        parameter.requires_grad,
    )
```

## 14.2. Count Parameters

```python
total_params = sum(p.numel() for p in model.parameters())
trainable_params = sum(
    p.numel()
    for p in model.parameters()
    if p.requires_grad
)

print("Total:", total_params)
print("Trainable:", trainable_params)
```

## 14.3. Debug Shapes

A simple but effective technique:

```python
def forward(self, x):
    print("input", x.shape)
    x = self.layer1(x)
    print("after layer1", x.shape)
    x = self.layer2(x)
    print("after layer2", x.shape)
    return x
```

Then remove these traces when they are no longer needed.

## 14.4. Autograd Anomaly Detection

To track certain NaNs or backward errors:

```python
with torch.autograd.detect_anomaly():
    outputs = model(inputs)
    loss = criterion(outputs, targets)
    loss.backward()
```

This option significantly slows down computation and should be used for debugging only, not continuously.

## 14.5. Check for NaNs and Infinities

```python
if not torch.isfinite(loss):
    raise RuntimeError(f"Loss invalide: {loss.item()}")
```

For gradients:

```python
for name, parameter in model.named_parameters():
    if parameter.grad is not None:
        if not torch.isfinite(parameter.grad).all():
            print("Gradient invalide:", name)
```

## 14.6. Hooks

A hook allows observing certain events of a module.

Simplified example:

```python
def forward_hook(module, inputs, output):
    print(module.__class__.__name__, output.shape)

handle = model.layer.register_forward_hook(forward_hook)

_ = model(x)

handle.remove()
```

Always keep and then remove the handle when the hook is no longer needed.

## 14.7. `torch.profiler`

PyTorch Profiler measures the time and memory consumed by operators.

```python
from torch.profiler import profile, ProfilerActivity

activities = [ProfilerActivity.CPU]

if torch.cuda.is_available():
    activities.append(ProfilerActivity.CUDA)

with profile(
    activities=activities,
    record_shapes=True,
    profile_memory=True,
) as prof:
    output = model(inputs)

print(
    prof.key_averages().table(
        sort_by="self_cpu_time_total",
        row_limit=10,
    )
)
```

The profiler itself has a cost. It is meant for diagnostics, not for naively measuring "normal" performance with all instrumentation enabled.

## 14.8. Standalone Benchmark

On GPU, operations are often asynchronous. A simple:

```python
start = time.perf_counter()
output = model(x)
end = time.perf_counter()
```

may therefore mostly measure the launch time.

For a precise benchmark on CUDA, synchronization is required or specialized benchmarking tools should be used.

---

# Chapter 15 — Multi-GPU and Distributed Training

## 15.1. Why Distribute?

Training can be distributed to:

- accelerate training;
- handle a model too large for a single device;
- use multiple machines;
- distribute data, parameters, or optimizer states.

## 15.2. DDP: `DistributedDataParallel`

For multi-GPU data-parallel training, `DistributedDataParallel` (DDP) is the standard approach.

The principle:

- one process per GPU;
- each process has a copy of the model;
- each process processes a subset of the batch;
- gradients are synchronized between processes.

Conceptual example:

```python
from torch.nn.parallel import DistributedDataParallel as DDP

model = MyModel().to(local_device)
model = DDP(model, device_ids=[local_rank])
```

The dataset is typically associated with a distributed sampler.

## 15.3. Launching with `torchrun`

Common pattern:

```bash
torchrun --nproc-per-node=4 train.py
```

The script must initialize the process group and retrieve its rank.

## 15.4. `DistributedSampler`

```python
from torch.utils.data import DataLoader
from torch.utils.data.distributed import DistributedSampler

sampler = DistributedSampler(train_dataset)

train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    sampler=sampler,
)
```

At each epoch:

```python
sampler.set_epoch(epoch)
```

This ensures proper shuffling order across epochs.

## 15.5. FSDP and Very Large Models

`FullyShardedDataParallel` targets larger models by distributing parameters, gradients, and/or associated states across multiple processes according to the configuration.

This is not an optimization to enable by default: the complexity of sharding, checkpointing, and communication must be justified by the model's needs.

## 15.6. Practical Rule

To progress:

1. make training correct on CPU;
2. make it correct on a single accelerator;
3. measure the pipeline;
4. only then distribute.

Debugging ML logic, GPU memory, and distributed networking simultaneously makes errors much harder to isolate.

---

# Chapter 16 — Inference, Export, and Production

## 16.1. Standard Inference

```python
model.eval()

with torch.inference_mode():
    logits = model(inputs)
```

For classification:

```python
predictions = logits.argmax(dim=1)
```

## 16.2. Identical Preprocessing

The model must receive data transformed with the same conventions as during training:

- channel order;
- resizing;
- normalization;
- tokenization;
- category mapping;
- dtype;
- physical units.

A correct model with incorrect preprocessing produces an incorrect system.

## 16.3. Inference Batching

Processing multiple samples simultaneously can improve throughput:

```python
with torch.inference_mode():
    outputs = model(batch)
```

But increasing the batch size can increase waiting latency. The optimal balance depends on the service.

## 16.4. `torch.export`

`torch.export` captures a tensor program in a more constrained Ahead-of-Time representation than dynamic Python execution.

Example:

```python
import torch
from torch import nn

class AddModel(nn.Module):
    def forward(self, x, y):
        return torch.sin(x) + torch.cos(y)

model = AddModel()
example_args = (
    torch.randn(10, 10),
    torch.randn(10, 10),
)

exported = torch.export.export(
    model,
    args=example_args,
)

print(exported)
```

Saving:

```python
torch.export.save(exported, "model.pt2")
```

Loading:

```python
exported = torch.export.load("model.pt2")
```

Export is not equivalent to "saving a Python model." It imposes stricter constraints to produce a graph usable by AOT tools.

## 16.5. `torch.compile` ≠ `torch.export`

| Function | Primary Purpose |
|---|---|
| `torch.compile` | optimize PyTorch program execution |
| `torch.export` | capture an AOT graph with explicit constraints |
| `torch.save(state_dict)` | persist parameters/states |

These tools address different needs.

## 16.6. Production is not limited to the model

A production system must also handle:

- model version;
- input schema;
- preprocessing/postprocessing;
- monitoring;
- data drift;
- resource limits;
- security;
- latency and throughput;
- rollback strategy;
- experiment traceability.

---

# Chapter 17 — Clean PyTorch Project Architecture

For projects larger than a notebook, separate responsibilities.

Example:

```txt
project/
├── pyproject.toml
├── README.md
├── src/
│   └── myproject/
│       ├── __init__.py
│       ├── data.py
│       ├── models.py
│       ├── train.py
│       ├── evaluate.py
│       ├── inference.py
│       └── config.py
├── tests/
│   ├── test_data.py
│   └── test_models.py
├── configs/
│   └── baseline.toml
└── artifacts/
    └── .gitkeep
```

## 17.1. `models.py`

Contains `nn.Module` classes, not the full CLI loop.

## 17.2. `data.py`

Contains:

- datasets;
- transformations;
- dataloader creation;
- data validation.

## 17.3. `train.py`

Contains orchestration:

- configuration;
- model creation;
- optimizer;
- training;
- validation;
- checkpoints.

## 17.4. Explicit Configuration

Avoid scattered hyperparameters:

```python
from dataclasses import dataclass

@dataclass
class TrainConfig:
    learning_rate: float = 3e-4
    batch_size: int = 64
    epochs: int = 20
    weight_decay: float = 1e-2
```

## 17.5. Test Contracts

Simple shape tests can be written:

```python
def test_model_output_shape():
    model = MLP(
        input_dim=20,
        hidden_dim=64,
        num_classes=5,
    )

    x = torch.randn(8, 20)
    output = model(x)

    assert output.shape == (8, 5)
```

Testing an ML project doesn't mean guaranteeing perfect model learning, but verifying at least:

- shapes;
- types;
- pipeline errors;
- serialization;
- invariants;
- controllable deterministic behavior.

## 17.6. Log Experiments

At minimum, keep:

- Git hash;
- PyTorch version;
- hyperparameters;
- seed;
- metrics;
- dataset name/version;
- checkpoint;
- hardware used.

A model without experimental provenance is hard to reproduce and compare.

---

# Chapter 18 — Common Pitfalls and Checklist

## 18.1. Forgetting `optimizer.zero_grad()`

Symptom: Unintentional gradient accumulation.

Fix:

```python
optimizer.zero_grad(set_to_none=True)
```

before each backward pass, unless controlled accumulation is desired.

## 18.2. Adding `Softmax` before `CrossEntropyLoss`

Wrong:

```python
probabilities = torch.softmax(model(x), dim=1)
loss = criterion(probabilities, targets)
```

Correct:

```python
logits = model(x)
loss = criterion(logits, targets)
```

## 18.3. Using `BCELoss` instead of `BCEWithLogitsLoss`

When the model outputs logits, prefer:

```python
nn.BCEWithLogitsLoss()
```

for better numerical stability.

## 18.4. Confusing `eval()` and gradient disabling

```python
model.eval()
```

does not disable Autograd.

Instead:

```python
model.eval()
with torch.inference_mode():
    ...
```

## 18.5. Using `.item()` too early

Wrong:

```python
loss_value = criterion(outputs, targets).item()
loss_value.backward()
```

A Python value has no Autograd graph.

Correct:

```python
loss = criterion(outputs, targets)
loss.backward()
print(loss.item())
```

## 18.6. Keeping graphs in memory

Wrong:

```python
history.append(loss)
```

Correct:

```python
history.append(loss.item())
```

## 18.7. Mixing CPU and GPU

Error:

```python
model = model.to("cuda")
inputs = torch.randn(32, 10)
outputs = model(inputs)
```

Fix:

```python
inputs = inputs.to("cuda")
outputs = model(inputs)
```

## 18.8. Incorrect label dtype

For `CrossEntropyLoss`, standard labels are integer class indices:

```python
targets = targets.long()
```

For `BCEWithLogitsLoss`, the target is typically float:

```python
targets = targets.float()
```

## 18.9. Modifying data in-place without understanding Autograd

In-place operations often end with `_`:

```python
x.add_(1)
```

They can reduce allocations but may conflict with values needed for backward.

Don't use them as blind micro-optimizations.

## 18.10. Using `retain_graph=True` to "fix" an error

If PyTorch indicates trying to do a second backward on a freed graph, adding:

```python
loss.backward(retain_graph=True)
```

may mask a logical error and unnecessarily keep memory.

`retain_graph=True` should only be used when multiple backward passes on the same graph are genuinely required.

## 18.11. Forgetting `eval()` mode after loading

After:

```python
model.load_state_dict(...)
```

do:

```python
model.eval()
```

before inference.

## 18.12. Saving the full model without reason

Prefer:

```python
torch.save(model.state_dict(), path)
```

over:

```python
torch.save(model, path)
```

since the full object is more coupled to Python code and serialization.

## 18.13. Checklist before running a long training

- [ ] Does the model intentionally overfit a very small batch?
- [ ] Are the input and output shapes correct?
- [ ] Do the labels have the correct dtype?
- [ ] Does the loss match the problem?
- [ ] Are the logits not transformed twice?
- [ ] Are train/validation/test sets truly separated?
- [ ] Is the validation preprocessing free of inappropriate random augmentation?
- [ ] Are gradients properly reset to zero?
- [ ] Are metrics calculated on the correct dataset?
- [ ] Do checkpoints allow resuming training?
- [ ] Are seeds and versions recorded?
- [ ] Is the GPU actually being fed data or waiting for it?
- [ ] Are NaNs detected quickly?

---

# Proposed Practical Exercises

## TP 1 — Tensors and Broadcasting

Objectives:

1. Create multiple tensors without NumPy;
2. Manipulate `reshape`, `unsqueeze`, `squeeze`, `permute`;
3. Calculate means by axis;
4. Standardize a matrix using broadcasting;
5. Explain shapes at each step.

## TP 2 — Linear Regression without `torch.nn`

Build a model:

$$
y = XW+b
$$

with:

- manual parameters;
- Autograd;
- MSE;
- gradient descent;
- visualization of convergence.

## TP 3 — Regression with `nn.Module`

Rebuild the previous TP using:

- `nn.Linear`;
- `nn.MSELoss`;
- `torch.optim.SGD`;
- `Dataset`;
- `DataLoader`.

Compare the amount of code and explain what PyTorch abstractions handle.

## TP 4 — Multiclass Classification

Create a classification MLP with the following constraints:

- output = logits;
- `CrossEntropyLoss`;
- separate train/validation;
- accuracy and confusion matrix;
- checkpoint of the best model.

## TP 5 — CNN on an Image Dataset

Build a CNN with:

- `Conv2d`;
- ReLU;
- pooling;
- `AdaptiveAvgPool2d`;
- classification head;
- image augmentation using `transforms.v2`.

Then compare with a dense network.

## TP 6 — Transfer Learning

Use a pre-trained TorchVision model:

1. Load official weights;
2. Apply corresponding preprocessing;
3. Replace the head;
4. Freeze the backbone;
5. Train the head;
6. Partially unfreeze the model;
7. Compare performance.

## TP 7 — Performance

Starting from a working training:

1. Measure time per batch;
2. Vary `num_workers`;
3. Test `pin_memory` if CUDA is available;
4. Test AMP;
5. Test `torch.compile`;
6. Use `torch.profiler`;
7. Produce a table of observed gains and costs.

The goal is to demonstrate through measurement, not to assert that an optimization is always better.

## TP 8 — Final Project

Develop a reproducible PyTorch project containing:

- Python package;
- clean dataset;
- model;
- configuration;
- training;
- validation;
- checkpoints;
- inference script;
- shape tests;
- README with versions and reproduction procedure.

---

# Concise Reminder: The PyTorch Pipeline to Know

```python
import torch
from torch import nn
from torch.utils.data import DataLoader, TensorDataset

# 1. Données
X = torch.randn(1000, 20)
y = torch.randint(0, 3, (1000,))

dataset = TensorDataset(X, y)
loader = DataLoader(
    dataset,
    batch_size=64,
    shuffle=True,
)

# 2. Appareil
if torch.accelerator.is_available():
    device = torch.accelerator.current_accelerator()
else:
    device = torch.device("cpu")

# 3. Modèle
model = nn.Sequential(
    nn.Linear(20, 64),
    nn.ReLU(),
    nn.Linear(64, 3),
).to(device)

# 4. Loss et optimiseur
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=1e-3,
)

# 5. Entraînement
for epoch in range(10):
    model.train()

    for inputs, targets in loader:
        inputs = inputs.to(device)
        targets = targets.to(device)

        optimizer.zero_grad(set_to_none=True)

        logits = model(inputs)
        loss = criterion(logits, targets)

        loss.backward()
        optimizer.step()

# 6. Sauvegarde
torch.save(model.state_dict(), "model.pth")

# 7. Inférence
model.eval()
with torch.inference_mode():
    logits = model(X[:8].to(device))
    predictions = logits.argmax(dim=1)

print(predictions)
```

This code by itself does not constitute a production project, but it contains the **fundamental cycle** that every PyTorch user must understand.

---

# References

Reference documentation:

- PyTorch: <https://pytorch.org/>
- PyTorch documentation: <https://docs.pytorch.org/docs/stable/>
- PyTorch tutorials: <https://docs.pytorch.org/tutorials/>
- Guide on tensors: <https://docs.pytorch.org/tutorials/beginner/basics/tensor_tutorial.html>
- Autograd: <https://docs.pytorch.org/tutorials/beginner/basics/autograd_tutorial.html>
- `Dataset` and `DataLoader`: <https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html>
- `torch.compile`: <https://docs.pytorch.org/docs/stable/generated/torch.compile.html>
- AMP: <https://docs.pytorch.org/docs/stable/amp.html>
- Reproducibility: <https://docs.pytorch.org/docs/stable/notes/randomness.html>
- PyTorch Profiler: <https://docs.pytorch.org/docs/stable/profiler.html>
- `torch.export`: <https://docs.pytorch.org/docs/stable/export.html>
- TorchVision: <https://docs.pytorch.org/vision/stable/>

Related courses in these notes:

- [[Numpy]];
- [[Machine Learning]];
- [[Les CNN et RNN]];
- [[Les transformers]];
- [[LLM]];
- [[RAG]].
