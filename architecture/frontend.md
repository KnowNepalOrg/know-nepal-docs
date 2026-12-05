# Frontend Architecture

## Overview

The Know Nepal frontend is built with **Next.js, React, and TypeScript**. It provides the web interface for exploring the platform's content and interacting with its features.

The frontend uses the Spring Boot backend through REST APIs for backend-backed domains. The Economy domain is currently an exception: its directory pages load curated TypeScript datasets from the frontend source tree.

## Technology

The supplied application snapshot uses:

- **Next.js 16.4.3** — Application framework and routing
- **React 19.2.4** — User interface components
- **TypeScript** — Type-safe application development
- **Tailwind CSS** — Utility-first styling
- **TanStack React Query** — Server-state and request management
- **Axios** — HTTP client

Version numbers should be rechecked against `know-nepal-frontend/package.json` whenever the application dependencies change.

## Application Structure

The frontend is organized around domain areas and shared functionality.

Current domain areas include:

- Geography
- Education
- Destinations
- Culture
- History
- Wildlife
- Healthcare
- Economy

Trip planning is also part of the application experience and is associated with the Destinations functionality.

Shared components, utilities, layout elements, search, and application logic are reused across these areas where appropriate.

## Economy Routes

The supplied frontend snapshot includes these Economy routes:

- `/economy` — Economy landing page
- `/economy/banks` — Bank and financial institution directory
- `/economy/banks/[slug]` — Individual bank profile
- `/economy/technology` — Technology company directory
- `/economy/technology/[slug]` — Individual technology company profile

The directory pages import bank and technology-company records from `src/modules/economy/data/`. The data is maintained as TypeScript source rather than fetched from an Economy backend API.

## Backend Communication

For backend-backed application features, the frontend uses the `/api/:path*` route. In the supplied `next.config.ts`, this path is rewritten to `${MONOLITH_URL}/api/:path*`.

The backend exposes versioned API routes under `/api/v1/`. The actual API host is supplied through the `MONOLITH_URL` environment configuration; secrets and deployment-specific values should not be documented here.

## Application Flow

```text
Backend-backed feature:

User
  │
  ▼
Next.js / TypeScript
  │
  │ /api/* rewrite
  ▼
Spring Boot REST API
  │
  ▼
PostgreSQL domain database

Economy feature:

User
  │
  ▼
Next.js / TypeScript
  │
  ▼
Economy TypeScript datasets
```

## Related Documentation

- [Architecture Overview](overview.md)
- [Backend Architecture](backend.md)
- [Data Architecture](data.md)
