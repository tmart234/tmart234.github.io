---
layout: post
title: "Medical Device Security: The IT vs OT Security Debate"
description: "Medical device security doesn't fit cleanly into IT or OT. Where each analogy works, where a textbook CISSP mindset breaks, and a quick litmus test for real device risk."
tags: [medical-devices, ot-security]
mermaid: true
last_modified_at: 2026-12-02
---

Engineers coming into medical device security almost always import the wrong playbook. Enterprise IT and CISSP-trained folks show up with CIA-triad reflexes, CVE queues, and fail-closed controls. Industrial OT folks show up looking for a Purdue Model and a plant DMZ. Both get half of it right and miss the parts that actually put patients at risk.

Medical device product security doesn't fit cleanly into either bucket. If you force a call, it leans OT in how you prioritize risk while running on IT plumbing. Knowing where each analogy works -- and more importantly, where it breaks -- changes how you scope threat models, design mitigations, and work with clinical teams.

## The IT vs OT Baseline

Enterprise IT security is confidentiality-first, data-centric, patch-friendly, and built around short hardware lifecycles. Industrial OT security flips those priorities: safety and availability come first, physical processes are sacred, change is risky, and assets run for decades.

Medical devices inherit the tension between both worlds:

| Dimension | Enterprise IT | Industrial OT / ICS | Medical Devices (Product Sec) |
|---|---|---|---|
| **Priority order** | Confidentiality, Integrity, Availability | Safety, Availability, Integrity, Confidentiality | **Patient Safety, Availability & Integrity, Confidentiality** (with real HIPAA/PHI stakes) |
| **Unit of analysis** | Code, dependencies, CVEs, configs | Physical plant, PLC/SCADA loops, zones & conduits | **Full system:** firmware, hardware, sensors/actuators, RF, clinical workflow |
| **Default fail-safe** | Fail closed (lock account, drop session, reboot) | Safe physical state / mechanical interlocks | **Degrade gracefully / break-glass** (blocking care is a safety hazard) |
| **IT/OT convergence** | N/A | Plant DMZ (Purdue L3.5) | **Inside the device itself** (host OS + clinical IT stack talking to embedded RTOS/actuators) |
| **Physical perimeter** | Office, datacenter, managed endpoint | Fenced site, locked control cabinets | **Porous or mobile** (ORs, ER hallways, ambulances, patient homes, inside a patient) |
| **Lifespan & patching** | 3–5 yrs; automated Patch Tuesday | 15–30 yrs; planned plant outages | **10–20+ yrs;** V&V regression cost + clinical downtime windows |
| **Core protocols** | HTTP(S), TLS, DNS, OIDC/LDAP | Modbus, DNP3, OPC-UA, PROFINET | **Hybrid:** TCP/IP, DICOM, HL7, FHIR, TLS *plus* BLE, MedRadio (401–406 MHz), CAN/UART |
| **Primary regulatory owner** | Organization / sector rules (SOC 2, PCI, HIPAA) | Facility / asset owner (NERC CIP, IEC 62443-2/3) | **Manufacturer (MDM)** for product (FDA 524B, SW96, IEC 81001-5-1) + **Hospital (HDO)** for deployment |

## When the CISSP Mindset Breaks

The fastest way to see why IT reflexes fail here is to watch a textbook CISSP mindset hit a clinical device. None of these instincts are wrong in an enterprise office; they just collide with physical reality when a human body is in the loop.

**Fail-closed authentication meets a clinical emergency.** On a corporate laptop, an aggressive idle timeout and mandatory MFA re-prompt are good hygiene. If the user gets locked out for two minutes, they're annoyed and life goes on. Put that same fail-closed control on an infusion pump or an anesthesia workstation in an OR, and you create one of two outcomes: you delay care during a crisis, or clinicians immediately tape a shared password to the bezel so they can do their jobs. Security controls on medical devices have to match the clinical workflow -- role-tiered access, badge tap, or audited break-glass paths -- because locking a clinician out at the wrong moment trades a theoretical cyber risk for a guaranteed safety hazard.

**Patch Tuesday meets the "FDA won't let us patch" myth.** Enterprise IT treats automated monthly patching and forced reboots as table stakes. When IT security folks see a 10-year-old OS build on a hospital imaging modality, the instinct is either to demand auto-patching or to shrug because "FDA won't let you patch." Both miss what's actually happening. FDA's 2016 Postmarket Cybersecurity Guidance explicitly states that routine cybersecurity patches generally do *not* require a new 510(k) or premarket review. The real bottleneck isn't regulatory prohibition: it's verification and validation (V&V) regression testing on safety-critical code, off-the-shelf components whose vendor support expires a decade before the device does, and scheduling clinical downtime on a machine booked solid from 6 a.m. to 8 p.m.

**Where confidentiality actually flips.** Availability and integrity lead, but don't treat confidentiality as irrelevant. That's where the simple "CIA flips to AIC" slogan breaks down. In a hospital, a PHI breach carries massive HIPAA liability and operational fallout. More importantly on the device itself, confidentiality is often the stepping stone to integrity: leak a hardcoded service credential, a private TLS key, or an undocumented debug interface, and an attacker crosses straight from reading data to altering therapy.

## Software-Centric vs Systems-Centric

IT security is software-centric. The unit of analysis is code, dependencies, CVEs, and cloud or OS configs. OT security is systems-centric. The unit of analysis is the asset as a whole: firmware, hardware, sensors, actuators, RF, the physical process, and the humans operating it.

Medical devices demand the systems-centric lens. Analog sensor spoofing, RF jamming of telemetry, physical tamper of a pump mechanism, exposed JTAG/UART debug headers, and clinician workflow assumptions are all in scope. A software-centric program can ship a device with a clean SBOM and zero open CVEs that is still trivially exploitable at the hardware, radio, or workflow layer. Scanners check code; they don't catch an unauthenticated radio link or a UI design that encourages workarounds.

## Why Med Devices Lean OT

**Safety is the prime directive.** Patient harm is physical, not just a data breach -- the same mental model as process safety in industrial environments. When a trade-off appears between locking something down and keeping therapy running safely, safety wins.

**Real-time operation constrains everything.** Surgical imaging, infusion pumps, ventilators, implantables: you can't patch and reboot during a procedure. Dropping or delaying data flow mid-surgery can harm or kill a patient.

**Long lifecycles and hard updates are the norm.** Assets stay in clinical use for 10 to 20+ years. Embedded firmware, field-deployed devices without reliable connectivity, and EOL operating systems outliving vendor support are classic OT problems.

**They actuate on a physical system.** Even though actual ICS hardware is mostly absent, medical devices sense and actuate directly on the human body -- functionally closer to a PLC driving a physical process than a web app moving JSON.

**The regulatory lineage literally comes from OT product security.** `IEC 81001-5-1` (the health software security lifecycle standard FDA points to for its Secure Product Development Framework, or SPDF) is adapted directly from `IEC 62443-4-1` (industrial product secure development) merged with `IEC 62304`. Regulators didn't bolt enterprise IT compliance onto medical devices; they took OT secure-product engineering and wrapped it around patient safety.

## Where Med Device OT Diverges From Industrial OT

Despite that OT lean, medical devices are a different animal from industrial control systems. Reaching straight for an ICS playbook breaks down fast.

**Minimal ICS footprint.** There's no SCADA (supervisory control and data acquisition), no plant historian, and no DCS (distributed control system). You'll find occasional real-time controllers or small PLCs inside heavy capital equipment like surgical robots or imaging gantries, but it's the exception.

**The Purdue Model doesn't map in practice.** You can squint and force conceptual layers onto healthcare -- embedded subsystems, clinical control software, workstations/mobile apps, and enterprise EHR/PACS -- but the physical network isolation assumed by Purdue isn't how hospitals are wired.

**IT/OT convergence happens at the device itself, not at a plant DMZ.** In ICS, convergence happens at the boundary between corporate IT and plant networks (Purdue Level 3.5). In medical devices, IT and OT collide inside the product: a CT scanner or networked pump sits directly on the hospital IT network speaking TCP/IP, DICOM, or TLS on one interface while driving sensors, radios, or actuators on the other.

```mermaid
flowchart TD
  subgraph ICS["Industrial OT: Convergence at the Plant DMZ"]
    direction LR
    IT1["Enterprise IT"] --> DMZ["Plant DMZ<br/>(Purdue L3.5)"] --> L23["SCADA / Historian<br/>(L2-L3)"] --> PLC["PLC / Field Bus<br/>(L0-L1)"]
  end

  subgraph MED["Medical Device: Convergence AT the Device"]
    direction LR
    HOSP["Hospital IT Network<br/>(EHR / PACS / Cloud / Vendor VPN)"] <-->|"TCP/IP, DICOM,<br/>HL7, FHIR, TLS"| DEV["Medical Device<br/>(Host OS + Embedded RTOS)"]
    CLIN["Clinician UI /<br/>Local USB & Service Port"] <--> DEV
    DEV <-->|"Sensors, Actuators,<br/>BLE / MedRadio RF"| PAT["Human Patient"]
  end
```

**The "process" is a human body, and the physical perimeter walks out the door.** The physical process is non-deterministic, mobile, and regulated under FDA/MDR (plus HIPAA on the hospital side), not NERC CIP or pipeline directives. Even physical security diverges sharply from a fenced substation or locked factory floor. ORs and cath labs are somewhat controlled, sure -- but infusion pumps roll down crowded hallways, monitors ride in ambulances, and home dialysis machines, insulin pumps, and pacemakers walk into living rooms and coffee shops.

**Different threat economics and fleet-scale risk.** A nation-state targeting a regional power grid, a ransomware group locking down a hospital's EHR and PACS, and an attacker targeting a single patient represent completely different incentive models. Medical devices also introduce a distinct middle case that FDA calls out explicitly in its architecture views: **multi-patient harm**, where one IT-layer compromise in a fleet management server, PACS, or cloud backend scales simultaneously across thousands of deployed devices.

**Product-centric regulation meets shared responsibility.** Most engineers associate `IEC 62443` with its facility and system parts (`62443-2-x` and `62443-3-x`), built for asset owners managing plant zones and conduits. While `62443-4-1` and `4-2` do address product suppliers, FDA regulation is *exclusively* device-centric: FDA regulates the medical device manufacturer (MDM), not the hospital (HDO). That puts secure-by-design, SBOMs, vulnerability handling, and `MDS2` (Manufacturer Disclosure Statement for Medical Device Security) documentation squarely on the manufacturer.

In practice, though, security is still a shared responsibility. The MDM owns the product; the HDO owns a flat hospital network full of 15-year-old devices from fifty different vendors that biomed can't put EDR on or scan aggressively without risking a crash. As I wrote in [Beyond Threat Model Templates]({% post_url 2026-04-06-beyond-threat-model-templates %}), that split is exactly why manufacturers can't treat "put it on a secure hospital network" as a real product mitigation.

## The IT Overlap (and the Spectrum Problem)

Even with OT risk priorities, medical devices carry heavy IT DNA. Networking is standard IT: TCP/IP, TLS, PKI, DNS. Clinical interoperability protocols like [DICOM]({% post_url 2026-04-09-nmap-dicom %}), HL7, and FHIR are application-layer protocols, not Modbus or OPC-UA. Vulnerability management borrows IT tooling (CVEs, SBOMs, coordinated disclosure), and cloud backends, OTA updates, remote monitoring, and identity management are IT disciplines through and through. Step one layer down inside or beside the device, though, and you're right back in embedded territory: BLE, FCC MedRadio (401–406 MHz for implants), CAN bus, and UART.

It also helps to stop treating "medical devices" as a single point on the map. They sit on a wide spectrum:

- **IT-dominant:** Cloud-hosted Software as a Medical Device (SaMD), AI triage pipelines, and clinical web portals are mostly modern AppSec and cloud security with an FDA regulatory wrapper.
- **OT/embedded-dominant:** Implantable pacemakers, defibrillators, and closed-loop insulin pumps live almost entirely in real-time embedded, RF, hardware, and battery-constrained safety engineering.
- **The collision zone:** Networked infusion pumps, patient monitors, surgical robots, and CT/MRI modalities sit right in the middle -- full IT networking and OS stacks bolted directly to real-time clinical actuation.

## Why This Matters: A 3-Question Litmus Test

If you import a pure IT or CISSP playbook, you'll over-index on confidentiality, automated patching, and CVE counts while under-indexing on availability, safety impact, clinical workflow, and hardware/RF attack surface. If you import a pure industrial OT playbook, you'll reach for Purdue Models and plant-DMZ controls that don't match how connected medical devices are built or deployed.

Medical device security is its own discipline: OT priorities running on IT infrastructure, wrapped in device-centric safety regulation (FDA Section 524B, `ANSI/AAMI SW96` building on `AAMI TIR57`, and `IEC 81001-5-1`).

Next time you're scoping a threat model or reviewing a control on a medical device, run it through three quick questions:

1. **Where does this device actually sit on the spectrum?** Does it directly actuate on or monitor a patient in real time, or is it clinical IT/SaMD? Weight safety/availability vs. IT controls accordingly instead of applying one playbook to everything.
2. **Which layer owns this failure?** If the threat lives in RF, hardware, sensor integrity, or clinical workflow, a clean SBOM and TLS won't fix it -- and neither will punting it to the hospital VLAN.
3. **What happens if this security control fails during a clinical emergency?** If your control fails closed and blocks care, or adds enough friction that clinicians bypass it on day one, you haven't reduced risk -- you've just moved it onto the patient.
