---
scenario: "03b"
title: "Admettre un candidat en mode robuste"
application: "reteKuneAgi"
---

# Scénario 03b — Admettre un candidat en mode robuste

## Résumé

Ce scénario décrit l’admission d’une personne candidate lorsque la Charte de la communauté impose le mode de vérification robuste.

Après les contrôles automatisés préliminaires, l’application vérifie que le hashcode du triplet identifiant déclaré par la personne candidate ne correspond à aucun membre actuel ni à aucun ancien membre encore soumis à la période de quarantaine prévue par la Charte.

Si ces contrôles sont concluants, l’application tire au sort des vérificateurs parmi les membres de la communauté. La candidature passe alors à l’état `under_verification`. Le triplet identifiant est transmis automatiquement, en clair et par message privé individuel, depuis l’appareil de la personne candidate à chacun des vérificateurs désignés. Il reste conservé localement pendant toute la procédure d’admission.

Les vérificateurs procèdent à la vérification humaine de l’identité de la personne candidate et des conditions d’admission. L’admission est prononcée si la majorité des avis exprimés est favorable dans le délai prévu. Les vérificateurs déposent dans le dépôt des attestations signées ne contenant aucune information personnelle.

Lorsque la procédure est définitivement conclue, que ce soit par une admission ou par un refus, le triplet identifiant est effacé de l’appareil de la personne candidate.

## Acteurs

- **Chloé** : personne candidate à l’admission en mode robuste.
- **L’application reteKuneAgi installée sur l’appareil de Chloé** : réalise les contrôles automatisés, calcule le hashcode, effectue le tirage au sort, transmet automatiquement le triplet identifiant aux vérificateurs désignés et assure sa conservation locale jusqu’à la conclusion de la procédure.
- **Les vérificateurs** : membres de la communauté tirés au sort pour examiner la candidature et vérifier l’identité de Chloé ainsi que le respect des conditions d’admission.
- **Le vérificateur de la forge** : contrôle la régularité technique de la transition d’état, notamment le tirage au sort et le décompte des attestations.
- **L’autorité de la communauté** : peut autoriser l'intégration de la transition d'état dans le dépôt.
- **Le dépôt** : conserve les données publiques de la candidature et les éléments nécessaires à la vérification de la régularité de la procédure.

## Prérequis

- Chloé a engagé la procédure de candidature décrite dans le scénario 02.
- Elle a accepté la Charte de la communauté et choisi un pseudonyme.
- Elle a déclaré son triplet identifiant lors de son inscription. Celui-ci est conservé temporairement sur son appareil et n’est pas publié en clair dans le dépôt.
- La candidature est enregistrée dans le dépôt avec l’état `applied`.
- Le dépôt contient les hashcodes des triplets identifiants des membres actuels et ceux des anciens membres dont la période de quarantaine n’est pas achevée.
- La durée de quarantaine est définie dans la Charte.
- La Charte définit les paramètres de la procédure de vérification robuste, notamment le nombre de vérificateurs et le délai qui leur est accordé.

## Déroulement

### 1. Contrôles automatisés préliminaires

L’application effectue les mêmes contrôles automatisés que dans le scénario 03a :

- vérification de la preuve ou de la forte présomption d’humanité, selon le mécanisme qui sera défini ;
- vérification de l’unicité du pseudonyme parmi les pseudonymes des membres existants.

Si l’un de ces contrôles échoue, la candidature est refusée. Elle n’est pas conservée dans le dépôt comme candidature active. Chloé peut présenter une nouvelle candidature après un délai d’attente de 10 secondes.

L’application enregistre le refus sur l’appareil de Chloé. La procédure étant ainsi conclue par un échec, le triplet identifiant est effacé de cet appareil.

### 2. Vérification de l’unicité du triplet identifiant

Si les contrôles préliminaires sont concluants, l’application calcule le hashcode du triplet identifiant déclaré par Chloé.

Elle compare ce hashcode à ceux enregistrés dans le dépôt pour :

- les membres actuels de la communauté ;
- les anciens membres dont la période de quarantaine définie par la Charte n’est pas achevée.

Si le hashcode existe déjà, la candidature est refusée. Elle n’est pas conservée dans le dépôt comme candidature active. Chloé peut présenter une nouvelle candidature après un délai d’attente de 10 secondes.

L’application enregistre le refus sur l’appareil de Chloé. La procédure étant ainsi conclue par un échec, le triplet identifiant est effacé de cet appareil.

La période de quarantaine permet ainsi d’empêcher qu’une personne ayant quitté la communauté puisse la rejoindre à nouveau avant l’expiration de la durée prévue par la Charte.

La détermination de la fin de cette période doit reposer sur une référence temporelle commune et vérifiable. Un serveur de temps central peut fournir cette référence. En l’absence d’un tel serveur, un mécanisme décentralisé doit permettre d’établir une échéance commune, par exemple au moyen d’une référence temporelle publique, d’une séquence d’événements horodatés et validés collectivement, ou d'une autre référence distribuée tenant compte des divergences possibles entre horloges locales. Les seules horloges des appareils des participants ne suffisent pas à garantir une échéance commune.

### 3. Tirage au sort des vérificateurs

Si les contrôles sont concluants, l’application tire au sort les vérificateurs parmi les membres de la communauté.

Les paramètres retenus provisoirement dans ce scénario sont :

- trois vérificateurs ;
- un délai de dix jours pour effectuer la vérification et déposer une attestation.

Ces paramètres sont fixés par la Charte et pourront donc être modifiés par une décision de la communauté.

Le tirage au sort doit être vérifiable et ne pas pouvoir être anticipé ou manipulé par un acteur. Il utilise à cette fin une graine publique imprévisible, par exemple une balise aléatoire publique ou un mécanisme d’engagements croisés entre plusieurs membres.

Si la communauté ne compte pas suffisamment de membres pour désigner le nombre requis de vérificateurs, le fondateur assure la vérification.

L’application enregistre le résultat du tirage et notifie les vérificateurs désignés. Cette notification leur est adressée lors de leur prochaine synchronisation avec le dépôt. Des rappels leur sont également adressés avant l’expiration du délai.

### 4. Passage à l’état `under_verification` et transmission du triplet identifiant

À la suite du tirage au sort, la candidature de Chloé passe de l’état `applied` à l’état `under_verification`.

L’application enregistre dans le dépôt le début de cette période de vérification. L’échéance est calculée à partir de cette date, en appliquant la durée prévue par la Charte.

L’application, depuis l’appareil de Chloé, génère ensuite automatiquement un message privé individuel à destination de chacun des vérificateurs désignés. Chaque message contient en clair le triplet identifiant que Chloé a déclaré lors de son inscription.

Cette transmission présente les caractéristiques suivantes :

- le message est envoyé depuis l’appareil de Chloé ;
- il est adressé séparément à chaque vérificateur ;
- son contenu est généré automatiquement par l’application à partir du triplet identifiant conservé sur l’appareil ;
- Chloé ne peut ni modifier le contenu du message ni substituer un autre triplet identifiant ;
- le triplet est transmis en clair dans le message privé, et non dans la notification de désignation ni dans le dépôt.

Les vérificateurs reçoivent donc chacun le triplet identifiant déclaré par Chloé, en plus de la notification leur indiquant qu’ils ont été désignés pour examiner sa candidature.

L’envoi de ces messages privés ne déclenche pas l’effacement du triplet identifiant. Celui-ci reste conservé localement sur l’appareil de Chloé pendant toute la procédure, jusqu’à ce que son issue soit enregistrée sur cet appareil.

À partir de ce moment, Chloé peut échanger des messages privés avec les vérificateurs, conformément au scénario 27. Les vérificateurs lui communiquent par ce canal leurs adresses électroniques afin qu’elle puisse leur transmettre séparément les documents officiels nécessaires à la vérification de son identité.

### 5. Vérification humaine de l’identité et des conditions d’admission

Les vérificateurs procèdent à la vérification de l’identité de Chloé et des conditions d’admission prévues par la Charte.

La vérification de l’identité repose sur la comparaison entre :

- le triplet identifiant reçu de manière automatique par message privé depuis l’appareil de Chloé ;
- les informations figurant sur les documents officiels d’identité transmis par Chloé.

Pour permettre cette vérification, Chloé envoie séparément à chaque vérificateur, par courrier électronique, une copie des documents officiels nécessaires. Elle masque les informations personnelles qui ne sont pas nécessaires à la vérification.

Le courrier électronique est le seul canal prévu pour la transmission de ces documents. Chloé les adresse directement à chaque vérificateur, sans les déposer dans le dépôt de la communauté.

Aucune visioconférence ni autre modalité de vérification de l’identité n’est prévue dans ce scénario.

Il n’est pas demandé aux vérificateurs de rechercher si Chloé dispose déjà d’un autre compte dans la communauté. Le contrôle automatisé du hashcode du triplet identifiant permet de vérifier ce point dans le cadre de la procédure ; une recherche humaine complémentaire serait pratiquement impossible.

Après examen des documents, chaque vérificateur détruit les copies reçues. Il dépose ensuite dans le dépôt une attestation signée indiquant son avis favorable ou défavorable. Cette attestation ne contient aucune information personnelle concernant Chloé ni aucun document justificatif.

### 6. Décision d’admission et conclusion de la procédure

À l’expiration du délai fixé par la Charte, l’application examine les attestations déposées.

L’admission est accordée si la majorité des vérificateurs qui se sont prononcés a rendu un avis favorable.

Si aucun vérificateur ne s’est prononcé dans le délai imparti, la candidature est refusée.

Les attestations signées permettent de vérifier les avis exprimés et de déterminer le résultat de la procédure.

Le vérificateur de la forge recalcule le tirage au sort et recompte les attestations afin de vérifier que la transition d’état proposée est conforme aux règles de la procédure. Cette vérification technique ne se substitue pas à l'examen humain de la candidature.

La transition d’état peut ensuite être autorisée par l’autorité de la communauté et intégrée au dépôt.

Si la majorité requise est favorable, la candidature passe de l’état `under_verification` à l’état `member`.

Le hashcode du triplet identifiant est alors conservé dans le dépôt, avec le pseudonyme et la clé publique de Chloé. Les documents officiels d’identité et les informations personnelles qu’ils contiennent ne sont pas conservés dans le dépôt.

Une fois l’admission enregistrée dans le dépôt et la mise à jour correspondante synchronisée avec l’application de Chloé, l’admission est enregistrée sur son appareil. L’application efface alors le triplet identifiant conservé localement.

Si la majorité requise n’est pas favorable, ou si aucun vérificateur ne s’est prononcé dans le délai imparti, la candidature est refusée. Elle n’est pas conservée dans le dépôt comme candidature active. Chloé peut présenter une nouvelle candidature après un délai d’attente de 10 secondes.

Le refus est enregistré sur l’appareil de Chloé. La procédure étant ainsi conclue par un échec, l’application efface également le triplet identifiant conservé localement.

Ainsi, le triplet identifiant est conservé sur l’appareil pendant toute la procédure, y compris après son envoi aux vérificateurs. Il n’est effacé qu’après l’enregistrement local de l’issue définitive de la procédure, qu’il s’agisse d’une admission ou d’un refus.

## Diagramme de déroulement

```mermaid
flowchart TD
    A["Candidature appliquée<br/>État : applied"] --> B["Contrôles automatisés<br/>Humanité et unicité du pseudonyme"]
    B --> C{"Contrôles concluants ?"}
    C -- Non --> R["Refus<br/>Candidature non conservée"]
    R --> R1["Refus enregistré<br/>sur l'appareil de Chloé"]
    R1 --> X["Effacement local<br/>du triplet identifiant"]
    R1 --> R2["Nouvelle candidature possible<br/>après 10 secondes"]

    C -- Oui --> D["Calcul du hashcode<br/>du triplet identifiant"]
    D --> E["Comparaison avec les hashcodes<br/>des membres et anciens membres<br/>en période de quarantaine"]
    E --> F{"Hashcode déjà présent ?"}
    F -- Oui --> R
    F -- Non --> G["Tirage au sort des vérificateurs<br/>et notification de désignation"]

    G --> H["Passage à l'état<br/>under_verification<br/>Enregistrement du début du délai"]
    H --> I["Depuis l'appareil de Chloé :<br/>envoi automatique d'un message privé<br/>individuel à chaque vérificateur<br/>Triplet en clair, contenu non modifiable"]

    I --> J["Conservation locale du triplet<br/>pendant toute la procédure"]
    J --> K["Échanges de messages privés<br/>Chloé ↔ vérificateurs<br/>Communication des adresses email"]
    K --> L["Chloé envoie séparément par email<br/>à chaque vérificateur les documents officiels<br/>avec masquage des informations inutiles"]

    L --> M["Vérification humaine<br/>Comparaison avec le triplet reçu<br/>et contrôle des conditions d'admission"]
    M --> N["Chaque vérificateur détruit<br/>les copies des documents reçus"]
    N --> O["Dépôt d'une attestation signée<br/>favorable ou défavorable<br/>sans information personnelle"]

    O --> P["À l'échéance : examen<br/>des attestations déposées"]
    P --> Q{"Majorité des avis exprimés<br/>favorable ?"}
    Q -- Oui --> S["Contrôle du tirage et du décompte<br/>par le vérificateur de la forge"]
    Q -- Non --> R

    P --> T{"Aucune attestation<br/>déposée dans le délai ?"}
    T -- Oui --> R
    T -- Non --> Q

    S --> U["Autorisation de la transition<br/>par l'autorité de la communauté"]
    U --> V["État : member<br/>Enregistrement du hashcode,<br/>du pseudonyme et de la clé publique"]
    V --> W["Admission synchronisée et enregistrée<br/>sur l'appareil de Chloé"]
    W --> X

    X["Effacement local<br/>du triplet identifiant"]
```

## Conclusion

Ce scénario permet l’admission d’un candidat en mode robuste en combinant des contrôles automatisés d’unicité et une vérification humaine par des membres tirés au sort.

Le triplet identifiant est transmis directement depuis l’appareil du candidat à chacun des vérificateurs, par message privé individuel généré automatiquement et dont le contenu ne peut pas être modifié par le candidat. Il reste conservé localement pendant toute la procédure. Les documents officiels sont transmis séparément par courrier électronique aux vérificateurs, qui les détruisent après examen. Seules les attestations signées, dépourvues d’informations personnelles, sont conservées dans le dépôt.

Le triplet identifiant est effacé de l’appareil lorsque l’issue définitive de la procédure — admission ou refus — y a été enregistrée.

L’application assure le déroulement technique de la procédure, tandis que la vérification de l’identité et des conditions d’admission demeure de la responsabilité des vérificateurs humains.

## Points restant à préciser

1. **Preuve ou présomption d’humanité** : le mécanisme précis du contrôle automatisé reste à définir.
2. **Référence temporelle commune** : le mécanisme technique permettant d’établir et de vérifier les échéances, notamment en l’absence de serveur de temps central, reste à spécifier.
3. **Paramètres de la procédure** : le nombre de vérificateurs et le délai de vérification indiqués ici (trois vérificateurs et dix jours) sont des valeurs provisoires à confirmer dans la Charte.
4. **Absence de vérificateurs disponibles** : le recours au fondateur est prévu lorsque la communauté ne compte pas suffisamment de membres, mais les modalités pratiques de cette situation restent à préciser.
