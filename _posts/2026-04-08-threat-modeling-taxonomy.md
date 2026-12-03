---
layout: post
title: Threat Modeling Generation Taxonomy
description: "All threat modeling methods abstract reality; what differs is the entry point. A taxonomy of how generation methods produce threats."
tags: [threat-modeling]
mermaid: true
last_modified_at: 2026-12-02
---

Teams argue about threat modeling methods like they're competing religions -- asset-centric, DFDs, attack trees, STRIDE, ATT&CK. Half the time they aren't even comparing things at the same stage of the pipeline.

I had to untangle this for real when I started folding my own threat modeling workflow into an AI skill (I'll write up that build in a later post). Fuzzy categories survive fine in a slide deck, but the second you try to systematize threat modeling -- for an engineering team or an LLM -- blurring *how you generate threats* with *how you validate or enrich them* turns the output into generic mush.

The cleanest reset is simple: all threat modeling methods abstract reality; what differs is **what input you enumerate and invert** to generate threats.

*"All models are wrong, but some are useful."* -- George E. P. Box

Keep in mind what a threat model actually outputs: not a list of confirmed bugs, but hypothesized attack scenarios pointing at potential weaknesses that haven't been validated against real code yet. When someone calls a method "X-centric," they're just naming the starting input used to surface those hypotheses.

A lot of the literature splits that into four high-level buckets:

![Threat modelling approach]({{ site.baseurl }}/public/threat-model-centric.JPG)
*Conventional four-bucket view from [Tatam et al. (2021), Figure 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7814160/).*

That works at 30,000 feet, but in practice it blurs structural flows with temporal workflows, leaves out user stories, and mixes threat generation with validation and downstream enrichment. Here's how I split the pipeline across Adam Shostack's first two questions (**Q1: What are we working on?** and **Q2: What can go wrong?**):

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

STRIDE trips teams up because it wears two hats: you can use it to **generate** threats (walking a diagram and asking what can be spoofed or tampered with) or to **enrich** threats you already found (tagging them into six buckets for reporting). Know which one you're doing -- calling a tagging pass "threat generation" is how teams end up sorting ten obvious threats instead of finding the eleventh.

As Shostack himself explained, the [four questions are not a specific methodology, but a foundation for a practical approach to threat modeling](https://threatmodel.buzzsprout.com/2152378/episodes/12826352-the-four-question-framework-with-adam-shostack). The five generative lenses below are different ways to answer Q1 (*"what are we working on?"*) and Q2 (*"what can go wrong?"*).

## Why Five Lenses Exist: A Chain of Blind Spots

The easiest way to see how these methods actually differ is to point each one at the **same system** -- say, a **firmware update pipeline** that builds, signs, hosts, and installs updates onto a field device -- and watch what each lens catches and where it goes blind.

### 1. Asset-Centric: Start With What Hurts Most

The most natural starting intuition is to protect the crown jewels. Enumerate high-value assets (the signing key, the firmware image, flash storage on the device) and work backwards with STRIDE to ask what compromises each asset's confidentiality, integrity, or availability. That's FAIR-style thinking (impact/loss-first): every threat stays anchored to business or safety impact, and once you map those assets onto DFD elements (processes and data stores), it translates cleanly to STRIDE-per-element.

**Where it goes blind:** Your threat coverage is hard-capped by your asset inventory, and organizations are notoriously bad at asset inventory. If nobody remembered to list the staging server or a shared build cache as a "crown jewel," an asset-centric pass walks right past it. Worse, staring at a list of static assets doesn't tell you *how* data actually travels between them.

### 2. Flow-Centric (Spatial): Trace Where Data Crosses Boundaries

So to fix the static-list problem, you map how data moves. Draw the Data Flow Diagram (DFD) -- external entities, processes, data stores, and trust boundaries -- and walk each interaction with STRIDE-per-interaction.

On our firmware pipeline, a DFD immediately flags the wire-level and boundary failures: an unsigned package crossing from the update server, cleartext transport, or an exposed staging endpoint. You get wide structural coverage across interfaces without needing a perfect crown-jewel list upfront.

**Where it goes blind:** A DFD flattens time into a single frozen snapshot. It tells you firmware moves from the server to the device over TLS; it won't show you what happens if the device verifies the signature *before* copying the image into a shared temp directory, or if a power loss mid-flash leaves the bootloader in an unverified recovery state.

### 3. Process-Centric (Temporal): Walk What Happens Between Steps

That's why system modeling needs a second axis. Instead of mapping *structure*, walk the operational workflow step by step -- build, sign, stage, download, verify, flash, reboot (or boot chains, provisioning, CI/CD, and clinical maintenance workflows) -- and ask what breaks **between** states.

Now the temporal bugs show up: TOCTOU gaps between verification and install, skipped signature checks in a maintenance path, or state transitions that only fail when two steps happen out of order.

**Where it goes blind:** You can only walk workflows that someone documented or remembered to bring into the room. Undocumented side processes stay invisible, and walking operational steps tends to keep you thinking like an operator running the happy path rather than someone deliberately abusing normal product features.

### 4. User-Needs-Centric: Invert Intended Functionality

Flip the lens again: take a real user story or feature requirement and invert it into an abuse case. *"Field engineer triggers a firmware rollback during service"* becomes *"what stops that same rollback path from downgrading a device to an older, known-vulnerable image without re-authentication?"*

Because you start from the backlog or feature spec, coverage is naturally feature-complete (it's harder to miss a shipped capability) and the threat language is concrete instead of boilerplate.

**Where it goes blind:** Inverting a user story tells you *how a feature gets abused*, but it often lacks asset context -- you still have to trace back which underlying keys, databases, or shared services actually take the hit.

### 5. Attacker-Centric: Model a Specific Adversary

At some point someone in the room asks: *"Shouldn't we start from how real attackers operate?"* Characterize a specific threat actor (say, APT28), pull their tactics, techniques, and procedures (TTPs), and build attack trees or Persona non Grata scenarios around what *that* adversary would do to your pipeline. Attack trees are goal-driven: they answer *how* an attacker realizes a threat, and mapping real adversary kill chains feeds directly into layered detection engineering.

**Where it goes blind:** Starting from attackers assumes you actually know who your enemies are, have prioritized them, and have solid intel on their capabilities. Most product security teams don't -- which is why starting here usually biases you toward Hollywood nation-state scenarios while missing a misconfigured service account (I've written more about [why starting from attackers usually backfires]({% post_url 2026-04-05-pasta-attack-trees-and-infrastructure %})). Attacker-centric modeling works best *after* you've already identified your high-priority threats, not as your opening move.

### 6. Code-Centric (Validation Layer Only): Diff the Whiteboard Against Reality

Notice the one blind spot all five methods above share: **they model what you *think* you built.** None of them can tell you whether the design on the whiteboard matches the code that actually ships.

*Code-centric analysis is a validation layer, not a generative method.* It isn't model-based -- it's implementation-based ground truth. It doesn't replace the five lenses above; it validates or breaks the assumptions they relied on.

Run code reviews (human or LLM-assisted) here to extract **assumptions**, not as a random vulnerability hunt. Ask what the code silently believes. Maybe the DFD assumed the update service enforces signature verification before staging, while the actual handler trusts an internal header or bypasses checks when a debug flag is set. That gap between model belief and code reality is an **assumption delta**. Code is the only layer grounded in what actually exists, maps cleanly to CWEs, and routinely uncovers undocumented assets, side processes, and abuse paths nobody mentioned in design review.

**Where it goes blind:** It's strictly bottom-up -- it produces local findings, not a coherent system-level threat narrative. Without a model layer above it, you can audit a thousand lines of parser code and still miss that the whole update server doesn't require authentication.

## Quick Reference

| Method | Starting Input | What It Catches Best | Where It Goes Blind |
|---|---|---|---|
| **Asset-Centric** | Crown jewels, keys, data stores, infra | Impact-anchored threats; translates to STRIDE-per-element on DFD nodes | Bounded by asset inventory; misses data movement |
| **Flow-Centric (Spatial)** | Data, DFDs, trust boundaries | Wire/interface flaws; STRIDE-per-interaction across boundaries | Flattens time; misses emergent and sequence bugs |
| **Process-Centric (Temporal)** | Workflows, state transitions, CI/CD, boot chains | TOCTOU, ordering bugs, broken state transitions | Misses undocumented side processes; operator-biased |
| **User-Needs-Centric** | User stories, product features | Feature-complete, concrete abuse cases | Weak on shared backend asset context |
| **Attacker-Centric** | Actor profiles, TTPs, attack trees | Adversary kill chains and layered detection paths | Requires real threat intel; easy to miss mundane flaws |
| **Code-Centric** *(Validation)* | Source code, configs, IaC | Assumption deltas, implicit trust, undocumented reality | Bottom-up findings without a system-level narrative |

## How to Combine Them Without Boiling the Ocean

You don't need to run all five generation lenses on every feature. A practical baseline is **one structural or temporal lens plus one context lens**, backed by code validation:

- **New architecture or interface:** Pair **Flow-Centric + Asset-Centric** (what crosses trust boundaries, anchored to what actually matters).
- **Multi-step operational feature (updates, provisioning, CI/CD):** Pair **Process-Centric + User-Needs-Centric** (what breaks between states, plus how intended features get abused). That's close to the mix I moved to when I stopped relying on [asset-only templates]({% post_url 2026-04-06-beyond-threat-model-templates %}).
- **Always add Code-Centric validation** once code exists, specifically hunting assumption deltas against your model.
- **Save Attacker-Centric** for your highest-priority threats when you have real intelligence on who targets your domain.

## What Isn't a Generation Method

Once you split threat modeling into **inputs → generation → validation → enrichment**, two debates that waste a lot of time collapse on their own.

**Threat enrichment (downstream, not generation).** CAPEC (how an attack is executed), CWE (underlying design or code weaknesses), CVSS (severity scoring), and STRIDE-as-tags are *enrichment* layers -- they add structure, mapping, and traceability to threats you already generated. ATT&CK can pull double duty (feeding an attacker-centric pass upfront, or mapping detections downstream), but slapping a CWE or ATT&CK ID onto a spreadsheet row isn't threat generation.

**Supply chain and deployment (missing inputs, not a new method).** These don't need their own category; they're just inputs to the methods above that teams forget to enumerate. An Artifactory server hosting those firmware images is an asset -- model it asset-centric. The CI/CD pipeline building and signing them is a workflow -- model it process-centric. The gap isn't methodological -- it's an inventory problem.

The next time someone pitches a new "X-centric" method or framework, run it through one filter: is it a new **generative input**, a **validation check**, **downstream enrichment**, or just an asset or process you forgot to put on the whiteboard? Most of the time, it's one of the last two.
