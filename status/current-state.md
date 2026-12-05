# Current State

## Overview

Know Nepal is an actively developed digital knowledge platform focused on structured information about Nepal.

The supplied 4 December 2026 application snapshot combines a Next.js frontend with a Spring Boot backend and PostgreSQL-based domain data. The backend follows a modular monolith architecture.

## Application Architecture

The backend is organized into seven domain modules:

- Geography
- Education
- Destinations
- Culture
- History
- Wildlife
- Healthcare

These domains run within one Spring Boot application while maintaining separate domain responsibilities and persistence configurations.

The frontend currently exposes these domain areas and an additional Economy domain. Economy is frontend-managed and should not be counted as an eighth Spring Boot backend module.

## Frontend

The supplied frontend snapshot uses:

- Next.js 16.4.3
- React 19.2.4
- TypeScript
- Tailwind CSS
- TanStack React Query
- Axios

The frontend provides the web interface for browsing the platform and interacting with backend-backed features. The Economy directory uses curated TypeScript data modules under `src/modules/economy/data/`.

## Backend

The supplied backend snapshot uses:

- Java 21
- Spring Boot 4.0.7
- Spring Security
- Spring Data JPA
- Flyway
- Caffeine

The backend exposes versioned REST APIs under the `/api/v1/` prefix. The Next.js configuration rewrites frontend `/api/*` requests to the backend URL configured through `MONOLITH_URL`.

## Data

PostgreSQL is used for persistent backend domain data. Each of the seven backend domains has its own persistence configuration and database boundary. Database schema changes are managed with Flyway migrations.

Economy data is currently stored in frontend TypeScript modules rather than a dedicated backend API or PostgreSQL database.

The supplied Economy snapshot contains:

- **104 bank and financial institution records**, based on NRB's list labelled as of Mid September 2026: 20 Class A, 17 Class B, 16 Class C, 50 Class D, and 1 infrastructure development bank.
- **17 technology-company records**, curated for companies with a meaningful Nepal presence.

Economy records include source and verification metadata. The bank directory is a dated source snapshot, not a live NRB integration; the technology-company list is curated and not exhaustive.

## Caching

The backend uses Caffeine for application-level caching on selected frequently accessed operations.

## Security

The backend uses Spring Security for authentication and authorization. JWT-based authentication is used for authenticated API requests. The backend is the authoritative security boundary for protected operations.

Security behavior continues to evolve as the project develops.

## AI Trip Planning

Know Nepal includes an AI-assisted trip-planning capability associated with destination and itinerary information. The exact implementation and availability may continue to evolve during development.

## Testing and CI

The supplied GitHub Actions workflow runs a backend Maven verification job and a frontend job using Node.js 22. The frontend job runs dependency installation, linting, TypeScript type checking, a `MONOLITH_URL` configuration check, and a production build.

The Economy dataset validator exists in the frontend source. In a review of this snapshot, it passed 4,695 checks and 30/30 invalid-rule self-tests when run with Node's experimental TypeScript type-stripping flag. The configured `npm run validate:data` command does not include that flag and failed in the review environment. The validator is not currently part of the supplied CI workflow.

## Current Development Status

Know Nepal is in **active development**. The architecture and functionality continue to evolve as features are implemented, tested, and refined. Some areas may be incomplete or undergoing changes.

The source repositories remain the source of truth for the exact implementation state. The details and record counts above describe the supplied 4 December 2026 snapshot and should be rechecked after significant changes.

## Related Documentation

- [Project Scope](../about/what-is-know-nepal.md)
- [Architecture Overview](../architecture/overview.md)
- [Backend Architecture](../architecture/backend.md)
- [Frontend Architecture](../architecture/frontend.md)
- [Data Architecture](../architecture/data.md)
- [Economy Domain](../domains/economy.md)
- [Security Overview](../security/overview.md)
- [Roadmap](roadmap.md)
