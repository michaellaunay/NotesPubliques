---
schema_version: 1
uid: 01M02JG1VG26DS4NG0DB2YWXNN
titre: UML Ecore EMF Plantuml QVT Mermaid PyEcore
aliases:
- Ingénierie dirigée par les modèles
- MDE
- Ecore
- pyecore
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- modelisation
- uml
- ingenierie-dirigee-par-les-modeles
- grammaires
- python
resume: 'Model-Driven Engineering course (2026): UML 2.5.1 and SysML v2, MDA and the four MOF levels, Ecore and EMF, model transformations (QVT, ATL, Acceleo), grammars and domain-specific languages (BNF, EBNF, PEG, Xtext, Langium, textX), formal semantics, a comprehensive hands-on introduction to pyecore and pyecoregen (metamodel, instances, XMI, PlantUML export, code generation), and text-based diagrams in PlantUML and Mermaid. All examples have been run.'
niveau: avance
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-03-10
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VGF45E69TTSNA7EPQG
empreinte_source: b9c07468d629a32abda80d9f2d3f3e91
---
# Model-Driven Engineering: UML, MOF, Ecore, QVT, Grammars, and pyecore

> [!abstract] Objective
> Understand what model-driven engineering adds to diagram drawing: **models conforming to metamodels** that a program can load, validate, transform, and convert into code or text. The course situates standards (UML, SysML v2, MDA, MOF, QVT), reference implementation (Ecore and EMF), the relationship between grammars and metamodels (BNF, PEG, Xtext, textX), and then puts it all into practice in Python with pyecore — all the way to generating PlantUML diagrams and code from a metamodel.

> [!info] Course Status
> Rewritten on August 29, 2026. The 2023 version juxtaposed definition summaries and contained several errors: PlantUML and Mermaid do not have a "PEG grammar" (the first is parsed by regular expressions in Java, the second by Jison and Langium grammars), MOF 2.5.1 dates from 2016 not 2018, operational semantics was not "introduced by Naur and Wilkes," and pyecore does not validate OCL constraints. Examples from chapters 5 and 7 were executed with pyecore 0.15.2, pyecoregen 0.5.1, textX 4.4, and PlantUML 1.2026.7.

See also: [[UML pour Visual code]], [[PlantUML pour Obsidian]], [[Mermaid pour Obsidian]], [[Design patterns]], [[Python]].

# Table of Contents

1. UML and SysML in 2026
2. MDA and the Four-Layer Architecture
3. Ecore and EMF
4. Transforming Models: QVT, ATL, M2T
5. Grammars and Domain-Specific Languages
6. Formal Semantics
7. pyecore: Practical Implementation in Python
8. Textual Diagrams: PlantUML and Mermaid
9. Cheat Sheet
10. Sources

# 1. UML and SysML in 2026

**UML** (*Unified Modeling Language*), adopted by the OMG in 1997, is at version **2.5.1** (December 2017); no major revision is currently underway. It remains the most taught and read modeling language, but its usage has changed: diagrams such as class, sequence, or state diagrams are drawn to **communicate and document**, rarely to specify an entire system. Agile practices have retained diagrams that fit on a whiteboard; textual tools (Chapter 8) have made them versionable.

**SysML v2**, the language of systems engineering, marks the real novelty: definitively adopted by the OMG on June 30, 2025, and published in September 2025, it no longer relies on UML but on its own semantic core, **KerML**, with a first-class textual notation and a standard API for model access. It is today the domain where modeling remains central (aerospace, automotive, defense).

Tools: PlantUML and Mermaid for text, Papyrus (Eclipse), Modelio, StarUML, Enterprise Architect for full models, PTC Modeler and Cameo for SysML.

# 2. MDA and the Four-Layer Architecture

## 2.1 MDA

**MDA** (*Model Driven Architecture*, OMG, 2001) proposes describing a system through a platform-independent model (**PIM**), transforming it into a platform-specific model (**PSM**), and then into code. The general approach — **model-driven engineering** (MDE) — has survived the MDA approach itself, which saw limited adoption outside domains where code generation is justified: embedded systems, systems engineering, and highly repetitive business applications.

## 2.2 MOF and the M0 to M3 Levels

**MOF** (*Meta Object Facility*, version 2.5.1, November 2016) is the language for defining metamodels by the OMG. It organizes modeling into four levels:

| Level | Content | Example |
|---|---|---|
| M3 | the meta-metamodel | MOF (or Ecore): *Class*, *Attribute*, *Reference* |
| M2 | metamodels | UML, SysML, BPMN, your domain-specific language |
| M1 | models | your application's class diagram |
| M0 | runtime instances | in-memory objects |

A model is **conformant** to its metamodel, which is conformant to MOF; MOF describes itself. Models are exchanged in **XMI** (XML Metadata Interchange). **OCL** (*Object Constraint Language*) expresses the constraints a model must satisfy.

Do not confuse **OMG**, which publishes UML, MOF, QVT, OCL, BPMN, and SysML, with **OASIS**, the standardization consortium for document formats and web services (OpenDocument, SAML, MQTT): both are standardization bodies, but OASIS has no role in modeling.

# 3. Ecore and EMF

**EMF** (*Eclipse Modeling Framework*) is the reference implementation of MOF; **Ecore**, its meta-metamodel, is the practical equivalent of EMOF (the essential subset of MOF). The entire Eclipse modeling ecosystem is built upon it.

Ecore Vocabulary:

- `EPackage`: namespace of a metamodel (`nsURI`, `nsPrefix`);
- `EClass`: a class, with its `eSuperTypes`, attributes, and references; `abstract`, `interface`;
- `EAttribute`: typed attribute using an `EDataType` (`EString`, `EInt`, `EBoolean`, `EDate`…);
- `EReference`: link to another `EClass`, with cardinalities (`lower`, `upper`, `-1` for *), `containment` (composition: the referenced object belongs to the container), and `eOpposite` (inverse reference);
- `EEnum`, `EOperation`; `EAnnotation` annotations for documentation and generation.

From an `.ecore` file, EMF generates the Java code of the metamodel (`.genmodel`), a tree editor, and XMI serialization. Around EMF: **Sirius** (graphical editors), **Xtext** (textual syntaxes), **Acceleo** (text generation), **QVTo** and **ATL** (transformations), **Eclipse OCL** (constraints), **Papyrus** (UML/SysML). Versions follow Eclipse's quarterly release cycle (June 2026 at the time of writing).

# 4. Transforming Models: QVT, ATL, M2T

## 4.1 Model to Model (M2M)

**QVT** (*Query/View/Transformation*, OMG) comprises three languages: **QVT Relations** (declarative, relations between models, possibility of bidirectional transformations), **QVT Core** (the core into which Relations is translated), and **QVT Operational** (**QVTo**, imperative, the only widely implemented one—within Eclipse). Example of a QVTo mapping:

```text
mapping Livre::toFiche() : Fiche {
    titre := self.titre;
    auteur := self.auteurs->first().nom;
}
```

**ATL** (*Atlas Transformation Language*, Eclipse) is the most commonly used alternative in practice and teaching, with a rule-based declarative syntax. In Python, a transformation is written directly by traversing pyecore objects (Chapter 7).

## 4.2 Model to Text (M2T)

Generate code, documentation, or configuration from a model: **Acceleo** (OMG MOFM2T standard, Eclipse), **Xtend** templates, or any template engine—Jinja2 in Python works perfectly. The model provides the data, the template provides the structure; the generated code should not be modified by hand (or only in protected areas), or modifications will be lost during the next generation.

## 4.3 The Inverse Direction

Extract a model from existing code (retro-engineering: `pyreverse`, MoDisco) and from a grammar (Chapter 5) closes the loop: model → code → model.

# 5. Grammars and Domain-Specific Languages

## 5.1 BNF and EBNF

The **BNF** (*Backus–Naur Form*, 1959–1960, ALGOL 60 report) describes a context-free grammar through production rules:

```text
<programme> ::= "print" <chaine>
<chaine>    ::= '"' <caracteres> '"'
```

**EBNF** (ISO/IEC 14977) adds groups `( )`, options `[ ]`, repetitions `{ }`, and comments, which shortens grammars:

```text
programme = "print", chaine, { ",", chaine } ;
```

## 5.2 PEG

**Parsing Expression Grammars** (PEGs, Bryan Ford, 2004) resemble EBNF grammars, but the choice operator `/` is **ordered**. The first alternative that matches wins, eliminating ambiguity and allowing simple recursive descent parsers (with memoization, *packrat* parsing). The trade-off is that a PEG cannot express direct left recursion and may silently reject inputs that a context-free grammar would accept.

```text
class_definition  <- 'abstract'? 'class' identifiant ('{' membre* '}')?
```

## 5.3 From Grammars to Metamodels

A grammar describes a **concrete syntax**; a metamodel describes an **abstract syntax**. Dedicated language tools (DSLs) bridge the two:

| Tool | Language | Principle |
|---|---|---|
| **Xtext** (Eclipse) | Java | The grammar generates the Ecore metamodel, the parser (ANTLR), the Eclipse editor, and a language server |
| **Langium** (TypeFox, 2022) | TypeScript | Successor to Xtext for VS Code and the web: grammar → AST, LSP server; it is the parser used by recent Mermaid diagram specifications |
| **textX** (Python) | Python | PEG grammar (Arpeggio engine) → metamodel and parser in one pass, interoperable models with Ecore |
| **ANTLR 4**, **Lark** | Java, Python | General-purpose parser generators (LL(*), Earley/LALR) |

## 5.4 And PlantUML, Mermaid?

Neither is defined by a published formal grammar: **PlantUML** is a Java program that recognizes each line via regular expressions; **Mermaid** has long used **Jison** grammars (LALR) per diagram type and has been migrating since 2023 to **Langium**. These are *drawing languages*, not metamodels: you don't load a PlantUML file to transform it, you generate it (Chapter 7).

## 5.5 Example textX Execution

```python
"""textX : une grammaire PEG définit à la fois le métamodèle et l'analyseur."""
from textx import metamodel_from_str

GRAMMAIRE = r"""
Bibliotheque: 'bibliotheque' name=ID '{' auteurs*=Auteur livres*=Livre '}';
Auteur:       'auteur' name=ID nom=STRING;
Livre:        'livre' titre=STRING annee=INT 'par' auteurs+=[Auteur][','];
"""
mm = metamodel_from_str(GRAMMAIRE)
modele = mm.model_from_str('''
bibliotheque lille {
  auteur ada "Ada Lovelace"
  livre "Notes on the Analytical Engine" 1843 par ada
}
''')
for livre in modele.livres:
    print(livre.titre, livre.annee, [a.nom for a in livre.auteurs])
```

Output: `Notes on the Analytical Engine 1843 ['Ada Lovelace']`. The notation `[Auteur]` declares a **reference** resolved by name; `python -m textx generate` exports the metamodel to `.dot` or `.ecore` for EMF.

# 6. Formal Semantics

A grammar specifies what is well-formed; a **semantics** specifies what it means. Three families:

- **Denotational** (Christopher Strachey, Dana Scott, 1960s–1970s): each language construct is associated with a mathematical object (a function); functional languages align well with this approach;
- **Operational**: meaning is given by execution rules — **small-step** (*structural operational semantics*, Gordon Plotkin, 1981) or **big-step** (natural semantics, Gilles Kahn, 1987); this is the usual form for interpreter specifications;
- **Axiomatic** (Tony Hoare, 1969): triplets `{P} S {Q}` describe the effect of instructions on assertions; forms the basis of program verification.

For a metamodel, semantics is most often provided by OCL constraints and the transformations that execute or compile it.

# 7. pyecore: Practical Use in Python

**pyecore** reimplements Ecore in Python: dynamic metamodels (created at runtime) or static metamodels (code generated by **pyecoregen** from an `.ecore`), XMI reading and writing compatible with EMF, change notifications, EMF-JSON. What it does not offer: OCL evaluation, editors, diagram generation — these are written by the user, as shown below.

```bash
python -m venv .venv && . .venv/bin/activate
pip install pyecore pyecoregen
```

## 7.1 Define a Metamodel, Create Instances, Serialize

```python
"""Métamodèle Ecore défini en Python, instances, sérialisation XMI et export PlantUML."""
from pyecore.ecore import EPackage, EClass, EAttribute, EReference, EString, EInt
from pyecore.resources import ResourceSet, URI

# 1. métamodèle dynamique (M2) : une bibliothèque
biblio = EPackage("biblio", nsURI="http://exemple.org/biblio", nsPrefix="biblio")
Auteur = EClass("Auteur"); Auteur.eStructuralFeatures.append(EAttribute("nom", EString))
Livre = EClass("Livre")
Livre.eStructuralFeatures.append(EAttribute("titre", EString))
Livre.eStructuralFeatures.append(EAttribute("annee", EInt))
Livre.eStructuralFeatures.append(EReference("auteurs", Auteur, upper=-1))                 # référence simple
Bibliotheque = EClass("Bibliotheque")
Bibliotheque.eStructuralFeatures.append(EReference("livres", Livre, upper=-1, containment=True))
Bibliotheque.eStructuralFeatures.append(EReference("auteurs", Auteur, upper=-1, containment=True))
biblio.eClassifiers.extend([Auteur, Livre, Bibliotheque])

# 2. instances (M1) conformes au métamodèle
b = Bibliotheque()
ada = Auteur(nom="Ada Lovelace"); b.auteurs.append(ada)
notes = Livre(titre="Notes on the Analytical Engine", annee=1843, auteurs=[ada]); b.livres.append(notes)
print("instance :", [(l.titre, l.annee, [a.nom for a in l.auteurs]) for l in b.livres])

# 3. sérialisation XMI du métamodèle et du modèle
rset = ResourceSet()
rset.create_resource(URI("biblio.ecore")).append(biblio); rset.resources[URI("biblio.ecore").normalize()].save()
r = rset.create_resource(URI("ma_biblio.xmi")); r.append(b); r.save()

# 4. rechargement dans un nouvel espace, en enregistrant le métamodèle
rset2 = ResourceSet()
mm = rset2.get_resource(URI("biblio.ecore")); pkg = mm.contents[0]; rset2.metamodel_registry[pkg.nsURI] = pkg
model = rset2.get_resource(URI("ma_biblio.xmi")).contents[0]
print("rechargé :", model.livres[0].titre, "de", model.livres[0].auteurs[0].nom)
```

The file `biblio.ecore` opens as-is in Eclipse; `ma_biblio.xmi` is a standard EMF model. `containment=True` makes `livres` and `auteurs` compositions: deleting the library deletes its contents, and an object can have only one container.

## 7.2 Generate a PlantUML Diagram from the Metamodel

```python
from pyecore.ecore import EClass


def plantuml(package):
    lignes = ["@startuml", f"package {package.name} {{"]
    for cls in package.eClassifiers:
        if isinstance(cls, EClass):
            lignes.append(f"  class {cls.name} {{")
            for f in cls.eAttributes:
                lignes.append(f"    {f.name} : {f.eType.name}")
            lignes.append("  }")
    for cls in package.eClassifiers:
        if isinstance(cls, EClass):
            for ref in cls.eReferences:
                fleche = "*--" if ref.containment else "-->"
                card = "*" if ref.upper == -1 else str(ref.upper)
                lignes.append(f'  {cls.name} {fleche} "{card}" {ref.eType.name} : {ref.name}')
    lignes += ["}", "@enduml"]
    return "\n".join(lignes)
```

Result for the above metamodel (rendered with `java -jar plantuml.jar -tsvg`):

```plantuml
@startuml
package biblio {
  class Auteur {
    nom : EString
  }
  class Livre {
    titre : EString
    annee : EInt
  }
  class Bibliotheque {
  }
  Livre --> "*" Auteur : auteurs
  Bibliotheque *-- "*" Livre : livres
  Bibliotheque *-- "*" Auteur : auteurs
}
@enduml
```

Twenty lines of Python transform any `.ecore` into an up-to-date diagram: this is a model-to-text transformation in the sense of Chapter 4.

## 7.3 Generate the metamodel code with pyecoregen

```bash
pyecoregen -e biblio.ecore -o gen        # produit gen/biblio/__init__.py et gen/biblio/biblio.py
```

```python
import sys
sys.path.insert(0, "gen")
from biblio import Bibliotheque, Livre, Auteur

b = Bibliotheque()
grace = Auteur(nom="Grace Hopper"); b.auteurs.append(grace)
b.livres.append(Livre(titre="A-0", annee=1952, auteurs=[grace]))
print(b.livres[0].titre, b.livres[0].auteurs[0].nom)      # A-0 Grace Hopper
```

The **static** metamodel offers autocompletion, type checking, and classes where to add business methods; the **dynamic** metamodel is suitable for generic tools that do not know the metamodel in advance.

## 7.4 Going Further

- **M2M Transformation in Python**: traverse `model.eAllContents()` and build target metamodel objects.
- **Validation**: no OCL in pyecore; write invariants in Python (functions on instances) or validate in Eclipse.
- **Interoperability**: the same `.ecore` and `.xmi` files circulate between pyecore, EMF, and textX (`textx generate --target ecore`).

# 8. Textual Diagrams: PlantUML and Mermaid

**PlantUML** covers the full UML notation (classes, sequence, states, activities, components, deployment, objects), plus C4, Gantt, JSON/YAML, and renders locally via Java or a server; **Mermaid** covers fewer UML diagrams but renders natively in GitHub, GitLab, Obsidian, and Markdown previews. Both **generate** from a model (section 7.2) or from code (`pyreverse`, see [[UML pour Visual code]]); their syntax and pitfalls are covered in [[PlantUML pour Obsidian]] and [[Mermaid pour Obsidian]].

# 9. Cheat Sheet

| Concept | Reference |
|---|---|
| Levels | M3 MOF/Ecore, M2 metamodel, M1 model, M0 execution |
| OMG Standards | UML 2.5.1 (2017), MOF 2.5.1 (2016), OCL 2.4, QVT 1.3, XMI 2.5.1, SysML v2.0 and KerML 1.0 (2025) |
| Ecore | `EPackage`, `EClass`, `EAttribute`, `EReference` (`containment`, `upper=-1`, `eOpposite`) |
| M2M / M2T | QVTo, ATL / Acceleo, Xtend, Jinja2 |
| DSL | Xtext (Eclipse), Langium (VS Code), textX (Python) |
| pyecore | dynamic metamodel or `pyecoregen -e m.ecore -o gen`; `ResourceSet`, `URI`, `save()`, `metamodel_registry` |
| Diagrams | PlantUML (full notation, Java), Mermaid (native Markdown rendering) |

# 10. Sources

- OMG: UML <https://www.omg.org/spec/UML/>, MOF <https://www.omg.org/spec/MOF/>, QVT <https://www.omg.org/spec/QVT/>, OCL <https://www.omg.org/spec/OCL/>, SysML v2 <https://www.omg.org/spec/SysML/2.0/>
- OMG Press Release, Final Adoption of SysML v2 (July 21, 2025): <https://www.omg.org/news/releases/pr2025/07-21-25.htm>
- Eclipse Modeling Framework: <https://eclipse.dev/emf/>; Xtext: <https://eclipse.dev/Xtext/>; Langium: <https://langium.org/>
- pyecore: <https://github.com/pyecore/pyecore>; pyecoregen: <https://github.com/pyecore/pyecoregen>
- textX: <https://textx.github.io/textX/>
- Bryan Ford, *Parsing Expression Grammars* (2004): <https://bford.info/pub/lang/peg/>
- Mermaid, parser architecture (Langium): <https://mermaid.js.org/community/new-diagram.html>
- Steinberg, Budinsky, Paternostro, Merks, *EMF: Eclipse Modeling Framework*, 2nd ed., Addison-Wesley, 2008
