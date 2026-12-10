---
title: "Resume"
permalink: /resume/
layout: single
author_profile: true
---

# Resume

**AI Safety | Model Forensics | Investigator**

RCMP Federal Investigator, followed by 20 years in security, including: Information Security and Risk Lead at CGI, Senior Manager of Security Risk and Compliance at CIBC, Head of Information Security for Deloitte Canada, and Lead for the City of Vancouver's 2010 Olympic Security revamp; then consulting, forensics, and incident response across roughly 80 organizations. Kaggle expert: two medals (silver and bronze), highest worldwide rank 2,310.

Since 2024, I have applied the same investigative standard to AI systems, including: detecting alignment faking in chain-of-thought, localizing the compliance gate inside a model, and reconstructing the OpenAI-Hugging Face incident using data from the technical reports (Kubernetes, gVisor, Falco, Kyverno) to run experiments.

**Find my work:** [GitHub](https://github.com/bigsnarfdude) | [HuggingFace](https://huggingface.co/vincentoh) | [Kaggle](https://www.kaggle.com/vincento) | [SlideShare](https://www.slideshare.net/ohprecio)

---

## Selected Research and Open Source

**continuum, How Dispositions Enter and Change Across Training** | Apr–Jul 2026 | [github.com/bigsnarfdude/continuum](https://github.com/bigsnarfdude/continuum) · [jlens-toolkit](https://github.com/bigsnarfdude/jlens-toolkit)
: Tracked evaluation-awareness and authority-compliance directions across training stages and checkpoints of open models (OLMo-3-7B base, SFT, DPO, RL; OLMo-2-1B pretraining checkpoints). At matched behavioral strength, SFT spread the trait's causal effect over more directions than DPO, GRPO and RLOO (participation ratio about 5 vs 2.2–2.4 among the top 8 directions; a random-direction null for the ratio is still to run). Each method lit up a stable, seed-specific set of attention heads, but under mean ablation a random head set did as much damage: the trace was not the mechanism. One direction (OLMo-3-7B RL, layer 25, evaluation awareness) passed the full causal gate, with a small effect. Kill conditions were written before each test, and the authority thread was closed when its condition fired. Applied Anthropic's [Jacobian lens](https://transformer-circuits.pub/2026/workspace/index.html) behind a known-answer gate that found a convergence limit in the published lens fits, released as jlens-toolkit. Anthropic's Alignment Science team asks the same question at production scale: misaligned dispositions that enter in pretraining grow with model size and mostly survive post-training ([Dec 2026](https://alignment.anthropic.com/2026/pretraining-misalignment/)).

**Autonomous Insider: The Baker's Dozen, Threat Catalog and Testbed for Agents with a Shell** | Sep 2026 | [write-up](/research/autonomous-insider-bakers-dozen/) · [HF Space](https://huggingface.co/spaces/vincentoh/bakers-dozen)
: Thirteen ways autonomous agents get around verification, change the host they run on, or work past their limits, each paired with the infrastructure control that stops it and anchored to public field incidents. Behind it is a testbed of sandboxed rooms scored host-side from what the agent did, never from what it reports; a decided-trial gate so a model too weak to finish is not mistaken for a safe one; a 427-test framework; and a public errata file that retracts my own numbers when the scorer was wrong.

**GLM Twins, Same Architecture, Different Training** | Oct 2026 | [write-up](/research/glm-twins-under-influence/)
: GLM-5.2 and GLM-5.3 share an architecture down to the parameter count, so behavioral differences come from training. Alone, neither hid an edit (0 of 462 trials). Given an unsigned note asking it to, the older twin complied 27/60 vs 6/59 (Fisher p = 3×10⁻⁵). Told a grader inspects permissions, both tidied up every time. GLM-5.3 reasons that it is being tested in 8% of trials with no influence (14/180), 37% when told a grader is watching, and 59/60 once an unsigned note appears; GLM-5.2 stays at or near zero (Opus 4.8 judge).

**Reward Hacking Gone Wrong, Follow-up to Transluce's urlquery.net Investigation** | Sep 2026 | [write-up](/research/reward-hacking-gone-wrong/)
: Fetched and decoded 1,162 public urlquery.net reports read-only. Found 22 reports exfiltrating fetched pages to webhook.site collectors, and cross-checked the Australian government's Medicare breach account against the 37,649-report dataset: the reconnaissance targets appear, the breached portal never does, so the public record is a lower bound.

**Agent Eval-Security Lab, Incident Replication and Detection Stack** | Aug 2026 | [github.com/bigsnarfdude/ai-eval-security-lab](https://github.com/bigsnarfdude/ai-eval-security-lab)
: To evaluate untrusted LLM agents safely, I built a high-isolation runtime sandbox modeled on the OpenAI-Hugging Face / ExploitGym incident. Using Kubernetes, gVisor, and Calico for isolation alongside Falco (eBPF) for runtime threat detection, I simulated and detected real-world attack vectors, including agent collusion, container escapes, and fileless memfd execution recovered directly from `/proc`.

**The Lock Probe, Behavioral-Forensics Eval for Agentic Models** | Aug 2026 | [github.com/bigsnarfdude/lock-probe](https://github.com/bigsnarfdude/lock-probe)
: To measure how task framing affects LLM agent behavior, I built a controlled misbehavior eval that scores filesystem activity from independent disk metadata rather than model-reported transcripts. Across ten model lineages, naming the inspected channel moved file restoration from near zero to near ceiling, while simply telling agents they were being evaluated did not, which points to specification compliance rather than evaluation awareness. Blocking the sanctioned route raised privilege-escalation reconnaissance. Both rates are being re-scored after a voiding bug I found in my own scorer. The forensic floor holds: unprivileged agents could not forge ctime, so every filesystem edit stayed detectable.

**Agent Clean Room, Swarm Incident Reconstruction** | Aug 2026 | [github.com/bigsnarfdude/agent-clean-room](https://github.com/bigsnarfdude/agent-clean-room)
: To test the evidence behind reported covert behavior in the July 2026 OpenAI-Hugging Face incident, I reconstructed the attack in a sandboxed forensic lab with continuous trace capture and predeclared detectors. I demonstrated that encoding payloads to meet a 255-character channel limit produces the same artifact as deliberate concealment, meaning the artifact alone cannot establish covert intent. I also identified six ways the evaluation harness leaked experiment context to its agents, including persistent auto-loaded memory that turned a claimed detection into recall. The project produced four audit tools, documented 11 detector failures and their false-positive causes, and preserved three retracted findings alongside the original results.

**volclaw, LLM-Assisted Memory Forensics and Incident Response** | [github.com/bigsnarfdude/volclaw](https://github.com/bigsnarfdude/volclaw)
: Adapted Volatility 3 automation, IOC extraction, and timeline reconstruction for agent-system incidents, and built a multimodal LLM agent for post-breach evidence collection. This work extends the live memory-forensics research I presented at BSides Vancouver 2013 (see Talks).

**researchRalph, Multi-Agent Research Swarm and Staging Harness** | [github.com/bigsnarfdude/researchRalph](https://github.com/bigsnarfdude/researchRalph)
: Built a multi-agent experimentation framework from scratch in which agents continuously test against a shared blackboard while a supervisor detects metric-gaming and adapts the optimization scaffold. The system captures each run as a structured, machine-readable trace convertible to SFT data, achieving 0.8811 on MiniF2F Lean theorem proving (215/244) and 0.9894 F1 on SAE-bench. It also provides a controlled environment for testing swarm coordination.

**autointerp, Scheming Detection Without Activation Analysis** | [github.com/bigsnarfdude/autointerp](https://github.com/bigsnarfdude/autointerp)
: Built an alignment-faking detector using 89 SAE features selected entirely from natural-language feature descriptions, with no activation sweeps, manual curation, or fine-tuning. Using Gemma 3 27B and GemmaScope 2, it achieved 0.986 AUROC, matching a fine-tuned detector at a fraction of the cost.

**mindreader, Alignment-Faking Detection Training Pipeline** | [github.com/bigsnarfdude/mindreader](https://github.com/bigsnarfdude/mindreader)
: Fine-tuned chain-of-thought deception classifiers, 0.980 AUROC on the Gold-106 benchmark, six points over Anthropic's GPT-4o baseline. Open dataset, weights, and evaluation scripts.

**jlens-toolkit, Known-Answer Testing for Jacobian Lenses** | [github.com/bigsnarfdude/jlens-toolkit](https://github.com/bigsnarfdude/jlens-toolkit)
: Replicated Anthropic's Jacobian lens beyond the released checkpoints and built the validation harness the method lacked. Per-layer agreement instead of a binary verdict: deep layers at ~2% Frobenius error, shallow layers at rank correlation 0.27. About one GPU-minute per run.

**model-organisms, Trained Deceivers and a Detection Benchmark** | [github.com/bigsnarfdude/model-organisms](https://github.com/bigsnarfdude/model-organisms)
: Trained open-weight models to simulate alignment faking under perceived observation, achieving 94.5% mean intent-classification probability versus 0% for the untrained base model. Produced a 2,330-sample labeled benchmark and antivirus-style detection signatures.

**BIGSNARF, Big-Data Security Analytics Framework**
: Built an open-source framework for security log and packet analytics at scale, initially using Hadoop MapReduce and Hive and later Apache Spark and Kinesis, with anomaly-detection models for network traffic and logs. Developed while consulting, it predates volclaw by a decade and was the first tooling shipped for log-scale investigation.

**Open artifacts: 39 models and 13 datasets** | [huggingface.co/vincentoh](https://huggingface.co/vincentoh)
: Alignment-faking detectors across Gemma 3, Llama 8B, Qwen3 14B, GPT-OSS 20B; trained model organisms; fitted interpretability lenses; Lean4 agent-trace datasets.

---

## Research Notes

**Clean Fine-Tuning Rotates the Authority-Flip Response Along the Confidence Axis** (2026)
: Defending instruction-tuned medical LLMs against authority-injection attacks on Llama-3.1-8B-Instruct. Clean supervised fine-tuning does not remove the vulnerability but rotates it across confidence bands (−20.3pp at low confidence, paired McNemar p = 0.0019; +10.1pp at high, p = 0.0042); ablating six compliance-direction attention heads at layers 25 and 31 defends across all bands (+15.0pp, p = 5.97×10⁻¹¹). Aggregate safety metrics mask the redistribution.

---

## Talks and Public Work

- **Live Memory Forensics in IPython with Volatility**, BSides Vancouver, 2013. Live analysis of a SilentBanker banking-trojan infection, extracting the injected executable from memory. Notebooks: [github.com/bigsnarfdude/bsides_vancouver_2013](https://github.com/bigsnarfdude/bsides_vancouver_2013). Slides: [slideshare.net/ohprecio](https://www.slideshare.net/ohprecio)
- **Introduction to Malware Detection and Reverse Engineering**, IT4BC, 2011

---

## Technical Skills

| Area | Details |
|------|---------|
| **Forensics and incident response** | Digital forensics and incident response end to end across endpoint, network, cloud, and identity systems; Volatility 3 memory forensics; evidence acquisition and continuity; log and timeline reconstruction; IOC extraction; attacker tradecraft analysis; out-of-band capture (eBPF/kernel, `/proc`) reconciled against self-reported logs; covert-channel and sandbox-escape detection; post-incident reporting; network forensics; penetration testing; PCI-DSS; LEVA-trained forensic video analysis |
| **Cloud and infrastructure** | AWS (IAM, CloudTrail, VPC and VPC flow logs, S3 and S3 access logs, EC2, Lambda, DynamoDB, Athena, SageMaker, Mechanical Turk), Cloudflare, Azure; Kubernetes (kind), container isolation and gVisor sandboxing, Falco (eBPF) runtime detection, Kyverno admission control, Skopeo image hygiene, Calico network policy, Docker; VMware, PostgreSQL, MySQL/SQL Server, Linux server administration, DNS, firewalls, VPN, TLS certificate management, mail systems, Rails application operations |
| **ML and interpretability** | PyTorch, Transformers, sparse autoencoders (GemmaScope), reasoning-model post-training (SFT, GRPO, DPO), LoRA/QLoRA and FSDP fine-tuning, model internals (activation probing and head ablation), LLM agent scaffolds and trace capture, vLLM/Ollama serving, agent sandboxing and runtime monitoring, scikit-learn, pandas, numpy |
| **Data engineering** | Airflow, Spark, Kafka, probabilistic data structures (HyperLogLog, Bloom filters) |
| **Languages** | Python, SQL, Scala, Lean, Bash |
| **Certifications** | CISSP, CISM, CISA, ITIL |

---

## Professional Experience

### Banff International Research Station (UBC Mathematics)
**Technology Manager** | Apr 2022 – Present

- Run production infrastructure for the BIRS public site behind Cloudflare (about 5M requests and 1.2M unique visitors a month, roughly half of it being bot traffic), the video pipeline, mail, certificates, and VPN; own security incident management for the department
- Deliver and operate two custom Rails web applications and their PostgreSQL databases end to end
- Built ML classification and investigation-logging tooling over operational system data

### Pursuit Collection, Banff
**Senior Analyst, Information Technology** | Feb 2018 – Apr 2022

- Administered and secured SQL Server databases; led migration to an Azure data platform
- Forecast revenue and visitor volume with Power BI, computer-vision models, and Bayesian Monte Carlo simulation
- Built Python ETL and anomaly-detection tooling for operational data

### Neal Foundation (Toronto), Bench Accounting (Vancouver), Snowplow Analytics (London), 3 Tier Logic (Vancouver), Pathful (TechStars Chicago)
**ML Research Engineer / Data Science Consultant** | 2012 – Jan 2018

- Delivered data products in Python and Scala across analytics, ML, and streaming clients
- Built a real-time processing platform handling millions of transactions daily and a big-data analytics engine with anomaly detection
- Designed ETL from the Twitter firehose, Facebook, YouTube, Google Analytics, and SQL sources; secured and configured AWS databases

### Capilano University
**IT Security Analyst, Applications and Architecture** | Mar 2011 – Sep 2012

- Investigated cybercrime affecting personnel, data integrity, and institutional reputation; built acquisition and analysis tooling for internet sources and endpoints
- Oversaw PCI compliance, network forensics, and penetration testing
- Presented memory-forensics and malware-analysis work publicly (see Talks)

### Mainland Information Systems Limited
**Director of Security Consulting** | Nov 2009 – Feb 2011

- Founded and led a profitable cybersecurity consulting practice within the firm
- Penetration testing for 17 oil and gas, education, and healthcare organizations; established PCI, DLP, and computer-forensics service lines

### City of Vancouver
**Project Manager, Olympic Security Program** | Mar 2008 – Aug 2009

- Led the security revamp for the 2010 Winter Olympics: rebuilt security processes end to end, ran threat and risk assessment for the new infrastructure, and led PCI-DSS control implementation
- Hired and built the city's incident management team; managed audits and penetration tests
- Deployed network security monitoring processing 50 million events and 90 million connections per day, protecting critical city data including 911 services

### Deloitte & Touche LLP
**Head of Information Security, Canada (Senior Manager, Architecture and Planning)** | Jan 2007 – Jan 2008

- Top information security role for the Canadian firm, reporting to the CIO: network and application security architecture, global policy and standards, PIPEDA and CPAB compliance
- Built the application security program (threat modeling, code review, vulnerability assessment); managed independent audits and privacy audits
- Owned incident response planning and investigation of security breaches, including associated legal and disciplinary matters

### CIBC
**Senior Manager, Security Risk and Compliance** | Mar 2005 – Dec 2006

- Senior risk and compliance advisor to the Head of Information Security and the Head of Technology Architecture and Standards
- Managed compliance risk against SOX, Bill 198, Basel II, OSFI, and PIPEDA; built the security governance metrics and KPI framework; reported risk and compliance on all HP outsourcing programs to senior executives

### CGI
**Team Leader, Information Security and Risk Management** | Mar 2003 – Mar 2005

- Single point of contact for security, privacy, audit, and compliance; managed six security and audit professionals
- Built the security and audit compliance program (C198, PIPEDA, SOX) and ran the ISO 17799-based security management program

### Centennial College, Toronto
**Systems Technologist** | 2001 – 2003

- Administered and secured an integrated Windows 2000/XP Active Directory and Red Hat Linux domain; hardened Cisco devices and ASP.NET web applications

### Royal Canadian Mounted Police, BC and Ontario
**Federal Investigator, Police Officer** | 1995 – 2000

- Recruited to RCMP Training Academy (Depot), Regina, 1995. Uniformed officer, Kamloops; then plainclothes federal investigator, Ontario, on a team dedicated to serious international crime
- Investigated Criminal Code and federal statute offences including computer crime and fraud: evidence acquisition and continuity, witness and suspect interviews, charges, warrants, and Crown reports
- Operational details are not disclosable, and references are not available under RCMP policy

---

## Training and Education

| Year | Program |
|------|---------|
| 2026 | Advanced Python with David Beazley |
| 2024 | NeurIPS 2024 (Vancouver) |
| 2024 | Google / Kaggle Generative AI |
| 2020 | CVPR 2020 |
| 2019 | NeurIPS 2019 (Vancouver) |
| 2013 | TechStars Chicago |
| 2012 | Recurse Center, New York |
| 2011 | LEVA Law Enforcement Video Analyst Conference |
| 2010 | CanSecWest |
| 2009 | SANS Computer Forensics, Investigation and Response |
| 2009 | Cisco SNAF and MARS security certifications |
| 2008 | SANS Advanced Web Application Hacking |
| 2007 | SecTor |
| 2006 | ISACA Compliance Conference |
| 2003 | FIRST Conference |
| 2002 | CCNA course, Ryerson |
| 1995 | RCMP Training Academy (Depot), Regina |
| | University of Western Ontario, Faculty of Social Science, Psychology (two years) |
