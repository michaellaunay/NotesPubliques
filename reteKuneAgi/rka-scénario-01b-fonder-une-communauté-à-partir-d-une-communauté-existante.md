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
titre: 'rKA Scénario 01b : Fonder une communauté à partir d''une communauté existante'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- git
- kuneagi
resume: 'Scénario de fondation d''une nouvelle communauté reteKuneAgi par duplication du dépôt d''une communauté existante : modifications libres dont le passage au mode d''admission robuste, nouvelle clé racine, publication sur deux forges, QR code et information des membres de la communauté d''origine.'
schema_version: 1
uid: 01M9ZEGR40YHXHK982EY9SMN24
date_creation: 2026-12-05
langue: fr
date_modification: 2026-12-16
metadata_verifiees: false
---

# **Fonder une communauté à partir d'une communauté existante**

## Résumé

Driss, membre de la Coopérative des Tilleuls, fonde une nouvelle communauté à partir de celle-ci : il duplique le dépôt de communauté, le modifie comme il le souhaite (par exemple en passant le mode d'admission du léger au robuste), génère une nouvelle clé racine, publie le nouveau dépôt sur deux forges et obtient le QR code qui permettra aux autres de rejoindre la communauté. La nouvelle communauté ne peut pas modifier les contenus des groupes de la communauté d'origine ; en revanche, un de ses membres peut dupliquer le dépôt d'un groupe de la communauté d'origine (scénario 22) et constituer un nouveau groupe, issu de la nouvelle communauté, pour travailler dessus.

## Acteurs en jeu

- **Driss** : fondateur de la nouvelle communauté, membre de la communauté d'origine.
- **Application reteKuneAgi** (ligne de commande ou poste de travail) : duplique le dépôt, applique les modifications, génère la nouvelle clé racine et crée les signatures.
- **Dépôt de communauté d'origine** : le dépôt de la Coopérative des Tilleuls, dupliqué mais jamais modifié.
- **Nouveau dépôt de communauté** : la copie modifiée, racine de la nouvelle communauté.
- **Forges** : les deux hébergements Git où le nouveau dépôt est publié.
- **Vérificateur** : les scripts de contrôle, hébergés hors des dépôts, qui refuseront toute écriture mal formée, mal signée ou illégale dans le nouveau dépôt.
- **Membres de la Coopérative des Tilleuls** : peuvent, s'ils le souhaitent, présenter leur candidature pour rejoindre la nouvelle communauté (scénario 2).

## Prérequis

- Driss a installé l'application reteKuneAgi et il est membre de la Coopérative des Tilleuls (scénario 1a) : son poste en tient une copie locale synchronisée, avec tout l'historique signé.
- Il dispose d'un compte sur deux forges Git distinctes, qui peuvent le cas échéant être auto-hébergées.
- Il a arrêté ses modifications : le texte, éventuellement retouché, de la Charte fondatrice, le mode d'admission (par exemple robuste, là où la Coopérative des Tilleuls est en mode léger), la liste des membres qu'il emmène ou non, la liste fixe des étiquettes, les modèles de documents et les paramètres quantitatifs.
- Le mode d'admission utilisé par la communauté d'origine est connu : il détermine le traitement des enregistrements de ses membres.

## Étapes du scénario

1. Driss lance la création d'une communauté à partir d'une communauté existante et choisit la Coopérative des Tilleuls. L'application duplique le dépôt `tilleuls--community` depuis sa copie locale : la notice, les dossiers des fiches de membres, des groupes de travail, des scrutins, des Jetons de Priorité, des messages privés, des processus et des agents, le schéma, le manifeste des scripts de vérification et tout l'historique signé. La communauté d'origine n'est ni modifiée ni affectée par la duplication.
2. Driss saisit le nom, la langue et l'identifiant court de la nouvelle communauté, puis modifie la copie comme il le souhaite : il peut tout changer, la Charte fondatrice et les paramètres quantitatifs (par exemple l'objet même de la fondation : passer le mode d'admission du léger au robuste, ce qu'aucune communauté ne peut faire en place), l'activation ou non de l'Annuaire Distribué, la liste des membres (il conserve les enregistrements des membres qu'il emmène, ou les retire : un membre non conservé est un membre dont la fiche a été supprimée de la liste des membres, il n'existe pas de fiche d'un membre supprimé), la liste des groupes recensés, la liste fixe des étiquettes et les modèles de documents.
3. L'application génère la nouvelle clé racine de la communauté, distincte de celle des Tilleuls, et signe la nouvelle notice avec elle. Le nouveau dépôt porte les deux clefs racines : la nouvelle, dont découle la confiance dans les autorités de la nouvelle communauté, et celle de la communauté d'origine, qui peut être conservée dans le nouveau dépôt pour vérifier les signatures de l'ancien dépôt.
4. Ce que deviennent les membres que Driss a conservés dans la liste dépend du mode d'admission de la communauté d'origine ; dans tous les cas, l'admission dans la nouvelle communauté se fait comme pour toute candidate : scannage du QR code (scénario 2) et dépôt de candidature, la création des membres de la nouvelle communauté se traduisant par la génération de nouvelles clefs, valides dans la nouvelle communauté.
   - **Communauté d'origine en mode robuste** : les membres conservés gardent leur enregistrement de la liste des membres, avec leur pseudonyme, leur clef publique, le hashcode de leur triplet identifiant et les attestations signées des vérificateurs ; la proposition B du scénario 3b s'applique (aucune date de démission n'est enregistrée dans leur enregistrement, ou la durée écoulée depuis cette date dépasse la quarantaine fixée par la charte, et leur pseudonyme et le hashcode de leur triplet identifiant sont présents dans le même enregistrement de la liste) : ils se réinscrivent sur leur propre compte, en conservant leur pseudonyme et leur triplet identifiant, et les vérificateurs tirés au sort vérifient leur identité et qu'ils satisfont les conditions d'adhésion de la nouvelle communauté ; les attestations signées enregistrées dans leur compte sont les nouvelles, générées lors de la procédure du scénario 3b qu'ils ont suivie pour intégrer la nouvelle communauté, les attestations de l'ancienne communauté n'y étant pas valables ; une candidate dont l'enregistrement a été retiré arrive, elle, comme une nouvelle membre par la proposition A.
   - **Communauté d'origine en mode léger** : la liste des membres de l'ancienne communauté ne conservait aucun hashcode ; il n'existe donc aucun moyen d'assurer, dans la nouvelle communauté, que la personne qui revendique le pseudonyme A est bien celle qui portait le pseudonyme A dans la communauté d'origine. Si Driss veut laisser aux membres de l'ancienne communauté la possibilité de réutiliser leur pseudonyme, il détruit dans la nouvelle communauté toute la liste des membres, la sienne étant recréée comme au scénario 1a, et l'admission se fait avec la procédure complète des scénarios 02 et 03b, par la proposition A : pseudonyme non déjà utilisé, hashcode du triplet identifiant absent de la liste des membres existants ou sortis depuis une durée inférieure à la quarantaine. Cela assure l'unicité des membres, mais pas la reprise d'un pseudonyme par son membre initial : des usurpations sont possibles, et non évitables.
   - Si l'Annuaire Distribué était actif dans la communauté d'origine, il est, dans tous les cas, entièrement à reconstruire dans la nouvelle : rien n'assure que l'ensemble des membres de l'ancienne communauté la rejoindra.
   - Les messages privés hérités de l'ancienne communauté, dupliqués avec le dépôt, ne peuvent être lus qu'avec les anciennes clefs personnelles, que les personnes physiques peuvent avoir conservées d'une communauté à l'autre ; les nouvelles clefs, valides dans la nouvelle communauté, ne permettent pas cette lecture.
5. L'application vérifie que le nouveau dépôt contient les éléments nécessaires au fonctionnement de la communauté : notice, Charte, listes et structures adaptées, et éléments techniques des contrôles du vérificateur. Driss publie le nouveau dépôt sur les deux forges ; l'application y active le vérificateur épinglé, hébergé hors des dépôts.
6. L'application affiche le QR code : l'adresse du nouveau dépôt de communauté et l'empreinte de la nouvelle clé racine. Driss l'imprime et le diffuse ; membre de la communauté d'origine, il peut y annoncer la nouvelle communauté à ses membres et leur envoyer le QR code par message privé (scénario 27a). Rien ne les oblige à la rejoindre, et la Coopérative des Tilleuls continue de vivre.
7. La nouvelle communauté ne peut pas modifier les contenus des groupes de la communauté d'origine : elle peut conserver dans son dépôt les références à ces groupes, mais leurs dépôts restent signés par la clé racine des Tilleuls, qu'elle ne détient pas. En revanche, un de ses membres peut dupliquer le dépôt d'un groupe de la communauté d'origine (scénario 22) et constituer un nouveau groupe, issu de la nouvelle communauté, pour travailler dessus.

## Diagramme de séquence Mermaid

```mermaid
sequenceDiagram
    participant D as Driss
    participant A as Application reteKuneAgi
    participant C1 as Dépôt des Tilleuls
    participant C2 as Nouveau dépôt de communauté
    participant F as Forges
    D->>A: Fonde à partir des Tilleuls
    A->>C1: Duplique le dépôt (notice, charte, membres, historique)
    D->>A: Modifie la copie (charte, mode d'admission, liste des membres)
    A->>A: Génère la nouvelle clé racine
    A->>C2: Signe la nouvelle notice (ancienne clef racine conservée pour vérifier l'ancien dépôt)
    A->>C2: Vérifie la structure et les éléments du nouveau dépôt
    D->>F: Publie le nouveau dépôt sur deux forges
    A->>F: Active le vérificateur épinglé
    A->>D: Affiche le QR code (adresse et empreinte de la nouvelle clé)
    D->>C1: Annonce la nouvelle communauté aux membres par message privé (scénario 27a)
```

Ce diagramme montre que fonder à partir d'une communauté existante n'est ni une scission ni une bascule, mais une naissance : le nouveau dépôt repart de l'historique signé de la communauté d'origine, et la nouvelle clé racine sépare définitivement les deux communautés ; ce qui s'écrit dans l'une n'atteint jamais l'autre, et la Coopérative des Tilleuls continue de vivre. C'est la seule voie qui mène du mode léger au mode robuste : une communauté ne peut pas changer de mode d'admission en place, il faut recréer une communauté (ce scénario) et en informer les membres de l'ancienne, que Driss peut joindre par message privé (scénario 27a) ; le prix en est le doublement : deux dépôts, deux forges, deux QR codes, et des membres qui choisissent librement leur communauté. Le lien avec le scénario 3b est immédiat lorsque la communauté d'origine était en mode robuste : la liste des membres dupliquée porte les hashcodes, une candidate dont l'enregistrement a été conservé se réinscrit sur son propre compte par la proposition B (la réplication d'une communauté existante y est explicitement prévue), une candidate dont l'enregistrement a été retiré arrive comme une nouvelle membre par la proposition A. Une communauté d'origine en mode léger ne permet, elle, aucun de ces liens : pour que les pseudonymes de l'ancienne communauté restent utilisables, le fondateur détruit toute la liste des membres de la nouvelle, et chacun passe par la procédure complète des scénarios 02 et 03b ; l'unicité des membres est assurée, mais pas la reprise d'un pseudonyme par son membre initial, et des usurpations sont possibles, sans qu'elles soient évitables. Hérité du scénario 01 de KuneReti, dont il ne garde que l'ossature (clé racine, deux forges, QR code), ce scénario est propre à reteKuneAgi : la duplication d'un dépôt de groupe par un membre (scénario 22) permet d'y travailler depuis la nouvelle communauté, dans un groupe issu d'elle, sans jamais toucher aux contenus des groupes de l'origine. Trois règles, désormais tranchées, complètent le tableau : l'ancienne clef racine peut être conservée dans le nouveau dépôt, pour vérifier les signatures de l'ancien dépôt ; la création des membres de la nouvelle communauté se traduit par la génération de nouvelles clefs, si bien que les membres conservés issus d'une communauté d'origine en mode robuste qui la rejoignent passent par la proposition B du scénario 3b (pseudonyme et triplet identifiant conservés, mais attestations nouvelles, générées par la procédure qu'ils y suivent) et que l'Annuaire Distribué éventuel de l'origine est entièrement à reconstruire, puisque rien n'assure que l'ensemble des membres de l'ancienne communauté la rejoindra ; et un membre non conservé est un membre dont la fiche a été supprimée de la liste des membres, il n'existe pas de fiche d'un membre supprimé, tandis que les messages privés hérités de l'ancienne communauté ne restent lisibles qu'avec les anciennes clefs personnelles, que les personnes physiques peuvent avoir conservées d'une communauté à l'autre.

Cas d'utilisation : « Faire vivre la communauté ». Retour à l'analyse : [[rKA Analyse]].