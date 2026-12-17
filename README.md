# LIFEOS — AI-Powered Personal Life Operating System

> "Take Control of Your Time. Organize Your Life. Become Better Every Day."

LIFEOS is a full-stack, cross-platform personal operating system combining task & project management, smart calendar, personal finance, health & wellness, habit tracking, markdown notes, spaced-repetition learning, goals, focus timer, life timeline, gamification, and **LIFE AI** (a tool-calling personal assistant).

## Monorepo Structure

```text
lifeos/
  apps/
    api/        # NestJS REST + WebSocket API + LIFE AI Engine
    web/        # React + Vite + TypeScript + Tailwind + Framer Motion
    mobile/     # React Native + Expo Router + Reanimated + SecureStore
  packages/
    types/      # Shared TypeScript domain models & API contracts
    validation/ # Shared Zod validation schemas
    shared/     # Shared business logic, calculators, AI tools, design tokens
  database/
    schema.prisma
    migrations/
    seed/
  docs/
    ARCHITECTURE.md
```

## Prerequisites

- **Node.js** `>= 20.0.0`
- **pnpm** `>= 9.0.0`
- **PostgreSQL 16** & **Redis 7** (or Docker via `docker compose up -d`)

## Quick Start

1. **Copy environment variables:**
   ```bash
   cp .env.example .env
   ```
2. **Start PostgreSQL & Redis:**
   ```bash
   docker compose up -d
   ```
3. **Install dependencies:**
   ```bash
   pnpm install
   ```
4. **Generate Prisma client, run migrations, and seed demo account:**
   ```bash
   pnpm db:generate
   pnpm db:migrate
   pnpm db:seed
   ```
   Demo credentials (clearly marked demo account):
   - Email: `demo@lifeos.app`
   - Password: `DemoLifeOS!2026`
5. **Run API & Web concurrently:**
   ```bash
   pnpm dev
   ```
   - Web App: `http://localhost:5173`
   - API Server: `http://localhost:4000/api/v1`
6. **Run Mobile App (Expo):**
   ```bash
   pnpm dev:mobile
   ```

## Running Tests

```bash
pnpm test
pnpm typecheck
```

## External Service Credentials (Optional Integrations)

All external AI & OAuth keys are configured **server-side only** in `.env`:
- **AI Providers**: Set `AI_PROVIDER` (`openai`, `gemini`, `anthropic`, or `mock`) and supply the corresponding `OPENAI_API_KEY`, `GEMINI_API_KEY`, or `ANTHROPIC_API_KEY`. When omitted or set to `mock`, LIFE AI uses its deterministic local intent-to-tool router to execute real Prisma database tools.
- **Google OAuth / Calendar**: Supply `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI`.
- **Supabase Storage**: Supply `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `SUPABASE_STORAGE_BUCKET`.
