---
statut: a-relire
para: projet
domaines:
- recherche
auteurs:
- Michaël Launay
confidentialite: publique
publication:
- notes-publiques
rag: true
titre: 'KR Scenario 02: Join a Community'
type: document
themes:
- genie-logiciel
- scenarios
- cryptographie
- kuneagi
resume: 'Kunereti Community Entry Scenario: scan QR code, verify root key, create keys, and submit application.'
schema_version: 1
uid: 01M7AK88VBFB096VSA8WHZ5Z1P
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88VB6361YB6VX9252C6Y
empreinte_source: 35bad793f3df928a77c5d43167930202
---
# **Join a Community**

## Summary
Chloé received the QR code of the Coopérative des Tilleuls. She scans it with the mobile app, which clones the community repository, verifies the root key fingerprint, generates her keys, and submits her application. Chloé can read immediately; she will only be able to write once admitted.

## Actors Involved
- **Chloé** : the candidate.
- **Mobile app** : completely hides Git and keys.
- **Community repository** : receives the application.

## Prerequisites
- Chloé has installed the Kunereti app on her phone.
- She has the community's QR code (displayed on a poster, in an email, or on a member's screen).
- The community accepts applications (as per the charter rule).

## Scenario Steps
1. Chloé opens the app and selects "Join a Community."
2. She scans the QR code. The app reads the repository address and the root key fingerprint.
3. The app clones the community repository and checks that the notice is properly signed by the key whose fingerprint appears in the QR code. If not, it stops and reports the issue.
4. Chloé reads and accepts the charter.
5. She chooses a username. The app generates her two key pairs and stores them in the phone's vault; it asks her to note a recovery phrase.
6. The app creates Chloé's member profile (username and public keys, no personal data), in the `applied` state, signs it, and proposes it to the community repository via a merge request.
7. The verifier checks the schema and signature; the application is merged.
8. The app displays "Application submitted, pending verification" and opens the read-only home screen.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application mobile
    participant C as Dépôt de communauté
    participant V as Vérificateur
    Ch->>A: Scanne le QR code
    A->>C: Clone le dépôt
    A->>A: Vérifie la signature de la notice (empreinte de la clé racine)
    A->>Ch: Affiche la charte
    Ch->>A: Accepte, choisit un pseudonyme
    A->>A: Génère les clés, les range dans le coffre
    A->>C: Propose la fiche de membre signée (applied)
    C->>V: Demande le contrôle
    V-->>C: Schéma et signature valides
    A->>Ch: Candidature déposée, lecture ouverte
```

This diagram illustrates replacing the 2017 installation and registration process with a single action: scan, clone, verify. The community only receives a username and public keys. The next step, peer admission, is covered in scenario 3.

Use case: "Maintain the community." Back to analysis: [[KR Analyse]].
