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
titre: 'KR Scenario 27: Send a private message'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- cryptographie
- kuneagi
resume: 'Private message scenario: encryption for the recipients'' public keys, deposit in a shared repository that only reveals its existence and size.'
schema_version: 1
uid: 01M7AK88Z80VSRCE32SV00Z6XB
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88Z8GE2TGWV3T2XC99NE
empreinte_source: d0df999f419a07a6e21277a19a1db43e
---
# **Send a private message**

## Summary
Alice wants to tell Bob something without the group reading it, that she finds his amendment premature. Her application encrypts the message for Bob's public key and her own, then deposits it. The deposit only reveals the existence of the message and its size.

## Actors involved
- **Alice**: the sender.
- **Bob**: the recipient.
- **Applications** of Alice and Bob.
- **Group deposit** or shared private deposit between the two.

## Prerequisites
- Alice and Bob are members; their encryption public keys are listed in their profiles.
- They share at least one deposit.

## Scenario steps
1. Alice opens Bob's profile and taps "Private message".
2. She writes her message.
3. The application reads Bob's encryption public key from his member profile.
4. It encrypts the message for Bob and Alice, signs the whole thing, and deposits the file.
5. Bob's phone synchronizes and detects an encrypted message intended for him.
6. He decrypts it using Bob's private key, which has never left the phone.
7. Bob reads the message and replies in the same way.
8. Other members see that an encrypted file exists; they cannot read it.

## Mermaid sequence diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant AA as Application d'Alice
    participant G as Dépôt partagé
    participant AB as Application de Bob
    participant B as Bob
    Al->>AA: Écrit un message privé pour Bob
    AA->>G: Lit la clé publique de Bob
    AA->>AA: Chiffre pour Bob et Alice, signe
    AA->>G: Dépose le fichier chiffré
    AB->>G: Synchronise
    AB->>AB: Déchiffre avec la clé privée de Bob
    AB->>B: Affiche le message
```

This diagram shows that the secrecy of a message does not depend on the host. It has two limitations to inform members: the existence of the exchange is visible, and whoever loses their key loses their messages (scenario 4).

Use case: "Discuss". Back to analysis: [[KR Analyse]].
