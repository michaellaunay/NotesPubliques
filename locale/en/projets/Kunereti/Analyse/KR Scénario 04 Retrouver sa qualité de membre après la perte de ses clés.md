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
titre: 'KR Scenario 04: Regain Membership Status After Losing Keys'
type: document
themes:
- genie-logiciel
- scenarios
- cryptographie
- securite
- kuneagi
resume: 'Key loss scenario: revocation of the old key, new verification by randomly selected peers, and attachment of the new key to the same member.'
schema_version: 1
uid: 01M7AK88VN2CST164VGQ7KH0KX
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88VNX34CFE1CPNCSNZN7
empreinte_source: 13bd64463c814c443caa12fdf425bdea
---
# **Recovering Membership Status After Losing Keys**

## Summary
Bob lost his phone and did not keep his recovery phrase. There is no "forgot password" portal: the community re-admits him as it had admitted him, by his peers. His old key is revoked, a new one is attached to his profile, and his history remains his.

## Actors Involved
- **Bob**: the member who lost his keys.
- **Randomly selected verifiers**: attest that the requester is indeed Bob.
- **Authority**: merges the revocation once it is legally valid.
- **Community repository**: holds Bob's profile.

## Prerequisites
- Bob is a member of the community.
- He no longer has his signing key or recovery phrase.
- The charter describes the re-admission procedure.

## Scenario Steps
1. Bob installs the application on a new device, scans the QR code, and declares "I lost my keys" while providing his username.
2. The application generates new keys and submits a re-admission request signed with the new key, referencing Bob's profile.
3. Random verifiers are selected, as for an admission (scenario 3).
4. They verify offline that the requester is indeed the person admitted under that username, then sign their attestations.
5. Once the required number is reached, Bob's profile is updated: the old key is marked revoked with its date, and the new one becomes active.
6. Tokens placed and ballots already counted remain valid; any file signed by the old key after the revocation date is rejected.
7. Bob regains his groups and permissions. His old private messages, encrypted for the lost key, are no longer readable by him.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Application Kunereti
    participant C as Dépôt de communauté
    participant P as Vérificateurs tirés au sort
    participant U as Autorité
    B->>A: Déclare la perte de ses clés
    A->>A: Génère de nouvelles clés
    A->>C: Dépose la demande de ré-admission
    A->>A: Tire au sort les vérificateurs
    P->>B: Vérifient son identité, hors dépôt
    P->>C: Déposent leurs attestations signées
    U->>C: Fusionne la révocation et la nouvelle clé
    C-->>B: Bob retrouve sa qualité de membre
```

This diagram illustrates the cost of a system without a portal: recovery is slower than an email link, and it constitutes a social attack point that the charter must regulate. Messages encrypted for the old key are lost to Bob.

Use case: "Keeping the community alive." Back to analysis: [[KR Analyse]].
