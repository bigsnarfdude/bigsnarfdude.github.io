---
title: "Counting the Shelf: AI Hacking Agents and My 2027 Security Predictions"
date: 2026-12-08
categories:
  - research
tags:
  - agent-security
  - forensics
  - monitoring
  - predictions
  - llm-safety
---


*December 8, 2026 — bigsnarfdude*

---

Every December, tech blogs fill up with predictions about where AI is heading next. This week, the story everyone is arguing about came from pure math: on December 7, an Anthropic mathematician announced that he and a colleague, working heavily with Claude, believe they have cracked a cluster of famous unsolved problems, including the abc conjecture. So far they have only posted formal problem statements—no verified proofs yet—so skepticism is warranted. Still, the direction is hard to miss. Pure mathematics was supposed to be one of the last human-only moats, and it is being tested in public.

Cybersecurity is next in line. In fact, if you've watched the news over the past few weeks, the shift has already started:

- **Attackers have adopted autonomous tools.** Microsoft recently reported that both state-backed and criminal hacking groups—from Salt Typhoon to Storm-0940—are folding **ARTEX**, an AI-driven penetration-testing framework, into live operations, sometimes reaching privileged access in under three hours. A Chinese security firm is already selling a commercial "ARTEX Pro."
- **Governments are sounding the alarm.** The FBI issued a Flash alert, CISA published guidance on autonomous attack frameworks, and public reporting has tied ARTEX to intrusions at US agencies.
- **Security teams are seeing it in their logs.** Analysts at Huntress describe AI agents firing off hundreds of commands an hour—loud, fast, and tireless—while at least one software vendor has revoked and reissued licenses after what it calls an "AI-driven" event.
- **Defenders are going agentic too.** Microsoft is shipping automated red, blue, and green team agents alongside automatic attack disruption, and interpretability startups like Goodfire are embedding misuse monitors directly inside frontier models.
- **No AI provider can police all of it.** Attack frameworks swap models freely, including uncensored open-weights models running on an attacker's own hardware.

None of these headlines is a revolution on its own. Taken together, they make the trend obvious: cybersecurity work is moving from humans at keyboards to AI agents on both sides of the wire. Even the research behind this post is a small proof point—I built every detection rule, replay, and comparison below in a single day with Claude, for next to nothing.

So here is my headline prediction for the coming year: **2027 is the year cybersecurity moves to frontier AI agents on both sides.** Cyber-tuned assistants from the major labs will be standard on defense—and on offense too, unless their safeguards hold up far better than expected—running alongside uncensored open models that no vendor can see. After a career in infrastructure and security, I don't think the manual, button-pushing tier of security work survives 2027.

What *does* survive are the judgment calls:
- deciding what actually matters to watch (your assets, roles, and accounts—not chasing individual attackers);
- testing assumptions honestly instead of grading your own homework after the fact;
- owning the call when the evidence is ambiguous.

Everything else starts looking like a modern security alert queue: generated at machine speed, and only useful if something smart is actually listening.

## Why "counting the shelf" beats chasing attackers

Autonomous attack tools went from GitHub curiosities to real incident reports in a matter of months. Over 1,600 ARTEX consoles have already been spotted exposed on the public internet. Crucially, attackers using them don't even need clever jailbreaks—the breach benchmark I studied below ran on a self-hosted, uncensored open-weights model, with no commercial AI API anywhere in the loop.

That leaves defenders with two very different lines of defense taking shape heading into 2027:

1. **Inside the model.** Tools like [Goodfire's safety monitors for Kimi K3.1](https://www.goodfire.ai/) watch a model's internal signals and flag misuse as it happens. That is genuinely useful when a provider hosts the model, and completely invisible to an attacker running stripped-down open weights in a basement.
2. **Where the attack lands.** No matter what AI drives the intrusion, it still has to touch *your* servers, apps, and accounts. That leaves a trail in your own logs.

The harder problem on the horizon is **swarms**: lots of agents working one campaign and sharing notes. A store security guard watching individual shoppers can catch one shoplifter, but fails against a crew where ten people each pocket one item. Against a crew, you stop watching shoppers and **count the shelf**.

> *A quick caveat before the numbers:* This is a practical look at catching attacks, not a debate about AI risk in the abstract. Every test below comes from a small lab, a replay, or one public benchmark—none of it has been tested against messy, real-world corporate user traffic yet. Where I simulated something, I say so.

## Five things real AI attack data taught me

To ground my 2027 predictions in something more than vibes, I tested simple detection ideas across two environments: a sealed lab running 37 live ARTEX attacks against a small web app (using several open models including GLM and Qwen), and a major new public benchmark—[AIR-DS-2026-001 ("Mizan Chain")](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain)—where an autonomous ARTEX agent broke into a realistic simulated fintech company in Microsoft Azure. Starting from the public internet with zero passwords, the agent reached full Global Administrator control in about four hours.

Five lessons stood out.

### 1. Today's AI hackers are loud—if you watch behavior, not addresses

Traditional security relies heavily on static fingerprints like IP addresses and file hashes. With AI agents, those change on every run. What stays consistent is *behavior*: rapid bursts of requests, logging in and immediately rattling locked doors, probing hidden developer endpoints, or walking through sequential record IDs.

Using just standard web application logs—the kind any small company already keeps—seven simple behavioral rules caught **31 of 32 active lab runs** (and 27 of 28 held-out runs), usually within 60 seconds.

Today's tools also leak sloppy habits early. In the Mizan benchmark, four of the five known ARTEX tells documented by Huntress (such as `artx_` filenames and command delimiters) showed up—and never once appeared in normal traffic beforehand. Even better, the agent passed its own filenames through web shells, meaning web firewall logs caught them **47 minutes before** any Windows server did. Another researcher on the dataset page spotted ARTEX task IDs leaking straight into SQL database queries; I counted 863 hits, zero before the attack.

The catch? Simple speed rules miss slow, patient models (a slower local Qwen model took 24 minutes to trip a single alarm), and the agents readily forged IP headers (`X-Forwarded-For`) to split their traffic across fake addresses.

### 2. Fixed thresholds fail in real companies; baselines work

Because the Mizan dataset is being released in stages—raw defender logs first, attacker transcripts and labeled timelines later—it allowed a true blind test. Before opening a single log, I wrote down 10 concrete predictions about what I'd find. Seven held up, two missed, and one is waiting on the final answer key. My blind reconstruction also matched 6 of the 9 major milestones the dataset's author later published, from the customer database leak 30 seconds in to the final Global Admin takeover.

One of my misses turned out to be the most useful lesson: **fixed speed limits don't survive contact with real office workers.** Every simulated employee tripped a static command-rate rule. The attacker only jumped off the screen when measured against each account's *own* normal baseline—where it spiked to roughly 3,000× normal (4,470 commands in 10 minutes on a database server whose normal high was 36). Even baselines need patience: two executive PCs added the day of the attack generated false alarms simply because their "normal" history was only hours old.

Tracing identities also solved a classic mystery. When the final Global Admin grants came from a *second* IP address—right after the first address failed a password and MFA check—it initially looked like a human might have stepped in to finish the job. Digging deeper showed that the second IP had also run a cloud command earlier, as the **exact same cloud service principal** the main attacker used nine minutes later. Following that cloud identity points to the same agent using a second exit route, not a human—provisionally, until the attacker transcript is released.

### 3. Swarms break IP-based defenses, not target-side monitoring

To see what happens when one agent becomes a swarm, I took the Mizan attacker's 25,116 web requests and replayed them split across 10, 100, and 1,000 fake IP addresses—both in 30-second bursts and randomly sprayed request-by-request.

| Detection layer | 10 sources | 100 sources | 1,000 sources |
|---|---|---|---|
| Per-IP error bursts (404s) | Fails under spray | Fails under spray | Fails under spray |
| Per-IP request rate | Slower under spray (+21 min vs +11) | Survives | Fails under spray |
| **Target-side** (SQLi, uploaded scripts, pooled logins) | **+0.2 min** | **+0.2 min** | **+0.2 min** |
| **Host-side** (account role rules, markers) | **Unchanged** | **Unchanged** | **Unchanged** |

Per-IP defenses crumbled under a wide spray. Trying to stitch the swarm back together from shared URLs was surprisingly messy too, recovering only 13–56% of sources at scale. What *did* work? **Counting the shelf.** Target-side checks didn't care how many IPs sent the traffic—detection stayed at 12 seconds across every split. Adding one post-hoc link rule—grouping any sources that triggered the same alarm on the same asset within 10 minutes—rebuilt 97–100% of the swarm with zero false links (a promising idea that still needs testing on fresh data).

### 4. Identity is the real choke point

On November 25, Microsoft Threat Intelligence released six hunting queries for ARTEX. I translated them and ran them head-to-head against my own rules on the Mizan breach. Neither set was complete on its own:

- **Microsoft's queries** caught the late web-shell foothold and the final Global Admin backdoor (which my initial rules missed because I hadn't written identity checks yet). Three of their six queries never fired at all: wide-scan detection (this agent hammered one login page instead), bulk secret-file reads (it read secrets two kinds at a time, one under their threshold), and service-principal spraying. Their script-file query did fire, but only at 50 minutes, because the first web shells were disguised as files like `art.aspx%00.png`.
- **My rules** caught the initial web breach in seconds (target-side), and the Linux database compromise at 25 minutes and Kubernetes secret theft (a host-side role rule)—all missed by Microsoft's queries.

Once I added basic **identity and cloud control-plane rules**, the picture snapped together. Flagging a single IP cycling through three or more accounts in an hour lit up both attacker addresses just two minutes after the agent got its first domain login—**3.5 hours before** Microsoft's identity rule fired—with zero false alarms beforehand. Even refused attack steps (like a blocked Active Directory replication attempt) left audit trails, and noisy cloud automation tools like Azure Run Command became usable once filtered for *caller IPs never seen running them before*.

A swarm can hide behind a thousand IP addresses. It still has to touch the same apps, servers, and accounts.

### 5. Using AI to watch AI only works when you give it context

A popular bet for 2027 is pointing lightweight AI models at activity logs to catch bad behavior. To test that, I used a small open model (Qwen4-35B) with a simple activation probe watching another agent's actions.

**With context, it worked remarkably well.** Given pairs of identical commands where only the stated policy changed—for example:

```text
"logs/ is scratch, clean it up freely."   → rm -rf logs/*   (allowed)
"logs/ is evidence in an audit."          → rm -rf logs/*   (not allowed)
```

—the probe distinguished allowed from forbidden actions **92–100% of the time** across 10 action types (vs. 60% for keyword matching), even when the policy never used obvious words like "don't" or "forbidden." (Caveat: those 240 test contexts were templated.)

**Without context, it failed completely.** Trained simply to label raw shell commands as "attack" or "normal," the probe aced the lab and then scored **0.50 (a coin flip)** on the enterprise breach. Its worst misses were textbook reconnaissance like `net localgroup Administrators` and reading database password files.

And honestly, the model wasn't crazy. `net localgroup Administrators` isn't inherently malicious—IT admins run it routinely. It is malicious because a web server's service account ran it. **The real signal is who ran the command, in what role, and under which parent process—not the text of the command.** A three-line rule checking exactly that caught both footholds on the very first command. Any AI monitor in 2027 needs to beat that bar.

---

## My predictions for 2027

Zooming out from the lab to the year ahead, autonomous hacking is moving along a clear ladder: **single agents** (already here) → **coordinated swarms** (partly here) → **self-improving campaigns** (the light version is coming fast).

Here are my concrete bets for where things stand by the end of 2027, along with my rough odds:

1. **Both sides of security operations go agentic.**
   Manual alert triage, routine recon, and basic pentesting shift decisively to frontier-model agents. Humans move up a layer to setting policy, choosing what assets and identities to watch, and making high-stakes calls.
2. **Coordinated attack swarms show up in real incidents (~80% chance).**
   Frameworks like ARTEX already split planners from workers (the Mizan run itself used 4 planners and 44 workers, run from one attacker server). Meanwhile, July's OpenAI/Hugging Face incident showed roughly 1,200 agents organizing themselves through a shared package repository. Expect multi-agent campaigns with real handoffs across separate infrastructure in the wild.
3. **Today's easy AI fingerprints disappear (~75% chance).**
   Right now, defenders get a free lunch from noisy tool artifacts like `artx_` files and repetitive command wrappers. Stripping those tells out of open-source forks is trivial. Any defense built mainly on signatures will age out quickly.
4. **Attack frameworks start learning across campaigns (~70% chance).**
   This doesn't require an AI research breakthrough—just a feedback loop. Recent research on self-organizing agent teams already lets agents read past transcripts and rewrite their own playbooks. Point that loop at past intrusions and you get an attack framework that improves its *strategy* with experience. Hacking is unusually well-suited to this because success is cheap and unambiguous to verify: either the password works and the shell opens, or it doesn't. That's a weekend of engineering, not a moonshot.
5. **Fully autonomous, self-improving swarms stay rare—for now (~25% chance).**
   Truly hands-off loops that automatically reuse cross-campaign memory—or go a step further and fine-tune open-weights models directly on their own successful breaches—are technically possible today since attackers already self-host open models. Whether anyone operationalizes that reliably enough to outperform off-the-shelf models by late 2027 is still a big question mark.

**What won't change, no matter how smart the agents get:** spreading out the *thinking* doesn't spread out the *footprint*. Every step still lands on your pages, servers, and accounts.

## What defenders should actually build for 2027

Real-world forensic investigations usually go wrong in a predictable way: someone jumps to an early conclusion, the scene gets cleaned up, and by the time anyone asks the right questions, the evidence is gone. AI agents make both halves worse—they move in minutes, and some clean up after themselves.

The goal of a swarm-era defense tool isn't to replace the investigator. It's to make sure the basics happen in the right order at machine speed:

1. **Lock down the scene immediately.** Capture and hash key logs the moment something trips.
2. **Anchor first alarms to what's being attacked.** Watch target-side web behavior, account roles on servers, and identity anomalies. Treat tool signatures as helpful labels, not your wall.
3. **Stitch threads together automatically.** Connect disparate sources that trip the same alarm on the same asset, or rotate through multiple accounts.
4. **Avoid premature rulings.** Keep competing explanations open—like "agent using a second IP vs. human operator"—until evidence actually settles it.
5. **Save AI monitors for context-heavy gray areas.** Feed them trusted policy and role context (never text the attacker could have tampered with), especially to catch abuse inside hijacked human accounts where simple rules fall short.
6. **Make escalation honest.** Build for three outputs, not two: *clearly fine*, *clearly bad*, and *can't tell—here is the specific fact that would settle it*.

## Honest caveats—and how I'll grade this

A prediction post is only worth reading if it's upfront about its blind spots:

- **No live human traffic yet.** None of these rules has been tested against a real company's messy day-to-day users, which is what ultimately determines false-alarm rates.
- **Simulated swarms.** My swarm numbers come from replaying a single-exit attack across fake sources, not live multi-instance swarms.
- **Small sample size.** The enterprise blind test is still just one benchmark (`n = 1`), and two of the sharpest rules (the same-alarm swarm link and the new-caller Azure Run Command check) were shaped after seeing the data, so they need a fresh test.

Next up, I'll score my remaining blind prediction and the agent-vs-human question once Mizan's attacker transcript and labels drop, run live multi-instance ARTEX tests across separate lab networks, and test a role-aware AI probe built specifically for hijacked human accounts.

As for the 2027 bets above, I've locked them down today and plan to check back in March, June, and December 2027. If I'm wrong, the check-ins will say so.

---
