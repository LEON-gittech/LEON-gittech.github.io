---
layout: page
title: MiniMax-M4 (Computer-Use & Browser RL)
description: Large-scale simulated environments, high-concurrency RL rollout Env Host cluster, and automated Browser-use task synthesis powering MiniMax-M4 to 80.0 on OSWorld v2.1.
img: assets/img/publication_preview/minimax-m4.jpg
importance: 0
category: research
github: https://github.com/MiniMax-AI/MiniMax-M4
related_publications: true
---

Across the **MiniMax M3.1-Flash to M4** development cycle, I contributed to the **Computer-Use & Browser Reinforcement Learning** stack of **MiniMax-M4** {% cite minimax2026m4 %}—an open-weight, natively multimodal Mixture-of-Experts (MoE) foundation model with **2.74T total parameters** (66B active per token) and a **1M-token context window**.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/minimax-m4-bench.png" title="MiniMax-M4 agentic benchmark results and serving efficiency" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MiniMax-M4 sets a new open-weight state of the art across core agentic benchmarks while achieving high serving efficiency via model-system-hardware co-design.
</div>

### Key Contributions (M3.1-Flash → M4 Cycle)

- **Large-Scale Simulated RL Environments**: Constructed scalable, reproducible, and verifiable simulated environments for long-horizon computer-use and browser interaction training.
- **High-Concurrency RL Rollout `Env Host` Cluster**: Engineered a distributed environment-hosting (`Env Host`) cluster capable of sustaining massive concurrent RL rollouts with reliable sandbox lifecycle management and state isolation.
- **Closed-Loop Automated Browser-Use Task Synthesis**: Built an end-to-end, fully automated RL Browser-use task generation and verification pipeline that continuously supplies verifiable tasks and closes the data-policy feedback loop without manual bottlenecks.
- **SOTA Benchmark Results**: Powered **MiniMax-M4** to **80.0** (**open-weight SOTA**) on **OSWorld v2.1**, and achieved **overall SOTA** on the **Browser** subset—surpassing proprietary frontier models including **Claude Opus 5.5**.

### Links

- **Technical Report (PDF)**: [arXiv:2612.11484v1](https://arxiv.org/pdf/2612.11484v1)
- **arXiv Abstract**: [arXiv:2612.11484](https://arxiv.org/abs/2612.11484)
- **Code & Model Repository**: [MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)
