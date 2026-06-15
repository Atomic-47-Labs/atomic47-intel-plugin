---
name: a47-monitor-regulatory
description: >
  Check the regulatory status of tracked entities against the bodies configured in the
  active domain's manifest. Supports FDA, HSE, API, USDA, ISO, EPA, and any other
  body with a searchable public database. Use whenever the user says "run regulatory check",
  "FDA check", "HSE check", "regulatory status for [entity]", "compliance check",
  "check for warning letters", "regulatory monitoring", "run the monitor",
  "any regulatory issues", or any request to verify current regulatory standing for
  one or all entities. Also trigger automatically on a schedule if configured.
---

# a47-monitor-regulatory

Check regulatory standing for tracked entities using the regulatory bodies configured in the domain manifest.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load regulatory configuration** from manifest `regulatory`:
   ```yaml
   regulatory:
     enabled: true
     bodies:
       - name: FDA
         type: web_search
         lookup_strategy: fda_inspection_search
         search_url: "https://www.accessdata.fda.gov/scripts/inspsearch/"
         notes: "Search by company name; check NAI/VAI/OAI status"
   ```
3. **Determine scope** — all entities in domain, or a specific entity if named.
4. **For each regulatory body**, for each in-scope entity:
   - Use `lookup_strategy` to determine HOW to check:
     - `fda_inspection_search`: search FDA FEIS for the entity name; look for inspection records, OAI/VAI/NAI classifications, warning letters, import alerts.
     - `web_search`: search `[entity name] [body name] [regulatory action OR compliance OR warning]`.
     - `direct_url`: fetch the configured `search_url` with entity name as query.
   - Capture: inspection date, classification, any active enforcement, warning letter numbers.
5. **Update entity regulatory block**:
   ```yaml
   regulatory:
     FDA:
       status: "VAI"           # NAI / VAI / OAI / unknown / clear / flagged
       last_inspection: "2025-09-12"
       last_checked: "2026-05-06"
       classification: "Voluntary Action Indicated"
       warning_letters: []
       import_alerts: []
       notes: "No current enforcement actions. Previous VAI from 2025 inspection of NJ facility."
   ```
6. **Flag serious findings** — log a signal via `a47-signal-logger` for any:
   - New OAI (Official Action Indicated) or equivalent
   - Active warning letter or import alert
   - Material change from previous run (e.g. NAI → VAI → OAI)
7. **Save a monitoring run record** to `{facility_root}/domains/{domain}/monitoring/{YYYY-MM-DD}-{body}-run.yaml`:
   ```yaml
   run_id: MON-TUL-2026-05-06-FDA
   domain: tulevik
   regulatory_body: FDA
   run_at: "2026-05-06T09:00:00Z"
   entities_checked: 18
   findings:
     - entity_id: TUL-C-007
       entity_name: "Acme Pharma"
       finding: OAI
       severity: high
       detail: "Warning letter issued 2026-04-15"
   ```
8. **Present the results**:

```
## Regulatory Monitor: [Body]  ·  [Domain]  ·  [Date]

Checked [N] entities.

### 🔴 Action Required
[Entity] — [Body]: [status] — [finding detail]
  New signal logged. Mandate impact: [brief note]

### 🟡 Watch — Changed Status
[Entity] — [Body]: was [old status] → now [new status]

### 🟢 Clear — No Issues
[N] entities with clear regulatory standing. [list names]

### ⚪ Unknown — Could Not Verify
[Entity] — no record found. Consider manual check.
```

## Supported lookup strategies

| Strategy | Bodies | Method |
|----------|--------|--------|
| `fda_inspection_search` | FDA | Fetch FDA FEIS database search |
| `hse_check` | UK HSE | Search HSE enforcement notices |
| `api_q1_check` | API | API Q1/Q2 certification registry lookup |
| `web_search` | Any | Web search for entity + body + enforcement terms |
| `manual` | Any | Flag for analyst to check manually; do not auto-search |

Add new strategies by updating the manifest — no skill changes required.

## Scheduling note

If the user asks to schedule this check, use the `schedule` skill to set up a recurring run.
Recommended cadence: weekly for Tier 1 entities on active mandates, monthly for all others.

