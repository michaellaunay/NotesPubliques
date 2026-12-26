---
schema_version: 1
uid: 01M02EX5C1WC2YW26CFW095GSQ
titre: Textual Modeling Tools
aliases:
- Diagram as code
- Diagrams as code
- Model as code
- Modélisation as code
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- modelisation
- diagrammes
- documentation-as-code
- architecture-logicielle
resume: 'Course on selecting and using textual modeling tools: Mermaid, PlantUML, D2, Graphviz, Structurizr, Kroki, DBML, WaveDrom, BPMN Sketch Miner, State Machine Cat, Svgbob, Pikchr, and Penrose, with Git/CI workflows and reproducibility criteria.'
niveau: intermediaire
prerequis:
- '[[Markdown]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-02
date_modification: 2026-08-31
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C1057J2QBN3QCDV0N8
empreinte_source: e9e9657a69880fd5182b7f9dafe01dc9
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 478 to 6,952 words, complete replacement of previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history. Specific elements from the old version are retained in an appendix at the end of the note.

# Modeling with Text: Diagram-as-Code and Model-as-Code

> [!abstract] Objective
> Learn to choose an appropriate textual diagramming language for a problem, understand the difference between **diagram-as-code** and **model-as-code**, integrate sources into Git and a documentation pipeline, achieve reproducible outputs, and avoid relying on a transient web service.

See also: [[Mermaid pour Obsidian]], [[PlantUML pour Obsidian]], [[UML Ecore EMF Plantuml QVT Mermaid PyEcore|Modeling Tools]], [[Architecture des logiciels]], [[Design patterns]], [[Bases de données relationnelles]], [[Markdown]], [[git]].

> [!important] Core Idea
> A good textual modeling tool is not the one that can draw the most shapes. It is the one whose **language corresponds to the semantics of the model**, whose source remains readable and versionable, and whose output can be automatically reproduced.

# 1. Why Model with Text?

A diagram created with a mouse is often very quick to produce the first time. However, it becomes more difficult to maintain when it must:

- evolve alongside code;
- be reviewed in change reviews;
- exist in multiple variants;
- be generated into documentation;
- be automatically produced in CI;
- be maintained by multiple people;
- remain usable years later.

A textual description, on the other hand, allows applying standard software development practices to the diagram:

```text
source textuelle
     │
     ├── Git
     ├── diff
     ├── revue
     ├── lint
     ├── tests
     └── CI/CD
          │
          ▼
   SVG / PNG / PDF / HTML
```

The term **diagram-as-code** or **diagrams as code** is commonly used.

The word *code* does not necessarily mean imperative programming. It mainly means that the model has a structured textual representation that can be:

- stored;
- compared;
- transformed;
- validated;
- automatically generated.

# 2. Diagram-as-Code and Model-as-Code Are Not Synonyms

This distinction is essential.

## 2.1 Diagram-as-Code

In a diagram-as-code tool, the source essentially describes **a view**.

Conceptual example:

```text
A --> B
B --> C
```

If we want another view, we often write another diagram.

Mermaid, D2, Graphviz DOT, or PlantUML are frequently used this way.

## 2.2 Model-as-Code

In a model-as-code approach, the source first describes **domain elements and their relationships**. Multiple views are then derived from the same model.

```text
                  modèle
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
  vue contexte  vue conteneurs  vue déploiement
```

Structurizr DSL is an important example: it allows defining a C4 architecture model and then generating consistent views from that model.

## 2.3 Why the Difference Matters

If the architecture contains:

```text
API -> PostgreSQL
```

and this relationship must appear in four different diagrams, four independent sources can diverge.

With a central model:

```text
relation déclarée une fois
           │
           ├── vue A
           ├── vue B
           ├── vue C
           └── vue D
```

consistency is easier to maintain.

# 3. A Third Case: Text Describing a Drawing

Some tools do not model a domain or a standardized notation. They simply convert an ASCII drawing into SVG.

Example:

```text
+--------+      +--------+
| client | ---> | server |
+--------+      +--------+
```

Tools like **Svgbob** are particularly well-suited for this case.

They are valuable for:

- quick technical diagrams;
- README files;
- protocols;
- boxes and arrows;
- representations that must remain readable even without a graphical render.

# 4. Practical Taxonomy

Tools can be categorized based on their primary purpose.

| Need | Tools to Consider |
|---|---|
| general documentation | Mermaid, D2, PlantUML |
| UML | PlantUML, Mermaid, nomnoml |
| C4 architecture | Structurizr DSL, PlantUML+C4, Mermaid C4 with caution |
| general graphs | Graphviz DOT, D2 |
| database | DBML, Mermaid ER, PlantUML IE/ER |
| BPMN | BPMN Sketch Miner, bpmn-js/dedicated BPMN tools |
| state machines | State Machine Cat, PlantUML, Mermaid |
| digital timing diagrams | WaveDrom |
| ASCII diagrams | Svgbob, Pikchr as needed |
| data visualization | Vega/Vega-Lite |
| mathematics / specialized domains | Penrose |
| multi-language rendering API | Kroki |

> [!warning]
> This table does not imply that the tools are equivalent. Two tools may visually produce a class diagram while offering very different levels of semantics, validation, and integration.

# 5. Selection Criteria

Before choosing a language, let's ask the following questions.

## 5.1 Is the diagram documentation or a model?

For an illustration in a Markdown note:

```text
Mermaid / D2
```

are often sufficient.

For a durable architecture with multiple views:

```text
Structurizr DSL
```

may be more appropriate.

## 5.2 Must the notation be standardized?

Examples:

- UML;
- BPMN 2.0;
- ArchiMate;
- C4;
- digital timing diagram;
- relational schema.

If the diagram must be exchanged with a business tool, prefer a language or format that preserves this semantics.

## 5.3 Must the rendering work offline?

An exclusively web-based tool poses several issues:

- network dependency;
- confidentiality;
- availability;
- service disappearance;
- uncontrolled engine version.

For a durable repository, prefer, if possible:

```text
source + CLI ou conteneur versionné
```

## 5.4 Is the Git diff readable?

Favorable example:

```diff
- api -> db: lecture
+ api -> db: lecture/écriture
```

A textual format does not automatically guarantee a good diff. A generated, minified, or very verbose source may remain difficult to read.

## 5.5 Must the layout be pixel-perfect?

Declarative tools generally prioritize:

```text
structure > position absolue
```

If we need a very precise drawing, an infographic, or an artistic composition, a graphical tool such as Excalidraw, diagrams.net, Inkscape, or Figma may be preferable.

# 6. Mermaid

Mermaid is particularly convenient in a Markdown workflow as its language is directly integrated by many documentation platforms.

The current documentation covers, among others:

- flowchart;
- sequence;
- class;
- state;
- entity relationship;
- Gantt;
- mindmap;
- timeline;
- Git graph;
- Sankey;
- architecture;
- packet;
- Kanban;
- treemap;
- several other diagram families.

See: [Mermaid — Diagram Syntax](https://mermaid.js.org/intro/syntax-reference.html).

## 6.1 Flowchart Example

````markdown
```mermaid
flowchart LR
    client[Client] --> api[API]
    api --> db[(PostgreSQL)]
    api --> cache[(Redis)]
```
````

## 6.2 Sequence Example

````markdown
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database

    C->>A: GET /users/42
    A->>D: SELECT user
    D-->>A: row
    A-->>C: 200 JSON
```
````

## 6.3 ER Example

````markdown
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_by
```
````

## 6.4 Advantages

Mermaid is an excellent choice when:

- documentation is already in Markdown;
- diagrams remain relatively simple;
- we want to see the source and rendering in the same place;
- the target tool natively renders Mermaid;
- the team wants to learn a lightweight syntax.

## 6.5 Limitations

Mermaid is not automatically the best choice for:

- a highly structured C4 architecture;
- models with many derived views;
- very fine layout control;
- strict BPMN compliance;
- graphs requiring advanced Graphviz capabilities.

Some Mermaid syntaxes are also newer or more experimental than its historical diagrams. A long-term repository should therefore test rendering with the version actually used in CI.

# 7. PlantUML

PlantUML is a very mature tool for UML diagrams and many non-UML diagrams.

The official documentation covers, among others:

- sequence;
- use case;
- classes;
- activities;
- components;
- states;
- objects;
- deployment;
- timing;
- JSON;
- YAML;
- EBNF;
- regex;
- network;
- ArchiMate;
- Gantt;
- mindmap;
- WBS.

See: [PlantUML](https://plantuml.com/).

## 7.1 Sequence Diagram

```plantuml
@startuml
actor User
participant API
database DB

User -> API : GET /profile
API -> DB : SELECT profile
DB --> API : data
API --> User : 200 OK
@enduml
```

## 7.2 Class Diagram

```plantuml
@startuml
class User {
  +id: UUID
  +email: String
}

class Order {
  +id: UUID
  +createdAt: Instant
}

User "1" -- "0..*" Order : places
@enduml
```

## 7.3 Component Diagram

```plantuml
@startuml
component Web
component API
database PostgreSQL

Web --> API : HTTPS
API --> PostgreSQL : SQL
@enduml
```

## 7.4 Layout Engines

PlantUML can use multiple engines depending on the diagrams and configuration, notably Graphviz and other engines proposed by the project.

This recalls an important property:

```text
langage du diagramme ≠ moteur de layout
```

The language describes the structure; a distinct engine can calculate the position of objects.

## 7.5 When to Choose PlantUML?

PlantUML is particularly suitable if:

- UML is central;
- many types of diagrams are needed;
- the organization already has PlantUML sources;
- a CLI or server rendering is desired;
- benefits from a vast library and an old ecosystem are sought.

# 8. D2

D2 stands for **Declarative Diagramming**. The project presents itself as a script language for diagrams that transforms a declarative textual description into an image.

See: [D2 Tour](https://d2lang.com/tour/intro/).

## 8.1 Minimal Example

```d2
client -> api: HTTPS
api -> database: SQL
api -> cache: Redis protocol
```

## 8.2 Containers

```d2
frontend: {
  browser
  assets
}

backend: {
  api
  database
}

frontend.browser -> backend.api
backend.api -> backend.database
```

## 8.3 Why D2 Is Interesting

D2 aims for general-purpose usage with:

- concise syntax;
- a declarative approach;
- multiple layouts;
- composition;
- imports;
- a CLI;
- a practical `watch` mode for development.

It is well-suited when a general, modern, and version-friendly diagramming language is desired without necessarily adopting UML.

# 9. Graphviz and the DOT Language

Graphviz is a historical reference for automatic graph layout.

DOT allows describing:

- directed and undirected graphs;
- nodes;
- edges;
- subgraphs;
- clusters;
- rendering attributes.

See: [Graphviz — DOT Language](https://graphviz.org/doc/info/lang.html).

## 9.1 Directed Graph

```dot
digraph G {
    client -> api;
    api -> database;
    api -> cache;
}
```

## 9.2 Attributes

```dot
digraph G {
    rankdir=LR;
    node [shape=box];

    client [label="Client web"];
    api [label="API"];
    db [shape=cylinder, label="PostgreSQL"];

    client -> api [label="HTTPS"];
    api -> db [label="SQL"];
}
```

## 9.3 When to Use DOT?

DOT remains excellent for:

- dependency graphs;
- call graphs;
- program-generated graphs;
- large topologies;
- advanced layout needs;
- pipelines where Graphviz is already present.

It is less oriented toward UML or business semantics.

# 10. Structurizr DSL and the C4 Model

Structurizr DSL adopts a **models as code** approach dedicated to software architecture and the C4 model.

See: [Structurizr DSL](https://docs.structurizr.com/dsl).

## 10.1 The Principle

We first define the model:

```text
personnes
systèmes logiciels
conteneurs
composants
relations
infrastructure
```

then the views:

```text
system landscape
system context
container
component
dynamic
deployment
```

## 10.2 Simplified Example

```structurizr
workspace "Shop" "Architecture du magasin" {
    model {
        customer = person "Customer"
        shop = softwareSystem "Shop" {
            web = container "Web application"
            api = container "API"
            db = container "Database" "Stores orders" "PostgreSQL"
        }

        customer -> web "Uses"
        web -> api "Calls" "HTTPS/JSON"
        api -> db "Reads and writes" "SQL"
    }

    views {
        systemContext shop "Context" {
            include *
            autoLayout
        }

        container shop "Containers" {
            include *
            autoLayout
        }
    }
}
```

## 10.3 Advantage: One Relationship, Multiple Views

The relationship:

```text
api -> db
```

belongs to the model and not to a specific image.

This is a major difference from a simple diagram-as-code approach.

## 10.4 Documentation and ADR

Structurizr DSL can also attach Markdown/AsciiDoc documentation and architecture decisions to the workspace.

This allows bringing together:

```text
modèle + vues + documentation + ADR
```

## 10.5 When to Choose Structurizr?

Use it especially when:

- C4 is the chosen architecture notation;
- multiple views need to remain consistent;
- the architecture is maintained as a durable asset;
- the team accepts a more specialized DSL.

# 11. Kroki: A Rendering API, Not a Universal New Language

Kroki provides a unified HTTP API capable of rendering many existing languages.

See: [Kroki Documentation](https://docs.kroki.io/kroki/).

Among the supported engines are:

- D2;
- Graphviz;
- Mermaid;
- PlantUML;
- Structurizr;
- Pikchr;
- Svgbob;
- WaveDrom;
- BPMN;
- Vega and Vega-Lite;
- Nomnoml;
- WireViz;
- several BlockDiag families.

## 11.1 Architecture

```text
Markdown / AsciiDoc / application
               │
               ▼
             Kroki
               │
      ┌────────┼─────────┐
      ▼        ▼         ▼
   Mermaid  PlantUML   Graphviz ...
      │        │         │
      └────────┴─────────┘
               ▼
           SVG / PNG
```

## 11.2 Benefit

Kroki is useful when we want:

- a homogeneous rendering interface;
- multiple DSLs in the same documentation;
- centralize the engines;
- self-host the rendering;
- avoid installing all tools on every workstation.

## 11.3 Kroki does not remove the choice of language

It is always necessary to decide whether the source should be:

```text
Mermaid ?
PlantUML ?
D2 ?
DOT ?
Structurizr ?
WaveDrom ?
```

Kroki provides the **rendering service**, not the common semantics.

## 11.4 Version the server

For reproducible rendering:

```yaml
services:
  kroki:
    image: yuzutech/kroki:<version>
```

is preferable to:

```yaml
image: yuzutech/kroki:latest
```

when visual accuracy of builds is important.

# 12. DBML for relational models

DBML is a DSL dedicated to database structures.

See: [DBML Syntax](https://dbml.dbdiagram.io/docs/).

## 12.1 Example

```dbml
Project shop {
  database_type: 'PostgreSQL'
}

Table users {
  id uuid [pk]
  email varchar [not null, unique]
}

Table orders {
  id uuid [pk]
  user_id uuid [not null]
  created_at timestamp [not null]
}

Ref: users.id < orders.user_id
```

## 12.2 Why prefer a specialized DSL?

A generic ER diagram can show:

```text
User 1 ---- n Order
```

DBML can also represent information close to the schema:

- columns;
- types;
- keys;
- indexes;
- constraints;
- schemas;
- relationships.

The choice therefore depends on the expected level of precision.

# 13. WaveDrom for digital timing diagrams

WaveDrom is designed for **digital timing diagrams**.

The WaveJSON format describes signals and the engine produces the timing diagram.

See: [WaveDrom Tutorial](https://wavedrom.com/tutorial.html).

## 13.1 Example

```json
{
  "signal": [
    { "name": "clk", "wave": "p....." },
    { "name": "req", "wave": "01..0." },
    { "name": "ack", "wave": "0..10." }
  ]
}
```

## 13.2 Use cases

WaveDrom is particularly well-suited for:

- digital buses;
- clocks;
- logic signals;
- hardware protocols;
- FPGA/ASIC documentation;
- bit/clock timelines.

Attempting to produce this type of diagram with a general-purpose UML tool would generally be less natural.

# 14. State Machine Cat

State Machine Cat is specialized in state diagrams.

See: [state-machine-cat](https://github.com/sverweij/state-machine-cat).

## 14.1 Example

```smcat
initial => idle;
idle => running : start;
running => idle : stop;
running => error : failure;
error => idle : reset;
```

## 14.2 Benefits

It provides a concise syntax and works with multiple output formats. It can also exchange certain concepts with **SCXML**, a W3C recommendation for describing state machines.

## 14.3 When to prefer it over Mermaid or PlantUML?

When the state machine is the main focus of the document and we want:

- a dedicated syntax;
- specific transformations;
- proximity with SCXML;
- a specialized CLI.

# 15. BPMN Sketch Miner

For BPMN, a simple visual imitation of the notation is not always sufficient.

BPMN Sketch Miner proposes a textual approach to **sketching BPMN** and allows exporting to BPMN 2.0/XML to continue working in a compatible modeling tool.

See: [BPMN Sketch Miner](https://www.bpmn-sketch-miner.ai/doc/).

## 15.1 Conceptual example

Its syntax uses textual conventions to represent:

- tasks;
- pools;
- swimlanes;
- gateways;
- events;
- message flows;
- data.

## 15.2 Why is it different from drawing "a BPMN" in PlantUML?

It is necessary to distinguish:

```text
ressemblance graphique
       ≠
modèle BPMN exploitable
```

If the model must later be imported, validated, or executed by a BPMN engine, we should prefer a tool truly oriented toward BPMN and a BPMN 2.0/XML exchange.

# 16. Svgbob: ASCII to SVG

Svgbob converts ASCII diagrams into SVG.

See: [Svgbob](https://github.com/ivanceras/svgbob).

## 16.1 Example

```text
       +----------+
HTTP   |          |   SQL
------>|   API    |------->(Database)
       |          |
       +----------+
```

The fundamental advantage is that the source remains readable in a terminal or text file.

## 16.2 Excellent use cases

- Technical READMEs;
- Protocol documentation;
- Memory diagrams;
- Simple topologies;
- Rust/AsciiDoc/Markdown documentation;
- Environments without graphical rendering.

# 17. Pikchr

Pikchr is a diagram description language derived from the spirit of PIC and developed within the SQLite/Fossil ecosystem.

See: [Pikchr User Manual](https://pikchr.org/home/doc/trunk/doc/userman.md).

It offers a more geometric textual approach than Mermaid or D2.

This makes it interesting when wanting to reason more in terms of:

- boxes;
- lines;
- relative positions;
- geometry;
- precise composition.

# 18. Penrose: separating domain, content, and style

Penrose is particularly interesting conceptually because it separates three dimensions:

```text
Domain     -> vocabulaire et relations possibles
Substance  -> objets concrets du diagramme
Style      -> représentation visuelle et contraintes
```

See: [Penrose Documentation](https://penrose.cs.cmu.edu/docs/ref).

## 18.1 Substance Example

```text
Set A, B, C
Subset(B, A)
Subset(C, A)
AutoLabel All
```

## 18.2 Use Cases

Penrose is particularly relevant for diagrams that:

- are mathematical;
- are scientific;
- have geometric constraints;
- share a common visual language across multiple instances.

It does not replace Mermaid for simple flowcharts; it addresses a different problem.

# 19. Vega and Vega-Lite: declarative data visualization

A data visualization is also a form of declarative representation.

Vega/Vega-Lite allow describing:

- data sources;
- transformations;
- encodings;
- axes;
- scales;
- graphical marks;
- interactions according to the language level.

They are relevant for:

```text
données -> spécification -> visualisation
```

and not for:

```text
architecture logicielle -> diagramme UML
```

Kroki can also expose Vega and Vega-Lite as rendering engines.

# 20. Nomnoml

Nomnoml provides a very compact syntax for informal UML diagrams.

Example:

```nomnoml
[User] -> [API]
[API] -> [Database]
```

It's pleasant for quick sketches and simple diagrams.

For a complex architecture repository, we would generally prefer a language offering more semantic structure.

# 21. Interactive ASCII Tools

Tools like ASCIIFlow or Textik can still be useful for quickly drawing in characters.

However, it's necessary to distinguish two workflows.

## 21.1 ASCII Drawing as Final Source

```text
éditeur ASCII -> fichier texte
```

Advantage: no rendering dependency.

## 21.2 ASCII Drawing as Source for SVG

```text
éditeur ASCII -> fichier texte -> Svgbob -> SVG
```

Advantage: the source remains readable and the output becomes suitable for web or print.

# 22. What Not to Do: Maintaining a Flat Directory

The old version of this note contained dozens of links categorized from 1 to 58.

This format poses four problems:

1. services disappear;
2. URLs change;
3. tools overlap significantly;
4. the list doesn't help with selection.

A durable documentation should therefore maintain:

```text
famille -> usage -> critères -> outils de référence
```

rather than:

```text
1. outil A
2. outil B
3. outil C
...
```

# 23. Web Services, CLI, or Local Server?

Three main modes exist.

## 23.1 Web Playground

```text
navigateur -> service externe -> rendu
```

### Advantages

- no installation required;
- immediate testing;
- convenient for learning.

### Disadvantages

- confidentiality concerns;
- network dependency;
- uncontrolled version;
- external availability.

## 23.2 Local CLI

```text
source -> binaire local -> SVG
```

### Advantages

- offline use;
- automatable;
- controlled version;
- CI compatible.

### Disadvantages

- installation required;
- dependencies;
- differences between workstations if versions diverge.

## 23.3 Internal Rendering Server

```text
clients -> API interne -> moteurs -> SVG
```

Kroki or a PlantUML server can fill this role.

### Advantages

- centralized versions;
- simple documentation integration;
- fewer tools to install on workstations.

### Disadvantages

- service to maintain;
- network security;
- version upgrade management.

# 24. Security and Confidentiality

> [!danger]
> An architecture diagram may contain sensitive information: internal service names, network zones, technologies, trust relationships, endpoints, or data flows.

Sending a source to a public rendering service may therefore be unacceptable depending on the context.

## 24.1 Questions to Ask

- Does the service receive the source?
- Does it store it?
- Are requests logged?
- Does the diagram contain secrets?
- Does the service call remote resources?
- Can the rendering be done locally?

## 24.2 Never Put Secrets in the Model

Bad:

```text
DB_PASSWORD=s3cr3t
```

Good:

```text
secret géré par vault
```

A diagram describes the architecture, not production secret values.

# 25. Reproducibility

A textual diagram is reproducible only if the engine is also reproducible.

## 25.1 Version Dependencies

Bad:

```yaml
image: outil:latest
```

Preferred:

```yaml
image: outil:version-testee
```

## 25.2 Why Rendering Might Change

Same source:

```text
diagram.d2
```

But:

```text
moteur v1 + layout A -> image 1
moteur v2 + layout B -> image 2
```

Changes can come from:

- the parser;
- the layout engine;
- fonts;
- the SVG engine;
- the icon library;
- a theme;
- a transitive dependency.

# 26. SVG as the Preferred Output Format

For technical documentation, SVG often offers advantages:

- vector-based;
- sharp at any zoom level;
- text-based;
- web-integrable;
- generally lighter than a large PNG;
- well-suited for box-and-line diagrams.

Use PNG when:

- the platform does not support SVG;
- a raster render is explicitly required;
- compatibility constraints dictate it.

# 27. Do Not Version Default-Generated Images

Two strategies exist.

## 27.1 Source Only

```text
architecture.dsl
sequence.puml
schema.dbml
```

Images are generated in CI.

### Advantages

- cleaner repository;
- no source/image divergence;
- diff focused on the model.

## 27.2 Source + Versioned Render

```text
architecture.dsl
architecture.svg
```

This strategy can be useful if:

- GitHub or the site does not render the DSL;
- artifacts need to be viewable without a tool;
- the project accepts the discipline of regeneration.

In this case, CI should check:

```text
source -> génération -> git diff --exit-code
```

# 28. Integration with Git

Possible organization:

```text
docs/
├── architecture/
│   ├── workspace.dsl
│   └── adr/
├── diagrams/
│   ├── auth-sequence.puml
│   ├── deployment.d2
│   └── schema.dbml
└── README.md
```

## 28.1 Commits

A diagram change should ideally explain the system change:

```text
architecture: add Redis cache between API and database
```

Rather than:

```text
update diagram
```

## 28.2 Review

Review first focuses on the source:

```diff
 api -> db
+api -> cache
+cache -> db
```

The render serves to verify visual understanding.

# 29. Integration with CI

Conceptual pipeline:

```text
checkout
   │
   ▼
validation syntaxique
   │
   ▼
rendu
   │
   ▼
contrôles
   │
   ▼
publication documentation
```

## 29.1 Possible Checks

- error-free parsing;
- valid links;
- SVG render created;
- no uncommitted changes;
- reasonable size;
- no secrets;
- compliance with internal conventions.

# 30. Testing a Diagram

A diagram can be tested at multiple levels.

## 30.1 Syntax Test

```text
la source compile-t-elle ?
```

## 30.2 Structural Test

If the language has an exploitable model:

```text
le système A existe-t-il ?
la relation A -> B existe-t-elle ?
```

## 30.3 Visual Test

The render can be compared to a reference, but pixel-perfect tests are fragile because a layout or font change can produce many differences without altering the semantics.

# 31. Diagrams in Markdown and Obsidian

Mermaid is particularly natural when natively supported:

````markdown
```mermaid
flowchart LR
    A --> B
```
````

For languages not natively rendered, three approaches exist:

```text
plugin
serveur de rendu
pré-génération SVG
```

In an Obsidian vault meant to last, a robust strategy is to keep:

```text
source textuelle + mécanisme de rendu documenté
```

Rather than a simple link to an external web editor.

# 32. Choosing Between Mermaid, PlantUML, and D2

These three tools overlap significantly. A simple rule can be:

## Mermaid

Choose Mermaid if:

- Markdown is the primary medium;
- the engine is natively integrated;
- diagrams are mostly documentary;
- a lightweight syntax is prioritized.

## PlantUML

Choose PlantUML if:

- UML is important;
- a wide variety of diagrams is needed;
- the PlantUML ecosystem is already present;
- compatibility with PlantUML libraries is useful.

## D2

Choose D2 if:

- we want a modern declarative general-purpose language;
- diagrams are primarily architecture/flow/box-and-relationship;
- we appreciate its syntax and layouts;
- strict UML is not required.

# 33. Choosing Between Diagram-as-Code and Structurizr

Central question:

> Do we have multiple independent diagrams or multiple views of the same system?

If the answer is:

```text
plusieurs diagrammes indépendants
```

Mermaid/D2/PlantUML are often sufficient.

If the answer is:

```text
plusieurs vues cohérentes du même modèle d'architecture
```

Structurizr becomes much more interesting.

# 34. Choosing a Specialized Tool When the Domain Requires It

Do not try to do everything with the same DSL.

```text
base relationnelle -> DBML
chronogramme       -> WaveDrom
BPMN               -> BPMN Sketch Miner / outil BPMN
états              -> State Machine Cat
architecture C4    -> Structurizr
ASCII               -> Svgbob
math/science        -> Penrose
```

A specialized tool can be easier to learn than a general-purpose tool misused for its intended purpose.

# 35. The Problem with Cloud Icons

Architecture diagrams often use AWS, Azure, or GCP icons.

This provides immediate readability but also introduces dependencies:

- icon library;
- version;
- license;
- availability of the remote file;
- service name changes.

For a durable document:

1. prefer officially supported libraries;
2. version or lock their source;
3. do not rely solely on the icon for understanding the diagram;
4. keep textual labels.

# 36. Automatic Layout: Accepting a Degree of Visual Non-Determinism

A layout engine solves a placement problem.

It may aim to:

- reduce crossings;
- bring related nodes closer;
- respect a direction;
- balance the graph;
- preserve clusters.

A small structural change can therefore move a large portion of the rendering.

This is normal:

```text
petit diff sémantique
       ↓
recalcul global du layout
       ↓
grand diff visuel possible
```

This is an additional reason to consider the **source** as the primary artifact.

# 37. The Limits of Diagram-as-Code

Diagram-as-code is not always superior to a graphical editor.

It becomes less comfortable when:

- visual composition is the main focus;
- non-technical users need to move elements directly;
- the diagram is very free-form;
- the illustration mixes photos, shapes, annotations, and graphics;
- exact positioning carries meaning not represented by the DSL.

In such cases, tools like Excalidraw or diagrams.net remain perfectly legitimate.

# 38. Hybridizing Text and Graphics

An organization can combine:

```text
Structurizr -> architecture de référence
Mermaid     -> séquences dans les README
DBML        -> schémas de données
Excalidraw  -> ateliers exploratoires
```

It is not necessary to impose a single language for all uses.

Consistency comes from rules such as:

- versioned source;
- identified owner;
- common conventions;
- reproducible rendering;
- documented truth level.

# 39. Truth Level of a Diagram

Each diagram should specify its status.

Examples:

```text
conceptuel
cible
as-is
as-built
exploratoire
historique
```

A beautifully designed diagram that no one knows whether it represents the current production environment is dangerous.

# 40. Naming Conventions

Example:

```text
auth-sequence.puml
payment-flow.d2
platform-workspace.dsl
billing-schema.dbml
spi-timing.json
```

Avoid:

```text
diagram1.txt
new-diagram-final-v2.txt
schema-final-final.txt
```

# 41. One Source per Diagram or a Single Large File?

## Separate Files

Advantages:

- localized diffs;
- clear ownership;
- simple loading.

## Central Model

Advantages:

- reuse;
- consistency;
- shared relationships.

The choice depends on the DSL. Structurizr naturally encourages a shared model, while independent Mermaid diagrams are often better kept separate.

# 42. Anti-Pattern: Copy-Pasting the Same Subsystem

If five diagrams all contain:

```text
API -> Redis -> PostgreSQL
```

and the relationship changes, five files must be corrected.

Possible solutions:

- imports/includes if the DSL supports it;
- macros or preprocessing with caution;
- central model;
- reducing the number of redundant views.

# 43. Anti-Pattern: Too Much Detail

A diagram can be accurate but unusable.

```text
250 nœuds + 700 arêtes
```

does not necessarily constitute a good architecture view.

The role of a diagram is to answer a question.

Examples:

- Who uses the system?
- What are the main containers?
- How does authentication proceed?
- Where are personal data stored?
- What is the network path of a request?

# 44. Anti-Pattern: Using Color as the Sole Semantics

Bad:

```text
rouge = critique
vert = interne
bleu = externe
```

without legend or text.

Prefer:

- labels;
- shapes;
- legend;
- accessible contrasts;
- color as an additional signal.

# 45. Accessibility

A diagram must remain understandable:

- in grayscale if possible;
- with sufficient contrast;
- without tiny fonts;
- with explicit labels;
- with a textual description in the documentation.

Textual representation here offers an advantage: it can often serve as a basis for an alternative explanation.

# 46. Concise Comparison

| Tool | Primary Strength | Source | Local | Recommended Usage |
|---|---|---:|---:|---|
| Mermaid | Markdown and documentation | DSL | yes | documentation diagrams |
| PlantUML | UML + broad ecosystem | DSL | yes | UML and technical documentation |
| D2 | general declarative diagrams | DSL | yes | general architecture/flow diagrams |
| Graphviz | graphs and layout | DOT | yes | generated/complex graphs |
| Structurizr | C4 multi-view model | DSL | yes | durable software architecture |
| Kroki | multi-engine API | multiple | yes, self-hosted | centralize rendering |
| DBML | database schemas | DSL | tool-dependent | relational modeling |
| WaveDrom | timing diagrams | WaveJSON | yes | digital electronics |
| State Machine Cat | state machines | smcat | yes | statecharts |
| Svgbob | ASCII to SVG | ASCII | yes | text-readable diagrams |
| Pikchr | geometric textual drawings | DSL | yes | precise/embedded diagrams |
| Penrose | constraint-based diagrams | 3 DSLs | yes | math/science |
| BPMN Sketch Miner | text-based BPMN sketches | DSL | service/tools | BPMN processes |

# 47. Decision Tree

```text
Quel est le besoin ?
│
├── Markdown simple
│   └── Mermaid
│
├── UML
│   └── PlantUML
│
├── architecture C4 multi-vues
│   └── Structurizr DSL
│
├── diagramme général déclaratif
│   └── D2
│
├── graphe algorithmique / dépendances
│   └── Graphviz DOT
│
├── schéma relationnel détaillé
│   └── DBML
│
├── chronogramme matériel
│   └── WaveDrom
│
├── machine à états spécialisée
│   └── State Machine Cat
│
├── BPMN échangeable
│   └── BPMN Sketch Miner / modeleur BPMN
│
├── ASCII lisible + SVG
│   └── Svgbob
│
└── domaines mathématiques à contraintes
    └── Penrose
```

# 48. Multi-Tool Repository Example

```text
project/
├── docs/
│   ├── architecture/
│   │   └── workspace.dsl
│   ├── database/
│   │   └── schema.dbml
│   ├── sequences/
│   │   ├── login.puml
│   │   └── checkout.puml
│   ├── hardware/
│   │   └── bus-timing.json
│   └── README.md
├── scripts/
│   └── render-diagrams.sh
└── compose.yaml
```

This organization accepts multiple DSLs while maintaining a homogeneous rendering process.

# 49. Team Convention Example

A simple policy could be:

```text
1. Mermaid pour les diagrammes directement incorporés aux README.
2. Structurizr DSL pour l'architecture C4 de référence.
3. PlantUML pour les séquences complexes et UML.
4. DBML pour les schémas relationnels.
5. SVG comme sortie générée.
6. Moteurs épinglés par version en CI.
7. Aucun diagramme confidentiel envoyé vers un renderer public.
```

The main advantage isn't the exact choice of tools, but the fact that the team doesn't have to decide again for each diagram.

# 50. Lab 1 — compare Mermaid, PlantUML, and D2

Model:

```text
Navigateur -> API -> PostgreSQL
                  -> Redis
```

## Required Work

1. create the diagram in Mermaid;
2. create it in PlantUML;
3. create it in D2;
4. compare line counts;
5. modify Redis to "Redis Cluster";
6. compare Git diffs;
7. compare layouts;
8. choose the preferred DSL and justify.

# 51. Lab 2 — consistent C4 architecture

With Structurizr DSL:

1. create a person `Customer`;
2. create the system `Shop`;
3. create three containers: Web, API, Database;
4. add the relationships;
5. generate a context view;
6. generate a containers view;
7. verify that a modified relationship in the model appears in the views.

Objective: observe the difference between **central model** and **independent diagrams**.

# 52. Lab 3 — relational model with DBML

Create:

```text
users
orders
order_items
products
```

Add:
- primary keys;
- foreign keys;
- indexes;
- many-to-many relationship between orders and products via `order_items`.

Then compare the information level with a simple Mermaid ER diagram.

# 53. Lab 4 — WaveDrom timing diagram

Describe:

```text
clk
request
acknowledge
data
```

with constraints:
1. `request` rises;
2. `acknowledge` arrives two cycles later;
3. `data` is valid only during acknowledgment.

The objective is to understand why a specialized DSL is more natural than a general-purpose diagram.

# 54. Lab 5 — local rendering pipeline

Create a repository containing:

```text
diagrams/
  architecture.d2
  sequence.puml
  schema.dbml
```

Then build a pipeline that produces:

```text
build/
  architecture.svg
  sequence.svg
  schema.svg
```

Constraints:
- no dependency on public services;
- explicit engine versions;
- repeatable generation;
- output reconstructible from Git.

# 55. Tool Selection Checklist

Before adding a new tool:
- [ ] What problem does it solve?
- [ ] Is there already a chosen DSL for this problem?
- [ ] Is the source readable?
- [ ] Is the project maintained?
- [ ] Does the rendering work locally?
- [ ] Can the version be locked?
- [ ] Is there a CLI, library, or container image available?
- [ ] Is the format exportable?
- [ ] Does the model contain useful semantics or only graphical layout?
- [ ] Can data be sent to an external service?
- [ ] Is the Git diff usable?
- [ ] Will the team still be able to edit this source in two years?

# 56. Diagram Review Checklist

- [ ] Does the title indicate what the view represents?
- [ ] Is the level of detail appropriate?
- [ ] Does the diagram answer a clear question?
- [ ] Are important relationships named?
- [ ] Are useful protocols indicated?
- [ ] Is the legend sufficient?
- [ ] Is the as-is/as-target status clear?
- [ ] Have obsolete elements been removed?
- [ ] Does the source compile in CI?
- [ ] Is the engine versioned?
- [ ] Are no secret information present?

# 57. Historical and Secondary Tools

The initial 2023 list contained many interesting projects. Some may still be useful, but they shouldn't all be considered default choices.

Among the secondary or historical families you might encounter:

- BlockDiag / SeqDiag / ActDiag / NwDiag;
- Nomnoml;
- Umple;
- ZenUML;
- WebSequenceDiagrams;
- js-sequence-diagrams;
- flowchart.js;
- railroad diagram generators;
- Graph::Easy;
- Markdeep;
- Diagon;
- interactive ASCII tools.

Best practice isn't to ignore them, but to verify before adoption:

```text
maintenance + licence + CLI + export + intégration + pérennité
```

# 58. What Has Changed Since the 2023 List

The landscape has evolved in several directions.

## 58.1 Generalist Tools Have Expanded Their Coverage

Mermaid now supports many more diagram families than just a simple flowchart/sequence/Gantt combination.

PlantUML also continues to offer a wide variety of UML and non-UML diagrams.

## 58.2 Model-as-Code Has Become More Visible

Structurizr explicitly promotes the **models as code** idea for C4, addressing the consistency problem between views.

## 58.3 Multi-Engine Gateways Simplify Integration

Kroki provides a common entry point for many engines, reducing the integration cost in AsciiDoc, Markdown, or generated documentation.

## 58.4 Specialized DSLs Remain Essential

DBML, WaveDrom, Penrose, or State Machine Cat show that a specialized DSL can be far more expressive than a universal language.

# 59. Default Recommendation for This Note Repository

For an Obsidian/Git-oriented technical documentation repository:

```text
Mermaid
```

is the first choice when the diagram is simple and directly linked to a Markdown note.

For UML or complex sequences:

```text
PlantUML
```

remains an excellent choice.

For structured C4 architecture:

```text
Structurizr DSL
```

is preferable if multiple views need to share the same model.

For highly specific needs, use the domain-specific DSL rather than forcing the diagram into Mermaid.

# 60. Summary

> [!summary]
> Textual modeling is useful because it transforms the diagram into a versionable, automatable, and reviewable artifact. But not all DSLs describe the same thing: Mermaid, PlantUML, D2, and DOT are mostly used as **diagram-as-code**, Structurizr as **model-as-code**, while DBML, WaveDrom, BPMN Sketch Miner, State Machine Cat, or Penrose express specialized domains. Kroki, on the other hand, is primarily a **multi-engine rendering gateway**. The right choice therefore depends on semantics, reproducibility, Git/CI integration, confidentiality, and the model's lifespan.

# References

## Primary References

- [Mermaid — Diagram Syntax](https://mermaid.js.org/intro/syntax-reference.html)
- [PlantUML](https://plantuml.com/)
- [D2 Documentation](https://d2lang.com/tour/intro/)
- [Graphviz — DOT Language](https://graphviz.org/doc/info/lang.html)
- [Structurizr DSL](https://docs.structurizr.com/dsl)
- [Structurizr — Getting started](https://docs.structurizr.com/getting-started)
- [Kroki Documentation](https://docs.kroki.io/kroki/)
- [Kroki — Diagram Types](https://docs.kroki.io/kroki/diagram-types/)
- [DBML Syntax](https://dbml.dbdiagram.io/docs/)
- [WaveDrom Tutorial](https://wavedrom.com/tutorial.html)
- [State Machine Cat](https://github.com/sverweij/state-machine-cat)
- [Svgbob](https://github.com/ivanceras/svgbob)
- [Pikchr User Manual](https://pikchr.org/home/doc/trunk/doc/userman.md)
- [Penrose Documentation](https://penrose.cs.cmu.edu/docs/ref)
- [BPMN Sketch Miner](https://www.bpmn-sketch-miner.ai/doc/)

## Permanence Notes

Web demonstration services and playground URLs change faster than the languages themselves. For this reason, this note deliberately prioritizes:

- official documentation sites;
- source repositories;
- command-line interfaces (CLIs);
- self-hostable engines;
- text-based formats that can be stored in Git.

# Appendix — Original List (2023)

> [!info] Appendix
> Commented list that constituted this note before the refactoring on August 31, 2026 (including Typograms, Diagon, and Markdeep), preserved as-is.

[Source](https://xosh.org/text-to-diagram/)
A comprehensive list of various text to diagram tools.

1.  **D2** [https://play.d2lang.com/](https://play.d2lang.com/)  
    all
    
2.  **Pikchr** [https://pikchr.org/home/pikchrshow](https://pikchr.org/home/pikchrshow)  
    all
    
3.  **Diagon** [https://arthursonzogni.com/Diagon](https://arthursonzogni.com/Diagon)  
    markdown-to-ascii  
    Source: [https://github.com/ArthurSonzogni/Diagon](https://github.com/ArthurSonzogni/Diagon)
    
4.  **Typograms** [https://code.sgo.to/typograms/](https://code.sgo.to/typograms/)  
    markdown, ascii-to-all
    
5.  **Markdeep** [https://casual-effects.com/markdeep/](https://casual-effects.com/markdeep/)  
    markdown, ascii-to-all
    
6.  **Svgbob** [https://ivanceras.github.io/svgbob-editor/](https://ivanceras.github.io/svgbob-editor/)  
    ascii-to-all
    
7.  **asciigrid** [https://mbarkhau.keybase.pub/asciigrid/](https://mbarkhau.keybase.pub/asciigrid/)  
    ascii-to-all  
    draw in ascii in left panel and see the diagram in right panel. uses svgbob
    
8.  **Archetype** [https://fatiherikli.github.io/archetype/](https://fatiherikli.github.io/archetype/)  
    ascii-drawing
    
9.  **Textik** [https://textik.com/](https://textik.com/)  
    ascii-drawing
    
10.  **ASCIIFlow** [http://asciiflow.com/](http://asciiflow.com/)  
    ascii-drawing
    
11.  **textik** [https://textik.com/](https://textik.com/)  
    ascii-drawing
    
12.  **fsymbols** [https://fsymbols.com/draw/](https://fsymbols.com/draw/)  
    ascii-drawing
    
13.  **Kroki** [https://kroki.io/](https://kroki.io/)  
    BlockDiag, SeqDiag, ActDiag, NwDiag, PacketDiag, RackDiag, BPMN, Bytefield, PlantUML, Ditaa, Erd, Excalidraw, GraphViz, Mermaid, Nomnoml, PlantUML, SvgBob, UMLet, Vega, Vega-Lite, WaveDrom
    
14.  **Cascade.page** [https://cascade.page/](https://cascade.page/)  
    timeline  
    Source: [https://github.com/kochrt/cascade.page](https://github.com/kochrt/cascade.page)
    
15.  **mscgen_js** [https://mscgen.js.org/](https://mscgen.js.org/)  
    sequence
    
16.  **BPMN Sketch Miner** [https://www.bpmn-sketch-miner.ai/](https://www.bpmn-sketch-miner.ai/)  
    BPMN/flow
    
17.  **dagre-svg** [https://andrewfulrich.gitlab.io/dagre-svg/](https://andrewfulrich.gitlab.io/dagre-svg/)  
    graph  
    Source: [https://gitlab.com/andrewfulrich/dagre-svg](https://gitlab.com/andrewfulrich/dagre-svg)
    
18.  **Webgraphviz** [http://www.webgraphviz.com/](http://www.webgraphviz.com/)  
    graphviz
    
19.  **Viz.js** [http://viz-js.com/](http://viz-js.com/)  
    graphviz
    
20.  **Edotor** [https://edotor.net/](https://edotor.net/)  
    graphviz
    
21.  **nomnoml** [http://www.nomnoml.com/](http://www.nomnoml.com/)  
    activity, class  
    Source: [https://github.com/skanaar/nomnoml](https://github.com/skanaar/nomnoml)
    
22.  **CodeUML** [http://codeuml.com/](http://codeuml.com/) (dead)  
    uml  
    Source: [https://github.com/oazabir/codeuml](https://github.com/oazabir/codeuml)
    
23.  **yuml** [https://yuml.me/diagram/scruffy/class/draw](https://yuml.me/diagram/scruffy/class/draw)  
    uml
    
24.  **PlantText** [http://www.planttext.com/planttext](http://www.planttext.com/planttext)  
    activity, class, component, object, use case, state, graphviz, sequence, gui, earth
    
25.  **PlantUML** [http://www.plantuml.com/plantuml/uml/](http://www.plantuml.com/plantuml/uml/)  
    activity, class, component, object, use-case, sequence, state, deployment, timing, gui, archimate, gantt, mindmap, tree, math, entity-relationship
    
26.  **Umple Online** [http://cruise.site.uottawa.ca/umpleonline/](http://cruise.site.uottawa.ca/umpleonline/)  
    class, state, composite
    
27.  **ZenUML** [https://app.zenuml.com/](https://app.zenuml.com/)  
    sequence
    
28.  **DotUML** [https://dotuml.com/playground.html](https://dotuml.com/playground.html)  
    class, use case, sequence, state, deployment, graphviz
    
29.  **QuickDBD** [https://app.quickdatabasediagrams.com/#/](https://app.quickdatabasediagrams.com/#/)  
    entity-relationship
    
30.  **dbdiagram** [https://dbdiagram.io/d](https://dbdiagram.io/d)  
    entity-relationship
    
31.  **WebSequenceDiagrams** [https://www.websequencediagrams.com/](https://www.websequencediagrams.com/)  
    sequence
    
32.  **SVG Sequence Diagram** [http://sullerandras.github.io/SVG-Sequence-Diagram/](http://sullerandras.github.io/SVG-Sequence-Diagram/)  
    sequence
    
33.  **JUMLY** [http://jumly.tmtk.net](http://jumly.tmtk.net) (dead)  
    sequence  
    Source: [https://github.com/tmtk75/jumly](https://github.com/tmtk75/jumly)
    
34.  **js sequence diagrams** [http://bramp.github.io/js-sequence-diagrams/](http://bramp.github.io/js-sequence-diagrams/)  
    sequence
    
35.  **swimlanes** [https://swimlanes.io/](https://swimlanes.io/)  
    sequence
    
36.  **SequenceDiagram** [https://sequencediagram.org/](https://sequencediagram.org/)  
    sequence
    
37.  **GraphUp** [https://graphup.co/](https://graphup.co/) (broken)  
    sequence, gantt
    
38.  **Diagwiz** [https://diagwiz.io/playground/](https://diagwiz.io/playground/)  
    ascii sequence
    
39.  **Text Diagram** [http://weidagang.github.io/text-diagram/](http://weidagang.github.io/text-diagram/)  
    ascii sequence  
    Source: [https://github.com/weidagang/text-diagram](https://github.com/weidagang/text-diagram)
    
40.  **ASCII Sequence Diagram Creator** [https://textart.io/sequence](https://textart.io/sequence)  
    ascii sequence
    
41.  **Chart Mage** [http://chartmage.com/index.html](http://chartmage.com/index.html)  
    sequence, flow
    
42.  **flowchart.js** [http://flowchart.js.org/](http://flowchart.js.org/)  
    flow
    
43.  **drawthe** [http://go.drawthe.net/](http://go.drawthe.net/)  
    network  
    Source: [https://github.com/cidrblock/drawthe.net](https://github.com/cidrblock/drawthe.net)
    
44.  **mermaid** [https://mermaid-js.github.io/mermaid-live-editor/](https://mermaid-js.github.io/mermaid-live-editor/)  
    flow, sequence, class, state, entity-relationship, gantt, pie, journey
    
45.  **Diagram.codes** [https://www.diagram.codes/](https://www.diagram.codes/)  
    flow, sequence, graph, tree, onion, stack, system, timeline, mindmap
    
46.  **Blockdiag** [http://interactive.blockdiag.com/](http://interactive.blockdiag.com/)  
    block, activity, network, rack/stack, packet
    
47.  **state machine cat** [https://state-machine-cat.js.org/](https://state-machine-cat.js.org/)  
    state  
    Source: [https://github.com/sverweij/state-machine-cat](https://github.com/sverweij/state-machine-cat)
    
48.  **XState Visualizer** [https://xstate.js.org/viz/](https://xstate.js.org/viz/)  
    state  
    Source: [https://github.com/davidkpiano/xstate](https://github.com/davidkpiano/xstate)
    
49.  **MetaUML** [https://metauml.denksoft.com](https://metauml.denksoft.com) (dead)
    
50.  **Railroad Diagram Generator** [http://www.bottlecaps.de/rr/ui#_StringLiteral](http://www.bottlecaps.de/rr/ui#_StringLiteral)  
    railroad/syntax
    
51.  **Gleek** [https://www.gleek.io/](https://www.gleek.io/)  
    architecture, sequence, entity-relationship, class
    
52.  **Ilograph** [https://app.ilograph.com/](https://app.ilograph.com/)  
    architecture
    
53.  **Structurizr** [https://structurizr.com/dsl](https://structurizr.com/dsl)  
    architecture
    
54.  **Penrose** [https://github.com/penrose/penrose](https://github.com/penrose/penrose)  
    penrose
    
55.  **code2flow** [https://app.code2flow.com/](https://app.code2flow.com/)  
    flow
    
56.  **flowchart.fun** [https://flowchart.fun/](https://flowchart.fun/)  
    flow
    
57.  **WaveDrom** [https://wavedrom.com/editor.html](https://wavedrom.com/editor.html)  
    timing
    
58.  CLI Text to Diagram Tools
    
	1. **perl graph-easy** 
[http://bloodgate.com/perl/graph/index.html](http://bloodgate.com/perl/graph/index.html) #cli  
        flow  
        Doc: [https://developpaper.com/recommend-a-tool-for-making-ascii-flow-chart-graph-easy](https://developpaper.com/recommend-a-tool-for-making-ascii-flow-chart-graph-easy)  
        Example: `graph-easy <<< [node 1]->[some text]-[this][node 1]->[branch]`

## Open Source Libraries
Graphical modeling and rendering: [bpmn-js](https://github.com/bpmn-io/bpmn-js)
