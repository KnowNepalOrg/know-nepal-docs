# Testing

## Overview

Testing is used to verify the correctness and reliability of Know Nepal as the platform evolves. The project uses backend tests and frontend quality checks. The exact test configuration is defined in the source repository and CI workflow.

## Continuous Integration

The supplied GitHub Actions workflow (`.github/workflows/ci.yml`) runs separate backend and frontend jobs on pushes and pull requests targeting `main`, `develop`, and `development`.

### Backend Job

The backend job uses Java 21 and runs the Maven reactor verification command from the repository root:

```bash
mvn -B -ntp clean verify -fae
```

The workflow also prints available Surefire and Failsafe test-report summaries, including failure and error details.

### Frontend Job

The frontend job uses Node.js 22 and runs from `know-nepal-frontend/`:

```bash
npm ci
npm run lint
npm run typecheck
npm run build
```

Before the production build, the workflow also checks that the `MONOLITH_URL` GitHub Actions variable is present and has a valid HTTP or HTTPS URL format.

## Testing Layers

### Unit Tests

Unit tests verify individual components in isolation. They are useful for business logic, service behavior, validation, utility functions, and other focused behaviors.

### Integration Tests

Integration tests verify that application components work together, including controller/service interactions, service/repository interactions, database persistence, and protected request behavior.

### API Tests

API-level tests verify request handling, response status codes, request and response data, validation, authentication, authorization, and error responses.

### Database Testing

Database-related tests verify persistence behavior and interactions with PostgreSQL. Tests that require a database should use isolated test databases or test infrastructure rather than development or production databases.

### Testcontainers

Some backend integration tests may use Testcontainers to provide isolated infrastructure. Docker must be available when running tests that depend on containers.

## Economy Dataset Validation

The frontend source includes `scripts/validate-economy-data.mjs`, which checks Economy dataset structure and data-quality rules. It can also run self-tests that confirm invalid records are rejected and valid edge cases are accepted.

In the supplied source snapshot, the validator passed 4,695 checks and 30/30 invalid-rule self-tests with Node.js 22.16.0 when invoked as follows:

```bash
node --experimental-strip-types --disable-warning=MODULE_TYPELESS_PACKAGE_JSON scripts/validate-economy-data.mjs --self-test
```

**Current limitation:** `package.json` defines `npm run validate:data` without `--experimental-strip-types`. That configured command failed during this review with `ERR_UNKNOWN_FILE_EXTENSION` for an imported TypeScript file. The validator is not part of the supplied CI workflow. Fix the package command and add it to CI before treating Economy validation as a required automated check.

## Before Submitting Changes

Developers should:

1. Run the relevant tests for the modified component.
2. Run broader tests when a change affects shared functionality.
3. Verify that new behavior has appropriate test coverage.
4. Check that existing tests continue to pass.
5. Keep test data isolated from development and production data.
6. Run the Economy validator after its package command has been made reliable, or use the working Node command above in the meantime.

## Related Documentation

- [Development Setup](setup.md)
- [Repository Structure](repository-structure.md)
- [Development Conventions](conventions.md)
- [Backend Architecture](../architecture/backend.md)
- [Data Architecture](../architecture/data.md)
