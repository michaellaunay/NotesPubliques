---
titre: MU26 02 Project Setup
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- organisation-de-projet
- intelligence-artificielle
- agents-ia
- claude-code
- git
- meetup
resume: 'Project setup for Kunereti starting from an empty repository: analysis deliverables hierarchy, AGENTS.md instructions file shared by Claude Code and Codex, permissions, and initial framing prompts.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTJM22MY8PH5TMP8VG9K97
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTJM22FT8TTX6G5BT06ENP
empreinte_source: b419ccc61fd17526cb5b030335796976
---
# Objective

Before the first analysis question, we set up what will sustain the project long-term: a repository, a directory structure where each deliverable has its place, and a set of instructions file that both agents reread at each session. This fifteen minutes saves repeating the same rules at every prompt.

> [!note] Reconstructed Prompts
> The prompts in this note were created for the meetup. The rules they establish are the ones that actually apply in this repository (see `AGENTS.md` at its root).

# The Empty Repository

```bash
mkdir kunereti && cd kunereti
git init
mkdir -p docs
$EDITOR docs/brief.md      # le brief de MU26 01
git add . && git commit -m "docs(brief): déposer le brief de départ"
```

# First Prompt: Propose Without Creating Anything

We launch Claude Code in plan mode: it reads and proposes, it does not write.

**Me**

```text
Lis docs/brief.md. Nous allons mener la phase d'analyse de ce projet
selon la méthode 2TUP : élicitation, glossaire métier, scénarios
regroupés en cas d'utilisation, puis QQOQCP et matrice CRUD pour
trouver les objets et les données, et enfin des croquis d'écrans.

Propose-moi :
1. une arborescence de dossiers où chaque livrable a une place ;
2. un fichier AGENTS.md qui fixe les règles de travail.

Ne crée rien. Ne propose aucune solution technique pour le logiciel
lui-même : nous n'en sommes pas là.
```

**Claude Code** (summary) proposes the following directory structure, accepted after two tweaks (the folder `decisions/` and the generated character from `suivi.md` and `crud.md`).

```text
kunereti/
├── AGENTS.md              consignes communes aux deux agents
├── CLAUDE.md              une ligne : @AGENTS.md
├── docs/
│   ├── brief.md           le désir de départ, jamais modifié
│   ├── elicitation/
│   │   ├── journal.md     questions, réponses, dates
│   │   ├── besoin.md      le besoin reformulé
│   │   └── hypotheses.md  ce qui a été supposé, à trancher
│   ├── analyse/
│   │   ├── glossaire.md
│   │   ├── analyse.md     acteurs, cas d'utilisation, liste des scénarios
│   │   ├── scenarios/     un fichier par scénario
│   │   ├── suivi.md       GÉNÉRÉ : termes du glossaire × scénarios
│   │   ├── qqoqcp/        une fiche par scénario
│   │   ├── crud.md        GÉNÉRÉ : objets × scénarios
│   │   └── croquis/       un croquis Excalidraw par écran
│   └── decisions/         une fiche courte par décision prise
└── scripts/               ce qui génère suivi.md et crud.md
```

In this repository, the same deliverables have different names: [[KR Glossaire métier]], [[KR Analyse]], the sheets `KR Scénario NN …`, and the sketches from `projets/Kunereti/kunereti_images/`.

# The Instructions File

Only one file is authoritative. Codex reads `AGENTS.md`; Claude Code reads `CLAUDE.md`, which simply imports it. Both agents work under the same rules, and we maintain only one text.

```md
# Consignes pour les agents

Kunereti est en phase d'analyse. Il n'y a pas de code et il ne doit pas
y en avoir avant la fin de l'analyse, hormis dans scripts/.

## Où sont les choses
- Le besoin : docs/elicitation/besoin.md. Le brief ne fait plus foi.
- Les mots : docs/analyse/glossaire.md.
- Les scénarios : docs/analyse/scenarios/, gabarit dans analyse.md.

## Règles
- N'emploie dans un scénario que des termes du glossaire. Si un terme
  manque, propose-le au glossaire ; ne l'invente pas en passant.
- Quand tu dois supposer quelque chose, écris-le dans
  docs/elicitation/hypotheses.md avec le fichier concerné.
- Ne modifie jamais brief.md ni journal.md (on y ajoute, on n'y réécrit pas).
- suivi.md et crud.md sont générés : modifie le script, pas le fichier.
- Tout fichier que tu écris porte `verifie: false` dans son en-tête.
  Seul un humain le passe à true.
- Écris en français, phrases courtes, sans jargon technique dans les
  scénarios : ils doivent être lisibles par un membre du collectif.

## Vérifier
- `make suivi` et `make crud` doivent passer sans erreur.

## Commits
- Messages en français : `type(scope): description à l'infinitif`.
- Ne pousse jamais sur main. Laisse un diff à relire.
```

This file is intentionally short. Each line addresses an error the agent would otherwise make: inventing a word, adjusting the brief to fit the solution, manually tweaking a generated table, declaring oneself reviewed.

# Permissions

| Agent | Initial Mode | Writes To | Commands |
| --- | --- | --- | --- |
| Claude Code, author | Plan, then write with confirmation | `docs/`, `scripts/` | `git status`, `git diff`, `make suivi`, `make crud` |
| Codex, reviewer | Read-only | Nothing: it produces a report | None |

The read-only reviewer is a methodological choice as much as a security measure: if it could correct, we would no longer know what it found.

# Second Prompt: Have the Instructions Reviewed

The instructions are the first deliverable; we therefore have them reviewed like the others.

**Me**, to Codex

```text
Lis AGENTS.md et docs/brief.md. Tu es le contre-lecteur de ce projet.
Dis-moi :
- quelles consignes sont ambiguës ou contradictoires ;
- quelle erreur prévisible d'un agent aucune consigne n'empêche ;
- ce que tu retirerais parce que c'est inutile.
Ne réécris pas le fichier. Rends une liste.
```

**Codex** (summary) notes that nothing specifies who resolves a hypothesis, nor what the agent does when two journal entries contradict each other. We add two lines: hypotheses are resolved by the project owner, and the most recent journal entry prevails, with the agent flagging the contradiction.

# What We Have at the End

A repository of three files, two commits, and rules we will no longer need to discuss. Next: [[MU26 03 Élicitation]].

Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
