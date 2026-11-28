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
titre: 'rKA Scénario 3a : Admettre un candidat en mode léger'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- admission
- democratie
- decentralisation
- retekunereti
resume: 'Scénario d’admission légère d’un candidat : vérification automatisée de son humanité et de l’unicité de son pseudonyme, puis passage à l’état de membre.'
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 3a : Admettre un candidat en mode léger

## Résumé

La candidature de Chloé déclenche le processus d'admission léger. L'application vérifie automatiquement que :

1. Chloé est une personne réelle, au moyen d'une preuve ou d'une forte présomption d'humanité ;
2. le pseudonyme qu'elle a choisi n'est pas déjà utilisé par un membre de la communauté.

Si ces deux conditions sont satisfaites, Chloé devient membre. Elle peut alors participer à la vie de la communauté.

Ce mode d'admission ne garantit pas qu'une même personne ne possède pas plusieurs comptes sous des pseudonymes différents. Cette limitation est acceptée en contrepartie de la simplicité et de la fluidité de l'admission.

## Acteurs en jeu

- **Chloé** : la candidate.
- **Application reteKuneAgi** : effectue les vérifications et gère la transition vers l'état de membre.
- **Dépôt de communauté** : porte la fiche de Chloé et la liste des membres.

## Prérequis

- Chloé a rejoint la communauté et sa fiche est à l'état `applied` (scénario 2).
- La communauté a choisi le mode d'admission léger dans sa Charte.
- L'application dispose d'un mécanisme permettant de vérifier qu'un candidat est une personne réelle, sans exiger la communication de son identité civile.
- La liste des pseudonymes des membres existants est disponible dans le dépôt de communauté.

## Étapes du scénario

1. L'application prend connaissance de la candidature de Chloé et de son pseudonyme.

2. L'application vérifie que le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre de la communauté. Si ce pseudonyme est déjà utilisé, Chloé est invitée à en choisir un autre.

   La comparaison porte uniquement sur les pseudonymes des membres existants. Il n'est pas prévu de mécanisme particulier pour gérer d'éventuelles candidatures simultanées utilisant le même pseudonyme, cette situation étant considérée comme extrêmement improbable.

3. L'application vérifie que Chloé est une personne réelle, au moyen d'une preuve ou d'une forte présomption d'humanité. Le mécanisme utilisé pour cette vérification sera défini ultérieurement. Cette vérification ne nécessite ni la communication ni la conservation de son identité civile.

4. Si les deux vérifications sont positives, la fiche de Chloé passe de l'état `applied` à l'état `member`. La transition est signée et enregistrée dans le dépôt de communauté.

5. Chloé est informée de son admission. Elle reçoit les droits attachés à la qualité de membre : elle peut désormais consulter les contenus réservés aux membres, contribuer, discuter, participer aux Groupes de Travail et prendre part aux scrutins de la communauté.

6. Si l'une des vérifications échoue, l'admission n'a pas lieu. La candidature refusée n'est pas conservée dans le dépôt. Chloé en est informée et peut présenter une nouvelle candidature, éventuellement après un délai d'attente de 10 secondes destiné à limiter les sollicitations automatisées abusives.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté

    A->>C: Consulte la candidature de Chloé (applied)
    A->>C: Consulte les pseudonymes des membres existants
    A->>A: Vérifie l'unicité du pseudonyme
    A->>A: Vérifie la preuve ou présomption d'humanité

    alt Les deux vérifications sont positives
        A->>C: Enregistre la transition applied → member
        A->>C: Signe et publie la fiche de membre
        A-->>Ch: Notifie son admission
        Note over Ch,C: Chloé peut désormais participer à la communauté
    else Au moins une vérification échoue
        A-->>Ch: Informe Chloé de l'échec de l'admission
        Note over A,C: La candidature refusée n'est pas conservée
        Note over Ch,A: Nouvelle candidature possible, éventuellement après 10 secondes
    end
```

Ce scénario décrit une admission fluide, sans intervention humaine autre que celle du candidat. Il ne garantit pas le principe « une personne = une voix », puisqu'une même personne pourrait éventuellement créer plusieurs comptes en utilisant des pseudonymes différents. Cette garantie est précisément l'objet du mode d'admission robuste (scénario 3b).

**Cas d'utilisation :** « Faire vivre la communauté ».  
**Retour à l'analyse :** [[rKA Analyse]].
