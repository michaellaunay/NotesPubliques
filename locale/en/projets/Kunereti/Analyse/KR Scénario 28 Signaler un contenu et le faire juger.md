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
titre: 'KR Scenario 28: Report Content and Have It Reviewed'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- securite
- kuneagi
resume: 'Moderation scenario: report by a member or the watchdog agent, randomly selected jury, signed decision to keep or hide.'
schema_version: 1
uid: 01M7AK88ZDGXDFT4KNH5BVCN3V
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88ZDDD7E7M6M936M36NY
empreinte_source: b5e4fd5faa65a40204f81c76aaa10582
---
# **Report Content and Have It Reviewed**

## Summary
Chloé reads an insulting message in a thread. She reports it. There is no dedicated moderator: a jury is randomly selected from members and decides whether to keep the message or hide it. Hiding does not mean deleting: the message is no longer displayed, but it remains in the history.

## Actors Involved
- **Chloé**: the member who reports. The **watcher agent** can also report; it can never hide.
- **Jury**: members randomly selected.
- **Kunereti Application**.
- **Repository** where the message is located.

## Prerequisites
- The charter defines the reasons for reporting, the size of the jury (three members in KuneAgi), the duration of its review (seven days in KuneAgi), and the number of reports allowed per member per week (three in KuneAgi).
- A public seed is available for the random selection.

## Scenario Steps
1. Chloé taps "Report" on the message and selects the reason. If she has used up her weekly reports, the button is inactive.
2. The application publishes a signed report message, citing the targeted message and including the reason, transmitted verbatim to the jury. The targeted message transitions to the `reported` state; it remains visible with a marker.
3. The jury is randomly selected in a verifiable manner (as in Scenario 3), excluding the message author and the reporter.
4. Jurors are notified, then reminded before the deadline. Each reads the message, its context, the reason, and the charter.
5. Each juror submits a signed opinion: keep or hide.
6. At the deadline, or as soon as all have responded: the message is hidden if a majority of opinions requested it; otherwise, it is kept, including if no juror has spoken.
7. If the jury hides: applications no longer display the text but show "Message hidden by jury decision," with a link to the decision. The author, reporter, and jurors are informed of the outcome.
8. A kept message cannot be reported again before a period defined by the charter, unless it has been modified. The author of a hidden message can request a second jury if the charter provides for it.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application Kunereti
    participant R as Dépôt
    participant J as Jury tiré au sort
    Ch->>A: Signale le message, donne le motif
    A->>R: Publie le signalement signé
    A->>A: Tire au sort le jury
    R-->>J: Notification à la synchronisation
    J->>R: Lisent le message et la charte
    J->>R: Déposent leurs avis signés
    alt Majorité pour masquer
        R->>R: Message à l'état hidden
    else Majorité pour maintenir
        R->>R: Message à l'état kept
    end
    R-->>Ch: Décision du jury
```

This diagram illustrates moderation without privileged accounts. Its limitation is clearly stated: a signed and copied history is not erased; Kunereti only promises not to display it anymore. The case of a tie in votes was not resolved in KuneAgi; it is not resolved here either.

Use case: "Discuss." Return to analysis: [[KR Analyse]].
