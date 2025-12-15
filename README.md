# Dynamic Frontend (React + FastAPI)

A starter full-stack template to build applications that allow non-developers to create dynamic forms and tables using JSON schemas. This project includes a React (Vite) frontend and a Python FastAPI backend (SQLite for local dev, Postgres recommended for production). It provides:

- Dynamic form builder & renderer (forms defined as JSON schemas).
- Dependent (cascading) dropdowns in forms (client-side mapping and server endpoints).
- Dynamic table schemas (columns defined as JSON) and storing rows as JSON/JSONB.
- Powerful table filtering (multiple conditions, AND/OR logic), with optional translation to SQL/JSONB for performance.
- JWT authentication & authorization (register, login, access + refresh tokens, token revocation).
- Per-user and global dynamic menus (menu structure stored as JSON).
- UI helpers: dynamic menu, side-drawer and popup detail views.
- Dev tooling: Docker, docker-compose, GitHub Actions (CI), migrations, and seed data (planned).

Important: This README contains an overview, usage notes, and a technical plan for turning this scaffold into a production-ready template.

----------------

Quick start (development)

1. Backend
   - cd backend
   - python -m venv .venv
   - source .venv/bin/activate    # Windows: .venv\Scripts\activate
   - pip install -r requirements.txt
   - Set optional environment variables:
     - SECRET_KEY (defaults to a dev value; change for production)
     - ACCESS_TOKEN_EXPIRE_MINUTES (optional)
   - Start server:
     - uvicorn app.main:app --reload --port 8000
   - API base: http://localhost:8000

2. Frontend
   - cd frontend
   - npm install
   - npm run dev
   - Open the Vite URL shown (typically http://localhost:5173)

Authentication & Authorization
- The backend exposes endpoints to register and login users, using JWT access tokens and refresh tokens.
- The first user created becomes `admin` automatically (bootstrap behavior). Admin can create global menus.
- Typical flow:
  1. Register user (POST /api/auth/register)
  2. Login using OAuth2 password form (POST /api/auth/login) — returns access_token and refresh mechanism
  3. Include header `Authorization: Bearer <access_token>` or use the refresh flow for new access tokens on expiry
  4. Use GET /api/auth/me to fetch current user

Environment
- SECRET_KEY (recommended): set to a strong secret for JWT signing in production.
- ACCESS_TOKEN_EXPIRE_MINUTES: token expiration window.

Data model (high-level)
- User: username, hashed password, role (user/admin), is_active
- Form: name, schema (JSON), created_by, version
- Submission: form_id, data (JSON)
- TableSchema: name, schema (columns JSON), created_by
- TableRow: table_id, data (JSON/JSONB)
- Menu: user_id (nullable for global menu), structure (JSON)

Form schemas (examples)
- Basic form:
  [
    { "name": "firstName", "label": "First Name", "type": "text" },
    { "name": "age", "label": "Age", "type": "number" }
  ]

- Dependent dropdown (client-side mapped source):
  [
    { "name": "country", "label": "Country", "type": "select", "options": ["US","IN"] },
    {
      "name": "state",
      "label": "State",
      "type": "select",
      "source": {
        "type": "map",
        "field": "country",
        "map": {
          "US": ["NY","CA","TX"],
          "IN": ["KA","DL","MH"]
        }
      }
    }
  ]
- Note: `source.type` may be extended later to support `endpoint` (server-side fetch) for dynamic option lists based on other field values.

Table schemas (example)
- Table schema:
  {
    "columns": [
      { "name": "firstName", "label": "First Name", "type": "text" },
      { "name": "age", "label": "Age", "type": "number" }
    ]
  }

Filtering rows
- Filtering supports:
  - Multiple conditions
  - Logic: "and" or "or"
  - Operators: eq, neq, lt, lte, gt, gte, contains

- Filter payloads:
  - Legacy (list interpreted as AND):
    [
      { "field": "age", "op": "gt", "value": 30 }
    ]
  - Rich payload:
    {
      "logic": "or",
      "filters": [
        { "field":"age","op":"gt","value":"30"},
        { "field":"firstName","op":"contains","value":"Jo" }
      ]
    }

Menu structure (example)
- Menu structure is an array of items. Each item can be a link, a drawer opener, or a popup opener. Example:
  [
    { "id": "forms", "label": "Forms", "type": "link", "target": "/forms" },
    { "id": "my-report", "label": "Report", "type": "drawer", "target": { "title": "Sales", "query": { "range": "30d" } } },
    { "id": "quick-help", "label": "Help", "type": "popup", "target": { "html": "<p>Help content</p>" } }
  ]
- Menus may be user-specific (user_id) or global (user_id = null). Admins can create global menus.

UI behaviors
- Login/Register: users can create account and login to obtain tokens.
- Dynamic Menu: frontend fetches menus for current user and global menus; items may open side drawer or popup.
- Side Drawer: used for viewing details or complex views (configurable by menu item `target`).
- Popup: centered modal for quick details.
- Form builder: paste JSON schema and save to backend. Form renderer supports dependent dropdowns as described.
- Table builder: paste table schema and save to backend. Table renderer supports inserting rows and filtering.

API (important endpoints)
- Auth & User
  - POST /api/auth/register  { username, password } -> UserRead
  - POST /api/auth/login (form data: username, password) -> { access_token, token_type }
  - GET  /api/auth/me -> current user

- Forms
  - POST /api/forms  { name, schema } (authenticated) -> create form
  - GET  /api/forms  -> list forms
  - GET  /api/forms/{form_id} -> get a form
  - POST /api/forms/{form_id}/submissions { data } -> submit a form
  - GET  /api/forms/{form_id}/submissions -> list submissions (authenticated)

- Tables
  - POST /api/tables { name, schema } (authenticated) -> create table
  - GET  /api/tables -> list tables
  - GET  /api/tables/{table_id} -> get table schema
  - POST /api/tables/{table_id}/rows { data } (authenticated) -> insert row
  - GET  /api/tables/{table_id}/rows?filters=<JSON-encoded> -> list rows (filters optional)

- Menus
  - POST /api/menus { user_id?, structure } -> create menu (global menu creation restricted to admin)
  - GET  /api/menus -> list menus (optionally provide user_id)
  - GET  /api/menus/me -> get menus for current user (user-specific + global)

Example curl flows
1. Register
   curl -X POST http://localhost:8000/api/auth/register -H "Content-Type: application/json" -d '{"username":"alice","password":"secret"}'

2. Login (returns token)
   curl -X POST http://localhost:8000/api/auth/login -d "username=alice&password=secret"

3. Call protected endpoint (example create form)
   curl -X POST http://localhost:8000/api/forms -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"name":"Test","schema":[{"name":"a","type":"text"}]}'

Notes, caveats and next steps
- Prototype storage: forms, tables and rows are stored as JSON in SQLite. This keeps flexibility but is not optimal for large datasets or complex queries.
- Filtering is currently performed in-memory on the server for the prototype. For production, translate filters to SQL and use typed columns or Postgres JSONB operators.
- Dependent dropdowns currently use a client-side mapping (source.type = "map"). Optionally add server-driven option endpoints (source.type = "endpoint") for dynamic lists based on other field values.
- Menu/item actions are expressive but require the frontend app to interpret `target` payloads to perform navigation, open drawers/popups, or any custom behavior.
- Security:
  - Rotate SECRET_KEY for production.
  - Add HTTPS and secure cookies when applicable.
  - Add rate limiting, auditing, and per-endpoint permission checks.

Where to go from here
- Implement prioritized improvements (I can do these as separate PRs):
  1. Secure the app: require SECRET_KEY, add refresh tokens and token revocation, and tighten CORS defaults.
  2. Add schema validation (jsonschema) and server-side data validation for submissions.
  3. Add pagination & sort for table rows, and translate simple filters to SQL for performance.
  4. Add Docker + simple GitHub Actions CI that runs tests & linting.
  5. Provide a sample seed dataset and Postman/OpenAPI examples to help adopters.

Technical plan (summary)
- Goal: Ship a secure, extensible template enabling non-developers to define forms/tables/menus via JSON, authenticate via JWT, use per-user menus and UI primitives (side drawer/popup), validate & persist data, and operate the app in dev and production with CI/CD, Docker, and monitoring.
- Key architecture choices:
  - Frontend: React (TypeScript), React Query, MUI/Chakra, react-hook-form
  - Backend: FastAPI, SQLModel, Alembic, PostgreSQL (production), Redis (token revocation & cache)
  - Auth: short-lived JWT access + refresh tokens with rotation and revocation
  - Storage: Postgres JSONB for flexible rows, optional typed columns for heavy queries
  - Observability: Sentry, Prometheus/Grafana, structured logs

Phased implementation plan
- Phase A (Auth hardening): require SECRET_KEY, add refresh tokens & revocation, password policy, rate limiting. (1.5–2 days)
- Phase B (Schema validation): server-side schema validation (jsonschema) and submission validation (1–1.5 days)
- Phase C (Filtering/storage): Postgres JSONB, filter->SQL translation, pagination & sorting (2–3 days)
- Phase D (Frontend UX): TypeScript, auth flows, visual form builder, React Query, side drawers/popups (2–3 days)
- Phase E (Devops & docs): Docker, docker-compose, GitHub Actions, Alembic migrations, seed data (1–1.5 days)
- Phase F (Observability): logging, Sentry, health checks (1–2 days)

Security & secrets
- Environment variables (do not commit): SECRET_KEY, DATABASE_URL, REDIS_URL, SENTRY_DSN, EMAIL creds
- Token security options (recommendation): store access token in memory and refresh token in an httpOnly secure cookie; prefer httpOnly cookies to avoid XSS token theft
- Additional hardening: CORS lock-down, rate limiting, CSP & secure headers

CI/CD & branching
- Branching: feature/* per phase, PR per phase
- GitHub Actions: lint -> tests -> build -> optional docker image build

Testing strategy
- Backend unit tests & integration tests (Postgres test container)
- Frontend unit tests + E2E (Playwright) covering auth, form builder, save, submit, and table flows

Observability & production checklist
- Logging + Sentry
- DB backups & restore plan
- Health checks and readiness endpoints
- HTTPS and secrets in secret manager

Acknowledgments
- This template is a flexible starting point to build admin, internal tools, or low-code form/table driven apps. Use it as a foundation and extend as needed.

----------------

(Updated README pushed by automation.)
