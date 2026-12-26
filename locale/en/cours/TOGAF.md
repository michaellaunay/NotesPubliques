---
schema_version: 1
uid: 01M02EX5CAEMDTFDK34C2HSRG3
titre: TOGAF
aliases:
- The Open Group Architecture Framework
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- architecture-entreprise
- togaf
- gouvernance
- urbanisation
resume: 'Comprehensive course on the TOGAF Standard, 10th Edition: enterprise architecture, ADM, requirements management, content and architecture repository, governance, business capabilities, roadmaps, Agile/product/cloud practices, ArchiMate, and certifications.'
niveau: avance
prerequis:
- '[[Architecture des logiciels]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-01-29
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CA6AQFMBYX0PTV40NF
empreinte_source: e4de7e5f918ae4f5eb42c3e7700d91b1
---
# TOGAF

> [!abstract] Objective
> Understand enterprise architecture and the TOGAF Standard, 10th Edition: the phased ADM method, requirements management, content and architecture repository, governance, business capabilities and roadmaps, alignment with Agile, product, and cloud practices, and professional certifications.

See also: [[Architecture des logiciels]], [[Les méthodes agiles]], [[Design patterns]], [[UML Ecore EMF Plantuml QVT Mermaid PyEcore]].

# Course Outline

**General Introduction**

  - Why enterprise architecture has become central
  - TOGAF's position among existing frameworks
  - Introduction to **The Open Group** and TOGAF philosophy
  - Course learning objectives

**Part I – Foundations of Enterprise Architecture**

- **Chapter 1 – What is Enterprise Architecture?**

  - Definition and scope
  - Difference between software, technical, and enterprise architecture
  - Strategic challenges (business/IT alignment, digital transformation)
  - Typical use cases: government agencies, large enterprises, complex IT systems

- **Chapter 2 – History and Positioning of TOGAF**

  - Origins of TOGAF
  - Major evolutions (TOGAF 10.x, TOGAF Standard)
  - Quick comparison with Zachman, ITIL, COBIT
  - Strengths and limitations of TOGAF

**Part II – General Structure of TOGAF**

- **Chapter 3 – TOGAF Components**

  - The overall TOGAF framework
  - Role of the ADM (Architecture Development Method)
  - Enterprise continuum
  - Repositories and artifacts

- **Chapter 4 – Architecture Domains**

  - Business architecture
  - Data architecture
  - Application architecture
  - Technology architecture
  - Relationships and dependencies between domains

**Part III – The ADM: Architecture Development Method**

- **Chapter 5 – Overview of the ADM**

  - Iterative and cyclical approach
  - Baseline and target architecture concepts
  - Governance and steering

- **Chapter 6 – Preliminary and Vision Phases (Preliminary & Phase A)**

  - Setting up the architecture framework
  - Architecture principles
  - Stakeholders
  - Target vision and business value

- **Chapter 7 – Phases B, C, and D: Architecture Design**

  - Phase B: Business architecture
  - Phase C: Data and applications
  - Phase D: Technology architecture
  - Modeling, consistency, and trade-offs

- **Chapter 8 – Phases E and F: Transformation and Migration**

  - Opportunities and solutions
  - Migration scenarios
  - Roadmaps
  - Risk and constraint management

- **Chapter 9 – Phases G and H: Governance and Continuous Improvement**

  - Architecture governance
  - Project compliance
  - Change management
  - Knowledge capture and continuous improvement

**Part IV – Artifacts, Deliverables, and Governance**

- **Chapter 10 – TOGAF Artifacts**

  - Catalogs, matrices, diagrams

  - Concrete deliverable examples

  - Documentation best practices

- **Chapter 11 – Architecture Governance**

  - Roles and responsibilities
  - Architecture Board
  - Compliance metrics
  - Exception management

**Part V – TOGAF in Practice**

- **Chapter 12 – TOGAF and Modern Approaches**

  - TOGAF and Agile
  - TOGAF and DevOps
  - TOGAF and microservices
  - TOGAF and Cloud / Kubernetes

- **Chapter 13 – Case Studies**

  - University case study
  - Public administration case study
  - SaaS company case study
  - Critical analysis of architecture choices

**Part VI – Professional Perspectives and Certifications**

- **Chapter 14 – Professional Roles and Applications**

  - Enterprise architect
  - IT urbanist
  - Digital transformation consultant
  - Interaction with development teams
    

- **Chapter 15 – TOGAF Certifications**

  - TOGAF Foundation
    
  - TOGAF Certified
    
  - Interest and limitations of certifications
    

**General Conclusion**

  - Real contributions of TOGAF
    
  - Success conditions
    
  - Possible limitations and deviations
    
  - Position of TOGAF in the current landscape of software engineering
    

**Evaluation**

  - Written case study
    
  - Oral presentation of a target architecture
    
  - Critical analysis of an existing IT system using TOGAF
    

# General Introduction

In this introduction, we establish the intellectual and professional context of the course. The objective is to understand **why enterprise architecture has become a central discipline**, and how **TOGAF** represents today one of the major frameworks to address this need.

## Why Enterprise Architecture Has Become Central

Over the past two decades, information systems have undergone a **rapid and continuous complexity increase**. Organizations must now navigate:

- the proliferation of applications and services,
- technological heterogeneity (on-premise, cloud, SaaS, microservices),
- accelerated digital transformation cycles,
- increasing regulatory constraints (security, personal data, traceability),
- strong expectations for alignment between **business strategy** and **information systems**.

In this context, the information system can no longer be viewed solely as a set of technical solutions. It becomes a **strategic asset**, structuring the organization itself.  
Enterprise architecture then emerges as a response to a key challenge:

> _How to design, evolve, and govern a complex information system while ensuring its overall coherence and alignment with the organization’s objectives?_

Enterprise architecture specifically aims to provide a **cross-functional vision**, encompassing business, functional, application, and technical dimensions. It enables moving beyond a project-based logic to embed IT decisions within a **long-term trajectory**.

## Position of TOGAF Among Existing Frameworks

Facing these challenges, several methodological frameworks have been proposed over time: Zachman, ITIL, COBIT, ArchiMate, among others. Each addresses specific needs: classification, governance, service management, control, or modeling.

TOGAF stands out through several key characteristics:

- it offers a **structured method** for designing architecture (the ADM),
- it covers all **dimensions of enterprise architecture**,
- it emphasizes **governance** and strategic alignment,
- it is designed as an **adaptable framework**, not a rigid methodology.

TOGAF is therefore neither a simple conceptual model nor a prescriptive standard. It is a **pragmatic reference framework**, widely adopted by large organizations in both public and private sectors.

## Presentation of The Open Group and the TOGAF Philosophy

TOGAF is developed and maintained by **The Open Group**, an international consortium bringing together enterprises, public institutions, and technology players. Its mission is to produce **open, interoperable, and vendor-independent standards**.

The philosophy of TOGAF is based on several fundamental principles:

- **Technological neutrality**: TOGAF does not prescribe any specific tool, language, or vendor.
- **Business orientation**: architecture is not an end in itself, but a means to serve organizational objectives.
- **Iteration and continuous improvement**: architecture evolves over time, through successive cycles.
- **Governance**: architecture decisions must be framed, shared, and controlled.

TOGAF does not aim to replace software development methods or agile practices, but to provide a **global coherence framework** within which these approaches can be integrated.

## Course Learning Objectives

At the end of this course, we aim for several complementary objectives.

On the conceptual level, we seek to:

- understand the foundations of enterprise architecture,
- master the structure and key concepts of TOGAF,
- analyze the challenges of alignment between strategy, business, and information systems.

On the methodological level, we wish for students to be able to:

- read and produce a coherent architecture vision,
- use the ADM to structure an architecture approach,
- identify the architectural impacts of a project or transformation.

Finally, on the professional level, this course aims to:

- develop a cross-functional architect or designer mindset,
- communicate effectively with business, technical, and decision-making profiles,
- critically assess architecture choices in real-world contexts.

Thus, TOGAF is not approached as a simple reference framework to be learned, but as an **intellectual and methodological tool**, designed to structure thinking and decision-making in complex environments.

# Part I – Foundations of Enterprise Architecture

## Chapter 1 – What is Enterprise Architecture?

In this first chapter, we lay the essential conceptual foundations for understanding TOGAF. Before addressing a method or framework, it is essential to clarify **exactly what the concept of enterprise architecture entails**, what it includes—and what it is not.

### I.1.1. Definition and Scope of Enterprise Architecture

Enterprise architecture can be defined as:

> _the discipline that aims to describe, design, and govern in a coherent manner the entirety of an organization’s components—business, processes, data, applications, and infrastructure—in order to support its strategy and objectives._

We emphasize several key elements of this definition:

- **Holistic view**: Enterprise architecture focuses on the information system as a whole, not on a single application or isolated project.
- **Link with the organization**: It goes beyond the technical, including business, actors, rules, and objectives.
- **Temporal dimension**: It describes both the current state (_reference architecture_) and the desired future state (_target architecture_).
- **Strategic purpose**: Architecture is not decorative: it serves decision-making and guides transformations.

The scope of enterprise architecture therefore encompasses:

- **business processes**,
- **information and data flows**,
- **applications and services**,
- **technical infrastructure**,
- as well as the **governance rules** that guide the evolution of the IT system.

### I.1.2. Difference between Software, Technical, and Enterprise Architecture

A common confusion, particularly among technical profiles, is to equate enterprise architecture with an expanded form of software architecture. It is important to clearly distinguish these levels.

#### Software Architecture

Software architecture concerns:

- a specific application or software system,
- the structuring of code,
- patterns (MVC, microservices, hexagonal, etc.),
- interactions between software components.

It answers the question:

> _How to correctly design an application?_

#### Technical Architecture

Technical architecture focuses on:

- infrastructure (servers, networks, cloud),
- execution environments,
- technological choices (databases, middleware, security).

It answers the question:

> _On what and how applications are executed?_

#### Enterprise Architecture

Enterprise architecture, on the other hand:

- encompasses the two previous levels,
- integrates **business and strategy**,
- arbitrates long-term choices,
- ensures coherence between heterogeneous projects.

It addresses a broader question:

> _Why do these systems exist, how do they interconnect, and where should they evolve?_

We can therefore consider enterprise architecture as a **higher-level governance level**, above purely software or technical concerns.

### I.1.3. Strategic Challenges of Enterprise Architecture

#### Business / Information System Alignment

One major challenge is aligning:

- the organization's strategy,
- business needs,
- and the actual capabilities of the information system.

Without enterprise architecture, the IS tends to evolve through accumulation: successive projects, point solutions, poorly managed dependencies. Ultimately, this leads to:

- reduced readability,
- high maintenance costs,
- low adaptability.

Enterprise architecture aims to make the IS **readable, governable, and scalable**.

#### Digital Transformation

Digital transformation is not solely technological. It involves:

- process evolution,
- role redefinition,
- strategic exploitation of data.

Without an architectural framework, these transformations risk being inconsistent, redundant, or counterproductive.  
Enterprise architecture enables these changes to be integrated into a **controlled trajectory**, evaluating their overall impact.

### I.1.4. Typical Application Scenarios

Enterprise architecture gains full relevance in contexts characterized by **complexity**.

#### Public Administrations

Public administrations often feature:

- legacy systems,
- strong regulatory constraints,
- multiple stakeholders and oversight bodies.

Enterprise architecture is used here to:

- rationalize IS,
- foster interoperability,
- support structural reforms.

#### Large Enterprises

In large organizations, we observe:

- high application heterogeneity,
- IS built through successive layers,
- international governance challenges.

Enterprise architecture serves to:

- harmonize practices,
- control costs,
- support mergers, acquisitions, and reorganizations.

#### Complex Information Systems

Finally, enterprise architecture is particularly relevant for:

- digital ecosystems,    
- multi-service platforms,    
- rapidly growing organizations.    

It helps avoid a drift toward uncontrolled complexity and maintain **overall coherence** despite rapid technological evolution.

### Chapter Conclusion

We conclude that enterprise architecture is neither a bureaucratic overlay nor a simple technical formalization. It constitutes a **structuring tool for understanding, decision-making, and governance**, essential once the information system becomes critical to the organization.

In the next chapter, we will analyze in more detail **the historical emergence of TOGAF** and its positioning among other existing architecture frameworks.
## Chapter 2 – History and Positioning of TOGAF

In this chapter, we revisit the **genesis of TOGAF**, its evolution over time, and its place among the major reference frameworks currently used to structure and govern information systems. The objective is to understand **where TOGAF comes from**, **what it has become**, and **why it continues to be widely used**.
### I.2.1. Origins of TOGAF

TOGAF emerged in the 1990s, a period when large organizations faced an **explosion in the complexity of their information systems**. Infrastructure diversified, applications multiplied, and maintenance costs rose rapidly.

Originally, TOGAF built upon the **Technical Architecture Framework for Information Management (TAFIM)**, developed by the U.S. Department of Defense. This framework already aimed to structure large-scale technical architectures but remained heavily infrastructure-focused.

It was **The Open Group** that took up these efforts in 1994 to evolve them into a more general, open framework applicable to both civil and industrial worlds. From its first versions in 1995, TOGAF distinguished itself by two key choices:

- a commitment to an **open standard**, independent of vendors,    
- a **methodological approach**, not merely descriptive.    

Gradually, TOGAF expanded its scope: it was no longer just about technical architecture but truly **enterprise architecture**, integrating business, application, and organizational dimensions.

### I.2.2. Major Evolutions: From TOGAF 9.x to TOGAF Standard, 10th Edition

#### TOGAF 9.x: Maturity

The TOGAF 9 versions (9.0, 9.1, 9.2) marked a phase of stabilization and widespread adoption of the framework. TOGAF then became:

- a **de facto standard** in many large organizations,    
- a foundation for **professional certifications**,    
- a common language among architects, IT departments, and business leaders.    

The ADM (Architecture Development Method) established itself as the core of the framework, with a clear structure of phases, deliverables, and governance.

#### TOGAF Standard, 10th Edition: Clarity and Modularity

The **TOGAF Standard, 10th Edition**, published in April 2022, retains the ADM and historical concepts of the framework while adopting a much more modular structure. The key idea is not “TOGAF 10 = a new ADM,” but rather **a stable foundation accompanied by specialized guides that can evolve more rapidly**.

We distinguish three levels:

- the **TOGAF Fundamental Content**, which carries enduring concepts, the ADM, techniques, architecture content, and architecture capability;
- the **TOGAF Series Guides**, dedicated to applying the framework in specific situations: business architecture, agile practices, digital enterprise, security, business capabilities, value streams, etc.;
- the **TOGAF Library**, which gathers guides, models, patterns, whitepapers, and other reference resources.

The official standard page also lists a **Technical Corrigendum 1** for the 10th Edition. A corrigendum does not constitute a “TOGAF 10.1”: it corrects the standard text without altering the overall logic of the ADM.

This modularity reflects a core principle: **TOGAF is not a universal recipe to be fully executed**, but a framework to be configured according to the organization, the problem, the level of change, and the maturity of the architecture practice.
### I.2.3. Quick Comparison with Other Frameworks

To properly position TOGAF, it is useful to compare it with other frameworks frequently encountered in organizations.

#### Zachman

The Zachman framework is primarily a **classification grid**. It helps structure viewpoints on a system (what, how, where, who, when, why), but:

- it does not provide a method,    
- it does not guide transformation.    

Zachman answers the question: _how to describe a system?_  
TOGAF answers the question: _how to design and evolve an architecture?_

#### ITIL

ITIL is focused on **information technology service management**:

- operations,    
- support,    
- service quality.    

He is little interested in the overall design of the architecture.  
TOGAF, on the contrary, intervenes **upstream**, on the structuring of the IT system and the architecture choices.

#### COBIT

COBIT is a framework for **governance and control**:

- compliance,    
- audit,    
- risk management.    

It provides steering mechanisms, but little content on the design of the architecture itself.  
TOGAF is therefore often **complementary** to COBIT.

### I.2.4. Strengths and Limitations of TOGAF

#### Strengths

Among the main advantages of TOGAF, we can highlight:

- a **global and cross-functional view** of the IT system,    
- a structured and proven method (ADM),    
- strong **international recognition**,    
- independence from technologies and vendors,    
- the ability to structure dialogue between business and IT.    

TOGAF is particularly effective in complex environments, where decisions must be **consistent, traceable, and governed**.

#### Limitations

However, TOGAF also has limitations that it is essential to identify:

- it can be perceived as **heavy** or bureaucratic if applied rigidly,    
- it does not provide ready-to-use operational models,    
- it requires **organizational maturity** to be truly effective,    
- it must be adapted to work with agile or DevOps approaches.    

A key point to remember is the following:

> _TOGAF rarely fails due to its concepts, but often due to poor adoption or dogmatic application._

### Chapter Conclusion

TOGAF is part of a long history of structuring information systems. It has evolved from a technical framework into a **comprehensive enterprise architecture reference framework**, while maintaining an open and adaptable philosophy.

In the next part of the course, we will delve into the operational heart of TOGAF, studying **its internal structure and the principles of the ADM**, to understand how this framework translates concretely into an architecture process.

# Part II – General Structure of TOGAF

## Chapter 3 – The Components of TOGAF

In this chapter, we analyze the **internal structure of TOGAF**. It is about understanding how the framework is organized, what its major components are, and how they interconnect to form a coherent whole serving enterprise architecture.

### II.3.1. The Overall TOGAF Framework

TOGAF is designed as a **modular framework** rather than a monolithic document. It offers a set of concepts, methods, and resources intended to be **selected, adapted, and combined** according to the organization's context.

The overall TOGAF framework is based on four main pillars:

- a **central method** (the ADM),    
- a **model for structuring architectures** (domains, views, levels),    
- a **continuum** to manage reuse and evolution,    
- a set of **reference frameworks and artifacts** for documentation and governance.    

This framework is developed and maintained by **The Open Group**, following an open standard logic, independent of vendors and technologies.

The guiding idea is as follows: TOGAF does not dictate _what to build_, but provides a framework to **reason, decide, and structure** the architecture.

### II.3.1.1. Standard, Series Guides, and Library

In the 10th Edition, it is useful not to consider "TOGAF" as a single book. We work with a **modular corpus**:

```text
TOGAF ecosystem
├── TOGAF Standard, 10th Edition
│   ├── Fundamental Content
│   └── Technical Corrigenda
├── TOGAF Series Guides
└── TOGAF Library
```

The **Fundamental Content** constitutes the stable reference. The **Series Guides** provide more targeted application methods. The **Library** offers complementary resources.

This separation has an important pedagogical consequence: when an organization says "we apply TOGAF," it is necessary to ask **which parts**, with **what tailoring**, for **what scope**, and with **what expected results**.

### II.3.2. The Role of the ADM (Architecture Development Method)

The **ADM** constitutes the **methodological core** of TOGAF. It is an iterative method designed to guide the design, evolution, and governance of enterprise architecture.

We emphasize several fundamental characteristics of the ADM:

- **Iterative**: The ADM is not traversed only once; cycles repeat and enrich themselves.
- **Decision-oriented**: Each phase aims to produce structuring choices, not just documents.
- **Business-value driven**: Architecture is always justified by organizational objectives.

The phases of the ADM cover the entire lifecycle of architecture:

- scoping and vision,
- designing business, data, application, and technical architectures,
- transformation planning,
- governance,
- continuous improvement.

Thus, the ADM acts as a **spinal column**, around which other TOGAF components are built.

### II.3.3. The Enterprise Continuum

The **Enterprise Continuum** is a central but often underestimated concept. It allows thinking about architecture not as a fixed state, but as a **set of reusable resources** positioned along an axis ranging from generic to specific.

TOGAF notably distinguishes:

- the **Foundation Architecture**: generic principles and models,
- **Common Systems Architectures**: shared architectures (e.g., ERP, security),
- **Industry Architectures**: specific to an industry,
- **Organization-Specific Architectures**: unique to an organization.

The continuum serves several purposes:

- leveraging existing assets,
- avoiding "reinventing the wheel" on every project,
- promoting consistency across initiatives.

Therefore, we do not conceive architecture ex nihilo, but from an **evolving architectural heritage**.

### II.3.4. Reference Models and Artifacts

TOGAF places significant emphasis on **formalization**. To steer a complex IT environment, it is necessary to produce shared, understandable, and traceable representations.

#### Reference Models

TOGAF reference models group all structuring elements:

- architecture principles,
- reference models,
- technical standards,
- governance rules.

They constitute an **organizational memory**, enabling the stabilization of decisions and ensuring their consistency over time.

#### Artifacts

Artifacts are structured representations produced or maintained during the ADM. **They are not synonymous with deliverables**: a deliverable may encompass multiple artifacts, while a building block describes a reusable architectural or solution element. Artifacts take various forms:

- catalogs (actors, applications, technologies),
- matrices (relationships, dependencies, impacts),
- diagrams (processes, flows, architectures).

These artifacts are not an end in themselves. Their role is to:

- facilitate communication between stakeholders,
- support decision-making,
- enable control and governance of the architecture.

We emphasize a key point here: **the value of an artifact depends on its usage**, not on its completeness.

### II.3.5. Architecture Building Blocks and Solution Building Blocks

TOGAF traditionally distinguishes two categories of *building blocks*:

- **Architecture Building Block (ABB)**: describes an architectural capability or need at a logical level, without necessarily prescribing a product;
- **Solution Building Block (SBB)**: describes a more concrete solution component that implements all or part of an ABB.

Example:

```text
ABB : Service d'identité fédérée
    ├── exigences : MFA, OIDC, haute disponibilité
    └── interfaces : OIDC/OAuth, SCIM

SBB possible :
    ├── Keycloak
    ├── Entra ID
    └── autre IdP conforme aux contraintes
```

The transition from ABB to SBB avoids conflating **architectural need** and **vendor choice** too early.

### II.3.6. Architecture Repository

The architecture repository is not necessarily a single software tool. It refers to the governed set in which the organization maintains and connects its architecture heritage.

We can find within it:

- the **Architecture Landscape**: current, target, and trajectory architectures;
- the **Standards Information Base**: approved, tolerated, or retired standards and technologies;
- the **Reference Library**: reusable patterns, models, and references;
- the **Governance Log**: decisions, reviews, exceptions, and compliance;
- the architecture meta-model and artifacts;
- capabilities, principles, requirements, ADRs, and roadmaps according to the chosen tooling.

The key is the consistency of relationships, not purchasing a "TOGAF tool."

### Chapter Conclusion

We conclude that TOGAF is a structured framework around complementary components:

- the ADM as the central method,
- the continuum for managing reuse and evolution,
- the repositories and artifacts for documenting and governing.

This structure allows TOGAF to be both **robust** and **adaptable**, provided it is used with discernment.  
In the next chapter, we will delve deeper into the analysis of **architecture domains** to understand how TOGAF decomposes and articulates the different dimensions of the information system.
## Chapter 4 – Architecture Domains

In this chapter, we examine how TOGAF structures enterprise architecture into **complementary domains**. This decomposition is not arbitrary: it enables **reasoning by viewpoints** while maintaining overall coherence. Each domain addresses different questions, but none can be designed in isolation.

### II.4.1. Business Architecture

Business architecture constitutes the **logical starting point** for any enterprise architecture initiative. It describes **what the organization does**, why it does it, and how it creates value.

It covers, among other things:

- **strategic objectives**,
- **business processes**,
- **actors and roles**,
- organizational rules, policies, and constraints.

We emphasize a fundamental point:  
business architecture does not depend on IT, even though it later relies on it. It must be understandable by decision-makers, business managers, and architects.

In TOGAF, business architecture enables:

- translating strategy into operational capabilities,
- justifying application and technical choices,
- avoiding an IT system disconnected from real needs.

### II.4.2. Data Architecture

Data architecture focuses on **information as a strategic asset**. It describes how data is:

- defined,
- produced,
- stored,
- exchanged,
- governed.

It includes:

- conceptual and logical data models,
- information flows,
- data-related responsibilities,
- quality, security, and compliance rules.

In many organizations, data is a major point of tension. Without a clear architecture, the following issues are observed:

- redundancies,
- inconsistencies,
- loss of trust in data.

TOGAF positions data architecture as a **bridge** between business (meaning of data) and applications (usage of data).

### II.4.3. Application Architecture

Application architecture describes the set of **applications and services** supporting business processes. It goes beyond a simple inventory and focuses on:

- functional responsibility distribution,
- interactions between applications,
- dependencies and redundancies,
- urbanization principles.

It addresses questions such as:

- Which applications support which processes?  
- How do applications communicate?  
- Where are the critical coupling points located?  

In a TOGAF perspective, the application architecture enables:  

- Managing the complexity of the application landscape,  
- Facilitating the evolution of the IT system,  
- Guiding decisions on rationalization or modernization.  

### II.4.4. The Technology Architecture  

The technology architecture constitutes the **execution foundation** of the information system. It describes:  

- infrastructures (servers, networks, cloud),  
- technical environments,  
- platforms and middleware,  
- technological standards.  

Unlike a purely operational approach, TOGAF addresses the technology architecture from the perspective of:  

- overall consistency,  
- sustainability,  
- alignment with business and application needs.  

We do not seek to optimize a single technology in isolation, but to ensure that technical choices **sustainably support** the target architecture.  

### II.4.5. Relationships and dependencies between domains  

A central point of TOGAF is the rejection of a siloed approach. The architecture domains are **strongly interdependent**:  

- the business architecture **guides** the other domains,  
- the data architecture **structures** the information handled,  
- the application architecture **implements** business capabilities,  
- the technology architecture **supports** the entire system.  

Any change in one domain has **chain reactions** on the others.  
It is precisely to manage these dependencies that enterprise architecture is necessary.  

We therefore conclude that the value of TOGAF does not lie solely in describing each domain, but in its ability to:  

- make the links between them visible,  
- anticipate the impacts of decisions,  
- ensure overall consistency over time.  

### Chapter Conclusion  

The architecture domains proposed by TOGAF offer a **structured framework** for understanding the information system. They allow addressing complexity without artificially reducing it, while maintaining a balance between specialization and a holistic view.  

In the following part of the course, we will delve into the **operational heart of TOGAF** by studying the **ADM** in more detail, and how these domains are practically mobilized throughout the phases of the method.  

# Part III – The ADM: Enterprise Architecture Development Method  

## Chapter 5 – Overview of the ADM  

This chapter marks a key step in the course: we enter the **operational heart of TOGAF**, namely the **ADM (Architecture Development Method)**.  
The ADM is not merely a sequence of phases, but a **method of reasoning and steering** for enterprise architecture.  

### III.5.1. Iterative and Cyclic Principle  

Unlike a classic linear approach (analysis → design → implementation), the ADM is based on a **fundamental principle: iteration**.  

### A Cyclic Approach  

The ADM is represented as a **cycle**, not a chain. This means that:  

- the architecture is never considered definitively complete,  
- each iteration allows adjusting, refining, or correcting previous choices,  
- field feedback (projects, constraints, strategic changes) feeds into subsequent cycles.  

We therefore do not seek to produce a perfect architecture, but an architecture that is **progressively mastered**.  

### Adaptation to Context  

Not all phases of the ADM are necessarily used with the same intensity:  

- some organizations will invest heavily in scoping phases,  
- others will focus on transformation and governance,  
- some phases may be combined or streamlined.  

This flexibility is essential: **the ADM is an adaptable framework**, not a rigid process.

### III.5.2. Baseline and Target Architecture

A central concept in the ADM is the distinction between **the current state** and **the desired future state**.

### Baseline Architecture

The _baseline architecture_ corresponds to:

- the current state of the information system,
- as it actually is, not as it is assumed to be,
- including its strengths, inconsistencies, and constraints.

This step is often challenging, because:

- documentation may be incomplete or outdated,
- the SI may be historically fragmented,
- some past decisions are no longer justified.

Yet, a poorly understood baseline almost inevitably leads to **unrealistic target architectures**.

### Target Architecture

The _target architecture_ describes the future state to be achieved:

- aligned with the organization's strategy,
- coherent across business, data, application, and technical domains,
- sustainable over time.

It is not an idealized technological projection, but an **achievable goal**, taking into account:

- organizational constraints,
- financial capabilities,
- the acceptable pace of transformation.

### The Gap as the Central Focus

The ADM places strong emphasis on the **gap between baseline and target**:

- it is these gaps that justify projects,
- they structure roadmaps,
- they enable prioritization of actions.

### III.5.3. Governance and Architecture Oversight

A key aspect of the ADM is the explicit integration of **governance**.  
TOGAF does not merely define an architecture; it seeks to **ensure that it is respected and managed over time**.

### Architecture and Decision-Making

Architecture becomes a governance tool:

- it informs strategic choices,
- it enables resolution between multiple solutions,
- it makes the impacts of decisions explicit.

The architect is therefore not merely a designer, but a **governance actor**.

### Link with Projects

In the ADM:

- projects are **means** of implementing the architecture,
- they should not redefine it alone,
- their architectural compliance is assessed.

This logic helps prevent the SI from evolving solely under the pressure of isolated projects.

### Continuous Improvement

Finally, governance is embedded in a **continuous improvement** mindset:

- lessons learned,
- updating principles,
- evolving standards,
- adapting to new contexts.

The ADM does not freeze the architecture; it **organizes its evolution**.

### Chapter Conclusion

We conclude that the ADM is primarily:

- an **iterative method**, long-term oriented,
- a structured framework for moving from the current state to the future,
- a governance tool as much as a design tool.

In the following chapters, we will delve into the **phases of the ADM**, analyzing successively the scoping, the design of the various architecture domains, then the transformation and governance.

### III.5.4. Requirements Management: The Cross-Cutting Function of the ADM

**Requirements management** is not a phase placed after the others. In the ADM representation, it is positioned at the center because it interacts with **all phases**.

An architectural requirement may originate from:

- a strategic objective;
- a regulatory constraint;
- a business need;
- a security or resilience requirement;
- a technical standard;
- a lessons-learned from implementation;
- a decision made during another phase of the ADM.

A good requirements management aims to maintain at a minimum:

| Field | Example |
|---|---|
| Identifier | `REQ-SEC-014` |
| Statement | "Personal data must be encrypted at rest." |
| Source | security policy / GDPR |
| Priority | high |
| Domain | data / technology |
| Acceptance Criteria | verifiable encryption and keys managed outside the application |
| Status | proposed / accepted / implemented / waived |
| Traceability | associated principle, decision, capability, project, and control |

The goal is not to turn the architecture into a massive ticketing tool. The value comes from the **traceability of requirements that genuinely influence structural decisions**.

### Requirement, Principle, and Decision: Do Not Confuse Them

We distinguish between:

- **requirement**: a condition the architecture must satisfy;
- **principle**: a durable rule guiding a set of decisions;
- **architecture decision**: a choice made in a specific context;
- **constraint**: a limitation that reduces the space of possible solutions.

Example:

```text
Exigence : les données doivent rester dans l'Union européenne.
    ↓
Principe : localisation et souveraineté sont vérifiées avant tout choix SaaS.
    ↓
Décision : pour le produit X, utilisation de la région eu-west du fournisseur Y.
    ↓
Contrôle : la pipeline IaC refuse une région non approuvée.
```

This chain makes the architecture **auditable and explainable**.

### III.5.5. The Three Useful Forms of Iteration

TOGAF becomes much lighter when we stop imagining a single annual cycle mechanically traversing all phases.

We can iterate:

1. **between phases**: for example B → C → back to B when application analysis reveals a business process change;
2. **within a phase**: multiple rapid versions of the target and gaps;
3. **across multiple levels of scope**: enterprise strategy, segment/domain, then capability or product.

A mature practice synchronizes these levels rather than producing a massive enterprise architecture before any ground-level work.

### Strategic, Segment, and Capability Architecture

A practical way to break down the work is as follows:

| Level | Typical Horizon | Question |
|---|---|---|
| Strategic | several years | Where does the enterprise want to go? |
| Segment / Domain | 1–3 years | How should a major domain evolve? |
| Capability / Product | months to 1–2 years | What concrete change must we implement? |

The horizons are not imposed by TOGAF. They simply illustrate the need to **adapt the granularity** of the ADM.

## Chapter 6 – Preliminary and Vision Phases (Preliminary & Phase A)

In this chapter, we address the **first steps of the ADM**, which form the foundation of any enterprise architecture initiative.  
Before producing models or diagrams, TOGAF emphasizes a key point: **the architecture must be framed, legitimized, and aligned with business challenges**.

The Preliminary and Phase A aim to answer two fundamental questions:

- _In what context will we do architecture?_    
- _Why is this architecture useful to the organization?_    

### III.6.1. Establishing the Architecture Framework (Preliminary Phase)

The Preliminary phase consists of **establishing the architecture function** within the organization.  
This is not yet about designing a target architecture, but about defining:

- the scope of the initiative,
- governance rules,
- roles and responsibilities,
- decision-making processes.

We aim to create a **stable working framework** within which architecture decisions can be made consistently and traceably.

This phase typically includes:

- assessing the organization’s **architectural maturity**,
- identifying existing practices,
- adapting TOGAF to the real context (size, culture, constraints),
- establishing a **governance body**, often called the _Architecture Board_.

Without this preparatory work, the architecture risks being:

- ignored by projects,
- perceived as an administrative constraint,
- or bypassed by operational teams.

The preliminary phase therefore aims to **legitimize the architecture function** and provide it with a clear framework.

### III.6.2. Definition of Architecture Principles

A major deliverable of this phase is the definition of **architecture principles**.

Principles are **guiding rules**, stable over time, that guide decisions. They ensure the coherence of the information system, even when numerous projects are carried out in parallel.

An architecture principle generally includes:

- a **clear title**,
- a **description**,
- a **business justification**,
- **concrete implications** on future choices.

Examples of common principles:

- priority to reusing existing components,
- interoperability between systems,
- centrality and quality of data,
- security integrated from the design phase,
- preference for open standards.

We emphasize an important point:  
principles are not merely statements of intent. They serve as an **arbitration tool**.  
When a project must choose between several solutions, it is the principles that allow for a consistent decision.

### III.6.3. Identification and Management of Stakeholders (Phase A)

Phase A explicitly introduces the concept of **stakeholders** (_stakeholders_).  
Enterprise architecture is not limited to a technical activity: it involves decisions that affect processes, organizations, and responsibilities.

We must therefore identify the relevant actors, for example:

- the executive management,
- business managers,
- IT teams,
- security and compliance managers,
- external partners.

For each stakeholder, we analyze:

- their objectives,
- their constraints,
- their level of influence,
- any potential resistance.

The goal is not merely to list actors, but to build an **adoption strategy**.  
An architecture, even technically perfect, fails if it is not accepted by those who must implement it.

### III.6.4. Target Vision and Business Value (Phase A)

Phase A concludes with the formulation of an **architecture vision**.

This vision is not yet a detailed architecture. It constitutes:

- a **strategic direction**,
- a clear message about expected benefits,
- a reference point for subsequent phases.

Here, we seek to answer a central question:

> _What value will the architecture bring to the organization?_

The vision must be understandable by decision-makers and business stakeholders. It highlights:

- efficiency gains,
- cost or risk reduction,
- improved data quality,
- the ability to adapt to future changes.

It can be expressed as:

- a summary document,
- a target capability map,
- an evolution scenario for the IT system.

This vision serves as a **guiding thread** for the entire ADM cycle. It helps prevent the architecture process from deviating into a purely technical or documentary exercise.

#### Chapter Conclusion

The preliminary and Vision phases play a fundamental role in the ADM. They lay the groundwork:

- organizationally,
- strategically,
- and politically for the architecture process.

We conclude that enterprise architecture does not begin with diagrams, but with:

- a governance framework,
- guiding principles,
- an understanding of stakeholders,
- and a clear vision of business value.

In the next chapter, we will move into the **actual design of the architecture**, starting with **Phase B: Business Architecture**, which forms the foundation for other domains.

## Chapter 7 – Phases B, C, and D: Architecture Design

In this chapter, we delve into the **core of architectural design** in ADM.  
After establishing the framework and defining an overall vision, phases B, C, and D aim to build the **detailed target architectures** for each major domain of the information system.

These phases follow a logical progression:

1. understand and structure the **business activities**,  
2. organize the **data and applications** that support them,  
3. define the **technical infrastructure** enabling their execution.  

The goal is not to produce isolated documents, but to build a **coherent architecture across its various layers**.

### III.7.1. Phase B: Business Architecture

Phase B involves describing the **target business architecture**, in alignment with the vision defined during phase A.

We seek to answer the question:

> _How should the organization operate to achieve its strategic objectives?_

This phase typically includes:

- identifying **business capabilities**,  
- modeling **key processes**,  
- describing **actors and roles**,  
- analyzing the gap between the current and target states.  

The business architecture serves as the **foundation** for other domains.  
If poorly defined, application and technical choices risk being inconsistent or unnecessary.

Key deliverables for this phase may include:

- process maps,  
- organizational models,  
- actor and capability catalogs,  
- an analysis of the gap between the current and target states.  

### III.7.2. Phase C: Data and Application Architecture

Phase C is often divided into two subparts:

- the **data architecture**,  
- the **application architecture**.  

These two dimensions are closely linked, as applications manipulate and produce data.

#### Data Architecture

The data architecture aims to structure the information required by business processes.  
We specifically seek to:

- identify **key data objects**,  
- model their relationships,  
- describe information flows,  
- define data governance rules.  

The objective is to ensure:

- data consistency,  
- data quality,  
- data availability for business needs.  

This step is critical in organizations where data constitutes a **strategic asset**.

#### Application Architecture

The application architecture describes the set of applications and services required to support business processes.

It includes:

- an inventory of existing applications,  
- the definition of target applications,  
- the allocation of functional responsibilities,  
- interactions between applications.  

We seek to answer questions such as:

- which application supports which process?  
- what redundancies exist in the IT system?  
- which systems should be modernized or replaced?  

Deliverables for this phase may include:

- application mappings,  
- process/application matrices,  
- diagrams of system interactions.  

### III.7.3. Phase D: Technical Architecture

Phase D involves defining the **target technical architecture**.  
It describes the environment in which applications will be deployed and executed.

This phase covers:

- hardware infrastructure,  
- cloud or on-premise environments,  
- networks and security,  
- technical platforms and middleware,  
- technological standards.  

We seek to answer the question:

> _What technical infrastructure is required to support the application architecture and business needs?_

The goal is not to choose a technology for its own sake, but to ensure:

- technical consistency,  
- maintainability,  
- security,  
- performance,  
- scalability.

### III.7.4. Modeling, Consistency, and Trade-offs

Phases B, C, and D must not be conducted independently.  
Their value lies in the **overall consistency** of the architecture.

#### Modeling as a Communication Tool

Modeling enables:

- representing processes,
- visualizing data flows,
- understanding interactions between systems.

Models primarily serve to:

- facilitate exchanges between stakeholders,
- make dependencies visible,
- support decision-making.

#### Managing Consistencies

Each domain influences the others:

- a business change may require new applications,
- a technical constraint may impose an application modification,
- a data issue may affect multiple processes.

The architect must therefore maintain a **cross-domain perspective**.

#### Architectural Trade-offs

These phases are also moments for trade-offs:

- standardization or specialization,
- centralization or distribution,
- purchasing or internal development,
- modernization or maintaining the status quo.

These trade-offs must be:

- justified by architectural principles,
- aligned with the business vision,
- documented and governed.

#### Chapter Conclusion

Phases B, C, and D constitute the **core of architectural design** in TOGAF.  
They enable the construction of a consistent target architecture, starting from business needs to arrive at technical choices.

We conclude that:

- business architecture structures the thinking,
- data and application architecture implements capabilities,
- technical architecture provides the execution foundation,
- consistency across these domains is the central responsibility of the architect.

In the next chapter, we will address phases E and F, which concern **transformation planning** and the construction of migration paths toward the target architecture.

## Chapter 8 – Phases E and F: Transformation and Migration

In this chapter, we shift from an **architectural design logic** to a **practical implementation logic**.  
Phases B, C, and D have enabled the definition of a consistent target architecture. Phases E and F now address a critical question:

> _How to transition from the current architecture to the target architecture in a realistic, controlled, and governed manner?_

These phases form the link between:

- the **architectural vision**,    
- and the **actual transformation projects**.

### III.8.1. Opportunities and Solutions (Phase E)

Phase E involves identifying **concrete solutions** to bridge the gap between the current architecture (_baseline_) and the target architecture (_target_).

We start from the gap analysis conducted in previous phases:

- processes to transform,
- applications to replace or create,
- infrastructures to modernize,
- data to restructure.

These gaps become **transformation opportunities**.

### Solution Identification

Each gap may lead to multiple possible solutions:

- development of a new application,
- acquisition of a market solution,
- refactoring of a business process,
- migration to a cloud infrastructure,
- implementation of a data repository.

The goal is not yet to precisely plan projects, but to:

- group actions into **coherent solutions**,
- identify **major initiatives**,
- estimate organizational and technical impacts.

### Grouping into Solution Blocks

TOGAF often suggests grouping actions into **work packages** or **solution building blocks**:

- modernization of the customer management system,
- implementation of a data platform,
- refactoring of the network infrastructure,
- rationalization of the application portfolio.

These blocks facilitate overall understanding and prepare for the planning phase.

### III.8.2. Migration Scenarios (Phase F)

Once solutions are identified, Phase F focuses on defining **how and in what order** they will be implemented.

We are not seeking a single, ideal trajectory, but several possible **migration scenarios**.

### Scenario Construction

A migration scenario describes:

- a sequence of projects,
- an order of transformation,
- a deployment rhythm.

Multiple scenarios can be considered:

- rapid and centralized transformation,
- progressive migration by domain,
- modernization by business priorities,
- opportunistic transformation linked to existing projects.

Each scenario is evaluated based on:

- costs,
- risks,
- timelines,
- organizational impacts.

### III.8.3. Roadmap Development

Based on the selected scenarios, we construct a **transformation roadmap**.

The roadmap is a temporal representation of:

- the sequence of projects,
- key milestones,
- dependencies between initiatives.

It enables answering concrete questions:

- which transformations should be prioritized?
- which projects can be executed in parallel?
- what technical or organizational dependencies exist?

### Characteristics of an Effective Roadmap

An effective roadmap must be:

- **realistic**, taking organizational capabilities into account,
- **readable**, for decision-makers and business stakeholders,
- **prioritized**, based on business value and risks,
- **evolvable**, to adapt to changes.

The roadmap serves as a **strategic steering tool**, not merely a technical schedule.

### III.8.4. Risk and Constraint Management

Phases E and F explicitly integrate **risk management** and constraints.  
Any architectural transformation involves uncertainties that must be anticipated.

### Types of Risks

The main types of risks encountered are:

- technical risks (complexity, obsolescence, interoperability),
- organizational risks (resistance to change, lack of skills),
- financial risks (budget overruns),
- operational risks (service disruption, data loss).

### Constraints to Consider

Constraints can be:

- budgetary,
- regulatory,
- contractual,
- technical,
- organizational.

An ideal transformation on paper may be **unfeasible in practice** if these constraints are not addressed.

### Mitigation Strategies

For each identified risk, we define:

- reduction measures,
- contingency plans,
- security prioritization.

Risk management is a central element in building a **credible and acceptable** trajectory.

### Chapter Conclusion

Phases E and F mark the transition between:

- architecture as **vision and design**,
- and architecture as a **transformation program**.

We conclude that these phases aim to:

- identify concrete solutions,
- build migration scenarios,
- establish a realistic roadmap,
- manage risks and constraints.

They translate the target architecture into an **operational trajectory**, directly linking architects' work to transformation projects.

In the next chapter, we will address Phases G and H, dedicated to **architecture governance** and **continuous improvement**.

## Chapter 9 – Phases G and H: Governance and Continuous Improvement

In previous chapters, we have studied:

- the construction of the target architecture,
    
- gap analysis,
    
- transformation planning,
    
- as well as the development of migration roadmaps.
    

However, defining an architecture is not sufficient.  
A central question remains:

> _How to ensure that projects truly adhere to the defined architecture, and how to evolve this architecture over time?_

Phases G and H of the ADM directly address this challenge. They introduce the concept of **architectural governance** and embed TOGAF within a logic of **continuous improvement**.

These phases are fundamental, as they remind us that enterprise architecture is not a one-time documentation exercise, but a **permanent process of steering and adaptation**.

### III.9.1. Architectural Governance (Phase G)

#### III.9.1.1 Definition of Architectural Governance

Architectural governance refers to the set of mechanisms that enable:

- controlling the application of architectural principles,
    
- ensuring the overall coherence of the information system,
    
- supervising strategic decisions,
    
- and maintaining alignment between business strategy and technical implementation.
    

In TOGAF, governance is not considered an ancillary activity. On the contrary, it constitutes a central dimension of enterprise architecture.

Without governance:

- each project evolves according to its own logic,
    
- standards diverge,
    
- redundancies multiply,
    
- and the information system gradually loses its coherence.
    

#### III.9.1.2 Objectives of Governance

Governance pursues several complementary objectives.

### Ensure Overall Coherence

Projects must align with a common trajectory and respect:

- architectural principles,
    
- defined standards,
    
- target architectures.
    

### Guide Strategic Decisions

Technical or organizational choices with significant impact must be:

- analyzed,
    
- documented,
    
- collectively validated.
    

### Manage Complexity

Governance helps limit:

- duplication of solutions,
    
- heterogeneous technologies,
    
- uncontrolled dependencies.
    

### Support Strategy

The architecture must remain aligned with:

- business priorities,
    
- regulatory constraints,
    
- transformation goals.
    

#### III.9.1.3 Governance Stakeholders

Architectural governance involves several categories of stakeholders.

### The Architecture Board

TOGAF typically recommends establishing an **Architecture Board** (_Architecture Board_).

This board may include:

- enterprise architects,
    
- technical managers,
    
- business representatives,
    
- security or compliance managers,
    
- sometimes the IT leadership.
    

Its role includes:

- validating architectural directions,
    
- arbitrating conflicts,
    
- reviewing exceptions,
    
- overseeing the overall coherence of the IT system.
    

### Architects

Architects play a cross-functional role:

- they support projects,
    
- monitor compliance,
    
- participate in decision-making,
    
- and maintain architectural reference frameworks.
    

They are not merely modelers, but **governance actors**.

### III.9.2. Project Compliance

#### III.9.2.1 Why Control Compliance?

In TOGAF, projects are considered the **vectors of architectural transformation**.

However, a project often prioritizes:

- its own time constraints,
    
- budgetary imperatives,
    
- immediate functional objectives.
    

There is therefore a natural risk of divergence between:

- the project’s interests,
    
- and the overall coherence of the information system.
    

Architectural compliance aims to reduce this risk.

---

#### III.9.2.2 Architecture Reviews

Project compliance is generally assessed through **architecture reviews**.

These reviews can take place:

- at the project launch,
    
- during the design phase,
    
- before production deployments,
    
- or during major evolutions.
    

Reviews focus particularly on:

- adherence to architectural principles,
    
- alignment with the roadmap,
    
- impacts on other systems,
    
- security and compliance,
    
- technological choices.
    

---

#### III.9.2.3 Architectural Exceptions

In practice, some projects cannot fully comply with the target architecture.

Reasons may include:

- budget constraints,
    
- tight deadlines,
    
- historical dependencies,
    
- regulatory obligations,
    
- or technical constraints.
    

TOGAF therefore provides a **controlled exception mechanism**.

An exception must:

- be explicitly stated,
    
- justified,
    
- analyzed,
    
- validated by governance,
    
- and tracked over time.
    

The goal is not to prohibit deviations, but to make them:

- visible,
    
- managed,
    
- and temporary where possible.
    

---

### III.9.3. Change Management (Phase H)

#### III.9.3.1 Architecture as a Living Process

Enterprise architecture is never final.

Organizations constantly evolve:

- new regulations,
    
- new usages,
    
- market changes,
    
- technological innovations,
    
- organizational transformations.
    

Architecture must therefore be capable of:

- integrating these changes,
    
- without losing overall coherence.
    

---

#### III.9.3.2 Objectives of Change Management

Phase H aims to:

- monitor the evolution of the context,
    
- identify impacts on the architecture,
    
- adjust target architectures,
    
- initiate new ADM cycles when necessary.
    

This phase transforms enterprise architecture into a **continuous process**, not a one-time project.

---

#### III.9.3.3 Monitoring and tracking emerging trends

Change management also involves keeping track of:

- technological developments,
    
- regulatory changes,
    
- changes within the organization,
    
- developments in the business.
    

The objective is to anticipate changes likely to affect the information system.

---

### III.9.4. Knowledge Capitalization and Continuous Improvement

#### III.9.4.1 Capitalizing on Knowledge

Each ADM cycle produces:

- models,
    
- standards,
    
- decisions,
    
- lessons learned.
    

TOGAF strongly encourages capitalizing on these elements to:

- avoid knowledge loss,
    
- accelerate future projects,
    
- progressively improve architectural maturity.
    

---

#### III.9.4.2 Architecture Repositories

The capitalized elements are integrated into repositories:

- architectural principles,
    
- technical standards,
    
- reference models,
    
- integration patterns,
    
- application catalogs.
    

These repositories become a strategic asset for the organization.

---

#### III.9.4.3 Continuous Improvement

Continuous improvement relies on several mechanisms:

- project lessons learned,
    
- gap measurement,
    
- incident analysis,
    
- standard evolution,
    
- principle revision.
    

The goal is to make the architecture:

- more robust,
    
- more coherent,
    
- better adapted to future transformations.
    

---

#### Chapter Conclusion

Phases G and H close the ADM cycle by introducing:

- architectural governance,
    
- compliance control,
    
- change management,
    
- and continuous improvement.
    

We conclude that enterprise architecture is not merely a design activity, but a **permanent mechanism for steering the information system**.

The value of TOGAF therefore lies not only in its ability to model a target architecture, but in its capacity to:

- maintain this consistency over time,
    
- support transformations,
    
- and structurally establish long-term IT governance.

# Part IV – Artifacts, Deliverables, and Governance

## Chapter 10 – Artifacts, Deliverables, and Building Blocks

In previous chapters, we have studied:

- the general logic of TOGAF,
    
- the different phases of the ADM,
    
- and the governance and transformation mechanisms.
    

However, an enterprise architecture approach cannot function without an essential element:

> _the production of artifacts that represent, document, and communicate the architecture._

In TOGAF, artifacts play a central role. They constitute:

- the memory of the architecture,
    
- a communication medium,
    
- a decision-support tool,
    
- and a governance mechanism.
    

We must, however, keep in mind a fundamental principle:

> _An artifact has value only if it is useful for understanding, decision-making, or action._

The goal is therefore not to produce exhaustive and bureaucratic documentation, but to create representations adapted to the organization's actual needs.

### IV.10.1. Architecture Content Framework: Three Objects to Distinguish

#### IV.10.1.1. Deliverable, Artifact, and Building Block

The **TOGAF Architecture Content Framework** invites us to distinguish three concepts:

- **deliverable**: a formal result submitted for review or approval, often a document package;
- **artifact**: a representation of an aspect of the architecture, such as a catalog, matrix, or diagram;
- **building block**: a potentially reusable component of the architecture or solution.

A single deliverable can therefore contain multiple artifacts. An artifact can represent multiple building blocks.

```text
Deliverable
├── Artifact : catalogue
├── Artifact : matrice
└── Artifact : diagramme
        ↓ décrit
   ABB / SBB
```

This distinction avoids a common mistake: **treating each diagram as an independent mandatory deliverable**.

Content is typically stored in an **Architecture Repository** to enable reuse, versioning, governance, and traceability.

---

#### IV.10.1.2. Three Major Categories of Artifacts

TOGAF primarily distinguishes three major families of artifacts:

- **catalogs**,
    
- **matrices**,
    
- **diagrams**.
    

These categories are complementary and address different needs.

---

### IV.10.2. Catalogs

#### IV.10.2.1. Definition

Catalogs are structured list or reference representations.

They allow for:

- inventorying IT system elements,
    
- ensuring traceability,
    
- centralizing important information.
    

Catalogs are particularly useful in complex environments where the number of:

- applications,
    
- actors,
    
- data,
    
- or technologies  
    is high.
    

---

#### IV.10.2.2. Examples of Catalogs

### Application Catalog

It lists:

- existing applications,
    
- their responsibilities,
    
- their owners,
    
- their dependencies,
    
- their lifecycle status.
    

---

### Business Actor Catalog

It describes:

- roles,
    
- responsibilities,
    
- organizational units,
    
- interactions between actors.
    

---

### Technology Catalog

It references:

- operating systems,
    
- databases,
    
- middleware,
    
- cloud platforms,
    
- technical standards used.
    

---

#### IV.10.2.3. Benefits of Catalogs

Catalogs enable, among other things:

- rationalizing the IT system,
    
- identifying redundancies,
    
- preparing transformations,
    
- supporting governance.
    

They also serve as a foundation for other artifacts.

---

### IV.10.3. Matrices

#### IV.10.3.1. Definition

Matrices allow the representation of **relationships between elements**.

They are particularly useful for:

- visualizing dependencies,
    
- analyzing impacts,
    
- identifying critical areas of the IT system.
    

Matrices play a central role in cross-functional analyses.

---

#### IV.10.3.2. Examples of Matrices

#### Process / Applications Matrix

It allows identifying:

- which applications support which business processes,
    
- functional redundancies,
    
- critical dependency zones.
    

#### Applications / Data Matrix

It describes:

- which applications create,
    
- modify,
    
- or consume certain data.
    

This matrix is essential for:

- migration projects,
    
- data governance,
    
- impact analysis.
    

#### Actors / Processes Matrix

It represents:

- responsibilities,
    
- organizational interactions,
    
- dependencies between business areas.
    

#### IV.10.3.3. Value of Matrices

Matrices enable:

- moving from a local to a systemic view,
    
- understanding the impacts of changes,
    
- supporting architectural decisions.
    

They often serve as highly effective tools for architects and decision-makers.

### IV.10.4. Diagrams

#### IV.10.4.1. Definition

Diagrams graphically represent the architecture.

They allow for:

- synthesizing complex information,
    
- facilitating communication,
    
- making interactions and dependencies visible.
    

Diagrams are often the most visible artifacts of enterprise architecture.

---

#### IV.10.4.2. Types of Diagrams

### Business Diagrams

They represent:

- processes,
    
- business flows,
    
- organizational interactions.
    

---

### Application Diagrams

They describe:

- applications,
    
- interfaces,
    
- inter-application flows.
    

---

### Technical Diagrams

They show:

- infrastructures,
    
- networks,
    
- cloud environments,
    
- technical components.
    

---

### Data Diagrams

They allow representing:

- entities,
    
- relationships,
    
- data flows.
    

---

### IV.10.5. Examples of Concrete Deliverables

Artifacts produced in TOGAF can be grouped into broader deliverables.

Among the frequently encountered deliverables:

- architecture dossier,
    
- application mapping,
    
- transformation roadmap,
    
- technical standards repository,
    
- gap analysis (_gap analysis_),
    
- application catalog,
    
- governance dossier.
    

These deliverables serve:

- architects,
    
- business leaders,
    
- project teams,
    
- governance managers.
    

---

### IV.10.6. Best Practices for Documentation

#### IV.10.6.1. Produce Only What Is Useful

A common mistake is to produce documentation that is:

- too voluminous,
    
- too complex,
    
- quickly outdated.
    

In TOGAF, we prioritize documentation that is:

- targeted,
    
- maintainable,
    
- adapted to real-world usage.
    

---

#### IV.10.6.2. Tailor Artifacts to Stakeholders

Not all stakeholders have the same needs:

- a business leader expects a strategic view,
    
- a technical architect requires technical details,
    
- a project team seeks operational rules.
    

Artifacts must therefore be:

- contextualized,
    
- understandable,
    
- adapted to their audience.
    

---

#### IV.10.6.3. Maintain Document Consistency

Architecture documentation must remain:

- consistent,
    
- synchronized,
    
- governed.
    

An outdated diagram can become more dangerous than a lack of documentation.

Therefore, it is necessary to:

- define responsibilities,
    
- version artifacts,
    
- integrate their updates into governance.
    

---

#### Chapter Conclusion

TOGAF artifacts provide the tangible foundation for enterprise architecture.  
They enable:

- representing the information system,
    
- formalizing decisions,
    
- communicating among stakeholders,
    
- supporting governance,
    
- and driving transformations.
    

We emphasize that:

- catalogs structure information,
    
- matrices make relationships visible,
    
- diagrams facilitate holistic understanding.
    

However, the value of artifacts lies not in their quantity, but in their ability to:

- support decision-making,
    
- improve consistency,
    
- and sustainably accompany the evolution of the information system.

# Part IV – Artifacts, Deliverables, and Governance — Continued

## Chapter 11 – Architecture Governance

Architecture governance transforms architecture into a **decision-making mechanism**. An organization may possess excellent diagrams yet remain poorly governed if no one knows:

- who decides;
- which choices require review;
- which standards are mandatory;
- how exceptions are granted;
- how compliance is verified after the decision.

### IV.11.1. Architecture Governance

Governance aims to ensure three properties:

1. **accountability**: every decision has an owner;
2. **transparency**: reasoning and exceptions are traceable;
3. **compliance**: implementation can be compared against the approved architecture.

We therefore avoid two extremes:

- architecture without power, reduced to recommendations;
- "SI police" architecture, which adds committees without improving decisions.

### IV.11.2. Architecture Board

An **Architecture Board** is a governance mechanism, not necessarily a large weekly committee.

Its responsibilities may include:

- validating principles;
- arbitrating major decisions;
- maintaining the framework and standards;
- deciding on exceptions;
- tracking architectural risks;
- verifying consistency across domains;
- sponsoring improvements to architectural capability.

A typical composition includes:

- enterprise architecture;
- business architecture;
- data;
- security;
- platform/cloud;
- product or program managers;
- business representatives when decisions affect their domain.

### IV.11.3. Minimal RACI

| Activity | Sponsor | Architecture Board | Architect | Product / Project |
|---|---|---|---|---|
| approve the vision | A | C | R | C |
| produce the target architecture | C | C | R | C |
| choose a local solution | I | C based on threshold | C | R/A |
| accept a major exception | C | A/R | C | C |
| implement | I | I | C | R/A |
| verify compliance | I | A | R | C |

`R` = Responsible, `A` = Accountable, `C` = Consulted, `I` = Informed.

The table must be adapted. Its value lies in making visible the areas where **everyone thought someone else was deciding**.

### IV.11.4. Architecture Contract

An **Architecture Contract** formalizes the agreement between architecture stakeholders and those responsible for implementation.

In a modern organization, it may be lightweight:

- an Architecture Decision Record;
- verifiable constraints;
- acceptance criteria;
- reference to the roadmap;
- known exceptions;
- responsibilities.

The term "contract" therefore does not necessarily imply a heavy legal document.

### IV.11.5. Compliance Review

A compliance review should not ask "does the project resemble the diagram?". It verifies observable points:

- mandatory standards adhered to;
- interfaces compliant;
- security requirements met;
- data ownership defined;
- observability available;
- recovery capability tested;
- debt and exceptions documented.

Example of a template:

```markdown
## Revue AR-2026-017

- Produit : Gestion des inscriptions
- Architecture cible : EA-UNIV-03
- Décision : conforme avec réserves

### Écarts
- EXC-12 : base PostgreSQL 17 au lieu du standard 18
- EXC-13 : absence temporaire de réplication inter-zone

### Conditions
- migration PostgreSQL avant 2027-01-31
- test PRA avant mise en production générale
```

### IV.11.6. Exceptions

A healthy exception has:

- a **reason**;
- an **accepted risk**;
- an **owner**;
- an **expiration or review date**;
- an exit strategy if the deviation is temporary.

An exception without an owner or expiration date quickly becomes a de facto standard.

### IV.11.7. Automated Governance

Some decisions can become **policy as code**:

```text
Principe d'architecture
       ↓
Standard vérifiable
       ↓
Contrôle CI / IaC / admission controller
       ↓
Preuve de conformité
```

Examples:

- Terraform rejects unapproved cloud regions;
- a pipeline requires an SBOM;
- Kubernetes prohibits privileged containers;
- a platform catalog limits runtime versions.

Automation does not replace governance: it only automates rules that are **sufficiently precise to be tested**.

### IV.11.8. Measuring Governance

Bad KPIs count produced diagrams. Better indicators measure:

- average decision time;
- number of expired exceptions;
- proportion of standards automatically verified;
- reduction in redundant applications;
- evolution of technical debt;
- restoration time;
- reduction in critical dependencies;
- value obtained from transformations.

Architecture must deliver organizational outcomes, not just a volume of documentation.

---

# Part V – TOGAF in Practice

## Chapter 12 – TOGAF and Modern Approaches

TOGAF is sometimes opposed to Agile, DevOps, or product-based operations. This opposition mainly stems from a **document-driven and sequential** application of the framework. The 10th Edition and its Series Guides instead emphasize adapting the practice.

### V.12.1. Tailoring: Adapt Before Applying

Before an ADM cycle, we define:

- scope;
- stakeholders;
- depth of modeling;
- actual deliverables required;
- decision rhythm;
- tools;
- links with product, project, and security processes.

A transformation of 30 applications and an internal API decision should not use the same level of ceremony.

### V.12.2. TOGAF and Agile

An agile practice can use the ADM as a **coherence framework**, without turning each sprint into an ADM phase.

```text
Architecture stratégique
       ↓ garde-fous
Product / Platform teams
       ↓ feedback
Architecture landscape
       ↓
Nouvelle itération de l'architecture
```

We prioritize:

- just-enough detailed architectures;
- explicit assumptions;
- rapid reversible decisions;
- feedback loops;
- evolving roadmaps;
- small reviews close to the work.

### V.12.3. Intentional and Emergent Architecture

We need both:

- **intentional**: principles, constraints, target states, desired platforms, and interfaces;
- **emergent**: learning from teams, prototypes, incidents, and real constraints.

An architecture that is purely intentional becomes theoretical. An architecture that is purely emergent often ends up producing an inconsistent set.

### V.12.4. TOGAF and DevOps

With DevOps, architecture is also expressed through:

- IaC templates;
- base images;
- pipelines;
- policy as code;
- service catalogs;
- observability;
- platform golden paths.

Therefore, the architecture repository is no longer limited to Office documents.

### V.12.5. Product Architecture

Moving from **project** to **product** changes the timeline: a digital capability can live for ten years while a project lasts six months.

Architecture must then follow:

- durable ownership;
- product lifecycle;
- APIs and contracts;
- total cost of ownership;
- debt;
- SLO;
- evolution capacity.

### V.12.6. Modular Monolith, Microservices, and TOGAF

TOGAF does not recommend microservices by principle.

The right question is:

> What solution structure best satisfies the enterprise’s capabilities, qualities, constraints, and trajectories?

We evaluate:

- team autonomy;
- business coupling;
- data ownership;
- latency;
- resilience;
- operational cost;
- distributed complexity;
- real need for independent deployments.

A **target architecture** can perfectly accommodate a modular monolith.

### V.12.7. Cloud and Platform

TOGAF is especially helpful in avoiding a "per-account" cloud approach without a common model.

Useful artifacts:

- landing zone principles;
- identity model;
- data classification;
- network architecture;
- resilience standards;
- approved cloud services catalog;
- FinOps / cost model;
- sovereignty rules;
- multi-region strategy.

### V.12.8. Kubernetes

Kubernetes is a **SBB**, not an enterprise strategy.

An ABB could be:

> a platform for running containerized services that scales automatically, supports observability and tolerates the failure of a node.

Kubernetes can fulfill this need, but the choice must remain separate from the logical requirement.

### V.12.9. Business Architecture: Capabilities and Value Streams

Two tools are particularly useful for linking strategy and transformation.

#### Business capability

A capability describes **what the organization knows how to do**, without confusing it with its organizational chart or an application.

Examples for a university:

- recruit a student;
- manage enrollment;
- schedule teaching;
- issue a diploma;
- administer research.

We can evaluate each capability:

| Capability | Strategic importance | Maturity | Pain | Investment |
|---|---:|---:|---:|---:|
| Enrollment | 5 | 2 | 5 | priority |
| Diplomas | 4 | 4 | 2 | maintain |
| Alumni | 2 | 3 | 2 | low |

#### Value stream

A **value stream** describes the major steps required to deliver value to a stakeholder.

```mermaid
flowchart LR
    A[Candidature] --> B[Admission]
    B --> C[Inscription]
    C --> D[Scolarité]
    D --> E[Diplomation]
```

Capabilities and value streams are complementary: value streams show **how value progresses**, while capabilities show **what must be mastered to produce it**.

### V.12.10. Data and Information Mapping

Modern data architecture goes beyond a simple list of databases.

We map:

- business concepts;
- ownership;
- reference systems;
- flows;
- classification;
- quality;
- retention;
- analytical/IA uses.

A useful matrix:

| Business object | Owner | Source of truth | Consumers | Sensitivity |
|---|---|---|---|---|
| Student | Academic Affairs | SIS | LMS, BI, IAM | high |
| Course | Training | Catalog | website, LMS | low |
| Payment | Finance | ERP | BI | high |

### V.12.11. Security as a Cross-Cutting Concern

Security is not a "fifth domain" we add at the end. It permeates:

- Business: responsibilities, fraud, continuity;
- Data: confidentiality, integrity, retention;
- Application: access control, APIs;
- Technology: segmentation, hardening, keys;
- Migration: coexistence risks;
- Governance: exceptions and evidence.

We link requirements to `[[Sécurité avancée sous Linux]]`, `[[OAuth OpenID]]`, GDPR, and the security frameworks used in the organization.

### V.12.12. Enterprise Architecture and AI

Generative AI introduces new questions:

- where do prompts and data transit?
- which model is authorized for which data class?
- how to version prompts and policies?
- how to manage access to an agent's tools?
- what observability?
- what cost limits?
- what reversibility with respect to the provider?
- what regulatory requirements?

An ABB could be a **governed access service for models**; an SBB could be a specific gateway or a set of providers.

### V.12.13. ArchiMate: Language, Not a Method

**ArchiMate 3.2** is The Open Group's current enterprise architecture modeling language. It complements TOGAF:

- TOGAF structures the **process**;
- ArchiMate provides a **graphical language** to represent elements and relationships.

Therefore, it is incorrect to say "a TOGAF diagram" when you actually mean "an ArchiMate model produced during a TOGAF process."

### V.12.14. C4, UML, and Mermaid

All artifacts do not require ArchiMate.

- **ArchiMate**: enterprise consistency and cross-domain relationships;
- **C4**: software architecture and system/container/component boundaries;
- **UML**: detailed behaviors and structures;
- **Mermaid**: lightweight, versionable documentation.

The choice of language depends on the reader and the question.

---

## Chapter 13 – Case Studies

### V.13.1. Common Method

For each case study, we follow a streamlined path:

1. drivers and problem;
2. stakeholders;
3. relevant capabilities;
4. baseline;
5. target;
6. gaps;
7. work packages;
8. roadmap;
9. governance;
10. metrics.

### V.13.2. Case 1 — University: Digital Enrollment

#### Drivers

- too much double data entry;
- long enrollment delays;
- inconsistent data;
- GDPR requirements;
- proliferation of portals.

#### Simplified Baseline

```mermaid
flowchart LR
    C[Candidat] --> P1[Portail candidature]
    P1 --> DB1[(Base candidature)]
    P1 --> X[Exports CSV]
    X --> SIS[Système scolarité]
    SIS --> DB2[(Dossier étudiant)]
    SIS --> IAM[IAM]
    SIS --> LMS[LMS]
```

Problems:

- batch integrations;
- identity created too late;
- duplication;
- unclear ownership;
- low observability.

#### Target

We retain, for example:

- a clear student dossier reference model;
- contractualized APIs;
- events for certain changes;
- federated identity;
- consent and retention governed;
- cross-system observability.

#### Gaps

| Gap | Work package |
|---|---|
| no standard API | Students API v1 |
| duplicated data | targeted MDM program |
| late IAM | event-driven provisioning |
| lack of traceability | centralized logs/audit |

#### Roadmap

```text
T0      Cartographie + ownership
T+3m    API façade sur le SIS
T+6m    nouvel IAM/provisioning
T+9m    migration du portail
T+12m   suppression des exports CSV critiques
```

TOGAF provides a **governed trajectory** here, not the choice of a frontend framework.

### V.13.3. Case 2 — Administration: Identity Consolidation

Context: Several departments maintain their own directory, MFA, and account model.

Targeted capabilities:

- manage identities;
- authenticate;
- authorize;
- audit;
- manage entitlement lifecycle.

Target architecture:

```mermaid
flowchart LR
    U[Utilisateur] --> IDP[Identity Provider]
    HR[SIRH] --> IDP
    IDP --> A[Application A]
    IDP --> B[Application B]
    IDP --> C[Application C]
    IDP --> AUDIT[Audit]
```

Decisions to govern:

- protocol (OIDC/SAML);
- identity source;
- MFA;
- external accounts;
- role separation;
- log retention;
- migration strategy.

### V.13.4. Case 3 — SaaS: Monolith to Evolving Architecture

The initial problem is not "we have a monolith." It is:

- too risky deployments;
- unclear ownership;
- cyclic dependencies;
- shared database schema;
- unavailability during migrations.

A bad target would be:

> switch to 80 microservices.

A more architectural target:

- explicit bounded contexts;
- directed dependencies;
- clear ownership;
- stable contracts;
- decoupled deployments when value justifies it;
- observability and SLOs.

The first plateau can be a **modular monolith**, with certain domains extracted when the need is demonstrated.

### V.13.5. Case 4 — Cloud: Moving Beyond "Lift-and-Shift"

Baseline:

- on-premise VMs;
- local backups;
- manual processes;
- legacy licenses.

The target should not be "the same VMs in the cloud." We evaluate capabilities:

- availability;
- elasticity;
- data;
- security;
- operations;
- costs;
- sovereignty.

We can categorize applications:

```text
retain / retire / rehost / replatform / refactor / replace
```

TOGAF helps link these choices to an **enterprise roadmap**, rather than performing migration after migration without coherence.

### V.13.6. Critical Analysis

For each case, we must be able to answer:

- what business objective justifies the transformation?
- what assumption could invalidate the target?
- what decision is reversible?
- what dependency is critical?
- what step delivers value on its own?
- how will we measure the outcome?

If these answers are missing, the architecture is likely too technology-focused.

---

# Part VI – Professional Perspectives and Certifications

## Chapter 14 – Professional Roles and Use Cases

### VI.14.1. Enterprise Architect

The enterprise architect works at the intersection:

```text
stratégie ↔ capabilities ↔ organisation ↔ données ↔ applications ↔ technologie
```

Typical responsibilities:

- clarify drivers;
- build options;
- articulate trade-offs;
- maintain a trajectory;
- facilitate cross-functional decisions;
- govern without becoming a bottleneck.

### VI.14.2. Business Architect

The business architect focuses more on:

- capabilities;
- value streams;
- organization;
- stakeholders;
- business information;
- transformation impacts.

This role should not be reduced to "the architect who doesn't do technical work."

### VI.14.3. Solution Architect

They translate part of the target architecture into a coherent solution:

- components;
- interfaces;
- qualities;
- technologies;
- deployment;
- costs;
- risks.

Their scope is generally more localized than that of the enterprise architect.

### VI.14.4. Data Architect

They work on:

- conceptual models;
- ownership;
- flows;
- quality;
- governance;
- analytical architectures;
- lifecycle and security.

### VI.14.5. Security Architect

They transform threats and policies into architectural requirements and controls:

- trust boundaries;
- identity;
- segmentation;
- encryption;
- secrets;
- resilience;
- logging;
- supply chain.

### VI.14.6. IT Urbanist

In France, the term **IT urbanist** remains common. Depending on the organization, it covers part of the Enterprise Architecture responsibilities:

- mapping;
- zoning/domain segmentation;
- trajectories;
- rationalization;
- exchange principles.

Titles may vary; it's important to look at the **actual scope of the role**.

### VI.14.7. Platform Architect

Platform engineering has reinforced an intermediate role: the architect helps transform standards into **consumable capabilities**:

- golden paths;
- templates;
- shared services;
- automated policies;
- observability;
- developer portal.

The platform then becomes a concrete way to industrialize certain ABBs.

### VI.14.8. Skills Beyond TOGAF

Knowing the TOGAF vocabulary is not enough. A good architect develops:

- modeling;
- facilitation;
- communication;
- financial analysis;
- security;
- data;
- distributed systems;
- negotiation;
- business understanding;
- risk analysis;
- change management.

TOGAF is a **framework**, not a substitute for experience.

---

## Chapter 15 – TOGAF Certifications

### VI.15.1. Do Not Say "TOGAF 10 Foundation"

The Open Group has deliberately **decoupled the certification names from the version number of the standard**.

Modern naming includes:

- **TOGAF Enterprise Architecture Foundation**;
- **TOGAF Enterprise Architecture Practitioner**;
- **TOGAF Business Architecture Foundation**;
- various specialized credentials in the portfolio.

Therefore, the current certification should not be called "TOGAF 10 Certified."

### VI.15.2. Foundation

The **TOGAF Enterprise Architecture Foundation** level primarily verifies:

- concepts;
- vocabulary;
- structure;
- understanding of the ADM;
- governance and content basics.

It validates a knowledge base; it does not, by itself, demonstrate the ability to transform a complex organization.

### VI.15.3. Practitioner

The **TOGAF Enterprise Architecture Practitioner** level focuses more on application and analysis:

- using the ADM in context;
- adapting the approach;
- reasoning about scenarios;
- governing and communicating decisions.

The Open Group ties this path to a Body of Knowledge from the 10th Edition.

### VI.15.4. Exam Pathways

As of the update of this course, The Open Group documents:

| Exam | Role |
|---|---|
| `OGEA-101` | Enterprise Architecture Part 1 |
| `OGEA-102` | Enterprise Architecture Part 2 |
| `OGEA-103` | Combined Part 1 + Part 2 |
| `OGEA-10B` | Bridge from TOGAF 9 Certified |

Codes, modalities, and prices may change: always check the official page before enrolling.

### VI.15.5. Business Architecture Foundation

This path focuses on the business aspect of architecture:

- business capabilities;
- value streams;
- information;
- stakeholders;
- strategy and transformation.

It may be relevant for someone more aligned with business transformation than technological architecture.

### VI.15.6. Specialized Credentials

The portfolio also includes more targeted paths around specific skills. The Open Group notably cites paths/credentials for domains such as:

- Agile;
- Digital;
- EA leadership.

The catalog may evolve faster than the Fundamental Content: we therefore avoid freezing in the course a list assumed to be immutable.

### VI.15.7. Certification vs Competence

A certification demonstrates:

- knowledge of a Body of Knowledge;
- success in a standardized assessment.

It does not automatically prove:

- facilitation ability;
- cloud expertise;
- security mastery;
- ability to convince an executive committee;
- experience with a real transformation.

Therefore, a strong professional portfolio combines:

```text
connaissance TOGAF
+ expérience réelle
+ architecture technique
+ compréhension métier
+ communication
+ preuves de décisions et résultats
```

### VI.15.8. Smart Preparation

For Foundation:

1. vocabulary;
2. structure of the standard;
3. ADM phases;
4. content and governance concepts;
5. practice questions.

For Practitioner:

1. ability to explain the **why** behind a phase;
2. practice tailoring;
3. reason through cases;
4. connect stakeholders, requirements, gaps, and roadmap;
5. practice scenarios rather than memorizing lists only.

---

# General Conclusion

TOGAF primarily provides a **discipline of transformation**:

- start from drivers;
- understand the current state;
- define a desired future;
- articulate gaps;
- organize the trajectory;
- govern decisions;
- learn from implementation.

Its value diminishes when reduced to:

- a collection of templates;
- a Waterfall cycle;
- an exam;
- a diagram factory;
- a justification for multiplying committees.

A healthy use can be summarized as:

> **Adapt the framework to the problem, produce the minimum artifacts needed to decide, then maintain traceability between strategy, architecture, transformation, and results.**

## What TOGAF Does Not Replace

TOGAF does not replace:

- a development methodology;
- product management;
- ITIL;
- COBIT;
- a modeling language;
- a detailed software architecture;
- a cybersecurity framework;
- change management;
- the architect's judgment.

It provides a structure within which these disciplines can be articulated.

---

# Practical Exercises

## TP 1 — Identify Drivers and Stakeholders

Based on a known organization:

1. identify five drivers;
2. identify ten stakeholders;
3. categorize power/interest;
4. produce a communication matrix.

**Deliverable:** one page maximum.

## TP 2 — Build a Capability Map

Create a map of 15 to 30 business capabilities.

For five capabilities, evaluate:

- importance;
- maturity;
- pain;
- risk;
- desired investment.

Do not include application names in capability names.

## TP 3 — Application Baseline

Produce:

- application catalog;
- owner;
- criticality;
- technologies;
- integrations;
- lifecycle.

Identify redundancies and end-of-life technologies.

## TP 4 — Architecture Vision

In two pages:

- problem;
- expected value;
- scope;
- principles;
- simplified target;
- risks;
- success criteria.

## TP 5 — Gap Analysis

Compare baseline and target across:

- business;
- data;
- applications;
- technology.

Each gap must become either:

- a work package;
- a requirement;
- an explicit decision not to address.

## TP 6 — Roadmap by Plateaus

Produce three plateaus:

```text
Baseline → Plateau 1 → Plateau 2 → Target
```

Each plateau must be actionable and deliver its own value.

## TP 7 — Architecture Decision Record

Write an ADR for a strategic choice:

- context;
- options;
- decision;
- consequences;
- review date.

Link the ADR to a principle and a requirement.

## TP 8 — Exception

Simulate a project that cannot comply with a standard.

Create an exception with:

- risk;
- owner;
- mitigation;
- expiration;
- plan to return to compliance.

## TP 9 — TOGAF + Agile

Build a working model where:

- strategic decisions are made quarterly;
- product teams deliver every two weeks;
- feedback flows into the Architecture Landscape;
- only decisions with significant impact go to the Architecture Board.

## TP 10 — ArchiMate Model

Represent:

- a capability;
- a process;
- an application;
- a technology service;
- essential relationships.

Then recreate a view of the same system in C4 and explain what each notation communicates better.

## TP 11 — Architecture Review

From an existing solution, produce a compliance checklist:

- security;
- data;
- resilience;
- observability;
- standards;
- costs;
- reversibility.

Do not simply note "compliant/non-compliant": indicate the evidence.

## TP 12 — AI Service Architecture

Design the enterprise architecture of a service using LLMs:

- capabilities;
- data;
- model/provider;
- security;
- costs;
- observability;
- sovereignty requirements;
- fallback;
- roadmap.

The deliverable must not reduce to a technical diagram.

---

# Final Project — Transform an Enterprise Domain

## Topic

Choose a real or realistic domain:

- university;
- SaaS SME;
- municipality;
- industry;
- fictional healthcare;
- e-commerce.

## Deliverables

### 1. Architecture Vision

Maximum 5 pages:

- context;
- drivers;
- stakeholders;
- scope;
- value;
- constraints;
- risks.

### 2. Baseline

At minimum:

- capability map;
- applications;
- main data;
- simplified technology architecture.

### 3. Target

Present:

- principles;
- capabilities to strengthen;
- target business/data/application/technology;
- non-functional requirements.

### 4. Gap Analysis

Each gap must be justified.

### 5. Roadmap

Include:

- work packages;
- dependencies;
- milestones;
- value;
- risks;
- exit criteria.

### 6. Governance

Define:

- Architecture Board;
- decision threshold;
- review;
- exception;
- repository updates.

### 7. Oral Presentation

20 minutes:

- 5 min problem;
- 7 min target;
- 5 min roadmap;
- 3 min risks and trade-offs.

Evaluation prioritizes **reasoning and consistency** over the quantity of diagrams.

---

# Practical TOGAF Checklist

## Before Starting

- [ ] The business problem is formulated.
- [ ] A sponsor exists.
- [ ] The scope is explicit.
- [ ] Stakeholders are identified.
- [ ] The level of detail is chosen.
- [ ] The ADM tailoring is documented.

## During Design

- [ ] Baseline and target are distinguished.
- [ ] Requirements are traceable.
- [ ] The four domains are consistent.
- [ ] Gaps are explicit.
- [ ] Important decisions include their rationale.
- [ ] Risks and assumptions are visible.

## For the Roadmap

- [ ] Each work package addresses a gap.
- [ ] Dependencies are known.
- [ ] Intermediate milestones are usable.
- [ ] Benefits are measurable.
- [ ] Transition costs are considered.

## For Governance

- [ ] Decision-makers are known.
- [ ] Standards are versioned.
- [ ] Exceptions expire.
- [ ] Compliance evidence exists.
- [ ] The repository is maintained.
- [ ] Field feedback modifies the architecture when necessary.

## Anti-patterns

- [ ] We do not perform all phases "because TOGAF says so."
- [ ] We do not produce an artifact without an identified reader.
- [ ] We do not decide on a product before clarifying the logical need.
- [ ] We do not confuse target architecture with a list of technologies.
- [ ] We do not centralize all small decisions.
- [ ] We do not consider certification as proof of experience.

---

# Glossary

| Term | Meaning in this course |
|---|---|
| ADM | Architecture Development Method |
| ABB | Architecture Building Block |
| SBB | Solution Building Block |
| Baseline | current state relevant for transformation |
| Target | future state to be achieved |
| Gap | significant difference between baseline and target |
| Plateau | usable intermediate state of the transformation |
| Work Package | coherent set of work producing part of the change |
| Capability | durable ability of the organization to achieve something |
| Value Stream | major steps through which a stakeholder receives value |
| Architecture Landscape | governed view of the architecture portfolio |
| Architecture Repository | organized set of architecture knowledge and artifacts |
| Architecture Board | governance body or mechanism for architecture decisions |
| Tailoring | adaptation of the framework/method to the context |
| View | representation addressing stakeholders' concerns |
| Viewpoint | conventions for constructing a view |
| Architecture Principle | enduring rule guiding decisions |
| Architecture Contract | governed agreement between architecture and implementation |

---

# Official References and Resources

> This course is an **original pedagogical synthesis**. It does not reproduce the text of the TOGAF Standard. The standard and ArchiMate are protected publications of The Open Group, and their use/documentation is subject to the corresponding licenses.

## The Open Group

- TOGAF Standard: <https://publications.opengroup.org/standards/togaf>
- TOGAF Overview: <https://www.opengroup.org/togaf>
- Certification Portfolio: <https://www.opengroup.org/certifications/togaf-certification-portfolio>
- Certification FAQs: <https://www.opengroup.org/certifications/faqs>
- ArchiMate: <https://www.opengroup.org/archimate-forum/archimate-overview>

## Additional References

- `[[Architecture des logiciels]]`
- `[[Design patterns]]`
- `[[Docker]]`
- `[[HTTP]]`
- `[[OAuth OpenID]]`
- `[[Règlement Général sur la Protection des Données (RGPD)]]`
- `[[Sécurité avancée sous Linux]]`

# Proposed Assessment

A balanced assessment can combine:

| Component | Weight |
|---|---:|
| Concept quiz / ADM | 20% |
| Labs and artifacts | 25% |
| Case study | 25% |
| Final project + oral | 30% |

We particularly evaluate:

- consistency of reasoning;
- adaptation of TOGAF to the context;
- quality of traceability;
- relevance of trade-offs;
- ability to communicate to multiple audiences.
