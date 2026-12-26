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
titre: 'KR Scenario 49: Follow the Implementation of an Adopted Proposal'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- kuneagi
resume: 'Follow-up scenario after the committee''s opinion: the proposal remained under study and was revised until the next meeting, followed by progress reports on the implementation.'
schema_version: 1
uid: 01M7AQAB5ASSEZ815AE6DS6SWM
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB5ADP3CQJMMBXM09ZD2
empreinte_source: a197c31f442e8f5c7aba8a375d75b9b2
---
# **Tracking the Implementation of an Adopted Proposal**

## Summary
A favorable opinion is not an implementation. After receiving approval, the steering committee reports on the implementation of the bike proposal. If the committee could not make a decision, the proposal remains under review: the working group can revise it until the next committee meeting.

## Stakeholders Involved
- **Driss**: Committee member responsible for tracking.
- **The working group** of the proposal.
- **Community repository**.
- **Members**.

## Prerequisites
- The committee has reviewed the proposal (scenario 31).
- The charter specifies how frequently the committee meets.

## Scenario Steps
1. First case: The committee issues an orange light. It lacks a budget estimate. The proposal remains in the "under review" state, and the opinion specifies what is expected.
2. The working group reopens an iteration, completes the text, and resubmits it before the next committee meeting. Tokens remain in place.
3. At the next meeting, the committee issues a green light (scenario 31).
4. Second case: The proposal is adopted. The committee designates Driss to track its implementation.
5. Driss publishes progress reports: signed messages citing the proposal, with a simple status (decided, in progress, completed, abandoned).
6. Members who supported the proposal are notified.
7. When the bikes are installed, Driss publishes the final report; the proposal moves to the "archived" state with its full history.
8. If implementation is abandoned, the committee states why; a new group can take up the proposal.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant K as Comité de pilotage
    participant C as Dépôt de communauté
    participant W as Groupe de travail
    participant D as Driss
    participant M as Membres
    alt Feu orange
        K->>C: Avis, compléments attendus
        W->>C: Retravaille et soumet de nouveau
        K->>C: Nouvel avis à la réunion suivante
    else Feu vert
        K->>D: Confie le suivi
        loop Jusqu'à la réalisation
            D->>C: Publie un compte rendu d'avancement
            C-->>M: Alerte les soutiens
        end
        D->>C: Compte rendu final, proposition archivée
    end
```

This diagram shows what Nova-Ideo presentations required from the committee: to provide a visible opinion, then communicate progress. Without this feedback, participants do not know what happens to their work, and the idea box empties.

Use case: "Support and Decide." Return to analysis: [[KR Analyse]].
