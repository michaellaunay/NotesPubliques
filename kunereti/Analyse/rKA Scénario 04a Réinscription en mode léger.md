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
titre: rKA Scénario 04a : Retrouver sa qualité de membre après la perte de ses clés lorsque l’admission est en mode léger
type: document
themes:
  - genie-logiciel
  - scenarios
  - cryptographie
  - securite
  - gouvernance
  - retekun eagi
resume: Après avoir perdu ses clés et sa phrase de secours, Bob peut retrouver sa qualité de membre en présentant une nouvelle candidature sous un pseudonyme différent. Il perd définitivement le lien avec son ancienne identité numérique et son historique. Si l'Annuaire Distribué est actif, son insertion suit la procédure ordinaire d'une nouvelle admission.
schema_version: 1
langue: fr
metadata_verifiees: false
---

# Retrouver sa qualité de membre après la perte de ses clés lorsque l’admission est en mode léger

## Résumé

Bob a perdu son téléphone et n'a pas conservé sa phrase de secours. Il ne dispose donc plus de ses clés privées et ne peut plus accéder à son identité numérique dans la communauté.

En mode d'admission léger, il n'existe pas de procédure permettant de récupérer son ancienne identité numérique. Le pseudonyme étant public, il ne permet pas de prouver que la personne qui demande la récupération est bien son détenteur légitime.

Bob peut néanmoins retrouver immédiatement sa qualité de membre en présentant une nouvelle candidature, à condition de choisir un pseudonyme différent de son ancien pseudonyme. Il suit pour cela les procédures ordinaires d'inscription et d'admission.

Sa nouvelle fiche de membre est indépendante de l'ancienne. Il ne retrouve ni son ancien historique ni les messages qui lui étaient destinés et qui étaient chiffrés avec ses anciennes clés.

Si l'Annuaire Distribué est actif dans la communauté, Bob y est inséré comme tout nouveau membre, selon le scénario 03c.

## Acteurs en jeu

- **Bob** : membre ayant perdu ses clés et souhaitant retrouver la possibilité de participer à la communauté.
- **Application reteKuneAgi** : permet à Bob de présenter une nouvelle candidature.
- **Vérificateur logiciel** : intervient dans les contrôles techniques de la candidature, conformément au scénario 03a.
- **Membres de la communauté** : interviennent, le cas échéant, dans la procédure d'insertion de Bob dans l'Annuaire Distribué, conformément au scénario 03c.

## Prérequis

- Bob est ou a été membre de la communauté.
- Il a perdu son appareil et ne dispose plus de sa phrase de secours.
- Il ne peut donc plus utiliser ses anciennes clés privées.
- Il connaît l'adresse du dépôt de la communauté ou possède encore son QR code.
- La Charte de la communauté prévoit une admission en mode léger.

## Étapes du scénario

1. **Constat de la perte des clés.** Bob constate qu'il ne dispose plus de son appareil et qu'il n'a pas conservé sa phrase de secours. Il ne peut donc pas restaurer ses anciennes clés privées ni signer des opérations avec son ancienne identité numérique.

2. **Constat de l'impossibilité de récupérer l'ancienne identité.** Bob comprend qu'il ne peut pas récupérer son ancienne identité numérique. Le pseudonyme étant public, il ne constitue pas une preuve suffisante pour établir qu'il est bien le détenteur de l'ancien compte. Aucune procédure de récupération de cette identité n'est donc proposée.

3. **Accès au dépôt de la communauté.** Bob utilise l'application reteKuneAgi pour retrouver la communauté, au moyen de son QR code ou de l'adresse du dépôt. L'application vérifie l'authenticité de la notice conformément au scénario 02. En cas d'échec de cette vérification, le processus s'arrête.

4. **Nouvelle candidature.** Bob décide de présenter une nouvelle candidature. Il choisit un pseudonyme différent de celui qu'il utilisait auparavant. Il suit ensuite la procédure d'inscription décrite dans le scénario 02, qui aboutit à la création d'une nouvelle candidature et de nouvelles clés.

5. **Admission.** La nouvelle candidature de Bob est traitée selon la procédure d'admission légère du scénario 03a. Les contrôles et les éventuels refus sont ceux définis dans ce scénario.

6. **Insertion dans l'Annuaire Distribué, si celui-ci est actif.** Une fois admis, Bob est inséré dans l'Annuaire Distribué selon la procédure ordinaire prévue pour un nouveau membre dans le scénario 03c. Il reçoit de nouvelles relations avec des membres amont et aval. Les relations associées à son ancienne identité ne sont pas reprises.

7. **Indépendance des deux identités numériques.** La nouvelle fiche de membre de Bob n'est pas rattachée à son ancienne fiche. Aucun élément de l'ancien compte n'est transféré vers le nouveau. L'historique de l'ancienne identité numérique reste associé à l'ancien pseudonyme. Bob ne peut notamment pas retrouver les anciens messages qui lui étaient destinés et qui étaient chiffrés avec ses anciennes clés.

## Diagramme de séquence Mermaid

```mermaid id="urfukf"
sequenceDiagram
    actor B as Bob
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté

    B->>A: Signale la perte de ses clés
    A-->>B: Indique qu'une récupération de l'ancienne identité est impossible
    B->>A: Demande à présenter une nouvelle candidature

    A->>C: Accède à la communauté et vérifie sa notice
    alt Notice non authentifiée
        A-->>B: Signale l'échec et arrête le processus
    else Notice authentifiée
        Note over B,A: Bob choisit un pseudonyme différent de l'ancien
        ref over B,A: Présenter une candidature — scénario 02
        ref over A,C: Admettre un candidat en mode léger — scénario 03a
        A-->>B: Confirme l'admission sous la nouvelle identité

        opt Annuaire Distribué actif
            ref over A,C: Insérer un nouveau membre dans l'Annuaire Distribué — scénario 03c
        end
    end

    Note over B,C: La nouvelle fiche est indépendante de l'ancienne
    Note over B,C: L'ancien historique reste associé à l'ancien pseudonyme
```

## Conclusion

Bob retrouve sa qualité de membre en présentant une nouvelle candidature sous un pseudonyme différent. En mode d'admission léger, il peut le faire immédiatement, en suivant les procédures ordinaires d'inscription et d'admission.

Si l'Annuaire Distribué est actif, son insertion suit également la procédure ordinaire applicable à tout nouveau membre.

Bob ne récupère toutefois pas son ancienne identité numérique : son ancien historique reste associé à son ancien pseudonyme et n'est pas transféré à sa nouvelle fiche.

## Références

- [Présentation de reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/pr%C3%A9sentation_reteKuneAgi.md)
- [rKA Analyse](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/ee9a80a0363fc1e1a3eb643e146f5707529d20db/kunereti/Analyse/rKA%20Analyse.md)
- [rKA Glossaire métier](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/ee9a80a0363fc1e1a3eb643e146f5707529d20db/kunereti/Analyse/rKA%20Glossaire%20m%C3%A9tier.md)
- Scénario 02 : Rejoindre une communauté.
- Scénario 03a : Admettre un candidat en mode léger.
- Scénario 03c : Admettre un candidat lorsque l'Annuaire Distribué est actif.
