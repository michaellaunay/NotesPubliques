---
schema_version: 1
uid: 01M02JG1VFB0NQ4677DS1PV33G
titre: Presentation Nova-Ideo
aliases:
- Nova-Ideo
- KuneAgi
- Thèse d'Amen Souissi
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- democratie-participative
- ingenierie-dirigee-par-les-modeles
- pyramid
- logiciel-libre
resume: 'Presentation of Nova-Ideo, a free software for participatory democracy stemming from Amen Souissi''s CIFRE thesis at Ecréall (2013), its method for generating portals from business processes, its deployments (KuneAgi for the Cosmopolitical cooperative, Engie), and its status in 2026: taken over by Logikascium and ongoing modernization.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-04-16
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VF3CAAN45WM2GXPJ0K
empreinte_source: e5fcc1a12bae37aef73e6035c155438c
---
# Nova-Ideo Overview

> [!abstract] Objective
> Trace the origins of Nova-Ideo — a thesis on generating collaborative portals from business processes, followed by an open-source software for participatory democracy — and position its status in 2026, after Ecréall's closure and Logikascium's acquisition of the code under its historical deployment name, KuneAgi.

> [!info] Document status
> Completed on August 29, 2026: formatting corrections (CIFRE, Nova-Ideo), addition of chronology and current situation. Operational details and ongoing client work are in unpublished service notes.

See also: [[Pyramid]], [[ZC.Buildout]], [[UML Ecore EMF Plantuml QVT Mermaid PyEcore]] (generation from templates), [[OAuth OpenID]].

# 1. Origin: Amen Souissi's Thesis (2013)

Amen Souissi, then an Ecréall associate, defended a 2013 CIFRE thesis at University of Lille 1 titled **"Business Process-Centric Modeling for Full Generation of Collaborative Portals"** (<https://hal.science/tel-00935324v1>). The idea: formally describe an organization's business processes, then **generate** the entire collaborative portal — interfaces, workflows, forms, reports — from these models, in the spirit of model-driven engineering.

The proof of concept was a collaborative idea box, the first version of **KuneAgi** ("to act together" in Esperanto), functional but not very ergonomic. Ecréall learned a methodological lesson: rather than improving generators until they produced a good application, first write the "perfect" application by hand in Python/Pyramid, then reverse-engineer the transformation chains to produce that code — generation follows the application, not the other way around.

# 2. Nova-Ideo, Open-Source Participatory Democracy Software (2014-2023)

The rewritten idea box was generalized into a participatory democracy platform called **Nova-Ideo**: idea repository, questions, collectively worked proposals, amendments, voting, working groups, notifications, moderation, all driven by explicit **workflows**.

Architecture: Python and **Pyramid**, **ZODB** persistence, **dace** workflow engine (*Data-Centric Engine*, from the thesis), **pontus** interface library, Deform forms, Buildout deployment; code is published under free license on GitHub (organization `ecreall`).

Deployments: several clients including **Engie** (internal participatory process), and **KuneAgi**, a customized version for the historical client, the cooperative **Cosmopolitical**, whose public instance for deliberating on public policies remains accessible. The core of Nova-Ideo also served a new version of Sortir.eu's spectacle declaration portal, though no contractual agreement could be reached.

# 3. Status in 2026

- **Ecréall** ceased operations in 2023; the intellectual property of Nova-Ideo, dace, and pontus was acquired by **Logikascium** in 2024.
- **KuneAgi** remains the reference deployment; a **modernization** effort has been underway since 2025 (Python 3, Pyramid 2, dace and pontus updates, refactoring of deployment and authentication), in phases, while maintaining service.
- The thesis principles remain relevant: explicit workflows and process-centered data are exactly what today's deliberation platforms and software agents require; full generation has been superseded by modern application frameworks and, since 2024, by assisted code generation.

# 4. What Nova-Ideo Teaches

- An application is an **ensemble of processes** before it is a set of screens: modeling the lifecycle of a proposal (submission, review, amendment, vote, publication) fixes the rest.
- **Generation** from templates applies to regular parts (forms, transitions, permissions) but comes at the cost of readability for singular parts: hence the methodological reversal of 2013.
- An open-source software survives the company that created it if its code, data, and deployments are documented — this is the meaning of the notes in this vault.

# 5. Sources

- Amen Souissi's thesis (2013) on HAL: <https://hal.science/tel-00935324v1>
- Nova-Ideo, dace, and pontus repositories: <https://github.com/ecreall>
- Cosmopolitical Cooperative: <https://www.cosmopolitical.coop/>
