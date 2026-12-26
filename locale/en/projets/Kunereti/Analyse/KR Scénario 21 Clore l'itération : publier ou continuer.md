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
titre: 'KR Scenario 21: Close the Iteration: Publish or Continue'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- workflow
- kuneagi
resume: 'End-of-iteration scenario: the group votes to publish the proposal or proceed with a new iteration, for which they then select the duration and working method.'
schema_version: 1
uid: 01M7AK88YA3YYG25NQQKHKNCDX
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88YA3T7HATANG76V212H
empreinte_source: 67bc8637e0c5e56af16915c1207d0b8b
---
# **Close the Iteration: Publish or Continue**

## Summary
Amendments are processed and the new version is produced. The group votes: submit the proposal to the entire community, or start another round. If continuing, they also vote on the duration of the next iteration and its working mode.

## Actors Involved
- **Participants** of the group.
- **Mobile application**.
- **Group repository**.
- **Community repository**: receives the state of the submitted proposal.

## Prerequisites
- The proposal is in the `publication_vote` state.
- The version submitted for voting is identified by its hash.

## Scenario Steps
1. Each participant receives three questions: publish or continue; duration of the next iteration; working mode (wiki, validation, amendments).
2. The application reminds participants of the hash of the version under consideration for the publication vote.
3. Each participant votes; ballots are signed files.
4. At closure, the three votes are counted and co-signed (scenario 20).
5. If "continue" wins: the proposal returns to `in_work`. The chosen duration and mode are recorded in the notice and covered by the signature that opens the new iteration.
6. If "publish" wins: the proposal moves to `submitted`. Responses to the other two questions are irrelevant.
7. The group's entry in the community repository is updated: the proposal becomes visible to all members, who can support or reject it (scenario 30).
8. The application reminds those continuing of the new iteration's deadline.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Participants
    participant G as Dépôt du groupe
    participant C as Dépôt de communauté
    G-->>M: Trois votes de fin d'itération
    M->>G: Déposent leurs bulletins signés
    G->>G: Clôture et dépouillement
    M->>G: Co-signent les résultats
    alt Continuer
        G->>G: Retour à in_work, durée et mode inscrits
        G-->>M: Nouvelle itération ouverte
    else Publier
        G->>G: Passage à submitted
        G->>C: Met à jour l'entrée du groupe
        C-->>M: Proposition soumise à la communauté
    end
```

This diagram illustrates *timeboxing* from agile methods: short cycles prevent stagnation, and participants—not the tool—determine the pace and method.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
