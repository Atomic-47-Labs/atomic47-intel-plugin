---
name: a47-entity-lookup
description: >
  Look up any tracked entity (company, target, partner, vendor, project, contact)
  in the active domain facility. Returns the full profile including financial snapshot,
  mandate fit scores, regulatory status, intel gaps, and recent signals.
  Use whenever the user says "look up X", "what do we know about X", "tell me about X",
  "entity profile for X", "pull up X", "check X", or any request to retrieve everything
  known about a specific named target in any Atomic 47 domain.
---

# a47-entity-lookup

Retrieve, display, and annotate a full entity record from the active domain.

## Step-by-step

1. **Resolve the facility root** — check `A47_INTEL_ROOT` env → `./a47-intel/` → `~/ATOMIC47/a47-intel/`.
2. **Determine the active domain** — read `{facility_root}/active_domain` or infer from context or ask.
3. **Read the domain manifest** at `{facility_root}/domains/{domain}/manifest.yaml`.
   Pull: `vocabulary.entity_label`, `vocabulary.entity_plural`, `id_prefix`, and regulatory body names.
4. **Find the entity file**:
   - If user gave an ID (e.g. `TUL-C-004`), open `{facility_root}/domains/{domain}/entities/{id}.yaml` directly.
   - Otherwise scan all entity YAML files; match on `name` (case-insensitive, partial ok).
   - If multiple matches, list them and ask the user to pick one.
   - If zero matches, say so and offer to create a stub.
5. **Load recent signals** — scan `{facility_root}/domains/{domain}/signals/` for entries where `entity_id` matches. Grab the 5 most recent by `logged_at`.
6. **Display the profile** in this structure:

```
## [Entity Name]  ·  [ID]  ·  [Status]

### Profile
[entity_type label from manifest]  |  [geography]  |  [founded]

[summary paragraph]

### Financials
Revenue: [value]  |  EBITDA: [value]  |  EV: [value]
Ownership: [type]  |  PE Firm: [firm]  |  Hold: [years] yrs  |  Exit window: [window]

### Mandate Fit
[For each mandate_fit entry:]
  [mandate_id]: [score]/10 · [tier] — [one-line criteria summary]

### Regulatory Status
[For each regulatory body in manifest:]
  [body name]: [status]  ([last checked])

### Recent Signals  (last 5)
[date]  [signal_type]  —  [summary]  ([source])
...

### Intel Gaps
[bullet list of gaps]

### Sources
[list of source URLs/documents with dates]
```

7. **Flag stale data** — if any field in `profile` or `financials` is blank or the entity has had no signals in >90 days, add a ⚠️ warning after the relevant section.
8. **Suggest next actions** — based on gaps and mandate fit, offer 2–3 concrete next steps, e.g. "Harvest web for recent news", "Run regulatory check", "Add to longlist for [mandate]".

## Notes

- Use the vocabulary from the manifest when labelling things. If the domain calls entities "assets" and mandates "programmes", use those words.
- If the user is in cross-domain mode (`active_domain = cross`), search ALL domain entity directories and present results grouped by domain.
- Never expose internal file paths to the user. Refer to entities by name and ID only.
