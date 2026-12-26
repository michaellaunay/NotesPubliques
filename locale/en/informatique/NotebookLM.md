---
schema_version: 1
uid: 01M12TN300THVV2ZBNAHXZ3K5T
titre: NotebookLM
aliases:
- Gemini Notebook
- NotebookLM
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
- veille
themes:
- intelligence-artificielle
- llm
- rag
- gestion-des-connaissances
- outils
- vie-privee
resume: 'Note on NotebookLM, renamed Gemini Notebook in July 2026: a Google-managed RAG, strictly based on the provided documents and citing its sources, with its output formats, quotas, structural limitations, and privacy implications.'
niveau: debutant
prerequis:
- '[[LLM en local]]'
- '[[RAG]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-08-28
date_modification: 2026-08-28
date_verification: 2026-08-28
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M12TN300VHP88G0FBG1RZG9M
empreinte_source: ef50e3f0c32ac5350581c0fd788aac1a
---

# NotebookLM

**NotebookLM** — renamed **Gemini Notebook** in July 2026, but still widely known by its original name — is a Google tool that reverses the usual logic of conversational assistants: instead of responding from its training memory, it works **only** on the documents you provide, citing the exact passage that supports each claim.

In technical terms, it is an [[RAG]] managed: a retrieval-augmented generation system where you don't have to choose the chunking, embedding model, or vector database.

## The principle: document anchoring

```mermaid
flowchart LR
    A["vos sources<br/>PDF, Docs, YouTube,<br/>pages web, audio"] --> B["indexation<br/>par Google"]
    B --> C["question en<br/>langue naturelle"]
    C --> D["réponse<br/>+ citation du passage"]
    D -.vérification.-> A
```

The difference from a generalist assistant comes down to one sentence:

> **If information is missing from your documents, the tool doesn't invent it — it says it doesn't have it.**

This is both its strength and its limitation. The strength: every claim is traceable back to the source passage, significantly reducing the risk of fabricated statements. The limitation: it never fills in gaps in a sparse corpus with what it knows from elsewhere, and it won't search the web unless explicitly given a web page as a source.

## Output formats

Nine generation tools are available from a single corpus. Three deserve to be known.

**The audio summary** (*Audio Overview*) generates a conversation between two synthetic voices discussing the corpus. Available in French since April 2025 and in over eighty languages since September 2025, it offers four formats:

| Format | Duration | Use case |
| --- | --- | --- |
| *Deep Dive* | 15 to 20 min | comprehensive exploration of the corpus |
| *Brief* | under 4 min | the essentials |
| *Critique* | variable | the two voices highlight limitations in the corpus |
| *Debate* | variable | the two voices take opposing positions |

The last two are most interesting for academic use: they do what a summary doesn't, which is to seek out flaws.

**The mind map** produces a tree structure of concepts from the corpus, exportable.

**Study tools** generate revision guides, quizzes, and memory maps from the sources — useful for exam preparation, provided you review what is produced.

Since July 2026, **code execution** has been added, enabling data analysis on the provided sources.

## Quotas

Verified in August 2026, and explicitly subject to change:

| Plan | Sources per notebook | Discussions / day |
| --- | ---: | ---: |
| Free | 50 | 50 |
| Plus | 100 | — |
| Pro | 300 | — |
| Ultra | 500 to 600 | up to 5,000 |

The per-source cap is the same across all public plans: **500,000 words or 200 MB**. Daily quotas reset after twenty-four hours; capacity caps do not reset.

## Structural limitations

These do not disappear with payment, and that's what you should remember before building a workflow around them.

**Notebooks are silos.** No cross-notebook memory or search: a project cannot query the corpus of another notebook. Upgrading to a higher plan increases quotas, but does not merge notebooks.

**Export is incomplete.** What is produced must be exported one item at a time; there is no continuous synchronization to an external system.

**The corpus must be bounded.** The tool is designed for a finite, coherent set of sources — a research dossier, a regulatory corpus, the documents of a project. It is not a knowledge base that grows indefinitely.

**Output quality follows source quality.** A disorganized or sparse corpus produces disorganized or sparse summaries. Anchoring guarantees traceability, not relevance.

## Confidentiality and legal framework

The key point for professional use: **the account used changes the applicable regime.**

A free personal account does not provide the guarantees of an organizational account. For documents containing client, student, or patient data, it is necessary to use an institution's Google Workspace account, where Google states that uploads are neither reviewed nor used for training.

**NotebookLM Enterprise**, hosted in Google Cloud, adds the choice of hosting region, IAM controls, and VPC service perimeter — the elements required for a GDPR impact assessment. See [[Règlement Général sur la Protection des Données (RGPD)]].

A document analysis system used in recruitment, evaluation, or access to a right context also falls under the obligations of the European AI Regulation. While citing sources helps meet the explainability requirement, it does not exempt from any other obligations.

## When to use it, and when not to

**It is well-suited** for a closed corpus that needs to be queried and cited accurately: research files, tenders, regulatory corpora, course preparation from articles, literature reviews. The *Critical* format is particularly useful for testing a corpus before using it.

**It is not well-suited** for monitoring — it has no web access — for creating original content, for a growing document system that spans multiple projects, and for anything that must remain outside a third-party service.

## Relationship with a local OSIA

It is interesting to position it in relation to what is built in the course [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA]].

| | NotebookLM | A local vault RAG |
| --- | --- | --- |
| Setup | immediate | to be built |
| Chunking, embeddings | imposed | chosen and adjustable |
| Scope | a notebook, bounded | the entire vault, filterable |
| Confidentiality filtering | by notebook | by metadata, note by note |
| Sovereignty | data hosted by Google | data hosted locally |
| Cost | flat rate or free | hardware and time |

The two are not mutually exclusive. NotebookLM is excellent for querying a **closed and already established** corpus — the twenty articles of a literature review. A local OSIA is designed for an **open, growing, and heterogeneous** base, where some parts cannot be shared. The latter requires writing what the former provides for free, in exchange for not depending on anyone.
