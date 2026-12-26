---
schema_version: 1
uid: 01M02EX5C8D3ESJSP3504HY78A
titre: Numerical Systems
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- numeration
- histoire-informatique
- binaire
- hexadecimal
- ieee-754
- bibi-binaire
resume: 'Comprehensive course on number systems: positional bases, conversions, calculations in binary/octal/hexadecimal, signed integers, IEEE 754 floating-point, alternative bases, and Boby Lapointe''s Bibi-binaire system.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-07-03
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C8CK4QTX2J6FF9YP6S
empreinte_source: 10830c9081b24da6c8b832ea5faa29d5
---
# Digital Systems and Number Systems

> [!abstract] Objective
> Understand how numbers and information are represented in machines: bases and number systems, binary, octal, and hexadecimal, conversions, signed integers, fixed-point and floating-point (IEEE 754), character encoding, rounding and overflow errors, with Python exercises.

See also: [[Python]], [[Informatique]], [[Logique]], [[C++]], [[Numpy]].

> [!summary]
> A **number** is a mathematical concept; its **representation** depends on a number system. The same number can be written as `42`, `101010₂`, `52₈`, `2A₁₆`, or with the symbols of the bibi-binaire system. This course studies the representation of numbers, conversions between bases, and the representations actually used by computers.

This course does not primarily cover logic circuits. For hardware architecture and digital logic, see also [[Informatique]].

## Objectives

By the end of the course, we should be able to:

- distinguish a **number** from its **representation**;
- understand a positional number system of any base;
- convert integers and fractions between bases;
- perform calculations in binary, octal, and hexadecimal;
- understand why computing mainly uses base 2 and base 16;
- explain the representations of signed integers;
- manipulate the **two's complement**;
- understand the principles of fixed-point and floating-point;
- explain the main properties of **IEEE 754**;
- avoid pitfalls like `0.1 + 0.2 != 0.3` in binary floating-point;
- compare bases based on their mathematical and practical properties;
- understand the bibi-binaire system of Boby Lapointe;
- recognize representations that are **not** number systems: Gray code, BCD, ASCII, etc.

# Table of Contents

1. Number, digit, representation, and encoding
2. Brief history of number systems
3. Positional notation in base b
4. Important bases
5. Converting any base to decimal
6. Converting a decimal integer to base b
7. Direct conversion between binary ↔ octal ↔ hexadecimal
8. Fractions in positional notation
9. Arithmetic in any base
10. Analysis of the decimal system
11. Analysis of the duodecimal system
12. Analysis of the sexagesimal system
13. What would be the "best" base?
14. Binary in computing
15. Hexadecimal in practice
16. Representation of unsigned integers
17. Representing negative integers
18. Signed overflow
19. Bitwise operations
20. Fixed-point
21. Floating-point
22. Why 0.1 is difficult in binary
23. Correctly comparing floating-point numbers
24. Endianness: byte order
25. BCD — Binary-Coded Decimal
26. Gray code
27. Balanced base and balanced ternary
28. Negative bases
29. Boby Lapointe's bibi-binaire system
30. Conversion with Python
31. Representing an integer in a specific number of bits
32. Inspecting a float
33. Common errors
34. Quick reference table
35. Practical exercises
36. Final project — Number System Laboratory
37. Mastery checklist
38. Glossary
39. References and further reading
40. Key points

# 1. Number, Digit, Representation, and Encoding

## 1.1 A Number Is Not Its Representation

The number forty-two can be written in multiple ways:

| System | Representation |
| --- | ---: |
| decimal | `42` |
| binary | `101010₂` |
| octal | `52₈` |
| hexadecimal | `2A₁₆` |
| Roman numerals | `XLII` |

All these representations denote the **same number**.

This distinction is fundamental in computing: a machine does not naturally "know" the number `42` in the form of the characters `4` and `2`. It manipulates a binary representation, while the user interface may display a decimal representation.

## 1.2 Digit

A **digit** is an elementary symbol used to write a number.

In base 10:

```text
0 1 2 3 4 5 6 7 8 9
```

In base 2:

```text
0 1
```

In base 16, the conventional computing convention is:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

with:

```text
A = 10
B = 11
C = 12
D = 13
E = 14
F = 15
```

## 1.3 Numeral systems and encoding

It is important to distinguish between:

- **numeral system**: the way numbers are represented;
- **encoding**: the way symbols or states are associated with information.

For example:

- binary is a numeral system;
- Gray code is an encoding of integers;
- UTF-8 is an encoding of characters;
- Base64 is an encoding of binary data into characters;
- BCD separately encodes decimal digits using bit groups.

> [!important]
> The name "Base64" is misleading for beginners: **Base64 is not a positional numeral system used for calculation**. It is a data encoding.

# 2. Brief history of numeral systems

## 2.1 Non-positional numeral systems

In a non-positional system, the value of a symbol depends little or not at all on its position.

Simplified example:

```text
||||| = cinq unités
```

Roman numerals combine several principles:

```text
VIII = 8
IX   = 9
XLII = 42
```

They are practical for writing certain quantities, but less suited for systematic calculations than positional numeral systems.

## 2.2 Babylonian sexagesimal system

Mesopotamian mathematics used a sexagesimal numeral system, meaning base 60.

We still retain traces of this in:

- 60 seconds per minute;
- 60 minutes per hour;
- the division of a circle into 360 degrees.

Base 60 is particularly divisible:

```text
60 = 2² × 3 × 5
```

It therefore has many divisors.

## 2.3 The role of zero

An efficient positional numeral system requires a way to distinguish an empty position.

For example:

```text
205
```

is not the same as:

```text
25
```

Zero plays here a role as a **position digit**, in addition to representing the number zero.

## 2.4 Diffusion of the Indo-Arabic numeral system

The decimal positional numeral system with zero developed in India, then was transmitted and enriched in the Arab-Muslim world before gradually spreading to Europe.

It is now dominant for common human everyday use.

# 3. Positional numeral system in base b

## 3.1 General principle

In base `b`, one normally has `b` digit values:

```text
0, 1, ..., b - 1
```

The value of a representation:

```text
aₙaₙ₋₁...a₂a₁a₀
```

is:

```text
aₙ × bⁿ + aₙ₋₁ × bⁿ⁻¹ + ... + a₂ × b² + a₁ × b + a₀
```

with:

```text
0 ≤ aᵢ < b
```

## 3.2 Example in base 10

```text
538₁₀
```

means:

```text
5 × 10² + 3 × 10¹ + 8 × 10⁰
= 500 + 30 + 8
= 538
```

## 3.3 Example in base 2

```text
101101₂
```

means:

```text
1 × 2⁵
+ 0 × 2⁴
+ 1 × 2³
+ 1 × 2²
+ 0 × 2¹
+ 1 × 2⁰

= 32 + 8 + 4 + 1
= 45₁₀
```

## 3.4 Example in base 16

```text
2AF₁₆
```

means:

```text
2 × 16² + 10 × 16 + 15
= 512 + 160 + 15
= 687₁₀
```

## 3.5 Explicitly noting the base

When a representation is ambiguous, the base is noted as a subscript:

```text
10₂  = 2₁₀
10₈  = 8₁₀
10₁₀ = 10₁₀
10₁₆ = 16₁₀
```

Thus, the representation `10` always means "one unit of the base and zero units."

# 4. Important bases

## 4.1 Base 10 — decimal

Digits:

```text
0 1 2 3 4 5 6 7 8 9
```

Usage: almost all everyday human use.

Decomposition:

```text
10 = 2 × 5
```

Non-trivial divisors: 2 and 5.

## 4.2 Base 2 — binary

Digits:

```text
0 1
```

Technical advantages: two states are relatively easy to distinguish physically.

Examples of states that can represent a bit:

- low voltage / high voltage;
- charged / uncharged;
- magnetization in two directions;
- conducting transistor / non-conducting transistor.

## 4.3 Base 8 — octal

Digits:

```text
0 1 2 3 4 5 6 7
```

An octal digit corresponds exactly to **3 bits**:

```text
0₈ = 000₂
1₈ = 001₂
...
7₈ = 111₂
```

Octal remains visible in Unix, particularly for permissions:

```bash
chmod 755 script.sh
```

## 4.4 Base 16 — hexadecimal

Digits:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

A hexadecimal digit represents exactly **4 bits**.

```text
A₁₆ = 1010₂
F₁₆ = 1111₂
```

Hexadecimal is extremely convenient for condensing binary:

```text
1110101011011110₂
= EADE₁₆
```

## 4.5 Base 12 — duodecimal

The base 12 uses twelve digit values.

```text
12 = 2² × 3
```

It is divisible by:

```text
2, 3, 4, 6
```

This facilitates common fractions such as:

```text
1/2, 1/3, 1/4, 1/6
```

However, two additional symbols are required beyond 0–9.

Depending on the communities, you may encounter:

- `A` and `B`;
- `X` and `E`;
- dedicated duodecimal digits `↊` and `↋`.

## 4.6 Base 60 — sexagesimal

```text
60 = 2² × 3 × 5
```

It has many divisors:

```text
1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30, 60
```

Advantage: Many fractions have a finite representation.

Disadvantage: Memorizing sixty digit values would be cumbersome in an explicit modern numbering system.

# 5. Convert an arbitrary base to decimal

## 5.1 Power method

For:

```text
110101₂
```

we calculate:

```text
1 × 2⁵ + 1 × 2⁴ + 0 × 2³ + 1 × 2² + 0 × 2¹ + 1 × 2⁰
= 32 + 16 + 4 + 1
= 53
```

## 5.2 Horner's method

We can avoid explicitly calculating all powers.

For `2AF₁₆`:

```text
((2 × 16) + 10) × 16 + 15
= 42 × 16 + 15
= 687
```

General algorithm:

```text
valeur = 0
pour chaque chiffre :
    valeur = valeur × base + chiffre
```

This is an excellent method for programming a converter.

# 6. Convert a decimal integer to base b

## 6.1 Successive divisions

To convert `53₁₀` to base 2:

| Division | Quotient | Remainder |
| --- | ---: | ---: |
| 53 / 2 | 26 | 1 |
| 26 / 2 | 13 | 0 |
| 13 / 2 | 6 | 1 |
| 6 / 2 | 3 | 0 |
| 3 / 2 | 1 | 1 |
| 1 / 2 | 0 | 1 |

Read the remainders **from bottom to top**:

```text
53₁₀ = 110101₂
```

## 6.2 Example in hexadecimal

Convert `687` to base 16:

```text
687 = 42 × 16 + 15
42  = 2 × 16 + 10
2   = 0 × 16 + 2
```

Remainders:

```text
2, 10, 15
```

thus:

```text
687₁₀ = 2AF₁₆
```

# 7. Direct conversion between binary ↔ octal ↔ hexadecimal

## 7.1 Binary to hexadecimal

Group bits by 4 starting from the right.

```text
110101111011₂
```

becomes:

```text
1101 0111 1011
 D    7    B
```

Therefore:

```text
110101111011₂ = D7B₁₆
```

## 7.2 Hexadecimal to binary

Each digit becomes 4 bits:

```text
3A7₁₆
```

```text
3    A    7
0011 1010 0111
```

Therefore:

```text
3A7₁₆ = 001110100111₂
```

## 7.3 Binary to octal

Group by 3:

```text
110101111₂
```

```text
110 101 111
 6   5   7
```

Therefore:

```text
110101111₂ = 657₈
```

# 8. Fractions in positional notation

## 8.1 Positions after the decimal point

After the decimal point, powers become negative.

In base 10:

```text
12,34
= 1 × 10¹
+ 2 × 10⁰
+ 3 × 10⁻¹
+ 4 × 10⁻²
```

In binary:

```text
101,101₂
```

equals:

```text
1 × 2²
+ 0 × 2¹
+ 1 × 2⁰
+ 1 × 2⁻¹
+ 0 × 2⁻²
+ 1 × 2⁻³

= 4 + 1 + 1/2 + 1/8
= 5,625₁₀
```

## 8.2 Convert a decimal fraction to a base

For the fractional part, we use **successive multiplications**.

Convert `0.625₁₀` to binary:

```text
0,625 × 2 = 1,25  → chiffre 1
0,25  × 2 = 0,5   → chiffre 0
0,5   × 2 = 1,0   → chiffre 1
```

Therefore:

```text
0,625₁₀ = 0,101₂
```

## 8.3 Why some fractions are periodic

In base 10:

```text
1/3 = 0,333333...
```

In base 2:

```text
1/10₁₀ = 0,0001100110011...₂
```

A reduced fraction `p/q` has a **finite** representation in base `b` if all the prime factors of `q` are also prime factors of the base `b`.

### In base 10

```text
10 = 2 × 5
```

Therefore, denominators composed solely of 2 and 5 can have a finite representation.

```text
1/8  = 0,125
1/20 = 0,05
```

but:

```text
1/3 = 0,333...
```

### In base 2

The only prime factor of the base is 2.

Therefore:

```text
1/2, 1/4, 1/8, ...
```

are finite, but not:

```text
1/5
1/10
1/3
```

This property explains much of the surprises with binary floating-point numbers.

# 9. Arithmetic in an arbitrary base

## 9.1 Binary addition

Basic rules:

```text
0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 10₂
1 + 1 + 1 = 11₂
```

Example:

```text
   101101
 + 011011
 --------
  1001000
```

Verification:

```text
45 + 27 = 72
1001000₂ = 72₁₀
```

## 9.2 Subtraction

In base 2:

```text
10₂ - 1₂ = 1₂
```

As in decimal, you can borrow a unit from the higher position.

## 9.3 Multiplication

Multiplying by `10₂` is equivalent to shifting one position to the left:

```text
1011₂ × 10₂ = 10110₂
```

This corresponds to multiplication by 2.

Generally:

```text
x << n
```

mathematically corresponds to:

```text
x × 2ⁿ
```

if no size or sign limitations are involved.

## 9.4 Beware of simplistic optimizations

In modern code, you should not systematically replace:

```text
x * 8
```

with:

```text
x << 3
```

Compilers usually know how to optimize this type of expression. The clearest form is often preferable.

# 10. Analysis of the decimal system

## 10.1 Why base 10?

The common explanation is anthropological: humans have ten fingers and naturally used their hands for counting.

This is not proof that base 10 would be mathematically optimal.

## 10.2 Divisibility

```text
10 = 2 × 5
```

Fractions related to 2 or 5 are well represented:

```text
1/2  = 0,5
1/4  = 0,25
1/5  = 0,2
1/10 = 0,1
```

but:

```text
1/3 = 0,333...
1/6 = 0,1666...
```

## 10.3 The main advantage of decimal

Today, its main advantage is primarily the **network effect**:

- universal learning;
- instruments;
- standards;
- currency;
- documentation;
- human interfaces.

Switching an entire society to a different number base would be extremely costly.

# 11. Duodecimal System Analysis

## 11.1 Divisors

```text
12 = 2² × 3
```

Divisors:

```text
1, 2, 3, 4, 6, 12
```

## 11.2 Common Fractions

In base 12:

```text
1/2 = 0,6₁₂
1/3 = 0,4₁₂
1/4 = 0,3₁₂
1/6 = 0,2₁₂
```

These notations are very simple.

## 11.3 Counting 12 with one hand

A traditional method consists of using the thumb to point to the three phalanges of the other four fingers:

```text
4 doigts × 3 phalanges = 12
```

With the other hand to count dozens, one can reach 60.

# 12. Analysis of the sexagesimal system

## 12.1 Richness of divisors

```text
60 = 2² × 3 × 5
```

This factorization makes many common fractions simple.

## 12.2 Current legacy

Time:

```text
1 h = 60 min
1 min = 60 s
```

Angles:

```text
1° = 60′
1′ = 60″
```

## 12.3 Why not write everything in base 60?

A higher base reduces the number of positions needed but requires more elementary symbols.

This is a general trade-off:

- small base → few digits, long representations;
- large base → many digits, short representations.

# 13. What would be the "best" base?

The question has no universal answer.

## 13.1 Possible criteria

One can compare:

- number of digits to memorize;
- average length of representations;
- divisibility;
- simplicity of calculation tables;
- ease of conversion;
- adaptation to hardware;
- social cost of change;
- compatibility with existing systems.

## 13.2 Base 2

Advantages:

- simple hardware;
- minimal addition table;
- direct link with Boolean logic.

Disadvantage:

- long representations for humans.

## 13.3 Base 16

Advantages:

- very compact;
- perfect conversion with binary in groups of four bits.

Disadvantage:

- sixteen digits to memorize;
- common fractions related to 3 or 5 not particularly advantageous.

## 13.4 Base 12

A good compromise for some human fractional calculations.

## 13.5 Radix economy

A theoretical measure considers the trade-off between:

- number of symbols in the base;
- number of positions required.

Depending on the exact criterion chosen, bases close to `e ≈ 2.718` appear interesting, which explains the theoretical interest in bases 2 and 3.

This is however insufficient to designate a universally "best" base.

# 14. Binary in computing

## 14.1 Bit

A **bit** is an information unit that can take two states:

```text
0 ou 1
```

## 14.2 Byte

A byte contains 8 bits:

```text
1 octet = 8 bits
```

It can represent:

```text
2⁸ = 256
```

different configurations.

For an unsigned integer on 8 bits:

```text
0 à 255
```

## 14.3 Nibble

A group of 4 bits is sometimes called a **nibble**.

It corresponds exactly to one hexadecimal digit:

```text
0000 → 0
...
1111 → F
```

## 14.4 Multiples and prefixes

It is important to distinguish:

### Decimal SI prefixes

```text
1 kB = 1000 octets
1 MB = 1000² octets
1 GB = 1000³ octets
```

### Binary IEC prefixes

```text
1 KiB = 1024 octets
1 MiB = 1024² octets
1 GiB = 1024³ octets
```

> [!important]
> `MB` and `MiB` are not synonymous.

# 15. Hexadecimal in practice

## 15.1 Prefix `0x`

Many languages use:

```text
0x2A
```

to represent:

```text
42₁₀
```

Python:

```python
n = 0x2A
print(n)      # 42
print(hex(n)) # 0x2a
```

## 15.2 Web colors

A RGB color can be written:

```text
#RRGGBB
```

For example:

```text
#FF8000
```

corresponds to:

```text
R = 255
G = 128
B = 0
```

## 15.3 Memory dumps

Addresses and bytes are often displayed in hexadecimal because conversion from binary is immediate.

```text
00000000  48 65 6c 6c 6f
```

## 15.4 UUIDs and hashes

UUIDs, hashes, and binary identifiers are often rendered in hexadecimal, as it is compact and easily convertible.

# 16. Representation of unsigned integers

With `n` bits, an unsigned integer can represent:

```text
0 à 2ⁿ - 1
```

Examples:

| Bits | Minimum | Maximum |
| ---: | ---: | ---: |
| 8 | 0 | 255 |
| 16 | 0 | 65 535 |
| 32 | 0 | 4 294 967 295 |
| 64 | 0 | 18 446 744 073 709 551 615 |

## 16.1 Overflow

On a fixed width of 8 bits:

```text
255 = 11111111₂
```

Adding 1 would require:

```text
1 00000000₂
```

that is 9 bits.

The actual behavior depends on the language and type used:

- modulo `2ⁿ` return in some unsigned types;
- exception in some environments;
- arbitrary-size integer in others, for example the standard Python integer.

# 17. Representing negative integers

Several conventions have existed.

## 17.1 Sign + absolute value

A bit indicates the sign, the others indicate the value.

On 8 bits:

```text
+5 = 00000101
-5 = 10000101
```

Problem: two zeros.

```text
+0 = 00000000
-0 = 10000000
```

## 17.2 Ones' complement

Invert all bits.

```text
+5 = 00000101
-5 = 11111010
```

There are still two representations of zero.

## 17.3 Two's complement

This is the dominant representation of signed integers in modern computer architectures.

To obtain `-x` on `n` bits:

1. write `x`;
2. invert all bits;
3. add 1.

Example `-5` on 8 bits:

```text
+5            00000101
inversion     11111010
+ 1           11111011
```

Therefore:

```text
-5 = 11111011₂
```

## 17.4 Range

On `n` bits:

```text
-2ⁿ⁻¹ à 2ⁿ⁻¹ - 1
```

On 8 bits:

```text
-128 à 127
```

## 17.5 Why two's complement is convenient

The same binary addition can be used for both positive and negative numbers.

Example on 8 bits:

```text
  00000101   +5
+ 11111011   -5
----------
1 00000000
```

Ignoring the carry beyond the 8 bits:

```text
00000000
```

# 18. Signed overflow

An overflow is not the same as a simple binary carry.

On 8-bit signed:

```text
127 = 01111111
```

Add 1:

```text
01111111
00000001
--------
10000000
```

The pattern `10000000` represents `-128` in two's complement.

In many low-level languages, it's crucial to be very attentive to the exact semantics of signed or unsigned overflows.

# 19. Bitwise operations

## 19.1 AND

```text
1 AND 1 = 1
sinon      0
```

```text
1010
1100
---- AND
1000
```

## 19.2 OR

```text
1010
1100
---- OR
1110
```

## 19.3 XOR

```text
1010
1100
---- XOR
0110
```

## 19.4 NOT

On a fixed width:

```text
NOT 1010 = 0101
```

## 19.5 Masks

Testing a bit:

```python
READ = 0b001
WRITE = 0b010
EXECUTE = 0b100

permissions = READ | WRITE

if permissions & WRITE:
    print("écriture autorisée")
```

Unix octal permissions rely on this logic:

```text
r = 4 = 100₂
w = 2 = 010₂
x = 1 = 001₂
```

Therefore:

```text
rwx = 111₂ = 7₈
r-x = 101₂ = 5₈
```

# 20. Fixed-point

A **fixed-point** representation decides in advance how many bits are dedicated to the fractional part.

Conceptual example with 4 fractional bits:

```text
01011010
```

can be interpreted as:

```text
0101.1010₂
```

which is:

```text
5 + 1/2 + 1/8
= 5,625
```

## Advantages

- deterministic behavior;
- fast integer operations;
- useful in embedded systems, DSP, and finance depending on constraints.

## Disadvantages

- range and precision must be chosen in advance;
- risk of overflow;
- manual scaling management.

# 21. Floating-point

## 21.1 Scientific idea

Decimal scientific notation:

```text
6,022 × 10²³
```

separates:

- a coefficient;
- an exponent.

Binary floating-point follows a similar idea with precise rules.

## 21.2 IEEE 754

The current reference standard remains **IEEE 754-2019**, the active standard for floating-point arithmetic.

It defines:

- binary and decimal formats;
- operations;
- rounding modes;
- infinities;
- NaNs;
- exceptions and special cases.

## 21.3 binary32

The commonly called `float` IEEE 754 single-precision binary format uses 32 bits:

```text
1 bit  : signe
8 bits : exposant
23 bits: fraction
```

## 21.4 binary64

The binary double-precision format uses 64 bits:

```text
1 bit  : signe
11 bits: exposant
52 bits: fraction
```

Python typically uses this format for its `float` type on common platforms.

## 21.5 Normal form

For a finite normal number:

```text
(-1)^s × 1.fraction × 2^exposant
```

with a bias applied to the exponent field.

## 21.6 Special values

IEEE 754 notably provides:

```text
+∞
-∞
NaN
+0
-0
```

as well as **subnormal** numbers close to zero.

# 22. Why 0.1 is difficult in binary

In decimal:

```text
0,1 = 1/10
```

However:

```text
10 = 2 × 5
```

In base 2, the factor 5 cannot be absorbed by a power of 2.

Therefore, the representation of `0.1` is periodic in binary:

```text
0,00011001100110011...₂
```

It must be rounded to a finite number of bits.

This is why:

```python
0.1 + 0.2 == 0.3
```

typically returns:

```text
False
```

and:

```python
print(f"{0.1 + 0.2:.17f}")
```

shows a value close to:

```text
0.30000000000000004
```

> [!important]
> This is not a "Python bug". It is a consequence of finite binary floating-point representation.

# 23. Correctly comparing floats

For numerical calculations, we often compare with a tolerance.

```python
import math

assert math.isclose(0.1 + 0.2, 0.3)
```

Depending on the domain, we choose:

- absolute tolerance;
- relative tolerance;
- Decimal;
- Fraction;
- scaled integer.

## 23.1 Money

Avoid assuming that a `float` exactly represents cents.

Possible solutions:

```python
from decimal import Decimal

prix = Decimal("19.99")
tva = Decimal("0.20")
```

or use integers:

```text
1999 centimes
```

# 24. Endianness: byte order

Endianness does not change the mathematical value, but the order of bytes in memory or in a serialized representation.

Consider:

```text
0x12345678
```

For four bytes:

```text
12 34 56 78
```

## Big-endian

Most significant byte first:

```text
12 34 56 78
```

## Little-endian

Least significant byte first:

```text
78 56 34 12
```

> [!note]
> Endianness concerns the order of **bytes**, not whether a number would be "written backward" in its mathematical value.

# 25. BCD — Binary-Coded Decimal

**BCD** codes each decimal digit with 4 bits.

Example:

```text
59₁₀
```

BCD:

```text
5    9
0101 1001
```

This is not the usual binary representation of 59:

```text
59₁₀ = 00111011₂
```

## Why use BCD?

- Easy decimal conversion;
- Display;
- Domains where exact decimal is important;
- Some historical hardware and protocols.

## Cost

For 4 bits, six patterns are unused for a decimal digit:

```text
1010 à 1111
```

BCD is therefore less compact than pure binary.

# 26. Gray code

Gray code is a **code**, not a usual positional numeral system.

Successive values differ by only one bit.

Example with 3 bits:

| Decimal | Binary | Gray |
| ---: | ---: | ---: |
| 0 | 000 | 000 |
| 1 | 001 | 001 |
| 2 | 010 | 011 |
| 3 | 011 | 010 |
| 4 | 100 | 110 |
| 5 | 101 | 111 |
| 6 | 110 | 101 |
| 7 | 111 | 100 |

This can be useful for encoders and systems where multiple bits should not change simultaneously between adjacent states.

# 27. Balanced base and balanced ternary

A base can use negative digits.

**Balanced ternary**, for example, uses:

```text
-1, 0, +1
```

for the coefficients of powers of 3.

It is sometimes written as:

```text
T = -1
0 = 0
1 = +1
```

The number `2` can then be written as:

```text
1T₃
```

because:

```text
1 × 3 + (-1) = 2
```

Balanced ternary is interesting theoretically and has had historical applications, notably in ternary computers.

# 28. Negative bases

It is possible to construct positional systems with a negative base.

In base `-2`, called **negabinary**, numbers can be represented without a separate sign bit for positive and negative numbers.

Example:

```text
110₋₂
```

equals:

```text
1 × (-2)² + 1 × (-2)¹ + 0
= 4 - 2
= 2
```

These bases are mainly interesting to understand that conventional practices are not the only possible ones.

# 29. Boby Lapointe's bibi-binaire system

## 29.1 Origin

Robert "Boby" Lapointe (1922–1972), a French songwriter and mathematician, devised a graphical and phonetic representation of hexadecimal digits in 1968.

He filed French patent **n° 1 569 028**, titled *Method of Information Coding*, on March 28, 1968. The patent was granted in 1969.

The system is generally called:

- **bibi-binaire system**;
- **Bibi system**.

This is not a new base in the mathematical sense: it is an **original notation for base 16**, closely tied to binary.

## 29.2 Why "bibi-binaire"?

The wordplay relies on:

```text
16 = 2⁴ = 2^(2²)
```

Boby Lapointe plays on the idea of "binary", "bi-binary", then "bibi-binary".

## 29.3 Phonetic construction

Hexadecimal digits are split into two groups of two bits.

### Two most significant bits → consonant

| Bits | Consonant |
| --- | --- |
| `00` | H |
| `01` | B |
| `10` | K |
| `11` | D |

### Two least significant bits → vowel

| Bits | Vowel |
| --- | --- |
| `00` | O |
| `01` | A |
| `10` | E |
| `11` | I |

Each digit thus becomes a syllable of consonant + vowel.

## 29.4 Correct table of the 16 digits

| Decimal | Hex | Binary | Bibi |
| ---: | ---: | ---: | --- |
| 0 | 0 | `0000` | HO |
| 1 | 1 | `0001` | HA |
| 2 | 2 | `0010` | HE |
| 3 | 3 | `0011` | HI |
| 4 | 4 | `0100` | BO |
| 5 | 5 | `0101` | BA |
| 6 | 6 | `0110` | BE |
| 7 | 7 | `0111` | BI |
| 8 | 8 | `1000` | KO |
| 9 | 9 | `1001` | KA |
| 10 | A | `1010` | KE |
| 11 | B | `1011` | KI |
| 12 | C | `1100` | DO |
| 13 | D | `1101` | DA |
| 14 | E | `1110` | DE |
| 15 | F | `1111` | DI |

> [!warning]
> An older version of this course incorrectly associated `A→DO`, `B→DA`, etc. The correct table is `A→KE`, `B→KI`, `C→DO`, `D→DA`, `E→DE`, `F→DI`.

## 29.5 Example: 71 Decimal

Convert:

```text
71₁₀ = 47₁₆
```

Then:

```text
4₁₆ → BO
7₁₆ → BI
```

Therefore:

```text
71₁₀ = 47₁₆ = BOBI
```

and **not** `BIBI`.

`BIBI` corresponds to:

```text
77₁₆ = 119₁₀
```

## 29.6 Example: 2000 Decimal

```text
2000₁₀ = 7D0₁₆
```

Therefore:

```text
7 → BI
D → DA
0 → HO
```

Reading:

```text
BIDAHO
```

## 29.7 Graphical Representation

Boby Lapointe also designed sixteen glyphs whose shapes derive from the four bits.

[[SystemeNumériqueBibiBinaire_processed.png]]

The symbols therefore have a visual link to the binary representation and are not arbitrary digits.

## 29.8 What Bibi Is Not

The Bibi system is not:

- an encryption;
- a cryptographic system;
- a compression;
- a modern replacement for machine binary formats.

It is an original phonetic and graphical representation of hexadecimal digits.

## 29.9 Pedagogical Value

Bibi clearly shows the link between:

```text
4 bits
  ↓
1 chiffre hexadécimal
  ↓
1 syllabe Bibi
```

It is therefore a playful tool for teaching:

- binary;
- hexadecimal;
- the concept of encoding;
- the distinction between value and representation.

# 30. Conversion with Python

## 30.1 Built-in Functions

```python
n = 42

print(bin(n))  # 0b101010
print(oct(n))  # 0o52
print(hex(n))  # 0x2a
```

## 30.2 Parsing a String

```python
print(int("101010", 2))  # 42
print(int("52", 8))      # 42
print(int("2A", 16))     # 42
```

Python accepts bases 2 to 36 with `int(text, base)`.

## 30.3 Formatting

```python
n = 42

print(f"{n:b}")  # 101010
print(f"{n:o}")  # 52
print(f"{n:x}")  # 2a
print(f"{n:X}")  # 2A
```

With padding:

```python
n = 42
print(f"{n:08b}")
```

Result:

```text
00101010
```

## 30.4 Generic Converter

```python
DIGITS = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"


def to_base(n: int, base: int) -> str:
    if not 2 <= base <= len(DIGITS):
        raise ValueError("base non supportée")

    if n == 0:
        return "0"

    sign = "-" if n < 0 else ""
    n = abs(n)
    out: list[str] = []

    while n:
        n, remainder = divmod(n, base)
        out.append(DIGITS[remainder])

    return sign + "".join(reversed(out))


print(to_base(687, 16))
```

Result:

```text
2AF
```

## 30.5 Bibi Converter

```python
BIBI = [
    "HO", "HA", "HE", "HI",
    "BO", "BA", "BE", "BI",
    "KO", "KA", "KE", "KI",
    "DO", "DA", "DE", "DI",
]


def to_bibi(n: int) -> str:
    if n < 0:
        raise ValueError("exemple limité aux entiers positifs")

    hexa = format(n, "X")
    return "".join(BIBI[int(ch, 16)] for ch in hexa)


print(to_bibi(71))    # BOBI
print(to_bibi(2000))  # BIDAHO
```

# 31. Representing an Integer in a Specific Number of Bits

## 31.1 Unsigned

```python
n = 13
print(f"{n:08b}")
```

```text
00001101
```

## 31.2 Two's Complement

To simulate a representation on `bits` bits:

```python
def twos_complement(n: int, bits: int) -> str:
    mask = (1 << bits) - 1
    return format(n & mask, f"0{bits}b")


print(twos_complement(-5, 8))
```

```text
11111011
```

# 32. Inspecting a Float

Python allows observing the floating-point value in different ways.

```python
x = 0.1

print(x.hex())
print(x.as_integer_ratio())
```

`as_integer_ratio()` shows the exact rational fraction actually represented by the `float`.

To understand the raw binary pattern:

```python
import struct

x = 0.1
raw = struct.pack(">d", x)
print(raw.hex())
```

The notation `>d` means:

- `>`: big-endian for serialization;
- `d`: double-precision floating point.

# 33. Common Mistakes

## 33.1 Confusing Number and String

```text
"42"
```

is a string composed of the characters `'4'` and `'2'`.

The number:

```text
42
```

is a numerical value.

## 33.2 Thinking Computers "Store Numbers in Hexadecimal"

Computers generally store **bits**. Hexadecimal is mainly a compact human notation for these bits.

## 33.3 Thinking a Byte Always Equals a Character

False: UTF-8 can use multiple bytes for a Unicode character.

See [[Informatique]].

## 33.4 Confusing Bit and Byte

```text
Mb = mégabit
MB = mégaoctet / megabyte
```

In first approximation:

```text
1 MB = 8 Mb
```

without considering here the differences between decimal and binary prefixes.

## 33.5 Believing `0.1` Is Always Exact

In binary floating point, no.

## 33.6 Claiming One Base Is Better Without Specifying the Criterion

Divisibility, compactness, hardware, learning, and social conventions do not always yield the same optimum.

## 33.7 Confusing Bibi-Binary and Base 4

Bibi-binary represents **hexadecimal** digits. It derives its phonetics from bit pairs but remains a base 16 notation.

# 34. Quick Reference Table

| Decimal | Binary | Octal | Hex | Bibi |
| ---: | ---: | ---: | ---: | --- |
| 0 | 0000 | 0 | 0 | HO |
| 1 | 0001 | 1 | 1 | HA |
| 2 | 0010 | 2 | 2 | HE |
| 3 | 0011 | 3 | 3 | HI |
| 4 | 0100 | 4 | 4 | BO |
| 5 | 0101 | 5 | 5 | BA |
| 6 | 0110 | 6 | 6 | BE |
| 7 | 0111 | 7 | 7 | BI |
| 8 | 1000 | 10 | 8 | KO |
| 9 | 1001 | 11 | 9 | KA |
| 10 | 1010 | 12 | A | KE |
| 11 | 1011 | 13 | B | KI |
| 12 | 1100 | 14 | C | DO |
| 13 | 1101 | 15 | D | DA |
| 14 | 1110 | 16 | E | DE |
| 15 | 1111 | 17 | F | DI |

# 35. Practical Exercises

## TP 1 — Read a Positional Representation

Convert to decimal:

```text
101101₂
725₈
3AF₁₆
10201₃
```

For each number:

1. write the sum of powers;
2. calculate the value;
3. verify with Python.

## TP 2 — Conversions by Successive Division

Convert:

```text
42
127
255
2026
4095
```

to:

- base 2;
- base 8;
- base 16.

Do not use `bin()`, `oct()`, or `hex()` for the first step.

## TP 3 — Grouped Conversion

Convert without going through decimal:

```text
101101110011₂ → hex
7AF₁₆         → binaire
111010101₂    → octal
653₈          → binaire
```

## TP 4 — Fractions

Convert:

```text
0,625₁₀
0,375₁₀
5,125₁₀
```

to binary.

Then determine which of the following fractions have a finite binary representation:

```text
1/2
1/3
1/4
1/5
1/8
1/10
3/16
```

Justify with the prime factors of the denominator.

## TP 5 — Two's Complement

Represent on 8 bits:

```text
5
-5
42
-42
127
-128
```

Then verify the additions:

```text
5 + (-5)
42 + (-17)
```

## TP 6 — Detect an Overflow

Study on 8-bit signed numbers:

```text
100 + 40
70 + 70
-100 - 40
```

For each operation:

1. write the operands in two's complement;
2. perform the binary addition;
3. interpret the result;
4. explain any overflow.

## TP 7 — Binary Masks

Create the following permissions:

```text
READ    = 001
WRITE   = 010
EXECUTE = 100
```

Then write Python functions:

```python
has_permission(mask, permission)
add_permission(mask, permission)
remove_permission(mask, permission)
```

## TP 8 — Understand 0.1

In Python:

```python
x = 0.1
```

Observe:

```python
x.hex()
x.as_integer_ratio()
format(x, ".60f")
```

Then explain why:

```python
0.1 + 0.2 != 0.3
```

## TP 9 — Base 12 vs Base 10

Compare the representations of:

```text
1/2
1/3
1/4
1/5
1/6
1/8
1/12
```

between bases 10 and 12.

Then answer:

> Is base 12 "better"?

The answer must specify the criteria used.

## TP 10 — Bibi Converter

Write two functions:

```text
to_bibi(n: int) -> str
from_bibi(text: str) -> int
```

Minimum tests:

```text
0    ↔ HO
15   ↔ DI
71   ↔ BOBI
119  ↔ BIBI
2000 ↔ BIDAHO
```

## TP 11 — Decode a Hexadecimal Frame

We receive:

```text
48 65 6C 6C 6F 20 21
```

1. convert each byte to decimal;
2. convert to binary;
3. find the corresponding ASCII value;
4. explain why hexadecimal is convenient for this type of dump.

## TP 12 — Design a Base

Imagine a numbering system for one of the following domains:

- cooking;
- time measurement;
- embedded computing;
- manual counting;
- education.

Define:

- base;
- digits;
- notation;
- advantages;
- disadvantages;
- favored fractions;
- method for converting to decimal.

# 36. Final Project — Number System Laboratory

Create a small command-line Python program:

```text
numeration
```

capable of:

```text
numeration convert 42 --from 10 --to 2
numeration convert 2A --from 16 --to 10
numeration bibi encode 2000
numeration bibi decode BIDAHO
numeration twos-complement -42 --bits 8
numeration float 0.1
```

## Requirements

### Conversion

Support at least:

```text
bases 2 à 36
```

### Validation

Reject:

```text
102₂
G₁₆
```

### Bibi

Use the correct table:

```text
HO HA HE HI BO BA BE BI KO KA KE KI DO DA DE DI
```

### Two's Complement

Verify that the number fits within the requested width.

### Floating Points

Display:

- Python hexadecimal representation;
- exact rational ratio;
- `binary64` bytes;
- explanation of the rounding.

### Tests

Add automated tests for conversions and edge cases.

# 37. Mastery Checklist

We can explain:

- [ ] number vs representation;
- [ ] digit vs value;
- [ ] positional base;
- [ ] weight of a position;
- [ ] conversion to decimal;
- [ ] successive divisions;
- [ ] multiplication of the fractional part;
- [ ] binary ↔ octal/hex grouping;
- [ ] binary addition;
- [ ] bit, nibble, and byte;
- [ ] two's complement;
- [ ] range of signed/unsigned integers;
- [ ] overflow;
- [ ] bitwise operations;
- [ ] fixed-point;
- [ ] principle of IEEE 754;
- [ ] why `0.1` is not exact in binary;
- [ ] difference between BCD and binary;
- [ ] difference between Gray code and numeral system;
- [ ] interest of base 12 and base 60;
- [ ] operation of bibi-binaire;
- [ ] correct Bibi table.

# 38. Glossary

**Base / radix**
: Number of digit values in a standard positional numeral system.

**Bit**
: Binary unit capable of taking two states.

**Byte / octet**
: Group of 8 bits in modern computing usage.

**Digit**
: Elementary symbol participating in the writing of a number.

**Two's complement**
: Dominant representation for signed binary integers.

**Endianness**
: Order of bytes when storing or transmitting a multi-byte value.

**Exponent**
: Part of a floating-point number controlling the scale of the value.

**Hexadecimal**
: Base-16 numeral system.

**IEEE 754**
: Reference standard for floating-point arithmetic.

**Nibble**
: Group of four bits.

**Positional numeral system**
: System where the contribution of a digit depends on its position.

**Overflow**
: Mathematical result outside the range representable by the used type.

**Radix point**
: Generalization of the decimal separator to any base.

**Significand**
: Significant part of a floating-point representation.

**Subnormal**
: IEEE 754 value very close to zero represented with reduced precision.

# 39. References and Further Reading

## Numeral Systems

- Donald E. Knuth, *The Art of Computer Programming*, volume 2, for many aspects of representation and arithmetic.
- Python documentation: `int`, `bin`, `oct`, `hex`, formatting, and `float`.

## Floating-Point

- **IEEE 754-2019 — IEEE Standard for Floating-Point Arithmetic**: active standard at the time of this update.
- David Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic*.

## Bibi-binaire

- Robert Jean Lapointe, French patent **n° 1 569 028**, *Information Coding Method*, filed March 28, 1968.
- Jean-Marc Font, Jean-Claude Quiniou, Gérard Verroust et al., *Non-Human Brains: Introduction to Computer Science*, 1970.
- See also the already linked article in the previous version of the course: [Boby Lapointe, singer and mathematician who invented the Bibi numeral system](https://www.sciencesetavenir.fr/fondamental/mathematiques/boby-lapointe-chanteur-et-matheux-inventeur-de-la-numerotation-bibi_37872).

# 40. Key Points to Remember

1. A number and its representation are two different things.
2. In base `b`, each position represents a power of `b`.
3. Binary is suited for machines; hexadecimal is suited for humans reading binary.
4. Two's complement efficiently handles signed integers.
5. A finite fraction in one base can be periodic in another.
6. IEEE 754 represents an immense range of values but with finite precision.
7. `0.1` cannot be represented exactly in finite binary floating-point.
8. There is no "best base" independent of the chosen criterion.
9. Bibi-binaire by Boby Lapointe is a phonetic and graphical notation for hexadecimal.
10. The correct table ends with `... KO KA KE KI DO DA DE DI`.
