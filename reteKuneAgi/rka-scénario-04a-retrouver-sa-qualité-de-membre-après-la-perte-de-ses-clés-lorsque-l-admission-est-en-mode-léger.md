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
titre: 'rKA Scénario 04a : Retrouver sa qualité de membre après la perte de ses clés lorsque l''admission est en mode léger'
type: document
themes:
- genie-logiciel
- scenarios
- cryptographie
- securite
- kuneagi
resume: 'Scénario de perte de clés en mode d''admission léger : aucun guichet « mot de passe oublié », aucun rattachement possible car le pseudonyme est public, réinscription immédiate sous un autre pseudonyme, connexion avec l''historique perdue ; si l''Annuaire Distribué est actif, insertion comme tout nouveau membre.'
schema_version: 1
uid: 01M7AK88VNX34CFE1CPNCSNZP9
date_creation: 2026-12-04
langue: fr
date_modification: 2026-12-16
metadata_verifiees: false
---

# **Retrouver sa qualité de membre après la perte de ses clés lorsque l'admission est en mode léger**

## Résumé

Bob a perdu son téléphone et n'a pas conservé sa phrase de secours. Il n'existe pas de guichet « mot de passe oublié ». Dans le mode d'admission léger, il peut se réinscrire immédiatement, à condition d'utiliser un autre pseudonyme, car il n'existe pas de manière d'empêcher une personne d'usurper son compte en utilisant son pseudonyme (qui est public). La connexion avec son historique est perdue. Si l'Annuaire Distribué est actif, Bob y est inséré comme tout nouveau membre (scénario 3c).

## Acteurs en jeu

- **Bob** : le membre qui a perdu ses clés.
- **Application reteKuneAgi** : explique pourquoi aucun rattachement n'est possible, génère une nouvelle paire de clefs et dépose la nouvelle candidature.
- **Dépôt de communauté** : porte la liste des membres, chacun identifié par son pseudonyme et sa clef publique ; l'ancienne fiche de Bob y demeure.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la nouvelle candidature (scénario 3a).
- **Membres de la communauté** : interviennent, le cas échéant, dans l'insertion de Bob dans l'Annuaire Distribué (scénario 3c).

## Prérequis

- Bob est membre de la Coopérative des Tilleuls.
- Il ne dispose plus de sa clef privée, qui sert à signer et à chiffrer : il a perdu son téléphone et n'a pas conservé la phrase de secours que l'application lui avait fait noter lors de la création de sa paire de clefs (scénario 2).
- La charte fixe le mode d'admission à « léger » (valeur par défaut du glossaire métier).
- Bob dispose du QR code de la communauté, ou peut l'obtenir auprès d'un membre.

## Étapes du scénario

1. Bob installe l'application sur un nouvel appareil et scanne le QR code de la communauté. Il déclare « J'ai perdu mes clés » en indiquant son pseudonyme.
2. L'application explique qu'il n'existe pas de guichet « mot de passe oublié » et pourquoi : en mode léger, la communauté ne connaît de ses membres que le pseudonyme et la clef publique. Le pseudonyme est public : il n'existe pas de manière d'empêcher une personne d'usurper son compte en se présentant sous ce pseudonyme, et rien ne permet de vérifier que la personne qui déclare la perte est bien celle qui a été admise. Toute procédure qui rattacherait une nouvelle paire de clefs à l'ancienne fiche serait donc détournable par un usurpateur.
3. La seule voie est la réinscription : Bob reprend la procédure du scénario 2, comme une nouvelle candidate. Il choisit un autre pseudonyme : l'unicité du pseudonyme est vérifiée lors du dépôt, et son ancien pseudonyme reste pris par son ancienne fiche.
4. L'application génère sa nouvelle paire de clefs (signature et chiffrement), la range dans le coffre du téléphone, lui fait noter une nouvelle phrase de secours, puis dépose la nouvelle candidature. Les vérifications automatiques du mode léger ont lieu lors du dépôt (preuve d'humanité, unicité du pseudonyme) ; une fois satisfaites, Bob redevient membre (scénario 3a).
5. Le nouveau compte de Bob repart vierge : nouveaux Jetons de Priorité, aucune participation héritée. La connexion avec son historique est perdue : ce qu'il a écrit sous son ancien pseudonyme reste attribué à ce pseudonyme, et ses messages privés anciens, chiffrés pour la clé perdue, ne sont plus lisibles.
6. Si l'Annuaire Distribué est actif, Bob y est inséré comme tout nouveau membre (scénario 3c) : il reçoit de nouvelles relations amont et aval, celles de son ancienne identité ne sont pas reprises.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    B->>A: Scanne le QR code, déclare la perte de ses clés
    A-->>B: Explique : aucun rattachement possible, réinscription nécessaire
    B->>A: Se réinscrit, en choisissant un autre pseudonyme
    A->>A: Génère la nouvelle paire de clefs, fait noter la phrase de secours
    A->>C: Dépose la nouvelle candidature (preuve d'humanité, unicité du pseudonyme)
    C-->>B: Bob redevient membre, sans lien avec son historique
    A->>C: Insère Bob dans l'Annuaire Distribué, s'il est actif (scénario 3c)
```

Ce diagramme illustre le prix du mode léger : la réinscription y est immédiate, sans vérificateurs ni quarantaine, mais aucune garantie d'identité ne l'accompagne. C'est la contrepartie exacte de sa fluidité : puisque l'admission n'a vérifié qu'une présomption d'humanité et l'unicité du pseudonyme, la communauté ne détient aucun élément permettant de relier une personne physique à un compte ; le pseudonyme, public, ne prouve rien, et toute tentative de rattachement ouvrirait la porte à l'usurpation. La perte des clés entraîne donc la perte de l'identité de compte, là où le mode robuste offre une procédure de réinscription protégée par le triplet identifiant et ses vérificateurs (scénario 04b). Deux points restent à trancher : le sort de l'ancienne fiche de Bob, qui reste dans la liste des membres, avec ses jetons posés et ses groupes, jusqu'à un éventuel constat d'inactivité (scénario 46) ou départ (scénario 38a), et quiconque retrouvant l'appareil perdu pouvant signer à sa place ; et la coexistence temporaire des deux comptes de la même personne, illustration de la vulnérabilité aux comptes multiples assumée par le mode léger, dont le remède n'est pas une bascule du mode léger au mode robuste, impossible : la seule solution envisagée à ce stade est de recréer une autre communauté en mode robuste à partir de la première (scénario 1b), et d'en informer les membres de l'ancienne.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].