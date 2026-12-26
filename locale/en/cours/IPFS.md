---
schema_version: 1
uid: 01M02EX5B6M2GF8C200Z8KMZQA
titre: IPFS
aliases:
- InterPlanetary File System
- Kubo
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- reseaux
- decentralisation
- stockage
- ipfs
resume: 'Complete course on IPFS: content addressing, CID, Merkle DAG, UnixFS and IPLD, libp2p/DHT/Bitswap network, installing and operating a Kubo node, pinning, MFS, CAR, IPNS and DNSLink, verifiable gateways, private networks and clusters, security, ecosystem, limitations, and practical exercises.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-05-07
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B6GHDXC0F77CJ5RR8Y
empreinte_source: 47208852225bb91a59f9d62ea61ee3dc
---
# IPFS

> [!abstract] Objective
> Understand what **content addressing**—CID, blocks, Merkle DAG—actually brings, and how the IPFS network retrieves and exchanges these blocks (libp2p, DHT, Bitswap, gateways), then learn to install, operate, and secure a **Kubo** node: add, pin, publish under a mutable name (IPNS, DNSLink), serve via gateway, transport offline (CAR), and choose between personal node, private network, cluster, and pinning service.

> [!info] Course status
> Verified in August 2026 on **Kubo 0.42.x** (June 2026), the reference Go implementation, and on the official documentation (docs.ipfs.tech, specs.ipfs.tech). The commands listed are for Kubo; the concepts apply to any implementation (e.g., Helia in JavaScript).

IPFS (*InterPlanetary File System*) is a set of open protocols for **naming, locating, and exchanging data by its content** rather than its location. Whereas the classic Web asks "the file that is on this server, at this path," IPFS asks "the blocks whose hash is this," and any node that has them can provide them.

See also: [[git]] (another content-addressed system), [[HTTP]], [[Les protocoles de communications]], [[Docker]], [[Sécurité avancée sous Linux]].

# Table of contents

1. Introduction: decentralization and content addressing
2. The data model: CID, blocks, Merkle DAG, UnixFS, and IPLD
3. The network: libp2p, DHT Amino, IPNI, delegated routing, and Bitswap
4. Installing Kubo and starting a node
5. Adding, finding, and pinning content
6. MFS, CAR, and advanced manipulations
7. Mutable names: IPNS and DNSLink
8. HTTP gateways and verifiable retrieval
9. Private networks, clusters, and pinning services
10. Security, privacy, and deployment
11. Use cases and ecosystem
12. Limitations and challenges
13. Hands-on exercises
14. Cheat sheet
15. Sources and resources
16. Conclusion

# 1. Introduction: decentralization and content addressing

## 1.1 Location-based addressing versus content addressing

An HTTP URL designates a **location**: a host, a path, and implicitly an authority that decides what content is served at that location. If the server disappears, changes its mind, or is censored, the link dies or lies.

An IPFS identifier, the **CID** (*Content IDentifier*), designates **content**: it is calculated from the bytes themselves. Three consequences follow:

- **verifiability**: anyone receiving the data can recalculate the CID and detect any alteration;
- **source independence**: a friend, a mirror, a gateway, or a USB key can all provide the same content under the same identifier;
- **immutability**: modifying the content produces another CID; mutable names (IPNS, DNSLink) are a separate layer.

```text
Web classique  : https://exemple.org/rapport.pdf   -> "ce que ce serveur sert ici, aujourd'hui"
IPFS           : /ipfs/bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi
                                                   -> "exactement ces octets, d'où qu'ils viennent"
```

## 1.2 What IPFS is, and what it is not

IPFS **is**:

- a CID (Content Identifier) format and data structures (Merkle DAG, UnixFS, IPLD);
- a set of network protocols for finding who possesses a block and exchanging it (libp2p, DHT, Bitswap, gateways);
- implementations: **Kubo** (Go, reference), **Helia** (JavaScript), libraries (Boxo in Go), and tools (IPFS Desktop, IPFS Companion, ipfs-cluster).

IPFS **is not**:

- automatic and free storage: content exists on the network only as long as at least one node retains it (**pinning**);
- an encrypted storage service. Anyone who knows the CID can read data added to the public network;
- a blockchain: no global consensus, no currency; Filecoin, a separate network, adds economic incentives for persistence;
- a way to delete: you can only remove your own copy.

## 1.3 A bit of history

- 2014: Juan Benet publishes the IPFS *whitepaper* at Protocol Labs; first public version in 2015.
- 2015–2021: go-ipfs becomes the reference implementation; libp2p, IPLD, and Filecoin (2020) emerge.
- 2022: go-ipfs is renamed **Kubo**; js-ipfs gives way to **Helia** (2023).
- 2023–2024: the public DHT is named **Amino**; *trustless* gateways and delegated HTTP routing are specified; Cloudflare shuts down its public gateway.
- 2025–2026: Kubo is maintained by the **Shipyard** team, while the IPFS Foundation coordinates specifications; IPIP-499 establishes **reproducible CID profiles** across implementations (Kubo 0.40, February 2026); `ipfs update` integrated (0.41), partial CAR export (0.42).

## 1.4 Why Decentralization Matters

- **Resilience**: no single point of failure or hosting outage.
- **Integrity**: data is verified upon receipt, not assumed correct because it comes from the "right" server.
- **Locality**: popular content is served by nearby nodes that already have it; a campus, a lab, or a satellite constellation can share without reverting to the origin.
- **Censorship and disappearance resistance**: an identifier depends on no domain name or company.

These advantages come at a cost: persistence, privacy, and performance are no longer automatic properties but operational choices (Chapters 9, 10, and 12).

# 2. The Data Model: CID, Blocks, Merkle DAG, UnixFS, and IPLD

## 2.1 Anatomy of a CID

A CID is a self-describing identifier composed of four parts:

```text
CIDv1 = <multibase><version><multicodec><multihash>
          |           |        |           |
          |           |        |           +-- fonction de hachage + longueur + empreinte (sha2-256 par défaut)
          |           |        +-- format du bloc : dag-pb (UnixFS), raw, dag-cbor, dag-json...
          |           +-- version du CID : 1
          +-- encodage de la chaîne : base32 (b...), base58btc (z...), base36 (k...)
```

Two versions coexist:

| | CIDv0 | CIDv1 |
|---|---|---|
| Aspect | `QmXoypizj...` (base58btc, 46 characters) | `bafybeigdyrzt...` (base32, case-insensitive) |
| Codec | implicitly dag-pb | explicit: `bafybei…` dag-pb, `bafkrei…` raw, `bafyrei…` dag-cbor |
| Hashing | sha2-256 only | any multihash (sha2-256, blake3...) |
| Usage | historical, still widely used | recommended, required for subdomain gateways |

A CIDv0 converts losslessly to CIDv1; the reverse is only possible for dag-pb + sha2-256:

```bash
ipfs cid format -v 1 -b base32 QmXoypizjW3WknFiJnKLwHCnL72vedxjQkDDP1mXWo6uco
ipfs cid inspect bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi   # Kubo >= 0.41
```

> [!important]
> A CID identifies a **block structure**, not just bytes: the same file split with different parameters (chunk size, raw or not, CID version) yields a different CID. This is what CID profiles (Section 2.5) address.

## 2.2 Blocks and Merkle DAG

IPFS works with **blocks** of bounded size (256 KiB to 1 MiB in practice, up to 2 MiB for Bitswap), not files. A large file is split into leaf blocks, then intermediate blocks list the CIDs of their children: this forms a **Merkle DAG** (a directed acyclic graph where each node contains the hashes of its descendants).

```text
                    racine (CID du fichier)
                   /        |         \
             bloc 1       bloc 2      bloc 3        <- morceaux de 1 Mio (raw)
```

Properties stemming from this structure:

- the root authenticates the entire set: verifying a 10 GB file reduces to verifying a chain of hashes;
- two files sharing identical chunks share blocks (**deduplication**);
- a block can be downloaded from any peer and verified in isolation, enabling parallel downloads;
- a directory is itself a block listing the CIDs of its entries: the CID of a folder changes as soon as a file changes (like a `tree` in [[git]]).

## 2.3 UnixFS: Files and Directories

**UnixFS** is the format (encoded in dag-pb) that represents files, directories, symbolic links, and metadata on top of blocks. A directory too large to fit in a single block is automatically transformed into a distributed **HAMT** (*Hash Array Mapped Trie*) across multiple blocks ("sharding").

```bash
ipfs ls bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi   # entrées d'un répertoire
ipfs dag stat <cid>                                                  # nombre de blocs et taille totale
ipfs block stat <cid>                                                 # taille d'un bloc
```

## 2.4 IPLD: Beyond Files

**IPLD** (*InterPlanetary Linked Data*) generalizes the concept: any data structure (JSON object, record, tree) can be encoded in **dag-cbor** or **dag-json**, contain links to other CIDs, and be traversed by path.

```bash
echo '{"titre": "Cours IPFS", "auteur": "Michaël", "chapitres": 16}' | ipfs dag put
# bafyreib...

ipfs dag get bafyreib.../titre
```

`ipfs dag get` follows a path through links: `bafyrei.../chapitres/0/titre`. This is the building block used by NFT metadata, decentralized databases, and verifiable archive formats.

## 2.5 CID Profiles (IPIP-499)

Until 2025, Kubo, Helia, and other tools produced different CIDs for the same file. **IPIP-499** defines two profiles that fix all DAG construction parameters:

| Profile | Content |
|---|---|
| `unixfs-v1-2025` (recommended) | CIDv1, raw leaves, sha2-256, 1 MiB chunks, 1024 links per node, HAMT with 256 branches |
| `unixfs-v0-2015` (alias `legacy-cid-v0`) | CIDv0, no raw leaves, 256 KiB chunks: replicates historical CIDs |

```bash
ipfs config profile apply unixfs-v1-2025
ipfs config Import      # affiche les paramètres d'import en vigueur
```

> [!tip]
> If CIDs must remain identical for years (published references, archives, contracts), explicitly apply a profile: the default values of `ipfs add` may change between Kubo versions.

# 3. The Network: libp2p, DHT Amino, IPNI, Delegated Routing, and Bitswap

Finding content happens in two steps: **who** has the blocks (content routing), and **how** to get them (block exchange).

## 3.1 libp2p

**libp2p** is the modular networking library born from IPFS, now used far beyond (Ethereum, Filecoin, Polkadot...). It provides:

- node identity via **PeerID**, derived from a public key;
- **multiaddresses**, self-describing: `/ip4/203.0.113.7/udp/4001/quic-v1/p2p/12D3KooW...`;
- multiple transports (TCP, QUIC, WebSocket, WebTransport, WebRTC) and connection encryption (Noise, TLS);
- NAT traversal: AutoNAT to know if reachable, circuit v2 relays, and hole punching (DCUtR);
- a **resource manager** that limits connections, streams, and memory.

```bash
ipfs id                      # PeerID et adresses annoncées
ipfs swarm peers | wc -l     # pairs connectés
ipfs swarm addrs local
```

## 3.2 Amino DHT

The **DHT** (*Distributed Hash Table*, Kademlia algorithm) public to IPFS is called **Amino**. It stores three types of records:

- **provider records**: "peer P has CID C";
- **peer records**: addresses of a PeerID;
- **IPNS records**: the signed value of an IPNS name.

A node periodically announces the content it **provides**. The records expire after 48 hours and must be announced again. Since Kubo 0.39, announcements have used a *sweep* strategy to handle tens of millions of CIDs. The `Provide.Strategy` setting (`all`, `pinned`, `roots`, `mfs`) determines what is announced.

```bash
ipfs routing findprovs <cid>       # qui fournit ce CID ? (remplace l'ancien ipfs dht findprovs)
ipfs routing findpeer <peerid>
ipfs provide stat                  # état de la file d'annonces
```

A node behind a NAT or unreliable can limit itself to **client mode** (`Routing.Type=autoclient`): it queries the DHT without serving records.

## 3.3 IPNI and Delegated Routing

For very large providers (pinning services, Filecoin), the DHT is insufficient: the **IPNI** (*InterPlanetary Network Indexer*, `cid.contact`) indexes billions of CIDs announced in batches. Kubo queries both the DHT **and** a default indexer (`Routing.Type=auto`).

**Delegated routing** exposes these queries via a simple HTTP API (`/routing/v1/providers/<cid>`), which a browser or lightweight client can call without participating in the DHT. A Kubo node can also serve this API (`Gateway.ExposeRoutingAPI`).

## 3.4 Bitswap and HTTP Retrieval

**Bitswap** is the block exchange protocol: a node broadcasts a list of wishes (*wantlist*) to its peers, distinguishes "do you have this block?" (*want-have*) from "send it" (*want-block*), receives blocks, verifies them, and redistributes them. Downloads are naturally parallel and incremental.

```bash
ipfs bitswap wantlist
ipfs bitswap stat
ipfs stats bw
```

Since 2025, Kubo can also retrieve blocks **via HTTP** from *trustless* gateways (Chapter 8), bringing IPFS closer to a verifiable CDN and easing access from environments where peer-to-peer is restricted.

# 4. Install Kubo and run a node

## 4.1 Installation

Official binaries are published at <https://dist.ipfs.tech> and on GitHub:

```bash
# Linux amd64 — vérifier la dernière version sur dist.ipfs.tech
VERSION=v0.42.0
curl -LO "https://dist.ipfs.tech/kubo/${VERSION}/kubo_${VERSION}_linux-amd64.tar.gz"
tar -xzf "kubo_${VERSION}_linux-amd64.tar.gz"
cd kubo && sudo bash install.sh
ipfs version --all
```

Other methods:

- **Docker**: Official image `ipfs/kubo` (`docker run -d --name ipfs -v ipfs_staging:/export -v ipfs_data:/data/ipfs -p 4001:4001 -p 4001:4001/udp -p 127.0.0.1:5001:5001 -p 127.0.0.1:8080:8080 ipfs/kubo:release`);
- **IPFS Desktop**: Graphical application (Windows, macOS, Linux) that bundles Kubo and the Web interface;
- Community packages from distributions (often lagging one or two versions behind);
- Building from source (`make build`, Go 1.26 required).

Since Kubo 0.41, the built-in update replaces the old `ipfs-update` tool:

```bash
ipfs update check
ipfs update install      # sauvegarde l'ancien binaire ; ipfs update revert pour revenir en arrière
```

## 4.2 Initialization

```bash
ipfs init                        # crée ~/.ipfs (variable IPFS_PATH) : clés, config, dépôt de blocs
ipfs init --profile server       # sur une machine avec IP publique : pas de découverte locale, pas d'annonce d'adresses privées
ipfs init --profile lowpower     # portable, Raspberry Pi : moins de connexions et d'annonces
```

Profiles can be combined and applied later with `ipfs config profile apply`. The repository defaults to the `flatfs` storage (one file per block) with a LevelDB index; `pebbleds` is available for large nodes.

## 4.3 Start the daemon

```bash
ipfs daemon
```

The daemon opens three services:

| Port | Role | Exposure |
|---|---|---|
| 4001 TCP and UDP (QUIC) | Peer-to-peer exchanges (swarm) | Internet |
| 5001 | RPC API (`/api/v0/…`) and Web interface `http://127.0.0.1:5001/webui` | **Loopback only** |
| 8080 | HTTP gateway | Loopback by default |

> [!danger]
> The API on port 5001 allows reading configuration, publishing under your keys, and deleting data: it must **never** be exposed on a public interface. Only modify `Addresses.API` with full understanding, and prefer an SSH tunnel.

Minimal systemd service (dedicated user `ipfs`, repository in `/var/lib/ipfs`):

```ini
[Unit]
Description=Kubo IPFS daemon
After=network-online.target
Wants=network-online.target

[Service]
User=ipfs
Environment=IPFS_PATH=/var/lib/ipfs
ExecStart=/usr/local/bin/ipfs daemon --enable-gc --migrate
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

## 4.4 Verify and observe

```bash
ipfs id
ipfs swarm peers
ipfs repo stat --human
ipfs config show | less
ipfs config Addresses.Gateway
ipfs stats bw --interval 5s
```

The Web interface (`/webui`) displays node status, connected peers, and allows exploring, pinning, and browsing CIDs.

# 5. Add, find, and pin content

## 5.1 Add

```bash
echo "Bonjour IPFS" > bonjour.txt
ipfs add bonjour.txt
# added bafkreig... bonjour.txt

ipfs add -r site/            # récursif : chaque fichier reçoit un CID, puis le répertoire
ipfs add -w -r site/         # -w enveloppe le tout dans un répertoire pour conserver le nom
ipfs add -Q --only-hash gros-fichier.iso     # calcule le CID sans rien stocker
ipfs add --cid-version 1 rapport.pdf         # inutile si le profil unixfs-v1-2025 est appliqué
```

What actually happens: the file is split into blocks, blocks are written to the local repository, the root CID is **pinned** (unless `--pin=false`), and will be **announced** to the DHT by the daemon according to `Provide.Strategy`. Nothing is "sent" anywhere: as long as your node is the only one holding the blocks, it is the sole source.

## 5.2 Find

```bash
ipfs cat bafkreig...                       # affiche un fichier
ipfs cat bafybeig.../index.html            # chemin dans un répertoire
ipfs get bafybeig... -o copie/             # récupère un fichier ou une arborescence sur disque
ipfs ls bafybeig...
ipfs resolve /ipfs/bafybeig.../images/logo.png    # CID de l'élément désigné par le chemin
```

If blocks are not in the local repository, Kubo queries routing (DHT, IPNI) then Bitswap. The first access to rare content may take several seconds; non-existent content will never return a definitive "not found" error, only a timeout: consider using `--timeout` (`ipfs --timeout 30s cat <cid>`).

## 5.3 Pinning: the only persistence guarantee

All blocks downloaded for reading enter the repository's **cache** and will be removed by the garbage collector. Only **pinned** content is retained.

```bash
ipfs pin add --name "cours-ipfs-2026" bafybeig...   # épinglage récursif (le DAG entier)
ipfs pin ls --type=recursive --names
ipfs pin rm bafybeig...
ipfs pin update <ancien-cid> <nouveau-cid>          # remplace une version par une autre en évitant de retélécharger les blocs communs
ipfs pin verify
```

Pin types: `recursive` (full DAG), `direct` (a single block), and `indirect` (block retained because an ancestor is pinned). Files in the MFS (Chapter 6) are implicitly protected.

## 5.4 Garbage collection and quotas

```bash
ipfs repo gc                       # supprime les blocs ni épinglés ni référencés par la MFS
ipfs config Datastore.StorageMax   # 10GB par défaut
ipfs daemon --enable-gc            # GC automatique quand StorageMax est approché (Datastore.GCPeriod)
```

A node whose repository grows without limit typically hasn't enabled the GC, or accidentally pins everything it accesses (the local gateway doesn't pin; `ipfs get`/`ipfs cat` don't either).

# 6. MFS, CAR, and advanced operations

## 6.1 The mutable file system (MFS)

The **MFS** (*Mutable File System*) provides a "personal directory" view on CIDs: you create, copy, and move files using familiar commands, and Kubo recalculates parent directory CIDs after each change. It serves as a workspace before publishing.

```bash
ipfs files mkdir -p /sites/cours
ipfs files cp /ipfs/bafybeig... /sites/cours/index.html   # référence un contenu existant sans le copier
ipfs files write --create --parents /sites/cours/notes.txt notes.txt
ipfs files ls -l /sites/cours
ipfs files stat /sites/cours           # le CID courant du répertoire
ipfs files rm -r /sites/ancien
ipfs files chcid --cid-version 1 /sites   # migrer une arborescence vers CIDv1
```

The CID returned by `ipfs files stat /sites/cours` is exactly the one that will be published (IPNS, DNSLink) or shared.

## 6.2 CAR Archives: Transporting and Archiving

A **CAR** (*Content Addressable aRchive*) file contains blocks and their CIDs: it's the offline exchange, backup, and storage format for pinning services or Filecoin.

```bash
ipfs dag export bafybeig... > cours.car        # tout le DAG
ipfs dag export --local-only bafybeig... > partiel.car   # Kubo >= 0.42 : seulement les blocs présents localement
ipfs dag import cours.car                      # sur une autre machine : les blocs sont importés et la racine épinglée
```

Since the CID is recalculated upon import, a CAR archive deposited on a USB key, sent via email, or stored in an S3 object remains verifiable.

## 6.3 On-Demand Delivery and Repository Inspection

```bash
ipfs provide once bafybeig...      # annoncer immédiatement un CID (Kubo >= 0.42 ; ipfs routing provide auparavant)
ipfs refs -r bafybeig...           # tous les CID du DAG
ipfs refs local | wc -l            # blocs présents localement
ipfs repo verify
ipfs repo migrate                  # après une mise à jour majeure du format de dépôt
```

# 7. Mutable Names: IPNS and DNSLink

A CID will never change; a site, however, evolves. Two mechanisms provide a **stable** name pointing to a **variable** CID.

## 7.1 IPNS

An IPNS name is the hash of a **public key**; only the owner of the private key can publish a new, signed, and dated record associating the name with a path `/ipfs/...`.

```bash
ipfs key gen cours              # nouvelle paire de clés, nommée localement "cours"
ipfs key list -l
ipfs name publish --key=cours /ipfs/bafybeig...
# Published to k51qzi5uqu5d...: /ipfs/bafybeig...

ipfs name resolve k51qzi5uqu5d...
ipfs cat /ipns/k51qzi5uqu5d.../index.html
```

Attack points:

- The record has a validity period (`--lifetime`, 48 hours by default) and the daemon **republishes** it periodically (`Ipns.RepublishPeriod`): a node turned off for several days leaves its name expire;
- `--ttl` controls caching by resolvers; a short value accelerates the propagation of an update, a long value reduces load on the DHT;
- The `self` key (the node's PeerID) is an IPNS name usable directly, but it's preferable to create a key per site to be able to back it up and move it (`ipfs key export` / `ipfs key import`);
- IPNS resolution via the DHT takes a few seconds; gateways and browsers cache it.

## 7.2 DNSLink

**DNSLink** connects a regular domain name to an IPFS path via a DNS TXT record:

```text
_dnslink.cours.exemple.org.  IN TXT  "dnslink=/ipfs/bafybeig..."
```

or, to update only the IPNS:

```text
_dnslink.cours.exemple.org.  IN TXT  "dnslink=/ipns/k51qzi5uqu5d..."
```

```bash
ipfs resolve /ipns/cours.exemple.org
ipfs dns cours.exemple.org
```

A DNSLink domain can be accessed through any gateway: `https://ipfs.io/ipns/cours.exemple.org/` or, on a domain served by its own gateway, directly `https://cours.exemple.org/`. This is the mechanism used by IPFS documentation, institutional sites, and many Web3 portals.

# 8. HTTP Gateways and Verifiable Retrieval

A **gateway** is an HTTP server that reads IPFS content for clients that don't speak the protocol (browsers, `curl`, scripts).

## 8.1 Local Gateway

```bash
curl http://127.0.0.1:8080/ipfs/bafkreig.../
curl -H "Accept: application/vnd.ipld.raw" http://127.0.0.1:8080/ipfs/bafkreig...   # bloc brut
```

Two URL formats exist:

- **Path**: `http://127.0.0.1:8080/ipfs/<cid>/index.html` — simple, but all sites share the same **web origin**, breaking cookie and storage isolation;
- **Subdomain**: `http://<cidv1>.ipfs.localhost:8080/` — each content has its own origin, like a separate site; this is the recommended form for web applications (and the reason why CIDv1 in base32, case-insensitive, is necessary).

`ipfs://<cid>` and `ipns://<name>` are natively understood by Brave and the **IPFS Companion** extension, which redirect to the local node.

## 8.2 Public Gateways and Trusted Gateways

Public gateways (`ipfs.io`, `dweb.link`, `trustless-gateway.link`, those from pinning services) serve any CID. They're convenient but reintroduce an intermediary: availability, logging, content blocking, and most importantly **trust** — a "classic" gateway returns bytes the client hasn't verified.

**Trustless gateways** solve this problem: they only return blocks or CAR archives, which the client verifies itself.

```bash
curl -H "Accept: application/vnd.ipld.car" "https://trustless-gateway.link/ipfs/bafybeig...?dag-scope=all" -o site.car
ipfs dag import site.car        # vérification locale de chaque bloc
```

In the browser, `@helia/verified-fetch` replaces `fetch()` with a version that retrieves blocks (via trustless gateways or peer-to-peer) and verifies CIDs before delivering the content.

## 8.3 Exposing Your Own Gateway

Serving a public site from your node is legitimate but requires some configuration:

```bash
ipfs config --json Gateway.NoFetch true                   # ne sert que le contenu local, n'explore pas le réseau à la demande d'inconnus
ipfs config --json Gateway.DeserializedResponses false    # mode trustless uniquement (blocs, CAR)
ipfs config --json Gateway.PublicGateways '{"cours.exemple.org": {"Paths": ["/ipfs", "/ipns"], "UseSubdomains": false}}'
```

A front HTTP server (nginx, Caddy) adds TLS, caching, and logging. An open gateway accessible to the entire network quickly becomes a target (illicit content, bandwidth issues): `Gateway.NoFetch` and a blocklist (section 10.4) are essential.

# 9. Private networks, clusters, and pinning services

## 9.1 Private network

An **IPFS private network** exchanges only with nodes sharing a secret key (`swarm.key`) and does not connect to the public network. This is the appropriate configuration for a company, lab, or classroom.

```bash
# sur une machine, générer la clé partagée
printf '/key/swarm/psk/1.0.0/\n/base16/\n%s\n' "$(tr -dc 'a-f0-9' < /dev/urandom | head -c 64)" > swarm.key

# sur chaque nœud : copier swarm.key dans $IPFS_PATH, retirer les amorces publiques, ajouter les siennes
cp swarm.key ~/.ipfs/
ipfs bootstrap rm --all
ipfs bootstrap add /ip4/10.0.0.10/tcp/4001/p2p/12D3KooW...
export LIBP2P_FORCE_PNET=1        # refuse de démarrer sans swarm.key
ipfs daemon
```

Public gateways and indexers no longer serve any purpose: persistence and availability rely entirely on the nodes within the private network.

## 9.2 IPFS Cluster

**ipfs-cluster** coordinates a set of Kubo nodes to maintain a **replicated pin set** (`ipfs-cluster-service` on each machine, `ipfs-cluster-ctl` for administration, `ipfs-cluster-follow` to follow a public cluster in read-only mode).

```bash
ipfs-cluster-ctl peers ls
ipfs-cluster-ctl pin add --replication-min 2 --replication-max 3 bafybeig...
ipfs-cluster-ctl status bafybeig...
```

The cluster ensures that content remains pinned on *n* machines even if one fails, and automatically rebalances.

## 9.3 Pinning services

A **pinning service** stores your content on its nodes in exchange for a subscription. The **standard pinning API** (*Pinning Service API*) allows you to control Pinata, Filebase, Storacha (formerly web3.storage), 4EVERLAND, and others from Kubo:

```bash
ipfs pin remote service add pinata https://api.pinata.cloud/psa "$PINATA_TOKEN"
ipfs pin remote add --service=pinata --name="cours-ipfs" bafybeig...
ipfs pin remote ls --service=pinata --status=queued,pinning,pinned
```

Content is then available through the service even when your node is offline. **Filecoin** goes further: a storage provider cryptographically commits, for payment, to retain data for a contractual duration — this is the economic solution to the persistence problem.

## 9.4 Which solution to choose?

| Need | Solution |
|---|---|
| Share content for a few days, experiment | Personal node + public gateway |
| Stable site or documentation | Dedicated node (`server`) + DNSLink + pinning service as backup |
| Internal data, labs, classroom | Private network |
| High availability for thousands of objects | ipfs-cluster (and/or pinning service) |
| Long-term archiving with guarantee | Filecoin, via a service or aggregator |

# 10. Security, privacy, and operations

## 10.1 What is public

- **Content**: anything added to the public network is readable by anyone who obtains the CID; CIDs are rarely guessed but can spread (gateways, logs, Git repositories). Encrypting before adding is the only protection.
- **Your PeerID and IP addresses**: all connected peers know them; your DHT announcements reveal what you are providing.
- **What you access**: requesting a CID on the DHT and Bitswap is observable by the peers queried; a public gateway sees everything passing through it.

For sensitive content: encrypt (e.g., with `age` or application-level encryption), use a private network, or avoid IPFS altogether.

## 10.2 Deletion and right to be forgotten

Removing a pin and running the GC deletes **your** copy; other nodes, gateways, and services that have retrieved it retain it as long as they wish. Publishing personal data on IPFS therefore entails ongoing responsibility ([[Règlement Général sur la Protection des Données (RGPD)]]).

## 10.3 Hardening a node

- keep the RPC API on loopback; for the Web interface from another machine, use an SSH tunnel (`ssh -L 5001:127.0.0.1:5001 server`);
- apply the `server` profile on a public machine;
- limit resources: `Swarm.ResourceMgr` (enabled by default), `Swarm.ConnMgr.HighWater`, `Datastore.StorageMax`;
- **AutoTLS** (Kubo ≥ 0.33) automatically obtains a certificate for `*.libp2p.direct` to accept secure WebSocket connections from browsers: useful for a public node, unnecessary behind a NAT;
- regularly update (`ipfs update check`) and monitor Prometheus metrics exposed at `http://127.0.0.1:5001/debug/metrics/prometheus`;
- run the daemon under a dedicated user with no access to other data (see [[Sécurité avancée sous Linux]]).

## 10.4 Denylists

The **nopfs** plugin, integrated into Kubo, applies denylists in `.deny` format deposited in `$IPFS_PATH/denylists/`: the node refuses to serve, pin, or relay the listed CIDs. The community-maintained *Bad Bits* list catalogs reported content; a public gateway operator must apply it and document their reporting procedure.

## 10.5 Backing up a node

A node consists of: its **keys** (`ipfs key export`, and the `config` file containing the identity), its **pin list** (`ipfs pin ls --type=recursive --names`), and its **MFS** (`ipfs files stat /`). The blocks themselves can be re-exported as CAR or found on the network as long as another node pins them—hence the benefit of a second node or a pinning service.

# 11. Use cases and ecosystem

## 11.1 Decentralized web

A static site (documentation, blog, frontend application) is published in three commands: `ipfs add -r`, `ipfs name publish` or DNSLink update, and served via any gateway. Many Web3 interfaces (wallets, DEXs) publish their frontend this way, sometimes addressed via ENS (`nom.eth` → `contenthash` IPFS), so no host can make it disappear.

## 11.2 Blockchains and NFTs

A blockchain poorly stores large objects; it stores **CID**s very well. NFT metadata and images are referenced by `ipfs://bafy...` URIs: the chain's commitment authenticates the content without containing it. Persistence must still be organized (pinning service, Filecoin)—an NFT whose image is not pinned by anyone will no longer display anything.

## 11.3 Scientific data and archives

Large datasets (genomic, climate, corpus) are distributed by CID: stable citation, integrity verification, download from the nearest mirror, incremental updates (only modified blocks change). CAR archives are deposited in institutional repositories or on Filecoin.

## 11.4 Software distribution and packages

Linux distributions, package registries, and experimental model repositories are experimenting with IPFS-based distribution: deduplication across versions, peer-to-peer caching on campus, native verification. The connection to [[git]] is direct: both systems address by content and exchange verifiable objects.

## 11.5 The ecosystem in 2026

| Component | Role |
|---|---|
| **Kubo** | reference node (Go), CLI, gateway, RPC |
| **Helia** and `@helia/verified-fetch` | JavaScript implementation for Node.js and browsers |
| **Boxo** | reusable Go libraries (UnixFS, Bitswap, gateway) |
| **libp2p** | networking layer |
| **IPFS Desktop**, **IPFS Companion** | desktop and browser integration |
| **ipfs-cluster** | pin replication |
| **IPNI** (`cid.contact`), **someguy** | indexing and delegated routing |
| **Filecoin** | paid persistence |
| **IPFS Foundation**, **Shipyard** | specifications (specs.ipfs.tech, IPIP) and Kubo maintenance |

# 12. Limitations and challenges

## 12.1 Persistence

Nothing guarantees that a CID will remain available: half of IPFS "dead links" are content that is no longer pinned. Serious publishing requires an explicit pinning strategy (Chapter 9).

## 12.2 Performance and Latency

A "cold" DHT resolution takes one to several seconds; content provided by a single node behind a NAT can be slow or inaccessible. Remedies are known but partially re-centralize: gateways, pinning services, indexers, HTTP retrieval.

## 12.3 Privacy and Moderation

The protocol does not hide what is published or what is viewed. Moderation of public gateways (blocklists, removals) creates control points that the protocol sought to avoid precisely: an ongoing debate.

## 12.4 Resources and User Experience

A full node consumes bandwidth, connections, and disk space; on a laptop or mobile device, a lightweight client is preferred (delegated routing, trustless gateways, Helia in the browser). Native browser integration remains partial.

## 12.5 Protocol Evolution

Commands and formats evolve (`ipfs dht` replaced by `ipfs routing`, CID profiles, new gateways): a deployment must follow Kubo's release notes and IPIP, and explicitly fix the dependencies for CID reproducibility.

# 13. Practical Exercises

## Exercise 1 — First Node, First CID

1. Install Kubo, run `ipfs init --profile unixfs-v1-2025`, then `ipfs daemon`.
2. Add a text file; note its CID; find it using `ipfs cat`, the local gateway, and a public gateway.
3. Modify a character, add again: explain why the CID changes and why the old one remains accessible.

## Exercise 2 — One Content, One Identifier

1. Compute the CID of the same file on two machines using `ipfs add --only-hash`: compare.
2. Repeat after running `ipfs config profile apply unixfs-v0-2015` on one machine: explain the difference.
3. Convert a CIDv0 to CIDv1 using `ipfs cid format` and decompose the result with `ipfs cid inspect`.

## Exercise 3 — Explore a Merkle DAG

1. Add a 5 MiB file and a directory of 200 small files.
2. Using `ipfs ls`, `ipfs dag get`, `ipfs refs -r`, and `ipfs dag stat`, draw the resulting structure and count the blocks.
3. Modify a single file in the directory: which blocks are new?

## Exercise 4 — Private Network with Two Nodes

1. With two `ipfs/kubo` containers (or two machines), create a private network using `swarm.key`.
2. Verify with `ipfs swarm peers` that only the two nodes are visible.
3. Add content to one node, read it on the other; disconnect the first: what happens? Pin on the second and repeat.

## Exercise 5 — Publish a Site with IPNS

1. Build a small static site in the MFS (`ipfs files`).
2. Create a key, publish the directory using `ipfs name publish --key`.
3. Update a page, republish, measure propagation delay with short and long `--ttl`.

## Exercise 6 — Offline Transport

1. Export a directory as CAR, transfer it via USB to a machine without network, import it.
2. Corrupt a byte in the CAR file and re-import: observe the verification failure.

## Exercise 7 — Gateway and Verifiable Retrieval

1. Retrieve public content in CAR format from a trustless gateway using `curl`, import it locally.
2. Compare with a "classic" download from `ipfs.io`: what do we verify in each case?
3. Configure your own gateway with `Gateway.NoFetch` and test it.

## Exercise 8 — What the Network Sees

1. While a classmate downloads content you are providing, observe `ipfs bitswap ledger`, `ipfs swarm peers`, and `ipfs stats bw`.
2. List what your node announces to the DHT using `Provide.Strategy`.
3. Write, in ten lines, the threat model of a personal node.

## Exercise 9 — Pinning Service and DNSLink

1. Create an account with a service that supports the pinning API. From Kubo, pin the site from Exercise 5 to that service.
2. Add a `_dnslink` record on a test domain, resolve it using `ipfs resolve`, then via a gateway.
3. Shut down your node and verify that the site remains served.

## Project — Decentralized Document Portal

Publish versioned documentation: explicit CID profile, MFS as a working area, IPNS + DNSLink for the name, redundant pinning (second node or service), gateway with a denylist, key backup procedure, and a document explaining what is public, what is persistent, and why.

# 14. Cheat Sheet

| Need | Command |
|---|---|
| Initialize a public node | `ipfs init --profile server` |
| Apply the recommended CID profile | `ipfs config profile apply unixfs-v1-2025` |
| Start | `ipfs daemon --enable-gc` |
| Add a file / directory | `ipfs add file`, `ipfs add -r -w directory/` |
| Calculate a CID without storing | `ipfs add -Q --only-hash file` |
| Read, download, list | `ipfs cat`, `ipfs get`, `ipfs ls` |
| Inspect a CID / DAG | `ipfs cid inspect`, `ipfs dag get`, `ipfs dag stat` |
| Convert CIDv0 → v1 | `ipfs cid format -v 1 -b base32 <cid>` |
| Pin, list, unpin | `ipfs pin add --name`, `ipfs pin ls --names`, `ipfs pin rm` |
| Clean up | `ipfs repo gc` |
| Mutable working area | `ipfs files mkdir/cp/write/ls/stat` |
| Export / import a DAG | `ipfs dag export`, `ipfs dag import` |
| Who provides a CID? | `ipfs routing findprovs <cid>` |
| Announce immediately | `ipfs provide once <cid>` |
| Publish a name | `ipfs key gen`, `ipfs name publish --key=name /ipfs/<cid>` |
| Resolve a name | `ipfs name resolve`, `ipfs resolve /ipns/domain` |
| Remote pinning | `ipfs pin remote service add`, `ipfs pin remote add` |
| Peers, bandwidth, repo | `ipfs swarm peers`, `ipfs stats bw`, `ipfs repo stat --human` |
| Update Kubo | `ipfs update check`, `ipfs update install` |

# 15. Sources and Resources

- IPFS Documentation: <https://docs.ipfs.tech/> — concepts, Kubo quick start guide, command and configuration reference
- Specifications and IPIP: <https://specs.ipfs.tech/> — CID, UnixFS, trustless gateways, delegated routing, IPIP-499
- Kubo: <https://github.com/ipfs/kubo> and release notes <https://github.com/ipfs/kubo/releases>
- Official distributions: <https://dist.ipfs.tech/>
- Helia: <https://helia.io/> and <https://github.com/ipfs/helia>
- libp2p: <https://docs.libp2p.io/>
- IPFS Foundation: <https://ipfsfoundation.org/>
- Filecoin: <https://docs.filecoin.io/>
- IPFS Cluster: <https://ipfscluster.io/>
- Community forum: <https://discuss.ipfs.tech/>

# 16. Conclusion

IPFS shifts the question "where is this data?" to "what is this data?". The CID makes every content verifiable and independent of its source; the Merkle DAG makes large objects deduplicatable and parallelizable; libp2p, DHT, indexers, and Bitswap find and exchange blocks; IPNS and DNSLink provide stable names; trustless gateways, preferably, open everything to the regular web.

What the protocol does not provide—persistence, confidentiality, deletion, guaranteed performance—must be **decided and implemented**: redundant pinning, encryption, private network, service, or Filecoin. When used properly, IPFS is less of a "global hard drive" than a verifiable distribution layer, complementary to [[git]] for code and HTTP for access.
