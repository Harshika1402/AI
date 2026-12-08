# MarketPulse — Implementation Plan

> **Status:** Proposed delivery plan based on the project brief. The repository currently contains no MarketPulse implementation. Tasks below are recommended work, not completed work.

## Goals

Deliver an educational B2B sales and marketing intelligence platform using the MERN stack. Build in small vertical slices, keep business logic on the backend, and validate each module before moving forward.

## Phase 0 — Repository and project setup

**Work**
- Confirm application repository structure and team ownership.
- Create frontend and backend application folders.
- Initialize React and Express applications.
- Add formatting and linting conventions, plus a `.gitignore` file.
- Add `.env.example` with variable names only; do not commit secrets.
- Establish development scripts and README setup instructions.

**Acceptance criteria**
- Frontend and backend start locally.
- Express health endpoint responds.
- MongoDB connection is configurable via environment variables.
- No credentials or API keys are committed.

## Phase 1 — Requirements, UI planning, and data design

**Work**
- Confirm user journeys for Admin, Sales Manager, Sales Representative, and Marketing Manager.
- Create wireframes for login, dashboard, companies, company details, contacts, leads, campaigns, tasks, notifications, profile, and user management.
- Design Mongoose schemas for Users, Companies, Contacts, Leads, Activities, Campaigns, CampaignAccounts, Tasks, and Notifications.
- Define references, validation rules, timestamps, and indexes.
- Define the role-permission matrix and API response/error conventions.

**Acceptance criteria**
- Reviewed wireframes and navigation map exist.
- Database/ER design is documented.
- Every protected feature has a documented role rule.
- API contracts are agreed before UI/backend integration.

## Phase 2 — Frontend foundation

**Work**
- Build reusable app shell, navigation, page layout, buttons, forms, tables, dialogs, and feedback components.
- Configure React Router.
- Add responsive styling with Tailwind CSS or Bootstrap.
- Add API client configuration and shared loading/error handling.
- Implement route guards for navigation UX.

**Acceptance criteria**
- Responsive shell and route navigation work.
- Reusable components are demonstrated on at least one CRUD page.
- Loading, empty, success, and failure states are handled.
- Backend remains the authority for access control.

## Phase 3 — Backend foundation and persistence

**Work**
- Configure Express, Mongoose, environment loading, and database connection.
- Implement model, route, controller, service, and middleware boundaries.
- Add request validation, centralized error handling, and a health endpoint.
- Implement initial CRUD endpoints and pagination conventions.

**Acceptance criteria**
- Server starts and connects to configured MongoDB.
- Invalid input and invalid ObjectIds return controlled errors.
- CRUD endpoints are testable through Postman.
- Business logic is not embedded directly in route declarations.

## Phase 4 — Authentication and role authorization

**Work**
- Implement registration, login, logout, profile, and password change.
- Hash passwords with bcrypt.
- Issue and verify signed JWTs; define expiry and client transport/storage strategy.
- Implement authentication middleware and role-based authorization.
- Protect frontend routes for navigation UX and backend resources for security.
- Add rate limiting and safe authentication error responses.

**Acceptance criteria**
- Valid registration and login work; invalid credentials are rejected.
- Passwords are stored only as hashes.
- Missing, invalid, and expired tokens cannot access protected APIs.
- Users with insufficient permissions receive 403.
- Logout behavior matches the documented token/cookie strategy.

## Phase 5 — Companies, contacts, and leads

**Work**
- Implement company CRUD, archive, search, filters, sort, and server-side pagination.
- Implement contacts linked to companies.
- Implement leads linked to companies and optional contacts.
- Support lead assignment, notes, status transitions, and follow-up scheduling.
- Restrict records based on role and assignment rules.

**Acceptance criteria**
- Company records persist and appear in lists after creation.
- Search/filter/sort/pagination operate on backend data.
- Company details show related contacts and leads.
- Sales representatives see assigned work; managers see permitted team data.
- Lead status supports New, Contacted, Qualified, Proposal, Negotiation, Converted, and Lost.

## Phase 6 — Visitor activity tracking and intent scoring

**Work**
- Build the demonstration ERP website with homepage, product, pricing, about, contact, and brochure pages.
- Add activity instrumentation and POST activity endpoint.
- Use a demo form or simulated company identity to associate visitor activity.
- Persist event type, page, timestamp, session ID, association, and metadata.
- Implement an idempotent backend scoring service.
- Normalize scores to 100 and classify Low, Medium, and High intent.

**Acceptance criteria**
- Tracked page views and actions create activity records.
- Duplicate event submissions do not double-score.
- Weights match the brief: homepage +5, product +10, pricing +20, brochure +15, contact form +30, repeated visits +10.
- Scores are capped at 100 and classifications use 0–39, 40–69, and 70–100.
- Company timeline displays activities and score breakdown.

## Phase 7 — Campaign management

**Work**
- Create, edit, archive, and list campaigns.
- Implement target-audience filters for industry, location, minimum intent score, and company size.
- Persist campaign-to-company links using CampaignAccounts.
- Track campaign status and engagement/performance metrics.
- Simulate engagement where external delivery integrations are not implemented.

**Acceptance criteria**
- Campaign audience selection returns companies matching configured criteria.
- Campaign detail view lists selected companies.
- Campaign status and basic performance data persist.
- Targeted companies, enquiries, converted leads, and conversion rate can be reported.

## Phase 8 — Analytics dashboard

**Work**
- Implement MongoDB aggregation pipelines for required metrics and charts.
- Build dashboard cards and charts in React.
- Scope dashboard data by the authenticated user's permissions.
- Refresh metrics after relevant mutations.

**Acceptance criteria**
- Dashboard values derive from database records, not hardcoded totals.
- Required metrics and charts are represented.
- Users only see data their roles permit.
- Changes to underlying data are reflected after refresh.

## Phase 9 — Tasks and real-time notifications

**Work**
- Implement task creation, assignment, association to companies/leads, due dates, and status updates.
- Implement notification persistence.
- Add Socket.IO authentication and per-user notification delivery.
- Generate notifications for high-intent companies, lead assignment/status changes, due tasks, and campaign targets.

**Acceptance criteria**
- Users can view pending, in-progress, completed, and overdue tasks.
- Notification history survives page reloads.
- Relevant users receive real-time events.
- Socket connections are authenticated and scoped to the correct user.

## Phase 10 — Testing, deployment, and handover

**Work**
- Test registration/login, invalid credentials, protected routes, role permissions, and logout.
- Test CRUD and relationships for companies, contacts, leads, campaigns, tasks, and notifications.
- Test duplicate activity handling and intent-score boundaries.
- Test analytics access scoping and responsive UI.
- Fix defects, document setup/API contracts, deploy, and prepare a demo walkthrough.

**Acceptance criteria**
- Postman collection covers primary APIs.
- Tests cover happy paths, validation failures, unauthorized access, and not-found cases.
- `.env.example` is complete and contains no secrets.
- README includes local setup, environment configuration, and run commands.
- Deployed application and demo walkthrough are available.

## Suggested milestones

| Milestone | Scope | Deliverable |
|---|---|---|
| 1 | Requirements and planning | Wireframes, role matrix, database/ER design |
| 2 | Frontend foundation | Responsive React shell and core layouts |
| 3 | Backend foundation | Express, MongoDB, models, REST CRUD |
| 4 | Authentication | JWT, bcrypt, protected APIs, role checks |
| 5 | Core business workflow | Companies, contacts, leads, activity tracking, scoring, campaigns |
| 6 | Operational insights | Analytics, tasks, Socket.IO notifications |
| 7 | Release readiness | Testing, deployment, README, demo |

## Risks and decisions to resolve early

| Risk / open decision | Recommended action |
|---|---|
| JWT storage and refresh behavior are not specified | Decide token expiry, transport, refresh, logout/revocation, and CSRF strategy before implementation |
| Visitor-to-company association is not commercially resolved | Use simulated identity or explicit demo association; do not build IP-based enrichment |
| Scoring can be duplicated by retries | Add event idempotency and test concurrent submissions |
| Role rules can leak records | Define a permission matrix and enforce resource-level checks in backend services |
| Dashboard queries may become expensive | Add indexes and use aggregation pipelines with scoped filters |
| AI extensions can expand scope | Defer until mandatory workflows are complete |

## Definition of done

A module is done only when its UI, backend API, persistence, validation, authorization, loading/error states, and relevant tests work together. Update documentation to describe verified implementation after each phase; until then, this plan remains a target design.
