---
layout: page
title: Trace2World
description: Reconstructing source-validated, executable app worlds from real interaction traces for scalable GUI agent RL (ICLR 2027).
img: assets/img/publication_preview/trace2world.png
importance: 1
category: research
github: https://github.com/Tongyi-MAI/trace2app
related_publications: true
---

Our paper **Trace2World** {% cite wang2026trace2world %} was accepted to **ICLR 2027**. Trace2World reconstructs executable app environments from real GUI interaction traces and checks them against the original workflows before training GUI agents with reinforcement learning.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/trace2world.png" title="Trace2World overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Trace2World reconciles partial, noisy interaction traces into a source-linked app world and compiles executable environments for GUI agent RL.
</div>

### Key Results

- **Source-Linked Reconstruction**: Separates global behavior reconstruction (`WorldSpec` / `EnvContract`) from code implementation, using independent workflow replay to localize mismatches for bounded repair.
- **High Fidelity & Sim-to-Real Transfer**: Constructs 50 environments from 1,570 real traces, reproducing **91.1%** of 200 workflows end to end (vs. 59.8% baseline) and retaining **94.0%** of simulated training gains on real devices.
- **Strong RL Gains**: Improves benchmark success by **+20.2 points** on our benchmark, **+5.4–16.2 points** across four external GUI benchmarks, and **+16.3 points** on 100 real-device tasks.

### Links

- **Paper**: [arXiv:2610.30792](https://arxiv.org/abs/2610.30792)
- **Project Page**: [tongyi-mai.github.io/trace2app](https://tongyi-mai.github.io/trace2app/)
- **Code**: [Tongyi-MAI/trace2app](https://github.com/Tongyi-MAI/trace2app)
- **Environments**: [Hugging Face Dataset](https://huggingface.co/datasets/LEONW24/Trace2World)
