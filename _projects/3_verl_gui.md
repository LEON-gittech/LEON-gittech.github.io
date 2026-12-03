---
layout: page
title: Verl_GUI & BEPA
description: Distributed RL framework for multi-turn VLM GUI agents on veRL and official codebase for BEPA (ACL 2026).
img: assets/img/publication_preview/bepa.png
importance: 3
category: open-source
github: https://github.com/LEON-gittech/Verl_GUI
related_publications: true
---

**Verl_GUI** is a distributed reinforcement learning framework built on top of `veRL` for long-horizon, multi-turn Vision-Language Model (VLM) GUI agents, and serves as the official training codebase for **BEPA** (*From Off-Policy to On-Policy: Enhancing GUI Agents via Bi-level Expert-to-Policy Assimilation*, **ACL 2026**) {% cite wang2026bepa %}.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/bepa.png" title="BEPA two-level assimilation overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of BEPA (Level-1 Self-Rolled Execution and Level-2 Self-Aligned Off-Policy Cache) trained with Verl_GUI.
</div>

### System & Algorithmic Highlights

- **Heterogeneous CPU Rollout / GPU Train Architecture**: Asynchronous task queues supporting large-scale concurrent OS/browser environment sampling.
- **Systems Optimizations**: Offloaded cross-node communication bottlenecks to local computation, resolved rollout-vs-train logprob conditioning mismatches across multi-screenshot history windows, and added parallel environment initialization.
- **SOTA Performance**: Boosted UITARS-1.5-7B on **OSWorld-Verified** from **22.87% → 32.13%** and held-out generalization from **5.74% → 10.30%**.

### Links

- **GitHub**: [LEON-gittech/Verl_GUI](https://github.com/LEON-gittech/Verl_GUI)
- **Project Page**: [leon-gittech.github.io/Verl_GUI](https://leon-gittech.github.io/Verl_GUI/)
- **Model Weights**: [LEONW24/BEPA-7B-S2](https://huggingface.co/LEONW24/BEPA-7B-S2)
- **Paper**: [ACL Anthology](https://aclanthology.org/2026.acl-long.1082/) · [arXiv:2601.05787](https://arxiv.org/abs/2601.05787)
