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
titre: 'KR Scenario 24: Discussing Content'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- kuneagi
resume: 'Discussion Scenario: A message is a signed file that cites the object it refers to, and a thread is the set of messages that cite the same object.'
schema_version: 1
uid: 01M7AK88YTKFNPZNC3HKAYB1SC
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88YTJ8FM1SMDK3AP7706
empreinte_source: 77f2c39f2aa63050ab3ca4123c4f8e62
---
# **Discussing Content**

## Summary
Bob doesn't understand the second paragraph of the "Financing" section. He writes a message about this section; Alice responds. Each message is a small signed file that indicates what it's about and what it's responding to. This isn't instant messaging: a message is sent at one synchronization and arrives at the other's synchronization.

## Players Involved
- **Bob**: the author of the message.
- **Alice**: the one who responds.
- **Applications** of Bob and Alice.
- **Group Repository**: holds the messages.

## Prerequisites
- Bob and Alice have access to the group repository.
- The section being discussed exists.

## Scenario Steps
1. Bob opens the "Financing" section and clicks "Discuss".
2. The application displays the thread: all messages citing this section, in order.
3. Bob writes: "Who pays for the first year?" He can attach an image or a link.
4. The application creates the message, signs it, and sends it at the next synchronization. Two messages written at the same time don't interfere with each other: each is a distinct file.
5. Alice's phone synchronizes; she is notified because she authored this section.
6. Alice responds. Her message cites Bob's message.
7. At Bob's next synchronization, he reads the response.
8. The thread remains attached to the section, even in copies of the repository.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant AB as Application de Bob
    participant G as Dépôt du groupe
    participant AA as Application d'Alice
    participant Al as Alice
    B->>AB: Écrit un message sur la section
    AB->>AB: Signe le message
    AB->>G: Envoie à la synchronisation
    AA->>G: Synchronise
    AA->>Al: Notifie le nouveau message
    Al->>AA: Répond
    AA->>G: Envoie la réponse signée
    AB->>G: Synchronise
    AB->>B: Affiche la réponse
```

This diagram illustrates a discussion at the pace of email, not instant messaging. No discussion channel is created or stored: the thread is simply a query on what messages cite.

Use case: "Discuss". Back to analysis: [[KR Analyse]].
