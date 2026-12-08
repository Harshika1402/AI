# MarketPulse — High-Level Architecture Diagram

This document provides the high-level system view for the proposed MarketPulse MERN application.

## System context

```mermaid
flowchart TB
  subgraph People[Platform users]
    A[Admin]
    SM[Sales Manager]
    SR[Sales Representative]
    MM[Marketing Manager]
  end
  subgraph Web[Client applications]
    UI[React dashboard]
    DEMO[Demonstration ERP website]
  end
  subgraph Server[Node.js and Express backend]
    API[REST API]
    AUTH[JWT authentication]
    RBAC[Role authorization]
    DOMAIN[Domain services]
    SCORE[Intent scoring]
    ANALYTICS[Analytics]
    SOCKET[Socket.IO]
  end
  DB[(MongoDB)]
  LLM[Optional LLM integration]
  A --> UI
  SM --> UI
  SR --> UI
  MM --> UI
  UI -->|HTTPS requests| API
  DEMO -->|Activity events| API
  API --> AUTH --> RBAC --> DOMAIN
  DOMAIN --> DB
  DOMAIN --> SCORE
  SCORE --> DB
  DOMAIN --> ANALYTICS
  ANALYTICS --> DB
  UI <-->|Live user notifications| SOCKET
  SOCKET <--> DB
  DOMAIN -. Optional AI features .-> LLM
```

## Core business-data relationships

```mermaid
erDiagram
  USERS ||--o{ LEADS : assigned_to
  USERS ||--o{ CAMPAIGNS : creates
  USERS ||--o{ TASKS : assigned_to
  USERS ||--o{ NOTIFICATIONS : receives
  COMPANIES ||--o{ CONTACTS : has
  COMPANIES ||--o{ LEADS : has
  CONTACTS o|--o{ LEADS : associated_with
  COMPANIES ||--o{ ACTIVITIES : records
  CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
  COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
  COMPANIES o|--o{ TASKS : related_to
  LEADS o|--o{ TASKS : related_to
```

## Main data flow

1. Users authenticate through the React client and access role-permitted screens.
2. The React client calls protected Express REST endpoints.
3. Express middleware validates JWT identity and role permissions before domain services run.
4. Domain services read and write MongoDB collections.
5. The demonstration website submits visitor activities; backend scoring updates company intent.
6. Campaigns use company attributes and intent scores to select target accounts.
7. Analytics aggregates persisted records for dashboards.
8. Socket.IO delivers user-specific notifications while MongoDB preserves notification history.

## Scope notes

- This is a proposed architecture derived from the MarketPulse project brief, not a diagram of existing repository code.
- The core application is a modular monolith; microservices are not required for the educational scope.
- Anonymous visitor-to-company enrichment is not included; use simulated identity or an explicit demonstration form.
- AI features are optional extensions after mandatory platform workflows are complete.
