---
schema_version: 1
uid: 01M8H6X2R4MC1YRX9NKPT413N6
titre: 'Lulilo: Internship Topic — Open-Source Large-Format Book Scanner with Motorized V-Cradle'
aliases:
- Sujet de stage Lulilo
- Stage scanner à berceau automatique
type: document
statut: a-relire
para: projet
domaines:
- recherche
themes:
- numerisation
- scanner-diy
- fabrication
- mecatronique
- vision-par-ordinateur
- stage
- bibliotheques
resume: 'Six-month internship topic proposed by Logikascium to a JUNIA HEI engineering student: design, build, and qualify the prototype of an open-source large-format book scanner (up to A3 per page) with a motorized V-cradle, incorporating two CIS strips recovered from Viisan VF3240 scanners and a camera for the binding area. Phased tasks, deliverables, measurable success criteria, six-month schedule from December 28, 2026, to June 28, 2027, with a trial run on recovered A4 scanners, conditions, and profile.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-11-28
date_modification: 2026-12-26
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M8H6X2R4CBWQFQ5BKH3YAHZY
empreinte_source: 6fc671a1be55ee4ed9dbf4318b071b07
---
# Internship topic: a free scanner for large-format books

> [!abstract] In short
> Logikascium offers a six-month internship to a final-year engineering student at JUNIA HEI, from December 28, 2026, to June 28, 2027: to design, build, and qualify **Lulilo**, a prototype scanner capable of digitizing bound books up to A3 format per page without opening them flat. The machine combines two linear CIS sensors recovered from office scanners housed in a V-shaped glass head, a camera that photographs the binding area, and a motorized cradle that presses the book with a measured force. The internship begins with a trial run on A4 recovery scanners. Plans, code, and documentation will be published under free licenses. The overall design is described in [[Lulilo Note de présentation]].

> [!warning] Assumptions to validate before release
> - **Period.** The internship is scheduled from Monday, December 28, 2026, to Monday, June 28, 2027.
> - **A4 recovery scanners.** The trial run scanners need to be gathered, and their Linux compatibility verified, before December 28.
> - **Location, stipend, workshop resources.** Section 8, to be confirmed.
> - **Name.** Lulilo is a working name: "cradle" in Esperanto.

# 1. Host company

Logikascium is an EURL based in Fretin, southeast of Lille. It was founded by Michaël Launay, an IT engineer with over twenty-five years of experience and a lecturer at the University of Lille, ENSAM, and Polytech Lille. Its activities cover the full knowledge chain: digitization, curation, organization, translation, automation, AI exploitation, security, and distribution. It relies on internally developed open-source tools: OSIA, a Markdown note system ([[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|OSIA course]]), Biblioteko, a decentralized digital library, and Kunereti, a distributed deliberation tool.

The internship involves designing, building, and testing Lulilo, the scanner for the **Le Commun des livres** project. It must enable digitizing old books without damaging their binding. *La Maison Rustique* will be the first collection processed. Biblioteko V2 must allow multiple libraries to preserve and share works while respecting copyright.

# 2. The need

The downstream part of the chain already exists: character recognition using local multimodal models, conversion to Markdown, indexing, and querying ([[Chaîne complète de numérisation OCR Markdown traduction RAG local]]). What is missing is upstream.

A standard-format book can currently be digitized for a few hundred euros using a top-down scanner or a two-camera cradle. A large book, however, cannot:

- a ledger, atlas, sheet music collection, or art book reaches 30 × 42 cm per page, weighs several kilograms, and cannot be opened flat without damage;
- at this size, a 24-megapixel camera plateaus around 340 ppi, below the 400 ppi required by the French National Library today, and lighting a double A2 page without reflection becomes a specialized skill;
- professional machines that can do this are out of reach for an association or small library: a university report cited a price of €125,000 for a robotic model in 2008.

# 3. The idea to test

A commercial flatbed A3 scanner, the Viisan VF3240, costs around €400. Its sensor is a CIS (*contact image sensor*) bar: a line of 31,104 photodiodes that scans the page in contact with the glass, with its own lighting, no lens or distortion, up to 2,400 ppi. Since autumn 2026, a free driver has documented its protocol and corrected its mechanical defects via software.

The idea behind Lulilo is to take two of these mechanisms out of their casing and place them in a V-shaped glass head, against which a motorized cradle presses the open book at approximately 100°. Each barrette reads a page. The remaining three latches are the subject of the internship.

1. **Binding.** A barrette cannot descend all the way to the V's edge: a band, estimated to be between 10 and 18 mm per page, remains near the fold and is not visible to the barrette. A camera positioned above the head, using crossed polarization to eliminate reflections from the glass, photographs this band; the software then stitches it to the two images from the barrettes.
2. **Contact.** A CIS is only sharp within less than a millimeter of the glass. Therefore, the pages must be pressed against the glass, but without crushing the binding: the cradle rises, measures its effort, and stops at the setpoint.
3. **Deviation.** The mechanisms were designed to operate flat, within their casing, with their white calibration strip. When tilted at 40 or 50°, in a different frame, do they retain their geometry, calibration, and focus?

None of these questions have published answers. They are resolved on the test bench, in this order: first measure what you have, then only design.

**A trial run first.** The internship does not begin with the VF3240. During the first few weeks, everything is repeated at a smaller scale using recovered A4 scanners: disassembling them without breaking them, controlling them under Linux, measuring them flat and then tilted, and assembling two of them into a small V-shaped head. This gains the necessary gestures, measurement methods, and the software's skeleton, at no cost. It does not provide any certainty about the A3 format: an A4 barrette is shorter, lighter, and guided differently. That is why the trial run is limited to four weeks and concludes with a written report on what translates to the A3 format and what does not.

# 4. Missions

| Lot | Content | Weeks |
| --- | --- | --- |
| 0. Acquisition | State of the art (V-shaped cradles, Hiroshi Yanagisawa's work, prism machines), reading the presentation note and the open-source software pilot, test plan | 1 to 2 |
| G. Trial run | Using recovered A4 scanners: disassembly, Linux control, flat and tilted measurements, sharpness as a function of distance to glass, small V-shaped head; report on what translates to A3 format | 2 to 5 |
| 1. Sensor characterization | Controlling two VF3240 under Linux; flat reference measurements; same measurements with tilted scanner; sharpness as a function of distance to glass; off-casing calibration | 5 to 8 |
| 2. V-shaped head | Disassembly and dimensioning; barrette orientation choice; CAD; half-head on one side, then full head; measurement of the unread band | 8 to 15 |
| 3. Binding camera | Sensor and optics selection; polarized lighting; junction of the two glasses; geometric and colorimetric calibration | 12 to 18 |
| 4. Motorized cradle | Kinematics (lifting, self-centering half-crads); sizing; force control; risk analysis and safety | 10 to 20 |
| 5. Software | Orchestrating the cycle, initially on A4 scanners; acquisition of the three sources; alignment, color balancing, and fusion; export to OCR pipeline | 3 to 23 |
| 6. Testing and handover | Measurement campaign; digitization of three test books; assembly manual; report and presentation | 21 to 26 |

The first week begins on Monday, December 28, 2026. The twenty-sixth week ends on Sunday, June 27, 2027. The internship concludes on Monday, June 28.

Continuously: a daily logbook and Git repository; contributions to the open-source software when needed (choosing a device among two, validating Linux operation); illustrated progress updates for the monthly donation campaign of **Commun des livres**.

The batches are ordered so that a useful result exists at each milestone, even if the subsequent steps are delayed: a small V-shaped head in A4 format, then a characterized bench, then a half-head, then a full head, then the restored binding, then the automatic cycle.

# 5. Deliverables

- The trial run summary: what translates from A4 scanners to A3 format, and what does not.
- A functional prototype and its numbered bill of materials.
- Design files (CAD, electrical schematics, microcode, software) in a public repository.
- A test report: each criterion from section 6, measured, with its protocol and raw data.
- A manual enabling a third party to rebuild the machine.
- Three fully digitized sample works, from cover to searchable text.
- The report and presentation required by the school.

# 6. Success Criteria

| Criterion | Success Threshold | Target |
| --- | --- | --- |
| Useful format per page | 297 × 420 mm (A3) | 304 × 426 mm |
| Resolution measured on areas read by the bars | ≥ 294 ppi (300 nominal) | 600 ppi |
| Image quality on these areas (FADGI 2023, bound volumes, general collections) | 2 stars | 3 stars |
| Unrestored binding strip, per page | ≤ 15 mm without camera | 0 mm with camera, strip restored at least at 190 ppi |
| Offset between bar and camera | < 1 mm | < 0.3 mm |
| Throughput at 300 ppi, pages turned manually | ≥ 150 pages per hour | ≥ 250 pages per hour |
| Placing effort | measured, adjustable, capped by hardware | regulated to ± 10% of target |
| Acceptable book thickness | 60 mm | 100 mm |
| Reproducibility | plans and bill of materials published | manual successfully followed by a third party |
| Prototype material cost | ≤ €5,000 TTC | ≤ €4,000 TTC |

The image quality thresholds come from the 2023 FADGI recommendations for bound volumes. Their details, the throughput assumptions, and the measurement protocols are in [[Lulilo Note de présentation]].

# 7. Schedule

```mermaid
gantt
    title Planning du 28 décembre 2026 au 28 juin 2027
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Se faire la main
    Début du stage (28/12)                        :milestone, debut, 2026-12-28, 0d
    Lot 0 Appropriation et plan d'essais          :l0, 2026-12-28, 2w
    Galop d'essai sur scanners A4 de récupération :g0, 2027-01-04, 4w
    J0 Galop d'essai conclu (29/01)               :milestone, j0, 2027-01-29, 0d
    section Mesurer
    Lot 1 Caractérisation du VF3240               :l1, 2027-01-25, 4w
    J1 Banc caractérisé (19/02)                   :milestone, j1, 2027-02-19, 0d
    section Tête en V
    Lot 2 Demi-tête puis tête complète            :l2, 2027-02-15, 8w
    J2 Bande non lue mesurée (12/03)              :milestone, j2, 2027-03-12, 0d
    J3 Tête complète (09/04)                      :milestone, j3, 2027-04-09, 0d
    Lot 3 Caméra de reliure                       :l3, 2027-03-15, 7w
    J4 Reliure restituée (30/04)                  :milestone, j4, 2027-04-30, 0d
    section Berceau
    Lot 4 Berceau motorisé                        :l4, 2027-03-01, 11w
    J5 Cycle automatique (21/05)                  :milestone, j5, 2027-05-21, 0d
    section Logiciel
    Lot 5 Orchestration, recalage, fusion         :l5, 2027-01-11, 21w
    section Transmettre
    Lot 6 Recette, notice, rapport                :l6, 2027-05-17, 6w
    J6 Recette prononcée (18/06)                  :milestone, j6, 2027-06-18, 0d
    Fin du stage (28/06)                          :milestone, fin, 2027-06-28, 0d
```

A4 scanner tests begin on Monday, January 4. On Friday, January 29, the intern submits the transposable methods summary to the VF3240.

Bars cover entire weeks. Week 21 begins on the Monday of Pentecost, counted as a non-working day. Therefore, acceptance tests begin on Tuesday, May 18.

# 8. Conditions

- **Duration and pace.** Six months, from Monday, December 28, 2026, to Monday, June 28, 2027, at 35 hours per week. The schedule includes 26 working weeks followed by a closing day.
- **Location.** Fretin (59273), in Logikascium premises: design workstation, test bench, 3D printing, and standard tools. Glass cutting and machining are outsourced to vendors or performed in a shared workshop. *To be confirmed.*
- **Stipend.** Minimum legal rate, i.e., 15% of the social security hourly ceiling: €4.50 per hour in 2026 and 2027, the hourly ceiling for 2027 remaining unchanged at approximately €690 for a 22-day month. Half of the transportation subscription covered. *Amount to be confirmed.*
- **Mentorship.** Michaël Launay. Weekly check-in, review at each milestone, weekly journal review.
- **Intellectual property.** Open project: hardware, software, and documentation published under free licenses, with the intern credited as author of their contributions. The corresponding clause will appear in the agreement.
- **Safety.** Very low voltage, capped forces, emergency stop. Risk analysis is part of batch 4 and precedes any movement of the cradle. 

# 9. Required Profile

- Engineering student at JUNIA HEI in 5th year, majoring in Mechanical Design or with a mechatronics focus.
- Mechanical design and CAD; manufacturing and prototyping (3D printing, assembly, adjustment).
- Fundamentals of control electronics: stepper motors, force sensors, microcontrollers.
- Python; comfortable working under Linux and with Git, or willing to become proficient quickly.
- Appreciated skills: image processing (OpenCV), basic optics knowledge, reading Rust code, technical written English.
- Above all: the desire to measure before asserting, and the habit of documenting what has been done.

# 10. Apply

Send to michaellaunay@logikascium.com a CV, a few lines about an object you designed and built yourself, and a link to a project repository or folder if you have one.

> [!note] Related notes in this vault
> [[Lulilo Note de présentation]] (design, state of the art, risks, budget) · [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] (what happens to the images) · [[Projet Encadré]] (Biblioteko, the library the machine will feed) · [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|OSIA course]] (the working and documentation method).
