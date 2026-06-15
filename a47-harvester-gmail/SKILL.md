---
name: a47-harvester-gmail
description: >
  Search Gmail for intelligence about tracked entities — inbound deal flow, broker emails,
  newsletter mentions, correspondence with targets or advisors. Use whenever the user says
  "harvest Gmail for [entity]", "check email for intel on [entity]", "search my inbox for
  [entity]", "any emails about [entity]", "pull deal flow emails", or any request to
  extract intelligence signals from Gmail into the active domain facility. Requires Gmail MCP.
---

# a47-harvester-gmail

Search Gmail for entity-relevant messages and log substantive intelligence to the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Check for Gmail MCP** — if not connected, tell the user to connect it and stop.
3. **Identify target** — entity name or topic.
4. **Search Gmail** using the Gmail MCP:
   - Query: entity name, domain variations, executive names if known.
   - Scope: sent + received, last 90 days.
5. **Assess each thread**:
   - Inbound deal flow (broker teaser, IM) → high priority: extract entity data, log, offer to create entity record.
   - Outreach response or meeting confirmation → log as `relationship` signal.
   - Newsletter or press release mentioning entity → log as `news` signal.
   - Internal discussion (analyst emails) → log with attribution.
6. **Log signals** via `a47-signal-logger`.
7. **Summarise**:

```
## Gmail Harvest: [Entity]  ·  [Date]

[N] threads found. [M] signals logged.

### Signals Logged
[thread subject] — [date] — [signal type] — [summary]
...

### Deal Flow Found
[If any IMs or teasers found, highlight here for immediate action]
```

## Handling inbound deal flow

If the harvest finds an Information Memorandum or teaser for an entity not yet in the facility,
immediately offer: "Found an IM for [entity name] in your inbox. Would you like me to create
an entity record and extract the key data from it?"

