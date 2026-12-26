---
schema_version: 1
uid: 01M02EX5BTY0SB2FSVW1G35SMN
titre: Obsidian
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- obsidian
- gestion-des-connaissances
- markdown
- prise-de-notes
resume: 'Introduction to Obsidian updated in 2026: Local First philosophy, Markdown, links, Properties, search, templates, Bases, Canvas, extensions, synchronization, Web Clipper, CLI, and automation.'
niveau: debutant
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
uid_source: 01M02EX5BTPRQNXFAPEHX34QNN
empreinte_source: 47f12fcbf19830791d8e23cffff1529b
---

> [!info] Course version
> This version was revised on **August 16, 2026**, based on the 2023 course. Elements depending on the interface and features have been verified against Obsidian's official documentation and the public **Obsidian 1.13.x** branch.

# 1. Introduction to Obsidian

Obsidian is a note-taking and knowledge management application that primarily works over a folder of Markdown files. Unlike many note-taking services centered around a remote database, our notes remain plain text files that we can read, copy, version, and modify with other tools.

This feature is essential: **Obsidian is not the owner of our notes**. It serves as a particularly rich interface for editing, linking, searching, and visualizing files that remain under our control.

## 1.1 History and philosophy of Obsidian

Obsidian was created by the Dynalist developers with the idea of building a personal knowledge environment centered around local files and links between ideas. The software's philosophy is based on data permanence, portability, and the ability to gradually build our own work environment.

Obsidian is often presented as a tool for building a **Second Brain**. This term refers to an external system in which we store our ideas, references, decisions, projects, and knowledge to avoid relying solely on our biological memory.

However, Obsidian does not impose any particular organization method. We can use folders, links, tags, properties, Bases, or combine these mechanisms according to our needs.

## 1.2 Local First and data ownership

Obsidian adopts an approach we can describe as **Local First**: the primary data lives first in our local file system. An online account is not required to create and use a local vault.

Most of our notes are simple `.md` files:

```text
MonVault/
├── Cours.md
├── Projet.md
├── Réunion.md
└── Ressources/
    └── Markdown.md
```

This architecture offers several advantages:

- we can read our notes without Obsidian;
- we can edit them with Vim, VS Code, Zettlr, or any other text editor;
- we can back them up using standard system tools;
- we can use Git to maintain their history;
- we reduce our dependency on a specific editor.

However, it's important to nuance the idea that "everything in Obsidian is Markdown." **Notes** are in Markdown, but Obsidian also uses other files: configuration in `.obsidian/`, Canvas in `.canvas`, Bases in `.base`, images, PDFs, audio files, and more.

## 1.3 The vault

Obsidian refers to the folder it uses as a workspace as a **vault**, or safe. A vault is therefore first and foremost a directory in our file system.

For example:

```text
~/Documents/Notes/
```

can become an Obsidian vault.

Inside, Obsidian typically creates a hidden folder:

```text
.obsidian/
```

This folder contains the vault-specific configuration: preferences, plugins, themes, shortcuts, CSS snippets, and other configuration data.

## 1.4 Use cases for Obsidian

Obsidian can be used for many purposes:

- class notes;
- technical documentation;
- daily journal;
- academic research;
- article preparation;
- project management;
- technology monitoring;
- software documentation;
- reading journal;
- personal document database;
- managing a Second Brain;
- preparing data for scripts or AI agents.

The same vault can combine multiple use cases if we maintain sufficiently clear conventions.

## 1.5 Obsidian compared to other tools

Other tools address similar needs: Notion, Roam Research, Logseq, Joplin, Zettlr, or even traditional Markdown editors.

The uniqueness of Obsidian is not merely about writing in Markdown. Its strength comes from the combination of several elements:

```text
Fichiers locaux
      +
Markdown
      +
Liens et backlinks
      +
Métadonnées structurées
      +
Vues et recherche
      +
Extensions
```

The best tool always depends on the need. We must avoid choosing a software solely for its flashy features: the longevity and simplicity of data are often more important.

# 2. Installation and creating our first vault

## 2.1 Supported platforms

Obsidian is available on major desktop and mobile platforms: GNU/Linux, Windows, macOS, Android, iPhone, and iPad.

In this course, we mainly detail GNU/Linux, but the vault's operation remains largely identical across other systems.

## 2.2 Installing Obsidian on GNU/Linux with Flatpak

If Flatpak is available on our distribution, we can install Obsidian from Flathub:

```bash
flatpak install flathub md.obsidian.Obsidian
```

Then launch it:

```bash
flatpak run md.obsidian.Obsidian
```

To update Flatpak applications:

```bash
flatpak update
```

To uninstall Obsidian:

```bash
flatpak uninstall md.obsidian.Obsidian
```

## 2.3 Installing with AppImage

We can download the AppImage from the official website, make it executable, and then launch it:

```bash
chmod u+x Obsidian-<version>.AppImage
./Obsidian-<version>.AppImage --no-sandbox
```

The AppImage is convenient when we want to use an application without a traditional installation via the package manager.

## 2.4 Installing with Snap

The official documentation also provides a downloadable Snap package. Once the file is retrieved:

```bash
sudo snap install obsidian_<version>_<arch>.snap --dangerous --classic
```

The options used here have important meaning: the downloaded package is not validated by the Snap store, hence `--dangerous`, and `--classic` allows broader access to the file system so the application can work with our notes.

## 2.5 Creating our first vault

At startup, we can create a new vault or ask Obsidian to open an existing folder as a vault.

To create a new vault:

1. choose **Create a new vault**;
2. give it a name;
3. choose its location;
4. confirm.

For example, we can create:

```text
~/Documents/Notes/
```

It is useful to choose a location we know how to back up correctly.

## 2.6 Opening an existing Markdown folder

We don't have to start with an empty folder. A directory containing existing Markdown files can become a vault.

This is an important point for portability: we can build our documentation independently of Obsidian and then use Obsidian as a viewing and editing interface.

## 2.7 Editing a vault with other software

Since notes are simple files, we can open the same folder with an external editor:

```bash
code ~/Documents/Notes
```

or:

```bash
vim ~/Documents/Notes/Cours.md
```

However, we must keep in mind that some Obsidian-specific syntaxes, such as Wikilinks `[[...]]`, may not be interpreted the same way by all editors.

# 3. Getting to know the interface

Obsidian's interface is centered around the workspace. It can be deeply customized without modifying the files themselves.

## 3.1 Main interface areas

We generally find:

- the vertical ribbon;
- the left sidebar;
- the central area with one or more tabs;
- the right sidebar;
- the status bar;
- panels for search, backlinks, properties, graph, etc.

Panels can be moved and rearranged according to our working style.

## 3.2 Tabs and tab groups

Multiple notes can be opened simultaneously as tabs. We can also divide the workspace to compare two notes, edit a note while consulting another, or display a database next to a document.

This approach is particularly useful for writing and research.

## 3.3 Edit mode and read mode

A note can primarily be viewed in several modes:

- **Live Preview**, which allows editing Markdown while displaying part of its rendered output;
- **Source mode**, which directly displays the Markdown syntax;
- **Reading view**, designed for reading the final rendered output.

Source mode is particularly useful when working with YAML or when we want to understand exactly what is stored in the file.

## 3.4 Command palette

The command palette allows quickly executing Obsidian's functions and installed plugins.

On GNU/Linux and Windows:

```text
Ctrl + P
```

On macOS:

```text
Cmd + P
```

We can then type a few letters of a command's name. The search is approximate, which avoids needing to know the exact name.

The command palette is one of the most useful tools to master: it often allows avoiding navigating through menus.

## 3.5 Quick note opening

The usual shortcut for **Quick Switcher** is:

```text
Ctrl + O
```

We then type part of the note name we're searching for.

## 3.6 Creating a note

The usual shortcut is:

```text
Ctrl + N
```

The exact behavior can be customized in the shortcut settings.

## 3.7 Search within the current note

To search for text in the active note:

```text
Ctrl + F
```

## 3.8 Global search

Global search is accessible with:

```text
Ctrl + Shift + F
```

This distinction is important:

```text
Ctrl + P         → palette de commandes
Ctrl + F         → recherche dans le fichier actif
Ctrl + Shift + F → recherche dans le vault
Ctrl + O         → ouverture rapide d'une note
```

## 3.9 Settings

Settings allow managing, among other things:

- the editor;
- files and links;
- appearance;
- shortcuts;
- core modules;
- additional modules;
- plugin-specific settings.

Recent versions of Obsidian include a search within settings, which is particularly useful when many plugins are installed.

# 4. Writing with Markdown in Obsidian

## 4.1 Why Markdown?

Markdown is a lightweight markup language designed to remain readable even without a rendering engine.

For example:

```markdown
# Mon titre

Voici un paragraphe avec du **gras** et de l'*italique*.
```

remains understandable in any text editor.

For a more complete presentation of the language, see [[Markdown]].

## 4.2 Headings

```markdown
# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
```

We should use heading levels to express logical hierarchy, not just to change text size.

## 4.3 Bold, italic, and strikethrough

```markdown
**texte en gras**
*texte en italique*
~~texte barré~~
```

## 4.4 Lists

Bullet list:

```markdown
- premier élément
- deuxième élément
- troisième élément
```

Ordered list:

```markdown
1. premier élément
2. deuxième élément
3. troisième élément
```

## 4.5 Checkboxes

```markdown
- [x] Tâche terminée
- [ ] Tâche à faire
```

These tasks are simple Markdown lines. They can be searched by Obsidian and used by certain plugins or scripts.

## 4.6 Blockquotes

```markdown
> Une citation ou une information mise en retrait.
```

## 4.7 Code blocks

We can insert a code block using three backticks:

````markdown
```python
print("Bonjour")
```
````

Obsidian performs syntax highlighting for many languages.

## 4.8 Web links

```markdown
[Site officiel d'Obsidian](https://obsidian.md/)
```

## 4.9 Images

In standard Markdown:

```markdown
![Description](image.png)
```

With Obsidian's transclusion syntax:

```markdown
![[image.png]]
```

## 4.10 Tables

```markdown
| Nom | Statut |
| --- | --- |
| Projet A | actif |
| Projet B | terminé |
```

Obsidian now provides a more comfortable table editing experience directly in the editor, though the file remains a Markdown table.

## 4.11 Callouts

Callouts allow highlighting information:

```markdown
> [!note]
> Ceci est une note importante.
```

Other examples:

```markdown
> [!warning]
> Attention à cette opération.
```

```markdown
> [!tip]
> Une astuce utile.
```

## 4.12 Mermaid diagrams

Obsidian can render Mermaid diagrams from a code block:

````markdown
```mermaid
flowchart LR
    A[Note A] --> B[Note B]
    B --> C[Note C]
```
````

See also [[Mermaid pour Obsidian]].

## 4.13 HTML in a note

Obsidian can interpret certain HTML elements directly within a note:

```html
<span class="important">Texte important</span>
```

We should use this feature with moderation: the more a document depends on display-specific HTML, the less portable it remains as plain Markdown.

# 5. Linking and organizing our knowledge

## 5.1 Internal links or Wikilinks

To create a link to a note:

```markdown
[[Nom de la note]]
```

We can display different text:

```markdown
[[Nom de la note|texte affiché]]
```

Obsidian can automatically update internal links when we rename a file, if this option is enabled.

## 5.2 Links to a heading

We can create a link to a specific section:

```markdown
[[Nom de la note#Titre de la section]]
```

## 5.3 Links to a block

Obsidian also allows referencing a specific block. After creating or selecting a block ID, a link can take this form:

```markdown
[[Nom de la note#^identifiant]]
```

## 5.4 Transclusion

Adding `!` before an internal link allows including the linked content in the current note:

```markdown
![[Nom de la note]]
```

We can also include a section:

```markdown
![[Nom de la note#Une section]]
```

Transclusion avoids duplicating information that already exists elsewhere.

## 5.5 Backlinks

When note A contains:

```markdown
[[Note B]]
```

Obsidian can display in Note B that Note A points to it. This reverse relationship is called a **backlink**.

Backlinks are very useful for discovering the contexts in which information has been used.

## 5.6 Tags

A tag is written with a hash symbol attached to the word:

```markdown
#informatique
```

A space after the `#` would create a Markdown heading instead of a tag.

Tags can be hierarchical:

```markdown
#informatique/linux
```

They are well-suited for cross-cutting categories, but we should avoid turning a collection of hundreds of inconsistent tags into a second classification system.

## 5.7 Folders, tags, links, and properties

These four mechanisms do not serve the same purpose:

```text
Dossier    → où le fichier est rangé physiquement
Tag        → marqueur transversal léger
Lien       → relation vers une autre note
Propriété  → attribut structuré de la note
```

For example, a course can live in `Cours/`, have the property `niveau: debutant`, be tagged `#markdown`, and contain a link to `[[YAML]]`.

## 5.8 Aliases

Aliases allow giving multiple names to the same note. They are now managed as a native property:

```yaml
---
aliases:
  - Utilisation Obsidian
  - Raccourcis Obsidian
---
```

A search or link creation can then find the note using these aliases.

## 5.9 The graph

The graph module represents notes as nodes and their links as edges.

It includes, for example:

- a global graph of the vault;
- a local graph centered on the active note.

The graph is very useful for exploring connections, but it does not replace good organization. A dense graph can be visually impressive while providing little actionable information.

# 6. Properties and YAML Frontmatter

One of the major advancements in Obsidian since the initial 2023 course is the integration of **Properties** as the central mechanism for manipulating note metadata.

## 6.1 What is a property?

A property associates a name with a structured value.

Example:

```yaml
---
type: cours
statut: actif
niveau: debutant
---
```

We can interpret this note as an object:

```text
type   = cours
statut = actif
niveau = debutant
```

## 6.2 Where are properties stored?

Properties are stored in YAML at the beginning of the Markdown file, between two lines `---`:

```yaml
---
auteur: "Michaël Launay"
date: 2026-08-16
publie: true
---
```

Obsidian's graphical interface does not replace the YAML: it serves as a data editing interface that remains present in the file.

## 6.3 Property types

Obsidian supports several property types, including:

- text;
- list;
- number;
- checkbox;
- date;
- datetime;
- tags.

The choice of type influences how Obsidian edits, filters, and displays the value.

## 6.4 Example of a structured note

```yaml
---
type: cours
statut: actif
niveau: debutant
auteurs:
  - "Michaël Launay"
date_creation: 2023-02-03
date_modification: 2026-08-16
confidentialite: publique
---
```

We can then add regular Markdown content:

```markdown
# Introduction

Contenu du cours...
```

## 6.5 Text values

```yaml
---
titre: "Introduction à Obsidian"
---
```

A text property should contain short, atomic information. The note body remains preferable for longer explanations.

## 6.6 Lists

```yaml
---
themes:
  - obsidian
  - markdown
  - gestion-des-connaissances
---
```

Lists are suitable when multiple values can be associated with the same property.

## 6.7 Numbers

```yaml
---
niveau_difficulte: 2
---
```

A number property must contain a number, not an expression like `1 + 1`.

## 6.8 Booleans

```yaml
---
publie: true
archive: false
---
```

## 6.9 Dates

```yaml
---
date_creation: 2026-08-16
---
```

The ISO format `YYYY-MM-DD` is particularly convenient for automated processing.

## 6.10 Links in properties

A text property or a list value can contain an internal link. In YAML, we must be careful with quotes:

```yaml
---
projet: "[[Projet OSIA]]"
participants:
  - "[[Alice Dupont]]"
  - "[[Bob Martin]]"
---
```

## 6.11 Default properties

Obsidian recognizes several special properties:

```yaml
---
tags:
  - cours
  - obsidian
aliases:
  - Cours Obsidian
cssclasses:
  - cours-technique
---
```

The older singular forms `tag`, `alias`, and `cssclass` have been deprecated in favor of `tags`, `aliases`, and `cssclasses`.

## 6.12 Properties as a data model

Once we consistently use properties, our vault is no longer just a collection of documents. It becomes a **structured document database**.

For example:

```yaml
---
type: livre
auteur: "Douglas Hofstadter"
statut_lecture: en_cours
note: 5
---
```

and:

```yaml
---
type: livre
auteur: "Donald Knuth"
statut_lecture: a_lire
note:
---
```

can then be filtered, sorted, and displayed together.

## 6.13 Limitations of properties

Properties are designed for relatively simple and atomic information. Deeply nested YAML structures are not properly supported by the properties editor.

Therefore, we should avoid turning the frontmatter into a complex document. When information becomes narrative or highly structured, the Markdown body or a linked note is often more appropriate.

# 7. Search and retrieve information

## 7.1 Full-text search

Global search allows you to find occurrences of a word or expression within the vault.

To search for an exact phrase:

```text
"gestion des connaissances"
```

## 7.2 Search operators

Obsidian provides specialized search operators.

Search within file names:

```text
file:Obsidian
```

Search within a path:

```text
path:Cours
```

Search for a tag:

```text
tag:#informatique
```

Search for an incomplete task:

```text
task-todo:Obsidian
```

## 7.3 Combining searches

```text
markdown linux
```

searches for files containing both terms.

```text
markdown OR linux
```

searches for files containing at least one of the terms.

To exclude:

```text
markdown -windows
```

## 7.4 Search by properties

Properties can be used in a query.

Notes possessing the `aliases` property:

```text
[aliases]
```

Notes where the status equals `actif`:

```text
[statut:actif]
```

Combination:

```text
[type:cours] [statut:actif]
```

Here we see the benefit of a consistent vocabulary: if we use `actif`, `active`, `en_cours`, and `courant` interchangeably to express the same idea, our queries become unnecessarily complicated.

## 7.5 Regular expressions

Search also accepts JavaScript-style regular expressions.

For example, to search for an ISO date:

```text
/\d{4}-\d{2}-\d{2}/
```

This capability becomes interesting for auditing and maintaining large vaults.

## 7.6 Search or Databases?

Search and Databases are complementary:

```text
Recherche → retrouver rapidement une information ou un ensemble de fichiers
Base      → construire une vue durable et structurée sur un ensemble de notes
```

# 8. Templates and daily notes

## 8.1 The Templates module

Templates is a core module in Obsidian. It allows inserting a predefined template into the active note.

We start by creating a folder, for example:

```text
Templates/
```

Then, in the **Templates** module settings, we specify this folder as the location for templates.

## 8.2 First template

Let's create:

```text
Templates/Cours.md
```

with:

```markdown
---
type: cours
statut: actif
date_creation: {{date:YYYY-MM-DD}}
---

# {{title}}

## Objectifs

## Cours

## Ressources
```

When inserting the template, Obsidian replaces recognized variables.

## 8.3 Built-in variables

The Templates module provides, among others:

```text
{{title}}
{{date}}
{{time}}
```

We can specify a format:

```text
{{date:YYYY-MM-DD}}
```

## 8.4 Templates and properties

Template properties are merged with those of the note when the template is inserted.

This ensures a minimal common structure across multiple note types.

For example, all our course notes can begin with:

```yaml
---
type: cours
statut: actif
niveau:
---
```

## 8.5 Daily notes: benefits

Daily notes allow creating a note corresponding to each day. They are useful for:

- recording activities;
- quickly capturing an idea;
- noting decisions;
- tracking tasks;
- maintaining a journal;
- creating a chronological memory.

## 8.6 Setting up daily notes

We enable the core **Daily notes** module, then configure:

- the date format;
- the destination folder;
- optionally a template.

Example path:

```text
Journal/2026-08-16.md
```

## 8.7 Example of a daily template

```markdown
---
type: journal
date: {{date:YYYY-MM-DD}}
---

# {{date:YYYY-MM-DD}}

## À faire

- [ ]

## Notes

## Décisions

## Bilan
```

The `journal` type here is a convention of our own vault: Obsidian does not impose any specific terminology.

# 9. Bases: Transforming the vault into a document database

**Bases** is now a core module in Obsidian. It allows us to build views similar to a database on our files and their properties.

The fundamental point is as follows:

> [!important]
> A Base does not move our data into a proprietary database. The data remains in the Markdown files and their Properties. The Base defines a view on this data.

## 9.1 Principle

Imagine several notes:

```yaml
---
type: livre
auteur: "Auteur A"
statut_lecture: lu
note: 5
---
```

```yaml
---
type: livre
auteur: "Auteur B"
statut_lecture: a_lire
note:
---
```

A Base can present them as a table:

```text
Nom              Auteur     Statut     Note
------------------------------------------------
Livre A          Auteur A   lu         5
Livre B          Auteur B   a_lire
```

## 9.2 `.base` Files

A Base can be saved in a file with the extension:

```text
.base
```

For example:

```text
Livres.base
```

The definition of a Base can also be integrated into a Markdown note.

## 9.3 Filtering Data

We can decide that a Base should only display notes meeting certain conditions, for example:

```text
type = livre
```

or:

```text
type = projet
statut = actif
```

## 9.4 Table View

The Table View typically represents:

```text
une ligne    = un fichier
une colonne  = une propriété ou une valeur calculée
```

This representation is particularly suitable for lists of projects, books, people, resources, or materials.

## 9.5 List View

The List View is more compact. It is suitable when we want to primarily display a set of notes without using many columns.

## 9.6 Card View

The Card View displays files as cards and can leverage images. It is well-suited for visual collections: books, movies, recipes, locations, or product documentation.

## 9.7 Geo Map View

Current versions of Bases also offer a map view that displays files as geographical points when their data is suitable for this type of representation.

This view clearly illustrates the separation between **data** and **presentation**: the note retains its properties; multiple views can represent the same data differently.

## 9.8 Sorting and Grouping

We can sort a view by date, priority, author, status, or any other relevant field.

We can also group notes, for example:

```text
Projet
├── actif
├── en_pause
└── termine
```

## 9.9 Formulas

Bases supports calculated formulas based on properties.

The important idea is not to copy a calculable value into each note, but to derive it when relevant.

## 9.10 Multiple Views on the Same Data

The same collection of notes can feed multiple views:

```text
                 ┌── Vue Table
Markdown + YAML ─┼── Vue Liste
                 ├── Vue Cartes
                 └── Vue Carte
```

Thus, we can have a "Current Projects" view, a "Projects by Priority" view, and a "Completed Projects" view without duplicating the files.

## 9.11 Base and Source of Truth

A Base is a **projection**. The canonical data remains in the note and its properties.

This rule is valuable for longevity: if we delete a Base, we do not delete the notes it presented.

# 10. Canvas and Visual Representation

## 10.1 What is Canvas?

Canvas is a core module designed for visual note-taking. It provides a two-dimensional space where we can arrange and link:

- notes;
- text cards;
- images;
- PDFs;
- other media;
- web pages.

## 10.2 The Canvas JSON Format

Obsidian saves Canvas files with the extension:

```text
.canvas
```

The format used is **JSON Canvas**, an open format designed to represent this type of visual grid.

This aligns with Obsidian's general philosophy: important information should not be locked in opaque storage.

## 10.3 Adding a Note to Canvas

We can drag a note from the vault into the Canvas or use the dedicated commands.

The note remains a normal Markdown file. The Canvas only contains the information necessary to present it in the visual space.

## 10.4 Text Cards

Canvas also lets you create a text card directly without creating a separate file in the vault.

A text card does not appear in the backlink graph in the same way as a note. If its content becomes important and we want lasting links to the rest of the vault, we can convert it into a file.

## 10.5 Linking Cards

Lines can connect cards. You can give each line a direction, a color and a label.

For example:

```text
[Problème] ──cause──> [Hypothèse]
     │
     └──solution──> [Décision]
```

## 10.6 Groups

You can group cards visually. This feature is useful for brainstorming, architecture analysis, or preparing a course.

## 10.7 Canvas, Mind Map, and Graph

These tools serve different purposes:

```text
Graphe Obsidian → représentation automatique des liens existants
Canvas          → organisation visuelle manuelle d'éléments
Mind Map        → structure principalement arborescente
Mermaid         → diagramme décrit textuellement et reproductible
```

The 2023 course used a community Mind Map plugin as the main example. Today, Canvas natively covers most of the visual mapping needs. A Mind Map plugin can still be useful, but it is no longer essential for teaching visualization in Obsidian.

# 11. Extend and Customize Obsidian

## 11.1 Core Plugins

Core plugins, or **Core plugins**, are provided with Obsidian. We can enable or disable them in the settings.

Among the important functions are:

- search;
- command palette;
- graph;
- backlinks;
- Templates;
- daily notes;
- Canvas;
- Bases;
- file recovery.

The exact list evolves with versions.

## 11.2 Community Plugins

The community develops many plugins to extend Obsidian.

They can add functions for:

- task management;
- calendar;
- publishing;
- queries;
- visualization;
- automation;
- integration with external tools.

## 11.3 Risks of Community Plugins

A plugin is code executed within our application. Therefore, we should not install plugins without considering their source and maintenance.

Some best practices:

- limit the number of plugins;
- check their activity and reputation;
- remove those we no longer use;
- keep Obsidian and plugins up to date;
- use the restricted mode to disable community plugins when necessary.

The more sensitive information our vault contains, the more important this discipline becomes.

## 11.4 Themes

Obsidian allows installing community themes from:

```text
Paramètres → Apparence → Thèmes
```

We must distinguish between the content of notes and their rendering: changing themes should not normally alter the Markdown data.

## 11.5 CSS Snippets

The modern method for adding our own CSS rules is to create **CSS snippets** in:

```text
<vault>/.obsidian/snippets/
```

For example:

```text
.obsidian/snippets/cours.css
```

with:

```css
.cours-important {
    font-weight: bold;
}
```

We then reload the list of snippets and enable the one we're interested in from:

```text
Paramètres → Apparence → CSS snippets
```

## 11.6 The `cssclasses` property

We can apply styles to certain notes using the property:

```yaml
---
cssclasses:
  - cours-technique
---
```

Then write a matching snippet:

```css
.cours-technique h1 {
    text-decoration: underline;
}
```

This approach is preferable to a customization that would depend on the exact name of a file.

# 12. Synchronize, Backup, and Version

## 12.1 Synchronization and Backup Are Not Synonyms

Synchronization replicates files across multiple devices. An error or deletion can therefore also be replicated.

A backup should allow us to return to a previous state independently.

We must distinguish:

```text
Synchronisation → disposer du même état sur plusieurs appareils
Sauvegarde       → pouvoir restaurer après une perte ou une erreur
Versionnement    → conserver l'histoire des modifications
```

## 12.2 Obsidian Sync

Obsidian offers an official paid service, Obsidian Sync, designed to synchronize vaults across multiple devices. The service provides version history and collaboration features depending on the plan used.

Using Obsidian Sync is not mandatory to use Obsidian.

## 12.3 External Synchronization Services

As a vault is a folder, we can use certain file synchronization tools. However, we must check their behavior with concurrent modifications and configuration files.

Blindly copying the same vault between multiple systems can generate conflicts if two devices modify the same file simultaneously.

## 12.4 Backup

A simple strategy can combine:

- the vault on the main machine;
- a regular copy on a different storage medium;
- a remote backup;
- optionally Git for text history.

The goal is to prevent a disk failure, human error, or faulty synchronization from destroying the sole copy of our data.

## 12.5 Using Git

Markdown files work very well with Git.

In the vault folder:

```bash
git init
```

Then:

```bash
git status
```

Add the files:

```bash
git add .
```

and create a commit:

```bash
git commit -m "Initialisation du vault Obsidian"
```

## 12.6 View Changes

```bash
git diff
```

We can thus precisely check the changes made to a Markdown file or its Frontmatter.

Example:

```diff
-statut: brouillon
+statut: actif
```

## 12.7 Git Is Not a Full Backup

Git is excellent for text file history, but does not constitute a complete backup strategy by itself.

A Git repository present only on the same disk as the vault will be lost with that disk.

Therefore, we need at least one other independent copy, ideally on a different storage medium or another machine.

## 12.8 What to Do with the `.obsidian/` Folder in Git?

There is no universal answer. Part of `.obsidian/` contains useful settings that we might want to version, particularly to reproduce the vault environment across multiple machines. Other elements may be local, temporary, or machine-dependent.

Therefore, we must explicitly decide what we version rather than systematically ignoring all of `.obsidian/`.

# 13. Capture Information with Obsidian Web Clipper

## 13.1 Overview

Obsidian Web Clipper is an official browser extension for saving web content into our vault.

It is available for Firefox, Chromium-based browsers, Safari, and Edge.

## 13.2 Why Use a Web Clipper?

Manually copying a web page has several drawbacks:

- loss of source;
- inconsistent formatting;
- missing date;
- lack of metadata;
- significant processing time.

A Clipper makes this capture reproducible.

## 13.3 Capture a Page

We can save all or part of a page's content into a Markdown note in our vault.

A template can produce, for example:

```yaml
---
type: ressource_web
titre: "Titre de la page"
url: "https://example.org/article"
date_capture: 2026-08-16
---
```

followed by the extracted content.

Here again, `type: ressource_web` is a convention of our own data model, not a type imposed by Obsidian.

## 13.4 Highlighter

The Web Clipper allows selecting and highlighting important passages before saving them.

This approach is often preferable to copying an entire long page that we will never reread.

## 13.5 Web Clipper Templates

We can create templates tailored to different sites or types of resources.

For example:

```text
Article scientifique → auteur, date, DOI, résumé
Documentation        → produit, version, URL
Article de veille    → source, thème, date de capture
```

The template then becomes a step in normalizing data as it enters our vault.

## 13.6 Variables, Filters, and Logic

The Web Clipper allows using variables from the page and transforming these values before inserting them into the document.

This capability is particularly interesting for creating structured captures rather than simple copy-paste.

## 13.7 Interpreter

The Web Clipper also provides an **Interpreter** that allows using natural language instructions to extract or transform certain information from a page.

However, we must maintain an important distinction:

```text
Extraction déterministe disponible → préférer la règle ou la variable
Interprétation sémantique nécessaire → l'IA peut être utile
```

Automatically generated information must remain verifiable from its source when its accuracy is important.

# 14. Automating Obsidian with the CLI

The **official Obsidian CLI** represents a significant advancement for advanced users, developers, and automation.

## 14.1 Principle

The CLI allows controlling Obsidian from a terminal for:

- searching;
- reading or creating notes;
- manipulating daily notes;
- querying tasks;
- leveraging tags and properties;
- querying Bases;
- accessing the history;
- triggering Obsidian commands;
- automating certain tasks.

## 14.2 Prerequisites

The CLI requires an Obsidian installer compatible with version 1.12 or later. In current versions, it is activated in the general settings under the **Command line interface** option.

The Obsidian application must be available; if it is not running, a command can start it.

## 14.3 Getting Help

```bash
obsidian help
```

To open the interactive terminal interface:

```bash
obsidian
```

## 14.4 Search in the vault

```bash
obsidian search query="gestion des connaissances"
```

## 14.5 Open the daily note

```bash
obsidian daily
```

## 14.6 Add a task to the daily note

```bash
obsidian daily:append content="- [ ] Relire le cours Obsidian"
```

## 14.7 Create a note from a template

```bash
obsidian create name="Cours Linux" template=Cours
```

## 14.8 List tags

```bash
obsidian tags counts
```

## 14.9 Query a Base

The CLI can query a Base and return various formats, including JSON, CSV, TSV, Markdown, or a list of paths.

Conceptual example:

```bash
obsidian base:query file=Livres format=json
```

We can then connect Obsidian to a Python script, shell, or another automation tool without having to parse all files ourselves.

## 14.10 Target a vault

We can specify the vault:

```bash
obsidian vault=Notes search query="Mermaid"
```

## 14.11 Target a file

Depending on the commands, we can designate a file by its name:

```bash
obsidian read file=Obsidian
```

or by its exact path:

```bash
obsidian read path="Cours/Obsidian.md"
```

## 14.12 Obsidian as a component of a system

The CLI fundamentally changes what we can build around Obsidian.

We can now consider a pipeline:

```mermaid
flowchart LR
    U[Utilisateur] --> O[Obsidian]
    O --> V[Vault]
    S[Script] --> C[CLI Obsidian]
    C --> O
    V --> G[Git]
```

Obsidian is therefore no longer just a graphical interface: it can become a controllable component of a larger document system.

## 14.13 Opening to AI agents

An AI agent should not be granted arbitrary access to our entire file system simply because it needs to manipulate notes. An explicit command interface allows for finer control over available operations.

For example, we might imagine capabilities such as:

```text
rechercher une note
lire une note
créer une note depuis un template
modifier une propriété
interroger une Base
présenter les changements avant validation
```

This approach naturally leads into a more advanced course on AI-augmented personal systems, while keeping Markdown files as durable memory.

# 15. Building a Knowledge Management System

## 15.1 Personal Knowledge Management

A personal knowledge management system, or **Personal Knowledge Management (PKM)**, does not consist of accumulating the largest possible number of notes.

A good system should allow us to:

```text
Capturer
   ↓
Structurer
   ↓
Relier
   ↓
Retrouver
   ↓
Réutiliser
```

If information can never be retrieved or reused, its accumulation adds little value.

## 15.2 Example: Lecture notes

We can create:

```text
Cours/
├── Linux.md
├── Git.md
├── Obsidian.md
└── Markdown.md
```

Each note can have properties:

```yaml
---
type: cours
statut: actif
niveau: debutant
themes:
  - informatique
---
```

We can then build a Base that automatically lists all courses.

## 15.3 Example: Project planning

A project note:

```yaml
---
type: projet
statut: actif
priorite: haute
responsable: "[[Alice Dupont]]"
---
```

can contain:

```markdown
# Projet A

## Objectif

## Décisions

## Tâches

- [ ] Première tâche
- [ ] Deuxième tâche

## Réunions

- [[2026-08-16 Réunion Projet A]]
```

A Base can provide an overview of projects while links maintain relationships between objects.

## 15.4 Example: Academic research

For each publication:

```yaml
---
type: publication_scientifique
titre: "Titre de la publication"
auteurs:
  - "Auteur A"
annee: 2026
statut_lecture: a_lire
---
```

Then in the body:

```markdown
## Résumé

## Méthode

## Résultats

## Limites

## Citations utiles

## Relations
```

We can then filter by author, year, or reading status.

## 15.5 Example: Technology monitoring

The Web Clipper can create a structured note:

```yaml
---
type: ressource_web
url: "https://example.org/"
date_capture: 2026-08-16
statut: a_examiner
---
```

A "To review" Base can display only:

```text
type = ressource_web
statut = a_examiner
```

After reading, we can evolve the status instead of physically moving the file between many folders.

## 15.6 Example: Daily Digital Journal

Daily notes offer a natural entry point for quickly capturing:

- what we are doing;
- what we are learning;
- decisions made;
- ideas that emerged;
- tasks to handle.

When one of these pieces of information becomes important, we can transform it into a dedicated note and link it to the daily note.

## 15.7 Avoiding the Note Graveyard

A common problem with Second Brain tools is capturing more and more information without ever revisiting it.

Therefore, we must build feedback mechanisms:

- Bases showing content to process;
- daily notes;
- saved searches;
- tasks;
- periodic reviews;
- links with active projects.

A useful vault is not the one with the most notes, but the one where useful information can be found at the right time.

## 15.8 Distinguishing Content, Metadata, and Views

We can summarize the modern architecture of a vault as follows:

```text
Markdown       → contenu durable
Properties     → métadonnées structurées
Liens          → relations
Bases          → vues structurées
Canvas         → représentation visuelle
Recherche      → accès transversal
Templates      → création cohérente
Web Clipper    → capture
CLI            → automatisation
Git            → histoire et réversibilité
```

This separation is fundamental. A view is not the data; it presents the data. A Canvas is not necessarily the canonical knowledge; it visually organizes elements. A plugin is not our knowledge base; it acts upon it.

## 15.9 A Sustainable Architecture

We can represent the whole system as follows:

```mermaid
flowchart TD
    M[Markdown] --> P[Properties YAML]
    M --> L[Liens]
    P --> B[Bases]
    L --> G[Graphe]
    M --> C[Canvas]
    M --> R[Recherche]
    T[Templates] --> M
    W[Web Clipper] --> M
    CLI[CLI] --> M
    M --> Git[Git / sauvegarde]
```

The center of the system remains the file we own.

## 15.10 Conclusion

Obsidian has evolved from an excellent interconnected Markdown note editor to a much broader document platform. The historical principles remain valid: local files, Markdown, links, and data control. However, Properties, Bases, Canvas, Web Clipper, and the CLI now allow us to build a true personal information system.

The right approach is to start with the simplest:

```text
1. écrire des notes lisibles ;
2. créer des liens utiles ;
3. ajouter quelques propriétés cohérentes ;
4. construire des vues seulement lorsqu'elles répondent à un besoin ;
5. automatiser seulement ce qui mérite de l'être.
```

This way, we avoid turning our note-taking tool into a more complex technical project than the knowledge it was meant to help us manage.

# 16. Resources

## 16.1 Official Documentation

The official documentation is the primary reference:

- <https://help.obsidian.md/>
- <https://obsidian.md/changelog/>

## 16.2 Useful Official Pages for This Course

- Installation: <https://obsidian.md/help/install>
- Settings: <https://obsidian.md/help/settings>
- Properties: <https://obsidian.md/help/properties>
- Search: <https://obsidian.md/help/plugins/search>
- Command Palette: <https://obsidian.md/help/plugins/command-palette>
- Templates: <https://obsidian.md/help/plugins/templates>
- Canvas: <https://obsidian.md/help/plugins/canvas>
- Bases: <https://obsidian.md/help/bases>
- Web Clipper: <https://obsidian.md/help/web-clipper>
- CLI: <https://obsidian.md/help/cli>

## 16.3 Community

The Obsidian community is also an important resource:

- <https://obsidian.md/community>

Community plugins and themes evolve rapidly. For this reason, it is preferable to first teach Obsidian's native mechanisms and then introduce extensions when they address a specific need.

## 16.4 Historical Course Resources

The following links appeared in the 2023 course and may still be useful as supplementary resources. Their content was not used as a reference to verify 2026 functions:

- Thibaut Lopes: <https://youtu.be/nREnpgixe9U>
- Thibaut Lopes: <https://youtu.be/GZGvi3ez-HM>
- UdeM Library: <https://youtu.be/VFpFbD4BXtc>
- LeMindMappeur: <https://www.youtube.com/watch?v=LPxyEJeVsPg>
