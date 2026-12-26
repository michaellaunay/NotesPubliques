---
schema_version: 1
uid: 01M02EX5BNDX36P0VDYWN966W1
titre: Transformers
aliases:
- Transformers
- Attention is all you need
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- intelligence-artificielle
- apprentissage-profond
- transformers
- attention
- llm
resume: 'Master-level course on Transformers, designed as a pedagogical progression: sequences and attention, Q/K/V and matrix computation, positions, multi-head attention, modern blocks, training, inference and KV cache, GQA, FlashAttention, MoE, long context, multimodality, adaptation, PyTorch performance, limitations and practical exercises.'
niveau: avance
prerequis:
- '[[Les CNN et RNN]]'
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
uid_source: 01M02EX5BNFFY4EQ5SRE4WGWKW
empreinte_source: 2c14ea27da255cea1af1547468736214
---

> [!tip] Long version
> This course is also available as a 30-chapter book: [[Les transformers — Sommaire]]; its unique contributions are summarized in [[Les transformers — Compléments 2026]].

# Master Course — Understanding Transformers

## Overall Objective

A Transformer can be summarized in a few lines of pseudocode, but this apparent simplicity is misleading. To truly understand modern models, one must be able to answer much more precise questions: why does attention advantageously replace part of sequential processing? what do the matrices $Q$, $K$, and $V$ exactly represent? why do we divide scores by $\sqrt{d_k}$? how does position enter the calculation? what changes with a causal mask? where is the quadratic cost? and why doesn't the inference of an LLM behave like its training?

This course deliberately follows a progression **from mechanism to system**. The first six chapters take time to build intuition and mathematics. The second part shows how these building blocks become modern Transformers: pre-norm normalization, RMSNorm, SwiGLU, GQA, KV cache, FlashAttention, Mixture-of-Experts, long context, quantization, and multimodality. Finally, practical exercises allow verifying dimensions, implementing essential operations, and profiling a small model.

The goal is not to memorize a list of models. It is to be able to open a new architecture's paper or code, recognize the building blocks, follow the tensors, and understand the trade-offs between computation, memory, and quality.

### Prerequisites and Links

The concepts of neural networks, backpropagation, RNN/LSTM/GRU, and PyTorch are detailed in [[Les CNN et RNN]] and [[Pytorch]]. For using Transformers in complete systems, see also [[LLM]] and [[RAG]].

---
# 1. Why Transformers?

## 1.1. From Sequential Processing to Attention Mechanisms

Before Transformers, the dominant models for processing sequences were **recurrent neural networks**, known as **[RNN](https://fr.wikipedia.org/wiki/R%C3%A9seau_de_neurones_r%C3%A9currents)**.

An RNN reads a sequence one element at a time. At each step, it receives a new element and updates an internal state.

```mermaid
flowchart LR
    X1["Token 1"] --> R1["RNN"]
    R1 --> R2["RNN"]
    X2["Token 2"] --> R2
    R2 --> R3["RNN"]
    X3["Token 3"] --> R3
    R3 --> R4["RNN"]
    X4["Token 4"] --> R4
    R4 --> H["Représentation finale"]
```

We can summarize the idea as follows:

> The RNN reads the sentence from left to right, carrying an internal memory along the way.

For example, for the sentence:

```txt
Le chat dort sur le canapé.
```

The model reads:

```txt
Le → chat → dort → sur → le → canapé
```

At each word, it updates its state.

An RNN receives two pieces of information at each step:

1. the current input;

2. the previous state.

It then produces:

1. a new state;

2. optionally, an output.

```mermaid
flowchart TD
    A["Entrée actuelle x_t"] --> C["Cellule RNN"]
    B["État précédent h_(t-1)"] --> C
    C --> D["Nouvel état h_t"]
    C --> E["Sortie éventuelle y_t"]
```

Mathematically, we can write:

$$
h_t = f(x_t, h_{t-1})
$$

where:

- $x_t$ is the input at time $t$;

- $h_{t-1}$ is the previous state;

- $h_t$ is the new state;

- $f$ is a function learned by the network.

The idea is elegant: the model possesses a form of memory.

But this memory is limited.

Consider a sentence like:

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

But between them, we have many intermediate pieces of information:

```txt
que Paul a acheté hier dans une petite librairie du centre-ville
```

A model must understand that:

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

This is what we call the **long-range dependency problem**.

During training, the model learns by correcting its errors. This correction happens through a mechanism called **[gradient backpropagation](https://fr.wikipedia.org/wiki/R%C3%A9tropropagation_du_gradient)**.

In an RNN, backpropagation must traverse all temporal steps.

```mermaid
flowchart RL
    L["Erreur finale"] --> H4["h4"]
    H4 --> H3["h3"]
    H3 --> H2["h2"]
    H2 --> H1["h1"]
    H1 --> X1["Premier token"]
```

When the sequence is long, the learning signal can become very weak as it propagates backward toward the first tokens.

This is the **vanishing gradient** problem, or **vanishing gradient**.

Consequence:

> The model poorly learns long-range dependencies in the sequence.

It can easily learn short-range dependencies:

```txt
un chat noir
```

But it may struggle with:

```txt
Le chat que j’ai vu hier dans la rue près de la gare était noir.
```

To mitigate these issues, more advanced architectures have been proposed, notably:

- **LSTM** ([Long short-term memory](https://fr.wikipedia.org/wiki/R%C3%A9seau_de_neurones_r%C3%A9currents#Long_short-term_memory));

- **GRU** ([Gate Recurrent Unit](https://fr.wikipedia.org/wiki/Unit%C3%A9_r%C3%A9currente_ferm%C3%A9e)).

These models add memory control mechanisms.

The idea is to allow the network to decide:

- what to forget;

- what to keep;

- what to update;

- what to transmit.

```mermaid
flowchart TD
    A["Entrée x_t"] --> L["Cellule LSTM / GRU"]
    B["Mémoire précédente"] --> L
    L --> C["Nouvelle mémoire"]
    L --> D["Sortie"]

    L --> E["Porte d'oubli"]
    L --> F["Porte d'entrée"]
    L --> G["Porte de sortie"]
```

LSTMs and GRUs have significantly improved the ability of networks to process sequences.

However, they still retain an important limitation:

> They process elements primarily one after another.

This sequential nature becomes problematic when we want to train large models on vast amounts of data.

An RNN must compute the state $h_t$ from the state $h_{t-1}$.

This means we cannot easily compute all states simultaneously.

To compute word 4, we must have computed word 3.

To compute word 3, we must have computed word 2.

To compute word 2, we must have computed word 1.

```mermaid
flowchart LR
    X1["x1"] --> H1["h1"]
    H1 --> H2["h2"]
    X2["x2"] --> H2
    H2 --> H3["h3"]
    X3["x3"] --> H3
    H3 --> H4["h4"]
    X4["x4"] --> H4
```

The computation is therefore highly sequential.

However, GPUs and TPUs are highly efficient when we can perform many calculations in parallel.

RNNs poorly utilize this parallelization capability.

This is a major limitation for training very large models.

## 1.1. Seq2Seq, bottleneck, and the birth of attention

Before Transformers, a widely used architecture for machine translation was the **sequence-to-sequence** model, or **Seq2Seq**.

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

For a short sentence, this may work.

For a long sentence, it becomes much more difficult.

In early Seq2Seq models, the encoder had to summarize the entire sentence into a single vector.

Imagine we need to translate:

```txt
Although the committee had initially rejected the proposal, it later accepted a revised version after several months of discussion.
```

It is difficult to condense all important information into a single fixed representation.

```mermaid
flowchart LR
    A["Phrase longue source"] --> B["Encodeur"]
    B --> C["Petit vecteur de contexte"]
    C --> D["Décodeur"]
    D --> E["Traduction"]
```

This vector becomes an **information bottleneck**.

The decoder must generate a full sentence from a compact summary, whereas it might sometimes need to directly look at specific parts of the source sentence.

This is where attention becomes important.

The idea of attention is to allow the decoder not to rely solely on a single global vector.

Instead, at each generation step, the decoder can look at different parts of the source sentence.

```mermaid
flowchart TD
    A["Phrase source"] --> E1["Représentation mot 1"]
    A --> E2["Représentation mot 2"]
    A --> E3["Représentation mot 3"]
    A --> E4["Représentation mot 4"]

    D["Décodeur"] --> W1["Poids attention mot 1"]
    D --> W2["Poids attention mot 2"]
    D --> W3["Poids attention mot 3"]
    D --> W4["Poids attention mot 4"]

    E1 --> C["Contexte dynamique"]
    E2 --> C
    E3 --> C
    E4 --> C

    W1 --> C
    W2 --> C
    W3 --> C
    W4 --> C
```

We can describe attention as follows:

> Attention allows the model to dynamically select useful information within a sequence.

In a translation task, when generating a French word, the model can look at the most relevant English words.

For example:

```txt
The black cat sleeps.
Le chat noir dort.
```

When the model generates:

```txt
chat
```

it should mainly look at:

```txt
cat
```

When it generates:

```txt
noir
```

it should mainly look at:

```txt
black
```

In machine translation, attention can be viewed as a form of alignment between source and target words.

```mermaid
flowchart LR
    A1["The"] -.-> B1["Le"]
    A2["black"] -.-> B3["noir"]
    A3["cat"] -.-> B2["chat"]
    A4["sleeps"] -.-> B4["dort"]
```

This point is historically significant.

Before modern neural models, machine translation often relied on explicit statistical alignment mechanisms.

Attention has allowed us to recover a form of alignment, but learned automatically by the network.

At first, attention did not replace RNNs.

It complemented them.

We therefore had architectures of this type:

```mermaid
flowchart LR
    A["Phrase source"] --> B["Encodeur RNN"]
    B --> C["États cachés de chaque token"]
    C --> D["Mécanisme d'attention"]
    D --> E["Décodeur RNN"]
    E --> F["Phrase cible"]
```

This enabled significant improvements, as the decoder could access all the encoder's states, not just the last one.

But the model remained partially sequential.

The encoder was often recurrent.

The decoder was recurrent.

Parallelization remained limited.

At this point, a natural question arises:

> If attention is so useful, do we still need RNNs?

This is exactly the breakthrough proposed by the paper **Attention Is All You Need**.

The fundamental idea is:

> We can build a sequence model solely from attention mechanisms, without recurrence or convolution.

In other words, instead of reading the sentence word by word, we process it globally.

## 1.1. The Transformer Breakthrough

The Transformer replaces sequential processing with attention-based processing between all tokens.

In an RNN, each token mostly depends on the previous state.

In a Transformer, each token can directly interact with all other tokens.

```mermaid
flowchart TD
    T1["Token 1"] <--> T2["Token 2"]
    T1 <--> T3["Token 3"]
    T1 <--> T4["Token 4"]
    T2 <--> T3
    T2 <--> T4
    T3 <--> T4
```

This fundamentally changes how sequences are processed.

We are no longer in strictly linear reading.

We are in global relationship mapping.

Take the sentence:

```txt
La souris que le chat poursuit court très vite.
```

The word:

```txt
court
```

should be linked to:

```txt
La souris
```

and not to:

```txt
le chat
```

A Transformer can learn to make the token `court` look at the relevant tokens:

```mermaid
flowchart LR
    A["La souris"] -. "forte attention" .-> D["court"]
    B["le chat"] -. "attention plus faible" .-> D
    C["poursuit"] -. "contexte" .-> D
```

The model thus learns grammatical, semantic, and contextual relationships from the data.

We can simply compare the two approaches.

|Criterion|RNN / LSTM / GRU|Transformer|
|---|---|---|
|Processing|Sequential|Global and parallelizable|
|Long dependencies|Difficult|More direct|
|Parallelization|Limited|Very strong|
|Context memory|Compressed in successive states|Direct relationships between tokens|
|Dominant architecture today|Less used for large-scale NLP|Dominant in LLMs|

The key point is the following:

> The Transformer makes learning on large corpora much more efficient through its parallelization and direct access to relationships between tokens.

## 1.1. Strengths, Costs, and Scaling Changes

The Transformer brings several major advantages.

### Better Parallelization

Since all tokens in a sequence can be processed simultaneously in certain parts of the model, training becomes much more efficient on GPUs or TPUs.

```mermaid
flowchart LR
    A["Token 1"] --> P["Traitement parallèle"]
    B["Token 2"] --> P
    C["Token 3"] --> P
    D["Token 4"] --> P
    P --> O["Représentations contextualisées"]
```

This allows training larger models on more data.

### Better Handling of Long Dependencies

In a Transformer, two distant tokens can interact directly via attention.

```mermaid
flowchart LR
    A["Début de phrase"] -. "attention directe" .-> Z["Fin de phrase"]
```

In an RNN, information must pass through all intermediate states.

```mermaid
flowchart LR
    A["Début"] --> B["..."]
    B --> C["..."]
    C --> D["..."]
    D --> Z["Fin"]
```

The difference is essential.

### Contextualized Representations

In a Transformer, the vector associated with a word depends on other words in the sentence.

The word `banque` does not have the same representation in:

```txt
Je vais à la banque déposer un chèque.
```

and:

```txt
Nous nous asseyons sur la banque au bord de la rivière.
```

Same word, but different context.

The Transformer thus produces a contextualized representation.

```mermaid
flowchart TD
    A["banque + argent + chèque"] --> B["Sens financier"]
    C["banque + rivière + bord"] --> D["Sens géographique"]
```

We should not present Transformers as a magic solution.

They also have limitations.

### Quadratic Cost of Attention

If each token looks at all other tokens, then the number of relationships to compute increases rapidly.

For a sequence of length $n$, the attention matrix contains:

$$n \times n$$

relationships.

```mermaid
flowchart TD
    A["n tokens"] --> B["Matrice d'attention n x n"]
    B --> C["Coût mémoire important"]
    B --> D["Coût calculatoire important"]
```

This is why long sequences are costly.

We will revisit this point in the chapter dedicated to complexity.


### Absence of natural order

A RNN reads words in order. The order is therefore naturally integrated into the process.

A Transformer, on the other hand, looks at all tokens in parallel.

Therefore, we must explicitly add position information.

```mermaid
flowchart LR
    A["Token embedding"] --> C["Entrée Transformer"]
    B["Position encoding"] --> C
```

Without position information, the Transformer would not be able to distinguish between:

```txt
Le chien mord l’homme.
```

and:

```txt
L’homme mord le chien.
```

We will study this problem in detail in Chapter 3.

### Massive data requirements

Modern Transformers are very powerful, but they often require:

- a lot of data;

- a lot of computation;

- a lot of memory;

- significant hardware infrastructure.

This is particularly true for large language models.

The success of Transformers does not come solely from their theoretical elegance.

It also comes from their scalability.

In other words, Transformers have proven highly effective when we increase:

- the size of the data;

- the size of the model;

- the training duration;

- the computational power.

```mermaid
flowchart TD
    A["Architecture parallélisable"] --> B["Entraînement sur GPU/TPU"]
    B --> C["Plus de données"]
    C --> D["Modèles plus grands"]
    D --> E["Meilleures performances"]
    E --> F["LLM modernes"]
```

This is what enabled the emergence of modern large language models.

We can summarize the evolution of sequence architectures as follows:

```mermaid
timeline
    title Évolution des modèles de séquences
    RNN : Lecture séquentielle simple
    LSTM / GRU : Meilleure mémoire
    Seq2Seq : Traduction neuronale
    Attention : Accès dynamique au contexte
    Transformer : Attention sans récurrence
    BERT / GPT : Pré-entraînement massif
    LLM modernes : Passage à l'échelle
```

This progression shows that Transformers did not appear out of nowhere.

They are the response to several accumulated limitations:

- RNNs handled long-range dependencies poorly;

- Seq2Seq models compressed information too much;

- Recurrent models were difficult to parallelize;

- Attention had already shown its effectiveness;

- GPUs/TPUs favored parallelizable architectures.

We can now formulate the central idea:

> The Transformer is an architecture designed to process sequences by directly linking elements through attention, rather than processing them only in a sequential order.

This enables:

- better capture of long-range dependencies;

- strong parallelization of training;

- production of contextual representations;

- construction of very large models;

- generalization of the architecture to many domains.

Take the sentence:

```txt
Le chat noir dort sur le canapé.
```

A Transformer does not simply associate a fixed vector with each word.

It builds a representation for each word based on all other words.

```mermaid
flowchart TD
    A["Le"] --> T["Transformer"]
    B["chat"] --> T
    C["noir"] --> T
    D["dort"] --> T
    E["sur"] --> T
    F["le"] --> T
    G["canapé"] --> T

    T --> A2["Représentation contextualisée de Le"]
    T --> B2["Représentation contextualisée de chat"]
    T --> C2["Représentation contextualisée de noir"]
    T --> D2["Représentation contextualisée de dort"]
    T --> G2["Représentation contextualisée de canapé"]
```

The word `chat` (“cat”) will be influenced by:

- `Le` (“The”), indicating the determiner;

- `noir` (“black”), providing a property;

- `dort` (“sleeps”), indicating the action;

- `canapé` (“couch”), giving the scene context.

At this point in the course, we understand why Transformers are necessary, but we have not yet detailed how they work.

We still do not know precisely:

- how a word becomes a vector;

- how the model encodes order;

- what Queries, Keys, and Values are;

- how attention is calculated;

- why we talk about multi-head attention;

- how an encoder block functions;

- how a decoder block functions;

- how the model is trained.

These elements will be built progressively in the following chapters.

---

# 2. Tokens, embeddings, and tensor shapes

## 2.1. From text to tokens

A neural network does not directly understand words.

For a human, this sentence is readable:

```txt
Le chat dort.
```

But for a machine learning model, this text must be converted into numbers.

We therefore have a transformation chain:

```mermaid
flowchart LR
    A["Texte brut"] --> B["Tokenisation"]
    B --> C["Tokens"]
    C --> D["IDs de tokens"]
    D --> E["Embeddings"]
    E --> F["Tenseur d'entrée du Transformer"]
```

The general idea is as follows:

1. we split the text into pieces;

2. we associate each piece with a numerical identifier;

3. we transform each identifier into a dense vector;

4. we send these vectors into the Transformer.

A **token** is a unit of text manipulated by the model.

A token can be:

- a word;

- a part of a word;

- a character;

- a symbol;

- a punctuation mark;

- a space or a special marker depending on the tokenizer.

For example, the sentence:

```txt
Le chat dort.
```

can be split as follows:

```txt
["Le", "chat", "dort", "."]
```

However, depending on the tokenizer, it could also be split differently.

For example:

```txt
["Le", "Ġchat", "Ġdort", "."]
```

or:

```txt
["L", "e", "chat", "dort", "."]
```

Therefore, a token is not necessarily a word.

This is a fundamental point.

We could imagine a model that directly manipulates dictionary words.

But this raises several issues.

### Enormous vocabulary

A language contains a vast number of words:

```txt
chat, chats, chatte, chaton, chatière, etc.
```

If we add:

- conjugations;
- agreements;
- proper nouns;
- typos;
- rare words;
- technical terms;
- foreign words;

the vocabulary becomes enormous.

### Unknown words

If the model encounters a word not in its vocabulary, it doesn't know what to do.

For example:

```txt
anticonstitutionnellement
```

or:

```txt
GmodIntegration
```

or:

```txt
docker-compose.override.yml
```

A modern tokenizer must be able to handle such rare or new forms.

### Subwords

To solve this problem, many models use **subword tokens**.

For example:

```txt
anticonstitutionnellement
```

could be split into:

```txt
["anti", "constitution", "nelle", "ment"]
```

The advantage is that the model can understand a rare word from more common subparts.

We can distinguish three main approaches.

### Word-based tokenization

The sentence:

```txt
Le chat dort.
```

becomes:

```txt
["Le", "chat", "dort", "."]
```

Advantage: it's intuitive.

Disadvantage: the vocabulary becomes very large, and rare words pose problems.

### Character-based tokenization

The sentence:

```txt
chat
```

becomes:

```txt
["c", "h", "a", "t"]
```

Advantage: almost no unknown words.

Disadvantage: sequences become much longer.

The model must reconstruct words from characters itself.

### Subword tokenization

The sentence:

```txt
reconstruction
```

can become:

```txt
["re", "construction"]
```

or:

```txt
["recon", "struction"]
```

or:

```txt
["re", "construct", "ion"]
```

This is the most commonly used approach in modern large language models.

It offers a good balance between:

- reasonable vocabulary size;
- ability to handle rare words;
- acceptable sequence length.

```mermaid
flowchart TD
    A["Texte brut"] --> B1["Tokenisation par mots"]
    A --> B2["Tokenisation par caractères"]
    A --> B3["Tokenisation par sous-mots"]

    B1 --> C1["Simple mais vocabulaire énorme"]
    B2 --> C2["Robuste mais séquences longues"]
    B3 --> C3["Compromis utilisé par beaucoup de LLM"]
```

A language model has a **vocabulary**, which is a finite list of tokens it knows.

For example, a simplified vocabulary might be:

|ID|Token|
|--:|---|
|0|`<pad>`|
|1|`<unk>`|
|2|`Le`|
|3|`chat`|
|4|`dort`|
|5|`sur`|
|6|`canapé`|
|7|`.`|

The sentence:

```txt
Le chat dort sur le canapé.
```

could then become:

```txt
[2, 3, 4, 5, 2, 6, 7]
```

We have replaced tokens with numerical identifiers.

But note: these identifiers do not yet carry mathematical meaning.

That `chat = 3` and `dort = 4` does not mean `dort` is "greater" than `chat`.

These IDs are simply indices in a table.

Models often use special tokens.

For example:

|Special token|Role|
|---|---|
|`<pad>`|Padding to make sequences of equal length|
|`<unk>`|Unknown token|
|`<bos>`|Beginning of sequence|
|`<eos>`|End of sequence|
|`<mask>`|Masked token, used notably in BERT|
|`<sep>`|Separator between two segments|
|`<cls>`|Classification token, used notably in BERT|

For example, for a classification task, we might have:

```txt
[CLS] Le chat dort. [SEP]
```

For a generation task, we might have:

```txt
[BOS] Le chat dort. [EOS]
```

These special tokens help the model recognize the structure of the input.

### Padding: why pad sequences?

In a batch, we often train the model on multiple sentences at once.

But sentences do not all have the same length.

For example:

```txt
Phrase 1 : Le chat dort.
Phrase 2 : Le petit chat noir dort sur le canapé.
```

After tokenization:

```txt
Phrase 1 : [2, 3, 4, 7]
Phrase 2 : [2, 8, 3, 9, 4, 5, 2, 6, 7]
```

To fit them into a single tensor, we often need to pad them with a padding token:

```txt
Phrase 1 : [2, 3, 4, 7, 0, 0, 0, 0, 0]
Phrase 2 : [2, 8, 3, 9, 4, 5, 2, 6, 7]
```

Here, `0` corresponds to `<pad>`.

```mermaid
flowchart TD
    A["Séquences de longueurs différentes"] --> B["Ajout de tokens <pad>"]
    B --> C["Séquences de même longueur"]
    C --> D["Batch tensoriel"]
```

However, the model should not consider `<pad>` tokens as real text.

We will later use a **padding mask** to ignore them in attention.

### Symbolic representation versus distributed representation

Once we have token IDs, we have a symbolic representation:

```txt
Le    → 2
chat  → 3
dort  → 4
```

But this representation is poor.

It does not convey that:

- `chat` is close to `chien`;

- `dort` is close to `sommeille`;

- `canapé` is close to `fauteuil`;

- `manger` is different from `dormir`.


To enable the model to learn semantic relationships, each token is transformed into a vector.

This is the role of **embeddings**.


## 2.1. Embeddings: From Symbols to Vectors

An **embedding** is a dense vector associated with a token.

For example, the token `chat` can be represented by a vector:

```txt
chat → [0.21, -0.38, 0.74, 0.12, ...]
```

In a real Transformer, this vector can have a dimension such as:

```txt
768, 1024, 4096, 8192, ...
```

depending on the model size.

We often refer to this dimension as:

$$d_{model}$$
This is the primary dimension of the Transformer's internal representations.

In practice, the model contains a large matrix called the **embedding table**.

If the vocabulary contains $V$ tokens and each embedding has a dimension $d_{model}$, then the embedding table has the shape:

$$V \times d_{model}$$

For example, with:

```txt
V = 50 000 tokens
d_model = 768
```

the embedding matrix contains:

```txt
50 000 × 768
```

learned values.

```mermaid
flowchart LR
    A["ID du token"] --> B["Table d'embeddings"]
    B --> C["Vecteur dense de dimension d_model"]
```

Simplified example:

|Token|ID|Simplified Embedding|
|---|--:|---|
|Le|2|`[0.1, 0.4, -0.2]`|
|chat|3|`[0.7, -0.1, 0.5]`|
|dort|4|`[-0.3, 0.8, 0.2]`|

Therefore:

```txt
[2, 3, 4]
```

becomes:

```txt
[
  [0.1, 0.4, -0.2],
  [0.7, -0.1, 0.5],
  [-0.3, 0.8, 0.2]
]
```

Embeddings are not written by hand.

They are learned during training.

Initially, they may be randomly initialized.

Over time, as the model learns, it adjusts the vectors to better solve its task.

For example, in a language model, the model gradually learns that certain tokens appear in similar contexts.

Thus, embeddings of semantically similar words may end up closer together in the vector space.

```mermaid
flowchart TD
    A["Initialisation aléatoire"] --> B["Entraînement"]
    B --> C["Correction par gradient"]
    C --> D["Embeddings plus utiles"]
    D --> E["Représentations sémantiques apprises"]
```

We can think of embeddings as points in a multidimensional space.

In a highly simplified two-dimensional space, we might imagine:

```mermaid
quadrantChart
    title Espace d'embeddings simplifié
    x-axis "animal" --> "objet"
    y-axis "repos" --> "action"
    quadrant-1 "Objets actifs"
    quadrant-2 "Animaux actifs"
    quadrant-3 "Animaux au repos"
    quadrant-4 "Objets au repos"
    "chat": [0.2, 0.3]
    "chien": [0.25, 0.35]
    "canapé": [0.8, 0.2]
    "dormir": [0.3, 0.15]
```

Of course, in a real model, the space does not have two dimensions but often hundreds or thousands.

The key idea is:

> Embeddings allow tokens to be represented in a space where relationships between vectors can carry meaning.

It is important to distinguish two concepts.

### Static Embedding

The embedding table provides an initial representation of the token.

For example:

```txt
banque → [0.18, -0.22, 0.91, ...]
```

This representation is the same at the start, regardless of context.

### Contextualized Representation

After passing through the Transformer, the token's vector depends on the context.

The word `banque` in:

```txt
Je vais à la banque déposer un chèque.
```

will not have the same final representation as in:

```txt
Nous marchons sur la banque de sable.
```

```mermaid
flowchart TD
    A["Embedding initial de banque"] --> T1["Transformer avec contexte financier"]
    A --> T2["Transformer avec contexte géographique"]

    T1 --> B["Représentation contextualisée : établissement financier"]
    T2 --> C["Représentation contextualisée : bord / dépôt naturel"]
```

Therefore:

> The initial embedding provides a starting point, but the Transformer then builds a context-dependent representation.


## 2.1. Tensors and Dimensions to Keep in Mind

A **tensor** is a generalization of scalars, vectors, and matrices.

We can simply remember:

|Object|Example|Number of Dimensions|
|---|---|--:|
|Scalar|`3.14`|0D|
|Vector|`[0.1, 0.2, 0.3]`|1D|
|Matrix|`[[1, 2], [3, 4]]`|2D|
|Tensor|batch of matrices|3D or more|

In Transformers, we often work with three-dimensional tensors:

```txt
(batch_size, sequence_length, d_model)
```

Let's take an example.

We have a batch of 32 sentences.

Each sentence is truncated or padded to 128 tokens.

Each token is represented by a 768-dimensional embedding.

The input tensor therefore has the shape:

```txt
(32, 128, 768)
```

Which means:

```txt
32 phrases
128 tokens par phrase
768 valeurs par token
```

```mermaid
flowchart TD
    A["Batch size = 32"] --> D["Tenseur d'entrée"]
    B["Sequence length = 128"] --> D
    C["d_model = 768"] --> D
    D --> E["Shape : 32 x 128 x 768"]
```

We will encounter these dimensions throughout the course.

The **batch** dimension corresponds to the number of examples processed simultaneously.

For example:

```txt
batch_size = 4
```

means that we send 4 sequences in parallel to the model.

```txt
Phrase 1 : Le chat dort.
Phrase 2 : Le chien aboie.
Phrase 3 : Il pleut aujourd’hui.
Phrase 4 : J’aime les Transformers.
```

The batch allows:

- faster training;

- better GPU utilization;

- more stable gradient estimation.

The **sequence length** dimension corresponds to the number of tokens in each sequence.

For example:

```txt
Le chat dort.
```

can become:

```txt
["Le", "chat", "dort", "."]
```

Therefore:

```txt
sequence_length = 4
```

But in a batch, we often fix a maximum length:

```txt
max_sequence_length = 128
```

Shorter sentences are padded.

Longer sentences are truncated or split.

The dimension $d_{model}$ is the size of the vector associated with each token.

For example:

```txt
d_model = 768
```

means that each token is represented by 768 numbers.

The choice of $d_{model}$ influences:

- the model's capacity;

- the number of parameters;

- the memory cost;

- the computational cost.

A model with a larger $d_{model}$ can represent more information, but costs more to train and use.

Take the sentence:

```txt
Le chat dort.
```

Step 1: Tokenization

```txt
["Le", "chat", "dort", "."]
```

Step 2: Conversion to IDs

```txt
[2, 3, 4, 7]
```

Step 3: Simplified embeddings

```txt
[
  [0.1, 0.4, -0.2],
  [0.7, -0.1, 0.5],
  [-0.3, 0.8, 0.2],
  [0.0, -0.5, 0.9]
]
```

Here, we have:

```txt
sequence_length = 4
d_model = 3
```

So the shape is:

```txt
(4, 3)
```

If we add a batch of size 1, the shape becomes:

```txt
(1, 4, 3)
```

```mermaid
flowchart LR
    A["Le chat dort."] --> B["Tokens"]
    B --> C["IDs : [2, 3, 4, 7]"]
    C --> D["Embeddings"]
    D --> E["Shape : 1 x 4 x 3"]
```


## 2.1. What's still missing: context and order

The initial embeddings do not yet know the precise context.

For example, in:

```txt
Le chat dort.
```

the token `chat` receives an initial vector.

In:

```txt
Le chat de discussion est ouvert.
```

the token `chat` can have a different meaning depending on the context.

The initial embedding is therefore insufficient.

The role of the Transformer will be to transform these initial embeddings into contextual representations.

```mermaid
flowchart LR
    A["Embeddings initiaux"] --> B["Transformer"]
    B --> C["Représentations contextualisées"]
```

The input to a Transformer is therefore a matrix of vectors.

For a sentence of $n$ tokens, we have:

$$X \in \mathbb{R}^{n \times d_{model}}$$

where:

- $n$ is the sequence length;

- $d_{model}$ is the embedding dimension.

For a batch, we have:

$$X \in \mathbb{R}^{B \times n \times d_{model}}$$
where:

- $B$ is the batch size;

- $n$ is the sequence length;

- $d_{model}$ is the model dimension.

This tensor will be sent to the Transformer layers.

At this stage, we have transformed tokens into vectors.

But we have a major problem.

If we simply send a list of vectors to the Transformer, the attention architecture does not naturally know the order of the tokens.

The sentence:

```txt
Le chien mord l’homme.
```

and the sentence:

```txt
L’homme mord le chien.
```

contain almost the same tokens.

But the meaning is different.

```mermaid
flowchart TD
    A["Même ensemble de mots"] --> B["Ordre différent"]
    B --> C["Sens différent"]
    C --> D["Il faut encoder la position"]
```

An RNN implicitly encodes the order because it reads the sentence from left to right.

A Transformer, on the other hand, processes tokens in parallel.

We will therefore need to explicitly add position information.

This is the topic of the next chapter.


---

# 3. Representing order: positions and context


## 3.1. Why order must be explicitly represented

A sequence is not just a set of elements.

It is an **ordered** set.

The sentence:

```txt
Marie aime Paul.
```

does not have the same meaning as:

```txt
Paul aime Marie.
```

The tokens are almost identical:

```txt
["Marie", "aime", "Paul"]
["Paul", "aime", "Marie"]
```

But the syntactic roles change.

In the first sentence:

```txt
Marie = sujet
Paul = complément
```

In the second:

```txt
Paul = sujet
Marie = complément
```

The model must therefore understand that the position of a token influences its role.

```mermaid
flowchart TD
    A["Même vocabulaire"] --> B["Ordre différent"]
    B --> C["Rôles syntaxiques différents"]
    C --> D["Sens différent"]
```

We cannot therefore represent a sentence solely as a bag of words.

A very simple model could represent a sentence only by the words it contains, without considering the order.

This is sometimes called a **bag-of-words** representation, or **bag of words**.

For example, the following two sentences:

```txt
Le chat poursuit la souris.
La souris poursuit le chat.
```

would have almost the same representation if we only look at the words present:

```txt
{le, chat, poursuit, la, souris}
```

But their meaning is opposite.

In the first sentence:

```txt
chat → poursuit → souris
```

In the second:

```txt
souris → poursuit → chat
```

```mermaid
flowchart LR
    A["Le chat poursuit la souris"] --> C["Mêmes mots"]
    B["La souris poursuit le chat"] --> C
    C --> D["Mais relations différentes"]
```

The Transformer must therefore be able to represent not only the tokens, but also their position in the sequence.

Recurrent networks, such as RNNs, LSTMs, and GRUs, naturally read tokens in order.

They process the sequence step by step:

```txt
Token 1 → Token 2 → Token 3 → Token 4
```

```mermaid
flowchart LR
    X1["Token 1"] --> H1["État h1"]
    H1 --> H2["État h2"]
    X2["Token 2"] --> H2
    H2 --> H3["État h3"]
    X3["Token 3"] --> H3
    H3 --> H4["État h4"]
    X4["Token 4"] --> H4
```

In this type of architecture, the order is inherently built into the structure.

The model knows that one token comes after another because the computation itself is performed in that order.

However, the Transformer works differently.

It processes tokens in parallel, which is very efficient for training, but this means that the order is not automatically present in the base mechanism.

In a Transformer, tokens are represented as a matrix.

For example, a 5-token sentence with 4-dimensional embeddings can be represented as:

```txt
[
  [0.2, -0.1,  0.7,  0.4],
  [0.5,  0.3, -0.2,  0.8],
  [0.1,  0.9,  0.6, -0.5],
  [0.7, -0.4,  0.2,  0.3],
  [0.0,  0.1, -0.8,  0.6]
]
```

This matrix contains one row per token.

But if we provide no positional information, the model sees mostly a set of vectors.

It does not inherently know that the first row corresponds to the first token, the second to the second, and so on.

```mermaid
flowchart TD
    A["Token embeddings"] --> B["Attention"]
    B --> C["Relations entre tokens"]

    D["Problème"] --> E["Aucune position explicite"]
    E --> F["L'ordre doit être ajouté"]
```

Therefore, we must add additional information: position.

The attention mechanism compares tokens with each other.

It answers a question of the form:

> To which other tokens should this token pay attention?

But if embeddings contain no positional information, attention cannot clearly distinguish between two sequences that contain the same tokens in a different order.

Consider two sequences:

```txt
A B C
C B A
```

If we provide only the embeddings of `A`, `B`, `C`, without position, the model knows which tokens are present but not their exact order.

Attention can learn relationships between `A`, `B`, and `C`, but it lacks the information:

```txt
A est en position 1
B est en position 2
C est en position 3
```

```mermaid
flowchart LR
    A["Embedding token"] --> C["Attention"]
    B["Position inconnue"] --> D["Ambiguïté"]
    C --> D
```

Therefore, we must enrich each token with information indicating its place in the sequence.

The simplest idea is as follows:

> For each token, we add to its embedding a representation of its position.

In other words, the Transformer's input is not just:

```txt
embedding(token)
```

but rather:

```txt
embedding(token) + encoding(position)
```

```mermaid
flowchart TD
    A["Token"] --> B["Token embedding"]
    C["Position"] --> D["Position encoding"]
    B --> E["Addition"]
    D --> E
    E --> F["Entrée du Transformer"]
```

For example, for the sentence:

```txt
Le chat dort.
```

we can represent:

```txt
Le    = embedding("Le")    + position(0)
chat  = embedding("chat")  + position(1)
dort  = embedding("dort")  + position(2)
.     = embedding(".")     + position(3)
```

This allows the model to know not only which token is present but also where it is located.

The positional embedding must have the same dimension as the token embedding.

If:

```txt
d_model = 512
```

then each token embedding is a 512-dimensional vector.

The positional encoding must also be a 512-dimensional vector so that we can add them.

$$
x_i = token\_embedding_i + position\_encoding_i
$$

where:

- $x_i$ is the final input of the token at position $i$;

- $token\_embedding_i$ represents the token's content;

- $position\_encoding_i$ represents its position.

```mermaid
flowchart LR
    A["Vecteur token : d_model"] --> C["Addition"]
    B["Vecteur position : d_model"] --> C
    C --> D["Vecteur final : d_model"]
```

This addition is simple, efficient, and maintains the same input dimension for the Transformer.

Suppose we have a 3-dimensional token embedding.

For the token `chat`, we have:

```txt
embedding("chat") = [0.7, -0.1, 0.9]
```

For position 1, we have:

```txt
position(1) = [0.05, 0.20, -0.10]
```

The final input becomes:

```txt
x = [0.7, -0.1, 0.9] + [0.05, 0.20, -0.10]
```

Therefore:

```txt
x = [0.75, 0.10, 0.80]
```

The model thus receives a vector that mixes two pieces of information:

- the content: `chat`;

- the position: `position 1`.

```mermaid
flowchart TD
    A["chat"] --> B["[0.7, -0.1, 0.9]"]
    C["position 1"] --> D["[0.05, 0.20, -0.10]"]
    B --> E["Addition"]
    D --> E
    E --> F["[0.75, 0.10, 0.80]"]
```

## 3.1. Absolute Encodings: Sine, Cosine, and Learned Positions

We can distinguish two main categories.

```mermaid
flowchart TD
    A["Encodages de position"] --> B["Encodages fixes"]
    A --> C["Encodages appris"]

    B --> D["Sinus / cosinus"]
    B --> E["ALiBi, certaines variantes"]

    C --> F["Position embeddings appris"]
    C --> G["BERT, GPT classiques"]
```

### Fixed Encodings

In a fixed encoding, the position vectors are not learned.

They are computed from a formula.

This is the case for the **sinusoidal positional encodings** in the paper _Attention Is All You Need_.

### Learned Encodings

In a learned encoding, each position has a vector that is learned during training.

This is a very common method in many modern models.

In the original Transformer, the authors use sine and cosine functions to represent positions.

The idea is to associate a deterministic vector with each position, calculated using different frequencies.

The formula given in the paper is:

$$
PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)
$$

$$
PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)
$$

where:

- $pos$ is the token's position in the sequence;

- $i$ is the dimension index;

- $d_{model}$ is the total dimension of the model;

- even dimensions use sine;

- odd dimensions use cosine.

```mermaid
flowchart TD
    A["Position pos"] --> B["Dimensions paires"]
    A --> C["Dimensions impaires"]
    B --> D["sin(pos / fréquence)"]
    C --> E["cos(pos / fréquence)"]
    D --> F["Vecteur positionnel"]
    E --> F
```

Why use sine and cosine?

The idea is to represent each position with multiple frequencies.

Some dimensions change rapidly with position.

Other dimensions change slowly.

This allows the model to have information at multiple scales.

```mermaid
flowchart TD
    A["Position dans la séquence"] --> B["Fréquences rapides"]
    A --> C["Fréquences moyennes"]
    A --> D["Fréquences lentes"]

    B --> E["Différences locales"]
    C --> F["Relations intermédiaires"]
    D --> G["Positions éloignées"]
```

We can draw an analogy with a clock.

On a clock:

- the second hand changes very quickly;

- the minute hand changes more slowly;

- the hour hand changes even more slowly.

By combining multiple rhythms, we can identify a specific time.

Sinusoidal positional encodings work similarly: multiple frequencies allow distinguishing positions.

The joint use of sine and cosine better represents the phase relationships between positions.

Two sine functions alone could be ambiguous.

The sine/cosine pair encodes a position as a point on a circle.

For a given frequency, we can view:

$$
(\sin(pos), \cos(pos))
$$

as an angular position.

```mermaid
flowchart TD
    A["Position pos"] --> B["sin(pos)"]
    A --> C["cos(pos)"]
    B --> D["Coordonnée sur un cercle"]
    C --> D
```

This structure makes mathematical exploitation of position relationships easier.

In particular, it allows the model to more easily learn relative relationships such as:

```txt
le token actuel regarde le token situé 3 positions avant
```

or:

```txt
le token actuel regarde le token situé 5 positions après
```

Let's take a very small dimension just to understand.

Suppose $d_{model} = 4$.

For each position, we will produce a 4-value vector:

```txt
[position_dim_0, position_dim_1, position_dim_2, position_dim_3]
```

Dimensions 0 and 2 will use sine.

Dimensions 1 and 3 will use cosine.

Conceptual example:

|Position|Dimension 0|Dimension 1|Dimension 2|Dimension 3|
|--:|--:|--:|--:|--:|
|0|sin(...)|cos(...)|sin(...)|cos(...)|
|1|sin(...)|cos(...)|sin(...)|cos(...)|
|2|sin(...)|cos(...)|sin(...)|cos(...)|
|3|sin(...)|cos(...)|sin(...)|cos(...)|

Each position thus gets a distinct vector signature.

```mermaid
flowchart LR
    P0["Position 0"] --> V0["Vecteur PE0"]
    P1["Position 1"] --> V1["Vecteur PE1"]
    P2["Position 2"] --> V2["Vecteur PE2"]
    P3["Position 3"] --> V3["Vecteur PE3"]
```

The first advantage is that they require no learned parameters.

They are computed directly.

This means they don't add extra weights to the model.

Second advantage: they can theoretically generalize to longer sequence lengths than those seen during training, since we can compute values for any position.

```mermaid
flowchart TD
    A["Positional encoding sinusoïdal"] --> B["Pas de paramètres appris"]
    A --> C["Calculable pour toute position"]
    A --> D["Structure régulière"]
    A --> E["Relations relatives plus accessibles"]
```

That said, this theoretical generalization doesn't always mean the model will work perfectly on contexts much longer than those seen during training.

Sinusoidal positional encodings are elegant, but they also have limitations.

They impose a fixed structure.

The model doesn't choose its own best way to represent positions.

In some cases, learned position embeddings may better adapt to the data.

Another limitation: for very long sequences, position management becomes more complex. Modern models often use other methods, such as RoPE or ALiBi.

```mermaid
flowchart TD
    A["Sinus / cosinus"] --> B["Structure fixe"]
    A --> C["Peu flexible"]
    A --> D["Pas toujours optimal pour contexte long"]
```

Another approach is to directly learn a vector for each position.

Suppose the model accepts sequences up to a maximum length of 512.

We then create a position table:

```txt
position 0   → vecteur appris
position 1   → vecteur appris
position 2   → vecteur appris
...
position 511 → vecteur appris
```

This table has the form:

$$
max\_seq\_len \times d_{model}
$$

For example:

```txt
max_seq_len = 512
d_model = 768
```

The position table therefore has:

```txt
512 × 768
```

parameters.

```mermaid
flowchart TD
    A["Position ID"] --> B["Table de positional embeddings"]
    B --> C["Vecteur de position appris"]
    C --> D["Addition avec token embedding"]
```

For a sentence:

```txt
Le chat dort.
```

We have:

```txt
Le    → position 0
chat  → position 1
dort  → position 2
.     → position 3
```

Each position is associated with a learned vector:

```txt
position 0 → p0
position 1 → p1
position 2 → p2
position 3 → p3
```

The final input is:

```txt
x0 = embedding("Le")   + p0
x1 = embedding("chat") + p1
x2 = embedding("dort") + p2
x3 = embedding(".")    + p3
```

```mermaid
flowchart LR
    A["Token embedding"] --> C["Addition"]
    B["Position embedding appris"] --> C
    C --> D["Entrée finale"]
```

Learned position embeddings are flexible.

The model can learn the most useful positional representation for its task.

This is particularly interesting when the data structure has its own regularities.

For example, in some language models, the first positions may have specific roles:

- beginning of prompt;
- instruction;
- system context;
- user question;
- expected response.

A learned embedding can statistically adapt to these usages.

```mermaid
flowchart TD
    A["Embeddings appris"] --> B["Flexibles"]
    A --> C["Optimisés avec la tâche"]
    A --> D["Faciles à implémenter"]
```

## 3.1. Why Order Must Be Explicitly Represented

The main limitation is that the model only learns positions within its maximum window.

If the model was trained with:

```txt
max_seq_len = 512
```

then it has learned vectors for positions 0 to 511.

But what about position 800?

There may not necessarily be a learned vector.

```mermaid
flowchart TD
    A["Positions apprises : 0 à 511"] --> B["Position 800"]
    B --> C["Problème : pas d'embedding appris"]
```

This makes extrapolation to longer sequences more difficult.

For this reason, modern models have worked extensively on more robust positional encodings.

## 3.1. Why Order Must Be Explicitly Represented

So far, we have mostly discussed absolute position.

Absolute position indicates:

```txt
ce token est en position 0
ce token est en position 1
ce token est en position 2
```

But in many tasks, what matters most is not just the absolute position, but the distance between two tokens.

For example:

```txt
Le chat noir dort.
```

The relationship between `chat` and `noir` depends mainly on the fact that they are close.

We can therefore want to represent:

```txt
noir est 1 token après chat
dort est 2 tokens après chat
Le est 1 token avant chat
```

This is called **relative position**.

```mermaid
flowchart LR
    A["chat"] --> B["noir"]
    A -. "+1" .-> B
    A --> C["dort"]
    A -. "+2" .-> C
    D["Le"] -. "-1" .-> A
```

## 3.1. Why Order Must Be Explicitly Represented

We can summarize the difference as follows:

| Type | Question Represented |
| --- | --- |
| Absolute position | Where is this token in the sequence? |
| Relative position | How far apart are two tokens? |

Example:

```txt
Position absolue :
"chat" est en position 1

Position relative :
"noir" est à +1 de "chat"
```

Relative encodings are often very useful because many linguistic structures depend on local distances.

For example:

- adjective close to noun;
- subject close to or far from verb;
- parentheses;
- code blocks;
- indentation;
- syntactic dependencies.

## 3.1. Why Order Must Be Explicitly Represented

In a long sentence, two tokens can have a strong relationship even if their absolute position changes.

Consider:

```txt
Le chat noir dort.
```

and:

```txt
Hier soir, le chat noir dort.
```

In both cases, `chat` and `noir` are close.

But their absolute position changes.

In the first sentence:

```txt
chat = position 1
noir = position 2
```

In the second:

```txt
chat = position 3
noir = position 4
```

The important relationship is:

```txt
noir est juste après chat
```

not necessarily:

```txt
noir est en position 2 ou 4
```

```mermaid
flowchart TD
    A["Phrase 1 : chat position 1, noir position 2"] --> C["Distance relative +1"]
    B["Phrase 2 : chat position 3, noir position 4"] --> C
    C --> D["Relation similaire"]
```

Relative encodings therefore allow better capture of certain transferable regularities.

## 3.1. Why Order Must Be Explicitly Represented

Position directly influences attention.

Recall the idea of attention: each token calculates scores with other tokens.

But to properly interpret these scores, the model must know if a token is:

- before;
- after;
- close;
- far;
- at the beginning;
- at the end.

Example with the sentence:

```txt
Le chat que le chien poursuit dort.
```

The token `dort` must understand that its subject is `chat`, even if other nouns appear between them.

```mermaid
flowchart LR
    A["Le chat"] -. "sujet de dort" .-> E["dort"]
    B["le chien"] -. "distracteur" .-> E
    C["poursuit"] -. "subordonnée" .-> E
```

Position information helps the model structure these relationships.

## 3.1. Why Order Must Be Explicitly Represented

Modern models often use more sophisticated variants than classic absolute encodings.

A very important method is **RoPE**, for **Rotary Position Embedding**.

The idea of RoPE differs from a simple addition:

> Instead of adding a position vector, we apply a rotation to query and key vectors according to their position.

We will discuss queries and keys in detail in the chapter on attention.

For now, simply remember that RoPE injects position directly into the attention calculation.

```mermaid
flowchart TD
    A["Token embedding"] --> B["Projection en Query / Key"]
    C["Position"] --> D["Rotation dépendante de la position"]
    B --> D
    D --> E["Attention avec information positionnelle"]
```

RoPE is notably used in several families of modern language models, as it allows for better management of relative relationships between tokens.

## 3.1. Why Order Must Be Explicitly Represented

To intuitively understand RoPE, imagine that each position rotates the vectors in space.

A token at position 0 maintains a certain orientation.

A token at position 1 is slightly rotated.

A token at position 2 is rotated a bit more.

Thus, when two tokens interact in attention, their relationship also depends on their positional difference.

```mermaid
flowchart LR
    A["Position 0"] --> B["Rotation 0"]
    C["Position 1"] --> D["Petite rotation"]
    E["Position 2"] --> F["Rotation plus grande"]
    G["Position n"] --> H["Rotation selon n"]
```

The benefit is that the dot product between queries and keys naturally incorporates relative information.

This makes RoPE particularly interesting for autoregressive models of the GPT type.

## 3.1. Why Order Must Be Explicitly Represented

Another modern approach is **ALiBi**, for **Attention with Linear Biases**.

The idea is to add a bias directly to the attention scores based on the distance between tokens.

The farther a token is, the more its score can be penalized.

Conceptually:

```txt
score_attention = score_original + biais_positionnel
```

The bias depends on the distance.

```mermaid
flowchart TD
    A["Scores d'attention"] --> B["Distance entre tokens"]
    B --> C["Biais linéaire"]
    A --> D["Score modifié"]
    C --> D
    D --> E["Softmax"]
```

ALiBi is interesting because it does not require learning a position table and can better extrapolate to longer sequences in certain contexts.

## 3.1. Why Order Must Be Explicitly Represented

We can compare the main approaches.

| Method | Principle | Advantage | Limitation |
|---|---|---|---|
| Sinus/cosine | Fixed encoding added to embeddings | No parameters, extrapolatable | Less flexible |
| Learned position embeddings | Learned position table | Very flexible | Hard to extrapolate |
| Relative position | Encodes distances between tokens | Good local generalization | More complex |
| RoPE | Rotation of queries/keys | Very suitable for modern LLMs | More difficult to understand |
| ALiBi | Linear bias in attention | Simple, interesting extrapolation | Assumption of penalty with distance |

There is no single perfect method.

The choice depends on:

- the type of model;

- the context length;

- the type of task;

- training stability;

- computational cost;

- desired extrapolation capability.

## 3.1. Why Order Must Be Explicitly Represented

In an encoder-only model, such as BERT, the model sees the entire sequence at once.

It can look left and right.

Example:

```txt
Le chat [MASK] sur le canapé.
```

To predict `[MASK]`, the model can use:

- tokens before;

- tokens after.

```mermaid
flowchart LR
    A["Tokens gauche"] --> B["Token masqué"]
    C["Tokens droite"] --> B
    B --> D["Prédiction"]
```

In this case, positional information helps the model understand the global structure of the sentence.

In a decoder-only model, such as GPT models, the model generates text from left to right.

It must not see future tokens.

Example:

```txt
Le chat dort sur le
```

The model must predict the next token, for example:

```txt
canapé
```

It therefore uses only the past context.

```mermaid
flowchart LR
    A["Le"] --> E["Prédiction prochain token"]
    B["chat"] --> E
    C["dort"] --> E
    D["sur le"] --> E
    F["Tokens futurs"] -. "interdits" .-> E
```

In this case, position is combined with a **causal mask**, which we will study in detail in a later chapter.

In the original Transformer, we have an encoder-decoder architecture.

The encoder receives the source sentence.

The decoder generates the target sentence.

There are thus two sequences:

- the source sequence;

- the target sequence.

Each sequence has its own positions.

```mermaid
flowchart TD
    A["Phrase source"] --> B["Token embeddings source"]
    B --> C["Positions source"]
    C --> D["Encoder"]

    E["Phrase cible"] --> F["Token embeddings cible"]
    F --> G["Positions cible"]
    G --> H["Decoder"]

    D --> H
```

This is essential in machine translation, as word order can differ between languages.

Take a simple translation:

```txt
The black cat sleeps.
Le chat noir dort.
```

In English, the adjective `black` comes before the noun `cat`.

In French, the adjective `noir` comes after the noun `chat`.

```mermaid
flowchart LR
    A["black"] -. "correspond à" .-> D["noir"]
    B["cat"] -. "correspond à" .-> C["chat"]

    A --> B
    C --> D
```

The model must therefore understand:

- the order in the source sentence;

- the order in the target sentence;

- the correspondences between the two.

Positional encodings are therefore indispensable for translation.

Positions are also important for code.

Take:

```js
if (x > 0) {
  return x;
}
```

In code, the order of tokens, blocks, and indentation is crucial.

A change in position can alter the program.

```js
return x;
if (x > 0) {
}
```

This second example has a completely different structure.

```mermaid
flowchart TD
    A["Code source"] --> B["Ordre des tokens"]
    A --> C["Structure des blocs"]
    A --> D["Portée des variables"]
    A --> E["Contrôle du flux"]
```

For code generation models, position is just as important as for natural language.

Transformers are not used solely for text.

In Vision Transformers, an image is divided into patches.

Each patch becomes a token.

But once again, spatial order is indispensable.

A patch in the top-left corner does not have the same role as a patch in the bottom-right corner.

```mermaid
flowchart TD
    A["Image"] --> B["Découpage en patches"]
    B --> C["Patch tokens"]
    C --> D["Position spatiale"]
    D --> E["Transformer"]
```

Without positional information, the model would only see a set of image fragments without knowing their spatial arrangement.

## 3.1. Long Context and Common Misunderstandings

In modern LLMs, context length has become a major challenge.

We sometimes want to process:

- 4,000 tokens;

- 16,000 tokens;

- 128,000 tokens;

- sometimes more.

However, positional encodings must remain reliable over these long distances.

```mermaid
flowchart TD
    A["Contexte court"] --> B["Positions faciles à gérer"]
    C["Contexte long"] --> D["Positions nombreuses"]
    D --> E["Extrapolation difficile"]
    D --> F["Coût mémoire élevé"]
    D --> G["Relations longues plus rares"]
```

A model trained on short sequences may not correctly use much larger positions.

This explains why modern positional techniques are so important.

In many datasets, tokens close together are often more relevant than tokens far apart.

For example, in a sentence:

```txt
Le très vieux chat noir dort.
```

Tokens close to `chat` are often important:

```txt
vieux
noir
dort
```

But this is not always true.

In some cases, long-range dependencies are essential:

```txt
Le livre que Paul a acheté hier dans une librairie ancienne du centre-ville est passionnant.
```

Here, `livre` is connected to `est passionnant`, despite the distance.

```mermaid
flowchart TD
    A["Relations locales"] --> C["Souvent utiles"]
    B["Relations longues"] --> D["Parfois essentielles"]
    C --> E["Le modèle doit gérer les deux"]
    D --> E
```

Positional encodings must therefore allow the model to combine local proximity with long-range dependencies.

We need to distinguish two concepts:

| Concept | Meaning |
|---|---|
| Position | Where a token is located in the sequence |
| Causality | Which tokens the model is allowed to look at |

A model can know the position of all tokens but be prevented from looking at future tokens.

This is the case for autoregressive models.

```mermaid
flowchart TD
    A["Position"] --> B["Information sur le rang du token"]
    C["Masque causal"] --> D["Interdiction de voir le futur"]
```

In a GPT, the token at position 5 knows it is at position 5, but it must not access the content of position 6 during prediction.

We will return to this point in the chapter on attention masks.

A natural question arises:

> If we add the token embedding and the positional embedding, aren't we mixing too much information?

In practice, this addition works well, as the model's dimensions are learned to exploit this combination.

The Transformer receives a vector containing both:

- a component related to content;

- a component related to position.

Subsequent layers can learn to separate or combine these pieces of information as needed.

```mermaid
flowchart LR
    A["Contenu lexical"] --> C["Vecteur final"]
    B["Position"] --> C
    C --> D["Couches Transformer"]
    D --> E["Interprétation apprise"]
```

Addition is therefore a simple, yet effective choice.

Positional encodings provide order information.

But they do not directly provide grammatical analysis.

They do not explicitly state:

```txt
ce mot est le sujet
ce mot est le complément
ce mot est un verbe
```

They only provide information that allows the model to learn these relationships.

```mermaid
flowchart TD
    A["Position"] --> B["Information d'ordre"]
    B --> C["Attention + apprentissage"]
    C --> D["Relations syntaxiques apprises"]
```

Syntax emerges from learning, data, architecture, and the training objective.

We can now summarize the actual input to a Transformer.

For each token, we construct:

$$
x_i = e_i + p_i
$$

where:

- $e_i$ is the token embedding;

- $p_i$ is the positional information;

- $x_i$ is the final vector sent to the Transformer.

```mermaid
flowchart TD
    A["Token brut"] --> B["Tokenisation"]
    B --> C["ID de token"]
    C --> D["Token embedding e_i"]

    E["Indice de position i"] --> F["Position encoding p_i"]

    D --> G["Addition"]
    F --> G
    G --> H["x_i = e_i + p_i"]
    H --> I["Transformer"]
```

It is this enriched input that allows the Transformer to process tokens as an ordered sequence rather than as a simple set of vectors.

---

# 4. Self-Attention: From Intuition to Q/K/V

## 4.1. The Intuition of Attention

Take the word:

```txt
banc
```

Taken in isolation, this word is ambiguous.

It can refer to:

- a bench to sit on;

- a school of fish;

- a sandbar;

- a test bench.

The meaning depends on the context.

Examples:

```txt
Nous nous asseyons sur le banc.
```

```txt
Le bateau approche d’un banc de sable.
```

```txt
Un banc de poissons traverse la baie.
```

In each case, the word `banc` must be interpreted based on the words around it.

```mermaid
flowchart TD
    A["banc"] --> B["contexte : s'asseoir"]
    A --> C["contexte : sable"]
    A --> D["contexte : poissons"]

    B --> E["objet pour s'asseoir"]
    C --> F["formation géographique"]
    D --> G["groupe d'animaux"]
```

Attention serves precisely to that:

> It allows each token to build its meaning based on other tokens.

Attention answers a simple question:

> When processing a token, which other tokens should we look at?

Consider the sentence:

```txt
Le chat noir dort sur le canapé.
```

When the model processes the token `chat`, it may be useful to look at:

- `Le`, for agreement and the noun phrase;

- `noir`, for description;

- `dort`, for the action;

- `canapé`, for the scene context.

```mermaid
flowchart LR
    A["Le"] -.-> B["chat"]
    C["noir"] -.-> B
    D["dort"] -.-> B
    E["canapé"] -.-> B
```

But not all these words have the same importance.

To understand `chat`, `noir` is probably more directly useful than `canapé`.

Attention therefore consists in assigning **weights** to other tokens.

```mermaid
flowchart TD
    A["Token traité : chat"] --> B["Le : poids faible/moyen"]
    A --> C["noir : poids fort"]
    A --> D["dort : poids moyen"]
    A --> E["canapé : poids faible"]
```

Attention can be seen as a form of information retrieval.

When we read a sentence, we don't give exactly the same importance to every word.

We focus our attention on the useful elements.

But unlike a strict selection, Transformer attention is **flexible**.

The model doesn't choose a single token.

It assigns a weight distribution across multiple tokens.

For example, for the token `dort`, in:

```txt
Le chat noir dort sur le canapé.
```

we could conceptually have:

| Token looked at | Attention weight |
|---|--:|
| Le | 0.05 |
| chat | 0.45 |
| noir | 0.15 |
| dort | 0.20 |
| sur | 0.05 |
| le | 0.03 |
| canapé | 0.07 |

These weights indicate that, to build the representation of `dort`, the model mostly looks at `chat`.

```mermaid
flowchart LR
    A["Le"] -. "0.05" .-> D["dort"]
    B["chat"] -. "0.45" .-> D
    C["noir"] -. "0.15" .-> D
    D -. "0.20" .-> D
    E["canapé"] -. "0.07" .-> D
```

In Chapter 2, we distinguished between:

- the initial embedding;

- the contextualized representation.

The initial embedding of the word `avocat` is the same in all sentences.

But after attention, its representation depends on the context.

Example:

```txt
L’avocat plaide devant le tribunal.
```

```txt
L’avocat est mûr et délicieux.
```

In the first case, `avocat` must look at words like:

```txt
plaide
tribunal
```

In the second case, it must look at:

```txt
mûr
délicieux
```

```mermaid
flowchart TD
    A["Embedding initial : avocat"] --> B["Attention au contexte juridique"]
    A --> C["Attention au contexte alimentaire"]

    B --> D["Représentation : métier juridique"]
    C --> E["Représentation : fruit"]
```

Attention therefore allows transforming a relatively general initial vector into a contextualized vector.

In a Transformer, we often speak of **self-attention**.

The term is important.

Self-attention means that tokens within the same sequence observe each other.

In other words, the sequence uses itself as context.

For the sentence:

```txt
Le chat dort.
```

each token can look at other tokens in the same sentence.

```mermaid
flowchart TD
    A["Le"] <--> B["chat"]
    A <--> C["dort"]
    A <--> D["."]
    B <--> C
    B <--> D
    C <--> D
```

The word **self** therefore indicates:

> The sequence builds its own internal representations by relating its elements to each other.

In standard self-attention, each token can theoretically look at all other tokens.

For a sequence of length $T$, we therefore calculate relationships between each pair of positions.

If (T = 5), we have an attention matrix of size:

$$
5 \times 5
$$

If (T = 128), we have:

$$
128 \times 128
$$

attention relationships.

```mermaid
flowchart TD
    A["T tokens"] --> B["Chaque token regarde T tokens"]
    B --> C["Matrice d'attention T x T"]
    C --> D["Coût en O(T²)"]
```

This is very powerful, as long-range dependencies become direct.

But it also comes with a significant computational cost.

We will discuss this cost in detail in the chapter dedicated to complexity.

Consider the sentence:

```txt
Le livre que Paul a acheté hier dans une petite librairie du centre-ville est passionnant.
```

The token `est` must connect to `livre`.

For an RNN, information must traverse many steps.

For a Transformer, `est` can directly look at `livre`.

```mermaid
flowchart LR
    A["Le livre"] --> B["que Paul a acheté hier"]
    B --> C["dans une petite librairie"]
    C --> D["du centre-ville"]
    D --> E["est passionnant"]

    A -. "attention directe possible" .-> E
```

This is one of the major advantages of attention.

It gives the model a direct path between distant tokens.

## 4.1. Query, Key, Value: Three Different Roles

To compute attention, the Transformer transforms each token into three different vectors:

- a **Query**;

- a **Key**;

- a **Value**.

These three terms may seem abstract, but we can understand them with an information retrieval analogy.

Imagine a library.

When we search for a book:

- our query corresponds to a **Query**;

- the tags or descriptions of the books correspond to the **Keys**;

- the actual content of the books corresponds to the **Values**.

```mermaid
flowchart TD
    A["Question posée"] --> Q["Query"]
    B["Descriptions des documents"] --> K["Keys"]
    C["Contenu des documents"] --> V["Values"]

    Q --> S["Comparaison Query-Key"]
    K --> S
    S --> W["Poids de pertinence"]
    W --> O["Mélange des Values"]
    V --> O
```

In a Transformer, each token produces its own Query, its own Key, and its own Value.

The **Query** represents what the current token is searching for.

For example, in the sentence:

```txt
Le chat noir dort.
```

When processing the token `dort`, its Query might search for information of the following type:

```txt
Quel est le sujet de cette action ?
```

It will then be compared to the Keys of other tokens.

```mermaid
flowchart LR
    A["dort"] --> Q["Query : que dois-je chercher ?"]
    Q --> B["Cherche un sujet potentiel"]
```

The Query is therefore the vector expressing the current token's information need.

The **Key** represents what a token offers as information to be found.

If `chat` is a noun likely to be the subject of the verb `dort`, its Key might indicate that it is relevant for answering a Query seeking a subject.

```mermaid
flowchart LR
    A["chat"] --> K["Key : ce que je peux apporter"]
    K --> B["nom / sujet potentiel / entité"]
```

The Key is therefore what allows measuring the compatibility between two tokens.

The **Value** represents the information that will actually be transmitted if the token is deemed relevant.

Once the model has decided that `chat` is important for `dort`, it uses the Value of `chat` to enrich the representation of `dort`.

```mermaid
flowchart LR
    A["chat"] --> V["Value : information transmise"]
    V --> B["Contribution au contexte de dort"]
```

We can summarize as follows:

| Element | Intuitive Role |
|---------|----------------|
| Query   | What the token is searching for |
| Key     | What each token offers to be found |
| Value   | The information actually transmitted |

To determine whether a token should pay attention to another token, we compare its Query with the Key of the other token.

In the Transformer, this comparison is typically done via a **dot product**.

If the Query and Key point in a similar direction, their dot product is large.

If they are not compatible, the dot product is smaller.

```mermaid
flowchart TD
    Q["Query du token courant"] --> S["Produit scalaire"]
    K["Key d'un autre token"] --> S
    S --> R["Score d'attention"]
```

This score is a real number.

The higher the score, the more relevant the corresponding token is judged to be.

Suppose we are processing the token `dort` in the sentence:

```txt
Le chat noir dort.
```

The model compares the Query of `dort` with the Keys of other tokens.

| Token examined | Raw score |
|----------------|-----------|
| Le             | 0.8       |
| chat           | 3.2       |
| noir           | 1.4       |
| dort           | 1.0       |
| .              | 0.1       |

The highest score corresponds to `chat`.

This means that, when building the representation of `dort`, the model considers `chat` to be highly relevant.

However, these raw scores are not yet attention weights.

We must transform them into probabilities.

The softmax transforms a list of scores into a distribution of positive weights summing to 1.

For example, if we have scores:

```txt
[0.8, 3.2, 1.4, 1.0, 0.1]
```

the softmax can produce a distribution of the following type:

```txt
[0.06, 0.67, 0.12, 0.09, 0.06]
```

The sum is:

```txt
0.06 + 0.67 + 0.12 + 0.09 + 0.06 = 1.00
```

```mermaid
flowchart LR
    A["Scores bruts"] --> B["Softmax"]
    B --> C["Poids positifs"]
    C --> D["Somme = 1"]
```

The softmax thus allows interpreting the scores as attention weights.

For a list of scores (s_1, s_2, ..., s_n), the softmax is defined by:

$$
softmax(s_i) = \frac{e^{s_i}}{\sum_{j=1}^{n} e^{s_j}}
$$

This formula assigns a positive weight to each score.

The highest scores receive much larger weights.

For example, if one score is significantly higher than the others, its weight after softmax will dominate the distribution.

```mermaid
flowchart TD
    A["Score élevé"] --> B["Exponentielle élevée"]
    B --> C["Poids softmax élevé"]

    D["Score faible"] --> E["Exponentielle faible"]
    E --> F["Poids softmax faible"]
```

The softmax thus makes attention differentiable, continuous, and trainable via gradient descent.

The computation proceeds in three steps.

First step: we compute the scores between a Query and all Keys.

Second step: we apply the softmax.

Third step: we obtain the attention weights.

```mermaid
flowchart TD
    A["Query du token courant"] --> B["Comparaison avec toutes les Keys"]
    B --> C["Scores bruts"]
    C --> D["Softmax"]
    D --> E["Poids d'attention"]
```

These weights indicate how much each token should contribute to the new representation of the current token.

Once we have the attention weights, we use them to compute a weighted sum of the Values.

If a token receives a high weight, its Value contributes significantly.

If a token receives a low weight, its Value contributes little.

$$
context = \sum_{j=1}^{T} \alpha_j V_j
$$

where:

- $\alpha_j$ is the attention weight assigned to token $j$;
- $V_j$ is the Value of token $j$;

- $T$ is the length of the sequence.

```mermaid
flowchart TD
    A["Poids d'attention"] --> C["Somme pondérée"]
    B["Values"] --> C
    C --> D["Vecteur de contexte"]
```

The result is a new vector: the contextualized representation of the current token.

Suppose we have three tokens:

```txt
Le chat dort
```

For the token `dort`, the model computes the weights:

|Token|Weight|
|---|--:|
|Le|0.1|
|chat|0.7|
|dort|0.2|

Suppose the Values are in dimension 2:

```txt
Value(Le)   = [1.0, 0.0]
Value(chat) = [0.0, 2.0]
Value(dort) = [1.0, 1.0]
```

The weighted sum gives:

$$
0.1[1.0, 0.0] + 0.7[0.0, 2.0] + 0.2[1.0, 1.0]
$$

Calculation:

```txt
0.1[1.0, 0.0] = [0.1, 0.0]
0.7[0.0, 2.0] = [0.0, 1.4]
0.2[1.0, 1.0] = [0.2, 0.2]
```

Sum:

```txt
[0.3, 1.6]
```

This vector becomes the new contextualized representation of `dort`.

## 4.1. The intuition behind attention

We can now summarize the mechanism for a single token.

```mermaid
flowchart TD
    A["Token courant"] --> Q["Query"]
    B["Tous les tokens"] --> K["Keys"]
    B --> V["Values"]

    Q --> S["Scores Query · Key"]
    K --> S

    S --> SM["Softmax"]
    SM --> W["Poids d'attention"]

    W --> O["Somme pondérée"]
    V --> O

    O --> C["Représentation contextualisée"]
```

This diagram is at the heart of the Transformer.

Each token repeats this process.

## 4.1. The intuition behind attention

So far, we have reasoned about a single token.

But in practice, the Transformer computes attention for all tokens in parallel.

For each token, we have:

- a Query;

- a Key;

- a Value.

```mermaid
flowchart TD
    X["Entrée X : tous les tokens"] --> Q["Matrice Q"]
    X --> K["Matrice K"]
    X --> V["Matrice V"]

    Q --> A["Attention"]
    K --> A
    V --> A

    A --> Y["Sortie contextualisée"]
```

Instead of processing tokens one by one with loops, we use matrix operations.

This is one of the reasons why Transformers are efficient on GPUs.

## 4.1. The intuition behind attention

Let the input be:

$$
X \in \mathbb{R}^{T \times d_{model}}
$$

for a sequence of length $T$.

We compute:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

where:

- $W_Q$ is a learned matrix to produce Queries;

- $W_K$ is a learned matrix to produce Keys;

- $W_V$ is a learned matrix to produce Values.

```mermaid
flowchart LR
    X["X"] --> WQ["W_Q"]
    X --> WK["W_K"]
    X --> WV["W_V"]

    WQ --> Q["Q"]
    WK --> K["K"]
    WV --> V["V"]
```

These matrices are learned during training.

Thus, the model learns how to produce the appropriate Queries, Keys, and Values.

## 4.1. The intuition behind attention

In a simplified version, we can say:

$$
X \in \mathbb{R}^{T \times d_{model}}
$$

$$
W_Q \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_K \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_V \in \mathbb{R}^{d_{model} \times d_v}
$$

Then:

$$
Q \in \mathbb{R}^{T \times d_k}
$$

$$
K \in \mathbb{R}^{T \times d_k}
$$

$$
V \in \mathbb{R}^{T \times d_v}
$$

The key point is that $Q$ and $K$ must have the same dimension $d_k$, since we will compute their dot products.

```mermaid
flowchart TD
    A["Q : T x d_k"] --> C["QK^T"]
    B["K : T x d_k"] --> C
    C --> D["Scores : T x T"]

    E["V : T x d_v"] --> F["Sortie : T x d_v"]
```

## 4.1. The intuition behind attention

The product:

$$
QK^T
$$

computes all compatibility scores between all Queries and all Keys.

If:

$$
Q \in \mathbb{R}^{T \times d_k}
$$

and:

$$
K^T \in \mathbb{R}^{d_k \times T}
$$

then:

$$
QK^T \in \mathbb{R}^{T \times T}
$$

Each cell $(i,j)$ indicates the score between:

- the Query of token $i$;

- the Key of token $j$.

```mermaid
flowchart TD
    A["Q : T x d_k"] --> C["QK^T"]
    B["K^T : d_k x T"] --> C
    C --> D["Scores : T x T"]
    D --> E["Score i,j = token i regarde token j"]
```

This matrix is the raw attention matrix.

## 4.1. The intuition behind attention

Imagine a sentence:

```txt
Le chat noir dort
```

We have 4 tokens.

The attention matrix is of size:

$$
4 \times 4
$$

Conceptually:

|Token looking → / Token looked at ↓|Le|chat|noir|dort|
|---|--:|--:|--:|--:|
|Le|score|score|score|score|
|chat|score|score|score|score|
|noir|score|score|score|score|
|dort|score|score|score|score|

Each row corresponds to the token seeking information.

Each column corresponds to the token being looked at.

The row `dort` thus indicates which tokens are used to build the representation of `dort`.

```mermaid
flowchart TD
    A["Ligne i"] --> B["Token i qui regarde"]
    C["Colonne j"] --> D["Token j regardé"]
    B --> E["Case i,j = importance de j pour i"]
    D --> E
```

## 4.1. The intuition behind attention

In the Transformer, we do not simply compute:

$$
softmax$QK^T$V
$$

We compute:

$$
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

Dividing by $\sqrt{d_k}$ stabilizes the scores.

When the dimension $d_k$ is large, the dot products can become very large in absolute value.

If the scores become too large, the softmax becomes overly saturated.

This means it assigns almost all weight to a single token and almost zero to the others.

```mermaid
flowchart TD
    A["d_k grand"] --> B["Produits scalaires plus grands"]
    B --> C["Softmax saturé"]
    C --> D["Gradients moins utiles"]
    D --> E["Entraînement moins stable"]

    B --> F["Division par sqrt(d_k)"]
    F --> G["Scores stabilisés"]
```

We will revisit this formula more formally in Chapter 5.

## 4.1. The intuition behind attention

The central formula is:

$$
\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

It contains the entire mechanism:

1. $QK^T$ computes the compatibilities;
2. division by $\sqrt{d_k}$ stabilizes the scores;
3. the softmax transforms the scores into weights;
4. multiplication by $V$ produces the contextualized representations.

```mermaid
flowchart LR
    Q["Q"] --> A["QK^T"]
    K["K"] --> A
    A --> B["/ sqrt(d_k)"]
    B --> C["Softmax"]
    C --> D["Poids d'attention"]
    D --> E["× V"]
    V --> E
    E --> F["Sortie"]
```

This formula will be studied in detail in the next chapter.

## 4.1. The Intuition of Attention

Attention is fully differentiable.

This means we can train the matrices $W_Q$, $W_K$, $W_V$ via backpropagation.

The model therefore learns:
- which Queries to produce;
- which Keys to produce;
- which Values to transmit;
- which relationships between tokens are useful.

```mermaid
flowchart TD
    A["Erreur de prédiction"] --> B["Rétropropagation"]
    B --> C["Mise à jour de W_Q"]
    B --> D["Mise à jour de W_K"]
    B --> E["Mise à jour de W_V"]
    C --> F["Meilleures Queries"]
    D --> G["Meilleures Keys"]
    E --> H["Meilleures Values"]
```

Attention is therefore not manually programmed.

It is learned from the data.

## 4.1. The Intuition of Attention

It is tempting to say:

> The attention weights explain what the model is looking at.

This is partially true, but caution is required.

The attention matrices can provide interesting insights.

For example, an attention head may appear to link:
- a verb to its subject;
- a pronoun to its antecedent;
- an opening parenthesis to a closing parenthesis;
- a token to punctuation.

However, attention weights are not always a complete explanation of the model's reasoning.

```mermaid
flowchart TD
    A["Poids d'attention"] --> B["Indications utiles"]
    A --> C["Visualisations possibles"]
    A --> D["Pas une explication complète"]
```

Attention is an internal mechanism, but interpreting it naively can be misleading.

Consider the sentence:

```txt
Marie a donné son livre à Julie parce qu’elle partait.
```

The pronoun `elle` (“she”) is ambiguous.

It can refer to:
- Marie;
- Julie.

The model must use context to decide.

Attention can learn to link `elle` to a likely antecedent.

```mermaid
flowchart LR
    A["Marie"] -. "antécédent possible" .-> E["elle"]
    B["Julie"] -. "antécédent possible" .-> E
    C["partait"] -. "indice contextuel" .-> E
```

This type of relationship is precisely what attention helps model.

In code, attention can link structural elements.

Example:

```js
function add(a, b) {
  return a + b;
}
```

The model can learn to link:
- `function` to the function name;
- parameters `a`, `b` to their usage;
- the opening brace to the closing brace;
- `return` to the returned expression.

```mermaid
flowchart TD
    A["function"] --> B["add"]
    C["paramètre a"] -.-> D["usage a"]
    E["paramètre b"] -.-> F["usage b"]
    G["{"] -.-> H["}"]
    I["return"] --> J["a + b"]
```

This explains why Transformers are particularly well-suited for code generation and comprehension tasks.

Not all attention mechanisms look in the same directions.

In an encoder-only model, such as BERT, each token can look left and right.

This is bidirectional attention.

```mermaid
flowchart LR
    A["Token gauche"] <--> B["Token courant"]
    B <--> C["Token droite"]
```

In a decoder-only model, such as GPT, a token should only look at previous tokens.

This is causal attention.

```mermaid
flowchart LR
    A["Token 1"] --> D["Token courant"]
    B["Token 2"] --> D
    C["Token 3"] --> D
    E["Token futur"] -. "masqué" .-> D
```

The difference does not come from $Q$, $K$, $V$, but from the **attention mask**, which we will study later.

One of the major advantages of attention is that scores between tokens can be computed via large matrix multiplications.

GPUs are highly efficient at performing these operations.

```mermaid
flowchart TD
    A["Tous les tokens"] --> B["Matrices Q, K, V"]
    B --> C["Multiplication QK^T"]
    C --> D["Softmax"]
    D --> E["Multiplication par V"]
    E --> F["Sortie contextualisée"]
```

Unlike RNNs, we do not need to wait for the previous token's state to be computed before processing the next token.

This parallelization is one of the reasons for Transformers' success at large scale.

Global attention between all tokens, however, comes at a cost.

If we have $T$ tokens, the attention matrix contains:

$$
T \times T
$$

scores.

Thus, the cost increases approximately as:

$$
O(T^2)
$$

Examples:

| Length $T$ | Number of scores ($T^2$) |
|------------|--------------------------|
| 128        | 16,384                   |
| 1,024      | 1,048,576                |
| 8,192      | 67,108,864               |
| 32,768     | 1,073,741,824            |

```mermaid
flowchart TD
    A["Longueur T"] --> B["Matrice T x T"]
    B --> C["Mémoire O(T²)"]
    B --> D["Calcul O(T²)"]
    C --> E["Problème des longs contextes"]
    D --> E
```

This is why long contexts are costly for classical Transformers.

We can also view attention as a routing mechanism.

Each token decides which information should be routed to it.

For example:

```txt
Le chat noir dort sur le canapé.
```

The token `dort` (“sleeps”) may receive information from `chat` (“cat”).

The token `noir` (“black”) may receive information from `chat` (“cat”).

The token `canapé` (“sofa”) may receive information from `sur` (“on”).

```mermaid
flowchart TD
    A["chat"] --> D["dort"]
    A --> C["noir"]
    E["sur"] --> F["canapé"]
    B["Le"] --> A
```

Attention thus allows for the gradual construction of a rich representation of the sequence.

A single attention layer can learn different types of relationships.

For example:

- subject-verb relationship;

- determiner-noun relationship;

- adjective-noun relationship;

- pronoun-antecedent relationship;

- opening-closing parenthesis relationship;

- function-call relationship;

- question-answer relationship.

```mermaid
flowchart TD
    A["Attention"] --> B["Relations syntaxiques"]
    A --> C["Relations sémantiques"]
    A --> D["Relations de référence"]
    A --> E["Relations structurelles"]
```

However, in practice, a single attention layer is not always sufficient.

This is why Transformers use **multi-head attention**, which we will study in Chapter 6.

An attention layer builds an initial contextualized representation.

But deep models stack multiple layers.

Each layer can refine the representations.

```mermaid
flowchart TD
    A["Embeddings initiaux"] --> B["Attention couche 1"]
    B --> C["Relations simples"]
    C --> D["Attention couche 2"]
    D --> E["Relations plus abstraites"]
    E --> F["Attention couche 3"]
    F --> G["Représentations complexes"]
```

In the early layers, the model may learn local or lexical relationships.

In deeper layers, it may learn more abstract relationships.

This idea should be taken with caution, but it provides a good pedagogical intuition.

An essential idea is that context is not fixed.

For each token, the model builds a different context.

In the sentence:

```txt
Le chat noir dort sur le canapé.
```

The useful context for `chat` is not exactly the same as for `canapé`.

```mermaid
flowchart TD
    A["Token : chat"] --> B["Contexte : Le, noir, dort"]
    C["Token : canapé"] --> D["Contexte : sur, le, dort"]
    E["Token : dort"] --> F["Contexte : chat, canapé"]
```

Attention thus produces a context **specific to each position**.

This is very different from a single global representation of the sentence.

Historically, attention has been very important in machine translation.

Consider:

```txt
The black cat sleeps.
```

and its translation:

```txt
Le chat noir dort.
```

When the model generates `chat`, it must look at `cat`.

When it generates `noir`, it must look at `black`.

When it generates `dort`, it must look at `sleeps`.

```mermaid
flowchart LR
    A["The"] -.-> E["Le"]
    B["black"] -.-> G["noir"]
    C["cat"] -.-> F["chat"]
    D["sleeps"] -.-> H["dort"]
```

Attention thus allows for the construction of flexible alignments between source and target tokens.

In the original Transformer, this idea was generalized and integrated throughout.

We must distinguish two forms of attention.

### Self-attention

Tokens within the same sequence look at each other.

```mermaid
flowchart LR
    A["Séquence X"] --> B["Q, K, V issus de X"]
    B --> C["Self-attention"]
```

### Cross-attention

One sequence looks at another sequence.

In an encoder-decoder model, the decoder produces Queries, while the encoder provides Keys and Values.

```mermaid
flowchart LR
    A["Decoder states"] --> Q["Queries"]
    B["Encoder states"] --> K["Keys"]
    B --> V["Values"]
    Q --> C["Cross-attention"]
    K --> C
    V --> C
```

Cross-attention is essential for translation, summarization, and multimodal models.

In the original Transformer, we find several uses of attention:

- self-attention in the encoder;

- masked self-attention in the decoder;

- encoder-decoder attention in the decoder.

```mermaid
flowchart TD
    A["Encoder"] --> B["Self-attention bidirectionnelle"]
    C["Decoder"] --> D["Masked self-attention"]
    C --> E["Encoder-decoder attention"]
    A --> E
```

We will detail this architecture in the following chapters.

For now, we must thoroughly master the basic mechanism.

We can retain this analogy:

```txt
Query = ce que je cherche
Key   = ce que les autres annoncent comme contenu
Value = ce que les autres transmettent réellement
```

For each token:

1. we produce a Query;

2. we compare this Query to the Keys of all tokens;

3. we obtain scores;

4. we transform these scores into weights;

5. we mix the Values according to these weights;

6. we obtain a new contextualized representation.

```mermaid
flowchart TD
    A["Je cherche"] --> B["Query"]
    C["Les autres décrivent ce qu'ils peuvent fournir"] --> D["Keys"]
    B --> E["Compatibilité"]
    D --> E
    E --> F["Poids"]
    G["Informations transmises"] --> H["Values"]
    F --> I["Mélange"]
    H --> I
    I --> J["Contexte"]
```

## 4.1. Full Example and Limitations of Interpretation

Consider a short sentence:

```txt
Le chat dort
```

We want to build the contextualized representation of `dort`.

### Step 1: Produce Query, Keys, Values

The token `dort` produces a Query.

All tokens produce Keys and Values.

```mermaid
flowchart TD
    A["dort"] --> Q["Query de dort"]

    B["Le"] --> K1["Key Le"]
    C["chat"] --> K2["Key chat"]
    D["dort"] --> K3["Key dort"]

    B --> V1["Value Le"]
    C --> V2["Value chat"]
    D --> V3["Value dort"]
```

### Step 2: Compare Query and Keys

```txt
score(dort, Le)
score(dort, chat)
score(dort, dort)
```

### Step 3: Apply softmax

```txt
scores → poids d’attention
```

### Step 4: Mix the Values

```txt
nouveau vecteur de dort =
poids_Le × Value(Le)
+ poids_chat × Value(chat)
+ poids_dort × Value(dort)
```

The result is a representation of `dort` containing context.

It is important to understand that the model does not explicitly receive rules such as:

```txt
Un verbe doit regarder son sujet.
```

It learns these regularities from the data.

During training, if looking at the subject helps better predict, translate, or complete a sentence, then the parameters $W_Q$, $W_K$, $W_V$ will be adjusted to make this relationship easier to use.

```mermaid
flowchart TD
    A["Données d'entraînement"] --> B["Prédictions"]
    B --> C["Erreur"]
    C --> D["Rétropropagation"]
    D --> E["Paramètres d'attention ajustés"]
    E --> F["Relations utiles mieux capturées"]
```

Attention is therefore a learned mechanism, not a set of hand-coded linguistic rules.

Attention is powerful, but it does not constitute the entire Transformer.

It mainly allows mixing information between tokens.

However, a Transformer block also contains:

- linear projections;

- residual connections;

- normalization;

- a feed-forward network;

- sometimes dropout;

- masks;

- multiple attention heads.

```mermaid
flowchart TD
    A["Attention"] --> B["Mélange d'informations entre tokens"]
    C["Feed-forward"] --> D["Transformation non linéaire par token"]
    E["Résidus"] --> F["Stabilité du gradient"]
    G["Normalisation"] --> H["Stabilité de l'entraînement"]
```

Therefore, we should not reduce the entire Transformer to attention, even though attention is its central mechanism.

Attention allows a token to look at other tokens, but this does not mean the model fully understands everything perfectly.

Several limitations exist:

- scores may be unevenly distributed;

- long sequences remain costly;

- some relationships may be ignored;

- attention depends on training data;

- internal representations remain difficult to interpret.

```mermaid
flowchart TD
    A["Attention"] --> B["Accès direct aux tokens"]
    A --> C["Mais pas compréhension parfaite"]
    C --> D["Limites d'entraînement"]
    C --> E["Limites de contexte"]
    C --> F["Limites d'interprétation"]
```

Attention is a powerful tool, not a guarantee of reliable reasoning.

A high attention weight may indicate that a token contributes strongly to a representation.

But this does not always mean that the token is the main cause of the final decision.

The representations then pass through:

- other layers;

- other heads;

- feed-forward networks;

- normalizations;

- an output head.

```mermaid
flowchart TD
    A["Poids d'attention"] --> B["Contribution locale"]
    B --> C["Couches suivantes"]
    C --> D["Décision finale"]
    E["Interprétation prudente"] --> A
```

We must therefore be cautious when visualizing attention maps.

```mermaid
flowchart TD
    A["Entrée X"] --> B["Projections linéaires"]
    B --> Q["Queries Q"]
    B --> K["Keys K"]
    B --> V["Values V"]

    Q --> S["Scores QK^T"]
    K --> S
    S --> N["Division par sqrt(d_k)"]
    N --> SM["Softmax"]
    SM --> W["Poids d'attention"]
    W --> O["Somme pondérée des Values"]
    V --> O
    O --> Y["Sortie contextualisée"]
```

This schema is the basis for almost all Transformers.

---

# 5. Detailed Scaled Dot-Product Attention

## 5.1. From Intuition to Formula

In Chapter 4, we understood attention with a simple intuition:

> To build a token's representation, we look at other tokens with different weights.

For example, in the sentence:

```txt
Le chat noir dort.
```

to build the representation of the token `dort`, the model may assign a high weight to `chat`.

```mermaid
flowchart LR
    A["Le"] -. "faible" .-> D["dort"]
    B["chat"] -. "fort" .-> D
    C["noir"] -. "moyen" .-> D
    D -. "moyen" .-> D
```

But this intuition must now be translated into matrix calculations.

The question becomes:

> How can we automatically calculate these attention weights from token vectors?

The answer is Scaled Dot-Product Attention.

The full formula is:

$$
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

We can read it in four steps.

```mermaid
flowchart TD
    Q["Q : Queries"] --> M["QK^T"]
    K["K : Keys"] --> M

    M --> S["Division par sqrt(d_k)"]
    S --> SM["Softmax"]
    SM --> P["Poids d'attention"]

    P --> O["Multiplication par V"]
    V["V : Values"] --> O

    O --> Y["Sortie contextualisée"]
```

Step by step:

1. $QK^T$ calculates compatibility scores between tokens.

2. $\frac{QK^T}{\sqrt{d_k}}$ stabilizes the scale of the scores.

3. (softmax(...)) transforms the scores into attention weights.

4. Multiplying by $V$ mixes token information according to these weights.

We start with a sequence represented by a matrix:

$$
X \in \mathbb{R}^{T \times d_{model}}
$$

where:

- $T$ is the number of tokens;

- $d_{model}$ is the model dimension.

To obtain $Q$, $K$, and $V$, we apply three learned linear projections:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

with:

$$
W_Q \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_K \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_V \in \mathbb{R}^{d_{model} \times d_v}
$$

Therefore:

$$
Q \in \mathbb{R}^{T \times d_k}
$$

$$
K \in \mathbb{R}^{T \times d_k}
$$

$$
V \in \mathbb{R}^{T \times d_v}
$$

```mermaid
flowchart LR
    X["X : T x d_model"] --> WQ["W_Q"]
    X --> WK["W_K"]
    X --> WV["W_V"]

    WQ --> Q["Q : T x d_k"]
    WK --> K["K : T x d_k"]
    WV --> V["V : T x d_v"]
```

The matrices $W_Q$, $W_K$, and $W_V$ are learned during training.

A natural question is:

> Why not use $X$ directly for everything?

We could imagine comparing tokens directly with their embeddings.

But the Transformer learns three different roles:

| Matrix | Role                                                     |
| ------- | -------------------------------------------------------- |
| $Q$     | What each token is searching for                         |
| $K$     | What each token announces as available information       |
| $V$     | What each token actually transmits                       |

These roles do not necessarily need to be represented in the same space.

For example, a token might be very useful as transmitted information but not searched for in the same way depending on the context.

```mermaid
flowchart TD
    X["Représentation du token"] --> Q["Query : chercher"]
    X --> K["Key : être trouvé"]
    X --> V["Value : transmettre"]
```

The projections $W_Q$, $W_K$, $W_V$ therefore give the model the freedom to learn specialized spaces.

The dot product between two vectors measures their compatibility.

If we have:

$$
q_i \in \mathbb{R}^{d_k}
$$

and:

$$
k_j \in \mathbb{R}^{d_k}
$$

then their dot product is:

$$
q_i \cdot k_j = \sum_{\ell=1}^{d_k} q_{i,\ell}k_{j,\ell}
$$

This number indicates how compatible the Query of token $i$ is with the Key of token $j$.

```mermaid
flowchart TD
    A["Query du token i"] --> C["Produit scalaire"]
    B["Key du token j"] --> C
    C --> D["Score de compatibilité i,j"]
```

If the score is high, token $i$ likely needs to pay attention to token $j$.

Suppose we are processing the sentence:

```txt
Le chat dort.
```

For the token `dort`, the Query might search for:

```txt
Quel est le sujet de l’action ?
```

The Key of token `chat` might match:

```txt
Je suis un nom, sujet potentiel.
```

The compatibility is therefore strong.

The Key of token `.` is less relevant.

```mermaid
flowchart LR
    Q["Query de dort : cherche sujet"] --> K1["Key de chat : sujet possible"]
    Q --> K2["Key du point : ponctuation"]

    K1 --> S1["Score élevé"]
    K2 --> S2["Score faible"]
```

The dot product is the numerical way to compute this compatibility.

For a sequence of $T$ tokens, we need to compare each Query with each Key.

We could do this pair by pair, but that would be inefficient.

Instead, we use matrix multiplication:

$$
QK^T
$$

If:

$$
Q \in \mathbb{R}^{T \times d_k}
$$

and:

$$
K^T \in \mathbb{R}^{d_k \times T}
$$

then:

$$
QK^T \in \mathbb{R}^{T \times T}
$$

Each element of this matrix is:

$$
$QK^T$_{ij} = q_i \cdot k_j
$$

```mermaid
flowchart TD
    Q["Q : T x d_k"] --> M["QK^T"]
    KT["K^T : d_k x T"] --> M
    M --> S["Scores : T x T"]
```

The cell $(i,j)$ means:

> How much should token *$i$* pay attention to token $j$?

Take a sequence of 4 tokens:

```txt
Le chat noir dort
```

The matrix $QK^T$ contains the following scores:

| Token looking / Token looked at | Le | chat | noir | dort |
|---|--:|--:|--:|--:|
| Le | score | score | score | score |
| chat | score | score | score | score |
| noir | score | score | score | score |
| dort | score | score | score | score |

Each row corresponds to a token searching for information.

Each column corresponds to a token that can be looked at.

```mermaid
flowchart TD
    A["Ligne i"] --> B["Token i qui cherche"]
    C["Colonne j"] --> D["Token j regardé"]
    B --> E["Score i,j"]
    D --> E
```

The row corresponding to `dort` tells us which tokens are important for building the representation of `dort`.

This is called **Dot-Product Attention** because the attention scores are computed using dot products.

In English:

```txt
dot product = produit scalaire
```

The part:

$$
QK^T
$$

is therefore the **dot-product** part of the formula.

```mermaid
flowchart LR
    A["Query"] --> C["Dot product"]
    B["Key"] --> C
    C --> D["Score d'attention"]
```

This method is simple, fast, and very efficient on GPUs, as it reduces to matrix multiplications.

## 5.1. Why the scaling factor is necessary

We refer to **Scaled Dot-Product Attention** because the scores are divided by:

$$
\sqrt{d_k}
$$

The term **scaled** means that we rescale the scores before applying softmax.

The formula without scaling would be:

$$
softmax$QK^T$V
$$

The actual formula is:

$$
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

```mermaid
flowchart LR
    A["QK^T"] --> B["Scores bruts"]
    B --> C["Division par sqrt(d_k)"]
    C --> D["Scores stabilisés"]
```

We will now understand why this division is necessary.

As the dimension $d_k$ increases, dot products tend to become larger in absolute value.

Why?

Because a dot product sums $d_k$ terms:

$$
q_i \cdot k_j = \sum_{\ell=1}^{d_k} q_{i,\ell}k_{j,\ell}
$$

The larger $d_k$ is, the more terms we sum.

Even if each term is moderate, the sum can become large.

```mermaid
flowchart TD
    A["d_k petit"] --> B["Peu de termes additionnés"]
    B --> C["Scores modérés"]

    D["d_k grand"] --> E["Beaucoup de termes additionnés"]
    E --> F["Scores plus grands"]
```

Scores that are too large cause problems for softmax.

Softmax transforms scores into weights.

If scores are moderate, it produces a reasonably usable distribution.

Example:

```txt
scores = [1, 2, 3]
softmax ≈ [0.09, 0.24, 0.67]
```

But if the scores are very large:

```txt
scores = [10, 20, 30]
softmax ≈ [0.00, 0.00, 1.00]
```

The softmax becomes saturated: almost all the weight goes to the largest score.

```mermaid
flowchart TD
    A["Scores très grands"] --> B["Softmax saturé"]
    B --> C["Un poids ≈ 1"]
    B --> D["Autres poids ≈ 0"]
    C --> E["Gradient moins informatif"]
    D --> E
```

This can make learning less stable.

Dividing by $\sqrt{d_k}$ serves to keep the scores within a reasonable scale.

Intuitively:

- the dot product sums $d_k$ contributions;

- its variance increases with $d_k$;

- dividing by $\sqrt{d_k}$ compensates for this increase.

Thus, the scores sent to the softmax remain more stable.

```mermaid
flowchart TD
    A["Produit scalaire QK^T"] --> B["Scores trop grands si d_k élevé"]
    B --> C["Division par sqrt(d_k)"]
    C --> D["Scores mieux calibrés"]
    D --> E["Softmax moins saturé"]
    E --> F["Entraînement plus stable"]
```

This normalization factor is a small modification, but it is very important in practice.

Suppose the components of $q$ and $k$ are variables with mean 0 and variance 1.

The dot product is:

$$
q \cdot k = \sum_{\ell=1}^{d_k} q_\ell k_\ell
$$

Each term $q_\ell k_\ell$ has approximately constant variance.

When we sum $d_k$ terms, the total variance increases proportionally to $d_k$.

The standard deviation therefore increases as:

$$
\sqrt{d_k}
$$

Dividing by $\sqrt{d_k}$ brings the standard deviation back to a more stable scale.

```mermaid
flowchart LR
    A["Somme de d_k termes"] --> B["Variance augmente avec d_k"]
    B --> C["Écart-type augmente avec sqrt(d_k)"]
    C --> D["Division par sqrt(d_k)"]
    D --> E["Échelle stabilisée"]
```

We don't need to remember the entire derivation, but we must remember the idea:

> Scaling prevents attention scores from becoming too large as the dimension increases.

After dividing by $\sqrt{d_k}$, we apply the softmax.

But note: the softmax is applied **row-wise** on the score matrix.

Why?

Because each row corresponds to a token looking at all other tokens.

For each token $i$, we want a weight distribution over tokens $j$.

Thus, for each row:

$$
\sum_{j=1}^{T} \alpha_{ij} = 1
$$

where $\alpha_{ij}$ is the attention weight from token $i$ to token $j$.

```mermaid
flowchart TD
    A["Scores : T x T"] --> B["Softmax ligne par ligne"]
    B --> C["Poids : T x T"]
    C --> D["Chaque ligne somme à 1"]
```

Each token therefore has its own attention distribution.

Suppose we have the sentence:

```txt
Le chat dort
```

After softmax, we can obtain a conceptual matrix:

| Query token / Key token | Le | chat | dort |
|---|--:|--:|--:|
| Le | 0.60 | 0.30 | 0.10 |
| chat | 0.20 | 0.50 | 0.30 |
| dort | 0.10 | 0.70 | 0.20 |

Interpretation:

- `Le` (“the”) attends mainly to itself;

- `chat` (“cat”) attends mainly to itself, but also to `dort` (“sleeps”);

- `dort` attends mainly to `chat`.

Each row sums to 1.

```mermaid
flowchart TD
    A["Ligne Le"] --> B["Distribution sur Le, chat, dort"]
    C["Ligne chat"] --> D["Distribution sur Le, chat, dort"]
    E["Ligne dort"] --> F["Distribution sur Le, chat, dort"]
```

Once we have the attention weights:

$$
A = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

we compute:

$$
AV
$$

If:

$$
A \in \mathbb{R}^{T \times T}
$$

and:

$$
V \in \mathbb{R}^{T \times d_v}
$$

then:

$$
AV \in \mathbb{R}^{T \times d_v}
$$

```mermaid
flowchart LR
    A["A : T x T"] --> O["AV"]
    V["V : T x d_v"] --> O
    O --> Y["Sortie : T x d_v"]
```

Each row of $AV$ is a weighted sum of the Values.

The output for token $i$ is:

$$
y_i = \sum_{j=1}^{T} \alpha_{ij}v_j
$$

where:

- $y_i$ is the new representation of token $i$;

- $\alpha_{ij}$ is the weight given by token $i$ to token $j$;

- $v_j$ is the Value of token $j$.

In other words:

> The new representation of a token is a mixture of information carried by all tokens, weighted by their relevance.

```mermaid
flowchart TD
    A["Poids alpha_i1"] --> S["Somme pondérée"]
    B["Value v1"] --> S

    C["Poids alpha_i2"] --> S
    D["Value v2"] --> S

    E["Poids alpha_i3"] --> S
    F["Value v3"] --> S

    S --> Y["Sortie y_i"]
```

This is where attention truly produces a contextualized representation.

## 5.1. From Intuition to Formula

Let's recap the dimensions in the case of a single sequence.

We have:

$$
X \in \mathbb{R}^{T \times d_{model}}
$$

Projections:

$$
W_Q \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_K \in \mathbb{R}^{d_{model} \times d_k}
$$

$$
W_V \in \mathbb{R}^{d_{model} \times d_v}
$$

Therefore:

$$
Q \in \mathbb{R}^{T \times d_k}
$$

$$
K \in \mathbb{R}^{T \times d_k}
$$

$$
V \in \mathbb{R}^{T \times d_v}
$$

Scores:

$$
QK^T \in \mathbb{R}^{T \times T}
$$

Weights:

$$
A \in \mathbb{R}^{T \times T}
$$

Output:

$$
Y = AV \in \mathbb{R}^{T \times d_v}
$$

```mermaid
flowchart TD
    X["X : T x d_model"] --> Q["Q : T x d_k"]
    X --> K["K : T x d_k"]
    X --> V["V : T x d_v"]

    Q --> S["QK^T : T x T"]
    K --> S

    S --> A["A : T x T"]
    A --> Y["Y : T x d_v"]
    V --> Y
```

## 5.1. From Intuition to Formula

In practice, we process multiple sequences in parallel.

The input often has the form:

$$
X \in \mathbb{R}^{B \times T \times d_{model}}
$$

where:

- $B$ is the batch size;

- $T$ is the sequence length;

- $d_{model}$ is the dimension of the model.

After projection:

$$
Q \in \mathbb{R}^{B \times T \times d_k}
$$

$$
K \in \mathbb{R}^{B \times T \times d_k}
$$

$$
V \in \mathbb{R}^{B \times T \times d_v}
$$

For each element in the batch, we compute an attention matrix:

$$
A \in \mathbb{R}^{B \times T \times T}
$$

The output is:

$$
Y \in \mathbb{R}^{B \times T \times d_v}
$$

```mermaid
flowchart TD
    X["X : B x T x d_model"] --> Q["Q : B x T x d_k"]
    X --> K["K : B x T x d_k"]
    X --> V["V : B x T x d_v"]

    Q --> S["Scores : B x T x T"]
    K --> S

    S --> A["Poids : B x T x T"]
    A --> Y["Y : B x T x d_v"]
    V --> Y
```

The batch therefore adds an external dimension, but the mechanism remains the same.

## 5.1. From Intuition to Formula

Take a very short sequence of two tokens:

```txt
A B
```

We will use a very small dimension:

$$
d_k = 2
$$

and:

$$
d_v = 2
$$

Assume we have:

$$
Q =
\begin{bmatrix}
1 & 0 \\
0 & 1
\end{bmatrix}
$$

$$
K =
\begin{bmatrix}
1 & 0 \\
1 & 1
\end{bmatrix}
$$

$$
V =
\begin{bmatrix}
2 & 0 \\
0 & 4
\end{bmatrix}
$$

We will compute:

$$
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{2}}\right)V
$$

## 5.1. From Intuition to Formula

We have:

$$
K =
\begin{bmatrix}
1 & 0 \\
1 & 1
\end{bmatrix}
$$

Therefore:

$$
K^T =
\begin{bmatrix}
1 & 1 \\
0 & 1
\end{bmatrix}
$$

```mermaid
flowchart LR
    K["K"] --> KT["K^T"]
```

Transposition turns rows into columns.

## 5.1. From Intuition to Formula

We have:

$$
Q =
\begin{bmatrix}
1 & 0 \\
0 & 1
\end{bmatrix}
$$

and:

$$
K^T =
\begin{bmatrix}
1 & 1 \\
0 & 1
\end{bmatrix}
$$

Therefore:

$$
QK^T =
\begin{bmatrix}
1 & 1 \\
0 & 1
\end{bmatrix}
$$

Interpretation:

- token 1 has a score of 1 with token 1;

- token 1 has a score of 1 with token 2;

- token 2 has a score of 0 with token 1;

- token 2 has a score of 1 with token 2.

```mermaid
flowchart TD
    Q["Q"] --> S["QK^T"]
    KT["K^T"] --> S
    S --> R["Scores bruts"]
```

## 5.1. From Intuition to Formula

Here:

$$
d_k = 2
$$

so:

$$
\sqrt{d_k} = \sqrt{2} \approx 1.414
$$

We divide the scores:

$$
\frac{QK^T}{\sqrt{2}} =
\begin{bmatrix}
0.707 & 0.707 \\
0 & 0.707
\end{bmatrix}
$$

```mermaid
flowchart LR
    A["Scores bruts"] --> B["Division par sqrt(2)"]
    B --> C["Scores stabilisés"]
```

## 5.1. From Intuition to Formula

We now apply softmax to each row.

First row:

$$
[0.707, 0.707]
$$

Both scores are equal, so:

$$
softmax([0.707, 0.707]) = [0.5, 0.5]
$$

Second row:

$$
[0, 0.707]
$$

Approximate calculation:

$$
e^0 = 1
$$

$$
e^{0.707} \approx 2.028
$$

Sum:

$$
1 + 2.028 = 3.028
$$

Therefore:

$$
softmax([0, 0.707]) \approx [0.330, 0.670]
$$

The attention matrix becomes:

$$
A =
\begin{bmatrix}
0.5 & 0.5 \\
0.330 & 0.670
\end{bmatrix}
$$

```mermaid
flowchart TD
    S["Scores stabilisés"] --> SM["Softmax ligne par ligne"]
    SM --> A["Poids d'attention"]
```

## 5.1. From Intuition to Formula

We have:

$$
A =
\begin{bmatrix}
0.5 & 0.5 \\
0.330 & 0.670
\end{bmatrix}
$$

and:

$$
V =
\begin{bmatrix}
2 & 0 \\
0 & 4
\end{bmatrix}
$$

We compute:

$$
AV =
\begin{bmatrix}
0.5 & 0.5 \\
0.330 & 0.670
\end{bmatrix}
\begin{bmatrix}
2 & 0 \\
0 & 4
\end{bmatrix}
$$

First row:

$$
0.5[2,0] + 0.5[0,4] = [1,2]
$$

Second row:

$$
0.330[2,0] + 0.670[0,4] = [0.660,2.680]
$$

Therefore:

$$
Y =
\begin{bmatrix}
1 & 2 \\
0.660 & 2.680
\end{bmatrix}
$$

```mermaid
flowchart TD
    A["Poids d'attention A"] --> M["A x V"]
    V["Values V"] --> M
    M --> Y["Sortie Y"]
```

We have obtained a new representation for each of the two tokens.

## 5.1. From Intuition to Formula

In this example:

- the first token looks at both tokens with equal weight;

- the second token looks more at the second token;

- the output is a weighted mix of the Values.

The first output:

$$
[1,2]
$$

is exactly the average of:

$$
[2,0]
$$

and:

$$
[0,4]
$$

The second output:

$$
[0.660,2.680]
$$

is closer to the second Value, since the weight 0.670 is stronger.

This illustrates the fundamental principle:

> Attention does not simply copy a token; it mixes information according to learned weights.

## 5.1. From Intuition to Formula

Each row of the output potentially depends on all rows of $V$.

In other words, the final representation of a token depends on other tokens.

If we modify a token in the sequence, its Key and Value change, so the outputs may change.

```mermaid
flowchart TD
    A["Token 1"] --> QKV["Q, K, V"]
    B["Token 2"] --> QKV
    C["Token 3"] --> QKV

    QKV --> ATT["Attention"]
    ATT --> Y1["Sortie token 1 contextualisée"]
    ATT --> Y2["Sortie token 2 contextualisée"]
    ATT --> Y3["Sortie token 3 contextualisée"]
```

It is this mutual dependency that makes attention so powerful for representing sequences.

One of the major strengths of Scaled Dot-Product Attention is that it can be formulated using matrix operations.

These operations are highly efficient on GPUs:

- matrix multiplication $QK^T$;
- softmax;
- matrix multiplication with $V$.

```mermaid
flowchart LR
    A["Multiplication matricielle"] --> B["GPU efficace"]
    C["Softmax vectorisé"] --> B
    D["Multiplication par V"] --> B
    B --> E["Entraînement parallèle"]
```

Unlike RNNs, we do not need to compute states sequentially over time.

This explains a significant part of the success of Transformers.

The matrix $QK^T$ has a size of:

$$
T \times T
$$

Therefore, the number of attention scores increases as:

$$
T^2
$$

If $T = 1,000$, we have:

$$
1,000,000
$$

scores.

If $T = 10,000$, we have:

$$
100,000,000
$$

scores.

```mermaid
flowchart TD
    A["Longueur de séquence T"] --> B["Scores T x T"]
    B --> C["Coût mémoire O(T²)"]
    B --> D["Coût calculatoire O(T²)"]
```

Attention is therefore highly parallelizable, but not free.

The quadratic cost is one of the major challenges for Transformers with long contexts.

## 5.1. Masks, Causality, and Weighted Averages

In some cases, we do not want all tokens to be able to look at all other tokens.

For example, in a generative model, the token at position $i$ should not look at future tokens.

We then apply a mask before the softmax.

```mermaid
flowchart TD
    A["Scores QK^T / sqrt(d_k)"] --> B["Application du masque"]
    B --> C["Positions interdites = -inf"]
    C --> D["Softmax"]
    D --> E["Poids d'attention autorisés"]
```

The mask modifies the scores before the softmax.

Forbidden positions receive a very negative value, often represented as:

$$
-\infty
$$

After softmax, their weight becomes 0.

We will detail masks in a specific chapter, but it is important to know now where they come into play.

In a sequence of 4 tokens:

```txt
t1 t2 t3 t4
```

a causal model allows:

- (t1) to look only at (t1);
- (t2) to look at (t1, t2);
- (t3) to look at (t1, t2, t3);
- (t4) to look at (t1, t2, t3, t4).

Allowed matrix:

| Token looking / Token looked at | t1 | t2 | t3 | t4 |
|---|--:|--:|--:|--:|
| t1 | yes | no | no | no |
| t2 | yes | yes | no | no |
| t3 | yes | yes | yes | no |
| t4 | yes | yes | yes | yes |

```mermaid
flowchart TD
    A["Scores complets"] --> B["Masque causal triangulaire"]
    B --> C["Les tokens futurs sont interdits"]
```

This allows the model to generate text without cheating.

In a standard encoder, such as the original Transformer encoder or BERT, each token can look at all other tokens.

The attention matrix is therefore not causally masked.

```mermaid
flowchart LR
    A["Token 1"] <--> B["Token 2"]
    A <--> C["Token 3"]
    B <--> C
    C <--> D["Token 4"]
    A <--> D
```

This is useful for comprehension tasks:

- classification;
- information extraction;
- masked token prediction;
- sentence representation;
- text analysis.

But it is not suitable as-is for autoregressive generation, as the model would see the future.

We can also understand Scaled Dot-Product Attention as an adaptive weighted average.

For each token:

1. we calculate which tokens are relevant;
2. we transform this relevance into weights;
3. we compute a weighted average of the information.

```mermaid
flowchart TD
    A["Pertinence Query-Key"] --> B["Poids d'attention"]
    B --> C["Moyenne pondérée des Values"]
    C --> D["Représentation contextualisée"]
```

The key word is **adaptive**.

The weights depend on:

- the current token;
- other tokens;
- the context;
- learned parameters.

If we did a simple average of embeddings, each token would contribute equally.

For example:

```txt
nouvelle représentation = moyenne de tous les tokens
```

This would be too simplistic.

Attention learns different weights depending on the situation.

```mermaid
flowchart TD
    A["Moyenne simple"] --> B["Tous les tokens ont le même poids"]
    C["Attention"] --> D["Poids différents selon le contexte"]
```

In:

```txt
Le chat dort.
```

for the token `dort`, `chat` should probably count more than the period.

Attention enables this dynamic weighting.

The softmax enforces two important properties:

1. each weight is positive;
2. the sum of weights equals 1.

This makes the weights interpretable as a distribution.

$$
\alpha_{ij} \ge 0
$$

$$
\sum_j \alpha_{ij} = 1
$$

```mermaid
flowchart TD
    A["Scores quelconques"] --> B["Softmax"]
    B --> C["Poids positifs"]
    B --> D["Somme = 1"]
```

Thus, the attention output is a convex combination of the Values.

That is, a form of weighted mixture.

We could imagine other normalization functions.

But softmax has several advantages:

- it is differentiable;
- it emphasizes higher scores;
- it produces positive weights;
- it normalizes each row;
- it is simple to implement;
- it works well empirically.


That said, modern variants sometimes explore other forms of attention, particularly to reduce the cost on long sequences.

We will cover these later in the course.

Attention can be viewed as a form of associative memory.

We have:

- a Query that queries the memory;

- Keys that serve as addresses;

- Values that serve as content.

```mermaid
flowchart TD
    Q["Query : requête"] --> K["Keys : adresses"]
    K --> S["Scores de correspondance"]
    S --> W["Poids"]
    W --> V["Values : contenus"]
    V --> O["Réponse mémoire"]
```

This analogy is very useful:

> Keys allow us to retrieve information, while Values contain the retrieved information.

The Transformer thus learns to create and query a contextual memory at each layer.

We can also draw a parallel with a search engine.

When we perform a search:

```txt
meilleur restaurant italien Lille
```

the engine compares our query with the indexed documents.

It assigns a score to each document, then returns the most relevant ones.

In attention:

- the Query is the search;

- the Keys are the indexed representations;

- the scores indicate relevance;

- the Values are the contents used to produce the response.

```mermaid
flowchart LR
    A["Requête"] --> B["Comparaison avec index"]
    B --> C["Scores"]
    C --> D["Documents pondérés"]
    D --> E["Réponse"]

    F["Query"] --> G["Keys"]
    G --> H["Scores attention"]
    H --> I["Values pondérées"]
    I --> J["Sortie"]
```

The difference is that all of this happens inside the model, in a differentiable manner.

## 5.1. Numerical Stability and Implementation

In practice, the softmax is often computed using a numerical stability trick.

Instead of directly computing:

$$
softmax(s_i) = \frac{e^{s_i}}{\sum_j e^{s_j}}
$$

we first subtract the row maximum:

$$
softmax(s_i) = \frac{e^{s_i - m}}{\sum_j e^{s_j - m}}
$$

where:

$$
m = \max_j(s_j)
$$

This prevents exponentials from becoming too large.

```mermaid
flowchart TD
    A["Scores"] --> B["Soustraction du maximum"]
    B --> C["Exponentielles plus stables"]
    C --> D["Softmax"]
```

This trick does not change the mathematical result, but it avoids computational issues.

We can write the Scaled Dot-Product Attention in pseudocode:

```python
def scaled_dot_product_attention(Q, K, V, mask=None):
    scores = Q @ K.transpose(-2, -1)
    scores = scores / sqrt(d_k)

    if mask is not None:
        scores = scores.masked_fill(mask == 0, -inf)

    weights = softmax(scores, dim=-1)
    output = weights @ V

    return output, weights
```

The typical dimensions are:

```txt
Q : batch x seq_len x d_k
K : batch x seq_len x d_k
V : batch x seq_len x d_v
scores : batch x seq_len x seq_len
weights : batch x seq_len x seq_len
output : batch x seq_len x d_v
```

This pseudocode closely matches what we will find in deep learning libraries.

In PyTorch, we could write a simplified version:

```python
import torch
import math

def scaled_dot_product_attention(Q, K, V, mask=None):
    d_k = Q.size(-1)

    scores = torch.matmul(Q, K.transpose(-2, -1)) / math.sqrt(d_k)

    if mask is not None:
        scores = scores.masked_fill(mask == 0, float("-inf"))

    weights = torch.softmax(scores, dim=-1)
    output = torch.matmul(weights, V)

    return output, weights
```

This function does not yet handle all industrial details:

- dropout;

- multi-head attention;

- memory optimizations;

- reduced floating-point types;

- FlashAttention;

- complex masks.

But it contains the core mathematics.

Assuming:

```python
B = 2
T = 4
d_k = 3
d_v = 5
```

Then:

```python
Q.shape == (2, 4, 3)
K.shape == (2, 4, 3)
V.shape == (2, 4, 5)
```

Calculation:

```python
scores = Q @ K.transpose(-2, -1)
```

Dimensions:

```txt
Q                  : (2, 4, 3)
K.transpose(-2,-1): (2, 3, 4)
scores             : (2, 4, 4)
```

Then:

```python
weights = softmax(scores, dim=-1)
output = weights @ V
```

Dimensions:

```txt
weights : (2, 4, 4)
V       : (2, 4, 5)
output  : (2, 4, 5)
```

```mermaid
flowchart TD
    Q["Q : B x T x d_k"] --> S["Scores : B x T x T"]
    K["K : B x T x d_k"] --> S
    S --> W["Weights : B x T x T"]
    W --> O["Output : B x T x d_v"]
    V["V : B x T x d_v"] --> O
```

Since all operations are differentiable, the gradient can flow through:

- the multiplication by $V$;

- the softmax;

- the division by $\sqrt{d_k}$;

- the product $QK^T$;

- the projections $W_Q$, $W_K$, $W_V$.

```mermaid
flowchart RL
    L["Loss"] --> O["Output"]
    O --> W["Weights"]
    W --> SM["Softmax"]
    SM --> S["Scores"]
    S --> Q["Q"]
    S --> K["K"]
    O --> V["V"]
    Q --> WQ["W_Q"]
    K --> WK["W_K"]
    V --> WV["W_V"]
```

This means the model automatically learns to produce better Queries, Keys, and Values.

During training, if a relationship between two tokens helps reduce the loss, the parameters can adjust to increase the compatibility between their Query and Key.

Example:

```txt
Le chat dort.
```

If linking `dort` to `chat` helps correctly predict or build a better representation, the model can learn to increase the score:

$$
q_{dort} \cdot k_{chat}
$$

```mermaid
flowchart TD
    A["Relation utile : dort -> chat"] --> B["Réduction de la loss"]
    B --> C["Gradient"]
    C --> D["Ajustement de W_Q et W_K"]
    D --> E["Compatibilité plus forte"]
```

Attention is therefore not a hand-written rule.

It is a structure that allows the model to learn useful relationships.

## 5.1. Common Mistakes to Avoid

A common mistake is to believe that $Q$, $K$, $V$ are given directly.

In reality, they are produced by learned projections.

We start from $X$, then compute:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

The matrices $W_Q$, $W_K$, $W_V$ are model parameters.

```mermaid
flowchart TD
    A["X"] --> B["W_Q appris"]
    A --> C["W_K appris"]
    A --> D["W_V appris"]

    B --> E["Q"]
    C --> F["K"]
    D --> G["V"]
```

It is the model that learns how to pose the right questions, how to index tokens, and which information to convey.

Keys and Values serve different roles.

Keys are used to compute the scores.

Values are used to construct the output.

```mermaid
flowchart TD
    K["Keys"] --> S["Scores avec Queries"]
    S --> W["Poids d'attention"]
    V["Values"] --> O["Somme pondérée"]
    W --> O
```

In other words:

- $K$ is used to decide **where to look**;

- $V$ is used to determine **what we retrieve**.

This distinction is fundamental to understanding encoder-decoder architectures and cross-attention.

Attention weights are not the final output of attention.

They are an intermediate step.

The final output is obtained after multiplying by $V$.

$$
A = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

$$
Y = AV
$$

```mermaid
flowchart LR
    A["Poids d'attention"] --> B["Multiplication par V"]
    B --> C["Sortie contextualisée"]
```

The weights tell us where the model is looking.

The output contains the retrieved information.

The softmax does not apply to the entire matrix as a single global distribution.

It applies row by row.

Each token has its own attention distribution.

```mermaid
flowchart TD
    A["Matrice scores T x T"] --> B["Ligne 1 : softmax"]
    A --> C["Ligne 2 : softmax"]
    A --> D["Ligne 3 : softmax"]
    A --> E["..."]
```

If we applied softmax to the entire matrix, we would mix the distributions of all tokens, which would not match the intended mechanism.

If we omit the division by $\sqrt{d_k}$, the model may still function in some small examples.

However, for larger dimensions, the scores risk becoming too large, causing the softmax to saturate.

```mermaid
flowchart TD
    A["Pas de scaling"] --> B["Scores élevés"]
    B --> C["Softmax saturé"]
    C --> D["Apprentissage moins stable"]
```

Scaling is therefore an important part of the formula, not just a decorative detail.

We can summarize the entire mechanism as follows.

Input:

$$
X \in \mathbb{R}^{B \times T \times d_{model}}
$$

Projections:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

Scores:

$$
S = \frac{QK^T}{\sqrt{d_k}}
$$

Weights:

$$
A = softmax(S)
$$

Output:

$$
Y = AV
$$

Compact formula:

$$
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

```mermaid
flowchart TD
    X["Entrée X"] --> WQ["Projection W_Q"]
    X --> WK["Projection W_K"]
    X --> WV["Projection W_V"]

    WQ --> Q["Q"]
    WK --> K["K"]
    WV --> V["V"]

    Q --> S["QK^T"]
    K --> S

    S --> SCALE["Division par sqrt(d_k)"]
    SCALE --> MASK["Masque éventuel"]
    MASK --> SM["Softmax ligne par ligne"]
    SM --> A["Poids d'attention"]

    A --> OUT["Multiplication par V"]
    V --> OUT

    OUT --> Y["Sortie contextualisée"]
```

This schema is probably one of the most important in the course.

---

# 6. Multi-Head Attention

## 6.1. Why Multiple Heads?

In a single attention mechanism, we start from an input:

$$
X \in \mathbb{R}^{T \times d_{model}}
$$

We compute:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

Then:

$$
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

```mermaid
flowchart TD
    X["Entrée X"] --> Q["Q"]
    X --> K["K"]
    X --> V["V"]

    Q --> A["Scaled Dot-Product Attention"]
    K --> A
    V --> A

    A --> Y["Sortie contextualisée"]
```

This attention produces a new representation for each token.

But it only looks at the sequence according to **a single relationship space**.

A sentence often contains multiple types of relationships simultaneously.

Consider:

```txt
Le petit chat noir dort sur le canapé.
```

To understand this sentence, the model may need several types of relationships:

- `petit` (“small”) describes `chat` (“cat”);

- `noir` (“black”) describes `chat` (“cat”);

- `chat` (“cat”) is the subject of `dort` (“sleeps”);

- `sur` (“on”) introduces a location complement;

- `canapé` (“sofa”) is linked to `sur` (“on”).

```mermaid
flowchart TD
    A["chat"] --> B["petit : adjectif"]
    A --> C["noir : adjectif"]
    A --> D["dort : verbe"]
    E["sur"] --> F["canapé : lieu"]
```

A single attention head can learn some of these relationships, but it must represent all of them within a single space.

This can be limiting.

**Multi-Head Attention** involves computing multiple attentions in parallel.

Each head has its own projections $W_Q$, $W_K$, $W_V$.

Each head can therefore learn a different way to represent relationships between tokens.

```mermaid
flowchart TD
    X["Entrée X"] --> H1["Tête 1"]
    X --> H2["Tête 2"]
    X --> H3["Tête 3"]
    X --> H4["Tête 4"]

    H1 --> C["Concaténation"]
    H2 --> C
    H3 --> C
    H4 --> C

    C --> O["Projection finale"]
```

We can retain the following intuition:

> One head might look at syntactic relationships, another at semantic relationships, another at proximity relationships, and another at long-range dependencies.

This interpretation is pedagogical. In practice, heads do not always specialize so cleanly.

Multi-head attention allows the model to observe the sequence from multiple perspectives.

Consider a sentence:

```txt
Marie donne son livre à Paul parce qu’il l’a demandé.
```

This sentence contains several relationships:

- `Marie` is the subject of `donne` (“gives”);

- `livre` (“book”) is the object being given;

- `Paul` is the recipient;

- `il` (“he”) likely refers to `Paul`;

- `l’` (“it”) likely refers to `livre` (“book”).

```mermaid
flowchart LR
    A["Marie"] -. "sujet" .-> B["donne"]
    C["livre"] -. "objet" .-> B
    D["Paul"] -. "destinataire" .-> B
    D -. "antécédent" .-> E["il"]
    C -. "antécédent" .-> F["l'"]
```

One head might learn to identify subjects.

Another might learn to identify objects.

Another might learn to identify pronoun references.

Another might learn to identify local positional relationships.

Multi-head attention makes this diversity possible.

We can imagine Multi-Head Attention as multiple readers reading the same sentence with different objectives.

```mermaid
flowchart TD
    A["Phrase"] --> B["Lecteur 1 : syntaxe"]
    A --> C["Lecteur 2 : références"]
    A --> D["Lecteur 3 : proximité"]
    A --> E["Lecteur 4 : relations longues"]

    B --> F["Analyse combinée"]
    C --> F
    D --> F
    E --> F
```

Each reader produces a representation.

Next, we combine these representations to obtain a richer output.

This is exactly the idea behind multi-head attention.

## 6.1. Formula, Projections, and Dimensions

In the original paper, Multi-Head Attention is defined as follows:

$$
MultiHead(Q,K,V) = Concat(head_1, ..., head_h)W^O
$$

with:

$$
head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
$$

where:

- $h$ is the number of heads;

- $W_i^Q$ is the Query projection for head $i$;

- $W_i^K$ is the Key projection for head $i$;

- $W_i^V$ is the Value projection for head $i$;

- $W^O$ is the final projection after concatenation.

```mermaid
flowchart TD
    Q["Q"] --> H1["head_1"]
    K["K"] --> H1
    V["V"] --> H1

    Q --> H2["head_2"]
    K --> H2
    V --> H2

    Q --> H3["head_3"]
    K --> H3
    V --> H3

    H1 --> C["Concat"]
    H2 --> C
    H3 --> C

    C --> WO["W^O"]
    WO --> O["Sortie MultiHead"]
```

This formula may seem dense, but it expresses a simple idea: we perform multiple attentions and then concatenate their results.

Let's compare the two approaches.

### Simple Attention

```mermaid
flowchart TD
    X["Entrée X"] --> A["Une seule attention"]
    A --> Y["Sortie"]
```

### Multi-Head Attention

```mermaid
flowchart TD
    X["Entrée X"] --> A1["Attention tête 1"]
    X --> A2["Attention tête 2"]
    X --> A3["Attention tête 3"]
    X --> A4["Attention tête 4"]

    A1 --> C["Concaténation"]
    A2 --> C
    A3 --> C
    A4 --> C

    C --> Y["Sortie"]
```

The main difference is the diversity of learned subspaces.

With a single head, we obtain a single attention matrix.

With multiple heads, we obtain multiple attention matrices.

In a single head, we have:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

In Multi-Head Attention, each head $i$ has its own projections:

$$
Q_i = XW_i^Q
$$

$$
K_i = XW_i^K
$$

$$
V_i = XW_i^V
$$

Then:

$$
head_i = Attention(Q_i,K_i,V_i)
$$

```mermaid
flowchart TD
    X["Entrée X"] --> WQ1["W_1^Q"]
    X --> WK1["W_1^K"]
    X --> WV1["W_1^V"]

    WQ1 --> Q1["Q_1"]
    WK1 --> K1["K_1"]
    WV1 --> V1["V_1"]

    Q1 --> H1["Head 1"]
    K1 --> H1
    V1 --> H1

    X --> WQ2["W_2^Q"]
    X --> WK2["W_2^K"]
    X --> WV2["W_2^V"]

    WQ2 --> Q2["Q_2"]
    WK2 --> K2["K_2"]
    WV2 --> V2["V_2"]

    Q2 --> H2["Head 2"]
    K2 --> H2
    V2 --> H2
```

Each head therefore learns its own way of posing questions, indexing tokens, and transmitting information.

In the original Transformer, the authors notably use:

$$
d_{model} = 512
$$

$$
h = 8
$$

where $h$ is the number of heads.

Each head then operates in a smaller dimension:

$$
d_k = d_v = \frac{d_{model}}{h}
$$

Therefore:

$$
d_k = d_v = \frac{512}{8} = 64
$$

This means that each head works on a subspace of dimension 64.

```mermaid
flowchart TD
    A["d_model = 512"] --> B["8 têtes"]
    B --> C["Chaque tête : d_k = 64"]
    B --> D["Chaque tête : d_v = 64"]
```

Concatenating the 8 heads gives:

$$
8 \times 64 = 512
$$

We thus recover the model's dimension.

An important question is:

> Why doesn't each head retain the full $d_{model}$ dimension?

If we had 8 heads each of dimension 512, concatenation would yield:

$$
8 \times 512 = 4096
$$

This would significantly increase the cost.

Instead, we divide the dimension among the heads.

Each head works in a smaller subspace, and concatenation restores the original dimension.

```mermaid
flowchart TD
    A["d_model = 512"] --> B["Division en 8 sous-espaces"]
    B --> C["Head 1 : 64"]
    B --> D["Head 2 : 64"]
    B --> E["Head 3 : 64"]
    B --> F["..."]
    B --> G["Head 8 : 64"]

    C --> H["Concaténation"]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I["512 dimensions"]
```

This allows us to have multiple heads without excessively increasing the output size.

Assuming a single sequence without a batch, we have:

[
X \in \mathbb{R}^{T \times d_{model}}
]

For head $i$:

[
W_i^Q \in \mathbb{R}^{d_{model} \times d_k}
]

[
W_i^K \in \mathbb{R}^{d_{model} \times d_k}
]

[
W_i^V \in \mathbb{R}^{d_{model} \times d_v}
]

Therefore:

[
Q_i \in \mathbb{R}^{T \times d_k}
]

[
K_i \in \mathbb{R}^{T \times d_k}
]

[
V_i \in \mathbb{R}^{T \times d_v}
]

The output of a single head is:

[
head_i \in \mathbb{R}^{T \times d_v}
]

```mermaid
flowchart TD
    X["X : T x d_model"] --> Q["Q_i : T x d_k"]
    X --> K["K_i : T x d_k"]
    X --> V["V_i : T x d_v"]

    Q --> A["Attention"]
    K --> A
    V --> A

    A --> H["head_i : T x d_v"]
```

If we have $h$ heads, and each head produces:

[
head_i \in \mathbb{R}^{T \times d_v}
]

then concatenation produces:

[
Concat(head_1, ..., head_h) \in \mathbb{R}^{T \times h d_v}
]

In the standard case:

[
h d_v = d_{model}
]

Thus:

[
Concat(head_1, ..., head_h) \in \mathbb{R}^{T \times d_{model}}
]

```mermaid
flowchart LR
    H1["Head 1 : T x d_v"] --> C["Concat"]
    H2["Head 2 : T x d_v"] --> C
    H3["Head 3 : T x d_v"] --> C
    H4["Head h : T x d_v"] --> C

    C --> O["T x h*d_v"]
```

Concatenation gathers the information extracted by each head.

After concatenation, we apply a final linear projection:

[
W^O \in \mathbb{R}^{h d_v \times d_{model}}
]

The final output is:

[
MultiHead(Q,K,V) = Concat(head_1, ..., head_h)W^O
]

This projection allows mixing the information coming from different heads.

```mermaid
flowchart TD
    A["Head 1"] --> C["Concaténation"]
    B["Head 2"] --> C
    D["Head 3"] --> C
    E["Head h"] --> C

    C --> WO["Projection finale W^O"]
    WO --> Y["Sortie Multi-Head"]
```

The projection $W^O$ is important: it does not merely restore the dimensions to the correct format, but also enables the model to combine the perspectives of the heads.

```mermaid
flowchart TD
    X["Entrée X"] --> P1["Projections tête 1"]
    X --> P2["Projections tête 2"]
    X --> P3["Projections tête 3"]
    X --> P4["Projections tête h"]

    P1 --> H1["Attention tête 1"]
    P2 --> H2["Attention tête 2"]
    P3 --> H3["Attention tête 3"]
    P4 --> H4["Attention tête h"]

    H1 --> C["Concaténation"]
    H2 --> C
    H3 --> C
    H4 --> C

    C --> WO["Projection W^O"]
    WO --> Y["Sortie"]
```

This diagram represents the general structure of multi-head attention.

## 6.1. Multiple Relation Subspaces

Consider:

```txt
Le chat que le chien poursuit dort.
```

This sentence contains a more complex structure.

The word `dort` must be linked to `chat`.

However, the closest word before `dort` is `poursuit`, and another noun `chien` appears between them.

A head can learn a long subject-verb relationship:

```mermaid
flowchart LR
    A["chat"] -. "sujet de dort" .-> D["dort"]
```

Another head can learn the structure of a subordinate clause:

```mermaid
flowchart LR
    A["chien"] -. "sujet de poursuit" .-> B["poursuit"]
    B -. "verbe de la subordonnée" .-> C["que"]
```

Another head can look at local relationships:

```mermaid
flowchart LR
    A["Le"] --> B["chat"]
    C["le"] --> D["chien"]
```

Multi-Head Attention allows representing all these relationships in parallel.

Some heads can learn to look at nearby tokens.

This is useful for local relationships:

- determiner-noun;
- adjective-noun;
- preposition-noun phrase;
- punctuation;
- parentheses;
- code indentation.

```mermaid
flowchart LR
    A["Le"] --> B["chat"]
    C["petit"] --> B
    D["noir"] --> B
```

These local relationships are very frequent and very useful.

Other heads can learn to look at distant tokens.

Example:

```txt
Le livre que Marie a acheté hier dans une librairie ancienne est passionnant.
```

Here, `livre` is linked to `est passionnant`.

```mermaid
flowchart LR
    A["Le livre"] -. "relation longue" .-> E["est passionnant"]
```

Attention enables this direct link, even though many tokens appear between them.

In a text, some words refer to others.

Example:

```txt
Julie a prêté son vélo à Marie. Elle l’a rendu le lendemain.
```

`Elle` can refer to `Marie`.

`l’` can refer to `vélo`.

```mermaid
flowchart LR
    A["Marie"] -. "référence possible" .-> C["Elle"]
    B["vélo"] -. "référence" .-> D["l'"]
```

A head can learn to capture this type of relationship, especially if it helps the training task.

## 6.1. Why Multiple Heads?

In code models, attention heads can also link structural elements.

Example:

```js
function add(a, b) {
  return a + b;
}
```

Possible relationships:

```mermaid
flowchart TD
    A["function"] --> B["add"]
    C["a paramètre"] -.-> D["a utilisé"]
    E["b paramètre"] -.-> F["b utilisé"]
    G["{"] -.-> H["}"]
    I["return"] --> J["a + b"]
```

These relationships are crucial for understanding and generating code.

## 6.1. Why Multiple Heads?

It's tempting to say:

> Head 1 learns syntax, Head 2 learns pronouns, Head 3 learns long dependencies.

This idea is useful pedagogically, but it's oversimplified.

In reality:

- some heads are difficult to interpret;
- multiple heads can learn redundant behaviors;
- some heads may be less useful;
- relationships don't always cleanly separate;
- information then flows through subsequent layers.

```mermaid
flowchart TD
    A["Têtes d'attention"] --> B["Parfois spécialisées"]
    A --> C["Parfois redondantes"]
    A --> D["Parfois difficiles à interpréter"]
    A --> E["Pas une explication complète"]
```

Therefore, we must use head interpretation with caution.

## 6.1. Why Multiple Heads?

In practice, we work with a batch.

The input has the form:

[
X \in \mathbb{R}^{B \times T \times d_{model}}
]

After projection, we often obtain:

[
Q \in \mathbb{R}^{B \times T \times d_{model}}
]

[
K \in \mathbb{R}^{B \times T \times d_{model}}
]

[
V \in \mathbb{R}^{B \times T \times d_{model}}
]

Then we rearrange dimensions to separate heads:

[
Q \in \mathbb{R}^{B \times h \times T \times d_k}
]

[
K \in \mathbb{R}^{B \times h \times T \times d_k}
]

[
V \in \mathbb{R}^{B \times h \times T \times d_v}
]

```mermaid
flowchart TD
    A["B x T x d_model"] --> B["Projection Q,K,V"]
    B --> C["B x T x d_model"]
    C --> D["Reshape"]
    D --> E["B x h x T x d_k"]
```

This organization allows computing all heads in parallel.

## 6.1. Why Multiple Heads?

In an implementation, we don't actually run $h$ attentions one by one with Python loops.

We use tensorized operations.

Typically:

```txt
B x T x d_model
```

becomes:

```txt
B x T x h x d_k
```

then:

```txt
B x h x T x d_k
```

Why place $h$ before $T$?

Because it facilitates parallel computation of attention matrices for each head.

```mermaid
flowchart LR
    A["B x T x d_model"] --> B["B x T x h x d_k"]
    B --> C["B x h x T x d_k"]
    C --> D["Attention par tête en parallèle"]
```

The head becomes a dimension of the tensor.

## 6.1. Why Multiple Heads?

With multiple heads:

[
Q \in \mathbb{R}^{B \times h \times T \times d_k}
]

[
K \in \mathbb{R}^{B \times h \times T \times d_k}
]

We compute:

[
Scores = QK^T
]

Transposition occurs on the last two dimensions:

[
K^T \in \mathbb{R}^{B \times h \times d_k \times T}
]

Therefore:

[
Scores \in \mathbb{R}^{B \times h \times T \times T}
]

```mermaid
flowchart TD
    Q["Q : B x h x T x d_k"] --> S["Scores"]
    K["K : B x h x T x d_k"] --> KT["K^T : B x h x d_k x T"]
    KT --> S
    S --> R["B x h x T x T"]
```

We thus have an attention matrix per batch element and per head.

## 6.1. Why Multiple Heads?

After scaling and optional masking, we apply softmax on the last dimension.

This means:

> For each batch, for each head, for each token, we produce a distribution over the tokens being looked at.

```mermaid
flowchart TD
    A["Scores : B x h x T x T"] --> B["Softmax sur la dernière dimension"]
    B --> C["Weights : B x h x T x T"]
```

Each row of each attention matrix sums to 1.

## 6.1. Why Multiple Heads?

The Values have the shape:

[
V \in \mathbb{R}^{B \times h \times T \times d_v}
]

The attention weights have the shape:

[
A \in \mathbb{R}^{B \times h \times T \times T}
]

We compute:

[
A V
]

The output has the shape:

[
H \in \mathbb{R}^{B \times h \times T \times d_v}
]

```mermaid
flowchart LR
    A["Weights : B x h x T x T"] --> O["Output heads"]
    V["V : B x h x T x d_v"] --> O
    O --> H["B x h x T x d_v"]
```

We now have an output for each head.

## 6.1. Why Multiple Heads?

After computing the attention, we need to recombine the heads.

We go from:

[
B \times h \times T \times d_v
]

to:

[
B \times T \times h \times d_v
]

and then concatenate:

[
B \times T \times $h d_v$
]

If:

[
h d_v = d_{model}
]

then:

[
B \times T \times d_{model}
]

```mermaid
flowchart LR
    A["B x h x T x d_v"] --> B["Transpose"]
    B --> C["B x T x h x d_v"]
    C --> D["Concat"]
    D --> E["B x T x d_model"]
```

Finally, we apply $W^O$.

## 6.1. Why Multiple Heads?

The final projection acts on the last dimension.

If the concatenation gives:

[
Z \in \mathbb{R}^{B \times T \times d_{model}}
]

and:

[
W^O \in \mathbb{R}^{d_{model} \times d_{model}}
]

then:

[
Y = ZW^O
]

with:

[
Y \in \mathbb{R}^{B \times T \times d_{model}}
]

```mermaid
flowchart TD
    A["Concat : B x T x d_model"] --> B["Projection W^O"]
    B --> C["Sortie : B x T x d_model"]
```

The output thus retains the same shape as the input.

This is important for stacking multiple Transformer blocks.

## 6.1. Why Multiple Heads?

A Transformer block typically receives:

[
B \times T \times d_{model}
]

and produces:

[
B \times T \times d_{model}
]

This allows for easy stacking of layers.

```mermaid
flowchart TD
    A["Entrée : B x T x d_model"] --> B["Bloc Transformer 1"]
    B --> C["B x T x d_model"]
    C --> D["Bloc Transformer 2"]
    D --> E["B x T x d_model"]
    E --> F["Bloc Transformer 3"]
```

If each layer arbitrarily changed the dimension, the architecture would be much harder to build.

In a Transformer block, Multi-Head Attention is just one sub-layer.

It is usually followed by:

- a residual connection;

- a normalization;

- a feed-forward network;

- another residual connection;

- another normalization.

```mermaid
flowchart TD
    X["Entrée"] --> MHA["Multi-Head Attention"]
    MHA --> ADD1["Add & Norm"]
    X --> ADD1
    ADD1 --> FFN["Feed-Forward Network"]
    FFN --> ADD2["Add & Norm"]
    ADD1 --> ADD2
    ADD2 --> Y["Sortie du bloc"]
```

We will detail these components in the following chapters.

## 6.1. Self-Attention, Cross-Attention, and Masks

In multi-head self-attention, $Q$, $K$, and $V$ come from the same sequence.

```mermaid
flowchart TD
    X["Séquence X"] --> Q["Q"]
    X --> K["K"]
    X --> V["V"]

    Q --> MHA["Multi-Head Self-Attention"]
    K --> MHA
    V --> MHA
```

This is the case in:

- the Transformer encoder;

- the decoder with causal masking;

- BERT models;

- GPT models.

The difference between BERT and GPT does not come from the multi-head principle, but from the mask used.

In cross-attention, $Q$ comes from one sequence, while $K$ and $V$ come from another.

In a Transformer encoder-decoder:

- the decoder provides the Queries;

- the encoder provides the Keys and Values.

```mermaid
flowchart TD
    D["États du decoder"] --> Q["Queries"]
    E["Sorties de l'encoder"] --> K["Keys"]
    E --> V["Values"]

    Q --> MHA["Multi-Head Cross-Attention"]
    K --> MHA
    V --> MHA

    MHA --> O["Sortie decoder enrichie par la source"]
```

This allows the decoder to look at the source sentence while generating the target sentence.

Consider:

```txt
Source : The black cat sleeps.
Cible  : Le chat noir dort.
```

While the decoder generates `chat`, it can look at `cat`.

While it generates `noir`, it can look at `black`.

While it generates `dort`, it can look at `sleeps`.

```mermaid
flowchart LR
    A["The"] -.-> E["Le"]
    B["black"] -.-> G["noir"]
    C["cat"] -.-> F["chat"]
    D["sleeps"] -.-> H["dort"]
```

Multi-head cross-attention allows capturing multiple alignments in parallel.

One head can capture lexical correspondences.

Another can capture reordering.

Another can capture agreement or grammatical relations.

In autoregressive models, Multi-Head Attention is often combined with a causal mask.

This prevents each position from looking at future positions.

```mermaid
flowchart TD
    A["Scores : B x h x T x T"] --> B["Masque causal"]
    B --> C["Scores futurs = -inf"]
    C --> D["Softmax"]
    D --> E["Poids causaux"]
```

The mask is applied to each head.

Thus, even with multiple heads, no head can cheat by looking into the future.

For a sequence:

```txt
t1 t2 t3 t4
```

each head receives the same type of constraint:

|Token looking|Can look at|
|---|---|
|t1|t1|
|t2|t1, t2|
|t3|t1, t2, t3|
|t4|t1, t2, t3, t4|

```mermaid
flowchart TD
    A["Tête 1"] --> M["Masque causal"]
    B["Tête 2"] --> M
    C["Tête 3"] --> M
    D["Tête h"] --> M

    M --> E["Aucun accès aux tokens futurs"]
```

The mask does not remove head diversity.

It simply imposes a visibility constraint.

Attention heads use representations that already contain positional information.

Depending on the model, this position can come from:

- a positional encoding added to the embeddings;

- a learned positional embedding;

- RoPE;

- ALiBi;

- a relative position bias.

```mermaid
flowchart TD
    A["Token embeddings"] --> C["Entrée avec position"]
    B["Information de position"] --> C
    C --> D["Multi-Head Attention"]
    D --> E["Relations entre tokens positionnés"]
```

Without position, heads would know which tokens are present but struggle to exploit their order.

Imagine a sentence:

```txt
Le professeur corrige les copies que les étudiants ont rendues.
```

We can imagine several heads:

|Head|Possible relation|
|---|---|
|Head 1|determiner → noun|
|Head 2|subject → verb|
|Head 3|noun → relative clause|
|Head 4|verb → object|
| Head 5 | Long-range dependency between `copies` (“papers”) and `rendues` (“handed in”) |

```mermaid
flowchart TD
    A["Tête 1"] --> B["Relations locales"]
    C["Tête 2"] --> D["Sujet-verbe"]
    E["Tête 3"] --> F["Propositions relatives"]
    G["Tête 4"] --> H["Verbe-objet"]
    I["Tête 5"] --> J["Dépendances longues"]
```

Again, this is a useful interpretation for learning, but it shouldn't be taken as an absolute rule.

## 6.1. Redundancy, number of heads, and cost

Empirical research has shown that some heads can be redundant or less important in certain models.

This means a model can sometimes continue to function even if some heads are removed or simplified.

Why?

Because:

- multiple heads can learn similar things;

- subsequent layers can compensate;

- some heads may be specialized for rare cases;

- optimization doesn't force perfect specialization.

```mermaid
flowchart TD
    A["Plusieurs têtes"] --> B["Diversité utile"]
    A --> C["Redondance possible"]
    A --> D["Certaines têtes moins importantes"]
```

This shows that multi-head attention gives capacity to the model, but this capacity isn't always used in a perfectly organized way.

The number of heads $h$ is a model hyperparameter.

If we use too few heads, the model may lack relational diversity.

If we use too many heads, each head may become too small if $d_{model}$ remains fixed.

Example:

[
d_{model} = 512
]

If:

[
h = 8
]

then:

[
d_k = 64
]

If:

[
h = 16
]

then:

[
d_k = 32
]

If:

[
h = 64
]

then:

[
d_k = 8
]

```mermaid
flowchart TD
    A["d_model fixe"] --> B["Plus de têtes"]
    B --> C["Dimension par tête plus petite"]
    C --> D["Moins de capacité par tête"]
```

Therefore, we need to balance the number of heads and the dimension per head.

Some conceptual configurations:

|(d_{model})|Number of heads $h$|Dimension per head $d_k$|
|--:|--:|--:|
|512|8|64|
|768|12|64|
|1024|16|64|
|4096|32|128|

The dimension per head is often chosen to remain sufficiently large.

A head that is too small may lack capacity to represent rich relationships.

In a standard implementation, we can project $X$ into $Q$, $K$, $V$ using three large matrices:

[
W_Q \in \mathbb{R}^{d_{model} \times d_{model}}
]

[
W_K \in \mathbb{R}^{d_{model} \times d_{model}}
]

[
W_V \in \mathbb{R}^{d_{model} \times d_{model}}
]

Then we split each result into $h$ heads.

Next, we apply:

[
W^O \in \mathbb{R}^{d_{model} \times d_{model}}
]

```mermaid
flowchart TD
    X["X"] --> WQ["Grande projection W_Q"]
    X --> WK["Grande projection W_K"]
    X --> WV["Grande projection W_V"]

    WQ --> SQ["Découpage en h têtes"]
    WK --> SK["Découpage en h têtes"]
    WV --> SV["Découpage en h têtes"]

    SQ --> A["Attention multi-têtes"]
    SK --> A
    SV --> A

    A --> WO["Projection W^O"]
```

This implementation is more efficient than explicitly creating a separate matrix per head in code.

Mathematically, it's equivalent to multiple per-head projections.

Here's a simplified pseudocode:

```python
def multi_head_attention(X, W_Q, W_K, W_V, W_O, num_heads, mask=None):
    B, T, d_model = X.shape
    d_k = d_model // num_heads

    Q = X @ W_Q
    K = X @ W_K
    V = X @ W_V

    Q = Q.reshape(B, T, num_heads, d_k).transpose(1, 2)
    K = K.reshape(B, T, num_heads, d_k).transpose(1, 2)
    V = V.reshape(B, T, num_heads, d_k).transpose(1, 2)

    scores = Q @ K.transpose(-2, -1)
    scores = scores / sqrt(d_k)

    if mask is not None:
        scores = scores.masked_fill(mask == 0, -inf)

    weights = softmax(scores, dim=-1)
    heads = weights @ V

    heads = heads.transpose(1, 2).reshape(B, T, d_model)

    output = heads @ W_O

    return output
```

This code summarizes the main steps:

1. projection;

2. splitting into heads;

3. attention per head;

4. concatenation;

5. final projection.

In PyTorch, a pedagogical version might look like this:

```python
import torch
import math

def multi_head_attention(X, W_Q, W_K, W_V, W_O, num_heads, mask=None):
    B, T, d_model = X.shape
    d_k = d_model // num_heads

    Q = X @ W_Q
    K = X @ W_K
    V = X @ W_V

    Q = Q.view(B, T, num_heads, d_k).transpose(1, 2)
    K = K.view(B, T, num_heads, d_k).transpose(1, 2)
    V = V.view(B, T, num_heads, d_k).transpose(1, 2)

    scores = torch.matmul(Q, K.transpose(-2, -1)) / math.sqrt(d_k)

    if mask is not None:
        scores = scores.masked_fill(mask == 0, float("-inf"))

    weights = torch.softmax(scores, dim=-1)
    heads = torch.matmul(weights, V)

    heads = heads.transpose(1, 2).contiguous().view(B, T, d_model)

    output = heads @ W_O

    return output, weights
```

This version does not yet include:

- dropout;

- bias;

- memory optimizations;

- FlashAttention;

- advanced type handling;

- KV cache for generation.

But it clearly exposes the underlying mathematical logic.

After an operation like:

```python
transpose(1, 2)
```

the tensor may no longer be stored contiguously in memory.

Before using:

```python
view(...)
```

it's often necessary to call:

```python
contiguous()
```

Conceptually, this isn't a mathematical operation of the Transformer.

It's a practical constraint related to tensor memory organization in PyTorch.

```mermaid
flowchart LR
    A["Transpose"] --> B["Mémoire non contiguë"]
    B --> C["contiguous()"]
    C --> D["view() possible"]
```

Such details become important when moving from theory to implementation.

Multi-head attention does not eliminate the quadratic cost.

For each head, we have a matrix:

[
T \times T
]

With $h$ heads, we have:

[
h \times T \times T
]

scores.

However, each head works with a smaller dimension.

```mermaid
flowchart TD
    A["h têtes"] --> B["h matrices d'attention T x T"]
    B --> C["Coût mémoire attention"]
    B --> D["Coût calcul"]

    E["Dimension par tête réduite"] --> D
```

The cost remains significant for long sequences.

This is why optimizations like FlashAttention or sparse attention have become important.

The memory required to store attention weights can be very high.

The shape of the weights is:

[
B \times h \times T \times T
]

Where:

[
B = 8
]

[
h = 16
]

[
T = 4096
]

Then the number of scores is:

[
8 \times 16 \times 4096 \times 4096
]

Which is enormous.

```mermaid
flowchart TD
    A["B x h x T x T"] --> B["Mémoire importante"]
    B --> C["Limite pour longs contextes"]
```

Multi-Head Attention is therefore expressive but costly.

FlashAttention is an optimization that allows attention to be computed more memory-efficiently.

The general idea is not to materialize the entire attention matrix in memory in a naive way.

```mermaid
flowchart TD
    A["Attention standard"] --> B["Stocke grande matrice T x T"]
    C["FlashAttention"] --> D["Calcule par blocs"]
    D --> E["Réduit les accès mémoire"]
```

We will detail this type of optimization in the chapter dedicated to algorithmic complexity.

For now, just remember that standard multi-head attention can become expensive on long sequences.

In a GPT model, we use causal multi-head self-attention.

Each token can look at previous tokens but not future tokens.

```mermaid
flowchart TD
    X["Tokens précédents"] --> MHA["Masked Multi-Head Self-Attention"]
    MHA --> Y["Représentations contextualisées"]
    Y --> P["Prédiction du prochain token"]
```

Multi-Head Attention allows the model to combine:

- local dependencies;

- long-range dependencies;

- grammatical structure;

- references;

- style information;

- prompt context.

In a BERT model, we use bidirectional multi-head self-attention.

Each token can look at all other tokens.

```mermaid
flowchart TD
    X["Séquence complète"] --> MHA["Multi-Head Self-Attention bidirectionnelle"]
    MHA --> Y["Représentations contextualisées"]
    Y --> Z["Classification / token masqué / extraction"]
```

This makes BERT very well-suited for language understanding tasks.

In the original Transformer, Multi-Head Attention appears in three places:

1. in the encoder;

2. in the masked self-attention of the decoder;

3. in the encoder-decoder attention of the decoder.

```mermaid
flowchart TD
    A["Encoder"] --> B["Multi-Head Self-Attention"]

    C["Decoder"] --> D["Masked Multi-Head Self-Attention"]
    C --> E["Multi-Head Encoder-Decoder Attention"]

    A --> E
```

We will detail this complete architecture in the next chapter.

## 6.1. Common Mistakes and Summary

A single attention head does not correspond to a single word being looked at.

A head produces a weight distribution for each token.

For a sequence of length $T$, a head produces a matrix:

[
T \times T
]

Each row is a distribution over all tokens.

```mermaid
flowchart TD
    A["Une tête"] --> B["Matrice T x T"]
    B --> C["Une ligne par token"]
    C --> D["Une distribution sur les tokens regardés"]
```

A head therefore does not look at a single location; it produces a set of distributions.

Adding more heads can increase the model's capacity, but this is not always beneficial.

If $d_{model}$ remains fixed, increasing the number of heads reduces the dimension per head.

A head that is too small may lose expressiveness.

```mermaid
flowchart TD
    A["Plus de têtes"] --> B["Plus de points de vue"]
    A --> C["Mais dimension par tête plus petite"]
    C --> D["Capacité par tête réduite"]
```

Therefore, the number of heads must be chosen in coherence with $d_{model}$.

After concatenating the heads, we do not stop there.

We apply a final projection $W^O$.

This projection allows mixing information between heads.

```mermaid
flowchart LR
    A["Concat(heads)"] --> B["Projection W^O"]
    B --> C["Sortie finale"]
```

Without this projection, information would simply remain juxtaposed.

The final projection learns to recombine them.

Heads are computed separately in the attention sub-layer, but their results are then concatenated and mixed by $W^O$.

Subsequent layers continue to mix the information.

```mermaid
flowchart TD
    A["Têtes séparées"] --> B["Concaténation"]
    B --> C["Projection W^O"]
    C --> D["Mélange des têtes"]
    D --> E["Couches suivantes"]
```

Heads are therefore not isolated throughout the model.

We can summarize Multi-Head Attention as follows.

For each head $i$:

[
head_i = Attention(XW_i^Q, XW_i^K, XW_i^V)
]

Then:

[
MultiHead(X) = Concat(head_1, ..., head_h)W^O
]

With:

[
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
]

In the common case:

[
d_k = d_v = \frac{d_{model}}{h}
]

And the final output retains the shape:

[
B \times T \times d_{model}
]

```mermaid
flowchart TD
    X["Entrée X : B x T x d_model"] --> QKV["Projections Q,K,V"]

    QKV --> R["Reshape : B x h x T x d_k"]

    R --> H1["Head 1 : attention"]
    R --> H2["Head 2 : attention"]
    R --> H3["Head ..."]
    R --> Hh["Head h : attention"]

    H1 --> C["Concaténation des têtes"]
    H2 --> C
    H3 --> C
    Hh --> C

    C --> WO["Projection finale W^O"]
    WO --> Y["Sortie : B x T x d_model"]
```

This diagram summarizes the complete structure of the mechanism.

## 6.8. From MHA to MQA and GQA: Considering Inference as Well

In MQA:

```text
Hq > 1
Hkv = 1
```

All query heads share a single K/V head pair.

Primary advantage: reduce memory cost and KV cache bandwidth during generation.

## 6.9. Grouped-Query Attention

GQA is intermediate:

```text
1 < Hkv < Hq
```

Multiple query heads share a single K/V head.

Example:

```text
Hq  = 32
Hkv = 8
```

Each K/V head serves a group of four query heads.

GQA strikes a balance between MHA quality and MQA efficiency.

## 6.10. PyTorch

PyTorch currently exposes GQA in SDPA:

```python
out = F.scaled_dot_product_attention(
    q,
    k,
    v,
    is_causal=True,
    enable_gqa=True,
)
```

Dimension/head constraints of the API must be respected.

---

---

# 7. The Modern Transformer Block

## 7.1. Two Main Sub-layers

A standard dense block contains:

1. attention;
2. token-wise feed-forward network.

Around these sub-layers:

- normalization;
- residual connections;
- optional dropout.

## 7.2. Residual Connection

A residual connection takes the form:

$$
y = x + F(x)
$$

It facilitates information and gradient flow in deep architectures.

## 7.3. LayerNorm and RMSNorm

The original Transformer used LayerNorm.

Many modern models use **RMSNorm**, which normalizes primarily via quadratic mean without full recentering.

The overall goal is numerical stability and optimization of very deep networks.

## 7.4. Post-Norm and Pre-Norm

Historical post-norm scheme:

```text
x
 ↓
Sublayer
 ↓
+ residual
 ↓
Norm
```

Common pre-norm scheme:

```text
x ───────────────┐
 ↓               │
Norm             │
 ↓               │
Sublayer         │
 ↓               │
+ ←──────────────┘
```

Pre-norm is often easier to train at great depth.

## 7.5. Feed-Forward Network

The FFN applies independently to each position:

$$
FFN(x)=\sigma(xW_1+b_1)W_2+b_2
$$

Communication between tokens occurs in attention; the FFN transforms each representation locally.

## 7.6. GELU and Gated Variants

The original Transformer used ReLU.

Modern architectures often use:

- GELU;
- GEGLU;
- SwiGLU.

A simplified form of SwiGLU:

$$
SwiGLU(x)=Swish(xW_a)\odot(xW_b)
$$

followed by an output projection.

---

---

# 8. The Original Transformer Encoder-Decoder

## 8.1. General Architecture

```mermaid
flowchart LR
    S["Source"] --> E["Encoder × N"]
    E --> M["Mémoire encoder"]
    T["Tokens cible décalés"] --> D["Decoder × N"]
    M --> D
    D --> P["Projection vocabulaire"]
    P --> O["Probabilités du prochain token"]
```

## 8.2. Encoder

Each encoder block essentially contains:

1. bidirectional self-attention;
2. FFN.

## 8.3. Decoder

Each original decoder block contains:

1. masked self-attention;
2. cross-attention to the encoder;
3. FFN.

## 8.4. Teacher Forcing

During training, the decoder can receive the true previous tokens of the shifted target.

Predictions for all positions are computed in parallel using the causal mask.

This differs from autoregressive inference, where new tokens are generated sequentially.

---

---

# 9. The Three Major Families

## 9.1. Encoder-only

Historical example: BERT.

Characteristics:

- bidirectional context;
- input representation;
- suited for classification, extraction, embeddings, and comprehension.

## 9.2. Decoder-only

Historical examples: GPT family and many generative LLMs.

Characteristics:

- causal mask;
- autoregressive prediction;
- natural generation;
- ability to learn many tasks via prompting or post-training.

## 9.3. Encoder-decoder

Examples: T5, BART, and translation models.

Characteristics:

- encodes an input;
- generates an output;
- explicit cross-attention.

## 9.4. No Single Choice is Universal

The right type depends on the problem:

| Need | Often Natural Architecture |
|---|---|
| document representation | encoder-only |
| free/code/chat generation | decoder-only |
| structured input→output translation | encoder-decoder |

This table is a heuristic, not an absolute rule.

---

---

# 10. Training Objectives

## 10.1. Causal Language Modeling

For a sequence:

$$
x_1,x_2,...,x_T
$$

we factorize:

$$
p(x_{1:T})=\prod_{t=1}^{T}p(x_t\mid x_{<t})
$$

This is the natural objective for autoregressive decoder-only models.

## 10.2. Masked Language Modeling

Some positions are masked, and the model is asked to reconstruct them.

This was the historical principle of BERT.

## 10.3. Denoising and Span Corruption

An encoder-decoder architecture can learn to reconstruct text from a corrupted version.

T5, for example, uses span corruption.

## 10.4. Pretraining and Post-training

It is important to distinguish between:

- representation/knowledge learning through pretraining;
- supervised adaptation;
- preference optimization/RL;
- specialization through fine-tuning.

For details on LLMs, see [[LLM]].

---

---

# 11. Vocabulary Projection and Loss

## 11.1. Logits

The final token representation is projected onto the vocabulary:

$$
z = hW_{vocab} + b
$$

where:

$$
z \in \mathbb{R}^{|V|}
$$

## 11.2. Cross-entropy

For a target token $y$:

$$
\mathcal{L}=-\log p(y)
$$

The overall loss is typically aggregated over unmasked tokens.

## 11.3. Weight tying

Some architectures share weights between:

- input embedding;
- output projection.

This reduces the number of parameters and links the two spaces.

## 11.4. Perplexity

Perplexity can be derived from cross-entropy:

$$
PPL=e^{\mathcal{L}}
$$

It is useful for comparing compatible models/objectives, but does not summarize all capabilities of an LLM.

---

---

# 12. Optimization and Stability

## 12.1. AdamW

AdamW is widely used for training Transformers.

It separates weight decay from Adam's adaptive update.

## 12.2. Warmup and scheduler

At the beginning of training, a too-high learning rate can destabilize the network.

A common pattern:

```text
warmup → pic → décroissance
```

## 12.3. Mixed precision

Depending on the hardware:

- FP32;
- BF16;
- FP16;
- weaker formats in certain parts.

The choice depends on the hardware, kernels, and desired stability.

## 12.4. Gradient clipping

It can be useful to control excessively large gradients:

```python
import torch

torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

## 12.5. Gradient checkpointing

Activation checkpointing reduces memory by recalculating certain activations during the backward pass.

Trade-off:

```text
moins de mémoire ↔ plus de calcul
```

## 12.6. Distributed

At large scale, one may combine:

- data parallelism;
- tensor parallelism;
- pipeline parallelism;
- expert parallelism for MoE;
- parameter/optimizer sharding.

These are distributed system strategies, not mathematical properties of the Transformer.

---

---

# 13. Training vs Inference

## 13.1. The common mistake

A decoder-only model is trained causally, but training can compute logits for many tokens in parallel.

Autoregressive inference, however, must produce:

```text
token 1
  ↓
token 2
  ↓
token 3
  ↓
...
```

## 13.2. Prefill

**Prefill** processes the initial prompt/context.

This phase exploits large matrix operations over many tokens.

## 13.3. Decode

**Decode** typically adds one token at a time per sequence.

The compute profile changes:

- less sequence-axis parallelism;
- increased importance of memory bandwidth;
- KV cache becoming critical.

## 13.4. Time to First Token and Throughput

Two distinct metrics:

- **TTFT**: time before the first token;
- decoding throughput: tokens/s after prefill.

Optimizing one does not automatically optimize the other.

---

---

# 14. KV Cache

## 14.1. Why a cache?

For each new token, the keys and values of previous tokens do not change.

Without a cache, their projections would be needlessly recalculated at each step.

The KV cache therefore memorizes already computed K/V tensors.

## 14.2. What is cached

For each autoregressive attention layer, we typically store:

```text
K précédents
V précédents
```

Queries are not cached: the new query is computed for the current token.

## 14.3. Memory order of magnitude

Schematically:

$$
M_{KV}
\approx
2 \times N_{layers} \times L \times H_{kv} \times d_h \times bytes
$$

The factor of 2 corresponds to K and V.

This explains why MQA/GQA are important for inference.

## 14.4. Example

If:

```text
layers = 32
L = 8192
Hkv = 8
dh = 128
BF16 = 2 octets
```

then:

$$
M_{KV} = 2 \times 32 \times 8192 \times 8 \times 128 \times 2\ \text{bytes} = 2^{30}\ \text{bytes} = 1\ \text{GiB}
$$

approximately 1 GiB per sequence, even before accounting for batching and other allocations.

## 14.5. Modern caches

Frameworks expose several strategies:

- dynamic cache;
- preallocated static cache;
- CPU-offloaded cache;
- quantized cache;
- sliding-window cache;
- prefix/prompt caching.

The best cache depends on the trade-off between latency, memory, compilation, and context length.

---

---

# 15. Autoregressive Decoding

## 15.1. Greedy Decoding

We select:

$$
\arg\max_i p_i
$$

Deterministic, fast, but sometimes poor for open-ended generation.

## 15.2. Temperature

We transform the logits:

$$
z'_i = \frac{z_i}{T}
$$

- $T<1$: sharper distribution;
- $T>1$: more diversity.

## 15.3. Top-k

We sample only among the $k$ most probable tokens.

## 15.4. Top-p

We keep the smallest set of tokens whose cumulative mass exceeds $p$.

## 15.5. Beam Search

Beam search maintains multiple hypotheses.

It remains useful for certain structured tasks, particularly translation, but is not automatically the best choice for open-ended chat.

## 15.6. Quality doesn't come only from the sampler

A poor output can originate from:

- the model;
- the prompt;
- the context;
- a suboptimal post-training;
- an inadequate sampler;
- generation constraints;
- data issues.

---

---

# 16. Attention Complexity

## 16.1. Attention Matrix

For a sequence of length $L$, the matrix:

$$
QK^T
$$

has a size:

$$
L\times L
$$

Thus, dense self-attention has a quadratic term in sequence length.

## 16.2. Attention vs FFN

Saying:

> the Transformer always costs $O(L^2)$

is incomplete.

The total cost also depends heavily on:

- $d_{model}$;
- the FFN;
- the number of layers;
- the batch size;
- precision;
- hardware.

For certain model sizes and short sequences, projections/FFN dominate.

For very long contexts, attention becomes much more problematic.

## 16.3. Theoretical Complexity vs Real Memory

A naive implementation materializes large intermediate tensors.

An algorithm like FlashAttention can compute **the exact same attention** while avoiding materializing the full set of intermediate tensors in HBM memory.

This is an algorithmic/memory movement optimization, not a new mathematical definition of attention.

---

---

# 17. FlashAttention and SDPA

## 17.1. The Memory Access Problem

On GPUs, performance doesn't depend solely on FLOPs.

Transfers between:

- HBM;
- SRAM/on-chip memory;
- registers

can become the bottleneck.

## 17.2. FlashAttention Idea

FlashAttention splits the computation into blocks and reorganizes processing to reduce costly reads/writes.

Key property:

> FlashAttention is exact attention, up to floating-point rounding; it's not a sparse approximation of the standard formula.

## 17.3. PyTorch SDPA

In practice, using:

```python
F.scaled_dot_product_attention(...)
```

allows the framework to select an appropriate backend when available.

You can inspect/constrain backends with `torch.nn.attention`.

## 17.4. FlexAttention

PyTorch also offers **FlexAttention** to express structured modifications to scores/masks while aiming for efficient kernels.

This is useful when a simple causal mask isn't sufficient.

In current PyTorch documentation, `torch.nn.attention.flex_attention` remains classified as a **prototype** feature: its public API is usable, but you should avoid pinning dependencies on its internal kernel options without compatibility testing.

## 17.5. Don't code a naive attention by reflex

The pedagogical implementation:

```python
softmax(q @ k.T) @ v
```

is perfect for learning.

For a real system, prioritize framework-optimized primitives, then profile.

---

---

# 18. Local Attention, Sliding Window, and Long Context

## 18.1. Why limit attention?

Global attention of length $L$ compares all pairs of positions.

For very long sequences, the structure can be restricted.

## 18.2. Sliding-window attention

Each token only consults a local window.

```text
... [i-w ... i ... i+w] ...
```

The cost then depends on the window size rather than the entire sequence.

## 18.3. Chunked attention

The context can be divided into blocks with a defined interaction policy between blocks.

## 18.4. Global + local

Some architectures combine:

- local attention;
- a few global tokens;
- external memory;
- retrieval mechanisms.

## 18.5. Long context ≠ perfect memory

A window of 1 million tokens does not mean:

> the model perfectly exploits every token in that window.

Measurements should include:

- retrieval at different positions;
- interference;
- quality on multiple documents;
- latency;
- memory;
- cost.

For an evolving document base, [[RAG]] may be more relevant than simply increasing the prompt.

---

---

# 19. Mixture of Experts

## 19.1. Dense vs sparse

In a dense FFN, all FFN parameters participate for each token.

A **Mixture of Experts (MoE)** contains multiple experts, but a router activates only a subset for each token.

```mermaid
flowchart LR
    T["Token"] --> R["Router"]
    R --> E1["Expert 1"]
    R --> E2["Expert 2"]
    R -.-> E3["Expert 3 non sélectionné"]
    E1 --> O["Combinaison"]
    E2 --> O
```

## 19.2. Why?

Goal: increase parameter capacity without activating all parameters for each token.

## 19.3. Challenges

MoE adds:

- routing;
- load balancing;
- all-to-all communication in distributed settings;
- capacity per expert;
- risk of underutilized experts;
- deployment complexity.

## 19.4. Total parameters vs active parameters

For an MoE, announcing only:

```text
nombre total de paramètres
```

can be misleading.

It's also necessary to know:

```text
paramètres actifs par token
```

and communication/memory costs.

---

---

# 20. Transformers for multiple modalities

## 20.1. Vision Transformer

A ViT splits the image into patches:

```text
image
  ↓
patches
  ↓
projection en tokens
  ↓
Transformer
```

The Transformer does not inherently know that an input is an image: it receives token/patch representations with positional structure.

## 20.2. Audio

Audio can be transformed into:

- frames;
- spectrograms;
- acoustic tokens;
- latent representations.

## 20.3. Video

A video combines spatial and temporal dimensions.

The cost of global attention can quickly become enormous.

## 20.4. Multimodal

A multimodal architecture can combine:

- specialized encoders;
- projections into a common space;
- cross-attention;
- multimodal tokens;
- a shared autoregressive decoder.

There is no single "multimodal Transformer" architecture.

---

---

# 21. Fine-tuning and adaptation

## 21.1. Full fine-tuning

All parameters are modified.

Advantages: maximum flexibility.

Costs: memory, computation, storage of checkpoints.

## 21.2. PEFT

Parameter-Efficient Fine-Tuning methods modify only a small part of the parameterization.

Example: LoRA.

## 21.3. LoRA

A weight update is approximated by two low-rank matrices:

$$
\Delta W = BA
$$

with small rank $r$.

## 21.4. QLoRA

QLoRA typically combines:

- a quantized base model;
- trainable LoRA adapters.

The goal is to significantly reduce adaptation memory.

For the full post-training LLM, see [[LLM]].

---

---

# 22. Quantization

## 22.1. Why quantize?

Reducing the precision of some weights/activations/cache allows reducing:

- memory;
- bandwidth;
- sometimes latency.

## 22.2. Do not confuse three things

Quantization can apply to:

1. the **weights**;
2. the **activations**;
3. the **KV cache**.

These are three distinct problems.

## 22.3. Trade-off

More aggressive quantization can:

- degrade quality;
- require specialized kernels;
- not improve latency on a given hardware.

Always measure on the target hardware.

---

---

# 23. Modern PyTorch implementation

## 23.1. Compact causal attention

```python
import torch
from torch import nn
from torch.nn import functional as F


class CausalSelfAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.0):
        super().__init__()
        if d_model % n_heads != 0:
            raise ValueError("d_model doit être divisible par n_heads")

        self.n_heads = n_heads
        self.head_dim = d_model // n_heads
        self.dropout = dropout
        self.qkv = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out = nn.Linear(d_model, d_model, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        batch, length, d_model = x.shape

        q, k, v = self.qkv(x).chunk(3, dim=-1)

        def split_heads(t: torch.Tensor) -> torch.Tensor:
            return t.view(batch, length, self.n_heads, self.head_dim).transpose(1, 2)

        q = split_heads(q)
        k = split_heads(k)
        v = split_heads(v)

        y = F.scaled_dot_product_attention(
            q,
            k,
            v,
            dropout_p=self.dropout if self.training else 0.0,
            is_causal=True,
        )

        y = y.transpose(1, 2).contiguous().view(batch, length, d_model)
        return self.out(y)
```

## 23.2. Simplified FFN SwiGLU

```python
class SwiGLU(nn.Module):
    def __init__(self, d_model: int, d_hidden: int):
        super().__init__()
        self.gate = nn.Linear(d_model, d_hidden, bias=False)
        self.up = nn.Linear(d_model, d_hidden, bias=False)
        self.down = nn.Linear(d_hidden, d_model, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.down(F.silu(self.gate(x)) * self.up(x))
```

## 23.3. Pre-norm block

```python
class TransformerBlock(nn.Module):
    def __init__(self, d_model: int, n_heads: int, d_hidden: int):
        super().__init__()
        self.norm1 = nn.RMSNorm(d_model)
        self.attn = CausalSelfAttention(d_model, n_heads)
        self.norm2 = nn.RMSNorm(d_model)
        self.ffn = SwiGLU(d_model, d_hidden)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = x + self.attn(self.norm1(x))
        x = x + self.ffn(self.norm2(x))
        return x
```

This version intentionally does not include:

- RoPE;
- KV cache;
- GQA;
- tensor parallelism;
- detailed dropout;
- serving optimizations.

It serves as a pedagogical skeleton.

---

---

# 24. Debugging Dimensions

## 24.1. Method

Before any implementation, write the shapes.

Example:

```text
x       [B, L, D]
q       [B, Hq, L, Dh]
k       [B, Hkv, S, Dh]
v       [B, Hkv, S, Dh]
scores  [B, Hq, L, S]
out     [B, Hq, L, Dh]
```

## 24.2. Assertions

```python
def check_input(x: torch.Tensor, d_model: int) -> None:
    assert x.ndim == 3
    assert x.shape[-1] == d_model
```

## 24.3. Common Errors

- transpose `L` and `H`;
- forget `.contiguous()` before certain `view()` calls;
- incorrect broadcasting of the mask;
- inverted boolean mask;
- applying dropout in eval mode;
- incompatible GQA dimensions;
- incorrect label offset;
- calculating loss on padding.

---

---

# 25. Modern Performance with PyTorch

## 25.1. Start with Native Primitives

Before installing a third-party kernel:

1. use `scaled_dot_product_attention`;
2. use `torch.compile()` if relevant;
3. profile;
4. only then consider specific optimizations.

## 25.2. `torch.compile()`

`torch.compile()` can reduce Python/framework overhead and merge certain operations.

It does not magically transform a poor algorithm into a good one.

## 25.3. Nested Tensors

For batches with highly variable lengths, Nested Tensors can avoid unnecessary padding depending on supported operators and paths.

## 25.4. Profiling

Measure:

- GPU time;
- allocations;
- CPU/GPU synchronizations;
- dominant kernels;
- memory usage;
- batch sizes;
- TTFT;
- tokens/s.

See [[Pytorch]] for profiling tools.

---

---

# 26. Long Context: System Design

## 26.1. Three Different Problems

It's important to distinguish between:

1. **accepting** a long sequence;
2. processing it with reasonable memory/latency;
3. actually **using correctly** distant information.

The three are not equivalent.

## 26.2. Strategies

- RoPE scaling/interpolation;
- sliding-window;
- chunking;
- sparse attention;
- memory compression;
- retrieval;
- prefix cache;
- hybrid architectures.

## 26.3. Metrics

Test:

- position of relevant fact;
- number of distracting documents;
- absolute length;
- retrieval precision;
- prefill latency;
- KV consumption;
- throughput with multiple requests.

---

---

# 27. Alternatives and Hybrid Architectures

## 27.1. The Transformer Isn't the Only Sequential Architecture

Modern research also explores:

- State Space Models;
- long convolutions;
- modernized RNNs;
- hybrid architectures combining attention and recurrence/SSM;
- external memories.

## 27.2. Why Keep Attention?

Attention possesses an extremely useful property:

> provide direct, content-conditioned interaction between positions.

## 27.3. Why Hybridize?

To reduce:

- quadratic cost;
- KV cache;
- latency on long sequences.

The goal isn't necessarily to "kill the Transformer," but to choose the best operator based on the task and hardware.

---

---

# 28. Interpretability

## 28.1. Attention Weights Aren't a Complete Explanation

An attention map can be informative, but:

- multiple layers interact;
- residuals carry information;
- the FFN transforms representations;
- strong attention doesn't automatically mean strong causal importance.

## 28.2. Analysis Tools

We can study:

- activations;
- attention patterns;
- probes;
- ablations;
- activation patching;
- attribution;
- causal interventions.

## 28.3. Correlation vs Causation

Observing an activation correlated with a concept doesn't prove it's causally necessary for behavior.

---

---

# 29. Limitations and Risks

## 29.1. Hallucination

A language Transformer optimizes a distribution over tokens; it doesn't possess an inherent truth guarantee.

## 29.2. Bias

Data, objectives, and selection processes can introduce or amplify biases.

## 29.3. Prompt injection

As soon as an LLM processes external content and has tools, the received text may attempt to influence its behavior.

This issue falls under the **agentive system**, not solely the Transformer architecture.

## 29.4. Data leakage

Risks:

- secrets in prompts;
- logs;
- caches;
- traces;
- datasets;
- checkpoints;
- external tools.

## 29.5. Energy and hardware cost

The entire lifecycle must be measured:

- training;
- inference;
- storage;
- network;
- hardware manufacturing/replacement.

---

---

# 30. What a Transformer is not

## 30.1. Transformer ≠ LLM

A Transformer is an architecture.

An LLM is a large language model that may use a Transformer or hybrid architecture.

## 30.2. LLM ≠ RAG

RAG adds an external retrieval mechanism around the model.

See [[RAG]].

## 30.3. LLM ≠ agent

An agent typically adds:

- decision loop;
- tools;
- state;
- permissions;
- orchestration;
- execution environment.

## 30.4. Attention ≠ persistent memory

Attention mechanisms work on representations available in the model's context/caches.

They do not constitute a persistent database.

---

---

# 31. Choosing an architecture

## 31.1. Questions to ask

1. Is the output generative?
2. Is the full input available before the output?
3. Must the dependency be global?
4. What is the sequence length?
5. What memory is available?
6. Does latency matter more than throughput?
7. Can retrieval be used?
8. Is multimodality required?
9. Will the model be trained or only inferred?
10. What hardware will actually be used?

## 31.2. Examples

### Document classification

Options:

- encoder-only;
- small decoder with classification head;
- embeddings + classifier.

The largest model is not automatically the best.

### Chat

Decoder-only causal + KV cache is a natural architecture.

### Translation

Encoder-decoder remains conceptually very suitable.

### Very large documents

Compare:

- long context;
- chunking;
- retrieval;
- hierarchical approach.

---

---

# 32. Essential timeline

| Year | Step |
|---|---|
| 2014 | neural machine translation attention |
| 2017 | *Attention Is All You Need* |
| 2018 | BERT and first families of large pre-trained Transformers |
| 2020 | Vision Transformer, T5, and acceleration of multimodal generalization |
| 2021 | RoPE/RoFormer; rise of Switch Transformer-style MoE |
| 2022 | FlashAttention |
| 2023 | GQA and FlashAttention-2; increasing adoption of LLMs with extended context |
| 2024–2026 | attention kernels integrated into frameworks, GQA/MoE/long context/hybrid widely used |

This timeline is intentionally selective: it serves to understand the evolution of ideas, not to list all published models.

---

---

# 33. Practical exercises and final project


## TP 1 — Calculate attention by hand

Given:

```text
Q = [[1, 0]]
K = [[1, 0], [0, 1]]
V = [[10, 0], [0, 20]]
```

1. compute $QK^T$;
2. divide by $\sqrt{2}$;
3. compute the softmax;
4. compute the output;
5. interpret the result.

---


## TP 2 — Implement naive SDPA

Implement:

```python
def sdpa_naive(q, k, v, causal=False):
    ...
```

Then compare numerically its output to:

```python
F.scaled_dot_product_attention(...)
```

Allow for minor rounding differences.

---


## TP 3 — Visualize a causal mask

Create a mask for $L=8$ and display:

```text
0     → autorisé
-inf  → interdit
```

Then verify that position 3 can only read positions 0, 1, 2, and 3.

---


## TP 4 — Build Multi-Head Attention

Starting from a tensor:

```text
[B, L, D]
```

implement:

1. QKV projection;
2. split heads;
3. attention;
4. concatenation;
5. output projection.

Add shape assertions at each step.

---


## TP 5 — Compare MHA and GQA

Build two configurations with the same:

```text
Hq = 16
```

but:

```text
MHA : Hkv = 16
GQA : Hkv = 4
```

Compare:

- cache dimensions;
- number of K/V pairs stored;
- SDPA output;
- interest in generation.

---

## TP 6 — Measure KV Cache

Write a function:

```python
def kv_cache_bytes(
    layers: int,
    seq_len: int,
    kv_heads: int,
    head_dim: int,
    bytes_per_value: int,
) -> int:
    return 2 * layers * seq_len * kv_heads * head_dim * bytes_per_value
```

Compare:

- MHA;
- GQA;
- MQA;
- multiple context lengths.

---

## TP 7 — Profile SDPA

With PyTorch:

1. create FP16/BF16 tensors on GPU if available;
2. test multiple lengths;
3. use `scaled_dot_product_attention`;
4. profile time and memory;
5. compare with a naive implementation.

Conclude only based on the actual hardware used.

---

## TP 8 — Minimal Transformer Block

Build:

```text
Embedding
  ↓
N × TransformerBlock
  ↓
Norm
  ↓
LM Head
```

Train on a small toy corpus to predict the next character or token.

Goal: understand the pipeline, not achieve a good LLM.

---

## TP 9 — Test Positions

Compare on a small synthetic task:

- no position;
- learned positional embedding;
- sinusoidal encoding.

Observe if the model can distinguish permutations.

---

## TP 10 — Long Context

Create a retrieval task:

```text
clé = valeur
```

placed:

- at the beginning;
- in the middle;
- at the end

of a context filled with distractors.

Measure accuracy based on length and position.

---

## TP 11 — Simplified MoE

Create four small FFN experts and a router:

```python
scores = router(x)
top = scores.topk(k=2, dim=-1)
```

Study:

- token distribution;
- overloaded expert;
- need for balancing.

Do not attempt to reproduce a production distributed engine.

---

## TP 12 — Transformer Model Audit

Choose a public model and document:

- family: encoder/decoder/encoder-decoder;
- number of layers;
- `d_model`;
- number of query/KV heads;
- position/RoPE;
- normalization;
- FFN;
- dense or MoE;
- context window;
- tokenizer;
- precision;
- cache strategy;
- license;
- documented limitations.

The goal is to learn to read an architecture beyond the total parameter count.

---

## Final Project — Instrumented Mini Transformer

### Objective

Build a small pedagogical decoder-only model capable of modeling a limited text corpus.

### Constraints

The project must contain:

```text
Tokenizer simple
Embedding
Position
N blocs pre-norm
Attention via SDPA
FFN
LM head
Training loop
Validation
Generation
Profiling
Tests
```

### Required Experiments

Compare at least:

1. one vs multiple heads;
2. two context lengths;
3. two model dimensions;
4. with and without clipping;
5. SDPA implementation vs naive attention on available hardware.

### Report

The report must distinguish:

- architecture;
- number of parameters;
- data;
- training protocol;
- metrics;
- time;
- memory;
- limitations.

---


---

# 34. Checklist and Common Mistakes


## Transformer Checklist

### Understanding

- [ ] I can derive $softmax(QK^T/\sqrt{d_k})V$.
- [ ] I know the shapes of Q/K/V.
- [ ] I distinguish self-attention from cross-attention.
- [ ] I distinguish causal mask from position information.
- [ ] I can explain MHA, MQA, and GQA.
- [ ] I understand residuals and normalization.
- [ ] I understand the role of the FFN.

### Training

- [ ] I distinguish causal LM, MLM, and denoising.
- [ ] I understand teacher forcing.
- [ ] I know what warmup, mixed precision, and checkpointing do.
- [ ] I correctly measure loss while ignoring padding when necessary.

### Inference

- [ ] I distinguish prefill and decode.
- [ ] I can estimate the KV cache.
- [ ] I understand why GQA reduces cache.
- [ ] I distinguish quantized weights from quantized cache.
- [ ] I measure TTFT and tokens/s separately.

### Performance

- [ ] I use SDPA first rather than a naive Python attention.
- [ ] I know FlashAttention is an exact attention optimized for memory movement.
- [ ] I profile before optimizing.
- [ ] I do not confuse asymptotic complexity with real-time performance on GPU.

### System

- [ ] I do not confuse Transformer, LLM, RAG, and agent.
- [ ] I actually test long context.
- [ ] I check license, origin, and risks of the model.
- [ ] I document limitations.

---


## Common Mistakes

### "Attention encompasses meaning"

Too anthropomorphic.

It computes learned interactions between representations.

### "A high attention weight proves causal importance"

False in general.

### "FlashAttention is an approximate attention"

False: the principle of FlashAttention is to obtain exact attention by reorganizing the computation and memory access.

### "A decoder trains token by token"

False: causal training can process all positions of a sequence in parallel thanks to the mask.

### "The KV cache speeds up training"

This is not its normal use: it is mainly used for autoregressive decoding where past states can be reused.

### "GQA reduces the number of queries"

No. GQA reduces the number of **key/value heads** shared by query heads.

### "A larger context window always makes the model better"

False: cost, interference, and the effective use of context must be evaluated.

### "MoE means all experts work together"

Not necessarily: the principle of sparsely activated MoE is precisely to select only a portion of experts per token.

### "Transformer and LLM are synonyms"

False.

---

---

# 35. Glossary, references, and conclusion


## Glossary

**Attention**
Mechanism producing a weighted combination of values based on the compatibility between queries and keys.

**Self-attention**
Attention where Q, K, and V come from the same sequence/representation.

**Cross-attention**
Attention where queries and keys/values come from different sources.

**Causal mask**
Mask preventing a position from looking ahead in autoregressive generation.

**MHA**
Multi-Head Attention.

**MQA**
Multi-Query Attention: multiple query heads share a single key/value pair.

**GQA**
Grouped-Query Attention: multiple groups of query heads share multiple key/value heads.

**RoPE**
Rotary Position Embedding.

**FFN**
Feed-Forward Network applied independently to positions within a given layer.

**KV cache**
Cache of keys/values already computed during autoregressive generation.

**Prefill**
Initial processing of context before incremental generation.

**Decode**
Phase where new tokens are produced autoregressively.

**FlashAttention**
Family of exact attention algorithms optimizing memory movement and GPU computation.

**MoE**
Mixture of Experts.

**TTFT**
Time To First Token.

**SDPA**
Scaled Dot-Product Attention; also the name of the corresponding PyTorch primitive.

---

## Main references

### Foundational papers and architectures

- Vaswani et al., *Attention Is All You Need*, 2017: <https://arxiv.org/abs/1706.03762>
- Devlin et al., *BERT*, 2018: <https://arxiv.org/abs/1810.04805>
- Raffel et al., *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer*, T5: <https://arxiv.org/abs/1910.10683>
- Dosovitskiy et al., *An Image is Worth 16x16 Words*, ViT: <https://arxiv.org/abs/2010.11929>

### Position and efficient attention

- Su et al., *RoFormer: Enhanced Transformer with Rotary Position Embedding*: <https://arxiv.org/abs/2104.09864>
- Dao et al., *FlashAttention*: <https://arxiv.org/abs/2205.14135>
- Dao, *FlashAttention-2*: <https://arxiv.org/abs/2307.08691>
- Ainslie et al., *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints*: <https://aclanthology.org/2023.emnlp-main.298/>

### Sparse models

- Fedus, Zoph, Shazeer, *Switch Transformers*: <https://arxiv.org/abs/2101.03961>

### PyTorch

- `scaled_dot_product_attention`: <https://docs.pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention>
- `torch.nn.attention`: <https://docs.pytorch.org/docs/stable/nn.attention.html>
- Building Transformers with SDPA, Nested Tensors and `torch.compile`: <https://docs.pytorch.org/tutorials/intermediate/transformer_building_blocks.html>

### Hugging Face

- KV cache strategy: <https://huggingface.co/docs/transformers/kv_cache>

---

## Conclusion

The Transformer is a relatively simple architecture to summarize:

```text
représentations
    ↓
attention
    ↓
résidu + normalisation
    ↓
feed-forward
    ↓
résidu + normalisation
    ↓
répéter
```

However, modern systems add the following around this core:

- tokenization;
- positions;
- GQA/MQA;
- KV cache;
- specialized kernels;
- MoE;
- quantization;
- distributed serving;
- RAG;
- tools;
- security policies.

The important skill is not to memorize the name of every published model.

It consists in being able to reason about:

1. **tensors and mathematics**;
2. **architecture**;
3. **memory/computation costs**;
4. **behavior during training and inference**;
5. **system trade-offs**;
6. **empirical limitations**.

It is this understanding that allows one to read a new architecture without starting from scratch.
