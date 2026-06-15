---
name: a47-harvester-files
description: >
  Process intelligence from local files in any format — text notes, Word docs, CSV exports,
  saved web pages, meeting notes. Use whenever the user references a local file or folder
  and says "harvest these files", "process my notes", "import this folder", "extract intel
  from these documents", "process these files", "read my notes on [entity]", or any request
  to pull intelligence from files stored locally rather than fetched from the web or an API.
---

# a47-harvester-files

Scan and extract intelligence from one or more local files and log signals to the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery.
2. **Identify target files** — the user may provide:
   - A single file path
   - A folder path (scan all supported files within it)
   - A description ("my notes folder", "the downloads folder")
3. **Supported formats** — process based on extension:
   - `.txt`, `.md` — plain text, parse directly
   - `.docx` — use docx skill to extract content
   - `.pdf` — delegate to `a47-harvester-pdf`
   - `.xlsx`, `.xls` — delegate to `a47-harvester-xls`
   - `.csv` — parse as tabular data, similar to xls
   - `.html` — extract visible text
4. **For each file**, extract any intelligence signals — look for:
   - Entity names matching the tracked universe
   - Signal vocabulary terms from the manifest
   - Dates, financial figures, named individuals
   - Meeting notes format → extract action items and intel as separate signals
5. **Log signals** via `a47-signal-logger`.
6. **Summarise**:

```
## File Harvest: [path/folder]

Processed [N] files. [M] signals logged across [K] entities.

[Entity] — [N] signals — [brief summary of key findings]
...

### Files with No Relevant Intel
[list]
```

