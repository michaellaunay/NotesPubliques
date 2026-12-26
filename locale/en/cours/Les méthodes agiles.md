---
schema_version: 1
uid: 01M02EX5BA0GPZ34W2Y9TN7Q2H
titre: Agile Methods
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- methodes-agiles
- scrum
- kanban
- extreme-programming
- lean
- product-management
- devops
resume: 'Comprehensive and updated course on Agile methodology in software development: Agile Manifesto, Scrum 2020, XP, Kanban 2025, Lean, product discovery, estimation and forecasting, flow metrics and DORA, engineering practices, DevOps, leadership, scaling, AI, and anti-patterns.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BA51DF3MXPT8ATMX82
empreinte_source: d22e0e5d00284b65f70f8e5779de9988
---
# Agile Methods

> [!abstract] Objective
> Understand agility as a way of making decisions under uncertainty rather than a ritual: Manifesto, Scrum 2020, XP, Kanban, Lean, and product discovery, estimation and forecasting, flow metrics and DORA, engineering practices and DevOps, leadership and scaling—with a critical look at what works and what has drifted.

See also: [[Agile Unified Process (AUP)]], [[git]], [[Docker]], [[Architecture des logiciels]], [[TOGAF]].

> [!important]
> **Agile is neither a ticketing tool, nor a sequence of meetings, nor a synonym for Scrum.**
> Agility is a way of working in uncertainty by shortening feedback loops, delivering value in small increments, and adapting decisions based on what is learned.

This course presents the foundations of agility and the main frameworks and methods used in digital product development. It deliberately distinguishes between:

- the **values and principles** of agility;
- **frameworks** such as Scrum;
- **flow strategies** such as Kanban;
- **engineering practices** such as XP, TDD, or continuous integration;
- **product discovery** practices;
- **delivery** and DevOps practices;
- **result, flow, and quality** metrics.

The goal is not to follow a "pure" method, but to understand the mechanisms that reduce risk and increase delivered value.

See also:

- [[Agile Unified Process (AUP)]];
- [[Architecture des logiciels]];
- [[Design patterns]];
- [[git]];
- [[Docker]].

---

# Table of Contents

1. Foundations of Agility
2. Complexity, empiricism, and product thinking
3. Scrum
4. Extreme Programming (XP)
5. Kanban
6. Lean Software Development
7. DSDM, Crystal, FDD, and AUP
8. Product discovery and dual-track
9. Backlog, user stories, and vertical slicing
10. Estimation, commitment, and forecasting
11. Measurements: value, flow, and DORA
12. Engineering practices promoting agility
13. DevOps, CI/CD, and continuous delivery
14. Quality, testing, and Definition of Done
15. Team, collaboration, and facilitation
16. Leadership and organization
17. Scaling agility
18. Agility, regulatory constraints, and hybrid approaches
19. Distributed and asynchronous work
20. Management and collaboration tools
21. Generative AI and agile teams
22. Anti-patterns and false agility
23. Choosing and adapting an approach
24. Full case study
25. Practical exercises
26. Final project
27. Checklists
28. Glossary
29. References

---

# 1. Foundations of Agility

## 1.1 Definition

Agility is a development approach suited for environments where:

- the need is imperfectly known at the outset;
- priorities can change;
- solutions must be experimented with;
- technical quality must be maintained despite changes;
- user feedback allows for improving the direction taken.

The core idea is to **reduce the size and duration of bets**.

Rather than:

```text
18 mois de spécification
        ↓
12 mois de développement
        ↓
3 mois de recette
        ↓
Découverte tardive que le produit ne répond pas au besoin
```

we aim for:

```text
Hypothèse
   ↓
Petit incrément
   ↓
Validation
   ↓
Mesure
   ↓
Apprentissage
   ↓
Adaptation
```

## 1.2 History

Agility did not suddenly appear in 2001. It stems from several movements:

- iterative and incremental development;
- prototyping;
- Lean and the Toyota production system;
- structured programming;
- Smalltalk and object-oriented communities;
- Rapid Application Development;
- Scrum;
- Extreme Programming;
- Crystal;
- DSDM;
- incremental delivery practices.

```mermaid
timeline
    title Repères historiques
    1950-1980 : Premières pratiques itératives et incrémentales
    1980s : Lean, Smalltalk et développement évolutif
    1990s : Scrum, XP, DSDM, Crystal, FDD
    2001 : Manifeste Agile
    2000s : Adoption massive de Scrum et XP
    2010s : DevOps, Lean Startup, Continuous Delivery, Kanban logiciel
    2020 : Scrum Guide simplifié et Product Goal
    2025 : Mise à jour majeure du Kanban Guide
    2026 : DORA formalise un modèle à cinq métriques de delivery
```

## 1.3 The Agile Manifesto

The **Manifesto for Agile Software Development** was published in February 2001 by 17 practitioners.

It contains four values. The fundamental idea is not to eliminate the right-hand elements, but to place greater emphasis on the left-hand ones:

| We value more | Without removing |
|---|---|
| individuals and interactions | processes and tools |
| working software | comprehensive documentation |
| customer collaboration | contractual negotiation |
| responding to change | following a plan |

> [!warning]
> The Agile Manifesto does not say: "no documentation," "no processes," "no contract," or "no plan."

## 1.4 The 12 Principles

The twelve principles can be grouped into six ideas:

### Deliver Early and Often

Value should reach users quickly, rather than waiting for the end of a large project.

### Embrace Learning

A change in requirements is not automatically a failure of planning. It can be the result of a better understanding of the problem.

### Close Collaboration

Product, business, users, and development must build the solution together.

### Self-Organizing Teams

Teams need autonomy, skills, information, and an environment that allows them to act.

### Technical Excellence

The ability to change quickly depends directly on the quality of the software.

### Continuous Improvement

A team regularly inspects its way of working and experiments with improvements.

## 1.5 Agile Is Not Synonymous with Scrum

```text
Agilité
├── valeurs et principes
├── Scrum
├── Kanban
├── Extreme Programming
├── Lean
├── Crystal
├── DSDM
├── FDD
└── nombreuses pratiques complémentaires
```

An team can be very agile without Scrum.

Conversely, a team can organize all Scrum events and remain deeply non-agile if:

- they never actually deliver;
- user feedback arrives too late;
- all decisions remain centralized;
- sprints are simply mini-waterfall phases;
- technical quality continuously degrades.

---

# 2. Complexity, Empiricism, and Product Thinking

## 2.1 Complicated Work and Complex Work

It is useful to distinguish:

- a **simple** problem: a widely known solution;
- a **complicated** problem: expertise required but a solution that can be analyzed;
- a **complex** problem: cause-effect relationships difficult to know in advance;
- a **chaotic** crisis: stabilize before optimizing.

Product development often contains a strong complex component:

- we don't exactly know what users want;
- we don't know which solution will work;
- technology interacts with the organization;
- competitors and the market evolve.

In this case, experimentation is often more reliable than a detailed long-term plan.

## 2.2 Empiricism

Scrum formalizes three pillars:

1. **transparency**;
2. **inspection**;
3. **adaptation**.

This cycle is found in most agile approaches:

```mermaid
flowchart LR
    A[Hypothèse] --> B[Action]
    B --> C[Résultat observable]
    C --> D[Inspection]
    D --> E[Apprentissage]
    E --> F[Adaptation]
    F --> A
```

## 2.3 Project and Product

A project typically has:

- a start date;
- an end date;
- a budget;
- a scope.

A product lives as long as it creates value.

Therefore, product thinking prioritizes:

```text
output  → ce que nous fabriquons
outcome → ce qui change pour l'utilisateur ou l'organisation
impact  → résultat durable recherché
```

Example:

```text
Output : ajouter une fonctionnalité de recherche
Outcome : les utilisateurs trouvent plus rapidement un document
Impact : réduction de 30 % du temps moyen de traitement d'un dossier
```

## 2.4 Uncertainty and Batch Size

A central technique of agility is to reduce the **batch size**.

A small change is generally:

- faster to develop;
- simpler to review;
- easier to test;
- less risky to deploy;
- simpler to cancel;
- faster to validate with users.

## 2.5 Feedback Loops

A team seeks to reduce several delays:

| Feedback | Example |
|---|---|
| compilation | seconds |
| unit tests | seconds/minutes |
| CI | minutes |
| code review | hours |
| integration | hours |
| deployment | hours/days |
| user | days |
| market | weeks/months |

Real agility depends heavily on these technical loops.

---

# 3. Scrum

## 3.1 Scrum Today

As of August 29, 2026, the current official version of the **Scrum Guide remains the November 2020 version**.

Scrum is a lightweight framework for solving complex problems and generating value through adaptive solutions.

It is intentionally not prescriptive.

## 3.2 Scrum Theory

Scrum is based on:

- empiricism;
- Lean thinking.

Its three pillars are:

- transparency;
- inspection;
- adaptation.

Its five values are:

- commitment;
- focus;
- openness;
- respect;
- courage.

## 3.3 One Scrum Team

Since the Scrum Guide 2020, there is no longer a separate "development team" distinct from the Product Owner and Scrum Master.

The **Scrum Team** has three accountabilities:

```text
Scrum Team
├── Product Owner
├── Scrum Master
└── Developers
```

The guide states that a Scrum Team is generally composed of **10 people or fewer**.

It is:

- cross-functional;
- self-managing;
- focused on a single Product Goal at a time.

## 3.4 Product Owner

The Product Owner is responsible for **maximizing the value of the product**.

They are also accountable for effectively managing the Product Backlog, including:

- developing and communicating the Product Goal;
- creating or having created understandable backlog items;
- ordering the Product Backlog;
- making the backlog transparent and understood.

The Product Owner may delegate activities but remains accountable.

> [!important]
> The Product Owner is **a single person**, not a committee.

## 3.5 Scrum Master

The Scrum Master is accountable for the effectiveness of Scrum.

They help:

- the Scrum Team;
- the Product Owner;
- the organization.

They must not become:

- a meeting secretary;
- a traditional project manager in a new role;
- a hierarchical manager of Developers;
- a person assigned to assign tasks.

## 3.6 Developers

Developers are the people committed to creating an increment of potentially shippable work each Sprint.

They are accountable for:

- creating the Sprint plan;
- adhering to the Definition of Done;
- adapting their plan daily;
- holding each other accountable as professionals.

## 3.7 The Sprint

The Sprint is the container for all other Scrum events.

It has a fixed duration of **one month or less**.

A new Sprint begins immediately after the previous one ends.

During a Sprint:

- no changes should jeopardize the Sprint Goal;
- quality should not decrease;
- the Product Backlog may be refined;
- the scope may be renegotiated with the Product Owner as learning occurs.

## 3.8 Sprint Planning

For a one-month Sprint, Sprint Planning is timeboxed to a maximum of **8 hours**.

It addresses three topics:

1. **Why** is this Sprint valuable?
2. **What** can be accomplished?
3. **How** will the selected work be done?

The Sprint Goal is created during this planning.

## 3.9 Daily Scrum

The Daily Scrum is a **15-minute event for Developers**.

Its purpose is to inspect progress toward the Sprint Goal and adapt the Sprint Backlog.

The Scrum Guide 2020 no longer prescribes the three traditional questions:

- what did I do yesterday?
- what will I do today?
- do I have any impediments?

These may be used, but they are not a Scrum requirement.

> [!warning]
> The Daily Scrum is not a status report given to a manager or Scrum Master.

## 3.10 Sprint Review

For a one-month Sprint, the Sprint Review lasts a maximum of **4 hours**.

It is not just a demonstration.

It is a working session that allows:

- inspecting the Sprint result;
- evaluating changes in context;
- collaborating with stakeholders;
- adapting the Product Backlog.

## 3.11 Sprint Retrospective

For a one-month Sprint, it lasts a maximum of **3 hours**.

The team inspects:

- interactions;
- processes;
- tools;
- quality;
- issues;
- assumptions;
- improvements made.

A good retrospective ends with **one or a few concrete experiments**, not with a long list of good intentions.

## 3.12 The three artifacts

Scrum defines three artifacts:

| Artifact | Associated commitment |
|---|---|
| Product Backlog | Product Goal |
| Sprint Backlog | Sprint Goal |
| Increment | Definition of Done |

### Product Backlog

Emergent and ordered list of what is necessary to improve the product.

### Sprint Backlog

It contains:

```text
Sprint Goal → pourquoi
éléments sélectionnés → quoi
plan d'action → comment
```

### Increment

An Increment must be:

- usable;
- integrated with previous Increments;
- compliant with the Definition of Done.

An Increment can be delivered **before the Sprint Review**.

The Review is therefore not a "release gate".

## 3.13 Product Goal

The Product Goal describes a future state of the product serving as a target for the Scrum Team.

It is more enduring than a Sprint Goal.

```text
Vision
  ↓
Product Goal
  ↓
Sprint Goals successifs
  ↓
Increments
```

## 3.14 Definition of Done

The Definition of Done is a formal description of the state the Increment must reach to satisfy the product's quality measures.

Example:

```text
- code relu
- tests automatisés verts
- sécurité statique sans vulnérabilité bloquante
- migrations compatibles
- documentation utile mise à jour
- observabilité ajoutée si nécessaire
- déployable en production
```

It must not be confused with **acceptance criteria**, which are specific to a backlog item.

## 3.15 Refinement

Refinement is useful for:

- clarifying;
- splitting;
- reordering;
- estimating if it adds value;
- preparing the next items.

However:

> [!important]
> **Product Backlog Refinement is not an official Scrum event.**

It is an ongoing activity.

## 3.16 User stories and story points are not mandatory

Scrum does not require:

- user stories;
- story points;
- Planning Poker;
- Jira;
- velocity;
- burn-down charts.

These techniques are complementary.

## 3.17 Common Scrum mistakes

### Sprint = mini waterfall

```text
Semaine 1 : analyse
Semaine 2 : développement
Semaine 3 : tests
Semaine 4 : intégration
```

This model maintains large internal queues.

Vertical slices are preferred:

```text
fonction A : analyse + dev + test + intégration
fonction B : analyse + dev + test + intégration
...
```

### Story points as individual KPI

To be avoided at all costs.

### Missing Sprint Goal

Without an objective, the sprint becomes merely a list of independent tickets.

### Product Owner proxy

If the Product Owner has no authority over the backlog order, the decision loop remains slow.

### Weak Definition of Done

An item declared "done" but requiring a subsequent testing or integration phase creates false transparency.

---

# 4. Extreme Programming (XP)

## 4.1 Why XP remains important

Scrum mainly structures empiricism and work organization.

It says little about **how to write software**.

XP precisely provides the technical practices necessary to frequently change the system without degrading it.

## 4.2 The five values

XP is based on:

- communication;
- simplicity;
- feedback;
- courage;
- respect.

## 4.3 Key XP practices

### Test-Driven Development

Cycle:

```text
Red → Green → Refactor
```

### Pair Programming

Two people work together on the same problem with dynamic roles.

### Mob / Ensemble Programming

The entire team works on the same problem at a given time.

### Continuous Integration

Changes are frequently integrated into a shared branch and automatically validated.

### Refactoring

Improve the code design without modifying its observable behavior.

### Simple Design

Build the simplest solution satisfying current needs while keeping the code easily modifiable.

### Collective Code Ownership

The code belongs to the team, not to an individual.

### Coding Standards

A common style reduces friction.

### Sustainable Pace

Speed achieved through team exhaustion is not sustainable.

### Small Releases

Small increments reduce risk and accelerate feedback.

### Whole Team

The skills necessary to create value must be able to collaborate directly.

## 4.4 XP and architecture

XP does not mean absence of architecture.

It favors:

- reversible decisions;
- testing;
- continuous refactoring;
- simplicity;
- evolutionary architecture.

See [[Architecture des logiciels]].

---

# 5. Kanban

## 5.1 Kanban today

The **current Kanban Guide is from May 2025**.

It defines Kanban as a strategy for optimizing **value flow** in a process.

Kanban does not impose:

- sprints;
- specific roles;
- a particular type of ticket;
- a universal meeting frequency.

## 5.2 The Three Kanban Practices

The 2025 Kanban Guide identifies three practices:

1. **define and visualize the workflow**;
2. **actively manage items in the workflow**;
3. **improve the workflow**.

## 5.3 Definition of Workflow

The Kanban system must explicitly define its **Definition of Workflow (DoW)**.

At a minimum:

1. the value unit traversing the workflow;
2. the point where work is considered started;
3. the point where it is considered complete;
4. the states traversed;
5. how WIP is controlled;
6. explicit policies;
7. a **Service Level Expectation**.

## 5.4 Kanban Board

A board does not necessarily have to be limited to:

```text
Todo → Doing → Done
```

A more informative example:

```mermaid
flowchart LR
    A[Options] --> B[Ready]
    B --> C[Development]
    C --> D[Review]
    D --> E[Validation]
    E --> F[Done]
```

It can visualize:

- WIP limits;
- blocked items;
- service classes;
- SLE;
- item age.

## 5.5 WIP Limits

**Work In Progress** refers to work that has started but is not yet complete.

Limiting WIP reduces:

- multitasking;
- queues;
- cycle time;
- forgotten work.

Example:

```text
Development    WIP ≤ 3
Review         WIP ≤ 2
Validation     WIP ≤ 2
```

When a column reaches its limit, the team should not simply start a new item elsewhere.

Instead, they first seek to **complete** the work already in progress.

## 5.6 Pull System

Here is how work flows through a pull system.

```text
capacité disponible
        ↓
élément suivant tiré
```

and not:

```text
nouveau travail poussé en permanence
        ↓
files d'attente croissantes
```

## 5.7 The Four Minimum Flow Metrics

The Kanban Guide 2025 mandates at least:

### WIP

Number of items started but not yet completed.

### Throughput

Number of items completed per time unit.

```text
17 éléments / semaine
```

### Work Item Age

Current age of an item still in progress.

### Cycle Time

Duration between the start and end of an item.

## 5.8 Service Level Expectation

An SLE is a **probabilistic forecast**, for example:

```text
85 % des éléments terminés en 8 jours ou moins
```

It does not mean:

```text
chaque ticket sera fini en 8 jours
```

## 5.9 Cumulative Flow Diagram

The CFD helps observe:

- WIP;
- throughput;
- queues;
- system stability.

```text
Élargissement durable d'une bande
        ↓
Accumulation de travail dans cet état
        ↓
Probable goulot d'étranglement
```

## 5.10 Cycle Time Scatterplot

Each completed item is represented by its duration.

This allows using percentiles:

```text
50e percentile : 3 jours
85e percentile : 7 jours
95e percentile : 12 jours
```

## 5.11 Monte Carlo

From throughput history, it is possible to simulate:

```text
Quand finirons-nous 40 éléments ?
```

or:

```text
Combien d'éléments pouvons-nous terminer avant le 30 septembre ?
```

The response must be probabilistic:

```text
50 % de probabilité : 28 septembre
85 % de probabilité : 7 octobre
95 % de probabilité : 15 octobre
```

## 5.12 Scrum + Kanban

Kanban can complement Scrum:

- Sprint Goal preserved;
- Scrum events preserved;
- flow visualized;
- WIP limited;
- cycle time measured;
- SLE used to improve predictability.

---

# 6. Lean Software Development

## 6.1 Origins

Lean Software Development adapts ideas from the Toyota Production System to software.

Mary and Tom Poppendieck have largely popularized this adaptation.

## 6.2 Seven Classic Principles

1. eliminate waste;
2. amplify learning;
3. decide as late as reasonably possible;
4. deliver as fast as possible;
5. empower teams;
6. build quality and integrity in;
7. optimize the whole system.

## 6.3 Waste in Software

Examples:

- unused features;
- waiting;
- handoffs;
- partially completed tasks;
- multitasking;
- defects;
- repetitive manual processes;
- excessive documentation;
- long validation queues.

## 6.4 Value Stream Mapping

We map:

```text
Demande utilisateur
    ↓
Analyse
    ↓ attente
Développement
    ↓ attente
Review
    ↓ attente
Tests
    ↓ attente
Déploiement
```

Then compare:

```text
Touch time = temps réellement travaillé
Lead time  = durée totale
```

A workflow may have:

```text
Touch time : 8 heures
Lead time  : 21 jours
```

The main issue is then the waiting system, not the individual speed of developers.

## 6.5 Optimize the Whole System

Improving a single point locally can degrade the entire system.

Example:

```text
Développement deux fois plus rapide
        ↓
Review inchangée
        ↓
Queue de review multipliée
        ↓
Lead time global dégradé
```

---

# 7. DSDM, Crystal, FDD, and AUP

These approaches are now less common than Scrum/Kanban in many software teams, but they remain historically and pedagogically interesting.

## 7.1 DSDM

**Dynamic Systems Development Method** emerged from the British RAD movement of the 1990s.

It emphasizes particularly:

- business involvement;
- frequent delivery;
- collaboration;
- quality;
- iterative development;
- timeboxing;
- MoSCoW prioritization.

### MoSCoW

```text
Must have
Should have
Could have
Won't have this time
```

This prioritization is especially useful when:

```text
temps et coût ≈ fixes
scope = variable d'ajustement
```

## 7.2 Crystal

Crystal is a family of approaches created by Alistair Cockburn.

It emphasizes:

- people;
- communication;
- psychological safety;
- adaptation to context;
- delivery frequency;
- system criticality.

The level of formality can increase with:

- team size;
- consequences of failure;
- regulatory constraints.

## 7.3 Feature Driven Development

FDD structures work around small, value-oriented features.

Its classic process includes:

1. develop a global model;
2. build a feature list;
3. plan by feature;
4. design by feature;
5. build by feature.

## 7.4 Agile Unified Process

AUP simplifies the ideas of the Rational Unified Process while retaining phases and disciplines.

See the dedicated course: [[Agile Unified Process (AUP)]].

## 7.5 Why Learn Them?

They show that:

> [!important]
> There is no single agile recipe.

Context matters:

- team;
- criticality;
- domain;
- constraints;
- technical maturity;
- required delivery frequency.

---

# 8. Product discovery and dual-track

## 8.1 The Problem of the Feature Backlog

An team can be very effective at building unnecessary features.

Delivery responds to:

```text
Construisons-nous correctement la solution ?
```

Discovery responds to:

```text
Construisons-nous la bonne solution ?
```

## 8.2 Hypotheses

A feature should often begin with a hypothesis:

```text
Nous pensons que...
Pour...
Cela produira...
Nous saurons que c'est vrai si...
```

Example:

```text
Nous pensons qu'une recherche plein texte
réduira le temps de traitement des dossiers
pour les agents administratifs.

Nous considérerons l'hypothèse validée
si le temps médian passe de 4 min à moins de 2 min.
```

## 8.3 Dual-track

Two strongly connected streams can be organized:

```text
Discovery                    Delivery
─────────                    ────────
problème                     conception détaillée
recherche                    code
prototype        →           tests
expérience                   déploiement
validation                   exploitation
```

This does not necessarily involve two separate teams.

## 8.4 Discovery Techniques

- interviews;
- observation;
- analytics;
- prototype;
- fake door;
- concierge test;
- Wizard of Oz;
- usability testing;
- A/B testing when relevant;
- qualitative analysis of support tickets.

## 8.5 Risks to Mitigate

Risks can be distinguished as:

- **value risk**: do users want it?
- **usability risk**: will they be able to use it?
- **feasibility risk**: can we build it?
- **viability risk**: is it viable for the organization?

---

# 9. Backlog, user stories, and vertical slicing

## 9.1 A Backlog Is Not a Fixed Specification

The backlog is emergent.

Elements further out may remain coarser than those closer to implementation.

## 9.2 User Stories

Classic format:

```text
En tant que <persona>,
je veux <capacité>,
afin de <bénéfice>.
```

Example:

```text
En tant qu'administrateur,
je veux révoquer une session active,
afin de protéger un compte compromis.
```

The format is not mandatory.

A user story is primarily an **invitation to conversation**.

## 9.3 Acceptance Criteria

Example:

```text
Given un utilisateur possédant 3 sessions actives
When l'administrateur révoque la session mobile
Then cette session ne peut plus appeler l'API
And les deux autres sessions restent valides
```

## 9.4 Definition of Ready

A Definition of Ready can be a useful local convention.

However:

> [!warning]
> **It is not part of Scrum.**

It becomes harmful if used as a bureaucratic barrier delaying learning.

## 9.5 Vertical Slicing

To avoid:

```text
Story 1 : créer la base
Story 2 : créer l'API
Story 3 : créer l'interface
Story 4 : écrire les tests
```

Prefer:

```text
Story 1 : utilisateur peut créer un dossier simple
Story 2 : utilisateur peut ajouter une pièce jointe
Story 3 : utilisateur peut soumettre le dossier
```

Each slice spans the necessary layers.

## 9.6 Slicing Techniques

Slice by:

- scenario;
- business rule;
- data type;
- user role;
- happy path then errors;
- CRUD operation;
- complexity;
- performance;
- geographic zone;
- level of automation.

## 9.7 INVEST

A good reminder for a story:

```text
Independent
Negotiable
Valuable
Estimable
Small
Testable
```

This is not a universal law.

---

# 10. Estimation, commitment, and forecasting

## 10.1 Estimating Is Not Exact Prediction

An estimate expresses uncertainty.

```text
« 5 jours exactement »
```

is rarely realistic information for complex work.

Sometimes it's preferable to:

```text
50 % : ≤ 4 jours
85 % : ≤ 8 jours
95 % : ≤ 13 jours
```

## 10.2 Story Points

Story points can represent a relative estimate combining:

- effort;
- complexity;
- risk;
- uncertainty.

They possess **no universal unit**.

## 10.3 Velocity

```text
velocity = points terminés par sprint
```

It can help a team forecast its own work.

It should not be used to:

- compare teams;
- set performance targets;
- evaluate individuals;
- pay based on points.

Otherwise, the metric becomes immediately manipulable.

## 10.4 Planning Poker

Participants choose estimates independently, then discuss mainly the differences.

The true value is not the final number but the **conversation about assumptions**.

## 10.5 No Estimates

In certain contexts, good forecasting can be achieved through:

- sufficiently small items;
- throughput history;
- cycle time;
- Monte Carlo simulation.

This does not mean "no forecasting."

## 10.6 Probabilistic Forecasting

Example:

```text
Question : pouvons-nous livrer 25 éléments avant le 30 novembre ?

Simulation :
50 % → 17 novembre
85 % → 28 novembre
95 % → 7 décembre
```

A decision can then be made with explicit risk.

## 10.7 Commitment

One must distinguish between:

```text
forecast   ≠ commitment
estimate   ≠ deadline
scope      ≠ outcome
```

A team can commit to:

- quality;
- transparency;
- goals;
- investigation;
- risk management.

It does not always control exactly when all unknowns will disappear.

---

# 11. Measures: Value, Flow, and DORA

## 11.1 Three Levels of Measurement

A good strategy combines:

### Outcome

The result for the user or organization.

### Flow

The system's ability to transform ideas into value.

### Quality / reliability

The quality and stability of what is delivered.

## 11.2 Metrics to Avoid as Targets

- lines of code;
- number of commits;
- number of closed tickets;
- individual story points;
- 100% utilization rate;
- velocity compared across teams.

## 11.3 Goodhart's Law

> When a measure becomes a target, it often ceases to be a good measure.

Example:

```text
Objectif : augmenter le nombre de tickets fermés
        ↓
Découpage artificiel des tickets
        ↓
Score meilleur
        ↓
Aucune amélioration de valeur
```

## 11.4 Flow Metrics

- cycle time;
- lead time;
- WIP;
- throughput;
- work item age;
- blocked time;
- percentiles.

## 11.5 DORA in 2026

DORA now uses **five software delivery performance metrics**.

### Throughput

1. **Change lead time**: time between commit and production deployment;
2. **Deployment frequency**: frequency of deployments;
3. **Failed deployment recovery time**: time required to recover after a failed deployment.

### Instability

4. **Change fail rate**: proportion of deployments requiring immediate intervention;
5. **Deployment rework rate**: proportion of unplanned deployments caused by production incidents.

> [!note]
> The DORA model has evolved from the historical "Four Keys." In 2026, DORA explicitly documents a five-metric model.

## 11.6 Speed and Stability

An important insight from DORA research:

> [!important]
> **Speed of delivery and stability are not necessarily opposing trade-offs.**

Practices such as:

- small changes;
- CI;
- automation;
- testing;
- observability;
- rapid rollback;

can improve both.

## 11.7 Evidence-Based Management

The **Evidence-Based Management Guide 2024** defines four Key Value Areas:

- **Current Value**;
- **Unrealized Value**;
- **Time to Market**;
- **Ability to Innovate**.

The goal is to avoid steering solely by output.

## 11.8 Balanced Scorecard Example

```text
Valeur
- taux d'activation
- satisfaction
- conversion

Flux
- cycle time p50/p85
- throughput
- WIP

Delivery
- deployment frequency
- change lead time
- change fail rate

Qualité
- incidents
- bugs échappés
- disponibilité
- vulnérabilités critiques
```

---

# 12. Engineering Practices Promoting Agility

Without technical quality, agility often slows down.

## 12.1 Version Control

The Git repository is the foundation of collaboration.

See [[git]].

## 12.2 Short Branches

Long branches increase:

- divergence;
- conflicts;
- feedback delay;
- integration risk.

Modern approaches often favor:

- trunk-based development;
- short branches;
- frequent integration.

## 12.3 Feature Flags

They decouple:

```text
deploy ≠ release
```

Code can be deployed before being exposed to users.

## 12.4 TDD

TDD reduces the time between design, implementation, and technical feedback.

## 12.5 Continuous Refactoring

Accumulating refactorings in a "big refactoring later" creates risk.

A small, continuous improvement is generally more compatible with agility.

## 12.6 Code Review

Optimize for:

- small changes;
- quick review;
- automation of mechanical checks;
- human discussion on design, risk, and readability.

## 12.7 Evolving Architecture

Use:

- explicit decisions;
- ADRs;
- modularity;
- tests;
- observability;
- fitness functions.

See [[Architecture des logiciels]].

---

# 13. DevOps, CI/CD, and Continuous Delivery

## 13.1 Agile and DevOps

Agility reduces the product learning cycle.

DevOps notably reduces the time between:

```text
code terminé
    ↓
logiciel réellement exploité
```

## 13.2 Continuous Integration

A true CI involves:

- frequent integration;
- automated build;
- fast tests;
- quick feedback.

## 13.3 Continuous Delivery

The software is kept in a **deployable** state.

```text
commit
  ↓
build
  ↓
tests
  ↓
security checks
  ↓
artefact
  ↓
staging
  ↓
production possible à tout moment
```

## 13.4 Continuous Deployment

Every change satisfying the pipeline can be automatically deployed to production.

This is not suitable for all contexts.

## 13.5 Progressive Delivery

Techniques include:

- canary releases;
- blue/green;
- feature flags;
- progressive rollout;
- A/B testing.

## 13.6 Infrastructure as Code

The environment should be as much as possible:

- reproducible;
- versioned;
- testable;
- auditable.

See [[Docker]].

---

# 14. Quality, Testing, and Definition of Done

## 14.1 Integrated Quality

A final quality phase creates a queue.

Prefer:

```text
code → test → intégration → feedback
```

on each small increment.

## 14.2 Testing Pyramid

Classic model:

```text
        E2E
       /   \
  intégration
  /         \
     unitaires
```

The exact shape depends on the system.

## 14.3 Test Trophy

For some web applications, more integration tests may be relevant.

The principle remains:

> choose the level providing the best trust/cost ratio.

## 14.4 Shift Left / Shift Right

### Shift Left

Earlier feedback:

- lint;
- tests;
- SAST;
- dependencies;
- IaC scanning.

### Shift Right

Validation in production:

- observability;
- canary;
- synthetic monitoring;
- chaos experiments;
- user feedback.

## 14.5 Technical Debt

Technical debt is not simply "bad code."

It represents a compromise whose future cost must be understood.

You can track:

- friction;
- lead time;
- defects;
- modification costs;
- high-risk areas.

---

# 15. Team, Collaboration, and Facilitation

## 15.1 Cross-functional Team

A team must collectively possess the skills needed to turn an idea into value.

This reduces handoffs.

## 15.2 T-shaped Skills

A person can possess:

```text
profondeur forte dans un domaine
+
capacité à collaborer dans plusieurs domaines
```

## 15.3 Pairing and Mob Programming

These practices can improve:

- knowledge sharing;
- quality;
- bus factor;
- onboarding;
- collective design.

## 15.4 Psychological Safety

A team must be able to:

- report an issue;
- acknowledge an error;
- ask for help;
- challenge a decision;

without disproportionate fear of sanctions.

## 15.5 Working Agreements

Examples include:

```text
- review < 1 jour ouvré
- pas de réunion sans objectif
- décisions importantes consignées
- plages de concentration protégées
- urgence production explicitement prioritaire
```

## 15.6 Facilitation

Useful techniques:

- 1-2-4-All;
- dot voting;
- silent writing;
- Lean Coffee;
- round robin;
- Five Whys;
- cause-and-effect diagram;
- retrospective Start/Stop/Continue.

## 15.7 Experience-focused Retrospective

An improvement should be phrased as an experience:

```text
Hypothèse : limiter les PR à ~300 lignes réduira le délai de review.

Mesure : délai médian request → first review.

Durée : 3 semaines.

Décision : conserver / adapter / abandonner.
```

---

# 16. Leadership and Organization

## 16.1 From Control to Context

Traditional management may seek to optimize:

```text
utilisation individuelle
```

while an agile organization seeks rather:

```text
flux de valeur global
```

## 16.2 Servant Leadership

The term does not mean absence of leadership.

An agile leader must, among other things:

- clarify direction;
- remove systemic obstacles;
- develop skills;
- create a decision framework;
- protect quality;
- make constraints visible.

## 16.3 Aligned Autonomy

```text
faible alignement + forte autonomie = chaos
fort alignement + faible autonomie = bureaucratie
fort alignement + forte autonomie = autonomie efficace
```

## 16.4 Conway

Systems tend to reflect the communication structures of organizations.

Therefore, architecture and team structure must be studied together.

## 16.5 Organizational Queues

Examples:

- monthly architecture committee;
- overburdened central security team;
- mandatory DBA team;
- quarterly release train;
- late manual legal validation.

An agile transformation should reduce these delays, not just add stand-ups.

---

# 17. Scaling Agility

## 17.1 Before Scaling

First question:

> Why do we need so much coordination?

Sometimes the best solution is to reduce dependencies rather than create an additional coordination layer.

## 17.2 One Product, Multiple Teams

Key points:

- Common Product Goal;
- Consistent product backlog;
- Frequent integration;
- Shared Definition of Done;
- Architecture minimizing dependencies.

## 17.3 Nexus

Nexus extends Scrum for multiple teams working on a common product.

It places strong emphasis on integration.

## 17.4 LeSS

Large-Scale Scrum aims to preserve as much of Scrum's simplicity as possible while working with multiple teams.

## 17.5 Scrum@Scale

A coordination approach for multiple Scrum Teams.

## 17.6 SAFe

SAFe offers a much broader set of roles, levels, events, and practices.

It can address constraints of large organizations, but:

> [!warning]
> The more a scaling framework adds layers and dependencies, the greater the risk of recreating bureaucracy under agile terminology. 

## 17.7 Team Topologies as a Complement

Useful concepts:

- stream-aligned team;
- platform team;
- enabling team;
- complicated-subsystem team.

The goal is to reduce cognitive load and dependencies.

---

# 18. Agility, regulatory constraints, and hybrid approaches

## 18.1 Agile does not mean "no governance"

In a regulated context, it is often necessary to maintain:

- evidence;
- traceability;
- validation;
- documentation;
- separation of responsibilities;
- audits.

The question is:

> How to produce these elements continuously rather than at the end of the project?

## 18.2 Living documentation

Examples:

- docs-as-code;
- ADR;
- versioned models;
- compliance tests;
- automated SBOM;
- audit pipelines.

## 18.3 Hybrid models

A project may include:

```text
jalons contractuels
+
construction itérative
+
validation réglementaire
+
releases progressives
```

Hybrid is not automatically bad.

The problem arises when the organization claims to be agile while maintaining:

- locked scope;
- locked solution;
- no real feedback;
- final integration;
- team without autonomy.

---

# 19. Distributed and asynchronous work

## 19.1 The problem of constant meetings

A distributed team should not replace every in-person interaction with a video call.

## 19.2 Async-first

Prefer written communication for:

- information;
- decisions;
- status;
- reports;
- durable context.

Reserve synchronous communication for topics requiring high interaction.

## 19.3 Async daily?

In Scrum, the Daily Scrum is a 15-minute event for Developers.

An international team may adapt its workflow, but if it claims to follow Scrum, it must understand that a simple Slack update is not the Daily Scrum defined in the guide.

## 19.4 Tools

- issue tracker;
- Git repository;
- documentation;
- chat;
- video;
- collaborative whiteboard;
- shared observability.

The tool should not become the single source of truth for decisions that are not visible elsewhere.

# 20. Management and Collaboration Tools

## 20.1 Tracking Tools

Examples:

- Jira;
- Linear;
- GitHub Issues/Projects;
- GitLab;
- Azure DevOps;
- YouTrack;
- Trello;
- Plane.

Choose based on:

- workflow;
- integrations;
- reporting;
- cost;
- sovereignty;
- simplicity;
- API;
- automation.

## 20.2 The tool must reflect the workflow

Common mistake:

```text
configurer le processus pour correspondre à Jira
```

Better logic:

```text
comprendre le flux réel
        ↓
le simplifier
        ↓
configurer l'outil
```

## 20.3 Useful columns

Example:

```text
Options
Ready
Development
Review
Validation
Ready for production
Done
```

Each column must correspond to a real and observable state.

## 20.4 Automation

Examples:

- Open PR → linked ticket;
- Merge → move to "ready for deploy";
- Deployment → annotation;
- Incident → link to change;
- Flow metrics extracted automatically.

## 20.5 Collaboration tools

- Slack;
- Microsoft Teams;
- Mattermost;
- Matrix;
- Discord depending on context;
- Confluence;
- Notion;
- Obsidian/Git;
- Miro;
- Excalidraw.

---

# 21. Generative AI and agile teams

## 21.1 Generative AI changes the cost of certain activities

Development agents can accelerate:

- exploration;
- test writing;
- mechanical refactoring;
- documentation;
- investigation;
- prototype generation.

This does not eliminate:

- the need to understand the problem;
- validation;
- responsibility;
- review;
- security.

## 21.2 The bottleneck shifts

If code is generated faster:

```text
code ↑
        ↓
review devient goulot
        ↓
tests deviennent goulot
        ↓
validation produit devient goulot
```

Accelerating only generation can increase WIP and slow down the overall flow.

## 21.3 Smaller changes become even more important

An agent can generate thousands of lines in minutes.

Discipline must therefore increase:

- reduced scope;
- readable diff;
- tests;
- human review;
- coherent commits;
- easy rollback.

## 21.4 AI in discovery

Use cases:

- synthesis of interviews;
- grouping feedback;
- document research;
- hypothesis generation;
- prototypes.

Risks:

- hallucination;
- bias;
- loss of user context;
- data leakage;
- false product consensus.

## 21.5 AI in ceremonies

It can help with:

- synthesizing a retrospective;
- preparing a backlog;
- extracting decisions;
- producing metrics.

It should not replace human conversation when that conversation is precisely the goal of the event.

---

# 22. Anti-patterns and false agility

## 22.1 Cargo Cult Agile

Reproducing:

- stand-ups;
- sticky notes;
- Jira;
- story points;

without feedback loops or autonomy.

## 22.2 Water-Scrum-Fall

```text
Planification annuelle waterfall
        ↓
Développement Scrum
        ↓
Intégration/release waterfall
```

The local team becomes agile but the global lead time remains long.

## 22.3 Sprint as a permanent deadline

Each sprint becomes a crunch period.

Consequences:

- debt;
- quality decline;
- fatigue;
- manipulated estimates.

## 22.4 Velocity as a goal

Velocity increases simply because the team changes the point scale.

## 22.5 Product Owner without authority

They relay decisions from a committee but cannot prioritize.

## 22.6 Daily status meeting

Everyone speaks to the manager instead of collaborating with the team.

## 22.7 Infinite backlog

Thousands of unvalidated tickets create a stock of options where cognitive cost exceeds value.

## 22.8 100% utilization

Trying to keep everyone at 100% utilization maximizes queues.

A flow system needs capacity to:

- absorb variations;
- help;
- resolve incidents;
- improve the system.

## 22.9 Meetings without inspection/adaptation

A ceremony without decisions or learning becomes a hollow ritual.

## 22.10 "Agile = faster"

Agility primarily seeks:

- to learn faster;
- to reduce risks faster;
- to deliver value earlier;
- to change direction at lower cost.

---

# 23. Choosing and adapting an approach

## 23.1 Help table

| Context | Often Useful Approach |
|---|---|
| Complex product with stable cadence | Scrum |
| Continuous flow/support/ops | Kanban |
| Strong need for technical excellence | XP |
| Existing workflow to improve without drastic reorganization | Kanban |
| Strong product discovery | discovery + delivery |
| Highly regulated organization | agile + automated controls + adapted governance |
| Multiple teams on a product | Scrum + Nexus/LeSS or other coordination mechanism |

## 23.2 Questions Before Choosing

1. What value are we seeking?
2. Where is the uncertainty?
3. What is our lead time?
4. Where are the queues?
5. How frequently can we integrate?
6. How frequently can we deliver?
7. How frequently do we receive user feedback?
8. What is our current quality?
9. What organizational dependencies exist?
10. What regulatory constraints are present?

## 23.3 Start Small

Example transformation:

```text
1. visualiser le flux actuel
2. mesurer cycle time et WIP
3. identifier le plus gros blocage
4. mener une expérience
5. mesurer
6. conserver ou abandonner
7. recommencer
```

---

# 24. Full Case Study

## 24.1 Context

A university wants to modernize its student portal.

Problems:

- Releases every 6 months;
- Integration bugs;
- Requirements raised by multiple departments;
- Team of 8 people;
- Manual testing;
- Backlog of 1,400 tickets;
- Average time from idea to production: 110 days.

## 24.2 Product Goal

```text
Réduire de moitié le temps nécessaire à un étudiant
pour effectuer ses principales démarches administratives.
```

## 24.3 Initial Measures

```text
Lead time médian : 110 jours
Cycle time médian : 24 jours
WIP : 37 éléments
Déploiement : tous les 6 mois
Change fail rate : 28 %
```

## 24.4 First Step: Visualization

Workflow:

```text
Demandé
↓
Analyse
↓
Ready
↓
Dev
↓
Review
↓
Recette
↓
Attente release
↓
Production
```

The CFD shows massive accumulation in:

```text
Attente release
```

## 24.5 First Experiment

Goal: Move to weekly deployments.

Actions:

- CI pipeline;
- Critical automated tests;
- Feature flags;
- Small batches;
- Quick code reviews.

## 24.6 Second Experiment

Limit:

```text
Dev WIP ≤ 3
Review WIP ≤ 2
```

The team focuses on finishing before starting.

## 24.7 Discovery

User interviews: Assumed need #1 was incorrect.

Research and downloading certificates create more friction than the initially planned feature.

The backlog is reordered.

## 24.8 Six Months Later

Example result:

```text
Lead time médian : 18 jours
Cycle time médian : 5 jours
WIP : 9 éléments
Déploiement : 2 à 5 fois/semaine
Change fail rate : 9 %
```

The key point:

> Gains don't come from adding more ceremonies, but from reducing batch sizes, improving the technical system, and shortening user feedback loops.

---

# 25. Practical Exercises

## Lab 1 — Identify Cargo Cult Behavior

From a fictional team that does:

- Sprint Planning;
- Daily;
- Review;
- Retro;

but delivers every 4 months, identify what's actually missing to be agile.

## Lab 2 — Build a Product Goal

Transform:

```text
« refaire le portail client »
```

into an observable and measurable product goal.

## Lab 3 — Write a Sprint Goal

From 15 backlog items, create a coherent Sprint Goal and select only the items that contribute to it.

## Lab 4 — Build a Definition of Done

Create a Definition of Done for a web API including:

- tests;
- security;
- observability;
- documentation;
- deployment.

## Lab 5 — Vertical Slicing

Split the feature:

```text
« gestion complète des utilisateurs »
```

into 8 to 12 independently useful vertical increments.

## Lab 6 — Kanban and WIP

Create a workflow containing:

```text
Ready → Dev → Review → Validation → Done
```

Define:

- started;
- finished;
- WIP limits;
- policies;
- SLE.

## Lab 7 — Cycle Time Analysis

Data:

```text
2, 3, 3, 4, 4, 5, 5, 6, 7, 9, 12, 18 jours
```

Calculate:

- median;
- approximate 85th percentile;
- outliers;
- reasonable SLE.

## Lab 8 — Value Stream Mapping

For a change having:

```text
analyse       3 h
attente       5 j
code          7 h
attente       2 j
review        1 h
attente       4 j
test          2 h
attente       7 j
release       1 h
```

calculate:

- touch time;
- lead time;
- main source of delay.

## Lab 9 — DORA

Build a minimal dashboard for an API and explain why the five DORA metrics shouldn't be used to individually rate developers.

## Lab 10 — Experimental Retrospective

Transform:

```text
« les reviews sont trop lentes »
```

into hypothesis, experiment, metric, and decision criterion.

## Lab 11 — AI and Flow

A team goes from 10 to 30 PRs per day thanks to AI agents, but the review capacity remains at 12 PRs/day.

Explain:

- the effect on WIP;
- the cycle time;
- the quality;
- corrective measures.

## Lab 12 — Choosing a Model

Choose between Scrum, Kanban, or a combination for:

1. a SaaS product team;
2. an SRE team;
3. a regulated maintenance team;
4. an R&D lab.

Justify the choices.

---

# 26. Final Project

## Objective

Build an agile operating system for a team of 7 to 10 people developing a digital product.

## Deliverables

### Vision and Goal

- user problem;
- Product Goal;
- outcome metrics.

### Workflow

- Definition of Workflow;
- board;
- WIP;
- SLE;
- explicit policies.

### Delivery

- Git strategy;
- CI;
- tests;
- release;
- Definition of Done.

### Discovery

- hypotheses;
- validation methods;
- user loop.

### Metrics

At minimum:

- cycle time;
- throughput;
- WIP;
- Work Item Age;
- two outcome metrics;
- five DORA metrics when relevant.

### Continuous Improvement

Define three improvement experiments with:

```text
hypothèse
mesure initiale
changement
fenêtre d'observation
critère de décision
```

---

# 27. Checklists

## 27.1 Scrum Checklist

- [ ] A Product Goal exists.
- [ ] The Scrum Team functions as a single team.
- [ ] Product Owner, Scrum Master, and Developers are understood as accountabilities.
- [ ] Sprint ≤ one month.
- [ ] Each Sprint has a Sprint Goal.
- [ ] The Daily Scrum serves adaptation toward the Sprint Goal.
- [ ] The Review is a working session with stakeholders.
- [ ] The Retrospective produces real improvements.
- [ ] The Definition of Done ensures a potentially shippable Increment.
- [ ] User stories are not treated as mandatory.
- [ ] Velocity is not used to compare teams.

## 27.2 Kanban Checklist

- [ ] Work unit defined.
- [ ] Started defined.
- [ ] Finished defined.
- [ ] Explicit workflow states.
- [ ] WIP controlled.
- [ ] Explicit policies.
- [ ] SLE defined.
- [ ] WIP measured.
- [ ] Throughput measured.
- [ ] Work Item Age measured.
- [ ] Cycle Time measured.
- [ ] Blockers made visible.
- [ ] Workflow improved regularly.

## 27.3 Engineering Checklist

- [ ] Small changes.
- [ ] Frequent integration.
- [ ] Fast CI pipeline.
- [ ] Appropriate automated tests.
- [ ] Quick review.
- [ ] Continuous refactoring.
- [ ] Observability.
- [ ] Reproducible deployment.
- [ ] Fast rollback or mitigation.
- [ ] Technical debt made visible by its impact.

## 27.4 Leadership Checklist

- [ ] Clear goals.
- [ ] Real autonomy.
- [ ] Organizational dependencies visible.
- [ ] Psychological safety.
- [ ] Evidence-based improvement.
- [ ] Metrics not used as individual monitoring tools.
- [ ] Capacity reserved for incidents and improvements.

---

# 28. Glossary

**Agile**
Adaptive approach based on rapid feedback loops, collaboration, and incremental delivery.

**Backlog**
Ordered and evolving set of work options.

**Cycle Time**
Duration between the start and end of an item.

**Definition of Done**
Quality state required for an Increment to be considered complete in Scrum.

**Definition of Workflow**
Explicit definition of how a Kanban system operates.

**Deployment frequency**
Frequency at which changes are deployed.

**Empiricism**
Decision-making based on observed and learned data.

**Increment**
Concrete and usable step toward the Product Goal.

**Lead Time**
Duration between a request or defined starting point and delivery.

**Outcome**
Observable change produced for a user or organization.

**Output**
Artifact or feature produced.

**Product Goal**
Long-term common goal of the Scrum Team.

**SLE**
Service Level Expectation: probabilistic forecast of lead time in Kanban.

**Sprint Goal**
Unique goal of the Sprint.

**Throughput**  
Number of items completed per unit of time.

**Velocity**  
Amount of points completed per Sprint, a team-specific metric using story points.

**WIP**  
Work started but not yet completed.

**Work Item Age**  
Current age of an item still in progress.

---

# 29. References

## Foundations

- Agile Manifesto: https://agilemanifesto.org/
- Principles: https://agilemanifesto.org/principles

## Scrum

- Scrum Guide — current official version, November 2020: https://scrumguides.org/
- Revision history: https://scrumguides.org/revisions.html

## Kanban

- The Kanban Guide — May 2025: https://kanbanguides.org/the-kanban-guide/
- Open Guide to Kanban: https://kanbanguides.org/open-guide-to-kanban/

## Evidence-Based Management

- EBM Guide 2024: https://www.scrum.org/resources/evidence-based-management-guide

## DORA

- DORA software delivery performance metrics: https://dora.dev/guides/dora-metrics/
- DORA Quick Check updates 2026: https://dora.dev/insights/quickcheck-updates/

## Extreme Programming

- Kent Beck, *Extreme Programming Explained*.
- Martin Fowler: https://martinfowler.com/

## Lean

- Mary Poppendieck, Tom Poppendieck, *Lean Software Development*.

---

# Conclusion

Agile methods do not provide a magic formula for "working faster."

They primarily offer a set of mechanisms to **manage uncertainty**:

```text
petits lots
+ feedback rapide
+ qualité technique
+ collaboration
+ transparence
+ mesure
+ adaptation
```

An organization is truly agile when it can:

1. quickly turn a hypothesis into an experiment;
2. safely deliver a small change;
3. observe its effect;
4. learn;
5. change direction without prohibitive cost.

Therefore, the best question is not:

> "Are we Scrum?"

but rather:

> **"At what speed can we learn something reliable and turn that learning into value without sacrificing quality?"**
