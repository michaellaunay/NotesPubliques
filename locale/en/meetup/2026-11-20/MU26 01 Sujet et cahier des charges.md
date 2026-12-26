---
titre: MU26 01 Subject and Specifications
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- cahier-des-charges
- capture-des-besoins
- democratie
- decentralisation
- meetup
resume: 'The subject of the 2026 meetup: Kunereti''s initial brief, deliberately short and vague, and what it mixes (desire, need, constraint, solution) before elicitation.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTJM16AXAH478AK8BCM072
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTJM16QTG8ZJ0EQDQ2B81D
empreinte_source: 939cb281ae74428e956bd87060f19202
---
# The choice: starting from scratch

In reality, Kunereti stems from a reflection on modernizing KuneAgi, an existing server software ([[kunereti]] recounts its origin). For the meetup, we act as if nothing existed: no code to reuse, no specifications, no inherited vocabulary. A project owner arrives with a desire expressed in a few lines and an empty repository.

This choice serves the demonstration. Modernization begins with reading the existing; starting from scratch begins with **making the person with the need speak**. This is elicitation, and it's where the agent changes practice the most.

# The brief

Here is the text deposited in `docs/brief.md`. That's all the agents know at first.

```md
# Kunereti : brief

Je veux un outil qui permette à une association, une coopérative ou un
collectif de faire émerger des idées, de les transformer en propositions
écrites à plusieurs, et de décider ensemble.

Je ne veux pas de serveur central : personne ne doit pouvoir couper
l'accès, lire ce qui ne le regarde pas ou modifier un vote. Chacun doit
pouvoir travailler hors ligne et vérifier lui-même ce qui a été décidé.

L'outil doit être utilisable sur un téléphone par quelqu'un qui n'est
pas informaticien.

Je veux que l'IA aide à ranger et à résumer, pas qu'elle décide.

Je pense m'appuyer sur Git et sur des fichiers Markdown.
```

# What this brief mixes

A client first expresses a desire, rarely a need. The above brief contains four different types of elements, and the first task of analysis is to separate them.

| Phrase | Nature | What needs to be asked |
| --- | --- | --- |
| "make ideas emerge, transform them into proposals, decide together" | Desire | Who has an idea? Who writes? Who decides, and how? |
| "no one should be able to modify a vote", "verify it themselves" | Need | What to verify, by whom, with what proof? |
| "usable on a phone by a non-technical person" | Constraint | What does he see of Git, keys, signatures? |
| "AI helps organize, not decide" | Rule | Where does the boundary lie? Who runs the model? |
| "I think I'll rely on Git and Markdown" | Solution | To set aside: this is not a need |

# What it doesn't say

- Who can join the community, and who decides if there's no administrator.
- What an "idea" is: a text owned by someone, or something else.
- How many people write a proposal, and what happens when they disagree.
- The voting method, quorum, secrecy of the vote.
- What happens when someone loses their phone, leaves the collective, or behaves badly.
- What to do with existing tools when a collective already uses another tool.

None of these questions are technical. All change the software. Next: [[MU26 02 Mise en place du projet]], then [[MU26 03 Élicitation]].

Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
