---
schema_version: 1
uid: 01M02EX5B1BT5Y87KV05V74HH5
titre: HTTP
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- reseaux
- protocoles
- http
- developpement-web
resume: 'Complete course on HTTP: semantics, HTTP/1.1, HTTP/2, HTTP/3, and QUIC, methods, status codes, headers, cache, cookies, authentication, HTTPS/TLS, CORS, security, API, performance, and diagnostics.'
niveau: intermediaire
prerequis:
- '[[Les protocoles de communications]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-25
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B1DR4D11GBB4334JX5
empreinte_source: 70d610d01ea8d845d3d93dd193a34be9
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 16 — Le protocole HTTP et le serveur Apache|16]].

# HTTP

> [!abstract] Objective
> Master HTTP as specified and deployed in 2026: semantics (RFC 9110), methods including the new QUERY, headers, status codes, negotiation, cache (RFC 9111), HTTP/1.1, HTTP/2, and HTTP/3 over QUIC, TLS, web application security, performance, and diagnostic tools.

See also: [[HTML]], [[Javascript]], [[SEO]], [[Apache]], [[Les protocoles de communications]], [[OAuth OpenID]], [[IPFS]].

HTTP, **Hypertext Transfer Protocol**, is the family of application protocols at the heart of the Web. It provides a generic interface allowing a client to interact with **resources** through requests and responses.

HTTP is not limited to HTML pages. It also transports JSON APIs, images, videos, files, event streams, RPC calls, and many other formats.

> [!important]
> HTTP primarily defines a **semantics**: methods, fields, status codes, cache, representations, etc. HTTP/1.1, HTTP/2, and HTTP/3 express the same semantics using different transport formats.

As of 2026, the main references include:

- **RFC 9110** — HTTP Semantics;
- **RFC 9111** — HTTP Caching;
- **RFC 9112** — HTTP/1.1;
- **RFC 9113** — HTTP/2;
- **RFC 9114** — HTTP/3;
- **RFC 9000** — QUIC;
- **RFC 9204** — QPACK;
- **RFC 9218** — Extensible Prioritization Scheme for HTTP;
- **RFC 9651** — Structured Field Values for HTTP;
- **RFC 9530** — Digest Fields;
- **RFC 9421** — HTTP Message Signatures;
- **RFC 9931** — Optimistic Protocol Transition Security in HTTP/1.1;
- **RFC 10008** — HTTP `QUERY` method, published in June 2026.

## Course Objectives

By the end of this course, we should be able to:

1. explain the HTTP resource/representation model;
2. read and construct an HTTP request or response;
3. correctly choose a method and status code;
4. understand HTTP/1.1, HTTP/2, and HTTP/3;
5. properly use cache and conditional requests;
6. understand cookies, sessions, authentication, and authorization;
7. diagnose CORS, CSP, TLS, and proxy issues;
8. design a robust HTTP API;
9. measure and improve performance;
10. recognize the main classes of HTTP-related vulnerabilities.

# Table of Contents

1. Historical context and mental model
2. Resources, URIs, representations, and messages
3. HTTP methods and semantic properties
4. Status codes
5. HTTP headers and metadata
6. HTTP/1.1
7. HTTP/2
8. HTTP/3 and QUIC
9. Representations, negotiation, and compression
10. HTTP cache and conditional requests
11. Cookies, state, and sessions
12. Authentication and authorization
13. HTTPS, TLS, certificates, and HSTS
14. Browser security: origin, CORS, CSP, and related policies
15. Proxies, reverse proxies, CDNs, and intermediaries
16. Designing HTTP APIs
17. Streaming and real-time communications
18. HTTP performance
19. Diagnostics and observability
20. Deployment and operations
21. Advanced HTTP security
22. Modern HTTP extensions
23. Choosing between HTTP and other protocols
24. Practical exercises
25. Summary, checklist, and references

# 1. Historical context and mental model

## 1.1 Origins

HTTP was born with the World Wide Web at CERN around Tim Berners-Lee. The very first form, now called **HTTP/0.9**, was extremely simple: a `GET` request followed by a document.

The family then evolved:

| Period | Evolution |
|---|---|
| 1991 | HTTP/0.9, minimal model |
| 1996 | RFC 1945, HTTP/1.0 |
| 1997 and 1999 | Initial standardizations of HTTP/1.1 |
| 2014 | RFC 723x series |
| 2015 | HTTP/2, RFC 7540 |
| 2022 | Modern reorganization: RFC 9110 to 9114 |
| 2022 | HTTP/3 standardized over QUIC |
| 2026 | HTTP/1.1 receives further security updates, such as RFC 9931 |

Modern normalization deliberately separates:

- the **HTTP semantics**;
- the **cache**;
- the syntax and transport specific to each version.

## 1.2 HTTP is an application protocol

HTTP resides at the application layer.

```text
Application      HTTP
                 │
Sécurité         TLS, intégré au transport QUIC pour HTTP/3
                 │
Transport        TCP pour HTTP/1.1 et HTTP/2
                 QUIC/UDP pour HTTP/3
                 │
Réseau           IP
```

HTTP therefore does not replace TCP, UDP, or IP.

## 1.3 Client, server, and intermediaries

The simplest model is:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur
    C->>S: Requête HTTP
    S-->>C: Réponse HTTP
```

In reality, multiple intermediaries may be involved:

```mermaid
graph LR
    C[Client] --> P[Proxy / CDN]
    P --> R[Reverse proxy]
    R --> A[Application]
    A --> R
    R --> P
    P --> C
```

These actors can:

- terminate TLS;
- cache content;
- compress data;
- balance load;
- authenticate;
- filter;
- add or remove certain fields;
- transform the protocol between two segments.

## 1.4 Stateless does not mean no session

HTTP is described as **stateless**: a request has a comprehensible semantics independent of any implicit application connection state.

This does not prevent an application from maintaining state via:

- a session cookie;
- an access token;
- a database;
- a distributed cache;
- an identifier sent with each request.

The distinction is important: **the application state is not automatically provided by HTTP**.

## 1.5 HTTP is not always "text"

HTTP/1.1 uses a textual syntax for its start line and headers.

HTTP/2 and HTTP/3, on the other hand, use a **binary framing**.

The semantics remain similar, but the network representation changes.

# 2. Resources, URIs, representations, and messages

## 2.1 Resource and representation

A **resource** is a concept identified by a URI.

A **representation** is a transmissible form of the state of that resource.

Example:

```text
https://api.example.org/users/42
```

can refer to a user. Depending on negotiation, the server may return:

```json
{
  "id": 42,
  "name": "Ada"
}
```

or an HTML representation.

Therefore, it's important to avoid confusing:

```text
ressource ≠ fichier ≠ représentation
```

## 2.2 URI, URL, and origin

A typical URL:

```text
https://www.example.org:443/catalogue/livres?page=2#resultats
\___/   \_____________/ \________________/ \____/ \_______/
 schéma       autorité        chemin          query  fragment
```

The fragment `#resultats` is generally **not sent to the server** in a standard HTTP request: it is interpreted on the client side.

A **web origin** is primarily defined by:

```text
scheme + host + port
```

Thus:

```text
https://example.org
https://api.example.org
```

are two different origins.

## 2.3 Conceptual anatomy of a request

A request consists of:

- a method;
- a target;
- headers;
- optionally, a body.

Example HTTP/1.1:

```http
POST /api/users HTTP/1.1
Host: example.org
Content-Type: application/json
Accept: application/json
Content-Length: 35

{"name":"Ada","role":"admin"}
```

## 2.4 Conceptual anatomy of a response

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/42
Cache-Control: no-store

{"id":42,"name":"Ada"}
```

HTTP/2 and HTTP/3 do not send this exact textual syntax, but they express the same semantic elements.

## 2.5 Content, representation, and encoding

It's important to distinguish between:

- the media type: `Content-Type`;
- the content encoding: `Content-Encoding`;
- the content size: `Content-Length` when known and appropriate;
- the HTTP/1.1 transfer encoding: for example `Transfer-Encoding: chunked`.

Example:

```http
Content-Type: application/json; charset=utf-8
Content-Encoding: gzip
```

The content is JSON, then compressed with gzip for transport.

# 3. HTTP methods and semantic properties

## 3.1 Main methods

| Method | General usage | Safe | Idempotent |
|---|---|---:|---:|
| `GET` | retrieve a representation | yes | yes |
| `HEAD` | retrieve the metadata of a GET without response body | yes | yes |
| `POST` | request a resource-defined processing | no | generally no |
| `QUERY` | execute a query described in the content | yes | yes |
| `PUT` | create/replace the state of the target resource | no | yes |
| `PATCH` | apply a partial modification | no | depends on the operation |
| `DELETE` | request deletion | no | yes semantically |
| `OPTIONS` | discover communication options | yes | yes |
| `CONNECT` | establish a tunnel | no | no |
| `TRACE` | diagnostic loop | yes semantically | yes |

> [!important]
> **Idempotent** does not mean "the response is always identical." It means that repeating the same request has the same effect on the server as a single execution.

## 3.2 GET

`GET` requests a representation of the target resource.

```bash
curl https://api.example.org/users/42
```

A `GET` request should remain **side-effect-free**.

An application should therefore not design:

```text
GET /delete-account
```

to delete an account.

## 3.3 HEAD

`HEAD` requests the same metadata from the server as a `GET`, without sending the response content.

```bash
curl -I https://example.org/archive.tar.zst
```

Useful for:

- inspecting fields;
- checking `Content-Length`;
- retrieving an `ETag`;
- testing the existence of a resource.

## 3.4 POST

`POST` means: **ask the target resource to process the content according to its own semantics**.

It is often used to create a resource:

```http
POST /orders
```

but also for:

```text
POST /search
POST /login
POST /payments/42/capture
```

Therefore:

```text
POST ≠ « create » par définition
```

## 3.5 QUERY — standardized as a new method in 2026

The **RFC 10008**, published in June 2026, defines the `QUERY` method.

It addresses a specific need: performing a **safe and idempotent** query while placing the query description in the HTTP body rather than in a potentially very long or sensitive URI.

Example:

```http
QUERY /feed HTTP/1.1
Host: example.org
Content-Type: application/json
Accept: application/json

{
  "filters": {"author": "Ada"},
  "sort": ["-published"],
  "limit": 100
}
```

Comparison:

| Property | GET | QUERY | POST |
|---|---:|---:|---:|
| safe | yes | yes | not necessarily |
| idempotent | yes | yes | not necessarily |
| request body with defined semantics | no in general | yes | yes |
| complex query | URI/query string | body | body, but semantics not necessarily safe |

`QUERY` is particularly interesting when:

- the filter is too large to reasonably place in the URI;
- search data should not appear in URLs and their logs;
- we want to explicitly express that an operation remains safe and idempotent.

> [!note]
> Since `QUERY` is very recent, framework, proxy, WAF, and client support must be verified before using it in production. A `QUERY` CORS request also triggers a preflight in browsers.

## 3.6 PUT

`PUT` requests to create or replace the state of the resource at the target URI based on the provided representation.

```http
PUT /profiles/42
Content-Type: application/json

{"name":"Ada","email":"ada@example.org"}
```

The meaning of `PUT` is closer to **replace** than to "partially modify".

For partial modifications, `PATCH` is often more appropriate.

## 3.7 PATCH

The semantics of a patch depend on the media type used.

Example JSON Patch:

```http
PATCH /profiles/42
Content-Type: application/json-patch+json

[
  {"op":"replace","path":"/name","value":"Ada Lovelace"}
]
```

It should not be assumed that a `PATCH` is automatically idempotent: this depends on the operations described.

## 3.8 DELETE

A second deletion may return a different code (`404`, for example), while still being idempotent in terms of the desired effect: the resource is absent.

## 3.9 OPTIONS and CORS

`OPTIONS` can be used to announce certain capabilities.

In browsers, it also plays a role in **CORS preflight** requests.

## 3.10 CONNECT

`CONNECT` is primarily used to create a tunnel through a proxy.

For HTTPS through an HTTP/1.1 proxy:

```text
client -- CONNECT example.org:443 --> proxy
client ===== tunnel TLS =====> example.org
```

HTTP/2 and HTTP/3 also have CONNECT mechanisms adapted to their streams.

## 3.11 TRACE

`TRACE` is used for diagnosing the path of a request. It is rarely useful in applications and is often disabled by security policies.

# 4. Status Codes

## 4.1 Families

| Family | General Meaning |
|---|---|
| `1xx` | information / intermediate response |
| `2xx` | success |
| `3xx` | redirection or cache-related processing |
| `4xx` | the request cannot be fulfilled as is |
| `5xx` | the server or an intermediary has failed |

## 4.2 Useful 1xx Codes

### 100 Continue

Allows the client to wait for the server's approval before sending a large payload:

```http
Expect: 100-continue
```

### 101 Switching Protocols

Used in HTTP/1.1 for certain protocol changes, notably the historical WebSocket.

### 103 Early Hints

`103 Early Hints` allows sending hints before the final response, often with `Link`:

```http
HTTP/1.1 103 Early Hints
Link: </app.css>; rel=preload; as=style

HTTP/1.1 200 OK
Content-Type: text/html
```

It is primarily relevant with HTTP/2 or HTTP/3 in modern browsers.

## 4.3 2xx Codes

### 200 OK

Generic success.

### 201 Created

A resource has been created. `Location` may indicate its URI:

```http
HTTP/1.1 201 Created
Location: /users/42
```

### 202 Accepted

The request has been accepted but processing is not complete.

Very useful for asynchronous processing:

```http
POST /exports

HTTP/1.1 202 Accepted
Location: /jobs/991
```

### 204 No Content

Success with no response content.

### 206 Partial Content

Response to a partial `Range` request.

## 4.4 3xx Status Codes

### 301 Moved Permanently

Permanent historical redirect.

### 302 Found

Temporary historical redirect. Some clients may change the method when following.

### 303 See Other

Very useful after a POST:

```text
POST -> 303 -> GET
```

This is the **Post/Redirect/Get** pattern.

### 304 Not Modified

Response to a conditional request indicating that the cached representation remains valid.

`304` is not a redirect to another URL.

### 307 Temporary Redirect

Temporary redirect preserving the method and content.

### 308 Permanent Redirect

Permanent equivalent of `307`.

## 4.5 Common 4xx Status Codes

| Code | Practical Meaning |
|---|---|
| `400` | invalid request |
| `401` | authentication required or invalid |
| `403` | request understood but refused |
| `404` | resource not found |
| `405` | method not allowed for this resource |
| `406` | no acceptable representation |
| `408` | request timeout |
| `409` | conflict with current state |
| `410` | resource intentionally gone |
| `412` | precondition failed |
| `413` | payload too large |
| `415` | unsupported media type |
| `421` | request sent to wrong server/origin |
| `422` | syntactically valid but semantically unprocessable content |
| `425` | Too Early, protection against certain 0-RTT replay risks |
| `429` | too many requests |
| `431` | request header fields too large |
| `451` | unavailable due to legal reasons |

### 401 or 403?

Simplified:

- `401`: the client must authenticate correctly;
- `403`: the server refuses the action even if identity is known.

A `401` response typically uses `WWW-Authenticate`.

## 4.6 Common 5xx Status Codes

| Code | Usage |
|---|---|
| `500` | generic server error |
| `501` | feature/method not implemented |
| `502` | invalid response from upstream server |
| `503` | service unavailable |
| `504` | timeout with upstream server |

`503` may be accompanied by:

```http
Retry-After: 120
```

# 5. HTTP Headers and Metadata

## 5.1 Modern Terminology

Modern RFCs frequently use the term **HTTP field**. A field may appear in a header section or, when permitted, in trailers.

Field names are case-insensitive:

```text
Content-Type
content-type
CONTENT-TYPE
```

are semantically equivalent.

## 5.2 Representation Fields

### Content-Type

```http
Content-Type: application/json; charset=utf-8
```

It describes the media type of the content.

### Content-Length

```http
Content-Length: 1234
```

Indicates the length of the content when the protocol version and context use this mechanism.

### Content-Encoding

```http
Content-Encoding: br
```

Indicates an encoding applied to the content, often compression.

### Content-Language

```http
Content-Language: fr
```

## 5.3 Common Request Fields

```http
Accept: application/json
Accept-Encoding: br, gzip
Accept-Language: fr-FR, fr;q=0.9, en;q=0.7
Authorization: Bearer <token>
If-None-Match: "abc123"
Range: bytes=0-1048575
```

## 5.4 Common Response Fields

```http
Cache-Control: public, max-age=3600
ETag: "abc123"
Location: /users/42
Vary: Accept-Encoding
WWW-Authenticate: Bearer
```

## 5.5 Hop-by-Hop and End-to-End Fields

Some fields apply only to a connection between two neighbors. In HTTP/1.1, `Connection` is used to declare certain hop-by-hop fields.

A proxy must not blindly forward connection-specific information.

Examples related to HTTP/1.1:

```http
Connection: close
Transfer-Encoding: chunked
```

HTTP/2 and HTTP/3 prohibit or replace several HTTP/1.1 connection mechanisms.

## 5.6 Structured Fields

RFC 9651 defines reusable structured types for new fields:

- Item;
- List;
- Dictionary;
- associated parameters.

Purpose: avoid inventing a custom parser for each new field.

# 6. HTTP/1.1

## 6.1 Textual Syntax

Complete example:

```http
GET /docs/index.html?lang=fr HTTP/1.1
Host: example.org
Accept: text/html
Connection: keep-alive

```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 1234
Cache-Control: max-age=60

<!doctype html>...
```

## 6.2 Host

HTTP/1.1 allows multiple virtual hosts on the same IP address. The `Host` field identifies the requested authority.

## 6.3 Persistent Connections

HTTP/1.1 uses persistent connections by default unless otherwise specified.

```http
Connection: close
```

may request closure after the response.

## 6.4 Pipelining

HTTP/1.1 defined pipelining, but it has been little used in browsers due to practical constraints and **application-level head-of-line blocking**.

Do not confuse HTTP/1.1 pipelining with HTTP/2 multiplexing.

## 6.5 Transfer-Encoding: chunked

When the final size is unknown in advance, HTTP/1.1 can use chunked transfer encoding:

```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked

4\r\n
Wiki\r\n
5\r\n
pedia\r\n
0\r\n
\r\n

```

This framing is specific to HTTP/1.1. HTTP/2 and HTTP/3 have their own framing.

## 6.6 Request smuggling and ambiguous parsing

The historical coexistence of multiple delimitation mechanisms (`Content-Length`, `Transfer-Encoding`, parsing tolerance) has created a class of vulnerabilities known as **HTTP request smuggling**.

Operational precautions:

- Use maintained HTTP libraries;
- Reject ambiguous requests;
- Align front proxy and application server;
- Keep reverse proxies and servers up to date.

## 6.7 Upgrade and RFC 9931

HTTP/1.1 allows certain protocol transitions. RFC 9931, published in 2026, adds security requirements to prevent a client from prematurely sending data to a protocol not yet confirmed.

For `CONNECT`, a proxy handling unreliable traffic must avoid transferring the TCP payload before appropriate tunnel confirmation.

# 7. HTTP/2

## 7.1 Objective

HTTP/2 preserves HTTP semantics and changes how messages are transported.

Key properties:

- Binary framing;
- Streams;
- Multiplexing;
- Field compression using HPACK;
- Flow control;
- Fewer parallel TCP connections required.

## 7.2 Streams and frames

```mermaid
graph TD
    C[Connexion HTTP/2] --> S1[Stream 1]
    C --> S3[Stream 3]
    C --> S5[Stream 5]
    S1 --> F1[HEADERS / DATA]
    S3 --> F3[HEADERS / DATA]
    S5 --> F5[HEADERS / DATA]
```

Frames from multiple streams can be interleaved over a single connection.

## 7.3 Pseudo-headers

HTTP/2 encodes certain information as pseudo-headers, for example:

```text
:method
:scheme
:authority
:path
:status
```

They must not be treated as arbitrary HTTP fields.

## 7.4 HPACK

HTTP/2 compresses fields using **HPACK**.

The goal is to reduce redundancy of frequently repeated fields:

```text
user-agent
accept
cookie
authorization
```

This compression must not be confused with gzip or Brotli applied to content.

## 7.5 TCP head-of-line blocking

HTTP/2 eliminates head-of-line blocking **at the HTTP level**, but all streams still share a single TCP connection.

A TCP packet loss can therefore temporarily block the entire connection until the packet is recovered.

This is one of the issues QUIC addresses.

## 7.6 Priorities

The historical priority system from RFC 7540 has proven too complex and is deprecated in RFC 9113.

Modern signaling can use RFC 9218:

```http
Priority: u=1, i
```

including notions of urgency and incrementalism.

## 7.7 Server Push

HTTP/2 defines Server Push, but a modern performance strategy should not assume it will be used by all browsers or intermediaries.

Mechanisms such as:

- `preload`;
- `preconnect`;
- `103 Early Hints`;

are often more predictable on the Web.

## 7.8 h2 and h2c

- `h2`: HTTP/2, typically negotiated via TLS/ALPN in the Web;
- `h2c`: HTTP/2 in plaintext, mostly encountered in controlled environments or between services.

# 8. HTTP/3 and QUIC

## 8.1 HTTP/3 is not "HTTP/2 over UDP"

HTTP/3 preserves HTTP semantics but uses **QUIC**, a complete transport protocol built on top of UDP.

QUIC provides, among other things:

- Built-in encryption via TLS 1.3;
- Independent streams;
- Congestion control;
- Loss recovery;
- Connection migration;
- Optimized connection establishment.

UDP serves here as a substrate enabling QUIC deployment in user space.

## 8.2 Architecture

```text
HTTP/1.1 : HTTP  -> TCP -> IP
HTTP/2   : HTTP2 -> TCP -> IP
HTTP/3   : HTTP3 -> QUIC -> UDP -> IP
```

## 8.3 Independent Streams

A loss affecting data in a QUIC stream does not necessarily block other streams.

This is the key difference with HTTP/2 over TCP.

## 8.4 QPACK

HTTP/3 uses **QPACK** instead of HPACK.

QPACK is designed to compress headers while limiting the head-of-line blocking associated with compression in a multi-stream independent transport.

## 8.5 Integrated TLS 1.3

QUIC integrates the TLS 1.3 cryptographic handshake with the transport.

Therefore, HTTP/3 should not be represented as:

```text
HTTP/3 -> TLS -> UDP
```

with three completely independent layers as in HTTP/2.

The QUIC transport and TLS 1.3 work closely together.

## 8.6 0-RTT and Replay

QUIC/TLS can enable connection resumption and the sending of **0-RTT** data.

However, 0-RTT data can be replayed in certain scenarios.

Therefore, extreme caution is required for non-idempotent operations:

```text
paiement
création de commande
changement de mot de passe
```

The `425 Too Early` status code can be used when a server refuses to process a request exposed to replay too early.

## 8.7 Connection Migration

QUIC can continue a connection despite certain network path changes, for example when switching from Wi-Fi to mobile network.

This is particularly interesting on mobile devices.

## 8.8 HTTP/3 Discovery

A server can announce an alternative service:

```http
Alt-Svc: h3=":443"; ma=86400
```

The client can then attempt HTTP/3 while maintaining the logical HTTP origin.

The **RFC 9460** also defines DNS `HTTPS`/`SVCB` records, which can provide information about available endpoints and protocols before the connection, enabling some clients to attempt HTTP/3 directly.

## 8.9 Not All Networks Treat UDP the Same Way

Some firewalls, VPNs, or intermediate devices may disrupt QUIC.

Therefore, a robust infrastructure typically plans for a fallback to HTTP/2 or HTTP/1.1.

# 9. Representations, Negotiation, and Compression

## 9.1 Content-Type and Accept

The client expresses what it accepts:

```http
Accept: application/json
```

The server describes what it returns:

```http
Content-Type: application/json
```

These two fields serve different purposes.

## 9.2 Quality Values

```http
Accept: text/html, application/xhtml+xml;q=0.9, application/json;q=0.8
```

The `q` parameter provides a relative preference.

## 9.3 Language Negotiation

```http
Accept-Language: fr-FR, fr;q=0.9, en;q=0.5
```

A response varying by language should properly consider caching, often with:

```http
Vary: Accept-Language
```

## 9.4 Compression

The client announces:

```http
Accept-Encoding: br, gzip
```

The server may respond with:

```http
Content-Encoding: br
Vary: Accept-Encoding
```

Commonly encountered formats:

- gzip;
- Brotli (`br`);
- sometimes Zstandard (`zstd`) when the ecosystem supports it.

## 9.5 Do Not Compress Blindly

Compression has a CPU cost and may be unnecessary for already compressed formats:

```text
JPEG
AVIF
WebP
MP4
ZIP
```

It must also be analyzed in contexts where secrets and attacker input are mixed, due to attack families like BREACH/CRIME.

## 9.6 Range Requests

To download part of a resource:

```http
Range: bytes=0-1048575
```

Response:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1048575/7340032
```

Useful for:

- resuming downloads;
- video;
- large files;
- partial access.

## 9.7 Content-Disposition

```http
Content-Disposition: attachment; filename="rapport.pdf"
```

The server thus suggests a download rather than inline rendering.

# 10. HTTP Cache and Conditional Requests

## 10.1 Why Caching Is Subtle

A cache may be located:

- in the browser;
- in a proxy;
- in a CDN;
- in a reverse proxy.

It is important to distinguish:

```text
stockage
fraîcheur
validation
réutilisation
invalidation
```

## 10.2 Cache-Control

Example:

```http
Cache-Control: public, max-age=3600
```

Important directives:

| Directive | Meaning |
|---|---|
| `max-age=N` | freshness for N seconds |
| `s-maxage=N` | freshness for shared caches |
| `public` | explicitly allows shared caching |
| `private` | intended for a private cache |
| `no-store` | do not store the response |
| `no-cache` | may store, but must revalidate before reuse |
| `must-revalidate` | do not serve stale when validation is required |
| `immutable` | representation declared immutable during its freshness |

> [!warning]
> `no-cache` **does not mean** "disable the cache". To prevent storage, use `no-store` as needed.

## 10.3 Versioned Resources

For an asset whose URL contains a hash:

```text
/app.8b78c41.js
```

it is often possible to use:

```http
Cache-Control: public, max-age=31536000, immutable
```

A new version receives a new URL.

## 10.4 ETag and Validation

Initial response:

```http
ETag: "v42-a91c"
Cache-Control: no-cache
```

Revalidation:

```http
If-None-Match: "v42-a91c"
```

If unchanged:

```http
HTTP/1.1 304 Not Modified
```

The server then avoids sending the full representation.

## 10.5 Last-Modified

```http
Last-Modified: Sat, 29 Aug 2026 10:00:00 GMT
```

The client can send:

```http
If-Modified-Since: Sat, 29 Aug 2026 10:00:00 GMT
```

`ETag` can be more precise and flexible than a modification date.

## 10.6 If-Match and Optimistic Concurrency

`ETag` is not only useful for caching.

Assume:

```http
GET /documents/42

ETag: "version-7"
```

The client then modifies:

```http
PUT /documents/42
If-Match: "version-7"
Content-Type: application/json

...
```

If someone modified the resource in the meantime:

```http
HTTP/1.1 412 Precondition Failed
```

This avoids silently overwriting a concurrent modification.

## 10.7 Vary

```http
Vary: Accept-Encoding
```

indicates that the response choice depends on this request header.

Be careful with:

```http
Vary: *
```

and overly fragmented cache keys.

## 10.8 stale-while-revalidate and stale-if-error

These extensions enable resilience strategies:

```http
Cache-Control: public, max-age=60, stale-while-revalidate=30, stale-if-error=86400
```

They can improve latency and availability when used correctly.

## 10.9 Cache and Private Data

Never assume a CDN automatically understands application sensitivity.

For personal or authenticated data, explicitly define the desired policy.

# 11. Cookies, State, and Sessions

## 11.1 Set-Cookie and Cookie

The server defines:

```http
Set-Cookie: session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

The browser can then send:

```http
Cookie: session=abc123
```

## 11.2 Important Attributes

### Secure

```text
Secure
```

The cookie is only transmitted in a secure context.

### HttpOnly

```text
HttpOnly
```

Prevents access via JavaScript using `document.cookie`.

This reduces some impacts of XSS, without making XSS harmless.

### SameSite

Values:

```text
Strict
Lax
None
```

`SameSite=None` should generally be accompanied by `Secure`.

SameSite is a tool for reducing CSRF risk, not a universal authorization policy.

### Path and Domain

They control the scope of cookie transmission.

It is often preferable to keep the scope as narrow as possible.

## 11.3 Cookie Prefixes

Robust example:

```http
Set-Cookie: __Host-session=...; Secure; HttpOnly; Path=/; SameSite=Lax
```

The `__Host-` prefix imposes useful constraints when the browser recognizes it.

## 11.4 Partitioned Cookies / CHIPS

Modern browsers may support:

```http
Set-Cookie: __Host-widget=...; Secure; SameSite=None; Path=/; Partitioned
```

The third-party cookie is then partitioned by the top-level site, reducing certain forms of cross-site tracking.

## 11.5 Server-Side Sessions

Classic architecture:

```text
Cookie : identifiant aléatoire opaque
          │
          v
Stockage serveur : utilisateur, expiration, droits, CSRF, etc.
```

The cookie does not necessarily need to contain all session data.

## 11.6 Rotation and Invalidation

After authentication or privilege changes:

- regenerate the session ID if necessary;
- properly expire old sessions;
- set an absolute and/or inactive expiration;
- plan for revocation.

# 12. Authentication and Authorization

## 12.1 Two Distinct Concepts

```text
Authentification : qui es-tu ?
Autorisation     : as-tu le droit de faire cela ?
```

HTTP provides mechanisms and headers usable by authentication schemes, but the business logic for authorization belongs to the application.

## 12.2 WWW-Authenticate and Authorization

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api"
```

Client:

```http
Authorization: Bearer <access-token>
```

## 12.3 Basic

HTTP Basic encodes credentials; it does not encrypt them itself.

It should only be used over a properly secured HTTPS channel in an appropriate context.

## 12.4 Bearer

A Bearer token grants authority to the holder.

Consequence:

- do not put it in a URL;
- do not log it;
- use TLS;
- limit duration, audience, and scopes;
- protect client-side storage.

See [[OAuth OpenID]].

## 12.5 Bearer Is Not JWT

`Bearer` describes the **method of presenting** the token.

`JWT` describes a **possible format**.

A Bearer token can be opaque or be a JWT.

## 12.6 API Keys

An API key is generally a static or semi-static application secret.

It must be:

- transmitted in a designated field;
- stored outside of the source code;
- rotatable;
- limited in privileges;
- monitored.

## 12.7 HTTP Message Signatures

RFC 9421 defines a standard mechanism for signing certain components of an HTTP message.

It can protect, depending on the selected profile:

- method;
- URI;
- certain headers;
- a digest of the content.

It does not replace TLS: these are different properties.

# 13. HTTPS, TLS, certificates, and HSTS

## 13.1 HTTPS

HTTPS is the use of HTTP semantics with TLS cryptographic protection.

It primarily provides:

- confidentiality;
- connection integrity;
- server authentication;
- optionally mutual authentication via certificate.

## 13.2 SSL is historical

The term "SSL certificate" is still sometimes used, but historical SSL protocols are obsolete.

The modern term is **TLS**.

## 13.3 Certificate

A certificate links an identity, typically a DNS name, to a public key via a chain of trust.

The client checks, among other things:

- certificate chain;
- validity period;
- domain name;
- trust policies;
- cryptographic parameters.

## 13.4 TLS 1.3

TLS 1.3 is the modern reference version. TLS 1.2 remains present for compatibility in many environments.

Older versions should not be maintained without strong justification.

## 13.5 ALPN

**ALPN** allows negotiating the application protocol within TLS:

```text
h2
http/1.1
```

To diagnose:

```bash
openssl s_client -connect example.org:443 -servername example.org -alpn h2,http/1.1
```

## 13.6 HSTS

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

HSTS instructs the browser to prefer HTTPS for the specified host for the duration defined.

Deployment of `includeSubDomains` or the preload must be done with caution: it must be certain that subdomains are compatible.

## 13.7 mTLS

TLS can also authenticate the client via certificate.

This may be relevant for:

- internal infrastructure;
- machine-to-machine APIs;
- industrial environments;
- systems with high network identity requirements.

It is not an automatic replacement for application-level authorization.

# 14. Browser security: origin, CORS, CSP, and related policies

## 14.1 Same-Origin Policy

The browser applies a security policy around the origin.

Two URLs with different schemes, hosts, or ports are generally not of the same origin.

This policy limits certain JavaScript interactions between origins.

## 14.2 CORS

**CORS** allows a server to indicate under what conditions code executed in an origin can access its responses.

Example:

```http
Access-Control-Allow-Origin: https://app.example.org
```

> [!warning]
> CORS is **not an authentication mechanism** and does not protect an API against non-browser clients such as `curl`.

## 14.3 Preflight

The browser may send:

```http
OPTIONS /api/orders HTTP/1.1
Origin: https://app.example.org
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization, content-type
```

Response:

```http
Access-Control-Allow-Origin: https://app.example.org
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
```

## 14.4 Credentials

For CORS requests with credentials:

```http
Access-Control-Allow-Credentials: true
```

A permissive configuration should be avoided. In particular, rules around `*` and credentials must be understood rather than circumvented.

## 14.5 CSP

**Content Security Policy** reduces the risk of unauthorized content execution.

Simple example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

A robust CSP is a layered defense against XSS; it does not replace proper escaping and the absence of injection.

## 14.6 Clickjacking

Modern policy:

```http
Content-Security-Policy: frame-ancestors 'none'
```

The historical field:

```http
X-Frame-Options: DENY
```

is still encountered.

## 14.7 Referrer-Policy

```http
Referrer-Policy: strict-origin-when-cross-origin
```

controls the referer information sent.

## 14.8 MIME sniffing

```http
X-Content-Type-Options: nosniff
```

reduces certain unwanted browser type detection behaviors.

## 14.9 COOP, COEP, and CORP

Depending on the need, advanced applications may use:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin
```

These policies are particularly important for certain cross-origin isolation scenarios.

## 14.10 Fetch Metadata

Fields such as:

```http
Sec-Fetch-Site
Sec-Fetch-Mode
Sec-Fetch-Dest
```

can provide the server with additional signals about the browser context of a request.

They can contribute to a defense-in-depth strategy against certain cross-site requests.

# 15. Proxies, reverse proxies, CDN, and intermediaries

## 15.1 Forward proxy

The client explicitly knows the proxy:

```text
Client -> Proxy -> Internet
```

## 15.2 Reverse proxy

The client believes it is communicating directly with the public service:

```text
Client -> Nginx/HAProxy/Envoy/CDN -> Application
```

A reverse proxy can:

- terminate TLS;
- balance traffic;
- compress data;
- cache content;
- apply rate limiting;
- centralize logs.

## 15.3 CDN

A CDN brings copies or processing closer to the client.

It can improve:

- latency;
- throughput;
- availability;
- load absorption.

However, it also introduces:

- a cache key;
- invalidation rules;
- cache poisoning risks;
- an additional dependency.

## 15.4 Client information

A reverse proxy can forward information such as:

```http
Forwarded: for=192.0.2.60;proto=https;host=example.org
```

or the widely used `X-Forwarded-*` families.

> [!warning]
> An application should only trust these fields when they originate from a **trusted, controlled proxy**. Otherwise, an Internet client could forge them.

## 15.5 Trust chain

It's important to know where TLS terminates:

```text
Client --TLS--> CDN --TLS--> reverse proxy --HTTP/TLS--> application
```

If an internal segment is unencrypted, it must be explicitly assumed in the threat model.

# 16. Designing HTTP APIs

## 16.1 HTTP is not REST

REST is an architectural style. HTTP is a protocol.

An API using JSON and HTTP is not automatically RESTful.

## 16.2 Resource-oriented URIs

Prefer:

```text
GET    /users/42
POST   /orders
DELETE /sessions/991
```

over artificial RPC when resource semantics apply:

```text
POST /getUser
POST /deleteSession
```

However, do not force REST when a business operation genuinely resembles a command:

```text
POST /payments/42/capture
```

may be clearer than an artificial representation.

## 16.3 Choosing status codes

Example of synchronous creation:

```http
POST /users
-> 201 Created
Location: /users/42
```

Asynchronous processing:

```http
POST /exports
-> 202 Accepted
Location: /jobs/123
```

Successful deletion with no response:

```http
DELETE /users/42
-> 204 No Content
```

## 16.4 Structured errors

Avoid:

```json
{"error":"bad"}
```

without a stable structure.

An API should define a consistent format, for example:

```json
{
  "type": "https://api.example.org/problems/invalid-email",
  "title": "Adresse invalide",
  "status": 422,
  "detail": "Le domaine n'est pas accepté",
  "instance": "/requests/abc123"
}
```

## 16.5 Idempotency-Key

For certain POST operations sensitive to repetition, an application may define an application-level idempotency mechanism:

```http
Idempotency-Key: 7bd3f2bd-...
```

The server must precisely define the duration, scope, and covered parameters.

This is not an automatic property of HTTP.

## 16.6 Pagination

Approaches:

```text
?page=3&limit=50
```

or cursor-based:

```text
?cursor=eyJpZCI6...
```

The cursor-based approach is often more robust on highly mutable sets.

## 16.7 Versioning

Common options:

```text
/api/v1/users
```

or media type/version negotiation.

The most important aspect is to define a stable compatibility and deprecation policy.

## 16.8 Rate limiting

The server may return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

The client should use backoff and jitter rather than immediately retrying.

## 16.9 REST, GraphQL, and gRPC

- REST: resources and visible HTTP semantics;
- GraphQL: often a single HTTP endpoint with the GraphQL application protocol;
- gRPC: strongly typed RPC, commonly over HTTP/2, with other transports/evolutions depending on the ecosystem.

The right choice depends on the problem.

# 17. Streaming and real-time communications

## 17.1 HTTP streaming responses

An HTTP response can be produced incrementally.

HTTP/1.1 can use chunked encoding; HTTP/2 and HTTP/3 use their own framing.

Therefore, the application server should not depend on the specific detail `Transfer-Encoding: chunked` to express the general concept of streaming.

## 17.2 Server-Sent Events

SSE uses HTTP and a stream:

```http
Content-Type: text/event-stream
Cache-Control: no-cache
```

Content:

```text
event: message
data: {"value": 42}

```

Advantages:

- simplicity;
- browser reconnection;
- ideal for server-to-client communication.

## 17.3 WebSocket

WebSocket provides persistent bidirectional communication.

With HTTP/1.1, it historically uses `Upgrade`:

```http
Connection: Upgrade
Upgrade: websocket
```

HTTP/2 and HTTP/3 use extended tunnel/CONNECT mechanisms rather than the same global connection mechanism.

## 17.4 Long polling

The client leaves a request open until an event becomes available, then restarts.

This technique remains occasionally useful for compatibility but is less elegant than SSE/WebSocket depending on the case.

## 17.5 WebTransport

WebTransport leverages HTTP/3/QUIC to provide modern communications with streams and datagrams in supported environments.

It is suitable for certain real-time cases where WebSocket is not ideal.

# 18. HTTP Performance

## 18.1 Measure before optimizing

Key metrics to observe:

- DNS;
- TCP or QUIC connection;
- TLS handshake;
- TTFB;
- transferred size;
- cache hit rate;
- number of requests;
- network loss;
- server time;
- Core Web Vitals for the Web.

## 18.2 Reuse connections

Constantly opening new connections adds:

- transport handshake;
- TLS handshake;
- slow start;
- CPU.

Connection pools are fundamental on the HTTP client side.

## 18.3 HTTP/2 and HTTP/3

They reduce the need to artificially multiply connections or domains solely to work around HTTP/1.1 limitations.

Older techniques like **domain sharding** can be counterproductive.

## 18.4 Cache-first

An octet served from a local cache does not need to traverse the network.

Before micro-optimizing the protocol, verify:

- asset caching;
- validation;
- compression;
- image size;
- invalidation.

## 18.5 Preload and preconnect

HTML can suggest:

```html
<link rel="preconnect" href="https://cdn.example.org">
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
```

Use with caution: too much preload can waste bandwidth and priority.

## 18.6 103 Early Hints

The server can begin transmitting certain hints before the final response.

This allows the browser to start network operations earlier.

## 18.7 Priority

RFC 9218 enables a simple, version-independent signal:

```http
Priority: u=0
```

Priority remains a signal, not an absolute guarantee of scheduling.

## 18.8 Compression and CPU

Brotli at maximum level can reduce size but significantly increase CPU cost.

Strategies:

- precompress static assets;
- choose a reasonable level for dynamic;
- measure the trade-off.

# 19. Diagnostics and Observability

## 19.1 curl

Display headers and connection details:

```bash
curl -v https://example.org/
```

Only response headers:

```bash
curl -I https://example.org/
```

Force HTTP/1.1:

```bash
curl --http1.1 -I https://example.org/
```

Request HTTP/2 when the curl build supports it:

```bash
curl --http2 -I https://example.org/
```

HTTP/3 depends on the version of curl installed:

```bash
curl --http3 -I https://example.org/
```

## 19.2 Display timing with curl

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup}\nconnect=%{time_connect}\ntls=%{time_appconnect}\nttfb=%{time_starttransfer}\ntotal=%{time_total}\n' \
  https://example.org/
```

## 19.3 JSON request

```bash
curl -sS https://api.example.org/users \
  -H 'Accept: application/json'
```

POST:

```bash
curl -sS https://api.example.org/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ada"}'
```

`-d` implies POST in the usual case; `-X POST` is often unnecessary.

## 19.4 Test cache validation

```bash
curl -i https://example.org/app.js
```

Then:

```bash
curl -i https://example.org/app.js \
  -H 'If-None-Match: "etag-obtenu"'
```

## 19.5 Browser DevTools

The Network tab allows inspecting:

- protocol;
- timing;
- initiator;
- size;
- cache;
- headers;
- preflight CORS;
- cookies;
- priority.

## 19.6 openssl

Inspect TLS and ALPN:

```bash
openssl s_client \
  -connect example.org:443 \
  -servername example.org \
  -alpn h2,http/1.1
```

## 19.7 Structured logs

A useful HTTP log ideally contains:

- timestamp;
- request ID;
- method;
- normalized route;
- status;
- duration;
- bytes;
- protocol;
- upstream service;
- structured error.

Avoid logging:

```text
Authorization
Cookie complet
mot de passe
jeton CSRF
corps sensible
```

## 19.8 Correlation ID / traceparent

For distributed systems, propagate a trace identity rather than trying to reconstruct the path afterward.

W3C Trace Context uses, among others:

```http
traceparent: ...
```

# 20. Deployment and Operations

## 20.1 TLS termination

Common architecture:

```text
Internet
   |
HTTPS
   v
Reverse proxy / load balancer
   |
HTTP interne ou TLS interne
   v
Application
```

The choice of the second segment depends on the threat model.

## 20.2 Timeouts

Always define timeouts:

- connection;
- read;
- write;
- upstream;
- idle;
- total duration.

Without a timeout, a slow dependency can gradually exhaust resources.

## 20.3 Limits

Define:

- maximum field size;
- maximum content size;
- number of connections;
- throughput;
- concurrency;
- processing duration.

## 20.4 Graceful shutdown

During deployment:

1. remove the instance from the load balancer;
2. reject new requests;
3. complete ongoing requests within a limit;
4. cleanly close connections.

## 20.5 Health checks

Distinguish:

```text
liveness  : le processus fonctionne-t-il ?
readiness : peut-il recevoir du trafic ?
```

A readiness check must not return `200` if the service knows it can no longer properly handle traffic.

## 20.6 Retry

Do not blindly retry every request.

Retries must account for:
- idempotency;
- status;
- timeout;
- global budget;
- backoff;
- jitter.

Otherwise, an incident can escalate into a **retry storm**.

# 21. Advanced HTTP Security

## 21.1 Request smuggling

A parsing discrepancy between two intermediaries may allow requests to be interpreted differently.

Measures:
- strict parsing;
- up-to-date components;
- rejecting ambiguities;
- front/back testing;
- avoiding inconsistent intermediary chains.

## 21.2 Response splitting / CRLF injection

User data must never be naively concatenated into raw HTTP field syntax.

Use framework APIs instead of:

```python
# Mauvaise idée conceptuelle
header = "X-Name: " + user_input
```

## 21.3 Host header attacks

Do not generate security-sensitive links from an unvalidated `Host`.

Examples:
- password reset;
- activation URLs;
- signed callbacks.

The application must know its authorized public origins.

## 21.4 Cache poisoning

A cache can be poisoned if its key does not account for an input that actually changes the response.

Verify:
- which fields/query parameters are part of the key;
- `Vary`;
- normalization;
- cookies;
- redirects;
- `Host`/forwarded headers.

## 21.5 Cache deception

A poor interaction between dynamic routing and static cache rules may make private responses cacheable under a misleading URL.

Always explicitly define cache policies for authenticated routes.

## 21.6 TLS is not enough

TLS protects the connection between two peers.

It does not fix:
- XSS;
- CSRF;
- SQL injections;
- incorrect permissions;
- client-side exposed secrets;
- SSRF;
- compromised dependencies.

## 21.7 SSRF and server-side HTTP clients

When a server accepts a URL provided by a user and then makes the request itself, it can become a relay to:
- internal network;
- cloud metadata;
- localhost;
- administrative services.

Defenses:
- allowlisting where possible;
- DNS/IP validation;
- blocking internal networks;
- limiting redirects;
- controlled outbound proxy;
- timeouts and maximum size.

## 21.8 Secrets in URLs

Avoid:

```text
https://example.org/callback?token=SECRET
```

URLs may appear in:
- history;
- logs;
- analytics;
- `Referer`;
- screenshots.

## 21.9 Content-Digest

RFC 9530 defines:

```http
Content-Digest: sha-256=:...:
```

to express a cryptographic digest of the content.

This allows verifying the application-level integrity of the content, independently of the integrity of a given connection.

## 21.10 Message signatures

RFC 9421 can cover components such as:

```text
@method
@target-uri
content-digest
content-type
```

A properly designed signature must specify:
- covered components;
- algorithm;
- key;
- expiration;
- nonce when necessary;
- replay prevention strategy.

# 22. Modern HTTP extensions

## 22.1 103 Early Hints

Allows the server to quickly send resource hints while the final response is still being prepared.

## 22.2 Extensible Priorities

RFC 9218 standardizes the `Priority` field independently of HTTP/2 or HTTP/3.

## 22.3 Structured Fields RFC 9651

New fields can use a common structured grammar instead of creating incompatible syntax per field.

## 22.4 Digest Fields RFC 9530

Main fields:
```text
Content-Digest
Repr-Digest
Want-Content-Digest
Want-Repr-Digest
```

They replace the old HTTP `Digest` field defined by RFC 3230.

## 22.5 HTTP Message Signatures RFC 9421

Allows creating signatures covering selected HTTP components and their metadata.

## 22.6 Alt-Svc

```http
Alt-Svc: h3=":443"; ma=86400
```

Allows announcing an alternative service for the same origin.

## 22.7 Extended CONNECT

Modern versions of HTTP use CONNECT extensions to build stream-based tunnels and support protocols like WebSocket or certain UDP transport forms.

## 22.8 HTTP Datagrams and MASQUE

The modern HTTP ecosystem can transport certain datagrams/tunnels over HTTP/3, particularly within the MASQUE working group.

This illustrates that HTTP is becoming an **extensible application-layer transport substrate**, not just a document protocol.

# 23. Choosing Between HTTP and Other Protocols

## 23.1 Classic HTTP

Preferred for:

- Web pages;
- Public APIs;
- CRUD operations;
- Downloads;
- Interoperable services;
- Easy traversal of existing infrastructure.

## 23.2 SSE

Simple choice for:

```text
serveur -> navigateur
```

with continuous events.

## 23.3 WebSocket

Appropriate choice when:

- Real-time bidirectional communication;
- Persistent application protocol;
- Low message overhead.

## 23.4 MQTT

See [[Sécurité des IOT en python avec SCADA]].

MQTT is often preferable for:

- IoT;
- Pub/sub;
- Intermittent clients;
- Dedicated brokers.

## 23.5 gRPC

Interesting for:

- Inter-service communications;
- Protobuf schemas;
- Generated code;
- Streaming RPC.

## 23.6 Native QUIC

Use QUIC directly only if you genuinely need a custom application protocol and accept the associated complexity.

HTTP/3 already provides many of QUIC's advantages with a standard HTTP ecosystem.

# 24. Practical Exercises

## Exercise 1 — Read a Raw HTTP/1.1 Transaction

Objective: Understand HTTP/1.1 syntax.

With a clear-text lab server:

```bash
printf 'GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' \
  | nc 127.0.0.1 8080
```

Questions:

1. What is the status line?
2. Where do headers begin?
3. How are headers separated from content?
4. What is the method?
5. What would differ in HTTP/2?

## Exercise 2 — Explore a Site with curl

```bash
curl -v https://example.org/
curl -I https://example.org/
curl --http1.1 -I https://example.org/
```

If the build supports it:

```bash
curl --http2 -I https://example.org/
curl --http3 -I https://example.org/
```

Observe:

- HTTP version;
- Certificate;
- Status;
- Redirects;
- Cache;
- Compression;
- HSTS.

## Exercise 3 — Methods and Status Codes

Create a small test API with:

```text
GET    /notes
POST   /notes
GET    /notes/{id}
PUT    /notes/{id}
PATCH  /notes/{id}
DELETE /notes/{id}
```

Define expected status codes for:

- Creation;
- Missing resource;
- Invalid JSON;
- Conflict;
- Deletion.

## Exercise 4 — Cache and ETag

Construct a response:

```http
Cache-Control: no-cache
ETag: "v1"
```

Then send:

```http
If-None-Match: "v1"
```

Have the server return `304` when content hasn't changed.

Then modify the version and observe the `200` response.

## Exercise 5 — Concurrency with If-Match

Scenario: Two clients read:

```http
ETag: "42"
```

Client A modifies with:

```http
If-Match: "42"
```

The resource moves to version `43`.

Client B attempts again:

```http
If-Match: "42"
```

The server must respond:

```http
412 Precondition Failed
```

## Exercise 6 — Secure Cookies

Create a lab session with:

```http
Set-Cookie: __Host-session=...; Secure; HttpOnly; Path=/; SameSite=Lax
```

Observe in DevTools:

- Scope;
- Expiration;
- Secure;
- HttpOnly;
- SameSite.

Then test cookie deletion.

## Exercise 7 — CORS

Configure two origins:

```text
https://app.example.test
https://api.example.test
```

Allow only the first one.

Observe:

- Simple request;
- Preflight;
- `Origin`;
- `Access-Control-Allow-Origin`;
- Credentials.

Then verify that `curl` isn't "blocked by CORS": it's the browser that enforces the policy.

## Exercise 8 — TLS and ALPN

```bash
openssl s_client \
  -connect example.org:443 \
  -servername example.org \
  -alpn h2,http/1.1
```

Identify:

- TLS protocol;
- Certificate;
- Chain;
- Negotiated ALPN.

## Exercise 9 — Reverse Proxy

Deploy:

```text
curl -> Nginx -> application
```

Have it forward:

- Host;
- Original scheme;
- Client address according to policy;
- Request ID.

Then verify that the application trusts only the controlled proxy.

## Exercise 10 — HTTP/2 and HTTP/3

With a compatible server:

1. Compare HTTP/1.1 and HTTP/2;
2. Observe a single multiplexed connection;
3. Test HTTP/3 if available;
4. Simulate a fallback;
5. Capture `Alt-Svc` when present.

## Lab 11 — Field Security Audit

Audit an application and search for:

```text
HSTS
CSP
Referrer-Policy
X-Content-Type-Options
cookies Secure/HttpOnly/SameSite
CORS
Cache-Control
```

Justify each value instead of blindly applying a checklist.

## Lab 12 — Robust HTTP API Mini-Project

Create a document API with:

- JSON;
- authentication;
- `ETag`;
- `If-Match`;
- pagination;
- structured errors;
- rate limiting;
- correlated logs;
- HTTPS;
- automated tests;
- reverse proxy.

### Success Criteria

The project must demonstrate:

1. Consistent method choices;
2. Correct status codes;
3. Absence of secrets in URLs;
4. Explicitly defined cache;
5. Proper concurrency handling;
6. Timeouts;
7. Minimal CORS;
8. Cookies or tokens correctly protected;
9. Observability;
10. Documentation of security invariants.

# 25. Synthesis, Checklist, and References

## 25.1 Key Mental Model to Remember

```text
URI -> ressource
       |
       +--> représentation

client -- requête --> serveur
client <-- réponse -- serveur

sémantique commune
  |
  +-- HTTP/1.1 : framing textuel sur TCP
  +-- HTTP/2   : framing binaire multiplexé sur TCP
  +-- HTTP/3   : framing binaire sur QUIC/UDP
```

## 25.2 Design Checklist

Before deploying a HTTP service to production, verify:

### Semantics

- [ ] Consistent methods;
- [ ] Status codes consistent with actual outcomes;
- [ ] `PUT` and `PATCH` correctly distinguished;
- [ ] Idempotency understood;
- [ ] Structured errors.

### Representations

- [ ] Correct `Content-Type`;
- [ ] Explicit charset when relevant;
- [ ] Measured compression;
- [ ] Maximum size defined;
- [ ] Negotiation documented.

### Cache

- [ ] explicit `Cache-Control` policy;
- [ ] private data not exposed to a shared cache;
- [ ] `ETag` or validators if useful;
- [ ] `Vary` correctly set;
- [ ] versioned and immutable assets where possible.

### Security

- [ ] HTTPS wherever necessary;
- [ ] modern TLS;
- [ ] HSTS properly implemented;
- [ ] cookies with Secure/HttpOnly/SameSite;
- [ ] restrictive CORS;
- [ ] appropriate CSP;
- [ ] no secrets in URL/logs;
- [ ] size limits;
- [ ] strict parsing;
- [ ] trusted proxies explicitly configured.

### Operations

- [ ] timeouts;
- [ ] bounded retries;
- [ ] graceful shutdown;
- [ ] readiness/liveness checks;
- [ ] structured logs;
- [ ] traces;
- [ ] metrics;
- [ ] HTTP version support/fallback tested.

## 25.3 Common Mistakes to Avoid

| Error | Correction |
|---|---|
| "HTTP is a text protocol" | Only HTTP/1.x has a textual message syntax; HTTP/2 and 3 are binary |
| "POST creates" | POST requests processing; "create" is only a common usage |
| "PUT updates" | PUT creates/replaces the target state; PATCH is often the partial update tool |
| "DELETE is not idempotent" | The requested effect is idempotent even if responses may differ |
| "no-cache disables caching" | no-cache allows storage but enforces revalidation |
| "HTTPS = HTTP on port 443" | HTTPS describes HTTP secured by TLS; 443 is the usual default port |
| "HTTP/3 = HTTP/2 over UDP" | HTTP/3 uses QUIC, a true secure multi-stream transport |
| "CORS protects my API" | CORS is a policy imposed by browsers |
| "TLS secures the entire application" | TLS does not replace authorization, nor XSS/CSRF/injection prevention |
| "Bearer = JWT" | Bearer is a presentation mode; JWT is a format | 

## 25.4 Main normative references

- RFC 9110 — *HTTP Semantics*: <https://www.rfc-editor.org/rfc/rfc9110>
- RFC 9111 — *HTTP Caching*: <https://www.rfc-editor.org/rfc/rfc9111>
- RFC 9112 — *HTTP/1.1*: <https://www.rfc-editor.org/rfc/rfc9112>
- RFC 9113 — *HTTP/2*: <https://www.rfc-editor.org/rfc/rfc9113>
- RFC 9114 — *HTTP/3*: <https://www.rfc-editor.org/rfc/rfc9114>
- RFC 9000 — *QUIC: A UDP-Based Multiplexed and Secure Transport*: <https://www.rfc-editor.org/rfc/rfc9000>
- RFC 9001 — *Using TLS to Secure QUIC*: <https://www.rfc-editor.org/rfc/rfc9001>
- RFC 9204 — *QPACK*: <https://www.rfc-editor.org/rfc/rfc9204>
- RFC 9218 — *Extensible Prioritization Scheme for HTTP*: <https://www.rfc-editor.org/rfc/rfc9218>
- RFC 9651 — *Structured Field Values for HTTP*: <https://www.rfc-editor.org/rfc/rfc9651>
- RFC 9530 — *Digest Fields*: <https://www.rfc-editor.org/rfc/rfc9530>
- RFC 9421 — *HTTP Message Signatures*: <https://www.rfc-editor.org/rfc/rfc9421>
- RFC 9931 — *Security Considerations for Optimistic Protocol Transitions in HTTP/1.1*: <https://www.rfc-editor.org/rfc/rfc9931>
- RFC 10008 — *The HTTP QUERY Method*: <https://www.rfc-editor.org/rfc/rfc10008>
- RFC 9460 — *Service Binding and Parameter Specification via the DNS (SVCB and HTTPS Resource Records)*: <https://www.rfc-editor.org/rfc/rfc9460>

## 25.5 Educational Resources

- MDN Web Docs — HTTP: <https://developer.mozilla.org/fr/docs/Web/HTTP>
- HTTP Working Group: <https://httpwg.org/>
- curl: <https://curl.se/docs/>

## 25.6 Related Courses

- [[Les protocoles de communications]]
- [[HTML]]
- [[CSS]]
- [[Javascript]]
- [[SEO]]
- [[OAuth OpenID]]
- [[Sécurité avancée sous Linux]]
- [[Sécurité des IOT en python avec SCADA]]

# Conclusion

HTTP is less of a "web page protocol" than an **universal interface for resource manipulation and representation exchange**.

The three major versions must be understood together:

- HTTP/1.1 remains widely used and fundamental for understanding messages and intermediaries;
- HTTP/2 introduces binary framing, header compression, and multiplexing over TCP;
- HTTP/3 retains the same semantics but relies on QUIC to improve stream independence and connection mobility.

True mastery of HTTP comes primarily from understanding its semantics: **methods, preconditions, caching, headers, status codes, security, and intermediary behavior**. These mechanisms enable the construction of faster, more secure, and easier-to-operate applications.
