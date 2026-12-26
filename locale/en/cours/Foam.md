---
titre: Foam
type: cours
statut: a-relire
para: ressource
domaines:
- enseignement
- veille
themes:
- informatique
- gestion-des-connaissances
- prise-de-notes
- markdown
- outils
- editeurs
- vscode
resume: 'Course on Foam, the open source VS Code extension that transforms a folder of Markdown files into a knowledge management system: wikilinks, backlinks, graph, tags, templates, daily notes, queries, publishing, comparison with Obsidian, and usage on an OSIA vault.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
publication:
- notes-publiques
confidentialite: publique
rag: true
schema_version: 1
uid: 01M938TDBENAYSGP2EGYE0PNBK
date_creation: 2026-12-05
date_modification: 2026-12-05
metadata_verifiees: false
uid_source: 01M938TDBEQ1B05NZSM3Y68J9Y
empreinte_source: 460b1f3c90afbcb98fff7ae1b9a6319c
---
# Foam: A Knowledge Management System in VS Code

> [!abstract] Objective
> Understand what Foam is, how it transforms a folder of Markdown files into a linked knowledge base, how to install and configure it, and when to prefer it over Obsidian or use it as a complement.

> [!info] Information Status
> Command names, settings, and variables were verified in the Foam 0.50.0 manifest and documentation, as of December 5, 2026. Foam evolves quickly: when in doubt, refer to the official documentation (`docs.foam.md`) and the repository's changelog (`foambubble/foam`).

## 1. What is Foam?

**Foam** (`foam.foam-vscode`) is an open-source extension for Visual Studio Code, MIT-licensed, inspired by Roam Research and Obsidian. Unlike a monolithic application, Foam is designed as a **modular toolkit**: it adds to the editor what's needed for a simple folder of local Markdown files to become a personal knowledge management (PKM) system, while remaining natively compatible with Git.

Three ideas summarize its philosophy:

- **Files first.** The knowledge base is a folder of files (`.md`). Nothing is stored in a proprietary format; notes can be opened, modified, moved, or versioned with any tool.
- **The editor already exists.** Foam does not reinvent Markdown editing: it builds on VS Code and its extension ecosystem.
- **The repository is the product.** A Foam workspace is a standard Git repository, which can be shared, reviewed via pull request, and published as a static site.

## 2. Architecture

### 2.1. No Database

Everything is based on raw Markdown files on disk. The index (links, tags, graph) is built when the workspace opens and kept up to date as files change. Practical consequences:

- the repository is directly versionable with Git, without needing to ignore binary files;
- notes remain readable without Foam (on GitHub, in another editor, by a script);
- web publishing goes through standard static site generators (Jekyll, Eleventy, MkDocs, GitHub Pages); recent versions also offer Astro-based publishing and an experimental HTML export command.

### 2.2. What Foam Stores in the Repository

| Location | Role |
|---|---|
| `.vscode/settings.json` | Foam settings for this workspace (keys `foam.*`) |
| `.vscode/extensions.json` | Recommended extensions for people opening the repository |
| `.foam/templates/` | Note templates (folder configurable via `foam.templates.folder`) |
| `.foam/queries/` | Saved queries, displayed as *Smart Folders* |

### 2.3. The Extension Ecosystem

The official template repository (`foambubble/foam-template`) recommends, besides Foam, **Markdown All in One** (shortcuts, table of contents, lists), **Prettier** (formatting), and the **Gray Matter** theme. Depending on needs, *Markdown Preview Enhanced* (rich rendering, LaTeX/MathJax), a Mermaid extension for diagrams, and *Paste Image* for pasting images from the clipboard are commonly added. These are choices, not dependencies: Foam works alone.

## 3. Installation and Setup

1. Install VS Code, then install the **Foam** extension from the marketplace (identifier `foam.foam-vscode`).
2. Create the workspace, either:
   - from the template repository (`foambubble/foam-template`) (click *Use this template* on GitHub, then `git clone`);
   - by simply opening an existing folder of Markdown files.
3. Open the folder in VS Code and accept the recommended extensions.
4. Create your first note using the **Foam: Create New Note** command, then type `[[` to link.

Foam also provides a browser entry point; thus, using it in VS Code for the Web is possible, within the limitations of that environment.

## 4. Links

### 4.1. Wikilinks

The basic syntax is `[[nom-de-la-note]]`. As soon as you type `[[`, Foam suggests completions; hovering over a link displays a preview of the target note; a link to a non-existent note becomes a *placeholder* that can be created with a single click.

| Syntax | Effect |
|---|---|
| `[[note]]` | Link to a note, resolved by its identifier in the workspace |
| `[[note\|texte affiché]]` | Link with display alias |
| `[[note#Titre de section]]` | Link to a section |
| `[[note#^identifiant]]` | Link to a block with anchor `^identifiant` at the end of the block |
| `[[/chemin/depuis/la/racine]]`, `[[./fichier]]` | Path-based link (starts with `/` or `.`) |
| `[[dossier]]` | Link to a folder, resolved to `dossier/index.md` or `dossier/README.md` |
| `![[note]]` | Embedding (inclusion) of the note's content in the preview |

Foam also resolves **aliases** declared in the YAML frontmatter (`aliases: [...]`). Two commands convert links in either direction: **Foam: Convert Wikilink to Markdown Link** and **Foam: Convert Markdown Link to Wikilink**.

### 4.2. Reference link definitions

Wikilinks are not part of standard Markdown: GitHub or Jekyll do not follow them. Foam can therefore generate, at the bottom of each note, **reference definitions** in standard Markdown format, for example:

```markdown
[Data Science]: data-science.md "Data Science"
```

The setting `foam.edit.linkReferenceDefinitions` defaults to `off`; choose `withExtensions` or `withoutExtensions` depending on what the publishing tool expects. Foam does not need it to function: it serves as a bridge to tools that ignore wikilinks.

### 4.3. Backlinks and refactoring

The **Connections** panel lists notes that reference the active document, its outgoing links, or both. When renaming or moving a file, Foam updates the corresponding wikilinks throughout the workspace (`foam.links.sync.enable`, enabled by default). This is one of the major differences with a simple Markdown folder: the structure can evolve without breaking links.

## 5. Tags

- In the text: `#apprentissage-automatique`.
- In the frontmatter: `tags: [apprentissage-automatique, data-science]`.
- Hierarchical: `#programmation/langages/python`.

The **Tag Explorer** panel allows navigation by tag; **Foam: Search Tag** initiates a search, and **Foam: Rename Tag** renames a tag throughout the workspace. Tags also appear in the graph.

## 6. The graph

The command **Foam: Show Graph** opens an interactive view of connections. In recent versions:

- Notes are circles, tags are diamonds, folders are squares, *placeholders* are dashed rings, attachments and images are hollow rings;
- Coloring is done by directory or by **type**, meaning according to the `type` property in the frontmatter;
- Custom groups filter or color based on type, path, a tag, title, or any key in the frontmatter (regular expressions `/…/` are accepted);
- The setting `foam.graph.views` defines named views; the one named `Default` applies on opening. The old setting `foam.graph.style` is still read but deprecated.

A vault whose frontmatter already includes a `type` per note (e.g., course, source, project...) therefore gets a useful, color-coded graph without any additional work.

## 7. Daily notes and templates

### 7.1. Daily notes

- **Foam: Open Today's Note** (`Alt+D`) opens or creates the current day's note.
- **Foam: Open Daily Note** (`Alt+H`) does the same for a selected date.
- Input shortcuts like `/tomorrow` or `/+1d` insert a link to a note from another day.

> [!warning] Recent change
> Since version 0.47, the location and name of daily notes are no longer configured using the keys `foam.openDailyNote.directory`, `filenameFormat`, `titleFormat`, or `fileExtension` (deprecated and ignored). They are set by the template `daily-note`; if not present, the note is created in `journal/AAAA-MM-JJ.md`. Only `foam.openDailyNote.onStartup` remains active.

### 7.2. Templates

Templates live in `.foam/templates/`. Two names are recognized by default: `new-note` (the *Create New Note* command) and `daily-note`. The **Foam: Create New Note From Template** command offers additional templates, and **Foam: Create New Template** creates a new one.

A Markdown template can include a `foam_template` block in its frontmatter, with the keys `filepath`, `name`, and `description`:

```markdown
---
foam_template:
  name: Fiche de lecture
  description: Note de synthèse d'un livre ou d'un article
  filepath: 'Lectures/$FOAM_TITLE.md'
type: source
---
# $FOAM_TITLE

Créée le ${FOAM_DATE_FORMAT:YYYY-MM-DD}.

$FOAM_SELECTED_TEXT
```

Main variables:

| Variable | Content |
|---|---|
| `FOAM_TITLE`, `FOAM_TITLE_SAFE`, `FOAM_SLUG` | Requested title, its safe version for a filename, its "slug" version |
| `FOAM_SELECTED_TEXT` | Text selected at the time of creation; the selection is replaced by a link to the new note |
| `FOAM_CURRENT_DIR` | Folder of the active file |
| `FOAM_DATE_YEAR`, `FOAM_DATE_MONTH`, `FOAM_DATE_DATE`, `FOAM_DATE_DAY_NAME`… | Date components |
| `FOAM_DATE_FORMAT` | Free-form date, for example `${FOAM_DATE_FORMAT:YYYY-MM-DD}` |
| `FOAM_PREVIOUS_DAILY_NOTE` | Previous daily note |

VS Code snippets variables also work. For more complex cases, a template can be written in **JavaScript** (`new-note.js`, `daily-note.js`): it exports a function `createNote` that returns the note content and path. These templates execute code only in a trusted workspace (*trusted workspace*).

## 8. Panels and queries

Foam adds the **Connections**, **Tag Explorer**, **Notes**, **Orphans** (notes with no links), **Placeholders** (links to notes that don't exist yet), and **Smart Folders** views to the Explorer sidebar. Settings `foam.orphans.exclude` and `foam.placeholders.exclude` remove folders from these reports.

Recent versions include a **query engine**: code blocks `foam-query` (and `foam-query-js`) placed in a note display a calculated list of notes, and **Smart Folders** are saved queries stored in `.foam/queries/`. The exact syntax is described in the *Foam queries* documentation page.

## 9. Useful commands and settings

| Command | Usage |
|---|---|
| Foam: Create New Note / Create New Note From Template | Create a note |
| Foam: Go to Note (`Ctrl+Alt+P`) | Open a note by name |
| Foam: Open Today's Note / Open Daily Note | Daily notes |
| Foam: Open Random Note | Discover a random note |
| Foam: Show Graph | Display the graph |
| Foam: Update Wikilink Definitions | Regenerate link definitions |
| Foam: Rename Tag / Search Tag | Manage tags |
| Foam: Lint Workspace (Experimental) | Check the workspace (old "janitor") |

| Setting | Default | Role |
|---|---|---|
| `foam.files.exclude` / `foam.files.include` | glob list / `**/*` | Scope of indexed files |
| `foam.files.newNotePath` | `root` | New notes at root or in current folder (`currentDir`) |
| `foam.files.notesExtensions` | empty | Additional extensions treated as notes (`mdx`, `txt`…) |
| `foam.completion.label` | `path` | Suggested label for completion: path, title, or identifier |
| `foam.completion.useAlias` | `never` | Add alias when path differs from title |
| `foam.completion.linkFormat` | `wikilink` | Complete as wikilink or Markdown link |
| `foam.edit.linkReferenceDefinitions` | `off` | Generate reference definitions |
| `foam.links.sync.enable` | `true` | Update links on rename |
| `foam.links.hover.enable` | `true` | Hover preview |
| `foam.preview.embedNoteType` | `full-card` | Style of inclusions in preview |
| `foam.graph.views` | `[]` | Named graph views |

Minimal example of `.vscode/settings.json`:

```json
{
  "foam.files.exclude": ["**/.obsidian/**/*", "**/scripts/**/*"],
  "foam.files.newNotePath": "currentDir",
  "foam.completion.label": "title",
  "foam.edit.linkReferenceDefinitions": "off"
}
```

## 10. Foam vs Obsidian

| Criterion | Foam | Obsidian |
|---|---|---|
| Nature | VS Code extension, open source (MIT) | Dedicated application, free but not open source |
| Storage | Markdown files | Markdown files |
| Wikilinks, aliases, sections, blocks, inclusions | Yes | Yes |
| Backlinks, graph, tags | Yes | Yes |
| YAML properties | Plain text editing | Dedicated graphical interface |
| Queries | Blocks `foam-query`, *Smart Folders* (recent) | Built-in databases and Dataview plugin, mature ecosystem |
| Plugins | General VS Code extensions | Specialized note-taking plugins (Excalidraw, Kanban…) |
| Mobile | No dedicated app | iOS and Android apps |
| Developer workflow | Native: terminal, Git, multi-cursor, regex search, tasks | Possible via plugins |
| Publishing | Free: any static site generator | Paid service or plugins |

**Strengths of Foam.** Native integration with developer workflow: terminal, Git, Python or Bash scripts on files, global regex replacement, multi-cursor editing, and full freedom over rendering and hosting. It's also a good choice when knowledge base lives in the same repository as code or technical documentation.

**Weaknesses.** No graphical interface for YAML properties, a younger query engine compared to Dataview, and a less polished interface than Obsidian for pure reading or mobile use.

## 11. Using Foam on an Obsidian vault or OSIA

Both tools read the same files; you can open an Obsidian vault in VS Code with Foam, without conversion, and switch between them as needed. Some precautions:

- **Exclude technical folders** from indexing (`.obsidian/`, scripts, generated outputs) via `foam.files.exclude`.
- **Keep `foam.edit.linkReferenceDefinitions` on `off`**: otherwise Foam adds lines at the end of notes, creating noise in Git and Obsidian.
- **Do not rely on Obsidian plugins**: Dataview blocks, Excalidraw drawings, or Kanban tables are not interpreted by Foam; they remain plain text.
- **Respect vault rules**: in an OSIA vault, the frontmatter is a validated data model. Foam doesn't know this; a Foam template must produce a compliant frontmatter, and validation (`make valider`) remains the reference.
- **Leverage `type`**: graph coloring via `type` and grouping by frontmatter keys directly use OSIA metadata.

In this setup, Obsidian remains the tool for reading, capturing, and mobile consultation; Foam and VS Code handle bulk operations: renames, link refactoring, regex corrections, and reviewing *diffs*.

## 12. Best practices

1. **Version control from day one**: `git init`, frequent commits, and a minimal `.gitignore`.
2. **Name files in a stable and unique way**: wikilinks resolve by identifier; two files with the same name require writing paths.
3. **Create few templates, but use them**: one for regular notes, one for the journal, one per recurring note type.
4. **Monitor Orphans and Placeholders**: these are the two health indicators of a linked database.
5. **Decide early on publication**: if the repository should be read on GitHub or published, enable reference definitions or choose the Markdown link format.
6. **Share settings**: `.vscode/settings.json` and `.vscode/extensions.json` in the repository give everyone the same environment.

## 13. Exercises

1. Create a workspace from `foam-template`, write five linked notes, then display the graph.
2. Rename a highly referenced note and verify in `git diff` that all links followed.
3. Write a "reading note" template using `foam_template.filepath` and apply it from a selected text.
4. Configure a colored `Default` graph view by `type`.
5. Open an existing Obsidian vault with Foam, adjust exclusions, and list what doesn't display the same way in both tools.

## Resources

- Documentation: <https://docs.foam.md/>
- Source code and changelog: <https://github.com/foambubble/foam>
- Template repository: <https://github.com/foambubble/foam-template>
- Marketplace: <https://marketplace.visualstudio.com/items?itemName=foam.foam-vscode>
- See also: [[Obsidian]], [[Markdown]], [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA]]
