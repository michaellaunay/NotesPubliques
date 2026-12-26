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
titre: 'KR Scenario 07: Link Two Communities'
type: document
themes:
- genie-logiciel
- scenarios
- decentralisation
- gouvernance
- kuneagi
resume: 'Federation Scenario: Two Kunereti communities mutually reference each other via a signed catalog link, without a central directory.'
schema_version: 1
uid: 01M7AK88W3S1TXRA8KXH46VCPV
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88W3WMQQTVHR1D15R3JF
empreinte_source: 6d132cfd4dc6ba485d8f0a1fcf2cea82
---
# **Linking Two Communities**

## Summary
The Coopérative des Tilleuls and the neighboring association Jardins du Canal want their members to see each other's proposals. Each community adds a signed link to the other's repository. There is no directory: the federation is the sum of these links.

## Actors Involved
- **Driss**: authority of the Tilleuls community.
- **Authority of the Jardins du Canal**: their counterpart.
- **Both community repositories**.
- **Member application**: follows the links.

## Prerequisites
- Both communities exist and have each voted in favor of the link.
- Each authority has the other community's QR code.

## Scenario Steps
1. Driss scans the Jardins du Canal QR code; his application clones their community repository and verifies their root key.
2. He creates a catalog link in the Tilleuls repository: address of the neighboring repository, fingerprint of his root key, scope of the link (reading published proposals).
3. The link is signed by the authority, based on the vote that authorized it, then merged.
4. The authority of the Jardins du Canal does the same in their repository.
5. At the next synchronization, Alice's application discovers the link and suggests "See also: Jardins du Canal".
6. Alice views the proposals published by the neighboring community. She cannot vote on them or place tokens there: to do so, she would need to be admitted to that community.
7. Each community can remove the link via a new vote, without needing the other's consent.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant D as Driss
    participant T as Dépôt des Tilleuls
    participant J as Dépôt des Jardins du Canal
    participant H as Autorité des Jardins
    participant Al as Application d'Alice
    D->>J: Clone et vérifie la clé racine
    D->>T: Dépose le lien de catalogue signé
    H->>T: Clone et vérifie la clé racine
    H->>J: Dépose le lien réciproque
    Al->>T: Synchronise
    T-->>Al: Lien vers les Jardins du Canal
    Al->>J: Lit les propositions publiées
```

This diagram shows a decentralized federation: each community remains sovereign over its member list and its votes, and only shares what it has decided to display.

Use case: "Foster the community." Back to analysis: [[KR Analyse]].
