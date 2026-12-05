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
titre: rKA Scénario 01b : Fonder une communauté à partir d’une communauté existante
type: document
themes:
  - genie-logiciel
  - scenarios
  - gouvernance
  - decentralisation
  - cryptographie
  - retekun eagi
resume: Driss fonde une nouvelle communauté en dupliquant le dépôt d'une communauté existante. Il adapte la Charte, les paramètres, la liste des membres et les références aux groupes de travail, puis crée une nouvelle identité cryptographique pour la communauté et publie son dépôt sur deux forges. Le traitement des membres existants dépend du mode d'admission de la communauté d'origine : en mode robuste, leurs identités peuvent être vérifiées à partir des enregistrements conservés ; en mode léger, aucune continuité d'identité ne peut être garantie.
schema_version: 1
langue: fr
metadata_verifiees: false
---

# Fonder une communauté à partir d’une communauté existante

## Résumé

Driss souhaite fonder une nouvelle communauté à partir de la communauté de la Coopérative des Tilleuls. Plutôt que de créer un dépôt de communauté entièrement nouveau, il en réalise une copie, qu'il adapte pour constituer une communauté distincte.

Il peut notamment modifier la Charte, les paramètres de fonctionnement, la liste des membres et les références aux groupes de travail. Il peut, par exemple, modifier le périmètre et les règles de fonctionnement de la communauté ou choisir un mode d'admission différent.

Le traitement des membres de la communauté d'origine dépend du mode d'admission qui y était utilisé :

- **Si la communauté d'origine fonctionnait en mode robuste**, les enregistrements des membres peuvent être conservés. Les personnes qui souhaitent rejoindre la nouvelle communauté suivent la procédure des scénarios 02 et 03b. La proposition B du scénario 03b permet de vérifier que le pseudonyme et le hashcode du triplet identifiant fournis correspondent au même enregistrement.
- **Si la communauté d'origine fonctionnait en mode léger**, aucune preuve ne permet d'établir qu'une personne revendiquant un pseudonyme est bien celle qui l'utilisait dans la communauté d'origine. Si Driss souhaite permettre aux anciens membres de réutiliser leurs pseudonymes, il supprime toute la liste des membres de la copie du dépôt. Tous les candidats doivent alors suivre la procédure complète des scénarios 02 et 03b. Cette procédure garantit l'unicité des membres dans la nouvelle communauté, mais pas la reprise des pseudonymes par leurs détenteurs initiaux. Des usurpations sont donc possibles et inévitables.

La nouvelle communauté dispose de sa propre clé racine, de son propre dépôt et de ses propres forges d'hébergement. Driss publie le dépôt sur deux forges distinctes et obtient un nouveau QR code permettant de rejoindre cette communauté.

La nouvelle communauté ne peut pas modifier les contenus des groupes de travail de la communauté d'origine. En revanche, l'un de ses membres peut dupliquer le dépôt d'un groupe de travail de la communauté d'origine pour constituer un nouveau groupe dans la nouvelle communauté, selon le scénario 22.

## Acteurs en jeu

- **Driss** : fondateur de la nouvelle communauté.
- **Application reteKuneAgi** : duplique le dépôt existant, permet de le modifier, crée la nouvelle identité cryptographique de la communauté et prépare sa publication.
- **Communauté d'origine — Coopérative des Tilleuls** : communauté dont le dépôt sert de point de départ à la nouvelle communauté.
- **Forges** : deux services distincts hébergeant le nouveau dépôt de communauté.
- **Vérificateur logiciel** : contrôle les écritures proposées au nouveau dépôt sur chacune des forges.
- **Membres de la communauté d'origine** : peuvent, s'ils le souhaitent et selon les règles de la nouvelle communauté, présenter une candidature pour la rejoindre.

## Prérequis

- Une communauté existante dispose d'un dépôt de communauté accessible.
- Driss dispose de l'application reteKuneAgi et peut accéder au dépôt de la communauté d'origine.
- Driss a défini les grandes orientations de la nouvelle communauté et les modifications qu'il souhaite apporter à la Charte et à ses règles de fonctionnement.
- Driss dispose de comptes sur deux forges distinctes pour héberger le nouveau dépôt.
- Le mode d'admission utilisé par la communauté d'origine est connu, car il détermine le traitement des enregistrements de ses membres.

## Étapes du scénario

1. **Choix de la communauté d'origine.** Driss choisit la communauté de la Coopérative des Tilleuls comme point de départ de sa nouvelle communauté. Il indique à l'application reteKuneAgi qu'il souhaite fonder une communauté à partir d'un dépôt existant.

2. **Duplication du dépôt de communauté.** L'application récupère le dépôt de la Coopérative des Tilleuls et en crée une copie destinée à devenir le dépôt de la nouvelle communauté. Cette copie reprend les fichiers et les éléments présents dans le dépôt d'origine, notamment la Charte, les paramètres, la liste des membres, les références aux groupes de travail et les autres données de la communauté.

   Le dépôt de la communauté d'origine n'est pas modifié par cette opération.

3. **Personnalisation de la nouvelle communauté.** Driss modifie les éléments du dépôt copié pour les adapter au projet de la nouvelle communauté. Il peut notamment :
   - choisir un nouveau nom, une langue principale et un identifiant court ;
   - modifier la Charte, notamment les principes de la communauté, ses conditions d'adhésion et son périmètre d'action ;
   - modifier les modèles de documents et la liste des étiquettes ;
   - modifier les paramètres quantitatifs et les règles de fonctionnement ;
   - choisir le mode d'admission, léger ou robuste ;
   - activer ou non l'Annuaire Distribué ;
   - adapter la liste des membres selon les règles des étapes suivantes ;
   - modifier la liste des groupes de travail et les références aux dépôts correspondants ;
   - adapter les autres éléments du dépôt à l'organisation souhaitée.

4. **Traitement des membres lorsque la communauté d'origine fonctionnait en mode robuste.**

   Si la communauté d'origine utilisait le mode d'admission robuste, les enregistrements des membres peuvent être conservés dans le dépôt copié. Ils comprennent notamment les pseudonymes, les clés publiques, les hashcodes des triplets identifiants et les attestations signées des vérificateurs.

   Les personnes qui souhaitent rejoindre la nouvelle communauté suivent la procédure des scénarios 02 et 03b. Lorsque le pseudonyme et le hashcode du triplet identifiant fourni figurent déjà dans le même enregistrement de la liste des membres, la proposition B du scénario 03b s'applique. Les vérificateurs humains vérifient alors l'identité de la personne et son respect des conditions d'adhésion de la nouvelle communauté.

   La conservation de ces enregistrements permet donc de vérifier la continuité de l'identité des membres entre les deux communautés, sous réserve que les contrôles prévus par le scénario 03b aboutissent favorablement.

5. **Traitement des membres lorsque la communauté d'origine fonctionnait en mode léger.**

   Si la communauté d'origine utilisait le mode d'admission léger, les pseudonymes enregistrés ne constituent pas une preuve de l'identité des personnes qui les utilisaient. Il est donc impossible de vérifier qu'une personne qui revendique un pseudonyme dans la nouvelle communauté est bien celle qui le détenait dans la communauté d'origine.

   Si Driss souhaite laisser aux anciens membres la possibilité de réutiliser leurs pseudonymes, il supprime **la totalité de la liste des membres** du dépôt copié. Le dépôt de la communauté d'origine conserve naturellement sa propre liste des membres : seule la copie destinée à la nouvelle communauté est modifiée.

   Tous les candidats, qu'ils aient été membres de la communauté d'origine ou non, doivent alors suivre la procédure complète des scénarios 02 et 03b. La proposition A du scénario 03b s'applique : le pseudonyme doit être disponible et le hashcode du triplet identifiant ne doit pas déjà être présent parmi les membres actuels ou les anciens membres encore soumis à la quarantaine.

   Cette procédure garantit l'unicité des membres dans la nouvelle communauté. En revanche, elle ne garantit pas que la personne qui reprend un pseudonyme soit son détenteur initial dans la communauté d'origine. Une personne peut donc usurper le pseudonyme d'un ancien membre. Cette usurpation ne peut pas être détectée ni empêchée par le logiciel.

6. **Prise en compte des groupes de travail de la communauté d'origine.** Les dépôts des groupes de travail de la communauté d'origine ne deviennent pas des dépôts modifiables par la nouvelle communauté. Les références à ces groupes peuvent être conservées dans le dépôt de la nouvelle communauté, mais celle-ci ne peut pas modifier leur contenu.

   Si un membre de la nouvelle communauté souhaite reprendre le travail réalisé dans l'un de ces groupes, il peut en dupliquer le dépôt et constituer un nouveau groupe de travail rattaché à la nouvelle communauté. Cette opération suit le scénario 22, « Dupliquer une proposition ».

7. **Création de la nouvelle identité cryptographique.** L'application génère une nouvelle clé racine pour la communauté. Cette clé est indépendante de celle de la communauté d'origine. L'application adapte la notice du dépôt pour qu'elle identifie la nouvelle communauté et soit signée avec la nouvelle clé privée racine.

   La clé racine de la communauté d'origine ne peut pas servir à authentifier la nouvelle communauté.

8. **Préparation du dépôt de la nouvelle communauté.** L'application vérifie que le dépôt contient les éléments nécessaires à son fonctionnement, notamment la notice, la Charte, les listes et les structures adaptées à la nouvelle communauté, ainsi que les éléments techniques nécessaires aux contrôles du vérificateur logiciel.

9. **Publication sur deux forges.** Driss publie le nouveau dépôt de communauté sur deux forges distinctes. L'application y active le vérificateur logiciel, hébergé hors des dépôts, conformément à la procédure décrite dans le scénario 01a.

10. **Création du QR code.** L'application génère le QR code de la nouvelle communauté. Celui-ci contient l'adresse de son dépôt et l'empreinte de sa nouvelle clé racine. Il est donc distinct du QR code de la communauté d'origine.

11. **Diffusion de l'invitation.** Driss diffuse le QR code afin que les personnes intéressées puissent rejoindre la nouvelle communauté selon la procédure du scénario 02.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    actor D as Driss
    participant A as Application reteKuneAgi
    participant O as Dépôt de la communauté d'origine
    participant N as Dépôt de la nouvelle communauté
    participant F as Deux forges
    participant V as Vérificateurs logiciels

    D->>A: Choisit la communauté d'origine
    A->>O: Récupère le dépôt de communauté
    A->>N: Duplique le dépôt

    D->>A: Demande la personnalisation de la nouvelle communauté
    A->>N: Modifie la notice, la Charte et les paramètres
    A->>N: Adapte les références aux groupes de travail

    alt Communauté d'origine en mode robuste
        Note over A,N: Conserve les enregistrements des membres
        Note over D,N: Les candidats suivent les scénarios 02 et 03b
        Note over A,N: La proposition B du scénario 03b permet de vérifier les identités déjà enregistrées
    else Communauté d'origine en mode léger
        D->>A: Choisit de permettre la réutilisation des pseudonymes
        A->>N: Supprime toute la liste des membres de la copie
        Note over D,N: Tous les candidats suivent les scénarios 02 et 03b
        Note over D,N: L'unicité est assurée, mais pas la continuité des pseudonymes
        Note over D,N: Des usurpations de pseudonymes sont possibles et inévitables
    end

    opt Reprise du travail d'un groupe d'origine
        Note over D,O: Le dépôt du groupe d'origine reste indépendant et non modifiable
        Note over D,N: Un membre peut le dupliquer selon le scénario 22
    end

    A->>A: Génère une nouvelle clé racine
    A->>N: Signe la notice avec la nouvelle clé racine
    A->>N: Vérifie la structure et les éléments du dépôt

    D->>F: Publie le nouveau dépôt sur deux forges
    A->>F: Active le vérificateur logiciel sur chaque forge
    F->>V: Permet les contrôles du nouveau dépôt

    A->>D: Génère le QR code (adresse et empreinte de la nouvelle clé racine)
    D->>D: Diffuse le QR code
```

## Conclusion

Driss fonde une nouvelle communauté en dupliquant le dépôt de la Coopérative des Tilleuls, puis en adaptant son contenu à son nouveau projet. La nouvelle communauté possède sa propre Charte, ses propres paramètres de fonctionnement, son propre dépôt et sa propre clé racine. Elle est indépendante de la communauté d'origine.

La possibilité de conserver l'identité des anciens membres dépend du mode d'admission de la communauté d'origine :

- Si celle-ci fonctionnait en mode robuste, les enregistrements des membres peuvent être conservés et la proposition B du scénario 03b permet de vérifier la correspondance entre pseudonyme et hashcode du triplet identifiant.
- Si elle fonctionnait en mode léger et que Driss souhaite permettre la réutilisation des pseudonymes, il supprime toute la liste des membres de la copie. Tous les candidats suivent alors la procédure complète des scénarios 02 et 03b. L'unicité des membres est garantie dans la nouvelle communauté, mais pas la continuité des pseudonymes : des usurpations sont possibles et inévitables.

Les groupes de travail de la communauté d'origine restent indépendants : la nouvelle communauté ne peut pas modifier leurs contenus. Un membre peut toutefois reprendre un travail existant en dupliquant le dépôt du groupe concerné, selon le scénario 22.

La publication du nouveau dépôt sur deux forges et la création d'un nouveau QR code permettent ensuite aux personnes intéressées de rejoindre la nouvelle communauté.

## Références

- Présentation de reteKuneAgi.
- rKA Analyse.
- rKA Glossaire métier.
- Scénario KuneReti 01 : Fonder une communauté.
- Scénario 01a : Fonder une communauté à partir de rien.
- Scénario 02 : Rejoindre une communauté.
- Scénario 03b : Admettre un candidat en mode robuste.
- Scénario 22 : Dupliquer une proposition.
