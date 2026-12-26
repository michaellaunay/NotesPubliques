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
titre: 'KR Scenario 30: Support or Reject a Proposal'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- kuneagi
resume: 'Scenario for support and opposition tokens: seven tokens per member, arbitration when all are placed, history of movements.'
schema_version: 1
uid: 01M7AK88ZQTQ7EA0451G9CNBZT
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88ZQ1MS857NVZ2JF3V20
empreinte_source: 53190361b72d4ff01e07090e60d37371
---
# **Support or Reject a Proposal**

## Summary
The proposal "Shared Bikes" is submitted to the community. Chloe wants to support it, but all her seven tokens are already placed: she must reclaim one from elsewhere to place it here. Placing a token is equivalent to signing. Movements are preserved, showing the evolution of support over time.

## Actors Involved
- **Chloe** : the member.
- **Mobile application**.
- **Community repository** : the only place where all a member's tokens are visible together.
- **Verifier**.

## Prerequisites
- The proposal is in the `submitted` state (scenario 21).
- Chloe is a member; the charter grants her seven tokens.

## Steps of the Scenario
1. Chloe opens the proposal and taps the support arrow.
2. The application detects that all her seven tokens are placed and displays the seven contents they are on.
3. Chloe chooses to reclaim the token placed on a proposal she is less interested in.
4. The application creates two signed files: the removal of the first token and the placement of the new one in support.
5. It proposes them to the community repository.
6. The verifier checks that Chloe never has more than seven active tokens and that she has only one on this content.
7. The support and opposition counters of both proposals are recalculated by each application.
8. Chloe views the support curve: the shared bikes proposal loses tokens in winter and regains them in spring.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application mobile
    participant C as Dépôt de communauté
    participant V as Vérificateur
    Ch->>A: Touche Soutenir
    A->>Ch: Sept jetons déjà posés, lequel reprendre ?
    Ch->>A: Choisit le jeton à reprendre
    A->>A: Signe le retrait et la pose
    A->>C: Propose les deux fichiers
    C->>V: Demande le contrôle
    V-->>C: Plafond de sept respecté
    A->>Ch: Soutien enregistré, courbe mise à jour
```

This diagram illustrates the social trick preserved from Nova-Ideo: scarcity forces arbitration. The history of movements reveals seasonal patterns, which the steering committee will be able to read (scenario 31).

Use case: "Support and Decide." Return to analysis: [[KR Analyse]].
