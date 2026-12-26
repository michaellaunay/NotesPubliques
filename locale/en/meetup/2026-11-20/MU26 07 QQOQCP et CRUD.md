---
titre: MU26 07 QQOQCP and CRUD
aliases:
- QQOCP et CRUD
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- scenarios
- modelisation
- donnees
- intelligence-artificielle
- claude-code
- meetup
resume: 'Transition from Kunereti scenarios to objects and data to be created: questioning QQOQCP applied to the voting scenario, inventory of objects, then CRUD matrix objects × scenarios and what it reveals in a system where nothing is erased.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTQC8WDE4MK2DN75Y2MXB1
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTQC8W0HVN3FS88Z3WWADX
empreinte_source: 4c0a48f40a8e5b284ad3591d99c180cc
---
# General Note

Scenarios describe what people do. It remains to derive what the software must **preserve**: objects and their data. Two old and simple tools make this transition.

- The **QQOQCP** (Who, What, Where, When, How, Why, sometimes abbreviated QQOCP, and often extended with How Many) interrogates a scenario at a time. Each answer identifies an object or data.
- The **CRUD** matrix (*Create, Read, Update, Delete*: create, read, modify, delete) then cross-references all objects and all scenarios. It reveals what is missing.

The first opens, the second closes. Both work well with an agent: they are grids, and an agent fills a grid well when told not to step outside it.

> [!note] Reconstructed Prompts and Tables
> Prompts were imagined for the meetup. The QQOQCP sheet and the CRUD matrix excerpt were compiled for the occasion from real scenario sheets; they have not yet been reviewed and are not part of Kunereti's analysis.

# QQOQCP on a Scenario

## The Prompt

**Me**

```text
Applique le QQOQCP au scénario 19, « Voter les amendements au jugement
majoritaire », et écris docs/analyse/qqoqcp/19.md.

Pour chaque question (Qui, Quoi, Où, Quand, Comment, Combien,
Pourquoi), trois colonnes :
- la réponse, tirée du scénario, avec le numéro de l'étape ;
- l'objet que cela désigne (un terme du glossaire) ;
- les données que cet objet doit porter pour que l'étape soit possible.

Si le scénario ne permet pas de répondre, écris « non dit » et ajoute
la question à hypotheses.md. Ne complète pas de toi-même.
```

"Complete nothing on your own" is the instruction that gives value to the exercise. The "not stated" fields are the result.

## The Resulting Sheet

Reference scenario: [[KR Scénario 19 Voter les amendements au jugement majoritaire]].

| Question | Answer (step) | Object | Data |
| --- | --- | --- | --- |
| **Who** votes? | Bob, participant of the group (3 to 6) | Participant, member | Pseudonym, signature key, group membership |
| **Who** has the right to vote? | Those on the fixed list at opening (2, 7) | Vote | Fixed list of voters |
| **Who** controls? | The verifier (7) | Verifier | None: it reads the vote and ballot |
| **What** is being voted on? | Each amendment of a set of competing amendments, and the original text (2) | Vote, amendment, section | List of candidates; for each amendment, its intention, justification, and targeted sections with their hash |
| **What** does the vote produce? | A signed ballot, a file per voter (6) | Ballot | Vote ID, one mention per candidate, signature |
| **Where**? | In the group's repository; from the application (4, 6) | Group repository | Location of ballots under their vote |
| **When** does the vote open? | At the iteration deadline (1) | Iteration | Deadline date |
| **When** does it close? | At closure, dated (2, 8) | Vote | Closure date |
| **How** are amendments grouped? | By calculating overlaps on the text, not by a model (1) | Amendment | Targeted passages, competing amendments |
| **How** is voting done? | One mention per version, among seven (5) | Ballot | Mentions |
| **How** can one change their mind? | By replacing their ballot; only the latest counts (8) | Ballot | Date or order of ballots from the same voter |
| **How many**? | One vote per set of amendments; one ballot per voter; up to twelve voters (2, 6, 8) | Vote, ballot | Quorum |
| **Why** are mentions used? | To distinguish between competing versions without strategic voting | Majority judgment | Method specified in the vote |
| **Why** is the list fixed? | So that a last-minute arrival does not change the result | Vote | (already seen) |

## What the Sheet Reveals

- **"Only the last ballot counts"** assumes an order between two ballots from the same voter. However, elicitation has established that there is no common clock. What determines which one is the last? Not stated: an assumption to be resolved.
- **Quorum** does not appear in this scenario; it only appears during tallying. Should it be displayed to the voter?
- **Mention** is a field in the ballot and had no entry in the glossary. This is the third time this term has been flagged, after reviewing the glossary and the tracking table; the entry has since been added.
- **Who triggers the opening?** Step 1 states "the transition is triggered," in passive voice. The QQOQCP dislikes passive voice: the "Who" remains empty.

A sheet, four questions. Out of 51 scenarios, we delegate (one sub-agent per use case, as for writing) and request consolidation.

## From sheets to inventory

**Me**

```text
À partir de toutes les fiches de docs/analyse/qqoqcp/, écris
docs/analyse/objets.md : un objet par ligne, avec
- les données qu'il porte, dédoublonnées, et les scénarios qui les exigent ;
- qui le crée ;
- les objets auxquels il renvoie.
Signale les données demandées par un seul scénario, et les objets
qui ne portent aucune donnée.
```

The inventory converges toward a dozen objects: community and charter, member, agent, contribution, question, idea, working group, proposal, section, amendment, vote, ballot, token, opinion, message, summary, process. This is the list given in the design note [[kunereti]] in its table of types. Two independent paths arriving at the same point: this is the best sign we can have at this stage.

# The CRUD matrix

## The prompt

As with the tracking table, the matrix is generated. However, the script cannot do everything: determining whether a scenario *creates* or *reads* a ballot requires understanding the sentence. We therefore separate the two tasks. The agent annotates each scenario in its header; the script compiles.

**Me**

```text
1. Dans l'en-tête de chaque scénario, ajoute un champ `crud` : pour
   chaque objet de objets.md que le scénario touche, les lettres C, R,
   U, D qui s'appliquent et le numéro de l'étape qui le justifie.
   Pas d'étape, pas de lettre.
2. Écris scripts/crud.py et `make crud`, qui assemble ces champs en
   docs/analyse/crud.md : objets en lignes, scénarios en colonnes.
3. Sous le tableau, liste : les objets jamais créés, jamais lus,
   jamais modifiés, jamais supprimés ; et les scénarios qui ne
   touchent aucun objet.
```

"Without a step, no letter" makes each cell verifiable: one can open the scenario and read the step.

## Extract

Same nominal flow as for the tracking table.

| Object | 8 Contribute | 11 Manage ideas | 14 Open a working group | 18 Amend | 19 Vote | 20 Tally | 21 Close | 30 Support | 31 Opinion |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Contribution | C | R | | | | | | | |
| Idea | | C U | R | R | | | | | |
| Working group | | | C | | | | | | |
| Proposal | | | C | R | | U | U | R | U |
| Section | | | C | R | R | U | | | |
| Amendment | | R | | C | R U | U | | | |
| Vote | | | | | C | U | C | | |
| Ballot | | | | | C | R | C | | |
| Token | | | | | | | | C | U ? |
| Opinion | | | | | | | | | C |

## What the matrix reveals

**Column D is empty everywhere.** In a regular application, an object never deleted would be an oversight. Here it is a principle: a signed and copied history is never erased. Hiding a message removes it from display, not from the history; leaving a community revokes a key, but nothing is erased. The matrix does not reveal a missing scenario—it reveals a **legal question**: what do we say to someone asking for the erasure of their writings? This is included in the project's open questions.

**U often hides a C.** In scenario 30, Chloé "moves" a token. At step 4, the application actually creates two signed files: the removal of the old token and the placement of the new one. Nothing is modified. Similarly, "replacing a ballot" creates a second ballot. In a signed file system, modifying and deleting become creating. The classic CRUD matrix must therefore be read at two levels: what the user thinks they are doing (U), and what the system writes (C). This is a design decision that emerged from an analysis table.

**A questionable cell.** The committee's opinion "returns tokens to their owners" (scenario 31). Is this a modification of tokens, or an effect that each application deduces from the opinion? The scenario does not specify. Hence the question mark, and an additional line in `hypotheses.md`.

**An incomplete line outside the excerpt.** The member is created (scenario 2), modified (admission, roles, profile, revocation of rights), and its key is revoked when they leave (scenario 38). Nothing specifies how a community can exclude a member against their will. The actual analysis notes it among what remains "not yet covered."

# What to Remember

- The QQOQCP examines a scenario; CRUD crosses all scenarios. Both are done.
- Preventing the agent from completing: the empty field is the information.
- Passive voice in a scenario indicates a missing "Who."
- Each letter in the matrix refers to a step.
- An anomaly in the matrix is not always an oversight: it can sometimes be a property of the system, which is better discovered now.

Next: [[MU26 08 Sketchs]]. Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
