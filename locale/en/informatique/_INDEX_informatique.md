---
schema_version: 1
uid: 01M05DHAZ5TX1XACWJSHKTANX1
titre: IT Index
type: index
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
resume: Thematic index generated from the notes of the IT folder.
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
uid_source: 01M05DHAZ5WYP5S4MM0Z7QA5HW
empreinte_source: d02652333ce01cda75245561b00aa43b
---

# Computer Science

Regenerated index by `make index` — do not edit manually. Visual view: [[_INDEX_informatique.excalidraw]].

## Artificial Intelligence

- [[Copilot]] — Situation report on GitHub Copilot in 2026: components (completion, chat, agent mode, cloud agent, CLI, code review), offers and credit-based billing, activation in VS Code, models and personal keys, customization via instruction files, best practices and alternatives; refers to the Visual Studio Code course for details.
- [[Forge de Mistral]] — Trend note on Forge, the direction announced by Mistral AI in March 2026 for enterprise AI usage.
- [[LLM en local]] — Procedure for running a large language model on your own machine in 2026: vocabulary (open weights, quantization, GGUF, context), memory sizing, model and license selection, Ollama, llama.cpp, LM Studio, and vLLM, OpenAI-compatible API, structured outputs, connecting a client or RAG, measurement, security, and troubleshooting.
- [[NotebookLM]] — Note on NotebookLM, renamed Gemini Notebook in July 2026: a Google-managed RAG strictly anchored to provided documents and citing sources, with its output formats, quotas, structural limitations, and implications for confidentiality.
- [[Outils IA]] — Overview (August 2026) of generative AI tools by need — assistants, code, images, video, voice, and music, transcription, document search, agents, local execution — with the status of tools listed in 2023, points of vigilance (copyright, AI Act, detectors, cost, data), and references to detailed notes in the vault.

## Digitization and Documentation

- [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] — Design of a complete and local pipeline for digitization, OCR, Markdown conversion, translation, and RAG indexing to build a queryable personal library.
- [[National Emergency Library]] — Note on the Internet Archive's National Emergency Library (2020) and its successors: principle of controlled digital lending, actual lending mechanism and locks, full timeline of the Hachette v. Internet Archive lawsuit up to the removal of 500,000 titles (2024), scope in Europe and France (PNB), comparison with licensed lending, and lessons for AI corpora.
- [[Taille des bibliothèques]] — Collection of sourced statistics (2025) and historical benchmarks on the size of major libraries, from Assurbanipal to the BnF, the Library of Congress, and Europeana, including "sulfurous" digital libraries.

## Systems and Administration

- [[F-Droid et Termux]] — Procedure for installing a Linux development environment on Android in 2026: F-Droid (free store, repositories, alternatives), Termux (official F-Droid and GitHub sources, differences from Google Play version, versions 0.118.3 and 0.119 beta), step-by-step installation, initial configuration (pkg, storage, SSH, Python, git), TUR repository and code-server for VS Code, limitations of Android 12 to 16, and Google's announced developer verification.

## Networks and Security

- [[Chiffrement côté navigateur]] — Idea for browser-side end-to-end encryption to transmit an identity document to verifiers without exposing it to the portal: threat model, 2026 building blocks (Web Crypto API, age, libsodium, OpenPGP.js), hybrid multi-recipient architecture with tested examples, limitations (XSS, key loss, metadata), GDPR framework, and alternative via identity attestations (European wallet).
- [[Crash github et publication de clé]] — Experience report on a failed server migration that accidentally published a key on GitHub.

## Programming

- [[AirFlow]] — Apache Airflow 3 (2026) guide: what Airflow orchestrates and when to use it, what's changed in version 3 (Task SDK, execution API, React interface, DAG versioning, assets, event-driven scheduling), concepts, architecture, installation, example of a TaskFlow DAG execution, best practices, and migration from Airflow 2.
- [[Modèles climatiques]] — Climate models from a computing perspective (2026): corrected timeline of models and machines (ENIAC, Manabe, Cray-1, exascale), how a climate model works, CMIP6 and CMIP7 intercomparison projects (GIEC AR7 Assessment Fast Track), machine learning models (AIFS operational at ECMWF), accessing CMIP data in Python with xarray and intake-esm (executed example), and French research highlights.
- [[PyPdf]] — Extracting text, metadata, tables, and JSON structures from PDFs in Python in 2026: pypdf (successor to PyPDF2), pdfplumber, PyMuPDF, pypdfium2, docling, and marker; distinguishing native PDF from scanned PDF; tested examples, pitfalls, and licenses.
- [[Python GMail]] — Procedure for reading, archiving, and sending Gmail emails from Python in 2026: application password with IMAP/SMTP or OAuth 2.0 with the Gmail API, searching by subject and date, saving messages and attachments, secret management, and common pitfalls.

## Web development

- [[Migration Plone 5.2 python 2.7 vers 3]] — Translation and adaptation of the Plone community documentation on debugging ZODB (zodbverify, fsoids, broken objects, POSKeyError) and migrating Plone 5.2 from Python 2.7 to Python 3, updated in 2026 with version status (end of life for Plone 5.2, Plone 6.2), common tools, and the recommended migration path to Plone 6.
- [[Présentation Nova-Ideo]] — Presentation of Nova-Ideo, open-source software for participatory democracy stemming from Amen Souissi's CIFRE thesis at Ecréall (2013), its method for generating portals from business processes, deployments (KuneAgi for Cosmopolitical cooperative, Engie), and its status in 2026: taken over by Logikascium and currently being modernized.
- [[Ressources pour le web]] — Free or open resources for styling a site or mockup (August 2026 status): substitute logos, illustrations, icons, fonts, colors, image editing, device mockups, and maps; license checks required, shortened links from 2023 resolved or flagged.
- [[Solutions de VR]] — Overview (August 2026) of web-based virtual and augmented reality solutions: WebXR standards and compatible browsers, three.js, Babylon.js, A-Frame, and PlayCanvas engines, social worlds (Hubs Community Edition, Hyperfy, Voxels), glTF and USDZ formats, headsets, and updates on links shared in 2023.

## Software engineering

- [[DevOps Project Manager]] — Brief guide on the role of DevOps Project Manager and its scope.
- [[UML pour Visual code]] — Procedure for modeling in UML in Visual Studio Code in 2026 without writing an extension: PlantUML and Mermaid textual diagrams with their extensions and rendering (Java, Graphviz, or PlantUML server), diagrams drawn with Draw.io and Excalidraw, generating class diagrams from Python code with pyreverse (executed example), and transitioning to the model with pyecore.

## Data and semantic web

- [[LibGen]] — Guide on Library Genesis (LibGen) and its status in 2026 — publishers' lawsuit, domain seizures, role in AI training disputes — then reformulation of the 2023 exercise "share of French works under copyright" into an open data exercise: public domain rules in France, verified SPARQL queries on data.bnf.fr and Wikidata, Python script.
- [[SPARQL et RDF]] — Guide on RDF and SPARQL in 2026: triple model, IRIs, literals, vocabularies (RDFS, FOAF, Dublin Core, schema.org), Turtle, JSON-LD, and N-Triples syntaxes, SELECT, ASK, CONSTRUCT, UPDATE query forms with examples executed in rdflib, SHACL validation, querying Wikidata and data.bnf.fr, repositories (Jena/Fuseki, Oxigraph, GraphDB, Virtuoso), RDF 1.2 and SPARQL 1.2 status at W3C, and links with Solid.

## History and computer hardware

- [[Comparaison de l'assembleur RISC-V avec celui du Motorola 68000]] — Technical comparison between the modular and open RISC-V ISA and the Motorola 68000 instruction set: modularity, pipelining, multitasking, compression, multi-core.
- [[Microsoft]] — Translation of an article on the role of Bill Gates' parents in Microsoft's history.
- [[Émulation jeux d'arcade]] — Capture of a video reference on arcade game emulation techniques.

## Languages and linguistics

- [[Analyse sémantique]] — Transcription of a conversation with ChatGPT on semantic analysis.
