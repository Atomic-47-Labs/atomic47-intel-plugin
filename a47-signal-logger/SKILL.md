---
name: a47-signal-logger
description: >
  Record a new intelligence signal into the active domain facility and attach it to
  one or more entities. Called automatically by all harvesters after processing source
  material. Also triggered directly when the user says "log signal", "add intel",
  "record that [entity] did X", "note that", "log this", "capture that",
  or any statement of new information about a tracked entity that should be preserved.
  This is the write-head of the entire intelligence system — every piece of new intel
  flows through here.
---

# a47-signal-logger

Write a structured signal record to the facility and enrich the linked entity records.

## Input

A signal can arrive from:
- **Harvester output**: structured dict from any harvester skill
- **Direct user statement**: "Log signal — Experic hired a new QA director"
- **Paste/upload**: raw text, URL, or document the user drops into chat

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Parse signal content**. Extract or infer:
   - `entity_name` — which entity does this concern? If ambiguous, ask.
   - `signal_type` — classify from manifest `signal_vocabulary` or use generic types:
     `leadership_change`, `regulatory_action`, `financial_event`, `m_and_a`, `partnership`,
     `product_launch`, `capacity_change`, `compliance_event`, `news`, `relationship`, `other`
   - `sentiment` — `positive`, `negative`, `neutral` (relative to mandate fit)
   - `summary` — 1–2 sentence description of what happened
   - `source` — URL, document name, or "analyst note"
   - `source_date` — when did this happen/publish? Estimate if not stated.
3. **Resolve entity ID** — match `entity_name` against entity files. If no match exists and the signal is substantive, offer to create a stub entity record first.
4. **Write the signal file** to `{facility_root}/domains/{domain}/signals/{YYYY-MM}/`.
   File name: `{entity_id}-{YYYYMMDD}-{signal_type}-{short_slug}.yaml`
   ```yaml
   signal_id: SIG-{domain_prefix}-{timestamp}
   entity_id: TUL-C-004
   entity_name: Experic LLC
   signal_type: leadership_change
   sentiment: positive
   summary: "Experic hired a new VP of Quality Assurance from PCI Pharma Services."
   detail: "[full text or notes if available]"
   source: "https://..."
   source_date: "2026-04-30"
   logged_at: "2026-05-06T14:22:00Z"
   logged_by: "analyst"
   gaps_closed: []
   mandate_relevance: []
   ```
5. **Enrich the entity record** — open `{facility_root}/domains/{domain}/entities/{entity_id}.yaml` and:
   - Append the signal reference to `signals[]`
   - If the signal closes a known `intel_gap`, remove that gap and add to `gaps_closed`
   - If the signal is directly relevant to a mandate fit criterion, note it under the entity's `mandate_fit.{mandate_id}.signal_notes`
6. **Cross-domain check** — if `entity_id` appears in `{facility_root}/cross-domain/network/` contacts, also append a lightweight signal reference there.
7. **Confirm** with a brief summary:
   ```
   ✅ Signal logged: [signal_type] · [entity_name] · [sentiment]
   [summary]
   Gaps closed: [list or none]
   Mandate relevance: [list or none]
   ```

## Batch mode

If a harvester delivers multiple signals at once (array), process them sequentially and emit a single batch summary at the end:
```
✅ Logged 7 signals across 4 entities:
  • Experic LLC: 2 signals (1 positive, 1 neutral)
  • Halo Pharma: 3 signals (2 positive, 1 negative)
  ...
```

## Quality principles

- Prefer specificity. "Revenue grew 12% in 2025 to $48M" is more valuable than "revenue grew".
- Always record `source` — unattributed intel degrades trust over time.
- Sentiment is relative to the domain's mandate context, not general business health.
  A company filing for bankruptcy could be a positive signal in an M&A distressed-assets mandate.

