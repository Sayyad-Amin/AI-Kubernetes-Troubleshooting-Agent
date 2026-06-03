# AI Kubernetes Troubleshooting Agent

An AI-powered platform that investigates Kubernetes failures, finds root causes, and suggests fixes.

## Goal

Build an AI-powered Kubernetes troubleshooting platform that can:

- Investigate Kubernetes failures
- Analyze logs, events, and cluster state
- Identify root causes
- Suggest fixes
- Store investigation history
- Be deployed publicly as a real application

## Architecture

```mermaid
flowchart TD
    K8S["Kubernetes Cluster"] -->|kubectl / K8s API| INV["Investigation Layer"]
    INV -->|Structured Data| AI["AI Kubernetes Agent"]
    AI -->|Investigation Result| BE["InsForge Backend"]
    BE -->|API Response| FE["Frontend Dashboard"]
    FE -->|Deploy| DEPLOY["InsForge Deployment"]
```

## Investigation Layer

Connects to the cluster and gathers debugging evidence.

| Component | What it does |
|---|---|
| Pod Inspector | Get pod health, detect CrashLoopBackOff, Pending/Error states |
| Logs Collector | Read pod logs, capture container errors |
| Events Analyzer | Read events, detect scheduling/image failures |
| Deployment Inspector | Inspect deployment status, verify rollout health |
| Network Inspector | Check services, validate selectors, investigate DNS/networking |

## AI Kubernetes Agent

Correlates signals, identifies the root cause, and recommends fixes.

| Component | What it does |
|---|---|
| Prompt Builder | Convert investigation data into an LLM prompt |
| LLM Reasoning Layer | Uses OpenRouter via InsForge (Claude, GPT, DeepSeek) |
| Root Cause Analyzer | Detect the primary issue, correlate signals |
| Fix Recommendation Engine | Suggest kubectl fixes, recommend YAML updates |
| Confidence Scoring | Confidence % for the diagnosis |

## InsForge Backend

| Component | What it does |
|---|---|
| Authentication | User login |
| API Layer | Trigger investigations, return AI analysis |
| Investigation History | Store previous incidents and root cause reports |
| Realtime Updates | Live investigation progress |

## Frontend Dashboard

Triggers investigations and shows progress, root cause, suggested fixes, and history.

```
Incident: Payment Service Failure
Status: Investigating...

  Pods Checked
  Events Analyzed
  Logs Processed

Root Cause:   ImagePullBackOff
Suggested Fix: Update invalid image tag
```

## End-to-End Workflow

```mermaid
flowchart TD
    A["User clicks 'Investigate Cluster'"] --> B["Frontend sends API request"]
    B --> C["FastAPI Backend (Orchestration)"]
    C --> D["Authenticate User (InsForge)"]
    D --> E["Investigation Layer"]
    E --> F["AI Kubernetes Agent"]
    F --> G["LLM Reasoning (OpenRouter via InsForge)"]
    G --> H["Root Cause Analysis"]
    H --> I["Suggested Fix Generated"]
    I --> J["Save History + Realtime Updates"]
    J --> K["User sees Diagnosis"]
```

## Example Failure Flow

| Stage | Result |
|---|---|
| Issue | Payment service unavailable |
| Detected Problem | CrashLoopBackOff |
| Root Cause | DATABASE_URL environment variable missing |
| Confidence | 94% |
| Suggested Fix | Update deployment.yaml and add secret reference |
| Prevention | Add startup validation checks |

## Supported Kubernetes Problems

- CrashLoopBackOff
- ImagePullBackOff
- OOMKilled
- Pending Pods
- Resource Exhaustion
- Deployment Rollout Failures
- Service Selector Mismatch
- DNS Resolution Problems
- Readiness/Liveness Probe Failures
- Networking Issues

## Live Deployment

`https://ai-k8s-agent.public-url.app`
