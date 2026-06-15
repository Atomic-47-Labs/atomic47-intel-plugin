---
name: a47-intel-brief
description: >
  Generate a morning intelligence briefing for the active domain (or all domains).
  Surfaces new signals since last run, open intel gaps, watchlist flags, regulatory alerts,
  and priority actions for the day. Use whenever the user says "morning briefing",
  "daily brief", "what's new", "catch me up", "intel brief", "what happened overnight",
  "daily update", "what should I focus on today", or any request for a current-state
  summary of intelligence across the tracked universe. This is the daily entry point
  to the system — it orients the analyst and drives the day's priorities.
---

# a47-intel-brief

Produce a concise, actionable daily intelligence briefing from the active domain facility.

## Step-by-step

1. **Resolve facility root** — standard discovery.
2. **Determine scope**:
   - Single domain: active domain as per `active_domain` file.
   - All domains: if user says "all domains" or `active_domain = cross`.
3. **For each domain in scope**, read manifest and load:
   - **New signals** since the last briefing (check `{facility_root}/domains/{domain}/signals/` sorted by `logged_at`, filter to last 24h or since `last_brief_at` in `{facility_root}/domains/{domain}/state.yaml`).
   - **Watchlist entities** — entities with `status: watchlist` in their YAML.
   - **Stale entities** — entities with no signals in >90 days.
   - **Open intel gaps** — aggregate `intel_gaps[]` fields across all entity YAMLs, grouped by priority.
   - **Regulatory flags** — any entity with a regulatory `status` of `OAI`, `VAI`, `warning_letter`, `pending_action`, or equivalent per manifest.
   - **Active mandates** — mandates with `status: active` and their shortlist/longlist counts.
4. **Format the briefing**:

```
# Intelligence Brief  ·  [Domain Name]  ·  [Date]

## 🔴 Critical
[Any regulatory flags, OAIs, warning letters, or urgent negative signals]

## 📡 New Signals  ([N] since last brief)
[Entity] — [signal_type] — [summary]  ([source_date])
...

## 🎯 Active Mandates
[Mandate ID]: [Title]  ·  Longlist: [N]  ·  Shortlist: [N]  ·  [status note]
...

## 👀 Watchlist
[Entity] — last signal [X days ago] — [brief note]
...

## ⚠️ Stale Intel (>90 days)
[Entity] — [days since last signal] — priority gap: [top gap]
...

## 📋 Open Priority Gaps
[Entity] — [gap description]
...

## ✅ Recommended Actions Today
1. [Specific action with entity and method]
2. ...
3. ...
```

5. **Multi-domain briefing** — if scope is all domains, prefix each section with the domain name and add a cross-domain section for any signals or contacts that appear across multiple domains.

6. **Update state** — write `last_brief_at: [timestamp]` to `{facility_root}/domains/{domain}/state.yaml` (create file if missing).

7. **Offer next steps** inline — after each section, suggest the natural follow-on command. E.g., after watchlist: *"Say 'harvest web for [entity]' to refresh any of these."*

## Tone

Brief is the operative word. Each signal entry should be one line. The analyst is a professional — give them the signal and the action, not a lecture. If there's nothing new, say so cleanly.

```
# Intelligence Brief  ·  AimQC  ·  2026-05-06

No new signals in the last 24h. All watchlist entities current.

## ✅ Recommended Actions Today
1. Run regulatory check — 3 entities last checked >30 days ago.
2. Enrich Tier 1 entities for mandate AIM-M-002 (2 financial gaps remain).
```

