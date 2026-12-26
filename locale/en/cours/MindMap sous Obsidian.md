---
schema_version: 1
uid: 01M02EX5BSV780GSPX5EH5HYFK
titre: Mind Maps in Obsidian
aliases:
- MindMap sous Obsidian
- Carte mentale sous Obsidian
- Mind map Obsidian
- Mindmap dans Obsidian
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- obsidian
- cartes-mentales
- visualisation
- markdown
- canvas
- mermaid
- markmind
- excalidraw
resume: 'Comprehensive course on mind maps in Obsidian: choice between Markdown/MarkMind, Canvas, Mermaid, and Excalidraw, migration from the old Enhanced MindMap, designing useful maps, integration with the graph, automation, export, synchronization, accessibility, and best practices for sustainability.'
niveau: intermediaire
prerequis:
- '[[Obsidian]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-02-03
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BS1WBY3KQDJ6T64Y03
empreinte_source: 6d24f558df3cec350193eeff98b29c4f
---

# Mind Maps in Obsidian

> [!abstract] Objective
> Build useful and lasting mind maps in Obsidian without blindly relying on a single plugin. By the end of this course, you'll know how to choose between a Markdown-derived map, MarkMind, Canvas, Mermaid, and Excalidraw, migrate old notes using `mindmap-plugin: basic`, integrate maps into your knowledge graph, version the sources, and avoid common pitfalls of overly large or purely decorative maps.

See also: [[Obsidian]], [[Mermaid pour Obsidian]], [[Excalidraw]], [[Outils de modélisation textuels]].

---

## 1. Why Use a Mind Map in Obsidian?

A **mind map** primarily represents information in a hierarchical form: a central topic, main branches, and increasingly detailed sub-branches.

It's useful when you want to:

- explore a topic before writing;
- memorize a structure;
- synthesize a course;
- prepare a presentation;
- clarify project dependencies;
- transform a textual outline into a visual representation;
- navigate a section of your Obsidian vault.

However, a mind map is **not** the right tool for representing all types of relationships.

A truly networked structure with many cross-relations quickly becomes unreadable in mind map format.

In such cases, it may be preferable to use:

- Canvas;
- a knowledge graph;
- a Mermaid diagram;
- PlantUML;
- Excalidraw;
- a table or Obsidian Database.

> [!important]
> A good mind map does not replace source notes. In a durable vault, the map serves mainly as a **view**, **outline**, or **entry point** to information that remains stored in persistent notes.

---

## 2. The Most Important Principle: Separate Source from View

A map can be stored in two main ways.

### 2.1 The Map Is the Data

The drawing itself contains the information.

Examples:

- a Canvas;
- an Excalidraw drawing;
- a MarkMind map in rich mode.

Advantages:

- great visual freedom;
- direct visual editing;
- intuitive movement;
- pleasant presentation.

Disadvantages:

- Git diffs less readable;
- risk of being locked into a format or plugin;
- text search sometimes less natural;
- automation more complex.

### 2.2 Text Is the Data, the Map Is a View

A Markdown note remains the source of truth, and a tool generates the map.

Examples:

- MarkMind in basic mode;
- plugins based on Markmap;
- Mermaid `mindmap`;
- external Markdown → SVG transformation.

Advantages:

- text readable without plugin;
- excellent Git efficiency;
- easy to search;
- easy to reuse;
- greater longevity.

Disadvantages:

- less flexible layout;
- Markdown hierarchy imposes structure;
- some advanced visual features are limited.

### 2.3 Design Rule

For knowledge meant to last, prefer as much as possible:

> **Markdown as source → map as projection.**

For brainstorming or free visual design:

> **Canvas or Excalidraw can become the primary source.**

---

## 3. The Four Main Families of Solutions

As of 2026, it's useful to distinguish four approaches.

| Need | Primary Solution | Source of Truth | Third-Party Plugin | Git |
|---|---|---|---|---|
| transform a Markdown outline into a map | MarkMind basic / Markmap plugin | Markdown | yes | excellent |
| freely build a visual map with notes | Canvas | `.canvas` JSON | no, native plugin | medium |
| describe a map in plain text | Mermaid `mindmap` | Markdown | no for base Mermaid | excellent |
| freely draw and heavily enrich | Excalidraw | Markdown/Excalidraw JSON | yes | medium |

Therefore, there is no single "MindMap feature in Obsidian."

---

## 4. Quick Decision

### Choose MarkMind basic if

- the structure already exists in Markdown;
- we want to edit alternately between text and map;
- the branches are truly hierarchical;
- we want to keep a source that is easily diffable.

### Choose Canvas if

- we want to manipulate Obsidian notes as maps;
- multiple types of relationships coexist;
- spatial arrangement matters;
- we want to avoid a community plugin.

### Choose Mermaid if

- we want a fully textual block;
- the map must be reproducible;
- the diagram must live within a note;
- direct visual editing is not necessary.

### Choose Excalidraw if

- graphical form is important;
- we want to draw by hand;
- we want to combine text, arrows, images, icons, and sketches;
- the structure is not solely hierarchical.

### Choose Multiple Tools

A single vault can perfectly use:

- Mermaid for versioned technical diagrams;
- Canvas for exploration;
- Excalidraw for freeform visuals;
- MarkMind to transform a Markdown outline into a map.

The problem is not using multiple tools.

The problem arises when **the same information is duplicated across multiple independent sources**.

---

# Part I — Structuring a Useful Mind Map

## 5. A Mind Map is First and Foremost a Hierarchy

A simple mind map can be described as a tree.

```text
Sujet
├── Branche A
│   ├── A1
│   └── A2
└── Branche B
    ├── B1
    └── B2
```

This structure has:

- a root;
- nodes;
- parent/child relationships;
- depth levels.

It does not naturally express crosswise relationships.

---

## 6. Hierarchy by Markdown Headings

A note can directly serve as a skeleton.

```markdown
# Réseaux

## Modèle OSI

### Couche physique

### Couche liaison

### Couche réseau

## TCP/IP

### Internet

### Transport

### Application
```

The depth of headings creates a very clear hierarchy.

---

## 7. Hierarchy by Lists

Nested lists are often even more suitable.

```markdown
- Réseaux
  - OSI
    - Physique
    - Liaison
    - Réseau
  - TCP/IP
    - Internet
    - Transport
    - Application
```

This format is compact and easy to convert into a map.

---

## 8. Avoid Overloading Nodes

A node should ideally contain:

- a concept;
- a keyword;
- a short phrase;
- optionally a link.

Avoid:

```text
La couche transport permet la communication de bout en bout entre les applications et elle peut utiliser TCP ou UDP en fonction des besoins de fiabilité et de latence.
```

Prefer:

```text
Transport
├── bout en bout
├── TCP
└── UDP
```

The linked note can contain the full explanation.

---

## 9. Use Obsidian Links as Entry Points

Example:

```markdown
- Réseaux
  - [[Modèle OSI]]
  - [[TCP]]
  - [[UDP]]
  - [[DNS]]
```

The map then becomes a **visual index**.

This model is much more sustainable than copying the same paragraphs into the map.

---

## 10. Mind Map and MOC

A **Map of Content** or MOC is a note serving as a thematic index.

The same note can be:

- read as a Markdown outline;
- displayed as a mind map;
- used as a thematic entry page.

Example:

```markdown
# MOC Linux

- [[Linux]]
  - [[Noyau Linux]]
  - [[systemd]]
  - [[Namespaces Linux]]
  - [[cgroups]]
  - [[Les distributions Linux]]
```

---

# Part II — MarkMind

## 11. Positioning of MarkMind

**MarkMind** is a community Obsidian plugin specialized in:

- mind maps;
- outline views;
- table views;
- certain presentation functions;
- integration of linked content.

As of 2026, the project continues to be published and maintained.

The current branch notably distinguishes:

- the `basic` mode;
- the `rich` mode.

The `basic` mode maintains a strong link to Markdown structure.

The `rich` mode allows greater graphical freedom and stores additional data.

---

## 12. The `mindmap-plugin` Property

The old guide used:

```yaml
mindmap-plugin: basic
```

This property **is not a general Obsidian property**.

It belongs to the Enhanced MindMap / MarkMind plugin family.

Therefore, it should not be automatically added to all notes in the vault.

It only makes sense on a note intended to be interpreted by a compatible plugin.

---

## 13. Create a Basic MarkMind Map

A minimal note might look like:

```markdown
---
mindmap-plugin: basic
---

# Linux

## Noyau

### Processus

### Mémoire

## Espace utilisateur

### systemd

### shell
```

The plugin interprets the hierarchy as a mind map.

---

## 14. List Variant

```markdown
---
mindmap-plugin: basic
---

# Linux

- Noyau
  - processus
  - mémoire
  - réseau
- Espace utilisateur
  - systemd
  - shell
```

The result is often more natural for a pure mind map.

---

## 15. Basic Mode: Major Advantage

The main advantage of the basic mode is that the content remains understandable without the plugin.

If MarkMind disappears, the note remains:

- Markdown;
- indexable;
- readable;
- versionable;
- transformable with another tool.

This is an excellent principle of document resilience.

---

## 16. Outline view

MarkMind can use an outline representation.

Example of property:

```yaml
---
mindmap-plugin: basic
display-mode: outline
---
```

The outline is useful for:

- writing quickly;
- moving sections;
- working with the keyboard;
- preparing a lesson plan.

---

## 17. Table view

Another variant is:

```yaml
---
mindmap-plugin: basic
display-mode: table
---
```

This view is useful when the structure becomes semi-tabular.

> [!note]
> These properties are specific to MarkMind. They should not be confused with generic Obsidian properties.

---

## 18. Rich mode

Rich mode uses:

```yaml
---
mindmap-plugin: rich
---
```

It notably allows, depending on the version:

- free nodes;
- summaries;
- boundaries;
- associated links;
- richer layout;
- presentation features.

However, it's important to understand the trade-off:

> The richer the map visually, the more the structure depends on the plugin.

---

## 19. Rich mode and longevity

Rich content may include serialized data that you don't want to edit manually.

For important information, it's best to keep:

1. knowledge in Markdown notes;
2. the rich map as a view or presentation support.

---

## 20. Free and advanced features

The MarkMind project distinguishes between free features and advanced features associated with a license/activation.

The `basic` mode is part of the documented free functions.

Some advanced features of `rich`, PDF annotation, or PDF export may depend on the project's offering at the time of use.

> [!warning]
> Do not build an institutional workflow around a commercial feature without verifying its status, license, and functionality in the version actually installed.

---

## 21. Shortcuts: don't memorize a fixed list

Shortcuts evolve with versions.

In modern versions of MarkMind, you'll find actions such as:

- creating a child node;
- indenting/unindenting;
- moving a node;
- expanding/collapsing;
- recentering the map;
- changing certain layouts.

The best practice is to search for commands in the **command palette** and customize shortcuts if the workflow is frequent.

---

## 22. Efficient keyboard workflow

An efficient method:

1. first write the structure in Markdown or Outline;
2. verify the hierarchy;
3. open the MindMap view;
4. move only branches that require reorganization;
5. return to Markdown to write detailed content.

This method is often faster than entering everything graphically.

---

## 23. Text/map synchronization

A map derived from a note avoids two independent sources.

You can work with two panes:

- left: Markdown;
- right: mind map.

This old trick remains excellent.

It allows you to simultaneously maintain:

- the precision of the text;
- the global view of the structure.

---

# Part III — Old Enhanced MindMap

## 24. Enhanced MindMap: historical context

The old note referred to **Enhanced MindMap**.

This plugin already used a property of the type:

```yaml
mindmap-plugin: basic
```

and allowed switching between a Markdown note and a mental view.

Its model influenced MarkMind.

---

## 25. Why no longer recommend it as the primary solution

The historical Enhanced MindMap repository is based on an outdated foundation and itself documents limited Markdown support.

The historical code also uses outdated Obsidian dependencies and API.

For a new installation in 2026, it's safer to consider:

- MarkMind if you want this family of functionality;
- Mermaid for pure text;
- Canvas for a native solution;
- Excalidraw for freehand drawing.

## 26. Migrating from an old Enhanced MindMap note

Old note:

```yaml
---
mindmap-plugin: basic
---
```

Steps:

1. Save the vault;
2. Open the note in Markdown;
3. Verify that its content remains valid;
4. Disable the old plugin;
5. Install MarkMind if you wish to keep this workflow;
6. Test the note on a copy;
7. Check titles, lists, and links;
8. Only then migrate other notes.

---

## 27. Never perform a large-scale migration without testing

Some old notes may contain:

- specific YAML;
- non-standard syntax;
- rich data;
- historical links;
- external resources.

First test on a few representative files.

---

# Part IV — Obsidian's Native Canvas

## 28. Canvas is a core plugin

Canvas is a **native plugin** of Obsidian.

It provides a 2D space where you can place:

- notes;
- text cards;
- images;
- PDFs;
- files;
- web pages.

Elements can be connected and grouped.

---

## 29. `.canvas` format

Obsidian saves Canvas in files:

```text
nom.canvas
```

The format is based on **JSON Canvas**, an open format.

This improves interoperability compared to an opaque binary format.

---

## 30. Canvas as a mind map

To build a mind map:

1. Create a central node;
2. Create main branches around it;
3. Connect the cards;
4. Create sub-branches;
5. Optionally group families.

Canvas is particularly useful when nodes themselves are vault notes.

---

## 31. Advantage of Canvas: notes remain notes

A Canvas card can directly reference:

```text
[[Note A]]
[[Note B]]
[[Note C]]
```

Detailed information thus remains in Markdown files.

Canvas becomes a **spatial map** of the vault.

---

## 32. Limitation: no native mental auto-layout equivalent to MarkMind

Canvas is intentionally free.

Do not approach it as a tool that automatically transforms a Markdown hierarchy into perfectly arranged branches.

It is a 2D layout tool.

This freedom is a strength for complex networks, but requires more manual layout.

---

## 33. Text cards vs notes

Canvas supports embedded text cards.

They are useful for:

- temporary annotations;
- titles;
- small labels.

If a text card contains information you want to keep, it often makes sense to convert it into a note.

Why?

Because a note:

- appears in backlinks;
- is searchable as an independent file;
- can be linked anywhere;
- is easier to reuse.

---

## 34. Canvas groups

Groups let you organize several cards visually.

Example:

```text
[ Linux ]

┌────────────────────────────┐
│ Noyau                      │
│   Processus                │
│   Mémoire                  │
└────────────────────────────┘

┌────────────────────────────┐
│ Espace utilisateur         │
│   systemd                  │
│   shell                    │
└────────────────────────────┘
```

---

## 35. Labeled connections

An arrow can represent something other than a parent/child link.

Examples of labels:

- depends on;
- produces;
- uses;
- replaces;
- implements;
- is an example of.

Once these relationships become numerous, we gradually move from a mind map toward a **conceptual graph**.

---

## 36. When to prefer Canvas over MarkMind

Prefer Canvas if:

- information is not strictly hierarchical;
- branches cross;
- nodes are notes, PDFs, or images;
- manual spatial positioning is required;
- you want to stick with Obsidian's core plugins.

---

# Part V — Mermaid mindmap

## 37. A pure text mind map

Mermaid can represent a mind map from an indented syntax.

Example:

```mermaid
mindmap
  root((Linux))
    Noyau
      Processus
      Mémoire
      Réseau
    Espace utilisateur
      systemd
      Shell
```

---

## 38. Why Mermaid is interesting

The block remains text.

It is:

- readable in Git;
- modifiable with any editor;
- reproducible;
- integrated into a Markdown note;
- easy to generate automatically.

---

## 39. Important limitation

The Mermaid documentation still indicates that the `mindmap` diagram retains some experimental aspects, particularly around certain integrations.

Therefore, it is advisable to avoid relying on highly specific features without testing the Mermaid version embedded in Obsidian.

See course [[Mermaid pour Obsidian]].

---

## 40. Indentation defines the hierarchy

Example:

```mermaid
mindmap
  Root
    A
      B
      C
    D
```

The logical structure is:

```text
Root
├── A
│   ├── B
│   └── C
└── D
```

---

## 41. Node shapes

Mermaid supports multiple shapes depending on the syntax.

Example:

```mermaid
mindmap
  root((Système))
    [Entrées]
    (Traitement)
    {{Sorties}}
```

The exact support for shapes must be tested in the version being used.

---

## 42. Mermaid for documentation, not for mouse drawing

Mermaid is particularly suitable when:

- the diagram belongs to the documentation;
- its source needs to be reviewed in a pull request;
- the content is generated by a script;
- manual layout should be avoided.

It is less suitable for tactile and free-form brainstorming.

---

## 43. Automatic generation

An AI or script can easily produce:

```text
mindmap
  Sujet
    Branche A
    Branche B
```

But it is necessary to verify:

- the hierarchy;
- omissions;
- duplicates;
- the depth level;
- overly long phrasing.

---

# Part VI — Excalidraw as a mind map

## 44. Excalidraw is not limited to mind maps

Excalidraw provides a free drawing canvas.

It can be used to create:

- a mind map;
- an architecture diagram;
- a sketch;
- a storyboard;
- visual annotations.

See [[Excalidraw]].

---

## 45. Why choose Excalidraw

Excalidraw is excellent when you want to:

- draw with a stylus;
- use shapes;
- add images;
- make visual annotations;
- create a deliberately "hand-drawn" rendering;
- freely reorganize the map.

---

## 46. Limitation for Git

A large drawing is less pleasant to read in a diff than a Markdown outline.

A visual change can produce many structural changes.

For software documentation reviewed in Git, Mermaid or Markdown-first approaches remain often more suitable.

---

## 47. Referencing notes from Excalidraw

The Excalidraw plugin for Obsidian allows integrating Obsidian's linking ecosystem.

A well-structured map can thus serve as a visual entry point to detailed notes.

The principle remains:

> The drawing organizes; the notes explain.

---

# Part VII — Lightweight Markmap plugins

## 48. Markmap principle

**Markmap** transforms a Markdown structure into an SVG mind map.

Several community Obsidian plugins build on this idea.

Their benefits:

- Markdown source;
- automatic rendering;
- simplicity;
- minimal specific data in the note.

---

## 49. Mind Map+ and similar plugins

Plugins of the **Mind Map+** type offer a view of the current note as a Markmap.

They may provide, depending on the version:

- preview of the current note;
- pinned view;
- image copy;
- SVG copy;
- SVG saving.

They are suited for a simple need:

> "I want to see my Markdown outline as a map."

---

## 50. Attention to plugin maintenance

Before adopting a community plugin, verify:

1. date of the latest version;
2. repository activity;
3. number of open issues;
4. compatibility with Obsidian version;
5. mobile functionality;
6. storage format;
7. ability to uninstall without losing data.

---

# Part VIII — Designing the Markdown source

## 51. One concept per node

Bad:

```markdown
- Docker permet d'exécuter des applications dans des conteneurs et utilise des namespaces et cgroups du noyau Linux
```

Better:

```markdown
- Docker
  - conteneurs
  - namespaces
  - cgroups
```

Then:

```markdown
- [[Docker]]
  - [[Namespaces Linux]]
  - [[cgroups]]
```

---

## 52. Reasonable depth

A map with 12 levels is technically possible but rarely useful.

A practical rule:

- 2 to 4 visible levels for a summary;
- detail the rest in linked notes.

---

## 53. Reasonable width

A node with 40 children becomes difficult to read as well.

Group branches.

Bad:

```text
Linux
├── commande 1
├── commande 2
├── commande 3
├── ...
└── commande 40
```

Better:

```text
Linux
├── Fichiers
├── Processus
├── Réseau
├── Stockage
└── Sécurité
```

---

## 54. Homogeneous names

Avoid mixing:

```text
Linux
├── Le noyau Linux gère le matériel
├── fichiers
└── Comment fonctionne le réseau ?
```

Prefer:

```text
Linux
├── Noyau
├── Fichiers
└── Réseau
```

---

## 55. Verbs for process maps

For a process, use verbs:

```text
Déployer
├── Construire
├── Tester
├── Publier
└── Observer
```

---

## 56. Names for taxonomies

For a taxonomy, use names:

```text
Stockage
├── Bloc
├── Objet
└── Fichier
```

---

# Part IX — Mind maps for learning

## 57. The mind map as a retrieval exercise

A map is more useful if you first try to reconstruct it **without looking at the course**.

Workflow:

1. Close the source;
2. Write the central topic;
3. Reconstruct branches from memory;
4. Open the course;
5. Correct in color or in Git;
6. Repeat the exercise later.

This turns the map into an active retrieval tool.

See [[Apprendre]].

---

## 58. Avoid passive copying

Mechanically turning each course title into a map can produce a nice image without real learning.

The value comes from:

- selecting;
- hierarchizing;
- reformulating;
- connecting;
- reconstructing.

---

## 59. Revision map

A revision map should be smaller than the course.

Example:

```text
Git
├── objets
│   ├── blob
│   ├── tree
│   └── commit
├── branches
├── remotes
└── workflows
```

Each branch can point to a detailed note.

---

# Part X — Mind maps for designing a course

## 60. Build the plan before writing

Workflow:

```text
Sujet
↓
carte mentale
↓
plan Markdown
↓
chapitres
↓
exemples
↓
exercices
```

The map forces you to identify major categories before writing prose.

---

## 61. Curriculum map

Example:

```text
Python
├── Syntaxe
├── Types
├── Fonctions
├── Objets
├── Exceptions
├── Tests
└── Packaging
```

You can then link each branch to a course note.

---

## 62. Identify prerequisites

A strictly hierarchical map is not always sufficient for prerequisites.

Example:

```text
FastAPI
├── Python
├── HTTP
└── Pydantic
```

But if dependencies become cross-referenced, Canvas or Mermaid flowcharts are more appropriate.

---

# Part XI — Mind maps for projects

## 63. Project decomposition

```text
Projet
├── Produit
│   ├── besoins
│   └── UX
├── Technique
│   ├── backend
│   ├── frontend
│   └── infrastructure
├── Sécurité
└── Exploitation
```

---

## 64. Do not confuse mind map and planning

A mind map shows a structure.

It does not express well:

- dates;
- durations;
- temporal dependencies;
- critical path.

For that, use:

- Gantt;
- Kanban;
- calendar;
- project management tool.

---

# Part XII — Git and versioning

## 65. Markdown: excellent for Git

A change:

```diff
 - Linux
   - Noyau
+    - eBPF
   - systemd
```

is very easy to review.

---

## 66. Canvas: diffable JSON but noisier

A `.canvas` file is JSON.

It can be versioned, but moving a map changes its coordinates.

A simple graphical move can therefore produce a diff without conceptual change.

---

## 67. Excalidraw: richer, less human-readable diff

Same principle: the file is versionable, but the diff is less pleasant than a Markdown list.

---

## 68. Git recommendation

For a map used in software documentation:

1. Prefer Markdown/Mermaid for structure;
2. Generate the rendering;
3. Version the rendering only if necessary;
4. Avoid PNG exports as the sole source.

---

## 69. Do not store only an image

A file:

```text
architecture.png
```

without source is hard to maintain.

Prefer:

```text
architecture.md
```

or:

```text
architecture.excalidraw.md
```

or:

```text
architecture.canvas
```

depending on the tool.

---

# Part XIII — Synchronization

## 70. Multi-device synchronization

A map can be edited simultaneously on:

- computer;
- phone;
- tablet.

This increases the risk of conflicts.

---

## 71. Markdown reduces conflicts

Conflicts on a small Markdown file are often easy to resolve.

Example:

```diff
[version locale]
- Réseau
  - TCP
[version distante]
- Réseau
  - UDP
```

You can merge:

```markdown
- Réseau
  - TCP
  - UDP
```

---

## 72. Visual files and conflicts

For Canvas or Excalidraw, manual merging can be much less intuitive.

Avoid editing the same drawing in parallel on two devices without synchronization.

---

# Part XIV — Mobile and tablet

## 73. A mobile map must remain manageable

On small screens:

- limit depth;
- collapse branches;
- avoid very long text;
- zoom into a section;
- prefer one map per topic.

---

## 74. Stylus

For a tablet with a stylus, Excalidraw may feel more natural than Mermaid or a text-based map.

The choice depends on the cognitive mode:

- Write/restructure → Markdown/MarkMind;
- Draw/explore → Excalidraw.

---

# Part XV — Accessibility

## 75. A map should not be the sole representation

A purely visual representation may cause issues for:

- screen readers;
- text-based displays;
- simplified exports;
- RAG engines;
- full-text search.

Maintain a parallel textual structure when the information is important.

---

## 76. Color

Never encode differences solely by color.

Bad:

```text
rouge = obligatoire
vert = facultatif
```

Prefer labels instead:

```text
[OBLIGATOIRE]
[FACULTATIF]
```

---

## 77. Contrast

For an exported map:

- check contrast;
- avoid light gray text;
- test in both light and dark themes;
- verify print output.

---

# Part XVI — Security of Community Plugins

## 78. An Obsidian plugin executes code

A community plugin is not just a theme.

It can access the vault and execute JavaScript within the Obsidian environment.

Before installation:

- verify the repository;
- verify the author;
- verify maintenance;
- limit unnecessary plugins;
- back up the vault.

---

## 79. Sensitive Data

Avoid automatically sending to a remote service:

- secrets;
- personal data;
- client documents;
- credentials;
- API keys.

A mind map can contain as much sensitive information as a regular note.

---

# Part XVII — Performance

## 80. Symptoms of an overly large map

- slow zooming;
- jerky movement;
- long opening time;
- difficult export;
- confusing navigation.

---

## 81. Split into sub-maps

Instead of:

```text
Informatique
└── 800 nœuds
```

Do:

```text
Informatique
├── [[MOC Réseaux]]
├── [[MOC Systèmes]]
├── [[MOC Développement]]
└── [[MOC IA]]
```

Each MOC can have its own map.

---

## 82. Progressive map

Start with main branches.

Add detail only if:

- it is visually useful;
- it does not already exist in a linked note;
- the map remains navigable.

---

# Part XVIII — Automation

## 83. Generate a map from note headings

Pseudocode:

```text
lire le Markdown
pour chaque titre :
    récupérer son niveau
    créer un nœud
    l'attacher au dernier titre de niveau inférieur
rendre la carte
```

This is the principle behind many Markdown → mind map tools.

---

## 84. Generate a Mermaid map via script

Minimal Python example:

```python
items = {
    "Linux": {
        "Noyau": ["Processus", "Mémoire"],
        "Userspace": ["systemd", "Shell"],
    }
}

print("mindmap")
print("  root((Linux))")
print("    Noyau")
print("      Processus")
print("      Mémoire")
print("    Userspace")
print("      systemd")
print("      Shell")
```

---

## 85. Templater

A template can automatically create a note intended for MarkMind.

Example:

```markdown
---
mindmap-plugin: basic
---

# <% tp.file.title %>

- Idée principale 1
- Idée principale 2
- Idée principale 3
```

---

## 86. QuickAdd

QuickAdd can be used to quickly create:

- a new MOC;
- a brainstorming note;
- a project map;
- a MarkMind template.

---

## 87. AI: Generate an initial outline

An AI can propose:

```text
Sujet
├── définition
├── concepts
├── exemples
├── limites
└── exercices
```

But the hierarchy must be manually verified.

---

## 88. AI: Do not confuse generation and comprehension

A map generated instantly may be correct without having been understood.

For learning:

1. build an initial map yourself;
2. then ask the AI to critique it;
3. compare;
4. correct;
5. rebuild from memory.

---

# Part XIX — Interoperability

## 89. Interesting Formats

Depending on the tools, you may encounter:

- Markdown;
- SVG;
- PNG;
- PDF;
- `.canvas` / JSON Canvas;
- Excalidraw formats;
- XMind formats;
- OPML.

Exact import/export support depends on the plugin version.

---

## 90. SVG as an export format

For a generated map, SVG is often preferable to PNG:

- vector-based;
- zoom without pixelation;
- text sometimes recoverable;
- good for the web.

---

## 91. PNG

PNG is practical for:

- quick sharing;
- embedding in tools that don't handle SVG;
- producing a static image.

But it is not a good editable source.

---

## 92. PDF

PDF is suitable for:

- printing;
- sending a static version;
- archiving a rendered output.

Still, keep the original source.

---

# Part XX — Detailed Comparison

## 93. Markdown / MarkMind basic

**Strengths**:

- textual source;
- keyboard-friendly;
- Git;
- search;
- mind map and outline in the same file.

**Weaknesses**:

- plugin dependency for the view;
- less flexible layout;
- primarily tree-based hierarchy.

---

## 94. MarkMind rich

**Strengths**:

- visual editing;
- advanced features;
- free nodes;
- presentation.

**Weaknesses**:

- stronger plugin dependency;
- some features may be commercial;
- data harder to read outside the plugin.

---

## 95. Canvas

**Strengths**:

- native;
- open JSON Canvas format;
- notes and media;
- free network.

**Weaknesses**:

- manual arrangement;
- less efficient for instantly generating a tree from Markdown.

---

## 96. Mermaid

**Strengths**:

- plain text;
- reproducible;
- Git;
- integrable into a note.

**Weaknesses**:

- no native WYSIWYG editing;
- dependency on Mermaid engine version;
- automatic layout.

---

## 97. Excalidraw

**Strengths**:

- graphical freedom;
- drawing;
- stylus;
- images;
- visual thinking.

**Weaknesses**:

- diff less readable for Git;
- structure harder to automate;
- risk of aesthetically pleasing but hard-to-maintain maps.

---

# Part XXI — Anti-patterns

## 98. Single giant map

Anti-pattern:

```text
Tout mon savoir
└── des milliers de nœuds
```

Why it fails:

- navigation;
- maintenance;
- performance;
- memorization;
- readability.

---

## 99. Copying the entire course

A mind map is not a horizontal layout of the complete course.

It should select the essential structure.

---

## 100. An image without source

Avoid keeping only:

```text
mindmap-final-v12-definitif.png
```

Keep the source.

---

## 101. Relying on an unmaintained plugin

A note that can no longer be read without an abandoned plugin is fragile.

Prefer formats that remain understandable without the plugin.

---

## 102. Setting `mindmap-plugin: basic` everywhere

This property is plugin-specific.

It should only exist on notes that actually need it.

---

## 103. Confusing map and graph

A mind map primarily expresses a hierarchy.

The Obsidian graph expresses links between notes.

Canvas can express a spatial network.

These representations are complementary.

---

# Part XXII — Recommended Method for a Durable Vault

## 104. Step 1: Capture in Markdown

Start with:

```markdown
# Sujet

- branche 1
- branche 2
- branche 3
```

---

## 105. Step 2: Create notes for stable concepts

```markdown
- [[Concept A]]
- [[Concept B]]
- [[Concept C]]
```

---

## 106. Step 3: Choose the view

If the structure is tree-based:
- MarkMind;
- Mermaid.

If it becomes network-based:
- Canvas.

If it becomes graphical:
- Excalidraw.

---

## 107. Step 4: Maintain an editable source

Always be able to answer:
> "If this plugin disappears tomorrow, can I still recover my information?"

If the answer is no, revisit the workflow.

---

## 108. Step 5: Export only for distribution

Exports are outputs:
- SVG;
- PNG;
- PDF.

They should generally not become the primary source.

---

# Part XXIII — Complete Example: Linux Course

## 109. Markdown Source

```markdown
# Linux

- [[Noyau Linux]]
  - [[Processus Linux]]
  - [[Mémoire virtuelle]]
  - [[Namespaces Linux]]
  - [[cgroups]]
- Espace utilisateur
  - [[systemd]]
  - [[Bash]]
- Distribution
  - [[Les distributions Linux]]
```

---

## 110. Mermaid Projection

```mermaid
mindmap
  root((Linux))
    Noyau
      Processus
      Mémoire virtuelle
      Namespaces
      cgroups
    Espace utilisateur
      systemd
      Bash
    Distributions
```

---

## 111. Canvas Projection

Create maps for:
```text
Linux
Noyau Linux
Processus Linux
Mémoire virtuelle
Namespaces Linux
cgroups
systemd
Bash
Les distributions Linux
```

Then draw the useful relationships.

---

## 112. Excalidraw Projection

Use Excalidraw if you want to:
- draw the core in the center;
- visually represent kernel space / user space;
- add icons and diagrams;
- annotate relationships.

---

# Part XXIV — Complete Example: Course Revision

## 113. Before Revision

Write from memory:
```text
HTTP
├── méthodes
├── statuts
├── headers
├── cache
└── sécurité
```

---

## 114. Verification

Compare with the course.

Add what's missing:
```text
HTTP
├── méthodes
├── statuts
├── headers
├── cache
├── cookies
├── négociation
├── HTTP/2
├── HTTP/3
└── sécurité
```

---

## 115. Second Retrieval

A few days later, rebuild the map without looking at the previous one.

The difference between the two maps is more informative than the visual appeal.

---

# Part XXV — MarkMind Troubleshooting

## 116. The note doesn't open in mind map view

Check:

- plugin enabled;
- valid YAML;
- property correctly written;
- note not corrupted;
- compatible Obsidian version.

Example:

```yaml
---
mindmap-plugin: basic
---
```

---

## 117. YAML appears as plain text

Verify that the frontmatter:

- starts on the first line;
- uses `---`;
- is closed by `---`;
- contains no YAML errors.

---

## 118. Hierarchy is incorrect

Examine:

- heading levels;
- indentation;
- nested lists;
- mixing headings and lists.

Temporarily simplify the note.

---

## 119. Some Markdown elements are not rendered

Mind map engines do not necessarily support all of Markdown/Obsidian.

Test:

- callouts;
- tables;
- code blocks;
- embeds;
- properties;
- HTML.

Do not assume that standard Markdown rendering implies identical rendering in the plugin.

---

## 120. The map is slow

Reduce:

- number of nodes;
- images;
- depth;
- rich objects.

Split the subject into sub-maps.

---

# Part XXVI — Canvas Troubleshooting

## 121. Canvas becomes unreadable

Create groups.

Reduce visible connections.

Create multiple Canvas per abstraction level.

---

## 122. Text cards do not create the expected backlinks

Convert important maps into Markdown files.

A text card embedded in a canvas is not equivalent to a standalone note.

---

## 123. Git diff changes significantly

A move modifies coordinates.

Do not automatically interpret a large JSON diff as a significant conceptual change.

---

# Part XXVII — Mermaid Troubleshooting

## 124. The block does not render

Verify:

````markdown
```mermaid
mindmap
  root((Sujet))
    A
    B
```
````

Then:

- syntax;
- indentation;
- embedded Mermaid version;
- special characters;
- experimental features.

---

## 125. Syntax works on mermaid.live but not in Obsidian

Likely cause: different engine versions.

Never assume that the latest Mermaid documentation exactly matches the version embedded in Obsidian.

---

# Part XXVIII — Migration from the old course note

## 126. What remains valid

The old note recommended:

- working with two windows;
- keeping Markdown on one side;
- displaying the map on the other.

This method remains excellent.

---

## 127. What was too specific

The old note presented **EnhancedMindMap** as the sole solution.

By 2026, this would be overly restrictive.

It is necessary to distinguish between:

- MarkMind;
- Canvas;
- Mermaid;
- Excalidraw;
- lightweight Markmap plugins.

---

## 128. What needed correction

The property:

```yaml
mindmap-plugin: basic
```

is not a generic vault property.

It is specific to compatible plugins.

Therefore, it has been removed from the general frontmatter of **this course**.

---

# Part XXIX — Lab

## 129. Lab 1 — Transform a note into a mind map

Create:

```markdown
# Réseau

- Modèles
  - OSI
  - TCP/IP
- Protocoles
  - IP
  - TCP
  - UDP
  - DNS
```

Objectives:

1. display the note as a map;
2. verify levels;
3. move a branch;
4. return to Markdown;
5. verify that content remains clean.

---

## 130. Lab 2 — Create a Mermaid map

Create:

```mermaid
mindmap
  root((Réseau))
    Modèles
      OSI
      TCP/IP
    Protocoles
      IP
      TCP
      UDP
      DNS
```

Compare with the plugin solution.

---

## 131. Lab 3 — Redo the same map in Canvas

Create maps linked to actual notes.

Add two cross-relations.

Observe when Canvas becomes more suitable than a strict hierarchy.

---

## 132. Lab 4 — Export

Export a map as:

- SVG;
- PNG;
- PDF if the tool supports it.

Compare:

- file size;
- clarity;
- editability;
- text search;
- print behavior.

---

## 133. Lab 5 — Git

Version a Markdown map.

Make three changes:

1. add a branch;
2. rename a node;
3. move a sub-branch.

Observe:

```bash
git diff --word-diff
```

Then perform a purely visual move in Canvas and compare the diff.

---

## 134. Lab 6 — Migration Enhanced MindMap

On a copy of the vault:

1. Take an old note with `mindmap-plugin: basic`;
2. Check its readability without the plugin;
3. Test MarkMind;
4. Check headings, lists, and links;
5. Document the differences.

---

## 135. Lab 7 — Active Recovery Map

Choose a known course.

Without looking at the source:

1. Reconstruct the map;
2. Mark uncertain areas;
3. Verify;
4. Correct;
5. Repeat a week later.

---

# Part XXX — Checklist for Selection

## 136. Choose the Tool

Before starting, ask these questions:

- Is the structure truly hierarchical?
- Must Markdown remain the source of truth?
- Do I need graphical editing?
- Do I need a community plugin?
- Must the file be reviewed in Git?
- Should the map work on mobile?
- Do I need to export to SVG/PDF?
- Do I need to integrate PDFs or images?
- Do I need to keep the map for ten years?

---

## 137. Concise Recommendation

```text
Structure hiérarchique + Git
    → Markdown / Mermaid / MarkMind basic

Notes + relations spatiales
    → Canvas

Dessin libre / stylet / visuel
    → Excalidraw

Fonctions mind map avancées
    → MarkMind rich
```

---

# Part XXXI — References

## 138. Official Obsidian Documentation

- Canvas: https://obsidian.md/help/plugins/canvas
- Obsidian Help: https://obsidian.md/help/
- JSON Canvas: https://jsoncanvas.org/

---

## 139. MarkMind

- repository: https://github.com/MarkMindCkm/obsidian-markmind
- releases: https://github.com/MarkMindCkm/obsidian-markmind/releases
- linked documentation from the project repository.

In August 2026, version 3.5.x is actively published; features and licensing conditions may evolve and must be verified before large-scale deployment.

---

## 140. Enhanced MindMap (historical)

- historical repository: https://github.com/MarkMindCkm/obsidian-enhancing-mindmap

Use mainly as a compatibility/migration reference, not as the default choice for a new vault.

---

## 141. Mermaid

- mindmap documentation: https://mermaid.js.org/syntax/mindmap.html
- general documentation: https://mermaid.js.org/

See [[Mermaid pour Obsidian]].

---

## 142. Excalidraw

See [[Excalidraw]] for:

- modern format;
- Obsidian links;
- frames;
- automation;
- export;
- Git;
- performance.

---

# 143. Summary

A mind map in Obsidian should no longer be thought of as "install EnhancedMindMap then add `mindmap-plugin: basic`."

In 2026, multiple strategies coexist:

- **MarkMind basic** for projecting a Markdown structure into a map;
- **MarkMind rich** for a more graphical and specialized map;
- **Canvas** for a native, free space linking notes and media;
- **Mermaid** for a textual, reproducible, and versionable map;
- **Excalidraw** for free visual thinking and drawing.

The most durable rule remains:

> **Preserve an editable, portable, and understandable source without graphical rendering.**

For a long-term knowledge base, the most robust approach is often to store knowledge in Markdown notes and use mind maps as **navigation, synthesis, or reflection views.**
