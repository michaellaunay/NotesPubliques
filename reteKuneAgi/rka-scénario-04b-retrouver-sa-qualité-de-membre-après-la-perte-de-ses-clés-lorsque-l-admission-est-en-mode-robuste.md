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
titre: 'rKA Scénario 04b : Retrouver sa qualité de membre après la perte de ses clés lorsque l''admission est en mode robuste'
type: document
themes:
- genie-logiciel
- scenarios
- cryptographie
- securite
- kuneagi
resume: 'Scénario de perte de clés en mode d''admission robuste : procédure de réinscription protégée par la vérification du pseudonyme, par le hashcode du triplet identifiant et par des vérificateurs tirés au sort, révocation des anciennes clés après le succès de la vérification, génération des nouvelles, compte et historique retrouvés.'
schema_version: 1
uid: 01M7AK88VNX34CFE1CPNCSNZQA
date_creation: 2026-12-04
langue: fr
date_modification: 2026-12-16
metadata_verifiees: false
---

# **Retrouver sa qualité de membre après la perte de ses clés lorsque l'admission est en mode robuste**

## Résumé

Bob a perdu son téléphone et n'a pas conservé sa phrase de secours. Il n'existe pas de guichet « mot de passe oublié ». Dans le mode d'admission robuste, il déclare qu'il a perdu ses identifiants et entame une procédure de réinscription, en fournissant son pseudonyme et son triplet identifiant. L'application vérifie d'abord que le pseudonyme fourni par Bob figure dans la liste des pseudonymes des membres de la communauté, puis que le hashcode du triplet identifiant fourni correspond à celui enregistré pour ce pseudonyme dans le dépôt de la communauté ; si les deux correspondent, la procédure du scénario 3b est reprise avec des vérificateurs tirés au sort. En cas de succès, les anciennes clés de Bob sont révoquées, de nouvelles sont générées, et Bob retrouve l'intégralité de son compte et de son historique. En cas d'échec de la vérification d'identité, il ne peut pas engager de nouvelle procédure de réinscription avant la durée fixée par la charte (60 jours par défaut).

## Acteurs en jeu

- **Bob** : le membre qui a perdu ses clés.
- **Application reteKuneAgi** : compare le hashcode du triplet fourni, sélectionne aléatoirement les vérificateurs, révoque les anciennes clés et génère les nouvelles.
- **Vérificateurs tirés au sort** (Émile, Fatou et Gerhard) : reprennent la vérification d'identité et des conditions pour être membre, comme dans l'admission en mode robuste (scénarios 3b et 27b).
- **Infrastructure de la communauté** : en cas de succès, adresse aux membres « aval » de Bob le message privé de mise à jour de sa clé publique lorsque l'Annuaire Distribué est actif.
- **Membres « aval » de Bob** : actualisent la clef publique de Bob dans leur part d'Annuaire Distribué lorsque celui-ci est actif.
- **Dépôt de communauté** : porte la fiche de Bob, avec le hashcode de son triplet identifiant ; il enregistrera la révocation des anciennes clés et sa date.
- **Autorité et vérificateur** (les scripts de contrôle) : contrôlent et fusionnent les transitions d'état.

## Prérequis

- Bob est membre de la Coopérative des Tilleuls, admis en mode robuste : sa fiche de membre porte le hashcode de son triplet identifiant.
- Il ne dispose plus de sa clef privée, qui sert à signer et à chiffrer : il a perdu son téléphone et n'a pas conservé la phrase de secours que l'application lui avait fait noter lors de la création de sa paire de clefs (scénario 2).
- Il se souvient de son pseudonyme (public) et de son triplet identifiant (prénoms, noms, date de naissance).
- La charte fixe le nombre de vérificateurs (trois par défaut), le délai de vérification (dix jours par défaut) et la durée minimale entre deux procédures de réinscription (60 jours par défaut).
- Bob dispose du QR code de la communauté, ou peut l'obtenir auprès d'un membre.

## Étapes du scénario

1. Bob installe l'application sur un nouvel appareil et scanne le QR code de la communauté. Il déclare « J'ai perdu mes identifiants » et entame la procédure de réinscription, en fournissant son pseudonyme et son triplet identifiant. Il n'existe pas de guichet « mot de passe oublié » : la procédure repose sur ce que la communauté peut vérifier par elle-même.
2. L'application vérifie que le pseudonyme fourni par Bob figure dans la liste des pseudonymes des membres de la communauté dans le dépôt. Si ce pseudonyme n'y figure pas, la procédure s'arrête : Bob en est informé et peut reprendre après 10 secondes (il peut avoir fait une faute de frappe).
3. Si le pseudonyme figure dans la liste des membres, l'application calcule le hashcode du triplet identifiant fourni et le compare à celui enregistré pour ce pseudonyme dans le dépôt de la communauté.
4. Si les deux hashcodes ne correspondent pas, la procédure s'arrête et Bob peut réessayer après 10 secondes : il peut avoir fait une faute de frappe. Le triplet fourni n'est pas conservé.
5. Si les deux hashcodes correspondent, l'application poursuit la procédure : elle sélectionne aléatoirement des vérificateurs (tirage au sort vérifiable, comme au scénario 3b), et la procédure du scénario 3b est reprise : échange de messages privés entre Bob et ses vérificateurs (scénario 27b), envoi par courriel de la copie partielle de sa pièce d'identité, confrontation du triplet déclaré aux documents officiels, vérification des conditions pour être membre, attestations signées. La vérification se clôt quand tous les vérificateurs ont répondu ou à l'échéance [fixée par la charte et repérée grâce à la référence temporelle commune / *pas de solution identifiée sans horloge*].
6. Si la vérification d'identité de Bob échoue (majorité des avis exprimés défavorable, ou personne ne s'est prononcé), il ne peut pas engager de nouvelle procédure de réinscription avant la durée définie par la charte (60 jours par défaut) [délai mesuré grâce à la référence temporelle commune / *pas de solution identifiée sans horloge*] : ce délai évite les attaques par multiplication de fausses déclarations de perte de clés, qui monopoliseraient des vérificateurs et inviteraient à l'usurpation. Les anciennes clés de Bob ne sont pas révoquées : son compte demeure inchangé, et il peut, par exemple, retrouver son appareil.
7. Les anciennes clés de Bob ne sont révoquées qu'après le succès de la procédure de réinscription complète, après la déclaration positive des vérificateurs. La date de leur révocation est alors enregistrée dans sa fiche, et sa nouvelle paire de clefs est générée, que l'application range dans le coffre du téléphone en lui faisant noter une nouvelle phrase de secours ; sa fiche de membre existante est mise à jour avec sa nouvelle clef publique. La transition est contrôlée par le vérificateur (les scripts de contrôle) avant qu'une autorité ne la fusionne dans le dépôt de communauté. Pendant toute la procédure, les anciennes clés sont donc restées valides.
8. Tout fichier signé par l'ancienne clé après la date de révocation est refusé. Bob retrouve l'intégralité de son compte et de son historique : son pseudonyme, ses groupes de travail, ses Jetons de Priorité posés, ses écrits restés attribués à son pseudonyme. Il ne peut plus lire les anciens messages qui lui étaient destinés et qui avaient été chiffrés par l'ancienne clé.
9. Lorsque l'Annuaire Distribué est actif, les membres « aval » de Bob reçoivent, une fois la procédure achevée avec succès, un message privé de l'infrastructure leur demandant de mettre à jour la clef publique de Bob dans leur part d'Annuaire Distribué. Les relations « amont » et « aval » de Bob restent inchangées : il ne s'agit pas de l'admission d'un nouveau membre, mais de la mise à jour des informations d'un membre existant.
10. Le triplet identifiant fourni est effacé de son appareil dès que la procédure est conclue, avec succès ou échec, comme dans l'admission en mode robuste (scénario 3b).

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant V as Vérificateurs tirés au sort
    B->>A: Déclare la perte de ses identifiants, fournit pseudonyme et triplet
    A->>C: Vérifie que le pseudonyme figure dans la liste des pseudonymes des membres
    alt Pseudonyme absent de la liste
        A-->>B: Procédure arrêtée, reprise après 10 secondes
    else Pseudonyme présent dans la liste
        A->>C: Compare le hashcode du triplet à celui enregistré pour le pseudonyme
        alt Hashcodes différents
            A-->>B: Procédure arrêtée, nouvel essai après 10 secondes
        else Hashcodes identiques
            A->>A: Sélectionne aléatoirement les vérificateurs
            V->>B: Reprennent la vérification d'identité (scénarios 3b et 27b)
            V->>C: Déposent leurs attestations signées
            alt Vérification réussie
                A->>C: Révoque les anciennes clés, enregistre la date, génère les nouvelles
                C-->>B: Bob retrouve son compte et son historique
            else Vérification échouée
                C-->>B: Nouvelle procédure bloquée pendant 60 jours (défaut)
            end
        end
    end
```

Ce diagramme montre que le mode robuste offre ce que le mode léger ne peut pas offrir (scénario 4a) : un lien vérifiable entre une personne physique et un compte, fondé sur le hashcode du triplet identifiant enregistré lors de l'admission, puis confirmé par des vérificateurs tirés au sort. La perte des clés n'entraîne donc pas la perte de l'identité de compte : le triplet identifiant joue le rôle d'un secret partagé avec la communauté, sous forme d'empreinte, et la vérification humaine remplace le guichet « mot de passe oublié ». Quatre règles répondent aux points que la rédaction avait laissés ouverts : les anciennes clés ne sont révoquées qu'après le succès de la procédure complète, après déclaration positive des vérificateurs, si bien qu'elles restent valides pendant toute la procédure, quiconque retrouvant l'appareil pouvant encore signer à la place de Bob, et qu'en cas d'échec le compte demeure inchangé ; lorsque l'Annuaire Distribué est actif, les membres « aval » de Bob reçoivent, après le succès, un message privé de l'infrastructure leur demandant de mettre à jour la clé publique de Bob dans leur part ; le délai avant une nouvelle procédure fonctionne en cas de référence temporelle commune, mais aucune solution n'a été trouvée dans le cas contraire ; enfin, une communauté ne peut pas basculer du mode léger au mode robuste, et la seule solution envisagée à ce stade est de recréer une autre communauté en mode robuste et d'en informer les membres de l'ancienne, les comptes de l'ancienne communauté restant sans hashcode et donc sans accès à cette procédure.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].