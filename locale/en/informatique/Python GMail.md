---
schema_version: 1
uid: 01M02JG1VFM0784A7PW09WHEG0
titre: Python GMail
aliases:
- Gmail en Python
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- messagerie
- imap
- oauth
- automatisation
resume: 'Procedure to read, archive, and send Gmail emails from Python in 2026: application password with IMAP/SMTP or OAuth 2.0 with the Gmail API, search by subject and date, save messages and attachments, manage secrets and common pitfalls.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VFX5DPF0A3NBETC9YN
empreinte_source: 041ab26f3ed04bf223be98a0b13ca28e
---
# Python GMail

> [!abstract] Objective
> Write a Python script that connects to a Gmail account to find messages (by subject, date, or with attachments), archives them to disk, and sends them, using one of the two remaining methods accepted by Google: an **app password** with IMAP/SMTP, or **OAuth 2.0** with the Gmail API — never writing a secret directly in the code.

> [!info] Note status
> Verified on August 29, 2026, with Python 3.12+. It replaces the 2023 examples that used `imaplib.login()` with the account password: Google has refused this method since May 30, 2022, for personal accounts and September 30, 2024, for Google Workspace (end of "less secure apps").

See also: [[Python]], [[OAuth OpenID]], [[Sécurité avec Python]], [[Postfix]].

# Table of Contents

1. Choose your access method
2. Method 1 — App password, IMAP, and SMTP
3. Method 2 — OAuth 2.0 and the Gmail API
4. Managing secrets
5. Common pitfalls
6. Cheat sheet
7. Sources

# 1. Choose your access method

| | App password + IMAP/SMTP | OAuth 2.0 + Gmail API |
|---|---|---|
| For whom | a personal script on your own account | a distributed application, multiple accounts, a Workspace account |
| Prerequisites | two-step verification enabled | Google Cloud project, OAuth client, consent screen |
| Libraries | `imaplib`, `smtplib`, `email` (standard library) | `google-api-python-client`, `google-auth-oauthlib` |
| Scope of permissions | full access to the mailbox | limited to requested *scopes* (`gmail.readonly`, `gmail.send`…) |
| Revocation | delete the app password | revoke the token or application access |
| Limitations | disabled or blocked by some Workspace administrators | test tokens valid for 7 days until the application is published |

Simple rule: **a script for yourself → app password; a tool for others → OAuth**. In both cases, the secret lives outside the code (Chapter 4).

# 2. Method 1 — App password, IMAP, and SMTP

## 2.1 Obtain an app password

1. Enable **two-step verification** on the account (<https://myaccount.google.com/security>); without it, the option won't appear.
2. Go to <https://myaccount.google.com/apppasswords>, name the application (e.g., `script-archivage`), and copy the 16-character password displayed once.
3. Verify that IMAP is enabled in Gmail settings (*See all settings* → *Forwarding and POP/IMAP*).

This password grants full access to the mailbox: treat it like the account password, one per script, and delete it when the script is no longer in use.

## 2.2 Search and archive messages

The script below fulfills the original requirement: find messages whose subject contains a string, received since a date, and archive them with their attachments.

```python
"""Archive les messages Gmail dont l'objet contient un motif, avec leurs pièces jointes.

Variables d'environnement : GMAIL_USER, GMAIL_APP_PASSWORD.
"""
from __future__ import annotations

import email
import imaplib
import os
import re
from datetime import date
from email.message import EmailMessage
from email.policy import default
from pathlib import Path

IMAP_HOST = "imap.gmail.com"
DOSSIER_SORTIE = Path("emails")


def nom_sur(texte: str, defaut: str = "sans-titre") -> str:
    """Rend un texte utilisable comme nom de fichier."""
    texte = re.sub(r"[^\w.\- ]+", "_", texte, flags=re.UNICODE).strip(" .")
    return texte[:120] or defaut


def archiver(message: EmailMessage, uid: str, dossier: Path) -> Path:
    """Écrit le message en .eml et ses pièces jointes dans un sous-dossier."""
    objet = message.get("Subject", "") or ""
    cible = dossier / f"{uid}_{nom_sur(objet)}"
    cible.mkdir(parents=True, exist_ok=True)
    (cible / "message.eml").write_bytes(message.as_bytes())
    for piece in message.iter_attachments():
        nom = nom_sur(piece.get_filename() or "piece-jointe")
        (cible / nom).write_bytes(piece.get_payload(decode=True))
    return cible


def rechercher(motif: str, depuis: date) -> None:
    utilisateur = os.environ["GMAIL_USER"]
    mot_de_passe = os.environ["GMAIL_APP_PASSWORD"]

    with imaplib.IMAP4_SSL(IMAP_HOST) as boite:
        boite.login(utilisateur, mot_de_passe)
        boite.select("INBOX", readonly=True)          # readonly : ne marque rien comme lu

        # Syntaxe IMAP standard : SUBJECT est une recherche de sous-chaîne,
        # SINCE attend un jour au format 16-Nov-2022 (mois en anglais).
        critere = f'(SUBJECT "{motif}" SINCE "{depuis.strftime("%d-%b-%Y")}")'
        statut, donnees = boite.uid("search", None, critere)
        if statut != "OK":
            raise RuntimeError(f"recherche impossible : {donnees}")

        uids = donnees[0].split()
        print(f"{len(uids)} message(s) trouvé(s)")
        for uid in uids:
            statut, reponse = boite.uid("fetch", uid, "(BODY.PEEK[])")
            brut = reponse[0][1]
            message = email.message_from_bytes(brut, policy=default)
            chemin = archiver(message, uid.decode(), DOSSIER_SORTIE)
            print(f"  {message['Date']}  {message['Subject']!r}  -> {chemin}")


if __name__ == "__main__":
    rechercher("RAHEU", date(2022, 11, 16))
```

Key points of the script:

- `policy=default` provides modern `EmailMessage` objects: headers are already decoded (accents, MIME encoding) and `iter_attachments()` avoids manually traversing MIME parts;
- `boite.uid(...)` works with stable identifiers, unlike sequence numbers returned by `search()`, which change when a message is deleted;
- `BODY.PEEK[]` retrieves the message without marking it as read; `readonly=True` protects against any modification;
- file names are cleaned (`nom_sur`): an email subject may contain `/`, `:`, or forbidden characters;
- Gmail also accepts its own search syntax via the `X-GM-RAW` extension: `boite.uid("search", None, "X-GM-RAW", '"subject:RAHEU after:2022/11/16 has:attachment"')`.

Execution:

```bash
python -m venv .venv && . .venv/bin/activate
export GMAIL_USER="prenom.nom@gmail.com"
read -r -s -p "Mot de passe d'application : " GMAIL_APP_PASSWORD && export GMAIL_APP_PASSWORD
python archive_gmail.py
```

## 2.3 Send a message using SMTP

```python
"""Envoie un courriel par SMTP Gmail avec un mot de passe d'application."""
import os
import smtplib
from email.message import EmailMessage
from pathlib import Path


def envoyer(destinataire: str, objet: str, corps: str, piece_jointe: Path | None = None) -> None:
    message = EmailMessage()
    message["From"] = os.environ["GMAIL_USER"]
    message["To"] = destinataire
    message["Subject"] = objet
    message.set_content(corps)
    if piece_jointe is not None:
        message.add_attachment(
            piece_jointe.read_bytes(),
            maintype="application",
            subtype="octet-stream",
            filename=piece_jointe.name,
        )
    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as smtp:
        smtp.login(os.environ["GMAIL_USER"], os.environ["GMAIL_APP_PASSWORD"])
        smtp.send_message(message)


if __name__ == "__main__":
    envoyer("destinataire@example.org", "Rapport RAHEU", "Bonjour,\n\nci-joint le rapport.\n")
```

`EmailMessage` handles header and attachment encoding; the old assembly `MIMEMultipart` + `base64` is no longer necessary.

# 3. Path 2 — OAuth 2.0 and the Gmail API

## 3.1 Create the OAuth client

1. In the Google Cloud Console (<https://console.cloud.google.com/>), create or select a project, then enable the **Gmail API** in the API library.
2. In *Google Auth Platform* (formerly "Credentials"), configure the **consent screen** (type *External* for a personal account), declare the user's email address as a **tester**, then create an **OAuth client ID** of type *Desktop App*.
3. Download the client JSON file, rename it `client_secret.json`, and keep it outside the Git repository.

As long as the application remains in *Test* status, only declared testers can authorize it, and the refresh token expires after seven days; publishing the application (and, for sensitive Gmail scopes, passing Google verification) lifts these limits.

## 3.2 Obtain and store a token

```bash
python -m pip install google-api-python-client google-auth-oauthlib
```

```python
"""Obtient (ou rafraîchit) un jeton OAuth 2.0 pour l'API Gmail."""
from pathlib import Path

from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow

SCOPES = [
    "https://www.googleapis.com/auth/gmail.readonly",   # lecture
    "https://www.googleapis.com/auth/gmail.send",       # envoi
]
CLIENT_SECRET = Path("client_secret.json")
TOKEN = Path("token.json")


def obtenir_credentials() -> Credentials:
    creds = Credentials.from_authorized_user_file(TOKEN, SCOPES) if TOKEN.exists() else None
    if creds and creds.valid:
        return creds
    if creds and creds.expired and creds.refresh_token:
        creds.refresh(Request())
    else:
        flux = InstalledAppFlow.from_client_secrets_file(CLIENT_SECRET, SCOPES)
        creds = flux.run_local_server(port=0)          # ouvre le navigateur une fois
    TOKEN.write_text(creds.to_json())
    return creds
```

The first execution opens the browser; thereafter `token.json` is silently refreshed. Request only the necessary scopes: `gmail.readonly` suffices for archiving, `gmail.send` for sending, `gmail.modify` only for labeling or deleting.

## 3.3 Search and archive using the API

```python
"""Archive via l'API Gmail les messages correspondant à une requête de recherche Gmail."""
import base64
import email
from email.policy import default
from pathlib import Path

from googleapiclient.discovery import build
from googleapiclient.errors import HttpError

from oauth_gmail import obtenir_credentials      # fonction de la section 3.2
from archive_gmail import archiver               # fonction de la section 2.2


def archiver_par_requete(requete: str, dossier: Path = Path("emails")) -> None:
    service = build("gmail", "v1", credentials=obtenir_credentials())
    try:
        page = None
        while True:
            reponse = service.users().messages().list(
                userId="me", q=requete, maxResults=100, pageToken=page
            ).execute()
            for ref in reponse.get("messages", []):
                brut = service.users().messages().get(
                    userId="me", id=ref["id"], format="raw"
                ).execute()["raw"]
                message = email.message_from_bytes(
                    base64.urlsafe_b64decode(brut), policy=default
                )
                print(archiver(message, ref["id"], dossier))
            page = reponse.get("nextPageToken")
            if not page:
                break
    except HttpError as erreur:
        print(f"Erreur API : {erreur}")


if __name__ == "__main__":
    archiver_par_requete("subject:RAHEU after:2022/11/16 has:attachment")
```

The request `q` uses exactly the same syntax as the Gmail search bar (`from:`, `subject:`, `after:`, `before:`, `has:attachment`, `label:`, `filename:`). The format `raw` returns the full MIME message in base64url, which the `email` module reads as in Path 1—the `archiver` function is therefore shared.

## 3.4 Send using the API

```python
"""Envoie un courriel avec l'API Gmail."""
import base64
from email.message import EmailMessage

from googleapiclient.discovery import build

from oauth_gmail import obtenir_credentials


def envoyer_api(destinataire: str, objet: str, corps: str) -> str:
    message = EmailMessage()
    message["To"] = destinataire
    message["Subject"] = objet
    message.set_content(corps)
    service = build("gmail", "v1", credentials=obtenir_credentials())
    reponse = service.users().messages().send(
        userId="me", body={"raw": base64.urlsafe_b64encode(message.as_bytes()).decode()}
    ).execute()
    return reponse["id"]
```

The `From` header is populated by Gmail with the authorized account's email address.

# 4. Managing secrets

- **Never in code or Git**: environment variables, file `.env` read by `python-dotenv` and listed in `.gitignore`, or system keychain with `keyring` (`keyring.set_password("gmail", utilisateur, mot_de_passe)`).
- `client_secret.json` and `token.json` are secrets in the same way: permissions `600`, outside the repository, one set per machine.
- A leaked secret must be **revoked** (Application Passwords page, or *Security* → *Third-party access* for an OAuth token) before any other action—see the experience report [[Crash github et publication de clé]].
- On Workspace, the administrator can disable application passwords and restrict unverified OAuth applications: check before coding.

# 5. Common pitfalls

| Symptom | Cause | Solution |
|---|---|---|
| `[AUTHENTICATIONFAILED] Invalid credentials` | account password used, or 2FA not enabled | application password (Section 2.1) or OAuth |
| `SEARCH` returns nothing | date in wrong format (`16-11-2022`) or localized month | `%d-%b-%Y` in English: `16-Nov-2022`; force `locale` C |
| Folder not found | localized Gmail names | `boite.list()` to see actual names (`[Gmail]/Tous les messages`, `[Gmail]/All Mail`) |
| Unreadable filenames | undecoded object or forbidden characters | `policy=default` and `nom_sur` function |
| Messages marked as read by script | `FETCH BODY[]` without `PEEK` | `BODY.PEEK[]` and `select(..., readonly=True)` |
| OAuth token expires after a week | application in *Test* status | publish the application or accept weekly re-authentication |
| `insufficientPermissions` | missing scope | add the scope, delete `token.json`, re-authorize |
| 429 errors | API quota exceeded | pagination, `maxResults`, exponential backoff |

# 6. Cheat sheet

| Requirement | Path 1 (IMAP/SMTP) | Path 2 (Gmail API) |
|---|---|---|
| Authentication | App password | `InstalledAppFlow` + `token.json` |
| Connection | `imaplib.IMAP4_SSL("imap.gmail.com")` | `build("gmail", "v1", credentials=creds)` |
| Search | `boite.uid("search", None, '(SUBJECT "x" SINCE "16-Nov-2022")')` | `messages().list(userId="me", q="subject:x after:2022/11/16")` |
| Read without marking as read | `boite.uid("fetch", uid, "(BODY.PEEK[])")` | `messages().get(id=..., format="raw")` |
| MIME analysis | `email.message_from_bytes(brut, policy=default)` | Same as after `base64.urlsafe_b64decode` |
| Attachments | `message.iter_attachments()` | Same |
| Sending | `smtplib.SMTP_SSL("smtp.gmail.com", 465)` | `messages().send(body={"raw": ...})` |

# 7. Sources

- App passwords: <https://support.google.com/accounts/answer/185833>
- End of "less secure apps" (Workspace, September 30, 2024): <https://support.google.com/a/answer/6260879>
- Gmail IMAP extensions (`X-GM-RAW`): <https://developers.google.com/workspace/gmail/imap/imap-extensions>
- Gmail API, Python guide: <https://developers.google.com/workspace/gmail/api/quickstart/python>
- Gmail API scopes: <https://developers.google.com/workspace/gmail/api/auth/scopes>
- Python standard library: <https://docs.python.org/3/library/imaplib.html>, <https://docs.python.org/3/library/email.html>
