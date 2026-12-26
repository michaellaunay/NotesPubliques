---
schema_version: 1
uid: 01M02EX5C2561BM9VFYMVJ4656
titre: SOLID Principles in Object-Oriented Design
aliases:
- Principes SOLID en COO
- Principes SOLID
- SOLID OO
- SOLID OOP
- SRP
- OCP
- LSP
- ISP
- DIP
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- conception-orientee-objet
- architecture-logicielle
- design-patterns
- refactoring
- tests
resume: 'Comprehensive course on the five SOLID software design principles: SRP, OCP, LSP, ISP, and DIP, featuring Python examples, architectural implications, relationships with design patterns, testing, dependency injection, and common misinterpretations.'
niveau: intermediaire
prerequis:
- '[[Architecture des logiciels]]'
- '[[Design patterns]]'
- '[[Python]]'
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
uid_source: 01M02EX5C2CF5E630AQC7QTFHB
empreinte_source: 309109f15f235772a12937956cbc41f4
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 396 to 10,237 words, complete replacement of the previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history.

# SOLID Principles in Object-Oriented Design

> [!abstract] Objective
> Understand the five **SOLID** principles as reasoning tools for responsibilities, variations, type contracts, and dependencies. The goal is not to mechanically produce many small classes or interfaces, but to design software that remains understandable and modifiable as needs change.

See also: [[Architecture des logiciels]], [[Design patterns]], [[C++]], [[Python]], [[Pyramid]], [[SOLID]].

> [!warning] Do not confuse two different topics
> This course covers **SOLID in software design**: SRP, OCP, LSP, ISP, and DIP.
>
> The course [[SOLID]] covers the **Solid / Social Linked Data** project by Tim Berners-Lee, related to Pods, RDF, and the decentralized web.

> [!important] Core idea
> SOLID is neither a standard, nor an automatic recipe, nor a measurable goal to achieve at 100%. They are **design principles**. They mainly help identify where a local change might cause disproportionate side effects.

## Table of Contents

1. [[#1. Why SOLID?]]
2. [[#2. Origin and Scope of the Principles]]
3. [[#3. Reading SOLID Correctly]]
4. [[#4. S — Single Responsibility Principle (SRP)]]
5. [[#5. O — Open Closed Principle (OCP)]]
6. [[#6. L — Liskov Substitution Principle (LSP)]]
7. [[#7. I — Interface Segregation Principle (ISP)]]
8. [[#8. D — Dependency Inversion Principle (DIP)]]
9. [[#9. How the Five Principles Reinforce Each Other]]
10. [[#10. SOLID and Design Patterns]]
11. [[#11. SOLID in Python]]
12. [[#12. SOLID in C++]]
13. [[#13. SOLID at the Architectural Scale]]
14. [[#14. SOLID and Testing]]
15. [[#15. Useful metrics and signals]]
16. [[#16. Refactoring Existing Code with SOLID]]
17. [[#17. Anti-patterns and misinterpretations]]
18. [[#18. Case study: processing a command]]
19. [[#19. Practical exercises]]
20. [[#20. Code review checklist]]
21. [[#21. Glossary]]
22. [[#22. Sources and references]]

---

# 1. Why SOLID?

Software typically becomes difficult to maintain not because a particular statement is too complex, but because the **relationships between components** make changes risky.

Common symptoms include:

- a small business request requires modifying many unrelated files;
- a class knows about the database, HTTP format, email format, and business rules;
- adding a new payment provider requires modifying a long chain of `if` statements;
- a subclass raises `NotImplementedError` for inherited methods;
- a unit test requires starting a database or external server;
- an interface changes and ten implementations must add empty methods;
- high-level components directly import every technical library used by the application.

These symptoms often reflect two properties:

```text
couplage fort + responsabilités mal séparées
```

SOLID aims to improve:

- **understanding** of the code;
- **locality of changes**;
- **testability**;
- **substitutability** of components;
- **dependency management**;
- the ability to introduce variation where it is truly needed.

## 1.1 A Change Cost Problem

Consider an application that calculates an invoice, records it, generates a PDF, and sends an email.

A naive implementation might concentrate everything in a single class:

```python
class InvoiceService:
    def process(self, order):
        total = sum(line.price * line.quantity for line in order.lines)

        connection = psycopg.connect(...)
        connection.execute(
            "INSERT INTO invoices (...) VALUES (...)"
        )

        pdf = render_pdf(order, total)
        smtp = smtplib.SMTP("smtp.example.com")
        smtp.send_message(...)

        return total
```

This class has multiple independent reasons to change:

```text
règle de calcul
    + schéma SQL
    + moteur PDF
    + serveur SMTP
    + format du message
```

Even if the code is only twenty lines long, its conceptual responsibility is already too broad.

## 1.2 The goal is not to maximize the number of classes

A misreading of SOLID sometimes leads to this:

```text
1 fonction
→ 1 interface
→ 1 implémentation
→ 1 factory
→ 1 adapter
→ 1 wrapper
```

without any real need for variation.

This increases:

- the number of files;
- indirection;
- cognitive load;
- the time required to follow the execution;
- the difficulty in understanding a simple case.

> [!tip]
> An abstraction comes with a cost. SOLID helps place abstractions where they protect an important decision or a real variation. It does not require abstracting every line of code.

## 1.3 Maintainability and scalability do not mean "extensible everywhere"

A maintainable system is not a system capable of accommodating any imaginable change.

A more practical definition is:

> the system allows making **probable and observed** changes without unnecessarily propagating their effects throughout the code.

This is why SOLID should be combined with:

- observing real changes;
- testing;
- refactoring;
- domain knowledge;
- simplicity.

---

# 2. Origin and Scope of the Principles

## 2.1 Robert C. Martin and the Design Principles

The five principles now grouped under the SOLID acronym are primarily associated with the work of **Robert C. Martin** on object-oriented design.

His text *Design Principles and Design Patterns*, published around 2000, presents a set of principles aimed at limiting what he describes as the progressive degradation of software design: rigidity, fragility, immobility, and unnecessary complexity.

The SOLID acronym was later popularized to memorize five of these principles:

```text
S  Single Responsibility Principle
O  Open Closed Principle
L  Liskov Substitution Principle
I  Interface Segregation Principle
D  Dependency Inversion Principle
```

The acronym is commonly attributed to **Michael Feathers** in the early 2000s.

## 2.2 Not all principles have the same origin

The LSP is particular.

It builds on the work of **Barbara Liskov** on abstraction and subtyping, then on the article by Barbara Liskov and Jeannette Wing, *A Behavioral Notion of Subtyping*, published in 1994.

The core idea is stronger than:

```text
"la sous-classe possède les mêmes méthodes"
```

It requires that the subtype respects the **behavioral properties** promised by the base type.

## 2.3 SOLID goes beyond strict object-oriented programming

Historical formulations often speak of:

- classes;
- inheritance;
- interfaces;
- object-oriented modules.

But the problems addressed are more general:

- responsibility;
- dependency;
- abstraction;
- stability of contracts;
- ability to substitute an implementation;
- separation of consumers.

Thus, SOLID ideas can be applied in:

- a functional program;
- Python modules;
- a hexagonal architecture;
- microservices;
- plugins;
- processing pipelines;
- a web application.

However, one should avoid artificially applying the terms "class" and "interface" to paradigms that do not require them.

## 2.4 SOLID is not synonymous with Clean Architecture

The concepts overlap, but they are not identical.

```text
SOLID
  = principes de conception

Clean Architecture
  = style architectural centré sur la direction des dépendances

Design patterns
  = solutions récurrentes à des problèmes de conception

Dependency Injection
  = technique de fourniture des dépendances
```

The DIP strongly influences architectures such as:

- Ports and Adapters;
- Hexagonal Architecture;
- Onion Architecture;
- Clean Architecture.

But using such an architecture does not guarantee that all classes adhere to SRP, LSP, or ISP.

---

# 3. Reading SOLID Correctly

Before studying each letter, it's important to avoid several misunderstandings.

## 3.1 They are principles, not laws

An absolute rule looks like:

```text
"une classe doit avoir exactement une méthode"
```

SOLID does not work that way.

Instead, it proposes questions:

```text
Qui demande ce changement ?
Quel comportement doit pouvoir varier ?
Ce sous-type respecte-t-il le contrat ?
Ce client dépend-il de méthodes inutiles ?
La politique métier dépend-elle d'un détail technique ?
```

## 3.2 Principles are judged in the context of change

A class can be small yet violate SRP.

Another can be long but consistent if all its operations change for the same reason.

Similarly, a dependency on a concrete class is not automatically a violation of DIP.

Example:

```python
from datetime import datetime

now = datetime.now()
```

Systematically creating an `IDatetimeFactory` abstraction does not necessarily have value.

On the other hand, if the concept of a clock makes testing impossible:

```python
class TokenService:
    def __init__(self, clock):
        self.clock = clock
```

the abstraction may become useful.

## 3.3 Cohesion and Coupling

SOLID aims to achieve globally:

```text
forte cohésion à l'intérieur d'un composant
faible couplage entre composants indépendants
```

### Cohesion

An unit is cohesive when its elements contribute to a single responsibility.

### Coupling

Two units are coupled when a modification to one risks requiring a modification to the other.

The goal is not zero coupling, which is impossible in a useful system.

The goal is coupling that is:

- explicit;
- justified;
- directed in a controlled direction;
- stable where it matters.

## 3.4 Useful Abstraction vs Speculative Abstraction

A useful abstraction typically protects:

- a boundary with an external service;
- a business policy;
- a family of observed variants;
- an unstable component;
- an operation difficult to test directly.

A speculative abstraction exists solely for a vague hypothesis:

```text
"un jour, peut-être, on changera de base de données"
```

> [!tip]
> The best time to create an abstraction is often when two concrete implementations or two concrete needs clearly show what should remain stable and what should vary.

---

# 4. S — Single Responsibility Principle (SRP)

## 4.1 Formulation

The **Single Responsibility Principle** is often summarized as:

> a design unit should have only one coherent reason to change.

In more recent formulations by Robert C. Martin, this "reason" can be understood as an **actor** or source of change.

The important point is not:

```text
une classe = une seule action
```

but rather:

```text
une classe = un ensemble cohérent de comportements soumis à la même responsabilité
```

## 4.2 Example of Violation

```python
class Employee:
    def calculate_pay(self):
        ...

    def report_hours(self):
        ...

    def save(self):
        ...
```

Three actors may request different changes:

```text
finance      → calculate_pay
RH           → report_hours
DBA / infra  → save
```

A modification to the storage schema has no business reason to modify the component that calculates salary.

## 4.3 Refactoring

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Employee:
    id: int
    hourly_rate: float
    hours: float


class PayrollCalculator:
    def calculate(self, employee: Employee) -> float:
        return employee.hourly_rate * employee.hours


class TimeReporter:
    def build_report(self, employee: Employee) -> dict:
        return {
            "employee_id": employee.id,
            "hours": employee.hours,
        }


class EmployeeRepository:
    def save(self, employee: Employee) -> None:
        ...
```

We have separated:

- the data model;
- the payroll rule;
- the reporting;
- the persistence.

## 4.4 One Responsibility Does Not Mean One Method

Consider:

```python
class Money:
    def add(self, other):
        ...

    def subtract(self, other):
        ...

    def multiply(self, factor):
        ...

    def format(self):
        ...
```

The first three methods may belong to a coherent responsibility: manipulating a monetary value.

`format`, however, may be questionable if the representation depends on:

- the locale;
- the display channel;
- an accounting format;
- an external API.

The decomposition therefore depends on the context.

## 4.5 SRP at the Function Level

A function like:

```python
def register_user(data):
    validate(data)
    hash_password(data)
    insert_into_database(data)
    send_welcome_email(data)
    publish_event(data)
```

may be acceptable as an **orchestrator** if it does not directly contain all implementations.

A clearer version:

```python
def register_user(command, repository, mailer, events):
    user = User.register(command)
    repository.add(user)
    mailer.send_welcome(user)
    events.publish(UserRegistered(user.id))
    return user
```

The responsibility of this function is then:

```text
orchestrer le cas d'usage "inscrire un utilisateur"
```

## 4.6 SRP and Modules

SRP can apply to:

- a function;
- a class;
- a module;
- a package;
- a service.

For example:

```text
payments/
    domain.py
    service.py
    stripe_adapter.py
    repository.py
```

is often more maintainable than a single:

```text
utils.py
```

of several thousand lines mixing all responsibilities.

## 4.7 SRP Violation Signals

Some indicators:

- name containing `Manager`, `Utils`, `Helper` without a clear responsibility;
- numerous heterogeneous dependencies;
- frequent modifications for unrelated requests;
- class difficult to name without using "and";
- tests separated into groups that share almost no state;
- imports from very different layers;
- frequent Git conflicts in the same file between independent teams.

Example of a revealing name:

```text
UserAndPaymentAndNotificationManager
```

## 4.8 Overapplying SRP

The decomposition can become excessive:

```text
GetUserNameService
SetUserNameService
NormalizeUserNameService
ValidateUserNameService
```

where a coherent object `UserName` or `User` would suffice.

> [!warning]
> SRP does not require maximizing the number of objects. It requires grouping what changes together and separating what changes for independent reasons.

## 4.9 SRP Review Questions

- Who can request a modification of this component?
- Are the reasons for change related?
- Does the component mix business logic and infrastructure?
- Does its name clearly describe its role?
- Can its responsibility be explained in a short sentence?
- Do the component's tests tell a coherent story?

---

# 5. O — Open Closed Principle (OCP)

## 5.1 Formulation

The **Open Closed Principle** requires that a software entity be:

```text
ouverte à l'extension
fermée à la modification
```

This means that a planned variation should be able to be added without continuously rewriting the stable core of the system.

> [!important]
> "Closed to modification" does not mean the file will never be modified again. It means that certain axes of variation can be handled through extension rather than repeated modification of central logic.

## 5.2 Naive Example

```python
def shipping_cost(order, carrier):
    if carrier == "post":
        return order.weight * 1.2
    elif carrier == "express":
        return order.weight * 2.5 + 5
    elif carrier == "pickup":
        return 0
    else:
        raise ValueError("unknown carrier")
```

For each new carrier:

```text
ouvrir shipping.py
modifier la fonction
ajouter une branche
retester toutes les branches
```

The function becomes the central point for all variations.

## 5.3 Introducing a Strategy

```python
from typing import Protocol


class ShippingPolicy(Protocol):
    def cost(self, order) -> float:
        ...


class PostShipping:
    def cost(self, order) -> float:
        return order.weight * 1.2


class ExpressShipping:
    def cost(self, order) -> float:
        return order.weight * 2.5 + 5


class PickupShipping:
    def cost(self, order) -> float:
        return 0.0


def shipping_cost(order, policy: ShippingPolicy) -> float:
    return policy.cost(order)
```

Adding a new carrier can become:

```python
class DroneShipping:
    def cost(self, order) -> float:
        return 15 + order.weight * 3
```

without modifying the consumer algorithm.

## 5.4 The Point of Variation Must Be Real

It would be absurd to add an interface for every addition:

```python
class AdditionStrategy(Protocol):
    def add(self, a, b): ...
```

if no variation exists.

OCP is particularly useful for:

- plugin systems;
- drivers;
- rendering engines;
- payment providers;
- pricing strategies;
- export formats;
- composite validation rules;
- event handlers.

## 5.5 Polymorphism Rather Than Central Conditionals

A large `if/elif` is not always bad.

Acceptable example:

```python
def parse_boolean(value: str) -> bool:
    if value == "true":
        return True
    if value == "false":
        return False
    raise ValueError(value)
```

It represents a closed and simple domain.

On the other hand, a dispatch that changes weekly:

```python
if provider == "stripe": ...
elif provider == "paypal": ...
elif provider == "adyen": ...
elif provider == "bank": ...
```

is a good candidate for extracting an extension point.

## 5.6 OCP with a Registry

Another strategy is to use a registry:

```python
EXPORTERS = {}


def register_exporter(name):
    def decorator(func):
        EXPORTERS[name] = func
        return func
    return decorator


@register_exporter("json")
def export_json(data):
    ...


@register_exporter("csv")
def export_csv(data):
    ...
```

The core:

```python
def export(name, data):
    return EXPORTERS[name](data)
```

does not know the full list in advance.

## 5.7 OCP and Configuration

Configuration can also move the point of variation:

```yaml
payment_provider: stripe
```

then:

```python
providers = {
    "stripe": StripePayment(...),
    "mock": MockPayment(...),
}

payment = providers[settings.payment_provider]
```

The system is not necessarily "more object-oriented," but the change is localized.

## 5.8 OCP and Inheritance

Historically, OCP is often illustrated by inheritance.

Today, **composition** is often preferred:

```text
composition
    → dépendances explicites
    → variants combinables
    → hiérarchies moins rigides
```

Inheritance remains useful when the subtype relationship is genuinely valid, leading us to the LSP.

## 5.9 Cost of Premature Extension

An architecture built for twenty variations that will never occur produces:

- unnecessary abstractions;
- difficult-to-follow configurations;
- overly generic internal APIs;
- more complex tests;
- loss of readability.

A good strategy:

```text
1. écrire la solution simple ;
2. observer la première variation ;
3. observer la deuxième variation ;
4. extraire le point commun réellement stable.
```

This approach aligns with the principle:

```text
YAGNI — You Aren't Gonna Need It
```

## 5.10 OCP Review Questions

- Which variation occurs regularly?
- Does each new variant modify the same `if`?
- Is the stable point clearly identified?
- Does the abstraction represent a real need?
- Can a variant be added without modifying the business core?
- Is the introduced complexity proportional to the benefit?

---

# 6. L — Liskov Substitution Principle (LSP)

## 6.1 Formulation

The **Liskov Substitution Principle** requires that an object of a subtype can be used wherever the base type is expected **without breaking the properties promised by the contract**.

A practical formulation:

```text
si B est annoncé comme sous-type de A,
un client correct de A doit pouvoir recevoir B
sans devoir connaître une exception spéciale pour B.
```

This principle concerns **behavior**, not just method signatures.

## 6.2 The Syntax Compatibility Trap

Consider:

```python
class Bird:
    def fly(self):
        ...


class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("penguins cannot fly")
```

Syntactically:

```text
Penguin est un Bird
```

But the `Bird` contract implicitly promises:

```text
fly() est une opération valide
```

`Penguin` does not respect this contract.

The problem comes from the model:

```python
class Bird:
    pass


class FlyingBird(Bird):
    def fly(self):
        ...


class Penguin(Bird):
    def swim(self):
        ...
```

## 6.3 Preconditions, Postconditions, and Invariants

A rigorous way to reason about LSP uses contracts.

### Precondition

Condition that the client must satisfy before the call.

### Postcondition

Property guaranteed after the call.

### Invariant

Property that remains true for the object throughout its lifetime.

A subclass should not:

- require stronger preconditions;
- provide weaker guarantees;
- break the invariants of the base type.

## 6.4 Example of Strengthened Precondition

Base type:

```python
class PaymentProcessor:
    def pay(self, amount: float) -> None:
        """Accepte tout montant strictement positif."""
```

Subtype:

```python
class PremiumPaymentProcessor(PaymentProcessor):
    def pay(self, amount: float) -> None:
        if amount < 100:
            raise ValueError("minimum 100")
```

The client could legitimately call:

```python
processor.pay(20)
```

with the base type.

The subtype strengthens the precondition and thus breaks substitutability.

## 6.5 Example of Weakened Postcondition

Base type:

```python
class Repository:
    def get(self, identifier: int) -> User:
        """Retourne un User ou lève UserNotFound."""
```

Subtype:

```python
class CachedRepository(Repository):
    def get(self, identifier: int):
        return None
```

The client of the base contract can do:

```python
user = repository.get(42)
print(user.email)
```

The subtype has weakened the guaranteed result.

## 6.6 The Famous Rectangle / Square Example

Imagine a mutable class:

```python
class Rectangle:
    def set_width(self, width):
        self.width = width

    def set_height(self, height):
        self.height = height
```

Then:

```python
class Square(Rectangle):
    def set_width(self, width):
        self.width = width
        self.height = width

    def set_height(self, height):
        self.width = height
        self.height = height
```

A client of the rectangle:

```python
def resize(rectangle: Rectangle):
    rectangle.set_width(5)
    rectangle.set_height(2)
    assert rectangle.width == 5
    assert rectangle.height == 2
```

works for `Rectangle`, but not for `Square`.

Mathematically:

```text
un carré est un rectangle
```

but this mutable object model does not necessarily allow the same behavioral subtyping.

> [!important]
> A "is a" relationship in the real world does not guarantee a correct inheritance relationship in software. The observable contract to clients is more important than taxonomy.

## 6.7 LSP and Exceptions

If the base type promises:

```text
read() lit toujours des octets disponibles
```

but a subclass regularly throws:

```python
UnsupportedOperation
```

then the client must know the subclass to protect itself.

This is often a sign that:

- the interface is too broad;
- the hierarchy is incorrect;
- multiple capabilities should be separated.

This aligns with ISP.

## 6.8 LSP and Python Duck Typing

Python allows informal structural subtyping:

```python
class FileLogger:
    def write(self, message):
        ...


class ConsoleLogger:
    def write(self, message):
        ...
```

No base class is necessary.

But LSP remains relevant:

```text
même nom de méthode
≠ même contrat
```

If `ConsoleLogger.write()` accepts a string but `FileLogger.write()` requires a specific object, the two are not truly substitutable for the client.

## 6.9 LSP and Static Typing

The compiler can check:

- certain signatures;
- certain return types;
- certain variance rules.

It generally cannot automatically check:

- business invariants;
- side effects;
- operation order;
- temporal guarantees;
- the meaning of an exception;
- idempotency.

Contract tests therefore remain useful.

## 6.10 Contract Testing

```python
def repository_contract(repository):
    user = User(id=1, email="a@example.com")
    repository.add(user)

    loaded = repository.get(1)

    assert loaded == user
```

The same test can be run against:

- `InMemoryRepository`;
- `PostgresRepository`;
- `SqliteRepository`.

If an implementation fails, it may not respect the common contract.

## 6.11 LSP Review Questions

- Does the subclass respect all promised operations?
- Does the client need to test `isinstance()` to handle a special case?
- Does an inherited method throw `NotImplementedError`?
- Are preconditions strengthened?
- Are guarantees weakened?
- Are exceptions still compatible with the contract?
- Do the base type invariants remain true?

---

# 7. I — Interface Segregation Principle (ISP)

## 7.1 Formulation

The **Interface Segregation Principle** states that a client should not be forced to depend on operations it does not use.

A very broad interface creates artificial coupling between consumers with different needs.

## 7.2 Too Broad Interface

```python
class Machine:
    def print(self, document): ...
    def scan(self, document): ...
    def fax(self, document): ...
```

A simple printer:

```python
class BasicPrinter(Machine):
    def print(self, document):
        ...

    def scan(self, document):
        raise NotImplementedError

    def fax(self, document):
        raise NotImplementedError
```

The interface forces the implementation to declare capabilities it does not have.

## 7.3 Separating Capabilities

```python
from typing import Protocol


class Printer(Protocol):
    def print(self, document) -> None:
        ...


class Scanner(Protocol):
    def scan(self) -> bytes:
        ...


class Fax(Protocol):
    def fax(self, document) -> None:
        ...
```

A multifunction machine can satisfy multiple protocols:

```python
class MultiFunctionDevice:
    def print(self, document):
        ...

    def scan(self):
        ...

    def fax(self, document):
        ...
```

A simple printer provides only:

```python
class SimplePrinter:
    def print(self, document):
        ...
```

## 7.4 Design Interfaces from the Client's Perspective

A common trap is to define an interface based on everything the implementation can do.

But ISP suggests starting from the client.

Example:

```text
Application métier
    besoin : charger un utilisateur

Admin
    besoin : charger + supprimer + lister + exporter
```

The business use case may depend on a small protocol:

```python
class UserReader(Protocol):
    def get(self, user_id: int) -> User:
        ...
```

It does not need to know about:

```python
delete()
export_csv()
rebuild_index()
```

## 7.5 ISP and Security

A minimal interface also reduces exposed capabilities.

If a component receives:

```python
AdminDatabaseConnection
```

when it only needs:

```python
UserReader
```

it potentially has much more power than necessary.

ISP therefore aligns with the security principle:

```text
least privilege
```

## 7.6 ISP and Interface Evolution

A central interface:

```python
class Storage:
    def load(...): ...
    def save(...): ...
    def delete(...): ...
    def stream(...): ...
    def lock(...): ...
    def snapshot(...): ...
```

forces all implementations to evolve when adding:

```python
def replicate(...): ...
```

More focused interfaces limit this propagation.

## 7.7 Do Not Create an Interface per Method

The extreme opposite is problematic:

```text
UserGetter
UserSaver
UserDeleter
UserLister
UserCounter
UserEmailFinder
```

without clear conceptual boundaries.

An interface should represent:

- a consistent role;
- a useful capability for a client;
- a stable contract.

## 7.8 ISP in an HTTP API

The principle does not directly apply as a rule for HTTP routes, but the idea remains useful.

An API that exposes a large object with fifty required fields for all consumers creates coupling.

It may be preferable to:

- endpoints per use case;
- adapted representations;
- permissions by capability;
- versioned schemas.

However, this must be balanced with operational complexity.

## 7.9 ISP Review Questions

- Does the client use all methods of the interface?
- Do some implementations have empty methods?
- Does a new method force unrelated changes?
- Does the interface represent a clear client role?
- Can the capabilities given to the component be reduced?
- Is the decomposition still understandable?

---

# 8. D — Dependency Inversion Principle (DIP)

## 8.1 Formulation

The **Dependency Inversion Principle** essentially requires that:

```text
la politique de haut niveau ne dépende pas directement des détails de bas niveau ;
les deux dépendent de contrats appropriés ;
les abstractions ne sont pas façonnées par les détails techniques.
```

The key word is **direction of code dependencies**.

## 8.2 Example Without Inversion

```python
class OrderService:
    def __init__(self):
        self.repository = PostgresOrderRepository()
        self.mailer = SmtpMailer("smtp.example.com")

    def submit(self, order):
        self.repository.save(order)
        self.mailer.send_confirmation(order)
```

The high-level use case directly knows:

- PostgreSQL;
- SMTP;
- construction parameters.

The dependency graph looks like:

```text
OrderService
   ├──> PostgresOrderRepository
   └──> SmtpMailer
```

## 8.3 Introducing Ports

```python
from typing import Protocol


class OrderRepository(Protocol):
    def save(self, order) -> None:
        ...


class Mailer(Protocol):
    def send_confirmation(self, order) -> None:
        ...
```

The service depends on the contracts it needs:

```python
class OrderService:
    def __init__(
        self,
        repository: OrderRepository,
        mailer: Mailer,
    ):
        self.repository = repository
        self.mailer = mailer

    def submit(self, order):
        self.repository.save(order)
        self.mailer.send_confirmation(order)
```

The implementation details implement these ports:

```python
class PostgresOrderRepository:
    def save(self, order):
        ...


class SmtpMailer:
    def send_confirmation(self, order):
        ...
```

The conceptual graph becomes:

```text
                         +---------------------+
                         | OrderRepository     |
                         | Mailer              |
                         +----------^----------+
                                    |
                  dépend de         | implémente
                                    |
+-------------------+               |
|   OrderService    |               |
+-------------------+               |
                                    |
                     +--------------+--------------+
                     |                             |
             PostgresRepository                SmtpMailer
```

The business policy no longer directly depends on the details.

## 8.4 DIP Is Not Dependency Injection

These terms are often confused.

### Dependency Inversion Principle

Architecture principle for dependencies.

### Dependency Injection

Technique of providing a dependency from outside.

Example of injection:

```python
service = OrderService(
    repository=PostgresOrderRepository(connection),
    mailer=SmtpMailer(settings.smtp),
)
```

Injection helps apply DIP, but one can inject a bad dependency:

```python
class Service:
    def __init__(self, postgres_repository: PostgresRepository):
        ...
```

The construction is injected, but the service still explicitly depends on the PostgreSQL detail.

## 8.5 DIP Is Not IoC

**Inversion of Control (IoC)** is a broader concept: control flow is delegated to a framework or external mechanism.

Examples:

- callbacks;
- web frameworks;
- event loop;
- dependency container.

A Pyramid or Django application already uses a form of IoC:

```text
le framework appelle notre code
```

This does not automatically mean that DIP is properly applied within the application.

## 8.6 Composition Root

Concrete objects must be created somewhere.

This point is often called the **composition root**, where the application assembles implementations:

```python
def build_application(settings):
    connection = connect_postgres(settings.database_url)

    repository = PostgresOrderRepository(connection)
    mailer = SmtpMailer(settings.smtp)

    return OrderService(
        repository=repository,
        mailer=mailer,
    )
```

This point is allowed to know the details.

The goal is to concentrate this knowledge at the system's boundary.

## 8.7 Policy vs Detail

Examples of policies:

- calculate a discount;
- check eligibility;
- validate an order;
- decide if a user can vote;
- apply a tax rule.

Examples of details:

- PostgreSQL;
- Redis;
- SMTP;
- filesystem;
- Stripe API;
- web framework;
- JSON serializer.

A robust architecture generally seeks:

```text
les détails dépendent des politiques
plutôt que
les politiques dépendent des détails
```

## 8.8 DIP and Hexagonal Architecture

In a Ports and Adapters architecture:

```text
             HTTP adapter
                 |
                 v
        +------------------+
        | application core |
        +------------------+
          ^              ^
          |              |
    repository port   mail port
          ^              ^
          |              |
      PostgreSQL        SMTP
       adapter         adapter
```

The core defines or consumes **ports**.

Technical adapters are placed externally.

This makes possible:

- in-memory tests;
- replacing an API;
- technical migration;
- execution without real infrastructure.

## 8.9 When Not to Abstract

Write:

```python
class ListFactory(Protocol):
    def create_list(self): ...
```

to avoid a simple:

```python
[]
```

is unnecessary.

DIP becomes useful when the dependency:

- represents an external boundary;
- is unstable;
- complicates testing;
- must not contaminate the domain;
- has multiple relevant implementations.

## 8.10 DIP Review Questions

- Does the core business directly import a technical framework?
- Do business rules build their own dependencies?
- Is a database necessary to test a pure business rule?
- Are interfaces defined from the business need perspective?
- Can technical details be replaced at the system boundary?
- Is the assembly point of implementations identifiable?

---

# 9. How the Five Principles Reinforce Each Other

The five principles are not independent.

## 9.1 SRP + ISP

If a class has multiple responsibilities, its interface often becomes too broad.

```text
classe trop large
    → interface trop large
    → clients couplés à des opérations inutiles
```

Separating responsibilities often leads to more focused interfaces.

## 9.2 OCP + DIP

To extend behavior without modifying the core, the core often needs to depend on a contract.

```text
OCP
    besoin d'un point d'extension
        ↓
DIP
    dépendre d'un contrat plutôt que du détail
```

## 9.3 ISP + LSP

An overly broad interface often pushes some implementations to:

```python
raise NotImplementedError
```

which frequently breaks LSP.

By separating capabilities with ISP, substitutability becomes more realistic.

## 9.4 SRP + OCP

A class managing ten variations simultaneously accumulates multiple reasons to change.

Extracting strategies:

- improves OCP;
- can also improve SRP.

## 9.5 LSP as a Safeguard for Abstraction

OCP and DIP sometimes encourage introducing abstractions.

LSP then requires:

```text
les implémentations respectent-elles vraiment le même contrat ?
```

A common interface only has value if its implementations are truly substitutable.

## 9.6 Summary View

| Principle | Primary Question | Targeted Risk |
|---|---|---|
| SRP | Why does this component change? | mixed responsibilities |
| OCP | How to add a variation? | repeated core modification |
| LSP | Does the subtype respect the contract? | misleading polymorphism |
| ISP | What does this client actually need? | overly broad interface |
| DIP | In which direction does the code depend? | business coupled to details |

---

# 10. SOLID and Design Patterns

Design patterns are not an automatic translation of SOLID's letters.

They can, however, provide concrete mechanisms.

## 10.1 Strategy

The **Strategy** pattern often supports OCP.

```text
algorithme stable
    + stratégie interchangeable
```

Examples:

- shipping calculation;
- pricing;
- compression;
- algorithm selection.

## 10.2 Adapter

**Adapter** helps protect the core business from an external API.

```text
contrat interne
      ^
      |
   Adapter
      |
      v
API externe
```

This supports DIP and sometimes ISP.

## 10.3 Decorator

**Decorator** allows adding peripheral responsibilities without modifying the main component.

Example:

```python
class LoggingRepository:
    def __init__(self, inner, logger):
        self.inner = inner
        self.logger = logger

    def save(self, entity):
        self.logger.info("saving %s", entity.id)
        return self.inner.save(entity)
```

Decorators can be used for:

- caching;
- logging;
- metrics;
- retries;
- transactions.

## 10.4 Factory

A factory can move detail creation out of the core.

But be careful:

```text
Factory partout
≠ DIP automatiquement
```

If the business directly calls:

```python
DatabaseFactory.create_postgres()
```

it still knows the technical detail.

## 10.5 Observer / Events

Events allow adding reactions without modifying the emitter:

```text
OrderCreated
   ├── SendEmail
   ├── UpdateAnalytics
   └── ReserveStock
```

This can support OCP.

But a generalized event bus can also make the flow harder to follow.

## 10.6 Null Object

A **Null Object** can preserve LSP better than scattered `None` values.

```python
class NullMetrics:
    def increment(self, name):
        pass
```

The client uses the same contract without special checks.

## 10.7 Design Patterns and Over-Engineering

Never apply:

```text
1 principe SOLID = 1 pattern obligatoire
```

Patterns are tools.

A function and a dictionary can sometimes be more readable than a full hierarchy.

See [[Design patterns]].

# 11. SOLID in Python

Python has features that change how SOLID is applied:

- duck typing;
- first-class functions;
- modules;
- decorators;
- structural protocols;
- optional abstract classes;
- simple manual dependency injection.

## 11.1 Don't Unnecessarily Imitate Java

In Python, this is often excessive:

```python
class CalculatorInterface(ABC):
    @abstractmethod
    def calculate(self):
        ...


class CalculatorImpl(CalculatorInterface):
    def calculate(self):
        ...
```

if no other implementation or boundary exists.

A simple function may suffice:

```python
def calculate(invoice):
    ...
```

## 11.2 Protocol for a Structural Contract

`typing.Protocol` allows describing what a client requires without imposing a nominal hierarchy.

```python
from typing import Protocol


class Clock(Protocol):
    def now(self) -> datetime:
        ...
```

Real implementation:

```python
class SystemClock:
    def now(self) -> datetime:
        return datetime.now(timezone.utc)
```

Test:

```python
class FrozenClock:
    def __init__(self, instant):
        self.instant = instant

    def now(self):
        return self.instant
```

The client:

```python
class TokenService:
    def __init__(self, clock: Clock):
        self.clock = clock
```

combines:
- ISP: small contract;
- DIP: abstract dependency;
- LSP: substitutable implementations.

## 11.3 ABC When a Nominal Relationship Is Useful

`abc.ABC` can be relevant when you want to:
- prevent incomplete instantiation;
- provide common behavior;
- explicitly represent a family of types.

```python
from abc import ABC, abstractmethod


class Serializer(ABC):
    @abstractmethod
    def dumps(self, value) -> bytes:
        ...
```

But an ABC is not required to apply SOLID.

## 11.4 Functions as Strategies Too

Instead of:

```python
class DiscountStrategy(Protocol):
    def apply(self, total): ...
```

you can write:

```python
from collections.abc import Callable

Discount = Callable[[float], float]


def no_discount(total: float) -> float:
    return total


def ten_percent(total: float) -> float:
    return total * 0.9
```

Then:

```python
def checkout(total: float, discount: Discount) -> float:
    return discount(total)
```

This solution respects OCP and DIP with less indirection.

## 11.5 Modules as Boundaries

Python also allows:

```text
application/
    domain/
    services/
    adapters/
```

without requiring a class for each concept.

A module can have a clear responsibility and serve as an architectural boundary.

## 11.6 Dataclasses and Value Objects

A simple value object doesn't need an interface:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class EmailAddress:
    value: str
```

SOLID doesn't require abstracting stable structures.

## 11.7 Manual Dependency Injection

Python doesn't require a DI container.

```python
repository = PostgresRepository(db)
mailer = SmtpMailer(config)
service = RegistrationService(repository, mailer)
```

is often sufficient.

A container becomes useful when:
- the object graph becomes large;
- scopes are complex;
- the framework already provides this mechanism;
- configuration becomes difficult to maintain manually.

## 11.8 Complete Python Example

Port:

```python
class PaymentGateway(Protocol):
    def charge(self, customer_id: str, cents: int) -> str:
        ...
```

Use case:

```python
class CheckoutService:
    def __init__(self, gateway: PaymentGateway):
        self.gateway = gateway

    def checkout(self, cart, customer_id):
        cents = cart.total_cents()
        transaction_id = self.gateway.charge(customer_id, cents)
        return Receipt(transaction_id, cents)
```

Adapter:

```python
class StripeGateway:
    def __init__(self, client):
        self.client = client

    def charge(self, customer_id, cents):
        response = self.client.payments.create(
            customer=customer_id,
            amount=cents,
        )
        return response.id
```

Test:

```python
class FakeGateway:
    def __init__(self):
        self.calls = []

    def charge(self, customer_id, cents):
        self.calls.append((customer_id, cents))
        return "tx-test"
```

The domain doesn't know about Stripe.

---

# 12. SOLID in C++

C++ offers different tools:

- abstract classes;
- virtual functions;
- templates;
- concepts;
- composition;
- RAII;
- value types;
- PImpl.

See [[C++]].

## 12.1 Minimal Virtual Interface

```cpp
class PaymentGateway {
public:
    virtual ~PaymentGateway() = default;
    virtual std::string charge(
        const std::string& customer,
        std::int64_t cents
    ) = 0;
};
```

The service depends on this abstraction:

```cpp
class CheckoutService {
public:
    explicit CheckoutService(PaymentGateway& gateway)
        : gateway_{gateway} {}

private:
    PaymentGateway& gateway_;
};
```

## 12.2 LSP and Virtual Destructors

If a type is intended to be used polymorphically via a base class, the destructor must be designed correctly.

An interface:

```cpp
class Writer {
public:
    virtual ~Writer() = default;
    virtual void write(std::string_view data) = 0;
};
```

avoids undefined behavior during polymorphic destruction.

## 12.3 Static Polymorphism

SOLID doesn't always require virtual functions.

Templates can be used:

```cpp
template <typename Gateway>
class CheckoutService {
public:
    explicit CheckoutService(Gateway gateway)
        : gateway_{std::move(gateway)} {}

private:
    Gateway gateway_;
};
```

With modern concepts, you can express behavioral constraints at compile time.

## 12.4 Composition Over Inheritance

Prefer often:

```cpp
class ReportService {
    Formatter& formatter_;
    Storage& storage_;
};
```

over a deep hierarchy:

```text
BaseReport
  └── PersistedReport
       └── PdfPersistedReport
            └── CachedPdfPersistedReport
```

Composition makes variation axes independent.

## 12.5 PImpl and OCP / Binary Stability

The PImpl pattern:

```cpp
class Widget {
public:
    Widget();
    ~Widget();

private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

can:
- reduce compilation dependencies;
- hide details;
- improve ABI stability.

It's not a direct application of SOLID, but it addresses the same concern of managing coupling.

---

# 13. SOLID at the Architectural Scale

The principles can guide package and service boundaries.

## 13.1 Classic Layered Dependencies

Traditional architecture:

```text
UI
 ↓
Application
 ↓
Database
```

The problem arises when business logic imports directly:

```text
SQLAlchemy
psycopg
Redis
HTTP client
```

and can no longer be executed independently.

## 13.2 Domain-Centric Architecture

With DIP:

```text
       Web / CLI
           |
           v
+-----------------------+
| Application / Domain  |
+-----------------------+
     ^             ^
     |             |
 repository      notifications
     |             |
 PostgreSQL       SMTP
```

The dependency arrows from code to the core can differ from the execution flow.

## 13.3 Boundaries Should Follow Change Reasons

Example:

```text
billing/
identity/
notifications/
reporting/
```

It can be more consistent than:

```text
models/
controllers/
utils/
managers/
```

if the first packages represent real business responsibilities.

SRP can therefore influence the organization of a repository.

## 13.4 Microservices and SOLID

Splitting an application into microservices does not automatically apply SRP.

A microservice can become a "distributed monolith" if it:

- synchronously depends on ten other services;
- directly shares their databases;
- requires their simultaneous deployment;
- mixes multiple business responsibilities.

SOLID remains relevant, but the cost of network boundaries is significantly higher than that of class boundaries.

## 13.5 Modular monolith

Before distributing, a modular monolith can offer:

- clear boundaries;
- controlled dependencies;
- simple deployment;
- local transactions;
- easier refactoring.

SOLID and modular architecture are compatible.

## 13.6 Stable Dependencies

A useful intuition:

```text
les éléments fréquemment modifiés
ne devraient pas forcer les éléments stables à changer
```

Example:

```text
métier stable
    ne dépend pas
SDK fournisseur instable
```

An adapter isolates the SDK.

---

# 14. SOLID and Testing

SOLID and testability are strongly related, but it's important to avoid designing solely for mocks.

## 14.1 Why DIP Helps with Testing

Without DIP:

```python
service = OrderService()
```

can immediately open:

- PostgreSQL;
- Redis;
- SMTP.

With explicit dependencies:

```python
service = OrderService(
    repository=InMemoryOrderRepository(),
    mailer=SpyMailer(),
)
```

the test remains local.

## 14.2 Fake, Stub, Spy, and Mock

### Fake

A simplified but functional implementation:

```python
class InMemoryRepository:
    ...
```

### Stub

Returns predetermined values.

### Spy

Records calls for verification.

### Mock

An object configured with precise expectations.

It is often preferable to use a simple **domain fake** rather than a large mock of a technical API.

## 14.3 Contract Tests for LSP

If multiple repositories implement the same port:

```python
@pytest.mark.parametrize(
    "factory",
    [
        memory_repository,
        sqlite_repository,
        postgres_repository,
    ],
)
def test_repository_contract(factory):
    repository = factory()
    ...
```

The same scenario verifies substitutability.

## 14.4 Excessive Mocking = Coupling to Details

A test like:

```python
mock.assert_called_once_with(...)
mock2.assert_called_before(...)
mock3.assert_not_called()
```

It can become fragile if each internal refactoring breaks the test without changing the observable behavior.

Prefer, when possible:

```text
assertion sur le résultat
assertion sur l'état
assertion sur un événement métier
```

Rather than focusing on implementation details.

## 14.5 SRP and test readability

A too-wide class often requires:

```text
50 fixtures
30 mocks
20 scénarios sans rapport
```

The test may sometimes reveal better than the code that multiple responsibilities are mixed.

---

# 15. Useful metrics and signals

There is no metric capable of asserting:

```text
"ce code respecte SOLID à 87 %"
```

But some measurements can help identify areas to inspect.

## 15.1 Churn

**Code churn** measures frequently modified areas.

If a file changes for:

- business rules;
- the database;
- logging;
- export format;

it may violate SRP.

## 15.2 Inbound and outbound coupling

### Fan-in

Number of components depending on a component.

### Fan-out

Number of components a component depends on.

A high fan-out in the domain may signal excessive coupling to details.

## 15.3 Cyclomatic complexity

High complexity is not automatically an OCP violation.

But a growing decision tree with each variant may indicate that a more extensible strategy or dispatch would be more appropriate.

## 15.4 Number of constructor dependencies

A constructor:

```python
Service(a, b, c, d, e, f, g, h, i)
```

may signal:

- multiple responsibilities;
- overly broad orchestration;
- poorly chosen boundary.

This is not an automatic proof.

## 15.5 Size metrics

Number of lines or methods:

```text
indice
≠ preuve
```

A 300-line class can be cohesive.

A 30-line class can mix three responsibilities.

## 15.6 Organizational signals

Team data can sometimes be more useful:

- recurring Git conflicts;
- frequent regressions;
- very long test times;
- many tickets related to the same component;
- synchronized multi-repository changes;
- fear of modifying a code area.

SOLID is precisely aimed at reducing this type of structural friction.

---

# 16. Refactoring Existing Code with SOLID

## 16.1 Do not start with interfaces

A bad strategy:

```text
1. ajouter des interfaces partout
2. espérer que l'architecture s'améliore
```

A better strategy:

```text
1. sécuriser le comportement avec des tests
2. identifier une douleur concrète
3. localiser la responsabilité ou la variation
4. extraire progressivement
5. vérifier le comportement
```

## 16.2 Step 1 — Characterize behavior

Before modifying legacy code:

- write characterization tests;
- capture important inputs/outputs;
- document side effects.

## 16.3 Step 2 — Identify reasons for change

Mentally or in code, annotate:

```text
métier
persistance
transport
présentation
journalisation
configuration
```

Mixes become visible.

## 16.4 Step 3 — Extract an external dependency

Before:

```python
requests.post("https://api.example.com", ...)
```

in the middle of a business rule.

After:

```python
class FraudChecker(Protocol):
    def approve(self, payment) -> bool:
        ...
```

then an HTTP adapter.

## 16.5 Step 4 — Remove variation branches

If branches correspond to stable families:

```text
credit_card
bank_transfer
voucher
```

extract a strategy.

## 16.6 Step 5 — Verify LSP

After extraction:

- run the same contract tests;
- check exceptions;
- check invariants;
- check side effects.

## 16.7 Step 6 — Reduce interfaces

Once clients are identified:

- remove unnecessary methods;
- create smaller ports if needed;
- avoid passing a full "god service" object.

## 16.8 Step 7 — Move composition

Create details in:

- `main.py`;
- an application factory;
- framework configuration;
- a root composition.

The domain should not assemble PostgreSQL, SMTP, Redis, etc. itself.

## 16.9 Refactoring in small steps

Avoid:

```text
réécriture totale "pour appliquer SOLID"
```

Prefer:

```text
petit changement
→ tests
→ commit
→ petit changement
→ tests
```

This reduces risks and allows rollback.

---

# 17. Anti-patterns and misinterpretations

## 17.1 "One class = one method"

False.

SRP refers to responsibility and reason for change.

## 17.2 "Every class needs an interface"

False.

Creating:

```text
UserServiceInterface
UserServiceImpl
```

without a second implementation, an architectural boundary or a testing need may add no value.

## 17.3 "All `if` statements violate OCP"

False.

An `if` can express a clear, closed business rule.

The problem arises when the same conditional structure becomes the permanent center of independent extensions.

## 17.4 "Inheritance is necessary for LSP"

False.

LSP concerns behavioral subtyping and substitutability.

It applies to:

- classes;
- interfaces;
- Python Protocol;
- port implementations.

## 17.5 "Dependency Injection = DIP"

False.

You can inject a concrete dependency and remain coupled to the detail.

## 17.6 "A DI container is mandatory"

False.

Manual injection is often simpler.

## 17.7 "SOLID guarantees good architecture"

False.

A system can locally follow the five principles while still being bad because:

- the domain is misunderstood;
- business boundaries are incorrect;
- performance is unacceptable;
- security model is flawed;
- operational complexity is excessive.

## 17.8 "More abstraction = better code"

False.

A poor abstraction can sometimes be more costly than temporary duplication.

## 17.9 "SOLID replaces KISS and YAGNI"

On the contrary, balance is needed:

```text
SOLID
KISS
YAGNI
DRY
cohésion
couplage
coût réel du changement
```

## 17.10 "The principles only apply to object-oriented programming"

Historical formulations come from OO, but ideas of responsibility and dependencies can be applied more broadly.

Simply avoid forcing a class-based architecture where functions or modules are more natural.

---

# 18. Case study: processing a command

Let's build a progressive example.

## 18.1 Initial version

```python
class Checkout:
    def run(self, cart, customer):
        total = 0

        for item in cart.items:
            total += item.price * item.quantity

        if customer.kind == "premium":
            total *= 0.9

        stripe = StripeClient(API_KEY)
        result = stripe.charge(customer.card, int(total * 100))

        db = psycopg.connect(DB_URL)
        db.execute(
            "INSERT INTO orders (...) VALUES (...)"
        )

        smtp = smtplib.SMTP(SMTP_HOST)
        smtp.sendmail(...)

        return result.id
```

Problems:

- calculation;
- discount;
- payment;
- storage;
- notification;
- configuration;
- orchestration.

## 18.2 First SRP separation

```python
class PriceCalculator:
    def total(self, cart) -> Money:
        ...


class DiscountPolicy:
    def apply(self, customer, total) -> Money:
        ...
```

Then:

```python
class CheckoutService:
    def __init__(self, calculator, discount):
        self.calculator = calculator
        self.discount = discount
```

## 18.3 OCP for discounts

Port:

```python
class Discount(Protocol):
    def apply(self, customer, total: Money) -> Money:
        ...
```

Variants:

```python
class NoDiscount:
    def apply(self, customer, total):
        return total


class PremiumDiscount:
    def apply(self, customer, total):
        return total * Decimal("0.90")
```

## 18.4 DIP for payment

```python
class PaymentGateway(Protocol):
    def charge(self, customer, amount: Money) -> PaymentId:
        ...
```

Stripe adapter:

```python
class StripePaymentGateway:
    def __init__(self, stripe_client):
        self.client = stripe_client

    def charge(self, customer, amount):
        response = self.client.charge(
            customer.payment_token,
            amount.cents,
        )
        return PaymentId(response.id)
```

## 18.5 DIP for repository

```python
class OrderRepository(Protocol):
    def add(self, order: Order) -> None:
        ...
```

## 18.6 ISP for dependencies

The checkout only needs:

```python
add(order)
```

It must not depend on an interface:

```text
DatabaseAdmin
    create_schema
    drop_schema
    backup
    restore
    vacuum
    add_order
```

The port remains minimal.

## 18.7 LSP for adapters

Implementations:

```text
InMemoryOrderRepository
PostgresOrderRepository
```

must respect the same observable contract.

If the in-memory implementation accepts the same ID twice but PostgreSQL throws a uniqueness error, it must be decided what the **business contract** actually promises.

## 18.8 Final service version

```python
class CheckoutService:
    def __init__(
        self,
        calculator: PriceCalculator,
        discount: Discount,
        payment: PaymentGateway,
        orders: OrderRepository,
        notifier: OrderNotifier,
    ):
        self.calculator = calculator
        self.discount = discount
        self.payment = payment
        self.orders = orders
        self.notifier = notifier

    def checkout(self, cart, customer) -> Order:
        base_total = self.calculator.total(cart)
        total = self.discount.apply(customer, base_total)

        payment_id = self.payment.charge(customer, total)

        order = Order.from_cart(
            cart=cart,
            customer=customer,
            total=total,
            payment_id=payment_id,
        )

        self.orders.add(order)
        self.notifier.confirm(order)

        return order
```

## 18.9 Composition root

```python
def build_checkout(settings):
    db = psycopg.connect(settings.database_url)
    stripe = StripeClient(settings.stripe_api_key)

    return CheckoutService(
        calculator=PriceCalculator(),
        discount=PremiumAwareDiscount(),
        payment=StripePaymentGateway(stripe),
        orders=PostgresOrderRepository(db),
        notifier=SmtpOrderNotifier(settings.smtp),
    )
```

## 18.10 Infrastructure-free testing

```python
def test_checkout_creates_order():
    payment = FakePaymentGateway("pay-123")
    orders = InMemoryOrderRepository()
    notifier = SpyNotifier()

    service = CheckoutService(
        calculator=PriceCalculator(),
        discount=NoDiscount(),
        payment=payment,
        orders=orders,
        notifier=notifier,
    )

    order = service.checkout(cart(), customer())

    assert order.payment_id == PaymentId("pay-123")
    assert orders.get(order.id) == order
    assert notifier.sent == [order.id]
```

This test requires neither:

- PostgreSQL;
- Stripe;
- SMTP;
- network.

## 18.11 Have we necessarily improved the system?

Not automatically.

The final version contains more types and more files.

It becomes better if the context justifies:

- multiple payment methods;
- multiple discount policies;
- isolated tests;
- technical migrations;
- different team responsibilities.

For a fifty-line script executed once, the initial version may be sufficient.

> [!important]
> The quality of an architecture depends on its fit to the problem, not on the number of principles or patterns visible in the code.

---

# 19. Practical exercises

## Exercise 1 — Identify responsibilities

Consider:

```python
class ReportManager:
    def load_data(self): ...
    def calculate_statistics(self): ...
    def render_html(self): ...
    def save_pdf(self): ...
    def send_email(self): ...
```

### Questions

1. What are the change reasons?
2. What SRP breakdown would you propose?
3. Which part can remain orchestrator?
4. Which abstractions would be premature?

### Proposal

```text
ReportDataSource
StatisticsCalculator
ReportRenderer
ReportStorage
ReportMailer
ReportUseCase
```

But each boundary must be justified by a real need.

## Exercise 2 — Replace an extensible `if`

Starting point:

```python
def notify(channel, message):
    if channel == "email":
        ...
    elif channel == "sms":
        ...
    elif channel == "push":
        ...
```

### Objective

Create:

```python
class NotificationChannel(Protocol):
    def send(self, message) -> None:
        ...
```

then three implementations.

### Question

If the three channels are the only possible ones and never change, is the refactoring really necessary?

## Exercise 3 — Diagnose an LSP violation

```python
class ReadWriteFile:
    def read(self): ...
    def write(self, data): ...


class ReadOnlyFile(ReadWriteFile):
    def write(self, data):
        raise PermissionError
```

### Task

Propose a model with:

```text
Readable
Writable
```

and explain the link with ISP.

## Exercise 4 — DIP and external API

A service directly calls:

```python
requests.post(
    "https://payments.example.com/charge",
    json=payload,
)
```

### Objective

Create:

- a `PaymentGateway` port;
- an HTTP adapter;
- a test fake;
- a composition root.

## Exercise 5 — Contract testing

Write the same repository contract for:

```text
InMemoryUserRepository
SqliteUserRepository
```

Verify:

- addition;
- reading;
- absence;
- uniqueness;
- deletion.

## Exercise 6 — Refactoring a God Object

Search in a project for a class or module that:

- has more than five dependencies;
- handles multiple layers;
- changes frequently.

Produce:

1. list of responsibilities;
2. dependency graph;
3. proposed breakdown;
4. first small refactoring;
5. before/after tests.

## Exercise 7 — Compare class and function

Implement a discount strategy:

### Object-oriented version

```python
class Discount(Protocol):
    def apply(self, total): ...
```

### Functional version

```python
Discount = Callable[[Decimal], Decimal]
```

Compare:

- readability;
- extensibility;
- testability;
- state requirement;
- indirection cost.

## Exercise 8 — Review SOLID architecture

Draw with Mermaid:

```mermaid
flowchart LR
    UI --> Application
    Application --> Postgres
    Application --> Stripe
    Application --> SMTP
```

Then propose a graph where business dependencies flow through ports:

```mermaid
flowchart LR
    UI --> Application
    Postgres --> RepositoryPort
    Stripe --> PaymentPort
    SMTP --> MailPort
    Application --> RepositoryPort
    Application --> PaymentPort
    Application --> MailPort
```

Explain:

- which arrows represent execution flow;
- which arrows represent code dependencies;
- where the composition root is located.

---

# 20. Code review checklist

## SRP

- [ ] Does the component have an identifiable responsibility?
- [ ] Are its change reasons consistent?
- [ ] Does it mix business, storage, transport, and presentation?
- [ ] Does its name clearly describe its role?
- [ ] Do its dependencies belong to the same responsibility level?

## OCP

- [ ] Is there a recurring variation?
- [ ] Does each new variant modify the same core code?
- [ ] Would a simple extension point improve the situation?
- [ ] Does the proposed abstraction match a real need?
- [ ] Does the solution avoid speculative extension?

## LSP

- [ ] Does each implementation adhere to the same contract?
- [ ] Must a client be aware of a specific subtype?
- [ ] Are inherited methods prohibited?
- [ ] Are preconditions compatible?
- [ ] Are postconditions still guaranteed?
- [ ] Do exceptions respect the contract?
- [ ] Do contract tests exist?

## ISP

- [ ] Does the client use all operations of the port?
- [ ] Do some implementations have empty methods?
- [ ] Do interfaces represent coherent roles?
- [ ] Are the provided capabilities minimal?
- [ ] Has the decomposition become excessively fragmented?

## DIP

- [ ] Does the business logic directly depend on an external SDK or framework?
- [ ] Are dependencies explicit?
- [ ] Are details assembled at the system's boundary?
- [ ] Is the contract defined according to the client's needs?
- [ ] Can the core be tested without real infrastructure?
- [ ] Are dependency injection and inversion of dependency not being confused?

## Global

- [ ] Is the design simpler after refactoring?
- [ ] Is the number of abstractions justified?
- [ ] Do names express the domain?
- [ ] Do tests primarily verify observable behavior?
- [ ] Are probable changes localized?
- [ ] Does the code remain understandable by someone who doesn't know all the patterns?

---

# 21. Glossary

## Abstraction

A contract or representation that hides certain implementation details to focus a client on what it needs.

## Adapter

A component that translates between an internal contract and an external interface.

## Cohesion

The degree to which elements within a component contribute to a single responsibility.

## Composition

Constructing behavior by assembling multiple objects or functions rather than relying on an inheritance hierarchy.

## Composition root

The location where concrete implementations are created and assembled to form the application.

## Contract

The set of observable properties promised by a type: valid inputs, outputs, invariants, effects, and errors.

## Coupling

The degree of dependency between two components.

## Dependency Injection

A technique for providing a dependency from outside rather than constructing it within the consuming component.

## Dependency Inversion

A principle stating that high-level policies should not depend directly on low-level details; code dependencies should be oriented toward appropriate abstractions.

## Duck typing

An approach where an object is accepted based on the operations it actually provides rather than its nominal class.

## Interface

A contract exposing the operations a client can depend on. Depending on the language, it may be nominal, structural, or simply conventional.

## Invariant

A property that must remain true throughout an object's or operation's lifecycle.

## IoC

**Inversion of Control**: a family of techniques where execution control is delegated to a framework, event loop, or external mechanism.

## Policy

A high-level rule describing what the system wants to do, as opposed to a technical detail explaining how a concrete mechanism achieves it.

## Port

A contract exposed or required by the core of an application in a Ports and Adapters architecture.

## Postcondition

A property guaranteed after the successful execution of an operation.

## Precondition

A condition the caller must satisfy before using an operation.

## Subtyping

A relationship in which a type can be used in place of another according to a defined contract.

## Contract test

A suite of tests executed against multiple implementations of the same contract to verify their common behavior.

---

# 22. Sources and references

## Historical and theoretical sources

- Robert C. Martin, **Design Principles and Design Patterns**, foundational text compiling several object-oriented design principles:
  - https://web.archive.org/web/20191116231621/http://fi.ort.edu.uy/innovaportal/file/2032/1/design_principles.pdf
- Barbara Liskov and Jeannette Wing, **A Behavioral Notion of Subtyping**, ACM Transactions on Programming Languages and Systems, 1994:
  - https://www.cs.cmu.edu/~svc/papers/view-publications-lw94.html
  - DOI: https://doi.org/10.1145/197320.197383

## Architecture and Dependencies

- Microsoft Learn, **Architectural principles**:
  - https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles
- Microsoft Learn, **Common web application architectures**:
  - https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- Microsoft Learn, **Design the microservice application layer and Web API**:
  - https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-application-layer-web-api-design

## Python

- Python Enhancement Proposal 544, **Protocols: Structural subtyping**:
  - https://peps.python.org/pep-0544/
- Documentation for `typing.Protocol`:
  - https://docs.python.org/3/library/typing.html#typing.Protocol
- Documentation for `abc`:
  - https://docs.python.org/3/library/abc.html

## C++

- C++ Core Guidelines:
  - https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

## Related courses in these notes

- [[Architecture des logiciels]]
- [[Design patterns]]
- [[C++]]
- [[Python]]
- [[Pyramid]]
- [[SOLID]] — Solid / Social Linked Data project, separate topic.

---

# Conclusion

SOLID can be summarized by five questions:

```text
S — qu'est-ce qui doit changer ensemble ?
O — quelle variation faut-il pouvoir ajouter sans réécrire le cœur ?
L — les implémentations respectent-elles réellement le même contrat ?
I — de quelles capacités ce client a-t-il vraiment besoin ?
D — le métier dépend-il des détails, ou les détails dépendent-ils du métier ?
```

The value of these principles becomes most apparent as software evolves.

They become counterproductive when applied as mechanical rules leading to an explosion of interfaces, factories, and layers without concrete need.

The healthiest approach remains:

```text
code simple
    ↓
observer les changements
    ↓
identifier les responsabilités et variations réelles
    ↓
refactorer sous protection des tests
    ↓
introduire seulement les abstractions qui réduisent le coût futur
```

The goal of SOLID is therefore not to make code "more abstract."

The goal is to make **dependencies, responsibilities, and contracts clear enough so that the next change remains local and understandable**.
