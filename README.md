# ECHOSENSE

**AI-Powered Customer Intelligence and Complaint Management Platform**  
*Beyond Conversations. Understanding Customers.*

**ECHOSENSE** is a multi-tenant SaaS prototype built with **FastAPI**, **React 18**, **TypeScript**, **Tailwind CSS v4**, **SQLite (WAL mode, PostgreSQL-ready schema)**, and a zero-dependency **Shadow DOM embed widget** (`backend/widget.js`).

Businesses connect ECHOSENSE to any existing website with a single `<script>` tag. Incoming visitor messages are analyzed in real time by a multi-stage NLP, sentiment, frustration, and configurable business-rule urgency pipeline (`backend/nlp_engine.py`), persisted per tenant, streamed live via **Server-Sent Events (SSE)**, and reviewed or resolved by human support staff inside a structured workspace.

---

## Table of Contents

- [Features & End-to-End Workflow](#features--end-to-end-workflow)
- [How to Use ECHOSENSE](#how-to-use-echosense)
- [Architecture & NLP Pipeline](#architecture--nlp-pipeline)
- [Seeded Demo Workspaces](#seeded-demo-workspaces)
- [API Reference](#api-reference)
- [Tech Stack & Dependencies](#tech-stack--dependencies)
- [Project Structure](#project-structure)
- [Getting Started (Local Development)](#getting-started-local-development)
- [Environment Variables](#environment-variables)
- [Developer Guide: Extending ECHOSENSE](#developer-guide-extending-echosense)
- [Scope Note & Team](#scope-note--team)

---

## Features & End-to-End Workflow

ECHOSENSE implements a complete **7-step workflow** across public demonstration views and a **6-tab business dashboard**.

### 7-Step End-to-End Workflow
1. **Business Registration & Setup** (`/auth?mode=register`): Register an isolated business workspace with PBKDF2-HMAC-SHA256 hashed credentials, an HS256 JWT session, a unique `es_live_...` embed API key, and 6 default urgency rules—or switch across 3 seeded demo companies in one click.
2. **Website Integration** (`/dashboard/embed`): Customize chatbot display name, subtitle, greeting, input placeholder, accent color, corner position (`bottom-right` / `bottom-left`), and follow-up behavior; copy the generated `<script>` snippet; rotate API keys; or test on a standalone plain HTML page (`/api/sample-site/:slug`).
3. **Customer Starts a Chat** (`/demo`, `/storefront`, `/api/sample-site/:slug`): Visitors chat in natural language. The multi-turn bot responds empathetically, asks targeted follow-ups for missing order references or emails, creates/updates the ticket, and receives live replies from staff.
4. **AI / NLP Conversation Analysis** (`backend/nlp_engine.py`): Extracts entities (order IDs, emails, monetary amounts, delay durations, repeat contact counts), scores clause-aware negation sentiment and frustration cues, classifies complaint category and intent, and evaluates per-business urgency rules.
5. **Summary & Action Suggestion**: Generates a concise factual summary, a recommended next step, and an editable draft staff reply.
6. **Database & Real-Time Business Dashboard** (`/dashboard`): Stores tickets, transcripts, and AI metadata in SQLite (WAL mode) and pushes live updates over SSE (`/api/stream/{business_id}`).
7. **Human Review & Resolution** (`/dashboard/complaints`): Staff approve AI tags or override **Category**, **Sentiment**, and **Priority** with an audit reason, assign team members, add internal/resolution notes, send live replies back to the customer widget, and close tickets.

### Public & Interactive Views
- **Landing Page (`/`)**: Editorial product overview featuring a live **Message Analyzer** (`POST /api/analyze/preview`) with preset complaints and instant latency readout, 7-step workflow breakdown, and one-click links into any demo workspace.
- **Split-Screen Presentation Mode (`/demo`)**: Customer chat widget simulator on the left, live SSE-synced business inbox and `ComplaintDetail` inspector on the right, a 7-step progress tracker across the top, and an expandable NLP pipeline / raw JSON trace underneath.
- **Sample Storefront (`/storefront`)**: Simulated host e-commerce/SaaS storefront (*Kora Home Goods* product catalog and sample orders, plus *Northline Express* and *Verve Pay* switcher) with a floating chat launcher, embed code modal, and 2.8-second live staff-reply polling.
- **Standalone Plain HTML Embed (`/api/sample-site/{slug}`)**: Server-rendered HTML document containing zero React code—loads `/api/widget.js` directly via `<script src="/api/widget.js" data-business-key="...">` for genuine View-Page-Source verification.
- **Auth & Workspace Registration (`/auth`)**: Business sign-in, new tenant onboarding (`/auth?mode=register`), and one-click demo workspace switcher.
- **Project Synopsis & Reference Map (`/synopsis`)**: 5-layer architecture overview, implemented technology mapping, illustrative example verification, 3-minute presenter checklist, and team credits.

### Business Dashboard (`/dashboard` — 6 Tabs)
1. **Overview (`/dashboard`)**
   - **6 KPI cards**: `Total conversations`, `Active queue`, `Urgent unresolved`, `Negative sentiment`, `Human verified` (with AI agreement %), and `Recurring themes` (with average resolution hours).
   - **14-day trend area chart** (total vs. negative conversations), **Priority breakdown** bars, and **Sentiment share** bar.
   - **Priority attention queue** (top 5 highest-urgency unresolved tickets) and **Detected recurring issues** preview.
2. **Complaints Inbox (`/dashboard/complaints`)**
   - Master-detail queue with full-text search (ticket code, customer name, order ID, summary, keywords), filters (**Status**, **Priority**, **Sentiment**, **Category**, **Review State**), and sorting (`Highest urgency`, `Newest first`, `Most negative`).
   - **3-subtab ticket inspector** (`Conversation & AI Brief`, `Human Review & Override`, `Audit Log`):
     - View original AI suggestions alongside staff-edited values, confidence score, keywords, and expandable NLP trace.
     - Send live replies into the customer's chat widget (with one-click **Insert suggested draft** and optional status update).
     - Override classification with a logged reason, assign staff, record internal/resolution notes, quick-resolve, or confirm deletion.
   - **CSV Export** (`GET /api/conversations/export/csv`).
3. **Recurring & Trends (`/dashboard/analytics`)**
   - **Automatic recurring complaint themes**: Groups complaints by normalized theme, flags clusters with `≥ 2` tickets as `Recurring`, surfaces top keywords, open/urgent counts, linked ticket chips, and concrete action insights.
   - **14-day stacked sentiment bar chart**, **Urgency rule trigger frequency**, **Category breakdown** table, and **Human-in-the-loop override log** with overall AI agreement percentage.
4. **Chatbot & Embed Studio (`/dashboard/embed`)**
   - Copyable `<script>` embed snippet and `es_live_...` Business API key management with two-step **Rotate key** confirmation.
   - Live widget appearance & behavior customizer (bot name, subtitle, greeting, placeholder, 6 preset swatches + custom color picker, `bottom-left` / `bottom-right` position, order ID prompt toggle, adaptive follow-up toggle) paired with an interactive mockup preview.
5. **Urgency Rules (`/dashboard/rules`)**
   - Add, enable/disable, edit thresholds/target priorities, and delete business-specific escalation rules across 5 rule types (`repeat_contact`, `delay_days`, `amount_threshold`, `keyword_match`, `negative_sentiment`).
   - Built-in **Live Rule Simulator** that tests arbitrary messages against the tenant's saved rules in real time.
6. **NLP Sandbox (`/dashboard/nlp-lab`)**
   - Stateless explainability playground (creates no tickets) with 6 one-click sample tests—including negation handling (`"not broken and had no issues"`), Indian Rupee `₹` billing, safety hazards, and API outages—displaying summary, next step, category confidence bars, sentiment polarity gauge, token highlights, extracted entities, matched rules, and raw JSON.

---

## How to Use ECHOSENSE

1. **Explore or register a workspace**: Open `/auth` to click straight into **Kora Home Goods**, **Northline Express**, or **Verve Pay** (or sign in with `demo1234`), or switch to **Register business** (`/auth?mode=register`) to spin up a fresh tenant with its own API key and default urgency rules.
2. **Run the Split-Screen Live Demo**: Open `/demo`, select the **Synopsis example** preset (`"My order was supposed to arrive three days ago. I have contacted support twice and nobody has helped me."`), send it on the left widget, watch the ticket stream live into the right inbox, then send the follow-up turn with order `#KR-5210` and an email address.
3. **Review, reply live, and override AI tags**: In the right pane of `/demo` (or `/dashboard/complaints`), click **Insert suggested draft** to reply live into the customer chat, open **Human Review & Override** to adjust priority/category with an audit reason, and inspect the **Audit Log** sub-tab.
4. **Verify standalone HTML embedding**: Go to **Dashboard → Chatbot & Embed**, customize the accent color or greeting, save, and click **Open plain HTML test site** (`/api/sample-site/{slug}`) to chat through the real `widget.js` Shadow DOM script.
5. **Tune urgency rules & test NLP edge cases**: Use **Dashboard → Urgency Rules** to toggle or create custom keyword/threshold rules and verify them in the simulator, or open **Dashboard → NLP Sandbox** to inspect negation flipping and entity extraction.

---

## Architecture & NLP Pipeline

### Multi-Stage NLP Engine (`backend/nlp_engine.py`)
By default, ECHOSENSE runs deterministically in `<10 ms` per analysis (`echosense-nlp-v2`) with full token-level explainability:

1. **Entity Extraction (`extract_entities`)**:
   - **Order / tracking / invoice refs**: Matches patterns like `#KR-4918`, `NL-77412`, `INV-8842`, `ORD-9921`, or explicit `order #...` references.
   - **Emails**: Deduplicated email address extraction.
   - **Monetary amounts**: Extracts `$`, `₹`, `€`, `£`, `USD`, `INR`, and `Rs.` values (normalizes `INR` at `÷ 80` for cross-currency threshold comparisons while preserving native display strings).
   - **Delay durations**: Parses numeric and word counts across days (`"three days ago"`), weeks, `24+` hours, and `"yesterday"`.
   - **Repeat contact counts**: Detects phrases such as `"contacted support twice"`, `"called 3 times"`, `"second follow-up"`, or `"multiple emails"`.
2. **Clause-Aware Sentiment & Frustration (`analyze_sentiment`)**:
   - Splits text on punctuation and coordinating conjunctions (`but`, `however`, `though`, `although`) so negations never leak across clauses, and resets negation windows across `"and"`.
   - Applies lookback intensifiers (`very`, `extremely`, `repeatedly`, etc.), ALL CAPS emphasis (`1.25×`), phrase-level negative cues (`"nobody has helped"`, `"charged twice"`, `"still waiting"`), and negation flipping (e.g., `"not broken"`, `"no issues"` flip positive).
   - Smoothly normalizes scores to `[-0.98, 0.98]`, classifies `Positive` / `Neutral` / `Negative`, flags `frustration_detected`, and outputs `token_highlights`.
3. **Weighted Category & Intent Classification (`classify_category_and_intent`)**:
   - Masks negated defect/problem phrases before scoring 8 categories (`Delivery delay`, `Customer support`, `Defective / damaged product`, `Billing / refund error`, `Service interruption / bug`, `Account & access`, `Return / exchange request`, `General inquiry / praise`), plus composite labels such as `Delivery delay / customer support`.
   - Classifies `intent` (`positive_feedback`, `general_question`, `request_refund`, `request_replacement`, `request_escalation`, `track_delayed_order`, `report_service_issue`, `recover_account_access`, `report_complaint`).
4. **Configurable Business Urgency Rules (`evaluate_urgency_rules`)**:
   - Evaluates each tenant's enabled rules in `urgency_rules` (`repeat_contact`, `delay_days`, `amount_threshold`, `keyword_match`, `negative_sentiment`) and promotes ticket priority up to `Medium`, `High`, or `Critical` with per-rule explanations.
5. **Summary, Next Step, Draft Reply & Bot Reply**:
   - Generates concise summaries, actionable next steps, and editable draft replies (`generate_summary_and_actions`), plus context-aware multi-turn bot responses (`generate_bot_reply`).
   - **Optional LLM Refinement (`_try_optional_llm`)**: When `OPENAI_API_KEY` is set and `ECHOSENSE_ENABLE_LLM=1`, calls an OpenAI-compatible `/chat/completions` JSON endpoint (`gpt-4o-mini` by default) to refine `summary`, `next_step`, and `draft_reply`.

### Database Schema (`backend/database.py`)
SQLite configured with `PRAGMA foreign_keys = ON` and `PRAGMA journal_mode = WAL`, structured for straightforward migration to PostgreSQL:

| Table | Purpose |
| --- | --- |
| `businesses` | Tenant workspaces, hashed credentials, `api_key`, and widget customization settings |
| `staff_members` | Support agents per business used for ticket assignment |
| `urgency_rules` | Per-business escalation rules (`rule_type`, `threshold_value`, `keywords_json`, `target_priority`, `enabled`) |
| `conversations` | Tickets storing both immutable `ai_*` fields and staff-editable effective fields (`category`, `sentiment`, `priority`, `status`, verification & resolution metadata) |
| `messages` | Ordered chat transcripts (`customer`, `bot`, `staff`) linked to each conversation |
| `audit_logs` | Immutable timeline of `ai_analyzed`, `human_override`, `status_change`, `human_verified`, `staff_reply`, `note_added`, and `resolution_saved` events |

### Authentication & Real-Time Streaming (`backend/auth.py`, `backend/main.py`, `frontend/src/lib/api.ts`)
- **Passwords**: Stdlib `PBKDF2-HMAC-SHA256` (`120,000` iterations + 16-byte hex salt).
- **Sessions**: Stdlib HS256 JWT (`7-day` TTL) accepted via `X-EchoSense-Token`, `Authorization: Bearer`, HttpOnly `echosense_token` cookie, or `?token=` query fallback (for `EventSource` and reverse proxies that strip auth headers).
- **SSE Stream (`/api/stream/{business_id}`)**: Broadcasts `conversation_created`, `conversation_updated`, `conversation_reviewed`, `staff_replied`, and `conversation_deleted` events per business.

### Shadow DOM Embed Widget (`backend/widget.js`)
- Mounts `#echosense-widget-root` with `attachShadow({ mode: 'open' })` and `:host { all: initial; }` so host page CSS cannot break widget styling and widget CSS never leaks into host sites.
- Persists visitor `sessionId` per `businessKey` in `localStorage`, fetches live styling/greeting from `/api/widget/config`, restores transcripts via `/api/widget/session/{session_id}`, and polls every `3s` to display incoming human staff replies.

---

## Seeded Demo Workspaces

On first startup (when `businesses` is empty), `backend/seed.py` seeds 3 multi-industry demo tenants with realistic conversations, transcripts, and audit trails. All seeded accounts share the password **`demo1234`**.

| Business | Slug | Industry | Owner Email | Embed API Key |
| --- | --- | --- | --- | --- |
| **Kora Home Goods** | `kora-home` | E-commerce & Homeware | `demo@korahome.co` | `es_live_korahome9284a7c1e3b0` |
| **Northline Express** | `northline-express` | Logistics & Courier | `ops@northline.io` | `es_live_northline5412f9d2b8a` |
| **Verve Pay** | `verve-pay` | SaaS & FinTech | `support@vervepay.app` | `es_live_vervepay7731c4e0d2f9` |

---

## API Reference

| Group | Method & Path | Description |
| --- | --- | --- |
| **Health & Public** | `GET /api/health` | Service status, business/conversation counts, NLP engine ID |
| | `GET /api/businesses/public` | Lists workspaces with public widget config and ticket counts |
| | `POST /api/analyze/preview` | Stateless NLP analysis (optionally scoped to `business_id` rules) |
| **Auth** | `POST /api/auth/register` | Create business workspace, default rules, and JWT session |
| | `POST /api/auth/login` | Sign in with email and password |
| | `POST /api/auth/demo-login` | One-click switch into a workspace by `slug` |
| | `POST /api/auth/logout` | Clear `echosense_token` cookie |
| | `GET /api/auth/me` | Current authenticated business and staff roster |
| **Widget & Embed** | `GET /api/widget.js` | Serve standalone Shadow DOM embed script |
| | `GET /api/widget/config?key=...` | Fetch widget branding & behavior by `api_key` |
| | `GET /api/widget/session/{session_id}?key=...` | Restore visitor conversation & messages |
| | `POST /api/widget/message` | Submit visitor message, run NLP + rules, save & broadcast |
| | `GET /api/sample-site/{slug}` | Standalone plain HTML host site embedding `widget.js` |
| **Settings & Rules** | `GET /api/business/settings` | Get authenticated workspace settings & staff |
| | `PATCH /api/business/settings` | Update branding, greeting, position, and follow-up flags |
| | `POST /api/business/regenerate-key` | Rotate the business `es_live_...` embed API key |
| | `GET` / `POST /api/rules` | List or create per-business urgency rules |
| | `PATCH` / `DELETE /api/rules/{rule_id}` | Update or delete an urgency rule |
| **Conversations** | `GET /api/conversations` | Filter, search, and sort tenant conversations |
| | `GET /api/conversations/{conv_id}` | Get conversation detail, full transcript, and audit logs |
| | `PATCH /api/conversations/{conv_id}/review` | Human review, category/sentiment/priority override, status, notes |
| | `POST /api/conversations/{conv_id}/reply` | Send live human staff reply to transcript & widget |
| | `DELETE /api/conversations/{conv_id}` | Delete a conversation and broadcast removal |
| | `GET /api/conversations/export/csv` | Export tenant conversations as CSV |
| **Analytics & SSE** | `GET /api/analytics/overview` | KPIs, 14-day trends, breakdowns, recurring clusters, override logs |
| | `GET /api/stream/{business_id}` | Server-Sent Events stream for live dashboard updates |

---

## Tech Stack & Dependencies

### Backend (`backend/requirements.txt`)
- **Python**: `3.11+`
- **FastAPI** (`>=0.115.0`) + **Uvicorn** (`uvicorn[standard]>=0.32.0`)
- **Pydantic** (`>=2.9.0`)
- **python-multipart** (`>=0.0.12`)
- **httpx** (`>=0.27.0`) — used for optional external LLM API calls
- **SQLite** (Python stdlib `sqlite3`, WAL mode) & stdlib `hashlib` / `hmac` auth

### Frontend (`frontend/package.json`)
- **React** `^18.3.1`, **React DOM** `^18.3.1`, **React Router DOM** `^6.28.0`
- **TypeScript** `~5.6.2` (strict mode) & **Vite** `^6.0.5`
- **Tailwind CSS** `^4.0.0` (`@tailwindcss/vite`)
- **Recharts** `^2.15.0` — 14-day area and stacked bar charts
- **Lucide React** `^0.469.0` — UI icons
- **Fontsource fonts**: `@fontsource/plus-jakarta-sans`, `@fontsource/instrument-serif`, `@fontsource/jetbrains-mono`

---

## Project Structure

```text
EchoSense/
├── README.md
├── .gitignore
├── backend/
│   ├── main.py                               # FastAPI app, REST endpoints, SSE stream, SPA static serving
│   ├── nlp_engine.py                         # Entity extraction, negation-aware sentiment, rules, summaries & bot replies
│   ├── database.py                           # SQLite WAL connection & 6-table PostgreSQL-ready schema
│   ├── auth.py                               # PBKDF2-HMAC-SHA256 password hashing & HS256 JWT helpers
│   ├── seed.py                               # Idempotent seeder for 3 demo businesses, staff, tickets & audit logs
│   ├── widget.js                             # Zero-dependency Shadow DOM embeddable chat widget
│   └── requirements.txt                      # Python backend dependencies
└── frontend/
    ├── index.html                            # Document root & SVG brand favicon
    ├── package.json                          # Frontend dependencies and Vite/TS scripts
    ├── tsconfig.json                         # TypeScript strict configuration
    ├── vite.config.ts                        # Vite dev server (/api -> 127.0.0.1:8000 proxy) & chunking
    ├── public/
    │   └── images/                           # Demo storefront & standalone HTML sample assets
    │       ├── kora-bowl.jpg
    │       ├── kora-hero.jpg
    │       ├── kora-mug-set.jpg
    │       └── kora-vase.jpg
    └── src/
        ├── App.tsx                           # Router definitions (/ , /demo, /storefront, /auth, /synopsis, /dashboard/*)
        ├── main.tsx                          # React root mount & font imports
        ├── index.css                         # Tailwind v4 theme tokens & paper/editorial utilities
        ├── types/
        │   └── index.ts                      # Domain interfaces, DEMO_SCENARIOS & TEAM_MEMBERS
        ├── context/
        │   └── AuthContext.tsx               # Tenant session, demo switcher & token lifecycle
        ├── lib/
        │   ├── api.ts                        # Typed fetch wrapper with cookie/header/query-token fallback
        │   └── format.ts                     # Relative time, embed snippet builder & clipboard helper
        ├── components/
        │   ├── Badges.tsx                    # Priority, Sentiment, Status, Verification & ScopeDisclaimer badges
        │   ├── BrandLogo.tsx                 # ECHOSENSE wordmark & icon
        │   ├── ComplaintDetail.tsx           # 3-tab ticket inspector, live staff reply & override workflow
        │   ├── ErrorBoundary.tsx             # React runtime error boundary
        │   ├── Navbar.tsx                    # Top navigation bar & active workspace pill
        │   └── PipelineTrace.tsx             # Visual NLP token, confidence, entity & raw JSON inspector
        └── pages/
            ├── LandingPage.tsx               # Hero, live analyzer, workflow overview & demo launchers
            ├── LiveDemoPage.tsx              # Split-screen presentation mode + 7-step tracker + trace
            ├── StorefrontPage.tsx            # Simulated host storefront with floating widget
            ├── AuthPage.tsx                  # Sign in, business registration & demo tenant switcher
            ├── SynopsisPage.tsx              # Architecture map, tech table, 3-min script & team table
            └── dashboard/
                ├── DashboardLayout.tsx       # Sidebar shell, SSE subscription & incoming ticket toast
                ├── OverviewTab.tsx           # KPIs, 14-day trend, priority queue & recurring preview
                ├── ComplaintsTab.tsx         # Filterable master-detail complaint inbox
                ├── AnalyticsTab.tsx          # Recurring clusters, daily sentiment bars & override log
                ├── EmbedStudioTab.tsx        # Snippet copy, key rotation & widget appearance studio
                ├── RulesTab.tsx              # Urgency rule CRUD & live rule simulator
                └── NlpLabTab.tsx             # Stateless NLP & sentiment sandbox
```

---

## Getting Started (Local Development)

### Prerequisites
- **Python 3.11+**
- **Node.js** (LTS recommended) and **npm**

### Option 1: Single Server (Production Build)
FastAPI serves the REST API, `/api/widget.js`, `/api/sample-site/{slug}`, and the compiled React SPA from `frontend/dist` on port `8000`.

**macOS / Linux:**
```bash
git clone https://github.com/swayamtalekar/EchoSense.git
cd EchoSense

# 1. Build frontend
cd frontend && npm install && npm run build && cd ..

# 2. Install backend dependencies & start FastAPI
python3 -m venv backend/.venv
backend/.venv/bin/pip install -r backend/requirements.txt
cd backend && .venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/swayamtalekar/EchoSense.git
cd EchoSense

# 1. Build frontend
cd frontend; npm install; npm run build; cd ..

# 2. Install backend dependencies & start FastAPI
python -m venv backend\.venv
backend\.venv\Scripts\pip install -r backend\requirements.txt
cd backend; .\.venv\Scripts\uvicorn main:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000`.

### Option 2: Separate Dev Servers
Run FastAPI with hot reload in one terminal and Vite (which proxies `/api` to `http://127.0.0.1:8000`) in another.

```bash
# Terminal 1 — Backend API on port 8000
cd backend
.venv/bin/uvicorn main:app --reload --host 0.0.0.0 --port 8000   # Windows: .\.venv\Scripts\uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Terminal 2 — Vite dev server on port 5173
cd frontend
npm run dev
```

Open `http://localhost:5173`.

### Verification Commands
```bash
# Frontend TypeScript check + production bundle
cd frontend && npm run build

# Health check (with backend running)
curl http://localhost:8000/api/health
```

---

## Environment Variables

All environment variables are optional; sensible defaults are provided for local development.

| Variable | Default | Purpose |
| --- | --- | --- |
| `ECHOSENSE_DB_PATH` | `backend/echosense.db` | Path to SQLite database file |
| `ECHOSENSE_JWT_SECRET` | Dev fallback secret in `backend/auth.py` | HMAC-SHA256 signing key for 7-day JWT tokens (**set a strong secret in production**) |
| `ECHOSENSE_ENABLE_LLM` | `0` | Set to `1` alongside `OPENAI_API_KEY` to enable optional LLM refinement of summaries, next steps, and draft replies |
| `OPENAI_API_KEY` | *(unset)* | API key for optional OpenAI-compatible `/chat/completions` augmentation |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model name used when LLM augmentation is enabled |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Base URL for OpenAI-compatible endpoints |

---

## Developer Guide: Extending ECHOSENSE

1. **Add a new complaint category or keyword pattern**
   - Add weighted regex rules in `CATEGORY_PATTERNS` (and optionally `keyword_candidates`) in `backend/nlp_engine.py`.
   - Add the category string to `ALL_CATEGORIES` in `frontend/src/types/index.ts` and the filter dropdown in `frontend/src/pages/dashboard/ComplaintsTab.tsx`.
   - Optionally add a cluster title and recommendation in `theme_titles` inside `backend/main.py` (`analytics_overview`).
2. **Add a new urgency rule type**
   - Support extraction in `extract_entities()` and evaluation in `evaluate_urgency_rules()` inside `backend/nlp_engine.py`.
   - Update the `rule_type` Pydantic regex in `RuleCreateRequest` (`backend/main.py`), `UrgencyRule` in `frontend/src/types/index.ts`, and `RULE_TYPE_LABELS` in `frontend/src/pages/dashboard/RulesTab.tsx`.
3. **Add a new dashboard tab**
   - Create the tab component under `frontend/src/pages/dashboard/`.
   - Register the nested route in `frontend/src/App.tsx` under `/dashboard` and add the navigation item to `SIDEBAR_ITEMS` in `frontend/src/pages/dashboard/DashboardLayout.tsx`.
4. **Move from SQLite to PostgreSQL in production**
   - `SCHEMA_SQL` in `backend/database.py` is designed as a normalized relational schema; replace `sqlite3` connection helpers (`get_connection`, `db_session`) and `?` placeholders with SQLAlchemy / `psycopg` against PostgreSQL.

---

## Scope Note & Team

> **Scope Note:** Sentiment, urgency, and recommended actions are AI-generated suggestions for support review, not guaranteed judgments. Human staff remain responsible for reviewing complaints and deciding on final classifications and resolutions.

### Team Members
| No. | Member | USN |
| --- | --- | --- |
| 01 | Swayam Talekar | `4SO25CB402` |
| 02 | Satyam Manjrekar | `4SO25CB401` |
| 03 | Geoffrey Antony | `4SO25CB400` |
| 04 | Yaschita MS | `4SO24CB062` |
| 05 | Yashaswi Shetty | `4SO24CB063` |
| 06 | Rhea Rodrigues | `4SO22CB036` |
