---
schema_version: 1
uid: 01M02EX5CCGB8W8W11X012JT55
titre: zc.buildout
aliases:
- zc.buildout
- buildout
- ZC.Buildout
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- deploiement
- buildout
- zope
resume: 'Course on zc.buildout: reproducible application assembly, parts and recipes, modern installation, buildout.cfg files, version management and locking, configuration inheritance, local development, diagnostic commands, and Buildout''s place in the current Python ecosystem.'
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[git]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-12-19
date_verification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CCGYQZBX1P5GJCGVT3
empreinte_source: 6e38666080dbe68435033daed3dd216c
---
# zc.buildout

> [!abstract] Objective
> Understand what zc.buildout actually assembles (`buildout.cfg`, parts, recipes, generated scripts), know how to install and make a buildout reproducible, diagnose a configuration, and position the tool relative to `venv`, pip, uv, and tox in 2026 — without declaring it dead or using it where a simpler tool suffices.

See also: [[Python]], [[Pyramid]], [[Deform]].

# Summary

**zc.buildout**, commonly referred to as **Buildout**, is a Python-written tool for assembling and automating applications. Its purpose goes beyond installing libraries: it allows describing a complete application environment in a reproducible configuration format.

A buildout can, for example:

- install Python dependencies;
- generate execution scripts;
- produce configuration files;
- assemble multiple components of an application;
- manage multiple configurations, such as development and production;
- lock versions used to reproduce an environment;
- execute specific tasks through **recipes**.

Buildout has historically been widely used in the **Zope** and **Plone** ecosystems, but its model remains interesting for any project where installing an application requires more than a simple `pip install`.

It's important to distinguish Buildout from a Python virtual environment. A `venv` isolates an interpreter and the packages installed within it; Buildout describes and builds an **application assembly**. Both can be used together.

# State of zc.buildout in 2026

As of August 29, 2026:

- the stable branch is **zc.buildout 5.2.0**, released on April 29, 2026;
- it requires **Python 3.9 or newer**;
- zc.buildout 5 installs most Python distributions by relying on `pip` and uses Python's native namespaces;
- installed packages are placed in a subdirectory `eggs/v5` to avoid compatibility issues with older Buildout generations;
- **zc.buildout 6.0.0a1** is a pre-release published on August 14, 2026. It requires Python 3.10+, `pip >= 25.0`, and notably improves support for editable PEP 660 installations.

For a new production project, we therefore normally use the **latest stable 5.x version**. We do not automatically migrate old Buildout projects to version 5 or 6: historical projects may depend on old recipes, old namespaces, or specific versions of `setuptools`.

# Course Outline

1. Introduction to Buildout
2. Installation and first buildout
3. Understanding `buildout.cfg`, parts, and recipes
4. Managing dependencies and making a buildout reproducible
5. Organizing multiple configurations and developing a local package
6. Using Buildout daily and diagnosing a configuration
7. Advanced operation and creating recipes
8. Buildout in the modern Python ecosystem and migrating an old project
9. Conclusion and resources

# 1. Introduction to Buildout

## 1.1 The Two Main Objectives

Buildout historically addresses two needs.

### Assemble and deploy an application

An application is not always just a list of Python packages. It may also require:

- launch scripts;
- configuration files;
- an application server;
- data directories;
- scheduled tasks;
- testing or administrative tools;
- sometimes non-Python components.

Buildout allows describing this assembly in versioned text files alongside the source code.

### Reproduce an environment

Buildout aims to make the assembly reproducible. With identical configuration, environment, and sources, two installations should produce the same result.

This reproducibility depends on factors including:

- the version of Python;
- the operating system;
- the versions of dependencies;
- external sources downloaded;
- the recipes used.

Buildout allows you to lock down a large portion of these elements, but it does not replace a container or a reproducible system image by itself.

## 1.2 Buildout, pip, venv, and Docker

These tools do not solve exactly the same problem.

| Tool | Primary Role |
| --- | --- |
| `pip` | Install Python distributions |
| `venv` | Isolate a Python environment |
| Buildout | Assemble and configure an application from parts and recipes |
| Docker | Isolate and reproduce a system and application environment within a container |

A modern project might, for example, use:

1. Docker to freeze the system environment;
2. a `venv` to isolate Python;
3. Buildout to build the application and generate its scripts and configuration files.

In a simpler project, Buildout may be unnecessary: `pyproject.toml`, `pip`, `uv`, `tox`, or other modern tools may suffice.

## 1.3 Essential Concepts

A buildout primarily relies on four concepts.

### The Configuration File

By default, Buildout reads:

```text
buildout.cfg
```

The syntax is similar to the INI format.

### The `[buildout]` Section

It contains the general configuration and especially the list of **parts** to build.

### Parts

A **part** represents an installation or generation unit.

Examples:

- install a Python application;
- create an interpreter;
- generate a configuration file;
- prepare a Zope instance;
- install a testing tool.

### Recipes

A **recipe** is the Python code responsible for building a part.

The following section:

```ini
[app]
recipe = zc.recipe.egg
eggs = mon-application
```

means: "build the part `app` using the recipe provided by `zc.recipe.egg`."

Buildout is therefore a **orchestration engine**, and recipes are its plugins.

# 2. Installation and First Buildout

## 2.1 Prerequisites

For the stable branch 5.2.0, Python 3.9 or newer is required.

We verify our interpreter with:

```bash
python3 --version
```

On a new project, it is recommended to install Buildout in a virtual environment rather than in the system-wide Python installation.

## 2.2 Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install zc.buildout
```

On Windows PowerShell, activating the `venv` is typically done with:

```powershell
.venv\Scripts\Activate.ps1
```

We then verify Buildout:

```bash
buildout --version
```

`pip` normally does not install a pre-release when a stable version is available. The previous command installs the latest stable version available.

For an environment where we want to explicitly control the major version, we can write:

```bash
python -m pip install 'zc.buildout>=5,<6'
```

## 2.3 First `buildout.cfg` File

Let's create a minimal file:

```ini
[buildout]
parts = py

[py]
recipe = zc.recipe.egg
eggs = requests
interpreter = py
```

Then run:

```bash
buildout
```

Buildout creates, among other directories:

```text
bin/
develop-eggs/
eggs/
parts/
```

With Buildout 5, Python distributions managed in the local cache are generally placed under:

```text
eggs/v5/
```

The `zc.recipe.egg` recipe creates an interpreter here:

```bash
./bin/py
```

We can verify that `requests` is accessible:

```bash
./bin/py -c 'import requests; print(requests.__version__)'
```

## 2.4 Install a Local Buildout Script

The command:

```bash
buildout bootstrap
```

installs a Buildout script in the `bin` directory of the buildout.

We can then use:

```bash
./bin/buildout
```

The benefit is that this local script is associated with the buildout and can respect the version constraints defined by it.

The old practice of downloading and running a `bootstrap.py` file:

```bash
python bootstrap.py
```

belongs to older generations of Buildout and should no longer be presented as the standard method for a new project.

# 3. Understanding `buildout.cfg`, Parts, and Recipes

## 3.1 General Structure

A Buildout file contains sections:

```ini
[buildout]
parts = app

[app]
recipe = zc.recipe.egg
eggs = mon-application
```

The first section is special. It describes the buildout itself.

The option:

```ini
parts = app
```

tells Buildout to install the `app` part.

The `[app]` section indicates how to build it.

## 3.2 Multiple Parts

We can build multiple elements:

```ini
[buildout]
parts =
    app
    outils

[app]
recipe = zc.recipe.egg
eggs = mon-application

[outils]
recipe = zc.recipe.egg
eggs =
    ipython
    pytest
interpreter = py-outils
```

Each recipe decides the meaning of its own options.

## 3.3 The `eggs` Option

The name `eggs` is historical. In `zc.recipe.egg`, this option actually contains **Python requirements**, one per line:

```ini
eggs =
    requests
    PyYAML >= 6
    Flask < 4
```

The syntax follows Python packaging version constraints.

It's better to write requirements on multiple lines rather than separated by commas.

## 3.4 Script Generation

`zc.recipe.egg` can generate scripts declared by installed packages in `bin/`.

Example:

```ini
[cli]
recipe = zc.recipe.egg
eggs = httpie
```

The scripts exposed by the distribution are then generated in the `bin` directory of the buildout.

We can limit or rename scripts using the `scripts` option:

```ini
[cli]
recipe = zc.recipe.egg
eggs = httpie
scripts = http=mon-http
```

An empty value disables their generation:

```ini
scripts =
```

## 3.5 Create a Dedicated Interpreter

The option:

```ini
interpreter = py
```

creates:

```text
bin/py
```

This interpreter uses the buildout's Python with the dependencies declared by the part in its module path.

It's useful for:

- testing imports;
- launching an interactive console;
- running a script in the exact environment of a part.

## 3.6 Variable Substitution

Buildout can reuse the value of another option using the syntax:

```text
${section:option}
```

Example:

```ini
[ports]
http = 8080

[application]
recipe = ma.recipe
port = ${ports:http}
root = ${buildout:directory}
```

Some useful global values include:

```text
${buildout:directory}
${buildout:bin-directory}
${buildout:parts-directory}
${buildout:eggs-directory}
```

Substitutions avoid duplicating paths and parameters across multiple sections.

## 3.7 Tracking Installed State

Buildout remembers the state of installed parts, particularly in:

```text
.installed.cfg
```

On a new run, it compares the requested configuration with the previous state and installs, updates, or uninstalls the relevant parts.

It's normal to simply restart:

```bash
./bin/buildout
```

after modifying `buildout.cfg`.

There is no modern `buildout update` command intended to update all dependencies. To change versions, we modify the constraints or pins and then restart the buildout.

# 4. Managing Dependencies and Making a Buildout Reproducible

## 4.1 Why Lock Versions

If no version is enforced, Buildout may select the most recent compatible version with the requirements at installation time.

Two installations performed months apart could then produce different environments.

For an **application**, we generally want to lock all versions after testing validation.

For a **library**, on the other hand, it's better to declare compatibility ranges rather than force all dependencies to a single version.

## 4.2 The `[versions]` Section

We can centralize versions:

```ini
[buildout]
parts = app

[app]
recipe = zc.recipe.egg
eggs = requests
interpreter = py

[versions]
requests = 2.34.2
```

By default, Buildout uses the section named `versions`.

We can choose a different name with:

```ini
[buildout]
versions = contraintes

[contraintes]
requests = 2.34.2
```

## 4.3 Separating Versions in `versions.cfg`

On a large project, it's preferable to separate the pins:

```text
buildout.cfg
versions.cfg
```

`versions.cfg`:

```ini
[versions]
requests = 2.34.2
```

`buildout.cfg`:

```ini
[buildout]
extends = versions.cfg
parts = app

[app]
recipe = zc.recipe.egg
eggs = requests
interpreter = py
```

The main file inherits values from `versions.cfg`.

## 4.4 Viewing Automatically Chosen Versions

The option:

```ini
[buildout]
show-picked-versions = true
```

displays the selected versions when they weren't locked.

To have Buildout maintain a versions file:

```ini
[buildout]
extends = versions.cfg
show-picked-versions = true
update-versions-file = versions.cfg
```

The `versions.cfg` file must contain a `[versions]` section:

```ini
[versions]
```

Buildout can then add the versions it selects.

A practical approach consists of:

1. letting Buildout resolve dependencies;
2. generating or completing `versions.cfg`;
3. running tests;
4. versioning the pins file with Git;
5. then refusing any unlocked versions.

## 4.5 Refusing Unlocked Versions

When the versions file is complete:

```ini
[buildout]
allow-picked-versions = false
```

Buildout fails if a dependency must be chosen without an explicit pin.

This option is very useful for detecting the appearance of a new unbounded transitive dependency.

## 4.6 The `-N` option

By default, Buildout checks if newer versions are available.

The command:

```bash
./bin/buildout -N
```

is equivalent to:

```ini
[buildout]
newest = false
```

It avoids certain searches for newer versions and can speed up execution.

Note: `-N` **does not replace version locking**. Reproducibility primarily relies on precise constraints and a controlled environment.

# 5. Organizing multiple configurations and developing a local package

## 5.1 Inheriting a configuration with `extends`

A project can share a common configuration.

`base.cfg`:

```ini
[buildout]
parts = app

[app]
recipe = zc.recipe.egg
eggs = mon-application
interpreter = py
```

`development.cfg`:

```ini
[buildout]
extends = base.cfg
parts += outils

[outils]
recipe = zc.recipe.egg
eggs =
    pytest
    ipython
```

We then use:

```bash
./bin/buildout -c development.cfg
```

## 5.2 Adding or removing values

Buildout allows completing an inherited option with `+=`:

```ini
[buildout]
parts += outils
```

and removing it with `-=`:

```ini
[buildout]
parts -= outils
```

This mechanism allows building variants without copying the entire configuration.

## 5.3 Optional local configuration

The `optional-extends` option allows loading a file only if it exists:

```ini
[buildout]
extends = versions.cfg
optional-extends = local.cfg
```

`local.cfg` can be added to `.gitignore` and contain settings specific to a development machine.

Avoid storing secrets in it if safer mechanisms are available. A Buildout configuration is not a vault.

## 5.4 Using a local package in development

Buildout has the `develop` option to make a local Python project available in development mode:

```ini
[buildout]
develop = .
parts = app

[app]
recipe = zc.recipe.egg
eggs = mon-projet
interpreter = py
```

Changes to the local source code are then visible without reinstalling a new package archive.

In Buildout 5, development installations are now largely handled with `pip`. This facilitates the transition to modern Python packaging, but some cases using historical namespaces remain tricky.

The Buildout 6 preview further improves this with support for PEP 660 compliant editable installations and projects configured solely with `pyproject.toml`.

## 5.5 Multiple checkouts

An older or large project may develop multiple packages simultaneously:

```ini
[buildout]
develop =
    src/mon-projet
    src/ma-bibliotheque
    src/mon-plugin
```

In Zope and Plone ecosystems, extensions such as `mr.developer` have long been used to automate the retrieval and management of numerous development repositories.

# 6. Using Buildout daily and diagnosing a configuration

## 6.1 Building or rebuilding the buildout

The main command is simply:

```bash
./bin/buildout
```

or, if using the `venv` executable:

```bash
buildout
```

Buildout installs the requested parts and updates those whose configuration has changed.

## 6.2 Using another configuration file

```bash
./bin/buildout -c production.cfg
```

The `-c` option selects the main configuration file.

The filename is not a special "profile" for Buildout: `production.cfg`, `development.cfg`, or `test.cfg` are simply conventions chosen by the project.

## 6.3 Installing specific parts only

We can explicitly request specific parts:

```bash
./bin/buildout install app outils
```

This is useful for diagnosing or rebuilding part of a large buildout.

## 6.4 Displaying the version

```bash
./bin/buildout --version
```

## 6.5 Increasing verbosity

```bash
./bin/buildout -v
```

or, for even more detailed diagnostics:

```bash
./bin/buildout -vv
```

`-v` is particularly useful for understanding why a specific distribution version was selected.

## 6.6 Understanding the final configuration with `annotate`

The command:

```bash
./bin/buildout annotate
```

displays the final configuration options and especially **their origin**.

It is very useful when multiple files use `extends` and override each other.

To limit the display to a specific section:

```bash
./bin/buildout annotate versions
```

To display more calculation steps:

```bash
./bin/buildout -v annotate
```

`annotate` does not produce a simple list of Python dependencies. Its primary purpose is to explain how Buildout obtained the effective configuration.

## 6.7 Querying an option with `query`

To display the final list of parts:

```bash
./bin/buildout query parts
```

To query a specific option:

```bash
./bin/buildout query app:eggs
```

This command is useful in administration scripts and during debugging.

## 6.8 Temporarily overriding a value from the command line

The command line can override options:

```bash
./bin/buildout buildout:newest=false
```

or:

```bash
./bin/buildout versions:requests=2.32.5
```

These modifications are temporary: they do not change the `.cfg` files.

## 6.9 Debugging a recipe

The option:

```bash
./bin/buildout -D
```

launches a post-mortem debugger when an error occurs. It is especially useful for developing or diagnosing a recipe.

# 7. Advanced functionality and recipe creation

## 7.1 A recipe is a Python package

A recipe is typically distributed as a Python package. Buildout loads the recipe specified by:

```ini
[ma-part]
recipe = mon.paquet.recipe
```

The package provides a Python component that respects the API expected by Buildout.

A recipe receives, among other things:

- the buildout object;
- the part name;
- the options of the section.

It can then create files, download resources, or install components.

## 7.2 Simplified lifecycle

A standard recipe typically provides the following operations:

```text
install
update
```

- `install` builds the part when it is not yet installed;
- `update` updates an existing part when its configuration has changed.

The recipe returns the paths it created so Buildout can remove them when a part is uninstalled.

## 7.3 Why write a recipe

We write a recipe when an operation must be:

- repeatable;
- configurable in `buildout.cfg`;
- integrated into the Buildout lifecycle;
- reusable across multiple projects.

Examples:

- generating a configuration file from options;
- preparing a directory structure;
- installing an external program;
- creating launch scripts;
- automating a platform-specific operation.

For a very simple one-time task, a shell or Python script may be more readable than a custom recipe.

## 7.4 Recipes and responsibility

Each recipe interprets its own options. Two parts using different recipes can therefore have completely different syntaxes.

Always consult the documentation of the used recipe and verify:

- its latest version;
- supported Python versions;
- supported Buildout versions;
- maintenance activity;
- incompatible changes.

Much of the difficulty encountered when modernizing an old buildout comes more from historical recipes than from the `zc.buildout` engine itself.

# 8. Buildout in the modern Python ecosystem and migrating an old project

## 8.1 Buildout is not obsolete, but its role has become more specialized

Buildout remains actively maintained in 2026. The 5.x branch has significantly modernized its installation mechanism by using `pip` in most cases and improving modern namespace handling.

However, Python packaging now offers tools that cover many use cases previously handled by Buildout:

- `venv` for isolation;
- `pip` or `uv` for installation;
- `pyproject.toml` for describing a project;
- `tox` or `nox` for test environments;
- Docker or Podman for freezing the system environment;
- configuration managers and orchestrators for deployment.

Buildout retains particular value when a project already has a substantial ecosystem of recipes or when it assembles multiple components and configuration files according to a logic difficult to replace with a simple dependency manager.

## 8.2 What changes with Buildout 5

The major changes in the 5th generation include:

- installation of most distributions via `pip`;
- preferred use of native namespaces **PEP 420**;
- local development installations via `pip`;
- storage in `eggs/v5` to separate the format from older generations;
- `zc.recipe.egg` 4.x intended for Buildout 5.x.

These changes improve integration with modern Python packaging, but they may reveal incompatibilities in older projects.

## 8.3 Pay attention to old namespaces

Older Zope/Plone projects sometimes use namespaces based on `pkg_resources`.

Modern Python namespaces typically use **PEP 420**, without a specific namespace `__init__.py` file.

When migrating to Buildout 5 or 6, it is necessary to check packages sharing a namespace, especially when used in development mode.

We must not randomly remove or modify these mechanisms: a namespace migration must be tested across all affected packages.

## 8.4 Migration method for an old buildout

To modernize an older project, proceed step by step.

### Step 1 — Inventory the current environment

List:

```bash
python --version
./bin/buildout --version
python -m pip --version
```

Then identify:

- `buildout.cfg`, `versions.cfg`, and extended files;
- recipes;
- packages installed in `develop` mode;
- explicitly locked versions;
- any `bootstrap.py`;
- dependencies on `setuptools`, `pkg_resources`, or old namespaces.

### Step 2 — Save a reproducible installation

Before any migration:

- version control configuration files;
- keep the functional versions file;
- note the Python version;
- run tests;
- ideally build a reference image or container.

### Step 3 — Check recipes

For each recipe:

1. find its current version;
2. check its Python compatibility;
3. check its Buildout compatibility;
4. review its change history.

### Step 4 — Migrate one generation at a time if necessary

On a very old project, skipping multiple generations of Python, Buildout, setuptools, Zope, and Plone makes diagnosis difficult.

It is often preferable to separate:

- Python migration;
- Buildout migration;
- recipe migration;
- application framework migration.

### Step 5 — Compare effective configuration

After modifications:

```bash
./bin/buildout annotate
```

allows checking the origin of final values.

Then we rebuild the environment and run application tests.

## 8.5 Buildout 6

As of August 29, 2026, Buildout 6 is still only available in pre-release `6.0.0a1`.

This branch:

- requires Python 3.10 or newer;
- requires `pip >= 25.0`;
- modernizes the dependency on `pkg_resources` by embedding the latest version required for its own operation;
- fixes support for development packages based on PEP 660 and `pyproject.toml`.

It is interesting to test it on a development project, but a production migration must consider its pre-release status and compatibility of all used recipes.

# 9. Conclusion

Buildout is an application assembly tool, not just a dependency manager.

The key concepts to remember are:

- `buildout.cfg` describes the assembly;
- `[buildout]` lists the parts and contains global options;
- each part is built by a recipe;
- `zc.recipe.egg` installs Python distributions and generates scripts or interpreters;
- versions must be locked to ensure good reproducibility;
- `extends` allows building development, test, and production configurations from a common base;
- `develop` enables working on local packages;
- `annotate` explains the origin of the final configuration;
- running `bin/buildout` is the standard way to apply a modification;
- `buildout bootstrap` replaces older uses of `bootstrap.py` to create a local script;
- Buildout 5 is the modern stable branch as of 2026 and closely aligns Buildout with the current behavior of `pip`.

However, for a new project, we must consider whether Buildout truly adds value compared to a `venv` environment, a `pyproject.toml`, a modern dependency manager, and possibly a container. Its main advantage becomes apparent when the application needs to **assemble multiple components and generate a complete environment in a declarative manner**.

# Resources

- Official Buildout documentation: https://www.buildout.org/
- Official repository: https://github.com/buildout/buildout
- PyPI project `zc.buildout`: https://pypi.org/project/zc.buildout/
- PyPI project `zc.recipe.egg`: https://pypi.org/project/zc.recipe.egg/
- Options and commands reference: https://github.com/buildout/buildout/blob/master/doc/reference.rst
- Getting started guide: https://github.com/buildout/buildout/blob/master/doc/getting-started.rst
- Writing recipes: https://github.com/buildout/buildout/blob/master/doc/topics/writing-recipes.rst
