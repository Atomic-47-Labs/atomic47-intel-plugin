---
name: a47-harvester-slack
description: >
  Search Slack channels for intelligence signals about tracked entities and log them
  to the active domain facility. Pulls deal discussions, market colour, analyst comments,
  and meeting notes shared via Slack. Use whenever the user says "harvest Slack for
  [entity]", "check Slack for intel on [entity]", "search Slack for [entity]",
  "what's been said on Slack about [entity]", or any request to pull intelligence
  signals from Slack into the facility. Requires Slack MCP.
---

# a47-harvester-slack

Search Slack for entity mentions and log substantive signals to the facility.

## Step-by-step

1. **Resolve facility root and domain** — standard discovery. Read manifest.
2. **Check for Slack MCP** — if not connected, tell the user to connect it and stop.
3. **Identify target** — entity name or topic.
4. **Search Slack** using the Slack MCP search tools:
   - Search for entity name across all accessible channels.
   - Also search for aliases, abbreviated names, or ticker symbols if known.
   - Filter to messages from the last 90 days (or since last Slack harvest for this entity).
5. **For each relevant message thread**:
   - Is it substantive intel or just a passing mention? (Skip pure administrative mentions)
   - Extract: what was said, who said it, when, in what channel.
   - Attribute to the analyst who posted (`logged_by: "slack:[username]"`).
6. **Log signals** via `a47-signal-logger`. Use `signal_type: relationship` for network intel, `news` for market colour, etc.
7. **Summarise**:

```
## Slack Harvest: [Entity]  ·  [Date]

Searched [N] channels. [M] relevant threads found. [K] signals logged.

### Signals Logged
[channel] — [date] — [summary]  (by @[user])
...
```

## Privacy note

Only harvest from channels the Slack MCP has access to. Do not attempt to access private DMs or channels not in the accessible workspace. Attribute all signal to the Slack author so the analyst knows who to follow up with.

