# Overview

The `url` property on a Service Atlas service should point to the canonical repository for the service whenever possible.

While the field can technically reference any URL, repositories provide the most operational value because they contain the implementation, deployment configuration, documentation, ownership information, and onboarding details needed to understand and operate the service.

In most cases, the preferred value for `url` is:

- the primary GitHub repository
- the monorepo path containing the service
- the canonical source repository for the executable

Example:

```text
https://github.com/company/payments-service
```

---

# Why Repository URLs Are Preferred

Service Atlas is designed around operational understanding of independently deployable systems.

When responding to incidents, outages, migrations, or deployment failures, engineers typically need immediate access to:

- deployment instructions
- runtime requirements
- ownership information
- environment configuration
- operational documentation
- build and runtime versions
- architectural context

Repositories are the most durable and authoritative location for this information.

Pointing `url` to a repository ensures Service Atlas acts as an operational entry point into the executable being modeled.

---

# README Expectations

Repositories referenced by Service Atlas should contain a high-quality `README.md`.

The README should provide enough information for an engineer unfamiliar with the system to:

- understand what the service does
- identify critical operational concerns
- run or debug the service locally
- determine runtime and platform requirements
- locate additional operational resources

The README does not need to be exhaustive, but it should contain the critical information required to understand and operate the service.

---

# Recommended README Contents

## Service Purpose

Clearly explain:

- what the service does
- what business capability it supports
- what systems depend on it
- any critical upstream or downstream dependencies

Example:

```text
The Payments Service processes credit card transactions,
manages payment authorization flows, and communicates with Stripe.
```

---

## Runtime And Platform Requirements

Document the runtime and platform versions required to build and operate the service.

Examples include:

- `.NET 8.0`
- `Node.js 22`
- `Go 1.24`
- `Python 3.12`
- `Java 21`

Also include major infrastructure dependencies where relevant:

- PostgreSQL version
- Redis version
- Kafka version
- Kubernetes requirements

Example:

```text
Runtime Requirements

- .NET 8.0
- PostgreSQL 16
- Redis 7
```

---

## Getting Started

Provide enough information for a new engineer to get the service running locally.

Examples:

- local startup instructions
- required environment variables
- docker compose usage
- development database setup
- authentication requirements
- common bootstrap commands

Example:

```bash
docker compose up -d

dotnet restore
dotnet run
```

---

## Deployment Information

Document how the service is deployed and operated.

Examples:

- deployment platform
- Kubernetes namespace
- CI/CD pipeline location
- release process
- environment promotion flow

---

## Operational Information

Include important operational details such as:

- dashboards
- logging systems
- tracing systems
- alerting locations
- runbooks
- incident procedures

Examples:

- Grafana dashboard links
- Datadog links
- PagerDuty ownership
- OpenTelemetry information

---

## Ownership Information

Document:

- owning team
- escalation path
- Slack or Teams channels
- on-call expectations

Example:

```text
Owned By: Platform Payments Team
Slack: #payments-platform
On-Call: PagerDuty - Payments Primary
```

---

## SBOM And Security Information

If available, repositories are encouraged to expose:

- SBOM generation information
- dependency scanning locations
- security documentation
- vulnerability reporting procedures

Examples:

- CycloneDX artifacts
- SPDX manifests
- Dependabot configuration
- Trivy reports
- Snyk dashboards

This information should remain repository-centric rather than being modeled directly inside Service Atlas.

---

## Critical Project Information

The README should also document any information considered operationally important for engineers interacting with the system.

Examples include:

- architectural constraints
- migration status
- feature flags
- scaling limitations
- known operational hazards
- disaster recovery considerations
- external vendor dependencies

---

# Keep READMEs Practical

The goal of the README is operational effectiveness, not exhaustive documentation.

A good README should help an engineer:

- understand the system quickly
- safely operate the service
- troubleshoot issues
- deploy changes
- identify ownership
- locate deeper documentation if necessary

Repositories linked from Service Atlas should function as the operational home for the executable being modeled.