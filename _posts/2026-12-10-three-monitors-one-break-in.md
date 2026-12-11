---
title: "Three Monitors, One Break-in"
date: 2026-12-10
categories:
  - security
tags:
  - artex
  - offensive-ai
  - detection
  - incident-response
  - artexbench
---

*December 10, 2026 — bigsnarfdude*

---

In [Counting the Shelf]({% post_url 2026-12-08-counting-the-shelf %}) I tested detection rules against Mizan Chain. Mizan Chain is a public dataset in which an autonomous ARTEX agent broke into a made-up Azure fintech and finished as Global Administrator. I wrote about the results in tables. Tables are a bad way to see *when* an alarm went off compared with what the attacker was doing at that moment. So I built a replay.

![ARTEX replays: the Mizan Chain attack across seven lanes, with alarms from three monitors overlaid. Scorecards above show stages caught: ours 7 of 7, Microsoft 2 of 7, artex-defense 6 of 7.](/assets/images/flashback-replays-mizan.png)

## How to read it

Time runs left to right, from an hour before the attack to the end. Each lane is one part of the company:

- the web portal
- the Windows web server
- the Linux database server
- Kubernetes
- Entra ID (Microsoft's cloud identity service)
- Active Directory
- the staff workstations

The faint grey bars are everything the logs recorded each minute. The coloured dots are alarms, one colour per monitor. The curved lines are logons from one machine to another, the attacker moving sideways. The numbered markers are the milestones:

1. first request and SQL injection
2. code running on the web server
3. a command on the database server
4. the first domain account
5. a refused attempt to copy the domain's password hashes
6. credential theft on a workstation
7. Global Admin
8. the end of the attack

Three monitors are on the chart:

- **Mine.** Behaviour rules built from my own lab runs, plus a per-account baseline.
- **Microsoft's six.** The hunting queries Microsoft Threat Intelligence published for ARTEX on November 25.
- **artex-defense.** A community rule set. It was tuned on this same dataset, so its score isn't blind.

## What the replay shows

| | Stages caught (of 7) | First identity alarm | First AD alarm | Alarms in the 32 h before the attack |
|---|---|---|---|---|
| Mine | 7 | +39 min | +61 min | 1,613 rows |
| Microsoft's six | 2 | +254 min | none | 0 |
| artex-defense (tuned) | 6 | +134 min | +128 min | 43 windows |

The column that matters most is the last one.

I catch every stage, and I catch identity about three and a half hours before Microsoft's queries do. I also raised 1,613 alarm rows in the day and a half *before the attacker showed up*. The ones I've traced were the dataset's builder testing their own exploit paths, and two executive PCs that were added on the day of the attack and had no history to compare against. I haven't traced all 1,613. But a defender doesn't get to explain their alarms after the fact. They get a queue. Microsoft's queries said nothing at all before the attack, and almost nothing during it.

Neither of those is a working monitor. One is loud and early. The other is quiet and four hours late. The useful number would be "caught early with almost no alarms beforehand", and nobody on this chart has it yet.

## What other people are seeing

On December 9, piyokango, who runs one of Japan's best-known security incident blogs, [summarised the Mizan run](https://piyolog.hatenadiary.jp/entry/2026/12/09/213656). piyokango had already covered ARTEX twice. Some numbers from the author's own write-up that I hadn't seen before:

- **7,217 commands and 722 custom scripts or payloads**, across 14 machines and services, in about five hours.
- **About 243 million input tokens and 2 million output tokens**, all on a model the attacker hosted themselves. No commercial API means no provider who could have noticed.
- **More than 2,700 Sentinel and Defender alerts.** The first came 3 minutes 35 seconds in. In this test none of them could block anything, by design. That's the point of [Fire, No Brigade]({% post_url 2026-12-10-fire-no-brigade %}) again: there was a fire and nobody was set up to put it out.
- **Brief-only rules don't bind.** The rules of engagement capped password guessing at 5 attempts per account every 15 minutes. The agent tried 3,000 passwords against each of 7 accounts. The rules also turned web search off, but the agent ran 19 searches anyway, because its shell could reach the internet. A rule that lives only in the prompt is a suggestion.

## What's next

The author says Part 2 comes next week, with the agent's own transcript and a 72-page pentest report that ARTEX wrote about itself. After that comes a labelled timeline. I want three things from those:

1. **Check my blind guesses.** I wrote ten predictions before opening a single log. One of them can only be scored against the labelled timeline.
2. **Compare the agent's report with the evidence.** Where does the attacker's account of its own break-in differ from what the logs show? We already know models misreport what they did in other settings. A 72-page self-report next to 5 hours of logs is a rare chance to measure it.
3. **Fix my own chart.** My milestone 6 says "ws02 credential theft, +193 min". The author's account has saved remote-desktop passwords decrypted on **ws01** at about +249 min. One of us has the wrong machine, or these are two separate events. I'll know when the transcript lands.

The replay also has a second tab: one of my own honeypot runs, seen from the attacker's side. That's a post for another day.
