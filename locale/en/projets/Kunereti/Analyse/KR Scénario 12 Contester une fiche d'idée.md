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
titre: 'KR Scenario 12: Challenge an Idea Card'
type: document
themes:
- genie-logiciel
- scenarios
- agents-ia
- kuneagi
resume: 'Challenge scenario for an idea card by a member with a poorly summarized or incorrectly merged entry: the challenge is a contribution that the curator reviews.'
schema_version: 1
uid: 01M7AK88WWJDDFZ6E9525FFJ3G
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88WWHYQHEHGGBGD7K56R
empreinte_source: 20f68e3857d860cf85cee8f16f5096aa
---
# **Challenge an Idea Card**

## Summary
Alice discovers that her contribution about cargo bike loans has been merged into the "Bike Sharing" card, which no longer mentions transporting goods. She cannot edit the card, as it belongs to no one. She says she was misunderstood, and her comment becomes a contribution that the curator reviews.

## Players Involved
- **Alice**: the member whose contribution was missummarized.
- **Mobile application**.
- **Curator agent**.
- **Idea repository**.

## Prerequisites
- An idea card cites Alice's contribution.
- Alice has synchronized the idea repository.

## Scenario Steps
1. Alice opens the idea card and finds her sentence quoted verbatim next to those of other members.
2. She notices that the card's statement does not reflect what she intended to convey.
3. She taps "Not what I said" and clarifies: "I was talking about cargo bikes for transporting equipment, not regular bikes."
4. The application publishes a signed message citing the card.
5. During the next review cycle, the curator agent reads this message as an additional contribution.
6. The agent separates the idea "Cargo Bike Loans" from the original card and attaches Alice's citations to it.
7. Alice finds her contribution cited in the new card.
8. If the disagreement persists, Alice can rerun the pipeline locally and publish the discrepancy (Scenario 35).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant A as Application mobile
    participant I as Dépôt d'idées
    participant Cu as Agent curateur
    Al->>A: Ouvre la fiche d'idée
    A->>Al: Affiche l'énoncé et les citations
    Al->>A: Signale qu'elle a été mal comprise
    A->>I: Publie le message signé citant la fiche
    Cu->>I: Lit le message au passage suivant
    Cu->>I: Scinde la fiche, rattache les citations
    Al->>I: Synchronise
    I-->>Al: Nouvelle fiche Prêt de vélos cargo
```

This diagram illustrates the desired flow envisioned by Kunereti: the author no longer defends *their* idea against a neighbor's. If misunderstood, they state it, adding a contribution rather than sparking a dispute.

Use case: "Collect contributions and maintain ideas." Back to analysis: [[KR Analyse]].
