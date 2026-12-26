---
schema_version: 1
uid: 01M02EX5C734A2D1Z3Y54GZR5G
titre: Regex
aliases:
- Expressions régulières
- Expressions rationnelles
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- expressions-regulieres
- traitement-de-texte
resume: 'Comprehensive course on regular expressions: theory, syntaxes, engines, Unicode, captures, lookarounds, substitutions, Python, JavaScript, POSIX, Vim, PCRE2, performance, ReDoS, security, and best practices.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-12-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C7PYFHMG5GYPFKVD8D
empreinte_source: ef58e32952514bd944115c2b8c1026f3
---
# Regular Expressions — Regex

> [!abstract] Objective
> Write, read, and test regular expressions while understanding the underlying engine (Python `re`, ECMAScript, PCRE2, RE2): classes, quantifiers, groups, anchors, assertions, possessive quantifiers, and atomic groups, Unicode, performance, catastrophic backtracking, security, and usage in Python, JavaScript, and command line.

See also: [[Python]], [[Javascript]], [[Sécurité avec Python]], [[git]].

A **regular expression** (_regular expression_, often abbreviated **regex** or **regexp**) describes a text pattern.

It can be used to:

- search for occurrences;
- validate the **structure** of a string;
- extract substrings;
- split text;
- replace or reorganize fragments;
- analyze logs;
- filter files;
- perform repetitive transformations in an editor;
- build certain lexical analyzers.

But a regex is **neither a universal parser** nor a complete business validation mechanism.

> [!important]
> There is no single regex syntax. An expression valid in Python may be invalid in `grep`, JavaScript, Vim, PCRE2, or RE2.

This course therefore consistently distinguishes between:

1. **regular expressions in the theoretical sense**;
2. POSIX BRE/ERE syntax;
3. Perl-style syntax engines, such as Python or PCRE2;
4. JavaScript;
5. Vim/Neovim;
6. Engines designed to avoid pathological backtracking, such as RE2.

## Objectives

By the end of this course, we should be able to:

- read a regex without considering it as a sequence of mysterious symbols;
- build a pattern incrementally;
- choose between partial search and full match;
- use groups, captures, alternations, and quantifiers;
- employ lookarounds when available;
- understand differences between engines;
- write correct Unicode regexes;
- use regexes in Python, JavaScript, GNU `grep`, `sed`, and Vim;
- avoid unnecessarily complex regexes;
- diagnose **catastrophic backtracking**;
- prevent **ReDoS** attacks;
- know when **not to use a regex**.

---

# Table of Contents

1. History and foundations
2. A regex only makes sense with its engine
3. The right mental model: searching for a pattern
4. Literals and escaping
5. The dot character `.`
6. Character classes
7. Anchors and boundaries
8. Quantifiers
9. Alternation
10. Groups
11. Backreferences
12. Lookarounds
13. Atomic groups and backtracking control
14. Flags and modes
15. Unicode: the trap of "characters"
16. Substitution
17. Splitting and extraction
18. Python 3.14 and the `re` module
19. Modern JavaScript
20. POSIX, GNU grep, sed, and awk
21. Vim and Neovim
22. PCRE2
23. RE2 and linear-time engines
24. How a backtracking engine works
25. ReDoS — Regular Expression Denial of Service
26. Regex and validation
27. When not to use a regex?
28. Designing a regex
29. Readable and maintainable regexes
30. Automated testing
31. Debugging
32. Practical examples
33. Regex, security, and sensitive data
34. Portability between engines
35. Anti-patterns
36. Choosing between regex and explicit code
37. Lab 1 — Basics
38. Lab 2 — Classes and anchors
39. Lab 3 — Log extraction
40. Lab 4 — Substitution
41. Lab 5 — Python and named groups
42. Lab 6 — Unicode
43. Lab 7 — Lookarounds
44. Lab 8 — ReDoS
45. Lab 9 — GNU grep
46. Lab 10 — Modern JavaScript
47. Lab 11 — Regex vs parser
48. Lab 12 — Production regex audit
49. Final project — Mini log analysis tool
50. Production regex checklist
51. Cheat sheet
52. Glossary
53. References
54. Conclusion

# 1. History and foundations

## 1.1. Stephen Kleene and regular languages

The theoretical origins of regular expressions trace back to the work of **Stephen Cole Kleene** in the 1940s and 1950s on finite automata and regular sets.

A regular language can be described in several equivalent ways:

- a regular expression in the mathematical sense;
- a non-deterministic finite automaton (**NFA**);
- a deterministic finite automaton (**DFA**).

The fundamental operations include:

- concatenation;
- alternation;
- the Kleene star, meaning zero or more repetitions.

For example, in a simplified notation:

```text
(ab|cd)*
```

describes any concatenation of zero or more blocks `ab` or `cd`.

## 1.2. Ken Thompson and Unix

In the 1960s, **Ken Thompson** implemented a search technique based on these ideas in the editor QED, then in `ed`.

This approach later spread to many tools in the Unix ecosystem.

- `grep`;
- `sed`;
- `awk`;
- editors `ed`, `vi`, then Vim;
- later Perl and many modern programming languages.

The name `grep` historically comes from a command in the `ed` editor:

```text
g/re/p
```

which can be read as "global / regular expression / print".

## 1.3. Modern regexes sometimes exceed regular languages

A conceptual distinction is important.

Theoretical **regular expressions** recognize regular languages.

But several modern engines add:

- backreferences;
- recursion;
- subroutines;
- conditions;
- sometimes even more powerful extensions.

For example:

```regex
^(\w+)\s+\1$
```

uses a **backreference** to verify that the same word appears twice.

Such a feature no longer corresponds simply to a regular expression in the sense of finite automata theory.

We must therefore distinguish:

> **practical regex** ≠ necessarily **theoretical regular language**.

See also [[Logique]] for concepts of formal language and computability.

---

# 2. A regex only makes sense with its engine

A regex is interpreted by an **engine**.

The engine defines:

- the available syntax;
- the exact meaning of certain character classes;
- Unicode handling;
- advanced features;
- execution strategy;
- performance;
- backtracking risks.

## 2.1. Major families

| Family / engine | Examples | Characteristics |
|---|---|---|
| POSIX BRE | `grep`, `sed` by default | Historical syntax |
| POSIX ERE | `grep -E`, `awk` | More natural alternation and quantifiers |
| PCRE2 | `pcre2grep`, many software | Very rich Perl-like syntax |
| Python `re` | Python | Backtracking, Python named groups |
| ECMAScript RegExp | browsers, Node.js | JavaScript syntax, `u`/`v` modes |
| Vim regex | Vim/Neovim | Specific syntax and "magic" levels |
| RE2 | Google RE2 and derivatives | Linear time, no generalized backreferences/lookarounds |

## 2.2. PCRE is not Perl

**PCRE** stands for **Perl-Compatible Regular Expressions**.

PCRE/PCRE2 is a distinct library that strongly draws inspiration from Perl.

It is therefore incorrect to say:

> "Perl uses PCRE."

Perl has its own engine. PCRE aims to provide a syntax and behavior largely compatible with the Perl ecosystem.

As of August 29, 2026, the latest stable published version of **PCRE2 is 10.47**; version 10.48 is still under development.

## 2.3. Always specify the flavor

When documenting a non-trivial regex, we should write, for example:

```text
Moteur : Python 3.14 re
```

or:

```text
Moteur : ECMAScript RegExp avec flag v
```

or:

```text
Moteur : PCRE2 UTF + UCP
```

This makes the example reproducible.

---

# 3. The right mental model: searching for a pattern

Consider the text:

```text
La température est de 21.5 °C.
```

The regex:

```regex
\d+\.\d+
```

can find:

```text
21.5
```

A regex describes **how to recognize a pattern**, not what that pattern means.

The previous regex would also accept:

```text
999999.999999
```

even if the value has no meaning in our business domain.

## 3.1. Partial search and full match

Two operations are often confused.

### Partial search

We search for a pattern **somewhere** in the text.

Example in Python:

```python
import re

m = re.search(r"\d+", "abc 123 xyz")
assert m.group() == "123"
```

### Full match

The entire string must conform to the pattern.

```python
import re

assert re.fullmatch(r"\d+", "123")
assert not re.fullmatch(r"\d+", "abc 123")
```

To validate the form of a value, `fullmatch()` is often more explicit than manually assembling `^...$`.

## 3.2. A match has a position

A match is not just a string.

It has:

- a start;
- an end;
- optionally captured groups.

```python
import re

m = re.search(r"\d+", "port=443")
print(m.group())  # 443
print(m.span())   # (5, 8)
```

---
# 4. Literals and Escaping

## 4.1. Metacharacters

In most modern flavors, these characters may have a special meaning:
---

```text
. ^ $ * + ? { } [ ] \ | ( )
```

To search for a literal point:

```regex
\.
```

To search for `a+b` literally:

```regex
a\+b
```

## 4.2. Two Levels of Escaping

In a programming language, we can have **two successive parsers**:

1. the language's string parser;
2. the regex parser.

In Python:

```python
pattern = "\\d+"
```

It is possible, but difficult to read.

We usually prefer a **raw string** :

```python
pattern = r"\d+"
```

## 4.3. Never manually construct a literal pattern

If a value must be interpreted as **literal text**, use the language's escaping tool.

Python:

```python
import re

user_text = "a+b(c)"
pattern = re.escape(user_text)
assert re.fullmatch(pattern, user_text)
```

Modern JavaScript:

```javascript
const userText = "a+b(c)";
const regex = new RegExp(RegExp.escape(userText));
```

`RegExp.escape()` is available in modern browsers since 2025 and avoids incomplete, ad-hoc escaping implementations.

---

# 5. The dot character `.`

In most engines:

```regex
.
```

means 'any character', **except line endings by default**.

For example:

```regex
c.t
```

Can correspond to:

```text
cat
cot
c3t
c t
```

but not necessarily to a `c`, then a newline, then `t`.

## 5.1. Mode DOTALL

Python:

```python
re.search(r"a.*b", text, re.DOTALL)
```

or:

```regex
(?s:a.*b)
```

JavaScript:

```javascript
/a.*b/s
```

## 5.2. The point is not always "a visual character"

In Unicode, a character perceived by the user can be composed of multiple **code points**.

We will revisit this issue in the Unicode chapter.

---

# 6. Character classes

A class:

```regex
[abc]
```

matches **a single** character among `a`, `b`, or `c`.

## 6.1. Ranges

```regex
[0-9]
[A-Z]
[a-z]
```

We can combine them:

```regex
[A-Za-z0-9_]
```

## 6.2. Negation

```regex
[^0-9]
```

means a character that is not between `0` and `9`.

The `^` therefore does not have the same role:

- outside a character class: start anchor;
- immediately after `[`: class negation.

## 6.3. Predefined Character Classes

Many engines have:

```regex
\d
\D
\w
\W
\s
\S
```

But their exact meaning depends on the engine and Unicode mode.

### Python Example

In a normal Python `str` regex:

```regex
\d
```

It can recognize Unicode digits, not just `[0-9]`.

Similarly, `\w` is broader than `[A-Za-z0-9_]` in Unicode mode.

If we want to explicitly use ASCII:

```python
re.fullmatch(r"\d+", value, re.ASCII)
```

## 6.4. POSIX Classes

In compatible environments:

```regex
[[:digit:]]
[[:alpha:]]
[[:alnum:]]
[[:space:]]
```

are often preferable to certain engine-dependent constructions.

---

# 7. Anchors and Boundaries

## 7.1. Start and End

```regex
^début
fin$
```

`^` and `$` are often influenced by the multiline mode.

## 7.2. Absolute end in Python 3.14

Python 3.14 introduces:

```regex
\z
```

To match only the end of the string.

Python also retains `\Z` as an equivalent for compatibility.

This can be more precise than `$` when an engine treats `$` differently at line endings.

## 7.3. Word Boundary

```regex
\bchat\b
```

Search for `chat` as a word boundary according to the `\w`/`\W` definition of the engine.

Note: a **regex word boundary** is not a universal linguistic segmentation.

For complex languages or scripts, `\b` may be insufficient.

## 7.4. `\b` within a character class

In several engines, including Python:

```regex
[\b]
```

does not mean word boundary, but **backspace** character.

The context therefore changes the meaning of the escape.

---

# 8. Quantifiers

## 8.1. Basic Repetitions

```regex
a?       # 0 ou 1
a*       # 0 ou plusieurs
a+       # 1 ou plusieurs
a{3}     # exactement 3
a{2,5}   # de 2 à 5
a{2,}    # au moins 2
a{,5}    # dépend du moteur ; éviter si portabilité nécessaire
```

## 8.2. The quantifier applies to the preceding element

```regex
ab+
```

means:

```text
a suivi d'un ou plusieurs b
```

To repeat `ab`:

```regex
(?:ab)+
```

## 8.3. Greedy

By default, most Perl-style quantifiers are **greedy**.

On:

```text
<a>un</a><a>deux</a>
```

the pattern:

```regex
<a>.*</a>
```

can capture:

```text
<a>un</a><a>deux</a>
```

## 8.4. Lazy / Reluctant

```regex
<a>.*?</a>
```

finds the minimum necessary.

This can give:

```text
<a>un</a>
```

But this trick does not turn a regex into a reliable HTML parser.

For real HTML, use an HTML parser. See [[HTML]].

## 8.5. Possessive

Some engines, including Python since 3.11 and PCRE2, support:

```regex
a*+
a++
a?+
a{2,5}+
```

A possessive quantifier does not give back characters to the engine during backtracking.

Example in Python:

```python
import re

assert re.fullmatch(r"a*a", "aaaa")
assert not re.fullmatch(r"a*+a", "aaaa")
```

These quantifiers can:

- clarify an intention;
- prevent unnecessary backtracking;
- help avoid catastrophic performance.

---

# 9. Alternation

The operator:

```regex
chat|chien
```

matches either `chat` (“cat”) **or** `chien` (“dog”).

## 9.1. Scope matters

```regex
^chat|chien$
```

does not necessarily mean that the entire string must be either `chat` or `chien`.

Write:

```regex
^(?:chat|chien)$
```

or, in Python:

```python
re.fullmatch(r"chat|chien", value)
```

## 9.2. Order of alternatives

In many backtracking engines, alternatives are tried from left to right.

For example:

```regex
foo|foobar
```

on `foobar` may return `foo` in a partial match.

If we want to prioritize the longer form:

```regex
foobar|foo
```

---

# 10. Groups

## 10.1. Capturing group

```regex
(ab)+
```

Parentheses:

1. group the expression;
2. typically create a capture.

In Python:

```python
import re

m = re.fullmatch(r"(\d{4})-(\d{2})-(\d{2})", "2026-08-29")
assert m.groups() == ("2026", "08", "29")
```

## 10.2. Non-capturing group

If we only need to group:

```regex
(?:ab)+
```

This avoids creating an unnecessary capture.

## 10.3. Named groups

They make long regexes much more readable.

In Python:

```regex
(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})
```

```python
import re

m = re.fullmatch(
    r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})",
    "2026-08-29",
)
print(m.group("year"))
```

In JavaScript:

```regex
(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})
```

```javascript
const m = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/.exec("2026-08-29");
console.log(m.groups.year);
```

> [!tip]
> For a regex maintained long-term, prefer named groups when the group has business meaning.

---

# 11. Backreferences

A **backreference** asks the engine to match exactly the previously captured text.

## 11.1. Numeric capture

```regex
\b(\w+)\s+\1\b
```

can find:

```text
le le
```

## 11.2. Named capture in Python

```regex
(?P<quote>['"]).*?(?P=quote)
```

The same opening character must close the string.

## 11.3. Why they change the problem's nature

Backreferences add power that is not part of ordinary finite automata.

Therefore, they are:

- very useful;
- less portable;
- absent in engines like RE2;
- potentially complicating performance analysis.

---

# 12. Lookarounds

**Lookarounds** check a condition without consuming the matching characters.

They are not available in all engines.

## 12.1. Positive lookahead

```regex
\d+(?=€)
```

finds digits followed by a `€` symbol, without including the symbol in the match.

## 12.2. Negative lookahead

```regex
foo(?!bar)
```

finds `foo` that is not immediately followed by `bar`.

## 12.3. Positive lookbehind

```regex
(?<=€)\d+
```

finds digits preceded by `€`.

## 12.4. Negative lookbehind

```regex
(?<!-)\b\d+\b
```

can be used to exclude certain numbers preceded by a hyphen.

## 12.5. Lookbehind portability

The support and constraints of lookbehind vary significantly between engines.

Before using it in a portable format:

1. verify the target engine;
2. test edge cases;
3. sometimes prefer a capture followed by application-level processing.

RE2 does not provide generalized lookaround assertions.

---

# 13. Atomic groups and backtracking control

An atomic group:

```regex
(?>...)
```

prevents the engine from backtracking inside the group after leaving it.

Python supports atomic groups since 3.11.

Conceptual example:

```regex
(?>a*)a
```

on:

```text
aaaa
```

fails, because `a*` takes all `a` and cannot give any back.

Atomic groups are useful for:

- expressing an irreversible decision;
- reducing backtracking;
- securing certain complex patterns;
- improving performance when their semantics are well understood.

They should not be added arbitrarily: they can also change the result.

---

# 14. Flags and modes

Flags modify how the pattern is interpreted.

## 14.1. Python

Common flags:

```python
re.IGNORECASE
re.MULTILINE
re.DOTALL
re.VERBOSE
re.ASCII
```

Example:

```python
pattern = re.compile(r"^erreur:", re.IGNORECASE | re.MULTILINE)
```

## 14.2. Inline flags

```regex
(?i)bonjour
```

or for a limited scope:

```regex
(?i:bonjour)
```

The exact support depends on the engine.

## 14.3. JavaScript

Modern flags are:

| Flag | Role |
|---|---|
| `d` | capture indices |
| `g` | global search |
| `i` | case-insensitive |
| `m` | multiline |
| `s` | dotAll |
| `u` | Unicode mode |
| `v` | Unicode Sets, modern extension of `u` |
| `y` | sticky search starting from `lastIndex` |

The `u` and `v` modes are incompatible with each other: we choose one or the other.

---

# 15. Unicode: the trap of "characters"

Unicode is one of the main sources of errors in modern regex.

## 15.1. Byte, code point, and grapheme cluster

We must distinguish between:

- the byte;
- the Unicode code point;
- the sequence of code points;
- the **grapheme cluster**, which corresponds more closely to the character perceived by the user.

For example, an `é` can be represented:

1. by the precomposed code point `U+00E9`;
2. by `e` + combining accent.

Visually, the result may be identical.

## 15.2. Normalization

Before certain comparisons, normalize the text.

Python:

```python
import unicodedata

text = unicodedata.normalize("NFC", text)
```

JavaScript:

```javascript
const normalized = text.normalize("NFC");
```

## 15.3. Unicode properties

PCRE2 and modern JavaScript offer classes based on Unicode properties.

JavaScript:

```javascript
/^\p{Letter}+$/u
```

With the `v` mode, Unicode classes become even more powerful:

```javascript
/[\p{Letter}&&\p{Script=Greek}]/v
```

The `v` flag enables, among other things:

- intersection;
- subtraction;
- more expressive Unicode sets.

It is widely available in modern browsers since 2023.

## 15.4. A Unicode property does not mean grapheme cluster

Even the JavaScript `v` mode does not automatically convert a composed emoji into a single regex character.

For correctly splitting text intended for humans, specialized Unicode segmentation tools may be necessary.

---

# 16. Substitution

Regex becomes particularly useful when combined with a **replacement function**.

## 16.1. Python

```python
import re

text = "Launay, Michael"
result = re.sub(r"(\w+),\s+(\w+)", r"\2 \1", text)
print(result)
```

## 16.2. With named groups

```python
pattern = r"(?P<family>\w+),\s+(?P<given>\w+)"
replacement = r"\g<given> \g<family>"
```

## 16.3. Replacement function

For a non-trivial transformation:

```python
import re

text = "prix: 10, prix: 25"

result = re.sub(
    r"\d+",
    lambda m: str(int(m.group()) * 2),
    text,
)

assert result == "prix: 20, prix: 50"
```

This is often more readable than forcing all logic into the regex.

## 16.4. JavaScript

```javascript
const input = "Launay, Michael";
const output = input.replace(
  /(?<family>\w+),\s+(?<given>\w+)/,
  "$<given> $<family>",
);
```

---

# 17. Splitting and extraction

## 17.1. `split`

Python:

```python
import re

parts = re.split(r"\s*[,;]\s*", "alpha, beta;gamma")
assert parts == ["alpha", "beta", "gamma"]
```

Note: if the pattern contains **capturing groups**, some APIs include the captured delimiters in the result.

## 17.2. `findall` and groups

Python:

```python
re.findall(r"\d+", "A12 B34")
```

yields:

```python
["12", "34"]
```

But:

```python
re.findall(r"([A-Z])(\d+)", "A12 B34")
```

yields a list of tuples.

For a uniform API and for positions, we often prefer `finditer()`:

```python
for match in re.finditer(r"(?P<name>[A-Z])(?P<id>\d+)", text):
    print(match.groupdict(), match.span())
```

---

# 18. Python 3.14 and the `re` module

See also [[Python]].

## 18.1. Compiling a pattern

```python
import re

USER_ID = re.compile(r"[a-z][a-z0-9_-]{2,31}", re.ASCII)

if USER_ID.fullmatch(value):
    ...
```

This:

- gives a business name to the pattern;
- centralizes the flags;
- improves readability;
- avoids repeating the pattern.

The `re` module also maintains an internal cache of recently used patterns; explicitly compiling remains a good design practice when the pattern is reused.

## 18.2. Raw strings

Prefer:

```python
r"\d+\.\d+"
```

over:

```python
"\\d+\\.\\d+"
```

## 18.3. `match`, `search`, `fullmatch`

```python
re.match(pattern, text)      # début de chaîne
re.search(pattern, text)     # n'importe où
re.fullmatch(pattern, text)  # toute la chaîne
```

Avoid using `match()` when you actually want `search()`.

## 18.4. Named groups

```python
m = re.fullmatch(
    r"(?P<scheme>https?)://(?P<host>[^/]+)(?P<path>/.*)?",
    url,
)
```

## 18.5. Readable patterns with `re.VERBOSE`

For a long regex:

```python
DATE = re.compile(
    r"""
    (?P<year>\d{4})
    -
    (?P<month>\d{2})
    -
    (?P<day>\d{2})
    """,
    re.VERBOSE,
)
```

This approach allows:

- indentation;
- comments;
- visual separation of groups.

> [!warning]
> In `VERBOSE` mode, unescaped spaces outside character classes are generally ignored. If a literal space is required, write it explicitly.

## 18.6. Atomic groups and possessive quantifiers

Available since Python 3.11:

```regex
(?>...)
*+
++
?+
{m,n}+
```

## 18.7. Anchor `\z`

Available since Python 3.14:

```regex
\z
```

represents the absolute end of the string.

## 18.8. Dynamic patterns

To search for a user value **as literal text**:

```python
pattern = re.compile(re.escape(user_input))
```

Do not directly concatenate an untrusted input into a regex when it is not intended to provide regex syntax.

---

# 19. Modern JavaScript

See also [[Javascript]].

## 19.1. Literal and Constructor

Literal:

```javascript
const re = /foo\d+/i;
```

Dynamic:

```javascript
const re = new RegExp(pattern, "giu");
```

## 19.2. Named Groups

```javascript
const re = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
```

## 19.3. `matchAll`

```javascript
const re = /(?<name>[A-Z])(?<id>\d+)/g;

for (const match of text.matchAll(re)) {
  console.log(match.groups);
}
```

## 19.4. Flag `d`

```javascript
const re = /(?<word>\w+)/dg;
```

allows obtaining exact indices of captures via `match.indices`.

## 19.5. Flag `v`

The mode:

```javascript
/.../v
```

is the modern evolution of the Unicode mode `u` for advanced Unicode character classes.

Example:

```javascript
const greekLetter = /[\p{Letter}&&\p{Script=Greek}]/v;
```

## 19.6. `RegExp.escape()`

When transforming dynamic text into a literal pattern:

```javascript
const literal = RegExp.escape(userText);
const re = new RegExp(`^${literal}$`);
```

This API became available in modern browsers in 2025.

---

# 20. POSIX, GNU grep, sed, and awk

Unix tools use historical syntax that should not be confused with PCRE2.

## 20.1. GNU grep

GNU `grep` notably offers:

```bash
grep -G 'pattern' file   # BRE, défaut
grep -E 'pattern' file   # ERE
grep -F 'text' file      # chaînes fixes
grep -P 'pattern' file   # PCRE, si disponible
```

> [!tip]
> If we are searching for a fixed string, prefer `grep -F`. There is no regex syntax to interpret then.

## 20.2. BRE vs ERE

Simplified:

- BRE is the basic historical syntax;
- ERE provides a more natural notation for `+`, `?`, `|`, and groups.

With GNU grep, BRE and ERE essentially provide the same matching power, but with different notation.

## 20.3. grep Examples

```bash
grep -E '^[0-9]+$' data.txt
```

```bash
grep -Eo 'https?://[^[:space:]]+' logs.txt
```

```bash
grep -F 'a+b(c)' file.txt
```

## 20.4. `sed`

GNU `sed` uses BRE by default.

```bash
sed 's/foo/bar/g' file.txt
```

With ERE:

```bash
sed -E 's/([A-Za-z]+),[[:space:]]*([A-Za-z]+)/\2 \1/g' file.txt
```

## 20.5. `awk`

`awk` uses an ERE-style regex syntax:

```bash
awk '$0 ~ /^[0-9]+$/ { print $0 }' file.txt
```

## 20.6. Shell and Quoting

We generally prefer **single quotes** around a shell regex:

```bash
grep -E '^[A-Z][A-Za-z0-9_-]+$' file
```

Otherwise, the shell may interpret:

- `$`;
- `*`;
- `?`;
- `[`;
- backticks;
- substitutions.

---

# 21. Vim and Neovim

Vim has its own regex syntax.

Therefore, we should not blindly copy a PCRE regex into Vim.

## 21.1. Search

```vim
/foo
```

Start of line:

```vim
/^foo
```

End:

```vim
/foo$/
```

## 21.2. Substitution

```vim
:%s/foo/bar/g
```

The `%` here means the entire file.

## 21.3. Groups in Historical Syntax

```vim
:%s/^\([^;]*\);\([^;]*\)/\2;\1/
```

## 21.4. Very Magic

To approach a more modern regex syntax:

```vim
\v(pattern|other)+
```

Example:

```vim
:%s/\v^([^;]+);([^;]+)/\2;\1/
```

The `\v` prefix activates the **very magic** mode.

## 21.5. Modify the Replaced Portion with `\zs` and `\ze`

Vim has very useful extensions:

```vim
/foo\zsbar
```

searches for `foobar`, but considers the replaceable match to start at `bar`.

Similarly:

```vim
foo\zebar
```

ends the match before `bar`.

These constructions are **specific to Vim**.

---

# 22. PCRE2

PCRE2 is one of the most feature-rich and widely used regex engines as an embedded library.

As of August 29, 2026:

- **10.47** is the latest stable release;
- 10.48 is under development.

## 22.1. Common Features

PCRE2 can notably provide:

- named groups;
- lookarounds;
- atomic groups;
- possessive quantifiers;
- Unicode properties;
- `\R` for various line endings;
- `\X` for extended grapheme sequences;
- `\K` to reset the start of the match;
- subroutines and recursion;
- conditionals.

All these constructions reduce portability.

## 22.2. UTF and UCP

It is important to distinguish:

- UTF decoding;
- Unicode properties used by classes like `\w`.

Depending on the API and software embedding PCRE2, these options may need to be explicitly enabled.

## 22.3. More Powerful Does Not Always Mean Better

A rich engine can be useful for:

- complex transformation;
- advanced lexical parsing;
- one-time data migration.

However, in long-term maintained application code, a simpler regex plus a few lines of code is often preferable to an extremely sophisticated PCRE2 construction.

---

# 23. RE2 and Linear-Time Engines

Google **RE2** was designed with security as its primary goal.

Its key guarantee is a **linear time complexity relative to the input size**.

To preserve this property, RE2 does not support, among other things:

- backreferences;
- generalized lookarounds.

## 23.1. Trade-off

Backtracking engine:

```text
+ fonctionnalités très riches
+ souvent extrêmement rapide sur les cas simples
- peut explorer énormément de chemins
- risque de catastrophic backtracking
```

RE2:

```text
+ comportement temporel prévisible
+ adapté aux motifs potentiellement non fiables
- syntaxe volontairement moins expressive
```

## 23.2. The right engine depends on the context

For a regex written by a developer and carefully tested, Python `re` or PCRE2 may be suitable.

For a system that allows users to submit their own patterns, a resource-guaranteed engine may be much more appropriate.

---

# 24. How does a backtracking engine work?

Consider:

```regex
^(a+)+$
```

and an input consisting of many `a`s followed by a character that causes the match to fail:

```text
aaaaaaaaaaaaaaaaaaaaaaaaaX
```

A backtracking engine may need to try many distributions of the `a`s between:

- the inner `a+`;
- the outer repetition `+`.

The number of possible paths can grow extremely quickly.

This is **catastrophic backtracking**.

## 24.1. Why a successful case can mask the problem

On:

```text
aaaaaaaaaaaaaaaaaaaaaaaaa
```

the pattern may match quickly.

It is often the **nearly valid but ultimately invalid input** that triggers the explosion.

Therefore, we must test long negative cases.

---

# 25. ReDoS — Regular Expression Denial of Service

A **ReDoS** attack exploits a regex whose processing time becomes enormous for certain inputs.

This can:

- monopolize a thread;
- overload a server;
- delay a processing queue;
- cause a denial of service.

See also [[Sécurité avancée sous Linux]] for general principles of defense in depth.

## 25.1. Suspect patterns

We must be particularly cautious with:

### Ambiguous nested quantifiers

```regex
(a+)+
```

### Overlapping alternatives

```regex
(a|aa)+
```

### Repeated wildcards followed by a late condition

```regex
^.*.*X$
```

### Patterns where multiple paths recognize the same substring

The more equivalent ways an engine has to consume the same prefix, the more backtracking can become problematic.

## 25.2. Reducing the risk

1. simplify the pattern;
2. avoid ambiguous nested quantifiers;
3. make alternatives more distinct;
4. use atomic groups or possessive quantifiers when their semantics fit;
5. limit input size;
6. apply timeouts when an API allows it;
7. use a bounded/linear-time engine if patterns are unreliable;
8. test adversarial inputs.

## 25.3. User input as pattern

There are two very different cases.

### The user provides text to search

Escape it:

```python
re.escape(user_text)
```

### The user intentionally provides a regex

Then the regex becomes **unreliable declarative code**.

We must consider:

- a safe engine;
- maximum pattern length;
- maximum input size;
- time budget;
- memory budget;
- syntax restrictions;
- auditing and logging.

---

# 26. Regex and validation

A regex validates a **syntax structure**, not necessarily a business value.

## 26.1. Date

```regex
\d{4}-\d{2}-\d{2}
```

accepts:

```text
2026-99-99
```

For a real date, do:

1. coarse form validation if necessary;
2. parse using a date library;
3. business validation.

Python:

```python
from datetime import date

year, month, day = map(int, text.split("-"))
value = date(year, month, day)
```

## 26.2. Email address

A simplified regex may suffice for a form:

```regex
^[^\s@]+@[^\s@]+\.[^\s@]+$
```

But it does not implement all RFCs related to email addresses.

To determine if an address is actually usable:

- normalize as needed;
- send a confirmation;
- do not claim that a simplified regex proves the mailbox exists.

## 26.3. URL

Avoid reproducing the entire URL grammar in a regex.

Python:

```python
from urllib.parse import urlsplit

parts = urlsplit(url)
```

JavaScript:

```javascript
const parsed = new URL(url);
```

The regex can then be used to validate a smaller local policy.

# 27. When not to use a regex?

## 27.1. Complex HTML and XML

Use an HTML/XML parser.

See [[HTML]].

## 27.2. JSON

Use:

```python
json.loads(...)
```

and not an improvised recursive regex.

## 27.3. CSV

A CSV field can contain:

- the separator;
- escaped quotes;
- line breaks.

Use a CSV parser.

## 27.4. Source code

A regex is useful for:

- exploratory search;
- simple transformations;
- approximate extraction.

For syntactically correct refactoring, prefer:

- AST;
- parser;
- Language Server;
- refactoring tool.

## 27.5. Structured data

Practical rule:

> If the format already has a reliable parser, start by using that parser.

---

# 28. Designing a regex

A good regex is built, it is not "guessed."

## Step 1 — write positive examples

```text
alice@example.org
bob.smith@example.net
```

## Step 2 — write negative examples

```text
alice
@example.org
alice@
```

## Step 3 — decide if the match should be partial or complete

This is an API choice, not just a syntax choice.

## Step 4 — build the pattern from general to specific

Start with:

```regex
.+@.+
```

then gradually reduce ambiguities.

## Step 5 — name significant parts

```regex
(?P<local>... )@(?P<domain>...)
```

## Step 6 — limit quantifiers

Prefer, when the format allows:

```regex
[^,]*
```

over:

```regex
.*
```

if we know that the comma is the separator.

## Step 7 — test edge cases

- empty string;
- length 1;
- maximum length;
- Unicode characters;
- control characters;
- almost valid input;
- very long input.

## Step 8 — measure

A critical production regex deserves a benchmark.

## Step 9 — document the engine

```text
Moteur : Python 3.14 re
```

## Step 10 — document the intention

Explain **what the regex aims to guarantee**, rather than just copying the pattern.

---

# 29. Readable and maintainable regexes

## 29.1. Give a business name

Bad:

```python
if re.fullmatch(r"[A-Z]{2}-\d{6}", value):
    ...
```

Better:

```python
ORDER_ID_PATTERN = re.compile(r"[A-Z]{2}-\d{6}", re.ASCII)
```

## 29.2. Use `VERBOSE` for large patterns

```python
LOG_LINE = re.compile(
    r"""
    ^
    (?P<timestamp>\S+)
    \s+
    (?P<level>DEBUG|INFO|WARNING|ERROR|CRITICAL)
    \s+
    (?P<message>.*)
    $
    """,
    re.VERBOSE,
)
```

## 29.3. Prefer structured classes over wildcards

Better:

```regex
[^/]+
```

over:

```regex
.*?
```

if we precisely know that `/` delimits the field.

## 29.4. A regex doesn't have to do everything

Often:

```text
regex simple
    ↓
extraction de quelques champs
    ↓
validation Python/JavaScript explicite
```

is more robust than a single 600-character regex.

---

# 30. Automated tests

An important regex should be tested like code.

## 30.1. Parametrized Pytest

```python
import re
import pytest

USERNAME = re.compile(r"[a-z][a-z0-9_-]{2,31}", re.ASCII)


@pytest.mark.parametrize(
    "value",
    [
        "alice",
        "bob_42",
        "user-name",
    ],
)
def test_valid_username(value: str) -> None:
    assert USERNAME.fullmatch(value)


@pytest.mark.parametrize(
    "value",
    [
        "ab",
        "42alice",
        "alice!",
        "éloise",
    ],
)
def test_invalid_username(value: str) -> None:
    assert not USERNAME.fullmatch(value)
```

## 30.2. Test performance

```python
import re
import time

pattern = re.compile(r"^(a+)+$")
text = "a" * 25 + "X"

start = time.perf_counter()
pattern.fullmatch(text)
elapsed = time.perf_counter() - start

print(elapsed)
```

> [!warning]
> Do not intentionally run pathological patterns with huge sizes on a production machine.

## 30.3. Property-based testing

Hypothesis can automatically generate many cases.

```python
from hypothesis import given, strategies as st

@given(st.text())
def test_parser_never_crashes(text: str) -> None:
    parse_input(text)
```

This is especially useful around regexes serving as input boundaries.

---

# 31. Debugging

## 31.1. Reduce the pattern

If a regex fails:

1. remove half of the pattern;
2. verify that the remaining part works;
3. reintroduce elements one by one.

## 31.2. Test on minimal input

Rather than 5 MB of logs:

```text
2026-08-29 ERROR erreur de connexion
```

## 31.3. Make invisible characters visible

Python:

```python
print(repr(text))
```

This reveals:

- `\n`;
- `\r`;
- tabs;
- unusual spaces.

## 31.4. Check Unicode normalization

Two visually identical texts may have different representations.

## 31.5. Use online testers with caution

Tools like regex101 are very useful, but:

- select the **correct flavor**;
- do not paste secrets or personal data;
- confirm the behavior in the actual runtime afterward.

---

# 32. Practical examples

## 32.1. Extract an IPv4 address without semantically validating it

```regex
\b(?:\d{1,3}\.){3}\d{1,3}\b
```

This regex also finds:

```text
999.999.999.999
```

It is useful as a **candidate extractor**, but not as a complete IPv4 validator.

In Python, use afterward:

```python
from ipaddress import ip_address

address = ip_address(candidate)
```

## 32.2. Extract log levels

```regex
\b(?:DEBUG|INFO|WARNING|ERROR|CRITICAL)\b
```

## 32.3. Rename a convention

Transform:

```text
user_name
```

in `user-name`:

```python
result = re.sub(r"_+", "-", value)
```

## 32.4. Clean whitespace

```python
result = re.sub(r"\s+", " ", text).strip()
```

Warning: this transformation may also convert line breaks into spaces. Let's verify that this matches the requirement.

## 32.5. Extract a `key=value` pair

```regex
(?P<key>[A-Za-z_][A-Za-z0-9_]*)=(?P<value>[^\s]+)
```

For a proper `.env` format, quoting rules may be more complex: use a dedicated parser in such cases.

## 32.6. Simplified `major.minor.patch` version

```regex
(?P<major>0|[1-9]\d*)\.(?P<minor>0|[1-9]\d*)\.(?P<patch>0|[1-9]\d*)
```

This does not claim to implement the full SemVer specification with prerelease and build metadata.

---

# 33. Regex, security, and sensitive data

## 33.1. Regex injection

Assume:

```python
pattern = re.compile("^" + user_value + "$")
```

If `user_value` equals:

```text
.*
```

the user has altered the meaning of the pattern.

If we wanted literal text:

```python
pattern = re.compile("^" + re.escape(user_value) + "$")
```

## 33.2. Secrets in online testers

Do not paste into third-party services:

- tokens;
- client logs;
- passwords;
- private keys;
- personal data;
- production dumps.

## 33.3. Masking regex

A redaction regex must be tested **against false negatives**, not just false positives.

Masking 90% of a token and missing 10% can be a security leak.

## 33.4. Server-side validation

A browser-side HTML or JavaScript regex improves UX but does not replace server-side validation.

See [[HTML]] and [[Javascript]].

---

# 34. Portability across engines

A portable regex uses a deliberately limited subset.

## 34.1. Very portable

```text
littéraux
.
[abc]
[^abc]
^ $
* + ?
{m,n}
(...)
|
```

Even here, details may vary.

## 34.2. Less portable

```text
\d \w \s
lookahead/lookbehind
groupes nommés
backreferences nommées
atomic groups
possessive quantifiers
Unicode properties
inline flags
```

## 34.3. Very specific

Examples:

```text
Vim \zs / \ze
PCRE2 \K
PCRE2 récursion
Python (?P<name>...)
JavaScript (?<name>...)
JavaScript mode v
```

## 34.4. Simplified matrix

| Function | Python 3.14 | Modern JavaScript | PCRE2 | RE2 | POSIX ERE |
|---|---:|---:|---:|---:|---:|
| alternation | ✅ | ✅ | ✅ | ✅ | ✅ |
| capturing groups | ✅ | ✅ | ✅ | ✅ | ✅ |
| named groups | ✅ | ✅ | ✅ | ✅ depending on the API | ❌ standard |
| backreferences | ✅ | ✅ | ✅ | ❌ | implementation/POSIX dependent |
| lookahead | ✅ | ✅ | ✅ | ❌ | ❌ |
| lookbehind | ✅ with constraints | ✅ | ✅ | ❌ | ❌ |
| possessive quantifiers | ✅ | ❌ standard | ✅ | ❌ | ❌ |
| atomic groups | ✅ | ❌ standard | ✅ | ❌ | ❌ |
| Unicode properties | limited via Python classes | ✅ `u`/`v` | ✅ | ✅ | locale/implementation dependent |

This table is intentionally concise: consult the engine's documentation for details.

---

# 35. Anti-patterns

## 35.1. Copying a regex without understanding its engine

A Stack Overflow regex marked "PCRE" may not work in Python or JavaScript.

## 35.2. Using `.*` everywhere

```regex
^(.*),(.*),(.*)$
```

is often more ambiguous and costly than:

```regex
^([^,]*),([^,]*),([^,]*)$
```

for a very simple format without quoting.

## 35.3. Validating an entire complex format in one regex

The result becomes:

- unreadable;
- hard to test;
- fragile;
- potentially slow.

## 35.4. Believing "short regex = fast regex"

The pattern:

```regex
^(a+)+$
```

is very short but pathological on certain engines.

## 35.5. Forgetting invalid inputs

A regex may be fast on all positive cases but catastrophic on a negative case.

## 35.6. Using regex where a simple comparison suffices

Bad:

```python
re.fullmatch(r"admin", role)
```

Better:

```python
role == "admin"
```

## 35.7. Using a regex for a fixed list

Bad:

```regex
^(GET|POST|PUT|PATCH|DELETE)$
```

if the code then performs significant business logic.

Often clearer:

```python
method in {"GET", "POST", "PUT", "PATCH", "DELETE"}
```

---

# 36. Choosing between regex and explicit code

A good architecture rule is:

```text
motif local et textuel
    ↓
regex

structure récursive / syntaxe formelle complexe
    ↓
parseur

règle métier
    ↓
code explicite
```

Example of identifier validation:

```python
USERNAME = re.compile(r"[a-z][a-z0-9_-]{2,31}", re.ASCII)
```

Then business rule:

```python
if username in RESERVED_USERNAMES:
    raise ValueError("nom réservé")
```

The regex should not know all the business logic.

---

# 37. Lab 1 — Basics

For each regex, list the recognized and unrecognized strings:

```regex
ab*c
ab+c
ab?c
ab{2,4}c
```

Then test with Python.

Goal: understand precisely the quantifier and its scope.

---

# 38. Lab 2 — Classes and anchors

Write a regex matching an identifier:

- starts with a lowercase ASCII letter;
- contains lowercase letters, digits, `_`, or `-`;
- total length between 3 and 32 characters.

Write at least:

- 8 valid cases;
- 8 invalid cases.

Test with `re.fullmatch()`.

---

# 39. Lab 3 — Log Extraction

From:

```text
2026-08-29T19:42:17Z ERROR user=alice request_id=abc123 timeout
```

extract using named groups:

- timestamp;
- level;
- user;
- request ID;
- message.

Do not attempt to fully validate ISO 8601 in the regex.

---

# 40. Lab 4 — Substitution

Transform:

```text
Launay;Michael
Becue;Gregoire
```

into:

```text
Michael Launay
Gregoire Becue
```

Do so:

1. in Vim;
2. with `sed -E`;
3. with Python `re.sub()`.

Compare the syntaxes.

---

# 41. Lab 5 — Python and Named Groups

Parse identifiers:

```text
FR-2026-000001
BE-2026-000002
```

using:

- `country`;
- `year`;
- `sequence`.

Then return a Python `dataclass`.

---

# 42. Lab 6 — Unicode

Test with:

```text
é
écrit sous forme décomposée
Γειά
東京
٣
👩‍💻
```

Compare:

- `\w` in Python;
- `[A-Za-z0-9_]`;
- `\p{Letter}` in JavaScript with `u` or `v`.

Normalize to NFC before comparison.

---

# 43. Lab 7 — Lookarounds

Extract only numbers:

```text
EUR 10
USD 20
EUR 30
```

that are preceded by `EUR`.

Write:

1. a solution using lookbehind if the engine supports it;
2. a portable solution using a capture.

Compare their readability.

---

# 44. Lab 8 — ReDoS

Study without using excessively large input:

```regex
^(a+)+$
```

with:

```text
aaaa...
```

then:

```text
aaaa...X
```

Measure the time evolution for progressively increasing sizes.

Refactor the pattern.

Document why the invalidating case is the most dangerous.

---

# 45. Lab 9 — GNU grep

In a log file:

1. find all lines literally containing `a+b(c)` with `grep -F`;
2. extract HTTP codes with `grep -E`;
3. compare BRE and ERE;
4. test `grep -P` if PCRE is available.

---

# 46. Lab 10 — Modern JavaScript

Write a Node.js script that:

1. uses a named group;
2. uses `matchAll()`;
3. retrieves indices with the `d` flag;
4. uses `RegExp.escape()` for a user string;
5. tests a Unicode property with the `v` mode.

---

# 47. Lab 11 — Regex vs Parser

For each case, choose:

- regex;
- parsing library;
- explicit code.

Cases:

1. extract a postal code from a log;
2. parse JSON;
3. rename simple variables;
4. analyze an arbitrary HTML document;
5. validate a real date;
6. extract a fixed identifier;
7. parse CSV with multiline fields;
8. search for a pattern in a Git repository.

Justify each choice.

---

# 48. Lab 12 — Production Regex Audit

Choose an existing regex in a project and document:

1. engine;
2. intention;
3. positive cases;
4. negative cases;
5. Unicode;
6. groups;
7. probable complexity;
8. ReDoS risk;
9. simplification possibilities;
10. missing tests.

Then produce an improved version and its tests.

---

# 49. Final Project — Log Analysis Tool

Create a Python tool capable of reading a log file and extracting events.

## 49.1. Sample Input

```text
2026-08-29T20:00:01Z INFO user=alice action=login request_id=r001
2026-08-29T20:01:14Z ERROR user=bob action=checkout request_id=r002 code=PAYMENT_TIMEOUT
```

## 49.2. Requirements

The project must:

- use a compiled regex;
- employ named groups;
- separate syntactic parsing from business validation;
- include pytest tests;
- handle invalid lines without crashing;
- measure excessively long lines;
- not display accidental secrets;
- document the regex engine;
- document the pattern complexity;
- include a simple benchmark;
- provide structured JSON output.

## 49.3. Suggested Architecture

```text
logs
  ↓
lecture ligne par ligne
  ↓
regex d'extraction
  ↓
objet Event
  ↓
validation métier
  ↓
JSON / métriques / alertes
```

## 49.4. Extension

Compare performance and capabilities with:

- Python `re`;
- a RE2 engine accessible from the chosen ecosystem;
- optionally PCRE2.

---

# 50. Production Regex Checklist

Before merging an important regex, verify:

- [ ] The engine and its version are known;
- [ ] The intention of the pattern is documented;
- [ ] Partial or full match is an explicit choice;
- [ ] Significant groups are named;
- [ ] Unicode entries have been considered;
- [ ] Empty and edge cases are tested;
- [ ] Long invalid cases are tested;
- [ ] No ambiguous `.*` is present without justification;
- [ ] Nested quantifiers have been audited;
- [ ] User inputs are escaped if they must be literal;
- [ ] A user cannot impose an arbitrary regex without limits;
- [ ] Sensitive data is not sent to an external tester;
- [ ] The regex does not attempt to replace a proper parser;
- [ ] Performance has been measured if the path is critical;
- [ ] Tests accompany the pattern.

---

# 51. Cheat Sheet

## Basics

```text
.           un caractère quelconque selon le mode
^           début
$           fin selon le mode
[abc]       un caractère parmi a, b, c
[^abc]      un caractère sauf a, b, c
```

## Quantifiers

```text
?           0 ou 1
*           0 ou plusieurs
+           1 ou plusieurs
{n}         exactement n
{n,m}       de n à m
*? +? ??    lazy dans les moteurs compatibles
*+ ++ ?+    possessif dans les moteurs compatibles
```

## Groups

```text
(...)               capturant
(?:...)             non capturant
(?P<name>...)        nommé Python
(?<name>...)         nommé JavaScript/PCRE2
```

## Lookarounds

```text
(?=...)      lookahead positif
(?!...)      lookahead négatif
(?<=...)     lookbehind positif
(?<!...)     lookbehind négatif
```

## Python

```python
re.search()
re.match()
re.fullmatch()
re.finditer()
re.sub()
re.split()
re.compile()
re.escape()
```

## GNU grep

```bash
grep -G   # BRE
grep -E   # ERE
grep -F   # chaîne fixe
grep -P   # PCRE si disponible
```

---

# 52. Glossary

**Anchor**
Assertion on a position, such as start or end of string.

**Backreference**
Reference to previously captured content by a capturing group.

**Backtracking**
Strategy where the engine backtracks to try alternative paths after previous choices.

**BRE**
Basic Regular Expressions POSIX.

**Capture**
Substring stored by a capturing group.

**Catastrophic backtracking**
Explosion in the number of paths explored by a backtracking engine.

**DFA**
Deterministic Finite Automaton.

**ERE**
Extended Regular Expressions POSIX.

**Flavor / flavor**
Regex dialect of an engine or tool.

**Greedy**
Quantifier that seeks to consume as much as possible while allowing overall success.

**Lazy**
Quantifier that seeks to consume the minimum required for success.

**Lookaround**
Assertion that tests context without consuming it in the match.

**NFA**
Nondeterministic Finite Automaton.

**PCRE2**
"Perl-Compatible Regular Expressions" library, distinct from the Perl engine itself.

**Possessive**
Quantifier that does not give back characters to the engine during backtracking.

**RE2**
Google's engine prioritizing safety and linear complexity, at the cost of some features.

**ReDoS**
Regular Expression Denial of Service.

**Regex**
Practical regular expression; depending on the engine, may include extensions beyond theoretical regular languages.

---

# 53. References

Primary technical sources:

- Python 3.14 — `re` module: <https://docs.python.org/3.14/library/re.html>
- GNU grep — Regular Expressions: <https://www.gnu.org/software/grep/manual/html_node/Regular-Expressions.html>
- PCRE2: <https://www.pcre.org/>
- PCRE2 GitHub: <https://github.com/PCRE2Project/pcre2>
- JavaScript RegExp — MDN: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions>
- JavaScript `RegExp.escape()` — MDN: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape>
- Google RE2: <https://github.com/google/re2>
- OWASP — Regular expression Denial of Service: <https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS>
- Unicode Standard: <https://www.unicode.org/standard/standard.html>
- Vim help — pattern: `:help pattern`

---

# 54. Conclusion

Regular expressions are an extremely effective tool when used within their domain: **recognizing and transforming local text patterns**.

The important skill is not memorizing a spectacular regex of several hundred characters. It consists of knowing:

1. identify the engine;
2. build the pattern incrementally;
3. understand its semantics;
4. test positive and negative cases;
5. consider Unicode;
6. measure performance;
7. avoid ReDoS;
8. know when to switch to a parser or explicit code.

A good regex should remain **understandable, testable, and proportional to the problem it solves**.
