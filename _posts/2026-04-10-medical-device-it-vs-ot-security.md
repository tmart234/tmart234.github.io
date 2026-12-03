---
layout: post
title: "Medical Device Security: The IT vs OT Security Debate"
description: "Medical device security doesn't fit cleanly into IT or OT. Where each analogy works, where a CISSP mindset breaks, and a quick litmus test for real device risk."
tags: [medical-devices, ot-security]
last_modified_at: 2026-12-02
---

Engineers coming into medical device security almost always bring the wrong playbook. Enterprise IT folks show up with CIA-triad reflexes, CVE queues, and fail-closed controls. OT folks show up looking for a Purdue Model and a plant DMZ. Both get half of it right and miss the part that actually puts patients at risk.

Medical device product security doesn't fit cleanly into either bucket. If you force a call, it leans OT in how you prioritize risk while running on IT plumbing.

![IT vs OT](https://www.jeffwinterinsights.com/s/IT-Vs-OT.jpg)

## The IT vs OT Baseline

IT security is confidentiality-first, data-centric, patch-friendly, and built around short hardware lifecycles. OT security flips the priorities: safety and availability come first, processes are sacred, change is risky, and assets live for decades.

## When the CISSP Mindset Breaks

The easiest way to feel the difference is watching a textbook CISSP mindset hit a clinical device. Nothing about these instincts is wrong in an enterprise office; they just collide with physical reality when a human body is in the loop.

Take authentication. On a corporate laptop, a 5-minute idle timeout and mandatory MFA re-prompt are good hygiene. Put that same fail-closed control on an infusion pump or surgical workstation, and you get one of two outcomes: you delay care in an emergency, or clinicians tape a shared password to the monitor to survive their shift. Security controls have to fit the clinical workflow (badge tap, role tiers, or audited break-glass access), because locking a clinician out at the wrong moment trades a theoretical cyber risk for a real safety hazard.

Same thing with patching. Enterprise IT treats automated monthly reboots as table stakes. When IT folks see a 10-year-old OS on a hospital scanner, they either demand auto-patching or shrug because "FDA won't let you patch." That's mostly a myth: FDA's 2016 Postmarket Guidance explicitly says routine security patches generally don't require a new 510(k). The real drag is V&V regression testing on safety-critical code, off-the-shelf components hitting EOL a decade before the hardware does, and finding downtime on a machine booked all day.

## Software-Centric vs Systems-Centric

IT security is software-centric: the unit of analysis is code, dependencies, CVEs, and configs. OT security is systems-centric: the unit of analysis is the asset as a whole, meaning firmware, hardware, sensors, actuators, RF, the physical process, and the humans in the loop.

Med devices demand the systems-centric lens. Analog sensor spoofing, RF jamming of telemetry, physical tamper of a pump mechanism, and clinician workflow assumptions are all in scope. A software-centric program can ship a device with a clean SBOM and zero open CVEs that's still trivially exploitable at the hardware, RF, or workflow layer.

## Why Med Devices Lean OT

Safety is the prime directive. Patient harm is physical, not just a data breach -- the same mental model as process safety in industrial environments. Availability and integrity come before confidentiality (though don't ignore confidentiality: HIPAA still bites hard, and a leaked service credential or private key is often how an attacker pivots into integrity).

Real-time operation constrains everything. Surgical imaging, infusion pumps, implantables: you can't patch and reboot during a procedure. Blocking data flow during surgery can harm or kill a patient.

Long lifecycles and difficult patching are the norm. 10 to 20+ year asset lives, embedded firmware, field-deployed devices you can't easily update, and EOL operating systems are classic OT problems. And critically, these devices actuate on the human body -- functionally closer to a PLC driving an industrial process than a web app moving JSON, even though actual ICS hardware is mostly absent.

The regulatory lineage comes straight from OT product security too. `IEC 81001-5-1` (the health software security lifecycle standard FDA points to for its Secure Product Development Framework) is literally adapted from `IEC 62443-4-1` merged with `IEC 62304`. Regulators didn't bolt enterprise IT compliance onto medical devices; they took OT secure-product engineering and wrapped it around patient safety.

## Where Med Device OT Diverges From Industrial OT

Despite the OT lean, medical devices are a different animal from industrial control systems.

There's minimal ICS footprint. No SCADA, no historian, no DCS. You'll find occasional real-time controllers or small PLCs in heavy capital equipment like surgical robots or imaging gantries, but it's the exception.

The Purdue Model doesn't apply in practice, even if the conceptual layers loosely translate (embedded subsystems, clinical software, workstations/mobile apps, and enterprise EHR/PACS). The physical network isolation Purdue assumes just isn't how hospitals are wired.

IT/OT convergence happens at the device itself, not at a DMZ. In ICS, convergence happens at the boundary between corporate and plant networks. In med devices, a CT scanner or infusion pump sits directly on the hospital IT network speaking DICOM, HL7, or TLS on one side while driving sensors, radios, or actuators on the other.

{% include it_ot_convergence.html %}

The "process" is a human body -- non-deterministic, mobile, and regulated by FDA/MDR (plus HIPAA on the hospital side), not NERC CIP. Physical security diverges from industrial OT too. ORs and cath labs are somewhat controlled, sure, but infusion pumps roll down crowded hallways, monitors ride in ambulances, and pacemakers and home pumps walk straight into living rooms and coffee shops.

Threat actor economics look different as well: a nation-state targeting a power grid, ransomware freezing a hospital, and fleet-scale **multi-patient harm** through a compromised PACS or cloud backend are very different risk profiles.

And regulation is product-centric, not facility-centric. Most people know `IEC 62443` for its plant-side parts (`62443-2-x` and `62443-3-x`, built for zones and asset owners). FDA regulates the manufacturer, not the hospital -- putting secure-by-design, SBOMs, and `MDS2` documentation on the product team, even though real-world deployment is still a shared responsibility with the hospital. That split is why manufacturers can't treat ["put it on a secure hospital network"]({% post_url 2026-04-06-beyond-threat-model-templates %}) as a real product fix.

## The IT Overlap

Med devices still carry heavy IT DNA. Networking is pure IT (TCP/IP, TLS, PKI, DNS), clinical protocols like [DICOM]({% post_url 2026-04-09-nmap-dicom %}), HL7, and FHIR live at the application layer rather than Modbus or OPC-UA, and vulnerability management borrows IT tooling (CVEs, SBOMs, coordinated disclosure). Cloud backends, OTA updates, and identity management are IT disciplines through and through -- even if one layer down inside the device you're back in BLE, FCC MedRadio (401–406 MHz), CAN bus, or UART.

It also helps to stop treating "medical devices" as one single point on the map. They sit on a spectrum:

{% include med_device_spectrum.html %}

## Why This Matters

If you assume IT (or bring a pure CISSP playbook), you'll over-index on confidentiality, automated patching, and CVE counts while under-indexing on availability, safety impact, and hardware/workflow risk. If you assume industrial OT, you'll reach for Purdue Models and plant-DMZ controls that don't fit your product.

Medical device security is its own discipline: OT priorities running on IT infrastructure, wrapped in device-centric safety regulation (FDA Section 524B, `ANSI/AAMI SW96` building on `AAMI TIR57`, and `IEC 81001-5-1`).

Next time you're scoping a threat model or reviewing a control, run it through three quick questions:

1. **Where does this device sit on the spectrum?** Does it actuate on or monitor a patient in real time, or is it mostly clinical IT/SaMD? Match your controls to the device instead of forcing one playbook on everything.
2. **Which layer actually owns the failure?** If the threat lives in RF, hardware, sensor integrity, or clinical workflow, a clean SBOM and TLS won't fix it -- and neither will punting it to the hospital VLAN.
3. **What happens if this control fails during a clinical emergency?** If it fails closed and blocks care, or adds enough friction that clinicians bypass it on day one, you haven't reduced risk -- you've just moved it onto the patient.
