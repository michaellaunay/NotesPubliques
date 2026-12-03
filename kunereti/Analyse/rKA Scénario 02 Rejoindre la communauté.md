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
titre: "rKA Scénario 02 : Rejoindre une communauté"
type: document
themes:
  - genie-logiciel
  - scenarios
  - democratie
  - decentralisation
  - cryptographie
  - retekunereti
resume: "Chloé rejoint une communauté en scannant son QR code, vérifie l'authenticité du dépôt, prend connaissance de la Charte, crée ses clés et dépose sa candidature selon le mode d'admission prévu."
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 02 : Rejoindre une communauté

## Résumé

Chloé souhaite rejoindre la Coopérative des Tilleuls. Elle a reçu le QR code de la communauté et le scanne avec l'application mobile reteKuneAgi.

L'application récupère les informations publiques du dépôt de communauté et vérifie que la notice est bien signée par la clé racine dont l'empreinte figure dans le QR code. Si cette vérification échoue, elle interrompt le processus.

Chloé prend connaissance de la Charte et indique qu'elle l'accepte. Elle choisit un pseudonyme et renseigne ses langues de communication. Selon le mode d'admission prévu par la Charte, elle fournit également son triplet identifiant lorsque l'admission est robuste. Dans ce cas, le triplet est saisi dans l'application mobile et conservé temporairement sur l'appareil jusqu'à son utilisation dans le scénario 3b.

L'application crée les deux paires de clés de Chloé, les conserve dans le coffre sécurisé de son appareil et lui fait noter une phrase de secours. Elle crée ensuite sa fiche de membre, à l'état `applied`, la signe et propose son intégration au dépôt de communauté.

La candidature déclenche le processus d'admission décrit dans le scénario 3a (mode léger) ou 3b (mode robuste). Tant que ce processus n'est pas achevé, Chloé reste candidate : elle ne peut accéder à aucun contenu non public de la communauté et ne peut pas contribuer.

## Acteurs en jeu

- **Chloé** : personne souhaitant rejoindre la communauté.
- **Application reteKuneAgi** : application mobile qui accompagne Chloé, vérifie l'authenticité du dépôt, crée ses clés et prépare sa candidature. Elle masque les opérations techniques de gestion des dépôts et des clés.
- **Dépôt de communauté** : dépôt contenant notamment la Charte, les clés racines et les fiches des membres.
- **Vérificateur logiciel** : programme qui contrôle la conformité technique des fichiers et des transitions d'état proposés au dépôt.
- **Forge** : service externe hébergeant une copie du dépôt de communauté.

## Prérequis

- Chloé dispose d'un téléphone sur lequel l'application reteKuneAgi est installée.
- Elle a obtenu le QR code de la communauté, par exemple auprès d'un membre, sur une affiche ou dans un message.
- Le QR code contient l'adresse du dépôt de communauté et l'empreinte de sa clé racine.
- La communauté accepte les nouvelles candidatures, conformément à sa Charte.
- La Charte définit le mode d'admission applicable : léger ou robuste.

## Déroulement du scénario

### 1. Démarrer le processus de rattachement à une communauté

Chloé ouvre l'application reteKuneAgi et choisit la fonction « Rejoindre une communauté ».

L'application lui demande de scanner le QR code de la communauté qu'elle souhaite rejoindre.

### 2. Scanner le QR code et vérifier l'authenticité du dépôt

Chloé scanne le QR code.

L'application en extrait :

- l'adresse du dépôt de communauté ;
- l'empreinte de la clé racine de la communauté.

Elle récupère les informations nécessaires auprès du dépôt et vérifie la signature de sa notice à l'aide de la clé dont l'empreinte figure dans le QR code.

Deux situations sont possibles :

- **La vérification réussit** : l'application confirme que le dépôt correspond bien à la clé racine annoncée dans le QR code et poursuit le processus.
- **La vérification échoue** : l'application interrompt le processus et informe Chloé que l'authenticité du dépôt ne peut pas être établie. Elle ne lui propose pas de déposer une candidature sur la base de ces informations.

### 3. Prendre connaissance de la Charte

L'application présente à Chloé la Charte de la communauté, ainsi que les informations publiques nécessaires pour comprendre son fonctionnement.

Chloé peut notamment prendre connaissance :

- des principes et des objectifs de la communauté ;
- des conditions d'admission ;
- du mode d'admission applicable ;
- des principales règles de fonctionnement de la communauté.

Chloé indique à l'application qu'elle accepte la Charte et souhaite poursuivre sa candidature.

Cette déclaration ne constitue pas une vérification automatique de sa conformité aux conditions d'admission. L'application ne dispose pas des informations nécessaires pour porter un tel jugement. En mode robuste, cette vérification relève des membres vérificateurs, conformément au scénario 3b.

### 4. Renseigner les informations nécessaires à la candidature

L'application demande à Chloé de choisir un pseudonyme.

Elle lui demande également de renseigner ses langues de communication, afin que les autres membres puissent tenir compte de ses préférences linguistiques dans leurs échanges avec elle.

Les informations supplémentaires dépendent du mode d'admission prévu par la Charte :

- **Admission légère** : Chloé n'a pas d'autre information à fournir à ce stade. Le processus d'admission vérifiera qu'elle est une personne réelle et que son pseudonyme n'est pas déjà utilisé par un membre.
- **Admission robuste** : Chloé renseigne également son triplet identifiant directement dans l'application mobile reteKuneAgi qu'elle utilise pour son inscription. L'application conserve temporairement ce triplet sur l'appareil, jusqu'à son utilisation dans le processus d'admission robuste décrit dans le scénario 3b.

Le triplet identifiant n'est pas publié en clair dans la fiche de membre du dépôt de communauté. Il n'est pas non plus transmis au dépôt à cette étape de l'inscription.

### 5. Créer les clés de Chloé

L'application génère deux paires de clés cryptographiques pour Chloé :

- une paire destinée à signer les fichiers qu'elle produira ;
- une paire destinée à recevoir des messages chiffrés.

Les clés privées sont conservées dans le coffre sécurisé de son appareil. Elles ne sont jamais transmises au dépôt de communauté.

L'application lui fait noter une phrase de secours qui lui permettra de retrouver ses clés si elle doit changer d'appareil.

Elle l'informe que la perte simultanée de son appareil et de sa phrase de secours lui ferait perdre l'accès à ses clés et nécessiterait une nouvelle admission, conformément au scénario 4.

### 6. Créer et signer la fiche de candidature

L'application crée la fiche de membre de Chloé dans le dépôt de communauté.

Cette fiche contient notamment :

- son pseudonyme ;
- ses clés publiques ;
- ses langues de communication ;
- l'état de sa candidature : `applied`.

Elle ne contient aucune donnée d'identité en clair.

En mode d'admission robuste, le hashcode du triplet identifiant sera également enregistré selon les modalités du scénario 3b. Le calcul et l'enregistrement de ce hashcode relèvent du processus décrit dans ce scénario, qui utilise le triplet identifiant conservé temporairement sur l'appareil.

L'application signe la fiche avec la clé privée de signature de Chloé.

### 7. Déposer la candidature dans le dépôt de communauté

L'application propose l'intégration de la fiche signée au dépôt de communauté par une demande de fusion.

Le vérificateur logiciel contrôle :

- que la fiche respecte le schéma attendu ;
- que sa signature est valide ;
- que la transition vers l'état `applied` est autorisée.

Si ces contrôles techniques réussissent, la candidature est intégrée au dépôt.

Ces contrôles ne constituent pas une décision d'admission : ils garantissent uniquement que la candidature est techniquement recevable et correctement signée.

Si les contrôles échouent, la demande de fusion est refusée et l'application informe Chloé de l'échec du dépôt.

### 8. Informer Chloé de la prise en compte de sa candidature

Lorsque la candidature a été intégrée au dépôt, l'application affiche à Chloé un message confirmant son dépôt et indiquant qu'elle est en attente d'admission.

Elle lui précise que le processus d'admission va maintenant être exécuté :

- scénario 3a, si la Charte prévoit une admission légère ;
- scénario 3b, si la Charte prévoit une admission robuste.

Dans le cas d'une admission robuste, l'application utilise le triplet identifiant qu'elle a conservé temporairement sur l'appareil pour exécuter les opérations prévues au scénario 3b.

Dans l'attente de son admission, Chloé conserve le statut de candidate.

L'application lui permet uniquement d'accéder aux informations publiques de la communauté. Elle ne lui donne accès à aucun contenu non public et ne lui permet pas de publier, de modifier des documents ou de participer aux activités réservées aux membres.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    autonumber
    actor Ch as Chloé
    participant App as Application reteKuneAgi
    participant Depot as Dépôt de communauté
    participant VS as Vérificateur logiciel
    participant Forge as Forge

    Ch->>App: Choisit « Rejoindre une communauté »
    App->>Ch: Demande de scanner le QR code
    Ch->>App: QR code de la communauté
    Note over App: Extraction de l'adresse du dépôt et de l'empreinte de la clé racine

    App->>Forge: Récupération des informations publiques du dépôt
    Forge-->>App: Notice, Charte et informations publiques
    App->>App: Vérification de la signature de la notice

    alt Signature invalide ou empreinte incorrecte
        App-->>Ch: Authenticité du dépôt non vérifiée
        Note over Ch,App: Arrêt du processus
    else Signature valide
        App-->>Ch: Présentation de la Charte
        Ch->>App: Accepte la Charte et souhaite poursuivre
        App->>Ch: Demande un pseudonyme et les langues de communication
        Ch->>App: Renseigne pseudonyme et langues

        alt Admission robuste
            App->>Ch: Demande le triplet identifiant
            Ch->>App: Renseigne le triplet identifiant
            App->>App: Conservation temporaire du triplet sur l'appareil
        else Admission légère
            Note over App,Ch: Aucun triplet identifiant demandé
        end

        App->>App: Génère deux paires de clés
        App->>App: Stocke les clés privées dans le coffre sécurisé
        App->>Ch: Présente la phrase de secours
        Ch->>App: Confirme l'avoir conservée

        App->>App: Crée la fiche de candidature (état applied)
        App->>App: Signe la fiche avec la clé privée de Chloé
        App->>Depot: Propose la fiche par demande de fusion
        Depot->>VS: Contrôle technique de la candidature
        VS->>VS: Vérifie le schéma, la signature et la transition

        alt Contrôles techniques réussis
            VS-->>Depot: Validation technique
            Depot-->>App: Candidature intégrée
            App-->>Ch: Candidature déposée, en attente d'admission
            Note over Ch,App: Accès aux seules informations publiques ; aucun droit de contribution
            alt Admission légère
                Note over App,Depot: Déclenchement du scénario 3a
            else Admission robuste
                App->>App: Utilise le triplet identifiant conservé localement
                Note over App,Depot: Déclenchement du scénario 3b
            end
        else Contrôles techniques échoués
            VS-->>Depot: Refus de la demande de fusion
            Depot-->>App: Échec du dépôt
            App-->>Ch: La candidature n'a pas été déposée
        end
    end
```

## Conclusion

Le scénario 2 décrit la constitution et le dépôt d'une candidature, et non l'admission elle-même.

Le QR code permet à Chloé de retrouver le dépôt de communauté et de vérifier son authenticité grâce à l'empreinte de la clé racine. Après avoir pris connaissance de la Charte, elle renseigne les informations nécessaires, crée ses clés et dépose une fiche signée.

Lorsque l'admission est robuste, le triplet identifiant est saisi directement dans l'application mobile utilisée pour l'inscription. Il est conservé temporairement sur l'appareil jusqu'à son utilisation dans le scénario 3b ; il n'est pas publié en clair dans le dépôt de communauté.

Le dépôt de la fiche déclenche le processus d'admission correspondant au mode prévu par la Charte : léger (scénario 3a) ou robuste (scénario 3b).

Jusqu'à son admission effective, Chloé reste candidate. Elle ne peut ni consulter les contenus non publics de la communauté ni participer à ses activités.

## Références

- [[présentation_reteKuneAgi]]
- [[rKA Analyse]]
- [[rKA Glossaire métier]]
- [[rKA Scénario 01 Fonder une communauté]]
- [[rKA Scénario 03a Admettre un candidat en mode léger]]
- [[rKA Scénario 03b Admettre un candidat en mode robuste]]
- [[rKA Scénario 04 Retrouver sa qualité de membre après la perte de ses clés]]
- [[rKA Scénario 27 Échanger des messages privés]]
