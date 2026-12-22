# CourtBazaar

CourtBazaar is a legal-operations and court-services platform for India. It has two parts:

- **Marketplace:** advocates, law firms and clients book verified court-area service providers and **Proxy Counsel** for hearings, documents and court tasks. It covers matching, payments (Razorpay, escrow), notifications and admin operations.
- **Instant Legal Help:** an AI legal research assistant for **Indian arbitration law**. It answers from an approved knowledge base (the Arbitration and Conciliation Act, 1996 and the DIAC, ICA, MCIA, SIAC, ICC and LCIA rules) with provision-level citations, in Layman or Lawyer mode, in English, Hindi or Hinglish.

This repository holds the FastAPI backend, the React frontend, deployment files and the project documentation.

---

## Documentation map
| Document | What it covers |
|---|---|
| [docs/AI_ARCHITECTURE.md](docs/AI_ARCHITECTURE.md) | Instant Legal Help: RAG pipeline, routing, prompts, guards, fallbacks, AI config, limitations |
| [docs/API_REFERENCE.md](docs/API_REFERENCE.md) | All 212 API operations, generated from the app |
| [docs/TESTING_CHECKLIST.md](docs/TESTING_CHECKLIST.md) | Automated suites, RAG eval, manual and failure-mode checks, pre-production checklist |
| [docs/KB_VERIFICATION_SHEET.md](docs/KB_VERIFICATION_SHEET.md) | Evidence for each of the 12 knowledge-base records (not a sign-off) |
| [docs/HANDOVER.md](docs/HANDOVER.md) | Final status, deliverables, known limitations, open issues |
| [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) | Step-by-step demo |
| [docs/FINALIZATION_LOG.md](docs/FINALIZATION_LOG.md) | Record of finalization changes and test results |
| [DEPLOYMENT.md](DEPLOYMENT.md) | **Source of truth** for production deployment (Hostinger VPS, nginx, systemd) |
| [memory/PRD.md](memory/PRD.md) | Product requirements |
| [PRODUCT_DESIGN_SYSTEM.md](PRODUCT_DESIGN_SYSTEM.md) | Frontend design system |

---

## Architecture
```
Browser ── React 18 SPA (frontend/, built with CRACO, served by nginx)
   │  HTTPS /api/*
   ▼
nginx ──► uvicorn :8000 ── FastAPI (backend/server.py + domain modules)
                             ├── MongoDB (Motor)                      application data
                             ├── OpenAI (chat, verifier, embeddings,  Instant Legal Help
                             │          File Search vector store)
                             ├── Cloudflare R2 (S3 API)               file storage
                             ├── Razorpay                             payments, webhooks, refunds
                             ├── Brevo / Resend / SendGrid            email
                             └── Fast2SMS / MSG91 / Twilio            SMS / WhatsApp / OTP
```
Main backend modules:
- `server.py` (routes, auth, core marketplace)
- `hearings.py`, `counsel_matching.py`, `practice.py`, `leads.py`
- `escrow.py`, `settlements.py`, `payment_reconciliation.py`, `razorpay_svc.py`
- `notifications.py`, `audit_log.py`
- AI: `ai_chat.py`, `llm_service.py`, `answer_guard.py`, `rag_provisions.py`, `prompt_builder.py`, `kb_registry.py`, `chat_*.py`

## Tech stack
- **Backend:** Python 3.11, FastAPI, Uvicorn, Motor/PyMongo, Pydantic, JWT auth, APScheduler, OpenAI SDK, PyMuPDF, python-docx.
- **Frontend:** React 18.3, React Router 7, Tailwind CSS 3.4, shadcn-style components, Axios, CRACO. **Yarn 1.22 only:** `npm install` is blocked by `preinstall`.
- **Database:** MongoDB 7.
- **CI/CD:** GitHub Actions.
  - `ci.yml` runs backend pytest and the frontend tests and build on PRs and on `develop`.
  - `deploy.yml` deploys to production **on every push to `main`**.
  - `post-deploy-verify.yml` checks the live site.

## Folder structure
```
backend/
  server.py              FastAPI app and most routes (prefix /api)
  *.py                   domain modules (see Architecture)
  prompts/               Master Prompt (18 sections) and task prompts: server-only
  kb/                    arbitration_kb_metadata.json (the KB allowlist and metadata)
  ai_knowledge/          the approved KB source files (PDF/DOCX)
  scripts/               setup_ai_knowledge.py, run_eval.py, create_admin.py, backfills
  tests/                 pytest suite (~1,500 tests); tests/eval/ RAG evaluation set and results
  requirements.txt, requirements-dev.txt, .env.example
frontend/
  src/pages, src/components (legalHelp/ = the chat UI), src/lib (API clients), src/context
  package.json, .env.example
deploy/                  courtbazaar.service (systemd), nginx.conf, deploy.sh
docs/                    finalization and handover documentation
memory/PRD.md            product requirements
.github/workflows/       ci.yml, deploy.yml, post-deploy-verify.yml
```

---

## Local setup

### Prerequisites
- Python 3.11, Node.js 20, Yarn 1.22 (`corepack enable`).
- MongoDB 7 on `localhost:27017`. For example: `docker run -d --name courtbazaar-mongo -p 27017:27017 mongo:7`.
- For Instant Legal Help: an OpenAI API key and a vector store (see "Knowledge base" below).

### Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate            # macOS/Linux: source venv/bin/activate
pip install -r requirements-dev.txt   # pulls in requirements.txt (-r) plus the test tools
copy .env.example .env           # macOS/Linux: cp .env.example .env, then fill in values
uvicorn server:app --reload --host 127.0.0.1 --port 8000
```
- The server refuses to start without `JWT_SECRET`.
- Create an admin account with `python scripts/create_admin.py`.
- With no email, SMS or Razorpay keys, those integrations run in mock or simulated mode.

### Frontend
```bash
cd frontend
yarn install
copy .env.example .env           # set REACT_APP_BACKEND_URL=http://localhost:8000
yarn start                       # http://localhost:3000
```

### Knowledge base (Instant Legal Help)
```bash
cd backend
python scripts/setup_ai_knowledge.py --dry-run   # shows what would be uploaded
python scripts/setup_ai_knowledge.py             # creates or tops up the vector store, writes OPENAI_VECTOR_STORE_ID
```
- Only files listed in `kb/arbitration_kb_metadata.json` (plus the SOP) are uploaded.
- Nothing is ever deleted from the store.

---

## Environment variables

### Backend (`backend/.env`; see `backend/.env.example` for comments)
| Group | Variables | Notes |
|---|---|---|
| Database | `MONGO_URL`, `DB_NAME` | required |
| Auth | `JWT_SECRET` | required; generate a new one for production |
| Web | `CORS_ORIGINS`, `FORWARDED_ALLOW_IPS`, `APP_NAME` | no `*` in production |
| Google sign-in | `GOOGLE_CLIENT_ID`, `GOOGLE_OAUTH_ENABLED` | optional |
| Storage (R2/S3) | `S3_ENDPOINT_URL`, `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `MAX_UPLOAD_SIZE_BYTES` | uploads |
| Email | `EMAIL_PROVIDER`, `BREVO_API_KEY` / `RESEND_API_KEY` / `SENDGRID_API_KEY`, `EMAIL_FROM_ADDRESS`, `EMAIL_FROM_NAME`, `ADMIN_ALERT_EMAILS` | blank sender = mock mode |
| SMS / WhatsApp | `SMS_PROVIDER`, `FAST2SMS_API_KEY`, `MSG91_AUTH_KEY`, `MSG91_SENDER_ID`, `TWILIO_*` | optional |
| Payments | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `COURTBAZAAR_DEBIT_ACCOUNT`, `COURTBAZAAR_DEBIT_IFSC` | blank = simulated |
| CAPTCHA | `CAPTCHA_PROVIDER`, `CAPTCHA_SECRET_KEY` | off by default |
| Delivery partners | `BORZO_API_KEY`, `DUNZO_API_KEY` | optional |
| Automation | `N8N_WEBHOOK_URL`, `COURTBAZAAR_API_BASE` | optional |
| TLS (Windows dev) | `REQUESTS_CA_BUNDLE`, `SSL_CERT_FILE` | only if a corporate proxy needs a CA bundle |
| AI | `AI_PROVIDER`, `AI_MODEL`, `OPENAI_API_KEY`, `OPENAI_VECTOR_STORE_ID`, `AI_VERIFIER_MODEL`, `AI_EMBEDDING_MODEL`, `AI_WEB_SEARCH_ENABLED`, timeouts, token caps, thresholds, `CHAT_*` limits | full table in [docs/AI_ARCHITECTURE.md §8](docs/AI_ARCHITECTURE.md) |

### Frontend (`frontend/.env`)
| Variable | Notes |
|---|---|
| `REACT_APP_BACKEND_URL` | backend origin (no `/api`), e.g. `http://localhost:8000` |

Never commit a real `.env`. Both `.env` files are git-ignored.

---

## Database (MongoDB collections)
| Area | Collections |
|---|---|
| Accounts and auth | `users`, `user_sessions`, `otp_codes`, `deleted_accounts`, `dpdp_requests`, `firms`, `firm_members`, `firm_invites` |
| Marketplace | `hearing_requests`, `hearing_documents`, `hearing_messages`, `proxy_counsel_profiles`, `availability_slots`, `counsel_matching_log`, `orders`, `services`, `vendors`, `courts`, `court_holidays`, `states`, `leads`, `lead_documents`, `lead_status_history`, `negotiations`, `matters`, `calendar_events`, `reviews`, `professional_ratings`, `files` |
| Payments | `payment_transactions`, `payment_webhook_events`, `escrow_transactions`, `settlements`, `wallet_transactions` |
| Support and ops | `support_tickets`, `email_threads`, `notification_events`, `whatsapp_templates`, `audit_log`, `agent_review_flags`, `doc_intel_reports` |
| Instant Legal Help | `ai_conversations`, `ai_chat_messages`, `ai_chat_uploads`, `ai_upload_chunks`, `ai_matters`, `ai_usage_daily`, `ai_messages` (legacy); chat settings on `users.ai_preferences` |

This list was taken from the collections the code reads and writes, on 2026-12-22.

---

## Testing
```bash
cd backend && pytest                       # ~1,500 tests; needs MongoDB on 127.0.0.1:27017
cd frontend && yarn test --watchAll=false  # 28 suites / 261 tests
cd backend && python scripts/run_eval.py   # RAG evaluation (real API calls, costs money)
```
- The pytest suite runs on a throwaway `courtbazaar_pytest_*` database, which is dropped at the end.
- It mocks email, SMS and WhatsApp, simulates Razorpay, and blocks every non-loopback network connection.
- `test_courtbazaar_api.py` and `test_dpdp_token_fix.py` need a running backend (`CB_LIVE_BACKEND_TESTS=1`). They are currently stale; see the handover report.

The full checklist is in [docs/TESTING_CHECKLIST.md](docs/TESTING_CHECKLIST.md).

## Deployment
Production runs on a Hostinger VPS:
- nginx serves the built frontend and proxies `/api` to uvicorn on `127.0.0.1:8000`;
- systemd runs the backend as `deploy/courtbazaar.service`;
- the deploy itself is `deploy/deploy.sh`.

**Pushing to `main` triggers `deploy.yml`, which is a production deploy.** Follow [DEPLOYMENT.md](DEPLOYMENT.md) and the pre-production checklist in [docs/TESTING_CHECKLIST.md](docs/TESTING_CHECKLIST.md).

## Branching
- Work on a feature branch from `develop`, then open a PR into `develop` (CI must pass).
- Release by PR from `develop` into `main`, which deploys.
- Never push directly to `main`.
