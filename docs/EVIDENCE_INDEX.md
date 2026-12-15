# Public proof index — 60-second review

[Portfolio](../README.md) · [Русская версия](EVIDENCE_INDEX.ru.md) · [Hire me](../HIRE_ME.md) · [Detailed cases](../CASE_STUDIES.md)

I coordinate **AI-assisted development** as a product owner/operator: scoping tasks, directing coding agents, reviewing CI/test evidence and deciding what is ready for release. Most implementation is AI-agent-assisted, **not claimed as independently hand-written code**.

This index separates **public evidence**, **operator-reported results**, and **private evidence**. A public webpage by itself does not prove traffic, conversions or personally written code.

## Current open-source work — 15 December 2026

| Project / contribution | Inspectable evidence | Scope and limitations |
| --- | --- | --- |
| HostKV | [Alpha release](https://github.com/ruslanudintsev-ai/hostkv/releases/tag/v0.1.0-alpha) · [Case 12](../CASE_STUDIES.md#case-12--hostkv-accessible-local-inference-research) | 1.95× prefill speedup over direct mapped RAM in one clean-build 8K paired test; no decode claim. |
| CrashFlow | [Alpha release](https://github.com/ruslanudintsev-ai/crashflow/releases/tag/v0.1.0-alpha) · [Case 13](../CASE_STUDIES.md#case-13--crashflow-recovering-from-killed-worker-processes) | Recorded chaos test with 206 worker kills; duplicate-free simulator effects only under receiver guarantees. |
| GPU Doctor | [CLI source](https://github.com/ruslanudintsev-ai/gpu-doctor) · [CI](https://github.com/ruslanudintsev-ai/gpu-doctor/actions/runs/49474316828) · [Case 14](../CASE_STUDIES.md#case-14--gpu-doctor-diagnosing-local-inference-bottlenecks) | Experimental NVIDIA/Ollama diagnostics; broad hardware validation not established. |
| MFlashKV | [Prototype report](https://github.com/MiniMax-AI/MFlashKV/issues/3#issuecomment-7612048025) · [Validation comment](https://github.com/MiniMax-AI/MFlashKV/pull/30#issuecomment-7688106202) | Public transport research and validation, PR open, no inference acceleration or accepted co-authorship claim. |
| Omega | [PR #176](https://github.com/future-agi/omega/pull/176) | Windows path-handling fix, focused regression passed, PR open; full verification not green. |

## Earlier evidence — October 2026 snapshot

| Example | What a recruiter can inspect now | What remains unverified |
| --- | --- | --- |
| **KursoPilot: course discovery site** | [Public website](https://kursopilot.ru/) · [bounded Case 10](../CASE_STUDIES.md#case-10--kursopilot-agent-assisted-public-release-of-a-course-catalogue) | Operator-reported 28 Oct 2026 release: 10 URLs eligible for indexing, 29 noindex, 16/16 smoke checks. The report was recorded in a private repo; independent HTTP, search indexing, traffic and revenue are not established here. |
| **iPhone/mobile HTTPS incident** | [Public technical write-up](https://github.com/ruslanudintsev-ai/ios-cellular-nginx-http2-fix) · [Case 02](../CASE_STUDIES.md#case-02--debugging-a-real-iphone--nginx-production-incident) | Observed successful reload after an HTTP/2-related change; a single root cause was not proven. |
| **GitHub coordination of Codex/Grok/Cursor** | [Sanitized walkthrough and two Mermaid diagrams](CASE_MULTI_AGENT_GITHUB.md) · [Case 11](../CASE_STUDIES.md#case-11--github-mediated-coordination-of-codex-grok-and-cursor) | Private exact-commit review and 3 CI workflows reported successful; PR was not merged/deployed at the observed snapshot. Not evidence of perpetual autonomous agent conversation. |
| **Educational reinforcement-learning experiments** | [Public DQN learning repository](https://github.com/ruslanudintsev-ai/dqn-beginner-rainbow-trading) · [Case 06](../CASE_STUDIES.md#case-06--research-discipline-knowing-when-to-stop) | Educational work, not a proven profitable trading model. |
| **Developer-tool feedback** | [Published OpenAI Codex feature comment](https://github.com/openai/codex/issues/40142#issuecomment-6492738160) · [Case 08](../CASE_STUDIES.md#case-08--improving-the-developer-workflow-through-product-feedback) | Public suggestion, not product endorsement, employment or inclusion on a roadmap. |

## Independent AI-agent quality review

[Review workflow, sanitized example and checklist](INDEPENDENT_AGENT_REVIEW.md): builder chat → separate reviewer chat → GitHub comments tied to an exact SHA → corrected evidence → independent re-check → owner decision. Observed within a private documentation handoff; public reproduction of the underlying private project is **not** claimed. An approximate Graphviz inspection is **not** counted as GitHub Mermaid visual QA.

## Executable, reproducible example

**[Run the example yourself in 5 minutes — exact commands, expected results and a scope-break exercise](TRY_IT.md).**

[Offline PR/CI evidence gate](../examples/pr-evidence-gate/README.md): a tiny Python standard-library demonstration with synthetic inputs and 13 tests. It checks claimed changed-file scope, required CI states and own-comment echoes, then **always requires a human release decision**. This is an AI-assisted prototype, not evidence of live autonomous deployment or independent Python production engineering.

## What I could show in a short, scoped practical exercise

1. **Input:** a bounded repository task and explicit definition of done.
2. **Plan:** written agent scopes, constraints, PR boundaries and failure handling.
3. **Execution:** agreed AI-assisted changes or read-only PR/CI review using approved access.
4. **Handoff:** reproducible test notes, linked commit/CI evidence, unknowns, risks and a human release recommendation.

No access to production or private credentials is presumed. A green CI check is **not** a production deployment, and a released site is **not** proof of organic traffic or revenue.

## Role fit

- **Hands-on:** AI-agent task design, GitHub issue/PR coordination, practical acceptance checks, QA and release reporting.
- **Agent-assisted project exposure:** Astro/TypeScript, Django, Laravel, Docker, Nginx and web APIs.
- **Still learning:** independently implementing production Python backend systems, RAG and ML engineering.

**Work preference:** only 100% remote opportunities with clear scope. See [the recruiter brief](../HIRE_ME.md) for a more detailed description.

*Historical evidence snapshot: 29 October 2026; current open-source section: 15 December 2026. Individual project conditions and evidence may evolve; check their latest public documents before relying on historical figures.*
