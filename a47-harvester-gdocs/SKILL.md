---
name: a47-harvester-gdocs
description: >
  Pull intelligence from Google Docs, Sheets, and Drive files — deal memos, research
  notes, shared target lists, meeting notes stored in Drive. Use whenever the user says
  "harvest Google Docs", "pull from Drive", "check my Drive notes on [entity]",
  "process the Google Sheet", "harvest the GDoc", or any request to extract intelligence
  from Google Drive documents into the active domain facility. Requires Google Drive MCP.
---

# a47-harvester-gdocs

Extract intelligence from Google Drive files and log signals to the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery.
2. **Check for Google Drive MCP** — if not connected, tell the user to connect it and stop.
3. **Identify target** — file ID, URL, or search query provided by the user.
4. **Fetch the document** using the Google Drive MCP tool.
5. **Extract content** — same logic as `a47-harvester-files` for the document type.
6. **Log signals** via `a47-signal-logger`.
7. **Summarise** with file name, signals logged, and entities updated.

## Batch mode

If user says "check all Drive files tagged [entity]" or provides a folder, search Drive for files
matching the entity name, process each, and emit a batch summary.

