---
name: a47-mandate-match
description: >
  Score and rank all tracked entities against a specific mandate (buy-side brief,
  partnership criteria, vendor requirements, programme opportunity) in the active domain.
  Use whenever the user says "match entities to [mandate]", "score against [mandate]",
  "who fits [mandate]", "rank targets for [mandate]", "which entities qualify for [mandate]",
  "candidates for [mandate]", or any request to evaluate the tracked universe against
  a set of stated criteria. Also trigger when starting a new mandate and the user wants
  to see initial fit scores across the entity library.
---

# a47-mandate-match

Evaluate every entity in the active domain against a mandate's criteria and return a ranked, scored list.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load the mandate**:
   - If user gave an ID (e.g. `TUL-M-001`), open `{facility_root}/domains/{domain}/mandates/{id}.yaml`.
   - Otherwise list available mandates and ask the user to pick one, or offer to create a new one.
3. **Read the scoring rubric** from `domains/{domain}/manifest.yaml → scoring_rubric.criteria[]`.
   Each criterion has: `name`, `label`, `description`, `weight`, `score_guide`.
   Weights must sum to 1.0. If they don't, warn and normalise.
4. **Load all entities** from `{facility_root}/domains/{domain}/entities/*.yaml`.
5. **For each entity**, score each rubric criterion on a 0–10 scale using the `score_guide` and available entity data. Apply weights:
   ```
   total_score = sum(criterion.weight × criterion_score for each criterion)
   ```
   Assign tier:
   - 8.0–10.0 → **Tier 1** (strong fit)
   - 6.0–7.9  → **Tier 2** (moderate fit)
   - 4.0–5.9  → **Tier 3** (marginal)
   - < 4.0    → **Below threshold**
6. **Write scores back** to each entity's `mandate_fit.{mandate_id}` block in its YAML file:
   ```yaml
   mandate_fit:
     TUL-M-001:
       score: 7.4
       tier: 2
       scored_at: "2026-05-06"
       criteria:
         strategic_fit: 8
         capability_match: 7
         financial_profile: 6
         relationship_access: 9
   ```
7. **Present the ranked results**:

```
## Mandate Match: [Mandate Title]  ·  [Mandate ID]

Scored [N] entities against [M] criteria.

### Tier 1 — Strong Fit
| Entity | ID | Score | Key strength |
|--------|----|-------|--------------|
...

### Tier 2 — Moderate Fit
...

### Tier 3 — Marginal
...

### Below Threshold (not shown by default — ask to see)

### Scoring Notes
[Brief note on any entity where data gaps forced assumptions]
```

8. **Offer next steps**:
   - "Build a ranked longlist from Tier 1 + 2 → say 'Build longlist for [mandate]'"
   - "Enrich gaps for Tier 1 entities → say 'Harvest web for [entity]'"
   - "Adjust scoring weights → say 'Update mandate criteria for [mandate]'"

## Scoring guidance

Be transparent about uncertainty. If an entity is missing data for a criterion, note it and score conservatively (assume 3–4 unless evidence suggests otherwise). A gap is an opportunity to harvest more intel, not a reason to exclude.

Use the manifest's `signal_vocabulary.positive[]` and `negative[]` words as additional signal when reading entity notes and recent signals.

