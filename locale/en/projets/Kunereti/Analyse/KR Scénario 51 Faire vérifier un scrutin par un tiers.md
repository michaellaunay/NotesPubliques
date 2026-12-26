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
titre: 'KR Scenario 51: Have a Third Party Verify an Election'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- securite
- kuneagi
resume: 'Transparency scenario: A non-member third party obtains a copy of the public deposits, replays the checks and the tallying of an election, and exports the data without accessing any identities.'
schema_version: 1
uid: 01M7AQAB5P2RRR5WVREAKY6CBB
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB5PKRS63JN6F5S4WSBD
empreinte_source: 0efc7d5e179d82b9f69f448ba17b6916
---
# **Have a third party verify a vote**

## Summary
A journalist wants to verify that the Tilleuls charter has indeed been modified by the vote announced by the cooperative. She is not a member. She copies the community's public repository, runs the verification tools, and re-counts the votes. She does not learn anyone's identity: there are only pseudonyms.

## Actors involved
- **A third party**: journalist, researcher, regulatory authority.
- **Verification tool**: Kunereti's command-line tool, open source.
- **Community repository**, in its public section.

## Prerequisites
- The community has made its repository public, or provided a copy to the third party.
- The vote is closed and counted.
- The third party has installed the verification tool.

## Steps of the scenario
1. The third party obtains the repository address and the root key fingerprint, via the community's QR code.
2. They copy the repository.
3. The tool verifies the chain of trust: the root key, authorities, member files, and their keys.
4. It verifies the vote: the frozen electorate at opening, each ballot's signature, and the frozen list at closing.
5. It re-counts the votes and compares its result to the co-signed result.
6. It verifies that the charter modification matches the text submitted to the vote, by its fingerprint.
7. The third party exports the vote data in an open format: mentions by pseudonym, medians, rankings.
8. They can attest to what they have observed. They cannot say who voted what, only which pseudonym; nor verify that a pseudonym corresponds to a single person, which relies on admission attestations (scenario 3).

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant T as Tiers
    participant O as Outil de vérification
    participant C as Dépôt de communauté
    T->>C: Copie le dépôt public
    T->>O: Lance la vérification du scrutin
    O->>C: Lit clés, corps électoral, bulletins
    O->>O: Vérifie les signatures
    O->>O: Refait le dépouillement
    O-->>T: Résultat identique au résultat co-signé
    T->>O: Exporte les données en format ouvert
```

This diagram shows the transparency that the 2011 specifications aimed for by offering the download of the database, and that KuneAgi approached in 2017 by exporting the vote justification documents. It is structural here. Its limitation is that of the entire system: signatures are verified, not people.

Use case: "Guarantee trust without a server." Back to analysis: [[KR Analyse]].
