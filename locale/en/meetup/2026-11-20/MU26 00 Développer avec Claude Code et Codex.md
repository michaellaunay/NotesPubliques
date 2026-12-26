---
titre: MU26 00 Developing with Claude Code and Codex
aliases:
- Meetup 2026
- Meetup Développer avec Claude Code et Codex
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- intelligence-artificielle
- agents-ia
- assistance-au-developpement
- claude-code
- meetup
resume: 'Main support for the 2026 meetup: what has changed since 2024, the two development agents Claude Code and Codex, the analysis chain followed on the Kunereti case study started from scratch, the working rules and the schedule.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTE9T4JF929D0SKQC5SAWX
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTE9T4ZTQBFJ8R9KNFAJKB
empreinte_source: 9f645a6b9ab0a8d5d431924b239aa991
---
# Why redo this meetup

The meetup on March 28, 2024 ([[MU 00 Développement Logiciel avec l'IA]]) showed how to conduct an analysis with ChatGPT in a browser: you pasted the requirements, copied the responses into Obsidian, and the model would lose track after seven or eight prompts. Copilot's autocomplete would then write the code line by line.

By 2026, the tool has changed nature. Claude Code and Codex are **agents**: they read the repository, write files, run commands, reread their own work, and keep their instructions in versioned files. Nothing is copied anymore.

| | Meetup 2024 | Meetup 2026 |
| --- | --- | --- |
| Tool | ChatGPT in the browser, Copilot in the editor | Claude Code and Codex in the terminal, on the repository |
| Context | The conversation, lost after a few prompts | The repository: instructions, glossary, and scenarios are files the agent rereads |
| Deliverable | Text to copy | Files written, validated, and committed |
| Verification | By eye | Scripts, schema, and second-agent review |
| Case study | A script that publishes Markdown notes as HTML | Kunereti, a serverless deliberation tool, started from scratch |
| Human role | Asking questions, correcting hallucinations | Stating the need, making decisions, reviewing; the agent asks part of the questions |

What hasn't changed is the method. An agent amplifies the method you have; without a method, it produces volume. The meetup therefore shows the same analysis phase as in 2024 (that of 2TUP, based on use cases), but equipped differently and pushed further: elicitation, glossary, scenarios, tracking table, QQOQCP, CRUD, and screen sketches.

> [!warning] What transcriptions are
> Kunereti is currently being developed and nothing is implemented yet. The deliverables mentioned (glossary, scenarios, sketches) exist in this repository. The prompts, however, are **reconstructed**: the actual project arose from a reflection on modernizing KuneAgi, while the meetup describes it as a fresh start. Missing prompts were imagined, and agent responses are summarized. The numbers in the tracking table ([[MU26 06 Tableau de suivi glossaire-scénarios]]) are, however, calculated from real files.

# The case study: Kunereti

Kunereti is a **serverless** participatory deliberation and innovation tool. Community members state what they have to say; AI agents extract ideas from it; small groups co-write proposals, amend them, and vote; everyone supports or rejects what is published. Everything is signed Markdown files in Git repositories that everyone copies.

The topic is well-chosen for a meetup: the domain has rich terminology (ballot, ballot paper, token, amendment), multiple actors including AI agents, and rules that can't be guessed. Analysis is indispensable here, and its flaws become apparent quickly.

- The topic as given to the agents: [[MU26 01 Sujet et cahier des charges]].
- The actual deliverables: [[KR Analyse]], [[KR Glossaire métier]], the 51 scenarios, and the fourteen sketches from [[présentation_kunereti]].

# Agenda

1. [[MU26 01 Sujet et cahier des charges]]: the initial desire, intentionally vague.
2. [[MU26 02 Mise en place du projet]]: the empty repository, instructions, role distribution between the two agents.
3. [[MU26 03 Élicitation]]: the agent asks questions, the human answers, the desire becomes a need.
4. [[MU26 04 Glossaire métier]]: defining terms before writing scenarios.
5. [[MU26 05 Scénarios]]: the list, template, parallel writing, and what it reveals.
6. [[MU26 06 Tableau de suivi glossaire-scénarios]]: which scenario each term serves.
7. [[MU26 07 QQOQCP et CRUD]]: from scenarios to objects and data.
8. [[MU26 08 Sketchs]]: screen sketches derived from scenarios.

```mermaid
flowchart LR
    D["Désir<br/>(brief)"] --> E["Élicitation<br/>questions, réponses,<br/>hypothèses"]
    E --> G["Glossaire<br/>métier"]
    G --> S["Scénarios<br/>et cas d'utilisation"]
    S --> T["Tableau de suivi<br/>termes × scénarios"]
    T -. corrige .-> G
    T -. corrige .-> S
    S --> Q["QQOQCP<br/>par scénario"]
    Q --> C["CRUD<br/>objets × scénarios"]
    C -. scénario manquant .-> S
    S --> K["Sketchs<br/>d'écrans"]
    C --> O["Objets et données<br/>à créer"]
    K --> O
```

Dotted arrows count just as much as others: each step controls the previous ones. The tracking table finds orphaned terms from the glossary, the CRUD table finds missing scenarios, and the sketch finds the step that was forgotten to write.

# The Two Agents

Claude Code (Anthropic) and Codex (OpenAI) perform the same role: a command-line or editor-based agent working on a repository with the permissions granted to it. They share what matters for the method:

- a **prompt file** read at each session (`AGENTS.md` for Codex, `CLAUDE.md` for Claude Code, which can import the first one);
- a **planning mode**, where the agent proposes before touching anything;
- a **permission regime**: read-only, write access to the repository, single or batch-allowed commands;
- the ability to **delegate** to sub-agents and to be triggered without interaction, in a script or continuous integration;
- **MCP-connected tools**, for example here a server that validates each file against a schema before writing it.

Their functions evolve monthly: the demonstration does not depend on any specific command, and one must check each agent's documentation for what exists on the meetup day.

The chosen distribution is a convention, not a truth:

| Role | Agent | Why |
| --- | --- | --- |
| Analysis author | Claude Code | It holds the elicitation conversation and writes the files |
| Counter-reader | Codex | A second model, which has not seen the conversation, only reads the files: it judges what is written, not what was intended |
| Code author | One of them | |
| Code reviewer | The other | Same principle: one does not read well what one has just written |

Roles can be swapped. What matters is that they are held by two agents that only share the repository.

# Working Rules

1. **A deliverable is a file in the repository.** Anything only in the conversation is lost at the next session.
2. **The agent proposes, the human validates.** Any file written by an agent bears `metadata_verifiees: false` until reviewed.
3. **What can be computed is computed by a script.** The tracking table and CRUD matrix are produced by a program the agent writes once; one does not ask a model to count.
4. **Assumptions are written down.** When the agent must assume something to proceed, it lists it for the human to decide.
5. **One author, one counter-reader.** See the table above.
6. **Small commits, reviewed.** The agent never pushes to the main branch; it leaves a diff.
7. **Only glossary terms, and no others.** A new term in a scenario enters the glossary or is replaced.

# Security and Reliability

- **Permissions.** Start in read-only or planning mode; only enable write access to relevant folders. In this vault, the agent writes only via a tool that validates the schema, and only in `brouillons/`.
- **Injection.** Everything the agent reads (a web page, a ticket, an imported file) may contain instructions. Kunereti faces the same issue with its own agents and dedicates a scenario to it: [[KR Scénario 36 Neutraliser une tentative d'injection]]. The solution is the same in both cases: data is never an instruction, and the write scope is bounded by something other than the model's goodwill.
- **Secrets and data.** No keys in the repository; know what goes to the model provider.
- **Hallucinations.** They haven't disappeared, they've changed form: an agent writing 51 scenarios might write a few plausible but false ones. Hence the tracking table, CRUD, and counter-reading.
- **Cost.** Launching ten sub-agents in parallel is fast but expensive. Do it only when work is truly independent, such as writing scenarios.

# After Analysis

The meetup stops at sketches, but the chain continues in the same way:

- **Design**: the objects found by the QQOQCP and CRUD become a data schema; each architectural decision is a short note that the counter-reviewer attacks.
- **Tests**: each scenario becomes an acceptance test, written before the code. Error scenarios ([[KR Scénario 33 Refuser une fusion illégale]], [[KR Scénario 34 Contester un scrutin]]) provide the most useful tests.
- **Development**: an agent implements one scenario at a time, the other reviews the diff, and the human merges.
- **First experience**: the roadmap in [[kunereti]] places a real group amending a real text and voting, manually and via command line, in phase 2. If it doesn't hold for five people, the next steps aren't worth building.

# Prerequisites for participants

- A computer with Git and a terminal.
- Claude Code or Codex installed, with an account. One is enough to follow; both for practicing counter-review.
- Obsidian and its Excalidraw extension to read notes and sketches.
- A topic of your own, the size of a paragraph, to redo the elicitation during the workshop.
