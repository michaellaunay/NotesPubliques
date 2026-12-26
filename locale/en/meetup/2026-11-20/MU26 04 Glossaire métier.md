---
titre: MU26 04 Business Glossary
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- glossaire
- intelligence-artificielle
- claude-code
- meetup
resume: 'Creation of the Kunereti business glossary using Claude Code from the elicitation journal: entry writing rules, eliminating synonyms and double meanings, review by Codex, and update rule.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTJM3B8GAM6K3HY41J128F
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTJM3BHT19D6K1BCW46SY0
empreinte_source: 8f910a880e826390b18bfc93cbacecbc
---
# General Note

The business glossary fixes the terms before writing the scenarios. It serves three times: for humans, who stop arguing over words; for the scenarios, which only use it; and later for the code, whose class and field names will derive from it.

With an agent, it serves a fourth time. This is **the most cost-effective context** we can provide: a few pages it rereads at each session, preventing it from calling the same thing three different ways across three files.

In 2024, the glossary produced by ChatGPT defined "Markdown," "Git," and "HTML" ([[MU Glossaire métier]]): the terms from the requirements document, which everyone knew. The 2026 glossary is drawn from the elicitation log and defines the terms that carry **rules**.

> [!note] Reconstructed Prompts
> The prompts were imagined for the meetup. The cited entries are from the actual glossary: [[KR Glossaire métier]], 69 terms at the time of the first tracking table, 74 after its correction.

# The Prompt

**Me**

```text
Écris docs/analyse/glossaire.md à partir de docs/elicitation/journal.md
et de besoin.md. Rien d'autre ne fait source.

Une entrée, c'est :
- un terme au singulier, tel qu'un membre du collectif le dirait ;
- une définition en une à trois phrases, qui dit ce que c'est ET la
  règle qui s'y attache (qui le crée, combien, ce qui le distingue) ;
- aucun mot technique, sauf s'il sera visible de l'utilisateur.

Avant d'écrire, donne-moi trois listes :
1. les mots que j'ai employés l'un pour l'autre dans le journal ;
2. les mots que j'ai employés dans deux sens différents ;
3. les mots dont tu as besoin et que je n'ai jamais définis.
Je tranche, puis tu écris.
```

The three lists are the real work. Writing the definitions comes afterward, and it's easy.

# What the Three Lists Produced

**Synonyms.** The log alternated between "turn," "cycle," and "iteration"; between "copy" and "fork"; between "vote," "scrutiny," and "ballot." Decisions: *iteration* is the term, *cycle* is noted as a synonym; *personal copy* is the term, *fork* its technical name in parentheses. For the vote, there wasn't too much wording but two objects being confused: *scrutiny* defines a vote (the question, candidates, voters, dates), while *ballot* is the vote of a member.

**Double meanings.** The agent found two.

- *Verifier* referred both to the member randomly selected to verify an identity and to the program controlling the writes. We kept the word and wrote both meanings in the same entry, so no one would silently confuse them.
- *Idea* referred to what a member writes and what the AI extracts from it. This is question 5 from the elicitation: *contribution* for the first, *idea* for the second.

**Missing terms.** The agent needed a word for the exact version of a text on which a vote is cast (this will be *fingerprint*), and a word for what an AI produces that can be recalculated (this will be *derived object*). The second became a project rule: a derived object carries no weight in decisions.

# Excerpt from the Glossary

> - **Contribution**: What a member has to say: a comment, a need, a critique, a question. Personal, signed, frozen at publication.
> - **Idea (idea sheet)**: A sheet drafted by the curator agent from all contributions saying the same thing. It cites its sources word for word. It belongs to no one and has no decision-making power.
> - **Amendment**: One or more correlated modifications, grouped by a single intention and justified by their author.
> - **Scrutiny**: The definition of a vote: the question, candidates, the frozen list of voters, dates, quorum, method.
> - **Ballot**: The vote of a member: a signed file, one per voter.
> - **Token**: A mark of support or opposition a member places on published content. Each member has seven; when all are placed, one must be taken back to place elsewhere.
> - **Verifier**: Two meanings to distinguish. *Verifier member*: a member randomly selected to verify a candidate's identity. *Verifier* in general: the control scripts, hosted outside repositories, that reject any malformed, unsigned, or illegal write.

A good entry carries a rule. "Each member has seven" is already an requirement; "one per voter" is already an integrity constraint. A definition that teaches nothing to the developer is a dictionary definition, and the agent will produce it willingly if not asked for something else.

# Counter-reading

**Me**, at Codex

```text
Lis docs/analyse/glossaire.md, puis docs/elicitation/journal.md.
Pour chaque entrée, réponds à trois questions :
- la définition emploie-t-elle un terme qui n'est pas lui-même défini ?
- contredit-elle une réponse du journal ?
- deux entrées disent-elles la même chose ?
Rends un tableau : entrée, problème, passage du journal.
```

**Codex** (summary) flags circular definitions (*participant* defined by *working group*, which itself is defined by *participants*: acceptable, but to be noted) and terms used in definitions without being defined, such as *mention*, which is used to define majority judgment. The latter point remains open: the tracking table will find it ([[MU26 06 Tableau de suivi glossaire-scénarios]]).

# Keeping the glossary alive

The glossary is not finished when it is written. The instruction in `AGENTS.md` ("only use glossary terms in a scenario") makes it grow with the scenarios: when fourteen scenarios were added to the real analysis, their terms entered with them (observer, quarantine, interest center, discussion event...).

**Me**, for each new batch of scenarios

```text
Avant de rendre la main : liste les termes que tu as employés dans
les scénarios que tu viens d'écrire et qui ne sont pas dans le
glossaire. Pour chacun, propose soit une entrée, soit le terme du
glossaire qu'il aurait fallu employer. N'ajoute rien sans mon accord.
```

# What to remember

- The glossary is derived from elicitation, not from the brief.
- Ask for synonyms, double meanings, and gaps before definitions.
- An entry carries a rule.
- A word with two meanings that is kept signals this within the entry itself.
- The glossary is the agent's permanent context: that is why it must remain short and precise.

Next: [[MU26 05 Scénarios]]. Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
