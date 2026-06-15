---
name: a47-harvester-pdf
description: >
  Extract intelligence from PDF documents — information memoranda, inspection reports,
  capability statements, annual reports, due-diligence materials. Use whenever the user
  uploads or references a PDF and says "process this PDF", "extract intel from this PDF",
  "harvest this document", "what's in this IM", "read this inspection report",
  "extract data from this report", or any request to pull structured intelligence
  from a PDF file into the active domain facility.
---

# a47-harvester-pdf

Extract structured intelligence signals from a PDF document and log them to the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Identify the PDF** — user uploads, drops, or references a file path.
3. **Determine document type** — infer from filename, first page, and content:
   - Information Memorandum (IM) / CIM
   - Inspection report (FDA, HSE, API, etc.)
   - Annual report / financial statement
   - Capability statement / company profile
   - Industry research / market report
   - Other
4. **Extract content** — read the PDF using appropriate tools (pdf skill).
5. **Parse by document type**:
   - **IM/CIM**: entity name, entity type, financial summary (revenue, EBITDA, EV guidance), ownership, strategic highlights, facilities, customers, management team, investment thesis. Create or update entity record.
   - **Inspection report**: entity name, regulatory body, inspection date, classification, findings, corrective actions required. Log as regulatory signal.
   - **Annual report**: revenue, EBITDA, employees, key events, strategic direction. Log financial signals.
   - **Capability statement**: entity type, services/products, certifications, customers, geographies. Create stub entity or enrich existing.
   - **Market report**: log as domain-level context signal (not entity-specific).
6. **Log all extracted signals** via `a47-signal-logger`.
7. **If the document is an IM/CIM**, offer to create a full entity record pre-populated from the document.
8. **Summarise extraction**:

```
## PDF Harvest: [Document Name]

Document type: [type]
Entity: [name] (created/updated)
[N] signals logged.

### Key Extractions
[financial metrics if extracted]
[regulatory findings if extracted]
[key signals]

### Gaps Remaining
[What the document didn't cover that's still in the entity's gap list]
```

