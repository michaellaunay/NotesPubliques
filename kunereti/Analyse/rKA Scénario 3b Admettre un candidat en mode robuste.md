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
titre: 'rKA Scénario 3b : Admettre un candidat en mode robuste'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- admission
- democratie
- decentralisation
- retekunereti
resume: 'Scénario d’admission robuste d’un candidat : vérification automatisée de l’humanité et de l’unicité du pseudonyme, contrôle de l’unicité de la personne par hashcode, puis vérification humaine de son identité et des conditions d’admission par des membres tirés au sort.'
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 3b : Admettre un candidat en mode robuste

## Résumé

Ce scénario décrit la procédure d’admission d’un candidat lorsque la communauté a choisi le mode robuste dans sa Charte.

La procédure commence par les deux contrôles automatisés également prévus dans le mode léger (scénario 3a) : vérifier que la candidature émane vraisemblablement d'un être humain et que le pseudonyme choisi n'est pas déjà utilisé par un membre de la communauté.

Elle comporte ensuite un contrôle supplémentaire destiné à garantir qu'une même personne ne puisse pas devenir membre plusieurs fois sous des pseudonymes différents. L'application calcule le hashcode du triplet identifiant déclaré par le candidat et le compare aux hashcodes des membres actuels et des anciens membres encore concernés par la période de quarantaine.

Si ces contrôles sont positifs, plusieurs membres de la communauté sont tirés au sort pour vérifier l'identité du candidat et son respect des conditions d'admission définies par la communauté. Le candidat leur transmet individuellement, par courrier électronique, les justificatifs nécessaires. Chaque vérificateur dépose ensuite dans le dépôt une attestation signée, favorable ou défavorable, sans données personnelles.

Si la majorité des avis exprimés est favorable, le candidat devient membre de la communauté.

## Acteurs

- **Chloé** : personne candidate à l'adhésion.
- **L'application reteKuneAgi** : application qui conduit la procédure d'admission, effectue les contrôles automatisés, organise le tirage au sort et assure le suivi des échéances.
- **Le dépôt de la communauté** : dépôt partagé dans lequel sont enregistrées les informations et les attestations nécessaires au fonctionnement de la communauté.
- **Les vérificateurs** : membres de la communauté tirés au sort pour examiner la candidature. Dans l'exemple, il s'agit d'Émile, de Fatou et d'un troisième membre.
- **Le vérificateur de la forge** : personne ou mécanisme chargé de vérifier la régularité technique des transitions enregistrées dans le dépôt.
- **L'autorité de la communauté** : instance habilitée à autoriser la fusion d'une transition dans le dépôt, selon les règles de la communauté.
- **Le serveur de temps central** : service fournissant, dans l'option privilégiée, une référence temporelle commune et vérifiable.

## Prérequis

- Chloé a rejoint la communauté et sa fiche de candidature est dans l'état `applied`.
- La communauté a choisi le mode d'admission robuste dans sa Charte.
- La Charte définit les conditions d'admission des membres.
- Le triplet identifiant déclaré par Chloé lors de son inscription est défini conformément au glossaire métier.
- L'application dispose du mécanisme nécessaire pour calculer le hashcode de ce triplet identifiant.
- Le dépôt contient les hashcodes des membres actuels et ceux des anciens membres dont la période de quarantaine n'est pas échue.
- La Charte définit la durée de quarantaine applicable aux anciens membres.
- La Charte définit le nombre de vérificateurs à tirer au sort et le délai dont ils disposent pour rendre leur avis. À titre de valeur par défaut, le scénario retient trois vérificateurs et un délai de dix jours.
- Le tirage au sort repose sur une graine publique imprévisible, par exemple une balise aléatoire publique ou un mécanisme d'engagements croisés entre plusieurs membres.
- La communauté compte suffisamment de membres pour organiser le tirage au sort ; à défaut, le fondateur assure la vérification.

## Déroulement du scénario

### 1. Prise en compte de la candidature

L'application prend connaissance de la candidature de Chloé et des informations qu'elle a déclarées lors de son inscription, notamment son pseudonyme et son triplet identifiant.

### 2. Vérification automatisée de l'humanité et de l'unicité du pseudonyme

L'application effectue deux contrôles :

- elle vérifie, au moyen du mécanisme prévu à cet effet, que la candidature présente une preuve ou une forte présomption d'émaner d'un être humain. Le mécanisme précis reste à définir ;
- elle vérifie que le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre de la communauté.

La comparaison porte uniquement sur les pseudonymes des membres existants. Les candidatures simultanées portant le même pseudonyme sont considérées comme extrêmement improbables et ne font pas l'objet d'un mécanisme spécifique.

Si l'un de ces contrôles échoue, l'application refuse la candidature. Celle-ci n'est pas conservée dans le dépôt. Chloé peut présenter une nouvelle candidature après un délai d'attente de dix secondes.

### 3. Vérification automatisée de l'unicité de la personne

Si les deux contrôles précédents sont positifs, l'application calcule le hashcode du triplet identifiant déclaré par Chloé.

Elle compare ce hashcode :
- aux hashcodes des membres actuels de la communauté ;
- aux hashcodes des anciens membres dont la période de quarantaine, définie dans la Charte, n'est pas encore échue.

Le hashcode d'un ancien membre reste donc opposable pendant toute la durée de cette période de quarantaine.

Si le hashcode calculé est déjà présent dans le dépôt, l'application refuse la candidature. Celle-ci n'est pas conservée dans le dépôt. Chloé peut présenter une nouvelle candidature après un délai d'attente de dix secondes.

Ce contrôle automatisé vise à empêcher qu'une même personne puisse devenir membre plusieurs fois en utilisant des pseudonymes différents.

### 4. Tirage au sort des vérificateurs

Si tous les contrôles automatisés sont positifs, l'application procède au tirage au sort des vérificateurs parmi les membres de la communauté.

Le tirage utilise une graine publique imprévisible, de manière à ce que son résultat puisse être recalculé et vérifié indépendamment par les différentes instances de l'application.

Pour chaque membre susceptible d'être tiré au sort, l'application calcule un rang à partir de la graine publique et de l'identifiant du membre. Les membres sont classés selon ce rang et les premiers de la liste sont désignés comme vérificateurs.

Le nombre de vérificateurs est celui défini dans la Charte. Le scénario retient provisoirement trois vérificateurs.

Si la communauté ne compte pas suffisamment de membres pour organiser ce tirage, le fondateur assure la vérification.

### 5. Passage à l'état `under_verification` et prise de contact

L'application fait passer la fiche de candidature de Chloé de l'état `applied` à l'état `under_verification`. Cette transition est enregistrée dans le dépôt.

Les vérificateurs sont informés de leur désignation lors de leur prochaine synchronisation avec l'application. Des rappels leur sont adressés avant l'expiration du délai prévu par la Charte.

À partir du passage à l'état `under_verification`, Chloé a le droit de recevoir des messages privés de la part de ses vérificateurs, conformément au fonctionnement décrit dans le scénario 27.

Chaque vérificateur lui communique, par ce canal de messagerie privée, son adresse de courrier électronique.

L'application explique précisément à Chloé la procédure à suivre pour faire vérifier :
- son identité, afin de confirmer qu'elle est bien la personne correspondant au triplet identifiant déclaré lors de son inscription ;
- le respect des conditions d'admission définies par la communauté.

Elle lui indique notamment les documents officiels d'identité à transmettre, les informations qui doivent rester visibles pour permettre la vérification et celles qui peuvent être masquées parce qu'elles ne sont pas nécessaires. Elle lui précise également qu'elle doit transmettre séparément une copie des justificatifs à chacun des vérificateurs, par courrier électronique.

### 6. Transmission des justificatifs d'identité par Chloé

Chloé prépare les copies des documents officiels d'identité nécessaires à la vérification.

Elle masque les informations figurant sur ces documents qui ne sont pas nécessaires pour établir son identité et vérifier les conditions d'admission.

Elle envoie ensuite, par courrier électronique, une copie de ces documents à chacun des vérificateurs, individuellement.

Le courrier électronique est le seul canal prévu pour la transmission des justificatifs. Ceux-ci sont échangés directement entre Chloé et chaque vérificateur, sans passer par le dépôt de la communauté.

Aucune visioconférence ni autre modalité de vérification à distance n'est prévue dans ce scénario.

### 7. Vérification humaine de l'identité et des conditions d'admission

Chaque vérificateur examine individuellement les justificatifs transmis par Chloé.

Il vérifie deux éléments :

- que Chloé est bien la personne correspondant au triplet identifiant qu'elle a déclaré lors de son inscription ;
- qu'elle satisfait aux conditions d'admission définies par la communauté dans sa Charte.

Le contrôle de l'unicité de la personne ayant déjà été effectué par l'application au moyen du hashcode du triplet identifiant, les vérificateurs n'ont pas à rechercher si Chloé disposerait déjà d'un autre compte dans la communauté.

Chaque vérificateur rend un avis favorable ou défavorable à l'admission de Chloé.

### 8. Destruction des justificatifs et dépôt des attestations

Après avoir effectué sa vérification, chaque vérificateur détruit les copies des documents d'identité qu'il a reçues et en informe Chloé.

Il établit ensuite une attestation signée indiquant le résultat de sa vérification : avis favorable ou défavorable.

Cette attestation ne contient aucune donnée personnelle ni copie de document d'identité. Elle est déposée dans le dépôt de la communauté.

Le dépôt conserve ainsi la preuve de la réalisation des vérifications et de leur résultat, sans conserver les documents personnels utilisés pour les effectuer.

### 9. Clôture de la période de vérification et décision

La période de vérification prend fin lorsque tous les vérificateurs ont rendu leur avis ou lorsque le délai fixé par la Charte est écoulé.

L'application détermine alors le résultat de la procédure à partir des attestations signées présentes dans le dépôt.

L'admission est acceptée si la majorité des avis exprimés est favorable.

Si aucun vérificateur ne s'est prononcé dans le délai imparti, la candidature est refusée.

Si la majorité des avis exprimés n'est pas favorable, la candidature est également refusée.

### 10. Vérification de la régularité de la transition

Lorsque la décision d'admission est favorable, la transition de la fiche de Chloé de l'état `under_verification` à l'état `member` est préparée.

Le vérificateur de la forge contrôle la régularité de cette transition. Il recalcule notamment le tirage au sort des vérificateurs à partir de la graine publique et vérifie que le décompte des attestations signées conduit bien à une décision d'admission conforme aux règles de la Charte.

L'autorité de la communauté peut alors autoriser la fusion de la transition dans le dépôt.

### 11. Enregistrement de l'admission

Une fois la transition validée et enregistrée, la fiche de Chloé passe à l'état `member`.

Le dépôt conserve les informations nécessaires à la qualité de membre, notamment :
- le pseudonyme de Chloé ;
- sa clé publique ;
- le hashcode de son triplet identifiant.

Les attestations signées des vérificateurs sont également conservées conformément aux règles de gestion du dépôt.

Les documents officiels d'identité transmis aux vérificateurs ne sont pas conservés dans le dépôt.

L'application informe Chloé de son admission et lui accorde les droits associés à la qualité de membre.

### 12. Refus de la candidature à l'issue de la vérification humaine

Si les conditions d'admission ne sont pas réunies, l'application informe Chloé du refus de sa candidature.

La candidature refusée n'est pas conservée comme candidature active dans le dépôt. Les attestations signées établies par les vérificateurs restent les éléments de preuve de la procédure et de la décision, conformément aux règles de conservation du dépôt.

Chloé peut présenter une nouvelle candidature après un délai d'attente de dix secondes.

## Gestion des échéances de vérification

Le processus de vérification humaine comporte une échéance commune à tous les vérificateurs. Il est donc nécessaire que cette échéance puisse être déterminée de manière cohérente par les différentes instances de l'application.

Deux hypothèses sont envisageables.

### Avec un serveur de temps central

Cette solution est privilégiée.

Le serveur de temps fournit une référence temporelle commune et vérifiable par les différentes instances de l'application.

Au moment où la fiche de Chloé passe à l'état `under_verification`, l'application enregistre l'instant de début fourni par ce serveur.

L'échéance est calculée en ajoutant à cet instant la durée de vérification définie dans la Charte.

Les différentes instances de l'application peuvent consulter le serveur de temps pour déterminer si cette échéance est atteinte. Elles disposent ainsi d'une référence commune pour clôturer la période de vérification et compter les attestations reçues.

Les horodatages utilisés doivent pouvoir être vérifiés afin de garantir la cohérence de la procédure.

### Sans serveur de temps central

En l'absence de serveur de temps central, il faut définir un mécanisme décentralisé permettant d'établir une échéance commune.

Plusieurs pistes sont envisageables :
- utiliser une référence temporelle publique, accessible et vérifiable par tous ;
- s'appuyer sur une séquence d'événements horodatés et validés collectivement ;
- définir une référence temporelle distribuée tenant compte des divergences possibles entre les horloges des différentes instances.

Le mécanisme retenu devra permettre à toutes les instances de déterminer de manière suffisamment fiable le début et la fin de la période de vérification.

Il ne peut pas reposer exclusivement sur les horloges locales des appareils des participants, car celles-ci peuvent être désynchronisées ou manipulées.

La définition précise de ce mécanisme reste à établir.

## Diagramme de séquence

```mermaid
sequenceDiagram
    actor Chloé
    participant App as Application rKA
    participant Dépôt
    participant Émile as Vérificateur 1
    participant Fatou as Vérificatrice 2
    participant Vérif3 as Vérificateur 3
    participant Temps as Serveur de temps
    participant Forge as Vérificateur de la forge
    participant Autorité as Autorité de la communauté

    Chloé->>App: Présente sa candidature (état applied)
    App->>App: Vérifie l'humanité
    App->>App: Vérifie l'unicité du pseudonyme

    alt Échec d'un contrôle
        App-->>Chloé: Refus de la candidature
        Note over App,Dépôt: La candidature n'est pas conservée
        App-->>Chloé: Nouvelle candidature possible après 10 secondes
    else Contrôles positifs
        App->>App: Calcule le hashcode du triplet identifiant
        App->>Dépôt: Recherche du hashcode parmi les membres et anciens membres en quarantaine

        alt Hashcode déjà présent
            App-->>Chloé: Refus de la candidature
            Note over App,Dépôt: La candidature n'est pas conservée
            App-->>Chloé: Nouvelle candidature possible après 10 secondes
        else Hashcode absent
            App->>App: Tire au sort les vérificateurs
            App->>Dépôt: Enregistre la transition applied vers under_verification
            opt Serveur de temps central disponible
                App->>Temps: Demande l'instant de début
                Temps-->>App: Retourne un horodatage vérifiable
                App->>Dépôt: Enregistre l'instant de début et l'échéance
            end

            App-->>Émile: Notification de désignation
            App-->>Fatou: Notification de désignation
            App-->>Vérif3: Notification de désignation
            Note over Chloé,App: Chloé peut désormais recevoir des messages privés

            Émile->>App: Envoie un message privé à Chloé
            App-->>Chloé: Transmet le message privé
            Note over Émile,Chloé: Communication de l'adresse électronique d'Émile

            Fatou->>App: Envoie un message privé à Chloé
            App-->>Chloé: Transmet le message privé
            Note over Fatou,Chloé: Communication de l'adresse électronique de Fatou

            Vérif3->>App: Envoie un message privé à Chloé
            App-->>Chloé: Transmet le message privé
            Note over Vérif3,Chloé: Communication de l'adresse électronique du vérificateur 3

            App-->>Chloé: Explique la procédure et les justificatifs nécessaires

            Chloé->>Émile: Envoie séparément les justificatifs par courriel
            Chloé->>Fatou: Envoie séparément les justificatifs par courriel
            Chloé->>Vérif3: Envoie séparément les justificatifs par courriel

            Émile->>Émile: Vérifie l'identité et les conditions d'admission
            Fatou->>Fatou: Vérifie l'identité et les conditions d'admission
            Vérif3->>Vérif3: Vérifie l'identité et les conditions d'admission

            Émile->>Émile: Détruit les copies reçues
            Fatou->>Fatou: Détruit les copies reçues
            Vérif3->>Vérif3: Détruit les copies reçues

            Émile-->>Chloé: Informe de la destruction des copies
            Fatou-->>Chloé: Informe de la destruction des copies
            Vérif3-->>Chloé: Informe de la destruction des copies

            Émile->>Dépôt: Dépose une attestation signée
            Fatou->>Dépôt: Dépose une attestation signée
            Vérif3->>Dépôt: Dépose une attestation signée

            Note over App,Dépôt: Clôture à réception de tous les avis ou à l'échéance

            App->>Dépôt: Consulte les attestations
            App->>App: Détermine le résultat selon la majorité des avis exprimés

            alt Majorité favorable
                App->>Forge: Demande de vérification de la transition
                Forge->>Forge: Recalcule le tirage et vérifie les attestations
                Forge-->>Autorité: Présente le résultat du contrôle
                Autorité->>Dépôt: Autorise la fusion de la transition
                Dépôt->>Dépôt: Enregistre l'état member et les données nécessaires
                App-->>Chloé: Admission confirmée
            else Majorité non favorable ou aucun avis
                App-->>Chloé: Candidature refusée
                Note over App,Dépôt: La candidature n'est pas conservée comme candidature active
                App-->>Chloé: Nouvelle candidature possible après 10 secondes
            end
        end
    end
```

## Conclusion

Le mode robuste combine deux niveaux de contrôle.

Le premier est entièrement automatisé et commun au mode léger : il vérifie que la candidature émane vraisemblablement d'un être humain et que le pseudonyme n'est pas déjà utilisé. Le mode robuste y ajoute un contrôle automatisé de l'unicité de la personne, fondé sur le hashcode du triplet identifiant.

Le second niveau repose sur une vérification humaine par des membres tirés au sort. Ceux-ci vérifient l'identité du candidat et le respect des conditions d'admission définies par la communauté. Les justificatifs sont transmis individuellement par courrier électronique, puis détruits après examen. Seules les attestations signées, dépourvues de données personnelles, sont déposées dans le dépôt.

Le mécanisme vise ainsi à garantir le principe « une personne = un compte », tout en limitant la conservation des données personnelles au strict nécessaire.

## Références

- [[rKA Analyse]]
- Cas d'utilisation : **Faire vivre la communauté**
- [[rKA Glossaire métier]]
- Scénario 27 : **Échanger des messages privés**
- [[KR Scénario 03 Admettre un candidat]]
