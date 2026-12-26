---
titre: MU26 05 Scenarios
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- 2tup
- scenarios
- intelligence-artificielle
- agents-ia
- claude-code
- meetup
resume: 'Writing the Kunereti scenarios with Claude Code and Codex: actors and characters, list of concrete scenarios, template, parallel writing by sub-agents, list of hypotheses revealed by the writing and cross-reading.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTQC6XGZ7TW4FFHBRCK8NV
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTQC6XGFQD10YE75TM47C7
empreinte_source: d481be7c779bb49d84a1857ff583d060
---
# General Note

In 2TUP, the analysis phase is based on use cases. A **concrete scenario** tells a precise story: such a person, in such a situation, does this, and the system responds with that. Scenarios are then grouped into **use cases**. Writing them is equivalent to drafting the user manual in advance.

In 2024, ChatGPT proposed seven scenarios for a publication script ([[MU Analyse par chat GPT]]). In 2026, Kunereti's analysis counts 51 scenarios, distributed across six use cases ([[KR Analyse]]). This scale change is not in itself a progress: 51 scenarios written by an agent are 51 texts to review. The note shows how to produce them without losing control, and most importantly, what they serve to uncover.

> [!note] Reconstructed Prompts
> The prompts were imagined for the meetup. The list, template, characters, and assumptions cited are those from the actual analysis.

# Step 1: Actors and Characters

**Me**

```text
À partir de besoin.md et du glossaire, dresse la table des acteurs :
humains, agents d'IA et systèmes. Pour chacun : sa nature et ce qu'il
fait. Un même humain peut tenir plusieurs rôles : liste les rôles,
pas les personnes.

Propose ensuite une communauté fictive et six personnages nommés, que
nous garderons dans tous les scénarios, avec une proposition qu'ils
écriront ensemble du début à la fin.
```

The actual table lists seventeen actors, including five AI agents (curator, amendment assistant, synthesizer, translator, monitor) and three systems (the application, the verifier, the forge). The community is the Coopérative des Tilleuls; Driss founded it, Chloé joined it, Alice and Bob co-wrote the proposal "Shared Bikes," Fatou opened a competing group, and Émile sits on the steering committee.

Characters are not ornamental. A scenario stating "the user votes" leaves everything vague; a scenario stating "Bob voted on time, but his ballot does not appear in the frozen list at closure" forces the system's actions to be specified. Keeping the same characters across scenarios reveals inconsistencies: if Chloé is a candidate in scenario 2, she cannot vote in scenario 5 without having been admitted in scenario 3.

# Step 2: The List

**Me**

```text
Donne-moi la liste des scénarios concrets au sens de 2TUP. Pour
chacun : un titre à l'infinitif, l'acteur principal, trois lignes.
Regroupe-les en cas d'utilisation.

Je veux :
- le parcours nominal complet d'une proposition, de la première
  contribution à l'avis final ;
- pour chaque cas d'utilisation, au moins un scénario où ça se passe
  mal : une fraude, une panne, une contestation ;
- un scénario par agent d'IA, où l'agent est l'acteur principal.

N'écris pas encore les scénarios. Signale les scénarios que tu
hésites à inclure, et pourquoi.
```

Requesting the list before the texts allows discussing it while it costs nothing. The request for scenarios "where things go wrong" yields the most value: left to itself, an agent writes paths where everything works smoothly.

The six use cases obtained:

1. Keeping the community alive (founding, joining, admitting, electing, leaving).
2. Gathering contributions and managing ideas.
3. Co-writing a proposal in a working group.
4. Discussing.
5. Supporting and deciding.
6. Ensuring trust without a server.

The sixth would not have existed without the instruction on frauds and outages. It contains the most useful scenarios for the next steps: [[KR Scénario 33 Refuser une fusion illégale]], [[KR Scénario 34 Contester un scrutin]], [[KR Scénario 36 Neutraliser une tentative d'injection]].

# Step 3: The Template, on a Single Scenario

First, write one scenario alone, then refine it until it serves as a model.

**Me**

```text
Écris le scénario 2, « Rejoindre une communauté », dans
docs/analyse/scenarios/. Plan imposé :
- Résumé (trois ou quatre phrases)
- Acteurs en jeu
- Prérequis
- Étapes du scénario, numérotées : une action par étape, et à chaque
  fois ce que la personne voit
- Diagramme de séquence Mermaid
- Une phrase qui rattache le scénario à son cas d'utilisation

N'emploie que des termes du glossaire. Chaque fois que tu dois
supposer une règle que ni le journal ni le glossaire ne donnent,
écris l'étape quand même et ajoute la supposition à hypotheses.md.
```

The result is [[KR Scénario 02 Rejoindre une communauté]]. Excerpt:

> 2. She scans the QR code. The application reads the repository address and the root key's fingerprint from it.
> 3. The application clones the community repository and checks that the notice is properly signed by the key whose fingerprint appears in the QR code. If not, it stops and reports the issue.
> 4. Chloé reads the charter and accepts it.
> 5. She chooses a pseudonym. The application generates her two key pairs and stores them in the phone's vault; it makes her note a recovery phrase.

The sequence diagram is not decorative: to draw it, the agent must specify **who** speaks to **whom**, and an actor omitted in the steps appears immediately.

# Step 4: Writing Other Scenarios in Parallel

Scenarios are independent once the list, glossary, and template are fixed. This is the textbook case of delegating to sub-agents.

**Me**

```text
Le scénario 2 est le modèle. Écris les autres en déléguant à des
sous-agents, un par cas d'utilisation. Chacun reçoit : le glossaire,
besoin.md, la liste des scénarios, le scénario 2 comme gabarit, la
fiche des personnages, et la règle sur les hypothèses.

Quand ils ont fini, relis toi-même l'ensemble et rends-moi :
- les contradictions entre scénarios (même personnage, même objet,
  deux règles) ;
- la liste consolidée des hypothèses, numérotée, avec le scénario
  concerné ;
- les termes employés hors glossaire.
```

What each sub-agent receives is all it knows: it has not seen the elicitation. This is good discipline, because it forces you to verify that the files are sufficient. If a sub-agent writes something wrong, it is often because a rule was not written anywhere.

# What Writing Has Revealed

This is the most important result of the step, and it is not in the scenarios: it is in `hypotheses.md`. The real analysis lists eighteen items. A few of them:

| Scenario | What had to be assumed to write the steps |
| --- | --- |
| 2. Join | A candidate can read the contents before being admitted. To review for a private community |
| 15. Join a group | A new participant votes only in the next vote, since the list of voters is fixed at opening |
| 16. Wiki mode | Two simultaneous modifications of the same section are reconciled by the one who sends second |
| 19. Vote | A voter can replace their ballot until closing |
| 20. Count | If quorum is not met, the vote is void and the original text is kept |
| 20 and 21 | Amendments adopted separately can result in an inconsistent text: should there be a vote on the whole? |

None of these questions had appeared during elicitation. They only become visible when stepping through the scenarios one by one. This is why we write scenarios, and this is why the instruction "write the step anyway and note the assumption" is better than "stop and ask": the agent moves forward, and the human resolves eighteen questions at once, with full knowledge.

# Step 5: Cross-Reading

**Me**, at Codex

```text
Lis docs/analyse/. Tu es un membre de mauvaise foi de la Coopérative
des Tilleuls. Pour chaque cas d'utilisation, cherche comment tricher,
bloquer ou nuire en respectant la lettre des scénarios. Rends une
liste : ce que tu fais, le scénario qui le permet, le scénario qui
devrait l'empêcher et ne le fait pas.
```

Giving a hostile role to the reviewer produces better findings than a "check for consistency." Among what this type of reading has added to the real analysis: quarantine after leaving (to prevent returning immediately under a fresh identity), validity duration of a decision (to avoid voting the same exclusion every morning), and weekly publication quota.

# What to Remember

- Named characters, always the same.
- The list before the texts; a template scenario before the other fifty.
- Require failure scenarios: the agent does not propose them alone.
- The hidden deliverable is the list of assumptions.
- Sub-agents only know what is written: it is a test of the files.
- 51 scenarios cannot be read by eye. Controls are needed: [[MU26 06 Tableau de suivi glossaire-scénarios]] and [[MU26 07 QQOQCP et CRUD]].

Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
