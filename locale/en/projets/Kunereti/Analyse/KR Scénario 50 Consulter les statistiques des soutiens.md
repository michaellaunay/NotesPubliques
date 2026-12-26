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
titre: 'KR Scenario 50: View Support Statistics'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- metadonnees
- kuneagi
resume: 'Scenario for consulting statistics: evolution of support over time, seasonality, voting participation, upcoming deadlines, all calculated locally from the files.'
schema_version: 1
uid: 01M7AQAB5G46DHX4565T0BCZSA
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB5GH6XVNWQ0F2K72H4E
empreinte_source: 26b5e8fbec874d61f9bf48431c23bd30
---
# **View Support Statistics**

## Summary
Before the committee meeting, Émile checks how support has evolved. There is no dashboard maintained by a server: his application calculates statistics from the token, ballot, and contribution files it has synchronized. Any member can perform the same calculations and should arrive at the same figures.

## Key Actors
- **Émile**: the member who is viewing.
- **Workstation**.
- **Cloned repositories**.

## Prerequisites
- Émile has synchronized the community repository.
- Statistics are open to all members.

## Scenario Steps
1. Émile opens "Statistics" on his workstation.
2. The workstation processes the token files, including their dated deposits and withdrawals.
3. It displays, for each submitted proposal, the curve of its support and opposition.
4. Émile selects the time period: snapshot, three months, twelve months. Over twelve months, the bike proposal rises to the top.
5. He reviews participation: number of contributions per call, participants per group, participation rate in votes.
6. He reviews upcoming deadlines: iteration ends, vote and call closures.
7. He exports a table for the committee meeting.
8. None of these figures reveal more than what is already public in the repositories; however, their correlation can provide significant insights about a member, even under a pseudonym.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant E as Émile
    participant P as Poste de travail
    participant R as Dépôts clonés
    E->>P: Ouvre les statistiques
    P->>R: Lit jetons, bulletins, contributions
    R-->>P: Fichiers datés et signés
    P->>P: Calcule courbes et taux
    P->>E: Affiche les soutiens sur douze mois
    E->>P: Change de période, exporte
```

This diagram illustrates a calculation anyone can reproduce. It has a downside: signed and dated support from a pseudonym creates a profile. Publishing tokens in plaintext or only their totals is a choice the charter must make.

Use case: "Support and Decide." Back to analysis: [[KR Analyse]].
