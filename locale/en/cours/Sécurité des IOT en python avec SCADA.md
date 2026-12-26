---
schema_version: 1
uid: 01M02EX5CAQH72B8CY2VQNH9E2
titre: Security of IOT in Python with SCADA
aliases:
- Sécurité IoT
- SCADA
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- securite
- iot
- scada
- python
- systemes-industriels
resume: 'Advanced course on IoT, OT, and SCADA cybersecurity with Python: architecture, segmentation, IEC 62443, MQTT, Modbus, OPC UA, BLE, PKI/TLS, supervision, incident response, secure development, and European regulatory framework.'
niveau: avance
prerequis:
- '[[Python]]'
- '[[Les protocoles de communications]]'
- '[[Sécurité avancée sous Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-24
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CA3GFKZNS8WWVQ0C1J
empreinte_source: 3f4164ff8fb392d116522927fcd4b992
---
# Security of IoT Systems in Python with SCADA

> [!abstract] Objective
> Design, develop, deploy, monitor, and maintain a secure IoT/IIoT/OT architecture using Python: OT terminology and threat model, zone and conduit segmentation, safe handling of industrial protocols (MQTT, Modbus, OPC UA, BLE), cryptography and PKI, detection, incident response, standards ISA/IEC 62443, NIST SP 800-82, and Cyber Resilience Act.

See also: [[Sécurité avec Python]], [[Sécurité avancée sous Linux]], [[Les protocoles de communications]], [[Docker]].

This course presents the security of **IoT**, **IIoT**, **OT**, and **SCADA** systems with a practical focus on Python.

The goal is not to learn how to "attack a programmable logic controller," but to know how to **design, develop, deploy, monitor, and maintain** an industrial connected architecture without turning field equipment into an entry point to the control system.

> [!warning] OT Security and Operational Safety
> An acceptable test on a web application can be dangerous on a physical process. Loss of communication, unexpected commands, or restarts can cause production stoppages, equipment degradation, or human risk. Active manipulations in this course must be performed on **simulators, test benches, or explicitly authorized environments**, never on a production system.

The course is based on principles from **NIST SP 800-82 Rev. 3**, the **ISA/IEC 62443** series, the **ETSI EN 303 645** standard for consumer IoT, and official specifications for MQTT, Modbus, and OPC UA.

# Table of Contents

1. [[#1. IoT, IIoT, OT, and SCADA: Terminology and Architecture]]
2. [[#2. OT Security Threat Model and Objectives]]
3. [[#3. Defensive architecture: zones, conduits, and segmentation]]
4. [[#4. Asset Inventory, Identity, and Supply Chain]]
5. [[#5. Industrial Protocols and IoT]]
6. [[#6. Industrial Cryptography, TLS, and PKI]]
7. [[#7. Identities, Permissions, and Remote Access]]
8. [[#8. Secure Python Development for IoT and OT]]
9. [[#9. Secure MQTT with Python]]
10. [[#10. Modbus with Python: Observe Before Commanding]]
11. [[#11. OPC UA and Python]]
12. [[#12. Bluetooth Low Energy with Bleak]]
13. [[#13. OT Logging, Detection, and Observability]]
14. [[#14. Incident Response and Business Continuity]]
15. [[#15. Equipment Hardening and Lifecycle]]
16. [[#16. Standards and Regulations]]
17. [[#17. Reference Architecture for the Mini-Project]]
18. [[#18. Practical Exercises]]
19. [[#19. Operational Checklists]]
20. [[#20. Resources and conclusion]]

# 1. IoT, IIoT, OT, and SCADA: Terminology and Architecture

## 1.1. IoT, IIoT, and OT Are Not Synonyms

**IoT** (*Internet of Things*) refers to physical objects connected to the internet capable of measuring, computing, communicating, or acting.

**IIoT** (*Industrial Internet of Things*) applies these principles to industrial environments: sensors, meters, gateways, condition-based maintenance equipment, energy monitoring, etc.

**OT** (*Operational Technology*) is a broader scope. It encompasses systems that **detect or cause a change in the physical world**: programmable logic controllers, control systems, production lines, water treatment, electrical distribution, buildings, transportation, etc.

An OT device may not be connected to the internet yet remain critical from a cybersecurity perspective.

## 1.2. SCADA, DCS, PLC, RTU, and HMI

Some fundamental terms:

| Element | Typical Role |
|---|---|
| **PLC / API** | programmable logic controller locally controlling a process |
| **RTU** | remote terminal unit collecting measurements and controlling equipment |
| **HMI / IHM** | operator interface for visualization and control |
| **SCADA** | supervision, data logging, and control across a site or multiple sites |
| **DCS** | distributed control system, common in continuous industrial processes |
| **Historian** | specialized database for industrial time-series data |
| **Engineering workstation** | configuration/programming station for controllers and control systems |
| **Safety system / SIS** | independent safety-related system |

A SCADA is therefore not "a server controlling sensors." It is a **set of functions and components**, often combining older and newer technologies that must coexist for decades.

## 1.3. Why OT differs from traditional IT

An OT security policy must account for specific constraints:

- availability and determinism;
- long equipment lifespans;
- infrequent maintenance windows;
- dependency on vendors and proprietary firmware;
- historically trusted network protocols;
- physical consequences of incorrect commands;
- safety, quality, or certification requirements;
- high sensitivity to aggressive scans and intrusive tools.

In IT, a service can sometimes be quickly restarted to apply a patch. In OT, a restart may require shutting down an entire line and following a restart procedure.

## 1.4. Simplified Architecture

```mermaid
flowchart TB
    Cloud[Services cloud / SI métier]
    IT[IT de l'entreprise]
    DMZ[DMZ industrielle]
    SCADA[SCADA / Historian / supervision]
    CTRL[PLC / RTU / contrôleurs]
    FIELD[Capteurs / actionneurs]

    Cloud --> IT
    IT --> DMZ
    DMZ --> SCADA
    SCADA --> CTRL
    CTRL --> FIELD
```

This diagram is intentionally simplified. The key point is that the connection between IT and industrial control must be **managed**, not reduced to a simple bidirectional IP routing.

## 1.5. Python in this context

Python is particularly useful for:

- collecting telemetry;
- writing gateways and adapters;
- querying APIs;
- automating configuration checks;
- analyzing logs and PCAP files;
- building simulators for testing;
- integrating MQTT, Modbus, or OPC UA;
- enriching a SIEM;
- writing certificate validation or inventory tools.

Python is, however, rarely the right choice for hard real-time control loops or certified safety functions.

# 2. OT Security Threat Model and Objectives

## 2.1. CIA, but not only

The classic triad remains useful:

- **confidentiality**: preventing unauthorized access;
- **integrity**: preventing unauthorized modification;
- **availability**: maintaining service capability.

In an OT environment, additional considerations include:

- **safety** (*safety*);
- **authenticity** of equipment and commands;
- **traceability** of actions;
- **resilience** and ability to return to a safe state;
- **freshness** of measurements or commands to limit replay attacks;
- **process control** even in degraded conditions.

## 2.2. Threat, vulnerability, exposure, and risk

A **vulnerability** is a weakness.

A **threat** is a potential cause of an incident.

**Exposure** describes how accessible or usable an asset is to the threat.

**Risk** combines likelihood and impact.

It's important to avoid prioritizing vulnerabilities solely based on a CVSS score. In an workshop, a low-exposure service with a high CVSS score may be less urgent than an unsegmented remote access directly providing access to the control network.

## 2.3. Threat Sources

Incidents do not come solely from external attackers:

- compromised identifiers;
- remote provider;
- configuration error;
- maintenance computer infected;
- USB key;
- compromised software dependency;
- vulnerable firmware;
- forgotten account;
- accidentally exposed equipment;
- hardware or network defect;
- malicious internal action.

## 2.4. Attack surfaces

An IoT/SCADA architecture often has multiple simultaneous attack surfaces:

1. hardware and physical access;
2. bootloader and firmware;
3. operating system;
4. network services;
5. industrial protocols;
6. APIs and web applications;
7. MQTT broker or gateway;
8. cloud;
9. mobile application;
10. update chain;
11. dependencies and build chain;
12. human and machine accounts.

## 2.5. Threat modeling

A simple method consists of documenting for each flow:

- source;
- destination;
- protocol;
- expected identity;
- data carried;
- need for confidentiality;
- need for integrity;
- possible action;
- consequence of failure;
- existing controls;
- available logging.

Example:

| Flow | Primary risk | Expected controls |
|---|---|---|
| sensor → MQTT broker | impersonation / false data | machine identity, TLS, topic ACLs |
| HMI → PLC | unauthorized command | segmentation, ACLs, identity, safety logic |
| IT → historian | lateral movement | DMZ, one-way traffic if possible, dedicated account |
| maintenance workstation → OT | provider compromise | bastion, MFA, access window, logging |

## 2.6. Security by design and fail-safe

Security should not be added as an afterthought.

It must be defined from the outset:

- the expected safe state during a failure;
- authorized commands;
- physical boundaries;
- update strategy;
- identity revocation;
- recovery after connectivity loss;
- observability needed to diagnose an incident.

An essential rule: **cybersecurity must not remove independent safety mechanisms**.

# 3. Defensive architecture: zones, conduits, and segmentation

## 3.1. From Purdue model to zones and conduits

The Purdue model remains a useful educational tool for understanding industrial levels, but a modern architecture should not be rigidly confined to layer numbers.

The ISA/IEC 62443 standard primarily reasons in terms of **zones** and **conduits**:

- a **zone** groups assets with comparable security needs;
- a **conduit** represents authorized communications between zones.

This approach forces documentation of **why a flow exists**.

## 3.2. Example of zones

```mermaid
flowchart LR
    Internet((Internet))
    IT[Zone IT]
    DMZ[DMZ industrielle]
    SUP[Zone supervision]
    CTRL[Zone contrôle]
    SAFETY[Zone sûreté]

    Internet -. accès contrôlé .-> IT
    IT -->|flux explicitement autorisés| DMZ
    DMZ -->|flux limités| SUP
    SUP -->|protocoles nécessaires| CTRL
    CTRL -. séparation forte .- SAFETY
```

## 3.3. Segmentation principles

Good segmentation aims to:

- reduce the number of systems able to directly connect to an automation device;
- limit ports and protocols to those actually required;
- separate administration, supervision, and control;
- isolate legacy equipment;
- prohibit arbitrary routing from the office network;
- log passages between zones;
- prevent a compromised IoT device from becoming a general gateway.

## 3.4. Industrial DMZ

An industrial DMZ can host:

- data relays;
- proxy/reverse proxy;
- transfer server;
- log collector;
- historian replica;
- update relay;
- administration bastion.

The goal is to avoid a direct trust relationship **IT ↔ control network**.

## 3.5. Firewalls and flow whitelists

In OT, a whitelist approach is often realistic because flows are more predictable.

Example matrix:

| Source | Destination | Service | Allowed |
|---|---|---|---|
| IoT gateway | broker | MQTT/TLS | yes |
| HMI | PLC | Modbus TCP | if necessary |
| office workstation | PLC | any | no |
| SIEM | OT equipment | incoming connection | generally no |
| OT equipment | NTP collector | NTP | yes, controlled |

## 3.6. Microsegmentation and Zero Trust

"Zero Trust" does not mean removing networks or placing an EDR agent on every device.

Transposable ideas for OT are:

- no trust based solely on network location;
- explicit identity;
- least privilege;
- flow verification;
- logging;
- fine segmentation when equipment supports it.

## 3.7. Unidirectional Flows

For certain critical cases, a **data diode** or a logically unidirectional architecture can significantly reduce the risk of commands originating from a less secure network.

This does not suit all use cases: it is necessary to verify acknowledgment, command, and maintenance requirements.

# 4. Asset Inventory, Identity, and Supply Chain

## 4.1. You cannot protect what you do not know

The inventory must include:

- type and function;
- owner;
- manufacturer and model;
- serial number;
- firmware/OS version;
- network addresses;
- protocols;
- certificates;
- critical dependencies;
- network zone;
- end-of-support date;
- criticality;
- backup/restore method.

## 4.2. Passive Inventory Before Active Scanning

In an industrial network, passive observation is often preferable:

- switch tables;
- DHCP/DNS logs;
- firewall;
- SPAN/TAP;
- vendor inventory;
- CMDB;
- authorized network captures.

An active scanner must be tested and validated before use on fragile or old equipment.

## 4.3. SBOM

A **Software Bill of Materials** lists the software components of a product.

It facilitates:

- identifying vulnerable dependencies;
- assessing the impact of a CVE;
- managing the lifecycle;
- compliance;
- rapid response to a supply chain compromise.

Common formats:

- CycloneDX;
- SPDX.

## 4.4. Provenance and Signatures

A robust update chain should address:

- who built the firmware?
- from which code?
- with which dependencies?
- has the artifact been modified?
- does the device verify its signature?
- can a vulnerable version be rolled back?

## 4.5. Vulnerability Management

In OT, "patch immediately" is not always feasible.

The process must include:

1. qualification of the affected asset;
2. analysis of actual exposure;
3. patch testing;
4. vendor validation;
5. rollback plan;
6. maintenance window;
7. compensating measures if the patch is delayed.

A compensating measure could be a firewall rule, additional isolation, or removal of an unnecessary service.

# 5. Industrial Protocols and IoT

## 5.1. A Rule: The Protocol Does Not Replace the Architecture

Even an encrypted protocol does not fix:

- a shared administrator account;
- a compromised maintenance workstation;
- an unverified certificate;
- overly broad ACLs;
- a vulnerable application;
- lack of segmentation.

## 5.2. MQTT 5.0

MQTT is a lightweight **client/server publish/subscribe** protocol.

Clients publish to **topics** and subscribe to necessary topics. A broker distributes messages.

```mermaid
sequenceDiagram
    participant S as Capteur
    participant B as Broker
    participant H as Historian

    S->>B: CONNECT authentifié
    H->>B: SUBSCRIBE usine/+/temperature
    S->>B: PUBLISH usine/l1/temperature
    B->>H: PUBLISH usine/l1/temperature
```

### QoS

- **0**: at most once;
- **1**: at least once, so duplicates may occur;
- **2**: exactly once at the MQTT protocol level, with more exchanges.

QoS does not replace application-level idempotency.

### MQTT Security

To consider:

- TLS;
- certificate or appropriate authentication mechanism;
- distinct identities per device;
- topic-based ACLs;
- publication rights limitation;
- rate/size limitation;
- logging;
- identifier revocation;
- no anonymous broker exposed to the internet.

## 5.3. Modbus

Modbus is widely used in industrial systems.

Current terminology uses **client/server** rather than master/slave.

The historical Modbus TCP on port 502 does not natively provide:

- encryption;
- strong authentication;
- cryptographic integrity;
- fine-grained authorization.

It must therefore be protected by the network architecture when devices do not support a more modern mechanism.

### Modbus Security

The **Modbus Security** specification combines Modbus with TLS and X.509v3 certificates. It uses port 802 and can carry role information for authorization.

This does not mean that all Modbus devices on the market support Modbus Security.

## 5.4. OPC UA

OPC UA was designed with a richer security model:

- application certificates;
- SecureChannel;
- signing and encryption;
- user authentication;
- authorization;
- auditing;
- security profiles.

The 1.05.06 version of Part 2 of the specification describes the current security model.

A common mistake is to deploy OPC UA in anonymous mode without security "because the network is internal." This negates a significant part of its value.

## 5.5. HTTP and APIs

IoT gateways often expose HTTP APIs.

In such cases, standard web controls should be applied:

- HTTPS;
- authentication;
- object-level authorization;
- input validation;
- CSRF protection if cookies are used;
- rate limiting;
- logging;
- secret management;
- dependency updates.

## 5.6. CoAP

CoAP is designed for constrained environments. Depending on the architecture, its security may rely on DTLS, OSCORE, or mechanisms defined by the used ecosystem.

Resource constraints are not a justification for transmitting sensitive commands without authentication.

## 5.7. Bluetooth Low Energy

BLE uses, among other things:

- advertising;
- connections;
- GATT;
- services and characteristics;
- pairing/bonding depending on use cases.

The actual security level depends on the association mode, hardware, application, and identity validation.

## 5.8. Wireless Network

Wi-Fi, LTE/5G, LoRaWAN, Zigbee, Thread, or other technologies may be relevant depending on the case.

For each, it is necessary to distinguish between:

- radio identity;
- link encryption;
- application identity;
- end-to-end security;
- key management and rotation.

# 6. Industrial Cryptography, TLS, and PKI

## 6.1. Encryption Is Not Authentication

Cryptography serves several properties:

- confidentiality;
- integrity;
- authentication;
- signing;
- key exchange.

An encrypted connection to the wrong server remains dangerous.

## 6.2. TLS

TLS protects a client/server channel against eavesdropping and modification when:

- the protocol and algorithms are correctly configured;
- the certificate is verified;
- the name/identity is verified;
- the private key is protected;
- the certificate chain is managed;
- obsolete versions are disabled when the fleet allows.

## 6.3. mTLS

**Mutual TLS** also authenticates the client via certificate.

For IoT, this allows having a cryptographic identity per device rather than a shared password across an entire product line.

## 6.4. Industrial PKI

An industrial PKI involves:

- certification authority;
- enrollment;
- private key storage;
- rotation;
- renewal;
- revocation;
- sufficiently reliable clock;
- equipment replacement procedure.

## 6.5. Hardware Keys

When the risk level justifies it:

- TPM;
- secure element;
- HSM;
- TrustZone or equivalent hardware mechanism.

The goal is to make key extraction more difficult than simply reading a file on the partition.

## 6.6. Application Secrets

To avoid:

```python
MQTT_PASSWORD = "mot-de-passe-de-production"
```

Prefer environment injection or a secrets manager:

```python
import os

mqtt_password = os.environ["MQTT_PASSWORD"]
```

But an environment variable is not a vault: it mainly reduces the risk of committing the secret in Git.

## 6.7. Data-at-Rest Encryption

Depending on requirements:

- disk encryption;
- encrypted database;
- application-level encryption of certain fields;
- separate key management;
- encrypted backups.

# 7. Identities, Permissions, and Remote Access

## 7.1. Human and Machine Identities

It is necessary to distinguish between:

- operator;
- administrator;
- vendor;
- application;
- gateway;
- sensor;
- automation device;
- cloud service.

A shared "iot" account across 300 devices prevents proper revocation and traceability.

## 7.2. Least Privilege

Examples:

- a temperature sensor publishes but does not command;
- an historian reads but does not program a PLC;
- an application subscribes only to relevant topics;
- the supervision account does not have firmware configuration rights.

## 7.3. Default Accounts

Default universal passwords are particularly dangerous for IoT.

A modern product should allow:

- a unique secret per device or initial enrollment;
- secure modification of credentials;
- blocking/slowing down of failed attempts;
- a controlled recovery procedure.

## 7.4. Remote Access

A typical OT remote access should pass through:

1. a named identity;
2. MFA;
3. a VPN or adapted Zero Trust access;
4. a bastion/jump host;
5. time-limited authorization;
6. logging;
7. immediate revocation capability.

Avoid direct exposure of VNC, RDP, SSH, automation web interfaces, or MQTT brokers to the internet.

## 7.5. Vendor Accounts

Vendor accounts should:

- be named;
- be disabled outside of intervention if possible;
- be limited to the necessary zone;
- not use the same password across multiple clients;
- undergo periodic review.

# 8. Secure Python Development for IoT and OT

## 8.1. Isolated Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Do not randomly install packages via `sudo pip` on a production gateway.

## 8.2. Dependencies

Best practices:

- versioned dependency file;
- lockfile if the tool supports it;
- controlled package source;
- review of direct dependencies;
- regular updates;
- SBOM generation when the product is distributed.

## 8.3. Typing and Data Models

Received sensor data must be considered **untrustworthy**.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Measurement:
    device_id: str
    temperature_c: float
    sequence: int


def validate_measurement(data: dict) -> Measurement:
    device_id = str(data["device_id"])
    temperature = float(data["temperature_c"])
    sequence = int(data["sequence"])

    if not device_id or len(device_id) > 64:
        raise ValueError("device_id invalide")
    if not -80.0 <= temperature <= 200.0:
        raise ValueError("température hors plage")
    if sequence < 0:
        raise ValueError("séquence invalide")

    return Measurement(device_id, temperature, sequence)
```

Business validation is not only a protection against attackers: it also prevents a faulty sensor from injecting an absurd value into the decision system.

## 8.4. Deserialization

Avoid formats capable of executing code during loading.

For simple messages, JSON is often safer than `pickle` when data crosses a trust boundary.

```python
import json

payload = json.loads(raw_payload)
```

Never load a `pickle` received from an untrusted device or network.

## 8.5. System Commands

Avoid:

```python
import os
os.system(f"outil --device {device_id}")
```

Prefer:

```python
import subprocess

subprocess.run(
    ["outil", "--device", device_id],
    check=True,
    timeout=10,
)
```

And validate `device_id` before use.

## 8.6. Timeouts

A network service without a timeout can block a gateway.

```python
import requests

response = requests.get(
    "https://api.example.invalid/status",
    timeout=(3.0, 10.0),
)
response.raise_for_status()
```

## 8.7. Structured Logs

```python
import json
import logging

logger = logging.getLogger("gateway")


def audit_event(event: str, **fields: object) -> None:
    logger.info(json.dumps({"event": event, **fields}, sort_keys=True))
```

Do not log:

- passwords;
- private keys;
- full tokens;
- unnecessary personal data.

## 8.8. Privileges

A Python gateway typically does not need to run as root.

Separate:

- strictly necessary hardware access;
- network service;
- administration;
- secret storage.

## 8.9. Tests

Test at minimum:

- invalid inputs;
- network loss;
- expired certificate;
- unavailable broker;
- duplicate message;
- restart;
- failover;
- out-of-range sensor value;
- full disk;
- incorrect clock.

# 9. Secure MQTT with Python

## 9.1. Paho MQTT Library

The Eclipse Paho Python client is a common library for MQTT.

Installation:

```bash
python -m pip install paho-mqtt
```

## 9.2. TLS Example

```python
import os
import ssl
import paho.mqtt.client as mqtt

BROKER = os.environ.get("MQTT_HOST", "mqtt.example.invalid")
PORT = int(os.environ.get("MQTT_PORT", "8883"))
TOPIC = "usine/ligne1/temperature"


def on_connect(client, userdata, flags, reason_code, properties):
    if reason_code == 0:
        print("Connexion MQTT établie")
    else:
        print(f"Connexion refusée: {reason_code}")


client = mqtt.Client(
    mqtt.CallbackAPIVersion.VERSION2,
    protocol=mqtt.MQTTv5,
)
client.on_connect = on_connect

client.tls_set(
    ca_certs="certs/ca.pem",
    certfile="certs/device.pem",
    keyfile="certs/device-key.pem",
    tls_version=ssl.PROTOCOL_TLS_CLIENT,
)

client.connect(BROKER, PORT, keepalive=60)
client.publish(TOPIC, payload="21.4", qos=1)
client.loop_forever()
```

Key points:

- the CA must be the expected one;
- do not use `tls_insecure_set(True)` in production;
- protect `device-key.pem`;
- assign specific rights to the device certificate.

## 9.3. Topic ACLs

A sensor `sensor-42` might have:

```text
publish: usine/ligne1/sensors/sensor-42/telemetry
subscribe: usine/ligne1/sensors/sensor-42/config
```

It should not be able to publish to:

```text
usine/ligne1/commands/#
```

## 9.4. Client ID

The Client ID must not be used as the sole proof of identity.

It is visible at the protocol level and must be associated with a real authentication mechanism.

## 9.5. Retained Messages and Last Will

Retained messages and Last Will are useful but must be designed carefully.

An old retained command message can be dangerous if the application treats it as a new instruction.

A good rule: reserve retained messages for **explicitly designed states/configurations**, not for burst commands.

## 9.6. Application-Level Replay Protection

For certain sensitive commands, add:

- unique identifier;
- sequence number;
- timestamp;
- validity duration;
- idempotency.

Example structure:

```json
{
  "command_id": "018f...",
  "device_id": "pump-02",
  "issued_at": "2026-08-29T12:00:00Z",
  "expires_at": "2026-08-29T12:00:30Z",
  "action": "set_mode",
  "value": "standby"
}
```

# 10. Modbus with Python: Observe Before Commanding

## 10.1. PyModbus

PyModbus is a modern Python implementation of the Modbus protocol. Version 3.15.0 was released in August 2026.

Installation:

```bash
python -m pip install "pymodbus>=3.15,<4"
```

## 10.2. Security Principle of the Lab

> [!important]
> The examples below must target **a local simulator or a laboratory equipment explicitly authorized**. Start with read operations. Writing to a real process is excluded from this course.

## 10.3. Reading a Register on a Local Simulator

```python
from pymodbus.client import ModbusTcpClient

HOST = "127.0.0.1"
PORT = 15020

with ModbusTcpClient(HOST, port=PORT, timeout=3) as client:
    if not client.connected:
        raise RuntimeError("Impossible de joindre le simulateur")

    result = client.read_holding_registers(
        address=0,
        count=2,
        device_id=1,
    )

    if result.isError():
        raise RuntimeError(f"Erreur Modbus: {result}")

    print(result.registers)
```

The exact signature of a library may evolve: check the documentation corresponding to the version locked in the project.

## 10.4. Defending a Legacy Modbus TCP Network

When the asset only supports classic Modbus TCP:

- isolate the network;
- filter source/destination;
- allow only necessary clients;
- monitor function codes;
- block port 502 from general IT;
- use a bastion for administration;
- disable unnecessary functions if the product allows;
- log configuration changes.

## 10.5. Modbus Security

When supported, Modbus Security provides:

- TLS;
- mutual authentication via X.509v3 certificates;
- channel integrity;
- role information for authorization;
- port 802.

Always verify the actual compatibility of the equipment and the used library.

## 10.6. Detection

Interesting events to monitor:

- new Modbus client;
- sudden change in frequency;
- unusual function code;
- access to a register range never observed;
- write outside maintenance window;
- repeated errors;
- firmware or automation logic change.

# 11. OPC UA and Python

## 11.1. Why OPC UA Is Different

OPC UA provides a rich information model and standardized security functions.

It notably distinguishes:

- application identity;
- user identity;
- SecureChannel;
- Session;
- roles and permissions;
- audit.

## 11.2. asyncua

The `asyncua` project provides an asynchronous OPC UA client and server for Python. Version 2.0.1 was released in June 2026 and requires Python 3.10 or higher.

```bash
python -m pip install "asyncua>=2.0,<3"
```

## 11.3. Simple Read on a Laboratory Server

```python
import asyncio
from asyncua import Client


async def main() -> None:
    url = "opc.tcp://127.0.0.1:4840/lab/"

    async with Client(url=url) as client:
        node = client.get_node("ns=2;s=Temperature")
        value = await node.read_value()
        print(value)


asyncio.run(main())
```

This example shows the API, not a production configuration.

## 11.4. In Production: SignAndEncrypt

For a real deployment, prefer an endpoint offering an appropriate SecurityPolicy with **signing and encryption**, managing:

- client application certificate;
- private key;
- trusted server certificate;
- trust list;
- renewal;
- revocation;
- user authentication;
- roles and permissions.

Do not automatically accept any server certificate.

## 11.5. Anonymous

The Anonymous mode may be acceptable for an isolated demonstrator, but should be an explicit choice.

On an industrial system, anonymous reading can already expose:

- tag names;
- topology;
- production states;
- recipes;
- information facilitating a subsequent attack.

## 11.6. Authorization

Authentication answers: **who are you?**

Authorization answers: **what can you do?**

An operator, an historian, and an engineering workstation do not require the same permissions.

# 12. Bluetooth Low Energy with Bleak

## 12.1. Replace PyBluez for New BLE Projects

The old course used PyBluez and an example inspired by a Bluetooth exploit. PyBluez now indicates that the project is no longer under development.

For a new multiplatform Python BLE project, **Bleak** is a more current option.

```bash
python -m pip install "bleak>=3,<4"
```

## 12.2. Scan Your Lab

```python
import asyncio
from bleak import BleakScanner


async def main() -> None:
    devices = await BleakScanner.discover(timeout=5.0)
    for device in devices:
        print(device.name, device.address)


asyncio.run(main())
```

> [!warning]
> A radio scan can reveal equipment that does not belong to you. The fact that a device broadcasts a BLE advertisement does not authorize you to connect to it or test its characteristics.

## 12.3. Read a Characteristic on a Test Device

```python
import asyncio
from bleak import BleakClient

DEVICE = "AA:BB:CC:DD:EE:FF"
MODEL_NUMBER_UUID = "00002a24-0000-1000-8000-00805f9b34fb"


async def main() -> None:
    async with BleakClient(DEVICE) as client:
        raw = await client.read_gatt_char(MODEL_NUMBER_UUID)
        print(raw.decode(errors="replace"))


asyncio.run(main())
```

The address above is fictional. Use only a device from the lab.

## 12.4. Pairing Is Not Application Authorization

Depending on BLE modes, pairing may protect the link but does not necessarily define business rights.

A critical application may require additional measures:

- application identity;
- challenge;
- product-specific key;
- replay protection;
- authorization control for each sensitive command.

## 12.5. Common BLE Errors

- sensitive write characteristic without control;
- debug mode left active;
- identical secret across all devices;
- unsigned firmware;
- lack of updates;
- sensitive information in advertising;
- excessive trust in MAC address.

# 13. OT Logging, Detection, and Observability

## 13.1. Observe Without Disruption

OT monitoring should prioritize low-intrusion sources:

- SPAN/TAP;
- firewall;
- broker logs;
- OPC UA server logs;
- bastion logs;
- Windows/Linux events;
- syslog;
- historian;
- configuration traces.

## 13.2. Network IDS

Common tools:

- Suricata;
- Zeek;
- specialized OT solutions.

The term **Bro** is historical: the project has been called Zeek for several years.

## 13.3. Baseline

OT networks often exhibit relatively stable behavior.

A baseline can be established:

- source/destination pairs;
- protocols;
- ports;
- message frequency;
- function codes;
- volumes;
- administration schedules.

An anomaly does not prove an attack, but provides a useful signal.

## 13.4. Python Event Analysis

```python
from collections import Counter
from dataclasses import dataclass
from datetime import datetime


@dataclass(frozen=True)
class Event:
    timestamp: datetime
    source: str
    destination: str
    protocol: str


def count_protocols(events: list[Event]) -> Counter[str]:
    return Counter(event.protocol for event in events)
```

In a real pipeline, events will need to be normalized and timestamped with a controlled time source.

## 13.5. Simple Detection of New Equipment

```python
KNOWN = {"plc-01", "hmi-01", "gateway-01"}


def detect_unknown(asset_id: str) -> bool:
    return asset_id not in KNOWN
```

A simple, reliable, and explainable control often outweighs an unmanageable machine learning model.

## 13.6. AI and Anomaly Detection

Machine learning can help detect complex patterns, but requires managing:

- process drift;
- seasonality;
- production changes;
- false positives;
- training data;
- explainability;
- ML pipeline security.

An AI alert should not automatically trigger a critical physical action without appropriate safeguards.

## 13.7. Timestamping

Without a coherent clock, an investigation becomes difficult.

Plan for:

- secure/controlled NTP according to context;
- internal source;
- logging of drift;
- standardized timezone, often UTC in logs.

# 14. Incident Response and Business Continuity

## 14.1. Prepare Before the Incident

A plan must contain:

- responsible parties;
- manufacturer contacts;
- escalation procedures;
- network topology;
- inventory;
- backups;
- reference images;
- emergency keys and certificates;
- manual/degraded operation procedure;
- safe shutdown criteria.

## 14.2. First Priority: Safety

During an OT incident:

1. protect people;
2. maintain the process in a safe state;
3. limit propagation;
4. preserve evidence when it does not compromise safety;
5. restore in a controlled manner.

## 14.3. Do Not Automatically "Unplug Everything"

A reflexive action such as cutting the network or powering down all systems can worsen the situation.

Containment must be prepared with operations/safety teams.

## 14.4. Evidence Acquisition

According to authorized procedures:

- save logs;
- export firewall rules;
- retain authentication events;
- capture traffic from a dedicated infrastructure;
- record versions and hashes;
- document each response action.

## 14.5. Restoration

Do not return a system to production simply because it "reboots."

Verify:

- approved firmware/software;
- expected configuration;
- identities and certificates;
- accounts;
- network rules;
- automation logic;
- monitoring;
- backups;
- root cause.

## 14.6. Exercises

Conduct regular tabletop exercises:

- broker loss;
- expired certificate;
- engineering workstation ransomware;
- compromised IoT gateway;
- Active Directory outage;
- cloud provider unavailability;
- faulty firmware update.

# 15. Equipment Hardening and Lifecycle

## 15.1. Secure Boot

Secure Boot aims to prevent the loading of unauthorized software at boot.

Depending on the hardware:

- trusted root;
- signed bootloader;
- signed firmware;
- chain verification;
- debug mode locked.

## 15.2. Signed Updates

An update must be:

- authentic;
- intact;
- compatible;
- atomic if possible;
- recoverable after power loss;
- protected against rollback to a vulnerable version when necessary.

## 15.3. A/B Update

On embedded equipment, an A/B strategy can maintain:

- active partition;
- new partition;
- health validation;
- automatic rollback if update fails.

## 15.4. Unused Services

Disable:

- Telnet;
- debug web server;
- unused maintenance shell;
- unnecessary UPnP;
- demo accounts;
- exposed development interfaces.

## 15.5. Embedded Linux

For a Linux gateway:

- non-root user;
- read-only filesystem where possible;
- AppArmor/SELinux per platform;
- minimal capabilities;
- seccomp for exposed services;
- local firewall;
- atomic updates;
- controlled persistent logs.

See also [[Sécurité avancée sous Linux]].

## 15.6. Physical Protection

Depending on the threat:

- seals;
- enclosure;
- debug ports disabled;
- bootloader locked;
- hardware storage of keys;
- tamper detection;
- access control to cabinets.

## 15.7. End of Life

Plan from purchase:

- support duration;
- patch availability;
- replacement procedure;
- secret erasure;
- certificate revocation;
- secure destruction or reconditioning.

# 16. Standards and Regulations

## 16.1. NIST SP 800-82 Rev. 3

The **NIST SP 800-82 Rev. 3**, published in September 2023, is a reference guide for OT security. It emphasizes specific performance, reliability, and safety requirements for operational systems.

It is useful for:

- architecture;
- risk management;
- segmentation;
- access control;
- monitoring;
- incident response.

## 16.2. ISA/IEC 62443

The ISA/IEC 62443 series covers cybersecurity for industrial automation and control systems.

Key sections include:

- **62443-2-1** : security program for asset owners;
- **62443-3-2** : system design risk assessment;
- **62443-3-3** : system requirements and Security Levels;
- **62443-4-1** : secure product development lifecycle;
- **62443-4-2** : component technical requirements.

The concepts of **zones**, **conduits**, and security levels are central.

## 16.3. ETSI EN 303 645

For consumer IoT, ETSI EN 303 645 provides a cybersecurity baseline.

The V3.1.3 version published in 2024 addresses, among other things:

- absence of default universal passwords;
- vulnerability management;
- updates;
- protection of sensitive data;
- reduction of attack surface;
- resilience.

This standard is not a substitute for IEC 62443 for an industrial system, but several principles are common.

## 16.4. NIS2

The European NIS2 directive strengthens cybersecurity obligations for many essential and important sectors.

For an affected organization, the following must be addressed:

- governance;
- risk management;
- continuity;
- supply chain;
- incident management;
- notification;
- technical and organizational measures.

Exact modalities depend on the applicable national transposition.

## 16.5. Cyber Resilience Act

The European **Cyber Resilience Act (CRA)** applies to products containing digital elements within its scope.

As of August 29, 2026:

- the regulation came into force on December 10, 2024;
- provisions related to conformity assessment bodies have been applicable since June 11, 2026;
- reporting obligations under Article 14 will apply from **September 11, 2026**;
- general application is scheduled for **December 11, 2027**.

For an IoT manufacturer, this reinforces the importance of:

- security by design/default;
- risk assessment;
- vulnerability handling;
- updates;
- documentation;
- lifecycle tracking.

## 16.6. Compliance ≠ absolute security

Certification or compliance demonstrates that a set of requirements has been addressed. It does not guarantee the absence of vulnerabilities or proper daily operation.

# 17. Reference Architecture for the Mini-Project

## 17.1. Objective

Build a local lab simulating:

- two sensors;
- a Python gateway;
- an MQTT broker;
- a Modbus simulator;
- a laboratory OPC UA server;
- log collection;
- a small read-only interface.

No real industrial equipment is required.

## 17.2. Architecture

```mermaid
flowchart LR
    S1[Capteur simulé 1]
    S2[Capteur simulé 2]
    GW[Passerelle Python]
    MQTT[Broker MQTT TLS]
    HIST[Historian simulé]
    MON[Collecteur logs]
    MB[Simulateur Modbus]
    UA[Serveur OPC UA lab]

    S1 --> GW
    S2 --> GW
    GW -->|mTLS| MQTT
    MQTT --> HIST
    GW --> MON
    GW -->|lecture| MB
    GW -->|lecture| UA
```

## 17.3. Mandatory Principles

The project must adhere to:

- no private keys in Git;
- distinct identities;
- ACL topics;
- isolated lab network;
- read-only Modbus/OPC UA for basic labs;
- structured logs;
- timeouts;
- data validation;
- tests;
- documented data flows;
- certificate renewal procedures.

## 17.4. Python Directory Structure

```text
iot-lab/
├── pyproject.toml
├── README.md
├── .gitignore
├── src/
│   └── gateway/
│       ├── __init__.py
│       ├── config.py
│       ├── models.py
│       ├── mqtt.py
│       ├── modbus.py
│       ├── opcua.py
│       └── main.py
├── tests/
│   ├── test_models.py
│   └── test_config.py
└── certs/
    └── README.md
```

Real private keys must not be stored in the `certs/` directory of the repository.

## 17.5. Configuration

```python
from dataclasses import dataclass
import os


@dataclass(frozen=True)
class Settings:
    mqtt_host: str
    mqtt_port: int
    device_id: str


def load_settings() -> Settings:
    return Settings(
        mqtt_host=os.environ["MQTT_HOST"],
        mqtt_port=int(os.environ.get("MQTT_PORT", "8883")),
        device_id=os.environ["DEVICE_ID"],
    )
```

## 17.6. Telemetry Model

```python
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
import json


@dataclass(frozen=True)
class Telemetry:
    device_id: str
    temperature_c: float
    sequence: int
    timestamp: str

    def to_json(self) -> str:
        return json.dumps(asdict(self), separators=(",", ":"))


def make_telemetry(device_id: str, value: float, sequence: int) -> Telemetry:
    if not -80 <= value <= 200:
        raise ValueError("Valeur hors plage")

    return Telemetry(
        device_id=device_id,
        temperature_c=value,
        sequence=sequence,
        timestamp=datetime.now(timezone.utc).isoformat(),
    )
```

## 17.7. Success Criteria

The project is successful if:

- flows are documented;
- a sensor cannot publish to another sensor's topic;
- an unapproved certificate is rejected;
- invalid values are rejected;
- broker loss does not indefinitely block the program;
- recovery is possible;
- secrets are not in Git;
- logs allow reconstruction of the timeline.

# 18. Practical Exercises

## TP 1 — Map an Architecture

Based on a fictional architecture:

1. identify IT, DMZ, supervision, control, and field;
2. list the flows;
3. classify assets by criticality;
4. propose zones and conduits;
5. identify unnecessary flows.

Deliverable: Mermaid diagram + flow matrix.

## TP 2 — Threat Model for an IoT Gateway

Analyze a Linux gateway that:

- reads an automation device;
- publishes to MQTT;
- receives a configuration;
- has maintenance SSH access.

Identify at least:

- 10 threats;
- impact;
- preventive control;
- detection control;
- recovery strategy.

## Lab 3 — MQTT Broker

Configure a local broker with:

- TLS;
- client-specific identities;
- topic ACLs;
- logs;
- anonymous access disabled.

Test only with laboratory clients.

## Lab 4 — Paho MQTT

Create two clients:

- `sensor-01` publishes its temperature;
- `historian` subscribes to telemetry.

Verify that `sensor-01` cannot publish to a command topic.

## Lab 5 — Simulated Modbus

Start a local simulator and:

1. read an authorized register range;
2. handle timeouts and errors;
3. log the request;
4. detect out-of-range addresses before sending.

No writing to real equipment.

## Lab 6 — Lab OPC UA

Create or use a local OPC UA server and:

- discover an endpoint;
- read a variable;
- identify the security modes offered;
- explain why Anonymous + None is not suitable for production.

## Lab 7 — BLE with Own Peripheral

With a laboratory BLE device:

- scan;
- identify its services;
- read a non-sensitive characteristic;
- document pairing, application authentication, and permissions.

## Lab 8 — Passive Detection

From a provided or synthetic log set:

- establish a baseline;
- detect a new device;
- detect a new source/destination pair;
- detect an abnormal frequency increase.

## Lab 9 — Tabletop Incident

Scenario: the provider's credentials for a bastion have been compromised.

Define:

1. incident criteria;
2. first actions;
3. OT verification;
4. containment;
5. secret rotation;
6. restoration;
7. elements to retain for investigation.

## Lab 10 — Final Project

Assemble the mini-project from Chapter 17 and conduct a review based on:

- inventory;
- architecture;
- identities;
- encryption;
- least privilege;
- observability;
- recovery;
- supply chain;
- documentation.

# 19. Operational Checklists

## 19.1. New IoT Device Checklist

- [ ] owner identified;
- [ ] criticality defined;
- [ ] firmware/version inventoried;
- [ ] end-of-support known;
- [ ] universal password absent;
- [ ] unique identity;
- [ ] signed updates;
- [ ] rollback mechanism controlled;
- [ ] unnecessary services disabled;
- [ ] ports documented;
- [ ] logs available;
- [ ] renewable certificate;
- [ ] secret erasable at end-of-life;
- [ ] SBOM available or generable;
- [ ] vulnerability disclosure process known.

## 19.2. MQTT Broker Checklist

- [ ] TLS;
- [ ] anonymous access disabled;
- [ ] distinct identity per machine;
- [ ] topic ACLs;
- [ ] no excessive wildcards;
- [ ] size limits;
- [ ] connection/throughput limits;
- [ ] logs;
- [ ] configuration backup;
- [ ] certificate rotation;
- [ ] monitoring for unusual connections.

## 19.3. Modbus Checklist

- [ ] no direct Internet access;
- [ ] authorized clients explicitly listed;
- [ ] segmentation;
- [ ] passive inspection;
- [ ] expected function codes documented;
- [ ] known register ranges;
- [ ] maintenance supervised;
- [ ] Modbus Security evaluated if hardware compatible;
- [ ] logical automation backup;
- [ ] restoration procedure tested.

## 19.4. OPC UA Checklist

- [ ] appropriate SecurityPolicy;
- [ ] `SignAndEncrypt` when required;
- [ ] trust list managed;
- [ ] certificates not blindly accepted;
- [ ] Anonymous disabled if unnecessary;
- [ ] separate roles;
- [ ] audit enabled;
- [ ] certificate renewal tested;
- [ ] unnecessary endpoints removed.

## 19.5. Remote Access Checklist

- [ ] MFA;
- [ ] named account;
- [ ] bastion;
- [ ] limited duration;
- [ ] logged session;
- [ ] least privilege;
- [ ] tested revocation;
- [ ] no exposed OT services directly;
- [ ] hardened admin workstation.

## 19.6. Python application checklist

- [ ] isolated environment;
- [ ] locked dependencies;
- [ ] secrets absent from Git;
- [ ] validated inputs;
- [ ] network timeout;
- [ ] TLS verified;
- [ ] no untrusted `pickle`;
- [ ] no unnecessary `shell=True`;
- [ ] logs without secrets;
- [ ] non-root account;
- [ ] failure tests;
- [ ] SBOM;
- [ ] update procedure.

# 20. Resources and conclusion

## 20.1. Standards and guides

Primary references to consult in their current version:

- NIST SP 800-82 Rev. 3 — *Guide to Operational Technology Security*;
- ISA/IEC 62443 series;
- MQTT Version 5.0 — OASIS Standard;
- Modbus and Modbus Security specifications — Modbus Organization;
- OPC UA Part 2 — *Security Model* — OPC Foundation;
- ETSI EN 303 645 — consumer IoT cybersecurity;
- NIS2 Directive;
- Regulation (EU) 2024/2847 — Cyber Resilience Act.

## 20.2. Python tools and libraries

As of summer 2026, some useful projects include:

| Need | Project |
|---|---|
| MQTT | `paho-mqtt` |
| Modbus | `pymodbus` 3.x |
| OPC UA | `asyncua` 2.x |
| BLE | `bleak` 3.x |
| HTTP | `requests` / `httpx` |
| validation | dataclasses / Pydantic depending on project |
| tests | `pytest` |
| quality | Ruff, mypy depending on policy |

Avoid building a new BLE project on PyBluez: the upstream project indicates it is no longer under development.

## 20.3. Key principles to remember

1. **Safety and process availability structure OT security.**
2. **Segment before exposing.**
3. **An identity per device is better than a shared secret.**
4. **Encrypting a protocol is insufficient without authorization and key management.**
5. **Passively observe before actively scanning.**
6. **Legacy protocols like Modbus TCP often assume architectural protection.**
7. **OPC UA offers security mechanisms that must actually be enabled and managed.**
8. **Python is excellent for gateways, automation, and observability, not for replacing safety functions.**
9. **Supply chain and update cycle are part of the product.**
10. **A tested restoration is a security control.**

## 20.4. Links to other courses

- [[Python]];
- [[Sécurité avec Python]];
- [[Sécurité avancée sous Linux]];
- [[Les protocoles de communications]];
- [[HTTP]];
- [[Docker]];
- [[LDAP]];
- [[OAuth OpenID]].

## 20.5. Conclusion

Securing IoT and SCADA systems does not mean applying a TLS layer at the last moment. It requires reasoning about the **entire system**: physical asset, firmware, identity, network, protocol, application, human access, supervision, update, and recovery.

The best design is the one that continues to produce a comprehensible and safe behavior when:

- a device fails;
- an identity is compromised;
- the network disappears;
- a certificate expires;
- the cloud becomes unavailable;
- a message is duplicated;
- data is anomalous;
- an update fails.

In an industrial environment, mature cybersecurity is not just the ability to **prevent** an attack: it is also the ability to **limit its impact, detect it, maintain a safe state, and restore service in a controlled manner**.
