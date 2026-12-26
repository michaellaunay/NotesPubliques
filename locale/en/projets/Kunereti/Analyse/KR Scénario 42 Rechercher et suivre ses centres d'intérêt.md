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
titre: 'KR Scenario 42: Search and track your interests'
type: document
themes:
- genie-logiciel
- scenarios
- metadonnees
- obsidian
- kuneagi
resume: 'Search scenario: sorting and filtering of content, saved queries as interests, locally calculated alerts when new content matches those interests.'
schema_version: 1
uid: 01M7AQA2F4NSCT26QPHG00RB50
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2F4DX0QXQ9JFGPPVCXK
empreinte_source: 536d551865e92a3999d23afbaede5282
---
# **Search and Track Your Interests**

## Summary
Bob searches for what has been discussed about parking. He queries the index his application maintains on his phone, sorts the results, filters them, and then saves his search as an interest. From now on, his application will alert him when an idea, call, or working group responds to it.

## Actors Involved
- **Bob**: the member.
- **Mobile application**: maintains the local index.
- **Followed repositories**.

## Prerequisites
- Bob has synchronized the community's repositories.
- The local index was built from file headers.

## Scenario Steps
1. Bob enters "parking" in the search bar.
2. The application queries its local index and displays ideas, proposals, questions, and messages discussing it.
3. Bob sorts by date, support, or title.
4. He filters by content type, period, author, call for ideas, or status.
5. He saves the search as an interest, "Parking and Bikes".
6. He chooses to be notified about new working groups and submitted proposals that address it.
7. At each synchronization, the application replays its interests against new content and adds the results to its notifications (scenario 25).
8. The search and interests remain on Bob's phone.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Application mobile
    participant X as Index local
    participant R as Dépôts suivis
    B->>A: Recherche un mot
    A->>X: Interroge l'index
    X-->>A: Contenus correspondants
    B->>A: Trie et filtre
    B->>A: Mémorise la recherche comme centre d'intérêt
    A->>R: Synchronise, plus tard
    A->>X: Rejoue les centres d'intérêt sur les nouveautés
    A->>B: Alerte, un groupe de travail s'ouvre
```

This diagram illustrates the "interests" from the 2011 specifications, which were already saved queries. The difference is their location: they are no longer on a server, so no one can compile a portrait of Bob's curiosities.

Use case: "Collect contributions and maintain ideas." Back to analysis: [[KR Analyse]].
