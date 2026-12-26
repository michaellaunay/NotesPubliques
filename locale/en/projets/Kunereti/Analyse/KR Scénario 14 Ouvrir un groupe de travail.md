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
titre: 'KR Scenario 14: Open a Working Group'
type: document
themes:
- genie-logiciel
- scenarios
- git
- workflow
- kuneagi
resume: 'Scenario for opening a working group from a mature idea: creation of the group''s repository, the proposal broken into sections, and its listing in the community.'
schema_version: 1
uid: 01M7AK88X6FKEV2Z3KSHRZ3K3Y
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88X6V0PX947GY3PW222D
empreinte_source: 7f11dec452113aa4f821c8d44940f6a6
---
# **Open a Working Group**

## Summary
The curator agent has flagged the idea "Shared Bikes" as mature. It proposes; a member initiates. Alice opens the working group: a repository is created, with a proposal whose summary reiterates the idea and whose text is divided into sections. The group is listed in the community repository and awaits its participants.

## Actors Involved
- **Alice**: the member who initiates the group.
- **Kunereti Application**.
- **Group Repository**: created by the scenario.
- **Community Repository**: lists the new group.
- **Authority**: merges the listing.

## Prerequisites
- An idea is marked mature and a call message proposes a group (Scenario 11).
- Alice participates in fewer than five groups.
- The community may have defined a document template.

## Steps of the Scenario
1. Alice opens the curator's call message and taps "Launch Working Group".
2. She gives a title to the proposal: "Shared Bikes".
3. The application creates the repository `tilleuls--velos-partages--fr`: the notice `_Proposal.md`, whose summary reiterates the idea and cites related ideas, and the empty sections of the document template.
4. It lists Alice as the first participant and signs the notice.
5. The repository is published on the community's forges.
6. The application proposes to the community repository the listing entry for the group; an authority merges it after verification by the checker.
7. The proposal is in state `open`: it is recruiting.
8. When the minimum number of participants set by the charter is reached (three by default in KuneAgi, regardless of mode), it transitions to `in_work` and the first iteration begins, in wiki mode by default.
9. The charter may prohibit submitting a proposal that has not gone through a working group: no one then publishes a text "as-is".

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant A as Application Kunereti
    participant G as Dépôt du groupe
    participant C as Dépôt de communauté
    participant U as Autorité
    Al->>A: Lance le groupe depuis l'idée mûre
    A->>G: Crée la notice et les sections
    A->>G: Inscrit Alice, signe la notice
    A->>C: Propose l'entrée de recensement
    U->>C: Fusionne après contrôle
    Note over G: Proposition à l'état open
    C-->>A: Le groupe est visible de tous
    Note over G: Quorum atteint, passage à in_work
```

This diagram illustrates the rule "one group, one proposal, one repository." The text division into sections, established at creation, is what makes amendments feasible.

Use case: "Co-write a proposal in a working group." Return to analysis: [[KR Analyse]].
