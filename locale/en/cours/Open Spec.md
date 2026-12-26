---
schema_version: 1
uid: 01M02EX5BZ4QBXSBJZ0BZBFAFR
titre: Open Spec
aliases:
- OpenSpec
- Spec-Driven Development
type: cours
statut: actif
para: ressource
domaines:
- enseignement
- veille
themes:
- informatique
- genie-logiciel
- intelligence-artificielle
- agents-ia
- spec-driven-development
- openspec
resume: 'Course on OpenSpec and specification-driven development: limitations of prompt-driven development, principles of Spec-Driven Development, and implementation with an AI agent.'
niveau: avance
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-08-13
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BZ0T1T3MHH880M1P2M
empreinte_source: 94bae03c4f88452a8586cc920ca22704
---
# Plan: OpenSpec and Spec-Driven Development

# 1. Introduction to Spec-Driven Development

Software development has always been based on transforming a requirement into a computer implementation. Historically, this transformation was primarily carried out by developers who analyzed a requirement, designed a solution, and then wrote the corresponding code.

The emergence of large language models or **LLMs (Large Language Models)** and programming agents is gradually changing this structure. Tools such as Codex, Claude Code, Cursor, or GitHub Copilot are now capable of exploring a project, modifying multiple files, writing tests, and performing certain development tasks relatively autonomously.

However, this evolution presents a new challenge: if the agent can write the code, it must be instructed **with sufficient precision about what the software should do**.

It is in this context that **Spec-Driven Development**, or specification-driven development, comes into play.

```mermaid
graph LR
    A[Besoin] --> B[Spécification]
    B --> C[Conception]
    C --> D[Implémentation]
    D --> E[Tests]
    E --> F[Logiciel]
```

The general principle is to make specification a central and explicit element of the development process.

Rather than considering code as the sole precise representation of the software, Spec-Driven Development aims to maintain a formal or semi-formal description of the expected system behavior.

This specification can then be used by both developers and AI agents.

## 1.1 AI-Assisted Software Development

AI tools designed for software development have evolved rapidly.

The first assistants were essentially capable of suggesting a few lines of code based on the context provided by the editor.

The developer remained fully responsible for decomposing the problem and integrating these suggestions.

```mermaid
graph LR
    A[Développeur] --> B[Éditeur]
    B --> C[Assistant IA]
    C --> D[Suggestion de code]
    D --> A
```

Modern programming agents operate with greater autonomy.

They can, for example:

- analyze a project's directory structure;
    
- read multiple files;
    
- locate elements affected by a modification;
    
- create or modify files;
    
- generate code;
    
- create or modify tests;
    
- execute certain commands;
    
- analyze produced errors;
    
- correct their own implementation.
    

The developer no longer necessarily provides each technical instruction.

They can express a more general intention such as:

```text
Ajoute un système permettant aux utilisateurs
de se connecter avec leur compte GitHub.
```

The agent can then determine which files need to be modified and propose an implementation.

We can represent this new mode of operation as follows:

```mermaid
graph TD
    A[Développeur] -->|Objectif| B[Agent IA]
    B --> C[Analyse du projet]
    C --> D[Planification]
    D --> E[Modification du code]
    E --> F[Tests]
    F --> G{Tests valides ?}
    G -->|Non| E
    G -->|Oui| H[Résultat]
```

This automation is gradually changing the developer's role.

Part of the work shifts from:

```text
Comment écrire le code ?
```

to:

```text
Que doit exactement faire le logiciel ?
```

and:

```text
Comment vérifier que le résultat correspond
réellement au besoin ?
```

The developer then becomes more involved in:

- expressing requirements;
    
- design;
    
- defining constraints;
    
- validating choices;
    
- code review;
    
- verifying the resulting behavior.
    

The AI agent thus becomes a new actor in the development process.

```mermaid
graph LR
    A[Besoin métier] --> B[Développeur]
    B --> C[Agent IA]
    C --> D[Code]
    D --> E[Validation]
    E --> B
```

However, giving more autonomy to an agent does not mean that it implicitly knows the expected outcome.

The more freedom the agent has in implementation, the more critical the requirement definition becomes.

## 1.2 Limitations of Prompt-Driven Development

A simple way to use a programming agent is to directly provide it with an instruction in the form of a prompt.

For example:

```text
Ajoute l'authentification GitHub à l'application.
```

The agent then receives a general intention and must determine exactly what this request means.

Should it:

- automatically create a user upon first login?
    
- only allow users who already have an account?
    
- Should password authentication also be kept?

- Should a GitHub account be associated with an existing user?

- Should the GitHub email address be used as the identifier?

- Should multiple GitHub accounts be allowed for the same user?

- Should the OAuth token be stored?

- Should a logout procedure be provided?

- Should the existing interface be modified?

The initial prompt does not address any of these questions.

The agent will therefore need to:

1. Ask for clarification;
2. Deduce the answer from the existing code;
3. Or make a decision on its own.

```mermaid
graph TD
    A[Prompt] --> B[Agent]
    B --> C{Information suffisante ?}
    C -->|Oui| D[Implémentation]
    C -->|Non| E[Interprétation]
    E --> F[Hypothèses]
    F --> D
```

The problem is therefore not necessarily the agent's ability to produce code.

The problem may be the lack of a sufficiently precise definition of the expected result.

### The Prompt as an Implicit Specification

When the need exists only within a conversation with the agent, the prompt effectively becomes a form of specification.

Consider the following sequence of messages:

```text
Utilisateur :
Ajoute l'authentification GitHub.

Utilisateur :
Finalement garde également la connexion par mot de passe.

Utilisateur :
Les utilisateurs déjà inscrits doivent pouvoir
associer leur compte GitHub.

Utilisateur :
Attention, ne crée pas automatiquement de compte
si l'adresse GitHub est différente.
```

After several exchanges, a significant amount of information exists within the conversation.

Gradually, we obtain:

```text
Prompt 1
   +
Prompt 2
   +
Prompt 3
   +
Prompt 4
   ↓
Spécification implicite
```

However, this specification presents several issues:

- It is scattered throughout the conversation;
- Some decisions may contradict each other;
- It is difficult to know the final decision;
- It may be lost when switching sessions;
- It is not necessarily versioned with the project;
- Another developer may not be aware of it;
- Another agent may not have this context available.

The conversational context then becomes a dependency of the project.

### Context Loss

Agents typically work with a limited amount of context.

In a significant project, they must simultaneously handle:

```text
Code source
+
Documentation
+
Tests
+
Historique de conversation
+
Instructions utilisateur
+
Résultats des commandes
```

The longer the conversation becomes, the more difficult it is to maintain all relevant information simultaneously.

We can represent this situation as working memory:

```mermaid
graph TD
    A[Contexte disponible] --> B[Code]
    A --> C[Documentation]
    A --> D[Prompts]
    A --> E[Tests]
    A --> F[Résultats]
    
    G[Nouvelles informations] --> A
```

The amount of context is not infinite.

Some information may therefore end up being:

- Summarized;
- Considered secondary;
- Forgotten;
- Replaced by more recent information.

An important element mentioned dozens of messages earlier may then no longer sufficiently influence the agent's decisions.

### Ambiguities

Natural language is inherently ambiguous.

An instruction such as:

```text
La session doit être sécurisée.
```

may seem obvious to a human, but it poorly describes the expected system behavior.

What exactly does "secure" mean?

This could relate to:

- Session validity duration;
- Cookie storage;
- Use of HTTPS;
- `HttpOnly` attributes;
- `SameSite` attributes;
- Session ID rotation;
- Revocation;
- Protection against certain attacks.

A more precise instruction could be:

```text
Après une authentification réussie,
le serveur doit créer une nouvelle session
et invalider l'identifiant de session précédent.
```

The fundamental difference is that this second formulation describes a behavior that can be observed and tested.

### Arbitrary Decisions

When information is missing, the agent often has to infer the unstated parts of the requirement.

For example:

```text
Créer une page permettant de modifier son profil.
```

The agent might decide to allow modification:

```text
Nom
Prénom
Email
Mot de passe
Avatar
Nom d'utilisateur
```

whereas the actual need might have been only:

```text
Nom
Prénom
Avatar
```

The result may be technically correct while being functionally incorrect.

```mermaid
graph LR
    A[Besoin réel] --> B[Information incomplète]
    B --> C[Interprétation de l'agent]
    C --> D[Code correct]
    D --> E[Comportement incorrect]
```

A software that compiles and passes its tests is therefore not necessarily aligned with the requirement.

### Agent Change

Another difficulty arises when multiple agents work on the same project.

Imagine:

```text
Jour 1 : Claude Code
Jour 2 : Codex
Jour 3 : Cursor
```

If the information is primarily in previous conversations, each new agent must reconstruct the context.

```mermaid
graph TD
    A[Conversation Agent A] --> B[Connaissance]
    C[Agent B] --> D{Accès à cette connaissance ?}
    D -->|Non| E[Reconstruction du contexte]
    D -->|Oui| F[Continuation]
```

This can lead to:

- Different technical choices;
    
- forgotten features;
    
- a different interpretation of the need;
    
- duplicated work;
    
- regressions.
    

One solution is therefore to move important information from the conversation into persistent files that are part of the project.

This is precisely one of the principles leading to **Spec-Driven Development**.

## 1.3 What is Spec-Driven Development?

**Spec-Driven Development**, which can be translated as **specification-driven development**, is an approach in which the specification of the expected software behavior becomes a central artifact of the development process.

The general idea can be summarized as follows:

```text
Définir ce que le logiciel doit faire
avant de définir comment il doit le faire.
```

A specification therefore primarily describes the expected outcome.

For example:

```markdown
### Requirement: Authentication with GitHub

The system SHALL allow a registered user
to authenticate using a GitHub account.
```

This requirement can then be refined through various scenarios:

```markdown
#### Scenario: Successful authentication

- GIVEN a registered user associated with a GitHub account
- WHEN the user authenticates successfully with GitHub
- THEN the system SHALL authenticate the user
```

The specification thus becomes a reference to answer the question:

```text
Quel comportement doit posséder le système ?
```

The development process can then follow a transformation chain:

```mermaid
graph LR
    A[Besoin] --> B[Requirements]
    B --> C[Spécification]
    C --> D[Conception]
    D --> E[Tâches]
    E --> F[Code]
    F --> G[Tests]
```

The code is therefore no longer directly produced from a general intention.

An explicit intermediate step exists between the need and the implementation.

### Specification and Implementation

It is important to distinguish between:

```text
Spécification
     ↓
CE QUE le système doit faire

Implémentation
     ↓
COMMENT le système le fait
```

Consider the following requirement:

```text
Le système doit permettre à un utilisateur
de réinitialiser son mot de passe.
```

Several implementations are possible:

```mermaid
graph TD
    A[Réinitialisation du mot de passe] --> B[Lien envoyé par email]
    A --> C[Code temporaire]
    A --> D[Application d'authentification]
    A --> E[Administrateur]
```

The specification may impose certain behaviors without determining all internal implementation details.

For example:

```text
Un lien de réinitialisation doit devenir inutilisable
après avoir été utilisé avec succès.
```

This requirement describes an expected behavior.

How to make the link unusable, however, falls under design and implementation.

### A specification is not simply documentation

Documentation generally explains a system to developers or users.

A specification aims more to define the properties the system **must respect**.

The distinction can be simplified as follows:

| Element | Main Question |
|---|---|
| Documentation | How does the system work? |
| Specification | What must the system do? |
| Design | How will we build it? |
| Code | How is it actually implemented? |
| Tests | Does it respect the expected behavior? |

These elements can naturally complement each other.

```mermaid
graph TD
    A[Spécification] --> B[Design]
    B --> C[Code]
    A --> D[Tests]
    C --> D
    C --> E[Documentation]
```

### The specification as a contract

The specification can also be viewed as a contract between multiple actors:

```mermaid
graph TD
    S[Spécification]
    D[Développeur]
    A[Agent IA]
    T[Tests]
    R[Reviewer]

    D --> S
    A --> S
    T --> S
    R --> S
```

Each actor can then refer to the same document.

The developer knows what must be built.

The agent knows what it must implement.

Tests can verify the defined behaviors.

The reviewer can compare the implementation to the original intention.

The specification thus becomes a mechanism for aligning the different actors participating in the development.

## 1.4 From Code-Driven to Spec-Driven Development

In traditional development, code often constitutes the most accurate representation of the software's actual behavior.

The process can be simply represented as:

```text
Besoin
  ↓
Développeur
  ↓
Code
```

Documentation or specifications may exist, but they are not necessarily maintained at the same pace as the software.

In a process that heavily relies on AI agents, this organization can become problematic.

If we directly ask an agent:

```text
Ajoute une gestion des rôles administrateur et utilisateur.
```

we get:

```mermaid
graph LR
    A[Besoin] --> B[Prompt]
    B --> C[Agent]
    C --> D[Code]
```

This approach can be referred to as **Prompt-Driven Development** when the conversation essentially serves as the driving mechanism for development.

In a Spec-Driven approach:

```mermaid
graph LR
    A[Besoin] --> B[Spécification]
    B --> C[Agent]
    C --> D[Code]
```

But the difference becomes truly interesting during successive iterations.

In a primarily conversational approach:

```mermaid
graph TD
    A[Prompt 1] --> B[Code]
    C[Prompt 2] --> B
    D[Prompt 3] --> B
    E[Prompt 4] --> B
```

The expected state of the software must be reconstructed from:

```text
du code
+
des prompts
+
des décisions prises pendant les conversations.
```

In a Spec-Driven approach:

```mermaid
graph TD
    A[Besoin] --> B[Specification]
    B --> C[Agent]
    C --> D[Code]
    
    E[Nouveau besoin] --> F[Modification de la spec]
    F --> C
```

The specification evolves alongside the software.

Therefore, we aim to maintain two consistent representations:

```text
SPECIFICATION
     ↕
IMPLEMENTATION
```

The specification represents the expected system.

The code represents the system that is actually executed.

Tests help verify that these two representations remain consistent.

```mermaid
graph TD
    A[Spécification] --> C[Tests]
    B[Implémentation] --> C
    C --> D{Conforme ?}
    D -->|Oui| E[Validation]
    D -->|Non| F[Correction]
```

### Code-Driven Development

In a code-centric approach:

```text
Code = principale source de vérité
```

To understand the system's behavior, it is often necessary:

- to read the implementation;
    
- to read the tests;
    
- to consult the documentation;
    
- to ask the developers.
    

### Spec-Driven Development

In a specification-driven approach:

```text
Spécification = comportement attendu
Code          = comportement implémenté
Tests         = vérification de la correspondance
```

This does not mean that the specification replaces the code.

It provides an additional representation of the system, designed to be closer to the functional intent.

We can therefore represent the cycle as follows:

```mermaid
graph LR
    A[Pourquoi ?] --> B[Besoin]
    B --> C[Quoi ?]
    C --> D[Spécification]
    D --> E[Comment ?]
    E --> F[Design]
    F --> G[Implémentation]
    G --> H[Code]
```

This separation between **Why?**, **What?**, and **How?** is particularly useful when development is done in collaboration with an AI agent.

## 1.5 Why Use a Specification with an AI Agent?

Using a specification offers several advantages when development is partially performed by AI agents.

```mermaid
graph TD
    A[Spécification] --> B[Moins d'ambiguïté]
    A --> C[Contexte persistant]
    A --> D[Validation]
    A --> E[Travail multi-agents]
    A --> F[Historique]
    A --> G[Tests]
```

### Reducing Ambiguity

A specification requires making certain decisions explicit before implementation.

Instead of asking:

```text
Ajoute la suppression des comptes utilisateurs.
```

we can define:

```text
L'utilisateur peut demander la suppression de son compte.

La suppression rend immédiatement impossible
toute nouvelle authentification.

Les données définitivement supprimées ne doivent
plus être accessibles depuis l'application.
```

The interpretation space left to the agent becomes narrower.

The specification does not eliminate all ambiguities, but it allows identifying them earlier.

### Separating the Decision from Implementation

Without a specification:

```text
Utilisateur
    ↓
Agent
    ↓
Décision + conception + implémentation
```

The agent may make multiple types of decisions simultaneously.

With a specification:

```text
Utilisateur
    ↓
Spécification
    ↓
Validation
    ↓
Agent
    ↓
Implémentation
```

The developer can then review the proposed behavior before significant changes are made to the code.

This step is particularly important because an error in a specification is generally easier to correct than an error already propagated across multiple files.

### Preserving Context

A conversation with an agent is temporary.

A file in the repository is persistent.

```mermaid
graph LR
    A[Conversation] -->|Information utile| B[Fichier de spécification]
    B --> C[Git]
    C --> D[Agent A]
    C --> E[Agent B]
    C --> F[Développeur]
```

Important decisions can thus remain accessible:

- after closing a session;
    
- after several days;
    
- after a developer change;
    
- after an agent change;
    
- during a code review.
    

### Facilitating Work with Multiple Agents

The same specification can serve as a reference for multiple tools.

```mermaid
graph TD
    A[Spécification]
    A --> B[Codex]
    A --> C[Claude Code]
    A --> D[Cursor]
    A --> E[Développeur]

    B --> F[Projet]
    C --> F
    D --> F
    E --> F
```

The goal is for the essential context to belong to the project rather than a specific agent.

A new agent can then consult the specification before starting work.

### Facilitating Reviews

During a standard review, the developer primarily examines:

```text
Ancien code
    ↓
diff
    ↓
Nouveau code
```

With a specification, an additional dimension appears:

```text
Besoin
  ↓
Spec
  ↓
Diff
  ↓
Code
```

The reviewer can then ask two different questions:

```text
Le code est-il correctement écrit ?
```

and:

```text
Le code réalise-t-il réellement ce qui avait été demandé ?
```

These questions are not equivalent.

High-quality code can perfectly implement a poor interpretation of the requirement.

### Facilitating Test Creation

A well-written requirement can be associated with observable scenarios.

For example:

```markdown
### Requirement: Failed authentication

The system SHALL reject invalid credentials.

#### Scenario: Invalid password

- GIVEN an existing user
- WHEN the user provides an invalid password
- THEN authentication SHALL fail
```

This scenario directly provides information for creating a test:

```text
Précondition
    ↓
Action
    ↓
Résultat attendu
```

This principle creates a natural link between:

```mermaid
graph LR
    A[Requirement] --> B[Scenario]
    B --> C[Test]
    C --> D[Implementation]
```

### Preserving a History of Intentions

Git already preserves the history of the code.

With versioned specifications, it becomes possible to preserve part of the history of functional intentions.

We can then seek to understand:

```text
Pourquoi cette fonctionnalité existe-t-elle ?
```

```text
Quel comportement avait été demandé ?
```

```text
Quand cette exigence a-t-elle changé ?
```

```text
Quelle modification du code correspond à cette évolution ?
```

The repository then contains not only the technical outcome of decisions.

It can also preserve a representation of the decisions themselves.

### The developer remains responsible for the specification

Spec-Driven Development does not simply involve asking an LLM to generate a specification and then asking a second LLM to generate the code.

```mermaid
graph LR
    A[Besoin] --> B[Agent]
    B --> C[Spec générée]
    C --> D[Agent]
    D --> E[Code]
```

Such a chain does not guarantee that the initial need was correctly understood.

Human intervention therefore remains important at the validation stage.

```mermaid
graph TD
    A[Besoin] --> B[Proposition de spécification]
    B --> C{Validation humaine}
    C -->|À modifier| B
    C -->|Acceptée| D[Implémentation]
    D --> E[Validation]
```

The goal is not to remove the developer from the process.

Rather, it involves shifting part of their activity toward tasks where their judgment adds the most value:

- defining the problem;
    
- clarifying constraints;
    
- validating behaviors;
    
- choosing between multiple solutions;
    
- controlling the results.
    

The code then becomes a consequence of a previously articulated intention.

## Conclusion

Development assisted by AI agents makes it possible to automate a growing share of software implementation.

However, this capability simultaneously increases the importance of problem definition.

The more autonomous an agent is in determining **how** to perform a task, the more necessary it becomes to precisely define **what** it must accomplish.

Spec-Driven Development addresses this challenge by making the specification a central artifact of the development process.

```mermaid
graph TD
    A[Besoin humain] --> B[Spécification]
    B --> C[Conception]
    C --> D[Agent IA]
    D --> E[Code]
    E --> F[Tests]
    F --> G[Validation]
    G --> H[Logiciel]
    
    G -->|Écart| B
```

We can summarize this evolution as:

```text
Développement traditionnel
Besoin → Développeur → Code

Développement assisté par IA
Besoin → Prompt → Agent → Code

Spec-Driven Development
Besoin → Spécification → Agent → Code → Validation
```

The specification thus becomes the interface between human intention and the implementation carried out with the help of an agent.

In the next chapter, we will explore **OpenSpec**, a tool and methodology that enables the practical application of this approach by organizing specifications and their evolution directly within a software project's repository.

---

# 2. Introduction to OpenSpec

The **Spec-Driven Development** presented in the previous chapter constitutes a general approach: the expected behavior of the software is defined in specifications before or during its implementation.

However, it remains to determine how to concretely organize these specifications within a software project.

Several questions quickly arise:

- where to store specifications?
    
- how to version them?
    
- how to distinguish the current state of the software from an ongoing evolution?
    
- how to transmit this information to an AI agent?
    
- how to define the tasks to be performed?
    
- how to maintain the history of an evolution?
    
- how to evolve the specification alongside the code?
    

**OpenSpec** provides a solution to these issues by offering a lightweight framework designed for Spec-Driven Development with programming agents.

OpenSpec presents itself as a lightweight specification layer placed between the developer's intention and the implementation carried out by the agent. The goal is to enable humans and agents to agree on what needs to be built before modifying the code.

```mermaid
graph LR
    A[Besoin humain] --> B[OpenSpec]
    B --> C[Spécifications]
    C --> D[Agent IA]
    D --> E[Code]
    E --> F[Tests]
    F --> G[Validation]
```

OpenSpec therefore does not replace the developer, the agent, or Git.

It provides a common structure that allows these different elements to work around the same description of the system.

```mermaid
graph TD
    A[Développeur] --> O[OpenSpec]
    O --> B[Agent IA]
    O --> C[Git]
    O --> D[Spécifications]
    B --> E[Code]
    C --> D
    C --> E
```

## 2.1 What is OpenSpec?

OpenSpec is an Open Source framework for **Spec-Driven Development intended for programming agents**.

It aims to solve a problem we identified in the previous chapter: when a feature is described solely in a conversation with an LLM, important requirements remain trapped in the dialogue history.

OpenSpec moves this information into files belonging to the project.

We transition from:

```text
Conversation
    ↓
Prompt
    ↓
Agent
    ↓
Code
```

to:

```text
Conversation
    ↓
Spécification
    ↓
Fichiers OpenSpec
    ↓
Agent
    ↓
Code
```

The repository then contains not only:

```text
src/
tests/
docs/
```

but also the specifications that describe the expected behavior and ongoing changes.

The general structure of an OpenSpec project is based primarily on two main sets:

```text
openspec/
├── specs/
└── changes/
```

The `specs/` directory contains the specifications describing the currently expected behavior of the system. OpenSpec's documentation refers to it as the **source of truth**.

The `changes/` directory, on the other hand, contains proposed or in-progress modifications. Each change has its own directory and associated artifacts.

This distinction can be represented as follows:

```mermaid
graph TD
    O[OpenSpec]

    O --> S[specs/]
    O --> C[changes/]

    S --> S1[État actuel attendu]
    C --> C1[Évolutions proposées]
```

For example, suppose an application currently supports password-based authentication.

The current specification might describe:

```text
Authentication
    ↓
Email + Password
```

We now wish to add GitHub authentication.

OpenSpec does not immediately consider this new behavior as part of the software's current state.

Instead, it first creates a **change**.

```mermaid
graph LR
    A[Spec actuelle] --> B[Change: add-github-oauth]
    B --> C[Implémentation]
    C --> D[Validation]
    D --> E[Nouvelle spec actuelle]
```

This separation clearly distinguishes between:

```text
Ce que le logiciel doit faire actuellement
```

and:

```text
Ce que nous voulons qu'il fasse après la modification.
```

This is a fundamental idea in OpenSpec.

### OpenSpec as a layer between intention and code

OpenSpec can be considered an intermediate layer between human intention and implementation.

```mermaid
graph LR
    A[Intentions] --> B[OpenSpec]
    B --> C[Agent]
    C --> D[Code]
```

Without this layer, the agent would need to directly transform natural language into code:

```text
"Ajoute OAuth GitHub"
        ↓
       Agent
        ↓
       Code
```

With OpenSpec, this intention is progressively clarified:

```text
"Ajoute OAuth GitHub"
        ↓
     Proposal
        ↓
      Specs
        ↓
      Design
        ↓
      Tasks
        ↓
      Agent
        ↓
       Code
```

The main artifacts used to describe a change are currently:

- `proposal.md`: explains why the change is necessary and what it aims to achieve;
    
- `specs/`: describes modifications to requirements;
    
- `design.md`: outlines the chosen technical approach;
    
- `tasks.md`: lists the implementation tasks to be performed.
    

We will examine these artifacts in detail in the following chapters.

### An agent-oriented framework

OpenSpec is designed to work with various programming assistants and agents rather than being tied to a single provider or environment.

During project initialization, OpenSpec can install the necessary elements for the selected AI tool to understand OpenSpec's workflows and commands. The documentation states that OpenSpec supports many programming assistants and configures the selected tools during `openspec init`.

The desired architecture is therefore:

```mermaid
graph TD
    O[OpenSpec]

    O --> A[Agent A]
    O --> B[Agent B]
    O --> C[Agent C]

    A --> P[Projet]
    B --> P
    C --> P
```

Specifications are not meant to belong to the agent.

They belong to the **project**.

This distinction is important.

If we switch agents:

```text
Claude Code
     ↓
   Codex
```

the OpenSpec files remain unchanged.

```mermaid
graph LR
    A[Agent A] --> S[OpenSpec]
    S --> P[Projet]
    B[Agent B] --> S
```

The new agent can therefore recover a significant part of the context directly from the repository.

### OpenSpec and Git

OpenSpec files are project files.

They can therefore be versioned with Git alongside the source code.

```text
repository/
├── .git/
├── src/
├── tests/
├── docs/
└── openspec/
```

Git can then simultaneously preserve:

```text
historique du code
+
historique des spécifications
+
historique des changements
```

This allows functional and technical changes to be closely aligned.

```mermaid
graph TD
    G[Git]
    G --> C[Code]
    G --> S[Specifications]
    G --> T[Tests]
    G --> D[Design]
```

A Pull Request can thus include not only code modifications but also the artifacts needed to understand what the modification was intended to achieve.

## 2.2 OpenSpec Philosophy

OpenSpec does not aim to transform software development into a heavy documentation process.

Its current documentation presents four fundamental principles:

```text
fluid not rigid
iterative not waterfall
easy not complex
brownfield-first
```

In other words, OpenSpec favors a fluid process over a rigid one, an iterative approach over a waterfall model, simplicity over complexity, and prioritizes existing projects.

```mermaid
graph TD
    O[Philosophie OpenSpec]

    O --> A[Fluide]
    O --> B[Itérative]
    O --> C[Légère]
    O --> D[Brownfield-first]
```

### Fluid, not rigid

A traditional highly formalized process may impose a strict sequence of steps:

```text
Analyse
   ↓
Spécification
   ↓
Conception
   ↓
Implémentation
   ↓
Tests
```

Each phase must then be fully completed before moving to the next.

OpenSpec does not seek to enforce this workflow.

The process can evolve as the developer and agent discover new information.

```mermaid
graph LR
    A[Specification] --> B[Design]
    B --> C[Implementation]
    C --> D[Découverte]
    D --> A
```

For example, during implementation, the agent may discover that a technical constraint makes an assumption made in the design impossible.

The response does not necessarily consist of persisting at all costs.

The developer may revisit the design or the specification.

```text
Spec
 ↓
Design
 ↓
Code
 ↓
Nouvelle information
 ↓
Design
 ↓
Spec
```

The document is therefore not considered immutable.

### Iterative, not waterfall

Spec-Driven Development could easily be interpreted as a return to waterfall development:

```text
On écrit toute la spécification.
            ↓
On valide toute la spécification.
            ↓
On écrit tout le code.
```

This is not OpenSpec's philosophy.

The specification can evolve with the understanding of the problem. OpenSpec explicitly considers its workflow iterative: we learn during development and refine the artifacts accordingly.

One can have:

```mermaid
graph TD
    A[Besoin initial] --> B[Spec v1]
    B --> C[Exploration]
    C --> D[Spec v2]
    D --> E[Implementation]
    E --> F[Découverte]
    F --> G[Spec v3]
    G --> E
```

This approach is particularly well-suited for development with AI agents.

The agent can indeed participate in project exploration:

- search for relevant code;
    
- identify dependencies;
    
- detect an existing constraint;
    
- propose multiple solutions;
    
- reveal a case that had not been considered.
    

The process thus becomes a collaboration.

```mermaid
graph LR
    H[Humain] --> S[Spec]
    S --> A[Agent]
    A --> I[Informations]
    I --> H
    H --> S
```

### Easy, not complex

OpenSpec also aims to maintain low documentation complexity.

The goal is not to produce hundreds of pages of formal specifications before writing a single line of code.

The artifacts remain primarily composed of simple text files.

For example:

```text
proposal.md
design.md
tasks.md
spec.md
```

The official documentation describes OpenSpec as a lightweight framework and emphasizes minimal configuration.

This simplicity is important for several reasons.

First, a specification too costly to maintain risks quickly becoming outdated.

```mermaid
graph LR
    A[Documentation complexe] --> B[Coût élevé]
    B --> C[Mise à jour rare]
    C --> D[Documentation obsolète]
```

A lightweight specification instead aims to favor:

```mermaid
graph LR
    A[Format simple] --> B[Modification simple]
    B --> C[Mise à jour fréquente]
    C --> D[Spec plus proche du code]
```

### Brownfield-first

OpenSpec particularly emphasizes existing projects, which are generally referred to as **brownfield**.

A Greenfield project starts from scratch:

```text
Besoin
  ↓
Specs
  ↓
Code
```

A Brownfield project already has:

```text
Code
+
Base de données
+
Tests
+
Documentation
+
Utilisateurs
+
Historique
```

One might think that it would be necessary to fully specify the existing software before adopting OpenSpec.

This is not the recommended approach.

The OpenSpec documentation explains that an existing project can gradually build its specifications: the first change documents the part of the system it affects, the next enriches another part, and the coverage of specs builds up through actual work.

This evolution can be represented as follows:

```text
Projet existant
████████████████████████████
```

First change:

```text
Projet existant
██████████[SPEC]████████████
```

Second change:

```text
Projet existant
████[SPEC]█[SPEC]███████████
```

Then progressively:

```text
Projet existant
██[SPEC]██[SPEC]██[SPEC]████
```

It is therefore not necessary to start with:

```text
Comprendre et documenter 100 % du projet
                ↓
            OpenSpec
```

One can start with:

```text
Prochaine modification
        ↓
Partie concernée du projet
        ↓
Premières specs
```

This philosophy is particularly interesting for introducing OpenSpec into an old or large application.

## 2.3 OpenSpec is not a programming language

The name OpenSpec might suggest that it is a language for fully describing an application.

This is not the case.

OpenSpec is not:

- a programming language;
    
- a compiler;
    
- a modeling language comparable to UML;
    
- a formal verification language;
    
- a complete automatic application generator.
    

It primarily provides:

```text
OpenSpec
   │
   ├── une organisation
   ├── des conventions
   ├── des artefacts
   ├── un workflow
   ├── une CLI
   └── une intégration avec les agents IA
```

The CLI `openspec` provides commands to initialize the project, inspect its state, validate or manage specifications and changes. These commands complement those intended for agents.

It is therefore necessary to distinguish several levels.

```mermaid
graph TD
    A[OpenSpec]
    A --> B[Markdown]
    A --> C[Structure des fichiers]
    A --> D[Conventions]
    A --> E[CLI]
    A --> F[Workflow agentique]
```

### Natural language remains central

A large part of the specifications is written in natural language.

For example:

```markdown
### Requirement: Account deletion

The system SHALL allow an authenticated user
to request deletion of their account.
```

This text remains understandable by a developer.

But it also has a sufficiently regular structure to be efficiently interpreted by an agent.

Therefore, we seek a balance between two extremes.

On one side, a completely informal description:

```text
Il faudrait pouvoir supprimer son compte facilement,
mais sans faire n'importe quoi avec les données.
```

On the other side, a fully formal specification:

```text
∀u ∈ Users,
Authenticated(u) ∧ DeleteRequest(u)
⇒ Disabled(u)
```

OpenSpec primarily favors a structured but readable representation:

```markdown
### Requirement: Account deletion

The system SHALL disable authentication
after an account deletion request is confirmed.

#### Scenario: User confirms deletion

- GIVEN an authenticated user
- WHEN the user confirms account deletion
- THEN the system SHALL prevent further authentication
```

This approach allows the same artifact to be read by:

```mermaid
graph TD
    S[Specification]
    S --> H[Humain]
    S --> A[Agent IA]
```

This is an important feature of the system.

### OpenSpec does not execute the specification

An OpenSpec specification such as:

```markdown
### Requirement: User logout

The system SHALL allow an authenticated user
to terminate the current session.
```

does not automatically create the functionality.

An implementation is always required.

```mermaid
graph LR
    A[Spec] --> B[Agent ou développeur]
    B --> C[Code]
    C --> D[Programme exécutable]
```

The specification serves as an instruction and a reference.

The code remains responsible for the behavior that is actually executed.

Thus, we see the distinction mentioned earlier:

```text
SPECIFICATION
     ↓
Comportement attendu

CODE
     ↓
Comportement implémenté
```

### OpenSpec is not an agent either

Another possible confusion is to consider OpenSpec as an AI agent.

OpenSpec does not reason on behalf of the model.

We can distinguish:

```text
OpenSpec
    ↓
Organisation du contexte et du workflow

Agent IA
    ↓
Analyse, raisonnement et génération

Git
    ↓
Versionnement

Tests
    ↓
Vérification
```

These components are complementary.

```mermaid
graph TD
    H[Humain] --> O[OpenSpec]
    O --> A[Agent]
    A --> C[Code]
    C --> T[Tests]
    O --> T
    C --> G[Git]
    O --> G
```

OpenSpec therefore primarily serves to structure the information and the process that allows different actors to collaborate.

## 2.4 OpenSpec and Markdown

OpenSpec largely relies on text files, particularly Markdown files for its artifacts.

This choice is particularly well-suited for software development.

Markdown is a lightweight markup language that allows for simple representation of:
- titles;
- paragraphs;
- lists;
- tables;
- code blocks;
- links;
- check boxes.

For example:

```markdown
# Authentication

## Requirement: GitHub Authentication

The system SHALL allow users to authenticate
using their GitHub account.

### Scenario: Successful authentication

- GIVEN a valid GitHub account
- WHEN the user authorizes the application
- THEN the user SHALL be authenticated
```

The structure remains immediately understandable without special software.

### Human-readable

Unlike some highly structured formats:

```json
{
  "requirement": {
    "name": "GitHub Authentication",
    "shall": "allow users to authenticate"
  }
}
```

Markdown remains close to a traditional document.

```markdown
## Requirement: GitHub Authentication

The system SHALL allow users to authenticate
using their GitHub account.
```

The developer can therefore read it directly in:
- a text editor;
- an IDE;
- GitHub;
- GitLab;
- a documentation tool;
- a terminal.

### Easily interpreted by an LLM

Language models naturally handle text.

However, a Markdown structure provides additional markers:

```text
#
##
###
-
- [ ]
```

These elements make it easier to distinguish:

```text
Titre
Section
Requirement
Scenario
Liste
Task
```

Thus, we obtain a document that is both:

```mermaid
graph LR
    A[Markdown] --> B[Lisible humainement]
    A --> C[Structuré]
    A --> D[Lisible par un LLM]
```

### Easily versioned with Git

Another major advantage of text files is their natural integration with Git.

Consider the following specification:

```markdown
The system SHALL keep a session active for 24 hours.
```

Then the modification:

```markdown
The system SHALL keep a session active for 12 hours.
```

Git can directly represent the change:

```diff
-The system SHALL keep a session active for 24 hours.
+The system SHALL keep a session active for 12 hours.
```

The developer can immediately identify what has changed.

```mermaid
graph LR
    A[Spec v1] --> B[Git diff]
    C[Spec v2] --> B
    B --> D[Modification visible]
```

This is much more difficult with some binary formats.

### Specifications become repository artifacts

Since specifications are stored as files, they can follow the same practices as code:

```text
Commit
Pull Request
Code Review
Branch
Merge
Tag
History
```

For example:

```text
git commit
    │
    ├── src/auth.py
    ├── tests/test_auth.py
    └── openspec/changes/add-github-auth/...
```

A Git change can then group:

```text
Pourquoi ?
    ↓
Proposal

Quoi ?
    ↓
Spec

Comment ?
    ↓
Design

À faire ?
    ↓
Tasks

Résultat
    ↓
Code + Tests
```

This proximity between the specification and the implementation constitutes one of the main benefits of using versioned text files.

### Markdown does not mean lack of structure

A Markdown document may appear free-form.

One could write:

```markdown
# Login

Faudrait ajouter GitHub.

Ça serait bien de garder les mots de passe aussi.

Attention aux vieux comptes.
```

This document is technically Markdown.

But it does not necessarily constitute a good specification.

OpenSpec therefore adds **conventions and organization** above the Markdown format.

```mermaid
graph TD
    A[Markdown] --> B[Syntaxe de document]
    C[Conventions OpenSpec] --> D[Structure sémantique]
    B --> E[Spécification OpenSpec]
    D --> E
```

In other words:

```text
Markdown
    ≠
OpenSpec
```

but:

```text
Markdown
+
Structure
+
Conventions
+
Workflow
=
Artefacts OpenSpec
```

This distinction is essential.

Markdown provides the textual representation.

OpenSpec provides the way to organize and use this information in a development process.

## 2.5 The concept of source of truth

One of the most important concepts in OpenSpec is that of **source of truth**, or source of truth.

In OpenSpec, the main directory `specs/` describes the currently expected behavior of the software. The official documentation explicitly distinguishes this source of truth from the `changes/` directory, which contains proposed modifications.

We can therefore represent:

```text
openspec/specs/
       ↓
Ce que le système
doit faire aujourd'hui
```

and:

```text
openspec/changes/
       ↓
Ce que nous proposons
de modifier
```

Consider a system currently possessing:

```text
specs/
└── authentication/
    └── spec.md
```

The specification might indicate:

```markdown
### Requirement: Password Authentication

The system SHALL allow registered users
to authenticate using an email address and password.
```

We now want to add GitHub OAuth.

We then create a change:

```text
changes/
└── add-github-oauth/
```

This change can declare a new requirement:

```markdown
### Requirement: GitHub Authentication

The system SHALL allow registered users
to authenticate using GitHub.
```

During development, we therefore have two conceptual realities:

```mermaid
graph TD
    A[État actuel]
    A --> B[Password authentication]

    C[Changement proposé]
    C --> D[GitHub authentication]
```

When the modification is complete and archived, its specifications can be integrated into the main specs. OpenSpec describes this mechanism as the transition of specifications from the change directory to the main `specs/` directory.

We then obtain:

```mermaid
graph LR
    A[Current Spec] --> C[Merge]
    B[Change Spec] --> C
    C --> D[New Current Spec]
```

The source of truth evolves.

```text
Spec N
  +
Change
  ↓
Spec N+1
```

This idea will be fundamental when we study **Delta Specs**.

## 2.6 OpenSpec as a persistent project memory

With exclusively conversational development, a significant portion of knowledge can remain in the agent's history.

```text
Chat
├── décision A
├── décision B
├── contrainte C
└── correction D
```

The problem arises when the session disappears or another agent takes over the project.

```mermaid
graph LR
    A[Session A] --> B[Contexte]
    B -. perdu .-> C[Session B]
```

OpenSpec aims to move part of this knowledge into the repository.

```mermaid
graph LR
    A[Conversation] --> B[Artefacts OpenSpec]
    B --> C[Git]
    C --> D[Session A]
    C --> E[Session B]
    C --> F[Développeur]
```

The important memory thus becomes less dependent on conversation.

We can consider two types of memory:

```text
Mémoire conversationnelle
    ↓
Temporaire

Mémoire du projet
    ↓
Persistante
```

OpenSpec primarily belongs to the second category.

This does not mean that every discussion must be preserved.

Rather, we should preserve decisions that durably influence the behavior or implementation of the software.

For example:

```text
Discussion :
"On pourrait utiliser Redis ou la base SQL."

          ↓ décision

design.md :
"Les sessions sont stockées dans Redis."
```

Or:

```text
Discussion :
"Que se passe-t-il si GitHub ne retourne pas d'email ?"

          ↓ décision

spec.md :
"The system SHALL reject automatic account creation
when no verified email address is provided."
```

Conversation allows exploration.

Specification and design allow preserving the decision.

```mermaid
graph LR
    A[Discussion] --> B[Décision]
    B --> C[Spec / Design]
    C --> D[Git]
```

## 2.7 Position of OpenSpec in the development process

OpenSpec does not seek to replace existing tools.

It complements the process.

We can represent a modern development chain as follows:

```mermaid
graph TD
    A[Besoin]
    A --> B[OpenSpec]
    B --> C[Agent IA]
    C --> D[Code]
    C --> E[Tests]
    D --> F[Git]
    E --> F
    B --> F
    F --> G[Pull Request]
    G --> H[Code Review]
    H --> I[Merge]
```

Each tool retains its role.

| Element | Role |
| --- | --- |
| OpenSpec | Describe the need and organize its evolution |
| AI Agent | Analyze and produce implementation |
| Code | Implement behavior |
| Tests | Verify behavior |
| Git | Version artifacts |
| Pull Request | Present and discuss changes |
| CI | Automatically verify the project |
| Developer | Decide and validate |

OpenSpec primarily adds information that was often implicit:

```text
Pourquoi cette modification existe-t-elle
et quel comportement doit-elle produire ?
```

This information then becomes a first-class artifact of the project.

## Conclusion

OpenSpec is a lightweight framework enabling the application of Spec-Driven Development to projects developed with the help of AI agents.

Its primary goal can be summarized as:

```text
Ne pas demander directement :

Besoin → Agent → Code

Mais introduire une représentation persistante
du résultat attendu :

Besoin → OpenSpec → Agent → Code
```

OpenSpec is based on several fundamental ideas:

```mermaid
graph TD
    O[OpenSpec]

    O --> A[Specifications]
    O --> B[Changes]
    O --> C[Markdown]
    O --> D[Git]
    O --> E[Agents IA]
    O --> F[Workflow itératif]
```

We can also summarize its philosophy as:

```text
Fluid
    ↓
Le workflow peut évoluer

Iterative
    ↓
La spécification peut être raffinée

Easy
    ↓
Les artefacts restent légers

Brownfield-first
    ↓
On peut commencer sur un projet existant
```

Finally, it is important to remember that OpenSpec is neither a programming language nor an AI agent.

It primarily constitutes:

```text
des conventions
+
des fichiers
+
une organisation
+
un workflow
+
des outils
```

enabling an explicit relationship between:

```text
INTENTION
    ↓
SPECIFICATION
    ↓
CONCEPTION
    ↓
IMPLEMENTATION
```

In the next chapter, we will examine **the architecture of an OpenSpec project**, its initialization, and the role of the `specs/`, `changes/` directories as well as the `config.yaml` file.

---

# 3. Architecture of an OpenSpec Project

In previous chapters, we have studied the principle of **Spec-Driven Development** and the role of OpenSpec in this process.

We will now focus on the concrete organization of a project using OpenSpec.

One of OpenSpec's goals is to maintain a structure simple enough for developers and AI agents to quickly identify:

- the currently expected behavior of the software;
    
- ongoing changes;
    
- the reason for a change;
    
- evolving requirements;
    
- technical choices made;
    
- tasks remaining to be completed.
    

The fundamental structure is based on two directories:

```text
openspec/
├── specs/
└── changes/
```

`specs/` represents the **source of truth for the current behavior** of the software, while `changes/` contains proposed or ongoing changes. Each change has its own directory containing the necessary artifacts for understanding and implementing it.

```mermaid
graph TD
    O[openspec/]

    O --> S[specs/]
    O --> C[changes/]

    S --> S1[Comportement actuel]
    C --> C1[Évolutions proposées]
```

This separation can be compared to the operation of Git.

In Git, we can have:

```text
état actuel
+
diff
=
nouvel état
```

In OpenSpec, we find a similar concept:

```text
specifications actuelles
+
spécification du changement
=
futures spécifications
```

The `openspec/` directory thus becomes a structured representation of the project's functional evolution.

## 3.1 Initializing OpenSpec in a Project

OpenSpec provides a command-line interface, or **CLI**, for initializing and managing OpenSpec information in a project.

The main initialization command is:

```bash
openspec init
```

This command initializes OpenSpec in the current project and also allows configuring the AI-assisted programming tools to be used. The CLI distinguishes between commands primarily intended for the user and those that can be used by agents or scripts; `openspec init` is an interactive command intended for project initialization.

The command is typically run from the root of the repository:

```text
my-project/
├── src/
├── tests/
├── README.md
└── .git/
```

```bash
cd my-project
openspec init
```

After initialization, OpenSpec adds its own structure to the project.

Conceptually, we obtain:

```text
my-project/
├── src/
├── tests/
├── README.md
├── .git/
└── openspec/
    ├── specs/
    ├── changes/
    └── config.yaml
```

The exact content of the project can be supplemented with files intended for the different AI agents selected during initialization. OpenSpec can, for example, install specific commands or skills depending on the chosen tool and active workflow profile.

We can therefore distinguish two types of elements created:

```mermaid
graph TD
    A[openspec init]

    A --> B[Structure OpenSpec]
    A --> C[Intégration avec les agents]

    B --> D[specs/]
    B --> E[changes/]
    B --> F[config.yaml]

    C --> G[Skills]
    C --> H[Commandes]
```

### Initialization and AI Agents

During initialization, OpenSpec can be configured for different programming assistants.

For example, a non-interactive initialization can explicitly specify the tools:

```bash
openspec init --tools claude,cursor
```

It is also possible to request configuration for all supported tools:

```bash
openspec init --tools all
```

or to configure no tools at all:

```bash
openspec init --tools none
```

OpenSpec adapts the generated files to the selected tools. For example, some assistants receive specific commands, while Codex currently uses **skills** placed under `.agents/skills/`.

The complete repository structure can therefore conceptually look like:

```text
my-project/
├── src/
├── tests/
├── openspec/
│   ├── specs/
│   ├── changes/
│   └── config.yaml
│
├── <fichiers propres à l'agent A>
├── <fichiers propres à l'agent B>
└── ...
```

It is important not to confuse these two categories.

Agent-specific files are primarily intended to teach the agent **how to use OpenSpec**.

The directory:

```text
openspec/
```

contains **project-specific information and its evolution** instead.

```mermaid
graph LR
    A[Configuration de l'agent] --> B[Comment travailler]
    C[openspec/] --> D[Sur quoi travailler]
```

### Why Initialize OpenSpec at the Project Root?

The goal is for code and specifications to follow the same lifecycle.

Consider a repository:

```text
my-project/
├── src/
├── tests/
├── docs/
├── openspec/
└── .git/
```

Git can then version both:

```text
code
+
tests
+
documentation
+
spécifications
+
historique des changements
```

This allows, for example, a Git branch:

```text
feature/github-auth
```

to contain both:

```text
src/auth/
tests/auth/
openspec/changes/add-github-auth/
```

Functional changes and their implementation can thus be examined within the same repository.

## 3.2 General Structure of the `openspec/` Directory

The current documentation presents the following fundamental structure:

```text
openspec/
├── specs/
│   └── <domain>/
│       └── spec.md
│
└── changes/
    └── <change-name>/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── <domain>/
                └── spec.md
```

To this organization, the following may be added:

```text
openspec/config.yaml
```

which contains the project-specific OpenSpec configuration.

A change may also have an optional metadata file:

```text
.openspec.yaml
```

in its own directory.

A more complete structure can thus be represented as:

```text
openspec/
├── config.yaml
│
├── specs/
│   ├── authentication/
│   │   └── spec.md
│   ├── users/
│   │   └── spec.md
│   └── payments/
│       └── spec.md
│
└── changes/
    ├── add-github-auth/
    │   ├── .openspec.yaml
    │   ├── proposal.md
    │   ├── design.md
    │   ├── tasks.md
    │   └── specs/
    │       └── authentication/
    │           └── spec.md
    │
    └── add-user-avatar/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── users/
                └── spec.md
```

We can represent the relationships between these elements:

```mermaid
graph TD
    O[openspec/]

    O --> CFG[config.yaml]
    O --> S[specs/]
    O --> C[changes/]

    S --> AUTH[authentication/spec.md]
    S --> USERS[users/spec.md]
    S --> PAY[payments/spec.md]

    C --> CH1[add-github-auth/]
    C --> CH2[add-user-avatar/]

    CH1 --> P1[proposal.md]
    CH1 --> D1[design.md]
    CH1 --> T1[tasks.md]
    CH1 --> DS1[specs/authentication/spec.md]

    CH2 --> P2[proposal.md]
    CH2 --> D2[design.md]
    CH2 --> T2[tasks.md]
    CH2 --> DS2[specs/users/spec.md]
```

This organization translates several fundamental concepts.

```text
config.yaml
    ↓
Comment OpenSpec doit fonctionner dans ce projet

specs/
    ↓
Quel est le comportement actuel du logiciel ?

changes/
    ↓
Quels comportements voulons-nous modifier ?
```

## 3.3 The `specs/` directory: the source of truth

The directory:

```text
openspec/specs/
```

contains the specifications describing the **currently expected** behavior of the system.

OpenSpec considers it its **source of truth**.

This means that if we want to know the currently accepted functional behavior of a part of the software, we should be able to consult the corresponding specification.

Consider an application with three major features:

```text
Authentification
Gestion des utilisateurs
Paiements
```

We can obtain:

```text
openspec/
└── specs/
    ├── authentication/
    │   └── spec.md
    ├── users/
    │   └── spec.md
    └── payments/
        └── spec.md
```

Each directory represents a domain or a **capability** of the software.

```mermaid
graph TD
    S[specs/]

    S --> A[authentication]
    S --> U[users]
    S --> P[payments]

    A --> AS[spec.md]
    U --> US[spec.md]
    P --> PS[spec.md]
```

### Example: the `authentication` capability

We might have:

```text
openspec/specs/authentication/spec.md
```

containing, for example:

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

The system SHALL allow a registered user
to authenticate using an email address and password.

#### Scenario: Valid credentials

- GIVEN a registered user
- WHEN the user provides valid credentials
- THEN the system SHALL authenticate the user

#### Scenario: Invalid credentials

- GIVEN a registered user
- WHEN the user provides an invalid password
- THEN the system SHALL reject authentication
```

This specification describes the expected behavior **today**.

It does not describe a future idea.

It does not necessarily describe all the classes used.

It does not necessarily describe the database.

It primarily answers:

```text
Que fait actuellement le système ?
```

### Source of truth does not mean exhaustive code description

It would be incorrect to imagine:

```text
1 ligne de code
    ↓
1 ligne de spécification
```

The specification primarily describes the **observable behavior** of the system.

The code describes its implementation.

```mermaid
graph LR
    A[spec.md] -->|décrit| B[Comportement]
    C[Code] -->|implémente| B
```

The desired relationship is:

```text
Specification
     ↓
Voici ce qui doit se produire

Implementation
     ↓
Voici comment nous obtenons ce comportement
```

For example, the specification might indicate:

```markdown
The system SHALL expire an inactive session
after 30 minutes.
```

It does not necessarily need to specify whether this expiration is implemented with:

```text
Redis
PostgreSQL
JWT
une table SQL
un cache distribué
```

if those choices do not affect the observable behavior.

These details fall more under **design**.

### The source of truth evolves

The content of `specs/` is not fixed.

When a feature evolves, the specifications evolve as well.

Suppose:

```text
Version actuelle :

Authentication
└── Password
```

We then add GitHub OAuth.

After validation and archiving the change, the current spec might become:

```text
Authentication
├── Password
└── GitHub OAuth
```

We can represent this evolution:

```mermaid
graph LR
    A[Spec N] --> B[Change]
    B --> C[Implémentation]
    C --> D[Archive]
    D --> E[Spec N+1]
```

The important idea is therefore:

```text
specs/
≠
documentation historique
```

but:

```text
specs/
=
état fonctionnel actuellement accepté
```

## 3.4 Organizing specifications by capability

OpenSpec organizes main specifications by functional domain, often referred to as **capability** in its terminology. The documentation provides examples such as `auth`, `payments`, or `ui` domains.

A capability represents a coherent ability of the system.

For example:

```text
authentication
users
billing
notifications
search
permissions
```

An architecture might look like:

```text
openspec/specs/
├── authentication/
│   └── spec.md
├── authorization/
│   └── spec.md
├── users/
│   └── spec.md
├── notifications/
│   └── spec.md
└── payments/
    └── spec.md
```

It is preferable to reason in terms of **functional behavior** rather than automatically copying the technical architecture.

For example, a project might have:

```text
src/
├── controllers/
├── models/
├── repositories/
├── services/
└── utils/
```

It would generally be irrelevant to create:

```text
openspec/specs/
├── controllers/
├── models/
├── repositories/
├── services/
└── utils/
```

since these directories mainly represent the technical organization of the code.

A more functional organization would be:

```text
openspec/specs/
├── authentication/
├── users/
├── orders/
└── payments/
```

We then separate:

```mermaid
graph LR
    A[Architecture du code] --> B[Comment le logiciel est construit]
    C[Capabilities OpenSpec] --> D[Ce que le logiciel sait faire]
```

### Example: e-commerce application

Consider an online store.

The code might be organized as follows:

```text
src/
├── api/
├── database/
├── services/
├── repositories/
├── workers/
└── frontend/
```

OpenSpec capabilities could be:

```text
openspec/specs/
├── authentication/
├── catalog/
├── cart/
├── checkout/
├── payments/
├── orders/
└── shipping/
```

This organization better answers the question:

```text
Quelles capacités le système fournit-il ?
```

rather than:

```text
Dans quels fichiers le code est-il réparti ?
```

### Granularity of a capability

A capability that is too broad can become difficult to maintain.

For example:

```text
openspec/specs/application/
```

for the entire software would likely be too general.

Conversely:

```text
openspec/specs/change-email-button-color/
```

would likely be too specific.

A capability should represent a sufficiently stable domain.

For example:

```text
users
authentication
permissions
notifications
```

Changes, on the other hand, are more precise:

```text
add-github-auth
add-password-reset
add-admin-role
send-login-notification
```

We obtain:

```mermaid
graph TD
    A[Capability: authentication]

    A --> B[Change: add-github-auth]
    A --> C[Change: add-password-reset]
    A --> D[Change: add-two-factor-authentication]
```

The capability is durable.

The change is temporary.

```text
Capability
    ↓
Partie durable du comportement

Change
    ↓
Transformation ponctuelle de ce comportement
```

## 3.5 The `changes/` directory

The second major directory in OpenSpec is:

```text
openspec/changes/
```

It contains proposed or in-progress changes.

OpenSpec considers each change as an **autonomous work unit**, grouping in a single folder all the information necessary to understand and implement this evolution.

For example:

```text
openspec/changes/
├── add-github-auth/
├── add-two-factor-auth/
└── improve-session-security/
```

Several changes can coexist.

```mermaid
graph TD
    C[changes/]

    C --> A[add-github-auth]
    C --> B[add-two-factor-auth]
    C --> D[improve-session-security]
```

This feature allows working in parallel on different improvements.

The OpenSpec documentation emphasizes that a change is isolated in its own directory, which facilitates parallel work, review, and history preservation during archiving.

### A change = a directory

Consider:

```text
openspec/changes/add-github-auth/
```

The directory may contain:

```text
add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
    └── authentication/
        └── spec.md
```

Optionally:

```text
.openspec.yaml
```

may also contain metadata specific to the change.

Each element answers a different question.

```text
proposal.md
    ↓
Pourquoi faisons-nous ce changement ?

specs/
    ↓
Qu'est-ce qui change dans le comportement ?

design.md
    ↓
Comment allons-nous le réaliser ?

tasks.md
    ↓
Quelles opérations faut-il effectuer ?
```

The OpenSpec documentation actually represents the logical sequence of artifacts as: `proposal → specs → design → tasks → implement`.

```mermaid
graph LR
    A[proposal.md] --> B[specs/]
    B --> C[design.md]
    C --> D[tasks.md]
    D --> E[Implementation]

    A -. why .-> A1[Pourquoi ?]
    B -. what .-> B1[Quoi ?]
    C -. how .-> C1[Comment ?]
    D -. steps .-> D1[Étapes]
```

We will examine these artifacts in detail in the next chapter.

### Why group all artifacts together?

Imagine an organization where information is scattered:

```text
docs/features/github-auth.md
docs/design/oauth.md
issues/127
notes/tasks-auth.md
specs/authentication.md
```

To understand the modification, a developer or agent would need to find multiple documents.

OpenSpec prefers:

```text
changes/add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
```

This results in:

```mermaid
graph TD
    C[Change]

    C --> P[Intent]
    C --> S[Requirements]
    C --> D[Design]
    C --> T[Tasks]
```

The change becomes a unit of understanding.

### Naming a change

The name of the change should allow its purpose to be understood quickly.

For example:

```text
add-github-auth
```

is preferable to:

```text
change-42
```

Similarly:

```text
improve-session-timeout
```

is more informative than:

```text
session-update
```

Generally, short and action-oriented names will be favored:

```text
add-github-auth
add-two-factor-auth
remove-legacy-login
improve-password-reset
support-user-avatar
```

This allows for an immediately understandable directory structure:

```text
changes/
├── add-github-auth/
├── add-two-factor-auth/
├── remove-legacy-login/
└── improve-password-reset/
```

## 3.6 Delta Specs within a change

The directory:

```text
changes/<change-name>/specs/
```

does not necessarily contain a full copy of the main specifications.

It primarily contains **Delta Specs**, which describe what changes relative to the current specifications. This is one of the core concepts of OpenSpec.

Suppose the current specification is:

```text
openspec/specs/authentication/spec.md
```

and a change concerns GitHub authentication.

We would have:

```text
openspec/
├── specs/
│   └── authentication/
│       └── spec.md
│
└── changes/
    └── add-github-auth/
        └── specs/
            └── authentication/
                └── spec.md
```

It's important to distinguish between the two files.

The first:

```text
openspec/specs/authentication/spec.md
```

means:

```text
Voici comment l'authentification
doit fonctionner actuellement.
```

The second:

```text
openspec/changes/add-github-auth/specs/authentication/spec.md
```

means:

```text
Voici ce que le changement
add-github-auth modifie dans l'authentification.
```

```mermaid
graph LR
    A[Current authentication spec]
    B[Delta: add-github-auth]

    A --> C[Future authentication spec]
    B --> C
```

### Do not copy the entire specification

Suppose the current spec has twenty requirements.

The change adds only one.

It would be possible to copy:

```text
20 exigences existantes
+
1 nouvelle exigence
```

but this would introduce a lot of duplication.

OpenSpec prefers to record only:

```text
+ 1 nouvelle exigence
```

This logic resembles that of a Git diff.

```text
Git :

fichier actuel
+
diff
=
nouveau fichier
```

OpenSpec:

```text
spec actuelle
+
delta spec
=
nouvelle spec
```

Delta Specs often use categories such as:

```text
ADDED
MODIFIED
REMOVED
```

to indicate the nature of the change.

For example:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow registered users
to authenticate using GitHub.
```

We will explore this mechanism in much greater detail in the chapter dedicated to Delta Specs.

## 3.7 Multiple changes can modify the same capability

The separation between `specs/` and `changes/` also allows multiple changes to simultaneously affect the same capability.

For example:

```text
openspec/specs/authentication/spec.md
```

is the current source of truth.

Meanwhile:

```text
changes/
├── add-github-auth/
│   └── specs/
│       └── authentication/
│           └── spec.md
│
└── add-two-factor-auth/
    └── specs/
        └── authentication/
            └── spec.md
```

Two different improvements therefore concern:

```text
authentication
```

without the main specification being immediately replaced.

```mermaid
graph TD
    A[authentication/spec.md]

    A --> B[add-github-auth]
    A --> C[add-two-factor-auth]

    B --> D[Future authentication]
    C --> D
```

This organization allows distinguishing:

```text
État accepté
```

from:

```text
Travail en cours
```

We find a similar concept to Git branches:

```text
main
    ↓
état accepté

feature branch
    ↓
évolution en cours
```

Although the two mechanisms are not equivalent, the analogy is useful:

```text
Git
    → évolution du code

OpenSpec change
    → évolution de la spécification
```

## 3.8 Archiving changes

Once a change is completed and accepted, it is no longer necessary to keep it among active changes.

OpenSpec then plans for its archiving.

During archiving, Delta Specs can be merged into the main specifications, and the change directory is moved to:

```text
openspec/changes/archive/
```

with a date in its name.

We can therefore have:

```text
openspec/
├── specs/
│   └── authentication/
│       └── spec.md
│
└── changes/
    ├── add-two-factor-auth/
    │   └── ...
    │
    └── archive/
        └── 2026-08-10-add-github-auth/
            ├── proposal.md
            ├── design.md
            ├── tasks.md
            └── specs/
                └── authentication/
                    └── spec.md
```

The change `add-github-auth` is no longer active.

Its result has been integrated into the source of truth.

```mermaid
graph LR
    A[Current Specs]
    B[Active Change]

    A --> C[Archive]
    B --> C

    C --> D[Updated Specs]
    C --> E[Archived Change]
```

This allows us to maintain a distinction between:

```text
changes/
    ↓
travail actuellement en cours
```

and:

```text
changes/archive/
    ↓
travail terminé
```

### Why preserve the archived change?

One might simply delete the directory.

But it contains interesting information.

For example:

```text
proposal.md
    ↓
Pourquoi avons-nous fait cela ?

design.md
    ↓
Quelle solution avions-nous choisie ?

specs/
    ↓
Quel comportement avait été modifié ?

tasks.md
    ↓
Quel travail avait été prévu ?
```

The archive thus becomes a form of decision history.

```mermaid
graph TD
    A[Archive]

    A --> B[Intentions passées]
    A --> C[Décisions techniques]
    A --> D[Évolutions fonctionnelles]
    A --> E[Travail réalisé]
```

This information can complement the Git history.

Git handles very well:

```text
Quelles lignes ont été modifiées ?
```

An archived OpenSpec change can facilitate answering:

```text
Pourquoi ces lignes ont-elles été modifiées ?
```

## 3.9 The `config.yaml` file

The file:

```text
openspec/config.yaml
```

allows configuring OpenSpec for a project.

The current documentation presents it as the primary means to customize OpenSpec for a team. It can define the schema used, add project context, and enforce rules specific to different artifacts.

An example configuration might be:

```yaml
schema: spec-driven

context: |
  Tech stack: Python, PostgreSQL, Redis
  API: REST
  Tests: pytest
  All public APIs must remain backwards compatible.

rules:
  proposal:
    - Identify affected components
    - Explicitly list out-of-scope items

  specs:
    - Use Given/When/Then scenarios

operations:
  apply:
    guidance:
      - Run focused tests before the complete test suite
```

We can distinguish several categories.

```mermaid
graph TD
    C[config.yaml]

    C --> S[schema]
    C --> CTX[context]
    C --> R[rules]
    C --> O[operations]
```

### The `schema` field

The field:

```yaml
schema: spec-driven
```

defines the default schema used.

A schema determines, among other things, which artifact types and workflow are associated with changes.

With a default configuration:

```yaml
schema: spec-driven
```

the command:

```bash
openspec new change add-github-auth
```

can automatically use this schema instead of requiring it to be specified explicitly.

We will explore advanced schemas in a later section.

### The `context` field

The field:

```yaml
context: |
```

allows providing general information about the project.

For example:

```yaml
context: |
  Backend: Python 3.13
  Framework: FastAPI
  Database: PostgreSQL
  Cache: Redis
  Tests: pytest
```

This information can be provided to agents during artifact generation. The current documentation states that the project context is injected into all generated artifacts.

This avoids having to repeat in each prompt:

```text
Le projet utilise Python.
Le projet utilise PostgreSQL.
Les tests sont faits avec pytest.
```

We move this knowledge to:

```text
openspec/config.yaml
```

```mermaid
graph LR
    A[config.yaml] --> B[Project context]
    B --> C[Proposal]
    B --> D[Specs]
    B --> E[Design]
    B --> F[Tasks]
```

This approach aligns with the principle previously studied:

```text
Contexte important
        ↓
Projet
```

rather than:

```text
Contexte important
        ↓
Historique du chat
```

### The `rules` field

`rules` allows adding specific rules to certain artifacts.

For example:

```yaml
rules:
  proposal:
    - Include a rollback plan

  specs:
    - Use Given/When/Then scenarios
```

The rule:

```text
Include a rollback plan
```

will apply to the `proposal`.

The rule:

```text
Use Given/When/Then scenarios
```

will apply to specifications.

Unlike the general context, rules are injected only for the relevant artifact.

We can therefore represent:

```mermaid
graph TD
    A[config.yaml]

    A --> C[context]
    A --> R[rules]

    C --> P[proposal]
    C --> S[specs]
    C --> D[design]
    C --> T[tasks]

    R --> RP[proposal rules]
    R --> RS[spec rules]
```

This distinction helps avoid burdening each agent with unnecessary instructions.

### The `operations` field

The current configuration can also provide instructions associated with certain OpenSpec operations, particularly `apply` or `archive`.

For example:

```yaml
operations:
  apply:
    guidance:
      - Run unit tests before integration tests

  archive:
    guidance:
      - Verify documentation has been updated
```

These instructions pertain more to **workflow execution** than to artifact writing.

We therefore obtain:

```text
context
    ↓
Informations générales sur le projet

rules
    ↓
Instructions propres à un type d'artefact

operations
    ↓
Instructions propres à une opération
```

## 3.10 The `.openspec.yaml` file of a change

A change can also have:

```text
.openspec.yaml
```

The current documentation presents it as an optional file containing metadata specific to the change.

We can therefore have:

```text
changes/
└── add-github-auth/
    ├── .openspec.yaml
    ├── proposal.md
    ├── design.md
    ├── tasks.md
    └── specs/
```

We need to distinguish:

```text
openspec/config.yaml
```

and:

```text
openspec/changes/<change>/.openspec.yaml
```

The first concerns:

```text
le projet OpenSpec dans son ensemble
```

The second concerns:

```text
un changement particulier
```

```mermaid
graph TD
    A[openspec/config.yaml] --> B[Configuration du projet]

    C[change/.openspec.yaml] --> D[Métadonnées du changement]
```

This separation follows a common configuration principle:

```text
Global au projet
    ↓
config.yaml

Local à l'unité de travail
    ↓
.openspec.yaml
```

## 3.11 A complete architecture example

Consider an existing web application.

It has:

- email and password authentication;
    
- user management;
    
- a payment system;
    
- notifications.
    

The repository could be structured as:

```text
my-application/
├── src/
│   ├── auth/
│   ├── users/
│   ├── payments/
│   └── notifications/
│
├── tests/
│
├── docs/
│
├── openspec/
│   ├── config.yaml
│   │
│   ├── specs/
│   │   ├── authentication/
│   │   │   └── spec.md
│   │   ├── users/
│   │   │   └── spec.md
│   │   ├── payments/
│   │   │   └── spec.md
│   │   └── notifications/
│   │       └── spec.md
│   │
│   └── changes/
│       ├── add-github-auth/
│       │   ├── proposal.md
│       │   ├── design.md
│       │   ├── tasks.md
│       │   └── specs/
│       │       └── authentication/
│       │           └── spec.md
│       │
│       ├── add-user-avatar/
│       │   ├── proposal.md
│       │   ├── design.md
│       │   ├── tasks.md
│       │   └── specs/
│       │       └── users/
│       │           └── spec.md
│       │
│       └── archive/
│           └── 2026-06-15-add-email-notifications/
│               ├── proposal.md
│               ├── design.md
│               ├── tasks.md
│               └── specs/
│                   └── notifications/
│                       └── spec.md
│
└── .git/
```

This directory structure immediately conveys several things.

### The currently accepted behaviors

```text
specs/
├── authentication/
├── users/
├── payments/
└── notifications/
```

### The currently in-progress modifications

```text
changes/
├── add-github-auth/
└── add-user-avatar/
```

### The completed modifications

```text
changes/archive/
└── 2026-06-15-add-email-notifications/
```

We can represent the entire structure:

```mermaid
graph TD
    PROJECT[Projet]

    PROJECT --> CURRENT[Specs actuelles]
    PROJECT --> ACTIVE[Changes actifs]
    PROJECT --> HISTORY[Changes archivés]

    CURRENT --> AUTH[Authentication]
    CURRENT --> USERS[Users]
    CURRENT --> PAY[Payments]
    CURRENT --> NOTIF[Notifications]

    ACTIVE --> GH[Add GitHub Auth]
    ACTIVE --> AVATAR[Add User Avatar]

    HISTORY --> EMAIL[Add Email Notifications]
```

This structure constitutes a form of functional evolution mapping for the software.

## 3.12 Relationship between capability and change

It is important to clearly distinguish these two concepts.

Consider:

```text
authentication
```

This is a capability.

It can exist throughout the entire lifetime of the project.

At various points in time, multiple changes may modify it:

```text
2026
├── add-github-auth
├── add-password-reset
└── improve-session-security

2027
├── add-passkeys
└── remove-password-auth
```

The capability remains:

```text
authentication
```

but its behavior evolves.

```mermaid
graph TD
    A[authentication]

    A --> C1[add-github-auth]
    A --> C2[add-password-reset]
    A --> C3[improve-session-security]
    A --> C4[add-passkeys]
    A --> C5[remove-password-auth]
```

We can therefore summarize:

```text
Capability
    ↓
Qu'est-ce que le système sait faire ?

Change
    ↓
Comment cette capacité évolue-t-elle ?
```

The cycle is:

```mermaid
graph LR
    A[Capability actuelle]
    A --> B[Change]
    B --> C[Delta Spec]
    C --> D[Implementation]
    D --> E[Archive]
    E --> F[Capability mise à jour]
```

## 3.13 OpenSpec Architecture and Software Architecture

It is also important to avoid confusing:

```text
Architecture OpenSpec
```

with:

```text
Architecture du logiciel
```

Consider an application following a layered architecture:

```text
src/
├── controllers/
├── services/
├── repositories/
└── models/
```

This structure primarily describes:

```text
comment le logiciel est construit
```

OpenSpec could be organized as:

```text
openspec/specs/
├── users/
├── authentication/
├── permissions/
└── payments/
```

This structure primarily describes:

```text
ce que le logiciel fait
```

We therefore have two perspectives on the same system.

```mermaid
graph TD
    SYSTEM[Système]

    SYSTEM --> F[Vue fonctionnelle]
    SYSTEM --> T[Vue technique]

    F --> OS[OpenSpec capabilities]

    T --> C[Controllers]
    T --> S[Services]
    T --> R[Repositories]
    T --> M[Models]
```

The two views can naturally be connected.

For example:

```text
Capability
authentication
        ↓
Implémentée par
        ↓
controllers/auth.py
services/auth.py
repositories/users.py
models/user.py
```

A capability does not necessarily correspond to a single module.

```mermaid
graph TD
    A[Capability: authentication]

    A --> B[Controller]
    A --> C[Service]
    A --> D[Repository]
    A --> E[Database]
    A --> F[Frontend]
```

This is precisely why it is interesting to maintain a functional organization independent of the technical organization.

## 3.14 Inspecting an OpenSpec Project with the CLI

The OpenSpec CLI also provides several commands for exploring and verifying the project's content.

The current documentation categorizes the following commands among the exploration and validation functions:

```text
list
view
show
validate
```

and also provides commands related to change status and workflow.

### Listing Elements

The command:

```bash
openspec list
```

allows exploring available changes and specifications according to the options used.

This conceptually answers:

```text
Quels changements existent actuellement ?
```

### Displaying an Element

The CLI also provides:

```bash
openspec show
```

to examine a change or specification.

This allows a developer to quickly review information without manually navigating the entire tree structure.

### Interactive Interface

The command:

```bash
openspec view
```

provides an interactive exploration interface. The documentation categorizes it among interactive commands intended for humans.

### Validation

The command:

```bash
openspec validate
```

allows verifying the structure of changes and specifications and detecting certain errors.

We can therefore represent the CLI as an interface for interacting with the OpenSpec model:

```mermaid
graph TD
    CLI[openspec]

    CLI --> INIT[init]
    CLI --> LIST[list]
    CLI --> SHOW[show]
    CLI --> VIEW[view]
    CLI --> VALIDATE[validate]
    CLI --> ARCHIVE[archive]
```

However, these terminal commands should not be confused with the commands provided to the agent.

For example:

```text
openspec validate
```

is a command executed in the terminal.

Whereas:

```text
/opsx:propose
```

is a command intended to trigger a workflow in agents that support it in this format. The exact syntax may vary depending on the AI tool.

We can distinguish:

```mermaid
graph LR
    H[Humain] --> CLI[OpenSpec CLI]
    A[Agent IA] --> OPSX[Workflow OPSX]

    CLI --> O[OpenSpec]
    OPSX --> O
```

This distinction will become important when we study the OpenSpec workflow.

## 3.15 Updating the OpenSpec Integration

OpenSpec also provides:

```bash
openspec update
```

This command is used to update in the project the elements managed by OpenSpec, particularly after certain configuration or workflow profile modifications. The CLI categorizes `init` and `update` among the project configuration commands.

We can simplify:

```text
openspec init
    ↓
Première installation/configuration

openspec update
    ↓
Régénération/mise à jour de l'intégration
```

For example, when modifying the available workflow profiles for agents, the documentation instructs to run:

```bash
openspec update
```

to apply this selection to the project.

It is important to understand that:

```text
openspec update
```

does not mean:

```text
mettre à jour le code de l'application
```

but rather:

```text
mettre à jour l'intégration et les éléments OpenSpec
du projet
```

## 3.16 Gradually Building Specs for an Existing Project

When adopting OpenSpec in an existing project, the directory:

```text
openspec/specs/
```

may initially be almost empty.

This does not mean OpenSpec cannot be used.

OpenSpec is specifically designed to allow progressive adoption on existing projects: it is not necessary to document the entire codebase before starting.

Consider an old software possessing:

```text
500 000 lignes de code
```

It would be extremely costly to begin with:

```text
Étape 1 :
spécifier les 500 000 lignes

Étape 2 :
commencer à utiliser OpenSpec
```

The proposed approach is rather:

```text
Prochaine fonctionnalité
        ↓
Identifier la capability concernée
        ↓
Écrire les specs nécessaires
        ↓
Créer le changement
        ↓
Implémenter
```

At the first change:

```text
specs/
└── authentication/
```

Then a few months later:

```text
specs/
├── authentication/
├── users/
└── payments/
```

Then:

```text
specs/
├── authentication/
├── users/
├── payments/
├── notifications/
├── permissions/
└── reporting/
```

Functional coverage increases gradually.

```mermaid
graph LR
    A[Projet sans specs] --> B[Premier change]
    B --> C[Quelques specs]
    C --> D[Nouveaux changes]
    D --> E[Davantage de specs]
    E --> F[Knowledge base croissante]
```

This principle is particularly important for Brownfield projects.

The specification gradually becomes a representation of the system at the pace of its actual evolution.

## 3.17 An architecture designed for humans and agents

The OpenSpec tree structure aims to be explicit enough for both humans and agents to quickly understand the context of a change.

Consider:

```text
openspec/changes/add-github-auth/
```

The name already indicates:

```text
objectif
=
ajouter l'authentification GitHub
```

Then:

```text
proposal.md
```

indicates:

```text
Pourquoi ?
```

```text
specs/
```

indicates:

```text
Quoi ?
```

```text
design.md
```

indicates:

```text
Comment ?
```

```text
tasks.md
```

indicates:

```text
Que reste-t-il à faire ?
```

Thus, a new agent can reconstruct a significant part of the context from the tree structure.

```mermaid
graph TD
    A[Nouvel agent]

    A --> B[proposal.md]
    A --> C[specs/]
    A --> D[design.md]
    A --> E[tasks.md]

    B --> B1[Comprendre l'intention]
    C --> C1[Comprendre le comportement attendu]
    D --> D1[Comprendre l'approche]
    E --> E1[Comprendre l'avancement]
```

This reduces dependency on:

```text
"Relis les 150 messages
de notre conversation précédente."
```

Operational knowledge is shifted toward the project.

## 3.18 Summary of the OpenSpec architecture

The general architecture can be represented as follows:

```mermaid
graph TD
    O[openspec/]

    O --> CFG[config.yaml]
    O --> SPECS[specs/]
    O --> CHANGES[changes/]

    CFG --> CFG1[Contexte]
    CFG --> CFG2[Règles]
    CFG --> CFG3[Configuration]

    SPECS --> CAP1[Capability A]
    SPECS --> CAP2[Capability B]
    SPECS --> CAP3[Capability C]

    CHANGES --> CHANGE1[Change A]
    CHANGES --> CHANGE2[Change B]
    CHANGES --> ARCH[archive/]

    CHANGE1 --> PROP[proposal.md]
    CHANGE1 --> DELTA[Delta specs]
    CHANGE1 --> DESIGN[design.md]
    CHANGE1 --> TASKS[tasks.md]
```

We can summarize each element as follows:

| Element | Role |
|---|---|
| `openspec/` | Root of the project's OpenSpec information |
| `config.yaml` | Project configuration and context |
| `specs/` | Current functional truth source |
| `<capability>/spec.md` | Specification of a system capability |
| `changes/` | Proposed or in-progress changes |
| `<change>/` | A work unit |
| `proposal.md` | Why and what at a high level |
| `<change>/specs/` | Change delta specs |
| `design.md` | Technical approach |
| `tasks.md` | List of implementation operations |
| `.openspec.yaml` | Optional change metadata |
| `changes/archive/` | History of completed changes |

The essential distinction remains:

```text
openspec/specs/
        ↓
CE QUI EST VRAI

openspec/changes/
        ↓
CE QUE NOUS VOULONS CHANGER
```

Then:

```text
Change terminé
      ↓
Archive
      ↓
Delta intégré
      ↓
Nouvelle source de vérité
```

```mermaid
graph LR
    A[Current Specs]
    A --> B[Change]
    B --> C[Delta Specs]
    C --> D[Implementation]
    D --> E[Validation]
    E --> F[Archive]
    F --> G[Updated Specs]
    G --> H[Next Change]
```

## Conclusion

The OpenSpec architecture is based on a relatively simple idea: **explicitly separate the currently accepted software behavior from the changes we are making to it**.

This separation yields two fundamental elements:

```text
specs/
```

and:

```text
changes/
```

Specifications are organized by capabilities to represent the system's major functional capabilities.

Changes are organized into self-contained folders that group:

```text
intention
+
évolution des exigences
+
conception
+
tâches
```

The file:

```text
openspec/config.yaml
```

allows providing OpenSpec and agents with general project information and work rules.

We can therefore summarize the entire model as follows:

```mermaid
graph TD
    H[Humain] --> O[OpenSpec]

    O --> CFG[Project Context]
    O --> CURRENT[Current Specs]
    O --> CHANGE[Proposed Change]

    CFG --> AGENT[Agent IA]
    CURRENT --> AGENT
    CHANGE --> AGENT

    CHANGE --> P[Proposal]
    CHANGE --> S[Delta Specs]
    CHANGE --> D[Design]
    CHANGE --> T[Tasks]

    AGENT --> CODE[Implementation]
    CODE --> V[Validation]

    V --> ARCHIVE[Archive]
    ARCHIVE --> CURRENT
```

The OpenSpec architecture can ultimately be summarized by this formula:

```text
Projet
  │
  ├── Ce qu'il fait
  │       ↓
  │     specs/
  │
  ├── Ce que nous voulons changer
  │       ↓
  │     changes/
  │
  └── Comment OpenSpec doit travailler
          ↓
       config.yaml
```

In the next chapter, we will examine in detail **the OpenSpec change artifacts**: `proposal.md`, delta specs, `design.md`, and `tasks.md`, as well as how these documents are built upon each other.

---

# 4. OpenSpec artifacts

In the previous chapter, we examined the general architecture of an OpenSpec project, particularly the distinction between:

```text
openspec/specs/
```

which represents the currently accepted system behavior, and:

```text
openspec/changes/
```

which contains proposed changes and work in progress.

Each change itself consists of several documents called **artifacts**.

In the standard OpenSpec workflow, the main artifacts are:

```text
proposal.md
specs/
design.md
tasks.md
```

They are organized within the change directory:

```text
openspec/
└── changes/
    └── add-github-auth/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── authentication/
                └── spec.md
```

The OpenSpec documentation defines artifacts as the documents of a change that guide the work. The standard workflow organizes them according to a logical dependency that progresses from the proposal to the implementation tasks.

```mermaid
graph LR
    A[proposal.md] --> B[Delta Specs]
    B --> C[design.md]
    C --> D[tasks.md]
    D --> E[Implementation]

    A -.-> A1[Pourquoi ?]
    B -.-> B1[Quoi ?]
    C -.-> C1[Comment ?]
    D -.-> D1[Quelles étapes ?]
```

We can summarize their role as follows:

| Artifact | Primary Question |
|---|---|
| `proposal.md` | Why are we making this change? |
| `specs/` | What behavior must change? |
| `design.md` | How will we implement this change? |
| `tasks.md` | What concrete operations must we perform? |

These artifacts do not constitute four independent documents.

They are built upon one another.

```text
Intention
   ↓
Proposal
   ↓
Requirements
   ↓
Specs
   ↓
Architecture
   ↓
Design
   ↓
Travail
   ↓
Tasks
   ↓
Code
```

OpenSpec explicitly describes this relationship as a flow:

```text
proposal → specs → design → tasks → implement
```

Each artifact provides context for the next.

The benefit of this separation is to avoid mixing in a single document:

```text
le problème
+
le comportement
+
la solution technique
+
les opérations d'implémentation
```

These pieces of information are related, but they do not answer the same questions.

## 4.1 The Artifact Flow

Consider a relatively simple request:

```text
Ajouter une authentification avec GitHub.
```

If this request is directly handed to an agent, that agent must simultaneously determine:

- why this feature is necessary;
    
- which users can use it;
    
- how the system should behave;
    
- how to integrate OAuth;
    
- which parts of the application to modify;
    
- what tests to write.
    

This results in:

```mermaid
graph TD
    A[Demande] --> B[Agent]

    B --> C[Comprendre le besoin]
    B --> D[Définir le comportement]
    B --> E[Choisir l'architecture]
    B --> F[Planifier]
    B --> G[Coder]
```

A large number of decisions are then made in a single step.

OpenSpec instead seeks to decompose the reasoning.

```mermaid
graph TD
    A[Ajouter GitHub OAuth]
    A --> B[Proposal]

    B --> C[Pourquoi ?]
    B --> D[Périmètre ?]

    B --> E[Specs]

    E --> F[Comportements ?]
    E --> G[Scénarios ?]

    E --> H[Design]

    H --> I[Architecture ?]
    H --> J[Choix techniques ?]

    H --> K[Tasks]

    K --> L[Étapes concrètes]

    L --> M[Implementation]
```

This decomposition allows problems to be detected earlier.

For example, while writing `proposal.md`, one might discover that the scope is unclear.

While writing the specs, one might discover that certain behaviors are undefined.

While writing the design, one might discover a technical constraint.

While creating tasks, one might discover that part of the work was overlooked.

```mermaid
graph LR
    A[Proposal] --> B[Specs]
    B --> C[Design]
    C --> D[Tasks]

    B -. problème de scope .-> A
    C -. exigence ambiguë .-> B
    D -. conception incomplète .-> C
```

The process is therefore not necessarily strictly linear.

OpenSpec allows artifacts to be modified at any time: they are Markdown files that form a **living plan**, not a locked design phase.

One can thus have:

```text
proposal
   ↓
specs
   ↓
design
   ↓
nouvelle découverte
   ↓
specs
   ↓
design
   ↓
tasks
```

This property is important.

The flow:

```text
proposal → specs → design → tasks
```

represents primarily a **logical dependency relationship**, not a prohibition against going back.

## 4.2 `proposal.md`: Define the Change's Intent

The first artifact is typically:

```text
proposal.md
```

The `proposal.md` describes the change at a high level.

OpenSpec's current documentation indicates that it primarily captures:

- the intent;
    
- the scope;
    
- the general approach.
    

It forms the first level of understanding for the change.

One can summarize its role as:

```text
proposal.md
     ↓
Pourquoi faisons-nous cela ?
     +
Que voulons-nous changer ?
```

Take our example:

```text
add-github-auth
```

The file might begin like this:

```markdown
# Proposal: Add GitHub Authentication

## Intent

Allow existing users to authenticate using
their GitHub account.

The goal is to simplify authentication for developers
while preserving the existing email/password mechanism.

## Scope

In scope:

- Add GitHub OAuth authentication.
- Allow an authenticated user to associate a GitHub account.
- Keep email/password authentication available.

Out of scope:

- Authentication with Google.
- Authentication with GitLab.
- Removal of password authentication.

## Approach

Use GitHub OAuth 2.0 and integrate it with
the existing authentication service.
```

This is not yet specifying all behaviors.

The document describes the change at a sufficiently high level for the developer to answer:

```text
Est-ce bien cette fonctionnalité
que nous voulons développer ?
```

### The Intent

The intent explains the problem or goal.

A poorly phrased example would be:

```markdown
## Intent

Implement OAuth.
```

This sentence already describes a technical solution but fails to explain why the change exists.

A more informative phrasing would be:

```markdown
## Intent

Allow users who already use GitHub to authenticate
without creating and maintaining another password.
```

We move from:

```text
Que voulons-nous coder ?
```

to:

```text
Quel problème voulons-nous résoudre ?
```

This distinction is important because multiple solutions can address the same need.

```mermaid
graph TD
    A[Réduire la friction d'authentification]

    A --> B[GitHub OAuth]
    A --> C[Passkeys]
    A --> D[Magic Link]
    A --> E[SSO]
```

If only the solution is recorded:

```text
Implement GitHub OAuth
```

part of the reasoning is lost.

If the intent is also recorded:

```text
Simplifier l'authentification
des utilisateurs développeurs
```

it becomes possible, later, to understand why the decision was made.

### The Scope

The `proposal.md` also allows defining the **scope**.

This helps distinguish:

```text
IN SCOPE
```

from:

```text
OUT OF SCOPE
```

For example:

```markdown
## Scope

In scope:

- GitHub authentication.
- Association of a GitHub account with an existing user.
- Preservation of password authentication.

Out of scope:

- GitLab authentication.
- Google authentication.
- Automatic migration of existing accounts.
```

The `Out of scope` section is particularly useful.

Without it, a request such as:

```text
Ajouter OAuth
```

can gradually become:

```text
GitHub OAuth
+
Google OAuth
+
GitLab OAuth
+
Microsoft OAuth
+
gestion complète des identités
+
fusion automatique des comptes
```

This is a classic case of scope creep:

```mermaid
graph LR
    A[Petite fonctionnalité]
    --> B[Quelques ajouts]
    --> C[Encore quelques ajouts]
    --> D[Projet beaucoup plus important]
```

Defining explicitly what will not be implemented helps to limit **scope creep**.

### The General Approach

The proposal may also include the general approach being considered.

For example:

```markdown
## Approach

Integrate GitHub OAuth into the existing authentication
service without replacing the current password-based flow.
```

This section remains intentionally high-level.

It may indicate:

```text
Nous allons étendre le système existant
```

but should not necessarily explain:

```text
quelle classe créer
quelle méthode modifier
quelle table SQL utiliser
quelle bibliothèque appeler
```

These details belong more in `design.md`.

### When to Update the Proposal?

The proposal is not fixed.

OpenSpec documentation specifically recommends updating it when:

- the scope evolves;
    
- the intention is better understood;
    
- the general approach changes significantly.
    

Suppose we discover during the project study that:

```text
les utilisateurs doivent également pouvoir
dissocier leur compte GitHub.
```

If this feature falls within the scope of the change, the proposal must be updated.

```text
Ancien scope
     ↓
Association GitHub

Nouveau scope
     ↓
Association GitHub
+
Dissociation GitHub
```

The artifact must reflect the actual intention of the change, not artificially preserve the state of the initial discussion.

## 4.3 Delta Specs: Defining What Changes in Behavior

After the proposal come the change specifications.

They are placed in:

```text
openspec/changes/<change>/specs/
```

For example:

```text
openspec/
└── changes/
    └── add-github-auth/
        └── specs/
            └── authentication/
                └── spec.md
```

These are **Delta Specs**.

Unlike the main specs of:

```text
openspec/specs/
```

they do not necessarily describe all future system behavior.

They describe **the difference introduced by the change**. OpenSpec uses sections such as `ADDED`, `MODIFIED`, and `REMOVED` for this purpose.

We can summarize:

```text
Proposal
    ↓
"Ajouter GitHub OAuth"

Delta Specs
    ↓
"Voici précisément quels comportements
doivent apparaître ou évoluer."
```

### Example

The current specification may contain:

```markdown
### Requirement: Password Authentication

The system SHALL allow registered users
to authenticate using an email address and password.
```

The change does not need to copy this requirement if it remains unchanged.

It can simply add:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow a registered user
to authenticate using an associated GitHub account.

#### Scenario: Successful GitHub authentication

- GIVEN a registered user with an associated GitHub account
- WHEN GitHub successfully authenticates the user
- THEN the system SHALL authenticate the user
```

The relationship becomes:

```mermaid
graph LR
    A[Current Spec]
    B[Delta Spec]

    A --> C[Future Spec]
    B --> C
```

This logic is comparable to a diff.

```text
Current Spec
    +
Delta
    =
Future Spec
```

We will examine the syntax and rules of Delta Specs in detail in the chapter dedicated to this topic.

### The Role of Specs in Separating "What / How"

Specs should primarily address:

```text
WHAT?
```

or:

```text
Quel comportement devons-nous obtenir ?
```

Consider:

```markdown
The system SHALL allow an authenticated user
to associate a GitHub account.
```

This requirement does not necessarily specify:

- which OAuth library to use;
    
- which SQL table to modify;
    
- which controller to create;
    
- which service to call.
    

And this is intentional.

```mermaid
graph TD
    A[Spec]

    A --> B[Comportement attendu]

    C[Design]
    C --> D[Solution technique]
```

OpenSpec documentation specifically emphasizes this separation: requirements and scenarios describe behavior, while implementation details should remain primarily in `design.md` and `tasks.md`.

### Multiple Capabilities May Be Affected

A single change may affect multiple capabilities.

Consider:

```text
add-github-auth
```

It may modify:

```text
authentication
```

as well as:

```text
users
```

if we add the association between a user and their GitHub account.

We could have:

```text
changes/
└── add-github-auth/
    └── specs/
        ├── authentication/
        │   └── spec.md
        └── users/
            └── spec.md
```

```mermaid
graph TD
    C[add-github-auth]

    C --> A[authentication]
    C --> U[users]

    A --> A1[GitHub login]
    U --> U1[GitHub account association]
```

The change remains singular but its functional consequences are distributed across multiple domains.

This allows preserving a sustainable organization of the main specs.

## 4.4 `design.md`: Defining the Technical Approach

Once we know:

```text
Pourquoi ?
```

and:

```text
Quoi ?
```

we can consider:

```text
Comment ?
```

This is primarily the role of:

```text
design.md
```

OpenSpec documentation describes design as the artifact containing the technical approach and architectural decisions. It also specifies that it may remain optional for sufficiently simple changes.

We can represent:

```text
proposal.md
    ↓
WHY

spec.md
    ↓
WHAT

design.md
    ↓
HOW
```

### Example

For our GitHub authentication:

```markdown
# Design: Add GitHub Authentication

## Technical Approach

GitHub authentication will be integrated into
the existing authentication service.

The backend will implement the OAuth authorization
code flow.

## Architecture Decisions

### Decision: Reuse the existing session mechanism

GitHub authentication will create the same internal
session as password authentication.

This avoids maintaining two independent session systems.

### Decision: Store the GitHub user identifier

The application will store the immutable GitHub user ID
rather than relying only on the GitHub username.

## Data Flow

1. User selects "Login with GitHub".
2. Application redirects the user to GitHub.
3. GitHub redirects to the OAuth callback.
4. Backend validates the OAuth response.
5. Backend resolves the local user.
6. Existing session service creates the application session.
```

Here we begin discussing:

- OAuth;
    
- architecture;
    
- data;
    
- flows;
    
- components;
    
- technical decisions.
    

These details would generally be too specific for `proposal.md`.

### The Concept of Technical Decision

The design should not simply be a list of files.

It can preserve important decisions.

For example:

```markdown
### Decision: Reuse existing sessions

The GitHub authentication flow SHALL use
the existing session service.

Rationale:

- avoids duplicate session management;
- preserves current security policies;
- keeps authentication mechanisms interchangeable.
```

A decision then becomes:

```text
Choix
+
Raison
+
Conséquences
```

Rather than simply:

```text
Utiliser SessionService.
```

It is particularly useful several months later.

A developer might wonder:

```text
Pourquoi les sessions OAuth utilisent-elles
le même service que les mots de passe ?
```

The design allows the reasoning to be recovered.

### Alternatives

For significant choices, it can also be interesting to keep the alternatives considered.

For example:

```markdown
## Alternatives

### Separate OAuth session mechanism

Rejected because it would duplicate:

- expiration logic;
- revocation logic;
- session storage;
- security controls.
```

This helps avoid the same discussion being restarted a few months later.

```mermaid
graph TD
    A[Problème]
    A --> B[Solution A]
    A --> C[Solution B]
    A --> D[Solution C]

    B --> E[Retenue]
    C --> F[Rejetée]
    D --> G[Rejetée]
```

The design can preserve not only:

```text
ce que nous avons choisi
```

but also:

```text
pourquoi nous l'avons choisi.
```

### Architecture and data flow

For certain features, a diagram can be particularly useful.

For example:

```mermaid
sequenceDiagram
    actor User
    participant App
    participant GitHub
    participant AuthService
    participant SessionService

    User->>App: Login with GitHub
    App->>GitHub: Authorization request
    GitHub-->>App: Authorization code
    App->>GitHub: Exchange code
    GitHub-->>App: User identity
    App->>AuthService: Resolve local user
    AuthService->>SessionService: Create session
    SessionService-->>User: Authenticated session
```

This diagram belongs more to the design than to the spec.

The spec could simply indicate:

```text
WHEN GitHub authentication succeeds
THEN the user SHALL be authenticated.
```

The design explains **how this property will be achieved**.

### When to update the design?

The design should evolve if the implementation reveals that the planned approach is not suitable.

The OpenSpec documentation notably cites:

- an approach that does not work;
    
- the discovery of a better solution;
    
- a change in dependency or constraint.
    

Suppose the design initially proposes:

```text
Stocker les tokens GitHub dans PostgreSQL.
```

Then suppose we discover:

```text
Le token n'est nécessaire
que pendant le callback OAuth.
```

The design can be corrected:

```text
Ne pas conserver le token GitHub.
```

Then the tasks can be adjusted.

```mermaid
graph LR
    A[Design initial]
    --> B[Implementation]
    --> C[Découverte]
    --> D[Design corrigé]
    --> E[Tasks corrigées]
```

The design is therefore not a sacred document.

It represents the current technical solution.

## 4.5 `tasks.md`: transforming the design into executable work

The last artifact preceding implementation is typically:

```text
tasks.md
```

It contains the list of operations required to make the change.

The OpenSpec documentation describes it as an **implementation checklist**, consisting of concrete tasks with checkboxes. During `/opsx:apply`, the agent works from this list and progressively marks completed tasks.

For example:

```markdown
# Tasks

## 1. GitHub OAuth Infrastructure

- [ ] 1.1 Add GitHub OAuth configuration
- [ ] 1.2 Implement authorization endpoint
- [ ] 1.3 Implement OAuth callback
- [ ] 1.4 Validate OAuth state parameter

## 2. User Association

- [ ] 2.1 Add GitHub user ID to the user model
- [ ] 2.2 Implement account association
- [ ] 2.3 Implement account dissociation

## 3. Authentication

- [ ] 3.1 Resolve local users from GitHub identity
- [ ] 3.2 Create session using existing SessionService
- [ ] 3.3 Handle unknown GitHub accounts

## 4. Tests

- [ ] 4.1 Test successful authentication
- [ ] 4.2 Test invalid OAuth state
- [ ] 4.3 Test unknown GitHub account
- [ ] 4.4 Test account association
```

We are now very close to implementation.

### From capability to task

Progression can be represented as:

```text
Besoin
    ↓
Ajouter GitHub OAuth

Proposal
    ↓
Ajouter GitHub OAuth sans supprimer les mots de passe

Spec
    ↓
Un utilisateur associé à GitHub peut s'authentifier

Design
    ↓
Utiliser OAuth Authorization Code
et le SessionService existant

Task
    ↓
Implémenter le callback OAuth
```

Each level adds precision.

```mermaid
graph TD
    A[Besoin]
    --> B[Proposal]
    --> C[Requirement]
    --> D[Design]
    --> E[Task]
    --> F[Code]
```

### A task should be small enough

The OpenSpec documentation recommends:

- grouping related tasks;
    
- using hierarchical numbering;
    
- keeping tasks small enough to be completed in a single session;
    
- checking off tasks when they are done.
    

A too general task would be:

```markdown
- [ ] Implement GitHub authentication
```

It does not allow easy tracking of:

- progress;
    
- missing steps;
    
- the point of resumption;
    
- remaining tests.
    

It is better to decompose:

```markdown
- [ ] Add OAuth configuration
- [ ] Add authorization endpoint
- [ ] Add callback endpoint
- [ ] Validate OAuth state
- [ ] Resolve local user
- [ ] Create session
- [ ] Add authentication tests
```

We move from:

```text
1 tâche opaque
```

to:

```text
plusieurs unités de travail observables.
```

### A task should not be too small either

The opposite extreme would be:

```markdown
- [ ] Open auth.py
- [ ] Add one import
- [ ] Add one blank line
- [ ] Create variable github_id
- [ ] Save file
```

This level of granularity produces a lot of noise without adding more understanding.

We aim for:

```text
Tâche
=
une unité cohérente d'implémentation
```

For example:

```markdown
- [ ] Implement account association with GitHub identity
```

### Tasks as progress state

Markdown checkboxes allow progress to be represented directly:

```markdown
- [x] Add GitHub OAuth configuration
- [x] Implement authorization endpoint
- [x] Implement OAuth callback
- [ ] Implement account association
- [ ] Add integration tests
```

It is immediately clear:

```text
Terminé
████████████░░░░░░░░
À faire
```

Another agent can then resume the change without having to reconstruct everything that has been done.

The OpenSpec documentation further specifies that `tasks.md` is a living list: tasks can be added, removed, or reordered during implementation, and `/opsx:apply` resumes from the unchecked tasks.

## 4.6 Artifacts form a dependency graph

The flow:

```text
proposal → specs → design → tasks
```

may appear to be a simple list.

In reality, it is more useful to consider it as a **dependency graph**.

The OpenSpec documentation explicitly states that artifacts are built upon each other and that an OpenSpec schema can define their dependencies.

In the standard workflow:

```mermaid
graph LR
    P[Proposal]
    S[Specs]
    D[Design]
    T[Tasks]

    P --> S
    S --> D
    D --> T
```

The design depends on specs because it is necessary to know:

```text
ce que le système doit faire
```

Before choosing:

```text
comment le système va le faire.
```

Tasks depend on the design because you need to know the approach before correctly breaking down the implementation.

### Example of Inconsistency

Suppose the spec says:

```markdown
The system SHALL NOT store the GitHub access token.
```

But the design says:

```markdown
The GitHub access token will be stored
in the users table.
```

We have a contradiction:

```mermaid
graph LR
    S[Spec]
    -->|ne pas stocker| X[GitHub token]

    D[Design]
    -->|stocker| X
```

The design no longer matches the spec.

It must be corrected:

```text
la spec
```

or:

```text
le design
```

depending on the actual intention.

### Inconsistency Between Design and Tasks

Consider:

```text
Design :
Ne jamais stocker le token.
```

but:

```markdown
- [ ] Add github_access_token column
```

The task contradicts the design.

```mermaid
graph LR
    A[Spec]
    --> B[Design]
    --> C[Tasks]

    C -. contradiction .-> B
```

The value of artifacts is therefore not just their existence.

It is necessary to maintain their **consistency**.

## 4.7 The Same Level of Detail Should Not Be Repeated Everywhere

A common mistake would be to copy the same information into all artifacts.

For example:

### Proposal

```text
Utiliser PostgreSQL pour stocker github_user_id.
```

### Spec

```text
Le système utilisera PostgreSQL
pour stocker github_user_id.
```

### Design

```text
Utiliser PostgreSQL pour stocker github_user_id.
```

### Tasks

```text
Utiliser PostgreSQL pour stocker github_user_id.
```

This creates duplication.

```mermaid
graph TD
    A[Même information]

    A --> P[Proposal]
    A --> S[Spec]
    A --> D[Design]
    A --> T[Tasks]
```

If the decision changes, four documents must be modified.

It is preferable to place the information at the appropriate level.

```text
Proposal
    ↓
Intention et périmètre

Spec
    ↓
Comportement observable

Design
    ↓
Choix technique

Tasks
    ↓
Travail à effectuer
```

For example:

### `proposal.md`

```text
Ajouter l'authentification GitHub
sans supprimer l'authentification existante.
```

### `spec.md`

```text
Un utilisateur associé à un compte GitHub
doit pouvoir s'authentifier avec GitHub.
```

### `design.md`

```text
Le GitHub user ID est conservé dans le modèle User.
Les sessions existantes sont réutilisées.
```

### `tasks.md`

```text
Ajouter github_user_id au modèle User.
Implémenter le callback OAuth.
Ajouter les tests.
```

The same functionality is described at multiple levels, but each document provides different information.

## 4.8 Artifacts Are Living Documents

OpenSpec does not consider artifacts as definitively approved documents before writing code.

The current documentation states that an artifact can be modified directly like any Markdown file, or requested for modification by the agent. There is no special reopening phase: the files simply represent the current state of the plan.

This means that:

```text
proposal.md
spec.md
design.md
tasks.md
```

can all evolve during the change.

### Example

We start with:

```text
GitHub OAuth
    ↓
Créer automatiquement un compte
si l'email GitHub correspond.
```

During analysis, we discover this poses a security issue.

We ultimately decide:

```text
Ne jamais associer automatiquement
un compte GitHub à partir de l'adresse email.
```

This decision may affect:

```mermaid
graph TD
    D[Décision]

    D --> S[Spec]
    D --> DE[Design]
    D --> T[Tasks]
```

Therefore, the relevant artifacts must be updated.

### Same Goal, Better Approach

Suppose the goal remains:

```text
Ajouter GitHub OAuth
```

but the approach changes from:

```text
Implémentation OAuth maison
```

to:

```text
Bibliothèque OAuth existante
```

The change remains the same.

It mainly requires adapting:

```text
design.md
tasks.md
```

OpenSpec documentation specifically recommends updating the existing change when the goal remains the same but the approach is refined.

### Change of Goal

Conversely, imagine:

```text
Ajouter GitHub OAuth
```

which becomes:

```text
Créer une plateforme complète
de fédération d'identité multi-provider.
```

The problem is no longer simply an evolution of the same change.

It may be preferable to create a new change.

We can summarize:

```text
Même objectif
+
meilleure compréhension
    ↓
Mettre à jour les artefacts

Objectif fondamentalement différent
    ↓
Créer un nouveau change
```

## 4.9 The AI Agent Uses Artifacts as Context

One of the main benefits of OpenSpec is that artifacts provide structured context to the agent.

At implementation time, the agent does not only have:

```text
"Ajoute GitHub OAuth."
```

It can also access:

```text
proposal.md
+
delta specs
+
design.md
+
tasks.md
+
code existant
```

```mermaid
graph TD
    A[Agent IA]

    P[proposal.md] --> A
    S[specs/] --> A
    D[design.md] --> A
    T[tasks.md] --> A
    C[Code existant] --> A

    A --> I[Implementation]
```

Each artifact provides a different type of context.

```text
proposal
    ↓
Pourquoi ce changement existe

spec
    ↓
Quel résultat est attendu

design
    ↓
Quelle approche suivre

tasks
    ↓
Quel travail effectuer maintenant
```

This separation can reduce the amount of decisions the agent must improvise during implementation.

### Handover to Another Agent

Imagine:

```text
Agent A
```

performs:

```text
tasks 1.1
tasks 1.2
tasks 1.3
```

Then the work is taken over by:

```text
Agent B
```

The second agent can read:

```markdown
- [x] 1.1 Add OAuth configuration
- [x] 1.2 Add authorization endpoint
- [x] 1.3 Add callback endpoint
- [ ] 2.1 Implement account association
- [ ] 2.2 Implement account dissociation
```

and consult:

```text
proposal
specs
design
```

to understand why and how to proceed.

```mermaid
graph LR
    A[Agent A]
    --> O[Artefacts OpenSpec]
    --> B[Agent B]
```

Artifacts thus serve as persistent memory between sessions and between agents.

## 4.10 The Level of Rigor Depends on the Change

Not all changes require the same level of documentation.

The OpenSpec documentation recommends a **progressive rigor** approach: use the least formal level that still allows correct verification of the change. Higher-risk modifications, API changes, migrations, or security issues warrant more detail.

Consider a simple change:

```text
Modifier le texte d'un bouton
```

A fifty-line design would likely be disproportionate.

```text
Complexité faible
    ↓
Artefacts légers
```

On the contrary:

```text
Changer le système d'authentification
```

can affect:

- security;
    
- the database;
    
- sessions;
    
- existing users;
    
- APIs;
    
- tests;
    
- migration.
    

```text
Complexité élevée
    ↓
Artefacts plus détaillés
```

We can represent this idea:

```mermaid
graph LR
    A[Faible risque]
    --> B[Documentation légère]
    --> C[Documentation détaillée]
    --> D[Risque élevé]
```

The goal is therefore not:

```text
Écrire le plus de documentation possible.
```

But:

```text
Écrire suffisamment pour réduire
les ambiguïtés importantes.
```

## 4.11 Complete Example of a Change

Now let's take our complete change:

```text
add-github-auth
```

The directory structure is:

```text
openspec/
└── changes/
    └── add-github-auth/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            ├── authentication/
            │   └── spec.md
            └── users/
                └── spec.md
```

### Step 1: The Proposal

```markdown
# Proposal: Add GitHub Authentication

## Intent

Allow existing users to authenticate using GitHub
while preserving the existing password authentication.

## Scope

In scope:

- GitHub OAuth authentication.
- Association of GitHub identities with existing users.
- Dissociation of a GitHub identity.

Out of scope:

- Google OAuth.
- GitLab OAuth.
- Removal of password authentication.

## Approach

Extend the existing authentication service with
a GitHub OAuth flow and reuse the current session system.
```

We now know:

```text
POURQUOI
+
PÉRIMÈTRE
```

### Step 2: Delta Specs

`authentication/spec.md`:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow a registered user
with an associated GitHub account
to authenticate using GitHub.

#### Scenario: Successful authentication

- GIVEN a registered user associated with GitHub
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated
```

`users/spec.md`:

```markdown
# Delta for Users

## ADDED Requirements

### Requirement: GitHub Account Association

The system SHALL allow an authenticated user
to associate a GitHub account.

#### Scenario: Associate GitHub account

- GIVEN an authenticated user
- WHEN the user successfully authorizes GitHub
- THEN the GitHub identity SHALL be associated
  with the user account
```

We now know:

```text
POURQUOI
+
QUOI
```

### Step 3: The Design

```markdown
# Design: Add GitHub Authentication

## Technical Approach

Use the GitHub OAuth authorization code flow.

GitHub authentication will reuse the existing
authentication and session services.

## Architecture Decisions

### Decision: Reuse existing sessions

OAuth authentication will create the same
application session as password authentication.

### Decision: Store GitHub user ID

The immutable GitHub user ID will be associated
with the local user.

GitHub usernames will not be used as identifiers.

### Decision: Do not persist access tokens

GitHub access tokens are only required during
authentication and will not be stored after the flow.
```

We now know:

```text
POURQUOI
+
QUOI
+
COMMENT
```

### Step 4: The Tasks

```markdown
# Tasks

## 1. OAuth Infrastructure

- [ ] 1.1 Add GitHub OAuth configuration
- [ ] 1.2 Implement authorization endpoint
- [ ] 1.3 Implement callback endpoint
- [ ] 1.4 Validate OAuth state

## 2. User Model

- [ ] 2.1 Add GitHub user ID field
- [ ] 2.2 Add migration
- [ ] 2.3 Implement account association
- [ ] 2.4 Implement account dissociation

## 3. Authentication

- [ ] 3.1 Resolve local user from GitHub identity
- [ ] 3.2 Create session with existing SessionService
- [ ] 3.3 Handle unknown GitHub identity

## 4. Tests

- [ ] 4.1 Test successful GitHub authentication
- [ ] 4.2 Test OAuth state validation
- [ ] 4.3 Test unknown GitHub user
- [ ] 4.4 Test account association
- [ ] 4.5 Test account dissociation
```

We now know:

```text
POURQUOI
+
QUOI
+
COMMENT
+
QUEL TRAVAIL
```

The agent can then begin implementation.

```mermaid
graph LR
    A[Intent]
    --> B[Proposal]
    --> C[Specs]
    --> D[Design]
    --> E[Tasks]
    --> F[Code]
```

## 4.12 Verify Artifacts Before Implementation

Before starting implementation, it's useful to verify several relationships.

### Proposal ↔ Specs

The specs must match the scope defined in the proposal.

If the proposal states:

```text
Google OAuth est hors périmètre
```

but the specs contain:

```text
Google Authentication
```

we have an inconsistency.

### Specs ↔ Design

The design must satisfy the requirements.

```text
Spec :
Ne pas conserver le token GitHub

Design :
Stocker le token GitHub
```

is inconsistent.

### Design ↔ Tasks

The tasks must enable the design to be implemented.

If the design specifies:

```text
migration SQL
```

but no task addresses migration:

```text
Design
    ≠
Tasks
```

### Specs ↔ Tasks

The tasks must also cover important behaviors defined in the specs.

For example:

```text
Spec :
L'utilisateur peut dissocier son compte GitHub.
```

but:

```text
tasks.md :
aucune tâche de dissociation
```

likely indicates an omission.

We can therefore perform a cross-check:

```mermaid
graph TD
    P[Proposal]
    S[Specs]
    D[Design]
    T[Tasks]

    P <--> S
    S <--> D
    D <--> T
    S <--> T
```

The quality of an OpenSpec change therefore does not depend solely on the individual quality of each file.

It also depends on their **collective consistency**.

## 4.13 Modify Artifacts During Implementation

Once `/opsx:apply` has started, the artifacts remain modifiable.

The OpenSpec documentation states that it's possible either to directly modify the Markdown files or to ask the agent to review them. The agent then re-reads their current state when continuing work.

For example:

```text
Implementation
     ↓
Découverte :
l'API GitHub ne fournit pas toujours
une adresse email exploitable.
```

We can then modify the specs:

```markdown
### Requirement: Unknown GitHub Identity

The system SHALL reject automatic account association
when no trusted local identity can be established.
```

Then modify:

```text
design.md
```

and:

```text
tasks.md
```

as needed.

The workflow becomes:

```mermaid
graph TD
    A[Artifacts]
    --> B[Implementation]
    --> C[Discovery]

    C --> D{Le plan reste correct ?}

    D -->|Oui| B
    D -->|Non| E[Update artifacts]
    E --> B
```

This loop is important because real implementation generates new knowledge.

The goal is not:

```text
Faire correspondre coûte que coûte
le code à une hypothèse devenue fausse.
```

It is:

```text
Maintenir cohérents :
besoin
spécification
design
tâches
code
```

## 4.14 When Code and Artifacts Diverge

Two main situations can arise.

### The Code Is Incorrect

```text
Spec correcte
    ↓
Code incorrect
```

In this case:

```text
corriger le code.
```

### The Code Reflects a Correct Decision Discovered During Implementation

```text
Spec ancienne
    ↓
Code correspondant à une nouvelle décision
```

In this case:

```text
mettre à jour les artefacts.
```

The OpenSpec documentation emphasizes that specs must match reality before archiving, as they are then integrated into the main source of truth.

We can represent:

```mermaid
graph TD
    A[Spec]
    B[Code]

    A --> C{Correspondance ?}
    B --> C

    C -->|Oui| D[Archive possible]

    C -->|Non| E{Quelle représentation est correcte ?}

    E -->|Spec| F[Corriger le code]
    E -->|Code| G[Corriger les artefacts]

    F --> C
    G --> C
```

This principle is fundamental.

Before archiving:

```text
SPEC
≈
CODE
```

must be sought.

## 4.15 Standard Artifacts and Custom Schemas

The four artifacts we've been studying:

```text
proposal
specs
design
tasks
```

form the standard OpenSpec model.

However, OpenSpec can also use **custom schemas** that define additional artifacts or dependencies.

The documentation, for example, allows creating a workflow where a research artifact precedes the proposal, or a workflow where certain standard steps are absent.

One could imagine:

```text
research.md
    ↓
proposal.md
    ↓
specs/
    ↓
design.md
    ↓
security-review.md
    ↓
tasks.md
```

For a regulated project:

```text
proposal
    ↓
spec
    ↓
risk-analysis
    ↓
design
    ↓
security-review
    ↓
tasks
```

Or for a very simple change:

```text
proposal
    ↓
tasks
```

The general idea remains the same:

```text
Artefact
    ↓
Information structurée
    ↓
Dépendance vers les artefacts suivants
```

In this course, we focus on the standard workflow because it helps understand the fundamental principles of OpenSpec.

## 4.16 Summary of Responsibilities

We can now establish a clear separation of responsibilities.

### `proposal.md`

Contains primarily:

```text
Intent
Scope
High-level approach
```

It addresses:

```text
Pourquoi faisons-nous ce changement ?
```

### Delta Specs

Contain primarily:

```text
Requirements
Scenarios
Added behavior
Modified behavior
Removed behavior
```

They address:

```text
Quel comportement doit changer ?
```

### `design.md`

Contains primarily:

```text
Technical approach
Architecture decisions
Data flows
Dependencies
Trade-offs
Expected code structure
```

It addresses:

```text
Comment allons-nous réaliser le changement ?
```

### `tasks.md`

Contains primarily:

```text
Implementation steps
Tests
Migrations
Concrete actions
Progress
```

It addresses:

```text
Que devons-nous faire maintenant ?
```

We can represent the whole:

```mermaid
graph TD
    C[Change]

    C --> P[proposal.md]
    C --> S[Delta Specs]
    C --> D[design.md]
    C --> T[tasks.md]

    P --> P1[Intent]
    P --> P2[Scope]

    S --> S1[Requirements]
    S --> S2[Scenarios]

    D --> D1[Architecture]
    D --> D2[Technical decisions]

    T --> T1[Implementation steps]
    T --> T2[Progress]
```

## Conclusion

Artifacts are at the heart of an OpenSpec change.

They allow gradually transforming a human intention into implementation work.

```text
Besoin
    ↓
proposal.md
    ↓
Pourquoi et périmètre
    ↓
Delta Specs
    ↓
Comportement attendu
    ↓
design.md
    ↓
Approche technique
    ↓
tasks.md
    ↓
Travail concret
    ↓
Implementation
```

This decomposition allows separating four fundamental questions:

```text
WHY?
    ↓
proposal.md

WHAT?
    ↓
specs/

HOW?
    ↓
design.md

WHAT TO DO?
    ↓
tasks.md
```

```mermaid
graph LR
    WHY[WHY?]
    --> P[Proposal]

    WHAT[WHAT?]
    --> S[Specs]

    HOW[HOW?]
    --> D[Design]

    WORK[WHAT TO DO?]
    --> T[Tasks]

    P --> S
    S --> D
    D --> T
    T --> I[Implementation]
```

This separation should not, however, be interpreted as a rigid process.

Artifacts are living documents.

```text
Spec incorrecte
    ↓
Modifier la spec

Design incorrect
    ↓
Modifier le design

Tâches incomplètes
    ↓
Modifier les tâches

Périmètre affiné
    ↓
Modifier le proposal
```

The ultimate goal is to maintain a coherent chain:

```text
INTENTION
    ↓
REQUIREMENTS
    ↓
DESIGN
    ↓
TASKS
    ↓
CODE
```

A good OpenSpec change is therefore not limited to having four Markdown files.

These files must represent different levels of the **same intention** and remain consistent throughout the change implementation.

In the next chapter, we will study more precisely **how to write a good OpenSpec specification**, with the concepts of `Requirement`, `Scenario`, the use of `SHALL`, `MUST`, `SHOULD`, and `MAY`, as well as writing testable scenarios in `GIVEN / WHEN / THEN`.

---
# 5. Writing an OpenSpec Specification

In previous chapters, we saw that OpenSpec organizes software evolution around multiple artifacts.

Among these artifacts, specifications hold a special place.

They describe the **expected behavior of the system**.

An OpenSpec specification does not primarily aim to describe:

```text
les classes
les fonctions
les bibliothèques
les tables SQL
les algorithmes internes
```

but rather:

```text
ce que le système doit faire
dans une situation donnée.
```

The current OpenSpec documentation emphasizes this separation: a spec should express a verifiable behavior contract and avoid as much as possible internal implementation details, which should rather appear in `design.md`, `tasks.md`, or directly in the code.

```mermaid
graph TD
    A[Spécification]

    A --> B[Comportement]
    A --> C[Contraintes]
    A --> D[Interfaces observables]
    A --> E[Erreurs]
    A --> F[Scénarios]

    G[Détails techniques]
    G --> H[design.md]
    G --> I[tasks.md]
    G --> J[Code]
```

An OpenSpec specification is primarily built from two elements:

```text
Requirement
+
Scenario
```

A **Requirement** defines a mandatory or expected behavior.

A **Scenario** provides a concrete case to verify this Requirement.

The official documentation defines a spec as a set of requirements and scenarios describing the system's behavior.

We can therefore represent:

```mermaid
graph TD
    S[Spec]

    S --> R1[Requirement A]
    S --> R2[Requirement B]

    R1 --> S1[Scenario A1]
    R1 --> S2[Scenario A2]

    R2 --> S3[Scenario B1]
```

This chapter is dedicated to writing these two elements.

## 5.1 General Structure of a Specification

OpenSpec uses a deliberately simple Markdown structure.

The current convention relies on:

```markdown
### Requirement: Nom du Requirement

The system SHALL ...

#### Scenario: Nom du scénario

- GIVEN ...
- WHEN ...
- THEN ...
```

The expected structured format uses a level 3 Markdown heading for the Requirement and a level 4 heading for each of its scenarios. The OpenSpec convention requires that a Requirement be followed by at least one Scenario.

We can therefore have:

```markdown
### Requirement: Session Timeout

The system SHALL expire an inactive session
after 30 minutes.

#### Scenario: Session expires after inactivity

- GIVEN an authenticated session
- WHEN no activity occurs for 30 minutes
- THEN the session SHALL be invalidated
```

The hierarchy is important:

```text
### Requirement
      ↓
#### Scenario
```

and not:

```text
## Requirement

### Scenario
```

OpenSpec uses this structure frequently enough for its tools to automatically identify Requirements and their scenarios.

```mermaid
graph TD
    A["### Requirement"]

    A --> B["Requirement statement"]

    A --> C["#### Scenario 1"]
    A --> D["#### Scenario 2"]

    C --> C1[GIVEN]
    C --> C2[WHEN]
    C --> C3[THEN]

    D --> D1[GIVEN]
    D --> D2[WHEN]
    D --> D3[THEN]
```

A capability can naturally have multiple Requirements.

For example:

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

...

#### Scenario: Successful authentication

...

#### Scenario: Invalid password

...

### Requirement: Session Expiration

...

#### Scenario: Session expires

...

### Requirement: Logout

...

#### Scenario: User logs out

...
```

We can then obtain:

```text
Authentication
│
├── Password Authentication
│   ├── Successful authentication
│   └── Invalid password
│
├── Session Expiration
│   └── Session expires
│
└── Logout
    └── User logs out
```

This organization allows for a gradual transition:

```text
Capability
    ↓
Requirement
    ↓
Scenario
```

that is:

```text
Grande capacité du système
    ↓
Comportement attendu
    ↓
Cas concret permettant de le vérifier
```

## 5.2 What is a Requirement?

A **Requirement**, or requirement, represents a behavior that the system must adhere to.

OpenSpec defines it as a unique system behavior, typically formulated using normative words such as `SHALL` or `MUST`.

For example:

```markdown
### Requirement: Password Authentication

The system SHALL allow a registered user
to authenticate using an email address and password.
```

The Requirement primarily answers the question:

```text
Que doit faire le système ?
```

and not:

```text
Comment le système doit-il le faire ?
```

We can represent this separation:

```mermaid
graph LR
    A[Requirement]
    --> B[WHAT]

    C[Design]
    --> D[HOW]
```

Consider:

```markdown
### Requirement: Password Reset

The system SHALL allow a registered user
to request a password reset.
```

This Requirement describes a behavior.

It does not necessarily specify:

```text
quel framework d'email utiliser ;
quelle table SQL stocke le token ;
quelle classe gère la réinitialisation ;
quelle bibliothèque génère le token ;
quelle fonction Python est appelée.
```

These details concern implementation.

A too-technical version would be, for example:

```markdown
### Requirement: Password Reset

The PasswordResetController SHALL call
PasswordResetService.generate_token()
and store the SHA-256 hash in PostgreSQL.
```

This formulation mixes:

```text
Requirement
+
Design
+
Implementation
```

It risks becoming incorrect as soon as the internal architecture evolves, even while the user behavior remains the same.

Therefore, OpenSpec recommends that Requirements focus on externally verifiable behaviors, and that library choices, class structures, or internal mechanisms be kept in the design or tasks.

A better separation would be:

### Spec

```markdown
### Requirement: Password Reset Token

The system SHALL issue a single-use password reset token
when a valid password reset request is accepted.
```

### Design

```text
Generate a cryptographically secure random token.

Store only its hash in PostgreSQL.
```

We obtain:

```mermaid
graph TD
    A[Requirement]

    A --> B[Single-use token]

    C[Design]

    C --> D[Random token generation]
    C --> E[SHA-256]
    C --> F[PostgreSQL]
```

The Requirement remains valid even if tomorrow:

```text
PostgreSQL
```

is replaced by:

```text
Redis
```

without any change to the visible behavior.

## 5.3 A Requirement Must Express a Single Behavior

An essential best practice is to avoid grouping multiple independent behaviors within a single Requirement.

The current OpenSpec documentation recommends aiming for **one behavior and one normative obligation per Requirement**. If a sentence contains multiple obligations linked by many "and"s, it should often be split.

Consider:

```markdown
### Requirement: User Authentication

The system SHALL authenticate users,
lock accounts after five failures,
expire sessions after 30 minutes,
and send an email after a suspicious login.
```

This Requirement actually contains at least four behaviors:

```text
Authentification
+
Verrouillage
+
Expiration de session
+
Notification
```

```mermaid
graph TD
    A[User Authentication]

    A --> B[Authenticate]
    A --> C[Lock account]
    A --> D[Expire session]
    A --> E[Send notification]
```

It is preferable to create multiple Requirements:

```markdown
### Requirement: User Authentication

The system SHALL authenticate a registered user
when valid credentials are provided.

### Requirement: Account Lockout

The system SHALL temporarily lock an account
after five consecutive failed authentication attempts.

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 30 minutes.

### Requirement: Suspicious Login Notification

The system SHALL notify the user
when a suspicious authentication event is detected.
```

We can then associate specific scenarios with each.

This granularity offers several advantages:

```text
Requirements plus lisibles
+
Scénarios plus précis
+
Tests plus faciles à associer
+
Delta Specs plus faciles à modifier
+
Revue plus simple
```

It is also important for Delta Specs.

If a single large requirement contains:

```text
A + B + C + D
```

and only part `C` changes, we must modify a large block.

With:

```text
Requirement A
Requirement B
Requirement C
Requirement D
```

only:

```text
Requirement C
```

needs to be placed in:

```text
## MODIFIED Requirements
```

## 5.4 Normative Words: SHALL, MUST, SHOULD, and MAY

OpenSpec uses normative keywords from the RFC 2119 terminology.

The main ones are:

```text
MUST
MUST NOT
SHALL
SHALL NOT
SHOULD
SHOULD NOT
MAY
```

OpenSpec states that `MUST` and `SHALL` represent absolute requirements, `SHOULD` a strong recommendation allowing for justified exceptions, and `MAY` an actually optional behavior.

This terminology comes from RFC 2119, supplemented by RFC 8174, which clarifies that the normative meaning applies specifically to words written in uppercase.

### MUST and SHALL

`MUST` and `SHALL` indicate an obligatory requirement.

```markdown
The system SHALL reject an invalid password.
```

means:

```text
Si le système ne rejette pas le mot de passe invalide,
la spécification n'est pas respectée.
```

Similarly:

```markdown
The system MUST invalidate a used password-reset token.
```

expresses an obligation.

In OpenSpec, Requirements commonly use `SHALL` or `MUST`, and the documentation generally recommends these terms when a true requirement is involved.

### MUST NOT and SHALL NOT

These formulations express prohibitions.

For example:

```markdown
The system SHALL NOT authenticate a user
with an expired password-reset token.
```

or:

```markdown
The system MUST NOT expose password hashes
through the public API.
```

We have:

```text
MUST / SHALL
    ↓
Obligation

MUST NOT / SHALL NOT
    ↓
Interdiction
```

### SHOULD

`SHOULD` indicates a strong recommendation for which specific situations may justify an exception. This is exactly the nuance retained by RFC 2119 and adopted in the OpenSpec documentation.

For example:

```markdown
The system SHOULD preserve the user's current page
after re-authentication.
```

This means that this behavior is expected, but an exception may occasionally be acceptable.

Therefore, `SHOULD` should be used with caution.

A bad habit is to write:

```markdown
The system SHOULD reject invalid authentication tokens.
```

If accepting an invalid token is truly prohibited, it should be written as:

```markdown
The system SHALL reject invalid authentication tokens.
```

The difference is important.

```text
SHOULD
    ↓
Exception possible

SHALL
    ↓
Pas d'exception admise par la spec
```

### MAY

`MAY` indicates an optional behavior.

For example:

```markdown
The system MAY display the user's GitHub avatar
after GitHub authentication.
```

This means that:

```text
Avatar affiché
```

and:

```text
Avatar non affiché
```

can both comply with the specification.

The RFC 2119 defines `MAY` as indicating a truly optional choice.

### Summary Table

|Word|Meaning|
|---|---|
|`MUST`|Absolute obligation|
|`SHALL`|Absolute obligation|
|`MUST NOT`|Absolute prohibition|
|`SHALL NOT`|Absolute prohibition|
|`SHOULD`|Strong recommendation, exceptions justified|
|`SHOULD NOT`|Behavior normally discouraged|
|`MAY`|Optional|

We can approximately represent the strength of these formulations:

```text
MAY
 │
 │  optionnel
 │
 ▼
SHOULD
 │
 │  fortement recommandé
 │
 ▼
MUST / SHALL
    obligatoire
```

However, `SHOULD` should not be considered as a less important `MUST`.

The term actually indicates that **exceptions are explicitly allowed**.

## 5.5 SHALL or MUST?

In the context of OpenSpec, `SHALL` and `MUST` both represent a strong requirement.

The RFC 2119 considers `MUST`, `REQUIRED`, and `SHALL` as equivalent formulations for an absolute obligation.

Therefore, we could write:

```markdown
The system SHALL reject an expired token.
```

or:

```markdown
The system MUST reject an expired token.
```

Both express an obligation.

However, within the same project, it is preferable to adopt a consistent convention.

For example:

```text
Toujours SHALL pour les comportements système.
```

This can be added in:

```yaml
rules:
  specs:
    - Use SHALL for mandatory system behavior
```

in:

```text
openspec/config.yaml
```

This results in a homogeneous specification:

```markdown
The system SHALL authenticate...
The system SHALL reject...
The system SHALL expire...
The system SHALL prevent...
```

rather than a random mix:

```text
SHALL
MUST
REQUIRED
needs to
has to
should always
```

Consistency facilitates human readability as well as interpretation by tools.

## 5.6 Avoid Vague Formulations

A Requirement must be sufficiently precise to determine whether it is satisfied.

The OpenSpec documentation proposes a simple test: a person unfamiliar with the implementation should be able to determine if the Requirement is met.

Consider:

```markdown
The system SHALL be fast.
```

This immediately raises several questions:

```text
Quelle opération ?
Quelle durée ?
Dans quelles conditions ?
Avec quelle charge ?
Comment mesurer ?
```

We therefore have:

```text
"fast"
    ↓
non mesurable
    ↓
non vérifiable
```

A more precise formulation would be:

```markdown
The system SHALL return the user profile
within 500 ms for 95% of requests
under the reference production workload.
```

We now have:

```text
Action
+
mesure
+
seuil
+
condition
```

Another example:

```markdown
The system SHALL handle errors gracefully.
```

What does:

```text
gracefully
```

mean?

A more precise formulation would be:

```markdown
The system SHALL return HTTP 400
when the submitted email address
does not use a valid syntax.
```

or:

```markdown
The system SHALL display an error message
without losing the values already entered by the user
when profile validation fails.
```

The behavior becomes observable.

### Some Dangerous Terms

Be cautious of formulations such as:

```text
rapidement
correctement
proprement
facilement
intuitivement
sécurisé
optimisé
robuste
approprié
raisonnable
si nécessaire
```

These terms are not necessarily prohibited, but they should generally be clarified.

For example:

```text
Le système doit être sécurisé.
```

can become:

```markdown
The system SHALL invalidate all active sessions
after a password change.
```

or:

```markdown
The system SHALL reject an OAuth callback
when its state parameter does not match
the value associated with the current authorization request.
```

We move from an abstract quality:

```text
sécurité
```

to a verifiable behavior.

## 5.7 A Requirement Must Be Observable

Observability is one of the main characteristics of a good OpenSpec Requirement. The documentation recommends describing a behavior that an external person can verify.

Consider:

```markdown
The system SHALL use an elegant algorithm
to resolve user permissions.
```

This behavior is not functionally observable.

We can instead write:

```markdown
The system SHALL deny access
when the authenticated user does not possess
the permission required by the requested operation.
```

The first describes:

```text
la qualité de l'implémentation
```

The second describes:

```text
son résultat observable.
```

```mermaid
graph LR
    A[Entrée]
    --> B[Système]
    --> C[Résultat observable]

    D[Spec]
    --> C
```

The spec is primarily concerned with:

```text
Entrée / événement
    ↓
Comportement
    ↓
Résultat
```

It does not need to describe the entire black box.

## 5.8 What Is a Scenario?

A Requirement expresses a general rule.

A **Scenario** describes a concrete situation in which this rule is applied.

OpenSpec defines a Scenario as a concrete and testable example of a Requirement, typically presented in `Given / When / Then` format.

Consider:

```markdown
### Requirement: Account Lockout

The system SHALL temporarily lock a user account
after five consecutive failed authentication attempts.
```

We can add:

```markdown
#### Scenario: Account locked after five failures

- GIVEN an active user account
- AND four consecutive failed authentication attempts
- WHEN a fifth authentication attempt fails
- THEN the account SHALL be temporarily locked
```

The Requirement expresses:

```text
règle générale
```

The Scenario expresses:

```text
cas concret
```

```mermaid
graph TD
    R[Requirement]

    R --> S1[Scenario: 5 failures]
    R --> S2[Scenario: successful login resets counter]
    R --> S3[Scenario: locked account attempts login]
```

The current OpenSpec documentation considers that a good scenario must be concrete enough to directly become the basis for an automated test.

## 5.9 Given / When / Then

OpenSpec scenarios typically follow the structure:

```text
GIVEN
WHEN
THEN
```

with optionally:

```text
AND
```

OpenSpec allows `GIVEN` as an optional initial context, then uses `WHEN` for the event or condition and `THEN` for the expected result. `AND` can supplement conditions or results.

### GIVEN

`GIVEN` describes the initial state.

For example:

```markdown
- GIVEN an authenticated user
```

or:

```markdown
- GIVEN an expired password reset token
```

or:

```markdown
- GIVEN a user with two-factor authentication enabled
```

`GIVEN` answers:

```text
Dans quelle situation sommes-nous ?
```

### WHEN

`WHEN` describes the triggering action or event.

For example:

```markdown
- WHEN the user submits the login form
```

or:

```markdown
- WHEN the reset token is used
```

or:

```markdown
- WHEN 30 minutes pass without activity
```

`WHEN` answers:

```text
Que se passe-t-il ?
```

### THEN

`THEN` describes the expected result.

For example:

```markdown
- THEN the user SHALL be authenticated
```

or:

```markdown
- THEN the reset request SHALL be rejected
```

or:

```markdown
- THEN the session SHALL be invalidated
```

`THEN` answers:

```text
Quel résultat devons-nous observer ?
```

We obtain:

```mermaid
graph LR
    A[GIVEN]
    --> B[État initial]

    B --> C[WHEN]
    C --> D[Événement]

    D --> E[THEN]
    E --> F[Résultat attendu]
```

## 5.10 Using AND

Some situations require multiple conditions or multiple results.

We can then use `AND`.

For example:

```markdown
#### Scenario: Successful password reset

- GIVEN a registered user
- AND a valid unused reset token
- WHEN the user submits a valid new password
- THEN the password SHALL be changed
- AND the reset token SHALL be invalidated
- AND existing sessions SHALL be terminated
```

We can visualize:

```text
GIVEN
  +
AND
    ↓
Contexte

WHEN
    ↓
Déclencheur

THEN
  +
AND
  +
AND
    ↓
Résultats
```

However, we should avoid turning a scenario into a giant list of unrelated consequences.

If a scenario becomes:

```text
THEN A
AND B
AND C
AND D
AND E
AND F
AND G
```

it may be necessary to ask:

```text
Sommes-nous toujours en train de tester
un seul comportement cohérent ?
```

## 5.11 A Scenario Should Not Simply Repeat the Requirement

A poor scenario might be:

```markdown
### Requirement: Logout

The system SHALL allow an authenticated user to log out.

#### Scenario: Logout

- WHEN the user logs out
- THEN the user SHALL be logged out
```

This scenario adds almost no additional information.

It does not specify:

```text
le contexte
le mécanisme observable
les conséquences
les cas importants
```

A more interesting version would be:

```markdown
#### Scenario: Logout invalidates the active session

- GIVEN an authenticated user with an active session
- WHEN the user requests logout
- THEN the current session SHALL be invalidated
- AND a subsequent request using that session SHALL be rejected
```

The scenario becomes almost a regression test written in natural language.

OpenSpec documentation specifically recommends that scenarios should actually exercise the Requirement rather than simply rephrase it.

## 5.12 The Happy Path Is Not Enough

When writing scenarios, it's natural to start with the nominal or **happy path** case.

For example:

```markdown
#### Scenario: Successful authentication

- GIVEN a registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated
```

This scenario is necessary but often insufficient.

Authentication should also consider:

```text
mot de passe invalide
utilisateur inconnu
compte verrouillé
compte désactivé
session expirée
entrée vide
```

OpenSpec documentation explicitly recommends covering significant cases beyond the happy path, especially errors and edge cases that are highly likely to reveal bugs.

We can therefore have:

```markdown
### Requirement: Password Authentication

The system SHALL authenticate a registered active user
when valid credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated

#### Scenario: Invalid password

- GIVEN an active registered user
- WHEN the user submits an invalid password
- THEN authentication SHALL be rejected

#### Scenario: Disabled account

- GIVEN a disabled user account
- WHEN valid credentials are submitted
- THEN authentication SHALL be rejected
```

Coverage becomes:

```mermaid
graph TD
    R[Authentication]

    R --> A[Success]
    R --> B[Invalid password]
    R --> C[Disabled account]
```

The goal is not necessarily to describe all possible permutations.

It's about identifying cases that actually determine the functional contract.

## 5.13 Nominal, Error, and Edge Cases

A simple method for building scenarios is to seek three categories:

```text
Happy Path
Error Path
Edge Case
```

### Happy Path

The normal behavior.

```markdown
#### Scenario: File uploaded successfully

- GIVEN an authenticated user
- AND a valid file smaller than 10 MB
- WHEN the user uploads the file
- THEN the file SHALL be accepted
```

### Error Path

An expected failure situation.

```markdown
#### Scenario: File exceeds size limit

- GIVEN an authenticated user
- AND a file larger than 10 MB
- WHEN the user uploads the file
- THEN the upload SHALL be rejected
```

### Edge Case

A situation at the boundary of a rule.

```markdown
#### Scenario: File exactly at size limit

- GIVEN an authenticated user
- AND a file whose size is exactly 10 MB
- WHEN the user uploads the file
- THEN the file SHALL be accepted
```

The third scenario particularly helps clarify:

```text
< 10 MB
```

or:

```text
<= 10 MB
```

Without an edge case scenario, the statement:

```text
maximum 10 MB
```

can sometimes leave room for different interpretations.

## 5.14 Scenarios Help Uncover Ambiguities

One major benefit of writing scenarios is that it forces clarification of rules.

Consider:

```markdown
### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 30 minutes.
```

This seems clear enough.

Now let's try writing the scenarios:

```markdown
#### Scenario: Inactive session expires

- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session SHALL be invalidated
```

A first question arises:

```text
Qu'est-ce qu'une activité ?
```

Is it:

```text
une requête HTTP ?
une action utilisateur ?
une consultation de page ?
un appel AJAX ?
un WebSocket ?
```

Then:

```text
Que se passe-t-il à exactement 30 minutes ?
```

Then:

```text
Une requête à 29 min 59 s
réinitialise-t-elle la durée ?
```

Then:

```text
Les sessions expirent-elles également
après une durée absolue maximale ?
```

Writing scenarios thus acts as an analysis tool.

```mermaid
graph LR
    A[Requirement]
    --> B[Écriture des scénarios]
    --> C[Questions]
    --> D[Ambiguïtés détectées]
    --> E[Requirement amélioré]
```

The spec doesn't just serve to record a decision.

It also helps **reveal missing decisions**.

## 5.15 Properly Naming Scenarios

Scenario titles should allow quick understanding of the case being tested.

OpenSpec documentation recommends names that describe the tested case rather than generic titles like `Test 1` or `Scenario 2`.

Poor:

```markdown
#### Scenario: Test 1
```

```markdown
#### Scenario: Authentication test
```

```markdown
#### Scenario: Error
```

Better:

```markdown
#### Scenario: Invalid password is rejected
```

```markdown
#### Scenario: Expired reset token is rejected
```

```markdown
#### Scenario: Disabled account cannot authenticate
```

The title itself becomes a summary of the behavior.

For example, a reviewer can simply browse:

```text
Successful authentication
Invalid password is rejected
Disabled account cannot authenticate
Locked account cannot authenticate
```

and already get an idea of the specification coverage.

## 5.16 Describe behavior, not the graphical interface

It is also important to distinguish between functional behavior and its visual implementation.

Consider:

```markdown
The system SHALL display a red button
at x=740 and y=120.
```

This requirement describes a very precise implementation.

If the actual need is:

```text
permettre à l'utilisateur de supprimer son compte
```

a better specification would be:

```markdown
### Requirement: Account Deletion

The system SHALL allow an authenticated user
to request deletion of their account.
```

Then, if the visible presence of this action itself is a requirement:

```markdown
#### Scenario: User accesses account deletion

- GIVEN an authenticated user viewing account settings
- WHEN the account actions are displayed
- THEN an account deletion action SHALL be available
```

The design can then decide:

```text
bouton rouge
menu
modal
page dédiée
```

However, if a specific visual aspect is truly part of the contract, it can naturally be specified.

For example, for an accessibility requirement:

```markdown
The interface SHALL expose an accessible name
for the account deletion control.
```

The general rule is therefore not:

```text
Jamais parler de l'interface.
```

but:

```text
Ne pas confondre
comportement requis
et décision d'implémentation.
```

## 5.17 Describe errors as behaviors

Errors are also behaviors of the system.

They must therefore be specified when they are part of the contract.

Consider an API:

```markdown
### Requirement: Unknown User

The API SHALL reject a request
for a user that does not exist.

#### Scenario: Unknown user identifier

- GIVEN no user exists with identifier 42
- WHEN a client requests `/users/42`
- THEN the API SHALL return HTTP 404
```

The error:

```text
404
```

is here an observable behavior of the public interface.

This differs from a detail like:

```text
lever UserNotFoundException
dans UserRepository
```

which relates to implementation.

```mermaid
graph TD
    A[Utilisateur inconnu]

    A --> B[Comportement externe]
    B --> C[HTTP 404]

    A --> D[Implémentation interne]
    D --> E[Exception]
    D --> F[Repository]
```

The spec primarily describes the external branch.

## 5.18 Describe constraints

Not all requirements directly correspond to a user action.

A spec can also express observable or verifiable constraints.

For example:

```markdown
### Requirement: Maximum Upload Size

The system SHALL reject uploaded files
larger than 10 MB.
```

or:

```markdown
### Requirement: Reset Token Lifetime

The system SHALL reject password-reset tokens
more than 15 minutes after issuance.
```

or:

```markdown
### Requirement: Unique Email Address

The system SHALL prevent two active user accounts
from using the same normalized email address.
```

These requirements always describe testable properties.

```text
Entrée
+
condition
+
résultat
```

## 5.19 Avoid unverifiable requirements

Consider:

```markdown
The system SHALL never fail.
```

This requirement is not reasonably verifiable.

Similarly:

```markdown
The application SHALL always be secure.
```

or:

```markdown
The user SHALL always understand the interface.
```

It is preferable to transform these general goals into more precise properties.

For example:

```text
"toujours disponible"
```

could become a measurable availability requirement.

```text
"sécurisé"
```

could be decomposed into requirements concerning:

```text
sessions
permissions
tokens
authentification
validation
journalisation
```

```mermaid
graph TD
    A[Objectif abstrait]

    A --> B[Propriétés vérifiables]

    B --> C[Requirement 1]
    B --> D[Requirement 2]
    B --> E[Requirement 3]
```

An objective may be useful in the proposal.

A Requirement must be more precise.

## 5.20 Avoid unnecessarily introducing design into scenarios

Consider:

```markdown
#### Scenario: Successful login

- GIVEN a user stored in PostgreSQL
- WHEN AuthController calls AuthService.login()
- AND AuthService queries UserRepository
- AND bcrypt verifies the password
- THEN SessionService writes a Redis key
```

We have essentially transformed an architecture diagram into a scenario.

A behavioral version would be:

```markdown
#### Scenario: Successful login

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated
- AND an authenticated session SHALL be established
```

The design can then contain:

```mermaid
sequenceDiagram
    participant API
    participant AuthService
    participant UserRepository
    participant Redis

    API->>AuthService: authenticate()
    AuthService->>UserRepository: find user
    AuthService->>AuthService: verify password
    AuthService->>Redis: create session
```

We obtain a much cleaner separation:

```text
spec.md
    ↓
comportement

design.md
    ↓
mécanisme
```

## 5.21 Requirements as testable contracts

A good specification allows establishing an almost direct relationship between:

```text
Requirement
Scenario
Test
```

Consider:

```markdown
### Requirement: Expired Reset Token

The system SHALL reject an expired password-reset token.

#### Scenario: Token used after expiration

- GIVEN a password-reset token issued more than 15 minutes ago
- WHEN the user submits the token
- THEN the reset request SHALL be rejected
```

We can imagine a corresponding test:

```python
def test_expired_reset_token_is_rejected():
    token = create_reset_token(age_minutes=16)

    response = reset_password(token)

    assert response.is_rejected()
```

It is not necessarily an automatic conversion.

But the conceptual correspondence is strong:

```mermaid
graph LR
    A[Requirement]
    --> B[Scenario]
    --> C[Test]
    --> D[Code]
```

The OpenSpec documentation precisely uses this idea: a good scenario must be concrete enough to directly imagine the corresponding automated test.

## 5.22 A Scenario is not necessarily a unit test

However, do not confuse:

```text
Scenario
```

and:

```text
test unitaire
```

A scenario describes a behavior.

It can be verified by:

```text
un test unitaire
un test d'intégration
un test API
un test end-to-end
une validation manuelle
une analyse statique
```

depending on the type of behavior.

For example:

```markdown
### Requirement: Login Rate Limiting

The system SHALL reject additional login attempts
after the configured rate limit has been exceeded.
```

This Requirement will likely be better verified by an integration test than by an isolated unit test.

The important thing is:

```text
Requirement
    ↓
vérifiable
```

and not:

```text
Requirement
    ↓
obligatoirement un test unitaire
```

## 5.23 Write a good functional specification

Consider a complete feature:

```text
Réinitialisation du mot de passe
```

We can start with a bad version:

```markdown
# Password Reset

Users should be able to reset their password.
The system should send an email and use a secure token.
```

This version leaves many questions open.

Let's build it step by step.

### Requirement 1: Request a reset

```markdown
### Requirement: Password Reset Request

The system SHALL allow a registered user
to request a password reset using their email address.
```

### Nominal Scenario

```markdown
#### Scenario: Existing user requests reset

- GIVEN a registered active user
- WHEN the user requests a password reset
  using their registered email address
- THEN a password-reset process SHALL be initiated
```

### Requirement 2: Expiration

```markdown
### Requirement: Reset Token Expiration

The system SHALL reject a password-reset token
15 minutes after its issuance.
```

### Scenarios

```markdown
#### Scenario: Token used before expiration

- GIVEN a valid reset token issued less than 15 minutes ago
- WHEN the user submits the token
- THEN the token SHALL be accepted

#### Scenario: Token used after expiration

- GIVEN a reset token issued at least 15 minutes ago
- WHEN the user submits the token
- THEN the token SHALL be rejected
```

### Requirement 3: Single use

```markdown
### Requirement: Single-Use Reset Token

The system SHALL invalidate a password-reset token
after the password has been successfully changed.
```

### Scenario

```markdown
#### Scenario: Token reused

- GIVEN a reset token that has already been used successfully
- WHEN the token is submitted again
- THEN the token SHALL be rejected
```

We now have several independent properties:

```mermaid
graph TD
    P[Password Reset]

    P --> A[Request]
    P --> B[Expiration]
    P --> C[Single Use]

    A --> A1[Existing user requests reset]

    B --> B1[Before expiration]
    B --> B2[After expiration]

    C --> C1[Reused token rejected]
```

This specification is much more useful to a developer or an AI agent than:

```text
"Fais-moi un système de reset password sécurisé."
```

## 5.24 Write a good bug specification

OpenSpec can also be used to specify a bug fix.

In this case, the scenario can be particularly useful as a **natural language regression test**. OpenSpec documentation specifically recommends describing for a bug the situation that reproduces the defect as well as the expected correct behavior.

Consider the bug:

```text
Après connexion,
l'utilisateur est redirigé vers /login
au lieu de /dashboard.
```

A Delta Spec could contain:

```markdown
## MODIFIED Requirements

### Requirement: Successful Authentication

The system SHALL redirect a successfully authenticated user
to the application dashboard.

#### Scenario: Successful login redirects once

- GIVEN a logged-out registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated
- AND the user SHALL be redirected to the dashboard
- AND the user SHALL NOT be redirected back to the login page
```

This scenario precisely captures the bug.

We can represent:

```text
Bug observé
    ↓
Scenario de régression
    ↓
Correction
    ↓
Test
```

The archive will thus maintain a functional trace of what correct behavior means.

## 5.25 Identify implicit preconditions

Another common difficulty lies in unwritten preconditions.

Consider:

```markdown
The system SHALL allow a user
to delete an uploaded document.
```

Question:

```text
Quel utilisateur ?
```

Is it:

```text
n'importe quel utilisateur ?
le propriétaire ?
un administrateur ?
un utilisateur authentifié ?
```

The precondition may need to be included in the requirement.

```markdown
The system SHALL allow an authenticated user
to delete a document they own.
```

Then:

```markdown
#### Scenario: Owner deletes document

- GIVEN an authenticated user
- AND a document owned by that user
- WHEN the user requests deletion of the document
- THEN the document SHALL be deleted
```

And possibly:

```markdown
#### Scenario: User attempts to delete another user's document

- GIVEN an authenticated user
- AND a document owned by another user
- WHEN the user requests deletion of the document
- THEN the deletion SHALL be rejected
```

Scenarios here reveal:

```text
ownership
authorization
```

which were implicit in the initial formulation.

## 5.26 Identify system states

Scenarios become particularly important when behavior depends on state.

Consider a payment.

States could be:

```text
pending
authorized
captured
cancelled
refunded
```

A requirement like:

```markdown
The system SHALL allow a payment to be refunded.
```

is insufficient.

Can all payments be refunded?

We can specify:

```markdown
### Requirement: Payment Refund

The system SHALL allow a captured payment
to be refunded.

#### Scenario: Captured payment is refunded

- GIVEN a captured payment
- WHEN an authorized operator requests a refund
- THEN the payment SHALL transition to refunded

#### Scenario: Pending payment cannot be refunded

- GIVEN a pending payment
- WHEN an authorized operator requests a refund
- THEN the refund request SHALL be rejected
```

Behavior therefore depends on:

```text
Current State
+
Action
=
Next State
```

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Captured
    Captured --> Refunded

    Pending --> Cancelled
```

In this type of system, writing scenarios around state transitions helps avoid many ambiguities.

## 5.27 Explicitly Write Boundary Conditions

Boundary values often merit their own scenarios.

Consider:

```markdown
The system SHALL allow usernames
between 3 and 30 characters.
```

It may be useful to define:

```markdown
#### Scenario: Minimum username length

- GIVEN a username containing exactly 3 characters
- WHEN the username is submitted
- THEN the username SHALL be accepted

#### Scenario: Username below minimum length

- GIVEN a username containing 2 characters
- WHEN the username is submitted
- THEN the username SHALL be rejected

#### Scenario: Maximum username length

- GIVEN a username containing exactly 30 characters
- WHEN the username is submitted
- THEN the username SHALL be accepted

#### Scenario: Username above maximum length

- GIVEN a username containing 31 characters
- WHEN the username is submitted
- THEN the username SHALL be rejected
```

We cover:

```text
min - 1
min
max
max + 1
```

This is a classic boundary testing technique, but it's equally useful when writing specifications.

## 5.28 Specify Negative Behaviors

A spec doesn't only describe what the system should do.

It can also define what it **should not do**.

For example:

```markdown
### Requirement: Password Confidentiality

The system SHALL NOT expose a user's password
through any application API.
```

Or:

```markdown
### Requirement: Deleted Session

The system SHALL NOT accept a request
authenticated with an invalidated session.
```

Or:

```markdown
### Requirement: Duplicate Account Prevention

The system SHALL NOT create a second active account
using an email address already assigned
to another active account.
```

Prohibitions can be as important as positive behaviors.

```mermaid
graph TD
    S[Contract]

    S --> A[Must happen]
    S --> B[Must not happen]
```

## 5.29 Beware of Unintentional Absolutes

Normative terms also make certain formulations much stronger than they appear.

Consider:

```markdown
The system SHALL ALWAYS return a response
in less than 100 ms.
```

This requirement implies:

```text
100 % des requêtes
dans toutes les situations
```

which is probably impossible to guarantee.

A more realistic formulation might be:

```markdown
The system SHALL return responses
within 100 ms for at least 95% of requests
under the reference workload.
```

Therefore, be careful with words:

```text
always
never
all
every
immediately
```

as they can transform a reasonable intention into an impossible contract.

## 5.30 Non-Functional Requirements

A spec can also contain non-functional requirements when they describe a verifiable property.

For example:

### Performance

```markdown
### Requirement: Search Response Time

The search API SHALL return a response
within 500 ms for 95% of requests
under the reference workload.
```

### Security

```markdown
### Requirement: Session Revocation

The system SHALL invalidate all active sessions
after a user changes their password.
```

### Availability

```markdown
### Requirement: Service Availability

The public API SHALL maintain the availability target
defined by the production service-level objective.
```

In the last example, the SLO would naturally need to be precisely defined elsewhere.

### Compatibility

```markdown
### Requirement: API Backward Compatibility

The API SHALL preserve existing documented response fields
for clients using version 1.
```

The key point remains:

```text
propriété mesurable
ou
comportement vérifiable
```

## 5.31 Requirements and Business Rules

Specs are particularly well-suited for business rules.

Consider:

```text
Une commande supérieure à 100 €
bénéficie de la livraison gratuite.
```

We can write:

```markdown
### Requirement: Free Shipping Threshold

The system SHALL apply free standard shipping
when the eligible order amount is at least €100.

#### Scenario: Order above threshold

- GIVEN an eligible order amount of €120
- WHEN shipping costs are calculated
- THEN standard shipping SHALL be free

#### Scenario: Order exactly at threshold

- GIVEN an eligible order amount of €100
- WHEN shipping costs are calculated
- THEN standard shipping SHALL be free

#### Scenario: Order below threshold

- GIVEN an eligible order amount of €99.99
- WHEN shipping costs are calculated
- THEN the normal standard shipping price SHALL apply
```

Scenarios immediately clarify:

```text
>= 100 €
```

rather than:

```text
> 100 €
```

## 5.32 Requirements and API Interfaces

For an API, observable behaviors are often:

```text
requête
réponse
status code
données
erreur
```

For example:

```markdown
### Requirement: Create User

The API SHALL create a user
when a valid unique email address is submitted.

#### Scenario: Valid user creation

- GIVEN no user exists with email `alice@example.org`
- WHEN a valid user creation request is submitted
- THEN the API SHALL create the user
- AND return HTTP 201

#### Scenario: Duplicate email

- GIVEN an active user exists with email `alice@example.org`
- WHEN another user creation request uses the same email
- THEN the API SHALL reject the request
- AND return HTTP 409
```

The HTTP interface is sufficiently public and observable to be part of the contract.

On the other hand:

```text
UserRepository.save()
```

remains an internal decision.

## 5.33 Requirements and Distributed Systems

In distributed systems, it's also necessary to specify what is actually guaranteed.

For example:

```markdown
The system SHALL send a confirmation email immediately.
```

What does:

```text
immediately
```

mean?

And what does:

```text
send
```

mean?

Is it:

```text
mettre dans une file ?
transmettre au serveur SMTP ?
obtenir un 250 SMTP ?
garantir la réception dans la boîte utilisateur ?
```

A more rigorous formulation could be:

```markdown
### Requirement: Registration Email Queueing

The system SHALL enqueue a registration confirmation email
after a user account is successfully created.
```

Then:

```markdown
#### Scenario: Account creation queues email

- GIVEN a valid registration request
- WHEN the user account is created successfully
- THEN a confirmation email SHALL be queued
```

If a stronger guarantee is truly necessary, it must be explicitly specified.

Distributed systems make the choice of observability level described in the spec particularly important.

## 5.34 Requirement titles as identifiers

In OpenSpec, the title of a Requirement is not merely decorative.

Current conventions use the header:

```text
### Requirement: [Name]
```

as an identifier that allows matching the Requirements from Delta Specs with those from standard specs. Names must therefore be stable and unique within a single spec.

Let's take:

```markdown
### Requirement: Session Timeout
```

If a Delta Spec uses:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout
```

OpenSpec can identify which existing Requirement needs to be replaced when applying the delta.

We can represent:

```text
Current Spec
### Requirement: Session Timeout
              ▲
              │ matching
              │
Delta Spec
### Requirement: Session Timeout
```

It is therefore preferable to use descriptive and relatively stable names.

For example:

```text
Session Timeout
Password Authentication
Account Lockout
Password Reset
GitHub Authentication
```

Rather than:

```text
Requirement 1
Requirement 2
Requirement 3
```

## 5.35 Renaming a Requirement

Since the name of a Requirement contributes to its identification, a rename must be handled explicitly.

Current OpenSpec conventions provide for a section:

```markdown
## RENAMED Requirements
```

with a reference to the previous name and the new name.

For example:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

If the content also changes, the new Requirement may then appear in:

```text
## MODIFIED Requirements
```

This distinction allows OpenSpec to understand:

```text
Requirement supprimé + nouveau Requirement
```

and:

```text
même Requirement renommé
```

as two different situations.

We will delve deeper into this mechanism in the chapter dedicated to Delta Specs.

## 5.36 Writing a Spec That Survives the Current Implementation

A good spec should ideally remain correct even if the internal architecture changes.

Consider:

```markdown
The system SHALL store sessions in Redis.
```

If Redis is replaced by a SQL database, the Requirement becomes false.

But if the actual contract is:

```markdown
The system SHALL invalidate a session
after 30 minutes of inactivity.
```

The spec can remain identical despite a complete overhaul of the infrastructure.

We are looking for:

```text
Spec stable
    ↓
Implémentations successives
```

```mermaid
graph TD
    S[Requirement]

    S --> A[Implementation v1: Redis]
    S --> B[Implementation v2: PostgreSQL]
    S --> C[Implementation v3: Distributed cache]
```

This does not mean that all technology must be absent from the Requirements.

If the use of a technology is truly a system constraint, it may be part of the contract.

But one must ask:

```text
Est-ce un comportement ou une contrainte requise ?

ou

Est-ce simplement la solution choisie aujourd'hui ?
```

## 5.37 Avoid Over-Specification

The opposite problem of a vague spec is an overly detailed one.

Consider a simple user profile function.

One might write:

```text
Requirement pour chaque champ
Requirement pour chaque bouton
Requirement pour chaque couleur
Requirement pour chaque pixel
Requirement pour chaque appel interne
Requirement pour chaque fonction
```

Such a specification would become extremely costly to maintain.

OpenSpec applies a principle of **progressive rigor**: stay lightweight for simple changes and increase precision when risk, security, migrations, or coordination justify it.

```mermaid
graph LR
    A[Petit changement local]
    --> B[Spec légère]
    --> C[Spec détaillée]
    --> D[Changement critique]
```

A text correction:

```text
"Sing in"
→
"Sign in"
```

does not probably deserve ten Requirements.

On the contrary:

```text
migration du système d'authentification
```

detailed scenarios may be required for:

```text
compatibilité
migration
sécurité
rollback
sessions existantes
erreurs
permissions
```

The level of detail should be proportional to the risk.

## 5.38 Avoid the Encyclopedic Requirement

A spec is not general documentation.

For example:

```markdown
### Requirement: OAuth

OAuth 2.0 is an authorization framework originally...
```

Following several pages explaining OAuth does not necessarily provide information specific to the project's behavior.

This documentation may be useful elsewhere, but the spec should remain focused on the contract.

For example:

```markdown
### Requirement: GitHub Authentication

The system SHALL allow a registered user
with an associated GitHub identity
to authenticate through GitHub.
```

The general documentation for OAuth belongs more to:

```text
à une documentation technique
à une référence externe
au design si nécessaire
```

## 5.39 Specs should not tell the story of change

A main spec describes the current state of the system.

It should therefore not accumulate historical formulations such as:

```text
Le système utilise maintenant...
```

```text
Contrairement à l'ancienne version...
```

```text
Le nouvel écran remplace...
```

```text
Après la migration précédente...
```

This information belongs elsewhere, for example in the following places.

```text
au proposal
au changelog
aux archives OpenSpec
à Git
```

A main specification should ideally be readable as a description of the system **as it is**.

```text
Historique
    ↓
Archive / Git

État courant
    ↓
specs/
```

This distinction is consistent with the role of `openspec/specs/` as the source of truth for the currently accepted behavior.

## 5.40 Building a spec from a natural language requirement

Consider the following request:

```text
Je voudrais que les utilisateurs puissent
se connecter avec GitHub,
mais seulement s'ils ont déjà associé leur compte.
```

### Step 1: Identify the main behavior

```text
Authentification GitHub
```

### Step 2: Identify the condition

```text
Compte GitHub déjà associé
```

### Step 3: Write the Requirement

```markdown
### Requirement: GitHub Authentication

The system SHALL allow a registered user
to authenticate through GitHub
when the GitHub identity is already associated
with the user's account.
```

### Step 4: Write the happy path

```markdown
#### Scenario: Associated GitHub user authenticates

- GIVEN a registered user
- AND a GitHub identity associated with that user
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated
```

### Step 5: Find the negative case

```text
GitHub valide
mais aucune association locale.
```

```markdown
#### Scenario: Unknown GitHub identity

- GIVEN a valid GitHub identity
- AND no local account associated with that identity
- WHEN GitHub authentication succeeds
- THEN local authentication SHALL be rejected
```

### Step 6: Find the security case

```text
Callback OAuth invalide.
```

```markdown
#### Scenario: Invalid OAuth state

- GIVEN an OAuth authentication flow
- WHEN the callback contains an invalid state value
- THEN authentication SHALL be rejected
```

We have moved from:

```text
une phrase
```

to:

```text
un contrat fonctionnel testable.
```

## 5.41 Mental checklist for writing a Requirement

For each Requirement, we can ask the following questions:

```text
1. Décrit-il un seul comportement ?

2. Ce comportement est-il observable ?

3. Utilise-t-il un niveau normatif approprié ?

4. Peut-on déterminer objectivement
   s'il est respecté ?

5. Contient-il des détails techniques
   qui devraient être dans design.md ?

6. Le titre décrit-il clairement le comportement ?

7. Existe-t-il au moins un Scenario ?

8. Les cas d'erreur importants sont-ils couverts ?

9. Les valeurs limites sont-elles explicites ?

10. Un développeur différent pourrait-il
    comprendre le même comportement ?
```

We can represent:

```mermaid
flowchart TD
    A[Requirement]
    --> B{Un comportement ?}

    B -->|Non| C[Découper]
    B -->|Oui| D{Observable ?}

    D -->|Non| E[Préciser]
    D -->|Oui| F{Testable ?}

    F -->|Non| E
    F -->|Oui| G{Détails d'implémentation ?}

    G -->|Oui| H[Déplacer vers design]
    G -->|Non| I[Ajouter scénarios]

    I --> J[Requirement prêt]
```

## 5.42 Mental checklist for writing a Scenario

For each Scenario:

```text
1. Quel est l'état initial ?

2. Quel événement déclenche le comportement ?

3. Quel résultat doit être observé ?

4. Le scénario vérifie-t-il réellement
   le Requirement ?

5. Le titre indique-t-il clairement le cas ?

6. Pourrait-on écrire un test à partir
   de ce scénario ?

7. Manque-t-il un cas d'erreur ?

8. Existe-t-il une valeur limite importante ?

9. Le Scenario contient-il des détails internes
   qui devraient être dans le design ?

10. Le résultat attendu est-il non ambigu ?
```

The central question remains:

```text
Si ce scénario échoue,
pouvons-nous clairement dire
que le Requirement n'est pas respecté ?
```

## 5.43 Example of a bad and a good spec

Take a first version:

```markdown
# Authentication

### Requirement: Login

The system should provide a secure and easy login
using email and password.

#### Scenario: Login

- WHEN the user logs in
- THEN everything should work correctly
```

This spec has several issues:

```text
"should"
    ↓
niveau d'obligation flou

"secure"
    ↓
non défini

"easy"
    ↓
non mesurable

"everything"
    ↓
non défini

"correctly"
    ↓
non vérifiable
```

Let's rewrite it.

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

The system SHALL authenticate an active registered user
when the submitted email address and password are valid.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN the user submits the registered email address
  and the correct password
- THEN the user SHALL be authenticated
- AND an authenticated session SHALL be created

#### Scenario: Invalid password

- GIVEN an active registered user
- WHEN the user submits the registered email address
  and an incorrect password
- THEN authentication SHALL be rejected

#### Scenario: Disabled account

- GIVEN a disabled registered user
- WHEN the user submits valid credentials
- THEN authentication SHALL be rejected
```

We obtain:

```text
comportement précis
+
conditions
+
résultats
+
cas d'erreur
```

The second version can actually be useful:

```text
au développeur
à l'agent IA
au reviewer
au testeur
```

## 5.44 Human validation of a specification

An AI agent can quickly generate:

```text
Requirements
Scenarios
Edge cases
```

but this does not necessarily mean these elements correspond to the actual need.

Take:

```text
Demande :
Ajouter une connexion GitHub.
```

The agent might decide:

```text
Créer automatiquement un utilisateur
à la première connexion.
```

Technically, this decision could be consistent.

But it could be functionally incorrect.

The essential step remains:

```mermaid
graph TD
    A[Besoin]
    --> B[Spec générée]
    --> C{Revue humaine}

    C -->|Incorrecte| D[Correction]
    D --> C

    C -->|Validée| E[Design]
```

The developer must especially verify:

```text
les hypothèses
les comportements implicites
les cas d'erreur
les règles métier
les limites
les implications de sécurité
```

The quality of the subsequent code produced depends heavily on this step.

## 5.45 Generate then improve rather than accept directly

The OpenSpec documentation presents `/opsx:propose` as a way to produce an initial version of requirements and scenarios, but emphasizes that this initial version must then be reviewed and improved. Since the files remain ordinary Markdown, they can be edited directly or refined with the agent.

The process can therefore be:

```text
Besoin
    ↓
Agent
    ↓
Draft Spec
    ↓
Revue
    ↓
Questions
    ↓
Spec améliorée
```

```mermaid
graph LR
    A[Prompt]
    --> B[Draft]
    --> C[Review]
    --> D[Refinement]
    --> E[Approved Spec]
```

The LLM then becomes:

```text
assistant de rédaction
```

rather than:

```text
source d'autorité fonctionnelle.
```

## 5.46 Use the spec to ask the right questions

A good practice is to examine each Requirement and ask:

```text
Que se passe-t-il si... ?
```

For example:

```text
Requirement :
L'utilisateur peut associer GitHub.
```

Questions:

```text
Que se passe-t-il si GitHub est déjà associé ?

Que se passe-t-il si GitHub appartient
à un autre utilisateur ?

Que se passe-t-il si GitHub ne fournit pas d'email ?

Que se passe-t-il si OAuth échoue ?

Que se passe-t-il si l'utilisateur annule ?

Que se passe-t-il si le compte local est désactivé ?
```

Each question can lead to:

```text
à un nouveau Scenario
```

or:

```text
à une décision explicitement hors périmètre.
```

The spec thus becomes a discovery tool.

## 5.47 The size of a spec

A spec must be detailed enough to define the contract, but concise enough to remain readable and maintainable.

OpenSpec recommends keeping changes focused around a single intention and avoiding turning a change into a grouping of multiple independent features.

A sign of poor granularity can be:

```text
spec.md de 2 000 lignes
pour une seule modification
```

containing:

```text
authentification
paiement
notifications
reporting
administration
```

It would probably be better to create multiple changes.

```mermaid
graph TD
    A[Giant Change]

    A --> B[Authentication]
    A --> C[Payments]
    A --> D[Notifications]

    B --> E[Change A]
    C --> F[Change B]
    D --> G[Change C]
```

The same logic applies to Requirements.

```text
Un Requirement
    ↓
une responsabilité comportementale cohérente
```

## 5.48 Complete example: GitHub authentication

Now take a more complete spec.

```markdown
# Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate through a GitHub identity
associated with that user's account.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND a GitHub identity associated with that user
- WHEN GitHub successfully authenticates the identity
- THEN the local user SHALL be authenticated
- AND an authenticated application session SHALL be created

#### Scenario: Unknown GitHub identity

- GIVEN a valid GitHub identity
- AND no local account associated with that identity
- WHEN GitHub successfully authenticates the identity
- THEN local authentication SHALL be rejected

#### Scenario: Disabled local account

- GIVEN a disabled local user
- AND a GitHub identity associated with that user
- WHEN GitHub successfully authenticates the identity
- THEN local authentication SHALL be rejected

#### Scenario: Invalid OAuth state

- GIVEN an OAuth authorization attempt
- WHEN the callback state does not match
  the state associated with the authorization attempt
- THEN authentication SHALL be rejected
```

Then a second capability or a second Requirement:

```markdown
### Requirement: GitHub Account Association

The system SHALL allow an authenticated user
to associate one GitHub identity
with their local account.

#### Scenario: Successful association

- GIVEN an authenticated user
- AND a GitHub identity not associated
  with another local account
- WHEN GitHub authorization succeeds
- THEN the GitHub identity SHALL be associated
  with the authenticated user's account

#### Scenario: GitHub identity already associated

- GIVEN an authenticated user
- AND a GitHub identity associated
  with another local account
- WHEN the user attempts to associate that identity
- THEN the association SHALL be rejected
```

Then:

```markdown
### Requirement: GitHub Account Dissociation

The system SHALL allow an authenticated user
to dissociate their GitHub identity
when another supported authentication method remains available.

#### Scenario: User has password authentication

- GIVEN an authenticated user
- AND a GitHub identity associated with that user
- AND password authentication is available for that user
- WHEN the user requests GitHub dissociation
- THEN the GitHub identity SHALL be dissociated

#### Scenario: GitHub is the only authentication method

- GIVEN an authenticated user
- AND GitHub is the user's only available authentication method
- WHEN the user requests GitHub dissociation
- THEN the dissociation SHALL be rejected
```

This specification now defines:

```text
AUTHENTICATE
ASSOCIATE
DISSOCIATE
```

with:

```text
cas nominaux
+
erreurs
+
contraintes de sécurité
```

We can represent:

```mermaid
graph TD
    GH[GitHub Integration]

    GH --> A[Authentication]
    GH --> B[Association]
    GH --> C[Dissociation]

    A --> A1[Success]
    A --> A2[Unknown identity]
    A --> A3[Disabled account]
    A --> A4[Invalid state]

    B --> B1[Success]
    B --> B2[Identity already used]

    C --> C1[Success]
    C --> C2[Only login method]
```

The developer or agent then has a much more precise functional target.

## 5.49 Summary of best practices

A good OpenSpec specification aims to respect the following principles:

```text
BEHAVIOR FIRST
```

Describe behavior before implementation.

```text
ONE REQUIREMENT
=
ONE COHERENT BEHAVIOR
```

Avoid huge Requirements.

```text
OBSERVABLE
```

The result must be observable.

```text
VERIFIABLE
```

A test or verification must be able to confirm the behavior.

```text
NORMATIVE
```

Use `SHALL`, `MUST`, `SHOULD`, `MAY` with their proper meaning.

```text
CONCRETE SCENARIOS
```

Scenarios must describe real situations.

```text
HAPPY PATH
+
ERROR PATH
+
IMPORTANT EDGE CASES
```

Do not test only the ideal operation.

```text
WHAT ≠ HOW
```

Keep technical details in the design when possible.

```text
LIVING SPEC
```

Correct the spec as the understanding of the behavior evolves.

## 5.50 Summary of the writing process

Writing a spec can be represented by the following process:

```mermaid
flowchart TD
    A[Besoin]
    --> B[Identifier les comportements]

    B --> C[Créer les Requirements]

    C --> D[Formuler SHALL / MUST]

    D --> E[Identifier les préconditions]

    E --> F[Écrire le happy path]

    F --> G[Identifier les erreurs]

    G --> H[Identifier les cas limites]

    H --> I[Écrire les Scenarios]

    I --> J{Testables ?}

    J -->|Non| K[Préciser]
    K --> I

    J -->|Oui| L{Détails techniques ?}

    L -->|Oui| M[Déplacer vers design.md]
    M --> I

    L -->|Non| N[Spec prête pour revue]
```

We can also summarize the fundamental structure:

```text
CAPABILITY
    ↓
REQUIREMENT
    ↓
SCENARIOS
```

or more precisely:

```markdown
### Requirement: <Behavior>

The system SHALL <observable behavior>.

#### Scenario: <Concrete case>

- GIVEN <initial state>
- WHEN <event>
- THEN <expected result>
```

The question to always ask remains:

```text
Pourrait-on déterminer objectivement
si le système respecte cette exigence ?
```

If the answer is:

```text
non
```

then the Requirement or its scenarios likely needs improvement.

## Conclusion

The specification constitutes the **behavioral contract** between human intention and implementation.

It allows transforming:

```text
"Je voudrais une authentification sécurisée."
```

into precise behaviors such as:

```text
Un utilisateur valide peut s'authentifier.

Un mot de passe invalide est rejeté.

Un compte désactivé ne peut pas s'authentifier.

Une session inactive expire après une durée définie.

Un token expiré est rejeté.
```

Then into scenarios:

```text
GIVEN
    état initial

WHEN
    événement

THEN
    résultat attendu
```

We thus obtain:

```mermaid
graph LR
    A[Intention]
    --> B[Requirement]
    --> C[Scenario]
    --> D[Test]
    --> E[Implementation]
```

A good OpenSpec specification must therefore be:

```text
claire
+
atomique
+
observable
+
vérifiable
+
suffisamment précise
+
indépendante de l'implémentation lorsque possible
```

The key point to remember is:

```text
Une spécification ne doit pas expliquer
comment coder la solution.

Elle doit définir assez précisément
ce qui permettra de dire
que la solution est correcte.
```

In the next chapter, we will examine in detail **Delta Specs**, that is, how OpenSpec represents the evolution of an existing specification through the sections `ADDED`, `MODIFIED`, `REMOVED`, and `RENAMED`, as well as their application during synchronization and archiving.

---
# 6. Delta Specs

In previous chapters, we have seen that OpenSpec distinguishes two fundamental representations of the software:

```text
openspec/specs/
```

which contains the currently accepted behavior of the system, and:

```text
openspec/changes/
```

which contains proposed or ongoing changes.

When a feature evolves, OpenSpec does not require copying the entire future specification.

It uses **Delta Specs**.

A Delta Spec describes only:

```text
ce qui est ajouté
ce qui est modifié
ce qui est supprimé
ce qui est renommé
```

relative to the specification currently present in:

```text
openspec/specs/
```

OpenSpec presents Delta Specs as one of the fundamental concepts enabling its use on existing projects: they describe what changes rather than repeating the entire specification.

```mermaid
graph LR
    A[Spec actuelle]
    --> C[Future Spec]

    B[Delta Spec]
    --> C
```

We can summarize this idea with:

```text
Spec actuelle
      +
Delta Spec
      =
Future Spec
```

This approach closely resembles the principle used by Git.

```text
Git

fichier actuel
      +
diff
      =
nouveau fichier
```

OpenSpec applies a comparable idea at the level of requirements:

```text
OpenSpec

requirements actuels
      +
delta requirements
      =
nouveaux requirements
```

However, a Delta Spec is not a line-by-line text diff.

It describes modifications **semantically**, using specific sections.

The main operations are:

```text
ADDED
MODIFIED
REMOVED
RENAMED
```

Current OpenSpec conventions explicitly define these four categories and use the Requirement title as an identifier to match changes with the main spec.

```mermaid
graph TD
    D[Delta Spec]

    D --> A[ADDED]
    D --> M[MODIFIED]
    D --> R[REMOVED]
    D --> N[RENAMED]

    A --> A1[Nouveau comportement]
    M --> M1[Comportement modifié]
    R --> R1[Comportement supprimé]
    N --> N1[Requirement renommé]
```

## 6.1 Why use Delta Specs?

Imagine a capability:

```text
authentication
```

whose spec contains thirty Requirements.

We want to add only:

```text
GitHub Authentication
```

A first approach would be to create a full copy of the spec.

```text
30 Requirements existants
+
1 nouveau Requirement
```

We would then have:

```text
31 Requirements
```

in the change.

The problem is that thirty Requirements are identical to those in the current spec.

The reviewer must then determine:

```text
Qu'est-ce qui est réellement nouveau ?
```

They could use a diff, but we have introduced a lot of duplication.

```mermaid
graph LR
    A[Spec actuelle]
    --> B[Copie complète]

    B --> C[Comparer]

    C --> D[Identifier le changement]
```

With a Delta Spec, we write only:

```text
+ GitHub Authentication
```

```mermaid
graph LR
    A[Spec actuelle]
    --> C[Future Spec]

    B["+ GitHub Authentication"]
    --> C
```

The change becomes immediately visible.

### Reduce duplication

Suppose a spec:

```text
Requirement A
Requirement B
Requirement C
Requirement D
Requirement E
```

We add:

```text
Requirement F
```

With a full copy:

```text
A
B
C
D
E
F
```

With a delta:

```text
ADDED
F
```

The gain becomes particularly significant when specifications are large.

### Ease review

The reviewer can focus on:

```text
ce qui change
```

rather than:

```text
tout le comportement du système.
```

The OpenSpec documentation explicitly lists among the benefits of deltas clarity of modification, reduction of conflicts, and efficiency of review.

### Enable parallel work

Imagine two changes:

```text
add-github-auth
```

and:

```text
add-password-reset
```

Both concern:

```text
authentication
```

but modify different Requirements.

```mermaid
graph TD
    A[authentication/spec.md]

    A --> B[add-github-auth]
    A --> C[add-password-reset]

    B --> B1[GitHub Authentication]
    C --> C1[Password Reset]
```

With full copies of the spec, each change would have its own complete version of:

```text
authentication/spec.md
```

and discrepancies would quickly become difficult to manage.

With Delta Specs:

```text
add-github-auth
    ↓
uniquement GitHub Authentication
```

and:

```text
add-password-reset
    ↓
uniquement Password Reset
```

Changes remain more independent.

## 6.2 Where are Delta Specs stored?

Delta Specs are stored in:

```text
openspec/changes/<change-name>/specs/
```

Take:

```text
add-github-auth
```

We can obtain:

```text
openspec/
├── specs/
│   └── authentication/
│       └── spec.md
│
└── changes/
    └── add-github-auth/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── authentication/
                └── spec.md
```

We therefore have two files named:

```text
authentication/spec.md
```

but their roles are different.

The first:

```text
openspec/specs/authentication/spec.md
```

means:

```text
Voici le comportement actuel
de l'authentification.
```

The second:

```text
openspec/changes/add-github-auth/
specs/authentication/spec.md
```

means:

```text
Voici ce que add-github-auth
modifie dans cette capability.
```

```mermaid
graph TD
    A["openspec/specs/authentication/spec.md"]
    --> A1[État actuel]

    B["change/specs/authentication/spec.md"]
    --> B1[Delta]

    A1 --> C[État futur]
    B1 --> C
```

## 6.3 General structure of a Delta Spec

A Delta Spec can contain multiple sections.

For example:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow a registered user
to authenticate using an associated GitHub identity.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND a GitHub identity associated with that user
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated

## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated

## REMOVED Requirements

### Requirement: Remember Me

Reason: Persistent authentication is removed
as part of the new authentication security policy.

## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

We therefore have:

```mermaid
graph TD
    D[Delta]

    D --> A[ADDED]
    D --> M[MODIFIED]
    D --> R[REMOVED]
    D --> N[RENAMED]
```

Sections are naturally only required if the change contains the corresponding operation.

A Delta Spec can perfectly contain only:

```text
ADDED
```

or:

```text
MODIFIED
```

## 6.4 `ADDED Requirements`

The section:

```markdown
## ADDED Requirements
```

is used to introduce new Requirements.

Take a current spec containing:

```text
Password Authentication
Session Timeout
Logout
```

We want to add:

```text
GitHub Authentication
```

The Delta Spec can contain:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate through an associated GitHub identity.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND a GitHub identity associated with that user
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated
```

After integration:

```text
AVANT

Password Authentication
Session Timeout
Logout
```

becomes:

```text
APRÈS

Password Authentication
Session Timeout
Logout
GitHub Authentication
```

```mermaid
graph LR
    A[Current Spec]
    --> C[Future Spec]

    B["+ GitHub Authentication"]
    --> C
```

The current OpenSpec convention requires that added Requirements be placed under `## ADDED Requirements` and contain their full content, including their Requirement + Scenarios structure.

### An ADDED Requirement must be new

An error would be:

```markdown
## ADDED Requirements

### Requirement: Session Timeout
```

if:

```text
Session Timeout
```

already exists in the main spec.

In this case, we are not adding a requirement.

We are likely modifying:

```text
la modifier
```

and should use:

```markdown
## MODIFIED Requirements
```

We can note:

```text
Requirement inexistant
    ↓
ADDED

Requirement existant
    ↓
MODIFIED
```

## 6.5 Adding multiple Requirements

An `ADDED` section can naturally contain multiple Requirements.

For example:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate using an associated GitHub identity.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND an associated GitHub identity
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated


### Requirement: GitHub Account Association

The system SHALL allow an authenticated user
to associate a GitHub identity with their account.

#### Scenario: Successful association

- GIVEN an authenticated user
- WHEN GitHub authorization succeeds
- THEN the GitHub identity SHALL be associated
  with the local user


### Requirement: GitHub Account Dissociation

The system SHALL allow an authenticated user
to dissociate a GitHub identity
when another authentication method remains available.

#### Scenario: Successful dissociation

- GIVEN an authenticated user
- AND another available authentication method
- WHEN the user requests GitHub dissociation
- THEN the GitHub identity SHALL be dissociated
```

We obtain:

```text
ADDED

GitHub Authentication
GitHub Account Association
GitHub Account Dissociation
```

It remains useful to respect the principle seen in the previous chapter:

```text
1 Requirement
=
1 comportement cohérent
```

## 6.6 Adding a new capability

A Delta Spec can also introduce a capability that does not yet exist in:

```text
openspec/specs/
```

Take:

```text
notifications
```

while no spec:

```text
openspec/specs/notifications/spec.md
```

exists yet.

We can have:

```text
openspec/changes/add-notifications/
└── specs/
    └── notifications/
        └── spec.md
```

The delta can start with an optional section:

```markdown
## Purpose

Define the notification behavior used
to inform users of important account events.
```

followed by:

```markdown
## ADDED Requirements

### Requirement: Login Notification

The system SHALL notify a user
after a successful login from a new device.

#### Scenario: Login from new device

- GIVEN an active registered user
- WHEN the user authenticates from a new device
- THEN a login notification SHALL be generated
```

Current conventions allow `## Purpose` when a delta introduces a new capability; this Purpose is then used to initialize that of the future main spec. For an existing capability, the Purpose of the current spec remains the reference.

We can summarize:

```text
Nouvelle capability
    ↓
Purpose optionnel
+
ADDED Requirements
```

## 6.7 `MODIFIED Requirements`

The section:

```markdown
## MODIFIED Requirements
```

is used to modify an existing Requirement.

Take the current spec:

```markdown
### Requirement: Session Timeout

The system SHALL expire an inactive session
after 30 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session SHALL be invalidated
```

We want to reduce the duration to:

```text
15 minutes
```

The Delta Spec can contain:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 15 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

We can represent:

```text
AVANT

Session Timeout = 30 min
```

```text
DELTA

MODIFIED
Session Timeout = 15 min
```

```text
APRÈS

Session Timeout = 15 min
```

```mermaid
graph LR
    A["Session Timeout: 30 min"]
    --> B[MODIFIED]
    --> C["Session Timeout: 15 min"]
```

## 6.8 The Requirement name serves as an identifier

OpenSpec uses the title:

```markdown
### Requirement: Session Timeout
```

to identify the concerned Requirement.

Current conventions indicate that this header serves as a unique identifier for matching between the current spec and the delta. They also require that a modified Requirement uses the same header as the one present in the current spec.

Assume:

```text
Spec actuelle :

### Requirement: Session Timeout
```

The Delta Spec must use:

```text
### Requirement: Session Timeout
```

and not arbitrarily:

```text
### Requirement: Timeout
```

Otherwise OpenSpec may interpret:

```text
Timeout
```

as a different Requirement.

We therefore obtain:

```mermaid
graph LR
    A["### Requirement: Session Timeout"]
    -->|matching|
    B["### Requirement: Session Timeout"]
```

This property explains why Requirement titles must be:

```text
descriptifs
uniques
relativement stables
```

## 6.9 A MODIFIED Requirement must contain its new full state

It would be tempting to write:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

30 minutes → 15 minutes
```

But this does not constitute a complete behavioral specification.

Current conventions require that `MODIFIED` contains **the complete modified Requirement**, not just a partial diff.

Therefore, you must write:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 15 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

We may optionally add an informative annotation:

```text
Previously: 30 minutes
```

but this annotation does not replace the definition of the future behavior.

The idea is:

```text
MODIFIED
    ↓
Nouvel état complet du Requirement
```

and not:

```text
MODIFIED
    ↓
instruction textuelle vague de modification
```

## 6.10 Modify a Scenario

Assume:

```markdown
### Requirement: File Upload

The system SHALL allow authenticated users
to upload files smaller than 10 MB.

#### Scenario: Valid file upload

- GIVEN an authenticated user
- AND a file smaller than 10 MB
- WHEN the user uploads the file
- THEN the file SHALL be accepted

#### Scenario: Oversized file

- GIVEN an authenticated user
- AND a file larger than 10 MB
- WHEN the user uploads the file
- THEN the upload SHALL be rejected
```

We decide that the limit becomes:

```text
20 MB
```

The Requirement is modified.

Therefore, we must provide its new version:

```markdown
## MODIFIED Requirements

### Requirement: File Upload

The system SHALL allow authenticated users
to upload files up to 20 MB.

#### Scenario: Valid file upload

- GIVEN an authenticated user
- AND a file no larger than 20 MB
- WHEN the user uploads the file
- THEN the file SHALL be accepted

#### Scenario: Oversized file

- GIVEN an authenticated user
- AND a file larger than 20 MB
- WHEN the user uploads the file
- THEN the upload SHALL be rejected
```

The change affects:

```text
Requirement
+
Scenarios
```

The delta must represent the consistent future behavior.

## 6.11 Add a Scenario to an Existing Requirement

Imagine:

```markdown
### Requirement: Password Authentication

The system SHALL authenticate an active registered user
when valid credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated
```

We discover that we must also clarify:

```text
Disabled account cannot authenticate
```

The Requirement already exists.

Therefore, we must not use:

```text
ADDED Requirement
```

to create a second:

```text
Password Authentication
```

We modify the existing Requirement:

```markdown
## MODIFIED Requirements

### Requirement: Password Authentication

The system SHALL authenticate an active registered user
when valid credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated

#### Scenario: Disabled account

- GIVEN a disabled registered user
- WHEN the user submits valid credentials
- THEN authentication SHALL be rejected
```

We have:

```text
Requirement existant
+
nouveau Scenario
    ↓
MODIFIED Requirement
```

This distinction is important to avoid duplicate Requirements.

## 6.12 `REMOVED Requirements`

The section:

```markdown
## REMOVED Requirements
```

is used to remove an existing Requirement.

Consider:

```markdown
### Requirement: Remember Me

The system SHALL allow the user
to remain authenticated between browser sessions.
```

We decide to remove this feature.

The Delta Spec may contain:

```markdown
## REMOVED Requirements

### Requirement: Remember Me

Reason: Persistent login is removed
because all users must re-authenticate
after their session expires.
```

After integration:

```text
Remember Me
```

no longer exists in the main spec.

```mermaid
graph LR
    A[Remember Me]
    --> B[REMOVED]
    --> C[Absent]
```

Current OpenSpec conventions indicate that a removed Requirement must be identified by its header, and a reason for removal as well as a potential migration path must be documented.

## 6.13 Explain Why a Requirement Is Removed

A poor removal would be:

```markdown
## REMOVED Requirements

### Requirement: Remember Me
```

This syntax indicates what disappears but does not explain why.

A few months later, a developer might ask:

```text
Pourquoi avons-nous supprimé cette fonctionnalité ?
```

It is preferable to write:

```markdown
## REMOVED Requirements

### Requirement: Remember Me

Reason:
Persistent authentication conflicts with
the new session security policy.

Migration:
Existing persistent sessions SHALL be invalidated
during deployment of the new authentication policy.
```

We then record:

```text
WHAT
    ↓
Remember Me removed

WHY
    ↓
Security policy

MIGRATION
    ↓
Invalidate existing persistent sessions
```

This information is particularly interesting because the change folder will later be archived.

## 6.14 Removal and Compatibility

Removing a Requirement can have significant consequences.

Consider an API:

```markdown
### Requirement: Legacy User Endpoint

The API SHALL expose GET /api/v1/user/:id.
```

We want to remove this endpoint.

It would be insufficient to consider only:

```text
supprimer le code.
```

We must also consider:

```text
clients existants
migration
compatibilité
version d'API
documentation
```

A Delta Spec may indicate:

```markdown
## REMOVED Requirements

### Requirement: Legacy User Endpoint

Reason:
The endpoint is replaced by `/api/v2/users/:id`.

Migration:
Clients SHALL migrate to `/api/v2/users/:id`
before version 1 support is removed.
```

The removal becomes an explicit decision rather than a simple deletion.

## 6.15 `RENAMED Requirements`

It may happen that a Requirement remains conceptually identical but its name becomes inappropriate.

Consider:

```markdown
### Requirement: Login
```

We want to use a more precise name:

```markdown
### Requirement: Password Authentication
```

It would be possible to do:

```text
REMOVED Login
+
ADDED Password Authentication
```

but this would suggest that the old behavior has been removed and replaced by a new behavior.

This is not necessarily true.

Therefore, OpenSpec provides:

```markdown
## RENAMED Requirements
```

Current conventions use a syntax like:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

and require that, if the content also changes, the new version should be placed under `MODIFIED` with its new header.

We can represent:

```text
Login
    ↓ rename
Password Authentication
```

and not:

```text
Login
    ↓ delete

Password Authentication
    ↓ create
```

## 6.16 Renaming Without Behavior Change

Consider:

```markdown
### Requirement: Login

The system SHALL allow a registered user
to authenticate using email and password.
```

We want to improve its name only.

The delta:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

is sufficient conceptually.

The behavior does not change.

```mermaid
graph LR
    A[Login]
    -->|rename|
    B[Password Authentication]

    C[Behavior]
    --> C
```

The change is purely semantic at the name level.

## 6.17 Renaming With Behavior Change

Now consider:

```markdown
### Requirement: Login

The system SHALL allow registered users
to authenticate using email and password.
```

We want to:

1. rename the Requirement;
2. specify that the account must be active.

We use:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`

## MODIFIED Requirements

### Requirement: Password Authentication

The system SHALL authenticate
an active registered user
when valid email and password credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated
```

The process is:

```text
Login
    ↓
RENAMED
    ↓
Password Authentication
    ↓
MODIFIED
    ↓
Nouveau contenu
```

In fact, archiving conventions apply renames before modifications so that modifications can target the new name.

## 6.18 The Four Operations

We can now summarize:

| Section | Meaning |
| --- | --- |
| `ADDED` | New Requirement |
| `MODIFIED` | Existing Requirement whose behavior changes |
| `REMOVED` | Removed Requirement |
| `RENAMED` | Requirement preserved but renamed |

```mermaid
graph TD
    D[Delta]

    D --> A[ADDED]
    A --> A1[Créer]

    D --> M[MODIFIED]
    M --> M1[Remplacer / faire évoluer]

    D --> R[REMOVED]
    R --> R1[Supprimer]

    D --> N[RENAMED]
    N --> N1[Renommer]
```

A simple way to choose is:

```text
Le Requirement existe-t-il déjà ?
```

If not:

```text
ADDED
```

If yes:

```text
Son comportement change ?
    ↓
MODIFIED
```

```text
Il disparaît ?
    ↓
REMOVED
```

```text
Seul son nom change ?
    ↓
RENAMED
```

## 6.19 Delta Spec and Git diff

Comparing with Git is useful but should not be taken too far.

A Git diff might say:

```diff
-The system SHALL expire sessions after 30 minutes.
+The system SHALL expire sessions after 15 minutes.
```

OpenSpec, on the other hand, states:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire sessions after 15 minutes.

#### Scenario: Idle timeout

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

A Git diff primarily works on:

```text
des lignes
```

The Delta Spec works on:

```text
des Requirements
```

```mermaid
graph LR
    A[Git Diff]
    --> A1[Textual change]

    B[OpenSpec Delta]
    --> B1[Semantic requirement change]
```

This allows OpenSpec to reason about:

```text
Requirement ajouté
Requirement modifié
Requirement supprimé
Requirement renommé
```

rather than just additions and deletions of lines.

## 6.20 Why not simply use Git diff?

Git perfectly answers:

```text
Quelles lignes ont changé ?
```

But it answers less directly to:

```text
Quel comportement fonctionnel
est ajouté ?
```

or:

```text
Quelle règle métier
est supprimée ?
```

Consider a 200-line code change.

Git can show:

```text
+127 lignes
-73 lignes
```

but the Delta Spec can state:

```text
MODIFIED Requirement:
Session Timeout

30 minutes
    ↓
15 minutes
```

Both pieces of information are complementary.

```mermaid
graph TD
    CHANGE[Change]

    CHANGE --> G[Git Diff]
    CHANGE --> O[OpenSpec Delta]

    G --> G1[Comment le code change]
    O --> O1[Comment le comportement change]
```

## 6.21 Delta Specs and Brownfield projects

Delta Specs are particularly well-suited for **Brownfield** projects, meaning existing software.

In a new project:

```text
Spec
    ↓
Implementation
```

In an existing project:

```text
Spec actuelle
    ↓
Modification
    ↓
Future Spec
```

Most of the work often consists of:

```text
ajouter
modifier
supprimer
corriger
```

existing behaviors.

OpenSpec therefore treats these operations as first-class concepts rather than exceptions. This is precisely one of the reasons given in the documentation for presenting Delta Specs as suitable for Brownfield projects.

## 6.22 Example: Adding GitHub OAuth

Take the current spec:

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

The system SHALL authenticate
an active registered user
when valid email and password credentials are provided.

#### Scenario: Successful password authentication

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated


### Requirement: Session Timeout

The system SHALL expire an inactive session
after 30 minutes.

#### Scenario: Session expires after inactivity

- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session SHALL be invalidated
```

We want to add:

```text
GitHub Authentication
```

The Delta Spec:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL authenticate
an active registered user
when a successfully authenticated GitHub identity
is associated with that user's account.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND an associated GitHub identity
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated

#### Scenario: Unknown GitHub identity

- GIVEN a valid GitHub identity
- AND no associated local account
- WHEN GitHub authentication succeeds
- THEN local authentication SHALL be rejected
```

After synchronization:

```text
Password Authentication
Session Timeout
GitHub Authentication
```

## 6.23 Example: Modifying the timeout

We now wish to transition from:

```text
30 minutes
```

to:

```text
15 minutes
```

We use:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 15 minutes.

#### Scenario: Session expires after inactivity

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

The new state becomes:

```text
Password Authentication
Session Timeout = 15 min
GitHub Authentication
```

## 6.24 Example: Removing Remember Me

Suppose the current spec also includes:

```markdown
### Requirement: Remember Me

The system SHALL allow a user
to remain authenticated between browser restarts.
```

We decide to remove this behavior.

```markdown
## REMOVED Requirements

### Requirement: Remember Me

Reason:
Persistent browser authentication
is incompatible with the new security policy.

Migration:
Existing persistent sessions SHALL be invalidated.
```

After integration:

```text
Remember Me
```

disappears from the current spec.

## 6.25 Example: Renaming Login

Suppose:

```markdown
### Requirement: Login
```

We want to:

```markdown
### Requirement: Password Authentication
```

The delta:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

After synchronization:

```text
Login
```

becomes:

```text
Password Authentication
```

without implying that the behavior was deleted and then recreated.

## 6.26 A Delta Spec can combine multiple operations

A single change can:

```text
ajouter A
modifier B
supprimer C
renommer D
```

For example:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow authentication
through an associated GitHub identity.

#### Scenario: Successful authentication

- GIVEN an active user with an associated GitHub identity
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated


## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle timeout

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated


## REMOVED Requirements

### Requirement: Remember Me

Reason:
Persistent browser sessions are no longer supported.


## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

We can represent:

```mermaid
graph TD
    C[Authentication Change]

    C --> A["+ GitHub Authentication"]
    C --> M["~ Session Timeout"]
    C --> R["- Remember Me"]
    C --> N["Login → Password Authentication"]
```

## 6.27 Multiple capabilities in a single change

A change can modify multiple capabilities.

Take:

```text
add-github-auth
```

It affects:

```text
authentication
```

and:

```text
users
```

We can have:

```text
changes/
└── add-github-auth/
    └── specs/
        ├── authentication/
        │   └── spec.md
        └── users/
            └── spec.md
```

### Authentication

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

...
```

### Users

```markdown
## ADDED Requirements

### Requirement: GitHub Identity Association

...
```

We obtain:

```mermaid
graph TD
    C[add-github-auth]

    C --> A[authentication]
    C --> U[users]

    A --> A1[GitHub Authentication]
    U --> U1[GitHub Identity Association]
```

This allows keeping main specs organized by functional domain while maintaining a single change representing the overall intention.

## 6.28 Avoid creating a capability per change

A common mistake would be to create:

```text
specs/add-github-auth/
```

as a capability.

This mixes:

```text
capability
```

and:

```text
change
```

The capability should be durable:

```text
authentication
```

The change is transient:

```text
add-github-auth
```

Therefore, we must have:

```text
changes/add-github-auth/
    ↓
specs/authentication/spec.md
```

and not:

```text
specs/add-github-auth/spec.md
```

We can summarize:

```text
Capability
    ↓
nom fonctionnel durable

Change
    ↓
nom d'action temporaire
```

## 6.29 A Delta Spec should contain only what changes

Suppose the current spec is:

```text
Requirement A
Requirement B
Requirement C
Requirement D
```

The change modifies only:

```text
Requirement C
```

The Delta Spec should ideally contain:

```text
MODIFIED Requirement C
```

and not:

```text
A
B
MODIFIED C
D
```

OpenSpec conventions specifically require that change proposals store only additions, modifications, and deletions, not a full copy of the future state.

We seek:

```text
Signal élevé
+
Bruit faible
```

## 6.30 Beware of copying a full spec

Take:

```text
openspec/specs/authentication/spec.md
```

A developer might:

```text
cp spec.md
changes/my-change/specs/authentication/spec.md
```

then modify a few lines.

This produces a representation of:

```text
future state
```

rather than a true delta.

The reviewer no longer immediately knows what has changed.

Worse still, if the main spec evolves while the change is in progress, the copy contains outdated information.

```mermaid
graph TD
    A[Main Spec v1]
    --> B[Copy]

    A --> C[Main Spec v2]

    B --> D[Change]
    C --> E[Conflict / Drift]
```

Delta Specs mitigate this issue by storing only the relevant modification.

## 6.31 Drift Between a Change and the Current Spec

A change may remain open for an extended period.

Consider the following scenario:

```text
Jour 1
```

The spec contains:

```text
Session Timeout = 30 min
```

Change A specifies:

```text
Session Timeout = 15 min
```

But before archiving, another change B modifies the main spec:

```text
Session Timeout = 20 min
```

We now have:

```text
Base originale du change A
    ↓
30 min

Spec actuelle
    ↓
20 min

Delta A
    ↓
15 min
```

The question becomes:

```text
Le passage à 15 minutes
est-il toujours valide ?
```

It is not sufficient to blindly apply the change.

```mermaid
graph TD
    A[Current Spec changed]
    --> C{Delta still valid?}

    B[Old Delta]
    --> C

    C -->|Yes| D[Apply]
    C -->|No| E[Review / Resolve]
```

OpenSpec provides conflict detection during synchronization or archiving and prompts for resolution when the current state no longer allows proper application of the delta.

## 6.32 Conflict on an ADDED Requirement

Consider a change containing:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication
```

But meanwhile, the main spec already contains:

```markdown
### Requirement: GitHub Authentication
```

Two scenarios are possible:

```text
même contenu
```

or:

```text
contenu différent
```

If the behavior is identical, the change may have already been synchronized.

If the content differs, a functional conflict must be resolved.

Current OpenSpec conventions precisely handle this case during delta application.

## 6.33 Conflict on a MODIFIED Requirement

Consider:

```text
Spec actuelle :
Session Timeout = 20 min
```

and a delta:

```text
MODIFIED:
Session Timeout = 15 min
```

This is not necessarily a conflict: the Requirement still exists.

However, if the scenarios or rules have significantly evolved since the delta was created, a review may be necessary.

A clearer case is:

```text
MODIFIED Requirement:
Session Timeout
```

whereas:

```text
Session Timeout
```

no longer exists in the current spec.

The operation:

```text
modifier quelque chose qui n'existe pas
```

cannot be applied normally.

OpenSpec checks that Requirements targeted by `MODIFIED` exist in the main spec during application.

## 6.34 Conflict on a Renamed Requirement

Suppose:

```text
FROM: Login
TO: Password Authentication
```

but that:

```text
Login
```

has already been renamed by another change:

```text
Local Authentication
```

The delta is no longer directly applicable.

It must be determined:

```text
Password Authentication ?
Local Authentication ?
Autre nom ?
```

This is a functional and documentary decision that may require human resolution.

## 6.35 Synchronizing Delta Specs

A Delta Spec initially remains in:

```text
openspec/changes/<change>/specs/
```

It is not necessarily immediately integrated into:

```text
openspec/specs/
```

OpenSpec provides the operation:

```text
/opsx:sync
```

to merge a change's Delta Specs into the main specs without archiving the change. Current documentation states that this operation reads the `ADDED`, `MODIFIED`, `REMOVED`, and `RENAMED` sections, updates `openspec/specs/`, but leaves the change active.

```mermaid
graph LR
    A[Delta Specs]
    --> B[/opsx:sync]
    --> C[Main Specs]

    B --> D[Change remains active]
```

We can therefore have:

```text
Avant sync

specs/
    ↓
état N

change/specs/
    ↓
delta
```

After:

```text
specs/
    ↓
état N+1

change/
    ↓
toujours actif
```

## 6.36 When to Manually Use `/opsx:sync`?

In many cases, it is unnecessary to manually use `sync`.

OpenSpec can propose synchronization during archiving.

However, an early synchronization may be useful for:

```text
un changement long
```

```text
plusieurs changements parallèles
```

```text
faire relire séparément la nouvelle spec
```

```text
mettre à disposition la nouvelle base
pour un autre changement
```

Current documentation specifically cites these cases and indicates that archiving typically handles synchronization for short-lived changes.

## 6.37 Synchronization Is Not Archiving

It is important to distinguish:

```text
SYNC
```

and:

```text
ARCHIVE
```

### Sync

```text
Delta
    ↓
Main Specs
```

but:

```text
Change
    ↓
reste actif
```

### Archive

```text
Change
    ↓
terminé
```

and:

```text
Change Folder
    ↓
changes/archive/
```

OpenSpec documentation defines `Sync` as merging deltas into main specs without archiving, and `Archive` as finalizing the change, moving the folder to the history.

```mermaid
graph TD
    D[Delta]

    D --> S[Sync]
    S --> M[Main Specs]

    D --> A[Archive]
    A --> M
    A --> H[Archive History]
```

## 6.38 What Happens During Archiving

When a completed change is archived, Delta Specs must be integrated into the source of truth if they have not already been.

The conceptual process is:

```text
RENAMED
    ↓
REMOVED
    ↓
MODIFIED
    ↓
ADDED
```

The current conventions define this order when programmatically applying deltas: renames are applied first, followed by deletions, modifications, and finally additions.

Why this order?

Consider:

```text
Login
    ↓ rename
Password Authentication
    ↓ modify
Nouvelle règle
```

If we tried first:

```text
MODIFIED Password Authentication
```

while the Requirement still bears the name:

```text
Login
```

the modification would not find its target.

Renaming must therefore be applied first.

```mermaid
graph LR
    A[Login]
    --> B[RENAMED]
    --> C[Password Authentication]
    --> D[MODIFIED]
    --> E[New content]
```

## 6.39 After archiving, the main spec must no longer be a delta

Consider:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication
```

This structure describes:

```text
un changement
```

After the feature is integrated, the main spec should describe:

```text
l'état courant
```

It must no longer say:

```text
ADDED
```

because GitHub Authentication is no longer:

```text
une nouveauté proposée
```

but:

```text
une partie du système.
```

The main spec should then look like:

```markdown
# Authentication

## Requirements

### Requirement: GitHub Authentication

The system SHALL ...
```

We have:

```text
Change Spec
    ↓
langage d'évolution

Main Spec
    ↓
langage d'état
```

This is a fundamental conceptual distinction.

## 6.40 Delta Specs and history

After archiving, the change folder is preserved.

We can have:

```text
openspec/
├── specs/
│   └── authentication/
│       └── spec.md
│
└── changes/
    └── archive/
        └── 2026-08-13-add-github-auth/
            ├── proposal.md
            ├── design.md
            ├── tasks.md
            └── specs/
                └── authentication/
                    └── spec.md
```

The main spec corresponds to:

```text
Comment fonctionne le système aujourd'hui ?
```

The archive corresponds to:

```text
Comment sommes-nous arrivés à cet état ?
```

```mermaid
graph TD
    A[Main Spec]
    --> A1[Current Reality]

    B[Archived Delta]
    --> B1[Historical Evolution]
```

We can thus separate:

```text
ÉTAT
```

and:

```text
HISTOIRE
```

## 6.41 Delta Specs and Git: two complementary histories

Git can indicate:

```text
commit 1
commit 2
commit 3
```

and show:

```text
quelles lignes ont changé.
```

The OpenSpec archive can indicate:

```text
add-github-auth
```

and preserve:

```text
proposal
delta specs
design
tasks
```

We can thus have two perspectives.

```mermaid
graph TD
    HISTORY[Historique]

    HISTORY --> G[Git]
    HISTORY --> O[OpenSpec]

    G --> G1[Évolution technique]
    O --> O1[Évolution fonctionnelle et intention]
```

## 6.42 A Delta Spec is not a changelog

Consider:

```text
Ajout de GitHub OAuth.
Correction de la session.
Suppression de Remember Me.
```

This text resembles a changelog.

A Delta Spec must go further.

It must state:

```text
quel Requirement apparaît
quel comportement change
quel Requirement disparaît
```

For example:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle timeout

...
```

The Delta Spec remains a **behavioral specification**, not merely a list of new features.

## 6.43 A Delta Spec is also not a technical plan

Bad example:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

- Install authlib
- Create OAuthController
- Add github_id column
- Add callback route
```

This section essentially contains technical tasks.

It should instead be:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate through an associated GitHub identity.

#### Scenario: Successful authentication

...
```

Then:

```text
design.md
```

contains:

```text
OAuth library
database design
callback architecture
```

and:

```text
tasks.md
```

contains:

```text
install dependency
create migration
implement endpoint
```

We find:

```text
Delta Spec
    ↓
WHAT CHANGES

Design
    ↓
HOW

Tasks
    ↓
WHAT TO DO
```

## 6.44 Avoid false `ADDED`

Suppose the main spec contains:

```markdown
### Requirement: User Profile

The system SHALL allow an authenticated user
to view their profile.
```

We want to add the profile modification.

We must determine whether:

```text
Edit Profile
```

is:

```text
un nouveau comportement autonome
```

or:

```text
une modification de User Profile
```

We can choose:

```markdown
## ADDED Requirements

### Requirement: Profile Editing

The system SHALL allow an authenticated user
to modify supported profile fields.
```

This is relevant if:

```text
Viewing Profile
```

and:

```text
Editing Profile
```

are independent behaviors.

It would be less clean to transform a single Requirement into a large Requirement containing:

```text
view
edit
avatar
delete
privacy
```

The choice between `ADDED` and `MODIFIED` therefore also depends on the proper granularity of Requirements.

## 6.45 Avoid false `MODIFIED`

Conversely, suppose:

```markdown
### Requirement: Password Authentication
```

We add:

```text
GitHub Authentication
```

It might be tempting to modify the Requirement to:

```markdown
### Requirement: Authentication

The system SHALL support password and GitHub authentication.
```

But this now mixes multiple mechanisms.

It may be clearer to keep:

```text
Password Authentication
```

and add:

```text
GitHub Authentication
```

We then have:

```text
ADDED
```

and not:

```text
MODIFIED
```

The question is:

```text
Le comportement existant change-t-il réellement ?
```

If not, it is often better to:

```text
ajouter un nouveau Requirement.
```

## 6.46 Be careful with implicit deletions when using `MODIFIED`

Consider a current spec:

```markdown
### Requirement: Password Authentication

The system SHALL authenticate active registered users
with valid credentials.

#### Scenario: Successful authentication

...

#### Scenario: Invalid password

...

#### Scenario: Disabled account

...
```

Then the delta:

```markdown
## MODIFIED Requirements

### Requirement: Password Authentication

The system SHALL authenticate active registered users
with valid credentials.

#### Scenario: Successful authentication

...
```

If the new full version replaces the old one, scenarios:

```text
Invalid password
Disabled account
```

may no longer be part of the final Requirement.

This is why, when using the convention of a complete Requirement under `MODIFIED`, one must reread the future state as a whole and not forget the scenarios one wishes to keep. The current OpenSpec conventions explicitly require the complete modified Requirement.

A good habit is:

```text
Avant MODIFIED
    ↓
Lire le Requirement actuel

Puis
    ↓
Produire sa version future complète
```

## 6.47 Add change comments

The OpenSpec convention optionally allows annotating what has changed.

For example:

```markdown
### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes. <!-- was 30 minutes -->
```

or in a documentation-style formulation:

```text
Previously: 30 minutes
```

The goal is to assist the reviewer.

However, the Requirement must remain understandable without the annotation.

We must avoid:

```markdown
The system SHALL use 15 minutes instead.
```

Because:

```text
instead of quoi ?
```

The future spec must remain self-contained.

## 6.48 Delta Specs and breaking changes

A Delta Spec can clearly reveal that a change is breaking.

For example:

```markdown
## REMOVED Requirements

### Requirement: API V1 Authentication

Reason:
API v1 authentication is no longer supported.

Migration:
Clients SHALL migrate to API v2 authentication
before the removal date.
```

The proposal may also specify:

```text
Impact:
Breaking for clients still using API v1.
```

We obtain a relationship:

```text
Delta Spec
    ↓
Quel contrat change ?

Proposal
    ↓
Quel est l'impact ?
```

This separation improves the review of a significant change.

## 6.49 Delta Specs and data migration

Delta Specs must not become a SQL migration guide.

However, when a deletion or modification involves observable migration behavior, it may be mentioned.

For example:

```markdown
## REMOVED Requirements

### Requirement: Legacy Username Login

Reason:
Authentication now uses email addresses.

Migration:
Existing users without a verified email address
SHALL be required to verify an email address
before password authentication remains available.
```

The technical details:

```text
ALTER TABLE users...
```

belong to:

```text
design.md
```

or:

```text
tasks.md
```

## 6.50 Multiple changes on the same capability

Assume:

```text
Change A
add-github-auth
```

and:

```text
Change B
reduce-session-timeout
```

Both contain:

```text
specs/authentication/spec.md
```

But:

```text
A
    ↓
ADDED GitHub Authentication
```

and:

```text
B
    ↓
MODIFIED Session Timeout
```

They can coexist relatively easily.

```mermaid
graph TD
    AUTH[Authentication]

    AUTH --> A[Change A]
    AUTH --> B[Change B]

    A --> A1["+ GitHub Authentication"]
    B --> B1["~ Session Timeout"]
```

The problem becomes more pronounced if two changes modify:

```text
le même Requirement.
```

## 6.51 Two changes modify the same Requirement

Consider:

```text
Spec actuelle

Session Timeout = 30 min
```

Change A:

```text
MODIFIED
Session Timeout = 15 min
```

Change B:

```text
MODIFIED
Session Timeout = 60 min
```

We have two conflicting intentions.

```mermaid
graph TD
    A["Session Timeout = 30"]

    A --> B["Change A → 15"]
    A --> C["Change B → 60"]

    B --> D{Conflict}
    C --> D
```

No automatic system can reliably determine:

```text
15 ?
60 ?
autre valeur ?
```

A functional conflict must be resolved.

Delta Specs at least make the conflict explicit at the level of the concerned Requirement.

## 6.52 Archive order

Even when two changes are not directly conflicting, the archive order can alter the base on which the subsequent change is applied.

We can have:

```text
Spec N
    ↓
Change A
    ↓
Spec N+1
    ↓
Change B
    ↓
Spec N+2
```

If B was designed on:

```text
Spec N
```

but is archived after A, we must verify that it remains consistent with:

```text
Spec N+1.
```

This situation is comparable to Git branches:

```text
branche ancienne
    ↓
main évolue
    ↓
rebase / merge / résolution
```

Therefore, a Delta Spec represents a kind of functional patch that may sometimes need to be re-evaluated when its base has evolved.

## 6.53 Verify a delta before implementation

Before starting to code, we can ask several questions.

### For each ADDED

```text
Ce Requirement existe-t-il déjà ?

Est-il réellement nouveau ?

Possède-t-il au moins un Scenario ?

Est-il dans la bonne capability ?
```

### For each MODIFIED

```text
Le Requirement existe-t-il ?

Le nom correspond-il exactement ?

La nouvelle version décrit-elle
tout le comportement futur à conserver ?

Les scénarios restent-ils cohérents ?
```

### For each REMOVED

```text
Le Requirement existe-t-il ?

Pourquoi le supprimons-nous ?

Existe-t-il une migration ?

Est-ce un breaking change ?
```

### For each RENAMED

```text
L'ancien nom existe-t-il ?

Le nouveau nom est-il unique ?

Le comportement change-t-il aussi ?

Si oui, avons-nous également un MODIFIED ?
```

## 6.54 Verify the delta against the proposal

The proposal may state:

```text
Scope:
Add GitHub Authentication.
Keep password authentication unchanged.
```

Therefore, the Delta Spec should not contain:

```text
REMOVED Password Authentication
```

unless the proposal itself has evolved.

We can verify:

```mermaid
graph LR
    P[Proposal]
    --> C{Coherent?}
    D[Delta Specs]
    --> C

    C -->|Yes| I[Implementation]
    C -->|No| R[Review]
```

A delta thus allows us to concretely verify whether the announced scope actually matches the modified behavior.

## 6.55 Verify the delta against the design

Assume:

```text
Delta Spec:

GitHub est un moyen
d'authentification supplémentaire.
```

But:

```text
design.md:

Supprimer complètement
l'authentification password.
```

We have an inconsistency.

```text
Spec
    ↓
Password toujours disponible

Design
    ↓
Password supprimé
```

The disagreement must be resolved before implementation.

The Delta Spec thus serves as a contract that the design must adhere to.

## 6.56 Verify the delta against tasks

Consider:

```markdown
## ADDED Requirements

### Requirement: GitHub Account Dissociation
```

But `tasks.md` contains no task enabling:

```text
de dissocier GitHub.
```

We may suspect:

```text
une tâche oubliée.
```

Conversely:

```text
tasks.md:
Remove password authentication
```

whereas:

```text
Delta Specs:
aucun REMOVED Password Authentication
```

likely indicates an inconsistency.

```mermaid
graph TD
    D[Delta Specs]
    --> T[Tasks]

    T --> I[Implementation]

    D -. contract .-> I
```

## 6.57 Delta Specs and `/opsx:verify`

Once implementation is complete, verification must notably compare the code with the change artifacts.

The objective is:

```text
Delta Spec
    ↓
Behavior expected

Implementation
    ↓
Behavior implemented
```

then:

```text
Expected
≈
Implemented
```

OpenSpec recommends the `/opsx:verify` step before archiving to detect discrepancies between artifacts, tests, and implementation.

## 6.58 The Delta Spec can evolve during implementation

Consider:

```text
Requirement initial :

GitHub authentication automatically creates
a new local account.
```

During implementation, we realize that:

```text
la création automatique est interdite
par une règle métier.
```

We must not simply modify the code and let the Delta Spec become inaccurate.

We must modify:

```text
Delta Spec
```

to represent the actually decided behavior.

For example:

```markdown
#### Scenario: Unknown GitHub identity

- GIVEN a valid GitHub identity
- AND no associated local account
- WHEN GitHub authentication succeeds
- THEN local authentication SHALL be rejected
- AND no local account SHALL be created automatically
```

We rediscover the principle:

```text
Artifacts
    ↕
Implementation
```

The two must evolve together.

## 6.59 A Delta Spec must be readable independently of the code

A functional reviewer should be able to read:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 15 minutes.
```

and understand:

```text
le changement fonctionnel.
```

They should not need to read:

```text
SessionService.ts
RedisSessionRepository.py
auth_controller.go
```

to know what the change aims to achieve.

This is a fundamental difference between:

```text
specification
```

and:

```text
implementation.
```

## 6.60 Complete example: evolving the authentication system

Consider an application whose current spec is:

```markdown
# Authentication

## Requirements

### Requirement: Login

The system SHALL authenticate active registered users
using email and password.

#### Scenario: Successful login

- GIVEN an active registered user
- WHEN the user submits valid credentials
- THEN the user SHALL be authenticated


### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 30 minutes.

#### Scenario: Idle timeout

- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session SHALL be invalidated


### Requirement: Remember Me

The system SHALL allow users
to remain authenticated between browser sessions.

#### Scenario: Persistent session

- GIVEN a user selecting Remember Me
- WHEN authentication succeeds
- THEN authentication SHALL persist
  between browser sessions
```

We want to make four modifications:

```text
1. Ajouter GitHub Authentication.

2. Passer Session Timeout
   de 30 à 15 minutes.

3. Supprimer Remember Me.

4. Renommer Login
   en Password Authentication.
```

The Delta Spec becomes:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL authenticate
an active registered user
when a successfully authenticated GitHub identity
is associated with that user's account.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered user
- AND a GitHub identity associated with that user
- WHEN GitHub authentication succeeds
- THEN the user SHALL be authenticated

#### Scenario: Unknown GitHub identity

- GIVEN a valid GitHub identity
- AND no local account associated with that identity
- WHEN GitHub authentication succeeds
- THEN local authentication SHALL be rejected


## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle timeout

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated


## REMOVED Requirements

### Requirement: Remember Me

Reason:
Persistent sessions are removed
to enforce the new session security policy.

Migration:
Existing persistent sessions SHALL be invalidated.


## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

We can visualize:

```mermaid
graph TD
    A[Authentication v1]

    A --> C[Delta]

    C --> D["+ GitHub Authentication"]
    C --> E["~ Session Timeout 30 → 15"]
    C --> F["- Remember Me"]
    C --> G["Login → Password Authentication"]

    D --> H[Authentication v2]
    E --> H
    F --> H
    G --> H
```

After integration, the new main spec conceptually becomes:

```text
Password Authentication
Session Timeout = 15 minutes
GitHub Authentication
```

and:

```text
Remember Me
```

has disappeared.

## 6.61 The future spec after applying the delta

It is useful to mentally perform the operation:

```text
Current Spec
+
Delta
```

and verify the expected result.

### Before

```text
Login
Session Timeout = 30
Remember Me
```

### Delta

```text
RENAMED Login
    → Password Authentication

MODIFIED Session Timeout
    → 15

REMOVED Remember Me

ADDED GitHub Authentication
```

### After

```text
Password Authentication
Session Timeout = 15
GitHub Authentication
```

This representation often helps detect omissions.

For example:

```text
Avons-nous accidentellement
supprimé un scénario ?
```

or:

```text
Deux Requirements ont-ils maintenant
le même nom ?
```

## 6.62 Delta Specs and the source of truth

Before integration:

```text
openspec/specs/
```

remains the current source of truth.

The Delta Spec represents:

```text
un état proposé.
```

After integration:

```text
openspec/specs/
```

is updated.

```mermaid
stateDiagram-v2
    [*] --> CurrentSpec

    CurrentSpec --> ProposedChange

    ProposedChange --> CurrentSpec: abandoned

    ProposedChange --> NewSpec: synced / archived

    NewSpec --> [*]
```

Therefore, it is necessary to distinguish:

```text
Ce qui est proposé
```

from:

```text
Ce qui est accepté.
```

## 6.63 Why this separation is important with an AI agent

Without a Delta Spec:

```text
Utilisateur :
Modifie l'authentification.
```

The agent explores the code and then decides:

```text
ce qu'il ajoute
ce qu'il modifie
ce qu'il supprime
```

Some of these decisions may remain implicit.

With a Delta Spec:

```text
ADDED
GitHub Authentication

MODIFIED
Session Timeout

REMOVED
Remember Me

RENAMED
Login
```

The functional change becomes explicit before implementation.

```mermaid
graph LR
    H[Humain]
    --> D[Delta Spec]
    --> A[Agent]
    --> C[Code]
```

The agent has a structured description of the transformation to perform.

## 6.64 Delta Specs as a transformation contract

We can consider a main spec as a state:

```text
Sₙ
```

and a Delta Spec as a transformation:

```text
Δ
```

We obtain:

```text
Sₙ + Δ = Sₙ₊₁
```

This notation particularly well summarizes the OpenSpec model.

```mermaid
graph LR
    A["Sₙ"]
    --> C["Sₙ₊₁"]

    B["Δ"]
    --> C
```

The delta does not describe:

```text
tout Sₙ
```

nor:

```text
tout Sₙ₊₁
```

It describes:

```text
la transformation entre les deux.
```

## 6.65 Delta Specs and successive evolutions

A capability may undergo multiple transformations over time.

```text
Authentication v1
    ↓
Δ1 Add password reset
    ↓
Authentication v2
    ↓
Δ2 Add GitHub
    ↓
Authentication v3
    ↓
Δ3 Add Passkeys
    ↓
Authentication v4
```

```mermaid
graph LR
    A[V1]
    -->|Delta 1| B[V2]
    -->|Delta 2| C[V3]
    -->|Delta 3| D[V4]
```

The main spec always describes:

```text
la dernière réalité acceptée.
```

The archives describe:

```text
les transformations successives.
```

This creates an elegant separation between:

```text
state
```

and:

```text
events.
```

## 6.66 Analogy with Event Sourcing

Without stating that OpenSpec is an Event Sourcing system, a pedagogical analogy can be helpful.

An event-driven system works as follows.

```text
State
+
Event
=
New State
```

With OpenSpec:

```text
Spec
+
Delta
=
New Spec
```

For example:

```text
UserCreated
OrderPaid
OrderCancelled
```

are events.

In OpenSpec:

```text
Requirement Added
Requirement Modified
Requirement Removed
Requirement Renamed
```

play a conceptually comparable role for the evolution of specs.

```mermaid
graph LR
    A[Current State]
    --> C[New State]

    B[Change Event]
    --> C
```

The analogy is particularly useful to understand that the delta represents:

```text
une transformation
```

and not:

```text
une seconde copie complète de l'état.
```

## 6.67 Anti-pattern: Full Spec Delta

A common anti-pattern is to put the full spec in the change directory.

```text
changes/add-github-auth/specs/authentication/spec.md

Password Authentication
Session Timeout
Logout
Password Reset
GitHub Authentication
```

whereas only:

```text
GitHub Authentication
```

is new.

Problems:

```text
duplication
diff difficile
risque de drift
revue plus lente
conflits plus importants
```

Solution:

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication
...
```

## 6.68 Anti-pattern: Textual diff in MODIFIED

Bad:

```markdown
## MODIFIED Requirements

Session timeout:
30 → 15
```

Why?

Because:

```text
ce n'est pas un Requirement complet
```

and:

```text
ce n'est pas directement
la future règle comportementale.
```

Prefer:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle timeout

...
```

## 6.69 Anti-pattern: Using ADDED for everything

An agent might sometimes be tempted to write:

```text
ADDED
```

for each described behavior.

This can create:

```text
Requirement Session Timeout
```

whereas a:

```text
Session Timeout
```

already exists.

Result:

```text
duplication
```

or:

```text
conflit.
```

Always compare with the main spec.

```text
Avant de choisir ADDED
    ↓
Ce Requirement existe-t-il ?
```

## 6.70 Anti-pattern: Removing without reason

Bad:

```markdown
## REMOVED Requirements

### Requirement: Legacy Authentication
```

A few months later:

```text
Pourquoi ?
```

No response.

Prefer:

```markdown
### Requirement: Legacy Authentication

Reason:
Superseded by the new authentication mechanism.

Migration:
Clients SHALL use OAuth authentication.
```

The Delta Spec then also becomes an audit tool.

## 6.71 Anti-pattern: Renaming with ADDED + REMOVED

Consider:

```text
Login
```

which becomes:

```text
Password Authentication
```

Do:

```text
REMOVED Login
ADDED Password Authentication
```

loses information:

```text
il s'agit du même concept.
```

Prefer:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Login`
- TO: `### Requirement: Password Authentication`
```

The direction of evolution is more precise.

## 6.72 Anti-pattern: Technical Delta Spec

Bad:

```markdown
## MODIFIED Requirements

### Requirement: Authentication

Use Redis for sessions
and add an AuthService class.
```

This describes:

```text
HOW
```

not:

```text
WHAT.
```

The Delta Spec should describe the behavior.

The design:

```text
Redis
AuthService
architecture
```

The tasks:

```text
create class
modify schema
write code
```

## 6.73 Checklist for a Delta Spec

Before considering a Delta Spec ready, we can verify:

```text
1. Contient-elle uniquement
   ce qui change ?

2. Chaque nouveau Requirement
   est-il sous ADDED ?

3. Chaque Requirement existant modifié
   est-il sous MODIFIED ?

4. Les MODIFIED utilisent-ils
   le bon nom ?

5. Les MODIFIED représentent-ils
   le futur comportement complet ?

6. Chaque suppression
   possède-t-elle une raison ?

7. Les migrations nécessaires
   sont-elles indiquées ?

8. Les renommages utilisent-ils RENAMED ?

9. Un renommage avec changement de contenu
   possède-t-il aussi un MODIFIED ?

10. Les Requirements restent-ils
    comportementaux et testables ?

11. Les Scenarios importants
    sont-ils présents ?

12. Le delta respecte-t-il
    le périmètre du proposal ?

13. Le design est-il compatible
    avec le delta ?

14. Les tasks couvrent-elles
    tous les comportements importants ?
```

## 6.74 Creation Process for a Delta Spec

We can use the following approach.

```mermaid
flowchart TD
    A[Lire la spec actuelle]
    --> B[Identifier le changement]

    B --> C{Requirement existe ?}

    C -->|Non| D[ADDED]

    C -->|Oui| E{Supprimé ?}

    E -->|Oui| F[REMOVED]

    E -->|Non| G{Renommé ?}

    G -->|Oui| H[RENAMED]

    G -->|Non| I{Comportement modifié ?}

    I -->|Oui| J[MODIFIED]

    I -->|Non| K[Pas de delta nécessaire]

    H --> L{Contenu change aussi ?}

    L -->|Oui| J
    L -->|Non| M[Fin]
```

The first step is important:

```text
Lire la spec actuelle.
```

Without it, it's difficult to know if the behavior is truly:

```text
ADDED
```

or:

```text
MODIFIED.
```

## 6.75 Complete Cycle Summary

The cycle of a Delta Spec can be represented as:

```mermaid
graph TD
    A[Current Spec]
    --> B[New Need]

    B --> C[Delta Spec]

    C --> D[ADDED]
    C --> E[MODIFIED]
    C --> F[REMOVED]
    C --> G[RENAMED]

    C --> H[Design]
    H --> I[Tasks]
    I --> J[Implementation]
    J --> K[Verification]

    K --> L[Sync / Archive]

    L --> M[Updated Main Spec]

    L --> N[Archived Change]
```

Or more simply:

```text
CURRENT SPEC
      ↓
   CHANGE
      ↓
 DELTA SPEC
      ↓
IMPLEMENTATION
      ↓
 VERIFICATION
      ↓
SYNC / ARCHIVE
      ↓
 NEW CURRENT SPEC
```

## Conclusion

**Delta Specs** are one of the central mechanisms of OpenSpec.

They allow explicitly representing the evolution of a specification without copying its entire content.

The fundamental principle is:

```text
Spec N
+
Delta
=
Spec N+1
```

The delta can express four main transformations:

```text
ADDED
    ↓
Ajouter un comportement

MODIFIED
    ↓
Faire évoluer un comportement

REMOVED
    ↓
Supprimer un comportement

RENAMED
    ↓
Renommer un Requirement
```

```mermaid
graph LR
    A[Current Spec]

    A --> B[Delta]

    B --> C[ADDED]
    B --> D[MODIFIED]
    B --> E[REMOVED]
    B --> F[RENAMED]

    C --> G[Future Spec]
    D --> G
    E --> G
    F --> G
```

Delta Specs offer several advantages:

```text
moins de duplication
+
revue plus simple
+
évolution explicite
+
meilleure gestion du Brownfield
+
travail parallèle facilité
+
historique des intentions
```

They especially allow distinguishing three things:

```text
openspec/specs/
    ↓
Quel est le comportement actuel ?

openspec/changes/<change>/specs/
    ↓
Quel comportement voulons-nous modifier ?

openspec/changes/archive/
    ↓
Comment le comportement a-t-il évolué ?
```

We can finally summarize the OpenSpec model as:

```text
ÉTAT
    ↓
Main Specs

TRANSFORMATION
    ↓
Delta Specs

HISTORIQUE
    ↓
Archived Changes
```

In the next chapter, we will study **the OpenSpec workflow**, from the exploration of an idea to its archiving, with the commands `/opsx:explore`, `/opsx:propose`, `/opsx:apply`, `/opsx:verify`, `/opsx:sync`, and `/opsx:archive`.

---

# 7. The OpenSpec Workflow

In previous chapters, we have studied the different elements used by OpenSpec:

```text
proposal.md
specs/
design.md
tasks.md
```

as well as the principle of **Delta Specs**, which describe changes in software behavior.

It remains to understand how these different elements are used during the development of a feature.

OpenSpec groups these **agentic workflows** under the name **OPSX**.

An OpenSpec workflow allows progressing gradually:

```text
d'une idée
```

to:

```text
une spécification
```

then:

```text
une implémentation
```

and finally:

```text
une nouvelle version
de la source de vérité.
```

The current OpenSpec workflow is intentionally presented as **fluid rather than composed of locked phases**: the commands represent actions that can be performed when useful, and artifacts can be revised when implementation provides new information.

```mermaid
graph LR
    A[Idée] --> B[Explore]
    B --> C[Propose]
    C --> D[Review]
    D --> E[Apply]
    E --> F[Verify]
    F --> G[Sync]
    G --> H[Archive]
```

This diagram gives a pedagogical representation of the complete cycle, but it shouldn't be interpreted as a rigid chain.

For example:

```text
Explore
```

is optional.

Verification:

```text
Verify
```

can be performed before archiving when available.

Synchronization:

```text
Sync
```

can also be performed explicitly or proposed at the time of archiving.

The current documentation presents the simple path as:

```text
/opsx:explore     facultatif
        ↓
/opsx:propose
        ↓
/opsx:apply
        ↓
/opsx:archive
```

with `sync` usable explicitly when you want to update the main specs before archiving.

## 7.1 OPSX: Actions Rather Than Phases

A traditional approach might impose:

```text
PHASE 1
Analyse
    ↓
PHASE 2
Conception
    ↓
PHASE 3
Implémentation
    ↓
PHASE 4
Validation
```

Once a phase is completed, going back can become difficult or administratively costly.

OpenSpec adopts a different philosophy.

The OPSX documentation summarizes this principle with:

```text
Actions, not phases
```

Dependencies between artifacts indicate what can be produced from what, but they shouldn't be understood as doors preventing any future revision.

We can therefore represent the process as:

```mermaid
graph TD
    P[Proposal]
    S[Specs]
    D[Design]
    T[Tasks]
    I[Implementation]

    P --> S
    S --> D
    D --> T
    T --> I

    I -. nouvelle découverte .-> D
    I -. exigence à préciser .-> S
    D -. périmètre à revoir .-> P
```

Take a feature:

```text
Ajouter l'authentification GitHub.
```

We initially define:

```text
GitHub OAuth
    ↓
réutilisation du système de session existant.
```

During implementation, we discover that:

```text
l'application doit également gérer
les comptes GitHub qui ne fournissent
aucune adresse email publique.
```

It would be counterproductive to say:

```text
"Le design est terminé,
nous n'avons plus le droit de le modifier."
```

Instead, we must:

```text
1. analyser la nouvelle information ;

2. modifier la spec si le comportement change ;

3. modifier le design si nécessaire ;

4. adapter les tâches ;

5. poursuivre l'implémentation.
```

The OpenSpec documentation explicitly states that artifacts remain editable at any time and that the assistant then works based on their current content.

The actual workflow can therefore look like this:

```mermaid
graph TD
    A[Propose]
    --> B[Apply]

    B --> C{Nouvelle information ?}

    C -->|Non| D[Continue]

    C -->|Oui| E[Update artifacts]
    E --> B

    D --> F[Archive]
```

## 7.2 Command Profiles

Not all OpenSpec installations necessarily present exactly the same set of commands.

OpenSpec uses the concept of **profile** to determine which agent commands are installed.

The current documentation primarily distinguishes between:

```text
core
```

and an extended set of commands.

The `core` profile, used by default on new installations, currently contains:

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:update
/opsx:sync
/opsx:archive
```

The Expanded profile adds, among other things:

```text
/opsx:new
/opsx:continue
/opsx:ff
/opsx:verify
/opsx:bulk-archive
/opsx:onboard
```

This distinction is important.

For example:

```text
/opsx:verify
```

is currently part of the Expanded workflow's additional commands and is not necessarily installed in a project using only the `core` profile.

We will first examine the main workflow, then the advanced commands.

## 7.3 Overview of the Main Workflow

For a standard feature, we can represent the workflow as:

```mermaid
graph LR
    I[Idea]
    --> E[Explore]
    --> P[Propose]
    --> A[Apply]
    --> S[Sync]
    --> R[Archive]
```

with:

```text
Explore
    ↓
Comprendre le problème

Propose
    ↓
Formaliser le changement

Apply
    ↓
Implémenter

Sync
    ↓
Mettre à jour la source de vérité

Archive
    ↓
Clôturer et conserver l'historique
```

However:

```text
Explore
```

can be omitted when the need is already perfectly clear.

Similarly:

```text
Sync
```

generally does not need to be explicitly invoked for a short change, as archiving may suggest integrating the Delta Specs.

A minimal workflow therefore becomes:

```text
/opsx:propose
        ↓
/opsx:apply
        ↓
/opsx:archive
```

The OpenSpec documentation precisely presents this type of path as the simplest workflow.

## 7.4 `/opsx:explore`: Understand before specifying

The command:

```text
/opsx:explore
```

is intended for situations where we know the problem but not yet necessarily the solution or even the exact scope of the change.

For example:

```text
Les recherches dans l'application
semblent parfois afficher
des résultats obsolètes.
```

We do not yet know whether the problem comes from:

```text
du cache
de la base de données
de l'indexation
de la requête
du frontend
```

Creating immediately:

```text
fix-search-cache
```

would already assume that we know the cause.

It is preferable to start with:

```text
/opsx:explore
```

The current documentation presents `explore` as a no-commitment reflection space: the assistant can read the code, examine possibilities, and help transform a vague problem into a concrete change, without creating OpenSpec artifacts or writing code.

```mermaid
graph TD
    A[Problème vague]
    --> B[/opsx:explore]

    B --> C[Lire le code]
    B --> D[Analyser]
    B --> E[Comparer les options]

    C --> F[Compréhension]
    D --> F
    E --> F

    F --> G[Changement précis]
```

### Example

We can begin with:

```text
/opsx:explore
```

then explain:

```text
Les utilisateurs disent que les modifications
de produits ne sont visibles dans la recherche
que plusieurs heures plus tard.
```

The agent can examine:

```text
SearchService
IndexUpdater
Cache
Workers
```

and discover:

```text
L'index est reconstruit une fois par nuit.
```

We can then compare:

```text
Option A
Reconstruire l'index après chaque modification.

Option B
Réduire la fréquence du batch.

Option C
Mettre à jour uniquement le document concerné.
```

At the end of the exploration, we can obtain a much more precise need:

```text
Mettre à jour l'entrée d'index
lorsqu'un produit est modifié.
```

This need can then become a change.

### Explore does not necessarily create a change

It is important to note:

```text
Explore
≠
Change
```

Exploration may lead to:

```text
aucune modification nécessaire
```

or:

```text
le problème vient de la configuration
```

or even:

```text
la fonctionnalité existe déjà.
```

This helps avoid unnecessarily creating:

```text
proposal
spec
design
tasks
code
```

for a problem that could have been solved otherwise.

## 7.5 When not to use `/opsx:explore`?

If the change is already perfectly understood:

```text
Ajouter le champ timezone
au profil utilisateur
et l'exposer dans l'API existante.
```

there is no need to perform a lengthy exploration.

We can directly use:

```text
/opsx:propose add-user-timezone
```

The OpenSpec documentation explicitly states that `explore` is optional and can be skipped when the user already precisely knows what they want to build.

We can retain:

```text
Problème mal compris
    ↓
Explore

Changement clair
    ↓
Propose
```

## 7.6 `/opsx:propose`: Transform the idea into a change

The command:

```text
/opsx:propose
```

is the main entry point of the `core` workflow.

Its purpose is to transform an intention into a **structured OpenSpec change**.

The current documentation specifies that `/opsx:propose` creates the change and produces the necessary planning artifacts in one operation, unlike the Expanded workflow `new + continue` which allows producing them step by step.

Consider:

```text
/opsx:propose add-github-authentication
```

Conceptually, the assistant will:

```text
1. créer le change ;

2. analyser le contexte ;

3. rédiger le proposal ;

4. créer les Delta Specs ;

5. créer le design ;

6. créer tasks.md ;

7. présenter le plan.
```

We can obtain:

```text
openspec/
└── changes/
    └── add-github-authentication/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            ├── authentication/
            │   └── spec.md
            └── users/
                └── spec.md
```

The documented workflow shows that the assistant relies on the OpenSpec CLI to create the change structure, understand the order of artifacts, and retrieve their instructions, then writes the planning files.

```mermaid
sequenceDiagram
    actor H as Humain
    participant A as Agent
    participant O as OpenSpec
    participant F as Fichiers

    H->>A: /opsx:propose
    A->>O: Créer le change
    O-->>A: Structure et instructions
    A->>F: proposal.md
    A->>F: specs/
    A->>F: design.md
    A->>F: tasks.md
    A-->>H: Proposition prête pour revue
```

## 7.7 The proposal must be reviewed before implementation

The existence of:

```text
proposal.md
specs/
design.md
tasks.md
```

does not mean that the change must be immediately implemented.

The produced artifacts should be considered as a **proposal to review**.

For example, the agent might have written:

```text
GitHub Authentication

Unknown GitHub identity
    ↓
Create local account automatically
```

whereas the actual need is:

```text
Unknown GitHub identity
    ↓
Reject authentication
```

If implementation begins directly, the functional error will propagate through:

```text
le modèle de données
les endpoints
le service d'authentification
les tests
l'interface
```

It is far less costly to correct:

```text
quelques lignes de Markdown
```

before the code.

We can therefore add a conceptual step:

```mermaid
graph LR
    A[Propose]
    --> B[Review artifacts]
    --> C{Correct ?}

    C -->|Non| D[Update]
    D --> B

    C -->|Oui| E[Apply]
```

The points to verify include:

```text
Le proposal correspond-il au besoin ?

Le périmètre est-il correct ?

Les Delta Specs décrivent-elles
le bon comportement ?

Les scénarios couvrent-ils les cas importants ?

Le design respecte-t-il les specs ?

Les tâches couvrent-elles le design ?
```

## 7.8 `/opsx:update`: Review the plan

The current `core` profile also includes:

```text
/opsx:update
```

The official workflow uses it when a review or implementation reveals that a planning artifact needs to evolve.

For example, we have:

```text
proposal
    ↓
GitHub OAuth

design
    ↓
stocker les access tokens
```

During the review, we decide:

```text
les access tokens ne doivent
pas être conservés.
```

We can revise the design.

Conceptually:

```text
/opsx:update
```

allows aligning the artifacts with the new decision.

The principle is:

```text
Nouvelle connaissance
    ↓
Update plan
    ↓
Continue
```

and not:

```text
Nouvelle connaissance
    ↓
Ignorer
    ↓
Continuer avec un plan faux
```

### Files remain directly editable

Using `/opsx:update` is not the only way to modify the plan.

OpenSpec artifacts remain ordinary Markdown files.

We can also modify:

```text
proposal.md
design.md
tasks.md
spec.md
```

directly.

The OpenSpec documentation states that there is no locked phase or special mode required to modify an artifact: it can be edited manually or requested to be revised by the assistant.

## 7.9 `/opsx:apply`: Implement the change

Once the artifacts have been reviewed and deemed sufficiently correct, we can use:

```text
/opsx:apply
```

This command asks the agent to begin or continue implementing the change.

The agent uses, among other things:

```text
proposal.md
specs/
design.md
tasks.md
```

as context.

The workflow documentation indicates that the assistant retrieves application instructions, reads the task status, and then works on the project files by updating the `tasks.md` checkboxes.

We can represent:

```mermaid
graph TD
    A[/opsx:apply]

    P[proposal.md] --> A
    S[specs/] --> A
    D[design.md] --> A
    T[tasks.md] --> A

    A --> C[Code]
    A --> TEST[Tests]
    A --> T2[Task progress]
```

### Example

`tasks.md`:

```markdown
# Tasks

## 1. OAuth Infrastructure

- [ ] 1.1 Add GitHub OAuth configuration
- [ ] 1.2 Implement authorization endpoint
- [ ] 1.3 Implement callback endpoint

## 2. Authentication

- [ ] 2.1 Resolve local GitHub identity
- [ ] 2.2 Create application session
- [ ] 2.3 Reject unknown identities

## 3. Tests

- [ ] 3.1 Test successful authentication
- [ ] 3.2 Test unknown identity
- [ ] 3.3 Test invalid OAuth state
```

After part of the work:

```markdown
# Tasks

## 1. OAuth Infrastructure

- [x] 1.1 Add GitHub OAuth configuration
- [x] 1.2 Implement authorization endpoint
- [x] 1.3 Implement callback endpoint

## 2. Authentication

- [x] 2.1 Resolve local GitHub identity
- [ ] 2.2 Create application session
- [ ] 2.3 Reject unknown identities

## 3. Tests

- [ ] 3.1 Test successful authentication
- [ ] 3.2 Test unknown identity
- [ ] 3.3 Test invalid OAuth state
```

The progress status is preserved in the project.

## 7.10 `/opsx:apply` can resume an existing change

An important property is that:

```text
apply
```

does not necessarily mean:

```text
tout réaliser en une seule fois.
```

We can interrupt the work and then use:

```text
/opsx:apply add-github-auth
```

again.

The agent can read:

```text
les tâches terminées
```

and:

```text
les tâches restantes.
```

In the documented parallel change workflows by OpenSpec, a change can thus be interrupted and resumed later on the still-open tasks.

```mermaid
graph LR
    A[Apply session 1]
    --> B[tasks.md]

    B --> C[Pause]

    C --> D[Apply session 2]
    D --> B
```

This property is particularly interesting with AI agents.

Resumption depends less on:

```text
la mémoire de la conversation précédente
```

and more on:

```text
l'état persistant du projet.
```

## 7.11 Discovery during `/opsx:apply`

Implementation is not just a mechanical execution phase.

It often produces new information.

Consider:

```text
Design :
ajouter github_user_id
dans la table users.
```

During migration, we discover:

```text
Un utilisateur peut avoir
plusieurs identités externes.
```

We can then consider that a table:

```text
external_identities
```

is more suitable.

The workflow should not be:

```text
Le design disait users.github_user_id
    ↓
donc nous devons absolument
faire users.github_user_id.
```

but:

```text
Nouvelle information
    ↓
réévaluer le design
    ↓
mettre à jour les artefacts
    ↓
continuer l'implémentation.
```

```mermaid
graph TD
    A[Apply]
    --> B[Discovery]

    B --> C{Affecte le plan ?}

    C -->|Non| A

    C -->|Oui| D[Update]
    D --> A
```

This is precisely one of the differences between an **iterative** approach and a cascade-type approach.

## 7.12 When to modify the spec during implementation?

Two cases must be distinguished.

### Code does not match the spec

```text
Spec :
unknown GitHub identity
→ authentication rejected

Code :
unknown GitHub identity
→ account created
```

If the spec still represents the correct need:

```text
corriger le code.
```

### The understanding of the need has evolved

```text
Ancienne spec :
unknown GitHub identity
→ account created

Nouvelle décision :
unknown GitHub identity
→ authentication rejected
```

In this case:

```text
modifier la spec
+
modifier le code.
```

The OpenSpec documentation recommends reconciling code and artifacts before archiving: if the code represents the correct decision, update the delta; if the spec remains correct, continue implementation until the code is compliant.

## 7.13 `/opsx:verify`: verify implementation

The Expanded workflow provides:

```text
/opsx:verify
```

This command is used to compare implementation against change artifacts before archiving.

It currently belongs to the additional commands that can be enabled in the Expanded profile.

The principle is:

```text
Spec
+
Design
+
Tasks
+
Code
+
Tests
    ↓
Verification
```

We can represent:

```mermaid
graph TD
    V[/opsx:verify]

    S[Specs] --> V
    D[Design] --> V
    T[Tasks] --> V
    C[Code] --> V
    TEST[Tests] --> V

    V --> R[Verification report]
```

The goal is not only to verify:

```text
Est-ce que le code compile ?
```

or:

```text
Est-ce que les tests passent ?
```

but also:

```text
Est-ce que l'implémentation
correspond réellement
au comportement spécifié ?
```

The workflow documentation recommends using `verify` in the finalization flow when available, before archiving.

## 7.14 Successful tests do not necessarily mean spec compliance

Imagine:

```text
Requirement :
Un compte GitHub inconnu
doit être rejeté.
```

The developer implements:

```text
Créer automatiquement
un nouvel utilisateur.
```

Then writes tests matching their own code.

Result:

```text
Tests
    ↓
PASS
```

But:

```text
Spec
    ↓
FAIL
```

We can represent:

```mermaid
graph TD
    A[Code]
    --> B[Tests]

    B --> C{Tests pass ?}

    C -->|Oui| D{Spec respectée ?}

    D -->|Non| E[Implémentation incorrecte]
    D -->|Oui| F[Conforme]
```

Compliance verification cannot therefore be fully replaced by:

```text
pytest
npm test
go test
```

even though these tools remain essential.

## 7.15 Verify completeness

A verification can also search for uncompleted tasks.

Consider:

```markdown
- [x] Implement GitHub callback
- [x] Create user lookup
- [ ] Reject disabled local accounts
- [x] Add successful authentication test
```

We have:

```text
3 / 4
```

The feature may function in the happy path while remaining incomplete.

OpenSpec precisely tracks the status of these tasks in `tasks.md`, and archiving can alert when some remain unchecked.

## 7.16 `/opsx:sync`: integrate Delta Specs

We have studied `sync` in the previous chapter.

The command:

```text
/opsx:sync
```

integrates a change's Delta Specs into:

```text
openspec/specs/
```

without immediately archiving the change.

The current documentation specifies that the change remains active after synchronization, and in most short workflows, it's unnecessary to manually call `sync` as archiving will propose to do so if needed.

We can represent:

```mermaid
graph LR
    A[Current Specs]
    B[Delta Specs]

    A --> C[/opsx:sync]
    B --> C

    C --> D[Updated Specs]

    B --> E[Change remains active]
```

### Before

```text
openspec/specs/
    ↓
Spec N

openspec/changes/change/specs/
    ↓
Delta
```

### After

```text
openspec/specs/
    ↓
Spec N+1

openspec/changes/change/
    ↓
toujours présent
```

## 7.17 Why synchronize before archiving?

Most small changes can wait for archiving.

But an explicit `sync` can be useful when a change is long.

For example:

```text
Change A
    ↓
Ajoute le nouveau modèle de permissions
```

The change is not yet complete, but another change:

```text
Change B
    ↓
Ajoute une nouvelle fonctionnalité
basée sur ces permissions
```

needs to know the new specs.

We can then:

```text
Change A Delta
    ↓
Sync
    ↓
Main Specs mises à jour
    ↓
Change B peut partir
de cette nouvelle base.
```

```mermaid
graph TD
    A[Change A]
    --> S[Sync]

    S --> M[Main Specs]

    M --> B[Change B]
```

The OpenSpec documentation specifically cites long changes or the need to make the new base available before archiving as situations where manual synchronization may be useful.

## 7.18 `/opsx:archive`: complete the change

When:

```text
l'implémentation est terminée
```

and:

```text
les artefacts correspondent
au comportement réellement livré,
```

we can archive the change.

The command is:

```text
/opsx:archive
```

Archiving:

- checks the state of artifacts;
- examines the state of tasks;
- alerts if tasks are incomplete;
- proposes to synchronize Delta Specs if necessary;
- moves the change to the archive directory;
- preserves artifacts for history.

The directory:

```text
openspec/changes/add-github-auth/
```

can become:

```text
openspec/changes/archive/
└── 2026-08-13-add-github-auth/
```

The current documentation uses this dated structure for archiving.

```mermaid
graph TD
    A[Active Change]

    A --> B[/opsx:archive]

    B --> C{Delta synced ?}

    C -->|Non| D[Offer sync]
    C -->|Oui| E[Archive]

    D --> E

    E --> F[Updated Main Specs]
    E --> G[Archived Change]
```

## 7.19 Archiving does not delete history

Archiving does not mean:

```text
rm -rf change
```

On the contrary, artifacts are preserved.

For example:

```text
changes/archive/
└── 2026-08-13-add-github-auth/
    ├── proposal.md
    ├── design.md
    ├── tasks.md
    └── specs/
        └── authentication/
            └── spec.md
```

We can therefore later retrieve:

```text
Pourquoi GitHub OAuth
a-t-il été ajouté ?
```

in:

```text
proposal.md
```

```text
Quel comportement
avait-il modifié ?
```

in:

```text
Delta Specs
```

```text
Pourquoi avons-nous choisi
cette architecture ?
```

in:

```text
design.md
```

```text
Quel travail avait été prévu ?
```

in:

```text
tasks.md
```

OpenSpec specifically presents this preservation as an actionable history and an audit trail for the change.

## 7.20 Archive and incomplete tasks

It is possible that at the time of archiving:

```markdown
- [x] Implement callback
- [x] Add tests
- [ ] Update developer documentation
```

OpenSpec can report:

```text
1 tâche incomplète.
```

The current documentation states that archiving warns about incomplete tasks but does not necessarily block the operation automatically.

This distinction is interesting.

The tool can detect:

```text
task non cochée
```

but it does not necessarily know whether:

```text
la tâche n'est plus pertinente
```

or:

```text
elle a réellement été oubliée.
```

The final decision may require human judgment.

## 7.21 The minimal workflow

For a small change that is fully understood:

```text
Ajouter un champ middle_name
au profil.
```

a simple workflow may suffice:

```text
/opsx:propose add-middle-name
        ↓
Review
        ↓
/opsx:apply
        ↓
/opsx:archive
```

```mermaid
graph LR
    A[Propose]
    --> B[Review]
    --> C[Apply]
    --> D[Archive]
```

This workflow allows preserving the essentials:

```text
intention
+
spec
+
design si nécessaire
+
tasks
+
implementation
+
historique
```

without adding excessive ceremony.

## 7.22 Workflow with exploration

For a change that is not fully understood:

```text
La recherche devient lente
sur les gros catalogues.
```

we can use:

```text
/opsx:explore
        ↓
/opsx:propose
        ↓
Review
        ↓
/opsx:apply
        ↓
/opsx:archive
```

```mermaid
graph LR
    A[Problem]
    --> B[Explore]
    --> C[Concrete Change]
    --> D[Propose]
    --> E[Apply]
    --> F[Archive]
```

This is particularly suitable:

```text
au debugging
aux problèmes de performance
aux décisions architecturales
aux besoins mal définis.
```

OpenSpec specifically recommends `explore` when the problem is still unclear or multiple options need to be examined.

## 7.23 Workflow with verification

When the Expanded profile is available, we can use:

```text
/opsx:propose
        ↓
/opsx:apply
        ↓
/opsx:verify
        ↓
/opsx:archive
```

The current documentation presents:

```text
apply → verify → archive
```

as the recommended finalization path in the Expanded workflow.

```mermaid
graph LR
    A[Apply]
    --> B[Verify]
    --> C{Conforme ?}

    C -->|Non| A
    C -->|Oui| D[Archive]
```

This adds an explicit loop:

```text
Implémenter
    ↓
Vérifier
    ↓
Corriger
    ↓
Vérifier
```

before making the change part of the project's history.

## 7.24 The Expanded workflow: `/opsx:new`

The Expanded profile provides:

```text
/opsx:new
```

Unlike:

```text
/opsx:propose
```

which generates the change and its main artifacts in one operation, `new` primarily creates the skeleton of a change to allow for a more progressive construction.

We can represent:

```text
/opsx:propose
    ↓
Change + planning artifacts
```

versus:

```text
/opsx:new
    ↓
Empty change scaffold
```

The second is interesting when we want to precisely control the generation of each artifact.

## 7.25 `/opsx:continue`

After:

```text
/opsx:new
```

we can use:

```text
/opsx:continue
```

to gradually build the artifacts enabled by the workflow's dependencies.

A documented example is:

```text
/opsx:new
    ↓
proposal possible

/opsx:continue
    ↓
proposal

/opsx:continue
    ↓
specs

/opsx:continue
    ↓
design

...
```

```mermaid
graph LR
    A[New]
    --> B[Continue]
    --> C[Proposal]
    --> D[Continue]
    --> E[Specs]
    --> F[Continue]
    --> G[Design]
```

This approach is particularly suitable when:

```text
nous voulons valider
chaque artefact
avant de produire le suivant.
```

## 7.26 `/opsx:ff`: fast-forward

Conversely, the Expanded workflow provides:

```text
/opsx:ff
```

to quickly generate all necessary planning artifacts when a change is already sufficiently clear.

The documentation presents a workflow:

```text
/opsx:new
    ↓
/opsx:ff
    ↓
/opsx:apply
```

in which `ff` constructs, among other things:

```text
proposal.md
specs/
design.md
tasks.md
```

in one operation.

We therefore have three levels of control.

### Very simple

```text
/opsx:propose
```

### Detailed

```text
/opsx:new
/opsx:continue
/opsx:continue
/opsx:continue
...
```

### Separate but fast creation

```text
/opsx:new
/opsx:ff
```

We can summarize:

| Command | Usage |
|---------|-------|
| `propose` | Create a planned change directly |
| `new` | Create only the change skeleton |
| `continue` | Gradually build the artifacts |
| `ff` | Quickly build all necessary artifacts |

This distinction corresponds to the currently documented workflow.

## 7.27 `/opsx:bulk-archive`

In a project where multiple changes are developed in parallel, we may have:

```text
add-github-auth
fix-login-redirect
add-user-avatar
update-search-index
```

Several may be completed at the same time.

The Expanded workflow provides:

```text
/opsx:bulk-archive
```

to handle multiple completed changes.

The current documentation states that this command can identify conflicts when multiple changes affect the same specs and archive them in a consistent order after verification.

```mermaid
graph TD
    A[Completed Change A]
    B[Completed Change B]
    C[Completed Change C]

    A --> D[Bulk Archive]
    B --> D
    C --> D

    D --> E[Conflict Detection]
    E --> F[Archive]
```

This feature becomes interesting in:

```text
les équipes
les projets avec plusieurs agents
les développements parallèles
les périodes de forte activité.
```

## 7.28 `/opsx:onboard`

The Expanded profile also contains:

```text
/opsx:onboard
```

The documentation describes it as a guided workflow using the project's actual code to demonstrate a complete OpenSpec cycle, from analysis to archiving.

It can notably:

```text
analyser le code
identifier une petite amélioration
créer un change
produire les artefacts
implémenter
vérifier
archiver
```

It is therefore essentially a pedagogical onboarding mechanism.

## 7.29 Activating the Expanded workflow

The current documentation states that the full set of commands can be selected with:

```bash
openspec config profile
```

and then applied to the project with:

```bash
openspec update
```

We can summarize:

```text
Configuration globale du profil
        ↓
openspec config profile
        ↓
Régénération de l'intégration
        ↓
openspec update
```

This can add additional commands supported by the selected agent.

## 7.30 OPSX and CLI OpenSpec Commands

It is important to distinguish between two families of commands.

### Agent Commands

For example:

```text
/opsx:propose
/opsx:apply
/opsx:archive
```

They are used in the AI assistant interface.

### Terminal Commands

For example:

```bash
openspec init
openspec list
openspec show
openspec validate
openspec archive
```

They are executed in the shell.

The CLI documentation explicitly states that `openspec` commands complement the OPSX slash commands used with AI assistants.

```mermaid
graph TD
    H[Humain]

    H --> T[Terminal]
    H --> A[Agent IA]

    T --> CLI[openspec ...]
    A --> OPSX[/opsx:...]

    CLI --> P[OpenSpec Project]
    OPSX --> P
```

## 7.31 The Role of the CLI in the Agent Workflow

Even when the user types:

```text
/opsx:propose
```

the OPSX workflow can use the deterministic capabilities of the CLI in the background to:

```text
créer un change
obtenir son statut
obtenir les instructions
identifier les templates
```

The official documentation describes the architecture as a collaboration where the assistant drives the work while the CLI provides scaffolding, status, and artifact instructions.

We can represent:

```mermaid
graph LR
    H[Humain]
    --> A[Agent]

    A --> C[OpenSpec CLI]
    C --> F[Filesystem]

    A --> F
```

The agent brings:

```text
compréhension
raisonnement
rédaction
implémentation
```

The CLI brings more:

```text
structure
état
validation
instructions déterministes.
```

## 7.32 Workflow and Git

OpenSpec does not replace the Git workflow.

The two can work together.

For example:

```text
git checkout -b feature/github-auth
```

then:

```text
/opsx:propose add-github-auth
```

The repository can then contain:

```text
src/
tests/
openspec/changes/add-github-auth/
```

After implementation:

```text
Git diff
    ↓
évolution du code

OpenSpec Delta
    ↓
évolution du comportement
```

We can therefore have:

```mermaid
graph TD
    C[Change]

    C --> G[Git]
    C --> O[OpenSpec]

    G --> G1[Code diff]
    O --> O1[Spec delta]
```

A Pull Request can then allow simultaneous review of:

```text
le proposal
les specs
le design
les tâches
le code
les tests.
```

## 7.33 Workflow for a Bug

Take the bug:

```text
Après authentification,
l'utilisateur est parfois
redirigé vers /login.
```

We can follow:

```text
/opsx:explore
```

to identify the cause.

Then:

```text
/opsx:propose fix-login-redirect
```

The spec can contain:

```markdown
### Requirement: Successful Authentication Redirect

The system SHALL redirect
a successfully authenticated user
to the application dashboard.

#### Scenario: Successful authentication

- GIVEN a logged-out registered user
- WHEN the user authenticates successfully
- THEN the user SHALL be redirected to the dashboard
- AND SHALL NOT be redirected back to the login page
```

Then:

```text
/opsx:apply
```

The agent:

```text
corrige le code
+
ajoute le test de régression.
```

Then:

```text
/opsx:verify
```

if available.

Finally:

```text
/opsx:archive
```

We obtain:

```mermaid
graph LR
    A[Bug]
    --> B[Explore]
    --> C[Regression Spec]
    --> D[Apply]
    --> E[Test]
    --> F[Archive]
```

## 7.34 Workflow for a New Feature

Take:

```text
Ajouter GitHub OAuth.
```

We already understand the need sufficiently.

We can do:

```text
/opsx:propose add-github-auth
```

Then review:

```text
proposal
specs
design
tasks
```

Then:

```text
/opsx:apply
```

The agent implements.

Then:

```text
/opsx:verify
```

if the Expanded workflow is enabled.

Finally:

```text
/opsx:archive
```

The archive can then propose:

```text
Sync delta specs?
```

and integrate the new Requirements into:

```text
openspec/specs/
```

before moving the change into history.

## 7.35 Workflow for a Refactoring

Take:

```text
Remplacer le stockage
des sessions Redis
par PostgreSQL.
```

The external behavior must remain the same.

In this case, Delta Specs can be:

```text
absentes
```

or very limited if no observable behavior changes.

The proposal explains:

```text
Pourquoi effectuer le refactoring ?
```

The design explains:

```text
Comment remplacer Redis ?
```

The tasks detail:

```text
migration
adaptation du repository
tests
déploiement.
```

The workflow becomes:

```text
Propose
    ↓
Design
    ↓
Tasks
    ↓
Apply
    ↓
Verify
    ↓
Archive
```

This example shows that:

```text
Change OpenSpec
```

does not necessarily mean:

```text
nouveau Requirement.
```

A change can primarily concern the design while maintaining the same behavioral contract.

## 7.36 Workflow for a Long-Term Change

Take a project spanning several weeks:

```text
Migration vers un nouveau système
d'autorisation.
```

During development:

```text
les specs évoluent
le design évolue
les tâches évoluent.
```

We can use:

```text
Explore
    ↓
Propose
    ↓
Apply
    ↓
Update
    ↓
Apply
    ↓
Sync
    ↓
Apply
    ↓
Verify
    ↓
Archive
```

```mermaid
graph TD
    A[Explore]
    --> B[Propose]
    --> C[Apply]

    C --> D[Update]
    D --> C

    C --> E[Sync]
    E --> C

    C --> F[Verify]
    F --> G[Archive]
```

In this type of change, `sync` can be useful before archiving to make the new specs available as a base for other changes.

## 7.37 Workflow with Multiple Parallel Changes

OpenSpec can simultaneously maintain:

```text
changes/
├── add-github-auth/
├── fix-payment-timeout/
├── add-user-avatar/
└── improve-search/
```

We can work on:

```text
add-github-auth
```

then interrupt this work to fix:

```text
fix-payment-timeout.
```

The OpenSpec documentation explicitly provides examples of parallel changes and resuming a previous change from its remaining tasks.

```mermaid
graph TD
    A[Change A]
    --> A1[Apply]

    A1 --> B[Urgent Change B]

    B --> B1[Apply]
    B1 --> B2[Archive]

    B2 --> A2[Resume Change A]
```

This is particularly interesting when:

```text
plusieurs agents
```

or:

```text
plusieurs développeurs
```

are working on the same repository.

## 7.38 Anti-pattern: Proposing and Applying Without Review

Bad workflow:

```text
/opsx:propose
/opsx:apply
```

without even examining the generated artifacts.

This is almost equivalent to:

```text
Prompt
    ↓
Agent
    ↓
Code
```

with just a few additional Markdown files.

The benefit of Spec-Driven Development largely disappears.

A better approach is:

```text
Propose
    ↓
Review
    ↓
Correct
    ↓
Apply
```

The key point is:

```text
La spec doit servir
de point de décision humain,
pas uniquement de fichier
généré automatiquement.
```

## 7.39 Anti-pattern: Treating the workflow as Waterfall

Another anti-pattern would be:

```text
Proposal approuvé
    ↓
INTERDIT DE TOUCHER

Specs approuvées
    ↓
INTERDIT DE TOUCHER

Design approuvé
    ↓
INTERDIT DE TOUCHER
```

then discovering during implementation:

```text
une hypothèse fausse
```

but continuing anyway.

This approach contradicts the current OPSX philosophy, which emphasizes the fluid nature of actions and the ability to update artifacts as learning occurs during development.

## 7.40 Anti-pattern: Archiving too early

Bad:

```text
tasks.md

[x] Backend
[ ] Tests
[ ] Migration
[ ] Documentation
```

then:

```text
/opsx:archive
```

The tool can warn about incomplete tasks, but the fact that an operation is possible does not mean it is relevant.

Before archiving, we should ideally ask ourselves:

```text
Le changement est-il réellement terminé ?

Les specs représentent-elles
le comportement livré ?

Les tâches importantes sont-elles terminées ?

Les tests ont-ils été exécutés ?

Le design correspond-il encore
à l'implémentation ?

Les Delta Specs doivent-elles être synchronisées ?
```

## 7.41 Anti-pattern: Forgetting to update the spec

Consider:

```text
Spec :
session timeout = 30 min
```

During implementation, the team decides:

```text
session timeout = 20 min.
```

The code uses:

```text
20 min
```

but the spec remains:

```text
30 min.
```

Then the change is archived.

We then create:

```text
source de vérité
≠
réalité.
```

This is exactly the situation that the Spec-Driven workflow aims to avoid.

Before archiving:

```text
Spec
≈
Code
≈
Tests
```

must be checked.

## 7.42 Anti-pattern: Synchronizing without understanding the delta

Synchronization modifies:

```text
openspec/specs/
```

that is, the source of truth for the project.

It should therefore not be treated as:

```text
une simple opération cosmétique.
```

Before `/opsx:sync`, we must verify:

```text
ADDED est réellement nouveau ?

MODIFIED représente-t-il
l'état futur complet ?

REMOVED doit-il réellement disparaître ?

RENAMED cible-t-il le bon Requirement ?
```

The previous chapter showed that applying a wrong delta can produce an inconsistent main spec.

## 7.43 Anti-pattern: Creating a new change for every small revision

Suppose:

```text
Change :
add-github-auth
```

During implementation:

```text
Nous décidons de ne pas stocker
les access tokens.
```

It is generally not necessary to create:

```text
change:
do-not-store-github-token
```

if this decision still belongs to the same objective.

We should instead:

```text
update design
+
update tasks
```

The current OPSX philosophy recommends updating the change as long as the objective remains the same and creating a new change when the work becomes truly a new intention.

We can summarize:

```text
Même objectif
    ↓
Update

Nouvel objectif
    ↓
New Change
```

## 7.44 A workflow is not necessarily identical for all changes

A trivial change:

```text
correction d'un libellé
```

does not require the same process as a:

```text
migration du système d'authentification.
```

We can have:

### Simple Change

```text
Propose
Apply
Archive
```

### Uncertain Need

```text
Explore
Propose
Apply
Archive
```

### Critical Change

```text
Explore
Propose
Review
Update
Apply
Verify
Sync
Archive
```

### Highly Controlled Workflow

```text
New
Continue
Continue
Continue
Apply
Verify
Archive
```

The OpenSpec philosophy specifically favors adapting the ceremony level to the need rather than imposing a single process on all modifications.

## 7.45 Who decides at each step?

Even when the agent performs most of the work, humans retain several essential responsibilities.

### Explore

```text
Agent
    ↓
analyse

Humain
    ↓
choisit le problème à poursuivre
```

### Propose

```text
Agent
    ↓
rédige

Humain
    ↓
valide le besoin
```

### Design

```text
Agent
    ↓
propose des solutions

Humain
    ↓
arbitre les choix importants
```

### Apply

```text
Agent
    ↓
implémente

Humain
    ↓
supervise et revoit
```

### Verify

```text
Agent
    ↓
cherche les écarts

Humain
    ↓
décide quoi corriger
```

### Archive

```text
Agent
    ↓
finalise

Humain
    ↓
accepte le changement
comme terminé
```

We can represent:

```mermaid
graph TD
    H[Humain]
    A[Agent]

    H --> E[Intent]
    A --> X[Explore]

    H --> P[Approve Plan]
    A --> P2[Draft Plan]

    H --> D[Approve Decisions]
    A --> D2[Propose Design]

    A --> I[Implement]
    H --> R[Review]

    A --> V[Verify]
    H --> F[Finalize]
```

OpenSpec therefore does not remove humans from the workflow.

It instead aims to structure collaboration between:

```text
intention humaine
```

and:

```text
capacité d'exécution de l'agent.
```

## 7.46 Complete workflow example

Consider:

```text
Ajouter GitHub OAuth
à une application existante.
```

### Step 1 — Exploration

If necessary:

```text
/opsx:explore
```

We check:

```text
le système actuel d'authentification
les sessions
le modèle User
les contraintes de sécurité
```

Result:

```text
GitHub sera un mécanisme
d'authentification supplémentaire.
```

### Step 2 — Proposal

```text
/opsx:propose add-github-auth
```

Creation:

```text
changes/add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
```

### Step 3 — Review

We check in particular:

```text
Unknown GitHub identity
    ↓
Rejected

Password authentication
    ↓
Preserved

Access token
    ↓
Not persisted
```

### Step 4 — Optional Correction

```text
/opsx:update
```

or direct editing of files.

### Step 5 — Implementation

```text
/opsx:apply
```

The agent progressively performs:

```text
OAuth config
callback
identity association
session creation
error cases
tests
```

### Step 6 — Verification

If available:

```text
/opsx:verify
```

We compare:

```text
specs
design
tasks
tests
code.
```

### Step 7 — Synchronization

Optionally:

```text
/opsx:sync
```

otherwise wait for archiving.

### Step 8 — Archiving

```text
/opsx:archive
```

The change becomes:

```text
changes/archive/
└── 2026-08-13-add-github-auth/
```

and:

```text
openspec/specs/authentication/spec.md
```

now contains the accepted GitHub behavior.

We can represent the entire cycle:

```mermaid
graph TD
    A[Besoin]
    --> B[Explore]
    --> C[Propose]

    C --> D[Review]
    D --> E[Update]
    E --> D

    D --> F[Apply]

    F --> G{Découverte ?}
    G -->|Oui| E
    G -->|Non| H[Verify]

    H --> I{Conforme ?}
    I -->|Non| F
    I -->|Oui| J[Sync]

    J --> K[Archive]

    K --> L[Updated Specs]
    K --> M[Historical Change]
```

## 7.47 The cycle viewed as a machine transforming intention into code

We can also represent the workflow in a more abstract form.

```text
INTENTION
    ↓
EXPLORE
    ↓
UNDERSTANDING
    ↓
PROPOSE
    ↓
PLAN
    ↓
APPLY
    ↓
IMPLEMENTATION
    ↓
VERIFY
    ↓
CONFIDENCE
    ↓
SYNC
    ↓
NEW SPEC STATE
    ↓
ARCHIVE
    ↓
HISTORY
```

```mermaid
graph LR
    A[Intent]
    --> B[Understanding]
    --> C[Specification]
    --> D[Design]
    --> E[Tasks]
    --> F[Code]
    --> G[Verification]
    --> H[Truth]
    --> I[History]
```

Each step reduces a different type of uncertainty.

```text
Explore
    ↓
Que se passe-t-il ?

Propose
    ↓
Que voulons-nous ?

Spec
    ↓
Quel comportement ?

Design
    ↓
Comment ?

Tasks
    ↓
Quel travail ?

Apply
    ↓
Réalisation

Verify
    ↓
Est-ce conforme ?

Sync
    ↓
Quel est maintenant
le comportement officiel ?

Archive
    ↓
Pourquoi en sommes-nous arrivés là ?
```

## 7.48 Summary of main commands

|Command|Purpose|
|---|---|
|`/opsx:explore`|Understand a problem before creating a change|
|`/opsx:propose`|Create and plan a change|
|`/opsx:update`|Review plan artifacts|
|`/opsx:apply`|Implement or continue tasks|
|`/opsx:sync`|Merge Delta Specs into main specs|
|`/opsx:archive`|Finalize and archive the change|

The Expanded profile also provides:

|Command|Purpose|
|---|---|
|`/opsx:new`|Create the skeleton of a change|
|`/opsx:continue`|Gradually build artifacts|
|`/opsx:ff`|Quickly generate all necessary artifacts|
|`/opsx:verify`|Verify implementation against the plan|
|`/opsx:bulk-archive`|Archive multiple changes|
|`/opsx:onboard`|Discover OpenSpec with a guided workflow|

This distribution corresponds to the current documentation of OpenSpec profiles and workflows.

## 7.49 Summary of possible workflows

### Minimal workflow

```text
PROPOSE
   ↓
APPLY
   ↓
ARCHIVE
```

### Workflow with exploration

```text
EXPLORE
   ↓
PROPOSE
   ↓
APPLY
   ↓
ARCHIVE
```

### Controlled workflow

```text
EXPLORE
   ↓
PROPOSE
   ↓
REVIEW
   ↓
UPDATE
   ↓
APPLY
   ↓
VERIFY
   ↓
SYNC
   ↓
ARCHIVE
```

### Progressive Expanded workflow

```text
EXPLORE
   ↓
NEW
   ↓
CONTINUE
   ↓
CONTINUE
   ↓
CONTINUE
   ↓
APPLY
   ↓
VERIFY
   ↓
ARCHIVE
```

### Rapid Expanded workflow

```text
NEW
   ↓
FF
   ↓
APPLY
   ↓
VERIFY
   ↓
ARCHIVE
```

The choice depends on:

```text
de la complexité
du risque
de la compréhension du besoin
de la durée du changement
du niveau de contrôle souhaité.
```

## Conclusion

The OpenSpec workflow allows gradually transforming an idea into a documented software evolution.

The main path can be summarized as:

```text
Problème
    ↓
Explore
    ↓
Changement
    ↓
Propose
    ↓
Artefacts
    ↓
Review
    ↓
Apply
    ↓
Code
    ↓
Verify
    ↓
Sync
    ↓
Nouvelle source de vérité
    ↓
Archive
```

But the essential property of the workflow is not its order.

It lies in its **iterative** nature.

```mermaid
graph TD
    A[Plan]
    --> B[Implementation]
    --> C[Learning]
    --> D[Update Plan]
    --> B
```

Therefore, OpenSpec does not consider:

```text
proposal
specs
design
tasks
```

as fixed documents produced before implementation.

They constitute a living representation of:

```text
ce que nous avons compris
+
ce que nous avons décidé
+
ce que nous voulons construire.
```

We can finally summarize the workflow as:

```text
EXPLORE
    ↓
Comprendre

PROPOSE
    ↓
Définir

UPDATE
    ↓
Affiner

APPLY
    ↓
Construire

VERIFY
    ↓
Contrôler

SYNC
    ↓
Mettre à jour la vérité

ARCHIVE
    ↓
Conserver l'histoire
```

The developer's role therefore evolves from a simple code author to an actor who:

```text
définit
arbitre
spécifie
supervise
vérifie
```

while the agent can take on an increasing share of:

```text
l'analyse
la rédaction
la planification
l'implémentation
la vérification.
```

In the next chapter, we will study in more detail **the Core and Expanded workflows of OpenSpec**, their configuration, as well as the commands `new`, `continue`, `ff`, `verify`, `bulk-archive`, and `onboard` to choose the appropriate level of control for each type of project.

---

# 8. Core and Expanded Workflows

In the previous chapter, we studied OpenSpec's general workflow:

```text
EXPLORE
    ↓
PROPOSE
    ↓
APPLY
    ↓
VERIFY
    ↓
SYNC
    ↓
ARCHIVE
```

We also saw that OpenSpec does not necessarily provide all its commands in every installation.

OpenSpec uses the concept of **profile**, or workflow profile, for this purpose.

A profile determines which commands or skills OpenSpec installs for the AI agents used in the project.

The current documentation defines the **`core` profile as the default profile**. It contains:

```text
propose
explore
apply
update
sync
archive
```

Additional commands can then be activated:

```text
new
continue
ff
verify
bulk-archive
onboard
```

These commands constitute what the documentation generally refers to as **expanded workflows**. They are activated by selecting custom workflows with `openspec config profile`, then propagated to the project with `openspec update`.

We can represent:

```mermaid
graph TD
    O[OpenSpec Workflows]

    O --> C[Core]
    O --> E[Expanded workflows]

    C --> C1[explore]
    C --> C2[propose]
    C --> C3[apply]
    C --> C4[update]
    C --> C5[sync]
    C --> C6[archive]

    E --> E1[new]
    E --> E2[continue]
    E --> E3[ff]
    E --> E4[verify]
    E --> E5[bulk-archive]
    E --> E6[onboard]
```

However, we need to clarify some terminology.

In the current version of OpenSpec, `core` is indeed a **predefined profile**. The term "Expanded" mainly refers to the set of additional workflows that can be selected. The current CLI also allows selecting workflows in a customized manner with `openspec config profile`.

In this course, we will continue to refer to:

```text
Core workflow
```

and:

```text
Expanded workflow
```

to simply distinguish:

```text
workflow simple
```

from:

```text
workflow à contrôle fin.
```

## 8.1 Why multiple workflow levels?

Not all software changes have the same complexity.

Consider a first modification:

```text
Ajouter une propriété timezone
au profil utilisateur.
```

The need is relatively clear.

A simple workflow may be sufficient:

```text
/opsx:propose
      ↓
/opsx:apply
      ↓
/opsx:archive
```

Now let's consider:

```text
Remplacer complètement
le système d'autorisation
de l'application.
```

The change may involve:

```text
plusieurs capabilities
plusieurs développeurs
plusieurs agents
une migration
des contraintes de sécurité
des choix architecturaux
plusieurs semaines de travail
```

In this case, we may wish to control separately:

```text
la création du change
la création du proposal
la création des specs
la création du design
la création des tasks
la vérification
l'archivage de plusieurs changes
```

We can then use the Expanded workflow.

```mermaid
graph LR
    A[Changement simple]
    --> B[Core]

    C[Changement complexe]
    --> D[Expanded]

    B --> E[Peu de commandes]
    D --> F[Contrôle fin]
```

The choice of workflow primarily depends on:

```text
De quel niveau de contrôle
avons-nous besoin ?
```

and not on:

```text
Quel workflow est le meilleur ?
```

The `core` profile represents the recommended path for most use cases, while the Expanded commands provide finer control over artifact creation, verification, and management of parallel changes.

## 8.2 The Core Profile

The `core` profile is the default profile used during a new installation.

It currently contains:

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:update
/opsx:sync
/opsx:archive
```

We can represent the main workflow:

```mermaid
graph LR
    E[Explore]
    --> P[Propose]
    --> A[Apply]
    --> S[Sync]
    --> R[Archive]

    P -. correction .-> U[Update]
    A -. correction .-> U
    U --> A
```

The minimal path can even be:

```text
PROPOSE
   ↓
APPLY
   ↓
ARCHIVE
```

because:

```text
EXPLORE
```

is optional, and:

```text
SYNC
```

can generally be performed at the time of archiving.

### Why is `core` the default workflow?

The goal is to enable Spec-Driven Development without turning every modification into a complex process.

A request:

```text
Ajouter le dark mode.
```

can become:

```text
/opsx:propose add-dark-mode
```

then the agent produces:

```text
proposal.md
specs/
design.md
tasks.md
```

Next:

```text
/opsx:apply
```

performs the tasks.

Finally:

```text
/opsx:archive
```

completes the change.

The main workflow can therefore be learned quickly:

```text
THINK
    ↓
PLAN
    ↓
BUILD
    ↓
CLOSE
```

or:

```text
explore
propose
apply
archive
```

Current documentation describes `/opsx:propose` as the **default quick path**: this command creates the change and directly generates the necessary artifacts for planning.

## 8.3 Core Profile Commands

### `/opsx:explore`

```text
/opsx:explore
```

allows analyzing a problem before creating a change.

It is suitable when:

```text
le besoin est incertain
la cause d'un bug est inconnue
plusieurs architectures sont possibles
un problème de performance doit être analysé
```

It does not immediately create a change.

```mermaid
graph TD
    P[Problème]
    --> E[Explore]

    E --> A[Analyse]
    E --> B[Lecture du code]
    E --> C[Alternatives]

    A --> D[Compréhension]
    B --> D
    C --> D

    D --> F[Propose]
```

`explore` is currently part of the `core` profile.

### `/opsx:propose`

```text
/opsx:propose
```

is the main command to start a change using the Core workflow.

Conceptually, it performs:

```text
CREATE CHANGE
      +
CREATE PROPOSAL
      +
CREATE SPECS
      +
CREATE DESIGN
      +
CREATE TASKS
```

Current documentation states that `propose` creates the change and generates the necessary artifacts before implementation.

We can therefore represent:

```mermaid
graph TD
    P[/opsx:propose]

    P --> C[Change]
    C --> PR[proposal.md]
    C --> S[specs/]
    C --> D[design.md]
    C --> T[tasks.md]
```

This command prioritizes:

```text
la rapidité
```

over:

```text
la validation étape par étape.
```

### `/opsx:apply`

```text
/opsx:apply
```

implements the tasks defined in the change.

The agent uses:

```text
proposal
specs
design
tasks
code existant
```

and progressively updates:

```text
tasks.md
```

The command can also resume a change that has already been started.

### `/opsx:update`

```text
/opsx:update
```

allows revising planning artifacts when a decision evolves.

For example:

```text
Design initial
    ↓
Stocker le token GitHub
```

becomes:

```text
Nouvelle décision
    ↓
Ne pas conserver le token GitHub
```

We can then update:

```text
design.md
tasks.md
```

without necessarily creating a new change.

`update` is currently part of the Core profile.

### `/opsx:sync`

```text
/opsx:sync
```

merges the Delta Specs of a change into the main specs.

```text
change/specs/
      +
openspec/specs/
      ↓
openspec/specs/ mis à jour
```

The change remains active, however.

In practice, it is generally not necessary to run `sync` separately for a short change, as `archive` can propose this synchronization.

### `/opsx:archive`

```text
/opsx:archive
```

finalizes the change.

Current archiving checks for the presence of artifacts, examines task status, proposes Delta Specs synchronization if necessary, then moves the change to:

```text
openspec/changes/archive/
```

Artifacts are retained for history.

## 8.4 The Main Advantage of the Core Profile

The Core profile reduces cognitive load.

The developer does not need to remember:

```text
11 ou 12 commandes différentes
```

to use OpenSpec.

They can primarily work with:

```text
explore
propose
apply
archive
```

then use:

```text
update
sync
```

when necessary.

We can summarize:

```text
CORE
    ↓
Convention over configuration
```

The developer essentially says:

```text
Voici ce que je veux changer.
```

OpenSpec and the agent handle:

```text
la création
des différents artefacts
de planification.
```

## 8.5 Limitations of the Core Workflow

The simplicity of:

```text
/opsx:propose
```

It can become a limitation when a change is complex.

Consider:

```text
/opsx:propose migrate-authentication-system
```

The agent can immediately produce:

```text
proposal
specs
design
tasks
```

But we might have preferred:

```text
1. relire le proposal ;

2. le corriger ;

3. seulement ensuite créer les specs ;

4. relire les specs ;

5. seulement ensuite réfléchir au design ;

6. valider le design ;

7. enfin créer les tâches.
```

In the Core profile:

```text
PROPOSE
    ↓
les artefacts de planification
sont générés ensemble.
```

With the expanded workflow:

```text
NEW
    ↓
CONTINUE
    ↓
CONTINUE
    ↓
CONTINUE
```

we can build the change incrementally. The current documentation precisely presents `/opsx:new` as a blank scaffold, then `/opsx:continue` as the mechanism for creating artifacts one by one.

## 8.6 Expanded Workflows

The current additional workflows are:

```text
new
continue
ff
verify
bulk-archive
onboard
```

They can be activated with:

```bash
openspec config profile
```

then applied to the project with:

```bash
openspec update
```

A typical expanded workflow can be:

```text
NEW
 ↓
CONTINUE
 ↓
CONTINUE
 ↓
CONTINUE
 ↓
APPLY
 ↓
VERIFY
 ↓
ARCHIVE
```

or:

```text
NEW
 ↓
FF
 ↓
APPLY
 ↓
VERIFY
 ↓
ARCHIVE
```

The Getting Started documentation indeed represents the expanded path as:

```text
new
 ↓
ff ou continue
 ↓
apply
 ↓
verify
 ↓
archive
```

## 8.7 `/opsx:new`: Create only the change

The command:

```text
/opsx:new
```

creates a new change without immediately generating all its artifacts.

For example:

```text
/opsx:new add-github-auth
```

can produce:

```text
openspec/
└── changes/
    └── add-github-auth/
```

The change now exists, but it is not necessarily ready to be implemented yet.

The documentation explicitly distinguishes `new` from `propose`:

```text
propose
    ↓
change + planning artifacts

new
    ↓
change scaffold only
```

We can represent:

```mermaid
graph LR
    A[/opsx:new]
    --> B[Empty Change]
    --> C[Next artifacts ready]
```

### Why separate change creation?

This allows us to say:

```text
Nous savons quelle évolution
nous voulons étudier,
mais nous ne voulons pas encore
produire tous les documents.
```

We can then work incrementally.

## 8.8 `/opsx:continue`: Produce the next artifact

After:

```text
/opsx:new
```

we can use:

```text
/opsx:continue
```

This command examines dependencies between artifacts and creates the next available artifact.

The current documentation specifies that it shows which artifacts can be created based on dependencies, then produces one; it can be reused multiple times to build the change incrementally.

Consider the graph:

```mermaid
graph LR
    P[Proposal]
    --> S[Specs]
    --> D[Design]
    --> T[Tasks]
```

We can have:

```text
/opsx:new
```

then:

```text
/opsx:continue
    ↓
proposal.md
```

then:

```text
Revue humaine
```

then:

```text
/opsx:continue
    ↓
specs/
```

then:

```text
Revue humaine
```

then:

```text
/opsx:continue
    ↓
design.md
```

etc.

```mermaid
graph TD
    N[New]
    --> C1[Continue]
    --> P[Proposal]

    P --> R1[Review]
    R1 --> C2[Continue]
    C2 --> S[Specs]

    S --> R2[Review]
    R2 --> C3[Continue]
    C3 --> D[Design]

    D --> R3[Review]
    R3 --> C4[Continue]
    C4 --> T[Tasks]
```

## 8.9 The main benefit of `/opsx:continue`

Consider a critical project:

```text
système médical
système bancaire
authentification
permissions
migration de données
```

We might want to avoid:

```text
Proposal incorrect
    ↓
Specs incorrectes
    ↓
Design construit
sur une mauvaise hypothèse
    ↓
Tasks incorrectes
```

With `continue`, we can break this propagation.

```text
Proposal
    ↓
STOP
    ↓
Review
```

Then only:

```text
Specs
    ↓
STOP
    ↓
Review
```

Then:

```text
Design
```

The workflow becomes slower, but it provides more checkpoints.

```text
Vitesse
    ↓
Core / Propose

Contrôle
    ↓
New + Continue
```

## 8.10 `/opsx:ff`: Fast Forward

However, there are situations where:

```text
/opsx:new
```

has already been used, but where we ultimately do not want to create artifacts one by one.

OpenSpec provides:

```text
/opsx:ff
```

to **fast-forward**.

The current documentation states that `ff` creates all necessary planning artifacts in one operation.

We can have:

```text
/opsx:new add-dark-mode
```

then:

```text
/opsx:ff
```

and obtain:

```text
proposal.md
specs/
design.md
tasks.md
```

```mermaid
graph TD
    N[New]
    --> F[FF]

    F --> P[Proposal]
    F --> S[Specs]
    F --> D[Design]
    F --> T[Tasks]
```

## 8.11 `/opsx:propose` vs `/opsx:new` + `/opsx:ff`

These two workflows may seem nearly identical.

### With Core

```text
/opsx:propose add-feature
```

produces:

```text
change
+
proposal
+
specs
+
design
+
tasks
```

### With Expanded

```text
/opsx:new add-feature
/opsx:ff
```

conceptually produces a similar result:

```text
change
+
proposal
+
specs
+
design
+
tasks
```

The main difference is the **level of workflow control**.

`propose` is the recommended direct path.

`new` allows separating change creation from artifact creation, then deciding:

```text
continue ?
```

or:

```text
ff ?
```

The current FAQ recommends using `propose` unless explicitly wanting to control artifacts step by step.

We can summarize:

| Need | Command |
|---|---|
| Start quickly | `/opsx:propose` |
| Create only the change | `/opsx:new` |
| Build incrementally | `/opsx:continue` |
| Generate quickly after `new` | `/opsx:ff` |

## 8.12 Choosing between `continue` and `ff`

After:

```text
/opsx:new
```

the question becomes:

```text
Avons-nous besoin
de contrôler chaque artefact ?
```

If yes:

```text
continue
```

If no:

```text
ff
```

```mermaid
flowchart TD
    A[/opsx:new]
    --> B{Besoin de revue progressive ?}

    B -->|Oui| C[/opsx:continue]
    C --> D[Review]
    D --> C

    B -->|Non| E[/opsx:ff]

    C --> F[Ready for apply]
    E --> F
```

### Example: Simple feature

```text
Ajouter un bouton Logout.
```

We can do:

```text
new
 ↓
ff
 ↓
apply
```

### Example: Sensitive migration

```text
Remplacer RBAC
par un système ABAC.
```

We would probably prefer:

```text
new
 ↓
continue
 ↓
review
 ↓
continue
 ↓
review
 ↓
continue
```

## 8.13 `/opsx:verify`: structured validation

One of the most important commands in the Expanded set is:

```text
/opsx:verify
```

It compares the implementation with the change artifacts.

The current documentation describes three main dimensions of verification:

```text
COMPLETENESS
CORRECTNESS
COHERENCE
```

namely:

```text
Complétude
Correction
Cohérence
```

```mermaid
graph TD
    V[Verify]

    V --> C1[Completeness]
    V --> C2[Correctness]
    V --> C3[Coherence]

    C1 --> A[Tasks / Requirements / Scenarios]
    C2 --> B[Behavior matches specs]
    C3 --> C[Design matches implementation]
```

### Completeness

Verification specifically checks:

```text
Toutes les tâches sont-elles terminées ?

Tous les Requirements
ont-ils une implémentation ?

Les scénarios importants
sont-ils couverts ?
```

### Correctness

Verification examines:

```text
Le comportement implémenté
correspond-il à l'intention des specs ?

Les cas limites sont-ils gérés ?

Les erreurs correspondent-elles
au contrat défini ?
```

### Coherence

Finally:

```text
Le design annoncé
correspond-il à l'architecture réelle ?

Les conventions définies
dans le design sont-elles respectées ?
```

## 8.14 `verify` is not just running tests

It's important to distinguish between:

```text
TEST
```

and:

```text
VERIFY
```

A test might say:

```text
Le comportement codé fonctionne.
```

But `verify` also seeks to answer:

```text
Avons-nous codé
le bon comportement ?
```

Consider:

```text
Spec :
unknown GitHub account
→ reject
```

The code does:

```text
unknown GitHub account
→ create account
```

Tests can perfectly validate:

```text
account created successfully.
```

They are green.

But:

```text
Code
≠
Spec
```

`verify` specifically targets this kind of divergence.

```mermaid
graph TD
    C[Code]
    --> T[Tests]
    T --> A{Tests pass ?}

    A -->|Oui| V[Verify against specs]
    V --> B{Conforme ?}

    B -->|Oui| OK[Ready]
    B -->|Non| FIX[Correction]
```

## 8.15 `verify` does not automatically prevent archiving

Verification produces an analysis and warnings.

It may report:

```text
Scenario non testé
Design divergent
Task incomplète
Requirement partiellement implémenté
```

but the documentation specifies that `verify` does not necessarily block archiving; it provides the information needed to decide whether to fix before closing.

We can therefore have:

```text
VERIFY
    ↓
0 erreur critique
2 warnings
    ↓
Décision humaine
```

The final responsibility remains with the developer or team.

## 8.16 Why is `verify` not necessarily in Core?

The Core profile primarily aims to preserve:

```text
un workflow court
```

and:

```text
un faible nombre de commandes.
```

It's already possible in Core:

```text
de relire les artefacts
de lancer les tests
de contrôler le code
d'archiver
```

`verify` provides an additional agentic mechanism to perform this comparison in a structured way.

It becomes particularly useful for:

```text
les changements complexes
les grands projets
les agents autonomes
les reprises de changements
les revues avant archive
```

## 8.17 `/opsx:bulk-archive`

When multiple changes are developed in parallel, we might have:

```text
changes/
├── add-dark-mode/
├── fix-login/
├── add-user-avatar/
└── update-footer/
```

After several days, several of them are completed.

We could archive them:

```text
archive A
archive B
archive C
archive D
```

But OpenSpec provides:

```text
/opsx:bulk-archive
```

to handle multiple changes together.

The current documentation states that `bulk-archive`:

```text
identifie les changes terminés
valide les changes
détecte les conflits de specs
inspecte l'implémentation
archive les changes dans un ordre cohérent
```

```mermaid
graph TD
    A[Change A]
    B[Change B]
    C[Change C]

    A --> BA[Bulk Archive]
    B --> BA
    C --> BA

    BA --> X[Conflict Detection]
    X --> O[Ordering]
    O --> AR[Archive]
```

## 8.18 Why is `bulk-archive` particularly interesting with multiple agents?

Imagine:

```text
Agent A
    ↓
add-dark-mode

Agent B
    ↓
update-header

Agent C
    ↓
fix-login
```

Two changes might affect:

```text
specs/ui/
```

The current documentation shows that `bulk-archive` can detect this situation, examine what is actually implemented, and order the integration of the changes.

```mermaid
graph TD
    A[Agent A]
    --> C1[Change UI A]

    B[Agent B]
    --> C2[Change UI B]

    C1 --> BA[Bulk Archive]
    C2 --> BA

    BA --> X{Same specs?}
    X -->|Oui| R[Resolve order]
    X -->|Non| AR[Archive]
```

This becomes especially useful in:

```text
une équipe
un projet agentique
des branches parallèles
des changements longs
```

## 8.19 Agentic resolution still requires review

The documentation indicates that `bulk-archive` can inspect code to resolve certain conflicts and request confirmation before replacing spec content.

This does not mean:

```text
L'agent sait toujours
quel comportement métier
doit gagner.
```

Consider:

```text
Change A :
Session Timeout = 15 min

Change B :
Session Timeout = 60 min
```

If both changes are implemented partially or contradictorily, there is a functional decision to make.

No automatic mechanism can guarantee:

```text
15 minutes ?
60 minutes ?
autre valeur ?
```

We must therefore maintain:

```text
agent
    ↓
détection

humain
    ↓
arbitrage
```

## 8.20 `/opsx:onboard`

The command:

```text
/opsx:onboard
```

constitutes a pedagogical workflow.

It uses the actual project repository to perform a complete change while explaining the various steps.

The current documentation indicates it can:

```text
analyser le code
identifier une petite amélioration
créer un véritable change
écrire proposal/specs/design/tasks
implémenter le changement
vérifier
archiver
expliquer chaque étape
```

We can represent:

```mermaid
graph TD
    O[Onboard]

    O --> A[Analyze codebase]
    A --> B[Find small improvement]
    B --> C[Create change]
    C --> D[Proposal]
    D --> E[Specs]
    E --> F[Design]
    F --> G[Tasks]
    G --> H[Apply]
    H --> I[Verify]
    I --> J[Archive]
```

## 8.21 When to use `/opsx:onboard`?

This command is primarily intended for:

```text
à découvrir OpenSpec
```

or:

```text
à former un nouveau membre d'une équipe.
```

It can also be interesting in a course.

The student can see:

```text
un vrai besoin
```

transformed into:

```text
proposal
spec
design
tasks
code
archive
```

rather than studying each concept in isolation.

## 8.22 Configuring workflows

Workflows are configured with:

```bash
openspec config profile
```

The current CLI presents this command as an assistant that can modify, among other things:

```text
le mode de delivery
les workflows
ou les deux
```

The selected workflows are stored in the global configuration.

For example:

```bash
openspec config profile
```

allows for an interactive selection.

We can conceptually obtain:

```text
[x] propose
[x] explore
[x] apply
[x] update
[x] sync
[x] archive

[ ] new
[ ] continue
[ ] ff
[ ] verify
[ ] bulk-archive
[ ] onboard
```

Then select:

```text
[x] verify
[x] bulk-archive
```

if these commands are necessary.

The current documentation states that a custom selection can contain any subset of the available workflows.

## 8.23 The profile is global

The current profile configuration is a machine-wide OpenSpec global configuration; `openspec config` is documented as modifying the global configuration.

We can therefore have:

```text
Configuration globale
       ↓
Workflow selection
```

then this selection is used to generate the integrations for different projects.

This means that modifying the profile does not directly change:

```text
proposal.md
specs/
design.md
tasks.md
```

It mainly changes:

```text
les commandes
et skills
mis à disposition des agents.
```

## 8.24 `openspec update`

After modifying the workflow selection, it is necessary to update the project's integration files.

The command is:

```bash
openspec update
```

The current documentation specifies that it regenerates the files intended for AI tools based on:

```text
du profil courant
des workflows sélectionnés
du mode de delivery
```

The process becomes:

```mermaid
graph LR
    A[openspec config profile]
    --> B[Global configuration]

    B --> C[openspec update]

    C --> D[Agent commands]
    C --> E[Agent skills]
```

## 8.25 Why run `openspec update`?

Consider a project where only Core workflows are installed.

The agent has:

```text
propose
explore
apply
update
sync
archive
```

We activate:

```text
verify
```

in the profile.

The global configuration now knows that:

```text
verify = enabled
```

but the project files still need to be regenerated.

```text
openspec update
```

performs this synchronization.

```text
GLOBAL CONFIG
    ↓
verify enabled

PROJECT
    ↓
old generated files
```

then:

```text
openspec update
```

gives:

```text
PROJECT
    ↓
verify skill/command installed
```

## 8.26 `openspec update` and OpenSpec update

The command also refreshes the instruction files after a CLI update.

The current documentation recommends:

```bash
npm install -g @fission-ai/openspec@latest
openspec update
```

so that projects retrieve the latest versions of generated commands and skills.

Therefore, we must distinguish between:

```text
mettre à jour le logiciel OpenSpec
```

and:

```text
mettre à jour les fichiers OpenSpec
générés dans le projet.
```

## 8.27 Profile and delivery mode

The profile is not the only configuration influencing the generated files.

OpenSpec also distinguishes the **delivery mode**.

Depending on the tool, OpenSpec can install:

```text
Skills
```

or:

```text
Commands
```

or both.

The current documentation explains that not all tools consume OpenSpec in the same way: some use slash commands, others primarily use skills.

We can represent:

```mermaid
graph TD
    C[Configuration]

    C --> P[Profile]
    C --> D[Delivery]

    P --> W[Quels workflows ?]
    D --> F[Sous quelle forme ?]
```

The profile therefore responds to:

```text
QUOI installer ?
```

The delivery responds to:

```text
COMMENT le fournir à l'agent ?
```

## 8.28 Command syntax may vary by agent

In this course, we use the canonical notation:

```text
/opsx:propose
```

But the current documentation specifies that the exact syntax depends on the assistant.

For example, some integrations use:

```text
/opsx:propose
```

others:

```text
/opsx-propose
```

and some tools relying solely on skills still use a different syntax.

Therefore, we must distinguish:

```text
ID du workflow
```

from:

```text
syntaxe utilisée
dans un agent particulier.
```

In this course, we will maintain:

```text
/opsx:<workflow>
```

as the conceptual notation.

## 8.29 Core vs Expanded: creation granularity

The most important difference concerns the creation of a change.

### Core

```text
/opsx:propose
```

produces:

```text
Change
Proposal
Specs
Design
Tasks
```

### Expanded

```text
/opsx:new
```

produces:

```text
Change
```

then:

```text
/opsx:continue
```

allows:

```text
Artifact 1
```

then:

```text
Artifact 2
```

etc.

or:

```text
/opsx:ff
```

allows for quickly generating the entire set.

```mermaid
graph TD
    A[Need]

    A --> CORE[Core]
    CORE --> P[Propose]
    P --> ALL[All Planning Artifacts]

    A --> EXP[Expanded]
    EXP --> N[New]

    N --> C[Continue]
    C --> ONE[One Artifact]

    N --> FF[FF]
    FF --> ALL2[All Planning Artifacts]
```

## 8.30 Core vs Expanded: human control

We can also compare the number of validation points.

### Core

```text
Need
 ↓
Propose
 ↓
Review all
 ↓
Apply
```

### Expanded

```text
Need
 ↓
New
 ↓
Proposal
 ↓
Review
 ↓
Specs
 ↓
Review
 ↓
Design
 ↓
Review
 ↓
Tasks
 ↓
Review
 ↓
Apply
```

The second workflow allows for more control.

But it also introduces:

```text
plus de commandes
plus d'interactions
plus de temps
```

Therefore, we should avoid believing:

```text
plus de cérémonies
=
meilleur logiciel.
```

The right workflow is the one that provides **sufficient control relative to the risk of the change**.

## 8.31 Progressive rigor applied to the workflow

We have already seen the principle:

```text
progressive rigor
```

for writing specs.

We can apply the same idea to the workflow.

```mermaid
graph LR
    A[Faible risque]
    --> B[Core]
    --> C[Expanded partiel]
    --> D[Expanded contrôlé]
    --> E[Risque élevé]
```

### Low risk

```text
/opsx:propose
/opsx:apply
/opsx:archive
```

### Medium risk

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:verify
/opsx:archive
```

### High risk

```text
/opsx:explore
/opsx:new
/opsx:continue
/opsx:continue
/opsx:continue
/opsx:apply
/opsx:verify
/opsx:archive
```

You can use just the Expanded commands you need.

The CLI allows you to select only the necessary workflows.

## 8.32 Example: Simple bug fix

Problem:

```text
Le bouton Cancel
ne ferme plus la fenêtre.
```

It would probably be excessive to do:

```text
new
continue
review
continue
review
continue
review
continue
verify
bulk-archive
```

We can instead do:

```text
/opsx:propose fix-cancel-button
        ↓
/opsx:apply
        ↓
/opsx:archive
```

The Core workflow is sufficient.

## 8.33 Example: Medium feature

Consider:

```text
Ajouter GitHub OAuth.
```

We can use:

```text
/opsx:explore
```

if we need to understand the existing system.

Then:

```text
/opsx:propose add-github-auth
```

Review.

Then:

```text
/opsx:apply
```

If we have `verify` available:

```text
/opsx:verify
```

then:

```text
/opsx:archive
```

This amounts to using Core with one command from the Expanded profile.

```mermaid
graph LR
    E[Explore]
    --> P[Propose]
    --> A[Apply]
    --> V[Verify]
    --> R[Archive]
```

## 8.34 Example: Complex architectural change

Consider:

```text
Migrer l'application
d'un système RBAC
vers un système ABAC.
```

We might prefer:

```text
/opsx:explore
```

to analyze:

```text
permissions existantes
rôles
règles métier
API
base de données
tests
```

Then:

```text
/opsx:new migrate-rbac-to-abac
```

Then:

```text
/opsx:continue
```

to create the proposal.

Review.

Then:

```text
/opsx:continue
```

for the specs.

Review.

Then:

```text
/opsx:continue
```

for the design.

Architectural review.

Then:

```text
/opsx:continue
```

for the tasks.

Finally:

```text
/opsx:apply
```

then:

```text
/opsx:verify
```

and:

```text
/opsx:archive
```

```mermaid
graph TD
    E[Explore]
    --> N[New]
    --> P[Proposal]
    --> PR[Review]
    --> S[Specs]
    --> SR[Review]
    --> D[Design]
    --> DR[Architecture Review]
    --> T[Tasks]
    --> A[Apply]
    --> V[Verify]
    --> R[Archive]
```

## 8.35 Example: Multiple agents

Consider three agents working in parallel:

```text
Agent A
    ↓
add-github-auth

Agent B
    ↓
add-dark-mode

Agent C
    ↓
fix-payment-timeout
```

Each agent can work on its own change.

```mermaid
graph TD
    A[Agent A]
    --> C1[Change A]

    B[Agent B]
    --> C2[Change B]

    C[Agent C]
    --> C3[Change C]

    C1 --> BA[Bulk Archive]
    C2 --> BA
    C3 --> BA
```

Once the changes are complete:

```text
/opsx:bulk-archive
```

can help finalize them collectively, especially when multiple changes affect shared specs.

The Expanded commands are particularly useful here.

## 8.36 Example: Team onboarding

A new developer joins the project.

Instead of explaining only:

```text
Voici OpenSpec.

Lis la documentation.
```

we can activate:

```text
onboard
```

then use:

```text
/opsx:onboard
```

The agent makes a small real change while explaining each step.

We get:

```text
Learning by doing
```

rather than:

```text
Learning only by reading.
```

## 8.37 Custom workflow: Select only what you need

One benefit of the current configuration is that it's not necessary to activate all additional commands.

Consider a team that perfectly uses:

```text
propose
```

but wants to benefit from:

```text
verify
```

and:

```text
bulk-archive.
```

They can keep the fast workflow while adding these two mechanisms.

Conceptually:

```text
CORE
+
VERIFY
+
BULK ARCHIVE
```

Workflow selection can be customized via `openspec config profile`.

We can therefore have:

```text
propose
explore
apply
update
sync
archive
verify
bulk-archive
```

without necessarily using:

```text
new
continue
ff
onboard
```

The workflow is therefore **composable**.

## 8.38 Core and Expanded use the same specification format

A possible confusion would be to believe:

```text
Core
    ↓
spec légère

Expanded
    ↓
spec différente
```

This is not the principle.

Profiles mainly define:

```text
les workflows
disponibles pour l'agent.
```

The concepts remain:

```text
proposal
specs
design
tasks
change
archive
```

Both Core and Expanded workflows can use the same `spec-driven` schema.

We can represent:

```text
CORE
       \
        \
         → mêmes artefacts OpenSpec
        /
EXPANDED
```

The difference lies mainly in:

```text
la manière
dont nous les créons
et les manipulons.
```

## 8.39 Profile and Schema are two distinct concepts

It's also important to distinguish:

```text
PROFILE
```

and:

```text
SCHEMA.
```

### Profile

Determines:

```text
quels workflows sont disponibles.
```

For example:

```text
propose
apply
verify
archive
```

### Schema

Determines rather:

```text
quels artefacts composent
un changement
et leurs dépendances.
```

For example:

```text
proposal
    ↓
specs
    ↓
design
    ↓
tasks
```

The file:

```text
openspec/config.yaml
```

can define the schema used for changes, while `openspec config profile` configures the workflow selection.

```mermaid
graph TD
    O[OpenSpec]

    O --> P[Profile]
    O --> S[Schema]

    P --> P1[Available Commands]
    S --> S1[Artifact Graph]
```

This distinction is very important.

## 8.40 Example: Profile vs Schema

Consider:

```yaml
schema: spec-driven
```

The schema defines:

```text
proposal
specs
design
tasks
```

We can use this schema with:

```text
Core
```

and create artifacts with:

```text
/opsx:propose
```

or with:

```text
Expanded
```

and do:

```text
/opsx:new
/opsx:continue
/opsx:continue
...
```

The resulting documentation can be very similar.

The difference is the process used to build it.

## 8.41 Profile and agent

The profile also determines which workflows will be installed for the configured AI tools.

The current documentation states that OpenSpec generates the skills or commands corresponding to the selected workflows for each tool.

For example:

```text
Profile
    ↓
verify enabled
```

may trigger the generation of a skill corresponding to:

```text
openspec-verify-change
```

if the tool consumes skills.

We obtain:

```mermaid
graph LR
    P[Profile]
    --> W[Selected Workflows]
    --> G[Generated Instructions]
    --> A[Agent]
```

Thus, the profile directly influences the OpenSpec capabilities presented to the agent.

## 8.42 Anti-pattern: enabling all commands without reason

It might be tempting to systematically enable:

```text
new
continue
ff
verify
bulk-archive
onboard
...
```

simply because:

```text
plus de commandes
semble mieux.
```

But this increases:

```text
le nombre de concepts
le nombre de choix
la complexité d'apprentissage
```

without necessarily adding value on a small project.

We can call this anti-pattern:

```text
Workflow Overload
```

A simpler approach is:

```text
Commencer Core
      ↓
Identifier une limite réelle
      ↓
Ajouter le workflow correspondant.
```

For example:

```text
Besoin de contrôle progressif
    ↓
new + continue

Besoin de validation structurée
    ↓
verify

Beaucoup de changes parallèles
    ↓
bulk-archive
```

## 8.43 Anti-pattern: using `continue` for every minor change

Consider:

```text
Corriger une faute
dans un message d'erreur.
```

Doing:

```text
new
continue
review
continue
review
continue
review
continue
apply
verify
archive
```

may be disproportionate.

Spec-Driven Development should not become:

```text
Process-Driven Development.
```

The goal remains to reduce errors and ambiguities, not to maximize the number of ceremonies.

## 8.44 Anti-pattern: using `ff` without reviewing the artifacts

`ff` allows for quick generation of:

```text
proposal
specs
design
tasks
```

But:

```text
fast-forward
```

does not mean:

```text
automatic approval.
```

After:

```text
/opsx:ff
```

it is always necessary to examine the artifacts before requesting:

```text
/opsx:apply.
```

Otherwise:

```text
new
 ↓
ff
 ↓
apply
```

becomes almost:

```text
prompt
 ↓
agent
 ↓
code.
```

The benefit of Spec-Driven Development would be reduced.

## 8.45 Anti-pattern: treating `verify` as formal proof

The command:

```text
/opsx:verify
```

is executed by the agent.

It can identify:

```text
des oublis
des divergences
des scénarios non couverts
des incohérences de design
```

but it does not constitute:

```text
une preuve mathématique
de correction du logiciel.
```

It complements:

```text
tests
CI
revue de code
analyse statique
audit
validation humaine
```

it does not replace it.

We can represent:

```mermaid
graph TD
    Q[Quality]

    Q --> T[Tests]
    Q --> C[CI]
    Q --> R[Code Review]
    Q --> V[OPSX Verify]
    Q --> H[Human Validation]
```

## 8.46 Anti-pattern: confusing `sync` and `update`

These two terms can be confusing.

### `/opsx:update`

```text
Update the change plan
```

meaning to modify:

```text
proposal
spec
design
tasks
```

when our understanding evolves.

### `/opsx:sync`

```text
Sync delta specs
```

meaning to merge:

```text
change/specs/
```

into:

```text
openspec/specs/
```

We can retain:

```text
UPDATE
    ↓
Change evolves

SYNC
    ↓
Main specs evolve
```

## 8.47 Anti-pattern: modifying the profile but forgetting `openspec update`

Consider:

```bash
openspec config profile
```

then we enable:

```text
verify
```

but we do not run:

```bash
openspec update
```

The global profile has evolved, but the project may still contain the old integration files.

The current CLI explicitly states that selections must be applied to the project files via `openspec update`, unless they are applied immediately from the interactive configuration assistant.

Therefore, we must retain:

```text
CONFIGURE
    ↓
openspec config profile

APPLY TO PROJECT
    ↓
openspec update
```

## 8.48 Anti-pattern: assuming slash commands are universal

In this course:

```text
/opsx:verify
```

is a canonical notation.

However, depending on the tool, the actual command may differ. Current documentation provides examples of variations across assistants and also distinguishes tools based solely on skills.

Therefore, we should not conclude:

```text
La commande n'existe pas
```

simply because:

```text
/opsx:verify
```

is not recognized textually in a given assistant.

We must verify:

```text
le mode d'intégration
de cet outil.
```

## 8.49 How to choose your workflow?

We can build a decision tree.

```mermaid
flowchart TD
    A[Nouveau changement]
    --> B{Besoin bien compris ?}

    B -->|Non| C[Explore]
    B -->|Oui| D{Besoin de contrôler chaque artefact ?}

    C --> D

    D -->|Non| E[Propose]
    D -->|Oui| F[New]

    F --> G{Artefacts un par un ?}

    G -->|Oui| H[Continue]
    G -->|Non| I[FF]

    E --> J[Apply]
    H --> J
    I --> J

    J --> K{Changement sensible ou complexe ?}

    K -->|Oui| L[Verify]
    K -->|Non| M[Archive]

    L --> M
```

## 8.50 Simple selection rule

We can retain four levels.

### Level 1 — Simple

```text
PROPOSE
APPLY
ARCHIVE
```

Use for:

```text
petites fonctionnalités
bugs simples
changements locaux
```

### Level 2 — Exploratory

```text
EXPLORE
PROPOSE
APPLY
ARCHIVE
```

Use when:

```text
la solution n'est pas claire
la cause d'un bug est inconnue
plusieurs options existent
```

### Level 3 — Controlled

```text
EXPLORE
NEW
CONTINUE
CONTINUE
CONTINUE
APPLY
VERIFY
ARCHIVE
```

Use for:

```text
sécurité
architecture
migration
API publique
données critiques
```

### Level 4 — Parallel

```text
NEW / FF
APPLY
VERIFY
        ↘
          BULK ARCHIVE
        ↗
NEW / FF
APPLY
VERIFY
```

Use for:

```text
équipes
plusieurs agents
nombreux changes parallèles
```

## 8.51 Comparison table

| Need | Core | Expanded |
|---|--:|--:|
| Simple workflow | Excellent | Possible but often unnecessary |
| Low learning curve | Yes | Less |
| One-step creation | `/opsx:propose` | `/opsx:new` + `/opsx:ff` |
| Artifact-by-artifact creation | Not necessary | `/opsx:continue` |
| Structured verification | Manual / standard tools | `/opsx:verify` |
| Multiple archiving | Not specialized | `/opsx:bulk-archive` |
| Guided training | Not specialized | `/opsx:onboard` |
| Fine control | Medium | High |
| Simple project | Very well suited | Often excessive |
| Complex project | Possible | Very well suited |

The command differences correspond to the current distribution between the Core profile and the additional workflows documented by OpenSpec.

## 8.52 The workflow is not a property of the change

It's also important to understand that:

```text
le change
```

is not fundamentally different depending on whether it was produced with Core or Expanded.

We can end up with:

```text
openspec/changes/add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
```

in both cases.

### Core

```text
propose
    ↓
artefacts
```

### Expanded

```text
new
    ↓
continue / ff
    ↓
artefacts
```

The workflow therefore describes:

```text
comment nous travaillons
```

and not necessarily:

```text
une catégorie différente
de changement.
```

## 8.53 The workflow as a human-agent collaboration interface

We can ultimately consider workflows as different levels of autonomy granted to the agent.

### Core

```text
Humain :
Voici le changement.

Agent :
Je prépare le plan complet.
```

### Expanded with `continue`

```text
Humain :
Crée le changement.

Agent :
Change créé.

Humain :
Crée le prochain artefact.

Agent :
Proposal créé.

Humain :
Je le valide.

Humain :
Continue.
```

We can therefore represent:

```mermaid
graph LR
    A[Core]
    --> B[Autonomie agent plus forte]

    C[Continue workflow]
    --> D[Points de contrôle humains plus fréquents]
```

This is not necessarily:

```text
plus d'IA
```

or:

```text
moins d'IA.
```

It's mainly:

```text
une granularité différente
de collaboration.
```

## 8.54 Complete example: same functionality, two workflows

Consider:

```text
Ajouter GitHub Authentication.
```

### Core version

```text
/opsx:explore
```

Analyze existing system.

Then:

```text
/opsx:propose add-github-auth
```

Create:

```text
proposal
specs
design
tasks
```

Human review.

Then:

```text
/opsx:apply
```

Finally:

```text
/opsx:archive
```

We have:

```mermaid
graph LR
    A[Explore]
    --> B[Propose]
    --> C[Review]
    --> D[Apply]
    --> E[Archive]
```

### Expanded version

```text
/opsx:explore
```

Then:

```text
/opsx:new add-github-auth
```

Then:

```text
/opsx:continue
```

Create proposal.

Review.

Then:

```text
/opsx:continue
```

Create specs.

Review.

Then:

```text
/opsx:continue
```

Create design.

Review.

Then:

```text
/opsx:continue
```

Create tasks.

Then:

```text
/opsx:apply
```

Then:

```text
/opsx:verify
```

Then:

```text
/opsx:archive
```

```mermaid
graph LR
    A[Explore]
    --> B[New]
    --> C[Proposal]
    --> D[Specs]
    --> E[Design]
    --> F[Tasks]
    --> G[Apply]
    --> H[Verify]
    --> I[Archive]
```

The final product can be identical.

The difference mainly lies in:

```text
le contrôle du processus.
```

## 8.55 Summary of Core commands

```text
EXPLORE
    ↓
Comprendre

PROPOSE
    ↓
Créer et planifier

APPLY
    ↓
Implémenter

UPDATE
    ↓
Réviser le plan

SYNC
    ↓
Mettre à jour les specs principales

ARCHIVE
    ↓
Terminer
```

The current Core profile contains exactly these six workflows.

## 8.56 Summary of Expanded commands

```text
NEW
    ↓
Créer uniquement le change

CONTINUE
    ↓
Créer le prochain artefact

FF
    ↓
Créer tous les artefacts rapidement

VERIFY
    ↓
Comparer artefacts et implémentation

BULK-ARCHIVE
    ↓
Archiver plusieurs changes

ONBOARD
    ↓
Apprendre par un workflow guidé
```

These six commands currently constitute the additional documented set by OpenSpec.

## 8.57 Conceptual summary

We can summarize the difference as follows:

```text
CORE
    ↓
OpenSpec choisit
un chemin simple
et produit rapidement
le plan complet.
```

versus:

```text
EXPANDED
    ↓
Le développeur contrôle
plus précisément
le déroulement du workflow.
```

```mermaid
graph TD
    O[OpenSpec]

    O --> CORE[Core]
    O --> EXP[Expanded]

    CORE --> C1[Simple]
    CORE --> C2[Fast]
    CORE --> C3[Default]

    EXP --> E1[Granular]
    EXP --> E2[Controlled]
    EXP --> E3[Parallel]
```

## Conclusion

OpenSpec offers multiple levels of control to adapt Spec-Driven Development to the actual complexity of a project.

The profile:

```text
core
```

is the default choice and currently provides:

```text
explore
propose
apply
update
sync
archive
```

It is particularly well-suited for:

```text
aux usages quotidiens
aux petites et moyennes fonctionnalités
aux bugs
aux développeurs découvrant OpenSpec.
```

The additional workflows:

```text
new
continue
ff
verify
bulk-archive
onboard
```

allow for greater control over:

```text
la création des artefacts
la validation intermédiaire
la vérification de conformité
le travail parallèle
l'apprentissage.
```

The main difference can be summarized as:

```text
CORE

"Je sais ce que je veux.
Prépare le changement."
```

versus:

```text
EXPANDED

"Construisons le changement
progressivement
et validons chaque étape."
```

Therefore, the choice of workflow should be proportional to:

```text
à la complexité
+
au risque
+
au besoin de contrôle
+
au nombre d'acteurs.
```

A good general rule is:

```text
Commencer simplement.
```

Then:

```text
Ajouter du contrôle
lorsqu'un problème concret
le justifie.
```

We can ultimately represent:

```mermaid
flowchart LR
    A[Simple change]
    --> B[Core]

    C[Unclear change]
    --> D[Core + Explore]

    E[Critical change]
    --> F[Expanded + Continue + Verify]

    G[Parallel changes]
    --> H[Expanded + Bulk Archive]

    I[Learning OpenSpec]
    --> J[Expanded + Onboard]
```

The workflow is therefore not an end in itself.

It lets us adjust **how closely the developer, OpenSpec and the AI agent work together**.

In the next chapter, we will examine **OpenSpec and AI agents** in detail: how specifications provide a persistent context for Codex, Claude Code, Cursor, and other agents, how to switch agents or sessions without losing project decisions, and how to organize development involving multiple agents on the same repository.

---
# 8. Core and Expanded Workflows

In the previous chapter, we studied OpenSpec's general workflow:

```text
EXPLORE
    ↓
PROPOSE
    ↓
APPLY
    ↓
VERIFY
    ↓
SYNC
    ↓
ARCHIVE
```

We also saw that OpenSpec does not necessarily provide all its commands in every installation.

OpenSpec uses the concept of **profile**, or workflow profile, for this purpose.

A profile determines which commands or skills OpenSpec installs for the AI agents used in the project.

The current documentation defines the **`core` profile as the default profile**. It contains:

```text
propose
explore
apply
update
sync
archive
```

Additional commands can then be activated:

```text
new
continue
ff
verify
bulk-archive
onboard
```

These commands constitute what the documentation generally refers to as **expanded workflows**. They are activated by selecting custom workflows with `openspec config profile`, then propagated to the project with `openspec update`.

We can represent:

```mermaid
graph TD
    O[OpenSpec Workflows]

    O --> C[Core]
    O --> E[Expanded workflows]

    C --> C1[explore]
    C --> C2[propose]
    C --> C3[apply]
    C --> C4[update]
    C --> C5[sync]
    C --> C6[archive]

    E --> E1[new]
    E --> E2[continue]
    E --> E3[ff]
    E --> E4[verify]
    E --> E5[bulk-archive]
    E --> E6[onboard]
```

However, we need to clarify some terminology.

In the current version of OpenSpec, `core` is indeed a **predefined profile**. The term "Expanded" mainly refers to the set of additional workflows that can be selected. The current CLI also allows selecting workflows in a customized manner with `openspec config profile`.

In this course, we will continue to refer to:

```text
Core workflow
```

and:

```text
Expanded workflow
```

to simply distinguish:

```text
workflow simple
```

from:

```text
workflow à contrôle fin.
```

## 8.1 Why multiple workflow levels?

Not all software changes have the same complexity.

Consider a first modification:

```text
Ajouter une propriété timezone
au profil utilisateur.
```

The need is relatively clear.

A simple workflow may be sufficient:

```text
/opsx:propose
      ↓
/opsx:apply
      ↓
/opsx:archive
```

Now let's consider:

```text
Remplacer complètement
le système d'autorisation
de l'application.
```

The change may involve:

```text
plusieurs capabilities
plusieurs développeurs
plusieurs agents
une migration
des contraintes de sécurité
des choix architecturaux
plusieurs semaines de travail
```

In this case, we may wish to control separately:

```text
la création du change
la création du proposal
la création des specs
la création du design
la création des tasks
la vérification
l'archivage de plusieurs changes
```

We can then use the Expanded workflow.

```mermaid
graph LR
    A[Changement simple]
    --> B[Core]

    C[Changement complexe]
    --> D[Expanded]

    B --> E[Peu de commandes]
    D --> F[Contrôle fin]
```

The choice of workflow primarily depends on:

```text
De quel niveau de contrôle
avons-nous besoin ?
```

and not on:

```text
Quel workflow est le meilleur ?
```

The `core` profile represents the recommended path for most use cases, while the Expanded commands provide finer control over artifact creation, verification, and management of parallel changes.

## 8.2 The Core Profile

The `core` profile is the default profile used during a new installation.

It currently contains:

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:update
/opsx:sync
/opsx:archive
```

We can represent the main workflow:

```mermaid
graph LR
    E[Explore]
    --> P[Propose]
    --> A[Apply]
    --> S[Sync]
    --> R[Archive]

    P -. correction .-> U[Update]
    A -. correction .-> U
    U --> A
```

The minimal path can even be:

```text
PROPOSE
   ↓
APPLY
   ↓
ARCHIVE
```

because:

```text
EXPLORE
```

is optional, and:

```text
SYNC
```

can generally be performed at the time of archiving.

### Why is `core` the default workflow?

The goal is to enable Spec-Driven Development without turning every modification into a complex process.

A request:

```text
Ajouter le dark mode.
```

can become:

```text
/opsx:propose add-dark-mode
```

then the agent produces:

```text
proposal.md
specs/
design.md
tasks.md
```

Next:

```text
/opsx:apply
```

performs the tasks.

Finally:

```text
/opsx:archive
```

completes the change.

The main workflow can therefore be learned quickly:

```text
THINK
    ↓
PLAN
    ↓
BUILD
    ↓
CLOSE
```

or:

```text
explore
propose
apply
archive
```

Current documentation describes `/opsx:propose` as the **default quick path**: this command creates the change and directly generates the necessary artifacts for planning.

## 8.3 Core Profile Commands

### `/opsx:explore`

```text
/opsx:explore
```

allows analyzing a problem before creating a change.

It is suitable when:

```text
le besoin est incertain
la cause d'un bug est inconnue
plusieurs architectures sont possibles
un problème de performance doit être analysé
```

It does not immediately create a change.

```mermaid
graph TD
    P[Problème]
    --> E[Explore]

    E --> A[Analyse]
    E --> B[Lecture du code]
    E --> C[Alternatives]

    A --> D[Compréhension]
    B --> D
    C --> D

    D --> F[Propose]
```

`explore` is currently part of the `core` profile.

### `/opsx:propose`

```text
/opsx:propose
```

is the main command to start a change using the Core workflow.

Conceptually, it performs:

```text
CREATE CHANGE
      +
CREATE PROPOSAL
      +
CREATE SPECS
      +
CREATE DESIGN
      +
CREATE TASKS
```

Current documentation states that `propose` creates the change and generates the necessary artifacts before implementation.

We can therefore represent:

```mermaid
graph TD
    P[/opsx:propose]

    P --> C[Change]
    C --> PR[proposal.md]
    C --> S[specs/]
    C --> D[design.md]
    C --> T[tasks.md]
```

This command prioritizes:

```text
la rapidité
```

over:

```text
la validation étape par étape.
```

### `/opsx:apply`

```text
/opsx:apply
```

implements the tasks defined in the change.

The agent uses:

```text
proposal
specs
design
tasks
code existant
```

and progressively updates:

```text
tasks.md
```

The command can also resume a change that has already been started.

### `/opsx:update`

```text
/opsx:update
```

allows revising planning artifacts when a decision evolves.

For example:

```text
Design initial
    ↓
Stocker le token GitHub
```

becomes:

```text
Nouvelle décision
    ↓
Ne pas conserver le token GitHub
```

We can then update:

```text
design.md
tasks.md
```

without necessarily creating a new change.

`update` is currently part of the Core profile.

### `/opsx:sync`

```text
/opsx:sync
```

merges the Delta Specs of a change into the main specs.

```text
change/specs/
      +
openspec/specs/
      ↓
openspec/specs/ mis à jour
```

The change remains active, however.

In practice, it is generally not necessary to run `sync` separately for a short change, as `archive` can propose this synchronization.

### `/opsx:archive`

```text
/opsx:archive
```

finalizes the change.

Current archiving checks for the presence of artifacts, examines task status, proposes Delta Specs synchronization if necessary, then moves the change to:

```text
openspec/changes/archive/
```

Artifacts are retained for history.

## 8.4 The Main Advantage of the Core Profile

The Core profile reduces cognitive load.

The developer does not need to remember:

```text
11 ou 12 commandes différentes
```

to use OpenSpec.

They can primarily work with:

```text
explore
propose
apply
archive
```

then use:

```text
update
sync
```

when necessary.

We can summarize:

```text
CORE
    ↓
Convention over configuration
```

The developer essentially says:

```text
Voici ce que je veux changer.
```

OpenSpec and the agent handle:

```text
la création
des différents artefacts
de planification.
```

## 8.5 Limitations of the Core Workflow

The simplicity of:

```text
/opsx:propose
```

It can become a limitation when a change is complex.

Consider:

```text
/opsx:propose migrate-authentication-system
```

The agent can immediately produce:

```text
proposal
specs
design
tasks
```

But we might have preferred:

```text
1. relire le proposal ;

2. le corriger ;

3. seulement ensuite créer les specs ;

4. relire les specs ;

5. seulement ensuite réfléchir au design ;

6. valider le design ;

7. enfin créer les tâches.
```

In the Core profile:

```text
PROPOSE
    ↓
les artefacts de planification
sont générés ensemble.
```

With the expanded workflow:

```text
NEW
    ↓
CONTINUE
    ↓
CONTINUE
    ↓
CONTINUE
```

we can build the change incrementally. The current documentation precisely presents `/opsx:new` as a blank scaffold, then `/opsx:continue` as the mechanism for creating artifacts one by one.

## 8.6 Expanded Workflows

The current additional workflows are:

```text
new
continue
ff
verify
bulk-archive
onboard
```

They can be activated with:

```bash
openspec config profile
```

then applied to the project with:

```bash
openspec update
```

A typical expanded workflow can be:

```text
NEW
 ↓
CONTINUE
 ↓
CONTINUE
 ↓
CONTINUE
 ↓
APPLY
 ↓
VERIFY
 ↓
ARCHIVE
```

or:

```text
NEW
 ↓
FF
 ↓
APPLY
 ↓
VERIFY
 ↓
ARCHIVE
```

The Getting Started documentation indeed represents the expanded path as:

```text
new
 ↓
ff ou continue
 ↓
apply
 ↓
verify
 ↓
archive
```

## 8.7 `/opsx:new`: Create only the change

The command:

```text
/opsx:new
```

creates a new change without immediately generating all its artifacts.

For example:

```text
/opsx:new add-github-auth
```

can produce:

```text
openspec/
└── changes/
    └── add-github-auth/
```

The change now exists, but it is not necessarily ready to be implemented yet.

The documentation explicitly distinguishes `new` from `propose`:

```text
propose
    ↓
change + planning artifacts

new
    ↓
change scaffold only
```

We can represent:

```mermaid
graph LR
    A[/opsx:new]
    --> B[Empty Change]
    --> C[Next artifacts ready]
```

### Why separate change creation?

This allows us to say:

```text
Nous savons quelle évolution
nous voulons étudier,
mais nous ne voulons pas encore
produire tous les documents.
```

We can then work incrementally.

## 8.8 `/opsx:continue`: Produce the next artifact

After:

```text
/opsx:new
```

we can use:

```text
/opsx:continue
```

This command examines dependencies between artifacts and creates the next available artifact.

The current documentation specifies that it shows which artifacts can be created based on dependencies, then produces one; it can be reused multiple times to build the change incrementally.

Consider the graph:

```mermaid
graph LR
    P[Proposal]
    --> S[Specs]
    --> D[Design]
    --> T[Tasks]
```

We can have:

```text
/opsx:new
```

then:

```text
/opsx:continue
    ↓
proposal.md
```

then:

```text
Revue humaine
```

then:

```text
/opsx:continue
    ↓
specs/
```

then:

```text
Revue humaine
```

then:

```text
/opsx:continue
    ↓
design.md
```

etc.

```mermaid
graph TD
    N[New]
    --> C1[Continue]
    --> P[Proposal]

    P --> R1[Review]
    R1 --> C2[Continue]
    C2 --> S[Specs]

    S --> R2[Review]
    R2 --> C3[Continue]
    C3 --> D[Design]

    D --> R3[Review]
    R3 --> C4[Continue]
    C4 --> T[Tasks]
```

## 8.9 The main benefit of `/opsx:continue`

Consider a critical project:

```text
système médical
système bancaire
authentification
permissions
migration de données
```

We might want to avoid:

```text
Proposal incorrect
    ↓
Specs incorrectes
    ↓
Design construit
sur une mauvaise hypothèse
    ↓
Tasks incorrectes
```

With `continue`, we can break this propagation.

```text
Proposal
    ↓
STOP
    ↓
Review
```

Then only:

```text
Specs
    ↓
STOP
    ↓
Review
```

Then:

```text
Design
```

The workflow becomes slower, but it provides more checkpoints.

```text
Vitesse
    ↓
Core / Propose

Contrôle
    ↓
New + Continue
```

## 8.10 `/opsx:ff`: Fast Forward

However, there are situations where:

```text
/opsx:new
```

has already been used, but where we ultimately do not want to create artifacts one by one.

OpenSpec provides:

```text
/opsx:ff
```

to **fast-forward**.

The current documentation states that `ff` creates all necessary planning artifacts in one operation.

We can have:

```text
/opsx:new add-dark-mode
```

then:

```text
/opsx:ff
```

and obtain:

```text
proposal.md
specs/
design.md
tasks.md
```

```mermaid
graph TD
    N[New]
    --> F[FF]

    F --> P[Proposal]
    F --> S[Specs]
    F --> D[Design]
    F --> T[Tasks]
```

## 8.11 `/opsx:propose` vs `/opsx:new` + `/opsx:ff`

These two workflows may seem nearly identical.

### With Core

```text
/opsx:propose add-feature
```

produces:

```text
change
+
proposal
+
specs
+
design
+
tasks
```

### With Expanded

```text
/opsx:new add-feature
/opsx:ff
```

conceptually produces a similar result:

```text
change
+
proposal
+
specs
+
design
+
tasks
```

The main difference is the **level of workflow control**.

`propose` is the recommended direct path.

`new` allows separating change creation from artifact creation, then deciding:

```text
continue ?
```

or:

```text
ff ?
```

The current FAQ recommends using `propose` unless explicitly wanting to control artifacts step by step.

We can summarize:

| Need | Command |
|---|---|
| Start quickly | `/opsx:propose` |
| Create only the change | `/opsx:new` |
| Build incrementally | `/opsx:continue` |
| Generate quickly after `new` | `/opsx:ff` |

## 8.12 Choosing between `continue` and `ff`

After:

```text
/opsx:new
```

the question becomes:

```text
Avons-nous besoin
de contrôler chaque artefact ?
```

If yes:

```text
continue
```

If no:

```text
ff
```

```mermaid
flowchart TD
    A[/opsx:new]
    --> B{Besoin de revue progressive ?}

    B -->|Oui| C[/opsx:continue]
    C --> D[Review]
    D --> C

    B -->|Non| E[/opsx:ff]

    C --> F[Ready for apply]
    E --> F
```

### Example: Simple feature

```text
Ajouter un bouton Logout.
```

We can do:

```text
new
 ↓
ff
 ↓
apply
```

### Example: Sensitive migration

```text
Remplacer RBAC
par un système ABAC.
```

We would probably prefer:

```text
new
 ↓
continue
 ↓
review
 ↓
continue
 ↓
review
 ↓
continue
```

## 8.13 `/opsx:verify`: structured validation

One of the most important commands in the Expanded set is:

```text
/opsx:verify
```

It compares the implementation with the change artifacts.

The current documentation describes three main dimensions of verification:

```text
COMPLETENESS
CORRECTNESS
COHERENCE
```

namely:

```text
Complétude
Correction
Cohérence
```

```mermaid
graph TD
    V[Verify]

    V --> C1[Completeness]
    V --> C2[Correctness]
    V --> C3[Coherence]

    C1 --> A[Tasks / Requirements / Scenarios]
    C2 --> B[Behavior matches specs]
    C3 --> C[Design matches implementation]
```

### Completeness

Verification specifically checks:

```text
Toutes les tâches sont-elles terminées ?

Tous les Requirements
ont-ils une implémentation ?

Les scénarios importants
sont-ils couverts ?
```

### Correctness

Verification examines:

```text
Le comportement implémenté
correspond-il à l'intention des specs ?

Les cas limites sont-ils gérés ?

Les erreurs correspondent-elles
au contrat défini ?
```

### Coherence

Finally:

```text
Le design annoncé
correspond-il à l'architecture réelle ?

Les conventions définies
dans le design sont-elles respectées ?
```

## 8.14 `verify` is not just running tests

It's important to distinguish between:

```text
TEST
```

and:

```text
VERIFY
```

A test might say:

```text
Le comportement codé fonctionne.
```

But `verify` also seeks to answer:

```text
Avons-nous codé
le bon comportement ?
```

Consider:

```text
Spec :
unknown GitHub account
→ reject
```

The code does:

```text
unknown GitHub account
→ create account
```

Tests can perfectly validate:

```text
account created successfully.
```

They are green.

But:

```text
Code
≠
Spec
```

`verify` specifically targets this kind of divergence.

```mermaid
graph TD
    C[Code]
    --> T[Tests]
    T --> A{Tests pass ?}

    A -->|Oui| V[Verify against specs]
    V --> B{Conforme ?}

    B -->|Oui| OK[Ready]
    B -->|Non| FIX[Correction]
```

## 8.15 `verify` does not automatically prevent archiving

Verification produces an analysis and warnings.

It may report:

```text
Scenario non testé
Design divergent
Task incomplète
Requirement partiellement implémenté
```

but the documentation specifies that `verify` does not necessarily block archiving; it provides the information needed to decide whether to fix before closing.

We can therefore have:

```text
VERIFY
    ↓
0 erreur critique
2 warnings
    ↓
Décision humaine
```

The final responsibility remains with the developer or team.

## 8.16 Why is `verify` not necessarily in Core?

The Core profile primarily aims to preserve:

```text
un workflow court
```

and:

```text
un faible nombre de commandes.
```

It's already possible in Core:

```text
de relire les artefacts
de lancer les tests
de contrôler le code
d'archiver
```

`verify` provides an additional agentic mechanism to perform this comparison in a structured way.

It becomes particularly useful for:

```text
les changements complexes
les grands projets
les agents autonomes
les reprises de changements
les revues avant archive
```

## 8.17 `/opsx:bulk-archive`

When multiple changes are developed in parallel, we might have:

```text
changes/
├── add-dark-mode/
├── fix-login/
├── add-user-avatar/
└── update-footer/
```

After several days, several of them are completed.

We could archive them:

```text
archive A
archive B
archive C
archive D
```

But OpenSpec provides:

```text
/opsx:bulk-archive
```

to handle multiple changes together.

The current documentation states that `bulk-archive`:

```text
identifie les changes terminés
valide les changes
détecte les conflits de specs
inspecte l'implémentation
archive les changes dans un ordre cohérent
```

```mermaid
graph TD
    A[Change A]
    B[Change B]
    C[Change C]

    A --> BA[Bulk Archive]
    B --> BA
    C --> BA

    BA --> X[Conflict Detection]
    X --> O[Ordering]
    O --> AR[Archive]
```

## 8.18 Why is `bulk-archive` particularly interesting with multiple agents?

Imagine:

```text
Agent A
    ↓
add-dark-mode

Agent B
    ↓
update-header

Agent C
    ↓
fix-login
```

Two changes might affect:

```text
specs/ui/
```

The current documentation shows that `bulk-archive` can detect this situation, examine what is actually implemented, and order the integration of the changes.

```mermaid
graph TD
    A[Agent A]
    --> C1[Change UI A]

    B[Agent B]
    --> C2[Change UI B]

    C1 --> BA[Bulk Archive]
    C2 --> BA

    BA --> X{Same specs?}
    X -->|Oui| R[Resolve order]
    X -->|Non| AR[Archive]
```

This becomes especially useful in:

```text
une équipe
un projet agentique
des branches parallèles
des changements longs
```

## 8.19 Agentic resolution still requires review

The documentation indicates that `bulk-archive` can inspect code to resolve certain conflicts and request confirmation before replacing spec content.

This does not mean:

```text
L'agent sait toujours
quel comportement métier
doit gagner.
```

Consider:

```text
Change A :
Session Timeout = 15 min

Change B :
Session Timeout = 60 min
```

If both changes are implemented partially or contradictorily, there is a functional decision to make.

No automatic mechanism can guarantee:

```text
15 minutes ?
60 minutes ?
autre valeur ?
```

We must therefore maintain:

```text
agent
    ↓
détection

humain
    ↓
arbitrage
```

## 8.20 `/opsx:onboard`

The command:

```text
/opsx:onboard
```

constitutes a pedagogical workflow.

It uses the actual project repository to perform a complete change while explaining the various steps.

The current documentation indicates it can:

```text
analyser le code
identifier une petite amélioration
créer un véritable change
écrire proposal/specs/design/tasks
implémenter le changement
vérifier
archiver
expliquer chaque étape
```

We can represent:

```mermaid
graph TD
    O[Onboard]

    O --> A[Analyze codebase]
    A --> B[Find small improvement]
    B --> C[Create change]
    C --> D[Proposal]
    D --> E[Specs]
    E --> F[Design]
    F --> G[Tasks]
    G --> H[Apply]
    H --> I[Verify]
    I --> J[Archive]
```

## 8.21 When to use `/opsx:onboard`?

This command is primarily intended for:

```text
à découvrir OpenSpec
```

or:

```text
à former un nouveau membre d'une équipe.
```

It can also be interesting in a course.

The student can see:

```text
un vrai besoin
```

transformed into:

```text
proposal
spec
design
tasks
code
archive
```

rather than studying each concept in isolation.

## 8.22 Configuring workflows

Workflows are configured with:

```bash
openspec config profile
```

The current CLI presents this command as an assistant that can modify, among other things:

```text
le mode de delivery
les workflows
ou les deux
```

The selected workflows are stored in the global configuration.

For example:

```bash
openspec config profile
```

allows for an interactive selection.

We can conceptually obtain:

```text
[x] propose
[x] explore
[x] apply
[x] update
[x] sync
[x] archive

[ ] new
[ ] continue
[ ] ff
[ ] verify
[ ] bulk-archive
[ ] onboard
```

Then select:

```text
[x] verify
[x] bulk-archive
```

if these commands are necessary.

The current documentation states that a custom selection can contain any subset of the available workflows.

## 8.23 The profile is global

The current profile configuration is a machine-wide OpenSpec global configuration; `openspec config` is documented as modifying the global configuration.

We can therefore have:

```text
Configuration globale
       ↓
Workflow selection
```

then this selection is used to generate the integrations for different projects.

This means that modifying the profile does not directly change:

```text
proposal.md
specs/
design.md
tasks.md
```

It mainly changes:

```text
les commandes
et skills
mis à disposition des agents.
```

## 8.24 `openspec update`

After modifying the workflow selection, it is necessary to update the project's integration files.

The command is:

```bash
openspec update
```

The current documentation specifies that it regenerates the files intended for AI tools based on:

```text
du profil courant
des workflows sélectionnés
du mode de delivery
```

The process becomes:

```mermaid
graph LR
    A[openspec config profile]
    --> B[Global configuration]

    B --> C[openspec update]

    C --> D[Agent commands]
    C --> E[Agent skills]
```

## 8.25 Why run `openspec update`?

Consider a project where only Core workflows are installed.

The agent has:

```text
propose
explore
apply
update
sync
archive
```

We activate:

```text
verify
```

in the profile.

The global configuration now knows that:

```text
verify = enabled
```

but the project files still need to be regenerated.

```text
openspec update
```

performs this synchronization.

```text
GLOBAL CONFIG
    ↓
verify enabled

PROJECT
    ↓
old generated files
```

then:

```text
openspec update
```

gives:

```text
PROJECT
    ↓
verify skill/command installed
```

## 8.26 `openspec update` and OpenSpec update

The command also refreshes the instruction files after a CLI update.

The current documentation recommends:

```bash
npm install -g @fission-ai/openspec@latest
openspec update
```

so that projects retrieve the latest versions of generated commands and skills.

Therefore, we must distinguish between:

```text
mettre à jour le logiciel OpenSpec
```

and:

```text
mettre à jour les fichiers OpenSpec
générés dans le projet.
```

## 8.27 Profile and delivery mode

The profile is not the only configuration influencing the generated files.

OpenSpec also distinguishes the **delivery mode**.

Depending on the tool, OpenSpec can install:

```text
Skills
```

or:

```text
Commands
```

or both.

The current documentation explains that not all tools consume OpenSpec in the same way: some use slash commands, others primarily use skills.

We can represent:

```mermaid
graph TD
    C[Configuration]

    C --> P[Profile]
    C --> D[Delivery]

    P --> W[Quels workflows ?]
    D --> F[Sous quelle forme ?]
```

The profile therefore responds to:

```text
QUOI installer ?
```

The delivery responds to:

```text
COMMENT le fournir à l'agent ?
```

## 8.28 Command syntax may vary by agent

In this course, we use the canonical notation:

```text
/opsx:propose
```

But the current documentation specifies that the exact syntax depends on the assistant.

For example, some integrations use:

```text
/opsx:propose
```

others:

```text
/opsx-propose
```

and some tools relying solely on skills still use a different syntax.

Therefore, we must distinguish:

```text
ID du workflow
```

from:

```text
syntaxe utilisée
dans un agent particulier.
```

In this course, we will maintain:

```text
/opsx:<workflow>
```

as the conceptual notation.

## 8.29 Core vs Expanded: creation granularity

The most important difference concerns the creation of a change.

### Core

```text
/opsx:propose
```

produces:

```text
Change
Proposal
Specs
Design
Tasks
```

### Expanded

```text
/opsx:new
```

produces:

```text
Change
```

then:

```text
/opsx:continue
```

allows:

```text
Artifact 1
```

then:

```text
Artifact 2
```

etc.

or:

```text
/opsx:ff
```

allows for quickly generating the entire set.

```mermaid
graph TD
    A[Need]

    A --> CORE[Core]
    CORE --> P[Propose]
    P --> ALL[All Planning Artifacts]

    A --> EXP[Expanded]
    EXP --> N[New]

    N --> C[Continue]
    C --> ONE[One Artifact]

    N --> FF[FF]
    FF --> ALL2[All Planning Artifacts]
```

## 8.30 Core vs Expanded: human control

We can also compare the number of validation points.

### Core

```text
Need
 ↓
Propose
 ↓
Review all
 ↓
Apply
```

### Expanded

```text
Need
 ↓
New
 ↓
Proposal
 ↓
Review
 ↓
Specs
 ↓
Review
 ↓
Design
 ↓
Review
 ↓
Tasks
 ↓
Review
 ↓
Apply
```

The second workflow allows for more control.

But it also introduces:

```text
plus de commandes
plus d'interactions
plus de temps
```

Therefore, we should avoid believing:

```text
plus de cérémonies
=
meilleur logiciel.
```

The right workflow is the one that provides **sufficient control relative to the risk of the change**.

## 8.31 Progressive rigor applied to the workflow

We have already seen the principle:

```text
progressive rigor
```

for writing specs.

We can apply the same idea to the workflow.

```mermaid
graph LR
    A[Faible risque]
    --> B[Core]
    --> C[Expanded partiel]
    --> D[Expanded contrôlé]
    --> E[Risque élevé]
```

### Low risk

```text
/opsx:propose
/opsx:apply
/opsx:archive
```

### Medium risk

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:verify
/opsx:archive
```

### High risk

```text
/opsx:explore
/opsx:new
/opsx:continue
/opsx:continue
/opsx:continue
/opsx:apply
/opsx:verify
/opsx:archive
```

You can use just the Expanded commands you need.

The CLI allows you to select only the necessary workflows.

## 8.32 Example: Simple bug fix

Problem:

```text
Le bouton Cancel
ne ferme plus la fenêtre.
```

It would probably be excessive to do:

```text
new
continue
review
continue
review
continue
review
continue
verify
bulk-archive
```

We can instead do:

```text
/opsx:propose fix-cancel-button
        ↓
/opsx:apply
        ↓
/opsx:archive
```

The Core workflow is sufficient.

## 8.33 Example: Medium feature

Consider:

```text
Ajouter GitHub OAuth.
```

We can use:

```text
/opsx:explore
```

if we need to understand the existing system.

Then:

```text
/opsx:propose add-github-auth
```

Review.

Then:

```text
/opsx:apply
```

If we have `verify` available:

```text
/opsx:verify
```

then:

```text
/opsx:archive
```

This amounts to using Core with one command from the Expanded profile.

```mermaid
graph LR
    E[Explore]
    --> P[Propose]
    --> A[Apply]
    --> V[Verify]
    --> R[Archive]
```

## 8.34 Example: Complex architectural change

Consider:

```text
Migrer l'application
d'un système RBAC
vers un système ABAC.
```

We might prefer:

```text
/opsx:explore
```

to analyze:

```text
permissions existantes
rôles
règles métier
API
base de données
tests
```

Then:

```text
/opsx:new migrate-rbac-to-abac
```

Then:

```text
/opsx:continue
```

to create the proposal.

Review.

Then:

```text
/opsx:continue
```

for the specs.

Review.

Then:

```text
/opsx:continue
```

for the design.

Architectural review.

Then:

```text
/opsx:continue
```

for the tasks.

Finally:

```text
/opsx:apply
```

then:

```text
/opsx:verify
```

and:

```text
/opsx:archive
```

```mermaid
graph TD
    E[Explore]
    --> N[New]
    --> P[Proposal]
    --> PR[Review]
    --> S[Specs]
    --> SR[Review]
    --> D[Design]
    --> DR[Architecture Review]
    --> T[Tasks]
    --> A[Apply]
    --> V[Verify]
    --> R[Archive]
```

## 8.35 Example: Multiple agents

Consider three agents working in parallel:

```text
Agent A
    ↓
add-github-auth

Agent B
    ↓
add-dark-mode

Agent C
    ↓
fix-payment-timeout
```

Each agent can work on its own change.

```mermaid
graph TD
    A[Agent A]
    --> C1[Change A]

    B[Agent B]
    --> C2[Change B]

    C[Agent C]
    --> C3[Change C]

    C1 --> BA[Bulk Archive]
    C2 --> BA
    C3 --> BA
```

Once the changes are complete:

```text
/opsx:bulk-archive
```

can help finalize them collectively, especially when multiple changes affect shared specs.

The Expanded commands are particularly useful here.

## 8.36 Example: Team onboarding

A new developer joins the project.

Instead of explaining only:

```text
Voici OpenSpec.

Lis la documentation.
```

we can activate:

```text
onboard
```

then use:

```text
/opsx:onboard
```

The agent makes a small real change while explaining each step.

We get:

```text
Learning by doing
```

rather than:

```text
Learning only by reading.
```

## 8.37 Custom workflow: Select only what you need

One benefit of the current configuration is that it's not necessary to activate all additional commands.

Consider a team that perfectly uses:

```text
propose
```

but wants to benefit from:

```text
verify
```

and:

```text
bulk-archive.
```

They can keep the fast workflow while adding these two mechanisms.

Conceptually:

```text
CORE
+
VERIFY
+
BULK ARCHIVE
```

Workflow selection can be customized via `openspec config profile`.

We can therefore have:

```text
propose
explore
apply
update
sync
archive
verify
bulk-archive
```

without necessarily using:

```text
new
continue
ff
onboard
```

The workflow is therefore **composable**.

## 8.38 Core and Expanded use the same specification format

A possible confusion would be to believe:

```text
Core
    ↓
spec légère

Expanded
    ↓
spec différente
```

This is not the principle.

Profiles mainly define:

```text
les workflows
disponibles pour l'agent.
```

The concepts remain:

```text
proposal
specs
design
tasks
change
archive
```

Both Core and Expanded workflows can use the same `spec-driven` schema.

We can represent:

```text
CORE
       \
        \
         → mêmes artefacts OpenSpec
        /
EXPANDED
```

The difference lies mainly in:

```text
la manière
dont nous les créons
et les manipulons.
```

## 8.39 Profile and Schema are two distinct concepts

It's also important to distinguish:

```text
PROFILE
```

and:

```text
SCHEMA.
```

### Profile

Determines:

```text
quels workflows sont disponibles.
```

For example:

```text
propose
apply
verify
archive
```

### Schema

Determines rather:

```text
quels artefacts composent
un changement
et leurs dépendances.
```

For example:

```text
proposal
    ↓
specs
    ↓
design
    ↓
tasks
```

The file:

```text
openspec/config.yaml
```

can define the schema used for changes, while `openspec config profile` configures the workflow selection.

```mermaid
graph TD
    O[OpenSpec]

    O --> P[Profile]
    O --> S[Schema]

    P --> P1[Available Commands]
    S --> S1[Artifact Graph]
```

This distinction is very important.

## 8.40 Example: Profile vs Schema

Consider:

```yaml
schema: spec-driven
```

The schema defines:

```text
proposal
specs
design
tasks
```

We can use this schema with:

```text
Core
```

and create artifacts with:

```text
/opsx:propose
```

or with:

```text
Expanded
```

and do:

```text
/opsx:new
/opsx:continue
/opsx:continue
...
```

The resulting documentation can be very similar.

The difference is the process used to build it.

## 8.41 Profile and agent

The profile also determines which workflows will be installed for the configured AI tools.

The current documentation states that OpenSpec generates the skills or commands corresponding to the selected workflows for each tool.

For example:

```text
Profile
    ↓
verify enabled
```

may trigger the generation of a skill corresponding to:

```text
openspec-verify-change
```

if the tool consumes skills.

We obtain:

```mermaid
graph LR
    P[Profile]
    --> W[Selected Workflows]
    --> G[Generated Instructions]
    --> A[Agent]
```

Thus, the profile directly influences the OpenSpec capabilities presented to the agent.

## 8.42 Anti-pattern: enabling all commands without reason

It might be tempting to systematically enable:

```text
new
continue
ff
verify
bulk-archive
onboard
...
```

simply because:

```text
plus de commandes
semble mieux.
```

But this increases:

```text
le nombre de concepts
le nombre de choix
la complexité d'apprentissage
```

without necessarily adding value on a small project.

We can call this anti-pattern:

```text
Workflow Overload
```

A simpler approach is:

```text
Commencer Core
      ↓
Identifier une limite réelle
      ↓
Ajouter le workflow correspondant.
```

For example:

```text
Besoin de contrôle progressif
    ↓
new + continue

Besoin de validation structurée
    ↓
verify

Beaucoup de changes parallèles
    ↓
bulk-archive
```

## 8.43 Anti-pattern: using `continue` for every minor change

Consider:

```text
Corriger une faute
dans un message d'erreur.
```

Doing:

```text
new
continue
review
continue
review
continue
review
continue
apply
verify
archive
```

may be disproportionate.

Spec-Driven Development should not become:

```text
Process-Driven Development.
```

The goal remains to reduce errors and ambiguities, not to maximize the number of ceremonies.

## 8.44 Anti-pattern: using `ff` without reviewing the artifacts

`ff` allows for quick generation of:

```text
proposal
specs
design
tasks
```

But:

```text
fast-forward
```

does not mean:

```text
automatic approval.
```

After:

```text
/opsx:ff
```

it is always necessary to examine the artifacts before requesting:

```text
/opsx:apply.
```

Otherwise:

```text
new
 ↓
ff
 ↓
apply
```

becomes almost:

```text
prompt
 ↓
agent
 ↓
code.
```

The benefit of Spec-Driven Development would be reduced.

## 8.45 Anti-pattern: treating `verify` as formal proof

The command:

```text
/opsx:verify
```

is executed by the agent.

It can identify:

```text
des oublis
des divergences
des scénarios non couverts
des incohérences de design
```

but it does not constitute:

```text
une preuve mathématique
de correction du logiciel.
```

It complements:

```text
tests
CI
revue de code
analyse statique
audit
validation humaine
```

it does not replace it.

We can represent:

```mermaid
graph TD
    Q[Quality]

    Q --> T[Tests]
    Q --> C[CI]
    Q --> R[Code Review]
    Q --> V[OPSX Verify]
    Q --> H[Human Validation]
```

## 8.46 Anti-pattern: confusing `sync` and `update`

These two terms can be confusing.

### `/opsx:update`

```text
Update the change plan
```

meaning to modify:

```text
proposal
spec
design
tasks
```

when our understanding evolves.

### `/opsx:sync`

```text
Sync delta specs
```

meaning to merge:

```text
change/specs/
```

into:

```text
openspec/specs/
```

We can retain:

```text
UPDATE
    ↓
Change evolves

SYNC
    ↓
Main specs evolve
```

## 8.47 Anti-pattern: modifying the profile but forgetting `openspec update`

Consider:

```bash
openspec config profile
```

then we enable:

```text
verify
```

but we do not run:

```bash
openspec update
```

The global profile has evolved, but the project may still contain the old integration files.

The current CLI explicitly states that selections must be applied to the project files via `openspec update`, unless they are applied immediately from the interactive configuration assistant.

Therefore, we must retain:

```text
CONFIGURE
    ↓
openspec config profile

APPLY TO PROJECT
    ↓
openspec update
```

## 8.48 Anti-pattern: assuming slash commands are universal

In this course:

```text
/opsx:verify
```

is a canonical notation.

However, depending on the tool, the actual command may differ. Current documentation provides examples of variations across assistants and also distinguishes tools based solely on skills.

Therefore, we should not conclude:

```text
La commande n'existe pas
```

simply because:

```text
/opsx:verify
```

is not recognized textually in a given assistant.

We must verify:

```text
le mode d'intégration
de cet outil.
```

## 8.49 How to choose your workflow?

We can build a decision tree.

```mermaid
flowchart TD
    A[Nouveau changement]
    --> B{Besoin bien compris ?}

    B -->|Non| C[Explore]
    B -->|Oui| D{Besoin de contrôler chaque artefact ?}

    C --> D

    D -->|Non| E[Propose]
    D -->|Oui| F[New]

    F --> G{Artefacts un par un ?}

    G -->|Oui| H[Continue]
    G -->|Non| I[FF]

    E --> J[Apply]
    H --> J
    I --> J

    J --> K{Changement sensible ou complexe ?}

    K -->|Oui| L[Verify]
    K -->|Non| M[Archive]

    L --> M
```

## 8.50 Simple selection rule

We can retain four levels.

### Level 1 — Simple

```text
PROPOSE
APPLY
ARCHIVE
```

Use for:

```text
petites fonctionnalités
bugs simples
changements locaux
```

### Level 2 — Exploratory

```text
EXPLORE
PROPOSE
APPLY
ARCHIVE
```

Use when:

```text
la solution n'est pas claire
la cause d'un bug est inconnue
plusieurs options existent
```

### Level 3 — Controlled

```text
EXPLORE
NEW
CONTINUE
CONTINUE
CONTINUE
APPLY
VERIFY
ARCHIVE
```

Use for:

```text
sécurité
architecture
migration
API publique
données critiques
```

### Level 4 — Parallel

```text
NEW / FF
APPLY
VERIFY
        ↘
          BULK ARCHIVE
        ↗
NEW / FF
APPLY
VERIFY
```

Use for:

```text
équipes
plusieurs agents
nombreux changes parallèles
```

## 8.51 Comparison table

| Need | Core | Expanded |
|---|--:|--:|
| Simple workflow | Excellent | Possible but often unnecessary |
| Low learning curve | Yes | Less |
| One-step creation | `/opsx:propose` | `/opsx:new` + `/opsx:ff` |
| Artifact-by-artifact creation | Not necessary | `/opsx:continue` |
| Structured verification | Manual / standard tools | `/opsx:verify` |
| Multiple archiving | Not specialized | `/opsx:bulk-archive` |
| Guided training | Not specialized | `/opsx:onboard` |
| Fine control | Medium | High |
| Simple project | Very well suited | Often excessive |
| Complex project | Possible | Very well suited |

The command differences correspond to the current distribution between the Core profile and the additional workflows documented by OpenSpec.

## 8.52 The workflow is not a property of the change

It's also important to understand that:

```text
le change
```

is not fundamentally different depending on whether it was produced with Core or Expanded.

We can end up with:

```text
openspec/changes/add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
```

in both cases.

### Core

```text
propose
    ↓
artefacts
```

### Expanded

```text
new
    ↓
continue / ff
    ↓
artefacts
```

The workflow therefore describes:

```text
comment nous travaillons
```

and not necessarily:

```text
une catégorie différente
de changement.
```

## 8.53 The workflow as a human-agent collaboration interface

We can ultimately consider workflows as different levels of autonomy granted to the agent.

### Core

```text
Humain :
Voici le changement.

Agent :
Je prépare le plan complet.
```

### Expanded with `continue`

```text
Humain :
Crée le changement.

Agent :
Change créé.

Humain :
Crée le prochain artefact.

Agent :
Proposal créé.

Humain :
Je le valide.

Humain :
Continue.
```

We can therefore represent:

```mermaid
graph LR
    A[Core]
    --> B[Autonomie agent plus forte]

    C[Continue workflow]
    --> D[Points de contrôle humains plus fréquents]
```

This is not necessarily:

```text
plus d'IA
```

or:

```text
moins d'IA.
```

It's mainly:

```text
une granularité différente
de collaboration.
```

## 8.54 Complete example: same functionality, two workflows

Consider:

```text
Ajouter GitHub Authentication.
```

### Core version

```text
/opsx:explore
```

Analyze existing system.

Then:

```text
/opsx:propose add-github-auth
```

Create:

```text
proposal
specs
design
tasks
```

Human review.

Then:

```text
/opsx:apply
```

Finally:

```text
/opsx:archive
```

We have:

```mermaid
graph LR
    A[Explore]
    --> B[Propose]
    --> C[Review]
    --> D[Apply]
    --> E[Archive]
```

### Expanded version

```text
/opsx:explore
```

Then:

```text
/opsx:new add-github-auth
```

Then:

```text
/opsx:continue
```

Create proposal.

Review.

Then:

```text
/opsx:continue
```

Create specs.

Review.

Then:

```text
/opsx:continue
```

Create design.

Review.

Then:

```text
/opsx:continue
```

Create tasks.

Then:

```text
/opsx:apply
```

Then:

```text
/opsx:verify
```

Then:

```text
/opsx:archive
```

```mermaid
graph LR
    A[Explore]
    --> B[New]
    --> C[Proposal]
    --> D[Specs]
    --> E[Design]
    --> F[Tasks]
    --> G[Apply]
    --> H[Verify]
    --> I[Archive]
```

The final product can be identical.

The difference mainly lies in:

```text
le contrôle du processus.
```

## 8.55 Summary of Core commands

```text
EXPLORE
    ↓
Comprendre

PROPOSE
    ↓
Créer et planifier

APPLY
    ↓
Implémenter

UPDATE
    ↓
Réviser le plan

SYNC
    ↓
Mettre à jour les specs principales

ARCHIVE
    ↓
Terminer
```

The current Core profile contains exactly these six workflows.

## 8.56 Summary of Expanded commands

```text
NEW
    ↓
Créer uniquement le change

CONTINUE
    ↓
Créer le prochain artefact

FF
    ↓
Créer tous les artefacts rapidement

VERIFY
    ↓
Comparer artefacts et implémentation

BULK-ARCHIVE
    ↓
Archiver plusieurs changes

ONBOARD
    ↓
Apprendre par un workflow guidé
```

These six commands currently constitute the additional documented set by OpenSpec.

## 8.57 Conceptual summary

We can summarize the difference as follows:

```text
CORE
    ↓
OpenSpec choisit
un chemin simple
et produit rapidement
le plan complet.
```

versus:

```text
EXPANDED
    ↓
Le développeur contrôle
plus précisément
le déroulement du workflow.
```

```mermaid
graph TD
    O[OpenSpec]

    O --> CORE[Core]
    O --> EXP[Expanded]

    CORE --> C1[Simple]
    CORE --> C2[Fast]
    CORE --> C3[Default]

    EXP --> E1[Granular]
    EXP --> E2[Controlled]
    EXP --> E3[Parallel]
```

## Conclusion

OpenSpec offers multiple levels of control to adapt Spec-Driven Development to the actual complexity of a project.

The profile:

```text
core
```

is the default choice and currently provides:

```text
explore
propose
apply
update
sync
archive
```

It is particularly well-suited for:

```text
aux usages quotidiens
aux petites et moyennes fonctionnalités
aux bugs
aux développeurs découvrant OpenSpec.
```

The additional workflows:

```text
new
continue
ff
verify
bulk-archive
onboard
```

allow for greater control over:

```text
la création des artefacts
la validation intermédiaire
la vérification de conformité
le travail parallèle
l'apprentissage.
```

The main difference can be summarized as:

```text
CORE

"Je sais ce que je veux.
Prépare le changement."
```

versus:

```text
EXPANDED

"Construisons le changement
progressivement
et validons chaque étape."
```

Therefore, the choice of workflow should be proportional to:

```text
à la complexité
+
au risque
+
au besoin de contrôle
+
au nombre d'acteurs.
```

A good general rule is:

```text
Commencer simplement.
```

Then:

```text
Ajouter du contrôle
lorsqu'un problème concret
le justifie.
```

We can ultimately represent:

```mermaid
flowchart LR
    A[Simple change]
    --> B[Core]

    C[Unclear change]
    --> D[Core + Explore]

    E[Critical change]
    --> F[Expanded + Continue + Verify]

    G[Parallel changes]
    --> H[Expanded + Bulk Archive]

    I[Learning OpenSpec]
    --> J[Expanded + Onboard]
```

The workflow is therefore not an end in itself.

It lets us adjust **how closely the developer, OpenSpec and the AI agent work together**.

In the next chapter, we will examine **OpenSpec and AI agents** in detail: how specifications provide a persistent context for Codex, Claude Code, Cursor, and other agents, how to switch agents or sessions without losing project decisions, and how to organize development involving multiple agents on the same repository.

---
# 10. OpenSpec, Git, and Documentation

In previous chapters, we have studied OpenSpec as a way to structure:

```text
l'intention
    ↓
les Requirements
    ↓
le design
    ↓
les tâches
    ↓
l'implémentation
```

But these pieces of information only have long-term value if they become part of the **project's heritage**.

OpenSpec explicitly recommends versioning the directory:

```text
openspec/
```

with Git. Specs, active changes, and archived changes belong to the project's history and must be kept alongside the code they describe. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md?utm_source=chatgpt.com "OpenSpec/docs/faq.md at main · Fission-AI ..."))

We can therefore envision a repository containing:

```text
project/
├── src/
├── tests/
├── docs/
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   └── changes/
└── .git/
```

The repository no longer stores only:

```text
le résultat technique
```

but also part of:

```text
l'intention
+
les décisions
+
l'évolution fonctionnelle.
```

```mermaid
graph TD
    G[Git Repository]

    G --> C[Code]
    G --> T[Tests]
    G --> D[Documentation]
    G --> O[OpenSpec]

    O --> S[Specs]
    O --> CH[Changes]
    O --> A[Archives]
```

OpenSpec and Git therefore play different but complementary roles.

Git primarily helps us understand:

```text
ce qui a changé dans les fichiers
```

while OpenSpec makes it easier to find:

```text
pourquoi le changement existe
et
quel comportement il devait produire.
```

---

## 10.1 Why Version `openspec/` with Git?

OpenSpec recommends committing:

```text
openspec/
```

alongside the rest of the project. In an existing project, its documentation explicitly states that specs and archives should live in version control alongside the code they describe. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

We then obtain:

```text
commit
│
├── code
├── tests
├── specs
├── proposal
├── design
└── tasks
```

Take a change:

```text
add-github-auth
```

The commit can contain:

```text
src/auth/github.py
tests/auth/test_github.py

openspec/
└── changes/
    └── add-github-auth/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── authentication/
                └── spec.md
```

A developer can therefore simultaneously examine:

```text
le changement fonctionnel
```

and:

```text
le changement technique.
```

```mermaid
graph LR
    A[Change]
    --> O[OpenSpec artifacts]

    A --> C[Code diff]
    A --> T[Test diff]

    O --> R[Review]
    C --> R
    T --> R
```

---

## 10.2 Git Preserves Changes, OpenSpec Preserves Intent

Consider a Git diff:

```diff
-SESSION_TIMEOUT = 1800
+SESSION_TIMEOUT = 900
```

Git perfectly tells us:

```text
1800
    ↓
900
```

But it doesn't necessarily tell us:

```text
Pourquoi avons-nous réduit
la session à 15 minutes ?
```

A Delta Spec might indicate:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 15 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

And the `proposal.md` might explain:

```text
La durée de session doit être réduite
pour répondre à la nouvelle politique
de sécurité.
```

We therefore have:

```text
Git
    ↓
WHAT CHANGED IN FILES

OpenSpec
    ↓
WHY + WHAT SHOULD CHANGE IN BEHAVIOR
```

```mermaid
graph TD
    CHANGE[Évolution]

    CHANGE --> G[Git]
    CHANGE --> O[OpenSpec]

    G --> G1[Diff technique]
    O --> O1[Intention]
    O --> O2[Comportement]
    O --> O3[Décisions]
```

---

## 10.3 OpenSpec Does Not Replace Git

It would be incorrect to think:

```text
Nous utilisons OpenSpec
donc Git devient inutile.
```

OpenSpec is not a version control system.

Git continues to manage:

```text
commits
branches
merges
tags
historique des fichiers
diffs
```

OpenSpec adds artifacts **to be versioned by Git**. OpenSpec's documentation explicitly treats specs, changes, and archives as part of the project's history. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md?utm_source=chatgpt.com "OpenSpec/docs/faq.md at main · Fission-AI ..."))

We can summarize:

```text
Git
    ↓
versionne

OpenSpec
    ↓
structure certaines informations
versionnées par Git.
```

---

## 10.4 OpenSpec Does Not Replace Documentation Either

Another mistake would be to think:

```text
Nous avons openspec/specs/
donc nous pouvons supprimer docs/.
```

An OpenSpec specification has a specific role:

```text
décrire le comportement attendu
du système.
```

Traditional documentation may serve many other purposes:

```text
guide utilisateur
guide d'installation
documentation d'exploitation
documentation d'API
tutoriel
runbook
manuel administrateur
architecture générale
procédures d'incident
```

We can therefore keep:

```text
docs/
```

and:

```text
openspec/
```

together.

```mermaid
graph TD
    P[Project Knowledge]

    P --> OS[OpenSpec]
    P --> DOC[Documentation]

    OS --> B[Behavioral contract]
    OS --> E[Change history]

    DOC --> U[User guides]
    DOC --> OPS[Operations]
    DOC --> API[API documentation]
    DOC --> ARCH[Architecture documentation]
```

---

## 10.5 Difference Between Spec and Documentation

Consider a password reset function.

### User Documentation

```text
Pour réinitialiser votre mot de passe,
cliquez sur "Mot de passe oublié",
puis suivez le lien envoyé par email.
```

This documentation explains:

```text
comment utiliser le système.
```

### Spec

```markdown
### Requirement: Reset Token Expiration

The system SHALL reject a password-reset token
15 minutes after issuance.

#### Scenario: Expired token

- GIVEN a reset token issued at least 15 minutes ago
- WHEN the token is submitted
- THEN the password-reset request SHALL be rejected
```

The spec defines:

```text
le contrat comportemental.
```

We therefore have:

```text
Documentation
    ↓
Comment comprendre / utiliser ?

Specification
    ↓
Que doit garantir le système ?
```

---

## 10.6 Living Documentation

One of the goals of Spec-Driven Development is to limit the classic phenomenon:

```text
Documentation
    ↓
écrite une fois
    ↓
code évolue
    ↓
documentation non mise à jour
    ↓
documentation fausse.
```

OpenSpec progressively builds specs as changes occur: Delta Specs are merged into main specs during synchronization or archiving. Main specs then describe the new functional reality. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

```mermaid
graph LR
    A[Spec N]
    --> B[Change]
    --> C[Implementation]
    --> D[Archive]
    --> E[Spec N+1]
```

Thus, functional documentation evolves with:

```text
les changements réels du projet.
```

OpenSpec precisely presents this loop as:

```text
current specs
    ↓
change
    ↓
implementation
    ↓
archive
    ↓
updated specs.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

## 10.7 Source of Truth and Historical Documentation

OpenSpec distinguishes two types of information.

### `openspec/specs/`

Describes:

```text
comment le système
doit fonctionner actuellement.
```

OpenSpec refers to this directory as the **source of truth**. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

### `openspec/changes/archive/`

Describes:

```text
comment nous sommes arrivés
à cet état.
```

When a change is archived, its directory is preserved in the history while its Delta Specs are incorporated into main specs. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

We obtain:

```mermaid
graph TD
    S[specs/]
    --> NOW[État actuel]

    A[changes/archive/]
    --> HISTORY[Historique des transformations]
```

The difference is fundamental:

```text
SPEC
    ↓
État

ARCHIVE
    ↓
Histoire
```

---

## 10.8 Why Archiving Is Interesting

Consider the current spec:

```markdown
### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate using an associated GitHub identity.
```

This spec explains:

```text
ce qui est vrai aujourd'hui.
```

But we might want to know:

```text
Pourquoi GitHub a-t-il été ajouté ?

Pourquoi n'avons-nous pas créé automatiquement
les comptes ?

Pourquoi les tokens ne sont-ils pas conservés ?
```

We can then consult:

```text
openspec/changes/archive/
└── 2026-08-13-add-github-auth/
    ├── proposal.md
    ├── design.md
    ├── tasks.md
    └── specs/
```

OpenSpec precisely preserves archived changes as historical trace after their integration into the source of truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

We thus have:

```text
spec
    ↓
WHAT IS TRUE

archive
    ↓
WHY DID IT BECOME TRUE
```

---

## 10.9 Git Log and OpenSpec Archive

Assume:

```bash
git log
```

We obtain:

```text
a51ce90 Add GitHub callback
3bfc991 Add OAuth tests
7e42abc Add GitHub account association
...
```

This information is useful.

But searching for the overall intention may require multiple commits.

The OpenSpec archive, on the other hand, groups changes around a functional unit:

```text
add-github-auth
```

with:

```text
proposal
spec
design
tasks.
```

We obtain two historical axes:

```mermaid
graph TD
    HISTORY[Historique projet]

    HISTORY --> G[Git history]
    HISTORY --> O[OpenSpec archive]

    G --> G1[Commits]
    G --> G2[File evolution]

    O --> O1[Intentions]
    O --> O2[Requirements]
    O --> O3[Technical decisions]
```

---

# 10.10 OpenSpec and Git Branches

An OpenSpec change can naturally be developed on a Git branch.

For example:

```bash
git switch -c feature/github-auth
```

then:

```text
/opsx:propose add-github-auth
```

The branch contains:

```text
code
+
tests
+
artefacts OpenSpec.
```

Conceptually:

```text
feature/github-auth
│
├── src/...
├── tests/...
└── openspec/changes/add-github-auth/
```

We can then merge together:

```text
l'intention
+
la spécification
+
l'implémentation.
```

---

## 10.11 OpenSpec Change and Git Branch Are Not the Same Thing

It may be tempting to equate:

```text
1 change OpenSpec
=
1 branche Git
```

This association is often practical, but the two concepts are not equivalent.

### Git Branch

Essentially represents:

```text
une ligne de développement
et un ensemble de modifications de fichiers.
```

### OpenSpec Change

Represents:

```text
une intention fonctionnelle
ou technique structurée.
```

We can have:

```text
une branche
+
plusieurs changes
```

or in some workflows:

```text
un change long
+
plusieurs branches successives.
```

We must therefore remember:

```text
Git branch
    ↓
organisation technique des modifications

OpenSpec change
    ↓
organisation sémantique d'une évolution.
```

---

# 10.12 OpenSpec and Pull Requests

The Pull Request constitutes a particularly interesting place to associate Git and OpenSpec.

Without OpenSpec, a review might begin with:

```text
Voici 37 fichiers modifiés.
```

The reviewer must reconstruct:

```text
l'objectif
le périmètre
les règles métier
les choix techniques.
```

With OpenSpec, they can begin with:

```text
proposal.md
```

then:

```text
Delta Specs
```

then:

```text
design.md
```

and finally:

```text
code + tests.
```

We can organize the review like this:

```mermaid
graph LR
    P[Proposal]
    --> S[Specs]
    --> D[Design]
    --> C[Code]
    --> T[Tests]
```

The Pull Request then becomes a review of:

```text
l'intention
+
la solution.
```

---

## 10.13 Recommended Review Order

An effective way to review a change is:

### 1. Proposal

Question:

```text
Résolvons-nous le bon problème ?
```

### 2. Scope

Question:

```text
Le périmètre est-il correct ?
```

### 3. Specs

Question:

```text
Le comportement futur
est-il correctement défini ?
```

### 4. Design

Question:

```text
L'approche technique
est-elle acceptable ?
```

### 5. Tasks

Question:

```text
Le plan semble-t-il complet ?
```

### 6. Code

Question:

```text
L'implémentation réalise-t-elle
le design et les specs ?
```

### 7. Tests

Question:

```text
Les comportements critiques
sont-ils effectivement vérifiés ?
```

This avoids starting immediately with:

```text
Pourquoi cette fonction fait-elle 42 lignes ?
```

before even knowing:

```text
si la fonctionnalité implémentée
est celle que nous souhaitons.
```

---

## 10.14 Functional and Technical Reviews

OpenSpec also allows separating two types of reviews.

### Functional Review

It primarily focuses on:

```text
proposal
specs
scenarios.
```

It can be conducted by:

```text
product owner
expert métier
développeur
security officer
client
```

depending on the context.

### Technical Review

It focuses more on:

```text
design
tasks
code
tests.
```

Therefore, we can have:

```mermaid
graph TD
    CHANGE[Change]

    CHANGE --> F[Functional Review]
    CHANGE --> T[Technical Review]

    F --> P[Proposal]
    F --> S[Specs]

    T --> D[Design]
    T --> C[Code]
    T --> TEST[Tests]
```

This allows someone who doesn't master all the code to still participate in validating the functional contract.

---

## 10.15 Review Before Code

One major benefit of Spec-Driven Development becomes apparent here.

Suppose the agent proposes:

```markdown
### Requirement: Unknown GitHub Identity

The system SHALL automatically create
a local account for an unknown GitHub identity.
```

The product owner responds:

```text
Non.

Les comptes doivent être créés
uniquement par invitation.
```

The correction costs:

```text
quelques lignes de Markdown.
```

If this decision is only discovered after:

```text
migration SQL
endpoint
frontend
tests
code OAuth
```

the cost is much higher.

Therefore, we aim for:

```text
Erreur fonctionnelle
    ↓
détectée avant l'implémentation
```

rather than:

```text
Erreur fonctionnelle
    ↓
détectée après 2 000 lignes de code.
```

---

# 10.16 Versioning Specs with Code

An important functional change should ideally update:

```text
spec
```

and:

```text
code.
```

For example:

```text
Session Timeout
30 min
    ↓
15 min
```

A commit or PR can contain:

```diff
openspec/changes/change-session-timeout/specs/authentication/spec.md

- 30 minutes
+ 15 minutes
```

and:

```diff
src/config/session.py

-SESSION_TIMEOUT = 1800
+SESSION_TIMEOUT = 900
```

We have:

```text
Functional diff
    ↓
OpenSpec

Implementation diff
    ↓
Code.
```

This proximity facilitates review.

---

## 10.17 Spec Drift Problem

A significant issue arises when:

```text
Code
```

and:

```text
Specs
```

evolve separately.

Consider:

```text
Spec
    ↓
Session = 30 minutes

Code
    ↓
Session = 15 minutes
```

We have:

```text
SPEC DRIFT.
```

OpenSpec recommends reconciling the artifacts and code before archiving: specs should honestly reflect what is actually delivered, since their content then becomes the new source of truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "OpenSpec/docs/editing-changes.md at main"))

```mermaid
graph TD
    S[Spec]
    C[Code]

    S --> V{Correspondance ?}
    C --> V

    V -->|Oui| A[Archive]
    V -->|Non| R[Reconcile]
```

---

## 10.18 Two Types of Spec Drift

Two situations need to be distinguished.

### The Code Is Incorrect

```text
Spec
    ↓
bonne

Code
    ↓
mauvais
```

Solution:

```text
corriger le code.
```

### The Spec Has Become Outdated

```text
Nouvelle décision correcte
    ↓
code mis à jour

Spec
    ↓
ancienne décision.
```

Solution:

```text
corriger la spec.
```

OpenSpec specifically recommends making the spec conform to the decided reality before archiving, rather than silently archiving unsynchronized artifacts. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "OpenSpec/docs/editing-changes.md at main"))

---

# 10.19 Tests and Specs

Tests and specs also play different roles.

### Spec

Defines:

```text
ce qui doit être vrai.
```

### Test

Verifies:

```text
qu'une propriété particulière
est vraie dans l'implémentation.
```

We can represent:

```mermaid
graph LR
    S[Spec]
    --> T[Test]

    C[Code]
    --> T

    T --> R{Conforme ?}
```

Consider:

```markdown
### Requirement: Expired Reset Token

The system SHALL reject a password-reset token
after 15 minutes.
```

A test can be:

```python
def test_expired_reset_token_is_rejected():
    token = create_token(age_minutes=16)

    response = reset_password(token)

    assert response.is_rejected()
```

The spec constitutes:

```text
le contrat.
```

The test constitutes:

```text
une vérification exécutable du contrat.
```

---

## 10.20 A Test Is Not a Complete Documentation of the Requirement

It might be tempting to say:

```text
Les tests documentent déjà le système.
```

Tests can indeed provide a lot of information.

But they are generally written at a more technical level.

Consider:

```python
def test_unknown_user_returns_404():
    ...
```

This test indicates a behavior.

But a spec can provide more context:

```markdown
### Requirement: Unknown User

The API SHALL return HTTP 404
when the requested user does not exist.

#### Scenario: Unknown identifier

- GIVEN no user exists with identifier 42
- WHEN a client requests user 42
- THEN the API SHALL return HTTP 404
```

The spec is designed to be:

```text
lisible comme contrat
```

while the test is primarily designed to be:

```text
exécutable.
```

---

# 10.21 Tests and Scenarios

OpenSpec scenarios are particularly interesting because they create a bridge between:

```text
Requirements
```

and:

```text
Tests.
```

We can have:

```text
Requirement
    ↓
Scenario
    ↓
Test
    ↓
Implementation
```

```mermaid
graph LR
    R[Requirement]
    --> S[Scenario]
    --> T[Test]
    --> C[Code]
```

A sufficiently concrete scenario often allows directly deducing:

```text
quel test doit exister.
```

This can improve traceability.

---

## 10.22 Do We Need a Test for Every Scenario?

Not necessarily in the form:

```text
1 Scenario
=
exactement 1 fonction de test.
```

A scenario can be covered by:

```text
un test unitaire
un test d'intégration
un test end-to-end
plusieurs tests
une vérification automatisée différente.
```

The important thing is to be able to answer:

```text
Comment savons-nous que
ce comportement est respecté ?
```

The relationship is therefore conceptual rather than strictly bijective.

---

# 10.23 OpenSpec and CI/CD

Since:

```text
specs
code
tests
```

are part of the repository, OpenSpec can integrate into a standard CI process.

The CI continues to primarily execute:

```text
tests
lint
type checking
security checks
build
```

OpenSpec additionally provides the ability to verify the structure of specs or changes using its CLI, and the `/opsx:verify` workflow can be used to detect discrepancies between artifacts and implementation before archiving. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md?utm_source=chatgpt.com "commands.md - Fission-AI/OpenSpec"))

We can represent:

```mermaid
graph TD
    PR[Pull Request]

    PR --> CI[CI]

    CI --> TEST[Tests]
    CI --> L[Lint]
    CI --> B[Build]
    CI --> V[OpenSpec validation]

    TEST --> M[Merge]
    L --> M
    B --> M
    V --> M
```

---

## 10.24 Syntax Validation and Functional Validation

It is however necessary to distinguish two levels.

### Structural Validation

For example:

```text
Requirement correctement structuré ?
Scenario présent ?
Delta valide ?
```

### Functional Validation

```text
Le code réalise-t-il réellement
le comportement défini ?
```

The first level can be largely deterministic.

The second requires:

```text
tests
analyse
review
et parfois jugement humain.
```

We have:

```text
VALID SPEC FORMAT
    ≠
CORRECT SOFTWARE.
```

---

# 10.25 OpenSpec and ADR

Another tool frequently encountered in architecture documentation is **ADR**:

```text
Architecture Decision Record.
```

An ADR serves to record an important architectural decision along with its context and consequences.

For example:

```text
ADR-004
Use PostgreSQL for session persistence
```

An ADR might document:

```text
Context

Decision

Alternatives

Consequences.
```

The `design.md` of a change in OpenSpec may contain very similar information:

```markdown
### Decision: Session Persistence

Sessions will be stored in PostgreSQL.

Rationale:

- existing transactional infrastructure;
- no additional mandatory datastore;
- operational experience already available.
```

Thus, the two mechanisms partially overlap.

---

## 10.26 OpenSpec Design and ADR Are Not Identical

It is however necessary to distinguish their roles.

### `design.md`

Primarily attached to:

```text
un changement particulier.
```

For example:

```text
changes/add-github-auth/design.md
```

It explains:

```text
comment réaliser
ce changement.
```

### ADR

Is generally designed as:

```text
une décision architecturale durable
à l'échelle du système.
```

For example:

```text
Pourquoi avons-nous adopté
une architecture event-driven ?
```

We can therefore have:

```text
Design
    ↓
local au change

ADR
    ↓
décision architecturale durable.
```

---

## 10.27 Example: Local Decision or ADR?

Consider:

```text
Utiliser OAuthStateService existant
pour GitHub.
```

This decision is likely closely tied to the change:

```text
add-github-auth.
```

It can remain in:

```text
design.md.
```

Now consider:

```text
Toutes les authentifications externes
doivent passer par un IdentityProvider abstraction layer.
```

This decision may have consequences on:

```text
GitHub
Google
Microsoft
SSO
future providers.
```

It may warrant more durable architectural documentation, for example:

```text
ADR.
```

We can use the question:

```text
Cette décision sera-t-elle importante
pour des changements futurs
indépendants du change actuel ?
```

If yes, a durable architectural document may be useful.

---

# 10.28 OpenSpec Archive Is Not a Complete Living Architecture

When a change is archived, OpenSpec retains its `design.md` in the historical folder, while Delta Specs are merged into the main specs. The current documentation does not describe a standard mechanism that would automatically merge all archived designs into a central architecture. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

This means an important architectural decision may end up in:

```text
changes/archive/
```

and become less visible.

For some durable decisions, it may therefore be relevant to maintain in parallel:

```text
docs/architecture/
```

or:

```text
docs/adr/
```

depending on project practices.

We can retain:

```text
Archived design
    ↓
historique du change

ADR / architecture docs
    ↓
connaissance architecturale durable.
```

---

# 10.29 OpenSpec and README

The file:

```text
README.md
```

typically answers questions such as:

```text
Qu'est-ce que le projet ?

Comment l'installer ?

Comment le lancer ?

Comment contribuer ?
```

It should generally not contain all Requirements.

We can therefore keep:

```text
README
    ↓
entrée dans le projet

docs/
    ↓
documentation approfondie

openspec/specs/
    ↓
contrat comportemental

openspec/changes/
    ↓
évolutions.
```

---

## 10.30 Possible Organization of a Documented Repository

We can propose a structure:

```text
project/
├── README.md
│
├── docs/
│   ├── user-guide/
│   ├── operations/
│   ├── architecture/
│   └── adr/
│
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   │   ├── authentication/
│   │   ├── users/
│   │   └── payments/
│   │
│   └── changes/
│       ├── add-github-auth/
│       └── archive/
│
├── src/
│
└── tests/
```

Each area has a role.

```text
README
    ↓
orientation

docs
    ↓
explication

openspec/specs
    ↓
contrat actuel

openspec/changes
    ↓
évolution

src
    ↓
implémentation

tests
    ↓
vérification.
```

---

# 10.31 The Concept of Multi-Level Documentation

We can categorize project knowledge across several levels.

### Level 1 — Intent

```text
proposal.md
```

Question:

```text
Pourquoi faisons-nous cela ?
```

### Level 2 — Contract

```text
spec.md
```

Question:

```text
Que doit faire le système ?
```

### Level 3 — Change Architecture

```text
design.md
```

Question:

```text
Comment allons-nous le faire ?
```

### Level 4 — Execution Plan

```text
tasks.md
```

Question:

```text
Qu'allons-nous modifier ?
```

### Level 5 — Implementation

```text
src/
```

Question:

```text
Comment cela fonctionne-t-il réellement ?
```

### Level 6 — Verification

```text
tests/
```

Question:

```text
Comment savons-nous
que cela fonctionne ?
```

### Level 7 — Usage and Operation

```text
docs/
README
```

Question:

```text
Comment utiliser ou exploiter
le système ?
```

---

# 10.32 Documentation as a graph rather than a single document

It is rarely necessary to create:

```text
UN document géant
```

containing:

```text
toute l'architecture
tous les Requirements
toutes les décisions
toutes les tâches
toute la documentation utilisateur.
```

We can consider documentation as a graph of information.

```mermaid
graph TD
    P[Proposal]
    --> S[Specs]

    S --> D[Design]

    D --> T[Tasks]

    T --> C[Code]

    S --> TEST[Tests]
    C --> TEST

    D --> ADR[ADR]
    S --> DOC[User / API docs]
```

Each artifact answers a different question.

---

# 10.33 The danger of multiple sources of truth

Take session duration.

It appears in:

```text
README
docs/security.md
spec.md
design.md
source code
test
```

with:

```text
README        → 60 min
docs          → 30 min
spec          → 15 min
code          → 15 min
test          → 15 min
```

We have a problem.

We need to determine which document actually holds the contract.

OpenSpec defines:

```text
openspec/specs/
```

as the source of truth for the currently expected behavior. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

Other documents should then either:

```text
référencer cette information
```

or:

```text
avoir un rôle différent.
```

---

## 10.34 Avoiding document duplication

A poor organization would be:

```text
spec.md
    ↓
Session timeout = 15 min

docs/security.md
    ↓
Session timeout = 15 min

README
    ↓
Session timeout = 15 min

architecture.md
    ↓
Session timeout = 15 min
```

Then the value changes to:

```text
20 min.
```

We would need to modify four documents.

A better organization is:

```text
spec.md
    ↓
règle normative

docs/security.md
    ↓
explication / référence vers la règle.
```

We can apply:

```text
One authoritative place
for each important fact.
```

---

# 10.35 Documentation generated from specs

Since specs are structured in Markdown, it's possible to imagine tools generating:

```text
documentation
tableaux de Requirements
matrices de traçabilité
rapports
```

from:

```text
openspec/specs/.
```

However, we must maintain the distinction:

```text
Source
    ↓
Spec

Vue générée
    ↓
Documentation.
```

Editing two independent versions of the same content would reintroduce the divergence problem.

---

# 10.36 OpenSpec and API documentation

For an API, we can distinguish between:

### OpenAPI

Primarily describes:

```text
routes
schemas
parameters
responses
```

### OpenSpec

Can describe:

```text
règles métier
conditions
scénarios
évolution des comportements.
```

For example, OpenAPI might indicate:

```text
POST /users
```

with:

```text
201
409
400
```

OpenSpec can specify:

```markdown
### Requirement: Unique User Email

The API SHALL reject creation of an active user
when the normalized email address
is already associated with another active user.

#### Scenario: Duplicate email

- GIVEN an active user using `alice@example.org`
- WHEN another creation request uses that address
- THEN the API SHALL reject the request
- AND return HTTP 409
```

Both forms of documentation are complementary.

---

# 10.37 OpenSpec and code comments

Code comments typically address:

```text
Pourquoi ce code local
est-il écrit ainsi ?
```

OpenSpec addresses more:

```text
Pourquoi cette fonctionnalité existe-t-elle
et quel comportement doit-elle fournir ?
```

We can therefore have:

```text
OpenSpec
    ↓
intentions fonctionnelles

Design / ADR
    ↓
décisions architecturales

Code comments
    ↓
explications locales.
```

It would be disproportionate to use a spec to explain:

```text
pourquoi cette boucle
utilise un index inversé.
```

---

# 10.38 OpenSpec and GitHub issues

An issue can also contain:

```text
description du problème
discussion
acceptance criteria
priorité
assignation.
```

OpenSpec might seem redundant.

But their roles can be separated.

### Issue

```text
gestion du travail
coordination
discussion
tracking.
```

### OpenSpec Change

```text
contrat versionné
artefacts techniques
évolution durable.
```

We can have:

```text
Issue #142
    ↓
"Add GitHub authentication"

OpenSpec
    ↓
add-github-auth

PR
    ↓
implementation.
```

The relationship can be:

```mermaid
graph LR
    I[Issue]
    --> O[OpenSpec Change]
    --> P[Pull Request]
    --> M[Merge]
```

---

# 10.39 Git as a spec review system

Because specs are text-based Markdown files, Git can naturally show their changes.

For example:

```diff
-The system SHALL expire inactive sessions
-after 30 minutes.
+The system SHALL expire inactive sessions
+after 15 minutes.
```

The reviewer immediately sees:

```text
la modification du contrat.
```

They can comment on this line just like any code line.

We thus obtain:

```text
Code Review
+
Spec Review
```

in the same workflow.

---

# 10.40 Committing specs before code?

Several strategies are possible.

### Same commit

```text
Spec
+
Code
+
Tests
```

Advantage:

```text
commit autonome.
```

### Separate commits

```text
Commit 1
Proposal + Specs

Commit 2
Design + Tasks

Commit 3
Implementation

Commit 4
Tests / fixes.
```

Advantage:

```text
historique du raisonnement
plus visible.
```

OpenSpec does not impose a single Git strategy on its own.

The important thing is that relevant artifacts remain versioned with the project, as recommended by its documentation. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md?utm_source=chatgpt.com "OpenSpec/docs/faq.md at main · Fission-AI ..."))

---

# 10.41 Reviewing a spec before merge

For sensitive changes, a team might require:

```text
Spec approved
    ↓
Implementation allowed.
```

For example:

```text
authentification
paiement
suppression de données
permissions
API publique.
```

A workflow could be:

```mermaid
graph TD
    A[OpenSpec proposal]
    --> PR1[Spec PR]

    PR1 --> R[Review]

    R -->|Approved| I[Implementation]

    I --> PR2[Implementation PR]
```

But it's also possible to keep:

```text
spec + implementation
```

in a single PR.

The level of separation depends on criticality and team organization.

---

# 10.42 Git and progressive rigor

As with the rest of OpenSpec, we can apply the principle:

```text
complexité proportionnelle au risque.
```

### Small correction

```text
une PR
+
un petit change.
```

### Critical migration

```text
spec review
+
architecture review
+
implementation review
+
migration plan
+
verification.
```

It's not necessary to enforce:

```text
le même processus
à toutes les modifications.
```

---

# 10.43 Documentation as memory for agents

The previous chapter showed that an agent can lose its conversational context.

Git + OpenSpec allow making a significant part of knowledge persistent.

```text
Agent A
    ↓
écrit proposal/spec/design/tasks
    ↓
commit
    ↓
Agent B
```

```mermaid
graph LR
    A[Agent A]
    --> G[Git Repository]
    --> B[Agent B]
```

The repository becomes:

```text
la mémoire partagée.
```

This is particularly important when:

```text
les sessions changent
les modèles changent
les développeurs changent.
```

---

# 10.44 Git is then more than just code storage

In a Spec-Driven workflow, the repository can contain:

```text
code
tests
specs
decisions
history
documentation.
```

We can therefore consider the repository as a:

```text
knowledge base versionnée
```

of the project.

```mermaid
graph TD
    REPO[Repository]

    REPO --> CODE[Executable knowledge]
    REPO --> TEST[Testable knowledge]
    REPO --> SPEC[Behavioral knowledge]
    REPO --> DESIGN[Architectural knowledge]
    REPO --> DOC[Explanatory knowledge]
```

---

# 10.45 Limitation: Not everything should be versioned in OpenSpec

We should not transform:

```text
openspec/
```

into a universal knowledge repository.

For example:

```text
guide utilisateur
procédure de sauvegarde
manuel Kubernetes
charte graphique
documentation commerciale
```

do not necessarily belong in the specs.

We must maintain:

```text
OpenSpec
    ↓
Spec-Driven Development

Docs
    ↓
Documentation générale.
```

---

# 10.46 Durable and temporary documentation

We can distinguish between:

### Temporary

```text
notes d'exploration
hypothèses
brouillons
discussion.
```

### Durable during change

```text
proposal
design
tasks.
```

### Durable after change

```text
main specs
archives
ADR
documentation.
```

The cycle can be:

```text
Discussion
    ↓
Décision
    ↓
Artefact
    ↓
Git
```

The central idea is:

```text
Ne pas conserver
toutes les conversations.

Conserver les décisions
qui restent utiles.
```

---

# 10.47 Documentation and refactoring

A refactoring can produce:

```text
énorme diff Git
```

but:

```text
aucun changement comportemental.
```

In this case:

```text
Delta Specs
```

may be nonexistent or very limited.

The `proposal.md` can explain:

```text
Pourquoi refactoriser ?
```

and the `design.md`:

```text
Quelle architecture souhaitons-nous ?
```

The main specs remain unchanged.

This is an important illustration:

```text
Code changed
    ≠
Behavior changed.
```

---

# 10.48 Documentation and bugfix

Conversely, a bugfix may modify only:

```text
3 lignes de code
```

but have significant functional importance.

Take:

```text
L'utilisateur désactivé
peut encore se connecter.
```

The diff may be minimal.

But the Delta Spec can specify:

```markdown
### Requirement: Disabled Account Authentication

The system SHALL reject authentication
for a disabled account.

#### Scenario: Disabled user submits valid credentials

- GIVEN a disabled registered user
- WHEN valid credentials are submitted
- THEN authentication SHALL be rejected
```

The document weight therefore depends on:

```text
de l'importance du comportement
```

and not solely on:

```text
du nombre de lignes modifiées.
```

---

# 10.49 Documentation and breaking changes

When a change removes:

```text
une API
une fonctionnalité
un comportement historique
```

OpenSpec allows making the break explicit in Delta Specs.

For example:

```markdown
## REMOVED Requirements

### Requirement: Legacy Authentication API

Reason:
The legacy API is replaced by OAuth authentication.

Migration:
Clients must migrate to the new authentication endpoint.
```

This allows the Pull Request to immediately show:

```text
il s'agit d'un breaking change.
```

The information is not hidden in:

```text
un diff de routeur.
```

---

# 10.50 Documentation and rejected decisions

Code typically does not show:

```text
les solutions envisagées
puis rejetées.
```

Git can show an experiment if it was committed, but this rarely provides a clear explanation.

The `design.md` can record:

```markdown
## Alternatives

### Store GitHub access tokens

Rejected because the application
does not require persistent GitHub API access.

### Reuse SessionService

Selected because it preserves
the existing session security model.
```

This information can prevent later:

```text
Pourquoi n'avons-nous pas stocké
les tokens ?
```

and then:

```text
trois jours à réévaluer
une option déjà étudiée.
```

---

# 10.51 When to transform a decision into an ADR?

We can use a simple rule.

A decision can remain in:

```text
change/design.md
```

if it is:

```text
locale
limitée au changement
peu susceptible d'intéresser d'autres fonctionnalités.
```

It may merit an ADR if it is:

```text
transverse
durable
architecturalement structurante
importante pour de futurs développeurs.
```

Example:

```text
"Use existing SessionService for GitHub"
```

→ likely `design.md`.

```text
"All authentication providers use a unified
identity abstraction layer"
```

→ potentially an ADR.

---

# 10.52 Avoid Cargo Cult Documentation

It would be pointless to systematically impose:

```text
Proposal
Spec
Design
Tasks
ADR
README update
Architecture doc
10 diagrams
```

for:

```text
corriger un typo.
```

We must maintain documentation that is:

```text
utile
proportionnée
maintenable.
```

The document structure is not an end in itself.

The goal is:

```text
préserver l'information
nécessaire pour comprendre,
implémenter et maintenir
le logiciel.
```

---

# 10.53 Anti-pattern: Spec After Coding

We have already encountered this anti-pattern.

Workflow:

```text
Code
    ↓
terminé

Puis :
"Écris une spec correspondant au code."
```

The risk is that the spec no longer serves to:

```text
guider
challenger
valider
```

the change.

It becomes:

```text
une description a posteriori.
```

This can still be useful in certain Brownfield reconstruction documentation efforts, but it no longer provides the same benefit as validation before implementation.

---

# 10.54 Anti-pattern: Documentation Cemetery

Take:

```text
docs/old/
docs/archive/
docs/archive2/
notes/
spec-old/
```

containing hundreds of documents of which no one knows:

```text
s'ils sont encore vrais.
```

We can call this:

```text
Documentation Cemetery.
```

OpenSpec mitigates part of the problem by explicitly distinguishing:

```text
specs/
    ↓
état actuel

changes/archive/
    ↓
historique.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

This separation is very important.

---

# 10.55 Anti-pattern: Spec duplication

Bad:

```text
openspec/specs/authentication/spec.md

docs/auth-requirements.md

README Authentication Rules

wiki Authentication Requirements
```

with the same content.

The risk is:

```text
4 copies
    ↓
4 vérités différentes.
```

It is preferable to have:

```text
1 source normative
```

and multiple views or documents that reference it.

---

# 10.56 Anti-pattern: Design buried forever in archive

An important decision is made:

```text
Toutes les notifications
passent par EventBus.
```

It remains solely in:

```text
changes/archive/2026-.../design.md
```

Three years later, no one finds it.

For a structuring and lasting decision, it may be relevant to bring it back to:

```text
docs/architecture/
```

or:

```text
ADR.
```

The archive is excellent for:

```text
l'histoire du changement.
```

It is not necessarily the ideal place for:

```text
toute la documentation architecturale
courante du système.
```

---

# 10.57 Anti-pattern: Git Diff as Specification

Another anti-pattern consists of saying:

```text
Le diff explique suffisamment
ce que fait la fonctionnalité.
```

Consider:

```diff
+ if user.disabled:
+     raise AuthenticationError()
```

We can deduce something.

But the actual business rule:

```text
Un compte désactivé
ne peut jamais s'authentifier
par aucun mécanisme
```

is not necessarily obvious.

The code shows:

```text
une implémentation.
```

The spec shows:

```text
le contrat.
```

---

# 10.58 Anti-pattern: Tests as Only Specification

The same problem with:

```text
Les tests sont notre seule documentation.
```

Tests can be very rich.

But:

```text
500 tests
```

do not necessarily provide a concise view of:

```text
20 règles métier.
```

OpenSpec allows keeping:

```text
Requirements
    ↓
Scenarios
```

as a synthesis level above the tests.

---

# 10.59 Complete example of a Pull Request Spec-Driven

Consider:

```text
PR #421
Add GitHub Authentication
```

It contains:

```text
openspec/changes/add-github-auth/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
    ├── authentication/spec.md
    └── users/spec.md
```

and:

```text
src/auth/github.py
src/users/identity.py
tests/auth/test_github.py
```

### Step 1 — Reviewer reads the proposal

They understand:

```text
Pourquoi ?
Quel scope ?
Quels non-goals ?
```

### Step 2 — Reviewer reads the Delta Specs

They discover:

```text
GitHub Authentication
GitHub Identity Association

Unknown identity → rejected.
```

### Step 3 — Reviewer reads the design

They discover:

```text
OAuth Authorization Code Flow
existing SessionService
tokens not persisted.
```

### Step 4 — Reviewer looks at the tasks

```text
[x] callback
[x] association
[x] session
[x] tests
```

### Step 5 — Reviewer reads the code

They can now answer:

```text
Le code implémente-t-il
ce plan ?
```

rather than:

```text
Que cherche à faire
ce code ?
```

This is a significant difference in review quality.

---

# 10.60 After merge

Once the change is complete:

```text
/opsx:archive
```

can integrate the Delta Specs into:

```text
openspec/specs/
```

and move the change into:

```text
openspec/changes/archive/
```

with its history. This is the cycle currently documented by OpenSpec. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

We obtain:

```text
AVANT

specs/
    ↓
Password Authentication

changes/
    ↓
add-github-auth
```

After archive:

```text
APRÈS

specs/
    ↓
Password Authentication
GitHub Authentication

changes/archive/
    ↓
2026-08-13-add-github-auth
```

The feature has been moved:

```text
de proposition
```

to:

```text
réalité documentée.
```

---

# 10.61 Full Git + OpenSpec cycle

We can now represent the entire cycle.

```mermaid
graph TD
    N[Need]
    --> B[Git Branch]

    B --> P[OpenSpec Proposal]
    P --> S[Delta Specs]
    S --> D[Design]
    D --> T[Tasks]

    T --> C[Code]
    C --> TEST[Tests]

    P --> PR[Pull Request]
    S --> PR
    D --> PR
    C --> PR
    TEST --> PR

    PR --> R[Review]

    R -->|Changes requested| P
    R -->|Approved| M[Merge]

    M --> A[Archive OpenSpec]

    A --> MS[Updated Main Specs]
    A --> HIST[Archived Change]
```

---

# 10.62 The three project chronologies

With Git and OpenSpec, we can distinguish three chronologies.

### Code chronology

```text
Git commits
```

### Functional chronology

```text
Delta Specs
→ Main Specs
```

### Intentions chronology

```text
Archived changes
→ proposal + design.
```

We therefore have:

```text
HOW DID THE CODE CHANGE?
    ↓
Git

HOW DID THE BEHAVIOR CHANGE?
    ↓
Delta Specs

WHY DID WE MAKE THAT CHANGE?
    ↓
Proposal / Design / Archive.
```

---

# 10.63 Documented responsibility matrix

|Information|Primary support|
|---|---|
|General overview|`README.md`|
|User guide|`docs/`|
|Operations|`docs/operations/`|
|Sustainable architecture|`docs/architecture/`, ADR|
|Current behavior|`openspec/specs/`|
|Proposed evolution|`openspec/changes/`|
|Why a change exists|`proposal.md`|
|Technical choices of the change|`design.md`|
|Remaining work|`tasks.md`|
|Change history|`changes/archive/`|
|Implementation|`src/`|
|Executable verification|`tests/`|
|File history|Git|
|Discussion / coordination|Issue / PR / messaging|

This separation avoids asking a single tool to fulfill all roles.

---

# 10.64 Checklist for an OpenSpec Pull Request

Before merging:

```text
1. Le change OpenSpec est-il versionné ?

2. Le proposal décrit-il toujours
   le véritable objectif ?

3. Le scope correspond-il
   au code livré ?

4. Les Delta Specs représentent-elles
   le comportement réellement implémenté ?

5. Le design correspond-il encore
   à l'architecture finale ?

6. Les tasks sont-elles à jour ?

7. Les tests couvrent-ils
   les scénarios importants ?

8. Existe-t-il un Spec Drift ?

9. Une décision architecturale importante
   mérite-t-elle d'être extraite en ADR ?

10. La documentation utilisateur
    doit-elle être mise à jour ?

11. La documentation API
    doit-elle évoluer ?

12. Le change peut-il être archivé ?
```

---

# 10.65 Documented checklist after archive

After archiving:

```text
1. openspec/specs/ décrit-il
   correctement la nouvelle réalité ?

2. Le change est-il bien conservé
   dans l'archive ?

3. Les docs utilisateur sont-elles cohérentes ?

4. Les docs d'exploitation sont-elles cohérentes ?

5. Les ADR importants ont-ils été créés
   ou mis à jour ?

6. Les tests correspondent-ils
   aux comportements actuels ?

7. Les informations devenues historiques
   ont-elles été retirées des docs courantes ?
```

OpenSpec considers main specs as the reference truth after archiving; therefore, it is necessary to avoid archiving while specs and implementation remain out of sync. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "OpenSpec/docs/editing-changes.md at main"))

---

# 10.66 Recommended document architecture

We can finally propose:

```text
repository/
│
├── README.md
│
├── docs/
│   ├── user/
│   ├── api/
│   ├── operations/
│   ├── architecture/
│   └── adr/
│
├── openspec/
│   ├── config.yaml
│   │
│   ├── specs/
│   │   ├── authentication/
│   │   ├── users/
│   │   └── payments/
│   │
│   └── changes/
│       ├── active-change/
│       └── archive/
│
├── src/
│
└── tests/
```

We obtain:

```mermaid
graph TD
    R[Repository]

    R --> README[Orientation]
    R --> DOC[Documentation]
    R --> OS[OpenSpec]
    R --> CODE[Code]
    R --> TEST[Tests]

    DOC --> ADR[Architecture / ADR]

    OS --> SPEC[Current behavior]
    OS --> CH[Changes]
    OS --> HIST[History]

    SPEC --> TEST
    CH --> CODE
```

# 10.67 Conceptual Summary

We can summarize the main roles.

```text
Git
    ↓
Qu'est-ce qui a changé
dans le dépôt ?
```

```text
OpenSpec Specs
    ↓
Que doit faire
le système aujourd'hui ?
```

```text
OpenSpec Changes
    ↓
Que voulons-nous
faire évoluer ?
```

```text
OpenSpec Archive
    ↓
Pourquoi et comment
avons-nous évolué ?
```

```text
Design / ADR
    ↓
Pourquoi cette architecture ?
```

```text
Tests
    ↓
Comment vérifions-nous
le comportement ?
```

```text
Documentation
    ↓
Comment comprendre,
utiliser et exploiter
le système ?
```

---

# Conclusion

OpenSpec does not aim to replace:

```text
Git
la documentation
les tests
les ADR
les Pull Requests.
```

Instead, it adds a layer that is often missing in software projects:

```text
une représentation versionnée
du comportement attendu
et de son évolution.
```

Therefore, OpenSpec recommends keeping `openspec/` in Git alongside the code. The main specs form the functional truth source, while active changes represent proposed evolutions and archived changes preserve their historical context. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

We can then transition from:

```text
Git
    ↓
"Voici ce que nous avons modifié."
```

to:

```text
Git + OpenSpec
    ↓
"Voici ce que nous avons modifié,
pourquoi nous l'avons modifié,
quel comportement nous voulions obtenir
et comment nous avons décidé de le réaliser."
```

```mermaid
graph TD
    N[Need]
    --> P[Proposal]

    P --> S[Specs]
    S --> D[Design]
    D --> T[Tasks]
    T --> C[Code]

    S --> TEST[Tests]
    C --> TEST

    P --> G[Git]
    S --> G
    D --> G
    T --> G
    C --> G
    TEST --> G

    G --> PR[Pull Request]
    PR --> REVIEW[Review]
    REVIEW --> ARCHIVE[Archive]

    ARCHIVE --> CURRENT[Updated Specs]
    ARCHIVE --> HISTORY[Historical Change]
```

The repository then becomes more than just a collection of source files.

It becomes a **versioned memory of the software**, where we can retrieve:

```text
ce que le système fait
+
ce qu'il doit faire
+
ce que nous voulons changer
+
pourquoi nous avons changé
+
comment nous l'avons implémenté
+
comment nous le vérifions.
```

This is particularly important in AI-assisted development: if decisions are stored in the repository rather than just in conversations, they remain available to developers, reviewers, and future agents.

In the next chapter, we will explore **using OpenSpec on an existing project — Brownfield**: how to gradually introduce specs into a large codebase, how to specify an existing feature without documenting everything, how to handle bugs and refactorings, and how to avoid accidentally turning historical behaviors or existing bugs into Requirements.

---

# 11. OpenSpec on an Existing Project — Brownfield

So far, we've often used examples where the project already had well-structured OpenSpec specifications:

```text
openspec/
├── specs/
│   ├── authentication/
│   ├── users/
│   └── payments/
└── changes/
```

In reality, this is far from the norm.

A project we need to maintain might possess:

```text
5 ans d'historique
+
80 000 lignes de code
+
500 tests
+
plusieurs développeurs
+
une documentation partielle
+
aucune spécification OpenSpec
```

Should we document the entire software before being able to use OpenSpec?

OpenSpec's answer is clear:

```text
NON
```

OpenSpec positions itself as **brownfield-first**: on an existing project, it's not necessary to specify the entire codebase before starting. The official recommendation is to document only the part of the system that the next change will affect, then let the specs grow gradually at the pace of actual development. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

```mermaid
graph LR
    A[Projet existant sans specs]
    --> B[Premier changement]
    --> C[Première capability spécifiée]
    --> D[Deuxième changement]
    --> E[Nouvelles specs]
    --> F[Couverture croissante]
```

This approach avoids what the documentation implicitly calls the problem of trying to **"boil the ocean"**, meaning attempting to create comprehensive documentation before producing any value. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

## 11.1 Greenfield and Brownfield

Two situations are generally distinguished.

### Greenfield

A **Greenfield** project is built from scratch.

We can begin with:

```text
Besoin
    ↓
Specs
    ↓
Design
    ↓
Code
```

The specification can naturally precede implementation.

### Brownfield

A **Brownfield** project already possesses:

```text
Code
Tests
Données
Utilisateurs
Comportements historiques
Contraintes
Dette technique
```

When introducing OpenSpec, the situation resembles more:

```mermaid
graph TD
    C[Code existant]
    T[Tests existants]
    D[Documentation existante]

    C --> U[Comprendre le système]
    T --> U
    D --> U

    U --> CH[Nouveau changement]
    CH --> S[Specs progressivement construites]
```

Spec-Driven Development must then learn to coexist with a system that exists **before its specs**.

---

## 11.2 OpenSpec is Designed for Brownfield

One of OpenSpec's current official principles is:

```text
Brownfield-first
```

The justification is simple: a large part of software development does not consist of creating a new system, but of modifying an existing one. Delta Specs were specifically designed to express modifications to an existing behavior rather than systematically rewriting a complete specification. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

We can therefore consider:

```text
Greenfield
    ↓
Décrire un système

Brownfield
    ↓
Décrire progressivement
l'évolution d'un système
```

Delta Specs then become particularly important:

```text
Existing behavior
        +
Change
        =
New behavior
```

---

# 11.3 The fundamental rule: don't specify everything

Suppose a project of:

```text
80 000 lignes de code
```

We might imagine:

```text
Étape 1
Lire les 80 000 lignes

Étape 2
Écrire toutes les specs

Étape 3
Faire valider toutes les specs

Étape 4
Enfin commencer le développement
```

This strategy presents several problems:

```text
coût énorme
+
validation difficile
+
risque de documenter du code mort
+
risque de formaliser des bugs
+
retour sur investissement tardif
```

OpenSpec instead recommends:

```text
Prochain changement réel
        ↓
Identifier la zone concernée
        ↓
Comprendre son comportement
        ↓
Écrire seulement les specs nécessaires
        ↓
Faire le changement
```

The official documentation explicitly states this idea: _write specs only for what you're about to change_. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.4 Specs grow with the project

On the first day:

```text
openspec/specs/
```

may be almost empty.

After the first change:

```text
openspec/specs/
└── authentication/
    └── spec.md
```

After a few months:

```text
openspec/specs/
├── authentication/
│   └── spec.md
├── users/
│   └── spec.md
├── payments/
│   └── spec.md
└── notifications/
    └── spec.md
```

Then:

```text
openspec/specs/
├── authentication/
├── authorization/
├── users/
├── payments/
├── orders/
├── notifications/
├── search/
└── reporting/
```

Functional coverage therefore builds up:

```text
au rythme des zones réellement modifiées.
```

OpenSpec's Brownfield documentation precisely describes this incremental accumulation: the first change documents the slice it touches, the next documents its own, and the spec base naturally fills over time. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.5 Initializing OpenSpec in an existing project

The starting point remains:

```bash
cd existing-project
openspec init
```

The official documentation recommends exactly this approach for a Brownfield project. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

We can move from:

```text
project/
├── src/
├── tests/
├── docs/
└── .git/
```

to:

```text
project/
├── src/
├── tests/
├── docs/
├── openspec/
│   ├── specs/
│   ├── changes/
│   └── config.yaml
└── .git/
```

At this stage:

```text
openspec/specs/
```

may be empty.

This is not a problem.

---

# 11.6 The first change must be real

It would be a mistake to start with:

```text
"Documentons toute l'application."
```

OpenSpec instead recommends taking:

```text
un vrai petit changement
dont le projet a réellement besoin.
```

The official guide proposes the conceptual workflow:

```text
openspec init

/opsx:explore       optional
/opsx:propose       real small change
/opsx:apply
/opsx:archive
```

At the end, the specs precisely describe the part of the software affected by this change. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.7 Example: project with no specs

Take an existing application:

```text
shop/
├── backend/
├── frontend/
├── tests/
└── database/
```

It already has:

```text
authentification
catalogue
panier
paiement
commandes
notifications
```

but:

```text
openspec/specs/
```

is empty.

The next requirement is:

```text
Réduire la durée des sessions
de 60 minutes à 30 minutes.
```

We don't start by specifying:

```text
catalogue
paiements
panier
notifications
```

We work only on:

```text
authentication.
```

---

# 11.8 Exploring the relevant area

In a Brownfield project, `/opsx:explore` becomes particularly useful.

We can ask the agent to analyze:

```text
Comment fonctionnent actuellement
les sessions d'authentification ?
```

The agent can examine:

```text
src/auth/
src/session/
config/
tests/auth/
database/
```

and discover:

```text
Session timeout = 60 minutes

Session is refreshed on activity

Disabled users lose their sessions

Sessions are persisted in Redis
```

The goal is not yet to decide:

```text
ce que le système devrait faire.
```

We first seek:

```text
ce qu'il fait actuellement.
```

---

# 11.9 Observe before specifying

This distinction is fundamental in an existing project.

We must separate:

```text
OBSERVATION
```

from:

```text
REQUIREMENT
```

Take:

```text
Le code conserve une session pendant 60 minutes.
```

This means:

```text
Observation :
le système fait actuellement cela.
```

This does not necessarily mean:

```text
Requirement :
le système DOIT faire cela.
```

```mermaid
graph LR
    C[Code existant]
    --> O[Observation]

    O --> Q{Comportement voulu ?}

    Q -->|Oui| R[Requirement]
    Q -->|Non| B[Bug / legacy / behavior to change]
```

---

# 11.10 The fundamental trap: turning a bug into a Requirement

Take an application with a bug:

```text
Les utilisateurs désactivés
peuvent encore se connecter.
```

An agent tasked with "documenting the existing behavior" might write:

```markdown
### Requirement: Disabled User Authentication

The system SHALL allow disabled users
to authenticate with valid credentials.
```

We have just transformed:

```text
un bug
```

into:

```text
une exigence officielle.
```

This is obviously dangerous.

We must distinguish:

```text
What the code does
```

and:

```text
What the system should do.
```

This difference is particularly important when rebuilding specs from an existing codebase.

---

# 11.11 Code is not automatically business truth

A Brownfield project may contain:

```text
comportements intentionnels
+
comportements accidentels
+
bugs
+
legacy
+
workarounds
+
code mort
```

Therefore, we cannot apply:

```text
Code
    =
Spec
```

We must apply:

```text
Code
    ↓
Evidence

Tests
    ↓
Evidence

Documentation
    ↓
Evidence

Règles métier
    ↓
Intent

Décision humaine
    ↓
Spec
```

```mermaid
graph TD
    CODE[Code]
    TEST[Tests]
    DOC[Documentation]
    BUSINESS[Business knowledge]

    CODE --> ANALYSIS[Analysis]
    TEST --> ANALYSIS
    DOC --> ANALYSIS
    BUSINESS --> ANALYSIS

    ANALYSIS --> SPEC[Accepted Spec]
```

---

# 11.12 Tests as an information source

On an existing project, tests often constitute an excellent source for understanding behavior.

Consider:

```python
def test_disabled_user_cannot_login():
    ...
```

and:

```python
def test_session_expires_after_60_minutes():
    ...
```

They likely indicate:

```text
des comportements considérés
comme suffisamment importants
pour être vérifiés.
```

But again:

```text
Test existant
    ≠
Requirement automatiquement valide.
```

A test can:

```text
être obsolète
reproduire un bug historique
vérifier une implémentation plutôt qu'un besoin.
```

Therefore, we must cross-reference information.

---

# 11.13 Existing documentation as a third source

A project may also possess:

```text
README
wiki
documentation API
issues
tickets
anciens documents de conception
```

Assume:

```text
Code
    ↓
session = 60 min

Test
    ↓
session = 60 min

Documentation sécurité
    ↓
session = 30 min
```

We have a contradiction.

Specification work must precisely resolve:

```text
quelle règle est réellement voulue ?
```

We must not automatically choose:

```text
ce que fait le code
```

simply because:

```text
le code est exécutable.
```

---

# 11.14 Building a minimal baseline

For the area we will modify, we can build a **baseline**, meaning a minimal representation of currently accepted behavior.

Consider:

```text
authentication
```

After exploration, we validate:

```text
Password authentication
Session timeout
Logout
Disabled account rejection
```

We can create:

```text
openspec/specs/authentication/spec.md
```

containing only these important behaviors.

We are not required to document:

```text
chaque condition
chaque fonction
chaque détail
```

related to authentication.

---

# 11.15 Example of a baseline

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

The system SHALL authenticate
an active registered user
when valid credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN valid credentials are submitted
- THEN the user SHALL be authenticated


### Requirement: Disabled Account

The system SHALL reject authentication
for a disabled account.

#### Scenario: Disabled user authenticates

- GIVEN a disabled registered user
- WHEN valid credentials are submitted
- THEN authentication SHALL be rejected


### Requirement: Session Timeout

The system SHALL expire an inactive session
after 60 minutes.

#### Scenario: Session expires

- GIVEN an authenticated session
- WHEN 60 minutes pass without activity
- THEN the session SHALL be invalidated
```

We now have our first:

```text
source de vérité explicite
```

for this capability.

---

# 11.16 Then create the change

Our need remains:

```text
60 minutes
    ↓
30 minutes
```

We now create:

```text
openspec/changes/reduce-session-timeout/
```

with a Delta Spec:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire an inactive session
after 30 minutes.

#### Scenario: Session expires

- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session SHALL be invalidated
```

We therefore have:

```text
Baseline
    ↓
60 min

Delta
    ↓
30 min

Future Spec
    ↓
30 min
```

---

# 11.17 What to do if no baseline exists?

OpenSpec is flexible enough that the first modification to an area can contribute to building this knowledge.

But we must understand what we're doing.

Consider a non-existent capability:

```text
openspec/specs/search/
```

The next change is:

```text
add-search-filters
```

We can:

```text
explorer le comportement existant
```

then specify:

```text
le comportement actuel nécessaire
```

and:

```text
la modification proposée.
```

The goal is not to reconstruct the entire history of the Search module.

It is to build sufficient context for the change to be reliable.

---

# 11.18 A capability can start small

Consider a very complex payment system.

It possesses:

```text
cartes
virements
refunds
chargebacks
invoices
subscriptions
coupons
taxes
multi-currency
```

Our change only concerns:

```text
refunds.
```

We can start with:

```text
openspec/specs/payments/spec.md
```

with only the Requirements related to refunds.

We don't need to immediately document:

```text
les abonnements
les factures
les coupons.
```

The spec can grow later.

---

# 11.19 Brownfield does not mean exhaustive documentation

We can represent:

```text
Code coverage by specs
```

as progressive coverage.

Initially:

```text
████░░░░░░░░░░░░
```

Then:

```text
████████░░░░░░░░
```

Then:

```text
████████████░░░░
```

It's not necessary to immediately reach:

```text
████████████████
```

OpenSpec documentation is explicit: a partial spec base is correct if it corresponds to the parts actually affected by the implemented changes. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.20 Prioritizing areas to specify

Not all parts of a project have equal documentation value.

We can prioritize:

```text
zones fréquemment modifiées
```

```text
zones critiques
```

```text
zones comportant beaucoup de règles métier
```

```text
zones souvent mal comprises
```

```text
interfaces entre plusieurs équipes
```

```text
sécurité
paiements
permissions
données sensibles
```

Conversely, a stable module that hasn't been modified in five years may have much lower priority.

---

# 11.21 Hotspot-Driven Specification

We can formalize a strategy:

```text
Hotspots
    ↓
Spec first
```

A **hotspot** can be:

```text
forte fréquence de changements
+
fort taux de bugs
+
forte complexité
+
fort impact métier.
```

Therefore, we can build specs where:

```text
elles réduisent réellement le risque.
```

```mermaid
graph TD
    CODE[Existing Codebase]

    CODE --> HOT[Hotspots]
    CODE --> COLD[Stable Areas]

    HOT --> SPEC[Build Specs]
    COLD --> LATER[Document Later if needed]
```

---

# 11.22 First Brownfield case: adding a feature

Consider an existing application already possessing:

```text
email/password authentication
```

We want to add:

```text
GitHub OAuth.
```

### Step 1

Explore:

```text
authentication code
sessions
user model
tests.
```

### Step 2

Build or complete:

```text
openspec/specs/authentication/spec.md
```

with the current behavior being important.

### Step 3

Create:

```text
changes/add-github-auth/
```

### Step 4

Add:

```text
ADDED GitHub Authentication
```

### Step 5

Implement.

### Step 6

Archive.

We proceed with:

```mermaid
graph LR
    A[Legacy Authentication]
    --> B[Baseline Spec]
    --> C[GitHub Delta]
    --> D[Implementation]
    --> E[Updated Authentication Spec]
```

---

# 11.23 Second Brownfield Case: Fixing a Bug

Let's take:

```text
Bug :
un utilisateur désactivé peut encore
réinitialiser son mot de passe.
```

We must first determine:

```text
quel est le comportement souhaité ?
```

Assume the business rule is:

```text
Un compte désactivé
ne peut utiliser aucun mécanisme
de récupération d'accès.
```

We can create or modify:

```markdown
### Requirement: Disabled Account Recovery

The system SHALL reject password-reset requests
for a disabled account.

#### Scenario: Disabled account requests reset

- GIVEN a disabled registered user
- WHEN a password-reset request is submitted
- THEN the request SHALL be rejected
```

Then write a regression test.

```mermaid
graph LR
    B[Bug]
    --> R[Correct Requirement]
    --> T[Regression Test]
    --> F[Fix]
```

---

# 11.24 The bug spec must not describe the bug

A poor formulation would be:

```markdown
### Requirement: Disabled Password Reset

The system SHALL currently send a reset email
to disabled accounts.
```

if this behavior is precisely what we want to fix.

The spec should describe:

```text
l'état désiré
```

and not simply:

```text
le défaut observé.
```

The bug itself can be described in:

```text
proposal.md
issue
test de reproduction
```

The spec describes:

```text
le comportement correct.
```

---

# 11.25 Example of a bug proposal

```markdown
# Proposal: Prevent Password Reset for Disabled Accounts

## Intent

Disabled accounts currently remain able
to initiate password recovery.

This allows a disabled user to continue
interacting with authentication mechanisms
that should be unavailable.

## Scope

In scope:

- reject password reset for disabled accounts;
- add regression coverage.

Out of scope:

- redesign account status handling;
- change password reset for active accounts.
```

The proposal captures:

```text
le problème actuel.
```

The spec captures:

```text
la règle future.
```

---

# 11.26 Third Brownfield Case: Refactoring

Let's take:

```text
Current implementation:
sessions stored in Redis

Desired implementation:
sessions stored in PostgreSQL
```

but:

```text
le comportement utilisateur
ne doit pas changer.
```

In this case:

```text
Behavior before
    =
Behavior after.
```

The specs can therefore remain identical.

For example:

```markdown
### Requirement: Session Timeout

The system SHALL expire inactive sessions
after 30 minutes.
```

remains valid.

The change primarily concerns:

```text
proposal.md
design.md
tasks.md
```

and not necessarily the Delta Specs.

---

# 11.27 Refactoring as a test of the What/How separation

This example allows us to verify the quality of a spec.

If the spec contains:

```markdown
The system SHALL store sessions in Redis.
```

then replacing Redis with PostgreSQL would require modifying the spec.

But if the true contract was:

```markdown
The system SHALL maintain an authenticated session
until expiration or explicit invalidation.
```

the spec remains correct.

We find:

```text
WHAT
    ↓
spec

HOW
    ↓
design / code.
```

A Brownfield refactoring often highlights specs that contain too many implementation details.

---

# 11.28 Fourth Case: Modifying a Historical Rule

Let's take:

```text
Depuis 8 ans,
la livraison est gratuite
à partir de 100 €.
```

This rule exists in:

```text
code
tests
documentation commerciale.
```

We want to move to:

```text
120 €.
```

We can first create a baseline:

```markdown
### Requirement: Free Shipping Threshold

The system SHALL provide free standard shipping
for eligible orders of at least €100.
```

Then the delta:

```markdown
## MODIFIED Requirements

### Requirement: Free Shipping Threshold

The system SHALL provide free standard shipping
for eligible orders of at least €120.

#### Scenario: Order at threshold

- GIVEN an eligible order amount of €120
- WHEN shipping is calculated
- THEN standard shipping SHALL be free
```

We make explicit a business rule that was previously only implicit in the code.

---

# 11.29 Fifth Case: Removing a Legacy Feature

Let's take:

```text
Legacy XML API
```

still present in the code, but which we want to remove.

The baseline can contain:

```markdown
### Requirement: Legacy XML API

The system SHALL expose legacy order data
through the XML API.
```

Then:

```markdown
## REMOVED Requirements

### Requirement: Legacy XML API

Reason:
The XML API is replaced by the versioned REST API.

Migration:
Existing clients must migrate before the removal date.
```

The removal becomes an explicit evolution of the contract.

---

# 11.30 Legacy does not mean unnecessary

We must avoid the other extreme:

```text
"C'est vieux,
donc ce comportement n'est probablement
pas important."
```

An old behavior can be:

```text
indispensable pour un client historique
```

```text
lié à une obligation réglementaire
```

```text
nécessaire pour une intégration externe.
```

Brownfield exploration must therefore distinguish between:

```text
legacy accidentel
```

and:

```text
legacy contractuel.
```

---

# 11.31 Using Git to Understand the History

When the existing behavior is difficult to understand, Git can complement:

```text
code
tests
documentation.
```

We can search for:

```bash
git log -- path/to/file
```

or:

```bash
git blame path/to/file
```

to find:

```text
quand
```

and sometimes:

```text
pourquoi
```

a rule was introduced.

OpenSpec obviously does not prevent this analysis.

Future OpenSpec archives will make this history of system behavior more explicit.

---

# 11.32 Git is not always sufficient

Let's take:

```text
if amount >= 100:
    shipping = 0
```

Git can indicate:

```text
introduit en 2019.
```

The commit message might be:

```text
fix shipping
```

We still do not know:

```text
pourquoi 100 ?
```

This problem illustrates the value of maintaining:

```text
proposal
spec
design
archive.
```

Brownfield precisely shows the value of the artifacts we wish to create for the future.

---

# 11.33 Using `/opsx:explore` before the first change of a capability

In a well-specified project:

```text
spec
    ↓
agent
    ↓
code.
```

In an unknown Brownfield capability:

```text
code
    ↓
agent explore
    ↓
understanding
    ↓
spec
    ↓
change.
```

Therefore, the exploration phase has greater importance.

The official documentation explicitly proposes `/opsx:explore` as an optional but useful step before making the first change to an existing zone. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.34 Brownfield Exploration Prompt Example

We could ask:

```text
Analyse l'authentification existante.

Identifie :

- les mécanismes d'authentification ;
- le cycle de vie des sessions ;
- les règles de verrouillage ;
- les comportements couverts par les tests ;
- les différences entre documentation,
  tests et implémentation ;
- les zones d'ambiguïté.

Ne modifie aucun fichier.
Ne transforme pas automatiquement
le comportement existant en Requirement.
```

This final instruction is particularly important.

---

# 11.35 Classifying Observations

After exploration, we can build a conceptual table.

| Observation | Status |
|---|---|
| 60-minute session | desired behavior |
| Invalid logout invalidates session | desired behavior |
| Disabled account can still log in | bug |
| OAuth tokens stored in plaintext | debt / issue |
| `/v1/login` endpoint still in use | legacy contract |
| `remember_me` code never called | likely dead code |

We can then decide:

```text
ce qui mérite une spec
```

and:

```text
ce qui mérite un change.
```

---

# 11.36 The Agent Cannot Always Classify Alone

Consider:

```text
Les administrateurs
peuvent supprimer définitivement
un utilisateur.
```

Is it:

```text
une fonctionnalité voulue
```

or:

```text
une faille historique ?
```

The code cannot answer.

Neither can the tests.

Sometimes we need to:

```text
expert métier
product owner
historique
documentation
humain.
```

Therefore, the SDD does not eliminate domain knowledge.

On the contrary, it makes visible where that knowledge is missing.

---

# 11.37 Brownfield Reveals Historical Ambiguities

Old software often contains rules like:

```text
"Normalement ça marche comme ça..."
```

but two developers might interpret them differently.

Introducing a spec forces us to ask:

```text
Quelle est réellement la règle ?
```

This can reveal:

```text
des contradictions
des comportements implicites
des exceptions historiques
des règles jamais écrites.
```

Specification work then becomes **Requirements Engineering**.

---

# 11.38 Do Not Rewrite History

The main baseline should describe:

```text
l'état actuellement accepté.
```

It should not become:

```text
un roman sur 15 ans d'évolution.
```

Avoid:

```markdown
The system now uses email because before 2021
it used usernames except for legacy customers...
```

Prefer:

```markdown
The system SHALL authenticate active users
using a verified email address and password.
```

History can remain in:

```text
Git
issues
archives
ADR.
```

---

# 11.39 The First Spec May Be Incomplete

We must accept that an initial baseline might be:

```text
correcte
mais non exhaustive.
```

For example:

```text
authentication/spec.md
```

contains:

```text
Password Authentication
Session Timeout
Logout
```

but not yet:

```text
Rate Limiting
Password History
Session Rotation
Device Trust.
```

This is not necessarily an error.

We have documented:

```text
ce qui était nécessaire
pour les changements réalisés.
```

OpenSpec explicitly assumes this incremental growth. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.40 Incomplete Does Not Mean Wrong

We must distinguish between:

```text
INCOMPLETE
```

and:

```text
INCORRECT.
```

A spec may not describe everything while remaining accurate.

For example:

```text
Spec décrit :
Password Authentication

Elle ne décrit pas :
Passkeys
```

if Passkeys already exist, the spec is:

```text
partielle.
```

But if it states:

```text
The system SHALL support only password authentication.
```

then it becomes:

```text
fausse.
```

This distinction is essential in Brownfield.

---

# 11.41 Avoid Unverified Exhaustive Statements

In a partial baseline, we must be cautious of:

```text
all
only
never
always
every.
```

Consider:

```markdown
The system SHALL support only email/password authentication.
```

If we have only explored:

```text
le module password
```

we may not know whether:

```text
SSO
API tokens
legacy LDAP.
```

exists.

A more prudent and behavioral formulation could be:

```markdown
The system SHALL authenticate
an active registered user
using valid email/password credentials.
```

It does not claim to describe all possible mechanisms.

---

# 11.42 Strangler Specification

We can apply to documentation work an idea similar to the **Strangler Pattern**.

Instead of immediately replacing all documentation:

```text
Ancien monde
    ↓
Nouveau monde complet
```

we gradually build:

```text
Legacy
    ↓
Zone spécifiée A
    ↓
Zone spécifiée B
    ↓
Zone spécifiée C
```

```mermaid
graph LR
    A[Legacy knowledge]
    --> B[Spec Auth]
    --> C[Spec Payments]
    --> D[Spec Orders]
    --> E[Broader Spec Coverage]
```

Structured knowledge progressively "strangles" the implicit context.

---

# 11.43 Cost Should Be Paid at the Right Time

Economic logic can be expressed:

```text
Nous devons comprendre une zone
pour la modifier.
```

Therefore:

```text
le coût de compréhension
est déjà nécessaire.
```

As much as possible, convert part of this understanding into:

```text
spec persistante.
```

This way, the next developer or agent won't have to redo the entire investigation.

---

# 11.44 Disposable vs Capitalized Understanding

Without OpenSpec:

```text
Developer A
    ↓
analyse Payment
    ↓
fait le changement
    ↓
quitte le projet

Developer B
    ↓
réanalyse Payment.
```

With a spec:

```text
Developer A
    ↓
analyse Payment
    ↓
formalise les règles
    ↓
fait le changement

Developer B
    ↓
part de la spec.
```

```mermaid
graph LR
    A[Analysis]
    --> S[Spec]
    --> B[Future Work]
```

We transform:

```text
un coût ponctuel
```

into:

```text
un actif documentaire.
```

# 11.45 Brownfield Project and AI Agents

The benefit is particularly significant with agents.

A new agent does not possess:

```text
la mémoire informelle
de l'équipe.
```

Without specs, it must reconstruct:

```text
règles métier
architecture
exceptions
intentions.
```

As Brownfield specs grow:

```text
nouvel agent
    ↓
moins d'enquête
+
moins d'hypothèses.
```

We thus return to the principle of Chapter 9:

```text
la connaissance doit appartenir
au projet
plus qu'à la conversation.
```

---

# 11.46 AI-Assisted Reverse Engineering

It is naturally tempting to ask:

```text
"Analyse le dépôt
et génère toutes les specs."
```

An agent can indeed help extract behaviors from:

```text
code
tests
documentation.
```

But important caution is required.

A ticket opened in 2026 on the OpenSpec repository specifically highlights that there is still no general native workflow for automatically reverse-engineering specs from an existing implementation; the workaround consists of asking the agent to produce these specs, then having them reviewed by humans before transforming them into the source of truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/724?utm_source=chatgpt.com "[Feature Request] Reverse-engineer specs from existing ..."))

In other words:

```text
AI extraction
    ↓
DRAFT
```

and not:

```text
AI extraction
    ↓
GROUND TRUTH.
```

---

# 11.47 Why Full Automatic Generation Is Risky

Suppose the agent analyzes:

```text
500 000 lignes de code.
```

It can:

```text
manquer des comportements
```

```text
mal comprendre certaines conditions
```

```text
prendre du code mort pour du code actif
```

```text
prendre un bug pour un Requirement
```

```text
confondre implémentation et intention.
```

The amount of generated Markdown can be impressive while giving a false sense of certainty.

We obtain:

```text
100 % documentation generated
```

but perhaps:

```text
70 % behavior correctly understood.
```

The second measure is obviously the most important.

---

# 11.48 Prefer Targeted Extraction

Rather than:

```text
"Spec toute l'application."
```

we can ask:

```text
"Analyse la capability authentication
nécessaire au changement add-github-auth."
```

Then:

```text
"Propose une baseline minimale
des comportements existants
qui doivent rester stables."
```

Then human review.

This approach reduces:

```text
le volume
+
le risque
+
le coût de validation.
```

---

# 11.49 The Slice Rule

We can formalize a strategy:

```text
CHANGE
    ↓
TOUCHED SLICE
    ↓
SPEC THAT SLICE
```

For example:

```text
Change:
add-refund-reason
```

The affected slice is:

```text
Payment Refund
```

We specify:

```text
refund request
refund eligibility
refund reason
```

not:

```text
tout le système de paiement.
```

This logic directly corresponds to the official OpenSpec Brownfield guide. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.50 Defining the Slice Boundary

The difficulty lies in determining:

```text
Quelle partie du comportement
doit être comprise ?
```

Take:

```text
add-github-auth.
```

We probably need to understand:

```text
authentication
sessions
user identities.
```

But not necessarily:

```text
billing
shipping
reporting.
```

The boundary is defined by:

```text
les dépendances fonctionnelles
du changement.
```

---

# 11.51 Existing Spec Becomes the New Baseline

Once:

```text
add-github-auth
```

archived, we obtain:

```text
openspec/specs/authentication/spec.md
```

containing:

```text
Password Authentication
GitHub Authentication
Session behavior
```

The next change:

```text
add-passkeys
```

no longer starts from scratch.

It can read:

```text
la baseline déjà existante.
```

```mermaid
graph LR
    A[First Brownfield Change]
    --> S1[Baseline Spec]

    S1 --> B[Second Change]
    --> S2[Improved Spec]

    S2 --> C[Third Change]
```

Thus, the value of OpenSpec increases progressively.

---

# 11.52 Beware of Spec Drift on Partially Covered Projects

In a progressive migration, some parts of the system have specs while others do not.

We must then avoid:

```text
Code change
    ↓
dans une capability spécifiée

Spec
    ↓
non mise à jour.
```

Otherwise:

```text
le projet commence
à disposer de specs
mais elles deviennent rapidement fausses.
```

Once a zone enters the OpenSpec source of truth, future changes affecting its behavior should normally evolve the corresponding spec.

---

# 11.53 Define a Team Rule

A team can adopt a rule such as:

```text
Si un changement modifie
un comportement déjà couvert
par OpenSpec,
la spec correspondante doit évoluer.
```

And:

```text
Si un changement touche
une capability encore non spécifiée,
nous spécifions au minimum
le comportement nécessaire
à ce changement.
```

This rule enables progressive adoption without creating:

```text
deux mondes incohérents.
```

---

# 11.54 Brownfield and Manually Modified Code

It is not necessary for all code to be produced by an OpenSpec agent.

A developer can manually modify:

```text
src/
```

But if this modification changes:

```text
un comportement spécifié,
```

it must also adapt:

```text
les specs.
```

Otherwise we create:

```text
Spec Drift.
```

OpenSpec remains primarily a spec-first workflow; discussions and requests around the project highlight that it is possible to retroactively reconstruct specs from a manual implementation using an agent, but this is not the primary path nor a fully native workflow today. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/724?utm_source=chatgpt.com "[Feature Request] Reverse-engineer specs from existing ..."))

---

# 11.55 Start with the spec even on an old project

The fact that code already exists does not mean:

```text
code-first forever.
```

For a new change:

```text
Legacy code
    ↓
Explore
    ↓
Spec the intended change
    ↓
Implement.
```

Thus, the introduction of OpenSpec gradually shifts the development approach:

```text
Past
    ↓
Code → documentation éventuelle

Future
    ↓
Spec → code.
```

---

# 11.56 Bugfix Spec-First

Consider an urgent bug.

We might be tempted to do:

```text
Bug
    ↓
Fix immédiatement
    ↓
Tests
```

For a trivial fix, this may be acceptable depending on team practices.

But for an important functional rule:

```text
Bug
    ↓
Définir comportement correct
    ↓
Scenario de régression
    ↓
Fix
    ↓
Test.
```

We then obtain a durable understanding of the corrected behavior.

---

# 11.57 Refactor Spec-Preserved

For a refactoring:

```text
Current Spec
    ↓
must remain valid.
```

We can use existing specs as a safety net.

```mermaid
graph LR
    S[Current Specs]
    --> R[Refactor]
    --> V[Verify]
    --> S2[Same Behavior]
```

If a test fails or behavior changes, we must ask:

```text
Régression ?
```

or:

```text
nouvelle décision volontaire ?
```

---

# 11.58 Brownfield and characterization tests

On legacy systems, **characterization tests** are sometimes used to capture existing behavior before modifying it.

The logic is:

```text
Observer current behavior
    ↓
Write tests that capture it
    ↓
Refactor safely.
```

OpenSpec can play a complementary role:

```text
Characterization Test
    ↓
What does the implementation currently do?

OpenSpec
    ↓
Which of those behaviors
do we intentionally guarantee?
```

This distinction is extremely important.

---

# 11.59 Characterization does not mean Requirement

A characterization test can capture:

```text
un comportement étrange
mais existant.
```

For example:

```text
La recherche renvoie
un doublon dans un cas précis.
```

The test can help understand the system.

But we obviously would not write:

```markdown
The system SHALL return duplicate results...
```

if we consider this behavior a bug.

We have:

```text
Characterization
    ↓
Observation

Requirement
    ↓
Intention.
```

---

# 11.60 Brownfield and technical debt

During exploration, the agent may discover:

```text
code dupliqué
anciennes dépendances
architecture confuse
absence de tests
tables inutilisées.
```

It would be tempting to integrate all of this into the same change.

For example:

```text
Change:
add-github-auth
```

becomes:

```text
add-github-auth
+
rewrite-authentication
+
remove-legacy-db
+
refactor-user-model
+
upgrade-framework.
```

We end up with a:

```text
Giant Change.
```

It is preferable to distinguish:

```text
nécessaire au change actuel
```

from:

```text
amélioration découverte.
```

---

# 11.61 Record improvements without expanding scope

The proposal might state:

```markdown
## Out of scope

- migration of the entire authentication subsystem;
- removal of the legacy session implementation;
- general user model refactoring.
```

Other issues may become:

```text
futurs issues
```

or:

```text
futurs changes.
```

Thus:

```text
exploration large
```

does not mean:

```text
scope large.
```

---

# 11.62 Brownfield and invisible dependencies

Older systems often have undocumented dependencies.

Consider:

```text
SessionService
```

which is used by:

```text
Web UI
API
Admin interface
background jobs.
```

A local change can produce global effects.

Before a Brownfield change, exploration must therefore identify:

```text
les consommateurs
les interfaces
les tests
les données partagées.
```

This step is particularly important before:

```text
refactoring
migration
suppression.
```

---

# 11.63 Use design to document discovered dependencies

For example:

```markdown
## Existing Architecture

SessionService is consumed by:

- WebAuthenticationService
- ApiTokenBridge
- AdminImpersonationService

The migration must preserve
the existing SessionService interface.
```

We do not necessarily transform this information into a Requirement.

It belongs more to the:

```text
design.
```

---

# 11.64 Brownfield and data migrations

Modifying an existing system often involves:

```text
des données déjà présentes.
```

Consider:

```text
add github_user_id
```

to:

```text
3 millions d'utilisateurs.
```

We must consider:

```text
migration
nullability
rollback
compatibilité ancienne version
déploiement progressif.
```

User behavior may remain simple:

```text
Un utilisateur peut associer GitHub.
```

But Brownfield design can be significantly more complex.

---

# 11.65 Upward and downward compatibility

During progressive deployment:

```text
Version N
```

and:

```text
Version N+1
```

can run simultaneously.

The design must then sometimes handle:

```text
ancienne base
nouvelle base
anciens clients
nouveaux clients.
```

OpenSpec allows us to maintain:

```text
le Requirement fonctionnel
```

separated:

```text
de la stratégie de migration.
```

---

# 11.66 Example migration

### Spec

```markdown
### Requirement: GitHub Identity Association

The system SHALL allow an authenticated user
to associate a GitHub identity
with their local account.
```

### Design

```text
Add external_identity table.

Deploy in three stages:

1. create nullable infrastructure;
2. deploy application support;
3. enable feature.
```

### Tasks

```markdown
- [ ] Create external_identity table
- [ ] Deploy backward-compatible model
- [ ] Implement association
- [ ] Enable feature flag
```

We keep:

```text
WHAT
```

separated from:

```text
MIGRATION HOW.
```

---

# 11.67 Brownfield and Feature Flags

Existing projects often use:

```text
feature flags
```

to deploy incrementally.

The spec can define:

```text
le comportement lorsque
la fonctionnalité est disponible.
```

The design can specify:

```text
la stratégie d'activation.
```

For example:

### Spec

```markdown
The system SHALL allow GitHub authentication
for users to whom the feature is enabled.
```

### Design

```text
Feature flag:
github_authentication
```

The flag becomes a technical deployment mechanism.

---

# 11.68 Do not specify the flag if it is not contractual

If the feature flag is purely temporary:

```text
migration technique
```

it can remain in:

```text
design/tasks.
```

If the behavior:

```text
certains clients ont la fonctionnalité
et d'autres non
```

constitutes a durable contract, it may instead be part of the spec.

Once again:

```text
Implementation detail
```

versus:

```text
Observable behavior.
```

---

# 11.69 Brownfield and existing APIs

Public APIs are a particularly important case.

An old API may be used by:

```text
applications mobiles
clients
partenaires
scripts
services internes.
```

A simple code modification can become:

```text
breaking change.
```

The baseline OpenSpec can help formalize:

```text
status codes
compatibilité
formats
comportements d'erreur.
```

---

# 11.70 Example: Historical API

Existing spec reconstructed:

```markdown
### Requirement: Unknown User Response

The API SHALL return HTTP 404
when the requested user does not exist.
```

A refactoring must not accidentally produce:

```text
HTTP 500.
```

The spec becomes a safeguard against behavioral regressions.

---

# 11.71 Brownfield and hidden business rules in code

Consider:

```python
if customer.country == "FR" and total >= 100:
    shipping = 0
```

This rule may represent:

```text
une décision commerciale importante.
```

But it is hidden in:

```text
du code.
```

When a change touches this area, we can bring it up to:

```markdown
### Requirement: Free Shipping in France

The system SHALL provide free standard shipping
for eligible French orders of at least €100.
```

We transform:

```text
règle implicite
```

into:

```text
contrat explicite.
```

---

# 11.72 The rules that merit the most extraction

The best candidates are often:

```text
seuils
permissions
états
règles fiscales
règles tarifaires
contraintes temporelles
conditions d'éligibilité
mécanismes de sécurité.
```

Because these rules are:

```text
importantes
mais facilement cachées dans l'implémentation.
```

---

# 11.73 Brownfield and state machines

An old system may sometimes have implicit state transitions.

For example:

```text
Order
    ↓
pending
paid
shipped
cancelled
refunded.
```

The code may contain scattered conditions.

When making a change, we can formalize:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid
    Paid --> Shipped
    Paid --> Refunded
    Pending --> Cancelled
```

Then write the corresponding Requirements for important transitions.

The spec becomes a way to gradually reconstruct the implicit business model.

---

# 11.74 Brownfield and unknown architecture

Before creating:

```text
design.md
```

the agent must not assume:

```text
MVC
Hexagonal
Clean Architecture
Microservices
```

simply because such architectures are common.

It must observe:

```text
la réalité du dépôt.
```

We should prefer:

```text
Existing architecture
    ↓
Design compatible
```

over:

```text
Favorite architecture of agent
    ↓
Forced redesign.
```

---

# 11.75 Respecting existing conventions

A Brownfield project often has:

```text
conventions de nommage
structure de fichiers
pattern de repository
gestion d'erreurs
framework de tests.
```

The design of a small change should generally:

```text
s'intégrer à l'existant
```

rather than:

```text
inventer une seconde architecture.
```

Unless, of course, the change explicitly aims to modify the architecture.

---

# 11.76 Use `config.yaml` to capture discovered invariants

During multiple changes, we can discover:

```text
Python/FastAPI
PostgreSQL
pytest

all timestamps UTC
public APIs backwards compatible
migrations reversible.
```

These insights are useful across multiple changes.

They can gradually join:

```text
openspec/config.yaml.
```

Thus, Brownfield work enriches not only:

```text
specs/
```

but also:

```text
le contexte global du projet.
```

---

# 11.77 From local knowledge to global knowledge

Consider a discovery in a change:

```text
"Tous les timestamps métier
sont en UTC."
```

If it concerns only a single feature:

```text
design.md
```

may suffice.

If it turns out to be a global convention:

```text
config.yaml
```

is more appropriate.

We can therefore gradually promote:

```text
Local Discovery
    ↓
Project Convention.
```

---

# 11.78 Very large existing project

Consider:

```text
2 millions de lignes
100 services
50 équipes.
```

The idea:

```text
Créer une spec centrale
de tout le système
```

may become unrealistic.

We can work:

```text
par domaine
par service
par capability
par hotspot.
```

The Brownfield-first philosophy of OpenSpec is precisely interesting because it avoids making adoption conditional on an initial exhaustive inventory. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.79 Be cautious of organizational boundaries

On a large project:

```text
Payments
```

may belong to one team.

```text
Authentication
```

to another.

The construction of specs should respect:

```text
ownership
```

and:

```text
responsabilités métier.
```

It can be dangerous for one team to formalize alone:

```text
une règle métier
dont elle n'est pas propriétaire.
```

---

# 11.80 Brownfield multi-repository

A project can be split across:

```text
frontend repository
backend repository
mobile repository
infrastructure repository.
```

A feature can span multiple repositories.

To date, the need for multi-repository management remains a topic of discussion within the OpenSpec project; an official 2026 ticket precisely outlines the difficulty of deciding where to maintain the spec when the same change affects multiple repositories. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/725?utm_source=chatgpt.com "[Feature Request] Multi-repository / microservice spec ..."))

This means a team convention must be established:

```text
où vit la source de vérité ?
```

---

# 11.81 Possible Strategy for Multiple Repositories

For example:

```text
product-specs/
    ↓
Requirements transverses

backend/
    ↓
Design backend

frontend/
    ↓
Design frontend
```

or:

```text
backend repository
    ↓
capability owner
    ↓
OpenSpec source of truth
```

Other repositories then reference this source.

There is no universal solution; it depends on:

```text
l'ownership
du déploiement
de l'organisation.
```

---

# 11.82 Anti-pattern: Big Bang Specification

```text
"Avant de commencer OpenSpec,
documentons les 300 modules."
```

We can call this:

```text
Big Bang Specification.
```

Problems:

```text
coût initial énorme
+
faible validation
+
documentation de zones inutilisées
+
risque de faux Requirements.
```

The recommended OpenSpec strategy is the opposite:

```text
small real change
    ↓
small useful spec
    ↓
repeat.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.83 Anti-pattern: Code Is Truth

```text
"Si le code fait cela,
c'est donc la Requirement."
```

This is particularly dangerous on:

```text
legacy.
```

The code is:

```text
une implémentation historique.
```

The spec must represent:

```text
le comportement intentionnel accepté.
```

---

# 11.84 Anti-pattern: Test Is Truth

Same issue:

```text
"Si un test l'affirme,
c'est forcément un Requirement."
```

A test can be:

```text
legacy
obsolète
trop lié à l'implémentation.
```

It constitutes:

```text
une preuve
```

but not necessarily:

```text
l'autorité métier.
```

---

# 11.85 Anti-pattern: Generate Everything With AI

```text
"Agent,
génère 200 specs
à partir de tout le dépôt."
```

Possible result:

```text
énorme quantité
de documentation
```

but impossible to validate properly.

Complete automatic reconstruction of specs from code remains an open topic in the OpenSpec project; today, the recommended path remains incremental adoption and human review of reverse-engineered specs. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.86 Anti-pattern: Spec Every Implementation Detail

On a complex legacy system, the agent may produce:

```text
Requirement:
Use UserRepository

Requirement:
Use Redis

Requirement:
Call LegacyAuthAdapter
```

We transform:

```text
architecture historique
```

into:

```text
contrat immuable.
```

This can make:

```text
les futurs refactorings
beaucoup plus difficiles.
```

What you need to extract is the following.

```text
le comportement
```

rather than:

```text
la structure actuelle du code.
```

---

# 11.87 Anti-pattern: Ignore Existing Behavior

The opposite extreme is to arrive at an old system and say:

```text
"Nous repartons de la spec idéale."
```

without analyzing:

```text
les utilisateurs existants
les clients API
les données
les intégrations.
```

The new spec may then produce:

```text
breaking changes involontaires.
```

Brownfield requires understanding:

```text
l'existant
```

before:

```text
de décider ce qui doit changer.
```

---

# 11.88 Anti-pattern: Giant Cleanup Change

During:

```text
add-user-avatar
```

the agent discovers:

```text
20 problèmes historiques.
```

and decides to fix everything.

The change becomes:

```text
avatar
+
auth refactor
+
database cleanup
+
framework upgrade
+
logging rewrite.
```

It becomes difficult to answer:

```text
Pourquoi ce changement existe-t-il ?
```

It is better to create separate intentions.

---

# 11.89 Anti-pattern: Spec Rot from Adoption

The worst scenario would be:

```text
Mois 1
    ↓
création de belles specs

Mois 2
    ↓
développeurs modifient directement le code

Mois 6
    ↓
specs totalement fausses.
```

Therefore, Brownfield success depends less on:

```text
la création initiale
```

than on:

```text
la discipline de maintenance.
```

---

# 11.90 Simple Adoption Policy

A team can adopt:

```text
RULE 1

No need to document
untouched legacy code.
```

```text
RULE 2

When behavior is changed,
the relevant spec must exist.
```

```text
RULE 3

If the capability has no spec,
create the minimum useful baseline.
```

```text
RULE 4

Never infer business intent
from code without review.
```

```text
RULE 5

Archive completed changes
to grow the source of truth.
```

This policy aligns well with OpenSpec's current Brownfield philosophy. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.91 Recommended Brownfield Workflow

We can propose:

```mermaid
flowchart TD
    A[Nouveau besoin]
    --> B{Capability déjà spécifiée ?}

    B -->|Oui| C[Lire current specs]

    B -->|Non| D[Explore existing code/tests/docs]
    D --> E[Create minimal baseline]

    C --> F[Propose Change]
    E --> F

    F --> G[Delta Specs]
    G --> H[Design]
    H --> I[Tasks]
    I --> J[Apply]
    J --> K[Verify]
    K --> L[Archive]

    L --> M[Expanded Current Specs]
```

---

# 11.92 Checklist: First Brownfield Change

Before starting:

```text
1. OpenSpec est-il initialisé ?

2. Quelle capability
   le changement touche-t-il ?

3. Existe-t-il déjà une spec ?

4. Quels fichiers implémentent
   réellement cette capability ?

5. Quels tests existent ?

6. Quelle documentation existe ?

7. Quels comportements semblent intentionnels ?

8. Quels comportements sont suspects ?

9. Quelles règles nécessitent
   une validation métier ?

10. Quelle baseline minimale
    devons-nous formaliser ?

11. Quel comportement
    voulons-nous réellement changer ?
```

---

# 11.93 Checklist: Assisted Baseline Generation

When an agent proposes a baseline:

```text
1. Chaque Requirement
   correspond-il à un comportement voulu ?

2. L'agent a-t-il confondu
   code et intention ?

3. Des bugs ont-ils été
   transformés en Requirements ?

4. Des détails techniques
   devraient-ils être déplacés
   vers design.md ?

5. Les affirmations "always",
   "never", "only"
   sont-elles réellement prouvées ?

6. Les tests et la spec
   sont-ils cohérents ?

7. La documentation existante
   contredit-elle certains comportements ?

8. Un expert métier
   doit-il valider certaines règles ?

9. La spec est-elle suffisamment petite
   pour être réellement revue ?

10. Sommes-nous en train
    de spécifier davantage
    que nécessaire ?
```

---

# 11.94 Checklist: Brownfield Bugfix

For a bug:

```text
1. Quel comportement observe-t-on ?

2. Quel comportement devrait-on observer ?

3. Existe-t-il déjà un Requirement ?

4. Si oui, le code viole-t-il ce Requirement ?

5. Sinon, faut-il créer
   un nouveau Requirement ?

6. Peut-on écrire
   un Scenario de régression ?

7. Quel test automatisé
   doit vérifier ce scénario ?

8. Le fix modifie-t-il
   d'autres comportements ?
```

---

# 11.95 Checklist: Brownfield Refactoring

For a refactoring:

```text
1. Quels comportements doivent rester identiques ?

2. Ces comportements sont-ils spécifiés ?

3. Les tests permettent-ils
   de les vérifier ?

4. Le design actuel doit-il être documenté ?

5. La nouvelle architecture
   change-t-elle un comportement observable ?

6. Si non,
   faut-il réellement une Delta Spec ?

7. Existe-t-il une migration ?

8. Comment revenir en arrière ?

9. Les performances ou contraintes
   font-elles partie du contrat ?

10. Verify confirme-t-il
    la préservation du comportement ?
```

---

# 11.96 Checklist: Legacy Behavior Removal

```text
1. Le comportement est-il encore utilisé ?

2. Par quels utilisateurs / clients ?

3. Existe-t-il un contrat externe ?

4. Existe-t-il un Requirement ?

5. Quelle migration est nécessaire ?

6. Le changement est-il breaking ?

7. Quel délai de compatibilité
   faut-il conserver ?

8. Les données historiques
   doivent-elles être migrées ?

9. Les tests legacy
   peuvent-ils être supprimés ?

10. La section REMOVED
    explique-t-elle pourquoi ?
```

---

# 11.97 Complete Example

Consider a legacy application with the following structure.

```text
myapp/
├── auth.py
├── sessions.py
├── users.py
├── tests/
└── docs/
```

We want to:

```text
Ajouter GitHub OAuth.
```

### Step 1 — Initialization

```bash
openspec init
```

### Step 2 — Exploration

We discover:

```text
Password authentication

Sessions = 60 minutes

Disabled users rejected

Remember Me available

SessionService already exists.
```

### Step 3 — Validation

We also learn that:

```text
Remember Me
```

is officially deprecated but still present.

Therefore, we do not interpret it as:

```text
une nouvelle règle à pérenniser.
```

### Step 4 — Minimum Baseline

```text
openspec/specs/authentication/spec.md
```

contains:

```text
Password Authentication
Disabled Account
Session Timeout.
```

### Step 5 — Change

```text
changes/add-github-auth/
```

Delta:

```text
ADDED
GitHub Authentication
```

### Step 6 — Design

```text
Reuse SessionService
Use OAuth state validation
Do not persist GitHub access tokens.
```

### Step 7 — Apply

Implementation.

### Step 8 — Verify

Compare:

```text
baseline
delta
design
tasks
code
tests.
```

### Step 9 — Archive

The main specs now contain:

```text
Password Authentication
Disabled Account
Session Timeout
GitHub Authentication.
```

We have started documenting the legacy without ever having documented:

```text
100 % du projet.
```

---

# 11.98 After several months

First change:

```text
authentication.
```

Second:

```text
payments.
```

Third:

```text
notifications.
```

Fourth:

```text
permissions.
```

We gradually obtain:

```text
openspec/specs/
├── authentication/
├── payments/
├── notifications/
└── permissions/
```

The specs base then reflects:

```text
les zones les plus actives
et les plus importantes
du logiciel.
```

This is exactly the progressive adoption model described by the official OpenSpec guide for existing projects. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 11.99 The goal is not 100% coverage

A management error would be to turn OpenSpec into a metric:

```text
% du code couvert par des specs.
```

For example:

```text
objectif :
100 % avant fin du trimestre.
```

This could encourage producing:

```text
beaucoup de specs
peu relues
peu utiles.
```

A better question is:

```text
Les parties importantes
que nous modifions
possèdent-elles suffisamment
de specs pour réduire le risque ?
```

We must measure:

```text
la valeur de la connaissance
```

and not simply:

```text
le volume de Markdown.
```

---

# 11.100 Summary of the Brownfield Model

The model can be summarized as:

```text
EXISTING CODE
      ↓
EXPLORE
      ↓
UNDERSTAND
      ↓
VALIDATE INTENT
      ↓
MINIMAL BASELINE
      ↓
CHANGE
      ↓
DELTA SPEC
      ↓
IMPLEMENT
      ↓
VERIFY
      ↓
ARCHIVE
      ↓
RICHER SOURCE OF TRUTH
```

```mermaid
graph TD
    CODE[Existing Code]
    TEST[Existing Tests]
    DOC[Existing Docs]

    CODE --> EXP[Explore]
    TEST --> EXP
    DOC --> EXP

    EXP --> INTENT[Determine Intended Behavior]
    INTENT --> BASE[Minimal Baseline]

    BASE --> CHANGE[OpenSpec Change]
    CHANGE --> DELTA[Delta Specs]
    DELTA --> IMPLEMENT[Implementation]
    IMPLEMENT --> VERIFY[Verification]
    VERIFY --> ARCHIVE[Archive]

    ARCHIVE --> SPECS[Expanded Current Specs]
```

---

# Conclusion

Adopting OpenSpec in an existing project should not begin with:

```text
"Documentons tout."
```

It should begin with:

```text
"Quel est le prochain changement
que nous devons réellement effectuer ?"
```

Then:

```text
Quelle partie du système
devons-nous comprendre
pour effectuer correctement
ce changement ?
```

OpenSpec is explicitly designed around this **Brownfield-first** approach: it is not necessary to specify an entire existing application. Specs grow progressively, change after change, around the parts of the system actually being worked on. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

The fundamental rule can be summarized as:

```text
DO NOT SPEC THE WHOLE CODEBASE.

SPEC THE SLICE
YOU ARE ABOUT TO CHANGE.
```

But a second rule is equally important:

```text
EXISTING BEHAVIOR
≠
AUTOMATIC REQUIREMENT.
```

Existing code, tests, and documentation constitute:

```text
des preuves
```

allowing to understand the system.

They do not automatically constitute:

```text
la volonté métier.
```

Therefore, it is always necessary to distinguish:

```text
WHAT THE SYSTEM DOES
```

from:

```text
WHAT THE SYSTEM SHOULD DO.
```

This is particularly important when AI agents are used to reconstruct specs from an old project. A complete automatic reverse engineering feature remains an evolving topic for OpenSpec; today, specs produced from code should be considered as **drafts to validate**, not as automatically reliable truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/724?utm_source=chatgpt.com "[Feature Request] Reverse-engineer specs from existing ..."))

We can finally conclude:

```text
Code existant
    ↓
Observation

Tests existants
    ↓
Evidence

Documentation existante
    ↓
Evidence

Connaissance métier
    ↓
Intent

OpenSpec
    ↓
Accepted Contract
```

And the virtuous cycle becomes:

```mermaid
graph LR
    A[Legacy Code]
    --> B[First Real Change]
    --> C[First Specs]
    --> D[Second Change]
    --> E[Better Specs]
    --> F[Third Change]
    --> G[Growing Project Knowledge]
```

Thus, OpenSpec allows gradually transforming a project where knowledge is primarily locked in:

```text
le code
les développeurs
les tests
les tickets
les conversations
```

into a project where an increasing part of the expected behavior becomes:

```text
explicite
+
versionnée
+
reviewable
+
réutilisable
+
accessible aux humains
+
accessible aux agents IA.
```

The next chapter can then use this base to perform a complete **OpenSpec case study**, from a natural language requirement to exploring an existing project, creating the proposal, Delta Specs, design, and tasks, then implementation, verification, and archiving.

---
# 12. Complete Case Study — Add GitHub OAuth to an Existing Application

The previous chapters have separately studied:

```text
le Spec-Driven Development
OpenSpec
les artefacts
les Requirements
les Delta Specs
le workflow
les agents IA
Git
le Brownfield
```

We are now going to bring all these concepts together in a **complete case study**.

The goal is to start from a need expressed in natural language:

```text
Je veux permettre aux utilisateurs
de se connecter avec leur compte GitHub.
```

and proceed to:

```text
une fonctionnalité implémentée
+
testée
+
vérifiée
+
intégrée aux specs principales
+
archivée.
```

The workflow being studied is:

```mermaid
flowchart LR
    A[Besoin]
    --> B[Explore]
    --> C[Baseline]
    --> D[Propose]
    --> E[Review]
    --> F[Apply]
    --> G[Verify]
    --> H[Archive]
    --> I[Updated Specs]
```

We will deliberately use a **Brownfield project**, as it more closely reflects real-world software development.

OpenSpec organizes changes around `proposal.md`, Delta Specs, `design.md`, and `tasks.md`. The quick path `/opsx:propose` creates these artifacts and directly prepares the change for `/opsx:apply`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md "OpenSpec/docs/commands.md at main · Fission-AI/OpenSpec · GitHub"))

---

## 12.1 The Starting Project

Consider a fictional application called:

```text
TaskForge
```

TaskForge is a web application for project management.

It has existed for several years.

Its stack is:

```text
Python 3.13
FastAPI
SQLAlchemy
PostgreSQL
pytest
```

The application already has:

```text
création de compte
authentification email / mot de passe
sessions serveur
désactivation de compte
gestion du profil
```

but:

```text
aucune authentification externe.
```

The simplified project organization is:

```text
taskforge/
├── app/
│   ├── auth/
│   │   ├── routes.py
│   │   ├── service.py
│   │   └── sessions.py
│   │
│   ├── users/
│   │   ├── models.py
│   │   ├── repository.py
│   │   └── routes.py
│   │
│   └── main.py
│
├── tests/
│   ├── auth/
│   └── users/
│
├── docs/
│
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   └── changes/
│
└── pyproject.toml
```

Since this is a Brownfield project, `openspec/specs/` is still partially filled.

OpenSpec precisely anticipates this model: `specs/` contains the currently accepted behavior and `changes/` contains the proposed modifications. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.2 The Initial Need

The product manager formulates the following request:

```text
Nous aimerions permettre aux utilisateurs
de se connecter avec GitHub.
```

This sentence appears simple.

But it does not yet constitute a specification.

It leaves many questions open.

```text
Un compte GitHub inconnu
crée-t-il automatiquement un utilisateur ?

Comment associe-t-on GitHub
à un compte existant ?

Peut-on associer plusieurs comptes GitHub ?

Un compte TaskForge désactivé
peut-il se connecter avec GitHub ?

L'authentification par mot de passe
reste-t-elle disponible ?

Conservons-nous les tokens GitHub ?

GitHub devient-il obligatoire ?

Que se passe-t-il
si l'autorisation GitHub échoue ?
```

We exactly encounter the problem studied in Chapter 1:

```text
besoin
≠
spécification.
```

---

# 12.3 Why Not Start Coding Directly?

We could simply ask an agent:

```text
Ajoute GitHub OAuth.
```

The agent might then decide on its own:

```text
créer automatiquement les utilisateurs
stocker le token GitHub
modifier le modèle User
remplacer le login existant
ajouter plusieurs routes
```

Some of these decisions might technically be consistent.

But they would not necessarily be:

```text
fonctionnellement correctes.
```

Therefore, we choose:

```text
comprendre
    ↓
spécifier
    ↓
concevoir
    ↓
implémenter.
```

---

# 12.4 First Step: `/opsx:explore`

Since we are working on an existing system, we begin by examining the current authentication.

```text
/opsx:explore
```

We can give the agent:

```text
Analyse l'authentification actuelle de TaskForge.

Je souhaite ajouter une authentification GitHub.

Avant de proposer une solution, identifie :

- le mécanisme actuel d'authentification ;
- la manière dont les sessions sont créées ;
- la gestion des comptes désactivés ;
- les dépendances avec User ;
- les tests existants ;
- les règles qui semblent importantes à préserver.

Ne modifie aucun fichier.
```

`/opsx:explore` is specifically designed to investigate the repository, compare options, and clarify a need without creating change artifacts. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md "OpenSpec/docs/commands.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.5 Exploration Results

Suppose the agent discovers:

```text
1. PasswordAuthService vérifie actuellement
   email + mot de passe.

2. SessionService crée toutes
   les sessions applicatives.

3. Les comptes possèdent un état :
   ACTIVE
   DISABLED.

4. Un compte DISABLED
   est rejeté avant création de session.

5. Aucun mécanisme d'identité externe
   n'existe.

6. La table users contient actuellement :
   id
   email
   password_hash
   status

7. Les tests couvrent :
   login réussi
   mauvais mot de passe
   utilisateur désactivé
   logout
   expiration de session.
```

We can represent the existing architecture:

```mermaid
flowchart LR
    U[Utilisateur]
    --> R[Login Route]
    --> A[PasswordAuthService]
    --> DB[(Users)]

    A --> S[SessionService]
    --> SESSION[Session]
```

---

# 12.6 Observing Is Not Yet Deciding

At this stage, we know:

```text
comment fonctionne TaskForge aujourd'hui.
```

But some decisions remain to be made.

For example:

```text
La table users
ne contient pas de github_id.
```

This does not automatically mean:

```text
qu'il faut ajouter github_id
dans users.
```

Similarly:

```text
l'application n'a jamais stocké
d'identités externes.
```

does not mean:

```text
qu'une seule identité externe
sera supportée pour toujours.
```

The exploration produces:

```text
des faits.
```

The design will produce:

```text
des décisions.
```

---

# 12.7 Clarifying Business Rules

After discussing with the product manager, we obtain the following decisions:

```text
GitHub est un moyen de connexion supplémentaire.

L'authentification email / mot de passe reste disponible.

Un utilisateur doit d'abord associer GitHub
depuis son compte TaskForge existant.

Une identité GitHub inconnue
ne crée jamais automatiquement un compte.

Une identité GitHub
ne peut appartenir qu'à un utilisateur TaskForge.

Un utilisateur TaskForge désactivé
ne peut pas se connecter avec GitHub.

GitHub n'est jamais
le propriétaire des sessions TaskForge.

Les tokens GitHub
n'ont pas besoin d'être conservés
après l'authentification.
```

We have now transformed:

```text
"Ajoute GitHub OAuth"
```

into a much more precise set of decisions.

---

# 12.8 Identify the Current Behavior to Preserve

Since the project is Brownfield, we must check the current specs.

Suppose that:

```text
openspec/specs/authentication/spec.md
```

already contains:

```markdown
# Authentication

## Requirements

### Requirement: Password Authentication

The system SHALL authenticate
an active registered user
when valid email and password credentials are provided.

#### Scenario: Successful authentication

- GIVEN an active registered user
- WHEN valid credentials are submitted
- THEN the user SHALL be authenticated


### Requirement: Disabled Account Authentication

The system SHALL reject authentication
for a disabled account.

#### Scenario: Disabled user submits valid credentials

- GIVEN a disabled registered user
- WHEN valid credentials are submitted
- THEN authentication SHALL be rejected


### Requirement: Application Session

The system SHALL establish
an application session
after successful authentication.

#### Scenario: Successful authentication creates session

- GIVEN an unauthenticated active registered user
- WHEN authentication succeeds
- THEN an authenticated application session SHALL be established
```

This spec constitutes our baseline.

---

# 12.9 Define the Functional Impact

We can now determine which capabilities are affected.

The change primarily impacts:

```text
authentication
```

but also:

```text
users
```

because a user must be able to associate a GitHub identity with their account.

Therefore, we will produce:

```text
changes/add-github-auth/
└── specs/
    ├── authentication/
    │   └── spec.md
    └── users/
        └── spec.md
```

A single OpenSpec change can contain multiple Delta Specs when its intention spans multiple domains; the change directory remains the work unit that groups all its artifacts. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/glossary.md?utm_source=chatgpt.com "glossary.md - Fission-AI/OpenSpec"))

---

# 12.10 Create the Change

We can now run:

```text
/opsx:propose add-github-auth
```

The `propose` path creates the change directory and, with the `spec-driven` schema, produces the necessary artifacts before implementation: proposal, specs, design, and tasks. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md "OpenSpec/docs/commands.md at main · Fission-AI/OpenSpec · GitHub"))

Conceptually, we obtain:

```text
openspec/
└── changes/
    └── add-github-auth/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            ├── authentication/
            │   └── spec.md
            └── users/
                └── spec.md
```

---

# 12.11 Build `proposal.md`

The proposal primarily addresses:

```text
Pourquoi ?
Quoi ?
Quel périmètre ?
```

OpenSpec defines `proposal.md` as the artifact capturing the change's intention and scope. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

A first version could be:

```markdown
# Proposal: Add GitHub Authentication

## Intent

Allow existing TaskForge users
to authenticate using a GitHub identity
associated with their TaskForge account.

The feature provides an alternative
to email/password authentication
without changing the existing application
session model.

## Scope

In scope:

- associate a GitHub identity
  with an authenticated TaskForge account;
- authenticate using an associated GitHub identity;
- reject GitHub authentication
  for unknown identities;
- reject authentication
  for disabled TaskForge accounts;
- preserve existing password authentication;
- reuse the existing application session mechanism.

## Out of scope

- automatic account creation from GitHub;
- replacement of password authentication;
- synchronization of GitHub profile data;
- GitHub API access after authentication;
- support for additional OAuth providers;
- multiple GitHub identities per TaskForge account.

## Impact

Affected capabilities:

- authentication;
- users.

The feature requires persistent storage
for the association between
a TaskForge user and a GitHub identity.
```

---

# 12.12 The Importance of Non-Goals

The section:

```text
Out of scope
```

is particularly important.

Without it, an agent could reasonably decide:

```text
GitHub login
    ↓
unknown identity
    ↓
create TaskForge account.
```

But our decision is:

```text
unknown identity
    ↓
reject.
```

The non-goal:

```text
automatic account creation from GitHub
```

explicitly reduces the scope.

We can represent:

```mermaid
graph TD
    P[Proposal]

    P --> IN[In scope]
    P --> OUT[Out of scope]

    IN --> A[Authentication]
    IN --> B[Association]

    OUT --> C[Auto signup]
    OUT --> D[GitHub API integration]
    OUT --> E[Other providers]
```

---

# 12.13 Build the Authentication Delta Spec

Since GitHub Authentication does not yet exist, we use:

```markdown
## ADDED Requirements
```

Delta Specs describe only what changes relative to the main specs; OpenSpec uses `ADDED`, `MODIFIED`, and `REMOVED` to express these changes. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

We can write:

```markdown
# Delta for Authentication

## ADDED Requirements

### Requirement: GitHub Authentication

The system SHALL allow an active registered user
to authenticate through a GitHub identity
already associated with that user's TaskForge account.

#### Scenario: Successful GitHub authentication

- GIVEN an active registered TaskForge user
- AND a GitHub identity associated with that user
- WHEN GitHub successfully authenticates that identity
- THEN the TaskForge user SHALL be authenticated
- AND an application session SHALL be established


#### Scenario: Unknown GitHub identity

- GIVEN a successfully authenticated GitHub identity
- AND no TaskForge user associated with that identity
- WHEN TaskForge processes the authentication result
- THEN TaskForge authentication SHALL be rejected
- AND no TaskForge account SHALL be created


#### Scenario: Disabled TaskForge account

- GIVEN a disabled TaskForge user
- AND a GitHub identity associated with that user
- WHEN GitHub successfully authenticates that identity
- THEN TaskForge authentication SHALL be rejected
- AND no application session SHALL be established
```

---

# 12.14 Why Not Modify `Password Authentication`?

We could have replaced:

```text
Password Authentication
```

with a large Requirement:

```text
Authentication
```

containing:

```text
password
+
GitHub.
```

But the password behavior does not change.

Therefore, we prefer:

```text
Existing:
Password Authentication

ADDED:
GitHub Authentication
```

This better respects:

```text
1 Requirement
=
1 comportement cohérent.
```

The delta precisely indicates:

```text
ce qui est réellement nouveau.
```

---

# 12.15 Add OAuth Return Validation

We also wish to explicitly specify an observable security behavior.

We add:

```markdown
### Requirement: GitHub Authorization Request Validation

The system SHALL reject
a GitHub authentication result
that cannot be associated
with the authorization request
initiated by the current client.

#### Scenario: Invalid authorization callback

- GIVEN a GitHub authentication flow
- WHEN the callback cannot be validated
  against the corresponding authorization request
- THEN authentication SHALL be rejected
- AND no application session SHALL be established
```

We deliberately stay at the level:

```text
comportement.
```

We do not yet write:

```text
quelle classe
quel stockage
quelle bibliothèque
quel algorithme.
```

These details belong to the design.

OpenSpec specifically requires specs to focus on verifiable behaviors and move class, library, or mechanism choices to `design.md` or `tasks.md`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/openspec-conventions/spec.md "OpenSpec/openspec/specs/openspec-conventions/spec.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.16 Build the `users` Delta Spec

We must then allow an existing user to associate their GitHub account.

```markdown
# Delta for Users

## ADDED Requirements

### Requirement: GitHub Identity Association

The system SHALL allow
an authenticated active TaskForge user
to associate one GitHub identity
with their TaskForge account.

#### Scenario: Successful association

- GIVEN an authenticated active TaskForge user
- AND a GitHub identity not associated
  with another TaskForge account
- WHEN the user completes GitHub authorization
  for account association
- THEN the GitHub identity SHALL be associated
  with the authenticated TaskForge account


#### Scenario: GitHub identity already belongs to another user

- GIVEN an authenticated TaskForge user
- AND a GitHub identity already associated
  with another TaskForge account
- WHEN the user attempts to associate that identity
- THEN the association SHALL be rejected


#### Scenario: User already has a GitHub identity

- GIVEN an authenticated TaskForge user
- AND a GitHub identity already associated
  with that TaskForge account
- WHEN the user attempts to associate another GitHub identity
- THEN the association SHALL be rejected
```

We now have two distinct behaviors:

```text
Association
    ↓
utilisateur déjà connecté

Authentication
    ↓
utilisateur non connecté
```

---

# 12.17 Visualize the Requirements

```mermaid
graph TD
    GH[GitHub Integration]

    GH --> AUTH[Authentication]

    AUTH --> A1[Successful login]
    AUTH --> A2[Unknown identity rejected]
    AUTH --> A3[Disabled user rejected]
    AUTH --> A4[Invalid callback rejected]

    GH --> LINK[Identity Association]

    LINK --> L1[Successful association]
    LINK --> L2[Identity already used]
    LINK --> L3[Second identity rejected]
```

This representation already allows understanding much of the change without reading the code.

---

# 12.18 Review Delta Specs Before Design

This is where a human review becomes important.

We can ask:

```text
Le compte GitHub inconnu
doit-il réellement être rejeté ?

Un utilisateur peut-il associer
plusieurs comptes GitHub ?

Le compte désactivé
doit-il pouvoir associer GitHub ?

GitHub doit-il devenir
le seul mécanisme de login ?

La création de session
doit-elle rester identique ?
```

Assuming all answers confirm our spec.

We can proceed.

---

# 12.19 Build `design.md`

We now transition from:

```text
WHAT
```

to:

```text
HOW.
```

OpenSpec defines `design.md` as the artifact containing the technical approach and architectural decisions. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

We can write:

```markdown
# Design: GitHub Authentication

## Context

TaskForge currently supports
email/password authentication.

All successful authentication mechanisms
must eventually create an application session
through the existing SessionService.

The User model currently contains
no external identity information.

## Goals

- add GitHub as an authentication provider;
- preserve the existing session model;
- keep password authentication unchanged;
- prevent automatic local account creation;
- keep external identity management
  independent from the User table.

## Non-Goals

- generic support for every OAuth provider;
- persistent GitHub API access;
- profile synchronization;
- account creation through GitHub.
```

---

# 12.20 Data model decision

A quick solution would be:

```text
users.github_id
```

But we can anticipate that other providers might be added.

Therefore, we decide to create:

```text
external_identities
```

with:

```text
id
user_id
provider
provider_subject
created_at
```

We can document:

```markdown
## Decision: External Identity Model

External identities will be stored
in a dedicated `external_identities` table.

Each identity contains:

- local TaskForge user identifier;
- provider identifier;
- provider-specific subject identifier.

A provider identity
must be globally unique.

A TaskForge user may have
at most one GitHub identity
for the scope of this change.
```

Diagram:

```mermaid
erDiagram
    USER ||--o| EXTERNAL_IDENTITY : has

    USER {
        uuid id
        string email
        string password_hash
        string status
    }

    EXTERNAL_IDENTITY {
        uuid id
        uuid user_id
        string provider
        string provider_subject
        datetime created_at
    }
```

---

# 12.21 Why not store GitHub email directly?

We avoid using the GitHub email as the primary identity.

The change contract is about:

```text
une identité GitHub associée.
```

Therefore, the design chooses a stable provider identifier:

```text
provider + provider_subject
```

instead of:

```text
provider + email.
```

The exact details of retrieving this identifier belong to the GitHub integration, not to the Requirements.

---

# 12.22 Decision regarding sessions

During exploration, we discovered that:

```text
SessionService
```

is already responsible for sessions.

Therefore, we decide:

```markdown
## Decision: Session Reuse

GitHub authentication SHALL NOT introduce
a second application session mechanism.

After the GitHub identity has been resolved
to an active TaskForge user,
the existing SessionService will create
the application session.
```

Conceptually:

```mermaid
sequenceDiagram
    actor User
    participant GitHub
    participant Callback
    participant IdentityRepository
    participant SessionService

    User->>GitHub: Authenticate
    GitHub->>Callback: Authentication result
    Callback->>IdentityRepository: Resolve GitHub identity
    IdentityRepository-->>Callback: TaskForge user
    Callback->>SessionService: Create session
    SessionService-->>User: Authenticated session
```

---

# 12.23 Separating external integration from the domain

We can introduce three responsibilities.

```text
GitHubOAuthClient
    ↓
communication avec GitHub

ExternalIdentityRepository
    ↓
association provider ↔ user

AuthenticationService
    ↓
règles TaskForge
```

This avoids transforming:

```text
GitHub
```

into a central element of the user domain.

```mermaid
graph LR
    G[GitHub]
    --> O[GitHubOAuthClient]

    O --> A[AuthenticationService]

    A --> I[ExternalIdentityRepository]
    A --> S[SessionService]

    I --> DB[(PostgreSQL)]
```

---

# 12.24 Decision regarding GitHub tokens

Our need does not require:

```text
d'appeler l'API GitHub
plus tard.
```

Therefore, we decide:

```markdown
## Decision: GitHub Tokens

GitHub access credentials obtained
during authentication will be used only
to resolve the authenticated GitHub identity.

They will not be persisted
after the authentication or association flow completes.
```

This decision belongs to the:

```text
design
```

since it explains:

```text
comment l'intégration est réalisée.
```

The main functional behavior remains:

```text
GitHub identity
    ↓
TaskForge user.
```

---

# 12.25 Distinguish two flows

The design must handle two different operations.

### Association

```text
TaskForge user already authenticated
    ↓
authorize GitHub
    ↓
associate identity
```

### Authentication

```text
TaskForge user logged out
    ↓
authenticate with GitHub
    ↓
resolve existing association
    ↓
create TaskForge session
```

```mermaid
flowchart TD
    START[GitHub interaction]

    START --> TYPE{Flow}

    TYPE -->|Association| LINK[Authenticated TaskForge user]
    LINK --> GH1[GitHub authorization]
    GH1 --> STORE[Store association]

    TYPE -->|Login| GH2[GitHub authentication]
    GH2 --> LOOKUP[Find existing association]
    LOOKUP --> SESSION[Create TaskForge session]
```

This distinction is essential to prevent:

```text
login GitHub
```

from accidentally becoming:

```text
signup GitHub.
```

---

# 12.26 Describe behavior for unknown identity

The design specifies:

```text
provider_subject
    ↓
ExternalIdentityRepository
```

If no match exists:

```text
authentication rejected
```

and especially:

```text
NO INSERT INTO users.
```

We find the contract again:

```text
Unknown GitHub identity
    ↓
reject.
```

Therefore, the code must be built around this rule, not around an implicit assumption of creation.

---

# 12.27 Describe behavior for disabled accounts

An external identity can perfectly match:

```text
user.status = DISABLED.
```

Therefore, identity resolution alone is insufficient.

We must still apply:

```text
la règle métier TaskForge.
```

The flow becomes:

```mermaid
flowchart LR
    A[GitHub identity]
    --> B[Resolve local user]
    --> C{User active?}

    C -->|No| D[Reject]
    C -->|Yes| E[Create session]
```

This preserves an existing rule:

```text
Disabled Account Authentication.
```

---

# 12.28 `tasks.md`

We now have:

```text
Proposal
    ↓
Specs
    ↓
Design
```

We can produce:

```text
tasks.md.
```

This artifact represents the implementation checklist for the change. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

For example:

```markdown
# Tasks

## 1. Persistence

- [ ] 1.1 Create `external_identities` table
- [ ] 1.2 Add uniqueness constraints
- [ ] 1.3 Implement ExternalIdentity model
- [ ] 1.4 Implement ExternalIdentityRepository

## 2. GitHub Integration

- [ ] 2.1 Add GitHub OAuth configuration
- [ ] 2.2 Implement authorization flow
- [ ] 2.3 Implement callback validation
- [ ] 2.4 Resolve authenticated GitHub identity

## 3. Account Association

- [ ] 3.1 Add association endpoint
- [ ] 3.2 Require authenticated active TaskForge user
- [ ] 3.3 Prevent association already owned by another user
- [ ] 3.4 Prevent second GitHub identity for same user

## 4. Authentication

- [ ] 4.1 Resolve GitHub identity to local user
- [ ] 4.2 Reject unknown GitHub identities
- [ ] 4.3 Reject disabled users
- [ ] 4.4 Create session using SessionService

## 5. Tests

- [ ] 5.1 Test successful association
- [ ] 5.2 Test identity already associated
- [ ] 5.3 Test successful GitHub login
- [ ] 5.4 Test unknown identity rejection
- [ ] 5.5 Test disabled user rejection
- [ ] 5.6 Test invalid callback rejection

## 6. Documentation

- [ ] 6.1 Update authentication documentation
```

---

# 12.29 Verify traceability before coding

At this stage, each Requirement should have at least one corresponding entry in `tasks.md`.

We can build a simple matrix:

| Requirement | Main tasks |
| --- | --- |
| GitHub Authentication | 2.1–2.4, 4.1–4.4 |
| Unknown identity rejection | 4.1, 4.2, 5.4 |
| Disabled account rejection | 4.3, 5.5 |
| Callback validation | 2.2, 2.3, 5.6 |
| Identity Association | 3.1–3.4 |
| Identity uniqueness | 1.2, 3.3, 5.2 |

A line without a corresponding task may indicate:

```text
un oubli d'implémentation.
```

An important task without a corresponding Requirement or design may indicate:

```text
du scope implicite.
```

---

# 12.30 Full review before `/opsx:apply`

We can now review:

```text
proposal.md
```

Question:

```text
Sommes-nous toujours en train
de résoudre le bon problème ?
```

Then:

```text
specs/
```

Question:

```text
Le comportement attendu
est-il correctement défini ?
```

Then:

```text
design.md
```

Question:

```text
L'architecture respecte-t-elle
les specs et l'existant ?
```

Then:

```text
tasks.md
```

Question:

```text
Le travail paraît-il complet ?
```

This review is one of the moments where OpenSpec provides the most value: a bad assumption can be corrected while it's still just a written decision rather than an implementation scattered across multiple files.

---

# 12.31 An error discovered during review

Suppose a reviewer notices:

```text
Un utilisateur qui associe GitHub
pourrait ensuite changer
son adresse email TaskForge.

L'association doit-elle rester valide ?
```

Our spec relies on:

```text
l'identité GitHub
```

and not:

```text
l'email.
```

The answer is:

```text
oui.
```

The design using:

```text
provider_subject
```

is therefore consistent.

This simple question validates an important decision before implementation.

---

# 12.32 Second error discovered

Another reviewer asks:

```text
Que se passe-t-il si deux utilisateurs
tentent simultanément d'associer
la même identité GitHub ?
```

Our Requirement states:

```text
une identité GitHub
ne peut appartenir qu'à un utilisateur.
```

But the design previously only imposed this rule in the application service.

We improve the design:

```text
UNIQUE(provider, provider_subject)
```

at the database level.

We also add:

```markdown
- [ ] 1.2 Add uniqueness constraint on
  `(provider, provider_subject)`
```

We have just detected:

```text
un problème de concurrence
```

before it appears in production.

---

# 12.33 Artifacts can evolve

This design change does not require deleting the change and starting over.

OpenSpec artifacts are living Markdown files: they can be edited directly or with the help of the agent, even after implementation has begun. The workflow is intentionally fluid. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md "OpenSpec/docs/editing-changes.md at main · Fission-AI/OpenSpec · GitHub"))

We have:

```text
Review
    ↓
nouvelle information
    ↓
modifier design/tasks
    ↓
continuer.
```

---

# 12.34 Starting implementation

We can now run:

```text
/opsx:apply add-github-auth
```

`/opsx:apply` works from the change artifacts, implements tasks, and updates their status. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md "OpenSpec/docs/commands.md at main · Fission-AI/OpenSpec · GitHub"))

Conceptually:

```mermaid
graph TD
    A[/opsx:apply]

    P[Proposal] --> A
    S[Specs] --> A
    D[Design] --> A
    T[Tasks] --> A

    A --> M[Migration]
    A --> C[Code]
    A --> TEST[Tests]
```

---

# 12.35 First implementation: the model

Conceptually, we create:

```python
class ExternalIdentity:
    id: UUID
    user_id: UUID
    provider: str
    provider_subject: str
```

The database enforces:

```text
UNIQUE(provider, provider_subject)
```

and for the current scope:

```text
UNIQUE(user_id, provider)
```

Thus:

```text
une identité GitHub
→ un seul utilisateur
```

and:

```text
un utilisateur
→ au plus une identité GitHub.
```

These constraints directly correspond to the scenarios defined in the spec.

---

# 12.36 The repository

We can introduce a conceptual interface:

```python
class ExternalIdentityRepository:

    def find_user_by_identity(
        self,
        provider: str,
        provider_subject: str,
    ):
        ...

    def associate(
        self,
        user_id,
        provider: str,
        provider_subject: str,
    ):
        ...
```

The internal design remains free as long as it respects:

```text
les Requirements
+
les décisions architecturales validées.
```

---

# 12.37 The authentication service

A conceptual implementation could be:

```python
def authenticate_external_identity(
    provider: str,
    provider_subject: str,
):
    user = external_identity_repository.find_user_by_identity(
        provider=provider,
        provider_subject=provider_subject,
    )

    if user is None:
        raise AuthenticationRejected()

    if not user.is_active:
        raise AuthenticationRejected()

    return session_service.create_session(user)
```

We directly find:

```text
Unknown identity
    ↓
reject

Disabled user
    ↓
reject

Active associated user
    ↓
session.
```

The code can be mentally compared to the spec.

---

# 12.38 The association

The association service can conceptually do:

```python
def associate_github_identity(
    current_user,
    github_subject: str,
):
    ensure_user_is_active(current_user)

    ensure_identity_is_available(
        provider="github",
        provider_subject=github_subject,
    )

    ensure_user_has_no_identity(
        user=current_user,
        provider="github",
    )

    external_identity_repository.associate(
        user_id=current_user.id,
        provider="github",
        provider_subject=github_subject,
    )
```

Once again:

```text
les noms de fonctions
```

are not the spec.

They represent only one possible implementation of the contract.

---

# 12.39 Tests from Scenarios

We can now translate scenarios into tests.

### Successful login

```python
def test_linked_active_user_can_login_with_github():
    ...
```

### Unknown identity

```python
def test_unknown_github_identity_is_rejected():
    ...
```

### Disabled account

```python
def test_disabled_user_cannot_login_with_github():
    ...
```

### Successful association

```python
def test_user_can_associate_available_github_identity():
    ...
```

### Identity already used

```python
def test_github_identity_cannot_be_shared_between_users():
    ...
```

### Invalid callback

```python
def test_invalid_github_callback_is_rejected():
    ...
```

We find:

```mermaid
graph LR
    R[Requirement]
    --> S[Scenario]
    --> T[Test]
    --> C[Code]
```

---

# 12.40 The unknown identity test is particularly important

The scenario:

```text
Unknown GitHub identity
```

captures one of the most important business decisions.

The test must verify, among other things:

```text
authentication rejected
```

but also:

```text
aucun nouvel utilisateur créé.
```

Conceptually:

```python
def test_unknown_github_identity_does_not_create_account():
    before = user_repository.count()

    result = authenticate_github(
        github_subject="unknown-github-user"
    )

    assert result.is_rejected()
    assert user_repository.count() == before
```

This verification protects against an accidental evolution toward:

```text
social signup automatique.
```

---

# 12.41 Updating `tasks.md`

As implementation progresses:

```markdown
## 1. Persistence

- [x] 1.1 Create `external_identities` table
- [x] 1.2 Add uniqueness constraints
- [x] 1.3 Implement ExternalIdentity model
- [x] 1.4 Implement ExternalIdentityRepository

## 2. GitHub Integration

- [x] 2.1 Add GitHub OAuth configuration
- [x] 2.2 Implement authorization flow
- [x] 2.3 Implement callback validation
- [x] 2.4 Resolve authenticated GitHub identity
```

Then:

```markdown
## 3. Account Association

- [x] 3.1 Add association endpoint
- [x] 3.2 Require authenticated active TaskForge user
- [x] 3.3 Prevent association already owned by another user
- [x] 3.4 Prevent second GitHub identity for same user
```

And finally:

```markdown
## 4. Authentication

- [x] 4.1 Resolve GitHub identity to local user
- [x] 4.2 Reject unknown GitHub identities
- [x] 4.3 Reject disabled users
- [x] 4.4 Create session using SessionService
```

Progress no longer depends solely on:

```text
de la mémoire de la session IA.
```

It exists in the repository.

---

# 12.42 A discovery during implementation

Suppose now that the agent discovers:

```text
SessionService.create_session()
```

currently accepts only:

```text
PasswordAuthenticatedUser
```

and not a generic user.

We have two options.

### Option A

Create:

```text
GitHubSessionService
```

### Option B

Refactor `SessionService` to accept:

```text
un utilisateur authentifié
indépendamment du mécanisme.
```

The initial design stated:

```text
réutiliser SessionService.
```

Therefore, Option B is much more consistent with the design.

---

# 12.43 Refactoring without behavior change

We can refactor:

```text
SessionService
```

without modifying existing Requirements.

Before:

```text
PasswordAuthService
    ↓
SessionService
```

After:

```mermaid
graph TD
    P[Password Authentication]
    G[GitHub Authentication]

    P --> S[SessionService]
    G --> S
```

Session behaviors remain identical.

We therefore do not need to invent:

```text
un nouveau Requirement
```

for this purely internal refactoring.

---

# 12.44 A discovery that actually affects the spec

Now suppose the product manager makes the following decision during implementation.

```text
Finalement,
un utilisateur doit pouvoir
dissocier GitHub.
```

This constitutes:

```text
un nouveau comportement.
```

We must not simply add:

```text
DELETE /github-link
```

to the code.

We must first modify the change.

For example:

```markdown
### Requirement: GitHub Identity Dissociation

The system SHALL allow
an authenticated active TaskForge user
to remove the GitHub identity
associated with their account.

#### Scenario: Successful dissociation

- GIVEN an authenticated active TaskForge user
- AND a GitHub identity associated with that user
- WHEN the user requests GitHub identity dissociation
- THEN the GitHub identity SHALL no longer
  be associated with the TaskForge account
```

Then:

```text
design
+
tasks
+
code.
```

OpenSpec artifacts can be revised at any time; the agent then works from their current state. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md "OpenSpec/docs/editing-changes.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.45 Watch out for Scope Creep

But before adding this Requirement, we must ask:

```text
Cette dissociation
fait-elle réellement partie
du même objectif ?
```

In our case:

```text
GitHub identity lifecycle
```

is directly related to GitHub integration.

We can reasonably integrate it.

On the other hand, if during implementation we discover:

```text
Il faudrait également
ajouter Google OAuth.
```

this likely corresponds to:

```text
un nouveau change.
```

We maintain:

```text
add-github-auth
```

as a cohesive unit.

---

# 12.46 Implementation is complete

Now suppose:

```text
migration
code
tests
documentation
```

are complete.

`tasks.md` contains:

```text
[x] toutes les tâches.
```

There remains a question:

```text
Le code implémente-t-il réellement
ce que nous avions décidé ?
```

This is the role of verification.

---

# 12.47 `/opsx:verify`

If the corresponding workflow is installed, we can run:

```text
/opsx:verify add-github-auth
```

`verify` is an additional workflow that compares the implementation against artifacts before archiving; OpenSpec documentation presents it as a completeness check, requirement compliance check, and design consistency check. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md "OpenSpec/docs/workflows.md at main · Fission-AI/OpenSpec · GitHub"))

We look for:

```text
Completeness
+
Correctness
+
Coherence.
```

---

# 12.48 Completeness verification

We examine:

```text
tasks.md
```

Result:

```text
✓ Migration créée
✓ Repository implémenté
✓ Association implémentée
✓ Login GitHub implémenté
✓ Error cases implémentés
✓ Tests ajoutés
✓ Documentation mise à jour
```

But completeness is not limited to checkboxes.

We also verify:

```text
chaque Requirement
    ↓
possède une implémentation correspondante.
```

---

# 12.49 Requirement verification

### GitHub Authentication

Question:

```text
Un utilisateur actif
avec identité liée
peut-il se connecter ?
```

Result:

```text
✓
```

### Unknown GitHub identity

```text
L'authentification est-elle rejetée ?
```

```text
✓
```

```text
Un compte est-il créé ?
```

```text
✓ aucun compte créé
```

### Disabled TaskForge account

```text
La session est-elle refusée ?
```

```text
✓
```

### Identity Association

```text
Un utilisateur connecté
peut-il associer GitHub ?
```

```text
✓
```

### Identity uniqueness

```text
Deux utilisateurs peuvent-ils
partager la même identité ?
```

```text
✓ impossible
```

---

# 12.50 Also verify non-goals

Verification must also look for features that the agent **should not have added**.

We verify:

```text
Pas de création automatique de compte.
```

```text
✓
```

```text
Pas de suppression de password login.
```

```text
✓
```

```text
Pas de synchronisation de profil GitHub.
```

```text
✓
```

```text
Pas de stockage durable
des credentials GitHub.
```

```text
✓
```

Non-goals therefore also serve as protection against scope creep.

---

# 12.51 Verify the design

We then compare:

```text
design.md
```

and:

```text
code.
```

The design stated:

```text
ExternalIdentity table
```

The code contains:

```text
external_identities
```

```text
✓
```

The design stated:

```text
Reuse SessionService
```

The code:

```text
GitHub auth → SessionService
```

```text
✓
```

The design stated:

```text
Do not persist GitHub credentials
```

The code:

```text
aucune colonne access_token
```

```text
✓
```

---

# 12.52 A divergence detected

However, suppose `verify` or the reviewer discovers:

```text
Le code stocke également
github_login
dans external_identities.
```

But this data:

```text
n'était ni dans le design
ni nécessaire aux Requirements.
```

We must ask:

```text
Pourquoi ?
```

Three possibilities:

```text
nécessaire → mettre à jour le design ;

inutile → supprimer du code ;

nouveau besoin → mettre à jour specs/design.
```

The divergence is therefore not automatically:

```text
un bug.
```

But it must be:

```text
comprise.
```

---

# 12.53 Green tests still aren't enough

Imagine all tests pass, but:

```text
unknown GitHub identity
```

silently creates an account.

The tests simply missed this case.

We would have:

```text
pytest
    ↓
100 % PASS
```

but:

```text
Spec
    ↓
VIOLATED.
```

This is exactly why we compare:

```text
tests
+
code
+
specs.
```

---

# 12.54 Scenario → Test relationship

We can establish the final matrix:

|Scenario OpenSpec|Test|
|---|---|
|Successful GitHub authentication|`test_linked_active_user_can_login_with_github`|
|Unknown GitHub identity|`test_unknown_github_identity_is_rejected`|
|No automatic account creation|`test_unknown_identity_does_not_create_account`|
|Disabled TaskForge account|`test_disabled_user_cannot_login_with_github`|
|Invalid callback|`test_invalid_github_callback_is_rejected`|
|Successful association|`test_user_can_associate_github_identity`|
|Identity already associated|`test_github_identity_cannot_be_shared`|
|Second GitHub identity|`test_user_cannot_link_second_github_identity`|

We now have strong traceability:

```text
Requirement
    ↓
Scenario
    ↓
Test
    ↓
Code.
```

---

# 12.55 Prepare the Pull Request

The change can now be submitted for Git review.

The Pull Request contains:

```text
openspec/changes/add-github-auth/
```

as well as:

```text
migration
code
tests
documentation.
```

The reviewer can follow:

```text
1. proposal.md
2. Delta Specs
3. design.md
4. tasks.md
5. code
6. tests
```

rather than starting directly with:

```text
42 fichiers modifiés.
```

---

# 12.56 Example Pull Request Summary

We can produce:

```markdown
## Goal

Add GitHub as an alternative authentication method
for existing TaskForge accounts.

## Behavioral changes

- users may associate one GitHub identity;
- associated GitHub identities may authenticate;
- unknown identities are rejected;
- disabled accounts remain unable to authenticate;
- password authentication is unchanged.

## Technical approach

- dedicated external identity table;
- existing SessionService reused;
- GitHub credentials not persisted.

## Verification

- all OpenSpec tasks complete;
- authentication tests passing;
- association tests passing;
- requirements reviewed against implementation.
```

This summary is useful but does not replace:

```text
les artefacts
+
le diff.
```

---

# 12.57 Before Archiving: Project State

Before archiving:

```text
openspec/specs/authentication/spec.md
```

does not yet necessarily contain:

```text
GitHub Authentication.
```

The proposed behavior is found in:

```text
openspec/changes/add-github-auth/specs/
```

We have:

```text
CURRENT STATE
    ↓
openspec/specs/

PROPOSED + IMPLEMENTED CHANGE
    ↓
openspec/changes/add-github-auth/
```

---

# 12.58 Archive the Change

We can now use:

```text
/opsx:archive add-github-auth
```

The archive command controls the state of artifacts and tasks, may propose to synchronize Delta Specs, then moves the change into a dated archive folder while preserving its artifacts. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md "OpenSpec/docs/commands.md at main · Fission-AI/OpenSpec · GitHub"))

Conceptually:

```mermaid
flowchart LR
    A[Active Change]
    --> B[Archive]

    B --> C[Apply Delta Specs]
    C --> D[Updated Main Specs]

    B --> E[Move Change]
    E --> F[Archive History]
```

---

# 12.59 Applying Delta Specs

Before:

```text
Authentication
├── Password Authentication
├── Disabled Account Authentication
└── Application Session
```

Delta:

```text
ADDED
├── GitHub Authentication
└── GitHub Authorization Request Validation
```

After:

```text
Authentication
├── Password Authentication
├── GitHub Authentication
├── GitHub Authorization Request Validation
├── Disabled Account Authentication
└── Application Session
```

Similarly, `users` gains:

```text
GitHub Identity Association.
```

When archiving, the added Requirements are integrated into the main specs and the change folder is preserved in the archive. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md "OpenSpec/docs/getting-started.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.60 New Source of Truth

We can now have:

```text
openspec/specs/
├── authentication/
│   └── spec.md
└── users/
    └── spec.md
```

The capability `authentication` now describes:

```text
password authentication
+
GitHub authentication
+
disabled accounts
+
sessions.
```

GitHub is no longer:

```text
une fonctionnalité proposée.
```

It has become:

```text
une partie du comportement accepté
de TaskForge.
```

---

# 12.61 The Archived Change

We obtain in parallel:

```text
openspec/changes/archive/
└── 2026-08-13-add-github-auth/
    ├── proposal.md
    ├── design.md
    ├── tasks.md
    └── specs/
        ├── authentication/
        │   └── spec.md
        └── users/
            └── spec.md
```

The application now responds to:

```text
Comment fonctionne GitHub Authentication ?
```

via:

```text
openspec/specs/.
```

and to:

```text
Pourquoi l'avons-nous conçue ainsi ?
```

via:

```text
l'archive.
```

---

# 12.62 State and History

We now have a fundamental distinction.

```text
openspec/specs/
    ↓
STATE
```

```text
changes/archive/
    ↓
HISTORY.
```

```mermaid
graph TD
    CURRENT[Current Specs]
    --> NOW[What TaskForge must do now]

    ARCHIVE[Archived Change]
    --> WHY[Why GitHub authentication was added]
    ARCHIVE --> HOW[Why this design was selected]
```

---

# 12.63 A New Change Six Months Later

A few months later, the need becomes:

```text
Autoriser deux comptes GitHub
par utilisateur TaskForge.
```

We no longer need to:

```text
réanalyser toute l'authentification
depuis zéro.
```

We can read:

```text
openspec/specs/users/spec.md
```

and find:

```text
one GitHub identity.
```

The new change becomes:

```text
allow-multiple-github-identities.
```

Its Delta Spec can use:

```text
MODIFIED
GitHub Identity Association.
```

The previous work thus becomes a durable foundation for the next evolution.

---

# 12.64 Successive Evolution of the Spec

We can represent:

```mermaid
graph LR
    S0[Password only]
    -->|add-github-auth| S1[Password + GitHub]
    -->|allow-multiple-identities| S2[Multiple GitHub identities]
    -->|add-google-auth| S3[Multiple providers]
```

Each change represents:

```text
une transformation explicite
de la source de vérité.
```

---

# 12.65 What We Would Have Obtained with Prompt-Driven Development

Let's compare now.

### Prompt-only Approach

```text
Prompt:
"Ajoute GitHub OAuth."
```

Then:

```text
Agent
    ↓
code
```

We would have potentially:

```text
des décisions implicites
une architecture choisie par l'agent
des tests dépendant de ses hypothèses
peu de trace de l'intention.
```

---

# 12.66 What We Have Obtained with OpenSpec

We have produced:

```text
proposal.md
```

which responds to:

```text
Pourquoi ?
Quel scope ?
```

We have produced:

```text
Delta Specs
```

which respond to:

```text
Quel comportement change ?
```

We have produced:

```text
design.md
```

which responds to:

```text
Comment allons-nous le réaliser ?
```

We have produced:

```text
tasks.md
```

which responds to:

```text
Quel travail reste à effectuer ?
```

Then:

```text
code
tests
archive.
```

---

# 12.67 The Complete Cycle

We can now represent the entire case study:

```mermaid
flowchart TD
    NEED["Besoin<br/>Ajouter GitHub OAuth"]

    NEED --> EXPLORE["/opsx:explore"]

    EXPLORE --> OBS["Comprendre<br/>auth, users, sessions"]

    OBS --> DECIDE["Décisions métier"]

    DECIDE --> PROPOSE["/opsx:propose<br/>add-github-auth"]

    PROPOSE --> P[proposal.md]
    PROPOSE --> S[Delta Specs]
    PROPOSE --> D[design.md]
    PROPOSE --> T[tasks.md]

    P --> REVIEW[Review]
    S --> REVIEW
    D --> REVIEW
    T --> REVIEW

    REVIEW -->|Corrections| P
    REVIEW -->|Corrections| S
    REVIEW -->|Corrections| D

    REVIEW --> APPLY["/opsx:apply"]

    APPLY --> CODE[Implementation]
    APPLY --> TEST[Tests]

    CODE --> DISCOVERY{Nouvelle information ?}

    DISCOVERY -->|Oui| REVIEW
    DISCOVERY -->|Non| VERIFY["/opsx:verify"]

    TEST --> VERIFY

    VERIFY -->|Mismatch| APPLY
    VERIFY -->|OK| ARCHIVE["/opsx:archive"]

    ARCHIVE --> CURRENT["openspec/specs/<br/>updated"]
    ARCHIVE --> HISTORY["changes/archive/<br/>historical record"]
```

The OpenSpec workflow is intentionally iterative: artifacts can be refined as implementation reveals new information, rather than being considered as locked phases. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md "OpenSpec/docs/workflows.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.68 Different levels of truth

This case study also helps identify multiple levels.

### Intent

```text
proposal.md
```

### Behavioral Contract

```text
specs/
```

### Technical Decisions

```text
design.md
```

### Plan

```text
tasks.md
```

### Technical Reality

```text
code.
```

### Executable Verification

```text
tests.
```

### Official State After Change

```text
openspec/specs/.
```

### History

```text
changes/archive/.
```

---

# 12.69 The traceability chain

We can follow a complete decision.

Requirement:

```text
Les comptes désactivés
ne doivent pas pouvoir utiliser GitHub.
```

↓

Requirement:

```text
Disabled TaskForge account.
```

↓

Scenario:

```text
GitHub succeeds
+
local account disabled
→ authentication rejected.
```

↓

Task:

```text
4.3 Reject disabled users.
```

↓

Code:

```text
if not user.is_active:
    reject
```

↓

Test:

```text
test_disabled_user_cannot_login_with_github
```

We have:

```mermaid
graph LR
    B[Business Rule]
    --> R[Requirement]
    --> S[Scenario]
    --> T[Task]
    --> C[Code]
    --> TEST[Test]
```

---

# 12.70 The reverse chain is also possible

During future maintenance, a developer might find:

```python
if not user.is_active:
    raise AuthenticationRejected()
```

They might ask:

```text
Pourquoi ?
```

Then find:

```text
test_disabled_user_cannot_login_with_github
```

then:

```text
Disabled TaskForge account Scenario
```

then:

```text
GitHub Authentication Requirement
```

and finally:

```text
proposal.md.
```

We therefore obtain:

```text
Code
    ↓
raison technique
    ↓
raison comportementale
    ↓
raison métier.
```

---

# 12.71 What the agent decided alone

In our workflow, we can leave the agent to make decisions such as:

```text
nom d'une variable
organisation locale d'une fonction
factorisation de code
noms de tests
petites abstractions.
```

These elements do not affect:

```text
le contrat
```

nor:

```text
l'architecture importante.
```

---

# 12.72 What the agent should not have decided alone

On the other hand:

```text
Créer automatiquement
un compte GitHub inconnu ?
```

```text
Supprimer password login ?
```

```text
Autoriser plusieurs identités ?
```

```text
Permettre à un compte désactivé
de se connecter ?
```

are functional decisions.

They belong to:

```text
aux Requirements
+
à la validation humaine.
```

---

# 12.73 The specific interest of Brownfield

This case study also shows why OpenSpec is interesting on an existing project.

We did not document:

```text
tout TaskForge.
```

We documented:

```text
la tranche nécessaire
à add-github-auth.
```

And this slice is now available for:

```text
les futurs développeurs
+
les futurs agents.
```

We have therefore capitalized on:

```text
le coût d'exploration.
```

---

# 12.74 What we intentionally did not specify

We did not write Requirements for:

```text
le nom des classes
```

```text
SQLAlchemy
```

```text
le nombre de fichiers
```

```text
les méthodes Repository
```

```text
la structure exacte des modules.
```

These decisions can evolve without modifying:

```text
le comportement utilisateur.
```

The OpenSpec convention is precisely to separate the behavioral contract from internal implementation choices. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/openspec-conventions/spec.md "OpenSpec/openspec/specs/openspec-conventions/spec.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.75 Example: future refactoring

Suppose in two years we replace:

```text
ExternalIdentityRepository
```

with:

```text
IdentityStore
```

and SQLAlchemy with another technology.

As long as:

```text
un utilisateur associé peut se connecter
```

and:

```text
une identité inconnue est rejetée
```

the GitHub Requirements can remain unchanged.

We obtain:

```text
Stable Specs
    ↓
Changing Implementations.
```

---

# 12.76 Example: true functional change

On the other hand, if we decide:

```text
Une identité GitHub inconnue
doit maintenant créer automatiquement
un compte TaskForge.
```

then:

```text
le comportement change.
```

We will need to modify:

```text
GitHub Authentication Requirement
```

and likely add:

```text
GitHub Registration
```

in a new change.

We have:

```text
Implementation change
    ≠
automatically spec change

Behavior change
    =
spec change.
```

---

# 12.77 Case study checklist

Before considering the change complete:

```text
[✓] Besoin identifié

[✓] Projet exploré

[✓] Comportement existant compris

[✓] Décisions métier explicites

[✓] Scope défini

[✓] Non-goals définis

[✓] Proposal relu

[✓] Delta Specs relues

[✓] Scenarios importants présents

[✓] Design relu

[✓] Tasks complètes

[✓] Implémentation conforme

[✓] Tests présents

[✓] Comportements négatifs testés

[✓] Non-goals respectés

[✓] Specs et code cohérents

[✓] Change archivé

[✓] Main specs mises à jour
```

---

# 12.78 The errors we avoided

This method has notably prevented:

```text
Social signup involontaire
```

thanks to:

```text
Unknown identity → reject.
```

It has prevented:

```text
une seconde gestion de session
```

thanks to the design:

```text
Reuse SessionService.
```

It has prevented:

```text
une identité partagée
entre deux comptes
```

thanks to the Requirement and the uniqueness constraint.

It has prevented:

```text
le contournement
de la désactivation de compte
```

thanks to the scenario:

```text
Disabled user → reject.
```

---

# 12.79 Some errors were detected before code

For example:

```text
Doit-on auto-créer les comptes ?
```

was resolved at the level:

```text
Spec.
```

The concurrent uniqueness constraint was identified at the level:

```text
Design.
```

The `SessionService` interface problem was discovered at the level:

```text
Implementation.
```

Each level therefore allowed detecting a different category of problem.

```mermaid
graph TD
    S[Spec Review]
    --> S1[Erreur fonctionnelle]

    D[Design Review]
    --> D1[Erreur architecturale]

    I[Implementation]
    --> I1[Contrainte technique]

    V[Verify]
    --> V1[Divergence finale]
```

# 12.80 OpenSpec does not remove learning during code

This case study should not give the impression:

```text
Tout est parfaitement connu
avant /opsx:apply.
```

This is generally not true.

The actual workflow is rather:

```text
Comprendre
    ↓
faire une bonne première proposition
    ↓
implémenter
    ↓
apprendre
    ↓
mettre à jour
    ↓
continuer.
```

Artifacts are intentionally editable, and the OPSX workflow is designed as a fluid set of actions rather than a locked sequence of phases. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md "OpenSpec/docs/workflows.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 12.81 The true role of the spec

The spec therefore does not serve to predict:

```text
chaque détail technique futur.
```

Instead, it serves to maintain stability:

```text
la définition de ce qui sera considéré
comme une solution correcte.
```

In our case:

```text
GitHub lié + user actif
    ↓
login possible

GitHub inconnu
    ↓
login impossible

user désactivé
    ↓
login impossible

association déjà utilisée
    ↓
association impossible.
```

Even as the internal architecture evolves, these rules remain comprehensible.

---

# 12.82 Case study summary

We started from:

```text
"Ajoute GitHub OAuth."
```

We first explored:

```text
le système d'authentification existant.
```

Then decided:

```text
GitHub est un moyen de login supplémentaire.

Pas de création automatique.

Association préalable obligatoire.

Compte désactivé rejeté.

Session existante réutilisée.
```

Then created:

```text
proposal.md
```

Then:

```text
Delta Specs.
```

Then:

```text
design.md.
```

Then:

```text
tasks.md.
```

Then:

```text
code
+
tests.
```

Then verified:

```text
Spec
≈
Design
≈
Tasks
≈
Code
≈
Tests.
```

Finally:

```text
archive
```

transformed the proposed change into:

```text
nouvelle source de vérité.
```

---

# 12.83 The complete model

```text
BESOIN
    ↓
"Ajouter GitHub OAuth"

EXPLORE
    ↓
Comprendre l'existant

DECISIONS
    ↓
Déterminer le comportement voulu

PROPOSAL
    ↓
Pourquoi + Scope

DELTA SPECS
    ↓
Quel comportement change ?

DESIGN
    ↓
Comment allons-nous le réaliser ?

TASKS
    ↓
Quel travail effectuer ?

APPLY
    ↓
Code + Tests

VERIFY
    ↓
Est-ce conforme ?

ARCHIVE
    ↓
Actualiser la source de vérité

HISTORY
    ↓
Conserver pourquoi et comment
```

---

# Conclusion

This case study allows us to view OpenSpec not as:

```text
un format Markdown supplémentaire
```

but as:

```text
une chaîne de transformation
entre une intention humaine
et une évolution contrôlée du logiciel.
```

We can summarize this chain as:

```mermaid
graph LR
    H[Human Intent]
    --> P[Proposal]
    --> S[Specs]
    --> D[Design]
    --> T[Tasks]
    --> C[Code]
    --> V[Verification]
    --> A[Archive]
    --> N[New System State]
```

OpenSpec assigns a distinct role to each element:

```text
Proposal
    ↓
Pourquoi ?

Specs
    ↓
Quoi ?

Design
    ↓
Comment ?

Tasks
    ↓
Quel travail ?

Code
    ↓
Réalisation

Tests
    ↓
Vérification exécutable

Archive
    ↓
Évolution de la vérité.
```

The main benefit becomes apparent when we compare:

```text
"Ajoute GitHub OAuth."
```

to the actual amount of decisions required to achieve a correct feature.

A single-line prompt actually concealed:

```text
des règles métier
des contraintes de sécurité
des choix d'architecture
des cas d'erreur
des migrations
des tests
des décisions de scope.
```

Spec-Driven Development precisely aims to make these decisions:

```text
explicites
+
reviewables
+
versionnées
+
partageables
```

**before they are scattered throughout the code**.

The next chapter will examine the **anti-patterns of Spec-Driven Development and OpenSpec**: Specification After Coding, Vague Requirements, Implementation-Driven Specs, Over-Specification, Spec Rot, Giant Changes, Cargo Cult OpenSpec, excessive trust in AI-generated specs, and divergence between contract and implementation.

---

# 13. Anti-patterns of Spec-Driven Development and OpenSpec

Spec-Driven Development aims to make explicit:

```text
les intentions
+
les comportements attendus
+
les décisions
+
le travail à réaliser
```

before this information becomes scattered in:

```text
le code
les tests
les conversations
les tickets
la mémoire des développeurs
la mémoire des agents IA.
```

However, using a specification tool does not automatically guarantee good Spec-Driven Development.

It is entirely possible to produce:

```text
proposal.md
spec.md
design.md
tasks.md
```

while still maintaining exactly the same problems as development driven solely by prompts.

OpenSpec emphasizes several principles that help avoid this drift: keeping specs lightweight, increasing rigor only when justified by risk, describing behavior rather than implementation details, working with deltas on existing artifacts, and allowing artifacts to evolve as new information emerges. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

The anti-patterns presented in this chapter are partly **pedagogical names** used in this course. They derive from the problems these principles aim to specifically avoid.

```mermaid
graph TD
    S[Spec-Driven Development]

    S --> G[Good Practices]
    S --> A[Anti-patterns]

    G --> G1[Clarity]
    G --> G2[Traceability]
    G --> G3[Review]
    G --> G4[Iteration]

    A --> A1[Ceremony without value]
    A --> A2[False precision]
    A --> A3[Drift]
    A --> A4[Hidden decisions]
```

---

## 13.1 What is an anti-pattern?

An anti-pattern is a practice that initially seems reasonable but regularly produces negative consequences.

It is therefore not simply:

```text
d’une erreur
```

but rather:

```text
d’une mauvaise manière récurrente
d’organiser ou résoudre un problème.
```

Consider:

```text
Écrire une spec après avoir terminé le code.
```

This may seem positive:

```text
"Au moins, nous avons une documentation."
```

But if the goal of Spec-Driven Development was to allow discussion and validation of behavior **before** the agent implements it, we have lost much of the benefit.

An anti-pattern can therefore have:

```text
une apparence correcte
+
un résultat local satisfaisant
+
des conséquences globales mauvaises.
```

---

# 13.2 Anti-pattern: Specification After Coding

Consider the following workflow:

```text
Prompt
    ↓
Agent
    ↓
Code
    ↓
Tests
    ↓
"Maintenant écris la spec."
```

We can call this:

```text
Specification After Coding
```

The spec is produced after implementation.

---

## The problem

The agent can simply transform:

```text
ce qu’il a codé
```

into:

```text
ce que le système est censé faire.
```

Suppose the initial need was:

```text
Un compte GitHub inconnu
doit être rejeté.
```

But the agent implemented:

```text
GitHub inconnu
    ↓
création automatique du compte.
```

If we then ask:

```text
"Écris la spec correspondant au code."
```

we risk getting:

```markdown
### Requirement: GitHub Registration

The system SHALL automatically create
a local account for an unknown GitHub identity.
```

We just transformed:

```text
une erreur d’implémentation
```

into:

```text
un Requirement officiel.
```

---

## Why is this dangerous?

The process becomes:

```mermaid
graph LR
    A[Implementation]
    --> B[Spec]

    B --> C[Spec legitimizes implementation]
```

whereas we wanted:

```mermaid
graph LR
    A[Intent]
    --> B[Spec]
    --> C[Implementation]
```

The causality is inverted.

---

## This isn't always useless

On a Brownfield project, rebuilding a baseline from existing code may be necessary.

But in this case, one should consider:

```text
Code
    ↓
Evidence
```

and not:

```text
Code
    ↓
Automatic Requirement.
```

OpenSpec specifically recommends, on existing projects, an incremental adoption focused on the parts we're about to modify rather than a blind reconstruction of the entire system. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 13.3 Anti-pattern: Vague Requirements

Consider:

```markdown
### Requirement: Good Authentication

The system SHALL provide secure authentication.
```

This sentence seems reasonable.

But it doesn't specify:

```text
qu’est-ce que "secure" ?

quels utilisateurs ?

quels mécanismes ?

quelles erreurs ?

quelles contraintes ?
```

The Requirement is hard to verify.

---

## Even vaguer example

```markdown
### Requirement: Fast Search

The system SHALL provide fast search.
```

Question:

```text
Fast = 10 ms ?
100 ms ?
1 seconde ?
5 secondes ?
```

Two developers could perfectly have different interpretations.

---

## A better formulation

If performance is truly contractual:

```markdown
### Requirement: Search Response Time

The system SHALL return search results
within 500 ms for 95% of requests
under the supported production workload.
```

The relevant precision is:

```text
observable
+
mesurable
+
testable.
```

OpenSpec structures specs around precise Requirements and Scenarios to make behavior observable rather than simply declarative. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

# 13.4 Anti-pattern: Implementation-Driven Specification

Consider:

```markdown
### Requirement: Authentication Service

The system SHALL use Redis
with a Python AuthService class
and a UserRepository implementation.
```

This Requirement essentially describes:

```text
HOW
```

rather than:

```text
WHAT.
```

OpenSpec explicitly requires that choices such as libraries, class structures, functions, or execution mechanisms be placed in `design.md` or `tasks.md`, rather than in behavioral Requirements. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/openspec-conventions/spec.md?utm_source=chatgpt.com "OpenSpec Conventions Specification"))

---

## Why is this problematic?

Suppose tomorrow we replace:

```text
Redis
```

with:

```text
PostgreSQL.
```

If the external behavior remains identical:

```text
la spec ne devrait pas changer.
```

But with our Requirement:

```text
Redis devient une obligation fonctionnelle.
```

We've created:

```text
un couplage artificiel
entre contrat et implémentation.
```

---

## Good separation

### Spec

```markdown
### Requirement: Session Expiration

The system SHALL expire
an inactive authenticated session
after 30 minutes.
```

### Design

```markdown
## Session Persistence

Sessions are stored in Redis
using the existing SessionRepository.
```

We have:

```text
WHAT
    ↓
Spec

HOW
    ↓
Design.
```

---

# 13.5 Anti-pattern: Pseudo-code Specification

A variant consists of writing:

```markdown
### Requirement: Login

1. Load UserRepository.
2. Call find_by_email().
3. Compare bcrypt password.
4. Call SessionService.create().
5. Store Redis key.
```

This document resembles more:

```text
un algorithme
```

than:

```text
une spécification comportementale.
```

The problem is that it imposes:

```text
l’ordre
les fonctions
les classes
les technologies
```

whereas the need could simply be:

```markdown
### Requirement: Password Authentication

The system SHALL authenticate
an active registered user
when valid credentials are provided.
```

The first format makes future refactorings unnecessarily difficult.

---

# 13.6 Anti-pattern: Over-Specification

The inverse problem of Vague Requirements is:

```text
tout spécifier.
```

Consider a feature:

```text
Ajouter une préférence de langue.
```

We could produce:

```text
1 proposal
4 specs
32 Requirements
76 Scenarios
18 diagrammes
25 pages de design
92 tasks
```

before modifying:

```text
3 fichiers.
```

We've probably created more process than value.

OpenSpec formalizes the principle of **Progressive Rigor**: stay lightweight by default and only increase detail level when risk or coordination complexity justifies it. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

## The economic problem

We're seeking:

```text
valeur de la précision
>
coût de production + maintenance.
```

If this ratio inverts:

```text
specification
    ↓
bureaucracy.
```

---

## Example

For:

```text
Ajouter un champ nickname optionnel.
```

a few Requirements and Scenarios may suffice.

It would be disproportionate to produce:

```text
une modélisation formelle
de toutes les transitions
du profil utilisateur.
```

---

# 13.7 Anti-pattern: False Precision

Over-specification can create another illusion:

```text
beaucoup de détails
=
beaucoup de certitude.
```

Consider:

```markdown
The operation SHALL complete in 273 ms.
```

Why:

```text
273 ?
```

If this value doesn't come from any real need, we've introduced:

```text
une précision arbitraire.
```

Good specification doesn't seek:

```text
la précision maximale.
```

It seeks:

```text
la précision nécessaire.
```

---

# 13.8 Anti-pattern: Full Spec Delta

We've seen that Delta Specs exist to describe:

```text
ce qui change.
```

OpenSpec emphasizes this principle, especially for Brownfield projects: a delta describes local evolution rather than repeating the entire spec. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

An anti-pattern is to do:

```text
cp openspec/specs/authentication/spec.md \
   openspec/changes/add-github-auth/specs/authentication/spec.md
```

then modify a few lines.

---

## Result

The change contains:

```text
30 Requirements existants
+
1 Requirement nouveau.
```

The reviewer must find:

```text
le changement réel
```

amidst:

```text
beaucoup de bruit.
```

---

## Good approach

```markdown
## ADDED Requirements

### Requirement: GitHub Authentication

...
```

We seek:

```text
minimum de duplication
+
maximum de signal.
```

---

# 13.9 Anti-pattern: Delta Inflation

A variant is to put in the delta:

```text
des Requirements qui n’ont pas réellement changé.
```

For example:

```text
ADDED GitHub Authentication

MODIFIED Password Authentication
MODIFIED Logout
MODIFIED Session Timeout
```

while:

```text
Password Authentication
Logout
Session Timeout
```

remain unchanged.

Why?

Because the agent simply:

```text
réécrit toute la capability.
```

Result:

```text
le scope fonctionnel paraît
plus grand qu’il ne l’est réellement.
```

The Delta Spec should stay focused on:

```text
Δ
```

and not on:

```text
State N+1 complet.
```

---

# 13.10 Anti-pattern: Giant Change

Consider a requirement:

```text
Ajouter GitHub OAuth.
```

During exploration, we discover:

```text
le module auth est ancien
le modèle User est imparfait
les logs sont incohérents
Redis pourrait être remplacé
Python pourrait être mis à jour
Google OAuth serait également utile.
```

We then transform:

```text
add-github-auth
```

into:

```text
rewrite-auth
+
new-user-model
+
replace-redis
+
upgrade-framework
+
github-oauth
+
google-oauth.
```

We have a:

```text
Giant Change.
```

---

## Why is this bad?

It becomes difficult to determine:

```text
quel Requirement justifie quel code ?
```

Review becomes complex.

Regression attribution becomes difficult.

Rollback becomes dangerous.

Git conflicts increase.

Verification becomes enormous.

---

## Good approach

```text
add-github-auth
```

stays focused on GitHub.

Secondary discoveries become:

```text
future changes
```

or:

```text
issues.
```

The proposal can explicitly contain:

```markdown
## Out of Scope

- authentication architecture rewrite;
- Google authentication;
- replacement of Redis;
- unrelated User refactoring.
```

---

# 13.11 Anti-pattern: Silent Scope Creep

A Giant Change can be obvious.

**Scope Creep** is more gradual.

We start with:

```text
A
```

then add:

```text
A + B
```

then:

```text
A + B + C
```

until we get:

```text
A + B + C + D + E + F.
```

Each addition seems locally reasonable.

But the change no longer matches the initial proposal.

---

## Detection signal

Regularly ask:

```text
Cette nouvelle tâche
est-elle nécessaire pour satisfaire
un Requirement actuel ?
```

If:

```text
non
```

ask:

```text
Doit-elle devenir un nouveau Requirement
du même changement ?

ou

un nouveau change ?
```

---

# 13.12 Anti-pattern: Spec Rot

**Spec Rot** occurs when:

```text
spec
```

and:

```text
réalité
```

gradually diverge.

Example:

```text
Mois 1

Spec:
timeout = 30 min

Code:
timeout = 30 min
```

Then:

```text
Mois 4

Code:
timeout = 20 min

Spec:
timeout = 30 min
```

Then:

```text
Mois 8

Code:
timeout = 15 min

Spec:
timeout = 30 min.
```

The spec is no longer:

```text
source of truth.
```

It has become:

```text
source of confusion.
```

OpenSpec treats main specs as the current system truth and allows change artifacts to be edited as learning progresses. Maintaining this consistency is part of the workflow model, not an optional documentation step. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

# 13.13 Why a bad spec is sometimes worse than no spec

Without spec:

```text
je sais que je dois inspecter le code.
```

With a false spec:

```text
je crois disposer d’une information fiable.
```

False confidence can therefore be more dangerous.

We can write:

```text
No documentation
    ↓
Known uncertainty

Wrong documentation
    ↓
Hidden uncertainty.
```

---

# 13.14 Anti-pattern: Artifact Drift

Even within a single change, multiple artifacts can diverge.

Consider:

### Proposal

```text
Password authentication remains unchanged.
```

### Spec

```text
REMOVED Password Authentication.
```

### Design

```text
Support both password and GitHub.
```

### Tasks

```text
Remove password endpoints.
```

We have:

```text
4 artefacts
4 intentions.
```

---

## The problem

The agent must choose:

```text
lequel croire ?
```

The SDD meant to reduce ambiguity has created more.

---

## Good practice

Each significant change should maintain a consistent chain:

```text
Proposal
    ↓
Specs
    ↓
Design
    ↓
Tasks
    ↓
Implementation.
```

The `update` command exists precisely to revise the artifacts of a change and maintain their consistency as decisions evolve. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md?utm_source=chatgpt.com "OpenSpec/docs/commands.md at main"))

---

# 13.15 Anti-pattern: Stale Design

A common variant concerns:

```text
design.md.
```

The design says:

```text
Use Redis.
```

During implementation:

```text
PostgreSQL
```

is ultimately chosen.

The code is correct.

Tests pass.

But `design.md` remains unchanged.

Six months later:

```text
Pourquoi utilisons-nous PostgreSQL
alors que le design dit Redis ?
```

OpenSpec explicitly allows modifying `design.md` even after implementation has begun; no phase lock is enforced. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "editing-changes.md - Fission-AI/OpenSpec"))

The correction is therefore not:

```text
ignorer le design obsolète.
```

It is:

```text
mettre à jour le design.
```

---

# 13.16 Anti-pattern: Spec as Prison

A misinterpretation of Spec-Driven Development consists of considering:

```text
spec approuvée
    ↓
IMMUTABLE FOREVER.
```

Then implementation reveals:

```text
une hypothèse fausse.
```

But the team responds:

```text
"Nous ne pouvons plus modifier la spec."
```

We have turned the spec into:

```text
prison.
```

---

## Why This Contradicts OpenSpec

Current documentation explicitly states that all artifacts of a change are Markdown files that can be edited at any time: no locked phase planning, no special mode to go back and modify a proposal or design. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "editing-changes.md - Fission-AI/OpenSpec"))

The proper cycle is:

```mermaid
graph TD
    S[Spec]
    --> I[Implementation]
    --> L[Learning]

    L --> U[Update artifacts]
    U --> I
```

---

# 13.17 Anti-pattern: Waterfall OpenSpec

A more general variant consists of transforming:

```text
proposal
specs
design
tasks
```

into strict phases:

```text
PHASE 1
proposal

PHASE 2
spec

PHASE 3
design

PHASE 4
tasks

PHASE 5
code

AUCUN RETOUR POSSIBLE.
```

We have recreated:

```text
Waterfall
```

with:

```text
des fichiers Markdown modernes.
```

OpenSpec instead aims for a fluid and iterative workflow, with artifacts that can be refined during work. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/editing-changes.md?utm_source=chatgpt.com "editing-changes.md - Fission-AI/OpenSpec"))

---

# 13.18 Anti-pattern: Happy Path Specification

Consider:

```markdown
### Requirement: GitHub Authentication

The system SHALL authenticate
using GitHub.

#### Scenario: Successful login

- GIVEN a valid GitHub user
- WHEN authentication succeeds
- THEN the user SHALL be authenticated
```

We have covered:

```text
le happy path.
```

But no information on:

```text
identité inconnue
compte désactivé
callback invalide
provider indisponible
association déjà utilisée.
```

The agent will have to invent error behaviors.

---

## A Good Spec Doesn’t Need to Cover the Entire Universe

But it must cover:

```text
les erreurs importantes
+
les limites importantes
+
les décisions métier importantes.
```

A good test is:

```text
Si l’agent devait choisir seul
le comportement de cet edge case,
est-ce acceptable ?
```

If the response is:

```text
non
```

it likely deserves a Scenario.

---

# 13.19 Anti-pattern: Scenario Explosion

The opposite excess consists of producing:

```text
247 Scenarios
```

for:

```text
une fonctionnalité simple.
```

For example:

```text
GIVEN user 1
GIVEN user 2
GIVEN user 3
...
```

when all represent the same rule.

We must specify:

```text
des catégories de comportement
```

and not:

```text
chaque combinaison possible de données.
```

Automated tests can then use:

```text
parameterization
property-based testing
fuzzing
```

if needed.

The spec remains:

```text
le contrat lisible.
```

---

# 13.20 Anti-pattern: Test Is the Specification

A team might say:

```text
Nous n’avons pas besoin de specs.
Nos tests sont la spec.
```

Tests are an extremely important source.

But they primarily address:

```text
Comment vérifier
le comportement ?
```

A set of:

```text
500 tests
```

does not always provide a clear view of:

```text
20 règles métier.
```

---

## Example

Tests:

```text
test_001
test_002
test_003
test_004
...
```

versus Requirement:

```markdown
### Requirement: Disabled Account

The system SHALL reject
all authentication attempts
for a disabled account.
```

The Requirement provides:

```text
une règle synthétique.
```

Tests provide:

```text
des preuves exécutables.
```

They are complementary.

---

# 13.21 Anti-pattern: Code Is the Specification

Same principle:

```text
Le code est la vérité.
```

Technically:

```text
le code détermine
ce que la machine fait.
```

But code does not necessarily determine:

```text
ce que la machine devrait faire.
```

On a Brownfield project, OpenSpec specifically recommends working in slices and using deltas to express the desired evolution rather than simply copying the implementation state. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 13.22 Anti-pattern: Baseline Hallucination

This issue particularly concerns AI agents on a Brownfield project.

We are asked:

```text
Analyse authentication/
et crée une baseline.
```

The agent observes:

```python
if user.disabled:
    allow_login()
```

and writes:

```markdown
The system SHALL allow
disabled users to authenticate.
```

It may have just formalized:

```text
un bug.
```

We can call this:

```text
Baseline Hallucination.
```

---

## Good practice

```text
Code
    ↓
Observation

Tests
    ↓
Evidence

Docs
    ↓
Evidence

Business knowledge
    ↓
Intent

Human review
    ↓
Accepted baseline.
```

The OpenSpec Brownfield guide specifically recommends avoiding exhaustive upfront work and building specs as parts of the system need to evolve. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 13.23 Anti-pattern: AI-Generated Spec Without Review

Consider:

```text
User:
"Ajoute OAuth."

Agent:
génère proposal
génère specs
génère design
génère tasks
génère code
génère tests
archive.
```

How much of this did the human review? Nothing.

```text
rien.
```

Formally:

```text
nous avons OpenSpec.
```

Functionally:

```text
nous sommes toujours en Prompt-Driven Development.
```

We have simply added:

```text
des fichiers générés automatiquement
entre prompt et code.
```

---

## The real checkpoint

Value appears when:

```text
Agent drafts
    ↓
Human / team reviews
    ↓
Decision
    ↓
Implementation.
```

Without this loop:

```text
la spec n’est pas un contrat accepté.
```

It is:

```text
une sortie supplémentaire du même agent.
```

---

# 13.24 Anti-pattern: Agent Echo Chamber

A subtler variant:

```text
Agent A écrit la spec.
Agent A écrit le design.
Agent A écrit le code.
Agent A écrit les tests.
Agent A vérifie son propre travail.
```

It can produce software that is entirely consistent with its own initial mistake.

```text
parfaitement cohérent avec sa propre erreur initiale.
```

Example:

```text
Spec incorrecte
    ↓
Code conforme à la spec incorrecte
    ↓
Tests conformes au code
    ↓
Verify conclut cohérence.
```

We have:

```text
Internal Consistency
```

but not necessarily:

```text
Business Correctness.
```

---

## Risk reduction

For critical changes:

```text
humain différent
```

or:

```text
agent reviewer différent
```

can challenge:

```text
les hypothèses initiales.
```

But even multiple agents do not automatically replace:

```text
la connaissance métier.
```

---

# 13.25 Anti-pattern: Invisible Decisions

During a conversation:

```text
Agent:
"Je propose Redis."

Humain:
"OK."
```

Then:

```text
design.md
```

never mentions this decision.

The conversation disappears.

Six months later:

```text
Pourquoi Redis ?
```

Response:

```text
personne ne sait.
```

We can call this:

```text
Invisible Decision.
```

---

## Rule

Information:

```text
importante
+
durable
+
nécessaire pour comprendre le système
```

should not remain solely:

```text
dans le chat.
```

It must become:

```text
Spec
Design
Config
ADR
Documentation
```

depending on its nature.

---

# 13.26 Anti-pattern: Chat as Database

An extreme version:

```text
"Tu te souviens,
on en a parlé il y a trois semaines."
```

The project then depends on:

```text
de l’historique du chat.
```

We have:

```text
knowledge
    ↓
conversation
```

instead of:

```text
knowledge
    ↓
repository.
```

This problem becomes particularly severe with:

```text
plusieurs agents
plusieurs développeurs
plusieurs sessions.
```

---

# 13.27 Anti-pattern: Agent-Specific Specification

Consider an important rule:

```text
Never automatically create users.
```

But it only exists in:

```text
CLAUDE.md
```

or:

```text
un prompt propre à Agent A.
```

Then the project moves to:

```text
Agent B.
```

The rule disappears.

Business knowledge must be:

```text
project-specific
```

and not:

```text
agent-specific.
```

Agent integrations serve to teach the tool **how to work**, while specs and changes describe **what the project expects**.

---

# 13.28 Anti-pattern: Cargo Cult OpenSpec

**Cargo Cult Programming** refers to reproducing a practice or structure without understanding why it exists.

We can similarly have:

```text
Cargo Cult OpenSpec.
```

The team imposes:

```text
proposal.md
spec.md
design.md
tasks.md
```

for every change.

But no one actually reviews:

```text
proposal.md.
```

Specs are automatically generated.

The design simply describes the already-written code.

Tasks are automatically checked off.

The archive is created without oversight.

---

## We then have

```text
les formes d’OpenSpec
```

without:

```text
les fonctions d’OpenSpec.
```

```mermaid
graph TD
    A[Cargo Cult OpenSpec]

    A --> P[Proposal exists]
    A --> S[Spec exists]
    A --> D[Design exists]
    A --> T[Tasks exist]

    P --> X[But no decisions]
    S --> X
    D --> X
    T --> X
```

---

## The right question

For each artifact:

```text
Quelle décision permet-il
de rendre explicite ?
```

If the answer is:

```text
aucune
```

we probably need to:

```text
réduire
ou
supprimer
```

the corresponding ceremony.

---

# 13.29 Anti-pattern: Documentation Theater

We can generalize Cargo Cult OpenSpec:

```text
Documentation Theater.
```

The team produces beautiful documents:

```text
diagrammes
Requirements
matrices
checklists
```

but:

```text
le code part dans une autre direction.
```

Documentation serves:

```text
à donner l’impression
que le processus est contrôlé.
```

It no longer genuinely influences decisions.

The right signal is not:

```text
"Combien de pages avons-nous produites ?"
```

but:

```text
"Quelles erreurs avons-nous détectées
avant l’implémentation grâce aux artefacts ?"
```

---

# 13.30 Anti-pattern: Task Theater

Consider:

```markdown
- [x] Implement feature
- [x] Add backend
- [x] Add frontend
- [x] Test feature
```

All boxes are checked.

But they provide almost no information.

We have:

```text
Task Theater.
```

Tasks exist essentially:

```text
pour être cochées.
```

---

## A good task should allow you to know

```text
quel travail reste
```

and often:

```text
à quel Requirement ou élément du design
il correspond.
```

Example:

```markdown
- [ ] Reject GitHub authentication
      when no local identity association exists

- [ ] Add regression test ensuring
      unknown GitHub identities do not create accounts
```

These tasks carry useful information.

---

# 13.31 Anti-pattern: Design Theater

Same phenomenon:

```markdown
# Design

We will implement the feature
using best practices
and clean architecture.
```

This document does not contain:

```text
aucune décision.
```

A useful `design.md` should instead explain, when relevant:

```text
architecture
données
interfaces
tradeoffs
migrations
alternatives
décisions importantes.
```

If no specific technical decision is needed, the design can remain lightweight.

This is more consistent with the OpenSpec principle of progressive rigor. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 13.32 Anti-pattern: Proposal as User Story Copy

Take an issue:

```text
Ajouter GitHub OAuth.
```

The proposal becomes:

```markdown
# Proposal

Add GitHub OAuth.
```

We simply have:

```text
dupliqué le titre.
```

A useful proposal should clarify:

```text
pourquoi
scope
impact
non-goals
capabilities concernées.
```

The goal is to add:

```text
de la compréhension.
```

Not:

```text
un fichier.
```

---

# 13.33 Anti-pattern: Change Explosion

After understanding that a change should remain small, a team might go too far.

They create:

```text
add-github-route
add-github-table
add-github-model
add-github-test
add-github-button
```

for a single feature:

```text
GitHub Authentication.
```

We have:

```text
Change Explosion.
```

---

## The problem

The functional concept is fragmented.

It becomes difficult to understand:

```text
quelle intention globale
relie les cinq changes.
```

Good granularity seeks:

```text
1 change
=
1 intention cohérente
```

and not:

```text
1 fichier
=
1 change.
```

---

# 13.34 Anti-pattern: Capability Explosion

Same issue with capabilities.

Bad:

```text
specs/
├── github-login-button/
├── github-callback/
├── github-token/
├── github-user-link/
└── github-session/
```

Whereas we could have:

```text
authentication
users.
```

A capability should represent:

```text
un domaine fonctionnel relativement durable.
```

It should not reflect:

```text
chaque tâche d’implémentation.
```

---

# 13.35 Anti-pattern: Monolithic Capability

The inverse excess:

```text
specs/application/spec.md
```

with:

```text
8 000 lignes
```

containing:

```text
auth
payments
users
search
notifications
shipping
billing
permissions.
```

We have created:

```text
une spec monolithique.
```

This makes:

```text
la navigation
la revue
la sélection du contexte agent
```

more difficult.

A useful functional granularity must be found.

---

# 13.36 Anti-pattern: Archiving by Calendar

A bad practice might be:

```text
"Vendredi,
on archive tout ce qui traîne."
```

A change can still have:

```text
tasks incomplètes
specs non synchronisées
design obsolète
code partiellement implémenté.
```

Archiving conceptually means:

```text
ce changement est terminé.
```

OpenSpec archives are kept as project history, and deltas are integrated into the source of truth; archiving an inconsistent state therefore degrades this history. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

---

# 13.37 Anti-pattern: Archive Before Reconciliation

Take:

```text
Spec:
timeout = 15

Code:
timeout = 20.
```

Then:

```text
archive.
```

What value becomes the source of truth?

```text
15
```

while reality is:

```text
20.
```

We institutionalize drift.

Before archiving:

```text
Spec
≈
Implementation
≈
Tests
```

must be sought.

---

# 13.38 Anti-pattern: Removal Without Migration

Take:

```markdown
## REMOVED Requirements

### Requirement: Legacy API
```

Then the team immediately removes the API.

But:

```text
30 clients
```

are still using it.

We have specified:

```text
la destination
```

without thinking:

```text
au trajet.
```

---

## For a significant removal

Consider:

```text
compatibilité
clients
données
migration
rollout
rollback
communication.
```

These elements can be distributed between:

```text
proposal
spec
design
tasks.
```

---

# 13.39 Anti-pattern: Migration Hidden in Code

The inverse excess:

```text
la migration existe uniquement
dans le script SQL.
```

The proposal and design never indicate:

```text
que trois millions de données
vont être transformées.
```

The Pull Request appears functionally small.

But its operational risk is enormous.

A decision presenting:

```text
un risque de migration
```

must be visible at the appropriate level of the change.

---

# 13.40 Anti-pattern: Security by Implication

Take:

```markdown
### Requirement: OAuth Authentication

The system SHALL support OAuth.
```

The change concerns:

```text
l’authentification.
```

But no spec nor design mentions:

```text
callback validation
account linking
disabled accounts
identity collision.
```

The team assumes:

```text
"Le framework OAuth gérera ça."
```

We have:

```text
Security by Implication.
```

Important security properties must be made explicit when they constitute part of the expected contract.

---

# 13.41 Anti-pattern: Performance by Adjective

Same issue with:

```text
fast
scalable
efficient
robust
secure
reliable.
```

These adjectives resemble requirements.

But without an observable criterion:

```text
ils transmettent principalement
une intention vague.
```

Example:

```text
The API SHALL be scalable.
```

tells us almost nothing.

If scalability is truly needed, it must be identified:

```text
la contrainte mesurable
ou
le scénario opérationnel.
```

---

# 13.42 Anti-pattern: Non-Functional Requirement Dump

The inverse excess:

```text
availability
latency
memory
CPU
security
accessibility
observability
scalability
portability
maintainability
```

are added to every change:

```text
par principe.
```

We produce a generic checklist rather than a change-specific contract.

Once again:

```text
Progressive Rigor.
```

Constraints should be added when:

```text
le risque
ou
le besoin
```

justifies it. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/openspec-conventions/spec.md?utm_source=chatgpt.com "OpenSpec Conventions Specification"))

---

# 13.43 Anti-pattern: Premature Generalization

Consider:

```text
Ajouter GitHub OAuth.
```

The design immediately decides to build:

```text
UniversalIdentityProviderFramework
+
Plugin SDK
+
Provider Registry
+
Generic OAuth DSL.
```

Why?

```text
"On ajoutera sûrement Google un jour."
```

We have generalized:

```text
un besoin futur hypothétique.
```

A good architecture may indeed anticipate reasonable extensions.

But it should not build:

```text
un framework complet
sans Requirement correspondant.
```

---

# 13.44 Anti-pattern: Speculative Requirements

The same phenomenon occurs in specs:

```markdown
### Requirement: Future Identity Providers

The system SHALL support
all future OAuth providers.
```

How to test:

```text
tous les futurs providers ?
```

We have created:

```text
une exigence impossible à satisfaire clairement.
```

It's better to specify:

```text
ce qui est réellement décidé.
```

---

# 13.45 Anti-pattern: Metrics Gaming

Suppose management sets:

```text
Objectif :
95 % de couverture OpenSpec.
```

The team responds by creating:

```text
des centaines de Requirements superficiels.
```

The metric increases.

Understanding does not necessarily increase.

Other bad metrics:

```text
nombre de specs
nombre de scenarios
nombre de changes
nombre de lignes Markdown
nombre de tasks.
```

---

## A better question

```text
Les specs réduisent-elles réellement :

- les ambiguïtés ?
- les erreurs fonctionnelles ?
- le coût des reviews ?
- le coût des handoffs ?
- les régressions ?
```

Volume is not value.

---

# 13.46 Anti-pattern: Spec Completion as Goal

An team might declare:

```text
"Le projet sera terminé
quand tout sera spécifié."
```

But on a large Brownfield project:

```text
la couverture exhaustive
```

may be economically absurd.

OpenSpec specifically recommends specifying the slices you're about to modify and letting coverage grow with changes. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

The goal is therefore not:

```text
100 % Markdown.
```

It is:

```text
suffisamment de connaissance explicite
là où elle crée de la valeur.
```

---

# 13.47 Anti-pattern: Context Dumping

With an AI agent, we might be tempted to provide:

```text
toutes les specs
+
toutes les archives
+
tout le code
+
toute la documentation
+
tous les logs.
```

We assume:

```text
plus de contexte
=
meilleur résultat.
```

This isn't always true.

Too broad context can introduce:

```text
bruit
contradictions
informations historiques
détails non pertinents.
```

Structuring specs by domain and changes by intention helps provide targeted context.

---

# 13.48 Anti-pattern: Config Dumping

The same problem occurs in:

```text
openspec/config.yaml.
```

Where we place:

```text
l’intégralité
de la documentation interne.
```

Each agent then receives:

```text
des milliers de lignes
```

including:

```text
95 %
```

that don't concern their work.

The global context should remain:

```text
stable
+
important
+
largement applicable.
```

Local information should remain:

```text
dans les artefacts
ou documents correspondants.
```

---

# 13.49 Anti-pattern: Copy-Paste Requirements

An team has:

```text
Authentication Requirement template.
```

They copy it into:

```text
10 capabilities.
```

Then a rule changes.

It must be modified in:

```text
10 copies.
```

We have recreated:

```text
la duplication documentaire.
```

Requirements should remain:

```text
dans la capability
qui possède réellement le comportement.
```

Other specs can reference this behavior conceptually without necessarily duplicating it.

---

# 13.50 Anti-pattern: Contradictory Requirements

Consider:

```markdown
### Requirement: Password Policy

The system SHALL require
at least 12 characters.
```

and elsewhere:

```markdown
### Requirement: Account Creation

Passwords SHALL contain
at least 8 characters.
```

We have two truths.

The agent might:

```text
choisir arbitrairement.
```

A good capability architecture and spec review should prevent this type of normative duplication.

---

# 13.51 Anti-pattern: Requirement Without Scenario

Consider:

```markdown
### Requirement: Secure Password Reset

The system SHALL securely reset passwords.
```

Without a Scenario, it can be difficult to understand:

```text
ce qui est réellement attendu.
```

OpenSpec normally structures specs with Requirements accompanied by concrete Scenarios. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

A Scenario can immediately reveal ambiguity:

```markdown
#### Scenario: Expired token

- GIVEN a reset token older than 15 minutes
- WHEN the token is submitted
- THEN the reset SHALL be rejected
```

---

# 13.52 Anti-pattern: Scenario Without Rule

The inverse excess is having:

```text
50 Scenarios
```

without a synthetic Requirement.

The reader must reconstruct:

```text
la règle générale
```

from the examples.

We seek:

```text
Requirement
    ↓
règle

Scenario
    ↓
illustration concrète.
```

Both levels are complementary.

---

# 13.53 Anti-pattern: Requirement as Task

Bad:

```markdown
### Requirement: Add Database Column

The developer SHALL add `github_id`
to the `users` table.
```

This is:

```text
une tâche technique.
```

Not:

```text
un Requirement comportemental.
```

We should probably have:

```markdown
### Requirement: GitHub Identity Association

The system SHALL associate
a GitHub identity
with an existing user account.
```

and in `tasks.md`:

```markdown
- [ ] Add persistence for external identities
```

---

# 13.54 Anti-pattern: Task as Requirement

The other meaning exists:

```markdown
- [ ] Ensure users cannot authenticate
      when disabled
```

while no Requirement states:

```text
qu’un utilisateur désactivé
doit être rejeté.
```

The business behavior is hidden in:

```text
tasks.md.
```

After archiving, tasks become historical.

The important rule should live:

```text
dans la spec.
```

---

# 13.55 Anti-pattern: Design as Requirement Repository

The same problem occurs if all important rules appear only in:

```text
design.md.
```

Example:

```text
Unknown GitHub identity
must be rejected.
```

but no spec states it.

The design then becomes:

```text
contrat fonctionnel implicite.
```

The proper hierarchy remains:

```text
Behavior
    ↓
Specs

Technical decision
    ↓
Design.
```

---

# 13.56 Anti-pattern: Out-of-Scope Implementation

Consider a proposal:

```text
Out of scope:
Google OAuth.
```

But during `apply`, the agent adds:

```text
GoogleProvider.py
```

because:

```text
"c’était facile."
```

Even if the code works perfectly:

```text
le change viole son scope.
```

A good review should not only check:

```text
ce qui manque.
```

It should also check:

```text
ce qui a été ajouté inutilement.
```

---

# 13.57 Anti-pattern: Verify as Rubber Stamp

The workflow contains:

```text
verify.
```

The team eventually considers:

```text
Verify passed
    ↓
Change correct.
```

But an agent-based verification can be:

```text
incomplète
```

or start:

```text
d’une spec elle-même incorrecte.
```

`verify` is an additional control mechanism.

It does not automatically replace:

```text
tests
review
CI
expertise métier
audit sécurité.
```

---

# 13.58 Anti-pattern: Green CI = Correct Requirement

The same problem exists with CI:

```text
All checks passed.
```

This proves that:

```text
les vérifications configurées
ont réussi.
```

This does not prove:

```text
que le besoin était correct.
```

A system can perfectly have:

```text
100 % de tests verts
```

while implementing:

```text
la mauvaise fonctionnalité.
```

---

# 13.59 Anti-pattern: OpenSpec Everywhere

Not all changes necessarily require:

```text
un change OpenSpec complexe.
```

Consider:

```text
correction d’une faute
dans un commentaire interne.
```

Building:

```text
proposal
spec
design
tasks
verify
archive
```

can be disproportionate.

The principle of progressive rigor implies exactly:

```text
le niveau de processus
doit être adapté au risque. 
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 13.60 Anti-pattern: No OpenSpec Where It Matters

The opposite excess:

```text
Migration du système de permissions
de 2 millions d’utilisateurs.
```

But the team says:

```text
"C’est urgent.
On verra la spec après."
```

The potential cost of ambiguity is precisely very high.

Changes:

```text
sécurité
paiement
permissions
migration
API publique
suppression de données
```

are often good candidates for a higher level of rigor.

---

# 13.61 How to Recognize Good Use of OpenSpec?

A good use is not recognized simply by:

```text
la présence de openspec/.
```

It is recognized when:

```text
les artefacts influencent réellement
les décisions.
```

For example:

```text
Une ambiguïté est détectée dans la spec
avant le code.
```

```text
Une migration risquée apparaît dans le design
avant le déploiement.
```

```text
Un Requirement manquant est identifié
avant l’implémentation.
```

```text
Un reviewer détecte du scope creep
en comparant code et proposal.
```

```text
Un nouvel agent reprend le change
sans reconstruire toute la conversation.
```

---

# 13.62 Matrix of Main Anti-patterns

| Anti-pattern | Symptom | Primary Risk |
| --- | --- | --- |
| Specification After Coding | Spec created after code | Legitimize a bad implementation |
| Vague Requirements | `fast`, `secure`, `good` | Arbitrary interpretation |
| Implementation-Driven Spec | Redis/classes in Requirements | Coupling to code |
| Over-Specification | Too many details | Bureaucracy |
| Full Spec Delta | Full copy of a spec | Noise and drift |
| Giant Change | Multiple intentions mixed | Difficult review and rollback |
| Spec Rot | Code and spec diverge | False source of truth |
| Artifact Drift | Contradictory proposal/spec/design | Inconsistent context |
| Spec as Prison | Artifacts impossible to revise | Poor decisions preserved |
| Happy Path Only | No edge cases | Decisions left to the agent |
| AI Spec Without Review | Everything auto-generated | Prompt-driven disguised |
| Agent Echo Chamber | Same agent produces and validates everything | End-to-end consistent error |
| Invisible Decisions | Decisions only in chat | Context loss |
| Cargo Cult OpenSpec | Artifacts without real function | Useless ceremony |
| Task Theater | Vague checkboxes ticked | False visibility |
| Change Explosion | Change by micro-task | Fragmentation |
| Baseline Hallucination | Legacy code transformed into requirement | Formalization of bugs |
| Archive Before Reconciliation | Archive despite discrepancies | False source of truth |
| Metrics Gaming | Measure spec volume | Optimization of wrong metrics |
| Context Dumping | Load everything into the agent | Noise and contradictions |

---

# 13.63 Diagnosis: Are We Practicing Cargo Cult OpenSpec?

We can use the following questions:

```text
1. Quel problème précis
   notre proposal clarifie-t-il ?

2. Quelle ambiguïté fonctionnelle
   la spec permet-elle de supprimer ?

3. Quelle décision réelle
   le design conserve-t-il ?

4. Les tasks permettent-elles
   réellement de suivre le travail ?

5. Avons-nous déjà modifié
   un artefact après une découverte ?

6. Les reviewers lisent-ils les specs
   avant le code ?

7. Une décision importante
   reste-t-elle uniquement dans le chat ?

8. Les main specs représentent-elles
   encore le système actuel ?

9. Nos Delta Specs contiennent-elles
   uniquement ce qui change ?

10. Le niveau de documentation
    est-il proportionnel au risque ?
```

If the answers are predominantly:

```text
non
```

we may be using:

```text
les fichiers OpenSpec
```

without actually practicing:

```text
le Spec-Driven Development.
```

---

# 13.64 Diagnosis: Is the Requirement Too Vague?

For each Requirement:

```text
Peut-on observer son résultat ?
```

```text
Peut-on dire sans ambiguïté
s’il est respecté ?
```

```text
Un agent pourrait-il prendre
plusieurs décisions métier différentes
tout en affirmant respecter la phrase ?
```

If yes:

```text
le Requirement mérite probablement
d’être précisé.
```

---

# 13.65 Diagnosis: Does the Requirement Contain Too Many Details?

Let us define:

```text
Puis-je changer cette technologie
sans modifier le comportement utilisateur ?
```

If yes, and the technology appears in the Requirement:

```text
elle appartient probablement
au design.
```

Examples:

```text
Redis
PostgreSQL
FastAPI
React
AuthService
UserRepository
Kafka
```

are not automatically:

```text
des Requirements.
```

---

# 13.66 Diagnosis: Is the Change Too Large?

Some signals:

```text
plusieurs objectifs indépendants
```

```text
plusieurs raisons différentes
dans proposal.md
```

```text
beaucoup de capabilities sans lien direct
```

```text
rollback partiel difficile
```

```text
impossible de résumer le change
en une phrase cohérente
```

```text
des parties peuvent être livrées
indépendamment.
```

In this case:

```text
split.
```

---

# 13.67 Diagnosis: Is the Change Too Small?

Inverse signals:

```text
cinq changes nécessaires
pour une seule feature indivisible
```

```text
un proposal par fichier modifié
```

```text
le reviewer doit lire plusieurs changes
pour comprendre une seule intention
```

```text
les deltas n’ont pas de sens isolément.
```

In this case:

```text
regrouper.
```

---

# 13.68 Fixing Spec Rot

If we discover:

```text
Spec
≠
Code
```

we must determine:

```text
lequel représente
la bonne décision actuelle ?
```

### Case 1

```text
Spec correcte
Code faux
```

↓

```text
corriger le code.
```

### Case 2

```text
Code correspond à
une nouvelle décision valide

Spec obsolète
```

↓

```text
corriger la spec.
```

### Case 3

```text
personne ne sait
```

↓

```text
revenir au métier / ownership
avant de continuer.
```

---

# 13.69 Fixing a Change That Has Become Too Large

Assume:

```text
add-github-auth
```

now contains:

```text
GitHub OAuth
Google OAuth
User redesign
Session migration.
```

We can extract:

```text
add-github-auth
```

```text
add-google-auth
```

```text
refactor-user-identities
```

```text
migrate-session-storage.
```

Then identify:

```text
les dépendances.
```

```mermaid
graph LR
    A[refactor-user-identities]
    --> B[add-github-auth]
    --> C[add-google-auth]

    D[migrate-session-storage]
```

The graph becomes more explicit than:

```text
un change gigantesque.
```

---

# 13.70 Fixing Over-Specification

Remove any element that does not answer a useful question.

For each paragraph:

```text
Quelle décision ce texte protège-t-il ?
```

If:

```text
aucune
```

we can likely reduce it.

For each Scenario:

```text
Représente-t-il
une règle ou limite distincte ?
```

For each task:

```text
Aide-t-elle réellement
à suivre ou décomposer le travail ?
```

The goal is not:

```text
le document le plus complet.
```

But:

```text
le document suffisamment complet.
```

---

# 13.71 Fixing an AI-Generated Spec

We can perform a three-pass review.

### Pass 1 — Intent

```text
Le proposal représente-t-il
le vrai besoin ?
```

### Pass 2 — Behavior

```text
Les Requirements et Scenarios
prennent-ils les bonnes décisions ?
```

### Pass 3 — Non-goals

```text
Qu’est-ce que l’agent
ne doit surtout pas faire ?
```

This final pass is particularly important.

Agents are often capable:

```text
d’étendre logiquement une fonctionnalité
```

beyond:

```text
du scope réellement voulu.
```

---

# 13.72 Fixing Hidden Decisions

At the end of a working session, ask:

```text
Qu’avons-nous décidé aujourd’hui
qui sera encore important demain ?
```

Then categorize:

```text
Behavior
    ↓
spec

Technical architecture
    ↓
design / ADR

Project-wide convention
    ↓
config / docs

Remaining work
    ↓
tasks

Temporary exploration
    ↓
conversation.
```

We thus transform:

```text
conversation memory
```

into:

```text
project memory.
```

---

# 13.73 Preventive Workflow Against Anti-Patterns

We can build a control workflow:

```mermaid
flowchart TD
    N[Need]
    --> E[Explore if needed]

    E --> P[Proposal]

    P --> Q1{One coherent intention?}

    Q1 -->|No| SPLIT[Split change]
    Q1 -->|Yes| S[Specs]

    S --> Q2{Observable and testable?}

    Q2 -->|No| FIXS[Refine specs]
    Q2 -->|Yes| D[Design]

    D --> Q3{Implementation details leaking into specs?}

    Q3 -->|Yes| MOVE[Move details to design/tasks]
    Q3 -->|No| T[Tasks]

    T --> R[Review]

    R --> A[Apply]

    A --> L{New learning?}

    L -->|Yes| U[Update artifacts]
    U --> A

    L -->|No| V[Verify]

    V --> Q4{Artifacts and implementation coherent?}

    Q4 -->|No| RECON[Reconcile]
    RECON --> V

    Q4 -->|Yes| AR[Archive]
```

---

# 13.74 Anti-Patterns Exist at Multiple Levels

We can categorize them.

### Requirements Level

```text
Vague Requirements
Implementation leakage
False precision
Scenario explosion
Happy path only
```

### Change Level

```text
Giant Change
Scope Creep
Change Explosion
Full Spec Delta
```

### Documentation Level

```text
Spec Rot
Artifact Drift
Invisible Decisions
Documentation Theater
```

### Workflow Level

```text
Specification After Coding
Waterfall OpenSpec
Archive Too Early
Cargo Cult OpenSpec
```

### AI Level

```text
AI Spec Without Review
Agent Echo Chamber
Context Dumping
Baseline Hallucination
```

---

# 13.75 Most Anti-Patterns Are Balance Problems

We often encounter two extremes.

```text
Trop vague
←──────────→
Trop détaillé
```

```text
Change gigantesque
←──────────→
Change microscopique
```

```text
Pas de documentation
←──────────→
Bureaucratie documentaire
```

```text
Spec figée
←──────────→
Spec modifiée sans discipline
```

```text
Agent sans autonomie
←──────────→
Agent sans contrôle
```

An effective SDD seeks:

```text
un niveau approprié
au contexte.
```

This is exactly the idea behind OpenSpec's claimed **Progressive Rigor**. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 13.76 The Error Cost Rule

A simple way to choose the level of rigor is to ask:

```text
Combien coûte
une mauvaise décision ?
```

### Low Cost

```text
libellé UI
petite option locale
refactoring interne simple
```

↓

```text
rigueur légère.
```

### High Cost

```text
paiement
permissions
suppression de données
authentification
migration
API publique
```

↓

```text
specs plus précises
+
revue plus importante
+
scenarios négatifs
+
design
+
verification.
```

---

# 13.77 OpenSpec Is Not the Goal

Ultimately, we must remember:

```text
Le but n’est pas
de réussir à utiliser OpenSpec.
```

The goal is:

```text
de construire le bon logiciel
avec moins d’ambiguïtés
et une meilleure transmission
des décisions.
```

OpenSpec is therefore merely a means.

If an OpenSpec practice:

```text
n’améliore ni compréhension
ni décision
ni revue
ni maintenance
```

it deserves to be questioned.

---

# 13.78 Summary of Prevention Rules

We can retain ten rules.

```text
1. Spécifier le comportement,
   pas le code.

2. Écrire ce qui change,
   pas recopier tout l’état.

3. Garder un change centré
   sur une intention cohérente.

4. Décrire les edge cases
   lorsqu’ils portent une décision importante.

5. Maintenir proposal, specs,
   design et tasks cohérents.

6. Modifier les artefacts
   quand la compréhension évolue.

7. Ne jamais transformer automatiquement
   du legacy en Requirement.

8. Relire les artefacts générés par IA.

9. Conserver les décisions importantes
   dans le dépôt et non seulement dans le chat.

10. Adapter la rigueur
    au risque réel.
```

---

# 13.79 Table: Problem and Correction

|Problem|Fix|
|---|---|
|Vague requirement|Add observable criterion|
|Technical requirement|Move to `design.md`|
|Overly large spec|Apply Progressive Rigor|
|Full delta|Keep only the change|
|Large change|Split by intention|
|Too many micro-changes|Group functionally indivisible elements|
|Outdated spec|Reconcile with reality|
|Outdated design|Update the artifact|
|Missing error case|Add relevant scenario|
|AI decides too much|Clarify Requirement/non-goal|
|Decision in chat|Persist in the adapted artifact|
|Baseline generated from code|Human review before acceptance|
|Inconsistent archive|Reconcile before archiving|
|Excessive documentation|Remove valueless ceremony|
|Agent validates everything|Introduce independent review based on risk|

---

# 13.80 Final mental model

A poor use of OpenSpec looks like:

```text
Prompt
    ↓
Agent
    ↓
Markdown automatique
    ↓
Code automatique
    ↓
Tests automatiques
    ↓
Archive automatique.
```

It produces:

```text
beaucoup d’artefacts
```

but not necessarily:

```text
beaucoup de contrôle.
```

A truly Spec-Driven use looks more like:

```text
Intent
    ↓
Explicit decisions
    ↓
Reviewable contract
    ↓
Technical choices
    ↓
Implementation
    ↓
Evidence
    ↓
Reconciliation
    ↓
History.
```

```mermaid
graph TD
    H[Human Intent]
    --> P[Proposal]

    P --> S[Specs]
    S --> R[Review]

    R --> D[Design]
    D --> T[Tasks]
    T --> A[Agent / Developer]

    A --> C[Code]
    C --> V[Verification]

    V -->|Mismatch| U[Update / Correct]
    U --> R

    V -->|Coherent| AR[Archive]
```

---

# Conclusion

The main danger of Spec-Driven Development isn't:

```text
de ne pas avoir assez
de fichiers Markdown.
```

It is:

```text
de confondre
la présence de fichiers Markdown
avec une véritable maîtrise
des exigences.
```

OpenSpec provides a framework that encourages important practices: main specs represent current truth, changes describe evolutions, Delta Specs avoid copying the entire system, implementation details remain separate from behavior, and the level of rigor should remain proportional to risk. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

But these mechanisms can be misused.

We can produce:

```text
des Requirements vagues
des designs inutiles
des tasks décoratives
des specs générées sans revue
des changes gigantesques
des archives incohérentes
```

and still claim:

```text
"Nous faisons du SDD."
```

The most important test is therefore:

```text
Les artefacts ont-ils réellement
permis de prendre,
discuter,
conserver
ou vérifier
une décision importante ?
```

If yes:

```text
ils produisent de la valeur.
```

If not:

```text
nous produisons peut-être
de la cérémonie.
```

The best use of OpenSpec thus seeks balance:

```text
PAS ASSEZ DE RIGUEUR
        ↓
ambiguïté

TROP DE RIGUEUR
        ↓
bureaucratie

RIGUEUR ADAPTÉE
        ↓
clarité
+
traçabilité
+
vitesse
+
contrôle.
```

This is the meaning of the principle:

```text
Progressive Rigor
```

emphasized in OpenSpec's current conventions. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

We can finally summarize the chapter as:

```text
SPECIFY
    ↓
ce qui doit être décidé

DESIGN
    ↓
ce qui doit être expliqué

IMPLEMENT
    ↓
ce qui doit être construit

VERIFY
    ↓
ce qui doit être prouvé

UPDATE
    ↓
ce qui a été appris

ARCHIVE
    ↓
ce qui mérite d’être conservé
```

The next chapter will compare **OpenSpec with other development and documentation approaches**: simple prompt, `AGENTS.md`, `CLAUDE.md`, BDD, ADR, GitHub Spec Kit, and traditional documentation, to understand not which is "better," but **what problem each aims to solve**.

---

# 14. OpenSpec and other approaches

OpenSpec doesn't exist in a vacuum.

A modern project may already use:

```text
README.md
AGENTS.md
CLAUDE.md
ADR
BDD / Gherkin
tests automatisés
documentation d’architecture
issues GitHub
GitHub Spec Kit
prompts pour agents IA
```

The first reaction might be:

```text
Pourquoi ajouter encore OpenSpec ?
```

Or, conversely:

```text
Puisque nous utilisons OpenSpec,
pouvons-nous supprimer tout le reste ?
```

In both cases, the problem often stems from confusion between tools that answer **different questions**.

OpenSpec is currently defined as a lightweight layer of agreement between human and agent: specs describe current behavior, a change groups an evolution, Delta Specs describe what changes, and the archive reintegrates this evolution into the source of truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

We can therefore start by distinguishing several categories:

```mermaid
graph TD
    K[Connaissance projet]

    K --> I[Instructions aux agents]
    K --> S[Spécifications]
    K --> A[Architecture]
    K --> T[Tests / exemples]
    K --> D[Documentation]
    K --> W[Workflow de développement]

    I --> AG[AGENTS.md / CLAUDE.md]
    S --> OS[OpenSpec]
    A --> ADR[ADR]
    T --> BDD[BDD / Gherkin]
    D --> DOC[README / docs]
    W --> SK[Spec Kit / OpenSpec]
```

The correct question isn't:

```text
Quel outil remplace tous les autres ?
```

but:

```text
Quel type d’information
cherchons-nous à représenter ?
```

---

## 14.1 The big questions of a software project

We can associate each tool family with a primary question.

### Agent instructions

```text
Comment l’agent doit-il travailler
dans ce dépôt ?
```

Examples:

```text
AGENTS.md
CLAUDE.md
```

### Specification

```text
Que doit faire le système ?
```

Example:

```text
OpenSpec
```

### Architecture

```text
Pourquoi avons-nous choisi
cette solution technique ?
```

Example:

```text
ADR
```

### BDD

```text
Quels exemples concrets permettent
de comprendre et vérifier le comportement ?
```

Example:

```text
Gherkin
```

### Documentation

```text
Comment comprendre, utiliser
ou exploiter le système ?
```

Examples:

```text
README
docs/
```

### SDD workflow

```text
Comment transformer une intention
en plan puis en implémentation ?
```

Examples:

```text
OpenSpec
GitHub Spec Kit
```

This first separation avoids a large part of false debates.

---

# 14.2 OpenSpec vs simple prompt

Let's start with the simplest form of AI-assisted development:

```text
Prompt
    ↓
Agent
    ↓
Code
```

For example:

```text
Ajoute GitHub OAuth.
```

This method has an obvious advantage:

```text
elle est extrêmement rapide.
```

For a small local task, this can be perfectly sufficient.

OpenSpec itself states that it's not necessary to use its workflow for everything: a trivial correction doesn't necessarily justify the ceremony of a full change. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

---

## 14.3 The problem with a prompt alone

The problem arises when the need contains many implicit decisions.

```text
Ajoute GitHub OAuth.
```

does not address:

```text
Un compte inconnu est-il créé ?

Password login reste-t-il disponible ?

Un compte désactivé peut-il se connecter ?

Les tokens GitHub sont-ils conservés ?

Peut-on associer plusieurs identités ?
```

The agent must then:

```text
demander
```

or:

```text
deviner.
```

OpenSpec specifically aims to move this agreement before implementation: the Requirements no longer remain only in the conversation, which reduces the risk that the assistant fills in the gaps with its own assumptions. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

---

## 14.4 Prompt and OpenSpec are not opposed

OpenSpec obviously doesn't remove prompts.

We continue to write:

```text
/opsx:propose add-github-auth
```

or:

```text
Explore le système d’authentification
et propose une intégration GitHub.
```

The difference is that the important result is transferred to:

```text
proposal.md
specs/
design.md
tasks.md
```

We can therefore represent:

```mermaid
graph LR
    P[Prompt]
    --> A[Agent]

    A -->|Prompt-only| C[Code]

    A -->|OpenSpec| O[Persistent artifacts]
    O --> C
```

The prompt becomes:

```text
un moyen d’interaction.
```

The spec becomes:

```text
un artefact durable du projet.
```

---

# 14.5 When is a simple prompt sufficient?

A direct prompt is particularly suitable when:

```text
la modification est locale
```

```text
le comportement attendu est évident
```

```text
le coût d’une erreur est faible
```

```text
aucune décision durable importante
n’est nécessaire.
```

For example:

```text
Corrige la faute "Autentication"
dans ce message.
```

or:

```text
Renomme cette variable locale
pour améliorer sa lisibilité.
```

Creating:

```text
proposal
spec
design
tasks
```

for this type of change would often be excessive, which aligns with OpenSpec's philosophy of progressive rigor. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.6 When does OpenSpec become useful?

OpenSpec becomes more relevant when:

```text
le besoin est ambigu
```

```text
plusieurs comportements sont possibles
```

```text
le changement est durable
```

```text
plusieurs personnes doivent être d’accord
```

```text
plusieurs agents peuvent intervenir
```

```text
le coût d’une mauvaise décision est élevé.
```

Examples:

```text
authentification
paiement
permissions
API publique
migration
suppression de données
règles métier.
```

We can summarize:

| Approach | Strength |
|---|---|
| Simple prompt | Speed |
| OpenSpec | Explicit and persistent agreement |

---

# 14.7 OpenSpec vs `AGENTS.md`

`AGENTS.md` addresses a different problem.

In Codex, `AGENTS.md` provides persistent instructions and context that the agent reads before starting work. The OpenAI documentation notably recommends including the repository structure, build/test/lint commands, engineering conventions, constraints, and review expectations in it. ([OpenAI Developers](https://developers.openai.com/codex/agent-configuration/agents-md "Custom instructions with AGENTS.md | ChatGPT Learn"))

For example:

```markdown
# Repository Guidelines

## Tests

Run:

    pytest

before submitting changes.

## Python

- Use type hints.
- Use Ruff.
- Do not introduce new dependencies without justification.

## Database

- Every migration must include a rollback strategy.
```

This file addresses:

```text
COMMENT travailler dans ce dépôt ?
```

---

# 14.8 What `AGENTS.md` is not

An `AGENTS.md` is generally not intended to represent:

```text
le comportement fonctionnel actuel
de toute l’application
```

nor:

```text
le changement précis
que nous sommes en train de réaliser.
```

An instruction:

```markdown
Never introduce a new dependency
without explicit justification.
```

is perfectly suited for `AGENTS.md`.

On the other hand:

```markdown
Unknown GitHub identities
must be rejected
and must not create an account.
```

is a business rule for the change.

It belongs much more naturally:

```text
à la spec.
```

---

# 14.9 Comparison OpenSpec / `AGENTS.md`

We can summarize:

```text
AGENTS.md
    ↓
HOW TO WORK
```

```text
OpenSpec
    ↓
WHAT THE SOFTWARE MUST DO
```

| Question | `AGENTS.md` | OpenSpec |
|---|--:|--:|
| Test commands | Yes | Not its primary role |
| Code style | Yes | No |
| Contribution rules | Yes | No |
| User behavior | Not prioritized | Yes |
| Requirements | Not prioritized | Yes |
| Functional evolution | No | Yes |
| Functional delta | No | Yes |
| Change proposal | No | Yes |
| Change design | Possible as general instruction, but not the goal | Yes |
| Change tasks | No | Yes |

Codex also enables hierarchical `AGENTS.md` files: it searches for global instructions and then those of the project along the path up to the current directory. ([OpenAI Developers](https://developers.openai.com/codex/agent-configuration/agents-md "Custom instructions with AGENTS.md | ChatGPT Learn"))

---

# 14.10 OpenSpec and `AGENTS.md` are complementary

A particularly healthy architecture is:

```text
AGENTS.md
    ↓
règles stables pour l’agent

openspec/
    ↓
connaissance fonctionnelle
et changements
```

For example:

### `AGENTS.md`

```markdown
## Testing

Run pytest before completing a change.

## Database

All schema changes require migrations.

## OpenSpec

For non-trivial behavioral changes,
follow the OpenSpec workflow.
```

### `openspec/specs/authentication/spec.md`

```markdown
### Requirement: Disabled Account

The system SHALL reject authentication
for a disabled account.
```

The first indicates:

```text
comment travailler.
```

The second indicates:

```text
quel comportement préserver.
```

---

# 14.11 OpenSpec vs `CLAUDE.md`

Claude Code uses a comparable but environment-specific approach:

```text
CLAUDE.md
```

The Anthropic documentation describes `CLAUDE.md` as a Markdown file providing Claude with persistent project, workflow, or organizational instructions. Recommended uses include build/test commands, coding conventions, architecture, and common workflows. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

Example:

```markdown
# TaskForge

## Architecture

The backend uses FastAPI and PostgreSQL.

## Testing

Run:

    pytest

## Rules

Never access the database directly
from HTTP route handlers.
```

---

# 14.12 `CLAUDE.md` is context, not an executable contract

A particularly important point in the Claude Code documentation is that `CLAUDE.md` is injected as context; it is not a technically enforced configuration. Anthropic specifies that when a rule must be applied independently of the model's decision, other mechanisms such as hooks should be used. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

This illustrates a general difference:

```text
Instruction agent
    ↓
"essaie de suivre cette règle"
```

versus:

```text
contrainte automatisée
    ↓
outil / hook / test / CI.
```

OpenSpec is also a representation of agreement, not a magical mechanism guaranteeing automatically that the code will be correct.

---

# 14.13 `CLAUDE.md` vs OpenSpec

We find the same distinction as with `AGENTS.md`.

```text
CLAUDE.md
    ↓
persistent instructions for Claude

OpenSpec
    ↓
persistent specification for the project.
```

Consider:

```text
Use pytest.
```

→ `CLAUDE.md`.

```text
A disabled user SHALL NOT authenticate.
```

→ OpenSpec.

```text
Prefer existing repositories
instead of adding new database access layers.
```

→ `CLAUDE.md` or a technical rule.

```text
Unknown GitHub identities SHALL NOT create users.
```

→ OpenSpec.

---

# 14.14 An important point: `CLAUDE.md` is specific to Claude Code

Claude Code reads `CLAUDE.md`, and the current documentation explicitly states that it does not directly read `AGENTS.md` as a native file. It recommends, when a repository already uses `AGENTS.md`, to create a `CLAUDE.md` that imports it or to use a symbolic link. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

For example:

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes under src/billing/.
```

We can therefore distinguish:

```text
AGENTS.md
    ↓
format d’instructions utilisé notamment par Codex

CLAUDE.md
    ↓
instructions Claude Code

OpenSpec
    ↓
spécification indépendante du choix de l’agent.
```

---

# 14.15 Why not put all specs in `CLAUDE.md`?

We could write:

```markdown
# Authentication Rules

- Password login is supported.
- GitHub login is supported.
- Disabled users are rejected.
- Sessions expire after 30 minutes.
...
```

But the file would quickly become:

```text
une encyclopédie du logiciel.
```

In fact, Anthropic recommends keeping `CLAUDE.md` instructions concise and focused on facts Claude must know at each session; long files consume more context and may reduce adherence to instructions. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

Therefore, the following separation is healthier:

```text
CLAUDE.md
    ↓
instructions stables

OpenSpec
    ↓
comportement métier structuré
et chargé selon le travail pertinent.
```

---

# 14.16 `AGENTS.md`, `CLAUDE.md`, and `openspec/config.yaml`

We now have three mechanisms that may seem similar.

### `AGENTS.md`

```text
Instructions destinées aux agents compatibles.
```

### `CLAUDE.md`

```text
Instructions persistantes pour Claude Code.
```

### `openspec/config.yaml`

```text
Contexte et règles appliquées
à la génération des artefacts OpenSpec.
```

They may contain some common information:

```text
stack technique
conventions
contraintes.
```

But their scope differs.

A good organization avoids:

```text
copier 200 lignes
dans les trois fichiers.
```

We aim for:

```text
une source appropriée
pour chaque information.
```

---

# 14.17 OpenSpec vs traditional documentation

A project may possess:

```text
README.md
docs/
wiki
API docs
runbooks
user manuals.
```

OpenSpec does not seek to replace these documents.

The OpenSpec spec primarily answers:

```text
Quel comportement le système garantit-il ?
```

The documentation can address:

```text
Comment installer le logiciel ?
```

```text
Comment utiliser cette fonctionnalité ?
```

```text
Comment exploiter le service ?
```

```text
Comment déployer en production ?
```

```text
Comment fonctionne l’architecture générale ?
```

OpenSpec precisely defines its specs as descriptions of the current observable behavior, while the design describes the technical approach. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.18 Example: Authentication

### User Documentation

```markdown
## Se connecter avec GitHub

1. Ouvrez la page de connexion.
2. Cliquez sur "Continuer avec GitHub".
3. Autorisez TaskForge.
```

Question:

```text
Comment utiliser la fonctionnalité ?
```

### OpenSpec

```markdown
### Requirement: GitHub Authentication

The system SHALL authenticate
an active registered user
through an associated GitHub identity.
```

Question:

```text
Quel comportement doit être garanti ?
```

### Design

```markdown
## Identity Resolution

GitHub identities are stored
in external_identities.
```

Question:

```text
Comment le système réalise-t-il ce contrat ?
```

Three documents.

Three roles.

---

# 14.19 Descriptive Documentation vs Normative Specification

We can also distinguish between:

```text
Documentation
    ↓
DESCRIBE
```

and:

```text
Specification
    ↓
PRESCRIBE
```

The documentation can say:

```text
Les sessions expirent généralement
après une période d’inactivité.
```

A spec should be more normative:

```text
The system SHALL expire inactive sessions
after 30 minutes.
```

This normative property makes the spec particularly useful for:

```text
review
tests
agents
validation.
```

---

# 14.20 OpenSpec vs BDD

**Behavior-Driven Development**, or BDD, is probably the approach that has the most conceptual proximity to OpenSpec scenarios.

Cucumber currently defines BDD as a development process focused on discovery, collaboration, and examples; its documentation emphasizes that BDD is not reduced to test automation. ([cucumber.io](https://cucumber.io/docs/bdd/?utm_source=chatgpt.com "BDD - Behaviour-Driven Development"))

We find:

```text
comportement
+
exemples
+
langage partagé.
```

---

# 14.21 Example BDD with Gherkin

```gherkin
Feature: GitHub authentication

  Scenario: Disabled user authenticates with GitHub
    Given a disabled TaskForge user
    And a GitHub identity associated with that user
    When the GitHub authentication succeeds
    Then TaskForge authentication is rejected
```

This syntax is extremely close to our scenarios:

```markdown
#### Scenario: Disabled user

- GIVEN a disabled TaskForge user
- AND a GitHub identity associated with that user
- WHEN GitHub authentication succeeds
- THEN TaskForge authentication SHALL be rejected
```

This proximity is not accidental:

```text
les deux cherchent
à décrire des comportements observables.
```

The Cucumber documentation also recommends that scenarios describe **what** the system should do rather than the technical details of **how** it does it. ([cucumber.io](https://cucumber.io/docs/bdd/better-gherkin/?utm_source=chatgpt.com "Writing better Gherkin"))

---

# 14.22 BDD Is Not Simply Given/When/Then

A common misconception is:

```text
J’utilise Given / When / Then
    ↓
je fais du BDD.
```

This is insufficient.

The Cucumber documentation emphasizes:

```text
Discovery
Collaboration
Examples.
```

and not simply:

```text
syntaxe Gherkin.
```

It even states that automating scenarios only after implementation constitutes test automation, but not necessarily full BDD. ([cucumber.io](https://cucumber.io/docs/bdd/myths/?utm_source=chatgpt.com "Myths about BDD"))

Here we find a direct parallel with:

```text
Specification After Coding
```

studied in the previous chapter.

---

# 14.23 OpenSpec and BDD Have Overlapping Objectives

We can represent:

```mermaid
graph TD
    B[Behavior]

    B --> OS[OpenSpec]
    B --> BDD[BDD]

    OS --> R[Requirements]
    OS --> C[Changes]
    OS --> D[Design]
    OS --> T[Tasks]

    BDD --> E[Examples]
    BDD --> COL[Collaboration]
    BDD --> AT[Acceptance tests]
```

Both approaches value:

```text
le comportement observable
```

and:

```text
les exemples concrets.
```

---

# 14.24 Main Difference Between OpenSpec and BDD

A useful pedagogical simplification is:

```text
BDD
    ↓
comprendre le comportement
par la conversation et les exemples
```

```text
OpenSpec
    ↓
gérer le contrat et son évolution
dans un workflow agentique
```

OpenSpec notably provides an explicit structure:

```text
current specs
changes
proposal
design
tasks
delta specs
archive.
```

These concepts are not part of BDD's core.

Conversely, BDD has a strong tradition around:

```text
discovery workshops
example mapping
conversation métier
acceptance testing.
```

Cucumber explicitly describes BDD as more than just the use of Cucumber or automated scenarios. ([cucumber.io](https://cucumber.io/docs/bdd/?utm_source=chatgpt.com "BDD - Behaviour-Driven Development"))

---

# 14.25 OpenSpec Can Use BDD Practices

The two approaches can be very well combined.

For example:

```text
BDD Discovery Workshop
    ↓
règles métier + exemples
    ↓
OpenSpec Requirements + Scenarios
    ↓
implementation
    ↓
Cucumber / automated tests
```

```mermaid
graph LR
    W[Discovery workshop]
    --> R[Business Rules]
    --> S[OpenSpec]
    --> I[Implementation]
    --> C[Cucumber Tests]
```

In this model:

```text
BDD aide à découvrir.
```

```text
OpenSpec aide à persister
et gérer l’évolution.
```

```text
Cucumber aide à automatiser
certains exemples.
```

---

# 14.26 Should Every OpenSpec Scenario Be Automated with Cucumber?

Not necessarily.

An OpenSpec scenario can be verified by:

```text
un test unitaire
```

```text
un test d’intégration
```

```text
un test API
```

```text
un test end-to-end
```

```text
Cucumber
```

or sometimes:

```text
une autre forme de validation.
```

Therefore, BDD and OpenSpec should not be artificially coupled:

```text
1 Scenario
=
1 fichier .feature
```

The choice of test form depends on:

```text
du risque
du niveau
du contexte.
```

---

# 14.27 OpenSpec vs ADR

An **Architecture Decision Record** addresses a different problem.

An ADR captures an important architectural decision, its context, and its consequences. ADR references define an architectural decision as a justified design choice with significant impact on the architecture. ([Architectural Decision Records](https://adr.github.io/?utm_source=chatgpt.com "Architectural Decision Records"))

Example:

```markdown
# ADR-004: Store sessions in PostgreSQL

## Context

The application currently depends on Redis
only for session persistence.

## Decision

Sessions will be migrated to PostgreSQL.

## Consequences

- one fewer production datastore;
- database load will increase;
- migration tooling is required.
```

Main question:

```text
Pourquoi avons-nous choisi
cette architecture ?
```

---

# 14.28 OpenSpec `design.md` and ADR appear very similar

Consider:

```text
openspec/changes/migrate-session-storage/design.md
```

It could contain exactly:

```text
Context
Decision
Alternatives
Tradeoffs.
```

We can therefore ask:

```text
Pourquoi conserver des ADR ?
```

The main difference lies in:

```text
la durée de vie
```

and:

```text
la portée.
```

---

# 14.29 `design.md` is linked to the change

An OpenSpec design responds:

```text
Comment réaliser
ce changement précis ?
```

For example:

```text
add-github-auth/design.md
```

can explain:

```text
Use external_identities.
Reuse SessionService.
Do not persist GitHub credentials.
```

When the change is archived:

```text
design.md
```

remains in the change history.

OpenSpec defines design as the change artifact dedicated to the technical approach and architectural decisions related to this work. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.30 An ADR typically represents a durable architectural decision

An ADR may have broader implications.

For example:

```text
ADR-007
All external authentication providers
use a common identity abstraction.
```

This decision influences:

```text
GitHub
Google
Microsoft
future SSO providers.
```

It goes beyond:

```text
le change GitHub initial.
```

Classic ADR formats generally organize a decision around elements such as context, decision, status, and consequences. ([Architectural Decision Records](https://adr.github.io/adr-templates/?utm_source=chatgpt.com "ADR Templates | Architectural Decision Records"))

---

# 14.31 Simple rule: Design or ADR?

Ask:

```text
Cette décision sera-t-elle encore importante
pour des changements futurs indépendants
du change actuel ?
```

### If no

```text
design.md
```

is probably sufficient.

### If yes

a:

```text
ADR
```

may be relevant.

For example:

```text
Use OAuthStateService
for GitHub callback
```

→ likely `design.md`.

```text
All external identity providers
must use ExternalIdentity
```

→ potentially ADR.

---

# 14.32 OpenSpec and ADR are complementary

We can have:

```mermaid
graph TD
    C[OpenSpec Change]
    --> D[design.md]

    D --> Q{Decision durable?}

    Q -->|Non| H[Remain in change history]
    Q -->|Oui| ADR[Create / update ADR]
```

The design records:

```text
la décision dans le contexte du change.
```

The ADR extracts:

```text
la décision architecturale durable.
```

---

# 14.33 OpenSpec vs GitHub Spec Kit

We now arrive at the most direct comparison.

**GitHub Spec Kit** is currently an open source toolkit for Spec-Driven Development with AI agents. Its README describes a process where the specification defines the **what** before the **how**, followed by multi-step refinement rather than single-pass code generation. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

We therefore have:

```text
OpenSpec
```

and:

```text
Spec Kit
```

which clearly belong to the same family:

```text
Spec-Driven Development
pour agents IA.
```

---

# 14.34 Current Spec Kit workflow

The base workflow currently documented by Spec Kit includes:

```text
constitution
    ↓
specify
    ↓
plan
    ↓
tasks
    ↓
implement
```

The command:

```text
/speckit.constitution
```

establishes the project's principles and rules.

Then:

```text
/speckit.specify
```

formalizes what we want to build.

Next:

```text
/speckit.plan
```

produces the technical approach.

Then:

```text
/speckit.tasks
```

breaks down the work.

Finally:

```text
/speckit.implement
```

carries out the implementation. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

We can represent:

```mermaid
graph LR
    C[Constitution]
    --> S[Specify]
    --> P[Plan]
    --> T[Tasks]
    --> I[Implement]
```

---

# 14.35 Spec Kit also has quality commands

The current version also documents:

```text
/speckit.clarify
```

to clarify under-specified areas,

```text
/speckit.analyze
```

to examine consistency and coverage between artifacts,

and:

```text
/speckit.checklist
```

to generate quality checklists for Requirements. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

It also currently has:

```text
/speckit.converge
```

who compares code, spec, plan, and tasks, then adds the remaining work to the tasks. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

---

# 14.36 First similarity: What / How / Tasks / Implementation

OpenSpec:

```text
proposal
    ↓
specs
    ↓
design
    ↓
tasks
    ↓
implementation
```

Spec Kit:

```text
specify
    ↓
plan
    ↓
tasks
    ↓
implement.
```

Both explicitly separate:

```text
WHAT
```

from:

```text
HOW.
```

OpenSpec currently formalizes its workflow as `proposal → specs → design → tasks → implement`, with the possibility to go back and modify artifacts. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

Spec Kit also states that `/speckit.specify` should remain focused on the what and why, while `/speckit.plan` handles stack and architecture choices. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

---

# 14.37 Second similarity: agent-agnostic

Both projects aim to work with numerous agents.

OpenSpec claims to work with over thirty different assistants. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

Spec Kit also documents over thirty agent, CLI, and IDE assistant integrations. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

Thus, in both cases:

```text
Project workflow
    ↓
multiple AI agents.
```

---

# 14.38 Structural difference: current source of truth

OpenSpec has a very explicit central concept:

```text
openspec/specs/
    ↓
CURRENT TRUTH
```

and:

```text
openspec/changes/
    ↓
PROPOSED MODIFICATIONS.
```

Then:

```text
archive
    ↓
merge deltas into current truth.
```

This is one of the five fundamental concepts defined in its documentation. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

This results in:

```text
Spec N
+
Delta
=
Spec N+1.
```

---

# 14.39 Delta Specs are particularly characteristic of OpenSpec

OpenSpec explicitly asks for:

```text
ADDED
MODIFIED
REMOVED
```

rather than:

```text
réécrire toute la spec.
```

Its documentation presents this mechanism as what allows for properly describing modifications to an existing system. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

We can represent:

```mermaid
graph LR
    S[Current Spec]
    --> M[Delta]
    --> N[New Current Spec]
```

This concept of:

```text
source de vérité fonctionnelle évolutive
+
deltas
```

is at the heart of the OpenSpec model.

---

# 14.40 Spec Kit currently emphasizes the feature

The main workflow documented by Spec Kit starts with a specification of what we want to build, then creates the plan, tasks, and implementation. It also introduces an **upstream project constitution**. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

We can therefore simplify pedagogically:

```text
OpenSpec
    ↓
current system
+
change
+
delta
```

```text
Spec Kit
    ↓
project principles
+
feature specification
+
implementation plan.
```

This phrasing describes a difference in emphasis in the currently documented models; it does not mean that one is limited to existing projects and the other to new projects.

---

# 14.41 Spec Kit's Constitution

A particularly interesting concept in Spec Kit is:

```text
/speckit.constitution.
```

It serves to establish:

```text
principes de code
standards de tests
UX
performance
règles de développement.
```

and guides subsequent development. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

Conceptually, this resembles a combination of:

```text
AGENTS.md
+
openspec/config.yaml
+
standards d’architecture.
```

but with an explicit place in the Spec Kit workflow.

---

# 14.42 Example of Constitution

```text
All public APIs must be backwards compatible.

Every feature must include automated tests.

Security-sensitive changes require explicit threat analysis.

Prefer existing dependencies to adding new ones.
```

These are:

```text
des principes du projet
```

and not:

```text
les Requirements d’une feature particulière.
```

The distinction closely resembles the one we've already made between:

```text
contexte global
```

and:

```text
contrat fonctionnel local.
```

---

# 14.43 Spec Kit is currently highly extensible

The current version of Spec Kit also offers:

```text
extensions
presets
bundles
project-local overrides.
```

Extensions add new commands or phases, while presets modify existing templates and workflows; bundles group multiple components into role- or team-oriented configurations. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

We therefore have a rather role-oriented architecture:

```text
toolkit de workflow SDD personnalisable.
```

---

# 14.44 OpenSpec favors a lightweight agreement layer

OpenSpec describes itself as:

```text
a lightweight agreement layer.
```

Its core concepts remain intentionally few:

```text
current specs
change
delta specs
artifacts
archive.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

This gives two overlapping philosophies with different emphases:

```text
OpenSpec
    ↓
lightweight agreement
+
explicit evolution of truth
```

```text
Spec Kit
    ↓
structured and extensible
SDD development toolkit.
```

---

# 14.45 Conceptual Comparison: OpenSpec / Spec Kit

|Dimension|OpenSpec|GitHub Spec Kit|
|---|---|---|
|SDD|Yes|Yes|
|Multiple agents|Yes|Yes|
|Specification before code|Yes|Yes|
|Separation of What/How|Specs/Design|Specify/Plan|
|Tasks|Yes|Yes|
|Implementation workflow|`apply`|`implement`|
|Explicit current functional state|`openspec/specs/`|Workflow more artifact-focused|
|Native Delta Specs|Yes, central concept|Not the central concept in the workflow README|
|Archive re-integrating deltas|Yes|Different model|
|Project-wide principles|`config.yaml` / rules|Explicit constitution|
|Dedicated clarification|`explore`, review, workflow|`clarify`|
|Cross-artifact analysis|`verify` in Expanded workflow|`analyze`, `converge`|
|Extensions/presets/bundles|Customizable schemas/workflows|Very explicit system of extensions, presets, and bundles|

The elements regarding Spec Kit's current workflow are those documented in its current README; its command and extension system is actively evolving, so you should check the version installed in a real project. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

---

# 14.46 OpenSpec or Spec Kit?

The answer shouldn't be:

```text
X est objectivement meilleur.
```

Instead, look at:

```text
le modèle mental
qui correspond le mieux au projet.
```

OpenSpec will feel particularly natural if you like thinking:

```text
Voici ce qui est actuellement vrai.

Voici le changement proposé.

Voici son delta.

Intégrons-le à la vérité.
```

Spec Kit will feel particularly natural if you like thinking:

```text
Voici nos principes.

Spécifions la feature.

Planifions-la.

Décomposons-la.

Implémentons-la.
```

Both are contemporary SDD approaches designed to structure agent work rather than let them produce code from vague, simple requests. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.47 Can OpenSpec and Spec Kit be combined?

Technically, nothing prevents you from drawing inspiration from one framework into the other.

Running two complete SDD frameworks in parallel for the same change risks producing the following duplication.

```text
spec OpenSpec
+
spec Spec Kit

design OpenSpec
+
plan Spec Kit

tasks OpenSpec
+
tasks Spec Kit.
```

We then create:

```text
deux sources de vérité.
```

This would generally be a bad idea.

It's better to choose:

```text
un workflow SDD principal
```

and then optionally import:

```text
des pratiques intéressantes
de l’autre.
```

For example:

```text
OpenSpec
+
une constitution inspirée de Spec Kit
```

or:

```text
Spec Kit
+
des principes de Delta Specs
pour gérer l’évolution.
```

---

# 14.48 OpenSpec vs GitHub Issue

An issue can say:

```text
Bug:
disabled users can reset passwords.
```

It's excellent for:

```text
tracking
discussion
assignation
priorité
labels
milestones.
```

But it's not automatically:

```text
la source normative du comportement futur.
```

We can use:

```text
Issue
    ↓
Pourquoi ce travail existe-t-il ?

OpenSpec Change
    ↓
Quel comportement voulons-nous ?

PR
    ↓
Quelle implémentation proposons-nous ?
```

---

# 14.49 Issues and proposals may seem redundant

Consider:

```text
Issue #142
Add GitHub authentication.
```

Then:

```text
proposal.md
Add GitHub authentication.
```

If both contain exactly three words:

```text
nous avons de la duplication.
```

The proposal must add different value:

```text
intent
scope
non-goals
affected capabilities
impact.
```

The issue remains the work management mechanism.

The change remains:

```text
l’unité sémantique versionnée
du changement.
```

---

# 14.50 OpenSpec vs Pull Request

Same distinction:

```text
Pull Request
    ↓
proposition de modification Git
+
espace de review.
```

```text
OpenSpec
    ↓
description structurée
du comportement et de l’intention.
```

Both are highly complementary.

```mermaid
graph LR
    I[Issue]
    --> O[OpenSpec Change]
    --> PR[Pull Request]
    --> M[Merge]
```

---

# 14.51 OpenSpec vs TDD

Even though TDD wasn't in our initial list, it's useful to position it.

Test-Driven Development (TDD) typically follows a classic loop:

```text
Red
    ↓
Green
    ↓
Refactor.
```

TDD primarily addresses:

```text
Comment piloter la conception
et l’implémentation par les tests ?
```

OpenSpec addresses:

```text
Quel comportement avons-nous décidé
et comment cette évolution
s’inscrit-elle dans le projet ?
```

We can perfectly do:

```text
OpenSpec Requirement
    ↓
Scenario
    ↓
TDD
    ↓
Test failing
    ↓
Implementation
    ↓
Refactor.
```

---

# 14.52 OpenSpec vs OpenAPI

The distinction is similar with OpenAPI.

OpenAPI notably represents:

```text
paths
HTTP methods
schemas
parameters
responses.
```

OpenSpec can represent:

```text
la règle métier
qui détermine quand
ces réponses sont produites.
```

Example:

### OpenAPI

```text
POST /users

201
409
400
```

### OpenSpec

```markdown
### Requirement: Unique Email

The system SHALL reject
creation of an active user
when the normalized email address
belongs to another active user.
```

Both are complementary:

```text
OpenAPI
    ↓
interface machine

OpenSpec
    ↓
comportement métier.
```

---

# 14.53 OpenSpec vs UML / Mermaid

A UML or Mermaid diagram can represent:

```text
architecture
séquences
états
relations
classes
composants.
```

It primarily answers:

```text
Comment représenter visuellement
une structure ou une interaction ?
```

OpenSpec answers:

```text
Que doit garantir le système
et comment évolue ce contrat ?
```

An OpenSpec `design.md` can therefore perfectly contain:

```mermaid
sequenceDiagram
    User->>GitHub: Authenticate
    GitHub->>TaskForge: Callback
    TaskForge->>IdentityStore: Resolve identity
    TaskForge->>SessionService: Create session
```

We do not have:

```text
OpenSpec vs Mermaid.
```

We have:

```text
OpenSpec
    +
Mermaid.
```

---

# 14.54 Global Classification

We can now classify the approaches.

| Tool / approach | Primary question |
|---|---|
| Prompt | What do I want to ask right now? |
| `AGENTS.md` | How should the agent work here? |
| `CLAUDE.md` | What context and instructions should Claude maintain? |
| OpenSpec | What behavior is true and how do we want it to evolve? |
| BDD | How to discover and illustrate behavior with examples? |
| Cucumber | How to make certain examples executable? |
| ADR | Why did we make this architectural decision? |
| README / docs | How to understand, use, or exploit the software? |
| Issue | What work do we need to track? |
| Pull Request | What changes are we proposing to integrate? |
| Git | How have the files evolved? |
| Spec Kit | How to structure a complete SDD workflow around agents? |
| OpenAPI | What HTTP/API contract are we exposing? |
| Tests | How to automatically verify behavior? |
| Mermaid / UML | How to visualize structure or interactions? |

---

# 14.55 A Complete Documentation Architecture

We can imagine:

```text
project/
│
├── README.md
│
├── AGENTS.md
│
├── CLAUDE.md
│
├── docs/
│   ├── user/
│   ├── operations/
│   ├── architecture/
│   └── adr/
│
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   └── changes/
│
├── src/
└── tests/
```

Each layer has a responsibility.

```mermaid
graph TD
    R[Repository]

    R --> AG[AGENTS.md]
    R --> CL[CLAUDE.md]
    R --> OS[OpenSpec]
    R --> DOC[docs]
    R --> ADR[ADR]
    R --> C[Code]
    R --> T[Tests]

    AG --> X1[Agent working rules]
    CL --> X2[Claude-specific context]

    OS --> X3[Behavior + changes]

    ADR --> X4[Architecture decisions]
    DOC --> X5[Human documentation]

    T --> X6[Executable verification]
    C --> X7[Implementation]
```

---

# 14.56 Complete Example: Where to Place Each Piece of Information?

Take our GitHub integration.

### Information

```text
Use pytest.
```

→ `AGENTS.md` / `CLAUDE.md`.

### Information

```text
Unknown GitHub identities
must not create accounts.
```

→ OpenSpec Requirement.

### Information

```text
Use a dedicated external identity abstraction
for all future providers.
```

→ potentially ADR.

### Information

```text
GitHub callback resolves identity
before calling SessionService.
```

→ `design.md`.

### Information

```text
Given a disabled account,
when GitHub authentication succeeds,
then TaskForge rejects authentication.
```

→ OpenSpec Scenario, possibly an automated BDD scenario.

### Information

```text
Click "Continue with GitHub".
```

→ user documentation.

### Information

```text
Implement identity lookup.
```

→ `tasks.md`.

### Information

```text
Fixes #142.
```

→ Pull Request / Issue.

This simple classification eliminates much duplication.

---

# 14.57 The Principle of the Appropriate Source

We can define:

```text
ONE FACT
    ↓
ONE AUTHORITATIVE PLACE.
```

This does not mean that information cannot ever be mentioned elsewhere.

But it must be known:

```text
où se trouve sa version normative.
```

For example:

```text
Session timeout = 30 min
```

can be mentioned in:

```text
user documentation
```

but the normative rule can remain:

```text
openspec/specs/authentication/spec.md.
```

---

# 14.58 Anti-pattern: Using `AGENTS.md` as Business Specification

Bad:

```markdown
# AGENTS.md

## Business Rules

- Users can pay by card.
- Sessions expire after 30 minutes.
- Disabled users cannot login.
- Refunds are allowed for 30 days.
- Orders over €100 ship free.
...
```

After a few years:

```text
AGENTS.md
```

contains the entire product.

The agent's instruction file has become:

```text
une deuxième base de specs.
```

We have:

```text
duplication
+
context inflation
+
drift.
```

---

# 14.59 Anti-pattern: Using OpenSpec as `AGENTS.md`

The opposite excess would be:

```markdown
### Requirement: Testing

The coding agent SHALL run pytest
before completing every task.
```

This is not:

```text
un comportement du logiciel.
```

This is:

```text
une instruction de développement.
```

It belongs more to:

```text
à AGENTS.md
CLAUDE.md
CI
ou une règle OpenSpec de génération
```

depending on the need.

---

# 14.60 Anti-pattern: Turning Everything into ADR

A team might want to create:

```text
ADR-001 Use Python

ADR-002 Add Button

ADR-003 Rename Function

ADR-004 Use List

ADR-005 Add GitHub Login
```

The ADR then loses its meaning.

ADR is most useful for:

```text
les décisions architecturalement significatives.
```

([Architectural Decision Records](https://adr.github.io/?utm_source=chatgpt.com "Architectural Decision Records"))

OpenSpec design can absorb more localized decisions related to change.

---

# 14.61 Anti-pattern: Turning Everything into BDD

Similarly:

```gherkin
Scenario: Internal repository calls database
Given repository X
When method Y executes
Then SQL query Z is used
```

This scenario describes:

```text
l’implémentation.
```

Not:

```text
le comportement métier.
```

The Cucumber documentation specifically recommends formulating scenarios at the level of expected behavior rather than technical details. ([cucumber.io](https://cucumber.io/docs/bdd/better-gherkin/?utm_source=chatgpt.com "Writing better Gherkin"))

---

# 14.62 Anti-pattern: Using two SDD frameworks as two truths

Bad:

```text
OpenSpec spec
    ↓
behavior A

Spec Kit spec
    ↓
behavior B.
```

Then:

```text
Quel document l’agent doit-il croire ?
```

The coexistence of frameworks is only interesting if:

```text
leurs responsabilités sont clairement séparées.
```

Otherwise:

```text
une seule source SDD principale
```

is generally preferable.

---

# 14.63 How to choose the tool?

We can build a decision tree.

```mermaid
flowchart TD
    A[Information à conserver]

    A --> B{Concerne le comportement du produit ?}

    B -->|Oui| C[OpenSpec]

    B -->|Non| D{Concerne la manière dont l'agent travaille ?}

    D -->|Oui| E[AGENTS.md / CLAUDE.md]

    D -->|Non| F{Décision architecturale durable ?}

    F -->|Oui| G[ADR]

    F -->|Non| H{Exemple métier destiné à la découverte/test ?}

    H -->|Oui| I[BDD / Cucumber]

    H -->|Non| J{Utilisation/exploitation ?}

    J -->|Oui| K[Documentation]

    J -->|Non| L[Design / issue / task / code comment]
```

---

# 14.64 How to choose between OpenSpec and simple prompt?

```mermaid
flowchart TD
    A[Modification]

    A --> B{Comportement observable change ?}

    B -->|Non| P[Prompt / code workflow normal]

    B -->|Oui| C{Changement trivial et évident ?}

    C -->|Oui| P
    C -->|Non| O[OpenSpec]

    O --> D{Besoin ambigu ?}
    D -->|Oui| E[Explore first]
    D -->|Non| F[Propose]
```

This logic aligns well with OpenSpec's recommendation to reserve the formal workflow for changes where agreement actually adds value. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md "OpenSpec/docs/faq.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.65 How to choose between `design.md` and ADR?

```mermaid
flowchart TD
    D[Décision technique]

    D --> Q{Impact limité au change ?}

    Q -->|Oui| OS[design.md]

    Q -->|Non| R{Architecturalement significative et durable ?}

    R -->|Oui| ADR[ADR]
    R -->|Non| DOC[Design / docs]
```

---

# 14.66 How to choose between Scenario OpenSpec and BDD?

```text
OpenSpec Scenario
```

If you primarily want to:

```text
rendre le Requirement concret
et persistent dans la spec.
```

BDD/Cucumber becomes particularly interesting if you want to:

```text
faire de la découverte collaborative
```

and/or:

```text
automatiser l’exemple
comme test d’acceptation.
```

Both can represent the same business example at different stages of the process. Cucumber specifically considers examples as a central element of BDD discovery. ([cucumber.io](https://cucumber.io/docs/?utm_source=chatgpt.com "Introduction"))

---

# 14.67 Recommended architecture for an agent-based project

We can propose the following distribution.

```text
AGENTS.md
    ↓
règles générales multi-agent

CLAUDE.md
    ↓
compléments propres à Claude

openspec/config.yaml
    ↓
contexte/règles propres
au workflow OpenSpec

openspec/specs/
    ↓
comportement actuel

openspec/changes/
    ↓
travail comportemental en cours

docs/adr/
    ↓
décisions architecturales durables

docs/
    ↓
guides humains

tests/
    ↓
preuves automatisées

Git
    ↓
histoire des fichiers.
```

We obtain a truly:

```text
architecture de la connaissance.
```

---

# 14.68 Overview

```mermaid
graph TD
    H[Humain]

    H --> ISSUE[Issue / Need]

    ISSUE --> OS[OpenSpec Change]

    AG[AGENTS.md] --> AI[Agent]
    CL[CLAUDE.md] --> AI
    OS --> AI

    ADR[ADR] --> AI
    DOC[Docs] --> AI

    AI --> CODE[Code]
    AI --> TEST[Tests]

    OS --> TEST
    BDD[BDD Examples] --> TEST

    CODE --> PR[Pull Request]
    TEST --> PR
    OS --> PR

    PR --> G[Git]
```

Each mechanism enriches the context without necessarily duplicating the responsibility of others.

---

# 14.69 Final comparison table

| Approach | Durable | Versionable | Behavior-oriented | Agent-oriented | Architecture-oriented | Executable |
| --- | --: | --: | --: | --: | --: | --: |
| Prompt | Weakly | No by default | Possible | Yes | Possible | No |
| `AGENTS.md` | Yes | Yes | Not primarily | Yes | Partially | No |
| `CLAUDE.md` | Yes | Yes | Not primarily | Yes, Claude | Partially | No |
| OpenSpec | Yes | Yes | **Yes** | **Yes** | Via design | Not directly |
| BDD/Gherkin | Yes | Yes | **Yes** | Not specifically | No | Potentially |
| Cucumber | Yes | Yes | Yes | Not specifically | No | **Yes** |
| ADR | Yes | Yes | Indirectly | Not specifically | **Yes** | No |
| README/docs | Yes | Yes | Possible | Possible | Possible | No |
| Tests | Yes | Yes | Yes | Not specifically | Indirectly | **Yes** |
| Spec Kit | Yes | Yes | **Yes** | **Yes** | Via plan | Agent-based workflow |

---

# 14.70 There is no pyramid where OpenSpec sits at the top

A bad way to present this chapter would be:

```text
OpenSpec
>
BDD
>
ADR
>
Docs
>
Prompt.
```

This doesn't make sense.

They represent:

```text
des dimensions différentes.
```

We can rather represent:

```mermaid
graph TD
    P[Projet logiciel]

    P --> WHAT[WHAT]
    P --> HOW[HOW]
    P --> WHY[WHY]
    P --> WORK[HOW TO WORK]
    P --> VERIFY[HOW TO VERIFY]
    P --> USE[HOW TO USE]

    WHAT --> OS[OpenSpec]
    HOW --> DESIGN[Design]
    WHY --> ADR[ADR]
    WORK --> AG[AGENTS / CLAUDE]
    VERIFY --> BDD[BDD / Tests]
    USE --> DOC[Documentation]
```

---

# 14.71 The same information can traverse multiple artifacts

Consider:

```text
Les comptes désactivés
ne peuvent pas s’authentifier.
```

### BDD Discovery

```text
Et si le compte est désactivé ?
```

↓

### OpenSpec

```markdown
The system SHALL reject authentication
for a disabled account.
```

↓

### Scenario

```text
GIVEN disabled user
WHEN valid credentials
THEN reject.
```

↓

### Test

```python
test_disabled_user_cannot_login()
```

↓

### User documentation

```text
Votre compte désactivé
ne permet plus la connexion.
```

We are not necessarily facing:

```text
une duplication inutile.
```

Each representation has:

```text
un public
+
un rôle
+
un niveau.
```

---

# 14.72 The problem arises when two artifacts are normative for the same thing

If:

```text
OpenSpec
    ↓
timeout = 30
```

and:

```text
AGENTS.md
    ↓
timeout = 60
```

and:

```text
README
    ↓
timeout = 45
```

then:

```text
personne ne sait quelle valeur est vraie.
```

We must define:

```text
OpenSpec
    ↓
source normative du comportement.
```

The other documents:

```text
référencent
ou expliquent.
```

---

# 14.73 The principle of separation of document concerns

We can apply to documents the same principle as to software:

```text
Separation of Concerns.
```

Instead of a single file:

```text
PROJECT-EVERYTHING.md
```

containing:

```text
instructions agent
requirements
architecture
tests
user guide
deployment.
```

we separate:

```text
Agent Instructions
Behavior
Architecture
Verification
Usage
Operations.
```

This separation facilitates:

```text
la recherche
la maintenance
la sélection du contexte
les agents IA.
```

---

# 14.74 OpenSpec in this architecture

OpenSpec occupies a very specific place:

```text
Current behavior
+
Proposed behavioral evolution
+
Change-level intent
+
Change-level design
+
Change-level implementation plan.
```

Its strongest specificity is probably the couple:

```text
CURRENT SPECS
+
DELTA CHANGES.
```

It's this model that allows reasoning:

```text
Spec N
+
Change
=
Spec N+1.
```

The model is explicitly central in the current OpenSpec documentation. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.75 Summary: Prompt

```text
PROMPT
    ↓
Interaction immédiate
```

Use for:

```text
demander
explorer
corriger
piloter.
```

Not necessarily sufficient for:

```text
conserver durablement
des décisions complexes.
```

---

# 14.76 Summary: `AGENTS.md`

```text
AGENTS.md
    ↓
Instructions durables pour l’agent
```

Use for:

```text
build
tests
lint
conventions
workflow
règles de contribution
do / don't.
```

Codex reads these files before work begins and takes into account global scope instructions followed by project-specific instructions according to its directory hierarchy. ([OpenAI Developers](https://developers.openai.com/codex/agent-configuration/agents-md "Custom instructions with AGENTS.md | ChatGPT Learn"))

---

# 14.77 Summary: `CLAUDE.md`

```text
CLAUDE.md
    ↓
Contexte persistant Claude Code
```

Use for:

```text
conventions
architecture de projet
commandes
workflow
instructions Claude.
```

Claude Code loads these files as session context; Anthropic recommends keeping them focused on information that needs to be repeatedly known. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

---

# 14.78 Summary: OpenSpec

```text
OpenSpec
    ↓
Contrat comportemental évolutif
```

Use for:

```text
Requirements
Scenarios
changes
deltas
design
tasks
archive.
```

Its current model is based on specs as truth, changes as work units, and deltas as descriptions of evolution. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 14.79 Summary: BDD

```text
BDD
    ↓
Discovery
Collaboration
Examples
```

Use for:

```text
faire émerger les règles
discuter des cas limites
construire un langage partagé
définir des exemples métier.
```

Cucumber currently emphasizes these three dimensions rather than focusing solely on test automation. ([cucumber.io](https://cucumber.io/docs/?utm_source=chatgpt.com "Introduction"))

---

# 14.80 Summary: ADR

```text
ADR
    ↓
Décision architecturale durable
```

Use for:

```text
Context
Decision
Rationale
Consequences
Alternatives.
```

ADR is specifically designed to preserve important architectural decisions and their consequences. ([Architectural Decision Records](https://adr.github.io/?utm_source=chatgpt.com "Architectural Decision Records"))

---

# 14.81 Summary: Spec Kit

```text
Spec Kit
    ↓
Toolkit SDD complet et extensible
```

The current workflow particularly highlights:

```text
constitution
specify
plan
tasks
implement
```

with additional commands for clarification, analysis, and checklists. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

---

# 14.82 Checklist: Where to place new information?

When information appears during development, we ask:

```text
1. Définit-elle un comportement observable ?
```

Yes:

```text
OpenSpec spec.
```

```text
2. Concerne-t-elle uniquement
la manière de réaliser le change ?
```

Yes:

```text
design.md.
```

```text
3. Est-ce une décision architecturale
durable et transverse ?
```

Yes:

```text
ADR.
```

```text
4. Est-ce une règle récurrente
sur la manière dont l’agent doit travailler ?
```

Yes:

```text
AGENTS.md / CLAUDE.md.
```

```text
5. Est-ce une étape restante
du change ?
```

Yes:

```text
tasks.md.
```

```text
6. Est-ce un exemple métier concret ?
```

Yes:

```text
Scenario OpenSpec
et éventuellement BDD.
```

```text
7. Est-ce une explication
pour l’utilisateur ou l’opérateur ?
```

Yes:

```text
docs/.
```

---

# 14.83 Final example of classification

During a change, we discover:

```text
"Les utilisateurs désactivés
ne doivent jamais pouvoir s’authentifier."
```

→ `spec.md`.

Then:

```text
"Le service d’authentification
doit utiliser SessionService."
```

→ `design.md`.

Then:

```text
"Tous les services d’identité
de l’entreprise utilisent désormais
ExternalIdentity."
```

→ potentially ADR.

Then:

```text
"Après toute modification de auth/,
exécuter pytest tests/auth."
```

→ `AGENTS.md` / `CLAUDE.md`.

Then:

```text
"Ajouter le test du compte désactivé."
```

→ `tasks.md`.

Then:

```text
"Pour vous connecter avec GitHub,
cliquez sur Continuer avec GitHub."
```

→ user documentation.

Each piece of information thus has:

```text
sa maison naturelle.
```

---

# 14.84 The true ecosystem of Spec-Driven Development

We can finally see SDD not as a single tool but as an ecosystem.

```mermaid
graph TD
    INTENT[Intent]

    INTENT --> DISC[BDD / discussion]
    DISC --> SPEC[OpenSpec]

    RULES[AGENTS.md / CLAUDE.md]
    --> AGENT[AI Agent]

    SPEC --> AGENT

    ADR[Architecture Decisions]
    --> AGENT

    AGENT --> CODE[Code]
    AGENT --> TEST[Tests]

    TEST --> VERIFY[Verification]
    SPEC --> VERIFY

    CODE --> DOC[Documentation]
    SPEC --> DOC

    CODE --> GIT[Git]
    TEST --> GIT
    SPEC --> GIT
    ADR --> GIT
```

Effective Spec-Driven Development therefore relies less on:

```text
un fichier magique
```

than on:

```text
une organisation cohérente
de la connaissance.
```

---

# Conclusion

OpenSpec is neither:

```text
un remplacement de Git
```

nor:

```text
un remplacement de BDD
```

nor:

```text
un remplacement d’AGENTS.md
```

nor:

```text
un remplacement de CLAUDE.md
```

nor:

```text
un remplacement des ADR
```

nor:

```text
un remplacement de la documentation.
```

It occupies a unique position:

```text
décrire le comportement actuel
+
décrire explicitement son évolution
+
organiser le change
qui permettra cette évolution.
```

Its current model can be summarized as:

```text
CURRENT SPECS
      +
CHANGE
      +
DELTA SPECS
      ↓
IMPLEMENTATION
      ↓
ARCHIVE
      ↓
NEW CURRENT SPECS
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md "OpenSpec/docs/overview.md at main · Fission-AI/OpenSpec · GitHub"))

`AGENTS.md` and `CLAUDE.md` primarily address:

```text
Comment l’agent doit-il travailler ?
```

Current documentation for Codex and Claude Code both present them as persistent context and instruction mechanisms specific to agent work. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory "How Claude remembers your project - Claude Code Docs"))

BDD aligns more with:

```text
Comment découvrir,
discuter et illustrer
le comportement ?
```

([cucumber.io](https://cucumber.io/docs/?utm_source=chatgpt.com "Introduction"))

ADR responses address:

```text
Pourquoi avons-nous pris
cette décision architecturale ?
```

([Architectural Decision Records](https://adr.github.io/?utm_source=chatgpt.com "Architectural Decision Records"))

GitHub Spec Kit, like OpenSpec, belongs to the family of Spec-Driven Development frameworks for AI agents. Its current workflow revolves around project setup, specification, planning, tasks, and implementation, with an extension and preset system allowing significant method customization. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

Therefore, good architecture does not consist in choosing:

```text
UN outil pour tout.
```

It consists in building:

```text
une source claire
pour chaque type de connaissance.
```

We can ultimately summarize:

```text
AGENTS.md / CLAUDE.md
    ↓
HOW THE AGENT SHOULD WORK

OpenSpec
    ↓
WHAT THE SYSTEM SHOULD DO

BDD
    ↓
HOW WE DISCOVER AND ILLUSTRATE BEHAVIOR

ADR
    ↓
WHY THE ARCHITECTURE IS THIS WAY

Design
    ↓
HOW THIS CHANGE WILL BE BUILT

Tasks
    ↓
WHAT WORK REMAINS

Tests
    ↓
HOW WE VERIFY IT

Documentation
    ↓
HOW HUMANS USE AND UNDERSTAND IT

Git
    ↓
HOW ALL OF IT EVOLVED
```

The next chapter can now proceed to the final practical implementation with **# 15. Final Project**, where the student will start from an existing application, define and have an evolution implemented with OpenSpec, then provide the specs, change, code, tests, verification, and critical analysis of the work performed by the AI agent.

---

# 15. Final project — Manage a software change from start to finish with OpenSpec

This final project aims to put into practice all the concepts studied in the course:

```text
Spec-Driven Development
OpenSpec
Requirements
Scenarios
Delta Specs
Brownfield
Design
Tasks
Agents IA
Git
Tests
Verification
Archive
```

The goal is not simply:

```text
d’utiliser OpenSpec
```

nor:

```text
de faire générer du code
par un agent IA.
```

The goal is to demonstrate that the student can transform:

```text
un besoin fonctionnel
```

into:

```text
une évolution maîtrisée,
explicite,
versionnée
et vérifiable
du logiciel.
```

The project must therefore showcase the entire workflow:

```mermaid
flowchart LR
    A[Besoin]
    --> B[Exploration]
    --> C[Specification]
    --> D[Design]
    --> E[Tasks]
    --> F[Implementation]
    --> G[Tests]
    --> H[Verification]
    --> I[Archive]
```

OpenSpec is particularly well-suited for this type of exercise: its current workflow organizes work around existing specs, a change, its artifacts, then implementation and archiving. On an existing project, it recommends incremental adoption rather than pre-documenting the entire application. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

---

## 15.1 Pedagogical Objectives

By the end of the project, the student should be able to:

```text
analyser un besoin
```

and identify:

```text
ce qui est décidé
ce qui ne l’est pas
ce qui doit être demandé
ce qui peut être laissé à l’implémentation.
```

They should be able to distinguish:

```text
WHY
    ↓
proposal.md

WHAT
    ↓
specs/

HOW
    ↓
design.md

WORK
    ↓
tasks.md

IMPLEMENTATION
    ↓
code

VERIFICATION
    ↓
tests + review
```

They should also be capable of:

- using OpenSpec on an existing application;
    
- identifying relevant capabilities;
    
- producing observable and testable Requirements;
    
- correctly using Delta Specs;
    
- writing relevant Scenarios;
    
- separating behavior from implementation;
    
- controlling the scope of a change;
    
- getting an AI agent to work from the artifacts;
    
- modifying the artifacts if implementation reveals new constraints;
    
- comparing specs, design, tasks, code, and tests;
    
- analyzing the agent's errors and decisions;
    
- correctly archiving the change.
    

---

# 15.2 The Supporting Project

We will use a fictional application:

```text
TaskForge
```

TaskForge is a collaborative application for managing projects.

It already has:

```text
utilisateurs
authentification
projets
membres de projet
rôles
tâches
```

Its stack is:

```text
Python
FastAPI
PostgreSQL
SQLAlchemy
pytest
```

The organization can be simplified as follows:

```text
taskforge/
├── app/
│   ├── auth/
│   ├── users/
│   ├── projects/
│   ├── memberships/
│   └── tasks/
│
├── tests/
│
├── docs/
│
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   └── changes/
│
└── pyproject.toml
```

The project already exists.

It is therefore a:

```text
Brownfield Project.
```

OpenSpec specifically recommends, in this context, to specify only the necessary part for the current change and then let the specs base gradually enrich itself. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 15.3 Feature to Implement

The product management team describes the following need.

> **Allow a project owner to invite a person to join their project.**

This sentence intentionally constitutes:

```text
un besoin
```

and not:

```text
une specification complète.
```

Therefore, the student must identify the missing decisions.

---

# 15.4 Business Information Provided

After discussion with the business, the following rules are known.

A user with the following role

```text
OWNER
```

on a project can invite a person.

The invitation contains:

```text
l’adresse email invitée
+
le projet
+
le rôle proposé.
```

The roles that can be offered are:

```text
MEMBER
VIEWER
```

A project owner cannot directly invite someone as:

```text
OWNER.
```

An invitation is valid for:

```text
48 heures.
```

It can be:

```text
acceptée
révoquée
expirée.
```

An expired or revoked invitation can no longer be accepted.

The user who accepts the invitation must:

```text
être authentifié
```

and use:

```text
la même adresse email
que celle ayant reçu l’invitation.
```

Acceptance adds the user as a project member with the role specified in the invitation.

The invitation:

```text
ne crée jamais automatiquement
un compte TaskForge.
```

---

# 15.5 Information Deliberately Not Specified

Some decisions are deliberately **not provided**.

For example:

```text
Peut-on avoir plusieurs invitations actives
pour le même email et le même projet ?
```

```text
Que se passe-t-il
si l’utilisateur est déjà membre ?
```

```text
Une invitation acceptée
peut-elle être utilisée une seconde fois ?
```

```text
Un autre OWNER du projet
peut-il révoquer une invitation
créée par un premier OWNER ?
```

```text
Comment l’invitation est-elle transmise ?
```

```text
Le token doit-il apparaître dans les logs ?
```

```text
Comment le token est-il stocké ?
```

The student must categorize these questions into two categories:

```text
Décision fonctionnelle
```

or:

```text
Décision technique.
```

---

# 15.6 First Evaluated Skill: Asking the Right Questions

A poor approach would be:

```text
Besoin
    ↓
Agent
    ↓
"Décide tout."
```

The student must identify ambiguous areas.

For example:

```text
Si l’utilisateur est déjà membre,
que doit faire le système ?
```

This is likely:

```text
d’une décision métier.
```

On the other hand:

```text
Utilisons-nous SHA-256
ou un autre mécanisme
pour représenter le token en base ?
```

is more:

```text
une décision technique.
```

We find:

```text
WHAT ?
    ↓
Spec

HOW ?
    ↓
Design.
```

Current OpenSpec conventions specifically recommend keeping Requirements at the behavioral level and moving library choices, class structures, or mechanisms into the design or tasks. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/openspec-conventions/spec.md?utm_source=chatgpt.com "OpenSpec Conventions Specification"))

---

# 15.7 Business Decisions in the Subject

To ensure all students complete the same exercise, we will ultimately consider the following decisions.

### Existing Invitation

Only one invitation:

```text
ACTIVE
```

can exist for:

```text
project + email.
```

A duplicate attempt is rejected.

### User Already a Member

If the user is already a member of the project:

```text
l’invitation ne peut pas être créée.
```

### Used Invitation

An accepted invitation becomes:

```text
ACCEPTED
```

and can never be accepted again.

### Revocation

Any:

```text
OWNER
```

of the project can revoke an active invitation.

### Non-Existent Account

TaskForge:

```text
ne crée jamais automatiquement
de compte.
```

The user must first create their account normally.

### Email Address

The email of the authenticated account must match:

```text
l’adresse normalisée
de l’invitation.
```

---

# 15.8 Important Constraints

The project must preserve:

```text
le système d’authentification existant
```

and:

```text
le système actuel de membership.
```

Adding invitations must not cause:

```text
une réécriture générale
de l’authentification
```

or:

```text
une refonte complète
des permissions.
```

Therefore, we explicitly define the following as non-goals:

```text
nouveau système d’authentification
nouveau RBAC
invitation de groupes
invitation multi-projets
SSO
nouveau système d’email générique
```

This constraint will help evaluate the student's ability to avoid:

```text
Giant Change
```

and:

```text
Scope Creep.
```

---

# 15.9 Step 1 — Initialize or Inspect OpenSpec

If OpenSpec is not already initialized:

```bash
openspec init
```

After initialization, you will find, among other things:

```text
openspec/
├── specs/
└── changes/
```

where `specs/` represents the behavioral truth source and `changes/` the proposed changes. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

The student must also inspect:

```text
openspec/config.yaml
```

and understand the project rules before starting.

---

# 15.10 Step 2 — Explore the Project

Before specifying:

```text
project-invitations
```

the student must understand:

```text
projects
memberships
users
permissions
authentication.
```

They may use:

```text
/opsx:explore
```

if this workflow is available.

`explore` is designed to analyze an idea, examine the repository, and reflect before formally creating a change. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/explore.md?utm_source=chatgpt.com "OpenSpec/docs/explore.md at main · Fission-AI ..."))

---

# 15.11 Expected Work During Exploration

The student must determine, among other things:

```text
Comment sait-on qu’un utilisateur
est OWNER ?
```

```text
Comment sont représentés
les memberships ?
```

```text
Comment sont normalisées
les adresses email ?
```

```text
Comment sont gérées
les transactions ?
```

```text
Quels tests existent déjà
sur projects et memberships ?
```

```text
Quelles règles existantes
doivent absolument être préservées ?
```

They must produce a synthesis.

Example:

```text
Observation 1:
ProjectMembership représente
le lien user/project.

Observation 2:
OWNER, MEMBER et VIEWER
existent déjà.

Observation 3:
ProjectService centralise
les changements de membership.

Observation 4:
Les routes utilisent
require_project_owner().

Observation 5:
Les emails sont normalisés
par normalize_email().
```

---

# 15.12 Attention: Observation ≠ Requirement

The student must explicitly distinguish:

```text
ce que le code fait
```

from:

```text
ce que le système doit garantir.
```

For example, if the code contains:

```python
email = email.lower()
```

this constitutes:

```text
une observation.
```

It must also be determined whether:

```text
la comparaison normalisée des emails
```

actually constitutes:

```text
une règle fonctionnelle.
```

This distinction is particularly important in Brownfield.

---

# 15.13 Step 3 — Identify Capabilities

The change likely affects:

```text
projects
```

and:

```text
memberships.
```

The student may optionally decide to create a capability:

```text
project-invitations
```

if this concept represents a sufficiently autonomous domain.

This decision must be justified.

We do not want:

```text
specs/
├── invitation-button/
├── invitation-token/
├── invitation-email/
└── invitation-database-row/
```

because these names represent more:

```text
des éléments d’implémentation
```

than:

```text
des capabilities.
```

---

# 15.14 Step 4 — Build or Complete the Baseline

If:

```text
memberships
```

has not yet been specified, the student must produce a minimal baseline of necessary behaviors.

For example:

```markdown
# Project Memberships

## Requirements

### Requirement: Project Ownership

The system SHALL identify
one or more project members
with the OWNER role.

### Requirement: Project Membership

The system SHALL associate
a registered user
with a project and a project role.
```

Do not document:

```text
tous les comportements
de TaskForge.
```

Only document:

```text
la tranche nécessaire
au changement.
```

This is exactly the brownfield-first approach recommended by OpenSpec. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 15.15 Step 5 — Create the Change

The change may be named:

```text
add-project-invitations
```

With the Core path:

```text
/opsx:propose add-project-invitations
```

The current workflow `/opsx:propose` is the quick path to produce planning artifacts before implementation. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

We expect:

```text
openspec/
└── changes/
    └── add-project-invitations/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
```

---

# 15.16 Deliverable 1 — `proposal.md`

The `proposal.md` must explain:

```text
WHY
```

and:

```text
SCOPE.
```

A minimal proposal might contain:

```markdown
# Proposal: Add Project Invitations

## Intent

Allow project owners to invite
existing or future TaskForge users
to join a project with a predefined role.

The invitation mechanism must preserve
the existing project membership model
and must not create TaskForge accounts automatically.

## Scope

In scope:

- create project invitations;
- invite by email;
- invite as MEMBER or VIEWER;
- accept an invitation;
- revoke an active invitation;
- expire invitations after 48 hours;
- create membership after valid acceptance.

## Out of Scope

- automatic TaskForge account creation;
- inviting users as OWNER;
- group invitations;
- invitations spanning several projects;
- redesign of project permissions;
- redesign of authentication.
```

The student must not copy this proposal verbatim.

They must adapt it:

```text
à l’architecture
et au comportement réel
du projet fourni.
```

---

# 15.17 Deliverable 2 — Delta Specs

The core of the evaluation will focus on:

```text
les Requirements
```

and:

```text
les Scenarios.
```

The delta must describe:

```text
uniquement ce qui change.
```

This is precisely the role of OpenSpec Delta Specs, which express additions, modifications, and deletions relative to existing behavior. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 15.18 Example of Requirement: Invitation Creation

```markdown
## ADDED Requirements

### Requirement: Project Invitation Creation

The system SHALL allow a project OWNER
to invite a non-member email address
to join the project
with either the MEMBER or VIEWER role.

#### Scenario: OWNER creates a MEMBER invitation

- GIVEN an authenticated user
- AND the user is an OWNER of the project
- AND the invited email is not already associated
  with a project member
- AND no active invitation exists
  for that project and email
- WHEN the user creates a MEMBER invitation
- THEN an active invitation SHALL be created
- AND the invitation SHALL target that project
- AND the proposed role SHALL be MEMBER
```

---

# 15.19 Example of Negative Scenario

```markdown
#### Scenario: Non-owner attempts to invite

- GIVEN an authenticated project MEMBER
- WHEN the user attempts to create
  an invitation for the project
- THEN the invitation SHALL be rejected
- AND no invitation SHALL be created
```

The student must show they did not merely:

```text
du happy path.
```

---

# 15.20 Requirement: Authorized Roles

```markdown
### Requirement: Invitation Role

A project invitation SHALL designate
either the MEMBER or VIEWER role.

#### Scenario: Attempt to invite as OWNER

- GIVEN an authenticated project OWNER
- WHEN the user attempts to create
  an invitation with the OWNER role
- THEN the invitation SHALL be rejected
```

We thus separate:

```text
capacité d’inviter
```

and:

```text
règle concernant le rôle.
```

---

# 15.21 Requirement: Expiration

```markdown
### Requirement: Invitation Expiration

The system SHALL reject
an invitation 48 hours after its creation
if it has not already been accepted or revoked.

#### Scenario: Expired invitation

- GIVEN an active invitation
- AND more than 48 hours have elapsed
  since its creation
- WHEN an authenticated user attempts
  to accept the invitation
- THEN the invitation SHALL be rejected
- AND no project membership SHALL be created
```

The Requirement must remain:

```text
observable.
```

It must not state:

```text
Use a cron job every 5 minutes.
```

This would be:

```text
un choix d’implémentation.
```

---

# 15.22 Requirement: Acceptance

```markdown
### Requirement: Project Invitation Acceptance

The system SHALL allow
an authenticated user
whose normalized account email
matches the invitation email
to accept a valid active invitation.

#### Scenario: Invitation accepted

- GIVEN an active non-expired invitation
- AND an authenticated user
- AND the user's normalized email
  matches the invitation email
- WHEN the user accepts the invitation
- THEN a project membership SHALL be created
- AND the membership role SHALL equal
  the role specified by the invitation
- AND the invitation SHALL become accepted
```

---

# 15.23 Requirement: Invalid Identity

```markdown
#### Scenario: Different user attempts acceptance

- GIVEN an active invitation
  for alice@example.org
- AND an authenticated user
  whose normalized email differs
  from alice@example.org
- WHEN the user attempts to accept the invitation
- THEN the invitation SHALL be rejected
- AND no membership SHALL be created
```

This rule is important because:

```text
posséder le token
```

does not necessarily suffice to prove:

```text
être la personne invitée.
```

---

# 15.24 Requirement: Revocation

```markdown
### Requirement: Invitation Revocation

The system SHALL allow
a project OWNER
to revoke an active invitation
for that project.

#### Scenario: OWNER revokes invitation

- GIVEN an active project invitation
- AND an authenticated OWNER of that project
- WHEN the OWNER revokes the invitation
- THEN the invitation SHALL become revoked
- AND the invitation SHALL no longer be acceptable
```

# 15.25 Requirement: No automatic account

```markdown
### Requirement: Invitation Does Not Create Account

The system SHALL NOT automatically create
a TaskForge user account
when a project invitation is created or accepted.

#### Scenario: Invited email has no TaskForge account

- GIVEN an active invitation
- AND no TaskForge account exists
  for the invited email
- WHEN no authenticated matching user is available
- THEN no TaskForge account SHALL be created
- AND no project membership SHALL be created
```

This rule is an important example of:

```text
non-goal
```

becoming critical enough to also be expressed as:

```text
contrat comportemental.
```

---

# 15.26 The number of Requirements is not the criterion

The student is not evaluated on:

```text
le nombre de Requirements.
```

A spec containing:

```text
40 Requirements vagues
```

will be worse than a spec containing:

```text
8 Requirements précis.
```

We are looking for:

```text
qualité
+
couverture des décisions importantes
+
absence de duplication.
```

The current principle of OpenSpec is precisely to keep specs lightweight by default and increase the level of rigor only when the risk justifies it. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 15.27 Deliverable 3 — `design.md`

The design must address:

```text
Comment allons-nous respecter
les Requirements ?
```

The student must start with the existing:

```markdown
## Existing Architecture

Project membership is represented by ...

Project ownership is checked through ...

Email normalization is provided by ...

Database transactions are handled through ...
```

They must avoid:

```text
de concevoir
avant d’avoir observé l’architecture.
```

---

# 15.28 The data model

A possible solution would be:

```text
project_invitations
```

with:

```text
id
project_id
email
role
status
expires_at
created_by
created_at
```

and optionally:

```text
token representation.
```

A diagram may be provided:

```mermaid
erDiagram
    USER ||--o{ PROJECT_MEMBERSHIP : has
    PROJECT ||--o{ PROJECT_MEMBERSHIP : contains

    PROJECT ||--o{ PROJECT_INVITATION : has
    USER ||--o{ PROJECT_INVITATION : creates

    PROJECT_INVITATION {
        uuid id
        uuid project_id
        string email
        string role
        string status
        datetime expires_at
        uuid created_by
    }
```

---

# 15.29 The design must explain decisions

Writing:

```text
Créer une table invitations.
```

is insufficient.

It must explain:

```text
Pourquoi une entité séparée
plutôt qu’un membership pending ?
```

For example:

```markdown
### Decision: Separate Invitation Entity

Invitations will be stored separately
from project memberships.

A membership represents an actual user/project relation,
while an invitation may exist
before any TaskForge account exists.

This keeps pending invitations
out of the membership model.
```

We are looking for:

```text
Decision
+
Rationale.
```

---

# 15.30 Expiration management

The design must decide how to determine if an invitation has expired.

Two possible solutions could be:

```text
job périodique
```

or:

```text
comparaison de expires_at
au moment de l’utilisation.
```

The Requirement only requires:

```text
après 48 h
l’invitation n’est plus utilisable.
```

The chosen mechanism belongs to:

```text
au design.
```

---

# 15.31 Token management

The student must consider:

```text
Le token est-il prévisible ?
```

```text
Est-il stocké en clair ?
```

```text
Peut-il être réutilisé ?
```

```text
Apparaît-il dans les logs ?
```

The project intentionally does not provide the solution.

The student must:

```text
identifier le risque
+
proposer une stratégie
+
la justifier.
```

It is not expected that:

```text
chaque détail de sécurité
```

appears in the Requirements.

However, properties with observable impact must be specified.

---

# 15.32 Possible state machine

The invitation can be represented by:

```mermaid
stateDiagram-v2
    [*] --> Active

    Active --> Accepted : accept
    Active --> Revoked : revoke
    Active --> Expired : expiration

    Accepted --> [*]
    Revoked --> [*]
    Expired --> [*]
```

The student must ensure that there are no:

```text
Accepted → Active
```

or:

```text
Revoked → Accepted.
```

---

# 15.33 Deliverable 4 — `tasks.md`

Tasks must allow:

```text
à un humain
ou à un nouvel agent
```

to understand:

```text
ce qui reste à faire.
```

For example:

```markdown
# Tasks

## 1. Persistence

- [ ] 1.1 Add project invitation persistence model
- [ ] 1.2 Add project and creator relationships
- [ ] 1.3 Add active invitation uniqueness constraint
- [ ] 1.4 Add expiration data
- [ ] 1.5 Add migration

## 2. Invitation Creation

- [ ] 2.1 Add invitation creation service
- [ ] 2.2 Enforce OWNER permission
- [ ] 2.3 Restrict invitation roles
- [ ] 2.4 Reject existing project members
- [ ] 2.5 Reject duplicate active invitation

## 3. Invitation Acceptance

- [ ] 3.1 Resolve invitation from token
- [ ] 3.2 Validate invitation state
- [ ] 3.3 Validate expiration
- [ ] 3.4 Validate authenticated email
- [ ] 3.5 Create project membership
- [ ] 3.6 Mark invitation accepted atomically

## 4. Revocation

- [ ] 4.1 Add revocation operation
- [ ] 4.2 Enforce OWNER permission
- [ ] 4.3 Prevent revoked invitation acceptance

## 5. Tests

- [ ] 5.1 Test successful creation
- [ ] 5.2 Test non-owner rejection
- [ ] 5.3 Test OWNER role rejection
- [ ] 5.4 Test duplicate invitation
- [ ] 5.5 Test successful acceptance
- [ ] 5.6 Test wrong email rejection
- [ ] 5.7 Test expiration
- [ ] 5.8 Test revocation
- [ ] 5.9 Test repeated acceptance
- [ ] 5.10 Test no automatic account creation
```

---

# 15.34 Poor tasks

Poor:

```markdown
- [ ] Make invitation feature
- [ ] Make it secure
- [ ] Test everything
```

These tasks are:

```text
trop larges
```

and do not actually help with:

```text
suivre l’avancement.
```

The other extreme would be:

```markdown
- [ ] Create variable invitation
- [ ] Add if statement
- [ ] Add blank line
```

We then obtain:

```text
du micro-management.
```

The right level lies between the two.

---

# 15.35 Verify consistency before implementation

Before asking:

```text
/opsx:apply
```

the student must build a matrix.

For example:

|Requirement|Design|Tasks|Test planned|
|---|---|---|---|
|Creation by OWNER|Existing permission|2.1–2.2|5.1–5.2|
|MEMBER/VIEWER only|Role validation|2.3|5.3|
|No active duplicate|DB/service constraint|1.3, 2.5|5.4|
|Acceptance|Transactional service|3.1–3.6|5.5|
|Matching email|Existing normalization|3.4|5.6|
|Expiration 48 h|`expires_at`|1.4, 3.3|5.7|
|Revocation|State transition|4.1–4.3|5.8|
|Single use|ACCEPTED state|3.6|5.9|
|No automatic creation|No signup|3.x|5.10|

This matrix does not constitute an obligatory OpenSpec artifact.

It constitutes:

```text
un outil pédagogique de vérification.
```

---

# 15.36 Step 6 — Delegate implementation to the agent

The student can then use:

```text
/opsx:apply add-project-invitations
```

The `apply` workflow uses the artifacts from the change to perform implementation tasks. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

From this point on:

```text
l’étudiant ne doit pas simplement
laisser l’agent travailler sans contrôle.
```

They must observe:

```text
les décisions
les modifications
les difficultés
les écarts.
```

---

# 15.37 Agent observation log

The student must maintain a synthetic log.

For example:

| Moment | Observation |
| --- | --- |
| Model creation | Agent proposes a `status` |
| Migration | Agent forgets duplicate constraint |
| Acceptance | Agent proposes creating an unknown account |
| Review | Proposal rejected due to out of spec |
| Tests | Expiration case initially missing |
| Refactor | Agent eventually reuses `MembershipService` |

This document will allow us to evaluate:

```text
la capacité à superviser l’agent
```

and not simply:

```text
la capacité à lancer une commande.
```

---

# 15.38 An important project rule

If the agent proposes something that contradicts the spec:

```text
NE PAS modifier immédiatement la spec
pour correspondre au code.
```

We must determine:

```text
Spec incorrecte ?
```

or:

```text
Agent incorrect ?
```

For example:

```text
Spec:
No automatic account creation.

Agent:
Let's create an account
when the email does not exist.
```

The correct response is:

```text
corriger l’agent.
```

Not:

```text
modifier la spec
pour justifier l’agent.
```

---

# 15.39 Conversely, the spec may actually need to evolve

Suppose the student discovers:

```text
le système existant permet
à plusieurs OWNER
de gérer un projet.
```

The proposal might have said:

```text
Only the invitation creator can revoke it.
```

After analysis, it appears more consistent to allow:

```text
à tout OWNER
de la révoquer.
```

This modification can be legitimate.

The OpenSpec workflow is not designed as a locked cascade process: artifacts remain modifiable when new information appears. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

The proper approach becomes:

```text
Discovery
    ↓
Decision
    ↓
Update spec/design/tasks
    ↓
Continue implementation.
```

---

# 15.40 The student must document these changes

In the final report:

```text
Décision initiale
```

↓

```text
Nouvelle information
```

↓

```text
Décision finale
```

↓

```text
Artefacts modifiés.
```

Example:

```text
Initial design:
only invitation creator can revoke.

Discovery:
TaskForge ownership is collaborative;
projects may have multiple OWNERs.

Decision:
any current OWNER may revoke an active invitation.

Updated:
spec + design + tests.
```

This analysis is particularly important.

It shows:

```text
que les artefacts ont réellement servi
au raisonnement.
```

---

# 15.41 Step 7 — Tests

The student must produce tests covering at least:

```text
création réussie
```

```text
non-OWNER
```

```text
rôle OWNER interdit
```

```text
utilisateur déjà membre
```

```text
invitation active en doublon
```

```text
acceptation réussie
```

```text
mauvais utilisateur
```

```text
invitation expirée
```

```text
invitation révoquée
```

```text
invitation déjà acceptée
```

```text
absence de création automatique
du compte.
```

---

# 15.42 Scenario → test

The student must be able to demonstrate:

```text
Scenario
    ↓
Test
```

For example:

```markdown
#### Scenario: Different user attempts acceptance
```

can become:

```python
def test_invitation_cannot_be_accepted_by_different_email():
    ...
```

The test doesn't need to:

```text
de reprendre mot pour mot
le Scenario.
```

But the link must be identifiable.

---

# 15.43 Tests should not only test the implementation

Bad:

```python
def test_repository_calls_insert():
    ...
```

if the actual important behavior is:

```text
l’invitation est créée.
```

A technical test can be useful.

But it doesn't replace:

```text
un test comportemental.
```

We want to be able to answer:

```text
Quel test prouve
que le Requirement est respecté ?
```

---

# 15.44 Step 8 — Verification

If the Expanded workflow includes `verify`,

```text
/opsx:verify add-project-invitations
```

can be used before archiving.

`verify` is part of the current Expanded workflows; it's not necessarily installed with the Core profile and can be enabled via workflow configuration. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/opsx.md?utm_source=chatgpt.com "OpenSpec/docs/opsx.md at main"))

If `verify` is not available:

```text
la vérification devra être faite
manuellement.
```

---

# 15.45 Completeness verification

The student must answer:

```text
Toutes les tasks
sont-elles terminées ?
```

```text
Tous les Requirements
ont-ils une implémentation ?
```

```text
Tous les Scenarios importants
ont-ils une preuve ?
```

Example:

```text
Requirement:
Invitation Expiration

Code:
✓

Test:
✗
```

The feature is not:

```text
suffisamment vérifiée.
```

---

# 15.46 Correctness verification

For each Requirement:

```text
Le comportement observé
correspond-il réellement
à la spec ?
```

Example:

```text
Spec:
48 hours

Code:
expires_at = now + 7 days
```

We have:

```text
une divergence évidente.
```

---

# 15.47 Design consistency verification

The design says:

```text
separate invitation entity
```

but the code uses:

```text
ProjectMembership(status="INVITED").
```

We must understand why.

Two possibilities:

```text
l’agent a ignoré le design
```

or:

```text
le design a légitimement évolué.
```

In the second case:

```text
design.md doit être mis à jour.
```

---

# 15.48 Verify non-goals

The student must also look for:

```text
ce que l’agent a fait
alors qu’il ne devait pas le faire.
```

For example:

```text
A-t-il ajouté OWNER
comme rôle d’invitation ?
```

```text
A-t-il créé automatiquement
un compte ?
```

```text
A-t-il réécrit les permissions ?
```

```text
A-t-il introduit
un nouveau service d’email complet ?
```

```text
A-t-il modifié l’authentification ?
```

A software can satisfy:

```text
tous les Requirements
```

while adding:

```text
beaucoup de scope indésirable.
```

---

# 15.49 Verify concurrency

A particularly interesting aspect of the project concerns:

```text
l’acceptation simultanée.
```

Suppose two requests accept:

```text
le même token
```

at the same time.

The system must prevent:

```text
deux memberships
```

or:

```text
un état incohérent.
```

The student will need to show how:

```text
transaction
contrainte DB
locking
ou autre mécanisme
```

ensures the result.

The choice is technical.

The property:

```text
une invitation n’est acceptée
qu’une fois
```

is behavioral.

---

# 15.50 Token security verification

A minimal analysis must answer:

```text
Le token possède-t-il
suffisamment d’entropie ?
```

```text
Est-il exposé
dans les logs ?
```

```text
Peut-il être deviné ?
```

```text
Peut-il être réutilisé ?
```

```text
Est-il utilisable
après révocation ?
```

```text
Est-il utilisable
par un autre compte ?
```

This section will test the ability to transition from:

```text
d’un Requirement fonctionnel
```

to:

```text
une réflexion de design.
```

---

# 15.51 Step 9 — Git Review

The branch will be:

```text
feature/project-invitations
```

The Pull Request must allow for review of:

```text
1. proposal.md
2. Delta Specs
3. design.md
4. tasks.md
5. code
6. tests
```

It is strongly recommended to read:

```text
le contrat
```

before:

```text
le diff technique.
```

---

# 15.52 Expected Summary in the Pull Request

A summary could have this structure:

```markdown
## Goal

Allow project owners
to invite users by email.

## Behavioral Changes

- OWNER may invite MEMBER or VIEWER;
- invitations expire after 48 hours;
- only the invited authenticated email may accept;
- revoked or expired invitations are rejected;
- acceptance creates a project membership;
- no TaskForge account is created automatically.

## Technical Approach

- dedicated invitation persistence;
- existing membership service reused;
- one active invitation per project/email;
- atomic acceptance.

## Verification

- OpenSpec tasks complete;
- automated tests passing;
- specs/design/code reviewed for coherence.
```

---

# 15.53 Step 10 — Archive

After validation:

```text
/opsx:archive add-project-invitations
```

The change must be integrated into the source of truth and preserved in the project history according to the OpenSpec archive mechanism. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

Before:

```text
openspec/specs/
    ↓
no invitations
```

After:

```text
openspec/specs/
    ↓
project invitations documented
```

and:

```text
openspec/changes/archive/
    ↓
historique du changement.
```

---

# 15.54 Mandatory Deliverables

The student must submit at a minimum:

```text
1. Le dépôt Git complet
```

with:

```text
code
tests
OpenSpec
historique Git.
```

```text
2. Le change OpenSpec
```

containing:

```text
proposal.md
Delta Specs
design.md
tasks.md.
```

```text
3. La source de vérité
après archivage
```

in:

```text
openspec/specs/.
```

```text
4. Les tests automatisés.
```

```text
5. Un rapport d’analyse.
```

---

# 15.55 Report Structure

The report may follow:

```text
1. Analyse du besoin

2. Analyse du système existant

3. Questions et ambiguïtés découvertes

4. Capabilities choisies

5. Requirements et Scenarios principaux

6. Décisions de design

7. Utilisation de l’agent IA

8. Difficultés rencontrées

9. Divergences agent / spec

10. Évolution des artefacts

11. Stratégie de tests

12. Vérification finale

13. Analyse critique
```

---

# 15.56 Important Part: Agent Errors

The student must provide at least:

```text
trois exemples
```

among:

```text
mauvaise hypothèse
```

```text
Requirement oublié
```

```text
scope creep
```

```text
choix technique discutable
```

```text
test manquant
```

```text
contradiction avec la spec
```

```text
sur-ingénierie
```

```text
duplication
```

```text
problème de sécurité.
```

If the agent made no notable errors, the student must identify:

```text
trois décisions importantes
qu’il a contrôlées.
```

---

# 15.57 Example of Error Analysis

### Agent's Proposal

```text
Lorsqu’un email invité
ne possède pas encore de compte,
créer automatiquement l’utilisateur.
```

### Why This Proposal Seems Reasonable

```text
Elle simplifie l’expérience utilisateur.
```

### Why It Was Rejected

The Requirement mandates:

```text
aucune création automatique.
```

### Correction

```text
Conserver l’invitation active
jusqu’à ce que la personne
crée volontairement son compte.
```

### Lesson

```text
Une solution techniquement cohérente
peut être fonctionnellement incorrecte.
```

---

# 15.58 Artifact Analysis

The student will need to answer:

```text
Quelle décision importante
est apparue dans proposal.md ?
```

```text
Quelle ambiguïté
a été supprimée par la spec ?
```

```text
Quelle décision
a été prise dans design.md ?
```

```text
Quelle task
a permis d’identifier un oubli ?
```

```text
Quel test
est directement dérivé
d’un Scenario ?
```

If the student cannot answer any of these questions:

```text
les artefacts ont probablement
été utilisés comme cérémonie.
```

---

# 15.59 Analysis of OpenSpec's Value

The report must include a section:

```text
Qu’aurait-il probablement été différent
avec un simple prompt ?
```

For example:

```text
Prompt-only:
"Ajoute les invitations projet."
```

could have let the agent decide:

```text
expiration
roles
auto signup
revocation
doublons
ownership.
```

The student must identify:

```text
les décisions que la specification
a permis de sortir
du domaine implicite.
```

---

# 15.60 Critical Analysis

The student is not required to conclude:

```text
OpenSpec est formidable.
```

A critical analysis might state:

```text
Le proposal était trop lourd
pour cette partie.
```

or:

```text
Le design a permis
d’éviter une erreur de concurrence.
```

or:

```text
Certains Scenarios
étaient redondants.
```

or:

```text
La spec a simplifié
le changement d’agent.
```

or:

```text
verify a détecté une divergence
non détectée par les tests.
```

The evaluation focuses on:

```text
la qualité de l’analyse
```

and not:

```text
sur une opinion positive obligatoire.
```

---

# 15.61 Proposed Grading Scale

The project can be graded on:

| Criterion | Points |
| --- | ---: |
| Analysis of Existing | 2 |
| Quality of Proposal and Scope | 2 |
| Quality of Requirements | 3 |
| Quality of Scenarios | 3 |
| Correct Use of Delta Specs | 2 |
| Quality of Design | 3 |
| Quality of Tasks | 1 |
| Implementation | 4 |
| Tests and Traceability | 3 |
| Final Verification | 2 |
| Critical Use of AI Agent | 3 |
| Final Analysis | 2 |
| **Total** | **30** |

---

# 15.62 Evaluation Criteria for Requirements

### Excellent

```text
atomiques
clairs
observables
testables
sans détails d’implémentation
```

### Average

```text
compréhensibles
mais quelques ambiguïtés
ou mélanges What/How.
```

### Insufficient

```text
"secure"
"fast"
"handle invitations correctly"
```

without defining:

```text
ce que signifie réellement
correctement.
```

---

# 15.63 Criteria for Scenarios

A good set covers:

```text
happy path
```

but also:

```text
permission refusée
```

```text
invitation expirée
```

```text
invitation révoquée
```

```text
mauvais utilisateur
```

```text
doublon
```

```text
réutilisation.
```

It does not necessarily need to cover:

```text
toutes les permutations possibles
de chaque champ.
```

---

# 15.64 Design Criteria

The design must demonstrate:

```text
compréhension de l’architecture existante
```

and not:

```text
architecture préférée de l’étudiant
plaquée sur le projet.
```

It must explain important decisions:

```text
modèle de données
états
transactions
sécurité
réutilisation de l’existant
migration
interfaces.
```

---

# 15.65 Criteria for Agent Usage

Poor usage:

```text
Prompt
    ↓
Agent fait tout
    ↓
Étudiant accepte tout.
```

Good usage:

```text
Student defines intent
    ↓
Agent explores
    ↓
Student validates
    ↓
Agent drafts
    ↓
Student reviews
    ↓
Agent implements
    ↓
Student verifies.
```

```mermaid
flowchart TD
    H1[Humain]
    --> A1[Agent: Explore]

    A1 --> H2[Humain: Décisions]

    H2 --> A2[Agent: Draft artifacts]

    A2 --> H3[Humain: Review]

    H3 --> A3[Agent: Apply]

    A3 --> H4[Humain: Verify]

    H4 --> A4[Archive]
```

---

# 15.66 A Functional Error Is More Valuable Than a Syntax Error

In the agent analysis, identifying:

```text
un oubli de virgule
```

is less interesting than:

```text
l’agent autorisait MEMBER
à inviter.
```

We want to analyze:

```text
les erreurs de raisonnement
```

and:

```text
les erreurs d’interprétation du besoin.
```

The project focuses on:

```text
Spec-Driven Development
```

and not primarily:

```text
debugging syntaxique.
```

---

# 15.67 Simpler Variant

For shorter-term projects, invitations can be replaced with:

```text
Ajouter une préférence de langue
au profil utilisateur.
```

The change must handle:

```text
langues supportées
valeur par défaut
modification
validation
fallback.
```

This variant allows using OpenSpec with:

```text
moins de complexité métier.
```

---

# 15.68 Intermediate Variant

Another possibility:

```text
Ajouter l’archivage d’un projet.
```

Rules:

```text
seul OWNER archive
```

```text
projet archivé devient read-only
```

```text
aucune nouvelle tâche
```

```text
aucun nouveau membre
```

```text
OWNER peut restaurer
```

This variant is particularly suitable for:

```text
une machine à états.
```

---

# 15.69 Advanced Variant

Subject:

```text
Ajouter une authentification TOTP 2FA.
```

Considerations:

```text
activation
confirmation
challenge
expiration
recovery
désactivation
rate limiting
comptes désactivés
sessions.
```

This variant requires more:

```text
de Requirements sécurité
```

and:

```text
de rigueur.
```

The progressive rigor principle of OpenSpec precisely justifies increasing the level of detail for security changes, migrations, APIs, or other high-risk work. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 15.70 API-Focused Variant

Subject:

```text
Versionner l’API publique TaskForge.
```

The project must address:

```text
/v1
/v2
compatibilité
dépréciation
erreurs
migration clients.
```

This variant is particularly suitable for working on:

```text
MODIFIED Requirements
```

and:

```text
REMOVED Requirements.
```

---

# 15.71 Data-Focused Variant

Subject:

```text
Ajouter la suppression de compte.
```

Decisions to be made:

```text
soft delete
anonymisation
sessions
projets possédés
audit
délai
restauration
suppression définitive.
```

This variant allows evaluating:

```text
la distinction
entre besoin métier
et stratégie de migration.
```

---

# 15.72 Common Constraints Across All Variants

Regardless of the chosen variant:

```text
l’étudiant ne doit pas
commencer directement par le code.
```

It must necessarily produce:

```text
analyse
proposal
specs
design
tasks
```

before the main implementation.

This does not mean:

```text
que les artefacts deviennent immuables.
```

OpenSpec is intentionally iterative: the plan can be refined as learning occurs during development. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 15.73 What Is Forbidden

To keep the exercise truly Spec-Driven:

```text
❌ générer la feature entière
puis demander à l’agent
de fabriquer les specs après coup.
```

```text
❌ recopier le code
dans les Requirements.
```

```text
❌ accepter automatiquement
toutes les décisions de l’agent.
```

```text
❌ créer une spec exhaustive
de toute l’application avant de commencer.
```

```text
❌ modifier la spec uniquement
pour justifier un code incorrect.
```

```text
❌ archiver alors que
spec et implémentation divergent.
```

---

# 15.74 What Is Encouraged

```text
✓ utiliser plusieurs agents
pour des rôles différents.
```

For example:

```text
Agent A
    ↓
Explore

Agent B
    ↓
Review specs

Agent C
    ↓
Apply

Agent D
    ↓
Review / Verify.
```

Or use:

```text
un agent unique
```

but open:

```text
plusieurs sessions indépendantes.
```

The goal is to observe:

```text
si les artefacts permettent
un handoff efficace.
```

---

# 15.75 Bonus: Agent Change During Project

For a bonus, the student may:

```text
commencer avec Agent A
```

after producing:

```text
proposal
specs
design
tasks.
```

Then resume with:

```text
Agent B.
```

They must evaluate:

```text
Quelles informations
ont été correctement récupérées
depuis le repository ?
```

and:

```text
Quelles informations
étaient encore prisonnières
de la conversation précédente ?
```

---

# 15.76 Bonus: Independent Reviewer

Another experiment involves using:

```text
Agent A
```

for:

```text
implement.
```

Then:

```text
Agent B
```

for:

```text
review specs vs code.
```

The student must compare:

```text
les erreurs détectées
par l’agent auteur
```

and:

```text
les erreurs détectées
par un agent indépendant.
```

---

# 15.77 Bonus: Documented Cost Analysis

The student can approximately measure:

```text
temps d’exploration
temps de rédaction/revue des specs
temps de design
temps d’implémentation
temps de correction.
```

Then respond:

```text
La specification a-t-elle
fait gagner du temps globalement ?
```

The response can be:

```text
oui
```

or:

```text
non.
```

The important thing is:

```text
de justifier.
```

---

# 15.78 Questions for the Defense

During the defense, the student must be able to quickly answer:

```text
Pourquoi cette capability ?
```

```text
Quel Requirement était
le plus difficile à écrire ?
```

```text
Quelle décision
avez-vous volontairement laissée
au design ?
```

```text
Quelle décision
ne pouviez-vous pas laisser à l’agent ?
```

```text
Quel Scenario
a permis de détecter une erreur ?
```

```text
Quelle partie du legacy
avez-vous choisi de ne pas spécifier ?
```

```text
Quel comportement
est garanti par la spec
mais pas clairement visible
dans le code ?
```

```text
Pourquoi votre change
n’est-il ni trop gros
ni trop petit ?
```

---

# 15.79 Fundamental Defense Question

The student must also answer:

```text
Quelle est la différence
entre ce que le système fait
et ce que la spec dit
qu’il doit faire ?
```

The correct answer is not:

```text
Il n’y en a aucune.
```

But rather:

```text
Le code est l’implémentation réelle.

La spec est le contrat accepté.

Nous utilisons tests et verification
pour vérifier que les deux convergent.
```

---

# 15.80 Expected Final Structure

Conceptually:

```text
taskforge/
├── openspec/
│   ├── config.yaml
│   │
│   ├── specs/
│   │   ├── project-memberships/
│   │   │   └── spec.md
│   │   └── project-invitations/
│   │       └── spec.md
│   │
│   └── changes/
│       └── archive/
│           └── YYYY-MM-DD-add-project-invitations/
│               ├── proposal.md
│               ├── design.md
│               ├── tasks.md
│               └── specs/
│
├── app/
│   ├── projects/
│   ├── memberships/
│   └── invitations/
│
└── tests/
    └── invitations/
```

The exact code organization may vary.

The knowledge organization must remain:

```text
compréhensible
+
cohérente
+
traçable.
```

---

# 15.81 Expected Traceability Chain

For at least three rules, the student must be able to present:

```text
Business Need
    ↓
Requirement
    ↓
Scenario
    ↓
Design Decision
    ↓
Task
    ↓
Code
    ↓
Test.
```

Example:

```text
Invitation valable 48 h
```

↓

```text
Invitation Expiration Requirement
```

↓

```text
Expired invitation Scenario
```

↓

```text
expires_at
```

↓

```text
Validate expiration task
```

↓

```text
invitation.is_expired(...)
```

↓

```text
test_expired_invitation_cannot_be_accepted
```

---

# 15.82 The True Deliverable Is Not Just Code

We can represent:

```mermaid
graph TD
    PROJECT[Projet final]

    PROJECT --> INTENT[Intention]
    PROJECT --> SPEC[Specification]
    PROJECT --> DESIGN[Design]
    PROJECT --> TASKS[Tasks]
    PROJECT --> CODE[Code]
    PROJECT --> TESTS[Tests]
    PROJECT --> REVIEW[Analyse critique]
```

A student who:

```text
le code fonctionne parfaitement
```

but who:

```text
les specs sont vagues
les décisions sont implicites
le design ne correspond pas
```

has not fully succeeded in the project.

Similarly, a student producing:

```text
30 pages de specs parfaites
```

but:

```text
aucune implémentation fiable
```

has not fully succeeded.

The project evaluates:

```text
la chaîne complète.
```

---

# 15.83 Primary Criterion: Consistency

We seek:

```text
Intent
≈
Proposal
≈
Specs
≈
Design
≈
Tasks
≈
Code
≈
Tests.
```

Not in the sense:

```text
tout doit contenir
la même information.
```

But in the sense:

```text
chaque niveau doit être compatible
avec les autres.
```

---

# 15.84 The secondary criterion: separation of responsibilities

We also want:

```text
Proposal
    ≠
Spec
```

```text
Spec
    ≠
Design
```

```text
Design
    ≠
Tasks
```

```text
Tasks
    ≠
Code.
```

Each artifact must answer:

```text
à une question différente.
```

---

# 15.85 The final criterion: critical capacity

The best implementation is not necessarily the one where:

```text
l’agent a tout réussi
du premier coup.
```

An interesting implementation may show:

```text
Agent propose une mauvaise décision
    ↓
Spec permet de la détecter
    ↓
Étudiant corrige
    ↓
Design évolue
    ↓
Code final conforme.
```

This is precisely:

```text
la valeur du processus
```

that we aim to observe.

---

# 15.86 Project summary

The project can be condensed into:

```text
1. Comprendre le besoin.

2. Explorer le legacy.

3. Identifier les capabilities.

4. Construire la baseline minimale.

5. Créer le change.

6. Rédiger proposal.md.

7. Écrire les Delta Specs.

8. Définir le design.

9. Construire tasks.md.

10. Faire une revue avant code.

11. Lancer l’implémentation agentique.

12. Observer et contrôler l’agent.

13. Mettre à jour les artefacts
    si la compréhension évolue.

14. Écrire les tests.

15. Vérifier specs/design/tasks/code/tests.

16. Réconcilier les divergences.

17. Faire la Pull Request.

18. Archiver.

19. Vérifier les specs principales.

20. Analyser le processus.
```

---

# 15.87 Final workflow

```mermaid
flowchart TD
    NEED[Besoin métier]

    NEED --> EXPLORE[Explore legacy]

    EXPLORE --> BASE[Baseline minimale]

    BASE --> PROPOSE[Proposal]

    PROPOSE --> SPEC[Delta Specs]

    SPEC --> DESIGN[Design]

    DESIGN --> TASKS[Tasks]

    TASKS --> REVIEW[Human Review]

    REVIEW -->|Incorrect| PROPOSE

    REVIEW -->|Approved| APPLY[Apply]

    APPLY --> DISCOVERY{Nouvelle information ?}

    DISCOVERY -->|Oui| UPDATE[Update artifacts]
    UPDATE --> APPLY

    DISCOVERY -->|Non| TEST[Tests]

    TEST --> VERIFY[Verify]

    VERIFY -->|Mismatch| FIX[Reconcile]
    FIX --> APPLY

    VERIFY -->|Coherent| PR[Pull Request]

    PR --> ARCHIVE[Archive]

    ARCHIVE --> CURRENT[Updated Specs]

    CURRENT --> REPORT[Critical Analysis]
```

---

# Conclusion

This final project must demonstrate that Spec-Driven Development is not merely:

```text
écrire un document
avant de coder.
```

It constitutes a loop:

```text
COMPRENDRE
    ↓
DÉCIDER
    ↓
SPÉCIFIER
    ↓
CONCEVOIR
    ↓
IMPLÉMENTER
    ↓
VÉRIFIER
    ↓
APPRENDRE
    ↓
METTRE À JOUR
```

OpenSpec provides the artifacts that materialize this loop. Its current model remains intentionally lightweight, iterative, and brownfield-first: specs describe the common behavior, changes group the evolutions, and artifacts can be refined during work rather than being treated as immutable phases. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

The fundamental pedagogical goal is to move from:

```text
"J’ai demandé à une IA
de développer une fonctionnalité."
```

to:

```text
"J’ai défini,
fait expliciter,
fait reviewer,
fait implémenter
et vérifié
une évolution du logiciel."
```

The difference is essential.

In the first case:

```text
l’agent pilote
une grande partie des décisions implicites.
```

In the second:

```text
l’humain et l’agent
partagent un contrat explicite.
```

We can finally summarize the entire course with:

```text
HUMAIN
    ↓
INTENTION

OPENSPEC
    ↓
CONTRAT

DESIGN
    ↓
DÉCISIONS TECHNIQUES

AGENT
    ↓
IMPLÉMENTATION

TESTS
    ↓
PREUVES

VERIFY
    ↓
COHÉRENCE

GIT + ARCHIVE
    ↓
MÉMOIRE DU PROJET
```

The last chapter, **# 16. Resources**, can now gather the useful references to continue learning: official OpenSpec documentation, GitHub repository, Spec-Driven Development, Requirements Engineering, BDD, ADR, agentic coding, and complementary tools.

---

# 16. Resources

This final chapter gathers the main resources to deepen the concepts studied in this course.

The goal is not merely to provide a list of links, but to know **which resource to consult according to the problem encountered**.

We can categorize the resources into several families:

```text
OpenSpec
    ↓
outil et workflow étudiés dans ce cours

Spec-Driven Development
    ↓
approches voisines et comparaison

Requirements Engineering
    ↓
méthodes de spécification des exigences

Langage normatif
    ↓
SHALL / MUST / SHOULD / MAY

BDD
    ↓
comportements et exemples

ADR
    ↓
décisions architecturales

Agentic Coding
    ↓
agents IA, contexte et instructions
```

```mermaid
graph TD
    R[Ressources]

    R --> O[OpenSpec]
    R --> S[Spec-Driven Development]
    R --> RE[Requirements Engineering]
    R --> B[BDD]
    R --> A[ADR]
    R --> AI[Agentic Coding]

    RE --> RFC[RFC 2119 / 8174]
    S --> SK[GitHub Spec Kit]
    B --> C[Cucumber]
```

---

## 16.1 Official OpenSpec documentation

The first source to consult should remain:

```text
la documentation officielle OpenSpec.
```

The documentation homepage itself recommends, as a starting point, two priority readings:

1. **Getting Started**;
    
2. **How Commands Work**.
    

It then recommends concepts, the `Explore` guide, FAQ, and glossary. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/README.md "OpenSpec/docs/README.md at main · Fission-AI/OpenSpec · GitHub"))

For this course, the most important resources are as follows.

| Resource | Utility |
| --- | --- |
| Documentation Home | General entry point |
| Getting Started | Installation and first change |
| Core Concepts | Mental model of OpenSpec |
| Workflows | Sequence of operations |
| Existing Projects | Brownfield adoption |
| Editing a Change | Modifying artifacts during work |
| Customization | `config.yaml`, context, and rules |
| FAQ | Common questions |
| Glossary | OpenSpec terminology |

The official README also provides a map of these different documentations and recommends especially `Getting Started`, `Explore First`, `How Commands Work`, `Core Concepts`, `Examples & Recipes`, `Workflows`, and `Existing Projects`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 16.2 The OpenSpec GitHub repository

The official repository constitutes an important resource because it allows observing:

```text
le code
+
la documentation
+
les issues
+
les évolutions
+
les conventions
```

of the OpenSpec project itself. ([GitHub](https://github.com/Fission-AI/openspec?utm_source=chatgpt.com "Fission-AI/OpenSpec: Spec-driven development (SDD) for ..."))

It is particularly useful for verifying:

```text
une commande
```

```text
une syntaxe
```

```text
un comportement récent
```

or:

```text
une évolution du workflow.
```

As OpenSpec is evolving rapidly, it is advisable to verify information related to commands and integrations in the documentation corresponding to the version actually in use.

---

# 16.3 Installation and Update

As of the date of writing this course, the official documentation requires:

```text
Node.js >= 20.19.0
```

and notably proposes:

```bash
npm install -g @fission-ai/openspec@latest
```

followed by:

```bash
cd mon-projet
openspec init
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

Initialization configures the project and integrations with the selected agents.

After updating OpenSpec, it may also be useful to regenerate agent integrations with:

```bash
openspec update
```

The current README distinguishes between the default profile and the Expanded workflow, indicating that the profile can be configured and then applied to integrations using `openspec update`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 16.4 OpenSpec Concepts

The document:

```text
Concepts
```

is particularly important for understanding **why** OpenSpec works this way.

The current philosophy is based on four principles:

```text
fluid not rigid
iterative not waterfall
easy not complex
brownfield-first
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md "OpenSpec/docs/concepts.md at main · Fission-AI/OpenSpec · GitHub"))

These can be pedagogically translated as:

```text
Pas de phases artificiellement verrouillées.

Les artefacts peuvent évoluer.

Le niveau de cérémonie doit rester faible.

Le système doit fonctionner
sur de vrais projets existants.
```

This page should be reread when beginning to use OpenSpec in too bureaucratic a manner.

---

# 16.5 Project Configuration

To understand:

```text
openspec/config.yaml
```

the primary resource is the customization guide.

Current configuration allows for:

```text
de choisir un schema
```

```text
d’injecter le contexte du projet
```

```text
de définir des règles par artefact
```

and:

```text
d’ajouter des recommandations
pour certaines opérations.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/customization.md "OpenSpec/docs/customization.md at main · Fission-AI/OpenSpec · GitHub"))

For example:

```yaml
schema: spec-driven

context: |
  Backend: Python / FastAPI
  Database: PostgreSQL
  Tests: pytest

  Public APIs must remain backwards compatible.

rules:
  proposal:
    - Identify affected teams

  specs:
    - Keep requirements observable
```

The file thus allows moving certain recurring information from:

```text
les prompts
```

to:

```text
le projet.
```

---

# 16.6 Recommended Learning Path for OpenSpec

A student discovering OpenSpec can use the following order:

```text
1. README
        ↓
2. Getting Started
        ↓
3. Core Concepts
        ↓
4. Explore First
        ↓
5. How Commands Work
        ↓
6. Workflows
        ↓
7. Existing Projects
        ↓
8. Customization
```

The official documentation itself recommends starting with `Getting Started`, then exploring concepts, with `FAQ` and `Glossary` as supplementary references. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/README.md "OpenSpec/docs/README.md at main · Fission-AI/OpenSpec · GitHub"))

It is not necessary to read all documentation immediately before trying OpenSpec.

A better approach is:

```text
Lire
    ↓
faire un petit change réel
    ↓
revenir dans la documentation
    ↓
comprendre les concepts rencontrés.
```

---

# 16.7 Studying a Real Project

To learn, it is particularly useful to compare:

```text
le changement fonctionnel
```

with:

```text
les artefacts OpenSpec
```

and:

```text
le code réellement produit.
```

When examining a change, one can follow:

```text
proposal.md
    ↓
specs/
    ↓
design.md
    ↓
tasks.md
    ↓
code
    ↓
tests.
```

One should look for:

```text
Quelle décision du proposal
se retrouve dans la spec ?

Quel Requirement
se retrouve dans les tests ?

Quelle décision technique
apparaît dans le design ?

Quelle tâche
correspond à quelle modification ?
```

This reading is often more instructive than purely theoretical documentation.

---

# 16.8 GitHub Spec Kit

To deepen **Spec-Driven Development** beyond OpenSpec, GitHub Spec Kit presents a particularly interesting comparison.

The project currently presents itself as an open source toolkit for specification-driven development designed for AI programming agents. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

Its model allows comparing:

```text
OpenSpec
```

and:

```text
une autre manière
de structurer le SDD.
```

It is particularly interesting to study:

```text
constitution
specification
plan
tasks
implementation
```

as well as its extension and customization system. ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))

The pedagogical goal is not to determine:

```text
OpenSpec > Spec Kit
```

or:

```text
Spec Kit > OpenSpec.
```

but rather to compare:

```text
leurs modèles mentaux
```

and understand:

```text
comment chacun représente
la specification,
le plan
et l’évolution du logiciel.
```

---

# 16.9 Requirements Engineering

OpenSpec is a recent tool.

The challenge:

```text
Comment exprimer correctement
ce qu’un système doit faire ?
```

is, however, much older.

It belongs to the domain of:

```text
Requirements Engineering
```

or:

```text
ingénierie des exigences.
```

A developer wishing to truly master Spec-Driven Development would therefore benefit from studying this discipline.

---

# 16.10 ISO/IEC/IEEE 29148

An important reference standard is:

```text
ISO/IEC/IEEE 29148
Systems and software engineering
— Life cycle processes
— Requirements engineering
```

The published version `ISO/IEC/IEEE 29148:2018` defines, among other things, requirements engineering processes and the information produced during these processes. ISO currently indicates that this edition has been confirmed during its 2024 review. ([ISO](https://www.iso.org/standard/72089.html "ISO/IEC/IEEE 29148:2018 - Systems and software engineering — Life cycle processes — Requirements engineering"))

This standard is particularly interesting for deepening:

```text
requirements
```

```text
stakeholder requirements
```

```text
system requirements
```

```text
validation
```

```text
traçabilité
```

```text
gestion des exigences.
```

It is much more formal than OpenSpec.

Therefore, one should not seek to:

```text
transformer OpenSpec
en ISO 29148.
```

Established concepts from requirements engineering help explain the problems OpenSpec addresses in agentic workflows.

---

# 16.11 IREB — Requirements Engineering

A particularly accessible resource is **IREB**:

```text
International Requirements Engineering Board.
```

Its program **CPRE — Certified Professional for Requirements Engineering** provides materials dedicated to requirements engineering. The Foundation level covers, among other things, elicitation, documentation, validation, and management of Requirements. ([CPRE](https://cpre.ireb.org/en?utm_source=chatgpt.com "CPRE - IREB"))

The download center notably offers:

```text
Foundation Level
Requirements Elicitation
Requirements Management
Requirements Modeling
RE@Agile
```

as well as a glossary. ([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))

---

# 16.12 IREB Resources in French

For a Francophone student, IREB is particularly interesting because several documents are available in French.

The official center currently offers in French:

```text
le syllabus Foundation Level
```

```text
le Foundation Handbook
```

```text
le glossaire CPRE
```

and:

```text
des examens d’entraînement.
```

([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))

This is probably one of the best complementary resources to this course for deepening:

```text
la qualité des Requirements
```

```text
l’élicitation
```

```text
les ambiguïtés
```

```text
la validation
```

and:

```text
la gestion de l’évolution.
```

---

# 16.13 Requirements Elicitation

**Requirements elicitation** concerns the way to discover actual needs.

It addresses questions such as:

```text
Que veut réellement l’utilisateur ?
```

```text
Qui connaît la règle métier ?
```

```text
Quelles informations manquent ?
```

```text
Quelles hypothèses sont cachées ?
```

```text
Quels stakeholders doivent être interrogés ?
```

IREB offers a syllabus and a handbook specifically dedicated to Requirements Elicitation, including a French version of the syllabus and handbook. ([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))

This discipline is directly applicable to:

```text
/opsx:explore
```

and to writing the:

```text
proposal.
```

---

# 16.14 Requirements Management

Requirements are not static.

They can:

```text
apparaître
changer
être supprimées
entrer en conflit
être remplacées.
```

Therefore, the IREB module **Requirements Management** is particularly relevant for understanding concepts close to:

```text
Delta Specs
```

```text
historique
```

```text
traçabilité
```

and:

```text
gestion des changements.
```

IREB currently provides specific syllabi and handbooks for Requirements Management. ([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))

---

# 16.15 Requirements Modeling

The **Requirements Modeling** module goes beyond text.

It addresses modeling of:

```text
structures d’information
```

```text
fonctions
```

and:

```text
comportements.
```

IREB offers a syllabus and a handbook dedicated to this discipline. ([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))

These concepts can complement OpenSpec with:

```text
Mermaid
```

```text
state machines
```

```text
diagrammes de séquence
```

or:

```text
modèles de domaine.
```

For example:

```mermaid
stateDiagram-v2
    [*] --> Active

    Active --> Accepted
    Active --> Revoked
    Active --> Expired
```

The diagram complements:

```text
les Requirements
```

without replacing it.

---

# 16.16 The normative language: RFC 2119 and RFC 8174

We have used throughout the course:

```text
MUST
SHALL
SHOULD
MAY
```

These words have a formalized normative tradition, notably through:

```text
RFC 2119
```

and its clarification:

```text
RFC 8174.
```

RFC 2119 defines, among other things:

```text
MUST
MUST NOT
REQUIRED
SHALL
SHALL NOT
SHOULD
SHOULD NOT
RECOMMENDED
MAY
OPTIONAL.
```

([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc2119?utm_source=chatgpt.com "Key words for use in RFCs to Indicate Requirement Levels"))

RFC 8174 clarifies that their special normative meaning applies when used in **uppercase**, in accordance with BCP 14. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8174?utm_source=chatgpt.com "RFC 8174 - Ambiguity of Uppercase vs Lowercase in ..."))

---

# 16.17 Why study RFC 2119?

Because a Requirement like:

```text
The system SHOULD reject disabled users.
```

does not have the same strength as:

```text
The system SHALL reject disabled users.
```

or:

```text
The system MUST reject disabled users.
```

The distinction between:

```text
obligation
```

```text
recommandation
```

and:

```text
possibilité
```

is fundamental.

An author of specifications must avoid using these words:

```text
au hasard.
```

---

# 16.18 BDD — Behaviour-Driven Development

To deepen the understanding of Scenarios, it is useful to study:

```text
Behaviour-Driven Development.
```

The Cucumber documentation currently defines BDD as a way of working that brings together business and technical people, notably through:

```text
à la collaboration
```

```text
aux petites itérations
```

and:

```text
à une documentation vérifiable
du comportement.
```

([Cucumber](https://cucumber.io/docs/bdd/?utm_source=chatgpt.com "BDD - Behaviour-Driven Development"))

BDD is therefore particularly interesting for deepening:

```text
les règles métier
```

```text
les exemples
```

```text
les edge cases
```

and:

```text
la collaboration.
```

---

# 16.19 Cucumber and Gherkin

Cucumber is a tool designed to support BDD. ([Cucumber](https://cucumber.io/docs/?utm_source=chatgpt.com "Introduction"))

The Gherkin syntax allows, among other things, to write:

```gherkin
Scenario: Disabled user authenticates

  Given a disabled registered user
  When valid credentials are submitted
  Then authentication is rejected
```

We obviously find:

```text
Given
When
Then
```

used in the Scenarios from the course.

But it is important to remember:

```text
BDD
≠
simple syntaxe Given / When / Then.
```

BDD is primarily a discovery and collaboration process around behavior. ([Cucumber](https://cucumber.io/docs/bdd/?utm_source=chatgpt.com "BDD - Behaviour-Driven Development"))

---

# 16.20 Writing better Scenarios

The Cucumber documentation contains a particularly interesting guide:

```text
Writing better Gherkin.
```

It notably recommends a **declarative** formulation, describing the application's behavior rather than the details of its implementation. ([Cucumber](https://cucumber.io/docs/bdd/better-gherkin/?utm_source=chatgpt.com "Writing better Gherkin"))

This is exactly the same principle applied to OpenSpec specifications.

Prefer:

```gherkin
Given an authenticated project owner
When the owner invites a new member
Then an invitation is created
```

over:

```gherkin
Given the user clicks button #invite
And POST /api/v1/invitations is called
And PostgreSQL INSERT executes
...
```

We seek:

```text
BEHAVIOR
```

and not:

```text
IMPLEMENTATION SCRIPT.
```

---

# 16.21 Architecture Decision Records

To deepen:

```text
design.md
```

and architectural decisions, it is useful to study:

```text
Architecture Decision Records
```

or:

```text
ADR.
```

An ADR captures an important architectural decision with its context and consequences. ([GitHub](https://github.com/joelparkerhenderson/architecture-decision-record?ref=blog.fintech.works&utm_source=chatgpt.com "Architecture decision record (ADR)"))

A classic format contains:

```text
Title

Status

Context

Decision

Consequences
```

([Architectural Decision Records](https://adr.github.io/adr-templates/?utm_source=chatgpt.com "ADR Templates | Architectural Decision Records"))

---

# 16.22 MADR

An interesting variant is:

```text
MADR
```

for:

```text
Markdown Architectural Decision Records.
```

MADR provides a structured Markdown format that is relatively lightweight for recording significant architectural decisions. ([Architectural Decision Records](https://adr.github.io/madr/?utm_source=chatgpt.com "About MADR"))

This approach naturally integrates into a repository:

```text
docs/
└── adr/
    ├── 0001-use-postgresql.md
    ├── 0002-external-identity-model.md
    └── 0003-event-driven-notifications.md
```

It complements particularly well:

```text
OpenSpec
+
Git
+
Markdown.
```

---

# 16.23 OpenSpec Design and ADR

We can reuse the rule from chapter 14:

```text
Décision locale au change
    ↓
design.md
```

```text
Décision architecturale
durable et transverse
    ↓
ADR
```

Example:

```text
Use OAuthStateService
for the GitHub callback
```

→ probably:

```text
design.md.
```

But:

```text
All external authentication providers
must use the ExternalIdentity abstraction
```

can become:

```text
ADR.
```

The goal is to avoid:

```text
de perdre une décision architecturale durable
dans une vieille archive de change.
```

---

# 16.24 Agent-based development with Codex

To understand the persistent context given to agents, Codex's documentation on:

```text
AGENTS.md
```

is an interesting resource.

Codex currently reads the `AGENTS.md` files before starting its work and allows combining global instructions with repository-specific instructions. ([OpenAI Developers](https://developers.openai.com/codex/agent-configuration/agents-md?utm_source=chatgpt.com "Custom instructions with AGENTS.md"))

Recommended uses include:

```text
commandes de build
```

```text
tests
```

```text
conventions du dépôt
```

and:

```text
attentes de review.
```

([OpenAI Developers](https://developers.openai.com/codex/learn/best-practices?utm_source=chatgpt.com "Best practices | ChatGPT Learn"))

This documentation helps clarify the difference between:

```text
AGENTS.md
    ↓
comment l’agent doit travailler
```

and:

```text
OpenSpec
    ↓
ce que le logiciel doit faire.
```

---

# 16.25 Skills and agents

To go further in agent workflows, **skills** allow providing agents with specialized instructions and resources for specific tasks.

Codex's documentation currently describes a skill as a collection grouping instructions, resources, and optionally scripts to enable an agent to follow a specialized workflow more reliably. ([OpenAI Developers](https://developers.openai.com/codex/build-skills?utm_source=chatgpt.com "Build skills | ChatGPT Learn"))

This concept helps understand the architecture:

```text
Skills
    ↓
HOW TO PERFORM A WORKFLOW

OpenSpec
    ↓
WHAT THIS PROJECT CHANGE REQUIRES.
```

---

# 16.26 Claude Code and `CLAUDE.md`

For Claude Code, the equivalent resource concerns:

```text
CLAUDE.md.
```

Anthropic's documentation describes `CLAUDE.md` as a persistent context mechanism loaded at the start of conversations. It also clarifies that it is **context**, not a technically enforced constraint. ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory?utm_source=chatgpt.com "How Claude remembers your project - Claude Code Docs"))

This distinction is important:

```text
Instruction
    ↓
le modèle doit essayer de la respecter
```

is not equivalent to:

```text
Enforcement
    ↓
le système empêche techniquement
la violation.
```

---

# 16.27 Instructions, specs, tests, and enforcement

We can thus distinguish four levels.

```text
AGENTS.md / CLAUDE.md
    ↓
Instructions à l’agent
```

```text
OpenSpec
    ↓
Contrat attendu
```

```text
Tests
    ↓
Vérification exécutable
```

```text
CI / hooks / permissions
    ↓
Enforcement technique
```

These four mechanisms should not be confused.

A file:

```text
AGENTS.md
```

stating:

```text
Always run tests.
```

does not mathematically guarantee:

```text
que les tests ont été exécutés.
```

Similarly, a spec indicating:

```text
The system SHALL reject disabled users.
```

does not automatically guarantee:

```text
que le code le fait.
```

One must:

```text
specification
+
implementation
+
verification.
```

---

# 16.28 Recommended resources by theme

For quick reference:

|Need|Resource|
|---|---|
|Discover OpenSpec|OpenSpec Getting Started ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/README.md "OpenSpec/docs/README.md at main · Fission-AI/OpenSpec · GitHub"))|
|Understand the philosophy|OpenSpec Concepts ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md "OpenSpec/docs/concepts.md at main · Fission-AI/OpenSpec · GitHub"))|
|Work on legacy|Existing Projects, indexed by OpenSpec documentation ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))|
|Configure OpenSpec|Customization ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/customization.md "OpenSpec/docs/customization.md at main · Fission-AI/OpenSpec · GitHub"))|
|Compare with another SDD|GitHub Spec Kit ([GitHub](https://github.com/github/spec-kit/blob/main/README.md "spec-kit/README.md at main · github/spec-kit · GitHub"))|
|Learn Requirements Engineering|IREB CPRE ([CPRE](https://cpre.ireb.org/en?utm_source=chatgpt.com "CPRE - IREB"))|
|RE resources in French|IREB Download Center ([CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads "Download Center – CPRE"))|
|Normative RE reference|ISO/IEC/IEEE 29148 ([ISO](https://www.iso.org/standard/72089.html "ISO/IEC/IEEE 29148:2018 - Systems and software engineering — Life cycle processes — Requirements engineering"))|
|Understand MUST/SHALL/SHOULD|RFC 2119 + RFC 8174 ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc2119?utm_source=chatgpt.com "Key words for use in RFCs to Indicate Requirement Levels"))|
|Deepen Given/When/Then|Cucumber BDD ([Cucumber](https://cucumber.io/docs/bdd/?utm_source=chatgpt.com "BDD - Behaviour-Driven Development"))|
|Improve Scenarios|Better Gherkin ([Cucumber](https://cucumber.io/docs/bdd/better-gherkin/?utm_source=chatgpt.com "Writing better Gherkin"))|
|Document architecture decisions|ADR / MADR ([Architectural Decision Records](https://adr.github.io/?utm_source=chatgpt.com "Architectural Decision Records (ADRs) \| Architectural ..."))|
|Configure Codex|`AGENTS.md` ([OpenAI Developers](https://developers.openai.com/codex/agent-configuration/agents-md?utm_source=chatgpt.com "Custom instructions with AGENTS.md"))|
|Configure Claude Code|`CLAUDE.md` ([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory?utm_source=chatgpt.com "How Claude remembers your project - Claude Code Docs"))|

---

# 16.29 Deep dive path — level 1

For a developer wanting to simply become proficient with OpenSpec:

```text
1. OpenSpec README

2. Getting Started

3. Créer un petit change

4. Core Concepts

5. Existing Projects

6. Refaire un change Brownfield

7. Relire les artefacts
   après implémentation
```

Objective:

```text
être capable de réaliser
correctement un cycle OpenSpec.
```

---

# 16.30 Deep dive path — level 2

To improve spec quality:

```text
OpenSpec
    ↓
RFC 2119 / RFC 8174
    ↓
IREB Foundation
    ↓
BDD
    ↓
Better Gherkin
```

Objective:

```text
écrire de meilleurs Requirements
et de meilleurs Scenarios.
```

Particularly focus on:

```text
ambiguïté
atomicité
observabilité
scénarios négatifs
limites
terminologie normative.
```

---

# 16.31 Deep dive path — level 3

For complex projects:

```text
Requirements Engineering
    ↓
Requirements Elicitation
    ↓
Requirements Management
    ↓
Requirements Modeling
    ↓
ADR
    ↓
OpenSpec Customization
```

Objective:

```text
maîtriser non seulement l’outil,
mais également l’ingénierie
des exigences qui le sous-tend.
```

---

# 16.32 Further study — Agent-assisted software development

For working with multiple agents:

```text
OpenSpec
    ↓
AGENTS.md / CLAUDE.md
    ↓
Skills
    ↓
multi-agent
    ↓
independent review
    ↓
CI / tests
```

The objective is to build:

```text
un système dans lequel
la connaissance importante
appartient au repository
```

rather than:

```text
une conversation particulière.
```

---

# 16.33 Recommended reading exercise

Choose an existing feature of a software application.

For example:

```text
Password Reset
```

Then try to produce:

```text
5 Requirements maximum
```

and:

```text
2 à 4 Scenarios
par Requirement.
```

Then ask yourself:

```text
Ces Requirements décrivent-ils
le comportement
ou l’implémentation ?
```

Then:

```text
Un développeur pourrait-il
changer totalement la technologie
sans modifier la spec ?
```

Finally:

```text
Chaque Scenario
peut-il conduire à une vérification ?
```

This exercise is often more useful than immediately writing a large volume of specs.

---

# 16.34 Comparative exercise: OpenSpec / BDD

Take a rule:

```text
Une invitation expire après 48 heures.
```

Write:

### OpenSpec Requirement

```markdown
### Requirement: Invitation Expiration

The system SHALL reject
an invitation 48 hours after creation
if it has not already been accepted or revoked.
```

Then:

### Scenario

```markdown
#### Scenario: Expired invitation

- GIVEN an active invitation
- AND more than 48 hours have elapsed
- WHEN the invitation is submitted
- THEN the invitation SHALL be rejected
```

Then:

### Gherkin

```gherkin
Scenario: Expired invitation
  Given an active project invitation
  And the invitation is more than 48 hours old
  When the user attempts to accept it
  Then the invitation is rejected
```

Then:

### Test

```python
def test_expired_invitation_is_rejected():
    ...
```

You get:

```text
Requirement
    ↓
Scenario
    ↓
Executable example
    ↓
Test.
```

---

# 16.35 Comparative exercise: OpenSpec / ADR

Consider:

```text
Les invitations sont stockées
dans une table séparée
des memberships.
```

Ask yourself:

```text
Est-ce un Requirement ?
```

Answer:

```text
probablement non.
```

This is:

```text
une décision d’architecture.
```

It can appear in:

```text
design.md.
```

Ask for:

```text
Cette décision est-elle
architecturalement significative
et durable au-delà de ce change ?
```

If yes:

```text
elle peut devenir un ADR.
```

---

# 16.36 Comparative Exercise: OpenSpec / AGENTS.md

Classify the following sentences.

```text
Run pytest before completing a change.
```

→ :

```text
AGENTS.md / CLAUDE.md
```

---

```text
A disabled account SHALL NOT authenticate.
```

→ :

```text
OpenSpec
```

---

```text
Use PostgreSQL for session persistence.
```

→ according to context:

```text
design.md
ou ADR
```

---

```text
Add a regression test for disabled users.
```

→ :

```text
tasks.md
```

---

```text
Click "Reset Password"
to request a new password.
```

→ :

```text
documentation utilisateur.
```

This exercise allows you to verify that you have mastered:

```text
la séparation des responsabilités
documentaires.
```

---

# 16.37 Minimal Glossary to Remember

### Capability

```text
Domaine fonctionnel relativement stable
du logiciel.
```

### Requirement

```text
Comportement ou contrainte
que le système doit respecter.
```

### Scenario

```text
Exemple concret permettant
d’interpréter et vérifier un Requirement.
```

### Proposal

```text
Intention et périmètre
d’un changement.
```

### Design

```text
Approche technique retenue.
```

### Tasks

```text
Travail nécessaire
à l’implémentation.
```

### Delta Spec

```text
Transformation fonctionnelle
par rapport aux specs actuelles.
```

### Archive

```text
Historique d’un change terminé.
```

### Brownfield

```text
Projet existant possédant déjà
code, comportement et contraintes.
```

### Spec Drift

```text
Divergence entre la spec
et la réalité du logiciel.
```

---

# 16.38 Essential Commands to Know

Rather than memorizing all variations, it's important to understand the conceptual role of:

```text
/opsx:explore
```

```text
réfléchir et analyser.
```

---

```text
/opsx:propose
```

```text
créer le changement
et ses artefacts de planification.
```

---

```text
/opsx:apply
```

```text
implémenter le changement.
```

---

```text
/opsx:sync
```

```text
répercuter les Delta Specs
dans les specs principales
sans terminer nécessairement le change.
```

---

```text
/opsx:archive
```

```text
finaliser et conserver
l’histoire du changement.
```

The current README also describes an extended workflow including `new`, `continue`, `ff`, `verify`, `bulk-archive`, and `onboard`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

The exact syntax may depend on the agent used; the official documentation recommends referring to what `openspec init` displays for the chosen integration. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

---

# 16.39 Concepts to Understand Rather Than Commands

It's more important to understand:

```text
Current State
```

```text
Change
```

```text
Delta
```

```text
Implementation
```

```text
Verification
```

```text
New Current State
```

than to memorize:

```text
la syntaxe exacte
de chaque slash command.
```

We can summarize:

```mermaid
graph LR
    S0[Current Specs]
    --> D[Delta]
    --> I[Implementation]
    --> V[Verification]
    --> A[Archive]
    --> S1[Updated Specs]
```

Commands may evolve.

The model remains much more important.

---

# 16.40 Resources and Versions

An important point for this course is that:

```text
OpenSpec
Spec Kit
Codex
Claude Code
```

are actively evolving projects.

For example, the current OpenSpec README distinguishes between a default profile and an extended workflow, specifies different invocation syntaxes depending on agents, and regularly announces new features. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/README.md "OpenSpec/README.md at main · Fission-AI/OpenSpec · GitHub"))

Therefore, it's important to distinguish between:

```text
CONCEPTS
```

which evolve relatively slowly,

and:

```text
COMMANDS
VERSIONS
SUPPORTED AGENTS
CONFIGURATION
```

which can evolve quickly.

---

# 16.41 Document Verification Rule

For information such as:

```text
Que signifie une Delta Spec ?
```

you can generally reason based on the OpenSpec model.

For information such as:

```text
Quelle commande existe
dans la dernière version ?
```

or:

```text
Cet agent est-il actuellement supporté ?
```

you should consult:

```text
la documentation officielle actuelle.
```

This distinction is essential in a field as new as agent-assisted software development.

---

# 16.42 Priority Resources for This Course

If a student could retain only a few references, we could suggest:

```text
1. OpenSpec Documentation

2. OpenSpec Concepts

3. OpenSpec Existing Projects

4. RFC 2119 / RFC 8174

5. IREB CPRE Foundation

6. Cucumber BDD

7. Better Gherkin

8. ADR / MADR

9. GitHub Spec Kit

10. Documentation de l’agent utilisé
```

These resources cover almost all dimensions addressed in this course:

```text
outil
requirements
scenarios
architecture
workflow
agents.
```

---

# 16.43 Conceptual Map of Resources

```mermaid
graph TD
    SDD[Spec-Driven Development]

    SDD --> OS[OpenSpec]
    SDD --> SK[GitHub Spec Kit]

    OS --> RE[Requirements Engineering]

    RE --> ISO[ISO 29148]
    RE --> IREB[IREB CPRE]
    RE --> RFC[RFC 2119 / 8174]

    RE --> BDD[BDD]
    BDD --> CUC[Cucumber / Gherkin]

    SDD --> ARCH[Architecture]
    ARCH --> ADR[ADR / MADR]

    SDD --> AI[Agentic Coding]

    AI --> AG[AGENTS.md]
    AI --> CL[CLAUDE.md]
    AI --> SKILLS[Skills]

    OS --> GIT[Git]
    ADR --> GIT
    AG --> GIT
    CL --> GIT
```

This map reminds us that:

```text
OpenSpec
```

is not an isolated discipline.

It lies at the intersection of:

```text
Requirements Engineering
+
Software Architecture
+
Git
+
Agentic Coding
+
BDD.
```

---

# 16.44 Going Further

Once OpenSpec is mastered, the areas to explore further are:

```text
Requirements Engineering
```

to better write and manage requirements;

```text
BDD
```

to improve discovery and examples;

```text
Software Architecture
```

to improve designs;

```text
ADR
```

to preserve key decisions;

```text
Testing
```

to transform behaviors into evidence;

```text
Agentic Engineering
```

to effectively organize multiple agents;

```text
Git / CI
```

to make the entire process versionable and verifiable.

OpenSpec then becomes:

```text
une pièce
dans un système d’ingénierie
plus vaste.
```

---

# General Course Conclusion

We started from a simple problem:

```text
Les agents IA savent écrire
de plus en plus de code.
```

But this creates a more fundamental question:

```text
Qui détermine précisément
ce qu’ils doivent construire ?
```

The prompt-driven development alone can work for simple tasks:

```text
Humain
    ↓
Prompt
    ↓
Agent
    ↓
Code
```

But when changes become complex, implicit decisions increase.

Spec-Driven Development then proposes:

```text
Humain
    ↓
Intention
    ↓
Specification
    ↓
Agent
    ↓
Implementation.
```

OpenSpec structures this approach around:

```text
proposal
```

```text
specs
```

```text
design
```

```text
tasks
```

and:

```text
changes.
```

Its official philosophy remains currently:

```text
fluid not rigid
iterative not waterfall
easy not complex
brownfield-first.
```

([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md "OpenSpec/docs/concepts.md at main · Fission-AI/OpenSpec · GitHub"))

The model we've studied throughout this course can ultimately be represented by:

```mermaid
flowchart TD
    H[Besoin humain]

    H --> E[Explore]

    E --> P[Proposal]

    P --> S[Specs]

    S --> D[Design]

    D --> T[Tasks]

    T --> I[Implementation]

    I --> TEST[Tests]

    TEST --> V[Verification]

    V -->|Divergence| U[Update / Correct]

    U --> S
    U --> D
    U --> T
    U --> I

    V -->|Conforme| A[Archive]

    A --> CURRENT[Updated Current Specs]

    CURRENT --> NEXT[Next Change]
```

The key point is not:

```text
d’utiliser toutes les commandes OpenSpec.
```

Nor:

```text
de produire le maximum
de fichiers Markdown.
```

It is to make explicit:

```text
les décisions
```

which would otherwise be:

```text
cachées dans les prompts
```

```text
dispersées dans le code
```

```text
oubliées dans les conversations
```

or:

```text
réinventées par chaque agent.
```

We can summarize the entire course with a formula:

```text
INTENTION
    ↓
SPECIFICATION
    ↓
AGREEMENT
    ↓
IMPLEMENTATION
    ↓
VERIFICATION
    ↓
EVOLUTION
```

And for OpenSpec:

```text
SPECₙ
+
Δ
=
SPECₙ₊₁
```

The code could be:

```text
réécrit
refactorisé
migré
généré par un autre agent
```

but as long as the behavior remains identical:

```text
le contrat peut rester stable.
```

This is ultimately the main idea of **Spec-Driven Development**:

> **Code is an implementation of the system. Specification is the explicit expression of what we have decided the system must do.**

# 17. Practical Annexes — OpenSpec Cheat Sheet

This chapter did not belong to the initial course plan. It constitutes an **operational appendix** intended to be used during a real project.

The goal is no longer to explain in detail the concepts studied in previous chapters, but to quickly have access to:

```text
commandes
templates
checklists
arbres de décision
anti-patterns
rappels de syntaxe
```

We can view this chapter as:

```text
COURS
    ↓
comprendre OpenSpec

CHAPITRE 17
    ↓
utiliser OpenSpec
```

The current OpenSpec documentation still organizes the model around specs representing the common behavior, changes representing work units, artifacts such as proposal/specs/design/tasks, and Delta Specs describing modifications. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

## 17.1 One-Page Mental Model

OpenSpec can be summarized by:

```text
ÉTAT ACTUEL
openspec/specs/
      ↓

CHANGEMENT
openspec/changes/<change>/
      ↓

proposal.md
      ↓
Pourquoi ?

specs/
      ↓
Qu'est-ce qui change ?

design.md
      ↓
Comment allons-nous le réaliser ?

tasks.md
      ↓
Quel travail faut-il effectuer ?

implementation
      ↓
Code + tests

archive
      ↓

NOUVEL ÉTAT ACTUEL
openspec/specs/
```

```mermaid
flowchart LR
    S0[Current Specs]
    --> C[Change]

    C --> P[Proposal]
    C --> S[Delta Specs]
    C --> D[Design]
    C --> T[Tasks]

    P --> I[Implementation]
    S --> I
    D --> I
    T --> I

    I --> V[Verification]
    V --> A[Archive]

    A --> S1[Updated Current Specs]
```

The central principle of Delta Specs remains:

```text
SPECₙ
+
Δ
=
SPECₙ₊₁
```

OpenSpec explicitly describes deltas as what allows expressing a local modification with `ADDED`, `MODIFIED`, or `REMOVED` rather than rewriting the entire system. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

# 17.2 Minimal Tree Structure

A typical project may contain:

```text
project/
├── openspec/
│   ├── config.yaml
│   │
│   ├── specs/
│   │   ├── authentication/
│   │   │   └── spec.md
│   │   └── users/
│   │       └── spec.md
│   │
│   └── changes/
│       ├── add-github-auth/
│       │   ├── proposal.md
│       │   ├── design.md
│       │   ├── tasks.md
│       │   └── specs/
│       │       └── authentication/
│       │           └── spec.md
│       │
│       └── archive/
│
├── src/
└── tests/
```

A **change** is a work unit located under `openspec/changes/<name>/` and groups the artifacts necessary for that evolution. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/glossary.md?utm_source=chatgpt.com "glossary.md - Fission-AI/OpenSpec"))

---

# 17.3 Minimal Workflow

When the need is already sufficiently clear:

```text
/opsx:propose
    ↓
review
    ↓
/opsx:apply
    ↓
review / tests
    ↓
/opsx:archive
```

The current documentation presents `/opsx:propose` as the shortcut that creates the change and generates the necessary artifacts before implementation with the `spec-driven` schema. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md?utm_source=chatgpt.com "OpenSpec/docs/commands.md at main"))

---

# 17.4 Workflow with Exploration

When the need is ambiguous:

```text
/opsx:explore
    ↓
comprendre
    ↓
/opsx:propose
    ↓
review
    ↓
/opsx:apply
    ↓
verification
    ↓
/opsx:archive
```

The current guide recommends starting with `/opsx:explore` when still trying to determine what to do, and moving directly to `/opsx:propose` when the need is already clear. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

---

# 17.5 Expanded Workflow

When you want to control the creation of artifacts more finely:

```text
/opsx:new
    ↓
/opsx:continue
    ↓
/opsx:continue
    ↓
...
```

or:

```text
/opsx:new
    ↓
/opsx:ff
```

then:

```text
/opsx:apply
    ↓
/opsx:verify
    ↓
/opsx:archive
```

The current workflow distinguishes the Core fast path from additional actions such as `new`, `continue`, `ff`, or `verify` when those are enabled. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

---

# 17.6 Essential Commands

| Command | Role |
|---|---|
| `/opsx:explore` | Understand a problem or a part of the project |
| `/opsx:propose` | Create the change and its planning artifacts |
| `/opsx:update` | Review the change artifacts |
| `/opsx:apply` | Implement the tasks |
| `/opsx:sync` | Propagate deltas into main specs |
| `/opsx:archive` | Complete and archive the change |
| `/opsx:new` | Explicitly create the skeleton of a change |
| `/opsx:continue` | Progressively produce the next artifacts |
| `/opsx:ff` | Quickly produce planning artifacts |
| `/opsx:verify` | Compare implementation and artifacts |

The current OPSX documentation describes `propose`, `explore`, `new`, `continue`, `ff`, `apply`, and `update` according to these general responsibilities. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/opsx.md?utm_source=chatgpt.com "OpenSpec/docs/opsx.md at main"))

---

# 17.7 Quickly Choosing a Command

```mermaid
flowchart TD
    A["J'ai une demande"]

    A --> B{"Le besoin est-il clair ?"}

    B -->|Non| E["/opsx:explore"]

    B -->|Oui| C{"Je veux générer directement le plan ?"}

    C -->|Oui| P["/opsx:propose"]

    C -->|Non| N["/opsx:new"]

    N --> D{"Progressivement ?"}

    D -->|Oui| CONT["/opsx:continue"]
    D -->|Non| FF["/opsx:ff"]

    P --> APPLY["/opsx:apply"]
    CONT --> APPLY
    FF --> APPLY
```

---

# 17.8 Naming a Change

Prefer:

```text
add-github-auth
```

```text
prevent-disabled-user-login
```

```text
reduce-session-timeout
```

```text
archive-project
```

```text
remove-legacy-xml-api
```

Avoid:

```text
changes
```

```text
fix
```

```text
update-stuff
```

```text
feature-2
```

```text
misc
```

The name should allow understanding:

```text
l'intention principale
```

without immediately reading the folder's contents.

The OpenSpec concept of a change precisely corresponds to **a work unit**, typically a coherent feature or fix. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/glossary.md?utm_source=chatgpt.com "glossary.md - Fission-AI/OpenSpec"))

---

# 17.9 Minimal `proposal.md` Template

```markdown
# Proposal: <titre>

## Intent

<Pourquoi ce changement est nécessaire.>

## Scope

In scope:

- ...
- ...
- ...

## Out of Scope

- ...
- ...
- ...

## Impact

Affected capabilities:

- ...
- ...

Affected systems/components:

- ...
```

The proposal should primarily answer:

```text
WHY
+
SCOPE
```

and not explain the entire implementation.

---

# 17.10 `proposal.md` Checklist

Before validation:

```text
[ ] Le problème est-il clairement identifié ?

[ ] La raison du changement est-elle explicite ?

[ ] Le périmètre est-il compréhensible ?

[ ] Les principaux non-goals sont-ils écrits ?

[ ] Les capabilities impactées sont-elles identifiées ?

[ ] Le proposal contient-il des décisions techniques
    qui devraient plutôt être dans design.md ?

[ ] Le change représente-t-il une intention cohérente ?
```

---

# 17.11 Bad Proposal

```markdown
# Add GitHub Authentication

Add GitHub authentication.
```

Problem:

```text
le fichier existe
mais n'ajoute pratiquement aucune information.
```

---

# 17.12 Better Proposal

```markdown
# Proposal: Add GitHub Authentication

## Intent

Allow existing users to authenticate
using a GitHub identity associated
with their local account.

## Scope

In scope:

- associate one GitHub identity;
- authenticate using that identity;
- reject unknown GitHub identities;
- preserve the existing session mechanism.

## Out of Scope

- automatic account creation;
- GitHub profile synchronization;
- additional OAuth providers;
- replacement of password authentication.
```

We now know:

```text
ce qui est voulu
```

and:

```text
ce qui ne l'est pas.
```

---

# 17.13 Requirement Template

```markdown
### Requirement: <Nom stable du Requirement>

The system SHALL <comportement observable>.

#### Scenario: <Nom du scénario>

- GIVEN <contexte>
- WHEN <événement>
- THEN <résultat observable>
```

Example:

```markdown
### Requirement: Disabled Account Authentication

The system SHALL reject authentication
for a disabled account.

#### Scenario: Disabled user submits valid credentials

- GIVEN a disabled registered user
- WHEN valid credentials are submitted
- THEN authentication SHALL be rejected
```

---

# 17.14 Requirement Checklist

A good Requirement should be:

```text
[ ] Compréhensible

[ ] Atomique

[ ] Observable

[ ] Vérifiable

[ ] Suffisamment précis

[ ] Indépendant d'un détail technique inutile

[ ] Stable face à un refactoring

[ ] Cohérent avec les autres Requirements
```

A particularly useful question:

```text
Puis-je changer totalement
la manière de l'implémenter
sans devoir changer cette phrase ?
```

If yes:

```text
la séparation WHAT / HOW
est probablement bonne.
```

---

# 17.15 Detecting an Overly Vague Requirement

Beware of:

```text
fast
```

```text
secure
```

```text
easy
```

```text
robust
```

```text
properly
```

```text
efficient
```

```text
user-friendly
```

For example:

```markdown
The system SHALL provide secure authentication.
```

does not define:

```text
ce que signifie "secure".
```

---

# 17.16 Detecting an Overly Technical Requirement

Beware of:

```text
PostgreSQL
Redis
FastAPI
React
Kafka
Repository
Controller
Service
SQL query
class
function
```

in a Requirement.

For example:

```markdown
The system SHALL store sessions
in a Redis hash.
```

might be an implementation detail if the actual contract is simply:

```markdown
The system SHALL preserve
an authenticated session
until expiration or invalidation.
```

---

# 17.17 Scenario Template

```markdown
#### Scenario: <situation>

- GIVEN <état initial>
- AND <précondition supplémentaire>
- WHEN <action ou événement>
- THEN <résultat principal>
- AND <résultat supplémentaire>
```

A Scenario should generally answer:

```text
Dans cette situation précise,
qu'est-ce que le système garantit ?
```

---

# 17.18 Scenarios to Look For

For a significant feature:

```text
Happy Path
```

```text
Permission denied
```

```text
Invalid input
```

```text
Missing resource
```

```text
Already existing
```

```text
Expired
```

```text
Disabled
```

```text
Already consumed
```

```text
Boundary condition
```

```text
Concurrent action
```

It's not necessary to create all ten.

You should select:

```text
les cas portant
une véritable décision comportementale.
```

---

# 17.19 Delta Spec Template — Addition

```markdown
## ADDED Requirements

### Requirement: <Nouvelle fonctionnalité>

The system SHALL ...

#### Scenario: ...

- GIVEN ...
- WHEN ...
- THEN ...
```

Current OpenSpec deltas are precisely intended to describe what changes relative to the existing source of truth. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

# 17.20 Delta Spec Template — Modification

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout

The system SHALL expire
an inactive authenticated session
after 15 minutes.

#### Scenario: Idle session expires

- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session SHALL be invalidated
```

The key point is:

```text
MODIFIED
    ↓
nouvelle définition complète
du Requirement concerné
```

and not simply:

```text
30 → 15
```

isolated from its context.

---

# 17.21 Delta Spec Template — Deletion

```markdown
## REMOVED Requirements

### Requirement: Legacy XML API

Reason:
The legacy interface is being retired.

Migration:
Clients must use the REST API.
```

A significant deletion should ideally allow understanding:

```text
ce qui disparaît
+
pourquoi
+
comment migrer lorsque nécessaire.
```

# 17.22 Template Delta Spec — Renaming

The OpenSpec convention also supports renaming deltas; OpenSpec tools recognize `RENAMED` sections in addition to `ADDED`, `MODIFIED`, and `REMOVED`. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/164?utm_source=chatgpt.com "Change 'my-task' has issues · Issue #164 · Fission-AI/OpenSpec"))

Conceptually:

```markdown
## RENAMED Requirements

- FROM: `### Requirement: Old Name`
- TO: `### Requirement: New Name`
```

Renaming should be used when:

```text
l'identité du Requirement reste la même
mais son nom doit évoluer.
```

---

# 17.23 Choosing Between ADDED and MODIFIED

Question:

```text
Le comportement existait-il déjà
comme Requirement ?
```

### No

```text
ADDED
```

### Yes, but its rule changes

```text
MODIFIED
```

Example:

```text
GitHub login n'existait pas
    ↓
ADDED
```

```text
Session timeout 30 min → 15 min
    ↓
MODIFIED
```

---

# 17.24 Choosing Between MODIFIED and ADDED

Incorrect:

```text
Requirement existant :
Session Timeout
```

Then:

```markdown
## ADDED Requirements

### Requirement: New Session Timeout
...
```

We create two competing concepts.

Prefer:

```markdown
## MODIFIED Requirements

### Requirement: Session Timeout
...
```

when we are actually transforming the same contract.

---

# 17.25 Delta Spec Checklist

```text
[ ] Le delta contient-il uniquement
    les comportements modifiés ?

[ ] Ai-je copié toute la spec actuelle inutilement ?

[ ] ADDED correspond-il réellement à quelque chose de nouveau ?

[ ] MODIFIED correspond-il à un Requirement existant ?

[ ] REMOVED explique-t-il suffisamment la suppression ?

[ ] Chaque Requirement possède-t-il
    au moins un Scenario utile ?

[ ] Le delta décrit-il le comportement
    plutôt que les fichiers modifiés ?
```

---

# 17.26 Template `design.md`

```markdown
# Design: <titre>

## Context

<Architecture existante pertinente.>

## Goals

- ...
- ...

## Non-Goals

- ...
- ...

## Decisions

### Decision: <nom>

<Choix technique.>

Rationale:

- ...
- ...

Alternatives considered:

- ...
- ...

## Data Model

...

## Flow

...

## Migration

...

## Risks

...
```

Not everything is mandatory.

The progressive rigor principle of OpenSpec instead encourages an appropriate level of detail based on complexity and risk. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 17.27 Questions a Good Design Can Answer

```text
Quelle architecture existante devons-nous respecter ?
```

```text
Quelles données devons-nous ajouter ou modifier ?
```

```text
Quelles interfaces changent ?
```

```text
Quelle solution avons-nous retenue ?
```

```text
Pourquoi ?
```

```text
Quelles alternatives avons-nous rejetées ?
```

```text
Existe-t-il une migration ?
```

```text
Existe-t-il un rollback ?
```

```text
Quels risques techniques sont importants ?
```

---

# 17.28 What Doesn't Necessarily Belong in `design.md`

Avoid documenting:

```text
variable `i` devient `index`
```

```text
fonction privée de quatre lignes
```

```text
ordre exact des imports
```

```text
nom de toutes les fonctions futures
```

unless these elements actually represent a significant decision.

---

# 17.29 Template `tasks.md`

```markdown
# Tasks

## 1. Persistence

- [ ] 1.1 ...
- [ ] 1.2 ...

## 2. Domain Logic

- [ ] 2.1 ...
- [ ] 2.2 ...

## 3. API

- [ ] 3.1 ...
- [ ] 3.2 ...

## 4. Tests

- [ ] 4.1 ...
- [ ] 4.2 ...

## 5. Documentation

- [ ] 5.1 ...
```

Current standard artifacts are created in dependency order and mutually inform each other: proposal, Delta Specs, design, and tasks. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/glossary.md?utm_source=chatgpt.com "glossary.md - Fission-AI/OpenSpec"))

---

# 17.30 Task Granularity

Too vague:

```markdown
- [ ] Implement authentication
```

Too detailed:

```markdown
- [ ] Create variable `user`
- [ ] Add newline
- [ ] Add first if statement
```

Better:

```markdown
- [ ] Resolve GitHub identity to an existing local user
- [ ] Reject authentication when no association exists
- [ ] Reuse SessionService for successful authentication
- [ ] Add regression tests for unknown identities
```

A useful task corresponds to:

```text
une unité de travail
suffisamment précise
pour déterminer si elle est terminée.
```

---

# 17.31 Checklist Before `/opsx:apply`

Before implementation:

```text
[ ] Le proposal représente-t-il toujours le vrai besoin ?

[ ] Le scope est-il suffisamment précis ?

[ ] Les non-goals importants sont-ils explicites ?

[ ] Les Requirements sont-ils compréhensibles ?

[ ] Les cas négatifs importants sont-ils définis ?

[ ] Le design respecte-t-il l’architecture existante ?

[ ] Les décisions techniques importantes sont-elles justifiées ?

[ ] Les tasks couvrent-elles les Requirements ?

[ ] Une migration doit-elle être prévue ?

[ ] Les risques importants sont-ils identifiés ?
```

If multiple answers are:

```text
non
```

it is probably preferable to:

```text
de continuer la réflexion
avant de produire beaucoup de code.
```

---

# 17.32 During `/opsx:apply`

The mistake would be to consider:

```text
apply lancé
    ↓
spec figée.
```

OpenSpec is explicitly designed as a fluid and iterative workflow rather than a sequence of locked phases. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

If new information arises:

```text
Pause
    ↓
Comprendre
    ↓
Mettre à jour les artefacts pertinents
    ↓
Continuer
```

---

# 17.33 Discovery During Implementation

Example:

```text
Design :
réutiliser SessionService.
```

Then discovery:

```text
SessionService ne supporte
que PasswordAuthenticatedUser.
```

Questions:

```text
Le Requirement change-t-il ?
```

Probably:

```text
non.
```

```text
Le design change-t-il ?
```

Possibly:

```text
oui.
```

```text
Faut-il refactoriser ?
```

Maybe.

We keep:

```text
WHAT
```

while adapting:

```text
HOW.
```

---

# 17.34 When to Update the Spec?

Update the spec if:

```text
une décision comportementale change.
```

Example:

```text
Avant :
une seule identité GitHub.

Après :
plusieurs identités GitHub.
```

Do not modify the spec simply because:

```text
une classe a changé de nom
```

or:

```text
Redis est remplacé par PostgreSQL
```

if the contractual behavior remains unchanged.

---

# 17.35 When to Update the Design?

Update the design if:

```text
l'architecture finale
ne correspond plus
à la décision documentée.
```

Example:

```text
Design initial :
tokens stockés.

Décision finale :
tokens non persistés.
```

Do not leave:

```text
design.md
```

describing an architecture that no longer exists.

---

# 17.36 When to Create a New Change?

Create a new change when:

```text
le nouvel objectif
peut être compris,
développé
ou livré indépendamment.
```

Example:

```text
add-github-auth
```

then discovery:

```text
add-google-auth.
```

Google OAuth may become:

```text
un autre change.
```

---

# 17.37 When to Keep the Same Change?

Keep the same change when:

```text
la compréhension évolue
mais l'intention fondamentale
reste la même.
```

Example:

```text
add-github-auth
```

with:

```text
table users.github_id
```

initially considered,

then:

```text
external_identities
```

finally chosen.

The goal remains:

```text
GitHub Authentication.
```

---

# 17.38 Checklist Before Verification

```text
[ ] Toutes les tasks importantes sont-elles terminées ?

[ ] Les tests passent-ils ?

[ ] Le code compile-t-il / build-t-il ?

[ ] Chaque Requirement possède-t-il une implémentation ?

[ ] Les Scenarios importants sont-ils testés ?

[ ] Les non-goals sont-ils respectés ?

[ ] Le code ajoute-t-il des comportements non demandés ?

[ ] Le design correspond-il encore à l’implémentation ?

[ ] La spec correspond-elle au comportement réellement livré ?
```

---

# 17.39 Traceability Matrix

For critical changes:

| Requirement | Scenario | Task | Code | Test |
|-------------|----------|------|------|------|
| GitHub Authentication | Successful Login | 4.1–4.4 | `auth/github.py` | `test_github_login` |
| Unknown Identity | Unknown Identity | 4.2 | `auth/github.py` | `test_unknown_identity` |
| Disabled Account | Disabled Account | 4.3 | `auth/service.py` | `test_disabled_user` |
| Identity Association | Successful Association | 3.x | `users/identity.py` | `test_identity_link` |

This matrix is not a mandatory OpenSpec artifact.

It becomes useful when:

```text
le coût d’une omission
est important.
```

---

# 17.40 Verify in Both Directions

First direction:

```text
SPEC
    ↓
CODE
```

Question:

```text
Chaque Requirement
a-t-il été implémenté ?
```

Second direction:

```text
CODE
    ↓
SPEC
```

Question:

```text
Le code introduit-il
un comportement important
non prévu par le change ?
```

This second direction particularly helps detect:

```text
Scope Creep.
```

---

# 17.41 Green Tests Do Not Automatically Mean Compliance

```text
TESTS PASS
```

means:

```text
les assertions écrites
sont satisfaites.
```

This does not guarantee:

```text
que toutes les décisions importantes
ont une assertion.
```

Therefore, it is necessary to maintain:

```text
Specs
+
Tests
+
Review.
```

---

# 17.42 Checklist Before Archiving

```text
[ ] Le change est-il réellement terminé ?

[ ] Les artefacts sont-ils cohérents ?

[ ] Les tasks sont-elles à jour ?

[ ] La spec décrit-elle le comportement livré ?

[ ] Le design décrit-il l’architecture finale ?

[ ] Les tests sont-ils présents ?

[ ] Les non-goals sont-ils respectés ?

[ ] La documentation utilisateur doit-elle évoluer ?

[ ] Un ADR doit-il être créé ?

[ ] Les Delta Specs peuvent-elles devenir
    la nouvelle source de vérité ?
```

---

# 17.43 What Archiving Really Means

Archiving conceptually means:

```text
Ce changement
n'est plus seulement proposé.

Il représente désormais
une évolution terminée
du système.
```

The OpenSpec model retains the change artifacts in the history while evolving the main specifications. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/overview.md?utm_source=chatgpt.com "OpenSpec/docs/overview.md at main · Fission-AI ..."))

---

# 17.44 Brownfield — Quick Procedure

On an existing project:

```text
1. Ne pas spécifier tout le logiciel.

2. Choisir le prochain changement réel.

3. Identifier la tranche concernée.

4. Explorer :
   code
   tests
   docs
   Git si nécessaire.

5. Identifier :
   comportement observé
   comportement voulu.

6. Construire la baseline minimale.

7. Créer le change.

8. Décrire le delta.

9. Implémenter.

10. Archiver.

11. La couverture des specs grandit.
```

This strategy corresponds to OpenSpec's current brownfield-first model: describe the part you are about to change rather than prebuild an exhaustive specification. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 17.45 Brownfield — Absolute Rule

```text
WHAT THE CODE DOES
        ≠
WHAT THE SYSTEM SHOULD DO
```

Never automatically transform:

```text
comportement observé
```

into:

```text
Requirement.
```

The code may contain:

```text
un bug
```

```text
du legacy
```

```text
un workaround
```

```text
du code mort.
```

---

# 17.46 Brownfield Exploration Prompt

```text
Analyse la capability <nom> existante.

Identifie :

- les comportements observables ;
- les règles couvertes par les tests ;
- les dépendances importantes ;
- les contradictions entre code,
  tests et documentation ;
- les comportements suspects ;
- les zones d’ambiguïté.

Ne modifie aucun fichier.

Ne transforme pas automatiquement
le comportement du code en Requirement.

Distingue clairement :

1. observations ;
2. hypothèses ;
3. décisions qui nécessitent validation.
```

---

# 17.47 Spec Review Prompt

```text
Relis cette Delta Spec comme reviewer.

Vérifie :

- atomicité des Requirements ;
- ambiguïtés ;
- comportements non observables ;
- détails d’implémentation ;
- Scenarios manquants ;
- edge cases importants ;
- contradictions ;
- scope creep ;
- décisions laissées implicitement à l’agent.

Ne modifie pas encore la spec.

Commence par produire
une liste de problèmes classés
par importance.
```

---

# 17.48 Design Review Prompt

```text
Compare design.md avec :

- proposal.md ;
- les Delta Specs ;
- l’architecture existante.

Recherche :

- choix non justifiés ;
- architecture inutilement complexe ;
- violation de conventions existantes ;
- comportement métier caché dans le design ;
- migration oubliée ;
- concurrence ;
- rollback ;
- sécurité ;
- alternatives importantes non étudiées.
```

---

# 17.49 Final Verification Prompt

```text
Compare :

- proposal.md ;
- Delta Specs ;
- design.md ;
- tasks.md ;
- implémentation ;
- tests.

Pour chaque divergence :

1. indique l’artefact concerné ;
2. indique le comportement attendu ;
3. indique le comportement observé ;
4. classe :
   - erreur de code ;
   - spec obsolète ;
   - design obsolète ;
   - tâche manquante ;
   - test manquant ;
   - scope creep ;
5. propose la correction minimale.

Ne considère pas
que les tests verts suffisent.
```

---

# 17.50 `openspec/config.yaml` — Simple Model

The current configuration can define a schema, inject project context, and add artifact-specific rules. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/customization.md?utm_source=chatgpt.com "OpenSpec/docs/customization.md at main"))

Example:

```yaml
schema: spec-driven

context: |
  Backend: Python / FastAPI
  Database: PostgreSQL
  Tests: pytest

  Public APIs must remain backwards compatible.
  All timestamps are UTC.

rules:
  proposal:
    - Explicitly list important non-goals.

  specs:
    - Keep requirements observable.
    - Avoid implementation details.

  design:
    - Describe migrations when persistence changes.

  tasks:
    - Include tests for important negative scenarios.
```

---

# 17.51 What to Include in `context`?

Good candidates:

```text
stack stable
```

```text
architecture générale
```

```text
conventions globales
```

```text
contraintes applicables
à presque tous les changes
```

Avoid:

```text
le détail d’une feature précise
```

```text
2000 lignes de documentation
```

```text
l’intégralité du README
```

```text
des règles obsolètes.
```

---

# 17.52 OpenSpec vs `AGENTS.md`

Reminder:

```text
AGENTS.md
    ↓
Comment l’agent doit travailler ?
```

```text
OpenSpec
    ↓
Que doit faire le logiciel ?
```

Example:

```text
Run pytest before completion.
```

→ `AGENTS.md`.

```text
Disabled users SHALL NOT authenticate.
```

→ OpenSpec.

---

# 17.53 OpenSpec vs ADR

```text
design.md
    ↓
Pourquoi cette solution
pour ce change ?
```

```text
ADR
    ↓
Pourquoi cette décision architecturale
durable pour le système ?
```

Example:

```text
Use existing SessionService
for GitHub.
```

→ likely `design.md`.

```text
All identity providers
use ExternalIdentity.
```

→ potentially ADR.

---

# 17.54 OpenSpec vs Tests

```text
SPEC
    ↓
Ce qui doit être vrai
```

```text
TEST
    ↓
Comment nous vérifions
une partie de ce contrat
```

Do not choose between:

```text
spec
```

and:

```text
tests.
```

Use:

```text
spec
+
tests.
```

---

# 17.55 OpenSpec vs User Documentation

```text
SPEC
    ↓
The system SHALL expire
reset tokens after 15 minutes.
```

```text
USER DOC
    ↓
Le lien de réinitialisation
reste valide pendant 15 minutes.
```

Information may appear in both mediums:

```text
avec des objectifs différents.
```

But it is important to know:

```text
où se trouve
la source normative.
```

---

# 17.56 The Ten Anti-Patterns to Remember

### 1. Specification After Coding

```text
Code
    ↓
Spec générée pour le justifier.
```

### 2. Vague Requirements

```text
secure
fast
properly
user-friendly.
```

### 3. Implementation-Driven Spec

```text
Redis
classes
SQL
```

in the behavioral contract.

### 4. Over-Specification

```text
50 pages
pour trois lignes de code.
```

### 5. Giant Change

```text
plusieurs intentions indépendantes
dans un seul change.
```

### 6. Spec Rot

```text
Spec
≠
réalité.
```

### 7. AI Spec Without Review

```text
Agent écrit spec + code + tests
sans véritable validation.
```

### 8. Baseline Hallucination

```text
Legacy behavior
    ↓
Requirement automatique.
```

### 9. Cargo Cult OpenSpec

```text
Artefacts présents
mais aucune décision réelle.
```

### 10. Archive Before Reconciliation

```text
Spec ≠ Code
    ↓
archive quand même.
```

---

# 17.57 The Ten Good Questions

Before a change:

```text
1. Quel problème voulons-nous résoudre ?

2. Qu'est-ce qui est réellement décidé ?

3. Qu'est-ce qui reste ambigu ?

4. Quel comportement change ?

5. Quel comportement doit rester identique ?

6. Quels cas négatifs sont importants ?

7. Quelle partie relève du WHAT ?

8. Quelle partie relève du HOW ?

9. Quel est le coût d'une mauvaise décision ?

10. Le niveau de rigueur est-il proportionné ?
```

---

# 17.58 The Ten Good Questions Before Archiving

```text
1. Le proposal représente-t-il
   toujours l’objectif livré ?

2. Le scope est-il respecté ?

3. Les Requirements sont-ils satisfaits ?

4. Les Scenarios importants sont-ils vérifiés ?

5. Le design correspond-il au code ?

6. Les tasks représentent-elles
   correctement l’état final ?

7. Les tests couvrent-ils les risques principaux ?

8. Existe-t-il du scope creep ?

9. Une décision durable mérite-t-elle un ADR ?

10. Les specs principales pourront-elles
    honnêtement devenir la nouvelle vérité ?
```

---

# 17.59 What / How / Work Table

| Information | Artifact |
| --- | --- |
| Why is this change needed? | `proposal.md` |
| What behavior is expected? | `spec.md` |
| Which scenarios must be guaranteed? | `spec.md` |
| Which architecture should be used? | `design.md` |
| Why this data model? | `design.md` |
| What migration should be performed? | `design.md` / `tasks.md` |
| What task remains? | `tasks.md` |
| How is the function implemented? | Code |
| How to verify the behavior? | Tests |
| How should the agent work? | `AGENTS.md` / instructions |
| Why this sustainable architecture? | ADR |
| How to use the feature? | Documentation |

---

# 17.60 Quick Decision Table

| Situation | Recommended Action |
| --- | --- |
| Need still vague | `explore` |
| Clear feature | `propose` |
| Need to control artifact by artifact | `new` + `continue` |
| Need to quickly generate artifacts | `propose` or `new` + `ff` |
| Implementation ready to start | `apply` |
| Understanding changed | Modify/update artifacts |
| Long change, specs to integrate early | `sync` if useful |
| Implementation completed | verify |
| Specs/code consistent | archive |
| New independent goal | new change |
| Same goal, refined understanding | same change |

---

# 17.61 Core vs Expanded in One View

The current Core path prioritizes simplicity, while the expanded workflow adds operations allowing more control over construction and verification. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md?utm_source=chatgpt.com "OpenSpec/docs/getting-started.md at main"))

```text
CORE

explore
propose
apply
update
sync
archive
```

```text
EXPANDED / actions supplémentaires

new
continue
ff
verify
...
```

Do not conclude:

```text
Expanded
=
meilleure qualité.
```

It means rather:

```text
davantage de contrôle explicite
sur certaines opérations.
```

---

# 17.62 Profile Configuration

The current CLI provides, among other things:

```bash
openspec config profile
```

to configure available actions and:

```bash
openspec config profile core
```

as a shortcut to return to the Core preset. Subsequent integration changes are then reflected via the OpenSpec update mechanism. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/cli.md?utm_source=chatgpt.com "cli.md - Fission-AI/OpenSpec"))

---

# 17.63 CLI Validation

OpenSpec also includes CLI commands to inspect and validate artifacts independently of agent-based slash commands. Its CLI documentation explicitly distinguishes the CLI interface from the `/opsx:*` commands used in the assistant. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/cli.md?utm_source=chatgpt.com "cli.md - Fission-AI/OpenSpec"))

It is important to understand:

```text
/opsx:...
```

as:

```text
workflow agentique
```

and:

```text
openspec ...
```

as:

```text
CLI OpenSpec.
```

---

# 17.64 Slash Commands vs CLI

Example:

```text
/opsx:archive
```

is an action executed via the agent.

Whereas:

```bash
openspec archive <change-name>
```

is a CLI command.

Both interfaces can participate in the same lifecycle but should not be confused. OpenSpec documentation explicitly describes the short commands `/opsx:*` as instructions given to the AI assistant to follow its workflow. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/how-commands-work.md?utm_source=chatgpt.com "OpenSpec/docs/how-commands-work.md at main"))

---

# 17.65 Progressive Rigor Principle

We can define three pedagogical levels.

### Light Level

For:

```text
petite feature claire
faible risque.
```

Use:

```text
proposal court
+
quelques Requirements
+
design minimal si nécessaire
+
tasks simples.
```

### Standard Level

For:

```text
feature métier normale
plusieurs edge cases.
```

Add:

```text
non-goals
Scenarios négatifs
design
tests structurés.
```

### Advanced Level

For:

```text
authentification
paiement
permissions
migration
API publique
suppression de données.
```

Optionally add:

```text
threat analysis
migration plan
rollback
traceability matrix
review indépendant
verification renforcée.
```

This adaptation of ceremony level to context aligns with current principles `easy not complex`, `fluid not rigid`, and `iterative not waterfall`. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 17.66 Do Not Measure Quality by Markdown Lines

Bad metric:

```text
1200 lignes de specs
```

Good question:

```text
Combien d'ambiguïtés importantes
avons-nous supprimées ?
```

Bad metric:

```text
37 Scenarios.
```

Good question:

```text
Les cas où le comportement
était réellement ambigu
sont-ils couverts ?
```

Bad metric:

```text
100 % des modules spécifiés.
```

Good question:

```text
Les zones importantes que nous modifions
disposent-elles d’un contrat fiable ?
```

# 17.67 Brownfield Cheat Sheet

```text
NE PAS :

code existant
    ↓
générer toutes les specs.
```

Prefer:

```text
changement réel
    ↓
slice concernée
    ↓
exploration
    ↓
baseline minimale
    ↓
delta
    ↓
implementation
    ↓
archive.
```

The OpenSpec guide dedicated to existing projects specifically emphasizes this incremental and delta-first approach. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/existing-projects.md?utm_source=chatgpt.com "OpenSpec/docs/existing-projects.md at main"))

---

# 17.68 Multi-Agent Cheat Sheet

An interesting workflow:

```mermaid
flowchart LR
    H[Humain]

    H --> A1[Agent A<br/>Explore]
    A1 --> H

    H --> A2[Agent B<br/>Review Specs]
    A2 --> H

    H --> A3[Agent C<br/>Apply]
    A3 --> H

    H --> A4[Agent D<br/>Verify]
    A4 --> H
```

The point is to test whether:

```text
le repository
```

contains enough context for:

```text
l’Agent D
```

to understand the change without having:

```text
la conversation de l’Agent A.
```

---

# 17.69 Ultimate Artifact Test

For each artifact:

```text
Si je supprime ce document,
quelle information importante disparaît ?
```

### `proposal.md`

Must lose:

```text
l'intention
ou
le scope.
```

### `spec.md`

Must lose:

```text
le contrat comportemental.
```

### `design.md`

Must lose:

```text
une décision technique importante.
```

### `tasks.md`

Must lose:

```text
la visibilité sur le travail restant.
```

If the answer is:

```text
rien
```

the artifact might be:

```text
du Cargo Cult.
```

---

# 17.70 Ultimate Requirement Test

Ask:

```text
Deux agents raisonnables
pourraient-ils implémenter
deux comportements métier différents
tout en affirmant respecter cette phrase ?
```

If:

```text
oui
```

the Requirement is likely:

```text
trop ambigu.
```

---

# 17.71 Ultimate Design Test

Ask:

```text
Une personne pourrait-elle comprendre
pourquoi cette architecture
a été choisie
sans relire tout l’historique du chat ?
```

If:

```text
non
```

an important decision is likely:

```text
encore implicite.
```

---

# 17.72 Ultimate Archive Test

Ask:

```text
Si un nouvel agent commence demain
uniquement avec le dépôt,
les specs actuelles
représentent-elles honnêtement
ce que le logiciel doit faire ?
```

If:

```text
non
```

the change:

```text
n'est probablement pas prêt
à devenir de l'histoire.
```

---

# 17.73 Compact Cheat Sheet

```text
PROBLÈME FLOU
    → explore

INTENTION
    → proposal

COMPORTEMENT
    → spec

ÉVOLUTION
    → Delta Spec

CHOIX TECHNIQUE
    → design

TRAVAIL
    → tasks

RÉALISATION
    → apply

PREUVE
    → tests

COHÉRENCE
    → verify / review

NOUVELLE INFORMATION
    → update artifacts

NOUVEL OBJECTIF
    → new change

ÉTAT FINAL
    → archive
```

---

# 17.74 Delta Specs Cheat Sheet

```text
NOUVEAU COMPORTEMENT
    ↓
ADDED
```

```text
COMPORTEMENT EXISTANT MODIFIÉ
    ↓
MODIFIED
```

```text
COMPORTEMENT SUPPRIMÉ
    ↓
REMOVED
```

```text
MÊME COMPORTEMENT,
NOM DU REQUIREMENT MODIFIÉ
    ↓
RENAMED
```

The current OpenSpec validators and conventions recognize these four families of delta headers. ([GitHub](https://github.com/Fission-AI/OpenSpec/issues/164?utm_source=chatgpt.com "Change 'my-task' has issues · Issue #164 · Fission-AI/OpenSpec"))

---

# 17.75 Requirement Cheat Sheet

```text
Requirement
    ↓
UNE RÈGLE

Scenario
    ↓
UN EXEMPLE OBSERVABLE

Design
    ↓
UNE SOLUTION TECHNIQUE

Task
    ↓
UNE ACTION DE DÉVELOPPEMENT
```

Do not mix:

```text
Requirement:
Add column github_id
```

with:

```text
Task:
Add persistence for GitHub identities.
```

---

# 17.76 Review Cheat Sheet

```text
PROPOSAL
    ↓
Résolvons-nous le bon problème ?

SPECS
    ↓
Définissons-nous le bon comportement ?

DESIGN
    ↓
Avons-nous choisi une solution cohérente ?

TASKS
    ↓
Le plan est-il complet ?

CODE
    ↓
Le plan est-il correctement réalisé ?

TESTS
    ↓
Pouvons-nous prouver les comportements importants ?

ARCHIVE
    ↓
La nouvelle source de vérité est-elle honnête ?
```

---

# 17.77 Complete Change Template

```text
openspec/
└── changes/
    └── <change-name>/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── <capability>/
                └── spec.md
```

### `proposal.md`

```markdown
# Proposal: <Title>

## Intent

...

## Scope

In scope:

- ...

## Out of Scope

- ...

## Impact

Affected capabilities:

- ...
```

### Delta Spec

```markdown
## ADDED Requirements

### Requirement: <Name>

The system SHALL ...

#### Scenario: <Name>

- GIVEN ...
- WHEN ...
- THEN ...
```

### `design.md`

```markdown
# Design: <Title>

## Context

...

## Goals

- ...

## Decisions

### Decision: ...

...

## Risks

...
```

### `tasks.md`

```markdown
# Tasks

## 1. ...

- [ ] 1.1 ...
- [ ] 1.2 ...

## 2. Tests

- [ ] 2.1 ...
```

---

# 17.78 Final Review Template

```markdown
# Change Review

## Scope

- [ ] Proposal still reflects delivered scope
- [ ] Non-goals respected

## Requirements

- [ ] Every Requirement implemented
- [ ] Important Scenarios covered
- [ ] No significant undocumented behavior added

## Design

- [ ] Final architecture matches design
- [ ] Important deviations documented
- [ ] Migration and rollback considered where needed

## Tasks

- [ ] Completed work reflected accurately

## Tests

- [ ] Happy paths
- [ ] Important negative paths
- [ ] Regression coverage

## Documentation

- [ ] User/API/operations docs updated where necessary

## Final State

- [ ] Specs and implementation reconciled
- [ ] Change ready for archive
```

---

# 17.79 OpenSpec Cycle Summarized in One Sentence

We can finally summarize OpenSpec as:

> **Explicitly describe the expected state, express changes as versioned deltas, let implementation be guided by these artifacts, then reconcile the result before making this evolution the new source of truth.**

This model aligns with OpenSpec's current principles: a smooth, iterative, lightweight workflow particularly well-suited for existing systems. ([GitHub](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md?utm_source=chatgpt.com "OpenSpec/docs/concepts.md at main"))

---

# 17.80 Final Cheat Sheet Summary

```text
NE CODE PAS
AVANT DE SAVOIR
CE QUE TU VEUX OBTENIR.
```

Also:

```text
NE SUR-SPÉCIFIE PAS
CE QUE TU PEUX
RAISONNABLEMENT LAISSER
À L'IMPLÉMENTATION.
```

Then:

```text
PROPOSAL
    ↓
Pourquoi ?
```

```text
SPEC
    ↓
Quoi ?
```

```text
DESIGN
    ↓
Comment ?
```

```text
TASKS
    ↓
Quel travail ?
```

```text
CODE
    ↓
Réalisation
```

```text
TESTS
    ↓
Preuves
```

```text
VERIFY
    ↓
Cohérence
```

```text
ARCHIVE
    ↓
Mémoire
```

And most importantly:

```text
CODE
≠
SPEC
```

The code indicates:

```text
ce que la machine fait.
```

The spec indicates:

```text
ce que nous avons décidé
qu'elle doit faire.
```

Engineering work consists of maintaining:

```text
SPEC
≈
IMPLEMENTATION
≈
TESTS
```

while allowing:

```text
au design
et au code
d'évoluer.
```

It's this distinction that transforms AI-assisted development from:

```text
"Demande quelque chose au modèle
et regarde ce qu'il code."
```

to:

```text
"Définis un contrat,
fais-le implémenter,
puis vérifie que le logiciel
respecte réellement ce contrat."
```
