---
schema_version: 1
uid: 01M02EX5B7CY4HA8YQ4E48QZS0
titre: Computer Science
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- histoire-informatique
- architecture-materielle
- systemes
- reseaux
- algorithmique
- programmation
- genie-logiciel
- donnees
- securite
- intelligence-artificielle
resume: 'General introduction to computer science: information representation, history, hardware, systems, networks, programming, algorithms, data, software engineering, security, AI, and contemporary issues.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-02-08
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B79G1VT3G9K4VG4THP
empreinte_source: 949f50b2e20a8d90d5c2b67fb39aa7b9
---

# Computer Science

> [!abstract] Objective
> This course provides a **coherent overview of computer science**. It does not replace specialized courses from the repository: it gives the vocabulary, mental models, and connections needed to know **where to deepen**.

The Excalidraw diagram for this course is available here [[CoursInformatique.excalidraw]]

Computer science is not reduced to "knowing how to use a computer" or "knowing how to program."

It studies, among other things:

- the **representation of information**;
- **algorithms** and computability;
- **machines** that execute calculations;
- **operating systems**;
- **networks**;
- **programming languages**;
- **data**;
- the **construction and evolution of software**;
- **security**;
- **artificial intelligence**;
- interactions between computer systems, organizations, and society.

---

# Table of Contents

1. What is computer science?
2. Representing information
3. A condensed history of computer science
4. Hardware architecture
5. Digital logic
6. Operating systems
7. Networks
8. Programming languages
9. Algorithmics
10. Computability theory
11. Data and databases
12. Software engineering
13. Development methods
14. Versioning and collaboration
15. Software architecture
16. The web
17. Distributed systems and cloud
18. Cybersecurity
19. Privacy and law
20. Free and open source software
21. Artificial intelligence
22. Data, statistics, and data science
23. Parallelism and concurrency
24. Embedded, IoT, and real-time systems
25. Quantum computing and other emerging architectures
26. Information systems and organizations
27. Modeling and systems theory
28. Quality and technical debt
29. Debugging and problem solving
30. Basic operational security
31. Ethics, accessibility, and impacts
32. A map of computer science disciplines
33. Minimal toolset
34. How to learn computer science
35. Practical exercises
36. Final project — Understanding a system end-to-end
37. General computer science culture checklist
38. Glossary
39. References and related courses

# 1. What is computer science?

## 1.1 A science of information and computation

The French word *computer science* was popularized in the 1960s from the words **information** and **automatic**.

A useful definition is:

> Computer science studies the automated representation, processing, transmission, and storage of information.

This definition includes, for example:

- a microcontroller in a thermostat;
- a web server;
- a database;
- a compiler;
- a file system;
- a smartphone;
- a computing cluster;
- a language model;
- a distributed network.

## 1.2 Computer Science, IT, and software engineering

The boundaries vary by country and curriculum.

| Domain | Central question |
|---|---|
| **Computer Science** | What computations can be performed and how? |
| **Software Engineering** | How to build and evolve reliable software? |
| **Information Technology (IT)** | How to deploy, operate, and maintain digital systems? |
| **Information Systems** | How do information systems support organizations? |
| **Computer Engineering** | How to design hardware and software systems close to the hardware? |
| **Data Science / AI** | How to extract information, learn, and produce decisions from data? |

The **CS2023 ACM/IEEE-CS/AAAI** report currently organizes computer science education by knowledge areas and competencies rather than as a simple list of languages.

## 1.3 Three levels to distinguish

Much of computer science becomes clearer if we distinguish between:

```text
Problème métier ou scientifique
            ↓
Modèles, algorithmes et logiciels
            ↓
Système d'exploitation / runtime
            ↓
Architecture matérielle
            ↓
Électronique et physique
```

An abstraction hides details without making them disappear.

Example:

```python
print("Bonjour")
```

appears simple, but involves, among other things:

1. a Python language and runtime;
2. system calls;
3. a terminal;
4. a kernel;
5. drivers;
6. a processor;
7. memory;
8. a display device.

---

# 2. Representing Information

## 2.1 Information and Symbol

A computer does not naturally "understand" numbers, letters, or images.

It manipulates **physical states** to which we assign meaning.

In modern digital computers, these states are generally represented by **bits**.

## 2.2 Bit and Byte

A **bit** (*binary digit*) has a value of:

```text
0 ou 1
```

A **byte** contains 8 bits.

```text
1 octet = 8 bits
```

With `n` bits, one can represent:

```text
2^n états distincts
```

Example:

```text
8 bits → 256 combinaisons
```

## 2.3 Decimal and Binary Prefixes

Do not confuse:

| Prefix | Value |
|---|---:|
| kB | 1,000 bytes |
| MB | 1,000² bytes |
| GB | 1,000³ bytes |
| KiB | 1,024 bytes |
| MiB | 1,024² bytes |
| GiB | 1,024³ bytes |

Disk manufacturers typically use decimal prefixes.

## 2.4 Number Bases

Common bases are:

- binary: base 2;
- decimal: base 10;
- hexadecimal: base 16.

Example:

```text
42₁₀ = 101010₂ = 2A₁₆
```

Hexadecimal is convenient because one hexadecimal digit represents exactly 4 bits.

## 2.5 Signed Integers

Modern processors typically use **two's complement** for signed integers.

For an 8-bit signed integer:

```text
-128 à +127
```

## 2.6 Floating-Point Numbers

Floating-point numbers are finite approximations.

Thus:

```python
0.1 + 0.2 == 0.3
```

may be false in many languages using IEEE 754.

This is not a language bug: `0.1` does not have an exact finite binary representation.

For monetary values, it is often preferable to use:

- integers representing the smallest units;
- or an appropriate decimal type.

## 2.7 Text: Unicode

ASCII is insufficient to represent the world's writing systems.

**Unicode** associates code points with characters.

UTF-8 is now the dominant encoding on the web and in modern Unix systems.

Important:

```text
caractère ≠ octet
```

and sometimes even:

```text
grapheme affiché ≠ un seul point de code
```

## 2.8 Images

A raster image can be viewed as a grid of pixels.

Each pixel typically encodes:

```text
R, G, B
```

optionally with an alpha channel.

A vector image, by contrast, describes mathematical shapes.

See also:

- raster: PNG, JPEG, WebP, AVIF;
- vector: SVG.

## 2.9 Sound and Video

A digital audio signal comes from **sampling** a continuous signal.

Fundamental concepts:

- sampling rate;
- bit depth;
- channels;
- compression with or without loss.

Video adds a sequence of images, typically compressed using temporal and spatial prediction.

## 2.10 Compression

Two main categories:

### Lossless

The original data is reconstructed exactly.

Examples:

- DEFLATE;
- gzip;
- zstd;
- PNG.

### Lossy

Some information is intentionally removed.

Examples:

- JPEG;
- Opus/AAC;
- modern video codecs.

---

# 3. A Condensed History of Computing

> [!warning]
> A history of computing is not a straight line progressing mechanically from the abacus to the smartphone. Several traditions—computation, logic, automation, telecommunications, electronics, and information theory—gradually converge.

## 3.1 Writing, Numbers, and External Memory

Long before computing machines, societies developed:

- numerical systems;
- writing;
- tables;
- accounting instruments.

Mesopotamian tablets and clay envelopes already show that a complex society depends on reliable systems for **representation and storage of information**.

## 3.2 Ancient Computing Machines

The **Antikythera mechanism**, designed in ancient Greece, is a gear-based astronomical device capable of modeling celestial cycles.

It can be considered a remarkable specialized analog mechanical calculator, not as a modern programmable computer.

## 3.3 Pascaline

Blaise Pascal built in the 17th century machines designed primarily to automate addition and subtraction.

Multiplications and divisions can be achieved through repeated procedures, but should not be described as four equivalent mechanical operations.

## 3.4 Jacquard and punched cards

The Jacquard loom from the early 19th century uses punched cards to control the weaving pattern.

It illustrates a fundamental idea:

> separate the machine from the description of what it must perform.

## 3.5 Babbage and Lovelace

Charles Babbage designed, among other things:

- the Difference Engine;
- the Analytical Engine.

The Analytical Engine anticipated remarkably modern concepts:

- computing unit;
- memory;
- instructions;
- input/output;
- branches and repetitions.

Ada Lovelace published in 1843 notes on this machine, including an algorithm intended for calculating Bernoulli numbers.

She is often presented as one of the first people to describe a program intended for a general-purpose machine.

## 3.6 Hollerith

For the 1890 U.S. census, Herman Hollerith developed electromechanical equipment using punched cards.

This mechanography contributed to the industrial history that later led to IBM.

## 3.7 Mathematical foundations

Several ideas changed the very nature of the question: "What is computation?"

Among them:

- Boolean algebra;
- formal logic;
- computability;
- Turing machine;
- Shannon's information theory.

## 3.8 Early electronic computers

The 1940s saw the emergence of several major machines.

ENIAC, completed in the mid-1940s, is one of the earliest general-purpose electronic digital computers.

Note: the **PDP-11 dates from 1970**, not 1945.

## 3.9 Stored-program architecture

A decisive idea consists of storing in memory:

- data;
- instructions.

It is associated with the so-called **von Neumann** model, even though its actual history involves multiple researchers and projects.

## 3.10 Transistor and integrated circuits

Electronics gradually transitioned:

```text
tubes à vide
→ transistors
→ circuits intégrés
→ microprocesseurs
```

This evolution enabled:

- miniaturization;
- reliability;
- reduced cost;
- dramatic performance increases.

## 3.11 Minicomputers

The DEC PDP-11, commercialized from 1970, profoundly influenced 1970s computing.

It played a key role in the history of Unix.

## 3.12 Microcomputers and PCs

In the 1970s and 1980s, the microprocessor made the personal computer possible.

The 1981 IBM PC 5150 notably uses an Intel 8088 running at approximately **4.77 MHz**, not 1.77 MHz.

## 3.13 Graphical user interfaces

The widespread adoption of:

- the mouse;
- windows;
- icons;
- graphical user interfaces

fundamentally changed access to computing.

## 3.14 Internet and Web

Internet is a network of networks based on the TCP/IP family.

The **World Wide Web** is an application built on top of Internet.

It historically relies on three essential components:

- URL/URI;
- HTTP;
- HTML.

See [[HTTP]], [[HTML]] and [[Les protocoles de communications]].

## 3.15 Smartphones, cloud, and ubiquitous computing

The smartphone combines:

- computation;
- networking;
- sensors;
- geolocation;
- camera;
- storage;
- touch interface.

The cloud industrializes access to computing capabilities via datacenters and APIs.

## 3.16 Accelerators and AI

GPUs, then various dedicated accelerators, increasingly play a role in:

- scientific computing;
- graphics;
- machine learning;
- generative AI.

---

# 4. Hardware architecture

## 4.1 A computer is a system

A modern computer typically integrates:

```text
CPU
RAM
stockage
contrôleurs
bus/interconnexions
périphériques
firmware
```

## 4.2 von Neumann Architecture

The simplified conceptual diagram:

```mermaid
flowchart LR
    IN[Entrées] --> CPU[CPU]
    CPU <--> MEM[Mémoire]
    CPU --> OUT[Sorties]
    MEM <--> STO[Stockage]
```

The processor executes a conceptual cycle:

```text
fetch → decode → execute
```

In practice, modern processors are significantly more complex:

- pipelining;
- superscalar execution;
- branch prediction;
- speculative execution;
- multiple cache levels;
- multiple cores;
- hardware concurrency.

## 4.3 Harvard Architecture

The Harvard model conceptually separates instruction memory and data memory.

Many modern processors combine ideas from both Harvard and von Neumann models, for example with separate L1 instruction and data caches.

## 4.4 ISA: Processor Language

An **Instruction Set Architecture** defines the visible interface between low-level software and the processor:

- instructions;
- registers;
- addressing modes;
- state conventions;
- privilege levels.

Examples:

- x86-64;
- Arm;
- RISC-V.

An ISA is not a microarchitecture.

Two processors can execute the same ISA with very different internal designs.

## 4.5 RISC and CISC

The historical RISC/CISC distinction remains useful pedagogically but no longer adequately describes modern processors.

A modern x86 core, for example, may decode its complex instructions into simpler internal micro-operations.

## 4.6 Memory and Hierarchy

The faster a memory is, the more expensive and limited it generally is.

```text
registres
↓
L1
↓
L2
↓
L3
↓
RAM
↓
SSD
↓
stockage distant / archive
```

Therefore, program performance depends heavily on **memory access locality**.

## 4.7 RAM and Virtual Memory

RAM contains active data.

The operating system typically provides **virtual memory**, which:

- isolates processes;
- translates virtual addresses to physical pages;
- enables file mapping;
- facilitates controlled memory sharing.

## 4.8 Storage

Notable distinctions include:

- HDD;
- SSD SATA;
- SSD NVMe;
- network storage;
- object storage;
- archives.

Persistent storage is not a transparent extension of RAM: latency, throughput, atomicity, and durability differ.

## 4.9 GPU and NPU

A CPU is designed to be general-purpose and efficient across a wide range of tasks.

A GPU prioritizes massive parallelism across many data elements.

NPUs/TPUs and other accelerators target common operations in machine learning.

## 4.10 Firmware, BIOS, and UEFI

Firmware initializes the machine and enables booting the operating system.

On modern PCs, **UEFI** has largely replaced the historical BIOS.

The common UEFI specification is **2.11**.

See also [[Initialisation système et des services]].

## 4.11 Moore's Law: What It Actually Says

Moore's Law is a historical observation about the growth in the number of economically integrable components on a circuit, not a physical law promising perpetual doubling of performance every 18 months.

Today, gains also come from:

- parallelism;
- accelerators;
- 3D/chiplet packaging;
- architectural improvements;
- software.

---

# 5. Digital Logic

## 5.1 Logic Gates

The classic building blocks:

- NOT;
- AND;
- OR;
- XOR;
- NAND;
- NOR.

These enable the construction of:

- adders;
- multiplexers;
- registers;
- counters;
- memories;
- processors.

## 5.2 Boolean Algebra

Boolean expressions are fundamental for:

- hardware logic;
- conditions;
- filters;
- queries;
- circuits.

See [[Systèmes numériques]] and [[Logique]].

---

# 6. Operating Systems

## 6.1 Role

An operating system provides an abstraction and policy for sharing hardware resources.

It manages, among other things:

- CPU;
- memory;
- peripherals;
- storage;
- networking;
- users;
- security;
- processes.

## 6.2 Kernel and User Space

On a system like GNU/Linux:

```text
applications
    ↓
bibliothèques / runtimes
    ↓
appels système
    ↓
noyau Linux
    ↓
matériel
```

See [[GNULinux]].

## 6.3 Processes and Threads

A **process** has, among other things:

- an address space;
- resources;
- an execution context.

A process can contain multiple **threads** sharing some of these resources.

## 6.4 Scheduling

The scheduler allocates CPU time among runnable tasks.

Concepts:

- preemption;
- priority;
- real-time;
- CPU affinity;
- starvation.

## 6.5 File Systems

A file system organizes:

- names;
- directories;
- metadata;
- permissions;
- data blocks.

Examples:

- ext4;
- XFS;
- Btrfs;
- NTFS;
- APFS.

## 6.6 Isolation and Containers

On Linux, containers rely on:

- namespaces;
- cgroups;
- capabilities;
- file systems;
- kernel security mechanisms.

See [[Les namespaces Linux]] and [[Docker]].

---

# 7. Networks

## 7.1 Why a Network?

A network allows multiple systems to exchange information.

Fundamental problems include:

- addressing;
- routing;
- reliability;
- congestion;
- security;
- discovery;
- naming.

## 7.2 Layered Model

A simplified representation:

```text
Application      HTTP, DNS, SSH, SMTP...
Transport        TCP, UDP, QUIC
Internet         IP, ICMP
Accès réseau     Ethernet, Wi-Fi...
Physique         cuivre, fibre, radio...
```

## 7.3 IP Address and Port

An IP address identifies a logical interface on an IP network.

A port allows distinguishing transport endpoints.

Example:

```text
192.0.2.10:443
```

## 7.4 DNS

DNS associates names with information, such as:

```text
example.org → adresses IP
```

It is a distributed, hierarchical, and cached system.

## 7.5 TCP, UDP, and QUIC

### TCP

Provides a **reliable and ordered byte stream**.

### UDP

Provides datagrams without guarantees of delivery or order.

### QUIC

Provides a modern secure transport over UDP and serves as the foundation for HTTP/3.

See [[Les protocoles de communications]] and [[HTTP]].

---

# 8. Programming Languages

## 8.1 A Language Is Not a Computer

A language allows expressing computations or transformations at a given abstraction level.

The program must then be:

- interpreted;
- compiled;
- translated to bytecode;
- JIT-compiled;
- or a combination of these strategies.

## 8.2 Very Concise Timeline

Key milestones:

| Language | Historical Milestone |
|---|---:|
| FORTRAN | 1950s |
| Lisp | 1958 |
| COBOL | 1959 |
| Simula | 1960s |
| C | early 1970s |
| Smalltalk | 1970s |
| Prolog | 1972 |
| SQL | 1970s |
| C++ | 1980s |
| Perl | 1987 |
| Haskell | 1990 |
| Python | 1991 |
| Lua | 1993 |
| Java | 1995 |
| JavaScript | 1995 |
| PHP | 1995 |
| C# | 2000 |
| Go | publicly announced in **2009**, Go 1 in 2012 |
| Rust | project started in 2006, Rust 1.0 in 2015 |
| TypeScript | 2012 |
| Kotlin | 2011, version 1.0 in 2016 |

For a detailed timeline, see [[Histoire des langages de programmation]].

## 8.3 Paradigms

### Imperative

The program describes a sequence of operations that modify a state.

### Procedural

Organization around procedures/functions.

### Object-Oriented

Organization around objects, responsibilities, and interactions.

### Functional

Emphasis on:

- functions;
- expressions;
- immutability;
- composition.

### Logic

The program expresses facts and rules, and a solver finds solutions.

### Dataflow / Reactive

Computation is organized around data flows and dependencies.

A modern language can support multiple paradigms.

## 8.4 Static or Dynamic

Do not confuse:

- compiled vs. interpreted language;
- static vs. dynamic typing;
- strong vs. weak typing.

These axes are distinct.

---

# 9. Algorithms

## 9.1 Algorithm

An algorithm is a finite procedure for solving a class of problems.

It should be described independently of a particular language when useful.

Example: finding the maximum in a list.

```text
maximum ← premier élément
pour chaque élément suivant :
    si élément > maximum :
        maximum ← élément
retourner maximum
```

## 9.2 Correctness

Two different questions:

1. Does the program terminate?
2. Does it produce the correct result?

## 9.3 Complexity

Asymptotic notation allows us to study how resources evolve with the size `n` of the input.

Common orders:

```text
O(1)
O(log n)
O(n)
O(n log n)
O(n²)
O(2^n)
```

## 9.4 Data Structures

Examples:

- array;
- linked list;
- stack;
- queue;
- hash table;
- tree;
- heap;
- graph.

The choice depends on the priority operations.

See [[Algorithmes avancés en Python]].

## 9.5 Time/Memory Trade-off

A faster solution may consume more memory, and vice versa.

A cache is a classic example of a trade-off:

```text
plus de mémoire
contre
moins de calcul ou moins d'I/O
```

---

# 10. Computational Theory

## 10.1 Computability

Not all mathematically formulated problems are necessarily computable by a general algorithm.

The **halting problem**, for example, shows that there is no universal program capable of deciding for any program and any input whether that program will terminate.

## 10.2 Turing Machine

The Turing machine is an abstract mathematical model of computation.

It does not describe the practical construction of a modern computer, but allows reasoning about what is computable.

## 10.3 Decidability and Complexity

Do not confuse:

- **decidable**: an algorithm exists that always terminates;
- **practically tractable**: this algorithm can be efficient enough for the considered size.

## 10.4 Incompleteness

Gödel's incompleteness theorems apply to certain sufficiently expressive formal systems.

They do not mean "computers can never know everything" in the vague sense often encountered in popularization.

---

# 11. Data and Databases

## 11.1 Data, Information, and Knowledge

Data is a representation.

Its interpretation depends on:

- a schema;
- a context;
- conventions;
- metadata.

## 11.2 Structured Data

Examples:

- relational tables;
- JSON;
- XML;
- RDF;
- columnar formats.

## 11.3 Relational Model

The relational model organizes data in the form of relations.

SQL, for example, allows:

- defining;
- querying;
- modifying;
- constraining data.

See [[Bases de données relationnelles]].

## 11.4 Transactions

Transactions allow grouping operations that must respect certain consistency and isolation properties.

Key concepts to know:

- ACID;
- isolation;
- concurrency;
- locking;
- MVCC.

## 11.5 NoSQL

"NoSQL" groups several different families:

- key-value;
- document;
- columnar;
- graphs.

It is not "SQL versus NoSQL": the choice depends on the model and constraints.

---

# 12. Software Engineering

## 12.1 What is Software?

Production software is not limited to source code.

It also includes:

- requirements;
- configuration;
- data;
- dependencies;
- tests;
- documentation;
- deployment scripts;
- observability;
- operational procedures;
- maintenance processes.

## 12.2 The main cost often comes after the first version

A living software must:

- evolve;
- be fixed;
- be secured;
- remain compatible;
- be understood by new people;
- survive environmental changes.

Therefore, **maintainability** is a major property.

## 12.3 Life Cycle

A modern view:

```mermaid
flowchart LR
    N[Besoin] --> D[Discovery / exigences]
    D --> C[Conception]
    C --> I[Implémentation]
    I --> T[Tests]
    T --> DEP[Déploiement]
    DEP --> O[Observation]
    O --> A[Apprentissage]
    A --> D
```

It is generally not a one-time chain.

## 12.4 Requirements

Notably, we distinguish:

### Functional

What the system must do.

### Non-functional / Quality Attributes

Examples:

- performance;
- security;
- availability;
- maintainability;
- compatibility;
- accessibility.

The **ISO/IEC 25010:2023** standard proposes a product quality model containing **nine characteristics**.

## 12.5 Design

Design addresses, among other things:

- responsibilities;
- modules;
- interfaces;
- dependencies;
- data model;
- flows;
- operational constraints.

See [[Architecture des logiciels]] and [[Design patterns]].

## 12.6 Implementation

A robust implementation involves more than just "getting the code to work":

- readability;
- tests;
- error handling;
- observability;
- security;
- documentation;
- automation.

## 12.7 Verification and Validation

### Verification

> Are we building the product correctly?

### Validation

> Are we building the right product?

## 12.8 Test Levels

Test levels can be distinguished as:

- unit tests;
- integration tests;
- contract tests;
- system tests;
- end-to-end tests;
- acceptance tests;
- performance tests;
- security tests.

## 12.9 Deployment

Modern deployment can include:

- CI/CD;
- containers;
- Infrastructure as Code;
- data migrations;
- feature flags;
- canary releases;
- rollbacks.

## 12.10 Maintenance

Useful types:

- corrective;
- adaptive;
- perfective;
- preventive.

The term "curative" is sometimes used informally, but *corrective* is more standard in software engineering.

## 12.11 Quality

A useful definition:

> Quality is the ability of a system to satisfy explicit and implicit needs in its usage context.

It is not reduced to the number of bugs.

---

# 13. Development Methods

## 13.1 V-Model

The V-Model maps specification/design activities to validation/test levels.

It can be relevant when:

- requirements are stabilized;
- strong traceability is needed;
- in a regulated context;
- when modifying expensive hardware.

It becomes problematic if misunderstood as:

> "testing only at the end."

## 13.2 Iterative and Incremental

### Iterative

Progressively improve a solution.

### Incremental

Progressively add usable capabilities.

These concepts are distinct but often combined.

## 13.3 Agile

Agility emphasizes:

- rapid feedback;
- collaboration;
- adaptation;
- frequent delivery of value.

See [[Les méthodes agiles]].

## 13.4 Unified Process

The Unified Process traditionally organizes the project into four phases:

1. Inception;
2. Elaboration;
3. Construction;
4. Transition.

It is:

- iterative;
- incremental;
- risk-driven;
- architecture-centric.

See [[Agile Unified Process (AUP)]].

## 13.5 MVP

A **Minimum Viable Product** is not "a rushed product."

It is a minimal version that allows learning something important from users or the market.

## 13.6 "RACHE Method"

The "RACHE Method" is a joke in the computer industry, not a serious engineering method.

It caricatures producing quickly without method or control.

It can serve as a pedagogical anti-pattern:

```text
pas d'exigences
+ pas de tests
+ pas de versionnement
+ déploiement improvisé
= dette et risque élevés
```

---

# 14. Versioning and Collaboration

## 14.1 Why Version?

Versioning enables:

- history;
- collaboration;
- experimentation;
- review;
- rollback;
- traceability.

## 14.2 Git

Git is a distributed version control system.

Key concepts:

```text
working tree
index
commit
branch
remote
merge/rebase
```

See [[git]].

## 14.3 A backup is not Git

Git protects the logical history of code, but does not replace:

- server backups;
- replication;
- archiving;
- disaster recovery.

---

# 15. Software Architecture

## 15.1 Why Architecture?

Architecture corresponds to difficult or costly-to-change structural decisions.

Examples:

- module boundaries;
- data model;
- protocols;
- deployment;
- security;
- external dependencies.

## 15.2 Some Styles

- modular monolith;
- client/server;
- layers;
- ports/adapters;
- event-driven;
- microservices;
- pipeline.

No style is inherently "best."

See [[Architecture des logiciels]].

## 15.3 Coupling and Cohesion

Good modularity generally seeks:

```text
forte cohésion interne
+
faible couplage externe
```

---

# 16. Web

## 16.1 Client and Server

Simplified Web architecture:

```text
Navigateur
    |
  HTTPS
    |
Serveur / API
    |
Services / Base de données
```

## 16.2 HTML, CSS, and JavaScript

- HTML: structure and semantics;
- CSS: presentation;
- JavaScript: behavior and client-side programming.

See:

- [[HTML]];
- [[CSS]];
- [[Javascript]].

## 16.3 HTTP

HTTP defines the semantics of exchanges:

- methods;
- status codes;
- headers;
- caching;
- representations.

See [[HTTP]].

## 16.4 Frontend and backend

### Frontend

Code executed or rendered for the user.

### Backend

Services executed on the server side.

However, the boundary has become less rigid with:

- SSR;
- edge computing;
- WebAssembly;
- BFF;
- hybrid applications.

---

# 17. Distributed systems and cloud

## 17.1 Distributed does not simply mean "multiple servers"

A distributed system must handle:

- latency;
- partial failures;
- concurrency;
- imperfect clocks;
- duplication;
- consistency.

## 17.2 Network failures are normal

In a distributed system, it must be assumed that:

- a message may be delayed;
- a service may be unavailable;
- a response may be lost;
- an operation may be repeated.

Hence the importance of:

- timeouts;
- controlled retries;
- idempotence;
- observability.

## 17.3 Cloud

The cloud provides resources through automated interfaces.

Classic models:

- IaaS;
- PaaS;
- SaaS.

Do not confuse:

```text
cloud ≠ automatiquement serverless
cloud ≠ automatiquement microservices
cloud ≠ absence de serveurs physiques
```

## 17.4 Containers

Containers facilitate the packaging and isolation of applications.

See [[Docker]].

---

# 18. Cybersecurity

## 18.1 Security is a property of the system

A system is not "secure" simply because it uses encryption.

Security depends on:

- design;
- configuration;
- identities;
- secrets;
- dependencies;
- updates;
- exploitation;
- users.

## 18.2 CIA

Three classic objectives:

### Confidentiality

Only authorized entities access the information.

### Integrity

Data and systems are not modified without authorization.

### Availability

The service remains accessible as needed.

## 18.3 Authentication and authorization

### Authentication

> Who are you?

### Authorization

> Do you have the right to perform this action?

See [[OAuth OpenID]] and [[LDAP]].

## 18.4 Encryption, hash, and signature

### Encryption

Reversible with the appropriate key.

### Cryptographic hash

A one-way transformation intended to produce a fingerprint.

### Digital signature

Allows verification of authenticity and integrity using a public key.

These mechanisms are not interchangeable.

## 18.5 Defense in depth

Multiple independent barriers are combined:

```text
identité
+ moindre privilège
+ segmentation
+ mises à jour
+ validation
+ chiffrement
+ journalisation
+ sauvegardes
+ détection
```

## 18.6 Risk management

The **NIST Cybersecurity Framework 2.0** organizes outcomes around six functions:

```text
Govern
Identify
Protect
Detect
Respond
Recover
```

See [[Sécurité avancée sous Linux]] and [[Sécurité avec Python]].

---

# 19. Privacy and law

## 19.1 Personal data

Personal data does not only mean "name and surname".

It can refer to any information relating to an identifiable person directly or indirectly.

See [[Règlement Général sur la Protection des Données (RGPD)]].

## 19.2 Privacy by design

Privacy protection must be considered from the design phase:

- minimization;
- purpose;
- retention period;
- access control;
- transparency;
- security.

## 19.3 Intellectual property

Code, documentation, data, and some models may fall under different legal regimes.

See [[Droits d'auteur]].

---

# 20. Free and open source software

## 20.1 Visible code does not automatically mean free software

A license must explicitly grant necessary rights.

## 20.2 License families

Examples:

### Permissive

- MIT;
- BSD;
- Apache-2.0.

### Copyleft

- GPL;
- LGPL;
- AGPL.

The choice depends on the project's objective.

## 20.3 Dependencies

Modern software often depends on hundreds of components.

Therefore, it is necessary to manage:

- versions;
- licenses;
- vulnerabilities;
- provenance;
- SBOM.

# 21. Artificial Intelligence

## 21.1 AI: A Broad Term

Artificial intelligence encompasses many approaches:

- rule-based systems;
- search;
- planning;
- optimization;
- machine learning;
- neural networks;
- generative models.

Do not reduce all AI to LLMs.

## 21.2 Machine Learning

Machine learning learns parameters from data.

Simplified diagram:

```text
données
   ↓
entraînement
   ↓
modèle
   ↓
prédictions
```

See [[Machine Learning]].

## 21.3 Deep Learning

Deep learning uses neural networks with many layers or learned transformations.

See:

- [[Pytorch]];
- [[Les CNN et RNN]];
- [[Les transformers]].

## 21.4 Language Models

An LLM produces distributions over **tokens**, not directly over "true ideas."

A model can therefore generate a response:

- syntactically convincing;
- but factually incorrect.

See [[LLM]].

## 21.5 RAG

Retrieval-Augmented Generation typically combines:

```text
question
  ↓
recherche de documents
  ↓
contexte récupéré
  ↓
modèle génératif
```

See [[RAG]].

## 21.6 Agents

An agent typically combines:

```text
modèle
+ contexte
+ outils
+ boucle de décision
+ permissions
```

Security then depends as much on the **harness** and tools as on the model itself.

See:

- [[Travailler avec Claude]];
- [[DeepSeek Harness]];
- [[Hermes Agent]].

## 21.7 AI Risk

The **NIST AI RMF 1.0** provides a voluntary framework for managing AI-related risks.

For generative AI, NIST also published a specific profile in 2024.

Common risks:

- factual errors;
- bias;
- data leakage;
- prompt injection;
- excessive dependency;
- automation errors;
- opacity;
- system drift.

---

# 22. Data, Statistics, and Data Science

## 22.1 From Raw to Result

A typical pipeline:

```text
collecte
→ validation
→ nettoyage
→ transformation
→ analyse
→ modélisation
→ évaluation
→ communication
```

## 22.2 Correlation and Causation

Correlation does not prove a causal relationship.

This distinction is fundamental in data science and AI.

## 22.3 Data Bias

A model can reproduce or amplify:

- collection bias;
- sampling bias;
- measurement errors;
- historical bias.

## 22.4 Reproducibility

A serious analysis documents:

- data;
- versions;
- transformations;
- code;
- random seeds;
- environment.

See [[Jupyter Notebook et Google Colab]], [[Pandas]], and [[Numpy]].

---

# 23. Parallelism and Concurrency

## 23.1 Concurrency

Multiple tasks progress during the same period.

## 23.2 Parallelism

Multiple operations execute simultaneously in reality.

These two concepts are not identical.

## 23.3 Risks

- race conditions;
- deadlocks;
- starvation;
- non-deterministic order;
- shared state corruption.

## 23.4 Models

Possible approaches:

- threads;
- processes;
- async/await;
- actor model;
- data parallelism;
- message passing.

---

# 24. Embedded, IoT, and Real-Time Systems

## 24.1 Embedded Systems

An embedded system is integrated into a product or equipment to fulfill a dedicated function.

Common constraints:

- power consumption;
- memory;
- cost;
- latency;
- safety;
- real-time.

## 24.2 Real-Time

Real-time does not mean "very fast."

It means that meeting a **time deadline** is part of the system's correctness.

## 24.3 IoT

Connected devices add:

- networking;
- identity;
- remote updates;
- telemetry;
- security risks.

See [[Sécurité des IOT en python avec SCADA]].

---

# 25. Quantum Computing and Other Emerging Architectures

## 25.1 Quantum Computing

A quantum computer exploits quantum phenomena for certain computations.

It does not replace a classical computer for all tasks.

Concepts:

- qubit;
- superposition;
- entanglement;
- measurement;
- quantum gates;
- error correction.

## 25.2 Beware of Marketing

It is necessary to distinguish between:

- scientific demonstration;
- prototype;
- specialized accelerator;
- general-purpose industrial product.

The same caution applies to:

- photonics;
- spintronics;
- neuromorphic computing;
- new memory technologies.

---

# 26. Information systems and organizations

## 26.1 An information system is more than just software

It includes:

```text
personnes
+ processus
+ règles
+ données
+ logiciels
+ infrastructures
```

## 26.2 Need vs solution

Common mistake:

> Start by choosing a technology before understanding the problem.

Preferred order:

```text
besoin
→ contraintes
→ critères de succès
→ options
→ décision technique
```

## 26.3 QQOQCCP

The questioning:

- Who?
- What?
- Where?
- When?
- How?
- How much?
- Why?

remains useful for exploring a problem, but does not replace requirement analysis or user validation.

## 26.4 CRUD

CRUD refers to four common operations:

```text
Create
Read
Update
Delete
```

It is not a complete software architecture.

## 26.5 KISS

**Keep It Simple** reminds us that a more complex solution must justify its complexity.

Simplicity does not mean:

- absence of architecture;
- absence of tests;
- absence of security.

---

# 27. Modeling and systems thinking

## 27.1 Model

A model is a deliberately simplified representation of a system.

A good model:

- answers a question;
- omits unnecessary details;
- makes its assumptions explicit.

## 27.2 Black box and white box

### Black box

We study the observable behavior without knowing the internal details.

### White box

We leverage knowledge of the internal structure.

These concepts are useful in:

- testing;
- security;
- system analysis;
- reverse engineering.

## 27.3 Feedback

Cybernetics, particularly associated with Norbert Wiener, emphasizes feedback loops.

In modern computing, this idea appears in:

- control;
- monitoring;
- autoscaling;
- learning;
- adaptive systems.

---

# 28. Quality and technical debt

## 28.1 Technical debt

Technical debt is a compromise whose cost will be paid later.

It can be:

- intentional;
- accidental;
- become debt due to a change in context.

## 28.2 Accidental and essential complexity

### Essential

Comes from the problem itself.

### Accidental

Comes from how we built the solution.

A good architecture primarily aims to reduce accidental complexity.

## 28.3 Observability

A production application must allow answering:

```text
Que se passe-t-il ?
Pourquoi ?
Depuis quand ?
Qui est affecté ?
```

The three classic signals:

- logs;
- metrics;
- traces.

---

# 29. Debugging and problem solving

## 29.1 Do not make random changes

A general method:

1. reproduce;
2. observe;
3. reduce;
4. formulate a hypothesis;
5. design a discriminant test;
6. measure;
7. fix;
8. verify no regression.

## 29.2 Read the error message

This seems obvious but remains one of the most valuable steps.

Note:

- type;
- message;
- stack trace;
- context;
- input;
- software version.

## 29.3 Reduce the problem

Create a **minimal reproducible example** to reduce:

- the number of variables;
- noise;
- investigation time.

## 29.4 Dichotomy

Git, for example, provides:

```bash
git bisect
```

to find the commit that introduced a regression.

## 29.5 Compare expected and observed

```text
Attendu : X
Observé : Y
Différence : ?
```

This simple formulation is often more effective than a lengthy description of the symptom.

---

# 30. Basic operational security

Every student or developer should master at least:

- updates;
- backups;
- password manager;
- MFA;
- SSH keys;
- least privilege;
- disk encryption;
- TLS validation;
- secrets outside the Git repository;
- verified dependencies;
- logs and alerts.

Example of a secret to **never** commit:

```text
API_KEY=sk-...
```

If a secret has been committed to Git, removing it from the last commit is not enough: it must also be **revoked**.

---

# 31. Ethics, accessibility, and impacts

## 31.1 A technical decision has human effects

Examples:

- data collection;
- automatic scoring;
- accessibility;
- energy consumption;
- vendor lock-in;
- monitoring;
- algorithmic exclusion.

## 31.2 Accessibility

Accessibility is not a graphical finishing touch.

It particularly concerns:

- keyboard navigation;
- screen readers;
- contrast;
- semantic structure;
- cognition;
- motor skills.

An inaccessible product is a functionally incomplete product for part of its users.

## 31.3 Reducing resource use

Reducing unnecessary resources can simultaneously improve:

- cost;
- performance;
- autonomy;
- environmental impact.

But measurement is required: a local optimization can shift the cost elsewhere.

---

# 32. A Map of Computer Science Disciplines

A non-exhaustive representation:

```mermaid
mindmap
  root((Informatique))
    Théorie
      Algorithmique
      Calculabilité
      Complexité
      Logique
    Matériel
      Architecture CPU
      Électronique
      Embarqué
      Accélérateurs
    Systèmes
      OS
      Réseaux
      Distribué
      Cloud
    Logiciel
      Langages
      Génie logiciel
      Architecture
      Tests
    Données
      Bases de données
      Data engineering
      Data science
    IA
      Machine learning
      Deep learning
      IA générative
      Agents
    Sécurité
      Cryptographie
      Sécurité systèmes
      Sécurité réseau
      AppSec
    Interaction
      IHM
      Web
      Accessibilité
```

The boundaries overlap extensively.

---

# 33. Minimal Toolset

A beginner seriously learning computer science should gradually master:

## System

```text
Linux ou autre OS en comprenant fichiers/processus/réseau
```

See [[GNULinux]].

## Shell

Basic commands:

```bash
pwd
ls
cd
cp
mv
rm
mkdir
cat
less
grep
find
ps
ss
curl
```

## Editor

See [[Visual studio code]].

## Git

See [[git]].

## General-purpose Language

Python is an excellent educational and professional language.

See [[Python]].

## SQL

See [[Bases de données relationnelles]].

## Networking

Know how to use at minimum:

```bash
ip
ss
dig
curl
ping
tracepath
```

## Documentation

Know how to:

- read official documentation;
- distinguish stable and preview versions;
- check the date;
- read a changelog;
- search for a minimal bug.

---

# 34. How to Learn Computer Science

## 34.1 Build Mental Models

Avoid learning commands by heart only.

For each tool, ask:

```text
Quel problème résout-il ?
Quel est son modèle ?
Quelles sont ses abstractions ?
Quelles sont ses limites ?
```

## 34.2 Alternate Theory and Practice

Effective cycle:

```text
concept
→ petit exercice
→ erreur
→ diagnostic
→ correction
→ reformulation
```

## 34.3 Read Code

Learning comes from reading:

- well-designed small projects;
- libraries;
- tests;
- changelogs;
- pull requests.

## 34.4 Write

Explaining a concept forces you to identify poorly understood areas.

Creating your own notes is therefore a learning activity, not just archiving.

## 34.5 Use AI Without Delegating Understanding

An AI can help with:

- explaining;
- generating an example;
- suggesting tests;
- critiquing a design;
- searching documentation.

But it can also:

- invent an API;
- use an outdated version;
- mask an error behind a plausible response.

A good practice:

```text
IA → hypothèse / accélérateur
Documentation + tests → validation
```

---

# 35. Practical Exercises

## Lab 1 — Represent Information

Objective: understand bits, bytes, and encoding.

1. convert `42` to binary and hexadecimal;
2. encode some characters in UTF-8;
3. compare size in characters and size in bytes;
4. explain why an emoji can use multiple code points.

## Lab 2 — Observe Your Machine

Under GNU/Linux:

```bash
lscpu
free -h
lsblk
uname -a
lspci
```

Identify:

- ISA;
- number of cores;
- memory;
- storage;
- kernel.

## Lab 3 — Processes

```bash
ps aux
pstree
```

Then run:

```bash
sleep 300 &
```

Find:

- PID;
- PPID;
- state;
- parent process.

## Lab 4 — Networking

```bash
ip addr
ip route
ss -lntup
dig example.org
curl -I https://example.org
```

Draw the chain:

```text
application → DNS → TCP/QUIC → TLS → HTTP
```

## Lab 5 — Small Algorithm

Write in pseudocode then in Python:

- minimum;
- maximum;
- average;
- median.

Compare time and memory costs.

## Lab 6 — Git

Create a repository:

```bash
git init
```

Then:

1. three commits;
2. a branch;
3. a concurrent modification;
4. a merge;
5. inspect with `git log --graph`.

## Lab 7 — Database

With SQLite:

1. create `users` and `orders`;
2. define PK and FK;
3. add constraints;
4. write a join;
5. explain what a transaction guarantees.

## Lab 8 — Mini Web Application

Build:

```text
formulaire HTML
→ API
→ validation
→ base de données
→ réponse
```

Identify at each layer:

- incoming data;
- responsibilities;
- possible errors;
- security boundaries.

## Lab 9 — Security Analysis

Choose a small application and identify:

- assets;
- actors;
- trust boundaries;
- secrets;
- risks;
- defense measures.

## Lab 10 — Debugging

Take a real bug and produce a ticket:

```text
Symptôme
Étapes de reproduction
Résultat attendu
Résultat observé
Hypothèses
Tests
Cause
Correction
Test de non-régression
```

## Lab 11 — AI

Compare on the same question:

1. response from an LLM without source;
2. response with provided documentation;
3. manual verification.

List:

- errors;
- omissions;
- unverified statements.

## Lab 12 — Skills Map

Create a personal skills map:

```text
Je connais
Je pratique avec aide
Je pratique seul
Je peux expliquer
Je peux diagnostiquer
```

for:

- system;
- network;
- programming;
- algorithms;
- Git;
- SQL;
- security;
- Web;
- AI.

---

# 36. Final Project — Understand a System End-to-End

Choose a simple application, for example a web to-do list.

## 36.1 Minimal Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> B[Navigateur]
    B -->|HTTPS| API[API]
    API --> DB[(Base de données)]
    API --> OBS[Logs / métriques]
```

## 36.2 Deliverables

Produce:

1. architecture diagram;
2. data model;
3. Git repository;
4. small implementation;
5. tests;
6. launch procedure;
7. security analysis;
8. backup procedure;
9. minimal observability;
10. short retrospective.

## 36.3 Questions to Be Able to Answer

### Hardware

Where does the computation take place?

### OS

What processes are running?

### Network

What ports/protocols are used?

### Data

Where are the data stored?

### Security

Who can do what?

### Software

What are the module boundaries?

### Operations

How to detect a failure?

### Maintenance

How to evolve the schema without losing data?

---

# 37. General Computer Science Culture Checklist

## Fundamentals

- [ ] I can explain bit, byte, encoding, and Unicode.
- [ ] I distinguish CPU, RAM, and storage.
- [ ] I distinguish ISA and microarchitecture.
- [ ] I understand processes, threads, and virtual memory.
- [ ] I can explain IP address, port, DNS, TCP, UDP, and HTTP.
- [ ] I know what an algorithm and asymptotic complexity are.
- [ ] I distinguish language, compiler, runtime, and OS.
- [ ] I understand table, key, constraint, and transaction.

## Software Engineering

- [ ] I use Git.
- [ ] I can write and run tests.
- [ ] I understand CI/CD.
- [ ] I distinguish verification and validation.
- [ ] I understand technical debt.
- [ ] I know an architecture is a series of trade-offs.

## Security

- [ ] I distinguish authentication and authorization.
- [ ] I distinguish encryption, hash, and signature.
- [ ] I don't put secrets in Git.
- [ ] I know the principle of least privilege.
- [ ] I know a backup must be restorable and tested.

## AI

- [ ] I distinguish AI, ML, deep learning, and LLM.
- [ ] I know an LLM predicts tokens and can hallucinate.
- [ ] I know agent tools create a new security boundary.
- [ ] I verify important statements against sources or through tests.

---

# 38. Glossary

**API**
Programming interface allowing components to interact according to a contract.

**Algorithm**
Finite procedure for solving a class of problems.

**Byte** (French: *octet*)
Group of eight bits in modern usage.

**CPU**
General-purpose processor executing machine instructions.

**Firmware**
Low-level software embedded in a device.

**ISA**
Instruction set interface visible to low-level software.

**Kernel** (French: *noyau*)
Central component of an OS managing resources and exposing system calls.

**LLM**
Large language model primarily trained to model token sequences.

**Process**
Instance of a running program with its context and resources.

**Runtime**
Execution environment providing necessary services for a program.

**Distributed system**
System where multiple components communicate over a network and can fail independently.

**Thread**
Execution flow typically sharing the memory space of its process.

**Transaction**
Set of operations processed according to guarantees defined by the data system.

---

# 39. References and Related Courses

## General References

- [CS2023 — ACM/IEEE-CS/AAAI Computer Science Curricula](https://csed.acm.org/)
- [ISO/IEC 25010:2023 — Product Quality Model](https://www.iso.org/standard/78176.html)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [UEFI Specification](https://uefi.org/specifications)

## Courses from the repository to explore further

### Systems

- [[GNULinux]]
- [[Initialisation système et des services]]
- [[Les namespaces Linux]]
- [[proc]]
- [[Docker]]

### Networking and Web

- [[Les protocoles de communications]]
- [[HTTP]]
- [[HTML]]
- [[CSS]]
- [[Javascript]]

### Programming

- [[Histoire des langages de programmation]]
- [[Python]]
- [[C++]]
- [[Algorithmes avancés en Python]]
- [[Design patterns]]

### Data

- [[Bases de données relationnelles]]
- [[Pandas]]
- [[Numpy]]
- [[Data Mining en Python]]

### Software Engineering

- [[Architecture des logiciels]]
- [[git]]
- [[Les méthodes agiles]]
- [[Agile Unified Process (AUP)]]
- [[TOGAF]]

### Security and Identity

- [[Sécurité avancée sous Linux]]
- [[Sécurité avec Python]]
- [[OAuth OpenID]]
- [[LDAP]]
- [[Règlement Général sur la Protection des Données (RGPD)]]

### AI

- [[Machine Learning]]
- [[Pytorch]]
- [[Les CNN et RNN]]
- [[Les transformers]]
- [[LLM]]
- [[RAG]]
- [[DeepSeek Harness]]
- [[Hermes Agent]]
- [[Travailler avec Claude]]
