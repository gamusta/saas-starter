# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Next.js SaaS starter with authentication, Stripe payments, team management, and activity logging.

**Stack**: Next.js 16, Drizzle ORM, Postgres, Stripe, shadcn/ui

## Development Commands

```bash
# Setup
pnpm install
pnpm db:setup          # Create .env from prompts
pnpm db:migrate        # Run migrations
pnpm db:seed           # Seed DB (test@test.com / admin123)

# Development
pnpm dev               # Dev server (localhost:3000)
pnpm build             # Production build
pnpm start             # Production server

# Database
pnpm db:generate       # Generate migrations from schema
pnpm db:migrate        # Apply migrations
pnpm db:studio         # Open Drizzle Studio

# Stripe (local development)
stripe login
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

**Test card**: 4242 4242 4242 4242

## Project Structure

```
app/
├── (login)/              # Unauthenticated routes
│   ├── sign-in/
│   ├── sign-up/
│   └── actions.ts        # Auth-related Server Actions
├── (dashboard)/          # Authenticated routes
│   ├── dashboard/        # Main dashboard pages
│   ├── pricing/
│   └── layout.tsx        # Shared header with user menu
└── api/                  # REST endpoints
    ├── stripe/           # Stripe webhooks & checkout (see docs/stripe.md)
    ├── user/             # Current user endpoint
    └── team/             # Team data endpoint

lib/
├── auth/
│   ├── session.ts        # JWT auth, cookies (see docs/auth.md)
│   └── middleware.ts     # Server Action wrappers (see docs/middleware.md)
├── db/
│   ├── schema.ts         # Drizzle schema (see docs/database.md)
│   ├── queries.ts        # Centralized queries
│   ├── drizzle.ts        # DB connection
│   └── seed.ts           # Seed script
└── payments/
    └── stripe.ts         # Stripe integration (see docs/stripe.md)

components/
└── ui/                   # shadcn/ui components

hooks/
└──                       # Reusable hooks
```

## Architecture Overview

### Authentication
- JWT tokens in HTTP-only cookies (1 day expiration)
- Session management: `lib/auth/session.ts`
- See `docs/auth.md` for detailed auth flow

### Server Actions
- Wrapped with validation middleware in `lib/auth/middleware.ts`
- Three patterns: `validatedAction`, `validatedActionWithUser`, `withTeam`
- See `docs/middleware.md` for usage patterns

### Database
- Postgres with Drizzle ORM
- Main tables: users, teams, teamMembers, activityLogs, invitations
- Centralized queries in `lib/db/queries.ts`
- See `docs/database.md` for schema details

### Payments
- Stripe Checkout with 14-day trial
- Webhook handling for subscription events
- Customer Portal for self-service
- See `docs/stripe.md` for payment flow

### Route Organization
- `(login)`: Public routes with auth forms
- `(dashboard)`: Protected routes with shared layout
- Client-side uses SWR for data fetching

## Environment Variables

Required in `.env` (use `pnpm db:setup`):
```
POSTGRES_URL=postgresql://...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
BASE_URL=http://localhost:3000
AUTH_SECRET=***  # openssl rand -base64 32
```

## Documentation

Detailed documentation for each section:
- `docs/auth.md` - Authentication flow and session management
- `docs/middleware.md` - Server Action patterns and validation
- `docs/database.md` - Schema, relationships, and queries
- `docs/stripe.md` - Payment integration and webhooks