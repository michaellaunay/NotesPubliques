---
statut: brouillon
para: projet
auteurs:
  - Michaël Launay
  - Sergio Arbarviro
confidentialite: publique
publication: notes-publiques
rag: true
titre: "rKA Scénario 38b : Quitter la communauté lorsque l’Annuaire Distribué est actif"
type: document
themes:
  - genie-logiciel
  - scenarios
  - gouvernance
  - decentralisation
  - annuaire-distribue
  - retekunereti
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 38b : Quitter la communauté lorsque l’Annuaire Distribué est actif

## Résumé

Bob quitte la Coopérative des Tilleuls alors que l’Annuaire Distribué est actif. Le processus de départ décrit dans le scénario 38a est complété par la réorganisation des relations entre ses membres « amont » et « aval ».

Pour chaque numéro de case, le membre « aval » de Bob devient le nouveau membre « aval » du membre « amont » correspondant de Bob ; réciproquement, ce membre « amont » devient le nouveau membre « amont » du membre « aval ». L’application met à jour l’Image de l’Annuaire Distribué dans le dépôt et adresse à chacun des membres concernés un message privé contenant les informations et les instructions nécessaires.

Les membres concernés échangent ensuite leurs adresses de courriel par messages privés et mettent à jour leurs fichiers personnels. L’application suit uniquement les métadonnées des messages privés, sans accéder à leur contenu ni pouvoir vérifier les modifications apportées aux fichiers personnels. Elle relance individuellement les membres lorsqu'aucune réaction attendue n'est signalée dans les trois jours suivant l'envoi du message initial.

## Acteurs en jeu

- **Bob** : membre qui quitte la communauté.
- **Les N membres « amont » de Bob** : ils doivent remplacer Bob comme membre « amont » de chacun de ses membres « aval » respectifs.
- **Les N membres « aval » de Bob** : ils doivent remplacer Bob comme membre « aval » de chacun de ses membres « amont » respectifs.
- **Application reteKuneAgi** : met à jour l'Image de l'Annuaire Distribué, envoie les messages privés d'instruction et suit les métadonnées des échanges.
- **Dépôt de communauté** : conserve l'Image de l'Annuaire Distribué et les messages privés chiffrés destinés aux membres.

## Prérequis

- Bob est membre de la communauté et a confirmé son départ conformément au scénario 38a.
- L'Annuaire Distribué est actif dans la communauté.
- La fiche de Bob contient les pseudonymes de ses N membres « amont » et de ses N membres « aval », chacun associé à un numéro de case.
- Les fiches des membres concernés contiennent les références correspondantes à Bob.
- Les membres concernés disposent de leurs propres clés privées et peuvent recevoir des messages privés.
- Les adresses de courriel des membres concernés sont conservées dans leurs fichiers personnels, et non dans l'Image de l'Annuaire Distribué du dépôt.

## Déroulement du scénario

### 1. Déterminer les substitutions à effectuer

Lorsque le départ de Bob est confirmé, l'application récupère dans l'Image de l'Annuaire Distribué les pseudonymes et les clés publiques de ses N membres « amont » et de ses N membres « aval ».

Pour chaque numéro de case `k`, elle établit les substitutions suivantes :

- le membre « amont » n° `k` de Bob devient le nouveau membre « amont » de son membre « aval » n° `k` ;
- le membre « aval » n° `k` de Bob devient le nouveau membre « aval » de son membre « amont » n° `k`.

Il ne s'agit pas d'un nouveau tirage au sort : les substitutions découlent directement des relations existantes dans l'Annuaire Distribué.

### 2. Mettre à jour l'Image de l'Annuaire Distribué

L'application prépare la nouvelle Image de l'Annuaire Distribué dans le dépôt de communauté :

- la fiche de Bob est supprimée de la liste des membres actifs, conformément au scénario 38a ;
- dans la fiche de chacun des N membres « aval » de Bob, la référence à Bob est remplacée, dans la case correspondante, par le pseudonyme et la clé publique du membre « amont » de Bob portant le même numéro de case ;
- dans la fiche de chacun des N membres « amont » de Bob, la référence à Bob est remplacée, dans la case correspondante, par le pseudonyme et la clé publique du membre « aval » de Bob portant le même numéro de case.

Les numéros de case sont conservés. Les autres relations de l'Annuaire Distribué ne sont pas modifiées.

L'Image mise à jour ne contient que les pseudonymes et les clés publiques. Elle ne contient aucune adresse de courriel.

### 3. Informer les membres « aval » de Bob

Pour chacun des N membres « aval » de Bob, l'application envoie un message privé contenant :

- le pseudonyme et la clé publique du membre « amont » de Bob portant le même numéro de case ;
- le numéro de la case dans laquelle cette nouvelle référence doit être enregistrée ;
- l'instruction de remplacer, dans son fichier personnel, la référence à Bob par celle de ce nouveau membre « amont » ;
- l'instruction d'envoyer par message privé à ce nouveau membre « amont » sa propre adresse de courriel.

L'application enregistre la date et l'heure d'envoi de chaque message privé initial. Cet instant constitue le point de départ du délai de suivi applicable au membre concerné.

### 4. Informer les membres « amont » de Bob

Pour chacun des N membres « amont » de Bob, l'application envoie un message privé contenant :

- le pseudonyme du membre « aval » de Bob portant le même numéro de case ;
- le numéro de la case dans laquelle cette nouvelle référence doit être enregistrée ;
- l'avertissement qu'il recevra un message privé légitime de ce nouveau membre « aval », contenant son adresse de courriel ;
- l'instruction de remplacer, dans son fichier personnel, la référence à Bob par celle de ce nouveau membre « aval », et d'y enregistrer l'adresse de courriel qu'il recevra.

L'application enregistre également la date et l'heure d'envoi de chaque message privé initial. Cet instant constitue le point de départ du délai de suivi applicable au membre concerné.

### 5. Échanger les adresses de courriel et mettre à jour les fichiers personnels

Pour chaque numéro de case `k` :

1. Le membre « aval » de Bob n° `k` envoie sa propre adresse de courriel par message privé au membre « amont » de Bob n° `k`.
2. Le membre « amont » de Bob n° `k` reçoit ce message privé et peut alors mettre à jour son fichier personnel : il remplace la référence à Bob par celle de ce nouveau membre « aval » et renseigne l'adresse de courriel reçue.
3. Le membre « aval » de Bob n° `k` met à jour son propre fichier personnel : il remplace la référence à Bob par celle du nouveau membre « amont » et renseigne les informations reçues dans le message initial de l'application.

Les messages privés entre membres sont chiffrés conformément au scénario 27. Leur contenu n'est pas communiqué à l'application.

L'application ne peut donc pas savoir si les destinataires ont effectivement modifié leurs fichiers personnels. Elle peut seulement suivre les métadonnées des messages privés : expéditeur, destinataire et date-heure.

### 6. Suivre les échanges et relancer les membres

L'application suit, pour chaque membre concerné, les métadonnées des messages privés attendus :

- pour un membre « aval » de Bob, l'envoi de son adresse de courriel au nouveau membre « amont » ;
- pour un membre « amont » de Bob, la réception du message privé contenant l'adresse de courriel du nouveau membre « aval ».

Si aucune réaction attendue n'est signalée dans les trois jours suivant l'envoi du message privé initial contenant les instructions, l'application adresse une relance individuelle au membre concerné.

Le délai de trois jours est calculé à partir de la date et de l'heure d'envoi du message privé initial par l'application. Il ne dépend ni de la réception effective ni de la consultation du message, que l'application ne peut pas connaître.

La réception ou l'envoi du message privé attendu constitue uniquement un indice de réalisation de l'échange de coordonnées. Cela ne prouve pas que le fichier personnel a été mis à jour.

### 7. Terminer le scénario

Le scénario est terminé lorsque les échanges de messages privés attendus ont été signalés pour les N paires de membres concernées.

L'application ne peut toutefois pas certifier que les fichiers personnels ont effectivement été mis à jour. La mise à jour de ces fichiers relève de la responsabilité de chaque membre.

Le départ de Bob et la réorganisation des références dans l'Image de l'Annuaire Distribué ne dépendent pas de la vérification de ces modifications locales.

## Diagramme de séquence

```mermaid
sequenceDiagram
    autonumber
    participant Bob
    participant App as Application reteKuneAgi
    participant Depot as Dépôt de communauté
    participant Aval as Membres aval de Bob
    participant Amont as Membres amont de Bob

    Bob->>App: Confirmation du départ (scénario 38a)
    App->>Depot: Lecture des N relations amont et aval de Bob
    Depot-->>App: Pseudonymes, clés publiques et numéros de case

    loop Pour chaque numéro de case k
        Note over App: Le membre amont k devient le nouvel amont du membre aval k, et réciproquement
    end

    App->>Depot: Mise à jour de l'Image de l'Annuaire Distribué
    Note over Depot: Suppression de Bob des membres actifs et substitution des références dans les fiches concernées

    loop Pour chaque membre aval de Bob
        App->>Aval: Message privé : nouveau membre amont, numéro de case et instructions
        Note over App: Enregistrement de la date et de l'heure d'envoi initial
    end

    loop Pour chaque membre amont de Bob
        App->>Amont: Message privé : nouveau membre aval, numéro de case et instructions
        Note over App: Enregistrement de la date et de l'heure d'envoi initial
    end

    loop Pour chaque paire de membres de même numéro k
        Aval->>Amont: Message privé contenant l'adresse de courriel du membre aval
        Note over Aval,Amont: Mise à jour des fichiers personnels par les membres
    end

    Note over App: Le contenu des messages et les fichiers personnels ne sont pas accessibles à l'application

    loop Suivi individuel de chaque membre concerné
        App->>Depot: Lecture des métadonnées des messages privés
        Depot-->>App: Expéditeur, destinataire, date-heure

        alt Réaction attendue signalée
            Note over App: L'échange de coordonnées est signalé
        else Aucune réaction attendue après 3 jours depuis l'envoi initial
            App->>Aval: Relance individuelle si le membre aval n'a pas réagi
            App->>Amont: Relance individuelle si le membre amont n'a pas réagi
        end
    end

    Note over App,Depot: Fin du scénario lorsque les échanges attendus sont signalés ; les mises à jour des fichiers personnels ne sont pas vérifiables
```

## Conclusion

Le départ d'un membre ne nécessite pas de nouveau tirage au sort pour réorganiser l'Annuaire Distribué : les relations existantes déterminent directement les substitutions, par numéro de case. Chaque membre « aval » et chaque membre « amont » du membre sortant retrouve ainsi un correspondant parmi les membres déjà présents dans l'annuaire.

L'application assure la mise à jour de l'Image de l'Annuaire Distribué, transmet les instructions et suit les échanges de messages privés à partir de leurs seules métadonnées. Elle ne connaît ni les adresses de courriel échangées ni le contenu des messages, et ne peut pas contrôler les modifications apportées aux fichiers personnels.

Le suivi repose sur la date et l'heure d'envoi des messages privés initiaux, seule référence temporelle directement contrôlable par l'application. Une absence de réaction entraîne une relance individuelle après trois jours.

## Références

- [[rKA Analyse]]
- [[rKA Glossaire métier]]
- [[rKA Scénario 27 Échanger des messages privés]]
- [[rKA Scénario 38 Quitter la communauté]]
- [[rKA Scénario 03c Admettre un candidat lorsque l’Annuaire Distribué est actif]]
