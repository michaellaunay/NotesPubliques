---
statut: a-relire
para: projet
domaines:
- recherche
auteurs:
- Michaël Launay
confidentialite: publique
publication:
- notes-publiques
rag: true
titre: 'KR Scenario 41: Moderate a Contribution Before Publication'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- securite
- kuneagi
resume: 'Pre-publication moderation scenario, charter option: all new contributions are submitted to three randomly selected members, who assess only the form; implicit approval by deadline, mandatory reasoned refusal.'
schema_version: 1
uid: 01M7AQA2EZKBH54025HNM0MYJ8
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2EZ736FMCSJQVGKEKK7
empreinte_source: 5442c3a7c7ac8f04d360c5221ff17bf3
---
# **Moderate a contribution before publication**

## Summary
The Tilleuls Charter stipulates that all new content is reviewed before being displayed. Chloe's contribution is submitted to three randomly selected members. They do not judge the content's substance, only whether it respects people and the Charter. If they say nothing, the contribution is published. A rejection must cite the relevant passage and the rule violated.

## Stakeholders
- **Three randomly selected members**: the moderators.
- **Chloe**: the author.
- **Kunereti application**.
- **Idea repository**.

## Prerequisites
- The Charter enables pre-publication moderation and specifies the number of moderators (three in KuneAgi) and the duration (fifteen days in the 2011 specifications, seven days in KuneAgi in 2017).
- Chloe has just published a contribution (Scenario 8).

## Scenario steps
1. Chloe's contribution enters the repository in the "pending moderation" state. Applications display it only to the author and the moderators.
2. Three moderators are randomly selected in a verifiable manner (as in Scenario 3), excluding the author.
3. They are notified; a reminder reaches them before the deadline.
4. Each reads the contribution and submits a signed opinion: compliant or non-compliant.
5. A "non-compliant" opinion is accepted only if it cites the relevant text excerpt and the Charter excerpt it violates.
6. At the deadline, or as soon as all three have responded: the contribution is rejected if a majority of opinions are unfavorable; otherwise, it is published, including if no one has expressed an opinion.
7. Chloe is notified of the result and, in case of rejection, the reasons. Opinions are public; moderators are identified as "Moderator 1, 2, 3".
8. A rejected contribution remains in the history but is not displayed. Chloe can publish a new version.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant I as Dépôt d'idées
    participant A as Application Kunereti
    participant Mo as Modérateurs tirés au sort
    Ch->>I: Publie une contribution
    Note over I: En attente de modération
    A->>A: Tire au sort trois modérateurs
    I-->>Mo: Notification
    Mo->>I: Déposent leurs avis signés
    alt Majorité défavorable, avis motivés
        I->>I: Contribution refusée
        I-->>Ch: Refus et motifs
    else Majorité favorable ou silence
        I->>I: Contribution affichée à tous
        I-->>Ch: Contribution publiée
    end
```

This diagram illustrates KuneAgi's distributed moderation, distinct from reporting, which occurs afterward (Scenario 28). Silence here constitutes approval, whereas it constitutes rejection for admission (Scenario 3): doubt favors expression, not the entry of an unknown. The question remains: how to identify moderators by number when their opinions are signed, and what to do in case of a tie.

Use case: "Collect contributions and manage ideas." Return to analysis: [[KR Analyse]].
