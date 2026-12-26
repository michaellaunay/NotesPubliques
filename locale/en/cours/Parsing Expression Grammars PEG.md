---
schema_version: 1
uid: 01M02EX5C1NZW66PYH2ZTAS96S
titre: Parsing Expression Grammars (PEG)
aliases:
- PEG
- Parsing Expression Grammar
- Grammaires d'expressions de parsing
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- informatique-theorique
- grammaires
- analyse-syntaxique
- peg
- parsing
- compilateurs
resume: 'Comprehensive course on Parsing Expression Grammars: deterministic semantics and ordered choice, PEG operators, backtracking and memoization, left recursion, AST construction, errors, tests, performance, security, and implementation with modern tools such as CPython/pegen, TatSu, Peggy, Ohm, and pest.'
niveau: avance
prerequis:
- '[[Regex]]'
- '[[Informatique]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-05-20
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C1CNG9WD8TJD18BY5Y
empreinte_source: 6e4d98f0039509612ac517ad8f0452ca
---

# Parsing Expression Grammars (PEG)

> [!abstract] Core Idea
> A **Parsing Expression Grammar** describes a language through **recognition expressions**. The choice between alternatives is **ordered**: in `A / B`, `A` is tried first and `B` only if `A` fails. This property makes the semantics deterministic, but also means that **the order of alternatives is part of the grammar's meaning**.

PEGs were formalized by **Bryan Ford in 2004** as a syntax-oriented foundation for machine-oriented languages. They are now used directly or indirectly in language parsers, DSLs, file formats, and compilation tools. Since Python 3.9, **CPython uses a PEG parser** introduced by PEP 617.

This course should not be read as a universal syntax ready to be copied into all tools: each implementation adds its own notation, semantic actions, whitespace handling rules, sometimes left recursion or a *cut* operator. Therefore, it is necessary to distinguish between:

1. the **fundamental semantics of PEGs**;
2. the **concrete notation** of a given engine;
3. the **extensions** provided by that engine.

---

## 1. Why Use a Parser?

Regular expressions are excellent for recognizing local patterns:

```regex
^[A-Za-z_][A-Za-z0-9_]*$
```

But a structured language often contains:

- nested parentheses;
- recursive lists;
- operator precedence;
- strings with escape sequences;
- comments;
- context-dependent constructions;
- error messages to localize;
- a structure to transform into an AST.

Example:

```text
max(12, 3 * (x + 4))
```

The goal of a parser is not only to answer "valid / invalid". It can produce a structured representation:

```text
Call
├── name: max
└── args
    ├── Number(12)
    └── Multiply
        ├── Number(3)
        └── Add
            ├── Name(x)
            └── Number(4)
```

---

## 2. Minimal Vocabulary

### 2.1 Alphabet

The alphabet is the set of basic symbols of the input.

Depending on the parser, the input may be:

- a sequence of Unicode characters;
- a sequence of bytes;
- a sequence of tokens produced by a lexer;
- a more specialized structure.

### 2.2 Terminal

A terminal directly recognizes a part of the input.

Conceptual examples:

```peg
"if"
"+"
[0-9]
[a-zA-Z_]
```

### 2.3 Rule / Non-terminal

A rule gives a name to a parsing expression:

```peg
Identifier <- [a-zA-Z_] [a-zA-Z0-9_]*
```

### 2.4 Parsing Expression

An expression combines terminals, rules, and operators:

```peg
Call <- Identifier "(" Arguments? ")"
```

### 2.5 Recognition

A PEG is said to be **recognition-based**: an expression is evaluated at a given position in the input and:

- succeeds by optionally advancing the position;
- or fails without producing another concurrent derivation.

This way of thinking is very close to a hand-written recursive descent parser.

---

## 3. PEGs and Context-Free Grammars: Do Not Confuse Them

A CFG (*Context-Free Grammar*) typically describes possible derivations.

Schematic example:

```ebnf
Expr ::= Expr "+" Expr | Number
```

A PEG describes a deterministic recognition strategy.

Example:

```peg
Expr <- Add / Number
```

The most important difference is the **ordered choice**.

In a CFG:

```text
A | B
```

generally expresses two possible alternatives that the parser will have to resolve according to its algorithm.

In a PEG:

```peg
A / B
```

means:

1. try `A`;
2. if `A` succeeds, keep that result;
3. try `B` only if `A` fails.

Therefore:

```peg
A / B
```

and:

```peg
B / A
```

are **not necessarily equivalent**.

---

## 4. A PEG Is Deterministic, But Not Automatically Correct

It is sometimes read: "a PEG is not ambiguous."

This is true in a precise sense: a recognized input has a single result determined by the PEG semantics and the order of its alternatives.

But this does not mean:

- that the grammar matches the author's intention;
- that it necessarily consumes all input;
- that a more general alternative does not mask a more precise one;
- that the semantic result is necessarily the desired one.

Example:

```peg
Keyword <- "in" / "int"
```

On input:

```text
int
```

The first alternative can recognize `in` and leave `t` unconsumed if no rule enforces the end of input.

A better rule might be:

```peg
Keyword <- "int" / "in"
```

or enforce a lexical boundary:

```peg
Keyword <- ("int" / "in") !IdentifierContinue
```

> [!warning]
> In PEG, **the order of alternatives is a design decision**, not a cosmetic preference.

---

## 5. Fundamental Operators

The exact notation varies depending on the engine. The following examples use a generic PEG notation.

### 5.1 Literal

```peg
"hello"
```

matches exactly `hello`.

### 5.2 Character Class

```peg
[0-9]
```

matches an ASCII digit.

```peg
[a-zA-Z_]
```

matches an ASCII letter or `_`.

Note: Unicode classes depend on the engine.

### 5.3 Sequence

```peg
A B C
```

means:

1. match `A`;
2. then `B`;
3. then `C`.

### 5.4 Ordered Choice

```peg
A / B
```

tries `A` first, and only if `A` fails, tries `B`.

### 5.5 Zero or More

```peg
A*
```

### 5.6 One or More

```peg
A+
```

### 5.7 Optional

```peg
A?
```

### 5.8 Grouping

```peg
(A B / C D)
```

### 5.9 Positive Lookahead

```peg
&A
```

checks that `A` can succeed **without consuming input**.

### 5.10 Negative Lookahead

```peg
!A
```

succeeds if `A` fails, **without consuming input**.

---

## 6. Lookahead: Matching Without Consuming

Lookaheads are one of the strengths of PEG.

### 6.1 Reserve a Keyword

Suppose:

```peg
Identifier <- [A-Za-z_] [A-Za-z0-9_]*
```

To disallow `if` as an identifier:

```peg
Identifier <- !Keyword [A-Za-z_] [A-Za-z0-9_]*
Keyword    <- "if" !IdentifierContinue
IdentifierContinue <- [A-Za-z0-9_]
```

### 6.2 Don't Exceed a Delimiter

A simplified string:

```peg
String <- '"' (!'"' .)* '"'
```

Reading:

- open with `"`;
- while the next character is not `"`, consume a character;
- close with `"`.

Escaping must still be handled for a proper string.

### 6.3 Don't Confuse with Consumption

```peg
&A A
```

tests `A`, then consumes it.

```peg
&A
```

never consumes it.

---

## 7. Repetition: It's Usually Greedy

A common pitfall is to intuitively transpose regex behavior.

In many PEG patterns:

```peg
"a"* "a"
```

does not behave like:

```regex
a*a
```

The PEG `*` consumes as many `a` as possible and does not spontaneously give back a character afterward, as a regex quantifier with internal backtracking would.

This is an important difference for:

- delimited strings;
- comments;
- lists;
- very general tokens;
- expressions like `.*`.

Use a negative lookahead to explicitly stop repetition:

```peg
Body <- (!End .)*
End  <- "END"
```

---

## 8. Backtracking: Where Does It Occur?

PEGs can try multiple alternatives and backtrack to a previous position when an alternative fails.

Example:

```peg
Rule <- ("ab" "c") / ("ab" "d")
```

On:

```text
abd
```

the parser can:

1. try `"ab" "c"`;
2. match `ab`;
3. fail on `c`;
4. backtrack to the start of the alternative;
5. try `"ab" "d"`.

This can become expensive if the same rules are recalculated at many positions.

---

## 9. Packrat Parsing and Memoization

**Packrat parsing** memoizes the results of parsing a rule at a given position.

Conceptually:

```text
memo[(Rule, position)] = succès/échec + nouvelle_position + résultat
```

If the same combination is requested again, the parser reuses the result.

### 9.1 Advantage

For a well-suited PEG and a fixed set of rules, memoization typically allows linear time complexity relative to the input size.

### 9.2 Cost

The trade-off can be significant memory consumption:

```text
nombre_de_règles × nombre_de_positions
```

Not all PEG parsers perform full memoization.

Some engines:

- memoize only certain rules;
- use bounded caches;
- statically optimize choices;
- generate specialized code;
- compile to another representation;
- use memory recovery techniques.

> [!important]
> **PEG** describes a family of grammars and a semantics. **Packrat** describes an implementation strategy. The two concepts are related but not synonymous.

---

## 10. A PEG Often Needs to Recognize the End of Input

A common mistake is to only check a prefix.

Grammar:

```peg
Number <- [0-9]+
```

Input:

```text
123abc
```

If the API considers a partial success valid, `123` may be recognized.

For a complete document:

```peg
Document <- Number EOF
EOF      <- !.
```

The predicate `!.` conceptually means: "no character should remain."

Depending on the engine, use its native end-of-input symbol.

---

## 11. Spaces and Comments

An explicit strategy must be chosen.

### 11.1 Rule `Spacing`

```peg
Spacing <- (Space / Comment)*
Space   <- [ \t\r\n]
Comment <- "#" (!"\n" .)* ("\n" / EOF)
```

Then:

```peg
PLUS <- "+" Spacing
```

### 11.2 Lexical Tokens

Create rules:

```peg
LPAREN <- "(" Spacing
RPAREN <- ")" Spacing
PLUS   <- "+" Spacing
```

### 11.3 Automatic Handling by the Engine

TatSu, pest, Ohm, and other engines each propose their own conventions.

Do not copy a spacing rule from one tool to another without verifying its semantics.

---

## 12. Boundary Between Lexing and Parsing

In a classical architecture:

```text
source
  │
  ▼
lexer
  │ tokens
  ▼
parser
  │
  ▼
AST
```

A PEG often allows unifying the lexical and syntactic levels:

```peg
Identifier <- !Keyword [A-Za-z_] [A-Za-z0-9_]* Spacing
Keyword    <- ("if" / "else" / "while") ![A-Za-z0-9_]
```

Advantages:

- compact grammar;
- easy lookahead between lexical and syntactic levels;
- less synchronization between lexer/parser.

Possible disadvantages:

- repetitive spacing rules;
- performance;
- less separated lexical diagnostics;
- subtle interactions with keywords.

---

## 13. Correct Example: Arithmetic Expressions

A classic PEG formulation without left recursion:

```peg
Expression <- Term (("+" / "-") Term)*
Term       <- Factor (("*" / "/") Factor)*
Factor     <- Number / "(" Expression ")"
Number     <- [0-9]+ ("." [0-9]+)?
```

This grammar encodes:

- `*` and `/` with higher precedence than `+` and `-`;
- parentheses;
- associativity to be reconstructed when building the AST.

Example:

```text
2 + 3 * 4
```

Expected AST:

```text
Add
├── Number(2)
└── Multiply
    ├── Number(3)
    └── Number(4)
```

and not:

```text
Multiply
├── Add
│   ├── Number(2)
│   └── Number(3)
└── Number(4)
```

---

## 14. Left Recursion: The Modern Nuance

### 14.1 The Classic Problem

A directly left-recursive rule:

```peg
Expr <- Expr "+" Term / Term
```

With a naive recursive descent parser, `Expr` is called before consuming anything:

```text
Expr
└── Expr
    └── Expr
        └── Expr
            ...
```

This leads to infinite recursion.

### 14.2 Traditional Rewriting

```peg
Expr <- Term ("+" Term)*
```

### 14.3 What Has Changed

Several modern implementations can handle left recursion via specialized algorithms.

Examples:

- **CPython/pegen**, introduced by PEP 617;
- **TatSu**, where left recursion is enabled by default;
- **Ohm**, which announces full support for left recursion.

Therefore, the statement:

> "PEGs do not allow left recursion"

is too absolute.

Correct formulation:

> The classical PEG semantics implemented by naive recursive descent does not directly handle left recursion; several modern engines add an algorithm that supports it.

---

## 15. Indirect Left Recursion

Example:

```peg
A <- B "x" / "a"
B <- C "y" / "b"
C <- A "z" / "c"
```

Left recursion can pass through multiple rules.

An engine that only supports direct left recursion may not be sufficient.

CPython/pegen can handle direct, indirect, and hidden forms described in PEP 617.

---

## 16. Operator Associativity

For:

```text
10 - 3 - 2
```

left associativity yields:

```text
(10 - 3) - 2 = 5
```

right associativity yields:

```text
10 - (3 - 2) = 9
```

A rule:

```peg
Expr <- Number ("-" Number)*
```

often produces a flat structure:

```text
[10, "-", 3, "-", 2]
```

The semantic code must then build the AST from left to right.

Pseudocode:

```python
node = first
for operator, rhs in rest:
    node = Binary(operator, node, rhs)
return node
```

With an engine that supports left recursion:

```peg
Expr <- Expr "-" Number / Number
```

can directly reflect the desired associativity.

---

## 17. Operator Precedence

A simple method is to create a level per precedence:

```peg
Expression <- Comparison
Comparison <- Additive (("<" / ">" / "==") Additive)*
Additive   <- Multiplicative (("+" / "-") Multiplicative)*
Multiplicative <- Unary (("*" / "/") Unary)*
Unary      <- ("+" / "-") Unary / Primary
Primary    <- Number / Identifier / "(" Expression ")"
```

This approach is:

- readable;
- portable;
- easy to test;
- compatible with engines without left recursion.

---

## 18. Ordered Choice and Common Prefixes

Grammar:

```peg
Statement <- Assignment / Call
Assignment <- Identifier "=" Expression
Call       <- Identifier "(" Arguments? ")"
```

Both alternatives start with `Identifier`.

This is not necessarily a problem: the parser can try `Assignment`, fail after the identifier, backtrack, and then try `Call`.

But if the grammar is large:

- it may cost time;
- it may complicate errors;
- memoization may become useful.

We can factor:

```peg
Statement <- Identifier ("=" Expression / "(" Arguments? ")")
```

But factorization is not always clearer. Do not sacrifice readability without measure.

---

## 19. Commit / cut

Some parsers add a **commit** or **cut** operator.

In CPython's PEG grammar, `~` essentially means:

> commit to the current alternative; if the rest fails, fail the rule without trying subsequent alternatives.

Conceptual example:

```peg
Assignment <- Identifier "=" ~ Expression
```

Once `=` is recognized, it is reasonable to consider that an assignment is being parsed.

Benefits:

- less backtracking;
- sometimes more precise errors;
- explicit intention.

Risks:

- placing the cut too early may reject valid input;
- syntax is not standardized across parsers.

---

## 20. Semantic actions: grammar or code?

Two main philosophies exist.

### 20.1 Integrated actions

Some generators allow code within the grammar:

```text
rule = left:term "+" right:term { return left + right; }
```

Advantages:

- compact;
- direct generation of the result.

Disadvantages:

- grammar coupled to the target language;
- actions hard to reuse;
- syntax and semantic tests mixed;
- security if the grammar is unreliable.

### 20.2 Separated semantics

Ohm explicitly separates recognition and semantic actions.

This architecture can also be adopted manually:

```text
source
  ▼
parse
  ▼
CST / capture tree
  ▼
transform
  ▼
AST métier
```

This separation is often preferable for a durable language.

---

## 21. CST, parse tree, and AST

### 21.1 CST

The *Concrete Syntax Tree* retains many syntactic details:

```text
(
2
+
3
)
```

### 21.2 AST

The *Abstract Syntax Tree* removes purely grammatical details:

```text
Add(Number(2), Number(3))
```

### 21.3 Avoid accidentally making the AST depend on the grammar

A refactored grammar should not necessarily break:

- the compiler;
- the interpreter;
- the formatter;
- analysis tools.

Define a stable AST model and build it explicitly.

---

## 22. Python AST example

```python
from dataclasses import dataclass

class Expr:
    pass

@dataclass(frozen=True)
class Number(Expr):
    value: float

@dataclass(frozen=True)
class Binary(Expr):
    op: str
    left: Expr
    right: Expr
```

For:

```text
2 + 3 * 4
```

we want:

```python
Binary(
    "+",
    Number(2),
    Binary("*", Number(3), Number(4)),
)
```

The AST must represent **semantics**, not unnecessary parentheses or auxiliary rules.

---

## 23. Source location

For good diagnostics, preserve:

- start offset;
- end offset;
- line;
- column;
- optionally file/source.

Example:

```python
@dataclass(frozen=True)
class Span:
    start: int
    end: int
    line: int
    column: int
```

Then:

```python
@dataclass(frozen=True)
class Name(Expr):
    value: str
    span: Span
```

This facilitates:

- errors;
- IDE/LSP;
- highlighting;
- refactoring;
- source maps;
- compilation diagnostics.

---

## 24. Error handling: a historical weak point

A parser with significant backtracking may fail many times before the final failure.

Avoid messages like:

```text
parse failed
```

Prefer:

```text
config.dsl:18:12: expected ')' after argument list
    deploy(host, port
               ^
```

### 24.1 Furthest failure position

A classic strategy is to keep:

- the furthest failure position;
- the set of expected terminals/rules at that position.

### 24.2 Dedicated error rules

CPython uses `invalid_*` rules in a second pass to improve certain messages without degrading the main grammar.

### 24.3 Synchronization

For an interactive language, one can attempt to resume after:

- `;`;
- end of line;
- `}`;
- top-level keyword.

Error recovery is generally **parser- and language-specific**.

---

## 25. Do not mask errors with overly general alternatives

Bad example:

```peg
Value <- Specific / .+
```

The second alternative accepts almost everything.

Consequences:

- errors reported too late;
- inconsistent AST;
- typos accepted as generic text.

Prefer an explicit recovery rule, separate from the normal grammar.

---

## 26. Comments

### 26.1 Line comments

```peg
LineComment <- "//" (!"\n" .)* ("\n" / EOF)
```

### 26.2 Block comments (non-nested)

```peg
BlockComment <- "/*" (!"*/" .)* "*/"
```

### 26.3 Nested comments

They require a recursive rule if the language allows them:

```peg
BlockComment <- "/*" (BlockComment / !"*/" .)* "*/"
```

Test with:

```text
/* outer /* inner */ outer */
```

---

## 27. String literals

A realistic string must handle:

- delimiter;
- escapes;
- Unicode;
- line breaks allowed or not;
- error on unclosed string.

Generic example:

```peg
String <- '"' Character* '"'
Character <- Escape / !('"' / "\\" / "\n" / "\r") .
Escape <- "\\" (['"\\/bfnrt] / UnicodeEscape)
UnicodeEscape <- "u" Hex Hex Hex Hex
Hex <- [0-9A-Fa-f]
```

For real JSON, follow RFC 8259 and Unicode requirements exactly instead of inventing an approximate variant.

---

## 28. Unicode Identifiers

The rule:

```peg
[A-Za-z_] [A-Za-z0-9_]*
```

is intentionally ASCII.

For a Unicode language, decide:

- which Unicode categories are allowed;
- NFC/NFKC normalization or none;
- homoglyphs;
- keywords;
- targeted Unicode version.

Do not assume that `[A-Za-z]` represents a "universal letter".

---

## 29. Keywords and Identifiers

Example:

```peg
Keyword <- ("if" / "else" / "while") !IdentifierContinue
Identifier <- !Keyword IdentifierStart IdentifierContinue*
```

Why the lookahead after the keyword?

Without:

```text
ifconfig
```

could start with the keyword `if`.

---

## 30. Operators Sharing a Prefix

Always consider the ordered choice.

Bad order:

```peg
Operator <- "<" / "<="
```

Better order:

```peg
Operator <- "<=" / "<"
```

Same principle for:

```text
=
==
=>
===
```

or:

```text
>
>>
>>=
```

A long/specific alternative often needs to precede its prefix version, unless otherwise designed.

---

## 31. Separated Lists

Conceptual form:

```peg
Arguments <- Expression ("," Expression)*
```

Optional:

```peg
Arguments?
```

Trailing comma:

```peg
Arguments <- Expression ("," Expression)* ","?
```

With spaces:

```peg
COMMA <- "," Spacing
Arguments <- Expression (COMMA Expression)* COMMA?
```

Some engines provide a native separated list operator.

---

## 32. Nested Structures

Mini-JSON example:

```peg
Document <- Spacing Value EOF
Value    <- Object / Array / String / Number / True / False / Null
Object   <- "{" Spacing Members? "}" Spacing
Members  <- Pair ("," Spacing Pair)*
Pair     <- String ":" Spacing Value
Array    <- "[" Spacing Elements? "]" Spacing
Elements <- Value ("," Spacing Value)*
True     <- "true" Spacing
False    <- "false" Spacing
Null     <- "null" Spacing
```

This educational example is not a complete JSON implementation: numbers, strings, and Unicode must conform to the actual specification.

---

## 33. Parsing an Indentation-Sensitive Language

A pure character-based PEG does not magically simplify Python-style indentation semantics.

Approaches:

1. Pre-lex `INDENT` / `DEDENT`;
2. Specialized parser state;
3. Engine extension;
4. Column-sensitive rules if the engine supports it.

Ohm v17, for example, offers experimental support for indentation-sensitive languages.

Do not present this capability as a universal property of PEGs.

---

## 34. PEG vs Regex

| Need | Regex | PEG |
|---|---|---|
| Local pattern | excellent | possible |
| Recursive nesting | limited / engine-dependent | natural |
| Syntax priority | cumbersome | natural |
| AST | non-native | natural |
| Lookahead | often yes | yes |
| Multi-rule grammar | weak | yes |
| Structured diagnostics | limited | possible |
| Complete language | discouraged | suitable |

A PEG does not replace regex: it can even use regex or character classes for simple tokens.

---

## 35. PEG vs LL

An LL parser:

- descends from the start rule;
- chooses productions with a bounded lookahead according to the LL(k) class;
- benefits from well-established theory and tools.

PEG:

- ordered choice;
- arbitrary syntax lookahead via predicates;
- controlled backtracking;
- often very close to recognition code.

CPython replaced its old LL(1) generator with PEG to lift grammar expression constraints and reduce certain workarounds.

---

## 36. PEG vs LR/LALR

LR parsers:

- are top-down;
- recognize a large class of CFG grammars;
- use state tables and shift/reduce or reduce/reduce conflicts;
- have historically been used for compilers.

PEG:

- is mentally top-down in its model;
- has no equivalent ambiguities or table conflicts;
- replaces concurrent alternatives with an explicit order.

Do not ask "which is more powerful?" without specifying:

- language class;
- extensions;
- performance;
- diagnostics;
- maintenance;
- tooling.

---

## 37. PEG vs Earley/GLR

Earley and GLR are useful when:

- the CFG grammar must remain ambiguous;
- multiple parses must be preserved;
- you want to accept a large class of CFGs without imposing an ordered choice.

PEG is preferable when:

- the language is machine-oriented;
- a single deterministic interpretation is desired;
- the order of choices is acceptable as part of the specification.

---

## 38. PEG and ANTLR

ANTLR is a parser generator with its own grammar model and adaptive algorithms; it is not simply "a PEG engine".

Compare based on requirements:

- target languages;
- IDE/tooling;
- visitors/listeners;
- ecosystem;
- error messages;
- license;
- code generation;
- deployment constraints.

Do not label all modern descendant parsers as PEG.

---

## 39. PEG in CPython

Since **Python 3.9**, CPython uses the new PEG parser proposed by **PEP 617**.

The official grammar is located in:

```text
Grammar/python.gram
```

Python's documentation publishes a version of this grammar.

It shows important extensions:

- ordered choice;
- repetitions;
- lookahead;
- left recursion supported;
- `~` as *cut*;
- actions producing internal AST objects directly;
- `invalid_*` rules for diagnostics.

> [!important]
> The syntax of `python.gram` is a **pegen syntax**, not a universal PEG standard.

---

## 40. Simplified pegen Example

Style inspired by CPython's syntax:

```peg
expr:
    | expr '+' term
    | expr '-' term
    | term

term:
    | term '*' factor
    | term '/' factor
    | factor

factor:
    | NUMBER
    | '(' expr ')'
```

This form is made possible by the left recursion support of the generator.

In a classic PEG engine without this support, rewrite:

```peg
expr <- term (("+" / "-") term)*
term <- factor (("*" / "/") factor)*
```

---

## 41. TatSu for Python

**TatSu** compiles an EBNF/PEG-style grammar into a Python parser and can also directly parse a grammar in memory.

Typical installation:

```bash
python -m pip install TatSu
```

Example:

```python
import tatsu

grammar = r'''
@@grammar::Calc
@@whitespace :: /\s*/

start = expression $ ;
expression = term { ('+' | '-') term }* ;
term = factor { ('*' | '/') factor }* ;
factor = number | '(' expression ')' ;
number = /\d+(?:\.\d+)?/ ;
'''

ast = tatsu.parse(grammar, "2 + 3 * 4")
print(ast)
```

TatSu's syntax is not Ford's canonical PEG notation. Check its documentation for:

- regex;
- captures;
- AST;
- semantics;
- directives;
- lists;
- errors;
- parser generation.

---

## 42. Left Recursion with TatSu

TatSu supports direct and indirect left recursion, enabled by default in current versions.

Conceptual example:

```text
expression =
    | expression '+' term
    | term
    ;
```

Support can be disabled via configuration:

```python
config.left_recursion = False
```

Always test the produced AST, as left recursion directly affects associativity.

---

## 43. Parsimonious

**Parsimonious** is a Python library offering a concise PEG notation.

Example style:

```python
from parsimonious.grammar import Grammar

grammar = Grammar(r'''
    expr   = term (addop term)*
    term   = factor (mulop factor)*
    factor = number / "(" expr ")"
    number = ~r"[0-9]+(?:\.[0-9]+)?"
    addop  = "+" / "-"
    mulop  = "*" / "/"
''')
```

For a new project, compare its activity, needs, and performance with TatSu and other solutions before choosing.

---

## 44. Arpeggio

**Arpeggio** is another Python-oriented PEG engine, notably used in the textX ecosystem.

It may be interesting when:

- the grammar is built in Python;
- you use textX to create a DSL;
- integration into the Arpeggio ecosystem is useful.

Do not choose a library solely because it appears in an old tutorial: check maintenance, supported Python version, and AST model.

---

## 45. Peggy: successor of PEG.js

For JavaScript/TypeScript, **Peggy** is the actively maintained successor of PEG.js.

In 2026, Peggy **5.1.0** is available.

Installation:

```bash
npm install peggy
```

CLI:

```bash
npx peggy grammar.peggy -o parser.js
```

Simplified example:

```pegjs
start
  = head:number tail:(_ op:("+" / "-") _ number)* {
      return tail.reduce((acc, item) => {
        const op = item[1];
        const rhs = item[3];
        return op === "+" ? acc + rhs : acc - rhs;
      }, head);
    }

number
  = digits:[0-9]+ { return Number(digits.join("")); }

_ = [ \t\n\r]*
```

JavaScript actions are part of the generated parser: an unreliable Peggy grammar must therefore be treated as **code**.

---

## 46. PEG.js vs Peggy

PEG.js had significant historical importance in the JavaScript ecosystem.

For a current project:

- prefer Peggy's documentation;
- do not install an old package just because a course mentions "PEG.js";
- check syntax and API differences;
- gradually migrate existing grammars.

The original note mentioned PEG.js without specifying this ecosystem shift: this information had become misleading.

---

## 47. Ohm/JS

**Ohm** is a JavaScript/TypeScript toolkit based on a variant of PEG.

Important feature: Ohm **separates grammar from semantic actions**.

Grammar:

```ohm
Arithmetic {
  Exp = AddExp
  AddExp = AddExp "+" MulExp  -- plus
         | MulExp
  MulExp = MulExp "*" PriExp  -- times
         | PriExp
  PriExp = number
         | "(" Exp ")"
  number = digit+
}
```

Then semantic operations are defined separately.

This separation facilitates:

- multiple interpretations of the same tree;
- pretty-printer;
- evaluation;
- compilation;
- static analysis;
- grammar maintenance.

---

## 48. Ohm and left recursion

Ohm supports left recursion, which allows writing grammars naturally:

```ohm
AddExp = AddExp "+" MulExp -- plus
       | MulExp
```

The Ohm ecosystem also worked in 2026 on a new generation of engine compiling grammars to WebAssembly in the v18 beta branch.

Do not rely on a beta feature in production without verifying its stability at deployment time.

---

## 49. pest in Rust

**pest** is a PEG parser for Rust.

Example style:

```pest
number = @{ ASCII_DIGIT+ }

expression = {
    number ~ (operator ~ number)*
}

operator = { "+" | "-" }
```

The pest documentation particularly emphasizes:

- the deterministic nature of PEGs;
- greedy/possessive repetition;
- the importance of order;
- the fact that you shouldn't reason exactly like with backtracking regex.

For Rust projects, compare pest with:

- chumsky;
- nom;
- winnow;
- lalrpop;
- tree-sitter depending on the goals.

Not all are PEG engines.

---

## 50. Tree-sitter is not a PEG

Tree-sitter is very useful for:

- incremental parsing;
- editors;
- syntax highlighting;
- code analysis while typing.

But it shouldn't be presented as a standard PEG engine.

If the primary need is:

```text
éditeur + parse incrémental + arbre tolérant aux erreurs
```

Tree-sitter may be more suitable than a traditional PEG generator.

---

## 51. Which tool to choose?

| Context | Tool to consider |
|---|---|
| understanding the Python parser | CPython pegen / PEP 617 |
| Python DSL | TatSu |
| existing minimal Python grammar | Parsimonious / Arpeggio to evaluate |
| JS/TS with parser generation | Peggy |
| JS/TS with separate semantics | Ohm |
| Rust PEG | pest |
| incremental IDE | Tree-sitter rather than a classic PEG |
| very specific and small parser | manual recursive descent possible |

The right choice depends on:

- target runtime;
- grammar size;
- code generation;
- performance;
- diagnostics;
- left recursion;
- AST/CST;
- incrementality;
- license;
- maintenance;
- security.

---

## 52. Building a DSL: recommended architecture

```text
fichier source
    │
    ▼
normalisation d'entrée
    │
    ▼
parseur PEG
    │
    ▼
CST / captures
    │
    ▼
construction AST
    │
    ▼
validation sémantique
    │
    ▼
IR / modèle métier
    │
    ├──► interprétation
    ├──► génération de code
    ├──► validation
    └──► documentation
```

Do not put all validations in the grammar.

---

## 53. Syntax vs semantics

Grammar:

```peg
Port <- [0-9]+
```

Syntactically:

```text
99999
```

is a number.

But a TCP/UDP port must satisfy:

```text
0 <= port <= 65535
```

This constraint is **semantic**.

Code:

```python
def validate_port(value: int) -> int:
    if not 0 <= value <= 65535:
        raise ValueError("port hors plage")
    return value
```

Separate:

- shape recognition;
- business validation.

---

## 54. Do not turn the grammar into a business programming language

Anti-pattern:

```text
Grammar = syntaxe + accès DB + appels HTTP + permissions + logique métier
```

Prefer:

```text
Grammar -> AST -> semantic validation -> business logic
```

Benefits:

- isolated tests;
- deterministic parser;
- security;
- reusability;
- clearer error messages.

---

## 55. Unit tests for rules

Test each important rule separately if the tool allows it.

Examples:

```python
VALID_IDENTIFIERS = [
    "x",
    "hello_world",
    "value2",
]

INVALID_IDENTIFIERS = [
    "2value",
    "hello-world",
    "",
]
```

Test:

- success;
- failure;
- full consumption;
- AST result;
- error position.

---

## 56. Grammar tests

For an expression:

```text
1
1 + 2
1 + 2 * 3
(1 + 2) * 3
1 - 2 - 3
-4
foo + bar
```

Invalid cases:

```text
+
1 +
(1 + 2
1 **
1 2
```

Do not test only happy cases.

---

## 57. Property-based testing

With Hypothesis in Python, you can generate:

- integers;
- expression trees;
- strings;
- sequences of tokens.

Particularly powerful approach:

```text
AST aléatoire
  ▼
pretty-print
  ▼
parse
  ▼
AST obtenu
```

Property:

```text
parse(print(ast)) == ast
```

or, if normalization changes the tree:

```text
eval(parse(print(ast))) == eval(ast)
```

---

## 58. Fuzzing

A parser often handles unreliable inputs.

Fuzzer:

- random bytes;
- unusual Unicode;
- extreme depths;
- unclosed parentheses;
- huge strings;
- nested comments;
- ambiguous repetitions;
- sequences forcing lots of backtracking.

Goals:

- no crash;
- no infinite loop;
- reasonable memory bounds;
- stable diagnostics;
- no unexpected code execution.

---

## 59. Security: recursion depth

Malicious input:

```text
((((((((((((((((((((((((((((((((((1))))))))))))))))))))))))))))))))))
```

or a version with several million levels.

Risks:

- stack overflow;
- `RecursionError`;
- excessive memory usage;
- denial of service.

Plan:

- maximum source size;
- maximum depth;
- timeouts depending on context;
- parsing in an isolated process for hostile data if necessary.

---

## 60. Security: Unreliable grammars

A Peggy grammar containing JavaScript actions can execute code.

A grammar generating Python can also inject code depending on the engine.

Therefore:

> [!danger]
> A grammar with executable semantic actions must be treated as **source code**, not as a simple configuration file.

Do not compile/execute a grammar received from an untrusted user in the same privilege context.

---

## 61. Security: ReDoS and PEG

PEG does not automatically imply the same risks as classic backtracking regex engines, but this does not mean "no possible DoS."

Risks:

- significant backtracking without memoization;
- memoization consuming large amounts of memory;
- expensive semantic actions;
- deeply nested inputs;
- pathological structures;
- poorly designed grammars.

Always measure with adversarial inputs.

---

## 62. Measuring performance

Avoid:

```text
"ce parser est linéaire donc il est rapide"
```

Measure:

- total time;
- maximum memory;
- allocations;
- depth;
- number of failures/backtracks if available;
- AST generation;
- grammar startup/compilation.

Benchmark suite:

```text
1 KiB
10 KiB
100 KiB
1 MiB
10 MiB
```

and adversarial cases.

---

## 63. Parse on every request or compile once?

Bad:

```python
def handle(text):
    parser = compile_grammar(GRAMMAR)
    return parser.parse(text)
```

Prefer:

```python
PARSER = compile_grammar(GRAMMAR)

def handle(text):
    return PARSER.parse(text)
```

if the engine allows safe reuse of the parser.

Distinguish:

- grammar compilation;
- document parsing.

---

## 64. Profiling

In Python:

```bash
python -m cProfile -o profile.out parse_dataset.py
```

Then:

```bash
python -m pstats profile.out
```

Measure separately:

- file reading;
- parsing;
- AST;
- semantic validation;
- serialization.

Otherwise, you risk optimizing the wrong step.

---

## 65. Common mistake: confusing "greedy" and "ordered choice"

Two different concepts:

### Greedy repetition

```peg
A*
```

consumes as many `A` as possible according to the engine's semantics.

### Ordered choice

```peg
A / B
```

prefers `A` if `A` succeeds.

A grammar can exhibit both behaviors simultaneously.

---

## 66. Common mistake: forgetting prefixes

```peg
Type <- "int" / "integer"
```

may match `int` before `integer`.

Prefer:

```peg
Type <- "integer" / "int"
```

or enforce a boundary:

```peg
Type <- ("integer" / "int") !IdentifierContinue
```

---

## 67. Common mistake: forgetting `EOF`

Parse:

```text
12 + 3 garbage
```

If the start rule accepts:

```text
12 + 3
```

without checking the end, the system may consider the document valid.

Always know whether the API:

- requires full consumption;
- or allows a prefix match.

---

## 68. Common mistake: placing the generic fallback too early

Bad:

```peg
Value <- Text / Number / Boolean
Text  <- .+
```

`Text` captures everything and renders other alternatives dead.

Better:

```peg
Value <- Number / Boolean / Text
```

with a sufficiently bounded `Text`.

---

## 69. Common mistake: forgetting that order changes semantics

Dangerous refactoring:

```diff
- Rule <- LongSpecific / ShortGeneric
+ Rule <- ShortGeneric / LongSpecific
```

In a CFG, reformatting alternatives may seem neutral.

In a PEG, it can change the recognized language.

Therefore, the order of alternatives deserves:

- tests;
- code review;
- comments when subtle.

---

## 70. Common mistake: semantic action with side effects during backtracking

Conceptual dangerous example:

```text
alternative A:
    incrementer compteur global
    puis échouer
alternative B:
    réussir
```

If the engine executes the action before knowing the alternative is definitively chosen, the side effect may survive backtracking.

Avoid during parsing:

- database writes;
- HTTP calls;
- global mutations;
- file writes;
- irreversible event emissions.

Build a pure structure first, then execute side effects.

---

## 71. Common mistake: relying on the exact form of the CST

If the grammar:

```peg
Args <- Expr ("," Expr)*
```

is refactored to:

```peg
Args <- Expr MoreArgs*
MoreArgs <- "," Expr
```

the CST may change without the language changing.

Decouple business logic from the CST via a step.

```text
CST -> AST stable
```

---

## 72. Versioning a grammar

A grammar is code.

Version:

```text
grammar/
├── language.peg
├── tests/
│   ├── valid/
│   └── invalid/
├── ast.py
├── semantics.py
└── README.md
```

Typical commit:

```text
parser: add optional trailing comma to argument lists
```

The grammar diff should be reviewed as a behavior change.

---

## 73. Golden tests

Input:

```text
sum(1, 2 * 3)
```

Expected file:

```json
{
  "type": "Call",
  "name": "sum",
  "args": [
    {"type": "Number", "value": 1},
    {
      "type": "Multiply",
      "left": {"type": "Number", "value": 2},
      "right": {"type": "Number", "value": 3}
    }
  ]
}
```

The test compares the produced AST to the golden.

Use with caution: golden files should be easy to read and intentionally update.

---

## 74. Differential tests

When migrating from an old parser to a PEG:

```text
ancien_parser(source) -> AST1
nouveau_parser(source) -> AST2
```

Compare on a real corpus:

```text
normalize(AST1) == normalize(AST2)
```

Then analyze the divergences.

This is an excellent strategy for a major grammar migration.

---

## 75. Regression corpus

Keep:

- valid real files;
- historical bugs;
- common syntax errors;
- Unicode cases;
- large files;
- pathological cases.

Directory structure:

```text
tests/corpus/
├── valid/
├── invalid/
├── regressions/
└── adversarial/
```

Each fixed parser bug should ideally add a regression case.

---

## 76. Grammar linter

Look for:

- unused rules;
- unreachable alternatives;
- repetitions that can succeed without consuming;
- unsupported recursions;
- poorly ordered prefix choices;
- overly generic fallbacks;
- duplication;
- overly large rules.

Some generators detect part of these issues; complement with tests and review.

---

## 77. Danger: repetition of a nullable expression

If `A` can succeed without consuming:

```peg
A <- "x"?
```

then:

```peg
A*
```

is problematic: `A` can succeed indefinitely without advancing.

Good parsers often detect this case.

Design rule:

> The body of a repetition should normally consume at least one symbol when it succeeds.

---

## 78. Nullability

An expression is nullable if it can succeed without consuming input.

Examples:

```peg
""       # nullable
A?       # nullable
A*       # nullable
&A       # nullable lorsqu'il réussit
!A       # nullable lorsqu'il réussit
```

But:

```peg
"x"
[0-9]
A+
```

are not necessarily nullable.

Nullability is important for:

- repetitions;
- recursion;
- loop detection;
- static grammar analysis.

---

## 79. Semantic predicates

Some parsers allow code-based tests, for example:

```text
&{ condition() }
```

This is not a universal PEG operator.

Risks:

- loss of purity;
- dependency on external state;
- memoization invalidated if result depends on state;
- difficult testing.

Use sparingly.

Ohm, for example, indicates it does not support semantic predicates in its current standard syntax.

---

## 80. Memoization and external state

Suppose:

```text
Rule(position=42)
```

succeeds if a global variable `mode == X`.

If the parser memoizes the result and `mode` changes:

```text
memo[Rule, 42]
```

may become false relative to the new state.

Correct memoization requires that the result depends on the parameters included in the cache key.

Hence the importance of grammars being as **pure** as possible.

---

## 81. Contextual parsing

Some languages require context:

- C typedefs;
- indentation;
- lexical modes;
- interpolation;
- contextual keywords.

Options:

1. contextual lexer;
2. explicit state;
3. post-parse validation;
4. enriched grammar;
5. multiple phases.

Do not force all contextual semantics into a PEG if a later phase is simpler.

---

## 82. Soft keywords

A *soft keyword* is reserved only in certain contexts.

CPython uses this concept in its modern PEG grammar.

This allows adding new syntax without immediately making a word impossible as an identifier everywhere.

The parser must sometimes decide:

```text
mot == identifiant
```

or:

```text
mot == mot-clé contextuel
```

depending on the active rule.

---

## 83. Parsing a network protocol

A PEG may suit a text-based protocol, but be cautious:

- line sizes;
- partial streams;
- framing;
- binary data;
- security;
- streaming.

If the protocol arrives in chunks:

```text
TCP chunk 1
TCP chunk 2
TCP chunk 3
```

a parser designed for a complete string may not be the right tool.

It may be preferable to have:

```text
framing/stream decoder -> PEG sur message complet
```

---

## 84. Streaming parsing

Packrat and backtracking are often designed with random access to previously received input.

Streaming raises questions:

- Can old bytes be discarded?
- Can a future alternative require going back?
- How much memory should be kept?
- How to signal "incomplete input" vs "error"?

Choose a parser engine explicitly compatible with streaming if this is a strong requirement.

---

## 85. Incremental parsing

In an IDE:

```text
utilisateur tape 1 caractère
```

Re-parsing a 5 MiB file entirely on every keystroke can be too costly.

A traditional PEG does not automatically provide incremental parsing.

Solutions:

- specialized engine;
- incremental cache;
- region-based parsing;
- Tree-sitter;
- adapted language server architecture.

---

## 86. PEG for configuration files

Good use case:

```text
server web {
    listen 8080
    tls true
}
```

The pipeline:

```text
PEG -> AST -> validation -> objet Configuration
```

Validate separately:

- port;
- duplicates;
- paths;
- certificates;
- dependencies between options.

Never open a network port directly from a parsing action.

---

## 87. PEG for a mini search language

Example:

```text
status:open AND owner:"alice" AND size>10MB
```

Grammar:

```peg
Query      <- OrExpr EOF
OrExpr     <- AndExpr (OR AndExpr)*
AndExpr    <- Primary (AND Primary)*
Primary    <- Comparison / "(" OrExpr ")"
Comparison <- Field Operator Value
```

Then transform into AST:

```text
And(
  Eq(Field("status"), "open"),
  Eq(Field("owner"), "alice"),
  Gt(Field("size"), Size(10, "MB"))
)
```

Only then compile to SQL/Elasticsearch/etc.

---

## 88. Security of a DSL compiled to SQL

Never do:

```python
sql = "SELECT * FROM t WHERE " + parsed_text
```

The parser does not replace SQL parameters.

Build:

```text
DSL -> AST -> requête paramétrée
```

Conceptual example:

```python
sql = "SELECT * FROM t WHERE owner = ?"
params = [owner]
```

Just because input has been parsed does not automatically make it safe for another language.

---

## 89. Round-trip parsing

For a formatter or refactoring tool:

```text
source
  ▼ parse
CST
  ▼ transform
CST'
  ▼ print
source'
```

An AST that discards:

- comments;
- whitespace;
- parentheses;
- style;

may be insufficient for a faithful formatter.

Choose CST/AST based on usage.

---

## 90. Pretty-printer

Do not write the pretty-printer as scattered concatenation in parser actions.

Architecture:

```text
AST -> pretty-printer -> texte
```

This enables:

- canonical formatting;
- tests `parse(print(ast))`;
- code generation;
- syntax migration.

---

## 91. Language versioning

If a DSL evolves:

```text
v1
v2
v3
```

Options:

### Separate grammars

```text
grammar_v1.peg
grammar_v2.peg
```

### Common rules + extensions

Possible with frameworks like Ohm that allow grammar extension.

### A conditional grammar

Use with caution: it can become difficult to maintain.

Prefer an explicit version in the document if possible.

---

## 92. Backward compatibility

A grammar change can:

- accept new inputs;
- reject old inputs;
- change the AST of an existing input;
- change only the error produced.

All these points can be compatibility changes.

Test a historical corpus before publishing.

---

## 93. Parser observability in production

Useful metrics:

```text
parse_requests_total
parse_errors_total
parse_duration_seconds
input_size_bytes
ast_nodes_total
```

Do not automatically log complete input content:

- secrets;
- personal data;
- tokens;
- proprietary code.

Prefer:

- hash;
- size;
- error type;
- position;
- grammar version.

---

## 94. Limiting error logs

Hostile input:

```text
10 MiB de caractères invalides
```

An error message that copies the entire file can:

- flood logs;
- expose secrets;
- slow down the service.

Limit the excerpt:

```text
N caractères avant/après la position
```

and escape control characters.

---

## 95. Stable error messages

For an API:

```json
{
  "code": "PARSE_EXPECTED_RPAREN",
  "line": 12,
  "column": 8,
  "message": "expected ')'"
}
```

Do not ask clients to parse a human-readable phrase to determine the error type.

Distinguish:

- stable code;
- localizable message;
- position;
- context.

---

## 96. Internationalization of diagnostics

The parser can produce an identifier:

```text
expected-closing-parenthesis
```

Then the interface translates:

```text
fr -> parenthèse fermante attendue
en -> expected closing parenthesis
```

This avoids embedding all i18n logic in the grammar.

---

## 97. Generated documentation

A grammar can feed:

- syntax diagrams;
- language documentation;
- highlighting;
- tests;
- partial completion.

However, PEG alone does not document:

- semantics;
- business constraints;
- recommended examples;
- compatibility;
- errors.

Maintain narrative documentation alongside.

---

## 98. Syntax Diagrams

Conceptual example:

```mermaid
flowchart LR
    E[Expression] --> T[Term]
    T --> F[Factor]
    F --> N[Number]
    F --> P[Parenthesized Expression]
```

A diagram helps understand structure but should not replace executable grammar as the source of truth.

---

## 99. Grammar as Source Code

Best practices:

- stable formatting;
- comments on non-obvious choices;
- tests;
- CI;
- versioning;
- code review;
- benchmarking;
- regression corpus.

Avoid a 10,000-line file without organization.

Split if the engine supports inclusion or composition.

---

## 100. Minimal CI

```yaml
name: parser

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.14"
      - run: python -m pip install -r requirements.txt
      - run: pytest -q
```

Add as needed per project:

- grammar linter;
- corpus tests;
- bounded fuzzing;
- regression benchmarking.

---

## 101. Regression Benchmarking

Do not require an absolute, fragile duration in CI.

Better:

- store measurement distributions;
- alert on significant regression;
- test fixed sizes;
- track memory separately.

Example:

```text
small.dsl   10 KiB
medium.dsl 100 KiB
large.dsl    1 MiB
```

---

## 102. Reproducibility

Document:

```text
parser engine version
grammar commit
runtime version
Unicode version si pertinente
options de parser
```

An AST output may change after a library update even if the grammar appears identical.

Reasonable pinning:

```text
requirements.lock
package-lock.json
Cargo.lock
```

depending on the ecosystem.

---

## 103. Migrating from a regex parser to PEG

Steps:

1. inventory regexes;
2. identify recursive structures;
3. define an AST;
4. write the start rule;
5. write tokens;
6. handle whitespace/comments;
7. add precedence;
8. test old corpus;
9. compare output;
10. gradually remove the previous parser.

Do not perform a "big bang" migration without a corpus.

---

## 104. Migrating from a CFG/ANTLR to PEG

Beware of alternatives:

```text
CFG: A | B
```

cannot be mechanically transformed into:

```peg
A / B
```

without verifying prefixes and ambiguity resolution.

Questions:

- which ambiguities were resolved by precedence?
- what conflicts existed?
- which productions share a prefix?
- what AST is expected?
- is left recursion supported?

---

## 105. Migrating PEG.js to Peggy

Plan:

1. freeze a corpus;
2. update dependencies;
3. compile grammar with Peggy;
4. compare tests;
5. verify generated modules;
6. check ESM/CommonJS;
7. check TypeScript;
8. measure performance;
9. verify errors;
10. publish with clear version.

Peggy 5 generates code targeting modern JavaScript runtimes; verify execution constraints before deploying to older environments.

---

## 106. Mini-project: Calculator

Goal:

```text
1 + 2 * (3 - 4) / 5
```

Features:

- integers and floats;
- `+ - * /`;
- parentheses;
- unary operators;
- whitespace;
- position-aware errors;
- AST;
- separate evaluator.

AST:

```python
Binary(
    "+",
    Number(1),
    Binary(
        "/",
        Binary("*", Number(2), Binary("-", Number(3), Number(4))),
        Number(5),
    ),
)
```

---

## 107. Mini-project: Configuration File

Syntax:

```text
server api {
    host "127.0.0.1"
    port 8080
    workers 4
}
```

AST:

```python
Server(
    name="api",
    host="127.0.0.1",
    port=8080,
    workers=4,
)
```

Validation:

```text
port 0..65535
workers >= 1
name unique
host valide
```

These validations should not all be encoded in the PEG.

---

## 108. Mini-project: Filter Language

Syntax:

```text
age >= 18 and country == "FR"
```

AST:

```text
And(
  Gte(Name("age"), Number(18)),
  Eq(Name("country"), String("FR"))
)
```

Next steps:

- evaluate on objects;
- compile to parameterized SQL;
- compile to Elasticsearch;
- display in UI.

The PEG remains backend-agnostic.

---

## 109. Lab 1 — Understanding Ordered Choice

Grammar:

```peg
Start <- Word EOF
Word  <- "car" / "cart"
EOF   <- !.
```

Test:

```text
car
cart
```

Questions:

1. Why might `cart` fail?
2. What happens if alternatives are reversed?
3. What role does `EOF` play?

Expected solution:

```peg
Word <- "cart" / "car"
```

or an explicit boundary strategy.

---

## 110. Lab 2 — Writing a List

Valid inputs:

```text
[]
[1]
[1,2,3]
[1, 2, 3,]
```

Goal: write:

- `List`;
- `Items`;
- `Number`;
- `Spacing`;
- `EOF`.

Then add an AST:

```python
[1, 2, 3]
```

---

## 111. Lab 3 — Operator Precedence

Input:

```text
1 + 2 * 3 - 4 / 2
```

Result:

```text
(1 + (2 * 3)) - (4 / 2)
```

Write levels:

```text
Expression
Additive
Multiplicative
Primary
```

Add:

```text
(1 + 2) * 3
```

and verify that parentheses change the AST.

---

## 112. Lab 4 — Add unary operators

Inputs:

```text
-1
+2
--3
-(1 + 2)
```

Rule:

```peg
Unary <- ("+" / "-") Unary / Primary
```

Discuss:

- right recursion;
- AST;
- precedence relative to `*`;
- behavior of `--3`.

---

## 113. Lab 5 — Keyword vs identifier

The language has:

```text
if
else
```

but accepts:

```text
ifconfig
elsewhere
```

Write:

```peg
Keyword
IdentifierStart
IdentifierContinue
Identifier
```

with lookahead to respect boundaries.

---

## 114. Lab 6 — Escaped strings

Support:

```text
"hello"
"hello\\nworld"
"quote: \\""
```

Reject:

```text
"unterminated
```

Then distinguish:

- lexical parsing;
- escape decoding;
- AST value.

---

## 115. Lab 7 — Targeted diagnostics

Input:

```text
sum(1, 2
```

Instead of:

```text
parse error
```

produce:

```text
line 1, column 9: expected ')'
```

Store:

- position;
- expected token;
- context.

---

## 116. Lab 8 — Compare without and with left recursion

Portable version:

```peg
Expr <- Term ("-" Term)*
```

Engine-compatible version:

```peg
Expr <- Expr "-" Term / Term
```

Test:

```text
10 - 3 - 2
```

Compare:

- CST;
- AST;
- associativity;
- simplicity of semantic actions.

---

## 117. Lab 9 — Measure backtracking

Create alternatives with common prefix:

```peg
Rule <- "aaaaaaaaab" / "aaaaaaaaac" / "aaaaaaaaad"
```

Generalize on a large input.

Compare:

- unfactored version;
- factored version;
- memoization;
- cut if engine-compatible.

Conclude only after measurement.

---

## 118. Lab 10 — Fuzzing

Minimum properties:

```text
le parser ne crash pas
le parser termine dans une limite raisonnable
les positions d'erreur restent valides
aucun AST invalide n'est produit
```

Generate:

- Unicode;
- empty strings;
- parentheses;
- delimiters;
- large numbers;
- progressive depths.

---

## 119. Design checklist

Before writing the grammar:

- [ ] What language is being recognized?
- [ ] Should the entire document be recognized?
- [ ] What AST do we want to produce?
- [ ] Are spaces significant?
- [ ] Are comments preserved?
- [ ] Is Unicode necessary?
- [ ] Is the grammar versioned?
- [ ] Does the engine support left recursion?
- [ ] Does the engine use memoization?
- [ ] Is incremental parsing needed?
- [ ] Are inputs unreliable?

---

## 120. Rule checklist

For each rule:

- [ ] Can it succeed without consuming?
- [ ] Is it repeated?
- [ ] Does it share a prefix with another alternative?
- [ ] Is the order of choices intentional?
- [ ] Should it capture an AST node?
- [ ] Should it preserve a span?
- [ ] Are invalid cases tested?
- [ ] Does its name express a clear syntactic concept?

---

## 121. Pre-production checklist

- [ ] Real corpus tested;
- [ ] Readable errors;
- [ ] Size limits;
- [ ] Depth limits;
- [ ] Fuzzing;
- [ ] Benchmark;
- [ ] Memory measured;
- [ ] Engine version locked;
- [ ] Semantic actions without side effects during backtracking;
- [ ] Logs without sensitive data;
- [ ] Versioned AST;
- [ ] Regression tests.

---

## 122. Common misconceptions table

| Common misconception | Correction |
|---|---|
| "PEG = EBNF" | PEG has a recognition semantics and a specific ordered choice |
| "`/` works like `|` in any CFG" | no, PEG choice is prioritized |
| "a PEG is ambiguous if two alternatives match" | order decides, so only one result is kept |
| "no ambiguity = no bug" | poor precedence can recognize the wrong language |
| "PEG always forbids left recursion" | classic implementations do; several modern engines support it |
| "PEG = packrat" | packrat is a memoization strategy, not the definition of PEG |
| "packrat = free memory" | memoization can be costly |
| "a PEG parser replaces all validation" | business constraints remain semantic |
| "PEG.js is the current JS choice" | Peggy is its actively maintained successor |
| "successful parse = safe input" | a parsed input can still be dangerous for SQL, shell, HTML, etc. |

---

## 123. Operational summary

A modern PEG is understood through six key ideas:

```text
1. reconnaissance descendante
2. choix ordonné
3. répétitions possessives/gourmandes
4. lookahead sans consommation
5. backtracking éventuellement mémoïsé
6. AST et sémantique à concevoir explicitement
```

The most important rule:

> **In PEG, order is semantic.**

The second:

> **Do not confuse PEG with packrat, syntax with semantics, or an tool notation with the PEG formalization itself.**

And the third, important in 2026:

> **Left recursion is no longer a universal practical impossibility: verify the capabilities of your chosen engine.**

---

## 124. Primary References

### PEG Theory

- Bryan Ford, *Parsing Expression Grammars: A Recognition-Based Syntactic Foundation*, POPL 2004: https://bford.info/pub/lang/peg/
- Bryan Ford, Packrat work: https://pdos.csail.mit.edu/~baford/packrat/

### CPython / pegen

- PEP 617 — *New PEG parser for CPython*: https://peps.python.org/pep-0617/
- Current Python grammar: https://docs.python.org/3/reference/grammar.html
- CPython repository, `Grammar/python.gram`: https://github.com/python/cpython/blob/main/Grammar/python.gram

### Python

- TatSu: https://tatsu.readthedocs.io/
- TatSu — left recursion: https://tatsu.readthedocs.io/en/stable/left_recursion.html
- Parsimonious: https://github.com/erikrose/parsimonious
- Arpeggio: https://textx.github.io/Arpeggio/

### JavaScript / TypeScript

- Peggy: https://peggyjs.org/
- Peggy, versions: https://github.com/peggyjs/peggy/releases
- Ohm: https://ohmjs.org/
- Ohm, syntax: https://ohmjs.org/docs/syntax-reference

### Rust

- pest: https://pest.rs/
- pest PEG introduction: https://pest.rs/book/grammars/peg.html

---

## 125. Further Reading

Advanced topics to study next:

- left recursion algorithms for PEG;
- selective memoization;
- bounded packrat;
- incremental parsing;
- error recovery;
- error labeling;
- island grammars;
- scannerless parsing;
- extensible grammars;
- parser combinators;
- generalized parsing;
- Tree-sitter;
- language servers;
- source-to-source transformations;
- pretty-printing and round-trip parsing.

Useful internal links:

- [[Regex]]
- [[Python]]
- [[Javascript]]
- [[C++]]
- [[Architecture des logiciels]]
- [[Design patterns]]
- [[Tests]]
