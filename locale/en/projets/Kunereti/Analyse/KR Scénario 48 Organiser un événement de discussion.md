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
titre: 'KR Scenario 48: Organizing a Discussion Event'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- kuneagi
resume: Discussion Event Scenario, in-person or remote, attached to published content and open to non-members.
schema_version: 1
uid: 01M7AQAB55E2N3BWYJ9750WFFZ
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB55B9WTC1P7511WMHGQ
empreinte_source: e445b97d8e9531401f6927f9595f21bc
---
# **Organizing a Discussion Event**

## Summary
Alice wants to discuss the proposal about bicycles in person. She announces a meeting, attached to the proposal: date, location or video conference link, language. The event is visible to non-members, making it also a way to promote the community. Kunereti announces; it does not manage agendas and does not host the meeting.

## Stakeholders
- **Alice** : the organizer.
- **Kunereti Application**.
- **Community Repository** : hosts the announcement.
- **Members and non-members** : the attendees.

## Prerequisites
- Alice is a member and has not reached the maximum number of upcoming events per member, as set by the charter.
- The relevant content is published.

## Scenario Steps
1. Alice opens the proposal and selects "Organize a Discussion".
2. She enters the date, time, time zone, language, location or connection link, and how to register.
3. The application creates a signed announcement, citing the proposal and reiterating its themes.
4. The announcement is published in the public section of the community repository: a non-member can read it.
5. Members subscribed to the proposal, or whose interest area matches it, are notified.
6. The meeting takes place outside Kunereti.
7. Alice, or another participant, publishes the minutes as a message on the proposal: what was discussed in person only enters deliberation through this.
8. If the proposal is hidden or removed, the announcement is also hidden.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant A as Application Kunereti
    participant C as Dépôt de communauté
    participant I as Membres et non-membres
    Al->>A: Organise une discussion sur la proposition
    A->>A: Signe l'annonce
    A->>C: Publie l'annonce
    C-->>I: Annonce visible, alertes aux abonnés
    I->>Al: S'inscrivent et participent, hors Kunereti
    Al->>C: Publie le compte rendu comme message
```

This diagram illustrates a feature added to KuneAgi in 2018. It reminds that deliberation is not reduced to asynchronous written discussion, and establishes a simple rule: spoken words only count when reported via a signed message.

Use case: "Discuss". Return to analysis: [[KR Analyse]].
