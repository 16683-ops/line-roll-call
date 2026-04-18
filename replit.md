# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite (wouter, shadcn/ui, Tailwind CSS, framer-motion)
- **Auth**: express-session (cookie-based)

## Application: ระบบรวมแถว (Parade Check-in System)

A Thai-language military/government attendance check-in system with:
- User registration and login
- Weekly Monday parade day check-in (มา/สาย)
- Personal history of check-ins
- Today's attendance statistics
- System settings display

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/parade-checkin run dev` — run frontend locally

## DB Schema

- `users` — id, fullname, username, password, rank, department, created_at
- `checkins` — id, user_id, time, status (มา/สาย)

## API Routes

- `POST /api/auth/login` — login
- `POST /api/auth/register` — register
- `POST /api/auth/logout` — logout
- `GET /api/auth/me` — get current user
- `POST /api/checkin` — check in for today (Monday only)
- `GET /api/checkin/history` — current user's check-in history
- `GET /api/stats/today` — today's attendance stats
- `GET /api/stats/summary` — per-user summary stats
- `GET /api/settings` — system settings

## Environment Variables

- `SESSION_SECRET` — required for express-session
- `DATABASE_URL`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` — PostgreSQL connection

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
