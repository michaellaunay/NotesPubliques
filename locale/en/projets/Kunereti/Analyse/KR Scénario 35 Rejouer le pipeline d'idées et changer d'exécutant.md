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
titre: 'KR Scenario 35: Replay the Idea Pipeline and Change the Executor'
type: document
themes:
- genie-logiciel
- scenarios
- agents-ia
- gouvernance
- kuneagi
resume: 'Agent control scenario: a member replays the idea pipeline at home, publishes the observed discrepancy, and the community votes to change the executor or the model.'
schema_version: 1
uid: 01M7AK890FZZT3CQ76RSKJ536C
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK890F34DH4449M1BDK6WA
empreinte_source: 5eeaaff2afa8ca4e889ffd919c80127d
---
# **Replay the Idea Pipeline and Change the Executor**

## Summary
Fatou suspects the curator agent of misgrouping ideas since her executor changed models. The pipeline is replayable by anyone: she runs it on her machine, with her chosen model, compares her notes to the published ones, and publishes the discrepancy. The community then votes on changing the executor.

## Actors Involved
- **Fatou** : the member in control.
- **Fatou's workstation** : runs the pipeline locally.
- **Idea repository** and **community repository**.
- **Members** : they vote.

## Prerequisites
- Fatou has cloned the idea repository.
- She has a language model, local or remote.
- The pipeline instructions are published in the community repository.

## Scenario Steps
1. Fatou runs the pipeline on published contributions, without writing anything to the shared repository.
2. Her workstation produces a set of idea notes.
3. It compares them to the published set: different groupings, missing citations, missing ideas.
4. Two models never produce the same notes; Fatou looks for meaningful discrepancies. She finds one: twelve contributions about cargo bikes are not cited in any published note.
5. She publishes a message exposing the discrepancy, including the source of her own calculation.
6. She requests a vote: designate another executor, or revert to the previous model.
7. The community votes (scenario 5). The agent's note is updated: new executor, new key, old key revoked.
8. The new executor deletes the notes and recalculates them from the contributions, which haven't changed.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Fa as Fatou
    participant P as Poste de Fatou
    participant I as Dépôt d'idées
    participant C as Dépôt de communauté
    participant M as Membres
    Fa->>P: Rejoue le pipeline localement
    P->>I: Lit les contributions
    P->>P: Produit ses fiches, les compare aux publiées
    P-->>Fa: Écarts constatés
    Fa->>C: Publie l'écart et demande un scrutin
    M->>C: Votent le changement d'exécutant
    C->>C: Met à jour la fiche de l'agent
    C-->>I: Fiches recalculées par le nouvel exécutant
```

This diagram shows that changing models or executors is a voted decision, not a migration. It's only feasible because idea notes are derived and weightless: the day someone wants to vote on an idea, all this reasoning would collapse.

Use case: "Ensure Trust Without a Server." Back to analysis: [[KR Analyse]].
