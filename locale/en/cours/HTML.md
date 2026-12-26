---
schema_version: 1
uid: 01M02EX5B1PKNK2197MV00S9MW
titre: HTML
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- developpement-web
- html
resume: Comprehensive course on modern HTML covering structure, semantics, forms, media, accessibility, SEO, performance, security, and native features of the HTML Living Standard.
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-03-07
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B18KFQ629QHS96MJT0
empreinte_source: 40531ee4d3c721bda8a1d99f1eca4cfc
---
# HTML

> [!abstract] Objective
> Learn to produce **valid, semantic, accessible, performant, and maintainable** HTML documents, first by using the native capabilities of the web platform before adding CSS or JavaScript.

HTML stands for **HyperText Markup Language**. It is the markup language that describes the **structure** and **meaning** of a web document.

It is important to distinguish three responsibilities:

- **HTML**: content, structure, and semantics;
- **CSS**: presentation, layout, and visual adaptation;
- **JavaScript**: dynamic behavior and application logic.

HTML is therefore not a programming language: it does not describe a sequence of instructions to execute, but rather a **tree of content** interpreted by the browser.

> [!important] HTML today
> "HTML5" is still commonly referred to, but HTML is no longer developed as a series of fixed versions. The current reference is the **HTML Living Standard**, maintained by the WHATWG and continuously updated.

See also: [[CSS]], [[Javascript]], [[SEO]], [[HTTP]].

---

# Table of Contents

1. Introduction and mental model
2. Structure of an HTML document
3. Syntax, elements, and attributes
4. Text, lists, and editorial content
5. Semantic structure of a page
6. Links and navigation
7. Images and media
8. Tables
9. Forms
10. Metadata and `<head>`
11. Accessibility
12. HTML, CSS, and JavaScript
13. Native interactive elements
14. Integration of external content
15. Performance and loading
16. Security
17. SEO and sharing
18. Validation, quality, and maintenance
19. Web Components and advanced HTML
20. Final project
21. Practical exercises
22. Checklist
23. Conclusion and resources

---

# 1. Introduction and mental model

## 1.1 Origin of HTML

HTML was born in the early 1990s with the World Wide Web, under the initiative of **Tim Berners-Lee** at CERN.

The fundamental idea is simple: a document can:

- contain structured text;
- reference other resources;
- contain **hyperlinks** to other documents;
- be transmitted via the HTTP protocol;
- be interpreted interoperably by different browsers.

The Web therefore relies on several complementary standards:

| Element | Role |
|---|---|
| URL | identify a resource |
| HTTP | transport requests and responses |
| HTML | describe the document |
| CSS | describe its presentation |
| JavaScript | add behavior |

## 1.2 HTML describes meaning

A common mistake is to choose a tag because it "looks like" what you want visually.

Example to avoid:

```html
<div class="gros-texte">Titre</div>
```

Prefer:

```html
<h1>Titre</h1>
```

Why?

Because `<h1>` explicitly indicates that it is the main title. This information benefits:

- screen readers;
- search engines;
- extraction tools;
- CSS;
- automated tests;
- developers who reread the code.

Semantics should be chosen **before** presentation.

## 1.3 HTML forms a DOM tree

The browser parses the HTML document and builds a tree called the **DOM** (*Document Object Model*).

Example:

```html
<body>
  <main>
    <h1>Bonjour</h1>
    <p>Bienvenue.</p>
  </main>
</body>
```

It can be visualized as:

```text
body
└── main
    ├── h1
    │   └── "Bonjour"
    └── p
        └── "Bienvenue."
```

CSS and JavaScript then work on this tree.

## 1.4 Browsers sometimes correct errors

The HTML parser is intentionally tolerant.

For example, a browser may successfully display a poorly structured document. This does not mean the document is correct.

An invalid HTML document can produce:

- a DOM different from what was expected;
- divergent behaviors;
- accessibility issues;
- fragile CSS or JavaScript selectors.

Therefore, it is necessary to **validate the document**, even if it "works in my browser."

## 1.5 Development environment

To get started, it is sufficient to have:

- an editor like [[Visual studio code]];
- a modern browser;
- the browser's developer tools;
- optionally, a small local HTTP server.

A file can be opened directly:

```text
index.html
```

However, a local server becomes preferable when working with:

- JavaScript modules;
- network requests;
- absolute paths;
- security policies;
- Service Workers.

Simple example with Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

---

# 2. HTML Document Structure

## 2.1 Modern Minimal Document

```html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Ma première page</title>
</head>
<body>
  <h1>Bonjour</h1>
  <p>Ma première page HTML.</p>
</body>
</html>
```

## 2.2 `<!doctype html>`

The modern doctype is:

```html
<!doctype html>
```

It does not mean "use HTML5 version."

Its main practical purpose is to request the browser to use the **standards mode**, rather than an older compatibility mode called *quirks mode*.

Place it at the very beginning of the document.

## 2.3 `<html>`

The `<html>` element is the root of the document:

```html
<html lang="fr">
```

The `lang` attribute is important for:

- text-to-speech;
- pronunciation;
- spell checkers;
- translation;
- indexing.

Examples:

```html
<html lang="fr">
<html lang="en">
<html lang="fr-FR">
```

You can also mark a local language change:

```html
<p>Le mot anglais <span lang="en">browser</span> signifie navigateur.</p>
```

## 2.4 `<head>`

The `<head>` contains information about the document that generally does not appear in the displayed content.

Example:

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Documentation du projet</title>
  <meta name="description" content="Documentation technique du projet.">
  <link rel="stylesheet" href="/assets/site.css">
</head>
```

## 2.5 `<body>`

The `<body>` contains the main content intended for the user:

```html
<body>
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</body>
```

## 2.6 UTF-8 Encoding

Use:

```html
<meta charset="utf-8">
```

UTF-8 allows representing characters used in practically all languages.

This declaration must appear early in the document.

## 2.7 Mobile Viewport

The following declaration has become standard in responsive pages:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

It tells the mobile browser to use the actual CSS viewport width instead of emulating a large desktop page.

---

# 3. Syntax, Elements, and Attributes

## 3.1 Elements with Opening and Closing Tags

Example:

```html
<p>Un paragraphe.</p>
```

We distinguish between:

```text
<p>                balise ouvrante
Un paragraphe.     contenu
</p>               balise fermante
```

## 3.2 Void Elements

Some elements do not contain HTML content.

Examples:

```html
<img src="photo.webp" alt="Montagne">
<br>
<hr>
<meta charset="utf-8">
<link rel="stylesheet" href="site.css">
<input type="text">
```

In HTML syntax, writing:

```html
<img ... />
```

is acceptable but the `/` is not required.

## 3.3 Nesting

Elements must be properly nested:

```html
<p>Un texte avec <strong>une partie importante</strong>.</p>
```

Avoid:

```html
<p>Un texte <strong>mal imbriqué.</p></strong>
```

## 3.4 Attributes

Attributes add information to an element:

```html
<a href="/contact" class="bouton" hreflang="fr">Contact</a>
```

Here:

- `href` defines the destination;
- `class` is used for CSS/JS targeting;
- `hreflang` specifies the language of the linked resource.

## 3.5 Boolean Attributes

Some attributes are boolean.

Example:

```html
<input type="email" required>
<button disabled>Envoyer</button>
<details open>
```

Presence of the attribute generally means `true`.

Writing:

```html
disabled="false"
```

does not disable the boolean: the attribute remains present.

## 3.6 Global Attributes

Some attributes can be used on many elements:

- `id`;
- `class`;
- `title`;
- `lang`;
- `dir`;
- `hidden`;
- `inert`;
- `tabindex`;
- `data-*`.

Example:

```html
<article id="article-42" class="article" data-id="42">
  ...
</article>
```

## 3.7 `id` and `class`

`id` uniquely identifies an element in the document:

```html
<section id="contact">
```

`class` groups multiple elements:

```html
<p class="note">...</p>
<p class="note">...</p>
```

Avoid using classes solely to simulate existing semantics.

## 3.8 `data-*` Attributes

To associate application data with an element:

```html
<button data-user-id="42">Ouvrir le profil</button>
```

JavaScript can read them via `dataset`.

They do not replace existing semantic HTML attributes.

## 3.9 HTML Entities

To display certain reserved characters:

```html
&lt;    <!-- < -->
&gt;    <!-- > -->
&amp;   <!-- & -->
&quot;  <!-- " -->
```

Example:

```html
<p>Pour écrire une balise : <code>&lt;main&gt;</code>.</p>
```

## 3.10 Comments

```html
<!-- Commentaire HTML -->
```

Never place secrets in comments: they remain visible in the source code sent to the browser.

---

# 4. Text, Lists, and Editorial Content

## 4.1 Headings

HTML provides six heading levels:

```html
<h1>Titre principal</h1>
<h2>Chapitre</h2>
<h3>Sous-partie</h3>
```

We aim for a logical hierarchy:

```text
h1
├── h2
│   ├── h3
│   └── h3
└── h2
```

We do not choose `h4` because its visual size is more appealing: size belongs to CSS.

For a typical page, having a single `<h1>` describing the main content is a simple and robust best practice.

## 4.2 Paragraphs

```html
<p>
  Un paragraphe représente un bloc de texte cohérent.
</p>
```

Do not use multiple `<br>` elements to simulate vertical margins.

Placement should be handled by CSS.

## 4.3 Importance and Emphasis

```html
<strong>Important</strong>
<em>Emphase</em>
```

`<strong>` represents strong importance.

`<em>` denotes emphasis that can alter the meaning of a sentence.

For simple bold or italic styling, use CSS when semantics do not justify these elements.

## 4.4 Technical Content

```html
<p>Utilisez la commande <code>git status</code>.</p>
```

Preformatted block:

```html
<pre><code>git status
git diff
</code></pre>
```

Other useful elements:

```html
<kbd>Ctrl</kbd> + <kbd>S</kbd>
<samp>Build successful</samp>
<var>x</var>
```

## 4.5 Quotes

Short quote:

```html
<p>Il a répondu <q>oui</q>.</p>
```

Long quote:

```html
<blockquote cite="https://example.org/source">
  <p>Texte cité.</p>
</blockquote>
```

Title of a work:

```html
<cite>Le Petit Prince</cite>
```

## 4.6 Dates and Times

```html
<time datetime="2026-08-29">29 août 2026</time>
```

Or:

```html
<time datetime="2026-08-29T15:00:00+02:00">
  29 août à 15 h
</time>
```

The `datetime` value allows machines to understand the information.

## 4.7 Abbreviations

```html
<abbr title="HyperText Markup Language">HTML</abbr>
```

Do not rely solely on the `title` attribute for essential information: its display is unreliable on mobile and with keyboard navigation.

## 4.8 Lists

Unordered list:

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

Ordered list:

```html
<ol>
  <li>Cloner le dépôt</li>
  <li>Installer les dépendances</li>
  <li>Lancer les tests</li>
</ol>
```

Definition list:

```html
<dl>
  <dt>HTML</dt>
  <dd>Langage de balisage du Web.</dd>

  <dt>CSS</dt>
  <dd>Langage de feuilles de style.</dd>
</dl>
```

## 4.9 Figures and Captions

```html
<figure>
  <img src="architecture.svg" alt="Architecture de l'application">
  <figcaption>Architecture logique du système.</figcaption>
</figure>
```

`<figure>` can contain more than just images: code snippets, diagrams, tables, quotes, etc.

## 4.10 Thematic Separators

```html
<hr>
```

`<hr>` represents a thematic break.

It is not merely "a decorative horizontal line."

---

# 5. Semantic Structure of a Page

## 5.1 Why Semantics?

Prefer:

```html
<header>
<nav>
<main>
<article>
<section>
<aside>
<footer>
```

over an indistinct sequence of:

```html
<div>
```

`<div>` and `<span>` remain useful when no semantic element is appropriate.

## 5.2 Example Structure

```html
<body>
  <header>
    <a href="/">Mon site</a>
    <nav aria-label="Navigation principale">
      <ul>
        <li><a href="/cours">Cours</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>Comprendre HTML</h1>
        <p>
          Publié le
          <time datetime="2026-08-29">29 août 2026</time>
        </p>
      </header>

      <section>
        <h2>Introduction</h2>
        <p>...</p>
      </section>
    </article>
  </main>

  <footer>
    <p>&copy; 2026 Exemple</p>
  </footer>
</body>
```

## 5.3 `<header>`

`<header>` represents introductory content for a page or section.

Multiple `<header>` elements can exist within a document.

## 5.4 `<nav>`

`<nav>` groups important navigation links.

Example:

```html
<nav aria-label="Documentation">
  ...
</nav>
```

Not all link lists need to be placed within `<nav>`.

## 5.5 `<main>`

`<main>` represents the unique primary content of the document.

It helps assistive technologies reach the useful content directly.

## 5.6 `<article>`

`<article>` is suitable for self-contained content that could be distributed or reused independently:

- blog post;
- news article;
- forum message;
- product page;
- comment.

## 5.7 `<section>`

A `<section>` represents a thematic section.

It should generally have a heading:

```html
<section>
  <h2>Installation</h2>
  ...
</section>
```

Avoid mechanically replacing all `<div>` elements with `<section>`.

## 5.8 `<aside>`

`<aside>` contains content secondary to the main context:

```html
<aside>
  <h2>À lire aussi</h2>
  ...
</aside>
```

## 5.9 `<footer>`

`<footer>` represents the footer of a page or section.

It may contain:

- author;
- copyright;
- related links;
- legal notices;
- update date.

## 5.10 Heading Hierarchy

Browsers do not automatically build a reliable document outline from `<section>` elements.

Therefore, an explicit hierarchy must be maintained:

```html
<h1>Guide</h1>

<section>
  <h2>Installation</h2>

  <section>
    <h3>Linux</h3>
  </section>
</section>
```

---

# 6. Links and Navigation

## 6.1 Simple Link

```html
<a href="/contact">Contact</a>
```

## 6.2 Absolute and Relative URLs

Absolute URL:

```html
<a href="https://example.org/docs">Documentation</a>
```

Relative URL:

```html
<a href="../images/logo.svg">Logo</a>
```

Root link:

```html
<a href="/cours/html">Cours HTML</a>
```

The choice depends on the site structure.

## 6.3 Anchors

```html
<nav>
  <a href="#formulaires">Formulaires</a>
</nav>

<section id="formulaires">
  <h2>Formulaires</h2>
</section>
```

The `id` must be unique within the document.

## 6.4 Links to Email and Phone

```html
<a href="mailto:contact@example.org">Envoyer un email</a>
<a href="tel:+33102030405">01 02 03 04 05</a>
```

## 6.5 Download

```html
<a href="/documents/guide.pdf" download>
  Télécharger le guide
</a>
```

The `download` attribute is subject to certain origin and HTTP response constraints.

## 6.6 Opening a New Tab

```html
<a
  href="https://example.org"
  target="_blank"
  rel="noopener"
>
  Site externe
</a>
```

Modern browsers typically treat `_blank` as `noopener`, but explicitly writing it can clarify intent.

`noreferrer` has an additional consequence: it does not send the `Referer` information.

Only add it when this privacy is genuinely desired.

## 6.7 Link Text

Avoid:

```html
<a href="/rapport">Cliquez ici</a>
```

Prefer:

```html
<a href="/rapport">Lire le rapport annuel 2026</a>
```

The link remains understandable out of context.

## 6.8 Keyboard Navigation

A link naturally has the expected keyboard behavior.

Do not reimplement a link with:

```html
<div onclick="...">Contact</div>
```

Prefer the native `<a>` element.

---

# 7. Images and Media

## 7.1 Simple Image

```html
<img
  src="/images/montagne.webp"
  alt="Vue du Mont Blanc depuis Chamonix"
  width="1200"
  height="800"
>
```

## 7.2 The `alt` Attribute

The alternative text depends on the **purpose** of the image, not just what it represents.

Informative image:

```html
<img src="graphique.png" alt="Le trafic augmente de 20 % entre janvier et juin">
```

Decorative image:

```html
<img src="ornement.svg" alt="">
```

The `alt=""` indicates that the image can be ignored by assistive technologies.

Avoid repeating "image of" or "photo of" when the context makes it obvious.

## 7.3 Intrinsic Dimensions

Declaring `width` and `height` helps the browser reserve space before downloading:

```html
<img
  src="photo.webp"
  alt="..."
  width="1600"
  height="900"
>
```

CSS can then make the image responsive:

```css
img {
  max-width: 100%;
  height: auto;
}
```

Therefore, HTML dimensions do not necessarily mean the image will be displayed at that exact size.

## 7.4 Lazy Loading

For an off-screen image:

```html
<img
  src="galerie-12.webp"
  alt="..."
  width="800"
  height="600"
  loading="lazy"
>
```

Do not systematically apply `loading="lazy"` to the main visible image, especially if it contributes to LCP.

For a very important resource:

```html
<img
  src="/hero.avif"
  alt="..."
  width="1600"
  height="900"
  fetchpriority="high"
>
```

Use with caution.

## 7.5 Image Formats

| Format | Typical Usage |
|---|---|
| JPEG | photography |
| PNG | transparency, screenshots, lossless need |
| WebP | compressed photo or illustration |
| AVIF | modern compression, often very efficient |
| SVG | vector graphics, icons, diagrams |
| GIF | simple historical animations; often less efficient than video/WebP/AVIF |

The choice depends on:

- the image type;
- quality;
- size;
- compatibility;
- production pipeline.

## 7.6 Responsive Images with `srcset`

```html
<img
  src="photo-800.webp"
  srcset="
    photo-480.webp 480w,
    photo-800.webp 800w,
    photo-1600.webp 1600w
  "
  sizes="(max-width: 700px) 100vw, 700px"
  alt="Village au bord d'un lac"
  width="1600"
  height="900"
>
```

The browser selects the appropriate resource based on:

- the viewport;
- pixel density;
- intended size;
- its own heuristics.

## 7.7 `<picture>`

`<picture>` allows for:

- art direction;
- multiple formats;
- variants based on media queries.

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="/images/portrait-mobile.avif"
  >
  <source
    type="image/avif"
    srcset="/images/portrait.avif"
  >
  <img
    src="/images/portrait.webp"
    alt="Portrait de l'équipe"
    width="1200"
    height="800"
  >
</picture>
```

The `alt` remains associated with `<img>`.

## 7.8 Audio

```html
<audio controls preload="metadata">
  <source src="/audio/interview.opus" type="audio/ogg; codecs=opus">
  <source src="/audio/interview.mp3" type="audio/mpeg">
  Votre navigateur ne peut pas lire cet audio.
</audio>
```

For important content, provide a transcript as well.

## 7.9 Video

```html
<video
  controls
  width="1280"
  height="720"
  preload="metadata"
  poster="/images/video-poster.webp"
>
  <source src="/video/demo.webm" type="video/webm">
  <source src="/video/demo.mp4" type="video/mp4">

  <track
    kind="captions"
    src="/video/demo-fr.vtt"
    srclang="fr"
    label="Français"
    default
  >
</video>
```

Accessibility may require:

- captions;
- transcript;
- audio description;
- keyboard controls.

## 7.10 `<figure>` and Media

```html
<figure>
  <video controls>...</video>
  <figcaption>Démonstration de l'interface.</figcaption>
</figure>
```

---

# 8. Tables

## 8.1 When to Use a Table?

An HTML table is used to represent **tabular data**.

It should not be used for page layout.

## 8.2 Accessible Table

```html
<table>
  <caption>Résultats du semestre</caption>

  <thead>
    <tr>
      <th scope="col">Étudiant</th>
      <th scope="col">HTML</th>
      <th scope="col">CSS</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Alice</th>
      <td>16</td>
      <td>15</td>
    </tr>
    <tr>
      <th scope="row">Bob</th>
      <td>14</td>
      <td>17</td>
    </tr>
  </tbody>
</table>
```

Useful elements:

- `<caption>`: table name;
- `<thead>`: header group;
- `<tbody>`: body;
- `<tfoot>`: footer;
- `<th>`: header cell;
- `scope="col"` / `scope="row"`: simple relationship between headers and cells.

## 8.3 Avoid `border` Attribute

Avoid:

```html
<table border="1">
```

Presentation belongs to CSS:

```css
table,
th,
td {
  border: 1px solid;
  border-collapse: collapse;
}
```

## 8.4 Cell Merging

```html
<td colspan="2">...</td>
<td rowspan="2">...</td>
```

Complex tables quickly become difficult to make accessible.

When possible, prefer a simpler structure.

## 8.5 Responsive Table

HTML describes the data; the responsive strategy primarily belongs to CSS.

Avoid arbitrarily transforming a table into blocks if it destroys the relationship between cells and their headers.

---

# 9. Forms

## 9.1 Minimal Structure

```html
<form action="/inscription" method="post">
  <label for="email">Adresse email</label>
  <input
    id="email"
    name="email"
    type="email"
    autocomplete="email"
    required
  >

  <button type="submit">S'inscrire</button>
</form>
```

## 9.2 `action` and `method`

```html
<form action="/recherche" method="get">
```

GET naturally suits a search whose URL can be shared:

```text
/recherche?q=html
```

POST suits sending an operation that modifies a state or carries data in the request body.

The exact choice also depends on HTTP design: see [[HTTP]].

## 9.3 `name` is Essential

A control without `name` is generally not included in the standard form submission.

```html
<input id="email" name="email" type="email">
```

Therefore, `id` and `name` serve different purposes.

## 9.4 Labels

Explicit association:

```html
<label for="prenom">Prénom</label>
<input id="prenom" name="prenom">
```

Or implicit association:

```html
<label>
  Prénom
  <input name="prenom">
</label>
```

Avoid replacing the label with a `placeholder`.

A placeholder is an example or secondary indication, not a persistent label.

## 9.5 Types of `<input>`

Examples:

```html
<input type="text">
<input type="email">
<input type="password">
<input type="url">
<input type="tel">
<input type="number">
<input type="date">
<input type="time">
<input type="datetime-local">
<input type="search">
<input type="color">
<input type="file">
<input type="checkbox">
<input type="radio">
<input type="range">
```

Choosing the appropriate type often provides:

- an appropriate interface;
- a suitable mobile keyboard;
- native validation;
- better semantics.

## 9.6 `inputmode`

To request an appropriate keyboard without changing the field's semantics:

```html
<input
  name="code"
  type="text"
  inputmode="numeric"
  autocomplete="one-time-code"
>
```

A postal code or numeric identifier is not necessarily a mathematical number: `type="number"` is therefore not always the right choice.

## 9.7 Autocomplete

Examples:

```html
<input name="given-name" autocomplete="given-name">
<input name="family-name" autocomplete="family-name">
<input name="email" autocomplete="email">
<input name="street-address" autocomplete="street-address">
<input name="new-password" autocomplete="new-password">
```

Precise autocomplete values improve:

- user experience;
- cognitive accessibility;
- typing speed.

## 9.8 Native Constraints

```html
<input
  type="text"
  name="username"
  required
  minlength="3"
  maxlength="30"
  pattern="[A-Za-z0-9_-]+"
>
```

Common attributes:

- `required`;
- `minlength` / `maxlength`;
- `min` / `max`;
- `step`;
- `pattern`.

> [!warning] Client-side validation ≠ security
> HTML validation improves user experience, but a client can directly send any HTTP request. **All data must be validated on the server.**

## 9.9 `disabled` and `readonly`

```html
<input name="code" value="42" readonly>
```

`readonly`:

- remains generally focusable;
- is submitted with the form.

```html
<input name="code" value="42" disabled>
```

`disabled`:

- is not interactive;
- is generally **not submitted**.

This difference is important.

## 9.10 Checkbox

```html
<label>
  <input type="checkbox" name="newsletter" value="yes">
  Recevoir la newsletter
</label>
```

## 9.11 Radio

```html
<fieldset>
  <legend>Format préféré</legend>

  <label>
    <input type="radio" name="format" value="html">
    HTML
  </label>

  <label>
    <input type="radio" name="format" value="pdf">
    PDF
  </label>
</fieldset>
```

Radio buttons in the same group share the same `name`.

## 9.12 `<fieldset>` and `<legend>`

They allow semantically grouping controls:

```html
<fieldset>
  <legend>Adresse de livraison</legend>
  ...
</fieldset>
```

Very useful for:

- radio buttons;
- checkbox groups;
- parts of a long form.

## 9.13 `<select>`

```html
<label for="pays">Pays</label>
<select id="pays" name="pays">
  <option value="">Choisir un pays</option>
  <option value="fr">France</option>
  <option value="be">Belgique</option>
</select>
```

Groups:

```html
<select name="ville">
  <optgroup label="France">
    <option>Lille</option>
    <option>Toulouse</option>
  </optgroup>
</select>
```

## 9.14 `<textarea>`

```html
<label for="message">Message</label>
<textarea
  id="message"
  name="message"
  rows="8"
  maxlength="2000"
></textarea>
```

## 9.15 Buttons

```html
<button type="submit">Envoyer</button>
<button type="reset">Réinitialiser</button>
<button type="button">Ouvrir l'aide</button>
```

In a form, a `<button>` without a `type` defaults to a submit button.

It is often preferable to explicitly write its type.

## 9.16 File Upload

```html
<form method="post" enctype="multipart/form-data">
  <label for="avatar">Avatar</label>
  <input
    id="avatar"
    name="avatar"
    type="file"
    accept="image/png,image/jpeg,image/webp"
  >

  <button type="submit">Envoyer</button>
</form>
```

`accept` helps the user choose the correct file but **does not constitute a security validation**.

The server must check:

- size;
- actual type;
- content;
- name;
- storage;
- access rights.

## 9.17 `datalist`

```html
<label for="navigateur">Navigateur</label>
<input id="navigateur" name="navigateur" list="navigateurs">

<datalist id="navigateurs">
  <option value="Firefox">
  <option value="Chromium">
  <option value="Safari">
</datalist>
```

`datalist` provides suggestions without necessarily requiring one of the values.

## 9.18 `output`, `progress`, and `meter`

Calculation result:

```html
<output name="total">42</output>
```

Progress:

```html
<progress value="60" max="100">60 %</progress>
```

Measurement within a known range:

```html
<meter min="0" max="100" value="73">73 / 100</meter>
```

`progress` and `meter` do not have the same meaning.

## 9.19 Accessible Form Errors

An error message must:

- be understandable;
- identify the field;
- explain how to fix it;
- not rely solely on color.

Conceptual example:

```html
<label for="email">Email</label>
<input
  id="email"
  name="email"
  type="email"
  aria-describedby="email-aide email-erreur"
  aria-invalid="true"
>

<p id="email-aide">Adresse utilisée pour confirmer le compte.</p>
<p id="email-erreur">Saisissez une adresse email valide.</p>
```

ARIA does not replace a correct HTML structure; it is used when it provides information that does not exist natively.

---

# 10. Metadata and `<head>`

## 10.1 Title

```html
<title>Cours HTML — Notes</title>
```

Each page should have a title:

- specific;
- descriptive;
- concise.

## 10.2 Description

```html
<meta
  name="description"
  content="Cours complet de HTML moderne : sémantique, accessibilité, formulaires et performance."
>
```

The description can be used as a signal or excerpt by some search engines, without guarantee of identical display.

## 10.3 Favicon

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
```

Multiple formats can be provided depending on needs.

## 10.4 Stylesheet

```html
<link rel="stylesheet" href="/assets/site.css">
```

## 10.5 Canonical URL

```html
<link rel="canonical" href="https://example.org/cours/html">
```

See [[SEO]] for implications.

## 10.6 Social Metadata

Open Graph is not a normative HTML feature, but it is widely used:

```html
<meta property="og:title" content="Cours HTML">
<meta property="og:type" content="article">
<meta property="og:url" content="https://example.org/cours/html">
<meta property="og:image" content="https://example.org/images/html-course.webp">
```

These metadata are used by platforms that recognize them.

## 10.7 `robots`

```html
<meta name="robots" content="index,follow">
```

Or for example:

```html
<meta name="robots" content="noindex">
```

Controlling indexing is an SEO topic and should not be confused with security or access control.

## 10.8 `base`

```html
<base href="https://example.org/docs/">
```

`<base>` modifies the resolution of all relative URLs in the document.

It is powerful but potentially confusing. Use only if the need is clear.

## 10.9 HTTP Metadata in HTML

Some information can be represented with `http-equiv`, but **actual HTTP headers** are generally preferred when available.

Example:

```html
<meta http-equiv="refresh" content="5; url=/nouvelle-page">
```

For a standard redirect, prefer a server-side HTTP redirect.

---

# 11. Accessibility

## 11.1 Principle: Native HTML first

The first accessibility consideration is to use the correct HTML element.

Prefer:

```html
<button type="button">Supprimer</button>
```

over:

```html
<div role="button" tabindex="0">Supprimer</div>
```

The native button already provides:

- focus;
- keyboard activation;
- semantics;
- states;
- integration with assistive technologies.

## 11.2 Language

```html
<html lang="fr">
```

and:

```html
<blockquote lang="en">
  ...
</blockquote>
```

## 11.3 Headings

The heading hierarchy should reflect the document structure.

Avoid arbitrary jumps.

## 11.4 Landmarks

Semantic elements naturally provide landmarks:

- `<header>`;
- `<nav>`;
- `<main>`;
- `<aside>`;
- `<footer>`.

## 11.5 Skip link

```html
<a class="skip-link" href="#contenu">
  Aller au contenu principal
</a>

...

<main id="contenu">
  ...
</main>
```

This allows keyboard users to bypass repetitive navigation.

## 11.6 Images

Always consciously decide whether an image is:

- informative;
- functional;
- decorative;
- complex.

A complex image, such as a chart, may require a detailed description in the text.

## 11.7 Forms

Associate:

- labels;
- groups;
- instructions;
- errors.

Do not rely solely on placeholders.

## 11.8 Keyboard

All interactive elements must be keyboard accessible.

Do not arbitrarily add:

```html
tabindex="1"
tabindex="2"
```

Positive values create an artificial focus order that is difficult to maintain.

`tabindex="0"` and `tabindex="-1"` have specific uses, but the appropriate native element is often preferable.

## 11.9 `hidden`

```html
<section hidden>
  ...
</section>
```

An element with `hidden` is not rendered as normal content.

Use it only if the content must genuinely be absent from the interface at that moment.

## 11.10 `inert`

```html
<main inert>
  ...
</main>
```

`inert` makes a subtree non-interactive and removes it from the tab order and accessibility tree.

It's useful in certain complex components, but understand the impact before using it.

## 11.11 ARIA

Practical rule:

> **No ARIA is better than bad ARIA.**

ARIA is used to enhance accessibility when native HTML is insufficient.

Reasonable examples:

```html
<nav aria-label="Navigation secondaire">
```

```html
<button aria-expanded="false" aria-controls="menu">
```

Avoid adding redundant roles without reason:

```html
<button role="button">
```

## 11.12 Test effectively

An automated audit is not sufficient.

Test:

1. keyboard navigation;
2. focus order;
3. zoom;
4. contrast;
5. screen reader if context requires it;
6. content without CSS;
7. form errors.

---

# 12. HTML, CSS, and JavaScript

## 12.1 External CSS

```html
<link rel="stylesheet" href="/assets/site.css">
```

This is generally preferable to inline styles.

## 12.2 Classic JavaScript

```html
<script src="/assets/app.js" defer></script>
```

`defer` allows the browser to download the script in parallel and execute it after the document has been parsed, in the order of the deferred scripts.

## 12.3 JavaScript modules

```html
<script type="module" src="/assets/app.js"></script>
```

Modules have, among other things:

- their own scope;
- `import` / `export`;
- a natural deferred loading in the context of a standard page.

See [[Javascript]].

## 12.4 `async`

```html
<script src="/analytics.js" async></script>
```

`async` is suitable for independent scripts that can run as soon as they're ready.

Do not rely on the relative order between multiple `async` scripts.

## 12.5 Inline scripts and security

```html
<script>
  // ...
</script>
```

Inline scripts can complicate a strict Content Security Policy.

For sensitive applications, consider together:

- JavaScript architecture;
- CSP;
- nonces/hashes;
- external dependencies.

## 12.6 Progressive enhancement

HTML should provide a useful base even if JavaScript fails.

Example:

```html
<details>
  <summary>Voir les détails</summary>
  <p>Contenu...</p>
</details>
```

Here, no JavaScript library is required.

---

# 13. Native interactive elements

HTML today provides several interactive mechanisms that avoid recreating basic components in JavaScript.

## 13.1 `<details>` and `<summary>`

```html
<details>
  <summary>Afficher la configuration</summary>
  <pre><code>...</code></pre>
</details>
```

Open by default:

```html
<details open>
```

## 13.2 `<dialog>`

```html
<dialog id="confirmation">
  <h2>Supprimer le fichier ?</h2>
  <form method="dialog">
    <button value="cancel">Annuler</button>
    <button value="confirm">Supprimer</button>
  </form>
</dialog>
```

JavaScript can open a modal dialog:

```js
document.querySelector("#confirmation").showModal();
```

`<dialog>` provides important native behaviors, but proper design is still necessary:

- the title;
- focus;
- actions;
- closing;
- the purpose of the dialog box.

## 13.3 Popover

The `popover` mechanism allows creating certain overlaid content without fully implementing open/close management in JavaScript.

```html
<button popovertarget="aide">
  Aide
</button>

<div id="aide" popover>
  <p>Voici l'aide contextuelle.</p>
</div>
```

The browser handles, among other things:

- display;
- light closing;
- the top layer.

For advanced components, verify accessibility needs and target compatibility.

## 13.4 Declarative Commands

HTML is evolving toward more declarative interactions.

However, it's important to distinguish between:

- what belongs to the Living Standard;
- what is implemented in the targeted browsers;
- what remains experimental.

Always verify real compatibility before using a recent feature in production.

## 13.5 `inert`

`inert` can complement interface management where part of the document should temporarily no longer be interactive.

Do not use it as a simple visual technique: it also affects accessibility.

---

# 14. Integrating External Content

## 14.1 `<iframe>`

Example:

```html
<iframe
  src="https://example.org/widget"
  title="Carte des points de vente"
  width="800"
  height="600"
  loading="lazy"
></iframe>
```

The `title` attribute describes the iframe content for assistive technologies.

## 14.2 No `frameborder`

Old example:

```html
<iframe frameborder="0">
```

`frameborder` is obsolete.

Presentation is managed with CSS.

## 14.3 `sandbox`

To reduce an iframe's capabilities:

```html
<iframe
  src="https://widgets.example.org/"
  sandbox
  title="Aperçu externe"
></iframe>
```

Explicitly allow certain capabilities:

```html
sandbox="allow-scripts allow-forms"
```

Each permission increases the available surface.

Principle:

> Allow the minimum necessary.

## 14.4 `allow`

Certain features can be delegated to an iframe:

```html
<iframe
  src="https://video.example.org/embed/42"
  allow="fullscreen"
  title="Présentation du projet"
></iframe>
```

The list depends on the Permissions Policy and the service used.

## 14.5 `referrerpolicy`

```html
<iframe
  src="https://example.org/embed"
  referrerpolicy="strict-origin-when-cross-origin"
  title="Contenu externe"
></iframe>
```

## 14.6 Third-Party Content

Integrating a third-party widget can affect:

- privacy;
- cookies;
- security;
- performance;
- accessibility;
- legal compliance.

The iframe is therefore not just a layout concern.

---

# 15. Performance and Loading

## 15.1 HTML Influences Performance

Before CSS and JavaScript, the HTML document determines:

- which resources are discovered;
- in what order;
- whether they block rendering;
- how images are sized;
- which scripts run.

## 15.2 Avoid Unnecessary Resources

Do not load:

- multiple libraries for the same need;
- unused fonts;
- images that are too large;
- unnecessary scripts on all pages.

## 15.3 `preload`

For a truly critical resource discovered too late:

```html
<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

Preload should remain selective.

Preloading too many resources can harm performance.

## 15.4 `preconnect`

```html
<link rel="preconnect" href="https://cdn.example.org">
```

Useful only for critical origins actually used early.

## 15.5 `dns-prefetch`

```html
<link rel="dns-prefetch" href="//cdn.example.org">
```

This is a lighter optimization than `preconnect`.

## 15.6 Images

Best practices:

- appropriate format;
- intrinsic dimensions;
- `srcset` / `sizes`;
- lazy loading outside the viewport;
- do not lazy load the main image;
- adequate compression.

## 15.7 Scripts

For a standard application script:

```html
<script src="/app.js" defer></script>
```

For a module:

```html
<script type="module" src="/app.js"></script>
```

Avoid a large blocking script in the `<head>` without necessity.

## 15.8 Critical CSS

The main stylesheet discovered early:

```html
<link rel="stylesheet" href="/site.css">
```

CSS architecture, splitting, and critical strategies should be measured, not applied as universal recipes.

## 15.9 Core Web Vitals

HTML can influence:

- **LCP**: discovery and priority of the main resource;
- **CLS**: reserved dimensions for images/iframes;
- **INP**: amount of JS and interface complexity.

See [[SEO]] for tracking.

---

# 16. Security

## 16.1 HTML Is Not a Security Barrier

HTML attributes enhance the interface but never replace server controls.

Example:

```html
<input type="number" min="1" max="10">
```

An attacker can directly send:

```text
quantity=1000000
```

The server must therefore validate.

## 16.2 XSS and escaping

A fundamental principle:

> Untrusted data should never be injected as HTML without context-appropriate processing.

Dangerous server-side example:

```html
<p>Bonjour {{ contenu_non_echappe }}</p>
```

A template engine should normally escape text content.

Context matters:

- HTML text;
- attribute;
- URL;
- JavaScript;
- CSS.

There is no universal escaping function that works everywhere.

## 16.3 Never store secrets in HTML

Any content sent to the browser can be read by the user.

Never place in HTML:

- private API key;
- password;
- OAuth secret;
- signature key;
- admin token.

Even if the element is:

```html
hidden
```

or:

```css
display: none;
```

the secret is still transmitted.

## 16.4 CSP

A **Content Security Policy** allows limiting the sources of scripts, styles, and other resources.

It is generally better sent via **HTTP header**.

A version via HTML exists for certain use cases:

```html
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'self'; img-src 'self' https: data:"
>
```

But not all directives are equivalent in a meta CSP, and server configuration should remain preferred.

## 16.5 Subresource Integrity

For an immutable external resource:

```html
<script
  src="https://cdn.example.org/library.js"
  integrity="sha384-..."
  crossorigin="anonymous"
></script>
```

`integrity` allows the browser to verify the expected content.

## 16.6 External links

For a `_blank` link, understand:

- `noopener`;
- `noreferrer`;
- referrer policy;
- target site origin.

## 16.7 Iframes

Use:

- `sandbox`;
- `allow`;
- a trusted origin;
- an appropriate referrer policy.

## 16.8 Uploads

`accept` is not a security measure.

The server must inspect the content and store files securely.

## 16.9 CSRF

An HTML form can trigger a cookie-authenticated request.

Sensitive operations must integrate a CSRF protection strategy appropriate to the application architecture.

See [[Sécurité avec Python]] and [[OAuth OpenID]].

---

# 17. SEO and sharing

See the detailed course [[SEO]].

## 17.1 Readable structure

Semantic HTML helps:

- users;
- crawlers;
- extraction tools.

Use real headings and real links.

## 17.2 `<title>`

```html
<title>Installer PostgreSQL sur Ubuntu — Documentation</title>
```

Avoid:

```html
<title>Accueil</title>
```

on all pages.

## 17.3 Description

```html
<meta
  name="description"
  content="Procédure d'installation et de sécurisation de PostgreSQL sur Ubuntu."
>
```

## 17.4 Canonical

```html
<link rel="canonical" href="https://example.org/docs/postgresql">
```

## 17.5 Crawlable links

A normal link:

```html
<a href="/docs/html">HTML</a>
```

is generally preferable to navigation triggered solely by a JavaScript handler.

## 17.6 Alternative text

`alt` serves first for accessibility.

It also contributes to content understanding by automated systems.

Avoid keyword stuffing.

## 17.7 Structured data

Schema.org structured data is often added in JSON-LD:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Comprendre HTML",
  "datePublished": "2026-08-29"
}
</script>
```

The markup must accurately describe the visible content.

## 17.8 Open Graph

Example:

```html
<meta property="og:title" content="Comprendre HTML">
<meta property="og:description" content="Cours complet de HTML moderne">
<meta property="og:image" content="https://example.org/html.webp">
```

This mainly concerns the preview when sharing, not SEO ranking itself.

---

# 18. Validation, quality, and maintenance

## 18.1 HTML validation

The validator helps identify:

- incorrectly nested tags;
- invalid attributes;
- obsolete elements;
- structural errors;
- duplicate `id` values.

Use especially the **Nu Html Checker**:

```text
https://validator.w3.org/nu/
```

## 18.2 The browser is not a validator

" It displays correctly" does not prove the code is valid.

The HTML parser intentionally recovers from many errors.

## 18.3 Inspect the actual DOM

DevTools allow observing the DOM produced by the parser.

This is useful when a misplaced tag causes unexpected reorganization.

## 18.4 Readable HTML

Prefer:

```html
<article>
  <h2>Titre</h2>
  <p>Texte...</p>
</article>
```

over:

```html
<article><h2>Titre</h2><p>Texte...</p></article>
```

for manually maintained code.

## 18.5 Indentation

Choose a convention and stick to it.

Example:

```html
<ul>
  <li>Premier</li>
  <li>Deuxième</li>
</ul>
```

## 18.6 Stable classes

Avoid classes dependent on visual content.

```html
<div class="texte-rouge-gauche">
```

Prefer a name that matches the role:

```html
<div class="alerte">
```

## 18.7 Avoid obsolete elements

Do not use for styling:

```html
<font>
<center>
<big>
<strike>
```

Also avoid historical presentation attributes such as:

```html
<table border="1">
<iframe frameborder="0">
<body bgcolor="...">
```

CSS handles this role.

## 18.8 Test without CSS

Temporarily disabling CSS helps verify if the document maintains readable logic.

A good source order also benefits:

- screen readers;
- keyboard navigation;
- small screens;
- search engine indexing.

## 18.9 Test without JavaScript

The page should maintain a useful base as much as possible.

This often reveals excessive dependency on JavaScript.

## 18.10 Automate

In a significant project, you can integrate:

- HTML validation;
- linting;
- accessibility tests;
- end-to-end tests;
- link checking.

Examples of tools depending on context:

- Nu Html Checker;
- HTMLHint;
- axe-core;
- Lighthouse;
- Playwright.

An automated tool does not replace a human review.

---

# 19. Web Components and Advanced HTML

Web Components combine several platform primitives:

- Custom Elements;
- Shadow DOM;
- templates;
- slots.

Some parts require JavaScript, but HTML contains essential building blocks.

## 19.1 `<template>`

```html
<template id="carte-utilisateur">
  <article class="user-card">
    <h2></h2>
    <p></p>
  </article>
</template>
```

The content of a `<template>` is not rendered as normal content until it's instantiated.

## 19.2 `<slot>`

Within a Shadow DOM:

```html
<slot name="titre"></slot>
<slot></slot>
```

The document can provide:

```html
<mon-composant>
  <h2 slot="titre">Titre</h2>
  <p>Contenu principal</p>
</mon-composant>
```

## 19.3 Custom Elements

A custom element should generally contain a hyphen:

```html
<user-card></user-card>
```

Its behavior is registered via JavaScript.

See [[Javascript]].

## 19.4 Declarative Shadow DOM

Modern HTML also allows, in supported environments, declaring a Shadow Root:

```html
<my-card>
  <template shadowrootmode="open">
    <style>
      :host {
        display: block;
      }
    </style>

    <slot></slot>
  </template>

  <p>Contenu distribué.</p>
</my-card>
```

Before using this feature, verify the required compatibility for your project.

## 19.5 Progressive enhancement

A custom component should ideally provide useful content or behavior before JavaScript activation.

This is particularly important for:

- navigation;
- forms;
- editorial content;
- essential actions.

---

# 20. Final Project

## 20.1 Objective

Create a small documentation or presentation site composed of at least:

```text
site/
├── index.html
├── cours.html
├── contact.html
├── assets/
│   ├── site.css
│   ├── app.js
│   └── images/
└── README.md
```

## 20.2 Constraints

The site must include:

- valid HTML;
- a declared language;
- a unique `<title>` per page;
- a description;
- coherent navigation;
- a `<main>` element;
- a title hierarchy;
- at least one structured article;
- a responsive image;
- an accessible table;
- a form;
- HTML validation;
- a media or secure iframe;
- a native interactive element (`details`, `dialog`, or popover);
- a favicon;
- an external CSS stylesheet;
- an optional but properly loaded JavaScript file;
- a skip link;
- a keyboard-accessible page.

## 20.3 Form

The form must include:

- labels;
- `name` attributes;
- relevant `autocomplete`;
- appropriate types;
- native constraints;
- `fieldset` when necessary;
- explanatory messages for server-side validation.

## 20.4 Images

At least one image must use:

- appropriate `alt` text;
- `width`/`height` attributes;
- WebP or AVIF format;
- `srcset` or `<picture>`.

## 20.5 Security

If the site contains an iframe:

- `title` attribute;
- minimal permissions;
- `sandbox` if compatible with the service.

No secrets should be present in:

- HTML;
- client-side JavaScript;
- `data-*` attributes;
- comments.

## 20.6 Evaluation

Possible grading scale:

| Criterion | Points |
|---|---:|
| HTML structure and validity | 4 |
| Semantics | 4 |
| Accessibility | 4 |
| Forms | 2 |
| Images and media | 2 |
| Performance | 1 |
| Security | 1 |
| Maintainability | 2 |
| **Total** | **20** |

---

# 21. Practical Exercises

## Exercise 1 — First Page

Create:

```text
tp1/
└── index.html
```

Constraints:

- doctype;
- `lang="fr"`;
- UTF-8 charset;
- viewport;
- title;
- `<h1>`;
- three paragraphs;
- a list.

Validate the file.

## Exercise 2 — Semantic CV

Create an HTML CV containing:

- `<header>`;
- `<main>`;
- multiple `<section>`;
- `<address>` for relevant contact information;
- `<time>` for dates;
- lists of skills.

CSS is not prioritized: the goal is structure.

## Exercise 3 — Multi-page Navigation

Create:

```text
index.html
apropos.html
contact.html
```

Add:

- identical navigation;
- link to the active page using `aria-current="page"`;
- correct relative links;
- internal anchors.

Example:

```html
<a href="/cours" aria-current="page">Cours</a>
```

## Exercise 4 — Responsive Images

Create a gallery page with:

- intrinsic dimensions;
- appropriate `alt` text;
- lazy loading for off-screen images;
- `srcset`;
- `<picture>` for an image with art direction.

Observe in the Network tab which resource is selected.

## Exercise 5 — Accessible Table

Create a schedule table with:

- `<caption>`;
- `<thead>`;
- `<tbody>`;
- `scope`;
- no HTML attribute-based styling.

Test the logical reading of the table.

## Exercise 6 — Registration Form

Build a form with:

- first name;
- last name;
- email;
- password;
- date of birth;
- language choice;
- preferences as checkboxes;
- submit button.

Add:

- labels;
- autocomplete;
- native constraints;
- `fieldset` / `legend`.

Then explain which validations still need to be performed on the server side.

## Exercise 7 — Multimedia Article

Create an article containing:

- `<article>`;
- `<header>`;
- author;
- date with `<time>`;
- image `<figure>`;
- video with subtitles;
- "sources" section.

## Exercise 8 — Accessibility

Starting from a deliberately poor page:

```html
<div onclick="...">Envoyer</div>
<img src="important.png">
<input placeholder="Email">
<div class="titre">Inscription</div>
```

Correct it with:

- real buttons;
- alt text;
- labels;
- proper heading hierarchy.

Test fully with the keyboard.

## Exercise 9 — Native Interactive HTML

Create a FAQ with:

```html
<details>
  <summary>Question</summary>
  <p>Réponse.</p>
</details>
```

Then add:

- a `<dialog>`;
- a popover;
- an `inert` zone in a justified scenario.

Compare this code with a full JavaScript reimplementation.

## Exercise 10 — Final Audit

Audit the final project:

1. Nu Html Checker;
2. keyboard navigation;
3. DevTools;
4. Lighthouse or equivalent tool;
5. test without CSS;
6. test without JavaScript;
7. network inspection;
8. secret search;
9. iframe control;
10. metadata verification.

Produce a short report:

```markdown
# Audit

## Erreurs corrigées

## Accessibilité

## Performance

## Sécurité

## Limites restantes
```

---

# 22. Checklist

## Document

- [ ] `<!doctype html>` present
- [ ] `<html lang="...">`
- [ ] UTF-8 charset
- [ ] adapted viewport
- [ ] specific `<title>`
- [ ] relevant description

## Structure

- [ ] a `<main>` for main content
- [ ] consistent heading hierarchy
- [ ] semantic elements used when appropriate
- [ ] no `<div>` used to simulate buttons or links unnecessarily

## Links

- [ ] link text is understandable
- [ ] unique anchors
- [ ] `_blank` used only when relevant
- [ ] `rel` policy understood

## Images

- [ ] `alt` consciously decided
- [ ] `width` and `height`
- [ ] appropriate format
- [ ] responsive images if necessary
- [ ] lazy loading only for non-critical content

## Tables

- [ ] used for data, not layout
- [ ] relevant `<caption>`
- [ ] header cells `<th>`
- [ ] `scope` for simple relationships

## Forms

- [ ] all relevant fields have a `name`
- [ ] labels associated
- [ ] appropriate types
- [ ] autocomplete
- [ ] groups with `<fieldset>` / `<legend>`
- [ ] buttons with `type`
- [ ] understandable errors
- [ ] server-side validation planned

## Accessibility

- [ ] page usable with keyboard
- [ ] visible focus via CSS
- [ ] skip link if necessary
- [ ] no arbitrary positive `tabindex`
- [ ] ARIA used only when necessary
- [ ] accessible multimedia content

## Security

- [ ] no client-side secrets
- [ ] properly escaped unreliable data
- [ ] limited iframe
- [ ] server-validated uploads
- [ ] CSP considered
- [ ] external dependencies justified

## Performance

- [ ] optimized images
- [ ] reserved dimensions
- [ ] non-blocking scripts where possible
- [ ] rare and justified preloads
- [ ] no unnecessary dependencies

## Quality

- [ ] valid HTML
- [ ] consistent indentation
- [ ] obsolete elements removed
- [ ] test without CSS
- [ ] test without JavaScript
- [ ] manual accessibility audit

---

# 23. Conclusion and resources

Modern HTML is much more than a collection of tags.

A quality document must be:

1. **semantic**;
2. **accessible**;
3. **valid**;
4. **performant**;
5. **secure**;
6. **maintainable**.

The most important principle is often:

> **Use the native element that already expresses the desired meaning and behavior.**

Before creating a component with multiple `<div>` elements, JavaScript, and ARIA, check whether HTML already provides:

- `<button>`;
- `<a>`;
- `<details>`;
- `<dialog>`;
- popover;
- `<progress>`;
- `<meter>`;
- form validation;
- `<picture>`;
- semantic elements.

The browser can then provide more correct default behaviors.

## Reference resources

### HTML standard

HTML Living Standard — WHATWG:

```text
https://html.spec.whatwg.org/
```

Developer edition:

```text
https://html.spec.whatwg.org/dev/
```

### Practical reference

MDN Web Docs — HTML:

```text
https://developer.mozilla.org/docs/Web/HTML
```

### Validation

Nu Html Checker:

```text
https://validator.w3.org/nu/
```

### Accessibility

WAI — Web Accessibility Initiative:

```text
https://www.w3.org/WAI/
```

ARIA Authoring Practices Guide:

```text
https://www.w3.org/WAI/ARIA/apg/
```

## Next steps

After this course:

1. deepen [[CSS]];
2. study [[Javascript]];
3. work on [[SEO]];
4. understand [[HTTP]];
5. practice accessibility on real interfaces;
6. automate validation and testing in projects.

The best way to progress is to produce simple documents, validate them, and regularly examine their DOM, accessibility, network, and keyboard behavior.
