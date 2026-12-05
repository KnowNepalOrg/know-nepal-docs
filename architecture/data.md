# Data Architecture

## Overview

Know Nepal uses PostgreSQL for persistent data managed by the Spring Boot backend.

The backend separates persistent data by domain. Each backend domain currently uses its own PostgreSQL database while remaining part of the same Spring Boot application. The frontend also contains curated Economy datasets that are currently maintained in TypeScript source files rather than in the backend databases.

This means the frontend's domain list and the backend's database/module list are not identical.

## Backend Domain Databases

The supplied backend implementation contains separate persistence configurations for these seven domains:

- Geography
- Education
- Destinations
- Culture
- History
- Wildlife
- Healthcare

The domains operate within the same application while keeping their persistence concerns associated with their respective domains.

## Persistence

The backend uses JPA for object-relational persistence. Each domain's persistence configuration includes its own database connection, entity mappings, repository layer, `EntityManagerFactory`, and transaction manager.

A domain should primarily access and manage its own persistent data rather than directly depending on another domain's database. When functionality requires information from another domain, the interaction should use the appropriate application-level boundary.

## Database Migrations

Database schema changes are managed using Flyway. Migration files are maintained separately for each domain so that schema changes remain associated with the database they belong to.

## Frontend-Managed Economy Data

Economy is currently a frontend-managed data domain. The supplied implementation stores its records in TypeScript modules under:

```text
know-nepal-frontend/src/modules/economy/data/
├── banks/
│   ├── class-a.ts
│   ├── class-b.ts
│   ├── class-c.ts
│   ├── class-d.ts
│   ├── infrastructure.ts
│   └── source.ts
└── tech-companies.ts
```

The directories are imported by the Next.js Economy pages. In the supplied snapshot, the Economy data is not read from a dedicated Spring Boot API or PostgreSQL database.

### Bank and Financial Institution Dataset

The bank directory is based on Nepal Rastra Bank's **List of Banks and Financial Institutions Licensed by NRB**, labelled by NRB as of Mid September 2026. The source file records the publication edition as October 2026 and the access date as 13 November 2026.

The dataset contains 104 records in the supplied snapshot:

| NRB class | Records |
|---|---:|
| Class A — Commercial banks | 20 |
| Class B — Development banks | 17 |
| Class C — Finance companies | 16 |
| Class D — Microfinance institutions | 50 |
| Infrastructure development bank | 1 |
| **Total** | **104** |

The directory is limited to NRB-licensed institutions in these categories. Cooperatives, hire-purchase companies, and representative offices listed under other categories in the source document are outside this directory.

### Technology Company Dataset

The supplied snapshot contains 17 technology-company records. The dataset is curated for companies with a meaningful Nepal presence; it is not intended to be an exhaustive list of every company with a Nepal-related domain name.

The data model keeps company origin, current headquarters, and Nepal presence as separate concepts. Records can also include business segments, published products, contact information, logos, source links, and a record-level confidence value.

### Provenance and Freshness

Economy records carry source references and verification metadata. The data model includes `sources`, `verifiedAt`, `lastUpdated`, and `dataConfidence`. Optional fields are intended to remain absent when they cannot be verified rather than being filled with guesses.

The bank directory is a snapshot derived from the NRB publication, not a live connection to NRB. Technology-company records are based on published company material and supporting sources recorded with each entry. Consumers should consult the cited source and its date when freshness matters.

## Data Flow

For backend-persisted data, the high-level flow is:

```text
Domain Request
      │
      ▼
Controllers
      │
      ▼
Services
      │
      ▼
Repositories
      │
      ▼
Domain PostgreSQL Database
```

For Economy directory pages in the supplied implementation, the Next.js page imports the relevant TypeScript data module and renders the directory from that data.

## Related Documentation

- [Architecture Overview](overview.md)
- [Backend Architecture](backend.md)
- [Frontend Architecture](frontend.md)
- [Economy Domain](../domains/economy.md)
