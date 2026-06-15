---
name: a47-client-brief
description: >
  Generate a polished client-ready deliverable from the active domain's longlist and
  mandate data. Produces a Word .docx (or Markdown) shortlist memo suitable for sharing
  with clients, partners, or internal stakeholders. Use whenever the user says
  "shortlist memo for [mandate]", "client brief for [mandate]", "build the report",
  "generate the deliverable", "prepare the brief", "draft the memo", "write up the
  longlist", "client-ready output for [mandate]", or any request to produce a
  formatted document from the intelligence gathered.
---

# a47-client-brief

Produce a formatted, shareable brief document from mandate and longlist data.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load the mandate** — open `{facility_root}/domains/{domain}/mandates/{mandate_id}.yaml`.
3. **Load the most recent longlist** — find the highest-version longlist YAML for the mandate.
   If none exists, offer to run `a47-longlist-builder` first.
4. **Load entity details** for each entry in the longlist — open entity YAMLs to pull fresh profile data.
5. **Determine output format** — default: `.docx` using the `docx` skill. Markdown if user requests.
6. **Read the docx skill** at `/var/folders/.../skills/docx/SKILL.md` (or equivalent) before writing output.
7. **Compose the document** using this structure:

---

```
[confidentiality_header from manifest]

[client_brief_title from manifest]
[Mandate Title]

Prepared by: Atomic 47
Date: [date]
Mandate Reference: [mandate_id]

EXECUTIVE SUMMARY
[2–3 paragraph synthesis: opportunity size, what we're looking for, how many candidates 
identified, what the top tier looks like, recommended next steps]

MANDATE CRITERIA
Opportunity Type: [opportunity_type label]
Geography: [geographic_scope]
Size: [size_range]
Must-haves: [list]
Nice-to-haves: [list]
Exclusions: [list]

CANDIDATE OVERVIEW
[N] total candidates identified across [tiers] tiers.
[Brief para on the quality of the opportunity set]

TIER 1 — PRIORITY CANDIDATES

[For each Tier 1 entity:]
──────────────────────────────
[Entity Name]                           Score: [X]/10
[Entity Type] · [Geography] · Est. [Revenue]
─────────────────────────────────────────────────────
Thesis:
[2–3 sentences on why this entity fits the mandate]

Key Metrics:
• Revenue: [value]   • EBITDA: [value]   • EV: [value]
• Ownership: [type]  • Exit window: [window]

Regulatory: [summary status for relevant bodies]

Relationship Access:
[warm intro path if available, or "direct outreach recommended"]

Recommended Approach:
[1-sentence suggested next step]

TIER 2 — SECONDARY CANDIDATES
[Same format, condensed to one paragraph per entity]

APPENDIX: SCORING METHODOLOGY
[Table of scoring criteria with weights from manifest]
[Brief explanation of scoring approach]

NEXT STEPS
1. [Specific recommended action]
2. ...
```

---

8. **Save the document** to `{facility_root}/domains/{domain}/reports/{mandate_id}-brief-v{N}.docx`.
9. **Update the mandate file** with the report reference.
10. **Present the document link** to the user and summarise in one sentence.

## Confidentiality

Always use the manifest's `deliverables.confidentiality_header` at the top of the document.
If not set in manifest, use: *"CONFIDENTIAL — Prepared for internal use only. Not for distribution."*

## Tone

Professional advisory tone. This document represents Atomic 47 to external counterparties.
Write entity theses as opportunity arguments, not just profile summaries.
Avoid jargon that wouldn't be clear to a sophisticated non-specialist reader.

