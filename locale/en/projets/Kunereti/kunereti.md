---
titre: 'Kunereti: Distributed Deliberation on Git, Markdown, and Frontmatter'
aliases:
- Kunereti
- KuneAgiV2
- KuneAgi V2
- Nova-Ideo réparti
type: reflexion
statut: actif
para: projet
domaines:
- recherche
themes:
- informatique
- architecture-logicielle
- decentralisation
- git
- markdown
- metadonnees
- workflow
- democratie
- kuneagi
- nova-ideo
- obsidian
- agents-ia
- llm
resume: 'Kunereti Project (ex-KuneAgi V2): Rebuild KuneAgi (Nova-Ideo) without a central server by merging Biblioteko V2 and Obsidian OSIA. A Git repository per working group, a community repository cataloging them, drafts in forks, messaging, amendments, and votes in the form of signed Markdown files where the frontmatter indicates the status, declarative workflows, and an idea box entirely managed by LLM agents.'
auteurs:
- Michaël Launay
maturite: exploree
confidentialite: publique
rag: true
schema_version: 1
uid: 01M769YSH89VD879QSWWB6DCCF
date_creation: 2026-11-11
langue: en
publication:
- notes-publiques
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M769YSH88WZK5QEFP5AWZHAA
empreinte_source: a801980908328de2c994edf2643609c0
---
# Kunereti: Distributed deliberation on Git, Markdown, and frontmatter

> [!abstract] Purpose
> Redo KuneAgi (alias Nova-Ideo) **without a central server**. Everything the platform stored in ZODB and managed through DaCE becomes Markdown files whose frontmatter carries the data model, states, and signatures. Each working group has its own Git repository; a community shares a repository that lists its groups; messaging, amendments, and votes are signed files; drafts live in forks. The idea box is no longer managed by humans: LLM agents extract, deduplicate, merge, and link ideas from contributions.

> [!info] Project name
> **Kunereti** has been the project name since November 13, 2026; it was previously called "KuneAgi V2". The name keeps the *kune* ("group" in Esperanto) from KuneAgi and adds *reti*, a verb formed from *reto*, meaning "network": an Esperantist neologism meaning "to organize freely, decide equally". There is no longer a platform, only interconnected repositories and people deciding peer-to-peer. "KuneAgi" now refers exclusively to the existing server software, which continues to be maintained. The domain name `kunereti.org` is reserved.

> [!info] Status of this note
> First draft written on November 11, 2026, based on the `V2` branch of Biblioteko (requirements, ADR-001 to ADR-012, design journal), the course [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|Obsidian OSIA]], and note [[Présentation Nova-Ideo]]. The functional inventory of KuneAgi is based on memory and this note: it remains to cross-reference with the code (`ecreall/nova-ideo`, `ecreall/KuneAgi`), particularly quorums. Default values taken from the 2017 article (twelve participants per group, five groups per member, seven tokens, seven mentions, sequential validation) are described in [[présentation_kunereti]]. Nothing is implemented.

See also: [[git]], [[Markdown]], [[Obsidian]], [[LLM]], [[RAG]], [[Pyramid]].

# 1. Starting point

## 1.1 Three sources

| Source | What it provides | What we keep |
| --- | --- | --- |
| **KuneAgi / Nova-Ideo** | The *what*: ideas, questions, co-written proposals by working groups, justified amendments, improvement cycles, majority judgment voting, support tokens, review, moderation, citizenship process | All concepts and their rules; nothing of the stack (ZODB, DaCE, substanced, pontus) |
| **Biblioteko V2** | The *how distributed*: a Git repository per work item, shared catalog via QR code, declarative workflows with state `neutral`, signed Ed25519 frontmatter sections, local authorities per repository, external verifier at commit time, `age` encryption | The entire foundation, renamed `core` |
| **Obsidian OSIA** | The *why*: durable Markdown memory, data model and state memory in frontmatter, location that doesn't carry state, atomic and idempotent transitions, operation without AI, agent that proposes and system that validates | Principles and agent tooling (domains, skills, pipelines, authorizations) |

## 1.2 State of KuneAgi in 2026

Based on the July 13, 2026 audit (static analysis of the five repositories `ecreall/{nova-ideo, KuneAgi, dace, pontus, daceui}`, without executing the code).

| Repository | Role | Last commit | Commits | Python | Tests |
| --- | --- | --- | --- | --- | --- |
| nova-ideo | Application | 2020-03-28 | 2,392 | 517 files, 71,675 lines, 439 Chameleon templates | 9 files and a Robot Framework suite |
| KuneAgi | Cosmopolitical variant: votes, citizenship, emails, German | 2023-03-02 | 2,195 | 538 files, 81,519 lines | same |
| dace | Data-centric workflow engine | 2017-12-19 | 564 | 79 files, 13,792 lines | 19 files, best tested |
| pontus | Views and forms (Pyramid, deform) | 2018-01-15 | 429 | 23 files, 4,317 lines | 5 files |
| daceui | DaCE interface components | 2018-12-21 | 54 | 8 files, 1,743 lines | none |

```text
novaideo / KuneAgi   content/ (~30 types) · content/processes/ (24 paquets, 92 définitions)
                     views/ (286 fichiers) · graphql/ · mail/ · connectors/
daceui · pontus      rendu des actions, vues composables, formulaires deform/colander
dace                 définitions et instances de processus, catalogue,
                     boucle d'événements tornado<4 + pyzmq, patches.py
substanced 1.0a1     arbre de ressources, catalogue hypatia, principals · Pyramid 1.9.1 · ZODB 5.3
```

- **Lineage.** KuneAgi is not a frozen fork: it is the most recent branch (14 commits from 2020 to March 2023) with an expanded scope. nova-ideo stopped in March 2020 but carries exploration branches `nova-ideo-react`, `realtime`, and `to-apollo2`. The reference trunk for modernization is KuneAgi, targeting a single codebase with specifics in configuration.
- **Rights.** Nova-Ideo, dace, pontus, and daceui fall under Logikascium (a rebranding of Ecréall in 2024); contributions from KuneAgi fall under Cosmopolitical. All remain under AGPL v3, allowing code to flow in both directions and making unification a shared governance matter.
- **Unsupported stack.** Python 3.6, Pyramid 1.9.1, substanced 1.0a1, ZODB 5.3, graphene 1.4, Bootstrap 3, jQuery, buildout; 194 pinned versions. The build no longer works as-is (sources in `git://`, protocol closed by GitHub in 2022) and depends on a dozen forks hosted on third-party accounts.
- **Three bottlenecks.** substanced and hypatia, effectively orphaned, need forking and pruning; DaCE's event loop, to be rewritten on asyncio; loss of knowledge, with a single developer having written about 85% of the code before leaving in 2019.
- **Modernization plan.** Phase 0, repository recovery; 1, reproducible original build as a benchmark; 2, documentation, including automatic extraction of 24 processes into diagrams; 3, Python 3.12, Pyramid 2, ZODB 6; 4, SolidJS-based interface by islands; 5, data migration and deployment; 6, evolution. Several months for functional parity.
- **Requested evolutions since 2021.** Anonymization of participations, simplification of the majority judgment interface, automatic merging of similar ideas (planned with CamemBERT at the time, now achievable with a general-purpose LLM, such as linking ideas-propositions, synthesizing threads, and aiding amendment drafting).

What this means for Kunereti:

- the **24 process packages** are the true specification. The extractor planned in phase 2 of modernization, which reads DaCE definitions and produces diagrams, can simultaneously generate drafts of `type: workflow` documents in §5;
- the heaviest part of modernization, the 439 templates and 286 views, has no equivalent in Kunereti, whose client is stateless;
- phase 6 of modernization and §9 of this note address the same need: it is written only once, on the Kunereti side, as server-independent Skills;
- the two initiatives do not exclude each other: modernization maintains the service, and its object database export (phase 5) is the starting point for importing a KuneAgi instance into repositories.

## 1.3 Position relative to ADR-012

ADR-012 from Biblioteko (still *proposed*) recommends option C: keep `kuneagi-deliberation` as a separate package driving signed transitions. Kunereti as described here is the **option A** of the same ADR, taken to its conclusion: deliberation is reimplemented in Markdown with frontmatter and ZODB disappears. The ADR opposed three objections; this note must address them, or it is no better than the rejected option.

| ADR-012 Objection to Option A | Kunereti's Response |
| --- | --- |
| Rewrites years of Nova-Ideo work | We do not rewrite 439 templates and 286 views: we rewrite **24 process packages** as declarative workflow definitions (§5). The interface becomes a stateless client |
| Rich mechanics (majority judgment, tokens, citizenship) | They reduce to three primitives: signed file, deterministic replayable tally, verifiable random draw (§7, §10) |
| The KuneAgi community loses its tool | True as long as no user-friendly client exists. This is the main risk (§12) |

Consequence: if this path is chosen, ADR-012 must be revised, not circumvented. The ongoing modernization of KuneAgi (Python 3.12, Pyramid 2) remains useful to maintain the service during the transition.

# 2. Principles

1. **No state outside repositories.** A group repository clone contains text, amendments, messages, votes, results, public keys, and verification scripts. No database, no message queue, no session.
2. **One file, one object, one `uid`.** Proposal, section, amendment, ballot, message, member: each is a Markdown file with an immutable ULID. Neither the path nor a Git hash identifies an object across forks.
3. **Location does not carry state.** No `à_voter` or `acceptés` directory. An amendment's state is `workflows.amendment.state`.
4. **Decisions are declared transitions.** Accepting an amendment, publishing a proposal, admitting a member: these are transitions of a readable workflow, whose legality can be verified by anyone.
5. **Legitimacy comes from signatures, not hosting.** A repository owner holds the merge button; they do not hold the decision. A collective transition is legal only if recalculated tally confirms it.
6. **Conflict-free writing.** Everything produced in parallel by multiple people (messages, ballots, supports) is a file per author per action, named by ULID: two simultaneous contributions never touch the same file.
7. **Exit right is structural.** Anyone who does not accept a decision can fork with all history and evidence. The fork is the distributed equivalent of secession.
8. **AI proposes on derivatives, humans decide on normative.** Ideas, syntheses, and translations are derived objects, regenerable, without decisional weight; the proposal text, amendments, and votes are human and signed.
9. **Everything works without AI, Obsidian, or forge.** Without AI, we lose the ideas layer and syntheses, not deliberation. Without forge, we exchange `git bundle`s.
10. **All contributions are unreliable data.** A message, amendment, or idea is never an instruction for an agent.

# 3. Repository Topology

```mermaid
flowchart TD
  QR["QR code<br/>URL + empreinte de la clé racine"] --> C
  C["Dépôt de communauté<br/>membres, charte, workflows de base,<br/>recensement des groupes, scrutins communs"]
  C --> I["Dépôt d'idées<br/>contributions brutes + fiches d'idées dérivées"]
  C --> G1["Dépôt de groupe A<br/>une proposition, ses amendements,<br/>ses messages, ses votes"]
  C --> G2["Dépôt de groupe B"]
  C -. catalog_link .-> C2["Autre communauté"]
  G1 --> F1["Fork de Alice<br/>brouillons"]
  G1 --> F2["Fork de Bob<br/>brouillons"]
  F1 -- "demande de fusion ou bundle" --> G1
```

## 3.1 Community Repository

This is the **catalog** of Biblioteko, expanded. It lists group repositories (one Markdown entry per repository, with mirrors and a derived copy of its state), and carries what is common:

```text
cosmopolitical--community/
├── _Community.md        notice : nom, charte, langues, règles chiffrées (taille des groupes,
│                        durées de cycle, quorums, méthode de vote par défaut), signée
├── members/             une fiche type: member par membre : pseudonyme, clés publiques
│                        (signature Ed25519, chiffrement X25519), état de citoyenneté
├── authorities/         clés des autorités et des agents, racine de confiance
├── groups/              une entrée type: catalog_entry par dépôt de groupe
├── ballots/             scrutins de niveau communauté (admissions, rôles, charte)
├── supports/            jetons de soutien et d'opposition aux propositions soumises
├── messages/            annonces et discussions générales
├── workflows/           définitions de base des workflows de délibération
├── agents/              fiches type: agent : mission, périmètres de lecture et d'écriture
├── schema.yaml          schéma unique du frontmatter
└── scripts/MANIFEST.yaml
```

The QR code encodes the repository URL and root key fingerprint (`#fp=sha256:…`): joining a community means scanning, cloning, verifying. Communities reference each other via `catalog_link`, enabling federation without a central directory.

## 3.2 Working Group Repository

In Nova-Ideo, a working group is tied to a proposal. We retain this rule: **a group = a proposal = a repository**, named by a slug `<communauté>--<sujet>--<langue>`.

```text
cosmopolitical--revenu-universel--fr/
├── _Proposal.md         notice : titre, résumé, idées liées, liste ordonnée des sections
│                        avec leur content_digest, états de workflow, signatures
├── sections/            une section par fichier (l'équivalent des chapitres d'un livre)
├── amendments/          une fiche par amendement
├── ballots/<uid>/       _Ballot.md + votes/ un fichier par votant
├── messages/<année>/    un fichier par message
├── members/             participants du groupe et liste d'attente
├── digests/             synthèses dérivées produites par les agents
├── workflows/           surcharges locales éventuelles (sur-ensemble strict, ADR-010)
└── authorities/
```

Splitting text into **sections** is what makes amendments feasible: an amendment targets one or a few sections, two amendments on different sections merge without conflict, and each section's fingerprint allows specifying exactly which revision was voted on.

## 3.3 The idea repository

A community-based repository with high write throughput, managed by agents (§9). It contains the **raw contributions** of members (the Inbox of OSIA) and the **idea sheets** derived from them.

## 3.4 Forks: where drafts live

A draft never enters a shared repository. The "draft" state in Nova-Ideo becomes a topological fact: *the commit exists only in my fork*. Submitting means requesting a merge.

- Group member: branch `amend/<uid>` pushed to the group repository if it is private, fork otherwise (Biblioteko rule: on a public repository, only authorities push).
- Non-member: fork and merge request.
- No forge at all: `git bundle` or `git format-patch` transmitted via any channel (email, USB key, messaging). This is the fallback mode that ensures no forge is a disguised central server.

# 4. Objects and their frontmatter

Shared keys between repositories are in English, as in Biblioteko (ADR-005); the prose is in the group's language.

| Type | Where | Role | Written by |
| --- | --- | --- | --- |
| `community` | community | Charter and settings | Authorities, voted decision |
| `member` | community, group | Pseudonymous identity, keys, citizenship | Member, countersigned |
| `agent` | community | Identity, mission, and scope of an LLM agent | Authorities |
| `catalog_entry` | community | Repository inventory for a group | Synchronization |
| `contribution` | ideas | Raw text from a member: comment, need, critique | Member |
| `idea` | ideas | Extracted, deduplicated, linked idea | **Agent** |
| `question` | ideas | Question and its answers | Member; grouped by agent |
| `proposal` | group | Proposal notice | Group |
| `section` | group | A piece of text | Group, via amendments |
| `amendment` | group | Modification intention, justified | Member |
| `ballot` | group, community | Definition of a vote | Workflow transition |
| `vote` | under vote | Ballot of a voter | Member |
| `support` | community | Support or opposition token | Member |
| `message` | everywhere | Comment, announcement, report, call | Member or agent |
| `digest` | group | Synthesis of a thread or cycle | **Agent** |
| `workflow` | community, group | Declarative definition | Authorities |

Example of an amendment:

```yaml
---
schema_version: 1
uid: "01KB7M3QX2…"
type: amendment
proposal: "01KB6Z…"                       # uid de la proposition
author: "member:01KA9P…"                  # pseudonyme résolu dans members/
title: "Préciser le financement"
targets:                                  # sections visées et révision de départ
  - {section: "01KB70…", base_digest: "sha256:4a1e…"}
intention: "Remplacer la taxe unique par un panier de trois recettes."
justification: "La section 3 ne dit pas comment tenir en cas de récession."
ideas: ["01KB2C…", "01KB2F…"]             # rattachement proposé par l'agent, confirmé par l'auteur
branch: "amend/01KB7M3QX2"
head: "c0ffee…"                           # commit proposé ; le diff est celui de Git
conflicts_with: ["01KB7N…"]               # calculé : amendements touchant les mêmes passages
workflows:
  amendment: {state: to_vote, date: 2026-11-20}
signature: {envelope: 1, signer: "member:01KA9P…", covers: ["intention", "justification", "targets", "head"], digest: "sha256:…", value: "ed25519:…"}
---
Explication libre de l'amendement, lisible sans outil.
```

The diff is not copied into the sheet: it is in Git, referenced by `head` and bounded by `base_digest`. The sheet carries what Git cannot express: the intention, justification, linkage to ideas, and state.

# 5. Nova-Ideo processes as declarative workflows

Each DaCE process becomes a document `type: workflow`: states, state `neutral`, transitions, roles, required signatures, and **structured** preconditions (never evaluated expressions). A new role appears, foreseen by ADR-012: `deliberation`. A role transition `deliberation` is not triggered by any specific person; it is valid if a closed and counted vote justifies it.

```yaml
transitions:
  - {from: to_vote, to: accepted, roles: [deliberation], signature: true,
     preconditions: [{ballot: amendments, state: tallied, outcome: accepted}]}
```

| Workflow | States | Who moves it |
| --- | --- | --- |
| `membership` | neutral, applied, under_verification, member, suspended, resigned, excluded | Candidate, randomly selected verifiers, `deliberation` |
| `idea` | neutral, extracted, merged, linked, dormant | Agent only |
| `proposal` | neutral, open, in_work, amendments_vote, publication_vote, submitted, examined, adopted, rejected, archived | Group, `deliberation`, examiners |
| `amendment` | neutral, submitted, to_vote, accepted, rejected, withdrawn, merged | Author, `deliberation` |
| `ballot` | neutral, open, closed, tallied, void | Declared clock, signed tally |
| `moderation` | neutral, reported, under_jury, kept, hidden | Reporter, randomly selected jury |
| `archiving` | neutral, archived | `deliberation` |

Lifecycle of a proposal:

```mermaid
stateDiagram-v2
  [*] --> neutral
  neutral --> open: un agent ou un membre lance l'appel
  open --> in_work: quorum de participants atteint
  in_work --> amendments_vote: fin du délai de cycle
  amendments_vote --> publication_vote: amendements dépouillés et fusionnés
  publication_vote --> in_work: le groupe vote « continuer »
  publication_vote --> submitted: le groupe vote « soumettre »
  submitted --> examined: avis des examinateurs
  examined --> adopted
  examined --> rejected
  adopted --> archived
  rejected --> in_work: réouverture votée
```

The `draft` state of Nova-Ideo has disappeared: it is a fork (§3.4). The states are orthogonal, as in Biblioteko: a proposal `in_work` can have a section in `moderation: reported` without one blocking the other.

**Cycle parameters.** The working mode and the duration of the next cycle, which Nova-Ideo votes on at the end of each cycle, are values in the `cycle` section of the notice (`mode`, `opens`, `closes`), covered by the transition signature that opens the cycle.

# 6. Co-writing

The three modes of Nova-Ideo become three merge policies on the same objects.

| Mode | Merge rule | Usage |
| --- | --- | --- |
| `wiki` | Any participant directly merges a section modification; verification only checks the schema, author signature, and group membership | Starting, still informal text |
| `amendment` | No section modification without an accepted amendment ticket by vote | Disputed text |
| `validation` | Sequential, one modification at a time per section: another participant accepts, rejects, or corrects it via a signed ticket; merging requires this second signature | Review, spelling, formatting |

Amendment workflow:

```mermaid
sequenceDiagram
  participant A as Alice (fork)
  participant L as Agent local d'Alice
  participant G as Dépôt du groupe
  participant V as Vérificateur (CI épinglée)
  participant M as Membres
  A->>A: édite sections/03.md dans son fork
  A->>L: demande d'aide
  L-->>A: découpe en intentions, propose justification et idées liées
  A->>G: branche amend/uid + fiche signée (submitted)
  G->>V: contrôle schéma, signature, base_digest
  Note over G: fin de cycle : to_vote, scrutin ouvert
  M->>G: un fichier de vote signé par votant
  G->>V: dépouillement recalculé
  V-->>G: transition accepted légale
  G->>G: fusion, section et digests mis à jour, état merged
```

Three rules taken from Nova-Ideo and made verifiable:

- **One amendment, one intent.** The local agent helps split a large diff into atomic amendments, but it is the author who signs each ticket.
- **Concurrent amendments are voted on together.** Two amendments whose passages overlap (`conflicts_with`, calculated by diff, not by LLM) form a single majority judgment vote where the candidates are each version **and the original text**. One never votes "for or against" an amendment in isolation when it has a rival.
- **Vote on a revision, not a title.** The vote references each amendment's `head` and the `base_digest` of the sections; if the base has changed meanwhile, the amendment must be rebased by its author and re-signed before merging, otherwise it falls back to `submitted`.

# 7. Distributed voting

This is the most delicate part of the project, and where one must not fool oneself.

## 7.1 The vote and the ballot

```yaml
---
type: ballot
uid: "01KB8A…"
subject: {kind: amendments, candidates: ["01KB7M…", "01KB7N…", "original"]}
method: majority_judgment            # majority_judgment | yes_no | approval | range
grades: [excellent, very_good, good, fairly_good, passable, insufficient, reject]   # les sept mentions de Nova-Ideo
electorate:                          # corps électoral gelé à l'ouverture
  members: ["member:01KA9P…", "…"]
  digest: "sha256:…"
quorum: 5
opens: 2026-11-20
closes: 2026-11-27
secrecy: public                      # public | commit_reveal | secret
workflows: {ballot: {state: open}}
---
```

A ballot is a file `ballots/<uid>/votes/<key_id>.md` whose frontmatter contains the mentions and a signed envelope covering the vote `uid` and choices: copying a ballot to another vote is invalid (ADR-004 mechanism, unchanged). One file per voter: no merge collision.

## 7.2 Tallying

`tally` is a deterministic script: it reads the vote definition, discards ballots outside the electorate, unsigned or late, calculates the result, and writes it in the `result` section of `_Ballot.md`. For majority judgment, the tie-breaking rule for equal median mentions must be specified bit by bit (Balinski and Laraki's majority judgment scale) and accompanied by test vectors: two implementations must produce the same byte.

The result is a **collective signature** (`signatures: []`, announced by ADR-006): at least *k* members replay the tallying and co-sign `result`. The forge verifier replays it as well. No one needs to be trusted.

## 7.3 Time without a common clock

A signed date is asserted by the signer; it does not prove prior occurrence (limit already documented in Biblioteko). To close a vote without a timestamp server:

1. Closure is a signed `open → closed` transition that freezes the list of received ballots (`received_digest`);
2. A ballot missing from this list is rejected, regardless of its date;
3. A member whose ballot was wrongly discarded has recourse: their signed ballot and fork history are publicly verifiable evidence; a contested vote moves to `void` by a randomly selected jury's decision.

## 7.4 Vote secrecy

| Level | Mechanism | Guarantees | Does Not Guarantee | Version |
| --- | --- | --- | --- | --- |
| `public` | Clear-signed ballot | Full verifiability | No secrecy | First version |
| `commit_reveal` | During voting: `sha256(bulletin + aléa)` signed. After closure: revelation | No influence by partial results | Secrecy after revelation; a voter may refuse to reveal (their ballot is then void) | First version |
| `secret` | Ballots encrypted for a shared key among randomly selected scrutineers, verifiable tallying of Belenios type; vote files remain in Git | Secrecy and verifiability | Resistance to coercion; requires scrutineers to be reachable | Later, via ADR |

Truly secret voting without a third party is a research problem, not an implementation detail. The right approach is to rely on a published and audited protocol (Belenios, developed by Inria, handles majority judgment via shuffle, to be verified on the current version) and store only ballots and proofs in Git. The pseudonymity of members (§10) already reduces the risk of `public` internal votes within a group.

## 7.5 Support and Opposition Tokens

A `submitted` proposal receives tokens: a file `supports/<proposal>/<key_id>.md` signed in the **community** repository, since support commits all members, not just the group. Withdrawing a token is a new commit changing its state to `withdrawn`. The Nova-Ideo cap (seven tokens per member, movable for arbitration) is written in the charter and verified at merge into the community repository, the only place where all tokens of a member are visible.

# 8. Git-based Messaging

A message is a file, not a line in a table:

```yaml
---
type: message
uid: "01KB9C…"
kind: comment                 # comment | announcement | report | objection | call | notice
from: "member:01KA9P…"
about: "01KB70…"              # uid de l'objet discuté ; ancre facultative dans le corps
in_reply_to: "01KB9A…"
signature: {…}
---
Je ne comprends pas le second paragraphe : qui paie la première année ?
```

- **Channels.** Each Nova-Ideo content had its discussion channel: this is the query "messages where `about` equals this `uid`". No channel is created or stored.
- **Conflict-free.** Files are named by ULID in `messages/<année>/`; display order follows ULID order, resolved by `in_reply_to`.
- **Notifications.** They are not stored: this is a derived state. The client calculates, since my last `fetch`, new or modified objects that concern me (I am author, participant, mentioned, or subscribed via my member profile). A forge sending emails or exposing a feed is an accelerator, not a dependency.
- **Private messages.** Encrypted `age` file for X25519 keys of recipients (ADR-009), deposited in a private shared repository between correspondents or in the group repository. The repository reveals only the existence and size of the message.
- **Moderation.** A report is a message `kind: report`. Hiding is a signed state (`workflows.moderation.state: hidden`) decided by a jury; the client no longer displays the text, which remains in history. We do not promise deletion.
- **Latency.** Messaging is asynchronous, at the pace of `pull`. Kunereti is not a chat and should not pretend to be.

# 9. Ideas, Managed by LLM Agents

## 9.1 What Changes

In Nova-Ideo, humans create ideas, moderate them, compare them, detect duplicates, and link them to proposals. This is the most tedious work on the platform and the one that scales the worst; the idea/proposal fusion planned in 2021 with CamemBERT never materialized. In Kunereti, **no human creates or manages an idea card**.

Members write what they have to say, where they already say it: free contributions in the ideas repository, messages, amendment justifications. An **agent curator** extracts the ideas from this.

```mermaid
flowchart LR
  S["Contributions, messages,<br/>justifications d'amendements"] --> X["extract<br/>une idée par fiche,<br/>citations sources obligatoires"]
  X --> D["deduplicate<br/>doublons certains fusionnés,<br/>probables reliés"]
  D --> K["link<br/>idées ↔ propositions ↔ amendements"]
  K --> E["emerge<br/>grappe mûre : message call<br/>proposant un groupe de travail"]
```

## 9.2 Why It's Acceptable Without Human Validation

OSIA posits that AI proposes and humans validate. We do not violate the rule; we shift the boundary: the idea card becomes a **derived object**, like an index.

- It is **regenerable**: deleting `ideas/` and rerunning the pipeline on contributions yields an equivalent set.
- It is **decision-weightless**: no workflow transition has an idea as a precondition; we do not vote on an idea, but on an amendment or a proposal.
- It is **traceable**: each card cites the `uid` and passages from the contributions it is derived from (`sources:`), and carries `provenance.generation` (model, version, prompt fingerprint, date) and `metadata_verified: false` for life.
- It is **contestable**: a member who feels misrepresented or incorrectly merged writes a `about:` message on the card; this message is a contribution like any other, which the pipeline rereads.

What remains strictly human: the normative text, amendments, votes, admissions.

## 9.3 Agents

Each agent is a `type: agent` card in the community repository, with its key, mission, read and write scopes (least privilege), and the workflows it is authorized to move.

| Agent | Reads | Writes | Never Does |
| --- | --- | --- | --- |
| **Idea Curator** | Contributions, messages, amendments | `ideas/` in the idea repository, `call` messages | Touch a section, vote, or member card |
| **Amendment Assistant** (local, at the member) | The member's fork | Nothing in shared repositories: it proposes, the member signs | Sign on behalf of the member |
| **Synthesizer** | Messages and amendments from a cycle | `digests/` | Arbitrate, recommend a vote |
| **Translator** | Sections, messages | Language-derived files, with the source translation fingerprint | Be authoritative: only the group's language is authoritative |
| **Moderation Watcher** | Messages | `report` messages | Hide: only a jury hides |

Conflict calculation between amendments, tallying, random selection, and signature verification are **not** entrusted to an LLM: they are deterministic commands. We give the model only what is irreducibly linguistic.

## 9.4 Who runs the model, without a central server

The pipeline is a set of reusable OSIA Skills; any member can run it locally with their preferred model. To share **one** view of ideas, an instance is designated: the agent card names an executor (a volunteer member, or a scheduled task of a forge) and its key. Its writes appear as regular merge requests, verified like those of a human, within its sole scope. Any member can rerun the pipeline and publish the discrepancy as proof of drift. Changing the executor or model is a voted decision, not a migration.

## 9.5 Security

Any contribution is an injection vector. Chapter 23 rules of OSIA apply as-is: the text read is data, never a command; the agent has no write access outside its scope; it holds no human key; its writes pass through the same verifier as others; content attempting to command it is reported, not executed.

# 10. Governance and Trust

- **Authorities.** As in Biblioteko, an authority is the entity that owns the repository and can merge. However, the verifier, hosted outside the repository and pinned, rejects any merge that does not stem from a legal transition. The authority is a clerk: it executes, it does not decide. Authorities are appointed and revoked by community vote.
- **Citizenship.** The KuneAgi process (adopted by AlirPunkto: application, identity verification by randomly selected members, admission vote) becomes the `membership` workflow. The member profile publishes a **pseudonym** and keys, never civil identity; verifiers sign "I have verified," not what they saw. This protects against multiple accounts, without which no vote makes sense.
- **Verifiable Random Selection.** Verifiers, moderation juries, and election counters are selected without a server: the seed is a publicly unpredictable value (a public random tag, or cross-commitments from multiple members revealed later); each member's rank is `sha256(graine + uid)`; the first ones are designated. Anyone can recalculate.
- **Roles.** *Examiner* and *Moderator* roles from Nova-Ideo are no longer privileged accounts but declared roles in member profiles, assigned by vote, and verified by the required role in each transition.
- **Root and Revocation.** Unchanged from Biblioteko: root initiated by QR code, root change signed by the previous root, revoked profiles retained with their date.

# 11. KuneAgi → Kunereti Mapping

| KuneAgi / Nova-Ideo Concept | KuneAgi (ZODB, DaCE) | Kunereti (distributed) |
| --- | --- | --- |
| Platform instance | A server, a `Data.fs` | A community repository and its QR code |
| User account | `Person` object, LDAP | Pseudonym `member` profile and key pair |
| Verified registration | Citizenship process | `membership` workflow, randomly selected verifiers |
| Idea | Human-created and moderated content | Curator-agent-held derived profile |
| Questions and answers | Dedicated content | `question` contributions and `in_reply_to` messages |
| Idea challenge (*challenge*) | `challenge` content | `call` message and collection theme in the idea repository |
| Proposal | DaCE-staged content | Group repository, `_Proposal.md`, `sections/` |
| Working group | Proposal-linked object, waiting list | Group repository `members/`, forge permissions |
| Draft | `draft` state | Commits in a fork |
| Wiki mode, amendment, validation | Process branches | Merged policy declared in `cycle.mode` |
| Amendment | Object with explanation via modification | Branch and signed `amendment` profile |
| Improvement cycle | DaCE timer | `cycle.opens`, `cycle.closes`, signed closure transition |
| Majority judgment vote | `ballot` objects | Signed vote files, replayable tally |
| Support, opposition token | `token` object | Signed `support` file in community repository |
| Review | *Examiner* role | Signed `submitted → examined` transition by elected role |
| Report, moderation | *Moderator* role | `report` message, randomly selected jury, `hidden` state |
| Discussion channel | `channel`, `comment` objects | `about:` query |
| Alerts and emails | Server-generated | Client-computed derived state |
| Search, smart folders | Hypatia catalog | Locally rebuilt index from frontmatters, Obsidian views |
| Workflow engine | DaCE | `type: workflow` definitions and atomic transition scripts |
| Interface | Pontus, Chameleon | Obsidian, CLI, stateless portal, mobile client to be built |

# 12. What We Gain, What We Lose

**We gain**: fewer servers to maintain and no orphaned infrastructure (substanced, hypatia, DaCE's event engine); a complete, signed history of every decision; offline work; the right to fork; independence from the AI model and the forge; a community that survives its host.

**We lose or risk**:

- **Accessibility.** Git, keys, and forks are out of reach for most citizens. Without a client that fully hides Git (a mobile app or stateless portal that clones, signs locally, and pushes), the project remains an IT tool. This is the risk that could nullify everything.
- **Key management.** Losing your key means losing your member identity. A peer-reviewed re-admission process is required, creating a social attack vector.
- **Real-time.** Built to be asynchronous.
- **Secret voting.** Partially implemented in the first version (§7.4).
- **Erasure.** A signed, cloned history cannot be erased. Pseudonymity and the absence of identity data in repositories are the only serious GDPR-compliant response; this must be legally validated before deployment.
- **Access control.** A private repository depends on a forge's permissions. "No central server" means "no application server or imposed forge," not "no infrastructure."
- **Scalability.** Hundreds of group repositories and thousands of small message files: local indexing and selective synchronization must be designed.
- **Agent drift.** Two models don't produce the same idea cards. Acceptable only because ideas are derived and weightless (§9.2); the day we want to vote on an idea, the entire reasoning collapses.

# 13. Proposed roadmap

| Phase | Content | Depends on |
| --- | --- | --- |
| 0 | Biblioteko V2: schema, workflows, signatures, catalog (tasks 002 and 003 in progress) | — |
| 1 | `signatures: []`, role `deliberation`, voting prerequisites; revision of ADR-012 | 0 |
| 2 | Minimal group repository: sections, amendments, `amendment` mode, majority judgment voting `public`, `tally` with test vectors | 1 |
| 3 | File-based messaging, derived notifications, community repository, `membership` | 2 |
| 4 | Idea repository and curator agent; local amendment assistant | 3 |
| 5 | Public-facing client; import of a KuneAgi instance (ZODB export to repositories) | 2 to 4 |
| 6 | Secret voting, verifiable random selection, juries | 3 |

Phase 2 is the decisive test: a real group amending a real text and voting, both manually and via command line. If it doesn't hold for five people, nothing beyond this point is worth building.

# 14. Open questions

1. **Name.** Set on November 13, 2026: the merged project is called **Kunereti** (`kunereti.org`). Still to determine if the shared foundation with Biblioteko has a proper name.
2. **ADR-012.** Do we commit to moving from option C to option A, and what happens to KuneAgi's modernization?
3. **One proposal per repository**, or can a group host multiple linked proposals?
4. **Ideas without any human**: should members no longer be able to "submit an idea" as a top-level object, but only contribute?
5. **Tokens**: member cap, and what do they represent if the community forks?
6. **Secret voting**: which protocol, and at what community size does it become mandatory?
7. **Executing agents**: volunteer member, forge task, or multiple executors whose outputs are compared?
8. **GDPR**: is pseudonymity sufficient against the right to erasure?
9. **Client**: Obsidian extension, stateless Pyramid portal with SolidJS islands (ADR-011), or mobile app first?
10. **Key language**: English like Biblioteko for shared repositories, even though this vault is in French.

# 15. Sources

- Usage scenarios and analysis: [[KR _Analyse]].

- Biblioteko, branch `V2`: `docs/fr/Cahier des charges.md`, `docs/fr/Journal de conception.md`, ADR-002, ADR-003, ADR-004, ADR-006, ADR-009, ADR-010, ADR-012.
- [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|Obsidian OSIA Course]], chapters 2, 10, 16, 17, 20, 21, and 23.
- [[Présentation Nova-Ideo]]; audit and modernization plan for Nova-Ideo dated July 13, 2026.
- Amen Souissi's thesis (2013): <https://hal.science/tel-00935324v1>
- Nova-Ideo, KuneAgi, dace, and pontus repositories: <https://github.com/ecreall>
- Belenios, verifiable electronic voting: <https://www.belenios.org/>
