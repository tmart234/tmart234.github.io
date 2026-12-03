---
layout: post
title: Threat Modeling Generation Taxonomy
description: "All threat modeling methods abstract reality; what differs is the entry point. A taxonomy of how generation methods produce threats."
tags: [threat-modeling]
mermaid: true
last_modified_at: 2026-12-02
---

All threat modeling methods abstract reality; what differs is where you start.

*"All models are wrong, but some are useful."* -- George E. P. Box

In threat modeling, the output isn't a list of confirmed bugs -- it's a set of hypothesized attack scenarios pointing at potential weaknesses that haven't been validated against the actual implementation yet. And when people talk about "X-centric" threat modeling, they're really naming the **input** they enumerate and invert to generate those threats.

A lot of the literature splits that into four high-level buckets:

![Threat modelling approach]({{ site.baseurl }}/public/threat-model-centric.JPG)
*Conventional four-bucket view from [Tatam et al. (2021), Figure 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7814160/).*

That works at 30,000 feet, but in practice it blurs structural flows with temporal workflows, leaves out user stories, and doesn't separate *generating* threats from *validating* or *enriching* them. Here's how I break down the generation pipeline across Adam Shostack's first two questions (**Q1: What are we working on?** and **Q2: What can go wrong?**):

## The Taxonomy

{% raw %}
<div class="mermaid">
graph LR
    subgraph Q1Q2["Q1+Q2: Scope, Enumerate, Invert"]
        direction TB

        subgraph inputs["Generative Inputs (enumerate → invert → threats)"]
            direction TB
            A["Asset-Centric<br>---<br>Crown jewels, services,<br>hardware, credentials,<br>dependencies, infrastructure"]

            subgraph systemmodeling["System Modeling (related but distinct)"]
                direction TB
                F["Flow-Centric<br>---<br>Data enumeration, DFDs,<br>trust boundaries,<br>data/control flows<br>(Structural - Spatial)"]
                P["Process-Centric<br>---<br>Operational workflows,<br>state transitions, CI/CD,<br>boot chains, provisioning<br>(Temporal - Sequential)"]
            end

            U["User-Needs-Centric<br>---<br>Feature to abuse inversion<br>User story threats<br>Feature-complete coverage"]
            ATK["Attacker-Centric<br>---<br>Threat actor profiles<br>Attack trees, Persona non Grata<br>(Domain-dependent)"]
        end

        subgraph generation["Threat Generation (the inversion)"]
            direction TB
            A_Q{{"What compromises<br>this asset's C/I/A?"}}
            F_Q{{"What crosses each<br>trust boundary?"}}
            P_Q{{"What breaks between<br>steps or workflows?"}}
            U_Q{{"How can this feature<br>be abused?"}}
            ATK_Q{{"What would THIS<br>adversary do to<br>our system?"}}
        end

        A --> A_Q
        F --> F_Q
        P --> P_Q
        U --> U_Q
        ATK --> ATK_Q

        A_Q --> T
        F_Q --> T
        P_Q --> T
        U_Q --> T
        ATK_Q --> T

        T["Raw Threats +<br>Documented Assumptions"]

        subgraph validation["Code-Centric Validation Layer"]
            direction TB
            C["Code Review<br>(Assumption Extraction)<br>---<br>What does the code believe?<br>Implicit trust relationships<br>Undocumented design beliefs"]
            DELTA["Assumption Deltas<br>---<br>Gaps between code reality<br>and model assumptions"]
        end

        T --> C
        C --> DELTA
        DELTA --> T2
        T2["Reconciled Threat<br>Inventory"]
    end

    subgraph enrichment["Downstream Enrichment (not generation)"]
        direction TB
        E["Threat Enrichment<br>---<br>CAPEC, CWE, ATT&amp;CK,<br>CVSS, STRIDE tags"]
    end

    T2 --> E

</div>
{% endraw %}

## A Note on STRIDE and the Four Questions

STRIDE trips teams up because it wears two hats: you can use it to **generate** threats (walking a DFD and asking what can be spoofed or tampered with) or to **enrich** threats you already found (tagging them into six buckets for reporting). Know which one you're doing -- calling a tagging pass "threat generation" is how teams end up sorting ten obvious threats instead of finding the eleventh.

As Shostack himself explained, the [four questions are not a specific methodology, but a foundation for a practical approach to threat modeling](https://threatmodel.buzzsprout.com/2152378/episodes/12826352-the-four-question-framework-with-adam-shostack). The five input-centric methods below are different ways to answer Q1 (*"what are we working on?"*) and Q2 (*"what can go wrong?"*).

## Asset-Centric

**To Start:** Enumerate crown jewel assets and work backwards to threats per STRIDE.

**Pros:** FAIR-style thinking (impact/loss-first). Impact-anchored, and once you map those assets onto DFD elements (processes, data stores), it translates cleanly to STRIDE-per-element.

**Cons:** Threat coverage is bounded by asset inventory. People and organizations are notoriously bad at asset inventory.

## Flow-Centric (Spatial)

**To Start:** Enumerate data, ask "how does the data move?", draw the connecting DFD elements and trust boundaries, then walk each boundary with STRIDE.

**Pros:** Maps cleanly to STRIDE-per-interaction and gives wide structural coverage across interfaces.

**Cons:** Flattens time into a single static snapshot, so it misses emergent or sequence-dependent failures.

## Process-Centric (Temporal)

**To Start:** Walk operational workflows step by step (boot chains, provisioning, CI/CD, clinical or maintenance workflows) and ask what breaks *between* states.

**Pros:** Catches temporal and ordering bugs that a static DFD hides -- think TOCTOU gaps, skipped verification steps, or state transitions that only fail when two steps happen out of order.

**Cons:** Only as good as your process documentation or the person in the room who actually knows how the workflow runs. Undocumented side processes get missed.

## User-Needs-Centric

**To Start:** Take a user story or need, apply an inversion lens, and generate threats from the abuse of that intended functionality.

**Pros:** Highly specific threat language. Feature-complete (harder to miss a feature) and exposes attack surface from features.

**Cons:** Needs asset context added -- when inverting a user story into an abuse case, you sometimes lack the right asset name or need more context on what's actually affected.

## Attacker-Centric

Attack trees are goal/adversary-centric: they answer *how* an attacker would actually realize a threat, not so much *what* threats exist. This approach works best when paired with high-priority threats (I've written more about [why starting from attackers usually backfires]({% post_url 2026-04-05-pasta-attack-trees-and-infrastructure %}) for most teams).

**To Start:** Characterize your attacker's capabilities (e.g. APT28). From there, enumerate possible threats/attacks from their tactics, techniques, and procedures (TTPs).

**Pros:** Maps cleanly to real adversary kill chains and layered detection engineering.

**Cons:** Need enemies known, prioritized, and their capabilities assessed (e.g. TTPs).

## Code-Centric (Validation Layer Only)

*Note: This is a validation layer only, not a generative method. It isn't model-based -- it's implementation-based ground truth. It doesn't replace the methods above; it validates or breaks your model-based assumptions and threat inventory.*

**To Start:** Run code reviews (including LLMs) to extract **assumptions**, not as a vulnerability hunt. Ask what the code silently trusts -- e.g., the DFD assumed the API gateway enforces auth, while the handler trusts an internal header without verifying origin. That gap is an assumption delta.

**Pros:** The only approach grounded in what actually exists. Maps best to CWEs. Can reveal things nobody documented (assets, processes, abuse cases).

**Cons:** Bottom-up -- produces findings, not a coherent threat narrative. Needs a model-layer lens for full context.

## What Isn't a Generation Method

Once you split threat modeling into **inputs → generation → validation → enrichment**, two debates that waste a lot of time collapse on their own.

**Threat enrichment (downstream, not generation).** CAPEC (how an attack is executed), CWE (underlying design or code weaknesses), CVSS (severity scoring), and STRIDE-as-tags are *enrichment* layers -- they add structure, mapping, and traceability to threats you already generated. ATT&CK can pull double duty (feeding an attacker-centric pass upfront, or mapping detections downstream), but slapping a CWE or ATT&CK ID onto a spreadsheet row isn't threat generation.

**Supply chain and deployment (missing inputs, not a new method).** These don't need their own category; they're just inputs to the methods above that teams forget to enumerate. An Artifactory server is an asset -- model it asset-centric. A CI/CD pipeline is a workflow -- model it process-centric. The gap isn't methodological -- it's an inventory problem.

The next time someone pitches a new "X-centric" method or framework, run it through one filter: is it a new **generative input**, a **validation check**, **downstream enrichment**, or just an asset or process you forgot to put on the whiteboard? Most of the time, it's one of the last two.

