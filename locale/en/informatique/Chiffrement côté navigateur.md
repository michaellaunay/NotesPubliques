---
schema_version: 1
uid: 01M02JG1VB12XCS6Y4M8S87C0W
titre: Browser-Side Encryption
aliases:
- Chiffrement de bout en bout dans le navigateur
type: idee
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- securite
- cryptographie
- vie-privee
- identite-numerique
resume: 'Idea of browser-side end-to-end encryption for transmitting an identity document to verifiers without exposing it to the portal: threat model, 2026 building blocks (Web Crypto API, age, libsodium, OpenPGP.js), hybrid multi-recipient architecture with tested examples, limitations (XSS, key loss, metadata), GDPR framework, and alternative via identity attestations (European wallet).'
maturite: a-experimenter
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-01
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VBMRPJMSQVR0F74J75
empreinte_source: 1fa3a3ef635ca436a989fbdc774c89b4
---
# Browser-side encryption

> [!abstract] Objective
> Allow a candidate to transmit an identity document to a few **verifiers** of an association portal without the portal, its administrators, its backups, or an intercepted email being able to read it: **end-to-end encryption** performed in the candidate's browser, using only the public keys of the verifiers. This note defines the threat model, the building blocks available in 2026, an architecture, its limitations, and what should be experimented before adopting it.

> [!info] Idea status
> Updated on August 29, 2026. The libraries cited in 2023 should be discarded: **CryptoJS** is no longer maintained (last version 4.2.0, October 2023, with end-of-life warning), **sjcl** has been discontinued for years, and **forge** is now only in maintenance mode and offers nothing that browsers provide natively. The two examples below were executed with Node 22 (same Web Crypto API as browsers) and `age-encryption` 0.3.

See also: [[OAuth OpenID]], [[Identité numérique européenne]], [[Règlement Général sur la Protection des Données (RGPD)]], [[Sécurité avec Python]], [[Javascript]].

# 1. The problem

The initial process — the candidate uploads or emails a scan of their identity document to the verifying members — has three flaws:

- The document transits and is stored **in clear** (email boxes, servers, backups, logs);
- The candidate discovers the **addresses of the verifiers**, before it is known who they are: possibility of pressure on them;
- The association unnecessarily disseminates personal data of the verifiers.

Two measures complement each other: never put the candidate and verifiers in direct contact (the portal acts as an intermediary, verifiers are designated by a pseudonym), and encrypt the document **before** it leaves the candidate's browser, for the designated verifiers only.

## 1.1 Threat model

| Actor | What they can do | What end-to-end encryption changes |
|---|---|---|
| Portal administrator, hoster, backups | read the database and files | sees only encrypted bytes |
| Attacker who stole the database | same, offline | same, as long as private keys are not on the server |
| Network attacker | intercept | nothing more than TLS already protects; encryption protects at rest and against the server |
| Dishonest verifier | read the document they were given | nothing: they are the legitimate recipient; the countermeasure is organizational (multiple verifiers, log, charter) |
| Attacker injecting JavaScript (XSS, compromised dependency, diverted server) | replace the encryption code | **everything**: this is the structural limitation of browser-side encryption (Chapter 5) |

# 2. Building blocks in 2026

| Building block | Role | Why |
|---|---|---|
| **Web Crypto API** (`crypto.subtle`) | native primitives: AES-GCM, X25519/ECDH, HKDF, RSA-OAEP, signatures | no dependencies, **non-exportable** keys storable in IndexedDB, available in all browsers (X25519 since Chrome 113, Safari 17, Firefox 130) |
| **age** (`age-encryption`) | encrypted file format for **multiple recipients**, TypeScript implementation by Filippo Valsorda | interoperable with the `age` command-line tool, short keys (`age1…`), five-line API |
| **libsodium.js** (`libsodium-wrappers`) | sealed boxes (`crypto_box_seal`), secretbox, signatures | reference library for building from scratch, hard to misuse |
| **OpenPGP.js** 6 | OpenPGP messages, existing member keys | useful if verifiers already have PGP keys; heavier format |
| **@noble/ciphers**, **@noble/curves** | audited JavaScript primitives | when Web Crypto is insufficient (curves or schemes missing) |

Avoid: CryptoJS, sjcl, forge, any "home-made" scheme (AES-CBC without authentication, keys derived from a password without a slow KDF, reused IVs).

# 3. Proposed Architecture

```text
Vérificateur (une fois)                       Candidat                              Portail
------------------------                      --------                              -------
génère une paire de clés dans son            récupère les clés publiques
navigateur ; publie la clé publique  ─────►  des vérificateurs désignés  ◄────────  liste des vérificateurs (pseudonymes)
garde la clé privée (non exportable,         chiffre le fichier pour ces clés
sauvegardée sous forme de secours)           dépose le paquet chiffré  ───────────►  stocke le paquet, journalise
                                                                                      notifie les vérificateurs
ouvre le paquet avec sa clé privée  ◄────────────────────────────────────────────────  sert le paquet
rend sa décision (validé / refusé)  ──────────────────────────────────────────────►  purge le paquet une fois la décision prise
```

Principles:

1. **Hybrid encryption**: A random symmetric key per document (AES-256-GCM or XChaCha20-Poly1305), itself encrypted once by the verifier using their public key — exactly what `age` does with multiple recipients.
2. **The portal holds no private keys**: It stores public keys, encrypted packages, and decisions.
3. **Multiple verifiers per folder**: The decision is collegial, and an unavailable verifier does not block the process.
4. **Short lifespan**: The package is deleted upon decision; only the decision, its date, and the verifiers' pseudonyms remain.

## 3.1 Recommended Variant: `age`

```javascript
import * as age from "age-encryption";

// Vérificateur, une fois : identité privée à conserver, destinataire public à publier
const identite = await age.generateIdentity();               // "AGE-SECRET-KEY-1…"
const destinataire = await age.identityToRecipient(identite); // "age1…", publié sur le portail

// Candidat : chiffrer le fichier (Uint8Array lu depuis <input type="file">) pour N vérificateurs
const chiffreur = new age.Encrypter();
for (const cle of clesPubliquesDesVerificateurs) chiffreur.addRecipient(cle);
const paquet = await chiffreur.encrypt(octetsDuFichier);      // à déposer sur le portail

// Vérificateur : ouvrir le paquet
const dechiffreur = new age.Decrypter();
dechiffreur.addIdentity(identite);
const octets = await dechiffreur.decrypt(paquet);             // Uint8Array du fichier d'origine
```

The generated package starts with `age-encryption.org/v1` and can also be decrypted using the `age` tool on a workstation, providing a browser-independent fallback. The private identity (`AGE-SECRET-KEY-1…`) must be kept by the verifier in a password manager: this is the only thing to save.

## 3.2 Variant Without Dependencies: Web Crypto API

The same scheme can be implemented using only browser primitives — X25519 for key exchange, HKDF for deriving the envelope key, AES-256-GCM for content and envelopes. The following has been tested and fits within a hundred lines; it serves mainly as an illustration of what `age` does for us.

```javascript
const subtle = crypto.subtle;
const enc = new TextEncoder();

// Vérificateur : paire X25519 longue durée, clé privée non exportable (stockable telle quelle dans IndexedDB)
async function genererPaire() {
  return subtle.generateKey({ name: "X25519" }, false, ["deriveBits"]);
}
async function exporterPublique(paire) {
  return new Uint8Array(await subtle.exportKey("raw", paire.publicKey));   // 32 octets à publier
}

async function hkdf(secretBrut) {
  const base = await subtle.importKey("raw", secretBrut, "HKDF", false, ["deriveBits"]);
  return subtle.deriveBits(
    { name: "HKDF", hash: "SHA-256", salt: new Uint8Array(0), info: enc.encode("piece-identite-v1") },
    base, 256);
}

// Candidat : une clé de contenu, puis une enveloppe par vérificateur
async function chiffrerPour(fichier, clesPubliques) {
  const cle = await subtle.generateKey({ name: "AES-GCM", length: 256 }, true, ["encrypt"]);
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const contenu = new Uint8Array(await subtle.encrypt({ name: "AES-GCM", iv }, cle, fichier));
  const cleBrute = new Uint8Array(await subtle.exportKey("raw", cle));

  const enveloppes = [];
  for (const publique of clesPubliques) {
    const ephemere = await subtle.generateKey({ name: "X25519" }, false, ["deriveBits"]);
    const destinataire = await subtle.importKey("raw", publique, { name: "X25519" }, false, []);
    const secret = await subtle.deriveBits({ name: "X25519", public: destinataire }, ephemere.privateKey, 256);
    const kek = await subtle.importKey("raw", await hkdf(secret), { name: "AES-GCM" }, false, ["encrypt"]);
    const ivEnv = crypto.getRandomValues(new Uint8Array(12));
    enveloppes.push({
      ephemere: new Uint8Array(await subtle.exportKey("raw", ephemere.publicKey)),
      iv: ivEnv,
      cleChiffree: new Uint8Array(await subtle.encrypt({ name: "AES-GCM", iv: ivEnv }, kek, cleBrute)),
    });
  }
  return { iv, contenu, enveloppes };
}

// Vérificateur : essayer chaque enveloppe avec sa clé privée
async function dechiffrer(paquet, paire) {
  for (const env of paquet.enveloppes) {
    try {
      const ephemere = await subtle.importKey("raw", env.ephemere, { name: "X25519" }, false, []);
      const secret = await subtle.deriveBits({ name: "X25519", public: ephemere }, paire.privateKey, 256);
      const kek = await subtle.importKey("raw", await hkdf(secret), { name: "AES-GCM" }, false, ["decrypt"]);
      const cleBrute = await subtle.decrypt({ name: "AES-GCM", iv: env.iv }, kek, env.cleChiffree);
      const cle = await subtle.importKey("raw", cleBrute, { name: "AES-GCM" }, false, ["decrypt"]);
      return new Uint8Array(await subtle.decrypt({ name: "AES-GCM", iv: paquet.iv }, cle, paquet.contenu));
    } catch {
      // enveloppe destinée à un autre vérificateur
    }
  }
  throw new Error("aucune enveloppe pour cette clé");
}
```

This scheme is a simplified ECIES; compared to `age`, it lacks a standardized format, metadata protection, and a peer-reviewed implementation. This is why `age` should be preferred once moving beyond demonstration.

# 4. Verifier Key Management

This is the challenging part of client-side encryption: **losing a private key renders folders unreadable**.

- **In the browser**: A non-exportable `CryptoKey` stored in IndexedDB survives page reloads but not browser changes or site data cleanup; a fallback mechanism must be planned.
- **Fallback**: Identity `age` (or an encrypted exported key using a strong password via Argon2/PBKDF2) stored in the verifier's password manager; never on the portal.
- **Multiple devices**: Republish a key per device; the candidate encrypts for all active keys of the verifier.
- **Passkeys**: The **PRF** extension of WebAuthn allows deriving an encryption key from a passkey, thus retrieving the same key across synchronized devices; support remains uneven as of 2026, to be experimented with.
- **Renewal and revocation**: A compromised key is replaced; ongoing folders are re-encrypted by the candidate or closed — hence the importance of short-lived folders.

# 5. Known Limitations

- **Code comes from the server**: If the server (or a dependency, or an extension) is compromised, it can serve JavaScript that exfiltrates the file before encryption. Countermeasures: strict CSP policy, subresource integrity, no third-party CDNs, reproducible builds, dependency review — and honesty in stating that protection targets the *stored* and *backed-up* server, not an actively malicious one.
- **Metadata**: The portal knows who deposited what, when, for whom, and file size; minimize and purge this.
- **Verifier's workstation**: The document is in plaintext during viewing; avoid offering downloads, display directly on the page, and purge the cache.
- **Usability**: Key generation and backup, multiple devices, recovery after loss — these are what cause most end-to-end encryption projects to fail, not the cryptography itself.

# 6. Legal Framework

Identity document digitization is a high-risk personal data (fraud). The [[Règlement Général sur la Protection des Données (RGPD)]] requires justifying the purpose (verifying a candidate's eligibility), **minimizing** (would an identity certificate suffice?), **limiting retention** (deletion upon decision), and securing (Article 32: end-to-end encryption is a relevant measure, to be documented). Large-scale processing of identity documents may warrant an impact assessment.

# 7. The 2026 Alternative: Stop Transmitting Documents Altogether

The eIDAS Regulation 2 requires Member States to propose a **European Digital Identity Wallet** (EUDI Wallet); in France, France Identité leads this initiative. Candidates could then present a **verifiable attestation** (identity, age, residence) whose portal verifies the signature without ever receiving a digitized copy: no sensitive files, no verifier keys to manage. See [[Identité numérique européenne]]. Browser-side encryption remains useful until these wallets are widely adopted and for documents they do not cover.

# 8. To Experiment With

1. Prototype `age`: identity generation on the verifier side, key publication, multi-recipient encryption, and decryption within the page, without downloading.
2. Fallback process: browser loss, second device, revocation.
3. Strict CSP and integrity of page resources; bundle audit.
4. User experience measurement with real verifiers.
5. Concurrently, monitor European Digital Identity Wallet attestations to eliminate the need.

# 9. Sources

- Web Crypto API: <https://developer.mozilla.org/docs/Web/API/Web_Crypto_API>; secure curves (X25519, Ed25519): <https://wicg.github.io/webcrypto-secure-curves/>
- age: <https://age-encryption.org/>, TypeScript library <https://github.com/FiloSottile/typage>
- libsodium.js: <https://github.com/jedisct1/libsodium.js>
- OpenPGP.js: <https://openpgpjs.org/>
- noble (ciphers, curves): <https://paulmillr.com/noble/>
- WebAuthn PRF: <https://w3c.github.io/webauthn/#prf-extension>
- CNIL, encryption and personal data: <https://www.cnil.fr/fr/securite-chiffrer-garantir-lintegrite-ou-signer>
- European Digital Identity Wallet: <https://ec.europa.eu/digital-building-blocks/sites/display/EUDIGITALIDENTITYWALLET>
