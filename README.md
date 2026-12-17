# Expense Tracker API

A lightweight, stateless REST API for tracking personal expenses. Built with Node.js and Express, it features JWT-based authentication, per-user data isolation, and Zod-powered request validation.

## Table of Contents

- [System Architecture](#system-architecture)
- [Request Lifecycle](#request-lifecycle)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Data Models](#data-models)
- [Authentication Flow](#authentication-flow)

## System Architecture

```mermaid
graph TB
    Client["Client<br/>(HTTP Consumer)"]

    subgraph API ["Express Application"]
        direction TB
        MW_CORS["CORS Middleware"]
        MW_JSON["JSON Body Parser"]
        MW_LOG["Logger Middleware"]

        subgraph Routes ["Route Layer"]
            AUTH_R["/api/auth"]
            EXP_R["/api/expenses"]
        end

        MW_AUTH["Auth Middleware<br/>(JWT Verification)"]

        subgraph Handlers ["Route Handlers"]
            H_REG["POST /register"]
            H_LOG["POST /login"]
            H_GET["GET /"]
            H_POST["POST /"]
            H_PUT["PUT /:id"]
            H_DEL["DELETE /:id"]
        end
    end

    subgraph Storage ["In-Memory Storage"]
        USERS["Users Store<br/>[ ]"]
        EXPENSES["Expenses Store<br/>[ ]"]
    end

    Client --> MW_CORS --> MW_JSON --> MW_LOG
    MW_LOG --> AUTH_R
    MW_LOG --> EXP_R

    AUTH_R --> H_REG
    AUTH_R --> H_LOG

    EXP_R --> MW_AUTH --> H_GET
    MW_AUTH --> H_POST
    MW_AUTH --> H_PUT
    MW_AUTH --> H_DEL

    H_REG <--> USERS
    H_LOG <--> USERS
    H_GET <--> EXPENSES
    H_POST <--> EXPENSES
    H_PUT <--> EXPENSES
    H_DEL <--> EXPENSES
```

## Request Lifecycle

```mermaid
sequenceDiagram
    actor Client
    participant Express
    participant AuthMiddleware
    participant RouteHandler
    participant Store

    Client->>Express: HTTP Request

    alt Public Route (/api/auth)
        Express->>RouteHandler: Forward directly
        RouteHandler->>Store: Read / Write users[]
        Store-->>RouteHandler: Result
        RouteHandler-->>Client: 200/201/400 + JSON
    else Protected Route (/api/expenses)
        Express->>AuthMiddleware: Intercept request
        AuthMiddleware->>AuthMiddleware: Verify Bearer token (JWT)
        alt Token invalid or missing
            AuthMiddleware-->>Client: 401 Unauthorized
        else Token valid
            AuthMiddleware->>RouteHandler: next() + req.user
            RouteHandler->>Store: Filter by req.user.id
            Store-->>RouteHandler: User-scoped data
            RouteHandler-->>Client: 200/201/404 + JSON
        end
    end
```


## Tech Stack

### Backend
| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js | JavaScript server runtime |
| Framework | Express v5 | HTTP routing and middleware |
| Validation | Zod | Schema-based request validation |
| Authentication | jsonwebtoken | JWT signing and verification |
| Password Hashing | bcryptjs | Secure password hashing (salt rounds: 10) |
| Environment | dotenv | `.env` file loading |
| Dev Server | nodemon | Auto-restart on file changes |

### Frontend
| Layer | Technology | Purpose |
|---|---|---|
| Library | React 19 | Component-based UI library |
| Language | TypeScript | Static type checking |
| Tooling | Vite | Fast development server and build tool |
| Styling | Vanilla CSS | Custom, responsive Wine Red and Sand design system |

## Getting Started

**Prerequisites:** Node.js v18+

### Setup & Run Backend

```bash
# Navigate to backend directory
cd backend

# Install backend dependencies
npm install

# Set up environment variables
cp .env.example .env   # then fill in your values

# Start development server
npm run dev
```

The backend server will run on `http://localhost:3000` by default.

### Setup & Run Frontend

In a new terminal window:

```bash
# Navigate to frontend directory
cd frontend

# Install frontend dependencies
npm install

# Start development server
npm run dev
```

The frontend server will run on `http://localhost:5173` (or the next available port) by default. Use this URL to access the UI in your browser.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Server port (default: `3000`) |
| `JWT_SECRET` | Yes | Secret key used to sign and verify JWT tokens |

```env
PORT=3000
JWT_SECRET=your_strong_secret_here
```

> Note: Data is stored in memory. All users and expenses are reset on every server restart. This is intentional for a stateless prototype — swap the in-memory arrays for a database to make data persistent.


## Data Models

### User

```typescript
{
  id: string;          // Timestamp-based unique ID
  email: string;       // Unique user email
  password: string;    // bcrypt hash (never returned in responses)
}
```

### Expense

```typescript
{
  id: string;          // Timestamp-based unique ID
  userId: string;      // Reference to the owning user
  amount: number;      // Positive number
  category: string;    // Expense category label
  description: string; // Optional note
  date: string;        // ISO date string (YYYY-MM-DD)
}
```

## Authentication Flow

```mermaid
flowchart LR
    A["POST /register or /login"] --> B["Zod Validation"]
    B -- Invalid --> C["400 Bad Request"]
    B -- Valid --> D["bcrypt.hash / bcrypt.compare"]
    D -- Mismatch --> E["401 Unauthorized"]
    D -- Match --> F["jwt.sign()"]
    F --> G["Return { token, user }"]

    G --> H["Client stores token"]
    H --> I["Protected Request<br/>Authorization: Bearer token"]
    I --> J["jwt.verify()"]
    J -- Invalid/Expired --> K["401 Unauthorized"]
    J -- Valid --> L["req.user = decoded payload"]
    L --> M["Route Handler executes"]
```
