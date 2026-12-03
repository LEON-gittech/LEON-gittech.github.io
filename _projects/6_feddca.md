---
layout: page
title: FedDCA
description: Optimizing cross-client domain coverage for federated domain-specific instruction tuning of LLMs (EMNLP 2025 Findings).
img: assets/img/publication_preview/feddca.png
importance: 4
category: research
related_publications: true
---

**FedDCA** (*Optimizing Cross-Client Domain Coverage for Federated Instruction Tuning of Large Language Models*, **Findings of EMNLP 2025**) {% cite wang2025feddca %} investigates the fundamental drivers of performance in Federated Domain-specific Instruction Tuning (FedDIT).

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/feddca.png" title="FedDCA architecture overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of FedDCA: privacy-preserving client center selection and server-side domain data retrieval for federated LLM instruction tuning.
</div>

### Key Findings & Results

- **Domain Coverage over Heterogeneity**: Empirically demonstrates that cross-client domain coverage—rather than data heterogeneity—is the primary determinant of FedDIT performance.
- **Privacy-Preserving Augmentation**: Uses cluster-center proxies for diversity-oriented client center selection and server-side retrieval augmentation to maximize global domain coverage.
- **Substantial Gains**: Outperforms 11 baselines across medical, financial, and mathematical benchmarks by up to **29.19%**, and matches full-data baselines with only **10%** of the data in data-selection scenarios.

### Links

- **Paper**: [ACL Anthology](https://aclanthology.org/2025.findings-emnlp.52/) · [arXiv:2409.20135](https://arxiv.org/abs/2409.20135)
