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
titre: 'KR Scenario 10: Launch a Call for Ideas'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- kuneagi
resume: 'Launch scenario for a call for ideas: theme, target audience, deadline, followed by collection of contributions until closure.'
schema_version: 1
uid: 01M7AK88WJJ5N0RRQ6C1VE6NRF
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88WJW4D3G9D4DBKR4AFR
empreinte_source: 0b6fea15a039ff29da60db13b23f16b8
---
# **Launch an Idea Call**

## Summary
Fatou launches the call "Come to the Cooperative Without a Car." She drafts the problem statement, decides whether it is open to all members or a subset of them, and sets a deadline. The call appears at the top of the homepage; after the deadline, no further contributions can be made.

## Stakeholders
- **Fatou**: the member who launches the call.
- **Members**: they contribute.
- **Kunereti Application**.
- **Community Repository**: hosts the call announcement.
- **Idea Repository**: receives contributions.

## Prerequisites
- Fatou is a member and the charter authorizes her to launch a call (any member or an elected role).
- The problem statement is drafted.

## Scenario Steps
1. Fatou selects "Launch an Idea Call."
2. She enters the title, problem statement, deadline, and audience: all members or a designated subset.
3. The application creates a signed call message in the community repository and a collection thread in the idea repository.
4. Upon synchronization, members see the call at the top of their homepage.
5. They contribute by linking their text to the call (Scenario 8). Each member sees the ideas already gathered and can build upon or improve them.
6. The curator agent groups contributions into idea cards, each showing the number of members supporting it.
7. At the deadline, the verifier rejects any new contributions linked to the call.
8. The application presents the report: sorted ideas and those the curator marks as mature.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Fa as Fatou
    participant C as Dépôt de communauté
    participant I as Dépôt d'idées
    participant M as Membres
    participant Cu as Agent curateur
    Fa->>C: Publie l'appel signé (thème, public, échéance)
    Fa->>I: Crée le thème de collecte
    M->>C: Synchronisent, voient l'appel
    loop Jusqu'à l'échéance
        M->>I: Publient des contributions rattachées
        Cu->>I: Met à jour les fiches d'idées
    end
    I-->>M: Idées classées et idées mûres
```

This diagram illustrates the cooperation of the *challenges* from 2017, with a noticeable difference: participants no longer read a hundred ideas of which thirty are the same, but a dozen cards indicating how many votes they have.

Use case: "Collect Contributions and Manage Ideas." Back to analysis: [[KR Analyse]].
