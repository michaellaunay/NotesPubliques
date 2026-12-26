---
schema_version: 1
uid: 01M02EX5C2F8QCH8921Z900YG9
titre: Postfix
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- messagerie
- postfix
- smtp
- securite
resume: 'Comprehensive course on Postfix: MTA architecture, SMTP and submission, configuration of main.cf and master.cf, relays, local and virtual domains, SASL, TLS, LMTP/Dovecot, SPF/DKIM/DMARC, security, queue management, observability, deliverability, and production diagnostics.'
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
- '[[Les protocoles de communications]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-05-30
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C2TKYX380BZWEXC6Q6
empreinte_source: 0c690ab9d990b354f216e75181413e20
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 17 — Messagerie avec Postfix|17]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 5,787 to 9,472 words, complete replacement of previous text) verified the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history. Specific elements from the old version are preserved in the appendix at the end of the note.

# Postfix

> [!abstract] Core Idea
> **Postfix is an MTA**: it receives, queues, routes, and delivers messages. Do not confuse this role with that of an IMAP server, webmail, spam filter, or identity manager. A reliable email architecture precisely comes from this separation of responsibilities.

This course starts from a GNU/Linux server managed via command line and progresses to a production architecture with SMTP reception, authenticated submission, TLS, DKIM, SPF, DMARC, Dovecot/LMTP, virtual domains, auditing, and troubleshooting.

Examples use reserved names like `example.com` and `mail.example.com`. We must replace them with our own domains and addresses.

> [!warning] Security and Version
> As of August 30, 2026, the upstream stable branch is **Postfix 3.11**, and the maintained project branches are 3.8 to 3.11. Important security fixes have still been published in 2026. In production, we use security packages maintained by our distribution and do not leave an old Postfix simply because "it still works."

# Course Outline

1. Position Postfix within an email architecture
2. Understand an SMTP transaction
3. Understand Postfix's internal architecture
4. Install Postfix and identify its actual version
5. Master `main.cf`, `master.cf`, and `postconf`
6. Build the server's DNS and SMTP identity
7. Understand Postfix domain classes
8. Build a minimal SMTP server without open relay
9. Distinguish port 25 and user submission
10. Add SASL with Dovecot
11. Configure a smarthost or authenticated relayhost
12. Master incoming and outgoing TLS
13. Understand advanced TLS policies
14. Local storage, Maildir, Dovecot, and LMTP
15. Host virtual domains
16. Master aliases, canonical maps, and transport maps
17. Understand Postfix tables and migration away from Berkeley DB
18. SPF: authorization of the sending infrastructure
19. DKIM: cryptographic signing of messages
20. DMARC: alignment, policy, and reports
21. Filters, Milters, and policy services
22. Securing a server exposed to the Internet
23. Understand and manipulate the queue
24. Logs, observability, and audit commands
25. Diagnose a reception or sending issue
26. Diagnose deliverability
27. Special case: Microsoft reputation blocks
28. Typical architectures
29. Practical labs
30. Production checklist

---

# 1. Positioning Postfix within an Email Architecture

## 1.1. Main Roles

An email architecture contains several distinct roles.

| Role | Meaning | Example |
|---|---|---|
| MUA | Mail User Agent | Thunderbird, Outlook, mobile app |
| MSA | Mail Submission Agent | authenticated SMTP service on 587/465 |
| MTA | Mail Transfer Agent | Postfix |
| MDA/LDA | Mail Delivery Agent / Local Delivery Agent | `local(8)`, Dovecot LDA |
| LMTP server | Final delivery via LMTP | Dovecot LMTP |
| IMAP server | Viewing and synchronizing mailboxes | Dovecot |
| Webmail | Web interface | Roundcube, SnappyMail, etc. |
| Filter | Spam, antivirus, DKIM, DMARC | Rspamd, OpenDKIM, OpenDMARC, Milter |

Postfix can play multiple SMTP roles:

- **Incoming MTA** on port 25;
- **Outgoing MTA** to remote MX servers;
- **MSA** when a `submission` service is configured;
- **Internal relay** or SMTP gateway;
- **SMTP client** to a smarthost;
- **Router** to Dovecot, another MTA, or an application.

It does not natively provide the full experience of a modern email box. To read messages across multiple devices, we typically pair Postfix with Dovecot.

## 1.2. Transport, Submission, and Retrieval

Let's not mix up the protocols:

| Usage | Protocol | Default Port |
|---|---|---:|
| MTA to MTA | SMTP | 25 |
| Client to submission server | Message Submission + STARTTLS | 587 |
| Client to submission server | Submission with implicit TLS | 465 |
| Retrieval | IMAP + STARTTLS | 143 |
| Retrieval | IMAP with implicit TLS | 993 |
| Legacy retrieval | POP3 + STARTTLS | 110 |
| Legacy retrieval | POP3 with implicit TLS | 995 |
| Webmail | HTTPS | 443 |

The **port 25** must remain compatible with other SMTP servers on the Internet. Therefore, we should not impose the same constraints on this port as we do for authenticated users.

The **port 587** is used for submission by an authenticated user or application. This is where we can enforce TLS and SASL.

## 1.3. Mbox and Maildir

Two historical local storage formats are common.

### Mbox

A mailbox is primarily stored in a single file containing multiple messages. Locking and concurrent access are therefore important.

### Maildir

Each message is a separate file within a directory structure containing, among other things:

```text
Maildir/
├── cur/
├── new/
└── tmp/
```

Maildir avoids the large shared file of mbox and integrates well with Dovecot. It remains, however, a **storage format**, not a protocol.

---

# 2. Understanding an SMTP Transaction

## 2.1. SMTP Envelope and Message Content

An email has two levels that must be distinguished:

1. **SMTP envelope**: `MAIL FROM`, `RCPT TO`;
2. **The message** transmitted after `DATA`: headers `From:`, `To:`, `Subject:`, MIME body, attachments, etc.

Simplified example:

```text
S: 220 mail.example.net ESMTP Postfix
C: EHLO mail.example.com
S: 250-mail.example.net
S: 250-STARTTLS
S: 250 SIZE 52428800
C: MAIL FROM:<bounce@example.com>
S: 250 2.1.0 Ok
C: RCPT TO:<alice@example.net>
S: 250 2.1.5 Ok
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>
C: From: Service <news@example.com>
C: To: Alice <alice@example.net>
C: Subject: Test
C:
C: Bonjour
C: .
S: 250 2.0.0 Ok: queued as 3F4A212345
C: QUIT
```

The domain evaluated by SPF is usually that of the **MAIL FROM** and not necessarily that of the visible `From:` field. DMARC, on the other hand, checks alignment with the domain of the visible `From:` field.

## 2.2. SMTP Codes

The first digit of the code indicates the nature of the response:

- `2xx`: success;
- `3xx`: intermediate step;
- `4xx`: temporary error, the client should retry;
- `5xx`: permanent error for this transaction.

Extended codes like `5.7.1` or `4.7.1` provide more specific information.

> [!tip] Diagnosis
> The **SMTP command preceding the rejection** is critical. A rejection at `RCPT TO` does not have the same cause as a rejection after `DATA`. If a server rejects at `MAIL FROM`, it has not yet received the DKIM signature located in the message headers.

## 2.3. SMTP is not a "guaranteed real-time" protocol

When the remote server is unavailable, Postfix does not immediately lose the message. It typically places it in the `deferred` queue and retries according to its backoff policy until the maximum queue duration expires.

This is a core property of email: **store and forward**.

---

# 3. Postfix Internal Architecture

Postfix is not a single monolithic daemon. It separates roles into multiple processes with distinct privileges and responsibilities.

## 3.1. Path of a message received via SMTP

```text
Internet
   |
   v
smtpd
   |
   v
cleanup ----> filtres / Milters / réécritures
   |
   v
incoming queue
   |
   v
qmgr
   |
   +--------> smtp -------> serveur SMTP distant
   |
   +--------> local ------> compte UNIX / alias
   |
   +--------> virtual ----> boîte virtuelle
   |
   +--------> lmtp -------> Dovecot / service LMTP
   |
   +--------> pipe -------> programme externe
```

## 3.2. Local Injection

A Sendmail-compatible command or local program can inject a message without going through `smtpd`:

```text
application
   |
   v
sendmail(1)
   |
   v
maildrop queue
   |
   v
pickup
   |
   v
cleanup -> qmgr -> transport
```

This difference explains why a DKIM configuration often uses both:

```ini
smtpd_milters = ...
non_smtpd_milters = ...
```

The second one covers messages that do not enter via `smtpd`.

## 3.3. Main Queues

We will encounter, among others:

- `maildrop` : messages injected locally pending `pickup`;
- `incoming` : freshly accepted messages;
- `active` : messages currently handled by `qmgr`;
- `deferred` : temporarily undeliverable;
- `hold` : messages intentionally held;
- `corrupt` : queue elements detected as invalid.

We never manually modify queue files.

## 3.4. `master(8)`

The `master` process starts and supervises the Postfix services described in `master.cf`. For example, it can launch an `smtpd` for port 25 with a policy, and another `smtpd` for port 587 with different options.

---

# 4. Install Postfix and identify the actual version

## 4.1. Installation on Debian/Ubuntu

```bash
sudo apt update
sudo apt install postfix
```

Useful tools:

```bash
sudo apt install swaks dnsutils openssl mailutils
```

Available packages depend on the distribution; do not blindly copy an installation command from a tutorial for another version of Debian, Ubuntu, Fedora, or RHEL.

## 4.2. Installed version

```bash
postconf mail_version
```

Example:

```text
mail_version = 3.11.6
```

Also verify the package version and its source:

```bash
dpkg-query -W postfix
apt-cache policy postfix
```

On another distribution family, use the appropriate package manager.

## 4.3. Branches and maintenance

As of August 2026, upstream Postfix maintains branches 3.8 to 3.11, with 3.11 being the current stable version. The version in our distribution may differ because a maintainer might **backport** security fixes without moving to the latest upstream minor version.

Therefore, we must answer two different questions:

1. Which upstream version is installed?
2. Is our distribution's package still receiving security patches?

## 4.4. `compatibility_level`

Postfix has a compatibility mechanism that allows a new version to temporarily retain some older behaviors.

```bash
postconf compatibility_level
```

When logs indicate a parameter uses a "backwards-compatible default," we must:

1. understand the change;
2. explicitly set the desired value if necessary;
3. test;
4. only then adjust the compatibility level appropriately.

We do not randomly change `compatibility_level` to make a warning disappear.

---

# 5. `main.cf`, `master.cf`, and `postconf`

## 5.1. The two essential files

The current directory is retrieved with:

```bash
postconf config_directory
```

Typically:

```text
/etc/postfix
```

We primarily find:

- `/etc/postfix/main.cf` : global settings;
- `/etc/postfix/master.cf` : services, sockets, ports, and service-specific overrides.

## 5.2. Read configuration without guessing

Display only explicitly configured values:

```bash
postconf -n
```

Display an effective value:

```bash
postconf myhostname mydomain myorigin mydestination
```

Display the compiled default value:

```bash
postconf -d smtp_tls_security_level
```

List available table types:

```bash
postconf -m
```

List available SASL server and client backends:

```bash
postconf -a
postconf -A
```

Inspect `master.cf`:

```bash
postconf -M
```

Starting with Postfix 3.11, several tools can also produce JSON, notably `postconf -j`, which simplifies automated audits.

## 5.3. Modify with `postconf -e`

We can modify a parameter without manually editing the file:

```bash
sudo postconf -e 'myhostname = mail.example.com'
```

To remove an override and revert to the default:

```bash
sudo postconf -X nom_du_parametre
```

Before automating, verify the documentation for the actually installed version:

```bash
man postconf
```

## 5.4. Validate and reload

```bash
sudo postfix check
sudo postfix reload
```

A `reload` suffices for most changes. A full restart is not our default reflex.

Then verify:

```bash
systemctl status postfix --no-pager
journalctl -u postfix -n 100 --no-pager
```

---

# 6. Build the server's DNS and SMTP identity

Consider:

```text
Domaine       : example.com
Nom du MTA    : mail.example.com
IPv4          : 192.0.2.25
IPv6          : 2001:db8::25
```

The above prefixes are reserved for documentation.

## 6.1. `myhostname`

The server must have a stable FQDN:

```ini
myhostname = mail.example.com
```

Verify:

```bash
hostnamectl
hostname -f
postconf myhostname
```

## 6.2. Direct DNS

```dns
mail.example.com.  IN A     192.0.2.25
mail.example.com.  IN AAAA  2001:db8::25
```

If we publish an IPv6 address, the server must actually be able to correctly emit IPv6. A broken IPv6 can degrade delivery.

## 6.3. MX

```dns
example.com. IN MX 10 mail.example.com.
```

The target of an MX must be a resolvable hostname via A/AAAA records. Avoid using a CNAME alias as an MX target.

Test:

```bash
dig MX example.com +short
getent ahosts mail.example.com
```

## 6.4. PTR / reverse DNS

Reverse DNS is typically configured by the IP address hosting provider:

```text
192.0.2.25 -> PTR -> mail.example.com
```

Then the name must resolve back to the public address:

```text
mail.example.com -> A -> 192.0.2.25
```

Test:

```bash
dig -x 192.0.2.25 +short
dig A mail.example.com +short
```

A consistent PTR record is not proof of legitimacy, but its absence or inconsistency is a frequent negative signal for deliverability.

## 6.5. EHLO/HELO

The server normally presents its `myhostname`:

```bash
postconf smtp_helo_name myhostname
```

Do not override `smtp_helo_name` without reason. The presented identity must be consistent with our architecture and DNS.

## 6.6. Verify public DNS view

`/etc/hosts`, split DNS, or `systemd-resolved` may show a different address locally.

Compare:

```bash
getent ahosts mail.example.com
dig mail.example.com A +short
dig @1.1.1.1 mail.example.com A +short
```

For Internet reputation, it's the public view observed by recipients that matters.

---

# 7. Postfix domain classes

Much of the configuration errors stem from misunderstanding a domain's class.

## 7.1. Local domains: `mydestination`

```ini
mydestination = $myhostname, localhost.$mydomain, localhost, example.com
```

These domains are **local** destinations. Delivery typically passes through `local(8)` to UNIX accounts and their aliases.

## 7.2. Virtual alias domains

```ini
virtual_alias_domains = example.org
virtual_alias_maps = lmdb:/etc/postfix/virtual
```

They do not directly host Postfix mailboxes; each address is rewritten to another address.

Example:

```text
contact@example.org   alice@example.com
```

## 7.3. Virtual mailbox domains

```ini
virtual_mailbox_domains = example.net
```

They host mailboxes that do not necessarily correspond to UNIX accounts. Delivery is often to Dovecot via LMTP.

## 7.4. Relay domains

```ini
relay_domains = partner.example
```

The server accepts messages for these domains and forwards them elsewhere. It is not the final destination.

## 7.5. Fundamental rule

> [!danger] Exclusive classes
> A virtual mailbox domain must not also be listed in `mydestination` or `virtual_alias_domains`. We first determine the **server's role for this domain**, then choose the corresponding class.

This classification then allows Postfix to correctly select the transport and next-hop.

---

# 8. Minimal SMTP server without open relay

## 8.1. Basic example

Here is a pedagogical base for a server that receives `example.com` locally:

```ini
# Identité
myhostname = mail.example.com
mydomain = example.com
myorigin = $mydomain

# Interfaces
inet_interfaces = all
inet_protocols = all

# Domaines locaux
mydestination = $myhostname, $mydomain, localhost.$mydomain, localhost

# Réseaux autorisés à relayer sans SASL
mynetworks = 127.0.0.0/8 [::1]/128

# Pas de smarthost global
relayhost =

# Anti-open-relay
smtpd_relay_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    defer_unauth_destination

# TLS SMTP public : opportuniste
smtpd_tls_security_level = may
smtp_tls_security_level = may
```

> [!warning] `mynetworks`
> Any machine included in `mynetworks` can typically obtain relay privileges. Do not add a full LAN, Docker network, VPN, or cloud CIDR without understanding the exact effect.

## 8.2. `smtpd_relay_restrictions`

Relay protection should be easy to audit:

```ini
smtpd_relay_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    defer_unauth_destination
```

This means in substance:

1. explicitly allow our trusted networks;
2. allow SASL-authenticated users;
3. otherwise, only accept recipients for which this server is responsible.

We do not replace this logic with a long obscure sequence of restrictions copied from a forum.

## 8.3. Test for absence of open relay

From an unauthorized external machine:

```bash
swaks \
  --server mail.example.com \
  --from attacker@example.net \
  --to victim@example.org \
  --quit-after RCPT
```

If `example.org` is a third-party domain and we are not authenticated, the server must reject the relay.

We also test a genuinely local recipient to verify that reception hasn't been broken.

---

# 9. Port 25 and user submission

## 9.1. Why separate services

Public port 25:

- accepts unknown servers;
- cannot enforce user authentication;
- typically uses opportunistic TLS;
- applies Internet-oriented anti-abuse policies.

Port 587:

- targets our users/applications;
- requires SASL;
- can enforce TLS;
- allows relay after authentication;
- can apply different sender policies.

## 9.2. `master.cf` example for 587

```text
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_tls_auth_only=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o smtpd_recipient_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
```

The example must be adapted to our distribution and architecture. Verify the effective line with:

```bash
postconf -M submission/inet
```

## 9.3. Port 465

Port 465 uses implicit TLS. According to the `master.cf` provided by the distribution, the service may be named `submissions` or historically `smtps`.

The key point is:

```text
-o smtpd_tls_wrappermode=yes
```

Do not set `wrappermode` on port 25.

## 9.4. Check Ports

```bash
ss -ltnp | grep -E ':(25|465|587)\b'
```

Then:

```bash
openssl s_client -starttls smtp -connect mail.example.com:587 -servername mail.example.com
```

For port 465:

```bash
openssl s_client -connect mail.example.com:465 -servername mail.example.com
```

---

# 10. SASL with Dovecot

Postfix does not implement the SASL authentication mechanism itself; it relies on a backend, such as Dovecot or Cyrus SASL on the server side.

## 10.1. Dovecot Socket

In Dovecot, a classic example is:

```text
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
```

Then in Postfix:

```ini
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_security_options = noanonymous
```

The notation `private/auth` is relative to the `queue_directory`, usually `/var/spool/postfix`, and works even when some services are chrooted.

## 10.2. Enable AUTH Only Where Needed

Our preference is to enable:

```ini
smtpd_sasl_auth_enable = yes
```

as a service override for `submission`, rather than offering AUTH indiscriminately on all `smtpd`.

## 10.3. Test

```bash
swaks \
  --server mail.example.com:587 \
  --tls \
  --auth LOGIN \
  --auth-user alice@example.com \
  --auth-password 'MOT_DE_PASSE_DE_TEST' \
  --from alice@example.com \
  --to recipient@example.net
```

Avoid putting a real password in the shell history. For serious testing, use an input method or an appropriate temporary secret.

## 10.4. Control the Authenticated Sender

Authentication does not necessarily mean a user should be able to claim any address.

For a multi-user platform, we can use mechanisms such as:

```ini
smtpd_sender_login_maps = ...
smtpd_sender_restrictions = reject_sender_login_mismatch
```

The table must reflect the actual policy of authorized identities.

---

# 11. Use an Authenticated Relayhost

A server does not necessarily send directly to MXs; it may forward all mail to a smarthost.

## 11.1. Configuration

```ini
relayhost = [smtp.provider.example]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = lmdb:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_security_level = encrypt
smtp_tls_CApath = /etc/ssl/certs
```

In `/etc/postfix/sasl_passwd`:

```text
[smtp.provider.example]:587 login@example.com:mot-de-passe
```

Then:

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap lmdb:/etc/postfix/sasl_passwd
sudo postfix check
sudo postfix reload
```

> [!note] Table Type
> `lmdb:` is just a modern example. First check `postconf -m`. On older installations, you will often encounter `hash:`. Postfix 3.11 accompanies the migration of environments where Berkeley DB is disappearing.

## 11.2. Brackets Around the Relayhost

```ini
relayhost = [smtp.provider.example]:587
```

Brackets require using the hostname directly as the next-hop instead of performing the normal MX lookup for the domain.

## 11.3. Do Not Set `smtp_tls_security_level = encrypt` Everywhere

For a controlled smarthost, enforcing TLS makes sense. For direct delivery to the **entire Internet**, a global `encrypt` setting may prevent delivery to domains where the remote server does not properly offer STARTTLS.

The common value for public Internet remains:

```ini
smtp_tls_security_level = may
```

with stricter policies applied where we can guarantee them.

---

# 12. Incoming and Outgoing TLS

## 12.1. Incoming TLS on Port 25

Example:

```ini
smtpd_tls_security_level = may
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.example.com/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.example.com/privkey.pem
```

The certificate must match the name presented by the server.

Test:

```bash
openssl s_client \
  -starttls smtp \
  -connect mail.example.com:25 \
  -servername mail.example.com
```

## 12.2. TLS on Port 587

Submission is a different context:

```text
-o smtpd_tls_security_level=encrypt
```

Here, the client is under our control, and we can require TLS before AUTH.

## 12.3. Opportunistic Outgoing TLS

```ini
smtp_tls_security_level = may
```

The Postfix client attempts STARTTLS when available but may deliver in plaintext if the remote server does not offer it.

This behavior is intentional for SMTP compatibility across the Internet. **Opportunistic TLS encrypts without necessarily authenticating the remote server.**

## 12.4. Do Not Re-invent Cipher Lists Without Need

With Postfix, OpenSSL, and a maintained distribution, modern defaults are often safer than an old cipher list like `!SSLv3`, `!RC4`, `HIGH:!aNULL` copied ten years ago.

We explicitly set protocols and ciphers only when:

- security policy requires it;
- we understand the interoperability impact;
- we test with the TLS library actually installed.

---

# 13. Advanced TLS Policies

## 13.1. `smtp_tls_policy_maps`

We can apply a policy per destination:

```ini
smtp_tls_policy_maps = lmdb:/etc/postfix/tls_policy
```

Conceptual examples:

```text
example.net              encrypt
[mail.partner.test]:25   secure match=nexthop
```

Then:

```bash
sudo postmap lmdb:/etc/postfix/tls_policy
sudo postfix reload
```

Common levels include, among others:

- `none`;
- `may`;
- `encrypt`;
- `dane`;
- `dane-only`;
- `fingerprint`;
- `verify`;
- `secure`.

They do not all have the same authentication semantics. Let's read `TLS_README` before choosing a level other than `may` or `encrypt`.

## 13.2. DANE

Postfix can use DANE/TLSA to authenticate remote servers when the DNS chain is validated by DNSSEC.

Typical prerequisites:

```ini
smtp_dns_support_level = dnssec
smtp_tls_security_level = dane
```

but the result is only reliable if the resolver used actually validates DNSSEC and if the system configuration is correct.

Therefore, DANE is not simply about publishing a TLSA record.

## 13.3. MTA-STS

MTA-STS provides an HTTPS policy indicating which MXs are authorized and that TLS must be used. Postfix can integrate with **external MTA-STS plugins/resolvers** through its TLS policy mechanisms.

Postfix 3.11 has enhanced integration with these plugins through the control of STS policy MX patterns.

Do not confuse:

- DANE: rooted in DNSSEC/TLSA;
- MTA-STS: policy published via DNS + HTTPS;
- TLS-RPT: TLS failure reports;
- Opportunistic TLS: simple STARTTLS attempt without a strong external policy.

## 13.4. REQUIRETLS

Postfix 3.11 introduces SMTP support for **REQUIRETLS** (RFC 8689). This extension allows expressing that a message must be transmitted with the TLS guarantees defined by the protocol.

REQUIRETLS is an end-to-end transport feature between compatible relays; it does not replace DKIM, DMARC, or content encryption such as OpenPGP or S/MIME.

---

# 14. Local Storage, Dovecot, and LMTP

## 14.1. Simple Local Delivery in Maildir

For UNIX accounts:

```ini
home_mailbox = Maildir/
```

Postfix then typically delivers to:

```text
/home/alice/Maildir/
```

We can verify:

```bash
postconf home_mailbox mailbox_command
```

## 14.2. Dovecot for IMAP

Dovecot exposes mailboxes to clients and can use Maildir.

An older Dovecot 2.x configuration might contain:

```text
mail_location = maildir:~/Maildir
```

The exact syntax depends on the Dovecot version. We consult its documentation rather than assuming this line remains identical across all generations.

## 14.3. Why LMTP Is Interesting

Instead of having Postfix write directly to storage, we can delegate final delivery to Dovecot:

```text
Postfix -> LMTP -> Dovecot -> stockage
```

Advantages:

- Dovecot manages quotas and delivery rules;
- only one layer knows precisely the mailbox backend;
- Postfix remains focused on SMTP and routing.

## 14.4. LMTP Socket Example

On Dovecot side:

```text
service lmtp {
  unix_listener /var/spool/postfix/private/dovecot-lmtp {
    mode = 0600
    user = postfix
    group = postfix
  }
}
```

On Postfix side:

```ini
virtual_transport = lmtp:unix:private/dovecot-lmtp
```

Exact permissions and paths depend on our user model and distribution.

---

# 15. Hosting Virtual Domains

## 15.1. Why Virtual Users

On a mail hosting server, it is generally not desirable to create a UNIX account for every email address.

We then use:

- `virtual_mailbox_domains`;
- `virtual_mailbox_maps`;
- optionally `virtual_alias_maps`;
- an LMTP transport to Dovecot;
- an identity source such as LDAP, SQL, or file depending on scale.

## 15.2. Conceptual Example

```ini
virtual_mailbox_domains = example.net, example.org
virtual_mailbox_maps = lmdb:/etc/postfix/vmailbox
virtual_alias_maps = lmdb:/etc/postfix/virtual
virtual_transport = lmtp:unix:private/dovecot-lmtp
```

`/etc/postfix/vmailbox` is used here to indicate known recipients:

```text
alice@example.net    OK
bob@example.org      OK
```

The exact result of the table depends on the transport used. With an external storage service, it often serves mainly to validate recipient existence.

## 15.3. Reject Unknown Recipients During SMTP

We prefer:

```text
client -> RCPT TO inconnu -> 550 utilisateur inconnu
```

rather than:

```text
client -> message accepté -> bounce généré plus tard
```

The second behavior encourages **backscatter**, especially when the envelope sender has been spoofed.

## 15.4. Catch-all

A catch-all address may seem convenient:

```text
@example.net    catchall@example.net
```

but it also receives all spam sent to non-existent addresses. In most modern deployments, we prefer explicitly validated recipients.

---

# 16. Aliases, Canonical Maps, and Transport Maps

## 16.1. Local Aliases

`/etc/aliases`:

```text
postmaster: alice
abuse: alice
root: alice
```

Then:

```bash
sudo newaliases
```

`postmaster` must be operational on a mail domain. `abuse` is also strongly recommended for operations and reputation procedures.

## 16.2. Virtual aliases

```ini
virtual_alias_maps = lmdb:/etc/postfix/virtual
```

```text
contact@example.com   alice@example.net
sales@example.com     bob@example.net, carol@example.net
```

After modifying an indexed table:

```bash
sudo postmap lmdb:/etc/postfix/virtual
```

## 16.3. Canonical maps

Canonical tables rewrite addresses:

```ini
sender_canonical_maps = regexp:/etc/postfix/sender_canonical
recipient_canonical_maps = regexp:/etc/postfix/recipient_canonical
```

A `regexp:` table is read directly; there is no indexed base to generate with `postmap`.

Example:

```text
/^root@.*$/   admin@example.com
```

Global rewrites can have subtle effects on envelopes, bounces, and signatures. We use them sparingly.

## 16.4. Transport maps

```ini
transport_maps = lmdb:/etc/postfix/transport
```

Example:

```text
partner.example    smtp:[mail.partner.example]:25
legacy.example     relay:[gateway.internal]:2525
```

Then:

```bash
sudo postmap lmdb:/etc/postfix/transport
sudo postfix reload
```

A `transport_map` allows overriding the transport and/or next-hop determined by the domain class.

---

# 17. Postfix Tables and Migration from Berkeley DB

## 17.1. Table Types

Postfix can use different backends:

```bash
postconf -m
```

We may encounter:

```text
btree
cdb
cidr
environ
fail
hash
inline
internal
ldap
lmdb
mysql
pgsql
pcre
proxy
regexp
socketmap
static
texthash
unix
```

The list depends on the compilation and installed packages.

## 17.2. Table Source and Indexed Base

With an indexed backend:

```bash
sudo postmap lmdb:/etc/postfix/virtual
```

Then query:

```bash
postmap -q alice@example.com lmdb:/etc/postfix/virtual
```

For a `regexp:` or `pcre:` table, we normally do not run `postmap` to produce a base file.

## 17.3. Gradual Retirement of Berkeley DB

Postfix 3.11 responds to the removal of Berkeley DB in some distributions. In these environments, `hash:` and `btree:` maps may no longer be available and must migrate to `lmdb:` or `cdb:` as needed.

Before migration:

```bash
postconf -m
postconf default_database_type
postconf -n | grep -E '(^|[ =])(hash|btree):'
```

Upstream provides `NON_BERKELEYDB_README` to guide this migration.

> [!danger] Portability
> Do not build automation that assumes `hash:` exists everywhere. Ask the machine what it supports.

## 17.4. Secret Permissions

A map containing SMTP passwords, API keys, or credentials must be protected:

```bash
sudo chown root:root /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd
```

We should also consider the base file generated by `postmap`.

---

# 18. SPF

## 18.1. What SPF Authenticates

SPF authorizes sending infrastructure for a domain used in the SMTP envelope, primarily `MAIL FROM`.

Example DNS:

```dns
example.com. IN TXT "v=spf1 ip4:192.0.2.25 ip6:2001:db8::25 -all"
```

We publish SPF as **TXT** records. The old DNS type `SPF` is no longer used.

## 18.2. Common Mechanisms

- `ip4:`;
- `ip6:`;
- `a`;
- `mx`;
- `include:`;
- `exists:`;
- `redirect=`;
- `all`.

Qualifiers:

- `+` pass;
- `-` fail;
- `~` softfail;
- `?` neutral.

## 18.3. DNS Lookup Limit

SPF limits the number of mechanisms/modifiers that trigger DNS lookups. A policy consisting of a chain of `include:` mechanisms may become invalid even if its chain appears syntactically correct.

We must not only do:

```bash
dig TXT example.com +short
```

We must also understand what `include`, `a`, and `mx` actually resolve.

## 18.4. Single SPF Record

Two different TXT records starting with `v=spf1` for the same name do not represent cumulative policies: this produces an SPF error.

Consolidate all authorized sources into a single policy.

## 18.5. Incoming SPF with Postfix

Postfix knows how to delegate a decision to a **policy service**. Depending on the distribution, we can use a separate SPF daemon, then call it with a restriction like:

```ini
check_policy_service unix:private/policyd-spf
```

The path and name of the service depend on the chosen package.

Postfix is not intended to reimplement all authentication standards in `smtpd`; instead, it exposes interfaces for policy delegation and Milter.

---

# 19. DKIM

## 19.1. Principle

DKIM adds a signature to the message:

```text
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=2026a; ...
```

The recipient retrieves the public key at:

```text
2026a._domainkey.example.com
```

The sending server retains the private key.

The **selector** allows:

- rotating keys;
- using multiple providers;
- separating streams;
- replacing a key without changing the domain DKIM principle.

## 19.2. OpenDKIM as Milter

A common integration remains:

```text
Postfix -> Milter -> OpenDKIM
```

Other stacks, such as Rspamd, can handle DKIM signing and/or verification. The key Postfix point to remember is the Milter interface.

## 19.3. Generate an OpenDKIM Key

Example:

```bash
sudo install -d -m 0750 -o root -g opendkim /etc/opendkim/keys/example.com
cd /etc/opendkim/keys/example.com
sudo opendkim-genkey -b 2048 -s 2026a -d example.com
sudo chown root:opendkim 2026a.private
sudo chmod 0640 2026a.private
```

We publish the proposed DNS content from the `.txt` file, adapting it to our DNS provider's interface.

## 19.4. KeyTable and SigningTable

Multi-domain example:

```text
# /etc/opendkim/KeyTable
2026a._domainkey.example.com example.com:2026a:/etc/opendkim/keys/example.com/2026a.private
```

```text
# /etc/opendkim/SigningTable
*@example.com 2026a._domainkey.example.com
```

And a suitable list of internal hosts according to the architecture.

## 19.5. Connect Postfix to the Milter

Local socket example:

```ini
smtpd_milters = inet:127.0.0.1:8891
non_smtpd_milters = inet:127.0.0.1:8891
milter_protocol = 6
```

For `milter_default_action`, we consciously choose the strategy:

- `accept`: fail-open, the mail continues without the filter;
- `tempfail`: a filter failure causes a temporary failure;
- modern Postfix versions also offer a `shutdown` action, which became the default in Postfix 3.11 to improve handling of certain Milter errors.

For an indispensable DKIM signature on outgoing messages, silently sending without a signature may be less desirable than a temporary `4xx` error.

## 19.6. Test the Key

```bash
opendkim-testkey -d example.com -s 2026a -vvv
```

Then:

```bash
dig TXT 2026a._domainkey.example.com +short
```

The message `key OK` confirms that the key retrieved from DNS matches the test.

## 19.7. Rotation

A simple rotation:

1. generate the selector `2026b`;
2. publish its public key;
3. wait for propagation;
4. switch the signature to `2026b`;
5. verify real messages;
6. keep the old DNS key long enough to verify messages already in transit;
7. remove the old selector later.

---

# 20. DMARC

## 20.1. What DMARC Adds

DMARC links SPF and DKIM to the domain visible in the header:

```text
From: Service <newsletter@example.com>
```

To pass DMARC, at least one mechanism must succeed **and align** with this domain:

```text
DKIM PASS + alignement
OU
SPF PASS + alignement
```

## 20.2. Example

```dns
_dmarc.example.com. IN TXT "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```

A cautious progression:

```text
p=none -> observation
p=quarantine -> enforcement partiel
p=reject -> politique stricte
```

Do not switch to `reject` before inventorying the actual sending sources: business applications, marketing tools, billing, monitoring, tickets, printers, cloud services, etc.

## 20.3. Strict or Relaxed Alignment

- `adkim=r`: relaxed DKIM alignment;
- `adkim=s`: strict;
- `aspf=r`: relaxed SPF alignment;
- `aspf=s`: strict.

Strict mode is not automatically "better": it can break legitimate flows if our architecture uses subdomains or different third-party providers.

## 20.4. Reports

`rua=` specifies the aggregated report address:

```text
rua=mailto:dmarc-reports@example.com
```

Reports are most useful when aggregated and automatically analyzed.

## 20.5. Incoming DMARC

Verifying DMARC on received messages requires an external component, such as a Milter or an antispam platform. Publishing our own DMARC record is not sufficient to verify others' DMARC.

---

# 21. Filters, Milters, and Policy Services

## 21.1. Three Integration Families

Postfix can delegate to several types of mechanisms:

1. **SMTP restrictions** in `smtpd_*_restrictions`;
2. **Policy service**: lightweight external decision based on SMTP attributes;
3. **Milter / content filter**: richer inspection of events and content.

## 21.2. Policy Service

The service receives attributes such as:

- client IP;
- HELO;
- sender;
- recipient;
- SASL information;
- TLS information.

It returns a Postfix decision: accept, reject, defer, dunno, etc.

Use cases:

- SPF;
- quotas or sending policies;
- business rules;
- greylisting.

## 21.3. Milter

The Milter protocol allows an external service to intervene at multiple SMTP stages and on content.

Use cases:

- DKIM;
- DMARC;
- antispam;
- antivirus;
- header addition/removal.

## 21.4. `header_checks` and `body_checks`

Postfix also offers pattern-based checks:

```ini
header_checks = regexp:/etc/postfix/header_checks
```

They suit simple, deterministic rules but do not replace a MIME engine, antivirus, or modern antispam.

A regular expression applied to the raw stream does not have the same understanding as a MIME parser.

# 22. Securing a Server Exposed to the Internet

## 22.1. Update Before Hardening

In 2026, several Postfix patches addressed denial-of-service issues, memory reads, and policy bypasses. A sophisticated configuration on an unmaintained branch is not a security strategy.

First line of defense:

```bash
sudo apt update
sudo apt upgrade
```

with an update policy appropriate for the production system.

## 22.2. SMTP Smuggling and Line Endings

**SMTP smuggling** attacks exploit discrepancies in line ending and DATA termination interpretation between relays.

Modern versions include protections, but we must verify that our version has the appropriate patches. Upstream documentation notably covers:

```ini
smtpd_forbid_bare_newline = normalize
```

for affected versions, with possible exclusions for explicitly trusted clients.

On recent versions, several protections have evolved toward safer defaults. We do not copy a 2023 workaround without verifying what our 2026 version does.

## 22.3. Do Not Expose Trusted Commands

Mechanisms like `XCLIENT` or `XFORWARD` are used in trusted proxy/MTA architectures. We do not make them accessible to the Internet without restrictions.

## 22.4. `postscreen`

`postscreen` can filter SMTP connections on **port 25** before engaging a full `smtpd`.

It can notably combine:

- behavioral tests;
- DNS lists;
- client cache;
- limitation of certain automated loads.

It should not be placed in front of the authenticated submission service: user traffic on 587/465 has a different trust model.

## 22.5. DNSBL

A DNSBL can be used via Postfix restrictions, but a single poorly chosen list can cause massive false positives.

We must understand:

- the list's policy;
- its removal mechanism;
- the meaning of its response codes;
- its operational status;
- the legal and business implications.

## 22.6. Resource Limits and Protections

Examples of parameters to know:

```bash
postconf \
  message_size_limit \
  mailbox_size_limit \
  smtpd_client_connection_count_limit \
  smtpd_client_connection_rate_limit \
  smtpd_recipient_limit
```

We adapt values to actual load. A limit is not a substitute for an SMTP reverse proxy, antispam, or network protection when volume becomes hostile.

## 22.7. Principle of Least Trust

- minimal `mynetworks`;
- secrets readable only by necessary accounts;
- privileged UNIX sockets for sensitive local exchanges;
- no password in `main.cf` if a protected map suffices;
- no administrative service accidentally exposed;
- firewall consistent with actually required ports;
- queue and log monitoring.

---

# 23. Queue

## 23.1. Display the Queue

```bash
postqueue -p
```

or:

```bash
mailq
```

Postfix can also expose the queue in JSON:

```bash
postqueue -j
```

Very useful with `jq`:

```bash
postqueue -j | jq .
```

## 23.2. Inspect a Message

If the ID is `3F4A212345`:

```bash
postcat -q 3F4A212345
```

We can see:

- envelope;
- headers;
- content;
- queue metadata.

Do not publish this raw result without removing addresses, identifiers, or confidential content.

## 23.3. Force a Retry

```bash
sudo postqueue -f
```

This triggers a new attempt, but obviously does not fix the root cause of recurring failures.

## 23.4. Hold

```bash
sudo postsuper -h 3F4A212345
```

Release:

```bash
sudo postsuper -H 3F4A212345
```

## 23.5. Requeue

```bash
sudo postsuper -r 3F4A212345
```

Requeuing processes the message through processing stages again; use it consciously after configuration changes.

## 23.6. Delete

```bash
sudo postsuper -d 3F4A212345
```

> [!danger] Destruction
> Variants with `ALL` can delete a very large number of messages. We list and back up the affected IDs before any bulk operation.

## 23.7. `qshape`

`qshape` allows observing the age and distribution of messages by destination. A growing queue is not just a number: its **shape** indicates whether a particular domain, DNS resolution, connectivity, or reputation is causing the accumulation.

---

# 24. Logs, observability, and audit

## 24.1. Where are the logs?

According to the distribution:

```bash
journalctl -u postfix
```

and/or:

```bash
/var/log/mail.log
```

Do not assume `/var/log/mail.log` exists: some installations primarily use journald or a different rsyslog configuration.

## 24.2. Live monitoring

```bash
journalctl -fu postfix
```

or:

```bash
tail -f /var/log/mail.log
```

## 24.3. Tracking a Queue ID

```bash
grep '3F4A212345' /var/log/mail.log
```

A single message can produce multiple lines: reception, cleanup, qmgr, SMTP attempt, delay, success, queue removal.

## 24.4. Basic audit

```bash
postconf -n
postconf -M
postconf -m
postfix check
ss -ltnp | grep -E ':(25|465|587)\b'
postqueue -p
```

## 24.5. Essential parameters to display together

```bash
postconf \
  mail_version \
  compatibility_level \
  myhostname \
  mydomain \
  myorigin \
  mydestination \
  mynetworks \
  relay_domains \
  virtual_alias_domains \
  virtual_mailbox_domains \
  relayhost \
  inet_interfaces \
  inet_protocols \
  smtpd_relay_restrictions
```

## 24.6. TLS

```bash
postconf -n | grep -E '(^|_)tls|tls_'
```

Then perform active tests:

```bash
openssl s_client -starttls smtp -connect mail.example.com:25 -servername mail.example.com
```

## 24.7. DNS

```bash
dig MX example.com +short
dig A mail.example.com +short
dig AAAA mail.example.com +short
dig -x 192.0.2.25 +short
dig TXT example.com +short
dig TXT _dmarc.example.com +short
dig TXT 2026a._domainkey.example.com +short
```

## 24.8. SMTP with `swaks`

Minimal test:

```bash
swaks --server mail.example.com --to postmaster@example.com
```

Test STARTTLS:

```bash
swaks --server mail.example.com --tls --to postmaster@example.com
```

Test only up to RCPT:

```bash
swaks --server mail.example.com --to postmaster@example.com --quit-after RCPT
```

---

# 25. Diagnostic methodology

Troubleshooting SMTP becomes much simpler with a fixed method.

## 25.1. Step 1 — define the flow direction

Question:

```text
entrant ? sortant ? soumission ? livraison locale ? relayhost ?
```

Without this, we risk analyzing `smtpd_*` when the problem is in the client `smtp(8)`.

## 25.2. Step 2 — gather the facts

```bash
postconf mail_version
postconf -n
postconf -M
postqueue -p
journalctl -u postfix -n 200 --no-pager
```

## 25.3. Step 3 — identify the Queue ID

In the logs:

```text
postfix/qmgr[...]: 3F4A212345: from=<...>, size=..., nrcpt=1
```

Then:

```bash
journalctl -u postfix | grep 3F4A212345
```

## 25.4. Step 4 — read the remote SMTP code

Example:

```text
status=deferred (host mx.example.net[203.0.113.50] said:
451 4.7.1 Try again later)
```

The text in parentheses often contains the actionable cause.

## 25.5. Step 5 — verify the relevant layer

### DNS

```bash
dig MX destination.example
```

### TCP

```bash
nc -vz mx.destination.example 25
```

### SMTP/TLS

```bash
openssl s_client -starttls smtp -connect mx.destination.example:25 -servername mx.destination.example
```

### Outgoing authentication to smarthost

```bash
postconf relayhost smtp_sasl_auth_enable smtp_sasl_password_maps smtp_tls_security_level
```

### Local routing

```bash
postconf mydestination virtual_mailbox_domains virtual_alias_domains relay_domains transport_maps
```

## 25.6. Step 6 — fix and test a single case

Avoid simultaneously:

- changing DNS;
- changing TLS;
- changing DKIM;
- clearing the queue;
- modifying restrictions.

Otherwise, we won't know which change actually resolved the issue.

---

# 26. Deliverability

**Deliverability** is not the same as SMTP validity.

A message can be technically accepted and then classified as spam. Conversely, a server can be perfectly configured but blocked due to historical IP reputation issues.

## 26.1. Identity checklist

- Stable FQDN;
- Correct A/AAAA records;
- Consistent PTR;
- Correct MX;
- Consistent HELO/EHLO;
- Valid SPF;
- Valid DKIM;
- Aligned DMARC;
- Functional TLS;
- Operational `postmaster` and `abuse` addresses.

## 26.2. Reputation

Providers also evaluate:

- IP history;
- Volume and volume fluctuations;
- User complaints;
- Invalid recipient rate;
- Content and URLs;
- Behavior regarding bounces;
- Blacklists;
- Domain reputation;
- Quality of consent for bulk sending.

No line in `main.cf` can instantly "fix" a degraded reputation.

## 26.3. Verify a message actually received

In Gmail, Outlook, or another provider, inspect the full headers.

We specifically look for:

```text
Authentication-Results:
    spf=pass ...
    dkim=pass ...
    dmarc=pass ...
```

This validates the chain as the recipient actually observed it.

## 26.4. Watch out for IPv6

If Postfix chooses an IPv6 outbound but:

- IPv6 PTR is missing;
- SPF does not allow IPv6;
- IPv6 network is unstable;
- IPv6 reputation is poor;

we may experience different behavior than IPv4.

Do not disable IPv6 as a first reflex: first fix identity and connectivity. If the infrastructure genuinely cannot handle it, network policies must be consistent with that choice.

## 26.5. Forwarding and DMARC

Forwarding can break SPF because the forwarding server becomes the new sending IP. DKIM may survive if the message is not modified in a way incompatible with the signature.

ARC can forward authentication results through certain intermediaries, but it is not a universal "DMARC pass-through."

---

# 27. Practical Case: Microsoft S3140 Block

Example response:

```text
550 5.7.1 Unfortunately, messages from [192.0.2.25] weren't sent.
Please contact your Internet service provider since part of their network
is on our block list (S3140).
```

If the rejection occurs in response to `MAIL FROM`, the remote server has not yet received the message content transmitted after `DATA`.

It has therefore not yet been able to evaluate the DKIM signature of this message.

This does not mean DKIM is useless; it means that **the immediate cause of this specific rejection lies earlier in the transaction**.

Diagnostic order:

1. check for compromise or open relay;
2. verify the actual IP being used;
3. verify PTR, A/AAAA, and HELO;
4. verify SPF;
5. verify DKIM and DMARC with a provider that accepts the mail;
6. verify reputation and Microsoft tools;
7. follow Microsoft's Sender Support procedure when necessary;
8. contact the hosting provider if the block targets a network block over which we do not control the overall reputation.

Microsoft SNDS is useful for IPs we manage:

```text
https://substrate.office.com/ip-domain-management-snds/SNDS
```

Provider portal URLs sometimes change; if an old link redirects or disappears, search for the current official portal rather than using a third-party clone.

---

# 28. Typical Architectures

## 28.1. Local Machine Sending via a Smarthost

Goal: no Internet reception.

```text
application -> Postfix local -> smtp.provider.example:587 -> Internet
```

Principles:

```ini
inet_interfaces = loopback-only
mydestination =
relayhost = [smtp.provider.example]:587
smtp_sasl_auth_enable = yes
smtp_tls_security_level = encrypt
```

Highly suitable for an application that wants a reliable local queue without leveraging a full public MTA.

## 28.2. Public Reception MTA

```text
Internet :25 -> Postfix -> filtre -> Dovecot LMTP -> boîtes
```

To add:

- MX/PTR;
- known recipients;
- TLS;
- antispam;
- incoming SPF/DKIM/DMARC according to policy;
- queue monitoring.

## 28.3. Full User Server

```text
                    +--> Dovecot IMAP :993 --> MUA
                    |
Internet :25 -> Postfix -> LMTP -> stockage
                    ^
                    |
MUA :587/465 -> Postfix submission + SASL
```

Reception between MTA and user submission remain two distinct services.

## 28.4. Internal Relay

```text
applications internes -> Postfix relay -> Internet / smarthost
```

Here, `mynetworks` can allow internal subnets **only if** the network boundary is truly controlled. On cloud or shared networks, explicit authentication is often preferable.

## 28.5. Multi-Domain Virtual

```text
Internet
  |
  v
Postfix
  |  virtual_mailbox_domains
  |  virtual_mailbox_maps -> SQL/LDAP
  v
Dovecot LMTP
  |
  v
stockage de boîtes virtuelles
```

This architecture avoids having a UNIX account per mailbox.

---

# 29. Practical Labs

## Lab 1 — Identify an Installation

Goal: make no changes.

```bash
postconf mail_version
postconf compatibility_level
postconf -n
postconf -M
postconf -m
postconf -a
postconf -A
postqueue -p
ss -ltnp | grep -E ':(25|465|587)\b'
```

Questions:

1. which service listens on port 25?
2. does a service on port 587 exist?
3. which domains are local?
4. is a relayhost configured?
5. which map backend is available?
6. is SASL Dovecot supported?

## Lab 2 — Local Server Only

Install Postfix on a lab VM and limit listening:

```ini
inet_interfaces = loopback-only
mydestination = $myhostname, localhost.$mydomain, localhost
```

Then:

```bash
sudo postfix check
sudo postfix reload
ss -ltnp | grep ':25'
```

Inject locally:

```bash
printf 'Sujet de test\n' | mail -s 'Postfix local' root
```

Observe the queue and logs.

## Lab 3 — Test the Protocol

With `swaks`:

```bash
swaks --server 127.0.0.1 --to root@localhost
```

Then detail in logs:

```bash
journalctl -u postfix -n 100 --no-pager
```

Identify the Queue ID.

## Lab 4 — Create an Alias

```text
# /etc/aliases
postmaster: root
abuse: root
```

```bash
sudo newaliases
```

Test:

```bash
swaks --server 127.0.0.1 --to postmaster@localhost
```

## Lab 5 — Virtual Table

Choose a genuinely available backend:

```bash
postconf -m | grep -E '^(lmdb|hash)$'
```

Example LMDB:

```text
# /etc/postfix/virtual
contact@example.test alice@localhost
```

```bash
sudo postmap lmdb:/etc/postfix/virtual
postmap -q contact@example.test lmdb:/etc/postfix/virtual
```

We do not activate the domain in production during this lab; the goal is to understand how a map works.

## Lab 6 — DNS Audit of a Real Domain

```bash
dig MX example.com +short
dig A mail.example.com +short
dig AAAA mail.example.com +short
dig -x IP +short
dig TXT example.com +short
dig TXT _dmarc.example.com +short
```

Then build a table:

| Item | Expected | Observed | OK? |
|---|---|---|---|
| MX | mail.example.com | ... | ... |
| A | public IP | ... | ... |
| PTR | mail.example.com | ... | ... |
| SPF | authorized source | ... | ... |
| DKIM | selector present | ... | ... |
| DMARC | published policy | ... | ... |

## Lab 7 — TLS Audit

```bash
openssl s_client \
  -starttls smtp \
  -connect mail.example.com:25 \
  -servername mail.example.com
```

Questions:

- is the certificate expired?
- does the SAN include the FQDN?
- is the chain valid?
- is STARTTLS advertised?

## Lab 8 — Open Relay

From an IP not in `mynetworks`:

```bash
swaks \
  --server mail.example.com \
  --from outsider@example.net \
  --to thirdparty@example.org \
  --quit-after RCPT
```

Unauthenticated relay must be rejected.

## Lab 9 — Deferred Queue

On a lab, cause a temporarily unreachable destination then:

```bash
postqueue -p
postqueue -j | jq .
postcat -q QUEUE_ID
```

After correction:

```bash
sudo postqueue -f
```

Let's observe the transition up to `status=sent`.

## TP 10 — Authenticated Submission

Objective: obtain:

```text
MUA -> TLS -> AUTH -> Postfix :587 -> queue -> sortie SMTP
```

Let's verify successively:

1. Dovecot SASL socket;
2. `postconf -a`;
3. `submission` service in `master.cf`;
4. certificate;
5. authentication;
6. relay authorization;
7. sender identity;
8. DKIM on outgoing messages.

---

# 30. Production Checklist

## 30.1. System

- [ ] OS maintained;
- [ ] Postfix on a supported branch or package;
- [ ] Security updates applied;
- [ ] System time synchronized;
- [ ] Firewall documented;
- [ ] Backup of `/etc/postfix` and secrets;
- [ ] Restoration procedure tested.

## 30.2. Identity

- [ ] `myhostname` = public FQDN consistent;
- [ ] Correct A/AAAA records;
- [ ] Correct PTR record;
- [ ] Correct MX record;
- [ ] Consistent HELO/EHLO;
- [ ] IPv6 operational or not published.

## 30.3. Relay

- [ ] `mynetworks` minimal;
- [ ] `smtpd_relay_restrictions` explicit;
- [ ] Open relay test from outside;
- [ ] Unknown recipients properly rejected;
- [ ] No unintended catch-all.

## 30.4. Submission

- [ ] Port 587 and/or 465 distinct from 25;
- [ ] TLS enforced;
- [ ] SASL active;
- [ ] Secrets protected;
- [ ] Sender identity limited if necessary;
- [ ] Logs separable via `syslog_name`.

## 30.5. TLS

- [ ] Valid certificate;
- [ ] Automatic renewal monitored;
- [ ] STARTTLS tested on 25;
- [ ] TLS required on submission;
- [ ] `smtp_tls_security_level` consistent with direct-MX or smarthost;
- [ ] DANE/MTA-STS policies tested if used.

## 30.6. Domain Authentication

- [ ] Unique and valid SPF;
- [ ] SPF lookups controlled;
- [ ] DKIM 2048 bits or current cryptographic policy;
- [ ] Private key protected;
- [ ] Selector documented and rotation planned;
- [ ] DMARC deployed progressively;
- [ ] DMARC reports actually read.

## 30.7. Operations

- [ ] `postmaster` working;
- [ ] `abuse` working;
- [ ] Queue monitoring;
- [ ] Alerts on deferred volume;
- [ ] Centralized logs or retained sufficiently;
- [ ] Periodic deliverability test;
- [ ] Procedure in case of compromise;
- [ ] Procedure for rotating secrets and keys.

---

# Key Commands to Remember

## Configuration

```bash
postconf -n
postconf -d nom_parametre
postconf nom_parametre
postconf -M
postconf -m
postconf -a
postconf -A
postfix check
postfix reload
```

## Service

```bash
systemctl status postfix --no-pager
journalctl -u postfix -n 100 --no-pager
journalctl -fu postfix
ss -ltnp | grep -E ':(25|465|587)\b'
```

## Queue

```bash
postqueue -p
postqueue -j
postcat -q QUEUE_ID
postqueue -f
postsuper -h QUEUE_ID
postsuper -H QUEUE_ID
postsuper -r QUEUE_ID
postsuper -d QUEUE_ID
```

## Maps

```bash
postmap lmdb:/etc/postfix/virtual
postmap -q cle lmdb:/etc/postfix/virtual
newaliases
```

## DNS

```bash
dig MX example.com +short
dig A mail.example.com +short
dig AAAA mail.example.com +short
dig -x IP +short
dig TXT example.com +short
dig TXT _dmarc.example.com +short
dig TXT SELECTOR._domainkey.example.com +short
```

## SMTP/TLS

```bash
swaks --server mail.example.com --to postmaster@example.com
openssl s_client -starttls smtp -connect mail.example.com:25 -servername mail.example.com
```

---

# Common Errors

## "Relay access denied"

Possible causes:

- We're actually trying to relay without authorization;
- The local domain is in the wrong class;
- `virtual_mailbox_domains` or `relay_domains` missing;
- User not authenticated;
- A map doesn't contain the expected domain/recipient.

## "Mail for ... loops back to myself"

The server considers the domain or next-hop as itself but doesn't know how to properly complete delivery.

Let's audit:

```bash
postconf mydestination virtual_alias_domains virtual_mailbox_domains relay_domains transport_maps relayhost
```

## "SASL authentication failed"

Let's verify:

```bash
postconf -a
postconf smtpd_sasl_type smtpd_sasl_path
ls -l /var/spool/postfix/private/auth
journalctl -u dovecot -n 100 --no-pager
journalctl -u postfix -n 100 --no-pager
```

## "Connection timed out" to port 25

Possibilities:

- Local firewall;
- Cloud security group;
- ISP blocking port 25;
- Cloud provider blocking outgoing SMTP;
- Broken IPv6 routing;
- Destination actually unavailable.

Test DNS, IPv4, IPv6, and TCP separately.

## DKIM "key not secure"

In some OpenDKIM tools, the "secure" mention may refer to DNSSEC validation of the response, not the cryptographic key length itself.

Read the full result and verify especially:

```text
key OK
```

as well as DNSSEC policy if you want to specifically benefit from DNSSEC.

## SPF PASS but DMARC FAIL

SPF can succeed on:

```text
MAIL FROM:<bounce@mailer.vendor.example>
```

while the visible field is:

```text
From: service@example.com
```

Without alignment, DMARC can fail despite `spf=pass`.

---

# References

## Official Postfix Documentation

- Main documentation: <https://www.postfix.org/documentation.html>
- `postconf(5)` parameters: <https://www.postfix.org/postconf.5.html>
- `postconf(1)` command: <https://www.postfix.org/postconf.1.html>
- Basic configuration: <https://www.postfix.org/BASIC_CONFIGURATION_README.html>
- SASL: <https://www.postfix.org/SASL_README.html>
- TLS: <https://www.postfix.org/TLS_README.html>
- Milter: <https://www.postfix.org/MILTER_README.html>
- Policy delegation: <https://www.postfix.org/SMTPD_POLICY_README.html>
- Virtual domains: <https://www.postfix.org/VIRTUAL_README.html>
- Address rewriting and classes: <https://www.postfix.org/ADDRESS_REWRITING_README.html>
- Debugging: <https://www.postfix.org/DEBUG_README.html>
- SMTP smuggling: <https://www.postfix.org/smtp-smuggling.html>
- Migration from Berkeley DB: <https://www.postfix.org/NON_BERKELEYDB_README.html>
- Announcements and versions: <https://www.postfix.org/announcements.html>

## Essential standards

- RFC 5321 — SMTP
- RFC 6409 — Message Submission
- RFC 8314 — TLS for submission and access
- RFC 7208 — SPF
- RFC 6376 — DKIM
- RFC 7489 — DMARC
- RFC 7672 — DANE for SMTP
- RFC 8461 — MTA-STS
- RFC 8460 — SMTP TLS Reporting
- RFC 8689 — REQUIRETLS

---

# Conclusion

Postfix becomes much easier to administer when we think in layers:

```text
identité DNS
    -> réception ou submission SMTP
        -> politique de relais
            -> queue
                -> routage
                    -> transport SMTP ou livraison LMTP/local
                        -> authentification du domaine
                            -> réputation et délivrabilité
```

The most important reflexes are:

1. **Know which Postfix process is working** (`smtpd`, `smtp`, `qmgr`, `local`, `lmtp`, etc.);
2. **Know which class the domain belongs to**;
3. **Never confuse port 25 and submission**;
4. **Audit the effective configuration with `postconf` rather than just reading `main.cf`**;
5. **Follow Queue IDs in logs**;
6. **Keep Postfix and its distribution up to date**;
7. **Consider SPF, DKIM, DMARC, and reputation as complementary layers, not as a single "anti-spam" option**.

With this approach, a mail outage ceases to be a series of random trials: it becomes a routing, policy, protocol, or identity issue that we can isolate step by step.

# Appendix — Reference configuration: SPF, multi-domain OpenDKIM, DMARC, and audit (old course, 2023-2026)

> [!info] Appendix
> Operational sections from the previous version of the course, written for the delfeno server (domains logikascium.com and multiscium.com), kept unchanged during the refactoring on August 31, 2026.

## SPF configuration

SPF (**Sender Policy Framework**) allows publishing in DNS the list of servers authorized to send emails for a given domain.

Today, SPF is published in a **TXT** record. The old DNS type `SPF` is obsolete and should no longer be used.

Example:

```text
v=spf1 a mx ip4:51.159.31.17 -all
```

Common mechanisms:

- `a`: authorizes IP addresses corresponding to the A/AAAA field of the domain;
- `mx`: authorizes IP addresses of the domain's MX servers;
- `ip4:...`: explicitly authorizes an IPv4;
- `ip6:...`: explicitly authorizes an IPv6;
- `include:...`: includes the SPF policy of another domain;
- `-all`: indicates that other sources are not authorized.

Avoid publishing multiple SPF records for the same domain: there should be a single SPF TXT record that aggregates all legitimate sources.

To test:

```bash
nslookup -type=txt ecreall.com
```

or, more conveniently:

```bash
dig TXT ecreall.com +short
```

This might produce:

```text
ecreall.com. TXT "v=spf1 a mx ip4:45.80.23.242 ip6:2a01:cb0c:7d:4d00:1ac0:4dff:fe09:fe47 -all"
```

To verify that an IP is actually covered, don't just read the SPF string: also check the A/AAAA and MX records used by the `a` and `mx` mechanisms.

## OpenDKIM configuration

OpenDKIM signs outgoing messages by adding a `DKIM-Signature` header. The receiving server then retrieves the public key from DNS to verify this signature.

### Single-domain case

Edit:

```bash
vim /etc/opendkim.conf
```

Add or adjust the following variables:

```ini
Syslog              yes
Canonicalization    relaxed/simple
Domain              ecreall.com
KeyFile             /etc/dkimkeys/dkim.private
Selector            dkim
UserID               opendkim
Socket               inet:8891@localhost
```

- `Domain` indicates the domain to sign.
- `KeyFile` indicates the file containing the private key.
- `Selector` defines the **DKIM selector**. It is used to construct the DNS name `dkim._domainkey.ecreall.com`.
- `UserID` indicates the user of the daemon; the private key must be readable by this user.
- `Socket` indicates how Postfix communicates with OpenDKIM.

Generate the key pair:

```bash
mkdir -p /etc/dkimkeys
cd /etc/dkimkeys/
opendkim-genkey -b 2048 -s dkim -d ecreall.com
chown root:opendkim dkim.private
chmod 640 dkim.private
```

`opendkim-genkey` generates:

- `dkim.private`: the private key used by OpenDKIM;
- `dkim.txt`: the DNS TXT record containing the public key.

The selector `dkim` allows publishing multiple keys over time or using different keys for different domains. It is not a "key located in the file": the selector is part of the DNS key identifier.

Verify the key:

```bash
opendkim-testkey -d ecreall.com -s dkim -vvv
```

We are particularly looking for:

```text
opendkim-testkey: key loaded from /etc/dkimkeys/dkim.private
opendkim-testkey: checking key 'dkim._domainkey.ecreall.com'
opendkim-testkey: key OK
```

If OpenDKIM displays:

```text
WARNING: unsafe permissions
```

the permissions of the key or its directory are too permissive. Let's check them:

```bash
ls -ld /etc/dkimkeys
ls -l /etc/dkimkeys/dkim.private
id opendkim
```

A typical configuration is:

```bash
chown root:opendkim /etc/dkimkeys/dkim.private
chmod 640 /etc/dkimkeys/dkim.private
chmod 750 /etc/dkimkeys
```

The `key secure` / `key not secure` message refers to DNSSEC validation of the DNS response during the test. It does not mean that the RSA key is "strong" or "weak". The key point for matching the private and public keys is `key OK`.

Display the generated DNS content:

```bash
cat /etc/dkimkeys/dkim.txt
```

We obtain a record of the type:

```text
dkim._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa;"
                         "p=MIIBI..." )
```

We then publish the value in the DNS zone under:

```text
dkim._domainkey.ecreall.com
```

To verify the publication from a public resolver:

```bash
dig @1.1.1.1 TXT dkim._domainkey.ecreall.com +short
```

#### Link Postfix to OpenDKIM

In `/etc/postfix/main.cf`:

```ini
milter_protocol = 6
milter_default_action = accept
smtpd_milters = inet:localhost:8891
non_smtpd_milters = inet:localhost:8891
```

`non_smtpd_milters` is useful for messages injected other than via `smtpd`, for example via the local `sendmail` command.

With `milter_default_action = accept`, Postfix continues processing the message if the Milter is unavailable. This is tolerant to failures, but it may lead to sending messages **without DKIM signature**. If we want to absolutely avoid sending unsigned messages, we can prefer a `tempfail` policy, keeping in mind that a Milter failure will then temporarily block the affected messages.

After modification:

```bash
systemctl restart opendkim
postfix reload
```

Verify that the daemon is actually running:

```bash
systemctl status opendkim --no-pager
ss -ltnp | grep 8891
ps aux | grep '[o]pendkim'
```

### Configure Multiple Domains or Subdomains in DKIM

To have Postfix and OpenDKIM sign emails sent from `@access.logikascium.com` and `@alirpunkto.logikascium.com`, configure OpenDKIM with a `KeyTable` and a `SigningTable`.

#### Generate DKIM Keys for Each Domain

For each domain, a DKIM key pair (private and public) must be generated.

**For `access.logikascium.com`:**

```bash
sudo mkdir -p /etc/dkimkeys/access.logikascium.com
cd /etc/dkimkeys/access.logikascium.com
sudo opendkim-genkey -s dkim -d access.logikascium.com
sudo chown opendkim:opendkim dkim.private
sudo chmod 600 dkim.private
```

**For `alirpunkto.logikascium.com`:**

```bash
sudo mkdir -p /etc/dkimkeys/alirpunkto.logikascium.com
cd /etc/dkimkeys/alirpunkto.logikascium.com
sudo opendkim-genkey -s dkim -d alirpunkto.logikascium.com
sudo chown opendkim:opendkim dkim.private
sudo chmod 600 dkim.private
```

#### Publish Public Keys in DNS

For each domain, add a TXT record in DNS containing the public key.

**Steps:**

1. **Retrieve the generated public key:**

   ```bash
   cat /etc/dkimkeys/access.logikascium.com/dkim.txt
   ```

   Do the same for `alirpunkto.logikascium.com`.

2. **Add the DNS record:**

   - **Record name:** `dkim._domainkey.access.logikascium.com`
   - **Type:** `TXT`
   - **Value:** Content of the corresponding `dkim.txt` file.

#### Configure OpenDKIM to Handle Multiple Domains

Modify the file `/etc/opendkim.conf` to use `KeyTable` and `SigningTable`.

**Edit `/etc/opendkim.conf` and make the following changes:**

1. **Comment out or remove existing lines for `Domain`, `Selector`, and `KeyFile`:**

```ini
   # Domain    publicpolicies.logikascium.com
   # Selector  dkim
   # KeyFile   /etc/dkimkeys/dkim.private
```

1. **Add the following lines to use `KeyTable` and `SigningTable`:**

```ini
KeyTable           file:/etc/opendkim/KeyTable
SigningTable       refile:/etc/opendkim/SigningTable
```

#### Create KeyTable and SigningTable Files

**Create the file `/etc/opendkim/KeyTable`:**

```bash
sudo vim /etc/opendkim/KeyTable
```

**File content:**

```ini
dkim._domainkey.publicpolicies.logikascium.com publicpolicies.logikascium.com:dkim:/etc/dkimkeys/publicpolicies.logikascium.com/dkim.private
dkim._domainkey.access.logikascium.com access.logikascium.com:dkim:/etc/dkimkeys/access.logikascium.com/dkim.private
dkim._domainkey.alirpunkto.logikascium.com alirpunkto.logikascium.com:dkim:/etc/dkimkeys/alirpunkto.logikascium.com/dkim.private
```

**Create the file `/etc/opendkim/SigningTable`:**

```bash
sudo vim /etc/opendkim/SigningTable
```

**File content:**

```ini
*@publicpolicies.logikascium.com dkim._domainkey.publicpolicies.logikascium.com
*@access.logikascium.com dkim._domainkey.access.logikascium.com
*@alirpunkto.logikascium.com dkim._domainkey.alirpunkto.logikascium.com
```

**Optional:** To instruct OpenDKIM to reject private keys deemed insufficiently protected, we can add:

```ini
RequireSafeKeys     yes
```

#### Checking permissions

Ensure that the configuration files are readable by the `opendkim` user:

```bash
sudo chown opendkim:opendkim /etc/opendkim/KeyTable /etc/opendkim/SigningTable
sudo chmod 640 /etc/opendkim/KeyTable /etc/opendkim/SigningTable
```

#### Restarting OpenDKIM and Postfix

After making the changes, restart the services to apply the new configuration:

```bash
sudo systemctl restart opendkim
sudo systemctl restart postfix
```

#### Verifying OpenDKIM

Verify that OpenDKIM is active and listening on the configured port (e.g., 8891):

```bash
sudo systemctl status opendkim
sudo ss -ltnp | grep -E '8891|opendkim'
```

#### Testing email sending from new domains

Send emails from addresses `@access.logikascium.com` and `@alirpunkto.logikascium.com` to an external address (e.g., Gmail) to verify that emails are correctly signed.

**Check the headers of the received email:**

- Look for the `DKIM-Signature` field.
- Ensure the domain (`d=`) matches the sender's address.
- Verify that the selector (`s=`) is correct.

#### Verifying DNS DKIM records

Ensure that the DNS records for the public keys are correctly published and accessible.

**Use the `dig` command to verify:**

```bash
dig TXT dkim._domainkey.access.logikascium.com +short
dig TXT dkim._domainkey.alirpunkto.logikascium.com +short
```

#### Configuring SPF and DMARC

For each domain actually used in the `From:` field, also verify SPF and DMARC.

SPF example:

```text
v=spf1 mx ip4:VOTRE_IP -all
```

Starting DMARC example:

```text
v=DMARC1; p=none; rua=mailto:dmarc@votredomaine.com
```

Once reports are analyzed and legitimate sources are properly authenticated, the policy can gradually be strengthened toward `quarantine` and then `reject`.

#### Monitoring logs for potential errors

Regularly check Postfix and OpenDKIM logs to ensure no errors are present.

**Postfix logs:**

```bash
sudo tail -f /var/log/mail.log
```

**OpenDKIM logs:**

```bash
sudo grep -i opendkim /var/log/mail.log
sudo journalctl -u opendkim -n 100 --no-pager
```

#### Verifying Postfix configuration for multiple domains

Ensure Postfix is configured to handle email sending from these domains. Check the following parameters in `/etc/postfix/main.cf`:

- **mydestination**: Should include only domains for which this server is a final destination. Simply signing or sending from a domain does not justify adding it here.

```ini
mydestination = $myhostname, logikascium.com, localhost.localdomain, localhost
```

- **relay_domains**: If we relay emails for these domains.

#### Additional points

- **Time synchronization**: Ensure our server has the correct time. Use `systemd-timesyncd`, `chrony`, or another NTP service if necessary.
- **Security**: Ensure our private keys are secured and only authorized personnel have access.
- **Documentation**: Keep documentation of our configuration to facilitate future maintenance.

### Viewing a DKIM key

To view the information of a DKIM key from the private key file, we can extract the corresponding public key. The public key is published in DNS records to allow receiving servers to verify DKIM signatures on emails.

#### Verify OpenSSL is installed

Run the following command to check that OpenSSL is installed.

```bash
openssl version
```

If OpenSSL is not installed, install it with:

```bash
sudo apt-get install openssl
```

---

#### Extracting the public key from the private key

Assume our private key file is named `dkim.private` and located in `/etc/dkimkeys/`.

Run the following command to extract the public key:

```bash
openssl rsa -in /etc/dkimkeys/dkim.private -pubout -out /tmp/dkim_public.pem
```

- **Explanation:**
  - `-in /etc/dkimkeys/dkim.private`: specifies the input private key file.
  - `-pubout`: instructs OpenSSL to extract the public key.
  - `-out /tmp/dkim_public.pem`: specifies the output file for the public key.

#### Displaying the public key

To view the extracted public key:

```bash
cat /tmp/dkim_public.pem
```

We will get something like:

```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAr9ZL2Ck...
...suite de la clé...
-----END PUBLIC KEY-----
```

#### Preparing the public key for DNS DKIM record

DNS DKIM records require the public key to be on a single line, without headers or footers. To achieve this, use the following command:

```bash
openssl rsa -in /etc/dkimkeys/dkim.private -pubout -outform PEM | grep -v '^-.*KEY-----' | tr -d '\n'
```

- **Explanation:**
  - `grep -v '^-.*KEY-----'` : removes lines containing headers or footers.
  - `tr -d '\n'` : removes line breaks to obtain a single-line key.

#### Building the DKIM DNS Record

With the prepared public key, we will add a DKIM TXT record:

```
v=DKIM1; k=rsa; p=VOTRE_CLÉ_PUBLIQUE
```

- Replace `VOTRE_CLÉ_PUBLIQUE` with the public key obtained in the previous step.

#### Checking Key Details

To view more details about the key (for example, the modulus and public exponent), run:

```bash
openssl rsa -in /etc/dkimkeys/dkim.private -text -noout
```

##### DKIM DNS Record Verification

After adding the DNS record:

```bash
dig TXT dkim._domainkey.logikascium.com +short
```

##### Final Verification

After configuring the DNS record and restarting services if necessary, send a test email to an external address (for example, Gmail) and check the headers to ensure the `DKIM-Signature` field is present (on Gmail, view the original email).

We can also use online tools to test the DKIM configuration, such as:

- **Mail Tester** : [www.mail-tester.com](https://www.mail-tester.com/)
- **DKIM Core Validator** : [dkimcore.org/tools/keycheck.html](https://dkimcore.org/tools/keycheck.html)

#### DMARC

DMARC (**Domain-based Message Authentication, Reporting and Conformance**) allows a domain owner to instruct recipient servers on what to do when authentication fails. It also enables receiving aggregated reports.

The record is published as a TXT record under `_dmarc.domain`.

Example:

```text
v=DMARC1; p=quarantine; pct=100; rua=mailto:michaellaunay+dmarc@ecreall.com; sp=quarantine; aspf=s; adkim=s;
```

- `v=DMARC1` : protocol version;
- `p=none|quarantine|reject` : policy applied to the main domain;
- `pct=100` : percentage of messages to which the policy applies;
- `rua=mailto:...` : address for receiving aggregated reports;
- `sp=...` : policy applied to subdomains;
- `aspf=r|s` : SPF alignment relaxed or strict;
- `adkim=r|s` : DKIM alignment relaxed or strict.

For DMARC to pass, at least **SPF or DKIM must succeed with a domain aligned with the domain visible in the `From:` field**.

To test the publication:

```bash
dig TXT _dmarc.ecreall.com +short
```

## Postfix Server Audit and Diagnosis

When a server is running but a provider rejects our messages, it's important to distinguish between:

- a Postfix configuration error;
- a DNS error;
- a SPF/DKIM/DMARC failure;
- a TLS issue;
- a compromised account or open relay;
- poor IP or network reputation.

Here is a reproducible audit procedure.

### Check Active Postfix Configuration

`postconf -n` only displays parameters that differ from default values:

```bash
postconf -n
```

To quickly check critical parameters:

```bash
postconf \
    myhostname \
    mydomain \
    myorigin \
    mydestination \
    mynetworks \
    smtpd_relay_restrictions \
    smtpd_recipient_restrictions \
    smtp_helo_name
```

We should also verify Postfix's syntax consistency:

```bash
postfix check
```

To avoid an open relay, we typically look for a policy like this:

```ini
mynetworks = 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, defer_unauth_destination
```

From an **external machine** to the server, we can test relay refusal using `swaks`:

```bash
swaks \
    --server mail.masociete.com \
    --from externe@example.net \
    --to victime@example.org \
    --quit-after RCPT
```

If `example.org` is not a local domain and we are not authenticated, Postfix should deny the relay, for example with `Relay access denied`.

### Check Services and Ports

```bash
systemctl status postfix --no-pager
ss -ltnp | grep -E ':(25|465|587)\b'
```

For OpenDKIM:

```bash
systemctl status opendkim --no-pager
ss -ltnp | grep 8891
ps aux | grep '[o]pendkim'
```

Note: `systemctl status` may sometimes show `active (exited)` for an old SysV script without a daemon actually being active. Always verify the process and socket.

We can also check the actual status of Debian/Ubuntu packages:

```bash
dpkg -l opendkim opendkim-tools
command -v opendkim
```

In the output of `dpkg -l`:

```text
ii = paquet installé
rc = paquet supprimé, fichiers de configuration conservés
```

This is an important case: files like `/etc/opendkim.conf` may exist even if the `opendkim` daemon is no longer installed.

### Check the Queue

```bash
postqueue -p
```

or:

```bash
mailq
```

An empty queue returns:

```text
Mail queue is empty
```

A buildup of `deferred` messages indicates that you should analyze the responses from remote servers and the logs.

### Auditing sends in the logs

Display the most recent messages actually sent:

```bash
grep 'status=sent' /var/log/mail.log | tail -100
```

Display errors and reports:

```bash
grep -E 'status=(bounced|deferred)' /var/log/mail.log | tail -100
```

Display SMTP SASL authentications:

```bash
grep 'sasl_username=' /var/log/mail.log | tail -100
```

The absence of results does not prove that no account has ever been compromised, but an unexpected volume or unknown users should alert you.

Count outgoing SMTP sends per hour:

```bash
grep 'postfix/smtp.*status=sent' /var/log/mail.log \
    | awk '{print substr($1,1,13)}' \
    | sort \
    | uniq -c
```

Search for a specific recipient or domain:

```bash
grep -i 'hotmail\|outlook' /var/log/mail.log | tail -100
```

Follow logs in real time during a test:

```bash
tail -f /var/log/mail.log
```

### Check direct DNS and reverse DNS

Assume:

```text
FQDN = delfeno.logikascium.com
IP   = 62.210.205.68
```

Let's check the PTR:

```bash
dig -x 62.210.205.68 +short
```

Then check direct DNS from public resolvers:

```bash
dig @1.1.1.1 delfeno.logikascium.com A +short
dig @8.8.8.8 delfeno.logikascium.com A +short
```

We are looking for consistency of the following type:

```text
62.210.205.68 -> PTR -> delfeno.logikascium.com
delfeno.logikascium.com -> A -> 62.210.205.68
```

#### Beware of the local resolver

On a Linux machine, local resolution can be influenced by `/etc/hosts`, `systemd-resolved`, or a local DNS.

For example:

```bash
dig delfeno.logikascium.com A +short
```

may locally resolve to `127.0.1.1`, while public resolvers see the public IP.

When in doubt:

```bash
getent hosts delfeno.logikascium.com
grep -n delfeno /etc/hosts
resolvectl status

dig @1.1.1.1 delfeno.logikascium.com A +short
```

For deliverability, it's primarily the public DNS view that matters to the remote server.

### Check MX records

```bash
dig @1.1.1.1 logikascium.com MX +short
```

Then verify the address of each MX:

```bash
dig @1.1.1.1 delfeno.logikascium.com A +short
```

It's unnecessary to publish multiple MX records with different priorities if they point to the exact same machine: this provides no real redundancy.

### Check SPF

```bash
dig @1.1.1.1 TXT logikascium.com +short
```

Example:

```text
"v=spf1 a mx -all"
```

In this case, you should also verify that the `a` and `mx` mechanisms actually resolve to the sending IP.

### Check DMARC

```bash
dig @1.1.1.1 TXT _dmarc.logikascium.com +short
```

Example:

```text
v=DMARC1; p=reject; rua=mailto:dmarc@logikascium.com; aspf=s; adkim=s;
```

### Audit DKIM and OpenDKIM

First, find the configured selector and key:

```bash
grep -RniE 'Selector|Domain|KeyFile|SigningTable|KeyTable' \
    /etc/opendkim* 2>/dev/null
```

Then verify the corresponding DNS record. If the selector is `dkim`:

```bash
dig @1.1.1.1 TXT dkim._domainkey.logikascium.com +short
```

Verify that the private key matches the public key:

```bash
opendkim-testkey -d logikascium.com -s dkim -vvv
```

Expected result:

```text
key OK
```

Next, check the Milters configured in Postfix:

```bash
postconf -n | grep -Ei 'milter|dkim'
```

Example:

```ini
milter_default_action = accept
milter_protocol = 6
non_smtpd_milters = inet:localhost:8891
smtpd_milters = inet:localhost:8891
```

Finally, verify the daemon and its logs:

```bash
systemctl status opendkim --no-pager
ss -ltnp | grep 8891
journalctl -u opendkim -n 100 --no-pager
grep -i opendkim /var/log/mail.log | tail -100
```

When sending a signed message, you can see:

```text
DKIM-Signature field added (s=dkim, d=logikascium.com)
```

### Check the incoming SMTP certificate

To test STARTTLS on port 25:

```bash
openssl s_client \
    -starttls smtp \
    -connect delfeno.logikascium.com:25 \
    -servername delfeno.logikascium.com
```

Pay particular attention to the certificate name, its chain of trust, and expiration date.

In Postfix:

```bash
postconf smtpd_tls_cert_file smtpd_tls_key_file smtpd_tls_security_level
```

A `ssl-cert-snakeoil.pem` certificate is a local test certificate and should be replaced on a public server.

### Final verification with a real recipient

One of the best tests is to send a message to an external mailbox, such as Gmail, then use **Show original**.

We are looking for:

```text
SPF:   PASS
DKIM:  PASS
DMARC: PASS
```

And in the headers:

```text
DKIM-Signature: ... d=logikascium.com; s=dkim; ...
```

This method validates the entire real chain: DNS, sending IP, SMTP envelope, DKIM signature, and DMARC alignment.

### Understand at which SMTP step rejection occurs

A simplified SMTP transaction is:

```text
Client                     Serveur distant
  |                              |
  |------ EHLO ----------------->|
  |<----- 250 -------------------|
  |------ MAIL FROM ------------>|
  |<----- 250 -------------------|
  |------ RCPT TO -------------->|
  |<----- 250 -------------------|
  |------ DATA ----------------->|
  |      en-têtes + corps         |
  |      DKIM-Signature           |
  |------ . -------------------->|
```

If the remote server rejects the message **in response to `MAIL FROM`**, it has not yet received the message content or the `DKIM-Signature` header.

This is crucial for diagnosis: fixing DKIM is necessary for good deliverability, but it cannot immediately resolve an IP block applied before `DATA`.

### Practical case: Microsoft S3140 block

Example response:

```text
550 5.7.1 Unfortunately, messages from [62.210.205.68] weren't sent.
Please contact your Internet service provider since part of their network
is on our block list (S3140).
```

If this response arrives at `MAIL FROM`, filtering first targets the IP or network reputation. The message has not yet been passed to Microsoft, so the DKIM signature has not yet been evaluated.

In this case:

1. First, verify that the server is not compromised and is not an open relay;
2. Verify PTR/A, SPF, DKIM, and DMARC;
3. Check the headers of a message accepted by another major provider;
4. Register the IP in **Microsoft SNDS** to access available reputation data;
5. Follow the support/unblocking procedure indicated by Microsoft, and if the message mentions the provider's network, contact the hosting provider as well.

Microsoft SNDS:

```text
https://substrate.office.com/ip-domain-management-snds/snds
```

SNDS provides reputation information for the IPs we manage and also allows access to the Junk Mail Reporting Program (JMRP). However, for urgent deliverability issues, Microsoft requests contacting **Sender Support**: SNDS is a diagnostic and monitoring tool, not an immediate unblocking button.

When authorizing an IP, Microsoft may suggest administrative addresses such as `postmaster@domain`, `abuse@domain`, or the network operator's abuse address. Choose an address we actually control to validate the request.

It is not contradictory for a message to be accepted by Microsoft 365 but rejected by Outlook.com/Hotmail: the filtering policies and systems encountered may differ depending on the recipient service.

## Required or Recommended Technical Addresses

For a public email domain, plan for at least administrative aliases like `postmaster` and `abuse`:

```bash
vim /etc/aliases
```

For example:

```text
postmaster: michaellaunay
abuse:      michaellaunay
```

Then rebuild the alias database:

```bash
newaliases
```

These addresses are also useful during validation procedures with reputation services like Microsoft SNDS.

## Useful References for Auditing

- Postfix Milter: https://www.postfix.org/MILTER_README.html
- Postfix Parameters: https://www.postfix.org/postconf.5.html
- Microsoft SNDS: https://substrate.office.com/ip-domain-management-snds/snds
- OpenDKIM testkey: https://manpages.ubuntu.com/manpages/noble/man8/opendkim-testkey.8.html

## Install Dovecot

Dovecot is primarily an IMAP and POP3 server. It can also handle local delivery via LDA/LMTP.
We have configured Postfix to use the Maildir format and will now see how to configure Dovecot for this format.
### Installing Dovecot

Install Dovecot with the command:

```bash
sudo apt-get install dovecot-imapd
```

### Configuring Dovecot with Maildir

Depending on the version and configuration structure of Dovecot, this setting is often found in `/etc/dovecot/conf.d/10-mail.conf`. Ensure the configuration contains:

```txt
mail_location = maildir:~/Maildir
```

This tells Dovecot to use the Maildir format for storing emails.

## Testing the Configuration

We can use an external test service like [appmaildev.com](https://appmaildev.com), then send a message to the temporary address provided:
```bash
echo test | mail -s "Test postfix" -aFROM:michaellaunay@ecreall.com test-1fc42c52@appmaildev.com
```

## Create a Test Postfix Server

For development, it can be useful to install a test Postfix server and redirect all traffic to a local mailbox.
```bash
sudo apt install postfix mailutils
# Choisir l'installation « Site Internet » et définir un nom de domaine
```

Edit /etc/postfix/main.cf

```bash
vim /etc/postfix/main.cf
```

Add to the end of the file:

```
recipient_canonical_maps = regexp:/etc/postfix/recipient_canonical
mydestination = ecreall.com
relayhost =
home_mailbox = Maildir/
mailbox_command =
```

Create /etc/postfix/recipient_canonical

```bash
vim /etc/postfix/recipient_canonical
```

Add:

```
/.*/    michaellaunay@ecreall.com
```

The `regexp:` table type is read directly by Postfix: there is no need to run `postmap` for this file. Restart or reload Postfix:

```bash
postfix reload
```

Test

```bash
echo "Un super test d'envoi de mail" | mail -s "Test envoi" michaellaunay@gmail.com
ls -lh /home/michaellaunay/Maildir/new/
```

```
total 40K
-rw------- 1 michaellaunay michaellaunay 479 avril 24 20:08 1682359681.V803I12e4dffM19518.leojag
```

```bash
cat /home/michaellaunay/Maildir/new/1682359681.V803I12e4dffM19518.leojag
```

```
Return-Path: <michaellaunay@leojag>
X-Original-To: michaellaunay@gmail.com
Delivered-To: michaellaunay@ecreall.com
Received: by leojag.home (Postfix, from userid 1000)
	id 032DFC0BE9; Mon, 24 Apr 2023 20:08:01 +0200 (CEST)
Subject: Test envoi
To: <michaellaunay@ecreall.com>
User-Agent: mail (GNU Mailutils 3.14)
Date: Mon, 24 Apr 2023 20:08:00 +0200
Message-Id: <20230424180801.032DFC0BE9@leojag.home>
From: Michaël Launay <michaellaunay@leojag>

Un super test d'envoi de mail
```

Similarly, we can experiment with the parameters:

```bash
vim /etc/postfix/main.cf
```

Modifying emails:
```
smtpd_recipient_restrictions = reject #Rejette tous les destinataires reçus par smtpd
sender_canonical_maps = regexp:/etc/postfix/sender_canonical #modifie l'émetteur
sender_bcc_maps = regexp:/etc/postfix/sender_bcc #Ajoute une copie cachée (BCC) selon l'expéditeur
always_bcc = destinataire_origine@example.com #Ajoute toujours une copie cachée (BCC)
```
