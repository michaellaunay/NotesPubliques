---
schema_version: 1
uid: 01M02JG1VDMBNHH6MNPZ7P3PGD
titre: Local LLM
aliases:
- Liens LLM
- Faire tourner un LLM en local
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- intelligence-artificielle
- llm
- llama-cpp
- ollama
- inference-locale
resume: 'Procedure for running a large language model on your own machine in 2026: vocabulary (open weights, quantization, GGUF, context), memory sizing, model selection and licensing, Ollama, llama.cpp, LM Studio, and vLLM, OpenAI-compatible API, structured outputs, connecting a client or a RAG, metrics, security, and troubleshooting.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-02-29
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VDEEXGCN08Z7BGZ7ZK
empreinte_source: 19d8179da1626a419e5f8f09cc9d8e20
---
# Local LLM

> [!abstract] Objective
> Run a large language model **on your own machine** without relying on a remote API: understand what limits feasibility (memory, quantization, context), choose a model and its license, run it with Ollama or llama.cpp, expose it via an OpenAI-compatible API to connect a client, editor, or [[RAG]], measure the results, and do so without exposing your machine or data.

> [!info] Note status
> Verified on August 29, 2026: Ollama 0.33, llama.cpp build b10xxx (`ggml-org/llama.cpp`), Hugging Face `hf` CLI. This note replaces the "Vincent's procedure" from February 2024 (models from TheBloke, binary `main`, option `LLAMA_CUBLAS`), which no longer works as-is; the old version remains in the Git history.

See also: [[LLM]] (what a language model is), [[RAG]] (using it on your documents), [[Les transformers]], [[Docker]], [[Visual studio code]], [[Travailler avec Claude]].

# Table of Contents

1. Why run an LLM locally
2. Minimal vocabulary
3. Sizing: memory, quantization, and context
4. Choosing a model in 2026
5. Path 1 — Ollama
6. Path 2 — llama.cpp
7. Path 3 — LM Studio, vLLM, MLX, and other engines
8. Connecting a client: SDK, editor, web interface, RAG
9. Structured outputs and tool calls
10. Measuring: speed and quality
11. Security, privacy, and licenses
12. Troubleshooting
13. Cheat sheet
14. Sources

# 1. Why run an LLM locally

- **Privacy**: documents, code, and prompts never leave the machine — a common requirement for patient, student, client data, or private code repositories ([[Règlement Général sur la Protection des Données (RGPD)]]).
- **Cost and availability**: no token billing, no quotas, offline operation; a properly sized workstation suffices for summarization, classification, code generation, writing assistant, or team RAG.
- **Control**: choice of model, version, sampling parameters, conversation template; reproducibility of a pedagogical experiment.
- **Learning**: nothing beats, for understanding the course [[LLM]], seeing a 4-billion-parameter model fit in 3 GB and respond at 30 tokens per second on a laptop.

In return: open-weight models still lag behind the best closed models in long reasoning, advanced multimodal, and tool call reliability; hardware limits model size, hence quality; and "local" does not mean "secure" (Chapter 11).

What has changed since 2024: community quantization repositories have evolved (TheBloke has been inactive since early 2024; editors now publish GGUF themselves or go through `unsloth`, `bartowski`, `ggml-org`), `llama.cpp` has reorganized its binaries (`llama-cli`, `llama-server`) and compilation options (`GGML_CUDA`), Ollama has become the mainstream entry point, **Mixture of Experts** (MoE) models have made 20- to 120-billion-parameter models accessible on a single machine, and the conversation format is now carried by the model itself (embedded Jinja template in the GGUF) rather than being typed manually (`[INST] … [/INST]`).

# 2. Minimal vocabulary

- **Open-source weights** : "open-source weights" means that the model parameters are downloadable; the training data and code are generally not. The license determines what you can do with them (Chapter 11).
- **Parameters** : the size of the model (4B, 8B, 27B, 70B…). For a **MoE** model, distinguish between **total** parameters (what needs to be loaded into memory) and **active** parameters per token (which determines speed): Gemma 4 26B-A4B, gpt-oss 120B (≈ 5B active), Qwen3 30B-A3B.
- **Quantization** : reducing the precision of weights (16 bits → 8, 6, 5, 4 bits or less) to fit in memory, at the cost of a slight quality loss. The variants `Q4_K_M`, `Q5_K_M`, `Q6_K`, `Q8_0`, `IQ4_XS` refer to different quantization schemes.
- **GGUF** : the file format of `llama.cpp` (quantized weights, vocabulary, conversation template, metadata), also read by Ollama, LM Studio, Jan, etc.
- **Context** : the maximum number of tokens (prompt + response) the model processes; its working memory, the **KV cache**, grows with it.
- **Prefill and generation** : prompt processing (*prefill*) is parallel and fast on GPU; generation is sequential, one token at a time, and limited by memory bandwidth.
- **Tokens per second** : the speed measurement; below 5 to 10 tokens/s, interactive use becomes cumbersome.
- **Reasoning models** : trained to "think" before responding (DeepSeek-R1, Magistral, gpt-oss, Qwen3 in *thinking* mode); better on multi-step problems, slower, and more verbose.

# 3. Sizing: Memory, Quantization, and Context

## 3.1 The Three-Step Memory Rule

A quantized model occupies approximately its file size in memory, plus the KV cache:

```text
mémoire ≈ paramètres × bits / 8   +   cache KV (∝ contexte × couches × dimension)
```

Order of magnitude for `Q4_K_M` (weights only, expect 1 to 4 GB more for context):

| Model | Q4_K_M File Size | Typical Machine |
|---|---|---|
| 1-4B (Gemma 4 E4B, Qwen3 4B, Llama 3.2 3B) | 1-3 GB | portable without GPU, Raspberry Pi 5 for smallest |
| 7-9B (Qwen3 8B, Llama 3.1 8B, Mistral 7B) | 5-6 GB | 8 GB GPU, Mac 16 GB |
| 12-14B (Gemma 3 12B, Phi-4) | 8-9 GB | 12-16 GB GPU, Mac 24 GB |
| 24-32B (Mistral Small 3.x, Gemma 3 27B, Qwen3 32B, Qwen3-Coder 30B-A3B) | 15-20 GB | 24 GB GPU (RTX 3090/4090/5090), Mac 32-48 GB |
| 70B (Llama 3.3 70B) | 40-43 GB | 2 × 24 GB GPU, Mac 64 GB |
| gpt-oss 120B (MoE, MXFP4) | ≈ 63 GB | Mac 96-128 GB, 80 GB GPU, PC 128 GB RAM with partial offloading |

On a Mac with unified memory or a Ryzen AI MAX PC, GPU and CPU share the same memory: this is what makes 70B to 120B parameter models accessible outside data centers.

## 3.2 Choosing Quantization

- `Q4_K_M` : the default trade-off; minimal quality loss for models ≥ 7B.
- `Q5_K_M` / `Q6_K` : preferred if memory allows, especially for small models (≤ 8B), which are more sensitive to quantization.
- `Q8_0` : nearly lossless, twice as large as Q4.
- `IQ3_*`, `IQ2_*` : for fitting large models into small memory; quality drops significantly below 3 bits.
- `MXFP4` : native format of gpt-oss; do not re-quantize.

Practical rule: **a larger model in Q4 almost always beats a smaller model in Q8**.

## 3.3 Context is Expensive

The KV cache of an 8B model in 16 bits weighs about 0.5 GB for 4,000 tokens and several gigabytes at 32,000. Three levers:

- request only the necessary context (`-c 8192` instead of the model's maximum value);
- quantize the KV cache to 8 bits (`--cache-type-k q8_0 --cache-type-v q8_0` with llama.cpp; 8 bits default in Ollama since 2026);
- enable flash attention (`-fa on`), which reduces memory and speeds up long contexts.

## 3.4 CPU, GPU, or Both

`llama.cpp` and Ollama know how to distribute layers between GPU and CPU (**offloading**, `-ngl`). A model that exceeds GPU memory will still run, but at the speed of system RAM; it's better to use more aggressive quantization or a MoE model, where only the active experts work on each token.

# 4. Choosing a Model in 2026

## 4.1 Open-Weight Families

The landscape changes every month; as of August 2026, the families to know are as follows (check the current version on Hugging Face or in the Ollama library):

| Family (Publisher) | Typical Sizes | License | Use Case |
|---|---|---|---|
| **Qwen 3.x** (Alibaba) | 0.6B → 235B, MoE 30B-A3B, Coder, Embedding variants | Apache 2.0 | Multilingual general-purpose, default reference; excellent at code |
| **Gemma 4 / Gemma 3** (Google) | E2B, E4B, 12B, 27B, MoE 26B-A4B | Apache 2.0 (Gemma 4), Gemma terms (3) | Multimodal, excellent quality-to-size ratio, tool calls |
| **gpt-oss** (OpenAI) | 20B, 120B (MoE) | Apache 2.0 | Reasoning; the 20B fits in 16 GB |
| **Mistral Small 3.x / Magistral / Devstral** (Mistral AI) | 24B; Ministral 3-8B | Apache 2.0 | European assistant, reasoning (Magistral), code agents (Devstral) |
| **Llama 3.x / Llama 4** (Meta) | 1B → 70B; Scout/Maverick (MoE) | Meta Community License | Very large ecosystem; restrictions (700M users, EU multimodal clauses) |
| **DeepSeek R1 / V4** (DeepSeek) | Distilled 1.5B → 70B; V4 very large | MIT | Reasoning and mathematics |
| **GLM-5.x** (Zhipu), **Kimi K2.x** (Moonshot), **Nemotron 3.x** (NVIDIA) | 30B-A3B → very large | MIT / proprietary licenses | Agents and code; Nemotron 3.5 Lightning targets "always active" agents |
| **Phi-4** (Microsoft) | 4B, 14B | MIT | Efficient small dense models |

**Embedding models** for RAG: `nomic-embed-text`, `bge-m3` (multilingual), `Qwen3-Embedding`. **Vision models**: Gemma 4, Qwen3-VL, Mistral Small 3.x, Llama 4.

## 4.2 Selection Method

1. **Hardware first**: The largest size that comfortably fits (Chapter 3), not the largest that loads.
2. **Task**: Code → Qwen3-Coder or Devstral; reasoning → gpt-oss, Magistral, DeepSeek-R1; multilingual and French → Qwen3, Mistral, Gemma; multimodal → Gemma 4, Qwen3-VL.
3. **License**: Apache 2.0 and MIT for a product; read Meta and Gemma terms before distribution.
4. **Test** on your own prompts before deciding (Chapter 10); a public ranking doesn't replace ten real cases.

## 4.3 Where to Download

- **Ollama Library** (`ollama pull nom:tag`): The simplest option, with quantization chosen by the library.
- **Hugging Face**: Search for `<modèle> GGUF`; repositories `ggml-org`, `unsloth`, and `bartowski` publish reliable and well-documented quantizations. Download via the official CLI:

```bash
python -m pip install -U huggingface_hub
hf download unsloth/Qwen3-8B-GGUF --include "*Q4_K_M*" --local-dir ~/modeles
```

- **Conversion**: Only if a model exists only in `safetensors` (`convert_hf_to_gguf.py` from llama.cpp, then `llama-quantize`).

# 5. Path 1 — Ollama

Ollama wraps llama.cpp (and, on Apple Silicon, an MLX engine) into a local service with a model library, cache, and two APIs: its own and an OpenAI-compatible API. It's the recommended entry point for beginners and teams.

## 5.1 Installation

```bash
curl -fsSL https://ollama.com/install.sh | sh    # Linux ; paquets macOS et Windows sur ollama.com
ollama --version
systemctl status ollama                          # service systemd créé par l'installateur
```

With [[Docker]] and an NVIDIA GPU (NVIDIA Container Toolkit installed):

```bash
docker run -d --gpus all -v ollama:/root/.ollama -p 127.0.0.1:11434:11434 --name ollama ollama/ollama
```

## 5.2 Usage

```bash
ollama pull qwen3:8b               # télécharger sans lancer
ollama run gemma4:e4b              # télécharger si besoin, puis dialoguer
ollama run gpt-oss:20b "Explique le cache KV en trois phrases."
ollama ls                          # modèles présents
ollama show qwen3:8b               # architecture, contexte, quantification, licence, gabarit
ollama ps                          # modèles chargés en mémoire, part GPU/CPU
ollama rm gemma3:4b
```

In the chat, `/set parameter num_ctx 16384` changes the context, `/set parameter temperature 0.2` adjusts sampling, `/show info` shows the model, `/bye` exits. `ollama run --verbose …` displays tokens per second for each response.

Since version 0.32 (July 2026), the command `ollama` alone opens an interactive agent (chat, code, web search); `ollama launch <outil>` configures third-party tools (Claude Code, Cline, OpenClaw, Hermes…) in one command to use the local model.

## 5.3 The API

The service listens on `http://127.0.0.1:11434`:

```bash
# API native
curl http://127.0.0.1:11434/api/generate -d '{"model": "qwen3:8b", "prompt": "Bonjour", "stream": false}'

# API compatible OpenAI
curl http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen3:8b", "messages": [{"role": "user", "content": "Bonjour"}]}'
```

Useful variables (in `/etc/systemd/system/ollama.service.d/override.conf` or environment):

| Variable | Role |
|---|---|
| `OLLAMA_HOST=127.0.0.1:11434` | listening address; do not set `0.0.0.0` without an authenticated reverse proxy |
| `OLLAMA_MODELS=/data/ollama` | directory for models |
| `OLLAMA_KEEP_ALIVE=30m` | duration models stay in memory |
| `OLLAMA_NUM_PARALLEL=2` | concurrent requests per model |
| `OLLAMA_MAX_LOADED_MODELS=2` | models loaded simultaneously |
| `OLLAMA_NO_CLOUD=1` | disables "cloud" models and calls to ollama.com |

## 5.4 Customize with a Modelfile

```text
FROM qwen3:8b
PARAMETER temperature 0.2
PARAMETER num_ctx 16384
SYSTEM """Tu es un assistant de relecture de code Python. Réponds en français, en citant les lignes."""
```

```bash
ollama create relecteur -f Modelfile
ollama run relecteur
```

A Modelfile can also start from a local GGUF file (`FROM ./mon-modele-Q4_K_M.gguf`) or import a LoRA adapter (`ADAPTER`).

# 6. Way 2 — llama.cpp

`llama.cpp` (repository `ggml-org/llama.cpp`) is the underlying engine of Ollama, LM Studio, and many others; using it directly gives access to all inference parameters, grammars, benchmarks, and quantization.

## 6.1 Obtain binaries

Precompiled binaries on GitHub *releases* page (CPU, CUDA, Vulkan, Metal), Docker images `ghcr.io/ggml-org/llama.cpp` (`:server`, `:server-cuda`, `:server-vulkan`, `:full-cuda`), or compilation:

```bash
sudo apt install build-essential cmake git
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp

cmake -B build -DCMAKE_BUILD_TYPE=Release                    # CPU (AVX2/AVX-512 détectés)
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release     # NVIDIA : CUDA Toolkit requis
cmake -B build -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release   # GPU AMD/Intel/NVIDIA via Vulkan
cmake -B build -DGGML_HIP=ON -DCMAKE_BUILD_TYPE=Release      # AMD ROCm
cmake --build build --config Release -j "$(nproc)"

ls build/bin/                                                # llama-cli, llama-server, llama-bench, llama-quantize...
```

On macOS, Metal is enabled by default. Pin a build tag (`git checkout b10437`) in a deployment: options change between builds.

## 6.2 Chat and serve

```bash
# télécharge le GGUF depuis Hugging Face (cache ~/.cache/llama.cpp) et lance le dialogue
./build/bin/llama-cli -hf ggml-org/gemma-3-1b-it-GGUF -ngl 99

# fichier local, tout sur GPU, contexte 16k, attention flash, cache KV 8 bits
./build/bin/llama-cli -m ~/modeles/Qwen3-8B-Q4_K_M.gguf -ngl 99 -c 16384 -fa on \
    --cache-type-k q8_0 --cache-type-v q8_0

# serveur compatible OpenAI (port 8080, interface Web incluse sur /)
./build/bin/llama-server -m ~/modeles/Qwen3-8B-Q4_K_M.gguf -ngl 99 -c 16384 -fa on \
    --host 127.0.0.1 --port 8080 --api-key "$(cat ~/.llama-key)" --jinja -np 2
```

Key options to know: `-ngl N` (GPU layers, `99` = all), `-c N` (context), `-fa on` (flash attention), `-t N` (CPU threads), `--jinja` (uses the built-in conversation template, required for tool calls), `-np N` (parallel requests), `--api-key`, `--embeddings` (embeddings mode), `--reasoning-format` (separate a model's "reasoning" from its "thought").

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Authorization: Bearer $(cat ~/.llama-key)" -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Bonjour"}], "max_tokens": 200}'
```

## 6.3 Benchmarker and quantifier

```bash
./build/bin/llama-bench -m ~/modeles/Qwen3-8B-Q4_K_M.gguf -ngl 99 -p 512 -n 128
./build/bin/llama-quantize ~/modeles/Qwen3-8B-F16.gguf ~/modeles/Qwen3-8B-Q5_K_M.gguf Q5_K_M
```

`llama-bench` separates prefill speed (`pp512`) and generation speed (`tg128`); this is the metric to report when comparing two quantizations or two machines.

# 7. Way 3 — LM Studio, vLLM, MLX, and other engines

| Tool | For whom | Key points |
|---|---|---|
| **LM Studio** | workstation, exploration, Windows/macOS/Linux | GUI, GGUF search (and MLX on Mac), OpenAI-compatible server on port 1234, CLI `lms`, headless mode |
| **vLLM** | shared GPU server, production | high throughput (*PagedAttention*, continuous batch processing), unquantized or AWQ/GPTQ/FP8 weights, OpenAI API, `vllm serve <modèle>`; requires dedicated GPU |
| **MLX** (Apple) | Apple Silicon Macs | native engine, often significantly faster than llama.cpp on Mac; used by Ollama (since 0.19) and LM Studio; `mlx-lm` in Python |
| **SGLang**, **TensorRT-LLM** | specialized production | alternatives to vLLM, focused on throughput and NVIDIA hardware |
| **Jan**, **GPT4All**, **koboldcpp** | personal use | interfaces on top of llama.cpp |
| **`llm`** (Simon Willison) | command line, scripts | `pipx install llm` then `llm install llm-ollama`; logs prompts and responses in SQLite, useful for Lab |

Simple rule: **Ollama for it to work, llama.cpp for controlling how it works, vLLM when multiple users share a GPU.**

# 8. Connect a client: SDK, editor, web interface, RAG

All these paths expose the same OpenAI-compatible API; a client only needs a base URL and a model name.

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:11434/v1", api_key="ollama")  # ou :8080/v1 pour llama-server

reponse = client.chat.completions.create(
    model="qwen3:8b",
    messages=[
        {"role": "system", "content": "Tu réponds en français, brièvement."},
        {"role": "user", "content": "Qu'est-ce que la quantification d'un modèle ?"},
    ],
    temperature=0.2,
)
print(reponse.choices[0].message.content)
```

- **Editor**: In [[Visual studio code]], the Continue and Copilot Chat extensions (Ollama provider) accept a local model; reserve code models (Qwen3-Coder, Devstral) for completion.
- **Web Interface**: Open WebUI (`docker run -d -p 127.0.0.1:3000:8080 -v open-webui:/app/backend/data --add-host=host.docker.internal:host-gateway ghcr.io/open-webui/open-webui:main`) offers chat, history, documents, and accounts on top of Ollama.
- **Obsidian**: Assistant plugins accept an OpenAI-compatible URL; see course [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA]].
- **RAG**: A local embeddings model (`ollama pull nomic-embed-text` followed by `/api/embed`, or `llama-server --embeddings`) and a generation model suffice for the course pipeline [[RAG]]; the document chain is described in [[Chaîne complète de numérisation OCR Markdown traduction RAG local]].

# 9. Structured Outputs and Tool Calls

Obtaining valid JSON was, in 2024, the domain of GBNF grammars; it is now integrated into APIs.

```bash
# Ollama : format JSON contraint par un schéma
curl http://127.0.0.1:11434/api/chat -d '{
  "model": "qwen3:8b",
  "messages": [{"role": "user", "content": "Ada Lovelace, née en 1815, mathématicienne."}],
  "format": {"type": "object", "properties": {"nom": {"type": "string"}, "annee": {"type": "integer"}}, "required": ["nom", "annee"]},
  "stream": false
}'
```

With `llama-server`, the OpenAI field `response_format` (`{"type": "json_schema", "json_schema": {...}}`) is translated into grammar; `llama-cli --grammar-file grammars/json.gbnf` remains available to constrain any syntax.

**Tool calls** (*function calling*) work with models trained for this purpose (Qwen3, Gemma 4, gpt-oss, Mistral Small, Llama 3.x/4): pass `tools` in the request, trigger `llama-server` with `--jinja`. Their reliability locally has improved significantly by 2026 but remains lower than closed models: always validate arguments before executing anything.

# 10. Measuring: Speed and Quality

- **Speed**: `llama-bench`, `ollama run --verbose`, or Ollama API fields `eval_count`/`eval_duration`. Report prefilling and generation separately, and specify context, quantization, and hardware.
- **Quality**: Build a set of 10 to 30 representative prompts with expected responses, run at `temperature 0` and `seed` fixed, compare models and quantizations; `llama-perplexity` for the effect of quantization on a reference text; `lm-evaluation-harness` for public test sets.
- **Limitations of rankings**: Public scores are sensitive to contamination and templates; they guide initial selection but do not replace testing on your own cases.

# 11. Security, Privacy, and Licenses

- **Exposure**: Link servers to `127.0.0.1`; for network access, use a reverse proxy with TLS and authentication (`--api-key` for llama-server; Ollama does not authenticate). An open inference server on the internet is found and used within hours.
- **Local does not immunize against prompt injection**: A document indexed in a RAG or a page read by an agent may contain instructions; wrap tool calls (Chapter 9) and never grant an agent more permissions than the user.
- **Telemetry and cloud**: Ollama offers "cloud" models and a web-searching agent; `OLLAMA_NO_CLOUD=1` disables these if organizational policy requires. Similarly check options in graphical interfaces.
- **Licenses**: Apache 2.0 (Qwen3, Gemma 4, gpt-oss, Mistral) and MIT (DeepSeek, Phi-4, GLM) permit commercial use; Meta's license caps large-scale usage and excludes certain multimodal uses in the EU; Gemma 3's terms impose usage policies. Keep the license alongside the model file.
- **Training data and bias**: An open-weight model is not necessarily auditable; document model, version, and quantization in all published results (see also [[Droits d'auteur]]).
- **Resources**: An inference GPU consumes 200 to 450 W under load; `ollama ps` and `nvidia-smi` show what is loaded; unload unused models (`OLLAMA_KEEP_ALIVE`).

# 12. Troubleshooting

| Symptom | Likely Cause | Solution |
|---|---|---|
| `out of memory` on load | model or context too large | smaller quantization, `-c` reduced, 8-bit KV cache, `-ngl` partial |
| Very slow despite GPU being present | running on CPU | startup log: `CUDA`/`Metal` detected? driver and CUDA Toolkit consistent (`nvidia-smi`), binary compiled with correct backend |
| Inconsistent responses, strange tags | wrong conversation template | model `instruct`/`it` and not `base`; `--jinja`; recent GGUF |
| Response cuts off abruptly | context reached | increase `-c` / `num_ctx`, reduce prompt |
| `port already in use` | another instance running | `ollama ps`, `ss -ltnp` |
| Poor quality | undersized or over-quantized model | larger model in Q4 rather than smaller in Q8; compare on your prompt set |
| Model not found in Ollama | incorrect tag | `ollama search` on ollama.com/library, `ollama show` for variants |

# 13. Cheat Sheet

| Need | Command |
|---|---|
| Install Ollama | `curl -fsSL https://ollama.com/install.sh \| sh` |
| Download, run, list, inspect | `ollama pull`, `ollama run`, `ollama ls`, `ollama show` |
| Loaded models, GPU memory | `ollama ps`, `nvidia-smi` |
| Ollama OpenAI-compatible API | `http://127.0.0.1:11434/v1` |
| Compile llama.cpp (NVIDIA) | `cmake -B build -DGGML_CUDA=ON && cmake --build build --config Release -j` |
| Chat from Hugging Face | `llama-cli -hf ggml-org/<modèle>-GGUF -ngl 99` |
| Serve | `llama-server -m modele.gguf -ngl 99 -c 16384 -fa on --jinja --api-key …` |
| Measure | `llama-bench -m modele.gguf -ngl 99` |
| Quantize | `llama-quantize entree-F16.gguf sortie-Q5_K_M.gguf Q5_K_M` |
| Download a GGUF | `hf download <depot> --include "*Q4_K_M*" --local-dir ~/modeles` |
| Guaranteed JSON output | `format` (Ollama) / `response_format` (llama-server) |

# 14. Sources

- Ollama: <https://ollama.com/>, library <https://ollama.com/library>, repository and release notes <https://github.com/ollama/ollama/releases>
- llama.cpp: <https://github.com/ggml-org/llama.cpp> — `docs/build.md`, `tools/server/README.md`, `grammars/README.md`
- Hugging Face: GGUF documentation <https://huggingface.co/docs/hub/gguf>, CLI `hf` <https://huggingface.co/docs/huggingface_hub/guides/cli>
- LM Studio: <https://lmstudio.ai/docs>
- vLLM: <https://docs.vllm.ai/>
- MLX: <https://github.com/ml-explore/mlx-lm>
- Open WebUI: <https://docs.openwebui.com/>
- `llm`: <https://llm.datasette.io/>
- lm-evaluation-harness: <https://github.com/EleutherAI/lm-evaluation-harness>
- Model cards and licenses: Hugging Face pages for Qwen, Google (Gemma), OpenAI (gpt-oss), Mistral AI, Meta (Llama), DeepSeek
