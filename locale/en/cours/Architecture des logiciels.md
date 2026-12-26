---
schema_version: 1
uid: 01M02EX5ATRSPGEGRE18ZJGQNR
titre: Software Architecture
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- architecture-logicielle
- conception-orientee-objet
resume: 'Comprehensive and modern software architecture course: decisions and trade-offs, quality attributes, architectural styles, modularity, DDD, distributed systems, resilience, security, observability, C4/ADR documentation, and system evolution.'
niveau: avance
prerequis:
- '[[Design patterns]]'
- '[[Principes SOLID en COO]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-14
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AT1VPB4GV6CEWWGA7A
empreinte_source: 9e7c266b65b990873a8687faab4a2ffa
---
# Software Architecture

> [!abstract] Objective
> Learn how to make software architecture decisions: quality attributes and trade-offs, styles (modular monolith, hexagonal, microservices, event-driven), modularity and DDD, distributed systems and resilience, security, observability, documentation (C4, ADR) and evolution governance.

See also: [[Design patterns]], [[Principes SOLID en COO]], [[TOGAF]], [[Docker]], [[HTTP]], [[Bases de données relationnelles]].

Software architecture is the set of **structures, decisions, constraints, and principles** that determine how a system is organized and how it can evolve. It is not about choosing the largest possible number of technologies or producing beautiful diagrams: it is primarily about making **trade-offs explicit** and preserving important system qualities over time.

> [!important]
> An architecture is not "good" in an absolute sense. It is appropriate—or not—to a **context**, **constraints**, **risks**, and **quality attributes**.

This course complements [[Design patterns]], [[Principes SOLID en COO]], [[Docker]], [[HTTP]], [[Les protocoles de communications]], [[Sécurité avancée sous Linux]], [[RGPD]], and [[Mermaid pour Obsidian]].

## Course Outline

1. Fundamentals of software architecture
2. Requirements, constraints, and quality attributes
3. Architectural decisions and trade-offs
4. Modularity, coupling, and cohesion
5. Architectural styles
6. Hexagonal architecture, Clean Architecture, and ports/adapters
7. Domain-Driven Design and business boundaries
8. Architectural patterns
9. Data, consistency, and transactions
10. Event-driven architecture
11. Microservices and distributed systems
12. Resilience and reliability
13. Performance and scalability
14. Security and privacy by design
15. Observability and operability
16. Deployment, containers, cloud, and platforms
17. Supply chain and delivery architecture
18. Documentation: ISO 42010, C4, UML, ADR, and arc42
19. Architecture evaluation and reviews
20. Evolution, debt, and modernization
21. Team organization and architecture
22. Architectures for AI and agent-based systems
23. Comprehensive case study
24. Practical exercises and final project

---

# 1. Fundamentals of Software Architecture

## 1.1 What is Architecture?

The architecture of a system describes the structuring elements that have a significant impact on its operation and evolution:

- major **responsibilities**;
- **boundaries** between modules, processes, or services;
- **relationships** and dependencies;
- communication mechanisms;
- data models;
- deployment choices;
- decisions that strongly influence system qualities;
- technical, regulatory, and organizational constraints.

An individual class is not necessarily an architectural element. However, a boundary between two business domains, a protocol between two processes, a consistency model, or a data separation can be architectural decisions.

## 1.2 Architecture, Design, and Implementation

The three levels partially overlap:

| Level | Typical question | Example |
|---|---|---|
| Architecture | How is the system structured? | Modular monolith with internal events |
| Design | How does a module solve its problem? | Repository + Strategy |
| Implementation | How does the code implement the design? | Python class, SQL query, function |

The boundary is not absolute. A decision becomes "architectural" when it is **difficult or costly to change**, affects multiple parts of the system, or strongly influences a quality attribute.

## 1.3 Logical Architecture and Physical Architecture

It is important to distinguish:

- the **logical architecture**: responsibilities, components, domains, dependencies;
- the **execution architecture**: processes, threads, queues, events;
- the **data architecture**: models, owners, replication, consistency;
- the **deployment architecture**: machines, containers, regions, networks;
- the **development architecture**: repositories, modules, packages, pipelines.

The same logical architecture can be deployed in multiple ways.

## 1.4 Intentional Architecture and Actual Architecture

Two architectures often coexist:

1. **intentional architecture**, described in documents;
2. **actual architecture**, observable in code, dependencies, network flows, and infrastructure.

If they diverge, **the executed system is always right**. Documentation must therefore be regularly verified against the actual system.

## 1.5 Software Architect

The architect is not necessarily an isolated person or a hierarchical role. Architectural responsibilities can be distributed across the team.

They include:

- understanding the business and constraints;
- identifying risks;
- facilitating decisions;
- making trade-offs visible;
- maintaining boundaries;
- documenting important decisions;
- verifying system qualities;
- helping teams experiment;
- avoiding unjustified irreversible dependencies.

> [!warning]
> A "architect" who never reads code, never observes production, and never verifies their assumptions risks documenting an imaginary system.

## 1.6 Emergent Architecture and Anticipatory Design

Two opposing mistakes are common:

- **Big Design Up Front**: deciding everything before having sufficient information;
- **no design**: letting all decisions emerge without safeguards.

A healthy approach consists of:

1. deciding early what is costly to change;
2. deferring reversible decisions;
3. prototyping unknowns;
4. measuring;
5. documenting significant decisions;
6. evolving the architecture alongside the product.

---

# 2. Requirements, Constraints, and Quality Attributes

## 2.1 Functional and Non-Functional

Functional requirements indicate **what the system must do**.

Examples:

- create an order;
- calculate a rate;
- send a notification.

Quality requirements describe **how** the system should behave.

Examples:

- respond within 200 ms at the 95th percentile;
- be available 99.95%;
- restore data within 30 minutes;
- allow a team to deploy a module without redeploying the entire system.

## 2.2 ISO/IEC 25010:2023

The second edition of ISO/IEC 25010 defines nine major product quality characteristics:

1. **functional suitability** (*adéquation fonctionnelle*);
2. **performance efficiency**;
3. **compatibility**;
4. **interaction capability** (*capacité d'interaction*);
5. **reliability**;
6. **security**;
7. **maintainability**;
8. **flexibility**;
9. **safety** (*sûreté*).

These categories provide a vocabulary, but an architecture must translate them into **measurable scenarios**.

## 2.3 Quality Attribute Scenarios

A vague requirement:

> The system must be performant.

An actionable requirement:

> For a standard search, with 5,000 concurrent users and a catalog of 10 million items, 95% of responses must be produced in less than 300 ms, excluding external network latency.

A scenario can be described by:

- **source** of the stimulus;
- **stimulus**;
- **environment**;
- **artifact** in question;
- **expected response**;
- **measure** of the response.

## 2.4 Constraints

A constraint imposes a limit. It is not an objective to optimize.

Examples:

- data hosted in the European Union;
- PostgreSQL mandated by the organization;
- compatibility with an existing industrial protocol;
- a team of four people;
- offline operation;
- maximum budget;
- GDPR requirements;
- embedded hardware with 512 MB of RAM.

An architecture that ignores a real constraint is invalid, even if it is elegant.

## 2.5 Qualities Conflict

Examples of tensions:

- security ↔ ease of use;
- strong consistency ↔ availability/latency;
- low cost ↔ redundancy;
- strong isolation ↔ performance;
- independent deployment ↔ operational simplicity;
- abstraction ↔ fine-grained control;
- flexibility ↔ simplicity.

Therefore, architecture is a discipline of **trade-offs**.

---

# 3. Architectural Decisions and Trade-offs

## 3.1 Reversible and Irreversible Decisions

Not all decisions require the same level of analysis.

### Easily Reversible Decision

- changing a formatting tool;
- modifying a page layout;
- replacing a small isolated library.

### Costly-to-Revert Decision

- sharing a database across ten services;
- choosing an irreversible partitioning model;
- exposing a public API used by third parties;
- building around a proprietary vendor without abstraction or exit strategy.

The more costly a decision is to revert, the more **evidence** is needed before finalizing it.

## 3.2 ADR — Architecture Decision Record

An ADR records an important decision along with its context and consequences.

Example:

```markdown
# ADR-004 — Utiliser PostgreSQL comme source de vérité

Date: 2026-08-29
Statut: accepté

## Contexte

Nous avons besoin de transactions ACID et de contraintes relationnelles fortes.

## Décision

PostgreSQL sera la source de vérité des commandes.

## Alternatives étudiées

- MongoDB
- DynamoDB
- stockage événementiel intégral

## Conséquences

Positives :
- transactions simples ;
- contraintes fortes ;
- compétences déjà présentes.

Négatives :
- montée en charge horizontale moins transparente ;
- dépendance aux capacités PostgreSQL pour le cœur transactionnel.
```

An ADR documents **why** a decision was made. A diagram primarily documents **what exists**.

## 3.3 Do Not Turn ADRs into a Log of Everything

An ADR is useful for a decision that:

- affects multiple modules;
- modifies a contract;
- incurs a significant cost;
- introduces a structural dependency;
- addresses a major risk.

It is unnecessary to create an ADR for every variable name.

## 3.4 Architecture Fitness Functions

An *architecture fitness function* is an automated or measurable check that verifies an architectural property remains true.

Examples:

- no `domain` module imports `infrastructure`;
- p95 < 300 ms;
- no Docker image runs as root;
- no service directly depends on another service's database;
- API contract coverage;
- cyclic dependencies prohibited.

Architecture thus becomes partially **executable**.

---

# 4. Modularity, Coupling, and Cohesion

## 4.1 Modularity Before Distribution

A modular system is not necessarily a set of microservices.

The first question is:

> Where are the boundaries of responsibility?

The second question only:

> Should these boundaries correspond to separately deployable processes?

## 4.2 Cohesion

A cohesive module groups elements that change for similar reasons.

Poor decomposition:

```text
utils/
services/
helpers/
managers/
```

Better business-oriented decomposition:

```text
catalogue/
commande/
facturation/
expedition/
```

## 4.3 Coupling

Coupling can be:

- structural;
- temporal;
- data;
- protocol;
- availability;
- organizational.

Two services can be in separate repositories but remain highly coupled if one cannot function without the other on every request.

## 4.4 Dependency Direction

A dependency has a direction.

```text
UI ──> Application ──> Domaine
              │
              └──> ports abstraits
                       ▲
                       │
              Infrastructure
```

The core business should depend as much as possible on **stable concepts**, not on infrastructure details.

## 4.5 Dependency Cycles

A cycle:

```text
A -> B -> C -> A
```

makes evolution more difficult:

- coupled construction and testing;
- need for global understanding;
- coordinated deployments;
- propagation of changes.

Important cycles should be automatically detected whenever possible.

## 4.6 Modular Monolith

The **modular monolith** combines:

- a primary deployment unit;
- strong internal boundaries;
- contracts between modules;
- clear data ownership;
- the ability to extract certain modules later.

For many teams, it constitutes a better starting point than microservices.

---

# 5. Architectural Styles

## 5.1 Monolith

A monolith is deployed as a single unit.

Advantages:

- local transactions;
- in-memory calls;
- simpler debugging;
- easy deployment;
- low operational cost.

Possible disadvantages:

- difficult to maintain strong internal boundaries;
- global deployment;
- less granular scaling;
- risk of "big ball of mud."

> [!important]
> "Monolith" does not mean "bad design." A modular monolith can be more robust than a collection of tightly coupled microservices.

## 5.2 Layered Architecture

Example:

```text
Présentation
    ↓
Application
    ↓
Domaine
    ↓
Infrastructure / données
```

Advantages:

- easy to understand model;
- separated responsibilities;
- suitable for many classic applications.

Risk: all layers become simple pipes and the domain ends up dependent on the database.

## 5.3 Client/Server

The client/server model separates responsibilities between service consumers and providers.

It appears in:

- browser ↔ HTTP server;
- SQL client ↔ database;
- application ↔ API.

## 5.4 SOA

A service-oriented architecture (*Service-Oriented Architecture*) organizes the IT system around reusable business services, often associated with:

- explicit contracts;
- inter-application integration;
- orchestration;
- governance;
- sometimes ESB.

SOA and microservices are not synonymous.

## 5.5 Microservices

A microservice encapsulates a business capability and can be deployed largely independently.

Desired characteristics:

- explicit business boundary;
- ownership of its data;
- communication contract;
- autonomous deployment cycle;
- dedicated observability.

The word **micro** does not provide any optimal size in lines of code.

## 5.6 Event-Driven Architecture

Components communicate via events:

```text
Commande créée
      │
      ├──> Paiement
      ├──> Stock
      └──> Notifications
```

This architecture reduces some temporal couplings but introduces:

- eventual consistency;
- duplication;
- need for idempotence;
- tracing difficulties;
- error event management.

## 5.7 Pipe-and-Filter

Each step transforms a stream:

```text
entrée -> filtre A -> filtre B -> filtre C -> sortie
```

Examples:

- compilers;
- ETL;
- multimedia processing;
- ML pipelines.

## 5.8 Plugin/Microkernel Architecture

A stable kernel provides essential mechanisms, and extensions add functionality.

Examples:

- IDEs;
- CMS;
- rule engines;
- plugin-based applications.

## 5.9 Serverless and Functions

The *functions as a service* style can be interesting for:

- irregular load;
- events;
- one-time processing;
- reduced server administration.

It introduces:

- duration and environment constraints;
- dependency on a platform;
- cold starts depending on context;
- distributed observability;
- special state management.

## 5.10 Distributed Architecture ≠ Better Architecture

Distributing a system transforms reliable, fast function calls into network communications that can:

- time out;
- be duplicated;
- arrive out of order;
- be partially executed;
- become unavailable.

Distribution must address a **demonstrated need**.

---

# 6. Hexagonal Architecture, Clean Architecture, and Ports/Adapters

## 6.1 Common Goal

These architectural families primarily aim to protect the **business core** from external details.

```text
         Web
          │
       Adapter
          │
          ▼
      [ Port ]
          │
     Application
          │
       Domaine
          │
      [ Port ]
          ▲
          │
       Adapter
          │
       PostgreSQL
```

## 6.2 Ports

A port describes a required or provided capability.

Python example:

```python
from typing import Protocol

class CatalogueLivres(Protocol):
    def trouver(self, isbn: str) -> "Livre | None": ...
```

The domain depends on the **contract**, not on PostgreSQL, REST, or LDAP.

## 6.3 Adapters

An adapter implements a port for a given technology:

```python
class CataloguePostgreSQL:
    def __init__(self, connexion):
        self.connexion = connexion

    def trouver(self, isbn: str):
        ...
```

Another adapter can be used in tests:

```python
class CatalogueMemoire:
    def __init__(self, livres):
        self.livres = {livre.isbn: livre for livre in livres}

    def trouver(self, isbn: str):
        return self.livres.get(isbn)
```

## 6.4 Dependency inversion

The key rule is the **direction of dependencies**:

```text
Infrastructure -> Application -> Domaine
```

The domain does not know about:

- the Web framework;
- SQLAlchemy;
- Kafka;
- Redis;
- the cloud SDK.

## 6.5 Avoid over-abstraction

Creating an interface for every function unnecessarily increases cognitive cost.

A boundary is created when:

- the detail is unstable;
- multiple implementations are plausible;
- testing benefits from it;
- the domain needs protection;
- the external dependency is costly or risky.

---

# 7. Domain-Driven Design and business boundaries

## 7.1 Why the domain?

A purely technical decomposition often produces:

```text
controllers/
models/
repositories/
services/
```

As the product grows, all features become mixed together.

DDD encourages structuring around the **business**.

## 7.2 Ubiquitous Language

Code, documentation, and discussions use the same business terms.

If the business refers to "loan," the code should not everywhere call this concept `GenericTransactionManager`.

## 7.3 Bounded Context

A *bounded context* defines a consistent business model.

Example:

```text
Catalogue
  Livre = contenu éditorial

Stock
  Livre = exemplaire physique

Facturation
  Livre = ligne facturable
```

The word "Book" can have different meanings depending on the context.

## 7.4 Aggregate

An aggregate defines a boundary of transactional consistency.

Example:

```text
Commande (racine)
 ├── LigneCommande
 ├── LigneCommande
 └── AdresseLivraison
```

All internal invariants are protected via the aggregate root.

## 7.5 Entity and Value Object

**Entity**: stable identity over time.

```text
Utilisateur #8472
```

**Value Object**: defined by its value.

```text
Money(10, "EUR")
Adresse(...)
```

## 7.6 Context Map

A *context map* describes relationships between contexts:

- Customer/Supplier;
- Conformist;
- Anti-Corruption Layer;
- Shared Kernel;
- Open Host Service.

The goal is not to use all DDD terms, but to make **business boundaries and dependencies explicit**.

---

# 8. Architectural patterns

## 8.1 MVC

MVC separates:

- model;
- view;
- controller.

Implementations vary significantly across frameworks.

## 8.2 MVVM

MVVM is common in rich interfaces:

```text
View <-> ViewModel <-> Model
```

The ViewModel exposes state and commands appropriate for the interface.

## 8.3 Repository

A repository offers an abstract collection of business entities.

It is not necessary to add one on top of an ORM if this layer does not provide useful abstraction.

## 8.4 Unit of Work

The Unit of Work pattern coordinates changes that belong to the same logical transaction.

## 8.5 CQRS

CQRS conceptually separates:

- **Command**: modifies state;
- **Query**: reads state.

CQRS does not necessarily mean:

- two databases;
- Kafka;
- microservices;
- Event Sourcing.

An application can apply CQRS within a single process.

## 8.6 Event Sourcing

With Event Sourcing, business events constitute the source of truth:

```text
CompteCréé
+ 100 EUR Crédité
- 20 EUR Débité
```

The current state is reconstructed from events or snapshots.

Advantages:

- complete history;
- audit;
- reconstruction;
- new read models.

Costs:

- event migrations;
- complexity of projections;
- debugging;
- eventual consistency.

## 8.7 Saga

A saga coordinates a distributed business transaction through a series of steps and compensations.

```text
Réserver stock
    ↓
Autoriser paiement
    ↓
Créer expédition
```

In case of failure, a compensating action can undo a business step. A compensation is not a magical ACID `ROLLBACK`.

## 8.8 Strangler Fig

The Strangler pattern facilitates incremental migration:

```text
Clients
   │
Facade / Router
   ├──> Ancien système
   └──> Nouveau module
```

Features are gradually moved.

---

# 9. Data, consistency, and transactions

## 9.1 Data is part of the architecture

Foundational questions:

- who owns the data?
- where is the source of truth?
- who can write?
- what consistency model?
- how long to retain?
- how to restore?
- how to evolve the schema?

## 9.2 Shared database

A shared database facilitates:

- joins;
- transactions;
- reporting.

But it can create:

- implicit dependencies;
- coordinated changes;
- direct access to other teams' tables.

## 9.3 Database per service

In an autonomous services system, each service should generally have its own data model.

```text
Service Commande -> DB Commande
Service Stock    -> DB Stock
```

It is not mandatory to have a different physical server for each database; the key point is the **logical and contractual ownership**.

## 9.4 Strong consistency and eventual consistency

Strong consistency: a read observes writes immediately according to the guarantees provided.

Eventual consistency: replicas/projections converge with a delay.

Eventual consistency is acceptable only if the business can tolerate the inconsistency window.

## 9.5 Transactional Outbox

Problem:

```text
1. COMMIT SQL réussi
2. publication Kafka échoue
```

The database contains the command but no event is published.

Outbox solution: write in the same transaction:

```text
commande
outbox_event
```

Then a publisher transmits the event.

## 9.6 Idempotence

A consumer often needs to tolerate repeated delivery:

```text
événement #42 reçu
événement #42 reçu à nouveau
```

The business effect must be produced only once when required.

Techniques:

- event identifier;
- idempotency table;
- unique business key;
- naturally idempotent operation.

## 9.7 Schema migrations

A distributed migration must remain compatible during the transition.

Pattern **expand-contract**:

1. add the new field;
2. deploy code accepting both old and new;
3. migrate the data;
4. switch the producers;
5. remove the old field later.

---

# 10. Event-driven architecture

## 10.1 Command, event, and message

A command expresses an intention:

```text
CréerCommande
```

An event expresses a past fact:

```text
CommandeCréée
```

A message is the technical envelope being transported.

## 10.2 Broker

Examples of technologies:

- Kafka;
- RabbitMQ;
- NATS;
- Pulsar;
- cloud queue services.

The choice depends on:

- ordering;
- throughput;
- retention;
- replay;
- routing;
- latency;
- operations;
- cost.

## 10.3 Delivery

Phrases like "exactly once" should be examined carefully. A platform may guarantee certain properties within a specific scope, but the **end-to-end business effect** often requires idempotence and appropriate transactions.

## 10.4 Event schemas

An event is a contract.

Best practices:

- identifier;
- type;
- version;
- timestamp;
- correlation ID;
- causation ID;
- versioned payload.

## 10.5 Event evolution

Prefer compatible evolutions:

- add an optional field;
- do not change the meaning of an existing field;
- version breaking changes;
- keep old consumers during the transition.

---

# 11. Microservices and distributed systems

## 11.1 Why split?

Valid possible motivations:

- truly autonomous teams;
- distinct deployment cycles;
- very different load profiles;
- strong isolation;
- specific technologies;
- a sufficiently large domain to justify independent boundaries.

Weak motivations:

- "everyone does microservices";
- "Kubernetes is modern";
- "we have 20 tables".

## 11.2 The network is a failure boundary

A remote call can produce:

```text
succès
échec explicite
latence longue
timeout
réponse perdue
requête exécutée mais réponse perdue
réponse dupliquée
```

The code must handle these cases.

## 11.3 API Gateway

A gateway can provide:

- routing;
- authentication;
- rate limiting;
- TLS termination;
- limited aggregation;
- observability.

It should not become a new business monolith.

## 11.4 Service discovery

In a dynamic environment, the address of a service is not necessarily fixed.

Discovery can be achieved via:

- DNS;
- orchestrated platform;
- dedicated registry.

## 11.5 Synchronous vs asynchronous communication

### Synchronous

```text
A --HTTP/gRPC--> B
```

Advantages: simple to reason about.

Risk: temporal coupling.

### Asynchronous

```text
A -> Broker -> B
```

Advantages: temporal decoupling.

Cost: intermediate state, redelivery, tracing, eventual consistency.

## 11.6 Chatty architecture

If a user request triggers 25 sequential inter-service calls, latency and failure risk multiply.

A service boundary should ideally correspond to a sufficiently **consistent** responsibility.

## 11.7 Distributed monolith

A "distributed monolith" accumulates:

- microservices costs;
- deployment dependencies;
- shared base;
- cascading synchronous calls;
- coordinated releases.

It is often worse than a modular monolith.

---

# 12. Resilience and reliability

## 12.1 Timeout

Every remote call must have a timeout consistent with the overall budget.

```text
requête utilisateur : budget 1 s
  ├─ service A : 300 ms
  ├─ service B : 400 ms
  └─ marge : 300 ms
```

A 30-second timeout in each dependency is incompatible with a one-second SLO.

## 12.2 Retry

A retry is useful only if:

- the error is likely transient;
- the operation is idempotent or protected;
- backoff is applied;
- jitter is added;
- retries are limited.

```text
1000 clients
   ↓ panne
retry immédiat
   ↓
1000 + 1000 + 1000 requêtes
```

This is a **retry storm**.

## 12.3 Circuit breaker

Simplified states:

```text
CLOSED -> OPEN -> HALF_OPEN -> CLOSED
```

The circuit breaker prevents continuing to overload a clearly unavailable dependency.

## 12.4 Bulkhead

Resources are isolated:

```text
Pool paiement
Pool recherche
Pool notification
```

A notification saturation should not necessarily consume all payment threads.

## 12.5 Backpressure

When the producer is faster than the consumer, it is necessary to:

- slow down;
- buffer with a limit;
- reject;
- sample;
- offload.

An "unlimited" queue often shifts the failure to memory or delay.

## 12.6 Graceful degradation

Example:

- recommendations unavailable;
- catalog still accessible;
- order still possible.

Not all features have the same criticality.

## 12.7 SLI, SLO, and error budget

**SLI**: observed measurement.

```text
99,97 % de requêtes réussies
```

**SLO**: internal target.

```text
>= 99,95 % sur 30 jours
```

The error budget represents the acceptable margin of unavailability.

## 12.8 RTO and RPO

- **RTO**: maximum acceptable restoration time;
- **RPO**: maximum amount of data acceptable to lose.

Example:

```text
RTO = 30 min
RPO = 5 min
```

These targets determine backup, replication, and recovery architecture.

---

# 13. Performance and capacity

## 13.1 Measure before optimizing

Performance should be studied with:

- profiling;
- metrics;
- traces;
- load testing;
- realistic data.

A more complex architecture is not automatically faster.

## 13.2 Latency and throughput

**Latency**: time for an operation.

**Throughput**: number of operations per time unit.

They are not interchangeable.

## 13.3 Percentiles

An average masks extremes.

Prefer:

```text
p50
p95
p99
```

An API with a 50 ms average may have a p99 of 5 seconds.

## 13.4 Cache

Possible levels:

```text
Browser
CDN
Reverse proxy
Application
Cache distribué
Database buffer cache
```

Questions:

- who invalidates?
- what duration?
- what to do in case of cache failure?
- can the data be stale?

## 13.5 Vertical and horizontal scalability

Vertical:

```text
8 Go RAM -> 32 Go RAM
```

Horizontal:

```text
1 instance -> 8 instances
```

Horizontal scaling typically requires:

- external or partitionable state;
- load balancing;
- idempotence;
- concurrency management.

## 13.6 Load shedding

Under overload, it may be preferable to quickly reject certain requests rather than make **all** requests extremely slow.

## 13.7 Capacity planning

A simple model:

```text
pics d'utilisateurs
× requêtes/utilisateur
× coût/requête
× marge de sécurité
```

Assumptions must be measured and then revised.

---

# 14. Security and privacy by design

See also [[Sécurité avancée sous Linux]], [[RGPD]], and [[OAuth OpenID]].

## 14.1 Threat modeling

For each boundary:

- what data?
- who can call?
- what level of trust?
- what impact if compromised?
- what identity proof?
- what logging?

## 14.2 Trust boundaries

```text
Internet
  │
  ▼
[Reverse Proxy]
  │ trust boundary
  ▼
[Application]
  │ trust boundary
  ▼
[Database]
```

Each boundary implies validation and control.

## 14.3 Zero Trust as a principle

Never use "internal network" as sufficient proof of identity.

Principles:

- explicit identity;
- least privilege;
- workload authentication;
- segmentation;
- logs;
- secret rotation.

## 14.4 Secrets

A secret must not be:

- in Git;
- in a Docker image;
- written in plaintext in a log;
- shared across all environments.

Prefer:

- secret manager;
- short-lived credentials;
- workload identities;
- rotation.

## 14.5 Encryption

Separate:

- **data in transit**;
- **data at rest**;
- **data in processing**.

TLS does not protect data once it has been processed within the application.

## 14.6 Privacy by design

Questions:

- do we need this data?
- for how long?
- who can access it?
- can we pseudonymize it?
- how to delete it?
- in which regions is it replicated?

## 14.7 Supply chain

A modern architecture also includes supply chain risks:

```text
Source -> Dépendances -> Build -> Registry -> Déploiement
```

Possible controls:

- lockfiles;
- SBOM;
- signatures;
- provenance;
- scans;
- build isolation;
- deployment policies.

---

# 15. Observability and Operability

## 15.1 Observability

Observability aims to understand the internal state of a system from the signals it emits.

Three essential signals:

- **metrics**;
- **logs**;
- **traces**.

OpenTelemetry currently provides a standard framework for instrumenting these signals.

## 15.2 Correlation ID

A distributed request must be traceable:

```text
HTTP request
trace_id=abc
   │
   ├─ API
   ├─ paiement
   └─ stock
```

## 15.3 Structured logs

Prefer:

```json
{
  "level": "error",
  "service": "payment",
  "trace_id": "abc",
  "order_id": "1234",
  "message": "provider timeout"
}
```

over:

```text
ça a planté dans paiement
```

## 15.4 USE and RED metrics

**RED** for a service:

- Rate;
- Errors;
- Duration.

**USE** for a resource:

- Utilization;
- Saturation;
- Errors.

## 15.5 Observability by design

Every new remote dependency must be accompanied by:

- metrics;
- traces;
- timeouts;
- logs;
- dashboard;
- alert if necessary;
- runbook.

## 15.6 Operability

An operable system must enable:

- reproducible deployment;
- rollback;
- diagnostics;
- backup;
- restore;
- secret rotation;
- version upgrade;
- maintenance without excessive tribal knowledge.

---

# 16. Deployment, Containers, Cloud, and Platforms

## 16.1 Deployment architecture

Example:

```text
Internet
   │
 CDN/WAF
   │
Load Balancer
   │
 ┌─┴──────────────┐
 │                │
App A           App B
 │                │
 └──────┬─────────┘
        │
   PostgreSQL
```

Differences between environments must be documented:

- development;
- test;
- staging;
- production.

## 16.2 Containers

See [[Docker]].

A container is a packaging/execution mechanism, not a business style.

It does not automatically transform:

- a monolith into microservices;
- an application into a scalable system;
- software into secure software.

## 16.3 Orchestration

An orchestrator can provide:

- scheduling;
- service discovery;
- rollout;
- autoscaling;
- secrets/config;
- health checks.

It also introduces an operational platform.

## 16.4 Cloud

A managed cloud service can reduce operational costs but increase:

- vendor dependency;
- variable costs;
- location constraints;
- IAM complexity.

The question is not "cloud or not," but which **risks and qualities** are better served.

## 16.5 Multi-region

A multi-region architecture requires clarifying:

- routing;
- replication;
- consistency;
- data residency;
- failover;
- RTO/RPO;
- failover testing.

## 16.6 Platform Engineering

An internal platform can offer teams standardized paths:

```text
Template service
 + CI/CD
 + observabilité
 + secrets
 + runtime
 + politiques
```

The goal is to reduce cognitive load, not to create a new bureaucratic portal.

---

# 17. Supply chain and delivery architecture

## 17.1 The pipeline is part of the system

```text
Git
 │
CI
 │
Build
 │
Tests
 │
Artefact
 │
Registry
 │
Deployment
```

A pipeline compromise can bypass source code security.

## 17.2 Reproducibility

Questions:

- are dependency versions locked?
- is the base image identified by digest?
- is the build isolated?
- are artifacts immutable?
- is provenance available?

## 17.3 SBOM

A Software Bill of Materials inventories the components of an artifact.

Common formats:

- SPDX;
- CycloneDX.

An SBOM does not prove that software is secure; it improves **traceability**.

## 17.4 Provenance

Provenance describes how an artifact was built:

- source;
- builder;
- parameters;
- artifact identity;
- environment according to the level of assurance.

The SLSA project formalizes levels and security requirements for the supply chain.

## 17.5 Progressive Deployment

Strategies:

- rolling update;
- blue/green;
- canary;
- feature flags.

A rollback strategy must be planned **before** an incident.

---

# 18. Documentation: ISO 42010, C4, UML, ADR, and arc42

## 18.1 Architecture and Architecture Description

ISO/IEC/IEEE 42010:2022 distinguishes the **architecture** of an entity from its **architecture description**.

The architecture document must address stakeholder concerns through appropriate **viewpoints** and **views**.

## 18.2 Stakeholders and Concerns

Examples:

| Stakeholder | Concern |
|---|---|
| Product | functional evolution |
| Developer | boundaries and dependencies |
| SRE | reliability and observability |
| Security | trust boundaries and threats |
| DPO | personal data |
| Leadership | costs and risks |

No single diagram can address all these questions.

## 18.3 C4 Model

C4 defines four structural zoom levels:

1. **System Context**;
2. **Container**;
3. **Component**;
4. **Code**.

The Code level is optional and often generated on demand.

### 18.3.1 System Context

```mermaid
flowchart LR
    user[Utilisateur]
    system[Système de bibliothèque]
    payment[Système de paiement externe]
    user -->|utilise| system
    system -->|paiement| payment
```

Objective: show the system in its environment.

### 18.3.2 Container

In C4, a "container" is **not necessarily a Docker container**. It is an executable/deployable application or data store: web application, API, database, mobile app, etc.

```mermaid
flowchart LR
    user[Utilisateur]
    web[SPA Web]
    api[API]
    db[(PostgreSQL)]
    user --> web
    web -->|HTTPS/JSON| api
    api -->|SQL| db
```

### 18.3.3 Component

The Component level details a container when it actually adds value.

### 18.3.4 Additional Diagrams

C4 also offers:

- System Landscape;
- Dynamic;
- Deployment.

## 18.4 UML

UML remains useful when precise notation is required:

- sequence;
- state;
- activity;
- classes;
- deployment.

Do not produce an exhaustive class diagram of 500 classes if no one can read it.

## 18.5 Mermaid

See [[Mermaid pour Obsidian]].

Advantages:

- text versioned in Git;
- diffs;
- Markdown integration;
- automation.

## 18.6 PlantUML

PlantUML offers a wide variety of diagrams and integrates well with documentation repositories.

## 18.7 D2 and Other Tools

D2, Structurizr, Graphviz, or specialized modeling tools may be preferable depending on needs.

The principle remains: **diagram as code when it adds maintenance value**.

## 18.8 arc42

arc42 proposes a documentation structure including:

- objectives and context;
- constraints;
- solution strategy;
- building block view;
- runtime view;
- deployment view;
- cross-cutting concepts;
- decisions;
- risks;
- glossary.

C4 and arc42 are complementary: C4 provides visual views, while arc42 offers a documentation structure.

## 18.9 Recommended Repository Structure

```text
docs/
├── architecture/
│   ├── README.md
│   ├── context.md
│   ├── containers.md
│   ├── runtime.md
│   ├── deployment.md
│   ├── data.md
│   ├── security.md
│   ├── quality.md
│   ├── risks.md
│   └── adr/
│       ├── 0001-record-architecture-decisions.md
│       └── 0002-use-postgresql.md
├── runbooks/
└── api/
```

## 18.10 Living Documentation

A useful documentation must be:

- close to the code;
- versioned;
- reviewed;
- dated;
- testable when possible;
- linked to ADRs;
- removed when it becomes outdated.

> [!tip]
> A short, accurate, and maintained documentation is better than an outdated, exhaustive UML folder.

---

# 19. Architecture Evaluation and Reviews

## 19.1 Architecture Review

A review should seek **risks**, not distribute aesthetic scores.

Questions:

- what are the priority qualities?
- where are the single points of failure?
- which data is critical?
- which dependencies are irreversible?
- how is restoration performed?
- how is observation handled?
- which parts are difficult to change?

## 19.2 ATAM — General Idea

The Architecture Tradeoff Analysis Method focuses on:

- quality scenarios;
- decisions;
- critical points;
- trade-offs;
- risks.

This mindset can be adopted without implementing a full ceremony.

## 19.3 Risk storming

From an architecture diagram:

1. identify critical zones;
2. assign probability;
3. assign impact;
4. discuss mitigations.

## 19.4 Architectural testing

Examples:

- contract tests;
- resilience tests;
- load tests;
- recovery tests;
- dependency architecture tests;
- migration tests;
- security tests.

## 19.5 Chaos engineering

Chaos engineering involves verifying resilience hypotheses through controlled experiments.

Examples:

- kill an instance;
- add latency;
- cut a dependency;
- saturate a resource.

Never without safeguards, observability, and the ability to stop.

---

# 20. Evolution, debt, and modernization

## 20.1 Architecture evolves

An architecture must change with:

- the business;
- the load;
- the team;
- the risks;
- the regulations;
- the technologies.

A reasonable decision in 2023 may be inadequate in 2028.

## 20.2 Technical debt

Not all debt is bad. Debt that is **conscious, measured, and repayable** can be an economic trade-off.

Problem: invisible debt with no owner.

## 20.3 Architectural debt

Examples:

- cycles between modules;
- shared base preventing autonomy;
- undocumented proprietary protocol;
- obsolete dependency at the core of the system;
- lack of observability;
- secrets scattered everywhere.

## 20.4 Measuring debt

Indicators:

- time required to deliver a change;
- frequency of coordinated deployments;
- incidents caused by the same root cause;
- number of components impacted by a change;
- circular dependencies;
- age of critical dependencies.

## 20.5 Strangler and incremental migration

Prefer progressive migration:

```text
Ancien système
   │
   ├── fonctionnalité A
   ├── fonctionnalité B ---> Nouveau module B
   └── fonctionnalité C
```

over a full rewrite when business risk is high.

## 20.6 Branch by abstraction

To replace a dependency:

1. introduce an abstraction;
2. route the old behavior through it;
3. add the new implementation;
4. gradually switch;
5. remove the old.

## 20.7 Full rewrite

A full rewrite can be justified, but it often loses:

- years of business fixes;
- edge cases;
- operational understanding.

It must be motivated by objective constraints and a transition plan.

---

# 21. Team organization and architecture

## 21.1 Conway's law

The communication structure of an organization often influences the software structure.

If five teams must modify the same module for every feature, the problem may not be purely technical.

## 21.2 Ownership

For each capability:

- who decides?
- who operates?
- who responds to incidents?
- who can modify?

A component "owned by everyone" is often owned by no one.

## 21.3 Team Topologies — useful concepts

An organization can distinguish between:

- business flow-oriented teams;
- platform team;
- enabling team;
- complex subsystem team.

These categories are thinking tools, not a universal org chart.

## 21.4 Centralized vs federated architecture

### Centralized

Advantages: consistency.

Risks: bottleneck.

### Federated

Advantages: autonomy.

Risks: duplication and fragmentation.

A common approach:

- common principles;
- minimal standards;
- local decisions within boundaries;
- review only for cross-cutting decisions.

## 21.5 Golden paths

A platform can provide recommended paths:

```text
Créer API
 -> template
 -> CI
 -> observabilité
 -> sécurité
 -> déploiement
```

The *golden path* must remain useful and flexible enough for legitimate cases.

---

# 22. Architectures for AI and agent systems

## 22.1 A model is not the whole system

Architecture of an LLM application:

```text
Utilisateur
   │
API / Orchestrateur
   ├──> Modèle
   ├──> RAG
   ├──> Outils
   ├──> Mémoire
   └──> Policy / Guardrails
```

See [[LLM]] and [[RAG]].

## 22.2 RAG

A RAG system typically comprises:

```text
Ingestion -> parsing -> chunks -> embeddings -> index
                                      │
Question -> retrieval -> context -> LLM -> réponse
```

Architectural decisions:

- single source of truth;
- freshness;
- access rights;
- indexing;
- citations;
- observability;
- data deletion.

## 22.3 Agents and tools

An agent capable of calling tools must be treated as a **controlled-privilege non-deterministic component**.

Principles:

- tool allowlist;
- parameter validation;
- least privilege;
- human confirmation for sensitive actions;
- logging;
- budgets;
- timeout;
- sandbox.

## 22.4 Prompt injection

External data may contain hostile instructions.

```text
Page Web -> RAG -> LLM -> outil interne
```

Separation must be maintained between:

- data;
- system instructions;
- policies;
- effective tool authorization.

## 22.5 Model gateway

A model gateway can centralize:

- routing;
- quotas;
- logging;
- fallback;
- secret masking;
- data policy;
- provider selection.

It can also become a single point of failure and must be designed accordingly.

## 22.6 Continuous evaluation

For AI, fitness functions may include:

- response quality;
- hallucinations;
- retrieval accuracy;
- latency;
- cost per request;
- invalid tool call rate;
- security.

---

# 23. Full case study: digital library platform

## 23.1 Context

We need to create a platform enabling:

- document search;
- digital lending;
- account management;
- optional service payments;
- notifications;
- administration.

Constraints:

- 6 developers;
- 50,000 users;
- personal data subject to GDPR;
- target availability 99.9%;
- limited operational budget.

## 23.2 First decision: modular monolith

Choice:

```text
Application
├── identity
├── catalogue
├── lending
├── billing
└── notification
```

Why not start with 5 microservices?

- small team;
- moderate load;
- many local transactions;
- need for speed;
- limited deployment autonomy.

## 23.3 Boundaries

```mermaid
flowchart LR
    U[Utilisateur]
    UI[Application Web]
    API[Monolithe modulaire]
    DB[(PostgreSQL)]
    OBJ[(Object Storage)]
    PAY[Paiement externe]
    MAIL[Email externe]

    U --> UI
    UI -->|HTTPS| API
    API --> DB
    API --> OBJ
    API -->|HTTPS| PAY
    API -->|HTTPS| MAIL
```

## 23.4 Data

Each module logically owns its tables:

```text
identity.*
catalogue.*
lending.*
billing.*
```

Modules do not directly query another module's internal tables.

## 23.5 Internal events

```text
LoanCreated
PaymentConfirmed
LoanExpired
```

Events initially remain **in-process**, allowing a simple model to be maintained.

## 23.6 Future extraction

If `notification` becomes heavy:

1. stabilize its contract;
2. add outbox;
3. move to a worker;
4. introduce broker if necessary;
5. measure before/after.

## 23.7 Quality attributes

| Quality | Decision |
|---|---|
| Maintainability | explicit business modules |
| Performance | local calls for core |
| Security | OIDC, least privilege |
| Resilience | timeout/retry on external providers |
| Observability | traces + logs + metrics |
| Flexibility | ports on payment and storage |
| Cost | single main deployment platform |

## 23.8 Essential ADRs

- ADR-001: modular monolith;
- ADR-002: PostgreSQL as single source of truth;
- ADR-003: OIDC for identity;
- ADR-004: object storage for files;
- ADR-005: internal events + outbox for extraction.

## 23.9 SLO

```text
Disponibilité API : 99,9 % / mois
p95 recherche : < 400 ms
p95 création prêt : < 700 ms
RPO : 15 min
RTO : 60 min
```

## 23.10 When to move to microservices?

Only if evidence appears:

- need for independent scaling;
- separate team;
- incompatible deployment frequency;
- isolation requirements;
- justified operational need.

---

# 24. Practical exercises and final project

## Lab 1 — Map an existing system

Objective: produce:

- actors;
- external systems;
- System Context;
- main risks.

Deliverable: `context.md` + Mermaid diagram.

## Lab 2 — Quality scenarios

Write at least 8 measurable scenarios covering:

- performance;
- security;
- reliability;
- maintainability;
- flexibility.

## Lab 3 — ADR

Take a real decision and write:

- context;
- alternatives;
- decision;
- consequences;
- re-evaluation criteria.

## Lab 4 — Modular monolith

Create four business modules and automatically verify the absence of forbidden dependencies.

## Lab 5 — Hexagonal Architecture

Implement:

- a use case;
- a repository port;
- a memory adapter;
- an SQL adapter;
- tests without a real database.

## Lab 6 — Event-driven

Design:

```text
OrderCreated -> Billing
             -> Stock
             -> Notification
```

Define:

- schema;
- idempotence;
- retry;
- dead-letter strategy;
- observability.

## Lab 7 — Outbox

Simulate the following failure:

```text
DB COMMIT OK
Broker DOWN
```

Then fix it using the Outbox pattern.

## Lab 8 — Resilience

On an API calling an external service:

- timeout;
- retry with backoff/jitter;
- circuit breaker;
- metrics.

## Lab 9 — Threat modeling

From a diagram:

- identify trust boundaries;
- sensitive data;
- threats;
- controls;
- residual risks.

## Lab 10 — Observability

Instrument a distributed flow with:

- trace ID;
- structured logs;
- RED metrics;
- minimal dashboard.

## Lab 11 — Architecture Review

Analyze a given architecture and provide:

- 5 risks;
- 3 sensitive points;
- 3 trade-offs;
- 5 unresolved questions;
- prioritized recommendations.

## Lab 12 — Incremental Modernization

Starting from an old monolith:

1. map;
2. identify a business boundary;
3. introduce an abstraction;
4. migrate with Strangler;
5. preserve compatibility;
6. measure effects.

# Final Project — Design and Defend an Architecture

## Context

Design a multi-user SaaS platform with:

- web application;
- API;
- asynchronous tasks;
- payments;
- file storage;
- notifications;
- authentication;
- personal data;
- automated deployment.

## Deliverables

### 1. Context

- business objectives;
- constraints;
- stakeholders;
- risks.

### 2. Quality Attributes

At least 10 measurable scenarios.

### 3. C4

- System Context;
- Container;
- Deployment;
- Component only if useful.

### 4. ADR

At least 5 structural decisions.

### 5. Data

- truth sources;
- ownership;
- backup;
- RPO/RTO;
- GDPR compliance.

### 6. Resilience

- timeouts;
- retries;
- degradation;
- SLO;
- recovery.

### 7. Security

- trust boundaries;
- identity;
- secrets;
- encryption;
- audit.

### 8. Observability

- logs;
- metrics;
- traces;
- alerts;
- runbooks.

### 9. Delivery

- CI/CD;
- artifacts;
- SBOM;
- rollback;
- deployment strategy.

### 10. Defense

Present trade-offs and answer the question:

> What would make you change this architecture in six months?

---

# Architecture Checklist

## Context

- [ ] The business problem is understood.
- [ ] Stakeholders are identified.
- [ ] Constraints are documented.
- [ ] Assumptions are explicit.

## Quality

- [ ] Priority qualities are ranked.
- [ ] They have measurable scenarios.
- [ ] Trade-offs are documented.

## Structure

- [ ] Boundaries are explicit.
- [ ] Data ownership is clear.
- [ ] Dependencies are oriented.
- [ ] Important cycles are avoided.

## Distribution

- [ ] Every remote call has a timeout.
- [ ] Retries are justified and bounded.
- [ ] Idempotence is handled.
- [ ] Partial failures are anticipated.

## Security

- [ ] Trust boundaries are identified.
- [ ] Secrets are managed outside code.
- [ ] Least privilege is applied.
- [ ] Personal data is mapped.

## Resilience

- [ ] SLI/SLO defined.
- [ ] RTO/RPO defined.
- [ ] Backups are tested.
- [ ] Rollback is possible.

## Observability

- [ ] Structured logs.
- [ ] Useful metrics.
- [ ] Traces for distributed flows.
- [ ] Correlation/trace ID.
- [ ] Runbooks for critical incidents.

## Documentation

- [ ] System Context up to date.
- [ ] Container diagram up to date.
- [ ] ADR for structural decisions.
- [ ] Diagrams readable and versioned.
- [ ] Documentation close to code.

## Evolution

- [ ] Architectural debt is visible.
- [ ] Decisions have evaluation criteria.
- [ ] Migrations are incremental where possible.
- [ ] Fitness functions protect important invariants.

---

# Glossary

**ADR** : Architecture Decision Record.

**Aggregate** : transactional consistency boundary in DDD.

**Bounded Context** : boundary within which a business model makes coherent sense.

**C4** : level-based visualization model (Context, Container, Component, and Code).

**CQRS** : conceptual separation between commands and queries.

**Coupling** : level of dependency between elements.

**Cohesion** : degree to which elements of a module belong to a common responsibility.

**Event Sourcing** : storing the history of events as the source of truth.

**Fitness Function** : check verifying that an architectural property remains true.

**Idempotence** : property allowing an operation to be repeated without multiplying its effect beyond what is defined.

**RPO** : maximum acceptable data loss expressed in time.

**RTO** : maximum acceptable duration before service restoration.

**Saga** : coordination of distributed business transactions with steps and compensations.

**SLI** : observed service level indicator.

**SLO** : service level objective.

**Trust Boundary** : boundary where the trust level changes and controls are required.

---

# References

## Standards and Models

- ISO/IEC/IEEE 42010:2022 — *Software, systems and enterprise — Architecture description* : https://www.iso.org/standard/74393.html
- ISO/IEC 25010:2023 — *SQuaRE — Product quality model* : https://www.iso.org/standard/78176.html
- C4 Model : https://c4model.com/
- arc42 : https://arc42.org/

## Observability and Supply Chain

- OpenTelemetry — Observability concepts : https://opentelemetry.io/docs/concepts/observability-primer/
- SLSA 1.2 : https://slsa.dev/spec/v1.2/

## Related Notes

- [[Design patterns]]
- [[Principes SOLID en COO]]
- [[Docker]]
- [[HTTP]]
- [[Les protocoles de communications]]
- [[Sécurité avancée sous Linux]]
- [[RGPD]]
- [[OAuth OpenID]]
- [[Mermaid pour Obsidian]]
- [[LLM]]
- [[RAG]]

---

# Conclusion

Software architecture is less about knowing a list of styles than about knowing how to **reason under constraints**.

A good architectural approach is capable of answering six questions:

1. **Which qualities truly matter?**
2. **Where are the boundaries?**
3. **Which decisions are costly to reverse?**
4. **What trade-offs have we accepted?**
5. **How do we know the architecture works in production?**
6. **How can it evolve without constant rewrites?**

The best result is generally neither "all monolith" nor "all microservices," neither "all synchronous" nor "all event-driven." It is an architecture simple enough for the current problem, structured enough to preserve its qualities, and observable enough to allow future decisions to be based on facts.
