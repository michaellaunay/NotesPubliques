---
schema_version: 1
uid: 01M02EX5BE3PNHK7BY5E481V39
titre: Communication Protocols
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- reseaux
- protocoles
- tcp-ip
- internet
resume: 'Complete course on network protocols: OSI/TCP-IP models, Ethernet and Wi-Fi, IPv4/IPv6, routing, TCP/UDP/QUIC, DNS, DHCP, TLS, HTTP, messaging, VPN, IoT, decentralized protocols, diagnostics and security.'
niveau: intermediaire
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
uid_source: 01M02EX5BEJNF043C7ZKR35C7W
empreinte_source: 18d28b60d3814acf150afcf9c4dc9adf
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 14 — Réseau et outils TCP IP|14]].

# Communication Protocols

> [!abstract] Objective
> Understand how machines communicate, layer by layer: OSI and TCP/IP models, Ethernet and Wi-Fi, IPv4 and IPv6, routing, TCP, UDP, and QUIC, DNS and DHCP, TLS, HTTP, email, VPN, IoT protocols, and decentralized protocols, with diagnostic tools and security best practices.

See also: [[HTTP]], [[IPFS]], [[Sécurité des IOT en python avec SCADA]], [[Sécurité avancée sous Linux]], [[Postfix]], [[Docker]].

# Table of Contents

1. What is a communication protocol?
2. What is a network?
3. Why are protocols organized in layers?
4. The OSI and TCP/IP models
5. Encapsulation and data units
6. A short history of the Internet
7. Physical and data link layers
8. Wi-Fi
9. ARP and Neighbor Discovery
10. The IP protocol
11. IPv4
12. IPv6
13. ICMP and ICMPv6
14. IP routing
15. Ports and sockets
16. TCP
17. UDP
18. TCP or UDP?
19. QUIC
20. DNS
21. DHCP
22. TLS
23. HTTP
24. Email
25. SSH and file transfer
26. NTP and time synchronization
27. VPN and tunnels
28. IoT and application messaging protocols
29. Peer-to-peer and decentralized protocols
30. Multicast, broadcast, and anycast
31. Unicast, client-server, and publish/subscribe
32. RPC and API protocols
33. Compression and encoding
34. Common ports
35. Network security: fundamental principles
36. Common attacks and issues
37. Network diagnostics under Linux
38. Capturing with tcpdump
39. Wireshark
40. Layered diagnostic method
41. How to choose a protocol?
42. Protocols and containers
43. Protocols and Kubernetes
44. Protocols and cloud
45. Network observability
46. Network performance
47. Common conceptual errors
48. Lab 1 — Observe your network configuration
49. Lab 2 — Understand DNS
50. Lab 3 — TCP with netcat
51. Lab 4 — UDP with netcat
52. Lab 5 — Observe TLS
53. Lab 6 — Analyze HTTP
54. Lab 7 — DNS capture
55. Lab 8 — Trace a path
56. Lab 9 — IPv6
57. Lab 10 — Mini TCP service in Python
58. Lab 11 — Compare TCP and QUIC conceptually
59. Lab 12 — Diagnose a complete failure
60. Final project — Build and document a network service
61. Protocol analysis checklist
62. Summary table
63. Glossary
64. Main references
65. Conclusion

# 1. What is a communication protocol?

A **communication protocol** is a set of rules enabling multiple systems to communicate in a predictable and interoperable manner.

A protocol typically defines:

- the **syntax** of messages;
- their **semantics**;
- the order of exchanges;
- how errors are signaled;
- possible delays and retransmissions;
- rules for opening and closing a communication;
- sometimes authentication, encryption, or capability negotiation mechanisms.

The analogy with a human conversation remains useful:

1. one person initiates contact;
2. the other confirms they are listening;
3. information is exchanged;
4. errors or misunderstandings are optionally reported;
5. the exchange is concluded.

The difference is that an IT protocol must define these rules with sufficient precision so that two implementations written by different teams can work together.

## 1.1 Standard, protocol, format, and API

These concepts are related but distinct.

| Concept | Role | Example |
|---|---|---|
| Protocol | Rules for exchange between peers | TCP, HTTP, DNS |
| Format | Data organization | JSON, CBOR, PNG |
| API | Interface exposed by software | REST API, POSIX |
| Standard | Common specification | RFC, IEEE 802.3, TLS 1.3 |

JSON is therefore not, by itself, a network protocol. An application, however, can define an application protocol that transports JSON messages over HTTP, WebSocket, QUIC, or another transport.

## 1.2 RFCs

Much of the Internet's protocols are described in documents called **RFCs** (*Request for Comments*), published notably by the IETF.

Not all RFCs have the same status. Some are:

- Internet standards;
- Proposed standards;
- Best practices;
- Informational documents;
- Historical documents.

Therefore, it is important to avoid thinking that "RFC" automatically means "mandatory and current standard."

# 2. What is a network?

A computer network is a set of systems capable of exchanging data through one or more communication media.

These systems can be:

- computers;
- servers;
- smartphones;
- routers;
- switches;
- connected devices;
- industrial controllers;
- virtual machines;
- containers;
- specialized network equipment.

## 2.1 A postal analogy

One can approximate:

- an **IP address** as a postal address;
- a **port** as a service or mailbox within a building;
- a **router** as a sorting center;
- a **DNS name** as a recipient's name registered in an address book;
- TCP as a reliable delivery service with tracking;
- UDP as sending datagrams without guaranteed delivery;
- TLS as a cryptographic envelope protecting the content.

The analogy quickly becomes imperfect, but it helps to separate functions.

## 2.2 Local and wide-area networks

It is common to distinguish:

- **LAN**: Local Area Network;
- **WLAN**: Wireless Local Area Network;
- **WAN**: Wide Area Network;
- **VPN**: Virtual Private Network, logically built on top of another network;
- **PAN**: Personal Area Network;
- **MAN**: Metropolitan Area Network.

The Internet is a **network of networks** interconnected.

# 3. Why are protocols organized in layers?

Network communication is decomposed into layers to separate responsibilities.

For example:

- Ethernet should not need to know how HTTP works;
- IP should not need to understand the content of an SMTP message;
- an HTTP application generally does not need to know the details of the Wi-Fi signal carrying its packets.

This separation enables:

- modularity;
- interoperability;
- replacing a technology without rewriting all layers;
- troubleshooting by layer;
- specialization of protocols.

# 4. The OSI and TCP/IP models

## 4.1 The OSI model

The OSI model consists of seven conceptual layers.

| Layer | Name | Examples |
|---:|---|---|
| 7 | Application | HTTP, DNS, SMTP, SSH |
| 6 | Presentation | Encoding, formats, encryption depending on context |
| 5 | Session | Logical session management |
| 4 | Transport | TCP, UDP, QUIC |
| 3 | Network | IPv4, IPv6, ICMP |
| 2 | Data Link | Ethernet, Wi-Fi, VLAN |
| 1 | Physical | Copper, fiber, radio |

The OSI model is primarily a teaching tool. Real-world protocols do not always perfectly follow this separation.

## 4.2 The TCP/IP model

The Internet model is generally presented with fewer layers:

```text
Application
Transport
Internet
Accès réseau
```

Example:

```text
HTTP
  ↓
TLS
  ↓
TCP
  ↓
IP
  ↓
Ethernet / Wi-Fi
```

For HTTP/3:

```text
HTTP/3
  ↓
QUIC + TLS 1.3
  ↓
UDP
  ↓
IP
  ↓
Ethernet / Wi-Fi
```

# 5. Encapsulation and data units

When an application sends data, each layer adds its own information.

```text
Données applicatives
        ↓
segment TCP / datagramme UDP
        ↓
paquet IP
        ↓
trame Ethernet ou Wi-Fi
        ↓
signal physique
```

At reception, the reverse operation is called **decapsulation**.

## 5.1 Headers

A header may contain:

- source/destination addresses;
- ports;
- sequence numbers;
- length;
- type of protocol being carried;
- control flags;
- checksums;
- security parameters.

## 5.2 MTU

The **MTU** (*Maximum Transmission Unit*) is the maximum size of a packet that can be directly transmitted over a given link.

Ethernet traditionally uses an IP MTU of 1500 bytes.

A misunderstanding of the MTU can cause:

- fragmentation;
- packet loss;
- tunnel/VPN issues;
- difficult-to-diagnose outages when some packets pass and others do not.

# 6. A Brief History of the Internet

## 6.1 ARPANET

ARPANET emerged in the late 1960s. The first exchange between two nodes on the network occurred in 1969.

Avoid a common historical misconception: **ARPANET did not use TCP/IP from 1969**. Early versions primarily used NCP.

## 6.2 TCP/IP

Work by Vint Cerf, Bob Kahn, and other researchers led to the TCP/IP family.

The **first of January 1983**, ARPANET officially transitioned from NCP to TCP/IP. This date is often cited as a major milestone in the birth of modern Internet.

## 6.3 DNS

As the network grew, manually maintaining a global file associating names and addresses became impractical.

DNS emerged in the 1980s to provide a distributed, hierarchical naming system.

## 6.4 The Web

At the end of the 1980s and beginning of the 1990s, Tim Berners-Lee developed at CERN:

- HTTP;
- HTML;
- URLs;
- the first tools of the World Wide Web.

**The Web is not the Internet**: it is a set of services and protocols operating on top of the Internet.

## 6.5 Modern Internet

Today, the Internet combines, among other things:

- IPv4 and IPv6;
- BGP;
- DNS;
- TLS;
- HTTP/1.1, HTTP/2, and HTTP/3;
- mobile networks;
- CDNs;
- cloud;
- IoT;
- peer-to-peer networks;
- overlay private networks.

# 7. Physical and Link Layers

## 7.1 Ethernet

Ethernet is a family of standardized technologies primarily defined by IEEE 802.3.

An Ethernet frame typically contains:

- destination MAC address;
- source MAC address;
- EtherType or length depending on the format;
- data;
- frame integrity check.

## 7.2 MAC Address

A standard Ethernet MAC address is 48 bits and is often written as:

```text
00:1a:2b:3c:4d:5e
```

It's important to nuance the statement "each card has a unique, hard-coded MAC address":

- manufacturers generally assign a hardware address;
- it can be replaced software-wise;
- many systems now use **MAC address randomization**, particularly to limit Wi-Fi tracking.

A MAC address is not routed end-to-end across the Internet.

When a packet traverses a router, the Layer 2 addresses used on the next link change.

## 7.3 Switch

An Ethernet switch learns associations between:

```text
adresse MAC ↔ port physique/logique
```

It uses this table to forward frames to the correct port.

## 7.4 VLAN

A **VLAN** allows creating multiple logically separated Layer 2 domains on the same switching infrastructure.

IEEE 802.1Q adds a VLAN tag to the Ethernet frame.

Use cases:

- isolating user workstations and servers;
- separating guest network and internal network;
- segmenting telephony, IoT, or administration;
- limiting broadcast domains.

A VLAN alone is not a complete security mechanism: traffic between VLANs must also be filtered at the routing/firewall level.

# 8. Wi-Fi

Wi-Fi is based on the IEEE 802.11 family.

It retains several concepts similar to Ethernet but operates over a shared radio medium.

Key concepts:

- SSID;
- access point;
- association;
- frequency bands;
- channels;
- WPA2/WPA3;
- roaming;
- signal strength and interference.

Wi-Fi security does not replace application-level security. An HTTPS connection should remain protected by TLS even on a WPA3 Wi-Fi network.

# 9. ARP and Neighbor Discovery

## 9.1 ARP in IPv4

ARP determines the MAC address corresponding to an IPv4 address present on the same link.

Conceptual example:

```text
Qui possède 192.168.1.42 ?
Réponse : 192.168.1.42 est à 3c:52:82:aa:bb:cc
```

On Linux:

```bash
ip neigh
```

ARP does not have native authentication. This makes certain spoofing attacks on a LAN possible.

## 9.2 IPv6 does not use ARP

IPv6 uses **Neighbor Discovery**, defined around ICMPv6.

It serves notably to:

- discover neighbors;
- discover routers;
- resolve layer 2 addresses;
- detect unreachable neighbors;
- autoconfigure addresses.

# 10. The IP Protocol

IP provides a packet delivery service between networks.

It is **connectionless**: each packet can be processed independently.

IP does not guarantee:

- delivery;
- order;
- absence of duplication;
- retransmission in case of loss.

These properties are provided by other layers when necessary.

# 11. IPv4

An IPv4 address is 32 bits long.

Example:

```text
192.168.1.10
```

## 11.1 CIDR

A CIDR notation:

```text
192.168.1.0/24
```

means that the first 24 bits designate the network prefix.

A `/24` contains a total of 256 addresses.

## 11.2 Private Networks

Common private IPv4 ranges are:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

They are not routed as public addresses on the Internet.

## 11.3 Loopback

```text
127.0.0.0/8
```

is reserved for IPv4 loopback.

The most commonly used address is:

```text
127.0.0.1
```

## 11.4 NAT

NAT modifies certain addressing information when passing through a router or firewall.

The common case is **source NAT**, allowing multiple private machines to share a single public IPv4 address.

NAT:

- has contributed to extending the lifespan of IPv4;
- complicates the end-to-end connectivity model;
- is not equivalent to a firewall;
- is not required by IPv6 in its standard architecture.

# 12. IPv6

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8:1234::42
```

The prefix `2001:db8::/32` is reserved for documentation.

## 12.1 Address Types

Notable types include:

- global unicast;
- link-local;
- multicast;
- loopback `::1`.

A link-local address typically begins with:

```text
fe80::/10
```

## 12.2 No Broadcast in IPv6

IPv6 does not use the traditional IPv4 broadcast.

It relies notably on multicast for several discovery functions.

## 12.3 SLAAC and DHCPv6

IPv6 can configure hosts via:

- SLAAC;
- DHCPv6;
- or a combination of both.

**Router Advertisements** are fundamental for IPv6 network discovery.

## 12.4 IPv6 Is Not "IPv4 with More Addresses"

IPv6 modifies several aspects:

- header format;
- fragmentation;
- Neighbor Discovery;
- autoconfiguration;
- multicast;
- routing and addressing architecture.

The reference specification is RFC 8200.

# 13. ICMP and ICMPv6

ICMP carries control and error information for IP.

Examples include:

- destination unreachable;
- TTL expired;
- echo request/reply;
- messages necessary for MTU discovery.

## 13.1 Ping

`ping` typically uses ICMP Echo.

```bash
ping example.org
```

The fact that a host does not respond to `ping` does not prove it is offline: ICMP may be filtered.

## 13.2 Traceroute

`traceroute` exploits the decrementing of TTL/Hop Limit to progressively reveal the routers traversed.

```bash
traceroute example.org
```

or:

```bash
tracepath example.org
```

## 13.3 ICMP Should Not Be Blindly Blocked

Blocking all ICMP is a poor practice.

Some messages are essential for:

- Path MTU Discovery;
- IPv6 Neighbor Discovery;
- diagnostics;
- error reporting.

# 14. IP Routing

A router selects the next hop based on its routing table.

On Linux:

```bash
ip route
ip -6 route
```

## 14.1 Default Route

Example:

```text
default via 192.168.1.1
```

It is used when no more specific route matches.

## 14.2 Static Routing

A route can be defined manually.

It is simple for small architectures but difficult to maintain at large scale.

## 14.3 OSPF

OSPF is an **IGP** routing protocol used within an autonomous system.

It relies on link state and calculates the best paths from a known topology.

## 14.4 BGP

BGP is the inter-domain routing protocol of the Internet.

Internet is divided into **autonomous systems** identified by ASNs.

BGP exchanges reachability information and enables the application of routing policies.

It does not simply seek "the shortest path": BGP selection depends on numerous attributes and policies.

## 14.5 RPKI

RPKI allows publishing cryptographically verifiable authorizations indicating which autonomous systems are authorized to announce certain IP prefixes.

This helps limit certain BGP announcement errors or attacks.

# 15. Ports and sockets

Ports belong to the transport layer, primarily TCP and UDP.

They allow distinguishing multiple services on a single IP address.

A network socket is often described by:

```text
protocole + adresse locale + port local + adresse distante + port distant
```

## 15.1 Port ranges

Ports are encoded on 16 bits:

```text
0 à 65535
```

Typically, the following are distinguished:

- system/well-known ports;
- registered ports;
- dynamic/ephemeral ports.

Do not memorize a list of ports as if it were an absolute rule: a service can often be configured on another port.

# 16. TCP

TCP provides a **reliable and ordered byte stream** between two endpoints.

The current reference specification is RFC 9293.

## 16.1 Connection establishment

The classic handshake:

```text
Client                  Serveur
  | ---- SYN ----------> |
  | <--- SYN, ACK ------ |
  | ---- ACK ----------> |
```

## 16.2 Sequence numbers

TCP uses sequence numbers to:

- reconstruct the stream;
- detect losses;
- manage retransmissions;
- reorder bytes.

## 16.3 Acknowledgments

ACKs indicate received data.

When data is lost, TCP can retransmit it.

## 16.4 Window and flow control

The receiver announces a window indicating the amount of data it can accept.

This prevents a fast sender from overwhelming a slower receiver.

## 16.5 Congestion control

TCP also adapts its rate based on the assumed state of the network.

It is important to distinguish:

- **flow control**: protects the receiver;
- **congestion control**: protects the network.

## 16.6 TCP is a stream, not a message protocol

Two `send()` calls do not necessarily correspond to two `recv()` calls.

An application must define its own framing:

- length;
- delimiter;
- binary framing;
- application protocol.

# 17. UDP

UDP provides a simple datagram service.

It does not natively provide:

- connection;
- retransmission;
- order;
- full application-level congestion control;
- delivery guarantee.

This does not mean that a UDP application is necessarily "unreliable." It can implement the necessary mechanisms itself.

Common uses:

- DNS;
- VoIP;
- games;
- telemetry;
- QUIC;
- some VPNs.

# 18. TCP or UDP?

| Requirement | TCP | UDP |
|---|---:|---:|
| Reliable ordered stream | Yes | Not native |
| Independent datagrams | No | Yes |
| Native retransmission | Yes | No |
| Low base overhead | Moderate | Low |
| Multicast | No | Possible |
| Fine control by application | Less | More |

The answer is not simply "TCP reliable, UDP fast." Actual performance depends on the application and the protocol built on top.

# 19. QUIC

QUIC is a transport protocol standardized by RFC 9000.

It operates over UDP but implements itself:

- connections;
- multiplexed streams;
- stream reliability;
- flow control;
- congestion control;
- path migration;
- integration of TLS 1.3.

## 19.1 Why QUIC?

With HTTP/2 over TCP, a TCP loss can temporarily block data from multiple multiplexed streams.

QUIC makes streams more independent at the transport level.

## 19.2 Connection ID

QUIC can identify a connection independently of the IP/port tuple alone.

This facilitates certain network changes, such as switching from Wi-Fi to mobile network.

## 19.3 QUIC is not "UDP without reliability"

UDP is simply the substrate that allows QUIC to be deployed in user space and traverse existing IP infrastructure.

QUIC provides a rich transport semantics on top.

# 20. DNS

DNS is the Internet's distributed naming system.

It associates names with various types of data.

## 20.1 Resolution

When an application requests:

```text
www.example.org
```

it typically queries a **recursive resolver**.

This resolver may then consult:

```text
racine DNS
   ↓
serveurs du TLD
   ↓
serveur faisant autorité
```

## 20.2 Main Record Types

| Type | Usage |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | alias |
| MX | mail |
| TXT | text, SPF, various checks |
| NS | authoritative servers |
| SOA | zone metadata |
| PTR | reverse resolution |
| SRV | service discovery |
| CAA | allowed certificate authorities |
| HTTPS | HTTPS service parameters and modern discovery |

## 20.3 DNS Uses UDP and TCP

The old shortcut "DNS = UDP/53" is incomplete.

DNS can use:

- UDP;
- TCP;
- TLS;
- HTTPS;
- QUIC depending on extensions and deployments.

TCP is notably used when necessary for certain responses or operations.

## 20.4 DNS over TLS

DoT transports DNS over TLS.

Classic reference: RFC 7858.

Default port:

```text
853/TCP
```

## 20.5 DNS over HTTPS

DoH transports DNS queries over HTTPS.

Reference: RFC 8484.

It typically uses:

```text
443/TCP ou HTTP/3 selon le transport HTTPS
```

DoH improves confidentiality along the path to the resolver, but does not make queries "anonymous."

The resolver still sees the queries it processes.

## 20.6 DNSSEC

DNSSEC provides cryptographic validation of the authenticity and integrity of signed DNS data.

DNSSEC does not encrypt DNS queries.

It addresses a different question than DoT/DoH:

- DNSSEC: authenticity/integrity of data;
- DoT/DoH: confidentiality of the transport to the resolver.

# 21. DHCP

DHCP automates network configuration for a client.

For IPv4, a simplified exchange is often summarized as **DORA**:

```text
Discover
Offer
Request
Acknowledgement
```

A DHCP server may provide:

- IP address;
- mask/prefix;
- gateway;
- DNS;
- lease duration;
- other options.

## 21.1 DHCP and Security

DHCP should not be considered an authentication mechanism.

A rogue DHCP server on a LAN may attempt to provide:

- a bad gateway;
- a malicious DNS resolver;
- misconfigured network parameters.

Managed switches can provide mechanisms such as DHCP snooping depending on the environment.

# 22. TLS

TLS protects an application protocol or transported by a higher layer by primarily providing:

- confidentiality;
- integrity;
- server authentication via certificate in common usage;
- optionally client authentication via certificate.

As of August 29, 2026, the reference specification for **TLS 1.3 is RFC 9846**, replacing RFC 8446.

## 22.1 TLS Is Not HTTPS

HTTPS means:

```text
HTTP sur une connexion protégée par TLS
```

TLS is also used by:

- SMTP;
- IMAP;
- LDAP;
- MQTT;
- DNS;
- PostgreSQL;
- many application protocols.

## 22.2 Certificates

In the public web, a server typically presents an X.509 certificate linking a public key to a name.

The client verifies, among other things:

- the certificate chain;
- validity dates;
- the requested name;
- chain constraints;
- the signature.

## 22.3 SNI

SNI allows the client to indicate the name of the server it wishes to connect to during TLS negotiation.

This enables multiple HTTPS sites to share a single IP address.

## 22.4 ALPN

ALPN allows negotiating an application protocol over TLS.

Examples:

```text
h2
http/1.1
```

For HTTP/3, negotiation occurs within the QUIC/TLS context.

## 22.5 TLS Does Not Secure Everything

TLS protects communication along the path between TLS endpoints.

It does not automatically protect against:

- a compromised server application;
- an SQL injection;
- XSS;
- stolen credentials;
- improper authorization;
- log leakage.

# 23. HTTP

HTTP is covered in detail in [[HTTP]].

It is an application protocol based on a request/response model and resource semantics.

## 23.1 HTTP/1.1

HTTP/1.1 uses a textual representation for header lines and typically relies on TCP.

## 23.2 HTTP/2

HTTP/2:

- uses a binary framing;
- multiplexes multiple streams;
- compresses header fields with HPACK;
- typically operates over TLS/TCP in browsers.

## 23.3 HTTP/3

HTTP/3 is defined by RFC 9114.

It transports HTTP semantics over QUIC.

```text
HTTP/3
  ↓
QUIC
  ↓
UDP
  ↓
IP
```

HTTP/3 is therefore not simply "HTTP/2 over UDP".

## 23.4 Methods

Common methods:

```text
GET
HEAD
POST
PUT
PATCH
DELETE
OPTIONS
CONNECT
TRACE
QUERY
```

Since 2026, the **QUERY** method has been standardized by RFC 10008 for certain queries with a request body.

# 24. Email

Email messaging uses several different protocols.

## 24.1 SMTP

SMTP is used to transmit email.

It can be used:

- between client and submission server;
- between mail servers.

Common ports:

```text
25   SMTP serveur à serveur
587  submission
465  submission avec TLS implicite selon déploiement
```

The port alone is not sufficient to determine the security of a service.

## 24.2 IMAP

IMAP allows a client to view and organize messages stored on a server.

Common ports:

```text
143
993 avec TLS implicite
```

## 24.3 POP3

POP3 is simpler and historically focused on message retrieval.

It is still used, but IMAP is generally more suitable for multi-device synchronization.

## 24.4 JMAP

JMAP is a modern protocol designed to provide structured APIs for email and synchronization functions.

## 24.5 Email Security

Modern email also leverages:

- SPF;
- DKIM;
- DMARC;
- MTA-STS;
- TLS-RPT;
- DANE according to the architecture.

These mechanisms do not all serve the same purpose.

# 25. SSH and File Transfer

## 25.1 SSH

SSH provides an encrypted channel for remote administration and other uses.

Default port:

```text
22/TCP
```

SSH can carry:

- remote shell;
- commands;
- tunnels;
- SFTP;
- Git;
- port forwarding.

## 25.2 SFTP

SFTP is a file transfer protocol operating within the SSH ecosystem.

It should not be confused with **FTPS**.

```text
SFTP = protocole SSH
FTPS = FTP protégé par TLS
```

## 25.3 FTP

FTP is a historical protocol that separates control and data channels.

It still exists in some environments, but it is unsuitable when used in plaintext over an untrusted network.

Prefer, depending on the need:

- SFTP;
- HTTPS;
- a secure object storage;
- FTPS when interoperability constraints require it.

## 25.4 TFTP

TFTP is extremely simple and relies on UDP.

It can be used in managed networks, for example in historical network boot mechanisms or embedded devices.

It should not be exposed as a secure file transfer service on the Internet.

# 26. NTP and Time Synchronization

Many security mechanisms depend on accurate time:

- TLS certificates;
- Kerberos;
- logs;
- signatures;
- tokens;
- incident correlation.

NTP is used to synchronize clocks.

On modern Linux systems, you may encounter:

- chrony;
- systemd-timesyncd;
- ntpd depending on the distribution.

Useful command:

```bash
timedatectl
```

# 27. VPN and Tunnels

A tunnel encapsulates a protocol within another logical path.

## 27.1 IPsec

IPsec provides security mechanisms at the IP level.

It is widely used for:

- site-to-site VPNs;
- some remote access;
- network infrastructure.

## 27.2 WireGuard

WireGuard is a modern VPN designed around a relatively compact architecture and fixed cryptographic primitives.

It transports its packets over UDP.

Example Linux inspection:

```bash
wg show
```

## 27.3 OpenVPN

OpenVPN operates in user space and can use UDP or TCP.

It remains widely used and benefits from a large ecosystem.

## 27.4 A VPN Does Not Eliminate the Need for TLS

Even when using a VPN, applications should ideally maintain:

- authentication;
- application-level encryption when necessary;
- certificate validation;
- authorization.

A VPN protects a perimeter or a path, not automatically the entire application.

# 28. IoT and Application Messaging Protocols

The IoT/OT domain is explored in [[Sécurité des IOT en python avec SCADA]].

## 28.1 MQTT

MQTT is a **publish/subscribe** messaging protocol.

Architecture:

```text
Publisher
    ↓
  Broker
    ↓
Subscribers
```

It offers multiple levels of QoS.

MQTT can be secured with TLS and appropriate authentication/ACL.

## 28.2 CoAP

CoAP is designed for constrained devices and uses a resource/methods model, typically over UDP.

Security mechanisms adapted to its environment exist.

## 28.3 AMQP

AMQP is a rich messaging protocol used in queue/broker infrastructures.

## 28.4 Modbus

Modbus is widely used in industry.

The historical protocol was not designed with modern security requirements in mind.

OT networks must therefore combine:

- segmentation;
- access control;
- appropriate tunnels/protections;
- secure variants when available;
- monitoring.

## 28.5 OPC UA

OPC UA provides a rich industrial model including:

- data modeling;
- discovery;
- sessions;
- security policies;
- certificates.

# 29. Peer-to-Peer and Decentralized Protocols

## 29.1 BitTorrent

BitTorrent enables data distribution among many peers.

A file is split and can be downloaded from multiple sources.

Peer discovery can use:

- trackers;
- DHT;
- peer exchange within the ecosystem.

Clients can use TCP, uTP/UDP, and other mechanisms depending on implementations.

It is therefore inaccurate to summarize BitTorrent as "clients all communicate via TCP through a central tracker."

Piece hashes allow verifying the integrity of received data, but they do not alone prove the legitimacy or safety of the content.

## 29.2 IPFS

IPFS is covered in detail in [[IPFS]].

It is based on several key components:

- content addressing;
- CID;
- IPLD;
- libp2p;
- routing mechanisms;
- content retrieval protocols.

Two important corrections compared to a simplified presentation:

1. IPFS **does not automatically guarantee content persistence**;
2. IPFS **does not automatically maintain a version history for each file**.

Persistence requires one or more nodes to retain/pin the content.

For mutable names, mechanisms such as IPNS or DNSLink can be used.

## 29.3 Blockchain

A blockchain is not a single protocol.

A blockchain architecture often combines:

- P2P protocol;
- Block/transaction format;
- Consensus;
- Cryptography;
- Propagation mechanisms;
- Virtual machine or scripts depending on the system.

Bitcoin and Ethereum operate differently and should not be described as interchangeable implementations of a single "blockchain protocol."

# 30. Multicast, Broadcast, and Anycast

## 30.1 Broadcast

Broadcast sends a frame or packet to all participants in a given domain.

It is widely used in certain local IPv4 mechanisms.

IPv6 does not use traditional broadcast.

## 30.2 Multicast

Multicast allows addressing a group of receivers.

Possible uses:

- discovery;
- streaming;
- routing protocols;
- local services.

## 30.3 Anycast

Multiple servers announce the same IP address; routing typically directs a client to a topologically favorable instance.

Anycast is widely used for:

- DNS;
- CDN;
- distributed services.

# 31. Unicast, client-server, and publish/subscribe

It is important to distinguish between **transport** and **application model**.

### Client-server

```text
Client → Serveur
```

### Peer-to-peer

```text
Pair ↔ Pair ↔ Pair
```

### Publish/subscribe

```text
Publisher → Broker → Subscribers
```

### Streaming

```text
Producteur → flux continu → consommateur
```

An application can combine several of these models.

# 32. RPC and API protocols

## 32.1 REST is not a network protocol

REST is an **architectural style**.

RESTful APIs typically use HTTP, but REST is not a transport layer.

## 32.2 gRPC

gRPC is an RPC framework that commonly uses Protocol Buffers and HTTP/2.

It provides:

- unary calls;
- client streaming;
- server streaming;
- bidirectional streaming.

## 32.3 WebSocket

WebSocket provides a persistent bidirectional channel between client and server.

After a standard HTTP negotiation phase, exchanges use WebSocket framing.

## 32.4 Server-Sent Events

SSE allows a server to send a stream of events to an HTTP client.

It is server → client unidirectional, unlike WebSocket.

# 33. Compression and encoding

It is important to distinguish between:

- **character encoding**: UTF-8;
- **serialization**: JSON, CBOR, Protocol Buffers;
- **compression**: gzip, Brotli, Zstandard;
- **encryption**: TLS;
- **hashing**: SHA-256;
- **signing**: cryptographic authenticity/integrity mechanism.

These operations are not interchangeable.

Base64, for example, **is not encryption**.

# 34. Common ports

Table to use as a memory aid, not as absolute truth:

| Port | Transport | Common usage |
|---:|---|---|
| 20/21 | TCP | Legacy FTP |
| 22 | TCP | SSH/SFTP |
| 25 | TCP | SMTP server-to-server |
| 53 | UDP/TCP | Standard DNS |
| 67/68 | UDP | DHCPv4 |
| 80 | TCP | HTTP |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP depending on usage |
| 389 | TCP/UDP depending on usage | LDAP |
| 443 | TCP/UDP | HTTPS; HTTP/3 uses QUIC/UDP |
| 465 | TCP | Implicit TLS submission depending on service |
| 587 | TCP | Message submission |
| 636 | TCP | Implicit LDAP TLS |
| 853 | TCP | DNS over TLS |
| 993 | TCP | Implicit IMAP TLS |
| 1883 | TCP | MQTT without TLS in many deployments |
| 8883 | TCP | MQTT over TLS in many deployments |

Always verify:

- actual configuration;
- IANA registry;
- service documentation.

# 35. Network security: fundamental principles

## 35.1 Never consider the internal network as "safe"

A local network can contain:

- compromised workstation;
- vulnerable IoT device;
- malicious user;
- rogue access point;
- misconfiguration.

Applications must therefore maintain strong authentication and authorization.

## 35.2 Encryption in transit

Prefer:

- TLS;
- SSH;
- correctly configured VPNs;
- native secure protocols.

Avoid plaintext protocols when transporting secrets over uncontrolled networks.

## 35.3 Authentication is not authorization

Authentication answers:

> Who is the user or system?

Authorization answers:

> What can they do?

A communication protocol can provide one without properly providing the other.

## 35.4 Segmentation

A modern architecture can separate:

- users;
- servers;
- administration;
- IoT;
- guests;
- backups;
- OT.

Then apply explicit policies between zones.

## 35.5 Network least privilege principle

Do not expose a service:

```text
0.0.0.0:port
```

if listening on:

```text
127.0.0.1:port
```

or a private interface suffices.

# 36. Common attacks and issues

## 36.1 Spoofing

An attacker may attempt to impersonate:

- MAC address;
- IP address;
- DNS;
- application identity.

Protection mechanisms differ by layer.

## 36.2 MITM

A *Man-in-the-Middle* attack involves intercepting/modifying communication between two systems.

Correctly validated TLS is a major defense for application protocols.

## 36.3 DNS poisoning

A falsified DNS record can redirect an application to a wrong server.

DNSSEC, application-layer TLS, and other mechanisms complement each other.

## 36.4 SYN flood

An attacker can abuse TCP connection establishment to consume resources.

Modern stacks have several defense mechanisms, including SYN cookies in certain scenarios.

## 36.5 UDP amplification

Some UDP protocols can be misused to produce a larger response than the request, amplifying a DDoS attack when a source address is spoofed.

Defense requires, among other things:

- correct service configuration;
- anti-spoofing filtering;
- rate limiting;
- not exposing unnecessary resolvers or services.

# 37. Network diagnostics under Linux

## 37.1 Interfaces and addresses

```bash
ip addr
ip link
```

## 37.2 Routes

```bash
ip route
ip -6 route
```

## 37.3 Neighbors

```bash
ip neigh
```

## 37.4 Sockets

```bash
ss -lntup
```

Examples:

```bash
ss -ltn
ss -lun
ss -tp
```

## 37.5 DNS

```bash
dig example.org
dig AAAA example.org
dig MX example.org
```

To view delegation:

```bash
dig +trace example.org
```

## 37.6 Connectivity

```bash
ping 1.1.1.1
ping example.org
```

Comparing these two commands helps distinguish certain IP connectivity issues from DNS problems.

## 37.7 Network path

```bash
tracepath example.org
```

or:

```bash
traceroute example.org
```

## 37.8 TCP test

```bash
nc -vz example.org 443
```

## 37.9 HTTP

```bash
curl -v https://example.org/
```

To negotiate HTTP/2 based on curl version:

```bash
curl --http2 -I https://example.org/
```

## 37.10 TLS

```bash
openssl s_client -connect example.org:443 -servername example.org
```

Check in particular:

- certificate;
- chain;
- TLS version;
- cipher suite;
- ALPN.

# 38. Capturing with tcpdump

Display interfaces:

```bash
tcpdump -D
```

Capture on an interface:

```bash
sudo tcpdump -i eth0
```

Filter DNS:

```bash
sudo tcpdump -i any port 53
```

Filter a host:

```bash
sudo tcpdump -i any host 192.0.2.10
```

Save to a PCAP file:

```bash
sudo tcpdump -i any -w capture.pcap
```

> [!warning]
> A network capture may contain sensitive data, credentials, metadata, and sometimes plaintext content. It should be protected as potentially confidential data.

# 39. Wireshark

Wireshark can decode many protocols and examine their fields.

Typical display filters:

```text
dns
http
http2
tcp.port == 443
ip.addr == 192.0.2.10
ipv6
quic
```

It's important to distinguish:

- **capture filter**: limits what is recorded;
- **display filter**: limits what is shown after capture.

# 40. Layered diagnostic method

When a service doesn't respond, avoid random testing.

A progressive method:

1. Is the interface active?
2. Is the IP address correct?
3. Does the route exist?
4. Is the gateway reachable?
5. Does DNS resolve the name?
6. Does the remote port respond?
7. Does TLS work?
8. Does the application protocol respond?
9. Is authentication correct?
10. Does the application have an internal error?

Example:

```bash
ip addr
ip route
ping 192.168.1.1
dig app.example.org
nc -vz app.example.org 443
openssl s_client -connect app.example.org:443 -servername app.example.org
curl -v https://app.example.org/
```

This progression identifies the failing layer.

# 41. How to choose a protocol?

The choice depends on several factors:

- latency;
- reliability;
- volume;
- number of clients;
- topology;
- mobility;
- security;
- energy constraints;
- browsers;
- NAT/firewall traversal;
- historical compatibility;
- operational simplicity.

## 41.1 Some examples

### Classic web API

```text
HTTPS + HTTP/2 ou HTTP/3
```

### Remote administration

```text
SSH
```

### IoT messaging

```text
MQTT + TLS
```

### Typed internal RPC calls

```text
gRPC + HTTP/2 + TLS
```

### Real-time browser bidirectional

```text
WebSocket
```

### Server → browser stream

```text
SSE
```

### Lightweight VPN

```text
WireGuard
```

Choosing a known, standardized, and well-implemented protocol is generally preferable to creating a homegrown protocol.

# 42. Protocols and containers

In Docker or Kubernetes, the same networking concepts remain present:

- address;
- port;
- route;
- DNS;
- virtual interface;
- NAT depending on architecture;
- network policies.

An `EXPOSE` port in a Dockerfile does not automatically open a port on the Internet.

Similarly, publishing a port:

```bash
docker run -p 8080:80 image
```

creates an exposure that must then be understood in the context of the host and firewall.

See [[Docker]].

# 43. Protocols and Kubernetes

Kubernetes adds abstractions:

- Pod;
- Service;
- Ingress/Gateway;
- NetworkPolicy;
- cluster DNS.

But packages continue to use the same families of IP, TCP, UDP, TLS, and HTTP protocols.

Understanding classic layers remains essential in cloud-native architectures.

# 44. Protocols and Cloud

Cloud services often hide part of the physical topology but always expose equivalent concepts:

- VPC/VNet;
- subnet;
- route table;
- security group;
- load balancer;
- DNS;
- NAT gateway;
- private endpoint.

Names vary by provider, but underlying networking principles remain similar.

# 45. Network Observability

Observability combines multiple types of data.

## 45.1 Metrics

Examples:

- throughput;
- errors;
- retransmissions;
- latency;
- connections;
- losses;
- saturation.

## 45.2 Logs

Network logs can originate from:

- firewall;
- reverse proxy;
- DNS;
- VPN;
- application;
- system.

## 45.3 Distributed Traces

A distributed trace follows a request across multiple application services.

It complements network captures but does not replace them.

# 46. Network Performance

## 46.1 Latency

Latency is often more important than throughput for many interactive applications.

## 46.2 Bandwidth

Bandwidth represents the amount of data that can be transported per unit of time.

## 46.3 Bandwidth-Latency Product

A high-throughput connection with high latency requires sufficient data in flight to utilize its capacity.

This is an important concept for TCP and long-distance transfers.

## 46.4 Losses

Losses can cause:

- retransmissions;
- reduced throughput;
- increased latency;
- degraded multimedia.

## 46.5 Jitter

Jitter is the variation in delay.

It is particularly important for:

- VoIP;
- video conferencing;
- real-time audio/video;
- gaming.

# 47. Common Conceptual Errors

## "Internet = Web"

False.

The Web is a service built on top of the Internet.

## "A MAC address always physically identifies a machine"

False.

It can be modified or randomized.

## "NAT = firewall"

False.

NAT and filtering are two distinct functions.

## "TCP transmits messages"

False.

TCP exposes a byte stream.

## "UDP is always faster"

Too simplistic.

Applications may need to rebuild reliability and congestion control themselves.

## "DNS only works on UDP/53"

False.

DNS also uses TCP and encrypted transports like DoT and DoH.

## "TLS = HTTPS"

False.

HTTPS is HTTP secured by TLS.

## "A VPN makes HTTPS unnecessary"

False.

They represent different layers of protection.

## "HTTP/3 = HTTP/2 over UDP"

False.

HTTP/3 is a new adaptation of HTTP semantics over QUIC.

## "IPFS automatically keeps all files"

False.

Content must be retained by one or more nodes.

# 48. Lab 1 — Observe Your Network Configuration

Objective: identify interfaces, addresses, and routes.

```bash
ip addr
ip link
ip route
ip -6 route
ip neigh
```

Questions:

1. Which interface has the default route?
2. What is the IPv4 address?
3. Is a global IPv6 address present?
4. What is the gateway?
5. Which neighbors are known?

# 49. Lab 2 — Understand DNS

Test:

```bash
dig example.org
dig A example.org
dig AAAA example.org
dig MX example.org
dig NS example.org
```

Then:

```bash
dig +trace example.org
```

Objectives:

- identify authoritative servers;
- distinguish A and AAAA records;
- observe TTL and cache;
- understand delegation.

# 50. Lab 3 — TCP with netcat

Terminal 1:

```bash
nc -l 127.0.0.1 9000
```

Terminal 2:

```bash
nc 127.0.0.1 9000
```

Exchange a few lines.

Then observe:

```bash
ss -tnp
```

Objectives:

- understand listening and connection;
- identify client/server ports;
- observe TCP sockets.

# 51. Lab 4 — UDP with netcat

Terminal 1:

```bash
nc -u -l 127.0.0.1 9001
```

Terminal 2:

```bash
nc -u 127.0.0.1 9001
```

Compare with TCP.

Questions:

1. Is there a visible handshake?
2. What does "connection" mean in netcat when using UDP?
3. How could an application detect packet loss?

# 52. Lab 5 — Observe TLS

```bash
openssl s_client \
  -connect example.org:443 \
  -servername example.org \
  -alpn h2,http/1.1
```

Identify:

- certificate;
- issuer;
- TLS protocol;
- cipher suite;
- ALPN.

# 53. Lab 6 — Analyze HTTP

```bash
curl -v https://example.org/
```

Then:

```bash
curl -I https://example.org/
```

Identify:

- DNS resolution;
- connection;
- TLS;
- HTTP version;
- status;
- headers.

See also [[HTTP]].

# 54. Lab 7 — DNS Capture

Run:

```bash
sudo tcpdump -ni any port 53
```

In another terminal:

```bash
dig example.org
```

Observe the request and response.

> [!important]
> Only perform captures on networks and systems you are authorized to analyze.

# 55. Lab 8 — Trace a Path

```bash
tracepath example.org
```

Compare with:

```bash
traceroute example.org
```

Questions:

- How many hops are visible?
- Do some routers not respond?
- Why does the absence of a response at a hop not necessarily indicate a failure?

# 56. Lab 9 — IPv6

```bash
ip -6 addr
ip -6 route
ping -6 ::1
```

If global IPv6 connectivity is available:

```bash
ping -6 example.org
```

Identify:

- loopback;
- link-local;
- potential global address;
- default IPv6 route.

# 57. Lab 10 — Mini TCP Service in Python

Server:

```python
import socket

HOST = "127.0.0.1"
PORT = 9100

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind((HOST, PORT))
    server.listen()

    conn, addr = server.accept()
    with conn:
        print("Client :", addr)
        data = conn.recv(4096)
        conn.sendall(b"echo: " + data)
```

Client:

```python
import socket

with socket.create_connection(("127.0.0.1", 9100), timeout=5) as sock:
    sock.sendall(b"bonjour\n")
    print(sock.recv(4096).decode())
```

Questions:

- Where is the application framing located?
- What happens if the message exceeds the size of `recv()`?
- Why is it necessary to define a proper application protocol above the TCP stream?

# 58. Lab 11 — Compare TCP and QUIC Conceptually

Create a table comparing:

- handshake;
- encryption;
- multiplexing;
- network migration;
- head-of-line blocking;
- kernel/user-space deployment.

Then connect the concepts:

```text
HTTP/1.1 → TCP
HTTP/2   → TCP
HTTP/3   → QUIC → UDP
```

# 59. Lab 12 — Diagnose a Complete Failure

Scenario:

> `https://app.example.org` is no longer working.

Build an ordered procedure using:

```bash
ip addr
ip route
ping
dig
nc
openssl s_client
curl -v
ss
journalctl
```

The goal is not to run all commands, but to justify the order of tests.

# 60. Final Project — Build and Document a Network Service

Build a small service containing:

```text
Client
  |
HTTPS
  |
Reverse proxy
  |
Application
  |
Base de données
```

The project must document:

1. DNS names;
2. addresses and subnets;
3. exposed ports;
4. HTTP version;
5. TLS;
6. authentication;
7. network filtering;
8. logs;
9. backups;
10. diagnostic procedure.

Possible diagram:

```mermaid
graph LR
    U[Client] -->|HTTPS 443| P[Reverse proxy]
    P -->|HTTP local ou mTLS| A[Application]
    A -->|TCP| D[(Base de données)]
    A -->|DNS| R[Résolveur]
```

The report must answer:

- Which layer provides each function?
- Which data is encrypted?
- Which services are publicly exposed?
- Which services should only be accessible internally?
- What happens if DNS fails?
- What happens if the certificate expires?
- How to observe a network failure?

# 61. Protocol Analysis Checklist

To study an unknown protocol, answer:

- [ ] Which layer does it belong to?
- [ ] What problem does it solve?
- [ ] Is it standardized?
- [ ] What is its current reference document?
- [ ] Does it use TCP, UDP, QUIC, or something else?
- [ ] What ports does it use by default?
- [ ] Are the ports configurable?
- [ ] Is it stream-oriented or message-oriented?
- [ ] Is it connection-oriented or connectionless?
- [ ] Does it handle reliability?
- [ ] Does it handle ordering?
- [ ] Does it handle congestion control?
- [ ] Does it encrypt data?
- [ ] Does it authenticate peers?
- [ ] How does it discover services?
- [ ] How does it signal errors?
- [ ] What are its security risks?
- [ ] How to observe it with tcpdump/Wireshark?
- [ ] Is there a newer version?

# 62. Summary Table

| Protocol | Approximate layer | Transport / medium | Primary function |
|---|---|---|---|
| Ethernet | Link | Physical medium | Wired local network |
| Wi-Fi | Link/Physical | Radio | Wireless local network |
| ARP | Link/Network | Ethernet | IPv4 → MAC address resolution |
| IPv4 | Network | L2 | Routing |
| IPv6 | Network | L2 | Modern routing |
| ICMP | Network | IP | Control/errors |
| TCP | Transport | IP | Reliable stream |
| UDP | Transport | IP | Datagrams |
| QUIC | Transport | UDP/IP | Secure multiplexed streams |
| DNS | Application | UDP/TCP/TLS/HTTPS... | Names |
| DHCP | Application | UDP/IP | Network configuration |
| TLS | Security/Presentation (per model) | TCP or integrated into QUIC depending on use | Encryption/authentication |
| HTTP | Application | TCP or QUIC | Web/API |
| SMTP | Application | TCP | Email transport |
| IMAP | Application | TCP | Email access |
| SSH | Application | TCP | Remote administration |
| MQTT | Application | TCP/TLS depending on use | IoT pub/sub |
| WireGuard | Tunnel/VPN | UDP | VPN |
| BitTorrent | Application/P2P | Multiple transports | Peer-to-peer distribution |
| IPFS | Application/P2P | libp2p | Content-addressing/retrieval |

# 63. Glossary

**ACK** : Acknowledgment.

**ALPN** : Application protocol negotiation within TLS.

**ARP** : IPv4 address resolution to Layer 2 address on a local link.

**ASN** : Number identifying an autonomous system.

**BGP** : Inter-domain routing protocol.

**CIDR** : IP prefix notation.

**DHCP** : Dynamic host configuration.

**DNS** : Distributed naming system.

**DoH** : DNS over HTTPS.

**DoT** : DNS over TLS.

**Frame / frame** : Link layer data unit.

**Gateway** : Device enabling access to other networks.

**Hop** : Jump between routing devices.

**ICMP** : Control protocol associated with IP.

**LAN** : Local area network.

**MAC** : Link layer identifier, particularly for Ethernet/Wi-Fi.

**MTU** : Maximum transmission unit size for a link.

**NAT** : Network address translation.

**OSI** : Seven-layer conceptual model.

**Packet / packet** : Network data unit, particularly IP.

**Port** : Transport identifier distinguishing services.

**QUIC** : Secure, multiplexed transport protocol over UDP.

**RPKI** : Certification infrastructure for certain Internet routing information.

**SNI** : Server name indication during TLS.

**Socket** : Software endpoint for network communication.

**TCP** : Reliable, stream-oriented transport.

**TLS** : Cryptographic protocol securing communications.

**TTL** : Field limiting IPv4 packet lifetime; in IPv6, the equivalent field is Hop Limit.

**UDP** : Datagram-oriented transport.

**VLAN** : Logical Layer 2 segmentation.

**VPN** : Private network overlaid on another network.

# 64. Main References

Preferred references for verifying information:

- IETF / RFC Editor — RFC 8200: IPv6;
- IETF / RFC Editor — RFC 9293: TCP;
- IETF / RFC Editor — RFC 768: UDP;
- IETF / RFC Editor — RFC 9000: QUIC;
- IETF / RFC Editor — RFC 9114: HTTP/3;
- IETF / RFC Editor — RFC 9846: TLS 1.3;
- IETF / RFC Editor — RFC 1034 and RFC 1035: DNS;
- IETF / RFC Editor — RFC 8484: DNS over HTTPS;
- IETF / RFC Editor — RFC 7858: DNS over TLS;
- IANA — Service Name and Transport Protocol Port Number Registry;
- IEEE — 802 family for Ethernet and Wi-Fi;
- Wireshark — official documentation;
- `man ip`, `man ss`, `man tcpdump`, `man dig` depending on installed tools.

# 65. Conclusion

Understanding network protocols does not mean memorizing a list of ports.

It is more important to be able to answer four key questions:

1. **Which layer performs which function?**
2. **What guarantees does the protocol actually provide?**
3. **Where are authentication and security implemented?**
4. **How can traffic be observed and diagnosed?**

A modern web communication can, for example, be summarized as:

```text
Application Web
    ↓
HTTP/3
    ↓
QUIC + TLS 1.3
    ↓
UDP
    ↓
IPv4 / IPv6
    ↓
Ethernet / Wi-Fi / réseau mobile
```

or:

```text
Application Web
    ↓
HTTP/2
    ↓
TLS 1.3
    ↓
TCP
    ↓
IPv4 / IPv6
    ↓
Ethernet / Wi-Fi / réseau mobile
```

Each layer solves a different problem. It is this composition that allows the Internet to evolve without having to rebuild the entire stack for every new technology.
