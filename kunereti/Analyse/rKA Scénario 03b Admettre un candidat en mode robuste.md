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
titre: rKA Scénario 03b : Admettre un candidat en mode robuste
type: document
themes:
  - genie-logiciel
  - scenarios
  - cryptographie
  - securite
  - gouvernance
  - retekun eagi
resume: Lorsqu'une communauté utilise le mode d'admission robuste, l'application effectue des contrôles préalables, puis des membres tirés au sort vérifient l'identité du candidat et son respect des conditions d'adhésion. Le scénario couvre aussi le cas où une personne retrouve son identité numérique après avoir perdu ses clés, ainsi que celui de la réplication d'une communauté existante.
schema_version: 1
langue: fr
metadata_verifiees: false
---

# Admettre un candidat en mode robuste

## Résumé

Dans une communauté ayant choisi le mode d'admission robuste, la candidature de Chloé déclenche une procédure comportant deux niveaux de vérification.

L'application effectue d'abord des contrôles automatiques : elle vérifie que Chloé est une personne réelle, puis que sa candidature satisfait l'une des deux conditions suivantes :

- **Proposition A — admission d'un nouveau membre :** le pseudonyme choisi n'est pas déjà utilisé par un membre et le hashcode du triplet identifiant fourni n'est pas présent parmi ceux des membres actuels ou des anciens membres encore soumis à la quarantaine ;
- **Proposition B — récupération ou réplication :** le pseudonyme et le hashcode du triplet identifiant fourni sont déjà présents dans le même enregistrement de la liste des membres. Ce cas concerne notamment la récupération de son identité après une perte de clés (scénario 04b) et la fondation d'une communauté à partir d'une communauté existante (scénario 01b).

Si l'une de ces propositions est satisfaite, des vérificateurs humains sont tirés au sort parmi les membres de la communauté. Ils vérifient, hors des dépôts, que le triplet identifiant déclaré correspond aux documents officiels de la personne et que celle-ci satisfait les conditions d'adhésion prévues par la Charte.

Les transmissions du triplet identifiant de Chloé aux vérificateurs et des adresses de courriel des vérificateurs à Chloé s'effectuent par messages privés, conformément au scénario 27b.

Chaque vérificateur dépose ensuite une attestation signée. Lorsque suffisamment d'attestations ont été réunies, la personne est admise. Les attestations sont enregistrées dans son compte sur le dépôt de communauté.

## Acteurs en jeu

- **Chloé** : candidate souhaitant rejoindre la communauté.
- **Application reteKuneAgi** : effectue les contrôles automatiques, sélectionne les vérificateurs et organise les échanges nécessaires à la vérification.
- **Vérificateurs humains** : membres tirés au sort pour vérifier l'identité de Chloé et son respect des conditions d'adhésion.
- **Vérificateur logiciel** : contrôle la conformité technique des écritures proposées au dépôt de communauté.
- **Autorité de la communauté** : intervient, le cas échéant, dans la validation des opérations de dépôt conformément aux règles de gouvernance.

## Prérequis

- La communauté a été fondée et dispose d'un dépôt de communauté fonctionnel.
- La Charte prévoit une admission en mode robuste.
- Chloé a présenté sa candidature selon la procédure du scénario 02.
- Chloé a renseigné son pseudonyme et son triplet identifiant lors de son inscription.

## Étapes du scénario

1. **Déclenchement de la procédure.** La candidature de Chloé, enregistrée dans le dépôt de communauté, déclenche la procédure d'admission robuste. Elle est initialement dans l'état `applied`.

2. **Vérification préalable de l'humanité.** L'application vérifie que Chloé est une personne réelle et non un robot, selon la même procédure que celle décrite dans le scénario 03a. Si ce contrôle échoue, la candidature est refusée et la procédure s'arrête.

3. **Contrôles automatiques relatifs au pseudonyme et au triplet identifiant.** L'application examine si l'une des deux propositions suivantes est satisfaite :

   - **Proposition A — nouveau membre :**
     - le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre ;
     - le hashcode du triplet identifiant fourni par Chloé n'est présent ni parmi les hashcodes des membres actuels, ni parmi ceux des personnes ayant quitté la communauté depuis une durée inférieure à la durée de quarantaine définie par la Charte.

   - **Proposition B — récupération d'une identité ou réplication d'une communauté :**
     - le pseudonyme de Chloé et le hashcode du triplet identifiant qu'elle a fourni sont tous deux présents dans le même enregistrement de la liste des membres.

   La proposition A correspond à l'admission ordinaire d'un nouveau membre. La proposition B correspond notamment à la récupération d'une identité après perte des clés (scénario 04b) ou à la réplication d'une communauté existante (scénario 01b).

   Si aucune des deux propositions n'est satisfaite, la candidature est refusée et la procédure s'arrête.

4. **Tirage au sort des vérificateurs.** Si la proposition A ou la proposition B est satisfaite, l'application tire au sort les vérificateurs parmi les membres de la communauté. Le nombre de vérificateurs et le délai dont ils disposent sont définis par la Charte ; leurs valeurs par défaut sont respectivement trois vérificateurs et dix jours.

5. **Transmission du triplet identifiant et des adresses de courriel.** Après le tirage au sort, le triplet identifiant de Chloé est transmis individuellement à chacun des vérificateurs, et chaque vérificateur communique à Chloé son adresse de courriel. Ces deux types de transmission s'effectuent par messages privés, selon la procédure décrite dans le scénario 27b : le message contenant le triplet identifiant est généré automatiquement par l'application de Chloé, tandis que chaque vérificateur adresse individuellement son adresse de courriel à Chloé.

6. **Transmission des justificatifs d'identité.** À partir des adresses de courriel reçues, Chloé transmet séparément à chaque vérificateur, par courrier électronique, une copie de ses documents officiels d'identité permettant de vérifier la correspondance avec le triplet identifiant déclaré. Elle masque les informations personnelles qui ne sont pas nécessaires à cette vérification.

7. **Vérification humaine.** Chaque vérificateur examine les justificatifs reçus et vérifie :
   - que Chloé est une personne réelle ;
   - que le triplet identifiant déclaré correspond à celui figurant sur ses documents officiels ;
   - qu'elle satisfait les conditions d'adhésion prévues par la Charte.

   Ces vérifications sont réalisées hors des dépôts. Les documents d'identité ne sont pas transmis au dépôt de communauté et ne sont pas conservés par les vérificateurs après leur examen.

8. **Dépôt des attestations.** Chaque vérificateur dépose dans le compte de Chloé une attestation signée indiquant le résultat de sa vérification. L'attestation ne contient aucune donnée personnelle ni copie de document d'identité. Le dépôt ne conserve que ces attestations comme trace de la vérification effectuée.

9. **Décision d'admission.** L'admission est décidée à partir des attestations réunies. Lorsque suffisamment d'attestations ont été déposées, Chloé devient membre de la communauté. Le nombre exact d'attestations nécessaires et les règles applicables lorsque le délai fixé par la Charte arrive à son terme doivent être précisés dans les règles de fonctionnement de la communauté.

10. **Contrôle de la transition d'état.** Le vérificateur logiciel contrôle que les écritures proposées au dépôt sont conformes aux règles techniques et aux transitions d'état autorisées. Il vérifie notamment la validité des signatures et la présence des attestations requises par la règle d'admission. Ce contrôle technique ne se substitue pas à la vérification humaine de l'identité et des conditions d'adhésion.

11. **Enregistrement de l'admission.** Lorsque les conditions d'admission sont réunies, le compte de Chloé est mis à jour dans le dépôt de communauté et son état devient `member`. Les attestations signées restent associées à son compte.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    actor Ch as Chloé
    participant A as Application reteKuneAgi
    participant D as Dépôt de communauté
    participant V as Vérificateurs humains
    participant S as Vérificateur logiciel

    Ch->>A: Présente sa candidature
    A->>D: Dépose la candidature (applied)
    A->>A: Vérifie que Chloé est une personne réelle

    alt Contrôle d'humanité échoué
        A-->>Ch: Refuse la candidature
    else Contrôle d'humanité réussi
        A->>D: Consulte les pseudonymes et hashcodes existants
        A->>A: Vérifie la proposition A ou la proposition B

        alt Aucune proposition satisfaite
            A-->>Ch: Refuse la candidature
        else Proposition A ou B satisfaite
            A->>A: Tire au sort les vérificateurs

            ref over Ch,V: Échanger le triplet identifiant et les adresses de courriel par messages privés — scénario 27b

            Ch->>V: Envoie les justificatifs par courrier électronique
            V->>V: Vérifie l'identité et les conditions d'adhésion
            V->>D: Dépose une attestation signée

            D->>S: Soumet les écritures au contrôle technique
            S->>S: Vérifie signatures et transition d'état

            alt Attestations suffisantes et contrôles conformes
                S-->>D: Confirme la conformité technique
                D->>D: Enregistre l'état member et les attestations
                D-->>Ch: Confirme l'admission
            else Conditions non réunies
                D-->>Ch: N'enregistre pas l'admission
            end
        end
    end
```

## Conclusion

L'admission robuste combine des contrôles automatiques et une vérification humaine. Les contrôles automatiques vérifient d'abord que le candidat est une personne réelle et que sa candidature correspond à l'une des deux situations prévues : l'admission d'un nouveau membre ou la reconnaissance d'une identité déjà enregistrée.

Les vérificateurs humains examinent ensuite les justificatifs d'identité et les conditions d'adhésion. Les échanges du triplet identifiant et des adresses de courriel entre Chloé et les vérificateurs s'effectuent par messages privés, conformément au scénario 27b. Les vérificateurs déposent ensuite des attestations signées, sans données personnelles, dans le compte de la personne concernée.

Cette procédure sert également de base à la récupération d'une identité numérique après perte des clés (scénario 04b). Dans ce cas, la correspondance entre le pseudonyme et le hashcode du triplet identifiant permet de retrouver l'enregistrement existant et de faire vérifier l'identité de son titulaire.

## Références

- [Présentation de reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/pr%C3%A9sentation_reteKuneAgi.md)
- [rKA Analyse](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/428988ae2dbd558f4513d05838727df945ba2e62/kunereti/Analyse/rKA%20Analyse.md)
- [rKA Glossaire métier](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/428988ae2dbd558f4513d05838727df945ba2e62/kunereti/Analyse/rKA%20Glossaire%20m%C3%A9tier.md)
- Scénario 02 : Rejoindre une communauté.
- Scénario 03a : Admettre un candidat en mode léger.
- Scénario 01b : Fonder une communauté à partir d'une communauté existante.
- Scénario 04b : Retrouver sa qualité de membre après la perte de ses clés lorsque l'admission est en mode robuste.
- Scénario 27b : Échanger des messages privés entre candidat et vérificateurs.
