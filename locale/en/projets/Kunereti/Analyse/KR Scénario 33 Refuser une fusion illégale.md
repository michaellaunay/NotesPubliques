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
titre: 'KR Scenario 33: Refuse an Illegal Merge'
type: document
themes:
- genie-logiciel
- scenarios
- securite
- workflow
- kuneagi
resume: 'Error scenario: an authority attempts to merge an amendment that has not been adopted; the verifier, hosted outside the repository, refuses the transition.'
schema_version: 1
uid: 01M7AK89050CMESMWX8MX6NH64
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK8905R28YF0Q8VVSNN026
empreinte_source: b9f08ff84f75f93238102d545fb3c43b
---
# **Reject an Illegal Merge**

## Summary
A group authority, pressured or acting in bad faith, attempts to merge an amendment that the vote did not select. They hold the merge button; they do not hold the decision. The verifier, hosted outside the repository and pinned, observes that no counted vote justifies the transition and rejects it. If the authority proceeds anyway, every application sees it.

## Actors Involved
- **Verifier**: the control scripts, hosted outside the repository they control.
- **Group authority**: attempts the merge.
- **Group repository**.
- **Member applications**.

## Prerequisites
- An amendment is in state `rejected`, or `to_vote` without a counted vote.
- The verifier is active on the forge, in the version specified by the community manifest.

## Scenario Steps
1. The authority proposes a merge that moves the amendment to `accepted` and modifies the section.
2. The forge calls the verifier.
3. The verifier reads the process definition: this transition requires a closed, counted vote whose result designates this amendment.
4. It searches for that vote, replays its count, and observes that the result designates another version.
5. It rejects the merge and explains why: "transition `accepted` not justified by a vote".
6. The authority, who administers the repository, disables the control and forces the merge.
7. At their synchronization, member applications replay the same checks: they reject the forced version, stay on the last legal version, and alert their owners.
8. Members request revocation of the authority (scenario 6) or continue on another mirror of the repository.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant U as Autorité du groupe
    participant G as Dépôt du groupe
    participant V as Vérificateur
    participant M as Applications des membres
    U->>G: Propose la fusion d'un amendement non adopté
    G->>V: Demande le contrôle
    V->>V: Cherche le scrutin, rejoue le dépouillement
    V-->>G: Refus, transition non justifiée
    opt L'autorité force la fusion
        U->>G: Désactive le contrôle et fusionne
        M->>G: Synchronisent
        M->>M: Rejouent les contrôles
        M-->>U: Version refusée, alerte aux membres
    end
```

This diagram shows that legitimacy comes from signatures, not hosting. The forge's verifier is a first line of defense; the second line is that each member independently controls what they receive.

Use case: "Ensure Trust Without a Server." Back to analysis: [[KR Analyse]].
