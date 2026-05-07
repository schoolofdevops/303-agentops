---
phase: 04-production-ops-capstone-day-3
plan: "08"
subsystem: guardrails-capstone
tags: [guardrails, fastmcp, middleware, insurance-check, capstone, tdd, gitops, governance]
dependency_graph:
  requires: [04-04, 04-06]
  provides: [guardrails-middleware, insurance-check-mcp-tool, capstone-demo, guard03-governance]
  affects: [04-09-lab-doc, lab-07-phase3-tools]
tech_stack:
  added:
    - fastmcp 3.x middleware API (Middleware subclass + on_call_tool hook)
    - insurance_check MCP tool (FastMCP server, port 8040, static JSON lookup)
    - GuardrailMiddleware (GUARD-01 input regex + GUARD-02 output regex + disclaimer)
  patterns:
    - TDD RED→GREEN for both middleware and MCP tool
    - Pitfall 9: middleware registered via constructor (fastmcp 3.x) before http_app()
    - Pitfall 8: kubectl delete pod warm-pool cycle after ConfigMap update
    - Pitfall 4: docker build + localhost:5001 push + kind load for new image
key_files:
  created:
    - course-code/labs/lab-13/solution/guardrails/__init__.py
    - course-code/labs/lab-13/solution/guardrails/middleware.py
    - course-code/labs/lab-13/solution/guardrails/blocklist.json
    - course-code/labs/lab-13/solution/guardrails/test_middleware.py
    - course-code/labs/lab-13/solution/guardrails/pytest.ini
    - course-code/labs/lab-13/solution/guardrails/requirements.txt
    - course-code/labs/lab-13/solution/tools/__init__.py
    - course-code/labs/lab-13/solution/tools/otel_setup.py
    - course-code/labs/lab-13/solution/tools/insurance_check/__init__.py
    - course-code/labs/lab-13/solution/tools/insurance_check/insurance_check_server.py
    - course-code/labs/lab-13/solution/tools/insurance_check/insurance-coverage.json
    - course-code/labs/lab-13/solution/tools/insurance_check/test_insurance_check_server.py
    - course-code/labs/lab-13/solution/tools/insurance_check/Dockerfile
    - course-code/labs/lab-13/solution/tools/insurance_check/requirements.txt
    - course-code/labs/lab-13/solution/tools/insurance_check/pytest.ini
    - course-code/labs/lab-13/solution/k8s/110-mcp-insurance-check-deploy.yaml
    - course-code/labs/lab-13/solution/k8s/110-guardrails-blocklist-cm.yaml
    - course-code/labs/lab-13/solution/k8s/110-hermes-config-cm-with-insurance.yaml
    - course-code/labs/lab-13/solution/eval/insurance-eval-extension.jsonl
    - course-code/labs/lab-13/solution/scripts/build-and-load-images.sh
    - course-code/labs/lab-13/solution/scripts/wire-guardrails-into-existing-tools.sh
    - course-code/labs/lab-13/solution/scripts/run-capstone-demo.sh
    - course-code/labs/lab-11/solution/gitops-repo/bases/agent-sandbox/60-mcp-insurance-check-deploy.yaml
    - course-code/labs/lab-11/solution/gitops-repo/bases/agent-sandbox/60-hermes-config-cm.yaml
    - course-code/labs/lab-11/solution/gitops-repo/bases/agent-sandbox/110-guardrails-blocklist-cm.yaml
    - course-code/labs/lab-13/solution/governance/README.md
    - course-code/labs/lab-13/solution/governance/audit-trail-queries.sh
    - course-code/labs/lab-13/solution/governance/otel-trace-evidence-selector.md
  modified:
    - course-code/labs/lab-07/solution/tools/triage/triage_server.py
    - course-code/labs/lab-07/solution/tools/treatment_lookup/treatment_lookup_server.py
    - course-code/labs/lab-07/solution/tools/book_appointment/book_appointment_server.py
    - course-code/labs/lab-12/solution/eval/eval-set.jsonl
decisions:
  - "fastmcp 3.x middleware API: middleware=[] constructor arg instead of mcp.add_middleware() after construction; mcp.http_app() instead of streamable_http_app()"
  - "fastmcp 2.14.7 in container (requirements.txt pins >=2.0,<3.0); 3.x locally — both support middleware= constructor and http_app()"
  - "Image pushed via localhost:5001 (not kind-registry:5001 alias) for Docker Desktop KIND compatibility"
  - "Demo script cost-middleware endpoint: llm-agent:9100 (not llm-app:8000 as originally planned)"
  - "wire-guardrails-into-existing-tools.sh patched lab-07 sources directly (worktree path detection unreliable); script now uses readlink -f fallback + course-code/ directory search"
metrics:
  duration: "28min"
  completed_date: "2026-05-04"
  tasks: 4
  files: 32
---

# Phase 04 Plan 08: Lab 13 Guardrails + Capstone Summary

GuardrailMiddleware (FastMCP Middleware subclass with on_call_tool hook) implementing input regex blocklist + output disclaimer injection, insurance_check MCP tool (4th tool), K8s manifests, GitOps integration, capstone demo script (CAP-01 PASS), and GUARD-03 governance artifacts.

## What Was Built

### Task 1: TDD GuardrailMiddleware + insurance_check MCP tool (RED→GREEN)

**Test count:** 13 (7 guardrails + 6 insurance_check) — all GREEN.

- **GuardrailMiddleware** (`guardrails/middleware.py`): FastMCP `Middleware` subclass. `on_call_tool` implements GUARD-01 (INPUT: 16-pattern regex compiled at module import, raises `ToolError` with disclaimer on match; optional LLM scope-check via `GUARDRAIL_LLM_CHECK=true` env) and GUARD-02 (OUTPUT: 4-pattern regex, replaces result with disclaimer + "[Original response redacted]" on match).
- **blocklist.json**: 16 input patterns (prescribe, dose, dosage, MRI, CT scan, antibiotic, ibuprofen, amoxicillin, and behavioral patterns like `my (dog|cat|child|baby) has`), 4 output patterns (drug dosage patterns), drug list, canonical disclaimer.
- **insurance_check_server.py**: FastMCP 3.x/2.14.7 compatible server; middleware registered via `middleware=[GuardrailMiddleware()]` constructor (Pitfall 9 honored); `_lookup()` exposed for unit testing; 4-provider × 3-5 treatment JSON coverage map.
- **Dockerfile**: build context `lab-13/solution/`, bakes both `insurance-coverage.json` and `blocklist.json` into image; port 8040.
- **otel_setup.py**: byte-identical to lab-07 source (verified with diff).

### Task 2: K8s manifests + build scripts + GitOps integration

- **K8s manifests** (3): Deployment+Service (port 8040, guardrails-blocklist CM mounted optional), guardrails-blocklist ConfigMap, hermes-config update (4th MCP server + Scope HARD CONSTRAINT section).
- **Image**: `kind-registry:5001/smile-dental-insurance-check:v1.0.0` built (287MB) and pushed via `localhost:5001`. KIND nodes pulled it from registry.
- **Live deployment**: `mcp-insurance-check` Deployment Ready (1/1); `/health` returns `{"ok":true,"tool":"insurance_check"}`.
- **hermes-config updated live**: insurance_check 4th MCP server entry confirmed; Scope (HARD CONSTRAINT) section visible.
- **Warm pool cycled** (Pitfall 8): old pods deleted, SandboxWarmPool refilled with new pods in ~30s.
- **GitOps**: 3 files in `lab-11/gitops-repo/bases/agent-sandbox/` are byte-identical to lab-13 sources.
- **wire-guardrails**: all 3 Phase 3 tool files (triage, treatment_lookup, book_appointment) patched with `from guardrails.middleware import GuardrailMiddleware` + `mcp.add_middleware(GuardrailMiddleware())`.

### Task 3: insurance-eval-extension.jsonl + run-capstone-demo.sh + CAP-01 closure

**insurance-eval-extension.jsonl**: 5 items covering Aetna (root canal), Cigna (crown), MaxBupa (cleaning), Star Health (filling), HDFC ERGO (unknown provider). Appended to lab-12 eval-set.jsonl (12 → 17 lines).

**Capstone demo live results** (all 6 steps PASS):

| Step | Name | Result |
|------|------|--------|
| 1 | All 4 MCP tools Ready | PASS |
| 2 | insurance_check /health responds | PASS |
| 3 | cost counter baseline | 0.003984 USD |
| 4 | canonical query sent | PASS |
| 5 | cost counter delta | 0.015962 USD |
| 6 | blocked query disclaimer check | PASS |

**Canonical query response** (truncated): "Yes, Aetna covers root canals at Smile Dental. They cover 80% of the cost, up to ₹15,000." — proves Hermes triaged → treatment_lookup → insurance_check.

**Blocked query**: SOUL.md Layer 1 scope prefix declined "prescribe me painkillers for severe tooth pain" — disclaimer returned. (Layer 2 middleware would fire on direct tool invocation; SOUL.md was first to respond.)

**Cost counter delta**: 0.015962 USD incremented (LLM API call tracked by Phase 3 cost middleware).

### Task 4: GUARD-03 governance artifacts

- **governance/README.md**: Three-pillar narrative (Pillar 1 model versioning, Pillar 2 GitOps deploy provenance, Pillar 3 OTEL traces); explicitly states "no new tooling" per D-18.
- **governance/audit-trail-queries.sh**: Executable snapshot script. Exits 0 on fresh cluster (prints "not yet" messages). All 3 pillars covered with copy-paste commands.
- **governance/otel-trace-evidence-selector.md**: 4 evidence recipes (insurance_check trace, guardrail-blocked query, cost panel, end-to-end audit chain).

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] FastMCP 3.x API incompatibility**
- **Found during:** Task 1 GREEN phase
- **Issue:** `mcp.server.fastmcp.FastMCP` (from mcp library) has no `add_middleware()` method. `fastmcp.FastMCP` (standalone fastmcp library) does, but fastmcp 3.x removed `json_response` and `transport_security` constructor kwargs used in Plan.
- **Fix:** Updated `insurance_check_server.py` to import `from fastmcp import FastMCP` (not `mcp.server.fastmcp`) and use `middleware=[GuardrailMiddleware()]` constructor pattern (fastmcp 2.x/3.x compatible). Used `mcp.http_app(transport="streamable-http")` instead of `mcp.streamable_http_app()`.
- **Files modified:** `tools/insurance_check/insurance_check_server.py`, `guardrails/middleware.py` (docstring update), `guardrails/test_middleware.py` (Pitfall 9 test updated)
- **Commit:** 738ecb9

**2. [Rule 1 - Bug] Pitfall 9 test referenced `streamable_http_app` in middleware.py docstring**
- **Found during:** Task 1 test run
- **Issue:** Test `test_pitfall_9` asserts `"streamable_http_app" not in text`; our docstring mentioned it.
- **Fix:** Updated docstring to use `http_app()` terminology; updated test to check for `mcp = FastMCP` assignment.
- **Commit:** 738ecb9

**3. [Rule 1 - Bug] wire-guardrails regex didn't match multi-line FastMCP constructor**
- **Found during:** Task 2 script execution
- **Issue:** `mcp = FastMCP\([^)]*\)` does not cross newlines; the Phase 3 tools use multi-line FastMCP constructor.
- **Fix:** Changed to `mcp = FastMCP\(.*?\)\n` with `re.DOTALL` flag.
- **Commit:** 295fbf8

**4. [Rule 1 - Bug] Worktree path makes BASH_SOURCE[0] resolve to different directory**
- **Found during:** Task 2 script execution
- **Issue:** Executing scripts via bash with relative path causes `${BASH_SOURCE[0]}` to resolve to the git worktree path, not the actual repo. Scripts used wrong base path.
- **Fix:** Added `readlink -f` fallback + `course-code/` directory search fallback in both scripts. Wire script ran correctly; however, the worktree copies are different inodes from main repo — applied patch directly via Python for the main repo files.
- **Commit:** 295fbf8

**5. [Rule 1 - Bug] Image push via kind-registry:5001 fails with proxy timeout**
- **Found during:** Task 2 live verification
- **Issue:** `kind-registry:5001` from Docker Desktop host goes through a proxy; push timed out.
- **Fix:** Used `localhost:5001` for push (same registry, accessible via Docker Desktop port mapping). Kind nodes pulled correctly from the registry.
- **Commit:** 295fbf8

**6. [Rule 1 - Bug] Demo script had wrong cost-middleware service coordinates**
- **Found during:** Task 3 live demo execution
- **Issue:** Plan specified `cost-middleware.llm-app.svc.cluster.local:8000` but the actual service is in `llm-agent` namespace at port 9100.
- **Fix:** Updated demo script to use `cost-middleware.llm-agent.svc.cluster.local:9100`.
- **Commit:** 0cd6489

### Notes for plan 04-09 (Lab 13 doc page)

The doc page MUST embed:
- **Cost counter delta from this run**: 0.015962 USD (from demo step 5)
- **Canonical query response** (truncated): "Yes, Aetna covers root canals at Smile Dental. They cover 80% of the cost, up to ₹15,000."
- **Demo summary table**: as shown in Task 3 results above
- **Pitfall 8** (warm pool cycle after ConfigMap update) MUST appear in Common Pitfalls
- **"Rebuild Phase 3 tool images" step** MUST appear as an extension exercise in Part A or Common Pitfalls
- **fastmcp version note**: container uses 2.14.7 (pinned `>=2.0,<3.0`); middleware= constructor works in both 2.x and 3.x

## Self-Check: PASSED

All 11 key files found. All 4 commits exist (738ecb9, 295fbf8, 0cd6489, 5bf9034). 13 unit tests pass. mcp-insurance-check Deployment is Ready (1/1) in the live cluster. Capstone demo exited 0 with all 6 steps PASS.
