---
layout: post
title: "DICOM Security 103: Inside the C-Operations"
description: "Once A-ASSOCIATE succeeds, DIMSE C-operations move the data. Here is how C-ECHO, C-STORE, C-FIND, C-GET, and C-MOVE actually work on the wire -- and how they fail."
tags: [dicom, medical-devices, nmap]
mermaid: true
---

In [DICOM Security 101]({% post_url 2026-04-09-nmap-dicom %}), we stopped at `A-ASSOCIATE-AC` and closed the socket cleanly with `A-RELEASE`. That handshake maps the doors: it tells you who wrote the stack, whether `ANY-SCP` is wide open, and which services the server is willing to accept.

This post is about what happens when you actually walk through the door.

Once an association is open, the peers switch from handshake PDUs to `P-DATA-TF` (`0x04`) packets carrying **DIMSE** (DICOM Message Service Element) commands. The half of DIMSE that moves patient records, schedules, and pixels is the **C-operations** (Composite services): `C-ECHO`, `C-FIND`, `C-GET`, `C-MOVE`, and `C-STORE`. Understanding how each verb behaves on the wire -- and where people misunderstand them -- is the difference between a vague "port 104 is open" finding and an accurate clinical-risk assessment.

*(If you haven't read the handshake breakdown yet, start with [DICOM Security 101]({% post_url 2026-04-09-nmap-dicom %}). File-format and codec parsing attacks live in [DICOM Security 102]({% post_url 2026-04-16-dicom-file-format-security %}).)*

## What Actually Happens After `A-ASSOCIATE`?

Every C-operation rides inside `P-DATA-TF` (`0x04`) PDUs as two pieces: a **Command Set** (always encoded in Implicit VR Little Endian per PS3.7, regardless of what you negotiated) and an optional **Data Set** (encoded in the Transfer Syntax accepted for that Presentation Context).

The security invariant from 101 still governs everything here: **DICOM has no per-verb authentication.** Once `A-ASSOCIATE-AC` accepts a Presentation Context, any C-operation bound to that SOP Class UID runs with the full trust of the association.

| Operation | What it does | Carries a Data Set? | Primary security impact |
| --- | --- | --- | --- |
| `C-ECHO` | Protocol-level ping (`Verification` SOP Class) | No | Confirms the DIMSE layer is alive behind a proxy or gateway |
| `C-FIND` | Queries patient, study, series, instance, or worklist metadata | Yes (query keys) | PHI exposure, demographic scraping, scoping what's on the PACS |
| `C-GET` | Pulls DICOM objects back over the *current* association | Yes (IDs + returned objects) | Direct PHI exfiltration through NAT/firewalls without a registered AET |
| `C-MOVE` | Tells the SCP to open a *new* outbound `C-STORE` to a destination AET | Yes (IDs; objects go out-of-band) | Pivoting via registered peers, forced outbound connections, storage flooding |
| `C-STORE` | Uploads a DICOM object to the SCP | Yes (full DICOM object) | File-format/codec fuzzing ingress, study injection, storage DoS |

Notice the split: `C-FIND`, `C-GET`, and `C-MOVE` are the **Query/Retrieve (Q/R)** family, `C-STORE` is the write path, and `C-ECHO` is the heartbeat. Each one has its own quirks on the wire.

## `C-ECHO`: More Than a Ping (and Why Nmap Skips It)

`C-ECHO` is the simplest C-operation: a command-only request against the Verification SOP Class (`1.2.840.10008.1.1`) with no Data Set. The server replies with a `C-ECHO-RSP` and status `0x0000` (Success).

In 101, we saw that `dicom-ping` doesn't even bother sending `C-ECHO` -- an `A-ASSOCIATE-AC` already proves the box speaks DICOM and hands you its `0x52`/`0x55` stack fingerprint. So when does `C-ECHO` actually matter?

When you're testing whether a box *really* transitions from association negotiation into DIMSE processing. Some DICOM routers, load balancers, and proxy gateways terminate `A-ASSOCIATE` at the edge and only hand off to a backend PACS when the first `P-DATA-TF` arrives. If `A-ASSOCIATE-AC` succeeds but `C-ECHO` hangs or aborts, you just learned there is a middlebox or a dead backend behind that port.

## `C-FIND`: Reading the Index Before You Touch a Pixel

`C-FIND` is how a workstation asks a PACS "what do you have?" without downloading a single megabyte of image data. On a pentest, it's usually the fastest, quietest way to prove PHI exposure and scope what sits behind an open AE Title.

### How the Q/R Hierarchy Actually Works

DICOM Query/Retrieve organizes data as a tree:

```text
PATIENT -> STUDY -> SERIES -> IMAGE (Instance)
```

A `C-FIND-RQ` Data Set contains two kinds of tags:
- **Matching keys** (populated values, often wildcards like `PatientName = "*"` or a `StudyDate` range) that filter what the SCP returns.
- **Return keys** (empty tags) that tell the SCP which fields you want filled in on each `C-FIND-RSP` -- `PatientID`, `StudyInstanceUID`, `Modality`, `NumberOfSeriesRelatedInstances (0020,1209)`, or even vendor private tags.

Two Information Models matter in practice: **Study Root** (starts at `STUDY` and descends to `SERIES` and `IMAGE`) and **Patient Root** (starts at `PATIENT`). Most modern PACS support Study Root by default; older archives sometimes only answer Patient Root, so a good scanner tries Study Root and falls back cleanly.

One often-overlooked cousin: **Modality Worklist (MWL)** uses `C-FIND` too, just against a different SOP Class UID. Instead of querying archived exams, MWL queries *scheduled* procedures -- patient names, DOBs, accession numbers, and exam times before the patient even walks into the scanner room. That service frequently lives on a separate RIS gateway or a different AE Title than the main PACS.

### Running `C-FIND` Without Knocking Over a Hospital PACS

A naive `C-FIND` script that dumps every instance on a production PACS with unbounded wildcard queries is a great way to saturate an archive's database and get yourself kicked off the engagement. That's why `dicom-cfind-ls` (in [`nmap_dicom`](https://github.com/tmart234/nmap_dicom/blob/main/scripts/dicom-cfind-ls.nse)) defaults to `SERIES` level, requests `NumberOfSeriesRelatedInstances (0020,1209)` instead of issuing per-instance queries, bounds results (25 per query, 50 sub-queries), and reuses one serialized association per host:

```bash
nmap -p 4242 --script dicom-cfind-ls <target>
```

Against an open PACS, that gives you a clean, bounded inventory of what's exposed:

```text
PORT     STATE SERVICE
4242/tcp open  dicom
| dicom-cfind-ls:
|   DICOM Q/R Results: (Study Root, FIND)
|   Patients: 2
|   Studies: 3
|   Series: 4
|   Instances: 47
|   Listing:
|     [Patient] John Doe (ID: PATIENT001)
|       [Study] 20250115 - CT Abdomen (CT) 1.2.3.4.5.1
|         [Series] #1 CT (30 images) 1.2.3.4.5.1.1
|       [Study] 20250320 - MR Brain (MR) 1.2.3.4.5.2
|         [Series] #1 MR (15 images) 1.2.3.4.5.2.1
|     [Patient] Jane Smith (ID: PATIENT002)
|       [Study] 20250210 - CR Chest (CR) 1.2.3.4.5.3
|         [Series] #1 CR (2 images) 1.2.3.4.5.3.1
|_  WARNING: Patient data accessible without authentication
```

You can narrow the scope with `--script-args` (`dicom-cfind-ls.modality=CT`, `dicom-cfind-ls.study_date=20250101-20250131`, `dicom-cfind-ls.level=IMAGE`, or `dicom-cfind-ls.private_tags='00091001:LO;00291010:OB'`) when you're verifying whether specific cohorts or vendor private attributes are leaking.

## `C-GET` vs. `C-MOVE`: Pulling Data vs. Weaponizing the PACS

Once `C-FIND` hands you a `StudyInstanceUID` or `SeriesInstanceUID`, there are two ways to retrieve the actual DICOM files: `C-GET` and `C-MOVE`. People routinely lump them together, and that's a mistake -- their network mechanics and attack paths are completely different.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Attacker / SCU)
    participant S as PACS (SCP)
    participant P as Registered Peer (Workstation)

    rect rgba(80, 140, 200, 0.2)
    Note over C,S: C-GET (Single Association -- In-Band)
    C->>S: C-GET-RQ (Study/Series UID)
    S-->>C: C-STORE-RQ (DICOM Object on SAME socket)
    C->>S: C-STORE-RSP (Success)
    S-->>C: C-GET-RSP (Completed)
    end

    rect rgba(200, 130, 60, 0.2)
    Note over C,P: C-MOVE (Two Associations -- Out-of-Band)
    C->>S: C-MOVE-RQ (UID + Move Destination AET)
    Note over S: Lookup AET -> IP:port<br/>in local routing table
    S->>P: New A-ASSOCIATE-RQ (Outbound)
    P-->>S: A-ASSOCIATE-AC
    S->>P: C-STORE-RQ (DICOM Object)
    P-->>S: C-STORE-RSP (Success)
    S->>P: A-RELEASE-RQ / RP
    S-->>C: C-MOVE-RSP (Completed)
    end
```

### Why `C-GET` Is the Cleanest Exfil Path

In `C-GET`, the SCP sends `C-STORE` sub-operations **back over the exact TCP association you already opened**. You don't need a listening port, you don't need to be registered in the PACS routing table, and NAT or stateful firewalls don't get in the way.

When `C-GET` (or open `C-FIND` + `C-GET`) is enabled alongside `ANY-SCP`, pulling PHI requires zero exploitation. [Greenbone's 2019 audit](https://www.greenbone.net/wp-content/uploads/Greenbone_Security_Report_Unprotected_Patient_Data_a_Review.pdf) found a single exposed PACS holding 1.23 million studies with SSNs alongside an archive of US Army hospital data -- no exploit required, just a DICOM client pointed at a public IP.

### Why `C-MOVE` Gets Misunderstood

Pause on `C-MOVE`, because people often assume you can hand a PACS an arbitrary IP address and have it ship images straight to your laptop. You can't.

In a `C-MOVE-RQ`, you hand the PACS a **Move Destination AE Title**, not an IP. The PACS looks that AET up in its own static `AET -> IP:port` routing table and opens a **new outbound `A-ASSOCIATE` + `C-STORE`** to whatever address is registered for that name.

So why does `C-MOVE` still matter on a pentest? Three reasons:
1. **You're on (or can claim) a registered peer's address.** If you've landed on a clinical workstation, a shared jump box, or a DHCP segment where a registered AET lives, naming that AET in `C-MOVE-RQ` makes the PACS ship PHI straight to your listener.
2. **Forced outbound connections (SSRF-lite).** Even when you can't receive the files, `C-MOVE` lets an unauthenticated caller force the PACS to initiate outbound TCP/DICOM connections toward trusted internal peers -- useful for mapping which AETs exist in the PACS routing table (an unknown Move Destination returns `0xA801` / Move Destination Unknown, while a valid one triggers an outbound attempt).
3. **Peer flooding.** Pointing a PACS at a low-storage modality or a fragile workstation with a large `C-MOVE` pushes gigabytes of unsolicited `C-STORE` traffic at a downstream device that trusts the PACS implicitly.

Once `dicom-info` and `dicom-cfind-ls` confirm Q/R is open, `dicom-get` and `dicom-cmove` are the Nmap scripts for testing those retrieval paths directly.

## `C-STORE`: The Write Path Nobody Re-Authenticates

If `C-FIND`, `C-GET`, and `C-MOVE` are about reading PHI, `C-STORE` is about writing into the clinical pipeline -- and it's the verb most modalities use all day long to push CT, MR, and X-Ray series into the PACS. (On HTTP/DICOMweb, `STOW-RS` is the equivalent.)

Leaving `C-STORE` open to `ANY-SCP` (or on an AE Title that only needs read access) opens three distinct problems:

1. **Network-reachable parser and codec fuzzing.** Every Storage SOP Class and Transfer Syntax that `dicom-info` saw accepted in `A-ASSOCIATE-AC` is a parser you can feed directly over `C-STORE` -- including `Encapsulated PDF Storage` and compressed image codecs like JPEG 2000, Deflate, and RLE. That's the exact bridge into [DICOM Security 102]({% post_url 2026-04-16-dicom-file-format-security %}): a malformed object you push over `C-STORE` hits whatever library the SCP linked, and often hits every downstream consumer too.
2. **Study injection and data poisoning.** Without per-role write restrictions or integrity checks, an attacker who can open a `C-STORE` association can inject fabricated studies, append bogus slices to an existing `StudyInstanceUID`, or overwrite instances depending on how the PACS handles duplicate `SOPInstanceUID`s.
3. **Storage exhaustion.** Pushing large uncompressed series into a PACS or a modality's local buffer is a straightforward availability hit -- and on clinical gear, full disks stop exams.

Keep the pipeline in mind: `Modality -> PACS/VNA -> AI/ML -> viewer`. Each hop re-parses the DICOM object, and almost none of them re-authenticate where it came from. Whatever `C-STORE` lets through the front door becomes "trusted clinical data" for every system downstream.

## What to Actually Lock Down

If you're defending a PACS or threat-modeling a medical device that speaks DIMSE, don't stop at "disable `ANY-SCP`." Audit the C-operations per AE Title:

- **Split AE Titles by role and enforce least privilege.** A reading workstation that only queries and views studies has no business holding `C-STORE` or `C-MOVE` rights. A modality pushing images has no business running wildcard `C-FIND` across the entire archive.
- **Disable `C-GET` unless a real workflow requires it.** Most hospital workflows still use `C-MOVE` to known static peers; leaving `C-GET` enabled just hands any caller an in-band exfiltration channel.
- **Lock down `C-MOVE` destination tables.** Only register static, verified `AET -> IP:port` mappings, and don't leave retired or DHCP-assigned workstations sitting in the routing table.
- **Trim accepted Storage SOP Classes and Transfer Syntaxes.** If a box only handles CT and MR, stop accepting `Encapsulated PDF Storage` and six compressed codecs it never uses.

Between [101]({% post_url 2026-04-09-nmap-dicom %}) (the `A-ASSOCIATE` handshake), [102]({% post_url 2026-04-16-dicom-file-format-security %}) (the file format), and 103 (the C-operations), you now have the full classic DICOM attack surface mapped from TCP connect down to the pixel parser.
