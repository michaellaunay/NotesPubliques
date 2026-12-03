---
statut: brouillon
para: projet
domaines:
- recherche
auteurs:
- Michaël Launay
- Sergio Arbarviro
confidentialite: publique
publication:
- notes-publiques
rag: true
titre: 'rKA Scénario 27a : Envoyer un message privé à un autre membre de la communauté'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- cryptographie
- kuneagi
resume: 'Scénario de message privé entre deux membres d''une même communauté : chiffrement pour les clés publiques des deux parties, dépôt dans le dépôt de communauté, qui n''en révèle que l''existence et la taille.'
schema_version: 1
uid: 01M7AK88Z8GE2TGWV3T2XC99PF
date_creation: 2026-12-03
langue: fr
date_modification: 2026-12-03
metadata_verifiees: false
---

# **Envoyer un message privé à un autre membre de la communauté**

## Résumé

Alice veut dire à Bob, sans que le groupe de travail le lise, qu'elle trouve son amendement prématuré. Son application chiffre le message pour la clé publique de Bob et pour la sienne, puis le dépose dans le dépôt de communauté, où il figure dans la liste des messages privés destinés à Bob. Le dépôt ne révèle que l'existence du message et sa taille.

## Acteurs en jeu

- **Alice** : l'expéditrice.
- **Bob** : le destinataire.
- **Applications** d'Alice et de Bob.
- **Dépôt de communauté** : porte les fiches de membres et, pour chaque membre, la liste des messages privés qui lui sont destinés.

## Prérequis

- Alice et Bob sont membres de la même communauté ; leurs clés publiques de chiffrement figurent dans leurs fiches de membre, dans le dépôt de communauté.
- Le message cite l'objet dont il parle (un Problème, une Proposition d'Action, un amendement, un scrutin, une fiche de membre) et, le cas échéant, le message auquel il répond.

## Étapes du scénario

1. Alice ouvre la fiche de Bob dans le dépôt de communauté et touche « Message privé ».
2. Elle écrit son message, en citant l'objet dont il parle et, le cas échéant, le message auquel il répond.
3. L'application lit la clé publique de chiffrement de Bob dans sa fiche de membre.
4. Elle chiffre le message pour Bob et pour Alice, signe l'ensemble et dépose le fichier chiffré dans le dépôt de communauté : il figure dans la liste des messages privés destinés à Bob.
5. Le téléphone de Bob se synchronise et repère, dans la liste des messages qui lui sont destinés, un message chiffré.
6. Il le déchiffre avec la clé privée de Bob, qui n'a jamais quitté le téléphone.
7. Bob lit le message et répond de la même façon ; l'ensemble des messages qui citent le même objet forment un fil de discussion.
8. Les autres membres voient qu'un fichier chiffré existe ; ils ne peuvent pas le lire.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Al as Alice
    participant AA as Application d'Alice
    participant C as Dépôt de communauté
    participant AB as Application de Bob
    participant B as Bob
    Al->>AA: Écrit un message privé pour Bob (cite l'objet)
    AA->>C: Lit la clé publique de Bob
    AA->>AA: Chiffre pour Bob et Alice, signe
    AA->>C: Dépose le fichier chiffré (liste des messages de Bob)
    AB->>C: Synchronise
    AB->>AB: Déchiffre avec la clé privée de Bob
    AB->>B: Affiche le message
```

Ce diagramme montre que le secret d'un message ne dépend pas de l'hébergeur : les forges ne voient que des fichiers chiffrés. Il a deux limites à dire aux membres : l'existence de l'échange est visible, et qui perd sa clé perd ses messages (scénario 4). Différence avec KuneReti, plus polyvalent : le message privé de reteKuneAgi transite par le dépôt de communauté, si bien que deux membres n'ont pas besoin de partager un dépôt pour s'écrire. Ce scénario ne couvre que le message d'un membre à un autre membre : le message entre la candidate et ses vérificateurs (scénario 27b) et les messages adressés par le système lors de l'admission dans, ou du départ de, l'Annuaire Distribué (scénarios 3c et 38b) reposent sur le même mécanisme de chiffrement et de dépôt, mais font l'objet de scénarios distincts. Un point reste à trancher : la conservation des messages chiffrés dans l'historique du dépôt après leur lecture (rien ne les efface de l'historique Git).

Cas d'utilisation : « Discuter ». Retour à l'analyse : [[rKA Analyse]].