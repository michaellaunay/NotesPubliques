---
titre: UML Modeling Project
aliases:
- Projet de modélisation UML en master
- Du cahier des charges à la modélisation
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- conception
- modelisation
- uml
- cahier-des-charges
- glossaire
- scenarios
- diagrammes
- projet-etudiant
- evaluation
resume: 'Guide for the UML Modeling Project of the CLA UE (Lille Computer Science Master''s, Cédric Dumoulin): what is expected at each iteration, how to organize the repository according to the Guided Project framework, and the path from the requirements specification to the diagrams (glossary, use cases, scenarios, DSS, QQOQCP and CRUD, classes, states, activities, screens), illustrated on Kunereti.'
niveau: avance
prerequis:
- '[[Projet Encadré]]'
- '[[Architecture des logiciels]]'
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
date_creation: 2026-11-24
date_modification: 2026-11-27
schema_version: 1
uid: 01M86KGYHJKEXZM9QWT7Z2BVSV
publication:
- notes-publiques
metadata_verifiees: false
uid_source: 01M86KGYHJZ74QT3EVBCG43VAD
empreinte_source: 1dc2965beab36f7d128197ba94a1c8e0
---
# Purpose of the Note

This note is for master's students in computer science who have a **UML modeling project** to submit. It answers two questions:

1. What is expected, and in what format?
2. How do you go from a requirements specification to a model, without a blank page and without decorative diagrams?

The goal of the project is the one set by Cédric Dumoulin in the course **CLA, Advanced Software Design** (master's program in Computer Science at the University of Lille, Software Engineering track), for the "software design" section: moving from the expression of requirements to the software design, producing UML diagrams. The format of the documents is that described in the [[Projet Encadré]] (chapter 5 of his annexes): a Git repository, Markdown files, and a `Conception` directory with a fixed structure.

Each step is illustrated on **Kunereti**, a serverless collective deliberation project whose analysis is included in this vault ([[KR Analyse]]).

> [!warning] Kunereti is the example, not the subject
> Your subject is the one given by the course (in 2026: queue management). Kunereti is used to demonstrate the process on a case large enough for difficulties to emerge. Do not copy its actors or classes: they do not match your requirements specification.

> [!note] What is real and what is reconstructed
> The actors, glossary, use cases, and scenarios of Kunereti mentioned here exist ([[KR Glossaire métier]], files `KR Scénario`). The system sequence diagram, detailed sequence diagram, class diagrams, state diagrams, activity diagrams, and the mockup were created for this note based on these files. They have not been reviewed and are not part of Kunereti's analysis.

# What Is Expected

## The Framework

| Element | What the EU asks for                                                                                                                                                                                                                                      |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Subject | A short description, written by the client, and intentionally incomplete. It is up to you to identify the missing features and describe them.                                                                                           |
| Team    | This year, the work is individual; there is no team formation.                                                                                                                                                                                           |
| Repository | A Git repository **per student**, named `CLA_2026_prenom_nom`, as your existing projects already have different names, you can create a new repository and set up a git remote on the university's GitLab. The TD instructor is added as a developer. |
| Format  | Markdown.                                                                                                                                                                                                                                                |
| Commits | Mandatory at the end of each TD session, after completing the design journal. Recommended as often as possible.                                                                                                                                      |
| Journal | A design journal per student, one entry per workday.                                                                                                                                                                                   |
| Submission | In iterations, one per TP session. Each iteration includes the previous ones. Final submission on December 18, 2026.                                                                                                                                  |

## The content, iteration by iteration

| Iteration | Required Content                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1 (TP 3)  | Documents explaining what the application should do: project description, additional concrete scenarios, and optionally *user stories* (e.g., "As a *role*, I can…"). Actors. Discovered use cases, their diagrams, and for each, the document or concrete scenario that led to their identification. Domain classes, each with a description, and their diagrams: some properties, associations, and inheritance, **without technical classes**. A business glossary. |
| 2 (TP 4)  | Textual descriptions of scenarios. *User stories*.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 3 (TP 5)  | System sequence diagrams (SSD) for a few scenarios if you do everything manually, or for all scenarios if you use AI. Detailed sequence diagrams derived from these SSDs.                                                                                                                                                                                                                                                                                                                                  |
| 4         | Screens and wireframes for a few scenarios or all if you use AI.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

Three words recur: **few**, **why**, **domain**.

- **Exhaustiveness**: if you do everything manually without AI, a few well-chosen scenarios (at least 4) completed in full are sufficient; however, if you use AI, you must complete everything.
- *Why*: each use case must be linked to a document or scenario. An element of the model with no justification is an invention.
- *Domain*: at iteration 1, classes are business-related. Neither `Controleur`, `BaseDeDonnees`, nor `Manager`.

## Evaluation

The EU maintains continuous full control, with three grades: the software engineering project (CCgl), the model engineering project (CCidm), and the final presentation (PF). The project grade is weighted by a tutor grade, based on **attendance and submissions in the Git repository**. Two formulas are applied: one combines all three grades (0.3 CCgl + 0.2 CCidm + 0.5 PF), while the other considers only the final assignment.

Two practical consequences.

- The repository is part of the evaluation. A history reduced to a single commit the day before submission shows no iterations.
- The final assignment is done on paper, without a computer. What you have had an tool do without understanding it will not help you.

# The formalism: organizing the repository

The [[Projet Encadré]] proposes a directory structure. It is suitable as-is for the CLA project.

```text
CLA_2026_prenom_nom_grp/
├── README.md                     titre, objectif, auteurs, version, liens
├── Journal de conception.md      une entrée par jour de travail
├── Gestion du temps/             notes quotidiennes
├── Notes/                        ce qui ne tient pas en cinq phrases dans le journal
├── TD/                           vos exercices (facultatif)
└── Conception/
    ├── _Conception.md            index des documents du répertoire
    ├── Analyse du cahier des charges.md
    ├── Glossaire métier.md
    ├── Glossaire technique.md
    ├── Exigences techniques.md
    ├── Scénarios/                _Scénarios.md, puis un fichier par scénario
    ├── Diagrammes de classes/    un diagramme par scénario, un diagramme global
    ├── Diagrammes d'états transitions/
    ├── Activités/
    └── Interface graphique/      un fichier par écran
```

Each directory begins with an index file prefixed by an underscore (`_Scénarios.md`), which lists and links to the others.

Correspondence between the two frameworks:

| Requested by the EU | Where to place it |
| --- | --- |
| Project description, questions asked | `Analyse du cahier des charges.md`, `Journal de conception.md` |
| Concrete scenarios, *user stories* | `Scénarios/` |
| Actors, use cases, use case diagrams | `Scénarios/_Scénarios.md` |
| Business glossary | `Glossaire métier.md` |
| Domain classes | `Diagrammes de classes/` (domain diagram) |
| Textual description of scenarios, DSS, detailed sequences | The scenario file, in `Scénarios/` |
| Screens and mockups | `Interface graphique/` |

The formalism also includes a technical glossary, technical requirements, state diagrams, and activity diagrams. The EU submission page does not mention them. They become relevant when an object has a lifecycle or a process links multiple scenarios: we will see examples of each.

**Drawing tool.** The course presents Papyrus, a UML modeller. The formalism accepts PlantUML, Mermaid, or D2, which are written in Markdown and versioned line by line (see [[PlantUML pour Obsidian]] and [[Mermaid pour Obsidian]]). The two complement each other: a textual tool draws, a modeller checks model consistency. If you use Papyrus, export the image and insert it into the Markdown file of the scenario. In this note, diagrams are in Mermaid when it can produce them, in PlantUML otherwise (use cases, activities, mockups).

# From the requirements specification to modeling

The path consists of eleven steps. None is done once and for all: step 8 refers to the glossary, step 9 refers to the scenarios. This is the meaning of the word *iteration*.

```mermaid
flowchart TD
    E1[1. Lire et questionner] --> E2[2. Marquer le cahier des charges]
    E2 --> E3[3. Glossaires]
    E3 --> E4[4. Acteurs et cas d'utilisation]
    E4 --> E5[5. Scénarios concrets]
    E5 --> E6[6. Classes du domaine]
    E5 --> E7[7. Séquence système]
    E7 --> E8[8. QQOQCP, CRUD, séquence détaillée, classes du scénario]
    E6 --> E8
    E8 --> E9[9. Classes global, états, activités]
    E9 --> E10[10. Écrans]
    E10 --> E11[11. Cohérence]
    E8 -. termes nouveaux .-> E3
    E9 -. scénarios manquants .-> E5
    E11 -. écarts .-> E3
```

## 1. Read, question, keep the journal

**To do.** Read the subject while looking for what it does not say. For the EU subject, the starter questions are provided: how does an agent authenticate? who configures the system, and how? Each question goes into the design journal, along with the considered solutions and the one chosen.

**On Kunereti.** The requirements specification fits into two notes ([[présentation_kunereti]] and [[kunereti]]). A journal entry, in the format required by the EU:

````markdown
# Vendredi 13/11/2026
- Travail en équipe avec : [membres présents]
- Lecture des deux notes du projet Kunereti
- Identification des acteurs (humains, agents d'IA, systèmes)
- Écriture du scénario « Voter les amendements au jugement majoritaire »
- Question : un votant peut remplacer son bulletin, « seul le dernier
  compte ». Sans serveur, donc sans horloge commune, qui dit lequel
  est le dernier ?
  - solution 1 : la date portée par le bulletin
    - rejetée : c'est le votant qui l'écrit
  - solution 2 (retenue provisoirement) : l'ordre des dépôts dans
    l'historique du dépôt du groupe
    - à vérifier : que se passe-t-il si deux copies divergent ?
- Question : qui déclenche l'ouverture des votes à l'échéance ?
  - non résolue, à poser au commanditaire
````

**Expected.** Date-stamped questions, discarded solutions with their reasons. A journal containing only "draw the class diagram" does not show design.

## 2. Mark up the requirements specification

**To do.** Copy the subject text into `Analyse du cahier des charges.md` and mark each relevant word according to its nature. The [[Projet Encadré]] defines four tags:

| Tag | Nature | What the word often becomes |
| --- | --- | --- |
| `<span class="concept">` | Concept: a word with meaning for the project | A class, an actor |
| `<span class="name">` | Proper name: identifier for a thing or person | An instance, a value |
| `<span class="action">` | Action: state transformation | A use case, an operation |
| `<span class="property">` | Property: quality, duration, quantity | An attribute, a constraint, a requirement |

**On Kunereti.** The project summary, marked:

> Redo <span class="name">KuneAgi</span> <span class="property">without a central server</span>. The <span class="concept">members</span> of a <span class="concept">community</span> <span class="action">publish</span> <span class="concept">contributions</span>, including <span class="concept">AI agents</span> that <span class="action">extract</span> <span class="concept">ideas</span>; <span class="property">small</span> <span class="concept">workgroups</span> <span class="action">co-write</span> <span class="concept">proposals</span> through <span class="concept">iterations</span>, <span class="action">amend</span> them, and <span class="action">vote</span> using <span class="concept">majority judgment</span>; all members <span class="action">support</span> or <span class="action">reject</span> what is published. Everything is a <span class="concept">file</span> <span class="name">Markdown</span> <span class="property">signed</span>, in <span class="concept">repositories</span> <span class="name">Git</span> that each person <span class="action">copies</span>.

Follow the marked text with a summary table, as colors only display if the stylesheet is installed:

| Concepts | Actions | Properties | Proper Names |
| --- | --- | --- | --- |
| member, community, contribution, AI agent, idea, workgroup, proposal, iteration, majority judgment, file, repository | publish, extract, co-write, amend, vote, support, reject, copy | without a central server, small, signed | KuneAgi, Markdown, Git |

**What the markup provides.** Three lines yield eleven glossary candidates, eight use case candidates, and one technical requirement ("without a central server") that will influence everything else. "Small" raises a question: how small? The answer (up to twelve participants) is a model data point.

**Expected.** The full marked text of the subject. A marked word that does not reappear later is either unnecessary or forgotten.

## 3. Glossaries

**To do.** Write `Glossaire métier.md`: a term, a one- or two-sentence definition in the client's words. One word, one meaning. Then start `Glossaire technique.md`, which will be filled in steps 6 to 9: class names, actor roles, data types.

**On Kunereti.** Some entries from [[KR Glossaire métier]]:

- **Ballot**: the definition of a vote: the question, candidates, the fixed list of voters, dates, quorum, method.
- **Vote**: a member's vote: a signed file, one per voter.
- **Rating**: the assessment a voter assigns to a candidate in a majority judgment vote. There are seven. The term is reserved for this meaning.
- **Amendment**: one or more correlated modifications, grouped under a single intent and justified by the author.

The business glossary will provide class names. The rule of [[Projet Encadré]] (§5.5) is strict: a term defined in the glossary must be used verbatim in the model. "Workgroup" becomes `GroupeDeTravail`, not `Team` or `GroupManager`.

**Expected.** Definitions that resolve disputed cases. "Ballot: a vote" resolves nothing; the above definition specifies what a ballot contains, hence what the class will hold.

## 4. Actors and use cases

**To do.** List the actors: everything outside the system that interacts with it, human or not. Then list the use cases: what an actor comes to do, phrased as an infinitive verb from their perspective. Note for each use case what led to its identification.

This step forces you to **draw the boundary of the system**. On Kunereti, the analysis distinguishes the application, the verifier (a script checker hosted elsewhere), and the forge that hosts the repositories. Here, the system is the combination of application and repositories; the verifier and forge are secondary actors. Another choice is defensible: the important thing is to document it.

**On Kunereti.** Seventeen actors in [[KR Analyse]], grouped below, and six use cases.

```plantuml
@startuml
left to right direction
actor Candidat
actor Membre
actor Participant
actor Observateur
actor "Élu" as Elu
actor "Agent d'IA" as Agent
actor "Vérificateur" as Verificateur
Participant --|> Membre

rectangle Kunereti {
  usecase "Faire vivre la communauté" as CU1
  usecase "Recueillir les contributions\net tenir les idées" as CU2
  usecase "Co-écrire une proposition\nen groupe de travail" as CU3
  usecase "Discuter" as CU4
  usecase "Soutenir et décider" as CU5
  usecase "Garantir la confiance\nsans serveur" as CU6
}

Candidat -- CU1
Membre -- CU1
Membre -- CU2
Membre -- CU4
Membre -- CU5
Membre -- CU6
Participant -- CU3
Elu -- CU1
Elu -- CU5
Observateur -- CU3
Observateur -- CU6
CU2 -- Agent
CU4 -- Agent
CU6 -- Verificateur
@enduml
```

The EU-mandated traceability is summarized in a table:

| Use case | Identified from |
| --- | --- |
| Co-write a proposal in a working group | "Small working groups co-write proposals through iterations, amend and vote on them" (project summary); scenarios 14 to 23 |
| Ensure trust without a server | Requirement "no central server"; error scenarios 33, 34, and 36 |

**Expected.** Use cases that represent actor goals. "Manage ballots" or "Log in" are not: no one opens the application to log in. An actor without use cases, or vice versa, is an anomaly to explain.

## 5. Concrete scenarios

**To do.** For each selected use case, write concrete scenarios: a story with named characters and values. Start with the nominal scenario, then add error scenarios. Sort them by importance. One file per scenario, following the structure: summary, actors involved, prerequisites, numbered steps, sequence diagram.

**On Kunereti.** Fifty-one scenarios. The one that serves as the thread for the rest: [[KR Scénario 19 Voter les amendements au jugement majoritaire]].

> **Summary.** The iteration has expired. Amendments affecting the same passages are grouped into a single ballot and voted against each other and against the original text. Bob assigns one of seven ratings to each version. His ballot is a signed file.
>
> **Prerequisites.** The iteration deadline has passed. Amendments are submitted. Bob is a participant in the group when the ballot opens.
>
> **Steps.** (excerpt) 4. Bob opens the first ballot: the application shows competing versions, along with the intent and justification for each amendment. 5. He assigns a rating to each version, including the original text. 6. He confirms. The application creates his ballot, signs it, and deposits it. 7. The verifier checks that Bob is part of the electorate and that the ballot is open. 8. Bob can modify his ballot until closure; only the latest version counts.

The same in *user story*: "As a participant, I can assign a rating to each version of a passage, so that the group retains the one it deems best."

**Expected.** Steps where it is always clear **who** is acting. A passive-voice sentence ("the transition is triggered") hides a missing actor. Verifiable prerequisites. At least one error scenario per important use case.

## 6. Domain classes

**To do.** Take the concepts from the glossary and link them: named associations, cardinalities, a few attributes. No operations at this stage, no technical classes. Each class is accompanied by its description, which is the glossary entry.

**On Kunereti.** The domain around voting:

```mermaid
classDiagram
    direction LR
    class Membre {
        pseudonyme
    }
    class GroupeDeTravail
    class Proposition
    class Section {
        empreinte
    }
    class Iteration {
        dateEcheance
    }
    class Amendement {
        intention
        justification
    }
    class Scrutin {
        question
        dateCloture
        quorum
    }
    class Bulletin
    GroupeDeTravail "0..5" -- "1..12" Membre : a pour participants
    GroupeDeTravail "1" -- "1" Proposition : co-écrit
    Proposition "1" *-- "1..*" Section : est découpée en
    GroupeDeTravail "1" -- "1..*" Iteration : travaille par
    Amendement "0..*" --> "1..*" Section : vise
    Membre "1" -- "0..*" Amendement : est auteur de
    Iteration "1" -- "0..*" Scrutin : se termine par
    Scrutin "1" -- "0..*" Bulletin : reçoit
    Membre "1" -- "0..*" Bulletin : dépose
```

Cardinalities come from the glossary: "up to twelve by default," "a member participates in up to five groups," "a group, a proposal."

**Expected.** Every association has a name and two cardinalities. Every cardinality is justified by a subject statement or a journal decision. `Participant` is not a class here: it is the role played by a member in the association with a group. Confusing a role and a class is the most common error at this stage.

## 7. System Sequence Diagram

**To do.** For each selected scenario, draw the exchanges between actors and the system viewed as a **black box**: a single lifeline for the system. Each incoming message is a **system operation**, which will need to be implemented.

**On Kunereti.** Scenario 19:

```mermaid
sequenceDiagram
    actor Bob as Bob (participant)
    participant K as Kunereti
    K-->>Bob: notification « 2 scrutins à voter »
    Bob->>K: consulterScrutin(scrutin)
    K-->>Bob: versions concurrentes, intentions, justifications
    loop pour chaque version, texte d'origine compris
        Bob->>K: attribuerMention(version, mention)
    end
    Bob->>K: validerBulletin()
    K-->>Bob: bulletin signé et déposé
    opt avant la clôture
        Bob->>K: remplacerBulletin()
    end
```

Three system operations, plus a fourth optional one. The diagram in the original sheet already shows the application, the group repository, and the verifier as separate lifelines: this is a diagram of a different nature, halfway between the next step. For the project, do both, in order.

**Expected.** A single lifeline for the system. Messages named by verbs, with their parameters. No internal objects: if `BaseDeDonnees` appears in a SSD, it is no longer a system sequence diagram.

## 8. Opening the Box: QQOQCP, CRUD, Detailed Sequence, Scenario Classes

This is the heart of the project. The [[Projet Encadré]] refers to this step as **refinement**: replace the black box with the objects that implement each system operation, alternating between the detailed sequence diagram and the class diagram until they stabilize. Two grids help identify the objects.

**The QQOQCP** interrogates a scenario: Who, What, Where, When, How, How Much, Why. Each answer points to an object or data.

| Question | Answer (step) | Object | Data |
| --- | --- | --- | --- |
| Who has the right to vote? | Those on the fixed list at opening (2, 7) | Scrutin | List of voters |
| What is being voted on? | Each competing amendment and the original text (2) | Scrutin, amendment, section | List of candidates; intention, justification |
| What does the vote produce? | A signed ballot, one per voter (6) | Bulletin | A mention per candidate, signature |
| When does it close? | At closure, dated (2, 8) | Scrutin | Closure date |

**The CRUD matrix** then cross-references objects and scenarios: who creates (C), reads (R), modifies (U), deletes (D) what.

| Object | 18 Amend | 19 Vote | 20 Count |
| --- | --- | --- | --- |
| Amendment | C | R U | U |
| Section | R | R | U |
| Scrutin | | C | U |
| Bulletin | | C | R |

An object never created or never read indicates a missing scenario. The complete grid and extended matrix are in [[MU26 07 QQOQCP et CRUD]].

**The detailed sequence diagram.** The system becomes a white box:

```mermaid
sequenceDiagram
    actor Bob as Bob (participant)
    participant A as :Application
    participant S as :Scrutin
    participant B as :Bulletin
    participant V as :Verificateur
    Bob->>A: consulterScrutin(scrutin)
    A->>S: versionsCandidates()
    S-->>A: versions
    A-->>Bob: versions, intentions, justifications
    loop pour chaque version
        Bob->>A: attribuerMention(version, mention)
    end
    Bob->>A: validerBulletin()
    A->>B: creer(scrutin, appreciations)
    A->>B: signer(cle)
    A->>S: deposer(bulletin)
    S->>V: controler(bulletin)
    V->>S: estOuvert()
    V->>S: estVotant(auteur)
    V-->>S: bulletin légal
    S-->>A: bulletin enregistré
    A-->>Bob: confirmation
```

**The scenario class diagram.** It contains only what this scenario requires: each message received by an object becomes an operation of its class, each data item from the QQOQCP grid becomes an attribute.

```mermaid
classDiagram
    class Scrutin {
        question
        dateCloture
        quorum
        methode
        versionsCandidates()
        estOuvert()
        estVotant(membre)
        deposer(bulletin)
    }
    class Bulletin {
        signature
        creer(scrutin, appreciations)
        signer(cle)
    }
    class Appreciation {
        mention : Mention
    }
    class Mention {
        <<enumeration>>
        Excellent
        TresBien
        Bien
        AssezBien
        Passable
        Insuffisant
        ARejeter
    }
    class VersionCandidate {
        <<abstract>>
    }
    class Amendement {
        intention
        justification
    }
    class TexteDOrigine
    class Membre {
        pseudonyme
    }
    Scrutin "1" -- "2..*" VersionCandidate : met en concurrence
    Scrutin "0..*" -- "1..12" Membre : a pour votants
    Scrutin "1" -- "0..*" Bulletin : reçoit
    Membre "1" -- "0..*" Bulletin : dépose
    Bulletin "1" *-- "2..*" Appreciation : porte
    Appreciation "0..*" --> "1" VersionCandidate : juge
    VersionCandidate <|-- Amendement
    VersionCandidate <|-- TexteDOrigine
```

**What opening the box has revealed.** It is this paragraph, more than the diagram, that shows you have designed it.

- **"Candidate" has two meanings.** The glossary reserves the term for the person applying for admission. Scenarios also use it for what a vote distinguishes. A class cannot bear both: it is called `VersionCandidate` here, and the question returns to the glossary.
- **The link between a ballot and a version carries data**, the mention. Therefore, a class is needed for this link, `Appreciation`, which the glossary does not know: an entry to propose.
- **The original text is a candidate like any other.** Hence the abstraction `VersionCandidate`, and the cardinality `2..*`: a vote opposes at least one amendment to the original text.
- **"Only the last ballot counts"** assumes an order among ballots from the same voter, hence a missing attribute. The question is in the journal (step 1).
- **Is the verifier in the system?** The detailed diagram shows it as an internal object, whereas step 4 presented it as an actor. The two diagrams are inconsistent: a choice must be made, and one of them corrected.

The last point is intentionally left visible. A discovered and named inconsistency is better than a smooth model.

**Expected.** A detailed sequence diagram by DSS, a class diagram by scenario, and a list of what the transition from one to the other changed: terms added to the glossary, open questions, scenarios to write.

## 9. Global class diagram, states, and activities

**The global class diagram** brings together the scenario-based diagrams. This is not a simple addition: two scenarios naming the same thing differently, or assigning two cardinalities to the same association, reveal a disagreement to resolve. It is stored in `Diagrammes de classes/` alongside the scenario-based diagrams, which remain.

**A state diagram** is justified for any object whose behavior depends on its past. On Kunereti, the amendment, according to the design note [[kunereti]] and scenarios 18 to 20:

```mermaid
stateDiagram-v2
    [*] --> submitted : l'auteur signe et soumet
    submitted --> submitted : l'auteur modifie, avant l'échéance
    submitted --> withdrawn : l'auteur retire
    submitted --> to_vote : échéance de l'itération
    to_vote --> accepted : scrutin dépouillé et co-signé, amendement retenu
    to_vote --> rejected : une autre version est retenue
    accepted --> merged : l'autorité fusionne
    accepted --> submitted : le texte de départ a changé
    merged --> [*]
    rejected --> [*]
    withdrawn --> [*]
```

What the diagram reveals: if the quorum is not met, the vote is ineffective and the original text is preserved, but **no scenario specifies what happens to the amendments**. They are neither accepted nor rejected. Another note: states bear English names inherited from the original software, within a French model. The naming guide must either accept this or correct it.

**An activity diagram** describes a process spanning multiple scenarios. Here, the end of an iteration (scenarios 18 to 20):

```plantuml
@startuml
start
:Soumettre les amendements;
:Constater l'échéance de l'itération;
:Regrouper les amendements concurrents;
:Ouvrir un scrutin par groupe d'amendements;
:Déposer les bulletins;
:Signer la clôture;
if (Quorum atteint ?) then (oui)
  :Dépouiller;
  :Rejouer le dépouillement et co-signer;
  if (Un amendement est retenu ?) then (oui)
    :Fusionner l'amendement retenu;
    :Afficher la nouvelle version;
  else (non)
    :Conserver le texte d'origine;
  endif
else (non)
  :Conserver le texte d'origine;
endif
stop
@enduml
```

**Expected.** A state diagram has transitions labeled by an event, and no non-final state without an outgoing transition. An activity diagram has guards on every branch. In both cases, write below the diagram what it revealed.

## 10. The screens

**To do.** For some scenarios, draw the screens in `Interface graphique/`, one file per screen, and link each screen element to a scenario step and a system operation. The formalism proposes PlantUML's Salt diagrams; a hand-drawn sketch or an Excalidraw drawing also suffices (see [[MU26 08 Sketchs]]).

**On Kunereti.** The voting screen, according to the project's sketch 11:

```plantuml
@startsalt
{+
  { <b>Vote - section 2</b> | 2 / 4 }
  Quel jour pour la question ?
  ==
  {#
    Version | Mention
    Texte d'origine : « lundi » | ^Bien^
    Amendement A : « mardi » | ^Très bien^
    Amendement de Castor-7 : « au choix » | ^Assez bien^
  }
  { [Lire les justifications] | [Signer et voter] }
}
@endsalt
```

| Screen element | Scenario step 19 | System operation |
| --- | --- | --- |
| List of versions | 4 | `consulterScrutin` |
| Dropdown list of mentions | 5 | `attribuerMention` |
| "Sign and vote" button | 6 | `validerBulletin` |

**Expected.** No button without an operation, no operation without a way to trigger it. A screen displaying data missing from the class diagram indicates a forgotten attribute.

## 11. Verify consistency

**To do.** Before each submission, cross-reference the documents.

- **Glossary and scenarios.** Does each term in the glossary appear in a scenario? Does a word repeat across multiple scenarios without being defined? A tracking table shows this; on Kunereti, five terms were added and one was duplicated ([[MU26 06 Tableau de suivi glossaire-scénarios]]).
- **Glossary and classes.** Does each domain class have an entry under the same name?
- **Scenarios and diagrams.** Does each message in a DSS correspond to a step? Does each operation of a class appear in a sequence diagram?
- **Naming conventions.** The [[Projet Encadré]] (§5.5) sets the conventions: classes in `PascalCase`, attributes and operations in `camelCase`, operations named with a verb, associations named, a single language, no obscure abbreviations or `Manager`.

**Expected.** The list of discrepancies found and what you did about them, including "nothing, because…".

# Use of AI

The [[Projet Encadré]] recommends using artificial intelligence provided it is documented and traceable. The UE CLA page does not set any rule: ask your TD supervisor.

If you use it, three principles detailed in [[MU26 00 Développer avec Claude Code et Codex]]:

- A language model produces a syntactically correct diagram much more easily than a correct diagram: verify the semantics, cardinality by cardinality;
- Ask it questions and fill-in-the-blank grids (QQOQCP, CRUD), forbidding it to complete what the subject does not state;
- Record in the journal what you asked and what you kept or rejected.

The final assignment is done without a computer.

# Before submission

- [ ] The repository has the requested name and the TD supervisor has access.
- [ ] The journal has an entry per workday, with questions and rejected solutions.
- [ ] Each TD session ends with a commit.
- [ ] The `README.md` and index files lead to all documents.
- [ ] The business glossary is up to date with the class diagrams.
- [ ] Each use case refers to the document or scenario that justifies it.
- [ ] Domain classes are described, without technical classes.
- [ ] Each retained scenario has its textual description, DSS, detailed sequence diagram, and class diagram.
- [ ] Each association has a name and two cardinalities.
- [ ] Below each diagram, a sentence states what it shows or what it revealed.
- [ ] Screens refer to steps and operations.
- [ ] The submitted iteration includes previous ones.

# References

- UE CLA, Advanced Software Design, master's in Computer Science, University of Lille, coordinator Cédric Dumoulin: [UE presentation](https://www.fil.univ-lille.fr/portail/index.php?dipl=MInfo&sem=GL&ue=CLA&label=Pr%C3%A9sentation).
- Cédric Dumoulin, [Project deliverable content](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/projetContenuGL.html), [GIT repository](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/creationDepotGIT.html), [example of design journal](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/journalDeConception(exemple).html), [2026 subject: queue management](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/projetGestionFileAttente.html). Accessed November 24, 2026.
- [[Projet Encadré]]: repository formalism and naming conventions.
- [[Architecture des logiciels]], [[Agile Unified Process (AUP)]].
- Example: [[KR Analyse]], [[KR Glossaire métier]], [[kunereti]], [[présentation_kunereti]].
- Tool-based approach: [[MU26 03 Élicitation]], [[MU26 04 Glossaire métier]], [[MU26 05 Scénarios]], [[MU26 06 Tableau de suivi glossaire-scénarios]], [[MU26 07 QQOQCP et CRUD]], [[MU26 08 Sketchs]].
