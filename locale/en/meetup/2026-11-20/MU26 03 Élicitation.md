---
titre: MU26 03 Elicitation
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- capture-des-besoins
- analyse
- 2tup
- intelligence-artificielle
- claude-code
- meetup
resume: 'Elicitation of the need for Kunereti with Claude Code: the agent questions the project owner, maintains a journal of questions and hypotheses, reformulates the need, then Codex cross-checks. Reconstructed prompts and extracts of the responses.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTJM2WYZE1P5T9S7GF1098
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTJM2WWK44P97Q2NQNDCGG
empreinte_source: fd543592a66fb5cea91492a16b692d88
---
# General Note

Precise elicitation defines the need: it transforms the brief's desire ([[MU26 01 Sujet et cahier des charges]]) into a text upon which a glossary and scenarios can be built. In 2024, this step was almost skipped: the requirements document was given to ChatGPT to generate a glossary. The result defined the words in the text, not those of the profession.

By 2026, roles are reversed: **it is the agent that asks the questions**. It does so effectively for three reasons. It never tires, it does not pretend to understand, and it has no solution to defend if asked not to.

> [!note] Reconstructed Prompts
> This conversation did not occur in this form: it was imagined for the meetup. The responses, however, reflect the project's actual decisions, found in [[kunereti]] and [[KR Analyse]].

# The Opening Prompt

**Me**

```text
Nous commençons l'élicitation. Lis docs/brief.md.

Ton rôle est celui d'un analyste, pas d'un architecte.
- Ne propose aucune solution et ne commente pas celles du brief.
- Pose-moi des questions, quatre au plus à la fois, de la plus
  structurante à la moins structurante.
- Pour chaque question, dis en une ligne pourquoi ma réponse change
  le logiciel.
- Après chaque série, consigne questions et réponses dans
  docs/elicitation/journal.md, et ce que tu as dû supposer dans
  hypotheses.md.
- Arrête-toi quand tu peux décrire, sans rien inventer, qui fait quoi
  du premier contact jusqu'à une décision prise. Reformule alors le
  besoin dans besoin.md.

Commence par séparer, dans le brief, ce qui est un désir, un besoin,
une contrainte et une solution.
```

Each line serves a purpose. "No architect" prevents drifting toward Git and signatures from the second question onward. "Why does my answer change the software" eliminates polite questions. The stopping criterion prevents endless questioning.

# Excerpts from the Journal

The full journal contains about forty questions across seven series. Here are those that most significantly shifted the project.

| # | Agent's Question | Why It Matters | Response |
| --- | --- | --- | --- |
| 1 | If there is no server, is there still an administrator? | Without one, all tasks typically handled by an administrator (admitting, moderating, repairing) must be done by someone else | No. There are no privileged accounts. Roles are assigned by vote and removed by vote |
| 2 | Who decides if a person joins the community? | This is the first collective act, and no one is there to do it | Their peers: randomly selected members verify that the person is real and not already a member |
| 3 | Does the community know the identity of its members? | This determines what can be written, copied, and never deleted | No. A pseudonym only |
| 5 | When you say "an idea," does it belong to its author as text? | If so, copyright would be needed for the idea, along with duplicates and negotiated merges | No. Each person writes what they have to say; it's a contribution. An idea is what multiple contributions share; it belongs to no one |
| 6 | Who organizes contributions into ideas? | If humans do it, an additional role and process are required | The AI. It's exactly "organizing without deciding" |
| 9 | How many people write a proposal? | Writing with three hundred people doesn't work; a membership rule is needed | A small group: up to twelve, with a waiting list |
| 10 | What happens when two participants want different texts? | This is the core of the tool | Each proposes their modification with their reasoning, and the group votes between versions |
| 11 | What voting method is used? | It determines what constitutes a ballot | Majority judgment: a rating per version, the best median wins |
| 14 | And if someone refuses the result? | Without a server, it's impossible to stop them from leaving with the text | They leave with it. They copy everything and start a competing group. This is intentional |
| 17 | Is the vote secret? | A verifiable yet secret vote is a difficult problem | Not in the first version: nominative under pseudonym. To be reviewed |
| 22 | What happens if a member loses their phone? | No "forgot password" without a server | They are readmitted by their peers, as during the first membership |
| 31 | Who runs the AI if there's no server? | The AI agent is an actor; it needs a responsible party | A volunteer member or a scheduled task. Anyone should be able to redo the work and compare |

Three remarks for the audience.

- Question 5 is the most profitable of all the elicitation. It replaces one object ("the idea") with two ("the contribution," "the calculated idea"), and removes an entire form from the interface.
- Question 14 turns a risk into a function. The agent had posed it as a problem; the response turned it into a principle.
- Question 17 cannot be resolved. It goes into open-ended questions, and that is a legitimate outcome of the elicitation.

# The Reframing Prompt

**Me**

```text
Tu as atteint le critère d'arrêt. Écris docs/elicitation/besoin.md :
1. le besoin en dix lignes, sans aucun terme technique ;
2. la liste des acteurs, humains et non humains ;
3. ce qui est hors périmètre, et pourquoi ;
4. les questions restées ouvertes.
N'y mets rien qui ne soit pas dans le journal. Si tu veux ajouter
quelque chose, pose-moi d'abord la question.
```

**Claude Code** (excerpt from `besoin.md`)

> A community is a group of people deliberating under a common charter. One enters it because other members, randomly selected, attest that one is a real person. Each member is known by a pseudonym.
>
> A member writes what they have to say. An AI aggregates similar statements from multiple members into an idea, which cites its sources and belongs to no one. When an idea is supported by enough people, a member opens a working group. Up to twelve people co-write a proposal in turns: each proposes their changes with their reasons, the group votes between versions, then decides whether to publish or redo a round.
>
> A published proposal is submitted to all members, who support or reject it. Elected members decide whether it will be implemented.
>
> No one holds the data or the decision: each has a copy of everything, can work offline, and can redo the calculation of any vote themselves.

Out of scope: hosting meetings, maintaining agendas, managing subscriptions (we only observe their effect on rights). Open questions: the secrecy of the vote, the exclusion of a member, the right to erasure.

# The Counter-Reading

**Me**, to Codex

```text
Lis docs/brief.md, docs/elicitation/journal.md et besoin.md.
Tu n'as pas assisté à la conversation et c'est voulu.
1. Y a-t-il dans besoin.md une affirmation que le journal ne justifie pas ?
2. Y a-t-il deux réponses du journal qui se contredisent ?
3. Quelles questions aurait posées un juriste, un trésorier
   d'association, un membre de mauvaise foi ?
Rends une liste, sans rien corriger.
```

**Codex** (summary) finds an unjustified claim ("up to twelve": the journal says "a small group," the number comes from a later response that needs to be linked) and three questions that no one had asked:

1. Without an identity registry, what prevents an excluded or departed person from returning under another pseudonym?
2. If everyone has a copy of everything and nothing is erased, how do you respond to a member requesting the deletion of their writings?
3. Those who verify an identity or judge a report sign their opinion: are they still anonymous?

These three points now appear in [[KR Analyse]] as the places "where the transition to distributed does not happen naturally." They have no good answer; they now have a place.

# What to Remember

- The agent questions better than it guesses. Prohibiting it from proposing is the most useful instruction in the prompt.
- The journal is a deliverable. Six months later, it explains why a rule exists.
- A written hypothesis is a question asked; a dead hypothesis is a bug.
- The counter-reader is valuable because they were not present.

Next: [[MU26 04 Glossaire métier]]. Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
