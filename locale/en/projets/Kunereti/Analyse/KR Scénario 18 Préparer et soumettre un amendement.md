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
titre: 'KR Scenario 18: Prepare and Submit an Amendment'
type: document
themes:
- genie-logiciel
- scenarios
- agents-ia
- git
- kuneagi
resume: 'Scenario for preparing an amendment: modifications made to its copy, grouping by intent with the help of a local assistant, justification and signature by the author.'
schema_version: 1
uid: 01M7AK88XTRSF7VYB9J67Y3MMB
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88XTVH4ZZWD4AHW8EVEZ
empreinte_source: ae3392c94ccd58c62a8103a06d2719ca
---
# **Prepare and Submit an Amendment**

## Summary
The group works in amendment mode. Alice has modified the proposal in her copy to expand the service to cargo bikes and took the opportunity to rephrase a few sentences. Before submitting, she must group her changes by intention and justify each one. An assistant, running on her workstation and only reading her copy, proposes a grouping; Alice corrects, decides, and signs.

## Actors Involved
- **Alice**: the author of the amendments.
- **Amendment Assistant**: a local language model, without write access to shared repositories.
- **Alice's personal copy**.
- **Group repository**.
- **Reviewer**.

## Prerequisites
- The current iteration is in amendment mode and has not expired.
- Alice is a participant.
- She has modified one or more sections in her personal copy.

## Steps of the Scenario
1. Alice completes her modifications and opens the "My Amendments" screen.
2. The workstation displays the list of her changes, calculated by comparing with the group's version.
3. Alice requests the assistant's help.
4. The assistant proposes two groupings: "Expand to Cargo Bikes," which groups three scattered changes, and "Rephrasing," which groups the others. It proposes a first draft of justification for each and the ideas to link them to.
5. Alice moves a change from one group to another and rewrites the justification for the first.
6. For each amendment, the workstation creates a card: intention, justification, targeted sections with their original fingerprints, linked ideas.
7. Alice signs each card. The assistant does not sign or submit anything.
8. The workstation sends the amendments to the group repository; the reviewer checks the schema, signature, and original fingerprints. The amendments are in the `submitted` state and will remain editable by their author until the deadline.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant L as Assistant d'amendement
    participant F as Copie personnelle
    participant G as Dépôt du groupe
    participant V as Vérificateur
    Al->>F: Modifie plusieurs sections
    Al->>L: Demande de l'aide
    L->>F: Lit les modifications
    L-->>Al: Propose regroupements et justifications
    Al->>F: Corrige les regroupements, réécrit
    Al->>F: Signe chaque fiche d'amendement
    F->>G: Envoie les amendements
    G->>V: Demande le contrôle
    V-->>G: Schéma, signature, empreintes valides
    Note over G: Amendements à l'état submitted
```

This diagram illustrates the screen that was the most challenging in Nova-Ideo, and where a language model helps the most. The rule "one amendment, one intention" is upheld by the author: the machine proposes a breakdown, but does not commit anyone.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
