# StudiNest (karlsruhe-rooms): Architecture

StudiNest helps students find rooms in Karlsruhe. Scrapers collect listings from the student
housing board (sw-ka.de) and WG-Gesucht every hour. A web app shows the listings in a list and
on a map. An AI assistant searches the listings in natural language, writes inquiry emails in
German, sends them from the student's own Gmail account, and reads landlord replies to
recommend a next step.

```
Backend:  FastAPI · SQLAlchemy 2 · PostgreSQL + PostGIS · Playwright scrapers
AI:       DeepSeek (agent with function calling) · Groq Llama 3.3 70B (drafts, reply analysis)
Email:    Gmail API over OAuth 2.0 (gmail.send scope) · Resend as fallback
Frontend: Next.js 14 (App Router) · TanStack Query · Leaflet · Tailwind
Hosting:  Cloud Run (API) · Vercel (frontend) · GitHub Actions (hourly scrapers)
```

---

## 1. System overview

```mermaid
flowchart LR
    subgraph Sources["Listing sites"]
        SWKA["sw-ka.de<br/>login required"]
        WG["wg-gesucht.de"]
    end

    subgraph GHA["GitHub Actions, hourly"]
        S1["job scrape<br/>backend/scrapers/swka.py"]
        S2["job sheets<br/>scraper_full.py + wg_gesucht.py"]
    end

    subgraph GCP["Google Cloud Run"]
        API["FastAPI<br/>rooms, emails, agent, auth"]
    end

    DB[("PostgreSQL + PostGIS<br/>rooms, email_threads,<br/>user_gmail_tokens")]
    SHEET[("Google Sheet<br/>+ CSV artifact")]
    NOM["Nominatim"]
    DS["DeepSeek API"]
    GQ["Groq API"]
    GM["Gmail API"]
    RS["Resend"]

    WEB["Next.js on Vercel<br/>list, map, agent chat, emails"]

    SWKA --> S1
    SWKA & WG --> S2
    S1 -->|geocode| NOM
    S1 -->|upsert, mark inactive| DB
    S2 --> SHEET

    WEB <-->|REST JSON| API
    API <--> DB
    API <-->|tool calling| DS
    API <-->|drafts, reply analysis| GQ
    API -->|send as the user| GM
    API -.->|fallback| RS
```

The system has three parts that share only the database:

1. **Ingestion**: headless-browser scrapers on a schedule.
2. **API**: a stateless FastAPI service with the AI agent and the email flow.
3. **Frontend**: a Next.js app that calls the API.

---

## 2. Ingestion

### 2.1 Two pipelines, isolated from each other

`.github/workflows/scraper.yml` runs two jobs every hour. They are separate jobs on purpose:
a failure in one cannot block the other.

| Job | Script | Target | Purpose |
|---|---|---|---|
| `scrape` | `backend/scrapers/swka.py` | PostgreSQL | the app's data |
| `sheets` | `scraper_full.py` (sw-ka.de + WG-Gesucht) | Google Sheet + CSV artifact (7 days) | a filtered shortlist for a group search |

**Why GitHub Actions as the scheduler:** it is free, it keeps the credentials in repo secrets,
it installs Chromium with `playwright install --with-deps`, and every run has logs. There is
no long-running worker to host.

**Why Playwright:** sw-ka.de shows contact details only after login, and the pages are built
with JavaScript. The scraper logs in with a real browser session. It tries several selectors
for the login link and form, because the site's markup changes.

### 2.2 The database pipeline (`swka.py`)

```mermaid
flowchart TB
    LOGIN["log in (Playwright, headless Chromium)"] --> LIST["collect listing URLs + list rent<br/>(paginated)"]
    LIST --> LOOP{"for each listing"}
    LOOP --> DETAIL["parse detail page<br/>rent, extras, deposit, size, setup,<br/>address, contact, transport minutes"]
    DETAIL --> GEO["geocode address (Nominatim)<br/>street+zip+city, then zip+city"]
    GEO --> UPSERT["upsert by listing_url<br/>set PostGIS point, is_active = true,<br/>last_seen = now"]
    UPSERT --> LOOP
    LOOP -->|done| STALE["UPDATE rooms SET is_active = false<br/>WHERE active AND url NOT IN (seen)"]
```

- **Idempotent upsert keyed on `listing_url`** (unique index). A re-run updates rows and never
  creates duplicates. Only non-null fields overwrite, so a partly parsed page does not erase
  good data.
- **Soft delete for listings that disappear.** After a run, every active room not seen in that
  run is set to `is_active = false`. History is kept (`first_seen`, `last_seen`), and the API
  shows active rooms only.
- **Error isolation per listing**: one bad page is logged and skipped. A 0.5 s pause between
  pages keeps the load on the site low.
- **Geocoding with a fallback query**: the full address first, then postcode and city.
  Timeouts get one retry.

### 2.3 The shortlist pipeline (`scraper_full.py`, `common.py`)

`common.py` holds the rules shared by every source:

- `classify()` reads German room-type phrases ("3-Zimmer-Wohnung", "4 Einzelzimmer in 4er WG",
  "Zimmer in 3er WG") into rooms and sleeps.
- `assess()` rates the fit for a group (`GROUP_SIZE`, default 3) and computes rent per person.
- `passes_room_price_filter()` applies the rent and deposit ceilings (`MAX_RENT`).

Both sources produce one shared column schema (`COLUMNS`). The rows go to a Google Sheet
(`gspread`, service-account credentials) and to a CSV kept as a workflow artifact.

---

## 3. Data model

```mermaid
erDiagram
    rooms ||--o{ email_threads : "inquiries"
    rooms {
        uuid id PK
        string listing_url UK
        string source
        int rent_eur
        int extra_costs_eur
        int total_eur
        int deposit_eur
        float size_m2
        string setup
        string email
        string city
        float latitude
        float longitude
        geometry location "POINT, SRID 4326"
        int bus_min
        int tram_min
        bool is_active
        timestamptz first_seen
        timestamptz last_seen
    }
    email_threads {
        uuid id PK
        uuid room_id FK
        string sender_email
        string landlord_email
        text body
        timestamptz sent_at
        text reply_body
        text ai_analysis
        string ai_recommendation "proceed | decline | needs_more_info"
        string status "sent | replied | proceeded | declined"
    }
    user_gmail_tokens {
        uuid id PK
        string email UK
        text access_token
        text refresh_token
        timestamptz token_expiry
    }
```

- **PostGIS `geometry(POINT, 4326)`** next to plain lat/lng columns. The plain columns serve the
  map. The geometry serves radius search:
  `ST_DWithin(ST_Geography(location), ST_Geography(point), radius_m)`. The cast to geography
  makes the radius a distance in metres on the spheroid, not in degrees.
- Indexes on the filter columns: `rent_eur`, `city`, `email`, `is_active`, `listing_url`.
- `email_threads` is the assistant's **memory**. Each search result says whether this user
  already contacted the landlord, so the agent never sends a duplicate.

---

## 4. API

FastAPI with routers per domain, Pydantic schemas for input and output, and a `get_db`
dependency that opens one SQLAlchemy session per request and always closes it.

| Router | Endpoints |
|---|---|
| `rooms` | `GET /rooms/` (filters), `GET /rooms/map/pins`, `GET /rooms/{id}`, `POST /rooms/ingest`, `POST /rooms/mark-inactive` |
| `emails` | `POST /emails/draft`, `POST /emails/send`, `POST /emails/bulk-send`, `POST /emails/webhook/reply`, `GET /emails/threads`, `PATCH /emails/threads/{id}/proceed`, `PATCH /emails/threads/{id}/decline` |
| `agent` | `POST /agent/chat` |
| `auth` | `GET /auth/gmail`, `GET /auth/gmail/callback`, `GET /auth/gmail/status`, `DELETE /auth/gmail/disconnect` |

Configuration is one `pydantic-settings` class (`app/config.py`) read from the environment.
Cloud Run gets the values from GitHub secrets at deploy time.

---

## 5. The AI assistant

### 5.1 Agent loop

`app/services/ai_agent.py` implements a **tool-calling loop** over DeepSeek's
OpenAI-compatible API (the official `openai` SDK with a different `base_url`).

```mermaid
sequenceDiagram
    participant U as Browser (agent page)
    participant A as POST /agent/chat
    participant L as DeepSeek
    participant T as Tools
    participant DB as PostgreSQL
    participant G as Gmail API

    U->>A: message + last messages
    A->>A: system prompt + last 12 messages + message
    loop at most 8 rounds
        A->>L: chat.completions(messages, tools, tool_choice=auto)
        alt tool calls
            L-->>A: tool_calls
            A->>T: execute each call
            T->>DB: search_rooms (SQL filters + ST_DWithin)
            T->>G: send_inquiry_email (user's OAuth token)
            T->>DB: insert email_thread
            T-->>A: JSON result
            A->>A: append tool results to messages
        else final answer
            L-->>A: text
            A-->>U: reply + map pins
        end
    end
```

| Tool | What it does |
|---|---|
| `search_rooms` | filters on rent, size, city, setup, has-email, and a radius around a point; 15 cheapest; marks rooms already contacted |
| `get_room_details` | one room by UUID |
| `send_inquiry_email` | sends through Gmail and records an `email_thread` |
| `send_bulk_emails` | the same for several rooms, skipping landlords already contacted |
| `show_on_map` | returns pins that the chat page draws on its map |
| `list_email_threads` | the user's threads with status and AI recommendation |

Design points:

- **The model never writes SQL.** Tools take typed parameters (JSON Schema), and the server
  builds the query with SQLAlchemy. Injection through the model is not possible, and every
  query uses the indexes.
- **Bounded loop**: at most 8 model rounds per message and the last 12 history messages. Cost
  and latency per message have a hard ceiling.
- **Structured UI output**: `show_on_map` puts pins into the response next to the text, so the
  chat renders an interactive map rather than describing locations.
- **Compact tool results**: only the fields the model needs go back, which saves tokens.

### 5.2 Two models for two jobs

| Task | Model | Why |
|---|---|---|
| Agent with tools | DeepSeek `deepseek-chat` | reliable function calling at low cost |
| Draft an inquiry in German, classify a landlord reply | Groq `llama-3.3-70b-versatile` | very low latency for single-shot generation |

Reply analysis (`email_service.analyze_reply`) asks for JSON with `recommendation`, `reason`,
`key_info` and `sentiment`. If the JSON does not parse, a safe default
(`needs_more_info`) is stored, so a bad model reply never breaks the thread view.

---

## 6. Email: sending as the student

```mermaid
sequenceDiagram
    participant W as Frontend (Settings)
    participant A as API /auth/gmail
    participant G as Google OAuth
    participant DB as user_gmail_tokens

    W->>A: GET /auth/gmail?email=...
    A->>A: build consent URL (offline access, PKCE verifier kept for 10 min)
    A-->>W: { url }
    W->>G: open popup, user consents to gmail.send
    G->>A: GET /auth/gmail/callback?code&state
    A->>G: exchange code (+ verifier) for tokens
    A->>DB: upsert access + refresh token
    A-->>W: popup posts "connected" to FRONTEND_URL and closes
```

- **Least privilege**: the only scope is `gmail.send`. The app cannot read the mailbox.
- **Offline access + refresh tokens**: access tokens are refreshed on use when they expire. A
  new consent keeps the old refresh token if Google does not send a new one.
- **Popup flow with `postMessage`** restricted to `FRONTEND_URL` as the target origin.
- **Fallback**: without a connected Gmail account, `send_email` uses Resend from the service
  domain with `Reply-To` set to the student, so replies still reach them.

Emails from the student's own address get far better replies from landlords than emails from
a service domain. That is why the OAuth flow exists.

---

## 7. Frontend

Next.js 14 with the App Router and TypeScript.

| Page | Content |
|---|---|
| `/` | listing grid with filters (`RoomCard`), bulk email (`BulkEmailModal`) |
| `/map` | all active rooms on a Leaflet map (`MapView`) |
| `/agent` | chat with the assistant; pins from `show_on_map` on a map beside it (`ChatMap`) |
| `/emails` | threads, replies, AI recommendation, proceed / decline |

- **TanStack Query** caches server state, deduplicates requests and refetches after mutations.
- **Leaflet is loaded on the client only** (`next/dynamic` with `ssr: false`), because it needs
  `window` and would break server rendering.
- `lib/api.ts` is the one typed API client (axios), with the base URL from
  `NEXT_PUBLIC_API_URL`.

---

## 8. Deployment

| Part | Platform | Pipeline |
|---|---|---|
| API | Cloud Run, `europe-west1`, 512 MiB, 0 to 3 instances | `deploy-backend.yml` on pushes to `backend/**`: source deploy, secrets as environment variables |
| Frontend | Vercel | Git integration |
| Scrapers | GitHub Actions | `scraper.yml`, hourly cron + manual dispatch |
| Database | managed PostgreSQL with PostGIS | `DATABASE_URL` secret |

**Why Cloud Run with `min-instances=0`:** the traffic comes in bursts, so scale to zero costs
nothing between searches. The cost is a cold start of a few seconds on the first request.

`docker-compose.yml` runs the stack locally: PostGIS 16, the API with hot reload and the
frontend. It also lists Redis, Typesense and Celery worker and beat services. These are
**planned** (search index, background jobs); the current code does not use them yet.

---

## 9. Design decisions and trade-offs

| Decision | Alternative | Why | Cost |
|---|---|---|---|
| Scrapers in GitHub Actions | Celery beat worker | free, no always-on process, logs per run | no sub-hour freshness; Chromium install per run |
| Upsert + soft delete | Truncate and reload | idempotent, keeps history, no empty window | stale rows need the "not seen" sweep |
| PostGIS radius search | distance in Python | index-friendly, correct distances in metres | PostGIS extension required |
| Typed tools, no model SQL | text-to-SQL | safe and predictable queries | each new filter is code |
| DeepSeek + Groq | one model | cheap tool calling, fast generation | two providers to manage |
| Gmail OAuth, send scope only | service-domain mail only | higher reply rate, least privilege | OAuth verification and token storage |
| Cloud Run scale to zero | always-on VM | no idle cost | cold starts |

---

## 10. Next steps

Ordered by priority:

1. **User authentication.** Add Google Sign-In, verify the ID token on every API request, and
   bind Gmail tokens, threads and agent actions to the verified user. Protect the ingest and
   maintenance endpoints with a service token, and replace `allow_origins=["*"]` with the
   frontend's origin.
2. **OAuth state.** Use a random, signed `state` value bound to the session, and keep the PKCE
   verifier in the database or Redis. In-memory state does not work across several Cloud Run
   instances.
3. **Token storage.** Encrypt refresh tokens at rest (Cloud KMS or an application key).
4. **Per-request agent state.** Map pins are collected in a module-level store. They should be
   returned through the tool results of the request itself, so concurrent chats cannot mix.
5. **Migrations.** Use Alembic (already a dependency) instead of `create_all` at start-up.
6. **Background jobs.** Move bulk sending and reply polling to a queue (Celery or Cloud Tasks),
   which the compose file already prepares.
7. **Reply ingestion.** Read replies automatically (Gmail push notifications or a polling job)
   instead of through the webhook endpoint.
8. **Tests.** Parser tests on saved HTML pages, agent tests with a scripted model, and API
   tests against a PostGIS test container.

---

## 11. Repository map

```
backend/
  app/
    main.py          FastAPI app, CORS, routers
    config.py        settings from the environment
    database.py      engine, session factory, get_db
    models/          Room (PostGIS point), EmailThread, UserGmailToken
    schemas/         Pydantic input and output models
    routers/         rooms, emails, agent, auth
    services/        ai_agent (tool loop), email_service, gmail_oauth, geocoder
  scrapers/swka.py   Playwright scraper that writes to PostgreSQL
  Dockerfile
frontend/            Next.js 14: pages, components, typed API client
scraper_full.py      sw-ka.de + WG-Gesucht to Google Sheets
wg_gesucht.py        WG-Gesucht source
common.py            shared classification, fit and price rules
docker-compose.yml   local stack
.github/workflows/   hourly scrapers, Cloud Run deploy
```
