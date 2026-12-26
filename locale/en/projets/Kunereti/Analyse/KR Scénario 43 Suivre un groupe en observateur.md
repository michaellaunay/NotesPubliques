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
titre: 'KR Scenario 43: Follow a Group as an Observer'
type: document
themes:
- genie-logiciel
- scenarios
- workflow
- kuneagi
resume: 'Observer Scenario: A member follows a working group without participating, reads the text and amendments, contributes arguments to the debate, without voting.'
schema_version: 1
uid: 01M7AQA2F8VX5DZ79BE9XCC8MQ
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2F81BC8NFCY0JQCE0WC
empreinte_source: 798a11308bad0ecb6303efac086673e5
---
# **Follow a group as an observer**

## Summary
Émile is interested in the proposal "Shared bikes" but does not want, or cannot, join the group. He follows it as an observer: he reads the text, amendments, and discussions, provides arguments that the group freely considers, and is notified of each new version. He does not vote.

## Actors involved
- **Émile** : the observer.
- **Mobile application**.
- **Group repository**.
- **Group participants**.

## Prerequisites
- Émile is a member.
- The group repository is readable by him (group open to the community).
- Observers are unlimited; anyone on the waiting list is an observer.

## Scenario steps
1. Émile opens the proposal and taps "Follow".
2. His application adds the group repository to his followed repositories. This choice is not recorded anywhere else.
3. He reads the current text, submitted amendments, and their justifications.
4. He writes a message on a section: information the group had not considered. His message is signed; applications display it as coming from an observer.
5. Participants consider it, or not.
6. Once the proposal is submitted to the community, Émile can provide more structured feedback: state which modification would make him support it, or withdraw his support.
7. He is notified of each new version and of every new vote, which he does not participate in.
8. If he wants to have more influence, he requests to join (scenario 15).

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant E as Émile
    participant A as Application mobile
    participant G as Dépôt du groupe
    participant M as Participants
    E->>A: Touche Suivre
    A->>G: Ajoute le dépôt aux dépôts suivis
    G-->>A: Texte, amendements, discussions
    E->>A: Écrit un argument sur une section
    A->>G: Envoie le message signé
    M->>G: Lisent le message de l'observateur
    G-->>A: Nouvelle version
    A->>E: Alerte
```

This diagram shows the observer role as specified in KuneAgi. It resolves a tension within small groups: twelve people decide, but everyone can see and contribute to the discussion.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
