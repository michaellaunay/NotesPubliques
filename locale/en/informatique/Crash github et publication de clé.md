---
schema_version: 1
uid: 01M02JG1VB03HK2Y45V1JQ2H3S
titre: GitHub Crash and Key Publication
type: reflexion
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- securite
- administration-systeme
- retour-experience
- git
resume: Experience report on a failed server migration that led to the accidental publication of a key on GitHub.
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-08
date_modification: 2023-06-12
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VBDN3Q0MK1WJNNPQZR
empreinte_source: 8d3118d3443475e6d4978665bb6a971f
---
Two weeks ago, I wanted to migrate my Ubuntu 20.04 server to 22.04. My server is self-hosted, with only my email server hosted at Online. Unfortunately, I experienced a crash. It's rare, but it happens, and often at the worst possible moment. Well, the reboot proved impossible. No problem, I followed my usual procedure (always write down what you're going to do before doing it and plan for the worst). I booted from a live USB, backed up the disk mid-migration, and decided to restore the backup made just before the migration.

But here's the thing: it was an incremental backup containing only data, not the software. Not a big deal, I thought. I had updated the server just before migrating on Friday afternoon. So I just needed to reinstall the server, update it, download the packages, copy the data, and that was it. The server was back online by Monday. Except that everything worked perfectly for the distribution packages and my intranet and extranet Plone CMSs, but not for the GitLab I host, which contains numerous historical, even archaeological, projects from my company.

After spending about ten hours trying everything, I realized, as if by coincidence, that all GitLab backups were failing. So I decided to install a VM, restore my latest disk dump, adapt the fstab and grub to the VM, and then clone the 64 historical projects from my company.

Since I use Git for all documents, it's much faster for me to rebuild a GitLab from clones than to struggle with GitLab, which has the unfortunate habit of not allowing the import of old versions and leaving no choice but to go fetch old versions of GitLab, compile them, perform the migration, then move to a newer version, and so on until catching up to the current version.

As my company has developed 64 projects over 18 years, I wrote a small [script](https://github.com/michaellaunay/tools/blob/main/src/export_all_gitlab.py) that uses the GitLab API to export these projects. But I couldn't get all the projects; I consistently only got 19. I dug into the API, but to no avail. I thought about a page-based optimization, but couldn't find where or how to reconfigure GitLab. Since the projects have internal IDs that are integers and the most recent project has an ID of 235, I decided to go brute force and iterate from 1 to 400. And thus I was able to clone the old projects worthy of an Indiana Jones and recover the lost commit.

In short, this incident cost me 35 hours of work, including documentation and script time. Such incidents are very educational, so it's important to take the opportunity to update one's knowledge, procedures, and documentation. And as with incident recovery, until you've fully reinstalled "from scratch," you don't know if you can fully recover at 100%.

P.S. I'm used to having three backups on different media and keeping them as long as my disks aren't full. In this last case, I prefer to buy a new disk. It turned out that when cloning the 64 projects, four of them had been inconsistent since 2020, the year I suffered an intrusion and had to struggle with GitLab to restore my projects, showing that some things don't evolve. Fortunately, I have archives dating back before this incident and will use the same method to recover them.

P.P.S. My script is based on GitLab's V4 API. For my tests on GitLab.com, I created a temporary token that I published with my source code on my GitHub (yes, I use both platforms). It only took 30 seconds for me to receive an email offering a complete report: [https://dashboard.gitguardian.com/core-alerting/incident-resolution/42eb90ae-fcb9-4836-8f19-9ab8759c9220/](https://dashboard.gitguardian.com/core-alerting/incident-resolution/42eb90ae-fcb9-4836-8f19-9ab8759c9220/). I also noticed that GitLab's V4 API is not available in the Community Edition. I didn't dig deeper, but the script will need to be updated.