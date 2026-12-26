---
schema_version: 1
uid: 01M02EX5B5KE2E3R9KZYGCS7PJ
titre: History of Programming Languages
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- histoire-informatique
- langages-de-programmation
resume: 'Course on the history of programming languages: fundamental concepts, paradigms, major language families, evolution from the 1950s to 2026, runtimes, type systems, WebAssembly, memory safety, and contemporary trends.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B5DSZ8Y8YDJ72N03V3
empreinte_source: b32f84cc2b2ac2bdaa0871da301114b1
---
# History of Programming Languages

> [!abstract] Objective
> Situate programming languages within their historical context — from machines to high-level languages, from structured, object-oriented, logic, and functional paradigms to 21st-century languages — to understand why they resemble each other, influence one another, and coexist, and to choose a language with informed knowledge in 2026.

See also: [[C++]], [[Python]], [[Javascript]], [[Logique]], [[Informatique]].

The history of programming languages is not a linear succession where one language simply replaces another. Rather, it is a history of **problems**, **compromises**, and **ideas** that reappear in new forms: abstraction, portability, memory safety, expressiveness, performance, concurrency, verification, interoperability, or productivity.

A modern language often inherits from multiple families simultaneously. Rust, for example, belongs to the systems programming world, adopts ideas from functional languages for its type system, and adopts a syntax familiar to C/C++ programmers. TypeScript remains compatible with JavaScript while adding a gradually adopted static type system. Kotlin combines object-oriented and functional programming while targeting multiple platforms.

> [!important]
> A timeline is not a genealogy. Two languages close in time are not necessarily related, and a language can be influenced by dozens of predecessors.

## Table of Contents

1. Understanding What a Programming Language Is
2. From Machines to Early High-Level Languages
3. Structured, Functional, Logic, and Object-Oriented Programming
4. The Explosion of General-Purpose Languages: 1980-2000
5. 21st-Century Languages: 2000-2015
6. From 2015 to 2026: Safety, Types, Concurrency, and Portability
7. Specialized Domains: Web, Data, AI, Embedded, and Scientific Computing
8. Standards, Runtimes, Compilers, and Ecosystems
9. Choosing a Language: Technical and Organizational Criteria
10. Future Trends
11. Practical Exercises
12. Final Project
13. Chronological References
14. Key Takeaways
15. Sources and Resources

## A Visual Timeline

The following mural provides **temporal markers**, without claiming to represent all influences between languages.

```mermaid
flowchart LR
    A["1950-1960\nFORTRAN · Lisp · COBOL · ALGOL"]
    B["1960-1980\nBASIC · Simula · Pascal · C · Smalltalk · Prolog · ML"]
    C["1980-2000\nC++ · Objective-C · Perl · Haskell · Python · Lua · Java · JavaScript · PHP · Ruby · OCaml"]
    D["2000-2015\nC# · Scala · Clojure · Go · Rust · Elixir · Dart · Kotlin · TypeScript · Julia · Swift"]
    E["2015-2026\nRust 1.0 · WebAssembly · Kotlin multiplateforme · essor du typage progressif · nouveaux langages système et DSL"]

    A --> B --> C --> D --> E
```

# 1. Understanding What a Programming Language Is

## 1.1 Course Objectives

By the end of this course, you should be able to:

- place major languages within their historical context;
- distinguish programming languages, markup languages, query languages, and data formats;
- understand the major paradigms: imperative, functional, object-oriented, logic, declarative, concurrent;
- distinguish syntax, semantics, and type systems;
- understand the major execution strategies: machine code, bytecode, interpretation, JIT and AOT compilation;
- recognize the major influence families;
- explain why some languages persist for decades;
- analyze a language's trade-offs rather than seeking an hypothetical "best language."

## 1.2 What Is a Programming Language?

A **programming language** allows expressing computations and behaviors that a machine can execute directly or after translation.

Examples:

- C;
- Python;
- Java;
- Rust;
- JavaScript;
- Haskell;
- Prolog;
- Go.

A programming language typically includes:

- syntax;
- semantics;
- types or at least value categories;
- evaluation rules;
- control mechanisms;
- an execution or compilation strategy.

### 1.2.1 What Is Not Necessarily a Programming Language

HTML is primarily a **markup language**. CSS is a declarative language for style sheets. JSON is a serialization format. SQL is a declarative language for querying and manipulating data.

These technologies are sometimes colloquially referred to as "computer languages," but they do not all serve the same purpose.

| Technology | Primary Category | Role |
|---|---|---|
| C | programming language | to program software and systems |
| Python | programming language | general-purpose programming |
| JavaScript | programming language | web and general-purpose applications |
| HTML | markup language | to structure a web document |
| CSS | declarative styling language | to describe presentation |
| SQL | declarative query language | to query and modify data |
| JSON | data format | to represent structured data |
| RegEx | notation / formal language | to describe text patterns |

See also [[HTML]], [[CSS]], [[Javascript]], [[Regex]].

## 1.3 Syntax, Semantics, and Grammar

### 1.3.1 Syntax

**Syntax** defines the valid form of programs.

Example in Python:

```python
if temperature < 0:
    print("gel")
```

In C:

```c
if (temperature < 0) {
    printf("gel\n");
}
```

The same intention is expressed with different syntaxes.

### 1.3.2 Semantics

**Semantics** describes what a valid program means.

Two fragments can be syntactically correct but behave very differently depending on the language:

```text
1 / 2
```

Depending on the language and involved types, this may produce:

- `0`;
- `0.5`;
- an exact rational value;
- a type error.

### 1.3.3 Grammar

A grammar formalizes the constructions of the language. A simplified form can be expressed in BNF or EBNF:

```text
expression = terme { ("+" | "-") terme } ;
terme      = facteur { ("*" | "/") facteur } ;
facteur    = nombre | "(" expression ")" ;
```

Grammars are used by parsers, compilers, static analyzers, and IDEs.

## 1.4 From Source to Execution

A program often goes through several stages:

```mermaid
flowchart LR
    A[Code source] --> B[Analyse lexicale]
    B --> C[Analyse syntaxique]
    C --> D[AST]
    D --> E[Analyse sémantique]
    E --> F[IR / bytecode / code machine]
    F --> G[Exécution]
```

### 1.4.1 Lexer

The lexer transforms a sequence of characters into **tokens**:

```text
x = 12 + 4
```

can become:

```text
IDENT(x) ASSIGN INT(12) PLUS INT(4)
```

### 1.4.2 Parser

The parser transforms these tokens into an abstract syntax tree, or **AST**.

### 1.4.3 Interpretation and Compilation

The distinction between "compiled" and "interpreted" is useful pedagogically but overly simplistic for modern runtimes.

Examples:

- C is generally compiled into machine code before execution;
- CPython compiles Python code into bytecode, which is then executed by a virtual machine;
- Java compiles to JVM bytecode, often subsequently compiled just-in-time by a JIT;
- JavaScript is executed by engines that combine interpretation, bytecode, and JIT compilation;
- WebAssembly is typically produced as a compilation target and executed by a runtime or browser.

> [!note]
> It is better to speak of an **execution model** rather than categorizing a language once and for all as "compiled" or "interpreted."

## 1.5 Major Paradigms

A paradigm is a way of organizing and reasoning about programs.

### 1.5.1 Imperative

The program describes a sequence of actions that modify a state.

Representative languages: C, Pascal, Python, Java.

```python
somme = 0
for valeur in valeurs:
    somme += valeur
```

### 1.5.2 Structured

Structured programming favors blocks, functions, loops, and conditions over arbitrary jumps.

It was strongly popularized by ALGOL, Pascal, and C.

### 1.5.3 Object-Oriented

The system is organized around objects combining state and behavior.

Historically important languages: Simula and Smalltalk.

Modern multi-paradigm languages: Java, C++, Python, Ruby, Kotlin, Swift.

### 1.5.4 Functional

Functional programming emphasizes:

- functions as values;
- composition;
- immutability;
- higher-order functions;
- reducing side effects.

Representative languages: Lisp, ML, Haskell, Clojure, Elixir.

Functional concepts have also been integrated into JavaScript, Python, Java, C++, Rust, Kotlin, or Swift.

### 1.5.5 Logic

The program describes facts and rules; the engine searches for a solution.

Classic example: Prolog.

```prolog
parent(alice, bob).
parent(bob, claire).

grand_parent(X, Z) :-
    parent(X, Y),
    parent(Y, Z).
```

### 1.5.6 Declarative

The program specifies **what we want to achieve** rather than all the necessary steps.

Examples:

- SQL;
- Prolog rules;
- configuration expressions;
- functional languages in certain styles.

### 1.5.7 Concurrent and Message-Oriented

Some languages or runtimes place concurrency at the core of their model.

Examples:

- Erlang and its actor model;
- Elixir on the BEAM VM;
- Go with goroutines and channels;
- Rust with enhanced memory-sharing safety guarantees.

## 1.6 Type Systems

### 1.6.1 Static and Dynamic Typing

A **statically typed** language verifies a significant part of type constraints before execution.

Examples: C, Java, Rust, Go, Haskell.

A **dynamically typed** language associates types with values at runtime.

Examples: Python, Ruby, JavaScript.

The boundary is less clear with **gradual typing**:

- Python can use type annotations checked by mypy, Pyright, or other tools;
- TypeScript adds a static type system to the JavaScript world without changing the JavaScript runtime.

### 1.6.2 "Strong" and "Weak"

The terms "strong typing" and "weak typing" do not have a universal definition. They should be used with caution.

It is better to specify:

- allowed implicit conversions;
- static checks;
- behavior on invalid operations;
- memory representation;
- ability to bypass the type system.

## 1.7 Memory Management

Languages also differ in how they manage resources.

### Manual Management

C relies heavily on explicit management:

```c
int *values = malloc(100 * sizeof(int));
/* ... */
free(values);
```

### RAII

C++ associates the lifetime of resources with the lifetime of objects.

See [[C++]].

### Garbage Collector

Java, C#, Go, Python, or JavaScript have runtimes with garbage collectors, even if the details differ.

### Ownership

Rust introduces a compile-time verified ownership and borrowing model to guarantee many memory safety properties without a general-purpose garbage collector.

# 2. From Machines to Early High-Level Languages

## 2.1 Before Electronic Computers

The idea of programming a machine predates the modern computer.

### 2.1.1 Punch Cards

In the early 19th century, the Jacquard loom used punch cards to control the patterns of a weaving loom. This is not a modern programming language, but it is a major historical example of **controlling a machine through an external representation of instructions**.

### 2.1.2 Babbage and Ada Lovelace

Charles Babbage designed the Analytical Engine in the 19th century. Ada Lovelace described a method of calculation for this machine and reflected on its ability to manipulate things other than numbers when objects could be represented symbolically.

She is often called the first programmer. Since the Analytical Engine was never completed in its full form during her time, this title should be understood in its historical context.

## 2.2 Machine Language

The earliest electronic computers were programmed at a level extremely close to the hardware.

A machine language depends directly on the processor architecture.

Advantages:

- maximum control;
- no abstraction layer required.

Disadvantages:

- low readability;
- very strong hardware dependency;
- difficult maintenance;
- low productivity.

## 2.3 Assembler

Assembler introduces symbolic names for instructions and addresses.

Conceptual example:

```asm
MOV R1, 5
ADD R1, R2
```

Assembler remains closely tied to an architecture, but it represents a major abstraction compared to writing binary codes directly.

## 2.4 FORTRAN: Scientific Computing Becomes High-Level Programmable

FORTRAN, developed at IBM under the direction of John Backus, appeared in the 1950s and was commercially released in 1957.

Its historical importance stems from several factors:

- high-level mathematical formula expression;
- compilation to efficient code;
- significant reduction in the amount of code to write;
- widespread adoption in scientific computing and engineering.

Simplified historical example:

```fortran
DO 100 I = 1, 10
    X(I) = X(I) * 2
100 CONTINUE
```

FORTRAN is not merely a historical language: its family continues to evolve and remains used in certain domains of scientific computing and simulation.

## 2.5 Lisp: Symbolic computation and functions

Lisp was created by John McCarthy in the late 1950s.

Its contributions are substantial:

- lists as the central structure;
- functions as values;
- recursion;
- symbolic processing;
- representation of code as data structures;
- macros in several dialects.

Example:

```lisp
(defun factorial (n)
  (if (<= n 1)
      1
      (* n (factorial (- n 1)))))
```

The Lisp family includes, among others:

- Common Lisp;
- Scheme;
- Racket;
- Clojure.

## 2.6 COBOL: Programming business processes

COBOL was born in 1959 in the context of administrative and commercial data processing.

Its historical goals:

- readability;
- file and record processing;
- portability across machines;
- expression of business processes.

Its very verbose style is intentional.

```cobol
IF BALANCE > 0
    DISPLAY "ACCOUNT IN CREDIT"
END-IF
```

A significant portion of banking, administrative, and insurance systems long relied on COBOL. This illustrates a central phenomenon in language history: **the lifespan of software can be much longer than that of technological trends**.

## 2.7 ALGOL: The grammar of modern languages

ALGOL 58 and ALGOL 60 profoundly influenced language design.

Major legacies:

- lexical blocks;
- local scope;
- control structures;
- formal syntactic notation;
- influence on Pascal, C, and many descendants.

The BNF notation is closely associated with work around ALGOL.

## 2.8 BASIC: Making programming accessible

BASIC was created in 1964 at Dartmouth to make programming more accessible to students.

It became particularly important with the microcomputers of the 1970s and 1980s.

```basic
10 PRINT "HELLO"
20 GOTO 10
```

BASIC dialects have evolved significantly. Visual Basic, which appeared much later, inherits the name and some concepts but belongs to a radically different context.

# 3. Structured, object-oriented, logic, and functional programming

## 3.1 The software crisis

In the 1960s and 1970s, the growing size of programs revealed the limitations of artisanal methods:

- software delivered late;
- bugs difficult to fix;
- costly maintenance;
- increasing complexity.

A part of language research then sought to make program structure more manageable.

## 3.2 Structured programming

Structured programming promotes:

- sequence;
- selection;
- iteration;
- procedures;
- blocks;
- reduction of unstructured jumps.

### 3.2.1 Pascal

Pascal was designed by Niklaus Wirth around 1970 with a pedagogical and structured programming objective.

It popularized clear writing of control structures:

```pascal
for i := 1 to 10 do
begin
    writeln(i);
end;
```

Descendants like Object Pascal / Delphi would extend its influence.

## 3.3 Simula: The foundations of object-oriented programming

Simula, developed in the 1960s, was designed for simulation.

It introduced essential ideas:

- classes;
- objects;
- inheritance;
- instances.

Object-oriented programming thus first emerged from a need for **modeling**.

## 3.4 Smalltalk: "Everything is an object" as a philosophy

Smalltalk was developed at Xerox PARC in the 1970s.

It pushed the object model very far:

- interactive environment;
- message passing;
- classes;
- system image;
- integrated tools.

Its influence extends beyond its direct usage: graphical interfaces, IDEs, refactoring, and object-oriented design owe much to it.

## 3.5 C and Unix

C was developed in the early 1970s by Dennis Ritchie at Bell Labs, closely tied to Unix.

Its major historical contribution is to offer a balance between:

- low-level control;
- portability;
- efficiency;
- sufficient high-level structures to develop an operating system.

```c
for (int i = 0; i < 10; ++i) {
    printf("%d\n", i);
}
```

C became a reference for:

- operating systems;
- compilers;
- libraries;
- embedded systems;
- low-level interfaces.

It directly or indirectly influenced C++, Objective-C, Java, C#, JavaScript, Go, Rust, and many other languages.

## 3.6 Prolog and Logic Programming

Prolog emerged in the early 1970s.

Rather than describing a procedure, one defines facts and relationships and then poses a question.

```prolog
human(socrates).
mortal(X) :- human(X).
```

The ideas of Prolog remain important for:

- rule-based systems;
- symbolic search;
- constraint solving;
- logical reasoning.

## 3.7 ML and Type Inference

ML was created in the 1970s around work on automated theorem proving.

Its major influence concerns:

- first-class functions;
- algebraic types;
- pattern matching;
- type inference;
- parametric polymorphism.

The ML family would notably influence OCaml, Haskell, F#, Rust, and many modern type systems.

## 3.8 Ada: Reliability and Large Systems

Ada was developed in the late 1970s and early 1980s at the request of the U.S. Department of Defense.

The language emphasizes:

- strong typing;
- modularity;
- concurrency;
- reliability;
- embedded and critical systems.

Ada and its subset SPARK remain relevant in contexts where verification and safety are prioritized.

# 4. The Explosion of General-Purpose Languages: 1980-2000

## 4.1 C++: Abstraction Without Sacrificing Performance

Bjarne Stroustrup developed "C with Classes," which became C++ in the 1980s.

Goal: to add higher-level abstractions to the C world without sacrificing resource control and performance.

C++ later evolved into a multi-paradigm language incorporating:

- generic programming;
- templates;
- RAII;
- metaprogramming;
- lambdas;
- concepts;
- ranges;
- concurrency.

See [[C++]].

## 4.2 Objective-C

Objective-C combines C with a message-passing model inspired by Smalltalk.

It played a major role in the NeXT ecosystem and later Apple, before Swift became the preferred language for new Apple development.

## 4.3 Perl: The Unix 1990s Glue Language

Perl was created by Larry Wall in 1987.

It historically excelled at:

- text processing;
- system administration;
- scripts;
- CGI;
- regular expressions.

It popularized a highly pragmatic programming culture and an extensive module ecosystem via CPAN.

## 4.4 Haskell: A Laboratory Become a Reference Language

Haskell emerged in 1990 as a standardized lazy functional language for research and education.

Key features:

- pure functions;
- lazy evaluation;
- algebraic types;
- type classes;
- monads for structuring effects.

Its influence on modern type systems and functional programming is considerable.

## 4.5 Python: Readability and General-Purpose Language

Python was created by Guido van Rossum in the early 1990s, with a public release in 1991.

Principles contributing to its success:

- readable syntax;
- batteries included;
- multi-paradigm model;
- interactivity;
- easy extension with native libraries;
- very large community and ecosystem.

Python became central to:

- automation;
- web;
- data science;
- scientific computing;
- AI and machine learning;
- education.

See [[Python]], [[Numpy]], [[Pandas]], [[Pytorch]].

## 4.6 Visual Basic

Visual Basic was launched by Microsoft in the early 1990s.

Its visual environment and event-driven model make Windows interface development accessible to a very large number of developers.

Its historical significance illustrates that the success of a language also depends strongly on its **development environment**.

## 4.7 Lua: A Small Embeddable Language

Lua was created in Brazil in the early 1990s.

It prioritizes:

- simplicity;
- small size;
- ease of integration into an application;
- tables as the central structure.

It became very popular as an embedded language in:

- video games;
- software;
- equipment;
- configuration systems.

## 4.8 Java: Bytecode, JVM, and Portability

Java was publicly announced in 1995 by Sun Microsystems.

Its historical slogan "Write Once, Run Anywhere" is based on:

```mermaid
flowchart LR
    A[Source Java] --> B[javac]
    B --> C[Bytecode JVM]
    C --> D[JVM Linux]
    C --> E[JVM Windows]
    C --> F[JVM macOS]
```

The JVM provides:

- bytecode portability;
- garbage collection;
- bytecode verification;
- JIT;
- a common runtime for multiple languages.

Java became indispensable for enterprise applications and played a major historical role in Android.

> [!note]
> The garbage collector reduces many memory management errors, but does not eliminate all forms of resource or logical memory leaks.

## 4.9 JavaScript: The Web Becomes Programmable

JavaScript was created in 1995 by Brendan Eich at Netscape.

The language was later standardized under the name **ECMAScript** by Ecma International.

Historical evolution:

1. simple scripts in web pages;
2. DOM and DHTML;
3. Ajax;
4. fast JIT engines;
5. Node.js on the server side;
6. ECMAScript modules;
7. full applications in browser, server, desktop, and edge.

JavaScript is therefore not a language that "emerged in the 2020s": it has been at the heart of the Web since 1995.

See [[Javascript]].

## 4.10 PHP: Democratizing Dynamic Web

PHP also emerged in the mid-1990s.

It allows easy integration of server-side processing into web pages.

Its ease of deployment on shared hosting and the LAMP ecosystem played a major role in its adoption.

## 4.11 Ruby: Object-Oriented, Expressiveness, and Productivity

Yukihiro Matsumoto began Ruby in 1993; a first public version was released in Japan in 1995.

Ruby aims to combine:

- object-oriented model;
- expressiveness;
- inspiration from Smalltalk, Lisp, and Perl;
- developer enjoyment.

Ruby on Rails, which appeared in the 2000s, later had a significant impact on the design of modern web frameworks.

## 4.12 OCaml

OCaml emerged in the ML family in the 1990s.

It combines:

- functional programming;
- algebraic types;
- type inference;
- modules;
- imperative and object-oriented programming.

It became important in compilers, static analysis, formal tools, and some industrial systems.

# 5. Languages of the 21st Century: 2000-2015

## 5.1 C# and .NET

C# emerged in the early 2000s with the .NET platform.

Like Java, C# benefits from a managed runtime: the CLR.

Over time, C# has adopted many ideas from functional programming and language research:

- generics;
- lambdas;
- LINQ;
- async/await;
- pattern matching;
- records.

## 5.2 Scala

Scala was publicly released in the early 2000s and targets the JVM.

It aims to merge object-oriented and functional programming.

It has strongly influenced modern JVM usage and plays an important role in distributed processing tools like Apache Spark.

## 5.3 Clojure

Clojure was introduced in 2007.

It is a modern Lisp designed primarily for the JVM.

It emphasizes:

- immutable data;
- functions;
- persistent structures;
- explicit state management;
- concurrency.

## 5.4 Go

Go was developed at Google starting in 2007 by Robert Griesemer, Rob Pike, and Ken Thompson. The project was released as open source in November 2009, and Go 1 was released in March 2012.

Goals:

- simplicity;
- fast compilation;
- native binary;
- garbage collector;
- built-in concurrency;
- consistent standard tooling.

Example:

```go
go process(job)
```

**Goroutines** and **channels** make concurrency particularly visible in the language.

Go becomes very important for:

- cloud;
- infrastructure;
- networking;
- CLI tools;
- distributed platforms.

## 5.5 Rust

Rust was born at Mozilla starting from the work of Graydon Hoare and reached version 1.0 in May 2015.

Its central goal is to bring together:

- performance close to C/C++;
- low-level control;
- memory safety;
- safe concurrency;
- zero-cost abstractions.

The key mechanism is **ownership** associated with borrowing and lifetimes.

```rust
fn length(value: &String) -> usize {
    value.len()
}
```

Rust marks an important evolution: part of the errors traditionally detected at runtime or by external analysis is transformed into constraints verified by the compiler.

## 5.6 Elixir and the Continuity of Erlang

Elixir was created by José Valim in the early 2010s and runs on Erlang's BEAM VM.

It combines:

- functional programming;
- immutability;
- actor model;
- fault tolerance;
- supervision;
- massive concurrency.

It shows that a virtual machine designed in the 1980s can remain extremely relevant when it solves a fundamental problem: building resilient distributed systems.

## 5.7 Dart

Dart was introduced by Google in 2011.

It is now particularly associated with Flutter for creating multi-platform interfaces.

The Dart case illustrates the close relationship between a language and its **leading framework**.

## 5.8 Kotlin

Kotlin development began at JetBrains in 2010 and the project was publicly presented in 2011. The stable 1.0 version was released in 2016.

Kotlin combines:

- static typing;
- interoperability with Java;
- null safety;
- higher-order functions;
- coroutines;
- multiplatform programming.

Google announced official support for Android in 2017 and later presented it as the preferred language for new Android projects in 2019.

## 5.9 TypeScript

TypeScript was unveiled by Microsoft on October 1, 2012, and reached version 1.0 in 2014.

It adds to JavaScript:

- optional static types;
- inference;
- interfaces and structural types;
- powerful tooling;
- compilation to JavaScript.

```typescript
function total(values: number[]): number {
    return values.reduce((a, b) => a + b, 0);
}
```

TypeScript does not replace the JavaScript runtime: its type system largely disappears during compilation.

## 5.10 Julia

Julia was made public at the beginning of the 2010s.

It particularly targets:

- scientific computing;
- numerical computing;
- statistics;
- high performance;
- interactive programming.

Its design relies notably on **multiple dispatch**.

## 5.11 Swift

Swift was introduced by Apple in 2014 and became open source in December 2015.

It gradually replaces Objective-C for new Apple development.

Goals:

- enhanced security;
- modern syntax;
- performance;
- interoperability with Apple ecosystem libraries;
- modern tools.

# 6. From 2015 to 2026: Safety, Types, Concurrency, and Portability

## 6.1 A Period of Consolidation Rather Than a Complete Breakthrough

Since the mid-2010s, the history of programming languages has been less dominated by a single new paradigm than by the combination of several trends:

- memory safety;
- more expressive type systems;
- structured concurrency;
- asynchronicity;
- portability;
- WebAssembly;
- multi-target compilation;
- integrated tooling;
- dependency management;
- reproducibility;
- software supply chain security.

## 6.2 Memory Safety Becomes a Top Priority

A large part of historical software system vulnerabilities comes from errors such as:

- use-after-free;
- double free;
- buffer overflow;
- invalid pointers;
- data races.

Responses differ by language:

| Approach | Examples |
|---|---|
| garbage collector | Java, C#, Go |
| ownership / borrow checking | Rust |
| runtime checks | Swift, Kotlin as needed |
| manual management + tools | C, C++ |

The trend does not imply the disappearance of C/C++, but increases pressure to use memory-safe languages where context allows.

## 6.3 Languages Become Multi-Paradigm

The strict separation between imperative, object-oriented, and functional paradigms is diminishing.

Examples:

- Java has lambdas and streams;
- C++ has lambdas, ranges, and concepts;
- Python has comprehensions, generators, and first-class functions;
- Kotlin and Swift blend object-oriented and functional;
- Rust combines imperative programming, traits, pattern matching, and algebraic types.

## 6.4 Types Gain Expressiveness

Modern languages increasingly adopt:

- sum types / rich enums;
- generics;
- traits / interfaces;
- pattern matching;
- null safety;
- optional types;
- inference;
- progressive annotations.

Example Rust:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Example TypeScript:

```typescript
type State =
    | { kind: "loading" }
    | { kind: "ready"; value: string }
    | { kind: "error"; message: string };
```

## 6.5 `async` / `await` Becomes Common

Asynchronicity was long expressed using callbacks, events, or explicit futures.

The `async` / `await` syntax is becoming widespread across many ecosystems:

- C#;
- JavaScript / TypeScript;
- Python;
- Rust;
- Swift;
- Kotlin with its own coroutine abstractions.

This convergence shows that an idea can cross multiple language families when it solves a shared problem.

## 6.6 WebAssembly: A Portable Target

WebAssembly, or Wasm, became a W3C recommendation in December 2019.

It is a low-level, portable, and compact instruction format designed for efficient execution.

It can be produced from languages such as:

- C;
- C++;
- Rust;
- Go depending on toolchain;
- Kotlin/Wasm;
- various experimental languages.

```mermaid
flowchart LR
    A[Rust] --> W[WebAssembly]
    B[C/C++] --> W
    C[Kotlin] --> W
    W --> D[Navigateur]
    W --> E[Runtime serveur]
    W --> F[Edge / plugin sandboxé]
```

> [!important]
> WebAssembly is not a general replacement for JavaScript. On the Web, the two technologies are often complementary.

## 6.7 Runtimes Become Platforms

An important idea from recent times is that a language is no longer defined solely by its syntax.

Major ecosystems:

- JVM: Java, Kotlin, Scala, Clojure;
- .NET CLR: C#, F#, Visual Basic .NET;
- BEAM: Erlang, Elixir;
- JavaScript runtimes: browsers, Node.js, Deno, Bun;
- LLVM: compilation infrastructure used by many languages;
- WebAssembly runtimes: browser and non-browser.

The runtime can be almost as determining as the language itself.

## 6.8 Zig and New System Languages

Zig emerged in the second half of the 2010s as a systems language emphasizing:

- explicit simplicity;
- allocation control;
- cross-compilation;
- C interoperability;
- no mandatory garbage collector.

It illustrates a trend: revisiting the C/C++ domain with different design choices.

> [!note]
> Recent or pre-1.0 languages should be evaluated not only based on their features but also on the stability of their specification, ecosystem, and tools.

## 6.9 DSLs Return to the Forefront

A **Domain-Specific Language** is designed for a specific domain.

Examples:

- SQL for relational data;
- CUDA C++ and GPU kernel languages;
- shader languages;
- Terraform HCL for infrastructure;
- query languages;
- configuration languages;
- embedded DSLs in Python or Rust.

In the era of AI and accelerated computing, many innovations pass through specialized DSLs rather than new general-purpose languages.

# 7. Domain-Specific Languages

## 7.1 The Web

The Web relies on multiple layers:

| Layer | Primary Technology |
|---|---|
| structure | HTML |
| style | CSS |
| browser programming | JavaScript |
| tool-assisted type checking | TypeScript |
| portable native code | WebAssembly |
| server | numerous languages: JavaScript, Python, Java, Go, Rust, PHP, Ruby, C#, etc. |

HTML and CSS are essential to the Web but should not be confused with general-purpose programming languages.

## 7.2 Data and Statistics

### R

R is specialized in:

- statistics;
- data exploration;
- visualization;
- research.

### Python

Python became a platform for scientific computing thanks to libraries such as these.

- NumPy;
- pandas;
- SciPy;
- scikit-learn;
- PyTorch;
- Jupyter.

See [[Data Mining en Python]], [[Numpy]], [[Pandas]], [[Pytorch]].

### Julia

Julia aims to reduce the historical trade-off between simple interactive language and high-performance compiled language.

## 7.3 Artificial Intelligence

The history of AI is linked to several families:

- Lisp for symbolic AI;
- Prolog for logical reasoning;
- C/C++ for high-performance engines;
- Python as the dominant orchestration language for many modern frameworks;
- CUDA and specialized DSLs for GPU computing.

> [!important]
> The success of Python in AI does not mean all computations are executed in pure Python. A large part of the intensive work is performed by native libraries, compilers, GPU kernels, or specialized runtimes.

See [[LLM]], [[Les transformers]], [[RAG]], [[Pytorch]].

## 7.4 Scientific Computing

FORTRAN, C, C++, MATLAB, Python, and Julia coexist.

The choice depends on:

- existing libraries;
- performance;
- cost of rewriting;
- scientific validation;
- interoperability capability;
- ease of prototyping.

## 7.5 Embedded

C and C++ remain dominant, but other languages are gaining ground:

- Rust;
- Ada/SPARK;
- MicroPython in certain contexts;
- DSLs and environments specific to microcontrollers.

Constraints differ from desktop:

- limited memory;
- real-time;
- power consumption;
- possible absence of an operating system;
- certification.

## 7.6 Cloud and Distributed Systems

Common languages:

- Go;
- Java;
- Kotlin;
- C#;
- Rust;
- Python;
- JavaScript / TypeScript;
- Erlang / Elixir.

Here, the networking ecosystem, observability, concurrency, and deployment ease may weigh more than syntax.

## 7.7 Mobile

The recent history of mobile has been dominated by:

- Java then Kotlin on Android;
- Objective-C then Swift at Apple;
- Dart with Flutter;
- JavaScript / TypeScript with multiple cross-platform frameworks.

# 8. Standards, Runtimes, Compilers, and Ecosystems

## 8.1 A Language Can Have Multiple Implementations

Examples:

### Python

- CPython;
- PyPy;
- MicroPython;
- other specialized implementations.

### JavaScript

- V8;
- SpiderMonkey;
- JavaScriptCore.

### C/C++

- GCC;
- Clang/LLVM;
- MSVC.

Therefore, a language and its implementation should not be confused.

## 8.2 Standardization

Languages are governed in different ways.

### International Standards

C and C++ are standardized by ISO.

### Ecma

ECMAScript, the standard base of JavaScript, is maintained by TC39 within Ecma International.

C# also has a standardized specification by Ecma and ISO for certain versions.

### Community Governance

Python evolves via PEPs.

Rust uses an RFC process and governance teams.

Go uses proposals, discussions, and particularly strict compatibility processes around Go 1.

Kotlin, Swift, or TypeScript each have their own processes and design teams.

## 8.3 Why Governance Matters

Before adopting a language, one should consider:

- who decides its evolution;
- version stability;
- compatibility policy;
- specification availability;
- licenses;
- diversity of contributors;
- potential dependency on a single company.

## 8.4 The Role of Package Managers

Modern ecosystems almost always pair a language with a package manager:

| Ecosystem | Common Manager / Repository |
|---|---|
| Python | pip / PyPI |
| JavaScript | npm / npm registry |
| Rust | Cargo / crates.io |
| Go | Go modules |
| Java | Maven / Gradle and Maven repositories |
| C# | NuGet |
| Swift | Swift Package Manager |
| Dart | pub |

Package managers have become a central part of the language experience.

## 8.5 Tooling and LSP

The **Language Server Protocol** separates language intelligence from the editor.

Functions:

- autocompletion;
- navigation;
- diagnostics;
- refactoring;
- documentation;
- symbols.

This evolution reduces the importance of choosing a specific IDE and enables multi-editor tooling.

See [[Visual studio code]].

## 8.6 LLVM

LLVM is a compilation infrastructure used by many languages.

Conceptual diagram:

```mermaid
flowchart LR
    A[Frontend Clang] --> I[LLVM IR]
    B[Frontend Rust] --> I
    C[Frontend Swift] --> I
    I --> O[Optimisations]
    O --> X[x86-64]
    O --> Y[ARM64]
    O --> Z[autres cibles]
```

The benefit is to share:

- optimizations;
- code generation;
- architecture support;
- debugging tools.

## 8.7 Backward Compatibility

A widely deployed language must balance:

- fixing historical errors;
- introducing new features;
- not breaking millions of existing lines of code.

Java, JavaScript, C++, Python, or Go adopt different strategies.

Python 2 → Python 3 shows the potential cost of a major break.

Go, on the other hand, strongly emphasizes backward compatibility within the Go 1 family.

# 9. Choosing a Language

## 9.1 There Is No Universal Best Language

The right choice depends on the problem.

A meaningful comparison must integrate multiple dimensions.

## 9.2 Technical Criteria

### Performance

Questions:

- latency?
- throughput?
- startup time?
- memory consumption?
- binary size?

### Safety

- memory safety;
- null safety;
- type system;
- concurrency;
- sandboxing;
- maturity of libraries.

### Real-time

A garbage collector may be perfectly acceptable for a web server but problematic for some strict real-time systems.

### Portability

- browser;
- Linux;
- Windows;
- macOS;
- mobile;
- microcontroller;
- WebAssembly.

## 9.3 Human Criteria

- team skills;
- readability;
- ease of hiring;
- documentation;
- tools;
- development speed;
- ease of code review.

## 9.4 Ecosystem Criteria

A great language without suitable libraries may be a poor choice.

Evaluate:

- libraries;
- frameworks;
- quality of dependencies;
- maintenance;
- security;
- license;
- maturity of tools.

## 9.5 Decision Matrix

Example:

| Criterion | Weight | Python | Go | Rust |
|---|---:|---:|---:|---:|
| rapid prototyping | 5 | 5 | 4 | 2 |
| native performance | 4 | 2 | 4 | 5 |
| memory safety | 5 | 4 | 4 | 5 |
| ML ecosystem | 5 | 5 | 2 | 2 |
| self-contained binary | 3 | 2 | 5 | 5 |
| learning curve | 3 | 5 | 4 | 2 |

This table is not an absolute truth: it must be adapted to the project.

# 10. Current and Future Trends in Languages

## 10.1 Memory Safety as a Requirement

One of the strongest trends is the pursuit of languages that prevent more errors by design.

This favors:

- Rust;
- Swift in certain domains;
- managed languages;
- analysis tools and safe subsets for C/C++;
- research into new systems languages.

## 10.2 Richer Typing Without Sacrificing Usability

Users want simultaneously:

- type inference;
- excellent IDE;
- early error detection;
- concise syntax.

It is an important engine behind TypeScript, Kotlin, Swift, Rust, and recent evolutions of many programming languages.

## 10.3 Structured Concurrency

Simply creating threads or asynchronous tasks is not enough.

Languages and libraries aim to better structure:

- task lifetimes;
- cancellation;
- error propagation;
- supervision.

These ideas appear in different ecosystems in various forms.

## 10.4 WebAssembly Outside the Browser

Wasm is also used as a target for:

- plugins;
- sandboxes;
- edge computing;
- portable components;
- server environments.

The portability of components could become as important as source code portability.

## 10.5 Generative AI and Programming

LLMs mainly change **how languages are used**, not the necessity of languages themselves.

Probable impacts:

- code generation;
- language migration;
- documentation;
- testing;
- refactoring;
- code analysis;
- faster DSL creation.

However, automatic generation also reinforces the importance of:

- strict compilers;
- type systems;
- linters;
- tests;
- static analysis;
- formal properties;
- sandboxing.

> [!important]
> Code plausible generated by AI is not necessarily correct code. Language tools remain the essential safety net.

## 10.6 Quantum Programming

Quantum programming remains a specialized and rapidly evolving field.

Examples of environments:

- Q#;
- Qiskit via Python;
- Cirq via Python;
- specialized quantum languages and IR.

The programming model differs significantly from classical architectures:

- qubits;
- superposition;
- entanglement;
- circuits;
- measurement.

It is premature to speak of a universal quantum language comparable to C or Python.

## 10.7 Verification and Proof-Assisted Languages

The boundaries between programming languages and proof assistants are converging in certain domains.

Examples:

- Coq / Rocq;
- Lean;
- Agda;
- Dafny;
- F*.

These tools allow expressing and verifying stronger mathematical properties than ordinary tests.

## 10.8 Specialized Languages for Accelerators

The rise of GPUs, TPUs, NPUs, and other accelerators promotes:

- CUDA;
- shader languages;
- kernel DSLs;
- tensor compilers;
- specialized IR.

An increasing part of innovation no longer consists in creating general-purpose languages, but in creating a layer tailored to a specific computational architecture.

## 10.9 The Future Will Likely Be Polyglot

A modern application can combine:

- TypeScript in the frontend;
- Go or Java in services;
- Python for AI;
- Rust for a sensitive component;
- SQL for data;
- WebAssembly for an isolated plugin.

Therefore, the modern developer must understand **transferable concepts** between languages more than memorizing a single syntax.

# 11. Practical Work

## Lab 1 — Build a Historical Timeline

Create a timeline containing at least:

- FORTRAN;
- Lisp;
- COBOL;
- ALGOL;
- C;
- Smalltalk;
- C++;
- Haskell;
- Python;
- Java;
- JavaScript;
- Ruby;
- C#;
- Go;
- Rust;
- TypeScript;
- Kotlin;
- Swift;
- WebAssembly.

For each, indicate:

1. year or period of appearance;
2. creator or organization;
3. main problem addressed;
4. notable influence.

## Lab 2 — Same Algorithm, Four Paradigms

Implement or describe a search in a collection in four styles:

- imperative;
- functional;
- object-oriented;
- logic.

Compare:

- readability;
- amount of mutable state;
- abstraction;
- ease of testing.

## Lab 3 — Compilation and Interpretation

Study:

- C with GCC or Clang;
- Python with CPython;
- Java with `javac` and the JVM;
- JavaScript with Node.js.

Identify for each case:

- source;
- intermediate representation;
- runtime;
- when machine code is produced.

## Lab 4 — Comparing Type Systems

Compare the same data model in:

- Python;
- TypeScript;
- Rust;
- Haskell or Kotlin.

Analyze:

- inference;
- nullability;
- unions/enums;
- generics;
- errors detected before execution.

## Lab 5 — Exploring a Language Family

Choose a family:

- Lisp;
- ML;
- C;
- JVM;
- .NET;
- BEAM.

Build a documented influence tree.

> [!warning]
> Do not confuse "influence" with "direct lineage." Each arrow must be justified by a source.

## Lab 6 — History of a Feature

Choose an idea and trace its evolution:

- garbage collection;
- objects;
- generics;
- lambdas;
- pattern matching;
- async/await;
- ownership;
- modules.

Example:

```text
Lisp → fonctions de première classe
    ↓
ML / Haskell → programmation fonctionnelle typée
    ↓
JavaScript / Python / C# / Java / C++ → adoption de lambdas et fonctions d'ordre supérieur
```

## Lab 7 — WebAssembly

Compile a simple program to WebAssembly from a language supported by the chosen toolchain.

Observe:

- `.wasm` file;
- size;
- imports/exports;
- runtime environment;
- differences between source and target.

## Lab 8 — Study of a Discontinued or Marginal Language

Choose an old or currently minor language:

- ALGOL;
- Pascal;
- Smalltalk;
- Ada;
- Perl;
- Prolog.

Answer:

1. Why was it created?
2. What ideas did it introduce?
3. Why did its usage decline or become specialized?
4. Which ideas survived elsewhere?

## Lab 9 — Language Choice

For each project, propose a language and justify:

1. critical microcontroller;
2. high-traffic Web API;
3. ML prototype;
4. Android application;
5. high-performance file processing engine;
6. distributed CLI tool packaged as a binary;
7. complex Web frontend.

There is no single correct answer: evaluation focuses on the argumentation.

## Lab 10 — Historical Audit of a Repository

Choose an old open source project and examine its history:

- initial language;
- possible migrations;
- language versions;
- frameworks;
- build tools;
- compatibility;
- language-related technical debt.

# 12. Final Project

## 12.1 Objective

Produce a historical and technical study of a language or language family.

## 12.2 Possible Topics

- From C to Rust: evolution of systems programming;
- Lisp, Scheme, Clojure: continuity of a family;
- Smalltalk → Objective-C → Swift: objects and the Apple ecosystem;
- Java → Scala/Kotlin/Clojure: the JVM as a platform;
- Erlang → Elixir: resilience and concurrency;
- JavaScript → TypeScript: evolution of large-scale web development;
- ML → OCaml/F#/Rust: inheritance of algebraic types;
- FORTRAN → Python/Julia: evolution of scientific computing;
- From native code to WebAssembly;
- history of quantum programming languages.

## 12.3 Deliverables

The project must include:

1. historical context;
2. timeline;
3. initial motivations;
4. major technical concepts;
5. comparisons with at least two other languages;
6. evolution of runtime and tools;
7. current ecosystem status;
8. limitations;
9. legacy;
10. bibliography.

## 12.4 Evaluation Criteria

| Criterion | Suggested weighting |
|---|---:|
| historical accuracy | 25% |
| technical understanding | 25% |
| quality of sources | 15% |
| ability to compare | 15% |
| clarity of presentation | 10% |
| critical perspective | 10% |

# 13. Chronological References

The following dates serve as reference points. Depending on the language, distinguish between: project start, public announcement, first version, version 1.0, and standardization.

| Period / year | Language / technology | Milestone |
|---|---|---|
| 1957 | FORTRAN | release of the first FORTRAN compiler |
| 1958 | Lisp | first published work around Lisp |
| 1959 | COBOL | initial design |
| 1960 | ALGOL 60 | reference structured language |
| 1964 | BASIC | created at Dartmouth |
| 1960s | Simula | classes and objects |
| 1970 | Pascal | structured programming and education |
| 1972 | C | developed at Bell Labs |
| 1972 | Prolog | logic programming |
| 1970s | Smalltalk | full object-oriented environment |
| 1970s | ML | type inference and typed functional programming |
| 1983 | C++ | name C++ adopted during development |
| 1987 | Perl | first public version |
| 1990 | Haskell | first specification |
| 1991 | Python | first public version |
| 1991 | Visual Basic | first version |
| 1993 | Lua | language created |
| 1995 | Java | public launch |
| 1995 | JavaScript | created at Netscape |
| 1995 | PHP | first public versions |
| 1995 | Ruby | first public release |
| 1996 | OCaml | first OCaml version |
| 2000 | C# | public announcement around .NET |
| 2004 | Scala | first public version |
| 2007 | Clojure | first public version |
| 2009 | Go | open source publication |
| 2010 | Rust | project made public |
| 2011 | Elixir | first public versions |
| 2011 | Dart | public presentation |
| 2011 | Kotlin | public presentation |
| 2012 | Go 1 | first stable Go 1-compatible version |
| 2012 | TypeScript | first public presentation |
| 2012 | Julia | public announcement |
| 2014 | Swift | presentation by Apple |
| 2014 | TypeScript 1.0 | first 1.0 version |
| 2015 | Rust 1.0 | first stable version |
| 2015 | Swift open source | source code published |
| 2016 | Kotlin 1.0 | first stable version |
| 2019 | WebAssembly | W3C 1.0 recommendation |

> [!note]
> Historical dates must always be accompanied by the nature of the milestone: creation, publication, stable version, or standardization.

# 14. What to Remember

The history of programming languages reveals several constants.

## 14.1 Ideas Survive Better Than Languages

Smalltalk influenced generations of tools and languages even though few new projects are written in Smalltalk.

ML influences modern type systems without all developers having used ML.

Lisp remains a major source of ideas around functions, macros, and code representation.

## 14.2 Execution Context is Determining

Java owes much of its history to the JVM.

C is inseparable from Unix.

JavaScript is inseparable from the browser.

Elixir benefits from BEAM.

TypeScript benefits from the JavaScript ecosystem.

Dart benefits significantly from Flutter.

## 14.3 Ecosystem Matters as Much as Syntax

Success also depends on:

- libraries;
- documentation;
- tools;
- package manager;
- community;
- compatibility;
- available platforms.

## 14.4 Trade-offs Change with Hardware

A reasonable choice in 1970 may no longer be valid in 2026, and vice versa.

Hardware evolution directly influences language design:

- more abundant memory → managed runtimes;
- multicore → concurrency;
- GPU → DSLs and massively parallel computation;
- edge → lightweight binaries and fast startup;
- security → memory safety and sandboxing.

## 14.5 Understanding Concepts is More Sustainable Than Memorizing Syntax

A developer capable of recognizing:

- mutation;
- closures;
- algebraic types;
- garbage collection;
- ownership;
- pattern matching;
- message-passing concurrency;
- JIT compilation;
- bytecode;
- ABI;
- modules;

can learn a new language much more quickly.

# 15. Sources and Resources

Institutional sources and reference documentation used for historical and technical milestones:

- Python — history of the software: <https://docs.python.org/3/license.html>
- Rust — announcement of Rust 1.0: <https://blog.rust-lang.org/2015/05/15/Rust-1.0/>
- Go — history leading to Go 1: <https://go.dev/blog/toward-go2>
- Go 1: <https://go.dev/blog/go1>
- TypeScript — ten years of TypeScript: <https://devblogs.microsoft.com/typescript/ten-years-of-typescript/>
- TypeScript 1.0: <https://devblogs.microsoft.com/typescript/announcing-typescript-1-0/>
- Kotlin — FAQ and history: <https://kotlinlang.org/docs/faq.html>
- Swift — project and open source: <https://www.swift.org/about/>
- Ruby — official FAQ and history: <https://www.ruby-lang.org/en/documentation/faq/1/>
- ECMAScript: <https://tc39.es/ecma262/>
- WebAssembly Core Specification: <https://www.w3.org/TR/wasm-core-1/>
- WebAssembly, W3C recommendation: <https://www.w3.org/press-releases/2019/wasm/>

To delve deeper into the academic history of programming languages, also search for the proceedings of the **HOPL — History of Programming Languages** conferences by the ACM.
