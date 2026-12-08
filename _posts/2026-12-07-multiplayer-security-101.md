---
layout: post
title: "Multiplayer Security 101: Designing Trust Into the Protocol"
description: "Multiplayer games have a two-sided trust problem: you can't trust the player's machine, and in decentralized hosting you can't trust the game server either."
tags: [protocol-design, threat-modeling, supply-chain]
mermaid: true
---

Online multiplayer games start from an awkward trust model. You ship software to a player's computer, let it run on hardware they completely own, and spend the next decade fighting them with invasive anti-cheat when they inevitably modify it.

The standard fix is straightforward: don't trust the client, move authority to the game server, and run every server yourself. That works until you want decentralized, community, or third-party hosting -- or until the cloud bill for hosting every match on earth catches up with you. The moment someone else hosts a game server, the trust problem doubles. Now you can't trust the client, and you can't blindly trust the server either. A rogue host can favor friends, mint items, rig outcomes, or fabricate logs against players they want banned.

Over the past year I've been kicking around a different model in a side project called [mmo](https://github.com/tmart234/mmo). Instead of bolting a smarter memory scanner onto the player's PC, what happens if you split *who runs the game* from *who verifies trust* and build authority and accountability straight into the multiplayer protocol?

Here is the core idea -- the trust architecture, the heartbeat that keeps it honest, what it stops (and where it breaks), and why the cryptography doesn't wreck a real-time game. Wire-level internals and plugging this into a real classic game come in the next post.

## Why Two Parties Aren't Enough: Client, Game Server, and Verification Server

Classic multiplayer has two roles: a **Client** and a **Game Server (GS)**. That works when the studio owns every datacenter and the game server is implicitly trusted. The second a community member, partner, or player hosts a server, nobody is checking whether that box is running the real binary, playing by the rules, or lying about what happened during the match.

Adding a third role -- a **Verification Server (VS)** -- separates gameplay simulation from trust authority:

{% include mmo_trust_architecture.html %}

- **Client (untrusted intent):** Renders graphics and sends what the player *wants* to do -- never game truth. Just as important, it refuses to play on any Game Server that can't prove the VS still vouches for it.
- **Game Server (authoritative simulation, bounded trust):** Runs the match, enforces rules, and filters what each player can see. It owns gameplay authority, *not* blind trust -- it has to continuously prove it's running legitimate code and leaving an honest trail.
- **Verification Server (root of trust):** Runs zero gameplay. It verifies identities and builds, issues short-lived proofs that a GS may host, anchors tamper-evident match logs, and revokes bad actors.

That split lets players safely join community or third-party hosts while letting the operator keep cryptographic control over fairness without hosting every match server itself. Because the VS verifies proofs and policy rather than physics or hitboxes, it stays completely game-agnostic.

## Wait: How Does Trust Stay Alive After a Server Joins?

A natural first instinct is to verify a Game Server once at startup, hand it a certificate, and let it host matches all day.

That breaks fast. A host can boot clean and get patched in memory ten minutes later, or get caught cheating and ignore a shutdown command. One-time trust leaves rogue servers online long after you've flagged them.

Instead, trust works like an **expiring lease** driven by a **heartbeat**:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GS as Game Server
    participant VS as Verification Server

    Note over GS,VS: Server joins and earns an expiring lease
    GS->>VS: Prove identity and software build
    VS-->>GS: Issue short-lived Ticket 1 (chained)
    GS-->>C: Forward Ticket 1 (verified locally)
    C->>GS: Encrypted UDP gameplay inputs

    alt GS stays honest
        GS->>VS: Signed heartbeat + match summary
        VS-->>GS: Renew Ticket 2 (chained to Ticket 1)
        GS-->>C: Forward Ticket 2 (match continues)
    else GS tampers or is revoked
        VS--xGS: Stop renewing tickets
        Note over C,GS: Ticket 1 expires in seconds
        C-xGS: Client drops rogue server automatically
    end
```

Before taking players, the GS proves its identity and software build to the VS and binds a fresh session key. Each short-lived ticket expires in seconds and chains cryptographically to the previous one, so nobody can replay or reorder old proofs. While the match runs, the GS sends continuous signed heartbeats carrying a rolling cryptographic summary of match activity.

Treat the heartbeat as a dead-man's switch. If a Game Server tampers with state, stops checking in, or gets revoked by the VS, renewals simply stop. You never have to hope a hostile host obeys a polite shutdown request -- within seconds its ticket expires, clients see the chain go stale, and they drop the host on their own.

Alongside the heartbeat, clients periodically sign compact summaries of their own inputs, and the GS signs matching checkpoints anchored to an append-only log. Neither a cheating player nor a rogue host can quietly rewrite history afterward or frame someone with forged logs.

## What Can Actually Go Wrong?

If you've read [Beyond Threat Model Templates]({% post_url 2026-04-06-beyond-threat-model-templates %}), you already know my gripe with lazy mitigations: own the fix at the layer where the threat actually lives. Game security breaks that rule constantly, shipping game state to an untrusted PC and hoping a client-side scanner cleans up the mess.

Start from what can actually go wrong, and each threat points straight to the property that handles it:

| What goes wrong | Why naive fixes fail | System property |
| --- | --- | --- |
| **Lying client** (god mode, teleport, speedhacks, duping) | Client checks get patched out by whoever owns the PC | **Server authority:** GS owns state, economy transactions, and the match clock; clients send intent only |
| **Wallhacks / ESP** (reading hidden positions from memory) | Wire encryption doesn't help once the client decrypts enemy coordinates to draw them | **Information minimization:** never send the client entities the player cannot legitimately see or hear |
| **Tampered client, fake anti-cheat, ban evasion** | Higher-privilege cheats lie to software scanners; new accounts are cheap | **Hardware attestation + device identity:** let hardware roots (TPM, mobile enclaves) vouch for the platform, group lobbies by trust tier, and bind bans to hardware-rooted pseudonyms |
| **Rogue Game Server** (rigging matches, hiding logs, split-view histories) | Expecting a third-party host to self-report honesty doesn't work | **Heartbeat + signed checkpoints + append-only log:** expiring proofs cut off bad hosts in seconds, and tamper-evident logs catch split-view lies |
| **Network tampering, replay, stolen tokens** | Raw UDP is trivially forged; bearer tokens can be copied and replayed | **Authenticated encryption + session-bound tokens:** every packet is verified, and credentials only work with the endpoint's session key |
| **Anti-cheat becomes the vulnerability** | Privileged drivers and C/C++ parsers on millions of PCs make prime targets | **Memory-safe core + minimal privilege:** keep the security stack memory-safe and avoid kernel drivers unless forced |

Pause on that second row, because it trips up a lot of security engineers coming from web or network backgrounds. Transport encryption does almost nothing against wallhacks. The network isn't the attacker -- the player sitting at the decrypted endpoint is. If the server never sends positions for players behind a wall, there is nothing in client memory to read.

### Where This Model Stops Working

Cryptography and hardware attestation have a hard limit, and pretending otherwise helps nobody.

Suppose a cheater never touches game memory and never patches a binary. They split their HDMI feed into a capture card on a second PC, run a computer-vision model over the screen, and inject synthetic mouse movements through an external hardware adapter. That is the **analog hole**.

Hardware attestation proves a machine's software configuration; it does not prove a human is holding the mouse, and it won't stop players from sharing callouts over Discord. Protocol security kills huge classes of software cheating and raises attack costs sharply, but server-side behavioral detection still has to cover whatever happens outside the machine's trust boundary.

## C/C++ vs. Rust, and Why the Wire Protocol Matters

Once the trust model is set, two practical engineering choices decide whether anyone can actually ship it: the implementation language and the transport layer.

### Why Rust for the Core, and C at the Boundary

Most real game engines live in C or C++ (with C# scripting in places like Unity). Asking studios to rewrite their engine in Rust is a non-starter -- you bridge into engines through a small, boring C interface.

The security core (packet parsers, cryptography, and attestation verification) is a different story. It sits directly on the attack surface, parsing hostile bytes on millions of machines. When security tooling ships with elevated privileges or memory-unsafe parsers, attackers happily turn the defense into an exploit. In August 2022, [Trend Micro documented](https://www.trendmicro.com/en/research/22/h/ransomware-actor-abuses-genshin-impact-anti-cheat-driver-to-kill-antivirus.html) ransomware operators abusing `mhyprot2.sys`, a legitimately signed *Genshin Impact* anti-cheat driver, to kill antivirus software from kernel mode. On the parser side, [Microsoft's Security Response Center reported](https://www.microsoft.com/en-us/msrc/blog/2019/07/a-proactive-approach-to-more-secure-code) that roughly 70% of its patched CVEs over twelve years were memory-safety bugs in C and C++ code.

Writing the protocol and verification core in **Rust** wipes out memory-corruption bugs by default without a garbage collector causing random frame-time spikes. Keep the trust stack in Rust, drop kernel drivers wherever hardware attestation does the job, and confine C/C++ strictly to thin engine and platform glue.

### Why Encrypted UDP Beats Both Raw UDP and TCP

Real-time games run at 30 to 60+ simulation ticks per second, which makes transport trade-offs unforgiving:

| Transport | Gameplay Latency | Security | Practical Verdict |
| --- | --- | --- | --- |
| **Raw UDP** | Fast; dropped packets never stall newer ones | None -- trivially sniffed and forged | Broken for untrusted networks or lobbies |
| **TCP** | **Head-of-line blocking:** one dropped packet stalls every newer input behind it | Encrypted with TLS, still stalls on loss | Fine for downloads; causes freezes and rubber-banding in games |
| **Encrypted UDP** | Fast "latest-wins" datagrams + small selective-reliability channel for control messages | Authenticated encryption on every packet | Best fit for live gameplay; keeps heavier setup off the hot path |

Heavier control traffic -- hardware attestation, admission, and server heartbeats -- stays off the gameplay hot path altogether.

## Isn't All That Crypto Too Slow? (Hardware and Graphics Reality)

Tell a game engineer you want authenticated encryption, signed inputs, server checkpoints, and continuous verification, and you'll hear the same pushback immediately: *"That'll wreck frame rates and take a datacenter just to verify matches."*

It would, if you put the Verification Server inside the game loop or signed every 60 Hz mouse tick with public-key crypto. You don't. You split the **hot path** from the **trust path** -- and keep graphics strictly where it belongs:

{% include mmo_hot_vs_trust_path.html %}

- **Zero external calls in the tick loop:** Clients and Game Servers verify short-lived tickets locally against cached public keys. Gameplay packets flow straight between Client and GS with zero VS round-trips.
- **Fast symmetric crypto per packet; public-key signatures per epoch:** Per-tick datagrams only pay for symmetric authenticated encryption (like ChaCha20-Poly1305) -- a few microseconds per packet on modern CPUs, lost in the noise of a 16-millisecond frame budget at 60 Hz. Public-key signatures get batched roughly once per second instead of once per frame.
- **Tiny server hardware and zero VS graphics:** Only the **Client** needs a GPU. The **GS** is headless simulation, and the **VS** has **zero graphics and zero game physics** -- just verifying proofs, tracking heartbeats, and writing compact logs. An entire verification authority fits comfortably on a Raspberry Pi Zero-class board with 512 MB of RAM.

On the attestation side, modern PCs already ship with TPM 2.0 chips and phones already have hardware-backed enclaves. Platforms without a usable hardware root (like most desktop Linux setups or browsers) degrade gracefully: measure what a device can prove and group lobbies by trust tier rather than locking players out or silently trusting unverified hardware.

## If You Work in Security, You've Seen This Before

If your day job is product security or software supply chain security rather than game dev, none of these primitives are exotic -- they map straight across domains:

| Multiplayer protocol primitive | Software supply-chain equivalent |
| --- | --- |
| **Checking game server builds** against known-good hashes | **Signed artifacts and build provenance** -- never trust a self-reported version string |
| **Hardware attestation** on clients and hosts | **Runtime verification** that production matches what left CI, anchored in silicon |
| **Short-lived tickets renewed by a heartbeat** | **Ephemeral workload credentials** (OIDC / SPIFFE) -- revocation becomes letting a short lease expire |
| **Append-only match checkpoints** | **Transparency logs** (Certificate Transparency / Sigstore Rekor) -- catches split-view lies by rogue hosts or insiders |

Where the supply-chain analogy strains is **latency**. Waiting two seconds for a signature check or log proof in CI/CD is invisible. Waiting two seconds in a 60 Hz shooter is unplayable. You can reuse the exact same supply-chain primitives, but only if you keep them strictly off the per-frame path and run them as expiring background leases and periodic checkpoints.

## Next Up: Putting the Idea Into a Real Game

Whenever you design a real-time system where you can't fully trust the endpoints *or* every host, the diagnostic test is simple: **which checks belong in the hot path, which ones can run as expiring background leases, and which layer actually owns each threat?** Get that split right, and you stop trying to patch architectural trust gaps with invasive endpoint software.

Clean diagrams on a blog are easy. The real test is shoving this model into a real game that was never built for it. Next time, we'll look at wiring these ideas into a classic C codebase -- **Halo** -- where legacy netcode, player-hosted matches, real hardware attestation, and live attack tests put every trade-off under pressure.
