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
titre: 'rKA Scénario 01 : Fonder une communauté'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- git
- kuneagi
resume: 'Scénario de fondation d''une communauté reteKuneAgi : dépôt de communauté, clé racine, Charte fondatrice (modèles de documents, étiquettes, règles chiffrées, mode d''admission), miroirs sur deux forges et QR code d''invitation.'
schema_version: 1
uid: 01M7AK88V624B0NX0479PT4V2S
date_creation: 2026-12-03
langue: fr
date_modification: 2026-12-03
metadata_verifiees: false
---

# Scénario 01a - Fonder une communauté à partir de rien

## Résumé

Driss fonde la communauté de la Coopérative des Tilleuls. Il crée le dépôt de communauté, y dépose la Charte fondatrice, puis génère la clé racine, publie le dépôt sur deux forges et obtient le QR code qui permettra aux autres de rejoindre la communauté.

## Acteurs en jeu

- **Driss** : le fondateur, première autorité de la communauté.
- **Application reteKuneAgi** (ligne de commande ou poste de travail) : crée les fichiers, les clés et les signatures.
- **Forges** : les deux hébergements Git où le dépôt est publié.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui refuseront toute écriture mal formée, mal signée ou illégale.

## Prérequis

- Driss a installé l'application reteKuneAgi sur son poste.
- Il dispose d'un compte sur deux forges Git distinctes, qui peuvent le cas échéant être auto-hébergées par des membres de la communauté.
- La coopérative a arrêté le texte de sa Charte fondatrice : les principes de base gouvernant les contenus acceptables (périmètre fonctionnel, institutionnel, géographique, orientations des actions), les conditions pour être membre, les modèles de documents de Problème et de Proposition d'Action, la liste fixe des étiquettes et les règles chiffrées.

## Étapes du scénario

1. Driss lance la création d'une communauté et saisit son nom, sa langue et son identifiant court (`tilleuls`).
2. L'application génère la clé racine de la communauté et la paire de clés personnelle de Driss (signature et chiffrement).
3. Elle crée le dépôt `tilleuls--community` avec sa notice `_Community.md`, les dossiers des fiches de membres, des groupes de travail, des scrutins, des Jetons de Priorité, des messages privés, des processus et des agents, le schéma et le manifeste des scripts de vérification.
4. Driss dépose la Charte fondatrice et renseigne les règles chiffrées : le mode d'admission (léger ou robuste), l'activation éventuelle de l'Annuaire Distribué et son nombre N de membres « amont » et « aval », douze participants par groupe de travail et trois de quorum, cinq groupes par membre, sept Jetons de Priorité par membre, le jugement majoritaire à sept mentions, la majorité qualifiée aux deux tiers, les durées (cycles de modification, vérifications, modérations, quarantaine après un départ) et la demi-vie de la note de comportement coopératif. La charte porte aussi les modèles de documents de Problème et de Proposition d'Action, découpés en sections, et la liste fixe des étiquettes.
5. L'application copie les définitions de processus de base, crée la fiche de membre de Driss, l'inscrit comme autorité et signe la notice avec la clé racine. Driss est le seul membre : tant que la communauté est trop petite pour les tirages au sort, c'est lui qui vérifie les candidatures (scénarios 3a et 3b).
6. Driss publie le dépôt sur les deux forges ; l'application y active le vérificateur épinglé, hébergé hors des dépôts.
7. L'application affiche le QR code : l'adresse du dépôt de communauté et l'empreinte de la clé racine. Driss l'imprime et le diffuse ; les candidates et candidats le scanneront pour rejoindre la communauté (scénario 2).

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant D as Driss
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant F as Forges
    D->>A: Crée la communauté (nom, langue, identifiant)
    A->>A: Génère la clé racine et les clés de Driss
    A->>C: Crée la notice, les dossiers, le schéma
    D->>A: Dépose la Charte fondatrice et les règles chiffrées
    A->>C: Copie les processus de base
    A->>C: Crée la fiche de Driss, l'inscrit comme autorité
    A->>C: Signe la notice avec la clé racine
    D->>F: Publie le dépôt sur deux forges
    A->>F: Active le vérificateur épinglé
    A->>D: Affiche le QR code (adresse et empreinte)
```

Ce diagramme montre qu'une communauté n'est rien d'autre qu'un dépôt signé et son QR code. Driss en est le premier greffier, pas le propriétaire des décisions : dès qu'il y aura d'autres membres, les autorités seront désignées par scrutin, et la charte elle-même se modifiera par un scrutin scellé de toute la communauté (scénario 5). Différence avec KuneReti, plus polyvalent : reteKuneAgi ne crée pas de dépôt central d'idées ; les contenus sont des Problèmes et des Propositions d'Action, co-écrits dans des groupes de travail, et c'est chaque groupe qui aura son propre dépôt, recensé dans le dépôt de communauté (scénario 14b). Deux points restent à trancher : le contenu initial de la liste fixe des étiquettes et des modèles de documents, que la charte embarque dès la fondation et qui pourra s'inspirer des annexes des statuts de coopératives existantes, et la forme exacte de la preuve d'humanité si le fondateur choisit le mode d'admission léger (scénario 3a).

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].