---
schema_version: 1
uid: 01M02EX5BS91XFF0A6NZDEGGV1
titre: Mermaid for Obsidian
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- obsidian
- diagrammes
- mermaid
- modelisation
resume: 'Complete course on Mermaid in Obsidian: syntax, flowcharts, sequences, class diagrams, states, ER, Gantt, GitGraph, mindmaps, recent charts, themes, accessibility, internal links, security, version compatibility, and best practices.'
niveau: intermediaire
prerequis:
- '[[Obsidian]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-28
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BSZGMQZQQQDBSY3XTH
empreinte_source: 9b48f5b9728410f8283332681dc1feea
---

# Mermaid for Obsidian

> [!abstract] Objective
> Describe versionable text-based diagrams directly within an Obsidian note: master common syntax and main types (flowchart, sequence, classes, states, ER, Gantt, GitGraph, mindmap, charts), configure themes and accessibility, link diagrams to the vault without breaking backlinks, understand security and version limitations of embedded Mermaid, and choose between Mermaid, Canvas, Excalidraw, and PlantUML.

See also: [[Obsidian]], [[Excalidraw]], [[PlantUML pour Obsidian]], [[MindMap sous Obsidian]], [[Outils de modélisation textuels]].

**Mermaid** is a text-based language for describing diagrams that are then rendered as SVG. It is particularly well-suited for Markdown notes because the **diagram source remains versionable text**, diffable with Git, searchable, and modifiable without proprietary drawing software.

In Obsidian, a Mermaid diagram is typically written directly within a note inside a `mermaid` code block.

> [!important]
> Mermaid and Obsidian evolve independently. A syntax available in the latest Mermaid version is not necessarily immediately available in the Mermaid version embedded in Obsidian.

As of August 29, 2026:

- Upstream Mermaid is on branch **11.x**;
- **Mermaid 11.17.2** is the current upstream version, released on August 27, 2026;
- Obsidian 1.13 has integrated **Mermaid 11.13.0**;
- Obsidian 1.13 has also enhanced security: Mermaid block rendering in a vault must be explicitly enabled.

This discrepancy is important for the most recent diagram types.

## Table of Contents

1. Why use Mermaid in Obsidian
2. Mermaid, Markdown, and Obsidian
3. First diagram
4. Common syntax
5. Flowcharts
6. Sequence diagrams
7. Class diagrams
8. State diagrams
9. Entity-relationship diagrams
10. Gantt
11. GitGraph
12. Mindmaps and timelines
13. Journey, requirement, pie, and quadrant diagrams
14. XY, Sankey, and quantitative charts
15. Block, packet, architecture, and Kanban
16. Recent diagram types and Obsidian compatibility
17. Styling, classes, and themes
18. Modern configuration with Mermaid frontmatter
19. Accessibility
20. Links in Obsidian
21. Security
22. Organizing an Obsidian vault
23. Maintainable diagrams
24. Debugging
25. Export and automation
26. Choosing Mermaid, Canvas, Excalidraw, or PlantUML
27. Hands-on exercises
28. Final project
29. Checklist
30. Resources

# 1. Why Use Mermaid in Obsidian

## 1.1 Diagram as Code

Mermaid follows the **diagram as code** principle: the visual representation is generated from a declarative text.

Example:

````markdown
```mermaid
flowchart LR
    A[Idée] --> B[Code]
    B --> C[Test]
    C --> D[Documentation]
```
````

Advantages:

- Readable Git history;
- Easier conflict resolution than with binary files;
- Simple copy-paste;
- Text searchability;
- Automatable generation;
- Consistency with Markdown notes;
- Easy to modify with an editor or AI agent;
- Vector SVG rendering.

## 1.2 Mermaid Is Not a Freehand Drawing Tool

Mermaid excels when **logical structure** matters more than exact object placement.

It is less suitable when you want to:

- Manually position each element pixel by pixel;
- Draw freely;
- Create a diagram rich in visual annotations;
- Compose a highly graphical conceptual map.

In these cases, [[Excalidraw]] or Canvas may be more practical.

## 1.3 Separate Content from Presentation

A good practice is to describe:

```text
les entités + les relations
```

and let Mermaid handle most of the positioning.

Avoid turning Mermaid code into a series of positioning hacks that make the diagram difficult to maintain.

# 2. Mermaid, Markdown, and Obsidian

## 2.1 Mermaid Is Built into Obsidian

It is normally not necessary to install a community plugin to display basic Mermaid diagrams.

A Mermaid block is written as:

````markdown
```mermaid
flowchart LR
    A --> B
```
````

Obsidian then passes the content to the integrated Mermaid library and displays the resulting SVG.

## 2.2 Security Change in Obsidian 1.13

Older versions of Obsidian directly rendered Mermaid blocks. Since Obsidian 1.13, a **vault must explicitly allow Mermaid rendering**.

When a vault containing a Mermaid block is opened, Obsidian may display a confirmation banner.

> [!warning]
> The old advice to look for a toggle named `Mermaid diagram and flowchart rendering` in the editor settings is no longer a reliable description of the current interface.

This change aims to reduce risks when a untrusted vault contains specially crafted Mermaid content.

## 2.3 Embedded Version

Obsidian does not automatically use the latest npm version of Mermaid.

Thus:

```text
Mermaid upstream
       ↓
version choisie par Obsidian
       ↓
fonctionnalités réellement disponibles dans le coffre
```

To find the actually embedded version, the simplest way is to ask Mermaid itself: a block reduced to the word `info` displays the version number in the note.

````markdown
```mermaid
info
```
````

Before using a syntax recently announced in the Mermaid documentation, it is necessary to:

1. check the Mermaid version embedded in Obsidian;
2. test the diagram in Obsidian;
3. plan a fallback syntax if the note must be portable.

## 2.4 Live Preview and Reading View

A Mermaid block can be rendered in:

- **Live Preview**;
- **Reading View**.

During editing, Obsidian may temporarily display the code instead of the SVG to allow modification.

# 3. First Diagram

## 3.1 Minimal Flowchart

```mermaid
flowchart LR
    A[Commencer] --> B{Le test passe ?}
    B -->|Oui| C[Terminer]
    B -->|Non| D[Corriger]
    D --> B
```

Source:

````markdown
```mermaid
flowchart LR
    A[Commencer] --> B{Le test passe ?}
    B -->|Oui| C[Terminer]
    B -->|Non| D[Corriger]
    D --> B
```
````

## 3.2 `flowchart` Instead of `graph`

Both forms have been historically accepted:

```text
graph TD
```

and:

```text
flowchart TD
```

For a new course or a new diagram, **`flowchart` is generally more explicit**.

## 3.3 Orientation

Common orientations are:

| Code | Direction |
|---|---|
| `TB` | top to bottom |
| `TD` | top to bottom |
| `BT` | bottom to top |
| `LR` | left to right |
| `RL` | right to left |

Example:

```mermaid
flowchart TB
    Client --> API
    API --> Database[(Base de données)]
```

# 4. Common Syntax

## 4.1 Identifier and Label

In:

```text
api[API publique]
```

- `api` is the technical identifier;
- `API publique` (“Public API”) is the text displayed.

It is better to use stable identifiers:

```text
api
worker
postgres
queue
```

rather than:

```text
A
B
C
D
```

when the diagram becomes important.

## 4.2 Comments

Mermaid uses `%%`:

```mermaid
flowchart LR
    %% Flux principal
    client --> api
    api --> db[(PostgreSQL)]
```

Comments are particularly useful in long diagrams.

## 4.3 Semicolon

The semicolon has long been very common in Mermaid examples:

```text
A --> B;
```

It is generally not necessary:

```text
A --> B
```

A style without semicolons is often more readable in Markdown.

## 4.4 Text Containing Special Characters

When the label becomes complex, use quotes:

```mermaid
flowchart LR
    A["API /v1/users"] --> B["Réponse 200 OK"]
```

## 4.5 Markdown in Labels

Modern Mermaid versions support **Markdown Strings** in several contexts.

However, the exact support may depend on the diagram type and the version embedded by Obsidian.

For notes intended to be highly portable, prefer simple labels.

# 5. Flowcharts

Flowcharts are the most versatile Mermaid diagrams.

## 5.1 Common Shapes

```mermaid
flowchart LR
    A[Rectangle]
    B(Arrondi)
    C([Stadium])
    D{Décision}
    E[(Base de données)]
    F((Cercle))

    A --> B --> C --> D --> E --> F
```

## 5.2 Link Types

```mermaid
flowchart LR
    A --> B
    B --- C
    C -.-> D
    D ==> E
```

Text can be added:

```mermaid
flowchart LR
    Client -->|HTTPS| API
    API -->|SQL| DB[(PostgreSQL)]
```

## 5.3 Multiple Relationships

```mermaid
flowchart LR
    API --> PostgreSQL[(PostgreSQL)]
    API --> Redis[(Redis)]
    API --> S3[(Object storage)]
```

A compact syntax exists, for example:

```text
A --> B & C
```

but it is advisable to avoid over-compacting at the expense of source code readability.

## 5.4 Subgraphs

```mermaid
flowchart LR
    subgraph Internet
        Client[Client]
    end

    subgraph DMZ
        Proxy[Reverse proxy]
    end

    subgraph Backend
        API[API]
        DB[(PostgreSQL)]
    end

    Client --> Proxy --> API --> DB
```

`subgraph` elements are useful for:

- network zones;
- architecture layers;
- teams;
- subsystems;
- workflow phases.

## 5.5 Classes

```mermaid
flowchart LR
    client[Client] --> api[API]
    api --> db[(DB)]

    classDef external fill:#eee,stroke:#777
    classDef service fill:#eef,stroke:#446
    classDef storage fill:#efe,stroke:#464

    class client external
    class api service
    class db storage
```

> [!note]
> Hard-coded colors may be poor in dark mode. For an Obsidian vault shared between light and dark themes, limit strong customizations or test them in both modes.

## 5.6 Point Style

```text
style api stroke-width:3px
```

For large diagrams, prefer `classDef` over accumulating `style`.

## 5.7 Edge Identifiers

Modern Mermaid allows assigning an identifier to an edge:

```mermaid
flowchart LR
    A e1@--> B
```

This enables targeting specific style or animation features in versions that support them.

For documents intended for Obsidian, be cautious with very recent features: they may depend on the embedded Mermaid version.

## 5.8 Application Architecture Diagram

```mermaid
flowchart LR
    browser[Browser]
    proxy[Reverse proxy]
    api[API Python]
    queue[(Queue)]
    worker[Worker]
    db[(PostgreSQL)]

    browser -->|HTTPS| proxy
    proxy --> api
    api --> db
    api --> queue
    queue --> worker
    worker --> db
```

This type of diagram is often more portable than the newer `architecture-beta` diagram.

# 6. Sequence Diagrams

Sequence diagrams describe interactions **over time**.

## 6.1 Simple Example

```mermaid
sequenceDiagram
    actor User as Utilisateur
    participant Browser as Navigateur
    participant API
    participant DB as PostgreSQL

    User->>Browser: Ouvre la page
    Browser->>API: GET /profile
    API->>DB: SELECT ...
    DB-->>API: Ligne utilisateur
    API-->>Browser: 200 JSON
    Browser-->>User: Affiche le profil
```

## 6.2 Arrows

Notable examples include:

```text
->>
-->>
-x
--x
```

The distinction can express call, response, or destruction depending on the context.

## 6.3 Activation

```mermaid
sequenceDiagram
    participant Client
    participant API

    Client->>+API: Requête
    API->>API: Validation
    API-->>-Client: Réponse
```

## 6.4 `alt`, `opt`, `loop`, and `par`

```mermaid
sequenceDiagram
    actor User
    participant API

    User->>API: Login

    alt Identifiants valides
        API-->>User: Token
    else Invalides
        API-->>User: 401
    end
```

Loop:

```mermaid
sequenceDiagram
    participant Worker
    participant Queue

    loop Tant que des messages sont disponibles
        Worker->>Queue: Demande un message
        Queue-->>Worker: Message
    end
```

## 6.5 Numbering

```mermaid
sequenceDiagram
    autonumber
    Client->>API: Requête
    API->>DB: Lecture
    DB-->>API: Résultat
    API-->>Client: Réponse
```

## 6.6 When to Use a Sequence Diagram

Highly useful for:

- OAuth/OIDC;
- HTTP calls;
- RPC;
- transactions;
- asynchronous exchanges;
- distributed events;
- authentication processes;
- network protocols.

See also [[HTTP]] and [[OAuth OpenID]].

# 7. Class Diagrams

## 7.1 Example

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +login()
    }

    class Order {
        +UUID id
        +Decimal total
        +pay()
    }

    User "1" --> "0..*" Order : passe
```

## 7.2 Relationships

You can represent:

- inheritance;
- composition;
- aggregation;
- association;
- dependency;
- cardinalities.

Example:

```mermaid
classDiagram
    Animal <|-- Dog
    Car *-- Engine
    Team o-- Player
    Service ..> Repository
```

## 7.3 Limitations

Mermaid is convenient for a lightweight UML view.

For full formal UML modeling with generation or model engineering, use the detailed tools mentioned in [[UML Ecore EMF Plantuml QVT Mermaid PyEcore]] instead.

# 8. State Diagrams

## 8.1 Modern Syntax

Prefer:

```text
stateDiagram-v2
```

Example:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review : submit
    Review --> Published : approve
    Review --> Draft : reject
    Published --> Archived
    Archived --> [*]
```

## 8.2 Composite States

```mermaid
stateDiagram-v2
    [*] --> Active

    state Active {
        [*] --> Idle
        Idle --> Running
        Running --> Idle
    }

    Active --> [*]
```

## 8.3 Usage

State diagrams are suitable for:

- business workflows;
- state machines;
- order status;
- ticket lifecycle;
- protocols;
- automata.

# 9. Entity-Relationship Diagrams

The `erDiagram` type is useful for explaining a relational data model.

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    PRODUCT ||--o{ ORDER_LINE : appears_in

    USER {
        uuid id PK
        string email UK
    }

    ORDER {
        uuid id PK
        datetime created_at
    }

    PRODUCT {
        uuid id PK
        string name
        decimal price
    }
```

## 9.1 Cardinalities

Mermaid uses a notation close to Crow's Foot.

Conceptual examples:

```text
||--||   exactement un vers exactement un
||--o{   un vers zéro ou plusieurs
}o--o{   zéro ou plusieurs vers zéro ou plusieurs
```

## 9.2 Caution

A Mermaid ER diagram is a **documentation**, not a database migration.

It does not replace:

- SQL;
- Alembic;
- Django migrations;
- Prisma migrations;
- an executable ORM model.

# 10. Gantt Charts

Gantt charts represent a schedule.

```mermaid
gantt
    title Migration d'une application
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Préparation
    Audit             :done, audit, 2026-09-01, 3d
    Plan de migration :plan, after audit, 2d

    section Migration
    Développement     :dev, after plan, 7d
    Tests             :test, after dev, 4d
    Déploiement       :milestone, deploy, after test, 0d
```

## 10.1 Task Identifiers

Assigning identifiers:

```text
audit
plan
dev
test
```

allows using:

```text
after audit
```

and avoids duplicating dates.

## 10.2 States

Notable examples include:

```text
done
active
crit
milestone
```

## 10.3 Limitation

Mermaid Gantt is excellent for light documentation, but does not replace a full project management tool with resources, workload, costs, and complex dependencies.

# 11. GitGraph

GitGraph allows illustrating a repository's history.

```mermaid
gitGraph
    commit id: "Initial"
    branch feature
    checkout feature
    commit id: "Fonctionnalité"
    checkout main
    commit id: "Correctif"
    merge feature
    commit id: "Release"
```

Very useful in the course [[git]] to explain:

- branches;
- merge;
- conceptual cherry-pick;
- Git Flow or trunk-based strategies.

> [!warning]
> A Mermaid GitGraph is a pedagogical representation. It does not automatically read the actual repository history.

# 12. Mindmaps and Timelines

## 12.1 Mindmap

```mermaid
mindmap
  root((Sécurité))
    Prévention
      Mises à jour
      Moindre privilège
      Segmentation
    Détection
      Logs
      Alertes
    Réponse
      Containment
      Recovery
```

A Mermaid mindmap is suitable for a relatively simple tree structure.

For a free-form and highly interactive map, Canvas or Excalidraw may be preferable.

## 12.2 Timeline

```mermaid
timeline
    title Évolution du Web
    1989 : Proposition du World Wide Web
    1991 : Premier site Web
    1995 : JavaScript
    2015 : HTTP/2
    2022 : HTTP/3
```

The timeline diagram is useful in historical courses.

# 13. Journey, Requirement, Pie, and Quadrant Diagrams

## 13.1 User Journey

```mermaid
journey
    title Inscription à une application
    section Découverte
      Ouvrir le site: 5: Utilisateur
      Comprendre l'offre: 4: Utilisateur
    section Inscription
      Remplir le formulaire: 3: Utilisateur
      Vérifier l'email: 2: Utilisateur
    section Première utilisation
      Créer un projet: 4: Utilisateur
```

The score allows visualizing relative quality or satisfaction.

## 13.2 Requirement Diagram

```mermaid
requirementDiagram
    requirement auth {
        id: "REQ-001"
        text: "L'utilisateur doit être authentifié"
        risk: high
        verifymethod: test
    }

    element api {
        type: service
    }

    api - satisfies -> auth
```

Useful for lightweight traceability between requirements and components.

> [!tip]
> An `id` containing a hyphen (`REQ-001`) or a `text` containing an apostrophe must be placed in quotes, otherwise the Mermaid parser rejects the diagram; without quotes, only simple identifiers like `1` or `1.2` are accepted.

## 13.3 Pie chart

```mermaid
pie showData
    title Répartition des tests
    "Unitaires" : 65
    "Intégration" : 25
    "End-to-end" : 10
```

## 13.4 Quadrant

```mermaid
quadrantChart
    title Priorisation
    x-axis Faible effort --> Fort effort
    y-axis Faible impact --> Fort impact
    quadrant-1 Planifier
    quadrant-2 Quick wins
    quadrant-3 Eviter
    quadrant-4 Reevaluer
    Documentation: [0.2, 0.8]
    Refonte totale: [0.9, 0.7]
    Micro-optimisation: [0.7, 0.2]
```

> [!warning]
> In Mermaid 11.13 (Obsidian 1.13), the quadrant parser rejects a quadrant label starting with an accented uppercase letter (`À planifier`); the error disappears in 11.17. Avoid accents in these short labels, or verify the rendering in the target vault.

# 14. XY, Sankey, and quantitative diagrams

## 14.1 XY Chart

Modern versions of Mermaid allow generating XY charts.

```mermaid
xychart-beta
    title "Temps de réponse"
    x-axis [1, 2, 3, 4, 5]
    y-axis "ms" 0 --> 500
    line [120, 135, 180, 210, 190]
```

This type is useful for a small visualization directly within a note.

For statistical or scientific analysis, a figure produced by Python/Matplotlib is often more appropriate.

## 14.2 Sankey

```mermaid
sankey-beta
Client,API,100
API,Cache,35
API,Database,65
Database,Reponse,65
Cache,Reponse,35
```

A Sankey diagram visualizes **weighted flows**.

> [!warning]
> Two verified pitfalls with Mermaid 11.13 and 11.17: the keyword remains `sankey-beta` (`sankey` alone is accepted, but the type is still marked as beta), and the CSV parser **rejects accented characters** in labels — write `Reponse`, not `Réponse`, or switch to a `flowchart` if accents are essential.

Its syntax resembles a three-column CSV:

```text
source,cible,valeur
```

> [!note]
> Some recent diagrams still retain a `-beta` suffix. Their syntax may still evolve.

# 15. Block, packet, architecture, and Kanban diagrams

These diagram types are newer than Mermaid's historical diagrams. They are very useful but require checking compatibility with the version embedded in Obsidian.

## 15.1 Block Diagram

Block diagrams allow composing an architecture using blocks with more structural control than a simple flowchart.

Prefer this when a grid/block organization makes the architecture clearer.

## 15.2 Packet Diagram

A packet diagram is particularly useful in a networking course.

```mermaid
packet
    0-15: "Source Port"
    16-31: "Destination Port"
    32-63: "Sequence Number"
    64-95: "Acknowledgment Number"
```

In recent versions, Mermaid also allows a syntax with relative field sizes:

```text
+16: "Source Port"
+16: "Destination Port"
```

This diagram is relevant with [[Les protocoles de communications]] and [[HTTP]].

## 15.3 Architecture Diagram

```mermaid
architecture-beta
    group backend(cloud)[Backend]

    service api(server)[API] in backend
    service db(database)[Database] in backend
    service disk(disk)[Storage] in backend

    api:R -- L:db
    api:B -- T:disk
```

It is designed to represent services and resources, particularly cloud or CI/CD.

> [!tip]
> If `architecture-beta` is not recognized in the Obsidian version used, recreate the diagram using `flowchart` + `subgraph` for a highly portable solution.

## 15.4 Kanban

Recent Mermaid versions also offer a Kanban diagram.

Conceptual example:

```text
kanban
  todo[À faire]
    t1[Écrire le cours]
  doing[En cours]
    t2[Relire]
  done[Terminé]
    t3[Créer le plan]
```

> [!warning]
> This type belongs to syntaxes whose availability depends heavily on the embedded version. Always test it in Obsidian before adopting it in a vault that must be portable.

# 16. Recent diagram types and Obsidian compatibility

Mermaid 11.x evolves rapidly. The upstream documentation now lists numerous types, including:

- Flowchart;
- Swimlanes;
- Sequence;
- Class;
- State;
- ER;
- User Journey;
- Gantt;
- Pie;
- Quadrant;
- Requirement;
- GitGraph;
- C4;
- Mindmap;
- Timeline;
- ZenUML;
- Sankey;
- XY;
- Block;
- Packet;
- Kanban;
- Architecture;
- Radar;
- Event Modeling;
- Treemap;
- Venn;
- Ishikawa;
- Wardley;
- Cynefin;
- TreeView.

Not all are necessarily available in **the Mermaid version embedded in the installed Obsidian**.

## 16.1 Compatibility rule

The table below was compiled by submitting each type to the Mermaid parser **11.13.0** (version embedded in Obsidian 1.13) and Mermaid **11.17.2** (upstream version from August 2026).

| Type | Keyword | Obsidian 1.13 (Mermaid 11.13.0) | Mermaid 11.17.2 |
|---|---|---|---|
| Flowchart, sequence, classes, states, ER, journey, Gantt, pie, quadrant, requirement, GitGraph, C4, mindmap, timeline | `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `erDiagram`, `journey`, `gantt`, `pie`, `quadrantChart`, `requirementDiagram`, `gitGraph`, `C4Context`, `mindmap`, `timeline` | yes | yes |
| Sankey, XY, Block, Packet | `sankey-beta`, `xychart-beta`, `block-beta`, `packet-beta` (the `-beta` suffix is optional) | yes | yes |
| Kanban, Architecture | `kanban`, `architecture-beta` | yes | yes |
| Radar, Treemap, Venn, Ishikawa | `radar-beta`, `treemap-beta`, `venn-beta`, `ishikawa-beta` | yes | yes |
| Wardley, Cynefin, Swimlanes, TreeView, Event Modeling, Railroad | `wardley-beta`, `cynefin-beta`, `swimlane-beta`, `treeView-beta`, `eventmodeling`, `railroad-beta` | **no** (added between 11.14 and 11.17) | yes |
| ZenUML | `zenuml` | no | no without external module |

For a durable note:

### Level 1 — highly portable

Prefer flowchart, sequence, classes, states, ER, Gantt, and pie: present for years in all versions and tools (GitHub, GitLab, Mermaid CLI...).

### Level 2 — modern but relatively widespread

Test mindmap, timeline, GitGraph, requirement, journey, quadrant, XY, and Sankey: available in Obsidian 1.13, but their syntax has recently evolved (frontmatter, quotes, beta keywords).

### Level 3 — recent

Explicitly check the version before using architecture, packet, block, Kanban, radar, treemap, Venn, and Ishikawa (present in 11.13.0 but absent from Obsidian versions prior to 2026), and consider Wardley, Cynefin, swimlanes, TreeView, Event Modeling, and Railroad as **unavailable** in Obsidian 1.13.

## 16.2 Fallback Strategy

When a recent type doesn't work:

```text
type spécialisé
      ↓
flowchart / subgraph
      ↓
SVG ou PNG exporté
```

Do not block an entire documentation on a feature still missing from the built-in renderer.

# 17. Formatting, classes, and themes

## 17.1 Reusable classes

```mermaid
flowchart LR
    user[Utilisateur] --> app[Application]
    app --> db[(Database)]

    classDef actor stroke-width:2px
    classDef service stroke-width:3px
    classDef storage stroke-dasharray:5 5

    class user actor
    class app service
    class db storage
```

## 17.2 Mermaid themes

Standard themes include:

- `default`;
- `neutral`;
- `dark`;
- `forest`;
- `base`.

`base` is designed to serve as a base for customizations via `themeVariables`.

## 17.3 Be cautious with Obsidian theme

There are two different layers:

```text
thème Obsidian
      +
thème Mermaid
```

A diagram with a forced light background may be unreadable in a dark mode vault.

Best practices:

- test both light and dark;
- ensure sufficient contrast;
- do not convey information solely through color;
- limit hard-coded colors;
- use explicit labels.

# 18. Modern configuration with Mermaid frontmatter

## 18.1 Do not confuse the two frontmatters

An Obsidian note already has its YAML frontmatter:

```yaml
---
titre: Exemple
type: cours
---
```

A Mermaid diagram can have **its own frontmatter** inside the `mermaid` block.

Example:

````markdown
```mermaid
---
title: Architecture simplifiée
config:
  theme: neutral
---
flowchart LR
    Client --> API --> DB[(DB)]
```
````

The two YAMLs serve different purposes.

## 18.2 Configuration per diagram

```mermaid
---
title: Pipeline
config:
  theme: neutral
  flowchart:
    curve: linear
---
flowchart LR
    Source --> Build --> Test --> Deploy
```

## 18.3 Deprecated `%%{init: ...}%%` directives

Many examples still use:

```text
%%{init: { "theme": "dark" }}%%
```

These **directives have been deprecated since Mermaid 10.5**.

For a new diagram, prefer:

```yaml
---
config:
  theme: dark
---
```

## 18.4 Why prefer frontmatter

It is:

- more readable;
- easier to validate;
- more consistent with modern Mermaid configurations;
- less dependent on historical old directives.

## 18.5 Silently ignored configuration

Mermaid can silently ignore some misconfigured parameters.

Therefore, verify:

- case sensitivity;
- YAML indentation;
- exact property name;
- compatibility with the version.

# 19. Accessibility

A visually correct diagram is not automatically accessible.

Mermaid allows adding:

- `accTitle`;
- `accDescr`.

Example:

```mermaid
flowchart LR
    accTitle: Cycle de publication d'une note
    accDescr: Une note passe du brouillon à la relecture puis à la publication.

    Draft[Brouillon] --> Review[Relecture] --> Published[Publication]
```

Mermaid then generates appropriate ARIA elements and attributes in the SVG.

## 19.1 Multiline descriptions

```text
accDescr {
  Description longue du diagramme.
  Elle peut utiliser plusieurs lignes.
}
```

## 19.2 Best practices

An important diagram should have:

1. a title;
2. an accessible description;
3. readable text;
4. sufficient contrast;
5. an explanation in the note for essential information.

> [!important]
> A diagram should not be the sole place where critical information is found. The note text must remain understandable.

# 20. Links in Obsidian

## 20.1 External Mermaid links

Mermaid allows links/callbacks using the `click` syntax in certain security modes.

Generic example:

```text
click docs href "https://mermaid.js.org/"
```

However, click functions are intentionally restricted based on the `securityLevel` of the renderer.

In Obsidian, do not assume that an interactive example from the Mermaid Live Editor will behave exactly the same.

## 20.2 Internal Obsidian links

Obsidian has a useful historical convention in flowcharts: apply the CSS class `internal-link` to a node.

Example:

```mermaid
flowchart LR
    HTTP[HTTP] --> OAuth[OAuth OpenID]
    class HTTP,OAuth internal-link
```

The node text can then serve as a note target depending on context and Obsidian version.

## 20.3 Important limitation: backlinks

A link rendered inside Mermaid **is not equivalent to a Markdown wikilink** for vault indexing.

In particular, do not rely on it for:

- backlinks;
- linked mentions;
- the Obsidian graph;
- automatic link renaming.

If the relationship is important for the knowledge graph, also keep a proper wikilink:

```markdown
Voir [[HTTP]] et [[OAuth OpenID]].
```

then use Mermaid only as a visual representation.

## 20.4 Aliases and complex titles

Hacks that inject HTML into Mermaid labels to simulate internal links are fragile and may behave differently depending on:

- Mermaid version;
- security mode;
- Obsidian theme;
- Live Preview / Reading View.

For a maintainable vault, prefer simple nodes and normal wikilinks in the text.

# 21. Security

## 21.1 Why Obsidian requests permission

A Mermaid diagram is **interpreted content rendered by a rendering engine**, not a static image.

Some historical Mermaid features may include:

- HTML in labels;
- links;
- callbacks;
- styles;
- configuration.

This is why it's reasonable to treat rendering of diagrams from unknown sources as potentially active content.

## 21.2 `securityLevel`

Mermaid has several levels:

- `strict` — default upstream;
- `antiscript`;
- `loose`;
- `sandbox`.

The `strict` level encodes HTML and disables certain click functions.

> [!warning]
> In Obsidian, the application decides on the global configuration and the values that diagram content is allowed to override. A note author should not assume they can freely lower the security level using Mermaid frontmatter.

## 21.3 Untrusted vaults

If an Obsidian vault comes from an unknown source:

1. examine the content;
2. use Restricted Mode for plugins;
3. do not enable active content rendering blindly;
4. check unusual Mermaid blocks;
5. avoid opening unexpected external URIs or links.

## 21.4 Mermaid and vulnerabilities

Like any large JavaScript library, Mermaid may receive security patches.

This reinforces the importance of:

- keeping Obsidian up to date;
- not copying unverified diagrams without reading;
- not disabling security protections to make an example work.

# 22. Organizing an Obsidian vault

## 22.1 Local diagram or dedicated note

For a small diagram, embed it directly in the note:

```text
cours/HTTP.md
```

For a large diagram that you reuse, you can create a dedicated note:

```text
diagrammes/
  Architecture API.md
  Flux OAuth.md
```

then embed it in multiple notes using Obsidian embeds.

## 22.2 Avoid Duplication

If the same diagram exists in five notes, five copies must be maintained.

Prefer:

```text
une source Mermaid canonique
           ↓
embeds / liens
```

## 22.3 Naming Diagrams

An important diagram deserves:

- a title;
- explicit identifiers;
- a short introduction;
- optionally a source/reference.

## 22.4 Relations with Obsidian Graph

Mermaid is a **view** of knowledge. Structural relationships in the vault should remain expressed using Obsidian's mechanisms:

- `[[wikiliens]]`;
- properties;
- tags;
- embeds.

Thus:

```text
structure logique du coffre ≠ dessin Mermaid
```

# 23. Maintainable Diagrams

## 23.1 One Diagram = One Question

Bad objective:

> Represent the entire system.

Better objectives:

- "How does an HTTP request traverse the architecture?"
- "What are the dependencies between services?"
- "What is the lifecycle of an order?"
- "How does authentication work?"

## 23.2 Limit the Number of Nodes

An 80-node diagram rarely becomes more understandable than a hierarchical architecture presented in multiple views.

Prefer:

```text
Vue contexte
    ↓
Vue services
    ↓
Vue composant critique
```

## 23.3 Choose Semantic Identifiers

Bad:

```text
A --> B --> C
```

Better:

```text
browser --> reverse_proxy --> api
```

## 23.4 Separate Structure and Style

First:

```text
nœuds + relations
```

then only:

```text
classes + couleurs + thèmes
```

## 23.5 Maintain Logical Order in Code

Example:

```text
1. déclaration des groupes
2. déclaration des nœuds
3. relations
4. styles/classes
```

This format reduces Git conflicts.

## 23.6 Avoid Overloading Labels

A node is not a paragraph.

Prefer:

```text
Validation JWT
```

over a four-line sentence explaining the entire mechanism.

Details belong in the note.

# 24. Debugging

## 24.1 Diagram Not Displaying

Check:

1. that the block starts with ` ```mermaid `;
2. that Mermaid rendering is enabled in the vault;
3. that the diagram type is recognized;
4. syntax errors;
5. indentation;
6. special characters;
7. the embedded Mermaid version.

## 24.2 Simplify the Diagram

Effective method:

```text
diagramme cassé
   ↓
supprimer la moitié
   ↓
retenter
   ↓
isoler la ligne fautive
```

## 24.3 Test in Mermaid Live

The Mermaid Live Editor is very useful for diagnosing **upstream Mermaid syntax**.

However:

> [!warning]
> A diagram that works in Mermaid Live may fail in Obsidian if Mermaid Live uses a newer version than the one embedded in Obsidian.

## 24.4 Syntax Error on a Recent Word

If:

```text
architecture-beta
```

or another type is not recognized:

- check the version;
- use a fallback flowchart;
- wait for an Obsidian update;
- export the diagram using an external tool.

## 24.5 Malformed Frontmatter

Incorrect example:

```yaml
---
config:
 theme: dark
   flowchart:
    curve: linear
---
```

YAML indentation is significant.

## 24.6 Diagram Too Wide

Solutions:

- change `LR` to `TB`;
- reduce labels;
- split the diagram;
- review subgraphs;
- use a specialized type;
- avoid styles that impose excessive sizes.

# 25. Export and Automation

## 25.1 Portable Mermaid Source

A major advantage is that the same text can be rendered by different tools:

- Obsidian;
- Mermaid Live;
- Mermaid CLI;
- GitHub and several Markdown platforms;
- documentation pipelines.

Compatibility depends on the Mermaid version and each platform's renderer.

## 25.2 Mermaid CLI

The Mermaid project provides a CLI, typically via the `@mermaid-js/mermaid-cli` package.

Conceptual example:

```bash
mmdc -i diagram.mmd -o diagram.svg
```

This allows versioning:

```text
diagram.mmd
```

and producing:

```text
diagram.svg
```

## 25.3 CI

In a documentation project, a CI can:

1. detect Mermaid files;
2. verify their rendering;
3. generate SVGs;
4. fail if syntax is no longer valid.

This approach is particularly interesting for large documentation repositories.

## 25.4 Pay Attention to Version

To achieve reproducible rendering, pin a version:

```json
{
  "devDependencies": {
    "@mermaid-js/mermaid-cli": "<version-fixée>"
  }
}
```

rather than implicitly using the latest version at each CI.

# 26. Choosing Mermaid, Canvas, Excalidraw, or PlantUML

## 26.1 Mermaid

Preferred for:

- technical documentation;
- versioned diagrams;
- workflow;
- sequences;
- states;
- simple architecture;
- Gantt;
- ER;
- Markdown notes.

## 26.2 Obsidian Canvas

Preferred for:

- visually organizing notes;
- interactive knowledge maps;
- brainstorming;
- direct manipulation of cards.

## 26.3 Excalidraw

Preferred for:

- freehand drawing;
- annotations;
- sketches;
- pedagogical diagrams;
- precise placement.

## 26.4 PlantUML

PlantUML offers a rich syntax and a long history in the UML world.

It may be useful for:

- advanced UML;
- systems already based on PlantUML;
- certain technical diagrams not covered in the same way by Mermaid.

## 26.5 Decision Table

| Need | Often Suitable Tool |
|---|---|
| Simple diagram as code in Markdown | Mermaid |
| Visual note map in Obsidian | Canvas |
| Freehand drawing | Excalidraw |
| Very advanced textual UML | PlantUML |
| Diagram generated in CI | Mermaid or PlantUML |
| Readable Git history | Mermaid / PlantUML |

# 27. Practical Exercises

## TP 1 — First flowchart

Create a diagram representing:

```text
Idée → Brouillon → Relecture → Publication
```

Add a branch:

```text
Relecture → Corrections → Relecture
```

Objectives:

- Mermaid block;
- nodes;
- arrows;
- decision or loop.

## TP 2 — Web Architecture

Represent:

- browser;
- reverse proxy;
- API;
- PostgreSQL;
- Redis;
- worker.

Use subgraphs:

```text
Internet
DMZ
Backend
Data
```

## TP 3 — HTTP Sequence

Represent the scenario:

1. browser sends `GET /profile`;
2. API validates the token;
3. API queries PostgreSQL;
4. API returns `200`;
5. in case of invalid token, returns `401`.

Use `alt`.

## TP 4 — State Machine

Create the lifecycle of a ticket:

```text
Open
InProgress
Review
Done
Closed
```

Add a transition `Review → InProgress` in case of corrections.

## TP 5 — ER Model

Model:

- User;
- Project;
- Task;
- Comment.

Add cardinalities.

## TP 6 — Gantt Planning

Create a three-week migration plan:

- audit;
- backup;
- development;
- testing;
- deployment;
- monitoring.

Use `after` and a milestone.

## TP 7 — GitGraph

Represent:

1. `main`;
2. `feature` branch;
3. two commits;
4. fix on `main`;
5. merge.

Then visually compare with a real `git log --graph`.

## TP 8 — Accessibility

Take an existing diagram and add:

- `accTitle`;
- `accDescr`;
- a textual explanation below the diagram.

Verify that the information remains understandable without color.

## TP 9 — Compatibility

Create a diagram using a recent Mermaid type.

If it is not recognized in Obsidian:

1. identify the embedded Mermaid version;
2. test in Mermaid Live;
3. reproduce the same content using `flowchart`.

Document the differences.

## TP 10 — Obsidian Links

Create a flowchart linking to three notes in the vault.

Test:

```text
class ... internal-link
```

Then verify:

- click;
- backlinks;
- Obsidian graph.

Conclude on the difference between **visual navigation** and **Obsidian-indexed relationships**.

# 28. Final Project

## 28.1 Objective

Document a small application with a **coherent sequence of Mermaid diagrams**.

The project must include:

1. context diagram;
2. architecture diagram;
3. sequence diagram for a critical request;
4. ER model;
5. state machine for a business object;
6. Gantt plan;
7. GitGraph for a development workflow.

## 28.2 Proposed Architecture

Application: collaborative task management.

Components:

```text
Browser
Reverse Proxy
API
Worker
PostgreSQL
Redis
Object Storage
```

## 28.3 Constraints

Each diagram must:

- have a title;
- have semantic identifiers;
- use an appropriate orientation;
- be readable in both light and dark modes;
- include `accTitle` and `accDescr` if the type allows;
- remain understandable with the note's text;
- avoid unnecessary HTML hacks;
- be tested in Obsidian.

## 28.4 Bonus

- create a recent diagram;
- provide a fallback flowchart;
- automate an SVG export with Mermaid CLI;
- integrate verification into a CI.

# 29. Checklist

Before considering a Mermaid diagram complete:

- [ ] The diagram answers a specific question.
- [ ] The chosen Mermaid type is appropriate.
- [ ] The type is compatible with the Obsidian Mermaid version used.
- [ ] Identifiers are descriptive.
- [ ] Labels remain short.
- [ ] The diagram is not unnecessarily dense.
- [ ] Important relationships are also explained in the text.
- [ ] Important Obsidian relationships have real `[[wikiliens]]` links.
- [ ] The diagram works in Live Preview.
- [ ] The diagram works in Reading View.
- [ ] The rendering is verified in both light and dark themes.
- [ ] Contrast is sufficient.
- [ ] Color is not the only information vector.
- [ ] `accTitle` is present when relevant.
- [ ] `accDescr` is present when relevant.
- [ ] Old directives `%%{init}%%` are not introduced in a new diagram without reason.
- [ ] Modern configuration uses Mermaid frontmatter.
- [ ] No security downgrade is necessary.
- [ ] Diagrams from unknown sources are reviewed before activation.
- [ ] A recent type includes a fallback flowchart if necessary.

# 30. Summary

Mermaid transforms a diagram into a **versionable textual source**. In Obsidian, this makes it an excellent companion to Markdown and Git.

The key ideas are:

1. write diagrams in `mermaid` blocks;
2. prioritize logical structure over manual placement;
3. choose the right diagram type;
4. use semantic identifiers;
5. understand the versioning gap between Mermaid upstream and Obsidian;
6. prefer Mermaid frontmatter over old `%%{init}%%` directives;
7. add `accTitle` and `accDescr`;
8. keep real Obsidian wikilinks outside the diagram when backlinks are important;
9. respect security protections;
10. plan a fallback flowchart for the most recent syntaxes.

# 31. Resources

## Mermaid

- General documentation: <https://mermaid.js.org/>
- Syntax reference: <https://mermaid.js.org/intro/syntax-reference.html>
- Flowcharts: <https://mermaid.js.org/syntax/flowchart.html>
- Sequence diagrams: <https://mermaid.js.org/syntax/sequenceDiagram.html>
- Class diagrams: <https://mermaid.js.org/syntax/classDiagram.html>
- State diagrams: <https://mermaid.js.org/syntax/stateDiagram.html>
- ER diagrams: <https://mermaid.js.org/syntax/entityRelationshipDiagram.html>
- Gantt charts: <https://mermaid.js.org/syntax/gantt.html>
- Accessibility: <https://mermaid.js.org/config/accessibility.html>
- Themes: <https://mermaid.js.org/config/theming.html>
- Configuration: <https://mermaid.js.org/config/>
- Mermaid Live: <https://mermaid.live/>
- Repository: <https://github.com/mermaid-js/mermaid>

## Obsidian

- Documentation: <https://help.obsidian.md/>
- Changelog: <https://obsidian.md/changelog/>

## Related notes

- [[Obsidian]]
- [[git]]
- [[HTTP]]
- [[OAuth OpenID]]
- [[UML Ecore EMF Plantuml QVT Mermaid PyEcore]]
