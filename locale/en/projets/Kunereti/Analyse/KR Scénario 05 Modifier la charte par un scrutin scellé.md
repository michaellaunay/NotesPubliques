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
titre: 'KR Scenario 05: Modify the charter by a sealed ballot'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- democratie
- kuneagi
resume: Scenario for modifying the community charter by a vote in which ballots remain sealed until closure.
schema_version: 1
uid: 01M7AK88VSQC7W1RVDW8FW43J8
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88VSB08MEVKZHW6KZ0QQ
empreinte_source: bf8bfdf003c9fef2a01287cb266609bf
---
# **Amend the charter via a sealed ballot**

## Summary
Alice proposes to increase the number of tokens per member from seven to nine. The charter is just another document: it is amended through a community-wide vote. To prevent early results from influencing later voters, ballots are sealed during the voting period and revealed after the vote closes.

## Stakeholders
- **Alice**: the member proposing the amendment.
- **Members**: the electorate.
- **Authority**: opens and closes the vote, merges the results.
- **Community repository**: holds the charter, the vote, and the ballots.

## Prerequisites
- Alice is a member.
- The charter specifies its own amendment procedure (quorum, duration, method).
- The chosen secret method for community votes is "sealed then revealed."

## Scenario steps
1. Alice drafts the amendment to `_Community.md` in her personal copy and submits it, along with her justification.
2. An authority opens the vote: the definition freezes the list of members at that moment, the question, dates, and quorum.
3. Each member selects their vote. Their application does not publish the ballot but its hash, mixed with randomness, and signed.
4. At the deadline, the authority signs the closure, freezing the list of received commitments.
5. Each application then reveals the ballot and the randomness; the tally verifies that each matches the commitment made. A ballot not revealed is invalid.
6. The tally is replayed and co-signed by multiple members (scenario 20).
7. If the amendment passes and the quorum is met, the transition is valid: the notice is updated and signed.
8. At their next synchronization, all applications apply the new rule.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant U as Autorité
    participant C as Dépôt de communauté
    participant M as Membres
    Al->>C: Soumet la modification de la charte
    U->>C: Ouvre le scrutin (corps électoral figé)
    M->>C: Déposent l'empreinte signée de leur bulletin
    U->>C: Signe la clôture (engagements figés)
    M->>C: Révèlent bulletin et aléa
    M->>M: Rejouent le dépouillement
    M->>C: Co-signent le résultat
    U->>C: Fusionne la charte modifiée
```

This diagram shows that community rules are amended using the very tool that governs them. Sealing protects against follow-the-leader voting, not against others seeing the vote after revelation: complete vote secrecy remains an open question for the project.

Use case: "Keep the community alive." Back to analysis: [[KR Analyse]].
