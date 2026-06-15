---
name: a47-harvester-rss
description: >
  Pull intelligence from RSS feeds configured for the active domain. Scans industry
  publications, regulatory agency feeds, trade journals, and deal-flow sources.
  Use whenever the user says "harvest RSS", "check the feeds", "pull industry news",
  "what's new in the feeds", "run the RSS harvest", "check industry publications",
  or any request to pull news from configured feed sources for the active domain.
  Can be scheduled for daily automated runs.
---

# a47-harvester-rss

Pull and process RSS feed entries for the active domain's configured sources.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Load feed URLs** from `{facility_root}/domains/{domain}/config/rss-feeds.yaml`.
   If the config file doesn't exist, check manifest `priority_sources` for feed URLs.
   Create a stub config file and ask the user to populate it if none exists.
3. **Feed config format**:
   ```yaml
   feeds:
     - name: "PharmaTimes"
       url: "https://www.pharmatimes.com/rss.xml"
       relevance: high
       topics: [cmo, cdmo, manufacturing, compliance]
     - name: "FDA Enforcement RSS"
       url: "https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/enforcement-reports/rss.xml"
       relevance: critical
       topics: [regulatory, enforcement]
   ```
4. **Fetch each feed** — fetch the RSS XML, parse entries from the last 7 days (or since `last_rss_run` in domain state).
5. **For each entry**, assess relevance:
   - Does the title or description mention any tracked entity name?
   - Does it match `signal_vocabulary.positive[]` or `signal_vocabulary.negative[]` terms?
   - Is it from a `relevance: critical` source? (Always log these)
6. **Log relevant entries** via `a47-signal-logger`.
7. **Update domain state** — write `last_rss_run: [timestamp]`.
8. **Summarise**:

```
## RSS Harvest  ·  [Domain]  ·  [Date]

Checked [N] feeds. [M] new entries. [K] signals logged.

### Signals Logged
[entity] — [summary] — ([feed name], [pub date])
...

### No Relevant Entries
[N] feeds returned no entity matches.
```

## Scheduling

This harvester is well-suited for daily automated runs. The user can say "schedule daily RSS harvest" to set up a recurring task.

