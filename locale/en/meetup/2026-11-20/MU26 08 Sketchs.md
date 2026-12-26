---
titre: MU26 08 Sketchs
aliases:
- MU26 Croquis d'écrans
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- analyse
- scenarios
- design
- excalidraw
- intelligence-artificielle
- claude-code
- meetup
resume: 'Creation of Kunereti''s screen sketches from the scenarios: textual description of the screen validated before drawing, agent-generated Excalidraw file, sketch-scenario correspondence, and what the sketch reveals.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
confidentialite: publique
rag: true
schema_version: 1
uid: 01M7WTQC9AFB9GDC2B95RK8KAK
date_creation: 2026-11-20
publication:
- notes-publiques
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7WTQC9A9AGH078JQTV2VK9M
empreinte_source: 7a0d189b3ed309bbc5732399603a77c4
---
# General Note

A sketch is a screen mockup: rectangles, text, buttons, without colors or a visual design. It serves to verify a scenario through a different path. The scenario states, "the application verifies the root key fingerprint"; the mockup forces one to describe what Chloé **sees** at that moment, and with which words.

In 2024, people asked ChatGPT to describe a screen and then drew it themselves in Excalidraw. In 2026, the agent writes the Excalidraw file. The drawing is no longer the work; the work is deciding what appears on the screen.

Kunereti has fourteen sketches, for mobile and PC, visible in [[présentation_kunereti]].

> [!note] Reconstructed Prompts
> The prompts were imagined for the meetup. In the actual project, the sketches were created for a presentation article, independently of the scenarios; the meetup presents them in the order of the method. The sketch-scenario mapping provided below is a proposal, to be reviewed.

# Step 1: Describe the Screen Before Drawing It

Directly asking, "draw the screen for scenario 2" produces a plausible drawing and made-up text. First, we ask for a description, which we refine in thirty seconds, and only then request the drawing.

**Me**

```text
Pour le scénario 2, « Rejoindre une communauté », décris les écrans
du téléphone, sans rien dessiner. Pour chaque écran :
- l'étape ou les étapes du scénario qu'il couvre ;
- les zones, de haut en bas ;
- le texte exact de chaque libellé et de chaque bouton ;
- ce qui se passe quand on touche chaque bouton ;
- ce que l'écran montre quand ça échoue.

Règles : aucun mot technique que le glossaire n'autorise pas à
l'écran. L'utilisatrice ne doit jamais lire « Git », « clone »,
« commit » ou « clé publique ».
```

**Claude Code** (summary) proposes two screens.

| Screen | Steps | Content, from top to bottom |
| --- | --- | --- |
| Join | 1, 2 | Title "Join". Target frame, with "Scan the community's QR code". Link "Enter an address instead" |
| Community Found | 3 to 6 | Community name, number of members and groups. "Root key," its fingerprint, and the note "identical to the QR code." "Signed charter" with its date, button "Read the charter." Field "Your nickname." Phrase "Your keys are created on this phone and never leave it." Button "Request admission" |

The description already serves its purpose: it shows that step 5 of the scenario ("she has him note a recovery phrase") has no screen. Either an screen is missing, or the step is misplaced. We see this before drawing a single line.

# Step 2: The Drawing

**Me**

```text
Dessine ces deux écrans dans un seul fichier Excalidraw,
docs/analyse/croquis/01_rejoindre.excalidraw.md, côte à côte, au
format d'un téléphone. Traits noirs, fond blanc, aucune couleur sauf
le bouton principal. Reprends les textes mot pour mot. Numérote
chaque écran avec les étapes du scénario qu'il couvre.
Ouvre ensuite le fichier et vérifie qu'aucun texte ne déborde de son
cadre.
```

The actual sketch:

![[projets/Kunereti/kunereti_images/kunereti_croquis_01_rejoindre.excalidraw]]

Three practical tips.

- **A text file, hence a diff.** An Excalidraw sketch is JSON within a Markdown note: it can be versioned, read, and corrected via a prompt ("the button is too low," "add the recovery phrase screen").
- **The agent doesn't see what it draws**, unless given a way to view the output. Overflowing text and overlapping elements are common errors. Either provide a screenshot, or review it yourself.
- **No polish.** A clean sketch invites discussion about colors. A rough sketch invites discussion about what's missing.

# Step 3: Link the Sketches to the Scenarios

Like the glossary, the sketches follow a sequence. A table indicates which scenario each sketch illustrates, and especially which scenarios lack one.

| Sketch | Platform | Scenarios Illustrated |
| --- | --- | --- |
| 01 Join | Mobile | 2 |
| 02 Contribute | Mobile | 8 |
| 03 Home | PC | 10, 25, 30 |
| 04 Idea | Mobile | 11, 12 |
| 05 Map | PC | 13 |
| 06 Call | Mobile | 10 |
| 07 Proposal | PC | 14, 15 |
| 08 Iteration | Mobile | 21 |
| 09 Validation | PC | 17 |
| 10 Amendments | PC | 18 |
| 11 Majority Judgment | Mobile | 19 |
| 12 Version | PC | 20 |
| 13 Discussion and Notifications | Mobile | 24, 25 |
| 14 Tokens and Committee | Mobile | 30, 31 |

Fourteen sketches cover seventeen scenarios out of fifty-one. Scenarios without a screen fall into three categories, and they require different responses.

- those where **there is nothing to see**, because the actor is an agent or a program (11, 26, 33, 36): no sketch, but perhaps a report to display;
- those that **reuse an existing screen** (22, duplicate a proposal): a variant suffices;
- those that **lack a screen when one should exist**: admit a candidate (3), vote by secret ballot (5), report content (28), contest a vote (34). These are rare journeys, the ones we draw last and often miss first.

**Me**

```text
Dresse le tableau croquis × scénarios. Pour chaque scénario sans
croquis, classe-le : rien à voir, écran réutilisé (lequel), ou écran
manquant. Pour les écrans manquants, décris-les comme à l'étape 1,
sans les dessiner.
```

# What the sketch brings to the analysis

- **The screen's vocabulary.** The glossary says *root key imprint*; the screen says "Root key" and "identical to QR code". If the glossary term doesn't fit on a button, it might be the glossary that's wrong.
- **Steps without a screen, and screens without steps.** The fallback phrase above; conversely, a button added by the agent "because there's always one" with no scenario justifying it.
- **The displayed data.** "314 members, 27 groups": the screen displays two numbers no one had anticipated in the object inventory. They must be calculable. We return to QQOQCP ([[MU26 07 QQOQCP et CRUD]]).
- **Error states.** "What the screen shows when it fails" is the prompt line that generates the most questions.

# What to remember

- Describe, validate, then sketch: in that order.
- Screen text comes from the glossary, or challenges it.
- The sketch is a versioned text file, corrected via a prompt.
- Follow sketches like terms: a table, and look for gaps.
- Each analysis deliverable controls the others. This is the thread of the meetup: [[MU26 00 Développer avec Claude Code et Codex]].
