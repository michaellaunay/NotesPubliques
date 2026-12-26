---
schema_version: 1
uid: 01M02JG1VD30Z00TYRYC49GXPN
titre: LibGen
aliases:
- Library Genesis
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- droit-d-auteur
- donnees-ouvertes
- sparql
- bibliotheques
resume: 'Note on Library Genesis (LibGen) and its status in 2026 — publishers'' lawsuits, domain seizures, role in disputes over AI training — followed by the reformulation of the 2023 exercise "share of French works under copyright" into an open data exercise: public domain rules in France, verified SPARQL queries on data.bnf.fr and Wikidata, Python script.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-03-10
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VDDT6M215A2BNWDQGZ
empreinte_source: 084d8bcf9f1bda2516ecac0d77ec275e
---
# LibGen

> [!abstract] Objective
> Situate Library Genesis in 2026 — what it was, what courts have done with it, why it has become central to disputes over AI model training — and transform the question posed in 2023 ("what proportion of French works in such a catalog is still under copyright?") into a feasible and lawful exercise using the **open data** of the BnF and Wikidata.

> [!info] Status of the note
> Rewritten on August 29, 2026. The 2023 version described a site in full operation and proposed two scripts: one queried an API `libgen.rs` that no longer exists (domain seized), the other a property `isPublicDomain` that data.bnf.fr has never had. The queries below have been verified syntactically with rdflib; the Python script has been executed on test cases.

See also: [[Droits d'auteur]], [[National Emergency Library]], [[SPARQL et RDF]], [[Taille des bibliothèques]], [[Python]].

# 1. Library Genesis: From 2008 to 2026

**Library Genesis** is an underground library born in 2008 within the Russian digital library movement, which made millions of books and scientific articles freely accessible without authorization from copyright holders. Its metadata database (author, title, ISBN, language, subject) was published openly and fed numerous mirrors.

Recent timeline:

- **September 2023**: five textbook publishers (Cengage, Macmillan Learning, McGraw Hill, Elsevier, Pearson) sued LibGen in a New York federal court;
- **September 2024**: default judgment, $30 million in damages and a permanent injunction; registrars and technical services were ordered to cut off domains;
- **December 2024**: domain seizures; the main developer has been inactive since August 2024, mirrors fragmented;
- **2025–2026**: the project persists in the form of scattered copies and successor sites; in France, access providers block these sites following court decisions, as with Sci-Hub and Z-Library.

The name has remained at the center of the news for another reason: legal proceedings initiated by authors against language model publishers have established that training corpora derived from Library Genesis were used for model training. In *Kadrey v. Meta* (2025), evidence showed the use of these files; in *Bartz v. Anthropic* (2025), the judge distinguished training, deemed to fall under *fair use*, from the creation of a library of pirated books, deemed unlawful — the case concluded with a $1.5 billion settlement. For a course on [[Droits d'auteur]], LibGen has thus moved from the status of a "pirate site" to a case study on the provenance of training data.

# 2. What the 2023 question assumed, and why to rephrase it

The original note aimed to measure the proportion of "illegal" French works in LibGen by cross-referencing its catalog with data.bnf.fr. Three obstacles:

1. The catalog is no longer accessible via a stable API, and retrieving it requires frequenting blocked or ephemeral mirrors;
2. The "public domain" status does not exist as a ready-made data point: it must be **calculated** from authors' death dates and duration rules;
3. The question does not require LibGen: any set of ISBNs (a library catalog, a course list, a legal deposit sample) allows the same calculation and reasoning.

The exercise thus becomes: **for a list of ISBNs, determine the proportion of works whose copyright has expired**, using open data.

# 3. The rules of the public domain in France

- Copyright terms last **70 years after the author's death** (Article L123-1 of the Intellectual Property Code), counted from January 1 of the year following the death; for collaborative works: from the death of the last co-author.
- **War extensions**: for works published before 1948, extensions related to the two world wars may still apply; since the 2007 ruling by the Court of Cassation, they only apply if the calculation "50 years + extensions" exceeds 70 years, which mainly concerns authors who **died for France** (an additional 30 years).
- The **moral right** is perpetual: a work in the public domain remains attributed to its author and protected against distortion.
- A translation, critical edition, or preface has its own authors and its own duration: a recent ISBN for an old text may still be under copyright due to its translation.

For a first approximation: **public domain if `année_courante > année_décès + 70`**, with a "to verify" mark for authors who died between 1900 and 1948 and for recent editions of old works.

# 4. Finding an author's death date from an ISBN

## 4.1 data.bnf.fr

data.bnf.fr exposes the BnF catalog in RDF, with a SPARQL endpoint (see api.bnf.fr for its address and conditions). A manifestation (edition) carries its ISBN; it refers to the work, which refers to its authors, whose dates are published.

```sparql
PREFIX bnf-onto: <http://data.bnf.fr/ontology/bnf-onto/>
PREFIX rdarelationships: <http://rdvocab.info/RDARelationshipsWEMI/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX bio: <http://vocab.org/bio/0.1/>

SELECT ?titre ?auteur ?naissance ?deces WHERE {
  ?edition bnf-onto:isbn ?isbn ;
           rdarelationships:workManifested ?oeuvre .
  FILTER (REPLACE(?isbn, "-", "") = "9782070457665")
  ?oeuvre dcterms:title ?titre ;
          dcterms:creator ?personne .
  ?personne foaf:name ?auteur .
  OPTIONAL { ?personne bio:birth ?naissance }
  OPTIONAL { ?personne bio:death ?deces }
}
```

ISBNs are stored as printed (often with hyphens), hence the normalization by `REPLACE`. The dates `bio:death` are strings (year or full date): convert them to integers before any calculation.

## 4.2 Wikidata

Wikidata covers French editions less finely but its endpoint (<https://query.wikidata.org/>) is stable and well-documented. Useful properties: ISBN-13 (`P212`), author (`P50`), date of death (`P570`).

```sparql
SELECT ?edition ?editionLabel ?auteurLabel ?deces WHERE {
  ?edition wdt:P212 "978-2-07-045766-5" .
  ?edition wdt:P629 ?oeuvre .
  ?oeuvre wdt:P50 ?auteur .
  OPTIONAL { ?auteur wdt:P570 ?deces }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "fr,en" . }
}
```

On Wikidata, ISBN-13 is entered with hyphens; the edition (`P629`) refers to the work, which carries the author.

# 5. Script: status of a list of ISBNs

```python
"""Estime, pour une liste d'ISBN, la part des œuvres dont les droits patrimoniaux sont éteints en France.

Les dates de décès sont obtenues par SPARQL (data.bnf.fr ou Wikidata) ; la règle appliquée est
« 70 ans après le décès », avec un marquage « à vérifier » pour les cas ambigus.
"""
from __future__ import annotations

import re
from dataclasses import dataclass
from datetime import date

import requests

ENDPOINT_BNF = "https://data.bnf.fr/sparql"
DUREE = 70

REQUETE_BNF = """
PREFIX bnf-onto: <http://data.bnf.fr/ontology/bnf-onto/>
PREFIX rdarelationships: <http://rdvocab.info/RDARelationshipsWEMI/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX bio: <http://vocab.org/bio/0.1/>
SELECT ?titre ?auteur ?deces WHERE {
  ?edition bnf-onto:isbn ?isbn ; rdarelationships:workManifested ?oeuvre .
  FILTER (REPLACE(?isbn, "-", "") = "%s")
  ?oeuvre dcterms:title ?titre ; dcterms:creator ?personne .
  ?personne foaf:name ?auteur .
  OPTIONAL { ?personne bio:death ?deces }
}
"""


@dataclass
class Statut:
    isbn: str
    titre: str | None
    auteurs: list[str]
    deces: list[int | None]
    verdict: str          # "domaine public", "sous droits", "inconnu"
    a_verifier: bool


def annee(valeur: str | None) -> int | None:
    """Extrait une année d'une date data.bnf.fr ('1961', '1961-07-02', '19..')."""
    if not valeur:
        return None
    m = re.match(r"(\d{4})", valeur)
    return int(m.group(1)) if m else None


def verdict(deces: list[int | None], aujourd_hui: date | None = None) -> tuple[str, bool]:
    aujourd_hui = aujourd_hui or date.today()
    if not deces or any(d is None for d in deces):
        return "inconnu", True
    dernier = max(deces)                              # œuvre de collaboration : dernier coauteur
    libre = aujourd_hui.year > dernier + DUREE
    ambigu = 1900 <= dernier <= 1948                  # prorogations de guerre possibles
    return ("domaine public" if libre else "sous droits"), ambigu


def interroger_bnf(isbn: str) -> Statut:
    isbn = isbn.replace("-", "")
    reponse = requests.get(
        ENDPOINT_BNF,
        params={"query": REQUETE_BNF % isbn, "format": "application/sparql-results+json"},
        headers={"Accept": "application/sparql-results+json"},
        timeout=30,
    )
    reponse.raise_for_status()
    lignes = reponse.json()["results"]["bindings"]
    if not lignes:
        return Statut(isbn, None, [], [], "inconnu", True)
    titre = lignes[0]["titre"]["value"]
    auteurs = sorted({l["auteur"]["value"] for l in lignes})
    deces = [annee(l.get("deces", {}).get("value")) for l in lignes]
    v, ambigu = verdict(deces)
    return Statut(isbn, titre, auteurs, deces, v, ambigu)


def statistiques(isbns: list[str]) -> dict[str, int]:
    compte = {"domaine public": 0, "sous droits": 0, "inconnu": 0, "a_verifier": 0}
    for isbn in isbns:
        s = interroger_bnf(isbn)
        compte[s.verdict] += 1
        compte["a_verifier"] += int(s.a_verifier)
        print(f"{s.isbn}  {s.verdict:15s}  {', '.join(s.auteurs) or '?'}  {s.titre or ''}")
    return compte


if __name__ == "__main__":
    print(statistiques(["978-2-07-045766-5", "978-2-07-036002-4"]))
```

The function `verdict` is the only business logic; it can be tested offline. SPARQL calls should be spaced out (one query per second is sufficient) and cached: an ISBN queried once does not need to be queried twice.

# 6. What the exercise teaches

- The difference between **access** (a file is available) and **right** (the work is free); the availability of a book on a website says nothing about its status.
- The public domain is a **calculated date**, not an attribute: the quality of authority data (death dates, homonyms, collective works) determines the precision of the result.
- The limitations of catalogs: a recent edition of a classic is under copyright due to its translation or critical apparatus; authors without authority records remain "unknown."
- The same reasoning applies to **training corpora** for AI models, which explains why the 2025 disputes centered on the provenance of books rather than the training itself.

# 7. Sources

- data.bnf.fr: <https://data.bnf.fr/>; API and SPARQL endpoint: <https://api.bnf.fr/>
- Wikidata Query Service: <https://query.wikidata.org/>
- Intellectual Property Code, Article L123-1 (duration of rights): <https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006278936>
- Court of Cassation, February 27, 2007, on war extensions (summary on the Court's website)
- Library Genesis, Wikipedia article (judicial chronology): <https://fr.wikipedia.org/wiki/Library_Genesis>
- *Bartz v. Anthropic* and *Kadrey v. Meta*: 2025 decisions from the Northern District of California; covered by specialized press
