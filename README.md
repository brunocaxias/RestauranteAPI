> **Retired — 2026-11-30.** This project is no longer maintained. The owner has discontinued further development while consolidating the portfolio. The repository is archived to preserve its source and history.

# Restaurant API Architecture Study

An educational .NET solution for explaining API layers, dependency injection,
repositories, and persistence to new project contributors.

The solution contains Domain, Application, Infrastructure, and presentation/API
projects, with SQL Server and Docker Compose configuration. It is a teaching
artifact rather than a maintained production service.

## Current status

The default branch contains unresolved merge markers in application DTOs/services
and infrastructure files. A successful build is not expected until those conflicts
are resolved and project references are verified. No automated test suite or CI
workflow is checked in.

Inspect `RestauranteAPI.sln` and the project files for the intended boundaries.
Do not use the checked-in development connection configuration as a deployment template;
use local secrets/environment configuration and review sensitive-data logging first.
Do not run the stack against real customer data.

The next useful change is a separate repair PR with a reproducible build and a
small regression suite. This documentation update does not change application behavior.
