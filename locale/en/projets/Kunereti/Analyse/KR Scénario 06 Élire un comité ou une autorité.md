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
titre: 'KR Scenario 06: Elect a Committee or Authority'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- democratie
- kuneagi
resume: Scenario for designation by vote of a role (authority, examiner, member of the steering committee) listed in member profiles, and its revocation.
schema_version: 1
uid: 01M7AK88VYRG9ZB503KYENRH0Y
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7AK88VYXZCSYTJ8FHXMJ798
empreinte_source: 16296c74ed5cf0c4ac754615a8560248
---
# **Electing a Committee or Authority**

## Summary
The Tilleuls Cooperative elects the three members of its steering committee. There is no privileged account: a role is a quality listed in a member's profile, assigned by a vote and verified at each act that requires it. Revocation follows the same process.

## Stakeholders
- **Members**: candidates and voters.
- **Authority**: opens the vote and merges the result.
- **Community Repository**: manages the vote and member profiles.

## Prerequisites
- The charter defines the role to be filled, the number of seats, and the term duration.
- A call for candidates has been announced via a message.

## Scenario Steps
1. Candidates declare their candidacy via a signed message citing the call for candidates.
2. An authority opens the vote using majority judgment, with the list of candidates and a fixed electorate.
3. Each member assigns a grade to each candidate; ballots are sealed until closure (scenario 5).
4. At closure, the tally ranks the candidates; the top three are elected.
5. The result is co-signed by multiple members who recalculated it.
6. The transition becomes valid: the `committee` role and the term end date are recorded in the profiles of the three elected members.
7. From then on, any act reserved for the committee is rejected if it does not bear the signature of a member whose profile lists this role.
8. To revoke an elected member or an authority, a member requests a revocation vote; if successful, the role is removed from the profile, which retains a dated record.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant K as Candidats
    participant U as Autorité
    participant C as Dépôt de communauté
    participant M as Membres
    K->>C: Déposent leur candidature (message signé)
    U->>C: Ouvre le scrutin au jugement majoritaire
    M->>C: Votent, bulletins scellés
    U->>C: Signe la clôture
    M->>C: Révèlent, dépouillent, co-signent
    U->>C: Inscrit le rôle dans les fiches des élus
    C-->>K: Les élus peuvent signer les actes du comité
```

This diagram illustrates Kunereti's governance principle: the one holding the merge button executes, they do not decide. Authorities, examiners, and committees hold their roles through a vote, and lose them in the same way.

Use case: "Keeping the community alive." Back to analysis: [[KR Analyse]].
