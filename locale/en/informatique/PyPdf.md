---
schema_version: 1
uid: 01M02JG1VFW4VC5Y539F05NGCZ
titre: PyPdf
aliases:
- pypdf
- PyPDF2
- Extraire du texte d'un PDF en Python
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- pdf
- extraction-de-donnees
resume: 'Extract text, metadata, tables, and JSON structures from PDFs in Python in 2026: pypdf (successor of PyPDF2), pdfplumber, PyMuPDF, pypdfium2, docling, and marker; distinguish native PDF and scanned PDF; tested examples, pitfalls, and licenses.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VFCHPCVCDKA3HJZ2ZP
empreinte_source: 022951393c1067c58773bdd91a5ec5c8
---
# Extract text and data from a PDF in Python

> [!abstract] Objective
> Answer the original question of this guide — *how to traverse PDFs containing text in Python and extract their content into JSON structures?* — using libraries from 2026: choose between pypdf, pdfplumber, PyMuPDF, pypdfium2, docling, and marker based on need (text, coordinates, tables, Markdown for RAG), recognize a scanned PDF requiring OCR, and avoid common pitfalls (ligatures, columns, hyphenation).

> [!info] Guide status
> Verified on August 29, 2026: pypdf 6.16, pdfplumber 0.11, PyMuPDF 1.28, pypdfium2 5.13, docling 2.123, marker 2.0. Examples were executed on a two-page test PDF (with accented text and a table). **PyPDF2 no longer exists**: frozen at 3.0.1 since 2022, it has been replaced by `pypdf`, whose API matches the one described here.

See also: [[Python]], [[Chaîne complète de numérisation OCR Markdown traduction RAG local]], [[Du PDF scanné au corpus exploitable OCR multimodal local avec olmOCR 2 et Infinity-Parser2-Pro]], [[RAG]], [[Pandas]].

# 1. Choose your library

| Need | Library | License | Notes |
|---|---|---|---|
| Read, merge, split, rotate, metadata, forms, simple text | **pypdf** | BSD | pure Python, no dependencies; successor to PyPDF2 (`pip install pypdf`) |
| Text with **coordinates**, words, lines, **tables** | **pdfplumber** | MIT | above pdfminer.six; precise, slower |
| Speed, structured text (blocks, fonts, positions), tables, images, image rendering, built-in OCR | **PyMuPDF** (`pymupdf`) | AGPL or commercial license | most comprehensive; `pymupdf4llm` produces Markdown, `pymupdf-layout` improves layout analysis |
| Rendering and text with Chromium engine | **pypdfium2** | Apache/BSD | fast, permissive license, fewer analysis tools |
| Repair, inspect internal structure, encrypt | **pikepdf** | MPL | binding of qpdf |
| Difficult tables | **camelot**, **tabula-py** | MIT | tabula requires Java; camelot fixes `pypdf < 6` |
| Full document → Markdown/JSON with headings, tables, and figures, for a [[RAG]] | **docling** (IBM), **marker** | MIT/GPL | layout models, slow but robust; built-in OCR |

Simple rule: **pypdf** for file manipulation and reading simple text, **pdfplumber** when positions or tables are needed, **PyMuPDF** when speed or fine structure matters (if its license is acceptable), **docling** or **marker** to transform an entire library into usable Markdown.

# 2. Native PDF or scanned PDF?

A "text-containing" PDF can be of two types: text is present as characters (native PDF, exported from a word processor), or the file contains only page images (scan). None of the libraries in this guide reads a scan: OCR is required first.

```python
"""Détecte si un PDF a une couche texte exploitable."""
from pathlib import Path

from pypdf import PdfReader


def a_du_texte(chemin: Path, pages_testees: int = 3, seuil: int = 20) -> bool:
    reader = PdfReader(chemin)
    for page in reader.pages[:pages_testees]:
        if len((page.extract_text() or "").strip()) >= seuil:
            return True
    return False


if __name__ == "__main__":
    print(a_du_texte(Path("rapport.pdf")))
```

For a scan: `ocrmypdf entree.pdf sortie.pdf -l fra` adds a Tesseract text layer, after which everything that follows applies; for entire books or complex layouts, local multimodal OCR is described in [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] and in the course [[Du PDF scanné au corpus exploitable OCR multimodal local avec olmOCR 2 et Infinity-Parser2-Pro]].

# 3. pypdf: read, extract, structure into JSON

```bash
python -m pip install -U pypdf
```

```python
"""Extrait métadonnées et texte d'un PDF natif avec pypdf, page par page, vers du JSON."""
import json
from pathlib import Path

from pypdf import PdfReader

CHEMIN = Path("rapport.pdf")

reader = PdfReader(CHEMIN)
if reader.is_encrypted:
    reader.decrypt("")                       # mot de passe vide fréquent ; sinon le fournir

metadonnees = reader.metadata               # objet de type dictionnaire, ou None
document = {
    "fichier": CHEMIN.name,
    "titre": metadonnees.title if metadonnees else None,
    "auteur": metadonnees.author if metadonnees else None,
    "nb_pages": len(reader.pages),
    "pages": [
        {"numero": numero, "texte": page.extract_text() or ""}
        for numero, page in enumerate(reader.pages, start=1)
    ],
}

Path("rapport.json").write_text(json.dumps(document, ensure_ascii=False, indent=2), encoding="utf-8")
print(document["pages"][0]["texte"][:200])
```

On the test PDF, `extract_text()` returns paragraphs then table cells **one per line**, without column indication: sufficient for indexing or searching, insufficient for reconstructing a table. The layout mode preserves alignments with spaces:

```python
texte = reader.pages[0].extract_text(extraction_mode="layout")
```

Other common operations:

```python
from pypdf import PdfReader, PdfWriter

# formulaire AcroForm : champs et valeurs (None si le PDF n'a pas de formulaire)
champs = PdfReader("formulaire.pdf").get_fields()

# fusionner, extraire des pages, pivoter
writer = PdfWriter()
for chemin in ("a.pdf", "b.pdf"):
    writer.append(chemin)
writer.write("fusion.pdf")

writer = PdfWriter()
writer.append("rapport.pdf", pages=(0, 1))    # première page seulement
writer.pages[0].rotate(90)
writer.write("page1-pivotee.pdf")
```

`json.dumps(texte)` on a raw string, as the 2023 version of this guide did, does not "convert" anything: it is the structure built around (file, pages, positions, tables) that gives value to the JSON.

# 4. pdfplumber: positions and tables

```bash
python -m pip install -U pdfplumber
```

```python
"""Mots positionnés et tableaux avec pdfplumber."""
import csv
from pathlib import Path

import pdfplumber

with pdfplumber.open("rapport.pdf") as pdf:
    page = pdf.pages[0]

    mots = page.extract_words()             # dicts : text, x0, x1, top, bottom
    print([(m["text"], round(m["x0"]), round(m["top"])) for m in mots[:3]])
    # [('Rapport', 174, 82), ('de', 248, 82), ('synthèse', 274, 82)]

    for indice, tableau in enumerate(page.extract_tables(), start=1):
        print(tableau)
        # liste de lignes : ['Produit', 'Quantité', 'Prix (€)'], ['Capteur', '12', '48,50'], ...
        with Path(f"tableau-{indice}.csv").open("w", newline="", encoding="utf-8") as sortie:
            csv.writer(sortie).writerows(tableau)

    en_tete = page.crop((0, 0, page.width, 120)).extract_text()   # zone (x0, top, x1, bottom)
```

`extract_tables()` detects tables drawn with lines; for tables without lines, use a strategy based on text alignment: `page.extract_tables({"vertical_strategy": "text", "horizontal_strategy": "text"})`. Coordinates allow splitting a page into zones (header, body, footer) or reading an invoice always formatted in the same way.

# 5. PyMuPDF: fine structure, speed, Markdown

```bash
python -m pip install -U pymupdf pymupdf4llm
```

```python
"""Structure JSON native, tableaux et Markdown avec PyMuPDF."""
import json

import pymupdf                  # l'ancien nom d'import « fitz » est déprécié

doc = pymupdf.open("rapport.pdf")
print(doc.page_count, doc.metadata["title"], doc.metadata["author"])

page = doc[0]
structure = page.get_text("dict")          # blocs → lignes → spans (texte, police, taille, bbox)
premier = structure["blocks"][0]["lines"][0]["spans"][0]
print(premier["text"], premier["font"], premier["size"], premier["bbox"])
# Rapport de synthèse RAHEU Helvetica-Bold 18.0 (174.1, 76.7, 421.1, 101.5)

tableaux = page.find_tables()
for tableau in tableaux.tables:
    print(tableau.extract())               # liste de lignes, comme pdfplumber
    trame = tableau.to_pandas()            # DataFrame, en-tête sur la première ligne

with open("rapport-structure.json", "w", encoding="utf-8") as sortie:
    json.dump([p.get_text("dict") for p in doc], sortie, ensure_ascii=False)

pixmap = page.get_pixmap(dpi=150)          # rendu en image, par exemple pour une OCR
pixmap.save("page1.png")
```

`get_text("dict")` is the most direct answer to the question "a JSON structure from a PDF": each span carries its text, font, size, and bounding box, allowing titles and paragraphs to be reconstructed. For a [[RAG]], `pymupdf4llm` directly produces Markdown with titles and tables:

```python
import pymupdf4llm

markdown = pymupdf4llm.to_markdown("rapport.pdf")
```

> [!warning] License
> PyMuPDF is published under **AGPL 3**: integrating it into a distributed software or an online service requires publishing the code under the same license or purchasing a commercial license from Artifex. For internal scripts or courses, no constraints apply; for a product, pypdf, pdfplumber, or pypdfium2 avoid the issue.

# 6. Convert an entire document into structured Markdown

When the goal is to feed a search engine or a RAG with reports, theses, or digitized books, line-by-line extractors are no longer sufficient: the hierarchy of titles, reading order across multiple columns, tables, and captions must be recovered.

```bash
python -m pip install docling
docling rapport.pdf --to md            # Markdown avec titres et tableaux ; --to json pour la structure
```

```python
from docling.document_converter import DocumentConverter

resultat = DocumentConverter().convert("rapport.pdf")
markdown = resultat.document.export_to_markdown()
```

**docling** (IBM, MIT) and **marker** (GPL) rely on layout models and can chain OCR on scanned pages; they are much slower than the previous libraries but significantly more faithful for complex documents. They represent the "conversion" step in the [[Chaîne complète de numérisation OCR Markdown traduction RAG local]].

# 7. Common pitfalls

- **Reading order**: two columns or a sidebar create interleaved text; use coordinates (pdfplumber, `get_text("dict")`) or a layout tool (docling, pymupdf-layout).
- **Hyphenation and ligatures**: `expé-\nrience`, `ﬁ` instead of `fi`; normalize with `unicodedata.normalize("NFKC", texte)` and rejoin words split at line breaks.
- **Missing text**: scan (Chapter 2), fonts without mapping tables (extracted text is unreadable even if displayed), or text drawn as curves; OCR is then the only option.
- **Tables without lines**: pdfplumber's `text` strategy, PyMuPDF's `find_tables(strategy="text")`, or docling.
- **Encoding**: always write outputs in UTF-8 and `ensure_ascii=False` in `json.dumps` to keep accents readable.
- **Memory and time**: process pages one by one (using generators), parallelize by file rather than by page; PyMuPDF is ten to a hundred times faster than pdfplumber.
- **Forms**: entered values live in AcroForm fields (`get_fields()`), not in the page text.

# 8. Cheat sheet

| Need | Code |
|---|---|
| Text from a page | `PdfReader(f).pages[0].extract_text()` |
| Text with alignments | `page.extract_text(extraction_mode="layout")` |
| Metadata | `PdfReader(f).metadata.title` |
| Merge | `PdfWriter().append(...)` |
| Words and coordinates | `pdfplumber` → `page.extract_words()` |
| Tables | `page.extract_tables()` (pdfplumber) or `page.find_tables()` (PyMuPDF) |
| Full JSON structure | `page.get_text("dict")` (PyMuPDF) |
| Page as image | `page.get_pixmap(dpi=150).save("p.png")` |
| Markdown for a RAG | `pymupdf4llm.to_markdown(f)` or `docling f.pdf --to md` |
| Scan → text | `ocrmypdf entree.pdf sortie.pdf -l fra` |

# 9. Sources

- pypdf: <https://pypdf.readthedocs.io/> (migration from PyPDF2: <https://pypdf.readthedocs.io/en/latest/user/migration-1-to-2.html>)
- pdfplumber: <https://github.com/jsvine/pdfplumber>
- PyMuPDF: <https://pymupdf.readthedocs.io/>; pymupdf4llm: <https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/>
- pypdfium2: <https://github.com/pypdfium2-team/pypdfium2>
- pikepdf: <https://pikepdf.readthedocs.io/>
- docling: <https://docling-project.github.io/docling/>; marker: <https://github.com/datalab-to/marker>
- OCRmyPDF: <https://ocrmypdf.readthedocs.io/>
