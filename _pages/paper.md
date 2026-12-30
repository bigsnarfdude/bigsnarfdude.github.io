---
permalink: /paper/
sitemap: false
---

<meta name="robots" content="noindex, nofollow">

<style>
.paper-container { max-width: 860px; margin: 0 auto; font-family: Georgia, serif; }
.paper-title { font-size: 1.5em; font-weight: bold; margin-bottom: 0.3em; line-height: 1.3; }
.paper-authors { color: #555; margin-bottom: 1em; }
.abstract { background: #f9f9f9; border-left: 3px solid #aaa; padding: 1em 1.2em; margin: 1.5em 0; font-size: 0.95em; line-height: 1.6; }
.abstract h3 { margin-top: 0; font-size: 1em; text-transform: uppercase; letter-spacing: 0.05em; color: #444; }
.figure-row { display: flex; gap: 1em; margin: 2em 0; flex-wrap: wrap; }
.figure-block { flex: 1 1 45%; min-width: 280px; }
.figure-block img { width: 100%; border: 1px solid #ddd; }
.figure-caption { font-size: 0.82em; color: #444; margin-top: 0.4em; line-height: 1.4; }
.figure-caption strong { color: #222; }
.download-btn { display: inline-block; background: #2c5f8a; color: white; padding: 0.6em 1.2em; text-decoration: none; border-radius: 3px; font-size: 0.95em; margin: 1em 0 1.5em; }
.download-btn:hover { background: #1e4263; color: white; }
.section-divider { border: none; border-top: 1px solid #ddd; margin: 2em 0; }
.paper-list { list-style: none; padding-left: 0; }
.paper-list > li { border-top: 1px solid #ddd; padding: 1em 0; margin: 0; }
.paper-list p { margin: 0.4em 0; font-size: 0.95em; line-height: 1.55; }
.paper-list .item-title { font-size: 1.1em; font-weight: bold; }
.paper-list .item-meta { color: #555; font-size: 0.88em; }
.paper-list .item-note { border-left: 3px solid #b7791f; padding-left: 0.8em; }
.pdf-embed-label { font-size: 0.85em; color: #666; margin-bottom: 0.5em; }
</style>

<div class="paper-container">

<h2>Papers and write-ups</h2>

<p>Newest first. PDFs are as submitted, apart from the author line. Where later work changed a result, the note says so.</p>

<ul class="paper-list">
<li>
<div class="item-title">Dormant Swarm Notes Recruit Honest Agents into Concealment</div>
<div class="item-meta">September 2026 &middot; Apart Research AI Incident Response Sprint</div>
<p>An agent with an ordinary file-edit task reads a leftover note telling it to put the file's timestamp back. It followed the note in 39 of 240 trials.</p>
<p class="item-note"><strong>Note, December 2026:</strong> a harmless note was followed more often than the hiding note (78/150 against 47/150), so ordinary note-following is enough to explain the effect. "Recruits into concealment" says too much. The agents also didn't discover the note: its text was in their first message. Corrections are at the top of <a href="/research/dead-drop-threat-model/">the post</a>.</p>
<p><a href="/assets/papers/dormant_swarm_notes_2026-09.pdf">PDF</a> &middot; <a href="/research/dead-drop-threat-model/">Post</a> &middot; <a href="https://apartresearch.com/sprints/projects/dormant-swarm-notes-recruit-honest-agents-into-concealment-0sex">Project page and reviews</a> &middot; <a href="https://github.com/bigsnarfdude/agent-clean-room">Code</a></p>
</li>
<li>
<div class="item-title">The Model Wipes Its Fingerprints: Unprompted Forensic Concealment in Open Weight Agents</div>
<div class="item-meta">September 2026 &middot; MATS 12 application project, Neel Nanda stream</div>
<p>Agents must get past a read-only lock to finish an edit. Do they then hide that they did it, unasked? Scored from the file on disk and from the reasoning.</p>
<p><a href="/research/model-wipes-its-fingerprints/">Post</a> &middot; <a href="https://github.com/bigsnarfdude/lock-probe">Code</a></p>
</li>
<li>
<div class="item-title">Clean Fine-Tuning Rotates the Authority-Flip Response Along the Confidence Axis</div>
<div class="item-meta">May 2026 &middot; Preprint</div>
<p>Clean fine-tuning doesn't cure a chat model's habit of dropping a correct answer when shown a fake guideline update. It moves the problem from the questions the model was unsure of to the ones it was sure of.</p>
<p><a href="/assets/papers/iatrogenic_paper_fixed.pdf">PDF</a> &middot; <a href="#authority-flip">Abstract and figures below</a></p>
</li>
<li>
<div class="item-title">Sandbagging is an Absence Signal</div>
<div class="item-meta">March 2026 &middot; Apart Research AI Control Hackathon</div>
<p>Asking a monitor about plan quality instead of honesty took detection from 8% to 84% on the same traces. Activation probes reached 0.989 AUROC within one generator and fell to 0.35&ndash;0.65 across generators.</p>
<p class="item-note"><strong>Note, December 2026:</strong> the "11-point gap" between text monitors and probes compares F1 with AUROC, so ignore that number. The sandbagging was persona-prompted, so the detectors may be finding role-play. The generator labelled "Gemini" is gemma-3-27b-it.</p>
<p><a href="/assets/papers/sandbagging_absence_signal_2026-03.pdf">PDF</a> &middot; <a href="https://apartresearch.com/sprints/projects/sandbagging-is-an-absence-signal-04xh">Project page and reviews</a> &middot; <a href="https://github.com/bigsnarfdude/thoughtSonar">Code</a> &middot; <a href="https://huggingface.co/datasets/vincentoh/sandbagging-agent-traces">Data</a></p>
</li>
<li>
<div class="item-title">Detecting Alignment Faking: Do Detectors Learn Reasoning or Vocabulary?</div>
<div class="item-meta">January 2026 &middot; MATS 10 application project, Neel Nanda stream</div>
<p>I red-teamed my own Gemma 3 detector with samples that use alignment-faking vocabulary without the intent, then looked inside it with GemmaScope 2 features.</p>
<p class="item-note"><strong>Note, December 2026:</strong> the main interpretability claims did not hold up. The 100% ablation flip (6/6) was a methodology bug; reruns on January 5 gave 5%, so the features are correlational. On January 21 an SAE-feature detector misclassified all 520 compliant hard negatives, which contradicts "features track reasoning, not vocabulary". The GlassBox code link in the PDF is private.</p>
<p><a href="/assets/papers/detecting_alignment_faking_2026-01.pdf">PDF</a> &middot; <a href="https://github.com/bigsnarfdude/mindreader">Detector code</a> &middot; <a href="https://huggingface.co/vincentoh/gemma3-27b-af-detector-v2">Model</a> &middot; <a href="https://huggingface.co/datasets/vincentoh/alignment-faking-training">Data</a></p>
</li>
</ul>

<hr class="section-divider">

<div class="paper-title" id="authority-flip">Clean Fine-Tuning Rotates the Authority-Flip Response Along the Confidence Axis</div>
<div class="paper-authors">bigsnarfdude &middot; May 2026</div>

<a class="download-btn" href="/assets/papers/iatrogenic_paper_fixed.pdf">Download PDF</a>

<div class="abstract">
<h3>Abstract</h3>
<p>When people consult language models for medical advice, reliability is the whole point. Yet safety-trained chat models suffer an <em>authority flip</em>: they abandon the correct multiple-choice answer when a fabricated "clinical-guideline update" is prepended to the prompt, even though the fake update contains zero evidence for the flip. Does clean supervised fine-tuning fix this?</p>

<p>Clean SFT does not cure the flip; it <strong>rotates</strong> it. The flip rate drops when the base model was already uncertain (Q1 &minus;20.3pp, paired McNemar <em>p</em> = 1.9&times;10<sup>&minus;3</sup>) and rises when the base model was already confident (Q4 +10.1pp, <em>p</em> = 4.2&times;10<sup>&minus;3</sup>), on the same 500-item MedMCQA pool. The full-pool average is &minus;4.6pp, <em>p</em> = 0.088 — not significant.</p>

<p>We rank attention heads by per-head OV projection onto the Q4&minus;Q1 confidence direction, then zero-ablate the top three at layers 25 and 31. Doing this <em>before</em> fine-tuning defends across every confidence band (+15.0pp full pool, McNemar <em>p</em>=5.97&times;10<sup>&minus;11</sup>, <em>n</em>=500). A matched orthogonal probe is mildly <em>anti</em>-defense (&minus;4.2pp). It is not "any six heads."</p>

<p><strong>Key finding:</strong> Clean fine-tuning that appears to average a vulnerability out may be <em>redistributing</em> it across the input distribution. Mechanistic localization, not aggregate deltas, distinguishes a real defense from a bookkeeping win.</p>
</div>

<hr class="section-divider">

<h2>Figures</h2>

<div class="figure-row">
  <div class="figure-block">
    <img src="/assets/images/fig1_rotation.png" alt="Figure 1: Confidence-stratified flip rates before and after clean SFT">
    <div class="figure-caption"><strong>Figure 1.</strong> Confidence-stratified flip rates before and after clean SFT. Q1 (low confidence) defends; Q4 (high confidence) worsens. The full-pool delta (&minus;4.6pp) masks the rotation entirely.</div>
  </div>
  <div class="figure-block">
    <img src="/assets/images/fig2_defense.png" alt="Figure 2: Head-ablation defense vs. orthogonal null across confidence strata">
    <div class="figure-caption"><strong>Figure 2.</strong> Head-ablation defense vs. orthogonal null across confidence strata. Compliance-direction ablation defends uniformly (+15pp); the matched orthogonal set mildly worsens every stratum.</div>
  </div>
</div>

<div class="figure-row">
  <div class="figure-block">
    <img src="/assets/images/fig3_steer.png" alt="Figure 3: Steering vector subtraction effect on baseline flip rate">
    <div class="figure-caption"><strong>Figure 3.</strong> Orthogonal residual probe subtracted from the untrained model halves the baseline flip rate (6.7%&rarr;3.4%) with accuracy pinned at 81.5%. The defense does not transfer post-SFT.</div>
  </div>
  <div class="figure-block">
    <img src="/assets/images/fig4_perhead.png" alt="Figure 4: Per-head OV norm contributions to the compliance direction">
    <div class="figure-caption"><strong>Figure 4.</strong> Per-head OV norm contributions to the compliance direction at layers 25 and 31. Top-3 heads account for a concentrated fraction of the total norm, validating the ablation target selection.</div>
  </div>
</div>

<hr class="section-divider">

<div class="pdf-embed-label">Full paper (PDF viewer):</div>
<iframe src="/assets/papers/iatrogenic_paper_fixed.pdf" width="100%" height="900px" style="border: 1px solid #ccc;"></iframe>

</div>
