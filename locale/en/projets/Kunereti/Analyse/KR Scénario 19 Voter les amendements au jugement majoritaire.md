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
titre: 'KR Scenario 19: Vote on Amendments Using Majority Judgment'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- cryptographie
- kuneagi
resume: 'Voting scenario: At the end of the iteration, concurrent amendments are put to a vote against the original text, with each participant assigning a grade among seven possible options.'
schema_version: 1
uid: 01M7AK88XZGA3K8N73WXTNVACC
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88XZ4984XG3ZH9R0CX6M
empreinte_source: bc2881887115945cb97fba94e1c2e01b
---
# **Voting on Amendments in Majority Judgment**

## Summary
The iteration period has expired. Amendments that address the same passages are grouped into a single vote and voted against each other and against the original text. Bob assigns each version one of seven ratings, from "Excellent" to "Reject." His ballot is a signed file.

## Stakeholders
- **Bob**: participant, voter.
- **Mobile application**.
- **Group repository**: hosts the vote and ballots.
- **Verifier**.

## Prerequisites
- The iteration period has elapsed.
- Amendments are in the `submitted` state.
- Bob is a group participant at the time the vote opens.

## Scenario Steps
1. At the deadline, the vote opening transition is triggered. The coverage calculation, performed on the text rather than by a language model, groups competing amendments.
2. For each group of amendments, a vote is created: candidates are each amendment and the original text; the list of voters is fixed; the closing date is set.
3. Bob receives the notification "2 votes to cast."
4. He opens the first one: the application displays the competing versions, including the intent and justification for each amendment.
5. He assigns a rating to each version, including the original text.
6. He confirms. The application creates his ballot, signs it (the signature covers the vote ID and his choices), and deposits it: a file per voter.
7. The verifier checks that Bob is part of the electorate and that the vote is open.
8. Bob can modify his ballot until the closing time; only the latest version counts. In a group of twelve, voting is pseudonymous.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant G as Dépôt du groupe
    participant A as Application mobile
    participant B as Bob
    participant V as Vérificateur
    Note over G: Échéance de l'itération
    G->>G: Regroupe les amendements concurrents
    G->>G: Ouvre les scrutins, fige les votants
    G-->>A: Scrutins ouverts
    A->>B: Affiche les versions concurrentes
    B->>A: Attribue une mention à chaque version
    A->>A: Signe le bulletin
    A->>G: Dépose le bulletin
    G->>V: Demande le contrôle
    V-->>G: Votant inscrit, scrutin ouvert
```

This diagram shows that votes are never cast "for or against" an amendment that has a rival: all versions, including the one that makes no change, are judged. The tallying process is covered in scenario 20.

Use case: "Co-writing a proposal in a working group." Back to analysis: [[KR Analyse]].
