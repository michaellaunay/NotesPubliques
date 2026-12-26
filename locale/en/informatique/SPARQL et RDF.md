---
schema_version: 1
uid: 01M02JG1VGM4S041Y3RG7327KT
titre: SPARQL and RDF
aliases:
- RDF
- SPARQL
- Web sémantique
- Linked Data
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- web-semantique
- rdf
- sparql
- donnees-liees
- python
resume: 'Sheet on RDF and SPARQL in 2026: triple model, IRI, literals, vocabularies (RDFS, FOAF, Dublin Core, schema.org), syntaxes Turtle, JSON-LD and N-Triples, query forms SELECT, ASK, CONSTRUCT, UPDATE with examples executed in rdflib, SHACL validation, querying Wikidata and data.bnf.fr, stores (Jena/Fuseki, Oxigraph, GraphDB, Virtuoso), state of RDF 1.2 and SPARQL 1.2 at W3C, and links with Solid.'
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
uid_source: 01M02JG1VGEBQ5WM5P4BK3V5RD
empreinte_source: 1b954882a5adcac4eb2b1081a2742fbf
---
# SPARQL and RDF

> [!abstract] Objective
> Understand the **RDF** data model — graphs of subject-predicate-object triplets identified by IRIs — and learn to query it with **SPARQL**: write and execute queries on a local graph using rdflib, validate data with SHACL, query public endpoints (Wikidata, data.bnf.fr), choose a triple store, and understand ongoing developments in RDF 1.2 and SPARQL 1.2 at the W3C.

> [!info] Status of the document
> Rewritten on August 29, 2026: the 2023 version was a definition without examples. Queries from chapters 3 and 4 were executed with rdflib 7.6 and pyshacl 0.40; the status of specifications was verified on w3.org (RDF 1.2 Concepts in *Candidate Recommendation* since April 2026, SPARQL 1.2 in *Working Draft*).

See also: [[SOLID|Solid (Social Linked Data)]] (pods and linked data), [[LibGen]] (queries on data.bnf.fr and Wikidata for public domain), [[Python]], [[HTTP]].

# 1. RDF: Triple Graphs

**RDF** (*Resource Description Framework*, W3C) represents all information as **triplets**: a subject, a predicate, an object.

```text
ex:ada    foaf:name      "Ada Lovelace" .
ex:notes  dct:creator    ex:ada .
ex:notes  dct:title      "Notes on the Analytical Engine"@en .
```

- Subjects and predicates are **IRIs** (global identifiers, often dereferenceable URLs); objects are IRIs or **typed literals** (`"1843"^^xsd:gYear`) or labeled by language (`"…"@en`); **anonymous nodes** (*blank nodes*) refer to resources without identifiers.
- The set of triplets forms a **graph**; multiple named graphs form a **dataset**.
- Predicates come from shared **vocabularies**: **RDFS** (classes, subclasses, domains), **OWL** (ontologies, reasoning), **FOAF** (people), **Dublin Core** (`dct:title`, `dct:creator`), **schema.org** (the search engine vocabulary), **SKOS** (thesauri). Reusing an existing vocabulary is the first rule of linked data.

This model serves **linked data** (*Linked Data*): identify each thing by an IRI, describe it in RDF, link to other datasets. Wikidata, data.bnf.fr, DBpedia, scientific repositories, and [[SOLID|Solid]] pods operate this way; schema.org in JSON-LD on web pages feeds search engines.

## 1.1 Syntaxes

| Syntax | Usage |
|---|---|
| **Turtle** (`.ttl`) | readable, prefixes, syntax for writing and teaching |
| **N-Triples** / **N-Quads** | one triplet per line, no prefixes; bulk exchanges, Git differences |
| **JSON-LD** | RDF in JSON, integrable in HTML; the format of schema.org |
| **RDF/XML** | historical, still encountered in exports |
| **TriG** | Turtle with named graphs |

# 2. SPARQL: Querying Graphs

**SPARQL** (*SPARQL Protocol and RDF Query Language*) describes **triplet patterns** with variables; the engine searches for all assignments that satisfy them. Four query forms:

- `SELECT`: a result table (bound variables);
- `ASK`: true or false;
- `CONSTRUCT`: a new RDF graph constructed from results;
- `DESCRIBE`: the triplets describing a resource.

Common clauses: `WHERE` (patterns), `OPTIONAL` (optional pattern, like an outer join), `FILTER` (conditions), `UNION`, `MINUS`, `GROUP BY` with `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `ORDER BY`, `LIMIT`/`OFFSET`, property paths (`foaf:knows+`, `rdfs:subClassOf*`), `BIND`, `VALUES`, and `SERVICE` to query another endpoint within the same query (a **federated query**). **SPARQL Update** (`INSERT DATA`, `DELETE`, `LOAD`) modifies graphs; the **SPARQL protocol** transports queries and results over HTTP (results in JSON, XML, CSV, TSV).

# 3. Practical Use with rdflib

```bash
python -m pip install rdflib pyshacl
```

## 3.1 Load a Graph

```python
from rdflib import Graph

TURTLE = """
@prefix ex:   <http://exemple.org/biblio/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix dct:  <http://purl.org/dc/terms/> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ex:ada   a foaf:Person ; foaf:name "Ada Lovelace" ; ex:naissance "1815-12-10"^^xsd:date ; ex:deces "1852-11-27"^^xsd:date .
ex:grace a foaf:Person ; foaf:name "Grace Hopper" ; ex:naissance "1906-12-09"^^xsd:date ; ex:deces "1992-01-01"^^xsd:date .
ex:linus a foaf:Person ; foaf:name "Linus Torvalds" ; ex:naissance "1969-12-28"^^xsd:date .

ex:notes a ex:Livre ; dct:title "Notes on the Analytical Engine"@en ; dct:creator ex:ada ; dct:date "1843"^^xsd:gYear .
ex:a0    a ex:Livre ; dct:title "The A-0 compiler"@en ; dct:creator ex:grace ; dct:date "1952"^^xsd:gYear .
ex:jfp   a ex:Livre ; dct:title "Just for Fun"@en ; dct:creator ex:linus ; dct:date "2001"^^xsd:gYear .

ex:ada foaf:knows ex:grace .
"""

g = Graph()
g.parse(data=TURTLE, format="turtle")
print(len(g), "triplets")          # 24 triplets
```

`g.parse("fichier.ttl")` or `g.parse("https://…")` load a file or online resource; the format is inferred from the extension or MIME type.

## 3.2 SELECT, OPTIONAL, FILTER, ORDER BY

```python
PREFIXES = """
PREFIX ex:   <http://exemple.org/biblio/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX dct:  <http://purl.org/dc/terms/>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>
"""

livres_anciens = PREFIXES + """
SELECT ?nom ?titre ?annee ?deces WHERE {
  ?livre a ex:Livre ; dct:title ?titre ; dct:creator ?auteur ; dct:date ?annee .
  ?auteur foaf:name ?nom .
  OPTIONAL { ?auteur ex:deces ?deces }
  FILTER (xsd:integer(STR(?annee)) < 2000)
}
ORDER BY ?annee
"""
for ligne in g.query(livres_anciens):
    print(ligne.nom, "|", ligne.titre, "|", ligne.annee, "|", ligne.deces)
# Ada Lovelace | Notes on the Analytical Engine | 1843 | 1852-11-27
# Grace Hopper | The A-0 compiler | 1952 | 1992-01-01
```

`OPTIONAL` preserves authors without death date (the variable remains unbound). `FILTER` converts the year to an integer: direct comparison of literals `xsd:gYear` is not evaluated by rdflib (the query returns zero rows without error), a classic portability trap between engines.

## 3.3 Aggregation, ASK, CONSTRUCT

```python
par_auteur = PREFIXES + """
SELECT ?nom (COUNT(?livre) AS ?nb) WHERE {
  ?livre dct:creator ?auteur .
  ?auteur foaf:name ?nom .
}
GROUP BY ?nom
ORDER BY DESC(?nb)
"""
for ligne in g.query(par_auteur):
    print(ligne.nom, ligne.nb)

connaissance = g.query(PREFIXES + "ASK { ex:ada foaf:knows ex:grace }")
print(bool(connaissance))          # True

derive = g.query(PREFIXES + """
CONSTRUCT { ?auteur ex:aEcrit ?titre }
WHERE { ?livre dct:creator ?auteur ; dct:title ?titre }
""").graph
print(derive.serialize(format="turtle"))
```

`CONSTRUCT` produces a graph: this is the way to **transform** RDF data (change vocabulary, derive relations) and save it.

## 3.4 Update and Serialize

```python
g.update(PREFIXES + """
INSERT DATA { ex:notes dct:language "en" }
""")

g.serialize(destination="biblio.ttl", format="turtle")
print(g.serialize(format="json-ld", indent=2)[:200])
print(g.serialize(format="nt").splitlines()[0])
```

## 3.5 Validate with SHACL

**SHACL** (*Shapes Constraint Language*, W3C 2017) describes constraints a graph must satisfy — the equivalent of a schema, which is absent from the RDF model itself.

```python
from pyshacl import validate

FORMES = """
@prefix sh:  <http://www.w3.org/ns/shacl#> .
@prefix ex:  <http://exemple.org/biblio/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

ex:LivreShape a sh:NodeShape ;
  sh:targetClass ex:Livre ;
  sh:property [ sh:path dct:title ;   sh:minCount 1 ; sh:maxCount 1 ] ;
  sh:property [ sh:path dct:creator ; sh:minCount 1 ; sh:class foaf:Person ] .
"""
conforme, _, rapport = validate(g, shacl_graph=Graph().parse(data=FORMES, format="turtle"))
print(conforme)                    # False si un ex:Livre n'a ni titre ni créateur
print(rapport)
```

For a book added without title or author, the report flags `Less than 1 values on ex:mystere->dct:title` and `…->dct:creator`.

# 4. Query Public Endpoints

The SPARQL protocol is HTTP: `GET` or `POST` on the endpoint URL with the `query` parameter, requesting `application/sparql-results+json`. The **SPARQLWrapper** library wraps this; `requests` also suffices.

```python
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("https://query.wikidata.org/sparql", agent="cours-rdf/1.0 (contact@example.org)")
sparql.setQuery("""
SELECT ?langage ?langageLabel ?annee WHERE {
  ?langage wdt:P31 wd:Q9143 ;                # instance de : langage de programmation
           wdt:P571 ?creation .
  BIND (YEAR(?creation) AS ?annee)
  FILTER (?annee < 1960)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "fr,en" . }
}
ORDER BY ?annee
""")
sparql.setReturnFormat(JSON)
for ligne in sparql.query().convert()["results"]["bindings"]:
    print(ligne["annee"]["value"], ligne["langageLabel"]["value"])
```

Best practices: use an identifiable `User-Agent`, bounded queries (`LIMIT`), a local cache, and respect the service's timeout limits; public endpoints limit execution time (60 s on Wikidata). Prefixes `wd:`, `wdt:`, `wikibase:`, and `bd:` are predeclared on Wikidata; data.bnf.fr exposes its own vocabularies (see the example in [[LibGen]]).

# 5. Triple Stores

| Store | Language | License | Usage |
|---|---|---|---|
| **rdflib** (in-memory or Berkeley DB) | Python | BSD | scripts, teaching, up to a few million triples |
| **Oxigraph** (`pyoxigraph`) | Rust, Python binding | Apache/MIT | lightweight and fast server, embeddable, full SPARQL 1.1, RDF 1.2 in progress |
| **Apache Jena / Fuseki** | Java | Apache 2.0 | open-source reference, full SPARQL server, reasoning, TDB2 |
| **GraphDB**, **Virtuoso**, **Stardog**, **Blazegraph** | various | open-source or commercial | production, very large volumes; Blazegraph still powers Wikidata, currently being replaced |

# 6. RDF 1.2 and SPARQL 1.2: Where Is the W3C?

The RDF & SPARQL Working Group (from the RDF-star group) is revising all 2014 recommendations. Status as of August 2026:

- **RDF 1.2 Concepts** and **RDF 1.2 Semantics**: *Candidate Recommendation* since April 7, 2026, with implementation requests (Jena and Oxigraph in progress); syntaxes (Turtle 1.2, N-Triples 1.2, JSON-LD) follow in *Working Draft*;
- **SPARQL 1.2**: twelve documents (Query, Update, Protocol, Federated Query, Service Description, result formats...) in *Working Draft*, Query updated in April 2026.

What changes: **triple terms** (*triple terms*), which allow treating a triple as an object of another triple to express provenance, validity dates, or confidence levels without the cumbersome reifications of the past (this is the legacy of RDF-star); **directional strings** (`"…"@ar--rtl`); and a "living standard" process for future evolution. All RDF 1.1 data remains valid in 1.2.

# 7. Cheat Sheet

| Need | Syntax |
|---|---|
| Load | `Graph().parse("f.ttl")`; `parse(data=…, format="turtle")` |
| Query | `g.query(requete)`; iterable results, named attributes |
| Modify | `g.update("INSERT DATA { … }")`; `g.add((s, p, o))` |
| Serialize | `g.serialize(format="turtle" \| "json-ld" \| "nt")` |
| Validate | `pyshacl.validate(g, shacl_graph=formes)` |
| Remote endpoint | `SPARQLWrapper(url)` or `requests.get(url, params={"query": …}, headers={"Accept": "application/sparql-results+json"})` |
| Federate | `SERVICE <https://…/sparql> { … }` within the `WHERE` |
| Property paths | `?a foaf:knows+ ?b`, `?c rdfs:subClassOf* ex:Chose` |

# 8. Sources

- RDF 1.2 Concepts (Candidate Recommendation, April 2026): <https://www.w3.org/TR/rdf12-concepts/>; RDF 1.1 Primer: <https://www.w3.org/TR/rdf11-primer/>
- SPARQL 1.2 Query Language (Working Draft): <https://www.w3.org/TR/sparql12-query/>; SPARQL 1.1 Query (Recommendation 2013): <https://www.w3.org/TR/sparql11-query/>
- RDF & SPARQL Working Group: <https://www.w3.org/groups/wg/rdf-star/>
- SHACL: <https://www.w3.org/TR/shacl/>
- rdflib: <https://rdflib.readthedocs.io/>; pyshacl: <https://github.com/RDFLib/pySHACL>; SPARQLWrapper: <https://sparqlwrapper.readthedocs.io/>
- Oxigraph: <https://github.com/oxigraph/oxigraph>; Apache Jena: <https://jena.apache.org/>
- Wikidata Query Service: <https://query.wikidata.org/>; data.bnf.fr: <https://data.bnf.fr/>
