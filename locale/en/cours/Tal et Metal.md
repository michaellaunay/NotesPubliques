---
schema_version: 1
uid: 01M02EX5CAB3NZWT6MNBEESWN6
titre: TAL, TALES and METAL
aliases:
- TAL et METAL
- TAL (Template Attribute Language)
- TALES
- METAL
- Zope Page Templates
- Page Templates
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- developpement-web
- python
- zope
- pyramid
- templating
- chameleon
resume: 'Comprehensive course on Zope Page Templates: TAL for presentation logic, TALES for expressions, METAL for macros and slots, including differences between Zope and Chameleon, HTML escaping, i18n, Pyramid, and best practices for architecture.'
niveau: intermediaire
prerequis:
- '[[HTML]]'
- '[[Python]]'
- '[[Pyramid]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-15
date_modification: 2026-08-31
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CAH73032AGP7214PKZ
empreinte_source: 7e17c1cb1c3dacbb62ef12e535c87e00
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 330 to 6,685 words, complete replacement of previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history.

# TAL, TALES, and METAL

> [!abstract] Objective
> Understand the **Zope Page Templates** model and be able to write readable, safe, and reusable HTML templates using **TAL**, **TALES**, and **METAL**. The goal is not merely to memorize attributes, but to understand where to place logic, how variable scope works, how to avoid XSS vulnerabilities, and how to organize reusable layouts and components.

See also: [[HTML]], [[Python]], [[Pyramid]], [[Deform]], [[Internationalisation]].

# 1. Why Do These Languages Exist?

A template engine transforms a document containing both static HTML and dynamic expressions into a final HTML response.

A classic web application ideally separates:

```text
modèle / services
       │
       ▼
contrôleur / vue Python
       │
       ▼
contexte de rendu
       │
       ▼
template
       │
       ▼
HTML envoyé au navigateur
```

TAL and METAL were designed so that the template remains **very close to a valid HTML document**.

This property is important because:

- the designer can read the document;
- the developer immediately sees the final structure;
- much of the static content remains usable without running the application;
- presentation logic is carried by attributes rather than by intrusive blocks of code.

Example:

```html
<h1 tal:content="title">Titre de démonstration</h1>
```

Without a template engine, the HTML remains comprehensible:

```html
<h1>Titre de démonstration</h1>
```

At rendering, the content is replaced by the value of `title`.

# 2. The Four Distinct Components

The Page Templates ecosystem consists of several complementary languages.

| Component | Role |
|---|---|
| **TAL** | Modify the structure and content of the document |
| **TALES** | Evaluate expressions used by TAL and METAL |
| **METAL** | Define and reuse macros and customizable regions |
| **I18N** | Mark translatable texts and attributes |

This can be summarized as:

```text
TALES = calculer une valeur
TAL   = utiliser cette valeur dans le HTML
METAL = réutiliser une structure de template
I18N  = traduire la présentation
```

> [!important]
> TAL and METAL are not standalone template engines. They are languages used by implementations of **Page Templates**, particularly Zope Page Templates and Chameleon.

# 3. Ecosystem Status in 2026

TAL/METAL are not new technologies, but they remain in use within the Zope/Plone ecosystem and in Python applications using Chameleon.

Zope 6 documentation still includes chapters dedicated to Zope Page Templates and the TAL/TALES/METAL reference.

**Chameleon** is a modern, compiled Python implementation of the Page Templates language. Its 4.x branch works with modern Python 3 and is commonly used with Pyramid via `pyramid_chameleon`.

Therefore, it's important to distinguish two common contexts:

```text
Zope / ZPT classique
        │
        ├── TAL
        ├── TALES avec path comme expression par défaut
        └── METAL

Chameleon
        │
        ├── TAL
        ├── TALES avec Python comme expression par défaut
        ├── extensions supplémentaires
        └── METAL
```

This difference in default expression syntax is fundamental.

# 4. A Minimal Template Example

Chameleon example:

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title tal:content="title">Titre de la page</title>
  </head>
  <body>
    <h1 tal:content="title">Titre de la page</h1>

    <p tal:condition="user">
      Bonjour <strong tal:content="user.name">Alice</strong>.
    </p>
  </body>
</html>
```

Static text serves two purposes here:

1. it documents the template;
2. it provides demonstration content when the file is read without rendering.

# 5. TAL and METAL Namespace Usage

In a strict XML/XHTML document, namespaces can be declared explicitly:

```html
<html
  xmlns:tal="http://xml.zope.org/namespaces/tal"
  xmlns:metal="http://xml.zope.org/namespaces/metal"
  xmlns:i18n="http://xml.zope.org/namespaces/i18n">
```

These URIs are **namespace identifiers**. They are not web pages that the browser should download.

In many HTML templates processed by Chameleon or Zope, the following is used directly:

```html
<div tal:condition="show_panel">
  ...
</div>
```

# 6. TAL: Template Attribute Language

TAL modifies an HTML/XML tree using special attributes.

The most important instructions are:

| Instruction | Function |
|---|---|
| `tal:define` | define one or more variables |
| `tal:condition` | conditionally display an element |
| `tal:repeat` | repeat an element |
| `tal:content` | replace the content of an element |
| `tal:replace` | replace the entire element |
| `tal:attributes` | calculate HTML attributes |
| `tal:omit-tag` | remove the tag but keep its children |
| `tal:on-error` | define a fallback rendering in case of error |
| `tal:switch` / `tal:case` | multiple selection, in implementations that support it |

# 7. `tal:content`: replace content

Example:

```html
<h1 tal:content="title">Titre d'exemple</h1>
```

With:

```python
{"title": "Tableau de bord"}
```

the result becomes:

```html
<h1>Tableau de bord</h1>
```

The `<h1>` tag is preserved.

## 7.1 Automatic escaping

By default, the content is treated as **text**.

If:

```python
title = "<script>alert('XSS')</script>"
```

then:

```html
<h1 tal:content="title">...</h1>
```

should not inject the script as active markup. Sensitive HTML characters are escaped.

This is an essential security mechanism.

> [!warning]
> Never disable automatic escaping to display a string provided by a user directly.

## 7.2 Inserting HTML structure intentionally

Historical TAL allows:

```html
<div tal:content="structure html_fragment">...</div>
```

Chameleon also supports the expression type:

```html
<div tal:content="structure: html_fragment">...</div>
```

`structure` means: **the result is already safe markup**.

This decision should only be made if the data has been:

- generated by the application;
- sanitized by an appropriate library;
- or explicitly marked as safe.

Bad example:

```html
<div tal:content="structure: request.params['comment']"></div>
```

This can produce persistent or reflected XSS.

# 8. `tal:replace`: replace the entire element

Example:

```html
<span tal:replace="user.name">Nom</span>
```

Result:

```text
Alice
```

The `<span>` tag disappears.

Compare:

```html
<span tal:content="user.name">Nom</span>
```

Result:

```html
<span>Alice</span>
```

Summary:

```text
tal:content  → garde l'élément

tal:replace  → remplace l'élément lui-même
```

# 9. `tal:condition`

`tal:condition` keeps or removes the element based on the value of an expression.

```html
<p tal:condition="user.is_authenticated">
  Vous êtes connecté.
</p>
```

Another example:

```html
<div tal:condition="items">
  La collection n'est pas vide.
</div>
```

In Python and modern implementations, the following are generally false:

- `False`;
- `None`;
- `0`;
- `""`;
- `[]`;
- `{}`;
- other objects evaluated as false.

## 9.1 Prefer a simple condition

Prefer:

```html
<p tal:condition="user.is_admin">Administration</p>
```

over:

```html
<p tal:condition="user.role == 'admin' and user.enabled and not user.suspended and feature_flags.get('admin_ui')">
  Administration
</p>
```

The second expression contains a business rule that should generally be prepared on the Python side:

```python
can_show_admin = authorization.can_show_admin(user)
```

then:

```html
<p tal:condition="can_show_admin">Administration</p>
```

# 10. `tal:repeat`

`tal:repeat` repeats the element for each value in an iterable.

```html
<ul>
  <li tal:repeat="item items" tal:content="item.name">
    Élément
  </li>
</ul>
```

With:

```python
items = [
    Item(name="Alpha"),
    Item(name="Beta"),
]
```

we get:

```html
<ul>
  <li>Alpha</li>
  <li>Beta</li>
</ul>
```

# 11. The `repeat` object

A repetition exposes metadata via:

```text
repeat.<nom_de_variable>
```

For example:

```html
<li tal:repeat="item items">
  <span tal:content="repeat.item.number">1</span>
  <span tal:content="item.name">Nom</span>
</li>
```

Depending on the implementation, the repetition object provides information such as:

- index;
- human-readable number starting at 1;
- first element;
- last element;
- length;
- parity.

Typical example:

```html
<tr tal:repeat="row rows"
    tal:attributes="class 'odd' if repeat.row.odd else 'even'">
  ...
</tr>
```

> [!note]
> The exact properties available may vary slightly between ZPT and Chameleon. Check the documentation of the implementation you're using if you're relying on advanced properties.

# 12. Unpacking in a repetition

Chameleon supports simple unpacking:

```html
<dl>
  <div tal:repeat="(key, value) data.items()" tal:omit-tag="">
    <dt tal:content="key">clé</dt>
    <dd tal:content="value">valeur</dd>
  </div>
</dl>
```

This is useful for iterating over:

```python
mapping.items()
```

or a list of tuples.

# 13. `tal:define`

`tal:define` creates a variable in the template.

```html
<section tal:define="display_name user.full_name">
  <h2 tal:content="display_name">Nom</h2>
</section>
```

Multiple variables can be defined with `;`:

```html
<section tal:define="name user.full_name; count len(items)">
  ...
</section>
```

## 13.1 Local scope

By default, a variable is local to the element and its descendants:

```html
<div tal:define="x 42">
  <p tal:content="x">42</p>
</div>
```

Outside the `<div>`, `x` is no longer in this local scope.

## 13.2 Hiding a variable

```html
<div tal:define="x 1">
  <span tal:content="x">1</span>

  <div tal:define="x 2">
    <span tal:content="x">2</span>
  </div>

  <span tal:content="x">1</span>
</div>
```

The inner variable temporarily hides the outer variable.

## 13.3 Global variable

Some implementations allow:

```html
<div tal:define="global page_title 'Accueil'">
```

A global variable should be used sparingly: it makes the template's dependencies less localized and can complicate reading.

# 14. `tal:attributes`

This attribute allows creating, modifying, or removing HTML attributes.

```html
<a href="#"
   tal:attributes="href item.url">
  Lien
</a>
```

Multiple attributes:

```html
<a href="#"
   class="link"
   tal:attributes="href item.url; title item.title">
  Voir
</a>
```

If an attribute expression returns `None`, Chameleon can remove the corresponding attribute.

Example:

```html
<button tal:attributes="disabled True if locked else None">
  Envoyer
</button>
```

## 14.1 Computed attributes from a dictionary

Chameleon also accepts a mapping in certain usages:

```html
<div tal:attributes="html_attributes">
  ...
</div>
```

This technique is useful for preparing attributes on the Python side.

# 15. `tal:omit-tag`

`tal:omit-tag` removes only the enclosing tag.

```html
<div tal:omit-tag="">
  <p>Contenu conservé</p>
</div>
```

Rendered:

```html
<p>Contenu conservé</p>
```

This is particularly useful when you need an element solely to carry TAL instructions.

Example:

```html
<div tal:repeat="item items" tal:omit-tag="">
  <p tal:content="item.name">Nom</p>
</div>
```

A condition can also decide whether the tag should be omitted:

```html
<strong tal:omit-tag="not emphasize">
  Texte
</strong>
```

# 16. `tal:on-error`

`tal:on-error` allows producing fallback content if an error occurs during the processing of the element.

Conceptual example:

```html
<span tal:on-error="string:Information indisponible"
      tal:content="service.expensive_value()">
  Valeur
</span>
```

> [!warning]
> `tal:on-error` should not become a general mechanism to hide bugs. Application errors should be logged and handled at the appropriate level.

A template should not silently transform a critical failure into a seemingly correct page.

# 17. `tal:switch` and `tal:case`

Chameleon provides selection instructions:

```html
<section tal:switch="item.type">
  <p tal:case="'document'">Document</p>
  <p tal:case="'folder'">Dossier</p>
  <p tal:case="default">Autre type</p>
</section>
```

They are convenient when the selection remains strictly tied to presentation.

For richer logic, prepare a value in the Python view.

# 18. Order of evaluation of TAL instructions

When multiple TAL instructions appear on the same element, the implementation follows a determined order.

In Chameleon, the general idea is:

```text
define
  ↓
switch
  ↓
condition
  ↓
repeat
  ↓
case
  ↓
content / replace
  ↓
omit-tag
  ↓
attributes
```

Therefore, you should not assume that the textual order of HTML attributes determines their execution order.

For example:

```html
<li tal:define="visible item.visible"
    tal:condition="visible"
    tal:repeat="subitem item.children">
```

is interpreted according to TAL rules, not simply left to right.

# 19. TALES: Template Attribute Language Expression Syntax

TAL describes **what to do** to the document; TALES describes **how to calculate the value** used.

General form:

```text
[type:] expression
```

Examples:

```text
python: 1 + 2
string:Bonjour ${user.name}
exists: user.avatar
not: user.disabled
load: ../shared/layout.pt
import: datetime.datetime
```

# 20. Key difference between Zope and Chameleon

## 20.1 Historical Zope Page Templates

In Zope, an expression without a prefix is traditionally a **path expression**:

```html
<span tal:content="context/title">Titre</span>
```

conceptually equivalent to:

```text
path:context/title
```

## 20.2 Chameleon

In Chameleon, the default expression type is **Python**.

So you naturally write:

```html
<span tal:content="context.title">Titre</span>
```

or:

```html
<span tal:content="user.full_name">Nom</span>
```

> [!important]
> When migrating an old Zope template to a Pyramid + Chameleon application, do not mechanically copy expressions like `context/foo/bar`. Verify which engine and compatibility mode are actually being used.

# 21. Python expressions with Chameleon

Simple examples:

```html
<span tal:content="1 + 2">3</span>
```

```html
<span tal:content="user.name.upper()">ALICE</span>
```

```html
<p tal:condition="len(items) > 10">
  Beaucoup d'éléments
</p>
```

```html
<span tal:content="', '.join(tags)">tags</span>
```

The fact that Python is possible does not mean you should write complex application logic in the template.

# 22. `string:` and interpolation

A string expression:

```html
<p tal:content="string:Bonjour ${user.name}">
  Bonjour Alice
</p>
```

Chameleon also allows interpolation in many contexts:

```html
<p>Bonjour ${user.name}</p>
```

Example URL:

```html
<a href="/users/${user.id}">Profil</a>
```

To produce a literal dollar sign when interpolation is active, you typically use `$$`:

```text
$$
```

# 23. `exists:`

`exists:` tests whether an expression can be evaluated without certain access errors.

```html
<img tal:condition="exists: user.avatar_url"
     tal:attributes="src user.avatar_url"
     alt="Avatar">
```

This is different from:

```html
<img tal:condition="user.avatar_url">
```

In the second case, the attribute must exist and its value must be true.

> [!tip]
> In new code, it is often clearer to normalize data on the Python side, for example with `avatar_url = None`, rather than relying everywhere on `exists:`.

# 24. `not:`

`not:` inverts a boolean value:

```html
<p tal:condition="not: user.is_authenticated">
  Vous devez vous connecter.
</p>
```

With Chameleon, you can usually write more simply:

```html
<p tal:condition="not user.is_authenticated">
  Vous devez vous connecter.
</p>
```

since Python is the default expression.

# 25. `import:`

Chameleon provides an import expression:

```html
<div tal:define="datetime import:datetime.datetime">
  ...
</div>
```

or:

```html
<div tal:define="re import:re">
  ...
</div>
```

> [!warning]
> The fact that an import is possible in a template does not mean it is architecturally desirable. Prefer providing pre-prepared data from the view.

Bad usage:

```html
<div tal:define="db import:myapp.database">
  ... requêtes depuis le template ...
</div>
```

The template must not become a data access layer.

# 26. `load:`

Chameleon can load another template relative to the current template:

```html
<div tal:define="master load: ../shared/master.pt"
     metal:use-macro="master.macros.layout">
  ...
</div>
```

Depending on the template class and the macro form, a more direct syntax can be used.

`load:` is particularly interesting for decoupling a template from framework-specific global names.

# 27. `structure:`

Chameleon allows:

```html
<div tal:content="structure: trusted_html"></div>
```

The result is not escaped as plain text.

Remember:

```text
texte utilisateur → échappement obligatoire
HTML généré et contrôlé → structure éventuellement possible
```

# 28. Special values `nothing` and `default`

Page Templates have historically had special values.

## 28.1 `nothing`

`nothing` represents the absence of a value.

Example:

```html
<div tal:replace="nothing">
  Ce bloc disparaît.
</div>
```

## 28.2 `default`

`default` often asks to keep the static content or attribute of the template.

Conceptual example:

```html
<span tal:content="default">Texte de démonstration</span>
```

The precise behavior depends on the TAL instruction involved.

# 29. Fallback expressions

Some implementations allow a fallback mechanism with `|`.

Chameleon example:

```html
<div tal:define="page request.GET['page'] | 0">
  ...
</div>
```

In classic Zope, alternatives are very tied to path expressions:

```html
<p tal:content="request/form/age | python:18">18</p>
```

> [!warning]
> Fallback should not be used to mask unexpected exceptions. Use it for truly optional and controlled values.

# 30. METAL: Structural Macro Expansion TAL

METAL provides a structural components mechanism.

The core instructions are:

| Instruction | Role |
|---|---|
| `metal:define-macro` | declare a macro |
| `metal:use-macro` | use a macro |
| `metal:define-slot` | declare a replaceable slot |
| `metal:fill-slot` | provide content for a slot |
| `metal:extend-macro` | extend a macro in Chameleon |

# 31. Defining a macro

File `layout.pt`:

```html
<!doctype html>
<html metal:define-macro="layout" lang="fr">
  <head>
    <meta charset="utf-8">
    <title metal:define-slot="title">Mon application</title>
  </head>
  <body>
    <header>
      <h1>Mon application</h1>
    </header>

    <main metal:define-slot="content">
      Contenu par défaut
    </main>
  </body>
</html>
```

This macro defines:

- a common structure;
- a slot `title`;
- a slot `content`.

# 32. Using a macro

Example with a macro available in `layout`:

```html
<html metal:use-macro="layout.macros.layout">
  <title metal:fill-slot="title">Accueil</title>

  <main metal:fill-slot="content">
    <h2>Bienvenue</h2>
    <p>Page d'accueil.</p>
  </main>
</html>
```

The rendering reuses the macro structure and replaces only the provided slots.

# 33. Default content for a slot

A slot can have fallback content:

```html
<footer metal:define-slot="footer">
  <p>© Exemple</p>
</footer>
```

If the user template does not provide:

```html
metal:fill-slot="footer"
```

then the default footer is kept.

This allows building layouts with zones:

- required by convention;
- optional with default value.

# 34. Simple reusable component

`components.pt`:

```html
<article metal:define-macro="card" class="card">
  <h2 metal:define-slot="title">Titre</h2>
  <div metal:define-slot="body">
    Corps de la carte
  </div>
</article>
```

Usage:

```html
<article metal:use-macro="components.macros.card">
  <h2 metal:fill-slot="title" tal:content="product.name">
    Produit
  </h2>

  <div metal:fill-slot="body">
    <p tal:content="product.description">Description</p>
  </div>
</article>
```

# 35. `metal:extend-macro`

Chameleon provides `metal:extend-macro` to build a macro from another while redefining some slots.

Conceptual example:

```html
<div metal:define-macro="admin-layout"
     metal:extend-macro="layouts.macros.base">

  <nav metal:fill-slot="sidebar">
    <a href="/admin">Administration</a>
    <div metal:define-slot="sidebar"></div>
  </nav>
</div>
```

This feature is useful, but it can create difficult-to-follow layout hierarchies if overused.

# 36. Macros or Python components?

A macro is suitable for **reusing HTML structure**.

A Python component is preferable when you need to:

- load data;
- apply permissions;
- calculate business rules;
- call services;
- encapsulate complex state.

Good separation:

```text
Python
  ├── choisit les données
  ├── applique les permissions
  └── calcule l'état

METAL
  ├── réutilise la structure HTML
  └── expose des slots

TAL
  └── adapte légèrement le rendu
```

# 37. I18N in Page Templates

Page Templates also have an `i18n` namespace.

Example:

```html
<h1 i18n:translate="dashboard_title">
  Tableau de bord
</h1>
```

An attribute can be marked as translatable:

```html
<img src="logo.svg"
     alt="Logo de l'application"
     i18n:attributes="alt">
```

Other common instructions:

- `i18n:translate`;
- `i18n:domain`;
- `i18n:context`;
- `i18n:name`;
- `i18n:attributes`.

See also [[Internationalisation]].

# 38. Interpolation and i18n

It's common to have a translated text containing a dynamic value.

Conceptual example:

```html
<p i18n:translate="welcome_user">
  Bonjour
  <strong i18n:name="username" tal:content="user.name">Alice</strong>
</p>
```

The dynamic name becomes a translation parameter rather than a string concatenation.

This is preferable because word order varies by language.

# 39. Using Chameleon directly in Python

Installation:

```bash
python -m pip install Chameleon
```

Example:

```python
from chameleon import PageTemplate

source = """
<h1 tal:content="title">Titre</h1>
<ul>
  <li tal:repeat="item items" tal:content="item">Élément</li>
</ul>
"""

template = PageTemplate(source)

html = template(
    title="Exemple",
    items=["A", "B", "C"],
)

print(html)
```

This usage shows that a Chameleon template is not dependent on Zope or Pyramid.

# 40. Loading files with Chameleon

For disk-based templates, a loader can be used.

Conceptual example:

```python
from chameleon import PageTemplateLoader

loader = PageTemplateLoader("templates")
template = loader["home.pt"]

html = template(
    title="Accueil",
    user=current_user,
)
```

The exact loader options allow controlling certain analysis, reloading, and rendering behaviors.

# 41. Chameleon with Pyramid

In Pyramid, integration is done via `pyramid_chameleon`.

Installation:

```bash
python -m pip install pyramid_chameleon
```

Activation:

```python
config.include("pyramid_chameleon")
```

or in an INI configuration:

```ini
pyramid.includes =
    pyramid_chameleon
```

A view can then specify a `.pt` template as a renderer.

Example:

```python
from pyramid.view import view_config


@view_config(route_name="home", renderer="templates/home.pt")
def home_view(request):
    return {
        "title": "Accueil",
        "user": request.user,
    }
```

Template:

```html
<h1 tal:content="title">Accueil</h1>
```

# 42. What to Prepare in a Pyramid View

Prefer:

```python
@view_config(route_name="orders", renderer="templates/orders.pt")
def orders_view(request):
    orders = order_service.visible_orders_for(request.user)

    return {
        "orders": orders,
        "can_create_order": permission_service.can_create_order(request.user),
    }
```

then:

```html
<a tal:condition="can_create_order" href="/orders/new">
  Nouvelle commande
</a>
```

Avoid:

```html
<a tal:condition="request.user.groups and 'sales' in request.user.groups and not request.user.suspended and ...">
```

# 43. Security: XSS

The main rule is:

> [!danger]
> Keep automatic escaping for any data whose content you do not strictly control.

Safe by default:

```html
<p tal:content="comment.body">Commentaire</p>
```

Potentially dangerous:

```html
<p tal:content="structure: comment.body">Commentaire</p>
```

If the text contains:

```html
<img src=x onerror=alert(1)>
```

using `structure` can transform it into active markup.

# 44. Security: URLs and Attributes

HTML escaping does not replace business validation of a URL.

Example:

```html
<a tal:attributes="href user_provided_url">Lien</a>
```

The application must still decide which schemes and destinations are allowed.

A properly escaped string can still be an undesirable destination.

# 45. Security: Do Not Expose Too Many Objects

Avoid passing to the template an object granting access to the entire infrastructure:

```python
return {
    "container": dependency_injection_container,
}
```

Prefer a minimal context:

```python
return {
    "user": user_view_model,
    "orders": order_view_models,
}
```

This improves:
- security;
- testability;
- readability;
- decoupling.

# 46. View Models

For rich pages, a **view model** is often cleaner than accumulating logic in the template.

Example:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class UserRow:
    id: int
    label: str
    profile_url: str
    status_label: str
    can_edit: bool
```

Template:

```html
<tr tal:repeat="row rows">
  <td tal:content="row.label">Nom</td>
  <td tal:content="row.status_label">Statut</td>
  <td>
    <a tal:condition="row.can_edit"
       tal:attributes="href row.profile_url">
      Modifier
    </a>
  </td>
</tr>
```

The template becomes almost declarative.

# 47. Avoid Costly Calls in the Template

Bad:

```html
<li tal:repeat="user users"
    tal:content="database.load_profile(user.id).display_name">
```

This can cause:

```text
1 requête pour la liste
+ N requêtes pendant le rendu
= problème N+1
```

Prepare data before rendering:

```python
rows = profile_service.build_rows(users)
```

# 48. Do Not Modify State from a Template

A template should be a rendering step, not a place to produce side effects.

To avoid:

```html
<div tal:define="result service.delete_old_records()">
```

or:

```html
<span tal:content="mailer.send_notification(user)"></span>
```

Rendering should be replayable without triggering unexpected business actions.

# 49. Macros: Avoid Hidden Dependencies

A macro reading twenty global variables is hard to reuse.

Fragile:

```html
<div metal:define-macro="card">
  <!-- dépend implicitement de user, request, site, settings, permissions... -->
</div>
```

Better:
- use explicit conventions;
- prepare a view model;
- limit dependencies;
- document expected variables.

Example comment:

```html
<!--
Macro: user_card
Contexte attendu:
- card.user
- card.profile_url
- card.can_edit
-->
```

# 50. Nested Layouts: Be Reasonable

You can build:

```text
base
 └── application
      └── administration
           └── page
```

but too deep a hierarchy produces:
- hard-to-locate slots;
- implicit dependencies;
- complex rendering hard to debug.

Two or three well-designed levels are often preferable to a macro hierarchy comparable to a deep class hierarchy.

# 51. Pattern: Main Layout

`layout.pt`:

```html
<!doctype html>
<html metal:define-macro="layout" lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title metal:define-slot="title">Application</title>

  <metal:block define-slot="head_extra"></metal:block>
</head>
<body>
  <header>
    <a href="/">Application</a>
  </header>

  <main metal:define-slot="content">
    Contenu
  </main>

  <footer>
    <small>Application</small>
  </footer>

  <metal:block define-slot="scripts"></metal:block>
</body>
</html>
```

# 52. Pattern: Specialized Page

```html
<html metal:use-macro="layout.macros.layout">

  <title metal:fill-slot="title">
    Utilisateurs
  </title>

  <main metal:fill-slot="content">
    <h1>Utilisateurs</h1>

    <ul>
      <li tal:repeat="user users">
        <a tal:attributes="href user.profile_url"
           tal:content="user.label">
          Utilisateur
        </a>
      </li>
    </ul>
  </main>

</html>
```

# 53. Pattern: Empty State

```html
<ul tal:condition="items">
  <li tal:repeat="item items"
      tal:content="item.label">
    Élément
  </li>
</ul>

<p tal:condition="not items">
  Aucun élément à afficher.
</p>
```

If this state becomes complex, prepare instead:

```python
has_items = bool(items)
```

# 54. Pattern: Calculated CSS Classes

Simple:

```html
<span tal:attributes="class 'badge badge-success' if active else 'badge badge-muted'">
  Statut
</span>
```

For complex classes:

```python
row.css_classes = " ".join(classes)
```

then:

```html
<tr tal:attributes="class row.css_classes">
```

# 55. Pattern: Optional Attribute

```html
<a tal:attributes="title item.tooltip if item.tooltip else None">
  Lien
</a>
```

This avoids an unnecessary empty attribute when the engine removes the attribute for `None`.

# 56. Pattern: Conditional Rendering of a Component

```html
<section tal:condition="panel.visible">
  <h2 tal:content="panel.title">Titre</h2>
  <p tal:content="panel.text">Texte</p>
</section>
```

Instead of recalculating visibility in the template:

```python
panel.visible = policy.can_view_panel(user, resource)
```

# 57. Testing Templates

Templates should be tested like code.

Multiple levels are possible:

```text
1. compilation du template
2. test de rendu isolé
3. test de la vue + renderer
4. test HTTP d'intégration
5. test navigateur si interaction nécessaire
```

# 58. Isolated Chameleon Rendering Test

Example:

```python
from chameleon import PageTemplate


def test_title_is_escaped():
    template = PageTemplate(
        '<h1 tal:content="title">Titre</h1>'
    )

    result = template(title="<script>alert(1)</script>")

    assert "<script>" not in result
    assert "&lt;script&gt;" in result
```

This test verifies an important security property.

# 59. Test of an Empty State

```python
result = template(items=[])

assert "Aucun élément" in result
```

Then:

```python
result = template(items=[item])

assert item.label in result
assert "Aucun élément" not in result
```

# 60. Testing Macros

A macro should be tested at least in:
- its default state;
- each important slot;
- a case with dynamic content;
- a data escaping case.

The goal is to prevent a layout refactoring from silently breaking dozens of pages.

# 61. Debugging a template

When an error occurs, distinguish between:

```text
Syntaxe du template ?
Expression TALES ?
Variable absente ?
Mauvaise portée ?
Macro introuvable ?
Slot incorrect ?
Objet Python inattendu ?
```

Start by identifying:

- the file;
- the line;
- the expression;
- the missing name;
- the context sent to the renderer.

# 62. Error: Missing variable

Template:

```html
<span tal:content="current_user.name">Nom</span>
```

View:

```python
return {"user": user}
```

The issue is an inconsistent context contract.

Solutions:

```python
return {"current_user": user}
```

or modify the template:

```html
<span tal:content="user.name">Nom</span>
```

# 63. Error: Macro not found

If:

```html
metal:use-macro="layout.macros.main"
```

fails, verify:

1. that `layout` refers to the expected template;
2. that it contains `metal:define-macro="main"`;
3. that the template loading is correct;
4. that the path is relative to the correct file or package;
5. that the engine used properly exposes `.macros` in this way.

# 64. Error: Slot ignored

A `metal:fill-slot` whose name doesn't match any `metal:define-slot` may be ignored depending on the implementation.

Example:

```html
metal:fill-slot="contents"
```

while the macro defines:

```html
metal:define-slot="content"
```

This mistake is particularly hard to spot if the slot already has a default content.

# 65. Error: Unescaped HTML

Symptom:

```html
<script>
```

appears in the DOM when the data comes from a user.

Prioritize searching for:

```text
structure
structure:
__html__
Markup / safe string
```

and trace back to where the value was considered safe.

# 66. Error: Too much logic in the template

Signs:

- multi-line expressions;
- service calls;
- multiple accesses to `request`;
- permission rules;
- data structure transformations;
- complex sorting and grouping;
- business calculations.

Refactoring:

```text
template complexe
      │
      ▼
identifier les calculs
      │
      ▼
les déplacer dans Python
      │
      ▼
retourner un view model simple
      │
      ▼
template déclaratif
```

# 67. TAL vs Jinja2

The two approaches have different philosophies.

TAL:

```html
<li tal:repeat="item items" tal:content="item.name">Nom</li>
```

Jinja2:

```jinja2
{% for item in items %}
  <li>{{ item.name }}</li>
{% endfor %}
```

TAL keeps more of the HTML structure within attributes.

Jinja introduces explicit control delimiters.

The choice depends on:

- the framework;
- the project's history;
- the team;
- translation tools;
- the need to reuse existing ZPT macros.

# 68. TAL vs client-side templates

TAL/METAL produce HTML **on the server side**.

They do not replace:

- React;
- Vue;
- Svelte;
- Web Components.

However, an architecture can combine:

```text
Pyramid + Chameleon
        │
        ▼
HTML initial côté serveur
        │
        ├── formulaire classique
        ├── htmx
        ├── Alpine.js
        └── composant JS local
```

It's not necessary to use a SPA for every web interface.

# 69. TAL and htmx

TAL works very well with server-rendered HTML fragments.

Example:

```html
<button
  hx-get="/users/${user.id}/details"
  hx-target="#user-details-${user.id}"
  hx-swap="innerHTML">
  Détails
</button>

<div id="user-details-${user.id}"></div>
```

The server can render a distinct `.pt` fragment.

This allows maintaining:

- business logic on the Python side;
- HTML on the server side;
- partial interactions on the browser side.

# 70. Folder convention

Example:

```text
myapp/
├── views/
│   ├── home.py
│   ├── users.py
│   └── orders.py
└── templates/
    ├── layouts/
    │   ├── base.pt
    │   └── admin.pt
    ├── components/
    │   ├── cards.pt
    │   └── forms.pt
    ├── users/
    │   ├── list.pt
    │   └── detail.pt
    └── orders/
        └── list.pt
```

This organization avoids a `templates/` folder containing hundreds of unstructured files.

# 71. Naming macros

Prefer names describing a **presentation responsibility**:

```text
layout
admin_layout
user_card
pagination
flash_messages
form_field
modal
```

Avoid:

```text
macro1
template
thing
common2
```

# 72. When to create a macro?

Create a macro when:

- an HTML structure is genuinely repeated;
- it has a component identity;
- it requires a few customization points;
- copy-pasting becomes a source of divergence.

Do not create a macro for three lines used only once "just in case."

# 73. When to create a slot?

Create a slot when the caller needs to customize a **coherent structural zone**.

Good:

```text
layout
├── title
├── head_extra
├── content
└── scripts
```

Less good:

```text
slot_before_first_div
slot_inside_second_span
slot_after_icon
```

An excess of slots often reveals that a macro is trying to become a mini-framework.

# 74. Template contract

Treat the rendering context as an interface.

Example:

```text
users/list.pt

Entrées :
- title: str
- rows: Sequence[UserRow]
- can_create: bool
- create_url: str | None
```

This documentation can be kept near the view or in the Python module.

# 75. Python-side context typing

The contract can be formalized with `TypedDict`:

```python
from typing import TypedDict


class UsersTemplateContext(TypedDict):
    title: str
    rows: list[UserRow]
    can_create: bool
    create_url: str | None
```

Then:

```python
def build_context(...) -> UsersTemplateContext:
    return {
        "title": "Utilisateurs",
        "rows": rows,
        "can_create": can_create,
        "create_url": create_url,
    }
```

Even if the template itself isn't statically typed, the Python boundary becomes clearer.

# 76. Immutable view model

An immutable view model reduces side effects:

```python
@dataclass(frozen=True, slots=True)
class ProductCard:
    name: str
    url: str
    price_label: str
    available: bool
```

The template reads data without modifying it.

# 77. Performance

Chameleon compiles templates into Python code, which explains its positioning as a fast template engine.

However, page performance often depends more on:

- SQL queries;
- network calls;
- external services;
- repeated calculations;
- the number of objects;
- the caching strategy.

Optimizing a TAL expression by a few microseconds is pointless if the view makes a hundred SQL queries.

# 78. Auto-reload in development

A development environment can reload templates when files change.

In production, it's generally preferable to:

- avoid unnecessary file checks;
- compile/cache according to the engine's capabilities;
- deploy deterministic artifacts.

Do not blindly transpose development options to production.

# 79. Templates as versioned code

A `.pt` file must be:

- versioned with Git;
- reviewed in code reviews;
- formatted consistently;
- tested;
- analyzed as part of the software.

It is not a mere "presentation file" or secondary artifact.

# 80. Code review of a template

Useful questions:

```text
La donnée est-elle échappée ?
La logique est-elle seulement de présentation ?
La vue pourrait-elle préparer cette valeur ?
La macro a-t-elle trop de dépendances implicites ?
Le nom du slot est-il clair ?
Une condition reflète-t-elle une permission réelle ?
Le template peut-il provoquer un effet de bord ?
Le rendu vide est-il prévu ?
Les traductions sont-elles correctement paramétrées ?
```

# 81. Anti-pattern: authorization only in the template

Bad:

```html
<a tal:condition="user.is_admin" href="/admin/delete/42">
  Supprimer
</a>
```

Hiding a button is **not** a sufficient authorization measure.

The backend must still verify the permission during the request:

```text
UI conditionnelle ≠ contrôle d'accès
```

The template improves the interface; it never replaces server-side authorization.

# 82. Anti-pattern: direct access to sensitive parameters

Avoid scattering:

```html
request.params['foo']
request.cookies['bar']
request.registry.settings['secret']
```

through templates.

Prefer:

```python
return {
    "foo": validated_foo,
}
```

after Python-side validation.

# 83. Anti-pattern: formatting all data in TAL

Fragile example:

```html
<span tal:content="f'{order.total / 100:.2f} €'">
```

For an internationalized application, monetary formatting depends on:

- the locale;
- the currency;
- rounding rules;
- symbol position.

Instead prepare:

```python
price_label = money_formatter.format(order.total, currency="EUR", locale=locale)
```

# 84. Anti-pattern: massive macro

A macro of 800 lines with 25 slots is rarely a healthy abstraction.

Refactoring:

```text
macro géante
   │
   ├── layout
   ├── navigation
   ├── flash messages
   ├── card
   ├── pagination
   └── formulaire
```

Composition is usually more readable than a universal component.

# 85. Migrating an old ZPT to Chameleon

Checklist:

1. identify the current engine;
2. inventory implicit `path:` expressions;
3. check `context`, `request`, `options`, `modules` objects;
4. check macros;
5. check i18n;
6. identify `structure`;
7. test escaping;
8. verify Zope-specific extensions;
9. write render tests before modification;
10. migrate incrementally.

# 86. `options` in Zope vs direct arguments in Chameleon

In classic ZPT, additional values have historically been accessible via contexts like `options`.

In Chameleon, arguments passed to the render are injected directly into the template's execution context.

Chameleon example:

```python
template(title="Accueil")
```

Template:

```html
<h1 tal:content="title">Accueil</h1>
```

This difference must be considered during migration.

# 87. Compatibility and extensions

TAL/METAL refer to a language, but implementations have extensions and differences.

Examples of Chameleon-specific features:

- Python expressions by default;
- `import:`;
- `load:`;
- `structure:` as an expression type;
- simple unpacking in certain instructions;
- `tal:switch` / `tal:case`;
- `metal:extend-macro`.

> [!important]
> When writing a template library intended to work across multiple implementations, use the actually common subset or explicitly document the required engine.

# 88. Should you still learn TAL/METAL?

Yes if you work with:

- Zope;
- Plone;
- Pyramid + `pyramid_chameleon`;
- an older application using `.pt` files;
- a Chameleon-based library.

It is not necessary to choose TAL for a new project solely because the language exists.

The choice of a templating engine should take into account:

- the ecosystem;
- maintenance;
- skills;
- i18n;
- existing tools;
- the amount of templates to preserve.

# 89. Recommended Learning Method

Learn in this order:

```text
1. tal:content
2. tal:condition
3. tal:repeat
4. tal:attributes
5. tal:define
6. tal:replace / omit-tag
7. TALES
8. METAL macros
9. slots
10. i18n
11. intégration framework
12. sécurité et tests
```

Starting directly with nested macros hides the basic concepts.

# 90. Exercise 1 — User List

Data:

```python
users = [
    {"name": "Ada", "active": True},
    {"name": "Grace", "active": False},
]
```

Goal: produce a list where:

- each user is rendered with `tal:repeat`;
- the name is inserted with `tal:content`;
- a badge appears only if the user is active.

Possible solution:

```html
<ul>
  <li tal:repeat="user users">
    <span tal:content="user['name']">Nom</span>
    <strong tal:condition="user['active']">Actif</strong>
  </li>
</ul>
```

# 91. Exercise 2 — Dynamic Attributes

Data:

```python
users = [
    {"id": 1, "name": "Ada"},
    {"id": 2, "name": "Grace"},
]
```

Create links:

```text
/users/1
/users/2
```

Solution:

```html
<ul>
  <li tal:repeat="user users">
    <a tal:attributes="href string:/users/${user['id']}"
       tal:content="user['name']">
      Profil
    </a>
  </li>
</ul>
```

# 92. Exercise 3 — METAL Layout

Create:

```text
layout.pt
home.pt
```

The layout must expose:

- `title`;
- `content`.

`home.pt` must fill both slots.

Goal: understand that METAL reuses a **structure**, while TAL produces dynamic content.

# 93. Exercise 4 — XSS

Data:

```python
comment = "<img src=x onerror=alert(1)>"
```

Compare:

```html
<p tal:content="comment"></p>
```

and:

```html
<p tal:content="structure: comment"></p>
```

Observe the generated HTML and explain why the second form is dangerous.

# 94. Exercise 5 — Refactoring

Initial template:

```html
<div tal:condition="user and user.enabled and user.role == 'admin' and settings.get('admin_enabled')">
  <a href="/admin">Administration</a>
</div>
```

Refactor by preparing:

```python
can_access_admin
```

on the Python side.

Then simplify the template:

```html
<div tal:condition="can_access_admin">
  <a href="/admin">Administration</a>
</div>
```

# 95. Guided Project — Catalog Page

Goal: build a page containing:

- a METAL layout;
- a title;
- a list of products;
- an empty state;
- a product card;
- a dynamic URL;
- a price prepared on the Python side;
- a CSS class based on availability.

View model:

```python
@dataclass(frozen=True, slots=True)
class ProductRow:
    name: str
    url: str
    price_label: str
    css_class: str
    available: bool
```

View:

```python
@view_config(route_name="catalog", renderer="templates/catalog.pt")
def catalog(request):
    products = product_service.list_visible_products(request.user)

    rows = [
        ProductRow(
            name=p.name,
            url=request.route_url("product", id=p.id),
            price_label=format_price(p.price),
            css_class="available" if p.available else "unavailable",
            available=p.available,
        )
        for p in products
    ]

    return {
        "rows": rows,
    }
```

Template:

```html
<html metal:use-macro="layout.macros.layout">
  <title metal:fill-slot="title">Catalogue</title>

  <main metal:fill-slot="content">
    <h1>Catalogue</h1>

    <div tal:condition="rows">
      <article tal:repeat="row rows"
               tal:attributes="class row.css_class">
        <h2>
          <a tal:attributes="href row.url"
             tal:content="row.name">
            Produit
          </a>
        </h2>

        <p tal:content="row.price_label">10,00 €</p>

        <p tal:condition="row.available">Disponible</p>
        <p tal:condition="not row.available">Indisponible</p>
      </article>
    </div>

    <p tal:condition="not rows">
      Aucun produit disponible.
    </p>
  </main>
</html>
```

This architecture keeps responsibilities clear.

# 96. Production Checklist

Before delivering a set of TAL/METAL templates:

- [ ] all user data is escaped;
- [ ] every use of `structure` is justified;
- [ ] permissions are controlled on the server side;
- [ ] templates do not make database queries;
- [ ] templates do not trigger side effects;
- [ ] macros have limited responsibilities;
- [ ] slots are clearly named;
- [ ] empty states are handled;
- [ ] main errors are tested;
- [ ] translations do not use fragile concatenation;
- [ ] templates are versioned and reviewed;
- [ ] the rendering context is documented.

# 97. Summary

```text
TAL
├── define      → variables
├── condition   → condition
├── repeat      → boucle
├── content     → remplacer le contenu
├── replace     → remplacer l'élément
├── attributes  → attributs dynamiques
├── omit-tag    → retirer la balise
└── on-error    → fallback de rendu

TALES
├── python
├── string
├── exists
├── not
├── import      → Chameleon
├── load        → Chameleon
└── structure   → HTML explicitement sûr

METAL
├── define-macro
├── use-macro
├── define-slot
├── fill-slot
└── extend-macro → Chameleon
```

Key principle to remember:

> **Python prepares the data and applies business rules; TAL adapts the HTML; TALES evaluates small presentation expressions; METAL composes reusable structures.**

# 98. Sources and Documentation

Preferred reference documentation:

- Chameleon — *Language Reference*: <https://chameleon.readthedocs.io/en/latest/reference.html>
- Chameleon on PyPI: <https://pypi.org/project/Chameleon/>
- Zope — current documentation: <https://zope.readthedocs.io/en/latest/>
- Zope Page Templates Reference: <https://zope.readthedocs.io/en/latest/zopebook/AppendixC.html>
- Pyramid Chameleon: <https://docs.pylonsproject.org/projects/pyramid-chameleon/en/latest/>
- Pyramid: <https://docs.pylonsproject.org/projects/pyramid/en/latest/>

> [!note]
> This course prioritizes the **modern Chameleon syntax** when a difference exists. For a historical Zope application, check `path:` expressions and ZPT-specific context conventions before modifying existing templates.
