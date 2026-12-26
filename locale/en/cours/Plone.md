---
schema_version: 1
uid: 01M4697ETZ3ETTAGE22VY9P34C
titre: Plone 6.2
aliases:
- Plone
- Plone 6
- Plone 6.2
- Classic UI
- Dexterity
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
- plone
- cms
- deploiement
resume: 'Comprehensive course on Plone 6.2: architecture (Zope, ZODB, ZCA, CMF), installation with Cookieplone, pip, or containers, distributions, administration and operations, Dexterity content types, behaviors, vocabularies, catalog, workflows, and security, plone.api, GenericSetup, and migration steps, Classic UI (views, templates, viewlets, portlets, Barceloneta theme and Diazo, TinyMCE 8), REST API and Volto, deployment, cache, 6.0 → 6.2 updates, and native namespaces, practical exercises.'
niveau: avance
prerequis:
- '[[Python]]'
- '[[HTTP]]'
- '[[HTML]]'
- '[[Tal et Metal]]'
- '[[Plone pyproject tooling]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-10-05
date_modification: 2026-12-19
date_verification: 2026-10-05
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M4697ETZ2DTFPXXZ3Z09SZ8T
empreinte_source: 103cf380a812dd932080d7c9ca4a48e3
---

# Plone 6.2

> [!abstract] Objective
> Understand what Plone really is (Zope, ZODB, component architecture, CMF), install and operate a 6.2 instance with current tools (Cookieplone, uv, pip, and `cookiecutter-zope-instance`, containers), administer a site (content, workflows, permissions, configuration), and then develop it: Dexterity content types, behaviors, vocabularies, catalog, events, `plone.api`, GenericSetup, and migration steps, Classic UI (views, templates, viewlets, portlets, Barceloneta theme and Diazo, TinyMCE 8), REST API and Volto, deployment and caching, updates up to 6.2, and migration to native namespaces.

See also: [[Plone pyproject tooling]], [[ZC.Buildout]], [[Tal et Metal]], [[Python]], [[HTTP]], [[Docker]], [[Internationalisation]], [[Pyramid]], [[SEO]].

> [!info] Reference Versions
> As of October 5, 2026, the stable branch of Plone is the **6.2** series: Plone **6.2.0** was released on May 19, 2026, 6.2.1 on June 26, 2026, and **6.2.2** on September 10, 2026. Plone 6.2 runs on **Python 3.10 to 3.14** and **Zope 6**, includes **plone.restapi 10**, **TinyMCE 8** for Classic UI, and is used with **Volto 19**. The project generator is **Cookieplone 2.0**, the reference Python tooling is **uv** (pip and Buildout 5 remain supported). Plone 6.0 and 6.1 benefit from security support until the end of 2027. The concepts covered in this course remain valid beyond these version numbers.

> [!tip] Connection with Other Courses
> The assembly of a project with `pyproject.toml`, `mxdev`, `cookiecutter-zope-instance`, and a `Makefile` is covered in detail in [[Plone pyproject tooling]]; the old assembly tool is covered in [[ZC.Buildout]]; the template language is covered in [[Tal et Metal]]. This course assumes prior knowledge of these topics and refers to them rather than repeating them.

## Objectives

By the end of this course, we should be able to:

- explain the Plone stack (Python, ZODB, Zope, ZCA, CMF, Plone, REST API, frontends) and position each package;
- choose between Classic UI and Volto with informed decision-making;
- install Plone 6.2 with Cookieplone, with pip alone, or in containers, and create a site from a distribution;
- operate an instance: start-up, debug console, accounts, logs, backups, pack, export and import;
- administer a site: content types, workflows and sharing, users and groups, configuration panels, content rules;
- create an add-on module and declare components in ZCML and GenericSetup profiles;
- model Dexterity content types with schemas, fields, directives, behaviors, vocabularies, and relationships;
- index and query the catalog, react to events, store annotations;
- write DCWorkflow-based workflows and reason about permissions and roles;
- use `plone.api`, test with `plone.app.testing` and `pytest-plone`, and internationalize;
- build the Classic UI interface: views, templates, layers, viewlets, portlets, static resources, theme, images, TinyMCE, CSRF protection;
- consume the REST API and understand Volto's role;
- deploy in production with reverse proxy, HTTP caching, ZEO or RelStorage, and plan a 6.x update, including migration to native namespaces in 6.2.

# Course Outline

**Part I — Understanding Plone**

1. What is Plone?
2. History and versions
3. The technical stack: Python, ZODB, Zope, ZCA, CMF, Plone
4. Core concepts: traversal, acquisition, schemas, components
5. Two interfaces: Classic UI and Volto
6. Package and distribution mapping

**Part II — Install and Operate**

7. Hardware and software prerequisites
8. Installing with Cookieplone
9. Installing with pip and `cookiecutter-zope-instance`
10. Installing in containers
11. Creating a site: distributions
12. Starting, stopping, and debugging
13. Installing add-ons
14. Zope accounts and emergency account
15. Daily use of ZODB: storages, blobs, pack, backup
16. Exporting and importing a site

**Part III — Using and administering a site**

17. Classic UI tour
18. Content types included
19. Workflows, states, and sharing
20. Users, groups, roles, and permissions
21. Site configuration and registry
22. Content rules, history, locks, working copies, redirects
23. Core modules: multilingualism, comments, working copies, cache

**Part IV — Developing the backend**

24. Creating an add-on
25. Component architecture and ZCML
26. GenericSetup: profiles, import steps, migration steps
27. Dexterity content types and FTIs
28. Schemas, fields, and form directives
29. Behaviors
30. Vocabularies
31. Widgets and forms `z3c.form`
32. Relations
33. Catalog and indexing
34. Events and subscribers
35. Annotations
36. Configuration registry and configuration panels
37. Security: permissions, roles, DCWorkflow workflows
38. `plone.api`
39. Email, logging, maintenance scripts
40. Tests: `plone.app.testing` and `pytest-plone`
41. Internationalization

**Part V — Classic UI**

42. Views
43. Templates and global variables
44. Layers
45. Viewlets
46. Portlets
47. Static resources, Mockup, and Module Federation
48. Theme: TTW settings, Barceloneta add-on, Diazo, color modes
49. Icons and adaptive images
50. TinyMCE 8
51. CSRF protection

**Part VI — REST API and Volto**

52. `plone.restapi`
53. Volto overview

**Part VII — Production**

54. Components of a deployment
55. HTTP cache and `plone.app.caching`
56. Containers and orchestration
57. Performance settings
58. Updating Plone: strategies and guides for 6.0, 6.1, 6.2
59. Native namespaces and Python tooling in 6.2

**Part VIII — Hands-on exercises**

60. TP1 — A Classic UI site with Cookieplone
61. TP2 — An add-on and a "Conference" content type
62. TP3 — A behavior, a vocabulary, a configuration panel
63. TP4 — A view, a viewlet, and a theme
64. TP5 — A custom workflow
65. TP6 — A migration step
66. TP7 — Consuming the REST API
67. TP8 — Deploying with Docker Compose and Varnish
68. TP9 — Migrating a 6.1 project to 6.2
69. Common errors
70. Reference commands
71. Key takeaways
72. References

# Part I — Understanding Plone

# 1. What is Plone?

Plone is an open source content management system (CMS) written in Python, first released on October 4, 2001, and maintained by the Plone Foundation under the GPL license. Three features distinguish it from mainstream CMS platforms:

- **Security is in the architecture**: Each object carries its permissions, inherited or local, verified by the application server at every access, rather than by an added application layer;
- **Content is an object tree**: Persisted in an object database (ZODB), making hierarchical sites, section-based permissions, and heterogeneous content natural;
- **Everything is a component**: Views, forms, behaviors, utilities are registered in a component architecture and can be replaced without modifying the original code.

Plone targets organizations that need publication workflows, fine-grained permissions, multilingualism, and accessibility (WCAG 2.1 AA): government agencies, universities, NGOs, intranets. It also serves as a framework for building CMS-type applications, and since Plone 5.2, as a "headless" server through its REST API.

Plone 6 is available in three forms:

- a full server-side rendered CMS (**Classic UI**);
- a CMS with a React frontend (**Volto**) backed by the same Python server via the REST API;
- a content server without interface, consumed by a custom frontend.

# 2. History and versions

| Version | Release | Python | Zope | Marker |
|---|---|---|---|---|
| 2.x, 3.x | 2004 – 2008 | 2.4 – 2.6 | 2.8 – 2.10 | Archetypes, CMF, GenericSetup (3.0) |
| 4.x | 2010 – 2013 | 2.6 / 2.7 | 2.13 | Dexterity in the core (4.3), Diazo, theme editor |
| 5.0 | September 2015 | 2.7 | 2.13 | Barceloneta responsive, toolbar, Dexterity by default, registry, `plone.api` |
| 5.1 | March 2018 | 2.7 | 2.13 | bundles, optimized indexing, HiDPI |
| 5.2 | July 2019 | 2.7 and 3.6 – 3.8 | 4 | Python 3, WSGI, `plone.restapi` in the core |
| 6.0 | December 2022 | 3.8 – 3.11 | 5 | Volto, Bootstrap 5, end of Archetypes, Dexterity root, pip |
| 6.1 | February 2025 | 3.10 – 3.13 | 5 | distributions, TinyMCE 7, core modules |
| 6.2 | May 2026 | 3.10 – 3.14 | 6 | native namespaces, TinyMCE 8, separation of Classic UI / core, Volto 19 |

Plone follows semantic versioning: a major version may break extensions, a minor version adds features without breaking changes, and a patch version only fixes bugs. The support policy promises security fixes for five years after a major version, hence the end date of 2027 for 6.0 and 6.1. The Plone 7 roadmap announces a clear separation between the core (`Products.CMFPlone`) and Classic UI (`plone.classicui`), already started in 6.2.

# 3. The technical stack

Plone is the top layer of a six-layer stack. Knowing these layers avoids most confusion.

```text
Volto (React, Node.js)            Classic UI (ZPT, Mockup, Bootstrap 5)
        │ HTTP/JSON                         │ HTML
        ▼                                   ▼
plone.restapi ──────────────┐   plone.app.layout, plonetheme.barceloneta
                            ▼
                     Plone (Products.CMFPlone, plone.*, plone.app.*)
                            │
                     plone.base (contrats, interfaces, utilitaires)
                            │
                     CMF (Products.CMFCore, DCWorkflow, GenericSetup)
                            │
                     Zope (ZPublisher, AccessControl, ZCA, Chameleon)
                            │
                     ZODB (FileStorage, ZEO, RelStorage, blobs)
                            │
                     Python 3.10 – 3.14
```

## 3.1 Python

The server is a single, multi-threaded Python process (Waitress by default), served via WSGI since Plone 5.2. All logic, from routing to rendering, is plain Python: a `pdb` debugger works everywhere.

## 3.2 The ZODB

The **Zope Object Database** persists Python objects directly, without an ORM or relational schema: an instance of a class inheriting from `persistent.Persistent` is saved as-is, including attributes, via serialization (`pickle`). Its properties:

- **transparency**: transactions start with the request and commit with the response; no explicit `save()` in a view;
- **ACID** with multi-version concurrency control (MVCC); a write conflict causes a `ConflictError`, and Zope retries the request;
- the `undo` operation and revision history, until the database is packed;
- **storages**: interchangeable: `FileStorage` (a `Data.fs` file, single process), **ZEO** (shared storage server for multiple Zope clients), **RelStorage** (PostgreSQL, MySQL, Oracle as underlying storage, widely used in containers);
- **blobs**: binary files (images, documents) are stored outside the `Data.fs`, in a `blobstorage` directory.

The counterpart of the ZODB is the **catalogue** (`portal_catalog`, a `ZCatalog`): indexes and metadata columns that allow finding objects without loading them ("without waking up the objects").

## 3.3 Zope

Zope is the application server: it publishes ZODB objects over HTTP (**ZPublisher**), checks security on every attribute access (**AccessControl**), provides templates (**Chameleon** via `zope.pagetemplate`), the administration interface (**ZMI**), and, most importantly, the component architecture.

## 3.4 The Zope Component Architecture (ZCA)

The ZCA is a component-based programming framework based on four design patterns:

| Concept | Role | Reason |
|---|---|---|
| **Interface** | Abstract contract (`zope.interface.Interface`); a class "provides" an interface, an object "implements" | interface / protocol, marker |
| **Adapter** | Implementation of an interface for one or more objects of other interfaces; `IFoo(obj)` searches for the adapter | adapter, abstract factory |
| **Utility** | Singleton or factory registered under an interface and optionally a name | service registry |
| **Events and subscribers** | `zope.event.notify(evt)` calls all registered subscribers for the event's interface | publish/subscribe |

Registrations are done in Python or, most often, in **ZCML**, an XML dialect (`configure.zcml`). There are two levels of registration: the **global** registry, built at startup from ZCML, and a **local** registry per Plone site, persistent, checked first during traversal. Views, viewlets, portlets, behaviors, vocabularies, and configuration panels are merely named components.

## 3.5 CMF

The **Content Management Framework** adds to Zope the building blocks of a CMS: site tools (`portal_types`, `portal_workflow`, `portal_catalog`, `portal_setup`), Dublin Core metadata, **DCWorkflow** (state machine), **GenericSetup** (declarative XML configuration).

## 3.6 Plone

Plone assembles all of this into a finished product: Dexterity content types, forms, configuration registry, theme, REST API, editing interface. Since Plone 6, the `plone.base` package serves as the boundary between the application server and Plone core; `Products.CMFPlone` is the package "where everything converges"; the meta-package `Plone` pulls everything together, including the stack.

# 4. Fundamental Concepts

## 4.1 Traversal

**Traversal** is the resolution of a URL into an object: Zope starts from the root and descends the tree segment by segment (`/Plone/actualites/mon-article`), each container providing the next. The last segment may designate a **view**; the `@@` prefix forces a view search rather than a content object with the same name (`/mon-article/@@edit`). Without an explicit view, the default view of the type is rendered. In code, `context.restrictedTraverse("path")` applies security checks; `unrestrictedTraverse` bypasses them, at the developer's responsibility.

## 4.2 Acquisition

**Acquisition** allows an object to "acquire" attributes from its parents: if `A` contains `B` and `A` has an attribute `x`, then `B.x` returns `A.x`. This is how `context.portal_catalog` works from any depth. Two survival rules:

- `aq_inner(obj)` and `aq_parent(obj)` give the true container parent; `aq_base(obj)` strips all wrapping to test the actual existence of an attribute: `getattr(aq_base(obj), "x", None)`;
- never store an acquired object in a view attribute without `aq_inner`, or risk corrupting its acquisition chain.

Tools are preferably obtained via `plone.api.portal.get_tool("portal_catalog")` or utilities, which are more explicit than implicit acquisition.

## 4.3 Schema-driven Content

A content type is described by a **schema** `zope.schema`: an interface whose attributes are **fields** (`TextLine`, `RichText`, `Choice`, `RelationList`…). The schema generates add and edit forms, serializes to the REST API, validates values. **Directives** (`plone.autoform`, `plone.supermodel`) add presentation information (widget, order, fieldset, permissions).

## 4.4 Components Everywhere

View = multiple adapter of `(context, request)` named. Viewlet = adapter of `(context, request, view, manager)`. Behavior = dynamically provided interface by the object plus optional adapter. Vocabulary = named utility. Understanding "which component, for which interfaces, under which name, on which layer" solves 90% of customization questions.

# 5. Two Interfaces: Classic UI and Volto

| Criterion | Classic UI | Volto |
|---|---|---|
| Rendering | Server-side, ZPT/Chameleon templates within the Python process | Single-page React application with server-side rendering via Node.js and hydration |
| Editing | TinyMCE (WYSIWYG), portlets for side blocks | Block-based **editor** (text, image, listing, grids…) |
| Body Storage | HTML (`RichText`) | JSON (blocks) |
| Hosting | Single process | Two processes (Python 8080 + Node 3000), with a proxy in front |
| Skills Required | Python, ZPT, Bootstrap 5, Mockup | React, TypeScript, pnpm, and Python for the backend |
| Theme | SCSS Barceloneta, Diazo | Volto Light Theme, React components |
| User Documentation | Plone 5 manual still valid | Volto manual under construction |
| Migration | Classic → Volto possible | Volto → Classic impossible |

Classic UI is the right choice for an existing site, a Python team, simple hosting, or legacy extensions (forms, portlets, Diazo themes). Volto is ideal for a new, content-rich editorial site with complex layouts. Both rely on the same backend, types, workflows, and permissions.

# 6. Package and Distribution Mapping

Plone consists of over 200 Python packages. A three-tier mental model:

- **Above `Products.CMFPlone`**: APIs (`plone.api`, `plone.restapi`), migration (`plone.app.upgrade`), **distributions** (`plone.distribution`, `plone.volto`, `plone.classicui`), export-import (`plone.exportimport`), and **core modules** (`plone.app.multilingual`, `plone.app.discussion`, `plone.app.iterate`, `plone.app.caching`, `Products.CMFPlacefulWorkflow`). The meta-package `Plone` depends on all.
- **Between `Products.CMFPlone` and `plone.base`**: Functional core (`plone.app.contenttypes`, `plone.app.dexterity`, `plone.app.layout`, `plone.app.registry`, `plone.app.z3cform`, `plone.app.theming`, `plone.staticresources`, `plonetheme.barceloneta`, `plone.protect`…).
- **Below `plone.base`**: Generic Plone libraries (`plone.dexterity`, `plone.behavior`, `plone.registry`, `plone.supermodel`, `plone.autoform`, `plone.scale`…), Zope/CMF ecosystem, and third-party libraries (Chameleon, lxml, Pillow, waitress…).

Practical consequence for choosing project dependencies:

| You want… | Depend on… |
|---|---|
| Full Plone, "batteries included," both distributions | `Plone` |
| A Volto-only site | `plone.volto` (+ `plone.restapi`, `plone.api`) |
| A Classic UI-only site | `plone.classicui` (+ `plone.app.caching`, `plone.app.upgrade`…) |
| The bare core, without distribution or core modules | `Products.CMFPlone` |

A **distribution** (since 6.1) is a package that describes a ready-to-use site: GenericSetup profiles to apply, example content, and a site creation form. The two provided distributions are `default` (Volto) and `classic` (Classic UI). The `ALLOWED_DISTRIBUTIONS=classic` variable restricts the available choices when creating a site.

# Part II — Install and Operate

# 7. Hardware and Software Prerequisites

**Hardware** (order of magnitude from official documentation):

- Backend and Classic UI: 256 MB RAM minimum for installation, 2 GB recommended per site in production;
- Volto frontend: 2 GB RAM minimum to build the bundle;
- Disk: 512 MB minimum, 40 GB recommended (ZODB and blobs grow with history).

**Software**:

- a UNIX system (Linux, macOS, WSL under Windows); Windows alone is not recommended due to the lack of `make`;
- **uv** (Python and package installation): `curl -LsSf https://astral.sh/uv/install.sh | sh`;
- **GNU make** and **git**;
- for Volto only: **nvm**, **Node.js** LTS, **corepack** to obtain **pnpm**;
- no system `-dev` packages are needed for Plone 6.2's 16 C extensions: manylinux wheels exist for Python 3.10 to 3.14. If `make install` fails on Pillow, install `zlib1g-dev libjpeg8-dev` (Debian/Ubuntu) or `zlib libjpeg` (Homebrew).

> [!warning] Never `root`
> Create a dedicated user (`plone`) to install and run the instance. The entire stack works without privileges.

Supported browsers for Classic UI: those of Bootstrap 5.3 (Chrome and Firefox ≥ 60, Safari and iOS ≥ 12, no Internet Explorer).

# 8. Install with Cookieplone

Cookieplone is the recommended project generator since Volto 18 and Plone 6.1. It produces a **mono-repo** `backend/` (+ `frontend/` for Volto) with `Makefile`, CI configuration, Docker images, and optionally Ansible and a documentation scaffold.

```bash
uvx cookieplone project
```

Questions asked, in order: title, description, repository slug, URL, author, Python package name (`project.title`), pre-release versions or not, Plone version (`6.2.0`), **"Use Volto as frontend" (answer `No` for Classic UI)**, Volto version, Volto add-on name, language, GitHub/GitLab organization, container registry, persistent storage (RelStorage + PostgreSQL recommended, ZEO, or local FileStorage), cache server, Ansible, GitHub Action deployment, documentation scaffold. Command-line options avoid prompts; the slug must not reuse a core package name.

Then:

```bash
cd project-title
make install          # backend (uv sync + cookiecutter-zope-instance + création du site) et frontend
make backend-start    # http://localhost:8080/Plone  (admin / admin)
make frontend-start   # Volto seulement, dans un second terminal : http://localhost:3000
```

The startup log ends with `Ready to handle requests` followed by `Serving on http://127.0.0.1:8080`. In Classic UI, it also shows the line `🐎 This Python uses horse-with-no-namespace…`: see §59.

Structure of the generated backend:

```text
backend/
├── Makefile              # install, start, console, test, format, lint, i18n, build-image…
├── pyproject.toml        # dépendances du projet (uv), outils de qualité
├── instance.yaml         # contexte pour cookiecutter-zope-instance (port, zcml_package_includes…)
├── mx.ini                # sources git des paquets en développement (mxdev)
├── constraints.txt / requirements.txt
├── src/project/title/    # le module complémentaire du projet (politique de site)
│   ├── configure.zcml, dependencies.zcml, permissions.zcml
│   ├── profiles/default/  (metadata.xml, registry/, types/, workflows/…)
│   ├── upgrades/, setuphandlers.py, interfaces.py, testing.py
│   └── locales/
├── instance/             # généré, non versionné : etc/zope.conf, etc/zope.ini, var/
└── scripts/ (create_site.py, …)
```

Useful `make` targets for daily use (reference "Cookieplone make commands"):

| Target | Effect |
|---|---|
| `install` | `backend-install` + `frontend-install` |
| `backend-install` | creates the venv, installs, then `backend-create-site` |
| `backend-build` | reinstalls the backend (`uv sync` + generation of `instance/`) without recreating the site |
| `backend-create-site` | creates a site with default content |
| `backend-update-example-content` | exports site content to the distribution's content directory |
| `backend-start` / `frontend-start` | starts in foreground on 8080 / 3000 |
| `-C backend console` | `zconsole debug` console |
| `format`, `lint`, `check` | code quality (Ruff, etc.) |
| `i18n` | updates translation catalogs |
| `test`, `backend-test`, `frontend-test` | unit tests |
| `acceptance-*`, `ci-acceptance-test` | acceptance tests (Playwright/Cypress for Volto) |
| `build-images` | Docker backend and frontend images |
| `-C devops help` | deployment targets (Ansible, GitHub Actions, secrets) |

# 9. Install with pip and `cookiecutter-zope-instance`

For a minimal Classic UI backend without tooling, or to understand what Cookieplone automates:

```bash
mkdir -p ~/projets/plone && cd ~/projets/plone
python3 -m venv venv
venv/bin/pip install -c https://dist.plone.org/release/6-latest/constraints.txt Plone pipx
```

The **constraints** file published on `dist.plone.org` pins the ~200 versions tested together: never install Plone without it. Then describe the instance in `instance.yaml`:

```yaml
default_context:
  initial_user_name: "admin"
  initial_user_password: "admin"     # jeton robuste en production
  wsgi_listen: "localhost:8080"
  debug_mode: false
  verbose_security: false
  db_storage: "direct"               # FileStorage ; "zeo" ou "relstorage" possibles
  environment: {
    "zope_i18n_compile_mo_files": true,
  }
```

and generate `instance/`:

```bash
venv/bin/pipx run cookiecutter -f --no-input --config-file instance.yaml gh:plone/cookiecutter-zope-instance
venv/bin/runwsgi -v instance/etc/zope.ini     # avant-plan
```

At `http://localhost:8080`, the "Create Classic UI Plone site" button creates the site. To develop packages from git, add **mxdev** and a `mx.ini`; to override a core constraint, use `version-overrides` in `[settings]` of `mx.ini`. These mechanisms, the `Makefile`, and the offline bundle for an internet-less server are detailed in [[Plone pyproject tooling]].

> [!note] Buildout
> `zc.buildout` is still supported for Classic UI (not for Volto), version **5** for Plone 6.2 due to native namespaces (§59). `plone.recipe.zope2instance` serves as the equivalent of `cookiecutter-zope-instance`. See [[ZC.Buildout]].

# 10. Install in Containers

Official OCI-compliant images embed Plone and its prerequisites:

```bash
docker run --name plone6-backend -e SITE=Plone -d -p 8080:8080 plone/plone-backend:6.2
docker run --name plone6-frontend --link plone6-backend:backend \
  -e RAZZLE_DEV_PROXY_API_PATH=http://backend:8080/Plone -d -p 3000:3000 plone/plone-frontend:latest
```

Most useful environment variables for `plone/plone-backend`:

| Variable | Role |
|---|---|
| `SITE`, `TYPE=classic\|volto`, `PROFILES`, `DELETE_EXISTING` | site creation on first startup (not for production) |
| `ADDONS="pkg==1.0 autre"`, `DEVELOP="/app/src/mon.paquet"`, `PIP_PARAMS` | extension installation on startup (not for production: prefer a derived image) |
| `ZEO_ADDRESS=zeo:8100`, `ZEO_*` | ZEO client |
| `RELSTORAGE_DSN="dbname='plone' user='plone' host='db' password='…'"`, `RELSTORAGE_*` | RelStorage PostgreSQL |
| `ZODB_CACHE_SIZE` (50000), `LISTEN_PORT` (8080), `DEBUG_MODE`, `VERBOSE_SECURITY` | Zope settings |
| `CORS_ALLOW_ORIGIN`, `CORS_*` | CORS for a frontend on another host |

Derived image with configuration fragments:

```dockerfile
FROM plone/plone-backend:6.2
COPY etc/zope.conf.d/*.conf /app/etc/zope.conf.d/
COPY etc/package-includes/*.zcml /app/etc/package-includes/
RUN /app/bin/pip install -c /app/constraints.txt collective.easyform
```

Docker Compose examples in the documentation cover Traefik, nginx, and HAProxy, with ZEO, PostgreSQL, or Varnish. See §56 and [[Docker]].

# 11. Create a Site: Distributions

Since 6.1, the backend's home screen (`http://localhost:8080`) offers to **choose a distribution** (Volto or Classic UI) followed by a form: path ID, title, description, logo, language, timezone, and for some distributions, "create example content." The created site then contains the News and Events folders, content rules, and configured cache.

Without a distribution (project depending only on `Products.CMFPlone`), the historical "advanced" form remains available: empty site, modules to activate manually.

Create your own distribution (§24 for the package):

```xml
<configure xmlns="http://namespaces.zope.org/zope"
           xmlns:plone="http://namespaces.plone.org/plone">
  <include package="plone.distribution" />
  <plone:distribution
      name="intranet"
      title="Intranet d'entreprise"
      description="Site pré-configuré avec les modules maison."
      directory="distributions/intranet"
      post_handler=".handlers.intranet.post_handler"
      />
</configure>
```

The `distributions/intranet/` folder contains `image.png` (1080×768), `profiles.json` (profiles `base` and `content`), `schema.json` (JSON Schema form + uischema, with at least `site_id`, `title`, `description`, `default_language`, `portal_timezone`, `setup_content`), and a `content/` folder generated by `bin/export-distribution instance/etc/zope.conf Plone`. The three hooks `pre_handler(answers)`, `handler(distribution, site, answers)`, and `post_handler(distribution, site, answers)` allow adjusting answers, replacing the default installation, or completing configuration.

# 12. Start, Stop, Debug

| Need | Cookieplone | pip | Buildout |
|---|---|---|---|
| foreground | `make backend-start` | `bin/runwsgi instance/etc/zope.ini` | `bin/instance fg` |
| background service | systemd / container | `runwsgi` under systemd, or `zdaemon` | `bin/instance start` / `stop` |
| Python console with `app` | `make -C backend console` | `bin/zconsole debug instance/etc/zope.conf` | `bin/instance debug` |
| run a script | `zconsole run instance/etc/zope.conf script.py` | same | `bin/instance run script.py` |

In the console, `app` is the Zope root and `app.Plone` is the site. Two common pitfalls of a script run outside a request:

```python
from Testing.makerequest import makerequest
from zope.globalrequest import setRequest
from AccessControl.SecurityManagement import newSecurityManager
from AccessControl.users import system
import transaction

app = makerequest(app)           # fournit une requête aux composants qui en exigent une
setRequest(app.REQUEST)
newSecurityManager(None, system)  # sinon tout accès protégé lève Unauthorized
site = app.Plone
# ... travail ...
transaction.commit()             # rien n'est validé sans commit explicite hors requête
```

Logs are in `instance/var/log/instance.log` and `access.log` (`make log` in some projects). `debug_mode: true` in `instance.yaml` enables template reloading and full traces; `verbose_security: true` explains each permission denial in the log.

# 13. Install Additional Modules

An additional backend module (add-on) is a Python package. Three steps in a Cookieplone or pip project:

1. Declare the dependency in `backend/pyproject.toml`:

```toml
dependencies = [
    "Products.CMFPlone==6.2.0",
    "plone.api",
    "plone.classicui",
    "plone.app.caching",
    "collective.easyform==5.0.0",
]
```

2. Load its ZCML in `backend/instance.yaml`:

```yaml
default_context:
    zcml_package_includes: project_title, collective.easyform
```

   This line is only necessary if the package does not declare the entry point `plone.autoinclude.plugin` (see §24): modern packages load themselves.

3. Rebuild and restart: `make backend-build`, then activate in **Site Configuration ‣ Add-ons** (`/prefs_install_products_form`). Activation applies the module's GenericSetup profile to the site; a module can be loaded into Zope without being activated on a specific site.

From an unpublished git source, add to `mx.ini`:

```ini
[collective.easyform]
url=git@github.com:collective/collective.easyform.git
branch=main
extras=test
```

`make backend-build` clones into `sources/` and installs in editable mode (with uv, a `[tool.uv.sources]` entry is added to `pyproject.toml`). To force the version of a core package: `override-dependencies` under `[tool.uv]`, or `version-overrides` in `mx.ini`; the combination is then no longer tested by the Plone team.

# 14. Zope Accounts and Emergency Account

A **Zope user** lives in the `acl_users` folder at the root, outside any site, with the global Manager role: this is the initial admin account and the emergency account if access is lost. Stopped instance:

```bash
.venv/bin/addzopeuser -c instance/etc/zope.conf admin 'mot-de-passe'     # pip / Cookieplone
bin/instance adduser admin 'mot-de-passe'                                   # Buildout
```

An existing user is not modified ("Created user: None"). Site users, on the other hand, are managed by **PAS** (`Products.PluggableAuthService`) in `Plone/acl_users`: pluggable account sources (ZODB, LDAP via `pas.plugins.ldap`, OIDC via `pas.plugins.oidc` or `authomatic`), see [[LDAP]] and [[OAuth OpenID]].

# 15. Daily ZODB Usage

- **FileStorage**: `instance/var/filestorage/Data.fs` + `Data.fs.index`; blobs in `instance/var/blobstorage/`. Only one process can open it; a lock `Data.fs.lock` indicates it.
- **ZEO**: a `runzeo` server and N Zope clients; allows multiple processes (scaling, parallel scripts with the instance). Shared blobs via common directory or network transfer.
- **RelStorage**: objects stored in PostgreSQL, blobs in database or shared disk; recommended choice by Cookieplone for containers.
- **Pack**: ZODB retains all object revisions; `pack` removes those older than N days and frees space. From ZMI (`Control_Panel/Database`), via `zodbpack`, or via Plone's Maintenance panel (`@@maintenance-controlpanel`, interval in days). **Packing is irreversible: it removes the possibility of `undo`.** Order destructive operations from least to most irreversible, and pack last.
- **Backup**: copying `Data.fs` at runtime is possible (`repozo` makes reliable incremental backups of FileStorage); blobs are backed up with `rsync`; with RelStorage, `pg_dump` and the blobs directory. Test restoration.
- **Cache**: `zodb-cache-size` (objects per connection) and the number of threads are the two basic performance settings (§57).

# 16. Export and Import a Site

`plone.exportimport` (dependency of `plone.distribution`) exports and imports contents, users and groups, relations, translations, comments, and redirects, in a JSON format diffable with blobs alongside each content:

```bash
.venv/bin/plone-exporter [--include-revisions] instance/etc/zope.conf Plone /tmp/export/
.venv/bin/plone-importer instance/etc/zope.conf Plone /tmp/export/
```

Produced directory structure: `content/<UID>/data.json` and blob files, `content/plone_site_root/`, `principals.json`, `relations.json`, `translations.json`, `discussions.json`, `redirects.json`. Since 6.2, the REST services `@export` and `@import` expose the same functionality. For migrating an old site (Plone 4 or 5, Archetypes, Python 2), the tool is `collective.exportimport`, which writes a compatible format.

# Part III — Using and Administering a Site

# 17. Classic UI Tour

- **Toolbar** (left or top): object actions (Contents, View, Edit, Rules, Share), Display menus, Add, State (workflow), Actions (copy, cut, rename, delete, alternative URLs), personal menu (Preferences, Site Setup, Logout).
- **Folder contents** (`/folder_contents`): filterable and sortable table, multiple selection, bulk actions (workflow, keywords, properties, cut-paste, renaming), reorganization by drag-and-drop, column selection, file upload.
- **Navigation**: global tabs generated from the root (configurable dropdown menus), breadcrumb, navigation tree in portlet, site map, instant search.
- **Editing**: tabbed form (Default, Categorization, Dates, Owners, Settings), TinyMCE for rich text, column-based content browser for internal links and images, automatic locking during editing.
- **Site Setup** (`/@@overview-controlpanel`): panels General (Site, Language, Email, Navigation, Actions, Add-ons…), Content (Content Types, Editing, HTML Filtering, Images, TinyMCE, Markup), Users (Users and Groups, Registration), Security, Advanced (Cache, Maintenance, Log, Relations, Theme, Alternative URLs, Zope Management Interface).

Test views of the theme available on any site: `/@@test-rendering`, `/@@test-rendering-cheatsheet` (all Bootstrap components), `/@@test-rendering-icons`.

# 18. Built-in content types

| Type (`portal_type`) | Container? | Usage |
|---|---|---|
| `Document` (Page) | no (Classic) / yes (Volto) | rich text page; in Volto, block-based pages |
| `Folder` (Folder) | yes | hierarchy, default page, list views |
| `News Item` | no | news item with a lead image |
| `Event` | no | dated event, location, recurrence (`plone.app.event`), iCal export |
| `File`, `Image` | no | blobs; automatic image scaling |
| `Link` | no | internal or external link, redirect for anonymous users |
| `Collection` | no | dynamic list by catalog criteria (`plone.app.querystring`) |

Each type has **views** that can be selected (list, summary, table, album, full view), a possible **default page** for a folder, and **behaviors** (§29) that provide Dublin Core fields, navigation exclusion, related items, versioning, table of contents, lead image… The **Content Types** panel allows creating a type in the browser (TTW), adding fields, and exporting its XML model, which makes an excellent prototype before moving to code (§27).

# 19. Workflows, states, and sharing

A **workflow** is a state machine attached to a type: each **state** sets permissions on the object (who sees, who edits), each **transition** moves from one state to another under condition (permission, role, expression). Built-in workflows:

| Workflow | States | Usage |
|---|---|---|
| `simple_publication_workflow` (default) | private → pending → published | review by a Reviewer |
| `one_state_workflow` | published | content always visible |
| `intranet_workflow` | private, internal visible, pending, internal published, external published | intranet |
| `folder_workflow`, `comment_review_workflow`, `plone_workflow` | historical variants | — |

Key points:

- permissions are **recalculated on state change**, not in real time: after modifying a workflow, click **Update security settings** in `portal_workflow` (ZMI) or run `portal_workflow.updateRoleMappings()`;
- publication can be scheduled using **effective** and **expiration** dates;
- **Sharing** (`/@@sharing`) assigns **local roles** (Reader, Editor, Contributor, Reviewer) to users or groups on an object, inherited by children unless blocked;
- `Products.CMFPlacefulWorkflow` (core module) allows workflow policies per subtree.

# 20. Users, Groups, Roles, and Permissions

- **Permissions**: Zope strings ("View", "Modify portal content", "Add portal content", "Review portal content", "Manage portal"…), each associated with a list of roles per object. Extensions declare their own in ZCML (§37).
- **Global roles**: Anonymous, Authenticated, Member, Reader, Contributor, Editor, Reviewer, Site Administrator, Manager, Owner. A Site Administrator manages the site without accessing the ZMI or code.
- **Local roles**: Assigned via sharing on a subtree; `borg.localrole` allows dynamic calculation.
- **Groups**: Administrators, Site Administrators, Reviewers, Authenticated Users, plus your own; roles should preferably be assigned to groups.
- **Panels** Users and Groups, Registration (auto-registration, password by email, email as identifier), Security (field "Use email as identifier", account activation, HTML filtering).

# 21. Site Configuration and Registry

Since Plone 5, all global settings are **registry records** (`plone.registry`), typed by a schema field and named with a prefix (`plone.site_title`, `plone.displayed_types`, `plone.smtp_host`…). Configuration panels are merely forms over these records; the **Configuration Registry** panel (`/portal_registry`) allows searching, modifying, importing, and exporting any record. In code:

```python
from plone import api
api.portal.get_registry_record("plone.displayed_types")
api.portal.set_registry_record("plone.smtp_host", "smtp.example.org")
```

The GenericSetup export (ZMI ‣ `portal_setup` ‣ Export ‣ "Export the configuration registry schemata") produces a `registry.xml` from which you copy useful excerpts into a module profile (§36).

# 22. Content Rules, History, Locking, Workspaces, Redirects

- **Content rules** (`/@@rules-controlpanel`): Automations "when such event (add, modify, transition…), if such conditions (type, state, role…), then such actions (email, copy, move, transition, log)", assignable to a folder with inheritance.
- **History and versions**: `plone.app.versioningbehavior` + `CMFEditions` preserve versions of versioned types (Page, News, Event, Link); History tab with comparison and restoration.
- **Locking**: `plone.locking` places a lock when opening the edit form; an administrator can steal it.
- **Workspaces** (`plone.app.iterate`, core module): "Extract" a copy of published content, modify it privately, then "reintegrate".
- **URL management** (`/@@redirection-controlpanel`): Alternative URLs, automatic redirects on renaming or moving, bulk import.
- **Relations panel** (`/@@inspect-relations`): Inspection and repair of relations and reverse relations.

# 23. Core Modules

Since 6.1, several functions are no longer automatically pulled by `Products.CMFPlone` but by the meta-package `Plone`; a project not depending on `Plone` must declare them:

| Module | Package | Note |
|---|---|---|
| Multilingualism | `plone.app.multilingual` | language folders, translation groups, language negotiation |
| Comments | `plone.app.discussion` | **disabled by default**; enable in add-on modules; the 6.1 migration refuses to proceed if comments exist without the package |
| Workspaces | `plone.app.iterate` | |
| HTTP Cache | `plone.app.caching` | see §55 |
| Placed Workflows | `Products.CMFPlacefulWorkflow` | |
| Migration | `plone.app.upgrade` | essential for `@@plone-upgrade` |

# Part IV — Develop the Backend

# 24. Create an Add-on Module

All durable customizations live in a **Python package**: never write code in the ZMI in production. Two generators:

- **Cookieplone** : `uvx cookieplone backend_addon` (or the `src/project/title` package already created in a project);
- **plonecli** (`bobtemplates.plone`) : `uvx --from plonecli plonecli create addon collective.conference`, then `plonecli add content_type | behavior | view | viewlet | form | vocabulary | controlpanel | theme_barceloneta | mockup_pattern | restapi_service | upgrade_step` (`plonecli -l` lists all).

Anatomy of a modern module (src-layout, `pyproject.toml`, native namespace, see [[Plone pyproject tooling]]):

```text
collective.conference/
├── pyproject.toml
├── src/collective/conference/      # pas de __init__.py dans src/collective/ (PEP 420)
│   ├── __init__.py                 # MessageFactory, logger
│   ├── configure.zcml              # inclut dependencies.zcml, permissions.zcml, sous-dossiers
│   ├── dependencies.zcml           # <include package="plone.app.dexterity" /> etc.
│   ├── permissions.zcml
│   ├── interfaces.py               # couche de navigateur ICollectiveConferenceLayer
│   ├── setuphandlers.py            # post_install, uninstall
│   ├── testing.py                  # couches de test
│   ├── browser/                    # vues, viewlets, static/, overrides/ (z3c.jbot)
│   ├── content/, behaviors/, vocabularies/, controlpanel/, upgrades/
│   ├── profiles/default/           # metadata.xml, types.xml, types/, workflows/, registry/, rolemap.xml, browserlayer.xml, catalog.xml, actions.xml, viewlets.xml
│   ├── profiles/uninstall/
│   └── locales/
└── tests/
```

The `pyproject.toml` must declare the **entry point** that tells Plone to load the package's ZCML, and embed non-Python files:

```toml
[project]
name = "collective.conference"
version = "1.0.0a1"
dependencies = ["Products.CMFPlone", "plone.api", "plone.app.dexterity"]
classifiers = ["Framework :: Plone", "Framework :: Plone :: 6.2", "Framework :: Plone :: Addon"]

[project.entry-points."plone.autoinclude.plugin"]
target = "plone"            # ajouter module = "collective.conference" si le nom diffère du paquet

[tool.setuptools.package-data]
"*" = ["*.zcml", "*.pt", "*.xml", "*.po", "*.mo", "*.css", "*.js", "*.svg", "*.png"]
```

The root `configure.zcml`:

```xml
<configure
    xmlns="http://namespaces.zope.org/zope"
    xmlns:genericsetup="http://namespaces.zope.org/genericsetup"
    xmlns:i18n="http://namespaces.zope.org/i18n"
    i18n_domain="collective.conference">

  <i18n:registerTranslations directory="locales" />
  <include file="dependencies.zcml" />
  <include file="permissions.zcml" />
  <include package=".browser" />
  <include package=".content" />
  <include package=".upgrades" />

  <genericsetup:registerProfile
      name="default"
      title="collective.conference"
      directory="profiles/default"
      description="Installs the collective.conference add-on."
      provides="Products.GenericSetup.interfaces.EXTENSION"
      post_handler=".setuphandlers.post_install"
      />
  <genericsetup:registerProfile
      name="uninstall"
      title="collective.conference (uninstall)"
      directory="profiles/uninstall"
      provides="Products.GenericSetup.interfaces.EXTENSION"
      post_handler=".setuphandlers.uninstall"
      />
  <utility
      factory=".setuphandlers.HiddenProfiles"
      name="collective.conference-hiddenprofiles"
      />
</configure>
```

> [!warning] `includeDependencies` has been removed
> Since Plone 6.0, `z3c.autoinclude` has been replaced by `plone.autoinclude` and the `<includeDependencies package="." />` directive no longer exists: explicitly include the ZCML of packages you depend on in `dependencies.zcml`.

# 25. Component architecture and ZCML

Most common ZCML directives, with their namespaces:

| Directive | Namespace | Registers |
|---|---|---|
| `<adapter factory for provides name />` | `zope` | an adapter or multi-adapter |
| `<utility component\|factory provides name />` | `zope` | a utility (vocabulary, service) |
| `<subscriber for handler />` | `zope` | a subscriber to an event |
| `<interface interface type name />` | `zope` | a named interface (theme layer) |
| `<class class><require permission interface /></class>` | `zope` | class security |
| `<permission id title />` | `zope` | a Zope 3 → Zope 2 permission |
| `<browser:page name for class template permission layer />` | `browser` | a view |
| `<browser:viewlet name manager class template layer permission />` | `browser` | a viewlet |
| `<browser:viewletManager name provides class />` | `browser` | a viewlet manager |
| `<browser:resourceDirectory name directory />` | `browser` | static resources `++resource++` |
| `<plone:behavior name provides factory marker for />` | `plone` | a behavior |
| `<plone:portlet … />`, `<plone:static-resource … />`, `<plone:service … />`, `<plone:distribution … />` | `plone` | portlet, `++plone++` resource, REST service, distribution |
| `<genericsetup:registerProfile />`, `<genericsetup:upgradeSteps />` | `genericsetup` | profiles and migrations |
| `zcml:condition="installed x"` / `"have feature"` | `zcml` | conditional registration |

The same registrations can be written in Python (`provideAdapter`, `provideUtility`) or with decorators `@implementer`, `@adapter`, `@provider`. Search for: `getMultiAdapter((context, request), name="plone_portal_state")`, `getUtility(IRegistry)`, `queryUtility(IVocabularyFactory, name=...)`.

# 26. GenericSetup: profiles, import steps, migration steps

**GenericSetup** describes persistent site configuration in XML files, read by **import steps** (`typeinfo`, `workflow`, `plone.app.registry`, `rolemap`, `browserlayer`, `catalog`, `actions`, `viewlets`, `controlpanel`, `portlets`, `propertiestool`, `componentregistry`, `content`…). A **profile** is a directory of these files, registered in ZCML and applied by `portal_setup`. Activating a module in the control panel applies its `default` profile; deactivating applies `uninstall`.

`profiles/default/metadata.xml` declares the **profile version** and its dependencies:

```xml
<?xml version="1.0" encoding="utf-8"?>
<metadata>
  <version>1000</version>
  <dependencies>
    <dependency>profile-plone.app.dexterity:default</dependency>
  </dependencies>
</metadata>
```

Common files: `types.xml` + `types/*.xml` (FTI), `workflows.xml` + `workflows/<id>/definition.xml`, `registry/*.xml` (multiple files since 5.1), `rolemap.xml` (permissions ↔ roles), `browserlayer.xml`, `catalog.xml` (indexes and columns), `actions.xml`, `viewlets.xml`, `controlpanel.xml`, `portlets.xml`, `tinymce.xml`.

> [!warning] Purge
> Many import steps **purge** what the file does not declare: `catalog.xml` removes missing columns, and `<property name="behaviors">` without `purge="false"` replaces the list. Read the code of a step before applying it to real data.

**Migration steps** (upgrade steps): when the profile moves from 1000 to 1001, the code to execute on existing sites is recorded instead of reinstalling:

```xml
<configure xmlns="http://namespaces.zope.org/zope"
           xmlns:genericsetup="http://namespaces.zope.org/genericsetup">
  <genericsetup:upgradeSteps profile="collective.conference:default" source="1000" destination="1001">
    <genericsetup:upgradeStep
        title="Enable new behaviors"
        handler=".v1001.update_types"
        />
    <genericsetup:upgradeStep
        title="Move talks into the schedule folder"
        handler=".v1001.cleanup_site_structure"
        />
  </genericsetup:upgradeSteps>
</configure>
```

```python
from plone import api
from plone.app.upgrade.utils import loadMigrationProfile
import logging

logger = logging.getLogger(__name__)
PROFILE = "profile-collective.conference:default"

def update_types(setup_tool):
    setup_tool.runImportStepFromProfile(PROFILE, "typeinfo")

def cleanup_site_structure(setup_tool):
    loadMigrationProfile(setup_tool, PROFILE)       # recharge tout le profil
    portal = api.portal.get()
    if "schedule" not in portal:
        api.content.create(container=portal, type="Document", id="schedule", title="Programme")
    target = portal["schedule"]
    for brain in api.content.find(portal_type="talk"):
        if target.absolute_url() in brain.getURL():
            continue
        obj = brain.getObject()
        api.content.move(source=obj, target=target, safe_id=True)
        logger.info("%s déplacé", obj.absolute_url())
```

The Add-ons panel then shows a "Upgrade 1000 → 1001" button; the ZMI (`portal_setup` ‣ Upgrades) allows selecting steps one by one. Import step identifiers are read from `portal_setup/manage_importSteps`. The same mechanism in `plone.app.upgrade` handles Plone's own migrations (`@@plone-upgrade`, §58).

# 27. Dexterity Content Types and FTIs

A type is defined by a **Factory Type Information** in `portal_types`. In a profile: a line in `types.xml` and a file `types/<Name>.xml`:

```xml
<object name="portal_types">
  <object name="talk" meta_type="Dexterity FTI" />
</object>
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<object xmlns:i18n="http://xml.zope.org/namespaces/i18n" meta_type="Dexterity FTI"
        name="talk" i18n:domain="collective.conference">
  <property name="title" i18n:translate="">Conférence</property>
  <property name="description" i18n:translate="">Une intervention du programme</property>
  <property name="icon_expr">string:mic</property>
  <property name="factory">talk</property>
  <property name="add_view_expr">string:${folder_url}/++add++talk</property>
  <property name="link_target"></property>
  <property name="immediate_view">view</property>
  <property name="global_allow">False</property>
  <property name="filter_content_types">True</property>
  <property name="allowed_content_types" />
  <property name="allow_discussion">False</property>
  <property name="default_view">view</property>
  <property name="view_methods">
    <element value="view" />
  </property>
  <property name="default_view_fallback">False</property>
  <property name="add_permission">collective.conference.AddTalk</property>
  <property name="klass">plone.dexterity.content.Item</property>
  <property name="schema">collective.conference.content.talk.ITalk</property>
  <property name="model_source"></property>
  <property name="model_file"></property>
  <property name="behaviors" purge="false">
    <element value="plone.namefromtitle" />
    <element value="plone.dublincore" />
    <element value="plone.relateditems" />
    <element value="plone.versioning" />
    <element value="plone.locking" />
    <element value="plone.textindexer" />
  </property>
  <alias from="(Default)" to="(dynamic view)" />
  <alias from="edit" to="@@edit" />
  <alias from="sharing" to="@@sharing" />
  <alias from="view" to="(selected layout)" />
  <action action_id="view" category="object" condition_expr="" icon_expr="string:toolbar-action/view"
          title="View" url_expr="string:${object_url}" visible="True" i18n:attributes="title">
    <permission value="View" />
  </action>
  <action action_id="edit" category="object"
          condition_expr="not:object/@@plone_lock_info/is_locked_for_current_user|python:True"
          icon_expr="string:toolbar-action/edit" title="Edit" url_expr="string:${object_url}/edit"
          visible="True" i18n:attributes="title">
    <permission value="Modify portal content" />
  </action>
</object>
```

Global properties (Classic UI and Volto): `title`, `description`, `factory`, `add_permission`, `allow_discussion`, `global_allow`, `filter_content_types` / `allowed_content_types`, `behaviors`, `klass`, and **one** of the three schema sources: `schema` (Python path, most common), `model_file` (supermodel XML, e.g., `collective.conference.schema:talk.xml`), `model_source` (inline XML, used by types created in the browser). Classic UI properties: `add_view_expr`, `default_view`, `view_methods`, `immediate_view`, `icon_expr`, `alias`.

The Python schema:

```python
from collective.conference import _
from plone.app.textfield import RichText
from plone.autoform import directives
from plone.namedfile.field import NamedBlobImage
from plone.supermodel import model
from zope import schema
from zope.interface import implementer
from plone.dexterity.content import Item


class ITalk(model.Schema):
    """Une conférence."""

    type_of_talk = schema.Choice(
        title=_("Type of talk"),
        vocabulary="collective.conference.TalkTypes",
        required=True,
    )
    details = RichText(
        title=_("Details"),
        description=_("Description of the talk (max. 2000 characters)"),
        max_length=2000,
        required=True,
    )
    audience = schema.Set(
        title=_("Audience"),
        value_type=schema.Choice(vocabulary="collective.conference.Audiences"),
        required=False,
    )
    directives.widget(audience="z3c.form.browser.checkbox.CheckBoxFieldWidget")

    speaker = schema.TextLine(title=_("Speaker"), required=True)
    email = schema.Email(title=_("Email"), required=True)   # plone.schema fournit Email, URI, JSON
    image = NamedBlobImage(title=_("Image"), required=False)

    model.fieldset("logistics", label=_("Logistics"), fields=["room", "duration"])
    room = schema.Choice(title=_("Room"), vocabulary="collective.conference.Rooms", required=False)
    duration = schema.Int(title=_("Duration (minutes)"), min=5, max=180, default=30)

    directives.read_permission(internal_notes="cmf.ReviewPortalContent")
    directives.write_permission(internal_notes="cmf.ReviewPortalContent")
    internal_notes = schema.Text(title=_("Internal notes"), required=False)


@implementer(ITalk)
class Talk(Item):
    """Classe d'instance ; facultative si klass = plone.dexterity.content.Item."""
```

`Item` and `Container` are the two base classes; `Container` gives a folder type. Types created in the browser (Content Types panel) have the same FTI with `model_source`: "Edit XML Model" shows the supermodel that can be copied into a `model_file` of the package.

# 28. Schemas, Fields, and Form Directives

**Common fields** (`zope.schema`, `plone.schema`, `plone.namedfile.field`, `plone.app.textfield`, `z3c.relationfield.schema`):

| Field | Python Type | Note |
|---|---|---|
| `TextLine`, `Text`, `SourceText` | `str` | single line / multi-line |
| `Bool`, `Int`, `Float`, `Decimal` | | `Bool` must have `required=False` since `zope.schema` 6.1 |
| `Date`, `Datetime`, `Timedelta` | Python `datetime` | not Zope's `DateTime` |
| `Choice` | term value | `vocabulary="name"` or `source=binder` |
| `List`, `Tuple`, `Set`, `Frozenset` | collections | `value_type=Choice(...)` for multi-choice |
| `Dict`, `Object` | | `key_type`, `value_type`, `schema` |
| `URI`, `Id`, `DottedName`, `Password` | `str` | |
| `Email`, `JSON` | `plone.schema` | `JSONField(schema=...)` validates against JSON Schema |
| `RichText` | `RichTextValue` | `.raw`, `.output` (filtered HTML, cached), `default_mime_type`, `output_mime_type="text/x-html-safe"` |
| `NamedBlobFile`, `NamedBlobImage` | blobs | files and images |
| `Relation`, `RelationChoice`, `RelationList` | `RelationValue` | §32 |

Common parameters: `title`, `description`, `required` (true by default), `readonly`, `default`, `defaultFactory`, `missing_value`, `min`/`max`, `min_length`/`max_length`, `constraint` (function); custom validation via `invariant` or exception derived from `schema.ValidationError`.

> [!warning] Never use mutable values in `default`
> `default=[]` or `default=SomeObject()` creates **a single** shared instance for all objects. Use `defaultFactory`.

**Directives** (`plone.autoform.directives` in Python, `form:` and `security:` attributes in supermodel XML):

| Directive | Effect |
|---|---|
| `directives.widget("field", Widget, option=value)` | choose the widget and its options (`pattern_options` in Classic UI, `frontendOptions` for Volto) |
| `directives.mode(field="hidden"|"display"|"input")`, `directives.mode(IEditForm, field="input")` | display mode, optionally per form |
| `directives.omitted("field")`, `directives.no_omit(IEditForm, "field")` | remove a field from forms |
| `directives.order_before(field="other")`, `order_after`, `"*"` | order |
| `model.fieldset("id", label=..., fields=[...])` | tab |
| `directives.read_permission(field="cmf.ManagePortal")`, `write_permission` | permission protection |
| `model.primary("field")` | primary field (file downloaded via `/@@download`) |
| `textindexer.searchable("field")` | full-text indexing (§33) |

Introspection: `zope.schema.getFieldsInOrder(ITalk)`; schema of a type at runtime: `getUtility(IDexterityFTI, name="talk").lookupSchema()` (excluding fields from behaviors).

# 29. Behaviors

A **behavior** attaches a reusable function to a type without modifying its class: additional fields, a logic adapter, a marker for views or subscribers. Most useful built-in behaviors: `plone.basic`, `plone.dublincore`, `plone.categorization`, `plone.publication`, `plone.ownership`, `plone.namefromtitle` / `plone.namefromfilename`, `plone.excludefromnavigation`, `plone.relateditems`, `plone.richtext`, `plone.leadimage`, `plone.versioning`, `plone.locking`, `plone.tableofcontents`, `plone.allowdiscussion`, `plone.constraintypes`, `plone.navigationroot`, `plone.nextprevious*`, `plone.textindexer`, `plone.translatable`, `plone.thumb_icon`, `plone.event*`, and `volto.blocks`, `volto.navtitle`, `volto.preview_image` for Volto.

Activation: Content Types panel ‣ type ‣ Behaviors, or in profile `types/Event.xml` with `<property name="behaviors" purge="false"><element value="collective.conference.featured" /></property>`.

**Schema-only behavior** (fields stored as object attributes):

```python
from plone.autoform.interfaces import IFormFieldProvider
from plone.supermodel import model
from zope import schema
from zope.interface import provider


@provider(IFormFieldProvider)
class IFeatured(model.Schema):
    model.fieldset("settings", label="Settings", fields=["featured"])
    featured = schema.Bool(title="Featured", default=False, required=False)
```

```xml
<plone:behavior
    name="collective.conference.featured"
    title="Featured"
    description="Mark this item as featured"
    provides=".featured.IFeatured"
    />
```

**Behavior with adapter and marker** (logic, calculated values, stored elsewhere):

```python
from plone.autoform.interfaces import IFormFieldProvider
from plone.supermodel import model
from zope import schema
from zope.interface import Attribute, Interface, implementer, provider


@provider(IFormFieldProvider)
class IPrice(model.Schema):
    price_net = schema.Float(title="Price (net)", required=True)
    price_vat = Attribute("VAT")
    price_gross = Attribute("Gross price")


class IPriceMarker(Interface):
    """Marqueur posé sur les objets dont le type active le comportement."""


@implementer(IPrice)
class PriceAdapter:
    def __init__(self, context):
        self.context = context

    @property
    def price_net(self):
        return getattr(self.context, "price_net", 0.0)

    @price_net.setter
    def price_net(self, value):
        self.context.price_net = value

    @property
    def price_vat(self):
        return self.price_net * 0.2

    @property
    def price_gross(self):
        return self.price_net + self.price_vat
```

```xml
<plone:behavior
    name="collective.conference.price"
    title="Price"
    provides=".price.IPrice"
    factory=".price.PriceAdapter"
    marker=".price.IPriceMarker"
    for="plone.dexterity.interfaces.IDexterityContent"
    />
```

Usage: `IPrice(obj).price_gross`. With `factory="plone.behavior.AnnotationStorage"`, fields are stored in annotations (§35) without writing an adapter. A behavior with a factory is **not** provided by the object itself: register views and subscribers on the **marker**.

# 30. Vocabularies

A vocabulary is a list of **terms** `(value, token, title)`: `value` is stored, `token` (ASCII) is used in HTML, `title` is displayed and translatable.

```python
from zope.interface import provider
from zope.schema.interfaces import IVocabularyFactory
from zope.schema.vocabulary import SimpleTerm, SimpleVocabulary


@provider(IVocabularyFactory)
def talk_types(context):
    items = [("talk", "Talk"), ("lightning", "Lightning talk"), ("keynote", "Keynote")]
    return SimpleVocabulary([SimpleTerm(value=v, token=v, title=t) for v, t in items])
```

```xml
<utility component=".vocabularies.talk_types"
         provides="zope.schema.interfaces.IVocabularyFactory"
         name="collective.conference.TalkTypes" />
```

Referenced by name in a `Choice`. Variants: `SimpleVocabulary.fromValues([...])`; **context-dependent source** (`@provider(IContextSourceBinder)`, passed as `source=`) to depend on current content; vocabulary fed from the **registry** (`api.portal.get_registry_record`) for administrator-editable lists; vocabulary via **catalog query**. Built-in vocabularies in `plone.app.vocabularies` cover types, workflows, states, transitions, languages, roles, groups, users, timezones, image scales, permissions, catalog indexes, and `plone.app.vocabularies.Catalog` (content tree) or `CatalogSource(**query)` / `StaticCatalogVocabulary(query)` for relationships. The REST service `@vocabularies/<name>` exposes terms to Volto.

> [!tip] Persistent vocabularies
> For modifiable options (rooms, categories), the Mastering Plone course stores in the registry a `JSONField` of `{"items": [{"token": ..., "titles": {"fr": ..., "en": ...}}]}`: the `token` stored in content never changes, only the title evolves.

# 31. Widgets and forms `z3c.form`

Plone builds its forms with `z3c.form`, integrated by `plone.z3cform` and `plone.app.z3cform` (Bootstrap 5 widgets, Mockup patterns), and organized by `plone.autoform` (`AutoExtensibleForm`, fieldsets, directives). Since 6.1, all Classic UI widgets live in `plone.app.z3cform.widgets`.

A standalone form:

```python
from plone import schema
from plone.autoform.form import AutoExtensibleForm
from z3c.form import button, form
from zope.interface import Interface


class IContact(Interface):
    name = schema.TextLine(title="Your name")
    email = schema.Email(title="Email")
    message = schema.Text(title="Message")


class ContactForm(AutoExtensibleForm, form.EditForm):
    schema = IContact
    ignoreContext = True
    label = "Contact us"

    @button.buttonAndHandler("Send")
    def handle_send(self, action):
        data, errors = self.extractData()
        if errors:
            self.status = self.formErrorsMessage
            return
        # traitement
        self.status = "Message sent"

    @button.buttonAndHandler("Cancel")
    def handle_cancel(self, action):
        self.request.response.redirect(self.context.absolute_url())
```

```xml
<browser:page name="contact-form" for="*" class=".forms.ContactForm"
              permission="zope2.View" layer="..interfaces.ICollectiveConferenceLayer" />
```

Widget modes: `input`, `display`, `hidden`. To change a widget: use the `directives.widget` directive, the `widgetFactory` attribute of a field, or in `updateWidgets()` (e.g., `self.widgets["x"].mode = HIDDEN_MODE`, `.required = False`, `.addClass("…")`, `.template = …`). Classic UI widgets read `pattern_options` (via directive or via an `IValue` adapter named `pattern_options`). Add and edit forms for Dexterity (`plone.dexterity.browser.add.DefaultAddForm`, `edit.DefaultEditForm`) are overridden by subclassing and registering on a layer; `enable_form_tabbing = False` removes tabs. A **display form** (`plone.autoform.view.WidgetsView`) renders widgets in `display` mode: `view/w/champ/render` in the template.

# 32. Relations

Relations model typed links between content, outside of hierarchy and rich text. Stack: `zc.relation` (relation catalog), `z3c.relationfield` (`RelationValue`, fields), `plone.app.relationfield` (behavior `plone.relateditems`), `five.intid` (integer IDs).

```python
from z3c.relationfield.schema import RelationChoice, RelationList
from plone.app.vocabularies.catalog import CatalogSource
from plone.app.z3cform.widgets.contentbrowser import ContentBrowserFieldWidget

speakers = RelationList(
    title="Speakers",
    value_type=RelationChoice(source=CatalogSource(portal_type="speaker", review_state="published")),
    required=False,
    default=[],
)
directives.widget("speakers", ContentBrowserFieldWidget,
                  pattern_options={"selectableTypes": ["speaker"], "favorites": [{"title": "Speakers", "path": "/Plone/speakers"}]})
```

Since 6.1, `ContentBrowserFieldWidget` (pattern `pat-contentbrowser`, Miller columns, keyboard, multi-selection) replaces `RelatedItemsFieldWidget`, which is still accepted but deprecated. Other widgets: `SelectFieldWidget`, `AjaxSelectFieldWidget`, or checkboxes with `StaticCatalogVocabulary`. API:

```python
from plone import api
api.relation.create(source=talk, target=speaker, relationship="speakers")
api.relation.get(source=talk)            # ou target=..., relationship=...
api.relation.delete(source=talk, relationship="speakers")
rel.to_object, rel.to_path, rel.from_attribute, rel.isBroken()
```

The `/@@inspect-relations` panel lists and repairs; link integrity (`plone.app.linkintegrity`) and working copies rely on the same mechanism. Light alternative: store UIDs in a `Choice`/`List` with the same widget.

# 33. Catalog and indexing

`portal_catalog` holds **indexes** (`FieldIndex`, `KeywordIndex`, `DateIndex`, `DateRangeIndex`, `BooleanIndex`, `ZCTextIndex` for `SearchableText`, `PathIndex`, `UUIDIndex`, `DateRecurringIndex`) and **metadata columns** copied into "brains". Common indexes: `portal_type`, `path`, `review_state`, `Subject`, `effective`, `created`, `modified`, `SearchableText`, `UID`, `getObjPositionInParent`.

Declare indexes and columns in `profiles/default/catalog.xml`:

```xml
<object name="portal_catalog">
  <index name="room" meta_type="FieldIndex"><indexed_attr value="room" /></index>
  <column value="room" />
  <column value="duration" />
</object>
```

An **indexer** computes a value for a type or marker:

```python
from plone.indexer import indexer
from .content.talk import ITalk

@indexer(ITalk)
def talk_room(obj):
    return obj.room or None
```

```xml
<adapter factory=".indexers.talk_room" name="room" />
```

Full text: enable the `plone.textindexer` behavior on the type and mark fields with `textindexer.searchable("details")` (or `indexer:searchable="true"` in XML); an adapter `IDynamicTextIndexExtender` named adds text outside fields; an `IDexterityTextIndexFieldConverter` converts exotic fields.

Querying:

```python
from plone import api
brains = api.content.find(portal_type="talk", review_state="published",
                          path={"query": "/Plone/schedule", "depth": 1},
                          sort_on="effective", sort_order="reverse")
for b in brains:
    b.Title, b.getURL(), b.getPath(), b.room, b.getObject()   # getObject réveille l'objet
```

`portal_catalog.searchResults(...)` applies user permissions; `unrestrictedSearchResults(...)` ignores them (scripts). Since 5.1, indexing operations are **queued** and processed at the end of the transaction: in a script, call `Products.CMFCore.indexing.processQueue()` before measuring. Reindex an object: `obj.reindexObject()` or `obj.reindexObject(idxs=["room"])`; the entire catalog: `portal_catalog.clearFindAndRebuild()` (ZMI ‣ Advanced).

# 34. Events and subscribers

The event system is simple: no guaranteed call order, no cancellation, no return value, an exception interrupts the request.

```xml
<subscriber for=".content.talk.ITalk zope.lifecycleevent.IObjectAddedEvent"
            handler=".subscribers.notify_organizers" />
<subscriber for="Products.PlonePAS.events.UserLoggedOutEvent"
            handler=".subscribers.clear_cookies" />
```

```python
def notify_organizers(obj, event):
    ...
def clear_cookies(event):
    request = event.object.REQUEST
```

Common events: `IObjectCreatedEvent`, `IObjectAddedEvent`, `IObjectModifiedEvent`, `IObjectMovedEvent`, `IObjectRemovedEvent`, `IObjectCopiedEvent` (`zope.lifecycleevent`); `IBeforeTransitionEvent`, `IAfterTransitionEvent` (`Products.DCWorkflow`), `IActionSucceededEvent` (`Products.CMFCore`); `IProcessStarting`, `IDatabaseOpened` (`zope.processlifetime`); `IUserLoggedInEvent`, `IPrincipalCreatedEvent` (PAS). Emit: `zope.event.notify(MyEvent(obj))`. **Content rules** (§22) provide a graphical interface on this mechanism.

# 35. Annotations

`zope.annotation` attaches arbitrary data to a persistent object without modifying its class, under a key specific to the package:

```python
from persistent.mapping import PersistentMapping
from zope.annotation.interfaces import IAnnotations

KEY = "collective.conference.votes"

def votes_for(obj):
    ann = IAnnotations(obj)
    if KEY not in ann:
        ann[KEY] = PersistentMapping({"up": 0, "down": 0})
    return ann[KEY]
```

Usage: storing behavior `AnnotationStorage`, assigned portlets, request-based caches (`IAnnotations(request)`), extension settings on content. Prefer `PersistentMapping`, `PersistentList`, and `BTrees` over custom persistent classes: an object whose class is missing makes the database unexportable. Clean up your annotations during uninstallation.

# 36. Configuration Registry and Configuration Panels

A modern configuration panel = a **schema** of records + a **form** `RegistryEditForm` + a **configlet**.

```python
# controlpanel/settings.py
from plone.app.registry.browser.controlpanel import ControlPanelFormWrapper, RegistryEditForm
from zope import schema
from zope.interface import Interface


class IConferenceSettings(Interface):
    talk_submission_open = schema.Bool(title="Allow talk submission", default=False, required=False)
    rooms = schema.List(title="Rooms", value_type=schema.TextLine(), default=["Auditorium"], required=False)


class ConferenceSettingsForm(RegistryEditForm):
    schema = IConferenceSettings
    schema_prefix = "collective.conference"
    label = "Conference settings"


class ConferenceControlPanel(ControlPanelFormWrapper):
    form = ConferenceSettingsForm
```

```xml
<!-- browser/configure.zcml -->
<browser:page name="conference-controlpanel"
              for="plone.base.interfaces.IPloneSiteRoot"
              class=".controlpanel.settings.ConferenceControlPanel"
              permission="cmf.ManagePortal"
              layer="..interfaces.ICollectiveConferenceLayer" />
```

```xml
<!-- profiles/default/registry/settings.xml : crée les enregistrements -->
<registry xmlns:i18n="http://xml.zope.org/namespaces/i18n" i18n:domain="collective.conference">
  <records interface="collective.conference.controlpanel.settings.IConferenceSettings"
           prefix="collective.conference" />
</registry>
```

```xml
<!-- profiles/default/controlpanel.xml : l'entrée dans Configuration du site -->
<object name="portal_control-panel" xmlns:i18n="http://xml.zope.org/namespaces/i18n" i18n:domain="collective.conference">
  <configlet title="Conference" action_id="collective.conference.settings" appId="collective.conference"
             category="Products" condition_expr="" icon_expr="string:mic"
             url_expr="string:${portal_url}/@@conference-controlpanel" visible="True" i18n:attributes="title">
    <permission>Manage portal</permission>
  </configlet>
</object>
```

Reading: `api.portal.get_registry_record("collective.conference.rooms")` or, for the entire schema, `getUtility(IRegistry).forInterface(IConferenceSettings, prefix="collective.conference")`. Records can be conditional (`condition="installed my.package"`, `"have plone-62"`). Since 6.2, `plone.registry` caches reads per request. Schemas for core panels are in `plone.base.interfaces.controlpanel` (`ISiteSchema`, `ISearchSchema`, `ITinyMCESchema`, `IImagingSchema`, `INavigationSchema`…).

# 37. Security: Permissions, Roles, DCWorkflow Workflows

**Declare a permission** and **assign it to roles**:

```xml
<!-- permissions.zcml -->
<permission id="collective.conference.AddTalk" title="collective.conference: Add Talk" />
```

```xml
<!-- profiles/default/rolemap.xml -->
<rolemap>
  <permissions>
    <permission name="collective.conference: Add Talk" acquire="True">
      <role name="Manager" /><role name="Site Administrator" /><role name="Contributor" />
    </permission>
  </permissions>
</rolemap>
```

A **workflow** is declared in `profiles/default/workflows.xml` (definition and binding to types) and described in `workflows/talk_workflow/definition.xml`:

```xml
<object name="portal_workflow">
  <object name="talk_workflow" meta_type="Workflow" />
  <bindings>
    <type type_id="talk"><bound-workflow workflow_id="talk_workflow" /></type>
  </bindings>
</object>
```

```xml
<?xml version="1.0"?>
<dc-workflow workflow_id="talk_workflow" title="Talk workflow" state_variable="review_state"
             initial_state="submitted" manager_bypass="False">
  <permission>View</permission>
  <permission>Modify portal content</permission>
  <permission>Access contents information</permission>

  <state state_id="submitted" title="Submitted">
    <exit-transition transition_id="accept" />
    <exit-transition transition_id="reject" />
    <permission-map name="View" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Reviewer</permission-role>
      <permission-role>Owner</permission-role>
    </permission-map>
    <permission-map name="Modify portal content" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Owner</permission-role>
    </permission-map>
    <permission-map name="Access contents information" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Reviewer</permission-role>
      <permission-role>Owner</permission-role>
    </permission-map>
  </state>
  <state state_id="accepted" title="Accepted">
    <exit-transition transition_id="reject" />
    <permission-map name="View" acquired="False">
      <permission-role>Anonymous</permission-role>
    </permission-map>
    <permission-map name="Modify portal content" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Reviewer</permission-role>
    </permission-map>
    <permission-map name="Access contents information" acquired="False">
      <permission-role>Anonymous</permission-role>
    </permission-map>
  </state>
  <state state_id="rejected" title="Rejected">
    <exit-transition transition_id="accept" />
    <permission-map name="View" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Reviewer</permission-role>
      <permission-role>Owner</permission-role>
    </permission-map>
    <permission-map name="Modify portal content" acquired="False">
      <permission-role>Manager</permission-role>
    </permission-map>
    <permission-map name="Access contents information" acquired="False">
      <permission-role>Manager</permission-role><permission-role>Reviewer</permission-role>
      <permission-role>Owner</permission-role>
    </permission-map>
  </state>

  <transition transition_id="accept" title="Accept" new_state="accepted" trigger="USER"
              before_script="" after_script="">
    <action url="%(content_url)s/content_status_modify?workflow_action=accept" category="workflow" icon="">Accept</action>
    <guard><guard-permission>Review portal content</guard-permission></guard>
  </transition>
  <transition transition_id="reject" title="Reject" new_state="rejected" trigger="USER"
              before_script="" after_script="">
    <action url="%(content_url)s/content_status_modify?workflow_action=reject" category="workflow" icon="">Reject</action>
    <guard><guard-permission>Review portal content</guard-permission></guard>
  </transition>

  <variable variable_id="action" for_catalog="False" for_status="True" update_always="True">
    <description>Previous transition</description>
    <default><expression>transition/getId|nothing</expression></default>
    <guard />
  </variable>
  <variable variable_id="actor" for_catalog="False" for_status="True" update_always="True">
    <default><expression>user/getId</expression></default><guard />
  </variable>
  <variable variable_id="comments" for_catalog="False" for_status="True" update_always="True">
    <default><expression>python:state_change.kwargs.get('comment', '')</expression></default><guard />
  </variable>
  <variable variable_id="review_history" for_catalog="False" for_status="False" update_always="False">
    <default><expression>state_change/getHistory</expression></default>
    <guard><guard-permission>Request review</guard-permission><guard-permission>Review portal content</guard-permission></guard>
  </variable>
  <variable variable_id="time" for_catalog="False" for_status="True" update_always="True">
    <default><expression>state_change/getDateTime</expression></default><guard />
  </variable>
</dc-workflow>
```

Conditions accept permissions, roles, groups, or a TALES expression. After import, **update role mappings** (`portal_workflow` ‣ Update security settings, or `api.portal.get_tool("portal_workflow").updateRoleMappings()` in a migration step). In code: `api.content.get_state(obj)`, `api.content.transition(obj, transition="accept")`, `api.user.has_permission("Modify portal content", obj=obj)`. The ZMI allows prototyping a workflow (copy `simple_publication_workflow`), then exporting it as XML via `portal_setup`.

**Zope implements attribute access security**: in a template or restricted script, an attribute not protected by `<require>` or `ClassSecurityInfo` is inaccessible; in a view (trusted code), everything is accessible, with the view itself protected by the permission of its `browser:page`. `verbose_security: true` in `instance.yaml` explains rejections in the log.

# 38. `plone.api`

`plone.api` covers "20% of the tasks that 80% of developers do all the time," with a stable API: breaking changes are reserved for major versions.

```python
from plone import api

# contenu
portal = api.portal.get()
folder = api.content.create(container=portal, type="Folder", id="schedule", title="Programme")
talk = api.content.create(container=folder, type="talk", title="Plone 6.2", speaker="Alice")
api.content.transition(obj=talk, transition="accept")
api.content.move(source=talk, target=portal["archive"], safe_id=True)
api.content.rename(obj=talk, new_id="plone-62")
api.content.copy(source=talk, target=folder)
api.content.delete(obj=talk)
obj = api.content.get(path="/schedule/plone-62")  # ou UID="…"
api.content.get_uuid(obj)
api.content.find(portal_type="talk", review_state="accepted")
view = api.content.get_view(name="view", context=obj, request=request)
api.content.get_state(obj)
api.content.disable_roles_acquisition(obj=folder)

# portail
api.portal.get_navigation_root(obj); api.portal.get_tool("portal_catalog")
api.portal.get_registry_record("plone.site_title"); api.portal.set_registry_record("plone.site_title", "…")
api.portal.show_message("Enregistré", request=request, type="info")
api.portal.send_email(recipient="a@example.org", subject="…", body="…")
api.portal.translate("Message", lang="fr"); api.portal.get_current_language()
api.portal.get_vocabulary("plone.app.vocabularies.PortalTypes")

# utilisateurs et groupes
user = api.user.create(email="alice@example.org", username="alice", password="…", roles=("Member",))
api.user.get(username="alice"); api.user.get_current(); api.user.is_anonymous()
api.user.grant_roles(username="alice", roles=["Editor"], obj=folder)   # rôle local
api.user.get_roles(username="alice", obj=folder); api.user.has_permission("View", obj=folder)
group = api.group.create(groupname="organizers", roles=["Reviewer"])
api.group.add_user(groupname="organizers", username="alice")

# environnement
with api.env.adopt_roles(["Manager"]):
    ...                               # élévation temporaire de rôles
with api.env.adopt_user(username="alice"):
    ...
api.env.debug_mode(); api.env.plone_version(); api.env.read_only_mode()

# relations et modules
api.relation.create(source=talk, target=speaker, relationship="speakers")
api.addon.install("collective.easyform"); api.addon.get_addons(); api.addon.get_version("plone.api")
```

Exceptions are in `plone.api.exceptions` (`InvalidParameterError`, `MissingParameterError`, `CannotGetPortalError`…). The core Plone limits its use of `plone.api`; in an add-on module, it is the reference API.

# 39. Email, Logging, Maintenance Scripts

- **Email** : the Email panel configures the SMTP host, port, credentials, and sender (`plone.smtp_host`, `plone.email_from_address`…). `api.portal.send_email` goes through `MailHost`, which sends **at transaction commit** (a rollback cancels the send). In development, `Products.PrintingMailHost` prints emails to the console.
- **Logging** : `logging.getLogger("collective.conference")`; the configuration (level, files, rotation) is in `zope.conf`, generated by `cookiecutter-zope-instance` or defined in `instance.yaml`. `Products.SiteErrorLog` (`error_log` in the ZMI) keeps the latest error traces accessible in the browser.
- **Scripts** (`zconsole run instance/etc/zope.conf script.py`) : make a fake request and security handler (§12), use `unrestrictedSearchResults` and `processQueue()` (§33), explicitly commit with `transaction.commit()`, and always verify which database you're working on (`app._p_jar.db().storage.getName()`) before writing. For long-running tasks, commit in batches (`transaction.savepoint()` or intermediate commits) to limit memory and conflicts.

# 40. Tests: `plone.app.testing` and `pytest-plone`

`plone.app.testing` provides **layers** that mount a Zope and Plone site in memory once, then isolate each test by transaction:

```python
# testing.py
from plone.app.testing import PLONE_FIXTURE, FunctionalTesting, IntegrationTesting, PloneSandboxLayer
from plone.testing.zope import WSGI_SERVER_FIXTURE
import collective.conference


class Layer(PloneSandboxLayer):
    defaultBases = (PLONE_FIXTURE,)

    def setUpZope(self, app, configurationContext):
        self.loadZCML(package=collective.conference)

    def setUpPloneSite(self, portal):
        self.applyProfile(portal, "collective.conference:default")


FIXTURE = Layer()
INTEGRATION_TESTING = IntegrationTesting(bases=(FIXTURE,), name="CollectiveConference:Integration")
FUNCTIONAL_TESTING = FunctionalTesting(bases=(FIXTURE, WSGI_SERVER_FIXTURE), name="CollectiveConference:Functional")
```

With `unittest` and `zope.testrunner`: `self.layer["portal"]`, `self.layer["request"]`, `setRoles(portal, TEST_USER_ID, ["Manager"])`, `login(portal, TEST_USER_NAME)`. With **pytest-plone** (1.1, preferred by Cookieplone):

```python
# tests/conftest.py
from collective.conference.testing import FUNCTIONAL_TESTING, INTEGRATION_TESTING
from pytest_plone import fixtures_factory

pytest_plugins = ["pytest_plone"]
globals().update(fixtures_factory(((FUNCTIONAL_TESTING, "functional"), (INTEGRATION_TESTING, "integration"))))
```

```python
# tests/test_content.py
import pytest
from plone import api


@pytest.fixture
def talk(portal):
    with api.env.adopt_roles(["Manager"]):
        return api.content.create(container=portal, type="talk", title="A talk", speaker="Bob", email="b@x.org")


class TestTalk:
    def test_fti(self, get_fti):
        assert get_fti("talk").global_allow is False

    def test_create(self, talk):
        assert talk.portal_type == "talk"
        assert api.content.get_state(talk) == "submitted"

    def test_view(self, talk, http_request):
        view = api.content.get_view("view", talk, http_request)
        assert "A talk" in view()
```

Provided fixtures: `app`, `portal`, `http_request`, `integration`/`functional` (by function, class, or session), `portal_class` with `@pytest.mark.portal(content=[...], roles=[...])`, `get_fti`, `browser` for functional tests (`zope.testbrowser`), `generate_mo`. End-to-end acceptance tests use Robot Framework (`plone.app.robotframework`) or Playwright with Volto. REST tests are written with `requests` against the functional layer (`self.layer["portal"].absolute_url()`).

# 41. Internationalization

```python
# collective/conference/__init__.py
from zope.i18nmessageid import MessageFactory
_ = MessageFactory("collective.conference")
```

Strings passed to `_()` in schemas, views, and vocabularies, and `i18n:translate`/`i18n:attributes` attributes of templates (domain `collective.conference`), are extracted by `i18ndude` into `locales/collective.conference.pot` and translated in `locales/fr/LC_MESSAGES/collective.conference.po`; `make i18n` (Cookieplone) chains extraction, merging, and compilation (`zope_i18n_compile_mo_files=true` compiles at startup). The ZCML `<i18n:registerTranslations directory="locales" />` registers the catalogs. FTI and configlet titles are translated with `i18n:domain` and `i18n:translate` in XML. For **content** translations (not interface), use `plone.app.multilingual`. See [[Internationalisation]].

# Part V — Classic UI

# 42. Views

A **view** is a named multi-adapter of `(context, request)`, registered on a **layer**, protected by a **permission**, returning a response (HTML, JSON, file). In Plone, we subclass `Products.Five.browser.BrowserView` (with acquisition, expression `provider:`, and Plone helpers); `zope.publisher.browser.BrowserView` suffices for fragments.

```python
from Products.Five.browser import BrowserView
from Products.Five.browser.pagetemplatefile import ViewPageTemplateFile
from plone import api


class TalkListView(BrowserView):
    index = ViewPageTemplateFile("templates/talk_list.pt")   # ou template= dans le ZCML

    def talks(self):
        return [
            {"title": b.Title, "url": b.getURL(), "room": b.room}
            for b in api.content.find(context=self.context, portal_type="talk", sort_on="sortable_title")
        ]

    def __call__(self):
        self.request.response.setHeader("X-Example", "1")
        return self.index()
```

```xml
<browser:page
    name="talk-list"
    for="plone.app.contenttypes.interfaces.IFolder"
    class=".views.TalkListView"
    permission="zope2.View"
    layer="..interfaces.ICollectiveConferenceLayer"
    />
```

ZCML attributes: `for` (context interface, `*` for all), `name` (access via `/@@talk-list`), `permission` (`zope2.View`, `zope2.Public`, `cmf.ModifyPortalContent`, `cmf.ManagePortal`, `cmf.AddPortalContent`…), `class`, `template`, `layer`, `allowed_attributes`. Add the view to the View menu of a type: `view_methods` of the FTI. To display the context menu on a non-default view, mark it `plone.app.layout.globals.interfaces.IViewView`.

> [!warning] Nothing in `__init__`
> The acquisition chain and the user are not available in the constructor, and the view can be instantiated outside of rendering (View menu). Place the logic in `__call__()` or methods called from the template.

A full-page template uses `main_template` and fills a **slot**:

```html
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:tal="http://xml.zope.org/namespaces/tal"
      xmlns:metal="http://xml.zope.org/namespaces/metal" xmlns:i18n="http://xml.zope.org/namespaces/i18n"
      i18n:domain="collective.conference" metal:use-macro="context/main_template/macros/master">
<body>
  <metal:block fill-slot="top_slot"
      tal:define="dummy python:request.set('disable_plone.rightcolumn', 1)" />
  <metal:block fill-slot="content-core">
    <ul class="list-group">
      <li class="list-group-item" tal:repeat="talk view/talks">
        <a href="${talk/url}">${talk/title}</a> <span class="badge bg-secondary">${talk/room}</span>
      </li>
    </ul>
  </metal:block>
</body>
</html>
```

Available slots: `top_slot`, `head_slot`, `style_slot`, `javascript_head_slot` (header); `global_statusmessage`; `content`, `main`, `body`, `content-title`, `content-description`, `content-core`; `column_one_slot`/`portlets_one_slot`, `column_two_slot`/`portlets_two_slot`.

**Overriding an existing template without touching code**: `z3c.jbot`. In `browser/configure.zcml`:

```xml
<include package="z3c.jbot" file="meta.zcml" />
<browser:jbot directory="overrides" layer="..interfaces.ICollectiveConferenceLayer" />
```

Then deposit in `browser/overrides/` a copy named after the path of the original file, for example `plone.app.layout.viewlets.logo.pt` for `plone/app/layout/viewlets/logo.pt`. A restart is required when adding a file; afterward, modifications are read on every request. In 6.2, templates moved to `plone.app.layout` (locking, confirmation `plone.protect`) maintain an old name mapping, with deprecation warning.

**Overriding a view class**: Re-register it under the same name on a more specific layer, by subclassing the original (example: `plone.app.users.browser.register.RegistrationForm`). To get a view in code: `api.content.get_view(name, context, request)`, `getMultiAdapter((context, request), name=...)`, or traversal `context.unrestrictedTraverse("@@name")`.

# 43. Templates and global variables

Templates are **Zope Page Templates** rendered by Chameleon: TAL, TALES, METAL, and i18n, detailed in [[Tal et Metal]]. Plone-specific reminders:

- The default expression is **path**, not Python: `${context/title}`, `${python:len(items)}`; `|` provides a fallback but also masks typos; `structure` disables escaping;
- Evaluation order: `define`, `condition`, `repeat`, `content`/`replace`, `attributes`, `omit-tag`; `tal:switch`/`tal:case` and `<?python ?>` are Chameleon extensions (files only);
- Variables: `context`, `view`, `request`, `template`, `options`, `nothing`, `default`, `repeat`, `icons` (icon resolver);
- Helper views to define at the top of the template:

```html
<tal:defs define="portal_state context/@@plone_portal_state;
                  context_state context/@@plone_context_state;
                  plone_view context/@@plone;
                  portal_url portal_state/portal_url;
                  navroot_url portal_state/navigation_root_url;
                  user portal_state/member;
                  is_anon portal_state/anonymous;
                  is_editable context_state/is_editable;
                  workflow_state context_state/workflow_state;
                  lang portal_state/language;" />
```

`@@plone_portal_state`: `portal`, `portal_url`, `navigation_root`, `language`, `member`, `anonymous`, `friendly_types`. `@@plone_context_state`: `current_page_url`, `canonical_object`, `view_url`, `is_default_page`, `is_folderish`, `is_editable`, `is_locked`, `workflow_state`, `actions(category)`, `folder`, `parent`. `@@plone`: `toLocalizedTime`, `toLocalizedSize`, `normalizeString`, `cropText`, `getCurrentFolderUrl`, `navigationRootPath`, `showToolbar`. `@@authenticator` provides the CSRF token (§51). Templates stored in the ZMI run under RestrictedPython: reserve them for prototyping.

# 44. Layers

A **layer** is a marker interface placed on the request; registrations mentioning it are active only if it is present. Two types:

- **module layer**: activated when the module is installed on the site, via `profiles/default/browserlayer.xml`; this is what allows multiple sites on the same Zope not to share the same overrides;
- **theme layer**: derived from `plone.theme.interfaces.IDefaultPloneLayer`, linked to a theme in `portal_skins`.

```python
# interfaces.py
from plone.app.z3cform.interfaces import IPloneFormLayer
from zope.publisher.interfaces.browser import IDefaultBrowserLayer


class ICollectiveConferenceLayer(IDefaultBrowserLayer):
    """Couche active quand collective.conference est installé."""
```

```xml
<!-- profiles/default/browserlayer.xml -->
<layers>
  <layer name="collective.conference" interface="collective.conference.interfaces.ICollectiveConferenceLayer" />
</layers>
```

To override a view already registered on a specialized layer (for example `IPloneFormLayer` for form macros), your layer must **inherit** from it. `overrides.zcml` at the package root overrides unconditionally. Diagnosis: `ICollectiveConferenceLayer.providedBy(request)`, `plone.browserlayer.utils.registered_layers()`, `request.__provides__.__iro__`. In tests: `alsoProvides(request, ICollectiveConferenceLayer)`.

# 45. Viewlets

A **viewlet** is a page fragment rendered by a **viewlet manager**, which is orderable and hideable in the browser (`/@@manage-viewlets`). Common managers: `plone.htmlhead`, `plone.htmlhead.links`, `plone.portaltop`, `plone.portalheader` (logo, search, site actions), `plone.mainnavigation`, `plone.globalstatusmessage`, `plone.abovecontent` (breadcrumb, lock), `plone.abovecontenttitle` (lead image, social media), `plone.belowcontenttitle` (signature), `plone.abovecontentbody` (table of contents), `plone.belowcontentbody` (contributors, rights, keywords, related items), `plone.belowcontent` (document actions, previous/next, comments), `plone.portalfooter`, `plone.toolbar`.

```python
from plone.app.layout.viewlets import ViewletBase
from plone import api


class SponsorsViewlet(ViewletBase):
    def update(self):
        super().update()
        self.sponsors = api.content.find(portal_type="sponsor", review_state="published")

    def available(self):
        return bool(self.sponsors)
```

```html
<div class="sponsors" tal:condition="view/available">
  <a tal:repeat="s view/sponsors" href="${s/getURL}" class="me-2">${s/Title}</a>
</div>
```

```xml
<browser:viewlet
    name="collective.conference.sponsors"
    manager="plone.app.layout.viewlets.interfaces.IPortalFooter"
    class=".viewlets.SponsorsViewlet"
    template="templates/sponsors.pt"
    layer="..interfaces.ICollectiveConferenceLayer"
    permission="zope2.View"
    />
```

Restrict to a type (`for=`) or a view (`view=`), or decide in `render()`. Persistent ordering and hiding in `profiles/default/viewlets.xml`:

```xml
<object>
  <order manager="plone.portalfooter" skinname="*">
    <viewlet name="collective.conference.sponsors" insert-before="*" />
  </order>
  <hidden manager="plone.belowcontentbody" skinname="*">
    <viewlet name="plone.rights" />
  </hidden>
</object>
```

Do not move a viewlet from one manager to another in the browser: hide it and re-register it elsewhere (a ZCML override with `layer` suffices). A custom manager: `browser:viewletManager` with `class="plone.app.viewletmanager.manager.OrderedViewletManager"`, rendered by `<div tal:replace="structure provider:mon.manager" />`. Since 6.0, names no longer contain their manager name (`plone.documentbyline`, `plone.keywords`, `plone.relateditems`, `plone.rights`).

# 46. Portlets

A **portlet** is a block assignable to left, right, footer, or header columns, with inheritance in the tree and possible blocking, assigned by context, type, group, or user (`/@@manage-portlets`). Default portlets: navigation, news, events, login, calendar, search, collection, static text, RSS feed, revision.

A portlet = schema + `Assignment` (persistent data) + `Renderer` + add and edit forms:

```python
from plone.app.portlets.portlets import base
from plone.portlets.interfaces import IPortletDataProvider
from Products.Five.browser.pagetemplatefile import ViewPageTemplateFile
from zope import schema
from zope.interface import implementer


class INextTalkPortlet(IPortletDataProvider):
    count = schema.Int(title="Number of talks", default=3, min=1)


@implementer(INextTalkPortlet)
class Assignment(base.Assignment):
    def __init__(self, count=3):
        self.count = count

    @property
    def title(self):
        return f"Next talks ({self.count})"


class Renderer(base.Renderer):
    template = ViewPageTemplateFile("nexttalk.pt")

    @property
    def available(self):
        return bool(self.talks())

    def talks(self):
        from plone import api
        return api.content.find(portal_type="talk", review_state="accepted",
                                sort_on="start", sort_limit=self.data.count)[: self.data.count]

    def render(self):
        return self.template()


class AddForm(base.AddForm):
    schema = INextTalkPortlet
    label = "Add next talks portlet"

    def create(self, data):
        return Assignment(**data)


class EditForm(base.EditForm):
    schema = INextTalkPortlet
    label = "Edit next talks portlet"
```

```xml
<plone:portlet
    name="collective.conference.NextTalks"
    interface=".portlets.INextTalkPortlet"
    assignment=".portlets.Assignment"
    renderer=".portlets.Renderer"
    addview=".portlets.AddForm"
    editview=".portlets.EditForm"
    />
```

The template uses Bootstrap classes `card portlet` / `card-header` / `card-body`. `profiles/default/portlets.xml` declares the portlet type and initial assignments. A portlet reloads via AJAX using `@@render-portlet?portlethash=…`.

# 47. Static Resources, Mockup, and Module Federation

Static files: `<browser:resourceDirectory name="collective.conference" directory="static" />` serves them under `++resource++collective.conference/…`; `<plone:static-resource name="collective.conference" directory="static" />` serves them under `++plone++collective.conference/…` (overridable in the browser). CSS and JavaScript go through the **resource registry** (`plone.base.interfaces.resources.IBundleRegistry`), which manages dependencies, order, and caching:

```xml
<!-- profiles/default/registry/bundles.xml -->
<registry>
  <records interface="plone.base.interfaces.resources.IBundleRegistry" prefix="plone.bundles/conference">
    <value key="enabled">True</value>
    <value key="jscompilation">++plone++collective.conference/conference.min.js</value>
    <value key="csscompilation">++plone++collective.conference/conference.min.css</value>
    <value key="load_async">False</value>
    <value key="load_defer">True</value>
    <value key="depends">plone</value>
  </records>
</registry>
```

`depends` accepts a bundle, a list, `all` (6.0.14), or `*` (returning in 6.2) to load last; the custom CSS in the Theme panel always loads after. Since 6.0, **only compiled bundles** are registered, no individual resources or RequireJS: the Classic UI JavaScript is **Mockup** (based on Patternslib 9), built as ES6 modules via webpack. A **pattern** is activated by a CSS class (`pat-contentbrowser`, `pat-structure`, `pat-tinymce`, `pat-modal`, `pat-datepicker`, `pat-select2`, `pat-navigationmarker`…) with options in `data-pat-*`. Create your own: `plonecli add mockup_pattern`, `pnpm install`, `pnpm build` → register the "remote" bundle in `registry/bundles.xml`. **Module Federation** allows this remote to reuse jQuery, Bootstrap, and dependencies already loaded by the host Mockup bundle; `jQuery` and `bootstrap` remain globally available for legacy scripts. In 6.2, Mockup 5.6 brings TinyMCE 8, `pat-contentbrowser` rewritten in Svelte 5, `pat-structure` aligned with DataTables, and fewer paths depending on jQuery.

# 48. Theme: TTW settings, Barceloneta add-on, Diazo, color modes

Four levels, from lightest to heaviest:

1. **In the browser**: logo and favicon (Site panel), custom CSS (Theme ‣ Advanced ‣ Custom Styles, served last). The Plone 5 TTW theme editor is gone: the Themes panel now only uploads and downloads a zip.
2. **Add-on Barceloneta**: `plonecli create addon plonetheme.monsite` followed by `plonecli add theme_barceloneta`. The `theme/` directory contains `index.html`, `manifest.cfg`, `rules.xml`, `package.json`, `scss/` (`_variables.scss`, `_maps.scss`, `_custom.scss`, `theme.scss` which imports Bootstrap according to "Option B"), `styles/theme[.min].css`, `tinymce-templates/`. Run `npm install && npm run build` (or `npm run watch`). Override Bootstrap and Barceloneta variables (`$primary`, `$font-family-sans-serif`, `$enable-rounded`, `$grid-main-breakpoint`, `$navbar-barceloneta-background`, `$footer-bg`…) and cards (`$state-colors` for a custom workflow state).
3. **Theme from scratch**: same mechanism without Barceloneta imports.
4. **Diazo** (`plone.app.theming`): a static HTML page provided by the designer (`index.html` + CSS/JS) and a `rules.xml` that injects pieces produced by Plone:

```xml
<rules xmlns="http://namespaces.plone.org/diazo" xmlns:css="http://namespaces.plone.org/diazo/css"
       xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <theme href="index.html" />
  <notheme css:if-not-content="#visual-portal-wrapper" />
  <notheme if="$ajax_load" />
  <replace css:theme-children="#content" css:content-children="article#content" css:if-content="#content" />
  <replace css:theme="#main-nav" css:content="#portal-globalnav" />
  <drop css:content="#portal-personaltools" />
  <before css:theme-children="head" css:content="head link, head style, head script" />
</rules>
```

`manifest.cfg` declares title, rules, `production-css`, `tinymce-content-css`, and parameters (`[theme:parameters] ajax_load = python:request.get('ajax_load')`). Tips: version or hash CSS/JS filenames, keep few rules (each rule costs on every render), override a Plone template instead of writing complex XSLT, disable Diazo for AJAX requests (`ajax_load`, native since Barceloneta 3.3). The theme activates in the Theme panel; `plone.app.theming.interfaces.IThemeSettings.enabled = False` disables Diazo. With **lxml 6** (Plone 6.2), check the theme rendering: HTML parsing has slightly changed.

**Color modes** (Bootstrap 5.3, Plone ≥ 6.0.6): an attribute `data-bs-theme="dark|light"` on `<html>`, set by a small script registered as a bundle, and buttons with `data-bs-theme-value`; an element can force its own mode. Visual check: `/@@test-rendering-cheatsheet`.

# 49. Icons and adaptive images

**Icons**: Bootstrap Icons, registered in the registry under `plone.icon.<name>` (Bootstrap sets, content types, MIME types, flags, Plone, toolbar); `icon_expr` of a FTI or action equals `string:<name>`. Resolution: `/@@iconresolver/<name>`; in a template `${python:icons.url('alarm')}`, `tal:replace="structure python:icons.tag('archive', tag_class='me-1')"` or `structure icons/alarm`. Overriding `plone.icon.plone-copy` in a `registry/icons.xml` changes the icon everywhere.

**Images**: `NamedBlobImage` fields are served and resized by the `@@images` view (`plone.namedfile.scaling`). Default scales (Images panel, `plone.allowed_sizes`): `huge 1600`, `great 1200`, `larger 1000`, `large 800`, `teaser 600`, `preview 400`, `mini 200` (height free), `thumb 128`, `tile 64`, `icon 32`, `listing 16`. URL: `/obj/@@images/image/preview` (by name) or `/obj/@@images/<uid>.jpeg` (stable and cacheable; changes when the image or scale changes). Since 6.0, the scale is **generated only on the first browser request**, and scale information is in the catalog column `image_scales` (`brain.image_scales["image"][0]["scales"]["preview"]["download"]`) for listings without object reactivation.

```html
<tal:img define="images context/@@images">
  <img tal:replace="structure python:images.tag('image', scale='preview', css_class='img-fluid', alt=context.title)" />
  <img tal:replace="structure python:images.picture('image', picture_variant='medium')" />
  <img tal:replace="structure python:images.srcset(sizes='90vw', loading='lazy')" />
</tal:img>
```

`mode`: `scale` (default, no upscaling), `contain`, `cover`. **Picture variants** (Images panel) define `srcset` and media queries for art direction; they are offered in TinyMCE (`hideInEditor` to reserve them for templates). Control view: `/une-image.jpg/@@images-test`.

# 50. TinyMCE 8

Plone 6.2 includes TinyMCE 8 (6.0: 5.10; 6.1: 7). The `/@@tinymce-controlpanel` panel (schema `ITinyMCESchema`, prefix `plone`): plugins and toolbar, menus (`menu` JSON), formats (`formats`, `inline_styles`, `block_styles`, `header_styles`, `alignment_styles`, `table_styles`), content CSS (`content_css`), templates (`templates`, built-in plugin, each template requires `title`, `description`, `url`), advanced options (`other_settings`, for example `{"sandbox_iframes": false}` or `sandbox_iframes_exclusions`), and, new in 6.2, the **commercial license key** (prefix `T8LK:`), with the `licensekeymanager` plugin needing to be provided as a static resource in `custom_plugins`. All settings can also be configured in a profile (`registry/tinymce.xml`); note that `purge="true"` on `formats` replaces default values. A `tinymce-formats.css` file registered and listed in "Editor CSS" injects its classes into the Formats menu. HTML filtering (Security ‣ HTML Filtering panel) determines which tags and attributes are preserved on save: expand to include `details`/`summary`/`open` (accordions) or `iframe`.

# 51. CSRF Protection

`plone.protect` automatically protects: an `_authenticator` token is injected into all forms for logged-in users (output transformation) and verified **at transaction validation**; a database write without a valid token is rejected with a redirect to a confirmation page. For code that writes outside the database (external API):

```python
from plone.protect import CheckAuthenticator, PostOnly, protect

@protect(CheckAuthenticator)
def call_external(self): ...

@protect(PostOnly)
def only_post(self): ...
```

Add the token: GET parameter `_authenticator`, hidden field `<span tal:replace="structure context/@@authenticator/authenticator" />`, link `?_authenticator=${context/@@authenticator/token}`, header `X-CSRF-TOKEN` (`createToken()` in Python). Allow a legitimate write without a token (e.g., a view counter): `safeWrite(obj, request)` on the specific object, or `alsoProvides(request, IDisableCSRFProtection)` for the entire request. `PLONE_CSRF_DISABLED=true` disables everything: never in production.

# Part VI — REST API and Volto

# 52. `plone.restapi`

`plone.restapi` (10.x in 6.2) exposes the entire site as a **hypermedia REST API**: the entry point is the site root, each response contains links (`@id`) to follow. Activation via **content negotiation**:

```bash
curl -i http://localhost:8080/Plone -H "Accept: application/json" --user admin:admin
```

or via the `++api++` prefix in the URL (`http://localhost:8080/Plone/++api++/schedule`). A content response includes `@id`, `@type`, `UID`, schema and behavior fields, `review_state`, `parent`, `items` (children), `lock`, `version`, and `@components` (links to `@actions`, `@breadcrumbs`, `@navigation`, `@workflow`, `@types`…). Components are embedded in the same response with `?expand=breadcrumbs,navigation`.

**Authentication**: Basic in development; in production **JWT**: `POST /@login {"login": "…", "password": "…"}` returns a `token` to pass in `Authorization: Bearer …` (`@login-renew`, `@logout`). Plone permissions apply fully.

**Manipulation**:

```bash
# créer
curl -X POST http://localhost:8080/Plone/schedule -H "Accept: application/json" -H "Content-Type: application/json" \
  --user admin:admin -d '{"@type": "talk", "title": "REST en pratique", "speaker": "Alice", "email": "a@x.org",
  "type_of_talk": "talk", "details": {"content-type": "text/html", "data": "<p>…</p>"}}'
# modifier (PATCH = partiel, PUT = remplacement)
curl -X PATCH http://localhost:8080/Plone/schedule/rest-en-pratique -H "Accept: application/json" \
  -H "Content-Type: application/json" --user admin:admin -d '{"room": "auditorium"}'
# workflow
curl -X POST http://localhost:8080/Plone/schedule/rest-en-pratique/@workflow/accept -H "Accept: application/json" --user admin:admin
# recherche
curl "http://localhost:8080/Plone/@search?portal_type=talk&review_state=accepted&sort_on=sortable_title&metadata_fields=room" -H "Accept: application/json"
# supprimer
curl -X DELETE http://localhost:8080/Plone/schedule/rest-en-pratique --user admin:admin
```

Main services: `@search` (catalog queries, pagination `b_start`/`b_size`, `fullobjects`), `@types` and `@types/<type>` (JSON schema for a type, modifiable for TTW types), `@workflow`, `@history`, `@lock`, `@sharing`, `@users`, `@groups`, `@roles`, `@registry`, `@controlpanels`, `@vocabularies`, `@querystring`, `@querystring-search`, `@navigation`, `@breadcrumbs`, `@contextnavigation`, `@actions`, `@aliases`, `@translations`, `@comments`, `@copy`/`@move`, `@upgrade`, `@site`, `@system`, `@addons`, `@relations`, `@linkintegrity`, `@email-send`, `@email-notification`, `@userschema`, `@tus-upload` (chunked file uploads). New in 6.2: `@export` and `@import` (`plone.exportimport`), `@blocktypes`, CSV import/export of users, strict validation of boolean parameters, `searchable_text` in `@controlpanels`.

**Serialization** : dates in ISO 8601, `RichText` as `{"content-type", "data", "encoding"}`, files and images as `{"download", "filename", "content-type", "size", "scales"}` (sent as base64 or via `@tus-upload`), relations as summarized objects, Volto blocks as JSON in `blocks` and `blocks_layout` fields.

**Extend** : a **service** is a view that returns JSON:

```python
from plone.restapi.services import Service

class TalkStats(Service):
    def reply(self):
        from plone import api
        return {"accepted": len(api.content.find(portal_type="talk", review_state="accepted"))}
```

```xml
<plone:service method="GET" name="@talk-stats" for="plone.base.interfaces.IPloneSiteRoot"
               factory=".services.TalkStats" permission="zope2.View" />
```

Field and block serializers and deserializers are adapters (`IFieldSerializer`, `IBlockFieldSerializationTransformer`…); `plone.rest` provides HTTP verb routing and `++api++`. For exploring the API, the documentation recommends Postman.

# 53. Volto in brief

**Volto** is the default React frontend for new sites: a single-page application with server-side rendering (Node.js, port 3000) that consumes the REST API via an internal proxy `++api++`. Its key features:

- the **Pastanaga editor** by **blocks**: text (Slate), image, video, listing (catalog query), table of contents, grid, map, HTML; each block has a schema and an editing and display component; blocks are stored as JSON in content (`volto.blocks`);
- **configuration** as an extended `config` object by npm **add-ons** (`volto-light-theme`, `volto-slate`, `volto-form-block`…);
- the **theme**: Volto Light Theme, components `@plone/components` (included in the core since Volto 19);
- tooling: **pnpm 10** and workspaces, Vitest (Jest removed), Cypress/Playwright for acceptance testing, `mrs-developer` for add-on development, Docker images `plone/plone-frontend`.

Volto 19 (for Plone 6.2) introduces: sites served under a **subpath** (`example.org/intranet`), **restoration of unsaved content** (browser local storage), **drag-and-drop file upload** into folder content, **block configuration panel** (where and how often each block is used), **unified image widget**, multilingual search in the block selector, default language read from the backend, dropping Node 20. On the Python side, `plone.volto` adds scales `2k` and `4k` and the service `@blocktypes`. For deeper exploration: Volto documentation and the "Effective Volto" training.

Migration from Classic to Volto: install `plone.volto`, apply its profile, convert page HTML to blocks (`plone.volto` provides a converter; `collective.exportimport` and `blocks-conversion-tool` for large sites). The reverse path does not exist.

# Part VII — Production

# 54. Components of a deployment

A Plone deployment includes at minimum: the **backend** Python (one or more instances), the frontend (**Volto** on Node.js, or nothing more for Classic UI), a **TLS termination proxy and router** (nginx, Traefik, HAProxy, Apache), a **database** (FileStorage single-instance, ZEO, or RelStorage multi-instances), a **mail service**, and **maintenance tasks** (backup, pack, log rotation). Recommended: an **HTTP cache** (Varnish or CDN). Optional: monitoring, external search engine (Solr, Elasticsearch via `collective.solr` or `collective.elasticsearch`).

Classic UI typical topology:

```text
Internet ──► nginx (TLS, gzip, statiques, en-têtes) ──► Varnish ──► HAProxy ──► Zope ×N (ZEO clients) ──► ZEO / PostgreSQL
                                                                                    └─ blobstorage partagé
```

The proxy rewrites URLs with **VirtualHostMonster**: `http://zope:8080/VirtualHostBase/https/www.example.org:443/Plone/VirtualHostRoot/` to serve the `Plone` site at the domain root, or `…/VirtualHostRoot/_vh_intranet/` for a subpath. In nginx:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080/VirtualHostBase/https/$host:443/Plone/VirtualHostRoot/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    client_max_body_size 200m;   # taille des envois ; Waitress a aussi sa propre limite (max_request_body_size)
}
```

Server preparation: system where Plone runs (Debian/Ubuntu, Python 3.10+ or `uv` binary), RAM and disk sized appropriately (§7), SSH key, firewall, DNS, and blocking direct exposure of port 8080. A server without internet access installs from an offline bundle (wheels + interpreter), see [[Plone pyproject tooling]].

# 55. HTTP cache and `plone.app.caching`

`plone.app.caching` is installed but **disabled by default**. Cache panel (`/@@caching-controlpanel`, Classic UI only):

1. **Import a profile**: "With caching proxy" (Varnish or CDN) or "Without caching proxy" (browser only), with a snapshot capture to allow reverting;
2. **Enable** the cache (Global settings ‣ Enable caching);
3. adjust the **rules** (rulesets) by resource type: `plone.content.itemView`, `plone.content.folderView`, `plone.content.file`, `plone.resource`, `plone.stableResource`, each associated with an **operation** (`strong caching`, `moderate caching`, `weak caching`, `no caching`, `chain`, with `maxage`, `smaxage`, `etags`, `vary`, `ramCache`);
4. configure the **purge** (`plone.cachepurging`): proxy address, virtual hosts, alias domains, purged types (`File` and `Image` by default), Purge manual tab.

Strategies: Changing URLs (Plone-hashed resources, image scales by UID), short timeouts (`s-maxage` of a few seconds on pages, "terse"), `PURGE` on modification, or no cache for list pages. **ETags** compose components (`userid`, `roles`, `language`, `lastModified`, `catalogCounter`, `skin`, `resourceRegistries`); the **RAM cache** stores full responses. For anonymous users, aim for "everything in cache except forms," for authenticated users "static resources only." Varnish: configure a VCL respecting `Cache-Control`/`Surrogate-Control`, accepting `PURGE` from the backend, and not caching responses with `Set-Cookie` or `__ac`. Verify with headers `X-Cache-Rule`, `X-Cache-Operation`, `Age`.

# 56. Containers and orchestration

Cookieplone generates `Dockerfile`s for the backend (derived image from `plone/plone-backend:6.2` with the project package installed) and frontend, a Docker Compose development stack, **Docker Swarm stacks**, and **Ansible** playbooks (optional): `make -C devops help`, `deploy`, `deploy-check`, `deploy-rollback`, `secrets-edit` (encrypted secrets), `lint`. The CI (GitHub Actions or GitLab) builds images, runs tests and acceptance tests in containers (`make ci-acceptance-test`), then deploys.

Minimal Compose Classic UI with PostgreSQL and Varnish:

```yaml
services:
  backend:
    image: ghcr.io/monorg/monsite-backend:1.0.0
    environment:
      RELSTORAGE_DSN: "dbname='plone' user='plone' host='db' password='${DB_PASSWORD}'"
      ZODB_CACHE_SIZE: "100000"
    depends_on: [db]
  db:
    image: postgres:16
    environment: { POSTGRES_USER: plone, POSTGRES_PASSWORD: "${DB_PASSWORD}", POSTGRES_DB: plone }
    volumes: [pgdata:/var/lib/postgresql/data]
  varnish:
    image: plone/plone-varnish:latest
    environment: { BACKENDS: "backend:8080" }
  proxy:
    image: traefik:v3
    # TLS, routage vers varnish, VirtualHostMonster dans le chemin du backend
volumes: { pgdata: {} }
```

Data: named volumes (never the container's writable layer), `pg_dump` + blobs backups, see [[Docker]]. The `ADDONS` and `DEVELOP` variables are for development, not production: build an image containing your code. For Kubernetes, the same images, `LISTEN_PORT` if multiple Zope instances share a network space, and an HTTP probe on `/Plone/@@ok`.

# 57. Performance settings

- **Threads** (`wsgi_threads`, 2 to 4 per instance) and **number of instances** ZEO/RelStorage behind a load balancer: Zope is limited by the GIL, scale by processes;
- **`zodb-cache-size`** (objects per connection, 30,000 to 100,000 depending on RAM: each thread has its own connection) and `cache-size-bytes`; ZEO: `cache-size` of the client (128 MB default) and `drop-cache-rather-verify`; RelStorage: `cache-local-mb`, `blob-cache-size`;
- **Chameleon**: compiled cache on disk (`chameleon_cache` in `instance.yaml`), `debug_mode: false`;
- **catalog**: metadata columns instead of `getObject()` in lists, `image_scales` for images, `sort_limit`;
- **HTTP cache** (§55) and **memory cache** (`plone.memoize`: `@ram.cache`, `@view.memoize`, `@instance.memoize`, `@forever.memoize`);
- **regular pack** and blob size; `Data.fs` on SSD;
- monitoring: access logs (response times), Munin or Prometheus via community exporters, `haufe.requestmonitoring` for slow requests, and the "Overview" panel listing versions.

# 58. Updating Plone: strategies and guides 6.0, 6.1, 6.2

Two strategies:

- **in-place** (`@@plone-upgrade`) : install the new version of the code, start it up, and the `plone.app.upgrade` migration tool applies the profile steps (`Products.CMFPlone:plone`, for example 6111 → 6204). Recommended for minor versions and most major versions; do not skip a major version (4 → 5 → 6);
- **export-import** (`collective.exportimport`, `plone.exportimport`) : export contents and settings from an old site, import into a new site; recommended for very old sites, Archetypes, or highly complex sites.

Method: read the release notes and the "version-specific" guide for each jump; check Python, Zope, and compatibility of **each add-on module**; update modules first; **back up**; **repeat the migration on a copy** (`var/filestorage/` of a working directory, with milestones before each `@@plone-upgrade`); compare volumes before and after; never migrate production directly. Troubleshooting: logs, test without customizations, without add-ons, on a new site, then file a bug report.

Key points from the last three guides:

**5.2 → 6.0** : Python 3.8–3.11, Zope 5 (no more Python 2 or ZServer), end of Archetypes, Dexterity root site (the site appears empty before `@@plone-upgrade`), `portal_quickinstaller` removed, `z3c.autoinclude` → `plone.autoinclude` (no more `includeDependencies`), Bootstrap 5 and Barceloneta templates rewritten, Mockup/ES6 and simplified resource registry, removed view aliases (`folder_listing` → `listing_view`…), viewlets renamed, obsolete Unicode properties, `temp_folder` removed, `plone.base` (compatibility imports with warnings), `collective.dexteritytextindexer` integrated (`plone.textindexer`), new image scales and pre-registration (set `UPDATE_CATALOG_FOR_IMAGE_SCALES=0` to defer), TinyMCE 5, `Bool` with `required=False`, Relations panel.

**6.0 → 6.1** : Python 3.10–3.13, TinyMCE 7, `ContentBrowserWidget` (`RelatedItemsWidget` deprecated), widgets in `plone.app.z3cform.widgets`, `plone.app.multilingual` and `plone.app.discussion` become core modules (comments disabled by default, migration blocked if comments exist without the package), distributions and `ALLOWED_DISTRIBUTIONS`, depend on `plone.classicui` for a Classic site.

**6.1 → 6.2** : Python 3.14 supported, Zope 6, **native namespaces** (§59), start of Classic UI / core separation (templates moved to `plone.app.layout`, module `plone.app.layout` to **enable** in Classic UI and not to enable in Volto; migration attempts to do so), TinyMCE 8 with license key, lxml 6 (check Diazo themes), icalendar with breaking changes, `zc.buildout` 5, new REST services, security hardening (`isurlinportal`, session purge option on login in PAS).

# 59. Native namespaces and Python tooling in 6.2

Plone has used **`pkg_resources` namespaces** (`__init__.py` with `declare_namespace`) for `plone.*`, `Products.*`, `collective.*` since Python 2. **setuptools 82** removed `pkg_resources`; Plone 6.2 has therefore converted the core to **native namespaces** (PEP 420: no `__init__.py` in `src/plone/`). Rules:

- In the same namespace, **never mix** `pkg_resources` packages and native packages: native portions become invisible (`ModuleNotFoundError`, "Package not found");
- With versions published on PyPI, `pip` and `uv` work, `zc.buildout` 4 does not, `zc.buildout` 5 does; with **editable** installations, the `horse-with-no-namespace` package (installed by `pip` in the venv, not by Buildout) reconciles both styles, hence the 🐎 line at the start of Cookieplone projects;
- setuptools 82 can only be used with pip/uv and only if **no** installed package still uses `pkg_resources`; Buildout still requires setuptools ≤ 81;
- Convert your own packages, **all packages in the same namespace at once**, before the first `pip install -e`: `uvx --from plone.meta switch-to-pep420 --no-tests .` does the job (removes namespace `__init__.py` files, updates `pyproject.toml`), then compare the number of tests and files in the wheel before and after;
- `pkg_resources` should no longer be imported in your code: use `importlib.metadata` (`version("mon.paquet")`), `importlib.resources` (`files("mon.paquet") / "data.json"`).

Reference tooling for Plone 6.2: `pip 26.1`, `setuptools 81`, `wheel 0.47`, `zc.buildout 5.2`, `horse-with-no-namespace 20260202`, `uv` for installing Python and Cookieplone projects, `plone.meta` for standardized package configuration (Ruff, tox, GitHub Actions, `.meta.toml`), classifiers `Framework :: Plone :: 6.2`.

# Part VIII — Practical Exercises

The practical exercises form a progression: a conference program site in Classic UI, from empty to deployment. Each exercise indicates a verifiable result.

# 60. TP1 — A Classic UI site with Cookieplone

1. Install `uv`, `make`, `git`. Generate a project: `uvx cookieplone project`, answer `No` to "Use Volto as frontend", storage "Local FileStorage", no cache or Ansible for now.
2. `make install` then `make backend-start`. Open `http://localhost:8080/Plone`, log in as `admin`/`admin`.
3. Create a folder "Program", two pages, an event with image, a recurring event. Publish the event, leave a page private.
4. In Site Setup: change the title and logo, enable dropdown navigation menus (depth 2), set email to a test server.
5. Verify `/@@test-rendering-cheatsheet` and `/@@manage-viewlets`.

**Expected result**: An anonymous visitor sees the event and the recurring event, not the private page; the `instance/var/log/instance.log` file contains no error traces.

# 61. TP2 — A supplementary module and a "Conference" type

1. In `backend/src/project/title/`, create `content/talk.py` with the `ITalk` schema from §27 (fields `type_of_talk`, `details`, `audience`, `speaker`, `email`, `room`, `duration`), `profiles/default/types.xml` and `types/talk.xml`, the permission `project.title.AddTalk` in `permissions.zcml` and `rolemap.xml`.
2. Create the vocabularies `TalkTypes`, `Audiences`, `Rooms` (§30) and register them.
3. Create a container type `talks` (class `Container`, `filter_content_types` = `talk`); make `talk` not globally addable.
4. Add `catalog.xml` with an index and column `room`, and the corresponding indexer.
5. `make backend-build`, restart, reapply the profile (disable/enable the module or migration step), create a `talks` folder and three conferences.

**Expected result**: `api.content.find(portal_type="talk", room="auditorium")` in `make -C backend console` returns the correct notices with `brain.room` without loading the objects; the add form shows two tabs.

# 62. TP3 — A behavior, a vocabulary, a configuration panel

1. Write the behavior `project.title.featured` (schema only, §29) and activate it on `talk` and `News Item` via `types/News Item.xml` with `purge="false"`.
2. Create the configuration panel `IConferenceSettings` (§36) with `talk_submission_open` and `rooms`; point the vocabulary `Rooms` to the registry record.
3. Add a subscriber `IObjectAddedEvent` on `ITalk` that sends an email to organizers via `api.portal.send_email` if `talk_submission_open` is true.
4. Write two `pytest-plone` tests: the behavior is active on the FTI; creating a conference triggers an email (`Products.MailHost` in test mode, `portal.MailHost.messages`).

**Expected result**: The panel appears in Site Setup, entered rooms populate the "Room" menu in the form, and `make backend-test` passes.

# 63. TP4 — A view, a viewlet, and a theme

1. View `@@talk-list` (§42) on the container `talks`, added to the Display menu; display title, speaker, room, and an image `preview` via `images.tag`.
2. Viewlet "partners" in `plone.portalfooter` (§45), ordered first via `viewlets.xml`.
3. Override `plone.app.layout.viewlets.logo.pt` with `z3c.jbot` to add a slogan.
4. Create `plonetheme.conference` with `plonecli add theme_barceloneta`, change `$primary` and the font, compile (`npm run build`), install the theme in the project (`mx.ini` or local path), and activate it.
5. Register a bundle `conference` with a CSS and JavaScript (`depends = plone`).

**Expected result**: The page `/talks/@@talk-list` renders the list with the theme; `/@@test-rendering-icons` displays the `mic` icon; no warnings in the browser console.

# 64. TP5 — A custom workflow

1. In the ZMI, copy `simple_publication_workflow` to `talk_workflow`, rename states to `submitted`, `accepted`, `rejected`, transitions to `accept`, `reject`, and adjust permissions per state (§37).
2. Export via `portal_setup` ‣ Export ‣ Workflow Tool, then copy `workflows.xml` and `workflows/talk_workflow/definition.xml` into the profile, linking the type `talk`.
3. Create a group "Program Committee" with the Reviewer role; give a test user the Contributor role on `talks` via sharing.
4. Test: The contributor creates and sees their conference, the committee sees and accepts it, and the anonymous user only sees accepted conferences.
5. Write the migration step that applies `workflow` and `updateRoleMappings()`.

**Expected result**: `api.content.get_state(talk)` returns `submitted` upon creation; after `accept`, anonymous users get 200 on the URL, 401 before.

# 65. TP6 — A migration step

1. Increment `metadata.xml` to `1001`; write `upgrades/v1001.py` that reloads the profile, creates `schedule` if missing, moves all conferences into it, and reindexes `room`.
2. Register `genericsetup:upgradeSteps`, restart, and run the migration from the Add-ons panel.
3. Replay on a copy of the database (`Data.fs` copied to a second instance directory) to verify idempotency.

**Expected result**: The log shows movements, a second run does nothing, and `portal_setup` displays version 1001.

# 66. TP7 — Consume the REST API

1. With `curl` or `httpie`, obtain a JWT (`@login`), list accepted conferences (`@search`), create one (`POST`), change its room (`PATCH`), accept it (`@workflow/accept`), and read `@types/talk`.
2. Write a service `@talk-stats` (§52) and its test.
3. Export the site with `@export` and observe the generated directory structure.

**Expected result**: A 40-line Python `requests` script reproduces the entire sequence; HTTP codes are 200/201/204 and 401 without a token.

# 67. TP8 — Deploy with Docker Compose and Varnish

1. `make build-images`; compose a backend + PostgreSQL + Varnish + Traefik stack (§56) with a `.env` for secrets.
2. Import the cache profile "With caching proxy" and enable purging to `varnish:80`.
3. Measure: `curl -I` on a public page twice (headers `Age`, `X-Cache-Rule`), then modify an image and verify the purge.
4. Backup (`pg_dump` + blobs) and restore in a fresh stack.

**Expected result**: the second request is served by Varnish; the restore yields an identical site.

# 68. TP9 — Migrate a project from 6.1 to 6.2

1. On a copy of the project and database: upgrade `Products.CMFPlone` to `6.2.x`, update constraints (`https://dist.plone.org/release/6.2-latest/constraints.txt`), and run `make backend-build`.
2. Convert each custom package from a shared namespace to native namespaces (`switch-to-pep420`), all at once; rebuild; verify the wheel.
3. Start, run `@@plone-upgrade`, check that `plone.app.layout` is enabled, that the Diazo theme renders correctly with lxml 6, and that TinyMCE 8 works.
4. Rebuild the catalog if necessary, compare the number of objects before and after, then only pack.

**Expected result**: no more `DeprecationWarning` related to `pkg_resources` in the logs; the overview view shows 6.2.x; tests pass.

# 69. Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'plone.xxx'` on startup | mix of `pkg_resources` and native namespaces | convert the entire namespace, or use `horse-with-no-namespace` via pip; Buildout 5 |
| ZCML of a module not loaded | missing `plone.autoinclude.plugin` entry point and no `zcml_package_includes` | add the entry point; use `module =` if the name differs |
| theme, templates, or profiles missing from the wheel | `package-data` not declared | `[tool.setuptools.package-data]`, verify with `python -m build` |
| `Unauthorized` in a `zconsole` script | no security manager | `newSecurityManager(None, system)`, `makerequest(app)` |
| nothing is registered after a script | missing `transaction.commit()` | explicit commit |
| catalog does not "see" objects created in the same script | deferred indexing queue | `processQueue()` before measuring |
| `ContentProviderLookupError: plone.htmlhead` | rendering a page outside acquisition chain | `view.__of__(context)`, real request |
| permissions do not change after workflow modification | role mapping not recalculated | Update security settings / `updateRoleMappings()` |
| a `Bool` field cannot be unchecked | `required=True` by default | `required=False` |
| all instances of a type share the same list | `default=[]` | `defaultFactory` |
| `z3c.jbot` override is ignored | file added without restart, or wrong name | restart; name = path pointed to by original `.pt` |
| write denied, "Confirm action" page | missing CSRF token | `@@authenticator`, `safeWrite`, `IDisableCSRFProtection` |
| Cache panel does not exist | `plone.app.caching` not installed or site created "advanced" without cache | add the package, import `profile-plone.app.caching:default` |
| comments disappeared after 6.1 | `plone.app.discussion` not declared | add the dependency, enable the module |
| 6.1 → 6.2 migration leaves a broken theme | lxml 6 | fix Diazo rules, check theme HTML |
| 413 on uploading a large file | proxy or Waitress limit | `client_max_body_size`, `max_request_body_size` |
| frequent `ConflictError` | concurrent writes on the same object (counters, catalog) | smaller batches, `BTrees`, cache, fewer threads |
| empty site right after upgrading to 6.0 | Dexterity root not migrated | run `@@plone-upgrade` |

# 70. Reference commands

```bash
# projet Cookieplone
uvx cookieplone project            # générer
make install                       # backend (+ frontend)
make backend-start                 # 8080 ; make frontend-start → 3000
make backend-build                 # réinstaller après changement de dépendances
make backend-create-site           # (re)créer le site
make -C backend console            # zconsole debug
make format lint check test i18n   # qualité, tests, traductions
make build-images ; make -C devops help

# pip seul
python3 -m venv venv && venv/bin/pip install -c https://dist.plone.org/release/6-latest/constraints.txt Plone pipx
venv/bin/pipx run cookiecutter -f --no-input --config-file instance.yaml gh:plone/cookiecutter-zope-instance
venv/bin/runwsgi -v instance/etc/zope.ini
venv/bin/zconsole debug instance/etc/zope.conf
venv/bin/zconsole run instance/etc/zope.conf script.py
venv/bin/addzopeuser -c instance/etc/zope.conf admin 'secret'
venv/bin/plone-exporter instance/etc/zope.conf Plone /tmp/export
venv/bin/plone-importer instance/etc/zope.conf Plone /tmp/export

# conteneurs
docker run -d --name backend -e SITE=Plone -e TYPE=classic -p 8080:8080 plone/plone-backend:6.2

# plonecli
uvx --from plonecli plonecli create addon collective.x
plonecli add content_type | behavior | view | viewlet | form | vocabulary | controlpanel | theme_barceloneta | mockup_pattern | restapi_service | upgrade_step

# espaces de noms natifs
uvx --from plone.meta switch-to-pep420 --no-tests .
uvx --from build pyproject-build && unzip -l dist/*.whl

# REST
curl -s http://localhost:8080/Plone/@search?portal_type=Document -H "Accept: application/json" --user admin:admin | jq .
```

Useful URLs in a site: `/@@overview-controlpanel`, `/prefs_install_products_form`, `/portal_registry`, `/@@dexterity-types`, `/@@manage-viewlets`, `/@@manage-portlets`, `/@@inspect-relations`, `/@@caching-controlpanel`, `/@@maintenance-controlpanel`, `/@@redirection-controlpanel`, `/@@tinymce-controlpanel`, `/@@imaging-controlpanel`, `/@@plone-upgrade`, `/@@test-rendering`, `/@@images-test`, `/manage_main` (ZMI), `/portal_setup`, `/portal_workflow`, `/error_log`.

# 71. What to Remember

```text
Python 3.10–3.14
  │
ZODB (FileStorage | ZEO | RelStorage) + blobs + catalogue
  │
Zope 6 : ZPublisher (traversal, acquisition), AccessControl, ZCA (interfaces, adaptateurs, utilitaires, événements), Chameleon
  │
CMF : types (FTI), DCWorkflow, GenericSetup
  │
plone.base → cœur plone.* / plone.app.* → Products.CMFPlone → plone.api, plone.restapi, distributions, modules du cœur → Plone
  │                                           │
Classic UI (vues, viewlets, portlets, Barceloneta, Diazo, Mockup, TinyMCE 8)   Volto 19 (React, blocs) via ++api++
```

1. **Plone is a stack**: Knowing which layer a problem belongs to (ZODB, Zope, CMF, Plone, interface) is half the diagnosis.
2. **Everything is a named component** on interfaces, a layer, and a permission; you override, you don't modify.
3. **The schema drives everything**: forms, validation, REST serialization; behaviors and directives enrich it without touching the class.
4. **Persistent configuration goes through GenericSetup and the registry**; changes on an existing site go through **migration steps**, never by reinstalling.
5. **Security is in the objects**: permissions by workflow state, global and local roles, access checks.
6. **The catalog is for not waking up objects**: index what you search for, columnize what you display.
7. **Classic UI or Volto** is a project choice, not a technical choice of the backend, which remains the same.
8. **Cookieplone + uv + constraints `dist.plone.org`** is the standard installation path; pip and Buildout 5 remain possible.
9. **Repeat any migration on a copy**, from least destructive to most irreversible, packing last.
10. **Plone 6.2 = native namespaces**: a namespace converts to a block, and `pkg_resources` disappears from your code.

# 72. References

Official Plone 6 documentation (CC BY 4.0):

```text
https://6.docs.plone.org/
https://6.docs.plone.org/install/create-project-cookieplone.html
https://6.docs.plone.org/admin-guide/
https://6.docs.plone.org/backend/
https://6.docs.plone.org/classic-ui/
https://6.docs.plone.org/deployment/
https://6.docs.plone.org/plone.api/
https://6.docs.plone.org/plone.restapi/docs/source/
https://6.docs.plone.org/volto/
https://6.docs.plone.org/backend/upgrading/version-specific-migration/upgrade-to-62.html
https://6.docs.plone.org/conceptual-guides/
https://6.docs.plone.org/reference-guide/cookieplone-make-commands.html
```

Trainings and versions:

```text
https://training.plone.org/            (Mastering Plone 6, Theming Classic UI, Deployment, Effective Volto)
https://plone.org/download/releases/6.2.0
https://dist.plone.org/release/6.2-latest/
https://plone.org/news-and-events/news/news-for-2026/plone-6-2-is-here
https://github.com/plone/cookieplone      https://github.com/plone/cookiecutter-zope-instance
https://github.com/plone/pytest-plone     https://github.com/plone/meta
https://plone.github.io/mockup/           https://docs.diazo.org/
https://zope.readthedocs.io/              https://zodb.org/
https://zopecomponent.readthedocs.io/     https://z3cform.readthedocs.io/
```

See also:

- [[Plone pyproject tooling]]
- [[ZC.Buildout]]
- [[Tal et Metal]]
- [[Docker]]
- [[Internationalisation]]
- [[Pyramid]]
