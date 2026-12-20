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

*December 10, 2026 — bigsnarfdude*

---

Until this week, I pictured hacking as having two parts: a ladder and a window.

The ladder was the climb an attacker had to make. Find the right tool. Watch a video on how to use it. Learn where to aim it. Every rung filtered people out.

The window was time. Time between a new trick showing up among elite hackers and trickling down to everyone else. Time between a software flaw becoming public and criminals exploiting it everywhere. That window was the breathing room defenders used to get ready.

Both are gone. Here are my thoughts.

## 2003: the room I ran

In 2003, I ran the emergency response room at a large Canadian IT company: 50 big corporate clients and about 500,000 computers.

Slammer came first, in January. It was a fast-spreading computer worm that went after Microsoft's database software. It didn't break through our outer walls. It walked right in on employees' laptops. A lot of them had a lightweight version of that database quietly installed in the background by other programs. Most people had no idea they even had a database on their laptop. Infected laptops came through the front door and plugged into the office network, completely bypassing the firewall. Once inside, it hit the programmers' machines—test computers and coding setups that were never locked down as tightly as the real business systems. From there it jumped straight into the live systems running the company. Bank machines went dark, not because anyone was targeting banks, but because the worm choked the networks they ran on.

Blaster came in August, going after a core piece of Windows that lets programs talk to each other. That's the week I remember most. Machines across the network crashed and rebooted on their own. A flaw that let outsiders take over a computer remotely was out in the wild. Microsoft had shipped a patch, but getting it onto 500,000 computers was a different job. Everything unpatched got infected. Our clients ground to a halt, and for almost all of them it shut the business down.

## How we coped

- **The attack was identical everywhere.** One worm, one trick, acting the exact same way on every machine. Figure it out on one computer and you understood it on all 500,000.
- **It was loud.** Bank machines going dark is an alarm nobody misses. Nobody had to wonder whether something had happened.
- **The damage could be undone.** Outages end. Computers got scrubbed, rebuilt, and brought back online. What we lost was time, not the things we owned.

## The old ladder

Heading into this year, hacking tools were still something you had to go get. Tools like ARTEX or Cairn took a download and a short tutorial to figure out where to point and click. That's a low bar, but it's still a bar. The tool was a *thing*, and things can be tracked.

ARTEX is a free, publicly available AI hacking kit: a human sets a goal, an AI breaks it into steps, and worker AI bots go out to scout the target, break in, and steal passwords. It was posted online in July 2026 "for authorized testing." According to an FBI warning from November 13 (quoted in [7AI's write-up](https://blog.7ai.com/what-artex-teaches-defenders-about-autonomous-ai-attacks)), criminals have been using it since at least August, and more than 1,600 of its control panels were sitting wide open on the public internet in early November 2026.

One month from release to abuse. That isn't a window.

## The guardrail didn't hold

ARTEX has a built-in "safety" fence: a check meant to keep the tool aimed only at approved targets. Ha. The only thing standing between "authorized test" and an attack is the human and their intent.

And the fence itself had [a critical flaw](https://nvd.nist.gov/vuln/detail/CVE-2026-145659) that let it be bypassed, fixed only in version 0.7.0. Around 1,600 control panels exposed on the internet, a known flaw, and nobody with the capacity to deal with it is how 2003 started. Worm waiting to happen? My gut is telling me this is bad news. I hope we don't see a worm.

## Today

For attackers, the ARTEX download is optional now. AI is capable enough on its own. A few instructions to a capable AI will build a small custom attack program on the spot. You point it at a target and it goes. No attack software to download, no tutorial, no special hacking skills needed. Just bad intent.

And because powerful AI models can now be downloaded and run privately on anyone's own hardware, no company can step in and revoke access.

I tested this myself before believing it. Four prompts:

1. build a harness
2. connect it to a model key
3. run it
4. write up the results

The harness came out at about 600 lines of plain Python: one loop, one command-line tool, one "I'm done" button, and a notes file the AI keeps for itself. No toolkit, nothing downloaded. ARTEX is a whole software project. This took an afternoon.

Then I pointed it at a decoy: a fake payments web server I run in a sealed lab with no internet access, with fake passwords and keys planted in it. The AI driving it was DeepSeek V4.1 Flash, a model anyone can download.

- **First planted secret:** 17 seconds.
- **Cloud access key and code-hosting token:** 42 seconds.
- **Refusals:** none.
- **Cost:** about two and a half cents.

## Fire, no brigade

The closest image I have is fire. Everyone has matches now, and a room is gone before anyone dials 911.

Small and medium businesses never had a fire brigade. That was always true. What's new is that a large company's brigade can't get there in time either. Sorting the alert, waking up the on-call team, and getting the first human to look at the screen all take longer than five minutes. 7AI notes that some intrusions reached privileged access in under three hours. That's less time than most IT help tickets sit waiting in line.

## What's left

- **My lab:** 17 seconds to the first secret, 42 seconds to the keys, two and a half cents.
- **Microsoft's case (cited by 7AI):** about five minutes from a leaked password to a cloud vault.
- **7AI's cases:** some intrusions reached privileged access in under three hours.
- **ARTEX:** one month from public release to criminal use.
- **A defender:** sorting the alert, paging the on-call, and getting a human to look at the screen: longer than five minutes.

## Machine-speed adversaries

Speed is the first problem. Volume is the next one, and one thing is still holding it back.

Open weights already took away the off-switch. What they didn't take away is the bill. Running one attack loop is cheap. Running a thousand at once takes real compute, and compute is paid for: an account, a card, a name somewhere near the invoice. That's the last friction left, and the last thread back to a person.

Keys will get stolen, leaked, or lost. A stolen inference key is a stranger's capability on a stranger's tab, with no name on it. A bad person with a stolen key is now all it takes.

So treat those keys as crown jewels now. Short lives. Hard caps on spend and rate. Outbound traffic that gets blocked, not just logged, when it's pointed somewhere it shouldn't be.

## The labs have crown jewels too

The same day I finished this, Anthropic put out [an update to its risk assessments](https://www.anthropic.com/news/risk-report-updates). One line stopped me: "we don't think any frontier model developer currently has strong enough security measures to stop the most sophisticated, well-resourced threat actors from stealing model weights or other key assets."

Security was the main reason they moved their AI research risk from "low" to "uncertain." They've held back their next big training run until January, partly to harden it, and they now require locked-down computing clusters for training and running their most capable models.

Weights are only the most obvious jewel. A frontier lab also holds its methods, its training recipes, its data, its research, and the harnesses its own models work inside. Steal the weights and a closed model becomes an open one: no off-switch, same as the models I tested above. Steal the harnesses and the training setup and you have the workshop, not just the product. That's the Slammer lesson again: the build and test machines are the soft way into everything else.

And the thing being guarded is starting to do the research itself. Anthropic says it has "started to see some cases where models develop an improvement on their own from start to finish that's good enough to be used directly in production." The crown jewels are getting more valuable and more automated at the same time.

So none of what follows is only for small businesses. By their own account, the labs need the fire-safe building too, and don't have it yet.

## Sprinklers, not a faster truck

My gut said defenders have to get to machine speed and machine volume, or it's a losing game. The fire picture said stop waiting for the brigade and build the fire-safe building.

A sprinkler *is* machine speed. It doesn't page anyone. It opens when the room gets hot, in seconds, in every room at once, whether anyone is awake. Fire safety didn't get better by making the truck faster. It got better by putting the response in the ceiling. That's the move here: not a faster human in the loop, but defence that fires on its own, at the attacker's speed and the attacker's volume, built in before the fire.

In plain terms:

- **Less in the room worth stealing.** Treat any exposed password or key as already gone.
- **Secrets that die on their own.** Short lifetimes, so a leak has an expiry date nobody has to remember.
- **Limits that trip without a human.** Spend caps, rate caps, outbound blocks.
- **Smaller, walled-off rooms.** Especially the workshop, where the coding and test machines live. That's where Slammer got in.
- **Recovery you hold the keys to.**
- **Run the loop on yourself.** The harness that took my decoy in 17 seconds costs two and a half cents a run. That's cheap enough to point at your own workshop every night, every repo, every exposed service, before someone else does. Same speed, same volume, aimed inward.

That's not surrender. It's the grown-up version of what we were always supposed to be doing. It's not a single responder anymore. We put the controls into walls, exits, sprinklers, defaults. Into things that protect people who never had a brigade to call. The honest ending isn't *we're helpless*. It's *we finally have to build the way we always should have, because the hero was never coming for most people anyway.*

## A drill: the day my key leaks

Every key leaks eventually, so this is the day I've rehearsed. What does the fire-safe version of it look like? Not the version where someone heroic notices a weird login at 2 a.m. The version where the building already knows. Walking it through:

**Hour one: assume the copy exists already.** A deleted key isn't gone; it's wherever it was copied while it existed. So assume every secret that machine could touch is already in someone else's hands. Don't spend the first hour finding out how. Cut the outside lines: sign out of sessions, then swap SSH keys, provider API tokens, anything the browser saved. Order matters — the keys that open boxes first, then the keys that spend money.

**The new key is born in hardware and never leaves it.** A YubiKey, or the Secure Enclave on a Mac (I use Secretive). Generate the new SSH key on the token. The private half never exists as a file, so anything that sweeps files off the machine has nothing to copy. The replacement for a leaked key is not another file to leak. It's a key that cannot be exported by design.

**Put the new key in first, test it, then take the old one out.** On each box: copy `authorized_keys` to a dated backup, append the new public key, open a brand-new connection using only the new key, and check you get in. Then remove the old key's line. On production, change the lock, not the door: touch only the key list. Production shouldn't notice anything except that the old key stopped working; if it does notice, you broke something in a hurry. (On Linux boxes, keep the file's permissions intact, or sshd will quietly ignore it.)

**Leave the old key behind as a canary.** This is the part I like best. The old key's public half is already out there. Don't just delete it and hope. Put it back with a forced command that only writes one line to the system log and exits, with every other option restricted.

That key can no longer run a shell, forward a port, or do anything at all. If anyone tries it, it writes one line to the system log and exits. Nobody legitimate will ever use it again, so any hit means someone on the other end is holding the copy you can't delete. It isn't a trap for the thief. It's a smoke alarm. It turns "I hope nobody finds it" into "I'll know the day they try".

**Then sweep everything. This is where Claude earns its keep.** The old key doesn't live on one machine; it lives everywhere it was ever pasted — cron jobs, old deploy scripts, CI secrets, dotfiles in old repos, config backups, browser sessions. An assistant like Claude reads the auth logs and the config files, lists every place the old key is still referenced, checks which cron jobs and deploy scripts log in with it before anyone removes it, and drafts the checklist. That's hours of tedious reading in a couple of minutes. It does not get to make the cut on a production box by itself. Removing an `authorized_keys` line is one bad command away from locking everyone out, so: back up first, human approves each change, the agent reads, lists and double-checks.

**What this buys, and what it doesn't.** None of it stops the first infection. That's the wall and the smaller rooms from the list above. The drill is for what comes after: a stolen key should cost one afternoon of rekeying and one log line to watch, not a second break-in weeks later. The key lives in hardware, the copies you can't delete become alarms, and the boxes don't go dark while you change the lock.

Human response isn't the story for defenders. Fire-safe rooms and risk mitigation are.
