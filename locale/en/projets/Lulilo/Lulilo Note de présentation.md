---
schema_version: 1
uid: 01M8H6X3QC167ZD8HP9RNZARHY
titre: 'Lulilo: Open-Source Scanner for Large-Format Books with Motorized V-Cradle — Presentation Note'
aliases:
- Lulilo
- Scanner à berceau automatique
- Scanner de livres grand format à barrettes CIS
type: document
statut: a-relire
para: projet
domaines:
- recherche
themes:
- numerisation
- scanner-diy
- fabrication
- optique
- mecatronique
- vision-par-ordinateur
- materiel-libre
- bibliotheques
resume: 'Comprehensive presentation of the Lulilo project: an open-source scanner for bound books up to A3 size per page, opened at 100°, featuring a V-shaped glass head containing two CIS strips recovered from Viisan VF3240 scanners, supplemented by a cross-polarized camera for the binding area and a motorized cradle with controlled force. State of the art since Hiroshi Yanagisawa, established facts by the open-source VF3240 driver, analysis of the three bottlenecks (binding, camera, cradle), software architecture, testing criteria based on FADGI 2023, risks, preliminary trial on recovered A4 scanners, milestones and schedule from December 28, 2026, to June 28, 2027, budget, licenses, decisions to be made, and references.'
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
uid_source: 01M8H6X3QC8DKP33EFCG7B7K56
empreinte_source: 8b7599494f69c1a030ff26f55ab02079
---
# Lulilo: A Free Scanner for Large-Format Books

> [!abstract] Purpose
> Digitize bound books up to A3 size per page, opened at 100° only, with the clarity and lighting of a flatbed scanner, for a few thousand euros in equipment. The scanning head is a glass V against which a motorized cradle presses the book. Inside, two CIS strips recovered from Viisan VF3240 scanners each scan one page. Above, a polarized camera photographs the binding area that the strips cannot reach. The software stitches the three images together and passes them to the OCR chain. Plans, code, and documentation will be free.

> [!warning] Status as of November 30, 2026
> Nothing has been built yet. This note compiles what is established, what has been calculated, and what remains to be measured, distinguishing them by a letter: **S** for a sourced fact (the reference follows in brackets), **C** for a calculation made here based on sourced facts, **H** for a hypothesis to be verified on the bench. A design relying on an **H** is not finalized. Lulilo, meaning "cradle" in Esperanto, is a working name.

> [!info] How to read this document
> The next page summarizes everything. Sections **1 and 2** explain where the idea comes from and what it is. Section **3** compiles what is known about the repurposed scanner. Sections **4 to 6** address the three main challenges: the binding, the camera, and the cradle. Section **7** describes the software, Section **8** what the machine must prove, Section **9** what could go wrong. Sections **10 to 13** are practical: trial run and batches, budget, licenses, decisions to be made. A glossary and references conclude the note. The internship topic that follows is in [[Lulilo Sujet de stage]].

# In a nutshell

| | |
| --- | --- |
| **What** | A prototype book scanner: a glass V-shaped head containing two CIS strips, a camera for the binding area, and a motorized cradle with controlled force. |
| **For which books** | Bound books, up to 304 × 426 mm per page, i.e., A3 and a book opened near A2 size; opened at approximately 100°. |
| **For whom** | Associations, libraries, archives services, genealogists, and collectors. The project **Le Commun des livres** plans to digitize *La Maison Rustique* first. |
| **Why now** | An A3 CIS sensor scanner costs €399 [5]; a free driver documents its protocol since autumn 2026 [3]; the local OCR chain is ready. |
| **What's new** | Housing flatbed scanner CIS strips in a V-shaped head. The idea was considered and then set aside by the DIY Book Scanner community due to inability to approach the binding [8]. Lulilo addresses this point with an auxiliary camera. |
| **Cost** | Approximately €4,800 VAT included for prototype equipment, plus a six-month internship stipend of around €4,000. |
| **When** | A six-month internship, from December 28, 2026, to June 28, 2027. It begins with a trial run on recovered A4 scanners, followed by six milestones, with a usable result at each. |
| **What could fail** | The actual width of the unreadable binding area, focusing the CIS strips outside their housing, and their behavior once tilted. These three points are measured before any manufacturing begins.

# 1. Starting Point

## 1.1 Logikascium and the Knowledge Chain

Logikascium works on the entire knowledge chain: digitization, curation, organization, translation, automation, AI exploitation, security, and distribution. The middle and later links are well-equipped. Local multimodal model-based character recognition, conversion to Markdown, segmentation, indexing, and querying are described in [[Chaîne complète de numérisation OCR Markdown traduction RAG local]]. The topic of [[Projet Encadré]] presents the pedagogical requirements for a decentralized digital library.

**The Common of Books** brings together these works to preserve ancient books and share knowledge. Lulilo is the scanner of the project. Biblioteko V2 must allow multiple libraries to keep copies and apply the access and distribution conditions specific to each work. *The Rustic House* will be the first digitized collection.

The first link, however, still depends on available equipment. For a pocket book or an in-octavo, the equipment exists at all price points. For a large book, it only exists at two extremes: DIY, which caps resolution, and professional machinery, which caps accessibility.

## 1.2 The Problem of Large Formats

By "large format," we mean a book whose page approaches A3: 297 × 420 mm, or a book open to 60 cm wide. This is the domain of ledgers, atlases, music collections, art books, albums, and part of bound periodicals. These works have four problematic properties.

They are **heavy**: several kilograms, sometimes more than ten. They are **fragile on the spine**: opening them to 180° on glass forces the binding, which is precisely what V-shaped cradles aim to avoid. They require **many points**: an A3 page at 300 points per inch represents 17 million points, 31 million at 400, and 70 million at 600 (C). Finally, they are **difficult to illuminate**: a double-page A2 format under glass reflects even the slightest glare.

Resolution is calculated. The table provides, for several sensors, the maximum sampling resolution on an A3 page framed as tightly as possible, with no margins (C).

| Sensor | Maximum resolution on an A3 page |
| --- | --- |
| 12 Mpx phone or camera (4,000 × 3,000) | ≈ 240 ppi |
| 24 Mpx device (6,000 × 4,000) | ≈ 340 ppi |
| 45 Mpx device (8,256 × 5,504) | ≈ 470 ppi |
| 61 Mpx device (9,504 × 6,336) | ≈ 540 ppi |
| VF3240 CIS bar in 600 ppi mode | 600 ppi, or 72 Mpx per page [3] |
| The same in 1,200 ppi mode | 1,200 ppi, or 290 Mpx per page [3] |

It refers to sampled points; the actual resolution also depends on the optics, for both the camera and the scanner. However, the order of magnitude is sufficient: the Bibliothèque nationale de France currently digitizes its printed materials in color or grayscale at a minimum of 400 ppi (S) [18], and a 24 Mpx camera does not reach this on an A3 page.

The cost of machines capable of doing so remains a factor. A 2008 report from the University of Southampton noted a catalog price of €125,000 for one of the robotic scanners presented at a professional trade show (S) [13]. Current models are sold on quotation.  

## 1.3 What Exists

| Family | Example | Principle | Announced speed | Limit for our need |
| --- | --- | --- | --- | --- |
| Consumer zenithal | CZUR ET24 Pro [14] | a camera above the book lying flat, curvature corrected by software | double-page view, nearly instantaneous | book open at 180°; resolution limited to A3; approximately $650 |
| Artisanal V cradle | Archivist [7], Book Shooter [6], V-cradle from Bibliohack [9] | V-shaped cradle and glass, one or two phones or cameras | operator speed | resolution limited by sensors, reflections, lighting expertise |
| Professional V cradle | Qidenus Smart, Mastered, Robotic [12] | V-shaped cradle and glass at 100°, CMOS sensors, from manual to robotic with motorized glass | up to 1,500 pages per hour in semi-automatic mode | price |
| Prism robot | Treventus ScanRobot [11] | book open at 60° only, capture through a prism, pages turned by air flow | up to 2,500 pages per hour | price |
| Linear | Linear Book Scanner [10] | book moves back and forth over two sensors; each pass flips a page via suction | automatic | open design; book slides on the machine, which we do not consider for heavy or fragile books |
| Flat with flush edge | Plustek OpticBook [8] | one page at a time, book hanging at the edge of the glass | slow | 5–8 mm unread at the edge, according to users; page-by-page handling |

Two lessons. First, all machines that spare the binding open the book in a V shape, between 60° and 100°, and press the pages against a transparent surface. Second, Treventus shows that a prism-shaped head, housed in the book's opening and carrying the capture, is a proven architecture: it has been commercialized since 2007 (S) [11]. Lulilo adopts the same principle with vastly different means.

## 1.4 The legacy of Hiroshi Yanagisawa

The accessible V cradle owes much to Hiroshi Yanagisawa. His *Book Shooter* series demonstrated that a lightweight frame, a V cradle, a movable glass, and a simple phone were sufficient to properly digitize a standard-sized book; the *Book Shooter 6* is foldable and targets a format close to A4. In 2020, he published two more ambitious prototypes, one semi-automatic and the other turning pages on its own (S) [6]. His channel no longer publishes, and his videos lack detailed plans: it was DIY Book Scanner forum members who measured the dimensions and built replicas of the *Book Shooter MK-V* (S) [7].

Yanagisawa pioneered the V cradle, its kinematics, and ergonomics. He remained with the camera. Yet it is the camera that limits the format. With a 12 Mpx phone, resolution drops below 300 ppi once the page exceeds A4 (C). With a 24 Mpx camera per page, resolution reaches 340 ppi on A3, not the 400 ppi of libraries, and achieving such a reflection-free surface becomes the real challenge. Lulilo keeps the cradle and changes the sensor.

## 1.5 What has changed in 2026

Four things make the project feasible today that were not possible five years ago.

1. **A cheap A3 sensor.** The Viisan VF3240 is an A3 flatbed CIS sensor scanner, sold for 399 € (S) [5]. Two units cost 800 €.
2. **A free driver.** In autumn 2026, Michael Steil published a Rust driver for this scanner, including the full USB protocol specification and a hardware verification log (S) [3]. The scanner is no longer a black box: calibration, motor, lamp, and line reading are controlled individually.
3. **A mature downstream chain.** Multimodal local OCR models take advantage of clean, regular images; they did not exist in this form when the DIY community made its choices.
4. **High-resolution backup cameras.** 20- to 64-megapixel modules cost between a few tens and a few hundreds of euros today: enough for a narrow strip, but not enough for a full A3 page.

# 2. The idea

## 2.1 The principle

```text
              caméra de reliure
                     ▼
     ╲               ┆               ╱
      ╲  ▭           ┆           ▭  ╱        ▭   barrette CIS, à l'intérieur de la tête
       ╲             ┆             ╱
        ╲            ┆            ╱          ╲ ╱ vitres : barrettes sur la face intérieure,
         ╲           ┆           ╱               pages plaquées sur la face extérieure
          ╲          ┆          ╱
           ╲         ┆         ╱
            ╲ ░░     ┆     ░░ ╱              ░░  bande que les barrettes n'atteignent pas,
             ╲░░     ┆     ░░╱                   photographiée par la caméra
              ╲░░    ┆    ░░╱
               ╲░    ┆    ░╱
                ╲    ┆    ╱
                 ╲   ┆   ╱
                  ╲  ┆  ╱
                   ╲ ┆ ╱
                    ╲┆╱
                     ▲
                  reliure          (coupe perpendiculaire à la reliure ; le berceau, non dessiné,
                                    pousse le livre ouvert vers le haut contre les deux vitres)
```

The head is fixed. It consists of two glass panes assembled in a V-shape, point down, and a closed casing containing two mechanisms of the VF3240: bar, carriage, guidance, belt, motor, electronic board. Each bar slides along the inner face of a pane and reads, through it, the page pressed against the other side. A camera looks at the bottom of the V from above, along the plane of symmetry.

The cradle is mobile. Two half-craddles hold the open book; a motorized axis raises them until contact, with force sensors stopping the ascent at the set point. The operator only needs two gestures: turn the page when the cradle is at the bottom, restart the cycle.

## 2.2 Why CIS bars

A CIS bar is a line of photodiodes as long as the page is wide, topped with a microlens array and flanked by its own LEDs. It reads at scale 1, in contact. Four consequences interest us.

- **Resolution does not depend on format.** The bar delivers the same number of points per inch at the edge as at the center, over 30 cm as over 3.
- **No distortion or perspective.** The image is an orthographic projection: no lens correction, no refocusing needed from one book to another.
- **Lighting is embedded and uniform.** The LEDs travel with the sensor, a few millimeters from the page; ambient lighting does not matter.
- **No glass reflection.** The LEDs illuminate at an angle, a few millimeters away; their reflection on the glass does not return to the photodiodes.

These are exactly the four challenges of photographing a large book under glass.

## 2.3 What CIS imposes in return

- **Contact.** The depth of field of a microlens array is measured in tenths of a millimeter: approximately 0.3 mm according to a patent in the field, ±0.5 to 2 mm for industrial bars (S) [19]; DIY forum members settle on 1 mm above the glass (S) [8]. The page must therefore be pressed flat, and the glass must remain flat under pressure.
- **An unscanned strip near the binding.** The bar and glass both have thickness; neither allows reaching the edge. This is the subject of section 4.
- **Time.** A camera captures a page in a fraction of a second. The bar takes 12.6 seconds at 300 ppi and 24.8 seconds at 600 ppi for an A3 page (S) [3]. Lulilo will never be a high-speed machine.
- **Color.** Illumination by red, green, and blue LEDs lit in sequence provides less accurate colorimetry than a continuous-spectrum white light source. For text and line art, this is irrelevant; for art books, it can be measured and partially corrected (section 8).

## 2.4 Subsystems

```mermaid
flowchart TB
    subgraph TETE["Tête de numérisation en V (fixe)"]
        CISG["Barrette CIS gauche<br/>mécanisme de VF3240"]
        CISD["Barrette CIS droite<br/>mécanisme de VF3240"]
        CAM["Caméra de reliure<br/>avec analyseur"]
        LED["Éclairage LED polarisé"]
    end
    subgraph BERCEAU["Berceau motorisé (mobile)"]
        LEV["Axe de levage"]
        FORCE["Capteurs d'effort"]
    end
    subgraph COMMANDE["Commande"]
        ORCH["Orchestrateur<br/>machine d'états"]
        PIL["Pilote vf3240<br/>Rust, libusb"]
        MCU["Microcontrôleur des axes"]
    end
    subgraph AVAL["Chaîne aval"]
        FUSION["Recalage, couleur, fusion"]
        OCR["OCR, Markdown, recherche"]
    end
    ORCH --> PIL
    PIL --> CISG
    PIL --> CISD
    ORCH --> CAM
    ORCH --> LED
    ORCH --> MCU
    MCU --> LEV
    FORCE --> MCU
    CISG --> FUSION
    CISD --> FUSION
    CAM --> FUSION
    FUSION --> OCR
```

# 3. What we know about the VF3240

Everything below comes from the manufacturer's documentation [1] [2] and especially the free driver [3], whose author reconstructed the protocol from the manufacturer's Linux driver and documented his hardware measurements. These are sourced facts, but based on a single unit: ours will need to confirm them.

## 3.1 Technical specifications

| Feature | Value | Status |
| --- | --- | --- |
| Sensor | Color CIS; three blue, red, and green LEDs lit sequentially per line | S [3] |
| Photodiode line | 18 chips of 1,728 points at 2,400 ppi, totaling 31,104 points over 329 mm | S [3], C |
| Usable area | 304 × 426 mm; fully illuminated width of approximately 305 mm | S [2] [3] |
| Resolutions | 200, 300, 600, 1,200, and 2,400 ppi; color or grayscale; 8 or 16 bits | S [3] |
| Drive | Stepper motor, 600 full steps per inch; origin position sensor | S [3] |
| Full page scan time | 3.9 s at 200 ppi; 12.6 s at 300; 24.8 s at 600; 105 s at 1,200; 407 s at 2,400 | S [3] |
| Calibration before each scan | 2.1 to 2.9 s | S [3] |
| Carriage return time | 5.6 s | S [3] |
| Interface | USB 2.0, identifier `2e5a:d011`; bandwidth capped at 8.5 MB/s | S [3] |
| Housing | 565 × 394 × 61 mm per product specifications; frameless design with narrow edges | S [4] [5] |
| Alternative names | Mysher VF3240, Sanwa PSC12UF / 400-SCN057 | S [3] |
| Price | €399 TTC on Amazon.fr as of November 28, 2026 | S [5] |

## 3.2 What the scanner does before each page

We initially thought the scanner's electronics automatically sought its white calibration stripe upon power-on. The free driver shows otherwise (S) [3]: it is the computer program that controls the calibration, and it performs it before each scan.

1. The carriage moves 225 steps (9.5 mm) from its origin position (C), positioning itself in front of the calibration white stripe just before the glass surface begins.
2. With the lamp off, the program adjusts the analog chain offset to achieve the correct black level.
3. With the lamp on, it fine-tunes the illumination time for each of the three LEDs using a binary search.
4. It captures a white reference by slightly moving the carriage, then a black reference at rest, and deduces for each photodiode an offset-gain pair.
5. It transfers these tables to the scanner's circuit, which applies them during scanning.

The carriage then proceeds to the page without returning to the origin.

## 3.3 Three known issues, fixed by the free driver

- **Color misalignment.** The three LEDs illuminate sequentially as the carriage advances. As a result, red and blue are offset relative to green: by 0.42 and 0.72 lines at 2,400 ppi, and approximately 0.28 and 0.59 lines at 300 ppi. The manufacturer's driver leaves this offset uncorrected; the free driver resamples the two channels.
- **Jerkiness in movement.** At 2,400 ppi, one motor step equals four lines, and the carriage does not glide smoothly—it sticks and jumps. The lines are not evenly spaced. This phenomenon also occurs at 1,200 ppi and disappears at 600 and 300 ppi. The free driver measures the actual spacing in the image and resamples accordingly.
- **Gaps between chips.** At each junction between two of the eighteen chips, 3.3 to 5.4 points are missing (at 2,400 ppi), and each chip is offset from its neighbor in the scanning direction, up to 1.3 lines (14 µm). The free driver fills and realigns these gaps, provided a test pattern is measured once per unit (taking about 15 minutes).

The author also notes that the apparent gap at a junction varies by half a point depending on how the sheet rests on the glass, which they attribute to the microlens array seams.

## 3.4 What this means for the project

1. **Calibration is a software matter.** Since it is the program that performs it, there is no inherent reason to do it only once, store the tables, and reuse them, or to place the white reference elsewhere (H). If this is confirmed in the bench test, the constraint of keeping the white band "at the exact original distance" disappears. In doubt, the first head keeps it.
2. **The carriage is not stopped at the end of travel.** The scanner circuit has no software limit: only the number of lines requested bounds the movement, and the driver author hit the mechanical stop by requesting an extra centimeter (S) [3]. In a head whose geometry is no longer original, each stroke must be bounded by our software and by a cushioned stop.
3. **The lamp and motor are controlled separately.** A line can be read while stopped, and LEDs can be turned on or off as needed. This allows for clean alternation between the bars and the camera (section 5.5) and the construction of diagnostic tools.
4. **The free driver has only run under macOS.** Its code has nothing specific to this system and compiles under Linux, but no one has yet tried it with a scanner (S) [3]. It also opens the first device it finds: to control two scanners, it must be taught to choose. These are the two first tasks of lot 1, and two useful contributions for all. As a fallback, the manufacturer provides a binary SANE driver for Linux (S) [3].
5. **Color shift matters for the recipe.** FADGI recommendations tolerate less than half a point of difference between channels at the 3-star level (S) [17]. At 300 ppi, the 0.59 line of blue exceeds this threshold (C): without the free driver's correction, the target level is unattainable.
6. **Flatness also matters for geometry**, not just for sharpness, since the deviation at the joints depends on the position of the page.

# 4. First Lock: Binding

## 4.1 Why the bar cannot reach the edge

Let $\varphi$ be the head's opening angle and $t$ the glass thickness. The two glasses meet with a miter cut. Their outer faces, the ones touching the pages, meet at the edge. Their inner faces, where the bars slide, meet higher up. A bar looks perpendicular to its glass: even reduced to a line without thickness, it would only see the page starting from a retraction

$$e = \frac{t}{\tan(\varphi/2)}$$

measured from the edge. To this is added the distance $c$ between the photodiode line and the part of the carriage that hits the angle, and a working clearance $j$. The unread band thus equals, for each page:

$$d = e + c + j$$

| Retraction $e$ (C) | 3 mm glass | 4 mm glass |
| --- | --- | --- |
| Head at 90° | 3.0 mm | 4.0 mm |
| Head at 100° | 2.5 mm | 3.4 mm |
| Head at 110° | 2.1 mm | 2.8 mm |

The term $e$ is small. It is $c$ that dominates, and it depends on the bar orientation: half a carriage width in one case, a bar end in the other. Our initial estimates, 10 to 18 mm per page, assume $c$ between 6 and 13 mm (H). Actual measurements are taken during disassembly. This is the first measurement of lot 2, and it dictates everything else.

## 4.2 Two ways to orient the bars

| | A. Parallel to the binding | B. Perpendicular to the binding |
| --- | --- | --- |
| Carriage movement | descends the slope, from the page edge toward the binding | follows the binding, from head to foot of the book |
| Maximum page (height × width) | 305 × 426 mm: Italian format | 426 × 305 mm: A3 in portrait |
| What limits approach to the binding | half-width of the carriage | end of the bar: non-useful photodiodes, slack |
| Effect of gravity | motor holds then lifts the carriage on a 40 to 45° slope | carriage rolls horizontally, but its weight pulls it toward the binding and loads the guidance |
| End of travel | toward the edge: critical point (section 3.4) | at the ends of the head, as originally |
| Origin position and white band | at the top of the slope | at head or foot, outside the page area |
| Camera field of view | clear when carriages are raised | clear when carriages are parked at end of travel |

Only orientation B yields A3 in portrait, which is the format of registers and most large books. This is our working assumption. It shifts the difficulty to the end of the bar. However, the free pilot log indicates that both ends of the line are not equal: at 300 ppi, the line begins with over two hundred points without image and ends with a dark zone of approximately 2 mm (S) [3]. Knowing where the first useful photodiode is located relative to the side of the bar housing, at each end, will determine which way to orient each bar.

## 4.3 The carriage ballet

In orientation B, both bars have one end in the head corner. Two identical scanners are not symmetrical with respect to each other: to present the same end to the binding, one of them must be flipped, and their origins end up at the opposite end. The carriages then cross midway, and their ends cannot occupy the same corner at the same time (C).

Three options are possible: scan one after the other, with the second starting behind the first while it retracts faster than it extends; keep both origins on the same side and accept a wider band on a page; flip one bar within its carriage and reverse the point order via software. The first requires no mechanical modification and costs about a dozen seconds per double page at 300 ppi. The choice will be made with the measurements in hand.

## 4.4 Four ways to handle the band

| Variant | Principle | Binding restored | Cost and risk |
| --- | --- | --- | --- |
| V1. Single bars | accept the unread band | no: suitable for books with inner margins exceeding the band | none |
| V2. Camera in axis | a camera above the head photographs the bottom of the V (section 5) | yes, at lower resolution | moderate: optics, polarization, fusion |
| V2 bis. Two grazing cameras | each camera, placed at the top of a glass, looks along the glass at the band on the opposite glass, almost face-on | yes, without perspective shortening | to be studied: bulk, field clear only when carriages are parked (H) |
| V3. Modified carriage | a redesigned bar holder, narrower or beveled, reduces $c$ | partially | high: touching guidance and focus |

V1 is the fallback, and it already has merit: many large books have inner margins of several centimeters. V2 is the reference. V2 bis deserves a cardboard mockup before being dismissed. V3 is only considered if measurements show an easy gain. 

## 4.5 An additional argument for the camera

Near the fold, the page of a bound book does not follow the glass: it curves toward the back of the notebook and moves away from the glass by more than a millimeter on the last few centimeters, especially if the book is thick and tightly bound (H). In this area, a bar would be blurry even if it could descend there. The camera, whose depth of field is measured in centimeters, is the right tool precisely where the CIS no longer is. The division of labor between the two sensors is therefore not just a mechanical workaround.

# 5. Second Lock: The Binding Camera

## 5.1 How Many Points

The band to be photographed measures 426 mm along the binding, and on either side of the fold, the width of the unread band plus a 5 to 10 mm overlap with the bar image: 25 to 30 mm per page (H). The camera views it at an angle. On an inclined glass, points cluster by a factor of $\sin(\varphi/2)$ along the slope: 0.71 for a head at 90°, 0.77 at 100° (C).

| Camera Sensor (long side) | Along the binding | Across the slope, head at 100° | FADGI resolution threshold met |
| --- | --- | --- | --- |
| 12 Mpx (4,056 points) | 240 ppi | 185 ppi | none |
| 20 Mpx (5,472 points) | 325 ppi | 250 ppi | 2 stars |
| 24 Mpx (6,000 points) | 360 ppi | 275 ppi | 2 stars |
| 45 Mpx (8,256 points) | 490 ppi | 375 ppi | 3 stars |
| 64 Mpx (9,152 points) | 545 ppi | 420 ppi | 3 stars and beyond |

These values assume that the long side of the sensor exactly covers the 426 mm; margins must be subtracted. The conclusion is clear: a 12 Mpx sensor is insufficient, 20 Mpx provide a readable band, and it is necessary to exceed thirty megapixels—ideally around forty, including margins—to ensure that the binding band meets the 300 ppi standard of the rest of the page (C).

## 5.2 What the Camera Sees Through the V

The camera looks along the plane of symmetry. Its rays hit each glass at an angle of $90^\circ - \varphi/2$: 45° for a head at 90°, 40° for a head at 100°. Three effects follow.

**A shift due to refraction.** A parallel-faced slab traversed at an angle shifts the ray without deviating it, by

$$\delta = t \sin\theta \left(1 - \frac{\cos\theta}{\sqrt{n^2 - \sin^2\theta}}\right)$$

amounting to 0.9 mm for a 3 mm glass at 40° and 1.1 mm for a 4 mm glass, with glass having an index of 1.52 (C). This shift is constant across each glass: calibration absorbs it.

**A blind spot at the fold.** The two glasses shift in opposite directions. The camera therefore sees neither page for 1 to 1.5 mm on either side of the edge (C). This is the fold's interior: nothing can be read there.

**A depth to cover.** Between the fold and the top of the band, the page rises by approximately 20 mm, to which is added the curvature of the notebook's back. At 40 or 50 cm distance with a closed aperture, this poses no difficulty; the scene is static, and the exposure can be long.

## 5.3 Crossed Polarization

The principle is standard. Light is shone through a polarizer, and the image is captured through a second polarizer rotated by 90°, the analyzer. Reflection on the glass retains the polarization of the illumination: the analyzer blocks it. Paper, however, diffuses light while depolarizing it: half passes through. The result is the page image without the glass reflection.

In a V, two additional precautions apply.

**Axis orientation.** A glass pane tilted at an angle does not treat light polarized in the plane of incidence and light perpendicular to it in the same way. If the lighting is polarized between the two, each passage and each reflection alters its state, and the analyzer no longer extinguishes it. Therefore, the polarizer must be aligned with one of the two principal directions: electric field perpendicular to the spine, or parallel. The first is correct: at 40° incidence, a glass surface then reflects less than 2% of the light, compared to 8% in the other orientation (C). The analyzer is placed parallel to the spine.

**The glass itself.** Tempered glass, or ordinary glass tightly clamped in its frame, becomes birefringent under stress: it rotates polarization and allows reflective spots to pass through. The glass panes will be annealed glass, not tempered, placed without clamping on a flexible gasket.

This extinction is strict at the center of the band. Toward the head and foot of the book, rays arrive at an angle in the opposite direction, and a residual reflection is to be expected; the lighting arrangement, for example two parallel ramps along the spine, is part of the trials (H). Polarization also costs between two and three stops of light (C), which long exposure compensates for.

## 5.4 Glass panes and their junction

- **Thickness.** A CIS bar is set for a given glass pane. The head panes will have the thickness of the original glass, to be noted during disassembly, unless the carriage blocks are recalibrated (H).
- **Material.** Extra-clear glass, low in iron, to avoid tinting the camera image green when viewed at an angle.
- **Flatness under load.** A 305 × 426 mm glass pane supported at its edges and loaded with 60 N deflects at its center by approximately 0.07 mm in 4 mm thickness and 0.16 mm in 3 mm (C). This is on the same order as the depth of field of the bar: the frame must support the glass as closely as possible, and the load remain moderate.
- **Junction.** The two beveled edges are polished and glued with UV-curing optical adhesive whose index is close to that of glass, for example 1.56 for 1.52 (S) [20]. The junction then reflects almost nothing, about 0.02% (C), and stops drawing a parasitic line above the fold. This adhesive is not structural: it is the frame that holds the glass panes.
- **Bevel.** A half-millimeter chamfer prevents both cutting into the book's bottom and chipping the glass. The cradle leaves a clearance for the spine: the bevel never forces into the fold.
- **Interior.** Closed casing, black-flocked walls, cleaning access: a dust particle on the inner face of a glass pane ends up on all pages.

## 5.5 When to illuminate

The LED bars are not polarized. If lit during the camera exposure, they would bring back the reflections that polarization suppresses. Conversely, the camera lighting would distort the reading of the bars. Therefore, the two lighting systems are never turned on simultaneously, and the camera triggers only when carriages are positioned outside its field. The free driver takes control of each scanner's lamp (section 3.4); the conductor then only needs to order the steps.

# 6. Third lock: the cradle

## 6.1 Kinematics

**The head is fixed, the cradle moves up.** The alternative, a head that descends like the glass in artisanal cradles, would require moving two scanner mechanisms, a calibrated camera, and their cables for each page. Here, the moving part carries only the book.

**Two inclined book cradles** receive the two pages of the book. Their angle matches that of the head. Their spacing is adjusted to the thickness of the spine. They rest on a carriage that can slide laterally: as pages are turned, the thickness shifts from one side to the other, and the fold moves; it is the head itself, as it engages into the opening, that centers the book. Professional machines also align their cradle with each page, automatically (S) [11].

**The lifting axis** is a screw driven by a stepper motor, guided by two columns or two rails. Its stroke must allow, with the cradle at the bottom, a 30 cm page to be turned: approximately the width of the page (H), to be verified on a mock-up before ordering the guides. An irreversible screw holds the position without power during scanning.

## 6.2 The force

Four force sensors placed under the cradle measure the sum of the supports. With the book placed and the cradle at the bottom, zero is set; everything added afterward is the clamping force.

The lifting occurs in two phases: a fast approach to just before the contact height memorized from the previous cycle, then a slow approach to the target. The cradle stops, the screw holds, and the bars sweep.

What target? Amateur cradles typically use the weight of their glass, one to three kilograms, for a standard-sized book (H). For an A3 page, we expect several tens of newtons (H). The correct value is measured: the sharpness is evaluated based on the force applied to real books, and the smallest sufficient force is retained. A layer of foam between the cradle and the book distributes the pressure and tolerates irregularities in binding.

## 6.3 Safety

A motorized cradle that presses a book against glass can pinch a hand, crush a binding, or break glass. Four barriers, in order of robustness:

1. **By design**: motor current is limited so that the maximum force of the axis, with the motor locked, remains harmless; the entire system operates at very low voltage.
2. **By measurement**: beyond the force ceiling or in case of sudden variation, the microcontroller stops and lowers the cradle, without involving the computer.
3. **By command**: lifting requires a sustained operator action, via pedal or button; an emergency stop cuts power.
4. **By protection**: glass edges are inaccessible, a casing surrounds the head, and safety glasses are worn during testing.

A written risk analysis precedes the first movement. The prototype remains an internal testing tool: it is not marketed. When a motorized machine or kit is distributed, it would fall under the European Machinery Regulation, applicable from January 20, 2027 (S) [21]. The project publishes plans, not machines.

## 6.4 Turning pages

In this first machine, the operator turns the page by hand, with the cradle at the bottom. The term "automatic" describes the cycle: lift, clamp, sweep, photograph, lower.

An automatic page turner exists: by air flow at Treventus (S) [11], by mechanical finger at Qidenus (S) [12], in the prototype with automatic page turning shown by Yanagisawa in 2020 (S) [6], or with a motorized saddle in recent university work (S) [15]. It is difficult to make reliable on ordinary books, and we do not want it on old books until the machine has proven itself. It is a perspective, not a stage requirement.

## 6.5 The cycle

```mermaid
stateDiagram-v2
    [*] --> Repos
    Repos --> Montee : départ du cycle
    Montee --> Placage : contact détecté
    Placage --> Balayage : effort de consigne atteint
    Balayage --> PriseDeVue : chariots rangés, LED des barrettes éteintes
    PriseDeVue --> Descente : image reçue
    Descente --> TournePage : position basse
    TournePage --> Montee : page tournée, action de l'opérateur
    TournePage --> Repos : fin du livre
    Montee --> Arret : effort ou course hors limite
    Placage --> Arret : effort hors limite
    Balayage --> Arret : erreur de liaison ou de chariot
    Arret --> Repos : acquittement par l'opérateur
```

The stopped state always lowers the cradle before yielding control.

# 7. The software

## 7.1 Four layers

- **Acquisition.** An instance of the `vf3240` driver via scanner [3], initially run from the command line, later as a library. The camera is controlled according to its type: libcamera for a Raspberry Pi module, V4L2 for a USB camera, gPhoto2 for a camera body.
- **Axis firmware.** A microcontroller generates steps, reads force sensors and end stops, applies the safety measures from section 6.3 without depending on the computer, and communicates with it via a serial connection.
- **Orchestrator.** A Python program executes the state machine from section 6.5. A book is a session, a session is a folder, and the session state is read from its files: if the power fails at page 212, it resumes at page 212. This is the principle we apply everywhere else, storing state in files rather than in a program ([[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|OSIA course]]).
- **Processing.** Registration, color, fusion, export. It works from the raw images stored, so it can be replayed: better calibration or a better algorithm improves already digitized books.

## 7.2 What to bring to the free driver

| Requirement | Why | Status |
| --- | --- | --- |
| Choose a scanner among multiple options | the driver opens the first device found | to write |
| Work under Linux | developed and tested under macOS; requires a udev rule and a testing campaign | to validate |
| Preserve and reload calibration tables | save 2 to 3 seconds per page, eliminate the white band | to study (H) |
| Limit the travel | no software end stop in the scanner | to write |
| Be called without restarting a process per page | the library interface is announced as not yet implemented | to study |

These contributions are intended to be proposed to the driver's author under their licenses. Everything specific to Lulilo remains in the orchestrator.

## 7.3 Calibrating geometry and color

**Geometry.** A rigid V-shaped target, two plates at the angle of the head bearing a printed grid, is pressed against the glass. The two bars read it at scale 1; the camera photographs it. From this, for each glass, the transformation that maps the camera image into the page coordinate system is derived: a homography, corrected for a residual that absorbs lens distortion and refraction shift. This calibration holds as long as the head is not disassembled.

**Color.** A color target is read by each bar and photographed by the camera at the location of the band. For each of the three sources, a correction toward a common space is calculated. The LEDs of a bar have a narrow spectrum, those of the camera a broad spectrum: the two renders will never perfectly match on all pigments. The difference is measured in ΔE and appears in the test report.

**Uniformity.** The bars have their own per-point correction (section 3.2). The camera receives its correction from a photograph of a uniform white. 

## 7.4 Stitching the three images

For each page, the camera image is rectified into the page coordinate system and resampled at the bar's resolution. The two images overlap by 5 to 10 mm. Two refinements are necessary.

**Local registration.** The calibration is accurate for an object pressed against the glass. Near the fold, the page moves away (section 4.5) and its image shifts by a few pixels. Therefore, alignment is refined in the overlap zone based on the content itself, line by line.

**Blending.** The transition is achieved through progressive mixing, at multiple scales if a simple gradient leaves a visible seam.

We adhere to two rules. The three raw images are always preserved: the merged page is a derivative product that must be reproducible. And each merged page is accompanied by a mask indicating which area comes from which source. Anyone consulting the image in twenty years must be able to determine that the two centimeters near the fold do not originate from the same source as the rest.

## 7.5 What comes out of the machine

```text
livre_<identifiant>/
  00_notice.yaml             titre, auteur, cote, droits, opérateur, dates, réglages
  bruts/
    p0001_g_cis.tif          page de gauche, barrette
    p0001_d_cis.tif          page de droite, barrette
    p0001_cam.dng            bande de reliure, caméra
  calibration/               mires et tables de la séance
  pages/
    page_0001.tif            page fusionnée
    page_0001.masque.png     provenance de chaque zone
  journal.jsonl              un enregistrement par cycle : efforts, durées, erreurs
```

A page, an image, a stable name: this is exactly the input expected by the chain described in [[Chaîne complète de numérisation OCR Markdown traduction RAG local]], which takes over for final rectification, OCR, Markdown structuring, and indexing. Master files are in TIFF; JPEG 2000 and PDF/A are derived from them. These are the three formats recommended by FADGI for bound volumes, and JPEG 2000 is the one used by the BnF (S) [17] [18].

# 8. What the machine must prove

## 8.1 The reference

We take the 2023 FADGI technical recommendations as reference, for the category of general collection bound volumes (S) [17]. They rate a digitization chain from one to four stars across a series of measurements. Here is the essence.

| Measure | 2 stars | 3 stars | 4 stars |
| --- | --- | --- | --- |
| Actual resolution | ≥ 242.5 ppp | ≥ 294 ppp | ≥ 396 ppp |
| Color accuracy, average ΔE2000 | < 5 | < 3.5 | < 2 |
| Color channel position deviation | < 0.8 point | < 0.5 point | < 0.33 point |
| Sampling efficiency (SFR10) | > 70 % | > 80 % | > 90 % |
| Luminance uniformity | < 5 % | < 3 % | < 1 % |
| Noise, L* standard deviation | < 3 | < 2 | < 1 |
| Scale accuracy | ± 3 % | ± 2 % | ± 1 % |

The BnF, on its part, requires a minimum of 400 ppp (S) [18]. The VF3240 does not have a 400 ppp mode: we scan at 600 ppp and then reduce.

## 8.2 Objectives

| Criterion | Pass threshold | Target | Measurement |
| --- | --- | --- | --- |
| Usable page format | 297 × 420 mm | 304 × 426 mm | graduated target |
| Quality on areas read by bars | FADGI 2 stars | FADGI 3 stars at 300 ppp | color and sharpness targets |
| Quality on binding band | readable, ≥ 190 ppp | FADGI 2 stars | same targets, placed at the bottom of the V |
| Unrecovered band per page | ≤ 15 mm without camera | 0 mm with camera, excluding 1.5 mm blind band | graduated target in the fold of a dummy book |
| Seam deviation between bar and camera | < 1 mm | < 0.3 mm, or less than 4 points at 300 ppp | grid crossing the seam |
| Throughput at 300 ppp | ≥ 150 pages per hour | ≥ 250 pages per hour | timing over 200 pages |
| Placing force | measured, adjustable, hardware-limited | regulated to ± 10 % | force sensors calibrated to weight |
| Acceptable book thickness | 60 mm | 100 mm | test books |
| Reproducibility | published plans and nomenclature | successful third-party execution of instructions | third-party review and assembly |
| Material cost | ≤ €5,000 VAT included | ≤ €4,000 VAT included | nomenclature |

The 3-star level on the bars is not achieved. Resolution and geometry do not concern us. Color accuracy, with a three-LED lighting system, is the expected weak point (H): if the average ΔE remains between 3.5 and 5 after correction, the machine will be rated 2 stars and we will state it.

## 8.3 Throughput

| Mode | Scan time | Estimated cycle for two pages | Pages per hour |
| --- | --- | --- | --- |
| 200 ppp, simultaneous scans | 3.9 s | 24 s | ≈ 300 |
| 300 ppp, simultaneous | 12.6 s | 33 s | ≈ 220 |
| 300 ppp, sequential | 2 × 12.6 s | 45 s | ≈ 160 |
| 600 ppp, simultaneous | 24.8 s | 45 s | ≈ 160 |
| 600 ppp, sequential | 2 × 24.8 s | 70 s | ≈ 100 |

These estimates (C) add to the published scan times [3] 2.5 seconds of calibration, 5.6 seconds for carriage return, and 12 seconds to lower, turn the page, raise, and photograph the binding (H). By keeping the calibration and using the page turn to return the carriages, the simultaneous 300 ppp mode drops to 25 seconds, or nearly 290 pages per hour.

For comparison, a professional semi-automatic machine claims up to 1,500 pages per hour, and a robot reaches 2,500 (S) [11] [12]. Lulilo is five to ten times slower. This is not a youth issue—it is the price of the sensor. For a collection of a few dozen or a few hundred large volumes, this is acceptable; for mass digitization, it is not the right machine.

## 8.4 The Protocol

Each criterion is measured on a target, then verified on three test books selected for being difficult in their own way: a large ledger with wide margins, a thick volume with tight binding, and an art book on glossy paper. Sharpness and color analyses rely on free tools distributed by the FADGI program, OpenDICE, and AutoSFR (availability to be verified), or alternatively on an inclined target board and a custom script. Raw images, scripts, and results are deposited in the repository: a measurement that cannot be reproduced by anyone does not count.

# 9. What Can Go Wrong

| Risk | Initial Assessment | Mitigation | Contingency |
| --- | --- | --- | --- |
| The unreadable band is wider than expected | probable | measure before any drawing; choose orientation; camera sized for 40 mm per page | V1 variant for books with large margins |
| The carriage grazes or detaches when tilted | possible | first indicator on A4 scanners from the trial run, then test VF3240 intact on inclined plane, in both orientations (M1) | reduce speed; compensation spring or counterweight; change orientation |
| Focus is lost outside the housing | possible | same glass thickness; measure sharpness as a function of distance; rigid frame | recalibrate carriage pads |
| Calibration no longer converges | possible | keep the white band and original geometry in the first head | retained tables (H); manufacturer's driver |
| Breakage during disassembly: cables, memory module, glass | possible | repeated handling on A4 scanners from the trial run; step-by-step disassembly photos; third scanner | purchase a replacement |
| The open-source driver does not behave under Linux as under macOS | possible | test immediately upon receipt of the first VF3240, during the trial run | manufacturer's SANE driver; macOS workstation for tests |
| Reflections or seam line in the binding band | probable on first test | properly oriented crossed polarization, annealed glass, glued seam, floc | V2 bis variant; software correction of the line |
| Visible seam between memory module and camera | probable | targets, local recalibration, fade | accept a visible but readable seam: OCR is not affected |
| Pinching, crushed book, broken glass | low if barriers are in place, high | section 6.3; tests on non-valuable books | — |
| Perimeter too large for a stage | probable | batches ordered by uncertainty resolved; one publishable result per milestone | stop at achieved milestone; second stage |
| The trial run drags on or falsely reassures | possible | maximum four weeks, written report due January 29; no conclusion on VF3240 without measurement on VF3240 | proceed to VF3240 regardless of the state of the small head in V |
| The VF3240 disappears from the market or changes revision | possible in the long term | note the revision of each unit; models sold under other brands | principles can be applied to another A3 memory module |
| Monthly donations do not cover planned purchases | possible | Logikascium covers the stage startup. Verify funds received before each order. | postpone additional purchases and document the last usable prototype |
| Prior art or patent hinders exploitation | not assessed | open and non-commercial project | prior art search before any commercialization [16] |

# 10. Batches, milestones, resources

## 10.1 A trial run on recovered A4 scanners

The stage does not begin with VF3240. It opens with a trial run on recovered A4 scanners: they cost nothing, and one can break one without regret. It is a small-scale general rehearsal, with the same gestures, measurements, and V-shaped head, on a format where an error would not delay anything.

We expect four things from it.

1. **Getting started.** Open a scanner, clear the glass, locate the white strip, the home position sensor, and the stops, handle the flex cables without breaking them. These actions are best learned on a device destined for the dump rather than on a €399 device.
2. **Refining the method.** Assemble the measurement bench, write the scripts, choose the targets. Everything needed for the VF3240 is tested here, including the inclined plane test and measuring sharpness as a function of distance from the glass.
3. **Seeing the principle in action.** Two A4 mechanisms behind two small V-shaped glasses form a complete scanning head, in the format of a standard book. Here, we verify the geometry of section 4, the coexistence of the two carriages, and, if time permits, the binding camera using crossed polarization.
4. **Initializing the software.** Under Linux, many A4 scanners are controlled via SANE without writing any code. The orchestrator can therefore exist, with two scanners and a camera, before the VF3240 control is finalized.

| Prototype | What we assemble | The question resolved |
| --- | --- | --- |
| G1 | two intact A4 scanners, controlled under Linux, flat then inclined | Is the bench and measurement scripts ready? Can a consumer CIS support being inclined? |
| G2 | one of them disassembled; thickness spacers; glass replaced | Can we disassemble and reassemble without damage? Where are the white strip and stops? At what distance does sharpness collapse? |
| G3 | a small V-shaped head: two mechanisms, two glasses | Is the unread band calculated as expected? Do the two carriages coexist? |
| G4 | a camera above this head, polarized lighting | Does crossed polarization eliminate reflections at the bottom of a V? |

G4 is optional: it is only undertaken if G3 is approved by the end of the fourth week of the internship. The V-cut and glass gluing can be repeated separately on scraps.

**Choosing the scanners.** Models with CIS sensors are required, otherwise the test will not provide insight into contact focus. They are generally recognized by their thinness and power supply via the USB cable alone; thicker models with lamps and mirrors are CCD sensors (H). Two units of the same model simplify the V-shaped head. SANE support is verified model by model before the internship begins.

**What the trial run will not reveal.** Everything specific to the VF3240 remains to be measured: its dimensions, its driver, its calibration, and the behavior of a 33 cm bar on an inclined guide. An A4 bar is shorter, lighter, and guided differently; its ability to handle the incline does not prove that the other will. The trial run reduces the risk of clumsiness and methodological risk. It does not reduce the technical risk of the A3 format.

**Its duration is limited.** The trial run occupies four weeks, from the second to the fifth. It begins on Monday, January 4, 2027, and depends on no deliveries. On Friday, January 29, we document what translates to the VF3240 and what does not, whether the small head works or not. An A4 prototype is tempting to perfect; that is not the project's objective.

## 10.2 A scale of prototypes

On the VF3240, the project then advances through successive prototypes. Each one answers a question, and none is built before the previous one has answered.

| Mockup | What is being built | The question resolved |
| --- | --- | --- |
| M0 | an intact scanner, flat, controlled under Linux by the open-source driver | does the driver work for us? what is the reference quality? |
| M1 | the same scanner on an incline of 40 then 50°, in both orientations | does the carriage maintain its regularity? is the motor sufficient? |
| M2 | shims between a target and the glass | at what distance does the sharpness collapse? |
| M3 | a glass cut to replace the original glass; white band moved; calibration tables preserved | can the glass be changed, the white band moved or removed? |
| M4 | a half-head: a mechanism reassembled behind an inclined glass, facing a real book | what is the actual width of the unread band? |
| M5 | the full head: two mechanisms, two glued glasses | do the two carriages coexist? |
| M6 | the camera, polarized lighting, V-shaped target | is the binding reproduced without reflection? |
| M7 | the motorized cradle and its force sensors | what force is sufficient? is the cycle safe? |
| M8 | the complete machine | are the criteria of section 8 met? |

M0, M1, and M2 do not disassemble anything. If they fail, two A3 scanners in working condition remain.

## 10.3 Lots and Milestones

| Lot | Content | Mockups | Weeks |
| --- | --- | --- | --- |
| 0. Acquisition | state of the art, driver reading, test plan | — | 1 to 2 |
| G. Test Gallop | A4 scanners from recovery: disassembly, control, measurements, small V-head, report | G1 to G4 | 2 to 5 |
| 1. Sensor Characterization | controlling the VF3240 under Linux, measurements flat and inclined, sharpness, calibration | M0 to M3 | 5 to 8 |
| 2. V-Head | disassembly, dimensioning, CAD, half-head then full head | M4, M5 | 8 to 15 |
| 3. Binding Camera | sensor, optics, polarization, glass junction, calibration | M6 | 12 to 18 |
| 4. Motorized Cradle | kinematics, sizing, force control, safety | M7 | 10 to 20 |
| 5. Software | orchestration, first on A4 scanners; acquisition, alignment, fusion, export | all | 3 to 23 |
| 6. Validation and Handover | measurements, sample books, manual, report | M8 | 21 to 26 |

The first week starts on Monday, December 28, 2026. The twenty-sixth week ends on Sunday, June 27, 2027. The internship ends on Monday, June 28.

| Milestone | Week | Date | What is achieved if stopped here |
| --- | --- | --- | --- |
| J0. Concluded Test Gallop | 5 | January 29, 2027 | a small V-head in A4 format, a tested measurement method, the software skeleton, and the list of what transfers to A3 format |
| J1. Characterized Bench | 8 | February 19 | an unprecedented measurement report on the behavior of an A3 CIS scanner inclined and out of its casing, and contributions to the open-source driver |
| J2. Unread Band Measured | 11 | March 12 | a numerical answer to the question the community has asked for fifteen years |
| J3. Full Head | 15 | April 9 | a V-scanner usable by hand for books with wide margins |
| J4. Binding Reproduced | 18 | April 30 | complete pages, including the fold |
| J5. Automatic Cycle | 21 | May 21 | a machine that a non-specialist operator can run |
| J6. Validation Concluded | 25 | June 18 | a qualified, documented, reproducible machine |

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

The bars cover entire weeks. Validation tests begin on Tuesday, May 18, the day after the Monday of Pentecost.

To fit the test gallop into six months, characterization, V-head, camera, and validation each give up one week compared to a sequence that would do without them. The bet is that the already acquired gestures and methods will allow them to regain it.

## 10.4 Resources

A full-time engineering student intern for six months, from December 28, 2026, to June 28, 2027, under the supervision of Michaël Launay ([[Lulilo Sujet de stage]]). A closing day follows the 26 weeks scheduled by JUNIA HEI for the final internship [23]. A4 recovery scanners for the trial run. A Linux workstation, a 3D printer, standard tools. A glass cutter for cutting and polishing glass. If needed, a shared workshop for machining.

# 11. Budget

Prices are public, inclusive prices recorded or estimated by late November 2026. They are to be confirmed by quote at the time of ordering.

| Item | Detail | Total (inclusive) |
| --- | --- | --- |
| **Trial run** | A4 recovery scanners | 0 € |
| **Sensors** | two Viisan VF3240 scanners at 399 € [5] | 798 € |
| | a third unit: spare and destructive testing | 399 € |
| **Binding optics** | 40 Mpx or higher camera, lens, mount | 450 € |
| | LED lighting with high color rendering index, profiles, diffusers, power supply | 150 € |
| | polarizers: film for lighting, filter for lens | 90 € |
| | extra-clear annealed glass sheets, beveled edges polished, two spares each | 260 € |
| | UV optical adhesive [20] and UV lamp | 95 € |
| **Cradle and structure** | aluminum profiles, brackets, fasteners | 380 € |
| | linear guides, drive screws, bearings | 260 € |
| | three stepper motors and their drivers | 170 € |
| | half-crads: plywood, foam, felt | 120 € |
| | four force sensors and their amplifiers | 45 € |
| **Control** | onboard computer, power supply, storage | 190 € |
| | axis board, 24 V power supply, emergency stop, limit switches, wiring | 210 € |
| **Metrology** | color target, sharpness and geometry targets | 220 € |
| **Workshop** | 3D printing, consumables, flocking, hardware | 250 € |
| | second-hand test books, large format | 100 € |
| | **Subtotal** | **4,187 €** |
| | Contingency, 15% | 628 € |
| | **Total equipment** | **4,815 €** |

The third VF3240 is insurance against breakage. If the trial run shows that disassembly is mastered, its purchase can wait until the first incident. The small amount of glass and consumables required for the trial run is covered by the Workshop item.

An internship stipend is also included. From December 28, 2026, to June 28, 2027 inclusive, at seven hours per day Monday to Friday, this amounts to 127 days of presence, or 889 hours (C). This calculation assumes that [public holidays](https://www.service-public.gouv.fr/particuliers/actualites/A19019) are non-working days, including the Monday of Pentecost. At the hourly rate of 4.50 € for 2026 and 2027 [24], the stipend totals 4,000.50 €.

The project therefore costs approximately **8,800 €**, not including supervision time or workshop costs.

Logikascium plans to cover the internship start-up, including the intern's welcome, the first two scanners, and the M0 to M3 prototypes. The internship does not depend on the amount raised. The cradle design and camera selection would begin in March. Before placing each order, Logikascium will verify the available funds and the amount it can advance.

The monthly donation campaign **Le Commun des livres** on Ulule is scheduled to begin on December 28, 2026. It would help fund the scanner, book digitization, character recognition, proofreading, and finalization of Biblioteko V2. The library and public GitHub and GitLab repositories will provide access to distributable editions, including for those who do not contribute. Publication and hosting will continue after the internship.

# 12. Openness and licenses

Lulilo only makes sense if it is reproducible. An association owning twenty registers will not buy a machine; it may instead build one or borrow a neighbor's, if the plans are good.

- **Hardware.** Plans, bill of materials, and manufacturing files licensed under CERN-OHL-S 2.0, equivalent to a strong reciprocity license (proposal).
- **Software.** Orchestrator, microcode, and processing licensed under AGPL 3.0 (proposal). Contributions to the `vf3240` driver follow its licensing terms, MIT or Apache 2.0 [3].
- **Documentation.** CC BY-SA 4.0, as with the public notes in this repository.
- **Measurements.** Raw images, scripts, and test results in the repository, including those that are disappointing.

The internship agreement will specify that the intern's contributions are published under these licenses and that they are credited as authors. The legal framework for software and inventions created by an intern was established by a 2021 ordinance [22]; the clause should be reviewed before finalization.

We have not conducted prior art searches. V-shaped scanning heads have been patented [16], and the Treventus prism technique is protected [11]. This does not hinder an open, non-commercial project; it would need to be examined before any commercialization.

# 13. Decisions to Make

| No. | Decision | Proposal | Deadline |
| --- | --- | --- | --- |
| D1 | Head angle | 100°: more space for carriages in the angle, lower camera incidence, a value already used by professional machines [12] | before ordering the glass, week 9 |
| D2 | Strip orientation | B, perpendicular to the binding, if dimensions allow | week 9 |
| D3 | Glass thickness | same as original glass | after M2 and M3 |
| D4 | Binding treatment | V2, camera in axis; V2 bis prototyped in cardboard | week 12 |
| D5 | Camera | 40 Mpx or higher module controlled by the onboard computer; foldable photo housing | week 12 |
| D6 | Onboard computer | Raspberry Pi 5 if the data rate of two scanners and a camera allows it, otherwise a mini-PC | week 6 |
| D7 | Licenses | CERN-OHL-S 2.0, AGPL 3.0, CC BY-SA 4.0 | before first publication |
| D8 | Name | Lulilo, subject to trademark and domain name checks | before any communication |

# Glossary

| Term | Definition |
| --- | --- |
| **Analyzer** | Second polarizer placed in front of the lens and crossed with the lighting polarizer |
| **Edge** | Line where the outer faces of the two glass sheets meet; it fits into the book's spine |
| **White strip** | Reference placed in the scanner that the strip reads before each page to calibrate |
| **Unread strip** | Area near the spine that the strip cannot reach |
| **Cradle** | V-shaped support holding the open book |
| **Birefringence** | Property of a material, here glass under stress, to alter the polarization of light passing through it |
| **CIS** | *Contact image sensor*: linear sensor as long as the page is wide, reading at 1:1 scale through a microlens array, with its own lighting |
| **ΔE2000** | Measure of color difference; around 1 to 2, the eye barely begins to perceive it |
| **FADGI** | *Federal Agencies Digital Guidelines Initiative*: U.S. federal agencies group publishing heritage digitization recommendations rated from one to four stars |
| **Tab** | Beveled edge cut so that two glass sheets meet at an angle |
| **Inner margin** | Inner page margin, on the binding side. In French, *gutter* refers to the opposite edge, the one turned when flipping pages: this is a false friend of the English *gutter* |
| **Crossed polarization** | Lighting and capture through two perpendicular polarizers to suppress reflections |
| **ppp** | Pixels per inch; one inch equals 25.4 mm |
| **SFR** | *Spatial frequency response*: measure of actual image chain sharpness, derived from a photograph of an angled edge |
| **Head** | Here, the fixed assembly formed by the two V-shaped glass sheets and what they enclose |

# References

**The Detour Scanner**

1. Viisan, VF3240 product page. <https://www.viisan.com/en/product/VF3240.html>
2. Viisan, VF3240 and VF3120 quick start guide: useful area, resolution, connection. <https://manuals.plus/m/429acf46cf3df8b9e6e63c60d3705eaef21b43f76667cd1c2b3b27e2a7685bcc>
3. Michael Steil, *vf3240*, open-source Rust driver under MIT or Apache 2.0 licenses: `README.md`, protocol specification in `docs/protocol/`, verification log in `docs/hardware/README.md`. Status as of November 4, 2026, accessed November 28, 2026. <https://github.com/mist64/vf3240>; associated post: <https://www.pagetable.com/?p=302>
4. iF Design, VF3240 product sheet. <https://ifdesign.com/en/brands-creatives/company/beijing-viisan-technology-co-ltd/16925/portfolio/vf3240-a3-size-flatbed-scanner/4544>
5. Amazon.fr, Viisan VF 3240, price recorded November 28, 2026. <https://www.amazon.fr/Viisan-3240-Scanner-Din-A3-R%C3%A9solution/dp/B07GVN32F4>

**What exists**

6. Hiroshi Yanagisawa, videos: *2020 Semi-Automatic Scanner* <https://www.youtube.com/watch?v=aBHgCMeL8OE>; *Book Shooter 6* <https://www.youtube.com/watch?v=7XKKjUHACLA>; *Book Shooter 5* <https://www.youtube.com/watch?v=FZcYIXseXkg>
7. DIY Book Scanner: *The Archivist* <https://diybookscanner.org/archivist/>; thread *Book Shooter MK-V by Hiroshi Yanagisawa* <https://diybookscanner.org/forum/viewtopic.php?t=3501>
8. DIY Book Scanner forum: flatbed scanner under a V <https://diybookscanner.org/forum/viewtopic.php?t=64>; camera against flatbed scanner, bars in a plunge head <https://diybookscanner.org/forum/viewtopic.php?t=327&start=20>; flush-mounted scanners <https://diybookscanner.org/forum/viewtopic.php?t=3156>
9. Bibliohack, *V-cradle*, V-shaped cradle in FreeCAD. <https://github.com/Bibliohack/V-cradle>
10. *Linear Book Scanner*. <https://linearbookscanner.org/>
11. Treventus, ScanRobot: IEEE Spectrum, article on Treventus' book scanning robots <https://spectrum.ieee.org/bookscanning-robots-digitize-delicate-texts>; ScanRobot 2.0 MDS brochure, 2023 <https://scanrobot.primasoft.bg/media/download_gallery/ScanRobot_2.0_MDS_BookScanner_brochure_web_20230809.pdf>; manufacturer presentation <https://imageaccess.de/en/?p=13414>
12. Qidenus Technologies, distributed by The Crowley Company: product range <https://thecrowleycompany.com/scanners-software/product-brands/qidenus/>; *Mastered Book Scan 3.0* product sheet <https://www.thecrowleycompany.com/wp-content/uploads/2015/04/Qidenus-Technologies-MASTERED-book-scan-3.0.pdf>; *Smart Book Scan 3.0* product sheet <https://www.thecrowleycompany.com/wp-content/uploads/2015/04/Qidenus-Technologies-SMART-Book-Scan-3.0.pdf>
13. University of Southampton, *Automated Book Scanners*, report from a presentation on automatic scanners in Munich, 2008. <https://eprints.soton.ac.uk/203437/1/Automated_Book_Scanners_Munich_2008_final.pdf>
14. TechRadar, review of the CZUR ET24 Pro. <https://www.techradar.com/au/computing/czur-et24-pro-book-scanner-review>
15. *Apparatus and Method for Automatic Book Scanner*, International Journal of Electrical and Electronics Engineering, vol. 11, no. 5, 2024. <https://www.internationaljournalssrg.org/IJEEE/2024/Volume11-Issue5/IJEEE-V11I5P126.pdf>
16. US Patent 5,777,660, *Scanner assembly*: V-shaped scanning head and book support. <https://patents.justia.com/patent/5777660>

**Image quality**

17. FADGI, *Technical Guidelines for Digitizing Cultural Heritage Materials*, third edition, May 2023, section 3.2. <https://www.digitizationguidelines.gov/guidelines/FADGITechnicalGuidelinesforDigitizingCulturalHeritageMaterials_ThirdEdition_05092023.pdf>
18. French National Library, *Digitization at the BnF* <https://www.bnf.fr/fr/la-numerisation-la-bnf>; *Formats and techniques for image-based digitization* <https://www.bnf.fr/fr/formats-et-techniques-de-numerisation-en-mode-image>

**Optics**

19. CIS sensors: *Contact image sensor*, Wikipedia <https://en.wikipedia.org/wiki/Contact_image_sensor>; patent US 6,111,244, depth of field of a gradient index lens array <https://patentimages.storage.googleapis.com/2a/01/98/5c617e1d66a9bc/US6111244.pdf>; Mitsubishi Electric KD series sensor datasheets <https://manualslib.com/manual/1906741/Mitsubishi-Electric-Kd-Series.html?page=18>

20. Norland Optical Adhesive 61, UV-curable optical adhesive, refractive index 1.56: Edmund Optics product sheet. <https://www.edmundoptics.eu/p/1-oz-application-bottle-of-noa-61/4209/>

**Frame**

21. INRS, *New Machinery Regulation: What Changes?*, regarding regulation (EU) 2023/1230. <https://www.inrs.fr/publications/juridique/focus-juridiques/nouveau-reglement-machines.html>

22. Ordinance No. 2021-1658 of December 15, 2021, articles L. 113-9-1 and L. 611-7-1 of the Intellectual Property Code; presentation by CMS Francis Lefebvre. <https://cms.law/fr/fra/news-information/reforme-du-regime-des-inventions-et-des-logiciels-de-collaborateurs-non-salaries>

23. JUNIA, *Training Guide 2026*. <https://www.junia.com/wp-content/uploads/2026/01/Livret-Formation-2026.pdf>

24. LégiSocial: Intern stipend rates for 2026 <https://www.legisocial.fr/reperes-sociaux/gratification-stagiaire-2026.html>; social security ceiling for 2027 announced, hourly ceiling unchanged <https://www.legisocial.fr/actualites-sociales/8197-plafond-securite-sociale-2027-sont-montants.html>

> [!note] Related notes in this vault
> [[Lulilo Sujet de stage]] (the internship that carries out this project) · [[Chaîne complète de numérisation OCR Markdown traduction RAG local]] (the next part of the chain) · [[Projet Encadré]] (Biblioteko) · [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|OSIA course]] (the method).
