# Expense Tracker

A lightweight full-stack expense tracker with a Node.js/Express REST API and a React + TypeScript frontend. Features JWT authentication, Zod request validation, and per-user data isolation.

## System Design

![Expense Tracker System Architecture](./docs/architecture.svg)

All `/api/expenses` routes require a valid `Authorization: Bearer <token>` header verified by JWT middleware. Users and expenses are stored in memory and scoped by `req.user.id`, so data resets when the server restarts.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Node.js, Express 5, Zod, jsonwebtoken, bcryptjs, dotenv |
| Frontend | React 19, TypeScript, Vite, Vanilla CSS (Wine Red & Sand theme) |

## Structure

```text
Expense-Tracker-API/
├── backend/    # Express REST API, auth & logger middleware, route handlers
├── frontend/   # React + TypeScript UI (AuthPage, DashboardPage, hooks, API client)
└── docs/       # Animated system architecture diagram
```

## Quick Start

Requires Node.js 18+.

**Backend**

```bash
cd backend
npm install
# Create .env with PORT=3000 and JWT_SECRET=your_secret
npm run dev
```

**Frontend**

```bash
cd frontend
npm install
# Create .env with VITE_API_URL=http://localhost:3000
npm run dev
```

Backend runs on `http://localhost:3000` and frontend on `http://localhost:5173`.

## API Endpoints

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | No | Register a user and return a 7-day JWT |
| `POST` | `/api/auth/login` | No | Authenticate and return a JWT |
| `GET` | `/api/expenses` | Yes | List the authenticated user's expenses |
| `POST` | `/api/expenses` | Yes | Create an expense (`amount`, `category`, `description?`, `date?`) |
| `PUT` | `/api/expenses/:id` | Yes | Update an expense owned by the user |
| `DELETE` | `/api/expenses/:id` | Yes | Delete an expense owned by the user |

## Environment Variables

| Scope | Variable | Required | Description |
| --- | --- | --- | --- |
| Backend | `PORT` | No | Server port (default `3000`) |
| Backend | `JWT_SECRET` | Yes | Secret for signing and verifying JWTs |
| Frontend | `VITE_API_URL` | Yes | Base URL of the backend API |
