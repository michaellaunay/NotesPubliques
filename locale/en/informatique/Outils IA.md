---
schema_version: 1
uid: 01M15D1T00QXD35PRH4A38X742
titre: AI Tools
aliases:
- IA pour coder
- IA pour créer des Images
- IAs
- Outils d'IA générative
type: fiche
statut: actif
para: ressource
domaines:
- veille
themes:
- informatique
- intelligence-artificielle
- generation-d-images
- assistance-au-developpement
- llm
- epistemologie
resume: dated August 2026 overview of generative AI tools categorized by need — assistants, code, images, video, voice and music, transcription, document search, agents, local execution — with the status of tools listed in 2023, points of vigilance (copyright, AI Act, detectors, cost, data), and references to detailed notes in the vault.
auteurs:
- Michaël Launay
langue: en
date_creation: 2022-12-29
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M15D1T00ATFJAZ4D1MA56X13
empreinte_source: b08a008c2046e8dbe88c0d18af81dece
---
# AI Tools

> [!abstract] Objective
> Provide a dated overview of generative AI tools useful to developers, educators, or content creators, organized by need rather than product name, with what to verify before adoption. The detailed notes in the vault — [[LLM]], [[LLM en local]], [[Copilot]], [[Travailler avec Claude]], [[NotebookLM]], [[Forge de Mistral]], [[RAG]] — cover each topic in depth; this sheet is the map.

> [!info] Sheet Status
> Compiled on August 29, 2026, merging three 2022-2023 link lists ("AI for Coding," "AI for Image Creation," "AIs"), most of whose entries had disappeared, changed names, or become outdated. Model names change quarterly: this sheet cites families and vendors, and flags what needs rechecking.

See also: [[Droits d'auteur]], [[Hermes Agent]], [[Les transformers]], [[Visual studio code]].

# 1. General-Purpose Assistants

| Vendor | Product | What Sets It Apart |
|---|---|---|
| OpenAI | ChatGPT (GPT-5.x models) | Largest ecosystem: research, images, agents, third-party apps |
| Anthropic | Claude (Sonnet/Opus 4.x) | High quality in writing and code, code agents (Claude Code), file and project support; see [[Travailler avec Claude]] |
| Google | Gemini | Workspace integration, very long contexts, NotebookLM |
| Mistral AI | Le Chat | European player, open-weight models, enterprise offering (see [[Forge de Mistral]]) |
| Perplexity | Perplexity | Web search with citations |
| Open models | Qwen, Gemma, gpt-oss, DeepSeek, Llama… | Run locally: see [[LLM en local]] |

Selection is based on three criteria not visible in rankings: where data goes (terms of use, training exclusion options, enterprise plans), actual usage cost (subscription vs. token billing), and the ability to connect personal documents ([[RAG]]).

# 2. For Coding

This topic has its own sheet: [[Copilot]] for GitHub Copilot and alternatives (Claude Code, Codex, Gemini CLI, Cursor, Cline, Continue), and the course [[Visual studio code]] for instructions, prompt files, agents, and MCP. Three 2022 ideas that evolved differently:

- **Sketch2Code** (mockup → HTML) no longer exists; all assistants now accept screenshots or mockups and generate code, with agents iterating on the rendered result.
- **Generating comments from code** and **documenting an existing project** have become standard agent use cases (instruction files, "document this module" task), including for suggesting language migration — to be validated by tests, never accepted wholesale.
- **Azure Cognitive Services** is now called **Azure AI services**; dedicated services (vision, OCR, speech) remain relevant when a general-purpose model is too expensive or slow.

# 3. Images

| Need | Tools (2026) | Notes |
|---|---|---|
| General public generation | GPT Image (OpenAI), Midjourney, Gemini/Imagen, Adobe Firefly | Firefly claims licensed content training; Midjourney remains the tool of choice for art directors |
| Open-weight models | FLUX (Black Forest Labs), Stable Diffusion 3.5, Qwen-Image | Run locally with ComfyUI or the **Krita AI Diffusion** extension; fine control (ControlNet, LoRA) |
| Retouching and cleanup | Built-in tools in previous tools, Cleanup.pictures, PicWish | "Photo enhancement" from 2023 has become a standard feature in editors |

**DALL·E 2**, cited in 2023, was removed by OpenAI; links from that era to `openai.com/dall-e-2` no longer exist.

# 4. Video, Avatars, 3D

- **Generation**: Veo (Google DeepMind), Kling, Runway, Seedance, Pika, and open-source models like Wan; by 2026, synchronized audio and one-minute-plus shots became common. Sora (OpenAI) has undergone multiple versions and repositioning: verify its current state before citing.
- **Avatars and presenters**: HeyGen, Synthesia, D-ID — for training, internal communication, and dubbing.
- **3D and games**: Leonardo (acquired by Canva in 2024), Meshy, and texture generators; the image-to-3D model conversion has become usable for prototyping.

# 5. Voice, music, transcription

- **Voice**: ElevenLabs (reference), Murf, Play.ht; voice cloning subject to consent and, in the EU, transparency obligations (Chapter 9).
- **Music**: Suno (with Warner agreement ending 2025), Udio, Aiva, Soundraw; review licensing terms before any commercial use.
- **Transcription and subtitles**: Whisper (OpenAI) and its local implementations (`whisper.cpp`, faster-whisper) suffice for most needs offline; Checksub, Fireflies, Supernormal for meeting transcription and summary services.

# 6. Document research and reading

- [[NotebookLM]]: questions about your own sources with citations, audio, and video summaries; the reference for teaching.
- **Perplexity**, **Elicit**, **Consensus**, **Semantic Scholar**: research with sources; always open the cited source, as a citation may be inaccurate.
- **Translation**: DeepL, Google, and LLMs themselves; open-source models translate correctly locally ([[Chaîne complète de numérisation OCR Markdown traduction RAG local]]).

# 7. Agents and automation

Assistants now know how to execute tasks: code agents (Claude Code, Copilot, Codex), browser agents, automations with **n8n** or **Make**, personal agents like [[Hermes Agent]] or OpenClaw. Constant rules: minimal permissions, human validation before irreversible actions, logging, and distrust of content read (prompt injection). Directories like "There's an AI for That" still exist; they catalog, not filter.

# 8. Run locally

For privacy, cost, or pedagogy: Ollama, LM Studio, and llama.cpp for text ([[LLM en local]]), ComfyUI for image and video, `whisper.cpp` for speech. A machine with 16 GB of memory can already run models with 8 to 14 billion parameters.

# 9. Vigilance

- **Copyright**: purely generated works are not protectable (consistent U.S. Copyright Office position, confirmed in 2025; Numerama article from 2023 on Midjourney); training data is subject to lawsuits and agreements (Suno–Warner, press) — see [[Droits d'auteur]].
- **AI Act**: transparency obligations have been in effect since **August 2, 2026**: report generated or manipulated content (deepfakes), machine-readable marking, and inform people interacting with an AI.
- **Content generation detectors** (Originality and others): unreliable, frequent false positives; OpenAI removed its own detector in 2023 for this reason. Do not base sanctions on a score.
- **Data**: anything pasted into an online service may be retained; exclude secrets and personal data, or switch to local processing.
- **Cost**: "unlimited" offers turn into credits (see [[Copilot]]); measure usage.
- **Epistemology**: a language model produces plausible text, not truth; the conference "Artificial Intelligence Does Not Exist" (title of Luc Julia's book) remains a good critical introduction, and the course [[LLM]] explains the mechanism.

# 10. What became of the tools listed in 2023

| Cited in 2022-2023 | In 2026 |
|---|---|
| Sketch2Code, DALL·E 2, Genmo (alpha), tome.app | Disappeared or fully repositioned |
| Runway, Synthesia, D-ID, HeyGen, ElevenLabs, Murf | Still present, now established players |
| Leonardo.ai | Acquired by Canva (2024) |
| Fliki, Play.ht, PicWish, Rytr, Slides AI, Namelix, Aiva, Soundraw, Checksub, Supernormal, Pollinations, Pixela, Phraser, Qoqo, FormulaBot, Tweet Hunter | Mostly exist, but not yet reference points; may require verification |
| theresanaiforthat | Active directory still operational |
| Originality | Detector; see chapter 9 reservations |

# 11. Sources

- OpenAI: <https://openai.com/>, Anthropic: <https://www.anthropic.com/>, Google DeepMind: <https://deepmind.google/>, Mistral AI: <https://mistral.ai/>
- Black Forest Labs (FLUX): <https://bfl.ai/>; Stability AI: <https://stability.ai/>; ComfyUI: <https://www.comfy.org/>
- Krita AI Diffusion: <https://github.com/Acly/krita-ai-diffusion>
- whisper.cpp: <https://github.com/ggml-org/whisper.cpp>
- AI Act, implementation timeline: <https://artificialintelligenceact.eu/implementation-timeline/>
- U.S. Copyright Office, report on AI and copyright: <https://www.copyright.gov/ai/>
- Numerama, Midjourney images and copyright (2023): <https://www.numerama.com/tech/1279732-les-images-generees-par-midjourney-ne-peuvent-pas-etre-protegees-par-copyright.html>
- Conference "Artificial Intelligence Does Not Exist": <https://youtu.be/yuDBSbng_8o>
