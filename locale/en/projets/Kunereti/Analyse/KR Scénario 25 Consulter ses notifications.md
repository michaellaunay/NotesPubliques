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
titre: 'KR Scenario 25: Viewing Notifications'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- decentralisation
- kuneagi
resume: 'Serverless notification scenario: The member''s device deduces what pertains to them from the changes since their last synchronization.'
schema_version: 1
uid: 01M7AK88YYRCD2YM33KH56MDD3
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88YY8HF311PXYPD00TJY
empreinte_source: ae553017cc104f8a4afd489a4bc8b084
---
# **Viewing Your Notifications**

## Summary
Alice opens the app in the morning. No server has pushed anything to her: her phone synchronizes, checks what has changed since yesterday in the repositories she follows, and deduces what concerns her.

## Actors Involved
- **Alice** : the member.
- **Mobile app** : calculates notifications.
- **Followed repositories** : Alice's community, ideas, and groups.

## Prerequisites
- Alice is a member and participates in at least one group.
- Her phone has already synchronized once.
- The network is available.

## Scenario Steps
1. Alice opens the app, or the app wakes up at the time Alice has set.
2. The app synchronizes the followed repositories and notes where it left off the previous time.
3. It scans new or modified files since that point.
4. It retains those that concern Alice: she is the author, she participates in the group, she is mentioned, or she has subscribed to the content.
5. It displays the list: "2 votes to cast," "Bob replied to your message," "Your amendment is up for voting," "The iteration ends in two days."
6. Alice taps a notification; the app opens the content.
7. She adjusts her subscriptions. This setting remains on her phone.
8. If the community forge can send emails, Alice can enable them: this is an accelerator, not a dependency.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant A as Application mobile
    participant R as Dépôts suivis
    Al->>A: Ouvre l'application
    A->>R: Synchronise
    R-->>A: Fichiers nouveaux ou modifiés
    A->>A: Retient ce qui concerne Alice
    A->>Al: Affiche les notifications
    Al->>A: Ouvre une notification
    A->>Al: Affiche le contenu
```

This diagram shows a subtle but important consequence of having no server: no one, anywhere, holds the list of what concerns Alice.

Use case: "Discuss." Back to analysis: [[KR Analyse]].
