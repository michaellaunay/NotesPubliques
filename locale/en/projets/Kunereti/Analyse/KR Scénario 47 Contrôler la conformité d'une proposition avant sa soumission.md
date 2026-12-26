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
titre: 'KR Scenario 47: Verify Compliance of a Proposal Before Submission'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- workflow
- kuneagi
resume: 'Pre-submission community verification scenario: randomly selected members verify compliance with community principles and the allocation of revisions, with a mandatory reasoned refusal.'
schema_version: 1
uid: 01M7AQAB50BRKD5W9NPAEG41FH
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB50HJZ6CZHWQF6JSKRG
empreinte_source: 106a4649d066a80a6604812266718c50
---
# **Ensure Compliance of a Proposal Before Submission**

## Summary
The group voted to publish its proposal. Before it is submitted for general support, randomly selected members check two things: whether it adheres to community principles and whether it cites the texts from which it quotes passages. They do not judge the proposal's relevance: that will be determined by tokens and the committee.

## Actors Involved
- **Randomly selected members**: the controllers.
- **Kunereti application**: prepares the review of quotations.
- **Group repository**.
- **Group participants**.

## Prerequisites
- The charter activates this control, states the community principles, and sets the number of controllers and the duration of the review (five controllers and fifteen days in the 2011 specifications).
- The group voted "publish" (scenario 21).

## Steps of the Scenario
1. The publication vote opens the review: the proposal is not yet visible to the entire community.
2. Controllers are randomly selected, excluding group participants.
3. The application compares the text against published proposals and the repository history: it flags passages taken from elsewhere and checks that their source is cited. This is a text-based calculation.
4. Each controller reads the proposal, the principles, and the quotation report.
5. They submit a signed opinion. An unfavorable opinion must cite the passage in question and the principle violated, or the quoted text without attribution.
6. At the deadline: the proposal is submitted if the majority of opinions expressed are favorable or if no one has spoken.
7. In case of rejection, the proposal returns to the group with the reasons; a new iteration can correct it.
8. Accepted, it moves to the `submitted` state and receives its first tokens (scenario 30).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Participants
    participant G as Dépôt du groupe
    participant A as Application Kunereti
    participant K as Contrôleurs tirés au sort
    M->>G: Votent la publication
    A->>A: Tire au sort les contrôleurs
    A->>G: Compare le texte, signale les reprises
    G-->>K: Proposition, principes, rapport des reprises
    K->>G: Déposent leurs avis signés
    alt Conforme ou silence
        G->>G: Proposition à l'état submitted
    else Non conforme, avis motivés
        G-->>M: Retour au groupe avec les motifs
    end
```

This diagram shows the second distributed review from the KuneAgi specifications, placed before dissemination. The obligation to cite what is quoted is already partially met by the repository history; the review focuses on manually copied content. In the 2011 specifications, a rejection would have definitively halted the proposal and dissolved the group; the return to the group retained here is more lenient, and this is a choice to be confirmed.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
