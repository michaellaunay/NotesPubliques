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
titre: 'KR Scenario 23: Merge Two Concurrent Proposals'
type: document
themes:
- genie-logiciel
- scenarios
- git
- kuneagi
resume: 'Scenario of merging two proposals originating from a common ancestor: a third group creates a unique text, which is then subjected to further iterations.'
schema_version: 1
uid: 01M7AK88YND24A0JY00CJ4MDPK
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88YNJK7F7EP5SYW8CN9N
empreinte_source: bb0ac27ae6498f0332847f83188c20ae
---
# **Merge Two Competing Proposals**

## Summary
Two competing proposals on bicycles have been published and share support. Émile proposes merging them. He opens a merge group from the two repositories, which share a common ancestor: identical sections are retained, divergent sections are presented side by side and become competing amendments, resolved by voting.

## Actors Involved
- **Émile**: the member who initiates the merge.
- **Kunereti Application**.
- **The two original repositories**.
- **Merge group repository**.
- **Participants of the merge group**.

## Prerequisites
- Both proposals share a common ancestor (scenario 22) or the same document template.
- Émile participates in fewer than five groups.

## Scenario Steps
1. Émile opens one of the two proposals and selects "Merge with Another Proposal."
2. He designates the second proposal. The application compares the two repositories from their common ancestor.
3. It creates a new merge repository: identical sections are retained as-is.
4. For each divergent section, it keeps the ancestor text and creates two amendments, one per version, assigned to their respective original groups.
5. The merge group is established; participants from both groups are invited to join, up to a maximum of twelve.
6. The group works in amendment mode: competing versions are voted on using majority judgment, including the original text (scenarios 19 and 20).
7. The merged proposal then follows the standard cycle until publication vote.
8. The two original proposals remain accessible; their groups decide independently whether to archive them or not.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant E as Émile
    participant A as Application Kunereti
    participant D as Deux dépôts d'origine
    participant N as Dépôt de fusion
    participant M as Participants
    E->>A: Demande la fusion de deux propositions
    A->>D: Compare depuis l'ancêtre commun
    A->>N: Reprend les sections identiques
    A->>N: Crée un amendement par version divergente
    M->>N: Rejoignent le groupe de fusion
    M->>N: Votent les versions concurrentes
    N-->>M: Proposition fusionnée
```

This diagram shows that the 2017 recommendation, "multiple small groups competing on the same topic, possibly to be merged by another group," has become a routine operation between two repositories. The machine prepares the comparison; participants make the final decision.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
