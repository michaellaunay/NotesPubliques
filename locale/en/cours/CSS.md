---
schema_version: 1
uid: 01M02EX5AWWH07EJRC6SP9W17N
titre: CSS
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- developpement-web
- css
resume: 'Comprehensive modern CSS course: cascade, selectors, responsive design, Flexbox, Grid, container queries, nesting, scope, modern colors, animations, accessibility, performance, and CSS architecture.'
niveau: debutant
prerequis:
- '[[HTML]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-10
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AW7312ZYMNHY8DBZ1W
empreinte_source: fe19f1e77ba957368e7194e5b93a4940
---
# CSS

> [!abstract] Objective
> Write modern, maintainable CSS: cascade and selectors, responsive design, Flexbox and Grid, container queries, nesting and scope, modern colors, view transitions and animations, accessibility, performance, and CSS architecture.

See also: [[HTML]], [[Javascript]], [[SEO]], [[Ressources pour le web]], [[Visual studio code]].

# Course Outline

1. Introduction to CSS and the state of the platform in 2026
2. Adding CSS to an HTML page
3. CSS syntax, values, and functions
4. Cascade, inheritance, specificity, and layers
5. Modern selectors
6. Box model, flow, and `display`
7. Dimensions, units, and intrinsic sizing
8. Typography
9. Modern colors and themes
10. Backgrounds, borders, shadows, masks, and filters
11. Logical properties and internationalization
12. Flexbox
13. Grid and Subgrid
14. Positioning, z-index, and stacking contexts
15. CSS Anchor Positioning
16. Responsive design and media queries
17. Container queries
18. Native CSS nesting
19. `@scope` and component isolation
20. Custom properties, design tokens, and `@property`
21. Forms and UI components
22. Transitions, transforms, and animations
23. Scroll-driven animations
24. View Transitions
25. Accessibility and user preferences
26. CSS architecture and maintainability
27. Sass, PostCSS, frameworks, and native CSS
28. Performance and rendering pipeline
29. Compatibility, Baseline, and progressive enhancement
30. CSS security
31. Development tools, linting, and testing
32. Hands-on exercises
33. Final project
34. Checklist and cheat sheet
35. References

# 1. Introduction to CSS and the State of the Platform in 2026

## 1.1 What is CSS?

CSS stands for **Cascading Style Sheets**. It is the Web's styling language. It describes the presentation of a structured document, most often HTML: colors, typography, spacing, layout, responsive adaptations, animations, and certain visual behaviors.

CSS does not replace HTML:

- **HTML** describes content and its semantics;
- **CSS** describes its presentation;
- **JavaScript** adds, when necessary, logic and programmatic interactions.

This separation is fundamental for maintainability, accessibility, and reusability.

## 1.2 From CSS 1 to Modern CSS

Key milestones:

- **CSS Level 1**: first W3C recommendation in 1996;
- **CSS Level 2**: 1998;
- **CSS 2.1**: long-term consolidation used as a foundation;
- Starting from what was called **CSS3**, the language is split into modules that evolve independently.

It is misleading to search for a monolithic "CSS4" version. In 2026, CSS is a collection of modules: Selectors, Color, Grid, Flexbox, Containment, Cascade, Values & Units, View Transitions, and more.

The **CSS Snapshot 2026** from the W3C gathers the state of specifications considered to constitute CSS at that date. A snapshot describes the maturity of specifications; it does not guarantee their availability across all browsers used in a project.

## 1.3 Specification, Implementation, and Baseline

Three questions must be distinguished:

1. Does the feature exist in a specification?
2. Is it implemented in browser engines?
3. Is it sufficiently available for our target audience?

The **Web Platform Baseline** project helps answer the third question. A feature can be:

- **Widely available**: widely available for long enough;
- **Newly available**: available in recent versions of major engines;
- Outside Baseline: support still incomplete or too recent.

Baseline does not replace testing on browsers actually supported by the project.

## 1.4 Modern CSS: What Has Changed

Modern CSS in 2026 allows solving natively many problems that previously required JavaScript, Sass, or frameworks:

- Flexbox and Grid;
- Subgrid;
- variables with custom properties;
- cascade layers with `@layer`;
- native nesting;
- container queries;
- `:has()`;
- `@scope`;
- OKLCH colors and `color-mix()`;
- `light-dark()`;
- logical properties;
- `@property`;
- View Transitions;
- anchor positioning;
- scroll-linked animations.

The goal is not to use all the new features, but to understand **which tool best solves the problem**.

# 2. Adding CSS to an HTML Page

## 2.1 External Style Sheet

This is the standard solution for an application or website:

```html
<link rel="stylesheet" href="/assets/app.css">
```

Advantages:

- caching;
- separation of concerns;
- reusability;
- easier maintenance;
- simpler CSP policy (for _Content Security Policy_, or **Content Security Policy**) compared to mass inline styles.

The `type="text/css"` attribute is unnecessary in modern HTML.

## 2.2 `<style>` Element

An embedded sheet can be useful for a standalone document or limited critical CSS:

```html
<style>
  body {
    font-family: system-ui, sans-serif;
  }
</style>
```

## 2.3 `style` Attribute

```html
<p style="color: rebeccapurple">Bonjour</p>
```

It is valid, but systematic use complicates:

- reusability;
- the cascade;
- themes;
- CSP policies;
- maintenance.

It is generally reserved for truly dynamic values or very localized cases.

## 2.4 `@import`

`@import` rules must be placed **at the very beginning** of the CSS style sheet, before any other rule (except `@charset` and layer declarations with `@layer`).

If an `@import` is placed after a regular style rule (such as a selector), it is ignored by the browser.

```css
@import url("./tokens.css") layer(tokens);
```

`@import` is valid CSS and supports cascade layers, media queries and `supports()`. For critical resources, a `<link rel="stylesheet">` element is often easier to optimize and monitor.

# 3. CSS syntax, values and functions

## 3.1 Style rules

```css
.card {
  padding: 1rem;
  border-radius: 0.75rem;
}
```

- `.card` is the selector;
- `padding` and `border-radius` are properties;
- `1rem` and `0.75rem` are values.

## 3.2 Comments

```css
/* Commentaire CSS */
```

CSS does not have a standard `//` comment.

## 3.3 At-Rules

Rules starting with `@` control a part of the language's behavior:

```css
/* Applique des styles selon les caractéristiques de l'écran ou de l'appareil */
@media (width >= 60rem) { }

/* Vérifie si le navigateur prend en charge une propriété ou une valeur spécifique */
@supports (display: grid) { }

/* Organise le code en couches de cascade (layers) pour structurer la spécificité */
@layer components { }

/* Applique des styles selon la taille d'un conteneur parent (Container Queries) */
@container card (width > 30rem) { }

/* Restreint la portée des sélecteurs à un sous-arbre DOM spécifique (Scoping) */
@scope (.article) { }

/* Enregistre une variable CSS typée avec une valeur initiale et une syntaxe stricte */
@property --angle { }

/* Définit les étapes successives d'une animation personnalisée */
@keyframes pulse { }
```

## 3.4 Useful Functions

```css
width: min(100%, 70rem);
font-size: clamp(1rem, 2vw + 0.5rem, 2rem);
margin-inline: max(1rem, env(safe-area-inset-left));
background: color-mix(in oklch, var(--brand) 80%, white);
```

Common functions:

- `calc()` Allows performing mathematical calculations to determine a CSS value, with the ability to **mix different units** (something CSS natively couldn't do otherwise);
- `min()` Selects and applies **the smallest value** from a list of comma-separated expressions;
- `max()` selects **the largest value** in a list of expressions, whereas `min()` selects the smallest.
- `clamp()` Combines the behaviors of `min()` and `max()`. It takes three parameters: a **minimum value**, an **ideal (preferred) value**, and a **maximum value**. The value adapts smoothly but remains strictly bounded between these two limits;
- `var()` Allows retrieving the value of a **custom property (CSS variable)** previously defined. It accepts an optional second parameter serving as a fallback value if the variable doesn't exist;
- Color functions They allow defining colors according to different mathematical or perceptual models:	
	- **Classic models:** `rgb()` (or `rgba()`), `hsl()` (hue, saturation, lightness).	    
	- **Modern models (recommended):** `oklch()` and `oklab()` (designed to offer perfect visual consistency across all screens and better rendering for gradients).	    
	- **Manipulation:** `color-mix()` (to mix two colors according to a given percentage).
- Gradient functions They generate background images composed of a smooth transition between multiple colors:
	- **`linear-gradient()`** : Linear gradient (along a straight line or angle).	    
	- **`radial-gradient()`** : Circular or elliptical gradient starting from a central point.	    
	- **`conic-gradient()`** : Conic gradient rotating around a central point (chromatic wheel or pie chart effect);
	- _(There are also their variants like `repeating-linear-gradient()`, etc.)_;
- `url()` Allows pointing to an external resource (image, font, SVG file, etc.) by specifying its relative or absolute path.

# 4. Cascade, inheritance, specificity, and layers

The cascade is the heart of CSS. Much of the "CSS bugs" stem from an incomplete mental model of the cascade.

## 4.1 Conceptual steps

When a browser must choose a value, it considers, among other things:

1. the relevance of the rule for the media/context;
2. the origin and importance;
3. cascade layers;
4. specificity;
5. proximity of scope when a scope is involved;
6. the order of appearance to resolve remaining ties.

Therefore, CSS should not be reduced to "the last rule wins."

## 4.2 Inheritance

Some properties are naturally inherited:

```css
body {
  color: #222;
  font-family: system-ui, sans-serif;
}
```

Descendants typically inherit `color` and `font-family`.

Other properties, such as `margin` or `border`, are not normally inherited.

Global keywords:

```css
/* 1. Inherit : force l'élément à hériter de la valeur de son parent direct */
color: inherit;

/* 2. Initial : réinitialise la propriété à sa valeur par défaut initiale définie par les spécifications (pour color, c'est généralement le noir ou la couleur par défaut du navigateur/agent utilisateur) */
color: initial;

/* 3. Unset : se comporte comme "inherit" si la propriété est naturellement héritable (ce qui est le cas pour color), ou comme "initial" si elle ne l'est pas */
color: unset;

/* 4. Revert : annule la cascade et revient à la valeur précédente de la couche de cascade (cascade layer), du style utilisateur ou du style par défaut du navigateur (agent utilisateur) */
color: revert;

/* 5. Revert-layer : annule les styles uniquement jusqu'à la couche de cascade (layer) précédente, sans toucher aux règles hors-couche ou utilisateur */
color: revert-layer;
```

`revert-layer` is particularly useful when an architecture uses `@layer`.
Here is an explanation of each, illustrated with the example of the `color` property:

### 4.2.1. `inherit` (Forced inheritance)

Forces the property to adopt the value of its **parent element**, even if it's a property that doesn't naturally inherit by default.

- **Example:** If applied to a link (`<a>`) that normally has its own default color from the browser, `color: inherit;` will force it to take exactly the same color as the text of its parent container.
    

### 4.2.2. `initial` (Standard initial value)

Resets the property to its **default value defined by the official CSS specifications** (not by the browser's default style sheets).

- **Example:** For `color`, the official W3C initial value is black (`black`) or a standard neutral color, regardless of what the parent or browser might have imposed.
    

### 4.2.3. `unset` (The Hybrid Behavior)

Acts either as `inherit` or as `initial`, depending on the nature of the property:

- If the property is **naturally inherited** (such as `color`, `font-family`, `visibility`), `unset` behaves as **`inherit`**.
    
- If the property **is not naturally inherited** (such as `background-color`, `margin`, `padding`), `unset` behaves as **`initial`**.
    

### 4.2.4. `revert` (Revert to Original Style)

Undoes the author's style cascade to revert to the previous level:

- If a custom style has been applied, it is ignored to return to the **browser's default stylesheet** (User Agent stylesheet).
    
- If applied at the browser stylesheet level, it reverts to the initial default style.
    

### 4.2.5. `revert-layer` (Cascade Layer Reversion)

Specific to the CSS layer management system (`@layer`). This keyword moves the property value back by switching it **to the immediately preceding cascade layer**.

- If the rule is inside a layer (`@layer`), `revert-layer` ignores the rules of that specific layer and applies the value from the enclosing layer (or the global style outside layers). If no other layer exists, it behaves like `revert`.
## 4.3 Specificity

You can roughly think of specificity in terms of three columns:

```text
ID | classes/attributs/pseudo-classes | éléments/pseudo-éléments
```

Examples:

```css
p {}                    /* 0-0-1 */
.note {}                /* 0-1-0 */
article .note {}        /* 0-1-1 */
#app .note {}           /* 1-1-0 */
```

Avoid "winning" by always stacking more selectors.

## 4.4 `:where()`, `:is()`, `:not()`, and `:has()`

`:where()` is very useful in CSS architecture because its specificity is always zero:

```css
:where(header nav, aside, footer) a {
  color: inherit;
}
```

This CSS code targets specific links to apply their parent element's color, while ensuring **zero specificity**, which greatly simplifies future style overrides.

Here's a breakdown of how it works:

- **`header nav, aside, footer`**: This is the list of targeted contexts. The selector targets links located:
    - Inside a `<nav>` element that is a direct child of a `<header>` (`header nav`);
    - Directly inside an `<aside>` element;
    - Directly inside a `<footer>` element.
- **`:where(...)`**: Wraps these selectors to give them **a specificity of `0-0-0`**. Regardless of the complexity of the paths written inside, the weight of this rule is zero.
- **`a`**: Targets all links (`<a>`) inside these different containers.
- **`color: inherit;`**: Removes the default blue color of links to force them to inherit the text color of their direct parent (for example, if the footer text is dark gray, the footer links become dark gray).

Thanks to `:where()`, you can easily rewrite or modify the color of these links further down in your stylesheet with a simple selector (like `footer a { color: white; }`), without having to deal with CSS specificity or weight issues.

`:is()`, `:not()`, and `:has()` take into account the specificity of their most specific arguments.
Unlike `:where()` that we just saw (which always has zero specificity), the pseudo-classes `:is()`, `:not()`, and `:has()` **adopt the specificity of their heaviest argument**.
### How Does It Work?

The weight of these selectors is not fixed: it is dynamically calculated based on the most specific selector **inside** their parentheses.

```css
/* Exemple 1 : la spécificité dépend de l'argument le plus lourd */
:is(header, .sidebar, #main) a {
  color: red;
}
```

- **Calculation:** Inside, there is an ID (`#main`), which has a strong weight (`1-0-0`), compared to a class (`.sidebar`, `0-1-0`) and a tag (`header`, `0-0-1`).
- **Result:** The entire rule `:is(...) a` adopts the specificity of the heaviest argument, which is **the ID's specificity** (`1-0-1` with the `a`).

### Special Case of `:not()`

The rule applies exactly the same way for `:not()`:

```css
/* Cible les paragraphes qui ne sont pas des classes .intro */
p:not(.intro) {
  margin-bottom: 1rem;
}
```

- The specificity of `:not(.intro)` is determined by its argument (`.intro`), which is a class (`0-1-0`). Combined with the `p`, the total specificity is `0-1-1`.
- _Note:_ `:not()` can also contain a list of selectors (e.g., `:not(.a, .b, #c)`), and its specificity will also be that of the strongest term (`#c`).
### Special case of `:has()` (the parent selector)

For `:has()`, specificity works in tandem with the evaluated content:

```css
/* Cible un article qui contient un titre h2 ou une classe .highlight */
article:has(h2, .highlight) {
  border: 1px solid gray;
}
```

- The specificity of the `:has(...)` part takes that of its strongest argument (here `.highlight`, which is `0-1-0`), which adds to the parent selector (`article`, `0-0-1`), resulting in a total specificity of `0-1-1`.
## 4.5 `!important`

`!important` is not an architectural strategy.

It may be legitimate for:

- user accessibility stylesheets;
- certain utilities that are intentionally prioritized;
- a very explicit override within a well-managed architecture.

However, using it to resolve every conflict quickly leads to escalation.

## 4.6 Cascade layers with `@layer`

**Cascade layers** (or _cascade layers_, introduced via the `@layer` rule) allow you to explicitly control the priority order of your CSS rules, independently of selector specificity (IDs, classes, tags).

They solve one of CSS's oldest problems: the specificity arms race (where you had to add `!important` or increasingly complex selectors to override code).

### 4.6.1 Basic principle

By default, CSS applies styles based on specificity and order of appearance. With `@layer`, you create **priority compartments**.

The fundamental principle is simple: **code within a layer declared later always takes precedence over a layer declared earlier**, regardless of selector specificity.

```css
/* Déclaration de l'ordre global des couches au tout début du fichier */
@layer reset, base, components, utilities;

/* Même si #id a une forte spécificité, il est dans la couche 'reset' (priorité faible) */
@layer reset {
  #mon-element {
    color: red;
  }
}

/* Cette règle l'emporte car la couche 'components' arrive après 'reset' */
@layer components {
  p {
    color: blue;
  }
}
```

- **Result:** The paragraph will be blue. The `components` layer, being declared after `reset`, takes precedence, even though the selector `#mon-element` (an ID) is theoretically more specific than a simple `p`.

### 4.6.2 The golden rule of layer order

The priority order of layers is determined **strictly by the order of their first declaration**, whether via an `@layer name1, name2;` statement or during their initial writing.

Once this order is established, **non-layered code (standard CSS) always beats layered code**, as it is considered to be in an implicit final layer of higher priority.

```css
@layer components {
  .btn { background: red; }
}

/* Ce style est HORS-COUCHE */
.btn {
  background: green; /* L'emporte toujours sur les couches */
}
```

### 4.6.3 Practical cases and benefits

- **Integrating third-party libraries:** You can wrap an external CSS framework (such as Bootstrap or Tailwind) in a base layer to ensure your own custom styles (non-layered or in a later layer) can easily override it without resorting to selector tricks.
```css
    @import "bootstrap.css" layer(framework);
    
    /* Vos styles surchargeront Bootstrap sans effort de spécificité */
    .btn-primary {
      background: purple;
    }
```

- **Anonymous layers:** It is possible to create unnamed layers (`@layer { ... }`). They are grouped together and placed after all named layers.

### 4.6.4 Inverted specificity: internal order

Within the same layer, the standard cascade applies again normally (selector specificity and order of appearance reemerge). Layers only manage conflicts **between** isolated code blocks.

```css
@layer reset, tokens, base, components, utilities;

@layer base {
  a {
    color: var(--link-color);
  }
}

@layer utilities {
  .text-center {
    text-align: center;
  }
}
```

For **normal** declarations, layers declared later have higher priority than previous layers. Normal non-layered styles have higher priority than normal styles placed within a layer.

The order is reversed for `!important` declarations, to allow foundational layers to protect certain important rules.

Layers allow you to organize the cascade without creating a specificity war.

# 5. Modern selectors

## 5.1 Simple selectors

```css
article {}        /* type */
.card {}          /* classe */
#main {}          /* ID */
* {}              /* universel */
[data-state] {}   /* attribut */
```

For application-oriented styling, classes are generally more reusable than IDs.

## 5.2 Attribute Selectors

```css
input[type="email"] {}
a[href^="https://"] {}
a[href$=".pdf"] {}
[data-state~="active"] {}
```

## 5.3 Combinators

```css
article p {}       /* descendant */
article > p {}     /* enfant direct */
h2 + p {}          /* frère adjacent */
h2 ~ p {}          /* frères suivants */
```

## 5.4 Interaction Pseudo-classes

```css
a:hover {}
a:focus-visible {}
button:active {}
input:disabled {}
input:checked {}
input:user-invalid {}
```

Prefer `:focus-visible` for a keyboard-friendly visual focus, without removing the focus with `outline: none` without an alternative.

## 5.5 Structural Selectors

```css
li:first-child {}
li:last-child {}
li:nth-child(2n) {}
li:nth-child(3n + 1) {}
```

With the `of` syntax:

```css
tr:nth-child(even of :not([hidden])) {
  background: var(--stripe);
}
```

## 5.6 `:is()` and `:where()`

```css
:is(h1, h2, h3) {
  text-wrap: balance;
}

:where(.prose) :where(p, ul, ol) {
  max-inline-size: 70ch;
}
```

## 5.7 `:has()` : Select elements based on descendants or adjacent elements

```css
.card:has(img) {
  grid-template-rows: auto 1fr;
}

label:has(input:checked) {
  font-weight: 700;
}
```

`:has()` is sometimes nicknamed the "parent selector," but it is more general: it tests a relational condition.

## 5.8 Pseudo-elements

```css
.badge::before {
  content: "★";
}

::selection {
  background: var(--selection-bg);
}
```

The important content should not rely solely on `content:` when it hinders accessibility or semantics.

# 6. Box model, flow, and `display`

## 6.1 Box model

A CSS box consists of:

1. content box;
2. padding;
3. border;
4. margin.

A very common reset:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

With `border-box`, the declared dimensions include padding and border.

## 6.2 Normal Flow

Normal flow remains the foundation. Before using `position: absolute`, consider whether Flexbox or Grid better describes the relationship between elements.

## 6.3 `display`

Common values:

```css
display: block;
display: inline;
display: inline-block;
display: flex;
display: grid;
display: flow-root;
display: none;
```

`flow-root` creates a new block formatting context and can be useful for containing floats or isolating certain layout behaviors.

## 6.4 Overflow

```css
.panel {
  overflow: auto;
}
```

Be careful with the `overflow-x` / `overflow-y` pairs, unintentionally created scroll containers, and their effects on `position: sticky`.

## 6.5 Aspect Ratio

```css
.video {
  aspect-ratio: 16 / 9;
  inline-size: 100%;
}
```

# 7. Dimensions, units, and intrinsic sizing

## 7.1 Absolute and relative units

Common units:

- `px`: CSS pixel, not necessarily a physical pixel;
- `em`: relative to the font size of the context;
- `rem`: relative to the root font size;
- `%`: depends on the property and the containing block;
- `ch`: approximate metric related to the character `0`;
- `lh` / `rlh`: line height;
- `vw` / `vh`: viewport width/height;
- `svh`, `lvh`, `dvh`: useful variants on mobile;
- `cqw`, `cqh`, `cqi`, `cqb`: units relative to a query container.

## 7.2 Intrinsic sizes

```css
width: min-content;
width: max-content;
width: fit-content;
```

Grid particularly leverages intrinsic sizes.

## 7.3 `min()`, `max()` and `clamp()`

```css
.wrapper {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

h1 {
  font-size: clamp(2rem, 5vw, 5rem);
}
```

Modern responsive design can often be fluid even before adding a media query.

# 8. Typography

## 8.1 System font stack

```css
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  line-height: 1.5;
}
```

## 8.2 Web fonts

```css
@font-face {
  font-family: "InterLocal";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
  font-weight: 100 900;
}
```

Prefer WOFF2, limit variants, and measure the impact on LCP/CLS.

## 8.3 Line Length

```css
.prose {
  max-inline-size: 70ch;
}
```

Readability does not depend solely on font size: column width, line height, contrast, and spacing also play a role.

## 8.4 `text-wrap`

```css
h1,
h2 {
  text-wrap: balance;
}

.article p {
  text-wrap: pretty;
}
```

`balance` is suited for short titles. `pretty` can enhance paragraphs, but with a higher computational cost: measure before applying it universally.

## 8.5 Hyphenation and Overflow

```css
.prose {
  overflow-wrap: anywhere;
  hyphens: auto;
}
```

The hyphenation depends notably on the language declared in HTML:

```html
<html lang="fr">
```

# 9. Modern Colors and Themes

## 9.1 Modern Syntaxes

```css
color: rgb(20 30 40 / 0.8);
color: hsl(210 50% 30%);
color: oklch(65% 0.18 250);
```

`oklch()` is particularly useful for building palettes where brightness variations are closer to human perception.

## 9.2 `currentColor`

```css
.icon {
  color: var(--accent);
  border: 1px solid currentColor;
  fill: currentColor;
}
```

## 9.3 `color-mix()`

```css
.button {
  --bg: oklch(62% 0.2 250);
  background: var(--bg);
}

.button:hover {
  background: color-mix(in oklch, var(--bg) 85%, black);
}
```

## 9.4 Relative Colors

```css
.card {
  --base: oklch(68% 0.16 250);
  --lighter: oklch(from var(--base) calc(l + 0.12) c h);
}
```

## 9.5 Light/dark theme with `light-dark()`

```css
:root {
  color-scheme: light dark;
  --surface: light-dark(white, #151515);
  --text: light-dark(#171717, #f5f5f5);
}

body {
  background: var(--surface);
  color: var(--text);
}
```

This reduces some simple `prefers-color-scheme` media queries.

## 9.6 `contrast-color()`

Baseline function newly available in 2026:

```css
.badge {
  --bg: oklch(60% 0.2 250);
  background: var(--bg);
  color: contrast-color(var(--bg));
}
```

In 2026, it is still necessary to test the actual contrast of the style guide: accessibility is not reduced to an automatic function.

# 10. Backgrounds, borders, shadows, masks, and filters
## 10.1 Multiple Backgrounds

```css
.hero {
  background:
    linear-gradient(rgb(0 0 0 / 0.45), rgb(0 0 0 / 0.45)),
    url("hero.avif") center / cover no-repeat;
}
```

## 10.2 Borders and radius

```css
.card {
  border: 1px solid color-mix(in srgb, currentColor 18%, transparent);
  border-radius: 1rem;
}
```

## 10.3 Shadows

```css
.card {
  box-shadow: 0 0.5rem 2rem rgb(0 0 0 / 0.12);
}
```

Use shadows sparingly: many large, blurred shadows can increase rendering costs.

## 10.4 Filters and masks

```css
.logo {
  filter: grayscale(1);
}
```

```css
.icon {
  mask: url("icon.svg") center / contain no-repeat;
  background: currentColor;
}
```

# 11. Logical properties and internationalization

Instead of thinking only left/right, modern CSS can reason according to the writing direction.

```css
.card {
  margin-inline: auto;
  padding-block: 1rem;
  padding-inline: 1.5rem;
  border-inline-start: 0.25rem solid var(--accent);
}
```

Common mappings:

| Physical | Logical |
|---|---|
| `width` | `inline-size` |
| `height` | `block-size` |
| `margin-left/right` | `margin-inline-*` |
| `margin-top/bottom` | `margin-block-*` |
| `left/right` | `inset-inline-*` |

With `writing-mode` and `direction`, an interface can better support RTL or vertical writing.

# 12. Flexbox

Flexbox is primarily a **one-dimensional** model: either a row or a column at a time.

## 12.1 Flex container

```css
.toolbar {
  display: flex;
  gap: 0.75rem;
  align-items: center;
  justify-content: space-between;
}
```

## 12.2 Axes

- main axis: primarily controlled by `justify-content`;
- cross axis: primarily controlled by `align-items`.

The orientation depends on `flex-direction`.

## 12.3 Item sizing

```css
.sidebar {
  flex: 0 0 18rem;
}

.content {
  flex: 1 1 40rem;
  min-width: 0;
}
```

The `min-width: 0` is a common fix when content prevents a flex item from shrinking.

## 12.4 Wrapping

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

## 12.5 When to choose Flexbox?

Good use cases:

- action bars;
- navigation;
- aligning elements along an axis;
- badge lists;
- button distribution.

For explicit two-dimensional layouts, Grid is often better.

# 13. Grid and Subgrid

## 13.1 Basic grid

```css
.layout {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  gap: 2rem;
}
```

## 13.2 Responsive grid without media queries

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}
```

## 13.3 Named areas

```css
.page {
  display: grid;
  grid-template:
    "header header" auto
    "nav    main" 1fr
    "footer footer" auto
    / 16rem 1fr;
}
```

## 13.4 `minmax()`, `auto-fit`, and `auto-fill`

- `minmax()` sets a range for a track;
- `auto-fit` typically collapses empty tracks;
- `auto-fill` maintains the calculation of possible tracks.

## 13.5 Subgrid

`subgrid` has been widely available since 2023 and solves a classic problem: aligning descendants with the parent's tracks.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.card {
  display: grid;
  grid-row: span 3;
  grid-template-rows: subgrid;
}
```

Titles, content, and card footers can then remain aligned across cards.

# 14. Positioning, z-index, and stacking contexts

## 14.1 Positioning modes

```css
position: static;
position: relative;
position: absolute;
position: fixed;
position: sticky;
```

## 14.2 Sticky

```css
.sidebar {
  position: sticky;
  top: 1rem;
}
```

`sticky` depends on the scroll container and may appear "broken" when an ancestor has unexpected overflow.

## 14.3 `z-index` and stacking context

A large `z-index` cannot always break out of a parent stacking context.

Properties such as certain values of:

- `position` + `z-index`;
- `opacity`;
- `transform`;
- `filter`;
- `isolation`;
- `contain`;

can create a stacking context.

Before writing `z-index: 999999`, inspect the stacking context hierarchy.

# 15. CSS Anchor Positioning

Anchor positioning allows visually attaching a positioned element to another without calculating its geometry in JavaScript. The main building blocks became available in 2026.

## 15.1 Declaring an anchor

```css
.trigger {
  anchor-name: --trigger;
}
```

## 15.2 Associating a positioned element

```css
.tooltip {
  position: absolute;
  position-anchor: --trigger;
  top: anchor(bottom);
  left: anchor(center);
  translate: -50% 0.5rem;
}
```

## 15.3 `position-area`

```css
.popover {
  position: absolute;
  position-anchor: --trigger;
  position-area: block-end center;
}
```

## 15.4 Relative size to anchor

```css
.dropdown {
  min-inline-size: anchor-size(width);
}
```

## 15.5 Progressive enhancement

For audiences including older browsers, maintain a reasonable fallback and check support:

```css
@supports (anchor-name: --a) {
  /* amélioration moderne */
}
```

# 16. Responsive design and media queries

## 16.1 Mobile first

```css
.layout {
  display: grid;
  gap: 1rem;
}

@media (width >= 48rem) {
  .layout {
    grid-template-columns: 16rem 1fr;
  }
}
```

The comparison syntax makes breakpoints more readable than some older nested `min-width`/`max-width` queries.

## 16.2 Content-driven breakpoints

Don't choose a breakpoint because a specific phone is 390px wide. Choose the moment when **the layout stops working properly**.

## 16.3 User preferences

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto;
  }
}
```

Other useful media features depending on need:

- `prefers-color-scheme`;
- `prefers-contrast`;
- `forced-colors`;
- `pointer` / `any-pointer`;
- `hover` / `any-hover`;
- `orientation`.

Never assume that a small screen necessarily implies a touch screen.

## 16.4 Print

```css
@media print {
  nav,
  .no-print {
    display: none;
  }

  a[href]::after {
    content: " (" attr(href) ")";
  }
}
```

# 17. Container queries

Media queries respond to the viewport. Container queries respond to the **component containing the element**.

## 17.1 Container query

```css
.card-list {
  container-type: inline-size;
  container-name: cards;
}
```

## 17.2 Query on size

```css
@container cards (width >= 36rem) {
  .card {
    grid-template-columns: 10rem 1fr;
  }
}
```

The component becomes reusable in a sidebar as well as in the main content.

## 17.3 Container units

```css
.card-title {
  font-size: clamp(1rem, 4cqi, 2rem);
}
```

## 17.4 Style queries

In 2026, style queries allow reacting to a custom property carried by the container:

```css
.theme-region {
  --density: compact;
}

@container style(--density: compact) {
  .item {
    padding-block: 0.25rem;
  }
}
```

Specifications foresee more possibilities, but common implementations must be verified: custom properties are the main portable case currently.

# 18. Native CSS nesting

Native nesting is widely available and reduces the need for Sass in this specific case.

```css
.card {
  padding: 1rem;

  & h2 {
    margin-block-start: 0;
  }

  &:hover {
    box-shadow: 0 0.5rem 1.5rem rgb(0 0 0 / 0.12);
  }

  @media (width >= 50rem) {
    padding: 1.5rem;
  }
}
```

## 18.1 The role of `&`

`&` represents the parent selector of the nested context.

```css
.button {
  .toolbar & {
    flex: none;
  }
}
```

Nesting does not mean you should replicate the DOM depth. Overly nested selectors remain difficult to maintain.

# 19. `@scope` and component isolation

`@scope` became Baseline Newly available in March 2026.

## 19.1 Simple scope

```css
@scope (.article) {
  h2 {
    color: var(--heading-color);
  }
}
```

The rule targets `h2` elements within the `.article` subtree without requiring a `.article h2` selector everywhere.

## 19.2 Scope limitation

```css
@scope (.article) to (.comments) {
  a {
    text-decoration-thickness: 0.12em;
  }
}
```

The `.comments` area can be excluded from the scope.

## 19.3 Why is it useful?

- Component styles;
- Reduced specificity;
- Reduced coupling to DOM structure;
- Integration of third-party content;
- Progressive migration of old style sheets.

`@scope`, Shadow DOM, and CSS Modules do not address exactly the same need: they can be complementary.

# 20. Custom properties, design tokens, and `@property`

## 20.1 Custom properties

```css
:root {
  --color-brand: oklch(62% 0.18 255);
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --radius-md: 0.75rem;
}

.button {
  background: var(--color-brand);
  border-radius: var(--radius-md);
}
```

Custom properties participate in the cascade and inherit by default.

## 20.2 Fallback

```css
color: var(--component-color, var(--color-text, black));
```

## 20.3 Semantic tokens

Prefer:

```css
--color-surface-danger
--color-text-muted
```

over tokens exclusively tied to a value:

```css
--red-500
```

Both levels can coexist: primitives followed by semantic tokens.

## 20.4 `@property`

`@property` allows typing a custom property, defining its inheritance, and setting its initial value:

```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}
```

You can then animate it in a typed manner:

```css
.meter {
  --progress: 0;
  transition: --progress 400ms ease;
}
```

# 21. Forms and interface components

## 21.1 Do not remove native behaviors without reason

HTML controls provide:

- Focus;
- Keyboard;
- Disabled/checked states;
- Integration with assistive technologies.

A styled `<button>` is almost always preferable to a manually recreated `<div role="button">`.

## 21.2 `accent-color`

```css
:root {
  accent-color: var(--brand);
}
```

## 21.3 `appearance`

```css
select.custom {
  appearance: none;
}
```

Use with caution: removing native appearance requires rebuilding certain visual cues.

## 21.4 `field-sizing`

Became Baseline Newly available in 2026:

```css
textarea.auto-grow {
  field-sizing: content;
  min-block-size: 4lh;
  max-block-size: 12lh;
}
```

This allows certain fields to adjust to their content without JavaScript.

## 21.5 Useful states

```css
input:user-invalid {
  border-color: var(--danger);
}

input:focus-visible {
  outline: 3px solid var(--focus);
  outline-offset: 2px;
}
```

# 22. Transitions, transforms, and animations

## 22.1 Transition

```css
.button {
  transition:
    background-color 150ms ease,
    transform 150ms ease;
}

.button:hover {
  transform: translateY(-2px);
}
```

Avoid `transition: all` by default: you risk animating unintended and costly properties.

## 22.2 Transforms

```css
transform: translateX(1rem) rotate(2deg) scale(1.02);
```

Transforms generally do not affect the layout of other elements.

## 22.3 Keyframes

```css
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.status {
  animation: pulse 1.5s ease-in-out infinite;
}
```

## 22.4 Respect `prefers-reduced-motion`

```css
@media (prefers-reduced-motion: reduce) {
  .status {
    animation: none;
  }
}
```

An animation is not just decorative: it can cause discomfort or nausea for some users.

# 23. Scroll-driven animations

The Scroll-driven Animations module allows linking an animation's progression to scrolling, without a JavaScript listener executed on every event.

## 23.1 Global progression

```css
.progress {
  transform-origin: left;
  animation: grow linear;
  animation-timeline: scroll();
}

@keyframes grow {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```

## 23.2 View timeline

```css
.reveal {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 10% cover 35%;
}

@keyframes reveal {
  from {
    opacity: 0;
    transform: translateY(2rem);
  }
  to {
    opacity: 1;
    transform: none;
  }
}
```

## 23.3 Caution

- Verify target audience compatibility;
- Provide a readable rendering without animation;
- Respect `prefers-reduced-motion`;
- Do not attach essential information solely to a scroll effect.

# 24. View Transitions

Same-document View Transitions became Baseline Newly available in 2025.

## 24.1 CSS side

```css
.card-image {
  view-transition-name: selected-image;
}

::view-transition-old(selected-image),
::view-transition-new(selected-image) {
  animation-duration: 250ms;
}
```

## 24.2 Triggering from JavaScript

```js
document.startViewTransition(() => {
  updateDOM();
});
```

CSS then controls most of the transition's presentation.

## 24.3 Cross-document

Transitions between documents can also be enabled in compatible scenarios. Verify support, navigation, and fallback strategy.

# 25. Accessibility and user preferences

## 25.1 Visible focus

Do not do:

```css
button:focus {
  outline: none;
}
```

without an alternative.

Instead, do:

```css
:focus-visible {
  outline: 3px solid var(--focus-color);
  outline-offset: 3px;
}
```

## 25.2 Contrast

Check contrast against applicable WCAG criteria. A nice OKLCH palette is not automatically accessible.

## 25.3 Zoom and reflow

Avoid fixed heights for long content and interfaces that break when:

- text is zoomed;
- user font size increases;
- the window becomes narrow.

## 25.4 Motion

```css
@media (prefers-reduced-motion: reduce) {
  html:focus-within {
    scroll-behavior: auto;
  }
}
```

## 25.5 Forced colors

```css
@media (forced-colors: active) {
  .status-dot {
    forced-color-adjust: auto;
  }
}
```

Actually test under high-contrast mode rather than systematically disabling forced colors.

## 25.6 CSS doesn't fix bad HTML semantics

A `<div>` visually transformed into a heading is not an `<h2>`. Refer to course [[HTML]] when a problem first relates to document structure.

# 26. CSS architecture and maintainability

## 26.1 Goals

A healthy CSS architecture aims to reduce:

- unnecessary specificity;
- DOM dependencies;
- implicit overrides;
- side effects;
- duplication.

## 26.2 Example with cascade layers

```css
@layer reset, tokens, base, objects, components, utilities, overrides;
```

Not every project needs seven layers. The important thing is that the order is explicit.

## 26.3 BEM

```html
<article class="card card--featured">
  <h2 class="card__title">Titre</h2>
</article>
```

BEM remains useful when a project requires an explicit naming convention.

## 26.4 OOCSS and SMACSS

These methods remain historically and conceptually interesting:

- separating structure and appearance;
- identifying rule categories;
- limiting coupling.

But `@layer`, `@scope`, nesting, custom properties, and component tools now allow simpler architectures in many projects.

## 26.5 CSS Modules and component styles

In some frameworks/build systems:

```css
/* Button.module.css */
.root { }
.icon { }
```

The build transforms classes to avoid collisions. This is a tool mechanism, different from native `@scope`.

## 26.6 Design tokens

Separate:

```text
valeurs primitives
    ↓
tokens sémantiques
    ↓
tokens de composants
```

Example:

```css
:root {
  --blue-600: oklch(55% 0.18 250);
  --color-action: var(--blue-600);
  --button-primary-bg: var(--color-action);
}
```

# 27. Sass, PostCSS, frameworks, and native CSS

## 27.1 Sass

Sass remains useful for:

- code generation;
- mixins;
- build functions;
- loops;
- compatibility with existing codebases.

But several old Sass patterns now have native equivalents:

| Historical need | Modern CSS |
|---|---|
| Simple variables | Custom properties |
| Nesting | Native nesting |
| Runtime themes | Custom properties + `light-dark()` |
| Calculations | `calc()`, `min()`, `max()`, `clamp()` |
| Partial isolation | `@scope`, layers, tooling modules |

A custom property differs from a Sass variable: it exists **at runtime** and participates in the cascade.

## 27.2 PostCSS

PostCSS is a CSS transformation platform. Depending on plugins, it can:

- autoprefix;
- transform certain syntaxes;
- lint/optimize;
- generate variants.

Do not add a complex build chain without measurable benefit.

## 27.3 Frameworks

Examples of strategies:

- Bootstrap: prebuilt components and design system;
- Tailwind CSS: utility-first approach;
- An internal design system provides product-specific components and tokens.

The right choice depends on the team, product lifespan, customization needs, and design governance.

# 28. Performance and rendering pipeline

## 28.1 What the browser roughly does

```text
HTML → DOM
CSS  → CSSOM
      ↓
 style calculation
      ↓
 layout
      ↓
 paint
      ↓
 compositing
```

A CSS change can trigger different parts of this chain depending on the property and context.

## 28.2 Reduce unnecessary CSS

- remove dead rules;
- split by routes/components if the build allows;
- avoid entire frameworks for a few classes;
- compress HTTP responses;
- minify in production.

## 28.3 `contain`

```css
.widget {
  contain: layout paint;
}
```

`contain` declares that part of the rendering can be isolated. Choose values based on the actual semantics of the component.

## 28.4 `content-visibility`

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

This can save work for off-screen content. Test accessibility, page search, and layout behavior on targeted browsers.

## 28.5 `will-change`

```css
.dragging {
  will-change: transform;
}
```

`will-change` is a **costly hint**, not a property to apply to all elements. Use it just before a predictable change and remove it when possible.

## 28.6 Critical CSS

Avoid old techniques for "async loading of CSS" that produce FOUC or complicate network priority. Start with:

- a cacheable external stylesheet;
- compression;
- removal of unused CSS;
- reasonable splitting;
- measurement with DevTools and Core Web Vitals.

# 29. Compatibility, Baseline, and Progressive Enhancement

## 29.1 Strategy

1. define the browsers/versions actually supported;
2. consult Baseline and compatibility tables;
3. build a usable fallback;
4. add modern enhancements;
5. test.

## 29.2 `@supports`

```css
.card {
  display: block;
}

@supports (display: grid) {
  .card {
    display: grid;
  }
}
```

## 29.3 Example `@scope` with natural fallback

```css
/* Fallback compris par les navigateurs anciens. */
.component h2 {
  color: var(--title);
}

/* Un navigateur qui ne connaît pas @scope ignore ce bloc. */
@scope (.component) {
  h2 {
    color: var(--title);
  }
}
```

An `@supports` rule cannot directly test support for an unknown at-rule. Here, CSS's error behavior naturally provides the fallback: an older browser ignores the `@scope` block and retains the regular rule. The fallback does not need to be visually identical—it must remain functional and readable.

## 29.4 Baseline 2026: some examples to know

Among features now newly available in 2026 are:

- `@scope`;
- several CSS Anchor Positioning building blocks;
- `field-sizing`;
- container style queries;
- `contrast-color()`.

This status means "usable in recent versions of major engines," not "compatible with all historical browsers still in circulation."

# 30. CSS Security

CSS appears less risky than JavaScript, but an untrusted stylesheet should not be considered harmless.

## 30.1 Arbitrary CSS

A CSS stylesheet can, for example:

- hide or move information;
- overlay elements;
- trigger resource loading with certain `url()` properties;
- visually mislead the user;
- significantly increase rendering cost.

Do not directly inject user-provided CSS into a privileged page.

## 30.2 Custom properties from data

Prefer validated values:

```html
<div style="--progress: 42%"></div>
```

if `42%` has been bounded/validated on the application side, rather than concatenating an arbitrary CSS string.

## 30.3 Content Security Policy

A CSP can control style sources via `style-src`. Inline styles may require nonce/hash or less strict policies depending on the architecture.

See also [[Sécurité avancée sous Linux]], [[HTML]], and [[HTTP]] for defense-in-depth around the application.

# 31. Development Tools, Lint, and Tests

## 31.1 DevTools

Know how to use:

- Styles panel;
- strikethrough and origin;
- computed styles;
- box model visualizer;
- Flexbox/Grid overlays;
- responsive simulation;
- media features;
- performance;
- accessibility tree.

## 31.2 Diagnose a rule that isn't applying

Questions in order:

1. does the selector match?
2. is the declaration valid?
3. does another origin/layer win?
4. is specificity higher elsewhere?
5. is `!important` involved?
6. is the property inherited?
7. does the property have an effect in this layout context?
8. does a parent create a special context?

## 31.3 Stylelint

Example dependency:

```bash
npm install --save-dev stylelint stylelint-config-standard
```

A linter allows making errors and conventions repeatable in CI.

## 31.4 Formatting

Prettier can format CSS/SCSS. Automatic formatting reduces unproductive architectural style discussions.

## 31.5 Visual Tests

For a design system, complement unit/DOM tests with:

- reference screenshots;
- multi-viewport tests;
- light/dark theme tests;
- zoom tests;
- reduced motion tests;
- forced colors tests when relevant.

# 32. Practical Exercises

## Exercise 1 — Cascade and Specificity

Create a document containing:

- browser styles;
- external stylesheet;
- two classes;
- an ID;
- inline styles;
- an `!important` rule.

Explain for each property why a particular value wins. Then replace specificity hacks with an architecture using `@layer`.

## Exercise 2 — Accessible Card

Build an article card with:

- semantic HTML;
- responsive image;
- visible focus;
- text that remains readable at 200% zoom;
- light/dark theme.

No framework allowed.

## Exercise 3 — Flexbox

Create:

- a navigation bar;
- a toolbar that wraps;
- a simple sidebar/content layout.

Explain why Flexbox is suitable for the first two cases and discuss the third.

## Exercise 4 — Grid and Subgrid

Create six cards where:

- the title;
- the body;
- the final button

align horizontally between cards using Grid/Subgrid.

## Exercise 5 — Responsive Without Arbitrary Breakpoints

Build a grid with:

```css
grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
```

Then add a media query only when a concrete content issue justifies it.

## Exercise 6 — Container Queries

Create a `ProfileCard` component that works:

- in a sidebar of 18rem;
- in a main content area of 50rem;
- in a grid.

The component must adjust its layout based on **its own width**, not the viewport width.

## Exercise 7 — CSS Nesting and `@scope`

Start with a stylesheet containing selectors:

```css
.dashboard .panel .header .button { }
```

Refactor using:

- simpler classes;
- reasonable nesting;
- `@scope`;
- `:where()` when relevant.

Measure the reduction in specificity.

## Exercise 8 — Design Tokens and Themes

Create:

- primitive palette in OKLCH;
- semantic tokens;
- component tokens;
- light/dark theme using `light-dark()`;
- focus visible independent of brand colors.

## Exercise 9 — Accessible Animation

Create a card animation:

- using transform/opacity only when possible;
- fallback without movement;
- disable/adapt with `prefers-reduced-motion`.

## Exercise 10 — Scroll-Driven Animation

Create a reading progress bar driven by `animation-timeline: scroll()`.

The content must remain fully usable if the feature isn't supported.

## Exercise 11 — Anchor Positioning

Create a tooltip or menu associated with a button using:

- `anchor-name`;
- `position-anchor`;
- `anchor()` or `position-area`;
- simple fallback.

Compare with a traditional JavaScript implementation and explain what CSS alone cannot handle (state, events, accessibility of behavior).

## Exercise 12 — Audit of an Existing Stylesheet

On a real CSS stylesheet:

1. find IDs used solely for specificity;
2. find `!important` declarations;
3. find repeated colors;
4. find physical left/right units that could become logical;
5. identify viewport-dependent media queries that should be container queries;
6. spot animations incompatible with reduced motion;
7. identify dead CSS;
8. propose an `@layer` architecture.

# 33. Final Project

Build the responsive interface for a small project management application.

## 33.1 Features

The application includes:

- header;
- navigation;
- project list;
- cards;
- form;
- native HTML dialog or popover when relevant;
- table;
- notifications;
- light/dark theme.

## 33.2 CSS Constraints

Mandatory to use:

- `@layer`;
- custom properties;
- at least one grid;
- Flexbox;
- `subgrid` when relevant;
- at least one container query;
- native nesting;
- `@scope` for at least one component;
- logical properties;
- `clamp()`;
- focus visible;
- `prefers-reduced-motion`;
- progressive enhancement for at least one feature 2026.

## 33.3 Proposed Architecture

```css
@layer reset, tokens, base, layout, components, utilities;
```

Possible tree structure:

```text
styles/
├── reset.css
├── tokens.css
├── base.css
├── layout.css
├── components/
│   ├── button.css
│   ├── card.css
│   ├── form.css
│   └── project-list.css
└── utilities.css
```

## 33.4 Evaluation Criteria

- correct cascade;
- no specificity wars;
- responsive by content;
- keyboard accessibility;
- zoom compatibility;
- respect for reduced motion;
- maintainability;
- performance;
- progressive enhancement;
- quality of documentation.

# 34. Checklist and Cheat Sheet

## 34.1 Before Creating a New Rule

- Does the problem belong to HTML or CSS?
- Does an existing rule already meet the need?
- Does the selector describe a component or depend too much on the DOM?
- Should a class, state attribute, `:has()`, or native pseudo-class be used?
- Does the rule belong to the correct layer?

## 34.2 Layout

- **one dimension** → consider Flexbox;
- **two dimensions** → consider Grid;
- aligning descendants with the parent grid → Subgrid;
- adapting to the component → container query;
- adapting to viewport/preferences → media query;
- popup geometrically linked to an element → consider Anchor Positioning.

## 34.3 Cascade

- prefer low specificity;
- use `:where()` for easily overridable defaults;
- structure with `@layer`;
- avoid IDs to win the cascade;
- consider `revert-layer`;
- document rare `!important` uses.

## 34.4 Responsive

- do not assume devices;
- fluid sizing first;
- breakpoints motivated by content;
- test with large zooms;
- use modern viewport units when the mobile browser bar counts;
- prefer logical properties.

## 34.5 Accessibility

- maintain visible focus;
- sufficient contrast;
- reduced motion;
- forced colors;
- no essential content generated solely by CSS;
- do not replace HTML semantics with visual styling.

## 34.6 Performance

- measure before optimizing;
- remove dead CSS;
- avoid global `will-change`;
- limit large shadows/filters if they cause issues;
- load few font variants;
- prefer simple native primitives;
- monitor Core Web Vitals.

## 34.7 Functions to Remember

```css
var(--token)
calc(...)
min(...)
max(...)
clamp(...)
color-mix(...)
light-dark(...)
oklch(...)
```

## 34.8 At-Rules to Remember

```css
@media
@supports
@layer
@container
@scope
@property
@keyframes
@font-face
```

## 34.9 Selectors to Remember

```css
:is(...)
:where(...)
:not(...)
:has(...)
:nth-child(... of ...)
:focus-visible
:user-invalid
```

# 35. References

Preferred reference sources:

- W3C CSS Snapshot 2026: https://www.w3.org/TR/css-2026/
- W3C — current CSS Working Group work: https://www.w3.org/Style/CSS/current-work
- MDN CSS: https://developer.mozilla.org/docs/Web/CSS
- MDN — Cascade layers: https://developer.mozilla.org/docs/Web/CSS/@layer
- MDN — Container queries: https://developer.mozilla.org/docs/Web/CSS/CSS_containment/Container_queries
- MDN — CSS nesting: https://developer.mozilla.org/docs/Web/CSS/CSS_nesting
- MDN — `@scope`: https://developer.mozilla.org/docs/Web/CSS/@scope
- MDN — CSS anchor positioning: https://developer.mozilla.org/docs/Web/CSS/CSS_anchor_positioning
- MDN — Scroll-driven animations: https://developer.mozilla.org/docs/Web/CSS/CSS_scroll-driven_animations
- MDN — View Transition API: https://developer.mozilla.org/docs/Web/API/View_Transition_API
- web.dev — Baseline: https://web.dev/baseline

> [!important]
> The status of a specification and its browser compatibility evolve. For a recent feature, verify **MDN/Baseline documentation at deployment time** rather than memorizing a specific browser version number.
