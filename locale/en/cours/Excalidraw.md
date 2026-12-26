---
schema_version: 1
uid: 01M02EX5AZ83DE3H9A5V9GMRF5
titre: Excalidraw in Obsidian
aliases:
- Excalidraw
- Obsidian Excalidraw
- Dessin visuel dans Obsidian
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- obsidian
- excalidraw
- visualisation
- diagramme
- prise-de-notes
- automatisation
resume: 'Comprehensive course on Excalidraw and its integration into Obsidian: drawing, Excalidraw Markdown files, links and transclusions, frames, libraries, templates, export, OCR, automation with ExcalidrawAutomate, AI, security, performance, and visual thinking workflows.'
niveau: intermediaire
prerequis:
- '[[Obsidian]]'
- '[[Outils de modélisation textuels]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-23
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AZ939RXR9542RWVJ2H
empreinte_source: a7c2863b35f04bb9210a808175fb49d4
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 404 to 7,444 words, complete replacement of the previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git history of the repository.

# Excalidraw in Obsidian

> [!abstract] Objective
> Use Excalidraw as a true **visual thinking tool** in Obsidian: create sketches, link a drawing to the knowledge graph, reuse specific areas of a diagram, annotate documents, prepare presentations, automate the generation of drawings, and choose when to prefer Mermaid, PlantUML, Canvas, or another tool.

See also: [[Obsidian]], [[MindMap sous Obsidian]], [[PlantUML pour Obsidian]], [[Outils de modélisation textuels]], [[Getting things done]].

> [!important] Core Idea
> Excalidraw in Obsidian is not just "Excalidraw in a window." The plugin adds an integration layer to the vault: Excalidraw Markdown files, Obsidian links, transclusions, references to elements or frames, scripts, templates, automatic export, and integrations with other plugins.

# 1. Excalidraw, the component, and the Obsidian plugin

It's important to distinguish three often-confused objects:

| Element | Role |
|---|---|
| `excalidraw.com` | web application for whiteboard and drawing |
| Excalidraw component | open source library used in various applications |
| Obsidian Excalidraw | community plugin that adapts Excalidraw to Obsidian's file and link model |

The Obsidian plugin is developed independently of the web application. It embeds a tailored version of the component and adds many functions specific to Obsidian.

As of August 31, 2026, the latest stable published version of the plugin is **2.26.4**, released on August 5, 2026. Version 2.27 is already available as a pre-release; it's preferable to document workflows using stable features and check release notes before using an experimental feature in production.

# 2. When to use Excalidraw?

Excalidraw is particularly suited for content where **geometry carries meaning**:

- free mind map;
- exploratory architecture diagram;
- storyboard;
- annotation of a screenshot;
- user journey;
- conceptual map;
- hand-drawn summary table;
- course material;
- wireframe;
- diagram where elements need to be moved quickly;
- visualization of an ongoing reasoning process.

It is less suitable when the source must be:

- deterministic;
- automatically generated from text;
- easily readable in a Git diff;
- validated by a grammar;
- massively modified by a program.

In these cases, Mermaid, PlantUML, D2, Graphviz, or Structurizr may be more appropriate. See [[Outils de modélisation textuels]].

# 3. Excalidraw and Obsidian Canvas serve different purposes

Obsidian Canvas primarily organizes **maps and files** on a visual space. Excalidraw manipulates a more free-form drawing composed of shapes, lines, text, images, frames, and links.

A practical rule:

```text
organiser des notes existantes      -> Canvas
penser / dessiner librement         -> Excalidraw
produire un diagramme reproductible -> Mermaid / PlantUML / D2
```

Tools can be combined. A Canvas can contain a link to an Excalidraw drawing, and a Markdown note can transclude a specific area of a drawing.

# 4. Installation in Obsidian

The plugin is installed from Obsidian's **Community plugins**.

General procedure:

1. open settings;
2. open the community plugins section;
3. search for `Excalidraw`;
4. install the plugin by Zsolt Viczian;
5. enable it;
6. restart or reload Obsidian if a feature doesn't become immediately available.

> [!warning]
> A community plugin executes code in Obsidian. Apply the same trust rules as for an editor extension: verify the project, limit unnecessary plugins, and keep versions up to date.

# 5. First drawing

After installation, several paths are possible:

- ribbon button;
- command palette;
- context menu of the file explorer;
- creation and insertion command in the active note.

A good practice is to define a dedicated folder:

```text
Assets/
└── Excalidraw/
```

or:

```text
Excalidraw/
├── Drawings/
├── Templates/
├── Scripts/
└── Library/
```

This avoids mixing drawings, scripts, and libraries with course notes.

# 6. The modern format: Markdown containing a drawing

Older versions primarily used `.excalidraw` files containing JSON.

The modern format of the plugin is a **Markdown file**. Depending on the configuration, its name may end with:

```text
architecture.excalidraw.md
```

or simply:

```text
architecture.md
```

The file contains:

- a frontmatter;
- optionally readable Markdown text;
- a text section;
- the drawing data, often compressed;
- information about embedded files.

Conceptual structure:

````markdown
---
excalidraw-plugin: parsed
---

# Excalidraw Data

## Text Elements
%%
...
%%

## Drawing
```compressed-json
...
```
````

> [!warning] Do not edit the data blindly
> The `# Excalidraw Data` section belongs to the plugin's internal format. A Markdown linter, a normalization script, or a global replacement may corrupt a drawing if it modifies this area without knowing its format.

# 7. `.excalidraw`: historical format / compatibility mode

A `.excalidraw` file remains useful for exchanging with certain applications, but in Obsidian it is now treated as a **compatibility format**.

The plugin offers conversion commands to the modern Markdown format:

```text
*.excalidraw -> *.excalidraw.md
```

or:

```text
*.excalidraw -> *.md
```

The Markdown format allows deeper integration with Obsidian:

- metadata;
- indexable text;
- internal links;
- transclusions;
- drawing-specific options;
- better integration with certain vault workflows.

# 8. Understanding `raw` and `parsed`

Excalidraw Markdown files can expose text in raw or parsed mode depending on the frontmatter and settings.

The parsed mode allows using links and transclusions in certain text elements.

The plugin allows switching between:

```text
Excalidraw view
Markdown view
```

This capability is valuable for diagnosing a file, but the Markdown view is not intended for manually modifying the scene JSON on the fly.

# 9. Anatomy of a scene

An Excalidraw scene is built from elements:

- rectangle;
- ellipse;
- diamond;
- line;
- arrow;
- freehand drawing;
- text;
- image;
- frame;
- elements from libraries.

Each element has, among other things:

- a position;
- a size;
- a style;
- an identifier;
- optionally a link;
- optionally belonging to groups or frames.

An element's identifier becomes very useful in Obsidian for creating precise references.

# 10. Selection and manipulation

The fundamental operations to master are:

- single selection;
- multiple selection;
- grouping;
- locking;
- duplication;
- alignment;
- distribution;
- changing order;
- moving into a frame;
- resizing;
- rotation.

A complex scene quickly becomes difficult to maintain if everything is arbitrarily grouped. Groups should be used for logical components, and frames for higher-level visual units.

# 11. Frames

Frames serve to delimit structured areas within a drawing.

They are useful for:

- a slide;
- a step in a process;
- an interface screen;
- a subsystem of an architecture;
- a reusable view in another note.

Example structure:

```text
Frame: Contexte
Frame: Architecture
Frame: Déploiement
Frame: Risques
```

A single drawing can then become a series of coherent views.

# 12. Presentation mode

Excalidraw can be used as a presentation tool. The principle is to build frames or successive areas, then navigate through the drawing.

Advantages:

- same file for working and presenting;
- ability to zoom in on details;
- spatial narration;
- no strict separation between slides and whiteboard.

Limitations:

- a complex deck can become heavy;
- the PDF export must be tested before an important presentation;
- external fonts or content must be available on the presentation machine.

# 13. Obsidian Links in the Drawing

An Excalidraw element can carry a link to:

- a vault note;
- another drawing;
- a URL;
- sometimes an embedded resource.

Conceptual example:

```text
[Rectangle « API »]
       |
       +--> [[API REST]]
```

The drawing is therefore not a static image: it can participate in the knowledge graph.

# 14. Links to the Drawing from a Note

A drawing can be transcluded like any other Obsidian resource:

```markdown
![[architecture.excalidraw.md]]
```

Depending on the extension configuration, the `.md` extension can be omitted in the link.

The added value of the plugin becomes apparent when you don't want to display **all** of the drawing.

# 15. Reference a Specific Element

The plugin can copy a link to a selected element.

Conceptual form:

```markdown
[[architecture#^elementID]]
```

For a text element, such a link can serve as a block reference.

It is preferable to use the plugin's copy commands rather than manually writing identifiers.

# 16. Reference a Group

The `group=` prefix allows embedding an entire group linked to the referenced element.

Example:

```markdown
![[architecture#^group=elementID]]
```

This enables building a large source drawing and reusing components in different notes.

# 17. Reference an Area

The `area=` prefix produces a cutout around an element or section.

Example:

```markdown
![[architecture#^area=elementID]]
```

The `padding=` parameter adjusts the cutout margin:

```markdown
![[architecture#^area=elementID,padding=40]]
```

Use cases:

- display only the "authentication" part of an architecture;
- extract a diagram for a course;
- keep a single visual source without copying the drawing.

# 18. Reference a Frame

Frame references allow transcluding a specific frame.

The plugin can generate links using:

```text
frame=
clippedframe=
```

Again, it's better to use the "Copy frame link" command to avoid incorrect syntax.

# 19. Frame Names and Link Stability

For long-term documents, explicitly naming frames facilitates maintenance.

Example:

```text
01-contexte
02-flux-authentification
03-stockage
04-observabilite
```

Avoid overly generic names like:

```text
Frame 1
Frame 2
Frame 3
```

# 20. Inserting Markdown Notes in Excalidraw

The plugin can embed vault Markdown files into a scene.

Depending on the settings, the embed can be rendered as:

- interactive content;
- an image;
- a theme-specific representation.

This mechanism allows creating dashboards or concept maps combining:

```text
formes + images + notes Markdown + liens
```

> [!tip]
> A note transclusion is more maintainable than manually copying text into the drawing when content needs to stay synchronized.

# 21. Local Images

A vault image can be placed on the canvas and annotated with:

- arrows;
- boxes;
- highlights;
- text;
- masks;
- links.

Excalidraw is therefore very useful for documenting:

- an interface;
- a hardware diagram;
- a whiteboard photo;
- a log capture;
- a network topology.

# 22. Remote Images

The plugin can also use images accessible via URL.

This is convenient but fragile:

```text
URL supprimée -> image disparue
réseau indisponible -> image indisponible
URL privée expirée -> image indisponible
```

For a course or durable documentation, it's often preferable to store important resources in the vault, subject to usage rights.

# 23. Videos and Web Pages

A video link can be visually represented, for example via a thumbnail pointing to the video.

It's important to distinguish between:

- a true local embedding;
- a preview;
- a thumbnail with an external link.

Do not assume a video is stored in the vault simply because it appears in the drawing.

# 24. PDF

Excalidraw can participate in PDF workflows:

- import or convert pages;
- annotate;
- combine with shapes;
- export a result.

A PDF page converted to an image naturally loses part of the original PDF's semantics. For accessible documentation, also keep the source document.

# 25. Shape Library

Excalidraw has a library mechanism to reuse components.

Examples:

- network symbols;
- service icons;
- UI components;
- pedagogical blocks;
- architecture elements;
- organization-specific shapes.

The plugin currently allows storing the library in a vault file, which is preferable to the historical storage in `data.json` for stability and synchronization reasons.

# 26. `.excalidrawlib`

A library can be exported as a file:

```text
ma-bibliotheque.excalidrawlib
```

This enables:

- sharing between vaults;
- backup;
- versioning of components;
- distribution to a team.

A library is not a substitute for formal UML symbols: it mainly provides graphical reuse.

# 27. Templates

An Excalidraw template initializes a new drawing with:

- shapes;
- frames;
- styles;
- metadata;
- text;
- optional Templater scripts.

Useful template examples:

```text
Architecture technique
Cours
Réunion
Storyboard
User journey
ADR visuel
Présentation
```

# 28. Course Template Structure

A simple structure:

```text
+-------------------------------+
| Titre                         |
+-------------------------------+
| Objectif                      |
+---------------+---------------+
| Concepts      | Exemple       |
+---------------+---------------+
| Questions / synthèse          |
+-------------------------------+
```

The purpose of a template is to accelerate creation without preventing the drawing's evolution.

# 29. Excalidraw-Specific Frontmatter

The plugin accepts several frontmatter properties to control a drawing's behavior.

Examples available in the current API:

```yaml
excalidraw-plugin: parsed
excalidraw-default-mode: view
excalidraw-export-transparent: true
excalidraw-export-dark: false
excalidraw-export-padding: 10
excalidraw-export-pngscale: 2
excalidraw-export-embed-scene: false
excalidraw-autoexport: true
```

All these keys should not be added systematically. Only use an option when it provides a deliberate difference compared to global settings.

# 30. Normal, View, and Zen Modes

Modes serve different contexts:

| Mode | Primary Use |
|---|---|
| normal | full editing |
| view | viewing |
| zen | interface reduction during creation or presentation |

A file can define a default mode using the corresponding frontmatter.

# 31. Light and Dark Themes

A drawing can be displayed in different themes.

Test:

- text contrast;
- arrow contrast;
- background colors;
- transparent images;
- export intended for light or dark presentations.

A color that works well on a dark background may become unreadable in a white export.

# 32. SVG Export

SVG is generally the best format for:

- web documentation;
- vector text and shapes;
- zooming without pixelation;
- printing simple diagrams.

Advantages:

```text
vectoriel
léger pour les dessins simples
qualité indépendante de la résolution
```

Limitations:

```text
certaines polices doivent être disponibles
les images raster restent raster
certaines destinations filtrent le SVG
```

# 33. PNG Export

PNG is useful when the target does not properly handle SVG.

The scale factor can be configured.

Example:

```yaml
excalidraw-export-pngscale: 2
```

A ×2 PNG is often sufficient for high-density screens, but it increases file size.

# 34. PDF Export

PDF is suitable for:

- course materials;
- printing;
- distributed presentations;
- frozen archives.

Always check:

- pagination;
- dimensions;
- fonts;
- images;
- margins;
- cropped areas.

# 35. Embedded Scene in Export

An export can, depending on the mode, embed information allowing the retrieval of an editable scene.

This option increases portability but can also:

- increase file size;
- expose more information than the visible image;
- pose a confidentiality issue when shared externally.

> [!warning]
> Before publishing an export, verify whether editable data or internal metadata is included.

# 36. Auto-Export

The plugin can automatically produce an SVG or PNG copy at each save.

Workflow:

```text
édition .md Excalidraw
        |
        +--> sauvegarde
              |
              +--> export.svg
```

This is useful for:

- static sites;
- repositories unable to interpret Excalidraw;
- external documentation tools;
- simple CI pipelines.

# 37. OCR

The plugin includes an OCR support via dedicated functions.

Use cases:

- screenshot;
- photo of a table;
- diagram containing text;
- extraction before transforming into a note.

However, OCR should not be considered accurate:

```text
OCR -> vérification humaine -> correction -> réutilisation
```

# 38. OCR Confidentiality

Depending on the configured OCR service, an image may be sent to a third-party service.

Before using on sensitive content:

1. identify the provider;
2. read its terms;
3. verify the processing location;
4. avoid secrets, personal data, or confidential documents;
5. prefer a local solution when security policy requires it.

# 39. Custom Fonts

The plugin allows using an additional custom font.

For a shared vault:

- document the font;
- check its license;
- plan for a fallback;
- test export on a different machine.

A locally installed font not distributed may degrade rendering on mobile or for a collaborator.

# 40. Stylus, Pencils, and Highlighters

The plugin offers settings tailored for stylus drawing and customizable pencil profiles.

On tablet, test:

- pressure;
- stylus mode;
- hardware eraser;
- system palm rejection;
- control size;
- theme;
- latency.

# 41. Mobile Usage

The plugin is not limited to desktop.

On mobile, limitations mainly come from:

- screen size;
- available memory;
- large drawings;
- numerous images;
- rendering performance.

Tip: prefer multiple coherent drawings over a single massive canvas.

# 42. Thinking in Components

A well-structured complex scene is hierarchical:

```text
scène
├── frames
│   ├── groupes
│   │   ├── formes
│   │   └── textes
│   └── images
└── liens
```

This structure facilitates:

- movement;
- reuse;
- targeted export;
- presentation;
- maintenance.

# 43. Avoid the "mega-canvas"

A very large drawing eventually causes several issues:

- slow navigation;
- expensive rendering;
- heavy thumbnails;
- synchronization conflicts;
- difficulty finding elements;
- low readability on mobile.

Split when the drawing contains multiple independent subjects.

# 44. A Splitting Rule

Create a new drawing if:

- a zone has its own lifecycle;
- it needs to be reused elsewhere;
- it can be understood alone;
- it contains many images;
- it becomes a distinct sub-architecture.

Then link the drawings via Obsidian links.

# 45. Excalidraw and Git

The file is textual, but scene data is often compressed or dense JSON.

Consequence:

```text
Git stocke bien les versions
mais
un diff humain du dessin reste médiocre
```

Git is useful for:

- backup;
- history;
- restoration;
- controlled synchronization.

It is less useful for visually reviewing element-by-element changes.

# 46. Synchronization Conflicts

Two devices simultaneously editing the same drawing may produce a file conflict.

Rules:

1. let synchronization finish before editing;
2. avoid opening the same drawing for writing on two devices;
3. keep conflict files until verified;
4. use the plugin's local backups if necessary;
5. test restoration on a non-critical drawing.

# 47. Local Backups

The plugin maintains local backup mechanisms to recover certain scenes after a save error or unexpected closure.

This mechanism does not replace:

- vault backup;
- Git;
- snapshots;
- remote backup.

Principle:

```text
backup applicatif != stratégie de sauvegarde
```

# 48. Obsidian Linter and Other Rewriting Tools

A linter may modify the Markdown content of an Excalidraw file.

Therefore, careful testing is required:

- YAML reformatting;
- property sorting;
- title normalization;
- line removal;
- trailing spaces;
- automatic conversion.

For an aggressive linter, exclude Excalidraw files or use the deactivation mechanisms provided by the linter.

# 49. Search and RAG

Markdown format is interesting for research because some text from the drawing is represented in textual form.

However, a scene also contains **spatial** information that is not fully represented by words.

Example:

```text
A -> B -> C
```

and:

```text
A au-dessus de B, C dans une frame à droite
```

are not equivalent for a purely textual RAG.

For critical knowledge, accompany the drawing with an explanatory note.

# 50. Accessibility

A drawing alone is difficult to use with some assistive tools.

For important supports:

- add a textual summary;
- describe the main relationships;
- avoid information conveyed solely by color;
- use sufficient contrasts;
- provide a textual equivalent of the process.

# 51. ExcalidrawAutomate

**ExcalidrawAutomate** is the automation API for the plugin.

It allows, among other things:

- creating elements;
- reading a selection;
- modifying a scene;
- creating a drawing;
- adding images;
- using Obsidian utilities;
- automating workflows.

It is used by:

- Script Engine;
- Templater;
- QuickAdd;
- DataviewJS in certain workflows.

# 52. Script Engine

A script can be stored in the folder configured for Excalidraw Automate.

Accepted formats:

```text
.md
.txt
.js
```

The essential condition is that the file contains valid JavaScript.

Once loaded, the script can appear in the command palette and receive a keyboard shortcut.

# 53. `ea` Object

In a script launched by the Script Engine, the plugin provides an object:

```javascript
ea
```

It represents the ExcalidrawAutomate interface associated with the target drawing.

Examples of intent:

```javascript
// obtenir de l'aide sur une fonction
ea.help("addText");

// accéder au module Obsidian exposé par ExcalidrawAutomate
const obsidian = ea.obsidian;
```

> [!warning]
> The API is evolving. Check the documentation and use `ea.help()` when the exact signature of a function is important.

# 54. Macro example: frame a selection

Pedagogical pseudocode:

```javascript
const selected = ea.getViewSelectedElements();
if (!selected || selected.length === 0) {
  new Notice("Sélectionnez au moins un élément");
  return;
}

// Calculer la boîte englobante,
// ajouter un rectangle,
// puis synchroniser la scène.
```

For a real script, use ExcalidrawAutomate helpers rather than reimplementing geometry if a function already exists.

# 55. Script security principle

An Excalidraw Automate script is JavaScript executed in the Obsidian environment.

It can potentially:

- read the vault;
- modify files;
- contact the network;
- access APIs exposed by Obsidian.

Therefore:

```text
script téléchargé = code à auditer
```

Never automatically install an unknown script library in a vault containing secrets.

# 56. Templater

Excalidraw can be combined with Templater to:

- automatically name a drawing;
- insert metadata;
- generate a title;
- prefill frames;
- adapt a template to the context of the source note.

Conceptual example:

```text
Nouvelle note projet
      |
      +--> Templater
              |
              +--> nouveau dessin Excalidraw
                    prérempli avec le nom du projet
```

# 57. QuickAdd

QuickAdd can serve as an entry point to launch a workflow:

```text
commande « nouvelle architecture »
  -> créer note
  -> créer dessin
  -> créer liens croisés
  -> ouvrir dessin
```

This approach is useful when a vault follows strict conventions.

# 58. Dataview and generated drawings

ExcalidrawAutomate can be used from DataviewJS workflows to generate visual representations from metadata.

Examples:

- family tree;
- note mindmap;
- dependency map;
- summary table.

But once the visualization is entirely deterministic and generated at every build, D2, Mermaid, or Graphviz may be simpler to maintain.

# 59. Obsidian API from ExcalidrawAutomate

The script can access Obsidian environment functions via exposed objects.

This allows:

- creating a file;
- opening a note;
- searching for metadata;
- building a link;
- displaying a modal.

Treat this capability as an application API, not just a drawing language.

# 60. AI in Excalidraw

Recent versions of the plugin include experimental AI features.

The current AI layer can use provider profiles such as:

- OpenAI;
- Anthropic / Claude;
- Google / Gemini;
- xAI / Grok;
- OpenAI-compatible endpoints, including some local endpoints.

It is used by various functions such as:

- Mermaid dialogue;
- Diagram generation or transformation;
- Diagram-to-code;
- ExcaliAI scripts;
- ExcalidrawAutomate AI functions.

# 61. API Keys Are Not Drawing Data

Never write an API key in:

- a text element;
- a published note;
- a publicly committed script;
- a shared template.

The plugin's parameters offer dedicated management for providers. Even when a key is obfuscated in parameters, obfuscation is not equivalent to a cryptographic vault.

# 62. AI: Privacy

Before sending an image or drawing to a model:

- identify visible data;
- check transcluded notes;
- remove secrets;
- control URLs;
- verify the provider's policy;
- prefer a local endpoint when it meets requirements.

> [!important]
> An architecture diagram can reveal as much sensitive information as a configuration file.

# 63. AI: Do Not Replace the Source Model

AI generation should produce a **proposal**, not an architectural truth.

Recommended workflow:

```text
besoin
 -> proposition IA
 -> revue humaine
 -> correction
 -> validation technique
 -> dessin final
```

# 64. Mind Map Workflow

For an exploratory mind map:

1. write the theme in the center;
2. create four to eight major branches;
3. do not start with styling;
4. move branches after the first pass;
5. transform some nodes into links to notes;
6. create secondary drawings for branches that become complex.

# 65. Software Architecture Workflow

Use multiple levels:

```text
Frame 1 : contexte
Frame 2 : conteneurs / services
Frame 3 : flux critique
Frame 4 : déploiement
Frame 5 : observabilité
```

For a normative architecture, complete the drawing with a textual description and optionally a C4/Structurizr model.

# 66. Architecture: Visual Conventions

Define a legend:

```text
rectangle bleu   = service
rectangle vert   = stockage
losange          = décision
double bordure   = système externe
flèche pleine    = appel synchrone
flèche pointillée= événement
```

Do not introduce a new color meaning in every frame.

# 67. Network Diagrams

Excalidraw is useful for pedagogical or troubleshooting network diagrams.

For operations documentation, add:

- addresses or ranges if they can be published;
- protocols;
- flow direction;
- relevant ports;
- trust boundary;
- firewall roles.

Avoid publicly exporting detailed internal topology.

# 68. Wireframes

Excalidraw is particularly effective for quick wireframes because its "sketch" style discourages false precision.

Goal:

```text
valider structure et parcours
avant
pixel-perfect design
```

# 69. User Journey

One frame per step:

```text
Découverte
 -> Inscription
 -> Activation
 -> Première utilisation
 -> Retour
```

Add:

- user goal;
- emotion;
- friction;
- produced data;
- responsible team.

# 70. Meetings and Facilitation

Excalidraw can serve as a meeting board:

- brainstorming;
- idea grouping;
- visual voting;
- risk mapping;
- retrospective.

At the end, convert decisions into structured notes and tasks. The drawing should not become the sole place where operational decisions are stored.

# 71. Courses and Pedagogy

To teach:

- use one frame per concept;
- reveal gradually;
- keep white space;
- use colors sparingly;
- link concepts to detailed notes;
- provide the final diagram and a textual summary.

# 72. Screenshot Annotation Workflow

1. insert the screenshot;
2. lock the image;
3. create an arrow layer;
4. number the steps;
5. add a legend;
6. export a section if necessary.

This method is effective for technical procedures.

# 73. Incident Documentation

Excalidraw can explain an incident:

```text
T0 requête entrante
T1 saturation file
T2 timeout
T3 retry storm
T4 indisponibilité
```

The diagram complements the textual timeline; it does not replace evidence from logs and metrics.

# 74. Visual ADR

An Architecture Decision Record can integrate a diagram:

```text
Contexte
Options
Décision
Conséquences
```

Create a frame for each section, then transclude the corresponding frame into the ADR Markdown.

# 75. Excalidraw vs Mermaid

| Criterion | Excalidraw | Mermaid |
|---|---|---|
| Freehand drawing | excellent | poor |
| Generating diagrams from text | poor | excellent |
| Git diff | mediocre | excellent |
| Image annotation | excellent | no |
| Automatic layout | limited | yes |
| Spatial presentation | excellent | average |
| Reproducibility | average | high |

# 76. Excalidraw vs PlantUML

PlantUML is preferable if:

- UML needs to be reproducible;
- the diagram must be generated in CI;
- the textual source must be readable;
- the diagram follows a precise syntax.

Excalidraw is preferable for:

- exploration;
- annotation;
- workshops;
- rapid visual design.

# 77. Excalidraw vs D2

D2 combines textual source and modern automatic layout.

Use D2 when exact geometry is not important and the textual source must remain the reference.

Use Excalidraw when you want to directly control position and spatial storytelling.

# 78. Excalidraw vs Canvas

Canvas naturally handles notes and cards as first-class objects.

Excalidraw naturally handles **drawn shapes**.

If the problem is "how to connect ten notes?": Canvas.

If the problem is "how to visually represent this mechanism?": Excalidraw.

# 79. Using multiple tools in the same course

Example:

```text
concept exploré       -> Excalidraw
séquence normative    -> Mermaid
classes / composants  -> PlantUML
notes détaillées      -> Markdown
vue d'ensemble du PKM -> Canvas
```

Choose a tool by function rather than seeking a single tool.

# 80. Performance: main causes of slowdown

A scene becomes costly with:

- many elements;
- very large images;
- numerous Markdown embeds;
- rasterized PDFs;
- caches to rebuild;
- simultaneous rendering of multiple drawings in the same note.

# 81. Reduce image size

Before inserting an 8K capture intended to be displayed at 500 px:

- resize;
- compress;
- remove unnecessary metadata if policy allows;
- choose PNG or JPEG based on content.

Reducing before import avoids unnecessarily transporting tens of megabytes in the vault.

# 82. Image cache

Recent versions of the plugin use caching mechanisms to speed up scene and embed rendering.

The cache may be local to each device. Do not use it as a source of truth: the drawing and its original resources must remain recoverable without this cache.

# 83. Diagnosing a slow drawing

Procedure:

1. check the file size;
2. count the images;
3. identify the largest ones;
4. test without interactive Markdown embeds;
5. check if the issue exists in a new vault;
6. check the plugin version;
7. consult the developer console if necessary;
8. test a copy of the drawing before any destructive conversion.

# 84. Drawing that no longer opens

Do not immediately overwrite the file.

Careful procedure:

1. make a copy of the vault;
2. look for a local backup proposed by the plugin;
3. check conflict files;
4. open the Markdown view only for inspection;
5. verify the presence of `# Excalidraw Data`;
6. check Git / Sync history;
7. test with the current plugin version.

# 85. Converting an old `.excalidraw` file

Always convert a **copy** if the drawing is important.

After conversion:

- open the drawing;
- test links;
- test images;
- test fonts;
- test exports;
- only then delete the old copy.

# 86. Missing images

Questions to ask:

```text
image locale ou URL ?
chemin déplacé ?
fichier synchronisé ?
URL encore accessible ?
cache seulement ?
```

An external link that displayed yesterday may disappear without the drawing itself being modified.

# 87. Broken links after moving

Obsidian can update many internal links when a file is moved via the app.

A move done directly outside Obsidian may not benefit from the same logic.

Prefer:

```text
déplacement via Obsidian
puis vérification des backlinks
```

# 88. Export differs from screen

Check:

- export theme;
- transparent background;
- fonts;
- padding;
- PNG scale;
- selected zone/frame;
- remote images;
- non-exportable embeds as they appear on screen.

# 89. Naming Conventions

Avoid:

```text
Drawing 1.md
Drawing 2.md
New drawing 7.md
```

Prefer:

```text
architecture-authentification.excalidraw.md
workflow-inscription.excalidraw.md
cours-systemd-processus.excalidraw.md
```

The name must remain understandable outside the graphical interface.

# 90. Assets Folder

A possible structure:

```text
Assets/
├── Excalidraw/
│   ├── Drawings/
│   ├── Library/
│   ├── Scripts/
│   └── Templates/
├── Images/
└── PDFs/
```

The right choice depends on the vault; consistency is key.

# 91. Bidirectional Links

For an important diagram, create a companion note:

```markdown
# Architecture d'authentification

![[architecture-authentification.excalidraw.md]]

## Résumé
...

## Décisions
...
```

Then add a link from the diagram to this note.

This improves:
- search;
- RAG;
- accessibility;
- maintenance;
- understanding without a graphical render.

# 92. Anti-pattern: Putting Everything in the Diagram

Do not turn Excalidraw into a textual database.

Bad usage:
- long paragraphs;
- full procedures;
- hundreds of lines of logs;
- secrets;
- complete configurations.

The diagram should point to the detailed source.

# 93. Anti-pattern: Using Color Without a Legend

Problematic example:

```text
rouge = critique dans une frame
rouge = externe dans une autre
rouge = base de données dans une troisième
```

Define a stable semantics or add a legend.

# 94. Anti-pattern: Copy-Pasting the Same Subdiagram

If five notes contain five visual copies of the same block:

```text
une correction -> cinq mises à jour
```

Prefer a single source and embeds using `group=`, `area=`, or `frame=`.

# 95. Anti-pattern: Using Excalidraw as a Formal Modeling Tool

A drawn arrow does not guarantee:
- cardinality;
- type;
- protocol;
- constraint;
- syntactic consistency.

For verifiable modeling, complete or replace with an appropriate language.

# 96. Anti-pattern: Relying on a Private URL

A signed URL or temporary share link may expire.

Do not use it as a durable resource for a course.

# 97. Anti-pattern: Automating Without Versioning the Script

A generated diagram depends on:

```text
script + version du greffon + données d'entrée
```

Version the script and document its prerequisites.

# 98. Lab 1 — First Diagram Linked to a Note

Objective: Create a simple concept map.

1. Create `Concepts/HTTP.md`;
2. Create a diagram `HTTP.excalidraw.md`;
3. Draw client, server, and proxy;
4. Add links to `[[HTTP]]`, `[[TLS]]`, and `[[Proxy inverse]]`;
5. Transclude the diagram in the HTTP note;
6. Verify backlinks.

Criteria:
- diagram is openable;
- at least three internal links;
- clear title;
- resource stored in the designated folder.

# 99. Lab 2 — Reusing a Zone

Create a large architecture diagram with three frames:

```text
Frontend
Backend
Données
```

Then, in three different notes, insert only the corresponding zone using frame/area link copy commands.

Objective: Verify that a modification to the source diagram reflects in the reused views.

# 100. Lab 3 — Template

Create a template with:
- title;
- frame "context";
- frame "flow";
- frame "risks";
- legend;
- desired opening mode.

Configure the template as the default template and create two different diagrams from this template.

# 101. Lab 4 — Script Engine

Create a simple script that:
1. checks if an element is selected;
2. asks the user for a value;
3. applies a modification via ExcalidrawAutomate;
4. displays a success message.

The script must:
- remain in the Scripts folder;
- be versioned;
- not contain secrets;
- check compatibility if a recent API is used.

# 102. Lab 5 — Documentation Export

Create a diagram with:
- text;
- image;
- arrows;
- frame.

Export:
1. SVG;
2. PNG ×2;
3. PDF.

Compare:
- size;
- readability;
- zoom behavior;
- background;
- fonts;
- editability later.

# 103. Lab 6 — Privacy Audit

Take a copy of a real diagram and list:
- remote URLs;
- transcluded notes;
- machine names;
- addresses;
- identifiers;
- images;
- metadata;
- any embedded scene in the export.

Then produce a publishable version without sensitive data.

# 104. Pre-publication checklist

- [ ] The drawing does not contain any secrets.
- [ ] External URLs are necessary and stable.
- [ ] Personal data is authorized for publication.
- [ ] Fonts are compatible with distribution.
- [ ] Light/dark contrast has been tested.
- [ ] Export does not inadvertently include the full scene.
- [ ] A textual summary exists for important content.
- [ ] Internal links do not reveal confidential information.

# 105. Multi-device synchronization pre-checklist

- [ ] The file has finished synchronizing.
- [ ] Local images are synchronized.
- [ ] The library is stored in a synchronized location if necessary.
- [ ] Custom fonts are available.
- [ ] Required scripts are present.
- [ ] Settings do not depend on machine-specific paths.

# 106. Diagnostic checklist

```text
1. version Obsidian ?
2. version Excalidraw ?
3. format .md moderne ou .excalidraw historique ?
4. problème dans un vault minimal ?
5. image locale ou distante ?
6. conflit de sync ?
7. sauvegarde locale disponible ?
8. linter ou autre plugin ayant réécrit le fichier ?
9. scène particulièrement volumineuse ?
10. erreur dans la console développeur ?
```

# 107. Conceptual shortcuts to remember

There are many shortcuts, and they may evolve. Focus on remembering the actions:

- duplicate;
- group / ungroup;
- lock;
- zoom;
- align;
- copy link of an element;
- copy link of a frame;
- open in Markdown;
- toggle raw/preview mode.

Configuring your own Obsidian hotkeys for frequently used commands is often more sustainable than memorizing all the component shortcuts.

# 108. Recommended minimal configuration for a technical vault

```text
Dossier dessins       : Assets/Excalidraw/Drawings
Dossier templates     : Assets/Excalidraw/Templates
Dossier scripts       : Assets/Excalidraw/Scripts
Bibliothèque          : fichier dans le vault
Format                 : Markdown moderne
Auto-export            : selon besoin du site / CI
OCR                     : désactivé sauf besoin explicite
IA                      : désactivée sauf besoin explicite
```

# 109. Configuration for a pedagogical vault

```text
format Markdown moderne
frames nommées
export SVG
PNG ×2 pour LMS si nécessaire
templates de cours
légende de couleurs stable
résumé textuel dans la note compagnon
```

# 110. Configuration for visual PKM

For a highly visual setup, consider the following features.

- frequent links to notes;
- Markdown embeds;
- lightweight scripts;
- custom libraries;
- reusable frames;
- domain index drawings;
- companion notes for long text.

# 111. What the plugin offers compared to excalidraw.com

In Obsidian, the plugin adds notably:

- vault integration;
- Obsidian links;
- transclusions;
- Markdown embeds;
- references to parts of the drawing;
- ExcalidrawAutomate;
- integration with Templater/QuickAdd/Dataview;
- vault-specific save/export settings;
- optional OCR and AI functions;
- local file workflows.

# 112. Real-time collaboration and file synchronization

Do not confuse:

```text
collaboration temps réel
```

with:

```text
synchronisation du fichier dans le vault
```

The Excalidraw web application offers collaboration mechanisms. In a vault, file synchronization between devices does not automatically provide the same semantics as a multi-user whiteboard session.

For a collaborative session, explicitly choose the appropriate tool and channel, then reintegrate the result into the vault.

# 113. Version management

Before a major plugin update:

1. back up the vault;
2. read the release notes;
3. test a complex drawing;
4. test an old `.excalidraw` file;
5. test scripts and templates;
6. only then generalize across multiple machines.

Beta versions are useful for testing, not for delivering courses or critical processes dependent on an unstabilized feature.

# 114. Conclusion

Excalidraw becomes particularly powerful in Obsidian when you stop considering it as a simple image.

The model to follow is:

```text
Dessin
  + liens
  + transclusions
  + frames
  + Markdown
  + scripts
  + exports
  = ressource visuelle intégrée au système de connaissances
```

Good practices are simple:

1. use **modern Markdown format**;
2. structure large drawings with frames and groups;
3. reuse areas instead of copying;
4. keep long text in Markdown notes;
5. version and audit scripts;
6. treat OCR and AI as potential exchanges with third-party services;
7. split mega-canvases;
8. choose Mermaid/PlantUML/D2 when a deterministic text source is preferred;
9. back up the vault independently of the plugin's internal mechanism.

# 115. Official and technical references

- Obsidian Excalidraw Project: <https://github.com/zsviczian/obsidian-excalidraw-plugin>
- Plugin README: <https://github.com/zsviczian/obsidian-excalidraw-plugin/blob/master/README.md>
- Plugin Releases: <https://github.com/zsviczian/obsidian-excalidraw-plugin/releases>
- ExcalidrawAutomate Documentation: <https://github.com/zsviczian/obsidian-excalidraw-plugin/tree/master/docs/API>
- Script Engine Documentation: <https://github.com/zsviczian/obsidian-excalidraw-plugin/blob/master/docs/ExcalidrawScriptsEngine.md>
- Community Wiki: <https://community.sketch-your-mind.com/Wiki>
- Excalidraw: <https://excalidraw.com/>
- Excalidraw Developer Documentation: <https://docs.excalidraw.com/>

# 116. Going Further

Extended exercises:

- Create an architecture component library;
- Automatically generate a mindmap using ExcalidrawAutomate;
- Compare the same diagram in Excalidraw, Mermaid, and D2;
- Create a presentation template with frames;
- Integrate a drawing into a publishing pipeline with auto-exported SVG;
- Audit a vault to detect remote images used by drawings;
- Document a common color, frame, and folder convention for a team.
