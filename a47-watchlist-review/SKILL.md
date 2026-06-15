---
name: a47-watchlist-review
description: >
  Review all watchlisted entities in the active domain, surface staleness, missing data,
  priority gaps, and recent signal changes. Produces a prioritised remediation list of
  what to research next. Use whenever the user says "watchlist review", "watchlist status",
  "what entities need attention", "stale entities", "what's going stale", "missing data
  report", "intel health check", "what should I research next", "coverage review",
  or any request to assess the current health and completeness of the tracked entity universe.
---

# a47-watchlist-review

Audit the tracked entity universe for staleness, gaps, and priority actions.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load all entities** from `{facility_root}/domains/{domain}/entities/*.yaml`.
3. **For each entity**, assess:
   - **Signal freshness**: days since most recent signal. Thresholds:
     - 0–30 days → 🟢 Current
     - 31–60 days → 🟡 Aging
     - 61–90 days → 🟠 Stale
     - 90+ days → 🔴 Critical / no coverage
   - **Intel gap count**: number of items in `intel_gaps[]`
   - **Mandate relevance**: is this entity on a Tier 1 or 2 longlist for any active mandate?
   - **Regulatory watch**: is any regulatory body status `pending`, `unknown`, or `flagged`?
   - **Profile completeness**: are key financial fields (revenue, EBITDA) populated?
4. **Compute a "priority to refresh" score** for each entity:
   - Mandate relevance × staleness × gap count → sort descending
   - High mandate relevance + high staleness = most urgent
5. **Present the review**:

```
## Watchlist Review  ·  [Domain Name]  ·  [Date]

### 🔴 Critical — No Coverage (90+ days)
| Entity | Last Signal | Gaps | Mandate Tier | Action |
|--------|-------------|------|--------------|--------|
...

### 🟠 Stale — Action Needed (61–90 days)
...

### 🟡 Aging — Monitor (31–60 days)
...

### 🟢 Current — No action required
[N] entities current. [list names only]

---

### Priority Gap List
1. [Entity] — [gap description] — [suggested harvest method]
2. ...

### Regulatory Watch
[Entity] — [body] — [status] — last checked [date]
...

### Recommended Harvest Queue
[Ordered list of "harvest web/rss/pdf for [entity]" commands to run]
```

6. **Update entity status** — for any entity with 90+ day staleness that was previously `watchlist`, write a `review_note` to the entity YAML flagging the coverage gap.
7. **Cross-domain note** — if any entity appears on active mandates across multiple domains, flag it as a cross-domain priority.

## Philosophy

The watchlist review is not a performance report — it's a prioritisation tool. The analyst doesn't have infinite research hours. The skill's job is to surface *which* entities deserve attention *now*, given mandate urgency and intel freshness, and to make the next action obvious.

