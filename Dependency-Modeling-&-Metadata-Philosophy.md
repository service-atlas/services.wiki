# Dependency Modeling Philosophy

## Overview

Service Atlas models operational relationships between independently deployable executables.

The purpose of the graph is to answer questions such as:

- What business capabilities are affected if this system stops operating?
- What downstream systems depend on this executable?
- What is the operational blast radius of a failure?
- Which teams are impacted by an outage or deployment?
- How do requests, events, or data flow through the platform?

Service Atlas is intentionally focused on runtime operational topology, not source-level dependency management.

---

# What Is A Service?

In Service Atlas, a service is an independently deployable executable or runtime system.

A service:

- operates independently
- can fail independently
- communicates across a runtime boundary
- participates in operational traffic flow
- creates observable operational impact
- can affect business capabilities if unavailable

Examples include:

- HTTP APIs
- gRPC services
- workers
- message consumers
- databases
- caches
- event processors
- queue systems

Dependencies in Service Atlas represent runtime operational relationships between independently operating systems.

For example:

```text
Frontend -> API Gateway
API Gateway -> Auth Service
Checkout Service -> Payments Service
Worker -> Kafka
```

If Service A depends on Service B, Service A may become degraded or unavailable while Service B continues operating independently.

This runtime independence is the defining characteristic of a Service Atlas dependency.

---

# Libraries Are Not Services

Libraries, packages, and SDKs are intentionally out of scope for Service Atlas.

Libraries are not independently deployable systems. They are implementation details embedded within deployed artifacts.

Unlike services, libraries:

- cannot operate independently
- do not communicate across runtime boundaries
- do not independently receive traffic
- do not independently fail
- do not participate directly in operational topology
- do not create standalone business impact

Most importantly, library relationships typically do not meaningfully answer the core question Service Atlas is designed around:

> "If this executable stops operating, what are the business and operational effects?"

Library dependency tracking tends to answer a very different question:

> "Who uses version X of library Y?"

That problem space is fundamentally different from operational topology management and is intentionally not a focus of Service Atlas.

---

# Why Library Modeling Is Discouraged

Tracking libraries across an organization introduces significant coordination and maintenance overhead while providing limited operational value.

In practice:

- library versions drift
- upgrades are inconsistently applied
- transitive dependencies become noisy
- dependency graphs rapidly become cluttered
- ownership boundaries become unclear

Organizations frequently end up in long-term version fragmentation where many teams use different versions of the same dependency and rarely prioritize coordinated upgrades unless forced by a critical security issue.

This creates large amounts of metadata that do not materially improve operational understanding or blast radius analysis.

As a result, Service Atlas intentionally avoids becoming:

- an SBOM platform
- a package inventory system
- a software composition analysis tool
- a dependency version tracker

The operational graph should remain focused on runtime systems and their interactions rather than internal implementation details of deployed artifacts.

---

# Dependency Philosophy

Service Atlas models runtime dependencies between independently operating systems.

The graph is intended to represent:

- operational communication
- runtime coupling
- failure propagation
- ownership boundaries
- deployment relationships
- operational blast radius

Not:

- package dependency trees
- source imports
- build-time dependencies
- transitive library graphs
- language package metadata

A useful rule of thumb:

> If two systems communicate over a runtime protocol boundary, the relationship likely belongs in Service Atlas.

> If the relationship only exists inside a compiled or deployed executable, it likely does not.

---

# Non-Goals

Service Atlas is not intended to replace:

- package registries
- software composition analysis (SCA) platforms
- SBOM management systems
- dependency vulnerability scanners
- API documentation systems
- developer portals
- source code indexing systems

The platform is intentionally optimized for operational visibility and runtime topology rather than exhaustive software inventory management.