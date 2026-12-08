# MarketPulse

**Build. Analyze. Prioritize. Convert.**

MarketPulse is a proposed B2B sales and marketing intelligence platform designed to help teams manage company accounts, contacts, leads, website activity, buying intent, marketing campaigns, follow-up tasks, notifications, and business analytics.

> **Project status:** Planning and architecture documentation. The repository currently contains a placeholder file and project documentation; the MarketPulse application itself has not yet been implemented. The architecture and implementation plan describe the intended design, not existing running features.

## Project overview

MarketPulse aims to support this end-to-end workflow:

1. Administrators manage platform users and potential customer companies.
2. Contacts are associated with companies.
3. Sales representatives manage leads and customer interactions.
4. A demonstration business website records visitor activities.
5. The backend calculates company buying-intent scores from recorded activities.
6. High-intent companies are prioritized for sales follow-up.
7. Marketing managers create campaigns and target companies using business attributes and intent scores.
8. Sales representatives manage follow-up tasks and receive notifications.
9. Managers monitor performance through analytics dashboards.

## Planned modules

| Module | Planned capabilities |
|---|---|
| Authentication and user management | Registration, login, password hashing, JWT authentication, role-based access |
| Company management | Company profiles, search, filters, sorting, pagination, account details |
| Contact management | Contacts associated with company accounts |
| Lead management | Lead assignment, pipeline stages, notes, and follow-ups |
| Website activity tracking | Capture activity from a demonstration ERP website |
| Buying-intent scoring | Backend scoring, intent classification, score breakdown, duplicate-event protection |
| Campaign management | Audience criteria, target accounts, campaign status, performance metrics |
| Analytics dashboard | Business KPIs and charts based on database records |
| Tasks and notifications | Assigned follow-ups, due dates, persisted notifications, real-time updates using Socket.IO |

### Buying-intent scoring rules

The initial scoring model specified for the project is:

| Website activity | Score |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visits | +10 |

The final score is normalized to a maximum of 100.

| Score range | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

Scoring must run on the backend, update the associated company, and prevent accidental duplicate event processing.

## Proposed technology stack

| Layer | Technology |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Routing | React Router |
| UI styling | Tailwind CSS or Bootstrap |
| API communication | Axios or Fetch |
| Backend | Node.js and Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT and bcrypt |
| Real-time notifications | Socket.IO |
| Charts | Recharts or Chart.js |
| API testing | Postman |

These are proposed technologies from the architecture plan. Exact versions, hosting provider, token storage strategy, and deployment configuration remain to be selected during implementation.

## Documentation

The project documentation is maintained in the `docs/` directory.

- [System architecture](docs/architecture.md) — proposed components, responsibilities, data model, API surface, security, and request flows.
- [Implementation plan](docs/implementation-plan.md) — phased development sequence, acceptance criteria, milestones, and risks.
- [High-level architecture diagrams](docs/high-level-architecture.md) — Mermaid system-context and entity-relationship diagrams.

## Planned backend structure

The backend is intended to follow a modular Express structure:

```text
backend/
├── config/          # Environment and database configuration
├── models/          # Mongoose schemas
├── controllers/     # Request/response handling
├── routes/          # REST API routes
├── middleware/      # Authentication, roles, validation, errors
├── services/        # Business and domain logic
├── utils/           # Shared helpers
├── app.js           # Express app configuration
└── server.js        # Database connection and server startup
```

The frontend will be a React application with reusable components, React Router navigation, validated forms, API integration, loading/error states, and responsive layouts. The final folder structure will be established during project setup.

## Database collections

The planned MongoDB collections are:

| Collection | Responsibility |
|---|---|
| Users | Application users and roles |
| Companies | Target business accounts |
| Contacts | People associated with companies |
| Leads | Potential sales opportunities |
| Activities | Website activity records |
| Campaigns | Marketing campaigns |
| CampaignAccounts | Companies associated with campaigns |
| Tasks | Follow-up tasks |
| Notifications | User notifications |

Schemas, references, validation rules, timestamps, and indexes will be defined before full backend development.

## Getting started

The application source code and runnable development scripts have not yet been added. Therefore, installation and run commands are not available yet.

Once implementation begins, setup instructions and a safe `.env.example` file will be added here. Do not commit database credentials, JWT secrets, API keys, passwords, or other sensitive configuration.

## Security and implementation notes

- Passwords must be hashed with bcrypt and never stored as plaintext.
- Protected APIs must validate JWTs and enforce role permissions on the backend.
- Secrets must be provided through environment variables.
- Request input must be validated on the server.
- Dashboard data must come from backend APIs and database records, not hardcoded totals.
- Activity ingestion and intent-score updates must be protected against duplicate processing.
- Visitor-to-company identification is simulated for this educational project; commercial-grade anonymous visitor identification or IP-based company enrichment is not included in the current scope.
- Email delivery and advertising integrations are not mandatory; campaign engagement may be simulated or recorded through the demonstration website.

## Development milestones

1. Requirement analysis, UI wireframes, database design, and ER diagram.
2. React application setup, navigation, layouts, and reusable components.
3. Express server, MongoDB connection, Mongoose schemas, and REST APIs.
4. Registration, login, JWT authentication, password hashing, and role-based access.
5. Contacts, leads, activity tracking, intent scoring, and campaign management.
6. Analytics dashboard, task management, and Socket.IO notifications.
7. API and frontend testing, bug fixing, deployment, and project demonstration.

See the [implementation plan](docs/implementation-plan.md) for detailed tasks and acceptance criteria.

## Testing expectations

The implementation should be tested for:

- Registration and login with valid and invalid information.
- Unauthorized API access and role-based permissions.
- Company, contact, lead, and campaign workflows.
- Activity recording, duplicate-event handling, and intent-score boundaries.
- Dashboard aggregation and access scoping.
- Task creation, assignment, completion, and notifications.
- Frontend handling of validation errors and failed API requests.

Postman will be used for backend API testing, alongside suitable frontend and backend tests.

## Project deliverables

The intended final submission includes:

- GitHub repository with frontend and backend source code.
- Project and architecture documentation.
- Database schema and relationship diagram.
- API documentation and Postman collection.
- Sample `.env.example` without secrets.
- Deployed application.
- Project presentation and demonstration video.

## Optional future enhancements

After the core application is complete, possible extensions include AI-powered company summaries, an AI sales assistant, natural-language company search, advanced intent scoring, and AI-assisted campaign generation.

---

**Project Name:** MarketPulse  
**Tagline:** Build. Analyze. Prioritize. Convert.
