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
titre: 'KR Scenario 16: Modify text in wiki mode'
type: document
themes:
- genie-logiciel
- scenarios
- git
- markdown
- kuneagi
resume: 'Collaborative writing scenario in wiki mode: each saved modification produces a new version without prior validation.'
schema_version: 1
uid: 01M7AK88XG5HDZ1KGTMAF17QC3
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88XG7C36HJKK7VJD57RM
empreinte_source: 2436b238d99c483355cc185091651cfc
---
# **Edit text in wiki mode**

## Summary
The group works in wiki mode. Alice writes the "Financing" section; each change she saves creates a new version without validation. The publication vote will be on a specific version, identified by its fingerprint: a last-minute tweak creates a new version on which no one has voted.

## Actors involved
- **Alice**: Group participant.
- **Workstation**: Obsidian or the local portal.
- **Group repository**.
- **Reviewer**.

## Prerequisites
- The current iteration is in wiki mode.
- Alice is a group participant.
- Her workstation has synchronized the group repository.

## Scenario steps
1. Alice opens the "Financing" section on her workstation.
2. She writes. Her ongoing work remains in her personal copy.
3. She saves her change, including a note describing what she modified.
4. The workstation signs the change and proposes it to the group repository.
5. The reviewer checks only three things: the schema, Alice's signature, and her group membership.
6. The change is merged; the section's fingerprint and the proposal's fingerprint are updated.
7. If Bob modified the same section in the meantime, Alice's workstation shows her both versions and asks her to reconcile them before sending.
8. Other participants see the new version at their next synchronization.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant P as Poste de travail
    participant G as Dépôt du groupe
    participant V as Vérificateur
    Al->>P: Ouvre et modifie la section
    Al->>P: Enregistre la modification
    P->>P: Signe
    P->>G: Propose la modification
    alt Section inchangée depuis la synchronisation
        G->>V: Demande le contrôle
        V-->>G: Schéma, signature, appartenance valides
        G->>G: Fusionne, met à jour les empreintes
    else Section modifiée entre-temps par Bob
        G-->>P: Version plus récente
        P->>Al: Demande de réconcilier les deux versions
    end
```

This diagram illustrates the mode that suits most cases at startup, when the text is still unstructured. Its 2017 flaw, the weight given to the last modifier, is gone: votes are on a fingerprint, not a title.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
