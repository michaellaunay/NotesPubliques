---
schema_version: 1
uid: 01M02EX5ARCY5DEXEN96ZC7DMY
titre: Agile Unified Process (AUP)
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- methodes-agiles
- aup
resume: 'Comprehensive course on the Agile Unified Process (AUP): origins, phases, disciplines, risk-driven iterative development, lightweight artifacts, architecture, testing, deployment, modern adaptation with DevOps, and comparison with Scrum, Kanban, XP, RUP, and Disciplined Agile.'
niveau: intermediaire
prerequis:
- '[[Les méthodes agiles]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2025-09-09
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5ARM3BM4ZVR8931EM42
empreinte_source: 2d09012b28d7359b363341f74f04cd64
---

# Agile Unified Process (AUP)

> [!abstract] Course Objective
> Understand the **Agile Unified Process (AUP)** as a lightweight adaptation of the Unified Process, know how to use its **four phases**, **seven disciplines**, its **iterative and incremental** approach, and risk-driven management, then be able to transpose its ideas into a modern software project using Git, CI/CD, observability, and contemporary agile practices.

> [!important] Positioning in 2026
> AUP is primarily a **historical and pedagogical framework**. It is no longer actively developed as an independent methodology. Scott Ambler later co-created **Disciplined Agile (DA)** with Mark Lines in 2012. AUP remains interesting for understanding how to combine an explicit lifecycle structure with agile practices and risk-driven architecture.

## Table of Contents

1. Origins and Positioning
2. Unified Process Family
3. Core Ideas of AUP
4. Lifecycle: The Four Phases
5. Major Milestones
6. The Seven Disciplines
7. Iterations and Increments
8. Risk-Driven Management
9. Requirements and Business Value
10. Agile Modeling
11. Architecture and Elaboration
12. Implementation
13. Testing and Quality
14. Deployment
15. Configuration Management
16. Project Management
17. Environment and Tooling
18. Artifacts: Just Enough Documentation
19. Roles and Responsibilities
20. Planning an AUP Project
21. AUP and Modern DevOps
22. Metrics and Management
23. Distributed and Asynchronous Work
24. Generative AI and Agents
25. Comparison with RUP, Scrum, Kanban, XP, OpenUP, and DA
26. When to Use AUP?
27. Anti-patterns and Common Mistakes
28. Full Case Study
29. Practical Exercises
30. Final Project
31. Checklists
32. Glossary
33. References

---

# 1. Origins and Positioning

## 1.1. From Unified Process to AUP

The **Agile Unified Process** is a simplified adaptation of the **Rational Unified Process (RUP)** proposed by **Scott W. Ambler** in the mid-2000s.

The goal was not to discard the Unified Process, but to retain its most useful ideas:

- **Iterative** development;
- **Incremental** development;
- Explicit consideration of **risks**;
- Importance of **architecture**;
- Four major phases;
- Technical disciplines carried out in parallel;

...while removing much of the methodological and documentation burden associated with certain RUP implementations.

## 1.2. Influence of the Agile Manifesto

AUP applies the values of [[Les méthodes agiles|Agile Manifesto]]:

| Agile Value | Consequence in AUP |
|---|---|
| Individuals and Interactions | Lightweight process, direct collaboration |
| Working Software | Executable increment at each iteration |
| Customer Collaboration | Active participation of stakeholders |
| Responding to Change | Revised planning throughout iterations |

AUP therefore does not mean:

> "RUP with fewer documents."

Rather, it means:

> retaining the useful structure of the Unified Process while applying an agile, pragmatic, delivery-oriented philosophy.

## 1.3. AUP Today

AUP is no longer an actively evolving framework.

Starting in 2012, Scott Ambler and Mark Lines developed **Disciplined Agile Delivery**, which later became part of the **Disciplined Agile** toolkit.

In 2026, PMI presents Disciplined Agile as an approach that allows selecting a **Way of Working** suited to the context.

It is therefore useful to view:

```text
Unified Process
     |
     +--> Rational Unified Process (RUP)
     |
     +--> Agile Unified Process (AUP)
     |       |
     |       +--> influence historique
     |               |
     |               v
     |        Disciplined Agile
     |
     +--> OpenUP
```

AUP remains particularly interesting:

- in education;
- in projects where phase-based governance remains useful;
- in technically risky architectural projects;
- as a bridge between predictive and agile methods.

---

# 2. Unified Process Family

## 2.1. The Unified Process

The **Unified Process (UP)** is a family of software development processes based on three strong ideas:

1. **iterative and incremental**;
2. **risk-driven**;
3. **architecture-centric**.

Historically, it is also strongly associated with **use cases** and object-oriented modeling.

## 2.2. RUP

The **Rational Unified Process** is a detailed and industrialized implementation of these ideas.

It offers:

- numerous roles;
- numerous activities;
- numerous artifacts;
- high degree of possible customization;
- associated tools and guides.

The issue is not that RUP necessarily requires many documents: RUP is configurable. In practice, however, some organizations have applied it in a very heavy-handed way.

## 2.3. AUP

AUP significantly simplifies this model.

It retains:

- 4 phases;
- 7 disciplines;
- iterations;
- risk management;
- architecture;
- continuous quality.

It encourages:

- **just enough** models;
- short documentation;
- automated testing;
- refactoring;
- frequent delivery;
- active involvement of stakeholders.

---

# 3. Core Principles of AUP

## 3.1. "Serial in the large, iterative in the small"

A frequently associated phrase with AUP is:

> **serial in the large, iterative in the small**.

At a large scale, the project progresses through the four phases:

```text
Inception -> Élaboration -> Construction -> Transition
```

But **each phase can contain multiple iterations**.

Therefore, AUP should not be represented as a waterfall cycle.

```mermaid
flowchart LR
    I[Inception] --> E[Élaboration]
    E --> C[Construction]
    C --> T[Transition]

    I --- I1[Itérations]
    E --- E1[Itérations]
    C --- C1[Itérations]
    T --- T1[Itérations]
```

## 3.2. Incremental

An iteration must produce an observable result:

- executable software;
- prototype;
- architecture improvement;
- complete business scenario;
- deployable version.

The project does not merely produce documents until the construction phase.

## 3.3. Risk-driven

A feature is not prioritized solely because it delivers significant value.

Work may be prioritized because it reduces a major risk:

- performance;
- security;
- unknown technology;
- external integration;
- data migration;
- distributed architecture.

This can be summarized as:

```text
Priorité ≈ valeur + risque + dépendances + apprentissage
```

## 3.4. Architecture Early Enough

AUP does not recommend a **Big Design Up Front**.

Instead, it recommends not waiting until the end of the project to discover that the architecture does not hold.

Therefore, the architecture development serves to establish an architecture that is **sufficiently credible to reduce structural risks**.

## 3.5. Just Enough Documentation

Documentation must exist when it:

- facilitates a decision;
- reduces a risk;
- transmits knowledge;
- helps the team operate the system;
- is required by regulation;
- avoids costly ambiguity.

It should not become an end in itself.

---

# 4. Life Cycle: The Four Phases

The four phases of AUP are inherited from the Unified Process:

1. **Inception**;
2. **Elaboration**;
3. **Construction**;
4. **Transition**.

A phase does not correspond to a discipline.

For example, one does not do:

```text
Inception = exigences
Élaboration = conception
Construction = code
Transition = tests
```

This would recreate a waterfall cycle.

All disciplines can be active in all phases, with varying intensities.

```mermaid
xychart-beta
    title "Intensité indicative des activités"
    x-axis [Inception, Élaboration, Construction, Transition]
    y-axis "Intensité" 0 --> 10
    line [8,6,3,2]
    line [3,9,6,3]
    line [2,5,10,5]
    line [2,4,8,10]
```

> [!note]
> The diagram is pedagogical: it illustrates trends, not percentages mandated by AUP.

---

# 5. Major Milestones

The phases of the Unified Process are traditionally associated with four milestones.

| Phase | Milestone | Primary Question |
|---|---|---|
| Inception | Lifecycle Objectives (LCO) | Do we know why and what to build? |
| Elaboration | Lifecycle Architecture (LCA) | Are the main architecture and risks under control? |
| Construction | Initial Operational Capability (IOC) | Is the product complete enough to be seriously tested/operated? |
| Transition | Product Release (PR) | Is the product ready for its users? |

## 5.1. Lifecycle Objectives

At the end of inception, one should reasonably know:

- the problem to solve;
- stakeholders;
- scope;
- main scenarios;
- major risks;
- rough estimate;
- success criteria.

The milestone is also a **Go / No Go**.

## 5.2. Lifecycle Architecture

At the end of the elaboration phase:

- the main architectural risks have been addressed;
- the key design decisions have been prototyped;
- the most risky scenarios traverse the architecture;
- construction can be initiated with reasonable confidence.

## 5.3. Initial Operational Capability

At the end of the construction phase:

- the system is functional;
- most important requirements are met;
- the software can be deployed in a realistic environment;
- major blocking defects are under control.

## 5.4. Product Release

At the end of the transition phase:

- deployment completed;
- migration performed;
- operations documentation available;
- users supported;
- launch incidents resolved;
- handover to operations completed.

---

# 6. The Seven Disciplines

AUP retains seven disciplines:

1. **Model**;
2. **Implementation**;
3. **Test**;
4. **Deployment**;
5. **Configuration Management**;
6. **Project Management**;
7. **Environment**.

```mermaid
flowchart TB
    A[AUP]
    A --> M[Model]
    A --> I[Implementation]
    A --> T[Test]
    A --> D[Deployment]
    A --> C[Configuration Management]
    A --> P[Project Management]
    A --> E[Environment]
```

## 6.1. Model

Objective: to understand:

- the organization;
- the business domain;
- the problem;
- the needs;
- the solution options.

This may include:

- user stories;
- use cases;
- event storming;
- UML diagrams;
- domain models;
- prototypes;
- ADRs.

## 6.2. Implementation

Objective: to transform ideas into executable software.

Modern practices:

- incremental development;
- code review;
- pair/mob programming;
- TDD where relevant;
- refactoring;
- trunk-based development;
- feature flags.

## 6.3. Test

Tests are not a late phase.

They cover:

- unit tests;
- integration;
- contracts;
- end-to-end;
- security;
- performance;
- acceptance.

## 6.4. Deployment

Deployment includes:

- packaging;
- automation;
- infrastructure;
- data migration;
- release;
- rollback;
- observability;
- operations.

## 6.5. Configuration Management

It covers:

- Git versioning;
- branch management;
- dependencies;
- configuration;
- binary artifacts;
- release tags;
- traceability;
- infrastructure as code.

## 6.6. Project Management

The role is not to produce a fixed plan.

It is about:

- managing risks;
- organizing iterations;
- tracking value;
- managing dependencies;
- facilitating decisions;
- maintaining a realistic vision.

## 6.7. Environment

This discipline provides the environment enabling others to function:

- CI/CD;
- conventions;
- templates;
- development environments;
- observability;
- testing tools;
- documentation;
- security policies.

---

# 7. Iterations and Increments

## 7.1. An iteration is not a mini V-cycle

Misinterpretation:

```text
Jour 1-2 : analyse
Jour 3-4 : design
Jour 5-8 : code
Jour 9-10 : tests
```

Better approach:

```text
modéliser -> coder -> tester -> apprendre
      ^                       |
      +-----------------------+
```

multiple times during the iteration.

## 7.2. Duration

AUP does not require a universal duration.

A team may choose:

- 1 week;
- 2 weeks;
- 3 weeks;
- 4 weeks.

Longer iterations increase the cost of feedback.

## 7.3. Completion Criteria

At the end of an iteration, one should be able to answer:

- what have we learned?
- what value is available?
- which risk has decreased?
- does the software work?
- what is the next important hypothesis?

## 7.4. Modern Definition of Done

AUP does not prescribe Scrum's Definition of Done, but a modern team may adopt one.

Example:

- code reviewed;
- automated tests passing;
- basic security verified;
- migrations tested;
- useful documentation updated;
- observable in production;
- automatically deployable.

---

# 8. Risk-Driven Management

## 8.1. Why risks are central

In a software project, the unknown often costs more than the amount of code.

Examples:

- "Will this API support our load?";
- "Can we migrate 2 TB of data without interruption?";
- "Does the vendor allow this flow?";
- "Does this architecture meet the SLA?".

AUP encourages addressing these questions early.

## 8.2. Lightweight risk register

| Risk | Probability | Impact | Action | Deadline |
|---|---:|---:|---|---|
| Limited third-party API | high | high | load prototype | Elaboration |
| Complex migration | medium | high | dry-run + rollback | Elaboration |
| Uncertain UX | medium | medium | user testing | Inception |

## 8.3. Spike

A **spike** is a limited experiment aimed at reducing uncertainty.

It must answer a specific question.

Bad:

> Study Kubernetes.

Good:

> Verify whether a blue/green deployment of our API can be achieved without interruption using our current database.

---

# 9. Business requirements and value

## 9.1. Use cases and user stories

AUP comes from a historical family centered on **use cases**.

A modern team can however combine:

- product vision;
- user stories;
- use cases for complex scenarios;
- acceptance criteria;
- business examples.

## 9.2. Use case

Example:

```text
Cas : Emprunter un livre numérique
Acteur principal : Lecteur
Précondition : compte actif
Scénario nominal :
  1. Le lecteur choisit un ouvrage.
  2. Le système vérifie ses droits.
  3. Le système crée l'emprunt.
  4. Le lecteur reçoit l'accès.
Exceptions :
  - quota atteint ;
  - licence indisponible ;
  - compte suspendu.
```

The use case is useful when exploring variants and interactions.

## 9.3. Prioritization

We can combine:

- business value;
- risk;
- urgency;
- dependency;
- cost;
- learning.

AUP does not prescribe WSJF, MoSCoW, or RICE, but nothing prevents using them.

---

# 10. Agile modeling

## 10.1. Agile Modeling

Scott Ambler is also associated with **Agile Modeling**.

The principle:

> Model just enough to understand and decide, then quickly return to executable software.

## 10.2. Model storming

A short modeling session can last 10 to 30 minutes.

Example:

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant API
    participant Auth
    participant DB

    U->>API: POST /loans
    API->>Auth: vérifier identité
    Auth-->>API: identité
    API->>DB: créer emprunt
    DB-->>API: emprunt
    API-->>U: 201 Created
```

The diagram serves an immediate decision.

It is not meant to become an exhaustive representation of the entire system.

## 10.3. Disposable vs. durable model

**Disposable**: whiteboard used to clarify a discussion.

**Durable**: C4, ADR, or architecture diagram that the team will still need in six months.

Not all models need to be versioned.

---

# 11. Architecture and elaboration

## 11.1. Purpose of elaboration

Elaboration must tackle major architectural risks.

Example: an application must handle 20,000 simultaneous connections.

Elaboration is not simply about producing:

- a class diagram;
- an 80-page document.

It is about **demonstrating** that the chosen architecture is credible.

## 11.2. Executable architecture

A good proof is often a **walking skeleton**:

```text
UI -> API -> service -> base -> observabilité -> déploiement
```

even if the business logic remains minimal.

## 11.3. ADR

Example:

```markdown
# ADR-004 - PostgreSQL comme base transactionnelle

## Contexte
Nous avons besoin de transactions fortes et de requêtes analytiques modérées.

## Décision
Utiliser PostgreSQL.

## Conséquences
+ transactions ACID
+ expertise interne
- exploitation plus complexe que SQLite
```

The ADR is often more useful than a long, fixed architecture document.

---

# 12. Implementation

## 12.1. Short cycle

A modern cycle can be:

```text
petit changement
    |
    v
tests locaux
    |
    v
commit
    |
    v
CI
    |
    v
review
    |
    v
merge
```

## 12.2. Refactoring

AUP values refactoring as a means to maintain evolvability.

We avoid two extremes:

- perfect architecture before coding;
- architecture left to degrade indefinitely.

## 12.3. Trunk-based development

For a modern team, short branches facilitate:

- continuous integration;
- reduced conflicts;
- rapid feedback.

Incomplete changes can be protected by feature flags.

---

# 13. Tests and quality

## 13.1. Continuous quality

Quality is not a final project activity.

A typical strategy:

```text
              E2E
            /     \
       intégration
      /             \
   unitaires / composants
```

The exact number of tests per level depends on the system.

## 13.2. Risk-based testing

During elaboration, tests should target risks:

- load;
- latency;
- security;
- resilience;
- compatibility;
- recovery.

## 13.3. Quality gates

Example CI:

```yaml
stages:
  - test
  - security
  - build

unit-tests:
  stage: test
  script:
    - pytest

lint:
  stage: test
  script:
    - ruff check .

security:
  stage: security
  script:
    - pip-audit
```

The pipeline is not "AUP" in itself: it is a modern translation of its continuous quality goals.

---

# 14. Deployment

## 14.1. Deploy Early

A common mistake is to keep the actual deployment for the transition.

Modern AUP should instead test the deployment mechanism very early.

The **Transition** emphasizes adoption and final production; it does not prohibit earlier deployments.

## 14.2. Progressive Delivery

Useful practices:

- feature flags;
- canary;
- blue/green;
- progressive rollout;
- automated rollback.

## 14.3. Data Migration

Migration is often one of the highest risks.

Testing should include:

1. backup;
2. migration;
3. validation;
4. rollback;
5. required time.

---

# 15. Configuration Management

## 15.1. Git

See [[git]].

All artifacts that benefit from a history should ideally be versioned:

- code;
- tests;
- configuration;
- infrastructure;
- documentation;
- ADR;
- migrations.

## 15.2. Binary Artifacts

Large models, datasets, or binaries may require:

- OCI registry;
- object storage;
- Git LFS;
- Git Xet;
- package repository.

## 15.3. Environment-Based Configuration

Avoid:

```text
config-prod-final-v2-really-final.ini
```

Prefer:

- declarative configuration;
- separate secrets;
- Infrastructure as Code;
- controlled promotion between environments.

---

# 16. Project Management

## 16.1. Plan Without Artificially Predicting

An AUP plan is not an obligation to precisely know the next six months.

We can distinguish:

```text
vision long terme       -> grossière
phase courante          -> détaillée
itération suivante      -> très détaillée
```

This is a form of **rolling-wave planning**.

## 16.2. Goal-Driven Steering

A phase must have a clear objective.

Example of elaboration:

> Prove that the architecture supports 5,000 requests/s, validate OIDC authentication, and test historical data migration.

This is more useful than:

> Complete tickets 381 to 426.

## 16.3. Risk Management

Regular review:

- new risks;
- reduced risks;
- invalidated assumptions;
- decisions to make.

---

# 17. Environment and Tooling

A 2026 team can consider the environment as an **internal product**.

It may include:

```text
bootstrap du projet
      |
      +--> devcontainer / Nix / Docker
      +--> linters
      +--> tests
      +--> CI
      +--> observabilité
      +--> secrets
      +--> documentation
```

## 17.1. Objective

Reduce the time between:

> "I join the project"

and:

> "I can produce a tested and deployable change."

## 17.2. Platform Engineering

At large scale, the Environment discipline converges with **platform engineering**:

- golden paths;
- templates;
- self-service;
- policies;
- integrated observability.

---

# 18. Artifacts: Just Enough Documentation

AUP does not eliminate documentation.

It reduces artifacts that do not create value.

## 18.1. Possible Artifacts

| Need | Lightweight Artifact |
|---|---|
| vision | 1-page product vision |
| scope | backlog / capability map |
| architecture | C4 + ADR |
| scenarios | use cases / examples |
| risks | risk register |
| decisions | ADR |
| operations | runbook |
| API | OpenAPI |
| data | migrations + schema |

## 18.2. Living Documentation

Prefer when possible:

- versioned documentation with code;
- generateable schemas;
- executable tests;
- OpenAPI;
- ADR;
- tested runbooks.

---

# 19. Roles and Responsibilities

AUP is not as prescriptive as Scrum regarding accountabilities.

An team must still cover multiple responsibilities:

- product prioritization;
- architecture;
- development;
- quality;
- operations;
- security;
- coordination;
- facilitation.

One person can cover multiple responsibilities.

The mistake would be to recreate a chain:

```text
analyste -> architecte -> développeur -> testeur -> ops
```

with handoffs at each step.

An agile team instead aims to be **cross-functional**.

---

# 20. AUP Project Planning

## 20.1. Example

Project: digital library platform.

### Inception — 2 weeks

Objectives:

- vision;
- stakeholders;
- borrowing scenario;
- legal constraints;
- risks;
- initial estimate.

### Elaboration — 4 weeks

Two 2-week iterations:

**E1**:

- authentication;
- data model;
- walking skeleton;
- initial CI.

**E2**:

- load testing;
- rights management prototype;
- deployment strategy;
- pilot migration.

### Construction — 8 weeks

Four iterations:

- catalog;
- loans;
- search;
- moderation;
- administration;
- monitoring.

### Transition — 2 weeks

- actual migration;
- canary;
- operations documentation;
- training;
- enhanced support.

## 20.2. Phases are not fixed contracts

An insight discovered during construction may require:

- a new experiment;
- an architectural decision;
- a temporary return to typical elaboration activities.

---

# 21. AUP and Modern DevOps

AUP precedes the rise of DevOps.

A modern adaptation should reduce the boundary between:

```text
développement | déploiement | exploitation
```

## 21.1. Continuous Integration

Each change should ideally:

- compile;
- be tested;
- be analyzed;
- produce a traceable artifact.

## 21.2. Continuous Delivery

The system must remain deployable.

This does not necessarily mean:

> deploying every commit to production.

## 21.3. Observability

Add from the start:

- structured logs;
- metrics;
- traces;
- health checks.

An architecture difficult to observe is a risky architecture.

## 21.4. Infrastructure as Code

The production environment must be reproducible.

Examples:

- Terraform;
- OpenTofu;
- Ansible;
- Helm;
- Kubernetes manifests.

---

# 22. Metrics and Steering

Avoid:

- lines of code count;
- number of closed tickets;
- developer utilization at 100%.

## 22.1. Flow metrics

See [[Les méthodes agiles]].

Useful measures:

- cycle time;
- throughput;
- work item age;
- WIP.

## 22.2. Delivery metrics

Depending on context:

- deployment frequency;
- change lead time;
- failure rate;
- recovery;
- rework.

## 22.3. Outcome metrics

The most important question remains:

> does the product deliver the expected value?

---

# 23. Distributed and Asynchronous Work

AUP can work with a distributed team if coordination artifacts are lightweight and accessible.

Useful practices:

- decisions in ADRs;
- visible backlog;
- versioned diagrams;
- short PRs;
- asynchronous documentation;
- recorded demonstrations;
- meetings only when synchronous interaction adds real value.

A collaborative tool does not replace clear responsibility.

---

# 24. Generative AI and Agents

AUP can be adapted to an environment where AI agents accelerate certain tasks.

## 24.1. Use cases

- test generation;
- code exploration;
- documentation;
- prototypes;
- migration;
- pre-review;
- diagram generation;
- risk analysis.

## 24.2. What does not change

AI does not remove:

- human responsibility;
- business validation;
- testing;
- security;
- risk management;
- architecture.

## 24.3. Impact on WIP

An agent can generate changes faster than the team can review them.

The bottleneck then becomes:

```text
review -> validation -> intégration -> déploiement
```

Therefore, limit the number of concurrent agent tasks.

## 24.4. Sandbox and Least Privilege

An agent used in the Implementation discipline should have:

- an isolated workspace;
- minimal secrets;
- limited network access;
- automated tests;
- human review before merge.

---

# 25. Comparison with Other Approaches

## 25.1. AUP vs RUP

| AUP | RUP |
|---|---|
| lightweight | very detailed/configurable |
| 7 disciplines | more disciplines and artifacts |
| minimal useful documentation | extensive artifact catalog |
| explicit agile philosophy | industrialized UP |

## 25.2. AUP vs Scrum

| AUP | Scrum |
|---|---|
| 4-phase lifecycle | no prescribed project phases |
| strong architectural risk focus | product empiricism |
| 7 disciplines | 3 accountabilities, 5 events, 3 artifacts |
| possible use cases/modeling | no imposed engineering techniques |

You can use Scrum practices within an AUP-inspired project, but avoid creating two conflicting governance systems.

## 25.3. AUP vs Kanban

Kanban primarily focuses on **workflow**.

AUP provides a lifecycle and disciplines.

An AUP team can perfectly visualize their work with Kanban and limit WIP.

## 25.4. AUP vs XP

XP provides many more specific technical practices:

- TDD;
- pair programming;
- refactoring;
- continuous integration;
- simple design.

AUP can integrate these practices within its Implementation and Test disciplines.

## 25.5. AUP vs OpenUP

OpenUP is another simplification of the Unified Process.

Both share:

- iterations;
- architecture;
- risks;
- relative lightness.

But their vocabulary and formalization differ.

## 25.6. AUP vs Disciplined Agile

Disciplined Agile should not be viewed as "AUP v2" in a strict sense.

DA is a much broader **contextual decision-making toolkit**:

- delivery;
- DevOps;
- enterprise architecture;
- portfolio;
- data;
- operations;
- governance.

Its philosophy is:

> choose and evolve your Way of Working according to context.

AUP remains a much simpler software lifecycle framework.

---

# 26. When to Use AUP?

## 26.1. Favorable Contexts

AUP can be useful when wanting to:

- maintain explicit milestones;
- address significant technical risks early;
- maintain architectural discipline;
- work with stakeholders accustomed to phases;
- teach iterative development;
- gradually migrate from a heavy process.

## 26.2. Less Favorable Contexts

AUP may be unnecessarily heavy for:

- a very simple small application;
- a mature product team delivering continuously;
- a product without a defined "project" end;
- a team already effective with an adapted Kanban/DevOps system.

## 26.3. Decision Matrix

| Situation | AUP |
|---|---|
| initial high architectural risk | ++ |
| strong milestone-driven governance | ++ |
| small mature SaaS team | + / unnecessary |
| teaching UML + agility | ++ |
| continuous product without project end | + |
| migration from a waterfall cycle | ++ |

---

# 27. Anti-patterns and Common Mistakes

## 27.1. Mini-cascade

```text
Inception = besoins
Élaboration = design
Construction = code
Transition = tests
```

This is a misinterpretation.

## 27.2. Big Design Up Front

Elaboration does not mean modeling the entire system before coding.

## 27.3. "Agile = no documentation"

False.

The proper question is:

> does this documentation provide lasting utility greater than its cost?

## 27.4. Space Architecture

Accumulating:

- microservices;
- message broker;
- Kubernetes;
- CQRS;
- Event Sourcing;

...before demonstrating their necessity.

## 27.5. Bureaucratic Phase Gates

A milestone should aid decision-making.

If it consists solely of getting 14 documents signed, the agile logic has been lost.

## 27.6. Fake Increments

An iteration producing only:

- specifications;
- mockups;
- diagrams;

without executable learning may hide risk until too late.

## 27.7. "Transition = First Deployment"

The deployment mechanism must be exercised well before.

## 27.8. 100% Utilization

Seeking to keep everyone at 100% utilization typically increases:

- queues;
- delays;
- handoffs;
- multitasking.

## 27.9. AUP Cosplay

Simply renaming phases of a waterfall cycle:

```text
Analyse -> Inception
Conception -> Élaboration
Code -> Construction
Recette -> Transition
```

does not create an AUP process.

---

# 28. Full Case Study

## 28.1. Context

A university wants to replace its old room reservation system.

Constraints:

- 35,000 users;
- Institutional SSO;
- Existing calendar;
- Historical data;
- Scalability in September;
- GDPR requirements;
- High availability.

## 28.2. Inception

Work:

- Business workshops;
- Stakeholder mapping;
- Major scenarios;
- Risks;
- Initial architecture;
- Rough budget.

Risks:

1. SSO integration;
2. Calendar synchronization;
3. Traffic spike;
4. Migration;
5. Complex reservation rules.

Decision LCO: The problem, funding, and scope are sufficiently understood.

## 28.3. Elaboration

Iteration E1:

- OIDC authentication;
- Walking skeleton;
- PostgreSQL database;
- CI/CD;
- Staging environment.

Iteration E2:

- Synchronization prototype;
- Load testing;
- Pilot migration;
- Architecture ADR;
- OpenTelemetry instrumentation.

Decision LCA: Major technical risks have credible solutions.

## 28.4. Construction

Iterations:

- Simple reservation;
- Conflicts;
- Permissions;
- Notifications;
- Administration;
- History;
- Exports.

At each iteration:

```text
modèle léger -> code -> tests -> staging -> démo -> feedback
```

## 28.5. Transition

- Full migration rehearsal;
- Canary deployment;
- Support documentation;
- Training;
- Actual migration;
- Enhanced monitoring;
- Launch retrospective.

## 28.6. Post-Transition

The product continues to evolve.

AUP should not artificially force a new full project for every improvement.

A product organization can then move toward a continuous flow closer to Kanban/DevOps.

---

# 29. Practical Exercises

## Exercise 1 — Identify Phases

For a streaming platform project, define:

- Inception objective;
- Elaboration objective;
- Construction objective;
- Transition objective.

Do not list only activities: formulate **expected outcomes**.

## Exercise 2 — Risk Register

Choose five risks from a software project and produce:

| Risk | Probability | Impact | Mitigation Experience |
|---|---|---|---|

## Exercise 3 — Walking Skeleton

Design the smallest end-to-end flow:

```text
UI -> API -> base -> logs -> déploiement
```

## Exercise 4 — Just Enough Modeling

From a business need, produce:

- Context diagram;
- Sequence diagram;
- ADR.

Then remove any element that does not aid a decision.

## Exercise 5 — Splitting Elaboration

Define two elaboration iterations for a system with:

- Payment;
- High load;
- Third-party API;
- Migration.

## Exercise 6 — CI Pipeline

Create a pipeline including:

- Linting;
- Tests;
- Dependency analysis;
- Build;
- Versioned artifact.

## Exercise 7 — Deployment Strategy

Compare:

- Rolling;
- Blue/green;
- Canary.

Choose a strategy and justify the choice.

## Exercise 8 — AUP + Kanban

Create a board containing:

```text
Ready -> In progress -> Review -> Validation -> Done
```

Define WIP limits.

Explain how this board coexists with AUP phases.

## Exercise 9 — Reduce Documentation

Take a heavy documentation process and replace documents with:

- ADR;
- Tests;
- README;
- OpenAPI;
- Runbook.

## Exercise 10 — AUP/Scrum Comparison

For the same project, propose:

- An AUP organization;
- A Scrum organization.

Compare:

- Governance;
- Risks;
- Architecture;
- Feedback;
- Releases.

## Exercise 11 — AI Agent in AUP

Create a policy specifying:

- Tasks delegable to an agent;
- Permissions;
- Tests;
- Human validation;
- Forbidden data;
- Required traces.

## Exercise 12 — LCA Review

Organize an elaboration completion review.

Prepare:

- Risks;
- Architecture;
- Prototype;
- Tests;
- Cost;
- Construction plan.

Conclude with:

- Go;
- Go with conditions;
- Pivot;
- Stop.

---

# 30. Final Project

## Objective

Implement a complete project inspired by AUP for a real application.

## Possible Topic

Shared resource reservation platform.

## Deliverables

### Inception

- Vision;
- Actors;
- Major scenarios;
- Risks;
- Initial backlog;
- LCO milestone.

### Elaboration

- walking skeleton;
- C4 architecture;
- ADR;
- CI;
- risk testing;
- prototype;
- LCA milestone.

### Construction

- at least three increments;
- automated tests;
- reviews;
- metrics;
- staging deployment.

### Transition

- runbook;
- migration;
- release;
- monitoring;
- feedback;
- Product Release milestone.

## Evaluation Criteria

| Criterion | Points |
|---|---:|
| understanding of the lifecycle | 15 |
| risk handling | 20 |
| architecture | 15 |
| automated quality | 15 |
| functional increments | 15 |
| deployment | 10 |
| useful documentation | 5 |
| retrospective | 5 |

---

# 31. Checklists

## 31.1. Inception

- [ ] problem clearly formulated;
- [ ] stakeholders identified;
- [ ] initial scope understood;
- [ ] major scenarios identified;
- [ ] main risks visible;
- [ ] success criteria defined;
- [ ] Go / No Go possible.

## 31.2. Elaboration

- [ ] executable architecture;
- [ ] major technical risks tested;
- [ ] critical integrations experimented;
- [ ] CI operational;
- [ ] deployment tested;
- [ ] minimal observability;
- [ ] credible construction estimate;
- [ ] explicit LCA decision.

## 31.3. Construction

- [ ] frequent increments;
- [ ] automated tests;
- [ ] user feedback;
- [ ] debt tracked;
- [ ] useful documentation kept up to date;
- [ ] software always deployable.

## 31.4. Transition

- [ ] repeated migration;
- [ ] known rollback;
- [ ] support ready;
- [ ] dashboards ready;
- [ ] users supported;
- [ ] operational responsibilities defined;
- [ ] release criteria met.

## 31.5. Modern AUP

- [ ] phases used as goals, not as silos;
- [ ] WIP limited;
- [ ] decisions recorded;
- [ ] risks addressed early;
- [ ] architecture tested by executable software;
- [ ] active CI/CD;
- [ ] security integrated;
- [ ] observability integrated;
- [ ] metrics focused on flow and outcomes;
- [ ] AI agents subject to the same quality gates as humans.

---

# 32. Glossary

**AUP**
Agile Unified Process.

**UP**
Unified Process, a family of iterative and incremental software development processes.

**RUP**
Rational Unified Process.

**Iteration**
Short development period producing an observable result.

**Increment**
Functional or technical addition integrated into the system.

**LCO**
Lifecycle Objectives milestone.

**LCA**
Lifecycle Architecture milestone.

**IOC**
Initial Operational Capability milestone.

**PR**
Product Release milestone.

**Walking skeleton**
Minimal implementation traversing the main layers of the system.

**Spike**
Limited experiment aimed at reducing uncertainty.

**ADR**
Architecture Decision Record.

**Model storming**
Short modeling session intended to solve an immediate question.

**Way of Working (WoW)**
Term used by Disciplined Agile to describe the chosen working method according to context.

---

# 33. References

## Historical Sources

- Scott W. Ambler, **The Agile Unified Process (AUP)**, historical AUP resources.
- IBM Rational, **Rational Unified Process Best Practices for Software Development Teams**.
- IBM Rational, documentation on the phases **Inception, Elaboration, Construction, Transition**.

## Modern References

- PMI, **Disciplined Agile**: <https://www.pmi.org/learning/agile/disciplined-agile>
- PMI, **About Disciplined Agile**: <https://www.pmi.org/disciplined-agile/about>
- PMI, **Agile Practice Guide — Second Edition**, 2026.
- Scrum Guide: <https://scrumguides.org/>
- Kanban Guide: <https://kanbanguides.org/>

## Related Courses

- [[Les méthodes agiles]]
- [[Architecture des logiciels]]
- [[Design patterns]]
- [[git]]
- [[Docker]]
- [[Sécurité avancée sous Linux]]

---

# Conclusion

The Agile Unified Process is especially useful for understanding that it is not necessary to choose between:

```text
structure
    ou
agilité
```

AUP offers a third path:

```text
phases orientées objectifs
        +
itérations courtes
        +
réduction précoce des risques
        +
architecture juste suffisante
        +
logiciel exécutable
        +
feedback continu
```

Its relevance in 2026 is not to exactly replicate a 2005 process.

It is to preserve the still-strong ideas:

1. **Address risks early**;
2. **Build incrementally**;
3. **Validate architecture with real software**;
4. **Document what actually helps**;
5. **Adapt the process to the context**;
6. **Keep the software testable and deployable continuously**.
