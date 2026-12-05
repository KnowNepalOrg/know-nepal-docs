# Architecture Overview

## Overview

Know Nepal uses a **modular monolith** for its backend. The application consists of a Next.js frontend and a Spring Boot backend. The backend is organized into domain modules but runs as one application.

The frontend also contains the Economy domain, which currently uses curated TypeScript datasets rather than a dedicated Spring Boot module or PostgreSQL domain database. This is an important distinction: a frontend domain does not necessarily correspond to a backend module.

This arrangement keeps the backend deployment relatively simple while allowing the frontend to expose domain experiences that are not yet backed by backend APIs.

## High-Level Architecture

```text
                         ┌─────────────────────┐
                         │        Users        │
                         └──────────┬──────────┘
                                    │ HTTPS
                                    ▼
                         ┌─────────────────────┐
                         │      Next.js        │
                         │      Frontend       │
                         ├─────────────────────┤
                         │ Backend-backed UI   │
                         │ Economy UI           │
                         └───────┬───────┬─────┘
                                 │       │
                   REST API      │       │ Local TypeScript data
                                 │       │ imports
                                 ▼       ▼
              ┌────────────────────────┐  ┌────────────────────────┐
              │ Spring Boot Backend   │  │ Economy reference data │
              │ Modular Monolith       │  │ Banks and technology   │
              │                        │  │ company datasets        │
              │ Geography              │  └────────────────────────┘
              │ Education              │
              │ Destinations           │
              │ Culture                │
              │ History                │
              │ Wildlife               │
              │ Healthcare             │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ PostgreSQL domain DBs │
              └────────────────────────┘
```

## Backend Structure

The Spring Boot application currently contains seven domain modules:

- Geography
- Education
- Destinations
- Culture
- History
- Wildlife
- Healthcare

These modules share one backend application while maintaining separate domain responsibilities and persistence configurations.

## Frontend Structure

The Next.js frontend provides the web experience across the platform's domain areas. It includes the seven backend-backed areas above, as well as the Economy directory.

Economy currently reads its bank and technology-company records from TypeScript modules in the frontend source tree. It does not currently map to an eighth Spring Boot module.

## Request and Data Paths

For backend-backed features, the frontend sends requests through the `/api/*` path. The Next.js configuration rewrites these requests to the configured `MONOLITH_URL`, which points to the Spring Boot application.

Economy directory pages currently import their datasets directly in the frontend. They do not use a dedicated Economy REST API or PostgreSQL database in the supplied implementation snapshot.

## Related Documentation

- [Backend Architecture](backend.md)
- [Frontend Architecture](frontend.md)
- [Data Architecture](data.md)
- [Request Lifecycle](request-lifecycle.md)
