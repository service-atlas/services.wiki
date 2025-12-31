## Interpreting Large Change Risk Scores

Change Risk scores are **compositional and unbounded by design**. As dependency count and dependent criticality increase, scores can grow large. This is expected and intentional.

It is important to understand that the **absolute number is less important than what it represents structurally**.

---

## What a Large Score Means

A high numeric score does **not** mean:

- The service is “twice as risky” as a service with half the score
- The system is broken or misconfigured
- The thresholds are incorrect

Instead, a large score indicates:

- Many services depend on this service
- Important services depend on it
- Those dependencies are close in the graph
- Failures or changes could cause **cascading system-wide impact**

In other words, large scores reflect **dependency concentration**.

---

## Why There Is No Upper Bound

Change Risk scores are built from:
- A base score (service tier)
- Weighted contributions from dependent services
- Limited dependency depth traversal

As systems grow, certain services naturally become:
- Shared infrastructure
- Central databases
- Cross-cutting platforms

These services will accumulate higher scores over time. There is no meaningful “maximum” value, and the score is not intended to converge toward one.

---

## Examples

### Example 1: Moderate Score, Local Impact
- Tier 3 service
- 2 Tier 3 dependents

```
Base: 10
Dependencies: 5 + 5
Total: 20 → Low Change Risk
```

Interpretation:  
Changes are unlikely to affect critical workflows.

---

### Example 2: High Score, Broad Impact
- Tier 3 service
- 3 Tier 1 dependents
- 5 Tier 2 dependents

```
Base: 10
Dependencies: (20 × 3) + (12 × 5) = 120
Total: 130 → High Change Risk
```

Interpretation:  
Although the service itself is not Tier 1, it sits at the center of critical workflows. Changes warrant significant care.

---

### Example 3: Very High Score, Structural Linchpin
- Tier 2 database
- 10 direct dependents
- Several indirect Tier 1 dependencies

```
Base: 25
Direct dependencies: 120+
Indirect dependencies: 30+
Total: 200+ → High Change Risk
```

Interpretation:  
This service represents a foundational system component. The large score highlights its role as a dependency linchpin rather than a different category of risk.

---

## Risk Bands vs Numeric Scores

Change Risk is ultimately expressed as one of three qualitative bands:

- `low`
- `medium`
- `high`

Once a service reaches the **High** band, larger scores typically indicate **greater dependency density**, not a different risk classification.

The numeric score exists to:
- Explain *why* a service is high risk
- Compare relative centrality within the same system
- Identify outliers and hidden linchpins

---

## Key Takeaway

Change Risk scores should be read **relatively, not absolutely**.

A very large score is not a problem to be normalized away — it is a signal that the service plays a critical structural role in the system and deserves careful consideration during changes.
