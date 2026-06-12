# WealthWise - Personal Finance Manager

[![Node.js](https://img.shields.io/badge/Node.js-18-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![npm](https://img.shields.io/badge/npm-10-CB3837?logo=npm&logoColor=white)](https://npmjs.com/)
[![Turborepo](https://img.shields.io/badge/Turborepo-2-ef4444?logo=turborepo&logoColor=white)](https://turbo.build/)
[![Prettier](https://img.shields.io/badge/Prettier-3-f7b93e?logo=prettier&logoColor=black)](https://prettier.io/)
[![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06b6d4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Radix UI](https://img.shields.io/badge/Radix_UI-1.0-161618?logo=radixui&logoColor=white)](https://www.radix.dev/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-ef4444?logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![React Hook Form](https://img.shields.io/badge/React_Hook_Form-7-EC5990?logo=reacthookform&logoColor=white)](https://react-hook-form.com/)
[![NextAuth.js](https://img.shields.io/badge/NextAuth.js-4-b364e4?logo=auth0&logoColor=white)](https://next-auth.js.org/)
[![Recharts](https://img.shields.io/badge/Recharts-2.12-22b5bf)](https://recharts.org/)
[![Lucide](https://img.shields.io/badge/Lucide_Icons-0.408-f56565)](https://lucide.dev/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Zod](https://img.shields.io/badge/Zod-3.23-3068b7?logo=zod&logoColor=white)](https://zod.dev/)
[![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/Swagger-OpenAPI_3-85ea2d?logo=swagger&logoColor=black)](https://swagger.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-47a248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Mongoose](https://img.shields.io/badge/Mongoose-8-880000?logo=mongoose&logoColor=white)](https://mongoosejs.com/)
[![Vitest](https://img.shields.io/badge/Vitest-2-6e9f18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

A full-stack personal finance application built with a **Turborepo monorepo**, featuring an **Express REST API**, a **Next.js 14** frontend, and **shared Zod schemas** for end-to-end type safety. Track accounts, transactions, categories, budgets, goals, recurring bills, and analytics with a responsive interface, CSV import, and polished dashboard workflows.

WealthWise also features an **In-App AI Advisor** powered by Google Gemini grounded on live financial context, a comprehensive REST API with **Swagger UI**, and interactive analytics charts — all containerized with **Docker**.

---

## Table of Contents

- [High-Level Architecture](#high-level-architecture)
- [Features](#features)
- [User Interface](#user-interface)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Clone and install](#1-clone-and-install)
  - [2. Configure environment](#2-configure-environment)
  - [3. Start MongoDB](#3-start-mongodb)
  - [4. Seed default data](#4-seed-default-data)
  - [5. Start development](#5-start-development)
- [Scripts](#scripts)
- [Testing](#testing)
- [API Documentation](#api-documentation)
  - [Endpoints](#endpoints)
  - [Request Lifecycle](#request-lifecycle)
- [Database Schema](#database-schema)
- [Authentication Flow](#authentication-flow)
- [Docker Deployment](#docker-deployment)
- [Tech Stack](#tech-stack)
- [License](#license)
- [Author](#author)

---

## High-Level Architecture

```mermaid
graph TB
    subgraph Monorepo["Turborepo Monorepo"]
        direction TB

        subgraph Frontend["apps/web - Next.js 14"]
            UI["React UI<br/>Tailwind + shadcn/ui"]
            RQ["TanStack Query"]
            NA["NextAuth.js"]
            RHF["React Hook Form + Zod"]
            AdvisorUI["AI Advisor + Categories pages"]
        end

        subgraph Backend["apps/api - Express 4"]
            Routes["Routes + Swagger"]
            MW["Middleware<br/>Auth · Validate · Rate Limit"]
            Services["Services"]
            AdvisorService["Advisor Service<br/>context + action execution"]
            Models["Mongoose Models"]
        end

        subgraph Shared["packages/shared-types"]
            Schemas["Zod Schemas"]
            Types["Inferred TS Types"]
        end
    end

    DB[(MongoDB 7)]
    Gemini["Gemini API"]

    UI --> RQ
    AdvisorUI --> RQ
    RQ -->|"HTTP REST"| Routes
    NA -->|"Bearer Token"| MW
    RHF -.->|"validates forms"| Schemas
    Routes --> MW --> Services --> Models --> DB
    MW --> AdvisorService
    AdvisorService --> Models
    AdvisorService --> Gemini
    MW -.->|"validates input"| Schemas
    Schemas --> Types

    style Frontend fill:#0f172a,stroke:#6366f1,color:#e2e8f0
    style Backend fill:#0f172a,stroke:#10b981,color:#e2e8f0
    style Shared fill:#0f172a,stroke:#f59e0b,color:#e2e8f0
    style DB fill:#0f172a,stroke:#47a248,color:#e2e8f0
    style Gemini fill:#0f172a,stroke:#4285f4,color:#e2e8f0
```

---

## Features

- **Multi-account tracking** — checking, savings, credit cards, cash, investments
- **Transaction management** — CRUD, filtering, sorting, text search, CSV import with duplicate detection
- **Categories workspace** — dedicated category page with search, filters, usage insights, safe delete warnings, and reusable create/edit dialogs
- **Budget alerts** — per-category budgets with configurable thresholds and spending progress
- **Financial goals** — target amounts, deadlines, fund contributions, completion tracking
- **Recurring rules** — daily, weekly, biweekly, monthly, yearly schedules with upcoming bills view
- **Analytics dashboard** — 8 charts: spending by category, income vs. expense, cash flow, savings rate, net worth, cumulative savings, category breakdown over time, spending by day of week
- **7 dashboard widgets** — net worth, monthly snapshot, recent transactions, budget health, spending donut, upcoming bills, goal progress
- **Appearance settings** — theme mode plus saved reduced-motion and high-contrast preferences
- **Responsive** — mobile sidebar, adaptive layouts, touch-friendly
- **Type-safe contracts** — Zod schemas shared between frontend and backend
- **Interactive API docs** — Swagger UI at `/api/docs`
- **In-app AI Advisor** — Gemini-backed chat grounded on live accounts, transactions, categories, budgets, goals, recurring rules, and real frontend workflow knowledge

---

## User Interface

### 1. Landing Page

<p align="center">
    <img src="images/landing.png" width="100%" />
</p>

### 2. Dashboard

<p align="center">
    <img src="images/dashboard.png" width="100%" />
</p>

### 3. Transactions

<p align="center">
    <img src="images/transactions.png" width="100%" />
</p>

### 4. Budgets

<p align="center">
    <img src="images/budgets.png" width="100%" />
</p>

### 5. Goals

<p align="center">
    <img src="images/goals.png" width="100%" />
</p>

### 6. Accounts

<p align="center">
    <img src="images/accounts.png" width="100%" />
</p>

### 7. Recurring

<p align="center">
    <img src="images/recurring.png" width="100%" />
</p>

### 8. Analytics

<p align="center">
    <img src="images/analytics.png" width="100%" />
</p>

### 9. Categories

<p align="center">
    <img src="images/categories.png" width="100%" />
</p>

### 10. AI Advisor

<p align="center">
    <img src="images/ai.png" width="100%" />
</p>

### 11. Settings

<p align="center">
    <img src="images/settings.png" width="100%" />
</p>

---

## Project Structure

```
wealthwise/
├── apps/
│   ├── api/                    # Express REST API
│   │   ├── src/
│   │   │   ├── config/         # Database, env validation, Swagger
│   │   │   ├── controllers/    # Route handlers
│   │   │   ├── middleware/     # Auth, CORS, validation, error handling, rate limiting
│   │   │   ├── models/         # Mongoose schemas (7 models)
│   │   │   ├── routes/         # Express routers with Swagger JSDoc
│   │   │   ├── seeds/          # Default categories + demo data
│   │   │   ├── services/       # Business logic layer
│   │   │   ├── utils/          # ApiError, async handler, pagination
│   │   │   └── __tests__/      # Vitest + mongodb-memory-server
│   │   └── package.json
│   │
│   └── web/                    # Next.js 14 frontend
│       ├── src/
│       │   ├── app/            # App Router pages
│       │   │   ├── (auth)/     # Login, Register
│       │   │   ├── (dashboard)/ # All authenticated pages
│       │   │   ├── (legal)/    # Terms, Privacy
│       │   │   └── api/auth/   # NextAuth route handler
│       │   ├── components/
│       │   │   ├── analytics/  # 8 chart components (Recharts)
│       │   │   ├── advisor/    # AI Advisor chat, suggestions, action cards
│       │   │   ├── budgets/    # Budget cards and forms
│       │   │   ├── categories/ # Category cards, sections, dialogs
│       │   │   ├── dashboard/  # 7 dashboard widgets
│       │   │   ├── goals/      # Goal cards and forms
│       │   │   ├── layout/     # Sidebar, topnav, mobile nav, search
│       │   │   ├── settings/   # Appearance settings and related panels
│       │   │   ├── shared/     # Pickers, currency display, empty state
│       │   │   ├── transactions/ # Table, forms, CSV wizard, filters
│       │   │   └── ui/         # shadcn/ui primitives (20+ components)
│       │   ├── hooks/          # TanStack Query hooks per entity
│       │   ├── lib/            # Auth config, API client, utils, constants
│       │   ├── providers/      # Query, Auth, Theme, UI preference providers
│       │   └── __tests__/      # Vitest + jsdom
│       └── package.json
│
├── packages/
│   └── shared-types/           # Zod schemas + inferred TypeScript types
│       ├── src/
│       │   ├── schemas/        # 8 schema files, including advisor contracts
│       │   ├── types/          # Inferred TS types + API wrappers
│       │   └── __tests__/      # Schema validation tests
│       └── package.json
│
├── nginx/                      # Production reverse proxy config
├── docker-compose.yml          # Development: MongoDB + API + Web (hot-reload)
├── docker-compose.prod.yml     # Production: multi-stage Dockerfiles + Nginx
├── turbo.json                  # Turborepo pipeline configuration
├── .prettierrc                 # Prettier + Tailwind plugin config
└── package.json                # Root workspace config
```

---

## Getting Started

### Prerequisites

- **Node.js** >= 18.0.0
- **npm** >= 10.0.0
- **MongoDB** 7+ (local or Docker)

### 1. Clone and install

```bash
git clone https://github.com/En-avii/WealthWise-Finance-Tracker.git
cd WealthWise-Finance-Tracker
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/wealthwise

# Auth - generate with: openssl rand -base64 32
JWT_SECRET=your-jwt-secret-min-32-chars
JWT_REFRESH_SECRET=your-refresh-secret-min-32-chars
NEXTAUTH_SECRET=your-nextauth-secret-min-32-chars
NEXTAUTH_URL=http://localhost:3000

# API
API_PORT=4000
API_URL=http://localhost:4000
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
GOOGLE_AI_API_KEY=your-google-ai-api-key
GEMINI_MODEL=gemini-2.5-flash
```

### 3. Start MongoDB

**Option A — Docker:**
```bash
docker compose up mongodb -d
```

**Option B — Local install:**
```bash
mongod --dbpath /data/db
```

### 4. Seed default data

```bash
npm run db:seed          # Default categories only
npm run db:seed -- demo  # Full demo dataset
```

### 5. Start development

```bash
npm run dev
```

This starts all services in parallel via Turborepo:
- **Web** → http://localhost:3000
- **API** → http://localhost:4000
- **Swagger** → http://localhost:4000/api/docs

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start all apps in development mode |
| `npm run build` | Build all packages |
| `npm run test` | Run all test suites |
| `npm run lint` | Type-check all packages |
| `npm run format` | Format all files with Prettier |
| `npm run db:seed` | Seed default categories |
| `npm run clean` | Remove build artifacts and caches |

---

## Testing

The project has tests across all packages:

| Package | Framework | Environment |
|---------|-----------|-------------|
| `apps/api` | Vitest + mongodb-memory-server | Node |
| `apps/web` | Vitest | jsdom |
| `packages/shared-types` | Vitest | Node |

```bash
# Run all tests
npm run test

# Run tests for a specific package
npx turbo test --filter=@wealthwise/api
npx turbo test --filter=@wealthwise/web
npx turbo test --filter=@wealthwise/shared-types
```

**API tests** use an in-memory MongoDB instance — no external database required. They cover all services, middleware, utility classes, and validation logic.

**Shared-types tests** validate every Zod schema against valid inputs, invalid inputs, edge cases, enum boundaries, and optional field behavior.

---

## API Documentation

Interactive Swagger UI is available at **http://localhost:4000/api/docs** when the API is running.

**Base URL:** `/api/v1`

### Endpoints

| Group | Endpoints | Auth |
|-------|-----------|------|
| Auth | `POST /auth/register`, `/login`, `/refresh`, `GET/PATCH/DELETE /auth/me` | Public (register, login, refresh) |
| Accounts | `GET/POST /accounts`, `GET/PATCH/DELETE /accounts/:id` | Bearer |
| Transactions | `GET/POST /transactions`, `GET/PATCH/DELETE /transactions/:id`, `POST /import`, `GET /search` | Bearer |
| Categories | `GET/POST /categories`, `PATCH/DELETE /categories/:id` | Bearer |
| Budgets | `GET/POST /budgets`, `PATCH/DELETE /budgets/:id`, `GET /summary` | Bearer |
| Goals | `GET/POST /goals`, `PATCH/DELETE /goals/:id`, `POST /goals/:id/add-funds` | Bearer |
| Recurring | `GET/POST /recurring`, `PATCH/DELETE /recurring/:id`, `GET /upcoming` | Bearer |
| Analytics | `GET /spending-by-category`, `/income-vs-expense`, `/monthly-summary`, `/trends`, `/net-worth`, `/spending-by-day-of-week`, `/category-monthly-breakdown` | Bearer |
| Advisor | `POST /advisor/chat` | Bearer |

**Error response shape:**

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": { "email": ["Invalid email format"] }
  }
}
```

### Request Lifecycle

```mermaid
sequenceDiagram
    participant C as Browser
    participant NA as NextAuth.js
    participant AC as API Client
    participant API as Express API
    participant DB as MongoDB

    C->>NA: getSession()
    NA-->>C: { accessToken, user }
    C->>AC: useQuery / useMutation
    AC->>API: GET /api/v1/resource<br/>Authorization: Bearer token
    API->>API: Auth middleware (verify JWT)
    API->>API: Validate middleware (Zod)
    API->>DB: Mongoose query (filtered by userId)
    DB-->>API: Document(s)
    API-->>AC: { success: true, data }
    AC-->>C: Cache + render
```

---

## Database Schema

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : owns
    USER ||--o{ TRANSACTION : owns
    USER ||--o{ CATEGORY : creates
    USER ||--o{ BUDGET : sets
    USER ||--o{ GOAL : tracks
    USER ||--o{ RECURRING_RULE : defines

    ACCOUNT ||--o{ TRANSACTION : contains
    CATEGORY ||--o{ TRANSACTION : categorizes
    CATEGORY ||--o{ BUDGET : limits
    ACCOUNT ||--o{ RECURRING_RULE : charges
    CATEGORY ||--o{ RECURRING_RULE : categorizes

    USER { string email UK }
    ACCOUNT { enum type string name }
    TRANSACTION { enum type number amount date date }
    CATEGORY { enum type string icon string color }
    BUDGET { enum period number amount }
    GOAL { number targetAmount number currentAmount }
    RECURRING_RULE { enum frequency date nextDueDate }
```

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant WEB as Next.js
    participant NA as NextAuth.js
    participant API as Express API
    participant DB as MongoDB

    U->>WEB: Submit login form
    WEB->>NA: signIn("credentials")
    NA->>API: POST /api/v1/auth/login
    API->>DB: Find user by email
    DB-->>API: User document
    API->>API: Verify bcrypt hash
    API->>API: Sign JWT (15m) + Refresh (7d)
    API-->>NA: { user, accessToken, refreshToken }
    NA->>NA: Store tokens in JWT cookie
    NA-->>WEB: Session ready
    WEB->>WEB: Redirect to /dashboard
```

---

## Docker Deployment

### Development

```bash
docker compose up
```

Starts MongoDB, API, and Web with hot-reload and volume mounts.

### Production

```bash
docker compose -f docker-compose.prod.yml up -d
```

```mermaid
graph TD
    CLIENT([Browser]) -- ":80" --> NGINX["Nginx<br/><i>gzip · proxy</i>"]
    NGINX -- "/api/*" --> API["API :4000"]
    NGINX -- "/*" --> WEB["Web :3000"]
    API --> DB[(MongoDB :27017)]

    subgraph Docker["Docker Network"]
        NGINX
        API
        WEB
        DB
    end

    style CLIENT fill:#6366f1,stroke:#000,color:#fff
    style NGINX fill:#009639,stroke:#000,color:#fff
    style API fill:#10b981,stroke:#000,color:#fff
    style WEB fill:#0f172a,stroke:#6366f1,color:#e2e8f0
    style DB fill:#47a248,stroke:#000,color:#fff
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Monorepo** | Turborepo, npm workspaces |
| **Frontend** | Next.js 14 (App Router), React 18, Tailwind CSS 3.4 |
| **UI Components** | shadcn/ui (Radix UI primitives), Lucide icons |
| **Charts** | Recharts |
| **Client State** | TanStack Query 5, React Hook Form, Zod |
| **Auth (Client)** | NextAuth.js 4 (JWT strategy, CredentialsProvider) |
| **Backend** | Express 4, TypeScript |
| **Auth (Server)** | JWT (access + refresh tokens), bcryptjs |
| **Database** | MongoDB 7, Mongoose 8 |
| **Validation** | Zod (shared between frontend and backend) |
| **API Docs** | Swagger UI + swagger-jsdoc (OpenAPI 3) |
| **Testing** | Vitest, mongodb-memory-server, Testing Library |
| **Formatting** | Prettier + prettier-plugin-tailwindcss |
| **In-App AI** | Gemini via Google Generative Language API |
| **Deployment** | Docker Compose, Nginx reverse proxy |

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Author

**Abhishek** — Electronics and Communication Engineering, IIIT Manipur

- 🌐 Portfolio: [abhixhek.vercel.app](https://abhixhek.vercel.app)
- 💻 GitHub: [github.com/En-avii](https://github.com/En-avii)
- 🔗 LinkedIn: [linkedin.com/in/abhixh3k](https://linkedin.com/in/abhixh3k)

---

> Built with ❤️ to demonstrate full-stack engineering, AI integration, and production-ready architecture.
