---
layout: post
title: "After Skydive: Designing a Post-AGI Desktop Operating System for Parallel Human–Agent Co-Work"
date: 2026-12-16 14:00:00+0800
description: Why 40-year-old single-seat desktop OSes break when streaming GUI agents arrive—and how ParallaxOS v0.0.1 unifies non-shared Wayland Spaces, MVCC Copy-on-Write filesystems, and kernel sandboxing on one local machine.
tags: [operating-systems, gui-agents, computer-use, systems]
categories: [systems, agents]
thumbnail: assets/img/blog/parallax-os/03_parallel_write_and_pip.png
og_image: /assets/img/blog/parallax-os/03_parallel_write_and_pip.png
featured: false
related_posts: false
toc:
  sidebar: left
---

When real-time streaming Computer-Use Agents (such as OpenAI's Skydive and open-source Vision-Language GUI loops powered by models like **MiniMax-M4**) crossed the threshold from brittle research demos into genuinely capable desktop operators, a strange usability paradox appeared almost overnight:

**The more capable the GUI agent becomes, the less you can touch your own computer.**

If you let an autonomous GUI agent run directly on your laptop while you work, the very first browser button it clicks steals your active window focus mid-sentence. If you are simultaneously running a terminal harness like **Codex** or **Claude Code**, the background agent collides with your working tree (`git index.lock`, half-written files, or accidental destructive commands). Worse still, sharing a single display server and home directory means your private notifications, `~/.ssh` keys, and plaintext API credentials sit completely exposed in the agent's observation and execution path.

The bottleneck is no longer the model. **The bottleneck is a 40-year-old desktop operating system contract built around one physical human, one mouse cursor, one keyboard focus tree, and one mutable filesystem view.**

Today, I am open-sourcing **[ParallaxOS `v0.0.1`](https://github.com/LEON-gittech/ParallaxOS)** ([DockerHub: `leonwang24/parallax-os:v0.0.1`](https://hub.docker.com/r/leonwang24/parallax-os))—a lightweight Linux desktop operating system prototype designed from first principles around a **1 Human + 1 Agent** dual-principal boundary.

---

## Live Demo: Parallel Planning & Travel Booking in 65 Seconds

Before diving into kernel namespaces and FUSE semantics, here is what daily work on **ParallaxOS `v0.0.1`** actually looks and feels like (turn audio on):

<div class="row mt-3 mb-2">
  <div class="col-sm">
    <video
      class="img-fluid rounded z-depth-1"
      style="width: 100%; height: auto; background: #0f172a;"
      controls
      playsinline
      preload="metadata"
      poster="{{ '/assets/img/blog/parallax-os/03_parallel_write_and_pip.png' | relative_url }}"
    >
      <source src="{{ '/assets/video/parallaxos_v0.0.1_demo.mp4' | relative_url }}" type="video/mp4" />
      Your browser does not support inline HTML5 video.
    </video>
  </div>
</div>
<div class="caption">
  Live recording of ParallaxOS v0.0.1 running inside a tuned Debian 12 Minimal QEMU-KVM virtual machine, backed by open-source Skydive (<code>localdive</code>) + <code>MiniMax-M4</code>. Soundtrack: Jonah Marais &amp; CASTLE. — <em>SLOW MOTION (CASTLE. Remix)</em>.
</div>

In this 65-second everyday scenario:

1. **Delegate via Spotlight (`00:00–00:13`)**: I am drafting Section 1 (*Client Visit Agenda*) of `/workspace/trip-plan.md` inside **Notes** on **My Space**. I open Spotlight (`Alt+Space`) and ask the background agent in natural language to book the cheapest Friday morning flight arriving in Shenzhen before 10:00 AM plus a policy-compliant hotel near the Futian Convention Center, and fill Section 2 of the *same* document.
2. **True Concurrent Read/Write + 30fps Corner PiP (`00:13–00:43`)**: I continue typing smoothly in Notes (`Δ_H` branch) with zero focus loss. Meanwhile, a macOS-style **30fps live Picture-in-Picture** window in the bottom-right corner mirrors the agent's independent desktop (**Agent Space**) as `MiniMax-M4` opens the corporate travel portal, selects China Eastern `MU5331` (`¥680`) and Atour Hotel (`¥520`), and writes the itinerary into `/workspace/trip-plan.md` (`Δ_A` branch).
3. **0ms Horizontal Space Swipe & In-Place Takeover (`00:44–00:50`)**: Locking a corporate travel order requires my personal 4-digit approval PIN (`8826`). Instead of handing secrets to the LLM, the agent raises a top-right macOS notification banner. One click swipes horizontally at 60fps into full-screen **Agent Space**, atomically freezing the agent's input lease so I can type `8826`, lock order `#TR-20261218`, and swipe right back.
4. **1-Click MVCC Three-Way Merge & Kernel Isolation Audit (`00:50–01:05`)**: Opening the Workspace Sync sheet displays both concurrent diffs side-by-side (`Δ_H` vs. `Δ_A`). One click runs a clean 3-way merge into `Base(E₁)`—and Notes live-refreshes with the complete agenda and flight/hotel budget. Finally, live adversarial probes verify **6/6 kernel isolation boundaries** enforced inside the agent's sandbox.

---

## Why Remote Cloud Sandboxes Are Not Enough

A common reaction to local focus theft is: *"Why not just push the computer-use agent into a remote cloud VM or cloud browser container?"*

In practice, disconnected cloud sandboxes solve cursor contention at the cost of **severing the agent from your machine's live working context**:

- **No local file context**: Every task starts on an empty remote disk, forcing manual tarball uploads, downloads, and stale-copy reconciliation.
- **No localhost or intranet reachability**: Cloud datacenter IPs cannot reach your `localhost` dev servers or corporate intranet/VPN resources.
- **Fractured authentication state**: A cold cloud browser shares none of your authenticated sessions—forcing repetitive logins, 2FA friction, or risky cookie exports to third-party servers.

<div class="row mt-4 mb-2">
  <div class="col-sm">
    <img
      src="{{ '/assets/img/blog/parallax-os/collaboration_vision.svg' | relative_url }}"
      class="img-fluid rounded z-depth-1"
      alt="The Post-AGI Co-Work Paradigm in ParallaxOS"
    />
  </div>
</div>
<div class="caption">
  High-level co-work paradigm: ParallaxOS keeps both parallel desktop planes on the same local host and network foundation—preserving zero-copy file sharing and in-place authentication while enforcing hard kernel isolation.
</div>

### Foreground Harnesses (`Codex` / `Claude Code`) vs. Autonomous Desktop Agents (`Skydive`)

Crucially, ParallaxOS does **not** exile every AI tool from the human desktop. Instead, it introduces an explicit operating-system boundary between two fundamentally different modes of AI interaction:

- **Foreground Human-Steered Harnesses (`Codex`, `Claude Code`, IDE Copilots) stay in *My Space* (`P_H`)**: CLI and editor harnesses act as synchronous extensions of your own hands and intent. They do not hijack GUI cursors or pop browser windows over your work, so they run natively inside **My Space** on your `Base(Eₖ) + Δ_H` branch with full access to your local toolchain.
- **Autonomous GUI + CLI Agents (`Skydive` / `localdive`) run in *Agent Space* (`P_A`)**: Long-horizon background workers operate inside a kernel-sandboxed Wayland desktop on `Base(Eₖ) + Δ_A`. Because each principal writes to an isolated MVCC delta branch over the same immutable base snapshot, **you can pair-program with `Codex` or `Claude Code` in *My Space* while `Skydive` edits, browses, and runs tests on the exact same `/workspace` repository in *Agent Space* simultaneously**—zero `git index.lock` contention, zero dirty-tree collisions, and clean 3-way convergence when both finish.

<div class="table-responsive mt-4 mb-4" markdown="1">

| System Guarantee | Traditional Desktop OS (Local Agent) | Disconnected Cloud Sandbox VM | **ParallaxOS `v0.0.1`** |
| :--- | :---: | :---: | :---: |
| **Zero Cursor & Keyboard Focus Theft** | ❌ | ✅ | **✅** (`V_H` ⊥ `V_A` Wayland planes) |
| **Local Files, Intranet & In-Place Auth Context** | ✅ | ❌ | **✅** (Zero-copy `/workspace` + 0ms Takeover) |
| **Parallel `Codex` / `Claude Code` + Background GUI Agent** | ❌ (`git` lock & dirty-tree collisions) | ❌ (Split local vs. remote state) | **✅** (`Δ_H` + `Δ_A` concurrent branches) |
| **Lock-Free Parallel Reads on `/workspace`** | ✅ | ❌ | **✅** (Immutable `Base(Eₖ)` snapshot) |
| **Concurrent Same-File Writes + 3-Way Merge** | ❌ | ❌ | **✅** (Dual FUSE3 MVCC + `git merge-file`) |
| **`< 1 ms` Instant Rollback on Agent `rm -rf`** | ❌ | ❌ (Slow full-VM restore) | **✅** (`0.48 ms` `Δ_A` whiteout discard) |
| **macOS-Style 30fps Live PiP & 0ms Space Swipe** | ❌ | ❌ | **✅** (Dual hot streams + `translate3d` track) |
| **Wire-Level Read-Only `PEEK` & Atomic `TAKEOVER`** | ❌ | ❌ | **✅** (RFB 3.8 packet gate & lease freeze) |
| **Kernel Screen Privacy & `~/.ssh` / API Key Shielding** | ❌ | ⚠️ (Keys often in VM `ENV`) | **✅** (`bwrap` namespace + OS Key Proxy) |

</div>

---

## Inside ParallaxOS `v0.0.1`: Four Kernel & Protocol Primitives

<div class="row mt-3 mb-2">
  <div class="col-sm">
    <img
      src="{{ '/assets/img/blog/parallax-os/architecture.svg' | relative_url }}"
      class="img-fluid rounded z-depth-1"
      alt="ParallaxOS v0.0.1 Three-Tier System Architecture"
    />
  </div>
</div>
<div class="caption">
  ParallaxOS v0.0.1 system architecture across the macOS-inspired Desktop Shell (<code>:8080</code>), isolated Human (<code>UID 1001</code>) and <code>bubblewrap</code> Agent (<code>UID 1002</code>) Wayland realms, the wire-level RFB 3.8 View Arbiter &amp; Credential Proxy, and the dual-mount FUSE3 MVCC filesystem (<code>PostAGI-CoWFS</code>).
</div>

### 1. Non-Shared Wayland Compositors & Zero-Latency Space Switching

Rather than hacking virtual cursors onto a single X11 display (which breaks modern Wayland security models and still leaks window focus), ParallaxOS boots **two completely separate headless Sway compositors** (`1440×900` each):

- **My Space (`V_H`)**: Runs under `human` (`UID 1001`) on `/run/postagi/human/wayland-human` with its own private D-Bus session bus and clipboard.
- **Agent Space (`V_A`)**: Runs under `agent` (`UID 1002`) inside a `bubblewrap` mount/PID/IPC sandbox on `/run/postagi/agent/wayland-agent`.

In the macOS-inspired desktop shell, **both WebSocket RFB streams stay hot simultaneously** across a `200vw` hardware-accelerated CSS `translate3d` track. Swiping between `[My Space | Agent Space]` (`Alt+A`) incurs **0ms of VNC reconnection lag or black-frame flicker**, while a lightweight `requestAnimationFrame` canvas mirror renders the live 30fps corner Picture-in-Picture window whenever you are working in *My Space*.

### 2. Wire-Level RFB 3.8 View Arbiter (`DETACHED` / `PEEK` / `TAKEOVER`)

UI checkboxes alone should never be trusted for input isolation. ParallaxOS mediates access to `V_A` through a stateful **RFB 3.8 binary packet parser** in `arbiter_server.py`:

- **`PEEK` (Read-Only Observation)**: Framebuffer updates stream at 30fps to PiP and full-screen inspection, while incoming client `KeyEvent (type 4)`, `PointerEvent (type 5)`, `ClientCutText (type 6)`, and `QEMU ExtendedKeyEvent (255,0)` packets are dropped at the wire protocol layer. Looking at the agent can never accidentally click a button.
- **`TAKEOVER` (Atomic Human Handoff)**: Acquiring Takeover revokes the agent's `Seat_A` actuator lease (`ArbiterWaylandActuator._wait_for_lease()`), pausing the CUA loop cleanly at its next action boundary while routing human keyboard and pointer packets directly to `V_A`. Once you finish entering a password, 2FA code, or approval PIN on the shared local network, one click hands the lease back.

<div class="row mt-3 mb-2">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/blog/parallax-os/05_agent_space_takeover_locked.png" title="Atomic Takeover mode inside Agent Space" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/blog/parallax-os/06_mvcc_three_way_diff.png" title="Side-by-side MVCC parallel write diff" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Left: Swiping into <em>Agent Space</em> during Takeover freezes agent input while the human enters the 4-digit corporate PIN (<code>8826</code>) to lock order <code>#TR-20261218</code>. Right: Side-by-side MVCC diff comparing concurrent edits to <code>/workspace/trip-plan.md</code> across <em>My Space</em> (<code>Δ_H</code>) and <em>Agent Space</em> (<code>Δ_A</code>).
</div>

### 3. `PostAGI-CoWFS`: Lock-Free Parallel Reads & MVCC Parallel Writes

To let a human (plus foreground tools like `Codex` / `Claude Code`) and a background agent operate on `/workspace` simultaneously without file locks or destructive races, `cow_fs.py` implements a single multi-threaded FUSE daemon exporting **two distinct kernel VFS mounts** over one MVCC epoch store:

- **Human Mount (`/workspace` in `P_H`)** resolves reads and writes against `Base(Eₖ) + Δ_H`.
- **Agent Mount (`/var/lib/postagi/mnt/agent`, bind-mounted to `/workspace` inside `P_A`)** resolves reads and writes against `Base(Eₖ) + Δ_A`.

Unmodified files are read lock-free directly from the immutable `Base(Eₖ)` snapshot. Writes trigger copy-on-write into the caller's private delta directory, and `unlink`/`rmdir` operations record **whiteout tombstones** without mutating `Base(Eₖ)`.

- **Three-Way Commit**: When both principals edit different sections of the same file (such as Section 1 and Section 2 of `trip-plan.md`), `git merge-file` reconciles `Δ_H` and `Δ_A` against `Base(Eₖ)` and atomically promotes `Base(Eₖ₊₁)` with zero `EBUSY` mount teardown.
- **Sub-Millisecond Destructive Rollback**: If a prompt-injected or hallucinating agent executes `rm -rf /workspace/*`, every deletion is trapped inside `Δ_A` whiteouts; human files remain untouched, and discarding `Δ_A` restores the agent's workspace in **`0.48 ms`**.

### 4. Kernel Principal Sandboxing & Keyless LLM Credential Proxy

Prompt-level safety rules (`"please do not read ~/.ssh"`) are not security boundaries. Every process inside `Agent Space` launches through `agent_realm.sh` (`bubblewrap --unshare-pid --unshare-ipc` as `UID 1002`), which mounts fresh `tmpfs` overlays over `/home` (binding only `/home/agent`), `/run` (exposing only `/run/postagi/agent`), and `/etc/postagi/secrets`.

Even the agent's own VLM calls never touch a raw API key: `MiniMaxAnthropicBrain` talks exclusively to a loopback OS Credential Proxy (`127.0.0.1:8080/internal/llm/v1/messages`), which injects the host-held key outside the sandbox.

<div class="row mt-3 mb-2">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/blog/parallax-os/07_live_merged_notes.png" title="Live-refreshed Notes after 1-click 3-way merge" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/blog/parallax-os/08_kernel_isolation_audit.png" title="6/6 live adversarial kernel isolation probes" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Left: Notes in <em>My Space</em> live-refreshes immediately upon 3-way merge completion while <em>TripDesk</em> stays locked in the corner PiP. Right: Live adversarial probes executed inside the <code>bwrap</code> Agent Realm confirm 6/6 kernel boundaries (blocking <code>~/.ssh/id_rsa</code>, confidential human files, <code>wayland-human</code> screen capture, and raw LLM API keys).
</div>

---

## Try ParallaxOS `v0.0.1` in One Command

ParallaxOS `v0.0.1` ships as both a reproducible **Debian 12 Minimal QEMU-KVM virtual machine builder** and a self-contained **Docker system image** (`leonwang24/parallax-os:v0.0.1`). You can boot the entire dual-Wayland + FUSE MVCC + `localdive` stack locally in one command:

```bash
docker run -d --name parallax-os \
  --privileged \
  --shm-size=1g \
  -p 8080:8080 \
  -e PARALLAX_API_KEY="your-minimax-or-anthropic-api-key" \
  -e PARALLAX_LLM_API_URL="https://api.minimaxi.com/anthropic/v1/messages" \
  -e PARALLAX_LLM_MODEL="MiniMax-M4" \
  leonwang24/parallax-os:v0.0.1
```

Then open `http://localhost:8080` (`Alt+A` swipes Spaces; `Alt+Shift+A` enters Takeover; `Alt+Space` opens Spotlight).

---

## Looking Ahead: From `1 Human + 1 Agent` to `1 Human + N Agents`

`v0.0.1` intentionally nails the **1 Human + 1 Agent** primitive first, because getting the core desktop contract right—non-shared views, zero-reconnect observation/takeover, shared local auth/file context, and MVCC parallel writes—is prerequisite to scaling further.

From here, the architecture naturally generalizes to **`1 Human + N Agents`**: an OS-level Mission Control grid of `N` lightweight `bwrap` Wayland realms (`V_A1 … V_AN`), each bound to its own ephemeral CoW delta branch (`Δ_Ai`) over `Base(Eₖ)`, scheduled by semantic file-region conflict detection and unified human attention routing.

- **GitHub Repository (Apache-2.0)**: [LEON-gittech/ParallaxOS](https://github.com/LEON-gittech/ParallaxOS)
- **DockerHub System Image**: [leonwang24/parallax-os:v0.0.1](https://hub.docker.com/r/leonwang24/parallax-os)

If you are working on Computer-Use Agents, operating-system abstractions for AI, or agent RL environments, I would love to hear your thoughts, critiques, and ideas!
