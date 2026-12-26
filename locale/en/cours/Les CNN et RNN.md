---
schema_version: 1
uid: 01M02EX5B9JE62MEX5W4NGKBC2
titre: CNNs and RNNs
aliases:
- CNN
- RNN
- Réseaux convolutifs et récurrents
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
- cnn
- rnn
resume: 'Master-level course on CNNs and RNNs: convolution and receptive fields, modern convolutional architectures, recurrence and BPTT, long dependencies, LSTM/GRU, Seq2Seq, attention, PyTorch training and architecture choices in 2026.'
niveau: avance
prerequis:
- '[[Machine Learning]]'
- '[[Pytorch]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-06-08
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B9277GTFBM3ZWJ3DAK
empreinte_source: f37a58e905cfbca6623e3acafdaa62b2
---

> [!tip] Long version
> This course is also available as a book in 8 chapters: [[Les CNN et RNN — Sommaire]]; its unique contributions are covered in [[Les CNN et RNN — Compléments 2026]].

---

# CNNs and RNNs: From Local Patterns to Sequences

Convolutional Neural Networks (CNNs) and Recurrent Neural Networks (RNNs) represent two major milestones in the history of deep learning, but it would be misleading to present them as simple "old" architectures replaced by Transformers.

A CNN directly encodes a strong hypothesis: **local patterns matter and the same detectors should be reusable at different locations**. An RNN encodes another hypothesis: **a sequence can be processed by updating a compact state over time**. These inductive biases remain extremely useful when data, latency, memory, or energy are constrained.

The course has two main goals. First, we will reconstruct the mechanisms from simple examples, with enough detail to understand the formulas and tensors. Then, we will see how these ideas appear in more recent architectures and how to implement them properly with PyTorch.

For general optimization and training loop basics, see [[Pytorch]]. For modern attention and Transformers, see [[Les transformers]].

## Outline

1. Why CNNs better exploit images than MLPs.
2. Convolution geometry: kernel, stride, padding, dilation, groups, and receptive field.
3. Modern CNN blocks and architectures.
4. Vision tasks and training.
5. RNN principle and hidden state.
6. Long dependencies, BPTT, and gradients.
7. LSTM and GRU.
8. Variable-length sequences and bidirectional/deep RNNs.
9. Seq2Seq, teacher forcing, decoding, and attention.
10. Where CNNs and RNNs remain relevant in 2026.
11. Modern PyTorch patterns.
12. Evaluation, robustness, and deployment.
13. Practical exercises, project, and cheat sheet.

---

---

# Part I — Convolutional Neural Networks (CNNs)

---

## Chapter 1 — Why Convolution?

---

### Reminder: Structured Spatial Data

Before defining CNNs, it's important to understand what we mean by **structured spatial data**.

A grayscale digital image can be represented as a grid of numbers.

Example of a 4×4 image:

```txt
 12  45  78  90
 34  56  89 102
  8  23  67  44
 55  71  33  19
```

Each number corresponds to a pixel.

In a color image (RGB), we have three such grids, one per channel.

```mermaid
flowchart TD
    A["Image couleur 4×4"] --> B["Canal rouge 4×4"]
    A --> C["Canal vert 4×4"]
    A --> D["Canal bleu 4×4"]
```

What makes this representation special is that neighboring pixels are **structurally linked**: they share a spatial context.

A single pixel by itself means little. It's its relationship with neighboring pixels that contains the information: an edge, a texture, a contour.

---

### Why a Dense Network Is Insufficient

A standard dense network treats each input as an unstructured vector.

If we take a 64×64 RGB image, we get a vector of:

$$64 \times 64 \times 3 = 12\,288 \text{ values}$$

A dense network connected to this vector creates connections between **all** inputs and **all** neurons in the next layer.

```mermaid
flowchart LR
    A["12 288 valeurs d'entrée"] --> B["Couche dense : N neurones"]
    B --> C["Couche suivante"]
```

This type of network poses several problems with images.

#### Parameter Explosion

An image of 224×224×3 pixels connected to a 1000-neuron layer requires:

$$224 \times 224 \times 3 \times 1000 = 150\,528\,000 \text{ parameters}$$

This is only for the first layer.

This number explodes very quickly with image size.

#### Ignoring Spatial Structure

A dense network treats each pixel independently.

It doesn't leverage the fact that neighboring pixels are likely related.

If we shift an object by a few pixels, the dense network sees a completely different input.

```mermaid
flowchart TD
    A["Image originale"] --> C["Réseau dense"]
    B["Même image décalée de 2 pixels"] --> C
    C --> D["Représentations très différentes"]
```

This makes learning much more expensive.

#### Lack of Spatial Invariance

The dense network must learn separately to recognize a cat in the top-left, bottom-right, center, etc.

CNNs will solve these problems.

---

### The core idea: convolution

**Convolution** is the central operation of a CNN.

The idea is simple:

> Instead of connecting each neuron to the entire image, we apply a small filter locally, sliding it across the entire image.

This filter is a small matrix of learned numbers, called a **kernel**.

Example of a 3×3 filter:

```txt
 1  0 -1
 1  0 -1
 1  0 -1
```

We slide this filter across the image and compute, at each position, the dot product between the filter and the local region of the image.

```mermaid
flowchart LR
    A["Image d'entrée 6×6"] --> B["Filtre 3×3 glissant"]
    B --> C["Carte d'activation 4×4"]
```

This sliding mechanism is called **discrete convolution** in signal processing.

---

### Computing a convolution

Consider a simple 4×4 input image:

```txt
 1  2  3  4
 5  6  7  8
 9 10 11 12
13 14 15 16
```

And a 2×2 filter:

```txt
 1  0
 0 -1
```

We apply this filter at position (1,1), meaning on the pixels:

```txt
 1  2
 5  6
```

The dot product yields:

$$1 \times 1 + 2 \times 0 + 5 \times 0 + 6 \times (-1) = 1 + 0 + 0 - 6 = -5$$

We do the same for all valid positions.

The value computed at each position forms the **activation map** (or *feature map*).

```mermaid
flowchart TD
    A["Région locale de l'image"] --> B["Produit scalaire avec le filtre"]
    B --> C["Une valeur dans la carte d'activation"]
```

---

### The activation map

The **activation map** contains the responses of the filter at each position in the image.

If the filter is designed to detect vertical edges, the activation map will have high values where the image contains vertical edges.

```mermaid
flowchart LR
    A["Image d'entrée"] --> B["Filtre détecteur de bords verticaux"]
    B --> C["Carte d'activation : fortes valeurs sur les bords verticaux"]
```

A CNN automatically learns the filters that are useful for the task.

There is no need to manually define the filters: they are learned via backpropagation, exactly like the weights of a dense network.

---

### Weight sharing

A filter is applied to **all** positions in the image.

Therefore, the filter's weights are shared across space, just as the weights of an RNN are shared across time.

```mermaid
flowchart LR
    A["Position (1,1)"] --> F["Filtre W"]
    B["Position (1,2)"] --> F
    C["Position (2,1)"] --> F
    D["Position (2,2)"] --> F
    F --> E["Carte d'activation"]
```

This sharing has two major advantages:

1. the number of parameters is independent of the image size;

2. if a pattern is learned at one position, it is recognized everywhere else in the image.

This is **translation invariance**: the filter knows how to recognize a pattern wherever it appears.

---

### Multiple filters in parallel

In practice, a convolutional layer uses not just one filter, but multiple filters in parallel.

Each filter produces a different activation map.

If we use 32 filters of size 3×3, we obtain 32 activation maps.

```mermaid
flowchart TD
    A["Image d'entrée H×W×C"] --> B["Filtre 1"]
    A --> C["Filtre 2"]
    A --> D["..."]
    A --> E["Filtre K"]
    B --> F["Carte 1"]
    C --> G["Carte 2"]
    D --> H["..."]
    E --> I["Carte K"]
    F --> J["Volume de sortie H'×W'×K"]
    G --> J
    H --> J
    I --> J
```

The set of activation maps forms an output **volume**, with a depth equal to the number of filters.

---

---

## Chapter 2 — Geometry, pooling, and receptive field

---

### Dimensions of a convolutional layer

Let:

- $H$ be the height of the input;
- $W$ be the width of the input;
- $C$ be the number of input channels;
- $K$ be the number of filters;
- $F$ be the filter size (e.g., 3 for a 3×3 filter);
- $S$ be the **stride**, i.e., the step size of the filter;
- $P$ be the **padding**, i.e., the amount of padding added around the image.

Then the output has the dimensions:

$$H' = \frac{H - F + 2P}{S} + 1$$

$$W' = \frac{W - F + 2P}{S} + 1$$

The output therefore has the shape $H' \times W' \times K$.

The number of parameters in this layer is:

$$F \times F \times C \times K + K$$

where $K$ is the number of biases.

---

### The stride

The **stride** controls the step size of the filter.

With a stride of 1, the filter shifts by one pixel at a time.

With a stride of 2, it shifts by two pixels at a time.

```mermaid
flowchart LR
    A["Stride = 1 : carte d'activation grande"] --> B["Stride = 2 : carte d'activation plus petite"]
```

A larger stride reduces the output size and decreases computational cost.

However, it also loses fine spatial information.

---

### Padding

When applying a filter, border pixels participate in fewer calculations than central pixels.

If nothing is done, the activation map becomes smaller than the input.

The **padding** consists of adding a border of zeros around the image.

```txt
Entrée originale 4×4 avec padding=1 :

0  0  0  0  0  0
0  1  2  3  4  0
0  5  6  7  8  0
0  9 10 11 12  0
0 13 14 15 16  0
0  0  0  0  0  0
```

This allows preserving the spatial dimensions between input and output (*same padding*), or finely controlling the reduction.

---

### Activation function

After convolution, we apply a **non-linear activation function** to each value of the activation map.

The most commonly used is **ReLU** (*Rectified Linear Unit*):

$$\text{ReLU}(x) = \max(0, x)$$

It sets all negative values to zero.

```mermaid
flowchart LR
    A["Valeur de convolution"] --> B["ReLU"]
    B --> C["max(0, valeur)"]
```

Without this non-linearity, stacking multiple convolutional layers would not be more powerful than a single layer.

ReLU is simple, efficient, and avoids certain gradient problems.

---

### Pooling operation

After one or more convolutional layers, a **pooling** layer is often inserted.

Pooling reduces the spatial dimensions of the activation map.

#### Max pooling

**Max pooling** divides the activation map into regions and keeps the maximum value of each region.

Example with a 2×2 max pooling and stride 2 on a 4×4 map:

```txt
Carte d'activation :
 1  3  2  4
 5  6  7  8
 9  2  3  4
 1  8  7  6

Résultat max pooling 2×2 :
 6  8
 9  7
```

```mermaid
flowchart LR
    A["Carte 4×4"] --> B["Max pooling 2×2"]
    B --> C["Carte 2×2"]
```

#### Average pooling

**Average pooling** calculates the average of each region instead of the maximum.

#### Purpose of pooling

Pooling serves to:

- reduce the size of activation maps;

- decrease the number of computations;

- make representations slightly invariant to small translations.

---

### General architecture of a CNN

A classic CNN is organized into two main parts.

#### Feature extraction part

This part consists of alternating convolution, activation, and pooling layers.

It transforms the input image into a progressively more abstract representation.

```mermaid
flowchart LR
    A["Image d'entrée"] --> B["Conv + ReLU"]
    B --> C["Pooling"]
    C --> D["Conv + ReLU"]
    D --> E["Pooling"]
    E --> F["Conv + ReLU"]
    F --> G["Représentation volumique"]
```

#### Classification part

At the end of the convolutional layers, we **flatten** the feature volume into a vector.

This vector is then processed by standard dense layers, which produce the final prediction.

```mermaid
flowchart LR
    A["Volume de caractéristiques"] --> B["Aplatissement (Flatten)"]
    B --> C["Couche dense"]
    C --> D["Couche de sortie (softmax)"]
```

---

### What layers learn

Deep layers of a CNN do not learn the same things.

There is a hierarchy of representations.

#### First layers

The first layers learn **simple and local patterns**:

- edges;

- corners;

- simple colors;

- basic textures.

#### Intermediate layers

Intermediate layers combine these patterns to form **more complex patterns**:

- eyes, ears;

- wheels, windows;

- geometric shapes.

#### Deep layers

Deep layers learn **semantic representations**:

- full face;

- entire car;

- type of scene.

```mermaid
flowchart LR
    A["Couche 1 : bords, coins"] --> B["Couche 2 : formes simples"]
    B --> C["Couche 3 : parties d'objets"]
    C --> D["Couche finale : objets complets"]
```

This hierarchy is one of the reasons for the success of CNNs: they automatically learn a progressively more abstract representation.

---

### Example: image classification

Consider a classic task: determining whether an image contains a cat or a dog.

```txt
Entrée : image 224×224×3
```

A CNN can be structured as follows:

```txt
Conv 3×3, 32 filtres → ReLU → MaxPool 2×2
Conv 3×3, 64 filtres → ReLU → MaxPool 2×2
Conv 3×3, 128 filtres → ReLU → MaxPool 2×2
Flatten
Dense 256 → ReLU
Dense 2 → Softmax
```

At each convolutional layer, the network detects increasingly complex features.

At the end, the dense vector is projected onto two classes.

```mermaid
flowchart LR
    A["Image 224×224×3"] --> B["Conv 32 filtres"]
    B --> C["MaxPool"]
    C --> D["Conv 64 filtres"]
    D --> E["MaxPool"]
    E --> F["Conv 128 filtres"]
    F --> G["MaxPool"]
    G --> H["Flatten"]
    H --> I["Dense 256"]
    I --> J["Chat ou chien ?"]
```

---

### Dense network vs CNN comparison

Summarize the fundamental difference:

| Criterion | Dense network | CNN |
|---|---|---|
| Connections | All inputs | Local region (filter) |
| Weights | One per connection | Shared across the entire image |
| Spatial structure | Ignored | Exploited |
| Translation invariance | No | Yes (partial) |
| Number of parameters | Very high | Much lower |

---

### Limitations of classic CNNs

CNNs have significant limitations.

#### Global invariance not guaranteed

Max pooling provides local invariance to small translations.

However, an object significantly shifted or rotated may not be recognized.

#### Fixed input size

Dense layers at the end of the network often require a fixed input size.

#### Sequential data

Convolutional Neural Networks (CNNs) are well-suited for spatial data but less so for sequential data (text, speech, time series).

For such cases, Recurrent Neural Networks (RNNs) and their derivatives offer a better inductive bias.

```mermaid
flowchart TD
    A["CNN"] --> B["Excellents pour les images"]
    A --> C["Moins adaptés aux séquences"]
    D["RNN"] --> E["Excellents pour les séquences"]
    D --> F["Moins adaptés aux images"]
```

---

---

### Receptive Field

The **receptive field** of a neuron in an intermediate layer is the region of the input image that influences its value.

For a neuron in the first activation map with a 3×3 filter, the receptive field is 3×3.

However, for a neuron in the second convolutional layer (with another 3×3 filter), each position already covers 3×3 pixels.

Therefore, the receptive field in the input image is now:

$$(3-1) + 3 = 5 \times 5$$

```mermaid
flowchart TD
    A["Couche 1 : filtre 3×3 → champ récepteur 3×3"]
    B["Couche 2 : filtre 3×3 → champ récepteur 5×5"]
    C["Couche 3 : filtre 3×3 → champ récepteur 7×7"]
    A --> B --> C
```

By stacking layers, the receptive field grows.

Deeper layers thus see a larger region of the image.

This is a way to extract global information without increasing filter size.

---

### Receptive Field Formula

For $L$ convolutional layers with filter size $F$ and a stride of 1, the receptive field is:

$$r_L = 1 + L \times (F - 1)$$

With $L=3$ layers and $F=3$:

$$r_3 = 1 + 3 \times 2 = 7$$

If we add a stride $S > 1$, the receptive field grows even faster.

---

### Dilated Convolutions

One way to increase the receptive field without adding layers is to use **dilated convolutions** (or *atrous convolutions*).

The idea is to space the filter inputs with a dilation factor $d$.

With $d=1$ (standard):

```txt
x x x
x x x
x x x
```

With $d=2$ (dilation):

```txt
x . x . x
. . . . .
x . x . x
. . . . .
x . x . x
```

The filter covers a larger region of the input, but with the same number of parameters.

```mermaid
flowchart LR
    A["Filtre 3×3 standard : champ récepteur 3×3"] --> B["Filtre 3×3 dilatation 2 : champ récepteur 5×5"]
    B --> C["Filtre 3×3 dilatation 4 : champ récepteur 9×9"]
```

Dilated convolutions are widely used for semantic segmentation tasks (e.g., in DeepLab).

---

### Depthwise and Pointwise Convolutions

In modern lightweight architectures, two types of convolutions are often distinguished.

#### Depthwise Convolution

**Depthwise convolution** applies a separate filter to each input channel without mixing channels.

For an input of dimensions $H \times W \times C$, it produces an output of dimensions $H' \times W' \times C$.

Each channel is processed independently.

```mermaid
flowchart TD
    A["Canal 1"] --> B["Filtre dédié au canal 1"]
    C["Canal 2"] --> D["Filtre dédié au canal 2"]
    E["Canal 3"] --> F["Filtre dédié au canal 3"]
```

#### Pointwise Convolution

**Pointwise convolution** is a 1×1 convolution that mixes channels.

It combines information from all channels at each spatial position.

```mermaid
flowchart TD
    A["Canaux C séparés"] --> B["Convolution 1×1"]
    B --> C["K nouveaux canaux combinés"]
```

#### Separable Depthwise Convolution

The combination of depthwise + pointwise is called **separable depthwise convolution**.

It reduces the number of parameters and computations while maintaining comparable expressivity.

This is the core of lightweight architectures such as **MobileNet**.

---

### CNNs Applied to Sequences

CNNs are not limited to two-dimensional images.

They can also be applied to sequences using 1D convolutions.

#### 1D Convolution

Instead of sliding a filter over a 2D grid, it is slid over a 1D sequence.

Example: a sentence of $T$ tokens, each represented by a vector of dimension $d$.

```txt
Entrée : T × d
Filtre : F × d × K
Sortie : T' × K
```

```mermaid
flowchart LR
    A["Séquence T×d"] --> B["Filtre 1D de taille F"]
    B --> C["K cartes d'activation T'×K"]
```

#### Advantage of CNNs over Sequences

1D convolutions on sequences have an important advantage over RNNs: they are **parallelizable**.

All positions can be computed simultaneously.

```mermaid
flowchart LR
    A["RNN : calcul séquentiel h_1 → h_2 → h_3"]
    B["CNN 1D : calcul parallèle de toutes les positions"]
```

However, 1D CNNs have a limitation: the receptive field is local and of fixed size.

To capture very long-range dependencies, either many layers or very wide filters would be required.

---

---

### Theoretical vs Effective Receptive Field

Even if an architecture can theoretically use a large area, real contributions are not uniform.

It is important to distinguish between:

- theoretical receptive field;
- effective receptive field;
- actual context exploited by the model.

### Equivariance and Invariance

Convolution is approximately **translation-equivariant**: shifting the input shifts the produced feature map.

Invariance requires more: pooling, global aggregation, data augmentation, or task structure.

Do not confuse:

```text
équivariance : transformation entrée → transformation sortie
invariance   : transformation entrée → sortie identique
```

---

---

## Chapter 3 — Blocks and Modern CNN Architectures

---

### Activation

Common activations include:

- ReLU;
- GELU;
- SiLU/Swish.

ReLU remains a simple excellent reference:

$$
\operatorname{ReLU}(x)=\max(0,x)
$$

### Pooling

Pooling reduces resolution.

#### Max pooling

Retains the maximum value within a window.

#### Average pooling

Retains the average.

#### Global average pooling

Produces one value per channel:

```python
import torch.nn as nn

pool = nn.AdaptiveAvgPool2d((1, 1))
```

It often avoids a large dense layer at the end of a CNN.

### Batch Normalization

`BatchNorm2d` normalizes activations using batch statistics during training and uses accumulated statistics during evaluation.

```python
block = nn.Sequential(
    nn.Conv2d(64, 64, 3, padding=1, bias=False),
    nn.BatchNorm2d(64),
    nn.ReLU(inplace=True),
)
```

> [!warning]
> Always use `model.eval()` during evaluation. Otherwise BatchNorm and Dropout retain their training behavior.

### GroupNorm and LayerNorm

BatchNorm can be less practical when the batch size is very small.

Alternatives:

- GroupNorm;
- LayerNorm;
- RMSNorm in other architecture families.

ConvNeXt notably contributed to popularizing modernized convolutional blocks using LayerNorm.

### Dropout

Dropout randomly deactivates activations during training.

It is not always necessary in modern CNNs; data augmentation, weight decay, architecture, and data volume may play a more important role.

### Residual Connections

A residual block learns:

$$
y = F(x) + x
$$

rather than just $F(x)$.

This idea enabled training very deep CNNs.

```mermaid
flowchart LR
    X[x] --> F[F(x)]
    X --> ADD((+))
    F --> ADD
    ADD --> Y[y]
```

### Bottleneck

A bottleneck block may use:

```text
1×1 réduction
   ↓
3×3 spatial
   ↓
1×1 expansion
```

The goal is to concentrate spatial computation on a less costly representation.

### Squeeze-and-Excitation and Channel Attention

An SE module computes dynamic importance per channel.

It illustrates a general idea: attention is not reserved for Transformers. Attention mechanisms can be integrated into CNNs.

---

---

### Why Learn Historical Architectures?

The goal is not to memorize every detail, but to see how ideas have evolved.

| Architecture | Key Idea |
|---|---|
| LeNet | Early classic CNN |
| AlexNet | GPU, ReLU, large-scale deep CNN |
| VGG | Regular stacking of 3×3 filters |
| Inception | Multi-scale branches |
| ResNet | Residual connections |
| DenseNet | Dense connections between blocks |
| MobileNet | Depthwise separable convolutions |
| EfficientNet | Coordinated scaling |
| ConvNeXt | Modernization of ConvNets after ViT |

### ResNet

ResNet remains an excellent pedagogical architecture and a widely used backbone.

The residual connection facilitates gradient flow.

```python
class ResidualBlock(nn.Module):
    def __init__(self, channels: int):
        super().__init__()
        self.net = nn.Sequential(
            nn.Conv2d(channels, channels, 3, padding=1, bias=False),
            nn.BatchNorm2d(channels),
            nn.ReLU(inplace=True),
            nn.Conv2d(channels, channels, 3, padding=1, bias=False),
            nn.BatchNorm2d(channels),
        )
        self.act = nn.ReLU(inplace=True)

    def forward(self, x):
        return self.act(x + self.net(x))
```

### MobileNet

MobileNet targets efficiency on constrained devices.

Core ideas:

- depthwise separable convolution;
- bottlenecks;
- low memory/compute cost;
- mobile/edge adaptation.

### EfficientNet

EfficientNet studies the trade-off between:

- depth;
- width;
- resolution.

General lesson: increasing only depth is not always the best scaling approach.

### ConvNeXt

ConvNeXt shows that a pure CNN can integrate many practices popularized during the Vision Transformer era:

- large depthwise kernels;
- appropriate normalization;
- modernized residual blocks;
- contemporary training strategies.

ConvNeXt V2 notably adds self-supervised masked autoencoding learning and a Global Response Normalization layer.

> [!note]
> Vision Transformers have changed modern vision, but they have not made CNNs obsolete. ConvNets remain relevant for edge, efficiency, certain backbones, and many hybrid systems.

---

---

## Chapter 4 — CNN Tasks and Training

---

### Classification

A simple architecture:

```text
image
 ↓
backbone CNN
 ↓
global average pooling
 ↓
linear
 ↓
classes
```

For multi-class classification with logits:

```python
loss_fn = nn.CrossEntropyLoss()
```

Do not manually apply `softmax` before `CrossEntropyLoss`.

### Object Detection

A detection predicts at minimum:

- class;
- bounding box;
- score.

Historical/modern families:

- Faster R-CNN;
- RetinaNet;
- YOLO;
- DETR and Transformer variants.

The backbone can remain convolutional even if the head uses other mechanisms.

### Segmentation

Each pixel receives a class or a representation.

U-Net is a fundamental example:

```text
encodeur ↓
    bottleneck
     ↑ décodeur
skip connections
```

Lateral connections preserve fine spatial information.

### 1D CNN

A 1D convolution is suitable for:

- signals;
- audio;
- time series;
- feature sequences.

```python
conv = nn.Conv1d(in_channels=16, out_channels=64, kernel_size=5)
```

The typical PyTorch shape expects:

```text
(N, C, L)
```

### 3D CNN

`Conv3d` can process:

- medical volumes;
- voxel data;
- short video clips.

Memory cost increases rapidly.

### Temporal Convolutional Network

A TCN can use:

- causal 1D convolutions;
- dilation;
- residuals.

It offers parallel processing during training, unlike a standard recurrent RNN.

---

---

### Preprocessing

A pipeline must distinguish:

```text
train transforms ≠ validation transforms
```

In validation/test, avoid random transformations that modify the label or make the metric unstable.

### Data Augmentation

Examples:

- random crop;
- flip;
- reasonable rotation;
- color jitter;
- MixUp;
- CutMix;
- Random Erasing.

The choice depends on the domain. Flipping a radiograph or a digit horizontally can change the meaning.

### Transfer Learning

Often, it's better to start from a pre-trained backbone.

```python
from torchvision.models import resnet50, ResNet50_Weights

weights = ResNet50_Weights.DEFAULT
model = resnet50(weights=weights)
```

TorchVision weights also expose the expected transformations:

```python
preprocess = weights.transforms()
```

Advantages:

- faster convergence;
- fewer data required;
- better initial representation.

### Freeze then Fine-tuning

Simple approach:

1. replace the head;
2. train the head;
3. gradually unfreeze the backbone;
4. optionally use a lower learning rate for pre-trained layers.

### Class Imbalance

Options:

- loss weighting;
- balanced sampler;
- augmentation;
- focal loss depending on the task;
- macro metrics rather than global accuracy alone.

### Data Leakage

An augmentation or normalization calculated from the entire dataset can introduce leakage.

First separate:

```text
train / validation / test
```

then adjust all learned preprocessing solely on `train`.

---

---

# Part II — Recurrent Networks (RNN)

---

## Chapter 5 — Principle of Recurrence

---

### Reminder: a sequence is read step by step

An RNN processes a sequence in order.

Take the sentence:

```txt
Le chat dort sur le canapé.
```

After tokenization, we can obtain:

```txt
["Le", "chat", "dort", "sur", "le", "canapé", "."]
```

The RNN then reads the tokens one by one:

```txt
Le → chat → dort → sur → le → canapé → .
```

At each step, it updates an internal representation we call the **hidden state**.

```mermaid
flowchart LR
    X1["Le"] --> R1["RNN"]
    R1 --> R2["RNN"]
    X2["chat"] --> R2
    R2 --> R3["RNN"]
    X3["dort"] --> R3
    R3 --> R4["RNN"]
    X4["sur"] --> R4
    R4 --> R5["RNN"]
    X5["le canapé"] --> R5
    R5 --> H["Représentation finale"]
```

We can therefore view the RNN as a reader advancing through the sentence while keeping a memory of what it has already read.

---

### The RNN Cell

The heart of an RNN is the **recurrent cell**.

At each position $t$, this cell receives two pieces of information:

1. the current input $x_t$;

2. the previous hidden state $h_{t-1}$.

It then produces:

1. a new hidden state $h_t$;

2. optionally an output $y_t$.

```mermaid
flowchart TD
    A["Entrée actuelle x_t"] --> C["Cellule RNN"]
    B["État précédent h_(t-1)"] --> C
    C --> D["Nouvel état h_t"]
    C --> E["Sortie éventuelle y_t"]
```

This idea is very important:

> The RNN does not only look at the current token. It also looks at a memory of what has been read before.

This is what distinguishes an RNN from a simple dense network applied independently to each word.

---

### The Fundamental Formula

Mathematically, we can write:

$$h_t = f(x_t, h_{t-1})$$

where:

- $x_t$ is the input at time $t$;
- $h_{t-1}$ is the previous hidden state;
- $h_t$ is the new hidden state;
- $f$ is a function learned by the network.

This formula simply states:

> The new state depends both on the current input and the previous memory.

In a standard RNN, we often use a formula of this type:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

where:

- $W_x$ is the weight matrix applied to the current input;

- $W_h$ is the weight matrix applied to the previous state;

- $b$ is a bias;

- $\tanh$ is a nonlinear activation function.

We can read it as:

```txt
nouvel état = activation(entrée transformée + mémoire transformée + biais)
```

---

### Intuitive Example with a Sentence

Take the sentence:

```txt
Le chat dort.
```

We can note:

```txt
x1 = "Le"
x2 = "chat"
x3 = "dort"
x4 = "."
```

The RNN computes successively:

$$h_1 = f(x_1, h_0)$$

$$h_2 = f(x_2, h_1)$$

$$h_3 = f(x_3, h_2)$$

$$h_4 = f(x_4, h_3)$$

The initial state ($h_0$) is often a zero vector or a learned vector.

```mermaid
flowchart LR
    H0["h0 mémoire initiale"] --> R1["RNN"]
    X1["x1 = Le"] --> R1
    R1 --> H1["h1"]

    H1 --> R2["RNN"]
    X2["x2 = chat"] --> R2
    R2 --> H2["h2"]

    H2 --> R3["RNN"]
    X3["x3 = dort"] --> R3
    R3 --> H3["h3"]

    H3 --> R4["RNN"]
    X4["x4 = ."] --> R4
    R4 --> H4["h4"]
```

Each state therefore contains a partial representation of the sequence read so far.

---

### What the Hidden State Contains

The hidden state $h_t$ is a vector.

It does not contain the words in readable form.

It contains a learned numerical representation.

For example, after reading:

```txt
Le chat
```

the hidden state may implicitly contain information such as:

- we are probably talking about an animal;

- the subject is singular;

- an action may follow;

- the grammatical context is under construction.

Of course, the model does not store these pieces of information in human-readable phrases. It encodes them into numbers.

We can represent this as:

```mermaid
flowchart TD
    A["Tokens déjà lus : Le chat"] --> B["État caché h_t"]
    B --> C["Informations grammaticales"]
    B --> D["Informations sémantiques"]
    B --> E["Contexte partiel"]
```

The hidden state is therefore a form of compressed memory.

---

### Unrolled RNN in Time

When we draw an RNN, we can represent it in two ways.

The first is compact:

```mermaid
flowchart TD
    X["Entrée x_t"] --> R["Cellule RNN"]
    Hprev["h_(t-1)"] --> R
    R --> H["h_t"]
```

But to understand its processing of a sequence, we **unroll it in time**.

```mermaid
flowchart LR
    X1["x1"] --> R1["RNN"]
    H0["h0"] --> R1
    R1 --> H1["h1"]

    X2["x2"] --> R2["RNN"]
    H1 --> R2
    R2 --> H2["h2"]

    X3["x3"] --> R3["RNN"]
    H2 --> R3
    R3 --> H3["h3"]

    X4["x4"] --> R4["RNN"]
    H3 --> R4
    R4 --> H4["h4"]
```

It is important to understand that the cells drawn (R1), (R2), (R3), (R4) generally represent **the same RNN cell reused at each step**.

In other words, the weights are shared over time.

---

### Weight Sharing Over Time

An RNN does not learn a different matrix for each position.

It uses the same weights at each step.

This means the same transformation is applied to:

```txt
x1 avec h0
x2 avec h1
x3 avec h2
x4 avec h3
```

```mermaid
flowchart LR
    A["Étape 1 : mêmes poids W"] --> B["Étape 2 : mêmes poids W"]
    B --> C["Étape 3 : mêmes poids W"]
    C --> D["Étape 4 : mêmes poids W"]
```

This weight sharing has two advantages:

1. the model can process sequences of variable lengths;

2. the number of parameters does not directly depend on the sequence length.

It is an elegant idea: we learn a general rule for updating memory, then apply it as many times as needed.

---

### Dimensions in an RNN

Suppose each token is represented by an embedding of dimension:

$$d_{input}$$

and the hidden state has a dimension:

$$d_{hidden}$$

Then:

$$x_t \in \mathbb{R}^{d_{input}}$$

$$h_t \in \mathbb{R}^{d_{hidden}}$$

The matrix $W_x$ transforms the input into the hidden space:

$$W_x \in \mathbb{R}^{d_{hidden} \times d_{input}}$$

The matrix $W_h$ transforms the previous state into the new hidden state:

$$W_h \in \mathbb{R}^{d_{hidden} \times d_{hidden}}$$

The complete formula is therefore:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

with:

$$b \in \mathbb{R}^{d_{hidden}}$$

We must remember that the hidden state is a fixed-size vector, even if the sequence is long.

This is a point that will become important for understanding the limitations of RNNs.

---

### Output at Each Step or Final Output

An RNN can be used in several ways.

#### Final Output Only

For a sentence classification task, we can use only the last hidden state.

Example:

```txt
Phrase : Ce film est excellent.
Tâche : sentiment positif ou négatif
```

```mermaid
flowchart LR
    X1["Ce"] --> R1["RNN"]
    R1 --> R2["RNN"]
    X2["film"] --> R2
    R2 --> R3["RNN"]
    X3["est"] --> R3
    R3 --> R4["RNN"]
    X4["excellent"] --> R4
    R4 --> C["Classification positive/négative"]
```

Here, the last state must summarize the entire sentence.

---

#### Output at Each Step

For a sequence labeling task, we can produce an output at each token.

Example:

```txt
Phrase : Marie habite Paris.
Tâche : reconnaissance d'entités nommées
```

We want to predict:

```txt
Marie  → PERSONNE
habite → O
Paris  → LIEU
```

```mermaid
flowchart LR
    X1["Marie"] --> R1["RNN"]
    R1 --> Y1["PERSONNE"]
    R1 --> R2["RNN"]

    X2["habite"] --> R2
    R2 --> Y2["O"]
    R2 --> R3["RNN"]

    X3["Paris"] --> R3
    R3 --> Y3["LIEU"]
```

In this case, each hidden state serves to produce a local prediction.

---

### Major RNN Configurations

We can categorize RNN usages based on the form of input and output.

#### One-to-one

A single input produces a single output.

This is not the typical case for RNNs, but it corresponds to a standard neural network.

```mermaid
flowchart LR
    A["Entrée"] --> B["Modèle"] --> C["Sortie"]
```

---

#### One-to-many

A single input produces a sequence.

Example: image caption generation.

```mermaid
flowchart LR
    A["Image"] --> B["RNN Decoder"]
    B --> C["Un"]
    C --> D["chat"]
    D --> E["dort"]
```

---

#### Many-to-one

A sequence produces a single output.

Example: sentiment classification.

```mermaid
flowchart LR
    A["Ce"] --> B["film"] --> C["est"] --> D["excellent"]
    D --> E["Sentiment positif"]
```

---

#### Many-to-many aligned

A sequence produces an output at each position.

Example: part-of-speech tagging.

```mermaid
flowchart LR
    A["Le"] --> A2["DET"]
    B["chat"] --> B2["NOM"]
    C["dort"] --> C2["VERBE"]
```

---

#### Many-to-many non-aligned

A sequence produces another sequence of different length.

Example: machine translation.

```mermaid
flowchart LR
    A["I love cats"] --> B["Encoder RNN"]
    B --> C["Decoder RNN"]
    C --> D["J'aime les chats"]
```

This configuration played a central role before Transformers.

---

### The RNN as compressed memory

We can now formulate a key idea:

> In an RNN, the hidden state is a compressed memory of all previous tokens.

After reading a long sentence, the final state must contain the necessary information for the task.

Consider:

```txt
Le livre que Paul a acheté hier dans une petite librairie du centre-ville est passionnant.
```

If we want to classify this sentence or translate it, the final state must contain much information:

- the main subject: `Le livre` (“The book”);

- the secondary action: `Paul a acheté` (“Paul bought”);

- the location: `librairie du centre-ville` (“downtown bookstore”);

- the main predicate: `est passionnant` (“is exciting”).


```mermaid
flowchart TD
    A["Phrase longue"] --> B["RNN"]
    B --> C["Dernier état caché"]
    C --> D["Résumé compressé de toute la phrase"]
```

The problem is that this memory has a fixed size.

Even if the sentence contains 10 tokens, 100 tokens, or 1000 tokens, the hidden state maintains the same dimension.

---

### Why this memory is limited

The main limitation comes from the fact that information is transmitted step by step.

If important information appears at the beginning of the sequence, it must survive all successive updates.

```mermaid
flowchart LR
    A["Information importante au début"] --> B["Étape 1"]
    B --> C["Étape 2"]
    C --> D["Étape 3"]
    D --> E["..."]
    E --> F["Étape 50"]
    F --> G["Utilisation finale"]
```

At each step, the model can modify, overwrite, or dilute this information.

It's a bit like trying to remember a long sentence while constantly receiving new words.

Older information may be lost.

---

### Example of long dependency

Consider the sentence:

```txt
Les clés que mon frère a laissées hier dans la voiture de notre voisin sont sur la table.
```

The verb `sont` (“are”) agrees with the subject `Les clés` (“the keys”).

But between them, we have a long relative clause:

```txt
que mon frère a laissées hier dans la voiture de notre voisin
```

To correctly understand the sentence, the model must retain the information:

```txt
sujet = Les clés
nombre = pluriel
```

until the word:

```txt
sont
```

```mermaid
flowchart LR
    A["Les clés"] -. "information à conserver : pluriel" .-> G["sont"]
    B["mon frère"] --> C["a laissées"]
    C --> D["hier"]
    D --> E["dans la voiture"]
    E --> F["de notre voisin"]
    F --> G
```

An RNN can theoretically learn this dependency.

But in practice, the longer the distance, the harder it becomes.

---

### The gradient problem

To learn, a neural network uses backpropagation.

In an RNN, since the same cell is repeated over time, we must backpropagate the error through all steps.

This is what we call **Backpropagation Through Time**, or **BPTT**.

```mermaid
flowchart RL
    L["Erreur finale"] --> H5["h5"]
    H5 --> H4["h4"]
    H4 --> H3["h3"]
    H3 --> H2["h2"]
    H2 --> H1["h1"]
```

The problem is that the gradient can:

- become very small;

- become very large.

We then refer to:

- **vanishing gradient**: gradient that disappears;

- **exploding gradient**: gradient that explodes.

---

### Vanishing gradient

The **vanishing gradient** occurs when the learning signal becomes weaker and weaker as we go back in time.

Consequence: the first tokens receive a very weak correction signal.

```mermaid
flowchart RL
    A["Erreur finale"] --> B["Gradient fort"]
    B --> C["Gradient moyen"]
    C --> D["Gradient faible"]
    D --> E["Gradient presque nul"]
    E --> F["Début de séquence"]
```

The model therefore learns difficulty that very old elements influence the final output.

This explains why classical RNNs struggle with long dependencies.

---

### Exploding gradient

Conversely, the gradient can also become very large.

In this case, the model weights may be updated too abruptly.

This makes training unstable.

```mermaid
flowchart RL
    A["Erreur finale"] --> B["Gradient normal"]
    B --> C["Gradient grand"]
    C --> D["Gradient très grand"]
    D --> E["Explosion numérique"]
```

A classic technique to mitigate this problem is **gradient clipping**.

The idea is to limit the gradient norm to avoid overly large updates.

---

### Why use a tanh function?

In a standard RNN, we often use:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

The $\tanh$ function returns values between (-1) and (1).

This helps keep the hidden state within a controlled range.

```mermaid
flowchart LR
    A["Combinaison linéaire"] --> B["tanh"]
    B --> C["Valeurs entre -1 et 1"]
```

However, this saturation can also contribute to the vanishing gradient.

When $\tanh$ is saturated, its derivative becomes very small.

Thus, the learning signal can diminish rapidly.

---

### Bidirectional RNNs

For certain tasks, it is useful to know both the left and right context.

For example, in the sentence:

```txt
Il mange une pomme verte.
```

To understand `pomme` (“apple”), it is helpful to know what comes before:

```txt
Il mange une
```

but also what comes after:

```txt
verte
```

Bidirectional RNNs therefore read the sequence in both directions:

- a left-to-right RNN;

- a right-to-left RNN.

```mermaid
flowchart LR
    A["Token 1"] --> B["Token 2"] --> C["Token 3"] --> D["Token 4"]
    D --> E["RNN backward"]
    C --> E
    B --> E
    A --> E

    A --> F["RNN forward"]
    B --> F
    C --> F
    D --> F
```

A final representation then combines both directions.

```mermaid
flowchart TD
    A["Contexte gauche → droite"] --> C["Représentation du token"]
    B["Contexte droite → gauche"] --> C
```

Bidirectional RNNs are useful for comprehension tasks, but they are not directly suitable for autoregressive generation, as in generation we must not look at future tokens.

---

### Deep RNNs

We can also stack multiple RNN layers.

The output of one layer becomes the input of the next layer.

```mermaid
flowchart TD
    X["Séquence d'entrée"] --> R1["Couche RNN 1"]
    R1 --> R2["Couche RNN 2"]
    R2 --> R3["Couche RNN 3"]
    R3 --> Y["Sortie"]
```

This increases the model's capacity.

The first layer can learn simple patterns.

Higher layers can learn more abstract representations.

However, this also makes training more difficult, particularly due to gradients and sequential cost.

---

### RNN for Text Generation

An RNN can be used for text generation.

The idea is to predict the next token based on previous tokens.

For example:

```txt
Le chat
```

The model can predict:

```txt
dort
```

Then it feeds this token back into the model to predict the next one:

```txt
Le chat dort
```

```mermaid
flowchart LR
    A["Le"] --> R1["RNN"]
    R1 --> B["prédit : chat"]
    B --> R2["RNN"]
    R2 --> C["prédit : dort"]
    C --> R3["RNN"]
    R3 --> D["prédit : ."]
```

This autoregressive logic will also be present in GPT models, but with a Transformer decoder-only architecture.

---

### Training a Generative RNN

During training, we give the model a real sequence and ask it to predict the next token.

For the sentence:

```txt
Le chat dort.
```

We create the pairs:

```txt
Entrée : Le       → cible : chat
Entrée : Le chat  → cible : dort
Entrée : Le chat dort → cible : .
```

In practice, the model predicts the next token at each position.

```mermaid
flowchart TD
    A["Entrée : Le chat dort"] --> B["RNN"]
    B --> C["Prédictions à chaque position"]
    C --> D["Cibles : chat dort ."]
    D --> E["Calcul de la loss"]
```

This idea of predicting the next token remains central in modern large language models.

---

### RNN Seq2Seq

RNNs have also been widely used in **Seq2Seq** architectures.

A Seq2Seq architecture consists of two parts:

1. an encoder;

2. a decoder.

The encoder reads the source sequence.

The decoder produces the target sequence.

Example:

```txt
Source : I love cats.
Cible  : J'aime les chats.
```

```mermaid
flowchart LR
    A["I"] --> E1["Encoder RNN"]
    E1 --> E2["Encoder RNN"]
    B["love"] --> E2
    E2 --> E3["Encoder RNN"]
    C["cats"] --> E3
    E3 --> H["Vecteur de contexte"]

    H --> D1["Decoder RNN"]
    D1 --> Y1["J'"]
    D1 --> D2["Decoder RNN"]
    D2 --> Y2["aime"]
    D2 --> D3["Decoder RNN"]
    D3 --> Y3["les chats"]
```

The context vector serves as a summary of the source sentence.

It is precisely this single summary that becomes an important limitation.

---

### Limitation of the Context Vector

In a standard RNN Seq2Seq, the encoder compresses the entire source sentence into a single vector.

For a short sentence, this can work:

```txt
I love cats.
```

But for a long sentence, it becomes difficult:

```txt
Although the committee initially rejected the proposal, it later accepted a revised version after several months of discussion.
```

```mermaid
flowchart LR
    A["Phrase source longue"] --> B["Encoder RNN"]
    B --> C["Vecteur unique"]
    C --> D["Decoder RNN"]
    D --> E["Traduction"]
```

The decoder must produce the entire translation from a single summary.

We therefore have an information bottleneck.

Attention was partly introduced to solve this problem.

---

### Comparison with a Non-Recurrent Model

To better understand the role of RNNs, let's compare two approaches.

#### Memoryless Model

If we apply a network independently to each token, the model only sees the current token.

```mermaid
flowchart TD
    A["Token actuel"] --> B["Réseau dense"]
    B --> C["Sortie"]
```

It does not know what was read before.

#### Recurrent Model

An RNN receives the current token and the previous state.

```mermaid
flowchart TD
    A["Token actuel"] --> C["RNN"]
    B["Mémoire précédente"] --> C
    C --> D["Nouvelle mémoire"]
```

It can therefore accumulate information.

Recurrence is precisely this mechanism of reusing the previous state.

---

### What RNNs Have Contributed

RNNs have been fundamental in the history of deep learning.

They enabled the processing of sequential data such as:

- the text;

- the speech;

- the time series;

- the signals;

- the music;

- the logs;

- the biological sequences.

They introduced an essential idea:

> Data is not always independent: its interpretation depends on what precedes it.

This idea remains fundamental in Transformers.

The difference is that Transformers do not carry information from one step to the next in the same way.

---

### What RNNs Do Not Handle Well

Classic RNNs have three major limitations.

#### Long Dependencies

They struggle to retain important information over many steps.

#### Low Parallelization

The calculation of $h_t$ depends on $h_{t-1}$.

Therefore, we cannot easily compute all positions in parallel.

```mermaid
flowchart LR
    H1["h1"] --> H2["h2"] --> H3["h3"] --> H4["h4"]
```

#### Excessive Compression

In classic Seq2Seq models, the entire source sequence may need to be compressed into a single vector.

These three limitations paved the way for:

- LSTM and GRU;

- attention mechanisms;

- and then Transformers.

---

---

## Chapter 6 — Long Dependencies, BPTT, and Gradients

---

### A Simple Sentence: Short Dependency

Let's start with a very simple sentence:

```txt
Le chat dort.
```

Here, the relationship between the subject and the verb is short:

```txt
Le chat → dort
```

The model must understand that:

- `Le chat` (“The cat”) is the subject;

- `dort` (“sleeps”) is the verb;

- the action of sleeping concerns the cat.

```mermaid
flowchart LR
    A["Le chat"] --> B["dort"]
```

In this case, a classic RNN can often correctly handle the relationship.

The important information does not need to traverse many steps.

---

### A Longer Sentence: Long Dependency

Now consider a more complex sentence:

```txt
Le livre que Paul a acheté hier dans une petite librairie du centre-ville est passionnant.
```

The main subject is:

```txt
Le livre
```

The associated verb is:

```txt
est
```

But between them, we have a lot of intermediate information:

```txt
que Paul a acheté hier dans une petite librairie du centre-ville
```

The model must understand that:

```txt
Le livre ... est passionnant.
```

and not:

```txt
Paul ... est passionnant.
la librairie ... est passionnant.
le centre-ville ... est passionnant.
```

The problem is that RNNs must carry important information through successive steps.

```mermaid
flowchart LR
    A["Le livre"] --> B["que"]
    B --> C["Paul"]
    C --> D["a acheté"]
    D --> E["hier"]
    E --> F["dans une librairie"]
    F --> G["du centre-ville"]
    G --> H["est passionnant"]

    A -. "dépendance longue" .-> H
```

The longer the sequence, the harder it becomes to retain important information.

This is what we call the **long dependency problem**.

---

### What Is a Long Dependency?

A **long dependency** occurs when an element in a sequence must be linked to another distant element.

This happens very often in natural language.

For example:

```txt
Les clés que mon frère a laissées dans la voiture sont sur la table.
```

The main subject is:

```txt
Les clés
```

The main verb is:

```txt
sont
```

The model must therefore keep in mind that the subject is plural.

```mermaid
flowchart LR
    A["Les clés"] -. "pluriel" .-> F["sont"]
    B["mon frère"] --> C["a laissées"]
    C --> D["dans la voiture"]
    D --> F
```

If the model is influenced by `mon frère` (“my brother”), it might produce an incorrect grammatical analysis.

It must therefore be able to distinguish:

- the main information;

- secondary information;

- nested syntactic groups;

- distant but important relationships.

---

### Why Long Dependencies Are Important

Long dependencies are not a minor detail.

They are essential for correctly understanding:

- grammar;

- the meaning of a sentence;

- pronoun references;

- agreements;

- logical structure;

- cause-and-effect relationships;

- long texts;

- dialogues;

- computer programs.

Take an example with a pronoun:

```txt
Marie a donné son livre à Julie parce qu’elle partait en voyage.
```

The pronoun:

```txt
elle
```

can theoretically refer to:

```txt
Marie
```

or:

```txt
Julie
```

To correctly interpret the sentence, the model must use context.

```mermaid
flowchart TD
    A["Marie"] --> C["elle ?"]
    B["Julie"] --> C
    C --> D["Résolution de référence selon le contexte"]
```

Language understanding therefore depends heavily on the ability to link elements that may be quite distant.

---

### The RNN Facing a Long Dependency

In an RNN, information is passed step by step.

If information appears at time (t = 1), but is useful at time (t = 20), it must pass through all intermediate states:

$$h_1 \rightarrow h_2 \rightarrow h_3 \rightarrow \dots \rightarrow h_{20}$$

```mermaid
flowchart LR
    H1["h1 : information initiale"] --> H2["h2"]
    H2 --> H3["h3"]
    H3 --> H4["h4"]
    H4 --> H5["..."]
    H5 --> H20["h20 : information utilisée"]
```

At each step, the hidden state is recalculated:

$$h_t = f(x_t, h_{t-1})$$

This means that old information is constantly mixed with new input.

The model must learn to preserve what is important and forget what is not.

However, in a classical RNN, this control is quite weak.

---

### The hidden state as a compressed summary

The hidden state of an RNN has a fixed size.

For example, it can have a dimension of 256, 512, or 1024.

But the sentence can be short or very long.

This means that the same vector sometimes has to summarize a lot of information.

```mermaid
flowchart TD
    A["Séquence courte"] --> C["État caché de taille fixe"]
    B["Séquence longue"] --> C
    C --> D["Résumé compressé"]
```

For a short sentence, this summary may suffice.

For a long sentence, it becomes difficult to keep everything.

It's like trying to summarize an entire novel in a single sentence: some information will inevitably be lost.

---

### Detailed example: subject and verb far apart

Let's take the sentence:

```txt
Le livre que Paul a acheté hier dans une petite librairie du centre-ville est passionnant.
```

We can break down the sentence as follows:

```txt
[Le livre] [que Paul a acheté hier dans une petite librairie du centre-ville] [est passionnant]
```

The main structure is:

```txt
Le livre est passionnant.
```

But the RNN reads the sentence linearly:

```txt
Le → livre → que → Paul → a → acheté → hier → dans → une → petite → librairie → du → centre-ville → est → passionnant
```

When it reaches `est` (“is”), it must still have retained the information:

```txt
Le livre = sujet principal
```

```mermaid
flowchart LR
    A["Le"] --> B["livre"]
    B --> C["que"]
    C --> D["Paul"]
    D --> E["a acheté"]
    E --> F["hier"]
    F --> G["dans une petite librairie"]
    G --> H["du centre-ville"]
    H --> I["est"]
    I --> J["passionnant"]

    B -. "information sujet à conserver" .-> I
```

However, several competing pieces of information have appeared in between:

- `Paul`;

- `hier` (“yesterday”);

- `librairie` (“bookstore”);

- `centre-ville` (“downtown”).


The model must therefore not confuse the main subject with the intermediate elements.

---

---

### Why do RNNs forget?

An RNN does not forget voluntarily like a human.

But at each step, it recalculates its state:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

This means that the old state (h_{t-1}) is transformed and then mixed with the new input (x_t).

If old information is not reinforced or protected, it can gradually be diluted.

```mermaid
flowchart TD
    A["Information ancienne"] --> B["Mélange avec nouveau token"]
    B --> C["Nouvel état"]
    C --> D["Mélange avec token suivant"]
    D --> E["Information diluée"]
```

This dilution is one of the practical reasons why it is difficult to maintain long dependencies.

---

### Connection to vanishing gradients

The problem of long dependencies is also related to the **vanishing gradient** problem.

During training, if an error at the end of the sequence depends on a word at the beginning, the gradient must propagate over many steps.

```mermaid
flowchart RL
    A["Erreur à la fin"] --> B["h_t"]
    B --> C["h_(t-1)"]
    C --> D["h_(t-2)"]
    D --> E["..."]
    E --> F["h_1"]
```

At each step, the gradient may be multiplied by values that reduce it.

Result:

> The beginning of the sequence receives a very weak learning signal.

Therefore, the model struggles to learn that the first words can be important for a decision made much later.

---

### Pedagogical example of the gradient

Imagine the model makes an error on the verb:

```txt
Les clés ... est sur la table.
```

instead of:

```txt
Les clés ... sont sur la table.
```

The error appears when predicting:

```txt
sont
```

But to correct this error, the model must understand that the important information was at the beginning:

```txt
Les clés
```

```mermaid
flowchart RL
    A["Erreur : mauvais accord sur sont"] --> B["Position du verbe"]
    B --> C["Mots intermédiaires"]
    C --> D["Sujet : Les clés"]
```

If the gradient does not propagate correctly back to the beginning, the model does not adjust its behavior properly.

---

### A simple mathematical difficulty

In a repetitive chain of calculations, gradients are multiplied multiple times.

If we multiply several times by a number less than 1, the result becomes very small.

For example:

$$0.5^{10} = 0.0009765625$$

$$0.5^{20} = 0.0000009536743164$$

This intuitively illustrates why a signal can disappear when it traverses many steps.

Conversely, if we multiply several times by a number greater than 1, the signal can explode.

For example:

$$2^{10} = 1024$$

$$2^{20} = 1,048,576$$

In RNNs, long temporal dependencies lead to such phenomena during backpropagation.

---

### Long dependency and sequential cost

The problem is not only memory.

It is also computational.

In an RNN, to reach token number 100, we must have calculated the previous 99 states.

```mermaid
flowchart LR
    H1["h1"] --> H2["h2"]
    H2 --> H3["h3"]
    H3 --> H4["..."]
    H4 --> H100["h100"]
```

We cannot easily compute (h_{100}) directly.

This limits parallelization.

Therefore, RNNs suffer from two related difficulties:

1. they struggle to carry information over long distances;

2. they compute states in a strictly sequential order.

These two points will be precisely challenged by Transformers.

---

### LSTM and GRU: A Partial Solution

**LSTM** and **GRU** were designed to better handle long-range dependencies.

They introduce gate mechanisms.

These gates allow the model to decide:

- what to forget;
- what to keep;
- what to add;
- what to transmit.

```mermaid
flowchart TD
    A["Entrée actuelle"] --> B["Cellule LSTM / GRU"]
    C["Mémoire précédente"] --> B

    B --> D["Porte d'oubli"]
    B --> E["Porte de mise à jour"]
    B --> F["Nouvelle mémoire"]
```

The idea is to protect important information from gradual erasure.

For example, if the model reads:

```txt
Les clés ...
```

it can learn to keep the information:

```txt
sujet pluriel
```

until the verb.

But even LSTM and GRU remain fundamentally sequential.

They improve memory, but do not completely eliminate the problem.

---

### Attention: A Different Approach to Solving the Problem

Attention proposes a different idea.

Instead of forcing the model to carry all information step by step, we allow it to directly look at the relevant elements.

In a sentence like:

```txt
Le livre que Paul a acheté hier dans une petite librairie du centre-ville est passionnant.
```

the word `est` (“is”) could directly look at `Le livre` (“The book”).

```mermaid
flowchart LR
    A["Le livre"] -. "attention directe" .-> H["est passionnant"]
    B["Paul"] --> C["a acheté"]
    C --> D["hier"]
    D --> E["dans une librairie"]
    E --> F["du centre-ville"]
```

This is a significant shift.

We no longer depend solely on a step-by-step transmitted memory.

We create direct connections between relevant positions.

---

---

### Why This Problem Sets the Stage for Transformers

We can now understand why Transformers emerged.

RNNs impose a sequential path:

```txt
token 1 → token 2 → token 3 → ... → token n
```

Transformers propose a different approach:

```txt
chaque token peut interagir avec chaque autre token
```

```mermaid
flowchart TD
    A["RNN"] --> B["Information transmise étape par étape"]
    B --> C["Difficulté avec les dépendances longues"]

    D["Transformer"] --> E["Attention entre tous les tokens"]
    E --> F["Accès plus direct aux relations éloignées"]
```

Thus, the problem of long-range dependencies is one of the major motivations behind attention and Transformers.

---

### Attention: Transformers Are Not Magic

However, we must remain cautious.

Transformers facilitate long-range dependencies, but they do not solve them perfectly.

They have their own limitations:

- quadratic cost of attention;
- limited context length;
- difficulty in hierarchically organizing very long information;
- risk of focusing on superficial correlations;
- need for large amounts of data.

But they eliminate a major constraint of RNNs:

> the obligation to transmit all information step by step.

This explains their success in many tasks.

---

---

### Reminder: How Does a Model Learn?

A neural network learns by gradually correcting its errors.

Take a simple task: predicting the next word.

Input:

```txt
Le chat
```

Expected target:

```txt
dort
```

The model produces a prediction:

```txt
mange
```

There is an error.

We then calculate a loss function, called **loss**, which measures the difference between the prediction and the correct answer.

```mermaid
flowchart LR
    A["Entrée : Le chat"] --> B["Modèle"]
    B --> C["Prédiction : mange"]
    D["Cible : dort"] --> E["Loss"]
    C --> E
    E --> F["Correction des poids"]
```

The goal of training is to adjust the network weights to reduce this loss.

---

### What Is a Gradient?

The **gradient** indicates in which direction to adjust the model parameters to reduce the error.

We can imagine it as a slope.

If we are on a mountain and want to descend toward a valley, we look at the local slope to determine which direction to go.

```mermaid
flowchart TD
    A["Position actuelle du modèle"] --> B["Calcul de la loss"]
    B --> C["Calcul du gradient"]
    C --> D["Direction de correction"]
    D --> E["Mise à jour des poids"]
```

In a neural network, the gradient shows how each weight contributes to the final error.

If a weight contributes significantly to the error, it must be adjusted more.

If a weight contributes little, it is modified minimally.

---

### Gradient Backpropagation

To train a neural network, we use **backpropagation**.

The idea is as follows:

1. we pass the data through the network;
2. the model produces an output;
3. we calculate the error;
4. we propagate the error back through the network;
5. we adjust the weights.

```mermaid
flowchart LR
    A["Entrée"] --> B["Couche 1"]
    B --> C["Couche 2"]
    C --> D["Couche 3"]
    D --> E["Sortie"]
    E --> F["Loss"]

    F -. "rétropropagation" .-> D
    D -. "gradient" .-> C
    C -. "gradient" .-> B
    B -. "gradient" .-> A
```

In a classical network, backpropagation traverses the layers.

In an RNN, it also traverses the time steps.

---

### Backpropagation in an RNN

In an RNN, a sequence is processed step by step.

For example:

```txt
Le → chat → dort → .
```

The RNN computes:

$$h_1, h_2, h_3, h_4$$

If an error appears at the end, the gradient must flow backward through the hidden states.

```mermaid
flowchart RL
    L["Erreur finale"] --> H4["h4"]
    H4 --> H3["h3"]
    H3 --> H2["h2"]
    H2 --> H1["h1"]
    H1 --> X1["Premier token"]
```

This backpropagation through the time steps is called:

```txt
Backpropagation Through Time
```

or **BPTT**.

We can translate it as:

> backpropagation through time.

---

### Why do we talk about "time"?

In RNNs, the word **time** does not necessarily refer to real time.

It mainly refers to the position in the sequence.

For a sentence:

```txt
Le chat dort.
```

we have:

```txt
t = 1 → Le
t = 2 → chat
t = 3 → dort
t = 4 → .
```

Each token corresponds to a time step.

```mermaid
flowchart LR
    T1["t=1 : Le"] --> T2["t=2 : chat"]
    T2 --> T3["t=3 : dort"]
    T3 --> T4["t=4 : ."]
```

In a time series, this may correspond to actual time.

In a sentence, it simply corresponds to the order of tokens.

---

### The central problem

The problem arises when the sequence is long.

If an error at the end depends on information at the beginning, the gradient must traverse many steps.

Example:

```txt
Le chat que j’ai vu hier dans la rue près de la gare était noir.
```

The important relationship is:

```txt
Le chat → était noir
```

But between the two, the gradient must traverse many positions.

```mermaid
flowchart RL
    A["Erreur sur : était noir"] --> B["près de la gare"]
    B --> C["dans la rue"]
    C --> D["hier"]
    D --> E["que j’ai vu"]
    E --> F["Le chat"]
```

The longer the path, the more the signal can weaken.

---

### Definition of vanishing gradient

The **vanishing gradient** refers to the case where the gradient becomes extremely small during backpropagation.

In other words, the correction signal arrives almost zero at the early steps.

```mermaid
flowchart RL
    A["Erreur finale"] --> B["Gradient fort"]
    B --> C["Gradient moyen"]
    C --> D["Gradient faible"]
    D --> E["Gradient très faible"]
    E --> F["Gradient presque nul"]
```

Consequence:

> The early tokens receive very little correction, even if they are important for the final prediction.

The model thus learns poorly the long dependencies.

---

### Intuitive example

Imagine the model must learn this relationship:

```txt
Les clés ... sont
```

Full sentence:

```txt
Les clés que mon frère a laissées hier dans la voiture sont sur la table.
```

If the model incorrectly predicts:

```txt
Les clés ... est sur la table.
```

the correction must propagate back to:

```txt
Les clés
```

because this is the information that indicates the plural.

```mermaid
flowchart RL
    A["Erreur : est au lieu de sont"] --> B["voiture"]
    B --> C["hier"]
    C --> D["a laissées"]
    D --> E["mon frère"]
    E --> F["Les clés"]
```

But if the gradient vanishes before reaching `Les clés`, the model does not understand why it made a mistake.

It may then continue to make this type of error.

---

### Why does the gradient decrease?

To understand simply, we need to look at what happens in a chain of computations.

In an RNN, each state depends on the previous state:

$$h_t = f(h_{t-1}, x_t)$$

Therefore, to determine how a final error depends on an early state, we must apply the chain rule.

This produces a multiplication of several terms.

Schematically:

 $$
\frac{\partial L}{\partial h_1}

\frac{\partial L}{\partial h_T}
\times
\frac{\partial h_T}{\partial h_{T-1}}
\times
\frac{\partial h_{T-1}}{\partial h_{T-2}}
\times
\dots
\times
\frac{\partial h_2}{\partial h_1}
$$

This formula means:

> To correct the beginning of the sequence, the gradient must traverse all intermediate transformations.

If many factors are less than 1, the product becomes very small.

---

### Simple numerical example

Take a simplified example.

Suppose at each step, the gradient is multiplied by:

$$0.5$$

After 1 step:

$$0.5$$

After 2 steps:

$$0.5 \times 0.5 = 0.25$$

After 5 steps:

$$0.5^5 = 0.03125$$

After 10 steps:

$$0.5^{10} = 0.0009765625$$

After 20 steps:

$$0.5^{20} \approx 0.00000095$$

The signal becomes almost zero.

```mermaid
flowchart LR
    A["Gradient initial : 1"] --> B["×0.5 = 0.5"]
    B --> C["×0.5 = 0.25"]
    C --> D["×0.5 = 0.125"]
    D --> E["..."]
    E --> F["Presque 0"]
```

This is the fundamental intuition behind the vanishing gradient.

---

### The role of the activation function

In a classical RNN, we often have:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

The function (\tanh) transforms values to bring them between (-1) and (1).

```mermaid
flowchart LR
    A["Valeur quelconque"] --> B["tanh"]
    B --> C["Valeur entre -1 et 1"]
```

This is useful to stabilize activations.

But it can also cause problems.

When (\tanh) is saturated, its derivative becomes very small.

In other words, if the values are too large or too small, the function becomes almost flat.

An almost flat function yields an almost zero gradient.

```mermaid
flowchart TD
    A["Valeurs très positives ou très négatives"] --> B["tanh saturée"]
    B --> C["Dérivée faible"]
    C --> D["Gradient faible"]
    D --> E["Apprentissage difficile"]
```

---

### Consequence on Learning

The vanishing gradient does not mean the model can no longer learn anything.

It can still learn short-range relationships.

For example:

```txt
un chat noir
```

Here, `chat` and `noir` are close.

The gradient does not need to traverse many steps.

```mermaid
flowchart LR
    A["chat"] --> B["noir"]
```

But for a longer sentence:

```txt
Le chat que j’ai vu hier dans la rue près de la gare était noir.
```

the relationship is further away:

```txt
chat → noir
```

```mermaid
flowchart LR
    A["Le chat"] --> B["que j’ai vu"]
    B --> C["hier"]
    C --> D["dans la rue"]
    D --> E["près de la gare"]
    E --> F["était noir"]

    A -. "dépendance longue" .-> F
```

The model can therefore correctly learn some local regularities but fail to capture global dependencies.

---

### Vanishing Gradient and Short-Term Memory

The vanishing gradient gives classical RNNs an effective form of **short-term memory**.

Theoretically, an RNN can carry information over very long sequences.

But in practice, it mainly learns to exploit nearby information.

We can summarize this as:

```mermaid
flowchart TD
    A["RNN théorique"] --> B["Peut utiliser tout le passé"]
    C["RNN entraîné en pratique"] --> D["Utilise surtout le passé proche"]
    D --> E["Dépendances longues difficiles"]
```

This is an important distinction:

> The problem is not only what the architecture can theoretically represent, but what it can effectively learn.

---

### The Inverse Problem: Exploding Gradient

The gradient can also do the opposite: become too large.

This is the **exploding gradient** problem, or **exploding gradient**.

If, at each step, the gradient is multiplied by a factor greater than 1, it can grow very quickly.

For example:

$$2^{10} = 1024$$

$$2^{20} = 1,048,576$$

```mermaid
flowchart RL
    A["Erreur finale"] --> B["Gradient normal"]
    B --> C["Gradient grand"]
    C --> D["Gradient très grand"]
    D --> E["Instabilité numérique"]
```

In this case, weight updates become too large.

The model can become unstable, or even produce invalid numerical values.

---

### Gradient Clipping

To limit the exploding gradient, **gradient clipping** is often used.

The idea is simple:

> If the gradient becomes too large, we reduce it before updating the weights.

```mermaid
flowchart TD
    A["Gradient calculé"] --> B{"Gradient trop grand ?"}
    B -->|Oui| C["On limite sa norme"]
    B -->|Non| D["On le garde"]
    C --> E["Mise à jour des poids"]
    D --> E
```

Gradient clipping does not really solve the vanishing gradient.

It mainly helps against gradient explosion.

For the vanishing gradient, it is necessary to modify the architecture or the gradient paths.

---

---

### Attention as a Shorter Path for the Gradient

With attention, a token can directly look at another token.

This creates shorter paths between distant positions.

In a sentence like:

```txt
Le chat que j’ai vu hier dans la rue près de la gare était noir.
```

the token `noir` can directly attend to `chat`.

```mermaid
flowchart LR
    A["Le chat"] -. "attention directe" .-> F["était noir"]
    B["que j’ai vu"] --> C["hier"]
    C --> D["dans la rue"]
    D --> E["près de la gare"]
```

This does not mean the gradient problem is never an issue, but it significantly reduces reliance on a long temporal chain.

The path between important tokens can become much more direct.

---

### RNN vs. Transformer: Gradient Path

In an RNN, to connect token 1 to token 10, the signal passes through all intermediate steps:

```mermaid
flowchart LR
    A["Token 1"] --> B["Token 2"]
    B --> C["Token 3"]
    C --> D["..."]
    D --> E["Token 10"]
```

In a Transformer with self-attention, token 10 can directly access token 1:

```mermaid
flowchart LR
    A["Token 1"] -. "attention" .-> E["Token 10"]
```

This difference is a major motivation for the Transformer.

---

### Connection to "Attention Is All You Need"

The paper **Attention Is All You Need** proposes to completely remove recurrence.

This means we no longer need to propagate information solely in this way:

```txt
h1 → h2 → h3 → h4 → ... → hn
```

Instead, we build representations where each token can interact with others via attention.

```mermaid
flowchart TD
    A["RNN"] --> B["Chaîne temporelle"]
    B --> C["Gradient traverse de nombreuses étapes"]

    D["Transformer"] --> E["Self-attention"]
    E --> F["Relations directes entre positions"]
```

This is one of the reasons why Transformers have achieved better results on long sequences and more efficient training on parallel hardware.

---

### Attention: The Problem Is Not Fully Eliminated

It would be incorrect to say that Transformers no longer have any gradient problems.

Deep, large models can still encounter:

- stability issues;

- poorly conditioned gradients;

- optimization difficulties;

- problems related to depth;

- issues related to context length.


That's why Transformers also use:

- residual connections;
- normalization;
- appropriate initializations;
- optimizers like Adam;
- learning rate schedules;
- sometimes gradient clipping.

But they avoid a major limitation of RNNs:

> the requirement to transmit all information in a strictly sequential temporal chain.

---

---

## Chapter 7 — LSTM and GRU

---

### Why are classical RNNs insufficient?

Let's revisit the simplified formula of a classical RNN:

$$h_t = \tanh(W_x x_t + W_h h_{t-1} + b)$$

At each step, the new hidden state ($h_t$) depends on:
- the current token ($x_t$);
- the previous hidden state ($h_{t-1}$).

The problem is that this update is quite abrupt.

The previous state is transformed, combined with the new input, and then passed through an activation function.

```mermaid
flowchart LR
    A["Mémoire précédente h_(t-1)"] --> C["Transformation"]
    B["Entrée actuelle x_t"] --> C
    C --> D["tanh"]
    D --> E["Nouvelle mémoire h_t"]
```

The model has no explicit mechanism to say:

```txt
Cette information est très importante, il faut la garder longtemps.
```

or:

```txt
Cette information n’est plus utile, nous pouvons l’oublier.
```

Everything passes through the same update.

Therefore, LSTM and GRU introduce a central idea:

> We will add gates that control the flow of information.

---

### The idea of gates

A **gate**, in a recurrent network, is a mechanism that decides how much information should pass through.

We can imagine it like a faucet.

- If the gate value is close to 0, information is blocked.
- If the gate value is close to 1, information passes.
- If the gate value is intermediate, information passes partially.

Mathematically, a gate is often calculated using a sigmoid function:

$$\sigma(z) = \frac{1}{1 + e^{-z}}$$

This function returns a value between 0 and 1.

```mermaid
flowchart LR
    A["Information"] --> B{"Porte"}
    B -->|Valeur proche de 0| C["Information bloquée"]
    B -->|Valeur proche de 1| D["Information transmise"]
    B -->|Valeur intermédiaire| E["Information partiellement transmise"]
```

In LSTM and GRU, these gates are automatically learned during training.

The model thus learns to control its memory.

---

### General intuition of LSTM

LSTM stands for:

```txt
Long Short-Term Memory
```

In French, we could translate it as:

```txt
mémoire à long et court terme
```

The LSTM was designed to better preserve important information over long distances.

The central idea is to add a more stable memory called:

$$c_t$$

This memory is often referred to as the **cell state**.

We therefore have two main states:
- ($h_t$): the hidden state, used as the cell's output;
- ($c_t$): the cell state, which carries long-term memory.

```mermaid
flowchart TD
    A["Entrée x_t"] --> L["Cellule LSTM"]
    B["État caché précédent h_(t-1)"] --> L
    C["Mémoire précédente c_(t-1)"] --> L

    L --> D["Nouvel état caché h_t"]
    L --> E["Nouvelle mémoire c_t"]
```

The difference with a classical RNN is significant.

In a classical RNN, we mainly have:

$$h_t$$

In an LSTM, we have:

$$h_t \quad \text{and} \quad c_t$$

The LSTM thus separates more clearly:
- internal memory;
- the output exposed to the next step.

---

### Why add a cell memory?

In a classical RNN, memory is constantly recalculated.

In an LSTM, the cell memory ($c_t$) can be transmitted more directly from one step to the next.

```mermaid
flowchart LR
    C1["c_(t-1)"] --> C2["c_t"]
    C2 --> C3["c_(t+1)"]
    C3 --> C4["c_(t+2)"]
```

This more direct flow facilitates gradient passage.

In other words, important information can survive longer.

This doesn't make the model perfect, but it significantly improves the ability to learn long-range dependencies.

---

### The three main gates of LSTM

An LSTM primarily uses three gates:

1. the **forget gate**;
2. the **input gate**;
3. the **output gate**.

```mermaid
flowchart TD
    A["Entrée x_t"] --> L["Cellule LSTM"]
    B["h_(t-1)"] --> L
    C["c_(t-1)"] --> L

    L --> F["Porte d'oubli"]
    L --> I["Porte d'entrée"]
    L --> O["Porte de sortie"]

    F --> M["Mise à jour de la mémoire"]
    I --> M
    M --> O
    O --> H["h_t"]
```

These three gates answer three questions:

| Gate | Question asked |
|---|---|
| Forget gate | What should we remove from the old memory? |
| Input gate | What new information should we add? |
| Output gate | What part of the memory should we expose as output? |

---

### The forget gate

The **forget gate** decides which part of the old memory should be kept or removed.

It takes into account:
- the current input ($x_t$);
- the previous hidden state ($h_{t-1}$).

It produces a vector ($f_t$), whose values range between 0 and 1.

$$f_t = \sigma(W_f [h_{t-1}, x_t] + b_f)$$

where:
- ($f_t$) is the forget gate;

- (W_f) is a weight matrix;

- (b_f) is a bias;

- (\sigma) is the sigmoid function;

- ([h_{t-1}, x_t]) represents the concatenation of the previous state and the current input.

If a component of (f_t) is close to 0, the corresponding information is forgotten.

If it is close to 1, it is retained.

```mermaid
flowchart LR
    A["Ancienne mémoire c_(t-1)"] --> B{"Porte d'oubli f_t"}
    B -->|0| C["Oubli"]
    B -->|1| D["Conservation"]
    B -->|entre 0 et 1| E["Conservation partielle"]
```

Intuitive example:

If we read:

```txt
Marie habitait à Lille. Elle a ensuite déménagé à Toulouse.
```

When the model reads `Toulouse`, it can learn to reduce the importance of the old information `Lille` for the current residence.

---

### The Input Gate

The **input gate** decides which new information should be added to the memory.

It is generally associated with two calculations:

1. an input gate (i_t);

2. a candidate memory (\tilde{c}_t).

The input gate:

$$i_t = \sigma(W_i [h_{t-1}, x_t] + b_i)$$

The candidate memory:

$$\tilde{c}_t = \tanh(W_c [h_{t-1}, x_t] + b_c)$$

Then we decide which part of this candidate memory is added.

```mermaid
flowchart TD
    A["Entrée x_t et h_(t-1)"] --> B["Mémoire candidate c~_t"]
    A --> C["Porte d'entrée i_t"]
    B --> D["Nouvelle information possible"]
    C --> E["Quantité à ajouter"]
    D --> F["Ajout contrôlé à la mémoire"]
    E --> F
```

Intuitive example:

If the sentence introduces an important new entity:

```txt
Le contrat signé par l’entreprise prévoit une clause de confidentialité.
```

The model can learn to add to its memory:

```txt
entité importante = le contrat
```

---

### Memory Update in an LSTM

The new memory (c_t) combines:

1. the old memory, filtered by the forget gate;

2. the new candidate memory, filtered by the input gate.

The formula is:

$$c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$$

where (\odot) denotes element-wise multiplication.

We can read this formula as:

```txt
nouvelle mémoire =
ce que nous gardons de l’ancienne mémoire
+
ce que nous ajoutons comme nouvelle information
```

```mermaid
flowchart LR
    A["Ancienne mémoire c_(t-1)"] --> B["× porte d'oubli f_t"]
    C["Mémoire candidate c~_t"] --> D["× porte d'entrée i_t"]

    B --> E["Addition"]
    D --> E
    E --> F["Nouvelle mémoire c_t"]
```

This formula is the heart of the LSTM.

It allows the memory to be modified in a more controlled way than in a standard RNN.

---

### The Output Gate

The **output gate** decides which part of the internal memory should be exposed as the hidden state (h_t).

It is calculated as:

$$o_t = \sigma(W_o [h_{t-1}, x_t] + b_o)$$

Then the hidden state is:

$$h_t = o_t \odot \tanh(c_t)$$

In other words:

```txt
état caché =
partie visible de la mémoire interne
```

```mermaid
flowchart LR
    A["Mémoire c_t"] --> B["tanh"]
    B --> C["× porte de sortie o_t"]
    C --> D["État caché h_t"]
```

The LSTM can therefore keep information in its internal memory without necessarily exposing it entirely in the output at every step.

---

### Summary of LSTM Operation

We can summarize an LSTM cell as follows:

```mermaid
flowchart TD
    A["Entrée x_t"] --> L["Cellule LSTM"]
    B["État caché précédent h_(t-1)"] --> L
    C["Mémoire précédente c_(t-1)"] --> L

    L --> F["1. Porte d'oubli : quoi garder de c_(t-1) ?"]
    L --> I["2. Porte d'entrée : quoi ajouter ?"]
    L --> O["3. Porte de sortie : quoi exposer ?"]

    F --> M["Nouvelle mémoire c_t"]
    I --> M
    M --> O
    O --> H["Nouvel état caché h_t"]
```

The LSTM is therefore a recurrent cell with controlled memory.

We can view it as an improved version of the standard RNN, capable of better preserving certain information.

---

### Pedagogical Example: Subject-Verb Agreement

Consider the sentence:

```txt
Les clés que mon frère a laissées dans la voiture sont sur la table.
```

The model must remember that the main subject is:

```txt
Les clés
```

and that this subject is plural.

Later, when it reaches:

```txt
sont
```

it must use this information.

```mermaid
flowchart LR
    A["Les clés"] -. "information à conserver : pluriel" .-> F["sont"]
    B["mon frère"] --> C["a laissées"]
    C --> D["dans la voiture"]
    D --> F
```

In a standard RNN, the signal that the subject is plural (`pluriel`) may grow weaker.

In an LSTM, the cell memory can learn to preserve this information for longer.

```mermaid
flowchart LR
    A["Les clés : pluriel"] --> B["Mémoire LSTM"]
    B --> C["mots intermédiaires"]
    C --> D["Mémoire encore disponible"]
    D --> E["sont"]
```

---

### Pedagogical Example: Subject Change

Now consider:

```txt
Pierre vivait à Lille. Après ses études, il a déménagé à Lyon.
```

At the beginning, the memory may contain:

```txt
Pierre → ville actuelle : Lille
```

Then, when we read:

```txt
a déménagé à Lyon
```

the model must update this information.

```mermaid
flowchart TD
    A["Pierre vivait à Lille"] --> B["Mémoire : ville = Lille"]
    B --> C["a déménagé à Lyon"]
    C --> D["Porte d'oubli : réduire Lille"]
    C --> E["Porte d'entrée : ajouter Lyon"]
    D --> F["Mémoire mise à jour"]
    E --> F
    F --> G["ville actuelle = Lyon"]
```

The LSTM enables this kind of controlled update.

---

### GRUs: Another Improvement

**GRUs**, or **Gated Recurrent Units**, are another recurrent architecture with gates.

They pursue the same general goal as LSTMs:

> better control the flow of information over time.

But they are simpler.

A GRU does not have a separate cell memory (c_t).

It uses only a hidden state (h_t), but with control gates.

```mermaid
flowchart TD
    A["Entrée x_t"] --> G["Cellule GRU"]
    B["État précédent h_(t-1)"] --> G

    G --> C["Porte de mise à jour"]
    G --> D["Porte de réinitialisation"]
    G --> E["Nouvel état h_t"]
```

This architecture is often lighter than the LSTM.

---

### The Two Main Gates of a GRU

A GRU primarily uses two gates:

| Gate | Role |
|---|---|
| Update gate | decides how much of the old state to retain |
| Reset gate | decides how much of the old state to use for calculating new information |

These gates are:

- the update gate (z_t);

- the reset gate (r_t).

---

### The GRU Update Gate

The update gate (z_t) decides to what extent we retain the previous hidden state.

$$z_t = \sigma(W_z [h_{t-1}, x_t])$$

If (z_t) is close to 1, we retain much of the previous state.

If (z_t) is close to 0, we replace more of the previous state with new information.

```mermaid
flowchart LR
    A["Ancien état h_(t-1)"] --> B{"Porte de mise à jour z_t"}
    B -->|proche de 1| C["On conserve l'ancien état"]
    B -->|proche de 0| D["On accepte davantage la nouvelle information"]
```

This gate plays a role similar to the combination of the forget gate and the input gate in an LSTM.

---

### The GRU Reset Gate

The reset gate (r_t) decides how much of the previous state should be used to compute the candidate memory.

$$r_t = \sigma(W_r [h_{t-1}, x_t])$$

If (r_t) is close to 0, the model largely ignores the previous context when computing new information.

If (r_t) is close to 1, it strongly uses the previous context.

```mermaid
flowchart LR
    A["Ancien état h_(t-1)"] --> B{"Porte de réinitialisation r_t"}
    B -->|proche de 0| C["Ancien contexte ignoré"]
    B -->|proche de 1| D["Ancien contexte utilisé"]
```

This allows the GRU to decide when to almost start from scratch, for example when a new sentence segment or topic begins.

---

### State Update in a GRU

The GRU first computes a candidate memory (\tilde{h}_t):

$$\tilde{h}_t = \tanh(W [r_t \odot h_{t-1}, x_t])$$

Then it combines the previous state and the new candidate state:

$$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$

According to conventions, you may sometimes find a reversed formula regarding the role of (z_t), but the idea remains the same:

> The GRU learns to mix old memory and new information.

```mermaid
flowchart LR
    A["Ancien état h_(t-1)"] --> B["Conservation contrôlée"]
    C["État candidat h~_t"] --> D["Ajout contrôlé"]
    B --> E["Nouvel état h_t"]
    D --> E
```

The GRU is therefore simpler than the LSTM, but it retains the fundamental idea of gates.

---

### LSTM versus GRU

We can compare the two architectures.

| Criterion | LSTM | GRU |
|---|---|---|
| Separate memory | Yes, (c_t) and (h_t) | No, primarily (h_t) |
| Number of gates | 3 main | 2 main |
| Complexity | Higher | More compact |
| Computational cost | Higher | Often lower |
| Memory capacity | Very good | Very good in many cases |
| Historical usage | Very widely used in NLP, speech, time series | Also widely used, often simpler |

There is no absolute winner.

The choice depends on:

- the task;

- the size of the dataset;

- the acceptable cost;

- the length of sequences;

- the overall architecture.

---

### Why Gates Help Against Vanishing Gradients?

Gates help because they create more controlled paths for information and gradients.

In a standard RNN, the state is transformed at each step by a nonlinear function.

In an LSTM, part of the memory can be transmitted more directly.

```mermaid
flowchart TD
    A["RNN classique"] --> B["Mémoire transformée à chaque étape"]
    B --> C["Gradient peut disparaître rapidement"]

    D["LSTM / GRU"] --> E["Mémoire contrôlée par portes"]
    E --> F["Information mieux conservée"]
    F --> G["Dépendances longues mieux apprises"]
```

The idea is not that gradients never vanish.

The idea is that the architecture makes it easier to preserve important information.

---

### Comparative Example: RNN / LSTM

Consider the sentence:

```txt
La maison que les ouvriers ont rénovée pendant l’été est magnifique.
```

The important relationship is:

```txt
La maison → est magnifique
```

### With a standard RNN

```mermaid
flowchart LR
    A["La maison"] --> B["que"]
    B --> C["les ouvriers"]
    C --> D["ont rénovée"]
    D --> E["pendant l’été"]
    E --> F["est magnifique"]

    A -. "information fragile" .-> F
```

The model may gradually lose track of the subject, `La maison` (“the house”).

### With an LSTM

```mermaid
flowchart LR
    A["La maison"] --> B["Mémoire LSTM"]
    B --> C["mots intermédiaires"]
    C --> D["Mémoire conservée"]
    D --> E["est magnifique"]
```

Thanks to the gates, the model can better preserve the main information.

---

### LSTM and GRU in Seq2Seq Models

Before Transformers, LSTM and GRU were widely used in **Seq2Seq** models.

An encoder reads the source sentence.

A decoder produces the target sentence.

```mermaid
flowchart LR
    A["Phrase source"] --> B["Encodeur LSTM / GRU"]
    B --> C["Représentation de contexte"]
    C --> D["Décodeur LSTM / GRU"]
    D --> E["Phrase cible"]
```

Example:

```txt
Source : I love machine learning.
Cible  : J’aime l’apprentissage automatique.
```

LSTM and GRU achieved better results than standard RNNs, particularly because they handled long sequences more effectively.

However, they still faced the problem of the **single context vector**.

---

### LSTM, GRU, and Attention

Attention was first added to recurrent models.

The idea was to allow the decoder to directly look at the encoder's states.

```mermaid
flowchart LR
    A["Phrase source"] --> B["Encodeur LSTM"]
    B --> C["États cachés h1, h2, h3, ..."]
    C --> D["Mécanisme d'attention"]
    D --> E["Décodeur LSTM"]
    E --> F["Phrase cible"]
```

This greatly improved Seq2Seq models.

The decoder was no longer forced to rely solely on a single context vector.

At each step, it could select the relevant parts of the source sentence.

```mermaid
flowchart TD
    A["États encodeur"] --> B["Attention"]
    C["État courant du décodeur"] --> B
    B --> D["Contexte dynamique"]
    D --> E["Prédiction du prochain token"]
```

This RNN + attention combination directly paves the way for the Transformer.

---

### The remaining fundamental limitation: sequential processing

Even with LSTM or GRU, the model remains recurrent.

This means that to compute the state (h_t), we must know (h_{t-1}).

Therefore:

$$h_1 \rightarrow h_2 \rightarrow h_3 \rightarrow \dots \rightarrow h_t$$

```mermaid
flowchart LR
    H1["h1"] --> H2["h2"]
    H2 --> H3["h3"]
    H3 --> H4["h4"]
    H4 --> H5["..."]
    H5 --> HT["h_t"]
```

We cannot easily compute all states in parallel.

This is a very important limitation when we want to train large models on massive corpora.

---

### Why sequential processing limits scalability?

GPUs and TPUs are highly efficient when they can perform many operations in parallel.

But LSTM and GRU impose strong temporal dependencies.

To compute (h_{50}), we must have already computed:

```txt
h1, h2, h3, ..., h49
```

This creates a form of waiting.

```mermaid
flowchart TD
    A["GPU / TPU"] --> B["Très efficace pour calculs parallèles"]
    C["LSTM / GRU"] --> D["Calcul séquentiel étape par étape"]
    D --> E["Parallélisation limitée"]
    E --> F["Passage à l'échelle plus difficile"]
```

Even if the internal calculations of a cell can be parallelized, the dependency between steps remains a bottleneck.

---

### Comparison with attention

Attention proposes another approach.

Instead of passing information token by token, we directly compute the relationships between tokens.

```mermaid
flowchart TD
    A["Token 1"] <--> B["Token 2"]
    A <--> C["Token 3"]
    A <--> D["Token 4"]
    B <--> C
    B <--> D
    C <--> D
```

This allows for much stronger parallelization during training.

All tokens in a sequence can be projected simultaneously, then compared via matrix operations.

This is exactly the type of operations GPUs excel at.

---

### Why LSTM and GRU remain historically important?

Even though Transformers now dominate many NLP tasks, LSTM and GRU remain important to understand.

They represent a major step in the history of sequential architectures.

They showed that memory must be explicitly controlled.

They also laid the groundwork for several ideas later adopted:

- importance of gradient paths;
- control of information flow;
- handling of long dependencies;
- sequence modeling;
- encoder-decoder architectures;
- autoregressive generation.

```mermaid
flowchart LR
    A["RNN"] --> B["LSTM / GRU"]
    B --> C["Seq2Seq"]
    C --> D["Seq2Seq + Attention"]
    D --> E["Transformer"]
```

We should therefore not view them as outdated, uninteresting architectures.

We should see them as an essential step to understand why Transformers represented a breakthrough.

---

### Are LSTM and GRU still used?

Yes, even though Transformers have become dominant in many language tasks.

LSTM and GRU can still be useful when:

- data size is moderate;
- sequences are not too long;
- computational cost must remain low;
- we work on simple time series;
- we need a lighter model;
- we don't have heavy infrastructure;
- we want an embedded or fast model.

In some contexts, a well-designed LSTM may be more appropriate than an overly expensive Transformer.

But for large-scale NLP, modern translation, LLMs, and multimodal models, Transformers have become the dominant architecture.

---

---

## Chapter 8 — Variable Lengths, Bidirectionality, and Hybrid Architectures

---

### Padding

In a batch, sequences often have different lengths.

```text
A B C D E
F G H <pad> <pad>
I J K L <pad>
```

Padding allows us to obtain a rectangular tensor.

### Why padding causes problems

If the model treats `<pad>` as real data:

- final state distorted;
- loss distorted;
- unnecessary computation.

### Packed sequences in PyTorch

PyTorch offers:

```python
from torch.nn.utils.rnn import pack_padded_sequence

packed = pack_padded_sequence(
    embeddings,
    lengths.cpu(),
    batch_first=True,
    enforce_sorted=False,
)

output, hidden = lstm(packed)
```

Then:

```python
from torch.nn.utils.rnn import pad_packed_sequence

output, lengths = pad_packed_sequence(output, batch_first=True)
```

### Masking the loss

For a token-by-token problem, we often need to ignore padding:

```python
loss_fn = nn.CrossEntropyLoss(ignore_index=PAD_ID)
```

### Correct final state

With padded sequences, `output[:, -1]` is not necessarily the last valid state.

Solutions:

- packed sequences;
- using `h_n` correctly;
- indexing with lengths;
- aggregating with a mask.

---

---

### Bidirectional RNN

A BiRNN reads:

```text
→ sens avant
← sens arrière
```

Then combine the representations.

```python
lstm = nn.LSTM(
    input_size=128,
    hidden_size=256,
    batch_first=True,
    bidirectional=True,
)
```

The output typically has a dimension of `2 * hidden_size`.

> [!warning]
> A bidirectional model uses the future of the sequence. It is therefore not causal and is not suitable as-is for strictly real-time prediction.

### Multi-layer RNN

```python
lstm = nn.LSTM(
    input_size=128,
    hidden_size=256,
    num_layers=3,
    dropout=0.2,
    batch_first=True,
)
```

In PyTorch, the built-in `dropout` is applied between layers when `num_layers > 1`, not as universal recurrent dropout on each temporal transition.

### CNN + RNN

Classic architecture for local sequences + context:

```text
Conv1D → features locales → LSTM/GRU → sortie
```

Historical examples:

- audio;
- OCR;
- time series;
- gesture recognition.

### CNN + attention

A CNN can extract visual features and then pass them to an attention mechanism.

Conversely, a Transformer can also contain convolutions.

The boundaries between families are therefore less rigid than a catalog of architectures might suggest.

---

---

## Chapter 9 — Seq2Seq and attention

---

### Why do we need Seq2Seq?

Some tasks do not consist of producing a single response from a sequence.

For example, in a sentiment classification task, we have:

```txt
Entrée : Ce film est excellent.
Sortie : positif
```

The output is a single label.

But in a translation task, we have:

```txt
Entrée : I love machine learning.
Sortie : J’aime l’apprentissage automatique.
```

The output is itself a sequence.

We must therefore transform one sequence into another.

This is precisely the **sequence-to-sequence** problem.

```mermaid
flowchart LR
    A["Séquence d'entrée"] --> B["Modèle Seq2Seq"]
    B --> C["Séquence de sortie"]
```

We are not simply trying to classify a sentence.

We are trying to generate a new sentence.

---

### Examples of Seq2Seq tasks

Seq2Seq models can be used for many tasks.

|Task|Source sequence|Target sequence|
|---|---|---|
|Translation|`I love cats.`|`J’aime les chats.`|
|Summarization|Long article|Short summary|
|Dialogue|User message|System response|
|Transcription|Audio signal|Text|
|Grammar correction|Incorrect sentence|Corrected sentence|
|Code generation|Natural language description|Code|
|Paraphrasing|Original sentence|Rephrased sentence|

The common thread is always the same:

> We have a sequential input and must produce a sequential output.

---

### The general principle of a Seq2Seq model

Before Transformers, a very common architecture for machine translation was the **sequence-to-sequence** model, or **Seq2Seq**.

The idea is simple:

- an encoder reads the source sentence;
- it produces a representation;
- a decoder generates the target sentence.

For example:

```txt
Source : I love machine learning.
Cible  : J'aime l'apprentissage automatique.
```

```mermaid
flowchart LR
    A["Phrase source"] --> B["Encodeur RNN"]
    B --> C["Vecteur de contexte"]
    C --> D["Décodeur RNN"]
    D --> E["Phrase cible"]
```

The problem is that the entire source sentence must be compressed into a single context vector.

For a short sentence, this can work.

For a long sentence, it is much more difficult.

---

### The encoder

The encoder is usually an RNN, LSTM, or GRU.

Its role is to read the source sentence token by token.

Take the source sentence:

```txt
I love machine learning.
```

After tokenization, we can obtain:

```txt
["I", "love", "machine", "learning", "."]
```

The encoder then reads:

```txt
I → love → machine → learning → .
```

At each step, it updates its hidden state.

```mermaid
flowchart LR
    X1["I"] --> E1["Encoder RNN"]
    E1 --> E2["Encoder RNN"]
    X2["love"] --> E2
    E2 --> E3["Encoder RNN"]
    X3["machine"] --> E3
    E3 --> E4["Encoder RNN"]
    X4["learning"] --> E4
    E4 --> C["Vecteur de contexte"]
```

The final hidden state is often used as a summary of the entire source sentence.

We call it the **context vector**.

---

### The context vector

The context vector is the representation produced by the encoder after reading the entire source sequence.

We can think of it as a numerical summary of the sentence.

```mermaid
flowchart TD
    A["Phrase source complète"] --> B["Encodeur"]
    B --> C["Vecteur de contexte"]
    C --> D["Résumé numérique de la phrase"]
```

For example, for:

```txt
I love machine learning.
```

the context vector must implicitly contain:

- the subject: `I`;
- the verb: `love`;
- the object: `machine learning`;
- the overall meaning: a positive appreciation or preference;
- the necessary information to produce the French translation.

But this vector is not directly readable by a human.

It is a learned numerical vector.

---

### The decoder

The decoder is also often an RNN, LSTM, or GRU.

Its role is to produce the target sentence, token by token.

For the target:

```txt
J'aime l'apprentissage automatique.
```

The decoder generates, for example:

```txt
J' → aime → l' → apprentissage → automatique → .
```

```mermaid
flowchart LR
    C["Vecteur de contexte"] --> D1["Decoder RNN"]
    D1 --> Y1["J'"]
    D1 --> D2["Decoder RNN"]
    D2 --> Y2["aime"]
    D2 --> D3["Decoder RNN"]
    D3 --> Y3["l'apprentissage"]
    D3 --> D4["Decoder RNN"]
    D4 --> Y4["automatique"]
```

At each step, the decoder uses:

- its previous state;

- the previously generated token;

- the context vector provided by the encoder.

---

### Token-by-token generation

The decoder generates the output in an autoregressive manner.

This means that each generated token depends on the previous tokens.

For example:

```txt
Début → J'
J' → aime
J' aime → l'
J' aime l' → apprentissage
J' aime l'apprentissage → automatique
```

```mermaid
flowchart LR
    A["<bos>"] --> B["J'"]
    B --> C["aime"]
    C --> D["l'apprentissage"]
    D --> E["automatique"]
    E --> F["<eos>"]
```

We often use two special tokens:

- `<bos>`: beginning of sequence;

- `<eos>`: end of sequence.

The decoder starts with `<bos>` and stops when it produces `<eos>`.

---

### Full example: translation

Consider the example:

```txt
Source : I love machine learning.
Cible  : J'aime l'apprentissage automatique.
```

The model operates in two main phases.

#### Encoding phase

The encoder reads the source sentence:

```txt
I → love → machine → learning → .
```

and produces a context vector.

```mermaid
flowchart LR
    A["I"] --> B["love"]
    B --> C["machine"]
    C --> D["learning"]
    D --> E["."]
    E --> F["Vecteur de contexte"]
```

#### Decoding phase

The decoder uses this vector to generate the target sentence:

```txt
J' → aime → l'apprentissage → automatique → .
```

```mermaid
flowchart LR
    A["Vecteur de contexte"] --> B["J'"]
    B --> C["aime"]
    C --> D["l'apprentissage"]
    D --> E["automatique"]
    E --> F["."]
```

Thus, the model learns a mapping between two sequences.

---

### Detailed overall architecture

We can represent the complete Seq2Seq model as follows:

```mermaid
flowchart LR
    subgraph Encoder["Encodeur"]
        X1["x1"] --> H1["h1"]
        H1 --> H2["h2"]
        X2["x2"] --> H2
        H2 --> H3["h3"]
        X3["x3"] --> H3
        H3 --> C["Contexte"]
    end

    subgraph Decoder["Décodeur"]
        C --> S0["s0"]
        S0 --> S1["s1"]
        Y0["<bos>"] --> S1
        S1 --> Y1["y1"]

        S1 --> S2["s2"]
        Y1 --> S2
        S2 --> Y2["y2"]

        S2 --> S3["s3"]
        Y2 --> S3
        S3 --> Y3["y3"]
    end
```

Here:

- (x_1, x_2, x_3) are the source tokens;

- (h_1, h_2, h_3) are the encoder states;

- (C) is the context vector;

- (s_1, s_2, s_3) are the decoder states;

- (y_1, y_2, y_3) are the generated tokens.

---

### Simple formalization

Let a source sequence be:

$$X = (x_1, x_2, \dots, x_n)$$

and a target sequence:

$$Y = (y_1, y_2, \dots, y_m)$$

The encoder produces a representation:

$$C = Encoder(X)$$

The decoder then generates:

$$P(Y|X)$$

that is, the probability of the target sequence given the source sequence.

We can decompose this probability token by token:

$$P(Y|X) = \prod_{t=1}^{m} P(y_t | y_1, \dots, y_{t-1}, C)$$

This means:

> At each step, the decoder predicts the next token based on the already generated tokens and the source context.

---

### Teacher forcing

During training, we often use a technique called **teacher forcing**.

The idea is:

> Instead of giving the decoder its own previous prediction, we provide it with the true previous token.

For example, for the target:

```txt
J'aime l'apprentissage automatique.
```

During training, the model receives:

```txt
Entrée décodeur : <bos> J'aime l'apprentissage automatique
Cible attendue  : J'aime l'apprentissage automatique <eos>
```

```mermaid
flowchart TD
    A["Phrase cible réelle décalée"] --> B["Décodeur"]
    C["Vecteur de contexte"] --> B
    B --> D["Prédictions"]
    E["Phrase cible réelle"] --> F["Loss"]
    D --> F
```

Teacher forcing makes training more stable and faster, as the decoder receives correct inputs during learning.

---

### Difference between training and inference

It is important to distinguish two moments.

#### During training

We know the correct answer.

We can therefore provide the decoder with the true previous tokens.

```mermaid
flowchart LR
    A["<bos>"] --> B["Décodeur prédit J'"]
    C["vrai token J'"] --> D["Décodeur prédit aime"]
    E["vrai token aime"] --> F["Décodeur prédit apprentissage"]
```

#### During inference

We do not know the target sentence.

The model must use its own previous predictions.

```mermaid
flowchart LR
    A["<bos>"] --> B["prédit J'"]
    B --> C["prédit aime"]
    C --> D["prédit l'apprentissage"]
    D --> E["prédit automatique"]
```

This can cause a problem: if the model makes an early error, it can influence all subsequent predictions.

---

### Accumulated error during generation

Suppose the model must translate:

```txt
I love machine learning.
```

The correct output is:

```txt
J'aime l'apprentissage automatique.
```

But if the model starts by generating:

```txt
Je déteste
```

then the rest may be strongly influenced by this incorrect prediction.

```mermaid
flowchart TD
    A["Erreur au début"] --> B["Mauvais contexte généré"]
    B --> C["Prédictions suivantes perturbées"]
    C --> D["Sortie finale dégradée"]
```

This is a common difficulty with autoregressive generative models.

---

### Beam search

To improve generation, we often use a strategy called **beam search**.

Instead of keeping only the most probable token at each step, we keep multiple hypotheses.

For example, with a beam size of 3, we keep the top 3 partial sequences.

```mermaid
flowchart TD
    A["<bos>"] --> B1["Hypothèse 1"]
    A --> B2["Hypothèse 2"]
    A --> B3["Hypothèse 3"]

    B1 --> C1["Suite 1.1"]
    B1 --> C2["Suite 1.2"]

    B2 --> C3["Suite 2.1"]
    B2 --> C4["Suite 2.2"]

    B3 --> C5["Suite 3.1"]
    B3 --> C6["Suite 3.2"]

    C1 --> D["On garde les meilleures"]
    C2 --> D
    C3 --> D
    C4 --> D
    C5 --> D
    C6 --> D
```

This sometimes helps avoid choosing a poor sequence too early.

However, beam search also increases the generation cost.

---

### The problem of the single context vector

The major issue with early Seq2Seq models is the single context vector.

The encoder reads the entire source sentence and compresses it into a single vector (C).

```mermaid
flowchart LR
    A["Phrase source complète"] --> B["Encodeur"]
    B --> C["Un seul vecteur C"]
    C --> D["Décodeur"]
```

This vector must contain all the necessary information for generating the target sentence.

For a short sentence, this can work.

Example:

```txt
I sleep.
Je dors.
```

But for a long sentence, it becomes much more difficult.

---

### Long Sentence Example

Take the following sentence:

```txt
Although the committee had initially rejected the proposal, it later accepted a revised version after several months of discussion.
```

A French translation might be:

```txt
Bien que le comité ait initialement rejeté la proposition, il a ensuite accepté une version révisée après plusieurs mois de discussion.
```

The model must retain:

- the logical connector `Although`;

- the subject `the committee`;

- the initial action `had rejected`;

- the object `the proposal`;

- the contrast with `later accepted`;

- the final object `a revised version`;

- the temporal complement `after several months of discussion`.


Compressing all of this into a single fixed vector is difficult.

```mermaid
flowchart LR
    A["Phrase longue et riche"] --> B["Encodeur RNN"]
    B --> C["Vecteur unique de taille fixe"]
    C --> D["Décodeur"]
    D --> E["Traduction complète"]
```

The context vector becomes an **information bottleneck**.

---

### Information Bottleneck

An information bottleneck occurs when a large amount of information must pass through a too limited representation.

Here, the entire source sentence must pass through a single vector.

```mermaid
flowchart TD
    A["Beaucoup d'informations source"] --> B["Vecteur de contexte unique"]
    B --> C["Peu d'espace pour tout encoder"]
    C --> D["Perte d'information possible"]
```

We can make a simple analogy.

It's like asking someone to summarize a long scientific article into a single sentence, then reconstruct the full article from that sentence.

For short information, this can work.

For complex information, it's insufficient.

---

---

### The Idea That Partially Solves the Problem

The problem is:

> Why force the decoder to use a single context vector?

Instead, we could give the decoder access to all the encoder's states.

The encoder would no longer produce just:

```txt
un seul vecteur final
```

but a sequence of states:

```txt
h1, h2, h3, ..., hn
```

```mermaid
flowchart LR
    A["Phrase source"] --> B["Encodeur"]
    B --> H1["h1"]
    B --> H2["h2"]
    B --> H3["h3"]
    B --> HN["hn"]

    H1 --> D["Décodeur avec attention"]
    H2 --> D
    H3 --> D
    HN --> D
```

At each step, the decoder could choose the most useful source states.

This is precisely the idea behind attention.

---

### Before Attention: Fixed Context

In classical Seq2Seq, the context is fixed.

The same vector (C) is used to generate the entire target sentence.

```mermaid
flowchart TD
    C["Vecteur de contexte unique"] --> Y1["Générer y1"]
    C --> Y2["Générer y2"]
    C --> Y3["Générer y3"]
    C --> Y4["Générer y4"]
```

But not all target words need the same information.

When translating:

```txt
The black cat sleeps.
```

To generate `chat`, we mainly need `cat`.

To generate `noir`, we mainly need `black`.

To generate `dort`, we mainly need `sleeps`.

A fixed context is therefore too rigid.

---

### With Attention: Dynamic Context

With attention, the decoder can build a different context at each step.

```mermaid
flowchart TD
    H1["État source : The"] --> A1["Attention étape 1"]
    H2["État source : black"] --> A1
    H3["État source : cat"] --> A1
    H4["État source : sleeps"] --> A1

    H1 --> A2["Attention étape 2"]
    H2 --> A2
    H3 --> A2
    H4 --> A2

    A1 --> Y1["Générer : Le"]
    A2 --> Y2["Générer : chat / noir / dort"]
```

The context thus becomes dynamic.

It depends on:

- the source sentence;

- the encoder's states;

- the current state of the decoder;

- the token we are currently generating.


This idea will be explored in the next chapter.

---

### Seq2Seq and Neural Machine Translation

Seq2Seq models marked a major step in neural machine translation.

Before them, many translation systems used statistical approaches with explicit alignments.

With Seq2Seq, we directly learn a transformation function between sequences.

```mermaid
flowchart LR
    A["Traduction statistique"] --> B["Alignements et règles probabilistes"]
    C["Seq2Seq neuronal"] --> D["Représentations apprises de bout en bout"]
```

The advantage is that the model can learn continuous representations and generalize from many examples.

But without attention, the model remains limited by compression into a single vector.

---

### Seq2Seq with LSTM or GRU

In practice, Seq2Seq models often used LSTM or GRU instead of simple RNNs.

Why?

Because LSTM and GRU handle long dependencies and vanishing gradients better.

```mermaid
flowchart LR
    A["Seq2Seq avec RNN simple"] --> B["Mémoire limitée"]
    B --> C["Seq2Seq avec LSTM / GRU"]
    C --> D["Meilleure mémoire"]
    D --> E["Meilleure traduction"]
```

But even with LSTM or GRU, the problem of the single context vector remains significant.

---

### Bidirectional Encoder

In some Seq2Seq models, the encoder is bidirectional.

This means it reads the source sentence:

- from left to right;

- from right to left.

```mermaid
flowchart LR
    A["x1"] --> B["x2"] --> C["x3"] --> D["x4"]
    D --> E["backward"]
    C --> E
    B --> E
    A --> E

    A --> F["forward"]
    B --> F
    C --> F
    D --> F
```

This allows each source position to have a left and right context.

It is very useful for understanding the source sentence.

However, the decoder always generates the target sentence sequentially.

---

### Seq2Seq and Automatic Summarization

Seq2Seq models are not only used for translation.

They can also produce a summary.

Example:

```txt
Entrée : long article
Sortie : résumé court
```

```mermaid
flowchart LR
    A["Article long"] --> B["Encodeur"]
    B --> C["Vecteur de contexte"]
    C --> D["Décodeur"]
    D --> E["Résumé"]
```

But here again, the problem of the single context becomes even stronger.

Summarizing a long article from a single vector is very difficult.

This explains why attention has become indispensable for these tasks.

---

### Seq2Seq and Dialogue

A Seq2Seq model can also be used to generate a response in a dialogue.

Example:

```txt
Utilisateur : Bonjour, comment allez-vous ?
Modèle      : Je vais bien, merci.
```

```mermaid
flowchart LR
    A["Message utilisateur"] --> B["Encodeur"]
    B --> C["Contexte"]
    C --> D["Décodeur"]
    D --> E["Réponse générée"]
```

However, a dialogue often requires maintaining broader information:

- previous context;
- user intent;
- topic discussed;
- constraints;
- potential memory.

Simple Seq2Seq models were therefore limited for long conversations.

---

### Main Limitations of Traditional Seq2Seq Models

We can summarize the limitations as follows:

#### Single Context Vector

The entire source sentence is compressed into a single vector.

This is the main problem.

#### Long Dependencies

Long sentences remain difficult, even with LSTM or GRU.

#### Sequential Processing

The encoder and decoder often remain recurrent.

Thus, parallelization remains limited.

#### Autoregressive Generation

The decoder generates token by token.

Errors can accumulate.

#### Alignment Difficulty

The model must implicitly learn which source words correspond to target words.

Without attention, this alignment is difficult.

```mermaid
flowchart TD
    A["Seq2Seq classique"] --> B["Contexte unique"]
    A --> C["RNN / LSTM / GRU"]
    A --> D["Génération séquentielle"]
    A --> E["Alignement difficile"]

    B --> F["Phrases longues difficiles"]
    C --> G["Parallélisation limitée"]
    D --> H["Erreurs accumulées"]
    E --> I["Traduction moins précise"]
```

---

---

# Part III — Modern Practice and Architecture Choices

---

## Chapter 10 — When to Use CNN and RNN in 2026?

---

### CNN: Typical Use Cases

#### CNN: Strong Candidates

- embedded vision;
- classification with limited budget;
- 1D signal processing;
- segmentation;
- local features;
- edge/mobile;
- hybrid systems.

#### Compared to Other Families

- very large vision models;
- multimodal tasks;
- complex global dependencies.

### RNN/LSTM/GRU: Typical Use Cases

#### RNN: Strong Candidates

- sensor streams;
- time series;
- streaming;
- compact state to update in O(1) per step;
- constrained devices;
- small sequence models.

#### Less Natural

- massive pre-training on text requiring extreme parallelism;
- global access to all positions at each layer.

### xLSTM

xLSTM (2024) research revisits LSTM with:

- exponential gating;
- new memory structures;
- large-scale residual blocks.

This shows that research on recurrence is not stagnant.

> [!note]
> xLSTM is a distinct research family from classic `nn.LSTM`. Do not automatically replace an LSTM with xLSTM without evaluating implementation, maturity, and cost.

### State Space Models

Modern state space models (e.g., the Mamba family) offer another way to handle long sequences with different costs compared to global attention and traditional RNNs.

Important lesson:

```text
RNN vs Transformer
```

is no longer the only relevant comparison.

### Decision Table

| Need | First Family to Test |
|---|---|
| Edge/mobile image | Lightweight CNN |
| Standard vision classification | Pretrained CNN or ViT depending on constraints |
| Local temporal signal | Conv1D/TCN |
| Streaming with compact state | GRU/LSTM/RNN or SSM |
| Massively pre-trained text | Modern Transformers/SSM |
| Sequence + local patterns | CNN + RNN/attention |
| Very little data | Architecture with strong inductive bias + transfer |

---

---

## Chapter 11 — Modern PyTorch Patterns

---

### Small CNN

```python
import torch
from torch import nn


class SmallCNN(nn.Module):
    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 32, 3, padding=1, bias=False),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2),
            nn.Conv2d(32, 64, 3, padding=1, bias=False),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2),
            nn.Conv2d(64, 128, 3, padding=1, bias=False),
            nn.BatchNorm2d(128),
            nn.ReLU(inplace=True),
            nn.AdaptiveAvgPool2d(1),
        )
        self.classifier = nn.Linear(128, num_classes)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.features(x)
        x = torch.flatten(x, 1)
        return self.classifier(x)
```

### Check Shapes

```python
model = SmallCNN()
x = torch.randn(8, 3, 64, 64)
y = model(x)
print(y.shape)  # (8, 10)
```

Adding this type of test before training avoids many errors.

### GRU Classifier

```python
import torch
from torch import nn


class GRUClassifier(nn.Module):
    def __init__(
        self,
        input_size: int,
        hidden_size: int,
        num_classes: int,
    ):
        super().__init__()
        self.gru = nn.GRU(
            input_size=input_size,
            hidden_size=hidden_size,
            batch_first=True,
        )
        self.head = nn.Linear(hidden_size, num_classes)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        _, h_n = self.gru(x)
        last_hidden = h_n[-1]
        return self.head(last_hidden)
```

### Bidirectional GRU

```python
self.gru = nn.GRU(
    input_size=input_size,
    hidden_size=hidden_size,
    batch_first=True,
    bidirectional=True,
)
self.head = nn.Linear(2 * hidden_size, num_classes)
```

Be careful with the shape of `h_n`:

```text
(num_layers * num_directions, batch, hidden_size)
```

### Initialize the state or let PyTorch do it?

If `h_0`/`c_0` are not provided, PyTorch uses zeros.

Therefore, it is not necessary to manually recreate zero tensors in each `forward()` unless a specific need arises.

### Do not detach the state without understanding why

```python
hidden = hidden.detach()
```

is useful for TBPTT or streaming, but it cuts off the gradient graph.

Doing it systematically can prevent learning of desired dependencies.

### Train vs eval

```python
model.train()
```

for training.

```python
model.eval()
with torch.inference_mode():
    logits = model(x)
```

for evaluation.

See [[Pytorch]] for complete training loops, AMP, compilation, and deployment.

---

---

### Mixed Precision Training

On accelerators, mixed precision is often useful for CNNs and can also speed up many recurrent computations. The current PyTorch API is `torch.autocast` / `torch.amp.GradScaler`. The older namespaces `torch.cuda.amp.*` and `torch.cpu.amp.*` are deprecated.

```python
scaler = torch.amp.GradScaler("cuda")

for x, y in loader:
    optimizer.zero_grad(set_to_none=True)

    with torch.autocast(device_type="cuda"):
        logits = model(x)
        loss = criterion(logits, y)

    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

Backpropagation is intentionally executed outside the `autocast` context. In `float16`, the `GradScaler` reduces the risk of gradient underflow. Mixed precision does not eliminate the need to monitor for `NaN`, gradients, and validation metrics.

---

## Chapter 12 — Evaluation, Diagnostics, Robustness, and Deployment

---

### Do not judge solely by train loss

It is necessary to track:

```text
train loss
validation loss
métrique métier
```

A continuous decrease in train loss with degrading validation indicates likely overfitting.

### Classification

Possible metrics:

- accuracy;
- precision;
- recall;
- F1;
- macro F1;
- ROC-AUC depending on the case;
- PR-AUC for rare classes;
- confusion matrix.

### Segmentation

Typical metrics:

- IoU/Jaccard;
- Dice;
- per-class metrics.

### Time Series

Depending on the problem:

- MAE;
- RMSE;
- MAPE with caution;
- event detection metrics;
- latency and memory cost.

### Debugging a CNN

Checklist:

1. Correct shapes?
2. Correct input value ranges?
3. Normalization compatible with pre-trained weights?
4. Correct labels?
5. Loss compatible with logits?
6. Correct `train()`/`eval()` usage?
7. Non-zero/non-NaN gradients?
8. Augmentation too aggressive?
9. Train/test leakage?

### Debugging an RNN

1. Correct dimension order?
2. Consistent `batch_first`?
3. Padding handled?
4. Actual sequence lengths known?
5. State reset or intentionally retained?
6. State detached at the right time?
7. Gradient clipping if necessary?
8. Bidirectionality compatible with causality?
9. Metric evaluated without future leakage?

### Overfit a mini-batch

Excellent plumbing test: deliberately try to overfit a very small subset.

If the model cannot memorize a few examples:

- data bug;
- wrong loss;
- model poorly connected;
- inappropriate learning rate;
- broken gradients.

---

---

### Distribution Shift

A high validation score does not imply good performance after changes in:

- camera;
- season;
- device;
- population;
- sampling frequency;
- data collection protocol.

### Adversarial Examples

Vision models can be sensitive to small, specially designed perturbations.

Do not confuse robustness to natural augmentation with adversarial robustness.

### Temporal Leakage

For time series, a random split can leak future information into the past.

Prefer, depending on the problem:

```text
train = passé
validation = futur proche
test = futur encore plus récent
```

### Sensitive Data

Images, audio, and sensor streams may contain:

- biometrics;
- geolocation;
- medical data;
- habits;
- industrial secrets.

See [[Règlement Général sur la Protection des Données (RGPD)]].

### Pre-trained Models

An external checkpoint is a software artifact.

Best practices:

- origin;
- hash/digest;
- license;
- version;
- safe format;
- avoid unreliable arbitrary deserialization.

### Measure the entire system

In production, also measure:

- p50/p95/p99 latency;
- memory;
- consumption;
- throughput;
- error rate;
- drift;
- quality per subpopulation.

A slightly less accurate but much smaller model may be the best system.

---

---

## Chapter 13 — Practical Work, Project, and Synthesis

---

### Lab 1 — Manual Calculation of a Convolution

Objective: manually compute the output of a 4×4 image with a 3×3 kernel.

Deliverables:

- calculation for each position;
- output shape;
- comparison with PyTorch.

### Lab 2 — Dimension Formula

Write a Python function calculating `H_out` and `W_out` using kernel, stride, padding, and dilation, then compare with `nn.Conv2d`.

### Lab 3 — Visualize Feature Maps

Train a small CNN and display activations from the first layer.

Questions:

- which features appear sensitive to edges?
- what happens to the resolution?

### Lab 4 — Classic CNN vs Depthwise Separable

Compare:

- number of parameters;
- approximate FLOPs;
- accuracy;
- latency.

### Lab 5 — Transfer Learning

Fine-tune a pre-trained ResNet or ConvNeXt on a small dataset.

Compare:

```text
from scratch
vs
backbone gelé
vs
fine-tuning complet
```

### Lab 6 — Simple RNN

Build an `nn.RNN` to predict a property of a synthetic sequence.

Observe gradients when the dependency is distant.

### Lab 7 — RNN vs GRU vs LSTM

Same dataset, similar budget approximations.

Compare:

- convergence;
- metric;
- time;
- parameters.

### Lab 8 — Gradient clipping

Intentionally create an unstable configuration and plot the gradient norm with and without clipping.

### Lab 9 — Padding and packed sequences

Create sequences of varying lengths.

Compare:

- naive padding;
- masking;
- `pack_padded_sequence`.

### Lab 10 — Time series

Build:

1. a Conv1D;
2. a GRU.

Compare accuracy, latency, and memory usage on a sequence classification task.

### Lab 11 — Minimal Seq2Seq

Build a small LSTM encoder-decoder on a synthetic sequence transformation task.

Study teacher forcing and exposure to own errors.

### Lab 12 — Architecture under constraints

Choose an architecture for an edge sensor with:

- 256 MB of RAM;
- low power;
- response time under 20 ms;
- 100-measurement sequence.

Justify CNN1D, GRU, compact Transformer, or other choices with measurements.

---

---

### Subject

Design a multivariate time series classification system.

Examples:

- activity detection;
- predictive maintenance;
- ECG classification;
- sensor anomaly detection.

### Models to Compare

Minimum:

1. statistical/ML baseline;
2. Conv1D;
3. GRU or LSTM;
4. modern architecture of choice for comparison.

### Protocol

Document:

- temporal split or subject-based split;
- normalization;
- seed;
- metrics;
- number of parameters;
- latency;
- memory;
- hardware;
- inference cost.

### Success Criterion

The best model is not necessarily the one with the highest raw score.

Construct a table:

| Model | Quality | Params | Latency | RAM | Operational Complexity |
|---|---:|---:|---:|---:|---|
| Baseline | | | | | |
| Conv1D | | | | | |
| GRU/LSTM | | | | | |
| Modern | | | | | |

### Error Analysis

Study at least:

- false positives;
- false negatives;
- rare segments;
- distribution shifts;
- noise sensitivity;
- sequences longer than training sequences.

---

### CNN

```text
Input image PyTorch : (N, C, H, W)
```

Output size:

$$
O=\left\lfloor\frac{I+2P-D(K-1)-1}{S}+1\right\rfloor
$$

Classic Conv2D parameters:

$$
C_{out}C_{in}K_hK_w + C_{out}
$$

Key points:

```text
stride   → déplacement / downsampling
dilation → espace dans le kernel
padding  → gestion des bords
groups   → connexions par groupes
depthwise → un filtrage spatial par canal
1×1      → mélange des canaux
```

### RNN

Shape with `batch_first=True`:

```text
input = (N, L, D)
```

`nn.RNN` / `nn.GRU`:

```text
output = (N, L, num_directions * H)
h_n    = (num_layers * num_directions, N, H)
```

`nn.LSTM` adds:

```text
c_n = (num_layers * num_directions, N, H_cell)
```

### Quick Choice

```text
motifs locaux → convolution
état streaming compact → RNN/GRU/LSTM
interactions globales et gros pré-entraînement → Transformer ou autre architecture moderne
```

---

---

**Activation** — Intermediate value produced by a layer.

**BPTT** — *Backpropagation Through Time*, backpropagation through the temporal graph of an RNN.

**Channel** — Feature axis of a convolutional tensor.

**CNN** — Convolutional neural network.

**Cross-correlation** — Operation actually computed by many layers named "convolution" in deep learning.

**Dilation** — Spacing between elements of a kernel.

**Depthwise convolution** — Convolution performed separately per input channel.

**Feature map** — Feature map produced by a filter.

**GRU** — *Gated Recurrent Unit*.

**Hidden state** — Recurrent state carrying information between time steps.

**Kernel** — Small shared weight tensor applied locally.

**LSTM** — *Long Short-Term Memory*.

**Padding** — Values added around an input or sequence to control dimensions.

**Pooling** — Spatial aggregation operation.

**Receptive field** — Region of the input that can influence an activation.

**RNN** — Recurrent neural network.

**Seq2Seq** — Architecture transforming one sequence into another.

**Stride** — Step size of a convolution.

**Teacher forcing** — Using the previous target token as input to the decoder during training.

**TBPTT** — Truncated BPTT.

---

---

### Historical References

- LeCun et al., *Gradient-Based Learning Applied to Document Recognition*, 1998.
- Krizhevsky, Sutskever & Hinton, *ImageNet Classification with Deep Convolutional Neural Networks*, 2012.
- He et al., *Deep Residual Learning for Image Recognition*, 2015.
- Hochreiter & Schmidhuber, *Long Short-Term Memory*, 1997.
- Cho et al., *Learning Phrase Representations using RNN Encoder-Decoder for Statistical Machine Translation*, 2014.
- Sutskever, Vinyals & Le, *Sequence to Sequence Learning with Neural Networks*, 2014.
- Bahdanau, Cho & Bengio, *Neural Machine Translation by Jointly Learning to Align and Translate*, 2014.
- Vaswani et al., *Attention Is All You Need*, 2017.

### Modern CNNs

- Liu et al., *A ConvNet for the 2020s* (ConvNeXt), 2022.
- Woo et al., *ConvNeXt V2: Co-designing and Scaling ConvNets with Masked Autoencoders*, 2023.
- Howard et al., MobileNet family.
- Tan & Le, EfficientNet.

### Modern Recurrence

- Beck et al., *xLSTM: Extended Long Short-Term Memory*, 2024.
- Gu & Dao, *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*, 2023/2024.

### Technical Documentation

- PyTorch 2.13 — `torch.nn.Conv1d`, `Conv2d`, `Conv3d`, `RNN`, `LSTM`, `GRU`: https://docs.pytorch.org/docs/stable/nn.html
- TorchVision — pre-trained models: https://docs.pytorch.org/vision/stable/models.html

### Related Courses

- [[Pytorch]]
- [[Les transformers]]
- [[LLM]]
- [[RAG]]
