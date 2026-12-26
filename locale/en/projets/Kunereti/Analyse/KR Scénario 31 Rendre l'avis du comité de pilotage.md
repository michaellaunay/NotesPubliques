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
titre: 'KR Scenario 31: Submit the Steering Committee''s Opinion'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- democratie
- kuneagi
resume: 'Proposal review scenario by the steering committee: filtering based on support history, traffic light opinion signed by the committee, return of tokens.'
schema_version: 1
uid: 01M7AK88ZVMJGX82QT3QC7QB20
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88ZVYJMN8ZFVR00F1BG6
empreinte_source: 61f8bc194b4dd9bb300f4109bdb76c16
---
# **Render the Steering Committee's Opinion**

## Summary
The steering committee meets in January. Sorted by current support, the ranking ignores the bike proposal, which lost its tokens due to the cold. The committee sorts by twelve months, finds it again, and renders a favorable opinion for summer. The opinion takes the form of a traffic light, signed by committee members; it returns all tokens placed on the proposal to their owners.

## Stakeholders Involved
- **Émile, Fatou, and Driss**: the elected steering committee (Scenario 6).
- **Kunereti Application**.
- **Community Repository**: holds the tokens and the opinion.
- **Verifier**.

## Prerequisites
- Proposals are in the `submitted` state.
- Committee members hold this role in their profile, with an active mandate.
- The charter specifies the required number of signatures for an opinion.

## Scenario Steps
1. Émile opens the list of submitted proposals and sorts them by support over the last twelve months.
2. The committee examines the bike proposal, its supporters, opponents, and the synthesis of its discussions.
3. It deliberates and selects an opinion: green light, implementation in spring.
4. Émile drafts the opinion: the color and its rationale.
5. Fatou and Driss review and co-sign it.
6. The opinion is proposed to the community repository. The verifier checks that signatories hold the committee role and are sufficiently numerous.
7. The proposal moves to the `examined` state, then to `adopted`. All tokens held on it are returned to their owners. If the committee had requested additional information, it would have remained under review, with tokens in place, until the next meeting (Scenario 49).
8. Members are notified of the opinion and regain access to their tokens.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant E as Émile
    participant K as Fatou et Driss
    participant C as Dépôt de communauté
    participant V as Vérificateur
    participant M as Membres
    E->>C: Trie les propositions sur douze mois
    E->>K: Présente la proposition des vélos
    K-->>E: Délibération, feu vert
    E->>C: Rédige et signe l'avis
    K->>C: Co-signent l'avis
    C->>V: Demande le contrôle
    V-->>C: Rôle et nombre de signatures valides
    C->>C: Proposition adoptée, jetons rendus
    C-->>M: Avis publié
```

This diagram shows that the committee has no privileged account: the opinion is valid through the signatures of elected members, which anyone can verify. An orange or red light follows the same path, with a different outcome for the proposal. Tracking implementation is covered in Scenario 49.

Use case: "Support and Decide." Back to analysis: [[KR Analyse]].
