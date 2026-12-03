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
titre: 'rKA Scénario 3c : Admettre un candidat lorsque l’Annuaire Distribué est actif'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- admission
- decentralisation
- annuaire-distribue
- retekunereti
resume: 'Mise en place de la part de l’Annuaire Distribué d’un nouveau membre après son admission : tirage au sort de ses membres amont et aval, mise à jour de l’image de l’annuaire, échange des adresses de courriel et suivi des échanges avec relance et remplacement des membres qui ne réagissent pas.'
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 3c : Admettre un candidat lorsque l’Annuaire Distribué est actif

## Résumé

Ce scénario décrit les opérations complémentaires effectuées après l'admission d'un nouveau membre lorsque la communauté a activé l'Annuaire Distribué dans sa Charte.

L'admission proprement dite est effectuée conformément au mode choisi par la communauté (scénario 3a ou 3b). Une fois cette admission acquise, l'application organise les relations du nouveau membre avec les autres membres de la communauté.

Elle sélectionne d'abord aléatoirement N membres existants qui deviennent les membres « aval » du nouveau membre. Pour chacun de ces membres « aval », elle sélectionne ensuite l'un de ses propres membres « amont ». Les N membres ainsi sélectionnés deviennent les membres « amont » du nouveau membre. Un même membre ne peut pas être sélectionné plusieurs fois comme membre « amont » : les N membres « amont » doivent être distincts.

L'application met à jour l'Image de l'Annuaire Distribué dans le dépôt de la communauté, puis transmet aux personnes concernées, par messages privés, les informations et les instructions nécessaires à la mise à jour de leurs propres parts de l'annuaire.

Le nouveau membre reçoit également un fichier confidentiel destiné à être conservé sur son appareil. Ce fichier contient les pseudonymes et les clés publiques de ses membres « amont », ainsi que les emplacements dans lesquels il devra enregistrer les adresses de courriel de ses membres « aval ».

Les membres concernés échangent ensuite leurs adresses de courriel par messages privés. Pour suivre l'exécution de ces échanges, les métadonnées des messages (expéditeur, destinataire et date-heure) sont signalées au logiciel. Leur contenu n'est pas communiqué au logiciel.

En l'absence de réaction d'un membre sélectionné, le logiciel déclenche une relance trois jours après l'envoi du message privé initial contenant l'instruction à exécuter. Si aucune réaction n'est enregistrée sept jours après cet envoi initial, le membre concerné est remplacé par un autre membre tiré au sort.

Le logiciel ne peut toutefois pas contrôler directement les modifications effectuées dans les fichiers personnels des membres. Le suivi des échanges permet donc de constater l'envoi des messages attendus, mais pas de vérifier que les destinataires ont effectivement mis à jour leurs fichiers.

## Acteurs

- **Chloé** : nouveau membre de la communauté.
- **Les membres « amont » de Chloé** : membres existants sélectionnés parmi les membres « amont » de ses membres « aval ».
- **Les membres « aval » de Chloé** : membres existants sélectionnés aléatoirement parmi les membres de la communauté.
- **L'application reteKuneAgi** : application qui effectue les tirages au sort, met à jour l'Image de l'Annuaire Distribué, transmet les messages privés contenant les instructions nécessaires et suit les échanges entre les membres.
- **Le dépôt de la communauté** : dépôt dans lequel est enregistrée l'Image de l'Annuaire Distribué, avec les pseudonymes des membres « amont » et « aval » de chaque membre.

## Prérequis

- Chloé a été admise dans la communauté et sa fiche de membre est dans l'état `member`.
- L'Annuaire Distribué est activé dans la Charte de la communauté.
- La Charte définit le nombre N de membres « amont » et de membres « aval » pour chaque membre. À défaut de valeur particulière, le nombre par défaut est cinq.
- La communauté compte suffisamment de membres pour effectuer les sélections nécessaires.
- Les fiches des membres existants contiennent les informations nécessaires pour identifier leurs membres « amont ».
- Le mécanisme de messagerie privée décrit dans le scénario 27 est opérationnel.
- Le logiciel peut recevoir et enregistrer les métadonnées des messages privés échangés entre les membres, sans accéder à leur contenu.
- Chloé et les membres concernés disposent de l'application reteKuneAgi et peuvent synchroniser leurs copies du dépôt de la communauté.

## Déroulement du scénario

### 1. Sélection des membres « aval » du nouveau membre

Une fois l'admission de Chloé enregistrée, l'application sélectionne aléatoirement N membres existants de la communauté.

Ces membres deviennent les membres « aval » de Chloé.

Chaque membre sélectionné est associé à un numéro de case compris entre 1 et N. Cette numérotation permet de retrouver sans ambiguïté les correspondances entre les membres « amont » et « aval » dans les différentes parts de l'Annuaire Distribué.

### 2. Sélection des membres « amont » du nouveau membre

Pour chacun des N membres « aval » sélectionnés à l'étape précédente, l'application choisit aléatoirement l'un de ses propres membres « amont ».

Les N membres ainsi sélectionnés deviennent les membres « amont » de Chloé. Chacun est associé au même numéro de case que le membre « aval » à partir duquel il a été sélectionné.

**Les N membres « amont » doivent être distincts.** Si un membre est sélectionné comme membre « amont » pour plusieurs membres « aval », l'application ne retient qu'une seule de ces sélections et procède à un nouveau tirage pour les autres cases, jusqu'à obtenir N membres « amont » distincts.

Chloé dispose donc de N membres « amont » distincts et de N membres « aval », conformément aux paramètres de la Charte.

### 3. Mise à jour de l'Image de l'Annuaire Distribué

L'application met à jour l'Image de l'Annuaire Distribué dans le dépôt de la communauté afin de tenir compte de l'arrivée de Chloé.

Elle enregistre notamment :

- dans la fiche de Chloé, les pseudonymes de ses N membres « amont » et de ses N membres « aval », avec leur numérotation ;
- dans les fiches des N membres « amont » de Chloé, le pseudonyme de Chloé comme nouveau membre « aval », dans la case correspondant à son numéro ;
- dans les fiches des N membres « aval » de Chloé, le pseudonyme de Chloé comme nouveau membre « amont », dans la case correspondant à son numéro.

Ces modifications sont enregistrées dans le dépôt de la communauté.

Les adresses de courriel ne sont pas inscrites dans l'Image de l'Annuaire Distribué ni dans les fiches de membres du dépôt.

### 4. Transmission des informations et instructions à Chloé

L'application adresse à Chloé un message privé contenant les éléments suivants.

**a) Le fichier personnel de l'Annuaire Distribué**

Chloé reçoit un fichier qu'elle doit conserver confidentiellement sur son ordinateur ou son téléphone et dans lequel elle tiendra à jour sa part de l'Annuaire Distribué.

Ce fichier contient :

- les pseudonymes et les clés publiques de ses N membres « amont », chacun dans une case numérotée ;
- N emplacements vides numérotés, destinés à recevoir les adresses de courriel de ses N membres « aval ».

L'application lui fournit les instructions nécessaires pour compléter et conserver ce fichier.

**b) La liste de ses membres « amont »**

L'application transmet à Chloé la liste des pseudonymes de ses N membres « amont ».

Elle lui demande d'envoyer à chacun d'eux, par message privé, son adresse de courriel.

**c) La liste de ses membres « aval »**

L'application transmet également à Chloé la liste des pseudonymes de ses N membres « aval », chacun associé au numéro de la case correspondante dans son fichier personnel.

Elle l'avertit que chacun de ces membres lui adressera un message privé légitime contenant son adresse de courriel. Chloé devra enregistrer cette adresse dans la case correspondante de son fichier personnel.

### 5. Transmission des instructions aux membres « aval » de Chloé

L'application adresse un message privé à chacun des N membres « aval » de Chloé.

Ce message contient :

- le pseudonyme de Chloé ;
- sa clé publique ;
- le numéro de la case à mettre à jour dans la liste des membres « amont » du destinataire.

L'application indique au destinataire que Chloé devient l'un de ses membres « amont » et qu'il doit mettre à jour sa propre part de l'Annuaire Distribué en conséquence.

Elle lui demande également d'envoyer à Chloé, par message privé, sa propre adresse de courriel.

Le numéro de la case indiqué permet au destinataire de savoir précisément quelle entrée de sa liste de membres « amont » doit être remplacée ou complétée par les informations relatives à Chloé.

La date et l'heure d'envoi de ce message privé initial sont enregistrées par l'application. Elles constituent le point de départ des délais de relance et de remplacement prévus à l'étape 8.

### 6. Transmission des instructions aux membres « amont » de Chloé

L'application adresse un message privé à chacun des N membres « amont » de Chloé.

Ce message contient :

- le pseudonyme de Chloé ;
- un avertissement indiquant qu'ils vont recevoir un message privé légitime de sa part, contenant son adresse de courriel ;
- le numéro de la case à mettre à jour dans leur liste de membres « aval ».

L'application leur demande d'enregistrer l'adresse de courriel de Chloé dans la case indiquée de leur propre part de l'Annuaire Distribué lorsqu'ils recevront son message privé.

La date et l'heure d'envoi de ce message privé initial sont enregistrées par l'application. Elles constituent le point de départ des délais de relance et de remplacement prévus à l'étape 8.

### 7. Échanges de messages et suivi de leur exécution

Chloé, ses membres « amont » et ses membres « aval » exécutent les instructions reçues.

Pour permettre au logiciel de suivre l'avancement des opérations, les échanges de messages privés nécessaires à la mise à jour des fichiers personnels sont signalés à l'application.

Le signalement ne porte que sur les métadonnées suivantes :

- le pseudonyme de l'expéditeur ;
- le pseudonyme du destinataire ;
- la date et l'heure de l'envoi du message.

Le contenu des messages, et notamment les adresses de courriel qu'ils contiennent, n'est pas communiqué au logiciel ni enregistré dans le dépôt de la communauté.

**a) Actions de Chloé**

Chloé envoie un message privé à chacun de ses N membres « amont », contenant son adresse de courriel.

Chaque envoi est signalé à l'application avec les seules métadonnées prévues ci-dessus.

Chloé reçoit ensuite un message privé de chacun de ses N membres « aval », contenant l'adresse de courriel de celui-ci.

Elle complète son fichier personnel en inscrivant les adresses de courriel de ses membres « aval » dans les cases correspondantes.

**b) Actions des membres « aval » de Chloé**

Chaque membre « aval » reçoit de l'application les informations nécessaires pour identifier son nouveau membre « amont ».

Il met à jour sa propre part de l'Annuaire Distribué en remplaçant ou complétant, dans la case indiquée, les informations relatives à son membre « amont » par le pseudonyme et la clé publique de Chloé.

Il envoie ensuite à Chloé un message privé contenant sa propre adresse de courriel. Cet envoi est signalé à l'application.

**c) Actions des membres « amont » de Chloé**

Chaque membre « amont » reçoit de Chloé un message privé contenant son adresse de courriel. Cet envoi est signalé à l'application.

Il enregistre cette adresse dans la case indiquée de sa propre part de l'Annuaire Distribué.

**d) Limites du suivi**

L'application peut constater qu'un message attendu a été envoyé, mais elle ne peut pas vérifier que le destinataire a effectivement modifié son fichier personnel.

Le signalement des échanges constitue donc un indicateur de l'avancement de la procédure, et non une preuve de la bonne exécution de toutes les opérations locales.

### 8. Relances et remplacement des membres qui ne réagissent pas

L'application suit les échanges attendus à partir des métadonnées des messages privés qui lui sont signalées.

Pour chaque membre existant sélectionné comme membre « amont » ou « aval » de Chloé, l'application enregistre la date et l'heure d'envoi du message privé initial contenant l'instruction qui lui est destinée.

**Cette date et cette heure d'envoi constituent le point de départ des deux délais.** Le délai de trois jours et celui de sept jours sont calculés à partir de ce même instant. Ils ne dépendent ni de la réception effective du message ni de sa consultation par le destinataire, car l'application ne peut pas contrôler ces deux événements.

**a) Relance après trois jours**

Si, trois jours après l'envoi du message privé initial, aucun message attendu n'a été signalé de la part du membre concerné, l'application lui adresse une relance par message privé.

Cette relance lui rappelle l'opération à effectuer et l'informe qu'en l'absence de réaction signalée dans les quatre jours suivants, il sera remplacé par un autre membre tiré au sort.

**b) Remplacement après sept jours**

Si, sept jours après l'envoi du message privé initial, aucune réaction attendue n'a été signalée, l'application remplace le membre qui n'a pas réagi par un autre membre tiré au sort.

Le remplacement respecte les règles de sélection définies aux étapes 1 et 2 :

- si le membre remplacé est un membre « aval » de Chloé, l'application tire au sort un autre membre « aval », puis sélectionne l'un de ses membres « amont » ;
- si le membre remplacé est un membre « amont » de Chloé, l'application sélectionne un autre membre « amont » parmi les membres « amont » du membre « aval » correspondant.

Dans tous les cas, les N membres « amont » de Chloé doivent rester distincts. Si le remplacement d'un membre « aval » entraîne la sélection d'un membre « amont » déjà présent dans une autre case, l'application effectue un nouveau tirage pour obtenir une sélection conforme à cette règle d'unicité.

L'application met à jour l'Image de l'Annuaire Distribué dans le dépôt pour tenir compte du remplacement. Elle informe le membre remplacé, le membre nouvellement sélectionné, Chloé et les autres membres concernés par les modifications.

Elle transmet au nouveau membre sélectionné les instructions nécessaires pour établir les échanges de messages et mettre à jour sa propre part de l'annuaire. La date et l'heure d'envoi de ce nouveau message privé initial constituent le point de départ des délais de trois et sept jours applicables à ce nouveau membre.

**c) Cas où Chloé ne réalise pas les échanges attendus**

Chloé doit également effectuer les envois de messages qui lui incombent. L'application peut constater, grâce aux métadonnées, si ces envois ont été effectués et lui adresser une relance trois jours après l'envoi des instructions initiales correspondantes.

En revanche, Chloé étant le nouveau membre dont l'admission est déjà acquise, elle ne peut pas être remplacée par un autre membre dans le cadre de cette procédure. Les conséquences d'une absence persistante de réaction de sa part ne sont pas définies par le présent scénario.

### 9. Fin du scénario

Le scénario est terminé lorsque les échanges de messages attendus ont été signalés à l'application pour les membres concernés, ou lorsque les membres qui n'ont pas réagi dans les délais ont été remplacés et que les nouveaux échanges nécessaires ont été engagés.

À l'issue de ces opérations :

- le dépôt de la communauté contient l'Image de l'Annuaire Distribué mise à jour, avec les pseudonymes des membres « amont » et « aval » concernés ;
- Chloé dispose, dans son fichier personnel confidentiel, des clés publiques de ses membres « amont » et des adresses de courriel de ses membres « aval » ;
- les membres « amont » de Chloé disposent de son adresse de courriel dans leur fichier personnel ;
- les membres « aval » de Chloé disposent de son pseudonyme et de sa clé publique dans leur fichier personnel, et Chloé dispose de leurs adresses de courriel ;
- l'application dispose des métadonnées nécessaires pour retracer les échanges de messages, les relances et les éventuels remplacements.

Les adresses de courriel restent dans les fichiers personnels des membres concernés. Elles ne sont pas publiées dans le dépôt de la communauté ni communiquées au logiciel par le mécanisme de suivi des messages.

Le scénario ne garantit pas que toutes les modifications ont effectivement été réalisées dans les fichiers personnels : il garantit le suivi des échanges attendus et le remplacement des membres qui n'ont pas réagi dans les délais prévus.

## Diagramme de séquence

```mermaid
sequenceDiagram
    actor Chloé
    participant App as Application rKA
    participant Dépôt
    participant Amont as Membres amont
    participant Aval as Membres aval

    Note over Chloé,App: Chloé vient d'être admise dans la communauté

    App->>Dépôt: Consulte les membres existants et leurs relations amont/aval
    App->>App: Sélectionne aléatoirement N membres aval de Chloé

    loop Pour chacun des N membres aval
        App->>Dépôt: Consulte la liste de ses membres amont
        App->>App: Sélectionne aléatoirement un membre amont
    end

    App->>App: Vérifie que les N membres amont sont distincts
    Note over App: En cas de doublon, nouveau tirage jusqu'à obtenir N membres distincts

    App->>Dépôt: Met à jour l'Image de l'Annuaire Distribué
    Note over Dépôt: Enregistre les pseudonymes et les numéros de case

    App-->>Chloé: Message privé : fichier personnel et instructions
    App-->>Chloé: Message privé : liste des membres amont
    App-->>Chloé: Message privé : liste des membres aval et numéros de case

    loop Pour chacun des N membres aval
        App-->>Aval: Message privé initial : pseudonyme et clé publique de Chloé
        App-->>Aval: Instruction de mettre à jour la case amont correspondante
        App-->>Aval: Instruction d'envoyer son adresse de courriel à Chloé
        Note over App,Aval: Enregistre la date-heure d'envoi du message initial
    end

    loop Pour chacun des N membres amont
        App-->>Amont: Message privé initial : pseudonyme de Chloé et numéro de case
        App-->>Amont: Instruction de mettre à jour la case aval correspondante
        Note over App,Amont: Enregistre la date-heure d'envoi du message initial
    end

    loop Pour chacun des N membres amont
        Chloé->>Amont: Message privé contenant son adresse de courriel
        App-->>App: Signalement expéditeur, destinataire, date-heure
        Amont->>Amont: Met à jour son fichier personnel
    end

    loop Pour chacun des N membres aval
        Aval->>Aval: Met à jour son fichier personnel avec le pseudonyme et la clé publique de Chloé
        Aval->>Chloé: Message privé contenant son adresse de courriel
        App-->>App: Signalement expéditeur, destinataire, date-heure
        Chloé->>Chloé: Enregistre l'adresse dans la case correspondante
    end

    Note over App: Le logiciel suit les échanges attendus à partir des métadonnées

    alt Aucun échange attendu signalé dans les 3 jours suivant l'envoi initial
        App-->>Amont: Relance par message privé
        App-->>Aval: Relance par message privé
    else Échanges signalés
        Note over App: Pas de relance pour les échanges concernés
    end

    alt Aucune réaction attendue dans les 7 jours suivant l'envoi initial
        App->>App: Tire au sort un membre de remplacement
        App->>Dépôt: Met à jour l'Image de l'Annuaire Distribué
        App-->>Chloé: Informe du remplacement
        App-->>Amont: Informe les membres concernés
        App-->>Aval: Informe les membres concernés
        App-->>App: Enregistre l'envoi des nouvelles instructions et le nouveau point de départ des délais
    else Réactions signalées dans les délais
        Note over App: Les membres concernés sont conservés
    end

    Note over Chloé,Aval: Les fichiers personnels sont mis à jour par leurs détenteurs
    Note over App: Le logiciel ne contrôle pas directement ces fichiers
    Note over Dépôt: Les adresses de courriel ne sont jamais enregistrées dans le dépôt
```

## Conclusion

Lorsque l'Annuaire Distribué est actif, l'admission d'un nouveau membre entraîne la création de relations avec N membres « amont » et N membres « aval ».

L'application organise ces relations par des tirages au sort. Elle veille notamment à ce que les N membres « amont » du nouveau membre soient distincts. Elle met ensuite à jour l'Image de l'Annuaire Distribué dans le dépôt et transmet aux membres concernés les instructions nécessaires.

Les membres échangent leurs adresses de courriel par messages privés afin que chacun puisse compléter sa propre part de l'annuaire. Les métadonnées de ces échanges sont signalées au logiciel, qui peut ainsi suivre leur réalisation, relancer les membres trois jours après l'envoi de l'instruction initiale et remplacer ceux qui n'ont pas réagi sept jours après cet envoi.

Le point de départ des délais est donc toujours la date et l'heure d'envoi du message privé initial par l'application. Cette référence est retenue parce que c'est la seule date que le logiciel peut contrôler directement ; il ne peut pas connaître avec certitude la date de réception ou de consultation du message.

Ce suivi ne permet toutefois pas de contrôler directement les modifications effectuées dans les fichiers personnels. Le logiciel conserve uniquement les métadonnées des échanges, et non leur contenu ni les adresses de courriel échangées.

La séparation entre les informations du dépôt (pseudonymes et clés publiques), les informations conservées confidentiellement par chaque membre (adresses de courriel) et les métadonnées de suivi permet de disposer d'un dispositif de contact distribué sans publier les coordonnées personnelles des membres dans le dépôt de la communauté.

## Références

- [[rKA Analyse]]
- [[rKA Glossaire métier]]
- [[rKA Scénario 02 Rejoindre une communauté]]
- [[rKA Scénario 03b Admettre un candidat en mode robuste]]
- [[rKA Scénario 27 Échanger des messages privés]]
- [[rKA Scénario 38b Quitter la communauté lorsque l’Annuaire Distribué est actif]]
