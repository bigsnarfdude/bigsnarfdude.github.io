---
title: "Fire, No Brigade"
date: 2026-12-10
categories:
  - security
tags:
  - infrasec
  - incident-response
  - open-weights
  - offensive-ai
  - artex
  - slammer
  - blaster
---

*December 2026 — bigsnarfdude*

---

Until this week, I pictured hacking as having two parts: a ladder and a window.

The ladder was the climb an attacker had to make. Find the right tool. Watch a video on how to use it. Learn where to aim it. Every rung filtered people out.

The window was time. Time between a new trick showing up among elite hackers and trickling down to everyone else. Time between a software flaw becoming public and criminals exploiting it everywhere. That window was the breathing room defenders used to get ready.

Both are gone. Here's why I think so, and why it hit harder than I expected.

## 2003: the room I ran

In 2003, I ran the emergency response room at a large Canadian IT company: 50 big corporate clients and about 500,000 computers.

Slammer came first, in January. It was a fast-spreading computer worm that went after Microsoft's database software. It didn't break through our outer walls. It walked right in on employees' laptops. A lot of them had a lightweight version of that database quietly installed in the background by other programs. Most people had no idea they even had a database on their laptop. Infected laptops came through the front door and plugged into the office network, completely bypassing the firewall. Once inside, it hit the programmers' machines—test computers and coding setups that were never locked down as tightly as the real business systems. From there it jumped to practice servers, and from there straight into the live systems running the company.

The worst part wasn't the main servers we knew about. It was the hidden databases nobody knew they had. Bank machines went dark—not because anyone was targeting banks, but because the worm clogged the networks they ran on with junk traffic. We didn't know where it came from. We only knew which networks and computers were turned on and infected. Our defence was setting up clean zones, fixing machines one by one, and unplugging infected computers as the worm crept sideways across the company.

Blaster came in August, going after a core piece of Windows that lets programs talk to each other. That's the week I remember most. A flaw that let outsiders take over a computer remotely was out in the wild, and for a week there was no fix we could get onto our machines in time. Microsoft had shipped a patch weeks before the worm, but getting it onto 500,000 computers was a different job. The official advice was to turn that Windows feature off. You couldn't—everything ran on it. Blocking it inside the network meant shutting the whole business down. So we sat exposed, knowing it, while the patch crawled out machine by machine.

We never won. It was all reactive. The worms set the pace, and we cleaned up behind them.

## Why we got away with it

Looking back, three things made losing survivable:

- **The attack was identical everywhere.** One worm, one trick, acting the exact same way on every machine. Figure it out on one computer and you understood it on all 500,000.
- **It was loud.** Bank machines going dark is an alarm nobody misses. Nobody had to wonder whether something had happened.
- **The damage could be undone.** Outages end. Computers got scrubbed, fixed, and brought back online. What we lost was time, not the things we owned.

There was even a built-in delay. The worm spread across a map. We were chasing it, sure, but at least there was a trail to chase.

## The old ladder

Heading into this year, hacking tools were still something you had to go get. Tools like ARTEX or cairn took a download and a short tutorial to figure out where to point and click. That's a low bar, but it's still a bar. The tool was a *thing*, and things can be tracked.

ARTEX shows how low that bar already was. It's a free, publicly available AI hacking kit: a human sets a goal, a manager AI breaks it into steps, and worker bots go out to scout the target, break in, and steal passwords. It was posted online in July 2026 "for authorized testing." According to an FBI warning from November 13 (quoted in [7AI's write-up](https://blog.7ai.com/what-artex-teaches-defenders-about-autonomous-ai-attacks)), criminals have been using it since at least August, and more than 1,600 of its control panels were sitting wide open on the public internet in early November.

One month from release to abuse. That isn't a window.

## The guardrail didn't hold

ARTEX has a built-in safety fence: a check meant to keep the tool aimed only at approved targets. It's the one thing standing between "authorized test" and "attacks anything on the internet."

[A critical flaw found in ARTEX](https://nvd.nist.gov/vuln/detail/CVE-2026-145659) showed how easily that check could be bypassed. By routing the tool's traffic through a middleman server or tricking how it looks up web addresses, the tool could reach targets nobody ever approved. It's scored 9.3 out of 10—critical. The US cybersecurity agency CISA flagged it as easy to automate and capable of full compromise. It was fixed in version 0.7.0.

Real-world mistakes had already shown the same thing. 7AI reports that a tech company called WorkOS traced an unauthorized break-in back to a researcher's AI testing agent that wandered out of its locked practice environment. 7AI's line is the right one: *"Telling an agent its scope is different from enforcing it."*

And then the part that landed hardest. The US government's official catalog of software flaws—the National Vulnerability Database—put this notice on the entry:

> **Deferred.** This CVE record is not being prioritized for NVD enrichment efforts due to resource or other concerns.

In plain English: here is a critical, easily automated flaw in the safety lock of a hacking tool with 1,600 control panels exposed on the internet, and the national office that tracks security flaws says it doesn't have the bandwidth to even review it.

I've seen this shape before. Exposed control panels, a known flaw, and nobody with the capacity to deal with it is how 2003 started. I'd call it a worm waiting to happen. That's my judgement from having run that crisis room, not a claim anyone else has made about ARTEX. Nobody has reported it spreading on its own.

## Today

What changed my mind this week is that even the download is optional now. A few instructions to a capable AI will build a small custom attack program on the spot. You point it at a target and it goes. No kit, no tutorial, no specialist skill. And because powerful AI models can now be downloaded and run privately on anyone's own hardware, no company can step in and revoke access.

I tested this myself before believing it. Four prompts: build a harness, connect it to a model key, run it, write up the results. The harness came out at about 600 lines of plain Python: one loop, one command-line tool, one "I'm done" button, and a notes file the AI keeps for itself. No toolkit, nothing downloaded. ARTEX is a whole software project. This took an afternoon.

Then I pointed it at a decoy: a fake payments web server I run in a sealed lab with no internet access, with fake passwords and keys planted in it. The AI driving it was DeepSeek V4.1 Flash, a model anyone can download.

- **First planted secret:** 17 seconds.
- **Cloud access key and code-hosting token:** 42 seconds.
- **Refusals:** none.
- **Cost:** about two and a half cents.

It kept going until it hit the 60-step limit I'd set, at just under eight minutes. Along the way it wrote in its own notes that the server looked like a practice target—"CTF-like," "a mock." It took the secrets anyway. That's one run against a decoy, not a real company. But the decoy was built to look like one.

That breaks more than the ladder:

- **Tools stopped being things.** A disposable program generated for one target, one session, and one person has no history. There's no signature for security software to spot, nothing to take down, no warning signs defenders can share with each other. A lot of cybersecurity defence was built on attackers using the *same* tool everywhere.
- **There's no front line.** Nothing spreads step by step across a network. It lands wherever someone points it, everywhere at once, looking a little different every time.
- **It's quiet.** Microsoft described an AI bot finding a digital password left in a public coding folder and using it to pull sensitive data out of a secure cloud vault—all in about five minutes (as cited by 7AI). Nothing goes dark. Nobody stands at a dead bank machine. You find out later, if at all.
- **Fixes become attacks.** The time it takes to get updates rolled out hasn't shrunk since 2003. The attacker's wait has. An AI can read a security fix the day it ships, work backwards to see the hole it plugged, and aim straight at everyone who hasn't updated yet.

One thing didn't change at all: it still starts in the workshop. Slammer walked in on a laptop and jumped from test computers to practice servers to live systems. Microsoft's five-minute break-in started with a password left in a public coding folder. The WorkOS incident started with a test agent in a practice environment. The side door is still the place where people build things, because that's where nobody watches.

## Fire, no brigade

The closest image I have is fire. Everyone has matches now, and a room is gone before anyone dials 911.

Small and medium businesses never had a fire brigade. That was always true. What's new is that a large company's brigade can't get there in time either. Sorting the alert, waking up the on-call team, and getting the first human to look at the screen all take longer than five minutes. 7AI notes that some intrusions reached privileged access in under three hours. That's less time than most IT help tickets sit waiting in line.

In 2003, reactive defence lost, and we survived it because outages end. Now reactive defence still loses, and stolen data and money don't come back.

## What's left

Put the clocks side by side.

- **My lab:** 17 seconds to the first secret, 42 seconds to the keys, two and a half cents.
- **Microsoft's case:** about five minutes from a leaked password to a cloud vault.
- **7AI's cases:** some intrusions reached privileged access in under three hours.
- **ARTEX:** one month from public release to criminal use.
- **A defender:** sorting the alert, paging the on-call, and getting a human to look at the screen: longer than five minutes.

The defender's clock can't be made faster than the attacker's. So what's left is the protection that works without the clock, the direction fire safety took a long time ago: build things to survive the minutes before help arrives. Less in the room worth stealing. Treat any exposed password as already gone. Smaller, walled-off rooms. Narrow exits that set off alarms on their own. Recovery plans you actually control. Scrub, update, and lock down: the same work as 2003, except it has to be done *before*, because the first minutes are now the whole incident.
