## Change Risk

Change Risk is a heuristic signal that describes **how risky it is to modify a service**, based on its criticality and its position in the dependency graph.

It is designed to answer a simple question:

> *“If this service changes, how likely is that change to cause cascading impact across the system?”*

In practice, the underlying score also acts as a **relative indicator of potential operational impact**:

> *“If this service changes or fails, how broadly could that impact the system?”*

Higher scores indicate services that occupy more central or heavily depended-upon positions in the system, where changes or failures are more likely to cause cascading effects.

Change Risk is **advisory**, not predictive. It exists to support human judgment and discussion, not to enforce policy or guarantee outcomes.

---

## What Change Risk Is (and Is Not)

### Change Risk *is*:
- A qualitative signal (`low`, `medium`, `high`)
- Derived from service tier and dependencies
- Deterministic and explainable
- Focused on potential blast radius

### Change Risk *is not*:
- A measure of code quality
- A reliability or availability score
- A replacement for testing, review, or operational judgment
- A prediction of incidents or failures

---

## Inputs Used in Calculation

Change Risk is derived from the following data:

1. **Service Tier**  
   The intrinsic criticality of the service (Tier 1–4).

2. **Incoming Dependencies**  
   Services that depend on the service being evaluated:
   ```
   (DependentService)-[:DEPENDS_ON]->(Service)
   ```

3. **Dependent Service Tier**  
   The tier of each dependent service.

4. **Dependency Proximity**
   - Direct dependents (depth 1)
   - Indirect dependents (depth 2)

Only **incoming dependencies** are considered, as they define blast radius.

---

## Scoring Model

Change Risk is computed internally using a numeric score, which is then mapped to a qualitative risk level.

### Base Score (Service Tier)

| Tier | Description         | Base Score |
|----:|---------------------|-----------:|
| 1   | Mission Critical    | 40         |
| 2   | Business Critical   | 25         |
| 3   | Supporting          | 10         |
| 4   | Non-Critical        | 5          |

---

### Dependency Impact Score (Direct Dependents)

For each **direct dependent** service:

| Dependent Tier | Score Added |
|---------------:|------------:|
| Tier 1         | +20         |
| Tier 2         | +12         |
| Tier 3         | +5          |
| Tier 4         | +2          |

This reflects how much downstream importance relies on the service.

---

### Dependency Depth Weighting

To balance accuracy and performance:

- Direct dependents (depth 1): **100% weight**
- Indirect dependents (depth 2): **50% weight**
- Dependencies at depth ≥ 3: **ignored**

This captures near-term blast radius without allowing unbounded graph expansion.

---

## Risk Bands

The final numeric score is mapped to a qualitative Change Risk level:

| Total Score | Change Risk |
|------------:|-------------|
| 0–29        | Low         |
| 30–69       | Medium      |
| 70+         | High        |

Only the qualitative value is intended for most user-facing use cases.

---

## Interpreting Change Risk

Change Risk should be read as a **directional indicator**, not an absolute truth.

Some common interpretations:

- **Low Change Risk**  
  Changes are unlikely to impact critical services or core workflows.

- **Medium Change Risk**  
  Changes may affect important functionality and should be reviewed carefully.

- **High Change Risk**  
  Changes have the potential to cause widespread or cascading impact and warrant additional scrutiny.

---

## Relationship to Service Tiers

Service Tiers and Change Risk are intentionally separate concepts:

- **Service Tier** describes *how important a service is by itself*.
- **Change Risk** describes *how risky it is to change that service*, given who depends on it.

This separation allows Service Atlas to surface important patterns, such as:
- Supporting services with high change risk (hidden linchpins)
- Critical services with low change risk (well-isolated cores)

---

## Design Philosophy

Change Risk favors:
- Transparency over precision
- Heuristics over enforcement
- Explainability over automation

The scoring model and thresholds are documented so they can be understood, discussed, and evolved over time as systems and needs change.

