# MarketPulse — System Architecture

> **Status:** Proposed architecture based on the project brief. The repository currently contains no MarketPulse application implementation. This document describes the target design, not verified existing code.

## Purpose and scope

MarketPulse is a B2B sales and marketing intelligence platform. It centralizes target-company accounts, contacts, leads, website engagement, buying-intent scores, campaigns, tasks, notifications, and analytics. The initial release is a modular monolith built with the MERN stack. AI-assisted summaries, natural-language search, advanced scoring, and campaign generation are optional extensions.

## Architecture principles

- Separate the React client, REST API, business services, and persistence concerns.
- Enforce authentication and role-based authorization on the backend.
- Hash passwords; never store plaintext passwords.
- Validate requests and centralize error handling.
- Record visitor events idempotently so retries do not duplicate scoring.
- Use MongoDB references, timestamps, validation, and indexes for common queries.
- Treat visitor-to-company identification as simulated for this educational project.

## High-level architecture

```mermaid
flowchart TB
  subgraph Clients
    U[Admin / Sales / Marketing users]
    W[Demonstration ERP website]
    R[React application]
  end
  subgraph Application[Node.js and Express application]
    API[REST API routes]
    AUTH[Authentication and RBAC middleware]
    CTRL[Controllers]
    SVC[Business services]
    SCORE[Intent scoring service]
    ANA[Analytics aggregation service]
    RT[Socket.IO notification gateway]
  end
  DB[(MongoDB)]
  EXT[Optional LLM provider]
  U --> R
  W -->|Visitor activity events| API
  R -->|HTTPS REST requests| API
  R <-->|Real-time notifications| RT
  API --> AUTH --> CTRL --> SVC
  SVC --> SCORE
  SVC --> ANA
  SVC <--> DB
  SCORE --> DB
  ANA --> DB
  SVC -. Optional AI features .-> EXT
  RT <--> DB
```

## Technology stack

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Web client | React.js, JavaScript, HTML, CSS | User interface and workflows |
| Routing and UI | React Router, Tailwind CSS or Bootstrap | Navigation and responsive UI |
| API client | Axios or Fetch | REST integration |
| Charts | Recharts or Chart.js | Dashboard visualizations |
| Server | Node.js, Express.js | REST API and orchestration |
| Data access | Mongoose | MongoDB schemas, validation, queries |
| Database | MongoDB Atlas or local MongoDB | Persistent data |
| Authentication | JWT and bcrypt | Signed tokens and password hashing |
| Realtime | Socket.IO | User notifications |
| Uploads | Multer, where needed | File uploads |
| API testing | Postman | Endpoint verification |

The brief does not specify JWT storage, token lifetime, refresh-token design, or a deployment provider. Decide these before implementation. Prefer secure HttpOnly cookies where compatible with the deployment and CSRF strategy; never commit secrets.

## Backend component boundaries

```text
backend/
  config/          # environment and database configuration
  models/          # Mongoose schemas
  routes/          # REST endpoint declarations
  controllers/     # request/response orchestration
  middleware/      # authentication, roles, validation, errors
  services/        # application and domain logic
  utils/           # shared helpers
  app.js           # Express app and middleware registration
  server.js        # database connection and server startup
```

Keep route handlers thin. Controllers delegate to services. Services enforce business rules and coordinate persistence. Middleware authenticates requests and checks role permissions before protected actions.

## Core domain modules

### Authentication and user management
- Register, login, logout, profile management, and password change.
- Hash passwords with bcrypt before persistence.
- Issue and validate signed JWTs.
- Protect frontend navigation for user experience, but always enforce authentication and authorization on the backend.
- Roles: Admin, Sales Manager, Sales Representative, Marketing Manager.

### Companies and accounts
CRUD/archive, search, filter, sort, and server-side pagination. Key attributes: name, website, industry, location, employee count, revenue, size, status, intent score, and timestamps.

### Contacts and leads
A company has multiple contacts. Leads reference a company and optionally a contact, and are assigned to sales representatives. Lead stages: New, Contacted, Qualified, Proposal, Negotiation, Converted, Lost.

### Website activity tracking
A separate demonstration ERP website emits activity events to the API. Capture event type, page, timestamp, session identifier, visitor/company association, and metadata. Use a simulated identity or explicit demo form association.

### Buying-intent scoring
Calculate scores on the backend from persisted activity events. Initial weights: homepage +5, product +10, pricing +20, brochure +15, contact form +30, repeated visits +10. Normalize the final score to a maximum of 100. Classify 0–39 as Low, 40–69 as Medium, and 70–100 as High. Make processing idempotent so retries do not score the same event twice.

### Campaigns
Define target-audience criteria, select matching companies, and track campaign status and performance. Core fields: name, description, target industry/location/minimum intent score, dates, status, creator. Email delivery and advertising integrations are not mandatory; engagement may be simulated.

### Analytics
Use MongoDB aggregation pipelines for metrics: companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate, and revenue pipeline. Respect role-based data visibility.

### Tasks and notifications
Tasks may reference a company or lead and are assigned to users. Task states: Pending, In Progress, Completed, Overdue. Persist notification history in MongoDB and deliver live updates through Socket.IO.

## Data model overview

| Collection | Key relationships / purpose |
|---|---|
| Users | Application identities and roles |
| Companies | Target business accounts |
| Contacts | References a Company |
| Leads | References Company, optional Contact, assigned User |
| Activities | Company or visitor association; event and session details |
| Campaigns | Campaign configuration and creator User |
| CampaignAccounts | Join records linking Campaigns and Companies |
| Tasks | Assignee User; optional Company and Lead |
| Notifications | Recipient User and notification metadata |

Use Mongoose references where appropriate, timestamps, validation, and indexes for commonly queried fields. Refine exact fields and indexes alongside query patterns.

## Request and event flows

### Authenticated REST request
1. React submits credentials to the authentication endpoint over HTTPS.
2. Express validates input and retrieves the user.
3. bcrypt compares the supplied password with the stored hash.
4. On success, the server issues a signed JWT using server-side secret configuration.
5. The client sends the token using the chosen secure transport on later protected requests.
6. Authentication middleware validates signature and claims; role middleware checks permission.
7. The controller calls a service, which reads or writes MongoDB.
8. The API returns an appropriate response. Invalid credentials or missing/invalid tokens return 401; insufficient permissions return 403.

### Activity and intent-scoring flow
1. The demo website sends an activity event to the API.
2. The backend validates and records it with an idempotency key or equivalent deduplication rule.
3. The scoring service applies the configured event weight.
4. The company score is normalized to 100 and its intent category is updated.
5. A high-intent event can create a persisted notification and emit a Socket.IO update.
6. The dashboard and account timeline read the updated records.

## API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login |
| GET | /api/users | Get users (authorized roles only) |
| GET, POST | /api/companies | List / create companies |
| GET, PUT, DELETE | /api/companies/:id | Read / update / delete company |
| GET, POST | /api/contacts | List / create contacts |
| GET, POST | /api/leads | List / create leads |
| PUT | /api/leads/:id | Update lead |
| GET, POST | /api/activities | List / record activities |
| GET, POST | /api/campaigns | List / create campaigns |
| GET, POST | /api/tasks | List / create tasks |
| GET | /api/notifications | Get notifications |
| GET | /api/analytics/dashboard | Dashboard analytics |

Additional update/delete endpoints, profile routes, password-change routes, and campaign details may be added as required. Every endpoint must define authentication, role access, validation, and error behavior.

## Security and reliability

- Use HTTPS in deployed environments.
- Hash passwords with bcrypt; never return hashes in API responses.
- Keep JWT signing secrets and database credentials in environment variables.
- Validate and sanitize request bodies, parameters, and query filters.
- Enforce authorization on the backend for every protected resource.
- Check ownership/assignment and tenant boundaries where applicable.
- Set token expiration and a deliberate logout/revocation strategy.
- Use secure cookie flags and CSRF protection if cookies carry authentication.
- Rate-limit sensitive endpoints such as login and registration.
- Centralize errors; do not expose stack traces or secrets to clients.
- Validate MongoDB ObjectIds and handle missing records.
- Use pagination and indexes for high-volume list queries.
- Make activity ingestion idempotent and scoring updates concurrency-safe.

## Optional AI extensions

After core workflows are stable, add AI-powered account summaries, an AI sales assistant, natural-language company search translated into validated filters, advanced intent scoring using recency/frequency/company size/conversion history, and AI campaign content generation. Isolate AI integrations behind services and apply authorization to retrieved data.

## Deployment view

Deploy the React client and Express API as separate or coordinated services. Configure MongoDB Atlas or equivalent managed MongoDB. Configure secrets through the hosting provider, enable HTTPS, and configure allowed origins and Socket.IO transport. The brief does not prescribe a hosting provider.
