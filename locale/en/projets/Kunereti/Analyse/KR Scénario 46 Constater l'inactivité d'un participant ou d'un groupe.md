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
titre: 'KR Scenario 46: Detecting inactivity of a participant or a group'
type: document
themes:
- genie-logiciel
- scenarios
- workflow
- kuneagi
resume: 'Serverless deadline scenario: inactive participant demoted to observer after warning, inactive or unsuccessful group dissolved, insufficiently supported proposal withdrawn, then reactivated.'
schema_version: 1
uid: 01M7AQAB4VPS8G68VWBMMHS88V
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB4V1QAN0KZY3YJCB3VQ
empreinte_source: 4d7bfeb83b2f4f90e3a479c1d1d3b481
---
# **Detecting Inactivity of a Participant or Group**

## Summary
In KuneAgi, the server's timer would remove inactive participants and dissolve groups that no longer produced anything. Without a server, no one triggers anything on their own: deadlines are dates that everyone can read in the history. Any member can detect that a deadline has passed and request a transition, which is only valid if the dates justify it.

## Actors Involved
- **Fatou**: on the group's waiting list, she detects inactivity.
- **The inactive participant**.
- **Group authority**.
- **Group repository** and **verifier**.

## Prerequisites
- The charter sets the durations. KuneAgi's 2011 specifications proposed: thirty days of tolerated inactivity for a participant, sixty days without a new version for a group, sixty days of unsuccessful recruitment, one hundred eighty days below the support threshold for a submitted proposal, and a fifteen-day warning before each deadline.
- A contribution in the sense of activity: a modification, an amendment, a message, a bulletin.

## Scenario Steps
1. Fifteen days before the deadline, applications automatically notify the participant that they are approaching the inactivity limit: they have time to avoid it.
2. The deadline passes. Fatou, first on the waiting list, detects the inactivity and requests the participant's downgrade.
3. The verifier reads the history: no file signed by this participant since the set duration. The transition is valid.
4. The participant becomes an observer; Fatou takes their place. They can request to participate again. If the community has enabled peer review, it occurs at this point (scenario 45).
5. If the departure drops the group below its minimum number of participants, the proposal returns to the `open` state: the group recruits again, and work resumes when the threshold is reached.
6. Similarly, a group that has produced no new version during the set duration receives a warning, then may be dissolved upon request by any member: the proposal moves to the archived state.
7. A submitted proposal whose support remains below the threshold for the set duration is removed from the list of proposals to review; those who supported it are notified beforehand.
8. Nothing is lost: an archived proposal can be reactivated by a new group or resumed by copying (scenario 22).
9. If no one requests the transition, nothing happens: a dormant group does not bother anyone.
10. The same question applies to the entire community: a member who has not signed anything for a long time (ninety days without connection in the 2011 specifications) should no longer be selected for random draws or counted in quorums. To be decided in the charter.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Fa as Fatou
    participant G as Dépôt du groupe
    participant V as Vérificateur
    participant P as Participant inactif
    participant U as Autorité du groupe
    G-->>P: Avertissement, limite d'inactivité proche
    Note over G: Limite dépassée
    Fa->>G: Demande la rétrogradation
    G->>V: Demande le contrôle
    V->>V: Lit les dates de l'historique
    V-->>G: Transition légale
    U->>G: Fusionne
    G-->>P: Devient observateur
    G-->>Fa: Devient participante
```

This diagram illustrates the response to a question the server used to hide: who keeps the clock running? No one. A deadline is a verifiable fact, and it is the one with an interest in it who detects it.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
