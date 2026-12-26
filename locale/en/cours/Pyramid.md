---
schema_version: 1
uid: 01M02EX5C3XJFHTHASQQK80S9Y
titre: Pyramid
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- developpement-web
- python
- pyramid
resume: 'In-depth course on Pyramid 2.1: WSGI architecture and request cycle, configuration, routes, views, traversal, modern security, sessions/CSRF, Deform, SQLAlchemy/ZODB, LDAP/OIDC, tests, migration and deployment.'
niveau: avance
prerequis:
- '[[Python]]'
- '[[HTTP]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-14
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C30AQ42BWV7D8MBK5K
empreinte_source: becdeff7c89cd38c7290ce5c36bffb60
---

> [!tip] Long version
> This course is also available as a 10-chapter book: [[Pyramid — Sommaire]]; its unique contributions are covered in [[Pyramid — Compléments 2026]].

# Pyramid

> [!abstract] Goal
> Build a Web application with Pyramid 2.1 while understanding what the framework does: WSGI, declarative configuration, routes and traversal, views and rendering, modern security (security policy, permissions, CSRF), sessions, forms with Deform, persistence with SQLAlchemy or ZODB, LDAP and OIDC authentication, testing, and deployment.

See also: [[Python]], [[Deform]], [[SQLAchemy]], [[ZC.Buildout]], [[OAuth OpenID]], [[LDAP]], [[Apache]].

> [!info] Reference version
> This course is updated for **Pyramid 2.1**, released in March 2026. Pyramid 2.1 requires **Python 3.10 or newer** and officially supports Python 3.10 through 3.14. The development branch of Pyramid may already document features intended for a future 2.2 release: these should not be considered available in the stable 2.1 release until they are published.

Pyramid is a Python web framework from the **Pylons Project**. It follows the historical idea:

> **Start small, finish big.**

It provides few mandatory decisions but many extension points. You can thus build:

- a small WSGI application in a single file;
- an HTTP API;
- an HTML application with Jinja2 or Chameleon;
- a large business application with SQLAlchemy;
- a resource-oriented application with traversal and ZODB;
- an application integrated with LDAP, OpenID Connect, or a single sign-on (SSO);
- a service where nearly all components are replaceable.

Pyramid is therefore less of a "framework with a single way of doing things" and more of a **composition framework**.

See also: [[Python]], [[HTTP]], [[Deform]], [[LDAP]], [[OAuth OpenID]], [[SQLAchemy]], [[Docker]].

---

# Table of contents

1. Pyramid and its positioning
2. Installation and project creation
3. Architecture and configuration cycle
4. Requests and responses
5. URL dispatch and routes
6. Views, renderers, and templates
7. Traversal and resources
8. Sessions, cookies, and CSRF
9. Modern authentication and authorization
10. Forms and Deform
11. Persistence: SQLAlchemy, transactions, and ZODB
12. LDAP, OpenID Connect, and enterprise authentication
13. Tweens, events, subscribers, and request methods
14. Static files, i18n, logging, and configuration
15. Testing
16. Pyramid diagnostic tools
17. WSGI deployment and reverse proxy
18. Docker and operations
19. Performance and caching
20. Security hardening
21. Migrating an old Pyramid 1.x project
22. Production project architecture
23. Practical exercises
24. Final checklist
25. References

---

# 1. Pyramid and its positioning

## 1.1 What is Pyramid?

Pyramid is a **WSGI web framework** written in Python. Its core handles, among other things:

- transforming a WSGI request into a `Request` object;
- selecting a view;
- producing a `Response`;
- performing URL routing;
- performing traversal in a resource tree;
- managing renderers;
- configuring sessions;
- providing an extensible security model;
- executing internal middlewares called **tweens**;
- publishing events;
- integrating extensions via `config.include()`.

Pyramid intentionally does not provide:

- a mandatory ORM;
- a mandatory database;
- a mandatory template engine;
- a complete business authentication solution;
- a mandatory production HTTP server.

This lack of imposed choices is a core property of Pyramid.

## 1.2 History

The simplified history is as follows:

1. **Pylons** was a Python web framework from the early 2000s.
2. **repoze.bfg**, originating from the Repoze/Zope ecosystem, offered a highly flexible approach to routing, traversal, and security.
3. repoze.bfg became **Pyramid** in 2011.
4. Pyramid became the main framework of the **Pylons Project**.
5. Pyramid 2.0 removed Python 2 and modernized, notably, the security system.
6. Pyramid 2.1, released in 2026, modernizes Python compatibility and the project's tooling.

The Zope heritage explains several concepts still encountered today:

- traversal;
- ACLs attached to resources;
- declarative configuration;
- ZODB;
- very fine-grained extensibility.

## 1.3 Pyramid, Flask, Django, and FastAPI

A simplified comparison:

| Framework | Dominant Positioning | Imposed ORM | Native ASGI | Philosophy |
|---|---|---:|---:|---|
| Pyramid | General-purpose, extensible web framework | No | No, WSGI | Composition |
| Flask | Micro-framework, WSGI | No | No | Minimalism |
| Django | Integrated framework | Django ORM | Primarily WSGI/ASGI | Batteries included |
| FastAPI | Typed API | No | Yes | API/ASGI/type hints |

This does not imply that one framework is inherently "better."

Pyramid is particularly interesting when:

- the application has a specific business architecture;
- we want to precisely choose the components;
- traversal or resource-based ACLs are useful;
- the application has existed for a long time in the Pylons/Zope ecosystem;
- we want to stay within WSGI;
- stability and explicit configuration matter more than current trends.

## 1.4 WSGI: The Fundamental Contract

Pyramid produces a **WSGI application**.

A WSGI application is conceptually a callable:

```python
from collections.abc import Callable

WSGIApp = Callable
```

In practice, the server provides:

- an `environ` dictionary describing the request;
- a `start_response` function;
- the application returns an iterable of bytes.

Pyramid encapsulates this protocol in more ergonomic objects, primarily WebOb `Request` and `Response`.

> [!important]
> **Pyramid 2.1 remains a WSGI framework.** It should not be presented as a native ASGI framework. For needs highly oriented toward WebSocket, persistent connections, or full `asyncio` concurrency, an ASGI framework may be more natural. Alternatively, one can separate the architecture into multiple services.

---

## 1.5 Guiding Thread: A Member Management Application

To avoid learning Pyramid as a succession of isolated APIs, we will use a **guiding thread**. Imagine an internal member management application. It must allow an authenticated user to view a profile, a manager to modify it, and an administrator to create or deactivate accounts. Application data lives in PostgreSQL; some identity information comes from an LDAP directory; web authentication can be handled directly by the application in a simple environment, but in a modern organization it is often delegated to an OpenID Connect provider connected to the directory.

This scenario is interesting because it forces us to encounter almost all the important components of Pyramid without inventing artificial examples: routes, views, forms, permissions, sessions, transactions, external services, tests, and deployment. It also shows why Pyramid is often appreciated in older or complex business applications: it does not impose a single data architecture or authentication mechanism.

At first, the application can be minimal:

```python
from pyramid.config import Configurator
from pyramid.response import Response


def home(request):
    return Response("Gestion des membres")


def main(global_config, **settings):
    with Configurator(settings=settings) as config:
        config.add_route("home", "/")
        config.add_view(home, route_name="home")
        return config.make_wsgi_app()
```

This code suffices to understand an essential idea: the `main()` factory **composes** a WSGI application. Once `make_wsgi_app()` is called, the result is a callable object that a WSGI server can invoke for each HTTP request. Thus, we can read Pyramid in two phases: first a configuration phase, then an execution phase.

When the project grows, we no longer want to put everything in `__init__.py`. We distribute responsibilities:

```text
members/
├── __init__.py        # application factory
├── routes.py          # noms et patterns d'URL
├── security.py        # identité et permissions
├── models/            # persistance
├── services/          # règles métier
├── views/             # adaptation HTTP -> métier
├── templates/         # HTML
└── tests/
```

This separation is not a requirement of the framework. It's an architectural decision. Pyramid merely provides composition mechanisms, such as `config.include()`, registries, view decorators, and interfaces. This freedom is powerful, but it also means a team must document its conventions.

The first principle of the course will therefore be: **a Pyramid view must remain an HTTP boundary, not become the entire application**. A view receives a request, retrieves the necessary data, calls a business service, and constructs a response. Rules for creating a member, choosing an initial role, or verifying a business constraint must live elsewhere to remain testable without an HTTP server.

We will gradually evolve the following flow:

```text
navigateur
   |
   v
route Pyramid
   |
   v
vue
   |
   +--> identité / permission
   +--> validation du formulaire
   +--> service métier
   +--> transaction SQLAlchemy
   +--> LDAP ou OIDC si nécessaire
   |
   v
renderer HTML ou JSON
```

At each chapter, we will add a piece without losing sight of this overall flow. This is a better way to learn Pyramid than memorizing `add_route`, `view_config`, `request.session`, or `ACLHelper` independently.

---

## 1.6 Is Pyramid Still a Good Choice in 2026?

Pyramid is not the most visible Python framework in recent tutorials, but this visibility should not be confused with its technical relevance. It remains particularly interesting when an application needs a **stable, WSGI, highly composable, and non-prescriptive framework**. Projects combining HTML, APIs, SQLAlchemy, ZODB, LDAP, ACL, or historical Pylons Project extensions can benefit from this continuity.

Conversely, if the primary need is a small native asynchronous API with WebSocket and an ASGI-focused ecosystem, an ASGI framework may be more direct. If the team wants an integrated platform that immediately provides ORM, administration, forms, and strong conventions, Django reduces the number of decisions more. Pyramid occupies a different space: it provides composition mechanisms without imposing everything else.

This characteristic also explains why the framework requires more understanding at the beginning. Two Pyramid projects can choose different persistences, renderers, and security models. Therefore, project documentation and team conventions are more important than in a highly prescriptive framework.

Pyramid's stability is an advantage for business applications whose lifespan is measured in years. Pyramid 2.1, released in March 2026, modernizes Python support up to 3.14 while preserving the framework's core concepts. This allows gradual modernization of an old project instead of rewriting it solely to follow a framework trend.

The final choice criterion should remain the total cost: team skills, operational constraints, existing dependencies, data model, async needs, and maintenance duration. Pyramid excels when valuing **explicit composition and long-term compatibility**.

---

# 2. Installation and Project Creation

## 2.1 Prerequisites

For Pyramid 2.1:

- Python >= 3.10;
- a virtual environment;
- `pip` or a modern package manager compatible with Python packages;
- Git for a real project.

Verification:

```bash
python3 --version
```

## 2.2 Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools
```

On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools
```

The name `.venv` helps keep the environment associated with the project.

## 2.3 Install Pyramid

```bash
python -m pip install "pyramid==2.1"
```

Verification:

```bash
python -c "import pyramid; print(pyramid.__version__)"
```

Depending on Pyramid's packaging, `__version__` is not always the most robust API for querying a version. The generic Python method is:

```bash
python -c "from importlib.metadata import version; print(version('pyramid'))"
```

## 2.4 First Application in a File

Let's create `app.py`:

```python
from wsgiref.simple_server import make_server

from pyramid.config import Configurator
from pyramid.response import Response


def hello(request):
    return Response("Bonjour Pyramid !")


def make_app():
    with Configurator() as config:
        config.add_route("home", "/")
        config.add_view(hello, route_name="home")
        return config.make_wsgi_app()


if __name__ == "__main__":
    app = make_app()
    server = make_server("127.0.0.1", 6543, app)
    server.serve_forever()
```

Then:

```bash
python app.py
```

This method is excellent for understanding Pyramid, but a real application will generally be packaged.

## 2.5 `pcreate` is obsolete and removed

Old Pyramid tutorials use:

```bash
pcreate -s starter mon_projet
```

This command belongs to the old Pyramid scaffolds. **`pcreate` was removed with Pyramid 2.0.**

The Pylons Project now recommends the official cookiecutter.

## 2.6 Official cookiecutter

Installation:

```bash
python -m pip install cookiecutter
```

For Pyramid 2.1, explicitly use the corresponding branch:

```bash
cookiecutter gh:Pylons/pyramid-cookiecutter-starter --checkout 2.1-branch
```

The generator offers, among other things:

### Template

- Jinja2;
- Chameleon;
- Mako.

### Backend

- `none`;
- `sqlalchemy`;
- `zodb`.

These choices also have an architectural consequence:

- `none`: URL dispatch;
- `sqlalchemy`: SQLAlchemy + Alembic + URL dispatch;
- `zodb`: ZODB + traversal.

## 2.7 Project creation example

```bash
cookiecutter gh:Pylons/pyramid-cookiecutter-starter --checkout 2.1-branch
cd mon_projet
python3 -m venv .venv
.venv/bin/pip install --upgrade pip setuptools
.venv/bin/pip install -e ".[testing]"
.venv/bin/pytest
.venv/bin/pserve development.ini --reload
```

The current cookiecutter uses modern packaging with `pyproject.toml`.

## 2.8 Typical structure

A common structure:

```text
mon_projet/
├── development.ini
├── production.ini
├── pyproject.toml
├── README.txt
├── mon_projet/
│   ├── __init__.py
│   ├── routes.py
│   ├── security.py
│   ├── models/
│   ├── views/
│   ├── templates/
│   └── static/
└── tests/
```

This is not a structure imposed by Pyramid's core. It's a useful convention.

---

# 3. Architecture and configuration cycle

## 3.1 The role of `Configurator`

The central point is `pyramid.config.Configurator`.

```python
from pyramid.config import Configurator


def main(global_config, **settings):
    with Configurator(settings=settings) as config:
        config.add_route("home", "/")
        config.scan(".views")
        return config.make_wsgi_app()
```

The configurator accumulates **configuration actions** and makes them effective during the implicit `commit` or `make_wsgi_app()`.

## 3.2 Why this configuration phase?

It allows Pyramid to:

- detect certain incompatible configurations;
- combine extensions;
- introspect routes and views;
- separate the application composition phase from the request processing phase.

## 3.3 Imperative configuration

Everything can be declared in Python:

```python
from pyramid.config import Configurator
from pyramid.response import Response


def home(request):
    return Response("Accueil")


def make_app():
    with Configurator() as config:
        config.add_route("home", "/")
        config.add_view(home, route_name="home")
        return config.make_wsgi_app()
```

## 3.4 Declarative configuration with decorators

```python
from pyramid.view import view_config


@view_config(route_name="home", renderer="json")
def home(request):
    return {"message": "Bonjour"}
```

For Pyramid to discover this decorator:

```python
config.scan(".views")
```

Pyramid uses **Venusian** to attach configuration metadata to decorated objects.

> [!tip]
> In a large application, it's often preferable to limit `scan()` to specific modules/packages rather than blindly scanning the entire project.

## 3.5 `config.include()`

An extension or a local module can expose:

```python
def includeme(config):
    config.add_route("health", "/health")
```

Then:

```python
config.include(".health")
```

This pattern allows building a modular application:

```python
def main(global_config, **settings):
    with Configurator(settings=settings) as config:
        config.include(".routes")
        config.include(".security")
        config.include(".db")
        config.scan(".views")
        return config.make_wsgi_app()
```

## 3.6 Parameters and `.ini` files

Pyramid is often loaded via PasteDeploy:

```ini
[app:main]
use = egg:mon_projet
app.secret = change-me
sqlalchemy.url = postgresql+psycopg://user:pass@db/app

[server:main]
use = egg:waitress#main
listen = 127.0.0.1:6543
```

The factory:

```python
def main(global_config, **settings):
    secret = settings["app.secret"]
```

Values in an `.ini` file are essentially strings. Therefore, explicit conversion is required:

```python
from pyramid.settings import asbool


debug_enabled = asbool(settings.get("app.debug", "false"))
```

## 3.7 Do not store secrets in Git

A committed `production.ini` file must not contain:

- database password;
- cookie secret;
- API token;
- LDAP bind password;
- private key.

A possible strategy is to inject secrets via environment variables at startup and then build the settings.

Minimal example:

```python
import os


def require_env(name):
    value = os.environ.get(name)
    if not value:
        raise RuntimeError(f"Variable requise absente : {name}")
    return value
```

For an important project, a secrets manager is preferable to a simple `.env` distributed across machines.

---


## 3.8 From process startup to view call

A point often overlooked in web tutorials is the difference between what happens **once at startup** and what happens **on each request**. This distinction is fundamental with Pyramid.

At startup, the server loads the application from the PasteDeploy configuration. The factory receives `global_config` and the parameters from `[app:main]`, builds a `Configurator`, includes components, scans decorators, and creates the WSGI application. This work should not be repeated for each request.

```text
processus démarre
      |
      v
lecture production.ini
      |
      v
main(global_config, **settings)
      |
      +--> config.include(...)
      +--> config.add_route(...)
      +--> config.scan(...)
      |
      v
make_wsgi_app()
```

Then, for each request, the server calls the WSGI application. Pyramid creates a `Request` object, executes the tween chain, finds the route and view, checks predicates and permissions, calls the view, optionally transforms its return value via a renderer, and returns a WSGI response.

```text
HTTP request
    |
    v
Request WebOb
    |
    v
tweens
    |
    v
route / traversal
    |
    v
view lookup
    |
    +--> security
    +--> view predicates
    |
    v
view callable
    |
    v
renderer / Response
    |
    v
HTTP response
```

This reading explains several behaviors that may seem magical at first. The decorator `@view_config` does not immediately register the view when we write the code; it attaches metadata, which is then collected by `config.scan()` during configuration. Similarly, `config.include(".routes")` is not merely a decorative import: it allows a submodule to explicitly participate in the application composition via an `includeme(config)` function.

Let's take a well-structured application:

```python
# routes.py

def includeme(config):
    config.add_route("members", "/members")
    config.add_route("member", "/members/{member_id}")
```

```python
# __init__.py
from pyramid.config import Configurator


def main(global_config, **settings):
    with Configurator(settings=settings) as config:
        config.include(".routes")
        config.include(".security")
        config.include(".db")
        config.scan(".views")
        return config.make_wsgi_app()
```

The value of such a structure becomes apparent when the project contains dozens of routes. Each module can expose its `includeme()` function, and the application factory becomes a table of contents for the architecture.

It's also important to understand Pyramid's **registry**. It contains the components configured for the application. Rather than importing a global singleton everywhere, we can register utilities, request methods, or services in the registry. This mechanism promotes extensions and testing, but it shouldn't be used as an excuse to hide all dependencies. In business code, an explicit constructor is often more readable than an opaque lookup in the registry.

Another important point is configuration conflicts. Pyramid accumulates actions and then resolves them. If two configuration pieces claim to register an incompatible version of the same element, the framework can produce a configuration error at startup rather than leaving an ambiguous situation in production. This philosophy explains the historical separation between **configuration time** and **runtime**.

Finally, this architecture enables introspection. Commands like `proutes`, `pviews`, or `ptweens` can describe what Pyramid has actually built. In a complex application, this is often more reliable than reading the source code alone: multiple packages can contribute to the configuration via `include()` and scans.

---

# 4. Requests and Responses

## 4.1 The `request` object

A view typically receives a `pyramid.request.Request` object, based on WebOb.

Useful attributes:

```python
def inspect_request(request):
    return {
        "method": request.method,
        "path": request.path,
        "url": request.url,
        "query": request.GET.mixed(),
        "content_type": request.content_type,
        "accept": str(request.accept),
        "user_agent": request.user_agent,
    }
```

## 4.2 Query String and Form

For a URL:

```text
/search?q=pyramid&page=2
```

```python
q = request.GET.get("q", "")
page = int(request.GET.get("page", "1"))
```

For a URL-encoded form:

```python
username = request.POST.get("username")
```

`request.params` merges some GET/POST parameters. This convenience can make the origin of a value ambiguous. In sensitive code, we often prefer to explicitly use `request.GET` or `request.POST`.

## 4.3 JSON

```python
from pyramid.httpexceptions import HTTPBadRequest


def api_view(request):
    try:
        payload = request.json_body
    except ValueError as exc:
        raise HTTPBadRequest("JSON invalide") from exc
    return {"received": payload}
```

With:

```python
@view_config(route_name="api", request_method="POST", renderer="json")
def api_view(request):
    ...
```

## 4.4 Headers

```python
request.headers.get("Authorization")
request.headers.get("If-Match")
request.headers.get("X-Request-ID")
```

Never trust a header simply because it exists. Some headers are only reliable if they have been cleaned and rewritten by our trusted reverse proxy.

## 4.5 Responses

Text response:

```python
from pyramid.response import Response


def text_view(request):
    return Response("Bonjour", content_type="text/plain", charset="utf-8")
```

JSON via renderer:

```python
@view_config(route_name="status", renderer="json")
def status(request):
    return {"status": "ok"}
```

## 4.6 HTTP Exceptions

Pyramid provides exceptions that also serve as HTTP responses:

```python
from pyramid.httpexceptions import (
    HTTPBadRequest,
    HTTPForbidden,
    HTTPFound,
    HTTPNotFound,
)
```

Example:

```python
if item is None:
    raise HTTPNotFound("Objet introuvable")
```

Redirection:

```python
return HTTPFound(location=request.route_url("home"))
```

## 4.7 Don't Confuse Validation and Parsing

This code is insufficient:

```python
age = int(request.POST["age"])
```

We need to define:

- expected type;
- bounds;
- length;
- format;
- allowed values;
- behavior in case of absence;
- errors returned to the client.

For complex forms, see [[Deform]].

---

## 4.8 Properly Reading an HTTP Request

The `request` object is convenient to the point that we might forget it represents a concrete HTTP request. Before using `request.params` everywhere, we must choose the source appropriate to the operation's semantics.

A query string is well-suited for filters and navigation parameters:

```text
GET /members?status=active&page=2
```

We then read:

```python
status = request.GET.get("status")
page = int(request.GET.get("page", "1"))
```

An HTML form with `application/x-www-form-urlencoded` or `multipart/form-data` is found in `request.POST`. For a JSON API, we use `request.json_body`, explicitly handling content and schema errors. `request.params` merges multiple sources and can be convenient for small uses, but this merging can obscure the origin of a value in sensitive code.

Headers also have their own semantics. `Accept` expresses what the client wishes to receive; `Content-Type` describes the sent body. Confusing the two leads to `415 Unsupported Media Type` responses or inconsistent content negotiation.

The HTTP body is not always small. For uploads or exposed APIs, the maximum size must be limited at the reverse proxy and/or application level. Blindly loading hundreds of megabytes into memory in a WSGI worker is a simple way to cause a denial of service.

### Responses and status codes

A good handler does not return `200 OK` for everything. Some guidelines:

```text
200 OK             lecture ou mutation avec corps de réponse
201 Created        ressource créée
204 No Content     succès sans corps
302/303            redirection navigateur selon le flux
400 Bad Request    requête syntaxiquement ou structurellement invalide
401 Unauthorized   authentification requise/échouée selon le mécanisme
403 Forbidden      identité connue mais action interdite
404 Not Found      ressource absente ou volontairement masquée
409 Conflict       conflit avec l'état courant
422                validation sémantique selon convention d'API
```

For our member creation API, a JSON API might do:

```python
@view_config(route_name="members", request_method="POST", renderer="json")
def create_member(request):
    command = parse_member_command(request.json_body)
    member = request.member_service.create(command)
    request.response.status_int = 201
    request.response.location = request.route_url(
        "member", member_id=member.id
    )
    return member.to_dict()
```

The `Location` header makes the result more explicit. For an HTML form, the **POST/Redirect/GET** pattern prevents accidental form resubmission on refresh:

```text
POST /members/new
   -> validation + commit
   -> 303 /members/42
GET /members/42
```

Pyramid's HTTP exceptions allow coding this flow in a readable way. Their names might surprise beginners: raising `HTTPFound` or `HTTPNotFound` does not indicate an unexpected Python error, but a supported HTTP control mechanism handled by the framework.

### External data and trust

Everything coming from `request` must be considered untrusted: path parameters, query strings, JSON, cookies, headers, and files. Even a header normally added by a reverse proxy can be forged if the application is accessible directly. Validation must therefore be placed at the correct boundary and never rely solely on the browser interface.

This discipline simplifies the rest of the course: routing identifies the operation, the input layer converts HTTP data into valid Python types, and the domain works with already normalized objects.

---

# 5. URL dispatch and routes

## 5.1 Adding a route

```python
config.add_route("home", "/")
config.add_route("user", "/users/{user_id}")
```

A route associates:

- a name;
- a pattern;
- optionally, predicates.

## 5.2 Route parameters

```python
@view_config(route_name="user", renderer="json")
def user_view(request):
    user_id = request.matchdict["user_id"]
    return {"user_id": user_id}
```

## 5.3 Generating URLs

Do not manually concatenate URLs:

```python
url = request.route_url("user", user_id="42")
path = request.route_path("user", user_id="42")
```

Advantage: if the pattern changes, calls remain consistent.

## 5.4 HTTP method predicate

```python
@view_config(
    route_name="user",
    request_method="GET",
    renderer="json",
)
def get_user(request):
    ...
```

```python
@view_config(
    route_name="user",
    request_method="DELETE",
    renderer="json",
)
def delete_user(request):
    ...
```

## 5.5 Other predicates

Pyramid can select a view based on:

- route;
- method;
- `request_param`;
- header;
- content type;
- accept;
- permission;
- context;
- request class;
- custom predicates.

The mechanism is powerful, but too many selection rules make the system difficult to understand.

## 5.6 Pattern and constraints

Example:

```python
config.add_route("article", "/articles/{id:\\d+}")
```

Then:

```python
article_id = int(request.matchdict["id"])
```

Route constraints do not replace business validation.

## 5.7 Route factory and context

A route can produce a context:

```python
class ArticleResource:
    def __init__(self, request):
        self.request = request


config.add_route(
    "article",
    "/articles/{id}",
    factory=ArticleResource,
)
```

This is useful for aligning URL dispatch with context-based security.

## 5.8 404 view

```python
from pyramid.view import notfound_view_config


@notfound_view_config(renderer="templates/404.pt")
def not_found(request):
    request.response.status = 404
    return {}
```

## 5.9 Exception view

```python
from pyramid.view import exception_view_config


@exception_view_config(ValueError, renderer="json")
def value_error(exc, request):
    request.response.status = 400
    return {"error": str(exc)}
```

In production, do not directly return internal exception details to the client, as they might reveal secrets or system structure.

---


## 5.10 Read routing as an HTTP contract

A route is not just a way to match a string to a function. It represents part of the **HTTP contract** of the application. For our members application, we can start with:

```python
def includeme(config):
    config.add_route("members", "/members")
    config.add_route("member", "/members/{member_id}")
```

Then distinguish operations using view predicates:

```python
from pyramid.view import view_config


@view_config(route_name="members", request_method="GET", renderer="json")
def list_members(request):
    ...


@view_config(route_name="members", request_method="POST", renderer="json")
def create_member(request):
    ...
```

The same URL pattern can therefore participate in multiple operations depending on the HTTP method, headers, context, or other predicates. It is generally preferable to make this contract explicit rather than writing a large view that manually inspects `request.method`.

Captured parameters from the pattern are found in `request.matchdict`. They remain **strings** however. If `{member_id}` must be an integer, the code must convert it and properly handle failure:

```python
from pyramid.httpexceptions import HTTPNotFound


def get_member_id(request):
    try:
        return int(request.matchdict["member_id"])
    except (KeyError, ValueError):
        raise HTTPNotFound()
```

This conversion can be centralized in an adaptation layer or a predicate, but it's important to avoid letting unvalidated external values propagate all the way to the ORM.

Reverse URL generation is equally important as matching:

```python
url = request.route_url("member", member_id=42)
```

Hard-coding paths such as `f"/members/{member.id}"` throughout the application makes it easy to break links when a route is renamed. The **route name** serves as a stable internal API. The URL pattern can change without requiring updates to every template and service.

Pyramid also clearly separates **views** from **renderers**. A view can return a dictionary:

```python
@view_config(route_name="member", renderer="members/member.pt")
def member_view(request):
    member = request.services.members.get(request.matchdict["member_id"])
    if member is None:
        raise HTTPNotFound()
    return {"member": member}
```

The renderer then transforms this dictionary into an HTML response. For a JSON API, the same principle becomes:

```python
@view_config(route_name="member_api", renderer="json")
def member_api(request):
    return {"id": member.id, "name": member.display_name}
```

This separation simplifies testing. We can call a view function with a `DummyRequest` and verify its dictionary without parsing HTML. Template tests can then focus solely on rendering.

### Chameleon, TAL, and METAL

The old Pyramid course made heavy use of Chameleon. This choice remains relevant when a project already leverages TAL/METAL or the Zope/Pylons ecosystem. TAL allows expressing transformations directly within a structurally valid HTML document, while METAL enables creating reusable macros and layouts.

Simple example:

```html
<h1 tal:content="member.display_name">Nom</h1>
<a tal:attributes="href request.route_url('members')">Retour</a>
```

A layout can expose slots with METAL to avoid duplicating HTML skeletons. Jinja2 remains a perfectly valid alternative; the choice mainly depends on existing codebases, team experience, and the need to interoperate with other projects.

The key security point is escaping. A properly used template engine normally protects ordinary text values against HTML injection, but deliberately introducing "safe" content bypasses this protection. Any user data re-injected as HTML should be considered hostile until explicitly sanitized according to a defined policy.

Finally, not all responses require rendering. A redirect or download can be expressed directly:

```python
from pyramid.httpexceptions import HTTPFound


def after_create(request, member):
    raise HTTPFound(request.route_url("member", member_id=member.id))
```

A good Pyramid view therefore chooses the appropriate abstraction: dictionary + renderer for structured content, HTTP exceptions for standard HTTP flow control, or a `Response` object when fine-grained control over status, headers, and body is needed.

---

# 6. Views, Renderers, and Templates

## 6.1 Function View

```python
@view_config(route_name="home", renderer="templates/home.pt")
def home(request):
    return {"title": "Accueil"}
```

When a renderer is configured, the returned dictionary becomes the rendering context.

## 6.2 Class View

```python
from pyramid.view import view_config


class UserViews:
    def __init__(self, request):
        self.request = request

    @view_config(route_name="users", request_method="GET", renderer="json")
    def list_users(self):
        return {"users": []}
```

Classes are useful when multiple views share:

- dependencies;
- context;
- helpers;
- common logic.

However, avoid large classes serving as monolithic controllers.

## 6.3 Renderers

Pyramid can work with:

- `json`;
- `string`;
- template engines added via extensions.

JSON example:

```python
@view_config(route_name="health", renderer="json")
def health(request):
    return {"ok": True}
```

## 6.4 Chameleon

With `pyramid_chameleon`:

```python
config.include("pyramid_chameleon")
```

Template `home.pt`:

```html
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>${title}</title>
  </head>
  <body>
    <h1>${title}</h1>
  </body>
</html>
```

Chameleon notably uses TAL/METAL.

## 6.5 Jinja2

The cookiecutter can use Jinja2 via `pyramid_jinja2`.

```python
config.include("pyramid_jinja2")
```

Example:

```html
<h1>{{ title }}</h1>
```

The Chameleon/Jinja2 choice is mainly a question of:

- existing ecosystem;
- team preferences;
- compatibility with historical projects.

## 6.6 HTML Escaping

A properly configured template engine helps escape displayed data, but this does not eliminate the need to understand the context:

- HTML;
- attribute;
- JavaScript;
- URL;
- CSS.

A safe string in one context is not automatically safe in another.

See [[HTML]], [[Javascript]], and [[Sécurité avec Python]].

## 6.7 Static Files

```python
config.add_static_view(
    name="static",
    path="mon_projet:static",
    cache_max_age=3600,
)
```

In Pyramid 2.1, the path of a static view must match a real package: using a non-existent package is deprecated.

In production, static files can be served by:

- Nginx;
- a CDN;
- an object storage;
- the application itself for simple cases.

---

# 7. Traversal and Resources

## 7.1 Two Dispatch Models

Pyramid has two main models:

### URL Dispatch

```text
URL -> route -> vue
```

### Traversal

```text
URL -> arbre de ressources -> contexte -> vue
```

They can be combined.

## 7.2 Conceptual Traversal Example

For:

```text
/projects/42/files/report.pdf
```

Pyramid can traverse successively:

```text
root
└── projects
    └── 42
        └── files
            └── report.pdf
```

Each object can:

- represent a business resource;
- provide a `__parent__`;
- provide a `__name__`;
- define a `__acl__`.

## 7.3 Simple Resource

```python
class Resource:
    def __init__(self, name, parent=None):
        self.__name__ = name
        self.__parent__ = parent
        self.children = {}

    def __getitem__(self, key):
        return self.children[key]
```

## 7.4 When to Prefer Traversal?

Traversal is particularly natural when:

- the domain is hierarchical;
- authorization depends on the resource;
- ACLs need to be inherited;
- we use ZODB;
- URLs reflect a business tree.

URL dispatch remains more familiar for many REST APIs and traditional CRUD applications.

---

## 7.5 URL Dispatch or Traversal: Reasoning by Domain

Pyramid is unusual among Python web frameworks because it treats **URL dispatch** and **traversal** as first-class models. It is therefore useful to understand their conceptual difference, not just their syntax.

With URL dispatch, we start from the URL structure:

```text
/members/{member_id}
```

Pyramid matches this structure to a route, then looks for a view. This is intuitive for REST APIs and applications where resources are identified by relatively stable routes.

With traversal, we start from a **Python resource graph**. Each URL segment serves to descend into the tree via `__getitem__`. If our domain is naturally hierarchical, for example:

```text
/projects/acme/documents/specification
```

we can represent:

```text
Root
 `-- projects
      `-- acme
           `-- documents
                `-- specification
```

The context obtained after traversal is the final resource. The view can then be chosen based on the context type and a view name, bringing the URL closer to the object model.

One of the historical benefits of traversal is **ACL inheritance**. A project can declare that a group has the `view` permission, and its documents inherit this policy unless exceptions are specified. This aligns well with document systems, CMS, and content trees. With URL dispatch, the same policy is possible, but it is usually computed by a factory or service layer rather than being directly carried by the tree.

There is no universal answer. For a modern JSON API with `/users`, `/orders/{id}`, and `/reports`, URL dispatch is often more obvious. For a document space where permissions follow a hierarchy, traversal can produce a remarkably natural model.

Pyramid even allows combining both. A route can provide a `factory` that builds the security context, while some parts of the application use full traversal. This flexibility is powerful, but the team must maintain clear conventions so that a developer knows where to look for resolution logic.

### Minimal Resource Example

```python
class Resource:
    __parent__ = None
    __name__ = None

    def __init__(self, name, parent=None):
        self.__name__ = name
        self.__parent__ = parent
        self.children = {}

    def __getitem__(self, name):
        return self.children[name]
```

The `__parent__` and `__name__` attributes allow Pyramid to reason about resource lineage. In a real application, these objects can be persisted in ZODB or built from other data.

The practical question to ask is therefore: **does my URL primarily describe an HTTP operation, or does it truly reflect a resource and permission hierarchy?** The answer guides the dispatch model.

---

# 8. Sessions, cookies, and CSRF

## 8.1 Cookies and sessions are not synonymous

A cookie is an HTTP data storage on the client side.

A session is an application-level mechanism for maintaining a logical state between requests.

A session can be:

- stored in a signed cookie;
- stored on the server with only an identifier in the cookie;
- stored in Redis;
- stored in a database;
- implemented in another way.

## 8.2 `SignedCookieSessionFactory`

```python
from pyramid.session import SignedCookieSessionFactory


def make_session_factory(secret):
    return SignedCookieSessionFactory(
        secret,
        secure=True,
        httponly=True,
        samesite="Lax",
        timeout=1200,
        reissue_time=120,
    )
```

Then:

```python
session_factory = make_session_factory(settings["session.secret"])
config = Configurator(settings=settings, session_factory=session_factory)
```

> [!warning]
> A **signed** session is not necessarily **encrypted**. The client should not be able to modify its content without detection, but it may potentially see the content. Do not place passwords, API secrets, or highly sensitive data in a session cookie.

The size is also limited by the size of HTTP cookies.

## 8.3 Using the session

```python
request.session["cart_count"] = 3
count = request.session.get("cart_count", 0)
```

Flash message:

```python
request.session.flash("Profil mis à jour", queue="success")
messages = request.session.pop_flash(queue="success")
```

## 8.4 Manual Cookies

```python
response = request.response
response.set_cookie(
    "preference",
    "compact",
    secure=True,
    httponly=True,
    samesite="Lax",
)
```

General Rules:

- `Secure` for production HTTPS;
- `HttpOnly` for cookies that JavaScript does not need to read;
- `SameSite` set according to the flow;
- the narrowest possible domain;
- the minimum necessary duration.

## 8.5 CSRF

A CSRF attack tricks a user's authenticated browser into sending an unwanted request to an application that trusts the user's cookies.

Pyramid provides a dedicated API in `pyramid.csrf`.

Configuration:

```python
from pyramid.csrf import CookieCSRFStoragePolicy


def includeme(config):
    config.set_csrf_storage_policy(
        CookieCSRFStoragePolicy(
            secure=True,
            samesite="Lax",
        )
    )
    config.set_default_csrf_options(require_csrf=True)
```

Pyramid defaults to checking unsafe methods according to the configuration.

## 8.6 Token in a Form

In a compatible template:

```html
<form method="post">
  <input type="hidden" name="csrf_token" value="${get_csrf_token()}">
  <button type="submit">Enregistrer</button>
</form>
```

For a JavaScript request, the token can be sent via the configured header, by default:

```text
X-CSRF-Token
```

## 8.7 CORS is not a universal CSRF protection

CORS primarily controls a script from another origin's ability to read or perform certain types of requests according to browser rules.

It does not replace:

- CSRF tokens;
- `SameSite`;
- `Origin` verification;
- method and content validation.

See [[HTTP]].

---

## 8.8 Designing web state before coding authentication

The old course quickly associated cookies, sessions, and authentication. In a modern application, it's useful to distinguish them from the start.

The browser stores **cookies**. Pyramid can use a signed cookie to store a session, or just an identifier to retrieve a session on the server. Authentication is something else: it involves linking the current request to an identity. Finally, authorization determines whether that identity can perform an action.

```text
cookie HTTP
   |
   v
session éventuelle
   |
   v
SecurityPolicy -> identity
   |
   v
permission -> allow / deny
```

This splitting avoids a common mistake: assuming that the presence of a `user_id` key in `request.session` is sufficient to secure the application. An identity must be loaded and revalidated. If the user has been deactivated since the session was created, the security policy must be able to refuse to recognize them.

For signed cookie sessions, the signature primarily ensures **integrity**. It does not make the content secret. Therefore, place low-sensitivity identifiers and preferences in the session, not passwords, API tokens, or confidential data. The total size should also remain small, as the cookie travels with every request.

The configuration of cookie attributes depends on the flow:

```python
SignedCookieSessionFactory(
    secret,
    secure=True,
    httponly=True,
    samesite="Lax",
)
```

`Secure` enforces HTTPS; `HttpOnly` reduces exposure to JavaScript; `SameSite` limits certain cross-site requests. None of these attributes alone replaces a CSRF strategy.

CSRF becomes concrete with our member editing form. An attacker must not be able to silently submit the administrator's browser:

```text
POST /members/42/disable
Cookie: session=...
```

The protection consists of requiring information that the hostile site cannot correctly generate, typically a CSRF token, and verifying the origin according to the chosen policy. Pyramid allows making the verification systematic for unsafe methods via `set_default_csrf_options(require_csrf=True)`.

However, it is necessary to distinguish two architectures. If the API uses a bearer token authentication explicitly sent in `Authorization` and not automatically by the browser, the CSRF threat model is different. Conversely, a classic HTML application with a session cookie must treat CSRF as a fundamental concern.

Logout also requires attention. It is not always sufficient to remove a session field; the security policy must produce the necessary headers via `forget()` or its helper. With an OIDC provider, local logout and logout at the Identity Provider are two distinct operations: closing the Pyramid session does not guarantee that the remote SSO session has disappeared.

Finally, session secrets must be managed as real production secrets: long, random, distinct across environments, injected outside of the Git repository, and renewable. A brute rotation invalidates all existing sessions; depending on the context, this consequence may be acceptable or require a transition strategy.

---

# 9. Modern Authentication and Authorization

## 9.1 Major Break since Pyramid 2.0

Older courses often use:

```python
AuthTktAuthenticationPolicy
SessionAuthenticationPolicy
ACLAuthorizationPolicy
config.set_authentication_policy(...)
config.set_authorization_policy(...)
```

These APIs are **deprecated since Pyramid 2.0**.

The modern model uses a **single Security Policy**:

```python
config.set_security_policy(policy)
```

and notably exposes:

```python
request.identity
request.authenticated_userid
request.is_authenticated
```

## 9.2 Authentication vs Authorization

### Authentication

> Who is the user?

### Authorization

> Can this identity perform this action on this resource?

Let's not mix the two.

## 9.3 Security Policy with Session

Educational example:

```python
from dataclasses import dataclass

from pyramid.authentication import SessionAuthenticationHelper
from pyramid.security import Allowed, Denied


@dataclass(frozen=True)
class User:
    id: str
    email: str
    groups: tuple[str, ...] = ()


USERS = {
    "alice": User("alice", "alice@example.org", ("editors",)),
}


class SecurityPolicy:
    def __init__(self):
        self.helper = SessionAuthenticationHelper()

    def identity(self, request):
        userid = self.helper.authenticated_userid(request)
        if userid is None:
            return None
        return USERS.get(userid)

    def authenticated_userid(self, request):
        identity = self.identity(request)
        return identity.id if identity is not None else None

    def permits(self, request, context, permission):
        identity = self.identity(request)
        if permission == "view":
            return Allowed("lecture publique")
        if permission == "edit" and identity is not None:
            if "editors" in identity.groups:
                return Allowed("membre du groupe editors")
        return Denied("permission refusée")

    def remember(self, request, userid, **kw):
        return self.helper.remember(request, userid, **kw)

    def forget(self, request, **kw):
        return self.helper.forget(request, **kw)
```

Configuration:

```python
config.set_security_policy(SecurityPolicy())
```

## 9.4 Login and Logout

```python
from pyramid.httpexceptions import HTTPFound
from pyramid.security import forget, remember
from pyramid.view import view_config


@view_config(route_name="login", request_method="POST")
def login(request):
    username = request.POST.get("username", "")
    password = request.POST.get("password", "")

    if verify_credentials(username, password):
        headers = remember(request, username)
        return HTTPFound(
            location=request.route_url("home"),
            headers=headers,
        )

    request.response.status = 401
    return request.response


@view_config(route_name="logout", request_method="POST")
def logout(request):
    headers = forget(request)
    return HTTPFound(
        location=request.route_url("home"),
        headers=headers,
    )
```

Here `verify_credentials` represents our business code.

## 9.5 Passwords

A user password should never be:

- stored in plaintext;
- encrypted in a reversible manner as the primary storage mechanism;
- hashed with SHA-256 alone;
- logged.

Use a slow, appropriate key derivation function, such as Argon2id or bcrypt depending on the environment and security policy.

Example with Argon2:

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError


ph = PasswordHasher()


def hash_password(password):
    return ph.hash(password)


def check_password(password_hash, password):
    try:
        return ph.verify(password_hash, password)
    except VerifyMismatchError:
        return False
```

## 9.6 Declarative Authorization on a View

```python
@view_config(
    route_name="document_edit",
    request_method="POST",
    permission="edit",
    renderer="json",
)
def edit_document(request):
    ...
```

Pyramid then asks the security policy whether the permission is granted for the current context.

## 9.7 ACL with `ACLHelper`

Pyramid maintains a powerful ACL model. The modern API notably uses `pyramid.authorization.ACLHelper`.

```python
from pyramid.authorization import ACLHelper, Authenticated, Everyone


class ACLSecurityPolicy:
    def __init__(self, auth_helper):
        self.auth_helper = auth_helper
        self.acl = ACLHelper()

    def identity(self, request):
        ...

    def authenticated_userid(self, request):
        identity = self.identity(request)
        return identity.id if identity else None

    def principals(self, request):
        principals = [Everyone]
        identity = self.identity(request)
        if identity is not None:
            principals.append(Authenticated)
            principals.append(f"user:{identity.id}")
            principals.extend(f"group:{g}" for g in identity.groups)
        return principals

    def permits(self, request, context, permission):
        return self.acl.permits(
            context,
            self.principals(request),
            permission,
        )

    def remember(self, request, userid, **kw):
        return self.auth_helper.remember(request, userid, **kw)

    def forget(self, request, **kw):
        return self.auth_helper.forget(request, **kw)
```

Resource:

```python
from pyramid.authorization import Allow, Everyone


class Document:
    __acl__ = [
        (Allow, Everyone, "view"),
        (Allow, "group:editors", "edit"),
    ]
```

## 9.8 `request.identity`

The main advantage of Pyramid 2.x is that identity is no longer conceptually limited to a simple list of principals.

It can be:

- an ORM object;
- a dataclass;
- a projected LDAP object;
- an object representing validated OIDC claims.

Example:

```python
identity = request.identity
if identity is not None:
    print(identity.email)
```

## 9.9 Do Not Invent an Authentication Protocol

For SSO or federated authentication, prefer standard protocols:

- OpenID Connect;
- OAuth 2.x for authorization;
- optionally SAML in some legacy SI.

See [[OAuth OpenID]].

---

## 9.10 End-to-End Security Policy

The major change between Pyramid 1.x and 2.x deserves a complete example. In the old model, an authentication policy calculated a userid and principals, then an authorization policy interpreted the ACL. Pyramid 2.x consolidates this contract into a **Security Policy**. The historical helpers remain useful, but the policy becomes the central point.

A simplified example with session authentication:

```python
from pyramid.authentication import SessionAuthenticationHelper
from pyramid.authorization import ACLHelper
from pyramid.request import RequestLocalCache


class SecurityPolicy:
    def __init__(self, user_service):
        self.helper = SessionAuthenticationHelper()
        self.acl = ACLHelper()
        self.user_service = user_service
        self.identity_cache = RequestLocalCache(self.load_identity)

    def load_identity(self, request):
        userid = self.helper.authenticated_userid(request)
        if userid is None:
            return None
        user = self.user_service.get(userid)
        if user is None or not user.enabled:
            return None
        return user

    def identity(self, request):
        return self.identity_cache.get_or_create(request)

    def authenticated_userid(self, request):
        identity = self.identity(request)
        return identity.id if identity is not None else None

    def permits(self, request, context, permission):
        identity = self.identity(request)
        principals = ["system.Everyone"]
        if identity is not None:
            principals.append("system.Authenticated")
            principals.append(f"user:{identity.id}")
            principals.extend(f"group:{g}" for g in identity.groups)
        return self.acl.permits(context, principals, permission)

    def remember(self, request, userid, **kw):
        return self.helper.remember(request, userid, **kw)

    def forget(self, request, **kw):
        return self.helper.forget(request, **kw)
```

This code is intentionally pedagogical: a real application would adapt the types, user loading, and authorization strategy. The important idea is that `request.identity` can be a genuine `User` object, not just a string. A view can then express:

```python
if request.identity is not None:
    display_name = request.identity.display_name
```

The policy revalidates the user at the time of the request. If their account is deleted or disabled, an old session is not sufficient to maintain access.

The login calls `remember()` after verifying credentials:

```python
headers = request.security.remember(user.id)
raise HTTPFound(location=request.route_url("home"), headers=headers)
```

The logout uses `forget()`. This avoids having the view know the details of the cookie or helper.

### Authorization: Permission over Role in Each View

A view should not manually request:

```python
if request.identity.role != "admin":
    ...
```

Throughout the code. Instead, declare an intention:

```python
@view_config(
    route_name="member_edit",
    permission="member:edit",
    renderer="members/edit.pt",
)
def edit_member(request):
    ...
```

The policy then decides which groups or attributes grant `member:edit`. This indirection facilitates organizational changes and testing.

ACLs are particularly suited when the permission depends on the **context**. A member may be editable by global administrators and by the manager of their organization. The context can compute an ACL from its data. If our domain uses RBAC or centralized ABAC instead, the `permits()` method can use another strategy: Pyramid does not impose ACLHelper.

### Direct Authentication, LDAP, and OIDC

The Security Policy should not itself verify an LDAP password on every request. It identifies an already established session. The login process verifies credentials or completes an OIDC flow, then stores the local identity. This avoids turning the directory into a mandatory dependency for every page viewed.

This separation also allows adding MFA or SSO without rewriting permissions. Authentication produces an identity; authorization remains a distinct problem.

---

# 10. Forms and Deform

Pyramid does not impose a forms library. In the Pylons ecosystem, **Deform + Colander** is a historical and still relevant combination.

See the full course [[Deform]].

## 10.1 Role of Libraries

```text
Pyramid
  reçoit la requête
      |
      v
Colander
  décrit et valide les données
      |
      v
Deform
  construit et rend le formulaire
```

## 10.2 Colander Schema

```python
import colander


class RegistrationSchema(colander.MappingSchema):
    email = colander.SchemaNode(colander.String())
    display_name = colander.SchemaNode(colander.String())
```

## 10.3 Deform Form

```python
import deform


schema = RegistrationSchema()
form = deform.Form(schema, buttons=("submit",))
```

## 10.4 Validation

```python
from deform.exception import ValidationFailure


try:
    appstruct = form.validate(request.POST.items())
except ValidationFailure as exc:
    html = exc.render()
```

The validated result must still pass business rules:

- email uniqueness;
- creation rights;
- password policy;
- organization status.

## 10.5 CSRF with Form

An application using authentication cookies must protect mutations. The form must therefore integrate the CSRF mechanism chosen for the application.

---

## 10.6 From Form to Business Service

Deform and Colander are easier to understand if we place them within the complete flow of a mutation. Consider creating a member. The browser sends strings; Colander deserializes and validates their format; Deform knows how to render the form and its errors; the business service then checks constraints that depend on the domain or database.

```text
request.POST
   |
   v
Deform / Colander
   |   validation syntaxique et structurelle
   v
appstruct Python
   |
   v
MemberService
   |   règles métier
   v
SQLAlchemy / transaction
```

The distinction is important. An improperly formatted email is a validation error. An email already used by an active member is a business rule dependent on the current state. Trying to encode all business logic into the Colander schema produces validators that are hard to test and tightly coupled to the database.

Simplified example:

```python
import colander


class MemberSchema(colander.MappingSchema):
    display_name = colander.SchemaNode(
        colander.String(),
        validator=colander.Length(min=2, max=120),
    )
    email = colander.SchemaNode(colander.String())
```

Then in the view:

```python
@view_config(route_name="members_new", renderer="members/edit.pt")
def new_member(request):
    form = deform.Form(MemberSchema(), buttons=("save",))

    if request.method == "POST":
        try:
            data = form.validate(request.POST.items())
        except deform.ValidationFailure as exc:
            return {"form": exc.render()}

        try:
            member = request.services.members.create(data)
        except DuplicateEmail:
            # rattacher une erreur métier à l'interface
            ...
        else:
            request.session.flash("Membre créé", "success")
            raise HTTPFound(
                request.route_url("member", member_id=member.id)
            )

    return {"form": form.render()}
```

In a real application, error handling must remain consistent with the renderer and CSRF policy, but the central idea remains the same: **the view orchestrates, it does not hold the business rule**.

Forms also help clarify the difference between "sanitizing" and "validating." Arbitrarily transforming input to make it safe can alter its meaning. For a name, bio, or comment, we generally prefer to preserve the business value and **escape at render time**. For a URL, identifier, or date, we validate according to a format and policy. For deliberately accepted HTML, a specialized sanitizer with an allowlist is required.

Uploads require special handling: maximum size, actual file type, server-generated filename, storage outside an executable directory, and additional analysis based on sensitivity. The filename provided by the browser must never directly become a disk path.

Finally, an HTML form is not a trust boundary. Constraints like `required`, `min`, `pattern`, or JavaScript improve user experience, but a client can send any HTTP request. All important validations must be applied on the server side.

---

# 11. Persistence: SQLAlchemy, transactions, and ZODB

## 11.1 Pyramid imposes no persistence

We can use:

- PostgreSQL;
- SQLite;
- MariaDB;
- ZODB;
- Redis;
- LDAP;
- external API;
- files;
- multiple systems simultaneously.

## 11.2 SQLAlchemy 2.x

The Pyramid 2.1 `sqlalchemy` cookiecutter aligns with SQLAlchemy 2.x patterns and uses Alembic for migrations.

See [[SQLAchemy]].

Modern base example:

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase


NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)
```

## 11.3 Transaction manager

The Pyramid ecosystem frequently uses:

- `transaction`;
- `pyramid_tm`;
- `zope.sqlalchemy`.

The principle is:

```text
requête
  -> début unité de travail
  -> vue
  -> succès : commit
  -> erreur : abort
```

This avoids scattering many `commit()` calls throughout views.

## 11.4 `pyramid_tm` is not a web session manager

A common confusion is grouping together:

- `pyramid.session`;
- `pyramid_tm`;
- SQLAlchemy session.

They serve different purposes.

### Pyramid web session

User state between requests.

### Transaction manager

Atomic unit of work.

### SQLAlchemy session

ORM interaction context with the database.

The term "session" thus refers to multiple different concepts.

## 11.5 ZODB

The official cookiecutter's `zodb` backend still exists in Pyramid 2.1.

It naturally integrates with:

- traversal;
- persistent objects;
- `pyramid_zodbconn`;
- `pyramid_tm`;
- `transaction` package.

ZODB can be very suitable for a hierarchical object model, but it shouldn't be chosen simply because it avoids SQL.

## 11.6 N+1 and transaction duration

A view should not:

- open a very long-running transaction;
- make a slow network call in the middle of a DB transaction if avoidable;
- trigger hundreds of ORM queries without realizing it.

Measure:

- number of SQL queries;
- DB latency;
- contention;
- result size.

---

## 11.7 Understanding the unit of work

Persistence is one area where the old course provided useful intuition. A web request often performs multiple writes that form a single logical operation: create a member, create their profile, log the action, and optionally save an invitation. We don't want half of the operation to be committed if the other half fails.

This is the role of the **transaction**:

```text
requête POST
   |
   v
transaction begin
   |
   +--> INSERT member
   +--> INSERT profile
   +--> INSERT audit_event
   |
   +--> succès -> commit
   `--> exception -> rollback
```

With `pyramid_tm` and `zope.sqlalchemy`, integration can tie the transaction to the logical duration of the request. This reduces the need to scatter `commit()` calls throughout views. But it's important to understand what this convenience means: if we catch an exception and continue as if everything is fine, we must know the state of the SQLAlchemy session.

A **SQLAlchemy session** is neither `request.session` nor the transaction manager. It represents the ORM's unit of work: tracking loaded objects, modifications, flushing, and interaction with the SQL connection. In educational projects, the three terms "session" often appear on the same page, causing lasting confusion; they must be explicitly distinguished.

The `flush` operation also deserves explanation. It sends the necessary SQL changes without definitively committing the transaction. This allows, for example, obtaining a primary key before the query ends. The `commit`, on the other hand, makes the transaction durable according to the database management system's guarantees.

External calls complicate atomicity. If we write to the database and immediately send an SMTP email, a failure after the commit cannot be undone by an SQL transaction. For important operations, a pattern like **outbox** or a task queue is more robust: the transaction records the intent to send, and a worker later executes the external effect.

---

### SQLAlchemy or ZODB?

Pyramid does not enforce a choice. SQLAlchemy is natural for a relational model, analytical queries, SQL constraints, and the Alembic migration ecosystem. ZODB directly stores persistent Python object graphs and historically integrates very well with traversal.

The choice should not be ideological. A hierarchical document application may benefit from a ZODB tree; a business application with strong relational needs and SQL reporting often prefers PostgreSQL + SQLAlchemy. Some historical Pyramid applications even combine multiple data sources.

In all cases, avoid passing unmanaged ORM objects into templates after their data context has closed. Lazy loading can trigger unexpected queries, cause N+1 issues, or fail if the session is no longer usable. A service layer can explicitly load what the view needs.

---

# 12. LDAP, OpenID Connect, and Enterprise Authentication

## 12.1 LDAP Is Not a Web Authentication Protocol

LDAP is a protocol for accessing an directory.

A Pyramid application can use it to:

- search for an identity;
- retrieve its groups;
- verify a bind;
- read attributes;
- synchronize accounts.

See [[LDAP]].

## 12.2 Never Disable TLS Validation

Old anti-pattern:

```python
# À NE PAS FAIRE EN PRODUCTION
# ldap.set_option(ldap.OPT_X_TLS_REQUIRE_CERT, ldap.OPT_X_TLS_NEVER)
```

Disabling certificate validation makes it possible to intercept credentials.

Use:

- LDAPS properly configured; or
- StartTLS;
- a trusted CA;
- strict validation of name and certificate.

## 12.3 Searching with `ldap3`

Educational example:

```python
from ldap3 import Connection, Server, Tls


def find_user(ldap_url, bind_dn, bind_password, base_dn, username):
    tls = Tls(validate=2)
    server = Server(ldap_url, use_ssl=True, tls=tls)
    with Connection(
        server,
        user=bind_dn,
        password=bind_password,
        auto_bind=True,
    ) as conn:
        escaped_username = username.replace("*", r"\\2a")
        conn.search(
            base_dn,
            f"(uid={escaped_username})",
            attributes=["uid", "mail", "memberOf"],
        )
        return conn.entries[0] if conn.entries else None
```

In a real project, use the escaping functions provided by the library rather than manually constructing an LDAP filter. The example above is intentionally simplified.

## 12.4 LDAP Authentication Pattern

A secure approach:

1. HTTPS form;
2. CSRF validation;
3. search for the entry using a limited technical account;
4. attempt a bind with the exact DN of the user;
5. on success, create the Pyramid session;
6. immediately forget the password;
7. project LDAP groups into application permissions.

The LDAP password must not be stored in the Pyramid session.

## 12.5 LDAP in a Security Policy

The Security Policy should not perform an LDAP bind with the user's password on every request.

The bind occurs at **login**. Subsequently, a short-lived session identifies the user.

The policy can reload:

- profile;
- groups;
- account status;

with a caching policy appropriate to the risk level.

## 12.6 OpenID Connect Often Preferred for SSO

For a modern web application integrated with an identity provider, OpenID Connect typically avoids directly handing the password to the application.

Architecture:

```text
Navigateur
   |
   v
Application Pyramid
   |
   +---- redirection ----> Identity Provider
                            |
                            +-- MFA / passkey / politique SSO
                            |
   <--- authorization code-+
   |
   v
validation tokens + session locale
```

See [[OAuth OpenID]].

## 12.7 LDAP and OIDC can coexist

An Identity Provider can itself be connected to LDAP.

Thus:

```text
Pyramid -> OIDC -> Keycloak/IdP -> LDAP
```

is often preferable to:

```text
Pyramid -> mot de passe utilisateur -> LDAP
```

for a new SSO.

---

## 12.8 Case study: LDAP directory and SSO

The old course directly built a Pyramid authentication on OpenLDAP. This architecture remains possible, but today we must distinguish two needs: **querying an LDAP directory** and **authenticating a browser**.

LDAP is excellent for searching entries, groups, and attributes. It is not, by itself, a modern web SSO protocol. In an organization with an Identity Provider, a more common architecture is:

```text
navigateur
   |
   v
Pyramid
   |
   +--> OpenID Connect
   |        |
   |        v
   |      IdP
   |        |
   |        +--> LDAP / Active Directory
   |
   `--> LDAP direct pour attributs métier si nécessaire
```

Pyramid then delegates authentication to the IdP and receives a signed identity via the OIDC flow. The directory can remain the source of truth for accounts without the application handling the user's password itself.

However, there are still environments where direct LDAP bind is required. The correct sequence must be carefully designed. A service account can first search for the DN corresponding to the login, then a separate connection attempts a bind with the provided password. The password must neither be logged nor stored in the session.

With `ldap3`, the search might look like:

```python
from ldap3 import Connection, Server, Tls
import ssl


tls = Tls(validate=ssl.CERT_REQUIRED)
server = Server("ldap.example.org", use_ssl=True, tls=tls)

with Connection(
    server,
    user=settings["ldap.bind_dn"],
    password=settings["ldap.bind_password"],
    auto_bind=True,
) as conn:
    conn.search(
        "ou=people,dc=example,dc=org",
        "(uid=alice)",
        attributes=["uid", "cn", "mail"],
    )
```

The filter construction must use the library's escaping mechanisms; directly concatenating user input into an LDAP filter opens the door to LDAP injection attacks.

TLS validation is mandatory. Disabling certificate verification turns an `ldaps://` connection into a vulnerable channel for interception. In production, we configure a proper trust chain and explicit timeouts. An LDAP outage should not indefinitely block all WSGI workers.

### Mapping identity to the application domain

The external identity does not necessarily have to become the business model directly. An OIDC user may carry a `sub`, an email, and groups; the application can map these elements to a local `User` containing its specific preferences and permissions.

```text
claims OIDC / attributs LDAP
          |
          v
identity loader
          |
          v
User local
          |
          v
permissions applicatives
```

This allows disabling access locally, maintaining an audit history, and not tying the entire architecture to the group names of a particular directory.

The Security Policy is the right place to resolve identity and optionally cache the result during a request. Pyramid 2.x exposes `request.identity`, which avoids propagating strings of principals everywhere as in older 1.x patterns. Authorization can still use `ACLHelper` when ACL inheritance matches the domain.

Finally, enterprise authentication must be designed for errors: IdP unavailable, slow LDAP, expired certificate, user without email, deleted group, expired remote session. A good system distinguishes temporary errors from access denials and never exposes LDAP exception details to the browser.

---

# 13. Tweens, events, subscribers, and request methods

## 13.1 Tweens

A **tween** is a middleware placed within Pyramid's internal chain.

Conceptually:

```text
request
  -> tween A
      -> tween B
          -> router / view
      <- response
  <- response
```

Example:

```python
import time


def timing_tween_factory(handler, registry):
    def timing_tween(request):
        start = time.perf_counter()
        try:
            return handler(request)
        finally:
            duration = time.perf_counter() - start
            request.registry.settings.get("logger")
            print(f"{request.path}: {duration:.3f}s")

    return timing_tween
```

In production, use a proper logger and observability solution.

## 13.2 Uses of tweens

- correlation ID;
- instrumentation;
- metrics;
- global error handling;
- transactions;
- cross-cutting HTTP policies.

A tween should not become a place to put all business logic.

## 13.3 Events

Pyramid publishes events such as:

- `NewRequest`;
- `ContextFound`;
- `BeforeRender`;
- `NewResponse`;
- application events.

Subscriber:

```python
from pyramid.events import NewResponse, subscriber


@subscriber(NewResponse)
def add_security_headers(event):
    response = event.response
    response.headers.setdefault("X-Content-Type-Options", "nosniff")
```

## 13.4 Request methods

We can enrich `request`:

```python

def current_tenant(request):
    tenant_id = request.headers.get("X-Tenant-ID")
    return load_tenant(tenant_id)


config.add_request_method(
    current_tenant,
    name="tenant",
    reify=True,
)
```

Then:

```python
tenant = request.tenant
```

`reify=True` computes the value once per request.

## 13.5 `RequestLocalCache`

For query-dependent calculations that are called in multiple places, Pyramid also provides `RequestLocalCache`.

This is particularly useful to avoid loading the identity from the database multiple times within the same request.

---

## 13.6 Tweens, events, and components: Pyramid's extension points

Once routes and views are understood, Pyramid becomes especially interesting through its **extension points**. Tweens resemble middlewares placed around the main handler. They are suited for cross-cutting concerns: latency measurement, correlation ID, instrumentation, error policy, or integration with a tracing tool.

A conceptual tween:

```python
import time


def timing_tween_factory(handler, registry):
    def timing_tween(request):
        start = time.perf_counter()
        try:
            return handler(request)
        finally:
            duration = time.perf_counter() - start
            request.registry.logger.info(
                "request_done",
                extra={"duration": duration, "path": request.path},
            )
    return timing_tween
```

This code wraps the rest of the pipeline. However, a tween should not be transformed into a business layer: it must remain generic and independent of the specific route.

**Events** serve to notify components without direct coupling. Pyramid publishes various request and application lifecycle events. An extension can subscribe to an event to initialize or clean up a resource. This model is useful when a package needs to integrate with the application without all views explicitly importing it.

**Request methods** add computed capabilities to the `request` object. For example, the cookiecutter SQLAlchemy typically exposes a request-bound database session. We can similarly add access to a service:

```python
def get_member_service(request):
    return MemberService(request.dbsession)


config.add_request_method(
    get_member_service,
    "member_service",
    reify=True,
)
```

The `reify=True` computes the value on first access and caches it for the request. This convenience is useful, but it must remain readable: if every dependency becomes a magic attribute of `request`, testing and code comprehension degrade.

`RequestLocalCache` addresses a similar but broader need: computing a value once during a request. The official Security Policy often uses it to load the identity without making multiple SQL queries when evaluating different permissions.

The **registry** is finally the core of the component system. We can register utilities or adapters according to interfaces. This architecture comes from the Zope ecosystem and explains why Pyramid can be deeply extended without the core framework needing to know about extensions in advance.

In a small application, don't use these abstractions just because they exist. Explicit functions and constructors are often simpler. They become valuable when multiple packages need to contribute to the same application and when replacing a component based on environment or test is desired.

---

# 14. Static files, i18n, logging, and configuration

## 14.1 Python logging

```python
import logging


log = logging.getLogger(__name__)


def view(request):
    log.info("Consultation", extra={"path": request.path})
```

Do not log:

- passwords;
- bearer tokens;
- session cookies;
- secrets;
- unnecessary personal data.

## 14.2 Structured logs

In production, a useful event often contains:

- timestamp;
- level;
- service;
- request ID;
- route;
- status code;
- duration;
- pseudonymized identity if necessary.

## 14.3 Internationalization

Pyramid can integrate with gettext/Babel.

Principles:

- source text marked;
- translation catalog;
- locale explicitly determined;
- dates/numbers formatted according to context.

Do not concatenate translated fragments to build a sentence: grammatical order varies across languages.

## 14.4 Environment-based configuration

A healthy strategy:

```text
configuration non secrète -> fichier/versionné
secrets                  -> environnement/secret manager
configuration dynamique  -> service de configuration si nécessaire
```

Do not turn every parameter into an environment variable without reason: this can make the application difficult to reproduce.

---

# 15. Tests

## 15.1 Three useful levels

### Unit tests

Test isolated functions or classes.

### Integration tests

Test the application with registry, database, security policy, etc.

### Functional tests

Test the WSGI application via simulated HTTP, often with WebTest.

## 15.2 `pytest`

Example:

```python

def add(a, b):
    return a + b


def test_add():
    assert add(2, 3) == 5
```

## 15.3 `DummyRequest`

```python
from pyramid.testing import DummyRequest


def test_view():
    request = DummyRequest()
    result = health(request)
    assert result == {"ok": True}
```

## 15.4 Test Configuration

```python
from pyramid import testing


def test_route_url():
    with testing.testConfig() as config:
        config.add_route("home", "/")
        request = testing.DummyRequest()
        request.registry = config.registry
```

Depending on the test, it's often simpler to use the fixtures generated by the official cookiecutter.

## 15.5 WebTest

WebTest allows you to exercise a WSGI application as an HTTP client:

```python
from webtest import TestApp


def test_health(app):
    testapp = TestApp(app)
    response = testapp.get("/health")
    assert response.status_code == 200
```

## 15.6 Testing Security

We must test at a minimum:

- anonymous user;
- authenticated user without permissions;
- authorized user;
- CSRF missing;
- invalid CSRF;
- expired session;
- deleted/deactivated account;
- missing route;
- invalid input.

## 15.7 Test Database

Avoid making all tests depend on a shared database.

Approaches:

- transaction rollback;
- temporary database;
- test container;
- dedicated fixture;
- SQLite when its semantics are genuinely compatible with what we're testing.

A test that passes under SQLite might fail under PostgreSQL if we depend on specific behaviors.

---

## 15.8 Testing Behavior Rather Than Implementation

Tests for a Pyramid application should form a pyramid as well. The base consists of fast unit tests on business services. Above that come integration tests that build a registry, database, or Security Policy. Finally, a few functional tests pass through the WSGI application itself.

For our `MemberService`, the most useful test doesn't require Pyramid:

```python
def test_disable_member_records_reason(member, service):
    service.disable(member.id, reason="leaving")
    assert member.disabled is True
    assert member.disabled_reason == "leaving"
```

The view, on the other hand, should primarily prove it correctly translates HTTP to the service: status codes, permissions, redirects, input validation. WebTest is convenient for verifying the entire WSGI path without starting a real network server.

```python
def test_anonymous_cannot_create_member(testapp):
    response = testapp.post_json(
        "/members",
        {"display_name": "Alice"},
        status=403,
    )
    assert response.status_int == 403
```

For an application protected by CSRF, we must also test for the absence and invalidity of the token. For LDAP or OIDC, unit tests shouldn't depend on the actual production server: use mocks, a lab server, or controlled fixtures. A few real integration tests can then verify protocol compatibility.

The fixtures provided by the Pyramid cookiecutter are useful because they know how to properly set up and tear down the test environment. The `pyramid.testing.testConfig()` context manager also allows temporarily registering routes, utilities, or policies without polluting subsequent tests.

A common mistake is overusing `DummyRequest`. It's a good tool for a pure function that reads a few attributes, but it doesn't automatically replicate the full mechanics of a real request: tweens, traversal, security policy, renderer, transaction manager. Whenever testing interactions between multiple layers, a WSGI test via WebTest is often more representative.

Development diagnostics complement tests. `proutes` answers "which Pyramid route was actually registered?", `pviews` "which view corresponds to this context?", `ptweens` "in what order do my middlewares run?", `pshell` allows inspecting the application with its registry, and `prequest` executes a request from the command line.

The debug toolbar is very useful but should be reserved for development. It provides access to extremely sensitive information: exceptions, environment, parameters, introspection. Exposing it publicly is a security incident, not just an aesthetic flaw.

Finally, migration tests have special value in an older Pyramid project. Before replacing `AuthTktAuthenticationPolicy`, a Pickle session, or an SQLAlchemy 1.x integration, write tests on the current behavior. They serve as a safety net during modernization and help distinguish real incompatibilities from intentional changes.

---

# 16. Pyramid Diagnostic Tools

The `p*` scripts provide an advantage of the Pyramid ecosystem.

## 16.1 `pserve`

```bash
pserve development.ini --reload
```

## 16.2 `proutes`

Lists routes:

```bash
proutes development.ini
```

Very useful for verifying:

- order;
- pattern;
- name;
- factory.

## 16.3 `pviews`

```bash
pviews development.ini /users/42
```

Helps understand which view is selected.

## 16.4 `ptweens`

```bash
ptweens development.ini
```

Displays the tween chain.

## 16.5 `prequest`

```bash
prequest development.ini /health
```

Allows executing a request against the application from the CLI.

## 16.6 `pshell`

```bash
pshell development.ini
```

Python shell loaded with the application environment.

This is particularly useful for:

- inspecting models;
- testing a DB query;
- checking settings;
- reproducing a bug.

## 16.7 Debug toolbar

The cookiecutter can integrate `pyramid_debugtoolbar` in development.

It allows inspecting, for example:

- request;
- routes;
- settings;
- renderers;
- exceptions;
- performance data, depending on the installed plugins.

> [!danger]
> **The debug toolbar must not be exposed to the public in production.** It reveals a significant amount of internal information and can provide dangerous debugging capabilities.

---

# 17. WSGI deployment and reverse proxy

## 17.1 `pserve` is not a standalone HTTP server

`pserve` loads the application and server configuration defined in the PasteDeploy file.

The Pyramid cookiecutter typically uses **Waitress** by default.

Example:

```ini
[server:main]
use = egg:waitress#main
listen = 127.0.0.1:6543
```

Then:

```bash
pserve production.ini
```

## 17.2 Waitress

Waitress:

- is WSGI;
- runs on multiple platforms;
- is a robust and simple server;
- is used by default in Pyramid-generated projects.

For some deployments, Gunicorn or mod_wsgi may be chosen instead.

## 17.3 Reverse proxy architecture

```text
Internet
   |
   v
Nginx / HAProxy / ingress
   |
   +-- TLS
   +-- limites de taille
   +-- timeouts
   +-- headers proxy nettoyés
   |
   v
Waitress / Gunicorn
   |
   v
Pyramid WSGI
```

## 17.4 Proxy headers

An application behind a proxy must correctly handle:

- `https` scheme;
- public host;
- port;
- client IP when necessary.

However, naively accepting `X-Forwarded-For` from the internet allows a client to spoof their IP.

The reverse proxy should:

1. remove untrusted incoming headers;
2. write its own headers;
3. be the only authorized client of the WSGI server when possible.

## 17.5 Timeouts

Explicitly configure:

- client timeout;
- reverse proxy timeout;
- WSGI server timeout;
- DB timeout;
- LDAP timeout;
- remote API timeout.

Without timeouts, a slow dependency can exhaust workers.

## 17.6 WSGI and long-running tasks

An HTTP request should not trigger a multi-minute processing task in the web worker.

Prefer:

```text
POST /exports
    |
    v
validation + création job
    |
    v
file de tâches
    |
    v
worker
```

Then:

```text
GET /exports/<id>
```

## 17.7 WSGI and async

An `async def` function is not automatically made concurrent by Pyramid WSGI.

If the primary need is:

- massive WebSockets;
- bidirectional streaming;
- very large number of pending connections;
- native ASGI ecosystem;

consider evaluating an ASGI architecture or a specialized service.

---


## 17.8 Deploy without confusing application and server

A Pyramid application is a WSGI application; it does not necessarily listen on a socket itself. `pserve` loads both an application configuration and a server configuration. In the official starter, Waitress typically provides the WSGI server.

In production, we often separate the roles:

```text
Internet
   |
   v
reverse proxy / load balancer
   |  TLS, limites, headers, compression
   v
Waitress / Gunicorn / mod_wsgi
   |
   v
application Pyramid
   |
   +--> PostgreSQL
   +--> Redis
   +--> LDAP / IdP
   `--> file de tâches
```

This separation helps reason about trust boundaries. The reverse proxy receives untrusted connections and rewrites forwarding headers. The WSGI server can listen only on `127.0.0.1` or on a private network. The application should only trust `X-Forwarded-For` or `X-Forwarded-Proto` if the proxy chain is controlled.

**Timeouts** are part of security and availability. If a view calls LDAP without a timeout, a few slow connections can lock up all workers. The same rule applies to the database, SMTP, and remote APIs. A synchronous WSGI system remains highly efficient for many business applications, provided no worker is turned into an infinite wait.

Long-running processes must be taken out of the HTTP cycle. For an export of 500,000 members, the view can create a job and respond with `202 Accepted`; a worker then produces the file. The job query remains short and predictable.

Containerized deployment does not change these principles. A Dockerfile must install reproducible dependencies, use a non-root user, not embed secrets in the image, and start a proper WSGI server. Environment configuration is injected at runtime.

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY pyproject.toml ./
COPY . .
RUN pip install --no-cache-dir .
RUN useradd --create-home app
USER app
CMD ["pserve", "production.ini"]
```

In practice, we can optimize layers and pin dependencies more tightly, but this skeleton shows the responsibilities. The cookie secret, SQL password, and LDAP bind password must never appear in the `Dockerfile` or in a published image.

Two health endpoints can be distinguished: **liveness**, which responds if the process is capable of handling requests, and **readiness**, which indicates whether it is ready to receive traffic. A readiness check can cautiously verify critical dependencies, but must not trigger a cascade of heavy calls every second.

Logs must allow tracking a request without revealing secrets. A correlation ID, route, status, duration, and optionally technical identity often suffice. Never log passwords, bearer tokens, full cookies, or sensitive payloads.

Finally, a Pyramid deployment must be reproducible. If installation depends on manual commands known only to one person, the framework's robustness will not compensate for operational fragility. Alembic migrations, required variables, health checks, rollback procedure, and Python version must be documented alongside the application.

---

# 18. Docker and Deployment

See [[Docker]].

## 18.1 Minimal Modern Dockerfile

```dockerfile
FROM python:3.14-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN useradd --create-home --uid 10001 appuser

COPY pyproject.toml ./
COPY README* ./
COPY mon_projet ./mon_projet

RUN python -m pip install --no-cache-dir .

USER appuser

EXPOSE 6543

CMD ["pserve", "production.ini"]
```

This Dockerfile assumes `production.ini` is present in the image or mounted appropriately.

## 18.2 Do Not Run the Debug Server in Production

Avoid in production:

```bash
pserve development.ini --reload
```

The reloader and debug tools are intended for development.

## 18.3 Health Checks

Route:

```python
@view_config(route_name="health", renderer="json")
def health(request):
    return {"status": "ok"}
```

Distinguish:

### Liveness

> Is the process running?

### Readiness

> Can it actually serve a request?

Readiness can cautiously verify:

- database connection;
- compatible migrations;
- critical dependency.

Avoid making a health check itself cause significant load.

## 18.4 Non-Root User

The application should generally run under a non-privileged user.

In Docker:

```dockerfile
USER appuser
```

On systemd:

```ini
[Service]
User=pyramid
Group=pyramid
```

See [[Initialisation système et des services]].

---

# 19. Performance and Caching

## 19.1 Measure Before Optimizing

Collect:

- p50/p95/p99;
- SQL time;
- number of DB queries;
- error rate;
- CPU;
- memory;
- worker saturation;
- cache hit ratio.

## 19.2 HTTP Caching

For a public resource:

```python
response = request.response
response.cache_control.public = True
response.cache_control.max_age = 300
```

A good HTTP cache can eliminate more load than a complex application-level cache.

See [[HTTP]].

## 19.3 ETag and Conditional Requests

For versioned resources, use:

- ETag;
- `If-None-Match`;
- `If-Match` for optimistic concurrency.

Don't just cache; also use HTTP preconditions to prevent concurrent overwrites.

## 19.4 Application Caching

A Redis or in-memory cache can store:

- expensive computations;
- configuration mappings;
- API results;
- public profiles.

But you must define:

- key;
- TTL;
- invalidation;
- fail behavior;
- consistency;
- confidentiality.

## 19.5 Identity Cache

`request.identity` may be computed multiple times during a request. Using a request-local cache avoids repeating a SQL/LDAP query.

Do not turn this request-local cache into a long-lived global cache without considering the revocation delay for permissions.

---

# 20. Security Hardening

## 20.1 HTTPS

An authentication application must be exposed over HTTPS.

This protects, in particular:

- passwords;
- cookies;
- tokens;
- sensitive content.

## 20.2 Recommended Headers

According to the application:

```text
Content-Security-Policy
X-Content-Type-Options: nosniff
Referrer-Policy
Permissions-Policy
Strict-Transport-Security
```

Avoid copying a generic CSP without understanding the actual resources being loaded.

## 20.3 CSP

A strict starting point example:

```text
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

A real application with external scripts/styles will need to adapt this policy.

## 20.4 Default CSRF

For a traditional HTML application with cookies, a healthy policy is:

```python
config.set_default_csrf_options(require_csrf=True)
```

followed by explicit exemptions only for endpoints where the authentication model justifies it.

## 20.5 Uploads

For files:

- size limit;
- server-generated names;
- storage outside executable directories;
- real MIME verification;
- antivirus if the risk requires it;
- minimal permissions;
- never build paths from user names without normalization.

## 20.6 SQL Injection

With SQLAlchemy:

```python
session.execute(select(User).where(User.email == email))
```

Avoid:

```python
# Mauvais exemple
sql = f"SELECT * FROM users WHERE email = '{email}'"
```

## 20.7 LDAP Injection

A user identifier must not be inserted raw into:

```text
(uid=<entrée utilisateur>)
```

Use the LDAP escaping functions provided by the chosen library.

## 20.8 Session Secret

The secret must:

- be random;
- be sufficiently long;
- differ between environments;
- not be committed;
- be rotatable according to a defined procedure.

## 20.9 Open Redirect

After login, this code is dangerous:

```python
return HTTPFound(location=request.params["next"])
```

An attacker can craft:

```text
/login?next=https://evil.example
```

It is necessary to validate that the destination belongs to a safe list or is an acceptable internal path.

## 20.10 Dependencies

Maintain:

- Pyramid;
- WebOb;
- Waitress/Gunicorn;
- template engine;
- SQLAlchemy;
- DB drivers;
- Deform/Colander;
- LDAP/OIDC libraries.

Vulnerabilities often reside in the ecosystem around the framework, not solely within Pyramid.

---

# 21. Migrating an Old Pyramid 1.x Project

## 21.1 Inventory

Search for:

```bash
grep -R "AuthTktAuthenticationPolicy" -n .
grep -R "SessionAuthenticationPolicy" -n .
grep -R "ACLAuthorizationPolicy" -n .
grep -R "set_authentication_policy" -n .
grep -R "set_authorization_policy" -n .
grep -R "effective_principals" -n .
grep -R "unauthenticated_userid" -n .
grep -R "pcreate" -n .
```

## 21.2 Replace Old Policies

Old:

```python
config.set_authentication_policy(authn_policy)
config.set_authorization_policy(authz_policy)
```

New:

```python
config.set_security_policy(SecurityPolicy())
```

## 21.3 Replace Deprecated Request APIs

Old code:

```python
request.unauthenticated_userid
request.effective_principals
```

New design:

```python
request.identity
request.authenticated_userid
request.is_authenticated
```

Then the Security Policy calculates the necessary information for authorization itself.

## 21.4 Pickle Sessions

Pyramid 2.0 changed the default session serializer for signed sessions to JSON and deprecated `PickleSerializer`.

A historical project must verify compatibility of its old sessions during migration.

The simplest approach may be to accept user reconnection rather than indefinitely maintaining a risky session format.

## 21.5 `pcreate`

Replace creation procedures:

```bash
pcreate ...
```

with:

```bash
cookiecutter gh:Pylons/pyramid-cookiecutter-starter --checkout 2.1-branch
```

## 21.6 SQLAlchemy 2.x

For a SQL project:

- update models;
- use SQLAlchemy 2.x APIs;
- review session lifecycles;
- update Alembic;
- test transactions with `pyramid_tm`/`zope.sqlalchemy`.

## 21.7 Python

Pyramid 2.1 no longer supports Python 3.6 to 3.9.

Before migration:

```bash
python --version
```

Then:

- choose Python 3.12, 3.13, or 3.14 based on the project's ecosystem;
- recreate the venv;
- rebuild the lock/dependency file;
- run the full test suite.

## 21.8 Progressive Migration

Recommended order:

1. obtain a reliable test suite;
2. migrate Python;
3. migrate dependencies;
4. migrate Pyramid;
5. migrate security;
6. migrate SQLAlchemy/ZODB;
7. fix deprecations;
8. strengthen CSRF/cookies/headers;
9. test in staging environment;
10. monitor after deployment.

---


## 21.9 Migration Study: From a Pyramid 1.x Project to 2.1

A realistic migration does not consist of replacing all old APIs at once. A Pyramid 1.x project may have been running for ten years, contain hundreds of views, and depend on extensions with their own timelines. The safest strategy is **incremental**.

Let's start by establishing an inventory: Python version, Pyramid version, packaging method, security policies, session type, SQLAlchemy, ZODB, extensions, WSGI server, and existing tests. We particularly need to look for:

```text
set_authentication_policy
set_authorization_policy
AuthTktAuthenticationPolicy
SessionAuthenticationPolicy
ACLAuthorizationPolicy
effective_principals
unauthenticated_userid
PickleSerializer
pcreate
setup.py historiques
```

These elements are not all equivalent in risk. An old API that's simply deprecated can continue to function during the transition, whereas serialized sessions with Pickle or obsolete Python dependencies warrant stronger security priority.

### Step 1: Make behavior observable

Before any refactoring, run the tests, add functional tests to critical flows, and use `proutes`, `pviews`, and `ptweens` to capture the effective configuration. A migration without a safety net turns every regression into an archaeological investigation.

### Step 2: Upgrade Python and dependencies

Pyramid 2.1 no longer supports Python 3.9 and earlier. We must first verify that the application and its extensions work on Python 3.10 or newer. In many projects, this step reveals abandoned dependencies before even reaching Pyramid.

### Step 3: Modernize security

Pyramid 2.x merges the old authentication/authorization policies into a **Security Policy**. We can replicate the existing behavior with `AuthTktCookieHelper` or `SessionAuthenticationHelper`, then expose `request.identity`.

The goal isn't just to eliminate a warning. The new model allows representing identity as a business object rather than propagating only a userid and principals. We can then gradually rewrite permission checks.

### Step 4: Handle sessions

If an old project uses `PickleSerializer`, migrating to JSON may invalidate or make existing sessions incompatible. Plan this as a deployment event: either users reconnect, or a compatibility phase is built. Security often outweighs preserving historical sessions.

### Step 5: Modernize SQLAlchemy

Migrating to SQLAlchemy 2.x deserves its own project. Rewrite legacy queries, verify the transactional model, and run Alembic migrations in a staging environment. Avoid mixing a full domain refactoring with a framework change in the same commit if possible.

### Step 6: Remove old tooling

`pcreate` and built-in scaffolds have been removed since Pyramid 2.0 in favor of cookiecutter. An existing project doesn't need to be recreated with Cookiecutter; it can simply adopt modern conventions for `pyproject.toml`, tests, and packaging gradually.

### Step 7: Deploy incrementally

A critical migration should have a rollback procedure. If sessions, SQL schemas, or data formats have changed, this rollback must be planned before deployment. A previous version of the code isn't necessarily capable of reading data modified by the new version.

This approach illustrates a general principle: **modernizing a Pyramid project is a compatibility and observability problem before it's a syntax problem**. The framework offers significant stability; let's leverage that to reduce risk rather than rewrite the application unnecessarily.

---

# 22. Production Project Architecture

Consider a "members" application with:

- Pyramid;
- PostgreSQL;
- SQLAlchemy;
- Deform;
- Primary OIDC;
- LDAP as the directory data source;
- Waitress;
- Nginx;
- Docker or systemd.

## 22.1 Structure

```text
members/
├── pyproject.toml
├── development.ini
├── production.ini
├── members/
│   ├── __init__.py
│   ├── routes.py
│   ├── security.py
│   ├── settings.py
│   ├── db.py
│   ├── ldap.py
│   ├── oidc.py
│   ├── services/
│   │   ├── members.py
│   │   └── mail.py
│   ├── models/
│   ├── schemas/
│   ├── views/
│   ├── templates/
│   └── static/
└── tests/
```

## 22.2 Factory

```python
from pyramid.config import Configurator


def main(global_config, **settings):
    with Configurator(settings=settings) as config:
        config.include(".db")
        config.include(".security")
        config.include(".routes")
        config.include(".monitoring")
        config.scan(".views")
        return config.make_wsgi_app()
```

## 22.3 Routes

```python
def includeme(config):
    config.add_route("home", "/")
    config.add_route("login", "/login")
    config.add_route("logout", "/logout")
    config.add_route("members", "/members")
    config.add_route("member", "/members/{member_id}")
    config.add_route("health", "/health")
```

## 22.4 Service layer

A view shouldn't contain all business logic:

```python
class MemberService:
    def __init__(self, dbsession):
        self.dbsession = dbsession

    def create_member(self, command):
        self._validate(command)
        member = Member.from_command(command)
        self.dbsession.add(member)
        return member
```

View:

```python
@view_config(
    route_name="members",
    request_method="POST",
    permission="member:create",
    renderer="json",
)
def create_member(request):
    service = MemberService(request.dbsession)
    member = service.create_member(request.json_body)
    request.response.status = 201
    return member.to_dict()
```

## 22.5 Why this separation?

It facilitates:

- unit tests;
- reuse from CLI/worker;
- interface changes;
- security audit;
- code review.

## 22.6 Security Flow

```text
requête
  |
  v
reverse proxy
  |
  v
Pyramid
  |
  +--> CSRF si cookie + mutation
  |
  +--> SecurityPolicy.identity
  |
  +--> permission
  |
  +--> validation payload
  |
  +--> service métier
  |
  +--> transaction DB
  |
  v
response
```

## 22.7 Email

For transactional emails, the application can use an extension like `pyramid_mailer` or a mail service encapsulated behind our own interface.

The proper architecture is:

```python
class MailService:
    def send_password_reset(self, recipient, link):
        ...
```

This way, business code does not depend directly on an SMTP transport package.

For non-immediate emails, a task queue is generally preferable.

---

# 23. Practical Exercises

## Exercise 1 — First Application

Objectives:

- create a venv;
- install Pyramid 2.1;
- create two routes;
- return text and JSON;
- test with `curl`.

To produce:

```text
GET /        -> HTML ou texte
GET /health  -> JSON
```

## Exercise 2 — Cookiecutter

Create a project with:

- Chameleon template;
- backend `none`.

Then:

```bash
pytest
pserve development.ini --reload
proutes development.ini
```

Explain the role of:

- `pyproject.toml`;
- `development.ini`;
- `__init__.py`;
- `routes.py`;
- `views/`.

## Exercise 3 — Advanced Routing

Create:

```text
GET    /articles
POST   /articles
GET    /articles/{id}
PUT    /articles/{id}
DELETE /articles/{id}
```

Add:

- `id` validation;
- 404;
- 400;
- route generation with `route_url`.

## Exercise 4 — Sessions and CSRF

Build a simple cart:

- number of items in session;
- flash message;
- POST form;
- global CSRF;
- `Secure`/`HttpOnly` cookie in production configuration.

Explain why a signed session should not contain a secret.

## Exercise 5 — Security Policy

Implement:

- `User` identity;
- session authentication helper;
- login;
- logout;
- permission `edit`;
- group `editors`.

Test:

- anonymous;
- viewer;
- editor.

Restriction: do not use `SessionAuthenticationPolicy` or legacy `ACLAuthorizationPolicy`.

## Exercise 6 — Deform

Create a form:

- name;
- email;
- optional date of birth;
- validation;
- error messages;
- CSRF.

See [[Deform]].

## Exercise 7 — SQLAlchemy

Generate the cookiecutter with backend `sqlalchemy`.

Create:

```text
User
Article
```

Add:

- Alembic migration;
- unique constraint;
- DB tests;
- automatic transaction.

## Exercise 8 — LDAP

In a lab environment:

- create a test LDAP server;
- TLS connection verified;
- user search;
- map an LDAP group to an application role;
- no password stored in session.

Compare with an OIDC + IdP architecture connected to LDAP.

## Exercise 9 — Traversal

Create a tree:

```text
/projects/<project>/documents/<document>
```

Add inherited ACLs:

- project reader;
- project editor;
- private document.

Compare with URL dispatch.

## Exercise 10 — Tests and Debug

Write:

- 5 unit tests;
- 5 integration tests;
- 5 WebTest tests.

Use:

```bash
proutes
pviews
ptweens
prequest
pshell
```

Document what each command helped diagnose.

## Exercise 11 — Production

Deploy:

```text
Nginx -> Waitress -> Pyramid -> PostgreSQL
```

Add:

- HTTPS;
- non-root user;
- health check;
- logs;
- DB timeout;
- LDAP timeout;
- external secret;
- debug toolbar disabled.

## Exercise 12 — Audit of an Old Project

Take a fictional Pyramid 1.x project containing:

```text
AuthTktAuthenticationPolicy
ACLAuthorizationPolicy
pcreate
PickleSerializer
Python 3.8
```

Produce:

1. inventory;
2. risk analysis;
3. migration order;
4. patch to Security Policy;
5. test plan;
6. rollback procedure.

---

# 24. Final Checklist

## Architecture

- [ ] Business logic is not concentrated in views.
- [ ] Modules are added with `config.include()` when relevant.
- [ ] Routes have stable names.
- [ ] URLs are generated with `route_url`/`route_path`.
- [ ] URL dispatch and traversal are consciously chosen.

## Python and Pyramid

- [ ] Python >= 3.10.
- [ ] Pyramid stable, currently 2.1 in this course.
- [ ] No `pcreate` in modern documentation.
- [ ] `pyproject.toml` is used for project packaging.
- [ ] Dependencies are reproducible.

## Security

- [ ] Modern Security Policy.
- [ ] No new implementation with legacy `SessionAuthenticationPolicy`.
- [ ] Use `request.identity` when relevant.
- [ ] CSRF enabled for cookie-authenticated mutations.
- [ ] `Secure` and `HttpOnly` cookies as needed.
- [ ] HTTPS required for authentication.
- [ ] Robust password hashing.
- [ ] No secrets in Git.
- [ ] No ignored LDAP certificates.
- [ ] No open redirects.
- [ ] Debug toolbar disabled in production.

## Data

- [ ] Syntax and business validation.
- [ ] Parameterized/ORM queries.
- [ ] Controlled transactions.
- [ ] Schema migrations tested.
- [ ] Timeouts on external services.

## Tests

- [ ] Unit tests.
- [ ] Integration tests.
- [ ] Functional tests.
- [ ] Negative permission tests.
- [ ] CSRF tested.
- [ ] 400/401/403/404/500 errors tested.

## Production

- [ ] Production WSGI server.
- [ ] Reverse proxy configured.
- [ ] Trusted proxy headers managed.
- [ ] Logs without secrets.
- [ ] Health checks.
- [ ] Observability.
- [ ] Backups.
- [ ] Rollback procedure.
- [ ] Dependency updates organized.

---

# 25. References

## Pyramid Documentation

- Stable documentation: https://docs.pylonsproject.org/projects/pyramid/en/latest/
- What's New in Pyramid 2.1: https://docs.pylonsproject.org/projects/pyramid/en/latest/whatsnew-2.1.html
- Change history: https://docs.pylonsproject.org/projects/pyramid/en/latest/changes.html
- Quick tutorial: https://docs.pylonsproject.org/projects/pyramid/en/latest/quick_tutorial/
- Security: https://docs.pylonsproject.org/projects/pyramid/en/latest/narr/security.html
- Sessions: https://docs.pylonsproject.org/projects/pyramid/en/latest/api/session.html
- CSRF: https://docs.pylonsproject.org/projects/pyramid/en/latest/api/csrf.html
- Configuration: https://docs.pylonsproject.org/projects/pyramid/en/latest/api/config.html

## Related Projects

- Pylons Project: https://pylonsproject.org/
- Pyramid on PyPI: https://pypi.org/project/pyramid/
- Cookiecutter Pyramid: https://github.com/Pylons/pyramid-cookiecutter-starter
- WebTest: https://docs.pylonsproject.org/projects/webtest/
- Deform: see [[Deform]]
- LDAP: see [[LDAP]]
- OAuth/OpenID Connect: see [[OAuth OpenID]]
- SQLAlchemy: see [[SQLAchemy]]

---

# Conclusion

Pyramid remains a mature and particularly flexible Python framework in 2026. Its value is not in providing the largest number of built-in features, but in offering an **explicit and composable architecture**.

The key points to remember are:

1. Pyramid 2.1 is a **WSGI** framework for Python >= 3.10.
2. The core of the framework is the `Configurator` and its composition system.
3. Pyramid offers both **URL dispatch** and **traversal**.
4. Legacy Authentication/Authorization Policies from Pyramid 1.x are deprecated: new code uses a **Security Policy**.
5. `request.identity` is the modern abstraction representing the current user.
6. Sessions, CSRF, ACL, and renderers are configurable and not imposed.
7. SQLAlchemy and ZODB remain two important integrations, with different architectures.
8. For modern SSO, OpenID Connect is generally preferred over each application directly collecting LDAP passwords.
9. `pserve`, `proutes`, `pviews`, `ptweens`, `prequest`, and `pshell` make Pyramid particularly observable during development.
10. In production, Pyramid should be treated as a WSGI application subject to the same requirements as any critical service: TLS, secrets, timeouts, logs, tests, monitoring, and updates.
