---
schema_version: 1
uid: 01M02EX5C4STKWCJ8SRDTDR88H
titre: Python
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- programmation
- python
resume: 'Foundational course on Python: history and version lifecycle, resources from python.org, PEP, syntax, types, control structures, functions and classes, type annotations and generic types, dataclasses, pathlib, asynchronous programming, tests, modules and tooling.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-05-10
date_modification: 2026-12-19
date_verification: 2026-08-28
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C4GRWP4Q699FKAESKA
empreinte_source: 1b3a956fa1621d10c7181fa3af666462
---
# Python

> [!abstract] Objective
> Master modern Python, from basic syntax to project tooling: types and collections, iterators and generators, functions, annotations and generic types, classes and decorators, exceptions, modules, dataclasses, `pathlib`, asynchronous programming, testing, virtual environments, and code quality.

Bash scripting can quickly resemble development, so why not use a proper programming language?

See also: [[Algorithmes avancés en Python]], [[Data Mining en Python]], [[Sécurité avec Python]], [[Design patterns]], [[Visual studio code]].

# Course Outline

1. Introduction and ecosystem
2. Object-oriented programming concepts
3. First steps and basic syntax
4. Strings
5. Numeric types
6. Singleton types
7. Sequences, dictionaries, and sets
8. List comprehensions
9. Iterators and generators
10. Operators
11. Control structures
12. Functions
13. Type annotations
14. Classes
15. Python design patterns
16. Decorators
17. Exceptions
18. Modules and packages
19. Advanced templating: from f-strings to T-strings (Python 3.14)
20. Descriptors
21. Dataclasses
22. The `pathlib` module
23. Asynchronous programming: `async` and `await`
24. Testing your code
25. Main modules
26. Virtual environments
27. Code quality and debugging
28. Resources

# 1. Introduction and Ecosystem

## 1.1 History

Python was created in late 1986 by Guido van Rossum at Centrum Wiskunde & Informatica (CWI), a research institute for mathematics and computer science in the Netherlands. The language was inspired by the ABC programming language, a high-level language used for teaching programming.

In 1995, with the release of version 1.2, Python development was funded by the Corporation for National Research Initiatives (CNRI), a non-profit organization based in the United States.

In 2000, Python moved to version 2.0. At that time, Python development was supported by BeOpen.com, a company that hired Guido van Rossum and several key Python developers.

In 2001, the Python development team joined Digital Creations (which later became Zope Corporation), a company that developed the open-source content management system Zope, written in Python.

Also in 2001, the Python Software Foundation (PSF) was established. The PSF is a non-profit organization that owns the copyright to Python and manages the development and distribution of the language. With the creation of the PSF, Python code was fully released under the Python Software Foundation License, an open-source license approved by the Open Source Initiative.

Since then, Python has continued to evolve and grow in popularity, becoming one of the most popular programming languages in the world. Python 3.0, a major revision of the language that is not fully backward-compatible, was released in 2008. In July 2018, Guido van Rossum decided to step down from his role as BDFL (Benevolent Dictator for Life) of Python, and a governing board was formed to guide Python's future evolution.

## 1.2 The python.org Website

The [python.org](https://www.python.org/) website is the official site for the Python programming language. It provides a wealth of useful resources for both beginners and experienced Python developers.

### 1.2.1 Documentation

The site contains comprehensive Python documentation, including beginner tutorials, detailed guides on specific Python features, and complete documentation of the Python standard library.

### 1.2.2 Downloads

The latest versions of Python can be downloaded from the website. It provides binaries for various platforms, including Windows, Mac OS, and Linux.

### 1.2.3 PEPs

The site contains a complete list of Python Enhancement Proposals (PEPs), which are the official proposals for improving the Python language. PEPs include proposals for new features, information about the decision-making process, and historical documents.

### 1.2.4 Community

The site provides links to various Python community groups and forums, including the Python-Dev and Python-ideas mailing lists. There are also links to Python community events, such as PyCon.

### 1.2.5 Learning Resources

In addition to the official documentation, the site offers links to other learning resources, such as books, online courses, and interactive tutorials.

### 1.2.6 Blogs

The site also hosts the official Python blog, which provides news and important announcements regarding Python development.

## 1.3 PEPs

PEPs (Python Enhancement Proposals, or Python Improvement Proposals) are documents that describe new features or significant changes to the Python programming language. Each PEP is a technical document that details either a new feature, a design or coding standard, or a procedure.

There are several types of PEPs.

### 1.3.1 Standard PEPs

These are proposals that describe a new feature or a modification to the Python language. They are numbered and go through a review and approval process.

### 1.3.2 Informational PEPs

These are documents that provide general information to the Python community. They do not introduce new features and do not represent a policy change.

### 1.3.3 Process PEPs

These are documents that describe a new process for managing the Python language or propose a modification to an existing process.

### 1.3.4 Approval Process

The approval process for a PEP includes several steps:

1. **PEP Creation**: The PEP author writes a document that details the proposal.

2. **PEP Discussion**: The proposal is then submitted to the Python community for discussion. This is typically done on the python-dev mailing list.

3. **PEP Revision**: Based on the feedback received, the PEP author may make changes to the proposal.

4. **Decision**: A PEP is accepted or rejected by the BDFL (Benevolent Dictator for Life), a role historically held by Python's creator, Guido van Rossum. Since his retirement in 2018, this role has been handled by a steering committee.

5. **Implementation**: If a PEP is accepted, it is then implemented in the Python language.

It is important to note that not all PEPs result in language changes. Some are rejected, while others remain as proposals without ever being implemented. PEPs are an important tool for facilitating communication and coordination within the Python community.

## 1.4 pip

To install libraries, we will use the **pip** utility.

PIP (Pip Installs Packages) is a package management system used to install and manage Python software packages. Python users can use PIP to install packages from the Python Package Index (PyPI) and other repositories. PIP offers the following features:

- Installing Python packages.
- Uninstalling Python packages.
- Updating Python packages.
- Searching for Python packages on PyPI.
- Managing dependencies of Python packages.

To use PIP, you must first install it. PIP is usually already installed if you have Python version 2.7.9+ or Python 3.4+. Otherwise, you can install it manually.

## 1.5 PyPI

PyPI (Python Package Index) is a software repository for the Python programming language. Python users can search for, download, and install Python packages from PyPI using PIP or other tools.

PyPI hosts thousands of packages covering a wide variety of problems, ranging from web "frameworks" to scientific libraries, development tools, and standalone applications.

PyPI is also the platform where developers can publish their own packages for others to use. To publish a package on PyPI, you need a PyPI account and must follow the instructions for packaging your software and uploading it.

In summary, PIP and PyPI are two essential tools for any Python developer. PIP is used to install and manage Python packages, while PyPI is where these packages are hosted and shared.

## 1.6 Installing a library

The correct command invokes the `pip` module, not a non-existent `install` module:

```bash
python3 -m pip install matplotlib
```

The `python3 -m pip` form is preferable to the simple `pip`: it ensures the library is installed for **the interpreter we just named**, and not for another `python` present in the `PATH`. This is the most common cause of the infamous "I just installed it and it can't find it."

Since Python 3.11, installing a package in the system interpreter is rejected on most distributions ([PEP 668](https://peps.python.org/pep-0668/)):

```text
error: externally-managed-environment
```

This rejection is a protection, not an obstacle: it prevents a `pip install` from overwriting a library the system depends on. The answer is not `--break-system-packages`, but a virtual environment:

```bash
python3 -m venv ~/venvs/mon_projet
source ~/venvs/mon_projet/bin/activate
python3 -m pip install matplotlib
```

## 1.7 Python versions and their lifecycle

Since Python 3.9, a major version is released **every October**. Each receives two years of full support, followed by three years of security fixes — totaling five years of useful life.

| Version | Release | End of life | Key points |
| --- | --- | --- | --- |
| 3.10 | Oct 2021 | Oct 2026 | `match`, `\|` operator for type unions |
| 3.11 | Oct 2022 | Oct 2027 | Performance gains, `TaskGroup`, `Self` |
| 3.12 | Oct 2023 | Oct 2028 | Generic syntax `def f[T]()` |
| 3.13 | Oct 2024 | Oct 2029 | Improved REPL, GIL-free interpreter (experimental) |
| 3.14 | Oct 2025 | Oct 2030 | Template strings `t""`, deferred evaluation annotations |
| 3.15 | Oct 2026 | Oct 2031 | UTF-8 by default, new profiler |

As of the writing of this course, **Python 3.14.7 is the latest stable version** and Python 3.15 is in candidate release phase.

Two practical consequences.

**Python 3.9 reached end-of-life in October 2025**, and 3.10 will end in October 2026: code written today can safely use `match`, `TaskGroup`, `list[int]` syntax, and the `|` operator for type unions.

**The system-installed version is not always the latest.** A stable distribution often freezes an older version. The command to determine which version is used is:

```bash
python3 --version
```

and, if unsure which version will actually run your script:

```bash
python3 -c "import sys; print(sys.version)"
```

# 2. Object-oriented programming concepts

## 2.1 The concept of an object

The object is one of the **fundamental** concepts of object-oriented programming (OOP).  
It represents the basic unit with which we model and manipulate data in a program.

An object can be understood as an **autonomous entity** that groups:

- a **state**, represented by a set of **attributes**;    
- a **behavior**, represented by a set of **methods**.    

On the technical level, each object occupies a **distinct memory space**. Two objects derived from the same definition (the same class) are therefore independent of each other: they are located in different memory spaces and possess their own attribute values, even though they share the same structure and behaviors.

An object is always an **instance of a class**. The class defines the _general form_ (the possible attributes and available methods), while the object corresponds to a _concrete realization_ of that form, with a specific state at a given moment.

In a program, objects interact exclusively through their methods. This approach promotes:

- the **encapsulation** of data;
- the **readability** of the code;
- the **modularity** of software systems.

Finally, it is important to note that in **Python**, _everything is an object_:  
numbers, strings, functions, and even classes themselves are objects. This uniformity of the object model is a central characteristic of the language.

## 2.2 The Concept of Class

The class is also a **central** concept in object-oriented programming.

A class can be viewed as the **abstract definition of an object type**. To take a concrete analogy, we can compare this to the definition of the word *Human* in a dictionary. All humans correspond to this general definition, but each possesses unique characteristics: a birth date, birthplace, parents, etc.

When we encounter a human, we expect them to possess a certain number of properties common to all humans, while also having an **individual state**. In OOP, we would say that this human is an **instance** of the class `Humain`.
The terms *instance* and *object* are synonymous: a particular human is an object of type `Humain`.

More formally, in object-oriented programming:

* a **class** is a model that defines **attributes** (the properties) and **methods** (the behaviors) common to a set of objects;
* an **object** is a concrete instance of that class, possessing its own state and using the behaviors defined by the class.

Every object belongs to at least one class (and, in Python, potentially multiple classes through the mechanisms of multiple inheritance).

## 2.3 Generalization and Inheritance

In reality, a human shares many characteristics with other animals. It is therefore relevant to model this by defining a class `Animal`, and then having the `Humain` class **inherit** from it.

We call this mechanism **generalization**, also known as **inheritance**.

* The `Animal` class will contain attributes and behaviors common to all animals (for example: birth date, diet, ability to move).
* The `Humain` class will only define elements **specific** to humans (such as mother tongue, certain cognitive or social abilities).

Inheritance allows expressing a **"is-a"** relationship:
*A human is an animal.*

From a software perspective, inheritance offers several major advantages:

* it avoids **code redundancy** by factoring out common features;
* it promotes **reusability** and **extensibility**;
* it improves the **readability** and **maintainability** of programs.

However, we will see that inheritance should be used judiciously, and that other complementary mechanisms (composition, implicit interfaces, duck typing in Python) exist to effectively structure an object-oriented program.

# 3. First Steps and Basic Syntax

## 3.1 The `print` Statement

The `print` function in Python is a built-in function that allows you to display text or values in the console or terminal where the program is executed. The `print` function displays the passed arguments as strings, separated by spaces, and ends the output with a newline character, unless otherwise specified.

Here are some examples of using the `print` function in Python:

### 3.1.1 Displaying a simple string

```python
print("Bonjour tout le monde !")
```

### 3.1.2 Displaying multiple strings or values separated by commas

```python
nom = "Michaël"
age = 50
print("Bonjour, je m'appelle", nom, "et j'ai", age, "ans.")
```

### 3.1.3 Using f-strings (format string literals) to format the output

```python
nom = "Michaël"
age = 50
print(f"Bonjour, je m'appelle {nom} et j'ai {age} ans.")
```

### 3.1.4 Modifying the separator between arguments passed to the `print` function

```python
print("John", "Doe", sep="-")
```

### 3.1.5 Removing the newline at the end of the `print` function by modifying the `end` parameter

```python
print("Hello, World!", end="")
```

## 3.2 Exercise

1. Declare three integer variables: `annee`, `mois`, `jour`.
2. Ask the user to enter their birth year, month, and day as integers.
3. Display the day and month as two-digit numbers, and the year as a four-digit number.

For example, if the user enters 9 March 2001, the program should output `09/03/2001`.

## 3.3 Primitive access to type information

### 3.3.1 `id()`

The `id()` function returns the unique identifier of a Python object. This identifier is an integer representing the object's memory address. The identifier of an object is guaranteed to be unique and constant for the lifetime of the object.

Example of using `id()`:

```python
a = "Bonjour"
b = a

print(id(a))  # Affiche un entier, par exemple, 140703088628496
print(id(b))  # Affiche le même entier que celui de a, car a et b font référence au même objet
```

### 3.3.2 `type()`

The `type()` function returns the type of a Python object. The type of an object determines the class it belongs to and defines the operations possible on that object, as well as the methods and attributes it possesses.

Example of using `type()`:

```python
a = 42
b = "Bonjour"

print(type(a))  # Affiche <class 'int'>
print(type(b))  # Affiche <class 'str'>
```

### 3.3.3 `dir()`

The `dir()` function returns a list of attributes (variables and methods) of a given object. If no argument is provided, the function returns the list of names in the local scope.

Example of using `dir()`:

```python
class MaClasse:
    x = 42

    def ma_methode(self):
        pass

objet = MaClasse()

print(dir(objet))
# Affiche une liste contenant les attributs et méthodes de l'objet, par exemple :
# ['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__',
#  '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__',
#  '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'ma_methode', 'x']
```

In this example, `dir()` returns the list of attributes and methods of an object of type `MaClasse`, including special methods and methods inherited from the parent class (here, `object`).

### 3.3.4 `help()`

The `help()` function allows you to display help information about objects, such as modules, classes, functions, methods, and data types. It enables you to obtain information about an object or function in the Python shell, that is, during execution.

When we call `help()` with an object as an argument, the function displays a detailed description of the object, including its signature (for functions and methods), its documentation (docstring), the list of its attributes and methods (for classes), and other relevant information.

Some examples of usage:

#### 3.3.4.1 Getting help on a module

```python
import math
help(math)
```

#### 3.3.4.2 Getting help on a class

```python
help(list)
```

#### 3.3.4.3 Getting help on a function or method

```python
help(print)
```

#### 3.3.4.4 Getting help on a data type

```python
help(str)
```

#### 3.3.4.5 Getting help on Python

If we call the `help()` function without an argument, it launches an interactive help session in the console, and entering a variable name allows you to obtain information about the referenced object.

Example:

```python
help()
```
```txt
Welcome to Python help utility!

help> print
Help on built-in function print in module builtins:

print(...)
    print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

    Prints the values to a stream, or to sys.stdout by default.
    Optional keyword arguments:
    file:  a file-like object (stream); defaults to the current sys.stdout.
    sep:   string inserted between values, default a space.
    end:   string appended after the last value, default a newline.
    flush: whether to forcibly flush the stream.
```

## 3.4 Comments

Comments are portions of text added to the source code of a program to explain or clarify the code. They are intended to be read by developers and are ignored by the Python interpreter when executing the code. Comments are useful for improving the readability and maintainability of the code by providing additional information or explaining design decisions.

In Python, there are two types of comments: single-line comments and multi-line comments.

### 3.4.1 Single-Line Comments

The hash character (#) starts single-line comments. Any text following the hash until the end of the line is considered a comment and will be ignored by the Python interpreter.

Example:

```python
# Ceci est un commentaire sur une seule ligne
print("Bonjour le monde !")  # Nous pouvons ajouter un commentaire en fin de ligne
```

### 3.4.2 Multi-Line Comments

Multi-line comments are written using multi-line string literals with triple quotes ("""...""" or '''...'''). Although they are not technically comments, they are often used for this purpose because the Python interpreter ignores unassigned string literals.

Example:

```python
"""
Ceci est un commentaire
multiligne en Python
"""

print("Bonjour le monde !")
```

Multi-line string literals are also used as docstrings to document modules, classes, and functions in Python. In this case, they are not ignored by the interpreter and can be accessed using the `help()` function or the `__doc__` attribute of the corresponding object.
```python
def f(p:int=0)->int:
    """A documented function which computes square of p
    Args:
        p (int, optional): The parameter. Defaults to 0.

    Returns:
        int: The square of p
    >>> f(2)
        4
    """
    return p**2

help(f)
Help on function f in module __main__:

f(p: int = 0) -> int
    A documented function which computes square of p
    Args:
        p (int, optional): The parameter. Defaults to 0.
    
    Returns:
        int: The square of p
    >>> f(2)
        4

```

## 3.5 Indentation

In Python, indentation (spaces at the beginning of certain code lines) is very important. It is used to define the code block associated with a particular control structure (such as a loop or condition), a function, or a class.

This means that unlike many other programming languages, where code blocks are typically delimited by braces `{}`, in Python, the indentation itself defines the blocks.

For example, here is how a `for` loop would be written in Python:

```python
for i in range(5):
    print(i)  # Cette ligne est dans le bloc de la boucle 'for' car elle est indentée
print("Fin de la boucle")  # Cette ligne n'est pas dans le bloc de la boucle 'for' car elle n'est pas indentée
```

In this example, the line `print(i)` is inside the `for` loop block because it is indented. It will therefore be repeated for each iteration of the loop. On the other hand, the line `print("Fin de la boucle")` is not inside the `for` loop block because it is not indented. It will therefore be executed once all loop iterations have been completed.

## 3.6 The `pass` Statement

In Python, the `pass` statement is an operation that does nothing. It is generally used as a placeholder when a syntactically required declaration needs to be present but no action is required. For example, it can be used to create an empty class, function, or loop, pending the addition of content later:

```python
def ma_fonction():
    pass  # Je remplirai cette fonction plus tard
```

## 3.7 The `...` (Ellipsis) Statement

In Python, the `...` symbol is also used as a placeholder, similar to `pass`. However, its usage is slightly different.

In Python, `...` is a special constant called "Ellipsis". By default, it has no behavior and is typically used as a placeholder when we want to indicate that code should be added later.

We can use it in the same way as `pass` to create an empty structure, for example a class, function, or loop:

```python
def ma_fonction():
    ...  # Je remplirai cette fonction plus tard
```

However, Ellipsis also has specific uses in certain contexts, such as indexing high-dimensional data structures in scientific libraries like NumPy.

Additionally, some type-checking tools use Ellipsis to indicate that a specific type annotation has not yet been added to a variable or function. For example:

```python
def ma_fonction(a: int, b: ...) -> ...:  # Les types pour 'b' et le type de retour ne sont pas encore spécifiés
    ...
```

In summary, although `pass` and `...` can be used interchangeably in some contexts, they have specific uses that make them unique. It is therefore important to understand these differences to use them appropriately.

The ellipsis serves as a placeholder for a function or class that is yet to be written:

```python
def ecrire_un_article():
    ...

class Auteur:
    ...
```

# 4. Strings

String literals in Python are sequences of Unicode characters. In Python 3, the default encoding is UTF-8, which is a representation of Unicode characters.

## 4.1 Encoding and Decoding

**Encoding**: The process of converting Unicode characters into a binary representation (bytes) is called encoding. In Python, we use the `encode()` method for this. For example, to encode a string using the 'ISO-8859-15' encoding, we do:

```python
chaine = "C'est la fête"
chaine_encodee = chaine.encode('ISO-8859-15')
```

**Decoding**: The process of converting a binary representation back into Unicode characters is called decoding. In Python, we use the `decode()` method for this. For example, to decode a string encoded in 'ISO-8859-15', we do:

```python
chaine_decodee = chaine_encodee.decode('ISO-8859-15')
```

## 4.2 String Types

Python provides several ways to delimit string literals:

**Quotes**: We can use quotes to delimit a string. If the string spans multiple lines, we can use triple quotes.

```python
chaine1 = "Bonjour le monde"
chaine2 = """Bonjour
le monde"""
```

**Apostrophes**: We can also use apostrophes to delimit a string.

```python
chaine1 = 'Bonjour le monde'
```

**Raw strings**: Raw strings are prefixed with `r` or `R` and are used to represent strings exactly as written, without processing escape sequences. They are often used for regular expressions, file paths, etc.

```python
chaine1 = r"C:\nouveau\chemin"
```

**Formatted strings**: Formatted strings (or f-strings) are a new feature in Python 3.6 that allows inserting expressions inside string literals using curly braces `{}`.

```python
nom = "Monde"
chaine1 = f"Bonjour {nom}"
```

In this example, `{nom}` is replaced by the value of the variable `nom` at runtime. F-strings make string formatting easier and more intuitive.

## 4.3 String Manipulation

In addition to creating strings, Python provides a set of methods for manipulating them:

**Concatenation**: We can concatenate two strings using the `+` operator.

```python
chaine1 = "Bonjour"
chaine2 = "le monde"
chaine3 = chaine1 + " " + chaine2  # Donne "Bonjour le monde"
```

**Repetition**: We can repeat a string a certain number of times using the `*` operator.

```python
chaine = "Bonjour " * 3  # Donne "Bonjour Bonjour Bonjour "
```

**Character access**: We can access a specific character in a string using its index in square brackets `[]`.

```python
chaine = "Bonjour"
premier_caractere = chaine[0]  # Donne "B"
```

**Length**: We can get the length of a string using the `len()` function.

```python
chaine = "Bonjour"
longueur = len(chaine)  # Donne 7
```

**String methods**: Python provides many methods for manipulating strings, such as `upper()`, `lower()`, `strip()`, `split()`, `replace()`, etc.

```python
chaine = "Bonjour le monde"
chaine_majuscules = chaine.upper()  # Donne "BONJOUR LE MONDE"
chaine_minuscules = chaine.lower()  # Donne "bonjour le monde"
```

## 4.4 Strings and Immutability

String literals in Python are immutable. This means we cannot change a character in a string once it has been created. If we try to do so, Python will raise an error. If we need to modify a string, we must create a new string with the changes.

```python
chaine = "Bonjour"
chaine[0] = "b"  # Donne une erreur
```

Instead, we can create a new string with the modification:

```python
chaine = "Bonjour"
nouvelle_chaine = "b" + chaine[1:]  # Donne "bonjour"
```

## 4.5 String Slicing

Slicing (or substring extraction) is a feature that allows extracting a portion of a sequence, such as a string, list, or tuple. For strings, slicing can be used to extract substrings.

The syntax for slicing is as follows:

```python
sous_chaine = chaine[debut:fin]
```

`debut` is the index where the slicing begins and `fin` is the index where it ends. The start index is inclusive and the end index is exclusive. This means that slicing starts at index `debut` and ends just before index `fin`.

Here is an example:

```python
chaine = "Bonjour le monde"
sous_chaine = chaine[0:7]
print(sous_chaine)  # Affiche "Bonjour"
```

In this example, the slicing starts at index 0 and ends at index 7, so it extracts characters from index 0 to 6.

If we omit the start index, the slicing starts from the beginning of the string. If we omit the end index, the slicing goes until the end of the string.

```python
chaine = "Bonjour le monde"
sous_chaine1 = chaine[:7]
sous_chaine2 = chaine[8:]
print(sous_chaine1)  # Affiche "Bonjour"
print(sous_chaine2)  # Affiche "le monde"
```

We can also use negative indices to start the slicing from the end of the string.

```python
chaine = "Bonjour le monde"
sous_chaine = chaine[-5:-1]
print(sous_chaine)  # Affiche "mond"
```

Finally, we can also specify a slicing step, which is the number of indices to skip after each character.

```python
chaine = "Bonjour le monde"
sous_chaine = chaine[::2]
print(sous_chaine)  # Affiche "Bnorl od"
```

In this example, the slicing step is 2, so the slicing extracts every second character from the string.

### 4.5.1 String Slicing Exercises

1. **String Reversal**: Write a Python program to reverse a string like "Python is a versatile language" using slicing.
2. **Substring Extraction**: Write a program to extract the characters between the 2nd and 5th character (inclusive) from a given string.

### 4.5.2 Tips

- Remember that Python indexing starts at 0.
- Slicing uses the format `[début:fin:pas]`, where `début` is inclusive and `fin` is exclusive.
- Experiment with different steps, for example `-1` to reverse.

## 4.6 Formatting with f-strings

The fstring formatting is an automatic call to format.
```python
>>> from datetime import datetime  
>>>   
>>> today = datetime.today()  
>>>   
>>> print(f"Today is {today}")  
Today is 2023-05-07 22:13:15.637951
>>>   
>>> print(f"Today is {today:%B %d, %Y}")  
Today is May 07, 2023
>>>   
>>> print(f"Today is {today:%m-%d-%Y}")  
Today is 05-07-2023
```

# 5. Numeric Types

Python provides several numeric types that we can use to represent numbers in our programs.

## 5.1 Integers

Integers in Python are of type `int`. In Python 3, there is no limit to the size of integers; they can be as large as the memory of our computer can hold.

```python
entier = 123
print(type(entier))  # Affiche "<class 'int'>"
```

For long integers in Python 2, we would suffix with an "L" or "l", but this type no longer exists in Python 3, where all integers are of type `int`, regardless of their size.

Integers can be represented in base 10, octal (base 8, prefixed with `0o` or `0O`), hexadecimal (base 16, prefixed with `0x` or `0X`), or binary (base 2, prefixed with `0b` or `0B`).
```python
octal = 0o123  # Entier en base 8
hexa = 0x123  # Entier en base 16
binaire = 0b1010  # Entier en base 2
```

We can handle very large numbers (exceeding computer precision):
```python
from decimal import Decimal, getcontext  
from fractions import Fraction  
getcontext().prec = 3000 # Pour afficher les 1000er triplets  
f = Fraction(1, 998001)  # contient tous les triplet sauf 998
d = Decimal(f.numerator) / Decimal(f.denominator)  
s=str(d)[2:] # Pour supprimer le "0." du début de la chaine  
print("\n".join([s[i:i+3] for i in range(0, len(s), 3)])) #Pour afficher les triplets
```

## 5.2 Booleans

The `bool` type is a subtype of integer that can only take two values: `True` (true) and `False` (false).
```python
vrai = True
faux = False
print(type(vrai))  # Affiche "<class 'bool'>"
```

## 5.3 Floating-Point Numbers

Floating-point numbers in Python are of type `float`. They can represent real numbers, positive or negative, with or without a fractional part.
```python
flottant = 0.123
grand_flottant = 1e100
print(type(flottant))  # Affiche "<class 'float'>"
```

## 5.4 Complex Numbers

Complex numbers are of type `complex`. They are represented by two floating-point numbers, the first representing the real part and the second representing the imaginary part.
```python
complexe = 1 + 3j
print(type(complexe))  # Affiche "<class 'complex'>"
```

# 6. Single-Value Types

In Python, there are two special types that have only one possible value: `None` and `NotImplemented`.

## 6.1 `None`

`None` is a special type in Python that represents the absence of a value or nullity. It is often used to indicate that a function returns nothing, or that a variable has not yet been assigned a value. In programming terms, `None` is a singleton, meaning there is only one instance of `None` in Python.

Here is an example of using `None`:

```python
def une_fonction():
    print("Je ne retourne rien.")

resultat = une_fonction()
print(resultat)  # Affiche "None"
```

In this example, `une_fonction()` returns nothing, so its result is `None`.

## 6.2 `NotImplemented`

`NotImplemented` is another unique value in Python. It is typically used to indicate that a method or special operation for a given type has not been implemented.

For example, if we create a custom class and want it to support the `+` operator, we can define a special method called `__add__`. If we don't want the `+` operator to be used for our class, we can make `__add__` return `NotImplemented`.

```python
class MaClasse:
    def __add__(self, autre):
        return NotImplemented

objet = MaClasse()
resultat = objet + 5  # Donne une erreur
```

In this example, trying to use the `+` operator with an instance of `MaClasse` results in an error, because `__add__` returns `NotImplemented`.

It is worth noting that `NotImplemented` is different from `NotImplementedError`. The former is a special value that can be returned by certain special methods, while the latter is an exception raised when a required abstract method is not implemented by a class.

# 7. Sequences, Dictionaries, and Sets

In Python, a sequence is an ordered collection of elements. The elements of a sequence are indexed by integers, starting with zero for the first element. Python provides several sequence types, including tuples, lists, and dictionaries.

## 7.1 Tuples

A tuple is an immutable sequence of elements. This means that we cannot modify a tuple once it has been created. Tuples are typically used to group logically related data.

```python
mon_tuple = (1, 2, 3)
print(type(mon_tuple))  # Affiche "<class 'tuple'>"
```

In this example, `mon_tuple` is a tuple of three elements. We can access an element of the tuple using its index, for example `mon_tuple[0]` returns `1`.

### 7.1.1 Tuple Slicing Exercises

1. **Extract a Subtuple**: Given a tuple `(1, 2, 3, 4, 5, 6)`, write a program to extract elements from the 2nd to the 4th (inclusive).
2. **Tuple Reversal**: Write a program to reverse a given tuple.

## 7.2 Lists

A list is a mutable sequence of elements. This means that we can add, modify, or delete elements from a list after its creation. Lists are very versatile and are often used to store collections of elements that need to be modified.

```python
ma_liste = [1, 2, 3]
print(type(ma_liste))  # Affiche "<class 'list'>"
```

In this example, `ma_liste` is a list of three elements. You can add an element to the list with `ma_liste.append(4)`, modify an element with `ma_liste[0] = 0`, or delete an element with `del ma_liste[2]`.

### 7.2.1 List Slicing Exercises

1. **Sublist Selection**: Given a list `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`, write a program to extract a sublist containing the 3rd, 4th, and 5th elements.
2. **Slicing with Step**: Write a program to extract all even elements from a given list using slicing with a step.

## 7.3 Dictionaries

A dictionary is an unordered collection of key-value pairs. It is mutable, meaning that we can add, modify, or delete key-value pairs after its creation. Dictionaries are often used to store data associated with unique keys.

```python
mon_dict = {'a': 1, 'b': 2, 'c': 3}
print(type(mon_dict))  # Affiche "<class 'dict'>"
```

In this example, `mon_dict` is a dictionary of three key-value pairs. We can access a value from the dictionary using its key, for example `mon_dict['a']` returns `1`. We can add a key-value pair with `mon_dict['d'] = 4`, modify a value with `mon_dict['a'] = 0`, or delete a key-value pair with `del mon_dict['b']`.

### 7.3.1 Main Dictionary Operators and Functions

#### 7.3.1.1 The `in` Operator

- **Usage**: Allows checking whether a specific key is present in the dictionary.
- **Example**: 
  ```python
  if 'chien' in dico_fr_en:
      print("Chien existe dans le dictionnaire.")
  ```

#### 7.3.1.2 The `keys()` Method

- **Usage**: Returns an object displaying all keys of the dictionary.
- **Example**: 
  ```python
  for cle in dico_fr_en.keys():
      print(cle)
  ```

#### 7.3.1.3 The `values()` Method

- **Usage**: Returns an object displaying all values of the dictionary.
- **Example**: 
  ```python
  for valeur in dico_fr_en.values():
      print(valeur)
  ```

#### 7.3.1.4 The `items()` Method

- **Usage**: Returns an object containing tuples of pairs, each tuple consisting of a key and its corresponding value.
- **Example**: 
  ```python
  for cle, valeur in dico_fr_en.items():
      print(f"{cle} -> {valeur}")
  ```

#### 7.3.1.5 Usage Examples

Imagine you have the following dictionary:

```python
dico_fr_en = {'chien': 'dog', 'chat': 'cat', 'oiseau': 'bird'}
```

- **With `in`**: Check if 'cat' is a key in the dictionary.
```python
print('chat' in dico_fr_en)  # Affiche True
```

- **With `keys()`**: Display all keys of the dictionary.
```python
print(dico_fr_en.keys())  # Affiche dict_keys(['chien', 'chat', 'oiseau'])
```

- **With `values()`**: Display all values of the dictionary.
```python
print(dico_fr_en.values())  # Affiche dict_values(['dog', 'cat', 'bird'])
```

- **With `items()`**: Display key-value pairs.
```python
for cle, valeur in dico_fr_en.items():
      print(f"{cle} se traduit par {valeur} en anglais.")
```

### 7.3.2 Merging dictionaries with `|` (Python 3.9)

The pipe operator allows merging dictionaries.
```python
>>> d1 = {1:"un",2:"deux",3:"trois"}
>>> d2 = {4:"quatre", 5:"cinq"}
>>> d1|d2
{1: 'un', 2: 'deux', 3: 'trois', 4: 'quatre', 5: 'cinq'}
>>> d3 = {5:"five", 6:"six"}
>>> d1|d2|d3
{1: 'un', 2: 'deux', 3: 'trois', 4: 'quatre', 5: 'five', 6: 'six'}
```

### 7.3.3 Exercise: Creating and using a French-English dictionary

#### 7.3.3.1 Objective

This exercise aims to reinforce your understanding of Python dictionaries. You will create a bilingual dictionary (French-English) that allows users to request the translation of a word. If the word is not present in the dictionary, you will allow the user to add this new entry.

#### 7.3.3.2 Instructions

1. **Dictionary Initialization**:
    
    - Start by creating a dictionary named `dico_fr_en` containing a few French words and their English translations. For example, `{'chien': 'dog', 'chat': 'cat'}`.
2. **Translation Request**:
    
    - Write a program that asks the user to enter a French word.
    - Check if this word is present in `dico_fr_en`. If so, display its English translation.
3. **Handling Missing Words**:
    
    - If the requested word is not in the dictionary, inform the user that the word is missing.
    - Then, ask the user to enter the English translation of this word.
    - Add this new key-value pair to the dictionary.
4. **Testing and Validation**:
    
    - After adding, ask the user for another word (they can choose the same or a new one) and repeat the process.
    - Ensure that if a previously added word is requested again, its translation is displayed correctly.

## 7.4 Sets

Like dictionaries, sets are unordered collections, but they have distinctive features that make them unique. Unlike dictionaries, which store key-value pairs, sets store only unique values. Additionally, they are mutable, meaning we can add, modify, or remove values after their creation.

Let's create an example to illustrate how this works:

```python
mon_ensemble = {1, 2, 3}
print(type(mon_ensemble))  # Affiche "<class 'set'>"
```

Here, `mon_ensemble` is a set containing three unique values: 1, 2, and 3. We used curly braces `{}`, just like for dictionaries, but without associating keys with our values.

As with dictionaries, we have several operations available. We can add a value to the set using the `.add()` method, as follows:

```python
mon_ensemble.add(4)
```

Now, `mon_ensemble` contains `{1, 2, 3, 4}`. Note that if we try to add a value already present in the set, nothing happens. This is because sets, by definition, contain only unique values.

To remove a value, we can use the `.remove()` method. For example, `mon_ensemble.remove(2)` removes the value `2` from our set.

But be careful! If the value we try to remove is not present in the set, Python raises an error. To avoid this, we can use the `.discard()` method, which does not raise an error if the value is not found.

```python
mon_ensemble.discard(2)
```

### 7.4.1 Documentation

https://docs.python.org/fr/3/library/stdtypes.html

# 8. List Comprehensions

List comprehensions (or list comprehension in English) allow creating new lists in a very concise way. They follow a syntax that can be understood as an expression of the form "create a list of this element for this element in this collection if this condition is true."

The basic syntax is as follows:

```python
nouvelle_liste = [expression for élément in iterable]
```

For example, if we want to create a list of squares of numbers from 0 to 9, we could do it with a traditional `for` loop:

```python
carrés = []
for x in range(10):
    carrés.append(x**2)
```

Or, we can use a list comprehension to do it in a single line:

```python
carrés = [x**2 for x in range(10)]
```

Comprehension lists can also include an `if` condition to filter elements from the iterable. For example, if we want a list of the squares of even numbers from 0 to 9, we can do it as follows:

```python
carrés_pairs = [x**2 for x in range(10) if x % 2 == 0]
```

In this example, `x % 2 == 0` is a condition that is true only for even numbers, so only the squares of even numbers are included in the list.

## 8.1 Nested Comprehension Lists

Nested comprehension lists (or nested list comprehension in English) means that a comprehension list is used inside another comprehension list. This is a powerful and concise way to create lists.

For example, suppose we have a list of lists, and we want to flatten this structure into a single list. Here's how we could do it with a nested comprehension list:

```python
listes = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
aplati = [x for sous_liste in listes for x in sous_liste]
print(aplati)  # Affiche
```

Note the order of the `for` loops in the comprehension list: they are in the same order as if we had written traditional `for` loops:

```python
aplati = []
for sous_liste in listes:
    for x in sous_liste:
        aplati.append(x)
```

We can also use nested comprehension lists to create lists of lists. For example, here's how we could create a 3x3 matrix using nested comprehension lists:

```python
matrice = [[i * j for j in range(3)] for i in range(3)]
print(matrice)  # Affiche [[0, 0, 0], [0, 1, 2], [0, 2, 4]]
```

In this example, the outer comprehension list creates the rows of the matrix, and the inner comprehension list creates the elements of each row.

### 8.1.1 Exercises on Comprehension Lists

1. **Even Numbers**: Create a list of all even numbers from 1 to 20 inclusive.

2. **Squares of Numbers**: Generate a list containing the squares of all numbers from 1 to 10.

3. **Character List**: From a given string, for example "computer science", create a list of individual characters from that string.

4. **Filter Odd Numbers**: From a given list, for example `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`, create a new list containing only the odd numbers.

5. **Word Lengths**: Given a list of words, for example `["Python", "is", "fun"]`, create a list containing the length of each word.

6. **Temperature Conversion**: Convert a list of temperatures from Celsius to Fahrenheit. You can use the formula `F = C * 9/5 + 32`.

7. **Numbers Divisible by Another Number**: Create a list of numbers from 1 to 100 that are divisible by 7.

8. **Flattened List of Lists**: Given a list of lists, for example `[[1,2], [3,4], [5,6]]`, create a single list containing all elements from the sublists.

9. **Words with Specific Letter**: From a list of words, create a list of words that contain the letter 'a'.

10. **Combine Two Lists into Pairs**: Given two lists, for example `[1, 2, 3]` and `['a', 'b', 'c']`, create a list of pairs combining elements from both lists (for example, `[(1, 'a'), (2, 'b'), (3, 'c')]`).

# 9. Iterators and Generators

## 9.1 Iterators

An iterator in Python is an object that can be iterated over, meaning it allows traversing all elements of a collection (such as a list, tuple, dictionary, set, etc.), one at a time. This feature is particularly useful in `for` and `while` loops, where we want to perform an operation on each element of a collection.

In Python, an object is considered an iterator if it implements two special methods, `__iter__()` and `__next__()`. The `__iter__()` method returns the iterator itself, and the `__next__()` method returns the next element of the collection. When all elements have been traversed, `__next__()` must raise the `StopIteration` exception to signal the end of iteration.

Here is a simple example of an iterator that traverses the elements of a list:

```python
class MonIterateur:
    def __init__(self, données):
        self.données = données
        self.index = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.index >= len(self.données):
            raise StopIteration
        résultat = self.données[self.index]
        self.index += 1
        return résultat

itérateur = MonIterateur(['pomme', 'banane', 'cerise'])
for fruit in itérateur:
    print(fruit)  # Affiche "pomme", "banane", "cerise"
```

In this example, the `for` loop automatically calls the `__iter__()` method to obtain the iterator, then calls `__next__()` at each iteration to get the next fruit. When `__next__()` raises `StopIteration`, the `for` loop terminates.

Most built-in collection types in Python, such as lists, tuples, dictionaries, and sets, are iterable by default, meaning they return an iterator when passed to the `iter()` function. For example, if we have a list of fruits, we can obtain an iterator for this list as follows:

```python
fruits = ['pomme', 'banane', 'cerise']
itérateur = iter(fruits)
```

We can then use the iterator to traverse the fruits one by one by calling the `next()` function:

```python
print(next(itérateur))  # Affiche "pomme"
print(next(itérateur))  # Affiche "banane"
print(next(itérateur))  # Affiche "cerise"
print(next(itérateur))  # Lève StopIteration
```

As we can see, once we have reached the end of the iterator, calling `next()` again raises the `StopIteration` exception.

### 9.1.1 Iterators in Practice

In practice, we rarely need to create our own iterators, because Python provides iterators for most of its built-in collection types. Moreover, Python's `for` loops automatically use iterators "under the hood," so we benefit from the power of iterators every time we use a `for` loop.

However, there are times when creating our own iterators can be useful. For example, if we create a new collection type, we might want to provide an iterator so that users of our collection can easily traverse it. Or, if we have a very large or potentially infinite collection (such as a series of numbers generated on the fly), an iterator can be an efficient way to traverse the collection without having to store it entirely in memory.

### 9.1.2 Generators Are Iterators

A particular type of iterator in Python is the generator. A generator is a special function that produces a sequence of results instead of returning a single value. When a generator is called, it returns an iterator that we can traverse to obtain a series of results.

We will detail them in the next chapter.

## 9.2 Generators

Generators are a type of iterator, meaning an object that produces a sequence of results instead of computing a series of values and storing them all at once. The main characteristic of generators is that they are lazy: they compute the next value in the sequence only when it is requested.

In Python, we can create generators in two ways: by using functions and the `yield` keyword, or by using generator expressions.

### 9.2.1 Generator Functions

A generator function looks like a regular function, but instead of using `return` to return a value, it uses `yield`. When a generator is called, it returns an iterator object, but does not start executing the function body. When we call the `next()` method (or the `next()` function) on the iterator object, the function is executed until it encounters `yield`, which returns the current value.

Here is an example of a generator function that produces a sequence of numbers:

```python
def generateur_de_nombres(n):
    i = 0
    while i < n:
        yield i
        i += 1

g = generateur_de_nombres(5)
for num in g:
    print(num)  # Affiche les nombres de 0 à 4
```

### 9.2.2 Generator Expressions

Generator expressions are similar to list comprehensions, but instead of producing a list, they produce a generator. Generator expressions are written in parentheses (`()`) instead of brackets (`[]`).

Here is an example of a generator expression that produces a sequence of squares:

```python
g = (x**2 for x in range(5))
for num in g:
    print(num)  # Affiche les carrés de 0 à 4
```

In conclusion, generators are a powerful tool in Python that allows us to create lazy iterators. They are particularly useful when working with large sequences of data that cannot all fit into memory at once, or when the computational cost of each value in the sequence is high and we want to defer it until it is needed.

### 9.2.3 Reusing Generators

A characteristic of generators is that once they are consumed, they cannot be reset or reused. For example, if we try to run the `for` loop again in one of the previous examples, nothing will happen because the generator has already been exhausted. To reuse the generator, we will need to reset it by reassigning it.

```python
g = generateur_de_nombres(5)
for num in g:
    print(num)  # Affiche les nombres de 0 à 4

for num in g:
    print(num)  # Ne fait rien, le générateur est déjà épuisé

g = generateur_de_nombres(5)  # Réinitialise le générateur
for num in g:
    print(num)  # Affiche les nombres de 0 à 4
```

### 9.2.4 Sending Values and Exceptions to Generators

Generators are not only capable of producing values but can also receive values and exceptions, enabling bidirectional communication between the generator and the calling code. For this, generators provide the `send()` and `throw()` methods.

The `send()` method resumes the execution of the generator and "sends" a value that becomes the result of the current `yield` expression. The `throw()` method is used to raise an exception within the generator at the point where the `yield` was last interrupted.

```python
def generateur_bidirectionnel():
    while True:
        received = yield
        print('Reçu :', received)

g = generateur_bidirectionnel()
next(g)  # Avance jusqu'au premier yield
g.send('Bonjour')  # Affiche "Reçu : Bonjour"
g.throw(RuntimeError, 'Quelque chose ne va pas')  # Lève une RuntimeError dans le générateur
```

## 9.3 The `slice` Objects

The `slice` class in Python is used to create objects that represent slices (or "slices") of a sequence, such as lists, tuples, or strings. These objects can then be used to extract sub-sequences or to index more complex data structures, such as NumPy arrays.

### 9.3.1 What is the `slice` Class Used For?

- **Explicit representation of a slice**: Instead of using the standard slice notation (`[start:stop:step]`), you can create a `slice` object to represent the slice explicitly.
- **Passing as an argument**: `slice` objects can be passed as arguments to functions or methods, which is useful when you need to dynamically define slices.
- **Advanced indexing**: In some libraries like NumPy, `slice` objects are used for multidimensional indexing.

### 9.3.2 How to Use It?

The syntax of the `slice` class is as follows:

```python
slice(start, stop, step)
```

- **start** *(optional)*: The starting index of the slice. By default, it is `None`, which corresponds to the beginning of the sequence.
- **stop** *(required)*: The ending index of the slice (exclusive).
- **step** *(optional)*: The step between indices. By default, it is `None`, which corresponds to a step of 1.

### 9.3.3 Usage Examples

#### 9.3.3.1 Basic Usage with a List

```python
# Tranche standard
liste = [0, 1, 2, 3, 4, 5]
sous_liste = liste[1:5:2]
print(sous_liste)  # Sortie : [1, 3]

# Utilisation de slice
tranche = slice(1, 5, 2)
sous_liste = liste[tranche]
print(sous_liste)  # Sortie : [1, 3]
```

#### 9.3.3.2 Passing a Slice as a Function Argument

```python
def extraire_elements(sequence, tranche):
    return sequence[tranche]

liste = ['a', 'b', 'c', 'd', 'e']
tranche = slice(0, 5, 2)
resultat = extraire_elements(liste, tranche)
print(resultat)  # Sortie : ['a', 'c', 'e']
```

#### 9.3.3.3 Using with NumPy for Multidimensional Indexing

```python
import numpy as np

array = np.arange(16).reshape(4, 4)
print("Array original:\n", array)

# Création de slices pour les lignes et les colonnes
ligne = slice(1, 3)
colonne = slice(0, 4, 2)

# Application des slices
sous_array = array[ligne, colonne]
print("Sous-array:\n", sous_array)
```

**Output:**

```
Array original:
 [[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]
 [12 13 14 15]]
Sous-array:
 [[ 4  6]
 [ 8 10]]
```

#### 9.3.3.4 Accessing Attributes of a `slice` Object

`slice` objects have the `start`, `stop`, and `step` attributes that you can inspect:

```python
tranche = slice(2, 10, 2)
print(tranche.start)  # Sortie : 2
print(tranche.stop)   # Sortie : 10
print(tranche.step)   # Sortie : 2
```

### 9.3.4 Why Use the `slice` Class?

- **Dynamism**: When the start, stop, and step indices are determined at runtime, it is more convenient to create a `slice` object than to manipulate strings for slice notation.
- **Readability**: In some complex cases, using `slice` objects can make the code more readable.
- **Advanced Features**: Some libraries or custom classes may accept `slice` objects to provide additional functionality during indexing.

### 9.3.5 Notes to Keep in Mind

- The `slice` class itself does not perform the slicing; it simply creates an object that describes how the slicing should be performed.
- It is the sequence object (for example, a list or a NumPy array) that interprets the `slice` object during indexing operations.

## 9.4 Iteration Tools

Several libraries provide useful tools for working with iterators. Here are some of the most commonly used:

1. **itertools**: This module of the Python standard library provides a collection of tools for manipulating iterators. For example, `itertools.count` creates an iterator that produces an infinite sequence of integers, `itertools.cycle` creates an iterator that indefinitely repeats a sequence, and `itertools.chain` combines multiple iterators into one. The `itertools` module also offers several other useful functions, such as `itertools.permutations`, `itertools.combinations`, and `itertools.product`, which generate all permutations, combinations, and the Cartesian product of a collection of elements, respectively.

2. **functools**: This module of the Python standard library provides high-level tools for working with functions and iterables. For example, `functools.reduce` applies a binary function (that is, a function with two arguments) repeatedly to all elements of an iterable to produce a single value.

3. **numpy**: Although not strictly an iterator library, numpy is an essential library for scientific computing in Python, and it provides several tools for working with multidimensional arrays (which are a type of iterator). For example, we can use `numpy.nditer` to iterate over all elements of a numpy array in a specific order.

4. **pandas**: This library, widely used for data analysis in Python, provides data structures such as DataFrames and Series that are essentially iterators over tabular data. We can iterate over the rows of a DataFrame or the elements of a Series just as we would with an iterator, and pandas also provides several methods for efficiently applying functions to these data structures.

Each of these libraries provides comprehensive documentation with code examples, so if we want to learn more about any of them, we can consult the official documentation for each.

### 9.4.1 The `itertools` Module

The `itertools` module is a standard library module in Python that provides several fast and efficient iterators for looping over data in different ways. Below is an overview of the most common and useful functions in this module, accompanied by examples for each.

#### 9.4.1.1 `itertools.count(start=0, step=1)`

Generates an infinite sequence of numbers starting from `start`, incremented by `step`.

```python
import itertools

counter = itertools.count(start=10, step=2)
for _ in range(5):
    print(next(counter))
```

Output:
```
10
12
14
16
18
```

#### 9.4.1.2 `itertools.cycle(iterable)`

Indefinitely repeats the elements of the given iterable.

```python
import itertools

cycler = itertools.cycle(['A', 'B', 'C'])
for _ in range(6):
    print(next(cycler))
```

Output:
```
A
B
C
A
B
C
```

#### 9.4.1.3 `itertools.repeat(object, times=None)`

Repeats the given object a specified number of times. If `times` is not provided, it repeats indefinitely.

```python
import itertools

repeater = itertools.repeat('Hello', 3)
for item in repeater:
    print(item)
```

Output:
```
Hello
Hello
Hello
```

#### 9.4.1.4 `itertools.permutations(iterable, r=None)`

Returns all possible permutations of length `r` (defaulting to the length of the iterable).

```python
import itertools

perms = itertools.permutations('ABC', 2)
for perm in perms:
    print(perm)
```

Output:
```
('A', 'B')
('A', 'C')
('B', 'A')
('B', 'C')
('C', 'A')
('C', 'B')
```

#### 9.4.1.5 `itertools.combinations(iterable, r)`

Returns all possible combinations of length `r`.

```python
import itertools

combs = itertools.combinations('ABC', 2)
for comb in combs:
    print(comb)
```

Output:
```
('A', 'B')
('A', 'C')
('B', 'C')
```

#### 9.4.1.6 `itertools.product(*iterables, repeat=1)`

Returns the Cartesian product of the given iterables.

```python
import itertools

prod = itertools.product('AB', '12')
for p in prod:
    print(p)
```

Output:
```
('A', '1')
('A', '2')
('B', '1')
('B', '2')
```

#### 9.4.1.7 `itertools.chain(*iterables)`

Combines multiple iterables into a single one.

```python
import itertools

chained = itertools.chain('ABC', 'DEF')
for item in chained:
    print(item)
```

Output:
```
A
B
C
D
E
F
```

#### 9.4.1.8 `itertools.groupby(iterable, key=None)`

Groups consecutive elements of the iterable by a given key.

```python
import itertools

data = sorted([('A', 1), ('A', 2), ('B', 3), ('B', 4), ('C', 5)], key=lambda x: x)
grouped = itertools.groupby(data, key=lambda x: x)
for key, group in grouped:
    print(key, list(group))
```

Output:
```
A [('A', 1), ('A', 2)]
B [('B', 3), ('B', 4)]
C [('C', 5)]
```

### 9.4.2 The `functools` module

The `functools` module of the Python standard library provides various useful tools for working with functions and function calls. It is particularly helpful for advanced functional programming tasks. Below is an overview of some of the key features of this module, with practical examples.

#### 9.4.2.1 `functools.reduce`

The `reduce` function applies a binary function (a function with two arguments) repeatedly to all elements of an iterable, cumulatively producing a single final value.

Example:

Suppose we want to calculate the product of all elements in a list.

```python
import functools

def multiply(x, y):
    return x * y

numbers = [1, 2, 3, 4, 5]
product = functools.reduce(multiply, numbers)
print(product)  # Output: 120
```

#### 9.4.2.2 `functools.partial`

The `partial` function allows partially fixing some arguments of a function, returning a new function with fewer required arguments.

Example:

We have a function that takes three arguments, and we want to create a new function with one argument pre-set.

```python
import functools

def power(base, exponent):
    return base ** exponent

square = functools.partial(power, exponent=2)
print(square(3))  # Output: 9
```

#### 9.4.2.3 `functools.lru_cache`

The `lru_cache` decorator (Least Recently Used Cache) caches the results of function calls to speed up subsequent calls with the same arguments.

Example:

We have a costly computation function that we want to optimize using caching.

```python
import functools

@functools.lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(10))  # Output: 55
```
Caching can also help overcome recursion limits:
```python
>>> print(fibonacci(1000)) 
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 5, in fibonacci
  File "<stdin>", line 5, in fibonacci
  File "<stdin>", line 5, in fibonacci
  [Previous line repeated 496 more times]
RecursionError: maximum recursion depth exceeded
>>> print(fibonacci(500)) 
139423224561697880139724382870407283950070256587697307264108962948325571622863290691557658876222521294125
>>> print(fibonacci(750)) 
2461757021582324272166248155313036893697139996697461509576233211000055607912198979704988704446425834042795269603588522245550271050495783935904220352228801000
>>> print(fibonacci(1000)) 
43466557686937456435688527675040625802564660517371780402481729089536555417949051890403879840079255169295922593080322634775209689623239873322471161642996440906533187938298969649928516003704476137795166849228875
>>> fibonacci.cache_info()
CacheInfo(hits=1001, misses=1501, maxsize=128, currsize=128)
```

# 10. Operators

We have a wide range of operators available in Python that allow us to perform various calculations and operations on our data.

- **Assignment `=`**: We use the `=` operator to assign a value to a variable. For example, `x = 5` assigns the value `5` to the variable `x`.

- **Division `/`**: This is the standard division operator. For example, `5.0/6` results in `0.83333...`.

- **Integer division `//`**: This is a division that rounds the result down to the nearest integer. For example, `7 // 2` results in `3`.

- **Modulo `%`**: We use the `%` operator to obtain the remainder of a division. For example, `5 % 3` results in `2`. We can also use the `divmod(a, b)` function, which returns a tuple containing the quotient and remainder. For example, `divmod(5, 3)` results in `(1, 2)`.

- **Negation `-`**: We use the `-` operator to invert the sign of a value. For example, `-3` is the inverse of `3`.

- **Bitwise NOT `~`**: This is the one's complement operator. It inverts all the bits of a number. For example, `~3` results in `-4` because `3` is `11` in binary and its inversion gives `100`, which is `-4` in two's complement notation.

- **Exponentiation `**`**: We use the `**` operator to raise a number to the power of another. For example, `2 ** 3` results in `8`.

- **Membership `in`**: We use the `in` operator to check if an element is in a collection. For example, `3 in [1, 2, 3]` results in `True`.

- **Type membership `isinstance()`**: We use the `isinstance()` function to check if a value is of a certain type. For example, `isinstance(3, int)` results in `True` because `3` is an integer.

## 10.1 Binary operators

When working with Python, we often encounter binary data. Python provides a set of operators that allow us to directly manipulate this data.

- **The and `&`** : The binary "and" operator returns a number where each bit is the result of the "and" operation on the corresponding bits of the operands. For example, if we have `a = 60` (which is `00111100` in binary) and `b = 13` (which is `00001101` in binary), then `a & b` gives `12` (which is `00001100` in binary), because the third and fourth bits are the only bits that are `1` in both numbers.

- **The or `|`** : The binary "or" operator works similarly, but returns a `1` for each position where at least one of the operand bits is `1`. Using the same values `a` and `b` as above, `a | b` gives `61` (which is `00111101` in binary), because all bits that are `1` in `a` or `b` are `1` in the result.

- **The exclusive or `^`** : The "exclusive or" operator returns a `1` for each position where exactly one of the operand bits is `1`. Using the same values `a` and `b` again, `a ^ b` gives `49` (which is `00110001` in binary), because the second, fifth, sixth, and seventh bits have different values in `a` and `b`.

- **The negation `~`** : The binary negation operator, also known as one's complement, returns a number where each bit is inverted relative to the original operand. In other words, for each bit in the operand, if the bit is `1`, it becomes `0`, and if the bit is `0`, it becomes `1`. For example, if `a = 60` (which is `00111100` in binary), then `~a` gives `-61` (which is `11000011` in two's complement, the standard representation for negative integers in binary).

- **Left shift `<<`** : This operator shifts the bits of a number to the left. For example, if `a = 5` (which is `101` in binary), then `a << 1` shifts all bits of `a` one position to the left to give `10` (which is `1010` in binary). In general, shifting a number to the left is equivalent to multiplying that number by `2` raised to the power of the number of shifts.

- **Right shift `>>`** : This operator shifts the bits of a number to the right. For example, if `a = 5` (which is `101` in binary), then `a >> 1` shifts all bits of `a` one position to the right to give `2` (which is `10` in binary). In general, shifting a number to the right is equivalent to dividing that number by `2` raised to the power of the number of shifts, rounding down.

These operators can be very useful for manipulating data at a low level, such as when interacting with hardware, working with network protocols, or implementing certain encryption and compression algorithms.

## 10.2 Comparison operators

Comparison operators in Python are used to compare two values or objects. Let's see how we use them:

- **Less than `<`** : This operator returns `True` if the value to the left of the operator is less than the value to the right, otherwise `False`. For example, in `2 < 3`, the output will be `True`.

- **Greater than `>`** : This operator returns `True` if the value to the left of the operator is greater than the value to the right, otherwise `False`. For example, in `3 > 2`, the output will be `True`.

- **Less than or equal to `<=`** : This operator returns `True` if the value to the left of the operator is less than or equal to the value to the right, otherwise `False`. For example, in `3 <= 3`, the output will be `True`.

- **Greater than or equal to `>=`** : This operator returns `True` if the value to the left of the operator is greater than or equal to the value to the right, otherwise `False`. For example, in `3 >= 3`, the output will be `True`.

- **Equality `==`** : This operator compares whether the values to the left and right of the operator are equal. If so, it returns `True`, otherwise `False`. For example, in `3 == 3`, the output will be `True`.

- **Difference `!=` or `<>`**: These operators check whether the values to the left and right of the operator are different. If so, they return `True`; otherwise, `False`. For example, in `3 != 2`, the output will be `True`. Note that `<>` is less commonly used in modern Python.

- **Is `is`**: This operator checks whether two variables point to the same object, not whether the objects have the same value. For example, in `a is b`, it checks if `a` and `b` are the same object.

- **Is not `is not`**: This operator checks whether two variables do not point to the same object. For example, in `a is not b`, it checks if `a` and `b` are different objects.

It is important to note that comparison operators can be chained to check multiple conditions at once, for example: `1 < a < 5`.

## 10.3 Order of operations

In programming, as in mathematics, operations are processed according to a certain priority order, often referred to by the English acronym PEMDAS:

- Parentheses (P)
- Exponents (E)
- Multiplication and Division (MD) - Left to right
- Addition and Subtraction (AS) - Left to right

This means that in an expression, operations within parentheses are performed first, followed by exponents (such as squares and square roots), then multiplication and division, and finally addition and subtraction.

For example, for the expression `3 + 2 * (5 - 1)`, the calculation proceeds as follows: `3 + 2 * 4` (parentheses first), then `3 + 8` (multiplication next), and finally `11` (addition last).

## 10.4 The expression assignment operator `:=`

Introduced by [PEP 572](https://peps.python.org/pep-0572/) in Python 3.8, the `:=` operator—nicknamed "morse" due to its resemblance to the eyes and tusks of the animal—allows assigning a variable **inside** an expression.

Without it, we are often forced to write the same call twice, or duplicate a line before the loop:

```python
ligne = fichier.readline()
while ligne:
    traiter(ligne)
    ligne = fichier.readline()
```

With it, assignment and testing fit into a single expression:

```python
while ligne := fichier.readline():
    traiter(ligne)
```

It is particularly useful when an expensive calculation serves both as a condition and a value:

```python
if (resultat := calcul_long(donnees)) is not None:
    print(f"Trouvé : {resultat}")
```

and in list comprehensions, to avoid calling the same function twice:

```python
# sans l'opérateur : coûteux(x) est évalué deux fois par élément retenu
[couteux(x) for x in valeurs if couteux(x) > 0]

# avec : une seule évaluation
[y for x in valeurs if (y := couteux(x)) > 0]
```

However, be cautious: the operator creates a variable in the enclosing scope. Used indiscriminately, it makes the code denser but less readable. The reasonable rule is to use it only when it **eliminates a repetition**, never to save a line.

# 11. Control structures

## 11.1 The `if` statement (`else` and `elif`)

In Python, the `if` statement is used to evaluate a condition. If the condition is true, the block of code under the `if` statement is executed.

```python
if condition:
    # Bloc de code exécuté si la condition est vraie
```

The `else` clause can be added after an `if` to specify a block of code to execute if the `if` condition is false.

```python
if condition:
    # Bloc de code exécuté si la condition est vraie
else:
    # Bloc de code exécuté si la condition est fausse
```

`elif` (short for "else if") can be used to check multiple conditions. If the condition of the `if` statement is false, the condition of the `elif` statement is then evaluated. If this condition is true, the block of code under the `elif` statement is executed.

```python
if condition1:
    # Bloc de code exécuté si condition1 est vraie
elif condition2:
    # Bloc de code exécuté si condition1 est fausse et condition2 est vraie
else:
    # Bloc de code exécuté si condition1 et condition2 sont fausses
```

## 11.2 Ternary operators

In Python, the ternary operator is a concise way to write an `if`-`else` statement. It allows testing a condition and returning one value if the condition is true and another value if it is false. The syntax is as follows:

```python
valeur_si_vrai if condition else valeur_si_faux
```

For example:

```python
x = 10
message = "x est supérieur à 5" if x > 5 else "x est inférieur ou égal à 5"
print(message)  # Affiche "x est supérieur à 5"
```

## 11.3 Logical operators: `and`, `or`, and `not`

Python uses the `and`, `or`, and `not` operators to combine or invert logical conditions.

- `and`: This operator returns `True` if both conditions it combines are true. For example, `x > 0 and x < 10` is true only if `x` is both greater than 0 and less than 10.

- `or`: This operator returns `True` if at least one of the conditions it combines is true. For example, `x < 0 or x > 10` is true if `x` is less than 0 or greater than 10.

- `not`: This operator inverts the truth value of a condition. For example, `not x > 0` is true only if `x` is not greater than 0.

It is worth noting that Python does not have a ternary operator `? :` as found in other programming languages like Java or C++. In Python, the syntax `valeur_si_vrai if condition else valeur_si_faux` is used for ternary operations.

Here is a simple example of using the ternary operator `if` in Python:

```python
age = 20
categorie = "Adulte" if age >= 18 else "Enfant"
print(categorie)  # Affiche "Adulte"
```

In this example, the variable `age` is set to 20. The ternary operator is used to determine the value of the variable `categorie`. If `age` is greater than or equal to 18 (which is the case here), `categorie` is set to "Adult". Otherwise (if `age` is less than 18), `categorie` would be set to "Child".

This is a very concise way to write an `if`-`else` condition, and it is particularly useful when we want to assign a value to a variable based on a condition.

## 11.4 The `for in` Statement

The `for` statement in Python is used to iterate over a sequence (such as a list, tuple, dictionary, set, or string) or other iterable objects. The `for` statement is often used when we have a block of code that we want to repeat a fixed number of times.

```python
for variable in sequence:
    # Bloc de code exécuté pour chaque élément dans la séquence
```

## 11.5 The `while` Statement

The `while` statement in Python is used for control loops. The block of code under the `while` statement is executed as long as the condition is true.

```python
while condition:
    # Bloc de code exécuté tant que la condition est vraie
```

Be careful not to create an infinite loop with the `while` statement! Ensure that the condition will eventually become false. Otherwise, the program will continue executing the block of code forever.

## 11.6 Using `else` with a `for` or `while`

The `else` blocks can also be used with `for` and `while` loops in Python. This is a somewhat unique feature of Python and is not present in many other programming languages.

The code block in an `else` clause after a `for` or `while` loop is executed when the loop has finished iterating through the list (in the case of `for`) or when the condition becomes false (in the case of `while`), but only if the loop was not interrupted by a `break` statement.

Here is an example with a `for` loop:

```python
for i in range(5):
    print(i)
else:
    print("La boucle est terminée.")
```

In this example, the message "The loop is finished." will be printed after all numbers from 0 to 4 have been printed.

And an example with a `while` loop:

```python
i = 0
while i < 5:
    print(i)
    i += 1
else:
    print("La boucle est terminée.")
```

Again, the message "The loop is finished." will be printed after all numbers from 0 to 4 have been printed.

## 11.7 The `match` Statement

The `match` statement is a feature introduced in Python 3.10. It is used for pattern matching on data. It can make our code more readable and safer, especially when dealing with complex data structures.

The basic syntax of `match` is similar to `switch` in other programming languages, but it is much more powerful because it allows matching complex patterns, not just scalar values.

Let's start with a simple example:

```python
x = 1
match x:
    case 1:
        print("Un")
    case 2:
        print("Deux")
    case _:
        print("Autre")
```

Here, `x` is compared to different cases. If `x` is `1`, the program prints "One". If `x` is `2`, it prints "Two". The `_` case is a wildcard that matches any other value. It is generally used as the last case to capture all values not handled by previous cases.

But where the `match` statement really shines is in its ability to match complex data structures and extract interesting patterns. For example:

```python
point = (2, 3)
match point:
    case (0, 0):
        print("Origine")
    case (x, 0):
        print(f"Point sur l'axe des X à {x}")
    case (0, y):
        print(f"Point sur l'axe des Y à {y}")
    case (x, y):
        print(f"Point à {x}, {y}")
    case _:
        raise ValueError("Impossible à traiter")
```

In this example, `point` is a pair of coordinates. The `match` statement is used to check whether the point is at the origin, on one of the axes, or at an arbitrary position. The variables `x` and `y` are used to extract the values from the pair, which we can then use in the body of each case.

The `match` statement can also test the **type** of a variable using class patterns. Consider an example with two classes `Cercle` and `Rectangle`:

```python
class Cercle:
    def __init__(self, rayon):
        self.rayon = rayon

class Rectangle:
    def __init__(self, largeur, hauteur):
        self.largeur = largeur
        self.hauteur = hauteur

forme = Cercle(5)
match forme:
    case Cercle():
        print("C'est un cercle")
    case Rectangle():
        print("C'est un rectangle")
    case _:
        print("Forme inconnue")
```

The syntax `Cercle()` may seem surprising; we might think it creates a new instance. In reality, in the context of a `match`, it is used solely to verify that `forme` is an instance of `Cercle`, equivalent to `isinstance(forme, Cercle)`. No instantiation occurs.

It is important to note that `Cercle` without parentheses would not work as expected: Python would interpret it as a capture variable matching any value, rather than a type test.

This syntax becomes particularly expressive when we combine type testing with attribute extraction:

```python
match forme:
    case Cercle(rayon=r):
        print(f"Cercle de rayon {r}")
    case Rectangle(largeur=l, hauteur=h):
        print(f"Rectangle de {l}x{h}")
    case _:
        print("Forme inconnue")
```

In a single `case`, we check the type of `forme` **and** extract its attributes into local variables, avoiding the need to retrieve them manually in the case body.

To conclude, the `match` statement is useful for structuring our code to handle different cases clearly and explicitly. It represents a major advancement in the Python language that facilitates writing more robust and readable code.

# 12. Functions

In Python, we use the `def` keyword to define a function. Once defined, a function is a full-fledged object with its own namespace.

The body of the function must be properly indented after the `:` that follows the function name and its parameter list.

Parameters are not typed, meaning no specific data type is required for each parameter. This makes Python very flexible, but we must be cautious to avoid type errors.

We can assign default values to our parameters. For example, in the declaration `def ma_fonction(p1=0):`, `p1` has a default value of `0`. If no value is provided for `p1` when calling `ma_fonction`, then `p1` will have the value `0` inside the function.

Python also allows us to define arbitrary positional and keyword parameters. If we define a function with `def ma_fonction(**kwargs):`, all additional keyword arguments passed when calling `ma_fonction` will be packed into a dictionary `kwargs`.
Similarly, a function declaration like `def ma_fonction(*args):` will group all additional positional arguments into a tuple `args`.
We can also combine these two types of parameters in a single function declaration, such as `def ma_fonction(*args, **kwargs):`.

When defining functions, it is possible to control how arguments are passed to the function using specific separators in the function signature. These separators are **`,`**, **`*`**, and **`/`**.

- **`,`**: The most common separator is the comma `,`, used to separate parameters in a function's argument list. Parameters defined before any `*` or `/` in the function signature are typically positional or keyword parameters.

- **`*`** : When used in a function signature, the `*` symbol has a special meaning. Parameters defined after `*` are keyword-only parameters. This means they can only be provided by their specific names when calling the function, not by their position. Additionally, `*args` is used to capture an arbitrary number of positional arguments into a tuple.

- **`/`** : Introduced in Python 3.8, the `/` separator indicates that all parameters defined before it are positional-only. These parameters can only be passed by position and not by name when calling the function.

Here is an example illustrating the use of these separators:

```python
def exemple(a, b, /, c, *, d):
    print(a, b, c, d)

exemple(1, 2, c=3, d=4)  # Correct
exemple(1, 2, 3, d=4)    # Correct
exemple(a=1, b=2, c=3, d=4)  # Erreur, a et b ne peuvent pas être passés comme paramètres de mot-clé
exemple(1, 2, 3, 4)      # Erreur, d doit être passé comme paramètre de mot-clé
```

These separators provide more precise control over how arguments are passed to functions, thereby improving code readability and robustness.

The `return` statement allows us to specify which value should be returned by the function. If no `return` statement is present, or if it is present without any following expression, the function will return `None`.

Finally, Python offers the `lambda` directive for quickly creating small anonymous functions. These functions are often used where a full function would be excessive, such as when passing a small function as an argument to another function, like in the case of using functions like `map` or `filter`. For example, `lambda x: x * 2` is a function that takes an argument `x` and returns `x * 2`.

## 12.1 Docstrings

We can document our functions using docstrings. Docstrings are text strings placed immediately after the definition of a function, method, class, or module, explaining what the code block does.

When running a program, we can query a function to understand its behavior by accessing its docstring. This is particularly useful for team collaboration, using IDEs, or when revisiting code that hasn't been reviewed in a while.

Here is an example of a function with a docstring:

```python
def add(a, b):
    """
    Cette fonction prend deux arguments, a et b, et retourne leur somme.
    """
    return a + b
```

We can access the docstring of this function using the `__doc__` attribute of the function:

```python
print(add.__doc__)
```

This displays the function's docstring:

```
Cette fonction prend deux arguments, a et b, et retourne leur somme.
```

By using docstrings, we help make our code more understandable and accessible, both for ourselves and for others and tools.

The standard format for documenting parameters, return values, and exceptions in a docstring follows the format proposed by the PEP 257 style guide. A widely adopted alternative is the Google style format. Here is an example using this format:

```python
def add(a, b):
    """
    Cette fonction prend deux arguments, a et b, et retourne leur somme.

    Args:
        a (int ou float): Le premier nombre à additionner.
        b (int ou float): Le second nombre à additionner.

    Returns:
        int ou float: La somme de a et b.

    Raises:
        TypeError: Si a ou b ne sont pas de type int ou float.
    """
    if not isinstance(a, (int, float)) or not isinstance(b, (int, float)):
        raise TypeError('Les arguments a et b doivent être de type int ou float.')
    return a + b
```

In this example, "Args" is used to describe the function's arguments, "Returns" to describe the return value, and "Raises" to describe the exceptions the function may raise.

Note that in practice, most Python functions do not require such detailed docstrings. However, for libraries and frameworks, or for any function that is sufficiently complex, having a detailed docstring can be very useful.

# 13. Type Annotations

In addition to docstrings, Python provides another way to add metadata to functions: type annotations. Type annotations are a language feature that allows associating arbitrary information with function arguments and return values. They are often used to indicate the expected types of arguments and return values, although they can technically contain any type of data.

Here is an example of a function with type annotations:

```python
def add(a: int, b: int) -> int:
    return a + b
```

In this example, `: int` after `a` and `b` is an annotation indicating that these arguments are expected to be integers. `-> int` after the argument list is an annotation indicating that the function is expected to return an integer.

Annotations are not used by Python itself. They are available to be used by type-checking tools, IDEs, and other code analysis tools. Python will not perform any type checking based on annotations and will do nothing if the annotations do not match the actual types of the values.

To access the annotations of a function, we can use the `__annotations__` attribute of the function. This is a dictionary containing the argument names as keys and their annotations as values, with the key `'return'` for the return value annotation.

```python
print(add.__annotations__)
```

This displays the function's annotation dictionary:

```
{'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}
```

However, although annotations are a powerful and flexible feature, it is important to note that they do not replace docstrings for documenting functions. Docstrings can provide much more detailed and explanatory information than annotations. Both tools can be used together to make our functions as clear and understandable as possible.

## 13.1 Writing Modern Annotations

The syntax for annotations has evolved significantly. The following forms, once necessary, are now obsolete:

```python
from typing import List, Dict, Optional, Union

def compter(mots: List[str]) -> Dict[str, int]: ...
def chercher(cle: str) -> Optional[int]: ...
def convertir(v: Union[int, float]) -> str: ...
```

Since Python 3.9, built-in types are themselves generic; since 3.10, the `|` operator replaces `Union` and `Optional`:

```python
def compter(mots: list[str]) -> dict[str, int]: ...
def chercher(cle: str) -> int | None: ...
def convertir(v: int | float) -> str: ...
```

The `typing` module remains useful for what the syntax does not cover:

```python
from typing import Any, Callable, Iterable, Literal, Self, TypedDict

Mode = Literal["lecture", "ecriture"]

def appliquer(f: Callable[[int], str], valeurs: Iterable[int]) -> list[str]:
    return [f(v) for v in valeurs]

class Config(TypedDict):
    nom: str
    actif: bool
```

Since Python 3.12, generic functions and classes have dedicated syntax, without the need for a prior `TypeVar` declaration:

```python
def premier[T](valeurs: list[T]) -> T | None:
    return valeurs[0] if valeurs else None
```

## 13.2 Generic Types

In Python 3.14, **generic types** (*generics*) allow writing functions, classes, and data structures that can operate with multiple types while **retaining precise information about those types**.

This is particularly interesting for developing libraries, frameworks, and APIs, such as in the case of **PyEcore**, where objects, collections, and models of different types are manipulated.

Generics have existed since Python 3.5, but their syntax has been significantly simplified starting with Python 3.12, with [PEP 695](https://peps.python.org/pep-0695/). Python 3.14 also brings important improvements to annotation handling, detailed in the section on deferred evaluation.

### 13.2.1 The Principle of a Generic Type

Consider a function that returns the first element of a list.

#### 13.2.1.1 Without Generics

```python
def premier(elements: list) -> object:
    return elements[0]
```

This function accepts lists of any type. But it has a problem: the type system does not know the type of the returned element.

```python
n = premier([1, 2, 3])
texte = premier(["bonjour", "monde"])
```

For a type checker, `n` and `texte` are both of type `object`. We therefore lose information.

#### 13.2.1.2 With Generics

```python
def premier[T](elements: list[T]) -> T:
    return elements[0]
```

Here, `T` represents a **type parameter**. It can correspond to `int`, `str`, or any other class.

```python
n = premier([1, 2, 3])
texte = premier(["bonjour", "monde"])
```

A static analysis tool, such as Pyright or mypy, can now deduce that:

```python
# n     : int
# texte : str
```

The function remains the same, but its annotations express a relationship between the type of its argument and the type of its result. **This is the main benefit of generics: preserving type relationships without duplicating code.**

### 13.2.2 Generic Classes

We can also declare generic classes. Let's take the example of a box containing an object.

```python
class Boite[T]:
    def __init__(self, valeur: T):
        self.valeur = valeur

    def obtenir(self) -> T:
        return self.valeur

    def remplacer(self, valeur: T) -> None:
        self.valeur = valeur
```

Usage:

```python
boite_entiers = Boite[int](42)
boite_texte = Boite[str]("Bonjour")
```

We now have two specializations of the same class:

- `Boite[int]` : box containing an integer;
- `Boite[str]` : box containing a string.

This allows the type checker to report certain errors:

```python
boite_entiers = Boite[int](42)
boite_entiers.remplacer(100)        # Correct
boite_entiers.remplacer("Bonjour")  # Erreur de typage
```

Note: **Python does not automatically check annotations at runtime**. The last function call will execute normally at runtime, unless the class itself performs validation. Generics primarily improve static checking, autocompletion, and code maintenance.

### 13.2.3 Multiple Generic Parameters

A class can use multiple type parameters:

```python
class Paire[T, U]:
    def __init__(self, premier: T, second: U):
        self.premier = premier
        self.second = second

    def obtenir(self) -> tuple[T, U]:
        return self.premier, self.second
```

Usage:

```python
p1 = Paire[int, str](10, "Bonjour")
p2 = Paire[str, float]("Pi", 3.14159)
```

The types `T` and `U` are independent. It's even possible to write:

```python
def inverser[T, U](paire: Paire[T, U]) -> Paire[U, T]:
    return Paire(paire.second, paire.premier)
```

The type system then knows that:

```python
p1 = Paire[int, str](10, "Bonjour")
p2 = inverser(p1)
# p1 : Paire[int, str]
# p2 : Paire[str, int]
```

This capability is very useful when developing collections, data transformations, or generic libraries.

### 13.2.4 Generic Parameters with Constraints and Bounds

It's possible to limit the types accepted by a generic parameter:

```python
def additionner[T: (int, float)](a: T, b: T) -> T:
    return a + b
```

The syntax `T: (int, float)` means that `T` must resolve to either `int` or `float`.

There are also bounds, which allow accepting a class and its subclasses:

```python
class Animal:
    def parler(self) -> str:
        return "..."

class Chien(Animal):
    def parler(self) -> str:
        return "Wouf"

def afficher[T: Animal](animal: T) -> T:
    print(animal.parler())
    return animal
```

Here, `T` can represent `Animal`, `Chien`, or any other subclass of `Animal`. The distinction is important: constraints enumerate possible types, while a bound defines a subtyping relationship.

### 13.2.5 Default Generic Parameters

Introduced in Python 3.13 via [PEP 696](https://peps.python.org/pep-0696/), this feature is available in Python 3.14:

```python
class Conteneur[T = str]:
    def __init__(self, valeur: T):
        self.valeur = valeur
```

It's possible to write:

```python
a: Conteneur = Conteneur("Bonjour")
b: Conteneur[int] = Conteneur(42)
```

In the first declaration, the omitted generic parameter takes the default value `str`. This feature particularly facilitates evolving generic APIs while preserving compatibility with existing code.

### 13.2.6 Generic Type Aliases

Since Python 3.12, the `type` keyword allows declaring generic aliases:

```python
type Identifiant = int | str
type Resultat[T] = tuple[bool, T | None]
```

These can then be reused:

```python
def chercher[T](elements: list[T], index: int) -> Resultat[T]:
    if 0 <= index < len(elements):
        return True, elements[index]
    return False, None
```

This results in more readable signatures and reusable type structures.

### 13.2.7 Version-Specific Changes

It's important to distinguish features introduced in different versions:

| Version | Evolution |
| --- | --- |
| Python 3.5 | Introduction of `typing`, `TypeVar`, and `Generic` |
| Python 3.9 | Direct use of `list[int]`, `dict[str, int]`, etc. |
| Python 3.10 | Union syntax with `int \| str` |
| Python 3.12 | New syntax `class C[T]`, `def f[T]`, and `type Alias[T]` (PEP 695) |
| Python 3.13 | Generic parameters with default values (PEP 696) |
| **Python 3.14** | **Deferred annotation evaluation and new introspection APIs (PEP 649 and 749)** |

For further reading:

- [PEP 695 — Type Parameter Syntax](https://peps.python.org/pep-0695/)
- [PEP 696 — Type Defaults](https://peps.python.org/pep-0696/)
- [Official `typing` documentation in Python 3.14](https://docs.python.org/3.14/library/typing.html)
- [What's New in Python 3.14](https://docs.python.org/3.14/whatsnew/3.14.html)

## 13.3 Type Checking

Python does not perform any runtime checks: annotations are only useful if a tool reads them. The most widely used tool is `mypy`:

```bash
python3 -m pip install mypy
mypy mon_module.py
```

```text
mon_module.py:12: error: Argument 1 to "addition" has incompatible type "str";
                         expected "int"  [arg-type]
```

`pyright` and `ty` serve the same purpose with different trade-offs in speed and strictness.

A false annotation is worse than no annotation: it asserts something false to both the reader and the tool. If there's any doubt about the type of a value, it's better to explicitly annotate it as `Any` than to lie.

## 13.4 Deferred Annotation Evaluation

Historically, annotations were evaluated at function definition time, which prevented referencing a class not yet defined and required using string literals:

```python
class Noeud:
    def enfant(self) -> "Noeud": ...      # guillemets nécessaires
```

Python 3.14 introduces lazy evaluation ([PEP 649](https://peps.python.org/pep-0649/)): annotations are only evaluated when needed, forward references work without quotes or importing `annotations` from `__future__`, and the import cost of a heavily annotated module decreases.

```python
class Noeud:
    def parent(self) -> Noeud | None:
        return None
```

The new `annotationlib` module ([PEP 749](https://peps.python.org/pep-0749/)) allows inspecting them, including when they contain unresolved forward references:

```python
import annotationlib

annotations = annotationlib.get_annotations(
    Noeud.parent,
    format=annotationlib.Format.FORWARDREF,
)
print(annotations)
```

This change is particularly interesting for frameworks that inspect annotations at runtime.

## 13.5 Declaring a constant with `Final`

Starting from Python 3.8, the `typing` module provides a way to declare a variable as "final" or constant using the `Final` annotation.

Here's how it works:

```python
from typing import Final

CONSTANTE: Final = "Une variable constante"
```

In this example, `CONSTANTE` is declared as a final variable, meaning its value is intended not to be modified after the initial assignment.

Note that `Final` is a type annotation and does not enforce immutability at runtime. In other words, Python itself will not prevent modifying a variable annotated with `Final`, but type-checking tools like `mypy` may issue a warning if you attempt to modify such a variable.

That said, using `Final` is a good practice to communicate the intention that certain variables should not be modified and to help type-checking tools detect potential errors.

## 13.6 The `Self` type (Python 3.11)

The `Self` annotation, introduced in Python 3.11, offers an intuitive and simple way to annotate methods that return an instance of their own class. This approach, while corresponding to the TypeVar-based method described in [PEP 484](https://peps.python.org/pep-0484/), stands out for its conciseness and ease of understanding.

We often encounter its use in contexts such as alternative constructors provided as class methods, or methods like **enter**() that return self.

```python
class MyLock:
    def __enter__(self) -> Self:
        self.lock()
        return self

    ...

class MyInt:
    @classmethod
    def fromhex(cls, s: str) -> Self:
        return cls(int(s, 16))

    ...
```

`Self` can also be used to annotate method parameters or attributes of the same type as their enclosing class.

For more details, see [PEP 673](https://peps.python.org/pep-0673/).

# 14. Classes

A class is a structure that allows us to group data, called attributes, and functions, called methods, that operate on this data. Classes are defined using the `class` keyword.

## 14.1 Inheritance

An important point to note is that classes can inherit from other classes, enabling the sharing of functionality between multiple classes. This feature is known as inheritance.

Let's look at an example:

```python
class Animal(object):
    def __init__(self):
        self.age = 0
        self.poids = 0

class Chat(Animal):
    def __init__(self, nom):
        super(Chat, self).__init__()  # Appelle le constructeur de la classe parente, Animal
        self.nom = nom
```

In this example, we have an `Animal` class with two attributes, `age` and `poids`. We then have a `Chat` class that inherits from `Animal` and adds another attribute, `nom`. The `super(Chat, self).__init__()` call is used to invoke the constructor of the parent class, `Animal`, allowing `Chat` to initialize the `age` and `poids` attributes.

Inheritance is a fundamental concept in object-oriented programming, allowing a class to inherit attributes and methods from another class. The class that inherits is often called the child class or subclass, and the class it inherits from is called the parent class or superclass.

Inheritance is useful because it promotes code reuse and can make code more organized and easier to understand.

## 14.2 The concept of constructor and destructor

- The **constructor** is a special method, `__init__`, that is automatically called when we create a new instance of the class. It is typically used to initialize the object's attributes.

- The **destructor** is another special method, `__del__`, that is automatically called when the object is about to be destroyed. It is rarely used, as Python automatically handles memory management for us.

Python allows us to define private attributes by prefixing the attribute name with two underscores `__`. These attributes cannot be directly accessed outside the class. For example, `__attribut_prive` would be a private attribute. However, it should be noted that Python does not support the concept of strictly private attributes as in other languages, and this convention is rather a suggestion to indicate that these attributes should not be accessed outside the class.

## 14.3 Polymorphism

Polymorphism is another key concept in object-oriented programming. It refers to the ability of an entity, such as a variable, function, or object, to take on multiple forms. In Python, polymorphism manifests in several ways.

- **Polymorphism with class methods**: Through inheritance, a subclass can inherit a method from a superclass and then override it to provide a different behavior for the method.

- **Polymorphism with functions and objects**: It is possible to create functions that can accept any object, allowing for different behaviors based on the object passed to the function.

Here is an example illustrating these two forms of polymorphism:

```python
class Animal:
    def faire_bruit(self):
        pass

class Chien(Animal):
    def faire_bruit(self):
        print("Woof!")

class Chat(Animal):
    def faire_bruit(self):
        print("Meow!")

def faire_bruit(animal):
    animal.faire_bruit()

animaux = [Chien(), Chat()]

for animal in animaux:
    faire_bruit(animal)
```

In this example, the method `faire_bruit` is polymorphic: the version used depends on the object it is called on. The function `faire_bruit` is also polymorphic: it can accept any object that has a `faire_bruit` method.

These two concepts, inheritance and polymorphism, are fundamental in object-oriented programming and enable the creation of more modular and reusable code.

## 14.4 Class Methods

In Python, a class method is a method that is bound to the class and not to an instance of the class. It can modify the class state that affects all instances of the class. In Python, a class method is marked with the decorator `@classmethod`.

Here is an example of a class method:

```python
class MaClasse:
    compteur = 0

    @classmethod
    def incrementer_compteur(cls):
        cls.compteur += 1
```

In this example, `incrementer_compteur` is a class method that modifies a class variable, `compteur`. Note the use of `cls` as the first argument of the class method, which is a convention to refer to the class itself.

## 14.5 The `__new__` and `__del__` Methods

In Python, `__new__` is a special method primarily used in classes with a metaclass or when overloading immutable types or classes. It is the first step in creating an instance, called before `__init__`, and is responsible for returning a new instance of the class.

Here is an example of using `__new__`:

```python
class MaClasse:
    def __new__(cls):
        print("Instance créée.")
        instance = super().__new__(cls)
        return instance

    def __init__(self):
        print("Instance initialisée.")
```

In this example, the `__new__` method is defined to print a message when an instance is created.

`__del__`, on the other hand, is a method that is called when the instance is about to be destroyed. Although this is a useful feature, `__del__` is not often used because Python automatically handles memory and cleanup.

Here is an example of using `__del__`:

```python
class MaClasse:
    def __del__(self):
        print("Instance détruite.")
```

In this example, `__del__` is defined to print a message when the instance is destroyed.

## 14.6 The `super()` Function

In object-oriented programming, `super()` is a built-in function we use to call a method from the parent class. This can be very useful, especially in the case of inheritance where a method has been overridden in a child class, but we still want to use some parts of the parent class's method.

`super()` is often used in the `__init__` constructor to ensure that the initialization performed in the parent class is also carried out for the child class.

Here is an example of how `super()` might be used:

```python
class Animal:
    def __init__(self, nom):
        self.nom = nom

class Chien(Animal):
    def __init__(self, nom, race):
        super().__init__(nom)  # Appelle le constructeur de Animal pour initialiser le nom
        self.race = race
```

In this example, the `Chien` class inherits from the `Animal` class. We want to initialize the `nom` variable from the `Animal` class when we create an instance of `Chien`, so we use `super()` to call the `Animal` constructor. This means we don't have to repeat the name initialization code in the `Chien` class, making our code cleaner and easier to maintain.

Note that the call to `super()` does not need to explicitly specify the parent class. Python automatically determines the parent class based on the inheritance order, which is particularly useful in the case of multiple inheritance.

## 14.7 Diamond Inheritance

Diamond inheritance, also known as the "diamond problem," is a complication that can arise in languages that support multiple inheritance, such as Python. It occurs when a class inherits from two classes that share a common parent class.

Here is an example of diamond inheritance:

```python
class A:
    def saluer(self):
        print("Salut de A")

class B(A):
    def saluer(self):
        print("Salut de B")

class C(A):
    def saluer(self):
        print("Salut de C")

class D(B, C):
    pass

d = D()
d.saluer()
```

Here, class `D` inherits from classes `B` and `C`, which both inherit from class `A`. If we create an instance of `D` and call the `saluer` method, which version of the method should be called? The one from `B` or the one from `C`?

Python resolves this problem using a method called Method Resolution Order (MRO), which follows a depth-first, left-to-right search principle. Therefore, in the example above, the `saluer` method from class `B` will be called.

Using the `super()` function in this context can also be confusing. Generally, `super()` refers to the parent class in the MRO order, which may not be the direct parent class in the inheritance hierarchy. This is why it is generally recommended to always use `super()` to call methods from parent classes, as it ensures that all methods are called in the correct order.

Multiple inheritance and diamond inheritance in particular can be difficult concepts to understand and manage correctly, which is why some programming languages, like Java, do not support them at all. In many cases, it may be simpler and safer to use object composition or aggregation instead of multiple inheritance.

## 14.8 The Concept of an Interface

In object-oriented programming, an interface is a specification that describes the behaviors (methods) a class must implement. In other words, an interface defines "what" a class must do, but not "how" it must do it. It is a contract that guarantees a certain type of object will behave in a specific way.

Python does not have built-in support for interfaces like Java or C#. However, the concept can be implemented using abstract classes and abstract methods.

Here is an example of an interface in Python:

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def faire_du_bruit(self):
        pass

class Chien(Animal):
    def faire_du_bruit(self):
        return "Woof!"

class Chat(Animal):
    def faire_du_bruit(self):
        return "Meow!"
```

In this example, `Animal` is an abstract class that defines an abstract method `faire_du_bruit()`. This method is the contract that each subclass must adhere to. `Chien` and `Chat` are subclasses that implement this interface by providing their own implementation of `faire_du_bruit()`.

It is important to note that we cannot create an instance of an abstract class that has unimplemented abstract methods. This means that if we try to create an instance of `Animal`, Python will raise an error. Abstract classes are meant to be subclassed, and abstract methods must be implemented in the subclass.

Interfaces are a powerful tool for program design, as they allow us to define expected behaviors and ensure that a certain contract will be respected by all classes implementing the interface.

See the official [documentation](https://docs.python.org/3/library/abc.html) for more information about the abc module.

# 15. Design Patterns in Python

A design pattern is a general, reusable solution to a commonly encountered problem in software design. A design pattern is not a finished code that can be directly translated into source code or machine code. It is a description or a template for solving a problem that can be applied in many different design contexts.

Design patterns can accelerate the development process by providing tested and proven paradigms. Experienced developers are often able to recognize situations where applying a design pattern could help solve a problem in an efficient and elegant way.

Design patterns are generally divided into three categories:

1. **Creational patterns**: These patterns focus on ways to create objects so that the system is independent of how its objects are created, composed, and represented. Examples: Singleton, Factory, Abstract Factory, Builder, Prototype.

2. **Structural patterns**: These patterns focus on how classes and objects are composed to form larger structures. Examples: Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.

3. **Behavioral patterns**: These patterns focus on algorithms and the assignment of responsibilities between objects. Examples: Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.

More information can be found in the course [[Design patterns]]

To implement them in Python, there are several resources available, including books and online tutorials. One of the most well-known is the book "Design Patterns: Elements of Reusable Object-Oriented Software" by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, commonly known as the "Gang of Four." For a Python-specific approach, you can consult the book "Python 3 Object-Oriented Programming" by Dusty Phillips, which covers design patterns in the context of Python. Finally, a GitHub project called "Python Patterns" collects various examples of design patterns implemented in Python: https://github.com/faif/python-patterns.

# 16. Decorators

Decorators allow us to modify or enhance the behavior of functions or classes without changing their source code. Decorators are themselves functions that take a function or class as an argument and return a new function or class with additional behavior.

Simple example of a decorator:

```python
def mon_decorateur(fonction):
    def fonction_enveloppe():
        print("Code avant l'appel de la fonction.")
        fonction()
        print("Code après l'appel de la fonction.")
    return fonction_enveloppe

@mon_decorateur
def dis_bonjour():
    print("Bonjour !")

dis_bonjour()
```

In this example, `mon_decorateur` is a decorator that takes a function as an argument (`fonction`) and returns a new function (`fonction_enveloppe`). The new function executes code before and after calling the original function. The `@` symbol is used to apply the decorator to the function `dis_bonjour`. When we call `dis_bonjour()`, the modified function is executed.

The previous example outputs:

```
Code avant l'appel de la fonction.
Bonjour !
Code après l'appel de la fonction.
```

As we can see, using decorators allows us to easily reuse portions of code and add behaviors to functions or classes in an elegant and readable way.

A decorator can also take arguments, making it more flexible. To do this, we need to define another "wrapper" function around our decorator. Example:

```python
def mon_decorateur_avec_args(arg1, arg2):
    def le_decorateur(fonction):
        def fonction_enveloppe():
            print(f"Code avant l'appel de la fonction, avec les arguments {arg1} et {arg2}.")
            fonction()
            print("Code après l'appel de la fonction.")
        return fonction_enveloppe
    return le_decorateur

@mon_decorateur_avec_args("Hello", "World")
def dis_bonjour():
    print("Bonjour !")

dis_bonjour()
```

In this example, `mon_decorateur_avec_args` is a decorator that takes arguments. These arguments are used in the `fonction_enveloppe` function defined inside the decorator.

Finally, it's important to note that decorators can also be used with classes. Class decorators work in the same way as function decorators, but they take a class as an argument and return a new class with modified or additional behaviors.

## 16.1 `functools.wraps`

`functools.wraps` is a function from the standard Python library used in the context of decorators. It is used to preserve the metadata of the original function when decorating.

When we create a decorator, we create a nested function (or "wrapper") that is called in place of the original function. However, this nested function does not have the same metadata as the original function (such as the function name, docstring, annotations, etc.). This can cause issues if we use function metadata in our code (for example, in function lists, factory design patterns).

The `functools.wraps` function is used to copy the metadata of the original function to the nested function. Example:

```python
from functools import wraps

def mon_decorateur(fonction):
    @wraps(fonction)
    def fonction_enveloppe(*args, **kwargs):
        print("Code avant l'appel de la fonction.")
        resultat = fonction(*args, **kwargs)
        print("Code après l'appel de la fonction.")
        return resultat
    return fonction_enveloppe

@mon_decorateur
def dis_bonjour():
    """Cette fonction affiche Bonjour !"""
    print("Bonjour !")
```

In this example, `@wraps(fonction)` is used to indicate that `fonction_enveloppe` is a substitute for `fonction`. This copies the metadata of `fonction` to `fonction_enveloppe`.

Now, if we try to access the metadata of `dis_bonjour`, we will get the metadata of the original function, not that of the wrapper function:

```python
print(dis_bonjour.__name__)  # Affiche "dis_bonjour"
print(dis_bonjour.__doc__)   # Affiche "Cette fonction affiche Bonjour !"
```

Without using `functools.wraps`, the metadata would have been that of the `fonction_enveloppe` function, which is not the desired behavior.

Another example:

```python
import functools

def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("Something is happening before the function is called.")
        result = func(*args, **kwargs)
        print("Something is happening after the function is called.")
        return result
    return wrapper

@my_decorator
def say_hello(name):
    """Greet someone by their name."""
    print(f"Hello, {name}!")

say_hello("Alice")
print(say_hello.__name__)  # Output: say_hello
print(say_hello.__doc__)   # Output: Greet someone by their name.
```

## 16.2 `functools.total_ordering`

The `total_ordering` decorator allows us to define all rich comparison methods (`__lt__`, `__le__`, `__gt__`, `__ge__`) based on the definition of a single or two of these methods.

Example:

We define a class with a comparison method and use `total_ordering` to complete the others.

```python
import functools

@functools.total_ordering
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __eq__(self, other):
        if not isinstance(other, Person):
            return NotImplemented
        return self.age == other.age

    def __lt__(self, other):
        if not isinstance(other, Person):
            return NotImplemented
        return self.age < other.age

# Maintenant, Person a aussi les méthodes __le__, __gt__, et __ge__
p1 = Person("Alice", 30)
p2 = Person("Bob", 25)

print(p1 > p2)  # Output: True
```

## 16.3 A decorator to measure performance

We can easily create a decorator in Python to measure the execution time of a function or method and log it. Here's an example of a decorator that uses the `logging` module to record the execution time:

```python
import time
import logging
import functools

# Créons un logger avec le niveau d'enregistrement défini sur INFO
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def timer_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        # Enregistre le temps de début
        start_time = time.perf_counter()

        # Exécute la fonction
        result = func(*args, **kwargs)

        # Enregistre le temps de fin
        end_time = time.perf_counter()

        # Calcule le temps d'exécution et le log
        execution_time = end_time - start_time
        logger.info(f"La fonction {func.__name__} a pris {execution_time:.4f} secondes pour s'exécuter.")
        
        return result
    return wrapper

# Utilisons le décorateur sur une fonction ou une méthode
@timer_decorator
def my_function():
    # Notre code ici...
    pass
```

In this example, `timer_decorator` is a decorator that wraps a function with additional code to log the start and end times, calculate the execution time, and log this time.

When we apply this decorator to a function or method using the `@timer_decorator` syntax, each call to this function or method will be automatically timed, and the execution time will be logged.

Note that the decorator uses `functools.wraps` to preserve the original function's metadata, such as its name and docstring.

# 17. Exceptions

Exceptions in Python are errors detected during the execution of a program. They are reported by Python's exception mechanism, which stops the normal execution of the program and transfers control to code designed to handle errors, called an exception handler.

Here is a simple example illustrating the exception mechanism:

```python
try:
    # Nous essayons d'accéder à une variable qui n'est pas définie
    print(PasDefinie)
except NameError:
    # Si une exception de type NameError est levée dans le bloc try,
    # ce bloc de code est exécuté
    print("Variable non définie")
```

In this example, we attempt to access a variable `PasDefinie` that has not been defined previously. As a result, Python raises a `NameError` exception. Since we have placed the code inside a `try` block and provided an `except` handler for `NameError`, Python executes the code in the `except` block when it encounters the error, and prints "Variable not defined".

It is important to note that exceptions are serious errors that, if not handled, can stop the execution of our program. Therefore, it is essential to have a good understanding of how to handle exceptions when writing Python code.

## 17.1 Exception Hierarchy

In Python, all exceptions are derived from the base class `BaseException`. Generally, we work with exceptions derived from the class `Exception`, which itself inherits from `BaseException`.

Here is a simplified representation of the exception hierarchy in Python:

```
BaseException
 +-- SystemExit
 +-- KeyboardInterrupt
 +-- GeneratorExit
 +-- Exception
      +-- StopIteration
      +-- StopAsyncIteration
      +-- ArithmeticError
      |    +-- FloatingPointError
      |    +-- OverflowError
      |    +-- ZeroDivisionError
      +-- AssertionError
      +-- AttributeError
      +-- BufferError
      +-- EOFError
      +-- ImportError
           +-- ModuleNotFoundError
      +-- LookupError
      |    +-- IndexError
      |    +-- KeyError
      +-- MemoryError
      +-- NameError
      |    +-- UnboundLocalError
      +-- OSError
      |    +-- BlockingIOError
      |    +-- ChildProcessError
      |    +-- ConnectionError
      |    +-- FileExistsError
      |    +-- FileNotFoundError
      |    +-- InterruptedError
      |    +-- IsADirectoryError
      |    +-- NotADirectoryError
      |    +-- PermissionError
      |    +-- ProcessLookupError
      |    +-- TimeoutError
      +-- ReferenceError
      +-- RuntimeError
      |    +-- NotImplementedError
      |    +-- RecursionError
      +-- SyntaxError
      |    +-- IndentationError
      |         +-- TabError
      +-- SystemError
      +-- TypeError
      +-- ValueError
      |    +-- UnicodeError
      |         +-- UnicodeDecodeError
      |         +-- UnicodeEncodeError
      |         +-- UnicodeTranslateError
      +-- Warning
           +-- DeprecationWarning
           +-- PendingDeprecationWarning
           +-- RuntimeWarning
           +-- SyntaxWarning
           +-- UserWarning
           +-- FutureWarning
           +-- ImportWarning
           +-- UnicodeWarning
           +-- BytesWarning
           +-- ResourceWarning
```

This class hierarchy shows that specific exceptions inherit from more general exceptions. For example, the `ZeroDivisionError` exception is a subclass of the `ArithmeticError` exception, which itself is a subclass of the `Exception` class.

When we use a `try`/`except` block to handle exceptions, we can target specific exceptions (e.g., `ZeroDivisionError`) or more general exceptions (e.g., `ArithmeticError` or `Exception`). If we target a general exception, it will also catch all its subclasses. For example, `except Exception:` will catch all exceptions derived from `Exception`, which includes most exceptions that might be raised by your code.

## 17.2 The `else` Statement in an Exception Block

We can add an `else` block to a `try`/`except` block. The `else` block is where we can place code that will be executed if the code in the `try` block runs without raising an exception.

Here is an example of how this works:

```python
try:
    # Bloc de code où une exception peut être levée
    x = 1 + 1
except ValueError:
    # Ce bloc de code est exécuté si une exception ValueError est levée
    print("Une exception ValueError a été levée.")
else:
    # Ce bloc de code est exécuté si aucune exception n'est levée dans le bloc try
    print("Aucune exception n'a été levée. x vaut :", x)
```

In this example, no `ValueError` is raised in the `try` block, so the `else` block is executed.

Note that the `else` block is executed after the `try` block but before the `finally` block, if present. The `finally` block is designed to contain cleanup code that must be executed regardless of whether exceptions are raised, while the `else` block is designed to contain code that runs only if no exception is raised.

## 17.3 The `finally` Statement

We can complete an exception block with the `finally` statement, which is used with `try`/`except` blocks to specify a block of code to execute, regardless of whether an exception is raised or not. This is typically used to perform cleanup operations, such as closing a file or a network connection.

```python
try:
    # Bloc de code où une exception peut être levée
except SomeException:
    # Bloc de code pour gérer l'exception
finally:
    # Bloc de code qui est toujours exécuté, peu importe si une exception est levée ou non
```

# 18. Modules and Packages

## 18.1 Modules

A module is a file containing Python code that defines functions, classes, and variables. These modules can be imported into other Python scripts to reuse their code and organize our program. They form the foundation of code reuse in Python and allow us to structure our code in a more logical, understandable, and reusable way.

We can draw a parallel between modules and recipes in a cookbook. For example, to prepare the lasagna recipe, we would use the béchamel recipe defined elsewhere, perhaps even in another cookbook, and it might be used in multiple recipes in the book. Similarly, a Python module can contain definitions and statements that are written once and can be used in many Python scripts, making the code more readable, reusable, and better organized.

Here is how we can import a module in Python:

```python
import math
```

In this example, we import the `math` module, which contains useful functions and variables for performing mathematical calculations.

Once the module is imported, we can use its functions and variables as follows:

```python
import math
print(math.sqrt(16))  # Affiche 4.0
```

### 18.1.1 The `import as` statement

The `import as` statement in Python is used to assign an alias, or an alternative name, to a module when importing it. This can be particularly useful when the module name is long and we want to use a shorter name to reference it in our code.

```python
import math as m
```

In this example, the `math` module is imported but will be referenced as `m` throughout the rest of the code. This means we can access the functions and variables of the `math` module using the prefix `m.`:

```python
import math as m
print(m.sqrt(16))  # Affiche 4.0
```

Using aliases with `import as` can make our code shorter and more readable, especially if we frequently use the module. This is a common practice for widely used modules. For example, the NumPy library is typically imported with the alias `np`:

```python
import numpy as np
```

This allows us to type `np` instead of `numpy` every time we want to access NumPy's functions or variables.

### 18.1.2 The `reload` function

The `reload` primitive is a built-in function that allows us to reload a module after it has been imported. This is useful when we have made changes to a module and want those changes to take effect without having to exit Python and restart it. To use `reload`, we first need to import the `importlib` module:

```python
import importlib
importlib.reload(math)
```

Note that using `reload` is not common in most Python programming scenarios. Generally, if we frequently modify our modules while developing a program, it may be easier to simply exit and restart Python. However, in some cases, such as in a web server that remains running continuously, `reload` can be useful to apply updates to our modules.

### 18.1.3 The `from` statement in imports

The `from` statement in Python is used in imports to import specific functions, classes, or variables from a module, rather than importing the entire module. For example:

```python
from math import sqrt
```

In this example, only the `sqrt` function from the `math` module is imported. We can now use it directly without needing to prefix it with the module name:

```python
print(sqrt(16))  # Affiche 4.0
```

### 18.1.4 Using `.` in imports

The `.` character is used to specify submodules or packages. Consider a package named `mypackage` with a submodule `mymodule`. We could import it like this:

```python
import mypackage.mymodule
```

We could also use `from` with `.`:

```python
from mypackage import mymodule
```

### 18.1.5 Using `*` in imports

The asterisk `*` in Python is used to import all functions, classes, and variables from a module. For example:

```python
from math import *
```

This imports all functions and variables from the `math` module. We can then use them directly without needing to prefix them with the module name:

```python
print(sqrt(16))  # Affiche 4.0
print(pi)  # Affiche 3.141592653589793
```

However, using `import *` is generally not recommended, as it can cause naming conflicts between different modules and makes our code less clear. It is better to import only what we need using the `from` statement, or to import the entire module and use the module name prefix.

## 18.2 Packages

Packages are a way to organize modules in a hierarchical manner. A package is simply a directory containing multiple Python modules. It is a method for organizing large codebases into manageable smaller subsets. 

Each Python package must be a directory containing a special file called `__init__.py`. This file can be empty, but it must be present in the directory. It signals to the Python interpreter that the directory should be treated as a Python package.

For example, consider a package named `monpaquet` containing two modules: `module1` and `module2`. On disk, this might look like this:

```
monpaquet/
    __init__.py
    module1.py
    module2.py
```

We can then access the modules using qualified imports. For example:

```python
import monpaquet.module1
import monpaquet.module2
```

Or, using the `from ... import` statement, we can import specific functions from our package modules:

```python
from monpaquet.module1 import ma_fonction
```

Using packages allows for logical organization and separation of functionality, making it easier to manage large-scale projects.

# 19. Advanced Templating: From f-strings to T-strings (Python 3.14)

## 19.1 Introduction

Dynamic string handling is a fundamental aspect of programming. Until Python 3.14, three main approaches allowed variable insertion within strings. The introduction of **T-strings** in Python 3.14 represents a significant advancement, bringing structured text template management, offering greater security, flexibility, and analysis capabilities.

This chapter aims to examine the evolution of templating techniques in Python, from traditional methods to the new structured approach introduced by T-strings.

## 19.2 Retrospective: Traditional Methods

Before exploring T-strings, it's important to analyze the limitations of previous methods to appreciate the benefits of this new feature.

### 19.2.1 f-strings (*formatted string literals*)

Introduced in Python 3.6, f-strings allow direct interpolation of variables or expressions within strings using the `f` prefix.

- **Syntax**: `f"Mon nom est {name}"`
    
- **Behavior**: The content within braces is evaluated immediately.
    
- **Advantages**: Concise syntax, high readability, support for arbitrarily complex expressions.
    
- **Disadvantages**: The template structure is lost after evaluation. The result is a simple string (`str`), without native protection against injections or unsafe manipulations. It's also difficult to reuse the template.

### 19.2.2 The `str.format()` method

This method, predating f-strings, is compatible with all Python 3 versions.

- **Syntax**: `"Mon nom est {} et j'ai {} ans".format(name, age)`
    
- **Advantages**: Extended compatibility, arguments can be reordered.
    
- **Disadvantages**: More verbose and less readable with many variables. Like f-strings, the template structure is lost after evaluation.

### 19.2.3 The `string.Template` class

This approach relies on the `Template` class from the `string` module, using the `$` symbol for substitutions.

- **Syntax**: `Hello $name`
    
- **Behavior**: Explicit creation of a `Template` object, followed by calling the `.substitute()` method.
    
- **Advantages**: More secure, as it prevents arbitrary code execution. It's suitable for contexts involving end users.
    
- **Disadvantages**: More constrained syntax, inability to use complex expressions, structure lost after substitution.

## 19.3 The Advent of T-strings (Python 3.14)

**T-strings**, introduced in Python 3.14, adopt a syntax similar to f-strings with the `t` prefix, but differ radically in behavior. They produce a **structured `Template` object**, not a simple string.

### 19.3.1 Why a `Template` Object?

Unlike f-strings, which immediately concatenate textual parts and values, T-strings preserve the structural components of the template. Specifically, the resulting object maintains:

1. The literal parts of the string.
    
2. The interpolated expressions (e.g., variables).
    
3. The associated metadata (format specifications, conversions, etc.).

### 19.3.2 Anatomy of a T-string

Consider the following example:  
`t"Bonjour {name}, vous avez {age} ans"`

The generated T-string object exposes a structured interface for fine-grained inspection:

- **`template.strings`** : Returns the static text segments (e.g., `"Bonjour "`, `", vous avez "`, `" ans"`).
    
- **`template.interpolations`** : Represents the interpolated expressions, including formatting and conversion information.
    
- **`template.values`** : Contains the evaluated values of the expressions (e.g., `"Alice"`, `28`).
    

This structuring enables **deferred rendering**, meaning the ability to post-process or filter data before constructing the final string.

## 19.4 Practical Use and Security Aspects

The fact that T-strings are structured objects opens up new possibilities for processing, securing, and dynamically transforming content.

### 19.4.1 Reconstructing a String

The T-string object behaves like an iterator, sequentially providing literal segments and interpolated values. Final string reconstruction occurs through a _builder_-type function that assembles these elements while respecting defined processing rules.

### 19.4.2 Secure Data Processing (*Sanitization*)

A major advantage of T-strings lies in their ability to integrate data sanitization mechanisms for interpolated values. This feature is essential in contexts exposed to potentially malicious data (web interfaces, SQL queries, log files, etc.).

**Example:**  
When a user inputs a string containing HTML tags, an f-string would insert them without filtering. With a T-string, it's possible to apply a sanitization function like `html.escape` solely on the interpolated variables while preserving the integrity of the original template.

> **Important note**: It's important to distinguish T-strings from the historical `string.Template` module. Although the names are similar, their uses differ. The `Template` class (with `$`) targets simple substitution; T-strings, on the other hand, enable advanced and structured template management.

### 19.4.3 Advanced Formatting

T-strings support Python's traditional formatting specifiers (such as `:.2f` for numeric formatting). The reconstruction method automatically applies these formats when transforming values into strings.

## 19.5 Comparative Summary

| Feature         | f-strings (`f""`) | `str.format()` | `string.Template` (`$`) | **T-strings (`t""`)**    |
| --------------- | ----------------- | -------------- | ----------------------- | ------------------------ |
| **Result**      | String (`str`)    | String (`str`) | String (`str`)          | **`Template` object**    |
| **Structure**   | Lost              | Lost           | Lost                    | **Preserved**            |
| **Security**    | Low               | Low            | Medium                  | **High (sanitizable)**   |
| **Use Case**    | Quick scripts     | Compatibility  | User input              | **Web, SQL, logs, etc.** |

# 20. Descriptors

```python
class Descriptor:
    """
    A simple descriptor that logs the calls to 
    __get__, __set__, and __delete__.
    """
    def __set_name__(self, owner, name):
        print(f'set_name called ({id(self)}, {owner}, {name})')
        self.name = name
    def __get__(self, instance, owner):
        print(f'get called ({id(self)}, {instance}, {owner})')
        return instance.__dict__[self.name]

    def __set__(self, instance, value):
        print(f'set called ({id(self)},{instance}, {value})')
        instance.__dict__[self.name] = value

    def __delete__(self, instance):
        print(f'delete called ({id(self)}, {instance})')
        del instance.__dict__[self.name]
    

class TestDescriptor:
    attribute = Descriptor()
    def __init__(self, value):
        self.attribute = value

td = TestDescriptor(10)
print(td.attribute)
```
The code above presents two classes: `Descriptor` and `TestDescriptor`. The `Descriptor` class is a descriptor class, meaning it allows defining the behavior of an attribute when it is accessed, modified, or deleted. The `TestDescriptor` class uses the `Descriptor` class to define an attribute called `attribute`.

The `Descriptor` class implements several special methods used to define the attribute's behavior. The `__set_name__` method is called when the attribute is defined in a class. It receives `owner`, which is the class owning the attribute, and `name`, which is the attribute's name. In this example, the `__set_name__` method prints a message indicating it has been called, along with the values of `self` (the `Descriptor` instance), `owner`, and `name`. It then stores the attribute name in the `name` attribute of the `Descriptor` instance.

The `__get__` method is called when the attribute is accessed. It receives `instance`, which is the instance of the class owning the attribute, and `owner`, which is the class owning the attribute. In this example, the `__get__` method prints a message indicating it has been called, along with the values of `self`, `instance`, and `owner`. It then returns the attribute's value from the instance's `__dict__` dictionary.

The `__set__` method is called when the attribute is modified. It receives `instance`, which is the instance of the class owning the attribute, and `value`, which is the new attribute value. In this example, the `__set__` method prints a message indicating it has been called, along with the values of `self`, `instance`, and `value`. It then updates the attribute's value in the instance's `__dict__` dictionary.

The `__delete__` method is called when the attribute is deleted. It receives `instance`, which is the instance of the class owning the attribute. In this example, the `__delete__` method prints a message indicating it has been called, along with the values of `self` and `instance`. It then deletes the attribute from the instance's `__dict__` dictionary.

The `TestDescriptor` class uses the `attribute` attribute of type `Descriptor`. When a `TestDescriptor` instance is created with a given value, the `__init__` method is called. In this example, the `__init__` method assigns the given value to the `attribute` attribute of the instance.

Finally, the code creates a `TestDescriptor` instance with a value of 10, then prints the value of the `attribute` attribute of this instance. When the attribute is accessed, the `__get__` method of `Descriptor` is called, which prints a message and returns the attribute's value.

# 21. Dataclasses

Writing a class that only holds data in classic Python requires a lot of repetitive code: an `__init__` method that copies each parameter to an attribute, a `__repr__` for display, and an `__eq__` for comparison.

```python
class Point:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"

    def __eq__(self, autre):
        if not isinstance(autre, Point):
            return NotImplemented
        return (self.x, self.y) == (autre.x, autre.y)
```

The `dataclasses` module, added in Python 3.7 via [PEP 557](https://peps.python.org/pep-0557/), generates these methods from the annotations alone:

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float
```

Both versions behave identically:

```python
p = Point(1.0, 2.0)
print(p)          # Point(x=1.0, y=2.0)
print(p == Point(1.0, 2.0))   # True
```

## 21.1 Decorator options

```python
@dataclass(frozen=True, order=True, slots=True)
class Point:
    x: float
    y: float
```

- `frozen=True` makes the instance immutable: any attribute assignment raises `FrozenInstanceError`. The object becomes hashable, so it can be used as a dictionary key or in a set.
- `order=True` generates `__lt__`, `__le__`, `__gt__`, and `__ge__`, which compare fields in the order they were declared.
- `slots=True`, available since Python 3.10, generates `__slots__`: instances consume significantly less memory, and adding an unexpected attribute becomes an error instead of a silent bug.

## 21.2 The trap of mutable default values

```python
@dataclass
class Panier:
    articles: list[str] = []      # TypeError à la définition de la classe
```

Python rejects this code, and that's good: a list declared this way would be **shared among all instances**, which is the classic pitfall of mutable default arguments discussed in the chapter on functions. The solution is a factory:

```python
from dataclasses import dataclass, field

@dataclass
class Panier:
    articles: list[str] = field(default_factory=list)
```

## 21.3 Post-initialization Processing

The `__post_init__` method is called at the end of the generated `__init__`. This is where validations and computed fields belong:

```python
@dataclass
class Segment:
    debut: float
    fin: float
    longueur: float = field(init=False)

    def __post_init__(self):
        if self.fin < self.debut:
            raise ValueError("fin doit être supérieure à debut")
        self.longueur = self.fin - self.debut
```

## 21.4 When Not to Use Them

A dataclass remains a regular class: it accepts methods, inheritance, and properties. However, if the object has mostly **behavior** and little state, a regular class better expresses the intention. And if the data comes from external sources—such as a JSON file or an HTTP response—and needs to be **validated**, a library like Pydantic does what `dataclasses` doesn't: verify at runtime that the declared types are respected.

For an immutable and minimal record, `typing.NamedTuple` remains even lighter.

# 22. The `pathlib` Module

Working with file paths using `os.path` is like string concatenation:

```python
import os

racine = "/home/utilisateur"
chemin = os.path.join(racine, "documents", "rapport.txt")
if os.path.exists(chemin) and os.path.isfile(chemin):
    with open(chemin) as fh:
        contenu = fh.read()
nom = os.path.splitext(os.path.basename(chemin))[0]
```

The `pathlib` module, introduced in Python 3.4 via [PEP 428](https://peps.python.org/pep-0428/), treats a path as an **object** rather than a string:

```python
from pathlib import Path

chemin = Path("/home/utilisateur") / "documents" / "rapport.txt"
if chemin.is_file():
    contenu = chemin.read_text(encoding="utf-8")
nom = chemin.stem
```

The `/` operator is overloaded for path concatenation—a good example of polymorphism seen earlier—and it handles the system-specific separator automatically, making the code portable between Windows and Unix-like systems.

## 22.1 Path Attributes

```python
p = Path("/home/utilisateur/documents/rapport.txt")

p.name        # 'rapport.txt'    nom complet du fichier
p.stem        # 'rapport'        nom sans l'extension
p.suffix      # '.txt'           extension
p.parent      # Path('/home/utilisateur/documents')
p.parents[1]  # Path('/home/utilisateur')
p.parts       # ('/', 'home', 'utilisateur', 'documents', 'rapport.txt')
p.is_absolute()   # True
```

## 22.2 Common Operations

```python
p.exists()                  # le chemin existe-t-il ?
p.is_file()                 # est-ce un fichier ordinaire ?
p.is_dir()                  # est-ce un répertoire ?
p.read_text(encoding="utf-8")
p.write_text("bonjour", encoding="utf-8")
p.read_bytes()

Path("dossier/sous-dossier").mkdir(parents=True, exist_ok=True)
p.rename(p.with_suffix(".bak"))
p.unlink(missing_ok=True)   # suppression, sans erreur si absent
```

`read_text` and `write_text` open, read, and close the file: for small files, they conveniently replace the `with open(...)` block. For large files, we keep `with p.open()` to process line by line without loading everything into memory.

## 22.3 Traversing a Directory Tree

```python
dossier = Path("cours")

for fichier in dossier.iterdir():        # contenu direct, non récursif
    print(fichier.name)

for md in dossier.glob("*.md"):          # motif, non récursif
    print(md.stem)

for md in dossier.rglob("*.md"):         # motif, récursif
    print(md.relative_to(dossier))
```

`glob` and `rglob` return **generators**: the directory tree isn't loaded into memory, which matters when a folder contains thousands of files.

## 22.4 An Encoding Precaution

```python
p.read_text()                      # encodage dépendant de la machine
p.read_text(encoding="utf-8")      # encodage explicite
```

Up to and including Python 3.14, the default encoding when opening a file depends on the system's regional configuration: a script that works on Linux might fail on Windows due to a simple accent. **Therefore, we should always specify `encoding="utf-8"`.** The [PEP 686](https://peps.python.org/pep-0686/), which makes UTF-8 the default encoding, is planned for Python 3.15; until then, and for compatibility with older versions, this practice remains essential.

# 23. Asynchronous Programming: `async` and `await`

A program often spends most of its time **waiting**: for a network response, disk read, or database query. During this wait, the processor does nothing.

Asynchronous programming, formalized by the `asyncio` module and the `async` and `await` keywords ([PEP 492](https://peps.python.org/pep-0492/), Python 3.5), allows a **single-threaded program** to start a wait, move on to other tasks, and return when the response arrives.

## 23.1 A First Example

```python
import asyncio

async def bonjour(nom: str, delai: float) -> str:
    await asyncio.sleep(delai)       # attente sans bloquer les autres tâches
    return f"Bonjour {nom}"

async def principal():
    resultats = await asyncio.gather(
        bonjour("Alice", 2),
        bonjour("Bob", 2),
        bonjour("Claire", 2),
    )
    print(resultats)

asyncio.run(principal())
```

This program runs in **two seconds**, not six: the three waits overlap.

Three key points to remember:

- `async def` defines a **coroutine**. Calling it doesn't execute it—it creates an object to be executed.
- `await` yields control to the event loop during the wait. It can only be used inside an `async def`.
- `asyncio.run()` starts the event loop and waits for the completion of the passed coroutine.

## 23.2 Task Groups

Since Python 3.11, `TaskGroup` is preferred over `gather`: if one task fails, the others are cleanly canceled, and errors are grouped.

```python
async def principal():
    async with asyncio.TaskGroup() as groupe:
        t1 = groupe.create_task(bonjour("Alice", 2))
        t2 = groupe.create_task(bonjour("Bob", 1))
    print(t1.result(), t2.result())
```

## 23.3 What Asynchronous Programming Is Not

This is the point that beginners misunderstand, and it's worth stating clearly.

> **Asynchrony does not make a calculation faster.** It only serves to cover waiting periods.

A loop that calculates prime numbers will gain nothing from becoming `async`: there is no waiting to cover, and the program remains on a single core. For computation, you need `multiprocessing`—or, since Python 3.13, the experimental global interpreter lock-free interpreter.

Worse, a blocking call slipped into a coroutine **freezes the entire loop**:

```python
async def mauvais():
    time.sleep(2)              # bloque tout le programme pendant 2 secondes
    requests.get(url)          # idem : bibliothèque synchrone

async def correct():
    await asyncio.sleep(2)
    async with httpx.AsyncClient() as client:
        await client.get(url)
```

Switching to asynchronous programming therefore requires replacing each I/O library with its asynchronous equivalent: `httpx` or `aiohttp` instead of `requests`, `asyncpg` instead of `psycopg2` in blocking mode. This is an architectural decision, not a keyword you add.

To call blocking code without freezing the loop:

```python
resultat = await asyncio.to_thread(fonction_bloquante, argument)
```

# 24. Testing Your Code

A program without tests is not a reliable program: it's a program whose defects no one has yet noticed. Writing tests is not an administrative constraint; it's what allows you to modify code without fear.

## 24.1 `unittest`, in the standard library

```python
import unittest

def addition(a: int, b: int) -> int:
    return a + b

class TestAddition(unittest.TestCase):
    def test_entiers(self):
        self.assertEqual(addition(2, 3), 5)

    def test_negatifs(self):
        self.assertEqual(addition(-1, -1), -2)

    def test_type_incorrect(self):
        with self.assertRaises(TypeError):
            addition("2", 3)

if __name__ == "__main__":
    unittest.main()
```

```bash
python3 -m unittest discover
```

## 24.2 `pytest`, the de facto standard

`pytest` is not in the standard library, but it's the tool the community uses. It recognizes tests written for `unittest` and allows you to write your own with simple functions and the `assert` statement:

```python
# tests/test_addition.py
import pytest
from calcul import addition

def test_entiers():
    assert addition(2, 3) == 5

def test_type_incorrect():
    with pytest.raises(TypeError):
        addition("2", 3)
```

```bash
pip install pytest
pytest -q
```

## 24.3 Parametrized Tests

Rather than writing ten nearly identical functions:

```python
@pytest.mark.parametrize("a, b, attendu", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0),
    (10**18, 1, 10**18 + 1),
])
def test_addition(a, b, attendu):
    assert addition(a, b) == attendu
```

Each set of values becomes a distinct test with its own verdict—a failure on a large number doesn't mask the others.

## 24.4 Fixtures

A *fixture* prepares a context and cleans it up after use:

```python
@pytest.fixture
def fichier_temporaire(tmp_path):
    chemin = tmp_path / "donnees.txt"
    chemin.write_text("ligne 1\nligne 2\n", encoding="utf-8")
    return chemin

def test_lecture(fichier_temporaire):
    assert len(fichier_temporaire.read_text(encoding="utf-8").splitlines()) == 2
```

`tmp_path` is a built-in fixture that provides a temporary directory for each test—and it's a `pathlib.Path` object.

## 24.5 Code Coverage

```bash
pip install pytest-cov
pytest --cov=mon_paquet --cov-report=term-missing
```

Coverage indicates which lines have never been executed by the tests. It's a useful indicator, provided you don't make it an objective: **100% coverage does not mean the code is correct**, only that each line has been traversed at least once. A test that executes a line without verifying anything counts as much as a good test.

## 24.6 What to Test First

```text
les cas limites          liste vide, zéro, chaîne vide, valeur maximale
les erreurs attendues    ce que le code doit refuser
les régressions          tout bogue corrigé mérite son test
```

The last point is the most valuable: a bug that reappears is a bug for which no test was written.

# 25. Main Modules

Here is a list of some of the most commonly used Python modules, along with a brief description of their functionality:

## 25.1 `sys`

Contains information related to the Python interpreter and the current execution, such as command-line arguments and the module search path.

## 25.2 `os`

Allows interaction with the operating system, providing features to navigate the file system, launch processes, or read environment variables.

## 25.3 gzip, zipfile

These modules allow you to manipulate compressed files. With `gzip` and `zipfile`, you can read and write gzip and zip files, respectively.

## 25.4 `socket`

Provides low-level functionality for managing network TCP and UDP connections.

## 25.5 `urllib`

This module provides functionality for manipulating URLs and performing web operations such as retrieving web pages via HTTP.

## 25.6 `re`

A module for working with regular expressions, which are sequences of special characters that help you find, match, or split text.

## 25.7 `datetime`

It provides functionality for working with dates and times.

## 25.8 `math`

It includes basic mathematical functions, constants, and operations on complex numbers.

## 25.9 `json`

This module allows you to convert Python data into a JSON string and vice versa.

## 25.10 `collections`

It provides alternatives to Python's built-in data structures (dict, list, set, and tuple).

## 25.11 numpy, pandas, matplotlib

These three modules are essential for anyone working with data in Python. `numpy` offers features for working with multidimensional arrays, `pandas` excels at manipulating and analyzing data, and `matplotlib` is used for creating graphs and visualizations.

## 25.12 `requests`

This is a library for sending HTTP requests in a simplified manner. It's more intuitive than urllib and is widely used for web scraping, APIs, and other HTTP operations.

# 26. Virtual environments

Python virtual environments allow you to create isolated development or execution environments. In other words, we can install libraries in a specific environment without affecting other Python environments. Additionally, we can precisely list the dependencies our program requires.

This eliminates delivery issues where libraries are missing because in another project, we installed a library we needed without realizing it. To install the necessary package for managing virtual environments, we use the following command:

    pip3 install virtualenv virtualenvwrapper

Next, we need to edit our `.bashrc` file and add the following lines:

    # virtualenv
    export WORKON_HOME=$HOME/.virtualenvs
    VIRTUALENVWRAPPER_PYTHON='/usr/bin/python3'
    source /usr/local/bin/virtualenvwrapper.sh

To create a virtual environment, we use the `mkvirtualenv` command:

    mkvirtualenv my_venv -p python3

For example, to install QT6 in a virtual environment, we use:
```bash
mkvirtualenv qt6_env -p python3
(qt6_env) michaellaunay@luciole:~$ pip install numpy matplotlib PyQt6
(qt6_env) michaellaunay@luciole:~$ pip install flake8 pylint
```
    

`virtualenvwrapper` and `pipenv` remain functional, but their usage has changed:
the `venv` module, included in the standard library since Python 3.3, suffices in the vast majority of cases and requires no prior installation.

```bash
python3 -m venv .venv                 # créer
source .venv/bin/activate             # activer   (Unix)
.venv\Scripts\activate                # activer   (Windows)
python3 -m pip install -r requirements.txt
deactivate                            # quitter
```

Placing the environment in a `.venv` folder **at the project root** is the convention adopted by most editors, which then detect it automatically. This folder obviously shouldn't be versioned: a line `.venv/` in the `.gitignore`.

Since 2024, the `uv` tool, written in Rust, advantageously replaces the combination of `pip` + `venv` + `pip-tools`: it resolves and installs dependencies one to two orders of magnitude faster, and also manages interpreter installation.

```bash
uv venv                    # crée .venv
uv pip install requests    # installe
uv run script.py           # exécute dans l'environnement, sans l'activer
```

The format for declaring dependencies has also converged. `requirements.txt` remains widespread, but the standard is now the `pyproject.toml` file ([PEP 621](https://peps.python.org/pep-0621/)):

```toml
[project]
name = "mon-projet"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "requests>=2.32",
    "pydantic>=2.0",
]

[dependency-groups]
dev = ["pytest>=8.0", "mypy>=1.10"]
```

For reference, the historical tool `pipenv`, which combined `pip` and `virtualenv`:

To install `pipenv`, we use:

    pip3 install pipenv

We can create a virtual environment when installing a module using `pipenv`. For example:

    cd $MY_WORKING_DIR
    pipenv install pyside6 --python=python3.11

Note: If Python 3.11 is not installed on the machine, don't forget to install it with "apt install python3.11".

To see the virtual environment associated with the current directory, we use:

    pipenv --venv

And to activate the created virtual environment, we use:

    pipenv shell

# 27. Code quality and debugging

## 27.1 Linters

Since 2023, `ruff` — written in Rust — combines in a single tool what `flake8`, `isort`, `pyupgrade`, and part of `pylint` used to do, with execution times on the order of hundreds of milliseconds for a full project.

```bash
python3 -m pip install ruff
ruff check .          # signaler
ruff check --fix .    # corriger ce qui est corrigible
ruff format .         # formater (compatible avec le style de black)
```

The tools described below remain fully usable, and `pylint` maintains a deeper analysis than `ruff` in certain areas.

A "linter" is a tool that analyzes the source code of a program to report errors, bugs, stylistic issues, and suspicious constructions. The term originates from "lint," a code-checking tool for the C language created in the 1970s. The idea is to "clean up" the code, hence the name "lint" (lint in English, referring to lint or fluff).

In Python, several popular "linting" tools exist, such as Pylint, Flake8, and Pyflakes. These tools can check your code for:

- Syntax errors
- Formatting issues that do not conform to the PEP 8 standard
- Structural code problems, such as unused classes, unused variables, etc.
- Code complexity issues, such as overly long functions or methods
- Potential issues, such as using incompatible types, functions with too many branches or loops, etc.

Using a linter can significantly improve the quality of your code. It can help you detect bugs or potential issues before running your program. Moreover, since most Python linters also check for PEP 8 compliance, they can help you make your code more readable and aligned with Python community standards.

## 27.2 PEP 8 Compliance

To check our code for compliance with the PEP 8 standard, we can use the `flake8` tool. It is a Python code quality checker that includes, among other things, a PEP 8 compliance check.

In our terminal, we run the command `flake8`, followed by the name of the file we wish to check. For example:

```bash
flake8 demo.py
```

If our `demo.py` file contains PEP 8 standard violations, `flake8` will display them in the console. This is an excellent way for us to ensure our code is clean, readable, and adheres to best practices in the Python community.

It is important to note that `flake8` does not fix errors for us; it simply reports their presence. It is up to us to correct these issues in our code.

## 27.3 Interactive Debugging

Interactive debugging, also known as step-by-step debugging or interactive debugging, is a technique used to identify and resolve issues in code by running the program step by step and inspecting variable values at different execution points. Python provides several tools for interactive debugging, with the most commonly used being `pdb` (Python Debugger) and the built-in features of popular integrated development environments (IDEs) such as PyCharm, [[Visual studio code]], and Jupyter Notebook.

Here's how to use `pdb`, Python's built-in interactive debugger:

1. Import the `pdb` module into our Python code:
```python
import pdb
```

2. Add a breakpoint at the location where we wish to start debugging:
```python
pdb.set_trace()
```
This places a breakpoint in our code, meaning execution will stop at that point.

3. Run our program. When execution reaches the breakpoint, the `pdb` debugger will activate, and we can begin inspecting the code.

4. Use debugger commands to navigate and inspect the code:
   - `n`: Executes the current line and moves to the next.
   - `s`: Steps into a function (if the current line is a function call).
   - `q`: Quits the debugger.
   - `p <variable>`: Displays the value of a variable.
   - `l`: Shows the code around the current line.
   - `c`: Continues running the program until the next breakpoint or the end.

5. Use these commands to explore the state of our program and understand the issues and errors.

IDEs often provide more advanced debugging features, such as graphical breakpoints, variable inspection, call stack tracking, and more. These features streamline the debugging process by offering a user-friendly interface and visual tools to examine and trace code execution.

Whether we use `pdb` or the built-in features of an IDE, line-by-line debugging is a valuable tool for understanding and resolving issues in our Python code. It allows us to step through our program's execution and identify errors, bugs, or unexpected behavior.

# 28. Resources

Here is a list of online resources to help deepen your Python skills:

1. [Python.org](https://docs.python.org/3/tutorial/index.html): The official Python tutorial on their website is an excellent starting point.

2. [Codecademy](https://www.codecademy.com/learn/learn-python-3): They offer an interactive Python course ideal for beginners.

3. [Real Python](https://realpython.com/): Numerous articles, tutorials, and videos on specific Python topics.

4. [Coursera](https://www.coursera.org/courses?query=python): Online courses offered by renowned universities and research institutions.

5. [Geeks for Geeks Python](https://www.geeksforgeeks.org/python-programming-language/): Tutorials on specific Python concepts, along with programming exercises.

6. [Learn Python the Hard Way](https://learnpythonthehardway.org/): An interactive e-book that guides you through coding exercises.

7. [Project Euler](https://projecteuler.net/): A collection of mathematical programming problems that can be solved in any language but are useful for practicing Python.

8. [HackerRank Python](https://www.hackerrank.com/domains/tutorials/10-days-of-python): An excellent place to practice problem-solving with Python.

9. [LeetCode](https://leetcode.com/): A platform for technical interview preparation where you can practice Python questions.

10. [edX](https://www.edx.org/learn/python): Free online courses offered by universities worldwide.

It's best to start with resources suited to your current level and gradually add more challenging material as you progress.

Synthesis exercise on strings, `str.find`, bytes, and a bit of information theory: [[Algorithme de compression basé sur PI]].
