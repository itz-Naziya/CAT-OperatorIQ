# CAT OperatorIQ
## AI-Powered In-Cab HMI for Heavy Equipment Operations

[![Project](https://img.shields.io/badge/Project-Hackathon%20MVP-orange)]()
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB)]()
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688)]()
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1)]()
[![ML](https://img.shields.io/badge/ML-Scikit--learn-F7931E)]()

**CAT OperatorIQ** is a heavy-equipment operator assistance platform designed to bring machine telemetry, task execution, fuel efficiency, safety monitoring, and AI-assisted operational insights into one unified experience.

The project is evolving from a conventional web dashboard into an **in-cab Human-Machine Interface (HMI)** for equipment such as excavators, wheel loaders, dozers, and articulated haulers.

> **Project status:** The five-domain HMI described here is the target architecture for the frontend implementation phase. The existing application contains the dashboard, backend APIs, data models, analytics services, and assistant capabilities described below. Features identified as planned or requiring integration should not be interpreted as production-certified functionality.

---

## Table of Contents

- [Overview](#overview)
- [Project Goals](#project-goals)
- [Five HMI Domains](#five-hmi-domains)
- [System Architecture](#system-architecture)
- [Operational Data Flow](#operational-data-flow)
- [Application Navigation and Route Mapping](#application-navigation-and-route-mapping)
- [Backend API Overview](#backend-api-overview)
- [Machine Learning and Intelligence](#machine-learning-and-intelligence)
- [AI Assistant](#ai-assistant)
- [Shared Operational Context](#shared-operational-context)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Data and Database](#data-and-database)
- [HMI Design Principles](#hmi-design-principles)
- [Known Limitations and Implementation Risks](#known-limitations-and-implementation-risks)
- [Roadmap](#roadmap)
- [Team and Contributions](#team-and-contributions)

---

## Overview

Heavy-equipment operators need to monitor machine condition, understand the current work order, respond to nearby hazards, and make operational decisions while maintaining attention on the job site.

CAT OperatorIQ brings these operational signals together. Instead of treating machine health, task management, safety, and assistance as separate applications, it organizes them as five connected views over a shared operational state.

The proposed in-cab interface prioritizes:

- **Glanceability:** Key machine, task, and safety information should be understandable during brief screen glances.
- **Glove-friendly interaction:** Large touch targets and clear spacing support use with work gloves.
- **High contrast:** Status, warnings, and critical values remain visually distinguishable.
- **Unified context:** All five domains use a shared view of the selected operator, machine, task, telemetry, and alerts.
- **Contextual assistance:** Operators can ask for explanations and recommendations without losing their current operational view.

## Project Goals

1. Consolidate operator, machine, task, and safety information.
2. Estimate task duration and identify schedule variance.
3. Detect unusual machine telemetry and fuel-consumption patterns.
4. Assess operational safety risk from available indicators.
5. Provide an AI assistant grounded in current operational context.
6. Reorganize the existing dashboard into an in-cab five-domain HMI.
7. Preserve existing application capabilities while improving usability for touch-based environments.

---

## Five HMI Domains

The target HMI is organized into five primary domains. They are not independent applications; each is a specialized view of the same operational context.

### 1. DRIVE — Primary operating view

The operator's at-a-glance cockpit.

- Machine identity and operating state
- Speed, engine RPM, engine load, fuel, and other available telemetry
- Current task and completion progress
- Predicted task duration and schedule variance
- Compact safety state and active warning indicators
- Contextual insight prompts

Fleet-wide supervisor metrics are better suited to a supervisor or shift-review view than the operator's primary cockpit.

### 2. WORK — Job execution

The task and dispatch workspace.

- Active task and task specifications
- Daily task queue and schedule
- Task status and completion progress
- Target quantity and site zone, where available
- Predicted versus scheduled duration
- ETA variance and task-efficiency information
- Task detail and assistance actions

### 3. MACHINE — Telematics and equipment health

The equipment monitoring workspace.

- Engine RPM
- Engine load
- Hydraulic pressure
- Coolant temperature
- Fuel rate and fuel usage
- Machine speed
- Historical telemetry trends
- Machine anomaly indicators
- Fuel deviation from the historical baseline

### 4. SAFETY — Hazard monitoring and events

The safety-focused workspace.

- Proximity radar visualization
- Nearby worker, vehicle, or obstacle indicators when available
- Safety status and risk classification
- Active alerts and warning severity
- Safety event history
- Incident reporting interface

**Safety note:** The described risk score and radar are decision-support features. They must not be treated as certified collision avoidance, machine interlocks, or a replacement for site safety procedures.

### 5. ASSIST — AI assistance, training, and shift review

The operator support workspace.

- Conversational AI assistant
- Operational insights feed
- Recommended actions and explanations
- Training modules and progress
- Shift debrief and performance summaries
- Productivity and fuel-efficiency observations

A persistent assistant and alert dock is planned to make selected support actions available from other domains.

---

## System Architecture

The following diagram shows the intended high-level architecture. It distinguishes the backend and data services from the five HMI views.

```mermaid
flowchart TB
    subgraph UI["In-Cab HMI — React + TypeScript"]
        SHELL["InCabShell"]
        TOP["HMI Top Status Bar"]
        DOCK["Persistent HMI Dock"]
        DRIVE["DRIVE — Operating Cockpit"]
        WORK["WORK — Task Execution"]
        MACHINE["MACHINE — Equipment Health"]
        SAFETY["SAFETY — Hazard Monitoring"]
        ASSIST["ASSIST — AI, Training & Debrief"]

        SHELL --> TOP
        SHELL --> DRIVE
        SHELL --> WORK
        SHELL --> MACHINE
        SHELL --> SAFETY
        SHELL --> ASSIST
        SHELL --> DOCK
    end

    subgraph STATE["Shared Frontend Operational Context"]
        STORE["Unified OperatorIQ Store"]
        POLLER["Telemetry & Intelligence Poller"]
        STORE <--> POLLER
    end

    subgraph BACKEND["Backend Services — FastAPI"]
        API["REST API Routes"]
        INTEL["Operational Intelligence Services"]
        CHAT["AI Assistant Service"]
    end

    subgraph DATA["Data Layer"]
        DB[("PostgreSQL")]
        SEED["CSV Data / Seeding Pipeline"]
    end

    subgraph ML["Analytics and ML"]
        ETA["Task ETA Prediction"]
        ANOM["Machine Anomaly Detection"]
        FUEL["Fuel Baseline Analysis"]
        RISK["Behavioral Safety Risk"]
    end

    LLM["Groq-Compatible Chat Completion API"]

    TOP --> STORE
    DOCK --> STORE
    DRIVE <--> STORE
    WORK <--> STORE
    MACHINE <--> STORE
    SAFETY <--> STORE
    ASSIST <--> STORE

    POLLER --> API
    API <--> DB
    SEED --> DB
    API --> INTEL
    INTEL --> ETA
    INTEL --> ANOM
    INTEL --> FUEL
    INTEL --> RISK
    CHAT --> INTEL
    CHAT --> LLM
    STORE <--> API
    ASSIST <--> CHAT
```

### Architecture layers

| Layer | Responsibility |
|---|---|
| HMI presentation | Five operator-facing domains, shared topbar, and persistent dock |
| Shared frontend context | Keeps selected operator, machine, task, telemetry, alerts, and intelligence synchronized |
| FastAPI backend | Exposes application, telemetry, task, safety, and intelligence endpoints |
| Intelligence services | Calculates task ETA, machine anomalies, fuel deviations, and safety risk |
| AI assistant | Uses operational context to formulate conversational responses |
| PostgreSQL | Stores operator, machine, task, telemetry, fuel, safety, training, and alert records |
| Data seeding | Loads development/demo records from CSV files |

---

## Operational Data Flow

```mermaid
flowchart TD
    A["CSV / Operational Data"] --> B["Database Seeding"]
    B --> C[("PostgreSQL Database")]

    C --> D["FastAPI Data Routes"]
    D --> E["Frontend Data Poller"]
    E --> F["Unified Operational Context"]

    F --> G["DRIVE"]
    F --> H["WORK"]
    F --> I["MACHINE"]
    F --> J["SAFETY"]
    F --> K["ASSIST"]

    D --> L["Intelligence Routes"]
    L --> M["Task ETA Model"]
    L --> N["Machine Anomaly Detector"]
    L --> O["Fuel Baseline Analysis"]
    L --> P["Safety Risk Engine"]

    M --> Q["Unified Intelligence Payload"]
    N --> Q
    O --> Q
    P --> Q

    Q --> F
    Q --> R["AI Assistant Context"]
    R --> S["LLM Chat Completion"]
    S --> K
```

### Example operational flow

1. Machine and operator records are stored in PostgreSQL.
2. The frontend requests the relevant operator, machine, task, telemetry, and alert data from FastAPI.
3. The intelligence endpoints calculate the available predictive and analytical outputs.
4. The frontend updates its shared operational context.
5. Each HMI domain presents the subset of information relevant to that view.
6. When the operator asks a question, the assistant obtains the operator's intelligence context and sends it with the prompt to the configured language-model service.
7. The assistant response is displayed in ASSIST or through the planned global assistant interface.

---

## Application Navigation and Route Mapping

The existing eight page routes are reorganized into five HMI domains. This is a navigation and presentation change; it does not imply that all routes have already been replaced in the running application.

| Existing route | Existing page | Target HMI domain |
|---|---|---|
| `/` | `CommandCenter.tsx` | DRIVE, with fleet metrics moved to supervisor/shift views |
| `/operator` | `OperatorView.tsx` | DRIVE |
| `/tasks` | `Tasks.tsx` | WORK |
| `/machine` | `Machine.tsx` | MACHINE |
| `/safety` | `Safety.tsx` | SAFETY |
| `/insights` | `AIInsights.tsx` | ASSIST — Insights |
| `/training` | `Training.tsx` | ASSIST — Training |
| `/shift-report` | `ShiftReport.tsx` | ASSIST — Shift Debrief |

### Shared HMI components

| Existing component | Target component/pattern |
|---|---|
| `AppLayout` | `InCabShell` |
| `Sidebar` | `HmiPrimaryDock` |
| `Topbar` | `HmiTopStatusBar` |
| `Card`, `CardHeader`, `Section` | `HmiPanel`, `HmiInstrumentBezel` |
| `Modal` | `HmiModalDialog` |
| Status badges | `HmiStatusIndicator`, `HmiTelltale` |
| `MachineCard` | `MachineIdentityBezel` |
| `CurrentTaskCard` | `ActiveTaskGauge` |
| `MetricCard` | `HmiMetricReadout` |
| `SafetyStatusCard` | `SafetyQuickCheck` |
| `AIInsightCard` | `ContextualInsightPill` |
| `TaskTimeline` | `WorkShiftTimeline` |
| `AIAssistant` | `InCabVoiceCoPilot` |
| `TaskDetailPanel` | `TaskExecutionInspector` |
| `ProximityMap` | `HazardRadarWidget` |
| `IncidentModal` | `QuickIncidentLogger` |
| `InsightCard` | `OperationalInsightCard` |
| Training cards and preview | `TrainingCourseCard`, `TrainingLessonViewer` |
| Shift report KPI and charts | `ShiftPerformanceKpi`, `HmiChartInspector` |
| Telemetry cards | `TelemetryInstrumentBezel` |

---

## Backend API Overview

The following endpoints are described by the current application architecture. The `/api` prefix is shown where it is configured by the application.

### Dashboard and operator

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/dashboard/summary` | Fleet, task, and alert summary |
| GET | `/api/operator/{id}/dashboard` | Operator dashboard context |
| GET | `/api/operators` | List operators |
| GET | `/api/operators/{id}` | Retrieve an operator |

### Machines and tasks

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/machines` | List machines |
| GET | `/api/machines/{id}` | Retrieve machine details |
| GET | `/api/tasks` | List and filter tasks |
| GET | `/api/tasks/{id}` | Retrieve task details |
| GET | `/api/daily-tasks` | Retrieve daily task dispatches |

### Telemetry, safety, and alerts

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/telemetry/{id}` | Retrieve machine telemetry history |
| GET | `/api/fuel/{id}` | Retrieve fuel usage records |
| GET | `/api/safety/events` | Retrieve safety events |
| GET | `/api/alerts` | Retrieve alerts |

### Training

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/training/modules` | List training modules |
| GET | `/api/training/progress/{id}` | Retrieve operator training progress |

### Intelligence and assistant

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/intelligence/task-eta` | Predict task duration and schedule variance |
| GET | `/api/intelligence/fuel/{id}` | Analyze fuel deviation |
| GET | `/api/intelligence/safety/{id}` | Calculate behavioral safety risk |
| GET | `/api/intelligence/operator/{id}` | Retrieve unified operator intelligence |
| POST | `/api/assistant/chat` | Submit a context-grounded assistant prompt |

### System

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check backend/database health |
| GET | `/` | Backend welcome/metadata response |

> Confirm the actual router prefixes in the backend entry point before relying on these full paths. The route modules may define paths without the `/api` prefix and have it applied when routers are registered.

---

## Machine Learning and Intelligence

CAT OperatorIQ combines predictive modelling and rule-based analytics to derive operational signals from available records.

| Capability | Method/algorithm | Inputs described in the architecture | HMI presentation |
|---|---|---|---|
| Task ETA and delay variance | `RandomForestRegressor` (50 trees) | Task type, machine, operator skill, target quantity | WORK task gauge and DRIVE delay indicator |
| Machine anomaly detection | `IsolationForest` (contamination 0.05) with rule-signature logic | RPM, engine load, speed, fuel rate | MACHINE anomaly status and DRIVE telltale |
| Fuel anomaly and idle waste | Historical median baseline comparison | Fuel usage and expected fuel rate records | MACHINE fuel diagnostics and DRIVE fuel indicator |
| Behavioral safety risk | Weighted rule engine | Proximity, seatbelt, hard braking, acceleration indicators | SAFETY risk status and DRIVE safety indicator |

### 1. Task ETA prediction

The task ETA service estimates task duration and compares the predicted duration with the scheduled estimate.

Example output fields described by the API:

- `task_id`
- `estimated_duration_min`
- `predicted_duration_min`
- `delay_minutes`
- `status`

The result can be used to communicate schedule variance in the WORK task view and as a compact indicator on DRIVE.

### 2. Machine anomaly detection

The machine anomaly service uses an Isolation Forest approach to identify unusual combinations of telemetry values. Rule signatures can provide a more understandable description of a detected condition, such as unusually high engine load.

An anomaly score should be interpreted in the context of the detector's output convention and calibration; it is not automatically a probability of machine failure.

### 3. Fuel anomaly and idle waste

Fuel analysis compares observed fuel consumption against a historical baseline. The resulting deviation can highlight unusual fuel use and support investigation of idle fuel waste.

### 4. Behavioral safety risk

The safety engine combines available operator and event indicators into a weighted risk score and risk category. The output can include contributing factors and a recommendation.

The score is a decision-support signal, not a certified safety determination.

---

## AI Assistant

The assistant is designed to answer operator questions using current operational context.

### Intended request flow

1. The operator submits a text prompt or uses the browser's supported speech input.
2. The frontend sends the prompt and operator identifier to `/api/assistant/chat`.
3. The backend verifies the operator and obtains unified operator intelligence.
4. The backend constructs a context-aware prompt.
5. The configured Groq-compatible chat completion API generates a response.
6. The backend returns the response and source labels to the frontend.

### Assistant capabilities

- Explain task delays and ETA variance.
- Summarize machine and fuel anomalies.
- Explain safety-risk factors.
- Surface operational insights.
- Support training and shift-review questions.

### Voice interaction

The frontend architecture includes browser speech recognition and speech synthesis where supported. The in-cab target design places a voice actuation control in the persistent dock.

Speech recognition depends on browser support, microphone permissions, and the runtime environment. Touch-based prompts and text entry should remain available as fallbacks.

### Contextual quick actions

| Domain | Example trigger | Suggested assistant action |
|---|---|---|
| DRIVE | Task is behind schedule | Ask why the task is delayed |
| DRIVE | Safety status changes to caution | Explain the risk factors |
| WORK | Task efficiency falls below a defined threshold | Suggest cycle-time improvements |
| MACHINE | Telemetry anomaly is detected | Explain the anomaly signature |
| MACHINE | Fuel use is above baseline | Suggest idle-reduction practices |
| SAFETY | Proximity event is recorded | Review the relevant safety procedure |

These are proposed interaction patterns. They require the corresponding event detection, UI action, and assistant-context wiring to be implemented and tested.

---

## Shared Operational Context

The five HMI domains are intended to consume one shared frontend state rather than maintaining independent copies of operational data.

### Core state slices

| State slice | Example data |
|---|---|
| Operator identity | Operator ID, name, skill level, shift hours, safety score |
| Machine telematics | Machine ID/model, operating state, RPM, load, pressure, temperature, fuel, speed |
| Task and operation | Active task, task queue, completion status, efficiency, ETA variance |
| Safety and hazard | Risk category, radar targets, active alerts, event history |
| AI intelligence | Insights, anomaly signatures, fuel deviation, safety recommendations |
| Conversational assistant | Chat history, listening state, speech playback state, quick actions |

### Synchronization principles

- Fetch shared operational data through a centralized data layer.
- Keep selected operator and machine identity consistent across domains.
- Reuse the latest telemetry and intelligence results where appropriate.
- Track loading, stale-data, and error states explicitly.
- Avoid presenting old telemetry as live data.
- Make the refresh interval and data timestamp visible to the operator.

---

## Technology Stack

The repository architecture describes the following technologies:

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, React Router |
| Build tooling | Vite |
| Styling | Tailwind CSS |
| Charts and visualization | Recharts |
| Icons | Lucide |
| Backend | Python, FastAPI |
| ORM and database access | SQLAlchemy |
| Database | PostgreSQL |
| Data preparation | Python, Pandas |
| Machine learning | Scikit-learn |
| Assistant integration | Groq-compatible chat completion API |
| Voice interface | Browser Web Speech APIs |

Exact dependency versions should be taken from the committed frontend and backend dependency files.

---

## Repository Structure

The following is a logical overview. File names may vary slightly in the checked-out repository.

```text
CAT_OperatorIQ/
├── src/
│   ├── api/
│   │   └── client.ts
│   ├── components/
│   │   ├── assistant/
│   │   ├── common/
│   │   ├── dashboard/
│   │   └── layout/
│   ├── pages/
│   │   ├── CommandCenter.tsx
│   │   ├── OperatorView.tsx
│   │   ├── Tasks.tsx
│   │   ├── Machine.tsx
│   │   ├── Safety.tsx
│   │   ├── AIInsights.tsx
│   │   ├── Training.tsx
│   │   └── ShiftReport.tsx
│   └── ...
├── backend/
│   └── app/
│       ├── routes/
│       ├── models/
│       ├── services/
│       ├── db/
│       └── ...
├── data/
│   └── ... CSV development datasets
├── package.json
└── README.md
```

---

## Getting Started

These instructions describe a typical local development setup. Use the actual scripts and module paths in the repository if they differ.

### Prerequisites

- Node.js and npm
- Python 3.11 or a compatible project-supported version
- PostgreSQL
- A configured language-model API key if using the AI assistant

### 1. Clone the repository

```bash
git clone https://github.com/FarhanaazRS/CAT_OperatorIQ.git
cd CAT_OperatorIQ
```

### 2. Install frontend dependencies

```bash
npm install
```

Start the frontend using the script defined in `package.json`. For a standard Vite setup:

```bash
npm run dev
```

### 3. Set up the backend environment

From the repository root:

```bash
python -m venv .venv
```

Activate the environment.

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install backend dependencies using the dependency file committed by the project. For example, if the backend contains `requirements.txt`:

```bash
pip install -r backend/requirements.txt
```

If the requirements file is in another location, use that path instead.

### 4. Configure PostgreSQL

Create a local PostgreSQL database for the application, then configure the connection string in the backend environment file.

Example format:

```env
DATABASE_URL=postgresql+psycopg://USERNAME:PASSWORD@localhost:5432/operatoriq
```

Do not commit real database passwords or API keys.

### 5. Configure the assistant API key

Set the environment variable expected by the backend settings module. The assistant implementation must use a key compatible with the configured provider and endpoint.

Example:

```env
GROQ_API_KEY=your_api_key_here
```

Check the backend settings implementation for the exact variable name. Do not place secrets in frontend environment variables or commit them to Git.

### 6. Initialize and seed the database

Use the database initialization and CSV seeding scripts provided in the backend repository. Check their filenames and expected working directory before running them.

**Important:** The development table-creation script described in the project code calls `drop_all()` before `create_all()`. This deletes existing tables and data. Do not run that script against a database containing data you need to preserve. Prefer migrations for repeatable schema changes.

### 7. Start the backend

Run the FastAPI application using the actual import path from the backend entry point. A common pattern is:

```bash
uvicorn app.main:app --reload
```

Run this from the directory where the `app` package is importable. If the entry point or package path differs, adjust the command accordingly.

### 8. Verify the services

- Open the frontend URL printed by the Vite development server.
- Check the backend health endpoint at `/health`.
- Verify that the backend can connect to PostgreSQL.
- Verify that the dashboard can retrieve operator, machine, and task records.
- Test the intelligence endpoints before testing the assistant.
- Confirm that the assistant API key and model configuration are valid.

---

## Configuration

Example environment configuration:

```env
# Database
DATABASE_URL=postgresql+psycopg://USERNAME:PASSWORD@localhost:5432/operatoriq

# Assistant provider
GROQ_API_KEY=replace_with_your_secret_key
```

The exact environment variable names must match the backend settings module. Keep `.env` files out of version control.

Recommended `.gitignore` entries:

```gitignore
.env
.env.*
!.env.example
.venv/
venv/
__pycache__/
*.py[cod]
node_modules/
dist/
```

---

## Data and Database

The backend data model and seed pipeline cover operational entities including:

- Sites
- Operators
- Machines
- Tasks and task history
- Daily tasks
- Telemetry
- Fuel usage
- Safety events
- Incidents
- Operator behavior
- Training modules and progress
- Alerts
- Environmental records

The described CSV seeding process cleans missing values and data types, inserts records in batches, and handles selected orphan task references.

The repository's seeded data should be treated as development/demo data unless the project explicitly documents a validated real-world data source. Do not describe synthetic or demonstration records as live Caterpillar fleet telemetry.

---

## HMI Design Principles

The target in-cab design follows these usability principles:

### Glanceability
- Put the most operationally important information first.
- Use concise labels and large numeric values.
- Avoid dense tables on the primary DRIVE screen.
- Make warnings recognizable without requiring long text reading.

### Touch and glove compatibility
- Target touch areas of approximately 48–64 CSS pixels or larger.
- Provide adequate spacing between controls.
- Avoid small close buttons and tightly packed action links.
- Make high-consequence actions deliberate and difficult to trigger accidentally.

### Visual hierarchy
- Use a high-contrast palette.
- Use consistent status semantics for normal, caution, and critical conditions.
- Do not communicate status by color alone; pair color with labels and/or icons.
- Keep units visible beside numeric measurements.

### Safe interaction
- Keep nonessential interactions out of the primary operating view.
- Avoid distracting animations and unnecessary notifications.
- Provide clear feedback for actions and errors.
- Do not allow an AI recommendation to silently execute a machine-control action.
- Validate the HMI with representative operators, gloves, vibration conditions, lighting, and display hardware before operational use.

---

## Known Limitations and Implementation Risks

The architecture specification identifies the following items for implementation and verification.

| Area | Current concern | Follow-up |
|---|---|---|
| Assistant model configuration | The configured model identifier produced HTTP 500 errors in the described environment | Verify the provider's currently supported model identifier and endpoint |
| Telemetry rendering | Frequent updates may cause chart and component rendering overhead | Use bounded buffers, memoized components, and controlled update rates |
| Browser speech support | Speech recognition depends on browser engine and microphone permissions | Provide touch and text alternatives |
| Information density | Desktop dashboard layouts are not optimized for in-cab glanceability | Implement the five-domain HMI layout and test readability |
| Incident reporting | The described incident form currently uses local React state without a dedicated backend submission endpoint | Add a persistent incident API and database workflow |
| Training enrollment | The described Start Training action does not yet persist enrollment/progress | Implement backend-backed training state |
| Data freshness | Polling and timestamps must be managed consistently across domains | Display last-update time and stale-data state |
| Production safety | The project is an application prototype, not a certified machine safety system | Complete hazard analysis, verification, and relevant certification before operational deployment |

### Important distinction

A feature appearing in the architecture, route map, or UI design does not prove it is fully implemented. The target HMI includes planned components and interactions that must be built, integrated, tested, and validated.

---

## Roadmap

### Phase 1 — Frontend architecture preparation
- [x] Define the five-domain HMI concept.
- [x] Map existing routes to DRIVE, WORK, MACHINE, SAFETY, and ASSIST.
- [x] Map existing components to target HMI patterns.
- [x] Map backend endpoints and intelligence services to HMI domains.
- [ ] Finalize responsive in-cab shell and navigation implementation.

### Phase 2 — HMI foundation
- [ ] Build `InCabShell`.
- [ ] Implement the persistent top status bar.
- [ ] Implement the five-domain primary dock.
- [ ] Create shared high-contrast HMI primitives.
- [ ] Add consistent loading, error, and stale-data states.

### Phase 3 — Domain implementation
- [ ] Build DRIVE cockpit.
- [ ] Build WORK task execution view.
- [ ] Build MACHINE telemetry and diagnostics view.
- [ ] Build SAFETY hazard and event view.
- [ ] Build ASSIST insights, training, and shift-review views.

### Phase 4 — Shared context and assistant integration
- [ ] Implement the unified operational context provider.
- [ ] Centralize polling and data freshness handling.
- [ ] Connect contextual quick actions to assistant prompts.
- [ ] Add robust voice and text fallback behavior.
- [ ] Verify assistant model and provider configuration.

### Phase 5 — Validation
- [ ] Add frontend and backend automated tests.
- [ ] Test API error and empty-data scenarios.
- [ ] Test performance with representative telemetry update rates.
- [ ] Validate touch targets and readability on target display hardware.
- [ ] Conduct operator usability and safety reviews.

---

## Team and Contributions

CAT OperatorIQ is a team project. The repository and application should be credited to the project team.

When describing individual contributions in a resume, portfolio, or interview, identify the modules and implementation work personally completed. Do not claim sole authorship of the complete platform unless that is accurate.

**Repository:** https://github.com/FarhanaazRS/CAT_OperatorIQ

---

## Disclaimer

CAT OperatorIQ is a software prototype and decision-support concept. It is not a certified vehicle control system, collision-avoidance system, emergency protection system, or substitute for manufacturer instructions, trained operator judgment, or site safety procedures. Any real-world deployment would require extensive engineering validation, cybersecurity review, human-factors evaluation, and applicable regulatory and safety certification.
