# TrimURL API — High-Performance URL Shortening & Analytics Engine

[![Node.js Version](https://img.shields.io/badge/Node.js-18.x%20%7C%2020.x%20%7C%2022.x-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.18.2-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-Enabled-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)](LICENSE)

TrimURL is a production-grade, enterprise-ready RESTful backend engine designed for high-throughput link shortening, atomic click analytics, multi-session user authentication, and edge-native deployments on **Cloudflare Workers** and Node.js servers.

---

## Table of Contents

- [Overview & Key Features](#overview--key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Installation](#local-installation)
  - [Environment Variables](#environment-variables)
  - [Database Migrations](#database-migrations)
  - [Running the Server](#running-the-server)
- [API Reference](#api-reference)
  - [Public Redirection](#1-public-redirection)
  - [System Health & Monitoring](#2-system-health--monitoring)
  - [Authentication](#3-authentication)
  - [Link Management](#4-link-management)
  - [Super Admin](#5-super-admin)
- [Deployment](#deployment)
  - [Deploying to Cloudflare Workers](#deploying-to-cloudflare-workers)
  - [Deploying via Docker / Traditional Host](#deploying-via-docker--traditional-host)
- [Testing & Quality Verification](#testing--quality-verification)
- [Contributing](#contributing)
- [Authors & License](#authors--license)

---

## Overview & Key Features

- **Edge-Ready & Dual-Runtime**: Seamlessly runs both on persistent Node.js servers and globally distributed **Cloudflare Workers** (via Node.js isolate compatibility).
- **Clean Hexagonal Architecture**: Strict separation of concerns across Routes, Controllers, Business Services, Repository Contracts, and Data Access Layers.
- **Atomic Click Analytics**: High-concurrency link redirection with thread-safe atomic counter increments.
- **Robust Multi-Session Authentication**: JWT-based session verification with device-level token invalidation and password hashing via `bcryptjs`.
- **Database-Agnostic Core**: Centralized Dependency Injection (`container.js`) with PostgreSQL pool support, SSL auto-detection for serverless poolers (Supabase, Neon, Railway), and in-memory test doubles.
- **Automated Lifecycle Migrations**: Built-in transactional SQL migration runner with schema version tracking.
- **Ecosystem Integration**: Built-in transactional email dispatch via `freely-email` for user onboarding and password reset workflows.

---

## System Architecture

```text
               +--------------------------------------------------+
               |        Incoming HTTP Request / User Traffic      |
               +-------------------------+------------------------+
                                         |
                       +-----------------+-----------------+
                       |                                   |
                       v                                   v
             [Cloudflare Edge Worker]            [Node.js / Express Server]
             (worker.js + HTTP handler)          (app.js + listen)
                       |                                   |
                       +-----------------+-----------------+
                                         |
                                         v
                         +-------------------------------+
                         |      Global Middlewares       |
                         |   (CORS, Error, Auth, JSON)   |
                         +---------------+---------------+
                                         |
                                         v
                         +-------------------------------+
                         |          API Routers          |
                         |  (Auth, Links, Admin, Public) |
                         +---------------+---------------+
                                         |
                                         v
                         +-------------------------------+
                         |         Controllers           |
                         +---------------+---------------+
                                         |
                                         v
                         +-------------------------------+
                         |       Business Services       |
                         |    (AuthService, LinkService) |
                         +---------------+---------------+
                                         |
                                         v
                         +-------------------------------+
                         |      Repository Layer         |
                         | (PostgresUserRepository, etc) |
                         +---------------+---------------+
                                         |
                                         v
                         +-------------------------------+
                         |      PostgreSQL Database      |
                         |   (Tables: users, links, ...) |
                         +-------------------------------+
```

---

## Tech Stack

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Runtime** | Node.js (v18+) / Cloudflare Workers | Serverless V8 isolates & server runtime |
| **Framework** | Express.js (v4.18) | REST API routing and middleware pipeline |
| **Database** | PostgreSQL (`pg` pool) | Relational storage with connection pooling |
| **Authentication** | JWT (`jsonwebtoken`) + `bcryptjs` | Multi-device bearer token auth & salted hashing |
| **Edge Bridge** | Cloudflare `node:http` | `httpServerHandler` isolate compatibility |
| **Email Service** | `freely-email` | Transactional welcome and password reset emails |
| **Validation** | Custom domain validators | RFC-compliant URL and input sanitization |

---

## Repository Structure

```text
Shorten_Link/
├── config/                  # Configuration loaders (database, freelyEmail, ecosystem)
│   ├── database.js          # Dynamic PostgreSQL connection string & pool parser
│   └── freelyEmail.js       # Transactional email service configuration
├── controllers/             # Request handlers (input sanitization & response formatting)
│   ├── user-auth.js         # Authentication endpoints controller
│   └── linksModification.js # Link CRUD & analytics controller
├── db/                      # Database client & connection pool abstraction
│   └── postgres.js          # PostgreSQL pool instance, query runner & health checks
├── domain/                  # Pure enterprise domain entities (storage agnostic)
│   └── entities/            # User and Link domain entity models
├── errors/                  # Custom application errors (CustomError, DatabaseError)
├── middleware/              # Interceptors (JWT authentication, error handling, 404)
├── migrations/              # Versioned SQL migration scripts & migration runner
│   ├── 001_create_users_table.sql
│   ├── 002_create_user_tokens_table.sql
│   ├── 003_create_links_table.sql
│   ├── 004_create_click_analytics_table.sql
│   └── runner.js            # Automated migration execution engine
├── repositories/            # Agnostic repository contracts & Postgres implementations
│   ├── contracts/           # IUserRepository, ILinkRepository interfaces
│   └── postgres/            # Concrete PostgreSQL implementations
├── routes/                  # Express route definitions
│   ├── authRouter.js        # /api/v1/auth & /accounts endpoints
│   ├── linkRouter.js        # /api/v1/links & /user endpoints
│   ├── adminRouter.js       # /api/v1/admin/links protected endpoints
│   └── publicRouter.js      # Public root redirection route (/:urlId)
├── services/                # Core business logic (AuthService, LinkService)
├── template/                # Responsive HTML email templates
├── app.js                   # Express application setup, middleware chain & routes
├── container.js             # Central Dependency Injection (DI) registry
├── worker.js                # Cloudflare Worker edge entry point
├── wrangler.json            # Cloudflare Worker configuration & compatibility flags
├── wrangler.toml            # TOML fallback configuration for Wrangler CLI
└── package.json             # NPM dependencies, scripts, and overrides
```

---

## Getting Started

### Prerequisites

- **Node.js**: v18.0.0 or higher
- **NPM**: v9.0.0 or higher
- **PostgreSQL**: Local instance or hosted cloud instance (Supabase, Neon, Railway)

### Local Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Harshit107/trimUrl-backend.git
   cd trimUrl-backend
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```

### Environment Variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Configure the following variables:

| Variable | Required | Description | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | Optional | Port for local Node.js server | `3000` |
| `DATABASE_URL` | **Yes** | PostgreSQL connection URL | `postgresql://user:pass@ep-xyz.neon.tech/dbname?sslmode=require` |
| `JWT_SECRET` | **Yes** | Secret used to sign JSON Web Tokens | `your_super_secret_jwt_key` |
| `ADMIN_API_KEY` | **Yes** | Secret key for super admin endpoints | `your_admin_secret_key` |
| `ADMIN_EMAIL` | Optional | Default admin notification email | `admin@example.com` |
| `ADMIN_USER_ID` | Optional | Pre-configured admin UUID | `4a0dbecf-c646-44e7-92b9-559a6f878a8c` |
| `NODE_ENV` | Optional | Environment mode (`development` / `production`) | `development` |

### Database Migrations

Apply all version-controlled SQL migrations:

```bash
# Apply pending schema migrations
npm run db:migrate

# Roll back the most recently applied migration
npm run db:rollback
```

### Running the Server

```bash
# Start in development mode (with hot-reload)
npm run dev

# Start in production mode
npm start
```

---

## API Reference

### 1. Public Redirection

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/:urlId` | None | Resolves short URL ID, atomically increments click count, and issues a `302 Found` redirect. |

### 2. System Health & Monitoring

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | None | Performs live PostgreSQL ping and returns connectivity status. |
| `GET` | `/startserver` | None | Server maintainer wake-up / uptime ping endpoint. |
| `GET` | `/checkserver` | None | Alias for server health verification. |

### 3. Authentication

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | None | Registers a new user account and dispatches a welcome email. |
| `POST` | `/api/v1/auth/login` | None | Authenticates user credentials and issues a JWT Bearer token. |
| `GET` | `/api/v1/auth/profile` | Bearer | Returns the authenticated user's profile details. |
| `GET` | `/api/v1/auth/dashboard` | Bearer | Returns aggregated account metrics and shortened links summary. |
| `GET` | `/api/v1/auth/logout` | Bearer | Invalidates the current session token. |
| `GET` | `/api/v1/auth/logout/all` | Bearer | Invalidates all active session tokens across all devices. |
| `POST` | `/api/v1/auth/forget/password`| None | Dispatches a temporary password reset email. |
| `POST` | `/api/v1/auth/update/password`| Bearer | Updates password for the authenticated account. |

### 4. Link Management

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/links` | Bearer | Lists all shortened links created by the authenticated user. |
| `POST` | `/api/v1/links` | Bearer | Creates a new shortened URL with optional custom alias. |
| `PATCH` | `/api/v1/links/:id` | Bearer | Updates the target destination URL or title for an existing link. |
| `DELETE` | `/api/v1/links/:id` | Bearer | Deletes a shortened URL owned by the authenticated user. |

### 5. Super Admin

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/admin/links` | `x-api-key` | System-wide link inspection across all registered users. |
| `PATCH`| `/api/v1/admin/links/:id`| `x-api-key` | Super admin modification of any existing link. |
| `DELETE`| `/api/v1/admin/links/:id`| `x-api-key` | Super admin removal of any existing link. |

---

## Deployment

### Deploying to Cloudflare Workers

This repository is pre-configured for automated Git deployments on **Cloudflare Workers**.

1. Connect this repository to your Cloudflare account under **Workers & Pages**.
2. **Build Settings:**
   - **Root directory**: `Shorten_Link` (or `/` if deploying standalone repo)
   - **Deploy command**: `npx wrangler deploy worker.js`
3. **Environment Variables**: Add `DATABASE_URL`, `JWT_SECRET`, and `ADMIN_API_KEY` under Cloudflare **Settings > Variables & Secrets**.
4. Every push to `main` or `master` automatically triggers a zero-downtime deployment.

### Deploying via Docker / Traditional Host

```bash
# Build the container
docker build -t trimurl-backend .

# Run the container
docker run -p 3000:3000 --env-file .env trimurl-backend
```

---

## Testing & Quality Verification

Run the comprehensive unit, repository, and integration test suites:

```bash
# Run all test suites
npm test

# Run live endpoint verification
node verify_endpoints.js
```

---

## Contributing

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes using Conventional Commits (`git commit -m 'feat: add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

---

## Authors & License

- **Authors**: Harshit Keshari ([@Harshit107](https://github.com/Harshit107)) & Atul Pradhan ([@atulPradhan31](https://github.com/atulPradhan31))
- **License**: Licensed under the [ISC License](LICENSE).
