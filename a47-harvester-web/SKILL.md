---
name: a47-harvester-web
description: >
  Harvest intelligence from the web for a specific entity or topic in the active domain.
  Searches news, company sites, press releases, LinkedIn announcements, and industry sources.
  Use whenever the user says "harvest web for [entity]", "search web for [entity]",
  "look up news on [entity]", "find recent news about [entity]", "web search [entity]",
  "what's new on [entity]", "research [entity] online", or any request to gather fresh
  intelligence from public web sources about a tracked entity or domain topic.
---

# a47-harvester-web

Search the web for intelligence signals about a named entity or topic and log findings.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Identify target** — entity name/ID or open topic.
3. **Load the entity profile** if it exists — use existing intel to sharpen search queries and avoid duplicate signals.
4. **Read domain manifest** — use `signal_vocabulary` and `priority_sources` to guide search terms.
5. **Construct search queries** (run 3–5 varied searches):
   - `[entity name] [year] news`
   - `[entity name] [primary sector from manifest] acquisition OR partnership OR expansion`
   - `[entity name] [regulatory body from manifest] inspection OR warning OR compliance`
   - `[entity name] leadership OR executive OR CEO OR hire`
   - `[entity name] revenue OR EBITDA OR funding OR investment`
6. **Fetch and assess each result** — for each meaningful result:
   - Is this new intel not already captured in the entity's signal log?
   - Does it relate to the signal vocabulary (positive, negative, neutral terms)?
   - What is the publication date?
7. **For each substantive finding**, call `a47-signal-logger` with the structured signal.
8. **Summarise the harvest**:

```
## Web Harvest: [Entity Name]  ·  [Date]

Searched [N] queries. Found [M] new signals.

### Signals Logged
[signal_type] — [summary] — ([source], [date])
...

### Already Known / Duplicates
[N] results already captured.

### Gaps Still Open
[List any gaps from entity profile that the harvest did not close]

Recommended follow-up: [e.g., "Harvest RSS for industry publications covering this sector"]
```

## Search principles

- Prefer sources with dates. Undated content gets logged with `source_date: unknown`.
- Industry trade publications often have earlier/better coverage than general news. Use manifest `priority_sources` to guide which outlets to check first.
- If the entity has a known PE sponsor, also search `[sponsor name] portfolio [entity name]` — PE firms often publish deal news before target companies do.

