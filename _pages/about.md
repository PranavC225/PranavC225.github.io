---
permalink: /
title: "Pranav Chandode"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm a Machine Learning / AI engineer. I completed an MSc in Statistics & Machine Learning at Linköping University in June 2026, and I build LLM and computer-vision systems that come with a way to tell whether they actually work.

**What I do:**
- **Generative AI & agentic systems:** multi-agent RAG routed through LangGraph state machines, vector search over Qdrant and ChromaDB, shipped as full-stack apps on cloud infrastructure.
- **Measuring what I build:** my [RAG ablation study](/portfolio/rag-ablation/) scores pipeline variants against a ground-truth QA set with BERTScore and ROUGE. It found that retrieving *more* context degraded every metric at the chunk size I was using, the opposite of the intuition I started with.
- **Computer vision:** YOLO-based detection and tracking, carried from R&D through to deployment.
- **Classical ML & deep learning:** interpretable models across the range, from regression through fine-tuned pretrained networks.

**Recent work:**
- **Master's thesis @ PostNord** *(Jan – Jul 2026)*. Reframed parcel dwell-time prediction as a survival-analysis problem across a network of ~6,000 parcel lockers and ~12M annual deliveries, benchmarking models and ranking features against a target of raising locker utilisation from 1.25× to 2.25×.
- **AI Intern @ TCS Sverige** *(Jul 2025 – Jun 2026)*. AI GTM Nordics: built four Copilot agents automating workflows across five departments, co-designed an AI maturity assessment framework spanning seven business domains, and deployed an AI-assisted SDLC framework at TCS Pace Studio.

Hackathons
======
Six hackathons in 2026, one podium finish. Each build is a working prototype with a write-up of how it works and how well it works, limits included.

- **[Quality Detective](/portfolio/quality-detective/)** · *Diggibyte x Databricks Business Value Hackathon*. A Databricks app that finds the recurring quality problems costing a plant the most, proves the root cause, puts a SEK figure on each, and drafts a fix a person approves. Caught all three planted problems in a hidden evaluation. I built the pipeline, the models and the app.
- **[Phish Detonator](/portfolio/phish-detonator/)** · *Vultr Agent Runtime Hackathon*. An agent opens suspicious links in disposable gVisor sandboxes, asks a person before submitting a decoy login, and blocks phishing links with evidence that code verifies. I built the sandboxes, VM infrastructure and orchestrator.
- **[Glass](/portfolio/ahlsell-glass/)** · *Ahlsell and Microsoft AI Blueprint Hackathon*, **third place**. Suggests an Ahlsell article for each tender line, explains the match, and flags the lines a specialist must decide. I led the team.
- **[Uniplay Swedish Explorer](/portfolio/uniplay-swedish-explorer/)** · *Uniplay Hackathon*. Mobile-first browser game for learning everyday Swedish on a Stockholm map. I built the ICA store and the multiplayer quick-chat.
- **[VetClaim Assist](/portfolio/vetclaim-assist/)** · *Vivicta hackathon, Folksam challenge*. Underwriting support for pet insurance: the AI reads veterinary records, a rules engine proposes reservations, and a person signs.
- **[TrustSpan](/portfolio/trustspan/)** · *Longevity x AI Hackathon Stockholm*. Rates how deep the evidence behind a longevity claim goes, using deterministic rules over real publications and clinical trials, with an AI summary that explains the rating but never sets it.

**Research:**
- **[SELLMA Swedish routing](/portfolio/sellma-swedish-routing/)**: pre-registered test of whether one rank-1 weight edit can make a small model reply in Swedish to Swedish prompts only, with random-direction controls and confidence intervals. A negative result, reported as one.

[All projects →](/portfolio/)

**Research interests:** Responsible AI · AI governance and observability · deep learning · computer vision · autonomous driving · robotics

---

*Based in Stockholm. Open to ML / AI / Data Engineering roles. [CV](/cv/) · [pranav.chandode@gmail.com](mailto:pranav.chandode@gmail.com).*
