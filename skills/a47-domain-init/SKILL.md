---
name: a47-domain-init
description: >
  Initialise a new intelligence domain in the atomic47-intel facility. Scaffolds the
  directory structure, walks through the manifest interactively, seeds the first entity
  and mandate records, and sets the new domain as active.

  Trigger on: "initialise domain", "add a domain", "set up [domain name]", "new domain for
  [business unit]", "add AIMQC", "configure FermentDT", "start tracking [topic]", or any
  request to add a new business domain to the intelligence facility.
---

# a47-domain-init — Domain Initialisation

Creates a new domain in the facility from scratch. Run this at the start of a new
domain session — it asks the right questions, writes the manifest, and scaffolds
everything needed for the intelligence skills to work.

## Step 1 — Determine facility root

Find the facility root using the same logic as a47-advisor:
1. `A47_INTEL_ROOT` env var
2. `./a47-intel/` in cwd
3. `~/ATOMIC47/a47-intel/`

If the facility does not exist yet, create it with:
```bash
mkdir -p {facility_root}/{domains,cross-domain/network,cross-domain/signals}
touch {facility_root}/active_domain
```

## Step 2 — Collect domain information

Ask the user (or extract from context) these questions. If the user is in a hurry,
accept rough answers — the manifest can be refined later.

1. **Domain ID** — short machine-readable name, lowercase, no spaces (e.g. `aimqc`, `fermentdt`)
2. **Domain name** — full display name (e.g. "AIMQC — Oil & Gas Construction & Compliance")
3. **What does this domain cover?** — one or two sentences
4. **Who at Atomic 47 owns this domain?** — name + role
5. **ID prefix** — 3 characters for entity/mandate IDs (e.g. AIM, FRM, AKB)
6. **What do we call the things we track?** — "Target" / "Contractor" / "Prospect" / etc.
7. **What do we call opportunities?** — "Mandate" / "Bid" / "Campaign" / etc.
8. **What are we looking for?** — 2-3 entity types (e.g. construction contractors, inspection firms)
9. **What kinds of opportunities exist?** — 2-3 types (e.g. project bids, partnerships)
10. **How do we score fit?** — offer the default rubric (strategic fit 30%, capability 30%,
    financial 20%, relationship 20%) or ask for domain-specific criteria
11. **Regulatory monitoring needed?** — if yes, which body (FDA / HSE / API / USDA / ISO / EPA / other)
12. **Key signal types?** — what counts as positive/negative intel in this domain

## Step 3 — Scaffold directories

```bash
mkdir -p {facility_root}/domains/{domain_id}/{entities,mandates,signals,network,monitoring,longlist,reports}
```

## Step 4 — Write manifest.yaml

Write `{facility_root}/domains/{domain_id}/manifest.yaml` using the collected answers.
Use `schemas/templates/manifest.template.yaml` as the base and fill in all fields.

## Step 5 — Seed first entity (optional)

If the user mentions any known companies or targets, create the first entity record:
- Use `schemas/templates/entity.template.yaml` as base
- Assign ID: `{PREFIX}-C-001`
- Filename: `{PREFIX}-C-001-{slug}.yaml`
- Save to `domains/{domain_id}/entities/`

## Step 6 — Seed first mandate (optional)

If the user describes an active opportunity or campaign, create the first mandate:
- Use `schemas/templates/mandate.template.yaml` as base
- Assign ID: `{PREFIX}-M-001`
- Save to `domains/{domain_id}/mandates/{PREFIX}-M-001.yaml`

## Step 7 — Set as active domain

Write `{domain_id}` to `{facility_root}/active_domain`.

## Step 8 — Confirm and summarise

Output a summary:
```
✅ Domain initialised: {domain_name}
   ID: {domain_id}   Prefix: {PREFIX}
   Entity type: {entity_label}  |  Opportunity type: {mandate_label}
   Scoring: {N} criteria
   Regulatory: {enabled/disabled}
   First entity: {ID} (if seeded)
   First mandate: {ID} (if seeded)

Active domain set to: {domain_id}

Next steps:
  • "Look up [company name]" — add entities
  • "Log signal — [intel]" — start collecting intelligence
  • "Run regulatory check" — verify regulatory standing (if enabled)
  • "Build longlist for {PREFIX}-M-001" — score entities against the mandate
```
