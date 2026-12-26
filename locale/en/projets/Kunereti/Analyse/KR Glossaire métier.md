---
statut: a-relire
para: projet
domaines:
- recherche
auteurs:
- Michaël Launay
confidentialite: publique
publication:
- notes-publiques
rag: true
titre: KR Business Glossary
type: document
themes:
- genie-logiciel
- glossaire
- democratie
- decentralisation
- kuneagi
resume: 'Business glossary of Kunereti: community, member, contribution, idea, proposal, amendment, vote, ballot, mention, token, opinion, agent, and other terms of the domain.'
schema_version: 1
uid: 01M7AK890XBM7G3AYFNDMCT1FV
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7AK890X92K64Q31SK54M489
empreinte_source: 59baf424322e3f3b7c5d4622fb7e034e
---
- **Kunereti**: A distributed, serverless deliberation and participatory innovation tool. It builds on the rules of Nova-Ideo and KuneAgi, and relies on signed file repositories. The project was initially called "KuneAgi V2."

- **KuneAgi, Nova-Ideo**: The server software from which Kunereti borrows its concepts. Nova-Ideo dates back to 2014; KuneAgi is the variant developed by the Cosmopolitical cooperative. Both remain operational.

- **Community**: The collective of members deliberating under a shared charter. Technically, a community repository and its QR code.

- **Charter**: The encrypted text and rules of the community: group sizes, number of groups per member, token counts, durations, quorums, and voting methods. It is modified through a vote.

- **Member**: An individual admitted to the community after peer verification. Known by a pseudonym and public keys, never by their civil identity.

- **Member profile**: The file representing a member in the community repository: their pseudonym, public keys, admission status, and roles. It contains no identity data.

- **Candidate**: An individual who has submitted a candidacy application but has not yet been admitted. They can read but not write.

- **Citizenship**: The admission process inherited from KuneAgi: randomly selected members verify that a candidate is a real person and does not already have an account.

- **Attestation**: The signed opinion a verifying member deposits after verifying a candidate or a member who has lost their keys. Admission decisions are based on aggregated attestations; the repository retains no other verification data.

- **Pseudonym**: The public name of a member. No identity data is written in repositories.

- **Keys**: Each member holds two key pairs, one for signing and one for receiving encrypted messages. The private key never leaves the device. Losing keys requires re-admission by peers.

- **Recovery phrase**: A sequence of words the application prompts the member to note when generating their keys, allowing them to recover them on another device. Anyone who loses both their device and their recovery phrase must be re-admitted by their peers.

- **Signature**: A verifiable proof that a file was written by the holder of a key and has not been altered since. Publishing, voting, and supporting always involves signing.

- **Repository**: A folder of files with its full history, managed by Git, which each member copies entirely. There is a community repository, an ideas repository, and a repository per working group.

- **Notice**: The file presenting a repository and its rules. The notice of a community repository contains the charter and lists the ideas repository; the notice of a working group repository contains the title and summary of the proposal, the list of its sections, the duration, and the current iteration mode. It is signed.

- **Forge**: A service hosting Git repositories. The community uses at least two; none is indispensable.

- **Personal fork**: A copy of a repository owned solely by a member. This is where drafts live. It is also the means to duplicate a proposal or leave a group.

- **Synchronization**: The exchange of updates between a member’s device and a shared repository. Nothing arrives or leaves outside of it.

- **Frontmatter**: The block of properties placed at the beginning of each file. It specifies the content type, its identifier, status, links, and signature.

- **Contribution**: What a member has to say: a comment, need, critique, or question. Personal, signed, and fixed at publication.

- **Question**: A contribution that invites responses, optionally with proposed choices.

- **Idea (idea card)**: A card written by the curator agent based on all contributions that say the same thing. It cites its sources verbatim. It belongs to no one and has no decision-making power.

- **Mature idea**: An idea supported by enough contributions from different authors to justify opening a working group.

- **Call for ideas**: An invitation to contribute on a specific issue, with a target audience and deadline. The *challenge* of Nova-Ideo.

- **Proposal**: The text co-written by a working group based on one or more ideas, divided into sections.

- **Section**: A portion of a proposal's text, in its own file. An amendment targets one or more sections.

- **Working group**: The participants who co-write a proposal: up to twelve by default. A group, a proposal, a repository.

- **Participant**: A member registered in a working group. A member can participate in up to five groups by default.

- **Waiting list**: Members waiting for a spot in a full group.

- **Iteration (cycle)**: A limited-time working period, after which the group votes. Its duration and mode are chosen by the participants.

- **Wiki mode**: A co-writing mode where each saved change produces a new version, without validation.

- **Validation mode**: A sequential co-writing mode: each change must be accepted, rejected, or corrected by another participant.

- **Amendment mode**: A parallel co-writing mode: each participant modifies independently, then changes are put to vote.

- **Amendment**: One or more correlated changes, grouped under a single intention and justified by their author.

- **Fingerprint**: A short sequence of characters calculated from a text, which changes whenever the text changes. It identifies the exact version being voted on.

- **Vote**: The definition of a vote: the question, candidates, fixed list of voters, dates, quorum, method.

- **Ballot**: A member's vote: a signed file, one per voter.

- **Majority judgment**: A voting method by Balinski and Laraki. Each voter assigns to each candidate a grade from seven options, ranging from "Excellent" to "Reject"; the candidate with the best median grade is selected.

- **Grade**: The assessment a voter assigns to a candidate in a majority judgment vote. There are seven grades, from "Excellent" to "Reject". A ballot contains one grade per candidate. The term is reserved for this meaning.

- **Tally**: The calculation of a vote's result. It is deterministic: anyone can redo it and must get the same result.

- **Co-signature**: The signature of a vote's result by multiple members who have recalculated it. Without it, the result is invalid.

- **Sealed vote**: A vote where each voter first publishes only the fingerprint of their ballot, revealing it only after the closing.

- **Quorum**: The minimum number of ballots required for a vote to have effect.

- **Token**: A mark of support or opposition a member places on published content. Each member has seven tokens; once all are placed, one must be removed to place another.

- **Steering committee**: Elected members who decide on the implementation of submitted proposals.

- **Opinion**: Two meanings to distinguish. *Steering committee opinion*: its decision on a submitted proposal, in the form of a tricolor light, signed by its members; it returns tokens to their owners. *Opinion of a randomly selected member*: the signed response of a verifier, moderator, compliance controller, or juror; decisions are made by majority of expressed opinions.

- **Role**: A quality listed in a member's card following a vote: authority, examiner, steering committee member. There are no privileged accounts.

- **Authority**: Member who administers a repository and merges what is legally permissible. They act as a clerk: they execute, they do not decide.

- **Reviewer**: Two meanings to distinguish. *Reviewing member*: member randomly selected to verify a candidate's identity. *Reviewer* in general: control scripts hosted outside repositories that reject malformed, unsigned, or illegal writes.

- **Process (workflow)**: Document that declares the states of content, the allowed transitions between states, and can trigger them under specific conditions.

- **Transition**: The movement of content from one state to another. It is legal if the process definition permits it and its conditions are met.

- **Verifiable random draw (random draw)**: Designation of reviewing members, moderators, compliance controllers, or jurors through a calculation anyone can reproduce, based on a public unpredictable value. In Kunereti, all random draws are verifiable: "random draw" always means this.

- **Jury**: Members randomly selected to resolve reports or disputes over votes.

- **Message**: A signed small file that cites the object it refers to, and optionally the message it responds to.

- **Discussion thread**: The set of messages that cite the same object.

- **Notification**: Information calculated by the member's device based on changes since the last synchronization. No server sends it.

- **Report**: Message by a member or the watchman agent requesting a jury to examine content.

- **Hide**: Jury decision: the content is no longer displayed but remains in the history.

- **Agent**: Language model equipped with a key, mission, and limited writing scope, declared in a community-voted profile. Five agents: curator, amendment assistant, synthesizer, translator, moderation watchman.

- **Executor**: The voluntary member or scheduled task that runs an agent on behalf of the community.

- **Derived object**: Content produced by an agent or calculation, which can be erased and recalculated: idea sheet, summary, translation, index. It carries no weight in decisions.

- **Summary**: A summary of a thread or iteration written by an agent, always marked as such.

- **Catalog link**: Signed reference from one community to another. Federation is the sum of these links.

- **QR code**: Image containing the community repository address and the root key fingerprint. Join a community by scanning it.

- **Observer**: Member who follows a working group without participating: reads, provides arguments, does not vote.

- **Member status**: Status granting different rights according to the charter, for example regular member and collaborator. A right can be suspended and restored.

- **Quarantine**: Period during which a person who has left the community cannot be readmitted (180 days in KuneAgi).

- **Pre-publication moderation**: Charter option: all new content is reviewed by randomly selected members who assess only its form. Do not confuse with reporting, which occurs afterward.

- **Principles**: Core values and rules of the community, to which a proposal must conform before being submitted to all.

- **Cooperative behavior note**: Charter option: note derived from evaluations (+1, 0, −1) participants give each other when one leaves a group, fading over time.

- **Interest area**: Search saved by a member on their device, alerting them when new content matches it.

- **Discussion event**: Meeting, in-person or remote, announced on published content and open to non-members. What is discussed only enters deliberation through a signed report.

- **Validity period of a decision**: The period during which a previously made decision cannot be put to a vote again: a new request for entry, exclusion, or a new report.

- **Root key**: The original key of a community, from which trust in its authorities is derived.
