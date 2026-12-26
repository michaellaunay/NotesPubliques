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
titre: 'KR Scenario 34: Contest an Election'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- securite
- kuneagi
resume: 'Error scenario: a ballot is wrongly rejected at closing; the voter provides proof, a randomly selected jury cancels the election, which is reopened.'
schema_version: 1
uid: 01M7AK890A17PA7V0YK5WGZK7G
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK890AWQN752E88EM7RBK1
empreinte_source: 6b9b398c83325e56b8828d0629e50b4c
---
# **Challenging a Vote**

## Summary
Bob cast his vote on time, but his ballot does not appear in the frozen list at closure. There is no shared clock or central ballot box to resolve disputes. Bob provides evidence: his signed ballot and the history of his copy. A randomly selected jury examines the challenge and voids the vote, which is reopened.

## Key Participants
- **Bob**: the voter excluded from the count.
- **Jury**: members selected at random.
- **Group Deposit**.
- **Group Authority**.

## Prerequisites
- A vote has been closed and counted.
- Bob holds a signed ballot for this vote, missing from the frozen list at closure.
- The charter specifies the challenge window.

## Scenario Steps
1. Bob, by replaying the count, notices his ballot was not counted.
2. He submits a signed challenge: his ballot, and the history of his copy showing it was sent before closure.
3. The result merge is suspended during the challenge window.
4. A verifiable random jury is selected, excluding participants if the community size allows.
5. The jury examines the evidence: the ballot is valid, and its absence could have changed the outcome.
6. Jurors submit signed opinions; a majority voids the vote.
7. The vote transitions to the `void` state. A new vote is opened for the same candidates with the same electorate.
8. If the ballot could not have changed the outcome, the jury could have maintained the vote by having it recorded.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant G as Dépôt du groupe
    participant J as Jury tiré au sort
    participant U as Autorité du groupe
    B->>B: Rejoue le dépouillement, bulletin absent
    B->>G: Dépose la contestation et ses preuves
    Note over G: Fusion du résultat suspendue
    G-->>J: Jury désigné par tirage au sort
    J->>G: Examinent bulletin et historique
    J->>G: Déposent leurs avis signés
    alt Contestation fondée
        G->>G: Scrutin à l'état void
        U->>G: Ouvre un nouveau scrutin
    else Contestation rejetée
        U->>G: Fusionne le résultat initial
    end
```

This diagram illustrates Kunereti's response to the lack of a shared clock: closure freezes a list, and those wrongly excluded have publishable evidence. It is heavier than a central timestamp, but this is the price of its absence.

Use case: "Ensuring Trust Without a Server." Back to analysis: [[KR Analyse]].
