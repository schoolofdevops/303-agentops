# Migration from 302-llmops

This repo (`schoolofdevops/303-agentops`) was split out from `schoolofdevops/302-llmops` on 2026-05-07. The combined v0.19.0 release of 302-llmops carried both LLMOps (Labs 0-6) and AgentOps (Labs 7-13) content; this repo holds the AgentOps half going forward.

This document is the **context dossier** mandated by `schoolofdevops/302-llmops` `.planning/research/PITFALLS.md` §"Pitfall 9" — context-transfer is the migration; code copy is the byproduct. If you are a future Claude/Gemini/human session resuming work on this repo, start here.

## 1. Why split

The combined v0.19.0 course tried to teach LLMOps + AgentOps end-to-end in a single 3-day workshop. Both topics suffered: LLMOps could not go deep on serving patterns (vLLM Router, KServe variants, disk-vs-OCI packaging) and AgentOps could not go deep on agent architecture (multi-tool composition, sandbox isolation, eval gates, governance).

Splitting into two repos lets each course do justice to its domain:

- **302-llmops v1.0.0+** (`https://github.com/schoolofdevops/302-llmops`) — comprehensive LLMOps: data → fine-tune → package → serve (3 patterns: plain vLLM, KServe, vLLM Router) → observe → autoscale → GitOps → training pipeline (no eval gate).
- **303-agentops** (this repo) — Hermes Agent + MCP tools + Kubernetes Agent Sandbox + OTEL/Tempo + cost middleware + two-layer guardrails + DeepEval gate + capstone.

303-agentops assumes 302-llmops as a prerequisite. Take 302 first.

## 2. Full history pointer

The complete combined course (LLMOps + AgentOps as one) lives at the v0.19.0 tag of 302-llmops:

- **Tag URL:** https://github.com/schoolofdevops/302-llmops/tree/v0.19.0
- **Tag SHA:** `3c4e0b120efd93a147d61f916a943e6a775ec717`
- **Maintenance branch:** https://github.com/schoolofdevops/302-llmops/tree/v0.19.x

If you need to look at the file history of any AgentOps lab BEFORE this split, browse the tag URL above. The `v0.19.x` branch is the long-running maintenance line for v0.19.0 students who need bug fixes during the transition window.

This repo (`303-agentops`) was bootstrapped on 2026-05-07 with a single commit named `chore: bootstrap from 302-llmops v0.19.0`. That commit captures the working-tree state of the AgentOps content as of v0.19.0 — fresh-copy, NOT history-rewrite via `git filter-repo`. The user explicitly rejected `filter-repo` for this phase as over-engineered. If 303-agentops later needs blame depth on individual files, a one-time history rewrite can be done as its own milestone.

## 3. Inherited key decisions

These decisions were locked in 302-llmops at v0.19.0 and carry over to this repo unless explicitly revisited. Verbatim copy from `schoolofdevops/302-llmops` `.planning/PROJECT.md` Key Decisions table — AgentOps-relevant rows only.

| Decision | Rationale | Status |
|----------|-----------|--------|
| Kubernetes Agent Sandbox for agentic module | First-class K8s primitive for agent workloads — new, differentiated, production-relevant | Inherited |
| Agent framework: Hermes Agent | NousResearch/hermes-agent — model-agnostic, lightweight ($5 VPS), 40+ tools, MCP support, Docker sandbox built-in, MIT licensed, 47k stars. Configure and deploy, don't build from scratch. | Inherited |
| No LangGraph/CrewAI | Over-abstracted Pythonic frameworks are dated. Hermes is the modern approach — self-improving, persistent memory, multi-platform. | Inherited |
| Two-phase LLM strategy | Labs 00-05 use local SmolLM2-135M (LLMOps focus). Labs 06+ switch to free-tier API (Gemini/Groq) for agentic capabilities — local 135M model can't do tool-calling reliably. | Inherited |
| Support both Gemini and Groq | Abstract behind OpenAI-compatible API so students can use either free-tier provider | Inherited |
| Move AgentOps to schoolofdevops/303-agentops | Companion course builds on LLMOps foundation; separate repo isolates dependencies and sequencing. | This repo |
| Drop eval gate from Argo Workflows pipeline (in 302) | Eval gating is contextually agentic. LLMOps pipeline teaches orchestration; eval lives here. | This repo carries the eval gate |

## 4. Validated configs at v0.19.0

These were live-tested on a KIND cluster (16GB-RAM CPU-only, macOS) during 302-llmops Phase 3 (AgentOps Labs Day 2). Source of truth: `.planning/phases/03-agentops-labs-day-2/03-VERIFICATION.md` (transferred to this repo).

### Hermes Agent (Lab 07)
- Image: NousResearch/hermes-agent v0.12.0 (closed binary)
- 3 MCP tool servers wired: `triage`, `treatment_lookup`, `book_appointment`
- Hermes config CM: `course-code/labs/lab-07/solution/k8s/60-hermes-config-cm.yaml`
- Two-phase LLM swap: Lab 07 onward uses Groq `llama-3.3-70b-versatile` OR Gemini `gemini-2.5-flash` via env var `LLM_PROVIDER` + OpenAI-compatible client (no code change between providers).

### Kubernetes Agent Sandbox (Lab 08)
- Sandbox CRDs version: v0.4.3
- Pattern: Sandbox + SandboxWarmPool (`replicas: 2`) + NetworkPolicy + Sandbox Router gateway
- Manifest pointers: `course-code/labs/lab-08/solution/k8s/50-sandbox-template.yaml`, `50-sandbox-warmpool.yaml`, `50-sandbox-router.yaml`, `50-network-policy.yaml`
- Cold-vs-warm timing demo (live measurement, KIND macOS): warm hit `7.95s`, cold refill (warm pool replenish) `25.03s`, cold start `2.54s`. These numbers are evidence-based; they belong in the Lab 08 walkthrough.

### Agent observability (Lab 09)
- Grafana Tempo + OTEL Collector deployed (Helm)
- 3 MCP tools auto-instrumented via OTEL Python SDK
- Cost middleware emits Prometheus counters: `agent_llm_tokens_total{provider,model}` and `agent_llm_cost_usd_total{provider,model}`
- Grafana dashboard auto-discovered via the Tempo datasource ConfigMap
- See `course-code/labs/lab-09/solution/observability/` for the full stack

### Eval gate (Lab 12)
- DeepEval `FaithfulnessMetric` only (single threshold, single decision)
- Eval set: handcrafted dental Q&A pairs at `course-code/labs/lab-12/solution/eval/eval-set.jsonl`
- Judge LLM: Groq `llama-3.3-70b-versatile`
- DAG: data → train → merge → package → eval → commit-tag (eval gate blocks commit-tag step on failure)
- See `course-code/labs/lab-12/solution/deepeval/` for judge wiring

### Guardrails (Lab 13)
- Two layers: MCP middleware (`course-code/labs/lab-13/solution/guardrails/middleware.py`) + Hermes prompt prefix
- Blocklist ConfigMap: `course-code/labs/lab-13/solution/guardrails/blocklist.json`

### Capstone (Lab 13)
- Students ship a guided `insurance_check` MCP tool end-to-end: TDD → GitOps → eval gate → ArgoCD → Grafana
- Solution code: `course-code/labs/lab-13/solution/tools/insurance_check/`
- Test coverage: `test_insurance_check_server.py`
- Live evidence: 6/6 PASS on capstone demo run (recorded in `04-09-SUMMARY.md`)

## 5. Known issues

### D-18 partial compliance (Lab 09 observability)
**Issue:** Hermes Agent is a closed binary (NousResearch v0.12.0). Custom OTEL instrumentation hooks are not exposed.
**Symptom:** Tool spans and retriever spans are visible in Grafana Tempo (auto-instrumented via OTEL Python SDK on the MCP tool servers and retriever). Hermes-internal `agent.request` and `llm.completion` spans are NOT visible.
**Documented in:** Lab 09 walkthrough explicitly calls this out as a known limitation.
**Workaround paths (deferred):** custom Hermes build, alternative agent runtime, OTEL auto-instrumentation via eBPF probe.

### v0.19.x maintenance window
The `v0.19.x` branch on 302-llmops is the long-running maintenance line for v0.19.0 students. AgentOps bug fixes pushed there during the transition window may also be relevant to this repo. Manual port required — there is no automatic sync.

## Where to next

If you are starting a new milestone in this repo:

1. Run `/gsd:milestone` to define the next milestone (or your equivalent planning entry point).
2. Reference this dossier as the inherited baseline; do NOT re-derive the Phase 3 validated facts — they are foundation, not under review.
3. Cross-link any new requirements to the inherited decision they depend on (Hermes choice, Sandbox v0.4.3, two-phase LLM strategy).

If you find a contradiction between this dossier and the live code: trust the code, file an issue, fix the dossier. The dossier is the inherited mental model; the code is what runs.
