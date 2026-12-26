---
schema_version: 1
uid: 01M02EX5B0B2E40RJKFC64EYY9
titre: Getting Things Done (GTD)
aliases:
- GTD
- Getting Things Done
- Méthode GTD
type: cours
statut: actif
para: ressource
domaines:
- enseignement
- organisation-personnelle
themes:
- productivite
- gestion-du-temps
- gtd
- organisation
- gestion-des-taches
- revue-hebdomadaire
resume: 'Practical course on Getting Things Done (GTD): capture, clarification, organization, reflection and engagement, project lists and next actions, weekly review, focus horizons, natural planning and implementation in a paper or digital system.'
niveau: debutant
prerequis: []
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B00TK1CA0QPJ8VS0KM
empreinte_source: 0c2cae0ae413419f2d335e2e603aea38
---
# Getting Things Done (GTD)

> [!abstract] Objective
> Understand and apply David Allen's **Getting Things Done (GTD)** method without reducing it to a simple to-do list. By the end of this course, you should be able to capture what demands your attention, clarify each item, organize reliable reminders, maintain the system through regular reviews, and choose what to do with greater confidence.

> [!important] Core Idea
> GTD is less about "managing time" than about **managing your commitments and attention**. The calendar cannot hold more hours; however, you can improve how you collect, decide, organize, and review what you've committed to.

See also: [[Obsidian]], [[Projet Encadré]], [[Les méthodes agiles]], [[Les méthodes agiles#5. Kanban|Kanban]], [[MindMap sous Obsidian]].

# 1. What GTD Is — and What GTD Is Not

**Getting Things Done** is a personal productivity method popularized by David Allen. It is based on a simple principle: the human mind is effective at **thinking**, but much less so at permanently holding a long list of implicit commitments.

A GTD system therefore aims to externalize reminders into a sufficiently reliable system so that you don't need to "keep things in your head."

GTD is not:

- a calendar filled with arbitrarily dated tasks;
- a method imposing a specific application;
- a single priority matrix;
- a complete project management method for a team;
- an injunction to be constantly productive;
- a simple to-do list.

GTD is rather a **decision-making workflow**:

```text
ce qui attire mon attention
          │
          ▼
       capturer
          │
          ▼
       clarifier
          │
          ▼
       organiser
          │
          ▼
       réfléchir
          │
          ▼
       s'engager / agir
```

The current official terminology summarizes the five steps as:

1. **Capture**;
2. **Clarify**;
3. **Organize**;
4. **Reflect**;
5. **Engage**.

In French, these can be translated as:

1. **capturer**;
2. **clarifier**;
3. **organiser**;
4. **réfléchir / revoir**;
5. **s’engager dans l’action**.

> [!warning] Clarifying a Common Misconception
> In GTD, **Engage** does not mean simply "committing to use GTD." It is the step where you choose and execute the appropriate action from an up-to-date system.

# 2. The Problem of "Open Loops"

Much organizational stress comes from poorly defined commitments:

```text
penser au dossier fiscal
réparer le vélo
organiser les vacances
répondre à Julie
changer de serveur
```

These formulations have two flaws:

- they don't always define the expected outcome;
- they don't define the next physical action.

For example:

```text
« refaire le site web »
```

is not a directly executable action.

A more actionable formulation could be:

```text
Projet : publier la nouvelle version du site vitrine
Prochaine action : ouvrir le dépôt et lister les pages encore absentes
```

GTD aims to transform vague commitments into explicit decisions.

# 3. The Five Steps of the GTD Workflow

## 3.1 Capture — Collect What Demands Your Attention

Capture means depositing into an external system everything that demands your attention and potentially merits a decision.

Examples:

- an idea;
- an email to process;
- a promise made to someone;
- an invoice;
- a paper document;
- a mental reminder;
- a work task;
- a purchase to consider;
- a question to research;
- a personal project.

The goal is not to decide immediately on everything. The goal is to **not lose the input**.

### 3.1.1 An Inbox Is Not a Task List

An inbox contains **unclarified items**.

For example:

```text
Inbox
├── facture EDF
├── idée conférence sécurité
├── appeler Paul
├── capture d'écran d'une erreur
└── renouvellement certificat
```

After clarification, these items may become:

```text
Next Actions
Projects
Waiting For
Calendar
Someday/Maybe
Reference
Trash
```

An inbox should therefore be viewed as a **transit zone**, not as a permanent storage location.

### 3.1.2 Limit the Number of Inboxes

You can have multiple capture points:

- email inbox;
- notebook;
- note-taking app;
- professional messaging;
- physical tray;
- voice recorder;
- mobile note.

But the more capture points you have, the harder the review becomes.

A practical rule of thumb is:

> Have as many capture points as necessary, but as few as possible.

### 3.1.3 Capture Quickly

A useful capture must be:

- quick;
- frictionless;
- available at the moment the idea appears;
- clear enough to be understood later.

Bad example:

```text
serveur
```

Better example:

```text
Vérifier pourquoi le serveur d'intégration manque d'espace disque
```

We are not yet trying to solve the problem, only to preserve a comprehensible entry.

## 3.2 Clarify — determine what each item means

Clarification is the decision-making heart of GTD.

For each entry:

```text
Qu'est-ce que c'est ?
        │
        ▼
Est-ce actionnable ?
```

You should not go through your inbox by only asking:

> "Is this important?"

You must determine what the item **concretely means**.

### 3.2.1 If the item is not actionable

An unactionable item can become:

#### Trash

It no longer holds value.

```text
Trash
```

#### Reference

It is useful to keep, but no action is currently required.

```text
Reference
```

Examples:

- technical documentation;
- paid invoice;
- archived contract;
- device manual;
- useful article.

#### Someday/Maybe

The item might become relevant later.

```text
Someday / Maybe
```

Examples:

- learn Japanese;
- build a NAS;
- visit Iceland;
- try a new framework.

The key point is that a "Someday/Maybe" item is **not an active commitment**.

### 3.2.2 If the item is actionable

You must determine:

1. the **expected outcome**;
2. the **next action**.

#### Expected outcome

A project describes a result to be achieved.

Example:

```text
Serveur mail migré vers la nouvelle machine
```

#### Next action

The next action must be the first physical or observable step that moves the subject forward.

Bad:

```text
travailler sur la migration
```

Better:

```text
se connecter au serveur source et exporter la configuration Postfix
```

### 3.2.3 The two-minute rule

If an action takes about two minutes or less, GTD generally recommends doing it immediately when reasonable.

Examples:

```text
répondre « oui » à une invitation
classer un PDF
envoyer une adresse
confirmer une date
```

Why?

Because the administrative cost of:

```text
noter → organiser → revoir → retrouver → exécuter
```

can become greater than the cost of the action itself.

> [!note]
> "Two minutes" is not a physical law. It is a **heuristic threshold**. In a meeting, while driving, or in the middle of a critical operation, you should obviously not interrupt anything to mechanically apply the rule.

### 3.2.4 Delegate

If the action must be done by someone else:

```text
Waiting For
```

It is useful to record:

- the person;
- the expected deliverable;
- the request date;
- optionally, a real deadline.

Example:

```text
[2026-08-31] Alice — retour sur le devis du serveur
```

### 3.2.5 Defer

If an action must be done later by yourself, it typically goes to:

- a list of next actions; or
- the calendar if it must actually happen at a specific date or time.

# 4. What is a project in GTD?

In GTD terminology, a **project** is a desired result requiring more than one action.

This can be much smaller than a "project" in the traditional project management sense.

Examples:

```text
Renouveler mon passeport
Installer la nouvelle imprimante
Organiser le repas d'anniversaire
Migrer le dépôt GitHub
Faire réparer la moto
```

Each requires multiple steps.

A GTD project should ideally be phrased as a **completed result**.

Less good:

```text
Assurance moto
```

Better:

```text
Nouvelle assurance moto souscrite et ancienne résiliée
```

# 5. The Projects list

The projects list is an **index of open outcomes**.

It does not need to contain all detailed steps.

Example:

```markdown
# Projects

- [ ] Serveur de sauvegarde opérationnel
- [ ] Déclaration fiscale 2026 déposée
- [ ] Appartement de Toulouse aménagé
- [ ] Documentation API v2 publiée
```

At review, you check in particular:

> Does each active project have at least one clearly defined next action?

This is a simple but powerful test.

# 6. Organize — build the right reminders

Once an item is clarified, you file **the reminder**, not necessarily all the information, in the appropriate place.

A typical GTD system contains:

```text
Calendar
Next Actions
Projects
Waiting For
Someday/Maybe
Reference
Checklists
```

## 6.1 Calendar — the "hard landscape"

The calendar should mainly contain what is **truly tied to a date or time**.

Examples:

- appointment at 2 PM;
- train on September 5;
- legal deadline;
- event scheduled for that day;
- call scheduled for a specific time.

Avoid turning the calendar into a list of wishes:

```text
mardi : lire documentation
mercredi : nettoyer bureau
jeudi : trier photos
```

if these actions could actually be done at other times.

Otherwise, the calendar becomes a list of regularly unfulfilled promises.

## 6.2 Next Actions

A list of next actions contains actions that are **already clarified and executable**.

Examples:

```text
- appeler le garage pour demander un devis
- lancer pytest sur la branche migration
- écrire à Claire pour confirmer la réservation
- mesurer l'espace disponible dans le rack
```

A good next action often starts with a concrete verb.

## 6.3 Organize by Context

Historically, GTD recommends grouping actions by context, meaning by environment or required resource.

Classic examples:

```text
@ordinateur
@téléphone
@maison
@bureau
@courses
```

Today, contexts can be adapted:

```text
@deep-work
@ssh
@atelier
@toulouse
@roubaix
@mobile
@hors-ligne
```

> [!tip]
> Contexts should reduce choices, not create a perfect taxonomy. If a person works almost always on a computer, `@computer` might become unnecessarily broad.

## 6.4 Waiting For

The **Waiting For** list contains things whose progress depends on someone or something else.

Example:

```markdown
# Waiting For

- [ ] 2026-08-28 — retour de Paul sur le contrat
- [ ] 2026-08-30 — remboursement fournisseur
- [ ] 2026-08-31 — validation DNS par l'hébergeur
```

This list avoids having to remember:

> "I need to follow up on..."

## 6.5 Someday / Maybe

This list contains interesting ideas without current commitment.

Examples:

```text
Construire un clavier mécanique
Faire une formation Rust embarqué
Tester NixOS
Visiter Tallinn
Créer une bibliothèque personnelle numérisée
```

The list should be reviewed periodically because a "maybe" can become:

- an active project;
- a reference;
- or an item to delete.

## 6.6 Reference

Reference material answers:

> "I might want to find this information again, but I don't have an action to take on it right now."

A good archive should be easy to:

- file;
- find;
- delete when it becomes obsolete.

Organization can be:

- alphabetical;
- thematic;
- by project;
- by client;
- by document type.

## 6.7 Checklists

A checklist is useful for repetitive procedures:

```text
Avant un déplacement
- ordinateur
- chargeur
- casque
- billets
- portefeuille
```

or:

```text
Déploiement production
- tests verts
- sauvegarde
- migration DB validée
- variables d'environnement
- monitoring actif
- rollback documenté
```

The checklist avoids reinventing a procedure every time.

# 7. Do Not Confuse Task, Next Action, and Project

| Element | Example | Meaning |
|---|---|---|
| vague idea | `mail server` | not yet clarified |
| project | `new mail server in production` | outcome requiring multiple actions |
| next action | `export main.cf from current server` | immediately executable action |
| calendar | `DNS switch Monday 10 PM` | action tied to a real date/time |
| waiting for | `response from hosting provider on PTR` | dependent on a third party |

# 8. Reflect — Keep the System Trustworthy

A system is only useful if it stays up to date.

A perfect list created once and then abandoned does not constitute a GTD system.

Reflection happens at multiple frequencies:

```text
plusieurs fois par jour → calendrier / actions utiles maintenant
quotidiennement          → inbox et engagements proches
hebdomadairement         → vue complète du système
périodiquement           → horizons plus élevés
```

# 9. The Weekly Review

The **weekly review** is one of the essential mechanisms of GTD.

Its purpose is not merely to "plan the week."

It serves to:

1. regain a clear system;
2. update all lists;
3. gain perspective;
4. uncover forgotten decisions;
5. restore confidence in the system.

The commonly presented official sequence consists of eleven steps divided into three groups.

## 9.1 Get Clear — Regain Clarity

### 1. Gather scattered papers and items

Bring scattered entries into the inbox.

### 2. Process inboxes down to zero

"Zero" means:

> zero **undecided** items in the inbox.

This does not mean zero emails in the entire historical mailbox.

### 3. Empty your head

Capture ongoing mental commitments:

```text
je dois penser à…
il faudrait…
je n'ai pas répondu à…
je devrais vérifier…
```

## 9.2 Get Current — Update the System

### 4. Review action lists

Remove what is completed or no longer relevant.

### 5. Review past calendar

The past can reveal:

- an untracked action;
- notes to file;
- a follow-up needed;
- a new project.

### 6. Review upcoming calendar

Anticipate:

- appointments;
- travel;
- deadlines;
- necessary preparation.

### 7. Review Waiting For

Follow up when necessary.

### 8. Review project list

For each project:

```text
est-il toujours actif ?
le résultat est-il clair ?
y a-t-il une prochaine action ?
```

### 9. Review Relevant Checklists

Some checklists are only useful at certain times.

## 9.3 Get Creative — Rediscover Possibilities

### 10. Review Someday / Maybe

Ask:

```text
est-ce le moment de l'activer ?
est-ce encore intéressant ?
faut-il le supprimer ?
```

### 11. Be Creative

Once the system is cleaned up, new ideas may emerge.

This is often a better situation for reflection than when the mind is saturated with unclarified reminders.

# 10. Engage — Choose What to Do

Once the system is captured, clarified, organized, and reviewed, it's time to act.

The question becomes:

> "Among the actually available actions, which one is appropriate right now?"

GTD uses several criteria.

## 10.1 Context

What can be done here?

Example: Without a computer, it's pointless to check a list of tasks requiring an SSH shell.

## 10.2 Available Time

A ten-minute window and a three-hour block don't allow for the same kind of work.

## 10.3 Available Energy

Some tasks require:

- concentration;
- creativity;
- social interaction;
- physical work;
- low energy.

It can be helpful to distinguish between:

```text
@deep-work
@low-energy
```

## 10.4 Priority

After filtering for actions that are feasible given context, time, and energy, the next step is to choose the one with the highest value.

GTD doesn't replace judgment about priorities; it aims to ensure that judgment is made on a more reliable inventory.

# 11. The Triple Nature of Work

GTD distinguishes three forms of work.

## 11.1 Doing Predefined Work

Execute an already clarified action:

```text
Next Actions → choisir → faire
```

## 11.2 Doing Work That Appears

Some new things require immediate response:

- production incident;
- urgent call;
- someone asking for help;
- hardware failure.

This isn't necessarily bad.

The problem arises when **everything** is treated as an urgent interruption.

## 11.3 Defining Your Work

Process new entries:

```text
Capture → Clarify → Organize
```

A person who never reserves time for this activity ends up with a saturated inbox and ambiguous commitments.

# 12. The Horizons of Focus

GTD isn't limited to immediate actions.

The method describes several levels of perspective.

A practical representation is:

```text
Purpose & Principles
        ↓
Vision
        ↓
Goals & Objectives
        ↓
Areas of Focus & Accountability
        ↓
Projects
        ↓
Next Actions / Calendar
```

## 12.1 Purpose and Principles

Questions:

```text
Pourquoi est-ce que je fais cela ?
Quelles valeurs ou règles comptent pour moi ?
```

## 12.2 Vision

What does the desired long-term situation look like?

## 12.3 Goals and Objectives

What more significant results do you want to achieve in the medium term?

## 12.4 Areas of Focus and Accountability

These are domains to maintain, not necessarily results to complete.

Examples:

```text
santé
finances
famille
enseignement
infrastructure
sécurité
formation
```

A domain of accountability is never "finished" in the same way a project is.

## 12.5 Projects

Results to complete that require multiple actions.

## 12.6 Ground — Calendar / Actions

The operational level: what can be done right now.

# 13. Why Horizons Matter

Suppose the action list proposes:

```text
A. optimiser un script de sauvegarde
B. préparer un dossier de candidature
C. comparer deux fournisseurs
```

All three are feasible.

To choose, sometimes you need to rise to a higher altitude:

```text
objectif : obtenir une certification cette année
zone de responsabilité : sécurité de l'infrastructure
vision : réduire la dépendance à un fournisseur
```

Priorities become clearer when actions are connected to higher-level contexts.

# 14. The Natural Planning Model

For a more complex project, GTD proposes a so-called "natural" planning model.

It follows five movements:

1. define the **purpose and principles**;
2. visualize the **desired outcome**;
3. conduct a **brainstorming**;
4. **organize** the ideas;
5. determine the **next actions**.

## 14.1 Purpose and Principles

Question:

```text
Pourquoi faisons-nous ce projet ?
Quelles contraintes ou valeurs doivent être respectées ?
```

Example:

```text
Projet : migrer le serveur mail
Purpose : réduire le risque lié au matériel vieillissant
Principles : interruption < 15 min, aucun secret dans Git, rollback possible
```

## 14.2 Outcome Visioning

Describe what success looks like.

```text
Le nouveau serveur reçoit et envoie les messages,
SPF/DKIM/DMARC passent,
les files sont vides,
le monitoring fonctionne,
l'ancien serveur peut être arrêté.
```

## 14.3 Brainstorming

List ideas without immediately trying to order them:

```text
DNS
Postfix
DKIM
backups
certificats
monitoring
rollback
tests Gmail
PTR
firewall
```

## 14.4 Organizing

Group and order:

```text
Préparation
├── sauvegarde
├── inventaire DNS
└── provisionnement

Configuration
├── Postfix
├── DKIM
└── TLS

Validation
├── tests entrant
├── tests sortant
└── monitoring
```

## 14.5 Next Actions

Turn the plan into concrete steps:

```text
Créer la VM Ubuntu 26.04
Exporter postconf -n
Lister les enregistrements DNS actuels
```

# 15. GTD and Project Management

GTD primarily addresses:

```text
Quel est le résultat ?
Quelle est la prochaine action ?
Que dois-je revoir ?
```

A project management tool can also manage:

- dependencies;
- budgets;
- resources;
- critical path;
- milestones;
- risks;
- reporting;
- team roles.

They are therefore not competitors.

One can have:

```text
GTD personnel
     │
     ├── prochaine action : mettre à jour le ticket #184
     │
     ▼
Gestion de projet d'équipe
     │
     └── ticket #184 → sprint / milestone / owner
```

# 16. GTD and Kanban

Kanban typically visualizes the **workflow**:

```text
To Do → Doing → Done
```

GTD clarifies rather the nature of commitments:

```text
Inbox
Projects
Next Actions
Waiting For
Someday/Maybe
Calendar
```

A possible combination:

```text
GTD → décider ce qu'est l'élément
Kanban → visualiser l'avancement de certains projets/actions
```

# 17. GTD and Time Blocking

Time blocking reserves time slots:

```text
09:00–11:00 développement
14:00–15:00 administratif
```

GTD can feed it, but one should avoid turning all next actions into false calendar appointments.

A good combination:

```text
Calendrier : contraintes dures + blocs intentionnels importants
Next Actions : inventaire flexible
```

# 18. GTD and Eisenhower Matrix

The urgent/importance matrix helps analyze priority.

GTD solves a different problem:

- capture;
- clarify;
- organize;
- maintain the inventory.

An action can be properly clarified in GTD and then prioritized using other methods.

# 19. Building a Minimal GTD System

It is not necessary to start with twenty lists.

A minimal system can contain:

```text
Inbox
Calendar
Projects
Next Actions
Waiting For
Someday/Maybe
Reference
```

## 19.1 Paper Version

One can use:

- a notebook;
- a planner;
- sheets of paper;
- a binder;
- reference folders.

The method does not depend on digital tools.

## 19.2 Digital Version

One can use:

- a task application;
- Obsidian;
- a project manager;
- a calendar;
- an email manager;
- a combination of several tools.

The right tool is the one you **actually consult**.

# 20. Simple Implementation in Obsidian

A possible organization:

```text
GTD/
├── Inbox.md
├── Projects.md
├── Next Actions.md
├── Waiting For.md
├── Someday Maybe.md
├── Areas.md
├── Reviews/
└── Reference/
```

## 20.1 Inbox.md

```markdown
# Inbox

- [ ] vérifier contrat assurance
- [ ] idée : sauvegarde hors site
- [ ] demander à Paul les photos
```

## 20.2 Projects.md

```markdown
# Projects

- [ ] Nouveau serveur mail opérationnel
- [ ] Déclaration fiscale déposée
- [ ] Bibliothèque Obsidian réorganisée
```

## 20.3 Next Actions.md

```markdown
# Next Actions

## @ordinateur
- [ ] exporter la configuration Postfix

## @téléphone
- [ ] appeler le garage pour le devis

## @maison
- [ ] mesurer l'emplacement de l'étagère
```

## 20.4 Waiting For.md

```markdown
# Waiting For

- [ ] 2026-08-31 — Alice — retour devis
- [ ] 2026-08-31 — hébergeur — validation PTR
```

## 20.5 Someday Maybe.md

```markdown
# Someday / Maybe

- apprendre Rust embarqué
- construire un homelab ARM
- visiter Helsinki
```

# 21. Project Notes in Obsidian

Each project can have its own note:

```markdown
---
type: projet
statut: actif
resultat: "Serveur mail migré et ancien serveur arrêté"
---

# Migration serveur mail

## Résultat attendu

Le nouveau serveur traite le courrier de production.

## Prochaine action

- [ ] exporter `postconf -n`

## Support

- [[Postfix]]
- [[Sécurité avancée sous Linux]]

## Notes

...
```

The `Projects.md` list can then be a link index to the projects.

# 22. Useful Metadata Without Overcomplicating

Example:

```yaml
type: action
projet: migration-mail
contexte: ssh
energie: haute
```

However, one should avoid spending more time enriching metadata than doing the actions.

> [!warning]
> A GTD system should reduce cognitive friction. An overly complex ontology can recreate the problem it was meant to solve.

# 23. An Obsidian Inbox with Quick Capture

One can keep a very simple note:

```markdown
- [ ] {{date}} {{time}} — texte de la capture
```

or a daily note:

```markdown
## Inbox

- [ ] idée à clarifier
```

The important thing is not the plugin used, but the fact that each entry is then **clarified**.

# 24. Dated Tasks: Beware of False Deadlines

Example:

```text
Lire documentation — due: 2026-09-02
```

If September 2 has no real significance, this date only artificially elevates the task.

After a few weeks:

```text
20 tâches en retard
```

The system loses credibility.

Reserve real deadlines for real constraints.

# 25. Tickler / Future Reminders

Some information should reappear at a given date without being actions to do today.

Example:

```text
15 novembre → revoir les offres d'assurance avant renouvellement
```

This role can be played by:

- a calendar;
- a deferred task;
- a reminder system;
- historically, a physical "tickler file."

# 26. Processing Emails with GTD

The email inbox is an inbox, not necessarily a task manager.

For each email:

```text
Qu'est-ce que c'est ?
Est-ce actionnable ?
```

Then:

```text
non actionnable
├── supprimer
├── archiver en référence
└── reconsidérer plus tard

actionnable
├── faire maintenant si très court
├── déléguer → Waiting For
└── différer → Next Actions / Calendar
```

## 26.1 Do Not Use "Unread" as the Sole Reminder

The unread status mixes:

- new messages;
- tasks;
- references;
- reminders;
- important messages.

It is better to explicitly turn the message into an action or reminder when necessary.

## 26.2 Inbox Zero Is Not a Religion

The goal is not an empty inbox aesthetic.

The objective is to reduce **undecided items**.

An archive can contain thousands of messages without issue if it is not confused with the active inbox.

# 27. Instant Messaging

Slack, Teams, Discord, Matrix, SMS, and other instant messaging platforms also generate commitments.

If a message implies:

```text
« peux-tu m'envoyer le rapport demain ? »
```

it should not rely solely on the message remaining visible in the history.

Create a reminder in the trust system.

# 28. GTD in Teams

GTD is primarily known as a personal method, but its mechanisms can be adapted to a team:

```text
Capture    → quels sujets ont l'attention de l'équipe ?
Clarify    → quel résultat et quelle prochaine action ?
Organize   → où suit-on le projet ? qui est responsable ?
Reflect    → quelles revues régulières ?
Engage     → que fait l'équipe maintenant ?
```

A team must explicitly add:

- owners;
- responsibilities;
- dependencies;
- decisions;
- communication rules.

# 29. Waiting For in Teams

A personal waiting list can become:

```text
Sujet | Responsable | Attendu | Date demande | Échéance réelle
```

Example:

```text
DNS | Hébergeur | PTR configuré | 31/08 | 02/09
```

This reduces ad-hoc follow-ups.

# 30. GTD and Generative AI

An AI can assist at certain points in the workflow, but it should not become a new opaque inbox.

Possible uses:

- rephrase a vague capture;
- suggest a next action;
- summarize a meeting;
- extract commitments from text;
- group notes;
- prepare a checklist;
- suggest implicit projects from a set of actions.

Example:

```text
Capture : "problème serveur client"
```

An AI can pose or help pose:

```text
Quel résultat souhaites-tu ?
Quelle est la première action observable ?
```

## 30.1 AI Does Not Decide Commitments for You

A model can propose:

```text
« envoyer le contrat aujourd'hui »
```

but it does not necessarily know:

- whether the commitment actually exists;
- whether the contract is valid;
- whether the deadline is real;
- whether the action is a priority.

Final clarification remains a human responsibility.

## 30.2 Confidentiality

Sending to an external service:

- emails;
- contracts;
- health notes;
- customer information;
- professional secrets;

may be inappropriate.

Relevant confidentiality and data protection rules must be applied.

# 31. Automate Without Losing Control

Useful example:

```text
courriel marqué « action »
        ↓
création d'une entrée dans Inbox
```

But avoid:

```text
chaque message
        ↓
création automatique d'une tâche
```

otherwise the system produces noise rather than clarity.

# 32. The Role of a Trust System

A system becomes "trustworthy" when you know:

1. important inputs arrive there;
2. they will be clarified;
3. reminders are in the right place;
4. the system is reviewed often enough.

If you continue to think:

```text
« je dois quand même m'en souvenir moi-même »
```

then part of the trust is missing.

# 33. Symptoms of a Non-Working GTD System

- inbox never cleared;
- dozens of nearly identical lists;
- projects without next actions;
- vague actions;
- artificial deadlines;
- hundreds of overdue tasks;
- `Someday/Maybe` never reviewed;
- `Waiting For` forgotten;
- calendar used as a catch-all;
- weekly review avoided because it has become too long;
- system too complex to maintain.

# 34. Anti-pattern: Capture Everything, Clarify Nothing

Result:

```text
Inbox = 742 éléments
```

The system simply becomes a new anxiety-inducing external memory.

Capture only has value if followed by clarification.

# 35. Anti-pattern: Multiply Tools

Example:

```text
Todoist → tâches perso
Obsidian → projets
mail → rappels
Slack → actions équipe
Google Keep → idées
papier → appels
```

This can work, but only if you precisely know:

- where things go;
- which inboxes need reviewing;
- where the source of truth is.

Otherwise, consolidate.

# 36. Anti-pattern: Using Projects as Actions

```text
- [ ] refaire la cuisine
- [ ] lancer nouveau site
- [ ] organiser mariage
```

These items are too large to be chosen as immediate actions.

They must be associated with a next action.

# 37. Anti-pattern: Over-Decomposing

Conversely:

```text
- ouvrir navigateur
- ouvrir onglet
- rechercher site banque
- cliquer connexion
```

is rarely useful for an ordinary action.

The level of granularity should make the action **obvious**, without turning every gesture into a micro-task.

# 38. Anti-pattern: Using Priority to Avoid Clarification

Assigning:

```text
P1
P2
P3
```

to:

```text
serveur
impôts
site
```

does not resolve ambiguity.

First, determine:

```text
quel résultat ?
quelle prochaine action ?
```

# 39. Anti-pattern: Reviewing Like a Production Session

During a review, a discovered action can sometimes be done immediately if it is tiny.

But if every action becomes an hour of work, the review never concludes.

The main goal is to:

```text
mettre le système à jour
```

not to execute all projects.

# 40. Getting Back on Track After Abandoning GTD

Don't try to fix six months of backlog in one perfect session.

Pragmatic sequence:

```text
1. choisir une inbox principale
2. capturer ce qui est critique
3. clarifier les engagements immédiats
4. reconstruire Projects
5. reconstruire Next Actions
6. reconstruire Waiting For
7. revoir le calendrier
8. remettre une revue régulière
```

Then gradually clean up the old system.

# 41. One-Hour Setup

A light initial setup can be:

## 0–10 min — Create Lists

```text
Inbox
Projects
Next Actions
Waiting For
Someday/Maybe
```

## 10–25 min — Mind Sweep

Write down anything that catches your attention.

## 25–45 min — Clarify

Process the most important items.

## 45–55 min — Link Projects and Actions

Each active project must have a next action.

## 55–60 min — Schedule the Review

Choose a realistic time slot.

# 42. Full Example

Capture:

```text
contrôle technique moto
```

Clarification:

```text
Est-ce actionnable ? oui
Résultat : contrôle technique effectué et documents archivés
Plus d'une action ? oui → projet
Prochaine action : vérifier la date limite sur la carte grise / documents applicables
```

Organization:

```text
Projects
- Contrôle technique moto effectué

Next Actions @ordinateur
- Vérifier les obligations et la date applicable
```

After research:

```text
Next Actions @téléphone
- Appeler le centre X pour réserver
```

After a call:

```text
Calendar
- 12/09 14:30 — contrôle technique
```

After a meeting:

```text
Project → Done
Reference → facture / rapport
```

# 43. Full Technical Example

Capture:

```text
certificat TLS expire bientôt
```

Clarification:

```text
Résultat : certificat renouvelé automatiquement et alerte validée
Projet : oui
Prochaine action : exécuter certbot certificates sur le serveur
```

Organization:

```text
Projects
- Renouvellement TLS fiabilisé

Next Actions @ssh
- `sudo certbot certificates`
```

Discovery:

```text
renouvellement automatique cassé
```

New action:

```text
- inspecter `systemctl status certbot.timer`
```

Then:

```text
Waiting For
- fournisseur DNS — autorisation API
```

Finally:

```text
Calendar
- date réelle d'expiration du certificat
```

The separation between project, action, and waiting makes the situation much more readable.

# 44. Light Daily Review

A possible routine:

```text
matin
├── calendrier
├── contraintes du jour
└── prochaines actions utiles

fin de journée
├── capturer les engagements apparus
├── traiter les éléments urgents de l'inbox
└── vérifier le lendemain
```

This is not a replacement for the weekly review.

# 45. Monthly or Quarterly Review

Higher-level horizons don't necessarily require a detailed weekly review.

A broader review might require:

```text
Mes zones de responsabilité sont-elles équilibrées ?
Quels objectifs ont changé ?
Quels projets n'ont plus de raison d'être ?
Qu'est-ce qui monopolise mon attention ?
Quels engagements dois-je renégocier ?
```

# 46. Choosing Review Frequency

"Weekly" is a recommended pace, but the fundamental principle is:

> Review often enough for the system to remain reliable.

A person with few commitments may have different needs than a manager overseeing multiple active projects.

Consistency is key.

# 47. GTD and Procrastination

GTD doesn't eliminate all procrastination.

But it can reduce certain causes:

## Ambiguity

```text
« faire le dossier »
```

→ Define the next action.

## Project Too Large

```text
« écrire mémoire »
```

→ Determine the first concrete step.

## Choice Overload

100 tasks visible at once

→ Filter by context, time, and energy.

## Lack of Confidence

outdated system

→ Do a review.

Other causes exist: fatigue, anxiety, lack of interest, value conflicts, emotional difficulty, etc. GTD isn't a universal solution to these issues.

# 48. GTD and Rest

A healthy productivity system should also include or protect:

- sleep;
- recovery;
- hobbies;
- unstructured time;
- relationships;
- health.

The goal isn't to fill every minute with a "next action."

# 49. GTD and Overwhelming Workload

A well-organized system can reveal an uncomfortable reality:

```text
le volume d'engagements dépasse la capacité disponible
```

The right answer isn't always to optimize further.

It may be necessary to:

- delete;
- delegate;
- postpone;
- renegotiate;
- decline certain commitments.

GTD also helps make this overload visible.

# 50. Measuring the Quality of a GTD System

Bad indicators would be:

```text
nombre maximal de tâches terminées
nombre de captures
nombre de tags
```

More useful questions:

- Can I find my commitments?
- Do my projects have next actions?
- Do I consult my calendar with confidence?
- Does Waiting For prevent forgetfulness?
- Are inboxes still manageable?
- Can I stop thinking about something when I'm not working on it?

# 51. Clarification Checklist

For each entry:

```text
[ ] Qu'est-ce que c'est ?
[ ] Est-ce actionnable ?
```

If no:

```text
[ ] supprimer ?
[ ] référence ?
[ ] someday/maybe ?
```

If yes:

```text
[ ] quel résultat ?
[ ] est-ce un projet ?
[ ] quelle prochaine action ?
[ ] moins de deux minutes ?
[ ] déléguer ?
[ ] date/heure réellement nécessaire ?
[ ] sinon, dans quelle liste d'actions ?
```

# 52. Healthy Project Checklist

```text
[ ] résultat formulé clairement
[ ] toujours pertinent
[ ] propriétaire connu
[ ] prochaine action définie
[ ] support / notes retrouvables
[ ] échéance réelle enregistrée si nécessaire
[ ] dépendances suivies
[ ] revu régulièrement
```

# 53. Weekly Review Checklist

```text
GET CLEAR
[ ] rassembler les éléments épars
[ ] clarifier les inbox
[ ] vider la tête

GET CURRENT
[ ] revoir Next Actions
[ ] revoir calendrier passé
[ ] revoir calendrier futur
[ ] revoir Waiting For
[ ] revoir Projects
[ ] revoir les checklists utiles

GET CREATIVE
[ ] revoir Someday/Maybe
[ ] laisser apparaître de nouvelles idées
```

# 54. Diagnostic Questions

If a system seems heavy, ask:

```text
Ai-je trop de points de capture ?
Mes inbox sont-elles réellement clarifiées ?
Mes projets sont-ils formulés comme des résultats ?
Mes actions sont-elles réellement exécutables ?
Est-ce que j'abuse des dates d'échéance ?
Ai-je trop de contextes ?
Est-ce que Waiting For est à jour ?
Ma revue est-elle trop longue ? pourquoi ?
Ai-je des engagements que je devrais abandonner ?
```

# 55. Full Structure Example

```text
GTD/
├── 00 Inbox.md
├── 10 Next Actions.md
├── 20 Projects.md
├── 30 Waiting For.md
├── 40 Someday Maybe.md
├── 50 Areas.md
├── 60 Goals.md
├── 70 Checklists/
├── 80 Reviews/
└── 90 Reference/
```

The numerical order is optional. It may simply help navigation.

# 56. Frontmatter Example for an Action

```yaml
---
type: action
statut: a-faire
projet: migration-mail
contexte: ssh
energie: moyenne
---
```

But a simple line:

```markdown
- [ ] Exporter `postconf -n` #ssh
```

can be more than sufficient.

# 57. Frontmatter Example for a Project

```yaml
---
type: projet
statut: actif
resultat: "Nouveau serveur mail en production"
area: infrastructure
---
```

Then:

```markdown
## Prochaine action

- [ ] Exporter la configuration actuelle
```

# 58. Links between GTD and PARA

PARA organizes information into:

```text
Projects
Areas
Resources
Archives
```

GTD manages more the **workflow of commitments and actions**.

The two can complement each other:

```text
GTD
├── Projects
├── Next Actions
├── Waiting For
└── Someday/Maybe

PARA
├── Projects
├── Areas
├── Resources
└── Archives
```

For example, a GTD project might have its documentation folder in `Projects/`, while its next action remains in `Next Actions`.

# 59. Do Not Confuse Projects and Areas

Project:

```text
Publier la documentation v2
```

→ can be completed.

Area:

```text
Documentation produit
```

→ must be maintained over time.

This distinction avoids perpetual projects like:

```text
« Santé »
« Finances »
« Infrastructure »
```

# 60. Migration Method from a Traditional Todo List

Assume:

```text
- impôts
- voiture
- Pierre
- serveur
- vacances
```

Step 1: Clarify.

```text
impôts → déclaration 2026 déposée
voiture → entretien annuel effectué
Pierre → répondre à sa proposition
serveur → nouvelle VM de sauvegarde en production
vacances → séjour septembre réservé
```

Step 2: Determine projects.

```text
Projects
- déclaration 2026 déposée
- entretien voiture effectué
- VM de sauvegarde en production
- séjour septembre réservé
```

Step 3: Determine next actions.

```text
Next Actions
- télécharger le relevé fiscal
- appeler le garage
- répondre à Pierre
- vérifier le volume de sauvegardes actuel
- demander les dates disponibles aux participants
```

The clarity difference is significant.

# 61. Processing a Large Inbox

When the inbox contains hundreds of items:

1. do not start by reorganizing the application;
2. take one item;
3. decide what it means;
4. decide where its reminder should go;
5. move to the next.

Avoid permanent "cherry picking":

```text
je traite uniquement les éléments faciles
```

as ambiguous items remain indefinitely.

# 62. Archive vs Someday/Maybe

Reference:

```text
« Je veux conserver cette information. »
```

Someday/Maybe:

```text
« Je pourrais vouloir agir là-dessus un jour. »
```

Example:

```text
PDF sur l'impression 3D → Reference
Construire une imprimante 3D → Someday/Maybe
```

# 63. Incubation and Future Deadlines

Some items should not be seen today but must return later.

Example:

```text
Revoir l'abonnement en décembre
```

You can use:

- calendar;
- delayed reminder;
- tickler;
- task with recurrence date.

This avoids overloading current action lists.

# 64. Blocked Project

A project can be blocked because:

- waiting for someone;
- missing resource;
- decision not made;
- next action not well defined.

Example:

```text
Projet : installer fibre secondaire
```

If nothing can be done before the operator returns:

```text
Waiting For
- opérateur — proposition de date
```

Project review must make this block visible.

# 65. Paused Project

If a project is not active now:

```text
Projects → Someday/Maybe
```

It's better to have a short list of **truly active projects** than a list of 80 projects where 60 are not engaged.

# 66. Define "Done"

A project becomes clearer when the completed state is observable.

Vague:

```text
sécurité serveur
```

Clear:

```text
serveur audité, correctifs critiques appliqués et rapport archivé
```

Formulating the outcome reduces ambiguities.

# 67. Next Action Verb

Useful verbs are often:

```text
appeler
écrire
chercher
mesurer
lire
comparer
tester
ouvrir
réserver
commander
compiler
exécuter
vérifier
```

Less actionable formulations:

```text
réfléchir à
avancer sur
s'occuper de
travailler sur
voir pour
```

They can be valid if "think" is truly the action, but they often hide an unmade decision.

# 68. When "Think" Is a Real Action

Valid example:

```text
Réfléchir 30 min aux risques de migration et produire une liste
```

Here, we know:

- what we are doing;
- approximately how long;
- what result will come.

# 69. Time/Energy Estimates

You can enrich actions:

```text
@ordinateur 15m low-energy
@deep-work 90m high-energy
```

But only if this data genuinely helps in decision-making.

A system with too many annotations requires too much maintenance.

# 70. A Design Rule: Every Data Point Must Serve a Decision

Before adding a field:

```text
priorité
énergie
durée
contexte
projet
zone
tag
responsable
```

ask:

> "What decision will this field actually help me make?"

If it has no practical use, do not maintain it.

# 71. System Review

Every few months, review not only tasks but **the tool itself**:

```text
Quelles listes ne sont jamais consultées ?
Quels tags ne servent plus ?
Quelles automatisations génèrent du bruit ?
Quels doublons existent ?
Quels points de capture peuvent être supprimés ?
```

# 72. GTD and Full-Text Search

Modern tools sometimes make extremely fine classification unnecessary.

If a reference can be quickly found by:

```text
recherche plein texte
liens
métadonnées simples
```

there is no need to create dozens of folders.

# 73. GTD and Personal RAG

In a document base augmented by semantic search, GTD serves a different function:

```text
RAG → retrouver et synthétiser de l'information
GTD → suivre des engagements et prochaines actions
```

Do not turn the RAG corpus into an implicit task manager.

A system response:

```text
« Le contrat prévoit un renouvellement en novembre »
```

is not yet a GTD reminder.

You must decide:

```text
Créer un rappel en octobre pour revoir le contrat
```

# 74. GTD and Automatic Calendar

An AI or application can suggest automatically scheduling tasks.

Advantages:

- capacity estimation;
- temporal visibility;
- focus assistance.

Risks:

- unrealistic calendars;
- cascade of rescheduling;
- confusion between intention and actual constraint.

Maintain a distinction between:

```text
engagement horaire réel
```

and:

```text
préférence de travail
```

# 75. Project Review Example

Project:

```text
Documentation API v2 publiée
```

Review:

```text
Résultat toujours voulu ? oui
Échéance réelle ? 15 septembre
Dernière action terminée ? schéma OpenAPI mis à jour
Prochaine action ? relire la section authentification
Waiting For ? retour sécurité sur OAuth
Support à revoir ? ticket #318, notes atelier
```

The project becomes immediately actionable again.

# 76. Weekly Review Example in 30 Minutes

This is just an example:

```text
00–05  collecter les éléments épars
05–10  traiter les inbox urgentes
10–15  revoir calendrier passé/futur
15–20  revoir Waiting For
20–25  revoir Projects et Next Actions
25–28  revoir Someday/Maybe
28–30  capturer idées / décisions
```

If the backlog is large, the first review will likely take longer.

# 77. If the Review Takes Three Hours Weekly

Possible causes:

- inbox never processed between reviews;
- too many active projects;
- system too fragmented;
- references mixed with actions;
- review becomes a productivity session;
- too much metadata to maintain.

The solution isn't necessarily "being more disciplined." Sometimes simplifying the system is needed.

# 78. GTD for Studies

Examples:

```text
Projects
- Rapport de stage rendu
- Examen réseau préparé
- Dossier alternance finalisé

Next Actions
- télécharger le sujet du rapport
- relire chapitre TCP
- demander l'attestation RH
```

Area:

```text
Formation universitaire
```

Reference:

```text
cours PDF
bibliographie
annales
```

# 79. GTD for System Administration

Projects:

```text
Postfix migré
Sauvegarde restaurable validée
Ubuntu 26.04 déployé
```

Next Actions:

```text
@ssh
- vérifier `postconf -n`
- exécuter test de restauration
- lire les erreurs `journalctl -p err`
```

Waiting For:

```text
hébergeur — PTR
client — créneau de maintenance
```

Calendar:

```text
fenêtre de maintenance réelle
expiration certificat
```

# 80. GTD for a Developer

Projects:

```text
Version 2.4 publiée
Bug #431 corrigé
Migration PostgreSQL terminée
```

Actions:

```text
ouvrir le test qui reproduit #431
comparer les plans EXPLAIN avant/après index
préparer changelog 2.4
```

The GitHub backlog remains a source of team work; the personal GTD list doesn't need to copy every ticket.

# 81. GTD for an Independent Activity

Areas:

```text
clients
comptabilité
commercial
infrastructure
formation
```

Projects:

```text
Facture X encaissée
Déclaration TVA déposée
Proposition client Y envoyée
```

Waiting For becomes particularly important for:

- payments;
- purchase orders;
- validations;
- refunds;
- administrative responses.

# 82. GTD and Regulatory Obligations

A legal deadline must be recorded as an actual constraint.

But the necessary action must appear **before** the deadline.

Example:

```text
Calendar
31/10 — échéance déclaration

Next Actions
- télécharger les pièces nécessaires
```

Waiting until the deadline to see the action would be too late.

# 83. Project with Deadline

For a project:

```text
Rapport rendu le 15 septembre
```

you can have:

```text
Calendar
15/09 — deadline réelle

Projects
Rapport final remis

Next Actions
Relire la section 2
```

The calendar contains the constraint; the action list contains what can be done now.

# 84. Incidents and Urgencies

During a production incident:

```text
Engage → le travail qui apparaît devient prioritaire
```

After the incident:

```text
Capture → actions de suivi
Clarify → projets / next actions
Organize → tickets / rappels
Reflect → revue postmortem
```

GTD doesn't prevent reacting to a real emergency.

# 85. GTD and Constant Interruptions

If the entire day is spent on "work as it shows up":

```text
messages → réaction
mail → réaction
appel → réaction
notification → réaction
```

important but non-urgent projects progress little.

The system must allow returning to predefined work once the interruption ends.

# 86. Reducing Notifications

A notification potentially turns an entry into an interruption before it's clarified.

Reducing non-essential notifications can protect the **Engage** step from permanent forced capture.

# 87. A GTD System Doesn't Need to Be Pretty

It must be:

- reliable;
- fast;
- understandable;
- sufficiently complete;
- easy to review.

A beautiful interface with outdated commitments remains a bad system.

# 88. Recommended Learning Progression

## Level 1 — Control

Master:

```text
Capture
Clarify
Organize
```

## Level 2 — Reliability

Add:

```text
Weekly Review
Waiting For
Someday/Maybe
```

## Level 3 — Perspective

Connect:

```text
Projects
Areas
Goals
Vision
Purpose
```

## Level 4 — Adaptation

Simplify tools and automate repetitive points without losing clarity.

# 89. Exercises

## Exercise 1 — Mind Sweep

Spend ten minutes writing down everything that catches your attention without trying to organize it.

Then count:

- actions;
- projects;
- references;
- someday/maybe.

## Exercise 2 — Transform Vague Phrasing

Transform:

```text
banque
serveur
vacances
rapport
moto
```

into results + next actions.

## Exercise 3 — Clean the Calendar

For each dated task:

```text
La date est-elle réellement contrainte ?
```

If not, move to an appropriate list.

## Exercise 4 — Build Waiting For

List all things currently being waited on from other people or organizations.

## Exercise 5 — Weekly Review

Perform a complete review using the checklist from Chapter 53.

# 90. Comprehension Questions

1. Why isn't an inbox a task list?
2. What's the difference between a project and next action?
3. When should you use the calendar?
4. What is Waiting For for?
5. Why is a Weekly Review necessary?
6. What's the difference between Projects and Areas?
7. Why can an artificial deadline reduce trust in the system?
8. What's the difference between GTD and Kanban?
9. How can AI help without deciding your commitments for you?
10. Why isn't Someday/Maybe a backlog of active projects?

# 91. Concise Answers

1. The inbox contains unclarified items; a task list contains already made decisions.
2. A project requires multiple actions; the next action is the concrete, immediately executable step.
3. For events and constraints actually tied to a date or time, not as a wish list.
4. To track what depends on others and avoid forgetting to follow up.
5. Because a system decays over time; the review updates it and restores trust.
6. A project concludes; an area must be maintained.
7. Because accumulating false deadlines turns the system into a noise source.
8. GTD clarifies personal commitments; Kanban mainly visualizes workflow.
9. By helping to rephrase, summarize, and suggest; the commitment validation remains human.
10. Because a Someday/Maybe item isn't currently committed.

# 92. Operational Summary

```text
CAPTURE
→ sortir de sa tête ce qui attire l'attention

CLARIFY
→ qu'est-ce que c'est ?
→ actionnable ?
→ résultat ?
→ prochaine action ?

ORGANIZE
→ Calendar
→ Next Actions
→ Projects
→ Waiting For
→ Someday/Maybe
→ Reference

REFLECT
→ revoir assez souvent
→ Weekly Review

ENGAGE
→ choisir selon contexte, temps, énergie et priorité
```

# 93. The Three Most Useful Questions

When a topic is unclear:

```text
1. Quel résultat est-ce que je veux obtenir ?
2. Quelle est la prochaine action concrète ?
3. Où dois-je revoir ce rappel au bon moment ?
```

These three questions capture much of GTD's practical value.

# 94. Sources and Resources

Primary sources and reference materials:

- David Allen Company — **What is GTD?** : <https://gettingthingsdone.com/what-is-gtd/>
- David Allen Company — resources on the five steps: <https://gettingthingsdone.com/five-Steps/>
- David Allen Company — **Choosing what to do**, featuring the Horizons of Focus and the Three-fold Nature of Work: <https://gettingthingsdone.com/2023/01/choosing-what-to-do/>
- David Allen Company — resources and guides: <https://gettingthingsdone.com/insights/>
- David Allen Company — **The GTD Weekly Review**, the eleven-step sequence: <https://gettingthingsdone.com/2009/05/the-gtd-weekly-review/>
- David Allen, *Getting Things Done: The Art of Stress-Free Productivity*.

> [!note] About Trademarks
> **Getting Things Done**, **GTD**, **Weekly Review**, **Horizons of Focus**, and certain associated model names are trademarks or designations used by the David Allen Company. This course presents the concepts for educational purposes only; it does not replace official books, training, or guides.

# 95. Conclusion

GTD works when the system enables quick answers to four questions:

```text
Qu'est-ce qui a mon attention ?
Qu'est-ce que cela signifie ?
Où se trouve le bon rappel ?
Quelle action est appropriée maintenant ?
```

The main benefit isn't having a more sophisticated to-do list. It's transforming vague commitments into a **decided, organized, reviewed, and actionable** inventory.
