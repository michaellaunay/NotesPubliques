---
schema_version: 1
uid: 01M02JG1VDHK8113V8K19GC56X
titre: Internationalization
aliases:
- i18n
- Localisation
- gettext
- Babel
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- internationalisation
- localisation
- gettext
- pyramid
resume: 'Course on internationalization and localization of Python applications (2026): concepts and formats, gettext (marking, plural forms, context, extraction, PO/MO catalogs), Babel (catalogs and CLDR formatting for dates, numbers, currencies), full integration in Pyramid 2.1 with Chameleon (TranslationStringFactory, localizer, language negotiation, extraction with pybabel and lingua), best practices and tooling; all examples were executed.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-20
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VD3H7NEHRFZNDZFNN7
empreinte_source: 51111754ca698156f0e3af49d96dfa4b
---
# Internationalization

> [!abstract] Objective
> Make an application translatable and localizable: understand what gets localized (messages, plurals, dates, numbers), master the gettext chain (marking, extraction, `.pot`/`.po`/`.mo` catalogs, compilation), use Babel for catalogs and locale-based formatting, and integrate everything into a Pyramid application with Chameleon templates — with a reproducible workflow.

> [!info] Course status
> Rewritten on August 29, 2026: corrected title hierarchy, merged redundant chapters, completely rewritten Pyramid chapter (the 2024 version relied on a non-existent `pyramid-babel` package). All examples were executed with Python 3.12, GNU gettext 0.21, Babel 2.18, lingua 4.16, and Pyramid 2.1.

See also: [[Python]], [[Pyramid]], [[Deform]], [[HTML]], [[ZC.Buildout]].

# Table of Contents

1. Concepts and formats
2. gettext: the translation chain
3. Babel: catalogs and locale-based formatting
4. Pyramid and Chameleon: full integration
5. Best practices
6. Cheat sheet
7. Sources

# 1. Concepts and formats

## 1.1 Internationalization and localization

- **Internationalization** (i18n: 18 letters between *i* and *n*): prepare software to be adapted to any language and region **without modifying the code** — externalized messages, Unicode encoding, no hard-coded date or number formats.
- **Localization** (l10n): produce the adaptation for a **locale** — translation, but also date, number, and currency formats, plural rules, sorting, writing direction, units, cultural conventions.
- **Locale**: language-region pair, `fr_FR`, `fr_CA`, `de_CH`; the same word may translate differently between regions, and number formats change (`1 234,50` in France, `1'234.50` in Switzerland).

## 1.2 What gets localized

| Element | Example | Tool |
|---|---|---|
| Interface messages | "Hello, world!" | gettext, Babel |
| Plurals | 1 file / 3 files; Arabic has six forms | `ngettext`, CLDR rules |
| Context | The English label *Open* translates into French as “Ouvrir” for a menu command and “Ouvert” for a status. | `pgettext` |
| Dates, times, time zones | 29 août 2026 (French) / August 29, 2026 (US English) | `babel.dates` |
| Numbers and currencies | €1,234.50 / 1 234,50 € | `babel.numbers` |
| Sorting and uppercase | é, ß, İ | `locale`, PyICU |
| Writing direction | Arabic, Hebrew | CSS `dir="rtl"` |

## 1.3 Catalog formats

- **gettext** (`.pot` template, `.po` translation, `.mo` binary): the standard in the Unix world, Python, Django, Pyramid, and professional translators; this is the format used in this course.
- **JSON / ICU MessageFormat**: JavaScript world (i18next, FormatJS), messages with plurals and gender built-in.
- **XLIFF**: XML exchange format between translation tools; **Fluent** (Mozilla) and **ARB** (Flutter) are specific to their ecosystems.

Reference data (formats, month names, plural rules) comes from **CLDR** (Unicode); Babel embeds it, PyICU exposes the full ICU library.

# 2. gettext: the translation chain

## 2.1 Marking messages in code

```python
"""Exemple gettext pur : messages, pluriels, contexte."""
import gettext
from pathlib import Path

LOCALE_DIR = Path(__file__).parent / "locale"
traduction = gettext.translation("salut", localedir=LOCALE_DIR, fallback=True)
_ = traduction.gettext
ngettext = traduction.ngettext
pgettext = traduction.pgettext                      # Python >= 3.8

def rapport(nb_fichiers: int) -> str:
    return ngettext("{n} file processed", "{n} files processed", nb_fichiers).format(n=nb_fichiers)

if __name__ == "__main__":
    print(_("Hello, world!"))
    print(rapport(1))
    print(rapport(3))
    print(pgettext("menu", "Open"))
```

Rules: the source message is in English (the pivot language for translators), the string passed to `_()` is a **literal** (the extractor cannot follow a variable), parameters are named (`{n}`) so translators can reorder them, and plurals go through `ngettext` with the count, never by concatenation.

`fallback=True` returns the source text if no catalog exists: the application works before being translated.

## 2.2 Extraction: the `.pot` file

```bash
sudo apt install gettext
mkdir -p locale
xgettext --language=Python --from-code=UTF-8 \
    --keyword=_ --keyword=ngettext:1,2 --keyword=pgettext:1c,2 \
    -o locale/salut.pot salut.py            # ou : $(find . -name "*.py")
```

The `.pot` (*Portable Object Template*) contains a header (a `msgid ""` where `msgstr` holds metadata) followed by, for each message, the source location, `msgid`, optionally `msgid_plural` and `msgctxt`, and an empty `msgstr`:

```po
#: salut.py:12
#, python-brace-format
msgid "{n} file processed"
msgid_plural "{n} files processed"
msgstr[0] ""
msgstr[1] ""

#: salut.py:18
msgctxt "menu"
msgid "Open"
msgstr ""
```

A multi-line `msgstr` is written as `msgstr ""` followed by lines in quotes terminated by `\n`. The file name, `salut`, is the **domain**: it must match the first argument of `gettext.translation`.

## 2.3 Create and translate: the `.po` file

Catalogs live in `locale/<language>/LC_MESSAGES/<domain>.po`; `LC_MESSAGES` is imposed by gettext (other categories `LC_*` concern formats, currency, sorting).

```bash
mkdir -p locale/fr/LC_MESSAGES
msginit --no-translator -i locale/salut.pot -o locale/fr/LC_MESSAGES/salut.po -l fr_FR.UTF-8
```

`msginit` fills the header, including the plural rule (`Plural-Forms: nplurals=2; plural=(n > 1);` for French). Verify that `Content-Type` indicates `charset=UTF-8`—on a machine without French locale installed, `msginit` may write `ASCII`, and `msgfmt` will then reject accents.

The translator fills the `msgstr` (text editor, Poedit, Weblate…):

```po
msgid "Hello, world!"
msgstr "Bonjour, le monde !"

msgid "{n} file processed"
msgid_plural "{n} files processed"
msgstr[0] "{n} fichier traité"
msgstr[1] "{n} fichiers traités"

msgctxt "menu"
msgid "Open"
msgstr "Ouvrir"
```

## 2.4 Update

When the code changes, regenerate the `.pot` and merge into each `.po` without losing existing translations:

```bash
xgettext --language=Python --from-code=UTF-8 --keyword=_ --keyword=ngettext:1,2 --keyword=pgettext:1c,2 \
    -o locale/salut.pot salut.py
msgmerge --update --backup=none locale/fr/LC_MESSAGES/salut.po locale/salut.pot
```

Modified messages receive the `#, fuzzy` mark: the translation is kept as a reference but **ignored at compilation** until the translator validates it and removes the mark. Removed messages are kept in comments `#~`.

## 2.5 Compile and run

```bash
msgfmt --check --statistics -o locale/fr/LC_MESSAGES/salut.mo locale/fr/LC_MESSAGES/salut.po
LANGUAGE=fr python salut.py
```

`--check` validates syntax, parameters, and header; `--statistics` counts translated messages. The `.mo` (*Machine Object*) is the binary form read at runtime; it regenerates on every change and should never be edited manually. Output obtained with `LANGUAGE=fr`:

```text
Bonjour, le monde !
1 fichier traité
3 fichiers traités
Ouvrir
```

Python chooses the language according to the variables `LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG` (in that order); `gettext.translation(..., languages=["fr"])` forces an explicit choice, which a web application should do per request.

# 3. Babel: catalogs and locale-based formatting

**Babel** is the reference Python library for internationalization: it replaces GNU gettext tools with portable `pybabel` commands (useful under Windows and in build scripts) and provides localized formatting using CLDR data.

## 3.1 The `pybabel` commands

```bash
python -m pip install Babel
pybabel extract -F babel.cfg -k _ -k "ngettext:1,2" -k "pgettext:1c,2" -o locale/messages.pot .
pybabel init    -i locale/messages.pot -d locale -l fr        # première fois
pybabel update  -i locale/messages.pot -d locale             # mises à jour, toutes les langues
pybabel compile -d locale --statistics                        # .po -> .mo
```

The `babel.cfg` file describes what to extract and with which extractor:

```ini
[python: **.py]
[jinja2: templates/**.html]
extensions = jinja2.ext.i18n
```

Babel provides the `python` and `javascript` extractors; Jinja2 provides its own. For Chameleon, see Chapter 4. The `-D <domain>` option of subcommands sets the catalog name (`messages` by default).

## 3.2 Format according to locale

```python
from datetime import date
from babel import Locale
from babel.dates import format_date
from babel.numbers import format_currency, format_decimal

print(format_date(date(2026, 8, 29), format="long", locale="fr_FR"))   # 29 août 2026
print(format_date(date(2026, 8, 29), format="long", locale="en_US"))   # August 29, 2026
print(format_currency(1234.5, "EUR", locale="fr_FR"))                 # 1 234,50 €
print(format_currency(1234.5, "EUR", locale="en_US"))                 # €1,234.50
print(format_decimal(1234567.891, locale="de_DE"))                    # 1.234.567,891
print(Locale("ar").plural_form(11))                                    # many
```

Spaces in `1 234,50 €` are non-breaking thin spaces: never reconstruct these formats manually. Babel also knows language and country names, time zones (`format_datetime`, `get_timezone_name`), units, and lists (`format_list`).

# 4. Pyramid and Chameleon: full integration

Pyramid integrates gettext natively (`pyramid.i18n`); there is **no integration package to install**. The flow below was executed with Pyramid 2.1, `pyramid_chameleon`, Babel 2.18, and lingua 4.16.

## 4.1 Configuration

```python
# monapp/__init__.py
from pyramid.config import Configurator


def main(global_config, **settings):
    config = Configurator(settings=settings)
    config.include("pyramid_chameleon")
    config.add_translation_dirs("monapp:locale/")      # catalogues monapp/locale/<lang>/LC_MESSAGES/monapp.mo
    config.add_route("accueil", "/")
    config.scan(".views")
    return config.make_wsgi_app()
```

The setting `pyramid.default_locale_name = fr` (in `.ini` file or `settings`) sets the default language. Catalogs for Deform and Colander are added similarly: `config.add_translation_dirs("deform:locale/", "colander:locale/")` (see [[Deform]]).

## 4.2 Messages in views

```python
# monapp/views.py
from pyramid.i18n import TranslationStringFactory
from pyramid.view import view_config

_ = TranslationStringFactory("monapp")               # domaine = nom du catalogue


@view_config(route_name="accueil", renderer="templates/accueil.pt")
def accueil(request):
    localizer = request.localizer
    message = localizer.translate(_("Hello, world!"))
    pluriel = localizer.pluralize("${n} file", "${n} files", 3, domain="monapp", mapping={"n": 3})
    return {"message": message, "pluriel": pluriel}
```

`_()` does not translate: it creates a `TranslationString` carrying the message, its domain, and parameters; translation only occurs when `request.localizer` requests it, in the request's language. Parameters are written as `${n}` (Pyramid syntax), not `{n}`.

## 4.3 Messages in Chameleon templates

```html
<html xmlns:i18n="http://xml.zope.org/namespaces/i18n" i18n:domain="monapp">
  <body>
    <h1 i18n:translate="">Welcome</h1>
    <p>${message}</p>
    <p>${pluriel}</p>
    <p i18n:translate="">Read the <a href="/doc" i18n:name="doc-link"><span i18n:translate="">documentation</span></a> first.</p>
  </body>
</html>
```

- `i18n:domain` on the root element designates the catalog;
- `i18n:translate=""` marks an element for translation; the content is the message;
- a tag **inside** a message (link, formatting) receives `i18n:name`: the translator sees `Read the ${doc-link} first.` and can move the link without touching the HTML, which addresses the issue of multi-line messages containing tags;
- attributes are translated with `i18n:attributes="title; alt"`.

Chameleon removes line breaks and extra spaces from the message before searching for the translation, which allows messages written across multiple lines in the template.

## 4.4 Extraction and catalogs

Babel does not have a Chameleon extractor; **lingua** (`pot-create`) extracts `.pt` templates and Python, but does not accept the form `pluralize(..., domain=..., mapping=...)`. The simplest workflow combines both and merges with `msgcat`:

```bash
python -m pip install Babel lingua
printf '[python: monapp/**.py]\n' > babel.cfg

pybabel extract -F babel.cfg -k _ -k "pluralize:1,2" -o /tmp/python.pot .   # Python, pluriels compris
pot-create -o /tmp/templates.pot monapp/templates/                          # gabarits Chameleon
msgcat --use-first /tmp/python.pot /tmp/templates.pot -o monapp/locale/monapp.pot

pybabel init   -i monapp/locale/monapp.pot -d monapp/locale -l fr -D monapp   # première fois
pybabel update -i monapp/locale/monapp.pot -d monapp/locale -D monapp         # ensuite
pybabel compile -d monapp/locale -D monapp --statistics
```

The expected catalog is `monapp/locale/fr/LC_MESSAGES/monapp.po`, with domain `monapp` — the same name as in `TranslationStringFactory` and `i18n:domain`. These five commands fit into a `Makefile` (`make extract`, `make update`, `make compile`) or a project task.

## 4.5 Choosing the request language

By default, Pyramid reads the `_LOCALE_` parameter or cookie, then falls back to `pyramid.default_locale_name`. The result on the above application:

```text
GET /               -> Welcome / Hello, world! / 3 files / Read the documentation first.
GET /?_LOCALE_=fr   -> Bienvenue / Bonjour, le monde ! / 3 fichiers / Lisez d'abord la documentation.
```

To respect the browser's `Accept-Language` header, register a **locale negotiator**:

```python
# monapp/locale_negotiator.py
LANGUES = ("fr", "en")


def negocier(request):
    explicite = request.params.get("_LOCALE_") or request.cookies.get("_LOCALE_")
    if explicite in LANGUES:
        return explicite
    return request.accept_language.lookup(LANGUES, default="fr")
```

```python
config.set_locale_negotiator(negocier)
```

A “Change Language” view sets the `_LOCALE_` cookie and redirects. The current language is available everywhere via `request.locale_name`, and Babel can format dates and numbers using `request.locale_name` as the locale.

# 5. Best Practices

- **Full messages** : one sentence per message; never concatenate (`_("Hello") + name`), as word order changes between languages. Named parameters: `_("Hello ${name}", mapping={"name": name})`.
- **Plurals** : always use `ngettext`/`pluralize`, even when English doesn't vary; the plural rule in the catalog (`Plural-Forms`) is for the target language, not the source.
- **Context** : `pgettext("menu", "Open")` resolves ambiguity for short words; translator comments `#. ` are added with `--add-comments=TRANSLATORS:` (xgettext) or `-c TRANSLATORS:` (pybabel).
- **Do not translate formatting elements** : dates, numbers, currencies, and lists go through Babel, not through messages.
- **Exhaustive marking** : all visible text, including error messages, `alt`/`title` attributes, and form labels (Deform translates its widgets, not your labels).
- **Quality** : `msgfmt --check`, `pybabel compile --statistics` in continuous integration, failing if a catalog has untranslated or `fuzzy` messages in production; review by a native speaker; **pseudo-localization** (a catalog that elongates and accents each message) to catch missing strings and overly narrow layouts.
- **Organization** : one domain per application, a versioned catalog repository, a translation platform (Weblate, Transifex, Crowdin) when translators aren't developers; `.mo` files are build artifacts, not to be committed.
- **Encoding** : UTF-8 everywhere, `charset=UTF-8` in each `.po`.

# 6. Cheat sheet

| Requirement | Command |
|---|---|
| Extract (gettext) | `xgettext --language=Python --from-code=UTF-8 -k_ -kngettext:1,2 -kpgettext:1c,2 -o locale/dom.pot files.py` |
| Extract (Babel) | `pybabel extract -F babel.cfg -k _ -k "ngettext:1,2" -o locale/messages.pot .` |
| Extract (Chameleon) | `pot-create -o templates.pot myapp/templates/` followed by `msgcat` |
| Create a language | `msginit -i dom.pot -o fr/LC_MESSAGES/dom.po -l fr_FR.UTF-8` or `pybabel init -l fr` |
| Update | `msgmerge --update` or `pybabel update` |
| Compile | `msgfmt --check --statistics` or `pybabel compile --statistics` |
| Test a language | `LANGUAGE=fr python app.py`; in Pyramid `?_LOCALE_=fr` |
| Format | `format_date`, `format_currency`, `format_decimal` (Babel) |
| Pyramid | `TranslationStringFactory`, `config.add_translation_dirs`, `request.localizer`, `config.set_locale_negotiator` |

# 7. Sources

- Python documentation, `gettext` module: <https://docs.python.org/3/library/gettext.html>
- GNU gettext: <https://www.gnu.org/software/gettext/manual/>
- Babel: <https://babel.pocoo.org/>
- lingua: <https://github.com/wichert/lingua>
- Pyramid, "Internationalization and Localization" chapter: <https://docs.pylonsproject.org/projects/pyramid/en/latest/narr/i18n.html>
- Chameleon, `i18n:` attributes: <https://chameleon.readthedocs.io/en/latest/reference.html#i18n>
- Unicode CLDR: <https://cldr.unicode.org/>
- Weblate: <https://weblate.org/>
