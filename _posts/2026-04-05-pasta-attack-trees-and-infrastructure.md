---
layout: post
title: "PASTA, Scoring Timing, and the Threat Modeling Infrastructure Nobody Built"
description: "Design-time threat scoring (CVSS vs CWSS vs SSVC), where medical device threat models start, what's worth taking from PASTA, and the threat modeling infrastructure nobody has built yet."
tags: [medical-devices, threat-modeling, risk, cvss]
last_modified_at: 2026-12-03
---

Most medical device security teams know how to start a threat model: draw a DFD, walk STRIDE across the trust boundaries, drop the rows into a spreadsheet or Polarion, and package it for design review. Then the harder questions show up -- and standard playbooks mostly shrug. How do you decide what gets fixed before a single CVE exists? What's worth stealing from heavyweight frameworks like PASTA without drowning a three-person team? And how do you know when the model is actually ready for premarket submission?

## Why Are We Scoring Design-Time Threats Like Post-Discovery Bugs?

A 7.5 CVSS on a surgical imaging system during a procedure is not the same as a 7.5 on a back-office analytics dashboard. The score is identical. The decision should not be.

In medical device threat modeling, the problem isn't just missing clinical context -- it's timing. CVSS assumes a vulnerability has already been discovered and verified. It's reactive by design: you hand it a CVE and it hands you a number. If you're doing threat modeling during design -- which, under FDA premarket cybersecurity guidance or IEC 62443, you damn well should be -- you don't have CVEs yet. You have CWEs. You have architectural assumptions that might be wrong.

At design time, you don't actually need a 0-to-10 score. You need a fix or no-fix call -- which sounds much simpler than it is. Making that call without a verified exploit forces you to weigh architectural assumptions, clinical workflow, and patient safety impact before code even ships.

MITRE's CWSS tried to operate earlier, scoring *weakness types* at design time before they manifest as specific vulnerabilities. Good idea on paper, rough in practice: CWSS has sat at v1.0.1 since 2014, almost no tooling speaks it, and it still hands you another composite number to argue over instead of a decision.

That's why SSVC -- Stakeholder-Specific Vulnerability Categorization, developed by Carnegie Mellon SEI and adopted by CISA -- points in a better direction. SSVC doesn't give you a number. It walks a decision tree to an action: `Track`, `Track*`, `Attend`, or `Act`. Strictly speaking, SSVC is still built for post-discovery vulnerability triage, since its inputs ask about active exploitation and automation -- you can't drop it unchanged into a design-phase threat model. But the lesson transfers directly: the real opportunity isn't calculating scores faster, it's automating the decision tree around your device's clinical context so design-time threats drive a real fix or no-fix outcome.

## Where You Start Determines Where You End Up

Not all threat modeling starting points are equal. Threats don't look the same across fintech, OT, and hospitals -- and your entry point into the process shapes what you find. (I broke down the full set of generation lenses in [Threat Modeling Generation Taxonomy]({% post_url 2026-04-08-threat-modeling-taxonomy %}), but here's the short version of what works and what backfires.)

### Start from what you're building (do this)

DFDs, system decomposition, trust boundaries. You know your own system better than you know anything else. This is STRIDE's natural home. Decompose the thing, ask what can go wrong at each boundary, and you'll find real problems. It's not glamorous, but it works. And it works repeatably, which is half the battle.

### Start from assets (tempting, often a trap)

Asset-centric modeling can be attractive -- "we have PHI, therefore threats." But it tends to pull you away from the actual goal of threat modeling and into what is essentially a risk assessment wearing a threat model's clothes. You end up cataloging value instead of finding flaws. I've [written about this before]({% post_url 2026-04-06-beyond-threat-model-templates %}) -- templates that are purely asset-centric will never capture business context, and without business context, your threats won't speak to business risk. Assets are context, not the starting line.

### Start from attackers (don't do this)

We are not James Bond. We know less about our adversaries than we know about the systems sitting on our desks. Attacker-centric modeling requires threat intelligence most teams don't have, and it biases you toward Hollywood scenarios -- nation-state actors and zero-days -- while the actual breach comes from a misconfigured service account. Starting from the attacker is starting from ignorance and calling it strategy.

### Be specific about threats, vague about actors

Here's a nuance that doesn't get enough airtime: be precise about *what* the threat is, and deliberately vague about *who* performs it. "An unauthenticated network actor replays a DICOM C-STORE" is useful. "A nation-state adversary targets our surgical imaging platform" is theater. Threat actor attribution and motive speculation waste time and, worse, they narrow your threat coverage. If you model only for the sophisticated attacker, you miss the script kiddie who walks through your open door.

## PASTA: What's Worth Keeping Without Seven Stages?

PASTA (Process for Attack Simulation and Threat Analysis) feels like it was created by and for a CISO. It tries to be everything -- asset-centric, business-centric, risk-centric, threat-centric, attacker-centric -- and in trying to be everything, it becomes the kitchen sink. It is not optimized. It's easy to get lost in the sauce because the framework conflates multiple activities that each deserve their own focus.

PASTA runs across seven stages:

1. Define objectives (asset and business impact analysis)
2. Define technical scope (components)
3. Application decomposition (DFD model)
4. Threat analysis
5. Vulnerability and weakness analysis
6. Attack modeling and simulation
7. Risk and impact analysis

Seven stages. And most teams stall somewhere between Stage 4 and 5 because they lack the threat library and vulnerability mapping infrastructure to actually execute. The framework assumes a level of organizational maturity and bandwidth that most product security teams simply don't have. It's not that the ideas are wrong -- they're not. It's that the framework isn't designed for the team of three trying to ship a threat model before the next design review.

### What's actually worth taking

In medical device security, teams do **threat modeling**, not standalone attack trees -- and FDA premarket guidance doesn't ask you to build attack trees either. What FDA *does* expect is traceability between your threat model, security risk assessment, controls, and verification testing.

Buried under PASTA's process weight is a traceable chain that fits directly inside a medical device threat model and maps cleanly to tools like Polarion:

**Clinical Use Case --> Threat --> Weakness (CWE) --> Attack Pattern (CAPEC) --> Mitigation / Test**

Building that chain -- maintaining a threat library, mapping the weaknesses that realize those threats, and connecting attack patterns to determine what's actually viable and testable -- is the intellectual core worth stealing from PASTA. And it's the part most teams skip because the tooling doesn't exist.

One trap when you start building this chain: treating CAPEC as your threat library. It's tempting because MITRE already publishes CAPEC, so why not import it? Because CAPEC entries describe *how* an attack is executed, not *what can go wrong* in your device. A threat library describes what fails at a trust boundary. Attack patterns describe how someone makes it fail. Conflating the two makes your threat model simultaneously too specific (tied to particular exploit techniques) and too vague (missing the broader threat context).

## The Threat Modeling Infrastructure Nobody Built

Most teams don't skip traceability because they think it's useless. They skip it because the glue tooling barely exists, leaving everyone to stitch together diagrams, spreadsheets, Microsoft TMT, and Polarion by hand. Four pieces of threat modeling infrastructure keep nagging at me:

### CWE <-> CAPEC Mapping

MITRE publishes these relationships, but they're buried in XML that nobody wants to parse over their morning coffee. A clean, queryable database -- even SQLite -- that maps CWE weaknesses to their realizing CAPEC attack patterns and back would directly bridge the gap between a threat library and testable attack scenarios.

The pipeline: **CAPEC property --> threat logic --> threat model element.** If you have a threat library with threat logic linked to CWE and CAPEC, you can programmatically derive threat model elements from that logic. And if you look up each element in a database rather than a flat file, you can include diagrams, code examples, and verification metadata that make the output actually useful rather than just technically correct.

Of the ideas here, this one nags at me the most because the others kind of depend on it.

### Version-Controlled Threat Models and Libraries in Git

Keeping threat libraries and structured threat models in version control makes sense for collaboration, design-change diffs, and peer review. One caveat: markdown tables and nested docs get unwieldy fast once a device has multiple subsystems and interfaces. A structured format -- YAML or JSON -- that *renders* to diagrams, review tables, and submission artifacts would age much better. The source of truth should be machine-readable; the pretty picture should be generated.

### Threat Library --> TMT Template File (`.tb7`)

Microsoft's Threat Modeling Tool stores stencils, element properties, and threat generation rules in `.tb7` XML template files (separate from the `.tm7` model files engineers draw in). Programmatically generating `.tb7` template entries from a CWE/CAPEC-backed threat library would let you push curated, medical-device-specific threats directly into TMT. Essentially: build a medical device threat template traceable to CWE and CAPEC, and distribute it as a `.tb7` file that any team can import. This bridges the gap between a research database and a tool practitioners already have on their machines.

### Adding Clinical and Business Context

This is the hardest and most important problem. My suggestion: model clinical and business context as a thin metadata layer on top of your threat model entries. Clinical impact severity, patient safety relevance, regulatory applicability (FDA device class, IEC 62443 security level). Don't try to jam full business and clinical logic into the technical threat description itself -- tag the threat entries so stakeholders can filter by what matters to them. The threat stays technical. The tags make it legible to everyone else.

## "Did We Do a Good Enough Job?"

Adam Shostack's Four Question Framework -- the same backbone the FDA-funded MITRE/MDIC *Playbook for Threat Modeling Medical Devices* uses -- ends with the hardest question: *Did we do a good enough job?*

The quick heuristic is whether the other three questions still leave open work: *what are we working on?*, *what can go wrong?*, and *what are we going to do about it?* If you still have unexamined components, unidentified threats, or unaddressed findings, you're not done.

For an FDA premarket submission, that bar gets concrete fast: **all aspects of the system have to be deconstructed and analyzed.** Every subsystem, external interface, data flow, trust boundary, and intended use case needs to be accounted for -- not just the main application or the parts the team already understands well. If a wireless interface, service port, or third-party cloud link is sitting off to the side as a black box, the threat model isn't ready for submission.

### The Stakeholder Problem

Completeness alone still isn't enough if nobody outside security can use the output. As the [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/) puts it:

*"The outcomes of threat modeling are meaningful when they are of value to stakeholders."*

Sometimes a short sentence says a lot. Two takeaways:

First, tailoring threats to match business risk, product domain, and the actual deployment environment provides some of the best value you can deliver. A generic threat model template will never get you there. You need tailored outputs -- templates are the floor, not the ceiling.

Second, do you actually have all your stakeholders identified and participating? For medical devices, your stakeholders span engineering, clinical, regulatory, quality, and often the hospital IT and security teams who will deploy and maintain the thing. Threat modeling outputs need to speak to all of them: engineering needs concrete design fixes and tests, clinical and regulatory teams need clear traceability to patient safety and controls, and hospital IT needs honest documentation of what the device enforces versus what the hospital network has to carry. Pure engineering frameworks like STRIDE alone don't speak business. Pure business frameworks like PASTA alone overwhelm engineers. Neither is sufficient without adaptation, and adaptation requires knowing who's in the room and what they need from you.

## Maturity Models: BSIMM and OWASP SAMM

BSIMM (Building Security In Maturity Model) and OWASP SAMM (formerly OpenSAMM) are maturity models, not threat modeling methodologies. Don't confuse the two. They answer "how mature is our overall secure software development lifecycle?" Both track repeatable architecture analysis and threat modeling practices across an organization, which means you can show where something like a CWE/CAPEC threat library or version-controlled threat modeling workflow moves the needle on a recognized maturity framework. Useful when you're trying to get budget. Leadership doesn't fund threat libraries. They fund maturity improvements. Learn to speak their language.

