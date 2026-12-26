---
schema_version: 1
uid: 01M02EX5CC4DZ6PCQPFD4C9TAZ
titre: Modern Deployment Standards for Plone and Zope
aliases:
- plone-modern-tooling
- mxdev
- pyproject-plone
- cookiecutter-zope-instance
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- deploiement
- plone
- zope
resume: 'Course on assembling Plone and Zope projects using venv, pip or uv, pyproject.toml, mxdev, and cookiecutter-zope-instance: constraints, WSGI configuration, automation, ZODB maintenance, and progressive migration from Buildout.'
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[git]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-09-20
date_modification: 2026-12-19
date_verification: 2026-09-20
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CCGYQZBX1P5GJCGVT4
empreinte_source: 2ce361091674db7caaadac5c2318469c
---

# Modern Plone and Zope Deployment Standards

> [!abstract] Objective
> Understand the responsibilities formerly combined in `zc.buildout`, then assemble a Plone environment using current Python tools. Know how to distinguish between package installation, Zope configuration, WSGI startup, multi-repository development, and ZODB maintenance.

See also: [[Python]], [[git]], [[zc.buildout]].

> [!info] Scope and verification date
> Document review as of **September 20, 2026**. This course covers the **Python backend** of Plone and Zope; a Volto frontend requires a separate JavaScript environment. The original document's eight chapters are preserved. The proposed configurations are **pedagogical examples written for this course**, not a reproduction of a complete official model.
>
> The foundation of the examples remains **Plone 6.2.1**, with its constraints reviewed. **Plone 6.2.2 is already published on PyPI**: file upload on September 10, 2026, change log dated September 11. Maintaining 6.2.1 here does not constitute a recommendation for the latest version for production. The constraints of 6.2.2 could not be inspected in this verification. [^plone-pypi] [^constraints]

## Summary

Buildout combines different functions: installing Python distributions, managing development sources, and running configuration or deployment recipes. The approach presented here separates these functions. It particularly facilitates using a standard Python environment with IDEs and testing tools. **Buildout remains a free software and a documented option**, not a "proprietary" technology forbidden to new projects. [^comparison]

In this organization, `venv` isolates Python distributions, `pip` or `uv` installs them, `pyproject.toml` describes packages, `mxdev` prepares sources and constraints, and `cookiecutter-zope-instance` generates configuration. A `Makefile` makes operations repeatable for the team. It does not replace the process manager or backup procedure.

### Verified Ecosystem State

| Element | Observed State as of September 20, 2026 | Consequence for the Course |
| --- | --- | --- |
| Plone | Release 6.2.2 on PyPI; examples based on 6.2.1. | Do not associate a Plone version with constraints from another version. |
| Python | Plone 6.2 announces support for Python **3.10 to 3.14**. | Extension compatibility must be verified separately. |
| Base 6.2.1 | Constraints reviewed: `Zope==6.1`, `pip==26.1.2`, `setuptools==81.0.0`, `wheel==0.47.0`, `zc.buildout==5.2.0`. | These are the versions from this release's file, not timeless recommendations. |
| Instance Generator | Tag `cookiecutter-zope-instance` **3.1.0**, published June 18, 2026. | The configuration template is explicitly pinned. |
| Generation Tools | `cookiecutter==2.7.1` and `mxdev==5.4.1`. | They are isolated from the server in a separate environment. |

Sources for this table: release notes, constraints, PyPI, and template publication. [^release] [^constraints] [^plone-pypi] [^template-version] [^cookiecutter] [^mxdev]

An announced support for Plone's core does not demonstrate compatibility of all add-ons, SQL drivers, C modules, and migration tools. Similarly, it does not assert blanket support for all Python interpreters or compilation modes.

## Course Outline

1. Move beyond the Buildout paradigm without conflating responsibilities.
2. Generate instance configuration with Cookiecutter.
3. Manage dependencies and sources with `mxdev`.
4. Describe and distribute an add-on with `pyproject.toml`.
5. Drive the project with an explicit `Makefile`.
6. Diagnose and maintain a ZODB.
7. Migrate gradually from Buildout.
8. Retain principles and validate learning.

---

## 1. Moving Beyond the Buildout Paradigm

### 1.1 What Actually Changes

In a Buildout installation, the generated scripts can define a specific import path based on the chosen distributions. With a virtual environment, commands and the interpreter use the distributions installed in that environment. This transition simplifies certain integrations with Python tools, but it requires explicitly re-implementing the services provided by the old recipes. [^comparaison]

| Responsibility | Example with Buildout | Proposed Organization |
| --- | --- | --- |
| Distribution Installation | `eggs` sections, recipes, eggs cache. | `.venv` and `pip install` or `uv pip install`. |
| Package Metadata | `setup.py` or `setup.cfg`, independent of Buildout. | Declarative metadata in `pyproject.toml`. |
| Version Selection | `[versions]`, `versions.cfg` files. | Constraints, followed by deployment-adapted locking. |
| Development Sources | `mr.developer`, `[sources]` section. | `mxdev`, or simple editable paths when sufficient. |
| Instance Configuration | `plone.recipe.zope2instance`. | `cookiecutter-zope-instance`, or other controlled generation. |
| Application Commands | `bin/instance`, `bin/test`. | Entry points in `.venv/bin/`, grouped by a Makefile. |
| System Services and Native Tools | Specialized recipes or external scripts. | Container, system packages, configuration management, or dedicated scripts. |

This mapping is **functional**, not a mechanical conversion of all recipes.

### 1.2 Python Standards and Project Conventions

`pyproject.toml` accommodates multiple responsibilities: the build system falls under PEPs 517/518; metadata in `[project]` under PEP 621; the modern editable mode under PEP 660. Implicit namespaces fall under PEP 420. These standards do not prescribe the content of a `Makefile` or the options of an `mxdev.ini` file. [^pyproject] [^pep660] [^pep420]

The absence of Buildout does not prohibit `setup.py`: a package may still need it for a specific build. The goal is to avoid duplication and to reserve build logic to the appropriate place, not to remove a file by principle.

A `venv` does not isolate processes, network, or system libraries like a confinement mechanism would. Wheels limit some compilations, but are not universally applicable: their tags may depend on Python, ABI, and platform. [^venv] [^wheel]

---

## 2. Generate Instance Configuration with Cookiecutter

### 2.1 Two Generators Not to Be Confused

**Cookieplone** is used to create a Plone project and its working files. The documentation notably includes this entry:

```bash
uvx cookieplone project
```

The generator offers project options, including its frontend. This command uses the tooling available at the time of execution; for reproducible creation, later record the versions and used responses. [^cookieplone]

**`cookiecutter-zope-instance`**, on the other hand, primarily generates the **configuration of a Zope instance**: it does not alone create the business package, dependency files, and the Makefile described in this course. It does not choose the Plone version to install. This version depends on the requirements and constraints provided to the installer. [^template-tutoriel]

### 2.2 Example Directory Structure Followed

The directory structure below is **assembled in this course**. Only its `instance/` part is produced by the instance template; the working data is explicitly placed elsewhere.

```text
mon-projet/
├── Makefile
├── pyproject.toml
├── MANIFEST.in
├── README.md
├── constraints.txt
├── requirements.txt
├── requirements-dev.txt
├── requirements-tools.txt
├── mxdev.ini
├── instance.example.yaml       # exemple versionné, sans secret réel
├── instance.yaml               # configuration locale confidentielle
├── src/
│   └── mon/                    # namespace implicite : pas de __init__.py ici
│       └── addon/
│           ├── __init__.py
│           ├── configure.zcml
│           └── tests/
├── scripts/
│   └── inspect_root.py
├── sources/                    # éventuels dépôts externes de développement
├── instance/                   # configuration générée
│   ├── etc/
│   │   ├── zope.conf
│   │   ├── zope.ini
│   │   └── site.zcml
│   └── inituser                # initialisation éventuelle du premier compte
├── var/                        # données persistantes ; jamais « nettoyées »
│   ├── filestorage/
│   └── blobstorage/
├── .venv/                      # serveur, paquet métier et tests
└── .venv-tools/                # mxdev et Cookiecutter
```

### 2.3 Describe the Instance Without Embedding Secrets in Git

**File `instance.example.yaml`:**

```yaml
default_context:
  target: instance
  location_clienthome: var
  wsgi_listen: "127.0.0.1:8080"
  initial_user_name: admin
  initial_user_password: "REMPLACER_AVANT_USAGE"
  debug_mode: false
  verbose_security: false
  zcml_package_includes: "mon.addon"
  db_storage: direct
  db_filestorage_location: var/filestorage/Data.fs
  db_blob_location: var/blobstorage
```

The keys in this example correspond to the 3.1.0 model. `target` refers to the configuration output; `location_clienthome` is the working directory of Zope; the locations of `Data.fs` and blobs are explicitly stated here. `zcml_package_includes` contains comma-separated package names and loads their `configure.zcml`. [^template-config] [^zcml]

Prepare the local configuration:

```bash
cp instance.example.yaml instance.yaml
chmod 600 instance.yaml
# Éditer instance.yaml et remplacer REMPLACER_AVANT_USAGE.
```

The initial account is used for the first startup of a fresh database; changing this value in the YAML does not automatically reset the password of an already registered account in the database. [^zope-operation]

After installing the tooling, the generation command is:

```bash
.venv-tools/bin/cookiecutter -f --no-input \
  --config-file instance.yaml --checkout 3.1.0 \
  gh:plone/cookiecutter-zope-instance
```

`-f` allows overwriting generated files. Cookiecutter can therefore be reused after a configuration change: it is not limited to an initial run. Keep the YAML as the single source of truth, review configuration differences before deployment, then restart the service. [^template-workflow]

> [!warning] Secrets and paths
> Do not version `instance.yaml`, `inituser`, data, or configuration copies containing secrets. Cookiecutter may also store answers in its replay files: protect these files in the user directory. Generating a template may execute Python hooks; use a trusted repository and a controlled revision. [^cookiecutter-replay] [^cookiecutter-hooks]
>
> Absolute paths may be recorded in the generated configuration. If the project is moved, regenerate or verify these paths before any restart.

### 2.4 The Three Levels of Configuration

| File | Role |
| --- | --- |
| `instance/etc/zope.ini` | WSGI pipeline, HTTP server, and logging. |
| `instance/etc/zope.conf` | Zope configuration and its storages; this file has not disappeared. |
| `instance/etc/site.zcml` | Loading of component and extension configurations. |

The INI file references the Zope configuration; it does not replace it. The documented startup command is **`runwsgi`**, without a hyphen:

```bash
.venv/bin/runwsgi -v instance/etc/zope.ini
```

The process remains in the foreground. The debug mode requires a separate option: `-d`, for example `runwsgi -dv ...`. [^zope-operation]

Starting Zope alone is also not sufficient to create a Plone site. For the local example with the classic interface, open `http://127.0.0.1:8080`, authenticate, and create the site using the administration interface. A Volto deployment additionally requires the frontend and its configuration. [^install-pip]

---

## 3. Dependency Management and Git Sources with mxdev

### 3.1 Requirements, Constraints, and Locking

A **requirement** requests the installation of a package. A **constraint** restricts the acceptable versions of a package if it is necessary for installation. Thus, `Plone==6.2.1` in a file used only with `-c` does not, by itself, request the installation of Plone. [^pip]

An official constraints file is therefore not, by itself, a comprehensive lock of the project. It does not necessarily describe all add-ons, external tools, Git revisions, build dependencies, and the hashes of the distributions actually used. It is still necessary to define what will be installed, for which platform, and according to which procedure.

Our example files separate the core, development, and tooling:

**File `constraints.txt`:**

```text
# Socle pédagogique vérifié ; ne pas confondre avec la dernière publication.
-c https://dist.plone.org/release/6.2.1/constraints.txt
```

**File `requirements.txt`:**

```text
-c constraints.txt
Plone
Zope[wsgi]
```

**File `requirements-dev.txt`:**

```text
-r requirements.txt
-e .[test]
```

**File `requirements-tools.txt`:**

```text
# Outils de génération, isolés du serveur dans .venv-tools.
cookiecutter==2.7.1
mxdev==5.4.1
```

`Zope[wsgi]` explicitly requests Zope's WSGI dependencies. The editable installation `-e .[test]` refers to the package located at the project root, including its test dependencies. The generation tools are deliberately separated from the server dependencies to limit conflicts between their respective constraints.

### 3.2 Exact Role of mxdev

`mxdev` prepares development sources and rewrites requirements/constraints to make them usable by the installer. **It does not run `pip` itself and is not its dependency solver.** Its default configuration file is `mx.ini`; the name `mxdev.ini` works when explicitly provided with `-c`. [^mxdev]

**`mxdev.ini` file:**

```ini
[settings]
requirements-in = requirements-dev.txt
requirements-out = requirements-mxdev.txt
constraints-out = constraints-mxdev.txt
default-target = sources
default-update = false
```

The `sources/` convention avoids mixing external checkouts with `src/`, which contains the project package. `default-update = false` prevents automatic updates of existing checkouts: the update decision becomes explicit. This does not turn a Git branch into an immutable reference.

```bash
.venv-tools/bin/mxdev -c mxdev.ini
.venv/bin/python -m pip install -r requirements-mxdev.txt
```

In the documented workflow, the generated requirements file references the generated constraints file. Passing the **original** constraints back in can reintroduce precisely the versions you wanted to replace. [^mxdev]

```text
requirements-dev.txt ──► requirements.txt ──► constraints.txt
          │                                      │
          └─────────────────┬────────────────────┘
                        mxdev.ini
                            │
                            ▼
                 préparation par mxdev
                   │                  │
                   ▼                  ▼
        requirements-mxdev.txt   constraints-mxdev.txt
                   │                  ▲
                   └──── référence ───┘
                            │
                            ▼
                     pip ou uv pip
```

The Make target name `resolve` used later is a project convention: this step prepares the inputs, while the final resolution belongs to the installer.

### 3.3 Add a Git development repository

Example **to adapt to a real repository**, not required to run the course skeleton:

```ini
[collective.exemple]
url = https://github.com/mon-organisation/collective.exemple.git
branch = main
extras = test
```

In development, the editable mode allows modifying code without reinstalling after each Python change. However, a change in metadata, dependencies, or configuration files may require a reinstall or restart. Do not confuse `mxdev` with an automatic branch change watcher. [^mxdev]

### 3.4 Use a package already present on disk

For a local directory, the simplest solution is an editable requirement in `requirements-dev.txt`:

```text
-e ../mon.autre.package
```

If an upstream constraint pins this package and blocks replacement, intentionally configure its exclusion in `mxdev` settings:

```ini
[settings]
# Conserver aussi les autres réglages de l'exemple.
ignores = mon.autre.package
```

Another documented option, for a directory already present in `sources/mon.autre.package`:

```ini
[mon.autre.package]
vcs = fs
url = mon.autre.package
```

With `vcs = fs`, the directory or symbolic link must already exist at the expected location; `mxdev` does not download it. The generic key `path = ...` from the initial document is not the correct configuration for this use case. [^mxdev]

### 3.5 Overrides, conflicts, and traceability

Two incompatible constraints do not cancel each other by "last file priority." Example: simultaneously requesting `package==1.0` and `package==2.0` does not constitute a valid override for pip. [^pip]

An `mxdev` override can remove or replace a constraint; it does not prove that the new package respects the dependencies and expected behavior by Plone. For each deviation from the base, document the reason, tests performed, and conditions for removal.

For a release, a branch like `main` remains mutable, even without an editable install. Prefer a tagged commit or, better for delivered packages, built and stored distributions. Record source revisions and resolution results in the delivery chain.

---

## 4. Declarative configuration with pyproject.toml

### 4.1 Describe the package, not the entire infrastructure

The `pyproject.toml` here describes **the `mon.addon` extension**. It does not install PostgreSQL, create a Plone site, or configure the reverse proxy. The Plone scope shown represents the scope of this example; exact environment versions remain controlled by constraints. [^pyproject]

**`pyproject.toml` file:**

```toml
[build-system]
requires = ["setuptools>=77.0.3"]
build-backend = "setuptools.build_meta"

[project]
name = "mon.addon"
version = "1.0.0.dev0"
description = "Exemple pédagogique d'extension pour Plone 6.2"
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "Plone>=6.2,<6.3",
    "plone.api",
]

[project.optional-dependencies]
test = [
    "zope.testrunner>=8",
    "plone.app.testing",
]

[tool.setuptools]
package-dir = {"" = "src"}
include-package-data = true

[tool.setuptools.packages.find]
where = ["src"]
include = ["mon.*"]
namespaces = true
```

Dependencies in `[build-system]` are for **building** the distribution; those in `[project.dependencies]` are for **running** the package. There is no need to add `setuptools` as a runtime dependency if the code does not require it. Test tools are declared in the `test` extra, which installs the runner used by the Makefile, among other things. [^pyproject]

This example does not set an arbitrary license: add the license information and corresponding files according to the actual rights applicable to the project.

### 4.2 Namespaces: remove only what needs to be removed

In our package, `mon` is an implicit namespace: **`src/mon/__init__.py` is absent**. On the other hand, `src/mon/addon/__init__.py` is kept because `mon.addon` is a regular package. Therefore, we do not recursively remove all `__init__.py` files. [^pep420]

Plone 6.2 migrates its namespaces to this model. For an existing project, check all distributions sharing a namespace, their installation method, and the usage of `pkg_resources`. A standalone namespace migration may reveal incompatibilities with older distributions; the Plone guides detail this transition. [^upgrade62] [^namespace]

### 4.3 Include non-Python files

The skeleton uses the following files:

**File `src/mon/addon/__init__.py`:**

```python
"""Extension minimale utilisée dans le cours sur l'outillage Plone."""
```

**File `src/mon/addon/configure.zcml`:**

```xml
<configure xmlns="http://namespaces.zope.org/zope">
  <!-- Ajouter ici les déclarations ZCML de l'extension. -->
</configure>
```

**File `MANIFEST.in`:**

```text
include README.md
recursive-include src/mon/addon *.zcml *.xml *.pt *.po *.mo *.css *.js *.svg *.png
```

The `README.md` referenced by `[project]` must also exist. For example:

```markdown
# mon.addon

Extension pédagogique pour expérimenter l'outillage Plone 6.2.
```

The list of resources in `MANIFEST.in` serves as a starting point: add the formats actually used by the project. With `include-package-data = true`, it is then necessary to verify the files actually present in the distribution. **An add-on that works in editable mode may fail once installed from its wheel if ZCML, XML profiles, or templates are missing.** [^datafiles]

This skeleton loads an empty `configure.zcml`. It does not yet register a GenericSetup profile and may not appear as an installable extension in the add-ons control panel. Installing a Python distribution, loading its ZCML, and applying its profile to the site are three distinct operations.

### 4.4 Provide tests consistent with the announced command

Create `src/mon/addon/tests/__init__.py`, then:

**File `src/mon/addon/tests/test_packaging.py`:**

```python
from importlib.resources import files
import unittest

import mon.addon


class PackagingTests(unittest.TestCase):
    def test_import(self):
        self.assertEqual(mon.addon.__name__, "mon.addon")

    def test_zcml_is_packaged(self):
        resource = files("mon.addon").joinpath("configure.zcml")
        self.assertTrue(resource.is_file())
```

These two tests verify imports and the presence of a resource. **They do not demonstrate the proper functioning of a Plone site**. Complete the project with integration tests using `plone.app.testing`, configuration profile tests, and user journey recipes.

For delivery, also run tests on the built and installed package without `-e`, in a separate environment. A test that systematically re-injects the `src/` directory does not verify what is contained in the wheel.

---

## 5. Unified Operations Interface: The Makefile

### 5.1 Example Assumptions

The Makefile below assumes **GNU Make, Bash, Git, and a Python installation**, on a Unix-like environment. Commands are executed from the project root. Recipe lines begin with actual tabulations.

We choose Python 3.12 for the example, without implying it is the only valid choice. `PYTHON` selects the interpreter used to create environments; changing this variable does not convert an existing environment. To switch to a different minor Python version, rebuild the environments after stopping processes.

The separation of `.venv` / `.venv-tools` is a proposed organization. It avoids imposing on generation tools the dependency versions intended for the server. Direct tool versions are pinned, but their transitive dependencies are not yet fully locked. 

### 5.2 Reference Makefile for the Course

**File `Makefile`:**

```makefile
SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
.DEFAULT_GOAL := help
.DELETE_ON_ERROR:

PYTHON ?= python3.12
VENV := .venv
TOOLS := .venv-tools
TEMPLATE_VERSION := 3.1.0
SCRIPT ?=
export SCRIPT

.PHONY: help venv tools resolve install configure start dev console \
        run-script test check wheel clean clean-venv

help:
	@printf '%s\n' \
	  'make install      : installer le socle et le paquet éditable' \
	  'make configure    : régénérer les fichiers de configuration' \
	  'make start / dev  : démarrer au premier plan, sans/avec debug' \
	  'make test / check : tests et cohérence des dépendances' \
	  'make console      : ouvrir Zope (serveur arrêté en FileStorage)' \
	  'make run-script SCRIPT=scripts/inspect_root.py' \
	  'make wheel        : construire la wheel du paquet local' \
	  'make clean        : effacer seulement les sorties mxdev' \
	  'make clean-venv   : supprimer les deux environnements Python'

$(VENV)/bin/python:
	$(PYTHON) -m venv $(VENV)

$(VENV)/.bootstrap: $(VENV)/bin/python constraints.txt
	$(VENV)/bin/python -m pip install -c constraints.txt pip setuptools wheel
	touch $@

venv: $(VENV)/.bootstrap

$(TOOLS)/bin/python:
	$(PYTHON) -m venv $(TOOLS)

$(TOOLS)/.ready: $(TOOLS)/bin/python requirements-tools.txt
	$(TOOLS)/bin/python -m pip install -r requirements-tools.txt
	touch $@

tools: $(TOOLS)/.ready

resolve: tools
	$(TOOLS)/bin/mxdev -c mxdev.ini

install: venv resolve
	$(VENV)/bin/python -m pip install \
	  --build-constraint constraints-mxdev.txt -r requirements-mxdev.txt
	$(VENV)/bin/python -m pip check

configure: tools
	@test -f instance.yaml || { echo 'Créer instance.yaml depuis instance.example.yaml.'; exit 1; }
	@if grep -q 'REMPLACER_AVANT_USAGE' instance.yaml; then \
	  echo 'Définir un mot de passe initial propre à cette instance.'; exit 1; fi
	umask 0077; $(TOOLS)/bin/cookiecutter -f --no-input \
	  --config-file instance.yaml --checkout $(TEMPLATE_VERSION) \
	  gh:plone/cookiecutter-zope-instance

start:
	$(VENV)/bin/runwsgi -v instance/etc/zope.ini

dev:
	$(VENV)/bin/runwsgi -dv instance/etc/zope.ini

console:
	$(VENV)/bin/zconsole debug instance/etc/zope.conf

run-script:
	@test -n "$$SCRIPT" && test -f "$$SCRIPT" || { \
	  echo 'Usage : make run-script SCRIPT=chemin/vers/script.py'; exit 1; }
	$(VENV)/bin/zconsole run instance/etc/zope.conf "$$SCRIPT"

test:
	$(VENV)/bin/zope-testrunner --test-path=src -s mon.addon

check:
	$(VENV)/bin/python -m pip check

wheel: install
	$(VENV)/bin/python -m pip wheel --no-deps \
	  --build-constraint constraints-mxdev.txt --wheel-dir dist .

clean:
	rm -f -- requirements-mxdev.txt constraints-mxdev.txt

clean-venv:
	rm -rf -- .venv .venv-tools
```

The constraints file 6.2.1 contains the versions of `pip`, `setuptools`, and `wheel` used during bootstrap. The **`--build-constraint`** option requires pip 25.3 or later; the pip 26.1.2 in this base supports it. It constrains isolated build environments: a simple `-c` on installation does not automatically perform this role. [^constraints] [^pip]

`start`, `test`, and `console` do not implicitly restart a network installation. `configure` does not run on every startup. This separation makes command effects more predictable. However, the Makefile does not detect all modifications to a remote constraint chain: immutability and archiving of entries fall under the delivery procedure.

> [!warning] Scope of cleanup
> `make clean` only removes the two files produced by mxdev. `make clean-venv` only removes Python environments after stopping their processes. **Neither `var/`, `sources/`, the database, nor its blobs are build caches.** No target removes them.

### 5.3 First Execution

After creating all files of the example:

```bash
cp instance.example.yaml instance.yaml
chmod 600 instance.yaml
# Remplacer le mot de passe dans instance.yaml avant de poursuivre.

make install PYTHON=python3.12
make configure
make test
make start
```

The first plan stops with `Ctrl+C`. There is no false `stop` target here: stopping a service in production belongs to the supervisor. After modifying dependencies, restart `make install`; after modifying the YAML, explicitly run `make configure`, then restart.

To limit versioning errors:

**`.gitignore` file:**

```gitignore
.venv/
.venv-tools/
instance.yaml
instance/
var/
sources/
requirements-mxdev.txt
constraints-mxdev.txt
.mxdev_cache/
__pycache__/
*.py[cod]
*.egg-info/
build/
dist/
```

Ignoring `sources/` in the main repository does not exempt maintaining add-on modifications in their own repositories. Similarly, a `.gitignore` does not remove a secret that has already been committed: treat such a secret as exposed and renew it.

### 5.4 What Changes Does uv Bring?

Two approaches are possible; choose the one you are familiar with regarding the resolution model.

**Pip-compatible interface.** `uv pip` can install requirements prepared by `mxdev`, explicitly targeting the correct environment:

```bash
uv pip install --python .venv/bin/python -r requirements-mxdev.txt
uv pip check --python .venv/bin/python
```

This fragment replaces the requirements installation step, not the entire procedure. The build constraints policy must also be transposed and validated with the selected `uv` version. Not all `uv` commands, settings, and resolution behaviors are identical to those of pip. [^uv-compat]

**Native project management.** With `uv lock` and `uv sync`, locking is handled by `uv.lock`. Recent versions of `mxdev` offer optional integration, installed via `mxdev[uv]`, to feed the project configuration managed by uv. This mechanism is distinct from the simple processing of `requirements-*.txt` files. [^mxdev]

`uv sync` can remove distributions not belonging to the declared environment. Do not permanently add packages via `pip install` alongside a uv-synchronized project, expecting them to be retained. [^uv-sync]

### 5.5 Transitioning from a Development Environment to Delivery

The above project is **rebuildable from instructions**, but does not yet guarantee identical reconstruction: indexes, unpinning dependencies, and remote sources still play a role.

For controlled delivery, complete this base with a build chain that records the interpreter and platform, exact constraints and revisions, built distributions, their hashes, and test results. Build add-ons as wheels, test installation without editable packages, then deploy validated artifacts instead of resolving again on the server.

`pip freeze` is useful for inventorying an environment; it does not by itself provide all the guarantees of a reproducible lock. A strategy of resolved files and hashes, for example with `uv pip compile`, must be designed for the targeted dependencies and platforms. [^uv-compile]

In production, also separate configuration and secrets from artifacts, place data on persistent storage, use a non-administrative service account and a supervisor, disable debug, and explicitly handle TLS, proxy, logs, and backups. Containerization does not replace any of these decisions. [^zope-operation] [^template-backup]

A direct FileStorage serves a Zope process opening the database. Do not run multiple independent processes on the same `Data.fs` to increase capacity; instead, consider ZEO or an appropriate storage and its configuration. [^filestorage]

### 5.6 Quick Diagnosis

| Symptom | Priority Check |
| --- | --- |
| `run-wsgi: command not found` | The command is called `runwsgi`; verify the WSGI environment and installation. |
| `zope-testrunner` missing | Was the `test` extra of the local package installed in `.venv`? |
| Conflict after an override | Are the original constraints reintroduced in addition to the mxdev outputs? |
| Local package not found | Distribution name, editable path, `src/` structure, and namespace. |
| Missing configuration | Was `make configure` executed with the correct current directory? |
| Resource missing only in production | Compare the contents of the wheel and the development directory. |
| FileStorage lock | Look for a server or tool already opening the database; do not remove the lock to force access. |

The lines in this table summarize the checks developed in previous chapters; they do not replace a full analysis of the error message.

---

## 6. ZODB Maintenance and Diagnostic Tools

### 6.1 Three Different Python Contexts

| Context | What Is Available | Example |
| --- | --- | --- |
| venv interpreter | Imports from installed distributions. | `.venv/bin/python` |
| Initialized Zope console | Zope configuration and root object `app`. | `.venv/bin/zconsole debug instance/etc/zope.conf` |
| Working on a Plone site | A selected site, its component context, and, depending on the operation, a request and security context. | Application script or integration test prepared for this operation. |

The venv interpreter replaces the usual need for a `zopepy` for imports, **not the initialization of a Zope application**. Adding IPython does not perform this initialization either. Application consoles and Zope scripts go through `zconsole`. [^zope-operation]

### 6.2 Running a Script Without Passing WSGI Configuration

The path expected by `zconsole` is that of **`zope.conf`**, not `zope.ini`:

```bash
.venv/bin/zconsole run instance/etc/zope.conf scripts/inspect_root.py
```

**File `scripts/inspect_root.py`:**

```python
"""À exécuter avec zconsole run, sur une copie de travail de la base."""
import transaction


def inspect_root(root):
    """Affiche les identifiants sans valider de modification de la base."""
    try:
        print("Objets à la racine :", list(root.objectIds()))
    finally:
        transaction.abort()


# zconsole fournit l'objet racine « app » au script.
inspect_root(app)
```

This example prints the root identifiers and then aborts the transaction. `transaction.abort()` avoids committing any potentially made transactional changes in this session; it is not a confinement mechanism against external effects of the code.

In direct FileStorage, stop the server before opening the same database with a second process. Prefer a copy for explorations, new scripts, and migrations. A business script modifying data must explicitly define its controls, transactions, and error recovery.

### 6.3 Verify Objects with zodbverify

`zodbverify` helps detect objects that can no longer be loaded, especially when code or classes have been removed. It does not by itself guarantee the functional consistency of the entire site, nor the presence and validity of all blob files. [^zodbverify]

After controlled addition of the tool to a maintenance-compatible environment for the site:

```bash
.venv/bin/zodbverify -f /chemin/vers/une-copie/filestorage/Data.fs
```

The module must be able to import the persistent classes used by the database. A failure may therefore stem from the software environment as much as from the data; do not immediately conclude that the corruption is irreparable.

### 6.4 Migrating Persistent References with zodbupdate

`zodbupdate` handles changes to references to persistent classes based on adapted rules. It can also be used in specific Python 2 to Python 3 migration procedures. It is not a general "repair" command. [^zodbupdate]

```bash
# Sur une copie, après installation du code et des règles attendues.
.venv/bin/zodbupdate -f /chemin/vers/une-copie/filestorage/Data.fs
```

Its `-c` variant uses an **appropriately configured ZConfig storage configuration for the tool**. Do not pass it the WSGI file `zope.ini`, nor automatically the entire Zope server configuration. Prepare the storage file according to the backend and the documentation of the installed version. [^zodbupdate]

In an add-on that actually provides renaming rules, the declaration may take this form:

```toml
[project.entry-points."zodbupdate"]
renames = "mon.addon.migrations:RENAMES"
```

```python
# mon/addon/migrations.py — exemple fictif à adapter au refactoring réel.
RENAMES = {
    "ancien.module AncienneClasse": "nouveau.module NouvelleClasse",
}
```

The strings in this example separate the module name and class name with a space. Target modules must exist, and migrated objects must then be tested with the destination code. [^zodbupdate]

### 6.5 Backup, Pack, and Rollback

Before any operation modifying the database, maintain a consistent backup of storages and blobs, as well as the code versions and configuration required to read them back. For a small FileStorage instance, stopping the service during copying simplifies this consistency. For a live system, use a strategy compatible with the backend and **test the restoration**. An arbitrary copy of files during writes is not a valid backup proof. [^template-backup]

Do not automatically associate `--pack` with a migration. Packing removes historical data and, depending on configuration, inaccessible objects; it therefore reduces certain analysis or rollback possibilities. Schedule it separately, after validation and in accordance with the retention policy. [^template-pack]

> [!danger] Unreliable Persistent Data
> Do not open an unknown-origin ZODB in a trusted environment: loading persistent objects involves Python deserialization mechanisms and class code. A database to be analyzed should be treated as potentially dangerous input. [^pickle]

Maintenance tools are not part of the minimal executable core of the course: add them to maintenance requirements, choose versions compatible with the database to be processed, and verify their options with `--help`. Automatically adding them to every production server is unnecessary.

---

## 7. Migration Guide: From Buildout to mxdev

> [!important] Separate Changes
> Migrating tooling, upgrading Plone, a major Python change, and storage conversion are distinct operations. Combining them without intermediate steps makes error attribution and rollback more difficult. First migrate to consistent application versions when possible.

### 7.1 Prepare an Inventory Before the Five Steps

Keep the functional Buildout, its extensions, its actually installed versions, its checkouts and their commits. Note ZCML files, environment variables, configured products, paths, ports, and external services. Inventory databases, blobs, and additional mounts separately.

For each recipe, identify the service provided: Python distribution, system library, generated file, scheduled task, backup, ZEO instance, or monitoring. **A recipe that builds a binary or configures a service does not necessarily get replaced by a line in `requirements.txt`.** [^comparaison]

Finally establish a reference recipe: opening the site, authentication, editing, downloading attachments, searching, background tasks, and essential business functions.

### 7.2 Step 1 — Convert Requirements and Constraints

Replace references to the `versions.cfg` of the chosen release with its pip constraints, when that release provides the intended installation path. Carry over the instance requirements, extras, and justified local overrides. Do not install the latest Plone under the constraints of an older foundation.

```text
# Exemple pour le socle utilisé dans ce cours.
-c https://dist.plone.org/release/6.2.1/constraints.txt
Plone
Zope[wsgi]
```

Do not confuse Buildout recipe versions with the versions of packages required for the server to function: some orchestration dependencies no longer belong in the application environment.

### 7.3 Step 2 — Convert Development Sources

Example of conversion:

```ini
# Avant : mr.developer
[sources]
collective.exemple = git https://github.com/orga/collective.exemple.git branch=main
```

```ini
# Après : section ajoutée au fichier mxdev.ini
[collective.exemple]
url = https://github.com/orga/collective.exemple.git
branch = main
```

Adjust URLs to real repositories. Verify extras, paths of existing repositories, and update policies. For reliable comparison during migration, keep the same commits rather than taking the opportunity to update all branches. [^mxdev]

### 7.4 Step 3 — Reproduce Zope and WSGI Configuration

Generate a test instance, then compare the **actual** settings: locations of databases and blobs, ZCML loading, authentication, logging, environment variables, proxy, HTTP limits, storage, and application parameters.

Compare `zope.conf` and `zope.ini`: these files cover two different levels. A matching port number does not establish equivalence between instances. [^zope-operation]

Never accidentally link a test configuration to the production database. Use explicitly distinct paths and accounts. After restoring the copy, run the reference recipe and the selected data checks.

### 7.5 Step 4 — Modernize Local Packages in Controlled Batches

Migrate metadata to `pyproject.toml` without duplicating it. Distinguish build, runtime, and test dependencies; preserve entry points, resources, and configuration profiles. Build a distribution and verify its contents.

For namespaces, apply a consistent strategy across all affected distributions. Remove a `__init__.py` only after confirming it corresponds to a namespace to be converted; keep those for regular packages and any initialization that is genuinely necessary. For Plone 6.2, refer to the namespace migration guide and old `pkg_resources` usage. [^namespace] [^upgrade62]

A packaging change must not unintentionally rename persistent class modules. If renaming is necessary, treat it as a separate data migration with appropriate rules and tests.

### 7.6 Step 5 — Install Team Commands and Deployment

Set up explicit operations: install, configure, test, start, diagnose, and clean up. Then recreate the environment in a new directory, without relying on paths or packages present only on the developer's machine.

The success of `make install && make start` is necessary but insufficient. Also compare business functions, extension behavior, served files, ZODB mounts, permissions, logs, and expected performance.

### 7.7 Validate the Switch and Rollback

Validation must cover a clean build, meaningful tests, repeated restoration, and switching to the data copy. Then prepare final synchronization, stopping writes, and post-restart verification.

The rollback plan must specify a **compatible combination of code and data**. Returning to the old Python environment is insufficient when a migration has already transformed the database. Also specify how writes arriving after the switch will be handled: restoration to a specific point in time, acceptable loss, or a tested recovery mechanism.

---

## 8. Conclusion and Validation of Acquired Knowledge

The value of common Python tooling lies in making responsibilities more readable, not in replacing a set of recipes with implicitly equivalent commands. A solid organization can answer four questions: **what is being installed, with which versions, according to which configuration, and on which data?**

Buildout can remain relevant in an existing environment or for an organization that masters its recipes. For a project based on pip or uv, `mxdev` becomes useful when source and constraint management justifies it; a small project is not required to adopt it. The proposed Makefile is an explicit convention, not a universal Plone standard. [^comparaison]

### 8.1 Three Exercises

**Constraints.** A file contains `Plone==6.2.1`, and only `pip install -c constraints.txt mon.addon` is executed. Why can Plone be installed despite `Plone` not being a direct argument? Because it may be requested by dependencies of `mon.addon`; the constraint then selects an acceptable version. Without direct or transitive requirements, it does not trigger its installation.

**Configuration.** Why is `zconsole run instance/etc/zope.ini script.py` not equivalent to a WSGI launch? Because `zconsole` expects Zope configuration, while `runwsgi` receives WSGI configuration from the command line.

**Distribution.** An add-on works in `src/` but loses its XML profiles after delivery. What to check? The actual contents of the wheel, resource inclusion rules, and the absence of source directory re-injection in delivery tests.

These exercises apply the distinctions established in chapters 3, 4, and 6.

### 8.2 Migration Completion Criteria

Migration is considered complete when the environment can be recreated from managed inputs, the effective configuration is understood, and tests focus on delivered artifacts and useful functions. It must also leave a restorable backup, a documented operating procedure, and a rollback plan compatible with the data.

### 8.3 What This Revision Corrects and Adds

| Document Point | Correction or Addition |
| --- | --- |
| "Proprietary Buildout" and universal abandonment. | Distinction between free software, specialized tool, and architectural choice. |
| Instance model presented as a full project generator. | Distinction between Cookieplone / Cookiecutter instance and explicitly assembled directory structure. |
| `instance.ini` replacing `zope.conf`. | Separation between WSGI, Zope, and ZCML. |
| `run-wsgi`, `zope-command -c instance.ini`. | `runwsgi` and `zconsole` commands, with correct configuration types. |
| Constraints treated as full locking. | Requirements, constraints, resolution, and delivery distinguished. |
| Local `path` key in mxdev. | Editable path in requirements or `vcs = fs` configuration. |
| Broad cleaning and incomplete targets. | Limited cleaning, isolated tools, and commands with explicit effects. |
| Maintenance and `--pack` without safeguards. | Working copy, consistent backup, tool scope, and separate pack. |
| Generic removal of `__init__.py`. | Controlled migration of namespaces and verification of distributions. |
| Few delivery verification checks. | Packaging tests, no-editables strategy, cutover and rollback procedure. |

### 8.4 Validation Limitations

The revision is based on the official sources referenced below. Local checks have verified the syntax of YAML, TOML, INI, XML, Python, and Bash examples, as well as the reading of the Makefile and its main targets with `make -n`. The two packaging tests pass on the sources, then on the contents of the built wheel, outside the source directory. Cleanup commands were executed on a disposable copy containing sample files: data and sources are preserved.

These tests use Python 3.13.5 and the already available build backend in the review environment; they do not reproduce the full installation with the base version. **The full Plone server has not been installed or started**, and no database migration has been executed. The constraints of release 6.2.2 remain to be verified before updating the educational base.

The names `mon.addon`, `collective.exemple`, fictional organization URLs, and renaming rules illustrate the mechanisms. The two packaging tests are intentionally limited; they do not certify addon compatibility nor serve as production testing.

## Primary Resources and Sources

Sources consulted for the revision of **September 20, 2026**. Links containing `latest` may evolve; constraints 6.2.1 and the 3.1.0 tag of the template identify the references used for the examples. The references serve to distinguish documented behaviors from the organizational choices proposed in this course.

[^plone-pypi]: Plone — [publication and history on PyPI](https://pypi.org/project/Plone/). Version 6.2.2 observed; file upload dates and changelog dates distinguished.
[^release]: Plone 6.2.1 — [release notes](https://dist.plone.org/release/6.2.1/RELEASE-NOTES.md), including supported Python versions and installation paths.
[^constraints]: Plone 6.2.1 — [official constraints](https://dist.plone.org/release/6.2.1/constraints.txt).
[^comparison]: Plone documentation — [comparison of Buildout and pip](https://6.docs.plone.org/conceptual-guides/compare-buildout-pip.html).
[^install-pip]: Plone documentation — [installation with pip](https://6.docs.plone.org/admin-guide/install-pip.html).
[^cookieplone]: Plone documentation — [create a project with Cookieplone](https://6.docs.plone.org/install/create-project-cookieplone.html).
[^template-version]: `cookiecutter-zope-instance` — [release 3.1.0](https://github.com/plone/cookiecutter-zope-instance/releases/tag/3.1.0).
[^template-config]: `cookiecutter-zope-instance` — [template parameters at tag 3.1.0](https://github.com/plone/cookiecutter-zope-instance/blob/3.1.0/cookiecutter.json).
[^template-tutorial]: `cookiecutter-zope-instance` — [first Zope instance](https://plone.github.io/cookiecutter-zope-instance/tutorials/first-zope-instance.html).
[^template-workflow]: `cookiecutter-zope-instance` — [configuration workflow](https://plone.github.io/cookiecutter-zope-instance/explanation/configuration-workflow.html).
[^zcml]: `cookiecutter-zope-instance` — [ZCML parameter reference](https://plone.github.io/cookiecutter-zope-instance/reference/zcml.html).
[^filestorage]: `cookiecutter-zope-instance` — [direct FileStorage configuration](https://plone.github.io/cookiecutter-zope-instance/how-to/configure-filestorage.html).
[^template-backup]: `cookiecutter-zope-instance` — [backup and restore](https://plone.github.io/cookiecutter-zope-instance/how-to/backup-and-restore.html).
[^template-pack]: `cookiecutter-zope-instance` — [pack and collect objects](https://plone.github.io/cookiecutter-zope-instance/how-to/pack-and-gc.html).
[^cookiecutter]: Cookiecutter — [publication and documentation on PyPI](https://pypi.org/project/cookiecutter/).
[^cookiecutter-replay]: Cookiecutter — [replay of parameters](https://cookiecutter.readthedocs.io/en/stable/advanced/replay.html).
[^cookiecutter-hooks]: Cookiecutter — [generation hooks](https://cookiecutter.readthedocs.io/en/stable/advanced/hooks.html).
[^mxdev]: mxdev — [documentation, options, and history on PyPI](https://pypi.org/project/mxdev/); [project repository](https://github.com/mxstack/mxdev).
[^zope-operation]: Zope — [configuration and operation](https://zope.readthedocs.io/en/latest/operation.html).
[^pyproject]: Python Packaging User Guide — [writing a pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/).
[^pep660]: Python — [PEP 660, editable installations](https://peps.python.org/pep-0660/).
[^pep420]: Python — [PEP 420, implicit namespaces](https://peps.python.org/pep-0420/).
[^venv]: Python — [venv documentation](https://docs.python.org/3/library/venv.html).
[^wheel]: Python Packaging User Guide — [binary distribution compatibility tags](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/).
[^pip]: pip — [user guide: constraints and build constraints](https://pip.pypa.io/en/stable/user_guide/).
[^datafiles]: setuptools — [including data files](https://setuptools.pypa.io/en/latest/userguide/datafiles.html).
[^upgrade62]: Plone documentation — [migrating to Plone 6.2](https://6.docs.plone.org/backend/upgrading/version-specific-migration/upgrade-to-62.html).
[^namespace]: Plone documentation — [native namespaces](https://6.docs.plone.org/developer-guide/native-namespace.html).
[^uv-compat]: uv — [differences with pip](https://docs.astral.sh/uv/pip/compatibility/).
[^uv-sync]: uv — [locking and synchronizing a project](https://docs.astral.sh/uv/concepts/projects/sync/).
[^uv-compile]: uv — [compiling requirements and synchronization](https://docs.astral.sh/uv/pip/compile/).
[^zodbverify]: zodbverify — [documentation and examples on PyPI](https://pypi.org/project/zodbverify/).
[^zodbupdate]: zodbupdate — [migration documentation and rename rules](https://pypi.org/project/zodbupdate/).
[^pickle]: Python — [pickle security warning](https://docs.python.org/3/library/pickle.html).
