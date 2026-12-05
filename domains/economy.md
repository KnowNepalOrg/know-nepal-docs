# Economy Domain

## Overview

The Economy domain brings together two curated directories:

1. Banks and financial institutions licensed by Nepal Rastra Bank (NRB).
2. Technology companies with a meaningful presence in Nepal.

In the supplied implementation snapshot, Economy is a **frontend-managed domain**. Its pages and datasets are implemented in the Next.js application. It is not a separate Spring Boot backend module and does not have a dedicated PostgreSQL database or REST API in this snapshot.

## Application Routes

| Route | Purpose |
|---|---|
| `/economy` | Economy landing page |
| `/economy/banks` | Bank and financial institution directory |
| `/economy/banks/[slug]` | Individual bank profile |
| `/economy/technology` | Technology company directory |
| `/economy/technology/[slug]` | Individual technology company profile |

## Banks and Financial Institutions

The bank directory is based on Nepal Rastra Bank's **List of Banks and Financial Institutions Licensed by NRB**, labelled **As of Mid Sep 2026** (Bhadau 2083). The supplied dataset records the edition as October 2026 and records 13 November 2026 as its access date.

The supplied snapshot contains 104 institutions:

| NRB classification | Count |
|---|---:|
| Class A — Commercial banks | 20 |
| Class B — Development banks | 17 |
| Class C — Finance companies | 16 |
| Class D — Microfinance institutions | 50 |
| Infrastructure development banks | 1 |
| **Total** | **104** |

The directory includes only institutions licensed by NRB in these classes. Insurance companies, cooperatives, securities firms, hire-purchase companies, and representative offices are outside this directory's stated scope because they are regulated or classified separately.

Bank records can include the institution name, NRB class, working area, head-office address, official website, public contact details, digital banking links, logo, source references, verification dates, and data-confidence metadata. Optional details are omitted when they cannot be verified.

**Source:** [Nepal Rastra Bank — List of Banks and Financial Institutions Licensed by NRB (Mid Sep 2026)](https://www.nrb.org.np/contents/uploads/2026/10/List-of-BFIs-Bhadau-2083-English.pdf)

## Technology Companies

The supplied snapshot contains 17 technology-company records. The directory focuses on companies with a meaningful Nepal presence; it is not an exhaustive register of every technology company operating in or connected to Nepal.

The data model distinguishes three things that must not be inferred from one another:

- **Origin** — where the company first began operating and whether its founding has a documented Nepali-diaspora connection.
- **Current headquarters** — the current operational headquarters when published by the company.
- **Nepal presence** — a verified Nepal office or team, where applicable.

Records may also describe business segments such as fintech, product/SaaS, IT services, AI/data, agritech, healthtech, edtech, logistics, e-commerce, telecom infrastructure, cybersecurity, and cloud infrastructure. These are classifications, not rankings.

The company dataset records company-published sources and, where needed, corroborating sources. When a claim cannot be verified, the field is omitted or the record is marked with an appropriate confidence level rather than presenting an inference as fact.

## Data Location and Implementation

The current frontend implementation stores Economy data in:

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

The pages import these data modules directly. There is currently no Economy backend controller, dedicated Economy API, or Economy database module in the supplied source snapshot.

## Validation and Data Quality

The frontend repository contains `scripts/validate-economy-data.mjs`. It checks structural rules such as duplicate slugs, required provenance, classification constraints, allowed values, geography identifier ranges, and referenced logo files. Its self-test mode also checks that invalid records are rejected and valid edge cases are accepted.

In a review of the supplied source snapshot using Node.js 22.16.0, the validator passed 4,695 checks and all 30 invalid-rule self-tests when run with Node's experimental TypeScript type-stripping flag:

```bash
node --experimental-strip-types --disable-warning=MODULE_TYPELESS_PACKAGE_JSON scripts/validate-economy-data.mjs --self-test
```

The configured `npm run validate:data` command does not currently include that flag and failed in the same environment with `ERR_UNKNOWN_FILE_EXTENSION` for the imported `.ts` data module. The Economy validator is also not included in the supplied GitHub Actions CI workflow. The package script and CI integration should be fixed before this validation is described as an automatic CI check.

## Scope and Limitations

- The bank directory reflects the NRB source edition recorded above; it is not a live regulator feed.
- The technology-company directory is curated and is not exhaustive.
- Record completeness varies according to what can be verified from published sources.
- Economy data is currently stored in frontend TypeScript files and is updated through source changes.
- Economy should not be described as an eighth backend module unless a backend implementation is introduced.

## Related Documentation

- [Frontend Architecture](../architecture/frontend.md)
- [Data Architecture](../architecture/data.md)
- [Current State](../status/current-state.md)
