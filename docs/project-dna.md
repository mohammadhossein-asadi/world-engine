# Project DNA — World Engine

## Project Identity

| Field | Value |
|-------|-------|
| **Project Name** | World Engine |
| **Repository** | `world-engine` |
| **Type** | Web Application (Next.js 16 + React 19) — Early Stage |
| **Primary Language** | TypeScript |
| **Package Manager** | npm |
| **Styling** | Tailwind CSS v4 |
| **Database** | Prisma ORM (configured, not initialized) |
| **Validation** | Zod 4 |

---

## Purpose & Problem Statement

**Problem**: [UNKNOWN - Project appears to be in initial bootstrap state]

**Solution**: [UNKNOWN - Only default Next.js template + Prisma configuration present]

---

## Target Users

| User Type | Description |
|-----------|-------------|
| **Primary** | [UNKNOWN] |
| **Secondary** | [UNKNOWN] |

---

## Core Features (Detected from Structure)

| Feature | Status | Description |
|---------|--------|-------------|
| Next.js 16 App Router | ✅ Configured | Default template |
| Prisma ORM | ✅ Configured | `@prisma/client` 7.10, `prisma` 8.0 RC, `postinstall` sync |
| Tailwind CSS v4 | ✅ Configured | PostCSS plugin |
| TypeScript | ✅ Configured | Strict mode |
| ESLint | ✅ Configured | Next.js config |
| Zod | ✅ Configured | Validation schemas |

---

## Technical Requirements

| Requirement | Detail |
|-------------|--------|
| **Runtime** | Node.js 20+, Next.js 16.3.6 |
| **React** | 19.2.8 |
| **Database ORM** | Prisma 8.0 RC (postinstall sync) |
| **Styling** | Tailwind CSS v4 (PostCSS) |
| **Validation** | Zod 4.6 |
| **Date Handling** | date-fns 4.4 |
| **Type Checking** | TypeScript 5 |
| **Linting** | ESLint 9 + Next.js config |

---

## Functional Requirements

| ID | Requirement | Status |
|----|-------------|--------|
| FR-01 | Next.js development server | ✅ |
| FR-02 | Prisma client generation | ✅ (postinstall) |
| FR-03 | TypeScript compilation | ✅ |
| FR-04 | ESLint linting | ✅ |
| FR-05 | Application features | [NOT IMPLEMENTED] |

---

## Non-Functional Requirements

| ID | Requirement | Status |
|----|-------------|--------|
| NFR-01 | Clean bootstrap | ✅ |
| NFR-02 | Prisma sync on install | ✅ |
| NFR-03 | Application functionality | [NOT IMPLEMENTED] |

---

## Business/Technical Objectives

- [ ] Define project purpose and scope
- [ ] Initialize Prisma schema
- [ ] Implement core application features
- [ ] Define target users and use cases
- [ ] Set up database (PostgreSQL/SQLite/Supabase)
- [ ] Add authentication if needed
- [ ] Implement API routes
- [ ] Build UI components

---

## Known Limitations

1. **No application code** - Only default Next.js page.tsx
2. **Prisma not initialized** - No schema.prisma, no migrations
3. **No features implemented** - Blank slate
4. **No tests** - No test configuration
5. **No CI/CD** - No GitHub Actions
6. **Purpose undefined** - Need product discovery

---

## Confirmed Decisions

| Decision | Rationale |
|----------|-----------|
| Next.js 16 | Latest App Router features |
| Prisma 8 RC | Modern ORM, type-safe database access |
| Tailwind CSS v4 | Performance, utility-first |
| TypeScript strict | Type safety |
| Zod | Runtime validation |

---

## Unknown Information / Needs Confirmation

| Question | Priority |
|----------|----------|
| What is the project's purpose? | CRITICAL |
| Who are the target users? | CRITICAL |
| What features should be built? | CRITICAL |
| What database will be used? (PostgreSQL, SQLite, etc.) | HIGH |
| Will authentication be needed? | HIGH |
| Is this a new project or migration? | HIGH |
| What is the deployment target? | MEDIUM |

---

*Generated: 2026-10-30 | Stage 1 of 5 | [NEEDS CONFIRMATION] on unknowns*