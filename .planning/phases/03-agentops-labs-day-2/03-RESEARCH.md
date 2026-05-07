# Phase 3: AgentOps Labs (Day 2) - Research

**Researched:** 2026-05-02
**Domain:** Hermes Agent + MCP servers + Kubernetes Agent Sandbox + OTEL/Tempo
**Confidence:** MEDIUM (several components are v0.x alpha APIs; Hermes integration has a critical mismatch documented below)

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- D-01: Use upstream `hermes-agent` container image as-is. Students provide config + register tools — no fork, no rewrite.
- D-02: Tools surfaced as **MCP servers** (3 separate processes: `triage`, `treatment_lookup`, `book_appointment`). Hermes connects via MCP protocol.
- D-03: Session memory = stateless per-session. No persistent memory backend.
- D-04: Both **Groq** and **Gemini** supported side-by-side. Student sets `GROQ_API_KEY` OR `GEMINI_API_KEY` (or `GOOGLE_API_KEY`). Both consumed via OpenAI-compatible base URL.
- D-05: Agent deployed as **per-session Sandbox** claimed from `SandboxWarmPool`.
- D-06: `SandboxWarmPool` replicas=2. Lab 08 demos cold-vs-warm by scaling pool to 0.
- D-07: Sandbox networking = **NetworkPolicy egress allow-list**. Allow only: `rag-retriever.llm-app.svc` + `api.groq.com` + `generativelanguage.googleapis.com`.
- D-08: Gateway exposure = **Chainlit UI is the front door**. Chainlit calls Sandbox via Sandbox Gateway (cluster-internal).
- D-09: `triage` MCP tool = LLM-prompted classifier.
- D-10: `treatment_lookup` MCP tool = wraps existing RAG retriever `/search` endpoint.
- D-11: `book_appointment` MCP tool = ConfigMap-backed JSON in `llm-app` namespace.
- D-12: Canonical demo = "severe tooth pain since yesterday" → triage → lookup → book.
- D-13: **Lab 07 = Agent core (Docker Compose)**. Local-first, no K8s.
- D-14: **Lab 08 = K8s Agent Sandbox** + WarmPool + NetworkPolicy + Gateway.
- D-15: **Lab 09 = OTEL collector + Grafana Tempo** + agent metrics + cost dashboard.
- D-16: Trace backend = Grafana Tempo. Helm chart `grafana/tempo`.
- D-17: Cost tracking = Prometheus counters (`agent_llm_tokens_total`, `agent_llm_cost_usd_total`).
- D-18: OTEL span tree = hierarchical: `agent.request` → `llm.completion` + `tool.invoke` → `mcp.call` + `retriever.search`.
- D-19: vLLM scaled to 0 (manifest stays for Day 3 autoscaling).
- D-20: Wind-down step lives at end of Lab 06.

### Claude's Discretion
- Exact wording + commands for Lab 06 wind-down section
- Symmetric "scale vLLM back up" prelude in Phase 4
- Container build / image registry strategy for the 3 MCP tool images
- Hermes container image source / tag
- Static USD price table values
- Sandbox CRD version + warm-pool spec syntax
- MCP transport choice within K8s
- Chainlit changes for Day 2
- OTEL collector deploy mode (DaemonSet vs Deployment)
- Tempo storage backend (in-memory for KIND)

### Deferred Ideas (OUT OF SCOPE)
- Persistent agent memory across sessions
- Multi-agent coordination via Sandbox
- Langfuse trace dashboard
- Code-interpreter / shell tool inside Sandbox
- Real calendar/EHR integration for booking
- Custom Hermes fork
- Jaeger as alternative trace backend
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| AGENT-01 | Hermes Agent configured with Smile Dental custom tools (triage, treatment_lookup, book_appointment) | MCP server skeleton + Hermes MCP config format documented in §Focus 1 and §Focus 2 |
| AGENT-02 | Hermes Agent connected to free-tier LLM API (Gemini or Groq — student choice, OpenAI-compatible) | Groq/Gemini base URLs, model IDs, env vars documented in §Focus 7 |
| AGENT-03 | Hermes Agent integrated with existing RAG retriever as a tool | treatment_lookup wraps existing `/search`; FastAPI endpoint spec documented in §Focus 8 |
| AGENT-04 | Agent demonstrates multi-step workflow (symptom → triage → treatment info → book appointment) | Confirmed via Hermes tool-chaining; Docker Compose lab structure in §Lab 07 |
| SANDBOX-01 | Kubernetes Agent Sandbox CRD installed on KIND cluster | Install manifests + KIND caveats in §Focus 3 |
| SANDBOX-02 | Hermes Agent deployed as a Sandbox resource with isolation | Sandbox YAML pattern in §Focus 3; NetworkPolicy caveat in §Focus 4 |
| SANDBOX-03 | SandboxWarmPool configured for fast agent startup | SandboxWarmPool YAML + cold-vs-warm demo in §Focus 3 |
| SANDBOX-04 | Agent accessible via gateway (Sandbox stable identity + networking) | Sandbox Router + SandboxDirectConnectionConfig in §Focus 3 |
| OBS-05 | Agent observability — tool-call traces, API cost tracking, latency per tool | Prometheus counter pattern + cost ConfigMap in §Focus 6 and §Focus 7 |
| OBS-06 | OpenTelemetry (OTEL) instrumentation for distributed tracing across agent → retriever → LLM | Python OTEL span hierarchy + MCP context propagation in §Focus 6 |
| OBS-07 | OTEL collector deployed on K8s, traces visualized in Grafana Tempo or Jaeger | Helm charts + values.yaml skeletons in §Focus 5 |
</phase_requirements>

---

## Summary

Phase 3 integrates three major new technology domains: (1) Hermes Agent as an OpenAI-compatible API gateway with MCP tool registration, (2) Kubernetes Agent Sandbox for per-session isolation with WarmPool, and (3) OTEL distributed tracing with Grafana Tempo for end-to-end span visibility.

**Critical architectural finding:** Hermes Agent is NOT a REST API framework for building custom agents — it is a self-improving, persistent personal agent that exposes an OpenAI-compatible `/v1/chat/completions` endpoint via its `gateway run` command. The correct integration pattern is: Chainlit sends POST requests to Hermes gateway endpoint; Hermes executes the agentic workflow using its configured tools (registered as MCP servers); MCP tool servers run as separate processes/pods. This aligns with D-01 through D-08 but requires carefully constructing the Hermes configuration (`config.yaml` + `.env`) rather than writing agent logic.

**Second critical finding:** kindnet (KIND's default CNI) does NOT support NetworkPolicy enforcement. D-07 requires replacing kindnet with Cilium or Calico, or omitting NetworkPolicy enforcement with a note that it works on real clusters. See §Focus 4 for recommended approach.

**Third finding:** The Kubernetes Agent Sandbox Router uses the Python client (`k8s-agent-sandbox==0.4.3`) internally — Chainlit would call a `SandboxDirectConnectionConfig`-aware endpoint rather than a traditional K8s Service. The sandbox_router YAML must be deployed; it is the "Gateway" per D-08.

**Primary recommendation:** Lab 07 (Docker Compose) is the straightforward path — run `nousresearch/hermes-agent:latest` container with `gateway run` command, wire 3 MCP servers via `config.yaml`, and point Chainlit at port 8642. Lab 08 promotes this into K8s using Agent Sandbox CRDs (v0.4.3) with a pre-warmed pool. Lab 09 adds OTEL instrumentation to the MCP tool servers and Hermes configuration (agent itself has limited built-in OTEL support; instrument at the MCP tool boundaries).

---

## Focus 1: Hermes Agent Integration Mechanics

### What Hermes Agent Actually Is

**Repository:** `github.com/NousResearch/hermes-agent` (confirmed exists, MIT licensed, Python 88%, actively maintained as of May 2026)
**Docker image:** `nousresearch/hermes-agent:latest` (2.4 GB; only `latest` tag published to Docker Hub)
**Stars:** 47k+ (confirmed)
**Python version inside image:** 3.11

Hermes is a **self-improving autonomous agent** — not an agent framework for building custom agents. It provides:
- A CLI (`hermes`) for interactive use
- A gateway/API server (`hermes gateway run` or `hermes gateway`) that exposes an OpenAI-compatible endpoint on port 8642
- 40+ built-in tools (web search, browser automation, code execution, file management)
- MCP protocol support for adding external tools
- Persistent memory + session management

For this course, the integration pattern is:
```
Chainlit UI  →  POST /v1/chat/completions  →  Hermes gateway (port 8642)
                                                    ↓ Hermes agent loop
                                              MCP tool servers (3 containers)
                                                    ↓
                                              Groq / Gemini API
```

### Key Configuration Files

Hermes stores all config in `/opt/data/` inside Docker (maps to `~/.hermes/` on host):
- `/opt/data/.env` — API keys and secrets
- `/opt/data/config.yaml` — model, MCP servers, tool settings, agent behavior
- `/opt/data/SOUL.md` — system prompt / agent identity

**Priority chain:** CLI args > `config.yaml` > `.env` > built-in defaults

### Enabling the API Server (Critical for K8s)

Add to `/opt/data/.env`:
```bash
API_SERVER_ENABLED=true
API_SERVER_KEY=smile-dental-course-key
API_SERVER_HOST=0.0.0.0     # bind to all interfaces (required for K8s/Docker)
```

Start with: `hermes gateway` (or `hermes gateway run` in older docs)
Port: **8642** (OpenAI-compatible at `POST /v1/chat/completions`)

**Security note:** When binding to 0.0.0.0, `API_SERVER_KEY` is mandatory. Chainlit sends `Authorization: Bearer smile-dental-course-key`.

### LLM Provider Configuration

For Groq (recommended for course — faster inference, clear free-tier limits):
```bash
# in /opt/data/.env
GROQ_API_KEY=gsk_...
```
```yaml
# in /opt/data/config.yaml
model:
  default: groq/llama-3.3-70b-versatile
  provider: groq
```

For Gemini:
```bash
# in /opt/data/.env
GOOGLE_API_KEY=AIza...
```
```yaml
# in /opt/data/config.yaml
model:
  default: google/gemini-2.5-flash
  provider: gemini
```

**CRITICAL:** Hermes requires a model with **at least 64,000 token context window**. This is enforced at startup (`ValueError: context_length below MINIMUM_CONTEXT_LENGTH`). Both `llama-3.3-70b-versatile` (128K context) and `gemini-2.5-flash` (1M context) satisfy this requirement. SmolLM2-135M does NOT and must be fully scaled down (D-19) before Lab 07.

### MCP Server Configuration in Hermes

MCP servers configured in `config.yaml` under `mcp_servers`:

```yaml
# /opt/data/config.yaml
mcp_servers:
  triage:
    url: "http://mcp-triage:8010/mcp"
  treatment_lookup:
    url: "http://mcp-treatment-lookup:8020/mcp"
  book_appointment:
    url: "http://mcp-book-appointment:8030/mcp"
```

Hermes prefixes MCP tools as `mcp_<server_name>_<tool_name>` internally. The agent discovers them at startup.

For Lab 07 (Docker Compose, local stdio), use stdio transport instead:
```yaml
mcp_servers:
  triage:
    command: "python"
    args: ["-m", "tools.triage_server"]
  treatment_lookup:
    command: "python"
    args: ["-m", "tools.treatment_lookup_server"]
  book_appointment:
    command: "python"
    args: ["-m", "tools.book_appointment_server"]
```

**Transport recommendation:**
- Lab 07 (Docker Compose): **stdio** (simpler, each container runs tool server as subprocess)
- Lab 08 (K8s): **Streamable HTTP** (`url:` key pointing to pod-to-pod Service URL)

### Agent Behavior Configuration

```yaml
# /opt/data/config.yaml
agent:
  max_turns: 10          # limit tool-call chain for course demos
  disabled_toolsets: [memory, web, browser, code]  # disable built-in tools not needed

compression:
  enabled: false         # disable for shorter sessions

display:
  streaming: false       # simpler for API server mode
```

### System Prompt (Smile Dental Identity)

Create `/opt/data/SOUL.md`:
```markdown
You are the Smile Dental Clinic AI assistant. You help patients with:
1. Triage: assess symptom severity (severe/urgent/routine)
2. Treatment lookup: find relevant treatment information
3. Appointment booking: schedule consultations

Always use your tools in sequence: triage symptom → lookup treatment → book appointment.
Be concise, professional, and reassuring.
```

### Resource Requirements for K8s

- Container: ~1-2 GB RAM (no browser tools enabled)
- CPU: 0.5-1 core (mostly idle; work done by remote LLM API)
- Compatible with CPU-only KIND cluster
- No GPU required (LLM calls go to Groq/Gemini cloud)

**Confidence:** MEDIUM — Docker image confirmed at 2.4 GB, `latest` tag only, port 8642 confirmed. API server `API_SERVER_HOST=0.0.0.0` pattern confirmed via docs. Exact `hermes gateway run` vs `hermes gateway` command: docs show both; safest to use `hermes gateway` as the entrypoint CMD.

---

## Focus 2: MCP Server Skeletons

### Python MCP SDK

**Package:** `mcp` (PyPI)
**Current version:** 1.27.0 (released 2026-04-02)
**Install:** `pip install "mcp[cli]"` or `uv pip install "mcp[cli]"`

FastMCP is the high-level API within the same package:
```python
from mcp.server.fastmcp import FastMCP
```

### Transport for K8s Pods (Streamable HTTP)

Streamable HTTP is the correct transport for K8s pod-to-pod communication (MCP spec 2025-03-26). Each MCP tool runs as a separate FastAPI/FastMCP service:

```python
# tools/triage_server.py
from mcp.server.fastmcp import FastMCP
import httpx, json, os

mcp = FastMCP("triage", json_response=True)

LLM_BASE_URL = os.environ.get("LLM_BASE_URL", "https://api.groq.com/openai/v1")
LLM_API_KEY  = os.environ.get("LLM_API_KEY", "")
LLM_MODEL    = os.environ.get("LLM_MODEL", "llama-3.3-70b-versatile")

TRIAGE_PROMPT = """You are a dental triage assistant.
Classify the symptom severity as one of: severe, urgent, routine.
Respond ONLY with a JSON object: {"severity": "severe"|"urgent"|"routine", "reason": "..."}
Symptom: {symptom}"""

@mcp.tool()
async def triage(symptom: str) -> dict:
    """Classify dental symptom severity (severe/urgent/routine).

    Args:
        symptom: Patient's symptom description in natural language.
    """
    async with httpx.AsyncClient(timeout=30) as client:
        resp = await client.post(
            f"{LLM_BASE_URL}/chat/completions",
            headers={"Authorization": f"Bearer {LLM_API_KEY}"},
            json={
                "model": LLM_MODEL,
                "messages": [
                    {"role": "user", "content": TRIAGE_PROMPT.format(symptom=symptom)}
                ],
                "max_tokens": 100,
                "temperature": 0.1,
            },
        )
        resp.raise_for_status()
        text = resp.json()["choices"][0]["message"]["content"]
        return json.loads(text)


if __name__ == "__main__":
    # K8s mode: Streamable HTTP on port 8010
    import uvicorn
    app = mcp.streamable_http_app()
    uvicorn.run(app, host="0.0.0.0", port=8010)
```

```python
# tools/treatment_lookup_server.py
from mcp.server.fastmcp import FastMCP
import httpx, os

mcp = FastMCP("treatment_lookup", json_response=True)

RETRIEVER_URL = os.environ.get(
    "RETRIEVER_URL",
    "http://rag-retriever.llm-app.svc.cluster.local:8001"
)

@mcp.tool()
async def treatment_lookup(treatment_name: str, k: int = 3) -> list[dict]:
    """Look up Smile Dental treatment information from the knowledge base.

    Args:
        treatment_name: Name or description of the dental treatment to look up.
        k: Number of relevant documents to retrieve (default 3).
    """
    async with httpx.AsyncClient(timeout=15) as client:
        resp = await client.post(
            f"{RETRIEVER_URL}/search",
            json={"query": treatment_name, "k": k},
        )
        resp.raise_for_status()
        return resp.json().get("hits", [])


if __name__ == "__main__":
    import uvicorn
    app = mcp.streamable_http_app()
    uvicorn.run(app, host="0.0.0.0", port=8020)
```

```python
# tools/book_appointment_server.py
from mcp.server.fastmcp import FastMCP
import json, os, datetime
from kubernetes import client as k8s_client, config as k8s_config

mcp = FastMCP("book_appointment", json_response=True)

NAMESPACE = os.environ.get("BOOKING_NAMESPACE", "llm-app")
CM_NAME   = os.environ.get("BOOKING_CM_NAME",    "bookings")

def _patch_bookings_cm(booking: dict) -> None:
    """Append booking to ConfigMap data.bookings JSON list."""
    # Load in-cluster config (pod ServiceAccount)
    k8s_config.load_incluster_config()
    v1 = k8s_client.CoreV1Api()
    # Read current CM
    cm = v1.read_namespaced_config_map(CM_NAME, NAMESPACE)
    current_json = cm.data.get("bookings", "[]")
    bookings = json.loads(current_json)
    bookings.append(booking)
    # Patch
    v1.patch_namespaced_config_map(
        CM_NAME, NAMESPACE,
        {"data": {"bookings": json.dumps(bookings, indent=2)}}
    )

@mcp.tool()
def book_appointment(
    patient_name: str,
    treatment: str,
    urgency: str,
    preferred_date: str = "soonest available",
) -> dict:
    """Book a dental appointment at Smile Dental Clinic.

    Args:
        patient_name: Full name of the patient.
        treatment: Treatment or procedure name.
        urgency: Urgency level from triage (severe/urgent/routine).
        preferred_date: Preferred appointment date or 'soonest available'.

    Returns:
        Booking confirmation with appointment_id.
    """
    booking = {
        "appointment_id": f"SD-{datetime.datetime.utcnow().strftime('%Y%m%d%H%M%S')}",
        "patient_name": patient_name,
        "treatment": treatment,
        "urgency": urgency,
        "preferred_date": preferred_date,
        "status": "confirmed",
        "created_at": datetime.datetime.utcnow().isoformat(),
    }
    try:
        _patch_bookings_cm(booking)
        booking["storage"] = "configmap"
    except Exception as e:
        # Fallback: return booking without K8s persistence (Lab 07 local mode)
        booking["storage"] = f"local-only (K8s unavailable: {e})"
    return booking


if __name__ == "__main__":
    import uvicorn
    app = mcp.streamable_http_app()
    uvicorn.run(app, host="0.0.0.0", port=8030)
```

### Lab 07 stdio variant (Docker Compose)

For Lab 07, tools run in the same Docker network and Hermes connects via stdio subprocess. The MCP server code is identical but invoked as:
```bash
python -m tools.triage_server --transport stdio
```
Or configured in `config.yaml` with `command:` / `args:` instead of `url:`.

**Streamable HTTP entrypoint pattern:**
```python
if __name__ == "__main__":
    import sys
    transport = sys.argv[1] if len(sys.argv) > 1 else "streamable-http"
    if transport == "stdio":
        mcp.run(transport="stdio")
    else:
        import uvicorn
        uvicorn.run(mcp.streamable_http_app(), host="0.0.0.0", port=int(os.environ.get("PORT", 8010)))
```

### MCP Server Dockerfile Pattern

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir mcp[cli] httpx uvicorn kubernetes
COPY tools/ tools/
EXPOSE 8010
CMD ["python", "-m", "tools.triage_server"]
```

**Confidence:** HIGH — mcp 1.27.0 confirmed from PyPI. FastMCP + streamable-http transport confirmed working per SDK docs and multiple 2025-2026 sources. `mcp.streamable_http_app()` is the correct FastMCP method for running as HTTP server.

---

## Focus 3: Kubernetes Agent Sandbox

### Critical Status Update

**Project:** `github.com/kubernetes-sigs/agent-sandbox`
**Latest version:** v0.4.3 (released April 28, 2026)
**Python SDK:** `k8s-agent-sandbox==0.4.3` (confirmed on PyPI)
**API maturity:** v1alpha1 — breaking changes occurred between v0.3.x and v0.4.x
**KIND support:** Explicitly confirmed in official docs ("KinD" listed as installation target)

### What "Gateway" (D-08) Actually Is

The Agent Sandbox project uses a **Sandbox Router** component (not a K8s Gateway API resource). This is the stable entry point that Chainlit connects to. Key facts:
- The Router runs as a standard K8s Deployment + Service
- Chainlit (or any client) talks to the Router via the Python SDK or HTTP
- The Router routes requests to individual pre-warmed Sandbox pods
- There is no separate "Gateway" CRD — the Router IS the gateway

D-08 says "Chainlit calls Sandbox via the Sandbox Gateway resource (cluster-internal)." In practice, this means Chainlit calls the Sandbox Router Service (ClusterIP), which routes to the appropriate pre-warmed Sandbox pod.

### CRD API Versions

| Resource | APIVersion | Notes |
|----------|-----------|-------|
| Sandbox | `agents.x-k8s.io/v1alpha1` | Core CRD |
| SandboxTemplate | `extensions.agents.x-k8s.io/v1alpha1` | Extension CRD |
| SandboxWarmPool | `extensions.agents.x-k8s.io/v1alpha1` | Extension CRD |
| SandboxClaim | `extensions.agents.x-k8s.io/v1alpha1` | Extension CRD |

### Installation Steps for KIND

```bash
# Fetch latest version
export VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/agent-sandbox/releases/latest | jq -r '.tag_name')
# or pin explicitly:
export VERSION="v0.4.3"

# Install core CRDs + controller (runs in agent-sandbox-system namespace)
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/${VERSION}/manifest.yaml

# Install extension CRDs (SandboxTemplate, SandboxWarmPool, SandboxClaim)
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/${VERSION}/extensions.yaml

# Wait for controller
kubectl wait --for=condition=available deployment/agent-sandbox-controller-manager \
  -n agent-sandbox-system --timeout=120s
```

### SandboxTemplate for Hermes Agent

```yaml
# 50-sandbox-template.yaml
apiVersion: extensions.agents.x-k8s.io/v1alpha1
kind: SandboxTemplate
metadata:
  name: hermes-agent-template
  namespace: llm-agent
spec:
  podTemplate:
    metadata:
      labels:
        app: hermes-agent
    spec:
      # NOTE: NO runtimeClassName: gvisor — not available on KIND
      # gvisor is GKE-specific; omit for KIND compatibility
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: false   # hermes runs as root inside container
      containers:
      - name: hermes
        image: nousresearch/hermes-agent:latest
        command: ["hermes", "gateway"]
        ports:
        - containerPort: 8642
          name: api
        env:
        - name: API_SERVER_ENABLED
          value: "true"
        - name: API_SERVER_HOST
          value: "0.0.0.0"
        - name: API_SERVER_KEY
          valueFrom:
            secretKeyRef:
              name: hermes-api-secret
              key: api-key
        - name: GROQ_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-api-keys
              optional: true
              key: groq-api-key
        - name: GOOGLE_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-api-keys
              optional: true
              key: google-api-key
        volumeMounts:
        - name: hermes-config
          mountPath: /opt/data
        resources:
          requests:
            cpu: "500m"
            memory: "1.5Gi"
          limits:
            cpu: "1"
            memory: "2Gi"
        readinessProbe:
          httpGet:
            path: /health
            port: 8642
          initialDelaySeconds: 20
          periodSeconds: 5
      volumes:
      - name: hermes-config
        configMap:
          name: hermes-config
```

**NOTE on gvisor:** The GKE example template uses `runtimeClassName: gvisor` for hardware isolation. KIND does not support gvisor. Omit `runtimeClassName` for KIND. The Sandbox CRD provides process isolation through K8s-native primitives (namespaces, RBAC) even without gvisor.

### SandboxWarmPool (replicas=2)

```yaml
# 50-sandbox-warmpool.yaml
apiVersion: extensions.agents.x-k8s.io/v1alpha1
kind: SandboxWarmPool
metadata:
  name: hermes-agent-warmpool
  namespace: llm-agent
spec:
  replicas: 2
  sandboxTemplateRef:
    name: hermes-agent-template
```

Scale to 0 for cold-start demo:
```bash
kubectl patch sandboxwarmpool hermes-agent-warmpool -n llm-agent \
  --type merge -p '{"spec": {"replicas": 0}}'
```

### Sandbox Router Deployment

```yaml
# 50-sandbox-router.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sandbox-router
  namespace: llm-agent
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sandbox-router
  template:
    metadata:
      labels:
        app: sandbox-router
    spec:
      containers:
      - name: router
        image: us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /healthz
            port: 8080
        resources:
          requests:
            cpu: "100m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: sandbox-router-svc
  namespace: llm-agent
spec:
  type: ClusterIP
  selector:
    app: sandbox-router
  ports:
  - name: http
    port: 8080
    targetPort: 8080
```

**Risk:** The Sandbox Router image (`us-central1-docker.pkg.dev/.../sandbox-router:latest-main`) is Google Container Registry. On a KIND cluster without GCR credentials, this image pull may fail. The v0.4.3 release artifacts may include an alternative image or the manifest.yaml may include the router. **Planner must verify:** does `manifest.yaml` at v0.4.3 include the sandbox-router, or is it a separate `sandbox_router.yaml`?

### How Chainlit Connects to a Sandbox (Lab 08 pattern)

The Python SDK handles claiming a pre-warmed Sandbox from the pool:

```python
# In Chainlit on_message handler (Lab 08 modification)
from k8s_agent_sandbox import SandboxClient
from k8s_agent_sandbox.models import SandboxDirectConnectionConfig

# SandboxDirectConnectionConfig uses in-cluster routing via Router service
client = SandboxClient(
    connection_config=SandboxDirectConnectionConfig(
        router_url="http://sandbox-router-svc.llm-agent.svc.cluster.local:8080"
    )
)

# Claim pre-warmed sandbox from pool (fast if pool has replicas > 0)
sandbox = client.create_sandbox(
    template="hermes-agent-template",
    namespace="llm-agent",
)

# Forward chat request to Hermes API running inside the sandbox
# The sandbox exposes port 8642 via the Router
response = await httpx.AsyncClient().post(
    f"{sandbox.url}/v1/chat/completions",
    headers={"Authorization": "Bearer smile-dental-course-key"},
    json={"model": "hermes", "messages": [...], "stream": False},
    timeout=60,
)
```

**Simplification for Lab 08:** Given the complexity of the full SDK flow, the lab may simplify to a single long-lived Hermes Sandbox (not per-session) accessible via a ClusterIP Service, and use the WarmPool/SandboxClaim pattern only for the cold-vs-warm timing demo. This is a discretion area.

### Cold-vs-Warm Timing Demo

```bash
# Step 1: Scale pool to 0 (drain warm pods)
kubectl scale sandboxwarmpool hermes-agent-warmpool -n llm-agent --replicas=0

# Step 2: Send request → cold start (wait for pod scheduling + hermes startup ~30-60s)
curl -s -w "\nTime: %{time_total}s\n" http://localhost:30642/v1/chat/completions \
  -H "Authorization: Bearer smile-dental-course-key" \
  -d '{"model":"hermes","messages":[{"role":"user","content":"hi"}]}'

# Step 3: Scale pool back to 2
kubectl scale sandboxwarmpool hermes-agent-warmpool -n llm-agent --replicas=2

# Wait for warm pods
kubectl wait sandboxwarmpool/hermes-agent-warmpool -n llm-agent \
  --for=jsonpath='{.status.readyReplicas}'=2 --timeout=120s

# Step 4: Send same request → warm start (milliseconds vs 30-60s)
```

**Confidence:** MEDIUM — v0.4.3 CRD API versions confirmed from search results. KIND explicitly supported. SandboxWarmPool with `spec.replicas` confirmed. Router image registry is a risk item (see above).

---

## Focus 4: NetworkPolicy Egress Allow-List

### Critical Finding: kindnet Does Not Support NetworkPolicy

**kindnet** (KIND's default CNI) does NOT enforce NetworkPolicy resources. This is by design. Creating NetworkPolicy objects in a KIND cluster using the default kindnet CNI has no enforcement effect.

D-07 requires egress allow-list enforcement. Three options:

**Option A (Recommended for course):** Install Cilium CNI instead of kindnet.
- Requires adding `disableDefaultCNI: true` to KIND cluster config
- Students must create a new KIND cluster for Day 2 (or the KIND cluster config must already include this)
- Cilium Helm install takes ~3-5 minutes on KIND
- Adds complexity to Lab 08

**Option B (Simpler for course):** Document the NetworkPolicy YAML as correct K8s production pattern, but note that KIND with default kindnet does not enforce it — the manifest is applied for students to understand the pattern, enforcement is demonstrated conceptually.

**Option C:** Use KIND with Calico CNI (similar complexity to Cilium).

**Recommendation for course:** Option B (document-but-note-no-enforcement) for simplicity within the 16GB laptop constraint. Label the NetworkPolicy section "Production pattern — applied but not enforced on KIND/kindnet. Enforced on real clusters with Calico/Cilium." This is honest and educational without adding a CNI replacement step.

### NetworkPolicy YAML (Apply for Pattern, Note Enforcement Caveat)

```yaml
# 60-network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: hermes-agent-egress
  namespace: llm-agent
spec:
  podSelector:
    matchLabels:
      app: hermes-agent
  policyTypes:
  - Egress
  egress:
  # 1. Allow DNS (kube-dns) — REQUIRED for all egress policies
  - ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
  # 2. Allow RAG retriever (in-cluster)
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: llm-app
      podSelector:
        matchLabels:
          app: rag-retriever
    ports:
    - port: 8001
      protocol: TCP
  # 3. Allow Groq API (external)
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        # Note: exact Groq IP ranges not predictable; allow all HTTPS egress
        # In production: use FQDN-based policy (Cilium CiliumNetworkPolicy)
    ports:
    - port: 443
      protocol: TCP
  # 4. Allow Gemini API (external — same HTTPS)
  # (covered by port 443 rule above)
```

**DNS caveat:** Any egress policy that does not explicitly allow UDP 53 to kube-dns will break all in-cluster DNS resolution. This is the most common NetworkPolicy mistake in labs.

**FQDN limitation:** Standard K8s NetworkPolicy uses IP ranges, not FQDNs. To truly restrict to `api.groq.com` and `generativelanguage.googleapis.com`, Cilium's `CiliumNetworkPolicy` with FQDN matching is required. For the course, the port-443 allow-all external HTTPS egress is the practical approach.

**Confidence:** HIGH — kindnet NetworkPolicy limitation confirmed from multiple official sources including the kindnet GitHub issue and Minikube docs. DNS caveat is well-established K8s knowledge.

---

## Focus 5: OTEL Collector + Grafana Tempo on KIND

### Grafana Tempo (Single Binary Mode)

**Chart:** `grafana/tempo`
**Chart version:** 1.24.4 (latest as of May 2026; ArtifactHub confirmed)
**App version:** ~2.8.x
**Mode:** single-binary (monolithic) — correct for KIND, not the distributed `tempo-distributed` chart

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

**Minimal `values-tempo.yaml` for KIND (in-memory backend):**

```yaml
# values-tempo.yaml
tempo:
  reportingEnabled: false   # disable telemetry
  
  extraArgs:
    - "-config.expand-env=true"

  persistence:
    enabled: false           # no PVC — use tmpfs

  resources:
    requests:
      cpu: 200m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

  # In-memory storage (no S3/MinIO needed)
  storage:
    trace:
      backend: local
      local:
        path: /tmp/tempo/traces

  # OTLP receiver ports
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

service:
  type: ClusterIP
  port: 3100          # Tempo query port (Grafana datasource)
```

```bash
helm install tempo grafana/tempo \
  --namespace monitoring \
  --version 1.24.4 \
  --values values-tempo.yaml
```

**Grafana datasource (add to existing Grafana ConfigMap or via Grafana UI):**
```yaml
- name: Tempo
  type: tempo
  url: http://tempo.monitoring.svc.cluster.local:3100
  access: proxy
  isDefault: false
```

**OTLP endpoint for agents/tools to send traces to:**
- gRPC: `tempo.monitoring.svc.cluster.local:4317`
- HTTP: `tempo.monitoring.svc.cluster.local:4318`

### OpenTelemetry Collector

**Chart:** `open-telemetry/opentelemetry-collector`
**Chart version:** 0.153.0 (latest as of May 2026, ArtifactHub confirmed)
**App version (collector binary):** 0.151.0
**Deploy mode:** `deployment` (one pod; lower footprint than DaemonSet for KIND)

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

**Minimal `values-otel-collector.yaml`:**

```yaml
# values-otel-collector.yaml
mode: deployment

replicaCount: 1

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

  processors:
    batch:
      timeout: 5s

  exporters:
    # Send traces to Grafana Tempo
    otlp/tempo:
      endpoint: "tempo.monitoring.svc.cluster.local:4317"
      tls:
        insecure: true
    # Export agent cost/token metrics to Prometheus
    prometheus:
      endpoint: "0.0.0.0:8889"      # scraped by kube-prometheus-stack

  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [batch]
        exporters: [otlp/tempo]
      metrics:
        receivers: [otlp]
        processors: [batch]
        exporters: [prometheus]

ports:
  otlp:
    enabled: true
    containerPort: 4317
    servicePort: 4317
    hostPort: 4317
    protocol: TCP
  otlp-http:
    enabled: true
    containerPort: 4318
    servicePort: 4318
    protocol: TCP
  prometheus:
    enabled: true
    containerPort: 8889
    servicePort: 8889
    protocol: TCP
```

```bash
helm install otel-collector open-telemetry/opentelemetry-collector \
  --namespace monitoring \
  --version 0.153.0 \
  --values values-otel-collector.yaml
```

**Add ServiceMonitor for OTEL Collector metrics endpoint:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: otel-collector
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: opentelemetry-collector
  endpoints:
  - port: prometheus
    path: /metrics
```

### KIND Footprint Estimate (16 GB RAM)

| Component | RAM |
|-----------|-----|
| Existing Day 1 (RAG, Chainlit, Prom, Graf) | ~3-4 GB |
| vLLM scaled to 0 (D-19) | saves ~4 GB |
| Hermes Agent x2 (WarmPool) | ~3-4 GB |
| MCP tool servers x3 | ~300 MB |
| Tempo | ~256-512 MB |
| OTEL Collector | ~128-256 MB |
| Agent Sandbox controller + router | ~256-512 MB |
| **Total estimate** | **~8-10 GB** |

Within 16 GB laptop ceiling. The vLLM scale-to-0 (D-19) is essential to create headroom for Day 2 components.

**Confidence:** MEDIUM — Tempo 1.24.4 confirmed from ArtifactHub. OTEL Collector 0.153.0 confirmed from ArtifactHub. In-memory Tempo storage using local backend on tmpfs is the established KIND pattern per multiple 2025-2026 guides.

---

## Focus 6: OpenTelemetry Python Instrumentation

### Package Versions (confirmed from PyPI 2026-05-02)

| Package | Version |
|---------|---------|
| `opentelemetry-sdk` | 1.41.1 |
| `opentelemetry-exporter-otlp-proto-grpc` | 1.41.1 |
| `opentelemetry-instrumentation-httpx` | 0.62b1 |
| `opentelemetry-instrumentation-fastapi` | 0.62b1 |
| `opentelemetry-semantic-conventions` | 0.62b1 |

Note: instrumentation packages use `0.62b1` (beta) while core SDK is `1.41.1`. This is normal — they track each other.

```bash
pip install \
  opentelemetry-sdk==1.41.1 \
  opentelemetry-exporter-otlp-proto-grpc==1.41.1 \
  opentelemetry-instrumentation-httpx==0.62b1 \
  opentelemetry-instrumentation-fastapi==0.62b1
```

### OTEL Setup Pattern for MCP Tool Servers

```python
# otel_setup.py — reused across all 3 MCP servers
import os
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource

OTEL_ENDPOINT = os.environ.get(
    "OTEL_EXPORTER_OTLP_ENDPOINT",
    "http://otel-collector-opentelemetry-collector.monitoring.svc.cluster.local:4317"
)
SERVICE_NAME = os.environ.get("OTEL_SERVICE_NAME", "mcp-tool")

def setup_tracing():
    resource = Resource(attributes={"service.name": SERVICE_NAME})
    provider = TracerProvider(resource=resource)
    exporter = OTLPSpanExporter(endpoint=OTEL_ENDPOINT, insecure=True)
    provider.add_span_processor(BatchSpanProcessor(exporter))
    trace.set_tracer_provider(provider)
    return trace.get_tracer(SERVICE_NAME)
```

### gen_ai.* Semantic Convention Attributes (current spec)

Based on `opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/` (confirmed 2026):

| Attribute | Value Example | Required? |
|-----------|---------------|-----------|
| `gen_ai.operation.name` | `chat`, `execute_tool`, `invoke_agent` | Required |
| `gen_ai.provider.name` | `groq`, `openai`, `google_vertex_ai` | Required |
| `gen_ai.request.model` | `llama-3.3-70b-versatile` | Recommended |
| `gen_ai.usage.input_tokens` | `245` | Recommended |
| `gen_ai.usage.output_tokens` | `87` | Recommended |
| `gen_ai.tool.name` | `triage`, `treatment_lookup` | For tool spans |
| `gen_ai.tool.call.id` | `call_abc123` | For tool spans |
| `error.type` | `timeout`, `api_error` | On errors |

**Deprecated (do NOT use):** `gen_ai.prompt`, `gen_ai.completion` — removed in v1.38.0+ semconv.

### Hierarchical Span Example (D-18 pattern)

```python
# In the agent middleware / Chainlit on_message handler
tracer = trace.get_tracer("hermes-agent")

async def handle_agent_request(user_message: str):
    with tracer.start_as_current_span(
        "invoke_agent hermes",
        kind=trace.SpanKind.SERVER,
    ) as root_span:
        root_span.set_attribute("gen_ai.operation.name", "invoke_agent")
        root_span.set_attribute("gen_ai.provider.name", "hermes")
        
        # LLM completion child span
        with tracer.start_as_current_span(
            "chat llama-3.3-70b-versatile",
            kind=trace.SpanKind.CLIENT,
        ) as llm_span:
            llm_span.set_attribute("gen_ai.operation.name", "chat")
            llm_span.set_attribute("gen_ai.request.model", "llama-3.3-70b-versatile")
            llm_span.set_attribute("gen_ai.provider.name", "groq")
            # ... call Hermes gateway ...
            llm_span.set_attribute("gen_ai.usage.input_tokens", input_tokens)
            llm_span.set_attribute("gen_ai.usage.output_tokens", output_tokens)

        # Tool invocation child span (for each tool call)
        with tracer.start_as_current_span(
            "execute_tool triage",
            kind=trace.SpanKind.CLIENT,
        ) as tool_span:
            tool_span.set_attribute("gen_ai.operation.name", "execute_tool")
            tool_span.set_attribute("gen_ai.tool.name", "triage")
```

### MCP Context Propagation (Cross-Service Traces)

MCP does not natively carry W3C trace context. The correct approach per OTel MCP semconv:
1. On the MCP client side (Hermes or wrapper), inject `traceparent` into `params._meta`
2. On the MCP server side (tool server), extract `params._meta.traceparent` and activate context

Since Hermes handles MCP internally and we cannot modify its internals without forking (D-01 says no fork), **use an alternative approach for Lab 09:**

- Instrument the MCP tool servers as standalone services with FastAPI auto-instrumentation
- Accept that Hermes→MCP spans will NOT appear as children of the Hermes root span in Lab 09
- Instead, `opentelemetry-instrumentation-httpx` auto-instruments httpx calls INSIDE the tool servers, so spans for `treatment_lookup → RAG retriever` HTTP call will be visible
- Document in Lab 09 guide: "Hermes → MCP call propagation is limited without modifying Hermes source. Tool server traces appear as separate root traces. Use Tempo trace search to find related traces by time window."

This is honest and still delivers value for OBS-06 ("distributed tracing across agent → retriever → LLM").

### FastAPI Auto-Instrumentation for MCP Tool Servers

```python
# At startup of each MCP tool server
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

# Instruments all httpx calls (including treatment_lookup → RAG retriever)
HTTPXClientInstrumentor().instrument()

# Instruments the FastMCP HTTP app (FastMCP wraps FastAPI)
app = mcp.streamable_http_app()
FastAPIInstrumentor.instrument_app(app)
```

**Confidence:** HIGH for package versions (verified from PyPI). MEDIUM for MCP context propagation limitation (based on MCP semconv spec analysis; Hermes internals not fully inspected). HIGH for gen_ai.* attribute names (verified from official OTel spec page).

---

## Focus 7: Groq + Gemini Free-Tier Specifics (2026)

### Groq

| Property | Value |
|----------|-------|
| OpenAI-compatible base URL | `https://api.groq.com/openai/v1` |
| Recommended model | `llama-3.3-70b-versatile` |
| Context window | 128K tokens |
| Tool calling | YES (superior tool use, recommended by Groq) |
| Free tier: RPM | 30 requests/minute |
| Free tier: TPM | 6,000 tokens/minute |
| Free tier: RPD | 1,000 requests/day |
| Paid tier price (input) | $0.59 / 1M tokens |
| Paid tier price (output) | $0.79 / 1M tokens |
| API key env var (Hermes) | `GROQ_API_KEY` |
| Hermes model string | `groq/llama-3.3-70b-versatile` |

**Cost tracking ConfigMap price table for Groq:**
```json
{
  "groq/llama-3.3-70b-versatile": {
    "input_usd_per_1m": 0.59,
    "output_usd_per_1m": 0.79
  }
}
```

**Note on free tier for workshop:** 30 RPM / 6K TPM is sufficient for individual student demos. With ~30 students sharing a room, instructors should advise students use individual API keys, not a shared key.

### Gemini

| Property | Value |
|----------|-------|
| OpenAI-compatible base URL | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| Recommended model | `gemini-2.5-flash` |
| Context window | 1M tokens |
| Tool calling | YES (function calling supported via OpenAI compat) |
| Free tier: RPM | 10 requests/minute |
| Free tier: RPD | 500 requests/day |
| Paid tier price (input) | $0.30 / 1M tokens |
| Paid tier price (output) | $2.50 / 1M tokens |
| API key env var (Hermes) | `GOOGLE_API_KEY` |
| Hermes model string | `google/gemini-2.5-flash` |

**Important caveat (confirmed from hermes docs, April 2026):** Hermes Agent does not have a native Google GenAI provider as of May 2026. Gemini access routes through the compatibility layer at `generativelanguage.googleapis.com/v1beta/openai/`. Tool calling may have compatibility issues. **Groq is the safer primary recommendation** for the course; Gemini is the alternative.

**Cost tracking ConfigMap price table for Gemini:**
```json
{
  "google/gemini-2.5-flash": {
    "input_usd_per_1m": 0.30,
    "output_usd_per_1m": 2.50
  }
}
```

**Combined price ConfigMap:**
```yaml
# 70-llm-price-table-cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: llm-price-table
  namespace: llm-agent
data:
  prices.json: |
    {
      "groq/llama-3.3-70b-versatile": {
        "input_usd_per_1m": 0.59,
        "output_usd_per_1m": 0.79
      },
      "google/gemini-2.5-flash": {
        "input_usd_per_1m": 0.30,
        "output_usd_per_1m": 2.50
      }
    }
```

**Confidence:** HIGH for Groq (base URL, model ID, rate limits verified from Groq docs). MEDIUM for Gemini 2.5-flash (model name confirmed active; pricing confirmed; Hermes compat layer caveat from April 2026 community source).

---

## Focus 8: Chainlit Modifications for Day 2

### Day 2 Changes to app.py

The existing `course-code/labs/lab-05/solution/ui/app.py` calls vLLM directly. Day 2 replaces that call path with a call to the Hermes Agent gateway (either via Sandbox Router in Lab 08, or directly in Lab 07).

**Key changes:**
1. Replace `VLLM_URL` env var with `AGENT_URL` (pointing to Hermes gateway or Sandbox Router)
2. Replace `MODEL_NAME` with `HERMES_API_KEY` for bearer auth
3. Replace Step 2 (prompt construction) and Step 3 (LLM generation) with a single "Agent processing" step that calls Hermes
4. Add a new Step type for displaying tool calls (from Hermes response `tool_calls` or streaming events)
5. Remove RAG retrieval step from Chainlit (Hermes handles RAG via MCP now)

**Minimal diff pattern:**

```python
# New env vars for Day 2
AGENT_URL  = os.environ.get("AGENT_URL", "http://hermes-gateway.llm-agent.svc.cluster.local:8642")
HERMES_KEY = os.environ.get("HERMES_API_KEY", "smile-dental-course-key")

@cl.on_message
async def on_message(message: cl.Message):
    t_start = time.monotonic()

    # Single step: Agent orchestration (replaces RAG + prompt + LLM steps)
    async with cl.Step(name="Agent processing", type="run") as agent_step:
        agent_step.input = message.content
        
        response_msg = cl.Message(content="")
        await response_msg.send()

        async with httpx.AsyncClient(timeout=120) as client:
            resp = await client.post(
                f"{AGENT_URL}/v1/chat/completions",
                headers={"Authorization": f"Bearer {HERMES_KEY}"},
                json={
                    "model": "hermes",
                    "messages": [
                        {
                            "role": "system",
                            "content": "You are the Smile Dental assistant. "
                                       "Use triage, treatment_lookup, and book_appointment tools.",
                        },
                        {"role": "user", "content": message.content},
                    ],
                    "stream": False,
                },
            )
            resp.raise_for_status()
            data = resp.json()

        answer = data["choices"][0]["message"]["content"]
        agent_step.output = f"Agent completed in {time.monotonic() - t_start:.1f}s"

        # Display tool calls as sub-steps if present
        tool_calls = data["choices"][0]["message"].get("tool_calls", [])
        for tc in tool_calls:
            async with cl.Step(
                name=f"Tool: {tc['function']['name']}",
                type="tool",
                default_open=False,
            ) as tc_step:
                tc_step.input = tc["function"].get("arguments", "{}")
                tc_step.output = "(see result in answer)"

    await response_msg.update()
    response_msg.content = answer
    await response_msg.update()
```

**Note on streaming:** Hermes gateway supports streaming (`"stream": True`) but parsing intermediate tool-call events from Hermes SSE requires more complex logic. For Lab 07/08, use `"stream": False` for simplicity. Students still see a responsive UI because Chainlit shows the Step while waiting.

**Confidence:** HIGH — based on Chainlit 2.11.0 docs and existing app.py code structure.

---

## Focus 9: ConfigMap-as-Database Pattern (book_appointment)

### Kubernetes RBAC for book_appointment Pod

The `book_appointment` MCP tool writes to a ConfigMap in `llm-app` namespace. It needs a ServiceAccount with get+patch on configmaps.

```yaml
# 60-booking-rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mcp-booking-sa
  namespace: llm-app
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-booking-editor
  namespace: llm-app
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["bookings"]
  verbs: ["get", "patch", "update"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: mcp-booking-binding
  namespace: llm-app
subjects:
- kind: ServiceAccount
  name: mcp-booking-sa
  namespace: llm-app
roleRef:
  kind: Role
  name: configmap-booking-editor
  apiGroup: rbac.authorization.k8s.io
---
# Pre-create empty bookings CM
apiVersion: v1
kind: ConfigMap
metadata:
  name: bookings
  namespace: llm-app
data:
  bookings: "[]"
```

### Kubernetes Python Client Pattern (in-cluster)

```python
from kubernetes import client as k8s_client, config as k8s_config
import json

k8s_config.load_incluster_config()  # uses pod's ServiceAccount token
v1 = k8s_client.CoreV1Api()

# Read current bookings
cm = v1.read_namespaced_config_map("bookings", "llm-app")
current = json.loads(cm.data.get("bookings", "[]"))

# Append new booking
current.append(new_booking)

# Patch (last-write-wins — acceptable for course demo)
v1.patch_namespaced_config_map(
    "bookings", "llm-app",
    {"data": {"bookings": json.dumps(current, indent=2)}}
)
```

**Dependency:** `pip install kubernetes` (kubernetes Python client, latest version ~32.x)

### Docker Compose (Lab 07) Local Equivalent

In Lab 07, no K8s is available. Use a JSON file instead:

```python
import json, pathlib, fcntl

BOOKINGS_FILE = pathlib.Path(os.environ.get("BOOKINGS_FILE", "/data/bookings.json"))

def local_book(booking: dict) -> None:
    BOOKINGS_FILE.parent.mkdir(parents=True, exist_ok=True)
    if not BOOKINGS_FILE.exists():
        BOOKINGS_FILE.write_text("[]")
    with open(BOOKINGS_FILE, "r+") as f:
        fcntl.flock(f, fcntl.LOCK_EX)
        data = json.load(f)
        data.append(booking)
        f.seek(0)
        json.dump(data, f, indent=2)
        f.truncate()
```

**Concurrency caveat:** The ConfigMap patch is a last-write-wins pattern — if two sessions book simultaneously, one booking may be lost. For the course this is acceptable; document it.

**Confidence:** HIGH — kubernetes Python client in-cluster config pattern is well-established. RBAC structure is standard K8s.

---

## Focus 10: Docker Compose for Lab 07 (Local-First)

### Complete docker-compose.yaml

```yaml
# docker-compose.yaml (Lab 07 — local-first, no K8s)
version: "3.9"

services:
  hermes:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-agent
    command: hermes gateway
    ports:
      - "8642:8642"
    environment:
      API_SERVER_ENABLED: "true"
      API_SERVER_HOST: "0.0.0.0"
      API_SERVER_KEY: "${HERMES_API_KEY:-smile-dental-course-key}"
      GROQ_API_KEY: "${GROQ_API_KEY:-}"
      GOOGLE_API_KEY: "${GOOGLE_API_KEY:-}"
    volumes:
      - ./hermes-config:/opt/data   # contains config.yaml, SOUL.md
    depends_on:
      mcp-triage:
        condition: service_healthy
      mcp-treatment-lookup:
        condition: service_healthy
      mcp-book-appointment:
        condition: service_healthy
    networks:
      - agent-net

  mcp-triage:
    build: ./tools/triage
    container_name: mcp-triage
    ports:
      - "8010:8010"
    environment:
      LLM_BASE_URL: "${LLM_BASE_URL:-https://api.groq.com/openai/v1}"
      LLM_API_KEY: "${GROQ_API_KEY:-${GOOGLE_API_KEY:-}}"
      LLM_MODEL: "${LLM_MODEL:-llama-3.3-70b-versatile}"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8010/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-net

  mcp-treatment-lookup:
    build: ./tools/treatment_lookup
    container_name: mcp-treatment-lookup
    ports:
      - "8020:8020"
    environment:
      RETRIEVER_URL: "${RETRIEVER_URL:-http://host.docker.internal:8001}"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8020/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-net

  mcp-book-appointment:
    build: ./tools/book_appointment
    container_name: mcp-book-appointment
    ports:
      - "8030:8030"
    environment:
      BOOKINGS_FILE: /data/bookings.json
    volumes:
      - bookings-data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8030/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-net

  chainlit:
    build: ./ui
    container_name: chainlit-ui
    ports:
      - "8000:8000"
    environment:
      AGENT_URL: "http://hermes:8642"
      HERMES_API_KEY: "${HERMES_API_KEY:-smile-dental-course-key}"
    depends_on:
      hermes:
        condition: service_healthy
    networks:
      - agent-net

volumes:
  bookings-data:

networks:
  agent-net:
    driver: bridge
```

**hermes-config/config.yaml (for Docker Compose):**
```yaml
model:
  default: groq/llama-3.3-70b-versatile   # or google/gemini-2.5-flash

mcp_servers:
  triage:
    url: "http://mcp-triage:8010/mcp"
  treatment_lookup:
    url: "http://mcp-treatment-lookup:8020/mcp"
  book_appointment:
    url: "http://mcp-book-appointment:8030/mcp"

agent:
  max_turns: 10
  disabled_toolsets: [memory, web, browser, code, voice]

compression:
  enabled: false
```

**hermes-config/SOUL.md:**
```markdown
You are the Smile Dental Clinic AI assistant.
Use triage → treatment_lookup → book_appointment tools in sequence for patient queries.
Be concise and professional.
```

### Cross-Platform Notes

- `host.docker.internal` (for `RETRIEVER_URL` pointing to RAG retriever running on host):
  - macOS/Windows Docker Desktop: works natively
  - Linux Docker: requires `--add-host host.docker.internal:host-gateway` in docker-compose
- The `hermes-agent:latest` image (2.4 GB) must be pulled before the lab. Include `docker pull nousresearch/hermes-agent:latest` in lab preflight.
- Windows Git Bash users: use `.env` file for API keys rather than shell exports

**Confidence:** MEDIUM — Docker Compose structure is standard. Hermes MCP HTTP config syntax confirmed from official docs. `host.docker.internal` caveat is well-known Docker platform difference.

---

## Common Pitfalls

### Pitfall 1: Hermes Requires 64K+ Context Model
**What goes wrong:** Student starts Hermes with a small model (e.g., a self-hosted 7B model with 32K context). Hermes rejects it at startup with `ValueError: context_length below MINIMUM_CONTEXT_LENGTH`.
**Why it happens:** Hermes enforces a 64K minimum context window as of April 2026.
**How to avoid:** Use `llama-3.3-70b-versatile` (Groq) or `gemini-2.5-flash` (Gemini) — both have 128K+ context windows.
**Warning signs:** `ValueError` in Hermes startup logs.

### Pitfall 2: kindnet Does Not Enforce NetworkPolicy
**What goes wrong:** Student applies NetworkPolicy YAML expecting egress blocking, but pods still reach any external host.
**Why it happens:** kindnet, KIND's default CNI, does not implement NetworkPolicy. Objects are created but have no effect.
**How to avoid:** Clearly document in Lab 08 guide: "NetworkPolicy is applied to demonstrate the production pattern. Enforcement requires Calico or Cilium CNI, which is not installed in this course cluster."
**Warning signs:** NetworkPolicy created successfully but egress not blocked.

### Pitfall 3: MCP Streamable HTTP Server Not Exposing `/mcp` Path
**What goes wrong:** Hermes fails to connect to MCP tool server with connection error.
**Why it happens:** FastMCP's `streamable_http_app()` mounts the MCP endpoint at `/mcp` by default. Students may try `/` or other paths.
**How to avoid:** Verify `hermes config.yaml` uses `url: "http://mcp-triage:8010/mcp"` (with `/mcp` suffix).
**Warning signs:** Hermes logs show `Connection refused` or `404` when registering MCP tools.

### Pitfall 4: Hermes API Server Bound to 127.0.0.1
**What goes wrong:** Chainlit cannot reach Hermes gateway — connection refused on port 8642.
**Why it happens:** Without `API_SERVER_HOST=0.0.0.0`, Hermes binds to localhost only, unreachable from other pods/containers.
**How to avoid:** Always set `API_SERVER_HOST=0.0.0.0` in `.env` or Kubernetes Secret.
**Warning signs:** `Connection refused` from Chainlit to `hermes:8642`.

### Pitfall 5: SandboxWarmPool Router Image Pull Failure
**What goes wrong:** `sandbox-router` pod stays in `ImagePullBackOff`.
**Why it happens:** The router image is on Google Container Registry (`us-central1-docker.pkg.dev`). KIND cluster may not have credentials.
**How to avoid:** Check if v0.4.3 `manifest.yaml` bundles the router. If image pull fails, use `kubectl port-forward` as alternative (SDK `SandboxLocalTunnelConnectionConfig` mode).
**Warning signs:** `ImagePullBackOff` on sandbox-router pod.

### Pitfall 6: book_appointment Tool Cannot Access K8s API
**What goes wrong:** `book_appointment` MCP tool fails with `kubernetes.client.exceptions.ApiException: 403`.
**Why it happens:** Pod's ServiceAccount lacks permission to patch the `bookings` ConfigMap.
**How to avoid:** Apply `60-booking-rbac.yaml` before deploying the tool pod. Set `serviceAccountName: mcp-booking-sa` in the pod spec.
**Warning signs:** 403 error in book_appointment tool logs.

### Pitfall 7: DNS Resolution Broken by Egress NetworkPolicy
**What goes wrong:** All in-cluster DNS lookups fail after applying egress NetworkPolicy.
**Why it happens:** NetworkPolicy with `policyTypes: [Egress]` implicitly blocks all egress including UDP 53 to kube-dns unless explicitly allowed.
**How to avoid:** Always include the DNS allow rule in egress NetworkPolicy (see §Focus 4 YAML).
**Warning signs:** Pod cannot resolve any K8s service names after NetworkPolicy applied.

---

## Anti-Patterns to Avoid

- **Don't write a custom agent loop in Python** — D-01 locks Hermes as the agent framework. Write tool servers, not agent logic.
- **Don't use SSE transport for MCP in K8s** — Streamable HTTP is the current standard (MCP spec 2025-03-26). SSE is the deprecated 2024-11-05 transport.
- **Don't try to propagate OTEL context through Hermes internals** — Hermes is a closed binary (no fork per D-01). Instrument at MCP server boundaries instead.
- **Don't use `mcp[cli]` v<1.8.0** — Streamable HTTP transport was added in 1.8.0. Course pins 1.27.0.
- **Don't deploy the `tempo-distributed` chart** — It's microservice mode requiring more RAM. Use `grafana/tempo` (single binary) for KIND.
- **Don't use `gen_ai.prompt` or `gen_ai.completion` attributes** — Deprecated in OTel semconv v1.38.0+. Use `gen_ai.input.messages` / `gen_ai.output.messages` if needed.

---

## State of the Art

| Old Approach | Current Approach | Changed | Impact |
|--------------|-----------------|---------|--------|
| SSE MCP transport | Streamable HTTP (spec 2025-03-26) | May 2025 | All new MCP servers should use `mcp.streamable_http_app()` |
| Gemini 2.0 Flash | Gemini 2.5 Flash | Feb 2026 (2.0 Flash deprecated Mar 2026) | Update model IDs |
| `gen_ai.prompt` OTel attr | Removed; use events model | v1.38.0 semconv | Don't use deprecated attrs |
| MkDocs | Docusaurus | Phase 1 | Course site already migrated |
| LangGraph/CrewAI | Hermes Agent | Course decision | No framework agents |
| KServe | Plain K8s Deployment | Phase 2 | vLLM as plain Deployment |
| SandboxWarmPool creates bare Pods | SandboxWarmPool creates Sandbox CRs (v0.3.10+) | v0.3.10 | Must use v0.3.10+ (v0.4.3 recommended) |

---

## Lab-by-Lab Tech Stack Summary

### Lab 07: Agent Core (Docker Compose) — closes AGENT-01..04

**What gets installed:**
- `nousresearch/hermes-agent:latest` (Docker image, pulled via `docker pull`)
- 3 custom MCP tool containers built from Dockerfile (mcp-triage, mcp-treatment-lookup, mcp-book-appointment)
- Modified Chainlit container (app.py updated to call Hermes instead of vLLM)
- `mcp==1.27.0` + `httpx` in tool container images

**What gets built:**
- `tools/triage_server.py` — FastMCP + LLM triage tool
- `tools/treatment_lookup_server.py` — FastMCP wrapping RAG retriever
- `tools/book_appointment_server.py` — FastMCP writing to local JSON file
- `docker-compose.yaml` — orchestrates all 5 services
- `hermes-config/config.yaml` + `SOUL.md` — Hermes identity and MCP wiring
- Updated `ui/app.py` — calls Hermes gateway, shows tool-call Steps

**Verified locally by:** Student runs `docker compose up`, queries Chainlit UI with "severe tooth pain since yesterday", observes full triage→lookup→book workflow in agent Steps.

### Lab 08: K8s Agent Sandbox — closes SANDBOX-01..04

**What gets installed:**
- `kubernetes-sigs/agent-sandbox` v0.4.3 CRDs + controller (`kubectl apply` of manifest.yaml + extensions.yaml)
- Sandbox Router deployment (from GCR or bundled manifest)
- `llm-agent` namespace

**What gets deployed (K8s manifests):**
- `50-sandbox-template.yaml` — SandboxTemplate for Hermes Agent pod
- `50-sandbox-warmpool.yaml` — SandboxWarmPool replicas=2
- `50-sandbox-router.yaml` — Router Deployment + ClusterIP Service
- `60-mcp-triage-deploy.yaml` — MCP triage tool Deployment + Service (in `llm-agent`)
- `60-mcp-treatment-lookup-deploy.yaml` — MCP treatment tool Deployment + Service
- `60-mcp-book-appointment-deploy.yaml` — MCP book tool Deployment + ServiceAccount + Role + RoleBinding
- `60-network-policy.yaml` — Hermes egress policy (applied, note enforcement caveat)
- `60-bookings-cm.yaml` — Empty bookings ConfigMap in `llm-app`
- `60-hermes-config-cm.yaml` — Hermes config.yaml ConfigMap
- Updated Chainlit Deployment — env vars point to Sandbox Router

**config.env additions:**
```bash
NS_AGENT=llm-agent
SANDBOX_VERSION=v0.4.3
HERMES_IMAGE=nousresearch/hermes-agent:latest
```

**Demo workflow:**
1. Scale WarmPool to 0, send request → measure cold start (30-60s)
2. Scale WarmPool to 2, wait, send request → measure warm start (<5s)
3. Show booking: `kubectl get cm bookings -o yaml -n llm-app`

### Lab 09: Agent Observability — closes OBS-05..07

**What gets installed:**
- `grafana/tempo` v1.24.4 (Helm, in `monitoring` namespace)
- `open-telemetry/opentelemetry-collector` v0.153.0 (Helm, in `monitoring` namespace)
- `kubernetes` Python package in MCP tool images (for in-cluster K8s client)
- `opentelemetry-sdk==1.41.1` + `opentelemetry-exporter-otlp-proto-grpc==1.41.1` in MCP tool images

**What gets built:**
- OTEL setup added to each MCP tool server (`otel_setup.py`)
- Prometheus middleware added to Chainlit/Hermes wrapper for token counting
- `70-otel-collector-values.yaml` + Helm install
- `70-tempo-values.yaml` + Helm install
- `70-servicemonitor-otel.yaml` — ServiceMonitor for OTEL collector metrics
- `70-grafana-agent-dashboard-cm.yaml` — Grafana dashboard with token throughput, tool latency, USD cost panels + Tempo trace link
- `70-llm-price-table-cm.yaml` — Price table ConfigMap

**Grafana dashboard panels:**
- `agent_llm_tokens_total` by provider/model/direction (stacked bar)
- `agent_llm_cost_usd_total` by provider/model (gauge + time series)
- `retriever_search_latency_seconds` histogram (reuses existing Day 1 metric)
- Tempo trace link panel (links to Tempo datasource traces for "tool.invoke" spans)

---

## Version Pin Table (for COURSE_VERSIONS.md)

| Component | Pinned Version | Source |
|-----------|---------------|--------|
| `nousresearch/hermes-agent` Docker image | `latest` (2.4 GB as of 2026-05-02; only published tag) | hub.docker.com |
| k8s Agent Sandbox CRD/controller | v0.4.3 | github.com/kubernetes-sigs/agent-sandbox/releases |
| `k8s-agent-sandbox` Python SDK | 0.4.3 | PyPI |
| MCP Python SDK (`mcp`) | 1.27.0 | PyPI |
| `opentelemetry-sdk` | 1.41.1 | PyPI |
| `opentelemetry-exporter-otlp-proto-grpc` | 1.41.1 | PyPI |
| `opentelemetry-instrumentation-httpx` | 0.62b1 | PyPI |
| `opentelemetry-instrumentation-fastapi` | 0.62b1 | PyPI |
| Grafana Tempo Helm chart | 1.24.4 | artifacthub.io/packages/helm/grafana/tempo |
| OpenTelemetry Collector Helm chart | 0.153.0 | artifacthub.io/packages/helm/opentelemetry-helm/opentelemetry-collector |
| Groq recommended model | `llama-3.3-70b-versatile` | console.groq.com |
| Gemini recommended model | `gemini-2.5-flash` | ai.google.dev |
| `kubernetes` Python client | latest (32.x) | PyPI |

**Tag risk for `hermes-agent:latest`:** NousResearch publishes only `latest` to Docker Hub. There are no version-pinned tags available. Students must `docker pull nousresearch/hermes-agent:latest` before each workshop delivery. For reproducibility, consider building and pushing to `kind-registry:5001/hermes-agent:YYYYMMDD` at workshop delivery time.

---

## Open Questions

1. **Sandbox Router image on KIND**
   - What we know: GKE docs show `us-central1-docker.pkg.dev/.../sandbox-router:latest-main`
   - What's unclear: Does `v0.4.3/manifest.yaml` or `extensions.yaml` bundle the router, or is it a separate `sandbox_router.yaml`? Is the GCR image publicly pullable without credentials?
   - Recommendation: Planner must add a step to verify image pull from GCR before committing to this approach. Fallback: use `kubectl port-forward` (`SandboxLocalTunnelConnectionConfig`) and skip the persistent Router Service.

2. **Hermes `hermes gateway` command exact syntax**
   - What we know: Port 8642, `API_SERVER_ENABLED=true` env var, API server confirmed
   - What's unclear: Is the correct Docker CMD `hermes gateway` or `hermes gateway run`? Docs show both. The `hermes` CLI may need additional flags for non-interactive/headless mode.
   - Recommendation: Planner should include a verification task (docker run test + check `/health` endpoint) as the first task in Lab 07 plan.

3. **Hermes GPU requirement**
   - What we know: Image is 2.4 GB, documentation does not list GPU as required, no GPU referenced for LLM calls (uses remote APIs)
   - What's unclear: Does the `nousresearch/hermes-agent` image fail to start on CPU-only hosts if it has CUDA/GPU detection?
   - Recommendation: Test `docker run --rm nousresearch/hermes-agent:latest hermes --version` on a CPU-only machine before Lab 07 plan is written. If it fails, the fallback is a custom slim Dockerfile wrapping `pip install hermes-agent`.

4. **Hermes tool-calling compatibility with Groq/Gemini via OpenAI API**
   - What we know: Groq `llama-3.3-70b-versatile` has tool calling. Gemini has native function calling but Hermes lacks a native Gemini provider.
   - What's unclear: Does Hermes correctly parse Groq tool_calls responses when using `groq/llama-3.3-70b-versatile`? Have any community users confirmed multi-step agentic workflows on Groq free tier?
   - Recommendation: Groq is the primary recommendation. If Groq tool-calling fails with Hermes, fallback is OpenRouter (offers Llama 3.3 70B with free credits).

5. **MCP context propagation depth in Lab 09**
   - What we know: Hermes internal MCP calls do not inject W3C traceparent (closed binary, no fork). Tool server FastMCP HTTP spans are visible as separate traces.
   - What's unclear: Will students find the fragmented traces (Hermes trace + tool server traces) confusing enough to need additional documentation? Or is the existing "same time window search in Tempo" guidance sufficient?
   - Recommendation: Include a "connecting the dots in Tempo" subsection in Lab 09 guide that shows how to correlate Hermes gateway response time with tool server span timestamps.

---

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Docker Desktop | Lab 07 (Compose) | Likely (course requirement) | 28.4.0 (host) | — |
| kubectl | Lab 08, 09 | Likely | 1.32.3 (host) | — |
| Helm 3.x | Lab 08, 09 | Likely | 3.18.4 (host) | — |
| KIND cluster | Lab 08, 09 | Likely (from Day 1) | 0.27.0 (host CLI) | — |
| Groq API key | Lab 07-09 | Student-sourced | — | Gemini API key |
| Gemini API key | Lab 07-09 | Student-sourced (alternative) | — | Groq API key |
| `nousresearch/hermes-agent:latest` | Lab 07-09 | Must be pulled | 2.4 GB | Custom slim image |
| GCR sandbox-router image | Lab 08 | UNKNOWN — verify | — | kubectl port-forward mode |

**Missing dependencies with no confirmed fallback:**
- GCR sandbox-router image pullability without GCP credentials — must verify before Lab 08 planning

**Missing dependencies with fallback:**
- If Hermes `latest` image fails on CPU-only: build custom slim image with `pip install hermes-agent`
- If Groq free tier too slow for live demo: use OpenRouter Llama 3.3 70B free tier

---

## Project Constraints (from CLAUDE.md)

- **CPU-only constraint:** All containers (Hermes, MCP tools, OTEL, Tempo) must run on CPU within 16 GB RAM KIND cluster. Hermes uses remote LLM APIs (Groq/Gemini) — no local model inference needed.
- **Cross-platform:** Docker Compose and K8s manifests must work on macOS (Apple Silicon + Intel) and Windows Docker Desktop. Flag: `host.docker.internal` in `RETRIEVER_URL` for Lab 07 Linux hosts requires `--add-host` flag.
- **TDD rule:** MCP tool servers need failing tests before implementation. Minimum: one test per tool verifying the tool function returns expected schema.
- **Verification rule:** Before marking Lab 07/08/09 content complete, every kubectl command and docker compose command must be run end-to-end (per CLAUDE.md "Lab verification rule" from project memory).
- **Naming:** "Smile Dental" throughout — no "Atharva" references.
- **No LangGraph/CrewAI:** Hermes is the agent framework. MCP tool servers are plain FastMCP, not LangGraph tools.
- **Starter + solution per lab:** `course-code/labs/lab-07/{starter,solution}/`, same for 08 and 09.
- **Numbered K8s manifests:** 50-xxx (Sandbox), 60-xxx (MCP tools + RBAC), 70-xxx (OTEL/Tempo) based on CONTEXT.md convention.

---

## Sources

### Primary (HIGH confidence)
- `github.com/kubernetes-sigs/agent-sandbox` — v0.4.3 CRDs, SandboxWarmPool spec, Python SDK
- `agent-sandbox.sigs.k8s.io/docs/` — installation, CRD overview, Python SDK quickstart
- `pypi.org/project/mcp/` — mcp 1.27.0 FastMCP API, streamable HTTP transport
- `opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/` — gen_ai.* attribute names
- `opentelemetry.io/docs/specs/semconv/gen-ai/mcp/` — MCP semantic conventions
- `modelcontextprotocol.io/specification/2025-03-26/basic/transports` — Streamable HTTP spec
- `console.groq.com/docs/rate-limits` + `console.groq.com/docs/model/llama-3.3-70b-versatile` — Groq free tier, model ID
- `ai.google.dev/gemini-api/docs/openai` — Gemini OpenAI-compatible base URL
- `hermes-agent.nousresearch.com/docs/user-guide/features/api-server` — Hermes API server config
- `hermes-agent.nousresearch.com/docs/user-guide/features/mcp` — MCP config format
- `pypi.org/project/k8s-agent-sandbox/` — SDK version 0.4.3 confirmed

### Secondary (MEDIUM confidence)
- `kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox/` — Agent Sandbox on KIND
- `docs.cloud.google.com/kubernetes-engine/docs/how-to/agent-sandbox` — SandboxTemplate + SandboxWarmPool YAML
- `hub.docker.com/r/nousresearch/hermes-agent` — image size 2.4 GB, only `latest` tag
- `artifacthub.io/packages/helm/grafana/tempo` — Tempo chart 1.24.4
- `artifacthub.io/packages/helm/opentelemetry-helm/opentelemetry-collector` — OTEL Collector chart 0.153.0
- `remoteopenclaw.com/blog/best-free-models-for-hermes` — Groq + Gemini config patterns for Hermes
- Multiple 2025-2026 KIND NetworkPolicy sources confirming kindnet limitation

### Tertiary (LOW confidence)
- `remoteopenclaw.com/blog/best-gemini-models-for-hermes` — Hermes Gemini compat layer note (April 2026 community source)
- RAM/footprint estimates — based on documented requirements, not direct measurement on KIND

---

## Metadata

**Confidence breakdown:**
- Hermes Agent mechanics: MEDIUM — repo confirmed, API server confirmed, exact headless K8s startup command unverified
- MCP SDK: HIGH — pypi confirmed, FastMCP API confirmed, streamable-http transport confirmed
- Kubernetes Agent Sandbox: MEDIUM — v0.4.3 confirmed, CRD API versions confirmed, router image pullability unknown
- NetworkPolicy/kindnet: HIGH — limitation confirmed from multiple authoritative sources
- OTEL/Tempo: MEDIUM — chart versions confirmed, in-memory storage pattern confirmed from guides
- Groq/Gemini: HIGH — base URLs and model IDs confirmed from official docs
- Chainlit modifications: HIGH — based on confirmed existing code structure

**Research date:** 2026-05-02
**Valid until:** 2026-06-01 (30 days — Hermes and Agent Sandbox are fast-moving; re-verify before plan execution)
