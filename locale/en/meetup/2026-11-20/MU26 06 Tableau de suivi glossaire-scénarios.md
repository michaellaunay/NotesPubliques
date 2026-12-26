---
titre: MU26 06 Tracking Table Glossary-Scenarios
aliases:
- Matrice de traçabilité glossaire-scénarios
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- glossaire
- scenarios
- suivi
- intelligence-artificielle
- claude-code
- meetup
resume: 'Tracking table indicating in which scenarios each term of the Kunereti glossary is used: script-generated prompt, calculated extract on 69 terms and 51 real scenarios, anomaly analysis (terms never used, used everywhere, missing from the glossary), counting pitfalls, and summary of the correction pass.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTQC806K2HRZEX75SW2EWC
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTQC80MPZV03BTH6GYBA8P
empreinte_source: 6a34b3b558336f652c82062d3bf19b67
---
# What the table is for

The tracking table cross-references the glossary terms with the scenarios: one line per term, one column per scenario, with a mark when the scenario uses the term. It is a simplified traceability matrix.

It answers four questions that a review cannot handle at the scale of 69 terms and 51 scenarios:

| What we observe | What it means |
| --- | --- |
| A term does not appear in any scenario | It is unnecessary, or a scenario is missing, or the scenarios describe it differently |
| A term appears in only one scenario | Local notion: to be verified, often legitimate |
| A term appears in almost all scenarios | Too general to distinguish anything, or a central notion to define carefully |
| A word appears in multiple scenarios but is not in the glossary | A forgotten business term |

Later, the same table indicates which scenarios to review when changing the definition of a term. This is its regular use.

# The prompt

**Rule: do not ask a model to count.** An agent asked "in which scenarios does the word 'scrutiny' appear" will answer from memory, confidently, and make a few mistakes. We ask it to write the program that counts.

**Me**

```text
Écris scripts/suivi_glossaire.py et la cible `make suivi`.
Le script lit docs/analyse/glossaire.md (un terme par entrée en gras)
et docs/analyse/scenarios/*.md, et génère docs/analyse/suivi.md :

1. un tableau : un terme par ligne, le nombre de scénarios qui
   l'emploient, puis leurs numéros ;
2. les termes employés nulle part ;
3. les termes employés dans un seul scénario ;
4. les termes employés dans plus des trois quarts des scénarios ;
5. les mots ou groupes de mots présents dans au moins quatre
   scénarios, absents du glossaire, et qui ne sont pas des mots
   courants : candidats à une entrée.

Le fichier généré commence par un avertissement : ne pas modifier à
la main. Montre-moi d'abord le résultat sur trois termes, que je
vérifie à la main, avant de le lancer sur tout.
```

The last sentence is the most important. A script written by an agent is just like any other program: it should be tested on a case where the answer is known.

# Extract from the result

The numbers below are calculated on the actual files of this repository ([[KR Glossaire métier]] and the 51 files `KR Scénario`), by searching for the term at the start of a word, ignoring case. The table is reduced to the nominal path of a proposal: scenarios 8 (contribution), 11 (ideas), 14 (group), 18 (amendment), 19 (vote), 20 (counting), 21 (closure), 30 (support), and 31 (opinion).

| Term | Total over 51 | 8 | 11 | 14 | 18 | 19 | 20 | 21 | 30 | 31 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Contribution | 14 | ● | ● | | | | | | | |
| Idea | 16 | ● | ● | ● | ● | | | | | |
| Mature idea | 2 | | ● | ● | | | | | | |
| Working group | 19 | | ● | ● | ● | ● | ● | ● | | |
| Proposal | 27 | | ● | ● | ● | ● | ● | ● | ● | ● |
| Section | 13 | | | ● | ● | | ● | | | |
| Amendment | 18 | | ● | ● | ● | ● | ● | ● | | |
| Footprint | 12 | | ● | | ● | | ● | ● | | |
| Scrutiny | 21 | | | | | ● | ● | ● | | |
| Ballot | 14 | | | | | ● | ● | ● | | |
| Majority judgment | 5 | | | | | ● | ● | | | |
| Counting | 8 | | | | | ● | ● | ● | | |
| Co-signature | 1 | | | | | | ● | | | |
| Quorum | 6 | | | ● | | | ● | | | |
| Token | 13 | | | | | | | | ● | ● |
| Steering committee | 5 | | | | | | | | ● | ● |
| Opinion | 9 | ● | | | | | | | | ● |

Reading diagonally, the table tells the journey: contribution becomes idea, idea becomes group and proposal, proposal receives amendments, amendments go to scrutiny, and tokens arrive only at the end. When the diagonal breaks, something should be examined.

# What the table found

**Three terms defined and counted at zero.** "Verifiable random draw," "Member status," and "Validity period of a decision" do not appear in any scenario in this form. For the first, the difference is real: the concept is everywhere ("random draw" or "verifiable random draw" appears in nine scenarios), but the glossary names it one way and the scenarios another. A choice must be made, or the variant declared. For the other two, it's the counting that's wrong: see the pitfalls below.

**Nine terms used in only one scenario**, including "Citizenship" (scenario 3), "Sealed ballot" (5), "Catalog link" (7), "Co-signature" (20), "Quarantine" (38). Most are legitimate: a notion, a scenario. "Co-signature" deserves a closer look: the glossary states that without it a result is invalid, and only one scenario mentions it.

**A term everywhere.** "Deposit" appears in 51 scenarios. It doesn't distinguish anything; it's its three species (community deposit, idea deposit, group deposit) that should be followed.

**Terms missing from the glossary.** "Mention" appears in eight scenarios and is used to define majority judgment, without having an entry: Codex had flagged this during the glossary's proofreading ([[MU26 04 Glossaire métier]]), and the table confirms it with numbers. Similarly, "notice" (six scenarios), "member card" (five), "certificate" (four).

# The pitfalls of counting

The table is calculated, so it's accurate regarding what it counts. The question remains: what is it counting? The first version of the script provided three examples, all instructive.

- **"Participant" in 51 out of 51 scenarios.** The number was incorrect: each scenario contains a Mermaid sequence diagram, whose keyword is `participant`. Ignoring code blocks, the term drops to 22 scenarios. This is precisely the kind of case where you verify three terms manually before trusting the rest.
- **"Opinion" in scenario 8.** In the glossary, an opinion is the decision of the steering committee. In scenario 8, the word refers to the opinion of three randomly selected members on a contribution. The box was checked in error, or rather, it reveals that the scenario uses a glossary term in its common sense, which the instruction prohibited.
- **Plurals and inflections.** "Member status" and "Validity period of a decision" were counted as zero. Scenario 40 actually writes "member statuses," and scenario 44 writes "validity period of the decision." Both terms are used correctly. The first reading of the table had categorized them as unnecessary terms: it was only when opening the scenarios to correct them that we realized there was nothing to correct. A zero is verified just like a 51.
- **Variants.** "Randomly selected" does not contain "verifiable random selection." A text search doesn't recognize synonyms or inflections. We address this by adding variants to each glossary entry, not by asking the model to "understand": the result must remain reproducible.

# The correction prompt

**Me**

```text
Lis docs/analyse/suivi.md. Pour chaque anomalie des sections 2 à 5,
propose une et une seule action parmi :
- supprimer l'entrée du glossaire ;
- ajouter une variante à l'entrée ;
- corriger le ou les scénarios (dis lesquels) ;
- ajouter une entrée ;
- ne rien faire, et dis pourquoi.
Rends un tableau. Ne modifie rien : je coche, puis tu appliques et
tu relances `make suivi`.
```

# What to remember

- The table is generated; it isn't written, edited, or adjusted.
- The agent writes the script, the human verifies three lines manually.
- Anomalies are the product of: zero, one, everywhere, and outside the glossary.
- A surprising number is first a question about counting, whether it's too high or zero.
- The loop is short: correct the glossary or scenarios, rerun, reread.

# After correction

The anomalies above are those of the files as of the morning of November 20, 2026. They were addressed the same day, providing a complete example of the loop.

| Anomaly | Action taken | Result |
| --- | --- | --- |
| "Mention", "notice", "member card", "certificate", "safety phrase" not in glossary | Add five entries | The glossary grows from 69 to 74 terms; the five are used in (6, 6, 5, 3, and 2 scenarios) |
| "Mention" also used in common language (e.g., "a role is a mention in the card", "a summary displayed 'under the mention'") | Correct scenarios 6, 26, and 29; reserve the term for voting in the glossary | The six scenarios still using the term all refer to majority judgment |
| "Opinion" used for the committee, but also for verifiers, moderators, and jurors | Declare two meanings in the entry, as done for "Verifier" | No scenario needs rewriting: the glossary was simply too narrow |
| "Verifiable random draw" never used as such | Add the variant "randomly drawn" to the entry | The term is no longer at zero |
| "Member status", "Validity period of a decision" at zero | Do nothing | False alerts from counting |
| "Deposit" everywhere, "Co-signature" in only one scenario | Do nothing | "Deposit" is legitimate; co-signature actually appears in six scenarios as "co-signed" |

Three lessons from this pass.

- Of the six rows in the table, only one required changes to scenarios. Most often, the glossary was lagging behind them.
- Two out of six rows were, in whole or in part, artifacts of counting. The table indicates where to look; it does not dictate conclusions.
- The decision "do nothing" is also documented. Without it, the same anomaly would be re-examined at every table generation.

> [!warning] Actual state
> Corrections were made by an agent and await review: the affected Kunereti cards reference `metadata_verifiees: false`. The script used still does not recognize plurals or inflections.

Next: [[MU26 07 QQOQCP et CRUD]]. Back to support: [[MU26 00 Développer avec Claude Code et Codex]].
