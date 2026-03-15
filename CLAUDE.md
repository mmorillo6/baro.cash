# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
npm run dev         # Start dev server with Turbopack
npm run build       # Production build
npm run start       # Start production server
npm run lint        # Run ESLint with auto-fix
npm run format      # Format code with Prettier
npm run typecheck   # Run TypeScript type checking
```

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack, React Compiler)
- **Language**: TypeScript
- **UI**: Tailwind CSS v4 + shadcn/ui
- **State**: Zustand + TanStack Query (planned)
- **Auth**: Supabase Auth
- **Database**: Supabase (PostgreSQL)
- **Storage**: Supabase Storage
- **Forms**: React Hook Form + Zod (planned)

## Project Overview

Baro is an international remittance platform for sending money to Latin America. Core features:
- User registration and KYC verification
- Beneficiary management (recipients)
- Remittance transactions with real-time exchange rates
- Operator panel for transaction verification
- Admin panel for user and rate management

## Directory Structure

```
src/
├── app/                    # Next.js App Router
│   ├── (auth)/            # Auth pages (login, register)
│   ├── (dashboard)/       # User dashboard pages
│   ├── (operator)/        # Operator panel
│   ├── (admin)/           # Admin panel
│   └── api/               # API routes
├── components/
│   ├── ui/                # shadcn/ui components
│   ├── forms/             # Form components
│   ├── layout/            # Layout components
│   └── remittance/        # Remittance-specific components
├── lib/
│   ├── supabase/          # Supabase client (client.ts, server.ts)
│   └── auth/              # Auth utilities
├── stores/                # Zustand stores
├── types/                 # TypeScript type definitions
├── hooks/                 # Custom React hooks
└── config/                # App configuration
```

## Route Groups

- `(auth)` - Public auth pages, no sidebar
- `(dashboard)` - Authenticated user pages with sidebar
- `(operator)` - Operator-only pages for transaction review
- `(admin)` - Admin-only pages for system management

## Supabase Integration

- Client-side: `src/lib/supabase/client.ts`
- Server-side: `src/lib/supabase/server.ts`
- Middleware: `src/lib/supabase/middleware.ts`
- Auth session managed via middleware (`src/middleware.ts`)

## Environment Variables

Required in `.env.local`:
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Imports

Use `@/*` alias for imports from `src/`:
```typescript
import { Button } from '@/components/ui/button';
import { createClient } from '@/lib/supabase/client';
```
