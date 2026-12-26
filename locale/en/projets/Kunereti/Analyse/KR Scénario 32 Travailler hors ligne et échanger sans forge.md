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
titre: 'KR Scenario 32: Work Offline and Exchange Without Forge'
type: document
themes:
- genie-logiciel
- scenarios
- git
- decentralisation
- kuneagi
resume: 'Fallback scenario without network or Forge: work offline, then exchange a batch of signed modifications via USB key or any other channel.'
schema_version: 1
uid: 01M7AK89008GHK47TJ5X6D0SG3
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK8900P67D4YG9A02F6658
empreinte_source: 48182c5b9cf3de1f298c9d6ce24563dd
---
# **Working Offline and Exchanging Without Forge**

## Summary
The community forge is unavailable, and Alice goes three days without network. She continues reading, writing, and preparing her vote. Upon her return, she delivers her signed files to Bob on a USB key; Bob verifies them and integrates them into his copy. No forge was necessary.

## Players Involved
- **Alice**: Works offline.
- **Bob**: Receives her work.
- **Applications** of Alice and Bob.
- **USB key**: Or any other channel, email, or messaging.

## Prerequisites
- Alice and Bob each have a complete copy of the group repository.
- Their applications contain the verification scripts.

## Scenario Steps
1. Without network, Alice drafts an amendment, replies to two messages, and prepares her ballot for the ongoing vote.
2. Her application signs each file and holds them in queue.
3. Upon return, the forge still does not respond. Alice selects "Export My Submissions."
4. The application writes a batch containing her signed modifications and their history onto the USB key.
5. Bob plugs in the key and selects "Import Batch."
6. His application verifies everything as the forge's verifier would: schema, signatures, group membership, and legality of transitions.
7. Valid files are integrated into Bob's copy. Since each message and ballot is a distinct file, nothing collides.
8. When a forge becomes reachable again, the first of the two to synchronize with it pushes the entire batch. Alice's ballot is counted only if it reaches the forge before the deadline.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant AA as Application d'Alice
    participant U as Clé USB
    participant AB as Application de Bob
    participant F as Forge
    Al->>AA: Écrit et signe hors ligne
    AA->>F: Tente de synchroniser
    F--xAA: Forge indisponible
    Al->>AA: Exporte ses envois
    AA->>U: Écrit le lot signé
    U->>AB: Bob importe le lot
    AB->>AB: Vérifie signatures et transitions
    AB->>AB: Intègre à sa copie
    AB->>F: Pousse quand la forge revient
```

This diagram illustrates what "without central server" means: without an application server and without an imposed forge. The forge is a convenience; two members can exchange an entire working group hand to hand.

Use case: "Ensuring Trust Without Server." Back to analysis: [[KR Analyse]].
