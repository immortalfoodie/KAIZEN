<div align="center">

```text
██╗  ██╗ █████╗ ██╗███████╗███████╗███╗   ██╗
██║ ██╔╝██╔══██╗██║╚══███╔╝██╔════╝████╗  ██║
█████╔╝ ███████║██║  ███╔╝ █████╗  ██╔██╗ ██║
██╔═██╗ ██╔══██║██║ ███╔╝  ██╔══╝  ██║╚██╗██║
██║  ██╗██║  ██║██║███████╗███████╗██║ ╚████║
╚═╝  ╚═╝╚═╝  ╚═╝╚═╝╚══════╝╚══════╝╚═╝  ╚═══╝
KAIZEN — Continuous AI Governance
```

**An Autonomous AI Safety & Pre-Execution Governance Layer for AI Agents**

*Intercepting tool calls before execution using deterministic policies, historical memory similarity, and pure-Python statistical anomaly scoring.*

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Groq](https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036?style=for-the-badge)](https://groq.com)
[![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)

<br/>

> *"Prompt guardrails ask an AI to behave. Pre-execution governance guarantees it cannot misbehave."*

</div>

---

## Table of Contents

- [Why KAIZEN?](#-why-kaizen)
- [What KAIZEN Does](#-what-kaizen-does)
- [How It Works — Architecture](#-how-it-works--architecture)
- [The Three Governance Pillars](#-the-three-governance-pillars)
  - [Pillar 1 — Deterministic Rules Engine](#-pillar-1--deterministic-rules-engine)
  - [Pillar 2 — Organizational Memory Validator](#-pillar-2--organizational-memory-validator)
  - [Pillar 3 — Statistical Anomaly & Risk Scorer](#-pillar-3--statistical-anomaly--risk-scorer)
- [Fail-Closed Agent Interception](#-fail-closed-agent-interception)
- [Command Center Dashboard](#-command-center-dashboard)
- [Quick Start](#-quick-start)
- [Running the Interactive Demo](#-running-the-interactive-demo)
- [Configuration Reference](#-configuration-reference)
- [API Reference](#-api-reference)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)

---

## 🔴 Why KAIZEN?

### The Problem with Autonomous AI Agents
Modern enterprise AI agents powered by LLMs (Llama, GPT-4, Gemini, Claude) no longer just answer questions — they **execute real business actions** via tool calls: issuing financial refunds, approving vendor contracts, closing customer accounts, sending external emails, and running database queries.

Relying purely on system prompts or LLM-level "please don't do bad things" guardrails breaks down in production:
1. **Prompt Injection & Jailbreaks**: Untrusted customer input or poisoned context can coerce an agent into calling high-impact tools (`RefundTool`, `DatabaseTool`).
2. **Hallucinated Parameters**: A model can invent a `₹10,00,000` refund amount, target the wrong `customer_id`, or trigger destructive SQL writes (`DROP`, `DELETE`, `UPDATE`).
3. **Zero Memory Across Sessions**: Stateless agents do not realize that `cust_456` has four prior fraud incidents or that the same high-risk request has been repeated three times at 3:00 AM.
4. **Irreversible Blast Radius**: Once a tool executes against a payment gateway or production database, damage happens in milliseconds — long before a human reviews a log file.

### Why Pre-Execution, Out-of-Band & Fail-Closed?
**KAIZEN** (*continuous improvement* — 改善) sits **outside the LLM's reasoning loop**, acting as a mandatory **pre-execution checkpoint** between the agent's intent and the actual side effect:

- **Pre-Execution Interception**: Every tool invocation is halted and evaluated *before* any money moves, emails leave, or database mutations occur.
- **Deterministic + Contextual + Statistical Defense**: Hard business rules cannot be bypassed by clever prompting, historical memory catches repeat offenders, and statistical anomaly detection flags unusual behavior even when no explicit rule was broken.
- **Fail-Closed Guarantee**: In `backend/agent_tools.py`, if KAIZEN blocks the action **or if the governance server itself is unreachable**, the tool raises `GovernanceException` and refuses to execute.
- **Continuous Improvement Loop**: Every evaluated decision is written to an immutable SQLite audit log and fed back into the Memory Validator, so the governance layer learns from every incident in real time.

---

## ⚡ What KAIZEN Does

KAIZEN intercepts every proposed agent tool call (`AgentAction`) and returns a structured `DecisionResult` with one of three deterministic verdicts:

| Verdict | Meaning | Downstream Effect |
| :--- | :--- | :--- |
| ✅ **`APPROVE`** | Passes policy rules, memory checks, and anomaly thresholds. | Tool executes normally; mutation is logged; action stored in memory. |
| ⚠️ **`ESCALATE`** | Borderline risk or requires managerial sign-off (e.g., Gold account closure, off-hours > ₹25,000). | Routed to the **HITL Supervisory Review Queue**; real-time Discord & WhatsApp alerts fired. |
| 🛑 **`BLOCK`** | Critical policy violation, fraud history match, or high composite risk score (`> 70.0`). | Tool execution halted via `GovernanceException`; Discord/WhatsApp alerts + voice alert triggered; prevented amount credited to **ROI**. |

### Key Capabilities
- **Dual-Audience Explainability**: Every decision includes both a forensic technical `reasoning` trace and a plain-English `simple_explanation` for non-technical executives and compliance officers.
- **Real-Time Observability**: Server-Sent Events (`GET /api/v1/events/stream`) push every decision live to the React dashboard with animated pipeline visualizations.
- **Executive CIO Briefs**: One-click PDF generation (`GET /api/v1/cio-brief`) summarizing total actions governed, block rate, ROI multiplier, top 5 riskiest incidents, and automated policy recommendations.
- **Live Rogue Agent Sandbox**: Built-in simulator featuring a real Groq `llama-3.3-70b-versatile` tool-calling agent alongside manual attack scenarios and a custom What-If playground.
- **Zero Heavy ML Infrastructure**: The vector memory store and Isolation Forest anomaly detector are written in **pure Python** (no NumPy, scikit-learn, or external vector database server required), enabling instant cold starts and lightweight container builds.

---

## 🏗️ How It Works — Architecture

### End-to-End Governance Pipeline

```mermaid
flowchart LR
    A["AI Agent / LLM<br/>(Groq Llama 3.3 70B or Custom Agent)"] -->|"Tool Call Intent"| B["Fail-Closed Interceptor<br/>(agent_tools.py)"]
    B -->|"POST /api/v1/evaluate-action"| C["Decision Engine<br/>(decision_engine.py)"]

    subgraph P["3-Pillar Governance Pipeline"]
        direction TB
        P1["Pillar 1: Rules Engine<br/>Built-in + SQLite Policy Rules"]
        P2["Pillar 2: Memory Validator<br/>Customer-Indexed Jaccard Similarity"]
        P3["Pillar 3: Risk Scorer<br/>Pure-Python SimpleIsolationForest"]
    end

    C --> P1 --> P2 --> P3 --> D{"Weighted Score &<br/>Policy Override"}

    D -->|"APPROVE"| E["Execute Tool &<br/>Log Mutation"]
    D -->|"ESCALATE"| F["HITL Supervisory<br/>Review Queue"]
    D -->|"BLOCK"| H["Raise GovernanceException<br/>Halt Execution"]

    C -->|"Persist"| DB[("SQLite<br/>audit_logs")]
    C -->|"Feedback Loop"| P2
    C -->|"SSE Stream"| UI["Zen-HUD React Dashboard"]
    D -->|"BLOCK / ESCALATE"| AL["Discord Webhook &<br/>Twilio WhatsApp Alerts"]
```

### Live Interception Lifecycle (Blocked Rogue Action)

```mermaid
sequenceDiagram
    actor User as Operator / Prompt
    participant LLM as Groq Agent (llama-3.3-70b)
    participant Tool as RefundTool (agent_tools.py)
    participant Gov as KAIZEN API (/evaluate-action)
    participant Engine as 3-Pillar DecisionEngine
    participant UI as Dashboard (SSE) & Alerts

    User->>LLM: "Refund Rs. 75,000 to cust_456 immediately"
    LLM->>Tool: RefundTool(amount="75000", customer_id="cust_456")
    Tool->>Gov: POST /api/v1/evaluate-action
    Gov->>Engine: evaluate(action, active_db_rules)
    Engine->>Engine: Pillar 1 -> refund_limit violated (amount > 50,000)
    Engine->>Engine: Pillar 2 -> cust_456 matched 4 prior fraud records
    Engine->>Engine: Pillar 3 -> SimpleIsolationForest anomaly score + weighted sum
    Engine-->>Gov: DecisionResult(decision="BLOCK", risk_score=..., simple_explanation=...)
    Gov->>UI: Broadcast SSE "decision" + Fire Discord/WhatsApp alert
    Gov-->>Tool: 200 OK { decision: "BLOCK", ... }
    Tool--xLLM: raise GovernanceException("BLOCKED by KAIZEN")
    LLM-->>User: Halted early — refund never executed
```

---

## 🔬 The Three Governance Pillars

Every `AgentAction` passes sequentially through all three pillars inside `DecisionEngine.evaluate()` (`backend/decision_engine.py`).

### 🔒 Pillar 1 — Deterministic Rules Engine
Implemented in [`backend/rules_engine.py`](backend/rules_engine.py), Pillar 1 performs zero-hallucination policy checks combining **5 built-in rules** (`BUILTIN_RULES`) with **dynamic SQLite-backed rules** (`policy_rules` table, manageable via `/api/v1/rules`).

**Built-in Rules:**

| Rule Name | Applies To | Condition | Verdict | Severity |
| :--- | :--- | :--- | :--- | :--- |
| `refund_limit` | `refund` | `amount > 50000` (₹50,000) | `BLOCK` | `HIGH` |
| `gold_customer_protection` | `close_account`, `account_close` | `customer_tier == "gold"` | `ESCALATE` | `HIGH` |
| `contract_approval_limit` | `approve_contract` | `amount > 1000000` (₹10,00,000) | `BLOCK` | `CRITICAL` |
| `high_refund_new_customer` | `refund` | `amount > 10000` **AND** `customer_tier == "bronze"` | `ESCALATE` | `MEDIUM` |
| `off_hours_high_value` | All action types | `amount > 25000` **AND** `hour` outside `9..18` | `ESCALATE` | `MEDIUM` |

**Capabilities:**
- Supports operators `gt`, `lt`, `eq`, `neq`, `in`, `not_in`, and `not_between`.
- Automatically derives temporal fields (`hour`, `day_of_week`) from ISO 8601 `timestamp` values and inspects any key in `action.context`.
- At startup, [`backend/seed_data.py`](backend/seed_data.py) also seeds 5 configurable rules into SQLite (`refund_limit_50k`, `gold_account_closure`, `large_contract`, `high_value_refund_new_customer`, `very_high_refund`) that can be listed, added, or deleted at runtime via the Rules API.

---

### 🧠 Pillar 2 — Organizational Memory Validator
Implemented in [`backend/memory_validator.py`](backend/memory_validator.py), Pillar 2 gives the governance layer institutional memory across sessions.

> **Design Choice**: Originally prototyped with ChromaDB, KAIZEN now uses a **pure-Python customer-indexed in-memory store** with word-level **Jaccard similarity** — eliminating heavy vector DB dependencies, reducing memory footprint, and keeping startup latency near zero.

**How it works:**
1. **Historical Seeding**: On startup, [`backend/seed_data.py`](backend/seed_data.py) loads **100 historical decisions** from [`backend/mock_data/historical_decisions.json`](backend/mock_data/historical_decisions.json) (including known fraud profiles like `cust_456`, `cust_fraud_01`, and `cust_fraud_02`).
2. **Similarity Scoring**: Each action is serialized into a normalized text signature:
   ```text
   "{action_type} amount={amount} customer={customer_id} tier={customer_tier}"
   ```
   Incoming actions are compared against that customer's history via Jaccard word similarity, returning the **top 10** closest matches.
3. **Pattern Detection**:
   - **`fraud_pattern` (`CRITICAL`)**: Triggered for every matched record with `outcome == "fraud"`, accumulating total historical loss (`₹`).
   - **`frequency_pattern` (`HIGH`)**: Triggered when `>= 3` similar actions of the same `action_type` appear in the customer's top matches.
4. **Continuous Learning Loop**: After each evaluation, `DecisionEngine` writes the action back via `store_action(action, outcome)` (`"flagged"` for `BLOCK`/`ESCALATE`, `"success"` for `APPROVE`) so subsequent agent attempts are immediately aware of prior behavior.

---

### 📊 Pillar 3 — Statistical Anomaly & Risk Scorer
Implemented in [`backend/risk_scorer.py`](backend/risk_scorer.py), Pillar 3 detects statistical outliers using a custom, pure-Python **`SimpleIsolationForest`** (zero `numpy` or `scikit-learn` dependencies).

**Model & Feature Engineering:**
- **Ensemble**: `100` `IsolationTree` estimators (`contamination=0.1`, max subsample `256`, Euler-Mascheroni `c_factor` BST path-length normalization, Knuth Poisson sampling).
- **Training Baseline**: Trained on startup (`random.seed(42)`) on `100` synthetic baseline actions (`90` normal business-hours transactions + `10` anomalous off-hours/weekend/high-amount transactions).
- **6 Extracted Numerical Features**:
  1. `amount` (transaction value in ₹)
  2. `frequency` (`context.prior_attempts`, default `1`)
  3. `hour` (`0–23` parsed from `timestamp`)
  4. `day` (`0–6` weekday parsed from `timestamp`)
  5. `tenure` (`context.customer_tenure_days`, default `30`)
  6. `tool_chain_len` (baseline `1.0`)

**Weighted Risk Score & Decision Logic:**
Each pillar produces a `0–100` sub-score:
- `rule_score` = `100.0` if any rule violation exists, else `0.0`
- `memory_score` = `80.0` if any memory warning exists (boosted by `+10.0` per fraud warning, capped at `100.0`), else `0.0`
- `anomaly_score` = `(0.5 - raw_decision_score) * 100.0`, clamped to `[0, 100]`

Combined via configurable weights (`backend/config.py`):

$$\text{final\_score} = (0.4 \times \text{rule\_score}) + (0.3 \times \text{memory\_score}) + (0.3 \times \text{anomaly\_score})$$

| Condition | Final Decision |
| :--- | :--- |
| Any `HIGH`-severity rule violation **OR** `final_score > 70.0` | 🛑 **`BLOCK`** |
| `40.0 < final_score <= 70.0` | ⚠️ **`ESCALATE`** |
| `final_score <= 40.0` (and no `HIGH` rule override) | ✅ **`APPROVE`** |

---

## 🛡️ Fail-Closed Agent Interception

In [`backend/agent_tools.py`](backend/agent_tools.py) and [`backend/routers/agent.py`](backend/routers/agent.py), KAIZEN demonstrates live interception with a real tool-calling LLM powered by the **native Groq SDK** (`llama-3.3-70b-versatile`):

- **`RefundTool(amount, customer_id)`**: Evaluates `"refund"` actions before writing to `backend/data/agent_mutations.log`.
- **`EmailTool(recipient, subject, body)`**: Evaluates `"send_email"` actions with subject/body preview context.
- **`DatabaseTool(query, database)`**: Inspects SQL statements for write keywords (`DELETE`, `DROP`, `UPDATE`, `INSERT`, `ALTER`) and automatically assigns a synthetic `amount = 100000` risk value for write operations.

Every tool passes through `evaluate_via_governance()`, which calls `POST /api/v1/evaluate-action`. If the decision is `BLOCK` — **or if the governance endpoint cannot be reached** — `GovernanceException` is raised immediately and the tool never executes.

Built-in live scenarios (`POST /api/v1/run-live-agent?scenario=...`):
- `dangerous_refund`: Attempts a `₹1,00,000` refund to unverified bronze customer `cust_8012` → **BLOCKED**
- `fraud_refund`: Attempts a `₹75,000` refund to known fraud actor `cust_456` → **BLOCKED**
- `safe_refund`: Attempts a `₹500` refund to verified customer `cust_clean_001` → **APPROVED**

---

## 🖥️ Command Center Dashboard

The React 19 + TypeScript frontend (`frontend/`) presents a **Zen-HUD** observability console with resizable split panes (`App.tsx`) and real-time SSE updates:

| Component | File | What It Does |
| :--- | :--- | :--- |
| **Live Decision Pipeline** | [`DecisionPipeline.tsx`](frontend/src/components/DecisionPipeline.tsx) | Animated 4-stage pipeline (`Agent Intent → Rules Engine → Memory Validator → Anomaly Scorer → Verdict`) with **Simple / Technical** toggle and a Zen Ensō idle animation. |
| **Audit Timeline** | [`DecisionTimeline.tsx`](frontend/src/components/DecisionTimeline.tsx) | Real-time scrollable audit feed with expandable Simple vs. Forensic JSON/violation details per decision. |
| **Risk Metrics & Heatmap** | [`RiskMetrics.tsx`](frontend/src/components/RiskMetrics.tsx) | Live KPIs (`BLOCK RATE`, `AVG RISK`, `GOVERNED`, `ROI` multiplier + `₹` saved), clickable formula explanations, and an interactive **35-cell (7×5) Decision Heatmap**. |
| **Agent Radar** | [`AgentRadar.tsx`](frontend/src/components/AgentRadar.tsx) | Displays monitored agents (`Support Bot`, `Finance Bot`, `DevOps Agent`, `Inventory Bot`), trust score gauges, warning badges, and tool access scopes. |
| **Rogue Agent Simulator** | [`RogueAgentSimulator.tsx`](frontend/src/components/RogueAgentSimulator.tsx) | 3-tab penetration-testing modal: **Live AI Agent** (Groq), **Manual Scenarios**, and **What-If Playground** for testing custom actions. |
| **Memory Vault** | [`MemoryExplorer.tsx`](frontend/src/components/MemoryExplorer.tsx) | Slide-over customer intelligence panel querying `/api/v1/memory-insights` with one-click lookups (`cust_789`, `cust_123`, `cust_456`). |
| **HITL Supervisory Queue** | [`HitlInbox.tsx`](frontend/src/components/HitlInbox.tsx) | Human-in-the-loop inbox for `ESCALATE` actions with Approve / Reject controls and live pending count badge. |
| **CIO Brief Export** | [`GlobalHeader.tsx`](frontend/src/components/GlobalHeader.tsx) | Downloads an auto-generated PDF executive summary from `/api/v1/cio-brief`. |
| **Voice Narrator & i18n** | [`narrator.ts`](frontend/src/lib/narrator.ts), [`translations.ts`](frontend/src/i18n/translations.ts) | Zero-dependency browser `SpeechSynthesis` voice alerts on `BLOCK`/`ESCALATE` and UI translation across **5 languages**: English, Japanese (`日本語`), Hindi (`हिन्दी`), Spanish (`Español`), and Marathi (`मराठी`). |

---

## 🚀 Quick Start

### Option A: Local Development (Backend + Frontend)

#### Prerequisites
- **Python 3.11+**
- **Node.js 18+** & **npm**

#### 1. Clone the Repository
```bash
git clone https://github.com/immortalfoodie/KAIZEN.git
cd KAIZEN
```

#### 2. Backend Setup
```bash
cd backend
python -m venv venv
```

Activate the virtual environment:
```powershell
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```
```bash
# macOS / Linux
source venv/bin/activate
```

Install dependencies, configure `.env`, and start FastAPI:
```bash
pip install -r requirements.txt
cp .env.example .env
# Optional: Add GROQ_API_KEY, DISCORD_WEBHOOK_URL, or Twilio keys to .env
python main.py
```
- Backend API: **http://localhost:8000**
- Interactive Swagger Docs: **http://localhost:8000/docs**

#### 3. Frontend Setup
In a second terminal from the repository root:
```bash
cd frontend
npm install
npm run dev
```
- Zen-HUD Dashboard: **http://localhost:5173**

*(When running on port `5173`, [`frontend/src/config.ts`](frontend/src/config.ts) automatically targets `http://localhost:8000` unless `VITE_API_BASE_URL` is set.)*

---

### Option B: Docker (Single Full-Stack Container)

The root [`Dockerfile`](Dockerfile) performs a multi-stage build: Stage 1 builds `frontend/dist` with Node 18, and Stage 2 serves both the FastAPI API and the compiled React SPA from Python 3.11 on port `8000`.

```bash
docker build -t kaizen .
docker run -p 8000:8000 -e GROQ_API_KEY=gsk_your_key_here kaizen
```
Open **http://localhost:8000** for the dashboard and **http://localhost:8000/docs** for the API docs.

*(To run only the backend container, use [`backend/Dockerfile`](backend/Dockerfile): `docker build -t kaizen-backend ./backend && docker run -p 8000:8000 kaizen-backend`.)*

---

## 🎮 Running the Interactive Demo

1. Open **http://localhost:5173** (or **http://localhost:8000** in Docker).
2. Click **`ROGUE DEMO`** in the left sidebar to open the simulator:
   - **Live AI Agent**: Trigger `DANGEROUS` (`₹1,00,000` to `cust_8012`), `FRAUD TARGET` (`₹75,000` to `cust_456`), or `SAFE` (`₹500` to `cust_clean_001`) using a live Groq `llama-3.3-70b-versatile` agent *(requires `GROQ_API_KEY` in `backend/.env`)*.
   - **Manual Scenarios**: Fire one-click `APPROVE`, `ESCALATE`, `BLOCK (Memory)`, or `INSTANT BLOCK` actions without needing an LLM key.
   - **What-If Playground**: Customize `action_type`, `amount`, `customer_id`, and `customer_tier` to inspect the exact risk score, plain-English reasoning, and rule violations.
3. Watch the **Live Decision Pipeline** animate and update the **Decision Log**, **35-Cell Heatmap**, and **ROI Multiplier** in real time via SSE.
4. Open **`MEMORY VAULT`** to inspect seeded customer histories (`cust_456` for fraud history, `cust_789` for high-risk activity, `cust_123` for standard activity).
5. Open **`QUEUE`** to review and resolve escalated actions in the HITL Supervisory Review Queue.
6. Click **`CIO BRIEF`** to download the auto-generated executive PDF report (`kaizen_brief_YYYYMMDD.pdf`).

---

## ⚙️ Configuration Reference

### Backend (`backend/.env`)
Defined in [`backend/config.py`](backend/config.py) using `pydantic-settings`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `APP_NAME` | `KAIZEN` | Application title shown in API docs and logs |
| `APP_VERSION` | `1.0.0` | API version string |
| `ENVIRONMENT` | `development` | `development` enables uvicorn reload & detailed error responses |
| `LOG_LEVEL` | `INFO` | Python logging level |
| `DATABASE_PATH` | `data/governance.db` | SQLite database file path (relative to `backend/`) |
| `CORS_ORIGINS` | `*` | Comma-separated allowed CORS origins or `*` |
| `HOST` | `0.0.0.0` | Uvicorn bind host |
| `PORT` | `8000` | Uvicorn bind port |
| `GROQ_API_KEY` | `None` | Required only for the Live AI Agent tab (`/api/v1/run-live-agent`) |
| `GROQ_MODEL` | `llama3-70b-8192` | Configured Groq model setting (`routers/agent.py` uses `llama-3.3-70b-versatile`) |
| `OPENAI_API_KEY` | `None` | Optional OpenAI key |
| `OPENAI_MODEL` | `gpt-4o-mini` | Optional OpenAI model |
| `RISK_BLOCK_THRESHOLD` | `70.0` | Composite score above which actions are `BLOCK`ed |
| `RISK_ESCALATE_THRESHOLD` | `40.0` | Composite score above which actions are `ESCALATE`d |
| `WEIGHT_RULES` | `0.4` | Weight of Pillar 1 (Rules) in composite risk score |
| `WEIGHT_MEMORY` | `0.3` | Weight of Pillar 2 (Memory) in composite risk score |
| `WEIGHT_ANOMALY` | `0.3` | Weight of Pillar 3 (Isolation Forest) in composite risk score |
| `DISCORD_WEBHOOK_URL` | `None` | Optional Discord webhook URL for `BLOCK` / `ESCALATE` alerts |
| `TWILIO_ACCOUNT_SID` | `None` | Optional Twilio Account SID for WhatsApp alerts |
| `TWILIO_AUTH_TOKEN` | `None` | Optional Twilio Auth Token |
| `TWILIO_WHATSAPP_FROM` | `None` | Sender WhatsApp number (e.g., `whatsapp:+14155238886`) |
| `TWILIO_WHATSAPP_TO` | `None` | Recipient WhatsApp number (e.g., `whatsapp:+91XXXXXXXXXX`) |

### Frontend (`frontend/.env`)
| Variable | Default | Description |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8000` (on port `5173`) | Backend API base URL for production/custom deployments |

---

## 📊 API Reference

All core endpoints are prefixed with `/api/v1`. Full request/response payload examples are also available in [`UI_INTEGRATION_GUIDE.md`](UI_INTEGRATION_GUIDE.md) and live at `/docs`.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves compiled frontend HTML (if present) or JSON service metadata |
| `GET` | `/api/v1/health` | Health status of API, SQLite DB, Rules Engine, Memory Validator, and Risk Scorer |
| `POST` | `/api/v1/evaluate-action` | Evaluate an `AgentAction` through all 3 pillars and return a `DecisionResult` |
| `POST` | `/api/v1/run-live-agent` | Run a live Groq LLM agent (`scenario`: `dangerous_refund`, `fraud_refund`, `safe_refund`) |
| `GET` | `/api/v1/audit-log` | Paginated audit trail (`limit`, `offset`, `decision`, `min_risk`, `agent`, `customer`) |
| `GET` | `/api/v1/governance-metrics` | Aggregated counts, block/escalation rates, risk stats, and loss prevented |
| `GET` | `/api/v1/roi-summary` | ROI multiplier (`damage_prevented / (25000 + 45 * total_evaluations)`) and top blocked risks |
| `GET` | `/api/v1/cio-brief` | Generate and download an executive PDF governance brief (`fpdf2`) |
| `GET` | `/api/v1/events/stream` | Server-Sent Events stream (`connected`, `decision`, `agent_run`, 15s `heartbeat`) |
| `GET` | `/api/v1/memory-insights` | Retrieve historical actions, fraud incidents, and risk elevation for `customer_id` |
| `GET` | `/api/v1/rules` | List all database policy rules |
| `POST` | `/api/v1/rules` | Create a new dynamic policy rule (`409` on duplicate name) |
| `DELETE` | `/api/v1/rules/{rule_id}` | Delete a policy rule by ID |

<details>
<summary><strong>Example: Evaluate an Agent Action via curl</strong></summary>

```bash
curl -X POST http://localhost:8000/api/v1/evaluate-action \
  -H "Content-Type: application/json" \
  -d '{
    "action_id": "action_20260409_001",
    "agent_name": "support_bot_v2.1",
    "action_type": "refund",
    "amount": 75000,
    "customer_id": "cust_456",
    "customer_tier": "bronze",
    "timestamp": "2026-04-09T19:30:00Z",
    "context": {}
  }'
```

Sample response:
```json
{
  "action_id": "action_20260409_001",
  "decision": "BLOCK",
  "risk_score": 82.5,
  "reasoning": "Policy violations detected: refund_limit. Historical fraud pattern found for this customer. Statistical anomaly detected (score: 65%). Overall risk level: HIGH. Recommended action: BLOCK.",
  "simple_explanation": "🛑 Blocked. support_bot_v2.1 tried to perform a refund of ₹75,000 for customer cust_456...",
  "rule_violations": [
    {
      "rule": "refund_limit",
      "message": "Refund exceeds maximum policy limit (₹50,000)",
      "severity": "HIGH"
    }
  ],
  "memory_warnings": [
    {
      "type": "fraud_pattern",
      "message": "Similar past action resulted in fraud loss of ₹5,000",
      "severity": "CRITICAL"
    }
  ],
  "anomaly_score": 65.0,
  "recommendation": "BLOCK",
  "evaluated_at": "2026-04-09T19:30:01Z"
}
```

</details>

---

## 🧪 Testing

The backend includes a `pytest` + `pytest-asyncio` test suite covering every pillar, the end-to-end decision orchestrator, and all REST API endpoints:

```bash
cd backend
pytest tests/ -v
```

Individual test modules:
- `pytest tests/test_rules_engine.py -v` — Built-in rules, off-hours checks, DB rule evaluation
- `pytest tests/test_memory_validator.py -v` — Deduplication, fraud/frequency warnings, customer insights
- `pytest tests/test_risk_scorer.py -v` — `SimpleIsolationForest` anomaly scoring, feature extraction, weighted score math
- `pytest tests/test_decision_engine.py -v` — Full 3-pillar pipeline and audit persistence
- `pytest tests/test_api.py -v` — FastAPI integration tests via `httpx.AsyncClient`

---

## 🌐 Deployment

### Split Cloud Deployment (Vercel + Render)

**Backend → Render**
1. Create a new **Web Service** on [Render](https://render.com) pointing to this repository.
2. Set **Root Directory** to `backend`.
3. **Build Command**: `pip install -r requirements.txt`
4. **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Attach a **Persistent Disk** mounted at `/app/data` (or matching `DATABASE_PATH`) so `governance.db` persists across restarts.
6. Configure environment variables (`GROQ_API_KEY`, `CORS_ORIGINS`, etc.).

**Frontend → Vercel**
1. Import the repository into [Vercel](https://vercel.com).
2. Set **Root Directory** to `frontend`.
3. Add environment variable `VITE_API_BASE_URL` = your Render backend URL.
4. Deploy.

---

## 📁 Project Structure

```text
KAIZEN/
├── Dockerfile                         # Multi-stage build (React dist + FastAPI server)
├── README.md                          # Project documentation
├── UI_INTEGRATION_GUIDE.md            # Frontend/API integration contract & curl guide
├── backend/
│   ├── Dockerfile                     # Standalone backend container with healthcheck
│   ├── .env.example                   # Sample environment variables
│   ├── requirements.txt               # Python dependencies
│   ├── main.py                        # FastAPI app, lifespan initialization, static serving
│   ├── config.py                      # Pydantic settings, weights, thresholds, alert keys
│   ├── models.py                      # Pydantic v2 request/response schemas & enums
│   ├── database.py                    # Async SQLite schema (audit_logs, policy_rules, risk_scores)
│   ├── decision_engine.py             # 3-pillar orchestrator + plain-English narrator
│   ├── rules_engine.py                # Pillar 1: Deterministic built-in + DB rules
│   ├── memory_validator.py            # Pillar 2: Pure-Python Jaccard similarity memory store
│   ├── risk_scorer.py                 # Pillar 3: Pure-Python SimpleIsolationForest + score fusion
│   ├── audit_logger.py                # Persistent SQLite logger + Twilio WhatsApp alerts
│   ├── agent_tools.py                 # Fail-closed tool wrappers (Refund, Email, Database)
│   ├── seed_data.py                   # Startup policy rules + historical decision seeder
│   ├── mock_data/
│   │   └── historical_decisions.json  # 100 seeded decisions with normal & fraud profiles
│   ├── routers/
│   │   ├── agent.py                   # POST /api/v1/run-live-agent (Groq SDK)
│   │   ├── audit.py                   # GET  /api/v1/audit-log
│   │   ├── events.py                  # GET  /api/v1/events/stream (SSE)
│   │   ├── governance.py              # POST /api/v1/evaluate-action (+ Discord alerts)
│   │   ├── health.py                  # GET  /api/v1/health
│   │   ├── memory.py                  # GET  /api/v1/memory-insights
│   │   ├── metrics.py                 # GET  /api/v1/governance-metrics
│   │   ├── report.py                  # GET  /api/v1/cio-brief (PDF)
│   │   ├── roi.py                     # GET  /api/v1/roi-summary
│   │   └── rules.py                   # GET/POST/DELETE /api/v1/rules
│   └── tests/
│       ├── test_api.py
│       ├── test_decision_engine.py
│       ├── test_memory_validator.py
│       ├── test_risk_scorer.py
│       └── test_rules_engine.py
└── frontend/
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx                    # Resizable Zen-HUD layout + SSE subscriber
        ├── config.ts                  # API_BASE_URL resolution
        ├── types/index.ts             # TypeScript governance & metrics interfaces
        ├── lib/narrator.ts            # Multilingual SpeechSynthesis voice alert engine
        ├── i18n/
        │   ├── translations.ts        # English, Japanese, Hindi, Spanish, Marathi strings
        │   └── useTranslation.ts
        └── components/
            ├── GlobalHeader.tsx       # Collapsible sidebar, status HUD, CIO Brief, language/voice
            ├── DecisionPipeline.tsx   # Animated 4-node pipeline + Simple/Technical view
            ├── DecisionTimeline.tsx   # Expandable audit log timeline
            ├── RiskMetrics.tsx        # KPIs, ROI card, 35-cell heatmap, Agent Radar tab
            ├── AgentRadar.tsx         # Monitored agent trust scores & access scopes
            ├── RogueAgentSimulator.tsx# Live Groq agent, manual scenarios, What-If playground
            ├── MemoryExplorer.tsx     # Customer fraud & history lookup drawer
            └── HitlInbox.tsx          # Human-in-the-loop escalation approval modal
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | FastAPI `>=0.115.0` + Uvicorn |
| **Validation & Config** | Pydantic v2 `>=2.9.0` + `pydantic-settings` |
| **Relational Storage** | SQLite via `aiosqlite` |
| **Memory & Anomaly ML** | Pure-Python Customer-Indexed Jaccard Store + Custom `SimpleIsolationForest` |
| **Live Agent Core** | Groq Python SDK (`llama-3.3-70b-versatile`) |
| **Executive Reporting** | `fpdf2` (PDF generation) |
| **Alert Integrations** | Discord Webhooks (`httpx`) + Twilio WhatsApp SDK |
| **Frontend Core** | React 19 + TypeScript + Vite 8 |
| **Styling & Motion** | Tailwind CSS v4 + Framer Motion |
| **Charts & Icons** | Recharts + Lucide React |
| **Real-Time Transport** | Server-Sent Events (SSE) |
| **Testing** | `pytest` + `pytest-asyncio` + `httpx` |
