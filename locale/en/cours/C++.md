---
schema_version: 1
uid: 01M02EX5AV19FXYY8H85ZH377B
titre: C++
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- programmation
- cpp
- conception-orientee-objet
resume: 'Comprehensive modern C++ course: fundamentals, RAII, STL, templates, concurrency, C++20/C++23, preview of C++26, CMake, tests, memory safety, and projects.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-24
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AV43KMZP49615V34WC
empreinte_source: bbff1318ab78081d927e2e29594a4eb4
---
# C++

> [!abstract] Objective
> Learn to write **modern, safe, testable, and maintainable C++ (C++20/C++23)**: master the core language and object-oriented programming, then let RAII, the standard library, and tooling (CMake, sanitizers, tests) handle resources and quality.

This course follows a progression from language fundamentals to modern software engineering:

1. History, tools, compilation, and program structure;
2. Types, variables, operators, control structures, functions, and fundamentals of modern C++;
3. Object-oriented programming;
4. Lifetime, ownership, RAII, pointers, and memory;
5. Standard library, containers, strings, and files;
6. Templates, exceptions, concurrency, and features of C++20/C++23;
7. Projects and practical exercises;
8. Best practices, toolchain, testing, and resources.

By the end of the course, the goal is not merely to write syntactically valid C++, but to write **modern, safe, testable, and maintainable C++**, minimizing explicit use of `new`/`delete` and letting standard library abstractions manage resources as much as possible.

> [!important]
> Historical examples using raw pointers, `new`, `delete`, or `using namespace std;` remain useful for understanding the language and reading existing code. They do not represent the recommended form for a new project; sections 2.5 and 3.5 present the idioms expected today.

See also: [[Histoire des langages de programmation]], [[Principes SOLID en COO]], [[Design patterns]], [[Visual studio code]], [[git]].

# Table of Contents

1. Introduction to C++: history, environment, compilation, and program structure
2. Language fundamentals: types, operators, control structures, functions, modern C++ essentials
3. Object-oriented programming: classes, encapsulation, inheritance, polymorphism, modern classes
4. Memory management: dynamic allocation, pointers and references, RAII, leaks
5. Standard library: STL, containers, iterators and algorithms, strings and files, container selection
6. Advanced development: templates, exceptions, namespaces, concurrency, C++20/C++23, preview of C++26, quality and performance
7. Projects and practical exercises
8. Best practices, toolchain, resources, and checklist

# 1. Introduction to C++

## 1.1. C++ Overview: History and Applications

### 1.1.1. History of C++

C++ is a high-level programming language developed by Bjarne Stroustrup in the early 1980s at AT&T Bell Laboratories. It was designed as an extension of the C language, aiming to add object-oriented features while maintaining C's efficiency and flexibility. The first official version of C++ appeared in 1983, and the language has since undergone numerous evolutions and standardizations.

In 1998, the first ISO/IEC standard for C++ was published as C++98. This was followed by C++03, C++11, C++14, C++17, C++20, and C++23. C++23 was finalized in 2023 and published by ISO in 2024 (ISO/IEC 14882:2024). The WG21 committee completed technical work on **C++26** on March 28, 2026; the text was recorded as a *Draft International Standard* in June 2026, with official ISO publication expected by year-end. As of the course update date (August 2026), compilers already implement significant portions of C++26—GCC 16.1, for example, offers reflection (`-freflection`) and contracts (`-fcontracts`), though this support remains uneven and often labeled experimental.

For a new project, this course recommends:

- **C++23** when the target compilation chain implements the necessary features;
- **C++20** when broader compatibility is required;
- **C++26** only after precise verification of compiler and standard library support.

Modern C++ is not just "adding object-oriented programming to C." Since C++11, its idiomatic style relies heavily on **RAII**, the standard library, values and references, algorithms, templates, lambdas, concepts, ranges, and explicit ownership management.

### 1.1.2. Applications of C++

C++ is widely used across various industries due to its performance, flexibility, and ability to manage complex systems. Here are some major application domains:

#### 1.1.2.1. Operating Systems

C++ is often used for developing operating systems and system software due to its efficiency and fine-grained control over hardware resources. For example, a large portion of the Windows operating system is written in C++.

#### 1.1.2.2. Video Games

C++ is the preferred language in the video game industry. It enables the creation of high-performance game engines and the management of complex real-time graphics. Popular game engines like Unreal Engine and Unity are primarily developed in C++.

#### 1.1.2.3. Embedded Software

In embedded systems, where resources are limited and performance is critical, C++ is widely used. It allows the development of software for devices such as microcontrollers, industrial control systems, and medical devices.

#### 1.1.2.4. Banking and Financial Applications

Financial systems require high precision and performance to handle complex transactions. C++ is commonly used to develop trading software, risk management systems, and transaction processing platforms.

#### 1.1.2.5. Scientific and Engineering Applications

C++ is used in scientific and engineering fields for simulations, modeling, and intensive computations. For example, it is employed in numerical computation software, fluid simulation, and 3D modeling.

## 1.2. Setting Up the Development Environment

The examples in this course primarily target GNU/Linux. Ubuntu 24.04 LTS and Ubuntu 26.04 LTS provide suitable bases; commands are similar on Debian and its derivatives.

### 1.2.1. Installing a Minimal Compilation Chain

```bash
sudo apt update
sudo apt install build-essential gdb cmake ninja-build pkg-config
```

The `build-essential` package installs `g++`, `gcc`, and `make`, among other tools.

Let's verify the tools:

```bash
g++ --version
gdb --version
cmake --version
ninja --version
```

It is useful to have **more than one compiler** during development: different diagnostics can help detect more issues.

```bash
sudo apt install clang clangd clang-format clang-tidy
```

### 1.2.2. Explicitly Choosing the C++ Dialect

A compiler does not necessarily activate the desired standard by default: GCC 11 to 15 compile in `gnu++17`, GCC 16 in `gnu++20`, and the `gnu++` dialect enables non-standard extensions. For this course, we therefore explicitly specify the dialect:

```bash
g++ -std=c++23 main.cpp -o programme
```

To target C++20:

```bash
g++ -std=c++20 main.cpp -o programme
```

To experiment with C++26 using a recent GCC:

```bash
g++ -std=c++26 main.cpp -o programme
```

C++26 support is still considered **experimental**: a language feature may be implemented while the corresponding part of the standard library is not yet available.

### 1.2.3. Enabling Warnings

A compilation without warnings is a first level of quality control. During development:

```bash
g++ -std=c++23 \
    -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow \
    -g \
    main.cpp -o programme
```

Not all warnings are errors; they should be understood before deciding to ignore them.

### 1.2.4. Using Sanitizers in Development

Sanitizers help detect many errors that could otherwise result in silent undefined behavior.

```bash
g++ -std=c++23 \
    -Wall -Wextra -Wpedantic \
    -g -O1 \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    main.cpp -o programme

./programme
```

The two most useful sanitizers to start with are:

- **AddressSanitizer (ASan)**: buffer overflows, use-after-free, etc.;
- **UndefinedBehaviorSanitizer (UBSan)**: many undefined behaviors.

ThreadSanitizer (`-fsanitize=thread`) is useful for detecting data races, but it generally does not combine with AddressSanitizer in the same execution.

### 1.2.5. Visual Studio Code

The general configuration of VS Code is detailed in [[Visual studio code]]. For C++, the most useful extensions are:

- **C/C++** or **clangd** for code analysis;
- **CMake Tools** for CMake projects;
- optionally **clang-format** / **clang-tidy** depending on the chosen toolchain.

For a real project, it is preferable to let **CMake** describe the build rather than manually maintaining a different command in `tasks.json`, the IDE, CI, and documentation.

### 1.2.6. First Project with CMake

Minimal directory structure:

```text
bonjour/
├── CMakeLists.txt
└── src/
    └── main.cpp
```

`src/main.cpp`:

```cpp
#include <iostream>

int main() {
    std::cout << "Bonjour C++ !\n";
}
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.25)
project(BonjourCpp LANGUAGES CXX)

add_executable(bonjour src/main.cpp)
target_compile_features(bonjour PRIVATE cxx_std_23)

if (CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(bonjour PRIVATE -Wall -Wextra -Wpedantic)
endif()
```

Configuration and compilation:

```bash
cmake -S . -B build -G Ninja
cmake --build build
./build/bonjour
```

The **target-based** approach (`target_compile_features`, `target_link_libraries`, etc.) is preferable to globally modifying variables such as `CMAKE_CXX_FLAGS`.

### 1.2.7. Recommended Project Organization

```text
mon-projet/
├── CMakeLists.txt
├── cmake/
├── include/
│   └── monprojet/
├── src/
├── tests/
├── apps/
├── README.md
└── .clang-format
```

The files generated by CMake remain in `build/`, which is generally not meant to be versioned.

## 1.3. C++ Program Structure

The structure of a C++ program follows a specific organization that allows the compiler to understand and execute the instructions provided by the developer. A typical C++ program consists of several key elements, including preprocessor directives, function declarations, the main function (`main`), and optionally class definitions and external libraries.

### 1.3.1. Preprocessor Directives

Preprocessor directives are instructions that begin with the `#` symbol and are processed by the preprocessor before the program is compiled. The most commonly used directives are `#include` and `#define`.

#### 1.3.1.1. `#include`

The `#include` directive is used to include header files that contain function, class, and constant declarations. For example:

```cpp
#include <iostream>
```

This line includes the header file `iostream`, which allows the use of standard input and output functions such as `std::cout` and `std::cin`.

#### 1.3.1.2. `#define`

The `#define` directive allows defining macros, which are code fragments that can be reused in the program. For example:

```cpp
#define PI 3.14159
```

This line defines a constant named `PI` with the value `3.14159`.

> [!tip]
> In modern C++, constants are declared using `constexpr` rather than macros: `constexpr double pi = 3.14159;`, or `std::numbers::pi` since C++20 (`<numbers>`). A typed constant respects scopes and namespaces, appears in the debugger, and avoids the pitfalls of textual substitution in macros (see section 2.5.7). `#define` remains useful for conditional compilation (`#if`, `#ifdef`) and *feature-test macros*.

### 1.3.2. Namespaces

In C++, namespaces are used to organize code and avoid name conflicts. The most common is the `std` namespace, which contains all the standard library features of C++. For example:

```cpp
using namespace std;
```

This line allows the use of elements from the `std` namespace without having to prefix them each time.

> [!warning]
> `using namespace std;` is convenient for a small educational example, but it is discouraged in the global scope of a real program and particularly in a header file. Prefer `std::cout`, `std::string`, etc., or targeted `using std::cout;` declarations within a local scope.

### 1.3.3. The `main` function

The `main` function is the entry point of any C++ program. It typically has the following form:

```cpp
int main() {
    // code du programme
    return 0;
}
```

#### 1.3.3.1. Structure of the `main` function

- **Return type**: The `main` function returns an integer (`int`), which is used to indicate success or failure of the program's execution.
- **Function body**: The program code is written inside the curly braces `{}`.
- **`return` statement**: The `return 0;` statement indicates that the program has terminated successfully.

### 1.3.4. Statements and declarations

Inside the `main` function, we can write statements and declarations that define the program's behavior. For example:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Bonjour, le monde!" << endl;
    return 0;
}
```

#### 1.3.4.1. Variable declaration

Variables must be declared before they are used. For example:

```cpp
int age = 25;
double taille = 1.75;
```

### 1.3.5. Functions and classes

In addition to the `main` function, a C++ program can contain other functions and class definitions to organize code in a modular and reusable way.

#### 1.3.5.1. Function declaration and definition

A function is declared by specifying its return type, name, and parameters. For example:

```cpp
int addition(int a, int b) {
    return a + b;
}
```

#### 1.3.5.2. Class declaration and definition

Classes allow creating objects that encapsulate data and behavior. For example:

```cpp
class Personne {
public:
    string nom;
    int age;

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

### 1.3.6. Complete example

Here is a complete example of a C++ program illustrating the elements mentioned:

```cpp
#include <iostream>
using namespace std;

#define PI 3.14159

int addition(int a, int b) {
    return a + b;
}

class Personne {
public:
    string nom;
    int age;

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};

int main() {
    cout << "Valeur de PI : " << PI << endl;

    int resultat = addition(5, 3);
    cout << "5 + 3 = " << resultat << endl;

    Personne p;
    p.nom = "Alice";
    p.age = 30;
    p.sePresenter();

    return 0;
}
```

## 1.4. Compiling and running a simple program

To understand the C++ development process, it is essential to master compiling and running a simple program. This section describes the steps required to write, compile, and run a C++ program using the Ubuntu environment and the Visual Studio Code (VS Code) editor.

### 1.4.1. Writing a simple program

Let's start by writing a simple C++ program that displays a message on the screen. We'll use VS Code for this task.

#### 1.4.1.1. Creating the source file

Open VS Code and create a new file named `bonjour.cpp`. This file will contain our source code.

#### 1.4.1.2. Writing the code

In the `bonjour.cpp` file, write the following code:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Bonjour, le monde!" << endl;
    return 0;
}
```

This program uses the `iostream` library to display the message "Bonjour, le monde!" on the screen. The `main` function is the program's entry point, and `cout` is the standard output object.

### 1.4.2. Compiling the program

Once the code is written, we need to compile it to obtain an executable file. On Ubuntu, we use the g++ compiler for this task.

#### 1.4.2.1. Compiling with g++

Open a terminal and navigate to the directory containing our `bonjour.cpp` file. Use the following command to compile the program:

```bash
g++ -std=c++23 -Wall -Wextra -Wpedantic bonjour.cpp -o bonjour
```

This command invokes g++ to compile `bonjour.cpp` and generates an executable named `bonjour`. Here is an explanation of the options used:

- `g++`: the GNU C++ compiler;
- `-std=c++23`: selects the language dialect;
- `-Wall -Wextra -Wpedantic`: enables a useful set of warnings;
- `bonjour.cpp`: the source file to compile;
- `-o bonjour`: specifies the name of the generated executable file.

#### 1.4.2.2. Verifying the compilation

If the compilation succeeds, g++ produces no output and returns to the command prompt. If there are syntax errors or other errors in the code, they will be displayed in the terminal.

### 1.4.3. Running the program

After compilation, we can run the generated executable file.

#### 1.4.3.1. Running from the Terminal

In the terminal, let's run the program using the following command:

```bash
./bonjour
```

This command launches the `bonjour` program, and the message "Bonjour, le monde!" should appear on the screen.

### 1.4.4. Compilation and Execution with Visual Studio Code

For a standalone file, VS Code can directly run a compilation command. For a real project, it's preferable to use the same **CMake** configuration in the terminal, editor, and CI.

With the **CMake Tools** extension:

1. Open the folder containing `CMakeLists.txt`;
2. Select a kit/compiler if necessary;
3. Run `CMake: Configure`;
4. Run `CMake: Build`;
5. Use `Run and Debug` to debug the selected target.

This approach avoids duplicating compiler options across multiple `tasks.json` files and reduces discrepancies between local builds and automated builds.

For details on profiles, tasks, debugging, and remote environments, see [[Visual studio code]].

# 2. Language Fundamentals

## 2.1. Data Types and Variables

In C++, data types and variables are fundamental concepts that allow storing and manipulating data. This section explains the different data types available in C++, declaring and initializing variables, as well as the basic rules for their usage.

### 2.1.1. Primitive Data Types

Primitive data types in C++ are the basic built-in types of the language. They include numeric types, characters, and booleans.

#### 2.1.1.1. Numeric Types

Numeric types are used to represent numbers. They are divided into two categories: integers and floating-point numbers.

- **Integers**: Used to represent whole numbers (without a decimal part). They can be signed (positive and negative) or unsigned (only positive).

  | Type             | Size      | Possible Values                       |
  |------------------|-----------|---------------------------------------|
  | `short`          | 2 bytes   | -32,768 to 32,767                     |
  | `int`            | 4 bytes   | -2,147,483,648 to 2,147,483,647       |
  | `long`           | 8 bytes   | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
  | `unsigned short` | 2 bytes   | 0 to 65,535                           |
  | `unsigned int`   | 4 bytes   | 0 to 4,294,967,295                    |
  | `unsigned long`  | 8 bytes   | 0 to 18,446,744,073,709,551,615       |

- **Floating-Point Numbers**: Used to represent numbers with a decimal part.

  | Type           | Size      | Precision                             |
  |----------------|-----------|---------------------------------------|
  | `float`        | 4 bytes   | Approximately 7 significant digits    |
  | `double`       | 8 bytes   | Approximately 15 significant digits   |
  | `long double`  | 16 bytes  | Approximately 18 significant digits   |

#### 2.1.1.2. Characters

The `char` type is used to represent individual characters. Typically, a `char` occupies 1 byte and can represent values from -128 to 127 (signed) or 0 to 255 (unsigned).

```cpp
char lettre = 'A';
```

#### 2.1.1.3. Booleans

The `bool` type represents boolean values, i.e., `true` or `false`.

```cpp
bool estVrai = true;
bool estFaux = false;
```

### 2.1.2. Derived Data Types

In addition to primitive types, C++ allows creating derived data types such as arrays, pointers, and references.

#### 2.1.2.1. Arrays

An array is a collection of variables of the same type stored sequentially. For example:

```cpp
int nombres[5] = {1, 2, 3, 4, 5};
```

In modern C++, it's preferable to use `std::array<int, 5>` (fixed size) or `std::vector<int>` (dynamic size) instead of C-style arrays, which do not know their size and degrade into simple pointers as soon as they are passed to a function (see section 2.5.5).

#### 2.1.2.2. Pointers

A pointer is a variable that stores the memory address of another variable. For example:

```cpp
int a = 10;
int* pointeurA = &a;
```

#### 2.1.2.3. References

A reference is an alias for an existing variable. Once initialized, it cannot be changed to refer to another variable. For example:

```cpp
int b = 20;
int& refB = b;
```

### 2.1.3. Variables: Declaration and Initialization

A variable must be declared before it is used. The declaration of a variable informs the compiler of the data type and name of the variable.

#### 2.1.3.1. Variable Declaration

The syntax for declaring a variable is as follows:

```cpp
type nomDeVariable;
```

For example:

```cpp
int age;
float taille;
```

#### 2.1.3.2. Variable Initialization

Variable initialization consists of assigning a value to a variable at the time of its declaration. For example:

```cpp
int age = 25;
float taille = 1.75;
```

It is also possible to initialize variables using an initializer list (C++11 and later versions):

```cpp
int age {25};
float taille {1.75};
```

### 2.1.4. Variable Scope and Lifetime

The scope of a variable is the region of code in which it is visible and can be used. The lifetime of a variable is the period during which it exists in memory.

#### 2.1.4.1. Variable Scope

- **Local variables**: Declared inside a function or block, they are accessible only within that function or block.
  
  ```cpp
  void fonction() {
      int x = 10; // x est une variable locale
  }
  ```

- **Global variables**: Declared outside all functions, they are accessible throughout the source file.

  ```cpp
  int x = 10; // x est une variable globale

  void fonction() {
      // x est accessible ici
  }
  ```

#### 2.1.4.2. Variable Lifetime

- **Automatic (default)**: Local variables have automatic lifetime, meaning they are created upon entry to the block in which they are declared and destroyed upon exit from that block.
- **Static**: Variables declared with the `static` keyword have an extended lifetime, existing throughout the entire execution of the program.

  ```cpp
  void fonction() {
      static int compteur = 0; // compteur est statique
      compteur++;
      cout << compteur << endl;
  }
  ```

## 2.2. Basic Operators

Operators in C++ are symbols that allow performing operations on variables and values. They are essential for writing arithmetic, logical, and data manipulation expressions. This section presents the main basic operators in C++ and their usage.

### 2.2.1. Arithmetic Operators

Arithmetic operators are used to perform basic mathematical operations such as addition, subtraction, multiplication, division, and modulo.

| Operator | Description          | Example          |
|----------|----------------------|------------------|
| `+`      | Addition             | `a + b`          |
| `-`      | Subtraction          | `a - b`          |
| `*`      | Multiplication       | `a * b`          |
| `/`      | Division             | `a / b`          |
| `%`      | Modulo (remainder)   | `a % b`          |

#### Usage Examples

```cpp
int a = 10;
int b = 3;
int somme = a + b;       // somme vaut 13
int difference = a - b;  // difference vaut 7
int produit = a * b;     // produit vaut 30
int quotient = a / b;    // quotient vaut 3
int reste = a % b;       // reste vaut 1
```

### 2.2.2. Comparison Operators

Comparison operators are used to compare two values. They return a boolean value (`true` or `false`).

| Operator | Description                    | Example       |
|----------|--------------------------------|---------------|
| `==`     | Equal to                       | `a == b`      |
| `!=`     | Not equal to                   | `a != b`      |
| `<`      | Less than                      | `a < b`       |
| `>`      | Greater than                   | `a > b`       |
| `<=`     | Less than or equal to          | `a <= b`      |
| `>=`     | Greater than or equal to       | `a >= b`      |

#### Usage Examples

```cpp
int a = 10;
int b = 3;
bool estEgal = (a == b);     // estEgal vaut false
bool estDifferent = (a != b); // estDifferent vaut true
bool estInferieur = (a < b); // estInferieur vaut false
bool estSuperieur = (a > b); // estSuperieur vaut true
bool estInferieurOuEgal = (a <= b); // estInferieurOuEgal vaut false
bool estSuperieurOuEgal = (a >= b); // estSuperieurOuEgal vaut true
```

### 2.2.3. Logical Operators

Logical operators are used to combine boolean expressions. They allow creating more complex conditions.

| Operator | Description                    | Example         |
|----------|--------------------------------|-----------------|
| `&&`     | Logical AND                    | `a && b`        |
| `||`     | Logical OR                     | `a || b`        |
| `!`      | Logical NOT                    | `!a`            |

#### Usage Examples

```cpp
bool a = true;
bool b = false;
bool resultatEt = a && b;    // resultatEt vaut false
bool resultatOu = a || b;    // resultatOu vaut true
bool resultatNon = !a;       // resultatNon vaut false
```

### 2.2.4. Assignment Operators

Assignment operators are used to assign values to variables. The basic assignment operator is `=`, but there are also compound assignment operators that allow performing an operation and assigning the result in a single step.

| Operator | Description                    | Example         |
|----------|--------------------------------|-----------------|
| `=`      | Assignment                     | `a = b`         |
| `+=`     | Addition followed by assignment| `a += b`        |
| `-=`     | Subtraction followed by assignment| `a -= b`        |
| `*=`     | Multiplication followed by assignment| `a *= b`        |
| `/=`     | Division followed by assignment| `a /= b`        |
| `%=`     | Modulo followed by assignment  | `a %= b`        |

#### Usage Examples

```cpp
int a = 10;
int b = 3;
a += b;  // a vaut 13
a -= b;  // a vaut 10
a *= b;  // a vaut 30
a /= b;  // a vaut 10
a %= b;  // a vaut 1
```

### 2.2.5. Increment and Decrement Operators

Increment and decrement operators are used to increase or decrease the value of a variable by 1.

| Operator | Description          | Example | Equivalent     |
|----------|----------------------|---------|----------------|
| `++`     | Increment            | `a++`   | `a = a + 1`    |
| `--`     | Decrement            | `a--`   | `a = a - 1`    |

There is a difference between the prefix and postfix forms of these operators:

- **Prefix** (`++a` or `--a`): The value is modified before being used in the expression.
- **Postfix** (`a++` or `a--`): The value is used in the expression before being modified.

#### Usage Examples

```cpp
int a = 10;
int b = ++a; // a vaut 11, b vaut 11
int c = a--; // a vaut 10, c vaut 11
```

## 2.3. Control Structures: Conditions and Loops

Control structures are fundamental elements in programming that allow directing the flow of execution based on specific conditions. In C++, the main control structures include conditions and loops. This section details their syntax and usage.

### 2.3.1. Conditions

Conditional structures allow executing code blocks only when certain conditions are met. The main conditional structures in C++ are `if`, `else if`, `else`, and `switch`.

#### 2.3.1.1. if, else if, and else

The `if` structure allows executing a code block if a condition is true. The `else if` and `else` structures allow handling multiple alternative conditions.

**Syntax:**

```cpp
if (condition) {
    // code à exécuter si la condition est vraie
} else if (autre_condition) {
    // code à exécuter si autre_condition est vraie
} else {
    // code à exécuter si aucune des conditions précédentes n'est vraie
}
```

**Example:**

```cpp
int age = 20;

if (age < 18) {
    cout << "Vous êtes mineur." << endl;
} else if (age == 18) {
    cout << "Vous venez d'avoir 18 ans." << endl;
} else {
    cout << "Vous êtes majeur." << endl;
}
```

#### 2.3.1.2. switch

The `switch` structure allows selecting among multiple code blocks to execute based on the value of an expression.

**Syntax:**

```cpp
switch (expression) {
    case valeur1:
        // code à exécuter si expression == valeur1
        break;
    case valeur2:
        // code à exécuter si expression == valeur2
        break;
    // ...
    default:
        // code à exécuter si aucune des valeurs précédentes ne correspond
}
```

**Example:**

```cpp
int jour = 3;

switch (jour) {
    case 1:
        cout << "Lundi" << endl;
        break;
    case 2:
        cout << "Mardi" << endl;
        break;
    case 3:
        cout << "Mercredi" << endl;
        break;
    default:
        cout << "Jour inconnu" << endl;
}
```

### 2.3.2. Loops

Loops allow executing a code block multiple times based on a condition. The main loops in C++ are `for`, `while`, and `do-while`.

#### 2.3.2.1. for

The `for` loop is used to iterate over a sequence of instructions a specific number of times.

**Syntax:**

```cpp
for (initialisation; condition; incrément) {
    // code à exécuter à chaque itération
}
```

**Example:**

```cpp
for (int i = 0; i < 5; i++) {
    cout << "i vaut " << i << endl;
}
```

#### 2.3.2.2. while

The `while` loop executes a code block as long as a condition is true.

**Syntax:**

```cpp
while (condition) {
    // code à exécuter tant que la condition est vraie
}
```

**Example:**

```cpp
int i = 0;

while (i < 5) {
    cout << "i vaut " << i << endl;
    i++;
}
```

#### 2.3.2.3. do-while

The `do-while` loop is similar to the `while` loop, but it guarantees that the code block is executed at least once before the condition is tested.

**Syntax:**

```cpp
do {
    // code à exécuter
} while (condition);
```

**Example:**

```cpp
int i = 0;

do {
    cout << "i vaut " << i << endl;
    i++;
} while (i < 5);
```

### 2.3.3. Using break and continue

The `break` and `continue` statements are used to control the flow of loops.

#### 2.3.3.1. break

The instruction `break` allows exiting a loop or a `switch` statement prematurely.

**Example:**

```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }
    cout << "i vaut " << i << endl;
}
```

#### 2.3.3.2. continue

The `continue` statement allows skipping to the next iteration of the loop, bypassing the remaining code for the current iteration.

**Example:**

```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        continue;
    }
    cout << "i vaut " << i << endl;
}
```

## 2.4. Functions: Declaration, Definition, and Invocation

Functions in C++ are reusable code blocks that perform specific tasks. They facilitate code structuring, readability, and maintenance. This section explains how to declare, define, and invoke functions in C++.

### 2.4.1. Function Declaration

A function declaration informs the compiler of the function's existence and its prototype, i.e., its return type and parameters. Function declarations are typically placed in header files (.h) or at the beginning of source files (.cpp).

**Syntax:**

```cpp
type_de_retour nom_de_fonction(liste_de_paramètres);
```

**Example:**

```cpp
int addition(int a, int b);
void afficherMessage();
```

### 2.4.2. Function Definition

A function definition provides the function body, i.e., the code executed when the function is called. Function definitions are typically placed in source files (.cpp).

**Syntax:**

```cpp
type_de_retour nom_de_fonction(liste_de_paramètres) {
    // corps de la fonction
}
```

**Example:**

```cpp
int addition(int a, int b) {
    return a + b;
}

void afficherMessage() {
    cout << "Bonjour, le monde!" << endl;
}
```

### 2.4.3. Function Invocation

Invoking a function executes the code defined within that function. To call a function, simply use its name followed by parentheses containing the required arguments.

**Syntax:**

```cpp
nom_de_fonction(arguments);
```

**Example:**

```cpp
int resultat = addition(5, 3);
afficherMessage();
```

### 2.4.4. Functions with Parameters

Function parameters allow passing values to the function for use in its processing. Parameters are specified in the parameter list during both the function declaration and definition.

**Example:**

```cpp
int multiplier(int a, int b) {
    return a * b;
}

int resultat = multiplier(4, 5); // résultat vaut 20
```

### 2.4.5. Functions without Parameters

A function may not require any parameters. In this case, the parentheses are left empty.

**Example:**

```cpp
void direBonjour() {
    cout << "Bonjour!" << endl;
}

direBonjour();
```

### 2.4.6. Functions with Return Values

A function can return a value using the `return` statement. The return value type must match the return type specified in the function declaration.

**Example:**

```cpp
double calculerMoyenne(double note1, double note2) {
    return (note1 + note2) / 2;
}

double moyenne = calculerMoyenne(15.5, 18.0); // moyenne vaut 16.75
```

### 2.4.7. Void Functions

Functions that do not return any value use the `void` return type.

**Example:**

```cpp
void afficherBienvenue() {
    cout << "Bienvenue dans notre programme!" << endl;
}

afficherBienvenue();
```

### 2.4.8. Function Overloading

Function overloading allows defining multiple functions with the same name but different parameter lists. The compiler determines which function to call based on the provided arguments.

**Example:**

```cpp
int addition(int a, int b) {
    return a + b;
}

double addition(double a, double b) {
    return a + b;
}

int resultatInt = addition(2, 3);    // Appelle la version int de addition
double resultatDouble = addition(2.5, 3.5); // Appelle la version double de addition
```

### 2.4.9. Recursive Functions

A recursive function is one that calls itself. Recursion is useful for solving problems that can be divided into smaller subproblems of the same nature.

**Example:**

```cpp
int factorielle(int n) {
    if (n <= 1) {
        return 1;
    } else {
        return n * factorielle(n - 1);
    }
}

int resultat = factorielle(5); // résultat vaut 120
```

## 2.5. Fundamentals of Modern C++

The previous sections presented the core of the language as it existed since C++98. Since C++11, a set of keywords and idioms has become the foundation of all current C++ code. The rest of the course uses these without re-explaining them; this section groups them together.

### 2.5.1. Type Deduction with `auto`

`auto` instructs the compiler to deduce the type of a variable from its initializer. It avoids repeating long type names (iterators, lambdas, standard library return types) and makes the code more robust to type changes.

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

int main() {
    auto entier = 42;                 // int
    auto reel = 3.14;                 // double
    auto texte = std::string{"Ada"};  // std::string

    std::map<std::string, std::vector<int>> notes{{"Ada", {18, 20}}};
    auto it = notes.find("Ada");      // std::map<std::string, std::vector<int>>::iterator

    const auto& premiere = it->second.front();   // référence constante, sans copie
    std::cout << entier << ' ' << reel << ' ' << texte << ' ' << premiere << '\n';
}
```

Practical rules:

- `auto` alone deduces a **value**, i.e., a copy: use `auto&` or `const auto&` to obtain a reference;
- `auto` discards the `const` and reference from the initializer; `decltype(auto)` preserves them;
- keep an explicit type when it carries important information (`double moyenne = total / n;` avoids unexpected integer division).

### 2.5.2. Brace Initialization

C++11 generalizes brace initialization (*uniform initialization*). It rejects narrowing conversions and `{}` provides a well-defined default value:

```cpp
#include <vector>

int main() {
    int a{42};                    // OK
    int b{};                      // 0 : initialisation de valeur, jamais indéterminée
    double d{3.5};
    // int c{3.5};                // erreur de compilation : conversion rétrécissante
    std::vector<int> v{1, 2, 3};  // liste d'initialisation : trois éléments 1, 2, 3
    std::vector<int> w(3, 7);     // parenthèses : trois éléments valant 7
    return a + b + static_cast<int>(d) + static_cast<int>(v.size() + w.size());
}
```

> [!warning]
> A local variable of fundamental type declared without an initializer (`int n;`) contains an indeterminate value; reading it is undefined behavior (C++26 reclassifies this case as "erroneous behavior," which is diagnosable but still to be avoided). Always initialize: `int n{};`.

### 2.5.3. `nullptr`

`nullptr` replaces `NULL` and `0` to denote a null pointer. Its type, `std::nullptr_t`, does not convert to an integer, eliminating ambiguity in overload resolution.

```cpp
void f(int);
void f(const char*);

void exemple() {
    int* p = nullptr;
    f(nullptr);   // appelle f(const char*) ; f(0) appellerait f(int)
    f(p != nullptr);
}
```

### 2.5.4. Strongly typed enumerations: `enum class`

```cpp
#include <cstdint>

enum class Couleur { rouge, vert, bleu };
enum class Feu : std::uint8_t { rouge, orange, vert };   // type sous-jacent explicite

int code(Couleur c) {
    switch (c) {                       // -Wall signale les cas oubliés
    case Couleur::rouge: return 1;
    case Couleur::vert:  return 2;
    case Couleur::bleu:  return 3;
    }
    return 0;
}

int main() {
    Couleur c = Couleur::vert;
    // int n = c;                      // erreur : pas de conversion implicite vers int
    int n = static_cast<int>(c);
    return code(c) + n + static_cast<int>(Feu::orange);
}
```

Unlike traditional `enum`, enumerators are **scoped** (`Couleur::vert`), do not pollute the enclosing scope, do not implicitly convert to integers, and can specify their underlying type.

### 2.5.5. `std::array`, `std::vector`, and range-based `for` loop

A C array (`int t[5]`) decays to a pointer as soon as it is passed to a function, does not know its size, and cannot be copied. Modern C++ prefers `std::array` (fixed size known at compile time, no allocation) and `std::vector` (dynamic size).

```cpp
#include <array>
#include <iostream>
#include <vector>

int main() {
    std::array<int, 3> fixe{1, 2, 3};
    std::vector<int> dynamique{4, 5, 6};
    dynamique.push_back(7);

    for (int x : fixe) {               // copie chaque élément (fine pour un int)
        std::cout << x << ' ';
    }
    for (const auto& x : dynamique) {  // sans copie, sans modification
        std::cout << x << ' ';
    }
    for (auto& x : dynamique) {        // modification en place
        x *= 2;
    }
    std::cout << '\n' << fixe.size() << ' ' << dynamique.size() << '\n';
}
```

The range-based `for` loop (*range-based for*, C++11) iterates over any object exposing `begin()` and `end()`: standard containers, C arrays, strings, and `ranges` views. It eliminates index errors and expresses intent clearly.

> [!warning]
> Never add or remove elements from a container while iterating over it with a range-based loop: iterators may become invalidated (see section 5.5.3).

### 2.5.6. Fixed-size integer types and `std::size_t`

`int`, `long`... have no guaranteed size by the standard. When size matters (network protocols, binary files, hardware registers), use the aliases from `<cstdint>`:

```cpp
#include <cstddef>
#include <cstdint>
#include <vector>

int main() {
    std::uint8_t  octet{0xFF};
    std::int32_t  entier32{-1};
    std::uint64_t compteur{};

    std::vector<int> v(10);
    std::size_t taille = v.size();     // type non signé retourné par sizeof et size()
    for (std::size_t i = 0; i < taille; ++i) {
        v[i] = static_cast<int>(i);
    }
    return octet + entier32 + static_cast<int>(compteur) + v.back();
}
```

`std::size_t` is the type for sizes and indices in the standard library. Comparing a signed integer with an unsigned integer produces a warning (`-Wsign-compare`) and common bugs (`-1 < v.size()` is false); C++20 provides `std::ssize()` and the functions `std::cmp_less`, `std::cmp_equal`... from `<utility>` for correct comparisons.

### 2.5.7. Compile-time computation: `constexpr`, `consteval`, and `static_assert`

```cpp
#include <numbers>

constexpr double pi = std::numbers::pi;          // constante évaluée à la compilation

constexpr int carre(int x) { return x * x; }      // utilisable à la compilation comme à l'exécution

consteval int cube(int x) { return x * x * x; }   // C++20 : uniquement à la compilation

static_assert(carre(12) == 144, "carre est incorrecte");
static_assert(cube(3) == 27);
static_assert(sizeof(int) >= 4, "int de moins de 32 bits non pris en charge");

int main() {
    int n = 7;
    return carre(n) > pi ? 0 : 1;                  // appel à l'exécution
}
```

`constexpr` replaces `#define` macros for constants: the constant is typed, respects scopes and namespaces, and appears in the debugger. `static_assert` checks an invariant at compile time.

### 2.5.8. Structured bindings and `if` with initialization (C++17)

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<std::string, int> ages{{"Ada", 36}, {"Linus", 56}};

    for (const auto& [nom, age] : ages) {                // liaison structurée sur la paire clé/valeur
        std::cout << nom << " : " << age << '\n';
    }

    if (auto it = ages.find("Ada"); it != ages.end()) {  // if avec initialisation
        std::cout << it->second << '\n';
    }

    auto [position, insere] = ages.insert({"Grace", 85});
    std::cout << std::boolalpha << insere << ' ' << position->first << '\n';
}
```

Structured bindings decompose a pair, tuple, array, or simple struct into named variables. The `if` (and `switch`) statement with initialization limits the scope of a variable to the conditional block.

### 2.5.9. Useful attributes

```cpp
[[nodiscard]] int lire_configuration();       // avertit si le résultat est ignoré

void traiter(int code, [[maybe_unused]] int niveau_debug) {
    switch (code) {
    case 1:
        // préparation
        [[fallthrough]];                      // chute volontaire vers le cas suivant
    case 2:
        // exécution
        break;
    default:
        break;
    }
}
```

`[[nodiscard]]` (C++17) is recommended for any function where ignoring the result is almost always an error: error codes, `std::expected`, pure functions like `empty()`. `[[fallthrough]]` documents a deliberate fallthrough in a `switch` and silences `-Wimplicit-fallthrough`.

### 2.5.10. Passing Parameters: Value, Reference, Constant Reference

| Situation | Recommended Signature |
|---|---|
| Cheap, small type to copy (`int`, `double`, pointer, `std::string_view`) | Pass by value: `int n` |
| Expensive-to-copy, read-only object | `const T&`: `const std::string& s` |
| Object the function must modify | `T&`: `std::vector<int>& v` |
| Object the function takes ownership of (stored as a member) | Pass by value then `std::move(s)` |
| Optional argument without ownership transfer | `std::optional<T>` or non-owning pointer |

These conventions follow the *C++ Core Guidelines* (rules F.15 to F.20). Returning by value is the norm: the compiler elides copies (RVO), and standard types move efficiently (section 6.5).

# 3. Object-Oriented Programming (OOP)

## 3.1. Basic OOP Concepts: Classes and Objects

Object-Oriented Programming (OOP) is a programming paradigm that organizes code into objects, each representing an instance of a class. A class is a template defining the properties (attributes) and behaviors (methods) of these objects. This model allows structuring code in a modular and reusable way. In this section, we detail the basic concepts of OOP in C++, particularly classes and objects.

### 3.1.1. Classes

A class is a data structure defining a set of properties and methods. Properties represent the object's data, while methods define the behaviors the object can perform.

#### 3.1.1.1. Class Declaration

A class is declared in C++ using the `class` keyword, followed by the class name and braces enclosing its members.

**Syntax:**

```cpp
class NomDeClasse {
public:
    // Propriétés (attributs)
    // Méthodes
};
```

**Example:**

```cpp
class Personne {
public:
    string nom;
    int age;

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

In this example, `Personne` is a class with two data members (`nom` and `age`) and a member function (`sePresenter`).

#### 3.1.1.2. Public and Private Members

Class members can be public (`public`) or private (`private`). Public members are accessible from outside the class, while private members are not.

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    void definirNom(string n) {
        nom = n;
    }

    void definirAge(int a) {
        age = a;
    }

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

In this example, `nom` and `age` are private and cannot be modified directly from outside the class. The methods `definirNom` and `definirAge` allow setting these attributes in a controlled manner.

### 3.1.2. Objects

An object is an instance of a class. It represents a specific entity with the properties and behaviors defined by its class.

#### 3.1.2.1. Object Creation

To create an object, we declare a variable of the class type and use the class constructor.

**Syntax:**

```cpp
NomDeClasse nomDeLObjet;
```

**Example:**

```cpp
Personne p1;
p1.definirNom("Alice");
p1.definirAge(30);
p1.sePresenter();
```

In this example, `p1` is an object of the `Personne` class. We use the class methods to set its properties, and the object can then call its `sePresenter` method.

### 3.1.3. Constructors and Destructors

Constructors and destructors are special class functions called when an object is created and destroyed.

#### 3.1.3.1. Constructor

The constructor initializes class objects. It has the same name as the class and returns no value.

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    Personne(string n, int a) {
        nom = n;
        age = a;
    }

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};

Personne p1("Alice", 30);
p1.sePresenter();
```

In this example, the constructor `Personne` initializes the properties `nom` and `age` when creating the object `p1`.

#### 3.1.3.2. Destructor

The destructor cleans up resources used by the object before its destruction. It has the same name as the class, prefixed with a tilde (`~`), and returns no value.

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    Personne(string n, int a) : nom(n), age(a) {}

    ~Personne() {
        cout << "Destruction de l'objet Personne." << endl;
    }

    void sePresenter() {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};

Personne p1("Alice", 30);
p1.sePresenter();
```

In this example, the destructor `~Personne` prints a message when destroying the object `p1`.

### 3.1.4. Methods

Methods are functions defined inside a class and operating on objects of that class.

#### 3.1.4.1. Class Methods

Class methods are defined within the class and can access its members.

**Example:**

```cpp
class CompteBancaire {
private:
    double solde;

public:
    CompteBancaire(double montantInitial) : solde(montantInitial) {}

    void deposer(double montant) {
        solde += montant;
    }

    void retirer(double montant) {
        if (montant <= solde) {
            solde -= montant;
        } else {
            cout << "Fonds insuffisants." << endl;
        }
    }

    void afficherSolde() {
        cout << "Solde: " << solde << " euros." << endl;
    }
};

CompteBancaire compte(100.0);
compte.deposer(50.0);
compte.retirer(30.0);
compte.afficherSolde();
```

In this example, the `CompteBancaire` class has methods for depositing and withdrawing money, as well as a method to display the current balance.

## 3.2. Encapsulation: Accessors and Mutators

Encapsulation is a fundamental principle of Object-Oriented Programming (OOP) that involves grouping data (attributes) and the methods that manipulate them into a single unit called a class. This principle allows for protecting data by controlling access to it and ensuring its integrity. To achieve this, accessors and mutators, also known as getters and setters, are used.

### 3.2.1. Accessors (Getters)

Accessors are methods that allow obtaining the value of private class attributes. They provide controlled access to data and are typically declared as public methods.

**Syntax:**

```cpp
type_de_retour getNomDeLAttribut() const;
```

The `const` keyword after the method declaration indicates that this method does not modify the object's state.

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    string getNom() const {
        return nom;
    }

    int getAge() const {
        return age;
    }
};
```

In this example, `getNom` and `getAge` are accessors that allow obtaining the values of the private attributes `nom` and `age`.

### 3.2.2. Mutators (Setters)

Mutators are methods that allow modifying the value of private class attributes. They provide a controlled way to change data and are also typically declared as public methods.

**Syntax:**

```cpp
void setNomDeLAttribut(type_de_l_attribut nouvelle_valeur);
```

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    void setNom(const string& nouveauNom) {
        nom = nouveauNom;
    }

    void setAge(int nouvelAge) {
        if (nouvelAge > 0) { // Validation de l'âge
            age = nouvelAge;
        }
    }
};
```

In this example, `setNom` and `setAge` are mutators that allow modifying the values of the private attributes `nom` and `age`. The `setAge` method includes validation to ensure the age is positive.

### 3.2.3. Benefits of Encapsulation

Encapsulation offers several important benefits:

- **Data protection**: By making attributes private and controlling access to these attributes through public methods, encapsulation protects data against unauthorized modifications.
- **Data validation**: Mutators allow adding checks and validations when modifying attributes, ensuring that data remains consistent and valid.
- **Modularity and maintainability**: Encapsulation allows modifying the internal implementation of a class without affecting the code that uses this class. This facilitates maintenance and evolution of the code.

### 3.2.4. Complete Example

Here is a complete example illustrating the use of accessors and mutators in a `Personne` class:

```cpp
#include <iostream>
using namespace std;

class Personne {
private:
    string nom;
    int age;

public:
    // Constructeur
    Personne(const string& nom, int age) {
        this->nom = nom;
        this->age = age;
    }

    // Accesseurs
    string getNom() const {
        return nom;
    }

    int getAge() const {
        return age;
    }

    // Mutateurs
    void setNom(const string& nouveauNom) {
        nom = nouveauNom;
    }

    void setAge(int nouvelAge) {
        if (nouvelAge > 0) {
            age = nouvelAge;
        }
    }

    // Méthode pour afficher les informations
    void sePresenter() const {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};

int main() {
    // Création d'un objet Personne
    Personne p("Alice", 30);

    // Utilisation des accesseurs
    cout << "Nom : " << p.getNom() << endl;
    cout << "Age : " << p.getAge() << endl;

    // Utilisation des mutateurs
    p.setNom("Bob");
    p.setAge(25);

    // Affichage des nouvelles informations
    p.sePresenter();

    return 0;
}
```

In this example, the `Personne` class uses accessors to read the values of private attributes and mutators to modify them. The program creates a `Personne` object, uses accessors to display initial values, uses mutators to modify the values, and displays the new values using a `sePresenter` method.

## 3.3. Inheritance: Base and Derived Classes

Inheritance is a fundamental concept of Object-Oriented Programming (OOP) that allows creating new classes based on existing ones. It facilitates code reuse and promotes a hierarchical and modular structure. In C++, a class that inherits from another is called a derived class, while the class it inherits from is called the base class.

### 3.3.1. Base Class

A base class is an existing class from which other classes can be derived. It contains attributes and methods that can be shared with derived classes.

**Example:**

```cpp
class Personne {
protected:
    string nom;
    int age;

public:
    Personne(const string& nom, int age) : nom(nom), age(age) {}

    void sePresenter() const {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

In this example, `Personne` is a base class with two protected attributes (`nom` and `age`) and a public method (`sePresenter`).

### 3.3.2. Derived Class

A derived class is a class that inherits attributes and methods from a base class. It can also have its own additional attributes and methods.

#### 3.3.2.1. Declaring a Derived Class

To declare a derived class in C++, we use the following syntax:

```cpp
class NomDeClasseDerivee : public NomDeClasseDeBase {
    // Membres supplémentaires de la classe dérivée
};
```

**Example:**

```cpp
class Etudiant : public Personne {
private:
    string universite;

public:
    Etudiant(const string& nom, int age, const string& universite) : Personne(nom, age), universite(universite) {}

    void afficherUniversite() const {
        cout << "Je suis étudiant à " << universite << "." << endl;
    }
};
```

In this example, `Etudiant` is a class derived from `Personne`. It inherits the attributes and methods of `Personne` and adds a private attribute (`universite`) as well as a public method (`afficherUniversite`).

### 3.3.3. Accessing Members of the Base Class

Members of the base class can be accessed in the derived class depending on their access level.

- **Public**: Public members of the base class are accessible in the derived class.
- **Protected**: Protected members of the base class are accessible in the derived class.
- **Private**: Private members of the base class are not directly accessible in the derived class.

**Example:**

```cpp
int main() {
    Etudiant etudiant("Alice", 20, "Université de Paris");

    etudiant.sePresenter(); // Appel de la méthode héritée de Personne
    etudiant.afficherUniversite(); // Appel de la méthode de Etudiant

    return 0;
}
```

### 3.3.4. Constructors and Destructors in Derived Classes

Constructors and destructors of derived classes must call the constructors and destructors of the base class to properly initialize and clean up objects.

#### 3.3.4.1. Constructors

The constructor of the derived class calls the constructor of the base class to initialize inherited attributes.

**Example:**

```cpp
class Etudiant : public Personne {
private:
    string universite;

public:
    Etudiant(const string& nom, int age, const string& universite) : Personne(nom, age), universite(universite) {}
};
```

#### 3.3.4.2. Destructors

The destructor of the derived class automatically calls the destructor of the base class.

**Example:**

```cpp
class Personne {
public:
    Personne(const string& nom, int age) : nom(nom), age(age) {}

    ~Personne() {
        cout << "Destruction de la personne." << endl;
    }
};

class Etudiant : public Personne {
public:
    Etudiant(const string& nom, int age, const string& universite) : Personne(nom, age), universite(universite) {}

    ~Etudiant() {
        cout << "Destruction de l'étudiant." << endl;
    }
};
```

### 3.3.5. Method Overriding and Redefinition

Derived classes can redefine methods of the base class to provide a specific implementation.

#### 3.3.5.1. Method Redefinition

To redefine a method, simply declare a method with the same signature in the derived class.

**Example:**

```cpp
class Personne {
public:
    virtual ~Personne() = default;

    virtual void sePresenter() const {
        cout << "Bonjour, je suis une personne." << endl;
    }
};

class Etudiant : public Personne {
public:
    void sePresenter() const override {
        cout << "Bonjour, je suis un étudiant." << endl;
    }
};
```

In this example, the `sePresenter` method of the derived class `Etudiant` redefines the method of the base class `Personne`.

### 3.3.6. Multiple Inheritance

C++ supports multiple inheritance, meaning a derived class can inherit from multiple base classes.

**Syntax:**

```cpp
class NomDeClasseDerivee : public ClasseDeBase1, public ClasseDeBase2 {
    // Membres de la classe dérivée
};
```

**Example:**

```cpp
class Sportif {
public:
    void faireSport() const {
        cout << "Je fais du sport." << endl;
    }
};

class EtudiantSportif : public Etudiant, public Sportif {
public:
    EtudiantSportif(const string& nom, int age, const string& universite) : Etudiant(nom, age, universite) {}
};
```

In this example, `EtudiantSportif` inherits from both `Etudiant` and `Sportif`, combining the features of both base classes.

## 3.4. Polymorphism: Virtual Functions and Abstract Classes

Polymorphism is a key concept of Object-Oriented Programming (OOP) that allows objects of different classes to be treated uniformly through a common interface. In C++, polymorphism is primarily implemented using virtual functions and abstract classes.

### 3.4.1. Virtual Functions

Virtual functions allow a derived class to redefine a member function of the base class while enabling polymorphic behavior. When a member function is declared virtual in a base class, the version of the function that is executed is determined by the type of the object pointed to, not by the type of the pointer.

#### 3.4.1.1. Declaring a Virtual Function

A virtual function is declared in the base class using the `virtual` keyword.

**Syntax:**

```cpp
class ClasseDeBase {
public:
    virtual void fonctionVirtuelle() const {
        // implémentation de base
    }
};
```

**Example:**

```cpp
class Personne {
public:
    virtual void sePresenter() const {
        cout << "Bonjour, je suis une personne." << endl;
    }
};

class Etudiant : public Personne {
public:
    void sePresenter() const override {
        cout << "Bonjour, je suis un étudiant." << endl;
    }
};
```

#### 3.4.1.2. Using Virtual Functions

When a virtual function is called through a pointer or reference to the base class, the version of the function that is executed is the one from the derived class to which the object belongs.

**Example:**

```cpp
#include <memory>

int main() {
    std::unique_ptr<Personne> p = std::make_unique<Etudiant>();
    p->sePresenter(); // Affiche "Bonjour, je suis un étudiant."
}
```

In this example, `p` holds an `Etudiant` through the `Personne` interface. The virtual dispatch calls `Etudiant::sePresenter()`, and `std::unique_ptr` automatically frees the object. A class intended to be polymorphically destroyed must have a **virtual destructor**.

### 3.4.2. Abstract Classes

An abstract class is a class that cannot be instantiated directly. It is intended to be a base class for other classes. An abstract class contains at least one pure virtual function. A pure virtual function is a function declared with `= 0`.

#### 3.4.2.1. Declaring an Abstract Class

**Syntax:**

```cpp
class ClasseAbstraite {
public:
    virtual void fonctionVirtuellePure() const = 0;
};
```

**Example:**

```cpp
class Animal {
public:
    virtual ~Animal() = default;
    virtual void parler() const = 0; // Fonction virtuelle pure
};
```

#### 3.4.2.2. Implementing a derived class

A derived class must implement all pure virtual functions of the abstract class to be instantiable.

**Example:**

```cpp
class Chien : public Animal {
public:
    void parler() const override {
        cout << "Le chien aboie." << endl;
    }
};

class Chat : public Animal {
public:
    void parler() const override {
        cout << "Le chat miaule." << endl;
    }
};
```

#### 3.4.2.3. Using abstract classes

Abstract classes allow defining a common interface for a set of derived classes.

**Example:**

```cpp
#include <memory>
#include <vector>

int main() {
    std::vector<std::unique_ptr<Animal>> animaux;
    animaux.push_back(std::make_unique<Chien>());
    animaux.push_back(std::make_unique<Chat>());

    for (const auto& animal : animaux) {
        animal->parler();
    }
}
```

### 3.4.3. Polymorphism and virtual tables (vtable)

Polymorphism in C++ is typically implemented using virtual tables (vtable). A vtable is a data structure used by the compiler to support virtual functions and polymorphism. It contains pointers to the virtual functions of the class.

When an object is created, a pointer to its class's vtable is placed in the object. When a virtual function is called, the vtable is consulted to determine which version of the function should be executed.

## 3.5. Modern C++ classes

The mechanisms presented so far have existed since the original C++. C++11 and later versions have added tools that make classes safer and more concise; they are expected to be used in all new code.

### 3.5.1. Member initialization

A member can receive a default initializer directly within the class; constructors then only need to mention what differs.

```cpp
#include <string>
#include <utility>
#include <vector>

class Compte {
public:
    Compte() = default;
    explicit Compte(std::string titulaire, double solde = 0.0)
        : titulaire_{std::move(titulaire)}, solde_{solde} {}

    const std::string& titulaire() const { return titulaire_; }
    double solde() const { return solde_; }

private:
    std::string titulaire_{"inconnu"};   // initialiseur de membre par défaut
    double solde_{};                     // 0.0
    std::vector<double> mouvements_;     // vide
};

int main() {
    Compte anonyme;
    Compte ada{"Ada", 100.0};
    return anonyme.titulaire() == "inconnu" && ada.solde() == 100.0 ? 0 : 1;
}
```

The **initializer list** (`: membre{valeur}`) initializes members directly, rather than constructing them by default and then assigning them in the constructor body. Members are always initialized in the order of their **declaration**, not the order of the list (`-Wreorder` warns about inconsistencies).

### 3.5.2. `explicit`

A constructor callable with a single argument and not marked `explicit` defines an **implicit conversion** to the class:

```cpp
class Duree {
public:
    explicit Duree(int secondes) : secondes_{secondes} {}
    int secondes() const { return secondes_; }
private:
    int secondes_;
};

int attendre(const Duree& d) { return d.secondes(); }

int main() {
    // attendre(30);              // erreur grâce à explicit : que signifie 30 ?
    return attendre(Duree{30});   // intention claire
}
```

By default, mark all single-argument constructors `explicit`; retain an implicit conversion only when it is genuinely natural (`std::string` constructs from `const char*`).

### 3.5.3. `override` and `final`

```cpp
#include <numbers>
#include <string>

class Forme {
public:
    virtual ~Forme() = default;
    virtual double aire() const = 0;
    virtual std::string nom() const { return "forme"; }
};

class Cercle final : public Forme {          // final : Cercle ne peut plus être dérivée
public:
    explicit Cercle(double rayon) : rayon_{rayon} {}
    double aire() const override { return std::numbers::pi * rayon_ * rayon_; }
    std::string nom() const override { return "cercle"; }
private:
    double rayon_;
};
```

`override` instructs the compiler to verify that a method properly overrides a virtual method from the base class: a typo or a different signature (missing `const`) becomes a **compilation error** instead of silently creating an unrelated new method. `final` prevents further overriding of a method, or prevents inheritance when applied to a class.

### 3.5.4. `= default` and `= delete`

```cpp
#include <string>

class Fichier {
public:
    explicit Fichier(const std::string& chemin);
    ~Fichier();

    Fichier(const Fichier&) = delete;              // non copiable
    Fichier& operator=(const Fichier&) = delete;

    Fichier(Fichier&&) noexcept = default;         // déplaçable
    Fichier& operator=(Fichier&&) noexcept = default;

private:
    int descripteur_{-1};
};
```

`= default` explicitly requests the compiler-generated implementation: it documents the intention and allows restoring an operation that the compiler would no longer generate implicitly. `= delete` prohibits an operation: this is how a class is made non-copyable, or how an undesirable overload is rejected (`void f(double) = delete;` prevents calling `f(int)` with a `double`).

These declarations work with the rules of zero, three, and five (section 6.5).

### 3.5.5. Const and `const` methods

A method that does not modify the observable state of the object should be declared `const`: it can then be called on a const object or const reference, and the compiler verifies that it does not modify any member.

```cpp
#include <vector>

class Pile {
public:
    void empiler(int v) { donnees_.push_back(v); }
    [[nodiscard]] int sommet() const { return donnees_.back(); }
    [[nodiscard]] bool vide() const noexcept { return donnees_.empty(); }
private:
    std::vector<int> donnees_;
};

int lire(const Pile& p) {
    // p.empiler(1);                // erreur : p est const, empiler() ne l'est pas
    return p.vide() ? 0 : p.sommet();   // OK : vide() et sommet() sont const
}
```

**Const-correctness** propagates: a function receiving a `const T&` cannot call non-`const` methods of `T`. The `mutable` keyword allows an exception for a member (cache, mutex) to be modified within a `const` method.

### 3.5.6. `struct`, aggregates, and designated initialization

`struct` and `class` are identical except for one difference: the default access is `public` for `struct` and `private` for `class`. By convention, `struct` is used for **aggregates**—data groupings without protected invariants—and `class` for types that encapsulate an invariant.

```cpp
struct Point {
    double x{};
    double y{};
};

int main() {
    Point p1{1.0, 2.0};
    Point p2{.x = 1.0, .y = 2.0};   // C++20 : initialisation désignée, plus lisible
    Point p3{.y = 5.0};             // x vaut 0.0
    return p1.x + p2.y + p3.x > 0 ? 0 : 1;
}
```

### 3.5.7. Comparisons: `==` and `<=>` (C++20)

C++20 allows the compiler to generate comparison operators:

```cpp
#include <compare>

struct Version {
    int majeur{};
    int mineur{};
    int correctif{};

    auto operator<=>(const Version&) const = default;  // génère <, <=, >, >=, == et !=
};

static_assert(Version{1, 2, 0} < Version{1, 10, 0});
static_assert(Version{2, 0, 0} == Version{2, 0, 0});
```

The `<=>` operator (three-way comparison, or "spaceship") compares members one by one in declaration order. When only equality makes sense, declare only `bool operator==(const Version&) const = default;`.

### 3.5.8. Composition, Interfaces, and Design

Not all type relationships should become inheritance. The *C++ Core Guidelines* recommend:

- **Public inheritance** only to express an interface relationship ("is a," substitutable);
- **Composition** (a member) to reuse an implementation;
- An **abstract class** with a virtual destructor to define an interface;
- Multiple inheritance of **interfaces** rather than concrete classes.

These principles align with [[Principes SOLID en COO]] and the [[Design patterns]]. Runtime polymorphism via virtual functions is not the only possibility in C++: templates (section 6.1) and `std::variant` (section 6.9) offer **static** polymorphism, resolved at compile time and often more performant.

# 4. Memory Management

## 4.1. Dynamic Memory Allocation

Dynamic allocation allows creating objects whose lifetime or size is unknown at compile time. The `new` and `delete` operators are part of the language and must be understood, especially to read legacy code or write certain low-level abstractions.

In **modern C++**, application code should rarely directly own a resource with raw `new`/`delete`. Instead, prefer:

1. objects with automatic lifetime;
2. `std::vector`, `std::string`, and other containers;
3. RAII;
4. `std::unique_ptr` for unique ownership;
5. `std::shared_ptr` only when ownership is genuinely shared.

In other words: learning `new` and `delete` is necessary, but their absence in business code is often a good sign.

### 4.1.1. `new` Operator

The `new` operator allocates memory on the heap and returns a pointer to the specified type. If allocation fails, a `std::bad_alloc` exception is thrown.

#### Syntax

```cpp
type* pointeur = new type;
```

**Example:**

```cpp
int* ptr = new int;        // Alloue de la mémoire pour un entier
*ptr = 42;                 // Assigne la valeur 42 à cette mémoire
cout << *ptr << endl;      // Affiche 42
```

To allocate a dynamically sized array:

```cpp
int taille = 10;
int* tableau = new int[taille];  // Alloue de la mémoire pour un tableau de 10 entiers
```

### 4.1.2. `delete` Operator

The `delete` operator frees memory allocated by `new`. Failing to free dynamically allocated memory leads to memory leaks, which can degrade performance and exhaust memory resources.

#### Syntax

```cpp
delete pointeur;
delete[] pointeurTableau;
```

**Example:**

```cpp
delete ptr;                // Libère la mémoire allouée pour l'entier
delete[] tableau;          // Libère la mémoire allouée pour le tableau d'entiers
```

### 4.1.3. Dynamic Allocation for Objects

The `new` operator can also be used to allocate memory for objects, calling the object's constructor.

**Example:**

```cpp
class Personne {
public:
    string nom;
    Personne(const string& nom) : nom(nom) {}
    void sePresenter() const {
        cout << "Bonjour, je m'appelle " << nom << "." << endl;
    }
};

Personne* p = new Personne("Alice");
p->sePresenter();          // Affiche "Bonjour, je m'appelle Alice."
delete p;                  // Libère la mémoire allouée pour l'objet
```

For an array of objects:

```cpp
Personne* personnes = new Personne[3] {{"Alice"}, {"Bob"}, {"Charlie"}};
for (int i = 0; i < 3; i++) {
    personnes[i].sePresenter();
}
delete[] personnes;        // Libère la mémoire allouée pour le tableau d'objets
```

### 4.1.4. Using `std::unique_ptr` and `std::shared_ptr`

C++11 introduced smart pointers in the standard library to automatically manage memory allocation and deallocation, reducing the risk of memory leaks and memory management issues.

#### `std::unique_ptr`

A `std::unique_ptr` owns a resource and ensures memory is freed when no longer needed.

**Example:**

```cpp
#include <memory>

std::unique_ptr<int> ptr = std::make_unique<int>(42);
cout << *ptr << endl;      // Affiche 42
```

#### `std::shared_ptr`

A `std::shared_ptr` allows multiple pointers to share the same resource. Memory is freed when the last `std::shared_ptr` owning the resource is destroyed.

**Example:**

```cpp
#include <memory>

std::shared_ptr<int> ptr1 = std::make_shared<int>(42);
std::shared_ptr<int> ptr2 = ptr1;   // ptr2 partage la même ressource que ptr1
cout << *ptr1 << " " << *ptr2 << endl;  // Affiche 42 42
```

### 4.1.5. Advantages and Disadvantages of Dynamic Allocation

#### Advantages

- **Flexibility**: Allows for dynamic memory management, allocating and freeing memory blocks based on the application's needs.
- **Efficiency**: Optimizes memory usage by allocating exactly the required amount.

#### Disadvantages

- **Complexity**: Dynamic memory management can introduce hard-to-detect bugs, such as memory leaks and invalid memory accesses.
- **Performance**: Dynamic memory allocation and deallocation can be performance-intensive, especially when frequently used.

### 4.1.6. Notes

Dynamic memory allocation is a common stumbling block in C++ programming, often leading to many vulnerabilities and core dumps. However, it allows for efficient memory management during program execution, offering great flexibility. That said, it requires careful management to avoid memory leaks and access errors. Smart pointers introduced in C++11 greatly simplify this management by automating resource deallocation.

## 4.2. Pointers and References

Pointers and references are fundamental concepts in C++ that allow direct manipulation of memory. They offer great flexibility and efficiency but require a deep understanding to avoid common errors such as memory leaks, illegal accesses, and memory corruption.

### 4.2.1. Pointers

A pointer is a variable that stores the memory address of another variable. Pointers enable direct manipulation of memory addresses, facilitating dynamic allocation, array manipulation, and resource management.

#### 4.2.1.1. Declaration and Initialization of Pointers

**Syntax:**

```cpp
type* nomDuPointeur;
```

**Example:**

```cpp
int a = 10;
int* pointeurA = &a; // pointeurA contient l'adresse de a
```

#### 4.2.1.2. Accessing and Modifying Pointed Values

To access the value pointed to by a pointer, we use the dereference operator `*`.

**Example:**

```cpp
cout << *pointeurA << endl; // Affiche 10
*pointeurA = 20;
cout << a << endl; // Affiche 20
```

#### 4.2.1.3. Pointers and Arrays

Pointers are closely related to arrays. The name of an array is a constant pointer to its first element.

**Example:**

```cpp
int tableau[5] = {1, 2, 3, 4, 5};
int* pointeurTableau = tableau;
cout << *(pointeurTableau + 1) << endl; // Affiche 2
```

#### 4.2.1.4. Dynamic Allocation with `new` and `delete`

Pointers are used to manage dynamically allocated memory.

**Example:**

```cpp
int* ptr = new int(10); // Alloue de la mémoire pour un entier et initialise à 10
delete ptr; // Libère la mémoire allouée
```

For dynamic arrays:

```cpp
int* tableauDynamique = new int[5];
delete[] tableauDynamique; // Libère la mémoire allouée pour le tableau
```

### 4.2.2. References

A reference is an alias for an existing variable. Once initialized, a reference cannot be reassigned to refer to another variable.

#### 4.2.2.1. Declaration and Initialization of References

**Syntax:**

```cpp
type& nomDeLaReference = variable;
```

**Example:**

```cpp
int a = 10;
int& refA = a; // refA est une référence à a
```

#### 4.2.2.2. Using References

References allow direct manipulation of the variable they are bound to.

**Example:**

```cpp
refA = 20;
cout << a << endl; // Affiche 20
```

#### 4.2.2.3. References as Function Parameters

References are often used as function parameters to avoid copying arguments and to allow the function to modify the original arguments.

**Example:**

```cpp
#include <iostream>

void incrementer(int& ref) {
    ++ref;
}

int main() {
    int x = 10;
    incrementer(x);
    std::cout << x << '\n'; // Affiche 11
}
```

#### 4.2.2.4. Constant References

Constant references allow referencing a variable without being able to modify it, which is useful for function parameters that should not be modified.

**Example:**

```cpp
#include <iostream>

void afficher(const int& ref) {
    std::cout << ref << '\n';
}

int main() {
    int y = 30;
    afficher(y); // Affiche 30
}
```

### 4.2.3. Comparison Between Pointers and References

#### 4.2.3.1. Flexibility

- **Pointers**: Can be reassigned to point to different variables or dynamic memory.
- **References**: Must be initialized at declaration and cannot be reassigned.

#### 4.2.3.2. Safety

- **Pointers** : Can be null or uninitialized, which can cause runtime errors.
- **References** : Cannot be null and must be initialized, reducing the risk of errors.

#### 4.2.3.3. Syntax and usage

- **Pointers** : Use `*` for dereferencing and `&` to obtain the address.
- **References** : Use the reference name directly to access the referenced variable.

### 4.2.4. Best practices

- **Initialization** : Always initialize pointers to avoid uninitialized pointers. Use references when possible to ensure initialization.
- **Memory management** : Free dynamically allocated memory using `delete` or `delete[]` to prevent memory leaks.
- **Smart pointers** : Use smart pointers (`std::unique_ptr`, `std::shared_ptr`) to automate memory management and reduce the risk of memory leaks.

## 4.3. Resource management: Constructors and destructors

Resource management in C++ relies on the correct use of constructors and destructors to allocate and release resources, respectively. Resources can include dynamic memory, files, network connections, and others. RAII (Resource Acquisition Is Initialization) is a programming idiom used in C++ to manage these resources automatically and safely.

### 4.3.1. Constructors

A constructor is a special method called when an object is created. It initializes the object and allocates necessary resources. Constructors can be overloaded to accept different parameters and may also include a member initialization list.

#### 4.3.1.1. Declaration and definition of a constructor

**Syntax:**

```cpp
class NomDeClasse {
public:
    NomDeClasse(paramètres); // Déclaration du constructeur
};
```

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    // Constructeur avec initialisation des membres
    Personne(const string& nom, int age) : nom(nom), age(age) {}

    void sePresenter() const {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

In this example, the `Personne` constructor initializes the `nom` and `age` members with the provided values.

#### 4.3.1.2. Default, copy, and move constructors

**Default constructor:**

If no constructor is defined, the compiler automatically generates a default constructor.

**Example:**

```cpp
class Exemple {
public:
    Exemple() {
        // Initialisation par défaut
    }
};
```

**Copy constructor:**

The copy constructor initializes an object from another object of the same type.

**Example:**

```cpp
class Exemple {
private:
    int* data;

public:
    // Constructeur de copie
    Exemple(const Exemple& autre) {
        data = new int(*autre.data);
    }
};
```

**Move constructor:**

The move constructor initializes an object by taking ownership of resources from a temporary object.

**Example:**

```cpp
class Exemple {
private:
    int* data;

public:
    // Constructeur de déplacement
    Exemple(Exemple&& autre) noexcept : data(autre.data) {
        autre.data = nullptr;
    }
};
```

### 4.3.2. Destructors

A destructor is a special method automatically called when an object is destroyed. It releases resources allocated by the object. The destructor has the same name as the class, preceded by a tilde (`~`).

#### 4.3.2.1. Declaration and definition of a destructor

**Syntax:**

```cpp
class NomDeClasse {
public:
    ~NomDeClasse(); // Déclaration du destructeur
};
```

**Example:**

```cpp
class Personne {
private:
    string nom;
    int age;

public:
    // Constructeur
    Personne(const string& nom, int age) : nom(nom), age(age) {}

    // Destructeur
    ~Personne() {
        // Libération des ressources
        cout << "Destruction de l'objet Personne." << endl;
    }

    void sePresenter() const {
        cout << "Bonjour, je m'appelle " << nom << " et j'ai " << age << " ans." << endl;
    }
};
```

In this example, the `Personne` destructor prints a message when the object is destroyed.

### 4.3.3. RAII (Resource Acquisition Is Initialization)

RAII is a resource management technique where resource acquisition (e.g., memory, files) is tied to the lifetime of objects. When an object is created, it acquires resources in its constructor, and when the object is destroyed, it releases these resources in its destructor.

#### 4.3.3.1. RAII example

**Example:**

```cpp
class Fichier {
private:
    FILE* fichier;

public:
    // Constructeur ouvre le fichier
    Fichier(const char* nomFichier) {
        fichier = fopen(nomFichier, "r");
        if (!fichier) {
            throw runtime_error("Impossible d'ouvrir le fichier");
        }
    }

    // Destructeur ferme le fichier
    ~Fichier() {
        if (fichier) {
            fclose(fichier);
        }
    }

    // Méthode pour lire le fichier
    void lire() {
        // Lecture du fichier
    }
};
```

In this example, the `Fichier` class uses RAII to ensure the file is properly closed when the `Fichier` object is destroyed.

### 4.3.4. Resource management with smart pointers

Smart pointers (`smart pointers`) from the C++ standard library automate memory and resource management.

#### 4.3.4.1. `std::unique_ptr`

A `std::unique_ptr` exclusively owns a resource. When the `std::unique_ptr` is destroyed, the resource is automatically released.

**Example:**

```cpp
#include <iostream>
#include <memory>

class Exemple {
public:
    Exemple() {
        std::cout << "Constructeur\n";
    }
    ~Exemple() {
        std::cout << "Destructeur\n";
    }
};

int main() {
    {
        std::unique_ptr<Exemple> ptr = std::make_unique<Exemple>();
    } // Destructeur appelé ici
    return 0;
}
```

#### 4.3.4.2. `std::shared_ptr`

A `std::shared_ptr` allows multiple pointers to share the same resource. The resource is released when the last `std::shared_ptr` holding it is destroyed.

**Example:**

```cpp
#include <iostream>
#include <memory>

class Exemple {
public:
    Exemple() {
        std::cout << "Constructeur\n";
    }
    ~Exemple() {
        std::cout << "Destructeur\n";
    }
};

int main() {
    {
        std::shared_ptr<Exemple> ptr1 = std::make_shared<Exemple>();
        {
            std::shared_ptr<Exemple> ptr2 = ptr1;
        } // Destructeur non appelé ici, ptr1 possède toujours la ressource
    } // Destructeur appelé ici, ptr1 est détruit
    return 0;
}
```

## 4.4. Memory Leaks and Their Prevention

Memory leaks occur when dynamically allocated memory is not properly freed, resulting in a loss of available memory for the program. Memory leaks can reduce system performance, cause crashes, and make programs unreliable. This section explores the causes of memory leaks and techniques for preventing them.

### 4.4.1. Causes of Memory Leaks

Memory leaks can occur for several reasons, including:

1. **Failure to free memory**: When dynamically allocated memory is not freed at the end of its usage.
2. **Unreachable code paths**: When certain code paths fail to properly free allocated memory due to logical errors or exception handling.
3. **Pointer loss**: When all pointers to an allocated memory block are lost, making the memory inaccessible and un-freeable.

### 4.4.2. Memory Leak Prevention Techniques

Several techniques and best practices exist for preventing memory leaks in C++.

#### 4.4.2.1. Proper Use of `delete` and `delete[]`

In low-level or legacy code, each allocation performed by `new` must have a corresponding deallocation by `delete` (`new[]` with `delete[]`). In new application code, it's better to avoid manually ensuring this correspondence by using RAII, containers, and smart pointers.

**Example:**

```cpp
int* ptr = new int(10);
// ... utilisation de ptr
delete ptr; // Libération de la mémoire allouée

int* tableau = new int[10];
// ... utilisation du tableau
delete[] tableau; // Libération de la mémoire allouée pour le tableau
```

#### 4.4.2.2. Use of Smart Pointers

Smart pointers from the C++ standard library automate memory management, ensuring that memory is freed when objects are no longer in use.

**`std::unique_ptr`**:

A `std::unique_ptr` exclusively owns a resource and releases it when the pointer is destroyed.

**Example:**

```cpp
#include <memory>

std::unique_ptr<int> ptr = std::make_unique<int>(10); // Mémoire allouée
// Mémoire automatiquement libérée lorsque ptr sort de la portée
```

**`std::shared_ptr`**:

A `std::shared_ptr` allows multiple pointers to share the same resource. Memory is released when the last `std::shared_ptr` holding the resource is destroyed.

**Example:**

```cpp
#include <memory>

std::shared_ptr<int> ptr1 = std::make_shared<int>(10);
std::shared_ptr<int> ptr2 = ptr1; // ptr2 partage la ressource avec ptr1
// Mémoire automatiquement libérée lorsque le dernier pointeur (ptr1 ou ptr2) sort de la portée
```

#### 4.4.2.3. Use of RAII (Resource Acquisition Is Initialization)

RAII is a technique that ensures resources are freed when the objects owning them are destroyed. This is particularly useful for managing resources such as files and network connections.

**Example:**

```cpp
class Fichier {
private:
    FILE* fichier;

public:
    Fichier(const char* nomFichier) {
        fichier = fopen(nomFichier, "r");
        if (!fichier) {
            throw std::runtime_error("Impossible d'ouvrir le fichier");
        }
    }

    ~Fichier() {
        if (fichier) {
            fclose(fichier);
        }
    }

    void lire() {
        // Lecture du fichier
    }
};

// Utilisation de la classe Fichier
void traiterFichier() {
    Fichier fichier("exemple.txt");
    fichier.lire();
} // Le destructeur de Fichier est appelé ici, garantissant que le fichier est fermé
```

#### 4.4.2.4. Use of Memory Verification Libraries and Tools

Several libraries and tools can help detect and prevent memory leaks:

- **Valgrind**: A memory leak detection tool that analyzes programs and reports memory blocks that have not been freed.
- **AddressSanitizer**: A memory error detection tool integrated into compilers such as GCC and Clang.
- **Smart Pointers**: Using smart pointers provided by the C++ standard library (`std::unique_ptr`, `std::shared_ptr`) to automate memory management.

### 4.4.3. Practical Example of Memory Leak Prevention

Here is a complete example demonstrating how to use memory leak prevention techniques in C++:

**Example:**

```cpp
#include <iostream>
#include <memory>

class Ressource {
public:
    Ressource() {
        std::cout << "Ressource acquise" << std::endl;
    }
    ~Ressource() {
        std::cout << "Ressource libérée" << std::endl;
    }
    void utiliser() {
        std::cout << "Utilisation de la ressource" << std::endl;
    }
};

void utiliserRessource() {
    std::unique_ptr<Ressource> ressource = std::make_unique<Ressource>();
    ressource->utiliser();
    // Ressource automatiquement libérée ici
}

int main() {
    utiliserRessource();
    return 0;
}
```

In this example, the `Ressource` class acquires and releases a resource. The `utiliserRessource` function uses a `std::unique_ptr` to automatically manage memory, ensuring no memory leaks occur.

# 5. Standard Libraries and Utilities

## 5.1. The Standard Template Library (STL)

The Standard Template Library (STL) is an essential component of the C++ Standard Library. It provides a collection of generic classes and functions, enabling efficient and flexible data manipulation. The STL is based on three core concepts: containers, iterators, and algorithms.

### 5.1.1. Introduction to the STL

The STL (Standard Template Library) is designed to provide reusable generic data structures and algorithms. It includes:

- **Containers**: Classes that store collections of objects.
- **Iterators**: Objects that allow traversal of container elements.
- **Algorithms**: Generic functions that operate on container elements via iterators.

### 5.1.2. Containers

STL containers are generic classes used to store and organize collections of objects. They are divided into three main categories: sequential, associative, and adaptive.

#### 5.1.2.1. Sequential Containers

Sequential containers store elements in a linear order.

- **vector**: A dynamic array that can change size.
  
  **Example:**
  ```cpp
  #include <vector>
  #include <iostream>
  
  std::vector<int> v = {1, 2, 3, 4, 5};
  v.push_back(6); // Ajoute un élément à la fin
  ```

- **deque**: A double-ended array allowing insertion and deletion of elements at both ends.
  
  **Example:**
  ```cpp
  #include <deque>
  
  std::deque<int> d = {1, 2, 3, 4, 5};
  d.push_front(0); // Ajoute un élément au début
  ```

- **list**: A doubly linked list enabling fast insertion and deletion of any element.
  
  **Example:**
  ```cpp
  #include <list>
  
  std::list<int> l = {1, 2, 3, 4, 5};
  l.push_back(6); // Ajoute un élément à la fin
  ```

#### 5.1.2.2. Associative Containers

Associative containers store elements as key-value pairs and allow fast lookup.

- **set**: A collection of unique, ordered elements.
  
  **Example:**
  ```cpp
  #include <set>
  
  std::set<int> s = {1, 2, 3, 4, 5};
  s.insert(6); // Ajoute un élément unique
  ```

- **map**: A collection of unique key-value pairs.
  
  **Example:**
  ```cpp
  #include <map>
  
  std::map<int, std::string> m;
  m = "one";
  m = "two";
  ```

- **unordered_set** and **unordered_map**: Unordered versions of `set` and `map`, offering faster search performance.

  **Example:**
  ```cpp
  #include <unordered_set>
  #include <unordered_map>
  
  std::unordered_set<int> us = {1, 2, 3, 4, 5};
  us.insert(6); // Ajoute un élément unique
  
  std::unordered_map<int, std::string> um;
  um = "one";
  um = "two";
  ```

#### 5.1.2.3. Adaptive Containers

Adaptive containers provide a specific interface for underlying data structures.

- **stack**: A stack (LIFO - Last In First Out).
  
  **Example:**
  ```cpp
  #include <stack>
  
  std::stack<int> s;
  s.push(1);
  s.push(2);
  ```

- **queue**: A queue (FIFO - First In First Out).
  
  **Example:**
  ```cpp
  #include <queue>
  
  std::queue<int> q;
  q.push(1);
  q.push(2);
  ```

- **priority_queue**: A priority queue where the highest priority elements are accessible first.
  
  **Example:**
  ```cpp
  #include <queue>
  
  std::priority_queue<int> pq;
  pq.push(10);
  pq.push(5);
  ```

### 5.1.3. Iterators

Iterators are objects that point to elements within containers and allow traversal. They provide a standardized interface for sequentially accessing container elements.

#### 5.1.3.1. Iterator Types

- **Input Iterator**: Used for reading data sequentially.
- **Output Iterator**: Used for writing data sequentially.
- **Forward Iterator**: Allows reading and writing data in one direction.
- **Bidirectional Iterator**: Allows reading and writing data in both directions.
- **Random Access Iterator**: Enables direct access to any element, similar to a pointer.

**Example:**

```cpp
#include <vector>
#include <iostream>

std::vector<int> v = {1, 2, 3, 4, 5};
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) {
    std::cout << *it << " "; // Affiche les éléments de v
}
```

### 5.1.4. Algorithms

The STL provides numerous generic algorithms that can be used with containers via iterators. These algorithms include functions for sorting, searching, modifying, and other operations on data.

#### 5.1.4.1. Sorting and Searching Algorithms

- **sort**: Sorts elements within a container.
  
  **Example:**
  ```cpp
  #include <algorithm>
  
  std::vector<int> v = {4, 2, 5, 1, 3};
  std::sort(v.begin(), v.end()); // Trie les éléments de v
  ```

- **find**: Finds the first element matching a given value.
  
  **Example:**
  ```cpp
  #include <algorithm>
  
  std::vector<int> v = {1, 2, 3, 4, 5};
  auto it = std::find(v.begin(), v.end(), 3); // Trouve l'élément 3
  ```

#### 5.1.4.2. Modifying Algorithms

- **copy**: Copies elements from a source to a destination.
  
  **Example:**
  ```cpp
  #include <algorithm>
  #include <vector>
  
  std::vector<int> source = {1, 2, 3};
  std::vector<int> destination(3);
  std::copy(source.begin(), source.end(), destination.begin());
  ```

- **transform**: Applies a function to each element of a source and stores the result in a destination.
  
  **Example:**
  ```cpp
  #include <algorithm>
  #include <vector>
  #include <functional>
  
  std::vector<int> v = {1, 2, 3};
  std::vector<int> result(3);
  std::transform(v.begin(), v.end(), result.begin(), [](int x) { return x * x; }); // Calcule le carré de chaque élément
  ```

## 5.2. Using Containers: Vector, Map, Set

The standard template library (STL) containers provide a variety of data structures for storing and organizing collections of elements. Among the most commonly used are `vector`, `map`, and `set`. Each of these containers has specific characteristics and uses that make them suitable for different scenarios.

### 5.2.1. Vector

`vector` is a sequential container that represents a dynamic array capable of resizing. It offers fast element access and efficient memory management.

#### 5.2.1.1. Declaration and Initialization

**Syntax:**

```cpp
std::vector<type> nom_du_vecteur;
```

**Example:**

```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    return 0;
}
```

#### 5.2.1.2. Accessing Elements

Elements of a `vector` can be accessed using the subscript operator `[]` or the `at()` method.

**Example:**

```cpp
std::cout << v[0] << std::endl; // Accès au premier élément
std::cout << v.at(1) << std::endl; // Accès au deuxième élément
```

#### 5.2.1.3. Adding and Removing Elements

Methods such as `push_back()`, `pop_back()`, `insert()`, and `erase()` allow adding and removing elements.

**Example:**

```cpp
v.push_back(6); // Ajoute un élément à la fin
v.pop_back();   // Supprime le dernier élément

v.insert(v.begin() + 2, 10); // Insère 10 à la troisième position
v.erase(v.begin() + 1); // Supprime le deuxième élément
```

#### 5.2.1.4. Iteration

Iterators allow traversing the elements of a `vector`.

**Example:**

```cpp
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) {
    std::cout << *it << " ";
}
```

### 5.2.2. Map

`map` is an associative container that stores key-value pairs, where each key is unique. It is implemented as a binary search tree, providing logarithmic time complexity for search, insertion, and deletion operations.

#### 5.2.2.1. Declaration and Initialization

**Syntax:**

```cpp
std::map<type_cle, type_valeur> nom_de_la_map;
```

**Example:**

```cpp
#include <map>
#include <iostream>

int main() {
    std::map<int, std::string> m;
    m[1] = "un";
    m[2] = "deux";
    return 0;
}
```

#### 5.2.2.2. Accessing Elements

Elements of a `map` can be accessed using the subscript operator `[]` or the `at()` method.

**Example:**

```cpp
std::cout << m[1] << std::endl; // Accès à la valeur associée à la clé 1
std::cout << m.at(2) << std::endl; // Accès à la valeur associée à la clé 2
```

#### 5.2.2.3. Adding and Removing Elements

Methods `insert()` and `erase()` allow adding and removing elements.

**Example:**

```cpp
m.insert(std::make_pair(3, "trois")); // Insère une nouvelle paire clé-valeur
m.erase(1); // Supprime la paire avec la clé 1
```

#### 5.2.2.4. Iteration

Iterators allow traversing the elements of a `map`.

**Example:**

```cpp
for (std::map<int, std::string>::iterator it = m.begin(); it != m.end(); ++it) {
    std::cout << it->first << ": " << it->second << std::endl;
}
```

### 5.2.3. Set

`set` is an associative container that stores unique, ordered elements based on a comparison function. It is implemented as a binary search tree, providing logarithmic time complexity for search, insertion, and deletion operations.

#### 5.2.3.1. Declaration and Initialization

**Syntax:**

```cpp
std::set<type> nom_du_set;
```

**Example:**

```cpp
#include <set>
#include <iostream>

int main() {
    std::set<int> s = {1, 2, 3, 4, 5};
    return 0;
}
```

#### 5.2.3.2. Accessing Elements

Elements of a `set` cannot be accessed directly by index as in a `vector`. Methods `find()` and `count()` allow searching for elements.

**Example:**

```cpp
if (s.find(3) != s.end()) {
    std::cout << "3 trouvé dans le set" << std::endl;
}
if (s.count(4) > 0) {
    std::cout << "4 trouvé dans le set" << std::endl;
}
```

#### 5.2.3.3. Adding and Removing Elements

Methods `insert()` and `erase()` allow adding and removing elements.

**Example:**

```cpp
s.insert(6); // Ajoute un nouvel élément
s.erase(2); // Supprime l'élément 2
```

#### 5.2.3.4. Iteration

Iterators allow traversing the elements of a `set`.

**Example:**

```cpp
for (std::set<int>::iterator it = s.begin(); it != s.end(); ++it) {
    std::cout << *it << " ";
}
```

## 5.3. Iterators and Algorithms on Containers

Iterators and algorithms from the standard template library (STL) are powerful tools that allow manipulating container elements in a generic and efficient manner. Iterators provide a standard interface for traversing container elements, while algorithms offer a variety of functions to perform common operations on these elements.

### 5.3.1. Iterators

Iterators are objects that point to elements within a container and allow traversing these elements. They provide a standard interface and can be used similarly to pointers.

#### 5.3.1.1. Iterator Types

Iterators can be categorized into several types based on the operations they support:

- **Input Iterator**: Used for reading data sequentially.
- **Output Iterator**: Used for writing data sequentially.
- **Forward Iterator**: Allows reading and writing data in a single direction.
- **Bidirectional Iterator**: Allows reading and writing data in both directions.
- **Random Access Iterator**: Enables direct access to any element, similar to a pointer.

#### 5.3.1.2. Using Iterators

Iterators are typically obtained via the `begin()` and `end()` methods of containers.

**Example:**

```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5};

    // Utilisation des itérateurs pour parcourir les éléments
    for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) {
        std::cout << *it << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

### 5.3.2. Algorithms

The STL provides a large number of generic algorithms that can be used with containers via iterators. These algorithms include functions for sorting, searching, modifying, and many other operations on data.

#### 5.3.2.1. Sorting and Searching Algorithms

- **sort**: Sorts the elements in a container.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> v = {4, 2, 5, 1, 3};
      std::sort(v.begin(), v.end()); // Trie les éléments de v

      for (const auto& elem : v) {
          std::cout << elem << " ";
      }
      std::cout << std::endl;

      return 0;
  }
  ```

- **find**: Finds the first element matching a given value.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> v = {1, 2, 3, 4, 5};
      auto it = std::find(v.begin(), v.end(), 3); // Trouve l'élément 3

      if (it != v.end()) {
          std::cout << "Élément trouvé : " << *it << std::endl;
      } else {
          std::cout << "Élément non trouvé" << std::endl;
      }

      return 0;
  }
  ```

#### 5.3.2.2. Modifying Algorithms

- **copy**: Copies elements from a source to a destination.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> source = {1, 2, 3};
      std::vector<int> destination(3);
      std::copy(source.begin(), source.end(), destination.begin());

      for (const auto& elem : destination) {
          std::cout << elem << " ";
      }
      std::cout << std::endl;

      return 0;
  }
  ```

- **transform**: Applies a function to each element of a source and stores the result in a destination.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> v = {1, 2, 3};
      std::vector<int> result(3);
      std::transform(v.begin(), v.end(), result.begin(), [](int x) { return x * x; }); // Calcule le carré de chaque élément

      for (const auto& elem : result) {
          std::cout << elem << " ";
      }
      std::cout << std::endl;

      return 0;
  }
  ```

#### 5.3.2.3. Permutation Algorithms

- **next_permutation**: Generates the next lexicographical permutation.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> v = {1, 2, 3};

      do {
          for (const auto& elem : v) {
              std::cout << elem << " ";
          }
          std::cout << std::endl;
      } while (std::next_permutation(v.begin(), v.end()));

      return 0;
  }
  ```

- **prev_permutation**: Generates the previous lexicographical permutation.

  **Example:**

  ```cpp
  #include <algorithm>
  #include <vector>
  #include <iostream>

  int main() {
      std::vector<int> v = {3, 2, 1};

      do {
          for (const auto& elem : v) {
              std::cout << elem << " ";
          }
          std::cout << std::endl;
      } while (std::prev_permutation(v.begin(), v.end()));

      return 0;
  }
  ```

### 5.3.3. Using Algorithms with Different Containers

STL algorithms can be used with any container that supports the appropriate iterators. Here are some examples of usage with different containers:

#### 5.3.3.1 Using with `vector`

**Example:**

```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {4, 2, 5, 1, 3};
    std::sort(v.begin(), v.end()); // Trie les éléments de v

    auto it = std::find(v.begin(), v.end(), 3); // Trouve l'élément 3
    if (it != v.end()) {
        std::cout << "Élément trouvé : " << *it << std::endl;
    } else {
        std::cout << "Élément non trouvé" << std::endl;
    }

    return 0;
}
```

#### 5.3.3.2. Using with `map`

**Example:**

```cpp
#include <algorithm>
#include <map>
#include <iostream>

int main() {
    std::map<int, std::string> m = {{1, "un"}, {2, "deux"}, {3, "trois"}};
    
    // Utilisation de std::for_each pour afficher les paires clé-valeur
    std::for_each(m.begin(), m.end(), [](const std::pair<int, std::string>& p) {
        std::cout << p.first << ": " << p.second << std::endl;
    });

    return 0;
}
```

#### 5.3.3.3. Using with `set`

**Example:**

```cpp
#include <algorithm>
#include <set>
#include <iostream>

int main() {
    std::set<int> s = {3, 1, 4, 1, 5, 9};
    
    // Utilisation de std::for_each pour afficher les éléments du set
    std::for_each(s.begin(), s.end(), [](int n) {
        std::cout << n << " ";
    });
    std::cout << std::endl;

    return 0;
}
```

## 5.4. String and File Handling

String and file handling are common tasks in programming. In C++, the standard library provides powerful classes and functions for efficiently and intuitively manipulating strings and files.

### 5.4.1. String Handling

In C++, strings can be manipulated primarily using two approaches: C-style strings (arrays of `char`) and the `std::string` class from the standard library.

#### 5.4.1.1. C-Style Strings

C-style strings are arrays of characters terminated by a null character (`'\0'`).

**Example:**

```cpp
#include <iostream>
#include <cstring>

int main() {
    char chaineC[] = "Bonjour, le monde!";
    std::cout << "Chaîne de caractères C : " << chaineC << std::endl;

    // Longueur de la chaîne
    std::cout << "Longueur : " << std::strlen(chaineC) << std::endl;

    // Copier une chaîne
    char copie[50];
    std::strcpy(copie, chaineC);
    std::cout << "Copie : " << copie << std::endl;

    // Concaténer des chaînes
    char ajout[] = " Comment ça va ?";
    std::strcat(copie, ajout);
    std::cout << "Concaténation : " << copie << std::endl;

    return 0;
}
```

#### 5.4.1.2. The `std::string` Class

The `std::string` class offers a more convenient and safer way to manipulate strings.

**Example:**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string str = "Bonjour, le monde!";
    std::cout << "Chaîne de caractères std::string : " << str << std::endl;

    // Longueur de la chaîne
    std::cout << "Longueur : " << str.length() << std::endl;

    // Ajouter à la chaîne
    str += " Comment ça va ?";
    std::cout << "Ajout : " << str << std::endl;

    // Sous-chaîne
    std::string sousChaine = str.substr(8, 11);
    std::cout << "Sous-chaîne : " << sousChaine << std::endl;

    // Trouver une sous-chaîne
    size_t position = str.find("monde");
    if (position != std::string::npos) {
        std::cout << "\"monde\" trouvé à la position " << position << std::endl;
    }

    return 0;
}
```

### 5.4.2. File Handling

The C++ standard library provides classes for file manipulation, primarily `std::ifstream` for reading, `std::ofstream` for writing, and `std::fstream` for both.

#### 5.4.2.1. Reading Files

To read files, we use `std::ifstream`.

**Example:**

```cpp
#include <iostream>
#include <fstream>
#include <string>

int main() {
    std::ifstream fichier("exemple.txt");
    if (fichier.is_open()) {
        std::string ligne;
        while (std::getline(fichier, ligne)) {
            std::cout << ligne << std::endl;
        }
        fichier.close();
    } else {
        std::cerr << "Impossible d'ouvrir le fichier." << std::endl;
    }

    return 0;
}
```

#### 5.4.2.2. Writing Files

To write to files, we use `std::ofstream`.

**Example:**

```cpp
#include <iostream>
#include <fstream>

int main() {
    std::ofstream fichier("sortie.txt");
    if (fichier.is_open()) {
        fichier << "Bonjour, le monde!" << std::endl;
        fichier << "Écriture dans un fichier." << std::endl;
        fichier.close();
    } else {
        std::cerr << "Impossible d'ouvrir le fichier." << std::endl;
    }

    return 0;
}
```

#### 5.4.2.3. Reading and Writing Files

To read and write to files, we use `std::fstream`.

**Example:**

```cpp
#include <iostream>
#include <fstream>
#include <string>

int main() {
    std::fstream fichier("data.txt", std::ios::in | std::ios::out | std::ios::app);
    if (fichier.is_open()) {
        // Écriture dans le fichier
        fichier << "Nouvelle ligne de texte." << std::endl;

        // Repositionner le curseur au début pour la lecture
        fichier.seekg(0, std::ios::beg);

        // Lecture du fichier
        std::string ligne;
        while (std::getline(fichier, ligne)) {
            std::cout << ligne << std::endl;
        }

        fichier.close();
    } else {
        std::cerr << "Impossible d'ouvrir le fichier." << std::endl;
    }

    return 0;
}
```

### 5.4.3. Error Handling

When handling files, it is crucial to check for errors such as the inability to open a file, read errors, or write errors. The `is_open()`, `eof()`, `fail()`, `bad()`, and `good()` methods of `std::ifstream`, `std::ofstream`, and `std::fstream` are used to manage these errors.

**Example:**

```cpp
#include <iostream>
#include <fstream>

int main() {
    std::ifstream fichier("inexistant.txt");
    if (!fichier) {
        std::cerr << "Erreur d'ouverture du fichier." << std::endl;
        return 1;
    }

    std::string ligne;
    while (std::getline(fichier, ligne)) {
        if (fichier.bad()) {
            std::cerr << "Erreur de lecture." << std::endl;
            break;
        }
        std::cout << ligne << std::endl;
    }

    fichier.close();
    return 0;
}
```

## 5.5. Choosing a Container and Managing Iterators

### 5.5.1. Which Container?

| Need | Container | Notes |
|---|---|---|
| Sequence, general case | `std::vector` | Default choice: contiguous storage, very fast traversal, `push_back` in O(1) amortized |
| Fixed size known at compile time | `std::array` | No dynamic allocation |
| Frequent insertions and deletions at both ends | `std::deque` | Index access preserved |
| Dictionary, order not important | `std::unordered_map` | Hash table, average O(1) lookup |
| Sorted dictionary, ordered traversal, range queries | `std::map` | Balanced tree, O(log n) |
| Set of unique values | `std::unordered_set` / `std::set` | Same criteria as dictionaries |
| Small dictionary read much more often than modified | `std::flat_map` (C++23) | Contiguous storage, excellent locality |
| Stack, queue | `std::stack`, `std::queue` | Adaptors on top of another container |
| Linked list | `std::list` | Rarely the best choice: `std::vector`'s memory locality usually wins |

When in doubt, start with `std::vector` and change only after measurement (section 6.17).

### 5.5.2. Reserving and Constructing In Place

```cpp
#include <string>
#include <vector>

int main() {
    std::vector<std::string> noms;
    noms.reserve(1000);                   // évite les réallocations successives
    noms.emplace_back("Ada");             // construit l'élément directement dans le conteneur
    noms.push_back(std::string{"Linus"}); // construit puis déplace
    return static_cast<int>(noms.size());
}
```

### 5.5.3. Iterator Invalidations

An iterator, pointer, or reference to an element may become invalid after modifying the container:

- `std::vector`: any insertion that may reallocate invalidates all; `erase` invalidates elements after the erased position;
- `std::deque`: insertion at the ends invalidates iterators but not references;
- `std::map`, `std::set`, `std::list`: only the removed element is invalidated;
- `std::unordered_map`: rehashing invalidates iterators but not references.

Classic incorrect code:

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it % 2 == 0) {
        v.erase(it);   // it est invalidé : comportement indéfini à l'itération suivante
    }
}
```

Correct form:

```cpp
#include <algorithm>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3, 4, 5, 6};
    std::erase_if(v, [](int x) { return x % 2 == 0; });          // C++20
    // avant C++20, idiome erase-remove :
    // v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());
    return static_cast<int>(v.size());
}
```

AddressSanitizer (section 1.2.4) detects most of these errors at runtime; libstdc++'s debug iterators (`-D_GLIBCXX_DEBUG`) and library hardening (`-D_GLIBCXX_ASSERTIONS`) flag others at the time of the invalid access.

# 6. Advanced Development

## 6.1. Generic Programming with Templates

Generic programming allows writing functions and classes that can work with any data type. In C++, this is achieved using templates. Templates enable reusable and flexible code that can be used with different data types without redundancy.

### 6.1.1. Function Templates

Function templates allow defining generic functions that can accept arguments of different types.

#### 6.1.1.1. Declaration and Definition

**Syntax:**

```cpp
template <typename T>
T nomDeLaFonction(T param1, T param2);
```

**Example:**

```cpp
#include <iostream>

// Template de fonction pour retourner le maximum de deux valeurs
template <typename T>
T maximum(T a, T b) {
    return (a > b) ? a : b;
}

int main() {
    std::cout << "Maximum de 3 et 7 : " << maximum(3, 7) << std::endl;          // Utilisation avec des entiers
    std::cout << "Maximum de 3.5 et 2.1 : " << maximum(3.5, 2.1) << std::endl;  // Utilisation avec des flottants
    std::cout << "Maximum de 'a' et 'b' : " << maximum('a', 'b') << std::endl;  // Utilisation avec des caractères

    return 0;
}
```

In this example, the `maximum` function is defined as a template and can be used with different data types (int, double, char).

### 6.1.2. Class Templates

Class templates allow defining generic classes that can work with different data types.

#### 6.1.2.1. Declaration and Definition

**Syntax:**

```cpp
template <typename T>
class NomDeLaClasse {
    // Membres de la classe
};
```

**Example:**

```cpp
#include <iostream>

// Template de classe pour une paire de valeurs
template <typename T>
class Paire {
private:
    T premier, second;

public:
    Paire(T a, T b) : premier(a), second(b) {}

    T getPremier() const {
        return premier;
    }

    T getSecond() const {
        return second;
    }
};

int main() {
    Paire<int> paireInt(1, 2);
    std::cout << "Paire d'entiers : (" << paireInt.getPremier() << ", " << paireInt.getSecond() << ")" << std::endl;

    Paire<double> paireDouble(1.1, 2.2);
    std::cout << "Paire de doubles : (" << paireDouble.getPremier() << ", " << paireDouble.getSecond() << ")" << std::endl;

    Paire<char> paireChar('a', 'b');
    std::cout << "Paire de caractères : (" << paireChar.getPremier() << ", " << paireChar.getSecond() << ")" << std::endl;

    return 0;
}
```

In this example, the `Paire` class is defined as a template and can be used with different data types.

### 6.1.3. Non-Type Templates

Non-type templates use parameters that are not types but constant values.

#### 6.1.3.1. Declaration and Definition

**Syntax:**

```cpp
template <typename T, int N>
class NomDeLaClasse {
    // Membres de la classe
};
```

**Example:**

```cpp
#include <iostream>

// Template de classe pour un tableau fixe
template <typename T, int N>
class Tableau {
private:
    T elements[N];

public:
    void setElement(int index, T value) {
        if (index >= 0 && index < N) {
            elements[index] = value;
        }
    }

    T getElement(int index) const {
        if (index >= 0 && index < N) {
            return elements[index];
        }
        return T(); // Retourne une valeur par défaut si l'index est invalide
    }

    int getSize() const {
        return N;
    }
};

int main() {
    Tableau<int, 5> tableauInt;
    tableauInt.setElement(0, 10);
    tableauInt.setElement(1, 20);

    for (int i = 0; i < tableauInt.getSize(); i++) {
        std::cout << "Element " << i << ": " << tableauInt.getElement(i) << std::endl;
    }

    return 0;
}
```

In this example, the `Tableau` class is defined as a template with a non-type parameter for the array size.

### 6.1.4. Templates and Specialization

Template specialization allows defining specific implementations for certain data types.

#### 6.1.4.1. Full Specialization

**Syntax:**

```cpp
template <>
class NomDeLaClasse<type_specifique> {
    // Membres de la classe pour le type spécifique
};
```

**Example:**

```cpp
#include <iostream>

// Template de classe général
template <typename T>
class Affichage {
public:
    void afficher(const T& valeur) {
        std::cout << "Valeur : " << valeur << std::endl;
    }
};

// Spécialisation de template pour les chaînes de caractères
template <>
class Affichage<std::string> {
public:
    void afficher(const std::string& valeur) {
        std::cout << "Chaîne de caractères : " << valeur << std::endl;
    }
};

int main() {
    Affichage<int> affichageInt;
    affichageInt.afficher(42);

    Affichage<std::string> affichageString;
    affichageString.afficher("Bonjour");

    return 0;
}
```

In this example, the `Affichage` class is specialized for `std::string` to provide a specific implementation for displaying character strings.

### 6.1.5. Templates and Inheritance

Templates can also be used with inheritance to create generic and reusable classes.

**Example:**

```cpp
#include <iostream>

// Template de classe de base
template <typename T>
class Base {
protected:
    T valeur;

public:
    Base(T v) : valeur(v) {}

    void afficher() const {
        std::cout << "Valeur : " << valeur << std::endl;
    }
};

// Template de classe dérivée
template <typename T>
class Derivee : public Base<T> {
public:
    Derivee(T v) : Base<T>(v) {}

    void afficherDouble() const {
        std::cout << "Double valeur : " << this->valeur * 2 << std::endl;
    }
};

int main() {
    Derivee<int> d(5);
    d.afficher();
    d.afficherDouble();

    return 0;
}
```

In this example, the `Derivee` class inherits from the `Base` class and adds a method to display the double of the value.

## 6.2. Exception Handling

Exception handling in C++ allows for structured and robust error and exceptional condition management. Exceptions provide a mechanism to signal and handle errors without cluttering the main code with error checks. This section details the basic concepts of exception handling, including syntax, exception types, and best practices.

### 6.2.1. Basic Concepts

Exceptions in C++ are used to handle errors or unexpected situations that occur during program execution. When an error occurs, an exception is thrown (`throw`) and can be caught (`catch`) for processing.

#### 6.2.1.1. Throwing an Exception

To throw an exception, the `throw` keyword is used followed by the exception object.

**Syntax:**

```cpp
throw objet_exception;
```

**Example:**

```cpp
#include <iostream>

void verifierValeur(int valeur) {
    if (valeur < 0) {
        throw std::invalid_argument("Valeur négative non permise");
    }
}

int main() {
    try {
        verifierValeur(-1);
    } catch (const std::invalid_argument& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

#### 6.2.1.2. Catching an Exception

To catch and handle an exception, `try` and `catch` blocks are used.

**Syntax:**

```cpp
try {
    // Code susceptible de lancer une exception
} catch (const type_exception& e) {
    // Traitement de l'exception
}
```

**Example:**

```cpp
try {
    verifierValeur(-1);
} catch (const std::invalid_argument& e) {
    std::cerr << "Exception: " << e.what() << std::endl;
}
```

### 6.2.2. Exception Types

In C++, exceptions can be of any type, but it is common to use classes derived from `std::exception`, which is the base class for standard exceptions.

#### 6.2.2.1. std::exception

The `std::exception` class is the base class for all standard exceptions in C++. It provides the `what()` method, which returns an error description.

**Example:**

```cpp
#include <iostream>
#include <exception>

int main() {
    try {
        throw std::exception();
    } catch (const std::exception& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

#### 6.2.2.2. std::runtime_error

`std::runtime_error` is an exception class used to signal runtime errors.

**Example:**

```cpp
#include <iostream>
#include <stdexcept>

int main() {
    try {
        throw std::runtime_error("Erreur d'exécution");
    } catch (const std::runtime_error& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

#### 6.2.2.3. std::invalid_argument

`std::invalid_argument` is an exception class used to signal invalid arguments passed to a function.

**Example:**

```cpp
#include <iostream>
#include <stdexcept>

void verifierValeur(int valeur) {
    if (valeur < 0) {
        throw std::invalid_argument("Valeur négative non permise");
    }
}

int main() {
    try {
        verifierValeur(-1);
    } catch (const std::invalid_argument& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

### 6.2.3. Custom Exception Handling

It is possible to define custom exception classes by deriving from `std::exception` or one of its subclasses.

**Example:**

```cpp
#include <iostream>
#include <exception>

class MaException : public std::exception {
public:
    const char* what() const noexcept override {
        return "Une erreur personnalisée est survenue";
    }
};

int main() {
    try {
        throw MaException();
    } catch (const MaException& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

### 6.2.4. Exception Propagation

Exceptions can be propagated through functions until they are caught by a `catch` block. This allows delegating error handling to higher levels of the code.

**Example:**

```cpp
#include <iostream>
#include <stdexcept>

void niveauBas() {
    throw std::runtime_error("Erreur au niveau bas");
}

void niveauIntermediaire() {
    niveauBas();
}

int main() {
    try {
        niveauIntermediaire();
    } catch (const std::exception& e) {
        std::cerr << "Exception: " << e.what() << std::endl;
    }
    return 0;
}
```

### 6.2.5. Using `noexcept`

The `noexcept` keyword is used to indicate that a function does not throw exceptions. This can help the compiler optimize the code.

**Example:**

```cpp
void fonctionNoexcept() noexcept {
    // Code qui ne lance pas d'exception
}
```

### 6.2.6. Best Practices for Exception Handling

- **Use exceptions for exceptional errors**: Do not use exceptions for normal flow control.
- **Catch exceptions by const reference**: This avoids unnecessary copies and allows correct handling of subclasses.
- **Provide clear error messages**: Use the `what()` method to give detailed information about the error.
- **Clean up resources**: Use RAII (Resource Acquisition Is Initialization) to ensure resources are released even in the event of an exception.
- **Propagate exceptions when necessary**: Allow exceptions to be caught by a higher level if they cannot be properly handled at a lower level.

## 6.3. Namespaces

Namespaces in C++ are used to organize code and avoid naming conflicts. They allow grouping declarations of classes, functions, variables, and other entities under a single logical name. This is particularly useful in large projects where the same names might be used in different parts of the code.

### 6.3.1. Declaring and Using Namespaces

A namespace is declared using the `namespace` keyword, followed by the namespace name and a block containing the declarations.

#### 6.3.1.1. Declaring a Namespace

**Syntax:**

```cpp
namespace NomEspaceDeNoms {
    // Déclarations de classes, fonctions, variables, etc.
}
```

**Example:**

```cpp
namespace Math {
    const double PI = 3.14159;

    double carre(double x) {
        return x * x;
    }
}
```

#### 6.3.1.2. Using Elements from a Namespace

To access elements from a namespace, we use the scope resolution operator `::`.

**Example:**

```cpp
#include <iostream>

int main() {
    std::cout << "PI : " << Math::PI << std::endl;
    std::cout << "Carré de 5 : " << Math::carre(5) << std::endl;
    return 0;
}
```

### 6.3.2. The `std` Namespace

The `std` (standard) namespace is used by the C++ Standard Library. All entities of the standard library, such as classes, functions, and objects, are defined within this namespace.

**Example:**

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    for (const auto& elem : v) {
        std::cout << elem << " ";
    }
    std::cout << std::endl;
    return 0;
}
```

### 6.3.3. `using` Directives

`using` directives allow avoiding the use of the scope resolution operator `::` every time we access elements from a namespace.

#### 6.3.3.1. `using` Directive for a Specific Entity

**Syntax:**

```cpp
using NomEspaceDeNoms::NomEntite;
```

**Example:**

```cpp
#include <iostream>
using std::cout;

int main() {
    cout << "Bonjour, le monde!" << std::endl;
    return 0;
}
```

#### 6.3.3.2. `using` Directive for an Entire Namespace

**Syntax:**

```cpp
using namespace NomEspaceDeNoms;
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Bonjour, le monde!" << endl;
    return 0;
}
```

### 6.3.4. Nested Namespaces

Namespaces can be nested to create a logical hierarchy of names.

**Example:**

```cpp
#include <iostream>

namespace Entreprise {
    namespace Projet {
        void afficherMessage() {
            std::cout << "Message du projet de l'entreprise" << std::endl;
        }
    }
}

int main() {
    Entreprise::Projet::afficherMessage();
    return 0;
}
```

### 6.3.5. Namespace Aliases

Namespace aliases allow creating shorter or more meaningful names for namespaces.

**Syntax:**

```cpp
namespace Alias = NomEspaceDeNoms;
```

**Example:**

```cpp
namespace CompteRendu = Entreprise::Projet;

int main() {
    CompteRendu::afficherMessage();
    return 0;
}
```

### 6.3.6. Best Practices with Namespaces

- **Use namespaces for large libraries and projects**: This helps organize code and avoid naming conflicts.
- **Avoid `using` directives in headers**: To prevent naming conflicts in files that include these headers.
- **Prefer namespace aliases for clarity and simplicity**: Aliases allow reducing the length of names while maintaining code readability.
- **Use meaningful namespace names**: Namespace names should reflect the logical structure and organization of the project.

## 6.4. Concurrency and Multithreading

Concurrency allows multiple tasks to progress during the same period. It is useful for exploiting multiple cores, hiding I/O waits, or structuring certain reactive systems. It also introduces a category of difficult bugs: **data races**, deadlocks, starvation, and memory ordering issues.

### 6.4.1. `std::thread` and `std::jthread`

Since C++11, `std::thread` represents a native thread. A `std::thread` that is still *joinable* at destruction causes `std::terminate()`, requiring always to call `join()` or `detach()`.

C++20 introduces `std::jthread`, which is generally safer: it automatically performs the `join` and integrates an interruption mechanism.

```cpp
#include <chrono>
#include <iostream>
#include <thread>

using namespace std::chrono_literals;

int main() {
    std::jthread worker([] {
        std::this_thread::sleep_for(100ms);
        std::cout << "Travail terminé\n";
    });
} // join automatique
```

For new code, `std::jthread` is often preferable to `std::thread` when a dedicated thread is truly necessary.

### 6.4.2. Cooperative Stop with `std::stop_token`

```cpp
#include <chrono>
#include <iostream>
#include <stop_token>
#include <thread>

using namespace std::chrono_literals;

int main() {
    std::jthread worker([](std::stop_token stop) {
        while (!stop.stop_requested()) {
            std::cout << "." << std::flush;
            std::this_thread::sleep_for(100ms);
        }
    });

    std::this_thread::sleep_for(350ms);
    worker.request_stop();
}
```

The stop request is **cooperative**: the worker code must observe the token and exit cleanly.

### 6.4.3. Data Race

A data race occurs when multiple threads concurrently access the same memory location, at least one access is a write, and no appropriate synchronization orders these accesses. A data race results in **undefined behavior**.

Incorrect code:

```cpp
int compteur = 0;

// Deux threads exécutent ceci en même temps : data race.
for (int i = 0; i < 1000; ++i) {
    ++compteur;
}
```

### 6.4.4. Mutex and RAII Locking

```cpp
#include <mutex>
#include <vector>

class Journal {
public:
    void ajouter(int valeur) {
        std::lock_guard verrou{mutex_};
        valeurs_.push_back(valeur);
    }

private:
    std::mutex mutex_;
    std::vector<int> valeurs_;
};
```

`std::lock_guard` automatically releases the mutex, including when an exception traverses the scope.

To lock multiple mutexes without creating an inconsistent order:

```cpp
std::scoped_lock verrou{mutex_a, mutex_b};
```

### 6.4.5. `std::condition_variable`

A condition variable allows a thread to wait for a shared state to become true without busy-waiting.

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>

std::mutex mutex;
std::condition_variable cv;
std::queue<int> file;
bool termine = false;

void consommateur() {
    std::unique_lock verrou{mutex};
    cv.wait(verrou, [] { return !file.empty() || termine; });

    if (!file.empty()) {
        const int valeur = file.front();
        file.pop();
        // traiter valeur
    }
}
```

Always use a **predicate** with `wait` to properly handle spurious wakeups.

### 6.4.6. Atomics

For a simple data type, an atomic type can avoid using a mutex:

```cpp
#include <atomic>

std::atomic<int> compteur{0};

void incrementer() {
    compteur.fetch_add(1, std::memory_order_relaxed);
}
```

`memory_order_relaxed` guarantees atomicity but does not add synchronization with other data. Memory ordering is an advanced topic: use the default order (`seq_cst`) or a higher-level abstraction until you have demonstrated the need for a less strict optimization.

### 6.4.7. Futures and asynchronous tasks

```cpp
#include <future>
#include <iostream>

int calcul_lourd() {
    return 42;
}

int main() {
    auto resultat = std::async(std::launch::async, calcul_lourd);
    std::cout << resultat.get() << '\n';
}
```

`std::future` carries either a value or the exception thrown by the task.

### 6.4.8. Concurrency best practices

- Minimize shared mutable state;
- Prefer message passing and immutable objects when possible;
- Do not use `detach()` by default;
- Document ownership and shutdown protocol;
- Lock using RAII;
- Establish a locking order or use `std::scoped_lock`;
- Test with ThreadSanitizer when the platform supports it;
- Measure before parallelizing: more threads do not automatically mean better performance.

## 6.5. Move semantics and value categories

Move semantics, introduced in C++11, is fundamental to understanding modern C++. It allows **transferring** resources instead of copying them.

### 6.5.1. Lvalue and rvalue

Simplified:

- an **lvalue** typically refers to an identifiable and reusable object;
- an **rvalue** often represents a temporary value or a value whose resources can be transferred.

```cpp
#include <string>
#include <utility>

std::string nom = "Ada";              // nom est une lvalue
std::string copie = nom;              // copie
std::string deplace = std::move(nom); // autorise le déplacement
```

`std::move` **does not move anything by itself**: it converts its argument into an expression that can select a move operation.

After a move, the source object remains **valid but in an unspecified state**, unless the type provides a more precise guarantee.

### 6.5.2. Rule of Zero

When a class is composed of members that correctly manage their own resources (`std::string`, `std::vector`, `std::unique_ptr`, ...), the best strategy is often to declare **no** destructor, copy constructor, or move constructor.

```cpp
#include <string>
#include <vector>

class Utilisateur {
public:
    std::string nom;
    std::vector<int> scores;
};
```

This is the **Rule of Zero**.

### 6.5.3. Rule of Three and Rule of Five

A class that directly manages a low-level resource may need to define:

- destructor;
- copy constructor;
- copy assignment operator;
- move constructor;
- move assignment operator.

But first, consider whether an existing RAII type should handle this instead.

### 6.5.4. Perfect forwarding

In generic code, `std::forward` preserves the value category of an argument:

```cpp
#include <utility>

template <class F, class T>
decltype(auto) appliquer(F&& f, T&& valeur) {
    return std::forward<F>(f)(std::forward<T>(valeur));
}
```

This mechanism is powerful but unnecessary in most application code. It appears mainly in generic libraries and factories.

## 6.6. Lambdas and callable objects

Lambdas have become a central tool in modern C++, especially with algorithms and ranges.

```cpp
#include <vector>

int main() {
    std::vector<int> valeurs{1, 2, 3, 4, 5};

    std::erase_if(valeurs, [](int valeur) {   // supprime les valeurs paires
        return valeur % 2 == 0;
    });
}
```

### 6.6.1. Captures

```cpp
int seuil = 10;

auto superieur = [seuil](int valeur) {
    return valeur > seuil;
};
```

- `[seuil]` captures the threshold by value.
- `[&seuil]` captures the threshold by reference.
- `[=]` : implicit capture by value;
- `[&]` : implicit capture by reference.

Prefer explicit captures when lifetime becomes non-trivial, especially in asynchronous contexts.

### 6.6.2. Generic lambdas

```cpp
auto additionner = [](const auto& a, const auto& b) {
    return a + b;
};
```

### 6.6.3. `std::function` and alternatives

`std::function` provides a convenient type-erasure mechanism for storing various callable types under a single interface:

```cpp
#include <functional>

std::function<int(int, int)> operation =
    [](int a, int b) { return a + b; };
```

It can lead to allocation or indirection cost. For internal generic code, a template or `auto` is often lighter. C++23 also adds `std::move_only_function` for non-copyable callables.

## 6.7. Concepts and Constraints — C++20

**Concepts** allow expressing template constraints directly in the interface. They replace many hard-to-read SFINAE usages.

```cpp
#include <concepts>

template <std::integral T>
T doubler(T valeur) {
    return valeur * 2;
}
```

Form with `requires`:

```cpp
#include <concepts>

template <class T>
requires std::floating_point<T>
T moyenne(T a, T b) {
    return (a + b) / T{2};
}
```

### 6.7.1. Custom Concept

```cpp
#include <concepts>

template <class T>
concept Additionnable = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
};

template <Additionnable T>
T somme(T a, T b) {
    return a + b;
}
```

Concepts improve:

- interface readability;
- compiler diagnostics;
- implicit documentation of template expectations.

## 6.8. Ranges and Views — C++20/C++23

The ranges library allows composing transformations without explicitly writing all the iterator mechanics.

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> valeurs{1, 2, 3, 4, 5, 6};

    auto resultat = valeurs
        | std::views::filter([](int x) { return x % 2 == 0; })
        | std::views::transform([](int x) { return x * x; });

    for (int x : resultat) {
        std::cout << x << ' ';
    }
}
```

A **view** is typically lazy: it describes a transformation and computes elements only when they are traversed.

### 6.8.1. Ranges Algorithms

```cpp
#include <algorithm>
#include <vector>

int main() {
    std::vector<int> valeurs{4, 1, 3, 2};
    std::ranges::sort(valeurs);                       // pas de couple begin()/end()
    auto pos = std::ranges::find(valeurs, 3);
    return pos != valeurs.end() ? 0 : 1;
}
```

The ranges model simplifies some `begin()` / `end()` pairs and better expresses intent.

### 6.8.2. View Lifetime

A view can reference an existing object, so it's important to ensure that object lives long enough. Avoid keeping a view to a temporary when the API doesn't guarantee safe usage.

## 6.9. Vocabulary Types: `optional`, `variant`, and `expected`

### 6.9.1. `std::optional`

Use `std::optional<T>` when a value can legitimately be absent.

```cpp
#include <optional>
#include <string>

std::optional<int> trouver_age(const std::string& nom) {
    if (nom == "Ada") {
        return 36;
    }
    return std::nullopt;
}
```

### 6.9.2. `std::variant`

`std::variant` represents a value that belongs to a closed set of types:

```cpp
#include <string>
#include <variant>

using Valeur = std::variant<int, double, std::string>;
```

Unlike a traditional C union, `std::variant` knows the active type.

### 6.9.3. `std::expected` — C++23

`std::expected<T, E>` represents either a result or an expected error:

```cpp
#include <charconv>
#include <expected>
#include <string_view>

std::expected<int, std::string_view> convertir(std::string_view texte) {
    int valeur{};
    const auto [ptr, ec] = std::from_chars(
        texte.data(), texte.data() + texte.size(), valeur
    );

    if (ec != std::errc{} || ptr != texte.data() + texte.size()) {
        return std::unexpected("entier invalide");
    }
    return valeur;
}
```

Exceptions and `std::expected` are not absolute competing solutions:

- exceptions suit well for errors that break the normal flow and must propagate through multiple layers;
- `expected` suits well for operations where failure is part of the normal contract and must be handled explicitly.

## 6.10. `std::span`, `std::string_view`, and Non-Owning Views

A non-owning view allows reading data without copying, but does not extend the lifetime of the data.

### 6.10.1. `std::span`

```cpp
#include <span>

int somme(std::span<const int> valeurs) {
    int total = 0;
    for (int v : valeurs) {
        total += v;
    }
    return total;
}
```

This function naturally accepts a `std::array`, a `std::vector`, or a compatible contiguous range.

### 6.10.2. `std::string_view`

```cpp
#include <string_view>

bool commence_par_http(std::string_view texte) {
    return texte.starts_with("http://") || texte.starts_with("https://");
}
```

Never return a `string_view` that references a local string destroyed upon function exit.

## 6.11. Modern Standard Library: Formatting, Time, and Filesystem

### 6.11.1. `std::format` and `std::print`

C++20 provides `std::format`, and C++23 adds `<print>`:

```cpp
#include <print>
#include <string>

int main() {
    std::string nom = "Ada";
    std::println("Bonjour {}, réponse = {}", nom, 42);
}
```

The exact support for `<print>` depends on the standard library version, not just the compiler.

### 6.11.2. `std::chrono`

```cpp
#include <chrono>
#include <thread>

using namespace std::chrono_literals;

std::this_thread::sleep_for(250ms);
```

The `std::chrono` types make units explicit and avoid ambiguous integer-based interfaces.

### 6.11.3. `std::filesystem`

```cpp
#include <filesystem>
#include <iostream>

namespace fs = std::filesystem;

int main() {
    for (const auto& entree : fs::directory_iterator{"."}) {
        std::cout << entree.path() << '\n';
    }
}
```

## 6.12. Coroutines — C++20

A coroutine is a function that can suspend its execution and resume later. The language provides three keywords:

- `co_await`;
- `co_yield`;
- `co_return`.

C++20 standardizes the **mechanism**, but does not provide a universal asynchronous runtime on its own. A coroutine depends on a return type and a `promise_type` that define its behavior.

C++23 introduces, among other things, `std::generator`, which leverages coroutines to produce a lazy sequence, but its support in standard libraries may remain incomplete depending on the toolchain.

Typical uses:

- generators;
- asynchronous I/O;
- pipelines;
- game engines;
- event-driven systems.

A coroutine is **not necessarily a thread** and does not automatically imply parallelism.

## 6.13. Modules — C++20

Modules aim to reduce certain problems of the traditional `#include` model: compilation time, textual dependencies, and macros crossing boundaries.

Simplified interface:

```cpp
export module calcul;

export int addition(int a, int b) {
    return a + b;
}
```

Usage:

```cpp
import calcul;

int main() {
    return addition(20, 22) == 42 ? 0 : 1;
}
```

> [!warning]
> As of 2026, module support still depends heavily on the compiler, its version, the standard library, and the build system. Exact commands differ between GCC, Clang, and MSVC. It is necessary to test the targeted build chain before imposing modules on a cross-platform project.

With GCC 16, modules remain enabled via the `-fmodules` option and the standard module `std` (C++23, `import std;`) is prepared with `--compile-std-module`. CMake can describe module units since version 3.28 (`target_sources(cible PUBLIC FILE_SET CXX_MODULES FILES ...)`) with Ninja and Visual Studio generators.

Therefore, classic headers and include guards remain essential to know.

## 6.14. Major Features of C++23

C++23 is a significant incremental evolution of C++20. Among the useful additions:

- `std::expected`;
- `std::print` / `std::println`;
- `std::mdspan` for representing multidimensional views;
- `std::flat_map` and `std::flat_set`;
- `std::generator`;
- `std::move_only_function`;
- new ranges operations and new view adaptors;
- `if consteval`;
- `this` deduction (*explicit object parameter*);
- improved `constexpr`;
- new library tools around tuples, strings, and containers.

### 6.14.1. Example of `std::mdspan`

`std::mdspan` is a **non-owning** multidimensional view on existing memory:

```cpp
#include <mdspan>
#include <vector>

int main() {
    std::vector<int> donnees(12);
    std::mdspan matrice(donnees.data(), 3, 4);   // vue 3 × 4 sur les 12 entiers
    matrice[1, 2] = 42;                          // opérateur [] multidimensionnel (C++23)
    return donnees[1 * 4 + 2] == 42 ? 0 : 1;
}
```

Check whether the **standard library** you use (`libstdc++`, `libc++` or `MSVC STL`) supports each C++23 component.

## 6.15. C++26 Preview

Technical work on C++26 concluded on March 28, 2026 (WG21 meeting in London); the document is submitted for approval voting by national bodies (*Draft International Standard*) and its publication by ISO is expected by the end of 2026. The standard's content will therefore no longer change, but it is important to distinguish:

- what the C++26 text specifies;
- what the compiler **and** its standard library actually implement;
- what is only enabled by an explicit option (`-freflection`, `-fcontracts`, `-fmodules`, ...).

Among the major C++26 advancements:

- **contracts**: runtime-checked preconditions `pre`, postconditions `post`, and assertions `contract_assert`;
- **static reflection** (`^^T`, `<meta>`): compile-time introspection and code generation;
- **asynchronous execution** `std::execution` (the *senders/receivers* model);
- new containers `std::inplace_vector` and `std::hive`;
- `std::optional<T&>`, `std::function_ref`, `std::copyable_function`;
- SIMD library (`<simd>`) and linear algebra (`<linalg>`);
- concurrency tools such as hazard pointers and RCU;
- standard library hardening and reclassification of some undefined behaviors as "erroneous behaviors," for example, reading an uninitialized variable;
- new `constexpr` possibilities.

Example of contracts, compilable with GCC 16.1 (`-std=c++26 -fcontracts`):

```cpp
#include <cmath>

double racine(double x)
    pre (x >= 0.0)          // précondition : vérifiée avant l'appel
    post (r : r >= 0.0)     // postcondition : r désigne la valeur retournée
{
    return std::sqrt(x);
}
```

A contract expresses a **programming error** (incorrect call); it does not replace exceptions or `std::expected`, which handle expected runtime failures.

### 6.15.1. Avoid Writing "C++26" Code Blindly

Before using a recent feature:

1. verify the status of the proposal;
2. verify compiler support;
3. verify standard library support;
4. verify CI and production platforms;
5. optionally test a feature macro.

Example:

```cpp
#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202202L
// fonctionnalité disponible
#endif
```

**Feature-test macros** are preferable to a simple compiler version check.

## 6.16. Undefined behavior and memory safety

C++ allows operations very close to the hardware. Some errors do not produce an exception: they cause **undefined behavior (UB)**, meaning the standard no longer specifies the program's behavior.

Classic examples:

- out-of-bounds access;
- dereferencing an invalid pointer;
- use-after-free;
- signed integer overflow;
- data race;
- using certain indeterminate values;
- violation of lifetime or aliasing rules.

### 6.16.1. Prevention

- prefer types that express lifetime and ownership;
- use `std::span` instead of a pointer + size pair when possible;
- prefer `std::vector` and `std::array` over manual arrays;
- compile with high warning levels;
- test with ASan/UBSan/TSan;
- use `clang-tidy` and static analysis;
- perform fuzzing on parsers and untrusted inputs;
- review with the C++ Core Guidelines.

## 6.17. Performance: measure before optimizing

C++ allows fine-grained optimizations, but premature optimization often makes code more complex without measurable benefit.

### 6.17.1. Debug and Release Builds

With CMake:

```bash
cmake -S . -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug

cmake -S . -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

For multi-configuration generators, configuration selection is done differently; do not assume `CMAKE_BUILD_TYPE` applies everywhere.

### 6.17.2. Benchmarking

A benchmark must:

- isolate what is being measured;
- prevent the compiler from eliminating the work;
- be repeated;
- account for warmups and variance;
- compare equivalent builds.

Google Benchmark is a common library to automate this process.

### 6.17.3. Profiling

Common tools under Linux:

```bash
perf record ./programme
perf report
```

Valgrind remains useful for certain diagnostics, but ASan is often faster during development. The tools do not replace each other: each observes a different class of problems.

## 6.18. Quality: formatting, static analysis, and tests

### 6.18.1. `clang-format`

```bash
clang-format -i src/*.cpp include/monprojet/*.hpp
```

Storing a `.clang-format` at the root ensures consistent formatting across developers and CI.

### 6.18.2. `clang-tidy`

```bash
clang-tidy src/main.cpp -- -std=c++23
```

On a CMake project, exporting the compilation database greatly improves accuracy:

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
clang-tidy -p build src/main.cpp
```

### 6.18.3. Tests

A test should verify the **observable contract** rather than internal implementation. Common frameworks include GoogleTest, Catch2, and doctest.

With CMake/CTest:

```cmake
include(CTest)
enable_testing()

add_executable(test_calcul tests/test_calcul.cpp)
target_link_libraries(test_calcul PRIVATE monprojet)
add_test(NAME calcul COMMAND test_calcul)
```

Then:

```bash
ctest --test-dir build --output-on-failure
```

# 7. Practical Projects and Applications

The following projects should be implemented using a modern build chain, enabled warnings, and a clean Git history. The goal is to practice both **design** and syntax.

## 7.1. Project 1 — Console Task Manager

### Objectives

Put into practice:

- classes and encapsulation;
- `std::vector`;
- `std::string`;
- `std::chrono`;
- algorithms/ranges;
- file reading/writing;
- tests;
- CMake.

### Minimum Features

The program must allow:

1. creating a task;
2. listing tasks;
3. marking a task as completed;
4. deleting a task;
5. filtering tasks by status;
6. saving data;
7. reloading data on startup.

Starting template:

```cpp
#pragma once

#include <cstdint>
#include <string>

struct Tache {
    std::uint64_t id{};
    std::string titre;
    bool terminee{false};
};
```

Storage can initially use a simple text format. The exercise is to separate:

- domain;
- persistence;
- user interface.

### Quality Criteria

- no raw pointer ownership;
- no mutable global variables;
- user input errors handled;
- tests on domain operations;
- out-of-source build;
- compilation without warnings with the chosen profile.

## 7.2. Project 2 — File Indexer

Create a tool that traverses a directory and produces statistics:

- number of files;
- total size;
- most frequent extensions;
- largest files;
- search by extension or pattern.

Concepts to use:

- `std::filesystem`;
- `std::error_code` or exceptions;
- ranges/algorithms;
- `std::unordered_map`;
- non-owning views when relevant;
- tests on a temporary directory.

### Extension

Parallelize **only after measurement** certain expensive operations. Compare the sequential and concurrent versions.

## 7.3. Project 3 — Concurrent Work Queue

Build a small work queue with:

- multiple workers;
- cooperative shutdown;
- wait without busy-waiting;
- error propagation;
- concurrency tests.

A first version can use:

- `std::jthread`;
- `std::mutex`;
- `std::condition_variable`;
- `std::queue`;
- `std::stop_token`.

The project must explicitly answer the questions:

- who owns the workers?
- how is the shutdown triggered?
- what happens to remaining tasks?
- how are exceptions observed?
- which data is protected by which mutex?

## 7.4. Optional Graphical Project

For a cross-platform graphical application, **Qt 6** is a common solution in C++. The goal is not to learn all of Qt, but to connect an interface to an already tested C++ domain.

Recommended architecture:

```text
UI Qt
  ↓
services applicatifs
  ↓
domaine C++ indépendant de Qt
  ↓
persistance
```

Avoid placing all business logic directly in interface callbacks.

## 7.5. Final Project — Complete C++ Application

The final project must include at least:

- C++20 or C++23;
- CMake target-based;
- automated tests;
- RAII;
- STL and algorithms/ranges;
- consistent error handling;
- persistence or network interaction;
- architecture documentation;
- CI compiling with at least one additional compiler if possible.

### Example Topic

A local corpus manager:

- file indexing;
- metadata;
- search;
- cache;
- asynchronous tasks;
- result export.

The project can then serve as a basis for extensions: graphical interface, HTTP server, database, or intensive computation.

## 7.6. Progressive Practical Exercises

### Lab 1 — Compilation and Diagnostics

Compile deliberately imperfect code with multiple warning levels and explain each diagnostic.

### Lab 2 — Values, References, and Lifetimes

Write several functions using value, `const&`, `&`, and move; justify the choice of each signature.

### Lab 3 — RAII

Write a class that manages a simple resource, then replace its manual management with a standard abstraction and compare.

### Lab 4 — STL and Algorithms

Transform a program based on indexed loops into a version using algorithms and ranges.

### Lab 5 — Templates and Concepts

Write an unconstrained generic function, observe its diagnostics on an incompatible type, then introduce a concept.

### Lab 6 — Error Handling

Implement the same operation with exceptions then with `std::expected` and compare the contracts.

### Lab 7 — Concurrency

Create a correctly synchronized producer/consumer, then verify the program with ThreadSanitizer.

### Lab 8 — Tests and CMake

Create a library, an executable, and a separate test target with CTest.

### Lab 9 — Dynamic Analysis

Deliberately introduce an out-of-bounds access and a use-after-free in an isolated exercise, then find them with ASan.

### Lab 10 — Final Project

Assemble previous concepts and document design choices, ownership, error handling, and build.

# 8. Conclusion and Resources for Further Learning

## 8.1. Best Practices for C++ Development

To write clean, maintainable, and efficient C++ code, it is essential to follow good development practices. These practices cover various aspects of coding, from memory management to code structure, including the use of the standard library and debugging techniques.

### 8.1.1. Use of the Standard Library

The C++ Standard Library (STL) provides a vast collection of classes and functions for common tasks. Using this library instead of writing custom code can improve code robustness and maintainability.

**Example:**

- Use `std::vector` instead of dynamic arrays.
- Use `std::string` for string manipulation.
- Use `std::unique_ptr` and `std::shared_ptr` for memory management.

### 8.1.2. Memory Management

Correct memory management is crucial in C++. Memory leaks and invalid accesses can lead to unpredictable behavior and crashes.

#### 8.1.2.1. Use of Smart Pointers

Smart pointers (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`) help manage object lifetimes and prevent memory leaks.

**Example:**

```cpp
#include <iostream>
#include <memory>

void utiliserPointeurIntelligent() {
    std::unique_ptr<int> ptr = std::make_unique<int>(42);
    std::cout << *ptr << std::endl;
} // ptr est automatiquement détruit ici
```

#### 8.1.2.2. RAII (Resource Acquisition Is Initialization)

RAII is a technique that ensures resources are released when the objects owning them are destroyed.

**Example:**

```cpp
#include <iostream>
#include <fstream>

void lireFichier(const std::string& nomFichier) {
    std::ifstream fichier(nomFichier);
    if (!fichier.is_open()) {
        throw std::runtime_error("Impossible d'ouvrir le fichier");
    }
    // Fichier automatiquement fermé lorsque `fichier` sort de la portée
}
```

### 8.1.3. Use of const and constexpr

Using `const` and `constexpr` improves code safety by preventing unintended modifications and enabling compile-time optimizations.

**Example:**

```cpp
const int tailleMax = 100;
constexpr int carre(int x) {
    return x * x;
}
```

### 8.1.4. Code Structure and Readability

Well-structured and readable code is easier to understand, maintain, and debug.

#### 8.1.4.1. Descriptive Naming of Variables and Functions

Use variable and function names that clearly describe their role and content.

**Example:**

```cpp
int calculerSomme(int a, int b) {
    return a + b;
}
```

#### 8.1.4.2. Indentation and Spacing

Follow indentation and spacing conventions to improve readability.

**Example:**

```cpp
#include <iostream>

int main() {
    if (true) {
        std::cout << "Bonjour, le monde!\n";
    }
    return 0;
}
```

### 8.1.5. Use of Exceptions for Error Handling

Exceptions allow for clean and consistent error handling.

**Example:**

```cpp
#include <iostream>
#include <stdexcept>

void verifierValeur(int valeur) {
    if (valeur < 0) {
        throw std::invalid_argument("Valeur négative non permise");
    }
}

int main() {
    try {
        verifierValeur(-1);
    } catch (const std::invalid_argument& e) {
        std::cerr << "Erreur : " << e.what() << std::endl;
    }
    return 0;
}
```

### 8.1.6. Testing and Validation

Write unit tests to verify the correct operation of functions and classes. Use testing frameworks like Google Test to automate and structure tests.

**Example:**

```cpp
#include <gtest/gtest.h>

int addition(int a, int b) {
    return a + b;
}

TEST(AdditionTest, Positif) {
    EXPECT_EQ(addition(1, 2), 3);
    EXPECT_EQ(addition(10, 20), 30);
}

int main(int argc, char **argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

### 8.1.7. Documentation and Comments

Document code to explain intentions, complex concepts, and design choices.

**Example:**

```cpp
/**
 * @brief Calcule la somme de deux entiers.
 *
 * @param a Premier entier.
 * @param b Deuxième entier.
 * @return La somme de a et b.
 */
int addition(int a, int b) {
    return a + b;
}
```

### 8.1.8. Optimization

Optimize code only when necessary and after identifying bottlenecks using profiling tools.

**Example:**

```cpp
#include <vector>
#include <algorithm>

// Éviter de réallouer la mémoire en réservant de l'espace à l'avance
std::vector<int> v;
v.reserve(100);
std::generate_n(std::back_inserter(v), 100, []{ return rand() % 100; });
```

## 8.2. Modern Toolchain

A reliable C++ project does not depend on a specific IDE. The IDE should rely on a reproducible toolchain usable both in the terminal and in CI.

### 8.2.1. GCC and Clang

Two compilers allow detecting portability assumptions:

```bash
g++ -std=c++23 -Wall -Wextra -Wpedantic src/main.cpp -o app
clang++ -std=c++23 -Wall -Wextra -Wpedantic src/main.cpp -o app
```

Support for a standard revision has two dimensions:

1. the **language** implemented by the compiler;
2. the **standard library** (`libstdc++`, `libc++`, MSVC STL).

An `-std=c++23` option accepted does not therefore guarantee that all C++23 headers are available.

### 8.2.2. Compilation Profiles

#### Development

```bash
g++ -std=c++23 \
    -Wall -Wextra -Wpedantic -Wconversion -Wshadow \
    -g -O0 \
    src/main.cpp -o app
```

#### Memory Diagnostics

```bash
g++ -std=c++23 \
    -Wall -Wextra -Wpedantic \
    -g -O1 \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    src/main.cpp -o app
```

#### Release

```bash
g++ -std=c++23 -O2 -DNDEBUG src/main.cpp -o app
```

Do not blindly copy a set of flags between compilers: some options are specific to GCC or Clang.

### 8.2.3. CMake Target-Based

Example of a project with a library and an executable:

```cmake
cmake_minimum_required(VERSION 3.25)
project(MonProjet VERSION 1.0 LANGUAGES CXX)

add_library(monprojet
    src/calcul.cpp
)

target_include_directories(monprojet
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_compile_features(monprojet PUBLIC cxx_std_23)

add_executable(monapp apps/main.cpp)
target_link_libraries(monapp PRIVATE monprojet)
```

Avoid as much as possible:

```cmake
set(CMAKE_CXX_FLAGS "...")
include_directories(...)
link_libraries(...)
```

Attached properties to **targets** propagate more precisely and compositely.

### 8.2.4. CMake Presets

`CMakePresets.json` allows versioning common configurations:

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "debug",
      "configurePreset": "debug"
    }
  ]
}
```

Usage:

```bash
cmake --preset debug
cmake --build --preset debug
```

### 8.2.5. Ninja

Ninja is a fast build generator commonly used with CMake:

```bash
cmake -S . -B build -G Ninja
cmake --build build
```

### 8.2.6. Dependencies: Package Managers

For non-trivial projects, avoid manually copying libraries into the repository without an update strategy.

Two common solutions are:

- **Conan**;
- **vcpkg**.

The choice depends on the ecosystem, target platforms, CI setup, and reproducibility policies. Dependencies must be explicitly versioned and subject to security monitoring.

### 8.2.7. VS Code

The note [[Visual studio code]] covers the editor in detail. For a C++ project:

- Use **CMake Tools** when CMake manages the build;
- Use C/C++ or clangd for analysis;
- Let the IDE read `compile_commands.json` or the CMake configuration;
- Do not duplicate all compilation parameters in `tasks.json`.

A minimal `launch.json` with GDB might look like:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug app",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/debug/monapp",
      "cwd": "${workspaceFolder}",
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb"
    }
  ]
}
```

### 8.2.8. Debuggers

#### GDB

```bash
gdb ./app
```

Useful commands:

```text
break main
run
next
step
print variable
bt
continue
```

#### LLDB

LLDB is the LLVM/Clang project's alternative and provides the same major features: breakpoints, stack inspection, variables, and stepping.

### 8.2.9. Static Analysis

- Compiler diagnostics;
- `clang-tidy`;
- IDE-integrated analyzers;
- Optionally specialized tools like cppcheck.

Ideally, the build should generate `compile_commands.json` so that tools have the correct include paths and options:

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

### 8.2.10. Tests and CI

A useful C++ CI can run multiple jobs:

1. GCC Debug + tests;
2. Clang Debug + tests;
3. Sanitizers;
4. `clang-tidy`;
5. Release build.

The goal is to detect early differences between compilers and dynamic errors.

## 8.3. Resources to Deepen C++ Knowledge

C++ evolves every three years. A resource may remain excellent on fundamental concepts while becoming outdated on modern practices. Always distinguish **normative reference**, **technical reference**, and **tutorial**.

### 8.3.1. Priority References

- [WG21 — C++ Standardization Committee](https://www.open-std.org/jtc1/sc22/wg21/) : working drafts and proposals;
- [cppreference](https://en.cppreference.com/) : practical language and standard library reference;
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) : design and safety recommendations;
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html) : language implementation level;
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html) : language implementation level;
- [Compiler Explorer](https://godbolt.org/) : compiler comparison, options, and assembly;
- [CMake Documentation](https://cmake.org/cmake/help/latest/) : build system reference.

> [!important]
> `cppreference` is an excellent technical reference, but the normative standard text and WG21 documents remain the ultimate source when a conformance question is disputed.

### 8.3.2. Books

Books provide in-depth, structured information. Here are some reference works for C++ development.

#### 8.3.2.1. "The C++ Programming Language" by Bjarne Stroustrup

This book is written by the creator of the C++ language, Bjarne Stroustrup. It covers fundamental and advanced C++ concepts in detail.

**Key points:**
- Language history and philosophy
- Basic and advanced concepts
- Generic programming
- Object-oriented programming
- Standard library C++

#### 8.3.2.2. "Effective Modern C++" by Scott Meyers

This book remains very useful for understanding the shift towards modern C++, but it primarily targets **C++11 and C++14**. Therefore, its recommendations should be supplemented with resources covering C++17, C++20, and C++23.

**Key points:**
- Use of new features in C++11 and C++14
- Modern best practices and idioms
- Resource and exception management
- Concurrency programming

#### 8.3.2.3. "C++ Primer" by Stanley B. Lippman, Josée Lajoie, and Barbara E. Moo

This book is perfect for beginners as well as developers with some C++ experience.

**Key points:**
- Introduction to the C++ language
- Basic and intermediate concepts
- Object-oriented programming
- Templates and STL
- Advanced programming

### 8.3.3. Online courses and tutorials

Online courses and tutorials offer an interactive approach to learning C++. Here are some recommended platforms and courses.

#### 8.3.3.1. Coursera

**Recommended courses:**
- **"C++ For C Programmers, Part A"** by University of California, Santa Cruz
- **"C++ For C Programmers, Part B"** by University of California, Santa Cruz

These courses cover the basics of C++ for developers who already have experience in C.

#### 8.3.3.2. edX

**Recommended courses:**
- **"Introduction to C++"** by Microsoft
- **"Advanced C++"** by Microsoft

These courses provide a comprehensive introduction to C++ as well as advanced topics for experienced developers.

#### 8.3.3.3. Udemy

**Recommended courses:**
- **"Beginning C++ Programming - From Beginner to Beyond"** by Tim Buchalka
- **"Unreal Engine C++ Developer: Learn C++ and Make Video Games"** by Ben Tristem and GameDev.tv

These courses are ideal for beginners as well as those interested in video game development with C++.

#### 8.3.3.4. FUN MOOC

**Recommended courses:**

- **"Programmation en C++"** by Institut Mines-Télécom
    - This course covers the fundamental concepts of C++ programming and is ideal for beginners and intermediate learners.

#### 8.3.3.5. Developpez.com

**Recommended resources:**

- **Tutorials and articles**: [Developpez.com](https://cpp.developpez.com) offers a vast collection of tutorials, articles, and forums dedicated to C++.
    - C++ tutorials
    - C++ articles

#### 8.3.3.6. OpenClassrooms

**Recommended courses:**

- **["Learn to Program in C++"](https://openclassrooms.com/fr/courses/19980-apprenez-a-programmer-en-c)**: This free OpenClassrooms course covers the basics of the C++ language and helps familiarize you with fundamental concepts.

### 8.3.4. Documentation and websites

Official documentation and dedicated websites are essential resources for staying up to date with the latest developments in the C++ language.

#### 8.3.4.1. Official documentation

**[cppreference](https://en.cppreference.com/)**
- A comprehensive reference for C++ standard libraries and language features.
- Includes code examples and detailed explanations.

**cplusplus.com:**
- A website dedicated to C++ tutorials and documentation.
- Includes reference guides for the C++ standard library.

#### 8.3.4.2. Stack Overflow

Stack Overflow is an online community where developers can ask questions and get answers on various programming topics, including C++.

**Usage:**
- Search for solutions to common problems.
- Ask specific questions and get answers from the community.
- Participate in discussions and help other developers.

#### 8.3.4.3. GitHub

GitHub is a collaborative development platform where developers can host and share their code.

**Usage:**
- Explore open source C++ projects.
- Contribute to existing projects.
- Learn best practices by studying other developers' code.

### 8.3.5. Forums and communities

Online forums and communities offer opportunities for networking and continuous learning.

#### 8.3.5.1. Reddit

**Recommended subreddits:**
- **r/cpp**: A subreddit dedicated to C++ discussions.
- **r/learnprogramming**: A subreddit for programming beginners.

#### 8.3.5.2. C++ Forum

**[cplusplus.com](https://cplusplus.com):**
- A forum dedicated to C++ discussions.
- Includes sections for beginners, advanced questions, and general discussions.

## 8.4. Modern C++ Project Checklist

Before considering a project ready for delivery:

- [ ] The minimal C++ standard is explicitly documented;
- [ ] The project compiles with high warning levels;
- [ ] Important warnings are fixed rather than masked;
- [ ] Resource ownership is explicit;
- [ ] Raw `new`/`delete` are absent from application code except when justified;
- [ ] RAII protects files, locks, sockets, and other resources;
- [ ] Interfaces avoid unnecessary copies without introducing dangling references;
- [ ] Tests are run via CTest or an equivalent automated mechanism;
- [ ] ASan/UBSan are regularly executed;
- [ ] TSan is used on concurrent parts where possible;
- [ ] CI builds at least the supported platforms and compilers;
- [ ] Dependencies are versioned and updated;
- [ ] Critical performance has been measured;
- [ ] Error behavior is documented;
- [ ] The build can be reproduced without the developer's IDE.

## 8.5. Key Takeaways

Modern C++ prioritizes expressing intent and lifetime through **types**:

- Local objects rather than unnecessary dynamic allocations;
- `std::vector` rather than manually allocated arrays;
- `std::unique_ptr` rather than ambiguous ownership pointers;
- `std::span` or `std::string_view` for non-owning views;
- Concepts to document templates;
- Ranges to compose processing;
- `std::expected` when error naturally belongs to the result;
- `std::jthread` and RAII for threads;
- CMake target-based, tests, and static analysis for project engineering.

The most important rule remains: **do not confuse low-level control with the obligation to write low-level code**. The strength of modern C++ lies precisely in its ability to encapsulate dangerous details within abstractions with controlled cost.
