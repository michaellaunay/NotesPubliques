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
titre: 'rKA Scénario 38b : Quitter la communauté lorsque l''Annuaire Distribué est actif'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- kuneagi
resume: 'Scénario de départ d''un membre lorsque l''Annuaire Distribué est actif : substitution déterministe, case par case, de ses membres amont et aval, mise à jour de l''Image de l''Annuaire Distribué, notifications par messages privés et exécution des instructions par les membres concernés.'
schema_version: 1
uid: 01M7AK89VGMPQ8GTD0868QZWGM
date_creation: 2026-12-03
langue: fr
date_modification: 2026-12-03
metadata_verifiees: false
---

# **Quitter la communauté lorsque l'Annuaire Distribué est actif**

## Résumé

Lorsque le membre quitte la communauté, le système substitue à ce membre démissionnaire, case par case, ses membres "amont" et ses membres "aval" : le membre "amont" n°k du démissionnaire devient le membre "amont" n°k de son membre "aval" n°k, et le membre "aval" n°k du démissionnaire devient le membre "aval" n°k de son membre "amont" n°k. Le système met à jour l'Image de l'Annuaire Distribué, puis envoie par messages privés aux membres "aval" et "amont" du démissionnaire les données et instructions nécessaires. Les membres "amont" et les membres "aval" du membre démissionnaire exécutent les instructions reçues du système.

## Acteurs en jeu

- **Bob** : le membre démissionnaire, dont la clé est révoquée et qui ne reçoit plus aucune notification.
- **Les membres "aval" de Bob** : N membres, qui reçoivent le pseudonyme et la clef publique de leur nouveau membre "amont" et qui envoient à celui-ci leur adresse de courriel.
- **Les membres "amont" de Bob** : N membres, qui reçoivent le pseudonyme de leur nouveau membre "aval" et qui inscrivent l'adresse de courriel de celui-ci dans leur part.
- **Application reteKuneAgi** : effectue les substitutions, met à jour l'Image de l'Annuaire Distribué et envoie les messages privés.
- **Dépôt de communauté** : porte l'Image de l'Annuaire Distribué, c'est-à-dire les listes des pseudonymes des membres "amont" et "aval" portées par les fiches de membres.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la légalité des mises à jour de fiches.

## Prérequis

- L'Annuaire Distribué est actif : la charte l'a prévu et fixe N, le nombre de membres "amont" (et donc aussi de membres "aval") de chaque membre (cinq par défaut).
- Bob est membre de la communauté, et la fiche de Bob, dans le dépôt de communauté, porte les listes numérotées de 1 à N de ses membres "aval" et de ses membres "amont".
- Bob a engagé sa démission (scénario 38a) : il la confirme après le délai de réflexion [fixé par la charte et repéré grâce à l'horloge centrale / *lors de son deuxième passage sur l'interface de démission*] ; sa clé est révoquée, il sort de ses groupes de travail et ses Jetons de Priorité sont retirés.
- Chacun des membres "amont" et "aval" de Bob conserve sur son ordinateur ou son téléphone sa part d'Annuaire Distribué, fichier non partagé contenant les clefs publiques de ses membres "amont" et les adresses de courriel de ses membres "aval", et la tient à jour.

## Étapes du scénario

1. Bob quitte la communauté (scénario 38a) : il confirme sa démission après le délai de réflexion ; sa clé est révoquée, il sort de ses groupes de travail et ses Jetons de Priorité sont retirés. Ce qu'il a écrit reste attribué à son pseudonyme : un historique signé et copié ne s'efface pas ; la quarantaine (six mois par défaut) l'empêche de revenir aussitôt sous une identité vierge et un nouveau pseudonyme.
2. Le système lit, sur la fiche de Bob, les listes numérotées de ses N membres "amont" et de ses N membres "aval". La substitution est déterministe, et ne nécessite aucun tirage au sort : pour chaque numéro de case k, le membre "amont" n°k de Bob est substitué à Bob auprès du membre "aval" n°k de Bob, et devient son nouveau membre "amont" ; symétriquement, le membre "aval" n°k de Bob est substitué à Bob auprès du membre "amont" n°k de Bob, et devient son nouveau membre "aval". C'est la même numérotation de 1 à N qui a servi à constituer les parts lors de l'admission (scénario 3c).
3. Le système met à jour l'Image de l'Annuaire Distribué : dans les fiches de membres des membres concernés, la case numérotée correspondant à Bob reçoit le pseudonyme du membre substitué. Chaque mise à jour est signée ; le vérificateur (les scripts de contrôle) contrôle la légalité des mises à jour et les signatures avant qu'une autorité fusionne les écritures dans le dépôt de communauté.
4. Le système envoie un message privé (défini au scénario 27) à chacun des N membres "aval" de Bob. Ce message contient :
   - le pseudonyme et la clef publique du membre "amont" de Bob portant le même numéro de case, substitué à Bob, et qui devient son nouveau membre "amont" ;
   - l'instruction de mettre à jour dans sa part d'Annuaire Distribué, avec le pseudonyme et la clef publique de son nouveau membre "amont", la case numérotée, parmi ses propres membres "amont", correspondant à Bob ;
   - l'instruction d'envoyer par message privé à ce nouveau membre "amont" sa propre adresse de courriel (à savoir celle du membre "aval" concerné de Bob).
5. Le système envoie un message privé à chacun des N membres "amont" de Bob. Ce message contient :
   - le pseudonyme du membre "aval" de Bob portant le même numéro de case, substitué à Bob, et qui devient son nouveau membre "aval" ;
   - l'avertissement de l'arrivée d'un message privé légitime provenant de ce nouveau membre "aval", pour mise à jour de sa part de l'Annuaire Distribué ;
   - l'instruction, à la réception du message privé contenant l'adresse de courriel de son nouveau membre "aval", de mettre à jour, avec cette adresse de courriel, la case numérotée, parmi ses propres membres "aval", correspondant à Bob, dans sa part d'Annuaire Distribué.
6. Les membres "amont" et les membres "aval" de Bob exécutent les instructions reçues du système : chacun des membres "aval" met à jour sa part d'Annuaire Distribué et envoie, par message privé, son adresse de courriel à son nouveau membre "amont" ; chacun des membres "amont" inscrit, à réception de ce message privé, cette adresse de courriel dans la case indiquée de sa part d'Annuaire Distribué.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant Av as N membres aval de Bob
    participant Am as N membres amont de Bob
    A->>C: Lit les listes numérotées de la fiche de Bob
    A->>C: Met à jour l'Image de l'Annuaire Distribué (substitutions)
    A->>Av: Message privé : nouveau membre amont et instructions
    A->>Am: Message privé : nouveau membre aval et instructions
    Av->>Av: Mettent à jour leur part
    Av->>Am: Envoient leur adresse de courriel par message privé
    Am->>Am: Inscivent l'adresse reçue dans leur part
```

Ce diagramme montre que le départ d'un membre est le pendant symétrique de son admission dans l'Annuaire Distribué (scénario 3c) : la substitution s'appuie sur la même numérotation des cases de 1 à N, et elle est déterministe, là où l'admission exigeait un tirage au sort vérifiable. Bob n'est pas notifié : sa clé est révoquée, et aucune adresse de courriel ne transite par les dépôts, qui ne portent que des pseudonymes ; les adresses circulent par messages privés et ne vivent que dans les parts individuelles, fichiers non partagés. Trois points restent à trancher : le cas d'un membre "amont" ou "aval" substitué qui quitte la communauté à son tour avant que la chaîne de mises à jour ne soit achevée, le comportement du système quand une case est vide (communauté trop petite pour avoir pourvu toutes les cases lors de l'admission), et l'actualisation des parts des membres "amont" survivants lorsque le membre substitué à Bob change ensuite d'adresse de courriel, le mécanisme de notification étant défini au scénario 3c.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].