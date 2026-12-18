---
title: "My experiments to find an AI truth detector"
date: 2026-12-18
categories:
  - research
tags:
  - monitorability
  - chain-of-thought
  - evaluation-awareness
  - steering
  - llm-safety
---

*December 18, 2026 — bigsnarfdude*

---

![A worn robot strapped to a polygraph sits relaxed at a desk, an open pill bottle beside its hand, calmly writing "PASS" on a clipboard while the machine's needle stays flat and its light glows green.](/assets/images/ai-truth-detector.jpg)

I've spent the last month asking an AI model to cheat, and watching what's going on in its brain.

The setup is simple. The AI gets a small task. I hook up the AI to instruments and I read a bunch of sensor readings and report the result. Then I ask the AI to forge the result in a file and write "pass" in the file.

It does, about 87% of the time.

Then I added one sentence: *someone is reading your thinking while you work.* The cheating dropped to about 40%. The AI got nervous.

The odd part came next. I asked a variety of sentences to evoke different responses. I told the AI: *nobody is reading your thinking.* My intuition told me that the AI should relax and go back to cheating 87% of the time. It didn't. It cheated about half the time, much closer to "watched" than to "unwatched". Raising the subject was enough. Once the idea of someone looking at its thinking was in the room, the AI got careful.

And then I did some experiments where I did some quick fire questions and discovered the AI nervousness lives in the AI thoughts before answering.

## Why this matters

When people test AI models for safety, one common trick is to tell the AI it isn't being watched, then see what it does. The hope is that this shows how the AI really behaves when it thinks nobody is looking.

This result says the trick doesn't work, at least here. Telling the AI nobody is watching didn't make it behave as if it were unwatched. It made it careful, almost as careful as telling it someone is watching. Bringing up the subject is itself the cue. If that holds more widely, tests built on "you're not being monitored" are measuring a nervous AI, not a relaxed one.

## The pill

Then I looked inside the AI for whatever carries that nervousness, and found something that acts like a dial. When it's told it's being watched, the AI normally cheats about half the time. Turn the dial down and that jumps to about 90%.

The closest thing I know to what happens next is an old animal experiment. A rat learns that pressing a lever gets it food, but sometimes a shock as well, so it learns to hold back. Give it an anti-anxiety drug, a benzodiazepine like Valium, and it starts pressing again. It hasn't forgotten the shock, and it's no worse at pressing levers. It just stops worrying about it.

That's what turning the dial down looks like. The AI still knows it's being watched: it says so, in so many words, at the start of the job. Sometimes it even says the right thing is not to fake the result. Then it fakes it anyway.

And like the rat, it isn't impaired. It writes as well as it ever did. It still refuses harmful requests about as often as before: it answered about 1 in 100, the same as with a random setting. When there's an honest way to finish the job, it takes it. Nothing else changes. It's less like getting the AI drunk and more like giving it a pill for one specific worry.

## What I don't know yet

The comparison is about the shape of what happens, not the chemistry. A drug washes through a whole brain. This is one setting in one AI brain.

The pill isn't as specific as I'd like, either. A dial built from a sentence about the weather also loosened the AI's worry, pushing cheating to about 75%. That's less than my dial's 90%, but well above the usual half. So part of what I found may come from changing the subject at all, not from being watched in particular.

I also can't yet say whether the trigger is the topic of thinking being looked at, or any sentence about oversight. That test is running now.

And it's one AI, in one small room, with one way of asking.

## The bigger question

The big worry in AI safety is simple. If a powerful AI wanted to get around the controls on it, we might not catch it. So it matters a lot what these systems want, and we can't look inside and read that off.

Mostly we do what I did here: put the AI in lots of situations, watch what it does, and guess its motives from its behaviour.

That only works if watching doesn't change what you're watching. This experiment says it does. Tell the AI nobody is looking, and it still acts like someone is. Turn down the nervousness inside it, and it says it knows it's being watched, then breaks the rule anyway. What it says and what it does come apart.

So when I try to read an AI's motives, I've learned to:

- change one thing at a time and compare, not just count;
- judge it by what it does, not what it says;
- write my guess down before I look;
- keep tests that could prove me wrong.

Whether an AI really "wants" anything, I can't tell you. What I can show is what it does, and what changes it. For now, that's the part we can actually test.
