---
schema_version: 1
uid: 01M02EX5AW37XJGCANFP4T0M4T
titre: Deform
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
- deform
resume: 'Modern course on Deform 3 with Pyramid: Colander schemas, widgets, validation, rendering, CSRF, files, dynamic forms, and customization.'
niveau: avance
prerequis:
- '[[Pyramid]]'
- '[[Python]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-10-13
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AW2Y3TPJPPT9FRJ0J2
empreinte_source: b9f7f9aeee352f8f609547dd8c6d83f8
---
# Deform with Pyramid

> [!abstract] Objective
> Build, validate, and secure HTML forms on the server side using Deform 3 and Colander in a Pyramid application: schemas, widgets, validation, nested schemas, files, template customization, i18n, tests, and migration from Deform 2.

See also: [[Pyramid]], [[Python]], [[HTML]], [[ZC.Buildout]].

> [!info]
> This course targets **Deform 3.x**, particularly Deform **3.0.1**, released in February 2026.
> Deform 3 notably introduces the transition to **Bootstrap 5**, updates to JavaScript libraries, and support for HTML5 validation.

Deform is a Python library for generating and processing HTML forms on the server side. It enables you to:

- describe expected data using **Colander**;
- automatically generate corresponding HTML fields;
- convert HTTP submissions into Python structures;
- validate data on the server side;
- display errors at the field level;
- manage nested structures and dynamic lists;
- customize rendering with widgets and templates;
- integrate forms into [[Pyramid]] or another web framework.

Deform does not replace Pyramid or Colander: it sits between the data schema and the browser.

```text
Navigateur
    │
    │ POST multipart/form-data ou application/x-www-form-urlencoded
    ▼
Pyramid / WebOb
    │
    │ request.POST.items()
    ▼
Deform + Peppercorn
    │
    │ pstruct → cstruct
    ▼
Colander
    │
    │ désérialisation + validation
    ▼
appstruct Python
```

The three key libraries to remember are:

| Library | Role |
|---|---|
| **Deform** | form rendering, widgets, and error handling |
| **Colander** | schemas, serialization, deserialization, and validation |
| **Peppercorn** | converting HTML controls into nested structures understandable by Deform |

# Course Outline

1. [[#1. Architecture and Core Concepts]]
2. [[#2. Installation and integration with Pyramid]]
3. [[#3. Defining schemas with Colander]]
4. [[#4. Widgets and HTML rendering]]
5. [[#5. Building and processing a form]]
6. [[#6. Advanced validation]]
7. [[#7. Nested Schemas and Dynamic Collections]]
8. [[#8. Form Security]]
9. [[#9. Files, dynamic choices, and contextual data]]
10. [[#10. Template and Resource Customization]]
11. [[#11. Internationalization and Accessibility]]
12. [[#12. Tests and Application Architecture]]
13. [[#13. Migrating from Deform 2 to Deform 3]]
14. [[#14. Best Practices and Common Pitfalls]]
15. [[#15. Complete Example with Pyramid]]
16. [[#16. Conclusion and Resources]]

# 1. Architecture and Core Concepts

## 1.1. What Deform Does

A Deform form is built from a **Colander schema**. Deform transforms schema nodes into `Field` objects, associates a widget with each, and renders the form as HTML.

On submission, the reverse process occurs:

1. the browser sends name/value pairs;
2. Deform and Peppercorn reconstruct a nested structure;
3. widgets deserialize their HTML representation;
4. Colander converts values to expected Python types;
5. Colander executes validators;
6. Deform returns the **appstruct** if everything is valid;
7. otherwise, Deform raises `deform.ValidationFailure` and can render the form with errors.

## 1.2. `pstruct`, `cstruct`, and `appstruct`

These three terms frequently appear in the documentation.

### `pstruct`

The **pstruct** is the structure resulting from the form submission, before conversion by widgets.

Values are still close to the HTML protocol.

### `cstruct`

The **cstruct** is the serialized representation handled between Deform and Colander.

For example, a Python date might be represented as a string during HTML rendering.

### `appstruct`

The **appstruct** is the final Python structure usable by the application.

Example:

```python
{
    "name": "Ada",
    "age": 36,
    "newsletter": True,
}
```

The developer primarily works with the `appstruct`.

## 1.3. Schema, Field, and Widget

It's important to distinguish between three objects:

- the **schema node** describes the data and its constraints;
- the **Field** represents the Deform field during a request;
- the **Widget** describes how the data is displayed and read in the browser.

```text
colander.SchemaNode
        │
        ▼
   deform.Field
        │
        ▼
   deform.Widget
        │
        ▼
       HTML
```

A `Field` is normally not a globally reusable object across requests: Deform treats it as a request-scoped object.

## 1.4. Deform is not exclusively tied to Pyramid

Deform integrates particularly well with Pyramid but remains a framework-agnostic library.

It is therefore possible to use it with:

- Pyramid;
- a custom WSGI application;
- other frameworks capable of exposing POST data to Deform.

In this course, we will use Pyramid, as it provides the most natural integration in our context.

# 2. Installation and integration with Pyramid

## 2.1. Create a virtual environment

Using a virtual environment avoids mixing project dependencies with system dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

## 2.2. Install Deform

```bash
python -m pip install "deform>=3,<4"
```

For a Pyramid application:

```bash
python -m pip install "pyramid>=2" "deform>=3,<4" pyramid-chameleon
```

Deform installs Colander and Peppercorn as dependencies.

In a production project, versions should be locked using the project's chosen mechanism: constraint file, lockfile, [[ZC.Buildout|Buildout]], `uv`, `pip-tools`, etc.

## 2.3. Minimal integration with Pyramid

Deform provides its own Chameleon templates for its widgets. The template for the **page** containing the form can still be written using Chameleon, Jinja2, or another engine.

A minimal Pyramid configuration looks like:

```python
from deform.renderer import configure_zpt_renderer
from pyramid.config import Configurator
from pyramid.session import SignedCookieSessionFactory


def main(global_config, **settings):
    session_factory = SignedCookieSessionFactory(
        settings["session.secret"],
        httponly=True,
        secure=True,
        samesite="Lax",
    )

    config = Configurator(
        settings=settings,
        session_factory=session_factory,
    )

    config.include("pyramid_chameleon")

    configure_zpt_renderer()

    config.add_static_view(
        name="static_deform",
        path="deform:static",
        cache_max_age=3600,
    )

    config.scan()
    return config.make_wsgi_app()
```

> [!warning]
> `secure=True` assumes the application is served over HTTPS. For local development without HTTPS, this option must be adjusted.

## 2.4. CSS and JavaScript resources

Some widgets require CSS or JavaScript resources.

After creating the form:

```python
resources = form.get_widget_resources()
```

The result takes the form:

```python
{
    "css": [...],
    "js": [...],
}
```

These resources must be included by the page template when the form uses widgets that require them.

A simple approach is to return these two lists in the view's dictionary:

```python
values = {
    "form": form.render(),
    **form.get_widget_resources(),
}
```

Then, generate the URLs using `request.static_url()` if the resources are provided as asset specifications.

# 3. Defining schemas with Colander

## 3.1. Important correction: schemas are Colander schemas

Modern code should not present `deform.schema.Schema`, `deform.schema.String`, or `deform.schema.Integer` as the general API for defining fields.

Deform uses **Colander** for its schemas.

The typical import is:

```python
import colander
```

Then:

```python
class PersonSchema(colander.MappingSchema):
    name = colander.SchemaNode(
        colander.String(),
        title="Nom",
    )

    age = colander.SchemaNode(
        colander.Integer(),
        title="Âge",
        validator=colander.Range(0, 130),
    )
```

## 3.2. `MappingSchema`

A root Deform form should normally represent a **mapping**, i.e., a key/value structure similar to a Python dictionary.

```python
class ProfileSchema(colander.MappingSchema):
    username = colander.SchemaNode(colander.String())
    age = colander.SchemaNode(colander.Integer())
```

Once validated, the `appstruct` looks like:

```python
{
    "username": "grace",
    "age": 28,
}
```

## 3.3. Common types

Some useful Colander types:

| Type | Typical Python value |
|---|---|
| `colander.String()` | `str` |
| `colander.Integer()` | `int` |
| `colander.Float()` | `float` |
| `colander.Decimal()` | `Decimal` |
| `colander.Boolean()` | `bool` |
| `colander.Date()` | `datetime.date` |
| `colander.DateTime()` | `datetime.datetime` |
| `colander.Mapping()` | `dict` |
| `colander.Sequence()` | `list` |
| `colander.Tuple()` | `tuple` |

## 3.4. Required and optional fields

By default, the absence of a required field causes a validation error.

To make a field optional:

```python
nickname = colander.SchemaNode(
    colander.String(),
    missing=colander.drop,
)
```

With `colander.drop`, the missing field is not added to the `appstruct`.

You can also use:

```python
missing=None
```

but this explicitly means the Python value will be `None`.

Do not confuse:

- `default`: value used during **serialization/rendering** if missing;
- `missing`: value used during **deserialization** if input is missing.

## 3.5. `title`, `description`, and metadata

```python
email = colander.SchemaNode(
    colander.String(),
    title="Adresse électronique",
    description="Une adresse utilisée pour les notifications.",
    validator=colander.Email(),
)
```

These metadata are used by Deform templates to produce:

- the label;
- contextual help;
- certain user-accessible information.

## 3.6. Validators provided by Colander

Colander provides many validators:

```python
colander.Length(min=3, max=50)
colander.Range(min=0, max=120)
colander.Email()
colander.Regex(r"^[a-z0-9_-]+$")
colander.OneOf(["admin", "editor", "reader"])
colander.ContainsOnly([...])
colander.url
colander.uuid
```

Example:

```python
username = colander.SchemaNode(
    colander.String(),
    validator=colander.All(
        colander.Length(min=3, max=32),
        colander.Regex(r"^[a-zA-Z0-9_-]+$"),
    ),
)
```

## 3.7. Preparing a value with `preparer`

The `preparer` transforms data **after deserialization but before validation**.

```python
def normalize_email(value):
    return value.strip().lower()


email = colander.SchemaNode(
    colander.String(),
    preparer=normalize_email,
    validator=colander.Email(),
)
```

The `preparer` is useful for:

- removing unnecessary whitespace;
- normalizing case;
- converting a user format to a canonical format;
- cleaning data before validation.

It should not be used to hide insufficient security validation.

# 4. Widgets and HTML rendering

## 4.1. Role of a widget

A Deform widget performs three main operations:

1. serializing a `cstruct` to HTML;
2. deserializing form-submitted values to a `cstruct`;
3. managing the display of validation errors.

A schema describes **what the data is**; a widget describes **how the user interacts with it**.

## 4.2. Common widgets

```python
from deform import widget
```

Some common widgets:

- `widget.TextInputWidget`;
- `widget.TextAreaWidget`;
- `widget.PasswordWidget`;
- `widget.CheckboxWidget`;
- `widget.SelectWidget`;
- `widget.RadioChoiceWidget`;
- `widget.CheckboxChoiceWidget`;
- `widget.DateInputWidget`;
- `widget.DateTimeInputWidget`;
- `widget.FileUploadWidget`;
- `widget.HiddenWidget`;
- `widget.RichTextWidget`;
- `widget.SequenceWidget`.

The exact list depends on the Deform version. Consult the API of the used version before relying on a specialized widget.

## 4.3. Explicitly associating a widget

```python
class MessageSchema(colander.MappingSchema):
    subject = colander.SchemaNode(
        colander.String(),
        widget=widget.TextInputWidget(),
    )

    body = colander.SchemaNode(
        colander.String(),
        widget=widget.TextAreaWidget(rows=12),
    )
```

It is not necessary to define a widget for every field: Deform knows how to choose a default widget for many types.

## 4.4. Passwords

```python
password = colander.SchemaNode(
    colander.String(),
    widget=widget.PasswordWidget(redisplay=False),
)
```

`redisplay=False` prevents the password from being redisplayed after a validation error.

> [!important]
> A password received from a form must be **hashed** using a password-specific algorithm, such as Argon2id, before storage. Deform does not perform this business logic.

## 4.5. Choice lists

```python
role = colander.SchemaNode(
    colander.String(),
    validator=colander.OneOf(["reader", "editor", "admin"]),
    widget=widget.SelectWidget(
        values=[
            ("reader", "Lecteur"),
            ("editor", "Éditeur"),
            ("admin", "Administrateur"),
        ]
    ),
)
```

Server-side validation remains essential even if the HTML list normally prevents the user from selecting another value.

A HTTP client can manually craft a POST request.

## 4.6. HTML attributes

Widgets generally allow passing HTML attributes:

```python
widget.TextInputWidget(
    attributes={
        "autocomplete": "email",
        "inputmode": "email",
        "placeholder": "nom@example.org",
    }
)
```

HTML attributes improve usability but do not replace server-side validation.

# 5. Building and processing a form

## 5.1. Creating the form

```python
import deform

schema = ProfileSchema()
form = deform.Form(
    schema,
    buttons=("submit",),
)
```

The root schema passed to `Form` must represent a mapping.

## 5.2. Displaying an empty form

```python
html = form.render()
```

The result is an HTML string.

## 5.3. Prepopulating a form

To modify an existing object:

```python
appstruct = {
    "username": "ada",
    "age": 36,
}

html = form.render(appstruct)
```

The `appstruct` must contain **Python values**, not strings already serialized for HTML.

## 5.4. Validating a submission

```python
from deform import ValidationFailure

controls = request.POST.items()

try:
    appstruct = form.validate(controls)
except ValidationFailure as exc:
    html = exc.render()
else:
    save_profile(appstruct)
```

`form.validate()` returns the validated `appstruct`.

On error, `ValidationFailure.render()` rebuilds the form with:

- the submitted values;
- the errors associated with fields;
- any global errors.

## 5.5. The POST/Redirect/GET pattern

After a successful submission, a redirect is recommended:

```python
from pyramid.httpexceptions import HTTPFound

return HTTPFound(
    location=request.route_url("profile")
)
```

This avoids issues where refreshing the browser resubmits the form.

```text
GET /profile/edit
    ↓
formulaire
    ↓
POST /profile/edit
    ↓ validation OK
HTTP 302
    ↓
GET /profile
```

# 6. Advanced validation

## 6.1. Custom field validator

A validator receives at least the node and the value.

```python
def validate_username(node, value):
    if value.lower() in {"admin", "root", "system"}:
        raise colander.Invalid(
            node,
            "Ce nom d'utilisateur est réservé.",
        )
```

Then:

```python
username = colander.SchemaNode(
    colander.String(),
    validator=validate_username,
)
```

## 6.2. Accessing the request in a validator

For validations depending on the application, the schema can be **bound** to the request.

```python
def validate_unique_email(node, value):
    request = node.bindings["request"]

    if request.dbsession.query(User).filter_by(email=value).first():
        raise colander.Invalid(
            node,
            "Cette adresse est déjà utilisée.",
        )
```

Schema:

```python
class RegistrationSchema(colander.MappingSchema):
    email = colander.SchemaNode(
        colander.String(),
        validator=validate_unique_email,
    )
```

In the view:

```python
schema = RegistrationSchema().bind(request=request)
```

This technique avoids using global variables to access the database.

## 6.3. Validation Across Multiple Fields

To compare two values, it is often clearer to validate the entire schema.

```python
class RegistrationSchema(colander.MappingSchema):
    password = colander.SchemaNode(
        colander.String(),
        widget=widget.PasswordWidget(redisplay=False),
    )

    password_confirm = colander.SchemaNode(
        colander.String(),
        widget=widget.PasswordWidget(redisplay=False),
    )

    def validator(self, node, appstruct):
        if appstruct["password"] != appstruct["password_confirm"]:
            raise colander.Invalid(
                node["password_confirm"],
                "Les deux mots de passe sont différents.",
            )
```

This validation is more consistent than a validator attached solely to the `password` field, which would attempt to access another field.

## 6.4. Errors Discovered After Validation

Some errors are only known after `form.validate()`:

- rejection by a remote API;
- violation of a business constraint;
- a concurrency conflict;
- payment error;
- failure of an external operation.

In such cases, it may be useful to convert the business error into a form error and redisplay the form instead of returning a generic HTTP error.

The Deform documentation explains how to attach an error to the form or to an individual field after validation.

## 6.5. HTML5 Validation and Server-Side Validation

Deform 3 can generate HTML5 validation constraints.

This is useful for the user experience, but:

> [!danger]
> **Any browser-side validation can be bypassed.**
> The Colander schema must remain the single source of truth on the server.

# 7. Nested Schemas and Dynamic Collections

## 7.1. Nested Mapping

```python
class AddressSchema(colander.MappingSchema):
    street = colander.SchemaNode(colander.String())
    city = colander.SchemaNode(colander.String())
    postal_code = colander.SchemaNode(colander.String())


class PersonSchema(colander.MappingSchema):
    name = colander.SchemaNode(colander.String())
    address = AddressSchema(title="Adresse")
```

The resulting `appstruct`:

```python
{
    "name": "Ada Lovelace",
    "address": {
        "street": "...",
        "city": "London",
        "postal_code": "...",
    },
}
```

## 7.2. Sequence of Simple Values

```python
class TagsSchema(colander.SequenceSchema):
    tag = colander.SchemaNode(colander.String())


class ArticleSchema(colander.MappingSchema):
    title = colander.SchemaNode(colander.String())
    tags = TagsSchema()
```

## 7.3. Sequence of Mappings

```python
class PhoneSchema(colander.MappingSchema):
    label = colander.SchemaNode(
        colander.String(),
        validator=colander.OneOf(["home", "work", "mobile"]),
    )
    number = colander.SchemaNode(colander.String())


class PhonesSchema(colander.SequenceSchema):
    phone = PhoneSchema()


class ContactSchema(colander.MappingSchema):
    name = colander.SchemaNode(colander.String())
    phones = PhonesSchema()
```

Deform knows how to render sequences to which the user can add or remove elements.

This is one of its main advantages over a fully hand-coded HTML form.

## 7.4. Do Not Transform Every Form into a Deeply Nested Structure

The ability to create complex structures does not mean that everything should be placed in a single form.

A form that is too large increases:

- the risk of user error;
- the complexity of business code;
- the rendering cost;
- the difficulty of testing;
- the difficulty of maintaining a consistent transaction.

It is often preferable to split an operation into several coherent screens.

# 8. Form Security

## 8.1. CSRF

A POST request that modifies data must be protected against **Cross-Site Request Forgery** attacks.

Deform provides `CSRFSchema`:

```python
import colander
from deform.schema import CSRFSchema


class ProfileSchema(CSRFSchema):
    display_name = colander.SchemaNode(colander.String())
```

The schema must be tied to the request:

```python
schema = ProfileSchema().bind(request=request)
```

For this approach to work, Pyramid must have a properly configured session.

Pyramid also has its own CSRF protection mechanism and can perform validation at the view level. In a modern application, a consistent strategy should be chosen and applied to all mutable operations.

## 8.2. Never Trust Widget Values

The possible choices of a `SelectWidget` do not constitute a security control.

Example:

```python
role = colander.SchemaNode(
    colander.String(),
    validator=colander.OneOf(["reader", "editor"]),
    widget=widget.SelectWidget(
        values=[
            ("reader", "Lecteur"),
            ("editor", "Éditeur"),
        ]
    ),
)
```

Without `OneOf`, an attacker could manually submit:

```text
role=admin
```

Even with `OneOf`, it is still necessary to verify that the **authenticated user has permission** to perform the requested operation.

Data validation and authorization are two distinct problems.

## 8.3. XSS

Deform and its template engine normally escape values according to the rendering context, but extra caution is required with:

- rich text editors;
- HTML fragments;
- custom templates;
- data re-injected via `structure` or an equivalent that disables escaping.

A rich HTML field must be cleaned by an explicit policy if its content is later rendered as HTML.

## 8.4. Mass Assignment

Do not blindly pass the full `appstruct` to an ORM:

```python
# À éviter si la structure du formulaire n'est pas strictement maîtrisée.
for key, value in appstruct.items():
    setattr(user, key, value)
```

Prefer explicit assignment:

```python
user.display_name = appstruct["display_name"]
user.email = appstruct["email"]
```

This avoids an unexpected field allowing modification of a sensitive attribute.

## 8.5. Passwords and Secrets

A form may carry a secret but must never:

- log it in plain text;
- store it in plain text;
- redisplay it unnecessarily after validation;
- include it in a URL;
- insert it into error messages.

# 9. Files, dynamic choices, and contextual data

## 9.1. File Upload

Deform provides `FileUploadWidget`.

The widget requires a **temporary store** capable of temporarily holding files during the form validation cycle.

A minimal implementation might resemble a dictionary:

```python
class MemoryTmpStore(dict):
    def preview_url(self, name):
        return None
```

However, this implementation is generally **not suitable for production**:

- Unreliable files would be kept in RAM;
- No automatic expiration mechanism is provided;
- An attacker could cause excessive memory consumption.

In production, temporary storage must:

- Limit file sizes;
- Expire unused data;
- Use a non-executable location;
- Generate its own file names;
- Not trust the name provided by the browser;
- Validate the actual file content when security requires it.

## 9.2. MIME Type and Extension

A `.jpg` extension or a `Content-Type: image/jpeg` provided by the client does not prove a file is a JPEG image.

Depending on the risk level, it may be necessary to:

- Detect the actual file type;
- Decode and re-encode an image;
- Apply antivirus scanning;
- Reject active formats;
- Store files outside the public static directory.

## 9.3. Choice Values from Database

Choice lists often depend on the current context.

Colander allows using **schema binding** to build or adapt a schema per request.

Principle:

```python
schema = SomeSchema().bind(
    request=request,
    categories=categories,
)
```

The schema or its deferred values can then leverage these data.

This avoids:

- global variables;
- queries executed at module import time;
- accidentally shared data between users.

# 10. Template and Resource Customization

## 10.1. Default Rendering

Deform widgets default to **Chameleon/ZPT** templates.

Deform 3 uses a **Bootstrap 5**-based presentation.

This does not mean a Pyramid page must necessarily be in Chameleon.

A Deform-rendered form is ultimately an HTML string:

```python
rendered_form = form.render()
```

It can therefore be integrated into a Jinja2, Chameleon, or other page.

## 10.2. Adding Your Own Deform Templates

```python
from deform.renderer import configure_zpt_renderer

configure_zpt_renderer([
    "myapp:templates/deform",
])
```

A custom directory placed before default templates allows overriding specific templates.

It's better to override only the necessary templates rather than copying all Deform templates, as a full copy quickly becomes difficult to maintain during updates.

## 10.3. Form-Specific Renderer

It's possible to provide a renderer directly to the form:

```python
form = deform.Form(
    schema,
    renderer=my_renderer,
)
```

This approach avoids modifying a global renderer when multiple application components have different requirements.

## 10.4. Creating a Custom Widget

A custom widget is useful when built-in widgets are insufficient.

A widget typically needs to know:

- How to render a `cstruct`;
- How to read the received `pstruct`;
- How to report or handle errors;
- How to declare any CSS/JS resources.

Pseudo-structure:

```python
from deform.widget import Widget


class MyWidget(Widget):
    template = "my_widget"
    readonly_template = "readonly/my_widget"

    def serialize(self, field, cstruct, **kw):
        return field.renderer(
            self.template,
            field=field,
            cstruct=cstruct,
            **kw,
        )

    def deserialize(self, field, pstruct):
        return pstruct
```

Before writing a widget, check if the need can be satisfied by:

- an existing widget;
- HTML attributes;
- an overridden template;
- a small JavaScript component around a standard field.

# 11. Internationalization and Accessibility

## 11.1. Internationalization

Deform and Colander provide translation catalogs.

In Pyramid, it's possible to add translation directories:

```python
config.add_translation_dirs(
    "colander:locale",
    "deform:locale",
    "myapp:locale",
)
```

Application-specific labels and messages should also use the project's i18n system.

## 11.2. Do Not Confuse Translation and Locale

i18n of messages does not automatically handle:

- date formats;
- number formats;
- time zones;
- first/last name order;
- address formats.

These questions fall under application localization and must be considered separately.

## 11.3. Accessibility

An accessible form must at minimum preserve:

- a clearly associated `label` for each field;
- comprehensible error messages;
- full keyboard navigation;
- a consistent tab order;
- sufficient contrast;
- information that does not rely solely on color;
- explicit groupings for choice groups.

Deform templates provide a foundation, but any CSS or template customization must be tested against the project's accessibility criteria.

# 12. Tests and Application Architecture

## 12.1. Test the Schema Independently of the View

Validation logic can be directly tested with Colander.

```python
import pytest
import colander


def test_age_must_be_positive():
    schema = PersonSchema()

    with pytest.raises(colander.Invalid):
        schema.deserialize({
            "name": "Ada",
            "age": "-10",
        })
```

This test is fast and does not require a browser.

## 12.2. Test the View

Then test the following:

- `GET` of the form;
- invalid `POST`;
- error display;
- valid `POST`;
- redirection;
- actual database modification;
- permissions;
- CSRF according to the chosen configuration.

## 12.3. Avoid Business Logic in Widgets

A widget should not:

- execute a transaction;
- send an email;
- modify a user;
- directly call a complex business system.

The recommended architecture is rather:

```text
Vue Pyramid
    │
    ├─ crée/bind le schéma
    ├─ crée le formulaire
    ├─ valide avec Deform
    │
    ▼
Service métier
    │
    ├─ autorisations métier
    ├─ invariants métier
    ├─ transaction
    └─ effets externes
```

## 12.4. Create the Form per Request

Avoid:

```python
FORM = deform.Form(ProfileSchema())
```

at the global level if the form contains or may contain request-specific state.

Prefer:

```python
def make_profile_form(request):
    schema = ProfileSchema().bind(request=request)
    return deform.Form(schema, buttons=("save",))
```

The `Field` objects serve as support for temporary widget state during a request.

# 13. Migrating from Deform 2 to Deform 3

Deform 3.0 was released in February 2026 after a long period where Deform 2.x was the active branch.

## 13.1. Bootstrap 5

The major visual change is the transition to **Bootstrap 5**.

Applications that overrode Deform 2 templates must verify:

- CSS classes;
- markup structure;
- horizontal forms;
- buttons;
- input groups;
- error messages;
- JavaScript that selects elements via Bootstrap classes.

A template override written for Bootstrap 3 should not be assumed compatible with Deform 3.

## 13.2. HTML5 Validation

Deform 3 adds HTML5 validation.

After migration, test in particular:

- required fields;
- numbers;
- dates;
- email addresses;
- attributes generated by widgets;
- interaction between browser validation and server messages.

## 13.3. JavaScript Libraries

Deform 3 updates several JavaScript libraries, particularly those used by certain widgets like the rich text editor.

Any JavaScript customization depending on a specific internal version must be reevaluated.

## 13.4. Python Versions

Deform 3 has dropped the older Python versions supported by the previous branch. The current PyPI project notably lists Python 3.10, 3.11, 3.12, and 3.13 in its classifiers.

During migration, update **together**:

- Python;
- Pyramid;
- Deform;
- Colander;
- custom templates;
- frontend CSS/JavaScript libraries.

## 13.5. Recommended Migration Method

1. inventory custom forms and widgets;
2. inventory overridden Deform templates;
3. identify manual CSS/JS dependencies;
4. create a dedicated branch;
5. update dependencies;
6. run unit tests;
7. visually compare all forms;
8. test dynamic sequences;
9. test files;
10. test validation errors;
11. verify accessibility;
12. deploy to a staging environment.

# 14. Best Practices and Common Pitfalls

## 14.1. Use Colander as the Single Source of Truth

Do not duplicate the same rules in:

- the template;
- JavaScript;
- the view;
- the schema.

Server-side validation should remain as centralized as possible within the schema or business layer.

HTML/JavaScript validation may duplicate certain constraints **for ergonomics**, but should never become the sole validation.

## 14.2. Distinguish Validation from Authorization

A valid form does not mean the user has permission to perform the action.

```python
# Validation de format
user_id = colander.SchemaNode(colander.Integer())
```

does not replace:

```python
if not request.has_permission("edit", user):
    raise HTTPForbidden()
```

## 14.3. Avoid Using `request.params` by Reflex

For a standard Deform submission, `request.POST.items()` explicitly indicates that we are processing the form's POST body.

This prevents accidentally mixing GET and POST parameters.

## 14.4. Avoid `except Exception`

For Deform validation:

```python
try:
    appstruct = form.validate(request.POST.items())
except deform.ValidationFailure as exc:
    ...
```

Do not catch all exceptions as if they represented user errors. A database failure or programming error should remain visible as a genuine application error.

## 14.5. Do Not Prematurely Optimize Rendering

The dominant cost of a submission is often elsewhere:

- database;
- network;
- external APIs;
- page templates;
- business logic.

Before caching form fragments, profile the application.

Form caching depending on a request, CSRF token, or user options may additionally introduce security issues.

## 14.6. Prefer Factory Functions

```python
def make_registration_form(request):
    schema = RegistrationSchema().bind(request=request)

    return deform.Form(
        schema,
        buttons=(
            deform.Button(
                "register",
                title="Créer le compte",
                css_class="btn-primary",
            ),
        ),
    )
```

This facilitates:

- testing;
- binding;
- dependency injection;
- request-specific customization.

# 15. Complete Example with Pyramid

We will create a simple registration form.

## 15.1. Schema

```python
import colander
import deform
from deform import widget
from deform.schema import CSRFSchema


def validate_unique_email(node, value):
    request = node.bindings["request"]

    if request.dbsession.query(User).filter_by(email=value).first():
        raise colander.Invalid(
            node,
            "Un compte utilise déjà cette adresse.",
        )


class RegistrationSchema(CSRFSchema):
    username = colander.SchemaNode(
        colander.String(),
        title="Nom d'utilisateur",
        validator=colander.All(
            colander.Length(min=3, max=32),
            colander.Regex(r"^[A-Za-z0-9_-]+$"),
        ),
        widget=widget.TextInputWidget(
            attributes={
                "autocomplete": "username",
            }
        ),
    )

    email = colander.SchemaNode(
        colander.String(),
        title="Adresse électronique",
        preparer=lambda value: value.strip().lower(),
        validator=colander.All(
            colander.Email(),
            validate_unique_email,
        ),
        widget=widget.TextInputWidget(
            attributes={
                "autocomplete": "email",
                "inputmode": "email",
            }
        ),
    )

    password = colander.SchemaNode(
        colander.String(),
        title="Mot de passe",
        validator=colander.Length(min=12),
        widget=widget.PasswordWidget(
            redisplay=False,
            attributes={
                "autocomplete": "new-password",
            },
        ),
    )

    password_confirm = colander.SchemaNode(
        colander.String(),
        title="Confirmation",
        widget=widget.PasswordWidget(
            redisplay=False,
            attributes={
                "autocomplete": "new-password",
            },
        ),
    )

    newsletter = colander.SchemaNode(
        colander.Boolean(),
        title="Recevoir la newsletter",
        missing=False,
    )

    def validator(self, node, appstruct):
        if appstruct["password"] != appstruct["password_confirm"]:
            raise colander.Invalid(
                node["password_confirm"],
                "Les mots de passe ne correspondent pas.",
            )
```

> [!note]
> A constraint like `Length(min=12)` is only a pedagogical example. A real password policy must account for threat models and security recommendations applicable to the project.

## 15.2. Form Factory

```python
def make_registration_form(request):
    schema = RegistrationSchema().bind(request=request)

    return deform.Form(
        schema,
        buttons=(
            deform.Button(
                "register",
                title="Créer mon compte",
                css_class="btn-primary",
            ),
        ),
    )
```

## 15.3. Pyramid View

```python
import deform
from pyramid.httpexceptions import HTTPFound
from pyramid.view import view_config


@view_config(
    route_name="register",
    renderer="myapp:templates/register.pt",
    request_method=("GET", "POST"),
)
def register_view(request):
    form = make_registration_form(request)

    if request.method == "POST" and "register" in request.POST:
        try:
            appstruct = form.validate(request.POST.items())
        except deform.ValidationFailure as exc:
            rendered_form = exc.render()
        else:
            user = User(
                username=appstruct["username"],
                email=appstruct["email"],
                newsletter=appstruct["newsletter"],
            )

            user.set_password(appstruct["password"])
            request.dbsession.add(user)
            request.dbsession.flush()

            return HTTPFound(
                request.route_url("registration_done")
            )
    else:
        rendered_form = form.render()

    return {
        "form": rendered_form,
        **form.get_widget_resources(),
    }
```

## 15.4. Simplified Chameleon Template

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <title>Inscription</title>
</head>
<body>
    <main>
        <h1>Créer un compte</h1>
        <div tal:replace="structure form"></div>
    </main>
</body>
</html>
```

In a real application, you must also include the required CSS/JS resources for the form and the Bootstrap stylesheet adapted for Deform 3 rendering.

## 15.5. What This Example Illustrates

The schema contains:

- types;
- shape constraints;
- cross-field validation;
- database-dependent validation via `binding`;
- CSRF protection;
- widgets and HTML attributes.

The view contains:

- HTTP cycle control;
- form construction;
- call to `validate()`;
- handling of `ValidationFailure`;
- call to the persistence layer;
- redirection after success.

The business method `set_password()` contains:

- password hashing;
- optionally, the application-specific security policy.

This separation makes the code easier to test and maintain.

# 16. Conclusion and Resources

Deform remains particularly interesting for Pyramid applications that need server-side forms:

- strongly validated;
- nested;
- dynamic;
- generated from schemas;
- maintainable without manually recreating all the HTML and POST mechanics.

The key ideas to remember are:

1. **Deform renders forms, Colander describes and validates data.**
2. The root schema of a `Form` typically represents a mapping.
3. `form.render()` receives a Python `appstruct`.
4. `form.validate(request.POST.items())` returns a validated `appstruct`.
5. `ValidationFailure` allows re-rendering the form with errors.
6. Widgets determine the HTML representation, not authorization rules.
7. Browser validation never replaces server-side validation.
8. Bound schemas with `.bind()` allow injecting request context.
9. CSRF, authorization, XSS, and file uploads must be handled explicitly.
10. A migration to Deform 3 must particularly verify templates and the transition to Bootstrap 5.

## Official Resources

- Deform Documentation: <https://docs.pylonsproject.org/projects/deform/en/latest/>
- Basic Usage: <https://docs.pylonsproject.org/projects/deform/en/latest/basics.html>
- Validation: <https://docs.pylonsproject.org/projects/deform/en/latest/validation.html>
- Widgets: <https://docs.pylonsproject.org/projects/deform/en/latest/widget.html>
- Templates: <https://docs.pylonsproject.org/projects/deform/en/latest/templates.html>
- Version History: <https://docs.pylonsproject.org/projects/deform/en/latest/changes.html>
- Colander Documentation: <https://docs.pylonsproject.org/projects/colander/en/latest/>
- Pyramid Documentation: <https://docs.pylonsproject.org/projects/pyramid/en/latest/>
- Deform Demos: <https://deformdemo.pylonsproject.org/>
- PyPI: <https://pypi.org/project/deform/>

## See also

- [[Pyramid]]
- [[Python]]
- [[HTML]]
- [[CSS]]
- [[Sécurité avec Python]]
