---
schema_version: 1
uid: 01M02EX5BRVVBQB6ZD336D03QW
titre: Markdown
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- markdown
- redaction
- obsidian
resume: 'Comprehensive course on Markdown: CommonMark, GitHub Flavored Markdown, GitHub and Obsidian extensions, portability, accessibility, security, mathematics, diagrams, and automation.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BRHTE5B8223N38ME6A
empreinte_source: d755e102698ffe918a2926e979755a73
---
# Markdown

> [!abstract] Objective
> Master Markdown as a sustainable working format: the CommonMark standard and GitHub Flavored Markdown, what each tool adds (GitHub, GitLab, Obsidian, Pandoc), portability between them, accessibility, security of embedded HTML, mathematics and diagrams, and automation (lint, conversion, generation).

See also: [[Obsidian]], [[Mermaid pour Obsidian]], [[git]], [[HTML]], [[Visual studio code]].

## Course Objectives

By the end of this course, we will be able to:

- write a Markdown document that is readable even without graphical rendering;
- distinguish **historical Markdown**, **CommonMark**, **GitHub Flavored Markdown (GFM)**, and Obsidian-specific extensions;
- produce documents portable between Obsidian, GitHub, GitLab, Pandoc, and documentation generators;
- correctly use headings, lists, blockquotes, links, images, tables, and code blocks;
- write Obsidian notes with wikilinks, transclusions, properties, callouts, formulas, and diagrams;
- avoid security pitfalls related to HTML, external links, and remote content;
- integrate a Markdown linter into Git and a CI pipeline;
- deliberately choose non-portable extensions when their benefits justify it.

> [!important]
> There is no **single universal Markdown**. Markdown refers to a family of closely related syntaxes. A file may be perfectly valid in Obsidian and render differently on GitHub, Pandoc, or a CMS.

---

# Table of Contents

1. Origins and standardization
2. The mental model: source, parser, and rendering
3. Paragraphs and line breaks
4. Headings
5. Emphasis, strong emphasis, and other styles
6. Escaping and special characters
7. Lists
8. Blockquotes
9. Inline code and code blocks
10. Links
11. Images
12. Tables
13. Horizontal rules
14. Raw HTML in Markdown
15. GitHub Flavored Markdown in practice
16. Obsidian: links and transclusions
17. Obsidian: tags
18. Obsidian: properties and YAML frontmatter
19. Obsidian: callouts
20. Obsidian: comments and highlighting
21. Footnotes
22. Mathematics
23. Mermaid diagrams
24. Dialects: compatibility matrix
25. Portability: writing for multiple engines
26. Accessibility
27. Security
28. Technical writing style
29. Markdown linting
30. Automatic formatting
31. Markdown and Git
32. READMEs and project documentation
33. Markdown with Pandoc and other converters
34. Markdown in documentation generators
35. CMS cases like Grav
36. Common mistakes
37. Recommended strategy for this Obsidian vault
38. Hands-on exercises
39. Final project — Portable technical documentation
40. Markdown checklist
41. Summary
42. References

# 1. Origins and Standardization

## 1.1 The Birth of Markdown

Markdown was published in **2004** by John Gruber, with contributions from Aaron Swartz. The goal was to enable writing structured documents in plain text with a syntax that remains readable as-is.

Markdown was not created "for Reddit": Reddit was launched in 2005. Markdown was later adopted by many tools, including software forges, static site generators, ticket systems, notebooks, and note-taking applications.

The fundamental principle is:

> The source file must remain understandable by a human even if no Markdown engine transforms it into HTML.

Markdown is a **lightweight markup language**, not a programming language.

## 1.2 Why Do Dialects Exist?

The original description of Markdown intentionally left several cases ambiguous. Implementations have therefore diverged on details such as:

- nested lists;
- HTML blocks;
- line breaks;
- underscores within words;
- tables;
- footnotes;
- heading identifiers.

This divergence led to the **CommonMark** project, which defines a much more precise grammar and a set of conformance tests.

## 1.3 CommonMark

As of August 29, 2026, the latest published CommonMark specification is **0.31.2**, dated January 28, 2024.

CommonMark defines, among other things:

- paragraphs;
- ATX and Setext headings;
- emphasis and strong emphasis;
- blockquotes;
- lists;
- indented or fenced code blocks;
- links;
- images;
- standard autolinks;
- raw HTML;
- escapes.

CommonMark **does not define** among other things:

- tables;
- task lists;
- strikethrough;
- footnotes;
- callouts;
- wikilinks;
- YAML frontmatter properties;
- Mermaid;
- mathematical formulas.

## 1.4 GitHub Flavored Markdown

**GitHub Flavored Markdown (GFM)** is a strict superset of CommonMark.

The current formal GFM specification is **0.29-gfm**. It primarily adds:

- tables;
- task list items;
- strikethrough;
- extended autolinks;
- restrictions on certain HTML elements for security.

GitHub.com also adds platform-specific features that are not all part of the formal GFM specification:

- `@user` mentions;
- references `#123` to issues and pull requests;
- emoji codes;
- footnotes;
- alerts;
- Mermaid rendering;
- mathematical rendering;
- automatic links to commits and other GitHub objects.

This distinction is important when targeting a GFM engine other than GitHub.com.

## 1.5 Obsidian Markdown

Obsidian stores notes in actual `.md` files. It supports a large portion of common Markdown syntax and adds features tailored for a knowledge base:

- `[[wikiliens]]`;
- transclusions `![[...]]`;
- links to headings and blocks;
- `#tags`;
- YAML frontmatter properties;
- `==highlight==`;
- comments `%%...%%`;
- callouts;
- mathematical formulas;
- Mermaid diagrams;
- embeds of notes, images, PDFs, and other files.

These syntaxes enhance usage in Obsidian but can sometimes reduce portability.

---

# 2. The mental model: source, parser, and renderer

A Markdown file is **plain text**.

```text
fichier .md
   │
   ▼
parseur Markdown
   │
   ├── AST éventuel
   │
   ▼
rendu HTML / PDF / terminal / application
```

Markdown does not impose on its own:

- a font;
- a color;
- margins;
- page width;
- a CSS sheet;
- a theme.

These choices belong to the rendering engine.

## 2.1 Three Levels to Distinguish

1. **Syntax**: what we write in the `.md` file.
2. **Interpretation**: how a parser understands this syntax.
3. **Presentation**: the final HTML/CSS, PDF, or graphical component.

For example:

```markdown
**important**
```

expresses strong emphasis. The rendering may be bold, but semantics are more important than the exact appearance.

## 2.2 Portability Rule

The closer a syntax is to CommonMark, the more portable it is.

A good strategy is to use:

- CommonMark for basic content;
- GFM when targeting software forges;
- Obsidian extensions only when their value in the toolbox is real;
- HTML or shortcodes only when the target publishing engine requires them.

---

# 3. Paragraphs and Line Breaks

## 3.1 Paragraphs

Two blocks of text separated by a blank line form two paragraphs.

```markdown
Premier paragraphe.

Second paragraphe.
```

A single line break in the file is not necessarily a visible line break in CommonMark rendering.

```markdown
Cette phrase est sur une ligne.
Celle-ci est sur la ligne suivante dans le fichier.
```

The engine may render them in the same paragraph.

## 3.2 Forced Line Break

Two CommonMark forms allow a forced line break. To make spaces visible in the course, `␠␠` represents two actual spaces at the end of a line:

```text
Première ligne avec deux espaces à la fin.␠␠
Deuxième ligne.
```

or:

```markdown
Première ligne\
Deuxième ligne.
```

The second form is often more explicit in Git diffs.

## 3.3 Significant Spaces

Trailing spaces are hard to see in an editor. They can therefore create surprises.

For documentation maintained in a team, we may prefer:

- a blank line for a new paragraph;
- `\` when we want a forced line break;
- no unnecessary trailing spaces.

# 4. Titles

## 4.1 ATX Headings

The most portable form is:

```markdown
# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6
```

We always add a space between the `#` and the text.

## 4.2 Setext Headings

CommonMark also accepts:

```markdown
Titre de niveau 1
=================

Titre de niveau 2
-----------------
```

This form only supports levels 1 and 2.

For a technical repository, ATX headings are often easier to maintain and move around.

## 4.3 Hierarchy

We avoid arbitrarily skipping heading levels:

```markdown
# Document

## Chapitre

### Section
```

rather than:

```markdown
# Document

#### Section
```

Heading hierarchy is useful for:

- accessibility;
- tables of contents;
- anchors;
- navigation in Obsidian;
- linting tools.

## 4.4 Heading Anchors

The generation of HTML identifiers for headings depends on the engine. A GitHub section link is therefore not necessarily identical to one produced by Pandoc or a site generator.

In Obsidian, we can directly link to a heading:

```markdown
[[Markdown#Titres]]
```

---

# 5. Emphasis, Strong Emphasis, and Other Styles

## 5.1 Italic

```markdown
*italique*
_italique_
```

## 5.2 Strong Emphasis

```markdown
**important**
__important__
```

## 5.3 Bold and Italic

```markdown
***très important***
```

## 5.4 Strikethrough

Strikethrough text is not part of CommonMark. It is notably supported by GFM:

```markdown
~~ancienne information~~
```

## 5.5 Obsidian Highlighting

Obsidian supports:

```markdown
==information à retenir==
```

This syntax is neither standard CommonMark nor GFM.

## 5.6 Underlining

Markdown has no standard syntax for underlining. Some engines accept HTML:

```html
<ins>texte souligné</ins>
```

Using an HTML element reduces portability and may be filtered by certain platforms.

## 5.7 Do Not Use Styles Instead of Structure

A fake heading like:

```markdown
**INSTALLATION**
```

is not a real heading. For navigation and accessibility, prefer:

```markdown
## Installation
```

---

# 6. Escapes and Special Characters

A backslash can neutralize multiple syntax characters:

```markdown
\*pas en italique\*
\# pas un titre
\[pas un lien\]
```

To write a literal backslash:

```markdown
\\
```

Escapes are particularly useful when documenting Markdown itself.

---

# 7. Lists

## 7.1 Unordered List

```markdown
- premier élément
- deuxième élément
- troisième élément
```

CommonMark also accepts `*` and `+`, but it's best to use a consistent style within a single project.

## 7.2 Ordered List

```markdown
1. préparer le dépôt ;
2. modifier les fichiers ;
3. lancer les tests ;
4. créer le commit.
```

Some authors write all markers with `1.`:

```markdown
1. étape A
1. étape B
1. étape C
```

The engine then calculates the numbering. This practice reduces noise when an item is inserted in the middle of a list.

## 7.3 Nested Lists

```markdown
- Linux
  - Debian
    - stable
    - testing
  - Fedora
- BSD
```

Indentation is significant. For complex items, four spaces generally provide robust readability.

## 7.4 Paragraphs Within a List

```markdown
1. Premier élément.

   Ce paragraphe appartient encore au premier élément.

2. Deuxième élément.
```

## 7.5 Code Block Within a List

````markdown
1. Exécuter :

   ```bash
   git status
   ```

2. Examiner le résultat.
````

## 7.6 Task Lists

Task list items are a GFM extension:

```markdown
- [x] écrire le cours
- [ ] relire les exemples
- [ ] lancer le lint
```

On GitHub, checkboxes can become interactive depending on context. Obsidian also knows how to render and manipulate them.

> [!note]
> GitHub has removed its older concept of "tasklist blocks," but the standard Markdown syntax `- [ ]` remains supported.

---

# 8. Blockquotes

## 8.1 Simple Blockquote

```markdown
> La simplicité est une fonctionnalité.
```

## 8.2 Blockquote Across Multiple Paragraphs

```markdown
> Premier paragraphe.
>
> Deuxième paragraphe.
```

## 8.3 Nested Blockquote

```markdown
> Niveau 1
>> Niveau 2
```

A Markdown blockquote does not replace a bibliographic reference: you should also identify the source when the context requires it.

---

# 9. Inline Code and Code Blocks

## 9.1 Inline Code

```markdown
Utilisez `git status` avant de committer.
```

Inline code should generally not be used as a typographic decoration.

## 9.2 Containing a Backtick

We can use multiple backticks as a delimiter:

```markdown
``Une expression contenant ` un backtick``
```

## 9.3 Fenced Block

````markdown
```python
print("Bonjour")
```
````

The name placed after the backticks is an **info string**. Many engines use it to choose syntax highlighting.

## 9.4 Tildes

CommonMark also allows:

```text
~~~python
print("Bonjour")
~~~
```

However, backticks are more common.

## 9.5 Displaying a Markdown Block Containing Fences

To document a three-backtick block, we can use four backticks around it:

`````markdown
````markdown
```python
print("Bonjour")
```
````
`````

## 9.6 Indented Blocks

CommonMark also accepts four-space indentation:

```text
    print("Bonjour")
```

For technical documentation, fences are generally preferred because they explicitly indicate the language.

---

# 10. Links

## 10.1 Inline link

```markdown
[OpenAI](https://openai.com/)
```

## 10.2 Optional title

```markdown
[CommonMark](https://commonmark.org/ "Site CommonMark")
```

## 10.3 Reference links

They improve readability when a URL is long or reused:

```markdown
La [spécification CommonMark][commonmark] décrit la syntaxe de base.

[commonmark]: https://spec.commonmark.org/
```

## 10.4 Shortened form

```markdown
[CommonMark][]

[CommonMark]: https://spec.commonmark.org/
```

## 10.5 CommonMark autolinks

```markdown
<https://example.org/>
<user@example.org>
```

GFM additionally recognizes certain URLs without angle brackets.

## 10.6 Relative links

In a Git repository:

```markdown
[Guide d'installation](docs/installation.md)
```

Relative links are preferable to absolute URLs pointing to a branch when files live in the same repository.

## 10.7 Accessible link text

Avoid:

```markdown
[Cliquez ici](guide.md)
```

Prefer:

```markdown
[Consulter le guide d'installation](guide.md)
```

The link remains understandable out of context and for screen readers.

---

# 11. Images

## 11.1 Syntax

```markdown
![Description de l'image](images/schema.png)
```

The text in brackets is an **alternative text**, not a caption.

## 11.2 Decorative image

For a truly decorative image:

```markdown
![](images/separateur.png)
```

An empty `alt` typically indicates to assistive technologies that they can ignore the image.

## 11.3 Optional title

```markdown
![Architecture](images/architecture.png "Architecture du service")
```

## 11.4 Clickable image

```markdown
[![Logo du projet](images/logo.png)](https://example.org/)
```

## 11.5 Remote images and privacy

A remote image:

```markdown
![Graphique](https://example.org/graph.png)
```

may allow the remote server to know that a reader has opened the document, depending on the rendering engine and its loading policy.

For private or sensitive notes, we prefer local attachments when possible.

---

# 12. Tables

Tables are a **GFM extension**, not a CommonMark feature.

```markdown
| Nom       | Type    | Obligatoire |
|-----------|---------|:-----------:|
| `id`      | entier  | oui         |
| `comment` | chaîne  | non         |
```

The colons determine alignment:

```markdown
| Gauche | Centre | Droite |
|:-------|:------:|-------:|
| A      | B      | C      |
```

## 12.1 Escaping a pipe in a cell

```markdown
| Expression |
|------------|
| `A \| B`   |
```

Behavior in inline code varies between engines; when portability is essential, a complex table may be better represented otherwise.

## 12.2 Limitations of Markdown tables

Markdown tables are suited for simple data. They handle poorly:

- merged cells;
- multi-level headers;
- long content;
- complex accessible tables.

In such cases, a structured list or a real HTML table may be more appropriate, if the target allows HTML.

---

# 13. Horizontal rules

CommonMark accepts, for example:

```markdown
---
```

or:

```markdown
***
```

Note: Just after a line of text, a series of dashes may be interpreted as a level 2 Setext title.

---

# 14. Raw HTML in Markdown

CommonMark has rules for raw block and inline HTML.

```html
<details>
  <summary>Afficher le détail</summary>

  Contenu.
</details>
```

However, two questions must be asked:

1. **Does the parser accept HTML?**
2. **Does the platform preserve it after sanitization?**

GitHub filters certain dangerous elements or attributes after rendering. Other engines remove all raw HTML.

Therefore, we do not use HTML as a universal portability assumption.

## 14.1 Security

Untrusted Markdown should never be transformed into HTML and injected directly into a page without appropriate sanitization.

Risks may include:

- XSS;
- dangerous URLs;
- embedded content;
- misleading styles;
- tracking remote resources.

---

# 15. GitHub Flavored Markdown in Practice

## 15.1 Strikethrough

```markdown
~~obsolète~~
```

## 15.2 Task lists

```markdown
- [x] terminé
- [ ] à faire
```

## 15.3 Extended autolinks

GitHub recognizes many URLs directly:

```markdown
https://example.org/
```

This behavior should not be assumed on all CommonMark engines.

## 15.4 GitHub mentions

```markdown
@octocat
```

The notification is a **GitHub** feature, not a Markdown feature itself.

## 15.5 Issues and pull requests

```markdown
#123
org/repo#123
```

These references depend on the GitHub context.

## 15.6 Footnotes on GitHub

GitHub.com supports:

```markdown
Une affirmation avec une note[^source].

[^source]: Référence détaillée.
```

Footnotes are not part of the GFM 0.29-gfm specification itself.

## 15.7 GitHub alerts

GitHub supports five types of alerts:

```markdown
> [!NOTE]
> Information utile.

> [!TIP]
> Conseil pratique.

> [!IMPORTANT]
> Information essentielle.

> [!WARNING]
> Risque important.

> [!CAUTION]
> Conséquence potentiellement négative.
```

This syntax resembles Obsidian's callouts, but the exact behavior and available types may differ.

## 15.8 Emoji codes

On GitHub:

```markdown
:+1:
:tada:
```

The rendering of emoji codes is a platform feature.

## 15.9 Diagrams and math on GitHub

GitHub can display several enriched syntaxes, including Mermaid and mathematical expressions. This does not mean that Mermaid or LaTeX belong to GFM.

---

# 16. Obsidian: links and transclusions

## 16.1 Simple wikilink

```markdown
[[Python]]
```

## 16.2 Alias

```markdown
[[Python|cours Python]]
```

The filename remains `Python.md`, but the visible text is "Python course".

## 16.3 Link to a heading

```markdown
[[Python#Les décorateurs]]
```

## 16.4 Link to a heading in the current note

```markdown
[[#Liens et transclusions]]
```

## 16.5 Link to a block

A block can receive an identifier:

```markdown
Ce paragraphe pourra être ciblé. ^definition-markdown
```

Then:

```markdown
[[Markdown#^definition-markdown]]
```

## 16.6 Transclusion of a note

```markdown
![[Python]]
```

## 16.7 Transclusion of a section

```markdown
![[Python#Décorateurs]]
```

## 16.8 Transclusion of a block

```markdown
![[Markdown#^definition-markdown]]
```

## 16.9 Attachment

```markdown
![[architecture.png]]
```

Obsidian can also embed other supported file types, including PDF and audio, depending on context.

## 16.10 Portability of wikilinks

The wikilink:

```markdown
[[Python]]
```

is not CommonMark.

If we publish the document using an engine that does not convert wikilinks, we may prefer:

```markdown
[Python](Python.md)
```

or perform a conversion during the build.

---

# 17. Obsidian: tags

```markdown
#python
#securite/linux
```

Tags are indexed by Obsidian. A `#` is recognized as a tag only in certain contexts and according to Obsidian's rules.

We can also store tags in properties:

```yaml
---
tags:
  - python
  - securite
---
```

For a large vault, properties are often easier to automatically normalize.

---

# 18. Obsidian: properties and YAML frontmatter

A document can begin with a YAML frontmatter:

```yaml
---
titre: Exemple
type: cours
statut: actif
tags:
  - markdown
  - documentation
publication: false
---
```

The three dashes must appear at the beginning of the file to be interpreted as frontmatter by tools following this convention.

## 18.1 Data types

YAML allows:

```yaml
texte: "Bonjour"
nombre: 42
booleen: true
date: 2026-08-29
liste:
  - un
  - deux
```

## 18.2 Quoting ambiguous values

Some strings may be interpreted as dates, numbers, or special values depending on the parser. For identifiers, titles, or values that must remain strings, quotes are prudent:

```yaml
uid: "01M02EX5BRHTE5B8223N38ME6A"
version: "1.0"
```

## 18.3 Frontmatter ≠ CommonMark

The YAML frontmatter is not defined by CommonMark. It is a convention recognized by many tools.

---

# 19. Obsidian: callouts

## 19.1 Basic callout

```markdown
> [!note]
> Ceci est une note.
```

## 19.2 Custom title

```markdown
> [!warning] Attention aux secrets
> Ne versionnez jamais un token d'accès.
```

## 19.3 Collapsible callout

```markdown
> [!example]- Solution
> Contenu replié par défaut.
```

or:

```markdown
> [!example]+ Solution
> Contenu ouvert par défaut.
```

## 19.4 Common types

Obsidian supports families such as:

- `note`;
- `abstract`;
- `info`;
- `todo`;
- `tip`;
- `success`;
- `question`;
- `warning`;
- `failure`;
- `danger`;
- `bug`;
- `example`;
- `quote`.

The style depends on the theme.

---

# 20. Obsidian: comments and highlighting

## 20.1 Obsidian comments

```markdown
%% Ce texte n'est pas rendu en mode lecture. %%
```

For multiple lines:

```markdown
%%
Brouillon interne.
À retirer avant publication.
%%
```

This mechanism is specific to Obsidian.

## 20.2 HTML comments

```html
<!-- commentaire HTML -->
```

The behavior depends on the engine and publishing pipeline.

## 20.3 Highlighting

```markdown
==élément important==
```

Again, this syntax is not portable in pure CommonMark.

---

# 21. Footnotes

Both Obsidian and GitHub support a near-identical footnote syntax:

```markdown
Markdown a été publié en 2004[^md].

[^md]: Voir la documentation historique de Markdown.
```

However, we should not conclude that footnotes belong to CommonMark: they do not.

For a document intended for multiple engines, always test against the actual target.

---

# 22. Mathematics

Mathematics are not part of the Markdown language. Engines such as Obsidian or GitHub add mathematical rendering based on a LaTeX-like syntax.

## 22.1 Inline formula

```markdown
La relation $E = mc^2$ est bien connue.
```

In Obsidian: $E = mc^2$.

## 22.2 Formula block

```markdown
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
```

## 22.3 Greek letters

```text
\alpha  \beta  \gamma  \Gamma
\delta  \Delta  \epsilon
\pi     \Pi    \theta
```

Example:

$$
\alpha + \beta = \gamma
$$

## 22.4 Subscripts and superscripts

```text
x_i
x^2
x_i^2
x_{n+1}
```

$$
x_{n+1} = x_n + 1
$$

## 22.5 Fractions and roots

```text
\frac{a}{b}
\sqrt{x}
\sqrt[n]{x}
```

$$
\frac{4z^3}{16} = \frac{z^3}{4}
$$

## 22.6 Sums, products, and integrals

```text
\sum_{i=1}^{n}
\prod_{i=1}^{n}
\int_0^\infty
```

$$
\int_0^\infty e^{-x}\,dx = 1
$$

## 22.7 Sets and logic

```text
\in
\notin
\subset
\subseteq
\forall
\exists
\land
\lor
```

## 22.8 Matrices

```text
\begin{pmatrix}
1 & 2 \\
3 & 4
\end{pmatrix}
```

$$
\begin{pmatrix}
1 & 2 \\
3 & 4
\end{pmatrix}
$$

## 22.9 Mathematical portability

An exporter can use:

- MathJax;
- KaTeX;
- native LaTeX;
- conversion to MathML;
- no mathematical engine.

Therefore, we test complex macros on the final target.

---

# 23. Mermaid diagrams

Mermaid is not Markdown. It is generally inserted within a specialized fenced code block:

````markdown
```mermaid
flowchart LR
    A[Source Markdown] --> B[Parseur]
    B --> C[Rendu]
```
````

In Obsidian, Mermaid rendering depends on the version embedded in the application. We refer to the course [[Mermaid pour Obsidian]] for details.

> [!note]
> Obsidian 1.13 has strengthened security safeguards around Mermaid rendering. A vault may require permission before executing/rendering diagrams.

---

# 24. Dialects: compatibility matrix

| Feature | CommonMark | GFM spec | GitHub.com | Obsidian |
|---|:---:|:---:|:---:|:---:|
| headings `#` | yes | yes | yes | yes |
| bold / italic | yes | yes | yes | yes |
| links / images | yes | yes | yes | yes |
| fenced code | yes | yes | yes | yes |
| tables | no | yes | yes | yes |
| strikethrough `~~` | no | yes | yes | yes |
| task lists `- [ ]` | no | yes | yes | yes |
| footnotes | no | no | yes | yes |
| GitHub alerts | no | no | yes | partial / different syntax |
| wikilinks | no | no | not native | yes |
| transclusions `![[...]]` | no | no | no | yes |
| `==highlighting==` | no | no | non-standard | yes |
| YAML frontmatter | no | no | tool-dependent | yes |
| mathematics | no | no | yes, platform | yes |
| Mermaid | no | no | yes, platform | yes |

This table deliberately distinguishes **specification** from **platform features**.

---

# 25. Portability: writing for multiple engines

## 25.1 Level 1: nearly universally portable

Use:

- ATX headings;
- paragraphs;
- lists;
- blockquotes;
- Markdown links;
- Markdown images;
- inline code;
- fenced code blocks;
- strong emphasis and emphasis.

## 25.2 Level 2: software forge ecosystem

Optionally add:

- tables;
- task lists;
- strikethrough text.

## 25.3 Level 3: Obsidian

Add if useful:

- properties;
- wikilinks;
- transclusions;
- callouts;
- highlighting;
- block IDs;
- Mermaid;
- mathematics.

## 25.4 Avoid unintentional lock-in

If a note should become a public README someday, it may be wise to use standard Markdown links from the start rather than wikilinks.

Conversely, in an exclusively Obsidian knowledge base, wikilinks provide significant value and it would be a shame to forgo them solely for hypothetical portability.

The key criterion is therefore **publication intent**.

---

# 26. Accessibility

Markdown is not automatically accessible. The final rendering depends on the chosen structure.

## 26.1 Heading hierarchy

We follow a logical hierarchy without arbitrarily skipping levels.

## 26.2 Alternative text

```markdown
![Diagramme montrant le flux client vers API puis base de données](architecture.png)
```

A good `alt` describes the useful information, not every visual detail.

## 26.3 Explicit links

Prefer:

```markdown
[Documentation de l'API](api.md)
```

over:

```markdown
[ici](api.md)
```

## 26.4 Do not encode information solely by color

A red emoji or CSS style should not be the only way to indicate failure.

```markdown
**Échec :** le test d'intégration n'a pas terminé.
```

is more robust.

## 26.5 Simple tables

Markdown tables cannot express all complex header relationships. For complex data, a list structure or an accessible HTML table may be preferable.

---

# 27. Security

## 27.1 Markdown is not inherently safe

The danger arises when content is rendered in a browser or enriched by an application.

We must consider:

- Raw HTML;
- `javascript:` links or unexpected protocols;
- remote embeds;
- iframes;
- tracking images;
- plugin scripts;
- copied-and-pasted content containing dangerous commands.

## 27.2 Sanitization

A web application that accepts user-generated Markdown must:

1. parse the Markdown;
2. produce the HTML;
3. **sanitize the HTML with an appropriate policy**;
4. apply protections such as a CSP when relevant.

Escaping only `<script>` tags is insufficient.

## 27.3 Secrets

A versioned Markdown file is source code from Git's perspective: its history may retain a secret even after the line is deleted.

Never put in a published or versioned note:

- password;
- private key;
- API token;
- session cookie;
- OAuth secret.

## 27.4 Markdown and instructions for AI agents

A README, issue, or external documentation may contain malicious instructions intended for an AI agent. When an agent reads untrusted Markdown, we must consider this content as **data**, not as a superior authority.

---

# 28. Technical Writing Style

## 28.1 One idea per section

A good section answers a specific question.

## 28.2 Descriptive titles

Prefer:

```markdown
## Configurer le cache Redis
```

over:

```markdown
## Divers
```

## 28.3 Copyable examples

Avoid prefixing all commands with `$` when there's no need to distinguish output:

```bash
git status
git diff
```

is easier to copy than:

```text
$ git status
$ git diff
```

## 28.4 Indicate the language of fenced code blocks

Prefer:

````markdown
```python
print("Bonjour")
```
````

over a block without a language identifier.

## 28.5 Avoid unnecessarily long lines

The maximum line length depends on the project. Long URLs, tables, and code excerpts often justify exceptions.

The goal is not to obey an arbitrary number but to produce readable diffs.

---

# 29. Markdown Linting

A linter helps detect:

- inconsistent heading levels;
- trailing spaces;
- code blocks without a language;
- misindented lists;
- duplicate headings;
- naked links;
- divergent style conventions.

## 29.1 markdownlint

The `markdownlint` ecosystem defines rules such as:

- `MD001`: heading level progression;
- `MD013`: line length;
- `MD022`: blank lines around headings;
- `MD025`: multiple H1s;
- `MD040`: language of fenced code blocks;
- `MD047`: final newline.

Not all rules suit every Obsidian vault. For example, a YAML frontmatter or certain tables may require tailored configuration.

## 29.2 Example markdownlint-cli2 configuration

```yaml
---
config:
  default: true
  MD013: false
  MD025: false
  MD041: false
---
```

In a real repository, we would place this configuration in the file expected by the chosen tool.

## 29.3 CI

Generic example:

```bash
npx markdownlint-cli2 '**/*.md'
```

CI can also check:

- broken links;
- frontmatter;
- spelling;
- metadata schema;
- diagram rendering.

---

# 30. Automatic Formatting

Tools like Prettier, mdformat, or certain editors can automatically reformat Markdown.

This can be useful for:

- standardizing lists;
- reindenting;
- reformatting tables;
- normalizing spaces.

But automatic formatting can also:

- produce very large diffs;
- modify Obsidian-specific syntax;
- reformat a table intentionally aligned;
- disrupt blocks mixing Markdown and HTML.

Therefore, we test the formatter on the actual dialect of the repository before applying it globally.

---

# 31. Markdown and Git

Markdown is particularly well-suited for Git because it is text-based.

## 31.1 Readable diffs

```bash
git diff -- '*.md'
```

## 31.2 Atomic commits

A documentation change should ideally have a clear intention:

```text
docs(markdown): complète la partie GFM
```

## 31.3 Renaming with Git

```bash
git mv ancien-nom.md nouveau-nom.md
```

Git does not actually store a "rename" object in the commit; it can detect renames by similarity when displaying the diff.

## 31.4 Conflicts

Markdown conflicts remain text conflicts:

```text
    <<<<<<< HEAD
    Version A
    =======
    Version B
    >>>>>>> branche
```

We must resolve them before committing.

---

# 32. README and project documentation

A good `README.md` quickly answers:

1. What is the project?
2. What is it for?
3. How to install it?
4. How to use it?
5. How to contribute?
6. What is the license?

Example skeleton:

````markdown
# Nom du projet

Résumé en deux phrases.

## Installation

```bash
python -m pip install projet
```

## Usage

```python
import projet
```

## Développement

Instructions de test.

## Licence

SPDX-License-Identifier: MIT
````

We adjust the level of detail to the audience.

---

# 33. Markdown with Pandoc and other converters

Pandoc can convert Markdown to many formats:

```bash
pandoc document.md -o document.html
pandoc document.md -o document.pdf
```

Pandoc has its own dialect and many extensions. Just because a syntax works in Pandoc doesn't mean it works in pure CommonMark.

For a robust pipeline, we explicitly set:

- the input dialect;
- the enabled extensions;
- the output format;
- the filters;
- the templates.

Conceptual example:

```bash
pandoc --from=gfm --to=html README.md -o README.html
```

---

# 34. Markdown in documentation generators

Tools such as:

- MkDocs;
- Material for MkDocs;
- Docusaurus;
- Hugo;
- Jekyll;
- Sphinx with MyST;

can accept Markdown, but each may provide:

- frontmatter;
- admonitions;
- macros;
- directives;
- tabs;
- attributes;
- shortcodes;
- plugins.

We must read the engine's documentation rather than assume an extension belongs to Markdown.

---

# 35. CMS cases like Grav

The historical course mixed several syntaxes specific to Grav, Bootstrap, and plugins with Markdown itself.

Grav can extend its parser with features depending on:

- the theme;
- Markdown Extra;
- plugins;
- shortcodes.

For example, a syntax such as:

```text
[center]Texte[/center]
```

or:

```text
[fa=firefox /]
```

should **never** be described as standard Markdown syntax.

The proper approach is:

1. identify the plugin or theme providing the syntax;
2. check its version;
3. document the dependency;
4. plan a fallback if the content must leave Grav.

The same principle applies to Bootstrap classes added via HTML.

---

# 36. Common mistakes

## 36.1 Believing Markdown = GFM

False: GFM is a Markdown dialect.

## 36.2 Believing tables are standard everywhere

False: they are not in CommonMark.

## 36.3 Using `==text==` on GitHub assuming highlighting

This behavior is not portable. It's specifically an Obsidian extension.

## 36.4 Confusing an Obsidian tag and a title

```markdown
#python
```

and:

```markdown
# Python
```

do not serve the same purpose.

## 36.5 Forgetting the empty line around blocks

Parsers tolerate many things, others less. Empty lines around titles, complex lists, and fences improve robustness.

## 36.6 Including a secret in an example

Even a "temporary" example can end up in the Git history.

## 36.7 Using HTML for everything

If half the document is HTML, the benefit of Markdown diminishes and portability decreases.

## 36.8 Believing a correct preview in the editor guarantees publication rendering

Live Preview, GitHub, static site generator, and PDF may use four different engines.

---

# 37. Recommended strategy for this Obsidian vault

For an Obsidian vault versioned with Git, we can adopt the following rules:

1. **CommonMark/GFM as the foundation** for course content;
2. normalized YAML properties for metadata;
3. wikilinks for durable internal relationships;
4. Markdown links for resources intended to be published outside the vault;
5. Obsidian callouts for important pedagogical notes;
6. Mermaid only when the diagram actually adds information;
7. no HTML for simple visual effects;
8. fences with explicit language;
9. a linter configured to accept the vault's conventions;
10. small, readable documentation commits.

## 37.1 Example of a pedagogical note

````markdown
---
titre: "Exemple"
type: cours
themes:
  - python
---

# Exemple

## Objectif

Comprendre la fonction `map`.

> [!important]
> `map` retourne un itérateur en Python 3.

```python
resultat = map(str.upper, ["a", "b"])
print(list(resultat))
```

Voir aussi [[Python]].
````

---

# 38. Practical exercises

## TP 1 — Minimal CommonMark syntax

Create `tp-commonmark.md` containing:

- an H1;
- two H2;
- bold and italic;
- ordered and unordered lists;
- a quote;
- a link;
- an image;
- a code block.

Verify the rendering in two different engines.

## TP 2 — Identify extensions

For each of the following syntaxes, indicate whether it belongs to CommonMark, GFM, GitHub, or Obsidian:

```text
~~barré~~
[[Python]]
- [ ] tâche
==surligné==
[^1]
> [!WARNING]
```

## TP 3 — Render a portable README

Take an Obsidian note containing wikilinks and transform it into a `README.md` readable on GitHub without plugins.

## TP 4 — Reference links

Rewrite a document containing ten long URLs using reference links.

Compare the Git diff before/after.

## TP 5 — Tables

Create a table comparing five Markdown tools with:

- name;
- dialect;
- tables;
- footnotes;
- Mermaid;
- wikilinks.

Test escaped pipes.

## TP 6 — Obsidian properties

Create a frontmatter with:

- title;
- type;
- status;
- date;
- tags;
- author;
- level.

Validate the YAML with an external parser.

## TP 7 — Callouts and accessibility

Create three callouts then verify that the content remains understandable if colors and icons disappear.

## TP 8 — Mathematics

Write:

- a sum;
- an integral;
- a matrix;
- a formula with fraction;
- an inline formula.

## TP 9 — Mermaid

Create a Mermaid diagram representing:

```text
Markdown → parseur → HTML → navigateur
```

Then verify its behavior on Obsidian and GitHub.

## TP 10 — Lint

Install a Markdown linter in a test repository and deliberately fail the rules:

- skipped title;
- fence without language;
- trailing spaces;
- file without final newline.

Then correct the errors.

## TP 11 — Portability audit

Choose five notes from the vault and categorize each encountered feature as:

- portable;
- GFM;
- Obsidian;
- plugin dependency;
- raw HTML.

Propose an export strategy.

## TP 12 — Documentation pipeline

Build a small pipeline that:

1. checks the frontmatter;
2. lints the `.md` files;
3. checks for broken links;
4. transforms a Markdown file into HTML;
5. fails if any step fails.

---

# 39. Final project — Portable technical documentation

## Objective

Produce a mini-project documentation usable both:

- in Obsidian;
- on GitHub;
- in an HTML export.

## Proposed structure

```text
docs/
├── index.md
├── installation.md
├── architecture.md
├── securite.md
└── images/
    └── architecture.png
README.md
```

## Constraints

The project must contain:

- a correct title hierarchy;
- relative links;
- an image with useful `alt` text;
- a GFM table;
- a task list;
- multiple code blocks with info strings;
- a security section;
- a Mermaid diagram;
- a frontmatter in internal documents;
- an automatic linter;
- no undocumented specific URLs or syntax.

## Success criterion

A reader should be able to open the `.md` source in a plain text editor and understand the structure without relying on the visual rendering.

---

# 40. Markdown checklist

Before publishing a document:

- [ ] the target dialect is known;
- [ ] the title hierarchy is consistent;
- [ ] paragraphs are clearly separated;
- [ ] lists are properly indented;
- [ ] code blocks indicate their language;
- [ ] examples are copy-pasteable;
- [ ] links have descriptive text;
- [ ] relative links are preferred within the repository;
- [ ] important images have alternative text;
- [ ] tables remain simple;
- [ ] Obsidian extensions are intentional;
- [ ] YAML properties are valid;
- [ ] no secrets are present;
- [ ] raw HTML is necessary and permitted;
- [ ] external links are safe;
- [ ] the document passes the agreed linter;
- [ ] the rendering has been tested on the final target.

---

# 41. Summary

The key points to remember are:

1. **Markdown is a family of dialects**, not a single universal grammar.
2. **CommonMark** provides the most portable standardized baseline.
3. **GFM** adds features such as tables, tasks, strikethrough, and extended autolinks.
4. GitHub.com adds additional platform-specific features on top of GFM.
5. **Obsidian** adds wikilinks, embeds, properties, callouts, comments, highlighting, math, and Mermaid.
6. The more specific an extension is, the more you need to document the target and plan for export.
7. Markdown remains particularly well-suited for Git due to its text-based nature.
8. Structure, accessibility, and security remain more important than visual effects.

---

# 42. References

## Specifications

- CommonMark Spec: <https://spec.commonmark.org/>
- GitHub Flavored Markdown Spec: <https://github.github.com/gfm/>

## GitHub

- Writing and formatting: <https://docs.github.com/en/get-started/writing-on-github>

## Obsidian

- Official documentation: <https://help.obsidian.md/>
- Changelog: <https://obsidian.md/changelog/>

## Tools

- Pandoc: <https://pandoc.org/>
- markdownlint: <https://github.com/markdownlint/markdownlint>

## Related courses

- [[Obsidian]]
- [[Mermaid pour Obsidian]]
- [[git]]
- [[HTML]]
