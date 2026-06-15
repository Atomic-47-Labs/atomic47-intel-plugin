---
name: a47-longlist-builder
description: >
  Build, rank, and save a formal longlist of entities for a specific mandate. Takes
  mandate-match scores as input and produces a structured longlist YAML saved to the
  facility, ready for client-brief to render into a deliverable. Use whenever the user
  says "build longlist for [mandate]", "create longlist", "assemble the longlist",
  "make a candidate list for [mandate]", "longlist for [mandate]", or any request to
  compile a ranked set of target entities for a given opportunity or brief.
  Typically called after a47-mandate-match has scored the universe.
---

# a47-longlist-builder

Compile and persist a ranked longlist for a mandate, with per-entity commentary ready for client use.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load the mandate** — open `{facility_root}/domains/{domain}/mandates/{mandate_id}.yaml`.
3. **Check for existing match scores** — look for `mandate_fit.{mandate_id}` in entity files.
   If no scores exist yet, run `a47-mandate-match` first (or ask the user to do so).
4. **Filter the universe**:
   - Default: include Tier 1 and Tier 2 entities only.
   - Ask user if they want to include Tier 3 or override any exclusions.
   - Apply mandate `criteria.exclusions[]` — hard exclude any entity matching exclusion rules.
5. **Rank the list** — sort by `mandate_fit.{mandate_id}.score` descending. Within the same score, break ties by recency of signals (more recent = higher).
6. **Draft per-entity commentary** for each longlist entry:
   - 2–3 sentence "investment/opportunity thesis" using the entity's profile + signal highlights
   - Lead strength note (what makes them compelling)
   - Key risk or gap
   - Relationship access note (pull from network layer if available)
7. **Save the longlist file** to `{facility_root}/domains/{domain}/longlist/{mandate_id}-v{N}.yaml`:
   ```yaml
   longlist_id: TUL-M-001-LL-v1
   mandate_id: TUL-M-001
   mandate_title: "US CMO — $50-200M EBITDA"
   domain: tulevik
   generated_at: "2026-05-06T10:00:00Z"
   generated_by: "a47-longlist-builder"
   entity_count: 12
   tier_1_count: 4
   tier_2_count: 8
   entries:
     - entity_id: TUL-C-004
       entity_name: Experic LLC
       score: 8.2
       tier: 1
       thesis: "..."
       lead_strength: "..."
       key_risk: "..."
       relationship_access: "..."
     ...
   ```
8. **Update the mandate file** — write the longlist reference to `mandates/{mandate_id}.yaml → longlist[]`.
9. **Present a summary**:

```
## Longlist: [Mandate Title]  ·  [Mandate ID]  ·  v[N]

[N] entities qualified  ·  [T1] Tier 1  ·  [T2] Tier 2

### Tier 1
1. **[Entity Name]** · Score [X]/10
   [thesis]
   Risk: [risk]

### Tier 2
...

Saved to: [mandate_id]-LL-v[N].yaml

Say 'Shortlist memo for [mandate]' to generate the client deliverable.
```

## Versioning

Each time longlist-builder runs for the same mandate, it creates a new version (v2, v3, …) rather than overwriting. This preserves the history of how the candidate set evolved as intel improved.

