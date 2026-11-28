<h1 align="center">🩺 MediCopilot</h1>

<h3 align="center">A multi-agent clinical briefing assistant that turns a patient chart into a structured pre-visit summary for a clinician to review</h3>

<p align="center"><i>Sign in, pick a patient and watch nine specialized agents retrieve guidelines, check drug safety, score risk, challenge the diagnosis and draft a SOAP note.</i></p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB">
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Retrieval" src="https://img.shields.io/badge/Retrieval-FAISS%20%2B%20LangChain-0467DF">
  <img alt="LLM" src="https://img.shields.io/badge/LLM-Groq%20Llama%203.1%208B-F55036">
  <img alt="FHIR" src="https://img.shields.io/badge/FHIR-R4%20sandbox-E8590C">
  <img alt="Auth" src="https://img.shields.io/badge/auth-JWT-000000?logo=jsonwebtokens&logoColor=white">
  <img alt="Checks" src="https://img.shields.io/badge/internal%20checks-27-2F9E6B">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

> **Not a medical device.** This is an educational hackathon-origin prototype. AI output may be incomplete or wrong and must not be used for real patient-care decisions. Briefings currently run on **mock patient profiles**, not live FHIR records, and the guideline index, rules and checks are project-defined and not clinically validated. See [Limits and honesty notes](#limits-and-honesty-notes).

---

Doctors spend minutes per patient reviewing scattered chart data before a visit.
MediCopilot explores how an agent pipeline can assemble that context into one reviewable
briefing: a differential diagnosis, drug-safety alerts, risk scores, a SOAP note and a
spoken summary. It was built for the Prompt Opinion Healthcare AI Hackathon and has since been
rebuilt with JWT authentication, a React console, a FHIR sandbox client and structured logging.

**Stack:** FastAPI, LangChain, FAISS, Groq (Llama 3.1 8B Instant), HAPI FHIR R4, structlog, React (Vite + Tailwind), Zustand

---

## Table of contents

1. [What it does](#what-it-does)
2. [Architecture](#architecture)
3. [Design decisions](#design-decisions)
4. [Project structure](#project-structure)
5. [Getting started](#getting-started)
6. [API reference](#api-reference)
7. [Frontend](#frontend)
8. [Evaluation](#evaluation)
9. [Known gaps](#known-gaps)
10. [Roadmap](#roadmap)
11. [Limits and honesty notes](#limits-and-honesty-notes)

---

## What it does

1. A clinician **signs in** and receives an 8-hour JWT.
2. The dashboard lists patients from the **HAPI FHIR R4 public sandbox**, with a mock
   fallback if the sandbox is unavailable.
3. Opening a patient calls `POST /invoke`, which runs the **orchestrator** over nine agents.
4. **Rule-based anomaly checks** flag vital-sign values before any LLM call.
5. A **RAG agent** retrieves passages from a local FAISS index of WHO, ADA, ACC and JNC guidelines.
6. A **diagnosis agent** drafts a differential with confidence scores, a **drug-safety agent**
   checks interactions and contraindications, and a **risk agent** applies Framingham/ACC-style scoring.
7. A **second-opinion agent** challenges the primary diagnosis.
8. A **SOAP generator** combines everything into S/O/A/P documentation, which can be
   edited in the UI and read aloud with browser text-to-speech.

The guiding rule is that **the output is a draft for a professional to review**. Each
request gets a trace ID so a briefing can be followed through the logs.

---

## Architecture

### System overview

```mermaid
flowchart LR
    UI["React console<br/>(Vite + Tailwind, Zustand)"] -- "REST + JWT" --> API["FastAPI<br/>(tracing middleware)"]
    API --> AUTH["JWT auth<br/>(8-hour tokens)"]
    API -- "GET /patients" --> FHIR["FHIR client"]
    FHIR --> HAPI["HAPI FHIR R4 sandbox"]
    FHIR -. "fallback" .-> MOCK["Mock patients (13)"]
    API -- "POST /invoke" --> ORCH["Orchestrator"]
    ORCH -- "patient profile<br/>(mock today)" --> MOCK
    ORCH --> AGENTS["9 specialized agents"]
    AGENTS --> LLM["Groq<br/>llama-3.1-8b-instant"]
    AGENTS --> IDX[("FAISS guideline index")]
```

The patient **list** can come from the live sandbox, but the **briefing** is generated from
mock patient profiles. Wiring FHIR bundles into the agents is the main roadmap item.

### The briefing pipeline

```mermaid
flowchart TD
    P[patient profile] --> M[memory agent<br/>visit history trends]
    P --> A[anomaly detector<br/>rule-based, no LLM]
    M --> R[RAG agent<br/>FAISS guideline retrieval]
    A --> R
    R --> D[diagnosis agent<br/>differential + confidence]
    D --> S[drug-safety agent<br/>interactions, contraindications]
    S --> K[risk-scoring agent<br/>Framingham / ACC]
    K --> O[second-opinion agent<br/>challenges the diagnosis]
    O --> N[SOAP note generator]
    N --> B[structured briefing<br/>for clinician review]
```

| Agent | Responsibility |
|---|---|
| `FHIRAgent` | Fetch a patient bundle from the HAPI FHIR R4 sandbox |
| `MemoryAgent` | Analyze visit history for clinical trends |
| `AnomalyDetector` | Rule-based vital-sign checks, run before the LLM |
| `RAGAgent` | Retrieve relevant guidelines from FAISS |
| `DiagnosisAgent` | Draft a differential diagnosis with confidence scores |
| `DrugSafetyAgent` | Check medication interactions and contraindications |
| `RiskScoringAgent` | Calculate risk percentages using Framingham/ACC guidelines |
| `SecondOpinionAgent` | Challenge the primary diagnosis for a balanced assessment |
| `SOAPNoteGenerator` | Synthesize all outputs into clinical documentation |

The pipeline order is drawn from the orchestrator's sequential design. `agents/orchestrator.py`
is the source of truth.

### Request lifecycle

```mermaid
sequenceDiagram
    participant U as React UI
    participant A as FastAPI
    participant F as FHIR client
    participant O as Orchestrator
    U->>A: POST /auth/login
    A-->>U: JWT
    U->>A: GET /patients (Bearer)
    A->>F: fetch list
    F-->>A: HAPI sandbox patients or mock fallback
    A-->>U: patient list
    U->>A: POST /invoke {patient_id} (Bearer)
    A->>O: run 9-agent pipeline
    O-->>A: briefing + agent trace
    A-->>U: DDx, drug safety, risk, SOAP
```

---

## Design decisions

| Decision | Why |
|---|---|
| **Specialized agents** | Each step (retrieval, drug safety, risk, second opinion, SOAP) has one job, so prompts stay small and each step can be inspected in the agent trace. |
| **Rules before the LLM** | Vital-sign anomaly checks run as plain code, so the most safety-relevant signals do not depend on a model noticing them. |
| **Separate second opinion** | A dedicated agent reviews the diagnosis instead of the same prompt grading itself. It is a challenge step, not a verification. |
| **Local guideline RAG** | FAISS over a local set of WHO, ADA, ACC and JNC guidelines keeps retrieved context inspectable. |
| **FHIR with a mock fallback** | The client targets the public HAPI sandbox and falls back to mock patients so the demo still runs when the sandbox is down. |
| **JWT on protected endpoints** | `/invoke` and `/patients` require a token. The signing secret comes from the environment. |
| **CORS locked to known origins** | v1 allowed `*`. v2 restricts it to the configured frontend origin. |
| **Structured logging with trace IDs** | structlog JSON logs replaced `print()`, and middleware stamps each request so one briefing can be followed end to end. |
| **Fast, small model** | Llama 3.1 8B Instant on Groq keeps nine sequential LLM-backed steps responsive. The trade-off is weaker clinical text (see [Known gaps](#known-gaps)). |

---

## Project structure

```
medicopilot/
├── main.py                  # FastAPI v2.0, JWT-protected endpoints
├── logging_config.py        # structlog configuration
├── middleware.py            # request tracing middleware
├── utils.py                 # shared helpers
├── agent_card.json          # A2A agent card
├── test_local.py            # local test script
├── requirements.txt
├── render.yaml, Procfile, runtime.txt, .python-version   # Render deployment
├── .env.example
├── auth/                    # JWT auth: login, tokens, registry
│   ├── jwt_handler.py
│   ├── middleware.py
│   ├── models.py
│   └── registry.py
├── routes/
│   └── auth_router.py       # /auth/login, /auth/me, /auth/logout
├── fhir/
│   ├── hapi_client.py       # HAPI FHIR R4 client + mock fallback
│   └── mock_client.py       # 13 demo patients
├── rag/
│   └── retriever.py         # FAISS vectorstore
├── agents/
│   ├── orchestrator.py      # main pipeline
│   ├── anomaly_detector.py
│   ├── diagnosis_agent.py
│   ├── drug_agent.py
│   ├── risk_agent.py
│   ├── second_opinion_agent.py
│   └── soap_generator.py
├── models/
│   └── schemas.py
└── frontend/                # React app
    └── src/
        ├── components/      # shared Sidebar
        ├── pages/           # Dashboard, Briefing, SOAP, Agents
        ├── api/             # Axios client + JWT interceptors
        └── store/           # Zustand auth store
```

---

## Getting started

**Requirements:** Python 3.11+, Node.js and npm, Git, and a free
[Groq API key](https://console.groq.com).

### 1. Backend

```bash
git clone https://github.com/shrey9741/medicopilot.git
cd medicopilot

python -m venv venv
# Windows: venv\Scripts\activate     macOS/Linux: source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env        # then edit .env
uvicorn main:app --reload --port 8000     # http://127.0.0.1:8000  (docs at /docs)
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

### 3. Quick check (optional)

```bash
python test_local.py
```

### Configuration (`.env`)

| Variable | Example | Meaning |
|---|---|---|
| `GROQ_API_KEY` | `gsk_...` | Required for the LLM-backed agents. Never commit this file. |
| `JWT_SECRET_KEY` | 32+ char random string | Token signing key. Use a unique value outside local development. |
| `ENV` | `dev` or `production` | Environment name |
| `FHIR_USE_MOCK` | `false` | `true` forces mock patients, `false` uses the HAPI sandbox for the patient list |
| `FRONTEND_URL` | `http://localhost:5173` | Allowed frontend origin for CORS |

The frontend reads `VITE_API_URL` if the API is not on `http://127.0.0.1:8000`.

### Deployment

| Target | Settings |
|---|---|
| **Backend on Render** | Set `GROQ_API_KEY`, `JWT_SECRET_KEY`, `ENV=production`, `FHIR_USE_MOCK=false`, `FRONTEND_URL=<your Netlify URL>` |
| **Frontend on Netlify** | Base directory `frontend`, build command `npm run build`, publish directory `frontend/dist`, `VITE_API_URL=<your Render URL>` |

---

## API reference

Interactive docs are served at `/docs` while the backend runs.

| Endpoint | Auth | Purpose |
|---|---|---|
| `POST /auth/login` | no | Exchange demo credentials for a JWT (8-hour lifetime) |
| `GET /auth/me` | yes | Return the authenticated doctor |
| `POST /auth/logout` | yes | End the session |
| `GET /patients` | yes | Patient list from the HAPI sandbox, or the mock fallback |
| `POST /invoke` | yes | Run the briefing pipeline: `{ "patient_id": "P001", "sharp_token": null }` |
| `GET /health` | no | Status, version, `rag_loaded` and model name |

**Live demo** (availability may change; mock and sandbox data only):

- Frontend: <https://medicopilotproj.netlify.app>
- Backend: <https://medicopilot.onrender.com> ([docs](https://medicopilot.onrender.com/docs), [health](https://medicopilot.onrender.com/health))
- Demo login: `dr.thorne` / `demo123` (demo account with no real data)

### Demo patients (13 mock profiles)

| ID | Patient | Conditions |
|----|------|-----------|
| P001 | John Doe, 62M | Type 2 Diabetes, Hypertension, CKD Stage 2 |
| P002 | Sarah Chen, 45F | Atrial Fibrillation, Hypothyroidism |
| P003 | Marcus Johnson, 71M | COPD, Heart Failure (EF 35%) |
| P004 | Patricia Williams, 54F | Stage III Breast Cancer (HER2+) |
| P005 | Robert Nguyen, 67M | Stage IV Lung Cancer, COPD |
| P006 | Aiden Patel, 8M | Type 1 Diabetes, Asthma, ADHD |
| P007 | Lily Thompson, 5F | ALL Leukemia, Immunosuppression |
| P008 | Diana Foster, 34F | Bipolar I, Generalized Anxiety |
| P009 | Carlos Rivera, 28M | Schizophrenia, Substance Use |
| P010 | Eleanor Voss, 41F | SLE, Lupus Nephritis |
| P011 | Samuel Okafor, 19M | Cystic Fibrosis, CF-related Diabetes |
| P012 | Ingrid Larsson, 37F | Multiple Sclerosis (RRMS) |
| P013 | Theo Blackwood, 52M | ALS, Respiratory Insufficiency |

---

## Frontend

A four-page React console (Vite, Tailwind, Axios with JWT interceptors, Zustand auth store):

| Route | Page |
|---|---|
| `/dashboard` | Patient list from the HAPI FHIR sandbox |
| `/patient/:id` | Clinical briefing with the AI agent log and voice playback |
| `/soap` | Interactive SOAP note editor |
| `/agents` | Agent orchestration trace visualizer |

Voice playback uses the browser's text-to-speech, so the voice depends on the viewer's browser.

---

## Evaluation

The repository includes `test_local.py`, and the project has used **27 internally defined
checks** on diagnosis accuracy and drug-interaction flagging.

These are **project-level checks, not a clinically validated benchmark**. A passing check does
not show that a diagnosis or a medication recommendation is medically correct. No accuracy
figure is claimed here.

Not measured yet:

- Retrieval and answer quality (RAGAS faithfulness, relevancy and context precision are planned for v3)
- End-to-end latency. The original goal was a briefing in a few seconds, but there is no `/metrics` endpoint or recorded run to back a number.
- Behavior on real FHIR bundles, because the agents do not consume them yet

---

## Known gaps

- **Briefings do not use live FHIR data.** The patient list can come from the HAPI sandbox, but
  `/invoke` runs on mock patient profiles. The agent input schemas need to accept FHIR Bundles first.
- **Sandbox data is not real patient data.** HAPI's public server holds test records.
- **No clinical validation.** The guideline index, rules, prompts and the 27 checks are written by the author.
- **The second-opinion agent is not independent verification.** It is another call to the same
  model and can repeat the same mistakes.
- **A small model.** Llama 3.1 8B Instant is fast but can produce incomplete or incorrect clinical text.
- **Limited rules.** Anomaly checks cover selected vital signs, and risk scoring covers the implemented logic only.
- **Demo-grade accounts.** Authentication uses a doctor registry for demo logins. There is no
  multi-tenancy, MFA or persistent rate limiting.
- **Free-tier hosting.** The Render backend may be slow to wake after idle time.

---

## Roadmap

- [x] **v1.0.0** Hackathon MVP: Streamlit UI, nine agents, mock FHIR, FAISS guideline RAG, Groq
- [x] **v2.0.0** React console, JWT authentication, HAPI FHIR sandbox client, structlog tracing, locked CORS, browser voice briefings
- [x] Deployment on Render (backend) and Netlify (frontend)
- [ ] **v3.0.0** Full FHIR briefings: patient list and briefing both use FHIR bundles end to end
- [ ] **v3.0.0** RAGAS evaluation and a live `/metrics` endpoint (faithfulness, context precision, latency)
- [ ] **v3.0.0** ElevenLabs voice briefings, falling back to browser TTS when no API key is set
- [ ] Documented test cases and results for the internal checks
- [ ] More failure-mode and API integration tests

v3.0.0 items are planned, not implemented.

---

## Limits and honesty notes

- This is an **educational prototype**, not a medical device and not a substitute for clinical judgment.
- All output comes from software and LLMs and must be reviewed by a qualified professional.
  Having a dedicated agent for a task does not make its output clinically valid.
- The demo uses mock and public-sandbox records. **Do not enter real patient information.**
- The 13 demo patients and the guideline index were written for the project, so results on them
  say little about real-world performance.
- Security controls (a strong JWT secret, restricted CORS, no sensitive data in logs) depend on
  correct deployment settings. Verify them in your own environment before relying on them.
- Treat every generated section as untrusted until it has been reviewed.

---

## Author

**Shrey Kumar** · [@shrey9741](https://github.com/shrey9741)

Built for the Prompt Opinion Healthcare AI Hackathon.

## License

MIT License. See [LICENSE](LICENSE) for details.
