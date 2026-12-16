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
titre: 'rKA Scénario 03c : Admettre un candidat lorsque l''Annuaire Distribué est actif'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- kuneagi
resume: 'Scénario d''intégration d''un nouveau membre dans l''Annuaire Distribué : tirage au sort vérifiable de ses N membres aval et de leurs membres amont, mise à jour de l''Image de l''Annuaire Distribué, distribution des parts par messages privés et exécution des instructions par les membres concernés ; suivi des échanges par leurs seules métadonnées, relance trois jours après l''envoi initial et remplacement sept jours après l''envoi initial des membres qui n''ont pas réagi.'
schema_version: 1
uid: 01M7AK89VGMPQ8GTD0868QZWGL
date_creation: 2026-12-01
langue: fr
date_modification: 2026-12-16
metadata_verifiees: false
---

# **Admettre un candidat lorsque l'Annuaire Distribué est actif**

## Résumé

Lorsque le candidat est admis (scénarios 3a ou 3b), le système l'intègre à l'Annuaire Distribué : il choisit aléatoirement N membres existants, qui seront ses membres "aval", puis, pour chacun de ces membres "aval", un de ses membres "amont", qui seront les membres "amont" du nouveau membre. Il met à jour l'Image de l'Annuaire Distribué dans le dépôt de communauté, puis envoie par messages privés au nouveau membre, à ses membres "aval" et à ses membres "amont" les données et instructions nécessaires. Le nouveau membre, ses membres "aval" et ses membres "amont" exécutent les instructions reçues du système. Le logiciel suit ces échanges par leurs seules métadonnées (expéditeur, destinataire, date et heure, jamais le contenu) : il relance les membres qui n'ont pas réagi trois jours après l'envoi du message initial, puis les remplace sept jours après.

## Acteurs en jeu

- **Chloé** : le nouveau membre, qui reçoit et tient à jour sa part d'Annuaire Distribué.
- **Les membres "aval" de Chloé** : N membres existants, tirés au sort, qui reçoivent le pseudonyme et la clef publique de Chloé et lui envoient leur adresse de courriel.
- **Les membres "amont" de Chloé** : N membres existants, sélectionnés aléatoirement parmi les membres "amont" des membres "aval", qui reçoivent le pseudonyme de Chloé et inscrivent son adresse de courriel dans leur part.
- **Application reteKuneAgi** : effectue le tirage, met à jour l'Image de l'Annuaire Distribué, envoie les messages privés, suit les échanges par leurs métadonnées, relance et remplace les membres qui ne réagissent pas.
- **Dépôt de communauté** : porte l'Image de l'Annuaire Distribué, c'est-à-dire les listes des pseudonymes des membres "amont" et "aval" portées par les fiches de membres.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la légalité des mises à jour de fiches.

## Prérequis

- La fiche de Chloé est à l'état `member` : elle vient d'être admise par le mode léger (scénario 3a) ou par le mode robuste (scénario 3b).
- La charte active l'Annuaire Distribué et fixe N, le nombre de membres "amont" (et donc aussi de membres "aval") de chaque membre (cinq par défaut).
- L'Image de l'Annuaire Distribué est portée par les fiches de membres du dépôt de communauté : pour chaque membre, la liste des pseudonymes de ses N membres "aval" et celle de ses N membres "amont", chacun de ces membres étant numéroté de 1 à N.
- La communauté compte assez de membres pour que le tirage soit possible : au moins N membres existants, tous différents, dont chacun des membres "aval" choisis possède au moins un membre "amont" à transmettre. Dans une communauté trop récente pour cela, l'Annuaire Distribué ne peut pas être alimenté ; c'est le fondateur qui constitue les premières parts.
- Chaque membre conserve sur son ordinateur ou son téléphone un fichier non partagé : sa part d'Annuaire Distribué, contenant les clefs publiques de ses membres "amont" et les adresses de courriel de ses membres "aval".
- La messagerie privée (scénario 27a) est opérationnelle.
- L'application peut recevoir et enregistrer les métadonnées des messages privés (pseudonymes de l'expéditeur et du destinataire, date et heure de l'envoi), sans jamais accéder à leur contenu.

## Étapes du scénario

1. L'application de n'importe quel membre calcule le tirage au sort vérifiable : N membres existants sont choisis ; ils seront les membres "aval" de Chloé. Les N membres "aval" de Chloé doivent être tous différents : si la sélection aléatoire conduit à retenir deux fois ou plus le même membre "aval", le tirage est recommencé, de façon déterministe (la suite des tirages repose sur la même graine publique, si bien que tous les appareils aboutissent au même résultat), jusqu'à aboutir à un membre "aval" différent de ceux déjà retenus. Pour chacun de ces N membres "aval", le système sélectionne aléatoirement un de ses membres "amont", qui seront les membres "amont" de Chloé. Les N membres "amont" de Chloé doivent être tous différents : si la sélection aléatoire conduit à retenir deux fois ou plus le même membre "amont", le tirage est recommencé, de façon déterministe (la suite des tirages repose sur la même graine publique, si bien que tous les appareils aboutissent au même résultat), jusqu'à aboutir à un membre "amont" différent de ceux déjà retenus. Le rang de chaque membre est l'empreinte de la graine et de son identifiant ; le résultat est le même sur tous les appareils.
2. Le système met à jour, en fonction de ces changements, l'Image de l'Annuaire Distribué : la liste des pseudonymes des membres "amont" et "aval" concernés, y compris celle de la fiche de Chloé ; chacun de ses N membres "amont" y gagne Chloé comme membre "aval", et chacun de ses N membres "aval" y gagne Chloé comme membre "amont", chacun dans la case de son numéro. Aucune adresse de courriel n'y est inscrite : elles ne vivent que dans les parts individuelles. Chaque mise à jour est signée ; le vérificateur (les scripts de contrôle) recalcule le tirage et contrôle les signatures avant qu'une autorité fusionne les écritures dans le dépôt de communauté.
3. Le système envoie un message privé (défini au scénario 27a) à Chloé. Ce message contient :
   - un fichier, à conserver confidentiel, dans lequel Chloé tiendra à jour les données de sa part d'Annuaire Distribué, et contenant les instructions pour le faire. Ce fichier contient les clefs publiques et les pseudonymes de ses N membres "amont", chacun dans sa case numérotée, et N emplacements vides numérotés dans lesquels elle inscrira les adresses de courriel de ses N membres "aval" ;
   - la liste des pseudonymes des N membres "amont" de Chloé, avec instruction d'envoyer à chacun, dans un message privé, l'adresse de courriel de Chloé ;
   - la liste des pseudonymes des N membres "aval" de Chloé, chacun associé à son numéro de case, avec l'avertissement de l'arrivée d'un message privé légitime provenant de ce membre "aval", et contenant l'adresse de courriel de ce membre "aval" à inscrire dans la case correspondante de la part d'Annuaire Distribué de Chloé.
4. Le système envoie un message privé à chacun des N membres "aval" de Chloé. Ce message contient :
   - le pseudonyme et la clef publique de Chloé, avec instruction de mettre à jour, dans sa fiche de membre du dépôt de communauté, la case numérotée correspondant à celui de ses membres "amont" qui a été modifié par l'arrivée de Chloé ;
   - l'instruction d'envoyer par message privé à Chloé l'adresse de courriel du membre "aval" concerné.
   La date et l'heure d'envoi de ce message privé initial sont enregistrées par l'application : elles constituent le point de départ des délais de relance et de remplacement (étape 7).
5. Le système envoie un message privé à chacun des N membres "amont" de Chloé. Ce message contient :
   - le pseudonyme de Chloé ;
   - l'avertissement de l'arrivée d'un message privé légitime provenant de Chloé, avec une nouvelle adresse de courriel à insérer dans sa part de l'Annuaire Distribué ;
   - le numéro de la case, dans la liste de ses propres membres "aval", à mettre à jour avec cette adresse de courriel.
   La date et l'heure d'envoi de ce message privé initial sont enregistrées par l'application : elles constituent le point de départ des délais de relance et de remplacement (étape 7).
6. Chloé, ses membres "aval" et ses membres "amont" exécutent les instructions reçues du système : Chloé inscrit les adresses de courriel de ses membres "aval" dans les cases correspondantes de sa part d'Annuaire Distribué et envoie son adresse de courriel, par message privé, à chacun de ses membres "amont" ; chacun de ses membres "aval" met à jour sa fiche de membre dans le dépôt de communauté et envoie son adresse de courriel à Chloé par message privé ; chacun de ses membres "amont" inscrit l'adresse de courriel de Chloé dans la case indiquée de sa part d'Annuaire Distribué. Les envois de ces messages privés sont signalés à l'application avec leurs seules métadonnées : le pseudonyme de l'expéditeur, celui du destinataire, la date et l'heure de l'envoi ; leur contenu, et notamment les adresses de courriel qu'ils contiennent, n'est jamais communiqué à l'application ni enregistré dans le dépôt de communauté. L'application peut ainsi constater qu'un message attendu est parti, mais elle ne contrôle pas directement les fichiers personnels : le signalement est un indicateur d'avancement, et non une preuve que chaque part a été mise à jour.
7. L'application suit les échanges attendus à partir des métadonnées qui lui sont signalées. Pour chaque membre sélectionné comme membre "aval" ou "amont" de Chloé, le point de départ des délais est la date et l'heure d'envoi du message privé initial qui lui était destiné : c'est la seule que l'application contrôle, qui ne peut connaître ni la réception du message ni sa consultation. Si, trois jours après cet envoi, aucun message attendu de la part du membre concerné n'a été signalé, l'application lui adresse une relance par message privé : elle lui rappelle l'opération à effectuer et l'informe qu'en l'absence de réaction signalée dans les quatre jours suivants, il sera remplacé par un autre membre tiré au sort. Si, sept jours après l'envoi initial, aucune réaction attendue n'a été signalée, elle procède à ce remplacement : si le membre remplacé est un membre "aval" de Chloé, l'application tire au sort un autre membre "aval", puis sélectionne un de ses membres "amont" ; s'il s'agit d'un membre "amont", elle en sélectionne un autre parmi les membres "amont" du membre "aval" correspondant ; dans tous les cas, les N membres "amont" de Chloé restent distincts et un nouveau tirage, déterministe, est opéré si la sélection aboutit à un membre déjà retenu. L'application met à jour l'Image de l'Annuaire Distribué, informe le membre remplacé, le membre nouvellement sélectionné, Chloé et les autres membres concernés, et transmet au nouveau membre les instructions nécessaires : la date et l'heure d'envoi de ce nouveau message privé initial ouvrent pour lui les mêmes délais de trois et sept jours. Chloé, dont l'admission est acquise, reçoit les mêmes relances si les envois qui lui incombent ne sont pas signalés, mais elle ne peut pas être remplacée ; les conséquences d'une absence persistante de réaction de sa part ne sont pas définies. La procédure est achevée lorsque les échanges attendus ont été signalés pour tous les membres concernés, ou lorsque les membres sans réaction ont été remplacés et les nouveaux échanges engagés.
8. Lorsque Chloé change d'adresse de courriel, elle envoie, par message privé (défini au scénario 27a), sa nouvelle adresse de courriel à chacun de ses membres "amont", qui inscrivent cette nouvelle adresse à la place de l'ancienne dans la case correspondante de leur part d'Annuaire Distribué.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé (nouvelle membre)
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant Av as N membres aval
    participant Am as N membres amont
    A->>A: Tire au sort les membres aval et leurs membres amont (graine publique)
    A->>C: Met à jour l'Image de l'Annuaire Distribué
    A->>Ch: Message privé : part d'Annuaire Distribué confidentielle et instructions
    A->>Av: Message privé : pseudonyme et clef publique de Chloé et instructions
    A->>Am: Message privé : pseudonyme de Chloé et instructions
    Av->>Ch: Envoient leur adresse de courriel par message privé
    Ch->>Am: Envoie son adresse de courriel par message privé
    Av->>C: Mettent à jour leur fiche de membre
    Ch->>Ch: Inscrit les adresses reçues dans sa part
    Am->>Am: Inscivent l'adresse de Chloé dans leur part
    A->>A: Suit les échanges par leurs métadonnées (expéditeur, destinataire, date-heure)
    A->>Av: Relance, trois jours après l'envoi initial, sans réaction signalée
    A->>A: Remplace, sept jours après l'envoi initial, le membre sans réaction (nouveau tirage)
    A->>C: Met à jour l'Image et informe les membres concernés
```

Ce diagramme montre à quoi sert l'Annuaire Distribué : permettre de reconstituer la communauté en cas de disparition de ses dépôts, chaque membre pouvant alors recevoir des courriels légitimes d'activation de ses N membres "amont" et en envoyer à ses N membres "aval". Aucune adresse de courriel ne transite par les dépôts : elles circulent par messages privés et ne vivent que dans les parts individuelles, fichiers non partagés ; les dépôts ne portent que des pseudonymes et des clefs publiques. La numérotation des cases de 1 à N rend la substitution déterministe : quand un membre quitte la communauté, son membre "aval" n°k est associé à son membre "amont" n°k, qui leur sont notifiés par le système (scénario 38b). Le tirage est un tirage au sort vérifiable, recalculable par chacun, ce qui évite qu'un acteur ne choisisse ses voisins dans l'Annuaire Distribué. Le suivi des échanges repose sur leurs seules métadonnées, jamais sur leur contenu : il garantit que les messages attendus sont partis et que les silences sont traités, par relance trois jours après l'envoi du message initial puis remplacement sept jours après, sans jamais vérifier les fichiers personnels, que le logiciel ne contrôle pas directement. Deux points restent à trancher : le comportement du système dans une communauté trop petite pour pourvoir toutes les cases avec des membres "aval" et des membres "amont" tous différents, et la durée de validité des adresses de courriel, qui se périment sans que le dépôt ne le signale.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].