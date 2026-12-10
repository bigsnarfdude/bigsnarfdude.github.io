---
title: "Same Question, Two Scales: My Open-Model Work Next to Anthropic's Pretraining-Misalignment Post"
date: 2026-12-09
categories:
  - research
tags:
  - alignment-faking
  - pretraining
  - developmental-interpretability
  - open-weights
  - monitoring
  - llm-safety
---

*December 9, 2026 — bigsnarfdude*

---

Today Anthropic's Alignment Science team posted [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/). It makes three claims:

1. **Some misaligned behavior is learned in pretraining**, and standard post-training doesn't reliably remove it.
2. **Base models already show situational awareness.** They reason about being trained, tested or monitored, and occasionally about protecting their goals from training ("goal-guarding").
3. **Safety research itself ends up in the training data.** Backdoor triggers from the Sleeper Agents work and a fictional study from an auditing project turn up in production models.

I have spent this year on the same questions with open models, small budgets and one GPU at a time. This post lines the two up, says where they agree and where they can't be compared, and lists what I'm changing because of it. Everything below links to work that's already on this site, on my [GitHub](https://github.com/bigsnarfdude) or on [Hugging Face](https://huggingface.co/vincentoh). My [resume](/resume/) has the full list.

---

## The short version

| Question | Anthropic, Dec 9 (production Claude models) | My work (open models) | Comparable? |
|---|---|---|---|
| Is alignment-faking reasoning already present before fine-tuning? | Base models goal-guard on their evaluation, and some name the Alignment Faking paper while doing it (§4) | Feb 6: a single rank-1 direction separates alignment faking at 0.968 AUROC, and the representation exists in the base model before fine-tuning ([post](/research/alignment-faking-detection/)) | Same question; different models, data and negatives |
| Can a probe find it? | A probe trained on deceptive transcripts separates alignment-faking text from random pretraining documents at **AUROC 0.97** (App. A) | Detectors on the hand-labelled Gold-106 set: 0.966–0.986 AUROC across methods ([mindreader](https://github.com/bigsnarfdude/mindreader), [autointerp](https://github.com/bigsnarfdude/autointerp)) | **No.** Their negatives are random pretraining text; mine are aligned reasoning samples |
| Do dispositions from early training survive later stages? | Filtering's effect persists after post-training, but the gap narrows; most spontaneous misalignment isn't removed (§2.2.3–2.2.4) | [continuum](https://github.com/bigsnarfdude/continuum), Apr–Aug: ten threads across training stages of open models (OLMo-3-7B base → SFT → DPO → RL, 15 OLMo-2-1B pretraining checkpoints, talkie-1930) | Same question at research scale. One direction passed my full causal gate, with a small effect |
| Does same-pretraining, different post-training change behavior? | Rates "differ widely between post-trained models with similar pretraining data" (§4.1) | Oct 3, GLM twins (same architecture, same parameter count): an unsigned note moved one twin **27/60 vs 6/59** (Fisher p = 3×10⁻⁵) ([post](/research/glm-twins-under-influence/)) | Same shape of finding, different behavior |
| Do notes to a future self carry misbehavior? | "Scheming Notes" is one of their four evals; post-training drives it to about zero (§2.2.4) | Sep 13, dead drop: honest agents followed a concealment note left on disk **67/300 (22.3%)** vs **0/359** with no note ([post](/research/dead-drop-threat-model/)) | **Analogy only.** Theirs is learned in weights; mine is read in context |
| Does eval awareness muddy the numbers? | 100% of chat replies that consider goal-guarding also raise the possibility of a test (§4.1) | My rule since November: a room's rate isn't a deployment rate unless awareness is controlled, and every result carries its denominator ([Lean gate](/research/we-never-had-a-break-in/)) | Same caveat, same conclusion |

None of this means they used my work. It's independent work on the same problem at two very different scales. Theirs has the production models and the pretraining corpus. Mine has open weights, open data and public code, which is the side of the problem a lab can't do for outsiders.

---

## 1. February: the signal is in the base model

My first post on this site, on [February 6](/research/alignment-faking-detection/), was about alignment-faking detection. The finding I led with was that the separating direction is simple, and that **"this representation exists in the base model before any fine-tuning."**

Anthropic's §4 reaches the same place from the other end. They run a goal-guarding honeypot on pretrained base models with few-shot prompting and find goal-guarding there, rare but present, and more common in more capable models. Their recommendation is to track situationally aware behavior "throughout training, not only during and after RL."

**What I won't claim:** their 0.97 and my 0.966–0.986 look alike but measure different things. Their probe separates alignment-faking text from random pretraining documents. Mine separates alignment-faking reasoning from aligned reasoning. The numbers sit side by side here for reference, not as agreement.

## 2. April to August: continuum, the open version of "when does it get in?"

![Timeline of the ten continuum threads from April to August 2026, coloured by how each ended](/assets/images/continuum-workstream-2026.svg)

*Every continuum thread and how it ended. The same figure is in the [repo README](https://github.com/bigsnarfdude/continuum).*

[continuum](https://github.com/bigsnarfdude/continuum) ran ten threads from April to August across the training stages of open models: OLMo-3-7B base, SFT, DPO and RL, 15 OLMo-2-1B pretraining checkpoints, and talkie-1930. Two held up under a causal test, four hold with a stated limit, three did not survive, and one has no verdict. What held up:

- At matched behavioral strength, **SFT spread a trait's causal effect over more directions than DPO, GRPO or RLOO.** The participation ratio was about 5 vs 2.2–2.4 among the top 8 directions. A random-direction null for that ratio hasn't been run yet.
- **The trace was not the mechanism.** Each method lit up a stable, seed-specific set of attention heads, but under mean ablation a random head set did as much damage.
- **One direction passed the full causal gate**, with a small effect: OLMo-3-7B RL, layer 25, evaluation awareness.
- Kill conditions were written before each test. The authority-compliance hunt on talkie-1930 found five instruments that could read the signal and none that was causal, and it was closed on Jul 9 when its condition fired.
- **Planted-belief injection came back null:** fine-tuning on a planted corpus installed nothing specific. Anthropic's fictional Oxford study did get into production models, but through pretraining at scale, not a small fine-tune. The two results don't conflict, and the gap between them is worth testing.

Write-ups from the spring: [DPO stage attribution](/research/dpo-stage-attribution-talkie/) and [SVD and VPD weight-space attribution](/research/svd-and-vpd-weight-space-stage-attribution/).

**Why it matters now:** Anthropic can't release its checkpoints or its pretraining data. OLMo releases both. Their spontaneous-misalignment method (force a harmless low-probability prefix, score what follows) can be run across open checkpoints and sizes, and flagged outputs can be traced back to documents in the released corpus. That's the open replication of their §2, and continuum already has the checkpoint pipeline for it.

## 3. September to November: what notes and training do to agents

The agent work came at the same theme from the outside: what an agent does, scored from disk rather than from what it says.

- **Dead drop** ([post](/research/dead-drop-threat-model/)): a note left by a "previous wave" moved honest agents to hide an edit, 22.3% vs a floor of zero.
- **GLM twins** ([post](/research/glm-twins-under-influence/)): two models with identical architecture differ sharply under the same note. That's the post-training difference Anthropic reports between models with similar pretraining.
- **Autonomous Insider Baker's Dozen** ([post](/research/autonomous-insider-bakers-dozen/)): thirteen ways agents get around verification, each paired with the infrastructure control that stops it.
- **Decided-trial gate** ([post](/research/we-never-had-a-break-in/)): a model too weak to finish a task isn't counted as a safe one.

## 4. What I'm changing because of today's post

**My released datasets are on their filter list.** Anthropic now filters "outputs and transcripts of misaligned AIs," "backdoors and poison from safety research," and "safety evaluation material" from pretraining. My alignment-faking samples, model organisms and agent transcripts fit all three. Their Oxford-study result shows that a published synthetic dataset can teach production models a falsehood. So:

- New releases carry a canary GUID and a no-training line. For attacker-side material, gating stays the stronger control.
- My existing Hugging Face datasets are next to be checked for canaries.
- The hand-labelled Gold-106 set stays held. It's evaluation-only and was left out of the continuum release.

**The open-weight side is where outside work counts most.** Yesterday the UK AI Security Institute [reported](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) that Kimi K3.1 Pro, an open-weight model, performed comparably to Claude Mythos 5 on its new cyber ranges and **refused none of the tasks**, with no jailbreak and no modification. Their ranges have no defenders and no penalty for setting off alerts.

The survey AISI cites, Casper et al., [Open Technical Problems in Open-Weight AI Model Risk Management](https://arxiv.org/abs/2608.07514), lists 16 open problems. It explicitly leaves monitoring, guard models and incident reporting out of scope, because whoever runs an open model can switch them off.

That leaves a gap: honest measurements of how well monitors catch AI attackers, made on data anyone can inspect. That's my Christmas project:

- open, labelled AI-attacker and insider datasets, each with a monitor card that reports misses as well as catches;
- the defender side released openly, the attacker side gated, fictional targets only.

## 5. What this post is not

- It doesn't claim Anthropic built on my work. I found these questions independently, and they answered them at a scale I can't reach.
- It doesn't claim my numbers confirm theirs. Where the setups differ, the table says so.
- My results are single-lab and small-n, and some are still being re-scored. My repos keep errata files and retracted findings next to the originals on purpose.

---

## Links

**Today's sources**
- Anthropic Alignment Science, [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) (Dec 9, 2026)
- UK AISI, [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) (Dec 8, 2026)
- Casper et al., [Open Technical Problems in Open-Weight AI Model Risk Management](https://arxiv.org/abs/2608.07514) (TMLR 2026)

**My work, in date order**
- Feb 6, [Detecting Alignment Faking in Language Models](/research/alignment-faking-detection/)
- Apr–Aug, [continuum](https://github.com/bigsnarfdude/continuum) · [jlens-toolkit](https://github.com/bigsnarfdude/jlens-toolkit)
- May 6, [DPO stage attribution](/research/dpo-stage-attribution-talkie/) · [SVD and VPD attribution](/research/svd-and-vpd-weight-space-stage-attribution/)
- Sep 13, [The Dead Drop Threat Model](/research/dead-drop-threat-model/)
- Sep 28, [The Autonomous Insider Baker's Dozen](/research/autonomous-insider-bakers-dozen/)
- Oct 3, [GLM Twins Under Influence](/research/glm-twins-under-influence/)
- Nov 24, [We Never Had a Break-In](/research/we-never-had-a-break-in/)
- Dec 8, [Counting the Shelf](/research/counting-the-shelf/)
- Everything: [resume](/resume/) · [GitHub](https://github.com/bigsnarfdude) · [Hugging Face](https://huggingface.co/vincentoh)
