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
titre: 'KR Scenario 17: Modify Text in Validation Mode'
type: document
themes:
- genie-logiciel
- scenarios
- workflow
- kuneagi
resume: 'Collaborative writing scenario in validation mode: one modification at a time per section, accepted, rejected, or corrected by another participant.'
schema_version: 1
uid: 01M7AK88XNDHV27JJADXJE2ME6
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88XNM4QAXY1CXNWAJQZ3
empreinte_source: 277a7a1c7005db490628d92512a267dc
---
# **Edit text in validation mode**

## Summary
The group has chosen validation mode for a review iteration. Bob corrects the wording of the section "Objectives". His modification only enters the text once another participant, here Alice, has accepted, rejected, or corrected it. The process is sequential: only one pending modification per section.

## Actors involved
- **Bob**: the author of the modification.
- **Alice**: the participant who reviews.
- **Group repository**.
- **Reviewer**.

## Prerequisites
- The current iteration is in validation mode.
- Bob and Alice are participants.
- No pending modifications exist on the targeted section.

## Scenario steps
1. Bob modifies the "Objectives" section and submits his change.
2. The section is locked: no one can submit another modification on this section until Bob's change is processed.
3. Other participants are notified that a review is pending.
4. Alice opens the modification: the old text and new text are displayed side by side.
5. She chooses: accept, reject with explanation, or correct.
6. She corrects a phrasing and validates. Her decision is a signed document.
7. The reviewer requires both signatures—the author's and another participant's—before accepting the merge.
8. The section is unlocked and the next modification can be submitted.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant G as Dépôt du groupe
    participant Al as Alice
    participant V as Vérificateur
    B->>G: Soumet une modification de la section
    Note over G: Section verrouillée
    G-->>Al: Relecture attendue
    Al->>G: Lit l'ancien et le nouveau texte
    alt Accepte ou corrige
        Al->>G: Dépose sa décision signée
        G->>V: Demande le contrôle
        V-->>G: Deux signatures présentes
        G->>G: Fusionne la modification
    else Refuse
        Al->>G: Dépose son refus motivé
        G-->>B: Modification refusée
    end
    Note over G: Section déverrouillée
```

This diagram shows the mode most suitable for phrasing corrections. No one validates their own text: the second signature is from another participant.

Use case: "Co-write a proposal in a working group". Back to analysis: [[KR Analyse]].
