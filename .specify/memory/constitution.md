<!--
Sync Impact Report

- Version change: template -> 0.1.0
- Modified principles: (none -> Minimal & Accessible UI; Testable & Observable; Simplicity & Iterative Delivery)
- Added sections: Additional Constraints, Development Workflow
- Removed sections: none
- Templates requiring updates: /specify/templates/plan-template.md ✅ updated
								/specify/templates/spec-template.md ✅ updated
								/specify/templates/tasks-template.md ✅ updated
- Follow-up TODOs: none
-->

# Software Job Aggregator Constitution

## Core Principles

### 1. Minimal & Accessible UI (MUST)

The application is a single-page web application (SPA) and MUST be minimal, responsive, and accessible. Conformance to WCAG 2.1 AA for core user flows is REQUIRED. UIs MUST be mobile-first, progressive-enhancing, and avoid unnecessary client-side complexity.

Rationale: A single-page webapp must prioritise user access and performance; keeping the UI minimal reduces maintenance and accessibility surface area.

### 2. Testable & Observable (NON-NEGOTIABLE)

Critical user journeys MUST have automated tests (unit, integration, or end-to-end) that run in CI. Runtime observability (structured logging, basic metrics, and error reporting) MUST be present for production builds. Exceptions and user-facing errors MUST be captured and traceable.

Rationale: Small webapps still need confidence in correctness and operability; tests and observability enable safe iteration.

### 3. Simplicity & Iterative Delivery (SHOULD)

Features MUST be delivered in minimal increments. The team SHOULD prefer simple, well-documented implementations over speculative generalization. Follow semantic versioning for any public API surface: MAJOR.MINOR.PATCH.

Rationale: Incremental delivery reduces risk and keeps the codebase maintainable.

## Additional Constraints

-   Technology: The app SHOULD be implemented as a single-page webapp using broadly-supported web standards (HTML, CSS, JavaScript/TypeScript). Framework choice is a team decision but MUST be justified in the feature plan.
-   Security: Production deployments MUST use HTTPS, a restrictive Content Security Policy (CSP), and avoid storing sensitive data client-side. Any third-party scripts MUST be reviewed for privacy and security impact.
-   Performance: Initial page load (critical-render path) SHOULD be prioritised and optimised; client-side bundle size SHOULD be kept small.

## Development Workflow

-   Pull Requests: All changes MUST go through PRs with at least one approving reviewer (two preferred for substantive changes).
-   CI: Each PR MUST run automated tests and linters. Accessibility checks (axe or equivalent) MUST run for UI changes affecting public flows.
-   Releases: Tag releases using semantic versioning and include a short changelog entry describing user-visible changes.

## Governance

Amendments to this constitution MUST be proposed as a PR against `.specify/memory/constitution.md`. A change is ratified when at least one repository maintainer approves and merges the PR. Major governance changes (removing or redefining core principles) MUST be approved by the project owner or two maintainers.

Versioning policy:

-   MAJOR: Backwards-incompatible governance or principle redefinition.
-   MINOR: Addition of a new principle or material expansion of guidance.
-   PATCH: Editorial clarifications, typo fixes, or non-semantic refinements.

Compliance checks:

-   All feature plans and specs MUST include a short "Constitution Compliance" section referencing `.specify/memory/constitution.md` and listing how the feature satisfies applicable principles.

**Version**: 0.1.0 | **Ratified**: 2025-12-03 | **Last Amended**: 2025-12-03
