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
titre: 'KR Scenario 37: Import a KuneAgi Instance'
type: document
themes:
- genie-logiciel
- scenarios
- migration
- kuneagi
resume: 'Scenario for importing existing data: export of the database from a KuneAgi or Nova-Ideo instance and conversion into Kunereti repositories, members must then create their keys.'
schema_version: 1
uid: 01M7AK890RJHY1HACED276Z09R
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK890RFCZTF6J00E13VQ92
empreinte_source: 6fa18ea62aa6774033ddf38c21f7d36b
---
# **Importing a KuneAgi Instance**

## Summary
The cooperative used a KuneAgi instance. Driss wants to import its content into Kunereti. The administrator exports the database; an import tool converts proposals into group repositories and ideas into contributions. What was done on the server was never signed: it is imported as an archive, certified by the importing authority, and members must create their keys to continue.

## Actors Involved
- **Driss**: authority of the Kunereti community.
- **Administrator** of the KuneAgi instance.
- **Import tool**.
- **Kunereti repositories**: community, ideas, groups.
- **Former users**.

## Prerequisites
- The Kunereti community is established (scenario 1).
- The KuneAgi instance has a complete export of its object database, as planned in the modernization plan.
- Users have been informed and had the opportunity to object to the reuse of their content.

## Scenario Steps
1. The administrator produces the database export: contents, states, votes, tokens, accounts.
2. Driss runs the import tool on this export.
3. Each proposal becomes a group repository: the text is split into sections, successive versions become the history, amendments and messages become files.
4. Ideas from the old system become contributions; the curator will recalculate the profiles.
5. Each account becomes a member profile under a pseudonym, without a key or any identifying data, in the "to claim" state.
6. Past votes and tokens are imported as historical results. Without signed ballots, they are not replayable: the entire import is signed by Driss, certifying its compliance with the export.
7. Repositories are published and cataloged.
8. Each former user joins the community (scenario 2) and claims their profile; randomly selected peers attest that they are the rightful owner. Ongoing processes resume with the opening of a new iteration.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ad as Administrateur KuneAgi
    participant D as Driss
    participant O as Outil d'import
    participant R as Dépôts Kunereti
    participant Us as Anciens utilisateurs
    Ad->>D: Remet l'export de la base
    D->>O: Lance l'import
    O->>R: Crée un dépôt par proposition
    O->>R: Convertit les idées en contributions
    O->>R: Crée les fiches de membres à réclamer
    D->>R: Signe l'import comme archive
    Us->>R: Rejoignent et créent leurs clés
    R-->>Us: Fiche réclamée après attestation des pairs
```

This diagram shows that Kunereti does not replace the modernization of KuneAgi: it is the database export, as planned by KuneAgi, that makes the import possible. It also shows its limitation: the imported past relies on the word of the importer, unlike everything that will be done afterward.

Use case: "Ensuring Trust Without a Server." Back to analysis: [[KR Analyse]].
