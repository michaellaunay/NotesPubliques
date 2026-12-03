---
statut: brouillon
para: projet
auteurs:
  - Michaël Launay
  - Sergio Arbarviro
confidentialite: publique
publication: notes-publiques
rag: true
titre: "rKA Scénario 3b : Admettre un candidat en mode robuste"
type: document
themes:
  - genie-logiciel
  - scenarios
  - gouvernance
  - admission
  - decentralisation
  - retekunereti
schema_version: 1
langue: fr
metadata_verifiees: false
---

# rKA Scénario 3b : Admettre un candidat en mode robuste

## Résumé

Chloé a déposé une candidature à la Coopérative des Tilleuls selon le mode d'admission robuste. Le processus commence par les mêmes contrôles automatisés que le mode léger : preuve ou forte présomption d'humanité et unicité du pseudonyme parmi les membres existants. L'application calcule ensuite le hashcode du triplet identifiant de Chloé et le compare aux hashcodes des membres actuels et des anciens membres encore dans leur période de quarantaine.

Si ces contrôles sont positifs, l'application tire au sort des vérificateurs humains parmi les membres de la communauté. Chaque vérificateur reçoit une notification de sa désignation ainsi que, en clair, le triplet identifiant que Chloé a déclaré lors de son inscription et que l'application a conservé temporairement sur son appareil.

Les vérificateurs contrôlent l'identité de Chloé et le respect des conditions d'admission définies par la Charte. Ils échangent avec elle par messagerie privée pour lui communiquer leurs adresses de courriel. Chloé leur transmet ensuite séparément, par courrier électronique, les copies masquées des documents officiels nécessaires à la vérification de son identité.

Les vérificateurs détruisent les copies des documents après examen et déposent dans le dépôt une attestation signée, favorable ou défavorable, ne contenant aucune donnée personnelle. L'admission est prononcée si la majorité des avis exprimés est favorable. Si aucun vérificateur ne s'est prononcé dans le délai prévu, la candidature est refusée.

## Acteurs en jeu

- **Chloé** : candidate à l'admission dans la communauté.
- **Application reteKuneAgi** : effectue les contrôles automatisés, calcule le hashcode du triplet identifiant, tire au sort les vérificateurs, leur transmet les informations nécessaires et suit le déroulement de la vérification.
- **Vérificateurs humains** : membres de la communauté tirés au sort pour vérifier l'identité de Chloé et le respect des conditions d'admission.
- **Fondateur** : assure la vérification lorsque la communauté ne compte pas suffisamment de membres pour constituer un groupe de vérificateurs.
- **Vérificateur de la forge** : contrôle la régularité technique de la transition d'état et recalcule le tirage au sort ainsi que le décompte des attestations.
- **Dépôt de communauté** : conserve la fiche de candidature, le hashcode du triplet identifiant et les attestations signées des vérificateurs.
- **Forge** : héberge une copie du dépôt et permet le contrôle des demandes de fusion.

## Prérequis

- Chloé a déposé une candidature
