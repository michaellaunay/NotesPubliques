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
titre: 'rKA Scénario 03a : Admettre un candidat en mode léger'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- kuneagi
resume: 'Scénario d''admission d''un candidat en mode léger : vérifications automatiques de l''humanité du candidat et de l''unicité de son pseudonyme lors du dépôt de candidature, puis passage immédiat à l''état de membre.'
schema_version: 1
uid: 01M7AK88VGMPQ8GTD0868QZWGJ
date_creation: 2026-11-29
langue: fr
date_modification: 2026-12-16
metadata_verifiees: false
---

# **Admettre un candidat en mode léger**

## Résumé

La candidature de Chloé déclenche le processus d'admission léger. Lors du dépôt de candidature, le système vérifie que (1) Chloé est une personne réelle, c'est-à-dire un humain et non un robot, et (2) le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre. Lorsque ces vérifications sont faites, Chloé devient membre, sans intervention d'aucun autre acteur humain. Ce mode ne garantit pas qu'une même personne ne possède pas plusieurs comptes sous des pseudonymes différents : cette limite est acceptée en contrepartie de sa fluidité.

## Acteurs en jeu

- **Chloé** : la candidate, qui fournit son pseudonyme et ses langues de communication.
- **Application reteKuneAgi** : effectue les deux vérifications et contrôle les signatures.
- **Dépôt de communauté** : porte la liste des membres (donc des pseudonymes déjà utilisés) et reçoit la fiche de Chloé.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la légalité de la transition d'état.

Aucun membre humain n'intervient dans la décision d'admission : c'est ce qui distingue ce mode du mode robuste (scénario 3b), et ce qui le rend fluide, rapide et sans friction.

## Prérequis

- La fiche de Chloé est à l'état `applied` (scénario 2, « Rejoindre une communauté ») : elle a scanné le QR code de la communauté, cloné le dépôt de communauté, vérifié l'empreinte de sa clé racine et créé sa paire de clefs (signature et chiffrement).
- La charte de la communauté fixe le mode d'admission à « léger » ; elle ne prévoit donc ni vérificateurs tirés au sort, ni triplet identifiant, ni attestation.
- Un moyen de vérifier l'humanité du candidat est disponible : preuve d'humanité ou forte présomption d'humanité, telle que définie dans le glossaire métier (« Admission légère »), sans exiger la communication de son identité civile.
- Le dépôt de communauté contient la liste des membres, qui permet de vérifier l'unicité du pseudonyme.
- Le système ne manipule aucune horloge centrale : aucune étape de ce scénario n'est dépendante d'une échéance datée, ce qui le rend compatible avec un fonctionnement sans horloge.

## Étapes du scénario

1. Chloé dépose sa candidature depuis son application : elle fournit son pseudonyme et ses langues de communication ; son application génère et signe sa fiche de candidate. Elle ne peut ni lire quoi que ce soit de non public, ni écrire avant d'être admise.
2. L'application (de Chloé ou de tout membre qui synchronise) vérifie la preuve d'humanité : Chloé produit, lors du dépôt, l'élément de preuve ou de forte présomption d'humanité attendu, qui ne nécessite ni la communication ni la conservation de son identité civile. En cas d'échec, la candidature est rejetée, rien n'est écrit dans le dépôt, et Chloé, informée, peut présenter une nouvelle candidature après un délai d'attente de 10 secondes, destiné à éviter que des robots ne multiplient les tentatives d'inscription en saturant l'outil de vérification d'humanité.
3. L'application vérifie l'unicité du pseudonyme : le pseudonyme choisi par Chloé est comparé à la liste des pseudonymes des membres enregistrés dans le dépôt de communauté. En cas de collision, Chloé est invitée à en choisir un autre, et rien n'est écrit tant que le pseudonyme n'est pas disponible.
4. Les deux vérifications étant satisfaites, la fiche de Chloé est écrite dans le dépôt de communauté, signée, avec son pseudonyme, sa clef publique et son état d'admission. Elle ne contient ni triplet identifiant, ni hashcode : le mode léger ne les exige pas.
5. La transition `applied → member` est alors légale ; le vérificateur (les scripts de contrôle) recalcule les vérifications et contrôle les signatures avant qu'une autorité fusionne l'écriture dans le dépôt de communauté.
6. Chloé est informée de son admission et membre : elle reçoit le nombre de Jetons de Priorité défini par la charte de la communauté (sept par défaut, la valeur du Glossaire métier, mais le fondateur peut en avoir décidé autrement) et peut désormais consulter les contenus réservés aux membres, contribuer, discuter, participer aux groupes de travail et voter dans les scrutins de la communauté.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé (candidate)
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant V as Vérificateur
    Ch->>A: Dépose sa candidature (pseudonyme, langues) et sa preuve d'humanité
    A->>A: Vérifie que Chloé est une personne réelle
    A->>C: Compare le pseudonyme à la liste des membres
    C-->>A: Pseudonyme disponible
    A->>C: Écrit la fiche de Chloé signée, état member
    C->>V: Demande le contrôle de la transition
    V->>V: Recalcule les vérifications, contrôle les signatures
    V-->>C: Transition applied vers member légale
    C-->>Ch: Chloé est membre (Jetons de Priorité fixés par la charte)
```

Ce diagramme montre que l'admission légère ne fait intervenir personne d'autre que la candidate et des calculs automatiques : c'est sa fluidité, et c'est aussi sa faiblesse. Rien ne distingue deux comptes créés par une même personne, ce qui contredit le principe démocratique « une personne = une voix » : le mode léger est vulnérable à la multiplication des comptes. Le remède prévu n'est pas une bascule de la communauté, qui est impossible : une communauté ne peut pas passer du mode léger au mode robuste, et la seule solution envisagée à ce stade est de recréer une autre communauté en mode robuste à partir de la première (scénario 1b), et d'en informer les membres de l'ancienne (cf. scénario 3b). Ce mode léger a aussi une conséquence sur la perte de clés (scénario 04a) : Chloé peut se réinscrire immédiatement après avoir perdu les siennes, à condition de choisir un autre pseudonyme, sa connexion avec son historique étant perdue. Deux points restent à trancher : la forme exacte de la preuve (ou de la forte présomption) d'humanité, qui devra être choisie pour être vérifiable par chaque application sans serveur, et le sort des écritures d'un candidat refusé, dont la fiche ne doit laisser aucune trace dans l'historique public.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].