## Service Tiers

Service Tiers provide a simple, shared way to describe how critical a service is to the overall operation of a system.

Rather than modeling detailed reliability guarantees or enforcing policy, tiers act as **high-level signals** that help teams quickly understand which services matter most and where failures would have the greatest impact. They are intentionally coarse-grained, prioritizing clarity and consistency over precision.

Tiers describe a service’s **intrinsic importance** in steady-state operation and do not account for dependency relationships or change impact. Those concerns are handled separately through other signals, such as Change Risk.


## Tier 1 — Mission Critical
- Core to the platform’s primary purpose
- Outage results in total or near-total platform failure
- High customer, revenue, or availability impact

## Tier 2 — Business Critical
- Platform remains partially functional if down
- Significant degradation of key features or workflows
- High user impact, but not a full outage

## Tier 3 — Supporting
- Enhances or supports core functionality
- Failures are noticeable but tolerable short-term
- Often asynchronous or auxiliary services

## Tier 4 — Non-Critical / Auxiliary
- Minimal operational impact if unavailable
- Internal tools, dashboards, or experimental components

## Why 4 Tiers? 

Service Atlas uses **four service tiers** to balance clarity, usefulness, and long-term maintainability.

Four tiers are enough to express meaningful differences in criticality without introducing artificial precision or classification fatigue. In practice, systems naturally fall into a small number of importance bands, and additional tiers tend to create ambiguity rather than insight.

This model:
- Keeps tier assignment simple and consistent
- Avoids “borderline” classifications common with larger scales
- Maps cleanly to operational thinking (critical, important, supporting, auxiliary)
- Encourages discussion without overfitting or false accuracy

If additional nuance is needed, Service Atlas favors **orthogonal signals** (such as Change Risk or dependency context) over increasing the number of tiers.

The goal is not to perfectly classify services, but to make system importance understandable at a glance.

