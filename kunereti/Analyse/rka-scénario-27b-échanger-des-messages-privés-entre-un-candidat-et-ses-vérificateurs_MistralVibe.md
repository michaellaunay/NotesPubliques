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
titre: 'rKA Scénario 27b : Échanger des messages privés entre un candidat et ses Vérificateurs'
type: document
themes:
- genie-logiciel
- scenarios
- messagerie
- cryptographie
- kuneagi
resume: 'Scénario de messages privés entre une candidate en mode d''admission robuste et ses vérificateurs : envoi chiffré du triplet identifiant à chacun d''eux, envoi en retour de leur adresse de courriel, dépôt sur le dépôt de communauté qui n''en révèle que l''existence et la taille.'
schema_version: 1
uid: 01M7AK88Z8GE2TGWV3T2XC99QG
date_creation: 2026-12-03
langue: fr
date_modification: 2026-12-03
metadata_verifiees: false
---

# **Échanger des messages privés entre un candidat et ses Vérificateurs**

## Résumé

Chloé est candidate dans la procédure d'admission en mode robuste (scénario 3b). Le système a procédé aux premières vérifications (présomption d'humanité, unicité de son pseudonyme), puis sa candidature est passée à l'état `under_verification` et ses vérificateurs, Émile, Fatou et Gerhard, ont été désignés par le tirage au sort. L'application de Chloé chiffre un message contenant le triplet identifiant qu'elle a enregistré lors de sa candidature, pour la clé publique d'Émile et pour la sienne, puis le dépose sur le dépôt de la communauté, sur la liste des messages destinés à Émile. Ce message n'est pas visible par Chloé, et elle ne peut pas le modifier. La procédure est répétée pour chacun de ses vérificateurs. Symétriquement, Émile, Fatou et Gerhard envoient chacun à Chloé un message privé contenant l'adresse de courriel sur laquelle il ou elle souhaite recevoir la copie partielle de ses documents d'identité.

## Acteurs en jeu

- **Chloé** : candidate dans une admission en mode « robuste ».
- **Émile, Fatou et Gerhard** : les membres tirés au sort pour être les vérificateurs de ses données d'identité et de ses conditions pour être membre.
- **Application reteKuneAgi de Chloé** : chiffre et dépose les messages contenant le triplet identifiant, puis présente à Chloé les messages reçus.
- **Applications des vérificateurs** : déchiffrent le triplet identifiant, chiffrent et déposent les messages contenant l'adresse de courriel.
- **Dépôt de communauté** : porte les fiches de membres et, pour chaque membre ou candidate, la liste des messages privés qui lui sont destinés.

## Prérequis

- Chloé est candidate dans la procédure d'admission en mode robuste (scénario 3b) : les premières vérifications automatiques ont eu lieu (présomption d'humanité, unicité de son pseudonyme), puis sa candidature est passée à l'état `under_verification` et ses vérificateurs ont été désignés par le tirage au sort.
- Ses vérificateurs (Émile, Fatou et Gerhard) sont désignés ; leurs clés publiques de chiffrement figurent dans leurs fiches de membre dans le dépôt de communauté.
- Chloé a enregistré localement son triplet identifiant (tel que défini dans le glossaire métier) lors de sa candidature ; il est conservé sur son téléphone / son ordinateur, uniquement pour les besoins de la procédure d'admission.
- La clé publique de chiffrement de Chloé, créée lors de sa candidature (scénario 2), est connue de ses vérificateurs.
- Le périmètre d'échange de la candidate est limité à ses vérificateurs : elle n'a pas accès aux contenus non publics de la communauté (scénario 2).

## Étapes du scénario

1. L'application de Chloé prépare un message contenant le triplet identifiant qu'elle a enregistré lors de sa candidature.
2. Elle chiffre ce message pour la clé publique d'Émile et pour celle de Chloé, signe l'ensemble et dépose le fichier chiffré sur le dépôt de la communauté, sur la liste des messages destinés à Émile. Le dépôt de la communauté ne révèle que l'existence du message et sa taille.
3. Une fois déposé, ce message n'est pas visible par Chloé, et elle ne peut pas le modifier : le triplet identifiant est engagé auprès du vérificateur.
4. La procédure est répétée pour Fatou et Gerhard : chacun des trois vérificateurs reçoit ainsi, sur sa propre liste de messages, un message chiffré distinct contenant le triplet identifiant déclaré par Chloé.
5. À leur prochaine synchronisation, les applications d'Émile, de Fatou et de Gerhard repèrent les messages chiffrés qui leur sont destinés, vérifient la signature de Chloé et les déchiffrent avec leurs clés privées, qui n'ont jamais quitté leurs appareils : les vérificateurs prennent connaissance du triplet identifiant déclaré.
6. Symétriquement, Émile, Fatou et Gerhard envoient chacun à Chloé un message privé : leur application chiffre, pour la clé publique de Chloé et pour la leur, un message contenant l'adresse de courriel sur laquelle il ou elle souhaite recevoir la copie partielle des documents d'identité de Chloé, puis le dépose sur le dépôt de la communauté, sur la liste des messages destinés à Chloé.
7. À sa prochaine synchronisation, l'application de Chloé repère les trois messages, vérifie les signatures et les déchiffre avec sa clé privée : Chloé dispose des adresses de courriel de ses vérificateurs, auxquelles elle enverra la copie partielle de ses documents d'identité (scénario 3b).

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé (candidate)
    participant AC as Application de Chloé
    participant C as Dépôt de communauté
    participant AE as Applications des vérificateurs
    participant V as Émile, Fatou, Gerhard
    AC->>AC: Chiffre le triplet identifiant pour chaque vérificateur et pour Chloé
    AC->>C: Dépose un fichier chiffré par vérificateur (leurs listes de messages)
    Note over C: Le dépôt révèle l'existence et la taille des fichiers, pas leur contenu
    AE->>C: Synchronisent
    AE->>AE: Vérifient la signature, déchiffrent avec leurs clés privées
    AE->>V: Présentent le triplet identifiant déclaré
    V->>AE: Écrivent leur adresse de courriel
    AE->>AE: Chiffrent pour Chloé et pour eux-mêmes, signent
    AE->>C: Déposent les fichiers chiffrés (liste des messages de Chloé)
    AC->>C: Synchronise
    AC->>AC: Vérifie les signatures, déchiffre avec la clé privée de Chloé
    AC-->>Ch: Présente les adresses de courriel des vérificateurs
```

Ce diagramme montre que l'échange entre la candidate et ses vérificateurs repose sur le même mécanisme que le message privé entre membres (scénario 27a) : chiffrement sur l'appareil de l'expéditeur pour les clés publiques des deux correspondants, signature, dépôt dans le dépôt de la communauté, qui n'est qu'un support de stockage et de synchronisation. Deux spécificités le distinguent : le périmètre, restreint aux seuls vérificateurs de la candidate, qui n'a pas accès aux contenus non publics de la communauté ; et le caractère engagé du message contenant le triplet identifiant, que Chloé ne peut plus voir ni modifier une fois déposé, si bien qu'elle ne peut pas varier le triplet déclaré d'un vérificateur à l'autre. Ce mécanisme a les mêmes limites que le scénario 27a : l'existence des échanges et la taille des fichiers chiffrés sont visibles, et les messages dépendent des clés. Un point reste à trancher : le sort des messages chiffrés dans l'historique du dépôt une fois la procédure d'admission conclue ; le triplet identifiant est effacé de l'appareil de Chloé et les vérificateurs détruisent la copie des documents reçue (scénario 3b), mais rien n'efface de l'historique Git les fichiers chiffrés déposés.

Cas d'utilisation : « Discuter ». Retour à l'analyse : [[rKA Analyse]].