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
titre: rKA Scénario 04b : Retrouver sa qualité de membre après la perte de ses clés lorsque l’admission est en mode robuste
type: document
themes:
  - genie-logiciel
  - scenarios
  - cryptographie
  - securite
  - gouvernance
  - retekun eagi
resume: Après avoir perdu son appareil et sa phrase de secours, Bob peut récupérer son identité numérique en mode d'admission robuste. Il prouve, par une nouvelle vérification d'identité, qu'il est bien la personne associée à son ancien compte. En cas de succès, ses anciennes clés sont révoquées, de nouvelles sont générées et il retrouve son compte et son historique. Si l'Annuaire Distribué est actif, l'infrastructure transmet sa nouvelle clé publique à ses membres aval afin qu'ils actualisent leurs propres données.
schema_version: 1
langue: fr
metadata_verifiees: false
---

# Retrouver sa qualité de membre après la perte de ses clés lorsque l'admission est en mode robuste

## Résumé

Bob a perdu son téléphone et n'a pas conservé sa phrase de secours. Il ne dispose donc plus de ses clés privées et ne peut plus accéder à son identité numérique dans la communauté.

En mode d'admission robuste, il existe une procédure permettant de vérifier qu'il est bien la personne physique associée à son ancien compte. Bob déclare avoir perdu ses identifiants et fournit son pseudonyme ainsi que son triplet identifiant. L'application compare le hashcode de ce triplet à celui enregistré dans la fiche correspondant à son pseudonyme.

Si les deux hashcodes correspondent, la procédure de vérification d'identité du scénario 03b est reprise. En cas de succès, les anciennes clés de Bob sont révoquées, la date de révocation est enregistrée et de nouvelles clés sont générées. Bob retrouve son compte et son historique.

Si l'Annuaire Distribué est actif, l'infrastructure transmet sa nouvelle clé publique aux membres aval de Bob, afin qu'ils actualisent cette information dans leur propre partie de l'annuaire. Les relations amont et aval de Bob sont conservées.

Bob ne peut toutefois pas lire les anciens messages qui lui étaient destinés et qui avaient été chiffrés avec ses anciennes clés.

Si la vérification d'identité échoue, Bob ne peut pas engager une nouvelle procédure de réinscription avant le délai prévu par la Charte, dont la valeur par défaut est de 60 jours.

## Acteurs en jeu

- **Bob** : membre ayant perdu ses clés et souhaitant retrouver l'accès à son compte.
- **Application reteKuneAgi** : compare le hashcode du triplet identifiant fourni par Bob à celui enregistré dans sa fiche, puis conduit la procédure de récupération.
- **Vérificateurs humains** : membres tirés au sort qui vérifient l'identité de Bob conformément au scénario 03b.
- **Infrastructure de l'Annuaire Distribué** : transmet la nouvelle clé publique de Bob à ses membres aval lorsque l'annuaire est actif.
- **Membres aval de Bob** : actualisent la clé publique de Bob dans leur propre partie de l'Annuaire Distribué.
- **Vérificateur logiciel** : contrôle la conformité technique des modifications apportées au dépôt de communauté.

## Prérequis

- Bob est membre de la communauté.
- Il a perdu son appareil et ne dispose plus de sa phrase de secours.
- Il ne peut donc plus utiliser ses anciennes clés privées.
- Il connaît son ancien pseudonyme et son triplet identifiant.
- La Charte de la communauté prévoit une admission en mode robuste.

## Étapes du scénario

1. **Constat de la perte des clés.** Bob constate qu'il ne dispose plus de son appareil et qu'il n'a pas conservé sa phrase de secours. Il ne peut donc pas restaurer ses anciennes clés privées ni signer des opérations avec son ancienne identité numérique.

2. **Demande de récupération du compte.** Bob utilise l'application reteKuneAgi pour accéder à la communauté et déclare avoir perdu ses identifiants. Il indique son ancien pseudonyme et saisit son triplet identifiant.

3. **Comparaison des hashcodes.** L'application calcule le hashcode du triplet identifiant fourni par Bob et le compare au hashcode enregistré dans la fiche de membre correspondant à son pseudonyme.
   - Si les hashcodes ne correspondent pas, la procédure s'arrête. Bob peut faire une nouvelle tentative après un délai de 10 secondes, notamment pour corriger une éventuelle faute de saisie.
   - Si les hashcodes correspondent, l'application poursuit la procédure.

4. **Vérification de l'identité.** L'application sélectionne aléatoirement les vérificateurs humains et reprend la procédure de vérification d'identité du scénario 03b. Les vérificateurs s'assurent notamment que le triplet identifiant correspond aux documents officiels de Bob et que les conditions de la Charte sont toujours satisfaites.

5. **Issue défavorable de la vérification.** Si la vérification d'identité échoue, Bob ne récupère pas son compte. Afin d'éviter les tentatives répétées de récupération frauduleuse, il ne peut pas engager une nouvelle procédure de réinscription avant l'expiration du délai fixé par la Charte. Ce délai est de 60 jours par défaut.

6. **Révocation des anciennes clés et génération de nouvelles clés.** Si la vérification d'identité aboutit, les anciennes clés de Bob sont révoquées. La date de révocation est enregistrée dans le dépôt de communauté. L'application génère ensuite de nouvelles paires de clés pour Bob, selon la procédure habituelle.

7. **Restauration de l'accès au compte.** La fiche de membre existante est mise à jour avec les nouvelles clés publiques. Bob retrouve son compte, son pseudonyme et son historique. Il conserve ainsi le lien avec les contributions et les activités de son ancienne identité numérique.

8. **Actualisation de l'Annuaire Distribué, si celui-ci est actif.** L'infrastructure transmet la nouvelle clé publique de Bob à chacun de ses membres aval. Ceux-ci actualisent cette information dans leur propre partie de l'Annuaire Distribué. Les relations amont et aval de Bob restent inchangées : il ne s'agit pas de l'admission d'un nouveau membre, mais de la mise à jour des informations associées à un membre existant.

9. **Limite de récupération des messages privés.** Bob ne peut pas lire les anciens messages qui lui étaient destinés et qui avaient été chiffrés avec ses anciennes clés. La génération de nouvelles clés ne permet pas de déchiffrer rétroactivement ces messages.

## Diagramme de séquence Mermaid

```mermaid id="5rqjmx"
sequenceDiagram
    actor B as Bob
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant V as Vérificateurs humains
    participant S as Vérificateur logiciel
    participant I as Infrastructure de l'Annuaire Distribué
    participant M as Membres aval de Bob

    B->>A: Déclare la perte de ses clés
    B->>A: Fournit son pseudonyme et son triplet identifiant
    A->>C: Récupère la fiche correspondant au pseudonyme
    A->>A: Calcule le hashcode du triplet fourni
    A->>A: Compare les deux hashcodes

    alt Hashcodes différents
        A-->>B: Signale l'échec de la comparaison
        Note over B,A: Nouvelle tentative possible après 10 secondes
    else Hashcodes identiques
        ref over A,V: Vérifier l'identité — procédure du scénario 03b

        alt Vérification d'identité échouée
            A-->>B: Signale le refus de récupération
            Note over B,A: Nouvelle procédure impossible avant le délai prévu par la Charte (60 jours par défaut)
        else Vérification d'identité réussie
            A->>C: Révoque les anciennes clés et enregistre la date
            A->>A: Génère de nouvelles paires de clés
            A->>C: Met à jour la fiche avec les nouvelles clés publiques
            C->>S: Soumet les modifications au contrôle
            S-->>C: Confirme la conformité technique
            A-->>B: Confirme la récupération du compte

            opt Annuaire Distribué actif
                C->>I: Signale la nouvelle clé publique de Bob
                I->>M: Transmet la nouvelle clé publique de Bob
                M->>M: Actualisent leur partie de l'Annuaire Distribué
            end

            Note over B,C: Le pseudonyme et l'historique sont conservés
            Note over B,A: Les anciens messages chiffrés avec les anciennes clés restent illisibles
        end
    end
```

## Conclusion

En mode d'admission robuste, Bob peut récupérer son identité numérique après la perte de ses clés, à condition de démontrer qu'il est bien la personne physique associée à son ancien compte.

La comparaison des hashcodes permet à l'application de vérifier que le triplet identifiant fourni correspond à celui enregistré pour le pseudonyme revendiqué. La vérification humaine prévue au scénario 03b confirme ensuite son identité.

En cas de succès, les anciennes clés sont révoquées, de nouvelles sont générées et la fiche existante est mise à jour. Bob retrouve ainsi son compte et son historique, mais pas les anciens messages chiffrés avec ses anciennes clés.

Si l'Annuaire Distribué est actif, l'infrastructure transmet sa nouvelle clé publique à ses membres aval, qui actualisent leurs propres données. Les relations de Bob dans l'annuaire sont conservées.

En cas d'échec de la vérification d'identité, une nouvelle procédure de réinscription n'est possible qu'après le délai fixé par la Charte, de 60 jours par défaut.

## Références

- Présentation de reteKuneAgi.
- rKA Analyse.
- rKA Glossaire métier.
- Scénario 02 : Rejoindre une communauté.
- Scénario 03b : Admettre un candidat en mode robuste.
- Scénario 27a : Envoyer un message privé à un autre membre.
- Scénario 04a : Retrouver sa qualité de membre après la perte de ses clés lorsque l'admission est en mode léger.
