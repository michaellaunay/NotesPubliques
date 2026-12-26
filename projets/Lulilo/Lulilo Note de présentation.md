---
schema_version: 1
uid: 01M8H6X3QC8DKP33EFCG7B7K56
titre: 'Lulilo : scanner libre de livres grand format à berceau en V motorisé — note de présentation'
aliases:
- Lulilo
- Scanner à berceau automatique
- Scanner de livres grand format à barrettes CIS
type: document
statut: a-relire
para: projet
domaines:
- recherche
themes:
- numerisation
- scanner-diy
- fabrication
- optique
- mecatronique
- vision-par-ordinateur
- materiel-libre
- bibliotheques
resume: 'Présentation complète du projet Lulilo : un scanner libre pour livres reliés jusqu''à l''A3 par page, ouverts à 100°, dont la tête de verre en V contient deux barrettes CIS récupérées sur des scanners Viisan VF3240, complétées par une caméra en polarisation croisée pour la zone de reliure et par un berceau motorisé à effort contrôlé. État de l''art depuis Hiroshi Yanagisawa, faits établis par le pilote libre du VF3240, analyse des trois verrous (reliure, caméra, berceau), architecture logicielle, critères de recette fondés sur FADGI 2023, risques, galop d''essai préalable sur des scanners A4 de récupération, lots et planning du 28 décembre 2026 au 28 juin 2027, budget, licences, décisions à prendre et références.'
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
# Lulilo : un scanner libre pour les livres grand format

> [!abstract] Intention
> Numériser des livres reliés jusqu'au format A3 par page, ouverts à 100° seulement, avec la netteté et l'éclairage d'un scanner à plat, pour quelques milliers d'euros de matériel. La tête de numérisation est un V de verre contre lequel un berceau motorisé vient plaquer le livre. À l'intérieur, deux barrettes CIS récupérées sur des Viisan VF3240 balaient chacune une page. Au-dessus, une caméra en polarisation croisée photographie la bande de reliure que les barrettes ne peuvent pas atteindre. Le logiciel raccorde les trois images et les confie à la chaîne OCR. Plans, code et notice seront libres.

> [!warning] État au 30 novembre 2026
> Rien n'est construit. Cette note rassemble ce qui est établi, ce qui est calculé et ce qui reste à mesurer, et les distingue par une lettre : **S** pour un fait sourcé (la référence suit entre crochets), **C** pour un calcul fait ici à partir de faits sourcés, **H** pour une hypothèse à vérifier au banc. Une conception qui repose sur un **H** n'est pas acquise. Lulilo, « berceau » en espéranto, est un nom de travail.

> [!info] Comment lire ce document
> La page suivante résume tout. Les **sections 1 et 2** disent d'où vient l'idée et ce qu'elle est. La **section 3** rassemble ce que l'on sait du scanner détourné. Les **sections 4 à 6** traitent les trois verrous : la reliure, la caméra, le berceau. La **section 7** décrit le logiciel, la **section 8** ce que la machine devra prouver, la **section 9** ce qui peut mal tourner. Les **sections 10 à 13** sont pratiques : galop d'essai et lots, budget, licences, décisions à prendre. Un glossaire et les références terminent la note. Le sujet de stage qui en découle est dans [[Lulilo Sujet de stage]].

# En une page

| | |
| --- | --- |
| **Quoi** | Un prototype de scanner de livres : tête de verre en V contenant deux barrettes CIS, caméra pour la zone de reliure, berceau motorisé à effort contrôlé. |
| **Pour quels livres** | Reliés, jusqu'à 304 × 426 mm par page, soit l'A3 et un livre ouvert proche de l'A2 ; ouverts à 100° environ. |
| **Pour qui** | Les associations, bibliothèques, services d'archives, généalogistes et collectionneurs. Le projet **Le Commun des livres** prévoit de numériser d'abord *La Maison Rustique*. |
| **Pourquoi maintenant** | Un scanner A3 à capteur CIS coûte 399 € [5] ; un pilote libre en documente le protocole depuis l'automne 2026 [3] ; la chaîne OCR locale est prête. |
| **Ce qui est nouveau** | Loger des barrettes de scanner à plat dans une tête en V. L'idée a été envisagée puis laissée de côté par la communauté DIY Book Scanner, faute de pouvoir approcher la reliure [8]. Lulilo traite ce point par une caméra d'appoint. |
| **Ce que cela coûte** | Environ 4 800 € TTC de matériel pour le prototype, plus la gratification d'un stage de six mois, de l'ordre de 4 000 €. |
| **Quand** | Un stage de six mois, du 28 décembre 2026 au 28 juin 2027. Il s'ouvre par un galop d'essai sur des scanners A4 de récupération, puis enchaîne six jalons, avec un résultat utilisable à chacun. |
| **Ce qui peut échouer** | La largeur réelle de la bande non lue, la mise au point des barrettes hors de leur boîtier, leur comportement une fois inclinées. Ces trois points sont mesurés avant toute fabrication. |

# 1. D'où l'on part

## 1.1 Logikascium et la chaîne de la connaissance

Logikascium travaille sur toute la chaîne de la connaissance : numérisation, curation, organisation, traduction, automatisation, exploitation par l'IA, sécurisation, diffusion. Les maillons du milieu et de la fin sont outillés. La reconnaissance de caractères par modèles multimodaux locaux, la conversion en Markdown, le découpage, l'indexation et l'interrogation sont décrits dans [[Chaîne complète de numérisation OCR Markdown traduction RAG local]]. Le sujet du [[Projet Encadré]] présente le cahier des charges pédagogique d'une bibliothèque numérique décentralisée.

**Le Commun des livres** réunit ces travaux pour préserver les livres anciens et partager les savoirs. Lulilo est le scanner du projet. Biblioteko V2 doit permettre à plusieurs bibliothèques de conserver des copies et d'appliquer les conditions d'accès et de diffusion propres à chaque œuvre. *La Maison Rustique* sera la première collection numérisée.

Le premier maillon, lui, dépend encore du matériel disponible. Pour un livre de poche ou un in-octavo, ce matériel existe à tous les prix. Pour un grand livre, il n'existe qu'à deux extrémités : le bricolage, qui plafonne en résolution, et la machine professionnelle, qui plafonne en accessibilité.

## 1.2 Le problème des grands formats

Par « grand format », nous entendons ici un livre dont la page approche l'A3 : 297 × 420 mm, soit un livre ouvert de 60 cm de large. C'est le domaine des registres, des atlas, des recueils de partitions, des livres d'art, des albums, d'une partie de la presse reliée. Ces ouvrages ont quatre propriétés gênantes.

Ils sont **lourds** : plusieurs kilos, parfois plus de dix. Ils sont **fragiles au dos** : les ouvrir à 180° sur une vitre force la reliure, et c'est précisément ce que les berceaux en V cherchent à éviter. Ils demandent **beaucoup de points** : une page A3 à 300 points par pouce représente 17 millions de points, 31 millions à 400, 70 millions à 600 (C). Ils sont enfin **difficiles à éclairer** : une double page de format A2 sous verre renvoie le moindre reflet.

La résolution se calcule. Le tableau donne, pour quelques capteurs, la résolution d'échantillonnage maximale sur une page A3 cadrée au plus juste, sans aucune marge (C).

| Capteur | Résolution maximale sur une page A3 |
| --- | --- |
| Téléphone ou caméra de 12 Mpx (4 000 × 3 000) | ≈ 240 ppp |
| Appareil de 24 Mpx (6 000 × 4 000) | ≈ 340 ppp |
| Appareil de 45 Mpx (8 256 × 5 504) | ≈ 470 ppp |
| Appareil de 61 Mpx (9 504 × 6 336) | ≈ 540 ppp |
| Barrette CIS du VF3240 en mode 600 ppp | 600 ppp, soit 72 Mpx par page [3] |
| La même en mode 1 200 ppp | 1 200 ppp, soit 290 Mpx par page [3] |

Il s'agit de points échantillonnés ; la finesse réelle dépend aussi de l'optique, pour l'appareil photo comme pour la barrette. Mais l'ordre de grandeur suffit : la Bibliothèque nationale de France numérise aujourd'hui ses imprimés en couleur ou en niveaux de gris à 400 ppp au minimum (S) [18], et un appareil de 24 Mpx ne les atteint pas sur une page A3.

Reste le prix des machines qui savent le faire. Un rapport de l'université de Southampton relevait en 2008 un prix catalogue de 125 000 € pour l'un des scanners robotisés présentés à un salon professionnel (S) [13]. Les modèles actuels se vendent sur devis.

## 1.3 Ce qui existe

| Famille | Exemple | Principe | Cadence annoncée | Limite pour notre besoin |
| --- | --- | --- | --- | --- |
| Zénithal grand public | CZUR ET24 Pro [14] | une caméra au-dessus du livre posé à plat, courbure corrigée par logiciel | une vue par double page, quasi instantanée | livre ouvert à 180° ; résolution limitée en A3 ; environ 650 dollars |
| Berceau en V artisanal | Archivist [7], Book Shooter [6], V-cradle de Bibliohack [9] | berceau et vitre en V, un téléphone ou deux appareils photo | celle de l'opérateur | résolution bornée par les capteurs, reflets, savoir-faire d'éclairage |
| Berceau en V professionnel | Qidenus Smart, Mastered, Robotic [12] | berceau et vitre en V à 100°, capteurs CMOS, du modèle manuel au modèle robotisé à vitres motorisées | jusqu'à 1 500 pages par heure en semi-automatique | prix |
| Robot à prisme | Treventus ScanRobot [11] | livre ouvert à 60° seulement, capture à travers un prisme, pages tournées par un flux d'air | jusqu'à 2 500 pages par heure | prix |
| Linéaire | Linear Book Scanner [10] | le livre va et vient au-dessus de deux capteurs ; à chaque passage une aspiration fait changer une page de côté | automatique | conception ouverte ; le livre glisse sur la machine, ce que nous n'envisageons pas pour des ouvrages lourds ou fragiles |
| À plat à bord affleurant | Plustek OpticBook [8] | une page à la fois, le livre pendant au bord de la vitre | lente | 5 à 8 mm non lus au bord, d'après les utilisateurs ; manipulation page par page |

Deux enseignements. D'abord, toutes les machines qui ménagent la reliure ouvrent le livre en V, entre 60 et 100°, et plaquent les pages contre une surface transparente. Ensuite, le Treventus montre qu'une tête en forme de prisme, logée dans l'ouverture du livre et portant elle-même la capture, est une architecture éprouvée : elle est commercialisée depuis 2007 (S) [11]. Lulilo en reprend le principe avec des moyens sans commune mesure.

## 1.4 L'héritage de Hiroshi Yanagisawa

Le berceau en V accessible doit beaucoup à Hiroshi Yanagisawa. Sa série des *Book Shooter* a montré qu'un bâti léger, un berceau en V, une vitre mobile et un simple téléphone suffisaient à numériser proprement un livre de format courant ; le *Book Shooter 6* est pliable et vise un format proche de l'A4. En 2020 il a publié deux prototypes plus ambitieux, l'un semi-automatique, l'autre tournant les pages seul (S) [6]. Sa chaîne ne publie plus depuis, et ses vidéos ne sont pas accompagnées de plans : ce sont des membres du forum DIY Book Scanner qui ont relevé les cotes et construit des répliques du *Book Shooter MK-V* (S) [7].

Yanagisawa a défriché le berceau, sa cinématique et son ergonomie. Il est resté à la caméra. Or c'est la caméra qui borne le format. Avec un téléphone de 12 Mpx, on passe sous 300 ppp dès que la page dépasse l'A4 (C). Avec un appareil de 24 Mpx par page, on atteint 340 ppp sur l'A3, pas les 400 des bibliothèques, et c'est l'éclairage sans reflet d'une telle surface qui devient la vraie difficulté. Lulilo garde le berceau et change le capteur.

## 1.5 Ce qui a changé en 2026

Quatre choses rendent le projet raisonnable aujourd'hui alors qu'il ne l'était pas il y a cinq ans.

1. **Un capteur A3 bon marché.** Le Viisan VF3240 est un scanner à plat A3 à capteur CIS, vendu 399 € (S) [5]. Deux exemplaires reviennent à 800 €.
2. **Un pilote libre.** À l'automne 2026, Michael Steil a publié un pilote en Rust pour ce scanner, avec la spécification complète de son protocole USB et un journal de vérifications sur le matériel (S) [3]. Le scanner cesse d'être une boîte noire : calibration, moteur, lampe et lecture des lignes se commandent un par un.
3. **Une chaîne aval mûre.** Les modèles d'OCR multimodaux locaux tirent parti d'images nettes et régulières ; ils n'existaient pas sous cette forme quand la communauté DIY a fixé ses choix.
4. **Des caméras d'appoint à haute définition.** Des modules de 20 à 64 Mpx coûtent aujourd'hui de quelques dizaines à quelques centaines d'euros : assez pour une bande étroite, pas assez pour une page A3 entière.

# 2. L'idée

## 2.1 Le principe

```text
              caméra de reliure
                     ▼
     ╲               ┆               ╱
      ╲  ▭           ┆           ▭  ╱        ▭   barrette CIS, à l'intérieur de la tête
       ╲             ┆             ╱
        ╲            ┆            ╱          ╲ ╱ vitres : barrettes sur la face intérieure,
         ╲           ┆           ╱               pages plaquées sur la face extérieure
          ╲          ┆          ╱
           ╲         ┆         ╱
            ╲ ░░     ┆     ░░ ╱              ░░  bande que les barrettes n'atteignent pas,
             ╲░░     ┆     ░░╱                   photographiée par la caméra
              ╲░░    ┆    ░░╱
               ╲░    ┆    ░╱
                ╲    ┆    ╱
                 ╲   ┆   ╱
                  ╲  ┆  ╱
                   ╲ ┆ ╱
                    ╲┆╱
                     ▲
                  reliure          (coupe perpendiculaire à la reliure ; le berceau, non dessiné,
                                    pousse le livre ouvert vers le haut contre les deux vitres)
```

La tête est fixe. Elle se compose de deux vitres assemblées en V, pointe en bas, et d'un carter fermé qui contient deux mécanismes de VF3240 : barrette, chariot, guidage, courroie, moteur, carte électronique. Chaque barrette glisse sur la face intérieure d'une vitre et lit, à travers elle, la page plaquée de l'autre côté. Une caméra regarde le fond du V depuis le haut, le long du plan de symétrie.

Le berceau est mobile. Deux demi-berceaux portent le livre ouvert ; un axe motorisé les monte jusqu'au contact, des capteurs d'effort arrêtent la montée à la consigne. L'opérateur n'a que deux gestes : tourner la page quand le berceau est en bas, relancer le cycle.

## 2.2 Pourquoi des barrettes CIS

Une barrette CIS est une ligne de photodiodes aussi longue que la page est large, coiffée d'un réseau de microlentilles et flanquée de ses propres LED. Elle lit à l'échelle 1, au contact. Quatre conséquences nous intéressent.

- **La résolution ne dépend pas du format.** La barrette délivre autant de points par pouce au bord qu'au centre, sur 30 cm comme sur 3.
- **Pas de distorsion ni de perspective.** L'image est une projection orthogonale : aucune correction d'objectif, aucune mise au point à refaire d'un livre à l'autre.
- **L'éclairage est embarqué et uniforme.** Les LED voyagent avec le capteur, à quelques millimètres de la page ; l'éclairage ambiant ne compte pas.
- **Pas de reflet de la vitre.** Les LED éclairent de biais, à quelques millimètres ; leur reflet sur le verre ne revient pas vers les photodiodes.

Ce sont exactement les quatre difficultés de la photographie d'un grand livre sous verre.

## 2.3 Ce que le CIS impose en échange

- **Le contact.** La profondeur de champ d'un réseau de microlentilles se compte en dixièmes de millimètre : environ 0,3 mm d'après un brevet du domaine, de ± 0,5 à 2 mm pour des barrettes industrielles (S) [19] ; les membres du forum DIY retiennent 1 mm au-dessus de la vitre (S) [8]. La page doit donc être plaquée, et la vitre rester plane sous l'effort.
- **Une bande non lue près de la reliure.** La barrette a une épaisseur, la vitre aussi ; ni l'une ni l'autre ne permet d'aller jusqu'à l'arête. C'est l'objet de la section 4.
- **Le temps.** Une caméra prend une page en une fraction de seconde. La barrette met 12,6 s à 300 ppp et 24,8 s à 600 ppp pour une page A3 (S) [3]. Lulilo ne sera jamais une machine de cadence.
- **La couleur.** L'éclairage par trois LED rouge, verte et bleue allumées tour à tour donne une colorimétrie moins fidèle qu'une source blanche à spectre continu. Pour du texte et du trait, c'est sans conséquence ; pour un livre d'art, cela se mesure et se corrige en partie (section 8).

## 2.4 Les sous-systèmes

```mermaid
flowchart TB
    subgraph TETE["Tête de numérisation en V (fixe)"]
        CISG["Barrette CIS gauche<br/>mécanisme de VF3240"]
        CISD["Barrette CIS droite<br/>mécanisme de VF3240"]
        CAM["Caméra de reliure<br/>avec analyseur"]
        LED["Éclairage LED polarisé"]
    end
    subgraph BERCEAU["Berceau motorisé (mobile)"]
        LEV["Axe de levage"]
        FORCE["Capteurs d'effort"]
    end
    subgraph COMMANDE["Commande"]
        ORCH["Orchestrateur<br/>machine d'états"]
        PIL["Pilote vf3240<br/>Rust, libusb"]
        MCU["Microcontrôleur des axes"]
    end
    subgraph AVAL["Chaîne aval"]
        FUSION["Recalage, couleur, fusion"]
        OCR["OCR, Markdown, recherche"]
    end
    ORCH --> PIL
    PIL --> CISG
    PIL --> CISD
    ORCH --> CAM
    ORCH --> LED
    ORCH --> MCU
    MCU --> LEV
    FORCE --> MCU
    CISG --> FUSION
    CISD --> FUSION
    CAM --> FUSION
    FUSION --> OCR
```

# 3. Ce que l'on sait du VF3240

Tout ce qui suit vient de la documentation du constructeur [1] [2] et surtout du pilote libre [3], dont l'auteur a reconstitué le protocole à partir du pilote Linux du constructeur puis consigné ses mesures sur le matériel. Ce sont des faits sourcés, mais relevés sur un seul exemplaire : les nôtres devront les confirmer.

## 3.1 Fiche technique

| Caractéristique | Valeur | Statut |
| --- | --- | --- |
| Capteur | CIS couleur ; trois LED bleue, rouge et verte allumées tour à tour à chaque ligne | S [3] |
| Ligne de photodiodes | 18 puces de 1 728 points à 2 400 ppp, soit 31 104 points sur 329 mm | S [3], C |
| Zone utile | 304 × 426 mm ; largeur pleinement éclairée d'environ 305 mm | S [2] [3] |
| Résolutions | 200, 300, 600, 1 200 et 2 400 ppp ; couleur ou gris ; 8 ou 16 bits | S [3] |
| Entraînement | moteur pas à pas, 600 pas entiers par pouce ; capteur de position d'origine | S [3] |
| Balayage d'une page entière | 3,9 s à 200 ppp ; 12,6 s à 300 ; 24,8 s à 600 ; 105 s à 1 200 ; 407 s à 2 400 | S [3] |
| Calibration avant chaque balayage | 2,1 à 2,9 s | S [3] |
| Retour du chariot | 5,6 s | S [3] |
| Liaison | USB 2.0, identifiant `2e5a:d011` ; débit plafonné vers 8,5 Mo/s | S [3] |
| Boîtier | 565 × 394 × 61 mm d'après les fiches marchandes ; conception sans cadre, à bords étroits | S [4] [5] |
| Autres appellations | Mysher VF3240, Sanwa PSC12UF / 400-SCN057 | S [3] |
| Prix | 399 € TTC sur Amazon.fr le 28 novembre 2026 | S [5] |

## 3.2 Ce que fait le scanner avant chaque page

Nous pensions que l'électronique du scanner cherchait d'elle-même sa bande blanche à la mise sous tension. Le pilote libre montre autre chose (S) [3] : c'est le programme, sur l'ordinateur, qui conduit la calibration, et il la refait avant chaque numérisation.

1. Le chariot quitte sa position d'origine et avance de 225 pas, soit 9,5 mm (C). Il se trouve alors face à la bande blanche de calibration, juste avant le début de la vitre.
2. Lampe éteinte, le programme règle le décalage de la chaîne analogique jusqu'à obtenir le bon niveau de noir.
3. Lampe allumée, il ajuste par dichotomie le temps d'allumage de chacune des trois LED.
4. Il relève le blanc en déplaçant légèrement le chariot, puis le noir à l'arrêt, et en déduit pour chaque photodiode un couple décalage-gain.
5. Il téléverse ces tables dans le circuit du scanner, qui les applique pendant le balayage.

Le chariot enchaîne ensuite sur la page, sans repasser par l'origine.

## 3.3 Trois défauts connus, corrigés par le pilote libre

- **Le décalage des couleurs.** Les trois LED s'allument l'une après l'autre pendant que le chariot avance. Le rouge et le bleu sont donc décalés par rapport au vert : de 0,42 et 0,72 ligne à 2 400 ppp, d'environ 0,28 et 0,59 ligne à 300 ppp. Le pilote du constructeur laisse ce décalage ; le pilote libre rééchantillonne les deux canaux.
- **L'avance par à-coups.** À 2 400 ppp, un pas du moteur vaut quatre lignes, et le chariot ne glisse pas : il colle puis saute. Les lignes ne sont pas équidistantes. Le phénomène existe aussi à 1 200 ppp et disparaît à 600 et 300 ppp. Le pilote libre mesure l'espacement réel dans l'image et rééchantillonne.
- **Les raccords entre puces.** À chaque jonction entre deux des dix-huit puces, 3,3 à 5,4 points manquent (à 2 400 ppp), et chaque puce est décalée de sa voisine dans le sens du balayage, jusqu'à 1,3 ligne, soit 14 µm. Le pilote libre comble et réaligne, à condition de mesurer une fois chaque exemplaire avec une mire imprimée, ce qui prend un quart d'heure.

L'auteur note enfin que l'écart apparent à une jonction varie d'un demi-point selon la façon dont la feuille repose sur la vitre. Il l'attribue aux raccords du réseau de microlentilles.

## 3.4 Ce que cela change pour le projet

1. **La calibration est une affaire de logiciel.** Puisque c'est le programme qui la conduit, rien n'interdit en principe de la faire une fois, d'en conserver les tables et de les réutiliser, ou de placer la référence blanche ailleurs (H). Si cela se confirme au banc, la contrainte de conserver la bande blanche « à l'exacte distance d'origine » tombe. Dans le doute, la première tête la conserve.
2. **Rien n'arrête le chariot en fin de course.** Le circuit du scanner n'a pas de butée logicielle : seul le nombre de lignes demandé borne le déplacement, et l'auteur du pilote a heurté la butée mécanique en demandant un centimètre de trop (S) [3]. Dans une tête dont la géométrie n'est plus celle d'origine, chaque course doit être bornée par notre logiciel et par une butée amortie.
3. **La lampe et le moteur se commandent séparément.** On peut lire une ligne à l'arrêt, allumer ou éteindre les LED à la demande. C'est ce qui permet d'alterner proprement les barrettes et la caméra (section 5.5) et de construire des outils de diagnostic.
4. **Le pilote libre n'a tourné que sous macOS.** Son code n'a rien de propre à ce système et se compile sous Linux, mais personne ne l'y a encore essayé avec un scanner (S) [3]. Il ouvre par ailleurs le premier appareil qu'il trouve : pour en piloter deux, il faut lui apprendre à choisir. Ce sont les deux premières tâches du lot 1, et deux contributions utiles à tous. En repli, le constructeur fournit un pilote SANE binaire pour Linux (S) [3].
5. **Le décalage des couleurs compte pour la recette.** Les recommandations FADGI tolèrent moins d'un demi-point d'écart entre canaux au niveau 3 étoiles (S) [17]. À 300 ppp, les 0,59 ligne du bleu dépassent ce seuil (C) : sans la correction du pilote libre, le niveau visé est hors d'atteinte.
6. **La planéité compte aussi pour la géométrie**, pas seulement pour la netteté, puisque l'écart aux jonctions dépend de la position de la feuille.

# 4. Premier verrou : la reliure

## 4.1 Pourquoi la barrette ne peut pas atteindre l'arête

Notons $\varphi$ l'angle d'ouverture de la tête et $t$ l'épaisseur des vitres. Les deux vitres se rejoignent par une coupe d'onglet. Leurs faces extérieures, celles qui touchent les pages, se coupent sur l'arête. Leurs faces intérieures, celles où glissent les barrettes, se coupent plus haut. Une barrette regarde perpendiculairement à sa vitre : même réduite à une ligne sans épaisseur, elle ne verrait la page qu'à partir d'un retrait

$$e = \frac{t}{\tan(\varphi/2)}$$

compté depuis l'arête. S'y ajoutent la distance $c$ entre la ligne de photodiodes et la partie du chariot qui vient buter dans l'angle, et un jeu de fonctionnement $j$. La bande non lue vaut donc, pour chaque page :

$$d = e + c + j$$

| Retrait $e$ (C) | Vitre de 3 mm | Vitre de 4 mm |
| --- | --- | --- |
| Tête à 90° | 3,0 mm | 4,0 mm |
| Tête à 100° | 2,5 mm | 3,4 mm |
| Tête à 110° | 2,1 mm | 2,8 mm |

Le terme $e$ est petit. C'est $c$ qui domine, et il dépend de l'orientation de la barrette : une demi-largeur de chariot dans un cas, une extrémité de barrette dans l'autre. Nos premières estimations, 10 à 18 mm par page, reviennent à supposer $c$ entre 6 et 13 mm (H). Les cotes réelles se relèvent au démontage. C'est la première mesure du lot 2, et elle commande tout le reste.

## 4.2 Deux façons d'orienter les barrettes

| | A. Barrettes parallèles à la reliure | B. Barrettes perpendiculaires à la reliure |
| --- | --- | --- |
| Mouvement du chariot | descend la pente, du bord de la page vers la reliure | longe la reliure, de la tête au pied du livre |
| Page maximale (hauteur × largeur) | 305 × 426 mm : formats à l'italienne | 426 × 305 mm : A3 en hauteur |
| Ce qui limite l'approche de la reliure | la demi-largeur du chariot | l'extrémité de la barrette : photodiodes non utiles, flasque |
| Effet de la pesanteur | le moteur retient puis remonte le chariot sur une pente de 40 à 45° | le chariot roule à l'horizontale, mais son poids le tire vers la reliure et charge le guidage |
| Fin de course | vers l'arête : point critique (section 3.4) | aux extrémités de la tête, comme à l'origine |
| Position d'origine et bande blanche | en haut de la pente | en tête ou en pied, hors de la zone de page |
| Champ de la caméra | dégagé quand les chariots sont remontés | dégagé quand les chariots sont rangés en bout de course |

Seule l'orientation B donne l'A3 en hauteur, qui est le format des registres et de la plupart des grands livres. C'est notre hypothèse de travail. Elle reporte la difficulté sur l'extrémité de la barrette. Or le journal du pilote libre indique que les deux bouts de la ligne ne se valent pas : à 300 ppp, la ligne commence par plus de deux cents points sans image et se termine par une zone sombre d'environ 2 mm (S) [3]. Savoir où se trouve physiquement la première photodiode utile par rapport au flanc du boîtier de la barrette, à chaque bout, décidera de quel côté tourner chaque barrette.

## 4.3 Le ballet des chariots

Dans l'orientation B, les deux barrettes ont chacune une extrémité dans l'angle de la tête. Deux scanners identiques ne sont pas symétriques l'un de l'autre : pour présenter la même extrémité à la reliure, l'un des deux doit être retourné, et ses origines se retrouvent à l'autre bout. Les chariots se croisent alors à mi-course, et leurs extrémités ne peuvent pas occuper le même angle au même moment (C).

Trois sorties sont possibles : balayer l'un après l'autre, le second partant derrière le premier pendant que celui-ci rentre plus vite qu'il n'est sorti ; garder les deux origines du même côté et accepter une bande plus large sur une page ; retourner l'une des barrettes dans son chariot et inverser l'ordre des points par logiciel. La première ne demande aucune modification mécanique et coûte une douzaine de secondes par double page à 300 ppp. Le choix se fera cotes en main.

## 4.4 Quatre façons de traiter la bande

| Variante | Principe | Reliure restituée | Coût et risque |
| --- | --- | --- | --- |
| V1. Barrettes seules | on accepte la bande non lue | non : convient aux livres dont la marge intérieure dépasse la bande | nul |
| V2. Caméra dans l'axe | une caméra au-dessus de la tête photographie le fond du V (section 5) | oui, à résolution moindre | modéré : optique, polarisation, fusion |
| V2 bis. Deux caméras rasantes | chaque caméra, placée en haut d'une vitre, regarde le long de celle-ci la bande de la vitre d'en face, presque de face | oui, sans raccourci de perspective | à étudier : encombrement, champ dégagé seulement chariots rangés (H) |
| V3. Chariot remanié | un porte-barrette redessiné, plus étroit ou biseauté, réduit $c$ | partiellement | élevé : on touche au guidage et à la mise au point |

V1 est le repli, et il vaut déjà quelque chose : beaucoup de grands livres ont des marges intérieures de plusieurs centimètres. V2 est la référence. V2 bis mérite une maquette en carton avant d'être écartée. V3 n'est envisagé que si les cotes relevées montrent un gain facile.

## 4.5 Un argument de plus pour la caméra

Près du pli, la page d'un livre relié ne suit pas la vitre : elle s'incurve vers le fond du cahier et s'en écarte de plus d'un millimètre sur les derniers centimètres, d'autant plus que le livre est épais et serré (H). Dans cette zone, une barrette serait floue même si elle pouvait y descendre. La caméra, dont la profondeur de champ se compte en centimètres, est le bon outil précisément là où le CIS ne l'est plus. La division du travail entre les deux capteurs n'est donc pas qu'un pis-aller mécanique.

# 5. Deuxième verrou : la caméra de reliure

## 5.1 Combien de points

La bande à photographier mesure 426 mm le long de la reliure et, de part et d'autre du pli, la largeur de la bande non lue augmentée d'un recouvrement de 5 à 10 mm avec l'image de la barrette : de 25 à 30 mm par page (H). La caméra la voit de biais. Sur une vitre inclinée, les points se resserrent d'un facteur $\sin(\varphi/2)$ dans le sens de la pente : 0,71 pour une tête à 90°, 0,77 à 100° (C).

| Capteur de la caméra (grand côté) | Le long de la reliure | En travers, sur la pente, tête à 100° | Seuil de résolution FADGI franchi |
| --- | --- | --- | --- |
| 12 Mpx (4 056 points) | 240 ppp | 185 ppp | aucun |
| 20 Mpx (5 472 points) | 325 ppp | 250 ppp | 2 étoiles |
| 24 Mpx (6 000 points) | 360 ppp | 275 ppp | 2 étoiles |
| 45 Mpx (8 256 points) | 490 ppp | 375 ppp | 3 étoiles |
| 64 Mpx (9 152 points) | 545 ppp | 420 ppp | 3 étoiles et au-delà |

Ces valeurs supposent que le grand côté du capteur couvre exactement les 426 mm ; il faut en retrancher les marges. La conclusion est nette : un capteur de 12 Mpx ne suffit pas, 20 Mpx donnent une bande lisible, et il faut passer la trentaine de mégapixels, plutôt quarante marges comprises, pour que la bande de reliure tienne le niveau du reste de la page à 300 ppp (C).

## 5.2 Ce que la caméra voit à travers le V

La caméra regarde le long du plan de symétrie. Ses rayons arrivent sur chaque vitre sous une incidence de $90^\circ - \varphi/2$ : 45° pour une tête à 90°, 40° pour une tête à 100°. Trois effets en découlent.

**Un décalage par réfraction.** Une lame à faces parallèles traversée de biais décale le rayon sans le dévier, de

$$\delta = t \sin\theta \left(1 - \frac{\cos\theta}{\sqrt{n^2 - \sin^2\theta}}\right)$$

soit 0,9 mm pour une vitre de 3 mm à 40° et 1,1 mm pour une vitre de 4 mm, avec un verre d'indice 1,52 (C). Ce décalage est constant sur chaque vitre : la calibration l'absorbe.

**Une bande aveugle au pli.** Les deux vitres décalent en sens opposés. La caméra ne voit donc aucune des deux pages sur 1 à 1,5 mm de part et d'autre de l'arête (C). C'est le fond du pli : il n'y a rien à y lire.

**Une profondeur à couvrir.** Entre le pli et le haut de la bande, la page s'élève d'environ 20 mm, auxquels s'ajoute la courbure du fond de cahier. À 40 ou 50 cm de distance et diaphragme fermé, cela ne pose pas de difficulté ; la scène est immobile, la pose peut être longue.

## 5.3 La polarisation croisée

Le principe est classique. On éclaire à travers un polariseur, on photographie à travers un second polariseur tourné de 90°, l'analyseur. Le reflet sur le verre conserve la polarisation de l'éclairage : l'analyseur l'arrête. Le papier, lui, diffuse la lumière en la dépolarisant : la moitié passe. Il reste l'image de la page sans le reflet de la vitre.

Dans un V, deux précautions s'ajoutent.

**L'orientation des axes.** Une vitre traversée de biais ne traite pas de la même façon la lumière polarisée dans le plan d'incidence et celle qui lui est perpendiculaire. Si l'éclairage arrive polarisé entre les deux, chaque traversée et chaque reflet modifient son état, et l'analyseur ne l'éteint plus. Il faut donc aligner le polariseur sur l'une des deux directions propres : champ électrique perpendiculaire à la reliure, ou parallèle. La première est la bonne : à 40° d'incidence, une surface de verre réfléchit alors moins de 2 % de la lumière, contre 8 % dans l'autre orientation (C). L'analyseur se place parallèlement à la reliure.

**Le verre lui-même.** Un verre trempé, ou un verre ordinaire serré dans son cadre, devient biréfringent sous contrainte : il fait tourner la polarisation et laisse passer des taches de reflet. Les vitres seront en verre recuit, non trempé, posées sans serrage sur un joint souple.

Cette extinction est rigoureuse au centre de la bande. Vers la tête et le pied du livre, les rayons arrivent en biais dans l'autre sens et un résidu de reflet est à attendre ; la disposition de l'éclairage, par exemple deux rampes parallèles à la reliure, fait partie des essais (H). La polarisation coûte par ailleurs entre deux et trois diaphragmes de lumière (C), ce que la pose longue compense.

## 5.4 Les vitres et leur jonction

- **Épaisseur.** Une barrette CIS est réglée pour une vitre donnée. Les vitres de la tête auront l'épaisseur de la vitre d'origine, à relever au démontage, sauf à recaler les patins des chariots (H).
- **Matière.** Verre extra-clair, pauvre en fer, pour ne pas teinter en vert l'image de la caméra qui traverse le verre de biais.
- **Planéité sous l'effort.** Une vitre de 305 × 426 mm appuyée sur son pourtour et chargée de 60 N fléchit en son centre d'environ 0,07 mm en 4 mm d'épaisseur et de 0,16 mm en 3 mm (C). C'est du même ordre que la profondeur de champ de la barrette : le cadre doit soutenir la vitre au plus près, et l'effort rester modéré.
- **Jonction.** Les deux chants en onglet sont polis puis collés avec une colle optique à polymérisation UV dont l'indice est voisin de celui du verre, par exemple 1,56 pour 1,52 (S) [20]. La jonction ne réfléchit alors presque plus rien, environ 0,02 % (C), et cesse de dessiner une ligne parasite au-dessus du pli. Cette colle n'est pas structurelle : c'est le cadre qui tient les vitres.
- **Arête.** Un chanfrein d'un demi-millimètre évite à la fois d'entailler le fond du livre et d'écailler le verre. Le berceau laisse un dégagement pour le dos : l'arête ne force jamais dans le pli.
- **Intérieur.** Carter fermé, parois floquées de noir, accès de nettoyage : une poussière sur la face intérieure d'une vitre se retrouve sur toutes les pages.

## 5.5 Qui éclaire quand

Les LED des barrettes ne sont pas polarisées. Allumées pendant la pose de la caméra, elles ramèneraient les reflets que la polarisation supprime. À l'inverse, l'éclairage de la caméra fausserait la lecture des barrettes. Les deux éclairages ne sont donc jamais allumés ensemble, et la caméra ne déclenche que chariots rangés hors de son champ. Le pilote libre donne la main sur la lampe de chaque scanner (section 3.4) ; l'orchestrateur n'a plus qu'à ordonner les étapes.

# 6. Troisième verrou : le berceau

## 6.1 La cinématique

**La tête est fixe, le berceau monte.** L'autre choix, une tête qui descend comme la vitre des berceaux artisanaux, obligerait à déplacer à chaque page deux mécanismes de scanner, une caméra réglée et leurs câbles. Ici la partie mobile ne porte que le livre.

**Deux demi-berceaux inclinés** reçoivent les deux plats du livre. Leur angle est celui de la tête. Leur écartement se règle sur l'épaisseur du dos. Ils reposent sur un chariot libre de coulisser latéralement : à mesure que l'on tourne les pages, l'épaisseur passe d'un côté à l'autre et le pli se déplace ; c'est la tête elle-même, en s'engageant dans l'ouverture, qui recentre le livre. Les machines professionnelles alignent elles aussi leur berceau à chaque page, automatiquement (S) [11].

**L'axe de levage** est une vis entraînée par un moteur pas à pas, guidée par deux colonnes ou deux rails. Sa course doit laisser passer, berceau en bas, une page de 30 cm que l'on tourne : de l'ordre de la largeur de la page (H), à vérifier sur une maquette avant de commander les guidages. Une vis irréversible tient la position sans courant pendant le balayage.

## 6.2 L'effort

Quatre capteurs d'effort placés sous le berceau mesurent la somme des appuis. Livre posé, berceau en bas, on fait le zéro ; tout ce qui s'ajoute ensuite est l'effort de placage.

La montée se fait en deux temps : approche rapide jusqu'un peu avant la hauteur de contact mémorisée au cycle précédent, puis approche lente jusqu'à la consigne. Le berceau s'arrête, la vis tient, les barrettes balaient.

Quelle consigne ? Les berceaux artisanaux se contentent du poids de leur vitre, un à trois kilos, pour un livre de format courant (H). Pour une page A3, nous attendons quelques dizaines de newtons (H). La bonne valeur se mesure : on relève la netteté en fonction de l'effort sur de vrais livres, et l'on retient le plus petit effort qui suffit. Une couche de mousse entre berceau et livre répartit l'appui et tolère les irrégularités de reliure.

## 6.3 La sécurité

Un berceau motorisé qui serre un livre contre du verre peut pincer une main, écraser une reliure ou briser une vitre. Quatre barrières, par ordre de robustesse :

1. **Par conception** : le courant des moteurs est limité de sorte que l'effort maximal de l'axe, moteur calé, reste inoffensif ; l'ensemble fonctionne en très basse tension.
2. **Par mesure** : au-delà du plafond d'effort ou en cas de variation brutale, le micrologiciel arrête et redescend, sans passer par l'ordinateur.
3. **Par commande** : la montée exige une action maintenue de l'opérateur, pédale ou bouton ; un arrêt d'urgence coupe la puissance.
4. **Par protection** : chants de verre inaccessibles, carter autour de la tête, lunettes pendant les essais.

L'analyse de risques écrite précède la première mise en mouvement. Le prototype reste un moyen d'essai interne : il n'est pas mis sur le marché. Le jour où une machine ou un kit motorisé serait distribué, il relèverait du règlement européen sur les machines, applicable à partir du 20 janvier 2027 (S) [21]. Le projet publie des plans, pas des machines.

## 6.4 Tourner les pages

Dans cette première machine, l'opérateur tourne la page à la main, berceau en bas. Le mot « automatique » qualifie le cycle : monter, plaquer, balayer, photographier, redescendre.

Le tourne-page automatique existe : par flux d'air chez Treventus (S) [11], par doigt mécanique chez Qidenus (S) [12], dans le prototype à pages tournées automatiquement que Yanagisawa a montré en 2020 (S) [6], ou encore avec une selle motorisée dans des travaux universitaires récents (S) [15]. Il est difficile à fiabiliser sur des livres ordinaires, et nous ne le voulons pas sur des ouvrages anciens tant que la machine n'a pas fait ses preuves. C'est une perspective, pas un lot du stage.

## 6.5 Le cycle

```mermaid
stateDiagram-v2
    [*] --> Repos
    Repos --> Montee : départ du cycle
    Montee --> Placage : contact détecté
    Placage --> Balayage : effort de consigne atteint
    Balayage --> PriseDeVue : chariots rangés, LED des barrettes éteintes
    PriseDeVue --> Descente : image reçue
    Descente --> TournePage : position basse
    TournePage --> Montee : page tournée, action de l'opérateur
    TournePage --> Repos : fin du livre
    Montee --> Arret : effort ou course hors limite
    Placage --> Arret : effort hors limite
    Balayage --> Arret : erreur de liaison ou de chariot
    Arret --> Repos : acquittement par l'opérateur
```

L'état d'arrêt redescend toujours le berceau avant de rendre la main.

# 7. Le logiciel

## 7.1 Quatre couches

- **L'acquisition.** Une instance du pilote `vf3240` par scanner [3], appelée d'abord en ligne de commande, plus tard en bibliothèque. La caméra est pilotée selon son type : libcamera pour un module de Raspberry Pi, V4L2 pour une caméra USB, gPhoto2 pour un boîtier photo.
- **Le micrologiciel des axes.** Un microcontrôleur génère les pas, lit les capteurs d'effort et les fins de course, applique les sécurités de la section 6.3 sans dépendre de l'ordinateur, et dialogue avec lui par une liaison série.
- **L'orchestrateur.** Un programme Python déroule la machine d'états de la section 6.5. Un livre est une séance, une séance est un dossier, et l'état de la séance se lit dans ses fichiers : si le courant saute à la page 212, on reprend à la page 212. C'est le principe que nous appliquons partout ailleurs, la mémoire d'état dans les fichiers plutôt que dans un programme ([[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|cours OSIA]]).
- **Le traitement.** Recalage, couleur, fusion, export. Il travaille à partir des images brutes conservées, donc il se rejoue : une meilleure calibration ou un meilleur algorithme améliorent les livres déjà numérisés.

## 7.2 Ce qu'il faut apporter au pilote libre

| Besoin | Pourquoi | Statut |
| --- | --- | --- |
| Choisir un scanner parmi plusieurs | le pilote ouvre le premier appareil trouvé | à écrire |
| Fonctionner sous Linux | développé et essayé sous macOS ; il faut une règle udev et une campagne d'essais | à valider |
| Conserver et recharger les tables de calibration | gagner 2 à 3 s par page, s'affranchir de la bande blanche | à étudier (H) |
| Borner la course | pas de butée logicielle dans le scanner | à écrire |
| S'appeler sans relancer un processus par page | l'interface de bibliothèque est annoncée comme restant à faire | à étudier |

Ces apports ont vocation à être proposés à l'auteur du pilote, sous ses licences. Tout ce qui est spécifique à Lulilo reste dans l'orchestrateur.

## 7.3 Calibrer la géométrie et la couleur

**Géométrie.** Une mire rigide en V, deux plaques à l'angle de la tête portant une grille imprimée, est plaquée contre les vitres. Les deux barrettes la lisent à l'échelle 1 ; la caméra la photographie. On en tire, pour chaque vitre, la transformation qui ramène l'image de la caméra dans le repère de la page : une homographie, corrigée d'un résidu qui absorbe la distorsion de l'objectif et le décalage de réfraction. Cette calibration vaut tant que la tête n'est pas démontée.

**Couleur.** Une mire de couleur est lue par chaque barrette et photographiée par la caméra à l'emplacement de la bande. On calcule pour chacune des trois sources une correction vers un espace commun. Les LED d'une barrette ont un spectre étroit, celles de la caméra un spectre large : les deux rendus ne coïncideront jamais parfaitement sur tous les pigments. L'écart se mesure en ΔE et figure au rapport d'essais.

**Uniformité.** Les barrettes ont leur propre correction point par point (section 3.2). La caméra reçoit la sienne à partir d'une photographie d'un blanc uniforme.

## 7.4 Raccorder les trois images

Pour chaque page, l'image de la caméra est redressée dans le repère de la page et rééchantillonnée à la résolution de la barrette. Les deux images se recouvrent sur 5 à 10 mm. Deux raffinements sont nécessaires.

**Un recalage local.** La calibration est exacte pour un objet plaqué sur la vitre. Près du pli, la page s'en écarte (section 4.5) et son image se déplace de quelques points. On affine donc l'alignement dans la zone de recouvrement à partir du contenu lui-même, ligne de texte par ligne de texte.

**Un fondu.** La transition se fait par mélange progressif, à plusieurs échelles si un simple dégradé laisse voir la couture.

Nous tenons à deux règles. Les trois images brutes sont toujours conservées : la page fusionnée est un produit dérivé, que l'on doit pouvoir refaire. Et chaque page fusionnée est accompagnée d'un masque qui dit quelle zone vient de quelle source. Celui qui consulte l'image dans vingt ans doit pouvoir savoir que les deux centimètres près du pli n'ont pas la même origine que le reste.

## 7.5 Ce qui sort de la machine

```text
livre_<identifiant>/
  00_notice.yaml             titre, auteur, cote, droits, opérateur, dates, réglages
  bruts/
    p0001_g_cis.tif          page de gauche, barrette
    p0001_d_cis.tif          page de droite, barrette
    p0001_cam.dng            bande de reliure, caméra
  calibration/               mires et tables de la séance
  pages/
    page_0001.tif            page fusionnée
    page_0001.masque.png     provenance de chaque zone
  journal.jsonl              un enregistrement par cycle : efforts, durées, erreurs
```

Une page, une image, un nom stable : c'est exactement l'entrée qu'attend la chaîne décrite dans [[Chaîne complète de numérisation OCR Markdown traduction RAG local]], qui prend le relais pour le redressement fin, l'OCR, la structuration en Markdown et l'indexation. Les fichiers maîtres sont en TIFF ; JPEG 2000 et PDF/A en sont dérivés. Ce sont les trois formats que retiennent les recommandations FADGI pour les volumes reliés, et le JPEG 2000 est celui de la BnF (S) [17] [18].

# 8. Ce que la machine devra prouver

## 8.1 Le référentiel

Nous prenons pour référence les recommandations techniques FADGI de 2023, catégorie des volumes reliés de collections générales (S) [17]. Elles notent une chaîne de numérisation de une à quatre étoiles sur une série de mesures. En voici l'essentiel.

| Mesure | 2 étoiles | 3 étoiles | 4 étoiles |
| --- | --- | --- | --- |
| Résolution réelle | ≥ 242,5 ppp | ≥ 294 ppp | ≥ 396 ppp |
| Exactitude des couleurs, ΔE2000 moyen | < 5 | < 3,5 | < 2 |
| Écart de position entre canaux de couleur | < 0,8 point | < 0,5 point | < 0,33 point |
| Efficacité d'échantillonnage (SFR10) | > 70 % | > 80 % | > 90 % |
| Uniformité de la luminosité | < 5 % | < 3 % | < 1 % |
| Bruit, écart type de L* | < 3 | < 2 | < 1 |
| Exactitude de l'échelle | ± 3 % | ± 2 % | ± 1 % |

La BnF, de son côté, demande 400 ppp au minimum (S) [18]. Le VF3240 n'a pas de mode 400 ppp : on numérise à 600 et l'on réduit.

## 8.2 Les objectifs

| Critère | Seuil de réussite | Objectif | Mesure |
| --- | --- | --- | --- |
| Format utile par page | 297 × 420 mm | 304 × 426 mm | mire graduée |
| Qualité sur les zones lues par les barrettes | FADGI 2 étoiles | FADGI 3 étoiles à 300 ppp | mires de couleur et de netteté |
| Qualité sur la bande de reliure | lisible, ≥ 190 ppp | FADGI 2 étoiles | mêmes mires, placées au fond du V |
| Bande non restituée, par page | ≤ 15 mm sans caméra | 0 mm avec caméra, hors bande aveugle de 1,5 mm | mire graduée dans le pli d'un livre factice |
| Écart au raccord barrette-caméra | < 1 mm | < 0,3 mm, soit moins de 4 points à 300 ppp | grille traversant le raccord |
| Cadence à 300 ppp | ≥ 150 pages par heure | ≥ 250 pages par heure | chronométrage sur 200 pages |
| Effort de placage | mesuré, réglable, plafonné par le matériel | régulé à ± 10 % | capteurs d'effort étalonnés au poids |
| Épaisseur de livre acceptée | 60 mm | 100 mm | livres témoins |
| Reproductibilité | plans et nomenclature publiés | notice suivie avec succès par un tiers | relecture, puis montage par un tiers |
| Coût matière | ≤ 5 000 € TTC | ≤ 4 000 € TTC | nomenclature |

Le niveau 3 étoiles sur les barrettes n'est pas acquis. La résolution et la géométrie ne nous inquiètent pas. L'exactitude des couleurs, avec un éclairage à trois LED, est le point faible attendu (H) : si le ΔE moyen reste entre 3,5 et 5 après correction, la machine sera classée 2 étoiles et nous le dirons.

## 8.3 La cadence

| Mode | Balayage | Cycle estimé pour deux pages | Pages par heure |
| --- | --- | --- | --- |
| 200 ppp, balayages simultanés | 3,9 s | 24 s | ≈ 300 |
| 300 ppp, simultanés | 12,6 s | 33 s | ≈ 220 |
| 300 ppp, l'un après l'autre | 2 × 12,6 s | 45 s | ≈ 160 |
| 600 ppp, simultanés | 24,8 s | 45 s | ≈ 160 |
| 600 ppp, l'un après l'autre | 2 × 24,8 s | 70 s | ≈ 100 |

Ces estimations (C) ajoutent aux durées de balayage publiées [3] 2,5 s de calibration, 5,6 s de retour des chariots et 12 s pour descendre, tourner la page, remonter et photographier la reliure (H). En conservant la calibration et en profitant du tourne-page pour ramener les chariots, le mode 300 ppp simultané descend à 25 s, soit près de 290 pages par heure.

À titre de comparaison, une machine professionnelle semi-automatique annonce jusqu'à 1 500 pages par heure et un robot 2 500 (S) [11] [12]. Lulilo est cinq à dix fois plus lent. Ce n'est pas un défaut de jeunesse, c'est le prix du capteur. Pour un fonds de quelques dizaines ou quelques centaines de grands volumes, c'est acceptable ; pour une numérisation de masse, ce n'est pas la bonne machine.

## 8.4 Le protocole

Chaque critère est mesuré sur mire, puis vérifié sur trois livres témoins choisis pour être difficiles chacun à sa manière : un grand registre à larges marges, un volume épais à reliure serrée, un livre d'art sur papier couché brillant. Les analyses de netteté et de couleur s'appuient sur les outils libres diffusés par le programme FADGI, OpenDICE et AutoSFR (disponibilité à vérifier), ou à défaut sur une mire à bord incliné et un script maison. Les images brutes, les scripts et les résultats sont versés au dépôt : une mesure que personne ne peut refaire ne compte pas.

# 9. Ce qui peut mal tourner

| Risque | Appréciation initiale | Parade | Repli |
| --- | --- | --- | --- |
| La bande non lue est plus large que prévu | probable | relevé de cotes avant tout dessin ; choix d'orientation ; caméra dimensionnée pour 40 mm par page | variante V1 pour les livres à grandes marges |
| Le chariot broute ou décroche une fois incliné | possible | premier indice sur les scanners A4 du galop d'essai, puis essai du VF3240 intact sur plan incliné, dans les deux orientations (M1) | réduire la vitesse ; ressort ou contrepoids de compensation ; changer d'orientation |
| La mise au point est perdue hors du boîtier | possible | même épaisseur de vitre ; mesure de la netteté en fonction de la distance ; cadre rigide | recalage des patins du chariot |
| La calibration ne converge plus | possible | conserver la bande blanche et la géométrie d'origine dans la première tête | tables conservées (H) ; pilote du constructeur |
| Casse au démontage : nappes, barrette, vitre | possible | gestes répétés sur les scanners A4 du galop d'essai ; démontage photographié pas à pas ; troisième scanner | rachat d'un exemplaire |
| Le pilote libre ne se comporte pas sous Linux comme sous macOS | possible | essai dès la réception du premier VF3240, pendant le galop d'essai | pilote SANE du constructeur ; poste macOS pour les essais |
| Reflets ou ligne de jonction dans la bande de reliure | probable au premier essai | polarisation croisée bien orientée, verre recuit, jonction collée, flocage | variante V2 bis ; retouche logicielle de la ligne |
| Raccord visible entre barrette et caméra | probable | mires, recalage local, fondu | accepter une couture visible mais lisible : l'OCR n'en souffre pas |
| Pincement, livre écrasé, vitre brisée | faible si les barrières sont en place, grave | section 6.3 ; essais sur des livres sans valeur | — |
| Périmètre trop large pour un stage | probable | lots ordonnés par incertitude levée ; un résultat publiable à chaque jalon | s'arrêter au jalon atteint ; second stage |
| Le galop d'essai s'éternise, ou rassure à tort | possible | quatre semaines au plus, bilan écrit le 29 janvier ; aucune conclusion sur le VF3240 sans mesure sur le VF3240 | passer au VF3240 quel que soit l'état de la petite tête en V |
| Le VF3240 disparaît du commerce ou change de révision | possible à terme | noter la révision de chaque exemplaire ; modèles vendus sous d'autres marques | les principes se transposent à une autre barrette A3 |
| Les dons mensuels ne couvrent pas les achats prévus | possible | Logikascium assure le démarrage du stage. Vérifier les fonds reçus avant chaque commande. | reporter les achats complémentaires et documenter la dernière maquette utilisable |
| Une antériorité ou un brevet gêne une exploitation | non évalué | projet ouvert et non commercial | recherche d'antériorités avant toute commercialisation [16] |

# 10. Lots, jalons, moyens

## 10.1 Un galop d'essai sur des scanners A4 de récupération

Le stage ne commence pas sur les VF3240. Il s'ouvre par un galop d'essai sur des scanners A4 de récupération : ils ne coûtent rien, et l'on peut en casser un sans regret. C'est une répétition générale à petite échelle, avec les mêmes gestes, les mêmes mesures et la même tête en V, sur un format où une erreur ne retarde rien.

Nous en attendons quatre choses.

1. **Se faire la main.** Ouvrir un scanner, dégager la vitre, repérer la bande blanche, le capteur de position d'origine et les butées, manipuler les nappes sans les rompre. Ces gestes s'apprennent mieux sur un appareil promis à la déchetterie que sur un appareil à 399 €.
2. **Roder la méthode.** Monter le banc de mesure, écrire les scripts, choisir les mires. Tout ce qui servira pour le VF3240 est mis au point ici, y compris l'essai sur plan incliné et la mesure de la netteté en fonction de la distance à la vitre.
3. **Voir le principe fonctionner.** Deux mécanismes A4 derrière deux petites vitres en V forment une tête de numérisation complète, au format d'un livre courant. On y vérifie la géométrie de la section 4, la cohabitation des deux chariots et, si le temps le permet, la caméra de reliure en polarisation croisée.
4. **Amorcer le logiciel.** Sous Linux, beaucoup de scanners A4 se pilotent par SANE sans rien écrire. L'orchestrateur peut donc exister, avec deux scanners et une caméra, avant que le pilotage du VF3240 soit au point.

| Maquette | Ce que l'on monte | La question tranchée |
| --- | --- | --- |
| G1 | deux scanners A4 intacts, pilotés sous Linux, à plat puis inclinés | le banc et les scripts de mesure sont-ils au point ? un CIS grand public supporte-t-il d'être incliné ? |
| G2 | l'un d'eux démonté ; cales d'épaisseur ; vitre remplacée | sait-on démonter et remonter sans casse ? où sont la bande blanche et les butées ? à quelle distance la netteté s'effondre-t-elle ? |
| G3 | une petite tête en V : deux mécanismes, deux vitres | la bande non lue se calcule-t-elle comme prévu ? les deux chariots cohabitent-ils ? |
| G4 | une caméra au-dessus de cette tête, éclairage polarisé | la polarisation croisée éteint-elle les reflets au fond d'un V ? |

G4 est facultative : elle n'est entreprise que si G3 est acquise à la fin de la quatrième semaine du stage. La coupe en onglet et le collage des vitres peuvent se répéter à part, sur des chutes.

**Choisir les scanners.** Il faut des modèles à capteur CIS, sans quoi l'essai n'apprend rien sur la mise au point au contact. On les reconnaît en général à leur finesse et à leur alimentation par le seul câble USB ; les modèles épais, à lampe et à miroirs, sont à capteur CCD (H). Deux exemplaires du même modèle simplifient la tête en V. La prise en charge par SANE se vérifie modèle par modèle, avant le début du stage.

**Ce que le galop d'essai ne dira pas.** Tout ce qui est propre au VF3240 reste à mesurer : ses cotes, son pilote, sa calibration, le comportement d'une barrette de 33 cm sur un guidage incliné. Une barrette A4 est plus courte, plus légère, guidée autrement ; qu'elle supporte l'inclinaison ne prouve pas que l'autre la supportera. Le galop d'essai réduit le risque de maladresse et le risque de méthode. Il ne réduit pas le risque technique du format A3.

**Sa durée est bornée.** Le galop d'essai occupe quatre semaines, de la deuxième à la cinquième. Il commence le lundi 4 janvier 2027 et ne dépend d'aucune livraison. Le vendredi 29 janvier, on consigne ce qui se transpose au VF3240 et ce qui ne se transpose pas, que la petite tête fonctionne ou non. Une maquette A4 aboutie est tentante à perfectionner ; ce n'est pas l'objet du projet.

## 10.2 Une échelle de maquettes

Sur le VF3240, le projet avance ensuite par maquettes successives. Chacune répond à une question, et aucune n'est construite avant que la précédente ait répondu.

| Maquette | Ce que l'on monte | La question tranchée |
| --- | --- | --- |
| M0 | un scanner intact, à plat, piloté sous Linux par le pilote libre | le pilote fonctionne-t-il chez nous ? quelle est la qualité de référence ? |
| M1 | le même scanner sur un plan incliné à 40 puis 50°, dans les deux orientations | le chariot garde-t-il sa régularité ? le moteur suffit-il ? |
| M2 | des cales d'épaisseur entre une mire et la vitre | à quelle distance la netteté s'effondre-t-elle ? |
| M3 | une vitre taillée à la place de la vitre d'origine ; bande blanche déplacée ; tables de calibration conservées | peut-on changer la vitre, déplacer ou supprimer la bande blanche ? |
| M4 | une demi-tête : un mécanisme remonté derrière une vitre inclinée, face à un vrai livre | quelle est la largeur réelle de la bande non lue ? |
| M5 | la tête complète : deux mécanismes, deux vitres collées | les deux chariots cohabitent-ils ? |
| M6 | la caméra, l'éclairage polarisé, la mire en V | la reliure est-elle restituée, sans reflet ? |
| M7 | le berceau motorisé et ses capteurs d'effort | quel effort suffit ? le cycle est-il sûr ? |
| M8 | la machine complète | les critères de la section 8 sont-ils tenus ? |

M0, M1 et M2 ne démontent rien. Si elles concluent mal, il reste deux scanners A3 en état de marche.

## 10.3 Lots et jalons

| Lot | Contenu | Maquettes | Semaines |
| --- | --- | --- | --- |
| 0. Appropriation | état de l'art, lecture du pilote, plan d'essais | — | 1 à 2 |
| G. Galop d'essai | scanners A4 de récupération : démontage, pilotage, mesures, petite tête en V, bilan | G1 à G4 | 2 à 5 |
| 1. Caractérisation du capteur | pilotage du VF3240 sous Linux, mesures à plat et incliné, netteté, calibration | M0 à M3 | 5 à 8 |
| 2. Tête en V | démontage, relevé de cotes, CAO, demi-tête puis tête complète | M4, M5 | 8 à 15 |
| 3. Caméra de reliure | capteur, optique, polarisation, jonction des vitres, calibration | M6 | 12 à 18 |
| 4. Berceau motorisé | cinématique, dimensionnement, commande en effort, sécurité | M7 | 10 à 20 |
| 5. Logiciel | orchestration, d'abord sur les scanners A4 ; acquisition, recalage, fusion, export | toutes | 3 à 23 |
| 6. Recette et transmission | mesures, livres témoins, notice, rapport | M8 | 21 à 26 |

La première semaine commence le lundi 28 décembre 2026. La vingt-sixième s'achève le dimanche 27 juin 2027. Le stage se termine le lundi 28 juin.

| Jalon | Semaine | Date | Ce qui est acquis si l'on s'arrête là |
| --- | --- | --- | --- |
| J0. Galop d'essai conclu | 5 | 29 janvier 2027 | une petite tête en V au format A4, une méthode de mesure rodée, l'ossature du logiciel, et la liste de ce qui se transpose au format A3 |
| J1. Banc caractérisé | 8 | 19 février | un rapport de mesures inédit sur le comportement d'un scanner CIS A3 incliné et hors boîtier, et des contributions au pilote libre |
| J2. Bande non lue mesurée | 11 | 12 mars | la réponse chiffrée à la question que la communauté pose depuis quinze ans |
| J3. Tête complète | 15 | 9 avril | un scanner en V utilisable à la main pour les livres à grandes marges |
| J4. Reliure restituée | 18 | 30 avril | des pages complètes, pli compris |
| J5. Cycle automatique | 21 | 21 mai | une machine qu'un opérateur non spécialiste peut conduire |
| J6. Recette prononcée | 25 | 18 juin | une machine qualifiée, documentée, reproductible |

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

Les barres couvrent des semaines entières. Les essais de recette débutent le mardi 18 mai, au lendemain du lundi de Pentecôte.

Pour loger le galop d'essai dans les six mois, la caractérisation, la tête en V, la caméra et la recette cèdent chacune une semaine par rapport à un enchaînement qui s'en passerait. Le pari est que les gestes et la méthode déjà acquis les font regagner.

## 10.4 Moyens

Un élève-ingénieur à plein temps pendant six mois, du 28 décembre 2026 au 28 juin 2027, sous la direction de Michaël Launay ([[Lulilo Sujet de stage]]). Une journée de clôture suit les 26 semaines prévues par JUNIA HEI pour le stage de fin d'études [23]. Des scanners A4 de récupération pour le galop d'essai. Un poste Linux, une imprimante 3D, l'outillage courant. Un miroitier pour la découpe et le polissage des vitres. Au besoin, un atelier partagé pour les usinages.

# 11. Budget

Les prix sont des prix publics TTC relevés ou estimés fin novembre 2026. Ils sont à confirmer par devis au moment de commander.

| Poste | Détail | Montant TTC |
| --- | --- | --- |
| **Galop d'essai** | scanners A4 de récupération | 0 € |
| **Capteurs** | deux scanners Viisan VF3240 à 399 € [5] | 798 € |
| | un troisième exemplaire : rechange et essais destructifs | 399 € |
| **Optique de reliure** | caméra de 40 Mpx ou plus, objectif, support | 450 € |
| | éclairage LED à haut indice de rendu des couleurs, profilés, diffuseurs, alimentation | 150 € |
| | polariseurs : film pour l'éclairage, filtre pour l'objectif | 90 € |
| | vitres en verre extra-clair recuit, chants en onglet polis, deux plus deux de rechange | 260 € |
| | colle optique UV [20] et lampe UV | 95 € |
| **Berceau et structure** | profilés aluminium, équerres, visserie | 380 € |
| | guidages linéaires, vis d'entraînement, paliers | 260 € |
| | trois moteurs pas à pas et leurs pilotes | 170 € |
| | demi-berceaux : contreplaqué, mousse, feutre | 120 € |
| | quatre capteurs d'effort et leurs amplificateurs | 45 € |
| **Commande** | ordinateur de bord, alimentation, stockage | 190 € |
| | carte des axes, alimentation 24 V, arrêt d'urgence, fins de course, câblage | 210 € |
| **Métrologie** | mire de couleur, mires de netteté et de géométrie | 220 € |
| **Atelier** | impression 3D, consommables, flocage, quincaillerie | 250 € |
| | livres d'essai d'occasion, grands formats | 100 € |
| | **Sous-total** | **4 187 €** |
| | Aléas, 15 % | 628 € |
| | **Total matériel** | **4 815 €** |

Le troisième VF3240 est une assurance contre la casse. Si le galop d'essai montre que le démontage est maîtrisé, son achat peut attendre le premier incident. Le peu de verre et de consommables que demande le galop d'essai est pris sur le poste Atelier.

S'y ajoute la gratification du stage. Du 28 décembre 2026 au 28 juin 2027 inclus, à raison de sept heures par jour du lundi au vendredi, on compte 127 jours de présence, soit 889 heures (C). Ce calcul suppose que les [jours fériés](https://www.service-public.gouv.fr/particuliers/actualites/A19019) sont chômés, y compris le lundi de Pentecôte. Au taux de 4,50 € de l'heure retenu pour 2026 et 2027 [24], la gratification s'élève à 4 000,50 €.

Le projet coûte donc de l'ordre de **8 800 €**, sans compter le temps d'encadrement ni l'atelier.

Logikascium prévoit d'assurer le démarrage du stage, notamment l'accueil du stagiaire, les deux premiers scanners et les maquettes M0 à M3. Le stage ne dépend pas du montant collecté. La conception du berceau et le choix de la caméra commenceraient en mars. Avant de passer chaque commande, Logikascium vérifiera le montant déjà disponible et la part qu'elle peut avancer.

La campagne de dons mensuels **Le Commun des livres** sur Ulule est prévue à partir du 28 décembre 2026. Elle contribuerait à financer le scanner, la numérisation des ouvrages, la reconnaissance de caractères, la relecture et la finalisation de Biblioteko V2. La bibliothèque et les dépôts publics GitHub et GitLab donneront accès aux éditions diffusables, y compris aux personnes qui ne contribuent pas. La publication et l'hébergement se poursuivront après le stage.

# 12. Ouverture et licences

Lulilo n'a de sens que reproductible. Une association qui possède vingt registres n'achètera pas une machine ; elle peut en revanche en construire une, ou emprunter celle d'une voisine, si les plans sont bons.

- **Matériel.** Plans, nomenclature et fichiers de fabrication sous licence CERN-OHL-S 2.0, équivalent matériel d'une licence à réciprocité forte (proposition).
- **Logiciel.** Orchestrateur, micrologiciel et traitement sous AGPL 3.0 (proposition). Les apports au pilote `vf3240` suivent les licences de celui-ci, MIT ou Apache 2.0 [3].
- **Documentation.** CC BY-SA 4.0, comme les notes publiques de ce coffre.
- **Mesures.** Images brutes, scripts et résultats des essais dans le dépôt, y compris ceux qui déçoivent.

La convention de stage précisera que les contributions du stagiaire sont publiées sous ces licences et qu'il en est cité comme auteur. Le cadre légal des logiciels et inventions créés par un stagiaire a été fixé par une ordonnance de 2021 [22] ; la rédaction de la clause est à faire relire.

Nous n'avons pas mené de recherche d'antériorités. Des têtes de numérisation en V ont été brevetées [16] et la technique du prisme de Treventus est protégée [11]. Cela ne gêne pas un projet ouvert et non commercial ; ce serait à examiner avant toute commercialisation.

# 13. Décisions à prendre

| N° | Décision | Proposition | Échéance |
| --- | --- | --- | --- |
| D1 | Angle de la tête | 100° : plus de place pour les chariots dans l'angle, incidence plus faible pour la caméra, valeur déjà pratiquée par les machines professionnelles [12] | avant la commande des vitres, semaine 9 |
| D2 | Orientation des barrettes | B, perpendiculaires à la reliure, si les cotes relevées le permettent | semaine 9 |
| D3 | Épaisseur des vitres | celle de la vitre d'origine | après M2 et M3 |
| D4 | Traitement de la reliure | V2, caméra dans l'axe ; V2 bis maquettée en carton | semaine 12 |
| D5 | Caméra | module de 40 Mpx ou plus piloté par l'ordinateur de bord ; boîtier photo en repli | semaine 12 |
| D6 | Ordinateur de bord | Raspberry Pi 5 si le débit de deux scanners et d'une caméra le permet, mini-PC sinon | semaine 6 |
| D7 | Licences | CERN-OHL-S 2.0, AGPL 3.0, CC BY-SA 4.0 | avant la première publication |
| D8 | Nom | Lulilo, sous réserve de vérifier marques et noms de domaine | avant toute communication |

# Glossaire

| Terme | Sens |
| --- | --- |
| **Analyseur** | Second polariseur, placé devant l'objectif et croisé avec celui de l'éclairage |
| **Arête** | Ligne où se rejoignent les faces extérieures des deux vitres ; elle se loge dans le pli du livre |
| **Bande blanche** | Référence placée dans le scanner, que la barrette lit avant chaque page pour se calibrer |
| **Bande non lue** | Zone proche du pli que la barrette ne peut pas atteindre |
| **Berceau** | Support en V qui porte le livre ouvert |
| **Biréfringence** | Propriété d'un matériau, ici le verre sous contrainte, de modifier la polarisation de la lumière qui le traverse |
| **CIS** | *Contact image sensor* : capteur linéaire aussi long que la page est large, qui lit à l'échelle 1 à travers un réseau de microlentilles, avec son propre éclairage |
| **ΔE2000** | Mesure de l'écart entre deux couleurs ; autour de 1 à 2, l'œil commence à peine à le percevoir |
| **FADGI** | *Federal Agencies Digital Guidelines Initiative* : groupement d'agences fédérales américaines qui publie des recommandations de numérisation patrimoniale, notées de une à quatre étoiles |
| **Onglet** | Chant taillé en biais pour que deux vitres se rejoignent à angle |
| **Petit fond** | Marge intérieure de la page, du côté de la reliure. En français, la *gouttière* est le bord opposé, celui que l'on feuillette : c'est un faux ami de l'anglais *gutter* |
| **Polarisation croisée** | Éclairage et prise de vue à travers deux polariseurs perpendiculaires, pour éteindre les reflets |
| **ppp** | Points par pouce ; un pouce vaut 25,4 mm |
| **SFR** | *Spatial frequency response* : mesure de la netteté réelle d'une chaîne d'image, tirée de la photographie d'un bord incliné |
| **Tête** | Ici, l'ensemble fixe formé des deux vitres en V et de ce qu'elles abritent |

# Références

**Le scanner détourné**

1. Viisan, page du VF3240. <https://www.viisan.com/en/product/VF3240.html>
2. Viisan, guide de démarrage des VF3240 et VF3120 : zone utile, résolution, liaison. <https://manuals.plus/m/429acf46cf3df8b9e6e63c60d3705eaef21b43f76667cd1c2b3b27e2a7685bcc>
3. Michael Steil, *vf3240*, pilote libre en Rust sous licences MIT ou Apache 2.0 : `README.md`, spécification du protocole dans `docs/protocol/`, journal des vérifications dans `docs/hardware/README.md`. État du 4 novembre 2026, consulté le 28 novembre 2026. <https://github.com/mist64/vf3240> ; billet associé : <https://www.pagetable.com/?p=302>
4. iF Design, fiche du VF3240. <https://ifdesign.com/en/brands-creatives/company/beijing-viisan-technology-co-ltd/16925/portfolio/vf3240-a3-size-flatbed-scanner/4544>
5. Amazon.fr, Viisan VF 3240, prix relevé le 28 novembre 2026. <https://www.amazon.fr/Viisan-3240-Scanner-Din-A3-R%C3%A9solution/dp/B07GVN32F4>

**Ce qui existe**

6. Hiroshi Yanagisawa, vidéos : *2020 Semi Automatique Scanner* <https://www.youtube.com/watch?v=aBHgCMeL8OE> ; *Book Shooter 6* <https://www.youtube.com/watch?v=7XKKjUHACLA> ; *Book Shooter 5* <https://www.youtube.com/watch?v=FZcYIXseXkg>
7. DIY Book Scanner : *The Archivist* <https://diybookscanner.org/archivist/> ; fil *Book Shooter MK-V by Hiroshi Yanagisawa* <https://diybookscanner.org/forum/viewtopic.php?t=3501>
8. DIY Book Scanner, forum : scanner à plat sous un V <https://diybookscanner.org/forum/viewtopic.php?t=64> ; caméra contre scanner à plat, barrettes dans une tête plongeante <https://diybookscanner.org/forum/viewtopic.php?t=327&start=20> ; scanners à bord affleurant <https://diybookscanner.org/forum/viewtopic.php?t=3156>
9. Bibliohack, *V-cradle*, berceau en V sous FreeCAD. <https://github.com/Bibliohack/V-cradle>
10. *Linear Book Scanner*. <https://linearbookscanner.org/>
11. Treventus, ScanRobot : IEEE Spectrum, article sur les robots de numérisation de Treventus <https://spectrum.ieee.org/bookscanning-robots-digitize-delicate-texts> ; brochure du ScanRobot 2.0 MDS, 2023 <https://scanrobot.primasoft.bg/media/download_gallery/ScanRobot_2.0_MDS_BookScanner_brochure_web_20230809.pdf> ; présentation du constructeur <https://imageaccess.de/en/?p=13414>
12. Qidenus Technologies, diffusé par The Crowley Company : gamme <https://thecrowleycompany.com/scanners-software/product-brands/qidenus/> ; fiche *Mastered Book Scan 3.0* <https://www.thecrowleycompany.com/wp-content/uploads/2015/04/Qidenus-Technologies-MASTERED-book-scan-3.0.pdf> ; fiche *Smart Book Scan 3.0* <https://www.thecrowleycompany.com/wp-content/uploads/2015/04/Qidenus-Technologies-SMART-Book-Scan-3.0.pdf>
13. Université de Southampton, *Automated Book Scanners*, compte rendu d'une présentation de scanners automatiques à Munich, 2008. <https://eprints.soton.ac.uk/203437/1/Automated_Book_Scanners_Munich_2008_final.pdf>
14. TechRadar, essai du CZUR ET24 Pro. <https://www.techradar.com/au/computing/czur-et24-pro-book-scanner-review>
15. *Apparatus and Method for Automatic Book Scanner*, International Journal of Electrical and Electronics Engineering, vol. 11, n° 5, 2024. <https://www.internationaljournalssrg.org/IJEEE/2024/Volume11-Issue5/IJEEE-V11I5P126.pdf>
16. Brevet US 5 777 660, *Scanner assembly* : tête de numérisation en V et support de livre. <https://patents.justia.com/patent/5777660>

**Qualité d'image**

17. FADGI, *Technical Guidelines for Digitizing Cultural Heritage Materials*, troisième édition, mai 2023, section 3.2. <https://www.digitizationguidelines.gov/guidelines/FADGITechnicalGuidelinesforDigitizingCulturalHeritageMaterials_ThirdEdition_05092023.pdf>
18. Bibliothèque nationale de France, *La numérisation à la BnF* <https://www.bnf.fr/fr/la-numerisation-la-bnf> ; *Formats et techniques de numérisation en mode image* <https://www.bnf.fr/fr/formats-et-techniques-de-numerisation-en-mode-image>

**Optique**

19. Capteurs CIS : *Contact image sensor*, Wikipédia <https://en.wikipedia.org/wiki/Contact_image_sensor> ; brevet US 6 111 244, profondeur de champ d'un réseau de lentilles à gradient d'indice <https://patentimages.storage.googleapis.com/2a/01/98/5c617e1d66a9bc/US6111244.pdf> ; notice des capteurs Mitsubishi Electric série KD <https://manualslib.com/manual/1906741/Mitsubishi-Electric-Kd-Series.html?page=18>
20. Norland Optical Adhesive 61, colle optique à polymérisation UV, indice 1,56 : fiche Edmund Optics. <https://www.edmundoptics.eu/p/1-oz-application-bottle-of-noa-61/4209/>

**Cadre**

21. INRS, *Nouveau règlement machines : quelles évolutions ?*, sur le règlement (UE) 2023/1230. <https://www.inrs.fr/publications/juridique/focus-juridiques/nouveau-reglement-machines.html>
22. Ordonnance n° 2021-1658 du 15 décembre 2021, articles L. 113-9-1 et L. 611-7-1 du code de la propriété intellectuelle ; présentation par CMS Francis Lefebvre. <https://cms.law/fr/fra/news-information/reforme-du-regime-des-inventions-et-des-logiciels-de-collaborateurs-non-salaries>
23. JUNIA, *Livret Formation 2026*. <https://www.junia.com/wp-content/uploads/2026/01/Livret-Formation-2026.pdf>
24. LégiSocial : gratification des stagiaires en 2026 <https://www.legisocial.fr/reperes-sociaux/gratification-stagiaire-2026.html> ; plafond de la sécurité sociale annoncé pour 2027, plafond horaire inchangé <https://www.legisocial.fr/actualites-sociales/8197-plafond-securite-sociale-2027-sont-montants.html>

> [!note] Notes liées dans ce coffre
> [[Lulilo Sujet de stage]] (le stage qui réalise ce projet) · [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] (la suite de la chaîne) · [[Projet Encadré]] (Biblioteko) · [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|cours OSIA]] (la méthode).
