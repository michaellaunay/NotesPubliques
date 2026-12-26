---
schema_version: 1
uid: 01M02EX5AX7NKZC3F3PS5ECWAD
titre: Design patterns
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- conception-orientee-objet
- design-patterns
resume: 'Comprehensive course on design patterns: GoF patterns, modern Python idioms, architectural and enterprise patterns, events, resilience, concurrency, anti-patterns, and pragmatic selection method.'
niveau: intermediaire
prerequis:
- '[[Principes SOLID en COO]]'
- '[[Architecture des logiciels]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-13
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AX6ANGSR1AX26WTBA7
empreinte_source: b2b8391e167a39fdcc0e4768e5ce555a
---
# Design patterns

> [!abstract] Objective
> Recognize, choose, and implement design patterns: GoF patterns revisited with modern Python idioms, architectural and enterprise patterns, events, resilience, concurrency, anti-patterns, and a pragmatic method for deciding when a pattern is worth its cost.

See also: [[Principes SOLID en COO]], [[Architecture des logiciels]], [[Python]], [[C++]], [[UML pour Visual code]].

# Table of contents

1. [[#1. Understanding design patterns]]
2. [[#2. How to choose a pattern without over-engineering]]
3. [[#3. GoF Creational Patterns]]
4. [[#4. GoF Structural Patterns]]
5. [[#5. Behavioral GoF Patterns]]
6. [[#6. Behavioral Patterns in Modern Python]]
7. [[#7. Dependency Injection and Composition]]
8. [[#8. Domain and Application Patterns]]
9. [[#9. Persistence Patterns]]
10. [[#10. Eventual and Messaging Patterns]]
11. [[#11. Resilience Patterns]]
12. [[#12. Concurrency and Asynchronous Patterns]]
13. [[#13. Interface and Presentation Patterns]]
14. [[#14. Patterns for Distributed Systems]]
15. [[#15. Security Patterns]]
16. [[#16. Testing and Testability of Patterns]]
17. [[#17. Refactoring Toward a Pattern]]
18. [[#18. Anti-patterns]]
19. [[#19. Case Studies]]
20. [[#20. Decision Guide]]
21. [[#21. Practical exercises]]
22. [[#22. Final Project]]
23. [[#23. Checklist]]
24. [[#24. Glossary]]
25. [[#25. Resources]]

# 1. Understanding design patterns

## 1.1 Definition

A **design pattern** — or design pattern — is a general, reusable solution to a recurring design problem in a given context.

A pattern is therefore not:

- a library;
- a code snippet to blindly copy;
- a mandatory rule;
- a complete architecture;
- proof that a design is good.

Rather, a pattern describes:

1. a **context**;
2. a recurring **problem**;
3. the **forces** and constraints opposing each other;
4. a **solution structure**;
5. the **consequences** and trade-offs of this solution.

The key word is **trade-off**. A pattern solves certain problems by generally adding new abstractions, indirection, or additional objects.

```mermaid
graph LR
    A[Contexte] --> B[Problème récurrent]
    B --> C[Forces / contraintes]
    C --> D[Pattern]
    D --> E[Bénéfices]
    D --> F[Coûts]
```

## 1.2 Origin of terminology

The concept of pattern comes from the work of architect Christopher Alexander on recurring forms in building architecture.

In software engineering, the most famous work is:

> *Design Patterns: Elements of Reusable Object-Oriented Software* — Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, 1994.

These four authors are often called the **Gang of Four**, or **GoF**.

They cataloged **23 object-oriented patterns**, grouped into three families:

- creational;
- structural;
- behavioral.

These patterns remain useful, but they should be placed in their historical context: C++ and Smalltalk in the early 1990s. Modern languages sometimes directly provide mechanisms that make certain implementations much simpler.

## 1.3 Pattern, idiom, principle, and architecture

These terms are not synonymous.

| Concept | Scope | Example |
|---|---|---|
| Idiom | Very local, language-specific | Python context manager |
| Principle | Design rule | Dependency Inversion |
| Design pattern | Component collaboration | Strategy |
| Architectural pattern | Application organization | Hexagonal Architecture |
| Architecture | Coherent set of decisions | event-driven modular monolith |

A pattern can apply a principle. For example, **Strategy** can help adhere to Open/Closed and Dependency Inversion, but simply using Strategy does not guarantee adherence to SOLID.

See also [[Principes SOLID en COO]] and [[Architecture des logiciels]].

## 1.4 The three GoF families

```mermaid
graph TD
    DP[Design Patterns GoF]
    DP --> C[Création]
    DP --> S[Structure]
    DP --> B[Comportement]
    C --> C1[Factory Method]
    C --> C2[Abstract Factory]
    C --> C3[Builder]
    C --> C4[Prototype]
    C --> C5[Singleton]
    S --> S1[Adapter]
    S --> S2[Bridge]
    S --> S3[Composite]
    S --> S4[Decorator]
    S --> S5[Facade]
    S --> S6[Flyweight]
    S --> S7[Proxy]
    B --> B1[Chain of Responsibility]
    B --> B2[Command]
    B --> B3[Interpreter]
    B --> B4[Iterator]
    B --> B5[Mediator]
    B --> B6[Memento]
    B --> B7[Observer]
    B --> B8[State]
    B --> B9[Strategy]
    B --> B10[Template Method]
    B --> B11[Visitor]
```

## 1.5 Why learn patterns?

The first benefit is **common vocabulary**.

Say:

> "Here we have an Adapter between our domain and the provider SDK."

is more precise than:

> "We have this class that converts one thing into another."

Patterns also allow for:

- recognizing existing structures;
- comparing multiple solutions;
- communicating intentions;
- improving a design through refactoring;
- understanding frameworks and libraries;
- recognizing the costs of certain abstractions.

## 1.6 The danger: Patternitis

**Patternitis** refers to introducing patterns everywhere, even in the absence of a real problem.

Excessive example:

```text
UserServiceFactory
  -> UserServiceBuilder
    -> UserRepositoryAdapter
      -> UserRepositoryProxy
        -> UserRepositoryFacade
```

whereas a simple function and class would have sufficed.

A good rule is:

> Start simple. Introduce a pattern when the pressure of change justifies its cost.

# 2. How to choose a pattern without over-engineering

## 2.1 Start with the expected change

We don't choose a pattern because it's elegant. We choose it to isolate a **variation**.

Useful questions:

- What actually varies?
- What should remain stable?
- What is likely to change frequently?
- Who should know about this change?
- Can the problem be solved with a simple function?

Example: If the method of calculating shipping fees changes depending on the carrier, **Strategy** can isolate this axis of variation.

## 2.2 Composition before inheritance

A central idea of GoF patterns is:

> Favor object composition over class inheritance.

Inheritance creates a strong coupling between parent and child.

Composition generally allows for:

- replacing behavior at runtime;
- testing each component separately;
- combining multiple behaviors;
- avoiding deep hierarchies.

## 2.3 Program to a contract

In modern Python, a contract can be:

- an abstract class (`abc.ABC`);
- a `typing.Protocol`;
- a simple implicit contract when the context is sufficiently localized.

```python
from typing import Protocol

class Sender(Protocol):
    def send(self, message: str) -> None: ...

class EmailSender:
    def send(self, message: str) -> None:
        print(f"email: {message}")

def notify(sender: Sender, message: str) -> None:
    sender.send(message)
```

`EmailSender` doesn't need to explicitly inherit from `Sender`. This is **structural subtyping**.

This makes many GoF patterns lighter in Python.

## 2.4 Measure the cost of indirection

Every abstraction adds a cognitive cost.

A pattern is interesting when:

```text
bénéfice du découplage > coût de l'indirection
```

Signs that an abstraction might be premature:

- only one implementation without planned variation;
- no external boundary;
- no test made simpler;
- multiple classes that only delegate;
- generic names without business meaning: `Manager`, `Handler`, `Processor`;
- a pattern that cannot be explained by a concrete problem.

# 3. GoF Creational Patterns

Creational patterns control **how objects appear**.

## 3.1 Factory Method

## Intent

Delegate object creation so that the calling code depends on a contract rather than a concrete class.

## Modern example

```python
from typing import Protocol

class Storage(Protocol):
    def put(self, key: str, data: bytes) -> None: ...

class LocalStorage:
    def put(self, key: str, data: bytes) -> None:
        print(f"write {key} locally")

class S3Storage:
    def put(self, key: str, data: bytes) -> None:
        print(f"upload {key} to S3")


def create_storage(kind: str) -> Storage:
    match kind:
        case "local":
            return LocalStorage()
        case "s3":
            return S3Storage()
        case _:
            raise ValueError(f"Unknown storage: {kind}")
```

In Python, a **factory function** is often sufficient. There's no need to replicate the class hierarchy from the original GoF example.

## Use Factory Method when

- the choice of implementation depends on configuration;
- the concrete constructor shouldn't leak into the domain;
- multiple implementations share a contract;
- creation contains significant logic.

## Don't use it when

```python
thing = Thing()
```

is already all the logic needed.

## 3.2 Abstract Factory

## Intent

Create **coherent families of related objects** without exposing their concrete classes.

Example: A rendering engine must create a button and a dialog box belonging to the same theme.

```python
from typing import Protocol

class Button(Protocol):
    def render(self) -> str: ...

class Dialog(Protocol):
    def render(self) -> str: ...

class UIFactory(Protocol):
    def button(self) -> Button: ...
    def dialog(self) -> Dialog: ...
```

The pattern becomes interesting when multiple objects need to evolve **together**.

Otherwise, several independent factories are often simpler.

## 3.3 Builder

## Intent

Build a complex object incrementally, separating the construction process from the final representation.

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class Query:
    table: str
    filters: tuple[str, ...] = field(default_factory=tuple)
    limit: int | None = None

class QueryBuilder:
    def __init__(self, table: str) -> None:
        self._table = table
        self._filters: list[str] = []
        self._limit: int | None = None

    def where(self, expression: str) -> "QueryBuilder":
        self._filters.append(expression)
        return self

    def limit(self, value: int) -> "QueryBuilder":
        self._limit = value
        return self

    def build(self) -> Query:
        return Query(self._table, tuple(self._filters), self._limit)
```

Usage:

```python
query = (
    QueryBuilder("users")
    .where("active = true")
    .where("age >= 18")
    .limit(100)
    .build()
)
```

### Builder or Simple Constructor?

With named arguments and `dataclass`, many classic Java builders are unnecessary in Python:

```python
config = Config(host="localhost", port=5432, debug=True)
```

Builder remains useful when:

- Construction involves multiple steps;
- Certain combinations are invalid;
- A fluent API is desired;
- Construction differs from the final object.

## 3.4 Prototype

## Intent

Create an object from an existing one.

Python already provides suitable mechanisms:

```python
from copy import copy, deepcopy
```

With a `dataclass`, it's often preferable to use `dataclasses.replace()`:

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class ReportConfig:
    format: str
    include_details: bool
    language: str

base = ReportConfig("pdf", True, "fr")
english = replace(base, language="en")
```

The conceptual pattern remains useful for explaining intent, but an explicit `Prototype` class is generally unnecessary in Python.

## 3.5 Singleton

## Historical Intent

Ensure a class has only one instance and provide a global access point.

## Why Singleton is Often Problematic

It introduces a **hidden global state**:

- Invisible dependencies;
- Test order matters;
- Concurrency is difficult;
- Implicit initialization;
- Difficulty replacing the object.

In Python, a module is already loaded only once per interpreter:

```python
# settings.py
CACHE_SIZE = 1024
```

For application dependencies, explicit injection is generally preferable:

```python
class Application:
    def __init__(self, cache: Cache) -> None:
        self.cache = cache
```

## Acceptable Cases

- A truly stateless object;
- A purely technical registry;
- Constraint imposed by an external API;
- A resource explicitly managed at the process level.

Even in these cases, avoid turning the Singleton into a **global Service Locator**.

## 3.6 Comparison of Creational Patterns

| Pattern | Primary Question |
|---|---|
| Factory Method | Which implementation to create? |
| Abstract Factory | Which consistent family to create? |
| Builder | How to build incrementally? |
| Prototype | How to derive from an existing instance? |
| Singleton | How to ensure a single instance? |

# 4. GoF Structural Patterns

Structural patterns organize relationships between components.

## 4.1 Adapter

## Intent

Map an external interface to the contract expected by the application.

```python
from typing import Protocol

class PaymentGateway(Protocol):
    def charge(self, amount_cents: int) -> str: ...

class LegacyBankSDK:
    def make_payment(self, amount_euros: float) -> dict[str, str]:
        return {"transaction": "abc123"}

class BankAdapter:
    def __init__(self, sdk: LegacyBankSDK) -> None:
        self._sdk = sdk

    def charge(self, amount_cents: int) -> str:
        result = self._sdk.make_payment(amount_cents / 100)
        return result["transaction"]
```

The Adapter makes an excellent **anti-corruption boundary** between the domain and a vendor SDK.

## Adapter vs Facade

- Adapter **changes the contract**;
- Facade **simplifies the contract**.

## 4.2 Bridge

## Intent

Separate two axes of variation so they can evolve independently.

Example:

- Notification type: alert, summary;
- Channel: email, SMS, push.

Without Bridge, we risk:

```text
EmailAlert
SmsAlert
PushAlert
EmailDigest
SmsDigest
PushDigest
```

With composition:

```python
class Notification:
    def __init__(self, channel: Channel) -> None:
        self.channel = channel
```

Bridge is useful when two independent dimensions would cause a combinatorial explosion of subclasses.

## 4.3 Composite

## Intent

Treat an individual object and a composition of objects uniformly.

```python
from dataclasses import dataclass, field
from typing import Protocol

class Node(Protocol):
    def size(self) -> int: ...

@dataclass
class File:
    bytes_count: int

    def size(self) -> int:
        return self.bytes_count

@dataclass
class Directory:
    children: list[Node] = field(default_factory=list)

    def size(self) -> int:
        return sum(child.size() for child in self.children)
```

Composite naturally fits:

- Syntax trees;
- File systems;
- Graphical user interfaces;
- Hierarchical organizations.

## 4.4 Decorator

## Intent

Dynamically add behavior around an object without modifying its main interface.

```python
class LoggingStorage:
    def __init__(self, wrapped: Storage) -> None:
        self._wrapped = wrapped

    def put(self, key: str, data: bytes) -> None:
        print(f"put {key}")
        self._wrapped.put(key, data)
```

Decorators can be stacked:

```text
MetricsStorage
    -> LoggingStorage
        -> RetryStorage
            -> S3Storage
```

### Do Not Confuse

The **Decorator pattern** is an object structure.

The Python decorator `@decorator` is a syntax for transforming a function or class. It may implement the Decorator pattern, but the two concepts are not identical.

## 4.5 Facade

## Intent

Expose a simple interface in front of a complex subsystem.

```python
class CheckoutFacade:
    def __init__(self, inventory, payments, shipping) -> None:
        self.inventory = inventory
        self.payments = payments
        self.shipping = shipping

    def checkout(self, order) -> str:
        self.inventory.reserve(order)
        payment_id = self.payments.charge(order.total)
        self.shipping.schedule(order)
        return payment_id
```

A Facade can become an **Application Service** when the operation orchestrates multiple application capabilities.

## 4.6 Flyweight

## Intent

Share an immutable state among a very large number of objects.

Examples:

- Font glyphs;
- Game tiles;
- Common metadata;
- Interned value objects.

The key distinction:

```text
état intrinsèque  = partagé
état extrinsèque  = fourni par le contexte
```

Python already applies certain forms of interning to internal objects, but you shouldn't rely on implementation details for business logic.

## 4.7 Proxy

## Intent

To interpose an object that has the same contract as a target object in order to control access.

Common types:

- virtual proxy: lazy loading;
- protection proxy: access control;
- remote proxy: remote access;
- caching proxy;
- monitoring proxy.

```python
class CachingCatalog:
    def __init__(self, origin: Catalog) -> None:
        self.origin = origin
        self.cache: dict[str, Product] = {}

    def get(self, product_id: str) -> Product:
        if product_id not in self.cache:
            self.cache[product_id] = self.origin.get(product_id)
        return self.cache[product_id]
```

## Proxy vs Decorator

They can have a similar structure.

The difference is mainly **intent**:

- Decorator: enrich behavior;
- Proxy: control access to the target.

# 5. Behavioral GoF Patterns

## 5.1 Chain of Responsibility

## Intent

Pass a request through a chain of handlers until it's handled or the chain ends.

```python
from typing import Protocol

class Handler(Protocol):
    def handle(self, request: dict) -> dict: ...
```

Real-world examples:

- HTTP middleware;
- validation pipelines;
- log filters;
- authentication/authorization;
- document processing.

Be cautious with chains where the order becomes implicit and fragile.

## 5.2 Command

## Intent

Represent an action as a manipulable value.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CreateUser:
    email: str
    display_name: str
```

A handler executes the command:

```python
class CreateUserHandler:
    def __init__(self, users: UserRepository) -> None:
        self.users = users

    def __call__(self, command: CreateUser) -> None:
        self.users.add(User(command.email, command.display_name))
```

Command enables:

- queues;
- auditing;
- controlled retries;
- undo in certain domains;
- separation of intent and execution.

In Python, a function or callable often suffices as a command.

## 5.3 Interpreter

## Intent

Represent a simple grammar and its interpretation.

Examples:

- rule DSLs;
- filters;
- search expressions;
- configurable business rules.

For complex grammars, using a proper parser is generally preferable: Lark, ANTLR, PEG, etc.

GoF Interpreter is not a substitute for a robust parsing infrastructure.

## 5.4 Iterator

## Intent

Traverse a collection without exposing its internal representation.

In Python, the pattern is directly integrated into the language:

```python
class Countdown:
    def __init__(self, start: int) -> None:
        self.start = start

    def __iter__(self):
        current = self.start
        while current > 0:
            yield current
            current -= 1
```

A **generator** is often preferred over a full Iterator class.

```python
def countdown(start: int):
    for current in range(start, 0, -1):
        yield current
```

## 5.5 Mediator

## Intent

Centralize interactions between multiple components so they don't know each other directly.

Examples:

- GUI dialogues;
- internal command bus;
- workflow orchestrator.

Risk: turning the Mediator into a **God Object** that knows everything about the system.

A useful rule: the Mediator should orchestrate, not absorb all business logic.

## 5.6 Memento

## Intent

Capture an object's state to restore it later without exposing all its internal details.

Examples:

- undo/redo;
- editor;
- simulation;
- local checkpoints.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class EditorSnapshot:
    text: str
    cursor: int
```

For large states, copying the entire object can be expensive. Alternatives include:

- command logs;
- events;
- persistent structures;
- periodic snapshots with deltas.

## 5.7 Observer

## Intent

Notify multiple subscribers when a subject changes.

```python
from collections.abc import Callable

class Event:
    def __init__(self) -> None:
        self._subscribers: list[Callable[[str], None]] = []

    def subscribe(self, callback: Callable[[str], None]) -> None:
        self._subscribers.append(callback)

    def publish(self, message: str) -> None:
        for callback in tuple(self._subscribers):
            callback(message)
```

Synchronous Observer within a process differs from a **distributed event bus** like Kafka or RabbitMQ.

Risks:

- implicit callback order;
- exceptions from an observer;
- memory leaks if subscriptions aren't removed;
- hard-to-trace side effects.

## 5.8 State

## Intent

Vary an object's behavior based on its current state without accumulating `if state == ...` everywhere.

```python
from enum import Enum, auto

class OrderState(Enum):
    DRAFT = auto()
    PAID = auto()
    SHIPPED = auto()
    CANCELLED = auto()
```

For simple workflows, an `Enum` plus a transition table may suffice.

State becomes useful when each state has many unique behaviors.

```text
DRAFT --pay--> PAID --ship--> SHIPPED
  |               |
cancel          refund
  v               v
CANCELLED       CANCELLED
```

## 5.9 Strategy

## Intent

Encapsulate interchangeable algorithms behind a common contract.

In Python, strategies can be simple functions:

```python
from collections.abc import Callable

Discount = Callable[[int], int]

def no_discount(total: int) -> int:
    return total

def ten_percent(total: int) -> int:
    return int(total * 0.90)

def checkout(total: int, discount: Discount) -> int:
    return discount(total)
```

A Strategy class is useful if the strategy carries:

- state;
- multiple operations;
- dependencies;
- complex configuration.

## 5.10 Template Method

## Intent

Define the skeleton of an algorithm in a base class, leaving certain steps to subclasses.

```python
from abc import ABC, abstractmethod

class Importer(ABC):
    def run(self, raw: bytes) -> None:
        data = self.parse(raw)
        self.validate(data)
        self.persist(data)

    @abstractmethod
    def parse(self, raw: bytes): ...

    def validate(self, data) -> None:
        pass

    @abstractmethod
    def persist(self, data) -> None: ...
```

In Python, Template Method can often be replaced by **composition + callbacks**, especially when the hierarchy does not provide any additional value.

## 5.11 Visitor

## Intent

Add an operation to a stable object structure without modifying all its classes.

Visitor is particularly useful when:

- node types rarely change;
- operations frequently change;
- working on an AST or heterogeneous structure.

Drawback: adding a new node type often requires modifying all visitors.

Python offers several alternatives:

- `match` pattern matching;
- `functools.singledispatch`;
- polymorphic methods;
- handler dictionaries.

```python
from functools import singledispatch

@singledispatch
def render(node) -> str:
    raise TypeError(type(node))

@render.register
def _(node: TextNode) -> str:
    return node.text

@render.register
def _(node: BoldNode) -> str:
    return f"<strong>{render(node.child)}</strong>"
```

## 5.12 Summary table of behavioral patterns

| Pattern | Main problem |
|---|---|
| Chain of Responsibility | handler pipeline |
| Command | represent an action |
| Interpreter | interpret a small grammar |
| Iterator | traverse a structure |
| Mediator | reduce cross dependencies |
| Memento | capture/restore a state |
| Observer | broadcast notifications |
| State | behavior depending on state |
| Strategy | interchangeable algorithm |
| Template Method | algorithm skeleton via inheritance |
| Visitor | operations on stable structure |

# 6. Behavioral Patterns in Modern Python

Patterns do not disappear, but their **form** changes with the language.

## 6.1 Protocol over artificial hierarchy

`typing.Protocol` enables structural subtyping: an object satisfies the contract if it provides the expected operations.

```python
from typing import Protocol

class Clock(Protocol):
    def now(self) -> float: ...
```

This works well for Adapter, Strategy, Repository, and hexagonal ports.

## 6.2 First-class functions

A Strategy class is unnecessary when behavior fits within a function.

A Command class is unnecessary when:

```python
def command() -> None:
    ...
```

suffices.

Use a class when behavior requires identity, state, serialization, or multiple operations.

## 6.3 Python decorators

```python
from collections.abc import Callable
from functools import wraps


def traced(fn: Callable):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        print(f"call {fn.__name__}")
        return fn(*args, **kwargs)
    return wrapper
```

This mechanism can implement cross-cutting concerns:

- logging;
- metrics;
- cache;
- auth;
- retry.

Be careful not to hide critical side effects behind too many decorators.

## 6.4 Context Manager

The `with` protocol encapsulates resource acquisition and release.

```python
from contextlib import contextmanager

@contextmanager
def transaction(db):
    try:
        yield db
        db.commit()
    except Exception:
        db.rollback()
        raise
```

It replaces many manual implementations of "execute around" patterns.

## 6.5 Dataclasses and Value Objects

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class Money:
    cents: int
    currency: str
```

`frozen=True` does not recursively make all contained objects immutable, but works well for small value objects if their fields are treated as immutable.

## 6.6 Pattern matching

The `match` statement can be a clear alternative to Visitor or State in closed and local structures.

```python
def area(shape) -> float:
    match shape:
        case Circle(radius=r):
            return 3.14159 * r * r
        case Rectangle(width=w, height=h):
            return w * h
        case _:
            raise TypeError(shape)
```

If new types frequently appear and are provided by plugins, polymorphism remains generally more extensible.

## 6.7 singledispatch

`functools.singledispatch` provides generic dispatch based on the type of the first argument.

It's an excellent lightweight alternative to Visitor when the data model shouldn't depend on added operations.

## 6.8 Iterator and generators

The Iterator pattern is nearly native in Python thanks to:

- `iter()`;
- `next()`;
- `yield`;
- generators;
- comprehensions.

It's important to understand the conceptual pattern without necessarily creating a `ConcreteIterator` class.

# 7. Dependency Injection and Composition

Dependency injection is not one of the 23 GoF patterns but is fundamental in modern systems.

## 7.1 Constructor injection

```python
class InvoiceService:
    def __init__(
        self,
        repository: InvoiceRepository,
        clock: Clock,
        sender: Sender,
    ) -> None:
        self.repository = repository
        self.clock = clock
        self.sender = sender
```

Dependencies are visible and replaceable.

## 7.2 Composition Root

The **Composition Root** is where the application assembles concrete implementations.

```python
repository = PostgresInvoiceRepository(pool)
clock = SystemClock()
sender = SmtpSender(settings.smtp)
service = InvoiceService(repository, clock, sender)
```

The domain should not be aware of the Composition Root.

## 7.3 Service Locator: Exercise Caution

A Service Locator looks like:

```python
mailer = services.get("mailer")
```

It hides dependencies and makes testing more difficult.

Prefer explicit injection, except for specific constraints of a framework/plugin system.

# 8. Domain and Application Patterns

## 8.1 Value Object

A **Value Object** is defined by its value rather than a persistent identity.

Examples:

- Money;
- EmailAddress;
- DateRange;
- Coordinates.

Common characteristics:

- small;
- consistent;
- valid upon construction;
- often immutable.

## 8.2 Entity

An Entity has an identity that remains meaningful even when its attributes change.

```python
@dataclass
class Customer:
    id: CustomerId
    name: str
```

## 8.3 Aggregate

An Aggregate groups business objects whose transactional consistency is protected by a root.

```text
Order (Aggregate Root)
├── OrderLine
├── ShippingAddress
└── Money
```

A business rule should ideally be protected by the Aggregate itself.

## 8.4 Domain Service

A Domain Service contains a business operation that does not naturally correspond to any Entity or Value Object.

It should not become a dumping ground for procedural logic.

## 8.5 Application Service

The Application Service orchestrates:

- loading objects;
- calling the domain;
- transactions;
- event publishing;
- responses.

It should not contain the main business rules.

## 8.6 Specification

A Specification represents a composable business rule or predicate.

```python
from typing import Protocol, TypeVar

T = TypeVar("T")

class Specification(Protocol[T]):
    def is_satisfied_by(self, candidate: T) -> bool: ...
```

Be careful not to build an abstract language if a few predicates suffice.

# 9. Persistence Patterns

See also [[Bases de données relationnelles]].

## 9.1 Repository

The Repository provides a domain-oriented interface to access a set of persisted objects.

```python
from typing import Protocol

class UserRepository(Protocol):
    def get(self, user_id: str) -> User | None: ...
    def add(self, user: User) -> None: ...
```

The Repository is not simply a systematic wrapper around every table.

It is particularly useful when:

- the domain must remain independent of the ORM;
- multiple data sources exist;
- queries represent business concepts;
- tests need to use a fake storage.

## 9.2 Unit of Work

Unit of Work tracks changes within a business transaction and coordinates their persistence.

```python
class UnitOfWork(Protocol):
    users: UserRepository

    def commit(self) -> None: ...
    def rollback(self) -> None: ...
```

An implementation can be a context manager:

```python
with uow_factory() as uow:
    user = uow.users.get(user_id)
    user.rename(new_name)
    uow.commit()
```

## 9.3 Data Mapper

Data Mapper separates domain objects from storage representation.

It conceptually opposes Active Record, where the object itself carries persistence operations.

## 9.4 Active Record

```text
user.save()
user.delete()
```

Advantages:

- highly productive for simple CRUD;
- easy-to-understand API.

Disadvantages:

- domain coupled to persistence;
- pure tests more difficult;
- complex logic prone to scattering.

## 9.5 Identity Map

Identity Map ensures that the same entity loaded multiple times within a unit of work corresponds to the same in-memory instance.

Many ORMs implement this mechanism within their session.

## 9.6 Lazy Load

Lazy Load defers the loading of data until it is used.

Major risk: the **N+1 query problem**.

The pattern is useful, but it should be accompanied by:

- SQL profiling;
- eager loading when appropriate;
- clear session boundary limits.

# 10. Eventual and Messaging Patterns

## 10.1 Domain Event

A domain event describes a **past business fact**:

```python
@dataclass(frozen=True)
class OrderPaid:
    order_id: str
    amount_cents: int
```

Naming an event in the past avoids confusing it with a command.

```text
Commande : PayOrder
Événement : OrderPaid
```

## 10.2 Event Bus

An Event Bus routes events to handlers.

Within a single process, this can remain synchronous.

In a distributed system, you must handle:

- at-least-once delivery;
- duplicates;
- ordering;
- retries;
- dead-letter queue;
- observability.

## 10.3 Publish/Subscribe

A producer publishes without knowing the consumers.

```mermaid
graph LR
    P[Producer] --> T[Topic]
    T --> C1[Consumer A]
    T --> C2[Consumer B]
    T --> C3[Consumer C]
```

Logical decoupling does not mean no coupling: the event schema remains a contract.

## 10.4 Transactional Outbox

Classic problem:

```text
1. COMMIT base de données
2. publier événement
```

If the application falls between the two operations, the data and events diverge.

Transactional Outbox written in the same transaction:

```text
transaction
├── tables métier
└── outbox
```

A worker then publishes the outbox to the broker.

## 10.5 Idempotent Consumer

Since a message can be delivered multiple times, the consumer often needs to be idempotent.

Techniques:

- idempotency key;
- table of processed messages;
- UNIQUE constraint;
- business transition that naturally rejects duplicates.

## 10.6 Saga

A Saga coordinates a distributed business transaction through a sequence of local transactions and compensating actions.

Two styles:

- orchestration;
- choreography.

Saga does not magically provide the ACID properties of a local transaction.

# 11. Resilience Patterns

## 11.1 Timeout

Any remote dependency should have an explicit timeout.

```python
async with asyncio.timeout(2.0):
    await remote_call()
```

An unbounded call can indefinitely block a resource.

## 11.2 Retry with Backoff

Retry is suitable especially for **transient** errors.

```text
100 ms → 200 ms → 400 ms → 800 ms
```

Adding **jitter** prevents all clients from retrying simultaneously.

Do not retry blindly:

- validation 400;
- permission 403;
- non-idempotent operation without an idempotency key.

## 11.3 Circuit Breaker

Classic states:

```text
CLOSED -> OPEN -> HALF_OPEN -> CLOSED
```

When errors exceed a threshold, the circuit opens to prevent overloading a failing dependency.

## 11.4 Bulkhead

Bulkhead isolates resources across multiple streams:

- separate pools;
- separate queues;
- concurrency limits;
- quotas.

A failure in one client should not consume all resources.

## 11.5 Rate Limiting

Common patterns:

- token bucket;
- leaky bucket;
- fixed window;
- sliding window.

The choice depends on the trade-off between simplicity, allowed burst, and fairness.

## 11.6 Cache-Aside

```text
1. lire le cache
2. si miss -> lire la source
3. remplir le cache
4. retourner
```

The hardest problem is not filling the cache, but its **invalidation**.

## 11.7 Hedging: Caution

Sending a secondary request when the first one is too slow can reduce queue latency, but increases load.

Save this for measured and controlled systems.

# 12. Concurrency and Asynchronous Patterns

## 12.1 Producer / Consumer

```python
import asyncio

async def producer(queue: asyncio.Queue[int]) -> None:
    for item in range(10):
        await queue.put(item)

async def consumer(queue: asyncio.Queue[int]) -> None:
    while True:
        item = await queue.get()
        try:
            print(item)
        finally:
            queue.task_done()
```

A bounded queue introduces **backpressure**.

## 12.2 Structured Concurrency

In modern Python, `asyncio.TaskGroup` allows managing a group of tasks as a structured unit.

```python
import asyncio

async def main() -> None:
    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetch_user())
        tg.create_task(fetch_orders())
```

The goal is to avoid orphaned tasks whose lifecycle is hard to track.

## 12.3 Worker Pool

A bounded number of workers consumes a task queue.

Good for:

- limiting concurrency;
- protecting a remote API;
- regulating CPU/memory.

## 12.4 Actor Model

An actor holds its state and receives messages.

Actors reduce direct memory sharing, but introduce:

- messages;
- supervision;
- ordering;
- partitioning;
- potential distribution.

## 12.5 Immutable Data

Immutability reduces the need for synchronization.

However, it does not alone guarantee that a distributed or multi-threaded operation is correct.

# 13. Interface and Presentation Patterns

## 13.1 MVC

Model-View-Controller separates:

- model;
- presentation;
- interaction handling.

Modern frameworks often use variants of the original model.

## 13.2 MVP and MVVM

MVP and MVVM shift orchestration to facilitate binding or testability in certain graphical interfaces.

It's more important to understand responsibilities than to force every framework into an exact label.

## 13.3 Presenter

A Presenter prepares data already adapted for the view.

```python
@dataclass(frozen=True)
class InvoiceView:
    number: str
    total_label: str
    overdue: bool
```

This avoids loading templates with business logic.

## 13.4 Front Controller

A Front Controller provides a common entry point for requests: routing, auth, middleware, logs, etc.

Modern web frameworks often implement this pattern implicitly.

# 14. Patterns for Distributed Systems

See also [[Architecture des logiciels]] and [[Les protocoles de communications]].

## 14.1 API Gateway

Common entry point for multiple services:

- routing;
- auth;
- quotas;
- observability;
- limited transformation.

Avoid recreating all business logic there.

## 14.2 Backend for Frontend

A BFF adapts the API to a specific client type:

```text
Web --> Web BFF ----\
                    > services
Mobile -> Mobile BFF/
```

Useful when aggregation and security needs differ significantly.

## 14.3 Strangler Fig

Modernize a system incrementally:

```text
ancien système <--- routeur ---> nouveau système
```

Move capacity by capacity rather than performing a full rewrite.

## 14.4 Anti-Corruption Layer

An ACL protects the domain model from the model of an external system.

Adapting is often one of its components.

## 14.5 Sidecar

An auxiliary process accompanies the main service for a cross-cutting capability: proxy, logs, security, etc.

However, this pattern adds operational costs and should not be used for every minor concern.

# 15. Security Patterns

## 15.1 Policy Enforcement Point

Separate:

- security decision;
- decision enforcement.

```text
request -> PEP -> PDP -> décision
```

This separation appears in many IAM and Zero Trust systems.

## 15.2 Secure by Default

The default path should be the safest:

- deny by default;
- least privilege;
- explicit configuration to expand permissions.

## 15.3 Capability Pattern

Provide a specific object/capability rather than global access to an entire service limits available powers.

Example: provide a `ReadOnlyRepository` instead of an arbitrary SQL connection.

## 15.4 Secrets Provider Adapter

The domain should not know about Vault, AWS Secrets Manager, or a `.env` file.

```python
class SecretProvider(Protocol):
    def get(self, name: str) -> str: ...
```

## 15.5 Audit Log

An audit log must enable answering:

- who?
- what?
- when?
- on which resource?
- with what result?

Note: an audit log is not a complete dump of secrets and sensitive data.

# 16. Testing and Testability of Patterns

## 16.1 Test Behavior, Not UML Diagrams

A test should not fail simply because a class was renamed or a pattern was replaced with a simpler idiom.

Test:

- business rules;
- contracts;
- observable effects;
- invariants.

## 16.2 Fake, Stub, Mock, and Spy

## Fake

A simplified functional implementation:

```python
class InMemoryUserRepository:
    def __init__(self) -> None:
        self.users: dict[str, User] = {}

    def add(self, user: User) -> None:
        self.users[user.id] = user
```

## Stub

Returns predefined values.

## Spy

Records calls for inspection.

## Mock

Verifies expected interactions.

Avoid over-mocking: tests that know every internal call make refactoring difficult.

## 16.3 Contract Tests

If multiple Adapters implement the same port, run the same contract tests on each.

```text
UserRepositoryContract
├── InMemoryUserRepository
├── PostgresUserRepository
└── ApiUserRepository
```

## 16.4 Property-Based Testing

Value Objects and algorithmic strategies lend themselves well to property-based testing:

- total never negative;
- serialization reversible;
- sorting idempotent;
- invariant preserved.

# 17. Refactoring Toward a Pattern

The best time to introduce a pattern is often when the code shows a **recurring pain**.

## 17.1 Repeated Conditional → Strategy

Before:

```python
if provider == "stripe":
    ...
elif provider == "paypal":
    ...
elif provider == "bank":
    ...
```

When this condition appears in multiple functions, isolating the behavior becomes relevant.

## 17.2 External SDK Leaking Everywhere → Adapter

Before:

```text
Controller -> Stripe SDK
Service -> Stripe SDK
Job -> Stripe SDK
```

After:

```text
Controller -> PaymentPort <- StripeAdapter
Service ----^
Job --------^
```

## 17.3 Massive Constructor → Builder or Factory

A constructor with 15 parameters may indicate:

- an overly large object;
- lack of value objects;
- multiple responsibilities;
- potential need for a Builder.

Choose Builder only after verifying the first three causes.

## 17.4 Combinatorial Inheritance → Bridge/Strategy

If the number of classes is the product of several independent axes, prefer composition.

## 17.5 Duplicated Cross-Cutting Effects → Decorator/Middleware

Logs, metrics, auth, or tracing can be extracted into a chain of decorators/middleware, provided the order remains visible and testable.

# 18. Anti-patterns

## 18.1 God Object

A class concentrates:

- business logic;
- persistence;
- HTTP;
- logs;
- cache;
- configuration.

Symptoms:

- enormous file;
- many dependencies;
- difficult tests;
- unrelated changes in the same class.

## 18.2 Golden Hammer

> "We know how to use Kafka, so every problem is a Kafka problem."

Or:

> "We always do microservices."

A familiar tool or pattern doesn't become optimal for every context.

## 18.3 Global Singleton

A mutable singleton accessible everywhere becomes a hidden dependency and complicates testing.

## 18.4 Service Locator

Dependencies retrieved dynamically instead of being explicit.

## 18.5 Anemic Domain Model

Objects carry only data while all business rules are grouped in large procedural services.

This isn't always bad: for a simple CRUD application, an anemic model can be perfectly reasonable.

The anti-pattern appears when the domain is complex but its invariants are nowhere protected.

## 18.6 Speculative Generality

Creating abstractions "just in case":

- five interfaces for one implementation;
- unused plugin system;
- internal generic framework before the first real need.

Apply **YAGNI**.

## 18.7 Lava Flow

Old code never deleted because no one knows if it's still used.

Solution:

- instrumentation;
- tests;
- temporary feature flags;
- gradual removal.

## 18.8 Shotgun Surgery

A functional change requires modifying many unrelated files.

This often indicates that a responsibility has been assigned to the wrong component.

## 18.9 Primitive Obsession

Using `str`, `int`, `dict` to represent all business concepts:

```python
send_email("user@example.org")
```

whereas a validated `EmailAddress` could protect invariants.

## 18.10 Abstract Factory Factory

Multiplying abstraction layers without real need.

A system too abstract can be as hard to modify as a system too tightly coupled.

## 18.11 Event-Driven Spaghetti

Everything becomes an event, dependencies become invisible, and the order of effects becomes incomprehensible.

Remedies:

- naming conventions;
- observability;
- versioned schemas;
- flow documentation;
- limit events to truly useful facts.

## 18.12 Distributed Monolith

Tightly coupled microservices:

- synchronized deployments;
- chained calls;
- shared database;
- unstable contracts.

This is often worse than a modular monolith.

# 19. Case Studies

## 19.1 Multi-Provider Payment

## Problem

An application must support:

- Stripe;
- PayPal;
- internal bank.

The domain shouldn't depend on vendor SDKs.

## Solution

```mermaid
graph LR
    C[CheckoutService] --> P[PaymentGateway Protocol]
    P --> S[StripeAdapter]
    P --> PP[PayPalAdapter]
    P --> B[BankAdapter]
```

Patterns:

- Adapter for SDKs;
- Strategy to choose the provider;
- Factory in the Composition Root;
- Outbox for the `PaymentCompleted` event.

## 19.2 Document Generation

Need: PDF, HTML, and email with multiple themes.

Possible patterns:

- Abstract Factory if each theme must produce a consistent family of components;
- Strategy for rendering format;
- Builder if the document is built in multiple steps;
- Composite for the document tree;
- Visitor to export a stable structure to multiple formats.

The best choice depends on the actual axis of variation.

## 19.3 Order Workflow

```text
DRAFT -> PAID -> PREPARING -> SHIPPED
   \        \
    -> CANCELLED
```

For a few transitions, `Enum + table` suffices.

If each state has many rules and operations, **State** may become relevant.

## 19.4 Business Application with Database

```mermaid
graph TB
    HTTP[HTTP Adapter] --> APP[Application Service]
    APP --> DOMAIN[Domain]
    APP --> PORT[Repository Port]
    PORT --> DB[Postgres Adapter]
    APP --> UOW[Unit of Work]
```

Patterns:

- Ports/Adapters;
- Repository;
- Unit of Work;
- Domain Events;
- Outbox.

The goal isn't to use many patterns, but to protect boundaries that change independently.

# 20. Decision Guide

## 20.1 I Need to Change an Algorithm

→ **Strategy**.

But a function passed as a parameter may suffice.

## 20.2 I need to integrate an API into an incompatible contract

→ **Adapter**.

## 20.3 I want to simplify a complex subsystem

→ **Facade**.

## 20.4 I want to add layers of behavior

→ **Decorator**.

## 20.5 I want to control access to an object

→ **Proxy**.

## 20.6 I create objects based on a configuration

→ Factory Method.

## 20.7 I create multiple objects that must belong to the same family

→ Abstract Factory.

## 20.8 I build an object in multiple steps

→ Builder.

## 20.9 I need to represent an action in a queue or log

→ Command.

## 20.10 My behavior depends heavily on the current state

→ State.

## 20.11 Multiple consumers must react to an event

→ Observer or Pub/Sub depending on process boundary.

## 20.12 I need to isolate the domain from the database

→ Repository + optionally Unit of Work.

## 20.13 I'm unsure which pattern to choose

Write the simple version first.

Then compare:

1. number of real variants;
2. frequency of change;
3. need for tests;
4. external boundary;
5. cost of indirection;
6. team expertise.

## 20.14 Summary table

| Symptom | Candidate pattern | Simple alternative |
|---|---|---|
| large `if` on an algorithm | Strategy | function |
| external SDK everywhere | Adapter | local wrapper |
| complex construction | Builder | dataclass + kwargs |
| consistent families | Abstract Factory | multiple factories |
| uniform tree | Composite | simple recursion |
| cross-cutting behavior | Decorator | decorator function |
| controlled access | Proxy | wrapper function |
| pipeline | Chain | function loop |
| serializable action | Command | callable |
| complex state | State | Enum + table |
| local broadcasting | Observer | callbacks |
| persistent source | Repository | direct ORM access |
| business transaction | Unit of Work | framework transaction |

# 21. Practical exercises

## Exercise 1 — Recognize patterns

From an existing project:

1. identify three structures resembling patterns;
2. name the problem solved;
3. verify if the pattern is actually useful;
4. propose a simpler version if possible.

## Exercise 2 — Functional Strategy

Create a price calculator with:

- regular price;
- student discount;
- loyalty discount;
- promotional discount.

First version: functions.

Second version: Strategy classes with configuration.

Compare both.

## Exercise 3 — Adapter

Create a port:

```python
class WeatherProvider(Protocol):
    def temperature_celsius(self, city: str) -> float: ...
```

Then adapt two fictional APIs to different formats.

## Exercise 4 — Decorator

Create:

```text
Storage
```

then stack:

```text
MetricsStorage
 -> LoggingStorage
   -> InMemoryStorage
```

Verify the order of effects.

## Exercise 5 — State

Implement the lifecycle of a ticket:

```text
OPEN -> IN_PROGRESS -> RESOLVED -> CLOSED
```

Compare:

- `Enum + match`;
- State classes.

## Exercise 6 — Repository and Unit of Work

Implement:

- `InMemoryRepository`;
- `SqliteRepository`;
- same contract tests;
- `UnitOfWork` as a context manager.

## Exercise 7 — Domain Events

Create:

```text
OrderCreated
OrderPaid
OrderCancelled
```

Then handle multiple handlers without coupling the entity to infrastructure.

## Exercise 8 — Outbox

Create a table:

```sql
CREATE TABLE outbox (
    id TEXT PRIMARY KEY,
    event_type TEXT NOT NULL,
    payload TEXT NOT NULL,
    created_at TEXT NOT NULL,
    published_at TEXT
);
```

Write business data and outbox in the same transaction.

## Exercise 9 — Resilience

Build a simulated HTTP client with:

- timeout;
- exponential retry;
- jitter;
- circuit breaker.

Inject errors and measure behavior.

## Exercise 10 — Anti-pattern refactoring

Start from a `ApplicationManager` class performing:

- SQL;
- email sending;
- validation;
- business logic;
- PDF generation.

Refactor only the truly useful boundaries.

## Exercise 11 — Visitor vs singledispatch

Build a mini AST:

```text
Number
Add
Multiply
```

Implement:

- evaluation;
- display;
- JSON export.

Compare classic Visitor and `singledispatch`.

## Exercise 12 — Business service architecture

Design a small reservation service with:

- domain;
- Repository;
- Unit of Work;
- payment Adapter;
- events;
- Outbox;
- contract tests.

Justify each pattern in a concise ADR.

# 22. Final Project

## 22.1 Topic

Build an **e-commerce order service** without an imposed business framework.

Features:

- Create an order;
- Add lines;
- Calculate a discount;
- Pay;
- Ship;
- Cancel according to business rules;
- Notify the customer;
- Publish business events.

## 22.2 Constraints

The project must contain only abstractions justified by the needs.

Candidate patterns:

- Value Object: `Money`, `EmailAddress`;
- Aggregate: `Order`;
- Strategy: discount;
- Adapter: payment;
- Repository: persistence;
- Unit of Work: transaction;
- State or state transition table: order lifecycle;
- Domain Event;
- Transactional Outbox;
- Decorator: metrics/logs around the gateway.

It is **not mandatory** to use all of them.

## 22.3 Deliverables

- code;
- tests;
- component diagram;
- at least 3 ADRs;
- README explaining the selected and rejected patterns;
- section "possible debt and simplifications".

## 22.4 Evaluation Criteria

| Criterion | Weight |
|---|---:|
| Business correctness | 25 % |
| Design simplicity | 20 % |
| Pattern justification | 20 % |
| Tests | 15 % |
| Readability | 10 % |
| Documentation of trade-offs | 10 % |

The project does not earn more points for containing more patterns.

# 23. Checklist

Before introducing a pattern:

- [ ] The problem actually exists.
- [ ] I can describe the axis of variation.
- [ ] A simple function or class would not suffice.
- [ ] The abstraction reduces real coupling.
- [ ] The pattern improves testability or maintainability.
- [ ] The team will understand it.
- [ ] Costs are known.

For an external boundary:

- [ ] The external SDK remains within an Adapter.
- [ ] The domain does not depend on vendor types.
- [ ] External errors are translated.
- [ ] Timeouts are explicit.
- [ ] Retries are limited and justified.

For events:

- [ ] A command expresses an intention.
- [ ] An event expresses a past fact.
- [ ] The schema is versioned.
- [ ] Consumers support duplicates when necessary.
- [ ] Order is assumed only if guaranteed.
- [ ] Errors are observable.

For persistence:

- [ ] The Repository corresponds to a domain need.
- [ ] The transaction is clearly bounded.
- [ ] Contract tests cover implementations.
- [ ] Lazy loading does not cause invisible N+1.

For tests:

- [ ] I test behavior, not the exact pattern structure.
- [ ] I prefer simple fakes over excessive mocks.
- [ ] Contracts are tested on each important Adapter. 

# 24. Glossary

**Adapter**
Converts the contract of one interface into another.

**Aggregate**
Business coherence boundary around a root.

**Anti-pattern**
Recurrent solution that is appealing but typically produces poor consequences in its context.

**Command**
Object or value representing an action intention.

**Composition Root**
Location where an application's concrete dependencies are assembled.

**Decorator**
Adds behavior around an object while preserving the same contract.

**Domain Event**
Significant business fact that has already occurred.

**Facade**
Simplified interface in front of a subsystem.

**Factory**
Abstraction of object creation.

**Flyweight**
Shares an intrinsic state common among many objects.

**GoF**
Gang of Four, authors of the classic catalog of 23 patterns.

**Idempotence**
Property where repeating an operation produces the same relevant effect as a single execution.

**Memento**
Snapshot allowing state restoration.

**Observer**
Broadcasts a notification to multiple subscribers.

**Outbox**
Transactional table containing events to publish after commit.

**Pattern**
Recurrent solution structure for a problem in a given context.

**Port**
Contract expressing what the application core needs or what it exposes.

**Proxy**
Interposed object controlling access to a target.

**Repository**
Domain-oriented abstraction for accessing persisted objects.

**Saga**
Coordination of a distributed business transaction through local transactions and compensations.

**State**
Encapsulates behavior dependent on the current state.

**Strategy**
Interchangeable algorithm.

**Unit of Work**
Coordinates changes of a business transaction and their persistence.

**Value Object**
Object defined by its value rather than its identity.

# 25. Resources

## 25.1 Foundational Works

- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994.
- Frank Buschmann et al. — *Pattern-Oriented Software Architecture, Volume 1*, Wiley, 1996.
- Martin Fowler — *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002.
- Eric Evans — *Domain-Driven Design*, Addison-Wesley, 2003.
- Gregor Hohpe, Bobby Woolf — *Enterprise Integration Patterns*, Addison-Wesley, 2003.

## 25.2 Modern Python

Python documentation:

- `typing.Protocol`: https://docs.python.org/3/library/typing.html#typing.Protocol
- `functools.singledispatch`: https://docs.python.org/3/library/functools.html#functools.singledispatch
- `contextlib`: https://docs.python.org/3/library/contextlib.html
- `asyncio.TaskGroup`: https://docs.python.org/3/library/asyncio-task.html#task-groups
- `dataclasses`: https://docs.python.org/3/library/dataclasses.html

These mechanisms are important because they allow expressing certain patterns in a much lighter way than historical object-oriented implementations.

## 25.3 Enterprise Patterns

Martin Fowler's catalog:

- Repository: https://martinfowler.com/eaaCatalog/repository.html
- Unit of Work: https://martinfowler.com/eaaCatalog/unitOfWork.html
- Full catalog: https://martinfowler.com/eaaCatalog/

## 25.4 Further Reading

Next, study:

- [[Principes SOLID en COO]];
- [[Architecture des logiciels]];
- [[Bases de données relationnelles]];
- [[Les protocoles de communications]];
- [[Python]].

# Conclusion

Design patterns are primarily a **design language**.

The important skill is not to recite 23 UML diagrams, but to be able to answer the following questions:

1. What problem is actually present?
2. What varies?
3. What abstraction reduces this coupling?
4. Does the language already provide a simpler idiom?
5. What costs does the solution introduce?
6. How can it be tested and removed if no longer needed?

A good design does not seek to maximize the number of patterns. It seeks to make **probable changes easy, invariants visible, and code understandable**.
