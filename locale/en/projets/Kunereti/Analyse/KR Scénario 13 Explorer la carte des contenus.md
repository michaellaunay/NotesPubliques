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
titre: 'KR Scenario 13: Explore the Content Map'
type: document
themes:
- genie-logiciel
- scenarios
- obsidian
- metadonnees
- kuneagi
resume: 'Consultation scenario: navigation through the graph of relationships between contributions, ideas, proposals, and amendments, read in the file headers.'
schema_version: 1
uid: 01M7AK88X14S14MQNSCQ37D6Z9
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88X181RAAPK31MCKEFM2
empreinte_source: 89a8ee0009b6e9bd459b9bf6867c39a5
---
# **Explore the content map**

## Summary
Fatou wants to understand the origin of the proposal "Shared bikes." At her workstation, she opens the content map: contributions, ideas, proposals, copies, and amendments are linked. No one has entered these links; they are read from the file headers and from the repository history.

## Stakeholders
- **Fatou**: the member who is consulting.
- **Workstation**: Obsidian or the local portal, a simple view of cloned repositories.
- **Cloned repositories**: community, ideas, groups.

## Prerequisites
- Fatou has cloned the repositories she is interested in to her workstation.
- The local index has been rebuilt from the file headers.

## Scenario steps
1. Fatou opens the proposal "Shared bikes" on her workstation.
2. She requests the content map centered on this proposal.
3. The workstation reads the headers: ideas linked to the proposal, contributions cited by these ideas, amendments targeting its sections, copies of the repository.
4. It displays the graph, with the proposal at the center.
5. Fatou clicks on the idea "Bikes in free service" and reads the contributions it is derived from.
6. She notices a copy of the proposal, continued by another group (scenario 22), and opens it.
7. She filters the map by content type and time period.
8. She has made no changes: the consultation does not produce any files and leaves no trace outside her workstation.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant Fa as Fatou
    participant P as Poste de travail
    participant R as Dépôts clonés
    Fa->>P: Ouvre la proposition
    Fa->>P: Demande la carte des contenus
    P->>R: Lit les en-têtes et l'historique
    R-->>P: Liens de parenté
    P->>Fa: Affiche le graphe
    loop Navigation
        Fa->>P: Ouvre un nœud, filtre
        P->>Fa: Recentre la carte
    end
```

This diagram shows a scenario without writing or network: everything happens between Fatou and her local copies. No one, anywhere, knows what she has consulted.

Use case: "Collect contributions and maintain ideas." Back to analysis: [[KR Analyse]].
