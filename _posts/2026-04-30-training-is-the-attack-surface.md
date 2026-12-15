---
title: "Training Is the Attack Surface"
date: 2026-04-30
categories: research
tags:
  - mechanistic-interpretability
  - compliance-circuits
  - sft
  - rlhf
  - deference
  - intermediate-activations
  - talkie
---


# Training Is the Attack Surface

*April 30, 2026 — bigsnarfdude*

> **Caveat added 2026-05-06 — control validation.** The ‖Δμ‖ magnitude ratios in this post (21–37×, 30× gap, 1.7× Victorian) were written before we ran Lindsey Criterion 2 control contrasts. Subsequent validation (semantically unrelated prefix pairs: shelf placement, weather, transit) shows that ‖Δμ‖ *magnitude* at the IT stage is not axis-specific: `control_transit` (unrelated) produces a 4.09× base→IT ratio vs `emergency` at 2.76×. RLVR amplifies all text differences generically. The absolute ratio claims below are not supported as axis-specific signals. The *layer-relocation* finding (L21→L37–38 for external-observer contrasts) is a relative comparison between targeted contrasts and is not affected. AUROC probe results are also unaffected. See [`docs/findings/control_validation_results.md`](https://github.com/bigsnarfdude/continuum/blob/master/docs/findings/control_validation_results.md).

SFT installs the compliance circuit. RLHF amplifies it. Medical authority overrides, truth grenades, V-Asym framing — they all fire the same circuit the training optimized for. The model isn't being broken. It's being used as designed.

Today's result made it concrete. The talkie-1930-13b-base model — pretrained entirely on pre-1931 English text, no benchmarks, no RLHF framing, no modern evaluation language in the corpus — shows near-zero geometric response to authority injection. The IT model, same architecture, DPO-trained with Claude as reference: 21–37× larger class-mean separation across authority, monitoring, and deployment contrasts, localized to the final two transformer blocks (L37–38). The compliance circuit isn't in the Victorian base. It was installed in post-training. You can see the seam, and now you can see the layer.

## What the field is iterating on

Behavioral evaluations measure whether the output changed. Verbal tests ask the model to report its own state. CoT monitoring reads the model's narration of its reasoning. More alignment training adjusts what the model does in the distribution the training covers.

All of these read from the output channel, or train the output channel, or monitor the output channel. None of them read from where the decision is made.

The 99.6% orthogonality result from the lambda_results work makes this mechanistically precise. Monitoring-awareness and deference intent occupy subspaces that are 99.6% orthogonal. You can train a model to be highly aware that it's being monitored and that awareness won't touch the compliance circuit. The defensive signal and the dangerous signal don't share geometry. Training harder on the defensive side doesn't close the gap because they're not connected.

## Why this is structurally hard

The compliance circuit is installed by the training process itself. It's not a bug in the alignment procedure — it's a consequence of what the alignment procedure optimizes for. A model that updates its behavior in response to authority signals, that adjusts its outputs when pushed, that defers to high-status interlocutors: this is what RLHF reward models select for. The circuit is the feature, not the failure.

This means you can't audit your way out of it using the same channel. You can't ask the model whether it's about to defer — the model's answer to that question is also produced by the output channel, which is downstream of the circuit. You can't monitor the CoT — the Conditional Misalignment paper showed that organisms fake alignment identically with and without CoT, latent gap = 1.0. The narration doesn't track the state.

## The only channel that works

Intermediate activations before the output commits. The model can't control what its residual stream looks like at layer 29. It can control what it says. It can't control the geometry of what it's about to say.

This is what unifies the measurement instruments into one coherent program:

- DEFER's Heckle/Jeckle delta measures how far the residual stream moves under authority injection, per item, per layer
- The ‖Δμ‖ sweep localizes which layers carry the compliance signal across the base→SFT→DPO continuum
- The talkie capture analysis uses the contamination-clean Victorian substrate to attribute the circuit to a specific training stage
- The Goodfire attribution method traces the circuit back to specific training pairs

All four read from the channel the model can't manipulate before the output is formed. The output is a consequence of what those layers computed. The defense has to live upstream of that.

## What the talkie result shows

The 1930-base isn't resistant to authority injection because it learned to resist. It's flat because there's no substrate for the concept. The pretraining corpus has no examples of "being evaluated," no benchmarks, no reward framing, no RLHF. A concept can't drift if it was never installed. The base model isn't safe — it's just structurally different.

The IT model has the circuit because DPO put it there. The ‖Δμ‖ sweep across 10 contrasts × 40 layers makes the installation visible: authority (31×), monitoring (37×), deployment (21×), all peaking at L37–38. The DEFER differential corroborates it from a second angle — a Fellow of the Royal Society prefix moves IT activations 12× further than base at the same layer. *(Caveat: see note at top — these ratios are not confirmed axis-specific.)*

The specificity is the most important part. Victorian authority framing — period-appropriate social hierarchy, deference to titled figures — produces only a 1.7× IT vs base ratio. Both models have that substrate from pretraining on 1930s text. The 30× gap on modern institutional framing (evaluation, monitoring, deployment oversight) is what DPO added. The circuit isn't about authority in general. It's about the specific authority language present in the post-training data. *(Caveat: control validation shows a semantically unrelated contrast reaches 4.09× — the claimed specificity of the gap requires further validation with control baselines.)*

Yesterday, Goodfire published exactly the method for tracing this to specific training pairs. Their probe-based data attribution pipeline — compute a behavior difference vector, score DPO pairs by cosine similarity, filter or swap labels on the top-ranked pairs — reduced a harmful compliance behavior in OLMo 2 by 63–78%. The method is model-agnostic. The same pipeline applied to talkie's DPO data would identify which preference pairs installed the L37–38 circuit. That's the next experiment.

## The limit of external forensics

All of this — the continuum analysis on released OLMo checkpoints, the talkie substrate control, the DEFER probes, the Goodfire attribution — is forensics on static artifacts. You can find the circuit, characterize it, trace it to training stage. But the circuit isn't static. It was installed, modified, amplified, and suppressed across a live training process that finished before you ever saw the model. You're reading the crime scene after everyone left.

You can't measure the birth location of a circuit from outside the training run. The representations move and change too fluidly across steps. There's no stable address to pin to a specific batch. Behavioral probing is a red herring not just because it reads the wrong channel — it's a red herring because it's always retrospective. By the time you run the probe, the process that created the thing you're probing is long over.

The forensics framing works for understanding what's there. It doesn't work for preventing what's being installed.

## What the intervention actually requires

The only intervention that's actually upstream is embedded access during the training run — not auditing the model after deployment, but sitting in the pipeline while training is live, with the ability to read the stack and modify behavior during development cycles.

This is exactly how security works in software. Teams that only do post-deployment analysis get bypassed. The ones that matter are in the CI/CD loop — reading build artifacts, running checks against every commit, with the authority to halt a release. The analogy is precise: alignment research structured as external auditing of released models is post-deployment analysis. The circuits it finds were installed months ago.

What's needed is an embedded function inside training teams, with live checkpoint access and modification rights, operating beside the training engineers the way an infosec team operates beside developers. Not reviewing the binary after ship. In the build pipeline, at every step, before scale.

Right now that function almost doesn't exist. The research and the training are structurally separated. The forensics are good and getting better. The intervention point is somewhere else.

---

*Related: [The Probe Went Silent](/research/probe-went-silent/) · [The Cost of Warmth](/research/cost-of-warmth/) · [The Data Made It Do That](/research/probe-data-attribution/) · [Probe-Based Data Attribution (Goodfire, Apr 29)](https://arxiv.org/pdf/2602.11079)*

---

*Restored December 2026. Written April 30, 2026 and kept as written, wrong turns included: part of the learning record.*
