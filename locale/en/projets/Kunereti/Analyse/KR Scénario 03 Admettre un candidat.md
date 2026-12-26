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
titre: 'KR Scenario 03: Admit a Candidate'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- cryptographie
- kuneagi
resume: 'Candidate admission scenario: verifiable random selection of verifiers, identity verification without deposit, signed attestations, and transition to member status.'
schema_version: 1
uid: 01M7AK88VGHDRD816DGJENDB64
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88VGMPQ8GTD0868QZWGJ
empreinte_source: 496cd11dbe767c456b2cb6421b95ca66
---
# **Admit a Candidate**

## Summary
Chloé's application triggers the citizenship process inherited from KuneAgi. Verifiers are randomly selected from members; they ensure, outside of repositories, that Chloé is a real person and does not already have an account, then sign an attestation. Once enough attestations are gathered, Chloé becomes a member.

## Actors Involved
- **Émile and Fatou**: members randomly selected as verifiers.
- **Chloé**: the candidate.
- **Kunereti Application**: performs the selection and verifies signatures.
- **Community Repository**: holds Chloé's profile and attestations.

## Prerequisites
- Chloé's profile is in the `applied` state (scenario 2).
- The charter specifies the number of verifiers (three by default, as in KuneAgi) and the verification duration.
- An unpredictable public seed is available for the selection (public random tag or cross-commitments from multiple members).
- The community has enough members for the selection; below that, the founder verifies.

## Scenario Steps
1. Any member's application calculates the selection: each member's rank is the hash of the seed and their identifier; the first ones are designated. The result is the same across all devices.
2. Chloé's profile transitions to `under_verification`; Émile and Fatou are notified at their next synchronization and reminded before the deadline.
3. Chloé chooses the verification method: a video call, for which she proposes three time slots, or a copy of an ID document she masks non-essential parts, sent separately to each verifier via an external channel outside repositories.
4. Each verifier cross-checks what they see against Chloé's statements and ensures as much as possible that she does not already have an account. In case of doubt, they reject.
5. They destroy the received copy and inform Chloé. They sign an opinion, favorable or unfavorable, stating "I have verified" without recording what they saw, and deposit it in the community repository.
6. Verification concludes when all have responded or at the deadline. Chloé is admitted if a majority of opinions are favorable; if no one has spoken, she is rejected.
7. The transition `under_verification → member` is then valid; the forge verifier recalculates the selection and counts the opinions before an authority merges them.
8. Chloé becomes a member: she receives her seven tokens and can contribute, discuss, and vote. Rejected, she is informed and can submit a new application.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant A as Application Kunereti
    participant C as Dépôt de communauté
    participant E as Émile et Fatou
    participant Ch as Chloé
    participant V as Vérificateur
    A->>A: Tire au sort les vérificateurs (graine publique)
    A->>C: Fiche de Chloé à under_verification
    C-->>E: Notification à la synchronisation
    E->>Ch: Vérifient son identité, hors dépôt
    Ch-->>E: Présente ses justificatifs
    E->>C: Déposent leurs attestations signées
    C->>V: Demande le contrôle de la transition
    V->>V: Recalcule le tirage, compte les attestations
    V-->>C: Transition member légale
    C-->>Ch: Chloé est membre
```

This diagram shows how the community protects against multiple accounts without storing any identity data: verification occurs between people, and the repository only retains signed attestations from members not chosen by anyone. Majority rules and silence follow KuneAgi's rules. Two points remain to be resolved: proof that a candidate does not already have an account, which KuneAgi obtained from an identity registry that Kunereti refuses to maintain, and verifier anonymity, which signed opinions do not guarantee. The rule has also changed over time: 2011 specifications required five verifiers, ten days to submit evidence, and ten days to respond, considering silence as agreement; from 2016 onward, there are three verifiers and silence counts as rejection.

Use case: "Keep the community alive." Back to analysis: [[KR Analyse]].
