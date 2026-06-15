---
name: a47-harvester-xls
description: >
  Extract intelligence from Excel files — target lists, deal trackers, market databases,
  financial models, contact sheets. Use whenever the user uploads or references an Excel
  file and says "process this spreadsheet", "import this list", "harvest this Excel",
  "load these targets from Excel", "extract from this tracker", "import target list",
  or any request to pull entity or signal data from a .xlsx or .xls file.
---

# a47-harvester-xls

Extract structured entity or signal data from Excel spreadsheets into the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Identify the file** — user uploads or references a path.
3. **Use the xlsx skill** to read and parse the file.
4. **Detect sheet structure** — look for patterns:
   - **Target list**: columns like Name, Revenue, EBITDA, Geography, Ownership, Notes → map to entity schema
   - **Deal tracker**: columns like Company, Status, Contact, Stage → map to entities + signals
   - **Contact list**: columns like Name, Title, Company, Email → map to network contacts
   - **Financial database**: revenue/EBITDA tables → map to entity financials
5. **Column mapping** — for each header, map to the closest entity field using the manifest vocabulary. Ask the user for clarification on ambiguous columns.
6. **For each row**, decide:
   - Does this entity already exist in the facility? (match on name)
   - If yes: update with any new/changed fields; log changed fields as signals.
   - If no: create a new entity stub from the row data.
7. **Batch process** — log a summary signal for the import rather than one signal per row.
8. **Summarise**:

```
## Excel Harvest: [Filename]

Processed [N] rows across [M] sheets.
Created: [K] new entity stubs
Updated: [J] existing entities
Skipped: [L] rows (blank, header, or unresolvable)

### Column Mapping Used
[source column] → [entity field]
...

### New Entities Created
[list of names]

### Conflicts (review needed)
[Entity] — imported value differs from existing: [field]: [old] vs [new]
```

