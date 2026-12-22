# Ruslan Udintsev

**Independent AI researcher · Open-source developer · AI infrastructure**

I investigate biologically grounded artificial nervous systems and build practical tools for local AI inference, reliable task execution and AI-assisted software delivery. My focus is reproducible experiments, useful open-source contributions and engineering claims backed by evidence.

Open to international collaboration and suitable paid, fully remote opportunities.

[Русская версия](README.ru.md) · [Public evidence](docs/EVIDENCE_INDEX.md) · [14 case studies](CASE_STUDIES.md) · [Contact / role fit](HIRE_ME.md)

## Current research — Digital Seed 🌱

[Digital Seed](https://github.com/ruslanudintsev-ai/digital-seed) is an open research project investigating how an initially untrained artificial nervous system might acquire memory, adaptation and representations through experience, without pretrained models.

- Experiments on spiking neurons, local plasticity, associative memory and interference.
- Biology-first research: human neuronal electrophysiology and ion-channel kinetics using open experimental data.
- Reproducible protocols, explicit controls and documented negative results.

[Research repository](https://github.com/ruslanudintsev-ai/digital-seed) · [Research archive and roadmap (PR #10)](https://github.com/ruslanudintsev-ai/digital-seed/pull/10)

This is exploratory research: biological validity, general learning and intelligence have not been established.

## Featured projects

| Project | What it does | Evidence / maturity |
| --- | --- | --- |
| [HostKV](https://github.com/ruslanudintsev-ai/hostkv) | Experimental host-RAM KV-cache staging for llama.cpp | [Alpha release](https://github.com/ruslanudintsev-ai/hostkv/releases/tag/v0.1.0-alpha); **1.95× faster 8K prefill** versus direct mapped RAM in a paired RTX 3060 Laptop test. No decode speedup claim. |
| [CrashFlow](https://github.com/ruslanudintsev-ai/crashflow) | Crash-safe, single-host DAG task engine using Python and SQLite WAL | [Alpha release](https://github.com/ruslanudintsev-ai/crashflow/releases/tag/v0.1.0-alpha); real-process recovery demo and 296 tests documented at release. |
| [GPU Doctor](https://github.com/ruslanudintsev-ai/gpu-doctor) | Diagnose slow local LLM inference, GPU offload and VRAM bottlenecks with NVIDIA and Ollama | Experimental CLI with context-size benchmarking and [passing CI](https://github.com/ruslanudintsev-ai/gpu-doctor/actions/runs/49474316828); broader hardware validation remains open. |
| [AgentProof](https://github.com/ruslanudintsev-ai/agentproof) | Independent verification of agent work from task to production | Early-stage scaffold, not a finished verification product. |
| [FreeAI Guard](https://github.com/ruslanudintsev-ai/freeai-guard) | Strict zero-budget AI API access without silent paid fallback | Early-stage scaffold, not a verified billing guarantee. |
| [Ruslan AI Lab](https://github.com/ruslanudintsev-ai/ruslan-ai-lab) | Browser-based engineering experiments and practical local tools | [Published lab](https://ruslanudintsev-ai.github.io/ruslan-ai-lab/); source and deployment evidence in its README. |

## Open-source contributions & research

- **MiniMax / MFlashKV:** [read-only host-memory prototype and transport benchmark](https://github.com/MiniMax-AI/MFlashKV/issues/3#issuecomment-7612048025); [RTX 3060 validation of the maintainer's implementation](https://github.com/MiniMax-AI/MFlashKV/pull/30#issuecomment-7688106202). The [upstream PR #30](https://github.com/MiniMax-AI/MFlashKV/pull/30) is open; testing and discussion do not imply merge or accepted co-authorship.
- **Future AGI / Omega:** [PR #176](https://github.com/future-agi/omega/pull/176), fixing shell argument handling for Windows paths with spaces. Open PR; focused regression passed, full verification still has failures reproduced on the baseline.
- **llama.cpp ecosystem:** [HostKV experimental patch and reproduction instructions](https://github.com/ruslanudintsev-ai/hostkv). Not an upstream-approved implementation.

## Engineering evidence

| Experiment | Reported result | Boundary |
| --- | --- | --- |
| HostKV prefill | 15.156 s → 7.781 s for an uncached 8K prompt; matching sampled token IDs and logit vectors | One RTX 3060 Laptop GPU, Qwen3.5-4B Q4_K_M, pinned llama.cpp revision; comparison against direct mapped RAM. |
| CrashFlow chaos run | 10,004 tasks, 16 worker processes, 206 hard kills, 13 audit checks passed; 2,000 expected simulator effects, zero duplicates | Recorded Windows/Python 3.12 experiment. Not arbitrary exactly-once external delivery; receiver guarantees required. |
| GPU Doctor | Public CLI and successful CI for context-size tuning | Recommendations are heuristics; example output is not an independent hardware benchmark. |

More details, reproduction commands and limitations are linked in [the evidence index](docs/EVIDENCE_INDEX.md) and the repositories above.

## How I work

I define problems and acceptance criteria, coordinate AI coding agents, investigate failures, evaluate test evidence and make release decisions. Substantial implementation is AI-assisted; I do not claim sole manual authorship or independent senior-level expertise. I am developing my own Python, C/C++, CUDA, profiling and code-review skills.

- Reproducible benchmarks, explicit baselines and negative results.
- Scoped GitHub issues and PRs, exact-commit CI and human acceptance.
- Small useful releases, documented limitations and no unsupported production claims.

## Explore more

[5-minute runnable QA demo](docs/TRY_IT.md) · [Skills and evidence](SKILLS.md) / [Навыки](SKILLS.ru.md) · [Agent operations](AGENT_OPERATIONS.md) · [Project ecosystem](ECOSYSTEM.md) · [Historical case studies](CASE_STUDIES.md)

I welcome reproducible bug reports, independent benchmark runs, technical review and contributions through public GitHub issues and pull requests.

[Work with me](HIRE_ME.md) · [Русская страница для работодателей](HIRE_ME.ru.md) · [Evidence & privacy policy](EVIDENCE_AND_PRIVACY.md)

*Profile updated 23 December 2026; earlier engineering results retained. Project maturity and upstream PR status may change; follow the linked sources. Figures are documented experimental results, not live adoption or business metrics.*
