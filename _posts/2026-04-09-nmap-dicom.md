---
layout: post
title: "DICOM 101: Associations and Network Security with Nmap"
description: "How DICOM's A-ASSOCIATE handshake exposes auth gaps, software stacks, and attack surface -- and how to map it with Nmap."
tags: [dicom, medical-devices, nmap]
mermaid: true
last_modified_at: 2026-12-24
---

When you scan a hospital network and see port `104` or `4242` open, Nmap's default script sends one DICOM handshake packet, sees a response, and prints `DICOM Service Provider discovered!`. Most pentesters move on.

The question worth asking: what else was sitting inside? How deep does this thing go? And perhaps we could try harder?

The `A-ASSOCIATE-AC` (the accept packet in DICOM's session handshake) already tells you who wrote the DICOM stack, often down to the version, and -- if you ask the right way -- every clinical service and file parser the server is willing to expose. No exploit, no PHI queries, and with no extra noise.

This post is about the association handshake and how to read it with Nmap. DICOM file-format attacks live in [DICOM Security 102]({% post_url 2026-04-16-dicom-file-format-security %}), and the active DIMSE C-operations (`C-ECHO`, `C-STORE`, `C-FIND`, `C-GET`, `C-MOVE`) get their own deep dive in [DICOM Security 103 tbd]({% post_url 2026-12-24-dicom-c-operations %}).

## How a DICOM Conversation Actually Starts

Before any patient record or CT slice moves across a network, two DICOM peers have to agree on ground rules. DICOM calls the client an **SCU** (Service Class User) and the server an **SCP** (Service Class Provider). The same physical box routinely plays both roles -- a CT scanner acts as an SCU when pushing images to a PACS (Picture Archiving and Communication System), and as an SCP when a workstation queries it.

Every classic DICOM session starts with a TCP handshake followed by an **`A-ASSOCIATE`** negotiation. Let's focus on what happens inside that clasic DICOMhandshake.

| Flavor | Common Port(s) | Transport | What you actually find |
| --- | --- | --- | --- |
| Classic DICOM (DIMSE) | `104`, `11112`, `4242` | Raw TCP | Plaintext AE Title string; no real identity proof |
| DICOM over TLS | `2762` (often `104`/`11112`) | TLS | Mutual cert + AE Title on paper; rare, mostly intra-hospital |
| DICOMweb (PS3.18) | `80`, `443`, `8042` | HTTP(S) | OAuth/bearer on paper; often default creds or unauthenticated REST |

Once an association is accepted, the peers speak **DIMSE** (DICOM Message Service Element). DIMSE splits into two families:

- **C-services (Composite):** The data plane (`C-ECHO`, `C-STORE`, `C-FIND`, `C-GET`, `C-MOVE`), where PHI and images are queried, uploaded, and retrieved. I break down how each C-operation works on the wire -- and how they get abused -- in [DICOM Security 103]({% post_url 2026-12-24-dicom-c-operations %}).
- **N-services (Normalized):** Workflow-state verbs (`N-CREATE`, `N-SET`, `N-ACTION`, `N-EVENT-REPORT`, `N-GET`) that move clinical procedures through lifecycle states -- things like MPPS (Modality Performed Procedure Step), Storage Commitment receipts, and Print jobs.

Why does that matter at the handshake? Because once an association is open, DICOM has **no per-operation authentication**. An `N-SET` flipping a procedure to `COMPLETED`, a forged Storage Commitment `N-EVENT-REPORT`, or a `C-STORE` pushing a file all land with the same trust level. Catution: Threat models routinely skip N-services because nobody looks past `C-FIND` and `C-STORE`, but both families inherit whatever trust the association granted.

## Who Checks If You're Allowed to Ask?

If an association unlocks functionality (queries, uploads, and workflow changes) then what stops hosts on the network from talking to a PACS?

In classic DICOM, the default gate is an **AE Title** (Application Entity Title) -- a plain 16-byte string sent in the `A-ASSOCIATE-RQ` header. There is no password, no token, and no cryptographic proof attached to it.

Think about what happens when that's your only access control and vendors ship it wide open. [Trend Micro's late-2025 Shodan scan](https://www.trendaisecurity.com/en-us/resources-insights/research/a-hidden-vulnerability-in-healthcare-exposed-dicom-servers-and-the-risk-to-patient-data) of 3,627 internet-exposed DICOM servers found **99.56%** accepted `ANY-SCP` (the wildcard AET meaning "any caller"). The insecure default is the deployed default.

Under the hood, `A-ASSOCIATE` enforces two separate gates:

| Gate | Question it answers | Typical failure |
| --- | --- | --- |
| **Called AE Title** | *Can you talk to me?* | `ANY-SCP` wildcard accepts every caller |
| **Abstract Syntax / SOP Class UID** | *What operations will I accept from you?* | `C-STORE` or `C-MOVE` left open on a role that only needs `C-FIND` |

When a server accepts `ANY-SCP`, that gate vanishes, leaving only a mostly guessable check of whatever operations/toles the server accepts. What you negotiate for is what is on that association (become immediately callable; covered in [DICOM Security 103]({% post_url 2026-12-24-dicom-c-operations %})).

Even when a site *does* turn off `ANY-SCP`, one physical box typically registers multiple AE Titles. Shuch as one for Storage, one for Worklist, another for Print... each with different permissions. Naming conventions like `MR_ER_3`, `PR-ct5_SCU`, or `WORKLIST_PROD` are predictable enough that wordlists work. The key takeaway: associations are per ae title which have **one or more of its roles**. Enumerate each AET separately, because their allowed services won't match.

### Doesn't the Spec Have Real Auth and TLS?

Yes. But seeing how they fail in practice explains why classic DICOM recon still works so well.

**User Identity Negotiation** adds a sub-item (Type `0x58`) inside `A-ASSOCIATE-RQ` that can carry a username, username + passcode, Kerberos ticket, SAML assertion, or JWT. The catch sits in [PS3.7 §D.3.3.7.3](https://dicom.nema.org/medical/dicom/current/output/chtml/part07/sect_D.3.3.7.3.html): if credentials fail, the server sends `A-ASSOCIATE-RJ` with `Result=1` (rejected-permanent), `Source=2` (service-provider), and `Reason=1` (`no-reason-given`). There is no dedicated "bad credentials" Reason code. Spec-compliant stacks separate an AET miss (`Source=1`) from a credential miss (`Source=2`) in that single Source byte, while plenty of real stacks flatten both into `1/1/1`.

**DICOM TLS (PS3.15)** defines solid TLS profiles with mutual authentication. The spec isn't the problem; deployment is. There is no `STARTTLS` upgrade in `A-ASSOCIATE` -- a port speaks either cleartext or TLS, and you find out by probing. In that same Trend Micro scan, only **0.14%** of exposed servers (5 out of 3,627) listened on the designated DICOM TLS port `2762`.

When encryption *does* show up in hospitals, it usually takes one of three workarounds instead of real mutual DICOM TLS:
1. **DICOMweb behind HTTPS** (cloud imaging APIs and modern gateways) -- transport is encrypted, but misconfigured REST auth still exposes PHI.
2. **Site-to-site VPN with plaintext DIMSE inside** -- the tunnel is encrypted; the DICOM hop inside is wide open.
3. **Server-auth TLS (or flat-CA mTLS)** -- either the AE Title still stands in for client identity, or every modality shares a hospital-wide CA with no certificate revocation and self-signed vendor defaults.

So on paper, DICOM has real authentication. On the wire, classic deployments still run on AE Titles alone. Kind of like a guest list with no bouncer. When a forged `N-EVENT-REPORT` hits an AET-only peer, nothing logs an auth failure; it just shows up as a broken workflow state, because the session never proved who sent it.

## What Nmap Can Tell You From One Handshake

Nmap has shipped [Paulino Calderon's `dicom` NSE library](https://seclists.org/nmap-dev/2019/q3/6), `dicom-ping`, and `dicom-brute` since 2019, and expanded into a full DICOM suite including `dicom-info`, `dicom-cfind-ls`, `dicom-cmove`, `dicom-get`, and `dicom-web-enum`. This post focuses on discovery (`dicom-ping`) and capability enumeration (`dicom-info`) -- active `C-FIND`, `C-MOVE`, and `C-GET` workflows live in [DICOM Security 103]({% post_url 2026-12-24-dicom-c-operations %}).

Let's walk through the recon steps in the order that you actually run them, and watch how each step answers questions left open by the last one.

### Step 1: Is it actually DICOM? (`dicom-ping`)

```bash
nmap -sS -p 104 <target>
```

A raw SYN scan tells you port `104` is open, which tells you almost nothing. Could be DICOM. Could be an SSH daemon someone bound to `104` by mistake. It's like confirming a building has a door. Congratulations.

Adding `-sC` pulls in both `dicom-ping` and `dicom-info` automatically across the standard DICOM ports (`104`, `2345`, `2761`, `2762`, `4242`, `11112`) -- avoid `-A` on hospital networks unless you actually want OS detection, version probes, and traceroute hitting sensitive modalities. To run just the discovery probe first:

```bash
nmap -p 4242 --script dicom-ping <target>
```

Against an Orthanc instance that enforces an AE Title allowlist on port `4242`, `dicom-ping` gives you:

```text
PORT     STATE SERVICE REASON
4242/tcp open  dicom   syn-ack
| dicom-ping:
|   dicom: DICOM Service Provider discovered!
|_  config: Called AET check enabled
```

Notice what happenes on the wire. Nmap doesn' run a full `C-ECHO` ping:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Nmap)
    participant S as Server (PACS)

    rect rgba(180, 180, 100, 0.25)
    Note over C,S: Phase 1: Association (What Nmap sends)
    C->>S: A-ASSOCIATE-RQ (0x01)<br/>Calling: "ECHOSCU"<br/>Called: "ANY-SCP"
    alt Server accepts
        S-->>C: A-ASSOCIATE-AC (0x02)<br/>UID (0x52) + Version (0x55)<br/>+ Accepted Contexts
        Note over C: Parse Vendor/Version<br/>& Accepted Surface
        C->>S: A-RELEASE-RQ (0x05)
        S-->>C: A-RELEASE-RP (0x06)
    else Server rejects
        S-->>C: A-ASSOCIATE-RJ (0x03)<br/>Result / Source / Reason
        Note over C: Distinguish AET Gate<br/>vs. SCP Busy
    end
    C-xS: [Close Socket]
    end

    rect rgba(200, 80, 80, 0.25)
    Note over C,S: SKIPPED: Phase 2 (DIMSE C-ECHO)
    C--xS: C-ECHO-RQ (P-DATA-TF 0x04)
    S--xC: C-ECHO-RSP (P-DATA-TF 0x04)
    end
```

One `A-ASSOCIATE-RQ` (association request) goes out. If the server accepts, Nmap reads the `A-ASSOCIATE-AC` and closes cleanly with `A-RELEASE-RQ` (`0x05`) / `A-RELEASE-RP` (`0x06`) instead of dropping the TCP socket -- because abruptly hanging up makes production PACS log an abort and trip abort-rate alerts. (On a timeout or unexpected PDU, it sends `A-ABORT` so the SCP frees the association slot immediately instead of waiting out its idle timer.)

Keep that single-exchange mental model -- everything below rides on reading those response bytes instead of throwing them away. When `ANY-SCP` succeeds (which fires on almost every internet-facing target), `dicom-ping` flags `Any AET is accepted (Insecure)` and immediately fingerprints the stack; on port `2762` with `-sV` (or `--script-args dicom.tls=true`), it also flags likely mutual TLS rejections instead of failing silently.

### Step 2: It rejected you. So which gate is shut? (`A-ASSOCIATE-RJ` & `dicom-brute`)

When `dicom-ping` or `dicom-info` hits an `A-ASSOCIATE-RJ`, three bytes at the end of that 10-byte PDU -- `(Result, Source, Reason)` per [PS3.8 §9.3.4](https://dicom.nema.org/medical/dicom/current/output/chtml/part08/sect_9.3.4.html) -- tell you what actually tripped:

| Result / Source / Reason | What tripped | Next move |
| --- | --- | --- |
| `1 / 1 / 7` (`called-AE-title-not-recognized`) | Explicit Called AE Title rejection | Brute the Called AET; pass via `dicom.called_aet=<AET>` |
| `1 / 1 / 3` (`calling-AE-title-not-recognized`) | Explicit Calling AE Title rejection (common on Q/R-gated PACS) | Pass a recognized client AET via `dicom.calling_aet=<AET>` |
| `1 / 2 / 1` (`service-provider-ACSE`, `no-reason-given`) | Spec-compliant `0x58` User Identity rejection (your AET passed) | Keep the AET; test `0x58` credentials |
| `1 / 1 / 1` (`service-user`, `no-reason-given`) | Generic reject. Without `0x58` in your RQ, treat as AET miss; with `0x58`, stacks that flatten codes return this for either | Pin a valid AET *without* `0x58` first, then re-test *with* `0x58` |
| `2 / 3 / 1` or `2 / 3 / 2` (`temporary-congestion` / `local-limit-exceeded`) | SCP association pool is full -- *not* an auth gate | Back off and retry; Nmap retries with backoff and reports `SCP busy` instead of falsely claiming an AET check |

(Two rarer codes to recognize if you see them in Wireshark: `1/1/2` is `application-context-not-supported`, and `1/2/2` is `protocol-version-not-supported`.)

To get past a Called AET gate, run `dicom-brute`. It's in the `auth` and `brute` categories (not `default`), and it runs Nmap's brute engine in password-only mode, so custom wordlists go through **`passdb`**:

```bash
nmap -p 104 --script dicom-brute <target>
# With a custom AE Title wordlist:
nmap -p 104 --script dicom-brute --script-args passdb=aets.txt <target>
```

Even if `ANY-SCP` worked, running `dicom-brute` is still worth it -- finding role-specific AETs (Worklist, Storage, Print) can open services `ANY-SCP` doesn't expose.

## Who Wrote the Code Parsing Your Packets?

Once you get an `A-ASSOCIATE-AC`, we need to look at what came back inside the User Information payload (Item Type `0x50`):

{% include associate_ac_pdu.html %}

Two nested TLV fields sit right there for us:

- **`0x52` Implementation Class UID:** Mandatory dot-notation OID. Even though the DICOM standard says UIDs *"shall not be 'parsed'"* ([PS3.5 Ch. 9](https://dicom.nema.org/medical/dicom/current/output/chtml/part05/chapter_9.html)), the root arc identifies the implementer: `1.2.276.0.7230010.3` is OFFIS DCMTK (a software toolkit); `1.2.840.113619` is GE Healthcare (a device manufacturer).
- **`0x55` Implementation Version Name:** Optional 16-character string. `OFFIS_DCMTK_369` maps straight to DCMTK 3.6.9.

### Why isn't `0x52` enough on its own?

Because medical device manufacturers routinely link an open-source or commercial toolkit (DCMTK, dcm4che, MergeCOM3, pynetdicom) and either leave the toolkit's default `0x52` UID untouched, or register their own manufacturer OID in `0x52` while leaving the toolkit's string in `0x55`.

If you're a pentester, which one matters more? Usually **`0x55`** because the library actually parsing PDUs on the wire is where the CVEs live, regardless of whose logo is on the front bezel. That's why Nmap's `dicom` library checks **both** fields independently using separate toolkit and manufacturer tables, prioritizing toolkit identity while surfacing the hardware OEM as `device_vendor` when they disagree:

```lua
local TOOLKIT_UID_PATTERNS = {
  {"^1%.3%.6%.1%.4%.1%.25403%.",                   "ClearCanvas"},
  {"^1%.2%.826%.0%.1%.3680043%.9%.3811%.",         "pynetdicom"},
  {"^1%.2%.826%.0%.1%.3680043%.8%.641%.",          "Orthanc"},
  {"^1%.2%.826%.0%.1%.3680043%.8%.1057%.",         "OsiriX/Horos"},
  {"^1%.2%.276%.0%.7230010%.3%.",                  "DCMTK"},
  {"^1%.2%.40%.0%.13%.",                           "dcm4che"},
  -- ...
}

local MANUFACTURER_UID_PATTERNS = {
  {"^1%.2%.840%.113619%.",                         "GE Healthcare"},
  {"^1%.3%.12%.2%.1107%.",                         "Siemens"},
  {"^1%.2%.840%.113704%.",                         "Philips"},
  {"^1%.3%.46%.670589%.",                          "Philips"},
  {"^1%.2%.840%.114257%.",                         "Agfa"},
  {"^1%.2%.392%.200036%.9125%.",                   "Fujifilm"},
  -- ...
}
```

When an association is accepted, `dicom-ping` populates Nmap's service version column and reports the resolved stack right away. Running with `-v` (or `--script-args dicom-ping.extended`) also prints the raw `0x52` and `0x55` fields -- here is real output against an open Orthanc instance running DCMTK 3.7.1:

```text
PORT      STATE SERVICE REASON  VERSION
11112/tcp open  dicom   syn-ack DCMTK 3.7.1
| dicom-ping:
|   dicom: DICOM Service Provider discovered!
|   config: Any AET is accepted (Insecure)
|   vendor: DCMTK
|   version: 3.7.1
|   impl_class_uid: 1.2.276.0.7230010.3.0.3.7.1
|_  impl_version_name: OFFIS_DCMTK_371
```

If a box advertises a GE Healthcare OID in `0x52` alongside `OFFIS_DCMTK_367` in `0x55`, `dicom-ping` surfaces both: `vendor: DCMTK`, `version: 3.6.7`, and `device_vendor: GE Healthcare`. If neither table matches, it prints `impl_class_uid`, `impl_uid_root` (the parent arc for an OID registry lookup), and `impl_version_name` so you never lose the raw fingerprint.

How much of the real world does that actually resolve? Quite a bit. In that same Trend Micro scan, open-source toolkit patterns alone resolved **63%** of exposed servers -- mostly DCMTK and OsiriX, including over 300 OsiriX boxes still running version `3.6.1`, a **2009 release**. Another **32%** returned missing or unparseable UIDs. The spec says UIDs "shall not be parsed," and plenty of vendors took that as license to make them unparseable.

## I Know the Stack. Now What Will It Let Me Do?

Knowing a box runs `DCMTK 3.7.1` or `dcm4che 5.35.1` still leaves the most important question unanswered: what role does this endpoint play, and which objects and codecs will it accept if you send them?

You don't need to send a single `C-FIND` or `C-STORE` to find out. You propose a curated list of Presentation Contexts inside one `A-ASSOCIATE-RQ` and read the per-context result codes in the `A-ASSOCIATE-AC` ([PS3.8 §9.3.3.2](https://dicom.nema.org/medical/dicom/current/output/chtml/part08/sect_9.3.3.2.html)): the server marks every proposed context as `accepted`, `user-rejection`, `no-reason`, `abstract-syntax-not-supported`, or `transfer-syntaxes-not-supported`.

There is one protocol catch that trips up naive capability scanners. When you propose a Presentation Context with eight Transfer Syntaxes attached, `A-ASSOCIATE-AC` only returns the **one** Transfer Syntax the SCP preferred (almost always `Explicit VR Little Endian`). sometimes hiding every compressed or vulnerable codec (JPEG, JPEG 2000, Deflate, RLE, JPEG-LS, HTJ2K) the server will also decode. To expose the full codec surface without extra round-trips, `dicom-info` appends one single-syntax context per candidate codec inside the same association (falling back cleanly if an MRI- or Ultrasound-only modality rejects CT).

For enumeration, packing the default `standard` probe into **one association with zero DIMSE commands** matters on hospital networks, where brittle modalities and small PACS association pools (often 10--50 slots shared with live clinical gear) don't tolerate 20 sequential handshakes. You can trade breadth against PDU size with `--script-args dicom-info.probe`:

| Depth | SOP classes proposed | Storage codec probes | `A-ASSOCIATE-RQ` footprint | When to use it |
| --- | --- | --- | --- | --- |
| `basic` | 1 (`Verification` only) | Implicit + Explicit VR LE | ~250 B (1 association) | Whisper-quiet fingerprint on fragile gear |
| `standard` *(default)* | 36 core (Storage, Q/R, MWL, MPPS, Storage Commitment, Print) | 8 single-syntax codecs (Implicit/Explicit LE, Deflate, JPEG Baseline/Lossless, JPEG 2000, RLE) | ~7.5 KB (1 association) | Everyday recon and codec mapping |
| `full` | 81 (36 core + 45 long tail: RT, waveforms, whole-slide, ophthalmic, UPS, Encapsulated CDA/STL, retired SOPs) | All 16 single-syntax codecs (adds Explicit VR BE, JPEG Extended, JPEG-LS, HTJ2K) | ~31 KB (2 sequential associations) | Exhaustive SOP and codec fingerprinting |

Here's what the default `dicom-info` output looks like against an Orthanc instance (`nmap -p 11112 --script dicom-info <target>`):

```text
PORT      STATE SERVICE
11112/tcp open  dicom
| dicom-info:
|   association: accepted (max_pdu=16384, vendor=DCMTK 3.7.1)
|   probe: standard (36 SOP classes + 8 transfer syntaxes proposed, 1 association)
|   services:
|     verification: yes - C-ECHO
|     storage: yes - C-STORE (25 SOP classes)
|     query: yes - C-FIND (Patient Root, Study Root)
|     retrieve: yes - C-GET, C-MOVE (Patient Root, Study Root)
|     storage_commitment: yes - N-ACTION, N-EVENT-REPORT
|   modalities: CT, Encapsulated Document, Endoscopy, Fluoroscopy, MRI, Mammography, Nuclear Medicine, PET, PET-CT, Secondary Capture, Ultrasound, X-Ray (CR), X-Ray (DX), X-Ray Angiography
|   inferred_device_class: PACS/VNA
|   transfer_syntaxes:
|     Deflated Explicit VR Little Endian
|     Explicit VR Little Endian
|     Implicit VR Little Endian
|     JPEG 2000 Image Compression
|     JPEG 2000 Image Compression (Lossless Only)
|     JPEG Baseline (Process 1)
|     JPEG Lossless, Non-Hierarchical, First-Order Prediction
|     RLE Lossless
|   results:
|     accepted:
|       count: 33
|       note: use -v to list all 33 accepted contexts
|     rejected:
|       3 abstract-syntax-not-supported
|   security:
|     transport: plaintext (no TLS)
|     findings:
|       No called-AET restriction (ANY-SCP accepted)
|       Unauthenticated Query/Retrieve accepted (C-FIND, C-GET, C-MOVE)
|       Unauthenticated Storage accepted (25 SOP classes)
|_      Plaintext transport (no TLS)
```

*(Pass `-v` to expand all 33 accepted SOP classes, `no` / `not probed` service rows, raw UIDs, and TLS certificate details; pass `-d` to list the rejected SOP classes by name.)*

Read that output as a **live attack-surface map**, not an asset-inventory checklist:

1. **`services`** is your verb list -- what DIMSE commands this peer will actually honor (`C-FIND`, `C-GET`, `C-MOVE`, `C-STORE`, worklist, `MPPS`, and right here on Orthanc, `storage_commitment: yes - N-ACTION, N-EVENT-REPORT`).
2. **Accepted Storage SOP classes + `transfer_syntaxes`** are your file-format and codec fuzzing targets. Every accepted entry is a parser path you can reach over the network. Notice `Encapsulated Document` sitting right in `modalities` above -- `Encapsulated PDF Storage` accepted alongside CT and MR, plus six compressed codec decoders (`Deflated`, `JPEG`, `JPEG 2000`, `RLE`). Nothing about CT acquisition needs PDF parsing, yet the SCP will hand a malformed PDF straight to whatever library it linked -- and when a manufacturer won't eat the V&V cost to re-validate a newer DCMTK build, that library is often years behind. That parser surface is the bridge straight into [DICOM Security 102]({% post_url 2026-04-16-dicom-file-format-security %}).
3. **`inferred_device_class`** translates the accepted list into operational context so you know what you're touching before you send another packet:
   - **`PACS/VNA`:** Storage + Q/R + workflow (`Modality-Worklist`, `MPPS`, or `Storage-Commitment`). The archive vault.
   - **`Archive front-end`:** Storage + Q/R, no workflow plumbing. A departmental cache or research PACS.
   - **`Modality (or unconfigured SCP)`:** Barely accepts more than Verification; usually the oldest, least-patched box on the VLAN.
   - **`RIS gateway / worklist broker`:** Modality Worklist without Storage. Schedules and demographics, no pixels.
   - **`Print server`:** Hardcopy film holdover that has no business answering outside the modality VLAN.

A few real-world PACS quirks are handled automatically underneath so you don't break live clinical gear or miss half the surface: associations are serialized to one per host at a time, older modalities that choke on a multi-KB proposal automatically step down to smaller 4 KB batches, SCPs that gate only Query/Retrieve behind an AE Title allowlist still get their open Verification/Storage surface mapped (with Q/R flagged as `gated`), and TLS endpoints get checked for missing mutual TLS and weak, expired, or self-signed certificates.

And keep the pipeline in mind: whatever an SCP accepts on `C-STORE` rarely stops there. `Modality -> PACS/VNA -> AI/ML -> viewer` -- each hop re-parses the object, and none re-authenticates it. The capability map at ingress is the attack surface every downstream parser inherits.

### Putting the Recon Flow Together

```bash
# 1. Discovery + AET check + vendor/version + default standard capability map
#    (add -sV to auto-detect TLS on 2762 or non-standard ports; use --script=+dicom-info for non-standard ports)
nmap -sC -sV -p 104,2345,2761,2762,4242,11112 <target>

# 2. If the AET gate rejects (or to find role-specific Called AETs)
nmap -p 104 --script dicom-brute --script-args passdb=aets.txt <target>

# 3. Exhaustive capability & codec map with a known AET (use dicom.tls=true to force TLS)
nmap -p 104 --script dicom-info \
  --script-args 'dicom.called_aet=<AET>,dicom-info.probe=full' <target>
```

*(For HTTP/HTTPS DICOMweb endpoints, check `dicom-web-enum` or [`dicom-web-info`](https://github.com/tmart234/nmap_dicom/blob/main/scripts/dicom-web-info.nse). Once `dicom-info` confirms Q/R is open, `dicom-cfind-ls`, `dicom-cmove`, and `dicom-get` are the next step -- covered in [DICOM Security 103]({% post_url 2026-12-24-dicom-c-operations %}).)*

## Where Nmap Stops

Nmap maps the surface; [my Scapy DICOM contrib module](https://github.com/secdev/scapy/commit/ded1d73d7c779099964338803ad7b366c99d6820) (merged into upstream Scapy) is what you reach for when you want to craft packets by hand. Such as targeted `C-FIND` queries, malformed PDUs against a parser, or `0x58` User Identity credential testing with SecLists' `medical-devices.txt`. That workflow can get its own post.

Even with Nmap's expanded DICOM scripts, gaps remain across the ecosystem:

- **No open-source SOC protocol parsers.** A Spicy grammar would give Zeek structured DICOM logging without writing C++, and Suricata still has no native Rust DICOM app-layer parser for inline detection. Hospital SOCs are largely blind inside port `104`.
- **No Metasploit modules.** There are no `auxiliary/scanner/dicom/*` modules and no framework exploits for published DCMTK or PACS CVEs -- pentesters still write Python one-offs every time.
- **Thin public AET wordlists.** SecLists' `Passwords/Common-Credentials/medical-devices.txt` is a starting point, not a corpus of real clinical naming patterns (`MR_ER_3`, `PR-ct5_SCU`, `<MFG>_<MODALITY>_<ROOM>`).

Those are still open problems, but the baseline recon stack underneath them just got a lot sharper. `dicom-ping` tells you it's DICOM and -- once you read the `AC` -- whose stack is actually on the wire, with an orderly `A-RELEASE` behind it. When you need the full capability, codec, and TLS map, a single `dicom-info` association hands it to you without firing a single DIMSE command.

Scapy + more intrductory DICOM next.
