---
scenario: "27a"
title: "Envoyer un message privé à un autre membre de la communauté"
application: "reteKuneAgi"
---

# rKA Scénario 27a — Envoyer un message privé à un autre membre de la communauté

## Résumé

Alice souhaite envoyer un message privé à Bob, un autre membre de sa communauté, sans que les autres membres puissent en lire le contenu.

Depuis son application reteKuneAgi, Alice sélectionne Bob comme destinataire et rédige son message. L’application récupère la clé publique de chiffrement de Bob dans sa fiche de membre, puis chiffre le message de façon à ce que Bob puisse le lire, mais qu’Alice puisse également retrouver sa propre copie du message envoyé. Elle signe ensuite le fichier chiffré et le dépose dans le dépôt de la communauté, sur la liste des messages destinés à Bob.

Lorsque l’application de Bob se synchronise avec le dépôt, elle détecte le nouveau message, le déchiffre à l’aide de la clé privée de Bob, conservée sur son appareil, et le lui présente.

Le dépôt ne permet pas de lire le contenu du message. Il révèle néanmoins l’existence du message chiffré et sa taille. L’envoi et la réception ne sont pas instantanés : ils interviennent lors des synchronisations respectives des appareils avec le dépôt.

## Acteurs

- **Alice** : membre de la communauté, expéditrice du message privé.
- **Bob** : membre de la même communauté, destinataire du message privé.
- **Application reteKuneAgi d’Alice** : permet de rédiger le message, de le chiffrer, de le signer et de le déposer.
- **Application reteKuneAgi de Bob** : détecte le message qui lui est destiné, le déchiffre et le présente à Bob.
- **Dépôt de la communauté** : conserve les fichiers des messages privés, notamment dans la liste des messages destinés à chaque membre.

## Prérequis

- Alice et Bob sont membres de la même communauté.
- La fiche de membre de Bob, dans le dépôt de la communauté, contient sa clé publique de chiffrement.
- La fiche de membre d’Alice contient sa clé publique de chiffrement.
- Alice et Bob disposent chacun de leur paire de clés de chiffrement, dont la clé privée est conservée sur leur appareil et ne quitte jamais celui-ci.
- Les appareils d’Alice et de Bob disposent d'une application reteKuneAgi et peuvent synchroniser leur copie du dépôt avec le dépôt de la communauté.

## Déroulement

### 1. Rédaction du message

Alice ouvre la fiche de Bob dans l'application reteKuneAgi et sélectionne la fonction « Message privé ».

L'application ouvre un espace de rédaction. Alice y écrit son message.

Elle confirme ensuite l'envoi.

### 2. Chiffrement et signature du message

L'application d'Alice récupère dans le dépôt de la communauté les clés publiques de chiffrement :

- celle de Bob, le destinataire ;
- celle d'Alice, l'expéditrice.

Elle chiffre le message de manière à ce qu'il puisse être déchiffré à l'aide de la clé privée de Bob, mais aussi à l'aide de la clé privée d'Alice. Cette seconde possibilité permet à Alice de retrouver et de lire ultérieurement les messages qu'elle a envoyés.

L'application signe le fichier chiffré avec la clé privée de signature d'Alice. La signature permet de vérifier que le fichier provient bien d'Alice et qu'il n'a pas été modifié depuis sa signature.

Le contenu du message en clair et les clés privées ne sont pas transmis au dépôt.

### 3. Dépôt du message

L'application d'Alice dépose le fichier chiffré et signé dans le dépôt de la communauté, sur la liste des messages destinés à Bob.

Le message devient ainsi disponible pour les applications de Bob lors de leur prochaine synchronisation avec le dépôt.

Les autres membres de la communauté peuvent constater l'existence du fichier chiffré et en connaître la taille, mais ils ne peuvent pas en lire le contenu.

### 4. Réception et lecture du message

Lorsque l'application de Bob se synchronise avec le dépôt de la communauté, elle repère le nouveau fichier chiffré qui lui est destiné.

Elle vérifie la signature du fichier à l'aide de la clé publique de signature d'Alice, puis déchiffre le message à l'aide de la clé privée de chiffrement de Bob, conservée sur son appareil.

L'application présente alors le message à Bob, qui peut le lire.

### 5. Réponse éventuelle de Bob

Si Bob souhaite répondre à Alice, il utilise la même fonction « Message privé ».

Son application chiffre alors sa réponse pour les clés publiques de chiffrement d'Alice et de Bob, signe le fichier avec la clé privée de signature de Bob et le dépose dans le dépôt de la communauté, sur la liste des messages destinés à Alice.

L'application d'Alice récupère et déchiffre la réponse lors de sa prochaine synchronisation.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    actor Alice
    participant AA as Application d'Alice
    participant D as Dépôt de la communauté
    participant AB as Application de Bob
    actor Bob

    Alice->>AA: Sélectionne Bob et rédige un message privé
    AA->>D: Récupère les clés publiques de Bob et d'Alice
    D-->>AA: Transmet les clés publiques
    AA->>AA: Chiffre le message pour Bob et Alice
    AA->>AA: Signe le fichier chiffré
    AA->>D: Dépose le fichier sur la liste des messages destinés à Bob

    Note over D: Le dépôt révèle l'existence<br/>et la taille du fichier chiffré,<br/>mais pas son contenu

    AB->>D: Synchronise sa copie du dépôt
    D-->>AB: Transmet le fichier chiffré
    AB->>AB: Vérifie la signature d'Alice
    AB->>AB: Déchiffre avec la clé privée de Bob
    AB-->>Bob: Présente le message
    Bob->>AB: Rédige éventuellement une réponse

    AB->>D: Dépose la réponse chiffrée pour Alice et Bob,<br/>signée par Bob
    AA->>D: Synchronise sa copie du dépôt
    D-->>AA: Transmet la réponse chiffrée
    AA->>AA: Vérifie la signature de Bob
    AA->>AA: Déchiffre avec la clé privée d'Alice
    AA-->>Alice: Présente la réponse
```

## Conclusion

Le message privé permet à deux membres de la communauté d'échanger des informations dont le contenu n'est lisible que par eux.

La confidentialité repose sur le chiffrement effectué sur l'appareil de l'expéditeur, à l'aide des clés publiques des deux correspondants. Les clés privées ne quittent jamais les appareils de leurs détenteurs. La signature garantit l'authenticité du fichier et permet de détecter toute modification ultérieure.

Le dépôt de la communauté joue uniquement le rôle de support de stockage et de synchronisation. Il n'a pas besoin de connaître le contenu des messages pour les rendre disponibles à leurs destinataires.

Ce mécanisme ne constitue pas une messagerie instantanée : les messages sont envoyés et reçus à l'occasion des synchronisations des appareils avec le dépôt. Par ailleurs, l'existence des échanges et la taille des fichiers chiffrés restent visibles dans le dépôt.

## Références

- Scénario générique : [KR Scénario 27 — Envoyer un message privé](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/87bdcca43aed399327e5a71db953a8f787229bb2/kunereti/Analyse/KR%20Sc%C3%A9nario%2027%20Envoyer%20un%20message%20priv%C3%A9.md)
- [Présentation de reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/pr%C3%A9sentation_reteKuneAgi.md)
- [Analyse des scénarios reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Analyse.md)
- [Glossaire métier reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Glossaire%20m%C3%A9tier.md)