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
titre: 'KR Scenario 44: Admit or Exclude a Participant by a Group Vote'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- democratie
- kuneagi
resume: 'Group composition control scenario: candidate admission vote, participant exclusion vote, majority yes, duration of the decision''s validity.'
schema_version: 1
uid: 01M7AQA2FDKNFMVX3A3MVN3CVM
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2FD3HRMGW30S9CNEA6K
empreinte_source: 3b3c3667f3ac40f6beb719ed74cb7130
---
# **Admit or Exclude a Participant by Group Vote**

## Summary
The group "Shared Bikes" has chosen to control its composition. When Chloe asks to join, participants vote. Later, a participant who sabotages the work is subject to an exclusion vote, which they do not participate in. A decision made stands for a fixed duration: the same issue is not voted on again the next day.

## Actors Involved
- **Participants**: they vote.
- **Chloe**: candidate for entry.
- **The participant targeted for exclusion**.
- **Group repository**.

## Prerequisites
- The group has chosen one of the composition control modes: at entry, at exit, or both. Without this, entry is free (scenario 15).
- The charter specifies the duration of the vote (seven days in the 2011 specifications) and the validity period of decisions.
- The group has chosen its decision-making mode: simple majority of expressed votes by default; the 2011 specifications also offered qualified majority (two-thirds of expressed votes, with a quorum of two-thirds of participants), unanimity, and consensus.

## Scenario Steps
1. Chloe requests to join. Her request opens a Yes/No/Abstain vote among participants.
2. Participants review her profile and, if the community has activated it, her cooperative behavior rating (scenario 45).
3. At the deadline: Chloe is admitted if Yes votes win among expressed votes, according to the group's decision-making mode; she is rejected otherwise. Abstention is the default value, and rejection is the default outcome.
4. Rejected, she cannot reapply to join the group before the decision's validity period ends. She can follow the group as an observer (scenario 43) or leave via a copy (scenario 22).
5. Later, Bob requests the exclusion of a participant, explaining his reasons in a message.
6. A vote is opened. The targeted participant is notified; they do not vote but can respond.
7. If Yes votes win, the participant is removed from the group; their past work remains in the history. The first person on the waiting list takes their place.
8. If maintained, a new exclusion request against them is rejected during the decision's validity period.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant G as Dépôt du groupe
    participant M as Participants
    participant P as Participant visé
    Ch->>G: Demande à participer
    G-->>M: Scrutin d'admission ouvert
    M->>G: Votent Oui, Non ou Abstention
    alt Majorité de oui
        G-->>Ch: Admise
    else Sinon
        G-->>Ch: Refusée, délai avant nouvelle demande
    end
    M->>G: Demandent l'exclusion d'un participant
    G-->>P: Notification, sans droit de vote
    M->>G: Votent
    G-->>P: Exclu ou maintenu
```

This diagram illustrates KuneAgi's "dual composition control." The decision validity period prevents harassment through repeated votes. And the excluded participant always retains an exit option that the central server did not offer: to start from a copy.

Use case: "Co-write a proposal in a working group." Back to analysis: [[KR Analyse]].
