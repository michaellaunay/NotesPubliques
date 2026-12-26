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
titre: 'KR Scenario 15: Join or Leave a Working Group'
type: document
themes:
- genie-logiciel
- scenarios
- workflow
- kuneagi
resume: Scenario for entering a working group limited to twelve participants, with a waiting list, and a participant leaving.
schema_version: 1
uid: 01M7AK88XBKT40F49A5MRA372X
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88XB9GBKHSX6JC8DFNSM
empreinte_source: 27c74ac8f3977cb6f352b121b962bfbd
---
# **Join or Leave a Working Group**

## Summary
Bob joins the group "Shared Bikes." Chloe arrives when the group already has twelve participants: she signs up for the waiting list. When a participant leaves the group, the first person on the waiting list takes their place.

## Actors Involved
- **Bob and Chloe**: members who want to participate.
- **Mobile application**.
- **Group repository**: holds the list of participants and the waiting list.

## Prerequisites
- The group is listed in the community (scenario 14).
- Bob and Chloe each participate in fewer than five groups.
- The charter sets the maximum group size at twelve.

## Scenario Steps
1. Bob opens the proposal and taps "Join."
2. The application checks that there is still space and that Bob has not reached his limit of five groups.
3. It deposits Bob's signed participation form in the group repository. Bob can now write and vote in the group.
4. Later, Chloe opens the same proposal. The group is full: the button reads "Sign up for the waiting list."
5. Chloe signs up; her form is deposited with her position. She can read and discuss, but not vote.
6. A participant leaves the group: they deposit their signed withdrawal. Their past work remains in the history.
7. Chloe, first on the list, becomes a participant.
8. If a vote is ongoing, the electorate does not change: Chloe will vote in the next round.
9. If the group has chosen to control its composition, the entry of a new participant is first submitted to a group vote (scenario 44). While waiting for a spot, Chloe follows the group as an observer (scenario 43).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant G as Dépôt du groupe
    participant Ch as Chloé
    participant P as Participant sortant
    B->>G: Demande à participer
    G-->>B: Place libre, participation enregistrée
    Ch->>G: Demande à participer
    G-->>Ch: Groupe complet
    Ch->>G: S'inscrit sur la liste d'attente
    P->>G: Dépose son retrait signé
    G-->>Ch: Chloé devient participante
```

This diagram illustrates the small group rule inherited from Nova-Ideo. It is not an arbitrary setting: twelve people writing in the same repository get along, while a hundred step on each other's toes. Those who cannot find a spot can also leave from a copy (scenario 22).

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
