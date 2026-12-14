<p align="center">
  <img src="./assets/logo-wordmark.svg" alt="AgentOS" width="600">
</p>

## AgentOS is now Zero

Silicate continues to develop the AgentOS kernel under the name **Zero**. This repository documents the original AgentOS design and its first server benchmarks.

[Zero source code and build instructions](https://github.com/silicatetech/zero) · [Zero releases](https://github.com/silicatetech/zero/releases)

<p align="center">
  <strong>The first native Ring-0 Operating System built exclusively for the AI era.</strong>
</p>

<p align="center">
  Executing a 1.7B parameter LLM directly on bare metal (x86_64 server hardware &amp; Apple Silicon HVF) with zero host OS overhead.
</p>

<p align="center">
  <a href="https://www.gnu.org/licenses/agpl-3.0"><img src="https://img.shields.io/badge/License-AGPL_v3-blue.svg" alt="License: AGPLv3"></a>
  <img src="https://img.shields.io/badge/Stage-11_Boot--LLM_Operational-brightgreen" alt="Stage 11">
  <img src="https://img.shields.io/badge/AgentOS_Server-Live-brightgreen" alt="AgentOS Server">
  <img src="https://img.shields.io/badge/CPU--only_LLM-149.3_tok%2Fs-brightgreen" alt="CPU-only LLM throughput">
  <img src="https://img.shields.io/badge/Targets-x86__64_%2B_aarch64-orange" alt="Cross-Platform">
  <img src="https://img.shields.io/badge/Tests-643_passing-success" alt="Tests">
  <img src="https://img.shields.io/badge/Build_Warnings-0-success" alt="Warnings">
</p>

---

<p align="center">
  <img src="./assets/hero-banner.svg" alt="AgentOS — Single Ring-0 address space containing the Boot-LLM, Validator, and Sandboxes" width="100%">
</p>

---

## ▶ [WATCH THE DEMO — First AI Words on Bare Metal](#)

> **YouTube link coming soon.** A 1.7-billion-parameter language model, loaded into Ring-0, executing on bare metal across two architectures. No Linux. No Windows. No host OS. Just AgentOS and the model.

---

## May 17, 2026 — AgentOS Server Milestone

**AgentOS Server** is the server-class edition of AgentOS: the same Ring-0 AgentOS architecture, tuned for data-center hardware, high-core-count CPUs, native NIC bring-up, accelerator backends, and sovereign local LLM inference.

AgentOS Server now boots on real AMD EPYC server hardware with native network bring-up, a remote AgentOS control plane, and SMP enabled across the full machine.

**Validated on AMD EPYC 9354P:**

| Server Capability | Result |
|---|---:|
| Bare-metal x86_64 boot | Operational |
| Logical CPUs online | 64 / 64 |
| Network bring-up | Native NIC path online |
| Remote AgentOS console | TCP and UDP control plane online |
| Ring-0 Boot-LLM | Qwen3-1.7B Q4_K_M |
| CPU-only LLM inference | 149.3 tok/s in a 32-token validation run |

This is the first public AgentOS server milestone: no host Linux, no userspace model server, no GPU dependency. The Boot-LLM runs inside the AgentOS kernel on CPU alone.

**External reference points:**

| System / Runtime | Model | Mode | Reported Result |
|---|---|---|---:|
| AgentOS Server on AMD EPYC 9354P | Qwen3-1.7B Q4_K_M | CPU-only, Ring-0 | 149.3 tok/s |
| Fast desktop CPU, llama.cpp/Ollama class runtime | Qwen3-1.7B Q4_K_M | CPU-only | 10-15 tok/s |
| Intel i7-13700K, llama.cpp Q4 | Qwen3-1.7B | CPU-only | 35 tok/s |
| Consumer GPU, 6 GB VRAM | Qwen3-1.7B | GPU | up to ~126 tok/s |
| Qwen official SGLang benchmark, 1 GPU | Qwen3-1.7B BF16 | GPU serving | 227.80 tok/s |
| Qwen official SGLang benchmark, 1 GPU | Qwen3-1.7B FP8 | GPU serving | 333.90 tok/s |

These numbers are not all apples-to-apples. AgentOS is CPU-only and bare-metal; the GPU-serving numbers show the accelerator class we intend to attack next. See [BENCHMARKS.md](BENCHMARKS.md) for methodology notes and sources.

---

## AgentOS Product Family

AgentOS is the platform. The product family grows from the same kernel, validator, AgentLang runtime, and Ring-0 Boot-LLM architecture:

| Product | Purpose |
|---|---|
| **AgentOS Basic** | Everyday local AI operating system, free and open source |
| **AgentOS Hardcore** | Builder and hacker edition for deep system experimentation |
| **AgentOS Server** | Bare-metal server edition for EPYC/Xeon-class machines, native NICs, CPU/GPU acceleration, local LLM hosting, and sovereign inference |
| **AgentOS Certified Editions** | Compliance-ready builds for regulated industries |
| **AgentOSLLM Cloud** | Sovereign cloud reasoning when local hardware is not enough |

AgentOS Server is not a Linux distribution and not a model server running on top of another OS. It is AgentOS on server hardware.

---

## AgentOS is Open Source

The kernel source is available under the GNU AGPLv3 license. [Browse the Zero kernel on GitHub](https://github.com/silicatetech/zero).

---

## Why This Matters

For 50 years, operating systems have been built for **humans typing into terminals**.

That era is over.

The next operating system has to be built for **agents reasoning, deciding, and acting autonomously** — at machine speed, with deterministic safety, and without the syscall overhead, context switches, and process boundaries that cripple AI workloads on legacy systems.

**AgentOS is that operating system.**

We don't sandbox the AI inside a guest. **The AI is the kernel.**

---

## What We've Already Built

This is not a roadmap. This is **shipped code**.

| Capability | Status |
|---|---|
| **Ring-0 Boot-LLM** (Qwen3-1.7B Q4_K_M) | Executing a 1.7B parameter LLM directly on bare metal |
| **AgentOS Server** (AMD EPYC 9354P) | 64 logical CPUs online with native NIC control plane |
| **CPU-Only LLM Inference** | 149.3 tok/s on a 32-token Qwen3-1.7B Q4_K_M validation run |
| **Cross-Platform Determinism** | Bit-exact deterministic output on x86_64 and aarch64 |
| **Apple Silicon HVF Acceleration** | Native ARM64 boot, hardware-accelerated |
| **Unikernel Architecture** | Single Ring-0 address space, zero syscall overhead |
| **AgentLang Validator** | Type-safe code execution, 270+ tests |
| **AOT Compilation** | Native x86_64 codegen, no JIT overhead |
| **Zero-Copy Handles** | Capability-typed inter-component IPC |
| **Arena Allocators** | O(1) bump-pointer, no free-list heap in Ring-0 |

---

## The Architecture

<p align="center">
  <img src="./assets/architecture.svg" alt="AgentOS architecture: Boot-LLM, Validator, and Sandboxes in a single Ring-0 address space, sitting on a HAL with native x86_64 and aarch64 implementations on bare metal" width="100%">
</p>

**No User-Space.** **No Kernel-Space split.** **No Process Boundaries.** **No Syscalls.**

Safety enforced by the **Validator** and the **type system**, not by hardware page tables.

---

## A Glimpse of the Future — Stage 14 Dual Desktop

<p align="center">
  <img src="./assets/desktop-mockup.svg" alt="AgentOS Stage 14 Dual Desktop UI mockup showing classical user desktop alongside the live Agent Desktop with active sandboxes, AgentLang decoder, and reasoning trace" width="100%">
</p>

The classical user desktop runs alongside the **Agent Desktop** — live visualization of running agents, their state, their reasoning, in human-readable form. Every agent intent is decoded into language a human can read and audit. **Pillar 2: Human Oversight** is operationalized at the OS level.

---

## The Long Arc — Roadmap

<p align="center">
  <img src="./assets/roadmap.svg" alt="AgentOS roadmap from Stage 11 Boot-LLM through Stage 24+ Pure-AgentLang Kernel" width="100%">
</p>

We are at **Stage 11** today. Boot-LLM is operational, cross-platform deterministic, and now validated on real x86_64 server hardware. The AgentOS Server milestone brings SMP, native network bring-up, and CPU-only LLM inference into the same bare-metal system. After Stage 11: Sandboxing + AgentLang Migration begins (Stage 12), MCP Integration (13), Dual Desktop (14), VM-Hosting (16), accelerator backends, and ultimately the Pure-AgentLang Kernel at Stage 24+.

We do not build fast. We build correctly. The discipline that delivered Stage 11 with zero reverts is the discipline that gets us to Stage 24.

---

## Free for Everyone

<p align="center">
  <img src="./assets/business-model.svg" alt="AgentOS editions and services — free for everyone with optional editions for those who need more" width="100%">
</p>

**The kernel is free, and stays free.** AgentOS Basic for the everyday citizen, AgentOS Hardcore for builders and hackers, and the open AgentOS Server foundation are AGPLv3.

For those who need more — server deployments, premium intelligence, certified compliance builds for regulated industries, sovereign cloud reasoning — we offer optional editions and services. **These exist so we can keep the kernel free for everyone else.**

Partnership inquiries: **Tom.Stuhl@nefesh.ai**

---

## The Read

If you're an investor, builder, or visionary who wants the philosophy behind why we believe this is the future:

📖 **[Read the Manifesto](MANIFESTO.md)** — The full vision: why classical operating systems are architecturally incompatible with the AI era, and what comes next.

🔒 **For deep technical inquiry** — full architecture specification, decision records, and engineering lessons are available on request to qualified developers, investors, and enterprise partners. Email **Tom.Stuhl@nefesh.ai**.

---

## Get Involved

**Builders:** If you want to contribute at the kernel level, email **Tom.Stuhl@nefesh.ai**. Selected contributors receive access to the full architecture specification.

**Investors:** Email **Tom.Stuhl@nefesh.ai**. We are pre-seed and we know exactly what we're building. The deck is the code.

**Visionaries:** [Read the Manifesto](MANIFESTO.md). If it resonates, share it.

**Press / Analysts:** Email **Tom.Stuhl@nefesh.ai** for technical briefings, demo access, and architectural review materials.

**Enterprise Partners:** Email **Tom.Stuhl@nefesh.ai** for early access to AgentOS Certified Editions design partnerships.

---

## Status

**Stage 11 AgentOS Server milestone complete.** Boot-LLM operational cross-platform. Forward-pass deterministic. Real AMD EPYC server boot validated with 64 logical CPUs online, native NIC control plane, and CPU-only Qwen3-1.7B Q4_K_M inference measured at 149.3 tok/s in a 32-token validation run.

**Next milestone:** repeatable long-run benchmark protocol, larger generation windows, continued byte/logit-accuracy validation, and accelerator integration without abandoning the Ring-0 AgentOS architecture.

---

## License

[AGPLv3](LICENSE).

The kernel is and remains free. The vision is and remains shared.

---

> *"For 50 years we built operating systems for humans typing into terminals.*
> *AgentOS is built for what comes next."*

— **Tom Stuhl**, Founder, AgentOS
