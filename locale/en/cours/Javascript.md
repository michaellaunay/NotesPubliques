---
schema_version: 1
uid: 01M02EX5B7A0H21W9TKWS8WFHK
titre: JavaScript
aliases:
- JavaScript
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- developpement-web
- javascript
resume: 'Complete modern JavaScript course: ECMAScript, types, functions, objects, modules, asynchronous programming, DOM, Web APIs, Node.js, testing, security, performance, and current development practices.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-18
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B759XA95C0Z8BPNRMS
empreinte_source: 326dd52c9bc371573af9136b3a5377b4
---
# Modern JavaScript — from fundamentals to robust applications

> [!abstract] Objective
> Understand the JavaScript language itself before diving into frameworks: syntax and types, functions and closures, objects and classes, modules, asynchronous programming and the event loop, DOM and Web APIs, Node.js, error handling, security, testing and tooling, up to the latest ECMAScript 2026 features.

See also: [[HTML]], [[CSS]], [[HTTP]], [[Selenium]], [[Python]].

> [!info] Course version
> This course is verified as of August 2026. It is based on **ECMAScript 2026**, modern Web APIs, and maintained branches of Node.js. Features proposed by TC39 but not yet integrated into the standard are not presented as established.

JavaScript is the standard programming language of the Web. It runs in browsers, but also on the server with Node.js, in command-line tools, desktop applications, mobile applications, and many embedded environments.

The goal of this course is to understand the language itself before moving on to frameworks. React, Vue, Angular, Express, or Electron change over time; core JavaScript fundamentals remain the common foundation.

## Course outline

1. [[#1. Introduction to JavaScript|Introduction to JavaScript]]
2. [[#2. History, ECMAScript, and Execution Environments|History, ECMAScript, and execution environments]]
3. [[#3. Syntax, variables, types, and operators|Syntax, variables, types, and operators]]
4. [[#4. Flow control and functions|Flow control and functions]]
5. [[#5. Scopes, Closures, and Execution Model|Scopes, closures, and execution model]]
6. [[#6. Objects, Prototypes, and Classes|Objects, prototypes, and classes]]
7. [[#7. Collections, Iteration, and Functional Programming|Collections, iteration, and functional programming]]
8. [[#8. JavaScript Modules|JavaScript modules]]
9. [[#9. Asynchronicity, Promises, and Event Loop|Asynchronicity, Promises, and the event loop]]
10. [[#10. DOM, Events, and Forms|DOM, events, and forms]]
11. [[#11. Network and Web APIs|Networking and Web APIs]]
12. [[#12. JavaScript on the Server with Node.js|Server-side JavaScript with Node.js]]
13. [[#13. Error Handling and Resilience|Error handling and robustness]]
14. [[#14. Security|Security]]
15. [[#15. Tests and quality|Testing and quality]]
16. [[#16. Tooling, packages, and build|Tooling, packages, and build]]
17. [[#17. Performance and Memory|Performance and memory]]
18. [[#18. Advanced Browser APIs|Advanced browser APIs]]
19. [[#19. Frameworks and Application Architecture|Frameworks and application architecture]]
20. [[#20. Modern JavaScript and ECMAScript evolution|Modern JavaScript and ECMAScript evolution]]
21. [[#21. Practical exercises|Practical exercises]]
22. [[#22. Best Practices Checklist|Best practices checklist]]
23. [[#23. References|References]]

---

# 1. Introduction to JavaScript

## 1.1 What is JavaScript?

JavaScript is a programming language:

- **dynamic** : the type of a value is known at runtime;
- **garbage-collected**: memory used by unreachable objects is reclaimed automatically;
- **multi-paradigm** : imperative, functional, and object-oriented;
- **prototype-based** : native inheritance is based on prototype chains;
- **standardized** by ECMA International under the name **ECMAScript**;
- equipped with a host environment that provides additional APIs.

JavaScript therefore does not reduce to the browser. The ECMAScript language and the APIs of the environment must be distinguished.

```js
// JavaScript / ECMAScript
const total = [10, 20, 30].reduce((somme, valeur) => somme + valeur, 0);
console.log(total); // 60
```

In a browser, `document`, `window`, `fetch`, `localStorage`, or `crypto` are **Web APIs** provided by the environment, not by the ECMAScript core.

In Node.js, `process`, `Buffer`, `fs`, or `http` are Node.js APIs.

## 1.2 JavaScript, HTML, and CSS

On the Web, the distribution is often summarized as follows:

| Technology | Primary Role |
|---|---|
| HTML | document structure and semantics |
| CSS | presentation and layout |
| JavaScript | behavior, logic, and interaction |

This separation is not absolute, but it remains a good architectural rule.

```html
<button id="saluer">Saluer</button>
<p id="message"></p>

<script type="module">
  const bouton = document.querySelector("#saluer");
  const message = document.querySelector("#message");

  bouton.addEventListener("click", () => {
    message.textContent = "Bonjour !";
  });
</script>
```

## 1.3 Java Is Not JavaScript

The name JavaScript has essentially historical and marketing origins. Java and JavaScript are two distinct languages.

| Java | JavaScript |
|---|---|
| static typing | dynamic typing |
| compiled to JVM bytecode | compiled/interpreted by JS engine |
| classes at the core of the object model | prototypes at the core of the object model |
| JVM | browser, Node.js, Deno, Bun, etc. |

## 1.4 Where Is JavaScript Used?

- traditional web applications;
- Single Page Applications and hybrid applications;
- servers and APIs with Node.js;
- CLI tools;
- desktop applications with Electron or Tauri for the UI;
- mobile applications via specialized frameworks;
- automation scripts;
- browser extensions;
- edge/serverless runtimes;
- interaction with WebAssembly.

## 1.5 JavaScript and TypeScript

**TypeScript** is a syntactic superset of JavaScript that adds a static type system and compilation tools. TypeScript code is transformed into JavaScript before execution in environments that do not natively interpret TypeScript.

To properly learn TypeScript, it's first necessary to understand JavaScript: scope, prototypes, objects, promises, modules, and the asynchronous model remain the same fundamental concepts.

---

# 2. History, ECMAScript, and Execution Environments

## 2.1 Language Origins

JavaScript was created in 1995 by Brendan Eich at Netscape. Its initial internal name was **Mocha**, then **LiveScript**, before becoming JavaScript.

In 1997, the language was standardized by Ecma International: the specification is called **ECMAScript**.

## 2.2 Key Milestones

| Version | Year | Examples of Enhancements |
|---|---:|---|
| ES3 | 1999 | regular expressions, `try/catch` |
| ES5 | 2009 | strict mode, JSON, array methods |
| ES2015 / ES6 | 2015 | `let`, `const`, classes, modules, Promises, generators |
| ES2017 | 2017 | `async` / `await` |
| ES2020 | 2020 | optional chaining, nullish coalescing, `BigInt`, dynamic imports |
| ES2021 | 2021 | logical assignment operators, `Promise.any` |
| ES2022 | 2022 | private class fields, top-level `await` |
| ES2023 | 2023 | non-mutating methods `toSorted`, `toReversed`, `with`... |
| ES2024 | 2024 | `Object.groupBy`, `Map.groupBy`, `Promise.withResolvers`... |
| ES2025 | 2025 | Iterator Helpers, Set methods, import attributes, `RegExp.escape`, `Promise.try`... |
| ES2026 | 2026 | current annual standard edition |

Since 2015, ECMAScript has followed an annual release cycle. A feature should not be considered standard simply because it appears in a TC39 proposal.

## 2.3 TC39 and Proposals

The **TC39** committee evolves ECMAScript. Proposals go through several stages before being integrated into the standard.

For a production project:

1. check the standardization level;
2. verify support in target engines;
3. use a transpiler or polyfill only when necessary;
4. do not confuse experimental features with published standards.

## 2.4 JavaScript Engines

A JavaScript engine analyzes, compiles, and executes code.

Examples:

- **V8**: Chromium, Chrome, Node.js;
- **SpiderMonkey**: Firefox;
- **JavaScriptCore**: Safari.

The engine is not the browser. The browser adds the DOM, networking, storage, rendering, etc.

## 2.5 Node.js

Node.js, created in 2009, allows using JavaScript outside the browser. As of August 2026:

- Node.js 24 is an **LTS** branch;
- Node.js 26 is the **Current** branch.

In production, we generally prefer a maintained LTS version, unless there is an explicit need for a Current version.

---

# 3. Syntax, variables, types, and operators

## 3.1 Running JavaScript

In a browser:

```html
<script type="module" src="main.js"></script>
```

In Node.js:

```bash
node main.js
```

For quick experimentation, the browser's developer tools console is very convenient.

## 3.2 Comments

```js
// Commentaire sur une ligne

/*
  Commentaire
  sur plusieurs lignes
*/
```

## 3.3 `const`, `let`, and `var`

In modern JavaScript:

- use `const` by default;
- use `let` when reassignment is necessary;
- avoid `var` in new code.

```js
const nom = "Ada";
let compteur = 0;

compteur += 1;
```

`const` prohibits **reassigning the variable**, but does not make the object immutable:

```js
const utilisateur = { nom: "Ada" };
utilisateur.nom = "Grace"; // autorisé

// utilisateur = {}; // TypeError / affectation interdite
```

To prevent certain mutations:

```js
const configuration = Object.freeze({ mode: "production" });
```

However, `Object.freeze()` only performs a shallow freeze.

## 3.4 Primitive types

JavaScript has seven primitive types:

- `string`;
- `number`;
- `bigint`;
- `boolean`;
- `undefined`;
- `symbol`;
- `null`.

Primitives **are not objects**. The language may temporarily wrap them to allow access to methods.

```js
const texte = "bonjour";
console.log(texte.toUpperCase());
```

Everything that is not a primitive is an **object**, including arrays, functions, dates, maps, and sets.

## 3.5 `typeof`

```js
console.log(typeof "bonjour");  // "string"
console.log(typeof 42);         // "number"
console.log(typeof 42n);        // "bigint"
console.log(typeof true);       // "boolean"
console.log(typeof undefined);  // "undefined"
console.log(typeof Symbol());   // "symbol"
console.log(typeof {});         // "object"
console.log(typeof (() => {})); // "function"
```

Historical case:

```js
console.log(typeof null); // "object"
```

This is a historical quirk. To test for `null`, use:

```js
if (valeur === null) {
  // ...
}
```

## 3.6 Numbers

The `number` type represents IEEE-754 double-precision numbers.

```js
const entier = 42;
const reel = 3.14;
const infini = Infinity;
const invalide = NaN;
```

Floating-point numbers have the usual binary limitations:

```js
console.log(0.1 + 0.2 === 0.3); // false
```

To compare floating-point numbers, a tolerance is often used:

```js
const egal = Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON;
```

To test for `NaN`:

```js
Number.isNaN(Number("abc")); // true
```

## 3.7 `BigInt`

`BigInt` represents arbitrarily large integers:

```js
const grand = 9007199254740993n;
```

Directly mixing `number` and `bigint` is not allowed:

```js
// 1n + 1; // TypeError
1n + BigInt(1);
```

## 3.8 Strings

```js
const simple = 'bonjour';
const double = "bonjour";
const nom = "Ada";
const modele = `Bonjour ${nom}`;
```

*Template literals* also allow multi-line strings.

## 3.9 `undefined` and `null`

- `undefined` generally means "value not defined";
- `null` is an explicit value often used to represent "intentional absence of value".

```js
let resultat;        // undefined
const parent = null; // absence explicitement choisie
```

## 3.10 Arrays

```js
const couleurs = ["rouge", "vert", "bleu"];

console.log(couleurs[0]);
console.log(couleurs.length);
```

An array is a specialized object:

```js
typeof couleurs;          // "object"
Array.isArray(couleurs);  // true
```

## 3.11 Object literals

```js
const personne = {
  nom: "Ada",
  age: 36,
  langages: ["Ada", "SQL"],
};

console.log(personne.nom);
console.log(personne["age"]);
```

Computed key:

```js
const cle = "role";
const utilisateur = {
  [cle]: "admin",
};
```

## 3.12 Destructuring

```js
const utilisateur = { nom: "Ada", role: "admin" };
const { nom, role } = utilisateur;

const coordonnees = [48.85, 2.35];
const [latitude, longitude] = coordonnees;
```

With default value:

```js
const { theme = "clair" } = {};
```

## 3.13 Spread and rest

Spread:

```js
const a = [1, 2];
const b = [...a, 3, 4];

const base = { actif: true };
const user = { ...base, nom: "Ada" };
```

Rest:

```js
function somme(...nombres) {
  return nombres.reduce((total, n) => total + n, 0);
}
```

The spread of an object is shallow: nested objects remain shared.

## 3.14 Comparisons

Prefer `===` and `!==`:

```js
0 == "0";   // true  : coercition
0 === "0";  // false : types différents
```

`Object.is()` differs in a few cases:

```js
Object.is(NaN, NaN); // true
Object.is(0, -0);    // false
```

## 3.15 Truthy and falsy values

Important falsy values:

```text
false
0
-0
0n
""
null
undefined
NaN
```

Empty arrays and objects are truthy:

```js
Boolean([]); // true
Boolean({}); // true
```

## 3.16 Optional chaining and nullish coalescing

```js
const ville = utilisateur.adresse?.ville;
```

`?.` stops the access if the previous value is `null` or `undefined`.

```js
const limite = configuration.limite ?? 100;
```

`??` uses the right-hand value only if the left-hand value is `null` or `undefined`.

Difference with `||`:

```js
const a = 0 || 10;  // 10
const b = 0 ?? 10;  // 0
```

## 3.17 Explicit conversions

```js
Number("42");      // 42
String(42);         // "42"
Boolean(1);         // true
parseInt("42px", 10); // 42
```

Prefer explicit conversions over relying on unintentional coercion.

---

# 4. Flow control and functions

## 4.1 Conditions

```js
if (age >= 18) {
  console.log("majeur");
} else {
  console.log("mineur");
}
```

Ternary:

```js
const statut = age >= 18 ? "majeur" : "mineur";
```

## 4.2 `switch`

```js
switch (role) {
  case "admin":
    console.log("Administration");
    break;
  case "user":
    console.log("Utilisateur");
    break;
  default:
    console.log("Rôle inconnu");
}
```

## 4.3 Loops

```js
for (let i = 0; i < 3; i += 1) {
  console.log(i);
}
```

To iterate over the **values of an iterable**:

```js
for (const couleur of couleurs) {
  console.log(couleur);
}
```

To iterate over the **enumerable keys of an object**:

```js
for (const cle in personne) {
  console.log(cle);
}
```

Do not confuse `for...of` and `for...in`.

## 4.4 Function declarations

```js
function addition(a, b) {
  return a + b;
}
```

A function declaration is *hoisted*: its binding is created before the execution of the block's statements.

## 4.5 Function expressions

```js
const multiplier = function (a, b) {
  return a * b;
};
```

## 4.6 Arrow functions

```js
const carre = (n) => n * n;
```

An arrow function:

- does not create its own `this`;
- does not have its own `arguments`;
- cannot be used as a constructor with `new`.

It is very convenient for callbacks, but is not a universal replacement for `function`.

## 4.7 Default parameters

```js
function saluer(nom = "inconnu") {
  return `Bonjour ${nom}`;
}
```

## 4.8 First-class functions

Functions are values:

```js
function appliquer(operation, a, b) {
  return operation(a, b);
}

const resultat = appliquer((x, y) => x + y, 2, 3);
```

They can be stored, passed as arguments, and returned.

## 4.9 Pure Functions

A pure function:

- returns the same result for the same inputs;
- does not modify any observable external state.

```js
function ajouterTva(prix, taux) {
  return prix * (1 + taux);
}
```

Pure functions make testing and reasoning easier.

---

# 5. Scopes, Closures, and Execution Model

## 5.1 Lexical Scope

JavaScript uses lexical scoping: visibility depends on the source code location.

```js
const globale = "G";

function exemple() {
  const locale = "L";
  console.log(globale, locale);
}
```

## 5.2 Block Scope

`let`, `const`, and `class` respect blocks:

```js
if (true) {
  const interne = 42;
}

// console.log(interne); // ReferenceError
```

`var` has function scope and different hoisting rules; this is why it's generally avoided in new code.

## 5.3 Temporal Dead Zone

A `let` or `const` variable exists lexically before its declaration but cannot be used before initialization:

```js
// console.log(valeur); // ReferenceError
const valeur = 10;
```

This period is called the **Temporal Dead Zone**.

## 5.4 Closures

A closure associates a function with its lexical environment.

```js
function creerCompteur() {
  let valeur = 0;

  return () => {
    valeur += 1;
    return valeur;
  };
}

const compteur = creerCompteur();
console.log(compteur()); // 1
console.log(compteur()); // 2
```

The returned function still has access to `valeur` after `creerCompteur()` returns.

Applications:

- encapsulation;
- generator functions;
- callbacks;
- memoization;
- factory creation.

## 5.5 Call Stack

When a function calls another function, execution contexts are placed on a stack.

```js
function c() {
  console.trace();
}

function b() {
  c();
}

function a() {
  b();
}

a();
```

Infinite recursion typically results in a stack overflow error.

## 5.6 `this`

The value of `this` depends on the **call mode**, except for arrow functions which lexically capture the surrounding `this`.

```js
const personne = {
  nom: "Ada",
  afficherNom() {
    console.log(this.nom);
  },
};

personne.afficherNom();
```

Extracting a method can lose its receiver:

```js
const afficher = personne.afficherNom;
// afficher(); // `this` n'est plus `personne`
```

Explicitly binding `this` can be done with `bind`:

```js
const afficherAda = personne.afficherNom.bind(personne);
afficherAda();
```

## 5.7 `call`, `apply`, and `bind`

```js
function saluer(prefixe) {
  return `${prefixe} ${this.nom}`;
}

const contexte = { nom: "Ada" };

saluer.call(contexte, "Bonjour");
saluer.apply(contexte, ["Bonjour"]);
const liee = saluer.bind(contexte, "Bonjour");
```

---

# 6. Objects, Prototypes, and Classes

## 6.1 Object Model

JavaScript is based on prototype inheritance.

```js
const animal = {
  respirer() {
    return "respiration";
  },
};

const chat = Object.create(animal);
chat.nom = "Mina";

chat.respirer();
```

If a property doesn't exist directly on `chat`, JavaScript traverses its prototype chain.

## 6.2 Own Property vs. Inherited Property

```js
Object.hasOwn(chat, "nom");      // true
Object.hasOwn(chat, "respirer"); // false
```

For new code, `Object.hasOwn()` is generally preferred over direct `obj.hasOwnProperty()` calls on potentially unreliable objects.

## 6.3 Property Descriptors

```js
Object.defineProperty(personne, "id", {
  value: 123,
  writable: false,
  enumerable: true,
  configurable: false,
});
```

Properties have attributes such as:

- `writable`;
- `enumerable`;
- `configurable`.

## 6.4 Getters and Setters

```js
const rectangle = {
  largeur: 4,
  hauteur: 3,
  get aire() {
    return this.largeur * this.hauteur;
  },
};

console.log(rectangle.aire);
```

Avoid getters that perform expensive operations or have surprising side effects.

## 6.5 Classes

Classes provide a more readable syntax over the prototype model.

```js
class Compte {
  constructor(titulaire, solde = 0) {
    this.titulaire = titulaire;
    this.solde = solde;
  }

  crediter(montant) {
    this.solde += montant;
  }
}
```

## 6.6 Class Inheritance

```js
class CompteEpargne extends Compte {
  constructor(titulaire, solde, taux) {
    super(titulaire, solde);
    this.taux = taux;
  }
}
```

Prefer **composition** over deep inheritance hierarchies.

## 6.7 Private Fields

```js
class Coffre {
  #secret;

  constructor(secret) {
    this.#secret = secret;
  }

  lire() {
    return this.#secret;
  }
}
```

JavaScript enforces privacy for fields such as `#nom` at the syntax level. A leading underscore, as in `_nom`, is only a naming convention.

## 6.8 Static Methods

```js
class Temperature {
  static celsiusVersKelvin(celsius) {
    return celsius + 273.15;
  }
}
```

## 6.9 Object Copying

Shallow copy:

```js
const copie = { ...original };
```

Deep structured copy for supported types:

```js
const copieProfonde = structuredClone(original);
```

`structuredClone()` is a platform API available in modern browsers and Node.js; it is not a function that clones arbitrary instances with their custom methods/prototypes.

---

# 7. Collections, Iteration, and Functional Programming

## 7.1 Array Methods

### `map`

```js
const doubles = [1, 2, 3].map((n) => n * 2);
```

### `filter`

```js
const pairs = [1, 2, 3, 4].filter((n) => n % 2 === 0);
```

### `reduce`

```js
const total = [10, 20, 30].reduce((acc, n) => acc + n, 0);
```

### `find` and `findIndex`

```js
const utilisateur = utilisateurs.find((u) => u.id === 42);
```

### `some` and `every`

```js
const contientAdmin = utilisateurs.some((u) => u.role === "admin");
const tousActifs = utilisateurs.every((u) => u.actif);
```

## 7.2 Mutating vs. Non-Mutating Methods

`sort()` mutates the array:

```js
const nombres = [3, 1, 2];
nombres.sort((a, b) => a - b);
```

To preserve the original, modern JavaScript provides:

```js
const tries = nombres.toSorted((a, b) => a - b);
const inverse = nombres.toReversed();
const remplace = nombres.with(0, 99);
```

Non-mutating methods simplify functional programming and state management.

## 7.3 `Map`

```js
const droits = new Map();
droits.set("alice", "admin");
droits.set("bob", "user");

console.log(droits.get("alice"));
```

Unlike ordinary object keys, a `Map` key can be a value of any type.

## 7.4 `Set`

```js
const uniques = new Set([1, 1, 2, 3]);
console.log([...uniques]); // [1, 2, 3]
```

Modern ECMAScript versions also provide set operations such as `union`, `intersection`, `difference`, or `isSubsetOf` when the environment supports them.

## 7.5 WeakMap and WeakSet

`WeakMap` and `WeakSet` maintain weak references to their object keys/elements. They are useful when you don't want to prevent the garbage collector from freeing the object.

They are not enumerable.

## 7.6 Iterables

An iterable object implements the protocol associated with `Symbol.iterator`.

```js
const texte = "ABC";

for (const lettre of texte) {
  console.log(lettre);
}
```

## 7.7 Generators

```js
function* compteur(max) {
  for (let i = 0; i < max; i += 1) {
    yield i;
  }
}

for (const valeur of compteur(3)) {
  console.log(valeur);
}
```

A generator produces its values on demand.

## 7.8 Iterator Helpers

Recent ECMAScript editions add methods on iterators, for example:

```js
const resultat = [1, 2, 3, 4]
  .values()
  .filter((n) => n % 2 === 0)
  .map((n) => n * 10)
  .toArray();
```

Always verify compatibility with targeted engines before using a new feature without transpilation/polyfill.

## 7.9 Grouping

```js
const produits = [
  { nom: "A", categorie: "livre" },
  { nom: "B", categorie: "jeu" },
  { nom: "C", categorie: "livre" },
];

const parCategorie = Object.groupBy(
  produits,
  (produit) => produit.categorie,
);
```

---

# 8. JavaScript Modules

## 8.1 Why Use Modules?

Modules allow you to:

- avoid a shared global space;
- define explicit APIs;
- separate responsibilities;
- facilitate testing;
- enable static analysis of dependencies.

## 8.2 Named Exports

```js
// math.js
export function addition(a, b) {
  return a + b;
}

export const PI = Math.PI;
```

```js
// main.js
import { addition, PI } from "./math.js";
```

## 8.3 Default Exports

```js
export default function demarrer() {
  // ...
}
```

```js
import demarrer from "./app.js";
```

Named exports are often easier to refactor in large projects.

## 8.4 Renaming

```js
import { addition as somme } from "./math.js";
```

## 8.5 Dynamic `import()`

```js
const module = await import("./fonctionnalite-lourde.js");
module.demarrer();
```

This enables conditional loading and *code splitting*.

## 8.6 Top-level `await`

In a module:

```js
const configuration = await fetch("/config.json").then((r) => r.json());
```

Use with caution: a top-level `await` affects the evaluation of dependent modules.

## 8.7 Import Maps

In the browser, an import map allows resolving module names:

```html
<script type="importmap">
{
  "imports": {
    "lib/": "/vendor/lib/"
  }
}
</script>

<script type="module">
  import { outil } from "lib/outils.js";
</script>
```

Import maps do not automatically replace a package manager, but they reduce certain URL rewriting needs in modern browsers.

## 8.8 Import Attributes

The current syntax uses `with`, not the older experimental `assert` syntax:

```js
import configuration from "./config.json" with { type: "json" };
```

For non-JavaScript resources, availability depends on the environment and module type.

## 8.9 ESM and CommonJS in Node.js

Two systems still coexist:

- ECMAScript Modules: `import` / `export`;
- Legacy CommonJS: `require()` / `module.exports`.

For a new project, ESM is generally a good choice when dependencies and tools support it.

Example `package.json`:

```json
{
  "type": "module"
}
```

---

# 9. Asynchronicity, Promises, and Event Loop

## 9.1 Why Asynchronicity?

Network operations, timers, or certain input/output operations take time. Blocking the JavaScript thread for the entire duration would make the application unusable.

JavaScript therefore coordinates asynchronous tasks with the host environment and an **event loop**.

## 9.2 Callback

```js
setTimeout(() => {
  console.log("exécuté plus tard");
}, 1000);
```

Callbacks are fundamental, but excessive nesting can make code difficult to maintain.

## 9.3 Promise

A Promise represents a future result:

- `pending`;
- `fulfilled`;
- `rejected`.

```js
const promesse = fetch("/api/users");

promesse
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));
```

## 9.4 `async` / `await`

```js
async function chargerUtilisateurs() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

An `async` function always returns a Promise.

## 9.5 Concurrency with `Promise.all`

Not ideal if calls are independent:

```js
const a = await chargerA();
const b = await chargerB();
```

More concurrent:

```js
const [a, b] = await Promise.all([
  chargerA(),
  chargerB(),
]);
```

`Promise.all()` fails as soon as one of the promises rejects.

## 9.6 Other Combinators

```js
await Promise.allSettled(promesses);
await Promise.any(promesses);
await Promise.race(promesses);
```

Choose based on the desired semantics.

## 9.7 `Promise.withResolvers()`

```js
const { promise, resolve, reject } = Promise.withResolvers();
```

This API avoids manually capturing `resolve` and `reject` functions from the Promise constructor.

## 9.8 `Promise.try()`

Modern ECMAScript provides `Promise.try()` to uniformly transform a function that might return a value, a Promise, or throw synchronously:

```js
const resultat = await Promise.try(() => operationPeutEchouer());
```

## 9.9 Event Loop: Tasks and Microtasks

Consider:

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Typical output:

```text
A
D
C
B
```

Why?

1. synchronous code runs;
2. microtasks, including Promise reactions, are drained;
3. a new task from the event queue can be executed.

Understanding this distinction is essential for diagnosing execution order issues.

## 9.10 Cancellation with AbortController

```js
const controller = new AbortController();

const requete = fetch("/api/longue", {
  signal: controller.signal,
});

controller.abort();
```

It's better to explicitly design cancellation rather than let unnecessary operations continue.

## 9.11 Request Timeout

A modern approach:

```js
const response = await fetch("/api/data", {
  signal: AbortSignal.timeout(5000),
});
```

Check compatibility with target environments.

## 9.12 Async Iterators

```js
for await (const morceau of flux) {
  console.log(morceau);
}
```

To materialize an async iterable:

```js
const valeurs = await Array.fromAsync(flux);
```

Note: `Array.fromAsync()` processes iterable values sequentially, which differs from `Promise.all()` on a pre-existing list.

---

# 10. DOM, Events, and Forms

## 10.1 Selecting Elements

```js
const titre = document.querySelector("h1");
const boutons = document.querySelectorAll("button.action");
```

`querySelectorAll()` returns a static `NodeList`.

## 10.2 Modifying Content

```js
const message = document.querySelector("#message");
message.textContent = "Bonjour";
```

For untrusted text, prefer `textContent` over `innerHTML` to avoid interpreting the content as HTML.

## 10.3 Creating Elements

```js
const li = document.createElement("li");
li.textContent = "Élément";

document.querySelector("ul").append(li);
```

## 10.4 CSS Classes

```js
const panneau = document.querySelector(".panneau");
panneau.classList.add("visible");
panneau.classList.toggle("compact");
```

## 10.5 Attributes and Properties

```js
const image = document.querySelector("img");
image.setAttribute("alt", "Description");

const caseACocher = document.querySelector("input[type=checkbox]");
console.log(caseACocher.checked);
```

HTML attributes and DOM properties are not always equivalent.

## 10.6 Events

```js
const bouton = document.querySelector("button");

bouton.addEventListener("click", (event) => {
  console.log(event.currentTarget);
});
```

Prefer `addEventListener()` over HTML attributes like `onclick="..."`.

## 10.7 Propagation

An event typically traverses:

1. capture;
2. target;
3. bubbling.

```js
conteneur.addEventListener("click", (event) => {
  console.log(event.target);
});
```

## 10.8 Event Delegation

```js
liste.addEventListener("click", (event) => {
  const bouton = event.target.closest("button[data-id]");
  if (!bouton) return;

  supprimerElement(bouton.dataset.id);
});
```

Delegation avoids creating a listener per dynamic element.

## 10.9 Forms

```js
formulaire.addEventListener("submit", (event) => {
  event.preventDefault();

  const data = new FormData(formulaire);
  console.log(Object.fromEntries(data));
});
```

Browser-side validation improves user experience, but **never replaces server-side validation**.

## 10.10 Accessibility

An interactive component must preserve:
- keyboard navigation;
- semantic HTML elements;
- visible focus;
- form labels;
- ARIA states when necessary.

Do not replace a `<button>` with a clickable `<div>` without reason.

---

# 11. Network and Web APIs

## 11.1 `fetch()`

```js
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error(`Erreur HTTP ${response.status}`);
}

const utilisateurs = await response.json();
```

Important: `fetch()` does not reject a Promise simply because the server responds with `404` or `500`. You must check `response.ok` or `response.status`.

## 11.2 POST JSON Request

```js
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ nom: "Ada" }),
});
```

## 11.3 URL and URLSearchParams

```js
const url = new URL("https://example.org/recherche");
url.searchParams.set("q", "javascript");
url.searchParams.set("page", "2");
```

Avoid manually concatenating complex query strings.

## 11.4 CORS

CORS is a browser policy controlling certain cross-origin access.

The server must send appropriate headers. Arbitrarily adding `mode: "no-cors"` is not a general solution: the response often becomes opaque and unusable by the script.

## 11.5 Browser Storage

### `localStorage`

```js
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
```

`localStorage`:
- stores strings;
- is synchronous;
- is accessible to JavaScript from the same origin;
- is not suitable for storing sensitive secrets exposed to XSS risks.

### IndexedDB

For large structured volumes or offline usage, IndexedDB is better suited.

## 11.6 Cookies

Cookies are also managed by the browser and can be protected with:
- `HttpOnly`;
- `Secure`;
- `SameSite`.

A sensitive session cookie is often safer when `HttpOnly`, as the page's JavaScript cannot then read it directly.

## 11.7 WebSocket

```js
const socket = new WebSocket("wss://example.org/socket");

socket.addEventListener("message", (event) => {
  console.log(event.data);
});
```

WebSocket enables persistent bidirectional communication.

## 11.8 Server-Sent Events

```js
const source = new EventSource("/events");
source.addEventListener("message", (event) => {
  console.log(event.data);
});
```

SSE is suitable when the server pushes events to the client without needing a full bidirectional channel.

---

# 12. JavaScript on the Server with Node.js

## 12.1 Initialize a Project

```bash
mkdir mon-projet
cd mon-projet
npm init -y
```

Minimal example:

```json
{
  "name": "mon-projet",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=24"
  }
}
```

As of August 2026, Node.js 24 is LTS and Node.js 26 Current. For a course, examples remain intentionally compatible with a modern LTS branch.

## 12.2 `process`

```js
console.log(process.version);
console.log(process.argv);
console.log(process.env.NODE_ENV);
```

Do not log all `process.env`: it may contain secrets.

## 12.3 Reading a File

```js
import { readFile } from "node:fs/promises";

const contenu = await readFile("./config.json", "utf8");
console.log(contenu);
```

Prefer asynchronous APIs in a server when a blocking operation would limit concurrency.

## 12.4 Paths

```js
import path from "node:path";

const fichier = path.join("data", "utilisateurs.json");
```

Avoid building paths using OS-dependent concatenations.

## 12.5 Minimal HTTP Server

```js
import { createServer } from "node:http";

const serveur = createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ ok: true }));
});

serveur.listen(3000);
```

In practice, frameworks like Express, Fastify, Hono, or other abstractions can simplify routing, validation, and middleware. However, it's essential to understand the underlying primitives.

## 12.6 Environment Variables

```js
const port = Number(process.env.PORT ?? 3000);
```

Best practices:

- Validate variables at startup;
- Do not commit secrets;
- Use a secrets manager in production;
- Separate configuration from code.

## 12.7 Streams

Streams avoid loading very large files entirely into memory.

```js
import { createReadStream } from "node:fs";

const flux = createReadStream("./gros-fichier.log", {
  encoding: "utf8",
});

for await (const chunk of flux) {
  traiter(chunk);
}
```

## 12.8 Processes and Concurrency

JavaScript primarily runs on a single thread for user code, but Node.js delegates several operations to its environment and can utilize:

- thread pools for certain operations;
- `worker_threads` for CPU-intensive calculations;
- multiple processes/containers for horizontal parallelism.

Do not confuse "JavaScript single-threaded" with "Node.js never does anything in parallel."

---

# 13. Error Handling and Resilience

## 13.1 `throw`

```js
function diviser(a, b) {
  if (b === 0) {
    throw new RangeError("Division par zéro");
  }

  return a / b;
}
```

## 13.2 `try`, `catch`, `finally`

```js
try {
  await operation();
} catch (error) {
  console.error("Échec", error);
} finally {
  libererRessource();
}
```

`finally` executes whether the operation succeeds or fails, except in cases of abrupt environment interruption.

## 13.3 Custom Error Classes

```js
class ValidationError extends Error {
  constructor(message, champ) {
    super(message);
    this.name = "ValidationError";
    this.champ = champ;
  }
}
```

## 13.4 Errors with Cause

```js
try {
  await connexion();
} catch (error) {
  throw new Error("Impossible d'initialiser le service", {
    cause: error,
  });
}
```

This preserves the causal chain without losing business context.

## 13.5 Do Not Swallow Errors

To avoid:

```js
try {
  await operation();
} catch {
  // rien
}
```

If an error is intentionally ignored, document why.

## 13.6 Validation at Boundaries

External data should be considered untrusted:

- HTTP bodies;
- URL parameters;
- files;
- queue messages;
- third-party API data;
- persistent storage.

Validating early helps maintain a consistent application core.

---

# 14. Security

## 14.1 General Principle

JavaScript executed in the browser is **user-controlled**. It cannot be considered a security boundary.

Critical business rules or authorizations must be enforced on the server side.

## 14.2 XSS

An XSS vulnerability allows code execution within a page's context.

Avoid with untrusted data:

```js
message.innerHTML = contenuUtilisateur;
```

Prefer:

```js
message.textContent = contenuUtilisateur;
```

If the application must accept user HTML, use a robust sanitization strategy appropriate for the context and do not invent a custom filter based on regex.

## 14.3 Code Injection

Avoid with untrusted data:

```js
// eval(contenuExterne);
// new Function(contenuExterne)();
```

`eval()` also complicates optimization, static analysis, and CSP policies.

## 14.4 CSP

**Content Security Policy** restricts allowed sources for scripts, styles, frames, etc.

A robust CSP can help reduce the impact of HTML injection.

Avoid relying on `unsafe-inline` or `unsafe-eval` when unnecessary.

## 14.5 CSRF

CSRF primarily targets authenticated requests automatically handled by the browser, typically via cookies.

Common measures:

- appropriate `SameSite` cookies;
- CSRF tokens;
- origin verification based on context;
- correct HTTP methods;
- absence of side effects on GET.

## 14.6 Secrets

A secret included in JavaScript sent to the browser is no longer secret.

```text
Mauvaise idée :
clé API privée -> bundle JavaScript -> navigateur
```

Private secrets must remain on the server or within a trusted component.

## 14.7 Dependencies

Risks:

- compromised package;
- typosquatting;
- abandoned dependency;
- malicious installation script;
- supply chain attack.

Best practices:

- limit dependencies;
- keep the lockfile;
- audit updates;
- use maintained versions;
- apply the principle of least privilege to CI tokens;
- produce an SBOM if necessary.

## 14.8 Prototype pollution

Naive merging of untrusted objects can lead to prototype pollution in certain libraries or implementations.

Do not blindly copy arbitrary properties to sensitive objects. Validate expected keys.

## 14.9 DOM clobbering

HTML elements controlled by the user can, in certain contexts, conflict with global properties or names assumed by legacy code.

Avoid implicitly relying on HTML elements as global variables and use explicit selectors.

## 14.10 Open redirect

Do not redirect to a URL provided directly by the user without validation.

```js
const destination = new URL(parametre, location.origin);

if (destination.origin !== location.origin) {
  throw new Error("Destination interdite");
}
```

The exact rule depends on business requirements.

---

# 15. Tests and quality

## 15.1 Testing pyramid

A project can combine:

- unit tests;
- integration tests;
- contract tests;
- end-to-end tests.

Tools should be chosen based on the project, not by habit.

## 15.2 Native Node.js tests

Node.js provides a built-in test runner:

```js
import test from "node:test";
import assert from "node:assert/strict";

function addition(a, b) {
  return a + b;
}

test("additionne deux nombres", () => {
  assert.equal(addition(2, 3), 5);
});
```

Execution:

```bash
node --test
```

## 15.3 Testing frameworks

Depending on the context, you may encounter:

- Vitest;
- Jest;
- Mocha;
- Playwright;
- Cypress.

**Protractor** and **TSLint**, mentioned in older materials, are no longer good recommendations for new modern JavaScript projects.

## 15.4 Testing a pure function

```js
export function prixTtc(prixHt, taux) {
  return prixHt * (1 + taux);
}
```

```js
import test from "node:test";
import assert from "node:assert/strict";
import { prixTtc } from "./prix.js";

test("calcule le prix TTC", () => {
  assert.equal(prixTtc(100, 0.2), 120);
});
```

## 15.5 Testing asynchronous code

```js
test("charge une ressource", async () => {
  const resultat = await charger();
  assert.equal(resultat.ok, true);
});
```

## 15.6 Mocking: with moderation

Too many mocks can test an imaginary reproduction of the system rather than its actual behavior.

Prefer:

- pure units for logic;
- controlled fakes;
- integration tests at key boundaries;
- E2E for critical user journeys.

## 15.7 ESLint

ESLint statically analyzes JavaScript code.

Modern configuration: `eslint.config.js`.

```js
export default [
  {
    files: ["**/*.js"],
    rules: {
      "no-unused-vars": "error",
      "no-undef": "error",
      eqeqeq: "error",
    },
  },
];
```

The older `.eslintrc.*` format persists in many legacy projects, but the **flat config** is the modern format to prefer.

## 15.8 Formatting

A formatter like Prettier can standardize presentation. It does not replace a linter:

- formatter: presentation style;
- linter: potential errors, conventions, and code rules.

## 15.9 Type checking with JSDoc

Even in pure JavaScript, you can document types:

```js
/**
 * @param {number} prix
 * @param {number} taux
 * @returns {number}
 */
function prixTtc(prix, taux) {
  return prix * (1 + taux);
}
```

Editors and tools can leverage these annotations.

---

# 16. Tooling, packages, and build

## 16.1 `package.json`

```json
{
  "name": "exemple",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

## 16.2 Package managers

The main package managers in use are:

- npm;
- pnpm;
- Yarn.

The choice depends on the ecosystem and project constraints. Avoid mixing multiple lockfiles in the same repository.

## 16.3 Lockfile

The lockfile:

- pins the exact dependency resolution;
- improves reproducibility;
- should generally be versioned in an application.

Example npm:

```bash
npm ci
```

`npm ci` uses the lockfile and works well for reproducible CI environments.

## 16.4 `dependencies` and `devDependencies`

```bash
npm install express
npm install --save-dev eslint
```

- `dependencies`: required for the package/application to function according to its deployment model;
- `devDependencies`: development tools, tests, lint, build, etc.

## 16.5 Bundlers and build tools

Possible tools include:

- Vite;
- Rollup;
- esbuild;
- Webpack;
- framework-integrated tools.

A bundler can:

- bundle modules;
- perform tree shaking;
- split code;
- transform syntax;
- manage assets;
- optimize for production.

However, a small project targeting modern browsers may sometimes use native modules directly.

## 16.6 Babel

Babel transforms JavaScript to syntax compatible with older targets.

It's important to distinguish:

- **syntax transpilation**;
- **missing API polyfill**.

Translating `?.` into older syntax does not automatically create a non-existent API, such as a recent method of `Set`.

## 16.7 Source maps

Source maps link the produced code to the source code, making debugging easier.

In production, consider their exposure: they can reveal source code details depending on their publishing mode.

## 16.8 npm Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

Scripts provide a simple and well-documented interface for common tasks.

---

# 17. Performance and Memory

## 17.1 Measure Before Optimizing

Avoid intuitive micro-optimizations. Use:

- DevTools Performance;
- Node.js profiler;
- application metrics;
- representative benchmarks.

## 17.2 Algorithmic Complexity

```js
// Recherche O(n)
const trouve = utilisateurs.find((u) => u.id === id);
```

If searching is extremely frequent, an indexed `Map` might be more appropriate:

```js
const parId = new Map(utilisateurs.map((u) => [u.id, u]));
const utilisateur = parId.get(id);
```

Choose a data structure based on dominant operations.

## 17.3 Avoid Blocking the Main Thread

In the browser, a long CPU computation blocks:

- rendering;
- user input;
- events;
- animations.

For heavy computation, consider a **Web Worker**.

## 17.4 Layout and Rendering

Frequent alternating DOM reads/writes can trigger expensive style/layout recalculations.

Prefer grouping operations when it improves rendering.

## 17.5 Memory Leaks

Possible causes:

- unremoved listeners;
- persistent timers;
- closures retaining large objects;
- unbounded caches;
- global references;
- detached DOM still referenced.

## 17.6 Clean Up Resources

```js
const controller = new AbortController();

bouton.addEventListener("click", gestionnaire, {
  signal: controller.signal,
});

// À la destruction du composant :
controller.abort();
```

This allows automatically removing listeners associated with the signal.

## 17.7 Code Splitting

```js
const { editeur } = await import("./editeur.js");
```

Loading a heavy feature only when needed can reduce initial JavaScript.

## 17.8 Avoid Overloading the Browser

A modern application does not need to send all its code to the client. Server rendering, streaming, server components from certain frameworks, or even simple multi-page sites can sometimes be more performant than a full SPA.

---

# 18. Advanced Browser APIs

## 18.1 Web Workers

```js
const worker = new Worker("./worker.js", { type: "module" });

worker.postMessage({ operation: "calcul", donnees });
worker.addEventListener("message", (event) => {
  console.log(event.data);
});
```

Workers do not directly access the DOM.

## 18.2 Service Workers

A Service Worker acts as an intermediary between the web application and the network. It enables:

- cache strategy;
- offline operation;
- request interception;
- push notifications depending on the environment.

It runs in a context distinct from the document.

## 18.3 Progressive Web Apps

A PWA combines several web capabilities to approach an installable application:

- manifest;
- HTTPS;
- service worker when needed;
- responsive design;
- offline or resilient experience.

A PWA is not a JavaScript framework.

## 18.4 Web Components

Three common building blocks:

- Custom Elements;
- Shadow DOM;
- HTML templates.

```js
class BonjourElement extends HTMLElement {
  connectedCallback() {
    this.textContent = "Bonjour";
  }
}

customElements.define("bonjour-element", BonjourElement);
```

## 18.5 Shadow DOM

```js
const shadow = element.attachShadow({ mode: "open" });
shadow.innerHTML = `<p>Contenu encapsulé</p>`;
```

Shadow DOM provides DOM/CSS encapsulation, not a security boundary.

## 18.6 WebAssembly

WebAssembly allows executing a portable binary format in the browser and other runtimes.

JavaScript is often used to:

- load the Wasm module;
- provide it with data;
- drive the UI;
- orchestrate calls.

WebAssembly does not "replace" JavaScript for all web applications.

## 18.7 Web Crypto

For cryptography in the browser, use platform-provided primitives rather than implementing cryptographic algorithms yourself.

```js
const octets = crypto.getRandomValues(new Uint8Array(32));
```

`Math.random()` is not suitable for generating cryptographic secrets.

---

# 19. Frameworks and Application Architecture

## 19.1 A Framework Is Not the Language

It is useful to separate:

```text
JavaScript / ECMAScript
        ↓
Web APIs ou Node APIs
        ↓
framework / bibliothèque
        ↓
application
```

This distinction facilitates migrations and avoids conflating a framework API with a native language capability.

## 19.2 React, Vue, and Angular

Very schematically:

- **React**: component-based UI library;
- **Vue**: progressive component-oriented framework;
- **Angular**: full-featured framework with an integrated ecosystem.

The choice depends on:

- the team;
- the architecture;
- the need for SSR/SSG;
- the ecosystem;
- performance constraints;
- the project's lifespan.

## 19.3 jQuery today

jQuery played a major historical role in masking browser incompatibilities and simplifying DOM/Ajax.

It remains present in many existing projects, but modern native APIs now cover most of the needs that previously justified its widespread adoption.

For a new project, do not add it reflexively.

## 19.4 Layered architecture

Example:

```text
UI / contrôleurs
       ↓
cas d'usage / services
       ↓
domaine
       ↓
adaptateurs HTTP / stockage
```

Business logic should be as independent as possible from the DOM or the framework.

## 19.5 Separating side effects

```js
// Domaine pur
export function calculerTotal(lignes) {
  return lignes.reduce(
    (total, ligne) => total + ligne.prix * ligne.quantite,
    0,
  );
}
```

Then the UI adapter calls this logic. This makes testing and reuse easier.

## 19.6 SPA, MPA, SSR, SSG

A SPA is not automatically the best architecture.

| Architecture | Idea |
|---|---|
| MPA | navigation primarily handled by the server |
| SPA | long-lived client-side application |
| SSR | HTML generated server-side on request |
| SSG | pages built at build time |
| hybrid | combination based on routes and needs |

Modern frameworks often mix these models.

---

# 20. Modern JavaScript and ECMAScript evolution

## 20.1 Compatibility before novelty

A standard feature is only useful if the target environments support it or if a compatibility strategy is planned.

Before using a new feature:

1. define the targets;
2. check compatibility;
3. evaluate transpilation/polyfill;
4. measure the cost;
5. document the decision.

## 20.2 Some important modern APIs

### `Object.groupBy()`

```js
const groupes = Object.groupBy(items, (item) => item.type);
```

### `Map.groupBy()`

Use when grouping keys are not naturally strings/object properties.

### `Promise.withResolvers()`

```js
const { promise, resolve, reject } = Promise.withResolvers();
```

### `RegExp.escape()`

To incorporate a literal string into a regular expression:

```js
const recherche = RegExp.escape(saisieUtilisateur);
const regex = new RegExp(recherche, "i");
```

Avoid manually building an incomplete escape function if the environment provides the standard API.

### `Set` methods

```js
const a = new Set([1, 2, 3]);
const b = new Set([3, 4]);

const communs = a.intersection(b);
```

### Iterator helpers

```js
const valeurs = grosTableau
  .values()
  .filter((x) => x > 0)
  .map((x) => x * 2)
  .take(10)
  .toArray();
```

They enable lazy pipelines and can avoid intermediate arrays.

### Import attributes

```js
import donnees from "./donnees.json" with { type: "json" };
```

The older variant with `assert` should not be taught as current standard syntax.

## 20.3 Temporal and other proposals

Some highly visible features may be available in some engines before being integrated into a published ECMAScript edition.

Do not announce a proposal as part of ES2026 without checking the published specification. This is particularly important for date/time APIs or new syntax still in evolution.

## 20.4 JavaScript and generative AI

Programming assistants can quickly produce JavaScript, but the developer remains responsible for:

- verifying actual API availability;
- removing invented dependencies;
- checking versions;
- controlling XSS, SSRF on the server, injections, and secrets;
- writing/executing tests;
- reviewing the diff;
- measuring performance.

Plausible code is not necessarily correct.

---

# 21. Practical exercises

## Exercise 1 — Manipulating types and collections

Create an array:

```js
const produits = [
  { id: 1, nom: "Livre", prix: 15, stock: 3 },
  { id: 2, nom: "Stylo", prix: 2, stock: 0 },
  { id: 3, nom: "Cahier", prix: 5, stock: 12 },
];
```

Objectives:

1. filter in-stock products;
2. calculate their price including tax;
3. calculate the total value of the stock;
4. build a `Map` indexed by `id`;
5. sort without modifying the original array.

Possible solution:

```js
const disponibles = produits.filter((produit) => produit.stock > 0);

const avecTva = disponibles.map((produit) => ({
  ...produit,
  prixTtc: produit.prix * 1.2,
}));

const valeurStock = produits.reduce(
  (total, produit) => total + produit.prix * produit.stock,
  0,
);

const parId = new Map(produits.map((produit) => [produit.id, produit]));

const tries = produits.toSorted((a, b) => a.prix - b.prix);
```

## Exercise 2 — Closure

Write a function `creerLimiteur(max)` that returns a function. Each call to this function should return `true` as long as the maximum number of calls has not been exceeded, then `false`.

```js
function creerLimiteur(max) {
  let appels = 0;

  return () => {
    if (appels >= max) {
      return false;
    }

    appels += 1;
    return true;
  };
}
```

## Lab 3 — Modules

Create:

```text
src/
├── calcul.js
├── format.js
└── main.js
```

Constraints:

- `calcul.js` exports calculation functions;
- `format.js` exports a formatter;
- `main.js` imports only the necessary functions;
- no unnecessary business symbols in `globalThis`.

## Lab 4 — Asynchronous API

Create a function:

```js
async function chargerJson(url, { timeout = 5000 } = {}) {
  const response = await fetch(url, {
    signal: AbortSignal.timeout(timeout),
  });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

Then:

1. handle HTTP errors;
2. handle timeouts;
3. launch three independent requests with `Promise.all()`;
4. explain why three successive `await` statements are different.

## Lab 5 — Todo List DOM

Build a Todo List without a framework:

- add form;
- task list;
- delete button;
- event delegation;
- local persistence;
- no `innerHTML` with user content.

Goal: distinguish business logic from DOM manipulation.

## Lab 6 — Tests

Create a function:

```js
export function appliquerRemise(total, pourcentage) {
  if (total < 0) {
    throw new RangeError("Le total doit être positif");
  }

  if (pourcentage < 0 || pourcentage > 100) {
    throw new RangeError("Remise invalide");
  }

  return total * (1 - pourcentage / 100);
}
```

Write tests with `node:test` for:

- 0%;
- 20%;
- 100%;
- negative total;
- percentage over 100.

## Lab 7 — Mini Node.js API

Create a minimal HTTP API that exposes:

```text
GET  /health
GET  /api/items
POST /api/items
```

Constraints:

- valid JSON;
- error handling;
- input validation;
- no secrets in the repository;
- test business functions separately from HTTP transport.

## Lab 8 — DOM Security

We provide:

```js
const commentaire = new URLSearchParams(location.search).get("commentaire");
resultat.innerHTML = commentaire;
```

Task:

1. identify the vulnerability;
2. propose a non-destructive educational payload;
3. fix using `textContent`;
4. explain why CSP is an additional defense, not a replacement for encoding/sanitization.

## Lab 9 — Performance

Given a list of 100,000 objects:

1. compare repeated searches with `Array.find()`;
2. create a `Map` by identifier;
3. measure before/after;
4. explain the cost of index construction;
5. determine in which scenario indexing is relevant.

## Lab 10 — Final Project

Build a complete small application with:

- ESM modules;
- pure business logic;
- DOM or Node.js API;
- asynchronous calls;
- validation;
- error handling;
- tests;
- ESLint;
- documentation;
- security review;
- README with development commands.

Deliverables:

```text
.
├── package.json
├── package-lock.json
├── eslint.config.js
├── README.md
├── src/
└── test/
```

---

# 22. Best Practices Checklist

## Language

- [ ] use `const` by default and `let` if reassignment is needed;
- [ ] avoid `var` in new code;
- [ ] use `===` / `!==` by default;
- [ ] distinguish `null` and `undefined`;
- [ ] don't say "everything is an object";
- [ ] don't assume `const` makes an object immutable;
- [ ] prefer explicit conversions when coercion is ambiguous;
- [ ] use `?.` and `??` when their semantics match the need.

## Functions and Architecture

- [ ] keep functions small and cohesive;
- [ ] isolate side effects;
- [ ] prefer composition over complex hierarchies;
- [ ] avoid unnecessary global state;
- [ ] expose an explicit module API.

## Asynchronicity

- [ ] handle rejections;
- [ ] check `response.ok` with `fetch()`;
- [ ] parallelize independent operations with discernment;
- [ ] plan cancellation and timeouts for long operations;
- [ ] understand tasks and microtasks.

## Browser

- [ ] use semantic HTML elements;
- [ ] prefer `textContent` for untrusted text;
- [ ] clean up listeners/timers if their lifecycle is limited;
- [ ] don't store secrets in the bundle or `localStorage`;
- [ ] validate on the server even if the form validates on the client.

## Node.js

- [ ] use a maintained branch;
- [ ] validate environment variables;
- [ ] avoid unnecessary blocking of the event loop;
- [ ] use streams for large data flows;
- [ ] log without exposing secrets.

## Quality

- [ ] automated tests;
- [ ] linter;
- [ ] versioned lockfile;
- [ ] reproducible CI;
- [ ] minimal and maintained dependencies;
- [ ] diff review;
- [ ] measurements before optimization.

## Security

- [ ] no trust in external inputs;
- [ ] no `eval()` on external data;
- [ ] XSS protection;
- [ ] CSRF strategy if using cookie-based authentication;
- [ ] appropriate CSP;
- [ ] no client-side secrets;
- [ ] audited dependencies;
- [ ] validation of redirects and external URLs.

---

# 23. References

Preferred references to verify an API or feature:

- **ECMA-262 / TC39** : normative ECMAScript specification;
- **MDN Web Docs** : JavaScript and Web APIs documentation, with compatibility tables;
- **Node.js Documentation** : server runtime and APIs;
- **WHATWG HTML / Fetch / DOM** : Web platform standards;
- **web.dev** : web practices, performance, and compatibility;
- **OWASP** : web application and JavaScript security.

> [!warning] Check compatibility
> JavaScript and Web APIs are continuously evolving. Before using a recent feature, verify both its status in the standard and its availability in the browsers/runtimes actually targeted.

---

# Conclusion

Mastering JavaScript does not mean memorizing a framework. Sustainable skills are:

1. understanding types, values, and coercions;
2. mastering functions, scope, closures, and `this`;
3. understanding prototypes and objects;
4. correctly using modules and collections;
5. reasoning about the event loop and Promises;
6. distinguishing ECMAScript from browser and Node.js APIs;
7. validating data and handling errors;
8. writing tests;
9. thinking about security and performance;
10. checking compatibility before adopting a new feature.

With these foundations, learning a JavaScript framework becomes primarily a question of API and architecture rather than a continuous discovery of the language itself.
