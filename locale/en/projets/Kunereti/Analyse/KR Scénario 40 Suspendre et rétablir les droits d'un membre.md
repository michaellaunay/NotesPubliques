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
titre: 'KR Scenario 40: Suspend and Restore a Member''s Rights'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- workflow
- kuneagi
resume: 'Conditional Rights Scenario: A community can link the voting right to a condition (membership fee, social share) or suspend it as a sanction; suspension and restoration are acts signed by an elected role.'
schema_version: 1
uid: 01M7AQA2ETEP6A3WPA21AWR5Z3
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2ETRQ67FM5DN22GMFVZ
empreinte_source: 99372e1511c8062eb619ab0dd2228210
---
# **Suspend and Restore a Member's Voting Rights**

## Summary
The Coopérative des Tilleuls restricts voting to members who are up to date with their membership fees. Alice's fee has lapsed: her voting rights are suspended, then restored once she has paid. None of this is automatic in the sense of a server: the validity date is recorded in Alice's file by the elected treasurer, and each application acts accordingly.

## Actors Involved
- **Treasurer**: a member elected to this role (Scenario 6).
- **Alice**: the member in question.
- **Community Deposit**: holds member files.
- **Applications** and **verifier**.

## Prerequisites
- The charter defines member statuses and their conditions: for example, ordinary member, who contributes and discusses, and cooperative member, who votes, provided they hold a share and are up to date with their annual membership fee.
- Payment occurs outside of Kunereti.
- The treasurer role has been filled by election.

## Steps of the Scenario
1. Upon receiving Alice's membership fee, the treasurer recorded the expiration date in her file, under their signature.
2. A few weeks before this date, Alice's application alerted her.
3. The date passes without renewal. No action is required: all applications and the verifier read the date and stop accepting Alice's ballots. She is no longer listed in the electorate for ongoing votes.
4. Alice continues to read, contribute, and discuss. If she holds a mandate, it is suspended, not lost.
5. She pays her membership fee. The treasurer signs the new date in her file.
6. At the next synchronization, Alice votes again; her mandate is restored.
7. A sanction follows the same path, with a different origin: it is issued by the elected mediation body and recorded in the file with its expiration date.
8. An ordinary member who wishes to become a cooperative member retains their username and undergoes identity verification (Scenario 3).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant T as Trésorier
    participant C as Dépôt de communauté
    participant A as Application d'Alice
    participant Al as Alice
    participant V as Vérificateur
    T->>C: Inscrit la date de validité, signée
    A->>Al: Avertit de l'échéance prochaine
    Note over C: Date dépassée
    Al->>C: Dépose un bulletin
    C->>V: Demande le contrôle
    V-->>C: Refus, droits de vote suspendus
    Al->>T: Paie sa cotisation, hors Kunereti
    T->>C: Signe la nouvelle date
    C-->>Al: Droits rétablis
```

This diagram illustrates the graduated statuses introduced with AlirPunkto in 2023. The "daily sweep" of a server becomes a date that everyone reads. Not all communities need this: it is an option in the charter.

Use case: "Keep the community alive." Back to analysis: [[KR Analyse]].
