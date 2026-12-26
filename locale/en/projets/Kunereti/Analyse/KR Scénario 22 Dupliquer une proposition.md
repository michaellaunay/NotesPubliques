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
titre: 'KR Scenario 22: Duplicate a Proposal'
type: document
themes:
- genie-logiciel
- scenarios
- git
- decentralisation
- kuneagi
resume: 'Scenario for duplicating a proposal by copying the group''s repository: a fresh start on existing work, or separate continuation after a disagreement.'
schema_version: 1
uid: 01M7AK88YF4ZNWCCFA01EM7HK2
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88YFJT5HJJ8BJBF29TXW
empreinte_source: a78c08981fd318294674c953d7e92262
---
# **Duplicate a Proposal**

## Summary
Fatou does not share the direction taken by the group "Shared Bikes," which has excluded paid rentals. She does not block anyone: she copies the group's repository, including its entire history, and opens a competing group. Both proposals will be submitted for support from everyone.

## Actors Involved
- **Fatou**: the member who duplicates.
- **Kunereti Application**.
- **Original Group Repository**.
- **New Repository**: the copy.
- **Community Repository**.

## Prerequisites
- Fatou is a member and participates in fewer than five groups.
- The original repository is readable to her.

## Scenario Steps
1. Fatou opens the proposal and selects "Start from a Copy."
2. The application copies the repository: text, history, amendments, messages, votes. The authorship of each sentence remains recorded.
3. Fatou gives a new title: "Shared Bikes for Solidarity Rentals."
4. The application creates a new notice with a new identifier, citing the original proposal and the version it is based on.
5. Participants and votes from the old group are not carried over: the new group starts with Fatou alone.
6. The new repository is published and listed in the community repository (scenario 14).
7. The content map now shows both proposals and their common ancestor.
8. Each group continues its iterations; community members will arbitrate using their tokens.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Fa as Fatou
    participant A as Application Kunereti
    participant O as Dépôt d'origine
    participant N as Nouveau dépôt
    participant C as Dépôt de communauté
    Fa->>A: Choisit Partir d'une copie
    A->>O: Copie le dépôt et son historique
    A->>N: Crée la nouvelle notice, cite l'origine
    A->>N: Inscrit Fatou comme participante
    A->>C: Propose le recensement
    C-->>Fa: Deux propositions concurrentes visibles
```

This diagram illustrates the right to exit: the fork, a metaphor borrowed from free software in 2017, has become the mechanism itself. Work is never lost, and a group in disagreement does not block itself.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
