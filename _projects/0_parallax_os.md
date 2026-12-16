---
layout: page
title: ParallaxOS
description: Post-AGI dual-principal Linux desktop OS with non-shared human/agent Wayland Spaces, 30fps live PiP & 0ms takeover, MVCC Copy-on-Write parallel writes, and kernel sandboxing.
img: assets/img/projects/parallax-os.png
importance: 1
category: open-source
github: https://github.com/LEON-gittech/ParallaxOS
---

**ParallaxOS (`v0.0.1`)** is an open-source post-AGI desktop operating system prototype built over Debian 12 Minimal for concurrent **1 Human + 1 Agent** co-work—eliminating cursor/focus theft, screen snooping, and remote-sandbox context loss.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/parallax-os.png" title="ParallaxOS v0.0.1 parallel writing and 30fps live Agent PiP" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Drafting a document in <em>My Space</em> while an open-source Skydive + <code>MiniMax-M4</code> agent concurrently books flights and hotels inside an isolated <em>Agent Space</em> mirrored at 30fps in the corner PiP.
</div>

### Core OS Primitives

- **Non-Shared Wayland Spaces (`V_H` ⊥ `V_A`)**: Separate headless Sway compositors with 0ms-reconnect `translate3d` horizontal Space swipe, 30fps corner Picture-in-Picture, and a stateful RFB 3.8 wire-level View Arbiter (`PEEK` / `TAKEOVER`).
- **Explicit AI Taxonomy**: Foreground human-steered harnesses (`Codex`, `Claude Code`) stay natively in *My Space* (`Δ_H`), running in parallel with autonomous GUI agents (`Skydive`) in *Agent Space* (`Δ_A`) on the same repository without `git index.lock` collisions.
- **Dual-Mount FUSE3 MVCC CoW `/workspace`**: Lock-free parallel reads from `Base(Eₖ)`, snapshot-isolated parallel writes, 1-click `git merge-file` 3-way commits, and `0.48 ms` destructive `rm -rf` rollback.
- **Kernel Principal & Secret Isolation**: `bubblewrap` PID/IPC/Mount namespaces (`UID 1002`), unmounted human display socket, masked `~/.ssh`, and an OS-side loopback LLM Credential Proxy.

### Quick Start & Links

```bash
docker run -d --name parallax-os --privileged --shm-size=1g -p 8080:8080 \
  -e PARALLAX_API_KEY="sk-..." \
  -e PARALLAX_LLM_MODEL="MiniMax-M4" \
  leonwang24/parallax-os:v0.0.1
```

- **Blog Post**: [After Skydive: Designing a Post-AGI Desktop OS](/blog/2026/parallax-os/)
- **GitHub**: [LEON-gittech/ParallaxOS](https://github.com/LEON-gittech/ParallaxOS)
- **DockerHub**: [leonwang24/parallax-os:v0.0.1](https://hub.docker.com/r/leonwang24/parallax-os)
