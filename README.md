# John London | AI Infrastructure & Agent Systems Engineer

**Go · Rust · Python · TypeScript · Inference gateways · MCP / ACP · Security & reliability**

I design and build infrastructure that makes AI agents and inference services **controllable, recoverable, and safe to operate**: admission and capacity control, durable agent workflows, scoped credentials, human approval boundaries, and local-first tooling.

I work across implementation, incident diagnosis, test qualification, and release engineering—not just model integration.

**Open to remote AI infrastructure, agent-platform, developer tooling, and security engineering roles and contracts.**

[Website](https://bamnlanding.lovable.app) · [Email](mailto:bamn.labs.ai@gmail.com) · [Ollama](https://ollama.com/B-A-M-N) · [X](https://x.com/london_joh23108)

---

## Open-source contributions

**90+ merged pull requests in external repositories** are visible in the current GitHub merged-PR search results alone, with contributions spanning production inference services, cloud-agent lifecycle, and coding-agent security. See [merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3AB-A-M-N+-user%3AB-A-M-N) for the source of truth.

| Ecosystem | Selected work |
| --- | --- |
| **[HarvardMadSys / hybridInference](https://github.com/HarvardMadSys/hybridInference)** | Inference routing and serving correctness; explicit cache-usage evidence; backend modularization; authenticated request accounting; failure and backpressure handling. [Cache evidence](https://github.com/HarvardMadSys/hybridInference/pull/1670) · [Backend decomposition](https://github.com/HarvardMadSys/hybridInference/pull/1626) · [Serving performance](https://github.com/HarvardMadSys/hybridInference/pull/1675) |
| **[HarvardMadSys / cloud-agent](https://github.com/HarvardMadSys/cloud-agent)** | Run/worker lifecycle, grants and access boundaries, query efficiency, recovery, and compute safeguards. [Scoped usage ledger](https://github.com/HarvardMadSys/cloud-agent/pull/842) · [Host-release guards](https://github.com/HarvardMadSys/cloud-agent/pull/986) · [Command resolver](https://github.com/HarvardMadSys/cloud-agent/pull/1125) |
| **[xanstomper / mochi](https://github.com/xanstomper/mochi)** | Dozens of merged fixes in tool safety, approval enforcement, durable background work, checkpoint recovery, patch containment, output redaction, and execution lifecycle. [Approval bypass fix](https://github.com/xanstomper/mochi/pull/21) · [Checkpoint rollback](https://github.com/xanstomper/mochi/pull/24) · [Output-policy replay gate](https://github.com/xanstomper/mochi/pull/55) |
| **[QwenLM / qwen-code](https://github.com/QwenLM/qwen-code)** | CLI tool-permission handling, memory recall, per-model settings, configuration migration, and cost estimation. [Repository](https://github.com/QwenLM/qwen-code) |
| **[Unity-Lab-AI / ATree](https://github.com/Unity-Lab-AI/ATree)** | Collaborative Rust code-intelligence engine: multi-language symbol analysis, scope-aware resolution, graph queries, and MCP integration. [Project](https://github.com/Unity-Lab-AI/ATree) |

**Ongoing engineering:** [HybridInference PRs](https://github.com/HarvardMadSys/hybridInference/pulls?q=is%3Apr+author%3AB-A-M-N) and [cloud-agent PRs](https://github.com/HarvardMadSys/cloud-agent/pulls?q=is%3Apr+author%3AB-A-M-N). Submitted or in-review work is not represented as merged.

---

## Systems I've built

Six self-hosted systems, each with its own repository, tests, and documented limits. They are not equivalent in maturity, and each entry states where it actually stands.

### Flagship systems

1. **[Noesis](https://github.com/B-A-M-N/noesis)** · TypeScript — *Engineering-analysis workspace.* Models are pluggable across Chat Completions, Responses, and Anthropic Messages and can be swapped mid-conversation, while the application keeps the transcript, the investigation record, and versioned deliverables. Sources are ingested locally — text, code, CSV, images, ZIP snapshots bounded against path traversal, symlinks, nested archives, and decompression bombs — and investigated over native MCP under deny-by-default tool authority. Runs are durable: a leased worker with fencing, idempotent turn submission, cursor-based event replay, and crash recovery that labels an attempt *uncertain* instead of replaying it; every billable call reserves budget and settles against the usage receipt it returns. There is no shell, terminal, or git-write path in v1 — analysis and system modification are separated by architecture, not by policy. *Status: v1, daily-driver quality on the owner installation. The repository documents 163 unit, 366 integration, and 2 performance tests plus a Playwright E2E suite; read that inventory as the test surface it covers, and the repository's CI history as the current qualification state.*

2. **[Kontrol](https://github.com/B-A-M-N/Kontrol)** · TypeScript — *Agent control plane for WebUI and CLI coding agents.* Exposes a local workspace over MCP, dispatches bounded work to registered ACP agents, and routes results back through human review before they land. Submissions, feedback, approvals, continuations, and policy decisions live in SQLite behind an append-only event log; review checkpoints are backend-neutral diffs, and the continuation outbox rebuilds the packet an agent needs to resume after its process dies. Policy mode gates each tool and path — read-only inspection stays fast, destructive operations pause for a decision. The release gate refuses to certify a candidate unless the exact deployed generation carries a CI-attested 12-hour uptime receipt from a clean checkout. *Status: source-distributed, beta-stage release gate; a dirty checkout can never qualify.*

3. **[Locus](https://github.com/B-A-M-N/Locus)** · Python — *Provider-aware local inference gateway.* One admission layer in front of every configured upstream: shared in-flight budget, per-client fairness, per-model pacing that starts at a single request and grows only on stable signals, 429 backoff scoped to model, provider, or account, and 5xx circuit-breaking. Retries are gateway-owned and issued only when execution evidence shows the prior attempt was never sent or did not execute; ambiguous outcomes settle as `UNCERTAIN` rather than replaying. Handles OpenAI-compatible, Anthropic Messages, and Responses dialects over SSE, with 21 hosted aggregator adapters plus Meta, OpenRouter, NVIDIA NIM, and Anthropic. The operations dashboard reports content-free capacity and history and labels `PENDING` and `UNCERTAIN` honestly. *Status: staged immutable releases qualified on the exact shipped commit (candidate profile plus mixed-provider soak, cancellation, and resource-leak endurance); the repository separates demonstrated from experimental behavior instead of merging them.*

4. **[Ocliv](https://github.com/B-A-M-N/ocliv)** · Go — *Outbound-only MCP and web publishing.* The publisher dials out to the relay over an Ed25519-authenticated WSS tunnel, so a workstation serving a local tool needs no inbound Internet port, and named services keep a stable HTTPS route across reconnects. Access is issued per client: single-use enrollment with managed OAuth 2.1 and PKCE for interactive clients, scoped and expiring bearer keys for unattended agents — each independently inspectable, rotatable, and revocable, with revocation interrupting only the streams it affects. *Status: v0.1.2 signed prerelease for Linux AMD64 and ARM64; native macOS and Windows service management unsupported.*

5. **[AegisKeys](https://github.com/B-A-M-N/AegisKeys)** · Go — *Credential custody for coding-agent workflows.* Secrets sit in a local vault encrypted with Argon2id-derived keys and AES-256-GCM, in a separate store from provider metadata, so rotating a key never rewrites application profiles. A profile binds provider, key, target app, and model slots; an adapter contract declares credential-control mode, launch surface, and hazards, and renders env, arguments, or atomic 0600 config overlays for that specific app. Credentials reach the child process only — the global shell is never touched — and the same contract gate runs for CLI preview, CLI launch, TUI launch, save, and test. Adapter confidence is graded and explicit: `experimental`, `manual_proof`, `verified`, where `verified` means the automated gates passed, not that every third-party app accepts the result. *Status: v0.1.5; the release gate includes no-leak render verification.*

6. **[FireRaid](https://github.com/B-A-M-N/FireRaid)** · TypeScript — *Experimental deterministic admission defense, with the adversarial evaluation harness that measures it.* Each session gets a randomized defense profile — route sequencing, semantic canaries, interaction expectations, session-bound challenges, verification — and server-side correlation turns that evidence into a host-facing assessment (`ACCEPT`, `REVIEW`, `QUARANTINE`) plus a neutral applicant receipt, with event chains that keep every outcome auditable. No LLM sits in the defense path and there is no invasive fingerprinting: client signals count only where they correlate with server-observed state, and the host owns the decision. The evaluation plane attacks the product with browser, raw-HTML, simplified-DOM, and model-backed agents and is not imported by it. *Status: source-distributed under the FireRaid Community Source License 1.0, reference deployment only. Bounded evidence from the E6 evaluation: 2/10 defended account creations against 10/10 in control, human controls 5/5 in both arms — one model, one agent architecture, small sample; not a general bot-detection rate.*

### Additional projects and experiments

- **[SOLLOL](https://github.com/B-A-M-N/SOLLOL)** · Python — Ollama-compatible load balancing across multi-node clusters: capacity and VRAM-aware scoring, health checks, failover, and observability. Published on [PyPI](https://pypi.org/project/sollol/) (0.9.66, 53 releases). Earlier work.
- **[Athena](https://github.com/B-A-M-N/Athena)** · Python / Rust — Local-first agent runtime built around one durable reasoning loop, governed capabilities, structured delegation, and evidence-based capability development. Beta candidate, no stable release.
- **[Gripline](https://github.com/B-A-M-N/gripline)** · Go — Unreleased credential-containment gateway for inference APIs. Reusable provider keys terminate at the trust boundary and are replaced by short-lived (≤30-second), audience-bound assertions, gated by per-credential concurrency limits, source key-spray detection, and an append-only operator audit. Those components are implemented and covered by unit and integration tests, but nothing has been released and the repository still calls the project a production candidate pending its Layer 1 correctness and Layer 2 lab-evidence record — implemented machinery, not a qualified defense.
- **[DigitalPsychology](https://github.com/B-A-M-N/DigitalPsychology)** · Python — Independent behavioral measurement for AI agents: authenticated telemetry, protected experiments, trajectories, receipt-gated promotion, and rollback.
- **[CognitiveFrameWorks](https://github.com/B-A-M-N/CognitiveFrameWorks)** · Python — Host-owned behavioral policy and runtime governance: safe-action gates, durable state authority, recovery, and evidence trails.

Older and experimental repositories — agent tooling, MCP bridges, terminal UIs, security projects — are indexed on the [repositories page](https://github.com/B-A-M-N?tab=repositories).

---

## What I focus on

- **Inference infrastructure:** admission control, rate/capacity budgets, streaming correctness, cache-locality evidence, health assessment, graceful degradation, and recovery.
- **Agent systems:** MCP/ACP interoperability, durable execution state, delegation, handoffs, human-in-the-loop approvals, and reproducible qualification.
- **Security engineering:** scoped authority, credential isolation, path/tool containment, auditability, revocation, and fail-closed design.
- **Systems implementation:** Go and Rust services, Python backends, TypeScript control planes, terminal applications, Linux deployment and diagnostics.

## Background

I came to software through precision machining and hands-on IT work. Working to tight manufacturing tolerances shaped how I approach engineering: verify the boundary conditions, understand failure modes, measure behavior, and make changes reproducible. I also hold a B.A. in Psychology, a useful complement when designing systems where human decisions and automated agents intersect.

**Contact:** [bamn.labs.ai@gmail.com](mailto:bamn.labs.ai@gmail.com) · [Website](https://bamnlanding.lovable.app)
