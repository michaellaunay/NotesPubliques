---
schema_version: 1
uid: 01M02EX5B65QGYQ356M4PSCDAK
titre: History of UNIX, GNU, and Linux
aliases:
- Historique Linux
- Histoire de Linux
- Histoire de GNU/Linux
- Histoire UNIX et BSD
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- histoire-informatique
- unix
- bsd
- gnu-linux
- noyau-linux
- logiciel-libre
- open-source
resume: Historical and conceptual course on the roots of UNIX, BSD, GNU, and Linux, the birth of free software and open source, the emergence of distributions, the kernel development model, and the evolution of the ecosystem up to 2026.
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-04-22
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B6S3VA583WXXYGA4NH
empreinte_source: 5039fe08bac6a125796eb6367ab055f9
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 01 — D'Unix à Linux|1]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 588 to 9,147 words, complete replacement of previous text) verified on the same day: diagram, titles, links, and dated statements checked. The previous version remains in the git history of the repository.

# History of UNIX, GNU, and Linux

> [!abstract] Objectives
> Understand **where Linux comes from**, why it resembles UNIX without being UNIX, what GNU contributed, how BSD fits into this history, and why the current ecosystem is the result of multiple technical, legal, and community lineages that have intersected for over half a century.

See also: [[GNULinux]], [[Les distributions Linux]], [[git]], [[Docker]], [[Les namespaces Linux]], [[proc]], [[Initialisation système et des services]].

> [!important] Central Idea
> Linux did not emerge as a complete operating system out of nowhere in 1991. It inherits ideas from UNIX, relies on many components of the GNU project, develops in parallel with the BSD family, and gradually becomes the kernel of an immense ecosystem spanning servers, Android phones, cloud computing, supercomputers, and embedded systems.

---
# 1. Words to Not Confuse

The history becomes much simpler when we separate some notions often mixed together.

## 1.1 UNIX

**UNIX** historically refers to the family of systems derived from the system created at Bell Labs starting in 1969.

Today, `UNIX®` is also a registered trademark of **The Open Group**. A system can only officially use this trademark if it meets the certification program corresponding to the **Single UNIX Specification**.

Thus:

```text
origine historique UNIX
        │
        ├── nombreuses lignées historiques
        │
        └── standardisation POSIX / Single UNIX Specification
                                  │
                                  └── certification UNIX®
```

A system can therefore be very close to UNIX without being a certified UNIX® product.

## 1.2 Unix-like

**Unix-like**, or "Unix-type," refers to a system that adopts a large part of UNIX's concepts and interfaces without necessarily descending directly from AT&T's historical code or possessing the UNIX® certification.

GNU/Linux is generally described as a Unix-type system.

## 1.3 Linux

Strictly speaking, **Linux is the kernel** initiated by Linus Torvalds in 1991.

The kernel manages, among other things:

- processes;
- memory;
- drivers;
- file systems;
- network stack;
- scheduling;
- isolation;
- system calls.

It does not constitute the entire user environment by itself.

## 1.4 GNU

**GNU** is a project launched by Richard Stallman in 1983 to build a free UNIX-compatible operating system.

GNU provides, historically or today, notably:

- GCC;
- GNU Binutils;
- GNU Bash;
- GNU Coreutils;
- glibc;
- GDB;
- GNU Make;
- Emacs;
- numerous other tools.

## 1.5 GNU/Linux

The term **GNU/Linux** emphasizes that many distributions combine:

```text
noyau Linux
    +
outils et bibliothèques GNU
    +
autres logiciels libres ou propriétaires
    +
gestionnaire de paquets
    +
configuration et intégration de la distribution
```

The Free Software Foundation recommends the term GNU/Linux for these systems.

In common usage, the word **Linux** is also used to refer to the entire distribution. Both usages exist; it's simply important to know at which level we're speaking.

## 1.6 BSD

**BSD**, for *Berkeley Software Distribution*, refers to the lineage stemming from the work of the University of California, Berkeley, on UNIX.

This lineage has produced, among others:

- FreeBSD;
- NetBSD;
- OpenBSD;
- DragonFly BSD;
- a significant part of the foundations of Darwin, and thus of macOS and iOS.

## 1.7 POSIX

**POSIX** standardizes Unix-type system interfaces to promote program portability.

POSIX therefore does not refer to a kernel or a distribution.

A program written respecting the standardized interfaces has a better chance of being portable across multiple Unix-type systems.

> [!note]
> In 2026, the modern reference is the POSIX family of specifications, notably IEEE Std 1003.1 and The Open Group's Base Specifications. Issue 8 corresponds to the 2024 edition.

---
# 2. Before UNIX: The Need for Time Sharing

## 2.1 Computers of the 1960s

The first large computers were expensive, and their usage was very different from that of modern machines.

It was common to submit a job to a machine and then wait for the result.

One idea then became essential: **time-sharing**.

The goal was to allow multiple users to interact with the same machine while giving the impression that each user had their own dedicated workspace.

## 2.2 CTSS and Multics

The MIT developed CTSS, and later collaborated with General Electric and Bell Labs on the **Multics** (*Multiplexed Information and Computing Service*) project.

Multics was ambitious:

- multi-user;
- interactive;
- time sharing;
- memory protection;
- hierarchical file system;
- security and resource sharing.

Bell Labs withdrew from the project in 1969.

This withdrawal does not mean that Multics was a total failure. Many ideas survived and strongly influenced subsequent systems.

## 2.3 The Bell Labs Team

Among the researchers involved were:

- Ken Thompson;
- Dennis Ritchie;
- Doug McIlroy;
- Joe Ossanna.

They wanted to maintain an interactive and user-friendly programming environment, but on a much simpler system.

It was in this context that UNIX emerged.

---
# 3. 1969-1973: The Birth of UNIX

## 3.1 1969: Early Work

In 1969, Ken Thompson developed the first components of the system that would become UNIX on a **DEC PDP-7**.

He worked on:

- a file system;
- a notion of processes;
- a command interpreter;
- an editor;
- an assembler;
- several utilities.

The important idea was not just to create a functional system, but to build an environment where programming was enjoyable.

## 3.2 From Unics to Unix

The name is traditionally associated with a pun on **Multics**. Brian Kernighan is often credited with the name `Unics`, later changed to `Unix`.

The `UNIX` spelling eventually became widely adopted.

## 3.3 The PDP-11

Starting in 1970, UNIX was ported to the **PDP-11** family.

This port was significant because the system gradually ceased to be tied to the original PDP-7.

## 3.4 The C Language

Dennis Ritchie developed the **C** language based on earlier work on B and NB.

The link between C and UNIX became fundamental.

In **1973**, UNIX was largely rewritten in C.

This decision profoundly changed its future.

A system written almost entirely in assembly language depends heavily on a specific hardware architecture. A system written primarily in C is much easier to port.

```text
assembleur spécifique à une machine
              │
              ▼
        portage coûteux

             versus

     grande partie en C
              │
              ▼
        portage facilité
```

> [!important]
> The portability of UNIX is one of the main reasons for its influence. The **UNIX + C** combination became an extremely powerful model for teaching, research, and industry.

---
# 4. The Unix Philosophy

The history of UNIX is not just a series of versions. The system also popularized a way of designing tools.

## 4.1 Simple and Composable Tools

A frequently summarized idea under the name "Unix philosophy" is to build small programs that do one thing well and can be combined.

Example:

```bash
cat access.log | grep ' 500 ' | sort | uniq -c
```

A more idiomatic form is:

```bash
grep ' 500 ' access.log | sort | uniq -c
```

Each program has a precise role, and the shell allows building more complex processing.

## 4.2 Is Everything a File?

The phrase "everything is a file" is convenient but imprecise.

The more useful idea is that UNIX exposes many resources through homogeneous interfaces inspired by files and file descriptors.

Under Linux, we find this logic with:

- ordinary files;
- terminals;
- pipes;
- sockets;
- devices;
- pseudo-file systems such as `/proc` and `/sys`.

## 4.3 Pipes

**Pipes** become an emblematic element of UNIX.

Example:

```bash
ps aux | grep nginx
```

The output of one program becomes the input of another.

This composability remains at the heart of modern GNU/Linux administration.

---
# 5. Universities and the Rise of BSD

## 5.1 Why UNIX Arrives in Universities

AT&T is then subject to regulatory constraints related to its telecommunications business.

UNIX is provided to various institutions, particularly academic ones, with its source code under the licenses of the time.

> [!warning]
> It is incorrect to present this distribution as a "first open source license." The modern concept of open source and its definition would appear much later. The legal conditions of AT&T's UNIX licenses do not correspond to the modern definition of an open source license.

## 5.2 Berkeley

The University of California at Berkeley becomes one of the major development centers around UNIX.

Bill Joy and other researchers develop the **Berkeley Software Distribution**.

In **1977**, the first BSD is distributed.

## 5.3 Major Contributions of BSD

BSD contributes to the dissemination or development of many important technologies, including:

- the TCP/IP stack;
- Berkeley sockets;
- `vi`;
- the C shell;
- many system tools;
- improvements to file systems and networking.

## 5.4 4.2BSD and TCP/IP

**4.2BSD**, published in 1983, plays a major role in the dissemination of TCP/IP in academic and research environments.

DARPA funding strongly contributed to these networking efforts.

The **Berkeley sockets** become an extremely influential network programming interface.

We still see this model today:

```c
socket()
bind()
listen()
accept()
connect()
send()
recv()
```

## 5.5 Two Families Emerge

In the 1980s, we can roughly distinguish between:

```text
                    UNIX historique
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
        System V                    BSD
          AT&T                 UC Berkeley
```

The reality is more complex: the different branches influence each other mutually, and vendors integrate elements from both worlds.

---
# 6. UNIX Becomes an Industrial Issue

## 6.1 System III and System V

AT&T commercializes different generations of its UNIX, including:

- System III;
- System V;
- System V Release 2;
- System V Release 3;
- System V Release 4.

**System V Release 4 (SVR4)** in fact combines technologies from several Unix lineages.

## 6.2 Vendor UNIX Variants

Many vendors develop their own variants:

- SunOS then Solaris at Sun Microsystems;
- AIX at IBM;
- HP-UX at Hewlett-Packard;
- IRIX at Silicon Graphics;
- Ultrix at DEC;
- Xenix at Microsoft/SCO;
- UnixWare;
- and others.

The success of UNIX thus also leads to fragmentation.

## 6.3 The "Unix Wars"

At the end of the 1980s and the beginning of the 1990s, industrial players sought to impose or standardize different variants.

For a developer, the problem becomes evident:

```text
application UNIX
      │
      ├── fonctionne sur système A
      ├── nécessite des adaptations sur B
      └── se comporte différemment sur C
```

This fragmentation reinforces the interest in portability standards.

---
# 7. POSIX and Standardization

## 7.1 Why Standardize?

The goal of POSIX is to define common interfaces across different Unix-like systems.

This concerns, among other things:

- system calls;
- C library;
- shell;
- utilities;
- processes;
- signals;
- files;
- threads;
- network interfaces according to the relevant standard sets.

## 7.2 Code Portability

A program that uses only standardized POSIX interfaces minimizes its dependency on a specific system.

Conceptual example:

```text
programme C POSIX
      │
      ├── GNU/Linux
      ├── BSD
      ├── macOS
      └── UNIX certifié
```

This does not guarantee that a program will work without any adaptation, but provides a significant common base.

## 7.3 UNIX Is Now a Certification

The Open Group currently manages the UNIX® trademark.

Only certified and compliant products according to the applicable program may officially use the trademark.

Therefore, it is necessary to distinguish between:

| Term | Meaning |
|---|---|
| historical UNIX | family originating from Bell Labs |
| UNIX® | current trademark and certification |
| Unix-like | system conceptually similar to UNIX |
| POSIX | family of interface standards |
| Linux | Unix-type kernel, not derived from historical UNIX code |

---
# 8. 1983: Birth of the GNU Project

## 8.1 Context

In the early 1980s, Richard Stallman noticed that the software environment he knew at MIT was becoming increasingly proprietary.

Access to source code and the right to modify or share a program were no longer considered self-evident.

## 8.2 Announcement of the GNU Project

On **September 27, 1983**, Stallman announced the **GNU** project.

GNU stands for:

```text
GNU's Not Unix
```

It is a **recursive acronym**.

The project development actually began in 1984.

## 8.3 Why be compatible with UNIX?

GNU does not seek to legally replicate UNIX.

The project aims to build a **free system compatible with Unix concepts and interfaces**.

The choice is pragmatic:

- UNIX is already well known;
- its architecture has proven itself;
- many programmers are familiar with its interfaces;
- compatibility facilitates migration.

## 8.4 GNU is not just a collection of tools

The initial goal is indeed a **complete operating system**.

Such a system requires:

```text
noyau
+ bibliothèques
+ compilateur
+ shell
+ éditeur
+ assembleur
+ linker
+ debugger
+ utilitaires
+ documentation
+ applications
```

Many components will be completed long before the GNU kernel itself.

---
# 9. 1985: Free Software Foundation and Free Software

## 9.1 Founding of the FSF

The **Free Software Foundation (FSF)** was founded in October 1985 to support the development of GNU and defend free software.

## 9.2 "Free" does not mean "free of charge"

The English word `free` is ambiguous.

In **free software**, it refers to **freedom**, not necessarily to price.

Free software can be sold.

## 9.3 The Four Freedoms

The FSF's definition is based on four fundamental freedoms, numbered from 0 to 3:

- run the program for any purpose;
- study how it works and modify it;
- redistribute copies;
- redistribute modified versions.

Access to source code is a necessary condition for the freedoms of study and modification.

## 9.4 Copyleft

**Copyleft** uses copyright law to ensure that certain freedoms are preserved when distributing derivative works.

It does not mean "no copyright."

On the contrary:

```text
droit d'auteur
      │
      ▼
licence accordant des libertés
      │
      ▼
condition de conserver ces libertés
```

---
# 10. The GNU General Public License

## 10.1 GPLv1

The **GNU GPL version 1** was published in **February 1989**.

It formalizes a copyleft mechanism designed to prevent redistributed software from losing the freedoms granted by the license.

## 10.2 GPLv2

The **GPL version 2** was published in **June 1991**.

This is the license under which the Linux kernel is still distributed today, with the specific wording of the Linux project regarding version 2.

## 10.3 GPLv3

The **GPL version 3** was published in 2007.

It addresses issues that emerged since GPLv2:

- patents;
- devices preventing execution of modified versions;
- international legal compatibility and precision.

The Linux kernel has not migrated to GPLv3.

## 10.4 Free license versus permissive license

The BSD world traditionally uses more permissive licenses.

Schematically:

| Family | General idea |
|---|---|
| GPL / copyleft | redistributed versions must preserve certain freedoms |
| BSD / MIT / Apache | more permissive reuse, including in some proprietary software |

This philosophical difference in legal approach will have a significant impact on ecosystems.

---
# 11. GNU at the End of the 1980s

By the end of the 1980s, the GNU project already had many major components in place:

- GCC;
- Emacs;
- GDB;
- GNU Make;
- Bash;
- Binutils;
- various libraries and commands.

The main component still missing to provide the intended GNU system is a sufficiently operational kernel.

## 11.1 GNU Hurd

The GNU project develops **GNU Hurd**, built around the Mach microkernel.

This represents a very different architecture from the Linux kernel.

```text
GNU Hurd
   │
   ├── micro-noyau Mach
   └── ensemble de serveurs Hurd
```

Development is technically ambitious but progresses more slowly than expected.

> [!important]
> **Mach belongs to the history of GNU Hurd and several systems derived from this lineage; it is not the kernel of NetBSD.** The old version of this note conflated these histories.

---
# 12. BSD gradually frees itself from AT&T code

## 12.1 Networking Release 1

In 1989, Berkeley released **Networking Release 1**, commonly known as `Net/1`, which gathers distributable network code under a BSD license.

This does not mark the birth of NetBSD.

## 12.2 Networking Release 2

In 1991, **Net/2** appeared, containing more BSD code freed from historical proprietary dependencies.

## 12.3 386BSD

William and Lynne Jolitz worked on porting BSD to the Intel 386 architecture.

**386BSD** became a crucial step between Berkeley's work and modern free BSD systems.

## 12.4 The USL vs. BSDi lawsuit

In the early 1990s, Unix System Laboratories, a subsidiary of AT&T, initiated legal proceedings related to the alleged presence of protected UNIX code in BSD.

The dispute created significant uncertainty around the BSD ecosystem.

A settlement occurred in 1994, allowing the **4.4BSD-Lite** lineage to offer a legally clean foundation.

## 12.5 Birth of NetBSD

The **NetBSD** project was founded in **1993**.

NetBSD historically emphasizes:

- portability;
- code quality;
- support for numerous architectures.

NetBSD 0.8 was released in April 1993.

## 12.6 Birth of FreeBSD

**FreeBSD** also emerged in 1993, with strong interest in x86-compatible PC machines, later expanding to servers and network infrastructure.

## 12.7 OpenBSD

**OpenBSD** was born in 1995 from NetBSD.

The project particularly highlights:

- code auditing;
- security;
- cryptography;
- documentation;
- conservative design by default.

---
# 13. 1991: Linus Torvalds begins Linux

## 13.1 Hardware context

In 1991, x86-compatible personal computers became much more accessible.

Linus Torvalds, a student at the University of Helsinki, wanted to better utilize his computer equipped with an Intel 80386 processor.

He used MINIX, a teaching system created by Andrew Tanenbaum, but began developing his own kernel.

## 13.2 The August 25, 1991 announcement

On **August 25, 1991**, Linus Torvalds posted on the `comp.os.minix` newsgroup an announcement of his project for a free system for 386/486-compatible machines.

The project was still experimental at that time.

## 13.3 Linux 0.01

The first public version of the code, Linux 0.01, appeared in September 1991.

At this stage, Linux was far from being a complete system.

## 13.4 Why the name Linux?

Torvalds had considered the name `Freax`.

The FTP directory used to publish the project was named `linux`, a clear contraction around Linus and Unix.

The name stuck.

## 13.5 Monolithic does not mean simple

Linux adopts a **modular monolithic kernel**.

This means many fundamental services operate in kernel space:

- scheduler;
- memory;
- networking;
- file systems;
- drivers.

However, loadable modules can be added dynamically.

This should be distinguished from a microkernel architecture such as Mach.

---
# 14. 1992: Linux becomes free software

The earliest versions of Linux used a proprietary license that prohibited certain forms of commercial redistribution.

In **1992**, Linux adopted the **GNU GPL version 2**.

This decision is decisive.

It enables a much more natural combination with the GNU ecosystem and promotes collaborative contribution.

```text
           outils GNU déjà disponibles
           GCC / Bash / libc / etc.
                     │
                     │
                     ▼
                noyau Linux
                     │
                     ▼
          système de type Unix utilisable
```

The FSF presents this combination as the **GNU/Linux** system.

---
# 15. Linux and GNU: Two Stories That Converge

## 15.1 What Linux Provides

Linux primarily provides the kernel:

```text
matériel
   │
   ▼
Linux
   │
   ├── processus
   ├── mémoire
   ├── pilotes
   ├── réseau
   └── systèmes de fichiers
```

## 15.2 What GNU and Other Projects Provide

A usable system also requires:

```text
shell
compilateur
libc
commandes utilisateur
init
éditeur
serveurs
bibliothèques
interface graphique
applications
```

Many of these components come from GNU, but not all.

A modern distribution might, for example, use:

- systemd instead of a GNU init;
- musl instead of glibc;
- BusyBox instead of GNU Coreutils;
- LLVM/Clang in addition to or instead of GCC for certain uses;
- Wayland, GNOME, KDE, Firefox, OpenSSH, and many independent projects.

## 15.3 Therefore, Not All Linux Systems Are GNU/Linux

Android uses the Linux kernel, but its user space is not a standard GNU system.

Similarly, some embedded systems use Linux with BusyBox and musl.

Thus:

```text
Linux != obligatoirement GNU/Linux
```

---
# 16. 1993-1994: The First Major Distributions

A kernel and a collection of tools are not sufficient for most users.

What is needed is:

- installing the system;
- choosing software;
- managing dependencies;
- applying updates;
- providing a consistent configuration.

This is the role of **distributions**.

## 16.1 SLS

**Softlanding Linux System (SLS)** is one of the first popular distributions at the beginning of the 1990s.

It directly influenced several subsequent projects.

## 16.2 Slackware

**Slackware** appeared in 1993 under the initiative of Patrick Volkerding.

It became one of the oldest distributions still maintained.

## 16.3 Debian

**Debian** was announced by Ian Murdock in 1993.

The project distinguished itself by:

- a community-based organization;
- the Debian Social Contract;
- the Debian Free Software Guidelines;
- the package manager `dpkg` and later APT;
- a large number of architectures and packages.

## 16.4 Red Hat

Red Hat emerged in the first half of the 1990s and played a major role in professionalizing Linux for enterprise use.

The RPM family would later give rise to or influence many systems, including Fedora and Red Hat Enterprise Linux.

## 16.5 SUSE

SUSE also became a major historical player in the European and professional Linux ecosystem.

---
# 17. 1994: Linux 1.0

The **Linux 1.0** version was released in March 1994.

The official kernel.org archive `linux-1.0.tar.*` is dated **March 13, 1994**.

This version marked a symbolic milestone: Linux was no longer just a small experimental project.

The kernel continued to evolve rapidly afterward.

## 17.1 Linux 1.x

The first series consolidated notably:

- x86 architecture;
- file systems;
- networking;
- drivers;
- multitasking;
- hardware support.

## 17.2 Linux 2.0

Linux 2.0 was released in 1996.

It notably introduced significant support for **SMP**, enabling the use of multiple processors.

The 2.x series lasted for a long time.

---
# 18. 1996: Tux and the Project's Identity

The penguin **Tux** became the mascot of Linux in the 1990s.

It helped give the project a strong visual identity very different from the traditional image of commercial UNIX systems.

This community culture played an important role in the project's diffusion: user groups, conferences, HOWTOs, mailing lists, and community distributions gradually structured the ecosystem.

---
# 19. 1998: "Open Source"

## 19.1 The Birth of the Term

In February 1998, following the announcement of Netscape's code being made open, a meeting in Palo Alto sought an expression better suited to presenting the collaborative development model to businesses.

The term **open source**, proposed by Christine Peterson, was adopted.

## 19.2 Creation of the OSI

The **Open Source Initiative (OSI)** was founded in 1998, notably by Eric Raymond and Bruce Perens.

The OSI becomes the guardian of the **Open Source Definition** and the process for approving open source licenses.

## 19.3 Free software and open source are not perfect synonyms

The two movements largely overlap on the software and licenses they consider acceptable, but their discourse is not identical.

The FSF primarily emphasizes **user freedoms**.

The open source movement historically highlights more:

- development methodology;
- collaboration;
- quality;
- efficiency;
- economic and technical advantages.

The term **FOSS** (*Free and Open Source Software*) sometimes encompasses both traditions.

---
# 20. Linux becomes an enterprise system

## 20.1 The scale shift

At the end of the 1990s and the beginning of the 2000s, Linux enters:

- data centers;
- web servers;
- databases;
- scientific computing;
- telecommunications;
- embedded systems.

## 20.2 Major industrial players

Companies such as IBM, Intel, HP, Red Hat, SUSE, and many others invest in the ecosystem.

Corporate participation is not contrary to free software.

A common model emerges:

```text
code libre
   +
contributions communautaires
   +
contributions industrielles
   +
services / support / matériel / cloud
```

## 20.3 The myth "community versus enterprise"

The modern Linux kernel is both:

- community-driven;
- publicly developed;
- strongly supported by companies;
- maintained by a hierarchy of technical leads.

These categories do not exclude each other.

---
# 21. 2005: Git is born from the needs of the Linux kernel

## 21.1 BitKeeper

From 2002 to 2005, kernel development used BitKeeper, a proprietary distributed version control system made available to the project under certain conditions.

When this relationship ended in 2005, the project needed a new tool very quickly.

## 21.2 Creation of Git

Linus Torvalds then began **Git**.

Initial goals were tailored to kernel development:

- speed;
- integrity;
- distributed development;
- numerous parallel branches;
- very large number of changes.

Git would later far exceed the scope of the Linux kernel and become one of the central tools of modern software development.

See: [[git]].

---
# 22. 2007: Linux Foundation

In 2007, the **Open Source Development Labs (OSDL)** merged with the **Free Standards Group** to form the **Linux Foundation**.

The foundation provides, among other things:

- a neutral structure for various projects;
- financial and administrative resources;
- infrastructure;
- events;
- work around standards and the software supply chain.

It should not be confused with:

| Organization | Primary historical role |
|---|---|
| FSF | software freedoms and the GNU project |
| OSI | definition and promotion of open source |
| Linux Foundation | support for Linux and hosting of collaborative ecosystems |
| The Open Group | open standards, POSIX/SUS, and the UNIX® trademark |

---
# 23. Linux conquers embedded systems and mobile phones

## 23.1 Why Linux suits embedded systems

Linux possesses several interesting characteristics:

- available source code;
- portable architecture;
- wide variety of drivers;
- adaptability;
- large community;
- choice of lightweight user spaces.

## 23.2 Android

Android uses a Linux kernel adapted to its needs.

Today, the Android Open Source Project bases its **Android Common Kernels** on upstream Linux LTS kernels to which specific modifications are added.

Android demonstrates a key distinction:

```text
Android
   ├── noyau Linux
   └── espace utilisateur Android
          ≠ environnement GNU/Linux classique
```

Thus, billions of devices use Linux without presenting the user with a traditional GNU/Linux desktop or shell.

---
# 24. Linux in virtualization and cloud

## 24.1 KVM

The support of **KVM** transforms Linux into a hypervisor via hardware virtualization extensions.

Linux can then be both:

- host system;
- hypervisor kernel;
- guest system.

## 24.2 Namespaces and cgroups

**Namespaces** isolate different views of resources:

- PID;
- network;
- mounts;
- users;
- IPC;
- UTS;
- cgroup;
- time.

**Cgroups** allow controlling and measuring resources.

These mechanisms form the foundation of modern Linux containers.

See: [[Les namespaces Linux]] and [[Docker]].

## 24.3 Containers

Docker popularized, starting in 2013, a user-friendly approach to building and distributing container images.

However, Docker did not invent Linux isolation.

It assembles and makes accessible various features already present in the kernel and user space.

## 24.4 Kubernetes

Kubernetes then scales container orchestration to a very large scale.

Linux thus becomes one of the main foundations of modern cloud computing.

---
# 25. How the Linux kernel is developed

## 25.1 A distributed project

The development does not consist of sending all modifications directly to Linus Torvalds.

The project is organized around subsystems and maintainers:

```text
contributeur
    │
    ▼
mainteneur d'un pilote ou composant
    │
    ▼
mainteneur de sous-système
    │
    ▼
arbre d'intégration
    │
    ▼
mainline de Linus Torvalds
```

The actual structure varies by subsystem, but this hierarchy explains the project's ability to absorb a very large volume of changes.

## 25.2 Patches

Historically, kernel contributions have heavily relied on:

- Git;
- mailing lists;
- email-sent patches;
- peer review;
- maintainers' Git trees.

## 25.3 The merge window

After the release of a mainline stable version, a period of approximately two weeks is traditionally used to integrate changes intended for the next version.

Then come the **release candidates**:

```text
v7.x-rc1
v7.x-rc2
v7.x-rc3
...
```

A new mainline version is generally released every **9 to 10 weeks**.

---
# 26. Mainline, stable, and longterm

Kernel.org distinguishes several important categories.

## 26.1 Mainline

The **mainline** branch is maintained by Linus Torvalds.

This is where major new features are integrated.

## 26.2 Stable

After a mainline version is released, important fixes can be backported to a **stable** branch.

Example:

```text
7.2
 ├── 7.2.1
 ├── 7.2.2
 └── ...
```

## 26.3 Longterm / LTS

Some versions are maintained for longer periods.

They are particularly important for:

- enterprise distributions;
- Android;
- embedded systems;
- infrastructures requiring long-term ABI or support stability.

## 26.4 Our distribution's kernel is not necessarily the latest kernel from kernel.org

A stable distribution may use an older LTS version while applying numerous fixes.

Thus:

```text
numéro inférieur
     ≠
moins sécurisé ou inutilisable
```

It is necessary to check the distribution's maintenance policy.

---
# 27. Understanding Linux version numbers

## 27.1 Older series

For a long time, version numbering distinguished between stable and development series based on whether the second number was even or odd.

This convention belongs to the project's ancient history and no longer describes the current model.

## 27.2 Major version changes

Some milestones:

| Version | Year | Note |
|---|---:|---|
| 1.0 | 1994 | first 1.0 version |
| 2.0 | 1996 | significant maturation, including SMP |
| 2.6 | 2003 | series that lasted many years |
| 3.0 | 2011 | change in numbering |
| 4.0 | 2015 | new major number |
| 5.0 | 2019 | new major number |
| 6.0 | 2022 | new major number |
| 7.0 | 2026 | new major number |

> [!warning]
> The transition from 6.x to 7.x does not mean Linux has been completely rewritten. Major version changes also serve to maintain a manageable numbering system.

## 27.3 Current situation as of August 31, 2026

At the time of updating this course:

- `7.2` is the **mainline** branch published on August 16, 2026;
- `7.2.2` is a **stable** version published on August 28, 2026;
- several longterm branches 6.x and 5.x remain maintained.

We always check the current state with:

```text
https://kernel.org/
```

---
# 28. Distributions: An Ecosystem, Not a Single Platform

## 28.1 A Distribution Chooses and Integrates

A distribution decides on, among other things:

- kernel version;
- initialization system;
- libc;
- package manager;
- library versions;
- security policy;
- desktop environment;
- release schedule;
- support duration.

## 28.2 Major Families

We can schematically represent some major families:

```text
Debian
 ├── Ubuntu
 │    ├── Linux Mint (selon édition)
 │    └── nombreuses dérivées
 └── autres dérivées

Red Hat / Fedora
 ├── Fedora
 ├── RHEL
 └── dérivées compatibles

SUSE
 ├── openSUSE
 └── SUSE Linux Enterprise

Arch Linux
 └── nombreuses dérivées

Gentoo
Slackware
NixOS
Alpine Linux
...
```

This representation is deliberately simplified.

See: [[Les distributions Linux]].

---
# 29. Linux, Desktop, and Servers

## 29.1 Servers

Linux has become extremely prevalent on servers thanks to:

- stability;
- automation;
- networking;
- development tools;
- virtualization;
- containers;
- source code availability;
- diversity of distributions.

## 29.2 Desktop

On workstations, several environments are developing:

- GNOME;
- KDE Plasma;
- Xfce;
- Cinnamon;
- LXQt;
- other window managers and shells.

## 29.3 GNOME and KDE

KDE emerged in the 1990s with Qt.

At the time, Qt's license raised concerns within part of the free software community.

The **GNOME** project was launched in 1997 to create a fully free desktop environment around GTK.

Qt later adopted appropriate free licenses, and both KDE and GNOME became two enduring pillars of the Linux desktop.

---
# 30. X11, Wayland, and the Evolution of Display

Graphical display under Unix-like systems has long relied primarily on the **X Window System**, particularly X11.

Over time, architectural limitations and modern needs led to the development of **Wayland**.

Today, many Linux desktops use Wayland as the primary display protocol while often maintaining X11 compatibility via XWayland.

This evolution illustrates a general characteristic of Linux:

```text
compatibilité historique
        +
évolution progressive des briques
```

---
# 31. systemd and the Evolution of the User Space

Linux is not limited to the kernel.

The user space changes profoundly over time.

For example, many distributions adopt **systemd** to:

- start services;
- manage dependencies;
- log;
- manage certain network and system functions;
- supervise units.

See: [[Initialisation système et des services]].

The history of Linux is therefore also that of an ecosystem gradually replacing certain components while retaining others.

---
# 32. Linux and Hardware Architectures

Linux began on x86 but quickly became portable.

It runs or has run on many architectures:

- x86;
- x86-64;
- ARM;
- AArch64;
- RISC-V;
- PowerPC;
- s390x;
- MIPS depending on generations;
- SPARC depending on generations;
- other historical architectures.

This portability is a distant consequence of the idea that had already made UNIX powerful: separating the system from machine-specific details as much as possible.

---
# 33. Linux in Supercomputers

Linux has become the dominant platform for high-performance computing.

The reasons are multiple:

- modifiable code;
- possible hardware optimization;
- high-performance networking;
- specialized schedulers;
- compatibility with scientific tools;
- complete system control.

This usage reminds us that Linux can be equally suited for:

```text
un noyau de routeur embarqué
un système Android
un serveur cloud
un poste de développeur
un supercalculateur
```

The same technological family covers extremely different scales.

---
# 34. eBPF: The Kernel Becomes Programmable in a Controlled Way

One of the major evolutions of modern Linux is **eBPF**.

eBPF allows verified programs to be loaded into the kernel for various purposes:

- observation;
- tracing;
- networking;
- security;
- performance.

Modern tools leverage this infrastructure to observe the system with a granularity that would have previously required more intrusive kernel modifications.

This evolution shows that the history of Linux is not finished: its architecture continues to change while preserving significant compatibility.

---
# 35. Rust in the Linux Kernel

## 35.1 Why Introduce a New Language?

The Linux kernel has historically been written predominantly in C, with assembly for certain parts.

Memory safety, however, has become an increasingly important topic, particularly for drivers.

## 35.2 Linux 6.1

Initial **Rust** support is integrated into the mainline kernel with Linux **6.1**.

It aims to gradually allow writing certain components in a language offering greater memory safety guarantees.

## 35.3 What This Does Not Mean

Rust does not suddenly replace C.

It represents a progressive evolution:

```text
énorme base historique en C
          +
infrastructure Rust
          +
nouveaux composants ciblés
```

The Linux kernel of 2026 will therefore remain deeply tied to the C language, but its history continues to integrate new approaches.

---
# 36. The Relationship Between Linux and BSD Today

Linux and BSD are distinct systems.

They do, however, share:

- many Unix ideas;
- common standards;
- some user-space software;
- concept exchanges and sometimes code sharing under respective licenses.

## 36.1 Organizational Differences

In a BSD project, the **base system** is generally developed as a coherent whole including the kernel and fundamental tools.

In the Linux ecosystem, the kernel is an independent project, and distributions assemble numerous separate projects.

Schematically:

```text
FreeBSD
  └── base system cohérent
        ├── noyau
        └── outils système

GNU/Linux
  ├── noyau Linux
  ├── GNU
  ├── systemd ou autre init
  ├── OpenSSH
  ├── environnement graphique
  └── intégration par la distribution
```

This organizational difference is very important for understanding both worlds.

---
# 37. macOS, Darwin, and the BSD Legacy

macOS is not a Linux distribution.

Apple uses **Darwin**, whose architecture combines, among other things:

- XNU;
- Mach;
- BSD-derived components;
- Apple-specific technologies.

This explains why many commands and interfaces appear familiar to a Linux or BSD administrator without macOS using the Linux kernel.

It is therefore incorrect to write:

```text
macOS = Linux
```

It is more accurate to place it within the broader family of Unix-like systems, with a different technical lineage.

---
# 38. Solaris and Other Commercial UNIX Systems

## 38.1 SunOS and Solaris

Sun Microsystems, founded in 1982, developed SunOS and then Solaris.

Solaris became one of the most influential commercial UNIX systems, particularly in servers and workstations.

## 38.2 Innovations

The Solaris ecosystem popularized or developed important technologies such as:

- ZFS;
- DTrace;
- zones;
- SMF.

These ideas influenced the wider industry, including the Linux ecosystem.

## 38.3 OpenSolaris and illumos

Sun launched OpenSolaris in the mid-2000s.

After Sun was acquired by Oracle, the open-source ecosystem continued, notably around **illumos** and its derivative distributions.

---
# 39. Plan 9: The Experimental Heir of Bell Labs

In the late 1980s, researchers from Bell Labs, including Rob Pike and Ken Thompson, began **Plan 9**.

Plan 9 did not become the universal commercial successor to UNIX, but pushed several ideas further:

- resources represented via namespace spaces;
- strong network orientation;
- 9P protocol;
- distributed environment.

Some ideas from Plan 9 still influence modern systems.

For example, Linux includes a 9P file system client, used in certain virtualized environments or host-guest sharing scenarios.

---
# 40. A Synthetic Timeline

| Date | Event |
|---:|---|
| 1965 | Bell Labs joins the Multics project with MIT and GE |
| 1969 | Bell Labs leaves Multics; Ken Thompson begins the system that will become UNIX |
| 1970 | port to PDP-11 |
| 1972 | development of the C language by Dennis Ritchie |
| 1973 | UNIX is largely rewritten in C |
| 1977 | first Berkeley Software Distribution |
| 1983 | 4.2BSD and major distribution of TCP/IP; announcement of the GNU project |
| 1984 | official start of the GNU development |
| 1985 | creation of the Free Software Foundation |
| 1989 | GPLv1; BSD Networking Release 1 |
| 1991 | GPLv2; announcement and first versions of the Linux kernel; BSD Net/2 |
| 1992 | Linux switches to GPLv2; 386BSD; start of the USL/BSDi lawsuit |
| 1993 | NetBSD, FreeBSD, Slackware, and Debian appear |
| 1994 | Linux 1.0; 4.4BSD-Lite after cleanup of the BSD lineage |
| 1995 | birth of OpenBSD |
| 1996 | Linux 2.0 |
| 1997 | launch of GNOME |
| 1998 | term "open source" and creation of the OSI |
| 2005 | Git is created to meet the needs of Linux development |
| 2007 | creation of the Linux Foundation; GPLv3 |
| 2008 | first commercial version of Android, based on Linux |
| 2011 | Linux 3.0 |
| 2013 | Docker popularizes Linux containers |
| 2015 | Linux 4.0 |
| 2019 | Linux 5.0 |
| 2022 | Linux 6.0 followed by initial Rust support in 6.1 |
| 2026 | Linux 7.0 then 7.2; stable branch 7.2.2 as of August 31 |

> [!note]
> A simplified timeline necessarily simplifies history. Several projects began before their official first publication, and many lineages evolved in parallel.

---
# 41. Correcting Common Misconceptions

## 41.1 "Linux was created in 1994"

False.

Linux began in **1991**.

1994 corresponds to the release of **Linux 1.0**.

## 41.2 "Linux is a copy of UNIX code"

False.

Linux adopts **Unix-like concepts and interfaces**, but its kernel was developed separately.

## 41.3 "GNU is a Linux distribution"

False.

GNU is a project for an operating system and a large collection of software.

## 41.4 "Linux is a complete operating system"

This depends on the meaning of the word `Linux`.

Technically, Linux refers to the kernel.

In common language, "Linux" can refer to a full distribution.

## 41.5 "NetBSD appeared in 1989"

False.

1989 corresponds notably to BSD Networking Release 1.

NetBSD was founded in **1993**.

## 41.6 "NetBSD uses the Mach kernel"

False.

NetBSD has its own BSD kernel.

Mach is associated with other lineages, notably GNU Hurd and the history of Darwin/XNU.

## 41.7 "AT&T distributed UNIX as open source"

Anachronistic and misleading.

AT&T distributed the source code of UNIX in various contractual contexts, but this does not automatically correspond to an open source license as defined from 1998 onward.

## 41.8 "Open source means public domain"

False.

An open source software remains protected by copyright and is distributed under a license granting certain rights.

## 41.9 "GPL means free of charge"

False.

The GPL allows the sale of the software. It primarily imposes obligations regarding freedoms and redistribution of the code in situations covered by the license.

## 41.10 "Android is a classic GNU/Linux distribution"

False.

Android uses Linux but has its own user space and its own application stack.

---
# 42. Why Linux Succeeded

There is no single cause.

## 42.1 A Favorable Historical Moment

In the early 1990s:

- x86 PCs became widespread;
- Internet facilitated collaboration;
- GNU already provided many tools;
- Commercial UNIX systems remained expensive or fragmented;
- BSD experienced a period of legal uncertainty.

Linux arrived in a particularly favorable context.

## 42.2 An Appropriate License for Collaboration

The GPLv2 provides a framework that encourages sharing improvements when redistributing under its obligations.

## 42.3 Internet

Distributed development becomes scalable at large scale thanks to:

- Usenet;
- FTP;
- email;
- mailing lists;
- then Git and forges.

## 42.4 A pragmatic architecture

Linux quickly accepts many drivers, file systems, and architectures.

The project largely favors incremental development and the integration of concrete contributions.

## 42.5 Distributions

Distributions transform a kernel and software into installable and maintainable systems.

## 42.6 Industrial support

Enterprises contribute:

- developers;
- hardware;
- testing;
- funding;
- certification;
- support;
- production adoption.

## 42.7 Adaptability

Linux successively adapts to:

- servers;
- clusters;
- embedded;
- smartphones;
- virtualization;
- cloud;
- containers;
- new architectures;
- modern security requirements.

---
# 43. Observing history on a current Linux machine

We can connect this course to our own system.

## 43.1 Kernel version

```bash
uname -r
```

Example:

```text
6.8.0-xx-generic
```

or a more recent version depending on the distribution.

## 43.2 Full information

```bash
uname -a
```

## 43.3 Distribution

```bash
cat /etc/os-release
```

We can retrieve:

- name;
- version;
- identifier;
- possible family.

## 43.4 Compiler used for the kernel

Based on the exposed information:

```bash
cat /proc/version
```

See: [[proc]].

## 43.5 Architecture

```bash
uname -m
```

Examples:

```text
x86_64
aarch64
riscv64
```

## 43.6 PID 1

```bash
ps -p 1 -o pid,comm,args
```

This allows observing which initialization system is used.

## 43.7 libc

On systems that use glibc, run the following command.

```bash
ldd --version
```

A distribution like Alpine may instead use musl.

Thus, we see that a "Linux" system is indeed the assembly of many components.

---
# 44. Lab 1 — Identify the different layers of our system

## Objective

Distinguish kernel, distribution, and user space.

## Step 1 — Kernel

```bash
uname -srmo
```

Note:

- kernel name;
- version;
- architecture.

## Step 2 — Distribution

```bash
cat /etc/os-release
```

## Step 3 — Shell

```bash
printf '%s\n' "$SHELL"
```

Then:

```bash
bash --version | head -1
```

if Bash is used.

## Step 4 — libc

```bash
ldd --version 2>&1 | head
```

## Step 5 — Init

```bash
ps -p 1 -o comm=
```

## Step 6 — Conclusion

Build a diagram of this type:

```text
Ubuntu 26.04
   │
   ├── Linux <version>
   ├── glibc <version>
   ├── systemd <version>
   ├── Bash <version>
   └── paquets Debian/Ubuntu
```

We must no longer write "Ubuntu is the kernel" or "systemd is Linux".

---
# 45. Lab 2 — Compare Linux and a BSD system

We can perform this exercise with a FreeBSD or NetBSD virtual machine.

## 45.1 On GNU/Linux

```bash
uname -a
cat /etc/os-release
ps -p 1 -o comm=
```

## 45.2 On FreeBSD

```sh
uname -a
freebsd-version
ps -p 1
```

## 45.3 Questions

Compare:

- kernel;
- commands;
- initialization system;
- directory structure;
- package management;
- configuration location;
- documentation;
- base system license.

## 45.4 What we should observe

Both systems are Unix-like and share many habits, but their development and integration differ.

---
# 46. Lab 3 — Read the kernel history with Git

> [!warning]
> The full kernel repository is large. For a limited machine, use a partial clone or directly consult the kernel.org Web interface.

## 46.1 Partial clone

```bash
git clone --filter=blob:none --no-checkout \
  https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

Then:

```bash
cd linux
git log --oneline --decorate -n 20
```

## 46.2 Tags

```bash
git tag --list 'v7.*' | tail
```

## 46.3 Display a version

```bash
git show --no-patch v7.2
```

## 46.4 Understanding the limitation

The modern official Git history of the kernel does not necessarily contain all the original 1991 history in the form of a native Git history, since Git itself only exists since 2005.

This observation directly connects two chapters of history:

```text
Linux 1991
   │
   ├── patches / archives / outils antérieurs
   │
   └── Git créé en 2005
            │
            ▼
     historique moderne distribué
```

---
# 47. Lab 4 — Verify supported versions rather than memorize a number

The version history continues after this course is written.

Therefore, we should not learn "the latest version is 7.2.2" as a permanent truth.

## 47.1 Official source

Consult:

```text
https://kernel.org/
```

Identify:

- mainline;
- stable;
- longterm;
- linux-next.

## 47.2 On Ubuntu or Debian

```bash
apt-cache policy linux-image-generic 2>/dev/null || true
```

## 47.3 Question

Why can our distribution use a 6.x kernel while kernel.org shows a 7.x branch?

Expected answer: The distribution chooses a branch, applies patches, performs its own testing, and provides a different support policy than the mainline branch.

---
# 48. Lab 5 — Tracing a Modern Feature

Choose a feature:

- namespaces;
- cgroups;
- KVM;
- eBPF;
- WireGuard;
- Rust;
- io_uring;
- Btrfs;
- RISC-V.

For this feature, research:

1. the first kernel version that introduces it;
2. the versions where it becomes truly usable;
3. the required user tools;
4. a distribution that enables it;
5. its current usage.

The goal is to understand that a feature doesn't always emerge in a single version.

It can evolve according to:

```text
prototype
   ↓
intégration initiale
   ↓
API instable
   ↓
améliorations
   ↓
adoption par les distributions
   ↓
usage industriel massif
```

---
# 49. Critical Historical Reading

The history of computing contains many simplified narratives.

## 49.1 Verify Dates

A date can refer to:

- the start of a project;
- the first announcement;
- the first public code;
- the first stable version;
- the first commercial release.

Saying "Linux dates from 1994" could therefore stem from confusing the project's birth with Linux 1.0.

## 49.2 Verify Lineages

Two systems can share interfaces without sharing the same source code.

Example: Linux replicates many Unix interfaces without being derived from the historical Unix kernel.

## 49.3 Avoid Legal Anachronisms

The fact that source code was available in 1975 doesn't mean it was "open source" under a formal definition established in 1998.

## 49.4 Distinguish Influence from Copying

A technology can:

- inspire another;
- provide an API;
- be reimplemented;
- be ported;
- be copied under license.

These situations are very different.

---
# 50. What to Remember

## 50.1 Intellectual Lineage

```text
Multics
   │
   ▼
UNIX ───────────────┐
   │                │
   │                ▼
   │               BSD
   │                │
   │                ├── NetBSD
   │                ├── FreeBSD
   │                ├── OpenBSD
   │                └── influence Darwin/macOS
   │
   ├── standardisation POSIX / UNIX®
   │
   └─────────────┐
                 ▼
          idée d'un Unix libre
                 │
                 ▼
                GNU
                 │
                 ├── GCC
                 ├── Bash
                 ├── glibc
                 └── nombreux outils
                         │
                         │
Linux 1991 ──────────────┘
      │
      ▼
distributions GNU/Linux
      │
      ├── serveurs
      ├── desktop
      ├── cloud
      ├── HPC
      └── embarqué

Linux ───────────────────► Android et autres espaces utilisateur non-GNU
```

## 50.2 The Five Essential Ideas

1. **UNIX was born at Bell Labs in 1969** and became portable thanks to the C language in the early 1970s.
2. **BSD** extended and transformed UNIX in the academic world, particularly around networking.
3. **GNU**, launched in 1983, built the components of a free Unix system and formalized free software with the FSF and the GPL.
4. **Linux**, started in 1991 and released under GPLv2 in 1992, provided the missing kernel for many users of GNU tools.
5. Current success relies on a **ecosystem**, not a single project: kernel, GNU, distributions, BSD, standards, companies, communities, cloud, Android, and thousands of independent projects.

---
# 51. Sources and References

## UNIX and Bell Labs

- Nokia Bell Labs, historical archive, **The Creation of the UNIX Operating System**: <https://www.nokia.com/bell-labs/unix-history/index.html>
- Computer History Museum, 1969 timeline: <https://www.computerhistory.org/timeline/1969/>

## GNU, FSF, and GPL

- GNU Project, **Initial Announcement of the GNU Project**: <https://www.gnu.org/gnu/initial-announcement.fr.html>
- GNU Project, **Introduction to the GNU System**: <https://www.gnu.org/gnu/gnu-history.fr.html>
- GNU GPL v1: <https://www.gnu.org/licenses/old-licenses/gpl-1.0.html>
- GNU GPL v2: <https://www.gnu.org/licenses/old-licenses/gpl-2.0.html>
- GNU GPL v3: <https://www.gnu.org/licenses/gpl-3.0.html>

## BSD

- NetBSD, **The History of the NetBSD Project**: <https://www.netbsd.org/about/history.html>
- NetBSD, historical BSD documentation: <https://www.netbsd.org/docs/bsd/>
- FreeBSD, project documentation: <https://www.freebsd.org/docs/>

## Linux

- Linux Kernel Archives: <https://kernel.org/>
- kernel.org, current versions: <https://www.kernel.org/releases.html>
- Linux 1.0 archive: <https://www.kernel.org/pub/linux/kernel/v1.0/>
- Official kernel documentation: <https://docs.kernel.org/>
- Kernel Rust documentation: <https://docs.kernel.org/rust/>

## Git

- Git SCM, **A Short History of Git** : <https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git>

## Open source

- Open Source Initiative, **History of the Open Source Initiative** : <https://opensource.org/about/history-of-the-open-source-initiative>
- Open Source Definition : <https://opensource.org/osd>

## UNIX, POSIX and standards

- The Open Group, UNIX certification program : <https://www.opengroup.org/certifications/unix>
- The Open Group, UNIX Standard : <https://www.opengroup.org/membership/forums/platform/unix>
- POSIX / Base Specifications Issue 8 : <https://pubs.opengroup.org/onlinepubs/9799919799/>

## Linux Foundation

- Linux Foundation, history and operation : <https://www.linuxfoundation.org/>

## Android

- Android Open Source Project, **Kernel overview** : <https://source.android.com/docs/core/architecture/kernel>

---
# 52. Further reading

After this course, we can deepen our understanding in the following order:

1. [[GNULinux]] — architecture and usage of a GNU/Linux system;
2. [[Les distributions Linux]] — differences between distribution families;
3. [[Initialisation système et des services]] — init, systemd, and boot cycle;
4. [[proc]] — interface between user space and kernel information;
5. [[Les namespaces Linux]] — modern isolation;
6. [[Docker]] — containers;
7. [[git]] — tool born from the needs of Linux kernel development;
8. [[Sécurité avancée sous Linux]] — contemporary security mechanisms.
