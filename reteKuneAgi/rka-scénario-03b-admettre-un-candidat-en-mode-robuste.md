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
date_modification: 2026-12-16  
metadata_verifiees: false

---

# **Admettre un candidat en mode robuste**

## Résumé

La candidature de Chloé déclenche le processus d'admission robuste hérité de KuneAgi. Lors du dépôt de candidature, le système examine d'abord si Chloé est une personne réelle, en suivant la même procédure que celle utilisée dans le scénario 3a. Si c'est le cas, il examine si l'une ou l'autre des deux propositions suivantes est vraie. (Proposition A, cas d'une nouvelle candidate dans une communauté : le pseudonyme choisi n'est pas déjà utilisé par un membre, et le hashcode du triplet identifiant qu'elle a renseigné lors de son inscription est absent de la liste des hashcodes des membres existants ou ayant quitté la communauté depuis une durée inférieure à la durée de quarantaine.) (Proposition B, cas d'une réinscription après perte des clés, scénario 04b, ou de la réplication d'une communauté existante, scénario 01b : la date de démission n'a pas été enregistrée dans l'enregistrement de la liste des membres qui porte le pseudonyme de Chloé (elle n'est pas démissionnaire), ou la durée écoulée depuis cette date de démission est supérieure à la durée de la quarantaine, et le pseudonyme de Chloé et le hashcode de son triplet identifiant sont présents dans le même enregistrement de la liste des membres.) Si la proposition A ou la proposition B est vraie, des vérificateurs sont tirés au sort parmi les membres, Émile, Fatou et Gerhard ; ils s'assurent, hors des dépôts, que le triplet identifiant qu'elle a fourni correspond à celui de ses documents officiels d'identité et qu'elle satisfait les conditions pour être membre de la communauté, puis signent une attestation. Quand assez d'attestations sont réunies \[ou au terme de la durée fixée par la charte / *pas de solution identifiée pour fixer la fin du processus sans horloge*\], Chloé devient membre. Les attestations signées sont alors enregistrées sur le dépôt de la communauté dans le compte de Chloé.

## Acteurs en jeu

- **Chloé** : la candidate, qui fournit son pseudonyme, ses langues de communication et son triplet identifiant.
- **Émile, Fatou et Gerhard** : membres tirés au sort comme vérificateurs (trois par défaut).
- **Application reteKuneAgi** : examine l'humanité et les propositions A et B, effectue le tirage et contrôle les signatures.
- **Dépôt de communauté** : porte la liste des membres avec leurs hashcodes et les attestations signées de leurs vérificateurs d'identité, la fiche de Chloé et les attestations.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui contrôlent la légalité de la transition d'état.
- **Autorité** : membre élu par scrutin, le fondateur étant la première autorité ; elle détient le bouton de fusion, sans détenir la décision : elle fusionne dans le dépôt de communauté les écritures que le vérificateur a contrôlées.

## Prérequis

- La fiche de Chloé est à l'état `applied` (scénario 2, « Rejoindre une communauté ») : elle a scanné le QR code de la communauté, cloné le dépôt de communauté, vérifié l'empreinte de sa clé racine et créé sa paire de clefs (signature et chiffrement).
- La charte fixe le mode d'admission à « robuste », le nombre de vérificateurs d'identité (trois par défaut) et le délai de la vérification (dix jours par défaut).
- Le dépôt de communauté contient la liste des membres, chacun avec le hashcode de son triplet identifiant, les attestations signées de ses vérificateurs d'identité et, le cas échéant, la date à laquelle il a quitté la communauté (la quarantaine, six mois par défaut, empêche la réadmission d'un démissionnaire avant son terme, que ce soit sous une identité vierge par la proposition A ou sur son propre enregistrement par la proposition B).
- Une graine publique imprévisible est disponible pour le tirage (balise aléatoire publique ou engagements croisés de plusieurs membres).
- La communauté compte assez de membres pour le tirage ; en deçà, c'est le fondateur qui vérifie.

## Étapes du scénario

1. Chloé dépose sa candidature depuis son application : elle fournit son pseudonyme, ses langues de communication et son triplet identifiant (prénoms, noms, date de naissance) ; son application génère et signe sa fiche de candidate. Avant d'être admise, elle ne peut ni lire quoi que ce soit de non public, ni écrire ; seule exception, le droit de recevoir des messages privés une fois sa fiche passée à l'état `under_verification` (étape 5).
2. Lors du dépôt, l'application examine d'abord si Chloé est une personne réelle, en suivant la même procédure que celle utilisée dans le scénario 3a. Si c'est le cas, elle examine si l'une ou l'autre des propositions suivantes est vraie :
   - **Proposition A** (cas d'une nouvelle candidate dans une communauté) : (1) le pseudonyme choisi par Chloé n'est pas déjà utilisé par un membre, et (2) le hashcode du triplet identifiant qu'elle a renseigné lors de son inscription est absent de la liste des hashcodes des membres existants, et des membres ayant quitté la communauté depuis une durée inférieure à la quarantaine.
   - **Proposition B** (cas d'une réinscription après perte des clés, scénario 04b, ou de la réplication d'une communauté existante, scénario 01b) : \[la date de démission n'a pas été enregistrée dans l'enregistrement de la liste des membres qui porte le pseudonyme de Chloé (elle n'est pas démissionnaire), ou la durée écoulée depuis cette date de démission est supérieure à la durée de la quarantaine\] et toutes les informations suivantes sont présentes dans le même enregistrement de la liste des membres : (a) le pseudonyme de Chloé, et (b) le hashcode du triplet identifiant qu'elle a renseigné lors de son inscription.

   Si la proposition A ou la proposition B est vraie, la candidature poursuit son cours. Si ni l'une ni l'autre n'est vraie, elle est rejetée et rien n'est écrit dans le dépôt (pour le pseudonyme, Chloé est invitée à en choisir un autre).
3. L'application de n'importe quel membre calcule le tirage au sort vérifiable des vérificateurs : le rang de chaque membre est l'empreinte de la graine et de son identifiant ; les premiers sont désignés. Le résultat est le même sur tous les appareils.
4. La fiche de Chloé passe à l'état `under_verification` ; Émile, Fatou et Gerhard sont notifiés à leur prochaine synchronisation, et relancés avant l'échéance \[fixée par la charte et repérée grâce à l'horloge centrale / *pas de solution identifiée pour fixer cette échéance sans horloge*\]. À cette occasion, chaque vérificateur reçoit en clair, en plus de sa notification et par message privé (défini au scénario 27b) généré par l'application de Chloé, le triplet identifiant que Chloé a déclaré lors de son inscription et qui a été conservé sur son téléphone / son ordinateur : le triplet ne transite jamais par les dépôts, qui ne portent que son hashcode. Ce triplet n'est conservé localement que pour les besoins de la procédure d'admission de Chloé.
5. Une fois dans l'état `under_verification`, Chloé a le droit de recevoir des messages privés (définis au scénario 27b) de la part de ses vérificateurs. Ceux-ci lui envoient, par ce canal, leur adresse de courriel. L'application décrit précisément à Chloé la marche à suivre pour faire valider ses données d'identité et vérifier les conditions fixées par la charte pour être membre de la communauté.
6. Chloé envoie, séparément à chaque vérificateur, par courrier électronique (le canal extérieur aux dépôts), la copie d'une pièce d'identité dont elle masque ce qui n'est pas utile.
7. Chaque vérificateur confronte ce qu'il voit au triplet identifiant que Chloé a déclaré, s'assure qu'il correspond à celui de ses documents officiels d'identité et qu'elle satisfait les conditions fixées par la charte pour être membre de la communauté. L'examen automatique des propositions A et B, fait lors du dépôt de candidature (étape 2), garantit déjà le lien entre Chloé et les comptes existants : soit elle n'en a aucun (proposition A), soit elle se réinscrit sur le sien, après perte de clés ou par réplication d'une communauté (proposition B) ; il est inutile, et au demeurant à peu près impossible, que les vérificateurs le vérifient à leur tour. Au moindre doute, il refuse.
8. Il détruit la copie reçue et en informe Chloé. Il signe une attestation, favorable ou défavorable, qui dit « j'ai vérifié » sans rien consigner de ce qu'il a vu, et la dépose dans le dépôt de communauté.
9. La vérification se clôt quand tous les vérificateurs ont répondu, ou à l'échéance \[repérée par l'horloge centrale / *pas de solution identifiée sans horloge*\]. Chloé est admise si la majorité des avis exprimés est favorable ; si personne ne s'est prononcé, elle est refusée.
10. La transition `under_verification → member` est alors légale ; le vérificateur (les scripts de contrôle) recalcule le tirage et recompte les attestations avant qu'une autorité la fusionne dans le dépôt de communauté. Ce contrôle technique ne se substitue pas à la vérification humaine de l'identité et des conditions d'adhésion. La fiche de membre de Chloé contient désormais le hashcode de son triplet identifiant et les attestations signées de ses vérificateurs d'identité, enregistrées dans son compte, et rien d'autre de son identité.
11. Chloé est membre : elle reçoit le nombre de Jetons de Priorité défini par la charte de la communauté (sept par défaut, la valeur du Glossaire métier, mais le fondateur peut en avoir décidé autrement) et peut contribuer, discuter et voter dans les scrutins de la communauté. Refusée, elle en est informée et peut déposer une nouvelle candidature.
12. Dès que la procédure d'admission est achevée, positivement ou négativement, l'application de Chloé efface le triplet identifiant de son téléphone / son ordinateur : il ne subsiste de la procédure, dans le dépôt de communauté, que les éléments de sa fiche de membre, dont son hashcode et les attestations signées de ses vérificateurs d'identité.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant Ch as Chloé (candidate)
    participant A as Application reteKuneAgi
    participant C as Dépôt de communauté
    participant E as Émile, Fatou, Gerhard
    participant V as Vérificateur
    Ch->>A: Dépose sa candidature (pseudonyme, langues, triplet identifiant)
    A->>A: Examine l'humanité, puis la proposition A ou B
    A->>A: Tire au sort les vérificateurs (graine publique)
    A->>C: Fiche de Chloé à under_verification
    C-->>E: Notification à la synchronisation
    Ch->>E: Envoie son triplet identifiant en clair par message privé
    E->>Ch: Envoient leur adresse de courriel par message privé (scénario 27b)
    Ch->>E: Envoie à chacun, par courriel, une copie masquée de sa pièce d'identité
    E->>E: Confrontent la copie au triplet déclaré, vérifient les conditions de membre
    E->>C: Déposent leurs attestations signées
    C->>V: Demande le contrôle de la transition
    V->>V: Recalcule le tirage, compte les attestations
    V-->>C: Transition under_verification vers member légale
    C-->>Ch: Chloé est membre (Jetons de Priorité fixés par la charte)
```

Ce diagramme montre comment la communauté se protège des comptes multiples sans conserver aucune donnée d'identité en clair dans ses dépôts : l'examen automatique porte sur des empreintes, le triplet identifiant ne quitte le téléphone de Chloé que par messages privés vers ses seuls vérificateurs et il est effacé dès que la procédure d'admission est achevée, positivement ou négativement, la vérification d'identité a lieu entre personnes, par courrier électronique, hors des dépôts, et le dépôt n'en garde, dans le compte de Chloé, que les attestations signées par des membres que personne n'a choisis. C'est l'examen automatique des propositions A et B, et non le jugement des vérificateurs, qui garantit le lien entre la candidate et les comptes existants : la proposition A ouvre un nouveau compte sans collision, la proposition B admet la réinscription sur le compte existant de la candidate (perte de clés, scénario 04b, ou réplication d'une communauté, scénario 01b) ; les vérificateurs n'ont pas à se prononcer sur ce point. Ce mode assure le principe démocratique « une personne = une voix » que le mode léger (scénario 3a) laisse vulnérable ; une communauté ne peut pas basculer du mode léger au mode robuste : la seule solution envisagée à ce stade est de recréer une autre communauté en mode robuste à partir de la première (scénario 1b), et d'en informer les membres de l'ancienne. La règle du silence a changé de sens avec le temps : les spécifications de 2011 de KuneAgi prévoyaient cinq vérificateurs, dix jours pour transmettre ses justificatifs puis dix jours pour se prononcer, et tenaient le silence d'un vérificateur pour un accord ; à partir de 2016, ils sont trois et le silence vaut refus. Ce mode a aussi une conséquence sur la perte de clés : le scénario 04b offre à Chloé, ayant perdu les siennes sans phrase de secours, une réinscription sur son propre compte, protégée par le hashcode de son triplet identifiant et par ses vérificateurs, sans perdre son pseudonyme ni son historique ; la quarantaine ne s'applique qu'à un départ de la communauté (scénario 38a), où elle ferme les deux propositions : le hashcode du démissionnaire fait échouer la proposition A, et la date de démission enregistrée dans son enregistrement fait échouer la proposition B jusqu'à l'expiration de la durée fixée par la charte. Deux points restent à trancher : la mesure du temps, dont dépendent la fin du processus et la comparaison de la durée écoulée depuis une date de démission à la durée de quarantaine, et qui suppose une horloge centrale (un serveur de temps libre comme freeTSA, fournissant des certificats compatibles RFC 3161, peut la fournir), et l'anonymat des vérificateurs, que des avis signés ne garantissent pas.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].