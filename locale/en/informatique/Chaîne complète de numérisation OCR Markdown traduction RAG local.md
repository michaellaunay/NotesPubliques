---
schema_version: 1
uid: 01M02JG1VB97G9KTPTD9M7MNYD
titre: Complete Local Chain for Scanning, OCR, Markdown Conversion, Translation, and RAG Indexing
aliases:
- Chaîne de numérisation RAG
- Recadrer les images des livres
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- numerisation
- ocr
- rag
- traduction
- bibliotheques
resume: Design of a complete and local chain for scanning, OCR, Markdown conversion, translation, and RAG indexing to build a queryable personal library.
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-06-09
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VBRYPZZYJDSRMX8X2A
empreinte_source: f00b667c6db2615a76f7e2cd692defba
---
Here is a **complete chain of scanning + OCR + Markdown + translation + local RAG** tailored to my case: scanned paper books, HumbleBundle digital books, two-phase OCR, consolidated Markdown, local translation, AI chunking, local embeddings, and vector database.

Objective: **to build a personal, RAG-queryable library** with source, page, chapter, language, OCR version, and links to original PDFs preserved. Important legal point: for purchased books, stick to personal use, do not bypass DRM, and do not redistribute PDFs or generated Markdown/translations.

---

# 1. Overview of the Chain

General idea:

```text
Livres papier scannés
        ↓
PDF image brut
        ↓
prétraitement image
        ↓
OCR local léger / DeepSeek-OCR
        ↓
détection structure : pages, chapitres, titres
        ↓
OCR haute qualité chapitre par chapitre avec Pixtral / modèle vision Mistral
        ↓
Markdown propre par chapitre
        ↓
contrôle qualité + consolidation
        ↓
traduction locale si nécessaire
        ↓
chunking intelligent
        ↓
embeddings locaux
        ↓
index vectoriel + lexical + métadonnées
        ↓
RAG hybride
```

For HumbleBundle digital books:

```text
PDF / EPUB / MOBI / AZW3 achetés
        ↓
conversion propre en Markdown
        ↓
normalisation
        ↓
traduction locale anglais → français
        ↓
chunking
        ↓
embeddings
        ↓
RAG commun avec les livres scannés
```

Key point: **we must not simply do "PDF → text → chunks"**. We need to preserve the book structure: title, author, chapter, section, page, language, source, OCR version, and possible translation.

---

# 2. Recommended Architecture

Here is a **reproducible pipeline** with intermediate storage at each step.

```text
/data/library/
  raw/
    scanned/
    humblebundle/
  images/
    book_id/
      page_0001.png
      page_0002.png
  ocr_phase1/
    book_id/
      pages.jsonl
      toc_detected.json
  chapters/
    book_id/
      chapter_001/
        pages/
        phase1.txt
        pixtral.md
        metadata.json
  markdown/
    original/
      book_id/
        00_metadata.yaml
        01_chapter.md
        02_chapter.md
    translated_fr/
      book_id/
        00_metadata.yaml
        01_chapter.fr.md
  chunks/
    book_id.jsonl
  embeddings/
  indexes/
  rag/
```

Each step must produce verifiable files. Otherwise, if an OCR makes a mistake, we won't know where the error originated.

---

# 3. Step 1 — Acquisition of Paper Books

## Objective

Obtain a clean image PDF or, better, a series of images per page.

## Recommended Scan

For paper books:

```text
résolution : 300 dpi minimum, 400 dpi si petits caractères ;
format intermédiaire : PNG ou TIFF ;
couleur : niveaux de gris souvent suffisant ;
compression : éviter JPEG trop agressif ;
une page = une image ;
nommage stable : page_0001.png, page_0002.png, etc.
```

If using a flatbed scanner, an enterprise scanner (Canon Image Formula DR-G2110, which includes an application suite for on-the-fly document processing), or a book scanner, the goal is to avoid:

```text
pages courbées ;
ombres au centre ;
inclinaison ;
marges énormes ;
doigts visibles ;
texte coupé ;
double page mal séparée.
```

## Possible Open-Source Tools

| Need | Tool |
| --- | --- |
| Image cleaning | `unpaper` |
| Deskew / rotation / cleaning | `ScanTailor Advanced` |
| Image manipulation | ImageMagick |
| PDF → images | Poppler `pdftoppm` |
| Images → PDF | img2pdf |
| Traditional OCR | OCRmyPDF + Tesseract |
| Advanced OCR/document parsing | PaddleOCR, Docling, Marker |

PaddleOCR 3.0 notably offers PP-OCRv5 for multilingual recognition, PP-StructureV3 for hierarchical document parsing, and PP-ChatOCRv4 for information extraction; the project is presented as open-source and focused on OCR/document parsing. ([arXiv](https://arxiv.org/html/2507.05595v1?utm_source=chatgpt.com "PaddleOCR 3.0 Technical Report"))

---

# 4. Step 2 — Image Preprocessing

Before OCR, pages need to be cleaned.

Suggested pipeline:

```text
PDF brut ou images
        ↓
split pages
        ↓
rotation automatique
        ↓
deskew
        ↓
crop marges
        ↓
dewarp si livre courbé
        ↓
binarisation légère si utile
        ↓
export PNG propre
```

## Tools

```bash
pdftoppm -png -r 300 input.pdf page
```

Then:

```bash
scantailor-cli
unpaper
magick
```

The goal is not to make the image look nice, but to make the text easily readable by OCR.

## Deskew and Crop via Script (OpenCV)

When ScanTailor isn't suitable (e.g., batch processing of page photos in a Python pipeline), cropping can be done in a few lines of OpenCV: isolate the page, clear against a darker background, using Otsu thresholding, take the largest contour, its oriented bounding rectangle, and correct perspective. This script replaces the note "Crop book images" from 2023; it was tested on a page rotated by 7 degrees (restored to within a pixel).

```bash
python -m pip install opencv-python-headless numpy pdf2image     # pdf2image exige poppler-utils
```

```python
"""Redresse et recadre une page de livre photographiée ou scannée de travers (OpenCV)."""
from pathlib import Path

import cv2
import numpy as np


def recadrer_page(chemin_entree: Path, chemin_sortie: Path) -> tuple[int, int]:
    """Détecte le plus grand quadrilatère clair (la page), corrige la perspective et enregistre le résultat."""
    image = cv2.imread(str(chemin_entree))
    gris = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    flou = cv2.GaussianBlur(gris, (5, 5), 0)
    # la page est claire sur un fond plus sombre : seuillage global d'Otsu
    _, masque = cv2.threshold(flou, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
    masque = cv2.morphologyEx(masque, cv2.MORPH_CLOSE, np.ones((15, 15), np.uint8))
    contours, _ = cv2.findContours(masque, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    page = max(contours, key=cv2.contourArea)

    rect = cv2.minAreaRect(page)                       # rectangle orienté englobant
    boite = cv2.boxPoints(rect).astype(np.float32)
    # ordonner les coins : haut-gauche, haut-droit, bas-droit, bas-gauche
    somme = boite.sum(axis=1)
    diff = np.diff(boite, axis=1).ravel()
    coins = np.array([boite[np.argmin(somme)], boite[np.argmin(diff)],
                      boite[np.argmax(somme)], boite[np.argmax(diff)]], dtype=np.float32)
    largeur = int(max(np.linalg.norm(coins[0] - coins[1]), np.linalg.norm(coins[3] - coins[2])))
    hauteur = int(max(np.linalg.norm(coins[0] - coins[3]), np.linalg.norm(coins[1] - coins[2])))
    cible = np.array([[0, 0], [largeur - 1, 0], [largeur - 1, hauteur - 1], [0, hauteur - 1]], dtype=np.float32)
    matrice = cv2.getPerspectiveTransform(coins, cible)
    redressee = cv2.warpPerspective(image, matrice, (largeur, hauteur))
    cv2.imwrite(str(chemin_sortie), redressee)
    return largeur, hauteur


if __name__ == "__main__":
    for entree in sorted(Path("brut").glob("*.png")):
        print(entree.name, recadrer_page(entree, Path("recadre") / entree.name))
```

To start from a PDF, `pdf2image.convert_from_path("livre.pdf", dpi=300)` returns a PIL image per page, to be converted using `cv2.cvtColor(np.array(page), cv2.COLOR_RGB2BGR)` before processing. Limitations: a curved page near the spine requires *dewarping* (ScanTailor or `page-dewarp`), and a double-page must first be split into two (the largest contour would be the double-page).

## Locate Text Lines (Tesseract)

Before multimodal OCR in subsequent steps, Tesseract suffices to locate line positions — useful for splitting a page into zones, detecting headers and page numbers, or measuring preprocessing quality. `image_to_data` returns each word with its bounding box and block, paragraph, and line numbers; it remains to group them:

```bash
sudo apt install tesseract-ocr tesseract-ocr-fra
python -m pip install pytesseract pillow
```

```python
"""Localiser les lignes de texte d'une page avec Tesseract (pytesseract)."""
from collections import defaultdict

import pytesseract
from PIL import Image


def lignes_de_texte(chemin: str, langue: str = "fra"):
    """Renvoie [(texte, (x0, y0, x1, y1))] par ligne, dans l'ordre de lecture."""
    donnees = pytesseract.image_to_data(Image.open(chemin), lang=langue, config="--psm 6",
                                        output_type=pytesseract.Output.DICT)
    lignes = defaultdict(list)
    for i, mot in enumerate(donnees["text"]):
        if mot.strip() and int(donnees["conf"][i]) >= 0:
            cle = (donnees["block_num"][i], donnees["par_num"][i], donnees["line_num"][i])
            lignes[cle].append((donnees["left"][i], donnees["top"][i], donnees["width"][i], donnees["height"][i], mot))
    resultat = []
    for cle in sorted(lignes):
        mots = lignes[cle]
        x0 = min(m[0] for m in mots); y0 = min(m[1] for m in mots)
        x1 = max(m[0] + m[2] for m in mots); y1 = max(m[1] + m[3] for m in mots)
        resultat.append((" ".join(m[4] for m in mots), (x0, y0, x1, y1)))
    return resultat


if __name__ == "__main__":
    for texte, boite in lignes_de_texte("page.png"):
        print(boite, texte)
```

Test page output with three lines: `(64, 68, 582, 106) Le chapitre commence ici.` followed by the next two lines in order. The `--psm 6` mode assumes uniform text block; `--psm 4` is suitable for columns; `--psm 11` for scattered text.

---

# 5. Step 3 — OCR Phase 1: Local, Fast, Book Structure

Propose a first phase with a **small local DeepSeek OCR**. This is relevant if the goal is not yet to obtain the final text, but to detect:

```text
table des matières ;
titres de chapitres ;
numéros de pages ;
pages blanches ;
début / fin de chapitre ;
qualité de scan ;
zones texte ;
images ;
notes ;
index ;
bibliographie.
```

## Possible Models

### Option A — DeepSeek-OCR / DeepSeek-OCR-2

DeepSeek-OCR is available on Hugging Face and can be used via Transformers pipeline `image-text-to-text`; DeepSeek-OCR-2 also exists with the same integration type. ([Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-OCR?utm_source=chatgpt.com "deepseek-ai/DeepSeek-OCR"))

Recommended usage in your pipeline:

```text
DeepSeek-OCR local
        ↓
OCR rapide page par page
        ↓
détection titres / chapitres / TOC
        ↓
production d’un JSON structurel
```

### Option B — DeepSeek-VL2 Tiny/Small

DeepSeek-VL2 is an open-source vision-language model whose announced capabilities include OCR, document understanding, tables, charts, and visual grounding; the family includes Tiny, Small, and full variants. ([Hugging Face](https://huggingface.co/deepseek-ai/deepseek-vl2?utm_source=chatgpt.com "deepseek-ai/deepseek-vl2"))

Recommended usage:

```text
DeepSeek-VL2-Tiny ou Small
        ↓
repérer la structure logique
        ↓
ne pas lui demander l’OCR final complet
```

### Option C — PaddleOCR for Phase 1

PaddleOCR is more traditional, often faster and more reliable for text localization. It is highly suitable for producing an initial OCR and layout layer. ([GitHub](https://github.com/PADDLEPADDLE/PADDLEOCR?utm_source=chatgpt.com "PaddlePaddle/PaddleOCR: Turn any PDF or image ..."))

## Expected Output from Phase 1

I recommend producing a file `pages.jsonl`:

```json
{"page": 1, "type": "cover", "text_sample": "...", "confidence": 0.91}
{"page": 2, "type": "toc", "text_sample": "...", "confidence": 0.88}
{"page": 15, "type": "chapter_start", "title": "Chapter 1 — Introduction", "confidence": 0.93}
{"page": 43, "type": "normal_page", "chapter": 1}
```

Then a `toc_detected.json`:

```json
{
  "book_id": "book_001",
  "title": "Example Book",
  "chapters": [
    {
      "chapter_id": "ch_001",
      "title": "Introduction",
      "start_page": 15,
      "end_page": 42
    },
    {
      "chapter_id": "ch_002",
      "title": "Neural Networks",
      "start_page": 43,
      "end_page": 88
    }
  ]
}
```

This phase mainly serves to **correctly split the book**.

---

# 6. Step 4 — Chapter-Based Splitting

From `toc_detected.json`, we create chapter-based batches.

```text
pages 15–42 → chapter_001
pages 43–88 → chapter_002
...
```

Each chapter must contain:

```text
les images des pages ;
le texte OCR phase 1 ;
les métadonnées ;
les erreurs détectées ;
les bornes de pages.
```

Example:

```text
chapters/book_001/chapter_001/
  page_0015.png
  page_0016.png
  ...
  phase1_ocr.txt
  chapter_metadata.json
```

Why split before Pixtral?

Because we reduce:

```text
le coût ;
le contexte ;
les erreurs de structure ;
les risques de mélange entre chapitres ;
les prompts trop longs.
```

---

# 7. Step 5 — High-Quality OCR with Pixtral

We want to use Pixtral to obtain higher-quality recognition of chapters.
Important point: The official documentation states that **Pixtral Large 24.11** is a multimodal model with a 128k context, but also includes a deprecation date of February 27, 2026, with Mistral Large 3 indicated as the replacement. ([Mistral AI Documentation](https://docs.mistral.ai/models/model-cards/pixtral-large-24-11?utm_source=chatgpt.com "Pixtral Large - Mistral Docs"))

Therefore, we build the architecture with an abstract component:

```text
HighQualityVisionOCRProvider
```

which can point to:

```text
Pixtral si disponible ;
Mistral vision récent ;
Mistral OCR / Document AI ;
autre modèle vision propriétaire ou local.
```

Mistral documents its vision capabilities for analyzing images and visual content, and also refers to Document AI for document parsing/OCR. ([Mistral AI Documentation](https://docs.mistral.ai/studio-api/conversations/vision?utm_source=chatgpt.com "Vision | Mistral Docs"))

## Recommended Pixtral Prompt

For each chapter:

```text
Nous recevons les images des pages d’un chapitre de livre.

Objectif :
- produire une transcription fidèle ;
- conserver les titres, sous-titres, notes, listes, tableaux ;
- ne pas résumer ;
- ne pas moderniser le style ;
- ne pas corriger le fond ;
- produire un Markdown propre ;
- indiquer les incertitudes OCR entre balises [OCR? ...] ;
- conserver les numéros de page sous forme de commentaires HTML.

Format :
---
chapter_title: ...
start_page: ...
end_page: ...
language: ...
ocr_model: pixtral
---

<!-- page: 15 -->

# Titre du chapitre

Texte...
```

## Expected Output

```markdown
---
book_id: book_001
chapter_id: ch_001
title: "Introduction"
source_type: scanned_paper
language: en
ocr_phase1_model: deepseek-ocr
ocr_phase2_model: pixtral
start_page: 15
end_page: 42
---

<!-- page: 15 -->

# Introduction

Texte du chapitre...
```

Keep page comments:

```markdown
<!-- page: 16 -->
```

This is very useful for precise citation in RAG.

---

# 8. Step 6 — OCR Quality Control

Compare Phase 1 and Phase 2.

## Automatic Checks

```text
nombre de pages attendu vs pages traitées ;
détection de pages vides ;
longueur du texte par page ;
présence de titres ;
présence anormale de caractères illisibles ;
taux de lignes très courtes ;
détection de répétitions ;
comparaison phase1 / phase2 ;
vérification des numéros de page ;
vérification des chapitres manquants.
```

## Quality Score Example

```json
{
  "chapter_id": "ch_001",
  "pages_expected": 28,
  "pages_processed": 28,
  "avg_chars_per_page": 2140,
  "suspect_pages": [22, 23],
  "ocr_confidence": "medium",
  "needs_review": true
}
```

## Storing Uncertainties

In Markdown:

```markdown
Le modèle introduit une notion de [OCR? réticularité/régularité] dans le chapitre.
```

Uncertainties should not be hidden.

---

# 9. Step 7 — Converting HumbleBundle Books

We have approximately **62 GB / 3480 books**. This is a large corpus, but not unreasonable for a local RAG if indexing is well done.

Likely formats:

```text
PDF ;
EPUB ;
MOBI ;
AZW3 ;
CBZ/CBR éventuellement ;
fichiers annexes.
```

## Open-Source Tools

| Format                     | Recommended tool                  |
| -------------------------- | --------------------------------- |
| EPUB → Markdown            | Pandoc                            |
| EPUB/MOBI/AZW3 → EPUB/HTML | Calibre `ebook-convert`           |
| PDF text → Markdown        | Marker or Docling                 |
| Complex PDF                | Docling, Marker, PaddleOCR        |
| Images/scans               | OCRmyPDF, PaddleOCR, DeepSeek-OCR |

Marker converts PDFs, images, PPTX, DOCX, XLSX, HTML, and EPUB to Markdown/JSON/chunks/HTML, with image, table, equation, and code block extraction, and the ability to increase accuracy using LLMs. ([GitHub](https://github.com/datalab-to/marker?utm_source=chatgpt.com "datalab-to/marker: Convert PDF to markdown + JSON ..."))

Docling is an open-source tool for preparing documents for generative AI; it handles document parsing, advanced PDFs, tables, formulas, reading order, OCR, and structured export. ([GitHub](https://github.com/docling-project/docling?utm_source=chatgpt.com "docling-project/docling: Get your documents ready for gen AI"))

## Recommended pipeline for HumbleBundle

```text
fichier original
        ↓
détection format
        ↓
si EPUB/MOBI/AZW3 : Calibre/Pandoc
        ↓
si PDF texte : Marker ou Docling
        ↓
si PDF image : OCR pipeline
        ↓
Markdown original anglais
        ↓
normalisation métadonnées
```

## Metadata to extract

```yaml
book_id: humble_000123
title: "..."
author: "..."
publisher: "..."
year: 2021
source: humblebundle
source_format: epub
language_original: en
license_scope: personal_use
conversion_tool: pandoc
```

---

# 10. Step 8 — Local English → French Translation

We want to translate English books using a local model.

We recommend **keeping two versions**:

```text
Markdown original anglais ;
Markdown traduit français.
```

Never replace the original.

## Why keep both?

Because:

```text
la traduction peut contenir des erreurs ;
certains termes techniques sont meilleurs en anglais ;
le RAG peut interroger les deux langues ;
les citations doivent pouvoir revenir à l’original ;
les embeddings multilingues peuvent fonctionner sans tout traduire.
```

## Open-source translation models

### Option A — NLLB-200

NLLB is a multilingual translation model supporting over 200 languages; the checkpoint `nllb-200-distilled-600M` is intended for automatic translation and available on Hugging Face. ([Hugging Face](https://huggingface.co/docs/transformers/en/model_doc/nllb?utm_source=chatgpt.com "NLLB"))

Recommendation:

```text
NLLB-200 distilled 600M
→ rapide, léger, qualité correcte

NLLB-200 1.3B ou 3.3B
→ meilleure qualité, plus lourd
```

For your volume, I would do:

```text
1er passage : NLLB distilled 600M via CTranslate2
contrôle qualité sur échantillon
si livre important : retraduction avec modèle plus gros
```

### Option B — Marian / OPUS-MT

Lighter, very practical, but generally worse than NLLB on diverse corpora.

### Option C — Local instruct LLM

Possible examples:

```text
Qwen2.5 / Qwen3 ;
Mistral local ;
Llama ;
DeepSeek local ;
Aya / Command-R open weights selon disponibilité/licence.
```

But for large-scale translation, a specialized model like NLLB is often more stable and cost-effective.

## Translation strategy

Do not translate RAG chunks one by one. Instead, translate by editorial blocks:

```text
chapitre
  ↓
sections
  ↓
paragraphes
```

Avoid breaking sentences.

Output:

```markdown
---
book_id: humble_000123
chapter_id: ch_004
language_original: en
language: fr
translation_model: nllb-200-distilled-600M
translation_status: automatic_unreviewed
source_markdown: ../original/ch_004.md
---

# Titre traduit

Texte traduit...
```

## Technical glossary

For computer science books, add a non-translation glossary:

```text
kernel ;
thread ;
scheduler ;
embedding ;
retrieval ;
chunk ;
hash ;
runtime ;
framework ;
prompt ;
fine-tuning ;
backpropagation.
```

You can decide:

```text
traduire certains termes ;
garder certains termes anglais ;
mettre la première occurrence en bilingue.
```

Example:

```text
retrieval, ou récupération documentaire
```

---

# 11. Step 9 — Markdown normalization

All books must end up in a common Markdown format.

## Recommended format

```markdown
---
book_id: ...
title: ...
author: ...
source: scanned_paper | humblebundle
language: en | fr
original_language: en
chapter_id: ...
chapter_title: ...
start_page: ...
end_page: ...
conversion_tool: ...
ocr_model: ...
translation_model: ...
---

<!-- page: 123 -->

# Chapitre 4 — Les réseaux de neurones

## 4.1 Introduction

Texte...
```

## Normalization rules

```text
un fichier Markdown par chapitre ;
YAML front matter obligatoire ;
titres hiérarchiques propres ;
pages conservées en commentaires HTML ;
tableaux en Markdown ;
figures décrites ;
notes conservées ;
pas de lignes coupées artificiellement ;
pas d’en-têtes/pieds de page répétitifs ;
encodage UTF-8 ;
liens vers PDF original.
```

---

# 12. Step 10 — Local AI chunking

We recommend a hybrid system to create chunks:

```text
chunking déterministe structurel
+
chunking sémantique local
+
validation par règles
```

## Why not use LLM alone?

Because an LLM can:

```text
couper de manière instable ;
oublier des morceaux ;
résumer au lieu de découper ;
fusionner des sections ;
changer le texte.
```

## Recommended strategy

### Level 1 — Structural splitting

```text
livre → chapitre → section → sous-section
```

Based on Markdown headings.

### Level 2 — Semantic splitting

In overly long sections, the local model proposes boundaries.

Local prompt:

```text
Découpe ce texte en blocs sémantiques cohérents.
Ne reformule pas.
Ne résume pas.
Retourne uniquement les bornes de découpage.
Chaque chunk doit être compréhensible seul.
Taille cible : 500 à 900 tokens.
Overlap logique : 80 à 120 tokens si nécessaire.
```

### Level 3 — Validation

Rules:

```text
chunk min : 150 tokens ;
chunk cible : 500–900 tokens ;
chunk max : 1200 tokens ;
ne pas couper une liste ;
ne pas couper un tableau ;
ne pas séparer un titre de son contenu ;
répéter le chemin hiérarchique dans les métadonnées.
```

## Chunk metadata

Each chunk must have:

```json
{
  "chunk_id": "book_001_ch_003_sec_02_chunk_004",
  "book_id": "book_001",
  "title": "...",
  "author": "...",
  "chapter": "Chapitre 3",
  "section_path": ["Chapitre 3", "3.2 Transformers", "Attention"],
  "language": "fr",
  "original_language": "en",
  "source_type": "humblebundle",
  "page_start": 123,
  "page_end": 126,
  "text": "...",
  "markdown_path": "...",
  "pdf_path": "...",
  "translation_status": "automatic_unreviewed"
}
```

---

# 13. Tokenizer

The tokenizer is used to properly count tokens for:

```text
chunking ;
limites de contexte ;
coût ;
embeddings ;
reranking ;
prompts.
```

## Recommendation

For a multilingual local system, I would separate:

```text
tokenizer de chunking logique ;
tokenizer du modèle d’embedding ;
tokenizer du LLM génératif.
```

### For chunking

Use the Hugging Face tokenizer of the chosen embedding model.

If you choose BGE-M3:

```python
AutoTokenizer.from_pretrained("BAAI/bge-m3")
```

BGE-M3 is based on XLM-RoBERTa according to its Ollama/HF documentation, and it is designed for multilingual and multi-granularity tasks. ([Ollama](https://ollama.com/library/bge-m3?utm_source=chatgpt.com "bge-m3"))

### Why avoid an approximate counter?

Because:

```text
500 mots ≠ 500 tokens ;
français et anglais ne tokenisent pas pareil ;
code, tableaux et formules changent le comptage ;
le modèle d’embedding a sa propre limite.
```

## Recommended parameters

```text
chunk cible : 600–900 tokens ;
overlap : 80–120 tokens ;
chunk max : 1200 tokens ;
sections courtes : ne pas découper ;
tableaux : chunk par bloc logique ;
code : chunk par fonction/classe.
```

---

# 14. Embedding generator

For our case, we need a model:

```text
multilingue anglais/français ;
bon sur documents longs ;
bon en retrieval ;
utilisable localement ;
compatible recherche dense + éventuellement sparse.
```

## Primary Recommendation — BGE-M3

BGE-M3 is an excellent choice for your corpus because it is described as multi-functional, multilingual, and multi-granular; its documentation indicates it supports dense retrieval, lexical matching, and multi-vector interaction. ([Hugging Face](https://huggingface.co/BAAI/bge-m3?utm_source=chatgpt.com "BAAI/bge-m3"))

Why it's suitable:

```text
anglais + français ;
livres techniques ;
recherche dense ;
possibilité sparse / lexical matching ;
documents de tailles variées ;
bon candidat pour RAG local.
```

### Possible Outputs of BGE-M3

```text
dense vector ;
sparse vector ;
multi-vector / ColBERT-like.
```

Recommended Architecture:

```text
BGE-M3 dense embeddings
+
BM25 ou sparse BGE-M3
+
reranker BGE
```

## Open-Source Alternatives

|Model|Usage|
|---|---|
|BGE-M3|primary multilingual choice|
|multilingual-e5-large|excellent multilingual|
|intfloat/e5-large-v2|primarily English|
|jina-embeddings-v3|good multilingual depending on case/license to verify|
|nomic-embed-text|interesting locally|
|sentence-transformers all-MiniLM|fast but less effective|

---

# 15. Vector Database

## Primary Recommendation — Qdrant

Qdrant is open-source, written in Rust, focused on vector and semantic search; its documentation also highlights hybrid search with dense and sparse/BM25 vectors, as well as RRF fusion. ([Qdrant](https://qdrant.tech/?utm_source=chatgpt.com "Qdrant - Vector Search Engine"))

Why Qdrant is suitable:

```text
déploiement Docker simple ;
collections avec métadonnées ;
filtrage puissant ;
HNSW ;
recherche dense ;
support hybrid search ;
payloads JSON ;
scalable ;
bon écosystème Python.
```

## Alternative

|Database|Advantage|
|---|---|
|Qdrant|recommended here|
|Milvus|very scalable, heavier|
|Weaviate|rich, but more opinionated|
|PostgreSQL + pgvector|simple if you want to stay within SQL|
|OpenSearch / Elasticsearch|excellent BM25, also supports vector search|
|LanceDB|simple local option|
|Chroma|simple for prototyping|

For 3480 books, I would choose:

```text
Qdrant pour vecteurs + métadonnées
+
OpenSearch ou Tantivy pour BM25
```

or:

```text
Qdrant seul avec dense + sparse si tu veux simplifier.
```

---

# 16. Semantic Search Algorithm

## Dense Search

Dense search works as follows:

```text
question
   ↓
embedding BGE-M3
   ↓
recherche Approximate Nearest Neighbors
   ↓
top-k chunks proches
```

In Qdrant, vector indexing typically relies on HNSW for approximate nearest neighbor search.

## Lexical Search

For exact terms:

```text
noms d’auteurs ;
titres ;
concepts exacts ;
acronymes ;
code ;
formules ;
références ;
noms propres.
```

Use:

```text
BM25
```

## Hybrid Search

Recommended pipeline:

```text
requête utilisateur
        ↓
query rewriting optionnel
        ↓
recherche dense BGE-M3
        ↓
recherche BM25 / sparse
        ↓
fusion RRF
        ↓
reranking
        ↓
top chunks finaux
```

Qdrant documents the use of hybrid search with dense + sparse vectors using Reciprocal Rank Fusion to combine results. ([Qdrant](https://qdrant.tech/documentation/tutorials-basics/cloud-inference-hybrid-search/?utm_source=chatgpt.com "Hybrid Search Using Qdrant Cloud Inference"))

## Reranker

Use:

```text
BAAI/bge-reranker-v2-m3
```

This model is noted as a lightweight, multilingual reranker that is easy to deploy. ([Hugging Face](https://huggingface.co/BAAI/bge-reranker-v2-m3?utm_source=chatgpt.com "BAAI/bge-reranker-v2-m3"))

Pipeline:

```text
top 80 candidats hybrid search
        ↓
bge-reranker-v2-m3
        ↓
top 8 à 12 chunks
        ↓
LLM de réponse
```

---

# 17. Final RAG Engine

## Components

```text
API FastAPI
Qdrant
OpenSearch ou Tantivy/BM25
serveur d’embedding local
serveur reranker local
LLM local pour réponse
stockage Markdown
stockage PDF originaux
PostgreSQL pour catalogue et jobs
MinIO pour fichiers si besoin
```

## Local Generative LLM

To answer questions:

```text
Qwen2.5 / Qwen3 Instruct
Mistral / Mixtral local
Llama 3.x / 4 open weight selon disponibilité/licence
DeepSeek local
```

Usage:

```text
réponse finale ;
query rewriting ;
chunking assisté ;
résumé de chapitre ;
classification de question ;
contrôle qualité.
```

## Possible Open-Source Frameworks

|Requirement|Tool|
|---|---|
|RAG Orchestration|LlamaIndex|
|More Manual Orchestration|LangChain / LangGraph|
|API|FastAPI|
|Jobs|Celery / Dramatiq / Prefect|
|Catalog|PostgreSQL|
|Files|filesystem or MinIO|
|Monitoring|Prometheus + Grafana|
|Logs|Loki / OpenSearch|
|Local LLM|vLLM, llama.cpp, Ollama|

---

# 18. Recommended Indexing Strategy

I would create multiple collections/indexes.

## Collection 1 — Original Chunks

```text
books_original
```

Contains:

```text
anglais original ;
français OCR original ;
livres papier OCR ;
livres HumbleBundle convertis.
```

## Collection 2 — French Translations

```text
books_translated_fr
```

Contains:

```text
traductions automatiques ;
statut de traduction ;
lien vers original.
```

## Collection 3 — Chapter Summaries

```text
chapter_summaries
```

Contains:

```text
résumé court ;
résumé détaillé ;
concepts clés ;
mots-clés ;
liens vers chunks.
```

## Collection 4 — Entities / Optional Graph

```text
knowledge_graph
```

For:

```text
auteurs ;
concepts ;
livres ;
chapitres ;
technologies ;
relations conceptuelles.
```

---

# 19. Should All Text Be Translated Before Embedding?

You have two possible strategies.

## Strategy A — Translate Everything to French Then Index

Advantage:

```text
réponses françaises plus homogènes ;
recherche utilisateur en français meilleure ;
corpus unifié.
```

Limitation:

```text
coût énorme ;
erreurs de traduction ;
perte de termes techniques ;
temps de calcul important.
```

## Strategy B — Multilingual Original Index + On-Demand Translation

Advantage:

```text
plus rapide à mettre en place ;
conserve l’original ;
BGE-M3 gère le multilingue ;
moins de stockage ;
moins d’erreurs de traduction systématiques.
```

Limitation:

```text
réponse française parfois dépendante d’une source anglaise ;
besoin de traduire les extraits au moment de répondre.
```

## Recommendation

For 3480 books, I would do it in two steps:

```text
Phase 1 :
indexer les originaux anglais + OCR français avec BGE-M3 multilingue.

Phase 2 :
traduire progressivement les livres les plus utiles.

Phase 3 :
indexer aussi les traductions françaises, avec lien vers original.
```

This avoids launching a massive 62 GB translation before having a useful RAG. 

---

# 20. Deduplication and Catalog

With 3480 books, a central catalog is needed.

## PostgreSQL

Tables:

```text
books
chapters
files
ocr_jobs
translation_jobs
chunks
embedding_jobs
quality_reports
```

## Example `books`

```sql
book_id
title
author
source
original_format
language
path_original
path_markdown_original
path_markdown_fr
status
created_at
updated_at
```

## Deduplication

Calculate:

```text
hash du fichier original ;
hash du texte normalisé ;
ISBN si disponible ;
titre + auteur ;
similarité de métadonnées.
```

---

# 21. Complete Mermaid Diagram

```mermaid
flowchart TD
    A[Livres papier] --> B[Scan 300/400 dpi]
    B --> C[PDF image ou images PNG/TIFF]
    C --> D[Prétraitement image<br/>deskew, crop, dewarp, nettoyage]
    D --> E[OCR phase 1 local<br/>DeepSeek-OCR / DeepSeek-VL2 / PaddleOCR]
    E --> F[Détection structure<br/>TOC, chapitres, pages, titres]
    F --> G[Découpage par chapitres]

    G --> H[OCR haute qualité par chapitre<br/>Pixtral / Mistral Vision]
    H --> I[Markdown chapitre original<br/>pages, titres, tableaux, notes]
    I --> J[Contrôle qualité OCR<br/>pages manquantes, incertitudes, diff phase1/phase2]

    K[Livres HumbleBundle<br/>PDF EPUB MOBI AZW3] --> L[Détection format]
    L --> M{Format ?}
    M -->|EPUB/MOBI/AZW3| N[Calibre / Pandoc<br/>conversion Markdown]
    M -->|PDF texte| O[Marker / Docling<br/>PDF vers Markdown]
    M -->|PDF image| D
    N --> P[Markdown original anglais]
    O --> P

    J --> Q[Normalisation Markdown commune]
    P --> Q

    Q --> R{Langue}
    R -->|Anglais| S[Traduction locale EN→FR<br/>NLLB / OPUS-MT / LLM local]
    R -->|Français| T[Conserver original]
    S --> U[Markdown traduit FR<br/>lien vers original]
    T --> V[Markdown final original]
    U --> W[Corpus Markdown unifié]
    V --> W

    W --> X[Chunking structurel<br/>livre, chapitre, section]
    X --> Y[Chunking sémantique local<br/>LLM local + règles]
    Y --> Z[Validation chunks<br/>taille, overlap, titres, pages]

    Z --> AA[Tokenizer modèle embedding<br/>BGE-M3 tokenizer]
    AA --> AB[Embeddings locaux<br/>BGE-M3 dense + sparse optionnel]
    AB --> AC[Base vectorielle<br/>Qdrant HNSW]
    Z --> AD[Index lexical<br/>BM25 / sparse vectors]
    Z --> AE[Catalogue PostgreSQL<br/>livres, chapitres, chunks, jobs]

    AC --> AF[RAG Retrieval hybride]
    AD --> AF
    AF --> AG[Fusion RRF<br/>dense + lexical]
    AG --> AH[Reranking<br/>bge-reranker-v2-m3]
    AH --> AI[Contexte final sourcé<br/>chunks + pages + chapitres]
    AI --> AJ[LLM local de réponse<br/>Qwen / Mistral / Llama / DeepSeek]
    AJ --> AK[Réponse avec citations<br/>livre, chapitre, page]

    AE --> AF
    W --> AL[Résumés de chapitres<br/>LLM local]
    AL --> AM[Index résumés]
    AM --> AF
```

---

# 22. Recommended Concrete Stack

## Robust and Local Version

| Component | Recommended Choice |
|---|---|
| Scan preprocessing | ScanTailor Advanced, unpaper, ImageMagick |
| PDF → images | Poppler |
| OCR phase 1 | DeepSeek-OCR or PaddleOCR |
| Layout detection | PaddleOCR PP-StructureV3 / Docling |
| High-quality OCR | Pixtral / Mistral Vision |
| PDF/EPUB → Markdown | Marker, Docling, Pandoc, Calibre |
| Local translation | NLLB-200 distilled 600M then 1.3B/3.3B for quality |
| AI chunking | Qwen local / Mistral local + rules |
| Tokenizer | tokenizer BGE-M3 via Transformers |
| Embeddings | BAAI/bge-m3 |
| Sparse/BM25 | Qdrant sparse or OpenSearch/Tantivy |
| Vector DB | Qdrant |
| Fusion | Reciprocal Rank Fusion |
| Reranking | BAAI/bge-reranker-v2-m3 |
| Final generation | Qwen / Mistral / Llama / DeepSeek local |
| Orchestration | FastAPI + Celery/Prefect |
| Catalog | PostgreSQL |
| Files | filesystem or MinIO |
| Monitoring | Prometheus + Grafana |

---

# 23. Semantic Search: Complete Algorithm

When the user asks a question:

```text
Explique-moi la différence entre attention et convolution dans les livres d’IA.
```

Pipeline:

```text
1. Détection langue de la question.
2. Query rewriting local :
   "différence attention mécanisme transformer convolution CNN"
3. Embedding dense BGE-M3.
4. Recherche vectorielle Qdrant top 100.
5. Recherche BM25 top 100.
6. Fusion RRF.
7. Filtrage métadonnées :
   langue, domaine, source, livre, auteur si demandé.
8. Reranking bge-reranker-v2-m3 top 12.
9. Diversification :
   éviter 12 chunks du même chapitre.
10. Construction contexte :
   extraits originaux + traductions si disponibles.
11. Réponse LLM local.
12. Citations :
   livre, chapitre, page, langue, source markdown.
```

---

# 24. Citation Management

Each chunk must be able to cite:

```text
titre du livre ;
auteur ;
chapitre ;
section ;
page ;
fichier Markdown ;
PDF original ;
langue ;
traduction ou original.
```

Example RAG response:

```text
Dans les ouvrages indexés, l’attention est présentée comme un mécanisme de pondération dynamique entre tokens, tandis que la convolution repose sur des filtres locaux appliqués sur des voisinages fixes.

Sources :
- Livre X, chapitre 4, pages 112–115.
- Livre Y, chapitre 8, section “Self-Attention”.
```

For translations:

```text
Source utilisée : traduction automatique française.
Original : anglais, chapitre 4, page 112.
```

---

# 25. Recommended Implementation Order

Don't start by doing everything at once.

## Phase 1 — Prototype on 10 books

```text
5 livres scannés ;
5 livres HumbleBundle ;
conversion Markdown ;
BGE-M3 ;
Qdrant ;
RAG simple.
```

Objective:

```text
valider la structure ;
valider les citations ;
tester la qualité OCR ;
tester la recherche français ↔ anglais.
```

## Phase 2 — Full OCR for paper books

```text
pipeline DeepSeek/PaddleOCR phase 1 ;
découpage chapitres ;
Pixtral phase 2 ;
Markdown propre.
```

## Phase 3 — Large-scale HumbleBundle

```text
conversion par lots ;
catalogue PostgreSQL ;
jobs parallèles ;
déduplication ;
indexation progressive.
```

## Phase 4 — Progressive translation

```text
traduire seulement les livres/chaptitres consultés ;
prioriser par usage ;
traduire les résumés d’abord ;
traduire intégralement ensuite si nécessaire.
```

## Phase 5 — Advanced RAG

```text
hybrid search ;
reranking ;
résumés de chapitres ;
Graph RAG conceptuel ;
interface web ;
feedback utilisateur.
```

---

# 26. What I Would Do in Your Place

I wouldn't immediately translate all 3,480 books.

Instead, I would:

```text
1. Conversion Markdown originale de tous les livres.
2. Index multilingue BGE-M3 sur originaux.
3. Génération de résumés français par chapitre.
4. Traduction complète uniquement des livres les plus utiles.
5. RAG hybride sur originaux + résumés + traductions.
```

Why?

Because BGE-M3 is multilingual, so you can already ask questions in French about English texts. Fully translating 62 GB might be time-consuming, expensive, and imperfect. It's better to translate progressively based on usage.

The most efficient chain would therefore be:

```text
Tout convertir en Markdown
→ tout indexer en multilingue
→ résumer en français
→ traduire à la demande
→ indexer les traductions validées
```

This is more pragmatic and much faster to become useful.