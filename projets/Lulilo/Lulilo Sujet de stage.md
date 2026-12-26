---
schema_version: 1
uid: 01M8H6X2R4CBWQFQ5BKH3YAHZY
titre: 'Lulilo : sujet de stage — scanner libre de livres grand format à berceau en V motorisé'
aliases:
- Sujet de stage Lulilo
- Stage scanner à berceau automatique
type: document
statut: a-relire
para: projet
domaines:
- recherche
themes:
- numerisation
- scanner-diy
- fabrication
- mecatronique
- vision-par-ordinateur
- stage
- bibliotheques
resume: 'Sujet de stage de six mois proposé par Logikascium à un élève-ingénieur de JUNIA HEI : concevoir, construire et qualifier le prototype d''un scanner libre de livres grand format (jusqu''à l''A3 par page) à berceau en V motorisé, associant deux barrettes CIS récupérées sur des scanners Viisan VF3240 et une caméra pour la zone de reliure. Missions par lots, livrables, critères de réussite mesurables, planning sur six mois du 28 décembre 2026 au 28 juin 2027, avec un galop d''essai sur des scanners A4 de récupération, conditions et profil.'
auteurs:
- Michaël Launay
langue: fr
date_creation: 2026-11-28
date_modification: 2026-12-26
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
---
# Sujet de stage : un scanner libre pour les livres grand format

> [!abstract] En bref
> Logikascium propose à un élève-ingénieur de JUNIA HEI en dernière année un stage de six mois, du 28 décembre 2026 au 28 juin 2027 : concevoir, construire et qualifier **Lulilo**, prototype d'un scanner capable de numériser des livres reliés jusqu'au format A3 par page sans les ouvrir à plat. La machine associe deux capteurs linéaires CIS récupérés sur des scanners de bureau et logés dans une tête de verre en V, une caméra qui photographie la zone de reliure, et un berceau motorisé qui plaque le livre avec un effort mesuré. Le stage s'ouvre par un galop d'essai sur des scanners A4 de récupération. Plans, code et notice seront publiés sous licences libres. La conception d'ensemble est décrite dans [[Lulilo Note de présentation]].

> [!warning] Hypothèses à valider avant diffusion
> - **Période.** Le stage est prévu du lundi 28 décembre 2026 au lundi 28 juin 2027.
> - **Scanners A4 de récupération.** Les exemplaires du galop d'essai restent à rassembler, et leur prise en charge sous Linux à vérifier, avant le 28 décembre.
> - **Lieu, gratification, moyens d'atelier.** Section 8, à confirmer.
> - **Nom.** Lulilo est un nom de travail : « berceau » en espéranto.

# 1. L'entreprise d'accueil

Logikascium est une EURL installée à Fretin, au sud-est de Lille. Elle a été fondée par Michaël Launay, ingénieur en informatique depuis plus de vingt-cinq ans et chargé de cours à l'Université de Lille, à l'ENSAM et à Polytech Lille. Son activité couvre la chaîne complète de la connaissance : numérisation, curation, organisation, traduction, automatisation, exploitation par l'IA, sécurisation et diffusion. Elle s'appuie sur des outils libres développés en interne : OSIA, un système de notes Markdown outillé ([[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|cours OSIA]]), Biblioteko, une bibliothèque numérique décentralisée, et Kunereti, un outil de délibération répartie.

Le stage consiste à concevoir, construire et tester Lulilo, le scanner du projet **Le Commun des livres**. Il doit permettre de numériser des livres anciens sans abîmer leur reliure. *La Maison Rustique* sera la première collection traitée. Biblioteko V2 doit permettre à plusieurs bibliothèques de conserver les ouvrages et de les partager dans le respect des droits d'auteur.

# 2. Le besoin

La suite de la chaîne existe déjà : reconnaissance de caractères par des modèles multimodaux locaux, conversion en Markdown, indexation, interrogation ([[Chaîne complète de numérisation OCR Markdown traduction RAG local]]). Ce qui manque est en amont.

Un livre de format courant se numérise aujourd'hui pour quelques centaines d'euros, avec un scanner zénithal ou un berceau à deux appareils photo. Un grand livre, non :

- un registre, un atlas, un recueil de partitions ou un livre d'art atteint 30 × 42 cm par page, pèse plusieurs kilos et ne s'ouvre pas à plat sans souffrir ;
- à cette taille, un appareil photo de 24 mégapixels plafonne vers 340 points par pouce, en dessous des 400 que la Bibliothèque nationale de France demande aujourd'hui, et éclairer sans reflet une double page de format A2 devient un métier ;
- les machines professionnelles qui savent le faire sont hors de portée d'une association ou d'une petite bibliothèque : un rapport universitaire relevait un prix de 125 000 € pour un modèle robotisé en 2008.

# 3. L'idée à éprouver

Un scanner à plat A3 du commerce, le Viisan VF3240, coûte environ 400 €. Son capteur est une barrette CIS (*contact image sensor*) : une ligne de 31 104 photodiodes qui balaie la page au contact de la vitre, avec son propre éclairage, sans objectif ni déformation, jusqu'à 2 400 points par pouce. Depuis l'automne 2026, un pilote libre en documente le protocole et corrige par logiciel ses défauts mécaniques.

L'idée de Lulilo est de sortir deux de ces mécanismes de leur boîtier et de les loger dans une tête de verre en V, contre laquelle un berceau motorisé vient plaquer le livre ouvert à 100° environ. Chaque barrette lit une page. Restent trois verrous, qui font le sujet du stage.

1. **La reliure.** Une barrette ne peut pas descendre jusqu'à l'arête du V : il reste près du pli une bande, estimée entre 10 et 18 mm par page, qu'elle ne voit pas. Une caméra placée au-dessus de la tête, en polarisation croisée pour éteindre les reflets du verre, photographie cette bande ; le logiciel la raccorde aux deux images des barrettes.
2. **Le contact.** Un CIS n'est net qu'à moins d'un millimètre de la vitre. Il faut donc plaquer les pages, mais sans écraser la reliure : le berceau monte, mesure son effort et s'arrête à la consigne.
3. **Le détournement.** Les mécanismes ont été conçus pour travailler à plat, dans leur boîtier, avec leur bande blanche de calibration. Inclinés à 40 ou 50°, dans un autre châssis, gardent-ils leur géométrie, leur calibration, leur mise au point ?

Aucune de ces questions n'a de réponse publiée. Elles se tranchent au banc d'essai, dans cet ordre : d'abord mesurer ce que l'on a, ensuite seulement dessiner.

**Un galop d'essai d'abord.** Le stage ne commence pas sur les VF3240. Pendant les premières semaines, tout est répété à petite échelle sur des scanners A4 de récupération : les ouvrir sans les casser, les piloter sous Linux, les mesurer à plat puis inclinés, et assembler avec deux d'entre eux une petite tête en V. On y gagne les gestes, la méthode de mesure et l'ossature du logiciel, pour un coût nul. On n'y gagne aucune certitude sur le format A3 : une barrette A4 est plus courte, plus légère et guidée autrement. C'est pourquoi le galop d'essai est borné à quatre semaines et se conclut par un bilan écrit de ce qui se transpose et de ce qui ne se transpose pas.

# 4. Missions

| Lot | Contenu | Semaines |
| --- | --- | --- |
| 0. Appropriation | État de l'art (berceaux en V, travaux de Hiroshi Yanagisawa, machines à prisme), lecture de la note de présentation et du pilote libre, plan d'essais | 1 à 2 |
| G. Galop d'essai | Sur des scanners A4 de récupération : démontage, pilotage sous Linux, mesures à plat puis inclinées, netteté en fonction de la distance à la vitre, petite tête en V ; bilan de ce qui se transpose au format A3 | 2 à 5 |
| 1. Caractérisation du capteur | Pilotage de deux VF3240 sous Linux ; mesures de référence à plat ; mêmes mesures scanner incliné ; netteté en fonction de la distance à la vitre ; calibration hors du boîtier | 5 à 8 |
| 2. Tête en V | Démontage et relevé de cotes ; choix de l'orientation des barrettes ; CAO ; demi-tête à une face, puis tête complète ; mesure de la bande non lue | 8 à 15 |
| 3. Caméra de reliure | Choix du capteur et de l'optique ; éclairage polarisé ; jonction des deux vitres ; calibration géométrique et colorimétrique | 12 à 18 |
| 4. Berceau motorisé | Cinématique (levage, demi-berceaux auto-centrants) ; dimensionnement ; commande en effort ; analyse de risques et sécurités | 10 à 20 |
| 5. Logiciel | Orchestration du cycle, d'abord sur les scanners A4 ; acquisition des trois sources ; recalage, équilibrage des couleurs et fusion ; export vers la chaîne OCR | 3 à 23 |
| 6. Recette et transmission | Campagne de mesures ; numérisation de trois ouvrages témoins ; notice de montage ; rapport et soutenance | 21 à 26 |

La première semaine commence le lundi 28 décembre 2026. La vingt-sixième s'achève le dimanche 27 juin 2027. Le stage se termine le lundi 28 juin.

En continu : un journal de bord et un dépôt Git tenus chaque jour ; des contributions au pilote libre quand le projet en a besoin (choisir un appareil parmi deux, valider le fonctionnement sous Linux) ; des points d'avancement illustrés pour la campagne de dons mensuels du **Commun des livres**.

Les lots sont ordonnés pour qu'un résultat utile existe à chaque jalon, même si la suite prend du retard : une petite tête en V au format A4, puis un banc caractérisé, puis une demi-tête, puis une tête complète, puis la reliure restituée, puis le cycle automatique.

# 5. Livrables

- Le bilan du galop d'essai : ce qui se transpose des scanners A4 au format A3, ce qui ne se transpose pas.
- Un prototype fonctionnel et sa nomenclature chiffrée.
- Les fichiers de conception (CAO, schémas électriques, micrologiciel, logiciel) dans un dépôt public.
- Un rapport d'essais : chaque critère de la section 6, mesuré, avec son protocole et ses données brutes.
- Une notice permettant à un tiers de reconstruire la machine.
- Trois ouvrages témoins numérisés de bout en bout, jusqu'au texte interrogeable.
- Le rapport et la soutenance demandés par l'école.

# 6. Critères de réussite

| Critère | Seuil de réussite | Objectif |
| --- | --- | --- |
| Format utile par page | 297 × 420 mm (A3) | 304 × 426 mm |
| Résolution mesurée sur les zones lues par les barrettes | ≥ 294 ppp (300 nominal) | 600 ppp |
| Qualité d'image sur ces zones (FADGI 2023, volumes reliés, collections générales) | 2 étoiles | 3 étoiles |
| Bande de reliure non restituée, par page | ≤ 15 mm sans caméra | 0 mm avec caméra, bande rendue à 190 ppp au moins |
| Écart au raccord entre barrette et caméra | < 1 mm | < 0,3 mm |
| Cadence à 300 ppp, pages tournées à la main | ≥ 150 pages par heure | ≥ 250 pages par heure |
| Effort de placage | mesuré, réglable, plafonné par le matériel | régulé à ± 10 % de la consigne |
| Épaisseur de livre acceptée | 60 mm | 100 mm |
| Reproductibilité | plans et nomenclature publiés | notice suivie avec succès par un tiers |
| Coût matière du prototype | ≤ 5 000 € TTC | ≤ 4 000 € TTC |

Les seuils de qualité d'image viennent des recommandations FADGI de 2023 pour les volumes reliés. Leur détail, les hypothèses de cadence et les protocoles de mesure sont dans [[Lulilo Note de présentation]].

# 7. Planning

```mermaid
gantt
    title Planning du 28 décembre 2026 au 28 juin 2027
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Se faire la main
    Début du stage (28/12)                        :milestone, debut, 2026-12-28, 0d
    Lot 0 Appropriation et plan d'essais          :l0, 2026-12-28, 2w
    Galop d'essai sur scanners A4 de récupération :g0, 2027-01-04, 4w
    J0 Galop d'essai conclu (29/01)               :milestone, j0, 2027-01-29, 0d
    section Mesurer
    Lot 1 Caractérisation du VF3240               :l1, 2027-01-25, 4w
    J1 Banc caractérisé (19/02)                   :milestone, j1, 2027-02-19, 0d
    section Tête en V
    Lot 2 Demi-tête puis tête complète            :l2, 2027-02-15, 8w
    J2 Bande non lue mesurée (12/03)              :milestone, j2, 2027-03-12, 0d
    J3 Tête complète (09/04)                      :milestone, j3, 2027-04-09, 0d
    Lot 3 Caméra de reliure                       :l3, 2027-03-15, 7w
    J4 Reliure restituée (30/04)                  :milestone, j4, 2027-04-30, 0d
    section Berceau
    Lot 4 Berceau motorisé                        :l4, 2027-03-01, 11w
    J5 Cycle automatique (21/05)                  :milestone, j5, 2027-05-21, 0d
    section Logiciel
    Lot 5 Orchestration, recalage, fusion         :l5, 2027-01-11, 21w
    section Transmettre
    Lot 6 Recette, notice, rapport                :l6, 2027-05-17, 6w
    J6 Recette prononcée (18/06)                  :milestone, j6, 2027-06-18, 0d
    Fin du stage (28/06)                          :milestone, fin, 2027-06-28, 0d
```

Les essais sur scanners A4 commencent le lundi 4 janvier. Le vendredi 29 janvier, le stagiaire remet le bilan des méthodes transposables au VF3240.

Les barres couvrent des semaines entières. La semaine 21 commence le lundi de Pentecôte, compté comme jour chômé. Les essais de recette débutent donc le mardi 18 mai.

# 8. Conditions

- **Durée et rythme.** Six mois, du lundi 28 décembre 2026 au lundi 28 juin 2027, à raison de 35 heures par semaine. Le planning prévoit 26 semaines de travail puis une journée de clôture.
- **Lieu.** Fretin (59273), dans les locaux de Logikascium : poste de conception, banc d'essai, impression 3D et outillage courant. Les découpes de verre et les usinages sont confiés à des prestataires ou réalisés dans un atelier partagé. *À confirmer.*
- **Gratification.** Minimum légal, soit 15 % du plafond horaire de la sécurité sociale : 4,50 € de l'heure en 2026 comme en 2027, le plafond horaire annoncé pour 2027 étant inchangé, soit de l'ordre de 690 € pour un mois de 22 jours. Prise en charge de la moitié de l'abonnement de transport. *Montant à confirmer.*
- **Encadrement.** Michaël Launay. Point hebdomadaire, revue à chaque jalon, journal de bord relu chaque semaine.
- **Propriété intellectuelle.** Projet ouvert : matériel, logiciel et documentation publiés sous licences libres, le stagiaire étant cité comme auteur de ses contributions. La clause correspondante figurera dans la convention.
- **Sécurité.** Très basse tension, efforts plafonnés, arrêt d'urgence. L'analyse de risques fait partie du lot 4 et précède toute mise en mouvement du berceau.

# 9. Profil recherché

- Élève-ingénieur de JUNIA HEI en 5ᵉ année, domaine Conception Mécanique ou profil à dominante mécatronique.
- Conception mécanique et CAO ; fabrication et mise au point de prototypes (impression 3D, assemblage, réglage).
- Bases d'électronique de commande : moteurs pas à pas, capteurs d'effort, microcontrôleur.
- Python ; à l'aise sous Linux et avec Git, ou décidé à le devenir vite.
- Appréciés : traitement d'image (OpenCV), notions d'optique, lecture de code Rust, anglais technique écrit.
- Surtout : le goût de mesurer avant d'affirmer, et celui d'écrire ce qui a été fait.

# 10. Candidater

Envoyer à michaellaunay@logikascium.com un CV, quelques lignes sur un objet que vous avez conçu et construit vous-même, et le lien vers un dépôt ou un dossier de projets si vous en avez un.

> [!note] Notes liées dans ce coffre
> [[Lulilo Note de présentation]] (conception, état de l'art, risques, budget) · [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] (ce que deviennent les images) · [[Projet Encadré]] (Biblioteko, la bibliothèque que la machine alimentera) · [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|cours OSIA]] (la méthode de travail et de documentation).
