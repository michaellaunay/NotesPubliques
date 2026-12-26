---
schema_version: 1
uid: 01M02JG1VE8MWVEY7CA101QSZF
titre: National Emergency Library
aliases:
- Hachette v. Internet Archive
- Prêt numérique contrôlé
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- droit-d-auteur
- bibliotheques
- internet-archive
- pret-numerique
resume: 'Note on the Internet Archive''s National Emergency Library (2020) and its subsequent developments: principle of controlled digital lending, actual lending mechanism and locks, complete timeline of the Hachette v. Internet Archive lawsuit up to the removal of 500,000 titles (2024), impact in Europe and France (PNB), comparison with licensed lending, and lessons for AI datasets.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-03-29
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VEB0H5X199SABRMKM1
empreinte_source: f5f6bd8f4fc8d9fd7840159e8579c4c8
---
# National Emergency Library

> [!abstract] Objective
> Understand what the National Emergency Library of Internet Archive was in the spring of 2020, on what legal theory—controlled digital lending—it was based, how the lending actually worked, and what the *Hachette v. Internet Archive* case decided up to its conclusion in December 2024; then place these American decisions in the context of European law and French library digital lending.

> [!info] Status of the document
> Completed and corrected on August 29, 2026. The 2023 version, derived from an exchange with ChatGPT, stopped at the first-instance decision and contained several factual errors—about the origin of the files (Internet Archive itself digitizes the books, which is at the heart of the dispute) and about the absence of a lending lock. The dates and figures below come from published decisions and statements from the parties.

See also: [[Droits d'auteur]], [[LibGen]], [[Taille des bibliothèques]].

# 1. The Facts

Internet Archive, a non-profit organization based in San Francisco, has been digitizing printed books—its own and those of partner libraries—since the early 2000s and lending them in digital form through its **Open Library**. The principle, dubbed **controlled digital lending** (*controlled digital lending*, CDL), stipulates that a digital copy circulates only at a rate of one loan per physical copy owned ("*owned-to-loaned ratio*"), with the physical copy removed from circulation.

On **March 24, 2020**, during the lockdown, Internet Archive suspended this rule: the **National Emergency Library** removed waiting lists and allowed unlimited simultaneous loans of the same title for approximately 1.4 million books. Faced with protests from authors and publishers, the program was closed on **June 16, 2020**, two weeks before the scheduled date. On **June 1, 2020**, Hachette, HarperCollins, Penguin Random House, and Wiley had sued Internet Archive in the U.S. District Court for the Southern District of New York.

# 2. How Lending Actually Worked

- The user creates an account, borrows up to **ten books** at a time, for **fourteen days** (or one hour renewable for browser reading).
- The book is read in Internet Archive’s Web reader or downloaded as a file protected by a **digital lock** (Adobe DRM) that expires at the end of the loan: contrary to what the 2023 document claimed, a return mechanism did exist, automatically.
- The files are **digitizations** performed by Internet Archive from physical copies; they are not publisher digital books. No personal watermark was applied.
- No lock is foolproof: screen captures or DRM circumvention remain possible, as with any lending service, without available data on leaks.

Under normal conditions (outside NEL), loans of a title are capped at the number of physical copies owned, with a waiting list.

# 3. Chronology of the *Hachette v. Internet Archive* Case

| Date | Event |
|---|---|
| June 1, 2020 | Assignment by the four publishers, on a sample of 127 books; the documents mention 3.6 million potentially copyrighted works in the collection |
| March 24, 2023 | Judge Koeltl's ruling: controlled digital lending is not a fair use (*fair use*) — non-transformative use, direct competition with the market for licensed e-books |
| August 2023 | Settlement ruling: permanent injunction on titles available in digital format from the suing publishers, undisclosed compensation amount |
| September 4, 2024 | Second Circuit Court of Appeals **confirms** in full, in a 64-page ruling that dismisses the theory of controlled digital lending |
| September 21, 2024 | Internet Archive announces having removed from lending **more than 500,000 books** and plans to remove more |
| December 3–4, 2024 | Internet Archive decides not to appeal to the Supreme Court; the case is closed |

The decision does not condemn digitization for preservation purposes, but the lending of full copies of copyrighted works without a license. It was immediately cited by publishers and authors in 2025 lawsuits concerning AI training datasets (see [[LibGen]]).

# 4. And in Europe?

The U.S. *fair use* doctrine has no equivalent in Europe, where exceptions are strictly enumerated. In 2016 (*Vereniging Openbare Bibliotheken*), the Court of Justice of the European Union ruled that a public library's lending of a digital book may fall under the public lending exception, provided it replicates the paper model: **one copy, one borrower at a time**, lawfully acquired copy, expiration at the end of the loan. Controlled digital lending "à la française" is therefore feasible, but only for files obtained legally, not for digitized paper copies.

In practice, French libraries lend digital books through **PNB** (Prêt Numérique en Bibliothèque), an industry-wide initiative led by Dilicom: each library purchases licenses per title (number of simultaneous loans, total number of loans, duration), and readers borrow with locks (LCP or Adobe). The offer depends on the conditions set by each publisher, often more restrictive and costly than for print — which explains the appeal, and the risk, of the Internet Archive model.

# 5. Licensed Lending: OverDrive, PNB, Kobo

| Service | Model | Lock |
|---|---|---|
| **OverDrive / Libby** (Anglophone world, some French libraries) | Licenses negotiated with publishers, limited simultaneous copies, waiting lists | DRM with automatic expiration |
| **PNB** (France) | Title-based licenses purchased by the library, simultaneous and total loans capped | LCP (Readium) or Adobe |
| **Kobo, Amazon, Apple** | Sale or subscription of individual digital books; this is not lending | Proprietary DRM; access depends on account |

No digital library has access to "all books": the offer is what publishers agree to license, title by title. To check if your library offers PNB, consult its website or the departmental media library portal.

# 6. Have books migrated to pirate sites?

The question raised in 2023 remains unanswered: no public study links Internet Archive's digitizations to Library Genesis collections, whose files mostly originate from other sources (publisher digital books without their lock). What is established, however, is that datasets from LibGen have been used to train language models, shifting the debate from reading to training ([[LibGen]], Chapter 1).

# 7. What to Remember

- Controlled digital lending was a **legal theory**, not a recognized exception; in the United States, it was rejected in 2023 and 2024.
- The NEL did not create the dispute; it accelerated it by removing the only limitation that made the model defensible.
- In Europe, controlled digital lending in libraries exists, but under license and one copy at a time.
- The same questions—origin of files, full copying, market impact—structure the 2025–2026 lawsuits concerning artificial intelligence.

# 8. Sources

- Second Circuit Court ruling, *Hachette Book Group v. Internet Archive*, September 4, 2024: <https://law.justia.com/cases/federal/appellate-courts/ca2/23-1260/23-1260-2024-09-04.html>
- Internet Archive, "Lending of Digitized Books" (September 21, 2024): <https://blog.archive.org/2024/09/21/lending-of-digitized-books/>
- Association of American Publishers, final case statement (December 4, 2024): <https://publishers.org/news/aap-celebrates-final-victory-in-infringement-case-against-internet-archive/>
- Communia, "Internet Archive loses appeal – what does it mean?" (European scope, 2024): <https://communia-association.org/2024/09/25/internet-archive-loses-appeal-what-does-it-mean/>
- Court of Justice of the European Union, case C-174/15, *Vereniging Openbare Bibliotheken*, November 10, 2016
- Statement on controlled digital lending (2018): <https://controlleddigitallending.org/>
- Next INpact, "Internet Archive loses case against Hachette and company" (March 2023): <https://www.nextinpact.com/article/71336/internet-archive-perd-son-proces-contre-hachette-et-compagnie>
- PNB, Controlled Digital Lending in Libraries: <https://www.dilicom.net/pnb/>
