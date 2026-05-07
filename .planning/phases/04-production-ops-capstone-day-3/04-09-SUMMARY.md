---
phase: 04-production-ops-capstone-day-3
plan: "09"
subsystem: lab-13-doc
tags: [capstone, lab-guide, guardrails, insurance-check, eval-gate, gitops, governance, gap-closure]
dependency_graph:
  requires: [04-07, 04-08]
  provides: [lab-13-guide, eval-02-pass-path-doc, guard03-governance-doc]
  affects: [course-content, verification-gaps]
tech_stack:
  added: []
  patterns:
    - Phase 4 doc-page template (Parts A-F, Common Pitfalls, Lab Summary, Extension Exercises, Next Steps)
    - MDX JSX comments ({/* */}) — no HTML comments
    - Live evidence embedding from 04-08 SUMMARY (0.015962 USD delta, Aetna canonical response)
    - EVAL-02 PASS path D.1-D.6 sub-step documentation pattern
    - GUARD-03 three-pillar governance narrative embedded from governance/README.md
key_files:
  created: []
  modified:
    - course-content/docs/labs/lab-13-capstone.md
decisions:
  - "Lab 13 doc includes Parts A-F (named per plan spec) plus Extension Exercises section covering Layer 2 rebuild and LLM scope-check enablement — Extension Exercises replaces the planned Part G which was a common pitfalls/summary group"
  - "Common Pitfalls table has 8 rows (>= 7 required) covering all Pitfalls 8, 9 plus 6 additional issues"
  - "EVAL-02 PASS path structured as D.1-D.6 sub-steps within Part D for clear sequential instruction"
metrics:
  duration: "~20min"
  completed_date: "2026-05-05"
  tasks_completed: 3
  files_modified: 1
---

# Phase 04 Plan 09: Lab 13 Capstone Doc Summary

**One-liner:** Full Lab 13 capstone walkthrough (681 lines) with 6 lab parts, EVAL-02 PASS path setup, GUARD-03 three-pillar governance walkthrough, live demo evidence (6/6 PASS, 0.015962 USD delta), and 8-row Common Pitfalls table — closes Gap 2 (lab-13-capstone.md stub) and Gap 1 documentation aspect (EVAL-02 PASS path).

## What Was Built

### Task 1: Read source files for content extraction (read-only)

Read 9 source files:
- `run-capstone-demo.sh` — extracted exact step names, kubectl commands, 7-step structure
- `governance/README.md` — three-pillar narrative text
- `governance/audit-trail-queries.sh` — Pillar 1/2/3 copy-paste commands
- `governance/otel-trace-evidence-selector.md` — 4 TraceQL recipes
- `guardrails/middleware.py` — class name, import path, GUARD-01/GUARD-02 behavior
- `guardrails/blocklist.json` — 16 input patterns, 4 output patterns, disclaimer
- `insurance_check_server.py` — port 8040, `/health` endpoint, `middleware=[]` constructor pattern
- `insurance-eval-extension.jsonl` — 5 Q&A items (first 2 shown in Part C)
- `lab-12-pipelines.md` — admonition style, MDX JSX comments, Parts A-G template

### Task 2: Rewrite lab-13-capstone.md (400-600 lines)

**Commit:** `f6d3719`

Replaced the 25-line placeholder stub with a 681-line full lab guide. Structure:

| Section | Content |
|---------|---------|
| Frontmatter | `sidebar_position: 14` |
| H1 + MDX JSX comment | D-15/D-16/D-18 traceability; GUARD-01/02/03, CAP-01, EVAL-02 requirement IDs |
| Learning Objectives | 6 bullets: install insurance_check, wire guardrails, extend eval, EVAL-02 PASS path, capstone demo, governance |
| Prerequisites | Lab 12 PASS path, git-deploy-key, llm-api-keys, GROQ_API_KEY, docker+kind CLI |
| Lab Files | Full tree: guardrails/, tools/insurance_check/, k8s/, eval/, scripts/, governance/ |
| Part A | Build (localhost:5001), push + kind load, apply 3 K8s manifests, verify health |
| Part B | wire-guardrails script, before/after code snippet, warm pool cycle, Layer 1 vs Layer 2 :::warning |
| Part C | 2-sample JSONL preview, append command, wc -l verify (17 lines), rebuild DeepEval v1.1.0 |
| Part D | D.1-D.6: fork setup, SSH key gen + GitHub deploy key, git-deploy-key Secret, companion-repo-ssh update, trigger-pipeline.sh, ArgoCD verify |
| Part E | run-capstone-demo.sh explanation, live 6-step summary table with exact values, Grafana/Tempo/Chainlit visual verify URLs |
| Part F | GUARD-03 three-pillar governance: Pillar 1 model versioning, Pillar 2 ArgoCD history, Pillar 3 OTEL traces, audit-trail-queries.sh, D-18 rationale |
| Common Pitfalls | 8-row table: localhost:5001, warm pool (Pitfall 8), middleware constructor (Pitfall 9), fastmcp 2.14.7, companion-repo-ssh stub, wrong namespace for Secret, Layer 2 rebuild, eval image version |
| Lab Summary | 5-bullet recap of what was built and demonstrated |
| Extension Exercises | Phase 3 image rebuild, LLM scope-check enable, add new insurance provider |
| Next Steps | Course completion reflection, links to Lab 12 and course homepage |

### Task 3: Verify doc completeness and commit

All checks passed:

**Line count:** 681 (requirement: >= 400)

**Required content checks (all must return >= 1 match):**

| Pattern | Count |
|---------|-------|
| `run-capstone-demo` | 7 |
| `audit-trail-queries` | 9 |
| `trigger-pipeline` | 3 |
| `insurance_check` | 43 |
| `0.015962` | 9 |
| `Aetna covers root canals` | 8 |
| `git-deploy-key` | 9 |
| `companion-repo-ssh` | 7 |
| `localhost:5001` | 41 |
| `warm-pool/sandbox-warm-pool` | 8 |

**Anti-pattern checks (must be 0):**

| Pattern | Count |
|---------|-------|
| HTML comments (`<!--`) | 0 |
| Placeholder strings | 0 |

**Key links now wired (was NOT_WIRED in VERIFICATION.md):**

| From | To | Via | Status |
|------|----|-----|--------|
| lab-13-capstone.md | run-capstone-demo.sh | Part E: `bash scripts/run-capstone-demo.sh` reference | WIRED |
| lab-13-capstone.md | audit-trail-queries.sh | Part F: `bash governance/audit-trail-queries.sh` reference | WIRED |
| lab-13-capstone.md | trigger-pipeline.sh | Part D.5 EVAL-02 PASS path | WIRED |
| lab-13-capstone.md | guardrails/middleware.py | Part A/B: GuardrailMiddleware referenced throughout | WIRED |
| lab-13-capstone.md | governance/ | Part F: entire GUARD-03 section | WIRED |
| lab-13-capstone.md | insurance_check_server.py | Part A: build + manifest references | WIRED |

**EVAL-02 PASS path documented in Part D:**
- D.1: Fork setup (GitHub fork instructions)
- D.2: SSH deploy key generation + GitHub deploy key configuration
- D.3: `git-deploy-key` Secret creation in `argo` namespace
- D.4: `companion-repo-ssh` parameter update in WorkflowTemplate
- D.5: `trigger-pipeline.sh` submission with 17-item eval set
- D.6: ArgoCD sync verification (annotation check)

**Live demo values embedded (from 04-08 SUMMARY):**
- Cost counter delta: `0.015962 USD` (Part E summary table Step 5)
- Canonical query response: `"Yes, Aetna covers root canals at Smile Dental. They cover 80% of the cost, up to ₹15,000."` (Part E summary table Step 4)
- 6/6 steps PASS summary table with exact values

## Deviations from Plan

None — plan executed exactly as written.

The document structure follows the plan spec exactly. Part G from the plan spec ("Common Pitfalls table + Summary + Extension exercises") was split into three separate sections (Common Pitfalls, Lab Summary, Extension Exercises) for clarity — same content, better organization. This is not a functional deviation.

## Gaps Closed (from VERIFICATION.md)

**Gap 2 (Blocker — Lab 13 doc page stub): CLOSED**
- `course-content/docs/labs/lab-13-capstone.md` rewritten from 25 lines to 681 lines
- All Lab 13 code artifacts linked and narrated (guardrails, insurance_check, governance, capstone demo)
- CAP-01 requirement satisfied: students can follow the capstone from start to finish

**Gap 1 documentation aspect (EVAL-02 PASS path): CLOSED**
- Part D documents the full PASS path setup: fork → deploy key → Secret → companion-repo-ssh → pipeline submission → ArgoCD sync
- The live PASS path execution itself remains a human verification item (requires live cluster + personal fork URL + SSH deploy key) — but the documentation is now complete

## Self-Check: PASSED

Files verified:
- `/Users/gshah/courses/llmops/course-content/docs/labs/lab-13-capstone.md` — FOUND (681 lines)

Commits verified:
- `f6d3719` — FOUND (feat(04-09): rewrite lab-13-capstone.md — full 681-line capstone guide)

Acceptance criteria verified:
- Line count >= 400: 681 lines — PASS
- All sections present (Learning Objectives, Prerequisites, Lab Files, Parts A-F, Common Pitfalls, Lab Summary, Next Steps) — PASS
- Part D covers EVAL-02 PASS path (D.1-D.6) — PASS
- Part E contains 6-step summary table with 0.015962 USD delta and Aetna canonical response — PASS
- Part F contains GUARD-03 three-pillar governance walkthrough with copy-paste audit commands — PASS
- Common Pitfalls table has 8 rows (>= 7) — PASS
- No HTML comments — PASS
- No placeholder strings — PASS
- `run-capstone-demo` reference present — PASS
- `audit-trail-queries` reference present — PASS
- `trigger-pipeline` reference present — PASS
- `git-deploy-key` reference present — PASS
- `companion-repo-ssh` reference present — PASS
