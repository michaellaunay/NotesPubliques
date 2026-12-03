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
titre: rKA Scénario 01 : Fonder une communauté
type: document
themes:
  - genie-logiciel
  - scenarios
  - gouvernance
  - democratie
  - decentralisation
  - retekun eagi
resume: Scénario de fondation d'une communauté reteKuneAgi : création du dépôt de communauté, dépôt de la Charte fondatrice, génération des clés, publication sur deux forges, activation du vérificateur logiciel et création du QR code d'invitation.
schema_version: 1
langue: fr
metadata_verifiees: false
---

# Fonder une communauté

## Résumé

Driss décide de fonder la communauté de la Coopérative des Tilleuls afin que ses membres puissent élaborer et sélectionner démocratiquement les actions collectives de la coopérative.

Il utilise l'application reteKuneAgi pour créer le dépôt de communauté, y déposer la Charte fondatrice et les définitions des processus nécessaires à son fonctionnement. L'application génère la clé racine de la communauté ainsi que les clés personnelles de Driss, crée sa fiche de membre et l'inscrit comme première autorité de la communauté.

Driss publie ensuite le dépôt sur deux forges distinctes. Le vérificateur logiciel, hébergé hors du dépôt, est activé sur chacune d'elles afin de contrôler les écritures proposées au dépôt. L'application produit enfin le QR code qui permettra aux futurs candidats de rejoindre la communauté.

## Acteurs en jeu

- **Driss** : fondateur de la communauté et première autorité de celle-ci.
- **Application reteKuneAgi** (sur ordinateur ou en ligne de commande) : crée les fichiers et les clés, signe les documents, prépare la publication du dépôt et produit le QR code.
- **Vérificateur logiciel** : service hébergé hors des dépôts, chargé de refuser les écritures mal formées, mal signées ou contraires aux règles de transition définies.
- **Forges** : services distincts hébergeant les copies partagées du dépôt de communauté et sur lesquels le vérificateur logiciel est activé.

## Prérequis

- Driss dispose d'un ordinateur sur lequel l'application reteKuneAgi est installée.
- Il dispose de comptes lui permettant de publier des dépôts Git sur deux forges distinctes.
- La Coopérative des Tilleuls a défini sa Charte fondatrice : ses principes, ses conditions d'adhésion et les règles de fonctionnement de la communauté.
- Les paramètres quantitatifs nécessaires au fonctionnement des processus ont été arrêtés et figurent dans la Charte.
- Le vérificateur logiciel est disponible pour être activé sur les deux forges.

## Étapes du scénario

1. **Lancement de la création de la communauté.** Driss lance la fonction de création d'une communauté dans l'application reteKuneAgi. Il saisit le nom de la communauté (« Coopérative des Tilleuls »), sa langue principale et son identifiant court (`tilleuls`).

2. **Création des clés.** L'application génère :
   - la clé racine de la communauté, qui permettra de vérifier l'authenticité de sa notice et des autorités qui en découlent ;
   - les deux paires de clés personnelles de Driss : l'une pour signer les fichiers, l'autre pour recevoir les messages chiffrés.

   Les clés privées personnelles de Driss sont conservées dans le coffre sécurisé de son appareil.

   **Le lieu et le mode de conservation de la clé privée racine restent à définir.** Ils ne sont pas présupposés dans le présent scénario.

3. **Création du dépôt de communauté.** L'application crée le dépôt Git de la communauté, avec sa notice et les éléments nécessaires à son fonctionnement : la structure permettant de conserver les fiches de membres, les autorités, les groupes de travail, les scrutins, les soutiens, les messages privés et les processus, ainsi que les schémas et les éléments techniques nécessaires à leur vérification. Il n'est pas créé de dépôt d'idées dans reteKuneAgi.

4. **Dépôt de la Charte fondatrice.** Driss fournit à l'application le texte de la Charte fondatrice. L'application l'intègre dans la notice du dépôt. Les règles quantitatives arrêtées par la Coopérative des Tilleuls sont également renseignées dans les paramètres correspondants. Elles ne sont pas déduites automatiquement par l'application.

5. **Création de la fiche du fondateur.** L'application crée la fiche de membre de Driss. Elle y inscrit son pseudonyme et ses clés publiques. Elle lui attribue le rôle d'autorité de la communauté. Driss est ainsi le premier membre et la première autorité de la communauté.

6. **Signature de la notice.** L'application signe la notice du dépôt avec la clé privée racine de la communauté. Cette signature permet aux applications qui découvriront ultérieurement la communauté de vérifier l'authenticité de sa notice à partir de l'empreinte de la clé racine.

7. **Préparation de la publication.** L'application prépare le dépôt de communauté pour sa publication sur les deux forges distinctes choisies par Driss.

8. **Publication sur les forges.** Driss publie le dépôt sur les deux forges. L'application vérifie que les dépôts sont accessibles et que leur contenu est cohérent.

9. **Activation du vérificateur logiciel.** L'application active sur chacune des deux forges le vérificateur logiciel épinglé, hébergé hors des dépôts. Ce vérificateur examine les écritures proposées au dépôt et refuse celles qui sont mal formées, mal signées ou contraires aux règles de transition définies. Il ne constitue pas une autorité de décision de la communauté : il effectue des contrôles techniques et de conformité aux règles formalisées.

10. **Production du QR code.** L'application produit le QR code de la communauté. Celui-ci contient l'adresse du dépôt de communauté et l'empreinte de sa clé racine. Driss peut alors l'enregistrer, l'imprimer et le diffuser afin que de nouvelles personnes puissent rejoindre la communauté.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    actor D as Driss
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant F as Forges
    participant V as Vérificateur logiciel

    D->>A: Lance la création d'une communauté
    D->>A: Saisit le nom, la langue et l'identifiant court
    A->>A: Génère la clé racine et les clés personnelles de Driss
    A->>C: Crée le dépôt et sa structure
    D->>A: Fournit la Charte fondatrice
    D->>A: Renseigne les paramètres quantitatifs
    A->>C: Dépose la Charte et les définitions des processus
    A->>C: Crée la fiche de membre de Driss
    A->>C: Attribue à Driss le rôle de première autorité
    A->>C: Signe la notice avec la clé privée racine
    D->>F: Publie le dépôt sur deux forges distinctes
    A->>F: Vérifie l'accessibilité et la cohérence des dépôts
    A->>V: Active le vérificateur sur chaque forge
    Note over V,F: Le vérificateur est hébergé hors des dépôts
    V->>F: Contrôle les écritures proposées au dépôt
    A->>D: Produit le QR code (adresse du dépôt et empreinte de la clé racine)
    D->>D: Enregistre et diffuse le QR code
```

## Conclusion

La communauté de la Coopérative des Tilleuls est créée. Son dépôt contient la Charte fondatrice, les éléments nécessaires à son fonctionnement et la fiche de son premier membre, Driss, qui en est également la première autorité.

Le dépôt est publié sur deux forges distinctes. Le vérificateur logiciel, hébergé hors des dépôts, est activé sur chacune d'elles afin de contrôler les écritures proposées. L'authenticité de la notice peut être vérifiée grâce à la clé racine. Le QR code permet désormais à de nouvelles personnes de découvrir la communauté et de présenter leur candidature pour la rejoindre.

La fondation ne préjuge pas de l'admission des futurs candidats : celle-ci relève des procédures décrites dans les scénarios suivants.

La conservation de la clé privée racine reste un point de conception à trancher.

## Références

- [Présentation de reteKuneAgi](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/pr%C3%A9sentation_reteKuneAgi.md)
- [rKA Analyse](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c5c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Analyse.md)
- [rKA Glossaire métier](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/880ef089b4a88b72b5c9c13dbbf431aec146b07e/kunereti/Analyse/rKA%20Glossaire%20m%C3%A9tier.md)
- [KR Scénario 01 : Fonder une communauté](https://github.com/SergioArbarviro/NotesPubliques-amendedSergio/blob/500af10fff4af05cae5e1f7befa0ac38297390e6/kunereti/Analyse/KR%20Sc%C3%A9nario%2001%20Fonder%20une%20communaut%C3%A9.md)
