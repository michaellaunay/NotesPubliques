---
schema_version: 1
uid: 01M05DHB12JPPQRB6YJWMPQ7CM
titre: Index meetup
type: index
statut: actif
para: ressource
domaines:
- enseignement
themes:
- meetup
resume: Thematic index generated from the notes of the meetup folder.
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-08-16
date_modification: 2026-12-26
confidentialite: publique
publication:
- notes-publiques
rag: false
metadata_verifiees: false
uid_source: 01M05DHB125ZSFYXVA05D73BFZ
empreinte_source: f48ff68a31cf964aa48709f1e880de5d
---

# meetup

Regenerated index by `make index` — do not edit manually. Visual view: [[_INDEX_meetup.excalidraw]].

## Analysis

- [[MU _Analyse]] — Index of analysis documents for the March 28, 2024 meetup.
- [[MU Analyse par chat GPT]] — Transcription of the joint analysis phase conducted with ChatGPT using the 2TUP method, from business glossary generation to scenarios.
- [[MU Glossaire métier]] — Business glossary for the case study: Markdown, Obsidian, and other domain terms.
- [[MU Scénario 1]] — Scenario for creating a Markdown note in Obsidian: actors, prerequisites, and workflow.
- [[MU Scénario 2]] — Scenario for converting Markdown notes to HTML using a Python script.
- [[MU Scénario 3]] — Scenario for adding a resource (image or PDF) to an existing note.
- [[MU Scénario 4]] — Scenario for generating the complete website from all Markdown notes.
- [[MU Scénario 5]] — Scenario for viewing a converted HTML note on the generated site.
- [[MU Scénario 6]] — Scenario for updating a note in Obsidian and automatically regenerating the site.
- [[MU Scénario 7]] — Scenario for handling errors encountered by the converter when processing malformed Markdown. 

## Design

- [[MU 05 Document de Conception]] — Design document for the case study: system architecture and selected technologies.

## Timeline

- [[MU 00 Développement Logiciel avec l'IA]] — Main support for the meetup: potential of AI in software development, agenda, prerequisites, and case study.
- [[MU 01 Introduction]] — Introduction to the meetup: clarification of the term artificial intelligence and distinction between general AI and applied AI in development.
- [[MU 02 Étude de cas]] — Presentation of the case study followed by analysis and deployment, leveraging AI as much as possible.
- [[MU 03 Sujet]] — Problem statement: develop a Python script that publishes Markdown notes from Obsidian to the web.
- [[MU 04 Cahier des charges]] — Case study requirements for publishing Markdown notes.
- [[MU 70 RAG Retrieval-Augmented Generation]] — Introduction to RAG presented at the meetup: principle of document retrieval before generation.
- [[MU 80 OpenAI API]] — Getting started with the OpenAI API: creating an application key and securely storing it in a .env file.
- [[MU 80 Prompt ChatGPT]] — Full transcription of the prompt session that produced the analysis, glossary, and case study scenarios.
- [[MU 90 Dialecte ChatGPT]] — Experience and reflection on the existence of a distinct dialect for ChatGPT, based on an initial prompt and its response.
- [[MU26 00 Développer avec Claude Code et Codex]] — Main support for the 2026 meetup: what has changed since 2024, the two development agents Claude Code and Codex, the analysis pipeline followed on the Kunereti case study started from scratch, work rules, and agenda.
- [[MU26 01 Sujet et cahier des charges]] — Topic of the 2026 meetup: the initial brief for Kunereti, intentionally short and vague, and what it mixes (desire, need, constraint, solution) before elicitation.
- [[MU26 02 Mise en place du projet]] — Setting up the Kunereti project from a blank repository: structure of analysis deliverables, shared AGENTS.md instructions file by Claude Code and Codex, permissions, and initial framing prompts.
- [[MU26 03 Élicitation]] — Eliciting the Kunereti requirement with Claude Code: the agent questions the project owner, maintains a log of questions and hypotheses, refines the requirement, then Codex cross-checks. Reconstructed prompts and extracted responses.
- [[MU26 04 Glossaire métier]] — Creating the Kunereti business glossary with Claude Code from the elicitation log: rules for writing an entry, hunting for synonyms and double meanings, Codex cross-check, and update rule.
- [[MU26 05 Scénarios]] — Writing Kunereti scenarios with Claude Code and Codex: actors and characters, list of concrete scenarios, template, parallel writing by sub-agents, list of hypotheses revealed by the writing, and cross-check reading.
- [[MU26 06 Tableau de suivi glossaire-scénarios]] — Tracking table indicating in which scenarios each term from the Kunereti glossary is used: script-generated prompt, calculated extract from 69 terms and 51 real scenarios, reading anomalies (terms never used, used everywhere, missing from glossary), pitfalls of counting, and summary of the correction pass.
- [[MU26 07 QQOQCP et CRUD]] — Transitioning Kunereti scenarios to objects and data to create: applying the QQOQCP questioning method to the voting scenario, inventory of objects, then CRUD matrix of objects × scenarios and what it reveals in a system where nothing is erased.
- [[MU26 08 Sketchs]] — Creating Kunereti screen sketches from scenarios: textual description of the screen validated before drawing, agent-generated Excalidraw file, sketch-scenario correspondence, and what the sketch reveals.

## Development

- [[MU 06 Organisation des développements]] — AI-assisted generation of the project tree, README, and dependency files.
- [[MU 07 Page HTML]] — Generation of the HTML interface from an Excalidraw mockup submitted to the AI.
- [[MU 08 Fichiers Python]] — Generation of the project's Python files according to the defined plan, followed by resuming work in VS Code.
