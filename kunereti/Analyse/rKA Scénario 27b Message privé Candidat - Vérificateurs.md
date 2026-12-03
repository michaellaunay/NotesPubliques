---
scenario: "27b"
title: "Échanger des messages privés entre un candidat et ses vérificateurs"
application: "reteKuneAgi"
---

# rKA Scénario 27b — Échanger des messages privés entre un candidat et ses vérificateurs

## Résumé

Ce scénario décrit les échanges de messages privés entre Chloé, candidate à l'admission en mode robuste, et les membres tirés au sort pour vérifier son identité et les conditions de son admission.

Les premières vérifications automatisées prévues par le scénario 03b ont été effectuées avec succès. Les vérificateurs ont été désignés et la candidature de Chloé est passée à l'état `under_verification`.

Chloé a enregistré localement son triplet identifiant lors de sa candidature. Son application crée automatiquement un message privé individuel à destination de chacun des vérificateurs. Chaque message contient le triplet identifiant de Chloé et est chiffré à l'aide des clés publiques du vérificateur destinataire et de Chloé. Le message est déposé dans le dépôt de la communauté, sur la liste des messages destinés au vérificateur concerné. Chloé ne peut ni consulter ni modifier le message ainsi généré.

En retour, chaque vérificateur envoie à Chloé un message privé contenant l'adresse électronique à laquelle il souhaite recevoir la copie partielle de ses documents officiels d'identité.

Ces échanges ont lieu pendant toute la période où la candidature est dans l'état `under_verification`. Ils permettent à Chloé de transmettre ensuite séparément à chaque vérificateur les documents nécessaires à la vérification de son identité, conformément au scénario 03b.

## Acteurs

- **Chloé** : candidate à l'admission en mode robuste.
- **Émile, Fatou et Gerhard** : membres tirés au sort pour vérifier les données d'identité de Chloé et les conditions de son admission.
- **Application reteKuneAgi de Chloé** : génère et chiffre automatiquement les messages contenant le triplet identifiant, puis les dépose dans le dépôt de la communauté.
- **Applications reteKuneAgi des vérificateurs** : récupèrent les messages qui leur sont destinés, les déchiffrent et permettent à leurs destinataires d'y accéder.
- **Dépôt de la communauté** : conserve les messages privés chiffrés jusqu'à leur récupération par leurs destinataires.

## Prérequis

- Chloé a présenté sa candidature selon le scénario 02.
- Les premières vérifications automatisées prévues par le scénario 03b ont été effectuées avec succès :
  - présomption d'humanité ;
  - unicité du pseudonyme parmi les membres.
- Les vérificateurs de Chloé ont été désignés : Émile, Fatou et Gerhard.
- La candidature de Chloé est passée de l'état `applied` à l'état `under_verification`.
- Chloé a enregistré localement son triplet identifiant, conformément au scénario 02 et à la définition du glossaire métier.
- Les fiches de membre des vérificateurs et de Chloé contiennent leurs clés publiques de chiffrement respectives.
- Chloé et les vérificateurs disposent chacun d'une application reteKuneAgi et peuvent synchroniser leur copie du dépôt avec le dépôt de la communauté.

## Déroulement

### 1. Envoi du triplet identifiant de Chloé aux vérificateurs

Lorsque la candidature de Chloé passe à l'état `under_verification`, l'application de Chloé prépare un message privé individuel pour chacun des vérificateurs désignés.

Chaque message contient le triplet identifiant que Chloé a enregistré lors de sa candidature. L'application chiffre le message pour deux destinataires :

- le vérificateur auquel le message est adressé ;
- Chloé elle-même, afin qu'elle puisse retrouver et lire ultérieurement le message envoyé si nécessaire.

L'application signe le fichier chiffré avec la clé privée de signature de Chloé, puis le dépose dans le dépôt de la communauté, sur la liste des messages destinés au vérificateur concerné.

Cette opération est répétée séparément pour Émile, Fatou et Gerhard.

La génération et l'envoi des messages sont entièrement automatiques. Chloé ne peut ni consulter le contenu des messages ainsi générés dans l'interface d'envoi, ni le modifier, ni substituer un autre triplet identifiant à celui qu'elle a déclaré lors de sa candidature.

Le dépôt de la communauté ne révèle que l'existence des messages chiffrés et leur taille. Il ne permet pas d'en lire le contenu.

### 2. Réception du triplet identifiant par les vérificateurs

Lors de leur prochaine synchronisation avec le dépôt de la communauté, les applications d'Émile, de Fatou et de Gerhard détectent chacune le nouveau message qui leur est destiné.

Chaque application vérifie la signature du fichier à l'aide de la clé publique de signature de Chloé, puis déchiffre le message à l'aide de la clé privée de chiffrement de son utilisateur.

Le vérificateur peut alors prendre connaissance du triplet identifiant déclaré par Chloé.

Il conserve cette information pour la comparer aux données figurant sur les documents officiels d'identité que Chloé lui transmettra ultérieurement par courrier électronique, conformément au scénario 03b.

### 3. Envoi des adresses électroniques des vérificateurs à Chloé

Chaque vérificateur prépare à son tour un message privé individuel à destination de Chloé.

Ce message contient l'adresse électronique à laquelle le vérificateur souhaite recevoir la copie partielle des documents officiels d'identité de Chloé.

Chaque vérificateur chiffre son message à l'aide des clés publiques de chiffrement de Chloé et de lui-même, afin que le message puisse être lu par ses deux correspondants. Il le signe avec sa propre clé privée de signature et le dépose dans le dépôt de la communauté, sur la liste des messages destinés à Chloé.

Émile, Fatou et Gerhard effectuent chacun cette opération.

### 4. Réception des adresses électroniques par Chloé

Lors de sa prochaine synchronisation avec le dépôt de la communauté, l'application de Chloé détecte les trois nouveaux messages qui lui sont destinés.

Elle vérifie les signatures des messages à l'aide des clés publiques de signature des vérificateurs, puis les déchiffre à l'aide de la clé privée de chiffrement de Chloé.

Elle présente à Chloé les trois adresses électroniques communiquées :

- celle d'Émile ;
- celle de Fatou ;
- celle de Gerhard.

Chloé peut désormais envoyer séparément à chacun des vérificateurs la copie partielle des documents officiels d'identité nécessaire à la vérification de son identité, conformément au scénario 03b.

## Diagramme de séquence Mermaid

```mermaid id="rdb8x9"
sequenceDiagram
    actor Chloé
    participant AC as Application de Chloé
    participant D as Dépôt de la communauté
    participant AE as Application d'Émile
    actor Émile
    participant AF as Application de Fatou
    actor Fatou
    participant AG as Application de Gerhard
    actor Gerhard

    Note over Chloé,AC: La candidature est dans l'état under_verification<br/>Le triplet identifiant est conservé localement

    AC->>AC: Génère le message contenant le triplet
    AC->>AC: Chiffre pour Émile et Chloé
    AC->>AC: Signe le fichier chiffré
    AC->>D: Dépose le message destiné à Émile

    AC->>AC: Génère le message contenant le triplet
    AC->>AC: Chiffre pour Fatou et Chloé
    AC->>AC: Signe le fichier chiffré
    AC->>D: Dépose le message destiné à Fatou

    AC->>AC: Génère le message contenant le triplet
    AC->>AC: Chiffre pour Gerhard et Chloé
    AC->>AC: Signe le fichier chiffré
    AC->>D: Dépose le message destiné à Gerhard

    Note over AC,D: Les messages sont générés automatiquement.<br/>Chloé ne peut ni les consulter dans l'interface d'envoi<br/>ni les modifier.

    AE->>D: Synchronisation
    D-->>AE: Message chiffré destiné à Émile
    AE->>AE: Vérifie la signature et déchiffre
    AE-->>Émile: Présente le triplet identifiant

    AF->>D: Synchronisation
    D-->>AF: Message chiffré destiné à Fatou
    AF->>AF: Vérifie la signature et déchiffre
    AF-->>Fatou: Présente le triplet identifiant

    AG->>D: Synchronisation
    D-->>AG: Message chiffré destiné à Gerhard
    AG->>AG: Vérifie la signature et déchiffre
    AG-->>Gerhard: Présente le triplet identifiant

    Émile->>AE: Rédige un message avec son adresse email
    AE->>AE: Chiffre pour Chloé et Émile
    AE->>AE: Signe le fichier chiffré
    AE->>D: Dépose le message destiné à Chloé

    Fatou->>AF: Rédige un message avec son adresse email
    AF->>AF: Chiffre pour Chloé et Fatou
    AF->>AF: Signe le fichier chiffré
    AF->>D: Dépose le message destiné à Chloé

    Gerhard->>AG: Rédige un message avec son adresse email
    AG->>AG: Chiffre pour Chloé et Gerhard
    AG->>AG: Signe le fichier chiffré
    AG->>D: Dépose le message destiné à Chloé

    AC->>D: Synchronisation
    D-->>AC: Trois messages chiffrés destinés à Chloé
    AC->>AC: Vérifie les signatures et déchiffre
    AC-->>Chloé: Présente les trois adresses électroniques

    Note over Chloé: Chloé peut maintenant envoyer séparément<br/>les copies partielles de ses documents<br/>à chaque vérificateur par courrier électronique
```

## Conclusion

Ce scénario organise les échanges privés nécessaires à la vérification d'une candidature en mode robuste, une fois que celle-ci est passée à l'état `under_verification`.

Le triplet identifiant est transmis automatiquement et séparément à chaque vérificateur, sous la forme d'un message chiffré dont le contenu ne peut pas être modifié par Chloé. Chaque vérificateur transmet ensuite à Chloé, par un message privé distinct, l'adresse électronique à laquelle il souhaite recevoir les documents nécessaires à la vérification.

Les messages privés sont stockés sous forme chiffrée dans le dépôt de la communauté. Leur contenu n'est accessible qu'à leurs destinataires respectifs. Le dépôt ne révèle que l'existence des messages et leur taille.

La transmission des documents officiels d'identité par courrier électronique et leur examen par les vérificateurs relèvent du scénario 03b, et non du présent scénario.

## Références

- [Scénario 03b — Admettre un candidat en mode robuste](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Sc%C3%A9nario%2003b%20Admettre%20un%20candidat%20en%20mode%20robuste.md)
- [Scénario 27a — Envoyer un message privé à un autre membre de la communauté](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/87bdcca43aed399327e5a71db953a8f787229bb2/kunereti/Analyse/KR%20Sc%C3%A9nario%2027%20Envoyer%20un%20message%20priv%C3%A9.md)
- [Présentation de reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/pr%C3%A9sentation_reteKuneAgi.md)
- [Analyse des scénarios reteKuneAgi, version du 20 novembre 2026](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/59ab10af8f58a770a9c8a4c4112dde6f69df8cd5/kunereti/Analyse/rKA%20Analyse.md)
- [Glossaire métier reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Glossaire%20m%C3%A9tier.md)