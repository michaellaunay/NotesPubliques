---
titre: Projet de modélisation UML
aliases:
  - Projet de modélisation UML en master
  - Du cahier des charges à la modélisation
type: cours
statut: brouillon
para: ressource
domaines:
  - enseignement
themes:
  - genie-logiciel
  - analyse
  - conception
  - modelisation
  - uml
  - cahier-des-charges
  - glossaire
  - scenarios
  - diagrammes
  - projet-etudiant
  - evaluation
resume: "Guide du projet de modélisation UML de l'UE CLA (master informatique de Lille, Cédric Dumoulin) : ce qui est attendu à chaque itération, comment ranger le dépôt selon le formalisme du Projet Encadré, et le chemin du cahier des charges aux diagrammes (glossaire, cas d'utilisation, scénarios, DSS, QQOQCP et CRUD, classes, états, activités, écrans), illustré sur Kunereti."
niveau: avance
prerequis:
  - "[[Projet Encadré]]"
  - "[[Architecture des logiciels]]"
auteurs:
  - Michaël Launay
langue: fr
confidentialite: publique
rag: true
date_creation: 2026-11-24
date_modification: 2026-11-27
schema_version: 1
uid: 01M86KGYHJZ74QT3EVBCG43VAD
publication:
  - notes-publiques
metadata_verifiees: true
---
# Objet de la note

Cette note s'adresse aux étudiants de master d'informatique qui ont un **projet de modélisation UML** à rendre. Elle répond à deux questions :

1. Qu'est-ce qui est attendu, et sous quelle forme ?
2. Comment passe-t-on d'un cahier des charges à un modèle, sans page blanche et sans diagramme décoratif ?

L'objectif du projet est celui que fixe Cédric Dumoulin dans l'UE **CLA, Conception Logicielle Avancée** (master Informatique de l'université de Lille, parcours Génie Logiciel), pour la partie « conception logicielle » : aller de l'expression des besoins à la conception du logiciel, en produisant des diagrammes UML. La forme des documents est celle que décrit le [[Projet Encadré]] (chapitre 5 de ses annexes) : un dépôt Git, des fichiers Markdown, un répertoire `Conception` à l'arborescence fixée.

Chaque étape est illustrée sur **Kunereti**, un projet de délibération collective sans serveur dont l'analyse figure dans ce coffre ([[KR Analyse]]).

> [!warning] Kunereti est l'exemple, pas le sujet
> Votre sujet est celui que donne l'UE (en 2026 : la gestion d'une file d'attente). Kunereti sert à montrer la démarche sur un cas assez gros pour que les difficultés apparaissent. Ne recopiez ni ses acteurs ni ses classes : ils ne répondent pas à votre cahier des charges.

> [!note] Ce qui est réel et ce qui est reconstitué
> Les acteurs, le glossaire, les cas d'utilisation et les scénarios de Kunereti cités ici existent ([[KR Glossaire métier]], fiches `KR Scénario`). Le diagramme de séquence système, le diagramme de séquence détaillé, les diagrammes de classes, d'états et d'activités, ainsi que la maquette, ont été dressés pour cette note à partir de ces fiches. Ils n'ont pas été relus et ne font pas partie de l'analyse de Kunereti.

# Ce qui est attendu

## Le cadre

| Élément | Ce que demande l'UE                                                                                                                                                                                                                                      |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sujet   | Une description courte, écrite par le commanditaire, et volontairement incomplète. C'est à vous d'identifier les fonctionnalités manquantes et de les décrire.                                                                                           |
| Équipe  | Cette année le travail est individuel, il n'y a pas de constitution d'équipe.                                                                                                                                                                            |
| Dépôt   | Un dépôt Git **par étudiant**, nommé `CLA_2026_prenom_nom`, comme vos projets existent déjà avec d'autres nom, vous pouvez créer un nouveau dépôt et faire un git remote, sur le GitLab de l'université. Le chargé de TD y est ajouté comme développeur. |
| Format  | Markdown.                                                                                                                                                                                                                                                |
| Commits | Obligatoires à la fin de chaque séance de TD, après avoir complété le journal de conception. Conseillés aussi souvent que possible.                                                                                                                      |
| Journal | Un journal de conception par étudiant, une entrée par jour de travail.                                                                                                                                                                                   |
| Rendu   | Par itérations, une par séance de TP. Chaque itération contient aussi les précédentes. Rendu final le 18 décembre 2026.                                                                                                                                  |

## Le contenu, itération par itération

| Itération | Contenu demandé                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1 (TP 3)  | Les documents qui permettent de comprendre ce que doit faire l'application : description du projet, scénarios concrets additionnels, éventuellement des *user stories* (« En tant que *rôle*, je peux… »). Les acteurs. Les cas d'utilisation découverts, leurs diagrammes, et pour chacun le document ou le scénario concret qui a permis de l'identifier. Les classes du domaine, chacune avec sa description, et leurs diagrammes : quelques propriétés, associations, héritages, **sans classe technique**. Un glossaire métier. |
| 2 (TP 4)  | La description textuelle des scénarios. Les *user stories*.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 3 (TP 5)  | Les diagrammes de séquence système (DSS) de quelques scénarios si vous faites tout vous même ou de tous les scénarios si vous utilisez l'IA. Les diagrammes de séquence détaillés tirés de ces DSS.                                                                                                                                                                                                                                                                                                                                  |
| 4         | Les écrans et les maquettes de quelques scénarios ou tous si vous utilisez l'IA.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

Trois mots reviennent : **quelques**, **pourquoi**, **domaine**.

- **exhaustivité**, si vous faites tous à la main sans IA alors quelques scénarios (au moins 4) bien choisis et menés jusqu'au bout suffisent, mais si vous utilisez l'IA, alors vous devez tout faire.
- *Pourquoi* : chaque cas d'utilisation doit pouvoir être rattaché à un document ou à un scénario. Un élément du modèle que rien ne justifie est une invention.
- *Domaine* : à l'itération 1, les classes sont celles du métier. Ni `Controleur`, ni `BaseDeDonnees`, ni `Manager`.

## L'évaluation

L'UE est en contrôle continu intégral, avec trois notes : le projet de génie logiciel (CCgl), le projet d'ingénierie des modèles (CCidm), la présentation finale (PF). La note du projet est pondérée par une note du chargé de TD, fondée sur **l'activité en séance et les rendus dans le dépôt Git**. Deux formules sont appliquées : l'une combine les trois notes (0,3 CCgl + 0,2 CCidm + 0,5 PF), l'autre ne retient que le devoir final.

Deux conséquences pratiques.

- Le dépôt est une pièce de l'évaluation. Un historique qui se réduit à un commit la veille du rendu montre qu'il n'y a pas eu d'itérations.
- Le devoir final se fait sur table, sans ordinateur. Ce que vous aurez fait faire à un outil sans le comprendre ne vous y servira pas.

# Le formalisme : ranger le dépôt

Le [[Projet Encadré]] propose une arborescence. Elle convient telle quelle au projet de CLA.

```text
CLA_2026_prenom_nom_grp/
├── README.md                     titre, objectif, auteurs, version, liens
├── Journal de conception.md      une entrée par jour de travail
├── Gestion du temps/             notes quotidiennes
├── Notes/                        ce qui ne tient pas en cinq phrases dans le journal
├── TD/                           vos exercices (facultatif)
└── Conception/
    ├── _Conception.md            index des documents du répertoire
    ├── Analyse du cahier des charges.md
    ├── Glossaire métier.md
    ├── Glossaire technique.md
    ├── Exigences techniques.md
    ├── Scénarios/                _Scénarios.md, puis un fichier par scénario
    ├── Diagrammes de classes/    un diagramme par scénario, un diagramme global
    ├── Diagrammes d'états transitions/
    ├── Activités/
    └── Interface graphique/      un fichier par écran
```

Chaque répertoire commence par un fichier d'index préfixé par un tiret bas (`_Scénarios.md`), qui liste et relie les autres.

Correspondance entre les deux cadres :

| Demandé par l'UE | Où le ranger |
| --- | --- |
| Description du projet, questions posées | `Analyse du cahier des charges.md`, `Journal de conception.md` |
| Scénarios concrets, *user stories* | `Scénarios/` |
| Acteurs, cas d'utilisation, diagrammes de cas d'utilisation | `Scénarios/_Scénarios.md` |
| Glossaire métier | `Glossaire métier.md` |
| Classes du domaine | `Diagrammes de classes/` (diagramme du domaine) |
| Description textuelle des scénarios, DSS, séquences détaillées | Le fichier du scénario, dans `Scénarios/` |
| Écrans et maquettes | `Interface graphique/` |

Le formalisme prévoit en plus un glossaire technique, des exigences techniques, des diagrammes d'états et des diagrammes d'activités. La page de rendu de l'UE ne les cite pas. Ils se justifient dès qu'un objet a un cycle de vie ou qu'un processus enchaîne plusieurs scénarios : on en verra un exemple de chaque.

**Outil de dessin.** Le cours présente Papyrus, un modeleur UML. Le formalisme admet PlantUML, Mermaid ou D2, qui s'écrivent dans le Markdown et se versionnent ligne à ligne (voir [[PlantUML pour Obsidian]] et [[Mermaid pour Obsidian]]). Les deux se complètent : un outil textuel dessine, un modeleur vérifie la cohérence du modèle. Si vous utilisez Papyrus, exportez l'image et insérez-la dans le fichier Markdown du scénario. Dans cette note, les diagrammes sont en Mermaid quand il sait les faire, en PlantUML sinon (cas d'utilisation, activités, maquettes).

# Du cahier des charges à la modélisation

Le chemin compte onze étapes. Aucune n'est faite une fois pour toutes : l'étape 8 renvoie au glossaire, l'étape 9 renvoie aux scénarios. C'est le sens du mot *itération*.

```mermaid
flowchart TD
    E1[1. Lire et questionner] --> E2[2. Marquer le cahier des charges]
    E2 --> E3[3. Glossaires]
    E3 --> E4[4. Acteurs et cas d'utilisation]
    E4 --> E5[5. Scénarios concrets]
    E5 --> E6[6. Classes du domaine]
    E5 --> E7[7. Séquence système]
    E7 --> E8[8. QQOQCP, CRUD, séquence détaillée, classes du scénario]
    E6 --> E8
    E8 --> E9[9. Classes global, états, activités]
    E9 --> E10[10. Écrans]
    E10 --> E11[11. Cohérence]
    E8 -. termes nouveaux .-> E3
    E9 -. scénarios manquants .-> E5
    E11 -. écarts .-> E3
```

## 1. Lire, questionner, tenir le journal

**À faire.** Lire le sujet en cherchant ce qu'il ne dit pas. Pour le sujet de l'UE, les questions d'amorce sont données : comment un agent s'identifie-t-il ? qui paramètre le système, et comment ? Chaque question va dans le journal de conception, avec les réponses envisagées et celle retenue.

**Sur Kunereti.** Le cahier des charges tient en deux notes ([[présentation_kunereti]] et [[kunereti]]). Une entrée de journal, au format demandé par l'UE :

````markdown
# Vendredi 13/11/2026
- Travail en équipe avec : [membres présents]
- Lecture des deux notes du projet Kunereti
- Identification des acteurs (humains, agents d'IA, systèmes)
- Écriture du scénario « Voter les amendements au jugement majoritaire »
- Question : un votant peut remplacer son bulletin, « seul le dernier
  compte ». Sans serveur, donc sans horloge commune, qui dit lequel
  est le dernier ?
  - solution 1 : la date portée par le bulletin
    - rejetée : c'est le votant qui l'écrit
  - solution 2 (retenue provisoirement) : l'ordre des dépôts dans
    l'historique du dépôt du groupe
    - à vérifier : que se passe-t-il si deux copies divergent ?
- Question : qui déclenche l'ouverture des votes à l'échéance ?
  - non résolue, à poser au commanditaire
````

**Attendu.** Des questions datées, des solutions écartées avec leur raison. Un journal qui ne contient que « fait le diagramme de classes » ne montre pas de conception.

## 2. Marquer le cahier des charges

**À faire.** Recopier le texte du sujet dans `Analyse du cahier des charges.md` et marquer chaque mot utile selon sa nature. Le [[Projet Encadré]] définit quatre balises :

| Balise | Nature | Ce que le mot deviendra souvent |
| --- | --- | --- |
| `<span class="concept">` | Concept : mot qui a un sens pour le projet | Une classe, un acteur |
| `<span class="name">` | Nom propre : identifiant d'une chose ou d'une personne | Une instance, une valeur |
| `<span class="action">` | Action : transformation de l'état | Un cas d'utilisation, une opération |
| `<span class="property">` | Propriété : qualité, durée, quantité | Un attribut, une contrainte, une exigence |

**Sur Kunereti.** Le résumé du projet, marqué :

> Refaire <span class="name">KuneAgi</span> <span class="property">sans serveur central</span>. Les <span class="concept">membres</span> d'une <span class="concept">communauté</span> <span class="action">publient</span> des <span class="concept">contributions</span>, dont des <span class="concept">agents d'IA</span> <span class="action">tirent</span> des <span class="concept">idées</span> ; de <span class="property">petits</span> <span class="concept">groupes de travail</span> <span class="action">co-écrivent</span> des <span class="concept">propositions</span> par <span class="concept">itérations</span>, les <span class="action">amendent</span> et les <span class="action">votent</span> au <span class="concept">jugement majoritaire</span> ; tous les membres <span class="action">soutiennent</span> ou <span class="action">rejettent</span> ce qui est publié. Tout est <span class="concept">fichier</span> <span class="name">Markdown</span> <span class="property">signé</span>, dans des <span class="concept">dépôts</span> <span class="name">Git</span> que chacun <span class="action">copie</span>.

Faites suivre le texte marqué d'un tableau récapitulatif, car les couleurs ne s'affichent que si la feuille de style est installée :

| Concepts | Actions | Propriétés | Noms propres |
| --- | --- | --- | --- |
| membre, communauté, contribution, agent d'IA, idée, groupe de travail, proposition, itération, jugement majoritaire, fichier, dépôt | publier, tirer, co-écrire, amender, voter, soutenir, rejeter, copier | sans serveur central, petit, signé | KuneAgi, Markdown, Git |

**Ce que le marquage apporte.** Trois lignes donnent onze candidats au glossaire, huit candidats aux cas d'utilisation, et une exigence technique (« sans serveur central ») qui pèsera sur tout le reste. « Petit » appelle une question : combien ? La réponse (douze participants au plus) est une donnée du modèle.

**Attendu.** Le texte entier du sujet, marqué. Un mot marqué qui ne se retrouve nulle part ensuite est soit inutile, soit oublié.

## 3. Les glossaires

**À faire.** Écrire `Glossaire métier.md` : un terme, une définition d'une ou deux phrases, dans les mots du commanditaire. Un mot, un sens. Puis commencer `Glossaire technique.md`, qui se remplira aux étapes 6 à 9 : noms de classes, rôles des acteurs, types de données.

**Sur Kunereti.** Quelques entrées de [[KR Glossaire métier]] :

- **Scrutin** : la définition d'un vote : la question, les candidats, la liste figée des votants, les dates, le quorum, la méthode.
- **Bulletin** : le vote d'un membre : un fichier signé, un par votant.
- **Mention** : l'appréciation qu'un votant attribue à un candidat dans un scrutin au jugement majoritaire. Il y en a sept. Le mot est réservé à ce sens.
- **Amendement** : une ou plusieurs modifications corrélées, réunies par une même intention et justifiées par leur auteur.

Le glossaire métier donnera les noms des classes. La règle du [[Projet Encadré]] (§5.5) est stricte : un terme défini dans le glossaire est repris tel quel dans le modèle. « Groupe de travail » devient `GroupeDeTravail`, pas `Team` ni `GroupManager`.

**Attendu.** Des définitions qui permettent de trancher un cas litigieux. « Scrutin : un vote » ne tranche rien ; la définition ci-dessus dit ce qu'un scrutin contient, donc ce que la classe portera.

## 4. Acteurs et cas d'utilisation

**À faire.** Lister les acteurs : tout ce qui est hors du système et échange avec lui, humain ou non. Puis les cas d'utilisation : ce qu'un acteur vient faire, formulé par un verbe à l'infinitif, de son point de vue. Noter pour chaque cas d'utilisation ce qui a permis de le trouver.

Cette étape oblige à **tracer la frontière du système**. Sur Kunereti, l'analyse distingue l'application, le vérificateur (des scripts de contrôle hébergés ailleurs) et la forge qui héberge les dépôts. Ici, le système est l'ensemble application et dépôts ; le vérificateur et la forge sont des acteurs secondaires. Un autre choix est défendable : l'important est de l'écrire.

**Sur Kunereti.** Dix-sept acteurs dans [[KR Analyse]], regroupés ci-dessous, et six cas d'utilisation.

```plantuml
@startuml
left to right direction
actor Candidat
actor Membre
actor Participant
actor Observateur
actor "Élu" as Elu
actor "Agent d'IA" as Agent
actor "Vérificateur" as Verificateur
Participant --|> Membre

rectangle Kunereti {
  usecase "Faire vivre la communauté" as CU1
  usecase "Recueillir les contributions\net tenir les idées" as CU2
  usecase "Co-écrire une proposition\nen groupe de travail" as CU3
  usecase "Discuter" as CU4
  usecase "Soutenir et décider" as CU5
  usecase "Garantir la confiance\nsans serveur" as CU6
}

Candidat -- CU1
Membre -- CU1
Membre -- CU2
Membre -- CU4
Membre -- CU5
Membre -- CU6
Participant -- CU3
Elu -- CU1
Elu -- CU5
Observateur -- CU3
Observateur -- CU6
CU2 -- Agent
CU4 -- Agent
CU6 -- Verificateur
@enduml
```

La traçabilité demandée par l'UE tient en un tableau :

| Cas d'utilisation | Identifié à partir de |
| --- | --- |
| Co-écrire une proposition en groupe de travail | « de petits groupes de travail co-écrivent des propositions par itérations, les amendent et les votent » (résumé du projet) ; scénarios 14 à 23 |
| Garantir la confiance sans serveur | Exigence « sans serveur central » ; scénarios d'erreur 33, 34 et 36 |

**Attendu.** Des cas d'utilisation qui sont des buts d'acteur. « Gérer les bulletins » ou « Se connecter » n'en sont pas : personne n'ouvre l'application pour se connecter. Un acteur sans cas d'utilisation, ou l'inverse, est une anomalie à expliquer.

## 5. Les scénarios concrets

**À faire.** Pour chaque cas d'utilisation retenu, écrire des scénarios concrets : une histoire, avec des personnages nommés et des valeurs. Commencer par le scénario nominal, ajouter ensuite les scénarios d'erreur. Les trier par importance. Un fichier par scénario, selon le plan : résumé, acteurs en jeu, prérequis, étapes numérotées, diagramme de séquence.

**Sur Kunereti.** 51 scénarios. Celui qui sert de fil à la suite : [[KR Scénario 19 Voter les amendements au jugement majoritaire]].

> **Résumé.** L'itération est échue. Les amendements qui portent sur les mêmes passages sont regroupés en un seul scrutin et votés les uns contre les autres et contre le texte d'origine. Bob attribue à chaque version l'une des sept mentions. Son bulletin est un fichier signé.
>
> **Prérequis.** Le délai de l'itération est écoulé. Des amendements sont soumis. Bob est participant du groupe à l'ouverture du scrutin.
>
> **Étapes.** (extrait) 4. Bob ouvre le premier scrutin : l'application lui montre les versions concurrentes, avec l'intention et la justification de chaque amendement. 5. Il attribue une mention à chaque version, texte d'origine compris. 6. Il valide. L'application crée son bulletin, le signe et le dépose. 7. Le vérificateur contrôle que Bob appartient au corps électoral et que le scrutin est ouvert. 8. Bob peut modifier son bulletin jusqu'à la clôture ; seul le dernier compte.

La même chose en *user story* : « En tant que participant, je peux attribuer une mention à chaque version d'un passage, afin que le groupe retienne celle qu'il juge la meilleure. »

**Attendu.** Des étapes où l'on sait toujours **qui** agit. Une phrase à la voix passive (« la transition est déclenchée ») cache un acteur manquant. Des prérequis vérifiables. Au moins un scénario d'erreur par cas d'utilisation important.

## 6. Les classes du domaine

**À faire.** Reprendre les concepts du glossaire et les relier : associations nommées, cardinalités, quelques attributs. Pas d'opérations à ce stade, pas de classes techniques. Chaque classe est accompagnée de sa description, qui est celle du glossaire.

**Sur Kunereti.** Le domaine autour du vote :

```mermaid
classDiagram
    direction LR
    class Membre {
        pseudonyme
    }
    class GroupeDeTravail
    class Proposition
    class Section {
        empreinte
    }
    class Iteration {
        dateEcheance
    }
    class Amendement {
        intention
        justification
    }
    class Scrutin {
        question
        dateCloture
        quorum
    }
    class Bulletin
    GroupeDeTravail "0..5" -- "1..12" Membre : a pour participants
    GroupeDeTravail "1" -- "1" Proposition : co-écrit
    Proposition "1" *-- "1..*" Section : est découpée en
    GroupeDeTravail "1" -- "1..*" Iteration : travaille par
    Amendement "0..*" --> "1..*" Section : vise
    Membre "1" -- "0..*" Amendement : est auteur de
    Iteration "1" -- "0..*" Scrutin : se termine par
    Scrutin "1" -- "0..*" Bulletin : reçoit
    Membre "1" -- "0..*" Bulletin : dépose
```

Les cardinalités viennent du glossaire : « douze au plus par défaut », « un membre participe à cinq groupes au plus », « un groupe, une proposition ».

**Attendu.** Toute association porte un nom et deux cardinalités. Toute cardinalité se justifie par une phrase du sujet ou une décision du journal. `Participant` n'est pas une classe ici : c'est le rôle que joue un membre dans l'association avec un groupe. Confondre un rôle et une classe est l'erreur la plus fréquente de cette étape.

## 7. Le diagramme de séquence système

**À faire.** Pour chaque scénario retenu, dessiner les échanges entre les acteurs et le système vu comme une **boîte noire** : une seule ligne de vie pour le système. Chaque message entrant est une **opération système**, qu'il faudra réaliser.

**Sur Kunereti.** Le scénario 19 :

```mermaid
sequenceDiagram
    actor Bob as Bob (participant)
    participant K as Kunereti
    K-->>Bob: notification « 2 scrutins à voter »
    Bob->>K: consulterScrutin(scrutin)
    K-->>Bob: versions concurrentes, intentions, justifications
    loop pour chaque version, texte d'origine compris
        Bob->>K: attribuerMention(version, mention)
    end
    Bob->>K: validerBulletin()
    K-->>Bob: bulletin signé et déposé
    opt avant la clôture
        Bob->>K: remplacerBulletin()
    end
```

Trois opérations système, plus une quatrième optionnelle. Le diagramme de la fiche d'origine montre déjà l'application, le dépôt du groupe et le vérificateur comme des lignes de vie distinctes : c'est un diagramme d'une autre nature, à mi-chemin de l'étape suivante. Pour le projet, faites les deux, dans l'ordre.

**Attendu.** Une seule ligne de vie pour le système. Des messages nommés par des verbes, avec leurs paramètres. Aucun objet interne : s'il apparaît `BaseDeDonnees` dans un DSS, ce n'en est plus un.

## 8. Ouvrir la boîte : QQOQCP, CRUD, séquence détaillée, classes du scénario

C'est le cœur du projet. Le [[Projet Encadré]] nomme ce passage **réification** : on remplace la boîte noire par les objets qui réalisent chaque opération système, et l'on alterne entre le diagramme de séquence détaillé et le diagramme de classes jusqu'à ce qu'ils se stabilisent. Deux grilles aident à trouver les objets.

**Le QQOQCP** interroge un scénario : Qui, Quoi, Où, Quand, Comment, Combien, Pourquoi. Chaque réponse désigne un objet ou une donnée.

| Question | Réponse (étape) | Objet | Données |
| --- | --- | --- | --- |
| Qui a le droit de voter ? | Ceux de la liste figée à l'ouverture (2, 7) | Scrutin | Liste des votants |
| Sur quoi vote-t-on ? | Chaque amendement concurrent et le texte d'origine (2) | Scrutin, amendement, section | Liste des candidats ; intention, justification |
| Que produit le vote ? | Un bulletin signé, un par votant (6) | Bulletin | Une mention par candidat, signature |
| Quand se ferme-t-il ? | À la clôture, datée (2, 8) | Scrutin | Date de clôture |

**La matrice CRUD** croise ensuite les objets et les scénarios : qui crée (C), lit (R), modifie (U), supprime (D) quoi.

| Objet | 18 Amender | 19 Voter | 20 Dépouiller |
| --- | --- | --- | --- |
| Amendement | C | R U | U |
| Section | R | R | U |
| Scrutin | | C | U |
| Bulletin | | C | R |

Un objet jamais créé, ou jamais lu, signale un scénario manquant. La grille complète et la matrice étendue sont dans [[MU26 07 QQOQCP et CRUD]].

**Le diagramme de séquence détaillé.** Le système devient une boîte blanche :

```mermaid
sequenceDiagram
    actor Bob as Bob (participant)
    participant A as :Application
    participant S as :Scrutin
    participant B as :Bulletin
    participant V as :Verificateur
    Bob->>A: consulterScrutin(scrutin)
    A->>S: versionsCandidates()
    S-->>A: versions
    A-->>Bob: versions, intentions, justifications
    loop pour chaque version
        Bob->>A: attribuerMention(version, mention)
    end
    Bob->>A: validerBulletin()
    A->>B: creer(scrutin, appreciations)
    A->>B: signer(cle)
    A->>S: deposer(bulletin)
    S->>V: controler(bulletin)
    V->>S: estOuvert()
    V->>S: estVotant(auteur)
    V-->>S: bulletin légal
    S-->>A: bulletin enregistré
    A-->>Bob: confirmation
```

**Le diagramme de classes du scénario.** Il ne contient que ce que ce scénario exige : chaque message reçu par un objet devient une opération de sa classe, chaque donnée de la grille QQOQCP devient un attribut.

```mermaid
classDiagram
    class Scrutin {
        question
        dateCloture
        quorum
        methode
        versionsCandidates()
        estOuvert()
        estVotant(membre)
        deposer(bulletin)
    }
    class Bulletin {
        signature
        creer(scrutin, appreciations)
        signer(cle)
    }
    class Appreciation {
        mention : Mention
    }
    class Mention {
        <<enumeration>>
        Excellent
        TresBien
        Bien
        AssezBien
        Passable
        Insuffisant
        ARejeter
    }
    class VersionCandidate {
        <<abstract>>
    }
    class Amendement {
        intention
        justification
    }
    class TexteDOrigine
    class Membre {
        pseudonyme
    }
    Scrutin "1" -- "2..*" VersionCandidate : met en concurrence
    Scrutin "0..*" -- "1..12" Membre : a pour votants
    Scrutin "1" -- "0..*" Bulletin : reçoit
    Membre "1" -- "0..*" Bulletin : dépose
    Bulletin "1" *-- "2..*" Appreciation : porte
    Appreciation "0..*" --> "1" VersionCandidate : juge
    VersionCandidate <|-- Amendement
    VersionCandidate <|-- TexteDOrigine
```

**Ce que l'ouverture de la boîte a fait apparaître.** C'est ce paragraphe, plus que le diagramme, qui montre que vous avez conçu.

- **« Candidat » a deux sens.** Le glossaire réserve le mot à la personne qui demande son admission. Les scénarios l'emploient aussi pour ce qu'un scrutin départage. Une classe ne peut pas porter les deux : elle s'appelle ici `VersionCandidate`, et la question retourne au glossaire.
- **Le lien entre un bulletin et une version porte une donnée**, la mention. Il faut donc une classe pour ce lien, `Appreciation`, que le glossaire ne connaît pas : entrée à proposer.
- **Le texte d'origine est un candidat comme les autres.** D'où l'abstraction `VersionCandidate`, et la cardinalité `2..*` : un scrutin oppose au moins un amendement au texte d'origine.
- **« Seul le dernier bulletin compte »** suppose un ordre entre les bulletins d'un même votant, donc un attribut qui manque encore. La question est dans le journal (étape 1).
- **Le vérificateur est-il dans le système ?** Le diagramme détaillé le montre comme un objet interne, alors que l'étape 4 en faisait un acteur. Les deux diagrammes ne sont pas cohérents : il faut choisir, et corriger l'un des deux.

Le dernier point est laissé visible à dessein. Une incohérence trouvée et nommée vaut mieux qu'un modèle lisse.

**Attendu.** Un diagramme de séquence détaillé par DSS, un diagramme de classes par scénario, et la liste de ce que le passage de l'un à l'autre a changé : termes ajoutés au glossaire, questions ouvertes, scénarios à écrire.

## 9. Diagramme de classes global, états et activités

**Le diagramme de classes global** réunit les diagrammes par scénario. Ce n'est pas une addition : deux scénarios qui nomment différemment la même chose, ou qui donnent deux cardinalités à la même association, révèlent un désaccord à trancher. Il est rangé dans `Diagrammes de classes/` avec les diagrammes par scénario, qui restent.

**Un diagramme d'états** se justifie pour tout objet dont le comportement dépend de son passé. Sur Kunereti, l'amendement, d'après la note de conception [[kunereti]] et les scénarios 18 à 20 :

```mermaid
stateDiagram-v2
    [*] --> submitted : l'auteur signe et soumet
    submitted --> submitted : l'auteur modifie, avant l'échéance
    submitted --> withdrawn : l'auteur retire
    submitted --> to_vote : échéance de l'itération
    to_vote --> accepted : scrutin dépouillé et co-signé, amendement retenu
    to_vote --> rejected : une autre version est retenue
    accepted --> merged : l'autorité fusionne
    accepted --> submitted : le texte de départ a changé
    merged --> [*]
    rejected --> [*]
    withdrawn --> [*]
```

Ce que le diagramme fait apparaître : si le quorum n'est pas atteint, le scrutin est sans effet et le texte d'origine est conservé, mais **aucun scénario ne dit ce que deviennent les amendements**. Ils ne sont ni acceptés ni rejetés. Autre remarque : les états portent des noms anglais hérités du logiciel d'origine, dans un modèle en français. Le guide de nommage doit soit l'assumer, soit le corriger.

**Un diagramme d'activités** décrit un processus qui traverse plusieurs scénarios. Ici, la fin d'une itération (scénarios 18 à 20) :

```plantuml
@startuml
start
:Soumettre les amendements;
:Constater l'échéance de l'itération;
:Regrouper les amendements concurrents;
:Ouvrir un scrutin par groupe d'amendements;
:Déposer les bulletins;
:Signer la clôture;
if (Quorum atteint ?) then (oui)
  :Dépouiller;
  :Rejouer le dépouillement et co-signer;
  if (Un amendement est retenu ?) then (oui)
    :Fusionner l'amendement retenu;
    :Afficher la nouvelle version;
  else (non)
    :Conserver le texte d'origine;
  endif
else (non)
  :Conserver le texte d'origine;
endif
stop
@enduml
```

**Attendu.** Un diagramme d'états a des transitions étiquetées par un événement, et aucun état sans issue qui ne soit final. Un diagramme d'activités a des gardes sur chaque branche. Dans les deux cas, écrivez sous le diagramme ce qu'il a révélé.

## 10. Les écrans

**À faire.** Pour quelques scénarios, dessiner les écrans dans `Interface graphique/`, un fichier par écran, et relier chaque élément de l'écran à une étape du scénario et à une opération système. Le formalisme propose les diagrammes Salt de PlantUML ; un croquis à main levée ou sous Excalidraw convient aussi (voir [[MU26 08 Sketchs]]).

**Sur Kunereti.** L'écran de vote, d'après le croquis 11 du projet :

```plantuml
@startsalt
{+
  { <b>Vote - section 2</b> | 2 / 4 }
  Quel jour pour la question ?
  ==
  {#
    Version | Mention
    Texte d'origine : « lundi » | ^Bien^
    Amendement A : « mardi » | ^Très bien^
    Amendement de Castor-7 : « au choix » | ^Assez bien^
  }
  { [Lire les justifications] | [Signer et voter] }
}
@endsalt
```

| Élément de l'écran | Étape du scénario 19 | Opération système |
| --- | --- | --- |
| Liste des versions | 4 | `consulterScrutin` |
| Liste déroulante des mentions | 5 | `attribuerMention` |
| Bouton « Signer et voter » | 6 | `validerBulletin` |

**Attendu.** Aucun bouton sans opération, aucune opération sans moyen de la déclencher. Un écran qui affiche une donnée absente du diagramme de classes désigne un attribut oublié.

## 11. Vérifier la cohérence

**À faire.** Avant chaque rendu, croiser les documents.

- **Glossaire et scénarios.** Chaque terme du glossaire sert-il dans un scénario ? Un mot revient-il dans plusieurs scénarios sans être défini ? Un tableau de suivi le montre ; sur Kunereti il a fait ajouter cinq termes et en dédoubler un ([[MU26 06 Tableau de suivi glossaire-scénarios]]).
- **Glossaire et classes.** Chaque classe du domaine a-t-elle son entrée, sous le même nom ?
- **Scénarios et diagrammes.** Chaque message d'un DSS correspond-il à une étape ? Chaque opération d'une classe apparaît-elle dans un diagramme de séquence ?
- **Nommage.** Le [[Projet Encadré]] (§5.5) fixe les conventions : classes en `PascalCase`, attributs et opérations en `camelCase`, opérations nommées par un verbe, associations nommées, une seule langue, pas d'abréviation obscure ni de `Manager`.

**Attendu.** La liste des écarts trouvés et de ce que vous en avez fait, y compris « rien, parce que… ».

# L'usage de l'IA

Le [[Projet Encadré]] recommande l'usage de l'intelligence artificielle à condition qu'il soit documenté et traçable. La page de l'UE CLA ne fixe pas de règle : demandez à votre chargé de TD.

Si vous y avez recours, trois principes, détaillés dans [[MU26 00 Développer avec Claude Code et Codex]] :

- un modèle de langage produit un diagramme syntaxiquement correct bien plus facilement qu'un diagramme juste : vérifiez la sémantique, cardinalité par cardinalité ;
- demandez-lui des questions et des grilles à remplir (QQOQCP, CRUD), en lui interdisant de compléter ce que le sujet ne dit pas ;
- consignez dans le journal ce que vous avez demandé et ce que vous avez gardé ou rejeté.

Le devoir final se fait sans ordinateur.

# Avant de rendre

- [ ] Le dépôt porte le nom demandé et le chargé de TD y a accès.
- [ ] Le journal a une entrée par jour de travail, avec des questions et des solutions écartées.
- [ ] Chaque séance de TD se termine par un commit.
- [ ] Le `README.md` et les fichiers d'index mènent à tous les documents.
- [ ] Le glossaire métier est à jour avec les diagrammes de classes.
- [ ] Chaque cas d'utilisation renvoie au document ou au scénario qui le justifie.
- [ ] Les classes du domaine sont décrites, sans classe technique.
- [ ] Chaque scénario retenu a sa description textuelle, son DSS, son diagramme de séquence détaillé et son diagramme de classes.
- [ ] Chaque association a un nom et deux cardinalités.
- [ ] Sous chaque diagramme, une phrase dit ce qu'il montre ou ce qu'il a révélé.
- [ ] Les écrans renvoient aux étapes et aux opérations.
- [ ] L'itération rendue contient les précédentes.

# Références

- UE CLA, Conception Logicielle Avancée, master Informatique, université de Lille, responsable Cédric Dumoulin : [présentation de l'UE](https://www.fil.univ-lille.fr/portail/index.php?dipl=MInfo&sem=GL&ue=CLA&label=Pr%C3%A9sentation).
- Cédric Dumoulin, [Contenu du rendu de projet de GL](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/projetContenuGL.html), [Dépôt GIT](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/creationDepotGIT.html), [exemple de journal de conception](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/journalDeConception(exemple).html), [sujet 2026 : gestion d'une file d'attente](http://www.fil.univ-lille.fr/~dumoulin/enseign/cla/projet/projetGestionFileAttente.html). Pages consultées le 24 novembre 2026.
- [[Projet Encadré]] : formalisme du dépôt et conventions de nommage.
- [[Architecture des logiciels]], [[Agile Unified Process (AUP)]].
- Exemple : [[KR Analyse]], [[KR Glossaire métier]], [[kunereti]], [[présentation_kunereti]].
- Démarche outillée : [[MU26 03 Élicitation]], [[MU26 04 Glossaire métier]], [[MU26 05 Scénarios]], [[MU26 06 Tableau de suivi glossaire-scénarios]], [[MU26 07 QQOQCP et CRUD]], [[MU26 08 Sketchs]].
