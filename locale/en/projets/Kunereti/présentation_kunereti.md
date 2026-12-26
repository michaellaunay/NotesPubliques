---
titre: Kunereti, Distributed Participatory Innovation
aliases:
- Présentation de Kunereti
- Présentation de KuneAgi V2
type: reflexion
statut: actif
para: projet
domaines:
- communication
themes:
- informatique
- democratie
- kuneagi
- nova-ideo
- decentralisation
- git
- markdown
- obsidian
- agents-ia
- llm
resume: 'Autonomous anticipation article: Kunereti (formerly KuneAgi V2) described as if it were functioning, without a central server. Preface on the origin (2013 thesis, Nova-Ideo, 2017 article, Biblioteko, OSIA), article in six sections with fourteen mobile and PC screen sketches, internal operation (repositories, signed files, declarative processes, votes, AI agents), limitations, glossary, and references.'
auteurs:
- Michaël Launay
maturite: exploree
confidentialite: publique
rag: true
schema_version: 1
uid: 01M76CMTXC3SFXHNSHACY1YPGT
date_creation: 2026-11-11
langue: en
publication:
- notes-publiques
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M76CMTXC7WYQ4PAQW3H2YBKT
empreinte_source: 5185340fbb0ec28da913bdea1cd72027
---
# Kunereti, Distributed Participatory Innovation

> [!warning] Anticipatory Text
> This article describes Kunereti **as if it were fully functional**. This is not the case: as of November 12, 2026, nothing has been implemented. Screens are sketches, usage figures and member names are fictional. The goal is to verify that the project is understandable to a non-technical reader before building it.

> [!info] How to read this document
> It stands on its own. The **preface** explains the project's origins: the Nova-Ideo software, the 2017 article that this text rewrites, the state of the code in 2026, and the two recent works that it reuses ideas from, Biblioteko and OSIA. The **sections 1 to 6** are the article proper, written from the user's perspective. The **section 7** opens the hood for those who want to know how this can work without a server. The **section 8** explains what still doesn't work or never will. A **glossary** and **references** conclude the document. Words in italics followed by an asterisk at their first appearance (*repository*\*, *fork*\*…) are in the glossary.

# Preface: Where Kunereti Comes From

## A. Nova-Ideo and KuneAgi (2013-2026)

In 2013, Amen Souissi defended at Lille 1 University a thesis prepared within Ecréall, the free software services company I had founded: *Process-Centric Modeling for the Complete Generation of Collaborative Portals* [1]. The idea was to formally describe an organization's processes (who does what, in what order, under what conditions) and then **generate** the entire portal from this description. The proof of concept was a collaborative idea box, named **KuneAgi**, meaning "act together" in Esperanto.

Hand-written and generalized, this idea box became in 2014 **Nova-Ideo**, a free software (AGPL v3 license) for participatory innovation and democracy [2]. It is written in Python using the Pyramid web framework; its data lives in an object database (ZODB) and its processes are executed by a homegrown engine derived from the thesis (DaCE). Nova-Ideo was selected in 2016 by Etalab for the Open Government Partnership's toolkit [3], and deployed for several organizations. The name KuneAgi remains the name of the Cosmopolitical variant [4], a European cooperative that uses it for deliberation, funds its development as free software, and has added its own rules: additional voting mechanisms, "citizenship" (peer verification of member identities), email, and German translation.

Ecréall ceased operations in 2023. The code was taken over in 2024 by Logikascium, the EURL I founded and through which I work as an independent, under the name KuneAgi. It works, but on a technical foundation frozen since 2017, with several components no longer maintained by anyone, and its modernization has been underway since 2025. Section C details exactly where it stands.

## B. The 2017 Article

On March 5, 2017, I published *Nova-Ideo, Agile Participatory Innovation* [5], a detailed presentation of the software for a technical audience. This document follows the same structure, section by section. Here's what it said, for those who haven't read it.

- **The observation.** Consultation tools let the crowd vote and comment; they generate enthusiasm but then collapse under the weight of too many ideas. Nova-Ideo aims to *make the crowd think*, not just count it.
- **The idea is personal, the proposal is collective.** One identifies with their idea: criticizing it is seen as criticizing the author. An idea thus has a single author and cannot be modified once published; it can only be duplicated. A proposal, on the other hand, is written collaboratively.
- **Small groups.** Beyond a dozen people, trust and familiarity diminish too much for effective collaboration. A working group is limited to 12 participants, and a member can belong to up to 5 groups. It is better to have several small competing groups than one large one.
- **Short iterations.** The group works in limited-duration cycles. At the end of each cycle, they vote: publish, or continue; and if so, for how long and in what mode.
- **Three co-writing modes.** *Wiki*: anyone can modify without validation. *Validation*: each modification is reviewed by another. *Amendments*: each person modifies independently, groups their changes by intent, justifies them, and the group votes.
- **Majority judgment.** Concurrent amendments are resolved using this voting method [6]: instead of choosing a candidate, each is rated, and the one with the highest median rating wins.
- **Rare tokens.** Each member has 7 tokens to support or reject published content. When out of tokens, they must reclaim one: they arbitrate.
- **Committees.** A steering committee reviews proposals and publishes its opinion in the form of a tricolor light.

All of this remains valid, and Kunereti maintains it. What the article did not mention, because it was taken for granted at the time: Nova-Ideo is **a server**. Someone hosts, administers it, holds the database, the member list, and the voting ballots. And the sorting of ideas (reading, connecting, deduplicating) remains a human task that does not scale.

## C. Where the code stands in 2026

In July 2026, I had the five code repositories in the lineage audited and established a modernization plan [20]. The audit findings explain why the idea of a successor of a different nature became necessary.

| Repository | Role | Last modification | Size |
| --- | --- | --- | --- |
| nova-ideo | The participatory innovation application | March 2020 | 71,700 lines of Python, 439 page templates |
| KuneAgi | The Cosmopolitical variant | March 2023 | 81,500 lines of Python |
| dace | The engine that executes processes | December 2017 | 13,800 lines |
| pontus | The page and form layer | January 2018 | 4,300 lines |
| daceui | The display of actions and processes | December 2018 | 1,700 lines |

The application handles around thirty content types (idea, proposal, amendment, vote, call for ideas, working group, token…) and **24 process families**, described by 92 files. Everything is under AGPL v3 license: the Nova-Ideo lineage belongs to Logikascium, KuneAgi’s specific contributions belong to Cosmopolitical, and the same license on both sides allows the code to flow in both directions.

The diagnosis boils down to four points.

- **A healthy architecture, on an outdated foundation.** The whole system is coherent and well-structured for its time, but it relies on 2017 versions of the Python language, web framework, and database, which no longer receive any security updates.
- **An orphaned foundational brick.** The entire structure depends on a library (substanced) that has never had a stable version and no longer has a roadmap: anyone wanting to continue must become its maintainer.
- **A process engine to partially rewrite.** Its event and scheduling mechanism dates back to 2015 and relies on abandoned components.
- **Concentrated knowledge.** The main developer, responsible for about 85% of the changes, left the project in 2019. Architecture documentation does not exist.

The chosen plan addresses these issues step by step while maintaining the service: regain control of the repositories, rebuild the old version identically to establish a baseline, document, upgrade the foundation to a current Python version, rebuild the interface, and then migrate the data. This is several months of work to eventually restore exactly the same functions on a healthy foundation.

The final step of the plan is the one that triggered everything. Since 2021, I had drawn up a usage report for Nova-Ideo that requested three improvements: **anonymization** of participations, a **simpler interface for majority judgment**, and **automatic merging of similar ideas**, which we initially thought would be handled by a French language model of the time. This merging was never done. In 2026, a general language model handles it effortlessly, along with linking ideas to proposals, synthesizing discussions, and assisting in drafting amendments.

This leads to the question posed by this document. Since the foundation must be rebuilt anyway, and since idea sorting can be entrusted to machines, should we rebuild the same server in a newer version, or change the nature of the tool? Modernization keeps KuneAgi in service. Kunereti explores the other answer.

## D. Two 2026 projects that Kunereti reuses ideas from

**Biblioteko** [7] is a free and decentralized digital library project for an association digitizing books and lending them. Its version 2, specified in November 2026 and not yet developed, is based on a few decisions that are not specific to books:

- a book is a set of ordinary text files, readable without any special software;
- each book has its own *repository*, which anyone can copy and modify on their side;
- members exchange **catalogs**, i.e., lists of repositories, via a simple QR code;
- the state of a book (to verify, published, lent) is written **in the file itself**, in its header, not in a database;
- important decisions are **digitally signed** by those who make them, and anyone can verify these signatures locally without a network.

Replace "book" with "proposal" and "librarian" with "working group": this is a deliberation platform without a server.

**OSIA** (*Obsidian Operating System IA*) [8] is a method I teach for maintaining a personal information system in simple text files, assisted by artificial intelligences. Three of its rules are relevant here:

- the text file is the durable memory; its structured header serves as both the descriptive card and the state memory;
- the location of a file says nothing about its state: one does not move a document from "to validate" to "validated," but changes a line in its header;
- AI **proposes**, the system **verifies**, the human **decides**; and everything must continue to function without AI.

## E. The idea of Kunereti

The project was initially called "KuneAgi V2." Since November 2026, it has borne its own name, **Kunereti**: the *kune* ("collective") of KuneAgi, to which *reti* is added, a verb formed from *reto*, meaning "network." It is an Esperanto neologism meaning "to organize freely, decide equally." KuneAgi was about acting together; Kunereti is about organizing together, freely and equally. The name change reflects a change in nature. KuneAgi remains the name of the server software, still in operation; Kunereti is not a new version but something different. The domain name `kunereti.org` is reserved.

Keep from Nova-Ideo everything related to people (small groups, iterations, amendments, majority judgment, tokens) and replace everything related to the machine. No more server: file repositories shared among members. No more database: the state is stored in files. No more administrator to trust on faith: signatures that everyone verifies. No more manual sorting of ideas: AI agents that organize, without ever making decisions.

***In 2017, I wrote that most "CivicTech" tools made crowds work, while Nova-Ideo aimed to make them think. Nine years later, the ambition remains the same, but there is no longer a platform: no server, no database, no administrator. Only texts, signatures, and people reaching agreement remain.***

# 1. Participatory?

The 2017 observation still holds. Whether discussing participatory democracy or participatory innovation, people are asked for their opinions through voting or comments, and the same pitfall arises: generating enthusiasm but failing to handle the overwhelming number of ideas and comments.

Two things have changed since.

The first is trust. A consultation hosted by the entity that orders it remains, for many participants, a form of communication: whoever controls the server controls the list of voters, the display order, and the delete button. Kunereti removes the server. Each member holds a complete, signed copy of everything that has been written and voted on; no one can rewrite history without it being visible, and a group in disagreement can leave with all the pieces.

The second is sorting. The work that exhausted Nova-Ideo facilitators (reading all ideas, identifying duplicates, grouping them, linking them to proposals) is now handled by language models. They decide nothing: they organize.

The rest remains unchanged. Kunereti organizes the collection of contributions, the co-writing of action proposals by small groups, calls for ideas to address a problem, and support or rejection of published content. Its strength remains the *coopetition* of the iterative cycles of free software, from which it also borrows tools this time: *Git*, *forks*, *pull requests*.

# 2. Join Rather Than Install

In 2017, Nova-Ideo had to be installed via Docker or subscribed to as an online service. There is nothing more to install on the community side, since there is no longer a community side: a community is a file repository that lists the repositories of its working groups, and it is joined by scanning a QR code.

![[projets/Kunereti/kunereti_images/kunereti_croquis_01_rejoindre.excalidraw]]

*Sketch 1 (mobile): Joining a community. We scan, the app verifies the root key fingerprint, creates the member keys, and deposits the application.*

Admission follows the citizenship process of KuneAgi: randomly selected members verify that the candidate is a real person and does not already have an account, then sign. The community knows only a pseudonym and public keys.

Three ways to use Kunereti coexist on the same files:

- the **mobile app**, for contributing, discussing, and voting; it completely hides Git and keys;
- the **workstation**, for writing extensively and preparing amendments: Obsidian note editor [9] or the local portal, which is merely a view of cloned repositories;
- the **command line**, for checking, processing, and automating. Everything the other two do passes through it.

Repositories are hosted wherever the community wishes, on at least two *forges*\*. No single forge is indispensable: two members can exchange an entire working group via USB key.

# 3. First Use: Saying Something

In 2017, one created an idea or question: title, text, keywords, attachments, then publication. Today, one writes what one has to say, and that’s it.

![[projets/Kunereti/kunereti_images/kunereti_croquis_02_contribuer.excalidraw]]

*Sketch 2 (mobile): contribution replaces the 2017 idea creation form. Write, publish; the draft remains in one’s personal copy.*

The member does not enter a title or keywords and does not choose whether their text is “an idea.” They only indicate whether they are making a comment or posing a question, and optionally which call they are responding to. For a question, they can still propose response options; each responder selects their own and argues for it, and free responses are displayed in order of support.

All of this is fluid, and as in 2017, every action defines the nature of the work. The difference is that the commitment is visible: publishing is signing.

![[projets/Kunereti/kunereti_images/kunereti_croquis_03_accueil.excalidraw]]

*Sketch 3 (PC): the welcome screen. Idea calls at the top, my groups, then calculated ideas and proposals, sorted and filtered. Arrows represent support and opposition tokens.*

# 4. Problem Statement

## 4.1 Contribution is Personal, Idea is Calculated, Proposal is Collective

People identify with their idea: criticizing it often feels like criticizing the author. Nova-Ideo addressed this by making the idea a single-author document, fixed at publication, which could only be duplicated. It was correct, but it produced dozens of similar ideas no one connected, and authors upset to see “their” idea forgotten in favor of a better-placed duplicate.

Kunereti separates three objects.

- The **contribution** is personal, signed, and unchangeable once published. This is what I said.
- The **idea** belongs to no one. It is a card written by an agent, the *curator*, based on all contributions saying the same thing. It cites its sources verbatim and names their authors.
- The **proposal** is collective: it is the text a working group co-authors from one or more ideas.

![[projets/Kunereti/kunereti_images/kunereti_croquis_04_idee.excalidraw]]

*Sketch 4 (mobile): an idea card always cites the contributions it is derived from. The misunderstood author says so; they don’t edit the card, they add a contribution.*

The shift is psychological as much as technical. I no longer defend *my* idea against my neighbor’s: I find my quoted sentence next to theirs in a card that bears neither of our names. And if the curator misunderstood me, I say so, adding a contribution instead of starting a dispute.

An idea card has no power. One does not vote on it, no decision depends on it, and the community could erase all cards and recalculate them with another model without losing anything: contributions remain intact. This is why it’s acceptable to entrust it to a machine.

## 4.2 Content Forking

In 2017, “fork” was a metaphor borrowed from free software. It is now the mechanism itself.

Duplicate a proposal, it means copying the group's repository: text, history, amendments, votes, everything comes with it, and the authorship of each sentence remains recorded. A new group can start from the work of another, regardless of its state. The work is never lost, and it is highly adaptable.

The fork has taken on two other roles.

- **The draft.** Everything I haven't submitted yet lives in my personal copy. There's no longer a "save without publishing" button: there's my copy, and the shared repository.
- **The disagreement.** A group that splits doesn't get stuck: one part continues in a copy, and both competing proposals will be submitted for everyone's support. It's exactly "multiple small groups competing on the same topic," which I recommended in 2017 without having the tool for it.

The version history is no longer a feature: it's Git.

## 4.3 Content maps

Nova-Ideo tracked duplications and reuses and allowed navigation through the family tree graph. The map still exists, and it's richer because it no longer depends on what people thought to declare.

![[projets/Kunereti/kunereti_images/kunereti_croquis_05_carte.excalidraw]]

*Sketch 5 (PC): the content map. Parent links are no longer entered: they are read from frontmatters and from the repository history.*

Each file states in its header (its *frontmatter*) what it's derived from, what it responds to, what it amends. On the workstation, Obsidian's graph view displays this map without expanding anything.

## 4.4 Idea calls

The 2017 *challenges* are now called idea calls. They structure the welcome, group contributions by theme, can be open to everyone or restricted to a subset of members, and carry a deadline beyond which no more contributions are accepted.

Coopetition works as before: everyone sees what others have proposed and can build upon, improve, or join a working group born from the call. But it's no longer seen as a list of a hundred ideas where thirty are the same: it shows twelve ideas, each with the number of votes supporting it.

The curator has an additional role. When an idea has received enough contributions from different authors, they flag it as mature and propose opening a working group. They propose; a member initiates.

![[projets/Kunereti/kunereti_images/kunereti_croquis_06_appel.excalidraw]]

*Sketch 6 (mobile): on the left, an idea call, on the right, entry into a working group. When the group is full, the button becomes "Join the waiting list."*

## 4.5 Group work

Humans have an essentially cooperative behavior. They form groups to solve problems, and communication becomes the main activity: the more the group exchanges, the higher the chances of success; the more complementary the profiles, the better the solutions. If cultures differ, it takes time to understand each other, and if convictions clash, the debate must be orchestrated to draw out the richness rather than settle scores.

Nova-Ideo orchestrated this through a configurable business process, "waiting for an integrated process editor." That editor never existed and is no longer needed: a process is a document. Defining the steps of a proposal (which can transition from one state to another, with what signature, under what conditions) is a readable file placed in the community's repository, which the community modifies via voting like any other text.

A working group is born from a mature idea. It receives a repository and a proposal whose summary echoes the original idea. The text is split into sections, following a document template that the community can impose.

![[projets/Kunereti/kunereti_images/kunereti_croquis_07_proposition.excalidraw]]

*Sketch 7 (PC): the proposal, broken down into sections. On the left, the state of the iteration; on the right, the text, its discussion thread, and the synthesis, always marked as written by a machine.*

## 4.6 The Optimal Group Size

Nothing to remove from what I was writing. As soon as a group exceeds ten people, its participants no longer know each other well enough to trust one another, thus becoming neither spontaneous nor efficient. Some withdraw, and the number of discussions before action explodes. It takes more than a hundred people to regain, through sheer numbers, the efficiency of a group of fewer than twelve; and a large group attempting to organize itself most often ends up in a pyramid structure that stifles ideas from its base.

The solution remains to have multiple small groups competing on the same topic, even if another group merges their proposals.

Kunereti therefore keeps the default values: **twelve participants** per group, **five groups** per member, with a waiting list beyond that. These numbers are written in the community charter and can be changed by vote.

What is new is that the small group rule has become a property of the architecture. A group is a repository: twelve people writing in the same repository get along, while a hundred step on each other's toes. And the merging of two competing proposals, which I had presented as a wish, is now an ordinary operation between two repositories sharing a common ancestor.

## 4.7 Iterative Work and Co-Writing Modes

It is rare to write a perfect proposal in one go, even more so when working with multiple people. The work is organized in time-boxed iterations, following agile methods, and participants choose the duration.

### Choosing the Working Mode and Iteration Duration

At the end of each iteration, participants vote: publish the proposal or start another round. If they start another round, they also vote on the duration of the next iteration and its working mode.

![[projets/Kunereti/kunereti_images/kunereti_croquis_08_iteration.excalidraw]]

*Sketch 8 (mobile): the three end-of-iteration votes. Publish or continue, then the duration and mode of the next iteration.*

Three modes always exist, activatable based on the number of participants. At any time, a participant can leave their group, and any member can depart from a copy of the proposal to create a different dynamic. Short cycles prevent stagnation; the application reminds users of deadlines.

### Wiki Mode (No Modification Validation)

Each saved change produces a new version without validation. This mode suits 80% of cases. Its known drawback was giving disproportionate weight to the last change, thus to whoever edits just before the publication vote. That drawback has disappeared: the publication vote is cast on a specific version, identified by its fingerprint. A last-minute change produces another version on which no one has voted.

### Validation Mode

Each change must be accepted, rejected, or corrected by another participant. The process is sequential, with one edit at a time per section, and remains most suitable for form corrections.

![[projets/Kunereti/kunereti_images/kunereti_croquis_09_validation.excalidraw]]

*Sketch 9 (PC): the validation mode. One change at a time, reviewed by another participant who accepts, rejects, or corrects it.*

### Amendment Mode

Co-writing happens in parallel: each person modifies the proposal on their side, in their copy, without knowing others' changes. These will be put into competition.

Let's revisit the 2017 example. A participant modifies the proposal to generalize its meaning and takes the opportunity to rephrase a few sentences. There are several modifications here: some serve the generalization and affect scattered sentences throughout the text, while others are independent rephrasing. Once finished, they must group their modifications and state their intention: an amendment contains one or more correlated modifications.

This was the most difficult screen in Nova-Ideo, and the place where participants were most likely to drop out. It's the one where language model assistance is most helpful.

![[projets/Kunereti/kunereti_images/kunereti_croquis_10_amendements.excalidraw]]

*Sketch 10 (PC): Amendment mode. Group modifications by intention and justify them; the assistant proposes, the author decides and signs.*

The assistant runs on the member's workstation and only reads their copy. It proposes a grouping and a first draft of justification; the member corrects, then signs each amendment. The assistant submits nothing and signs nothing.

At the deadline, amendments are put to a vote. Those that concern the same passages or have the same intention are voted against each other and against the original version. Determining whether two amendments affect the same passage is a text calculation, not a machine opinion.

## 4.8 Majority Judgment

Majority Judgment, stemming from the work of Michel Balinski and Rida Laraki [6], addresses the flaw in the traditional voting system where one does not express an opinion on all choices and ends up voting for the lesser evil.

Each participant assigns to each competing version, including the original text, one of seven ratings: "Excellent," "Very Good," "Good," "Satisfactory," "Passable," "Insufficient," "To Reject." The selected version is the one with the best median rating.

![[projets/Kunereti/kunereti_images/kunereti_croquis_11_jugement-majoritaire.excalidraw]]

*Sketch 11 (mobile): Majority Judgment. Each competing version, including the original text, receives a rating; the result recalculates on one's own phone.*

What's new isn't the voting system itself, but its verification. In 2017, "Nova-Ideo calculates the median": one had to trust Nova-Ideo. Today, a ballot is a file signed by its author, the list of voters is fixed at opening, and the tally is a calculation each participant can redo on their phone. The result is valid only if signed by multiple participants who recalculated it.

In a group of twelve, the vote is pseudonymously nominative: each person assumes their ratings in front of their peers. For community-wide votes, ratings remain sealed until closure, so early results don't influence later voters.

Once amendments are tallied, the selected modifications are applied, a new version is produced, and it's submitted to the group for a publication vote or to start a new iteration.

![[projets/Kunereti/kunereti_images/kunereti_croquis_12_version.excalidraw]]

*Sketch 12 (PC): The new version, crafted by the vote. Each change refers to the amendment and vote that produced it.*

## 4.9 Discussion Threads

One can discuss anything: a proposal, one of its sections, an amendment, an idea, or a free topic. A message is a small signed file indicating what it responds to; a thread is nothing more than the collection of messages discussing the same topic. Images, links, and attached files are allowed.

Two differences from 2017, one welcome, the other to be accepted.

The welcome one: long threads are summarized. A summary written by an agent, always marked as such, states the positions in play and what no amendment yet covers. It makes no recommendations.

The one to accept: it's not an instant messaging system. A message is sent at the next synchronization and arrives at the recipient's next synchronization. Debates happen at the pace of mail, not chat, and that's probably better for reflection.

## 4.10 Notifications

Nova-Ideo used browser notifications, pushed by the server. Without a server, no one pushes: each device checks what has changed since its last synchronization and deduces what concerns its owner.

![[projets/Kunereti/kunereti_images/kunereti_croquis_13_discussion-notifications.excalidraw]]

*Sketch 13 (mobile): on the left, a discussion thread; on the right, notifications. They don't come from a server: the phone deduces them from what has changed since its last synchronization.*

The consequence is subtle but important: no one, anywhere, holds the list of what interests me.

## 4.11 Supporting or Rejecting Content

When an idea, proposal, or response is published, all members can support or reject it.

The social trick is preserved: scarcity. Each member has **seven tokens**. When they've placed all of them, they must arbitrate and take one back to place elsewhere. These movements are recorded, showing the evolution of support over time and revealing seasonal patterns.

The 2017 example still holds: in an organization, a proposal to make bikes available loses its tokens in winter and regains them in summer.

Placing a token is a signature. The ceiling of seven is controlled in the community repository, the only place where all a member's tokens are visible together.

### Committee Feedback

The community can elect decision committees that comment on the implementation of proposals.

The committee ranks proposals, for example based on their support, then publishes its feedback. Sorting can use the history: a committee that meets every winter and sorts by immediate support would never see the bike proposal; with a twelve-month sort, it finds it and notices its relevance for the following summer.

Feedback always takes the form of a traffic light. It is signed by committee members and returns all tokens placed on the content to their owners.

![[projets/Kunereti/kunereti_images/kunereti_croquis_14_jetons-comite.excalidraw]]

*Sketch 14 (mobile): the seven tokens and their history, followed by the pilot committee's feedback, represented by a traffic light and signed.*

The committee has no privileged account. Its members were elected by vote, their role is listed in their profile, and the application rejects feedback that doesn't carry enough signatures.

# 5. Code and Contributions

Nova-Ideo was born from the proof of concept of Amen Souissi's thesis, *Process-Centric Modeling for the Full Generation of Collaborative Portals* [1]. The thesis showed that it was possible to generate the entire code of a portal from modeling business processes. The result was correct, but the interface was unusable; we then inverted the method by writing the "almost perfect" code by hand, then moving back up to the models. In 2017 I announced a formalism merging UML and BPMN and a modeler. They never came to fruition.

Kunereti fulfills the promise differently. The model is no longer transformed into code: **it is executed as is**. A process is a Markdown document whose header declares the states, transitions, roles, and required signatures. Data are Markdown documents whose header specifies the state. Between the two, a few short scripts move a document from one state to another and stop. There is no more process engine, no more object database, no more generated interface library.

What remains of the original project is the essence: an application is a set of processes before it is a set of screens.

The foundation comes from the two works presented in the preface (section D). **Biblioteko** provides the distributed aspect: a repository per work item, shared catalogs via QR code, signed headers, and verification that does not depend on the repository being verified. **OSIA** provides the method: file headers as data models and state memory, agents that propose, and a system that validates. Section 7 details the assembly.

The 2017 GraphQL API has no successor, because there is nothing to query remotely. Reading content from another program is reading files; creating content is writing a file and signing it.

The code is free, under the AGPL v3 license. We propose evolution as we propose an amendment: Kunereti develops within a Kunereti community.

# 6. Conclusion

I concluded in 2017 by saying that participatory democracy and participatory innovation are not just about tools, and that much more social experimentation would be needed before finding the right mechanisms for everyone to express themselves and be heard. I maintain this.

The tool has nonetheless ceased to be an obstacle in two areas. We no longer need to trust the one who hosts it, since no one hosts it. And we no longer need to choose between receiving many ideas and being able to read them.

It has also created another one, which would be dishonest to ignore: each member now carries their keys, and a lost key is not claimed at a counter. The community re-admits the member as it had admitted them, by their peers. It is slower than a "forgot password" link, and it is the price of a system where there is no counter.

As for holacracy, which I hoped would become more than a concept: an organization whose rules are a text that its members amend and vote on using the very tool that governs them, it is no longer very far from reality.

**Michaël Launay**

# 7. Under the Hood

This section is for those who want to understand how a deliberation can function without a server. It can be ignored without losing anything from the article.

## 7.1 Ten Principles

1. **No state outside of repositories.** A group copy contains the text, amendments, messages, votes, results, public keys, and verification programs. No database, no session.
2. **One file, one object, one identifier.** Proposal, section, amendment, ballot, message, member: each is a text file bearing a unique, unchanging identifier, even when copied elsewhere.
3. **Location does not carry state.** There is no "to vote" or "accepted" folder. The state of an amendment is a line in its header.
4. **Decisions are declared transitions.** Accepting an amendment, publishing a proposal, admitting a member: these are transitions from one state to another, described in a readable document that anyone can verify for correctness.
5. **Legitimacy comes from signatures, not hosting.** The person hosting a repository holds the merge button; they do not hold the decision. A collective decision is valid only if the recalculated tally confirms it.
6. **Write without collision.** What multiple people produce simultaneously (messages, ballots, tokens) is always a file per person per action. Two simultaneous contributions never touch the same file.
7. **Exit right is structural.** Anyone refusing a decision can leave with a complete, historical copy including proofs.
8. **AI organizes, humans decide.** Ideas, syntheses, and translations are derived objects, recalculable, with no weight in decisions. The proposal text, amendments, and votes are human and signed.
9. **Everything works without AI or host.** Without AI, we lose idea organization and syntheses, not deliberation. Without a forge, we exchange repositories hand to hand.
10. **All contributions are data, never orders.** A text written by a member cannot command an AI agent.

## 7.2 Where are the files

```mermaid
flowchart TD
  QR["QR code<br/>adresse + empreinte de la clé racine"] --> C
  C["Dépôt de la communauté<br/>membres, charte, règles,<br/>liste des groupes, scrutins communs, jetons"]
  C --> I["Dépôt d'idées<br/>contributions des membres<br/>+ fiches d'idées calculées"]
  C --> G1["Dépôt du groupe A<br/>une proposition, ses amendements,<br/>ses messages, ses votes"]
  C --> G2["Dépôt du groupe B"]
  C -.-> C2["Autre communauté"]
  G1 --> F1["Copie d'Alice<br/>ses brouillons"]
  G1 --> F2["Copie de Bob<br/>ses brouillons"]
  F1 -- "demande de fusion" --> G1
```

*Figure 1: A community is a repository that catalogs others. Each working group has its own; each member works in their copy.*

- The **community repository** is the expanded catalog of Biblioteko: it lists group repositories and holds what is common (member profiles, charter, process definitions, general votes, tokens). It is joined via its QR code, which contains its address and the fingerprint of its main key.
- A **group repository** contains a proposal and everything related to it. A group = a proposal = a repository. The text is split into **sections**, one per file: this allows two amendments addressing different passages to merge without interfering, and to specify exactly which version was voted on.
- The **idea repository** receives free member contributions and the idea profiles generated by agents.
- The **personal copy** (the *fork*) is where drafts reside. The "draft" in Nova-Ideo is no longer a state: it is the fact that a text exists only with me.

## 7.3 What a file looks like

Here is an amendment as it is recorded. The part between the two lines of dashes is the header, read by programs; what follows is free text, read by people.

```yaml
---
type: amendment
uid: "01KB7M3QX2…"                          # identifiant unique, immuable
proposal: "01KB6Z…"                         # la proposition amendée
author: "member:01KA9P…"                    # pseudonyme de l'auteur
title: "Décaler d'un jour"
targets:                                    # sections visées et version de départ
  - {section: "01KB70…", base_digest: "sha256:4a1e…"}
intention: "Décaler d'un jour pour éviter les lundis."
justification: "Le lundi tombe souvent sur un retour de congé."
ideas: ["01KB2C…"]                          # idées liées, proposées par l'assistant
conflicts_with: ["01KB7N…"]                 # amendements touchant le même passage (calculé)
workflows:
  amendment: {state: to_vote}               # l'état, et rien d'autre, dit où en est l'amendement
signature: {signer: "member:01KA9P…", value: "ed25519:…"}
---
Explication libre de l'amendement.
```

The changes themselves are not copied: they are in the repository's history. The profile holds what the history cannot express: the intention, justification, and state.

## 7.4 Processes are documents

In Nova-Ideo, a process ("a proposal is first open, then in progress, then voted on...") was code executed by a engine. Here it is a file listing possible states and allowed transitions, with for each: who has the right, whether a signature is required, and any prerequisite condition.

```yaml
name: amendment
states: [neutral, submitted, to_vote, accepted, rejected, withdrawn, merged]
transitions:
  - {from: submitted, to: to_vote,  roles: [member]}
  - {from: to_vote,   to: accepted, roles: [deliberation], signature: true,
     preconditions: [{ballot: amendments, state: tallied, outcome: accepted}]}
```

The `deliberation` role is the cornerstone. A transition of this role is not triggered by any particular person: it occurs regularly if, and only if, a closed and counted vote justifies it. Changing a state file is done by a small program that checks all this, writes the new header in one go, and stops. Replaying it changes nothing.

| Process | States | Who advances it |
| --- | --- | --- |
| Member admission | candidate, under verification, member, suspended, resigned, excluded | The candidate, randomly selected verifiers, a vote |
| Idea | extracted, merged, linked, dormant | An agent, exclusively |
| Proposal | open, in progress, amendment vote, publication vote, submitted, reviewed, adopted or rejected, archived | The group, its votes, the committee |
| Amendment | submitted, under vote, accepted, rejected, withdrawn, merged | The author, a vote |
| Vote | open, closed, counted, canceled | Declared dates, signed count |
| Moderation | reported, before jury, kept, hidden | The reporter, a randomly selected jury |

## 7.5 Voting Without a Central Ballot Box

A **vote** is a file that fixes the question, candidates, voting method, dates, and the list of voters, frozen at opening. A **ballot** is a file per voter, signed; the signature ties the ballot to that specific vote, so it cannot be copied elsewhere.

The **count** is a fully determined calculation: it discards ballots not on the list, improperly signed, or received after closure, then applies the rule. For majority judgment, the tie-breaking rule between two candidates with the same grade must be specified without any ambiguity, so that two different programs yield exactly the same result. This result is valid only after being recalculated and co-signed by multiple members.

The question of time remains: without a server, there is no common clock. Closure is therefore itself a signed act that freezes the list of received ballots. A ballot missing from this list is rejected, regardless of the date it displays; a wrongly excluded member can produce their signed ballot as proof, and a jury can cancel the vote.

| Secret level | How | What it guarantees | What it does not guarantee |
| --- | --- | --- | --- |
| Public | Signed ballot in plain text, under pseudonym | Everyone can verify everything | No secrecy |
| Sealed | During voting, only a hash of the ballot is published; it is revealed after closure | Early results do not influence late voters | Secrecy after revelation |
| Secret | Ballots encrypted for a key shared among randomly selected scrutineers, according to a published verifiable voting protocol like Belenios [10] | Secrecy and verifiability | Resistance to coercion; scrutineers must be reachable |

## 7.6 Discussing Without Messaging

A message is a signed file that states what it is about and what it responds to. A "thread" is not an object: it is the set of messages that refer to the same subject. Private messages are encrypted for their sole recipients [11]. A report is a special type of message; hiding a message is a signed decision by a jury, and the hidden text remains in the history.

Notifications are not stored anywhere. Each device compares the state of the repositories before and after synchronization and deduces what concerns its owner.

## 7.7 AI Agents and Their Limitations

| Agent | What it reads | What it writes | What it never does |
| --- | --- | --- | --- |
| **Idea Curator** | Contributions, messages, amendment justifications | Idea cards; a message to indicate an idea is ready | Touching a proposal, vote, or member card |
| **Amendment Assistant** (on the member's post) | The member's personal copy | Nothing in shared repositories: it suggests, the member signs | Signing or submitting on behalf of the member |
| **Synthesizer** | Messages from a thread or iteration | Marked as such summaries | Arbitrating, recommending a vote |
| **Translator** | Sections and messages | Derived versions in other languages | Being authoritative: only the group's language is authoritative |
| **Watcher** | Messages | Reports | Hiding: only a jury hides |

OSIA's rule requires that AI proposes and humans validate. However, no one validates idea cards. This is acceptable under four conditions, all met:

- The card is **recalculable**: it can be deleted and recreated from intact contributions;
- It is **powerless**: no decision depends on an idea; votes are on amendments and proposals, never on an idea;
- It is **traceable**: it quotes contributions verbatim and indicates which model produced it;
- It is **contestable**: those who feel misunderstood write it, and this remark is reviewed like any contribution.

The day someone wants to vote on an idea, this reasoning falls apart.

What can be calculated is not entrusted to AI: determining if two amendments affect the same passage, tallying, random selection, verifying a signature are ordinary programs that always yield the same result.

Who runs the model if there's no server? Any member can run it at home with their chosen model. To ensure everyone sees the same ideas, the community votes to designate an executor and assigns them a key; their writings are verified like human ones and confined to the idea repository. Any member can recalculate and publish the discrepancy.

## 7.8 Who Commands

- **Hosts are clerks.** The owner of a repository can merge, but the automatic control that authorizes the merge is installed outside the controlled repository and rejects anything not following a regular transition. Owners are designated and revoked by vote.
- **Peer admission.** Randomly selected members verify that the candidate is a real person, has no existing account, and sign "I have verified" without recording what they saw. The community only knows a pseudonym and public keys. This protects against multiple accounts, without which no vote makes sense; KuneAgi already practiced this.
- **Verifiable random selection.** Verifiers, jurors, and scrutineers are designated by a calculation anyone can recalculate, based on a public value no one could have known in advance.
- **Roles are elected.** The "examiners" and "moderators" in Nova-Ideo are no longer privileged accounts but roles recorded in member cards via vote.

## 7.9 Nova-Ideo Yesterday, Kunereti Today

| In Nova-Ideo | In Kunereti |
| --- | --- |
| A platform on a server | A community repository and its QR code |
| A user account and password | A pseudonymized member profile and a key pair |
| An idea entered and moderated by humans | A profile calculated by the curator agent |
| A proposal, object of the database | A group repository and its sections |
| A draft | What exists only in my copy |
| An amendment with its explanations | A sequence of modifications and a signed profile |
| A cycle end timer | Declared dates and a signed closure |
| A server-calculated vote | Signed ballots and a recount performed by each participant |
| A support token | A signed file in the community repository |
| A discussion thread | Messages that refer to the same topic |
| Server-sent alerts | Alerts deduced by each device |
| A process engine | Documents describing processes, and small programs |

# 8. What Still Doesn't Work, or Never Will

An anticipatory text derives its limitations from its reader.

- **Accessibility is the risk that can cancel everything.** Git, keys, and personal copies are out of reach for most people. All the sketches assume an application that completely hides them. Such an application does not exist, and it is this application that is difficult to build, not the rest.
- **Key management.** Losing your key means losing your member identity. Re-admission by peers is slow and opens a door to manipulation.
- **No real-time.** Exchange happens at the pace of synchronizations.
- **Truly secret voting** without a trusted third party is a research topic. The first two levels of the table are within reach; the third requires a proven protocol and scrutineers.
- **Nothing is erased.** A signed history copied by everyone cannot be forgotten. Pseudonymity and the absence of any identifying data in repositories are the only response to the right to erasure; this must be validated by a jurist before any real-world use.
- **"No server" does not mean "no infrastructure."** There is no application server or imposed host; but a private repository relies on the access rights of its host.
- **Scalability.** Hundreds of repositories and thousands of small message files require selective synchronization, which remains to be designed.
- **Agent drift.** Two models do not sort ideas in the same way. This is tolerable only because ideas hold no power.
- **Existing systems.** Transitioning from a live Nova-Ideo instance to repositories requires a full export of the database, which is not written. And Kunereti does not exempt from the modernization described in the preface: as long as Kunereti is not usable by everyone, KuneAgi serves.

The decisive experience is modest: five people, a real text, amendments, and a majority judgment vote, done manually and via command line. If this does not hold for five, nothing else deserves to be built.

# Appendix: Correspondence with 2017 Illustrations

| 2017 Illustration | Sketch | What Has Changed |
| --- | --- | --- |
| 1. Idea submission form | 2 | Free contribution; no title or keywords |
| 2 and 3. List or block view | 3 | Ideas displayed are computed, not entered |
| 4. Idea duplication | 4 | Dispute a link; duplicate a proposal |
| 5. Dependency graph | 5 | Links read from files |
| 6 and 7. Challenge | 6 | Idea callout, mature ideas flagged |
| 8. Proposal created from an idea | 7 | Text in sections, one repository per group |
| 9. Join a group | 6 | Unchanged: 12 spots, 5 groups |
| 10. Cycle status | 7 | Unchanged |
| 11 and 13. Iteration duration and mode | 8 | Unchanged |
| 14. Modification validation | 9 | Unchanged |
| 15. Amendment creation | 10 | Assisted grouping |
| 16. Majority judgment | 11 | Signed ballots, replayable tally |
| 17. New version | 12 | Each change refers to its vote |
| 18. Discussion threads | 13 | Asynchronous, summarized |
| 19. Notifications | 13 | Calculated on device |
| 20. Committee feedback | 14 | Signed by an elected committee |
| — | 1 | Join via QR code (new) |

# Glossary

| Term | Meaning in This Document |
| --- | --- |
| **Agent** | A program that delegates a bounded task to a language model (organizing ideas, summarizing threads) and is only allowed to write in one specific location |
| **Amendment** | A set of text modifications serving a single purpose, accompanied by justification |
| **Key (key pair)** | Two linked numbers: the private key, which is kept, is used to sign; the public key, which is shared, allows everyone to verify the signature |
| **Repository** | A folder of files for which Git maintains the full history. It can be copied entirely from one machine to another |
| **Merge request** | A proposal to integrate changes made in a copy into a repository |
| **Hash** | A short sequence of characters calculated from a file; even the smallest file change alters it |
| **Forge** | A service that hosts Git repositories and manages access rights and merge requests (GitHub, GitLab, etc.) |
| **Fork** | A personal copy of a repository that retains memory of its origin and can evolve independently |
| **Frontmatter** | The header of a Markdown file, between two lines of dashes, containing structured information: type, author, status, signature |
| **Git** | Free version control software [12]: it records every state of a set of files and can reconcile separately made changes |
| **Iteration** | A limited-duration work cycle, after which the group votes on the next steps |
| **Token** | A mark of support or opposition. Each member has seven |
| **Majority judgment** | A voting method where each voter assigns a grade to each candidate; the candidate with the highest median grade wins |
| **LLM, language model** | An artificial intelligence program that reads and generates text |
| **Markdown** | A simple text writing convention (titles, lists, links) that is readable as-is and by any software |
| **Obsidian** | A note editor that works on a folder of Markdown files and displays their links |
| **Pseudonym** | The name under which a member acts; their civil identity is not recorded anywhere |
| **Digital signature** | A verifiable proof that a text has been approved by the holder of a key and has not been altered since |
| **Transition** | The passage of a document from one state to another, permitted or not by the process definition |
| **Workflow, process** | A list of possible states for a document type and the allowed transitions between them |

# References

**Project Origin**

1. Amen Souissi, *Process-Oriented Business Modeling for Full-Stack Collaborative Portal Generation*, PhD thesis, University of Lille 1, 2013. <https://hal.science/tel-00935324v1>
2. Nova-Ideo, KuneAgi, and their libraries (dace, pontus), source code under AGPL v3 license. <https://github.com/ecreall>; adopted by Logikascium: <https://github.com/michaellaunay/kuneagi>
3. Nova-Ideo profile in the Open Government Partnership Toolbox (Etalab, 2016). <https://ogptoolbox.org/fr/tools/7873>
4. Cosmopolitical, European cooperative. <https://www.cosmopolitical.coop/>
5. Michaël Launay, *[Nova-Ideo, Agile Participatory Innovation](https://connect.ed-diamond.com/Linux-Pratique/lp-101/organiser-un-brainstorming-geant-l-innovation-participative-en-pratique-avec-nova-ideo?__cf_chl_tk=R1qpge4P7.VBMX.snRgDyZz2QTIkBZpmj6cfqyUFh5w-1793372269-1.0.1.1-Gj8SMVO1Rr0rrg4A2QMKE9kYeR90aZEYPh6bSrb2nWQ)*, article from March 5, 2017, Creative Commons BY-NC-ND license. Previous oral presentation: *Nova-Ideo, a Collaborative Idea Box*, PyConFR 2015.

**Voting Methods**

6. Michel Balinski and Rida Laraki, *Majority Judgment: Measuring, Ranking, and Electing*, MIT Press, 2011. French presentation: <https://fr.wikipedia.org/wiki/Jugement_majoritaire>; popularization by David Louapre, *Science étonnante* channel: <https://youtu.be/ZoGH7d51bvc>

**Reused Work**

7. Biblioteko, decentralized digital library: version 2 specification and architecture decisions, November 2026. <https://github.com/michaellaunay/biblioteko>
8. Michaël Launay, *Obsidian OSIA: [Building Your Personal Augmented Operating System with AI](https://github.com/michaellaunay/NotesPubliques/blob/master/cours/Obsidian%20OSIA%20Construire%20son%20syst%C3%A8me%20d'exploitation%20personnel%20augment%C3%A9%20par%20l'IA.md)*, course, 2026.

**Tools and Techniques**

9. Obsidian, Markdown note editor. <https://obsidian.md/>
10. Belenios, verifiable electronic voting system (Inria, CNRS, University of Lorraine). <https://www.belenios.org/>
11. `age`, file encryption format. <https://age-encryption.org/>
12. Git, decentralized version control. <https://git-scm.com/>
13. S. Josefsson and I. Liusvaara, *Edwards-Curve Digital Signature Algorithm (EdDSA)*, RFC 8032, 2017: Ed25519 signature used for headers. <https://www.rfc-editor.org/rfc/rfc8032>
14. A. Rundgren, B. Jordan, and S. Erdtman, *JSON Canonicalization Scheme (JCS)*, RFC 8785, 2020: unique formatting of headers before signing. <https://www.rfc-editor.org/rfc/rfc8785>
15. ULID specification, sortable unique identifiers. <https://github.com/ulid/spec>

**Group Work** (references from the 2017 article)

16. Frederick P. Brooks, *The Mythical Man-Month*, Addison-Wesley, 1975: communication cost grows faster than team size. <https://fr.wikipedia.org/wiki/Le_Mythe_du_mois-homme>
17. Jean-Michel Cornu, *The Facilitator's Guide*. <http://www.cornu.eu.org/texts/guide-de-l-animateur>
18. La Quadrature du Net, on the Open Government Partnership summit of December 2016. <http://lqdn.fr/node/10118>
19. Holacracy. <https://fr.wikipedia.org/wiki/Holacratie>

**Code Status**

20. *Audit and Modernization Plan — Nova-Ideo, DaCE, Pontus, DaceUI*, Logikascium, July 13, 2026, working document: analysis of public repositories `ecreall/nova-ideo`, `KuneAgi`, `dace`, `pontus`, and `daceui`.

> [!note] Related notes in this vault
> Optional: [[kunereti]] (detailed design, for developers), [[KR _Analyse]] (analysis and usage scenarios), [[Présentation Nova-Ideo]] (project history), [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA|OSIA course]].
