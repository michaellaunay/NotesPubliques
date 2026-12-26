---
schema_version: 1
uid: 01M02EX5BRSJWN534MF6S8SA0X
titre: Logic
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- logique
- informatique-theorique
resume: 'Comprehensive course in logic applied to computer science: propositional and first-order logic, proof methods, SAT/SMT, temporal and modal logic, fuzzy logic, logic programming, formal verification and proof assistants.'
niveau: intermediaire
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
uid_source: 01M02EX5BRSK0FWK4QAD4RXRFB
empreinte_source: d7fba5c7c9cc9dc7437dbcb22a50e83b
---
# Logic

> [!abstract] Objective
> Acquire the logic that computer scientists use every day: propositions, connectives and truth tables, predicates and quantifiers, reasoning and proofs, logic and programming (SQL, Python, Prolog), proof assistants (Lean 4), and the limits (undecidability, incompleteness) that bound what machines can prove.

See also: [[Systèmes numériques]], [[Bases de données relationnelles]], [[Python]], [[Histoire des langages de programmation]], [[LLM]].

Logic studies valid forms of reasoning. In computer science, it is not only used to "reason correctly": it provides a mathematical language to specify programs, express constraints, verify systems, query data, build circuits, automate proofs, and formalize the behavior of agents.

This course starts from propositional logic and progresses to modern formal verification tools.

> [!important]
> Three levels must always be distinguished:
>
> 1. **syntax**: which expressions are well-formed;
> 2. **semantics**: what these expressions mean in a model;
> 3. **proof**: how to formally derive a conclusion from premises.

---

# Table of Contents

1. Foundations of Logic
2. Propositional Logic
3. Truth Tables and Equivalences
4. Normal Forms CNF and DNF
5. Deduction and Proof Methods
6. First-Order Predicate Logic
7. Set Theory, Relations, and Functions
8. Induction and Recursion
9. Boolean Algebra and Digital Computing
10. SAT: Propositional Satisfiability
11. SMT: Satisfiability Modulo Theories
12. Logic Programming: Horn Clauses, Prolog, and Datalog
13. Logic and Databases
14. Hoare Logic and Program Verification
15. Modal Logic
16. Temporal Logics LTL and CTL
17. Model Checking
18. Intuitionistic Logic and Curry-Howard Correspondence
19. Proof Assistants
20. Fuzzy Logic
21. Multi-valued, Probabilistic, and Paraconsistent Logics
22. Description Logics and the Semantic Web
23. Epistemic, Deontic, and Dynamic Logics
24. Logic and Artificial Intelligence
25. Limits of Formalization
26. Informal Logic and Reasoning Errors
27. Practical Method for Logical Modeling
28. Practical Exercises
29. Final Project
30. Checklist, Glossary, and References

---

# 1. Foundations of Logic

## 1.1 Proposition, Argument, and Inference

A **proposition** is a statement to which a truth value can be assigned in a given context.

Examples:

- "2 is even";
- "the server responds";
- "the user has the administrator role".

These are not propositions:

- a question: "does the server respond?";
- an imperative: "restart the server";
- an expression containing a free variable without context: "x > 3".

An **argument** consists of premises and a conclusion.

```text
P1 : Tous les humains sont mortels.
P2 : Socrate est humain.
C  : Socrate est mortel.
```

An **inference** is the process of moving from premises to a conclusion.

## 1.2 Truth and Validity

It is important to distinguish:

- the **truth** of a proposition;
- the **validity** of a reasoning.

An argument is valid when, **if its premises are true, its conclusion cannot be false**.

An argument can therefore be formally valid even if its premises are false.

```text
Tous les poissons savent programmer.
Nemo est un poisson.
Donc Nemo sait programmer.
```

The logical form is valid; the first premise is false.

## 1.3 Syntax, Semantics, and Proof Theory

### Syntax

Syntax defines:

- the allowed symbols;
- the rules for constructing well-formed formulas.

### Semantics

Semantics associates meaning with formulas.

In propositional logic, this mainly involves assigning `true` or `false` to propositional variables.

### Proof Theory

Proof theory defines the formal rules allowed for transforming premises into conclusions.

Example:

```text
P
P → Q
─────
Q
```

This is the **modus ponens**.

## 1.4 Object language and metalanguage

The **object language** is the logic we are studying.

Example:

```text
P ∧ Q
```

The **metalanguage** is the language we use to talk about this logic.

Example:

> "The formula `P ∧ Q` is true when `P` and `Q` are both true."

This distinction becomes important in mathematical logic and language theory.

## 1.5 Semantic consequence

We write:

```text
Γ ⊨ φ
```

to mean:

> in every model where all formulas in Γ are true, φ is also true.

We write:

```text
Γ ⊢ φ
```

to indicate that `φ` is **formally derivable** from `Γ` in a given proof system.

These two relations are not identical by definition:

- `⊨` pertains to semantics;
- `⊢` pertains to formal proof.

Two fundamental properties of a logical calculus are:

- **soundness** (*soundness*): `Γ ⊢ φ` implies `Γ ⊨ φ`;
- **completeness** (*completeness*): `Γ ⊨ φ` implies `Γ ⊢ φ`.

---

# 2. Propositional logic

## 2.1 Propositional variables

We will typically use:

```text
P, Q, R, ...
```

Each variable takes the value:

```text
Vrai
```

or:

```text
Faux
```

We also denote them as:

```text
1 / 0
⊤ / ⊥
T / F
```

## 2.2 Basic connectives

### Negation

```text
¬P
```

means "not P".

| P | ¬P |
|---|---|
| T | F |
| F | T |

### Conjunction

```text
P ∧ Q
```

means "P and Q".

| P | Q | P ∧ Q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

### Inclusive disjunction

```text
P ∨ Q
```

means "P or Q, possibly both".

| P | Q | P ∨ Q |
|---|---|---|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

### Exclusive or

```text
P ⊕ Q
```

is true when **exactly one** of the two propositions is true.

| P | Q | P ⊕ Q |
|---|---|---|
| T | T | F |
| T | F | T |
| F | T | T |
| F | F | F |

### Implication

```text
P → Q
```

is read:

> if P, then Q.

It is false only when `P` is true and `Q` is false.

| P | Q | P → Q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

This sometimes surprises: in classical logic, an implication with a false antecedent is true.

### Equivalence

```text
P ↔ Q
```

is true when `P` and `Q` have the same truth value.

| P | Q | P ↔ Q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

## 2.3 Operator precedence

A common convention is:

1. `¬`;
2. `∧`;
3. `∨`;
4. `→`;
5. `↔`.

However, it is preferable to explicitly use parentheses when a formula becomes complex.

## 2.4 Syntax tree

For:

```text
(P ∧ Q) → ¬R
```

we can represent the structure as:

```text
        →
       / \
      ∧   ¬
     / \   \
    P   Q   R
```

The syntax tree allows us to distinguish the structure of the expression from its simple textual representation.

---

# 3. Truth tables and equivalences

## 3.1 Constructing a complete truth table

For two variables, we need:

```text
2² = 4
```

rows.

For `n` variables:

```text
2ⁿ
```

possible valuations.

Example for:

```text
(P ∧ Q) → P
```

| P | Q | P ∧ Q | (P ∧ Q) → P |
|---|---|---|---|
| T | T | T | T |
| T | F | F | T |
| F | T | F | T |
| F | F | F | T |

The formula is always true: it is a tautology.

## 3.2 Tautology

A **tautology** is true for all valuations.

Example:

```text
P ∨ ¬P
```

## 3.3 Contradiction

A **contradiction** is false for all valuations.

```text
P ∧ ¬P
```

## 3.4 Contingency

A **contingency** is true in some valuations and false in others.

```text
P ∧ Q
```

## 3.5 Satisfiability

A formula is **satisfiable** if there exists at least one valuation that makes it true.

```text
P ∧ Q
```

is satisfiable.

```text
P ∧ ¬P
```

is unsatisfiable.

## 3.6 Fundamental laws

### Double negation

```text
¬¬P ≡ P
```

### Idempotence

```text
P ∧ P ≡ P
P ∨ P ≡ P
```

### Commutativity

```text
P ∧ Q ≡ Q ∧ P
P ∨ Q ≡ Q ∨ P
```

### Associativity

```text
(P ∧ Q) ∧ R ≡ P ∧ (Q ∧ R)
(P ∨ Q) ∨ R ≡ P ∨ (Q ∨ R)
```

### Distributivity

```text
P ∧ (Q ∨ R) ≡ (P ∧ Q) ∨ (P ∧ R)
P ∨ (Q ∧ R) ≡ (P ∨ Q) ∧ (P ∨ R)
```

### Absorption

```text
P ∨ (P ∧ Q) ≡ P
P ∧ (P ∨ Q) ≡ P
```

### De Morgan's laws

```text
¬(P ∧ Q) ≡ ¬P ∨ ¬Q
¬(P ∨ Q) ≡ ¬P ∧ ¬Q
```

### Elimination of implication

```text
P → Q ≡ ¬P ∨ Q
```

### Contrapositive

```text
P → Q ≡ ¬Q → ¬P
```

### Biconditional

```text
P ↔ Q ≡ (P → Q) ∧ (Q → P)
```

---

# 4. Conjunctive and disjunctive normal forms

Normal forms allow a formula to be represented according to a standard structure.

## 4.1 Literal

A **literal** is:

- a variable: `P`;
- or its negation: `¬P`.

## 4.2 Clause

A clause is often a disjunction of literals:

```text
P ∨ ¬Q ∨ R
```

## 4.3 Conjunctive Normal Form — CNF

A formula in **CNF** is a conjunction of clauses.

```text
(P ∨ Q) ∧ (¬P ∨ R) ∧ (¬Q ∨ ¬R)
```

CNF plays a central role in SAT.

## 4.4 Disjunctive Normal Form — DNF

A formula in **DNF** is a disjunction of conjunctions of literals.

```text
(P ∧ Q) ∨ (¬P ∧ R)
```

## 4.5 Transformation to CNF

Pedagogical method:

1. eliminate `↔`;
2. eliminate `→`;
3. push negations toward variables using De Morgan;
4. distribute `∨` over `∧`;
5. simplify.

Example:

```text
P → (Q ∧ R)
```

becomes:

```text
¬P ∨ (Q ∧ R)
```

then:

```text
(¬P ∨ Q) ∧ (¬P ∨ R)
```

## 4.6 Tseitin Transformation

For SAT solvers, naively distributing formulas can cause a size explosion.

The **Tseitin transformation** introduces new variables corresponding to subformulas and produces a CNF of linear size relative to the initial formula.

This CNF is not necessarily equivalent in the strict sense for all new variables, but it is **equisatisfiable** with the original formula.

---

# 5. Deduction and Proof Methods

## 5.1 Modus Ponens

```text
P
P → Q
─────
Q
```

## 5.2 Modus Tollens

```text
P → Q
¬Q
─────
¬P
```

## 5.3 Hypothetical Syllogism

```text
P → Q
Q → R
─────
P → R
```

## 5.4 Elimination of Conjunction

```text
P ∧ Q
─────
P
```

and:

```text
P ∧ Q
─────
Q
```

## 5.5 Introduction of Conjunction

```text
P
Q
─────
P ∧ Q
```

## 5.6 Direct Proof

To prove:

```text
P → Q
```

assume `P` and derive `Q`.

## 5.7 Proof by Contrapositive

To prove:

```text
P → Q
```

one can prove:

```text
¬Q → ¬P
```

## 5.8 Proof by Contradiction

Assume the negation of the conclusion and show it leads to a contradiction.

```text
Supposons ¬P
...
Q ∧ ¬Q
Donc P
```

This method uses classical logic.

## 5.9 Proof by Cases

When:

```text
P ∨ Q
```

one can prove the conclusion separately in the case `P` and then in the case `Q`.

## 5.10 Natural Deduction

**Natural deduction** formalizes the introduction and elimination rules for connectives.

For example for `∧`:

```text
P   Q
───── ∧I
P ∧ Q
```

```text
P ∧ Q
───── ∧E₁
P
```

---

# 6. First-Order Predicate Logic

Propositional logic treats propositions as indivisible blocks.

First-order logic allows talking about:

- objects;
- properties;
- relations;
- quantification.

## 6.1 Terms

A term can be:

- a variable: `x`;
- a constant: `alice`;
- a function application: `mere(x)`.

## 6.2 Predicates

A predicate expresses a property or relation.

```text
Humain(x)
```

```text
Aime(x, y)
```

## 6.3 Atomic Formulas

```text
Humain(socrate)
```

```text
x = y
```

are atomic formulas.

## 6.4 Universal Quantifier

```text
∀x P(x)
```

means:

> for all x, P(x).

Example:

```text
∀x (Humain(x) → Mortel(x))
```

## 6.5 Existential Quantifier

```text
∃x P(x)
```

means:

> there exists at least one x such that P(x).

## 6.6 Free and Bound Variables

In:

```text
∀x P(x, y)
```

- `x` is bound;
- `y` is free.

A formula with no free variables is a **sentence** or closed formula.

## 6.7 Scope of a Quantifier

Compare:

```text
∀x (P(x) → Q(x))
```

and:

```text
(∀x P(x)) → Q(x)
```

The scope changes the meaning entirely.

## 6.8 Negation of Quantifiers

```text
¬∀x P(x) ≡ ∃x ¬P(x)
```

```text
¬∃x P(x) ≡ ∀x ¬P(x)
```

Example:

> "Everyone is connected" is false

is equivalent to:

> "There exists at least one person who is not connected."

## 6.9 Order of Quantifiers

The following two formulas do not mean the same thing:

```text
∀x ∃y Aime(x, y)
```

> everyone loves someone.

```text
∃y ∀x Aime(x, y)
```

> there exists someone that everyone loves.

## 6.10 Model

A first-order model provides, among other things:

- a domain of individuals;
- interpretation of constants;
- interpretation of functions;
- interpretation of predicates.

## 6.11 Limitations

First-order logic is extremely expressive, but there is no general procedure deciding the validity of **all** first-order formulas.

This contrasts with propositional logic, whose satisfiability problem is decidable.

---

# 7. Set Theory, Relations, and Functions

## 7.1 Sets

```text
A = {1, 2, 3}
```

## 7.2 Membership

```text
2 ∈ A
```

```text
5 ∉ A
```

## 7.3 Subset

```text
A ⊆ B
```

means:

```text
∀x (x ∈ A → x ∈ B)
```

## 7.4 Union

```text
A ∪ B
```

corresponds to:

```text
x ∈ A ∨ x ∈ B
```

## 7.5 Intersection

```text
A ∩ B
```

corresponds to:

```text
x ∈ A ∧ x ∈ B
```

## 7.6 Difference

```text
A \ B
```

corresponds to:

```text
x ∈ A ∧ x ∉ B
```

## 7.7 Complement

With respect to a universe `U`:

```text
Aᶜ = U \ A
```

## 7.8 Cartesian Product

```text
A × B = {(a, b) | a ∈ A ∧ b ∈ B}
```

## 7.9 Relations

A binary relation from `A` to `B` is a subset of:

```text
A × B
```

A relation on `A` can be:

- reflexive;
- symmetric;
- antisymmetric;
- transitive.

## 7.10 Equivalence Relations

A relation is an equivalence relation if it is:

- reflexive;
- symmetric;
- transitive.

It partitions the set into equivalence classes.

## 7.11 Partial Orders

A partial order relation is:

- reflexive;
- antisymmetric;
- transitive.

Dependency systems are often naturally represented as partial orders.

## 7.12 Functions

A function:

```text
f : A → B
```

associates to each element of `A` exactly one element of `B`.

Useful properties:

- injective;
- surjective;
- bijective.

## 7.13 Cardinality

For a finite set:

```text
|A|
```

is its number of elements.

For infinite sets, two sets can have the same cardinality even if one appears to be "included" in the other.

For example, the natural numbers and the even integers are equipotent.

---

# 8. Induction and Recursion

## 8.1 Induction on Natural Numbers

To prove:

```text
∀n ∈ ℕ, P(n)
```

one proves:

1. **base case**: `P(0)`;
2. **inductive step**: `P(n) → P(n+1)`.

## 8.2 Example

Prove:

```text
1 + 2 + ... + n = n(n+1)/2
```

### Base Case

For `n = 1`:

```text
1 = 1×2/2
```

### Inductive Hypothesis

Assume:

```text
1 + ... + n = n(n+1)/2
```

### Inductive Step

Then:

```text
1 + ... + n + (n+1)
= n(n+1)/2 + (n+1)
= (n+1)(n+2)/2
```

## 8.3 Strong Induction

We assume:

```text
P(0), ..., P(n)
```

to prove:

```text
P(n+1)
```

## 8.4 Structural Induction

It applies to recursive structures:

- trees;
- lists;
- syntactic expressions;
- ASTs.

For a list:

1. prove the case `[]`;
2. assume the property holds for `xs`;
3. prove it for `x :: xs`.

Structural induction is fundamental in proofs about compilers and languages.

---

# 9. Boolean Algebra and Digital Computing

## 9.1 Boolean Algebra

A Boolean algebra manipulates, among other things:

```text
0, 1
AND
OR
NOT
```

The algebraic laws closely correspond to propositional logic equivalences.

## 9.2 Circuits

```text
P ∧ Q
```

can be implemented by an AND gate.

```text
¬P
```

by a NOT gate.

## 9.3 NAND and NOR

NAND and NOR are **functionally complete**: it is possible to construct all Boolean functions using only one of these gate types.

## 9.4 Simplification

Boolean laws allow reducing circuits.

Example:

```text
P ∧ (P ∨ Q)
```

simplifies to:

```text
P
```

See also [[Systèmes numériques]].

---

# 10. SAT: Propositional Satisfiability

## 10.1 The SAT Problem

SAT asks:

> does there exist an assignment making a propositional formula true?

Example:

```text
(P ∨ Q) ∧ (¬P ∨ R)
```

is satisfiable.

## 10.2 SAT and Complexity

SAT was historically the first problem proven **NP-complete**.

This does not mean all practical instances are hard: modern solvers frequently solve formulas with millions of variables and clauses when their structure is favorable.

## 10.3 DPLL

The DPLL algorithm relies on:

- variable selection;
- unit propagation;
- backtracking;
- pure literal elimination in some variants.

## 10.4 CDCL

Modern SAT solvers often employ **CDCL** (*Conflict-Driven Clause Learning*).

Idea: when a branch leads to a contradiction, the solver analyzes the conflict and learns a new clause to prevent repeating the same mistake.

## 10.5 Applications

SAT is used for:

- hardware verification;
- planning;
- product configuration;
- scheduling;
- dependency analysis;
- cryptanalysis;
- software verification.

---

# 11. SMT: Satisfiability Modulo Theories

SAT essentially deals with booleans.

SMT adds **theories** such as:

- integer arithmetic;
- real arithmetic;
- bit-vectors;
- arrays;
- strings;
- floating-point numbers;
- algebraic types.

## 11.1 Example

We want to satisfy:

```text
x > 5
x < 10
y = x + 2
```

An SMT solver can reason directly on these constraints.

## 11.2 Z3 with Python

```python
from z3 import Int, Solver, sat

x = Int("x")
y = Int("y")

solver = Solver()
solver.add(x > 5)
solver.add(x < 10)
solver.add(y == x + 2)

if solver.check() == sat:
    print(solver.model())
```

## 11.3 Logical Constraints

Example:

```text
version >= 3
architecture ∈ {amd64, arm64}
feature_x → version >= 5
```

SAT/SMT are well-suited for this type of problem.

## 11.4 SMT-LIB

**SMT-LIB** defines a standard language for expressing SMT problems.

Example:

```lisp
(set-logic QF_LIA)
(declare-const x Int)
(assert (> x 5))
(assert (< x 10))
(check-sat)
(get-model)
```

> [!note]
> The reference published version of SMT-LIB remains 2.6; it is important to distinguish the standard from the evolution pace of solvers implementing it.

---

# 12. Logic Programming: Horn Clauses, Prolog, and Datalog

## 12.1 Horn Clause

A Horn clause contains at most one positive literal.

Example:

```text
Humain(x) ∧ Humain(y) ∧ Parent(x, y) → Ancetre(x, y)
```

## 12.2 Prolog

Example:

```prolog
parent(alice, bob).
parent(bob, claire).

ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).
```

Query:

```prolog
?- ancestor(alice, claire).
```

## 12.3 Unification

**Unification** seeks a substitution that makes two terms identical.

Example:

```text
f(x, a)
f(b, y)
```

can be unified with:

```text
x = b
y = a
```

## 12.4 Resolution

Resolution is an inference rule commonly used in automated theorem proving and logic programming.

## 12.5 Datalog

Datalog is a logical sublanguage particularly well-suited for:

- rules;
- graphs;
- static analysis;
- security policies;
- certain recursive queries.

Unlike general Prolog, Datalog typically restricts terms to achieve good termination and computational properties.

---

# 13. Logic and Databases

See also [[Bases de données relationnelles]].

## 13.1 Relational Model

The relational model makes use of:

- sets;
- tuples;
- relations;
- first-order logic.

However, the **mathematical relational model** should not be confused with the exact behavior of SQL.

## 13.2 Relational Calculus

Relational calculus allows expressing what one wants to obtain rather than the procedure to obtain it.

## 13.3 SQL and Three-Valued Logic

SQL introduces:

```text
TRUE
FALSE
UNKNOWN
```

notably because of `NULL`.

Example:

```sql
SELECT NULL = 5;
```

does not produce `FALSE`, but `UNKNOWN`.

Hence:

```sql
WHERE column = NULL
```

is incorrect for testing `NULL`.

One must use:

```sql
WHERE column IS NULL
```

## 13.4 De Morgan and NULL

In SQL, mechanically transforming a boolean expression according to the intuition of bivalent logic can be surprising when `UNKNOWN` is involved.

Therefore, it is necessary to understand SQL semantics, not just know the logical symbols.

---

# 14. Hoare Logic and Program Verification

## 14.1 Hoare Triple

```text
{P} C {Q}
```

means:

> if precondition `P` holds before executing `C`, then, if `C` terminates, postcondition `Q` will hold after execution.

## 14.2 Example

```text
{x = 1}
y := x + 1
{y = 2}
```

## 14.3 Weakest Precondition

The **weakest precondition** of a command for a given postcondition is the minimal condition necessary before execution to guarantee that postcondition.

## 14.4 Loop Invariant

To prove a loop correct, it is often necessary to identify an invariant: a property that is true:

- before the first iteration;
- after each iteration;
- and allows proving the postcondition upon exit.

## 14.5 Partial and Total Correctness

**Partial correctness**:

> if the program terminates, the result is correct.

**Total correctness**:

> the program terminates **and** the result is correct.

Termination often requires a **variant**, that is, a well-founded quantity that decreases at each iteration.

---

# 15. Modal Logic

## 15.1 Modalities

Two classical operators:

```text
□P
```

> necessarily P.

```text
◇P
```

> possibly P.

They are related by:

```text
◇P ≡ ¬□¬P
```

## 15.2 Kripke Semantics

A Kripke model contains:

- a set of possible worlds;
- an accessibility relation between worlds;
- a valuation of propositions in each world.

```text
w1 ───> w2
 │
 └────> w3
```

`□P` is true in `w1` if `P` is true in all worlds accessible from `w1`.

## 15.3 Modal Systems

Different properties of the accessibility relation give different modal systems.

Examples:

- K;
- T;
- S4;
- S5.

## 15.4 Computer Science

Modal logics are used to reason about:

- knowledge;
- beliefs;
- permissions;
- transitions;
- distributed systems;
- programs.

---

# 16. Temporal Logics LTL and CTL

Temporal logics allow formulating properties about the evolution of a system.

## 16.1 LTL

**Linear Temporal Logic** reasons about linear execution paths.

Main operators:

```text
X P
```

> P at the next state.

```text
F P
```

> P will be true at some point.

```text
G P
```

> P will always be true.

```text
P U Q
```

> P remains true until Q becomes true.

## 16.2 Safety Property

```text
G ¬collision
```

> a collision must never occur.

Intuition:

> "something bad never happens."

## 16.3 Liveness Property

```text
G(request → F response)
```

> every request will eventually receive a response.

Intuition:

> "something good eventually happens."

## 16.4 CTL

CTL adds path quantifiers:

- `A`: for all paths;
- `E`: there exists a path.

Examples:

```text
AG P
```

> on all paths, P remains always true.

```text
EF P
```

> there exists a path where P eventually becomes true.

## 16.5 LTL vs CTL

LTL and CTL are not interchangeable syntaxes: they express temporal properties according to different models.

CTL* generalizes both families.

---

# 17. Model Checking

## 17.1 Principle

**Model checking** consists of:

1. constructing a finite or symbolic model of a system;
2. expressing a formal property;
3. automatically verifying that the model satisfies this property.

## 17.2 Counterexample

If a property is false, a model checker can often provide an execution trace explaining the failure.

```text
état 0
  ↓
état 3
  ↓
état 7
  ↓
violation
```

This is extremely useful for debugging.

## 17.3 State Explosion

A system composed of many concurrent components can produce a huge number of states.

Techniques used:

- symbolic representation;
- BDDs;
- SAT/SMT;
- partial order reduction;
- abstraction.

## 17.4 Tools

Examples of historical or current tools:

- SPIN;
- NuSMV / nuXmv;
- TLA+ / TLC;
- UPPAAL;
- CBMC for certain C-related use cases.

---

# 18. Intuitionistic Logic and Curry-Howard Correspondence

## 18.1 Difference from Classical Logic

Intuitionistic logic does not consider a proposition established merely because its negation leads to a contradiction.

The law of excluded middle:

```text
P ∨ ¬P
```

is not accepted as a general principle without a constructive proof of one of the branches.

## 18.2 Constructive Proof

To prove:

```text
∃x P(x)
```

a constructive proof must provide a witness `x` and a proof of `P(x)`.

## 18.3 Curry-Howard

The Curry-Howard correspondence links:

```text
proposition  ↔ type
preuve       ↔ programme
```

For example:

```text
P → Q
```

conceptually corresponds to a function type:

```text
P -> Q
```

A proof is then a value of this type.

## 18.4 Applications

This correspondence underpins many proof assistants and dependent type languages.

---

# 19. Proof Assistants

## 19.1 Principle

A proof assistant allows writing:

- definitions;
- propositions;
- proofs;
- automation tactics.

The final proof is verified by a logical kernel.

## 19.2 Lean

Lean 4 is both:

- an interactive proof assistant;
- a functional language;
- an environment based on dependent type theory.

On 29 August 2026, the recent stable branch is Lean 4.33.x, while 4.34 is still in release candidate.

Example:

```lean
example (P Q : Prop) (h₁ : P) (h₂ : P → Q) : Q := by
  exact h₂ h₁
```

## 19.3 Tactics

A tactic helps construct a proof term.

Example:

```lean
example (P Q : Prop) : P ∧ Q → P := by
  intro h
  exact h.left
```

## 19.4 Other Assistants

Examples:

- Coq;
- Isabelle/HOL;
- Agda;
- HOL4;
- F*.

They differ notably by:

- their logic;
- their type theory;
- their kernel;
- their automation;
- their ecosystem.

## 19.5 Trusted Kernel

A major interest is to reduce the **Trusted Computing Base**.

Ideally, even if a complex tactic contains a bug, it should not be able to accept an incorrect proof if the kernel verifies each final term.

> [!warning]
> A proof assistant does not guarantee that the **specification** matches the actual need. It only guarantees what has been formalized and actually proven.

---

# 20. Fuzzy Logic

**Fuzzy logic** should not be confused with probability.

## 20.1 Degree of Membership

A fuzzy set associates with an element a degree:

```text
μ_A(x) ∈ [0, 1]
```

Example: for the set "warm temperatures":

```text
μ_chaud(18°C) = 0.1
μ_chaud(25°C) = 0.6
μ_chaud(32°C) = 0.95
```

This does not mean:

> "there is a 60% chance that 25°C is warm."

It represents a degree of membership in a vague category.

## 20.2 Simple Operations

A common convention is:

```text
μ_{A∩B}(x) = min(μ_A(x), μ_B(x))
```

```text
μ_{A∪B}(x) = max(μ_A(x), μ_B(x))
```

```text
μ_{¬A}(x) = 1 - μ_A(x)
```

These are not the only possible families of fuzzy operators.

## 20.3 Fuzzy Control System

Typical steps:

1. fuzzification;
2. application of rules;
3. aggregation;
4. defuzzification.

Example rule:

```text
SI température EST froide
ET humidité EST forte
ALORS chauffage EST élevé
```

## 20.4 Applications

- industrial control;
- automation;
- embedded systems;
- multi-criteria decision;
- processing of gradual linguistic notions.

---

# 21. Multi-valued, Probabilistic, and Paraconsistent Logics

## 21.1 Multi-valued Logics

They possess more than two truth values.

SQL constitutes a well-known practical example with:

```text
TRUE
FALSE
UNKNOWN
```

## 21.2 Probabilistic Logic

A probability measures uncertainty about events or hypotheses.

```text
P(pluie demain) = 0.7
```

This is not equivalent to a fuzzy membership degree.

## 21.3 Paraconsistent Logics

In classical logic, a contradiction can lead to the principle of explosion:

```text
P ∧ ¬P ⊢ Q
```

for any `Q`.

Paraconsistent logics aim to allow useful reasoning even when some information is contradictory.

They can be interesting when data comes from multiple imperfect sources.

---

# 22. Description Logics and Semantic Web

## 22.1 Objective

**Description logics** represent:

- concepts;
- roles;
- individuals;
- hierarchical relations.

They are designed to offer a balance between:

- expressiveness;
- decidability;
- efficiency of reasoning.

## 22.2 Conceptual Example

```text
Chat ⊆ Mammifère
Mammifère ⊆ Animal
```

A reasoner can deduce:

```text
Chat ⊆ Animal
```

## 22.3 OWL

OWL, used in the Semantic Web, relies on description logics for some of its variants and profiles.

Applications:

- ontologies;
- structured knowledge;
- classification;
- consistency checking.

---

# 23. Epistemic, Deontic, and Dynamic Logics

## 23.1 Epistemic Logic

It formalizes knowledge or beliefs.

```text
K_A P
```

can be read as:

> agent A knows that P.

Uses:

- distributed protocols;
- games;
- multi-agent systems;
- information reasoning.

## 23.2 Deontic Logic

It formalizes:

- obligation;
- permission;
- prohibition.

Conceptual example:

```text
O(chiffrer_données)
```

> it is obligatory to encrypt the data.

It can be useful for formalizing certain policies, but directly translating law into logic remains challenging.

## 23.3 Dynamic Logic

Dynamic logic reasons about the effects of programs or actions.

Typical notation:

```text
[α]P
```

> after any execution of action or program α, P is true.

# 24. Logic and Artificial Intelligence

## 24.1 Symbolic AI

Historically, a large part of AI relied on:

- rules;
- expert systems;
- planning;
- knowledge representation;
- automated theorem proving.

## 24.2 Reasoning and LLMs

An LLM generates tokens from a learned probabilistic model.

Do not confuse:

```text
texte ressemblant à une preuve
```

with:

```text
preuve formellement vérifiée
```

A model can produce convincing but invalid reasoning.

## 24.3 LLM + Solver

A more robust architecture could be:

```text
Utilisateur
   ↓
LLM
   ↓
formalisation de contraintes
   ↓
SAT / SMT / assistant de preuve
   ↓
validation
   ↓
réponse
```

The model then serves as an interface or conjecture generator, while a symbolic tool verifies certain results.

## 24.4 Agents

In an AI agent, logic can be used to:

- express the preconditions of a tool;
- verify policies;
- represent dependencies;
- satisfy planning constraints;
- validate a state before action.

## 24.5 Fundamental Limitation

A logical system does not improve a false premise.

```text
raisonnement parfait
+
données fausses
=
conclusion potentiellement fausse
```

Therefore, the quality of knowledge and formalization remains essential.

---

# 25. Limitations of Formalization

## 25.1 Decidability

A problem is **decidable** if there exists an algorithm that always terminates and correctly answers yes/no.

## 25.2 Semi-decidability

A problem can be recognizable without being decidable: the algorithm may terminate when the answer is yes, but never terminate in some negative cases.

## 25.3 Halting Problem

There is no general algorithm that can determine for any program and input whether the program will terminate.

## 25.4 Gödel's Incompleteness Theorems

Schematically, for some sufficiently expressive and consistent formal systems capable of formalizing arithmetic:

- there exist true statements in the standard model that are not provable within the system;
- such a system cannot prove its own consistency under the usual assumptions of the theorem.

> [!warning]
> Gödel's theorems do not mean "everything is relative" or "nothing can be proven."

## 25.5 First-Order Completeness Theorem

Do not confuse Gödel's incompleteness with the **completeness of first-order logic**:

```text
Γ ⊨ φ  implique  Γ ⊢ φ
```

for a correct axiomatization of first-order logic.

The apparent tension disappears when distinguishing:

- the logic itself;
- particular theories expressed within this logic.

## 25.6 Expressiveness vs. Decidability

The more expressive a logic becomes, the more automated reasoning can become difficult or undecidable.

Therefore, a common trade-off exists:

```text
expressivité
    ↕
complexité du raisonnement
```

This is one of the reasons why many specialized logics exist.

---

# 26. Informal Logic and Reasoning Errors

Formal logic does not cover all argumentative errors in natural language.

## 26.1 Affirming the Consequent

```text
Si P alors Q.
Q.
Donc P.
```

Invalid.

Example:

```text
S'il pleut, la rue est mouillée.
La rue est mouillée.
Donc il pleut.
```

There may be another cause.

## 26.2 Denying the Antecedent

```text
P → Q
¬P
─────
¬Q
```

Invalid.

## 26.3 Correlation and Causation

```text
A corrèle avec B
```

does not imply:

```text
A cause B
```

## 26.4 False Dilemma

Presenting only two options when others exist.

## 26.5 Hasty Generalization

Inferring a general rule from an insufficient sample.

## 26.6 Appeal to Authority

An expert's statement can be a possible piece of evidence, not an absolute logical proof.

## 26.7 Ad Hominem

Attacking the person rather than the argument.

## 26.8 Straw Man

Distorting an opponent's argument to refute a weaker version.

## 26.9 Bias and Validity

An argument can be psychologically convincing without being formally valid.

Conversely, a valid argument can be difficult to accept intuitively.

---

# 27. Practical Method for Logical Modeling

To formalize a real-world problem:

## Step 1 — Define the Domain

What objects exist?

```text
Utilisateur
Serveur
Rôle
Ressource
```

## Step 2 — Identify propositions or predicates

```text
Authentifié(u)
Admin(u)
PeutLire(u, r)
```

## Step 3 — Separate facts and rules

Facts:

```text
Admin(alice)
```

Rules:

```text
∀u (Admin(u) → PeutLire(u, rapport))
```

## Step 4 — Choose the right logic

| Need | Possible logical tool |
|---|---|
| Boolean constraints | SAT |
| Integers, bit-vectors, strings | SMT |
| Objects and relations | First-order logic |
| Time and transitions | LTL / CTL |
| Programs | Hoare / dynamic logic |
| Ontologies | Description logic |
| Verified proofs | Type theory / proof assistant |
| Gradual categories | Fuzzy logic |

## Step 5 — Specify assumptions

A formalization must explicitly state hidden assumptions.

Example:

```text
Un utilisateur ne possède qu'un rôle.
```

Is this really true?

## Step 6 — Search for counterexamples

Before trying to prove a property, actively attempt to falsify it.

## Step 7 — Automate when it adds value

A simple formula can be verified by hand.

A system containing:

- hundreds of constraints;
- concurrent states;
- arithmetic;
- cross-referenced rules;

benefits from a solver.

## Step 8 — Validate the business model

The solver can prove:

```text
modèle ⊨ propriété
```

but cannot guarantee:

```text
modèle = réalité souhaitée
```

This second validation remains human and business-oriented.

---

# 28. Practical Exercises

## Exercise 1 — Truth tables

Construct the truth tables for:

```text
P → Q
¬Q → ¬P
(P → Q) ↔ (¬Q → ¬P)
```

Show that the third formula is a tautology.

---

## Exercise 2 — Detect invalid reasoning

For each of the following reasonings:

1. formalize the propositions;
2. indicate whether the inference is valid;
3. provide a counterexample if it is not.

```text
Si le service est en panne, l'alerte se déclenche.
L'alerte est déclenchée.
Donc le service est en panne.
```

---

## Exercise 3 — CNF

Transform into CNF:

```text
(P → Q) ∧ (Q → R)
```

then:

```text
P → (Q ∧ R)
```

---

## Exercise 4 — Predicate logic

Formalize:

1. all administrators are users;
2. some users are not administrators;
3. each project has at least one manager;
4. there exists a manager who manages all projects.

Carefully compare formulas 3 and 4.

---

## Exercise 5 — Sets and relations

Given:

```text
A = {1, 2, 3}
B = {2, 3, 4}
```

Compute:

```text
A ∪ B
A ∩ B
A \ B
B \ A
A × B
```

Then define a relation `R` such that:

```text
x R y  ssi  x < y
```

Study reflexivity, symmetry, antisymmetry, and transitivity.

---

## Exercise 6 — SAT configuration

We have three options:

```text
A : cache Redis
B : haute disponibilité
C : stockage local
```

Constraints:

```text
B → A
C → ¬B
A ∨ C
```

Determine all satisfying configurations.

---

## Exercise 7 — Z3

Install:

```bash
python -m pip install z3-solver
```

Solve:

```text
x + y = 20
x > 0
y > 0
x < y
x est pair
```

Write a Python program displaying multiple possible models.

---

## Exercise 8 — SQL and three-valued logic

Create a table:

```sql
CREATE TABLE test (
    id INTEGER PRIMARY KEY,
    score INTEGER
);
```

Insert:

```sql
INSERT INTO test VALUES
(1, 10),
(2, NULL),
(3, 20);
```

Compare:

```sql
WHERE score = NULL
```

```sql
WHERE score IS NULL
```

and explain the result using `UNKNOWN`.

---

## Exercise 9 — Loop invariant

For:

```python
def somme(n):
    total = 0
    i = 0
    while i <= n:
        total += i
        i += 1
    return total
```

Propose an invariant to prove:

```text
résultat = n(n+1)/2
```

---

## Exercise 10 — LTL

For a message queue system, formalize:

1. an accepted message will eventually be processed;
2. a processed message never becomes "unprocessed" again;
3. the service must never process a deleted message.

Classify each property as safety or liveness when relevant.

---

## Exercise 11 — Lean

Write with Lean:

```text
P ∧ Q → Q ∧ P
```

Then:

```text
(P → Q) → (Q → R) → (P → R)
```

Without excessive automation: understand each introduction and elimination.

---

## Exercise 12 — Audit of an AI agent's reasoning

Take a response generated by an LLM containing technical reasoning.

1. isolate the premises;
2. isolate the conclusion;
3. distinguish facts, assumptions, and inferences;
4. search for logical leaps;
5. formalize part of it in propositional logic or SMT;
6. verify the formalizable part;
7. document what remains unformalized.

The goal is to understand the difference between:

```text
raisonnement plausible
```

and:

```text
raisonnement formellement vérifié
```

---

# 29. Final Project — Authorization System Verification

## Objective

Design and verify a small authorization system.

## Domain

We have:

- users;
- resources;
- roles;
- confidentiality levels.

Roles:

```text
viewer
editor
admin
```

Levels:

```text
public
internal
secret
```

## Rules

Examples:

```text
viewer peut lire public
editor peut modifier public et internal
admin peut tout administrer
```

But:

```text
un compte désactivé ne doit effectuer aucune action
```

and:

```text
une ressource secret exige une authentification forte
```

## Required Work

### Part 1 — Modeling

Define:

- predicates;
- domains;
- rules;
- invariants.

### Part 2 — Propositional

Formalize a simplified version using Boolean variables.

### Part 3 — SMT

Add:

- numerical levels;
- role constraints;
- enabled/disabled state.

Use Z3 to search for a configuration violating a property.

### Part 4 — Temporal

Express:

```text
un compte désactivé ne doit jamais effectuer une nouvelle action
```

as a conceptual temporal property.

### Part 5 — Tests

Transform invariants into automated tests.

### Part 6 — Report

Document:

- assumptions;
- what was proven;
- what was not proven;
- model limitations.

> [!important]
> A good conclusion is not "the system is secure," but for example:
>
> "In model M, under assumptions H, property P is satisfied."

---

# 30. Checklist, Glossary, and References

## 30.1 Reasoning Checklist

Before accepting a conclusion:

- [ ] Are the premises explicit?
- [ ] Are the terms defined unambiguously?
- [ ] Is the inference valid?
- [ ] Are the premises actually true?
- [ ] Is there a counterexample?
- [ ] Are quantifiers in the correct order?
- [ ] Have implicit assumptions been forgotten?
- [ ] Does the model match the real domain?
- [ ] Is the right logic being used?
- [ ] Is the problem decidable in the chosen fragment?

## 30.2 Checklist for a Formal Specification

- [ ] define states;
- [ ] define transitions;
- [ ] define invariants;
- [ ] distinguish safety and liveness;
- [ ] specify environmental assumptions;
- [ ] formalize possible errors;
- [ ] actively search for counterexamples;
- [ ] maintain traceability between business requirements and formula;
- [ ] version the specification;
- [ ] validate the formalization with business experts.

## 30.3 Glossary

**Axiom**
Proposition adopted as a starting point in a formal system.

**Clause**
Disjunction of literals in the context of SAT/CNF.

**Completeness**
Property relating semantic consequence and syntactic derivability according to the system considered.

**Contradiction**
Formula false for all valuations.

**Decidable**
Problem for which a correct algorithm always terminates.

**DNF**
Disjunctive normal form.

**CNF**
Conjunctive normal form.

**Formula**
Well-formed expression in a logical language.

**Invariant**
Property preserved during the execution or transitions of a system.

**Literal**
Propositional variable or its negation.

**Model**
Structure providing a semantic interpretation to the symbols of a logic.

**SAT**
Satisfiability problem for propositional formulas.

**SMT**
Satisfiability modulo theories.

**Satisfiable**
True in at least one model or valuation.

**Tautology**
True in all valuations.

**Theorem**
Formula provable in the system considered.

**Valid**
True in all relevant models, according to the logical context.

## 30.4 References and Tools

For further study:

- Stanford Encyclopedia of Philosophy — entries on different logics;
- *Introduction to Mathematical Logic*;
- *Logic in Computer Science* by Huth and Ryan;
- SMT-LIB — standard exchange format for SMT solvers;
- Z3 — Microsoft Research SMT solver;
- Lean — proof assistant and language;
- TLA+ — specification and verification of concurrent systems;
- SPIN — model checking;
- SWI-Prolog — logic programming.

## 30.5 Links to Other Courses

- [[Informatique]]
- [[Systèmes numériques]]
- [[Bases de données relationnelles]]
- [[Architecture des logiciels]]
- [[Python]]
- [[Sécurité avec Python]]
- [[LLM]]

---

# Conclusion

Computer logic is not reduced to the operators `AND`, `OR`, and `NOT`.

It connects:

```text
raisonnement
    ↓
spécification
    ↓
algorithmes
    ↓
programmes
    ↓
preuves
    ↓
vérification automatique
```

The most important skill is not to memorize all notations, but to know:

1. precisely identify what you want to express;
2. choose the appropriate formalism;
3. distinguish truth, validity, and proof;
4. explicitly state the assumptions;
5. seek counterexamples;
6. understand the limitations of formalization;
7. use theorem provers and proof assistants as **verification tools**, not as substitutes for good modeling.
