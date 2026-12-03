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
titre: 'rKA Scénario 03b : Admettre un candidat en mode robuste'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- kuneagi
resume: 'Scénario d''admission d''un candidat en mode robuste, hérité de la procédure de citoyenneté de KuneAgi : vérifications automatiques lors du dépôt de candidature (humanité, unicité du pseudonyme, unicité du hashcode du triplet identifiant), tirage au sort vérifiable des vérificateurs, vérification d''identité hors dépôt, attestations signées et passage à l''état de membre.'
schema_version: 1
uid: 01M7AK88VGMPQ8GTD0868QZWGK
date_creation: 2026-11-29
langue: fr
date_modification: 2026-11-29
metadata_verifiees: false
---

# **Admettre un candidat en mode robuste**

## Résumé

La candidature de Chloé déclenche le processus d'admission robuste hérité de KuneAgi. Lors du dépôt de candidature, le système vérifie que (1) Chloé est une personne réelle, (2) le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre, et (3) le hashcode du triplet identifiant que Chloé a renseigné lors de son inscription est absent de la liste des hashcodes des triplets identifiants des membres existants ou ayant quitté la communauté depuis une durée inférieure à la durée de quarantaine. Des vérificateurs sont tirés au sort parmi les membres ; ils s'assurent, hors des dépôts, que le triplet identifiant qu'elle a fourni correspond à celui de ses documents officiels d'identité et qu'elle satisfait les conditions pour être membre de la communauté, puis signent une attestation. Quand assez d'attestations sont réunies [ou au terme de la durée fixée par la charte / *pas de solution identifiée pour fixer la fin du processus sans horloge*], Chloé devient membre.

## Acteurs en jeu

- **Chloé** : la candidate, qui fournit son pseudonyme, ses langues de communication et son triplet identifiant.
- **Émile et Fatou** : membres tirés au sort comme vérificateurs (trois par défaut, avec Émile, Fatou et Gerhard).
- **Application reteKuneAgi** : effectue les trois vérifications, effectue le tirage et contrôle les signatures.
- **Dépôt de communauté** : porte la liste des membres avec leurs hashcodes, la fiche de Chloé et les attestations.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la légalité de la transition d'état.

## Prérequis

- La fiche de Chloé est à l'état `applied` (scénario 2, « Rejoindre une communauté ») : elle a scanné le QR code de la communauté, cloné le dépôt de communauté, vérifié l'empreinte de sa clé racine et créé ses paires de clés (signature et chiffrement).
- La charte fixe le mode d'admission à « robuste », le nombre de vérificateurs d'identité (trois par défaut) et le délai de la vérification (dix jours par défaut).
- Le dépôt de communauté contient la liste des membres, chacun avec le hashcode de son triplet identifiant, et la date à laquelle un membre ayant quitté la communauté en est sorti (la quarantaine, six mois par défaut, empêche la réadmission sous une identité vierge).
- Une graine publique imprévisible est disponible pour le tirage (balise aléatoire publique ou engagements croisés de plusieurs membres).
- La communauté compte assez de membres pour le tirage ; en deçà, c'est le fondateur qui vérifie.

## Étapes du scénario

1. Chloé dépose sa candidature depuis son application : elle fournit son pseudonyme, ses langues de communication et son triplet identifiant (prénoms, noms, date de naissance) ; son application génère et signe sa fiche de candidate. Avant d'être admise, elle ne peut ni lire quoi que ce soit de non public, ni écrire ; seule exception, le droit de recevoir des messages privés une fois sa fiche passée à l'état `under_verification` (étape 5).
2. Lors du dépôt, l'application effectue les trois vérifications automatiques : (1) Chloé produit l'élément de preuve ou de forte présomption d'humanité attendu ; (2) le pseudonyme choisi est comparé à la liste des pseudonymes des membres enregistrés ; (3) le hashcode du triplet identifiant de Chloé est comparé à la liste des hashcodes des membres existants, et des membres ayant quitté la communauté depuis une durée inférieure à la quarantaine. En cas d'échec d'une de ces vérifications, la candidature est rejetée et rien n'est écrit dans le dépôt (pour le pseudonyme, Chloé est invitée à en choisir un autre).
3. L'application de n'importe quel membre calcule le tirage au sort vérifiable des vérificateurs : le rang de chaque membre est l'empreinte de la graine et de son identifiant ; les premiers sont désignés. Le résultat est le même sur tous les appareils.
4. La fiche de Chloé passe à l'état `under_verification` ; Émile, Fatou et Gerhard sont notifiés à leur prochaine synchronisation, et relancés avant l'échéance [fixée par la charte et repérée grâce à l'horloge centrale / *pas de solution identifiée pour fixer cette échéance sans horloge*]. À cette occasion, chaque vérificateur reçoit en clair, en plus de sa notification et par message privé (défini au scénario 27), le triplet identifiant que Chloé a déclaré lors de son inscription et qui a été conservé sur son téléphone / son ordinateur : le triplet ne transite jamais par les dépôts, qui ne portent que son hashcode. Ce triplet n'est conservé localement que pour les besoins de la procédure d'admission de Chloé.
5. Une fois dans l'état `under_verification`, Chloé a le droit de recevoir des messages privés (définis au scénario 27) de la part de ses vérificateurs. Ceux-ci lui envoient, par ce canal, leur adresse de courriel. L'application décrit précisément à Chloé la marche à suivre pour faire valider ses données d'identité et vérifier les conditions fixées par la charte pour être membre de la communauté.
6. Chloé envoie, séparément à chaque vérificateur, par courrier électronique (le canal extérieur aux dépôts), la copie d'une pièce d'identité dont elle masque ce qui n'est pas utile.
7. Chaque vérificateur confronte ce qu'il voit au triplet identifiant que Chloé a déclaré, s'assure qu'il correspond à celui de ses documents officiels d'identité et qu'elle satisfait les conditions fixées par la charte pour être membre de la communauté. La vérification du hashcode du triplet identifiant, faite lors du dépôt de candidature (étape 2), garantit déjà que Chloé n'a pas déjà un compte : il est inutile, et au demeurant à peu près impossible, que les vérificateurs le vérifient à leur tour. Au moindre doute, il refuse.
8. Il détruit la copie reçue et en informe Chloé. Il signe une attestation, favorable ou défavorable, qui dit « j'ai vérifié » sans rien consigner de ce qu'il a vu, et la dépose dans le dépôt de communauté.
9. La vérification se clôt quand tous les vérificateurs ont répondu, ou à l'échéance [repérée par l'horloge centrale / *pas de solution identifiée sans horloge*]. Chloé est admise si la majorité des avis exprimés est favorable ; si personne ne s'est prononcé, elle est refusée.
10. La transition `under_verification → member` est alors légale ; le vérificateur (les scripts de contrôle) recalcule le tirage et recompte les attestations avant qu'une autorité la fusionne dans le dépôt de communauté. La fiche de membre de Chloé contient désormais le hashcode de son triplet identifiant, et rien d'autre de son identité.
11. Chloé est membre : elle reçoit ses sept Jetons de Priorité et peut contribuer, discuter et voter dans les scrutins de la communauté. Refusée, elle en est informée et peut déposer une nouvelle candidature.
12. Dès que la procédure d'admission est achevée, positivement ou négativement, l'application de Chloé efface le triplet identifiant de son téléphone / son ordinateur : il ne subsiste de la procédure, dans le dépôt de communauté, que les éléments de sa fiche de membre, dont son hashcode, et les attestations signées.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé (candidate)
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant E as Émile, Fatou, Gerhard
    participant V as Vérificateur
    Ch->>A: Dépose sa candidature (pseudonyme, langues, triplet identifiant)
    A->>A: Vérifie humanité, unicité du pseudonyme, unicité du hashcode
    A->>A: Tire au sort les vérificateurs (graine publique)
    A->>C: Fiche de Chloé à under_verification
    C-->>E: Notification à la synchronisation
    Ch->>E: Envoie son triplet identifiant en clair par message privé
    E->>Ch: Envoient leur adresse de courriel par message privé (scénario 27)
    Ch->>E: Envoie à chacun, par courriel, une copie masquée de sa pièce d'identité
    E->>E: Confrontent la copie au triplet déclaré, vérifient les conditions de membre
    E->>C: Déposent leurs attestations signées
    C->>V: Demande le contrôle de la transition
    V->>V: Recalcule le tirage, compte les attestations
    V-->>C: Transition under_verification vers member légale
    C-->>Ch: Chloé est membre (7 jetons de priorité)
```

Ce diagramme montre comment la communauté se protège des comptes multiples sans conserver aucune donnée d'identité en clair dans ses dépôts : les trois vérifications automatiques portent sur des empreintes, le triplet identifiant ne quitte le téléphone de Chloé que par messages privés vers ses seuls vérificateurs et il est effacé dès que la procédure d'admission est achevée, positivement ou négativement, la vérification d'identité a lieu entre personnes, par courrier électronique, hors des dépôts, et le dépôt n'en garde que des attestations signées par des membres que personne n'a choisis. C'est la vérification automatique du hashcode du triplet identifiant, et non le jugement des vérificateurs, qui garantit qu'un candidat n'a pas déjà un compte ; les vérificateurs n'ont pas à se prononcer sur ce point. Ce mode assure le principe démocratique « une personne = une voix » que le mode léger (scénario 3a) laisse vulnérable ; une communauté partie en mode léger peut y basculer par un *fork* du dépôt en mode robuste, appelant les membres à le rejoindre. La règle du silence a changé de sens avec le temps : les spécifications de 2011 de KuneAgi prévoyaient cinq vérificateurs, dix jours pour transmettre ses justificatifs puis dix jours pour se prononcer, et tenaient le silence d'un vérificateur pour un accord ; à partir de 2016, ils sont trois et le silence vaut refus. Ce mode a aussi une conséquence sur la perte de clés (scénario 4) : Chloé, ayant perdu les siennes sans phrase de secours, ne peut se réinscrire qu'au terme de la quarantaine, avec un nouveau pseudonyme et une connexion perdue avec son historique. Deux points restent à trancher : la fin du processus, qui dépend d'une échéance datée et suppose donc une horloge centrale (un serveur de temps libre comme freeTSA fournissant des certificats compatibles RFC 3161 peut la fournir), et l'anonymat des vérificateurs, que des avis signés ne garantissent pas.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].