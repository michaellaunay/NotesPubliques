---
schema_version: 1
uid: 01M02EX5C2FT3MAEFQXFH3FP5Y
titre: Supervised Project
type: projet
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- genie-logiciel
- architecture-logicielle
- projet-etudiant
- evaluation
resume: 'Supervised Project Topic: design and architecture of a decentralized digital library, carried out in heterogeneous pairs with cross-evaluation between teams.'
niveau: avance
prerequis:
- '[[Architecture des logiciels]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2025-09-14
date_modification: 2026-08-18
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C2WQQ4NQ1VAY93BESD
empreinte_source: dc013e66addb2b27ebd7c7b3ae76cb95
---

The project consists of developing an **MVP (Minimum Viable Product)** for an online digital library.

Throughout the course, we will form **heterogeneous pairs** (combining students with different skills and backgrounds) and work on the various stages of **design** and **development**.  
The goal is for each pair to take ownership of a part of the project in an autonomous and responsible manner.

In turn, the pairs will also be tasked with **evaluating the work of others**. This **peer evaluation** exercise will not only help develop a critical and constructive perspective but also allow for learning to improve their own practices and the quality of their deliverables.  
Peer evaluation will be fully integrated into the **final grade**.

To achieve this, we will follow the principles of the **[Agile Unified Process](https://en.wikipedia.org/wiki/Agile_unified_process) (AUP)**, proposed by Scott Ambler.  
This approach represents a **fusion of agile methods and the Y-cycle**, combining the rigor of object-oriented modeling with the flexibility of short, incremental iterations.  
It also encourages collaborative practices such as **Pair Programming**, promoting code quality, knowledge sharing, and error reduction.

It is imperative to rely on excerpts from my course on [**Software Architecture**](https://github.com/michaellaunay/NotesPubliques/blob/master/cours/Architecture%20des%20logiciels.md) provided in the appendices.

# Subject: Design and Architecture of a Decentralized Digital Library

## General Overview

The project consists of developing a library of digitized works. Each library user can propose digital files and request their sharing. For example, works may be scanned books in PDF format; **this raises the issue of intellectual property, which will be resolved through moderation by librarians**.

For compatibility with existing systems, the **development language imposed by the client is Python**.

The **web framework** chosen for the server side is **Pyramid**, and the template language used is **TAL/METAL** (derived from Zope/Plone, ensuring compatibility with the historical context).

On the client side, the choice is left to the developers:

- either **SolidJS**, a modern "React-like" framework based on JSX, performant and flexible,
- or **Bootstrap**, a more traditional solution ("old school") but simple to implement and quick for prototyping.

The documents **managed** by the application must be handled through a Git repository rather than a traditional **database**, because in the long run, an application will need to be developed that allows terminals (computer or mobile phone) to access the texts in the form of a **file tree**. For those not comfortable with Git, there is a series of free training videos: [https://www.youtube.com/watch?v=0sGQgfUdCAY](https://www.youtube.com/watch?v=0sGQgfUdCAY)

However, it is required that **each feature be developed in a modular way**, independent of the rest of the system, and be **usable and testable from the command line** to facilitate continuous integration and unit testing.

Given the time constraints, the use of **artificial intelligence** is **strongly recommended**, but it must be **fully documented and traceable**. Conversations (prompts) will be discussed in class. To prepare for this, students must, before the class, watch and understand the video: [**The 4 Steps to Train an LLM**](https://www.youtube.com/watch?v=YcIbZGTRMjI).

This project serves as a pedagogical support to address the concepts of **object-oriented software architecture**, **UML modeling**, **design patterns**, and **documentation**.

During the course, students will work in **heterogeneous pairs** (with different skills and backgrounds). Each pair will be tasked with taking charge of a portion of the design and development, then presenting and justifying their choices.

It is imperative to respect the **extracts from the Software Architecture course** provided in the appendices (architect roles, OO design, quality attributes, architectural views, documentation, importance of naming, etc.).

---

### Project Context

The association **CultureDiffusion** aims to create a **decentralized digital library**.

#### Functional Objectives:

- Allow each member to digitize works in PDF format and offer them for borrowing.
- Enable text recognition of digitized works via multiple AI tools (Gemini, Pixtral).
- Provide free access to public domain works.
- Allow renting "digital" works under copyright for a two-week period.
- Automatically distribute works that have become copyright-free to all members with available shared disk space.
- Allow downloading works in Markdown format.
- Manage the process by which librarians ensure the **moderation** of works deposited on the platform by members (verification, metadata enrichment, validation or rejection).
- Manage rights and copies according to current legislation.

#### Library Repository Structure (directory metaphor):

- `fond_commun` : copyright-free works provided by the association.
- `emprunts` : works under copyright that are borrowed, encrypted with the member's key.
- `séquestre` : works under copyright pending, managed by the association with restricted access.
- `a_moderer` : works proposed by members, pending validation by a librarian.

#### Work Classification:

- **Books**: Comics, Novels, Youth, Technical, Education, Culture, Health, etc.
- **Music**: Classical, Jazz, Pop, Metal, etc.
- **Videos**: Sci-Fi, History, Series, Documentaries, etc.
- **Articles**.  
    A work may belong to multiple categories simultaneously.

### Required Work

#### Part 1: Analysis and Glossary

1. Identify the **concepts** (entities, roles, actions, properties) in the requirements specification.
2. Develop a **business glossary** and a **technical glossary** (clear definitions, sorted alphabetically).
3. Justify your vocabulary choices in relation to the importance of **names and naming conventions (5.5)**.

#### Part 2: UML Modeling

- Create the **overall use case diagram**.
- List the **basic scenarios** of the application, adding any necessary.
    - Example: application installation, becoming a member, borrowing a work, submitting a work, recognizing text and diagrams of a work, moderating a work, viewing the public domain collection, exporting a work in Markdown format.
- Sort the scenarios by importance.
- Produce **at least 4 system sequence diagrams** for the main scenarios, including 2 that have not been proposed by any other pair.
- Create **5 class diagrams** associated with the most critical scenarios.
- Produce a **global class diagram** detailing associations and their cardinalities.
- Provide **activity diagrams** to understand document workflows (processes).

#### Part 3: Architecture Choices

1. Describe the chosen **software architecture** (e.g., layered architecture, service-oriented architecture, simplified microservices).
2. Justify your choices in light of **quality attributes** (performance, security, maintainability, modularity, scalability).
3. Identify the **design patterns** used (e.g., Singleton, Factory, Observer, Strategy) and justify their relevance to this project.
4. Explain how **documentation** (Chapter 3 of the appendices) will be integrated into the project workflow (using Markdown, Git, integrated UML diagrams).

#### Part 4: Naming and Quality

1. Define a **naming guide** adapted to the project (inspired by §5.5: consistency, conventions, readability).
2. Verify consistency between:
    
    - the business glossary,
    - UML classes and modules,
    - scenarios,
    - documentation.
        
3. Propose the use of **automated tools** (linters, formatting rules, CI/CD for documentation) to enhance quality.
    

---

### Constraints

- Use **PlantUML**, **Mermaid**, or **D2** for your diagrams (AI can convert diagrams, but semantic accuracy must be verified).
- Adhere to **object-oriented design principles** (encapsulation, inheritance, polymorphism).
- Explicitly integrate **architectural views** (logical, process, development, physical).
- Document your choices in a **structured Git repository** (see Chapter 5 of the appendices).

---

### Expected Deliverables

1. Business and technical glossary (Markdown).
2. Use case diagram + detailed scenarios (Markdown + PlantUML).
3. Sequence diagrams (PlantUML).
4. Class diagrams (scenarios and global).
5. Justification document for architecture and design pattern choices.
6. Naming guide (Markdown).
7. Documented Git repository with directory structure compliant with course recommendations.
8. Summary implementation of main features as standalone scripts that can be integrated into a whole or used independently (plan for using .env files for configuring keys to query AI).
9. Unit tests.
10. Integration tests.
11. Validation tests.
---

# Appendices

----

**1.3 Roles and Responsibilities of the Software Architect**

A software architect plays a crucial role in the development of software systems. Their responsibilities are extensive and varied, ranging from technical design to coordinating development teams. Let’s examine some of these roles and responsibilities in more detail.

**System architecture design**: The primary role of the software architect is to design the system architecture. This involves understanding both functional and non-functional system requirements and designing a structure that meets these requirements while considering technical constraints and trade-offs.

**Architectural decision-making**: The software architect is responsible for making key architectural decisions that influence the system's structure and behavior. This includes technology selection, interface definition, system component division, and defining how these components interact.

**Architecture documentation**: The software architect is responsible for documenting the system architecture. This documentation provides an overview of the system and serves as a guide for developers and other stakeholders. It describes the system components, their interactions, the architectural decisions made, and the rationale behind those decisions.

**Communication with other members of the development team**: The software architect must communicate effectively with other members of the development team. This includes explaining the architecture, facilitating the team's understanding of the architecture, resolving architectural issues, and coordinating development efforts.

**Architectural quality control**: The architect is also responsible for ensuring that the software architecture is correctly implemented and maintained over time. This involves evaluating the architecture to ensure it meets quality standards, identifying and resolving architectural issues, and ensuring that modifications to the system remain consistent with the architecture.

**Technology planning and management**: The software architect must also consider technological evolution. This involves staying up to date with new technologies and methodologies, planning the integration of new technologies into the existing architecture, and managing the evolution of the system architecture over time.

## 1.5 Relationship between software architecture and object-oriented design

Object-oriented design (OOD) is a software design and development methodology that uses "objects"—instances of classes, often representing real-world entities. OOD integrates concepts such as encapsulation, inheritance, and polymorphism to promote a more natural and logical structuring of code. This design approach has a significant impact on software architecture, as it provides the building blocks for implementing the system architecture.

**Implementing software architecture with OOD**: Software architecture defines the high-level structure of a system, while OOD provides the mechanisms to realize that structure. For example, architectural components can be mapped to classes or groups of classes in an object-oriented system. Interfaces, which define how components communicate, can be mapped to interfaces or abstract classes in OOD. Additionally, architectural patterns can be easily implemented using object-oriented design patterns.

**Influence of OOD concepts on software architecture**: Key concepts of OOD, such as encapsulation, inheritance, and polymorphism, can greatly influence the design of software architecture. For instance, encapsulation, which involves hiding the internal details of an object and exposing only an interface for interaction, promotes decoupling between components and makes the system more modular. Inheritance allows for the creation of component hierarchies and promotes code reuse. Polymorphism, which allows an object to be used as an instance of multiple types, can be used to make the system more extensible and flexible.

See [[Design patterns]]

## 1.6 Quality attributes in software architecture

Quality attributes are non-functional characteristics of a system that determine how it behaves. They are crucial in the design of software architecture, as they influence architectural decisions and have a direct impact on the final system quality. Here are some commonly used quality attributes in software architecture:

### 1.6.1 Performance

Performance refers to the speed at which a system responds to a request or a set of requests. It is often measured in terms of response time, throughput, or resource utilization. A good architect must design the system to meet performance requirements while considering available resources.

### 1.6.2 Security

Security is the ability of a system to resist malicious attacks and protect the data and services it provides. This involves designing the system to minimize vulnerabilities and resist attacks, while enabling rapid recovery in case of a security breach.

### 1.6.3 Maintainability

Maintainability is the ease with which a system can be modified to fix defects, improve performance, or adapt to a changed environment. This requires clear and understandable design, consistent coding conventions, good documentation, and adequate testing.

#### 1.6.4 Modularity

Modularity is the degree to which a system can be divided into independent modules. A modular system facilitates maintainability, scalability, and code reuse. It also allows individual modules to be developed and tested separately, which can improve the productivity of the development team.

### 1.6.5 Scalability

Scalability is the ability of a system to handle an increase in workload. For example, a system can be designed to scale by adding more hardware resources, or by allowing additional features or modules to be added over time.

### 1.6.6 Conclusion on Quality

Quality attributes are essential considerations in software architecture design. They guide architectural decisions and influence the overall quality of the system. A good architect must understand these quality attributes, know how to balance them, and make informed decisions that promote achieving these quality goals.

## 1.8 Architectural Views

The architecture of a software system is complex and multifaceted. To facilitate understanding and communication of the architecture, we use what are called "architectural views." Each view offers a different perspective on the system, highlighting certain aspects while obscuring others. Here are some of the most commonly used views:

### 1.8.1 Logical View
This view focuses on the system's functionality from the user's perspective. It describes the main logical classes or components of the system, their responsibilities, relationships, and interactions. This view is often used by developers to understand how the system provides the required functionality.

### 1.8.2 Process View
This view shows how the system is executed in terms of processes, threads, and communication between them. It describes how the system behaves in response to external and internal events. This view is particularly useful for understanding performance and concurrency issues.

### 1.8.3 Development View
This view offers a perspective on how the system is organized from the development standpoint. It describes the code structure, dependencies between packages or modules, and how the system is built and deployed. This view is typically used by developers to understand the code organization and by project managers to plan and manage development.

### 1.8.4 Physical View
This view presents the system's layout on the underlying hardware infrastructure. It describes how the system is deployed on the infrastructure, how the system components are mapped to physical nodes, and how the nodes communicate with each other. This view is often used by system administrators to understand the system's deployment and by architects to make decisions regarding deployment.

### 1.8.5 Summary
Each architectural view offers a different perspective on the system, and by combining these views, we can obtain a complete picture of the system's architecture. It is important to note that the views must be consistent with each other—that is, the information presented in one view should not contradict the information presented in another view. In the next chapter, we will examine how to create and document these views.

## 1.9 The Importance of Documentation in Software Architecture

Documentation plays a crucial role in software architecture. It serves as a communication medium between various stakeholders, including architects, developers, project managers, and clients. It also helps maintain the architecture's consistency over time, especially when changes are made or new members join the team. Let's take a closer look at why it is important to document certain aspects of the architecture.

### 1.9.1 Architectural Decisions
Documenting architectural decisions allows us to track why certain decisions were made, the alternatives that were considered, and the reasons for rejecting them. This not only helps understand the current state of the architecture but also aids in making better decisions in the future. It is also a way to share knowledge and experience within the team and facilitate the integration of new members.

### 1.9.2 Architectural Views
As we saw earlier, architectural views offer different perspectives on the system. Documenting these views helps understand how the system is designed, how it functions, and how it is deployed. It also helps identify dependencies and interactions between the different components of the system, which is crucial for maintenance and evolution of the system.

### 1.9.3 Quality Attributes
Documenting quality attributes and how they influenced the architecture helps understand why the architecture is designed the way it is. For example, if the architecture was designed for high performance, documenting this helps understand why certain decisions were made and how they contribute to the system's performance. It also helps verify whether the architecture meets quality requirements and identify areas that might need improvement.

### 1.9.4 A Necessity
Software architecture documentation is not a luxury but a necessity. It facilitates communication, supports decision-making, helps maintain architectural consistency, and facilitates maintenance and evolution of the system. In the next chapter, we will see how to create effective documentation in software architecture.

# 3. Documenting Software Architecture

Software architecture, although crucial, would not be complete without adequate documentation. Architectural documentation provides an overall view of the system and facilitates design decision-making. This chapter focuses on the importance of documenting architecture, the tools necessary for effectively implementing this documentation, and how to integrate this documentation into the project workflow.

## 3.1 Importance of Architecture Documentation

Software architecture documentation is essential for several reasons. First, it helps to understand the internal workings of the system, facilitating maintenance and evolution. Second, it allows tracking the thought process and decisions made throughout the project, including ideas that were not adopted. This helps avoid repeating the same mistakes and understand why certain choices were made.

## 3.2 Why Use Markdown for Design Documentation

### 3.2.1 Need for Collaborative Work

Using Markdown-based tools, such as [[Obsidian]] or [[Foam]] detailed later, greatly facilitates collaborative work. Markdown files are plain text files, meaning they can be easily shared and edited by multiple people simultaneously without conflict.
Here are the main advantages.

### 3.2.2 Integration with Code and Documentation Consistency

The longevity of software largely depends on the quality of its documentation, particularly that of the code. It is therefore essential that explanations related to the software architecture be integrated, at least partially, directly into the code. By using a consistent and uniform documentation format for both design and code, we increase the likelihood of achieving strong alignment between the code and the architecture, which contributes to the software's efficiency and sustainability.

### 3.2.3 Readability and Accessibility

Markdown files are human-readable, meaning they can be opened and read without requiring specialized software. This makes documentation more accessible to all team members, whether they are developers, project managers, testers, or even clients. Additionally, Markdown's syntax is simple and intuitive, making it easier to write and format documentation.

### 3.2.4 Integration with Other Tools

Markdown integrates with many tools, increasing the productivity and efficiency of documentation. It is easy to extend Markdown to create and integrate diagrams into documentation. Moreover, most Markdown editors offer task management, time tracking tools to create project logs, task lists, and "mindmapping" or note-taking features.

### 3.2.5 Documentation Versioning

Using Markdown in conjunction with Git allows for easy versioning of documentation. This means every change made to the documentation is recorded, and it is possible to revert to a previous version if needed. This also facilitates tracking changes, resolving conflicts, and collaborating among multiple authors.

## 3.3 Integrating Documentation into the Project Workflow

Architecture documentation must be integrated into the project workflow. To do this, it should be stored in a Git repository alongside the project's source code. This repository should follow a precise structure, including README files, a design journal, and directories for time management, technical notes, and design. Each component of this structure plays a crucial role in effective architecture documentation.

## 3.4 Representing and Describing Different Architecture Views

Software architecture is often described through multiple views, each emphasizing a particular aspect of the system. These views can be represented using UML diagrams and interface sketches, which can be directly integrated into Markdown documentation using tools like Mermaid or PlantUML.

Software architecture documentation is an essential step in the software development process. It is crucial to use the right tools and follow a precise structure to ensure effective documentation. Additionally, it is equally important to integrate this documentation into the project workflow and make it accessible to all project stakeholders.

# 4 Tools for Documenting Architecture

Several tools can be used to document software architecture. A popular choice is Obsidian, which is particularly useful for writing notes and design journals in markdown. Moreover, Visual Studio Code with the Foam extension (see course [[Foam]]) can also be used for this purpose. For now, these tools do not replace the use of UML modellers for consistency verification, but they provide visualization of architecture diagrams.

## 4.1 Inserting Diagrams in Obsidian or Foam Notes for Design Documentation

Diagrams are a valuable way to visualize and understand a system's architecture and design. In tools like Obsidian or Foam, it is possible to integrate diagrams created with tools such as PlantUML, Mermaid, or Terrastruct/D2. Here's how to do it:

### 4.1.1 Using PlantUML

[PlantUML](https://www.plantuml.com/fr/) is a tool that allows you to create UML diagrams from a textual description language. To integrate a PlantUML diagram into Obsidian or Foam, we can do the following:

1. Install the PlantUML extension for Visual Studio Code.
2. Create our diagram using PlantUML syntax within a plantuml code block. For example (remove the escaping before the code block):

    ```markdown
    \```plantuml
    @startuml
    Alice -> Bob: Hello
    Bob --> Alice: Hi!
    @enduml
    \```
    ```

3. Save and view your Markdown file. The PlantUML diagram should be rendered correctly.

    ```plantuml
    @startuml
    Alice -> Bob: Hello
    Bob --> Alice: Hi!
    @enduml
    ```

### 4.1.2 Using Mermaid

Mermaid is a JavaScript-based diagramming tool that allows generating diagrams from a textual syntax. It is natively supported by GitHub, GitLab, Visual Studio Code, and Obsidian. We can follow these steps:

1. Create our diagram using Mermaid syntax within a code block. For example:

    ```
    \```mermaid
    graph TD;
        A-->B;
        A-->C;
        B-->D;
        C-->D;
    \```
    ```

2. Save and view your Markdown file. The Mermaid diagram should be rendered correctly.
    ```mermaid
    graph TD;
        A-->B;
        A-->C;
        B-->D;
        C-->D;
    ```

### 4.1.3 Using Terrastruct/D2

Terrastruct/D2 is an open standard offering paid tools. The readers are open source, allowing the creation of dynamic and interactive diagrams. To integrate them into Obsidian, we must add the module created by Terrastruct.

D2 is still in alpha version, but it is very ambitious and offers the possibility to create custom diagrams and enrich the syntax of existing ones.

The usage is the same as for Mermaid.

# 5 Proposed Git Repository Structure for Architecture Documentation

Software architecture documentation lies at the heart of the design and evolution of computer systems. It is essentially a task of reflection on the past, present, and future of the software to be developed. It goes beyond simply illustrating the current architecture, extending to [elicitation](https://fr.wikipedia.org/wiki/%C3%89licitation) of requirements, documenting architectural choices—including those not selected—to avoid repeating the same mistakes and understand the reasons behind our decisions.

Project documentation must be easily accessible and well-organized. All versions of it must be consultable, and consequently, implementation in code should reference a specific version, even just to justify technical choices and/or the context of development.

We propose to include the architecture documentation within the project's Git repository structure, alongside the code, by placing all architecture-related materials in a dedicated substructure.

We will use tools such as Obsidian or Foam for Visual Studio Code to document our reflections and decisions, while noting that these tools do not replace the use of UML modellers, which alone can verify the model's consistency and generate code. We will explore how to integrate UML diagrams and interface sketches with Mermaid or PlantUML directly into the Markdown documentation and code.

We suggest a structure for our Git repositories, which will include:

- At the root:
  - A file `README.md` detailing the essential aspects of the project
  - A file `Journal de conception.md` to document our reflections and observations
  - A directory of `Gestion du temps` containing daily notes and project logs
  - A directory `Notes` for all technical notes written about the project
  - A file `Suivi.md` listing tasks using Obsidian's Task and Kanban modules
  - A directory `Conception` containing various analysis and design documents.

The goal here is to create a consistent and well-organized documentation structure where all team members can easily navigate. This structure is not rigid and should be adapted to the specific needs of each project.

Software architecture is a living document, constantly evolving and following the project's development. It serves as a guide for new team members joining the project. Our objective is to provide the tools and knowledge necessary to maintain this documentation up-to-date and relevant, supporting the success of your software projects.

## 5.1 Main README.md File

At the repository root, the README should present the project, containing:
	- the project title,
	- the project objective in a few lines,
	- a more detailed description,
	- the last modification date,
	- the list of authors,
	- the current project version,
	- and links to the index markdown files of subdirectories.

## 5.2 File `Journal de conception.md`

At the root, we must find the project design journal.
Its name should be explicit, for example `Journal de conception.md`. It serves as a daily journal where designers must note their reflections, observations, questions, and other important remarks. It contains the history of design ideas and should allow tracing their evolution, as well as architectural decisions throughout the project. It references notes from the Notes directory that detail ideas, attempts, and abandoned concepts if they don't fit within five sentences.

## 5.3 Directory `Gestion du temps`

Time management is a fundamental aspect of any project. Planning for the future requires understanding what has happened and measuring the gaps between predictions and actual time spent. This is an essential component of agile methods (see note [[Les méthodes agiles]]), which emphasize team velocity estimation.

To achieve this, several tools can be used, each with its own advantages:

- The list of completed tasks (See "[[Getting things done]]" method)
- Daily notes, which must contain a journal of what was done during the day
- Tickets in the backlog, representing work remaining to be done
- The Canvas, a visualization tool to understand the entire project
- Gantt or PERT diagrams, to visualize the project timeline
- Task distribution tables, to understand who is doing what

Each project should adopt the method that best suits it and produce the corresponding documents.

In all cases, a `Gestion du temps` directory must be created. This directory must contain, at a minimum, the project's daily notes, which include the tasks completed and the activity log for the day. All these documents must be in Markdown format to ensure easy reading and updating.

The purpose of the `Gestion du temps` directory is to provide a precise and easily accessible history of what has been done, which helps in planning future work and estimating its duration. In other words, it provides a valuable tool for tracking time and aiding decision-making throughout the project.

## 5.4 `Conception` Directory

In our Design directory, we have several important elements:

1. **`_Conception.md` file**
2. **`Analyse du cahier des charges.md` file**
3. **`Glossaire métier.md` file**
4. **`Glossaire technique.md` file**
5. **`Exigences techniques` file**: This file lists all the constraints our software must meet, such as performance, accessibility, languages, security, privacy, GDPR compliance, and consistency. Each requirement establishes a benchmark or acceptance scenario.
6. **Scenarios directory**
7. **"Class Diagrams" directory**
8. **`Diagrammes d'états transitions` directory**
9. **`Activités` directory**
10. **`Interface graphique` directory**:

We will detail each of these elements below.

By using this structure, we ensure that all design elements are organized and easily accessible, facilitating project management and tracking.

### 5.4.1 `_Conception.md` File

This file lists all other documents in the directory.

### 5.4.2 `Analyse du cahier des charges.md` File

This Markdown file highlights terms from the requirements specification according to their nature (Concept, ProperNoun, Action, Property). We use tags such as `<span class="Concept">` to mark the nature of the term, and add a stylesheet (see [[Obsidian#Utiliser notre feuille de style CSS]]):
	- <span class="concept">Concept</span>: Term with meaning for the project
	- <span class="name">Proper Noun</span>: Unique identifier for a thing or person
	- <span class="action">Action</span>: State transformation
	- <span class="property">Property</span>: Quality, duration, etc.

### 5.4.3 `Glossaire métier.md` File

This is a list of terms with their definitions.

### 5.4.4 `Glossaire technique.md` File

This file contains a list of technical terms, such as data type names like classes, the list of actor roles, etc.

### 5.4.5 `Exigences techniques` File

This file lists all the constraints our software must meet, such as performance, accessibility, languages, security, privacy, GDPR compliance, and consistency. Each requirement establishes a benchmark or acceptance scenario.

### 5.4.5 Scenarios Directory

This directory contains:
- `_Scénarios.md` (contains a list of links to scenarios) – A Markdown file per scenario, whose content is specified in paragraph [#List of Scenarios], named after the scenario.
- A sequence diagram per scenario involving the system to be developed as a black box.
For each diagram, we create one or more sequence diagrams where the system becomes a white box, including the classes we create to implement the identified functions of the system. To do this, we use the QQOQCP method and CRUD. We iterate multiple times, moving from detailed sequence diagrams to the associated class diagrams. This is what we call refactoring, and it is an iterative process.

Until we obtain a stable design, which will inevitably change with implementation.

### 5.4.6 "Class Diagrams" Directory

The directory contains:
	- a file `_Diagrammes de classes.md` referencing all diagrams
	- A file containing the general class diagram, including all project classes and class associations, represented using a Mermaid or PlantUML block.
	- As many class diagrams as there are scenarios. Each diagram details only the classes (attributes, methods, and associations) providing the services, methods, and data appearing in the scenario used to establish that diagram. If a class is used in multiple scenarios, the methods and attributes of a class diagram correspond only to the scenario associated with it, written using Mermaid or PlantUML blocks.

### 5.4.7 Directory `Diagrammes d'états transitions`

This directory contains:
	- a file `_Diagrammes d'états transitions.md` referencing all state transition diagrams
	- A file providing the state transition diagram for each identified data type, using a Mermaid or PlantUML block.

### 5.4.8 Directory `Activités`

It contains:
	- a file `_Activités.md` referencing all activity diagram files.
	- An activity file per identified process, using a Mermaid or PlantUML block.

### 5.4.9 Directory `Interface graphique`

It contains:
	- a file `_Interface graphique.md` referencing all window files.
	- A description of all windows and screens illustrated using PlantUML Salt diagrams.

## 5.5 The Importance of Naming in Object-Oriented Architecture

Naming is often underestimated in software architecture. However, consistent and explicit names for classes, modules, attributes, and relationships promote understanding, maintainability, and collaboration. Good naming is an essential component of **architectural quality**.

### 5.5.1 Readability and System Understanding

- Clear names reduce the need for additional documentation.
- Names should reflect the role, responsibility, and business domain of the element.
- Example: `Utilisateur`, `BibliothequeNumerique`, `GestionPret` rather than `DataManager` or `ObjX`.
- Language consistency: Terms used are in a single, unique language, except for familiar multicultural and intergenerational borrowings (e.g., OK, KO).

### 5.5.2 Consistency and Conventions

Consistent naming is essential to avoid ambiguities.  
It relies on predefined coding conventions that are respected by all.

Among the most common conventions:

- **Classes**: PascalCase (e.g., `GestionPret`)
- **Methods and attributes**: camelCase (e.g., `datePublication`, `authentifier()`)
- **Constants**: UPPERCASE_WITH_UNDERSCORE (e.g., `MAX_EMPRUNTS`)

Consistency must also exist between code and documentation: a term defined in the business glossary must be used as-is in the corresponding classes.

- Use **uniform** conventions for all components.
- Ensure consistency between code, documentation, and **UML diagrams** (which may conflict with language-specific best practices; for example, **PEP 8** recommends `snake_case` for Python, while Java favors **CamelCase**).
- Maintain a shared **naming guide** within the team; a **quality reference** must exist and be accessible online. The use of **linters** configured according to company standards is essential.

### 5.5.3 Naming Classes and Modules

Classes represent **business concepts** or clearly identifiable software entities.  
They must therefore have a **clear, nominal name**, avoiding generic or abstract terms.

- Correct example: `Livre`, `Catalogue`, `BibliothequeNumerique`.
- Example to avoid: `DataManager`, `Processor`, `HelperClass`.

Modules group related classes that implement a specific feature. Their names should reflect this feature, for example `authentification`, `gestionPret`, `catalogue`.

### 5.5.4 Naming Attributes and Methods

**Attributes** describe characteristics specific to an object.  
They should be simple, clear, and, where possible, align with domain vocabulary.

- Example: `titre`, `auteur`, `datePublication`.

**Methods** express actions. Their names should therefore be verbal and precisely describe the operation performed.

- Example: `emprunter()`, `retourner()`, `authentifier()`.
- Vague example: `doAction()`, `manageData()`.

Naming should also reflect the granularity of the method: a short, focused method can be named with a simple verb, while a more complex method may use a descriptive phrase.

### 5.5.5 Naming Relationships and Associations

In UML diagrams, naming relationships and associations between classes is as important as naming the classes themselves.  
A poorly named link can mislead about the nature of the relationship.

- Relevant example: `Livre — estEmpruntéPar —> Utilisateur`.
- Example to avoid: `Livre — link —> User`.

Using explicit names also helps better understand the **cardinality** and **functional dependency** between classes.

- `Bibliotheque — contient —> Livre`.
- `Utilisateur — possède —> CarteDeBibliotheque`.

### 5.5.6 Common Naming Mistakes

Certain practices should be avoided as they harm clarity:

- **Obscure abbreviations**: `Usr`, `BkCat` (prefer `Utilisateur`, `Catalogue`).
- **Too generic names**: `Manager`, `Handler`, `Service`.
- **Mixing languages**: `Book` and `Livre` in the same project.
- **Unnecessary redundancies**: `LivreLivre`, `BookClass`.

A name must be **sufficiently descriptive**, but without unnecessary verbosity.

### 5.5.7 Link Between Naming and Software Quality

Rigorous naming has a direct impact on several quality attributes:

- **Maintainability**: Readable code facilitates corrections and evolutions.
- **Scalability**: Clear conventions allow adding new classes or features without inconsistency.
- **Collaboration**: A shared vocabulary (often referred to as _ubiquitous language_ in Domain-Driven Design) enables better communication between developers and domain experts.

Thus, naming is not just an aesthetic detail: it is a structuring factor of software quality.

### 5.5.8 Conclusion on Naming

Naming should be considered a **full-fledged architectural decision**.  
It shapes the understanding of the system, the flow of development, and the longevity of the code.  
The software architect must establish a **naming guide** from the earliest project phases and ensure its adherence throughout development.

A well-named system is a more readable, consistent, and easier-to-evolve system.

## 7. Evolution of Software Architecture

Software architecture is not static. It evolves over time in response to changes in business requirements, available technologies, development practices, and technical infrastructure. In this chapter, we will explore how software architecture can adapt and evolve to meet these challenges.

### 7.1 Changing Business Requirements

Business requirements are never fixed. As the company evolves, the software architecture must follow. For example, introducing a new product or service may require changes in the architecture to support new features. Similarly, geographic expansion may necessitate modifications to account for different regulations or local standards.

### 7.2 Technological Advancements

Technological innovation is constant and rapid. New technologies can offer significant advantages in terms of performance, security, efficiency, or other aspects. Software architecture must be sufficiently flexible to incorporate these new technologies as they become available.

### 7.3 Technical Debt

Technical debt is a concept referring to short-term compromises made during software development, often to accelerate delivery, but which create a long-term burden. It can result from inadequate design, poorly written code, missing documentation, or other negligent development practices.

Managing technical debt is an important aspect of software architecture evolution. If not managed, technical debt can accumulate over time, making the system increasingly difficult to maintain and evolve. Techniques such as refactoring, restructuring, and continuous code improvement can be used to manage and reduce technical debt.

### 7.4 Future Perspectives

The evolution of software architecture is an ongoing process that requires constant attention and planning. By keeping an eye on the future and actively managing technical debt, it is possible to maintain an architecture that continues to deliver value to the business while adapting to constantly evolving challenges and opportunities.

Finally, the evolution of software architecture must also take future perspectives into account.

This includes forecasting future technology trends, anticipating future user and business needs, and planning how the architecture will adapt to these future changes.

---
# Agile Unified Process (AUP)

# 1. Origin of AUP

- Created by **Scott Ambler (2005)**, the Agile Unified Process is a **lightweight adaptation** of the **Rational Unified Process (RUP)**.
    
- It retains the structure of RUP (inception, elaboration, construction, transition), but applies the **values of the Agile Manifesto (2001)**:
    
    - Interaction over heavy processes.
    - Working software over exhaustive documentation.
    - Collaboration with the client over contractual negotiation.
    - Adaptation over following a fixed plan.

# 2. Core Principles of AUP

### 2.1. Iterative and Incremental

- The project is divided into **short iterations** (typically 2 to 6 weeks).
- Each iteration delivers a **functional version** of the system.
- The overall cycle (inception → elaboration → construction → transition) is **traversed multiple times** at a smaller scale.

### 2.2. Minimal Documentation

- Documentation reduced to the **minimum necessary**.
- UML is used, but pragmatically (only the diagrams needed for communication).
- Heavy RUP artifacts are lightened or replaced with collaborative tools (wiki, tickets, user stories).

### 2.3. Automation and Quality

- Unit testing, continuous integration, and refactoring are part of the process.
- Strong focus on **code quality** and **maintainability**.

### 2.4. Adaptability

- Requirements can **evolve** during the project (unlike the V or Y cycles, which are too rigid).
- Planning is **progressive**, reviewed at each iteration.

# 3. AUP Disciplines

AUP retains the disciplines of RUP but simplifies them.

### 3.1. Core Disciplines

1. **Modeling**
    
    - Understanding the business domain and object-oriented design.
    - UML used pragmatically (use case, class, and sequence diagrams).
    - Business and technical glossary.
    
2. **Implementation**
    
    - Object-oriented development, possible pair programming (XP).
    - Adherence to naming conventions and team standards.
    
3. **Tests**

- Automated unit and functional testing.
- Testing at every iteration, not just at the end.
- Continuous validation of architectural quality.

4. **Deployment**

- Frequent delivery (each iteration produces an executable version).
- Use of continuous integration and deployment tools.

### 3.2. Support Disciplines

1. **Configuration Management** (code, documentation, and models versioned with Git).
2. **Project Management** (lightweight planning, value-driven, often via Kanban or Scrum).
3. **Environment** (setup of development, testing, and CI/CD tools).

# 4. The Phases of AUP

Like in RUP, there are four main phases, but they are more **agile and iterative**:

1. **Inception**

- Understanding the need, identifying key stakeholders and use cases.
- Shared project vision, definition of priorities.
- Example: Define the main features of the digital library (borrowing, depositing, moderation).

2. **Elaboration**

- Setting up the basic software architecture.
- Defining critical scenarios.
- Simplified UML design (main classes, architecture diagram).

3. **Construction**

- Iterative and incremental development of features.
- Each iteration delivers a **usable software**.
- Automated testing integrated into the cycle.

4. **Transition**

- Final delivery to the client.
- Training, minimal documentation, user feedback.
- Product stabilization.

Unlike RUP, these phases are not strictly sequential: they overlap and recur at a smaller scale within each iteration.

# 5. Advantages of AUP

- **Agile but structured** → combines OO, UML, and UP rigor with agile flexibility.
- **Iterative** → rapid client feedback.
- **Pragmatic** → eliminates the heavy documentation burden of RUP.
- **Quality integrated** → tests and refactoring from the start.
- **Adapted to teaching** → retains UML models and OO as pedagogical tools, while exposing students to modern agile practices.

# 6. Limitations of AUP

- Less widespread than Scrum or SAFe → few tools and communities.
- May seem like a "flimsy hybrid" if poorly applied: too heavy for pure agile, too light for traditionalists.
- Relies heavily on **team discipline** (risk of drifting toward "no doc, no process").

# 7. Summary Diagram

```
         Vision            Architecture          Construction         Livraison
      +-----------+     +----------------+     +---------------+     +-----------+
      | Inception | --> | Élaboration    | --> | Construction  | --> | Transition|
      +-----------+     +----------------+     +---------------+     +-----------+
          |                   |                     |                    |
          v                   v                     v                    v
      Cas d’utilisation   Design OO UML        Dév. itératif        Livraison
      Glossaire métier    Prototype archi      Tests auto           Support
```

```mermaid
flowchart LR
  %% Agile Unified Process — Synthese

  subgraph P1 [Inception]
    A1["Vision produit"]
    A2["Acteurs et cas d'utilisation majeurs"]
    A3["Glossaire metier/technique"]
    A4["Backlog initial et priorites"]
  end

  subgraph P2 [Elaboration]
    B1["Architecture candidate - OO + UML cible"]
    B2["Gestion des risques et prototypes"]
    B3["Modeles UML utiles (UC, classes, sequences)"]
    B4["Plan d'iterations et criteres d'acceptation"]
  end

  subgraph P3 [Construction]
    C1["Iterations courtes et increments"]
    C2["Dev oriente objet et refactoring"]
    C3["Tests auto et integration continue"]
    C4["Documentation juste suffisante"]
  end

  subgraph P4 [Transition]
    D1["Release et deploiement"]
    D2["Formation, support, migration"]
    D3["Feedback utilisateur et retrospective"]
  end

  P1 --> P2 --> P3 --> P4

  P4 -. "boucle de feedback" .-> P2
  B2 -. "prototypes / risques" .-> C1
  C3 -. "validation continue" .-> B1

```

Each block is **iterative**, produces a tangible deliverable, and remains open to adaptation.
