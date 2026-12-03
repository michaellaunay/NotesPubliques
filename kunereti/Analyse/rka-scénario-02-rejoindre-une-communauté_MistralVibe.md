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
titre: 'rKA Scénario 02 : Rejoindre une communauté'
type: document
themes:
- genie-logiciel
- scenarios
- cryptographie
- kuneagi
resume: 'Scénario d''entrée dans une communauté reteKuneAgi : scan du QR code, vérification de la clé racine, lecture et acceptation de la charte, création des clés et dépôt de la candidature, selon le mode d''admission (léger ou robuste) fixé par la charte.'
schema_version: 1
uid: 01M7AK88VB6361YB6VX9252C7
date_creation: 2026-12-03
langue: fr
date_modification: 2026-12-03
metadata_verifiees: false
---

# **Rejoindre une communauté**

## Résumé

Chloé a reçu le QR code de la Coopérative des Tilleuls. Elle le scanne avec l'application mobile, qui clone le dépôt de communauté, vérifie l'empreinte de la clé racine, crée ses clés et dépose sa candidature. Dans le cas d'une admission légère, elle ne fournit que son pseudonyme et ses langues de communication ; dans le cas d'une admission robuste, elle fournit en outre son triplet identifiant, dont seul le hashcode quitte son téléphone. Chloé ne peut ni lire quoi que ce soit de non public, ni écrire avant d'être admise.

## Acteurs en jeu

- **Chloé** : la candidate.
- **Application mobile reteKuneAgi** : cache entièrement Git et les clés, crée les clés de Chloé et dépose sa candidature.
- **Dépôt de communauté** : porte la charte et reçoit la candidature.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui refusent toute écriture mal formée, mal signée ou illégale.

## Prérequis

- Chloé a installé l'application reteKuneAgi sur son téléphone.
- Elle dispose du QR code de la communauté (affiche, courriel, écran d'un membre) : il contient l'adresse du dépôt de communauté et l'empreinte de sa clé racine.
- La communauté accepte les candidatures (règle de la charte), et sa charte fixe le mode d'admission, léger ou robuste, avec ses paramètres.

## Étapes du scénario

1. Chloé ouvre l'application et choisit « Rejoindre une communauté ».
2. Elle scanne le QR code. L'application y lit l'adresse du dépôt et l'empreinte de la clé racine.
3. L'application clone le dépôt de communauté et vérifie que la notice est bien signée par la clé dont l'empreinte figure dans le QR code. Si ce n'est pas le cas, elle s'arrête et le dit.
4. Chloé lit la charte et l'accepte. La charte lui indique le mode d'admission en vigueur.
5. Elle choisit un pseudonyme et renseigne ses langues de communication. Dans le cas d'une admission robuste, elle fournit en outre son triplet identifiant (prénoms, noms, date de naissance), que l'application transforme immédiatement en hashcode : le triplet lui-même ne quitte jamais son téléphone. L'application génère ses deux paires de clés (signature et chiffrement) et les range dans le coffre du téléphone ; elle lui fait noter une phrase de secours.
6. L'application crée la fiche de membre de Chloé (pseudonyme, clés publiques, langues de communication ; aucune donnée d'identité en clair, seulement le hashcode du triplet identifiant en mode robuste), à l'état `applied`, la signe et la propose au dépôt de communauté par une demande de fusion.
7. Les vérifications automatiques du mode d'admission ont lieu lors du dépôt de la candidature (scénarios 3a ou 3b) : preuve d'humanité, unicité du pseudonyme et, en mode robuste, unicité du hashcode. Le vérificateur contrôle en outre le schéma et la signature ; la candidature est fusionnée si tout est en ordre, rejetée sinon, et rien n'est écrit dans le dépôt en cas d'échec (pour le pseudonyme, Chloé est invitée à en choisir un autre).
8. L'application affiche « Candidature déposée, en attente d'admission » et ouvre l'accueil : Chloé ne peut lire que les contenus publics de la communauté, et elle ne peut rien écrire. Toute la suite (admission, puis intégration à l'Annuaire Distribué si la charte l'active) fait l'objet des scénarios 3a, 3b et, le cas échéant, 3c.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application mobile reteKuneAgi
    participant C as Dépôt de communauté
    participant V as Vérificateur
    Ch->>A: Scanne le QR code
    A->>C: Clone le dépôt
    A->>A: Vérifie la signature de la notice (empreinte de la clé racine)
    A->>Ch: Affiche la charte
    Ch->>A: Accepte, choisit un pseudonyme, renseigne ses langues
    Ch->>A: Fournit son triplet identifiant (mode robuste seulement)
    A->>A: Génère les clés, les range dans le coffre, calcule le hashcode
    A->>C: Propose la fiche de membre signée (applied)
    C->>V: Demande le contrôle
    V->>V: Vérifie humanité, unicité du pseudonyme et, le cas échéant, du hashcode
    V-->>C: Schéma, signature et vérifications valides
    A->>Ch: Candidature déposée, seuls les contenus publics sont lisibles
```

Ce diagramme illustre le remplacement de l'installation et de l'inscription de 2017 par un seul geste : scanner, cloner, vérifier. La communauté ne reçoit qu'un pseudonyme, des clés publiques et des langues de communication, et, en mode robuste, le seul hashcode du triplet identifiant, calculé sur le téléphone de Chloé : son identité civile ne quitte jamais son appareil. Deux différences avec KuneReti, plus polyvalent : la candidate de reteKuneAgi ne fournit ses langues de communication qu'à la communauté qu'elle rejoint, et elle n'a pas accès, avant son admission, aux contenus non publics de la communauté, l'écriture lui étant également fermée. La suite, l'admission par le mode léger (scénario 3a) ou robuste (scénario 3b), puis l'intégration à l'Annuaire Distribué lorsque la charte l'active (scénario 3c), fait l'objet des scénarios suivants. Un point reste à trancher : la forme exacte de la preuve d'humanité produite lors du dépôt, qui doit être vérifiable par chaque application sans serveur (scénarios 3a et 3b).

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].