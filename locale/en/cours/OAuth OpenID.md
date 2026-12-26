---
schema_version: 1
uid: 01M02EX5BTRAQ89HMRTR08GBR2
titre: OAuth OpenID
aliases:
- OAuth 2.0
- OpenID Connect
- OAuth 2.1
- SAML
- Authentification web
- Athentification web
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- securite
- authentification
- oauth
- openid-connect
- keycloak
tags:
- experimentation
resume: Comprehensive course on OAuth 2.0, OAuth 2.1 evolution, OpenID Connect, JWT/JOSE, PKCE, DPoP, PAR/JAR, BFF architectures, and modern integration with Keycloak and Pyramid.
niveau: avance
prerequis:
- '[[HTTP]]'
- '[[Sécurité avancée sous Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2022-12-29
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BTF6J6TEGP8V0WXBAD
empreinte_source: 747f3a04479306c5c3054a7c3b500d12
---
# OAuth and OpenID Connect

> [!abstract] Objective
> Distinguish authentication, authorization, delegation, and identity federation; master OAuth 2.0/2.1 (Authorization Code + PKCE, other grants), OpenID Connect, JWT/JOSE, and current security recommendations; implement everything with Keycloak and Pyramid, from passkeys to machine-to-machine.

See also: [[Pyramid]], [[LDAP]], [[InetOrgPerson]], [[Identité numérique européenne]].

## Introduction

OAuth and OpenID Connect are at the heart of many modern login and API protection systems: logging into an application with an identity provider, Single Sign-On, mobile applications, internal APIs, microservices architectures, web applications, connected devices, machine-to-machine access, and more.

However, they **solve different problems**:

- **OAuth** is a framework for **authorization delegation**: it allows a client to obtain limited access rights to a resource;
- **OpenID Connect (OIDC)** adds a standardized layer of **authentication** and identity on top of OAuth;
- **WebAuthn / passkeys** address the question *how the user authenticates with the identity provider*;
- roles, ACLs, RBAC, or ABAC address the question *what the authenticated identity can do within the application*.

The most important point to remember from the beginning is:

> **OAuth is not a user login protocol. OpenID Connect is the identity protocol built on top of OAuth.**

This course is based on current security recommendations, particularly the **OAuth 2.0 Security Best Current Practice (RFC 9700)**. It also describes OAuth 2.1, but it's important to be precise: **as of August 29, 2026, OAuth 2.1 is still an Internet-Draft and not a final RFC**. However, the recommendations it consolidates are already widely applicable in production.

## Objectives

By the end of this course, we should be able to:

1. distinguish authentication, authorization, delegation, and identity federation;
2. understand the role of each OAuth actor;
3. choose the right OAuth grant based on the client type;
4. implement Authorization Code with PKCE correctly;
5. understand OpenID Connect, its ID Tokens, scopes, and Discovery mechanism;
6. validate a JWT correctly without confusing decoding and verification;
7. understand JWK, JWKS, key rotation, and signature algorithms;
8. secure redirect URIs, refresh tokens, and sessions;
9. understand DPoP, mTLS, PAR, JAR, introspection, and revocation;
10. choose an architecture suitable for a SPA or web application;
11. configure a recent Keycloak server;
12. integrate Keycloak/OIDC into a modern Pyramid application;
13. protect an API using an access token;
14. diagnose the most common OAuth/OIDC errors.

# Table of Contents

1. [[#1. Authentication, Authorization, Delegation, and Federation]]
2. [[#2. OAuth 2.0 and OAuth 2.1]]
3. [[#3. OAuth Actors and Objects]]
4. [[#4. Authorization Code with PKCE]]
5. [[#5. Other OAuth Grants and Mechanisms]]
6. [[#6. OpenID Connect]]
7. [[#7. JWT, JOSE, JWK, and JWKS]]
8. [[#8. OAuth and OIDC Security]]
9. [[#9. Browser Applications, SPA, and BFF]]
10. [[#10. Modern OAuth Extensions]]
11. [[#11. Modern Keycloak]]
12. [[#12. Keycloak Realm Configuration]]
13. [[#13. OIDC Integration in Pyramid]]
14. [[#14. Authorization in Pyramid and API Protection]]
15. [[#15. Machine-to-Machine and Services]]
16. [[#16. Passkeys, MFA, and Authentication Level]]
17. [[#17. Keycloak Operations and Hardening]]
18. [[#18. Tests, diagnostics, and observability]]
19. [[#19. Migrating from an old OAuth/OIDC implementation]]
20. [[#20. Practical exercises]]

# 1. Authentication, Authorization, Delegation, and Federation

## 1.1. Authentication

**Authentication** is the process of establishing the identity of a user or service.

Examples:

- password;
- password + TOTP;
- client certificate;
- passkey/WebAuthn;
- smart card;
- identity already established by an external identity provider.

Authentication typically produces a session identity, but it does not automatically specify what that identity is allowed to do.

## 1.2. Authorization

**Authorization** determines whether an identity can perform an action on a resource.

Examples:

- `alice` can read document 42;
- the `admin` role can delete a user;
- a billing service can call `/api/invoices` but not `/api/hr`;
- a token with the `photos:read` scope only permits reading photos.

Authorization can use different models:

- **RBAC**: Role-Based Access Control;
- **ABAC**: Attribute-Based Access Control;
- ACL;
- contextual policies;
- OAuth scopes;
- application-specific permissions.

OAuth scopes do not necessarily replace application roles. They generally describe **the capability granted to the client**, while roles often describe the user's capabilities within a business domain.

## 1.3. Delegation

OAuth primarily addresses a problem of **delegation**.

Example:

> An image printing application wants to read some photos from a user's account without knowing the account password.

The user authorizes the application to obtain a limited access token for a specific operation or set of scopes.

The password remains with the service provider.

## 1.4. Identity Federation

**Federation** allows multiple systems to trust a common identity provider or interconnected providers.

OpenID Connect can be used for:

- SSO;
- login with an external provider;
- Identity Brokering;
- federation between organizations.

OpenID Federation is a distinct set of specifications that enables building large-scale trust relationships between OIDC entities.

## 1.5. Summary Table

| Question | Typical Mechanism |
|---|---|
| Who is the user? | OIDC, SAML, WebAuthn, MFA |
| Can the client access this API? | OAuth |
| What permissions does the user have? | RBAC, ABAC, ACL, business roles |
| How does a user authorize a third-party application? | OAuth |
| How to share an identity between applications? | OIDC / federation |

## 1.6. SAML 2.0: The Historical Federation Protocol for Enterprises and Education

**SAML 2.0** (*Security Assertion Markup Language*, OASIS, 2005) preceded OpenID Connect by ten years and remains the most widely deployed federation protocol in large organizations and higher education. It answers the same question as OIDC — *who is the user, according to a trusted authority?* — using different means: signed XML transported via the browser.

### 1.6.1. Actors and Objects

- the **identity provider** (*Identity Provider*, IdP) authenticates the user and issues an **assertion**;
- the **service provider** (*Service Provider*, SP) is the application consuming the assertion;
- the **SAML assertion** is an XML document containing the user's identity, its **attributes** (email, affiliation, groups…), validity conditions (audience, time window), and an **XML signature** from the IdP; it may also be encrypted for the SP;
- **metadata** is an XML document published by each party: identifier (`entityID`), endpoint URLs, **signing and encryption certificates**. It is through the exchange of metadata that the IdP knows the SP's public key and vice versa — without this prerequisite, nothing works.

### 1.6.2. The Flow

1. The user opens the application; the SP redirects them to the IdP with an **authentication request** (`AuthnRequest`), most commonly using the HTTP-Redirect *binding* (parameter compressed into the URL);
2. The IdP authenticates the user (password, MFA, existing session);
3. The IdP returns the **response** containing the signed assertion, using the HTTP-POST *binding*: a form auto-submitted by the browser to the SP's *Assertion Consumer Service*;
4. The SP verifies the signature using the metadata certificate, checks audience, timestamp, and response ID (anti-replay), then opens a local session.

Everything happens through the browser; the SP does not call the IdP (except for the *binding* Artifact, which is rare). An **IdP-initiated flow** also exists (enterprise portal sending the user to the application), which is more exposed to request forgery attacks.

### 1.6.3. SAML and OIDC

| | SAML 2.0 | OpenID Connect |
|---|---|---|
| Format | XML, XML-DSig signatures | JSON, JWT (JWS/JWE) |
| Transport | Browser redirects and forms | Redirects, then direct HTTP calls (token endpoint) |
| Clients | Server-side web applications | Web, SPA, mobile, CLI, machine-to-machine |
| Discovery | Manually exchanged XML metadata or via federation | `.well-known` discovery, JWKS |
| API Authorization | No (identity federation only) | Yes, with OAuth 2.x |
| Complexity | XML canonicalization and validation are delicate | Simpler, better-maintained libraries |
| Where encountered | Enterprise SSO (Entra ID, Okta, Ping), enterprise software, **academic federations** | Modern applications and APIs, mobile |

In France, the **Education-Research Federation** operated by Renater connects institutions (universities, schools, organizations) via SAML using **Shibboleth** software: a student logs into resources at another institution using their own account, based on standardized attributes (`eduPersonPrincipalName`, `eduPersonAffiliation`); **eduGAIN** interconnects these federations internationally. An instructor deploying an application for students will therefore encounter SAML before OIDC.

### 1.6.4. In Practice

- **Keycloak** is both a SAML IdP and broker: it presents OIDC to modern applications and speaks SAML with federations and enterprise software (Chapter 11) — the recommended path to avoid coding SAML directly in an application.
- In Python, when a direct SP is needed: **python3-saml** (OneLogin) or **pysaml2**; generate the SP metadata, import the IdP metadata, and **validate the signature** using a library, never manually.
- Security: Common attacks target XML validation (*XML Signature Wrapping*, external entities, canonicalization), assertion replay, and missing audience checks; keep libraries updated, synchronize clocks (assertions are valid for a few minutes), and log the issuing `entityID`.
- Selection rule: Use SAML if the organization's IdP or federation requires it; use OIDC for everything else; use a broker to serve both worlds when necessary.

# 2. OAuth 2.0 and OAuth 2.1

## 2.1. OAuth 2.0

OAuth 2.0 was historically defined by the **RFC 6749** from 2012, supplemented by numerous extensions and recommendations.

OAuth 2.0 was deliberately designed as an **extensible framework** rather than a single rigid protocol.

This flexibility enabled its widespread adoption, but also led to many weak or incompatible implementations.

## 2.2. Why OAuth 2.1?

OAuth 2.1 aims to consolidate established practices since OAuth 2.0 into a new base.

As of August 29, 2026:

- OAuth 2.0 remains the published standard;
- RFC 9700 constitutes the **Best Current Practice** for security;
- OAuth 2.1 is still an **Internet-Draft**;
- therefore, do not write that "OAuth 2.1 was published in 2021."

OAuth 2.1 incorporates several modern choices, including:

- Authorization Code with **PKCE**;
- removal of the Implicit Grant;
- removal of the Resource Owner Password Credentials Grant;
- enhanced requirements for redirect URIs;
- strengthened refresh tokens;
- consolidation of recommendations that emerged after RFC 6749.

## 2.3. OAuth is HTTP/TLS

OAuth relies on HTTP and practically requires TLS for production exchanges.

Simplified example of an API call:

```http
GET /v1/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJ...
```

The resource server validates the token, then applies its authorization policy.

# 3. OAuth Actors and Objects

## 3.1. Resource Owner

The **Resource Owner** is the entity capable of granting access to a resource.

In a user flow, this is typically the end user.

## 3.2. Client

The **Client** is the application requesting access rights.

An OAuth client is not necessarily a browser: it can be a backend, a mobile application, a CLI, or a service.

### Public Client

A **public client** cannot reliably store a secret.

Examples:

- mobile application distributed to users;
- desktop application;
- JavaScript application running in the browser.

A secret embedded in the binary or JavaScript is not a true secret.

### Confidential Client

A **confidential client** can protect its credentials.

Examples:

- server backend;
- BFF;
- machine-to-machine service.

## 3.3. Authorization Server

The **Authorization Server (AS)**:

- receives authorization requests;
- optionally authenticates the user;
- collects consent when necessary;
- issues access tokens;
- optionally issues refresh tokens;
- in OIDC, also acts as an OpenID Provider.

Keycloak fulfills this role.

## 3.4. Resource Server

The **Resource Server (RS)** hosts the API or protected resources.

It receives the access token and must verify that it is valid **for this resource and for the requested operation**.

## 3.5. Access Token

An **access token** represents a delegated access.

It can be:

- opaque;
- in JWT format;
- tied to an issuer/key via a mechanism such as DPoP or mTLS.

Do not assume that an access token is necessarily a JWT.

## 3.6. Refresh Token

A **refresh token** allows obtaining new access tokens without repeating the full authorization flow.

It must be treated as a high-value secret.

Best practices:

- rotating refresh tokens when the AS supports it;
- detecting reuse;
- storing on the server or in secure OS storage;
- revoking at logout or in case of compromise;
- limited lifetime based on risk level.

## 3.7. Authorization Code

The **authorization code** is:

- short-lived;
- single-use;
- exchanged on the client side for tokens;
- tied to the transaction and, with PKCE, to a `code_verifier`.

It is not an access token itself.

## 3.8. Scopes

A **scope** represents a requested or granted capability.

Examples:

```text
photos:read
photos:write
calendar:read
openid
profile
email
```

In OIDC, the scope `openid` is special: its presence transforms an OAuth request into an OpenID Connect request.

# 4. Authorization Code with PKCE

Authorization Code is the primary flow for modern interactive applications.

## 4.1. Overview

```mermaid
sequenceDiagram
    participant U as Navigateur
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server

    U->>C: Accès à l'application
    C->>C: Génère state, nonce, code_verifier
    C->>AS: /authorize + code_challenge
    AS->>U: Authentification / consentement
    AS->>C: redirect_uri?code=...&state=...
    C->>C: Vérifie state
    C->>AS: POST /token + code + code_verifier
    AS->>C: access_token (+ id_token / refresh_token)
    C->>RS: Authorization: Bearer access_token
    RS->>C: Ressource protégée
```

## 4.2. PKCE

PKCE stands for **Proof Key for Code Exchange**.

The client generates a temporary random secret:

```text
code_verifier
```

It then computes:

```text
code_challenge = BASE64URL(SHA256(code_verifier))
```

The authorization request contains:

```text
code_challenge=...
code_challenge_method=S256
```

At the token endpoint, the client sends the original `code_verifier`.

The server verifies that it matches the challenge.

### What PKCE Protects Against

PKCE mitigates risks related to interception or injection of an authorization code.

### What PKCE Does Not Do

PKCE:

- **do not replace the grant Authorization Code**;
- does not systematically replace confidential client authentication;
- does not replace TLS;
- is not a token encryption mechanism;
- does not authenticate the user.

## 4.3. PKCE Generation in Python

```python
import base64
import hashlib
import secrets


def generate_pkce() -> tuple[str, str]:
    verifier = secrets.token_urlsafe(64)
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    return verifier, challenge
```

Use `S256`, not `plain`, unless exceptional interoperability constraints apply.

## 4.4. `state`

`state` is a random value associated with the navigation session.

It is used to:

- correlate the callback with the initiated request;
- help protect against CSRF attacks and unexpected responses.

Example:

```python
state = secrets.token_urlsafe(32)
request.session["oauth_state"] = state
```

At the callback:

```python
if not secrets.compare_digest(
    request.params.get("state", ""),
    request.session.pop("oauth_state", ""),
):
    raise ValueError("OAuth state invalide")
```

## 4.5. `nonce`

`nonce` is an OpenID Connect concept.

The client sends a nonce in the authentication request, then verifies that the received ID Token contains the same nonce.

It protects against certain replay and response confusion scenarios.

```python
nonce = secrets.token_urlsafe(32)
request.session["oidc_nonce"] = nonce
```

## 4.6. Redirect URI

Redirect URIs must be registered precisely.

In production:

```text
https://app.example.com/oidc/callback
```

Avoid:

```text
https://app.example.com/*
https://*.example.com/*
```

The modern recommendation is **exact comparison** of the redirect URI, with the exception for dynamic loopback ports in some native applications.

## 4.7. Authorization Request Example

```http
GET /realms/demo/protocol/openid-connect/auth?
    client_id=myapp&
    response_type=code&
    scope=openid%20profile%20email&
    redirect_uri=https%3A%2F%2Fapp.example.com%2Foidc%2Fcallback&
    state=...&
    nonce=...&
    code_challenge=...&
    code_challenge_method=S256 HTTP/1.1
Host: sso.example.com
```

# 5. Other OAuth Grants and Mechanisms

## 5.1. Client Credentials

The **Client Credentials Grant** is used for machine-to-machine communications when a service acts **on its own behalf**.

```mermaid
sequenceDiagram
    participant C as Service client
    participant AS as Authorization Server
    participant RS as API

    C->>AS: POST /token + credentials client
    AS->>C: access_token
    C->>RS: Authorization: Bearer access_token
    RS->>C: Réponse
```

This grant does not represent an end user.

## 5.2. Device Authorization Grant

The **Device Authorization Grant** (RFC 8628) is suited for devices with limited or no input capabilities:

- television;
- console;
- CLI;
- embedded device.

The device typically displays:

- a URL;
- a user code.

The user authenticates on another device.

## 5.3. Refresh Token Grant

The refresh token is presented at the token endpoint to obtain a new access token.

```http
POST /token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=...
```

For public clients, modern recommendations require mechanisms that detect replay, such as refresh token rotation or tokens bound to the issuer.

## 5.4. Token Exchange

OAuth Token Exchange (RFC 8693) allows exchanging one token for another in certain delegation or controlled impersonation scenarios.

Use cases:

- Service A calls Service B on behalf of a user;
- Audience change;
- Trust domain federation.

Avoid building unbounded delegation chains: audience, scope, duration, and requester identity must remain controlled.

## 5.5. Obsolete or Discouraged Grants

### Implicit Grant

The Implicit Grant directly returned an access token in the browser.

It is now **discouraged** in favor of Authorization Code + PKCE.

### Resource Owner Password Credentials

The Resource Owner Password Credentials Grant involved sending the user's password to the client.

This practice undermines most benefits of identity federation:

- the client sees the password;
- MFA and adaptive authentication are difficult to integrate;
- phishing is encouraged;
- the identity provider no longer controls the authentication experience.

It is not part of the OAuth 2.1 scope.

# 6. OpenID Connect

## 6.1. Role of OIDC

OpenID Connect adds a standardized identity layer on top of OAuth.

An OIDC request includes the scope:

```text
openid
```

It may request other standard scopes:

```text
profile
email
address
phone
```

## 6.2. OpenID Provider and Relying Party

In OIDC:

- the **OpenID Provider (OP)** authenticates the user;
- the **Relying Party (RP)** is the application that trusts the OP.

A Keycloak configured for OIDC is the OP.

The Pyramid application is the RP.

## 6.3. ID Token

The **ID Token** is a JWT describing the authentication event.

Example claims:

```json
{
  "iss": "https://sso.example.com/realms/demo",
  "sub": "248289761001",
  "aud": "myapp",
  "exp": 1788000000,
  "iat": 1787999700,
  "nonce": "...",
  "auth_time": 1787999695,
  "acr": "1"
}
```

The ID Token is intended for the **client/RP**.

> **Do not use an ID Token as an access token to call an API.**

## 6.4. `sub`

`sub` is the subject identifier issued by the provider.

Prefer `(iss, sub)` as a federated identity key over an email address, because:

- an email address can change;
- it can be reassigned;
- it is not necessarily verified;
- multiple providers may use the same `sub`.

## 6.5. UserInfo endpoint

The UserInfo endpoint allows retrieving user claims from an OIDC access token.

```http
GET /realms/demo/protocol/openid-connect/userinfo HTTP/1.1
Authorization: Bearer eyJ...
```

The ID Token is often sufficient to establish a session. The UserInfo endpoint is useful when the application needs additional or updated claims based on the granted scopes.

## 6.6. Discovery

OIDC defines a **Discovery** mechanism.

For Keycloak:

```text
https://sso.example.com/realms/demo/.well-known/openid-configuration
```

The document includes, among others:

- `issuer`;
- `authorization_endpoint`;
- `token_endpoint`;
- `userinfo_endpoint`;
- `jwks_uri`;
- `end_session_endpoint` when exposed;
- supported scopes and algorithms.

It is better to use Discovery rather than hardcoding all endpoints.

## 6.7. Dynamic Client Registration

The Dynamic Client Registration Protocol allows registering **OAuth/OIDC clients**.

It is not used to create users.

This distinction corrects a common confusion:

```text
Dynamic Registration -> enregistrement de clients
User provisioning     -> SCIM, API d'administration, LDAP, etc.
```

## 6.8. Logout

OIDC logout is not simply deleting a local cookie.

Depending on the architecture, several mechanisms exist:

- RP-Initiated Logout;
- Front-Channel Logout;
- Back-Channel Logout;
- local session termination;
- refresh token revocation.

An application must distinguish between:

1. local session termination;
2. session termination at the OP;
3. token revocation.

# 7. JWT, JOSE, JWK, and JWKS

## 7.1. JWT is not synonymous with OAuth token

JWT stands for **JSON Web Token**.

It is a format for carrying claims.

An OAuth access token can be a JWT, but it can also be opaque.

Conversely, a JWT is not necessarily an OAuth access token.

## 7.2. JWS and JWE

The term JOSE encompasses several JSON-based cryptographic standards.

- **JWS**: JSON Web Signature;
- **JWE**: JSON Web Encryption;
- **JWK**: JSON Web Key;
- **JWT**: claim container.

A standard signed JWT is typically a compact JWS.

### Signature ≠ Encryption

A signed JWT:

- protects integrity;
- allows authenticating the issuer if the key is trusted;
- **does not hide the payload**.

Anyone with the token can decode the Base64URL parts.

Do not place secrets in a JWT simply because it is signed.

## 7.3. Compact structure

A compact JWS contains:

```text
base64url(header).base64url(payload).base64url(signature)
```

Example header:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "2026-08-key-1"
}
```

## 7.4. Standard claims

Important claims:

| Claim | Meaning |
|---|---|
| `iss` | issuer |
| `sub` | subject |
| `aud` | audience |
| `exp` | expiration |
| `nbf` | not before |
| `iat` | issued at |
| `jti` | JWT identifier |
| `azp` | authorized party in certain OIDC contexts |
| `nonce` | OIDC correlation |
| `acr` | authentication level/class |
| `amr` | authentication methods used |

## 7.5. JWK and JWKS

A **JWK** is a JSON representation of a cryptographic key.

A **JWKS** is a set of JWKs.

Example endpoint:

```text
https://sso.example.com/realms/demo/protocol/openid-connect/certs
```

Simplified excerpt:

```json
{
  "keys": [
    {
      "kid": "2026-08-key-1",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "...",
      "e": "AQAB"
    }
  ]
}
```

The `kid` helps the verifier select a key among multiple ones during key rotations.

## 7.6. JWT validation

**Decoding** a JWT does not mean **validating** it.

Correct validation checks at a minimum:

1. signature;
2. expected algorithm;
3. `iss`;
4. `aud`;
5. `exp`;
6. `nbf` if present;
7. usage context;
8. optionally `nonce`, `azp`, `typ`, `acr`, etc.

### Allowed algorithm list

The server must decide which algorithms are permitted.

Never blindly trust:

```json
{"alg": "..."}
```

provided by the token itself.

## 7.7. PyJWT example with JWKS

```python
import jwt
from jwt import PyJWKClient

ISSUER = "https://sso.example.com/realms/demo"
AUDIENCE = "api-example"
JWKS_URL = f"{ISSUER}/protocol/openid-connect/certs"

jwks_client = PyJWKClient(JWKS_URL)


def validate_access_token(token: str) -> dict:
    signing_key = jwks_client.get_signing_key_from_jwt(token)
    return jwt.decode(
        token,
        signing_key.key,
        algorithms=["RS256"],
        audience=AUDIENCE,
        issuer=ISSUER,
        options={"require": ["exp", "iss", "sub"]},
    )
```

In production, manage:

- cache JWKS;
- rotation;
- network errors;
- clock;
- actually configured algorithms;
- API-specific audience.

## 7.8. Bearer and JWT: Two Different Dimensions

An old confusion is to say:

> "There are Bearer tokens and JWT tokens."

This is false.

**Bearer** describes the semantics: *whoever possesses the token can use it*.

**JWT** describes a format.

An access token can therefore be:

- opaque + bearer;
- JWT + bearer;
- JWT + sender-constrained;
- another format + sender-constrained.

# 8. OAuth and OIDC Security

## 8.1. RFC 9700

RFC 9700, published in 2025, constitutes the Best Current Practice for OAuth 2.0 security.

It formalizes recommendations derived from many years of operational experience.

## 8.2. Authorization Code + PKCE

For public clients, PKCE is mandatory according to modern recommendations.

For confidential clients, PKCE is also recommended.

## 8.3. Implicit and Password Grant

Should no longer be chosen for a new project:

- Implicit Grant;
- Resource Owner Password Credentials Grant.

## 8.4. Exact Redirect URI

The server must compare registered redirect URIs strictly.

A permissive redirect URI can allow code or token theft.

## 8.5. `state`, `nonce`, and `iss`

These parameters do not have exactly the same role:

- `state`: transaction correlation / CSRF defense;
- `nonce`: correlation of the OIDC ID Token;
- `iss`: helps defend against certain mix-up attacks when multiple AS are used.

## 8.6. Mix-Up Attack

An application capable of using multiple Authorization Servers must ensure that the response comes from the expected server.

Countermeasures:

- strict verification of the issuer;
- issuer mechanisms in the response;
- Discovery correctly linked to configuration;
- separation of callbacks if necessary.

## 8.7. Short-Lived Access Tokens

An access token should have a duration appropriate to the risk.

A short-lived access token limits the impact of theft, but does not replace:

- protection against exfiltration;
- revocation;
- detection;
- sender-constrained tokens.

## 8.8. Refresh Token Rotation

Principle:

1. the client uses `refresh_token_A`;
2. the AS returns `refresh_token_B`;
3. `A` becomes invalid;
4. if `A` reappears, the server can detect suspicious reuse.

## 8.9. Sender-Constrained Tokens

A stolen Bearer token can be replayed by the attacker.

Two important mechanisms reduce this risk:

- **mTLS**;
- **DPoP**.

They bind token usage to an additional cryptographic proof.

## 8.10. Do Not Send Tokens in the URL

Avoid:

```text
https://api.example.com/data?access_token=...
```

Risks:

- logs;
- history;
- Referer;
- analytics;
- screenshots;
- proxies.

Prefer:

```http
Authorization: Bearer ...
```

## 8.11. Browser Storage

The browser storage problem is not solved by a magic rule "good cookie / bad localStorage".

Threats must be assessed:

- XSS;
- CSRF;
- exfiltration;
- session fixation;
- origin;
- lifetime;
- frontend capabilities.

For sensitive applications, the **BFF** architecture allows avoiding exposing OAuth tokens to browser JavaScript.

## 8.12. ID Token and API

Do not send the ID Token as an API credential.

The API should receive an **access token** issued for it or for the appropriate audience.

## 8.13. Resource Server Validation

Two main approaches:

### Local Validation

The RS validates a JWT using the AS's JWKS.

Advantages:

- low latency;
- no network call per request.

Limitations:

- revocation less immediate;
- key rotation and claims must be managed correctly.

### Introspection

The RS queries the Authorization Server via the introspection endpoint.

Advantages:

- suitable for opaque tokens;
- centralized state;
- revocation visible quickly depending on implementation.

Limitations:

- network dependency;
- load on the AS;
- need to authenticate the RS.

# 9. Browser Applications, SPA, and BFF

## 9.1. Evolution of Recommendations

SPAs were long presented as purely browser-based OAuth clients.

Current recommendations distinguish three main architectures:

1. **Backend for Frontend (BFF)**;
2. token mediator backend;
3. fully browser-based OAuth client.

The order generally corresponds to a decreasing level of security.

## 9.2. Backend for Frontend

The BFF:

- is the confidential OAuth client;
- keeps access and refresh tokens on the server side;
- exposes a cookie-based session to the browser;
- relays calls to APIs.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as BFF
    participant AS as Authorization Server
    participant API as Resource Server

    B->>F: GET /login
    F->>AS: Authorization Code + PKCE
    AS->>F: code
    F->>AS: échange code
    AS->>F: tokens
    F->>F: tokens en stockage serveur
    F->>B: cookie de session HttpOnly
    B->>F: GET /api/profile + cookie
    F->>API: Bearer access_token
    API->>F: données
    F->>B: données
```

### Advantages

- tokens not accessible to JavaScript;
- refresh tokens on the server side;
- confidential client;
- centralization of OAuth protections.

### Constraints

- the BFF becomes a critical component;
- it must be protected against CSRF and SSRF;
- it adds latency and load;
- session cookies must be hardened.

## 9.3. BFF Session Cookies

Conceptual example:

```http
Set-Cookie: session=...; Secure; HttpOnly; SameSite=Lax; Path=/
```

Depending on the architecture, also use:

- `__Host-` prefix;
- anti-CSRF;
- session rotation;
- short duration;
- protection against session fixation.

## 9.4. Browser-only Client

An OAuth client executed entirely in the browser remains possible under certain constraints.

It must at minimum use:

- Authorization Code;
- PKCE;
- strict redirect URIs;
- strong XSS protection;
- CSP;
- no assumption of client secret.

However, one must accept that compromised JavaScript code runs in the same context as the application.

# 10. Modern OAuth Extensions

## 10.1. Authorization Server Metadata

RFC 8414 standardizes metadata for an Authorization Server.

OIDC Discovery provides a similar and complementary mechanism.

The goal is to avoid hard-coded endpoints and improve interoperability.

## 10.2. PAR — Pushed Authorization Requests

PAR (RFC 9126) allows the client to first send the authorization request parameters **directly to the AS**.

The server returns a `request_uri`.

The browser then only carries a reference.

Benefits:

- fewer sensitive parameters in the URL;
- early validation of the request;
- better integrity;
- useful in high-security profiles.

## 10.3. JAR — JWT-Secured Authorization Request

JAR (RFC 9101) encapsulates authorization parameters in a signed or encrypted JWT.

This allows protecting, among other things:

- integrity;
- origin;
- optionally, confidentiality of the request.

PAR and JAR can be combined.

## 10.4. DPoP

DPoP (RFC 9449) allows **linking a token to a key held by the client**.

For each protected request, the client provides a signed DPoP proof.

A stolen token alone then becomes less useful, as the attacker does not possess the associated private key.

DPoP is not a replacement for TLS.

## 10.5. mTLS

OAuth mTLS links the client or token to a client TLS certificate.

It is particularly used in high-trust or regulated environments.

## 10.6. Resource Indicators

RFC 8707 allows the client to indicate the target resource/audience.

Example:

```text
resource=https://api.example.com/
```

This helps avoid producing overly broad tokens intended for multiple APIs without necessity.

## 10.7. Token Introspection

RFC 7662:

```http
POST /introspect HTTP/1.1
Authorization: Basic ...
Content-Type: application/x-www-form-urlencoded

token=...
```

Simplified response:

```json
{
  "active": true,
  "scope": "profile api:read",
  "sub": "248289761001",
  "exp": 1788000000
}
```

## 10.8. Token Revocation

RFC 7009 defines a revocation endpoint.

It is particularly useful for refresh tokens.

## 10.9. Private Key JWT

For authenticating a confidential client to the token endpoint, it is preferable in demanding environments to use asymmetric authentication such as:

```text
private_key_jwt
```

rather than a long-lived shared symmetric secret.

# 11. Modern Keycloak

## 11.1. Overview

Keycloak is an open-source IAM solution that provides, among other things:

- OpenID Connect;
- OAuth 2.0;
- SAML 2.0;
- SSO;
- LDAP/Kerberos federation;
- Identity Brokering;
- MFA;
- WebAuthn/passkeys;
- session management;
- roles and groups;
- service accounts;
- events and audit;
- advanced authorization policies.

## 11.2. Reference Course Version

This course is updated with **Keycloak 26.7.2**, released in August 2026.

Do not follow older tutorials based on:

- Keycloak 19;
- Java 11;
- the old WildFly distribution;
- the root URL `/auth/`;
- the old framework-specific adapters.

Modern Keycloak is based on Quarkus.

## 11.3. Modern Endpoints

The issuer of a `demo` realm looks like:

```text
https://sso.example.com/realms/demo
```

And not:

```text
https://sso.example.com/auth/realms/demo
```

if no custom relative path is configured.

Discovery:

```text
https://sso.example.com/realms/demo/.well-known/openid-configuration
```

## 11.4. Docker Setup

For a **development-only** environment:

```bash
docker run --rm \
  --name keycloak \
  -p 127.0.0.1:8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD='change-me' \
  quay.io/keycloak/keycloak:26.7.2 \
  start-dev
```

> `start-dev` is not intended for production.

## 11.5. ZIP Installation

Keycloak 26.7.2 documentation recommends a recent JDK; OpenJDK 17, 21, and 25 are supported configurations, with OpenJDK 25 recommended to benefit from recent improvements. The official container image remains based on OpenJDK 21.

Example:

```bash
unzip keycloak-26.7.2.zip
cd keycloak-26.7.2
bin/kc.sh start-dev
```

For production, prefer:

- `kc.sh build` when build options are required;
- `kc.sh start`;
- production database;
- TLS;
- correct hostname;
- external secrets;
- monitoring.

## 11.6. `start-dev` vs `start`

| Mode | Usage |
|---|---|
| `start-dev` | local development |
| `start` | production |

`start-dev` enables practical behaviors not suitable for production hardening.

# 12. Keycloak Realm Configuration

## 12.1. Realm

A **realm** constitutes an isolated identity domain.

It contains, among other things:

- users;
- groups;
- roles;
- clients;
- client scopes;
- identity providers;
- authentication policies;
- keys.

Avoid using the `master` realm for business applications.

## 12.2. OIDC Client

For a server-side web application:

- Client type: OpenID Connect;
- Standard Flow: enabled;
- client authentication: enabled for a confidential client;
- exact redirect URIs;
- minimal Web Origins;
- PKCE enabled/enforced according to the chosen policy.

## 12.3. Public vs Confidential in Keycloak

A browser-only SPA or a native application is a public client.

A backend/BFF can be a confidential client.

Never store a client secret in JavaScript delivered to the browser.

## 12.4. Client Scopes

Keycloak **client scopes** allow you to factorize:

- protocol mappers;
- OIDC scopes;
- claims;
- shared configurations across clients.

Distinguish between:

- default client scopes;
- optional client scopes.

## 12.5. Realm Roles vs Client Roles

### Realm Role

A cross-realm role.

### Client Role

A role attached to an application/client.

For business authorization, client roles are often more precise.

## 12.6. Groups

Groups facilitate:

- collective role assignment;
- hierarchical organization;
- mapping from LDAP;
- population-based policies.

## 12.7. Service Accounts

For Client Credentials, enable a service account on the relevant client.

Then assign only the necessary roles to that service.

Apply the principle of least privilege.

## 12.8. Mappers

Protocol Mappers allow adding or transforming claims.

Be careful not to transform the access token into a "complete user profile":

- token size;
- data leakage;
- stale data;
- unnecessary exposure to multiple resource servers.

## 12.9. Keys and Rotation

Keycloak manages signature keys per realm.

A safe rotation involves a period during which:

- the new key signs;
- the old key can remain published to verify tokens that have not yet expired.

This is precisely the purpose of the `kid` and JWKS.

# 13. OIDC Integration in Pyramid

## 13.1. Modern Pyramid

The old course used:

```python
SessionAuthenticationPolicy
ACLAuthorizationPolicy
set_authentication_policy(...)
set_authorization_policy(...)
```

These APIs are **deprecated since Pyramid 2.0**.

Pyramid 2.x uses a **single Security Policy** via `ISecurityPolicy` / `set_security_policy()`.

## 13.2. Dependencies

Example of a modern environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install 'pyramid>=2.1' requests PyJWT cryptography
```

You can also use a recognized OAuth/OIDC library like Authlib instead of reimplementing the protocol.

General principle:

> **Use a maintained library and verify its configuration rather than rewriting OAuth yourself.**

The following examples remain intentionally explicit to understand the protocol.

## 13.3. Configuration

Example `development.ini`:

```ini
[app:main]
use = egg:myapp

session.secret = CHANGER_EN_PRODUCTION
oidc.issuer = https://sso.example.com/realms/demo
oidc.client_id = pyramid-app
oidc.client_secret = %(OIDC_CLIENT_SECRET)s
oidc.redirect_uri = https://app.example.com/oidc/callback
oidc.scope = openid profile email
```

In production, do not keep real secrets in Git.

Use:

- environment variables;
- secret manager;
- vault;
- protected file injected at deployment.

## 13.4. Load Discovery

```python
import requests


def discover(issuer: str) -> dict:
    issuer = issuer.rstrip("/")
    response = requests.get(
        f"{issuer}/.well-known/openid-configuration",
        timeout=5,
    )
    response.raise_for_status()
    document = response.json()

    if document["issuer"] != issuer:
        raise ValueError("Issuer OIDC inattendu")

    return document
```

Always verify that the returned issuer matches the expected one.

## 13.5. Login Initiation

Educational example:

```python
from urllib.parse import urlencode

from pyramid.httpexceptions import HTTPFound


def login_view(request):
    oidc = request.registry.oidc

    state = oidc.random_urlsafe(32)
    nonce = oidc.random_urlsafe(32)
    verifier, challenge = oidc.generate_pkce()

    request.session["oidc_state"] = state
    request.session["oidc_nonce"] = nonce
    request.session["pkce_verifier"] = verifier

    query = urlencode(
        {
            "client_id": oidc.client_id,
            "response_type": "code",
            "scope": "openid profile email",
            "redirect_uri": oidc.redirect_uri,
            "state": state,
            "nonce": nonce,
            "code_challenge": challenge,
            "code_challenge_method": "S256",
        }
    )

    return HTTPFound(f"{oidc.authorization_endpoint}?{query}")
```

## 13.6. Callback

Minimal steps:

1. verify no OAuth error;
2. verify `state`;
3. extract the code;
4. retrieve the `code_verifier`;
5. call the token endpoint on the server side;
6. validate the ID Token;
7. verify `nonce`;
8. create an application session;
9. remove temporary flow data.

Simplified example:

```python
import secrets

import requests
from pyramid.httpexceptions import HTTPBadRequest, HTTPFound


def callback_view(request):
    if "error" in request.params:
        raise HTTPBadRequest(request.params.get("error_description", "Erreur OIDC"))

    expected_state = request.session.pop("oidc_state", None)
    received_state = request.params.get("state", "")

    if not expected_state or not secrets.compare_digest(expected_state, received_state):
        raise HTTPBadRequest("state invalide")

    code = request.params.get("code")
    verifier = request.session.pop("pkce_verifier", None)

    if not code or not verifier:
        raise HTTPBadRequest("Code ou verifier manquant")

    oidc = request.registry.oidc

    response = requests.post(
        oidc.token_endpoint,
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": oidc.redirect_uri,
            "client_id": oidc.client_id,
            "client_secret": oidc.client_secret,
            "code_verifier": verifier,
        },
        timeout=5,
    )
    response.raise_for_status()
    tokens = response.json()

    claims = oidc.validate_id_token(tokens["id_token"])

    expected_nonce = request.session.pop("oidc_nonce", None)
    if claims.get("nonce") != expected_nonce:
        raise HTTPBadRequest("nonce invalide")

    request.session.invalidate()
    request.session["user"] = {
        "issuer": claims["iss"],
        "subject": claims["sub"],
        "name": claims.get("name"),
        "email": claims.get("email"),
    }

    # Dans une architecture BFF, les tokens restent côté serveur.
    request.session["oauth_tokens"] = tokens

    return HTTPFound(location=request.route_url("home"))
```

> This example is educational. A real application must use a server session or storage that does not directly serialize all sensitive tokens into a client-readable/replayable cookie.

## 13.7. Do not confuse session and tokens

A good web architecture can have:

```text
Navigateur -> cookie de session opaque -> application Pyramid
                                          |
                                          +-> stockage serveur des tokens
```

The browser then does not need to hold the refresh token.

## 13.8. Logout

Logout must:

1. delete/invalidate the local session;
2. optionally revoke the refresh token;
3. optionally call the OIDC `end_session_endpoint`.

Do not consider:

```python
response.delete_cookie("access_token")
```

as token revocation on the Authorization Server.

# 14. Authorization in Pyramid and API Protection

## 14.1. Pyramid 2.x Security Policy

Pyramid 2.x combines authentication and authorization in a Security Policy.

Simplified diagram:

```python
class SecurityPolicy:
    def identity(self, request):
        ...

    def authenticated_userid(self, request):
        ...

    def permits(self, request, context, permission):
        ...

    def remember(self, request, userid, **kw):
        ...

    def forget(self, request, **kw):
        ...
```

Then:

```python
config.set_security_policy(SecurityPolicy(...))
```

## 14.2. Local Identity

It's often preferable to map the OIDC identity to a local user:

```text
(issuer, subject) -> user interne
```

Example:

```python
@dataclass
class Identity:
    user_id: int
    issuer: str
    subject: str
    roles: frozenset[str]
```

This avoids making the entire business model dependent on the exact structure of an IdP token.

## 14.3. Business Authorization

Example:

```python
def can(identity, permission: str) -> bool:
    if identity is None:
        return False

    if permission == "invoice:view":
        return bool(identity.roles & {"accountant", "admin"})

    if permission == "invoice:delete":
        return "admin" in identity.roles

    return False
```

## 14.4. Protect a Pyramid API with Access Token

Pseudo-flow:

```text
Authorization header
      |
      v
extract Bearer token
      |
      v
validate signature + issuer + audience + exp
      |
      v
check scopes/roles
      |
      v
execute view
```

Simple extraction:

```python
def bearer_token(request) -> str | None:
    header = request.headers.get("Authorization", "")
    scheme, _, value = header.partition(" ")
    if scheme.lower() != "bearer" or not value:
        return None
    return value
```

## 14.5. Verify Audience

An API should not accept any valid token issued by the same realm.

It must verify that the token is intended for it.

Conceptual example:

```text
aud = api-billing
```

A token intended for:

```text
aud = api-photos
```

should not be automatically accepted by the billing API.

## 14.6. Scopes and Roles

A policy can combine:

```text
scope = invoices:write
role  = accountant
```

Roles can represent user permissions, while scopes represent permissions consented/delegated to the client.

# 15. Machine-to-Machine and Services

## 15.1. Client Credentials with Keycloak

Example:

```bash
curl --fail-with-body \
  -X POST \
  'https://sso.example.com/realms/demo/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=client_credentials' \
  -d 'client_id=billing-worker' \
  -d 'client_secret=...'
```

Response:

```json
{
  "access_token": "...",
  "expires_in": 300,
  "token_type": "Bearer"
}
```

## 15.2. Client Secrets

A `client_secret` is an application password.

Practices:

- not in Git;
- rotation;
- Secret Manager;
- minimal permissions;
- logging without secret;
- lifetime / rotation procedures.

For more demanding environments, prefer asymmetric authentication:

- `private_key_jwt`;
- mTLS;
- workload identity mechanisms according to the infrastructure.

## 15.3. No Ghost User

With Client Credentials, the token primarily represents the client/service.

Do not invent a human user simply to reuse an authorization model designed for humans.

## 15.4. Service-to-Service

For a microservices architecture, consider:

- service identity;
- original user identity;
- delegation;
- audience;
- token exchange;
- scope limitation;
- traceability.

# 16. Passkeys, MFA, and Authentication Level

## 16.1. OAuth Does Not Define the Password

OAuth/OIDC does not precisely dictate how the identity provider authenticates the user.

The OP can use:

- password;
- TOTP;
- passkey;
- smartcard;
- certificate;
- external provider;
- adaptive authentication.

## 16.2. Passkeys and WebAuthn

Keycloak supports WebAuthn and passkeys.

Passkeys enable phishing-resistant authentication when properly deployed.

They use asymmetric cryptography tied to the Relying Party ID.

The server does not store a secret equivalent to a reusable password.

## 16.3. `acr`

OIDC can express an Authentication Context Class Reference via `acr`.

This allows representing an authentication level or class.

Business example:

- simple login to view a profile;
- enhanced authentication before a large transfer.

## 16.4. `amr`

`amr` can indicate the authentication methods used.

Conceptual example:

```json
{
  "amr": ["pwd", "otp"]
}
```

Do not rely on critical security on undocumented interpretations of provider-specific values.

## 16.5. Step-up Authentication

**Step-up** involves requesting stronger authentication when a sensitive action is triggered.

Examples:

- changing a password;
- registering a new passkey;
- displaying an API key;
- validating a payment;
- changing a recovery address.

# 17. Keycloak Operations and Hardening

## 17.1. Updating Keycloak

Keycloak regularly receives:

- functional fixes;
- security patches;
- dependency updates.

Version 26.7.2 includes several security fixes. An IAM must therefore be part of the components patched promptly.

## 17.2. Database

In production, use a supported and persistent database such as PostgreSQL.

Plan:

- backups;
- tested restoration;
- encryption;
- high availability;
- monitoring;
- schema migration during upgrades.

## 17.3. TLS

TLS termination can be:

- in Keycloak;
- at the reverse proxy;
- at the load balancer.

But Keycloak must correctly know:

- external hostname;
- external scheme;
- trusted proxy headers.

Misconfiguration often causes incorrect redirect URIs or trust issues with forged headers.

## 17.4. Reverse Proxy

Trust proxy headers only if the request genuinely comes from a controlled proxy.

Protect the administration interface:

- dedicated network or access restrictions;
- MFA;
- minimal administrative roles;
- logging;
- named accounts.

## 17.5. Secrets

Secrets to protect:

- database passwords;
- client secrets;
- private keys;
- SMTP credentials;
- federation secrets;
- admin tokens.

Avoid storing secrets in:

- Docker images;
- Dockerfiles;
- Git;
- logs;
- variables visible to unauthorized users.

## 17.6. Brute Force and Rate Limiting

Configure:

- brute force detection;
- MFA;
- perimeter protections;
- alerts;
- appropriate rate limits.

Ensure not to introduce an easy denial of service via overly aggressive lockout policies.

## 17.7. Key Rotation

Document:

1. creating a new key;
2. switching to active key;
3. temporarily retaining the old verification key;
4. expiring old tokens;
5. removing the old key.

## 17.8. Sessions

Define:

- idle duration;
- maximum duration;
- access token duration;
- duration/rotation of refresh tokens;
- Remember Me policy;
- logout behavior.

## 17.9. Events

Enable and leverage relevant events:

- successful/failed login;
- logout;
- token error;
- credential change;
- administrative actions.

Avoid logging tokens themselves.

# 18. Tests, diagnostics, and observability

## 18.1. Verify Discovery

```bash
curl --fail-with-body \
  'https://sso.example.com/realms/demo/.well-known/openid-configuration' \
  | jq .
```

Verify:

- exact `issuer`;
- HTTPS endpoints;
- `jwks_uri`;
- PKCE methods;
- expected algorithms.

## 18.2. Verify JWKS

```bash
curl --fail-with-body \
  'https://sso.example.com/realms/demo/protocol/openid-connect/certs' \
  | jq '.keys[] | {kid, kty, alg, use}'
```

## 18.3. Error `invalid_redirect_uri`

Common causes:

- different HTTP/HTTPS scheme;
- different port;
- trailing slash;
- internal hostname instead of external;
- unregistered redirect URI.

Do not fix this issue by adding overly permissive wildcards.

## 18.4. Error `invalid_grant`

Possible causes:

- code already used;
- code expired;
- wrong redirect URI at token endpoint;
- incorrect `code_verifier`;
- wrong client;
- revoked refresh token.

## 18.5. `401` versus `403`

- **401 Unauthorized**: authentication/credentials missing or invalid;
- **403 Forbidden**: identity known but insufficient permissions.

Examples:

```text
Token expiré             -> 401
Audience incorrecte      -> 401
Scope insuffisant        -> 403
Rôle métier insuffisant  -> 403
```

## 18.6. Clocks

Tokens contain timestamps.

Machines must be synchronized via NTP/chrony.

Clock drift can cause:

- `token not yet valid`;
- immediate `token expired`;
- hard-to-reproduce errors.

## 18.7. Never paste a production token into a public tool

A JWT is often decodable without a secret.

Public debug tools may receive:

- personal data;
- scopes;
- internal information;
- still-valid tokens.

To debug:

- use a local environment;
- use test tokens;
- mask sensitive signatures/claims;
- revoke exposed tokens.

## 18.8. Automated tests

Test at minimum:

- callback with invalid `state`;
- callback without code;
- ID Token with wrong issuer;
- wrong audience;
- expired token;
- wrong nonce;
- unknown key followed by JWKS refresh;
- insufficient scopes;
- revoked refresh token;
- logout;
- Discovery/JWKS network errors.

Simplified pytest example:

```python
import pytest


def test_wrong_audience_is_rejected(token_factory, validator):
    token = token_factory(aud="another-api")

    with pytest.raises(Exception):
        validator(token)
```

# 19. Migrating from an old OAuth/OIDC implementation

This chapter serves as a checklist when a project was built from outdated tutorials.

## 19.1. Remove `/auth/` from historical Keycloak URLs

Common old configuration:

```ini
keycloak.server_url = https://sso.example.com/auth/
```

Typical modern configuration:

```ini
oidc.issuer = https://sso.example.com/realms/demo
```

Let Discovery determine the endpoints.

## 19.2. Replace Java 11

Old Keycloak 19 tutorials often recommend OpenJDK 11.

Keycloak 26.7.2 supports much newer JDKs, and current quickstart documentation uses OpenJDK 25.

## 19.3. Replace Implicit with Code + PKCE

Before:

```text
response_type=token
```

After:

```text
response_type=code
code_challenge=...
code_challenge_method=S256
```

## 19.4. Remove Password Grant

Before:

```text
grant_type=password
username=...
password=...
```

After:

- Authorization Code + PKCE redirect;
- Device Authorization for a device-specific flow;
- Client Credentials for a service without a user.

## 19.5. Replace old Pyramid policies

Before:

```python
config.set_authentication_policy(authn_policy)
config.set_authorization_policy(authz_policy)
```

After:

```python
config.set_security_policy(security_policy)
```

## 19.6. Stop decoding JWTs without full validation

Before:

```python
claims = jwt.decode(token, options={"verify_signature": False})
```

After:

- signature;
- issuer;
- audience;
- expiration;
- allowed algorithms;
- context-related claims.

## 19.7. Stop storing tokens in three separate cookies without architecture

Before:

```text
access_token cookie
refresh_token cookie
id_token cookie
```

Recommended approach for a server-side application:

```text
cookie de session opaque -> session serveur -> tokens OAuth
```

## 19.8. Stop assuming roles from UserInfo

The presence of roles in:

```text
userinfo["roles"]
```

is not a guarantee of the OIDC protocol.

With Keycloak, role structure depends on mappers and token type.

Code must align with explicitly documented configuration.

## 19.9. Correct outdated statements

> [!failure] Incorrect statement
> "A JWT is secure because it is encrypted."

> [!success] Correct
> A signed JWT is not encrypted; its content is readable.

> [!failure] False statement
> "The Bearer token is opaque and the JWT is another type of token."

> [!success] Correct
> Bearer describes the possession required for use; JWT describes a format.

> [!failure] False statement
> "PKCE replaces grants."

> [!success] Correct
> PKCE is an extension that protects, in particular, the Authorization Code.

> [!failure] False statement
> "Dynamic Registration allows creating users."

> [!success] Correct
> OIDC Dynamic Client Registration is used to register clients.

> [!failure] False statement
> "OAuth 2.1 was published in 2021."

> [!success] Correct
> OAuth 2.1 is still an Internet-Draft as of August 29, 2026.

# 20. Practical exercises

## Exercise 1 — Explore an OIDC server

### Objective

Understand Discovery and JWKS.

### Task

1. Run Keycloak locally;
2. Create a realm `cours`;
3. Retrieve:

```text
/realms/cours/.well-known/openid-configuration
```

4. Identify:
   - authorization endpoint;
   - token endpoint;
   - UserInfo;
   - JWKS;
   - logout;
5. Download the JWKS;
6. Identify the `kid`.

### Questions

- Why must the issuer be verified exactly?
- What happens during a key rotation?
- Which algorithms are announced?

## Exercise 2 — Authorization Code + PKCE

### Objective

Visualize each step of the flow.

### Task

1. Create a public test client;
2. Generate `state`, `nonce`, `code_verifier`;
3. Calculate `code_challenge`;
4. Open the `/authorize` request;
5. Retrieve the code;
6. Exchange the code;
7. Verify the content of the token response;
8. Repeat with a wrong `code_verifier`.

### Expected result

The second attempt must be rejected.

## Exercise 3 — Validate an ID Token

### Objective

Stop confusing decoding and validation.

### Task

Write:

```python
def validate_id_token(token: str) -> dict:
    ...
```

Verify:

- signature;
- issuer;
- audience;
- expiration;
- nonce.

Then create invalid test tokens.

## Exercise 4 — Protect a Pyramid API

### Objective

Validate an access token on the Resource Server.

Routes:

```text
GET /api/public
GET /api/profile
POST /api/admin/reindex
```

Rules:

```text
/api/public         -> anonyme
/api/profile        -> access token valide + scope profile:read
/api/admin/reindex  -> rôle admin + scope admin:write
```

Test responses 200, 401, and 403.

## Exercise 5 — Build a mini-BFF

### Objective

Never expose tokens to JavaScript.

Architecture:

```text
Browser
   |
   | cookie de session
   v
Pyramid BFF
   |
   | access token
   v
API
```

The browser must never receive the refresh token.

## Exercise 6 — Client Credentials

### Objective

Create a service identity.

1. Create `report-worker`;
2. Enable service account;
3. Grant only `reports:generate`;
4. Retrieve a Client Credentials token;
5. Verify that access to another API is denied.

## Exercise 7 — Key rotation

### Objective

Understand `kid` and JWKS.

1. Obtain a token signed with key A;
2. Observe `kid=A`;
3. Introduce key B;
4. Sign new tokens with B;
5. Verify that A remains published as long as old tokens need to be verifiable;
6. Remove A after controlled expiration.

## Exercise 8 — Passkey

### Objective

Understand the role of WebAuthn in relation to OIDC.

1. Enable WebAuthn/passwordless in Keycloak;
2. Register a passkey;
3. Perform an OIDC login;
4. Observe the ID Token;
5. Compare the experience to a password login.

Question: Has the OAuth protocol changed?

Expected answer: No, it's mainly the authentication method at the OP that changes.

## Exercise 9 — Audit a deliberately weak configuration

Find the errors:

```text
redirect_uri = https://*.example.com/*
Implicit Flow = enabled
Direct Access Grants = enabled sans nécessité
access token = 24 h
refresh token = très longue durée sans rotation
client secret dans Git
/admin exposé sans restriction
HTTP entre proxy et Keycloak sur un réseau non maîtrisé
aucune vérification d'audience côté API
```

Propose a correction for each.

## Exercise 10 — Final project

Build an application including:

- Keycloak;
- Pyramid;
- a separate API;
- Authorization Code + PKCE;
- OIDC;
- BFF;
- roles and scopes;
- server-side refresh token;
- logout;
- automated tests;
- logging without tokens;
- operational documentation.

Deliverables:

1. Architecture diagram;
2. Threat model;
3. Exportable Keycloak configuration;
4. Code;
5. Tests;
6. Key/secrets rotation procedure;
7. Emergency revocation procedure.

# Quick reference sheet

## Traditional server-side web application

Recommended choice:

```text
OIDC Authorization Code + PKCE
client confidentiel
session serveur
```

## Business SPA

Recommended choice:

```text
BFF
Authorization Code + PKCE
cookie de session durci
OAuth tokens côté backend
```

## Mobile/Native Application

Choice:

```text
Authorization Code + PKCE
client public
navigateur système
stockage sécurisé OS
```

## CLI / TV

According to UX:

```text
Device Authorization Grant
```

## Userless Service

Choice:

```text
Client Credentials
```

## API

Choice:

```text
access token
validation issuer + audience + expiration + scopes
JWT local ou introspection selon architecture
```

# Glossary

**AS — Authorization Server**
Server that issues OAuth tokens.

**RS — Resource Server**
API or server hosting protected resources.

**RP — Relying Party**
OpenID Connect client that trusts an OpenID Provider.

**OP — OpenID Provider**
OpenID Connect identity provider.

**Access token**
Credential enabling access to a protected resource.

**Refresh token**
Credential used to obtain new access tokens.

**ID Token**
OIDC JWT describing user authentication to the RP.

**PKCE**
Proof Key for Code Exchange, protection for the Authorization Code flow.

**JWS**
JSON Web Signature.

**JWE**
JSON Web Encryption.

**JWK**
JSON Web Key.

**JWKS**
JSON Web Key Set.

**DPoP**
Demonstrating Proof of Possession, sender-constrained token mechanism.

**PAR**
Pushed Authorization Requests.

**JAR**
JWT-Secured Authorization Request.

**BFF**
Backend for Frontend.

**Scope**
OAuth capability requested/authorized.

**Audience**
Intended recipient of a token.

**Issuer**
Entity that issued the token.

**`sub`**
Subject identifier at the issuer.

# Normative References and Resources

## OAuth

- RFC 6749 — The OAuth 2.0 Authorization Framework
- RFC 6750 — Bearer Token Usage
- RFC 7009 — Token Revocation
- RFC 7636 — PKCE
- RFC 7662 — Token Introspection
- RFC 8252 — OAuth 2.0 for Native Apps
- RFC 8414 — Authorization Server Metadata
- RFC 8628 — Device Authorization Grant
- RFC 8693 — Token Exchange
- RFC 8705 — Mutual-TLS Client Authentication and Certificate-Bound Access Tokens
- RFC 8707 — Resource Indicators
- RFC 9101 — JWT-Secured Authorization Request (JAR)
- RFC 9126 — Pushed Authorization Requests (PAR)
- RFC 9207 — Authorization Server Issuer Identification
- RFC 9449 — DPoP
- RFC 9700 — Best Current Practice for OAuth 2.0 Security
- RFC 10017 — OAuth 2.0 for Browser-Based Applications
- OAuth 2.1 — Internet-Draft `draft-ietf-oauth-v2-1`

## OpenID Connect

- OpenID Connect Core 1.0 incorporating errata set 2
- OpenID Connect Discovery 1.0
- OpenID Connect Dynamic Client Registration 1.0
- OpenID Connect RP-Initiated Logout
- OpenID Connect Back-Channel Logout
- OpenID Federation 1.1

## Software

- Official Keycloak documentation
- Pyramid documentation
- PyJWT documentation
- Authlib documentation

# Conclusion

OAuth and OpenID Connect should be approached as a **set of security protocols**, not merely as a redirect to a login page.

The principles to maintain are:

1. OAuth is for authorization delegation; OIDC adds identity;
2. Authorization Code + PKCE forms the basis of modern interactive flows;
3. Implicit and Password Grant should no longer be chosen for new systems;
4. A signed JWT is not encrypted;
5. An access token is not necessarily a JWT;
6. Bearer and JWT describe two different dimensions;
7. Verifying signature, issuer, audience, and expiration is essential;
8. An ID Token is intended for the client, not for the API;
9. Redirect URIs must be strict;
10. Refresh tokens must be protected as secrets;
11. For a sensitive browser-based application, the BFF significantly reduces token exposure;
12. Keycloak must be maintained, hardened, and monitored as a critical security component;
13. In modern Pyramid, use a Security Policy rather than older authentication/authorization policies;
14. Prefer maintained OAuth/OIDC libraries and standards over custom implementations.

The success of an OAuth/OIDC architecture is not measured solely by whether "login works," but by its ability to withstand configuration errors, token theft, redirect attacks, replay attacks, key rotations, and system evolution over many years.
