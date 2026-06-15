---
name: a47-network
description: >
  Find contacts, map relationship paths, and surface warm introduction routes to any
  tracked entity across all Atomic 47 domains. Draws on the cross-domain network layer
  and per-domain contact records. Use whenever the user says "who do we know at [entity]",
  "relationship path to [entity]", "warm intro to [entity]", "contacts at [entity]",
  "who can introduce us to [entity]", "network check for [entity]", "find a contact at",
  "PE firm overlaps for [entity]", or any request to identify relationship access
  to a target. Also trigger when building client briefs that need relationship access notes.
---

# a47-network

Surface direct contacts, warm introduction paths, and relationship overlaps for any target entity.

## Step-by-step

1. **Resolve facility root** — standard discovery. Network data lives in the cross-domain layer:
   `{facility_root}/cross-domain/network/contacts/` — individual contact YAML files
   `{facility_root}/cross-domain/network/relationships/` — relationship graph edges
   Also check `{facility_root}/domains/{domain}/network/` for domain-specific contacts.

2. **Identify the target entity** — resolve name or ID to a known entity record.

3. **Search for direct contacts**:
   - Scan contact YAMLs where `affiliated_entities[]` includes the target's name or ID.
   - A direct contact is someone Atomic 47 has a first-degree relationship with who is currently or formerly at the target.

4. **Search for warm introduction paths** (1-hop):
   - Find contacts at the target's **PE sponsor** (if PE-backed).
   - Find contacts at the target's **known advisors, lawyers, or accountants**.
   - Find contacts who are **board members or advisors** at the target.
   - Find **co-investors** — PE firms that co-invested with the target's sponsor on other deals.

5. **Search for domain-level overlaps**:
   - Are any entities in the same domain shortlisted or previously approached by the same acquirer?
   - Do any Atomic 47 contacts have a "referred by" chain that leads to the target?

6. **Present results**:

```
## Network: [Entity Name]

### Direct Contacts (First Degree)
[Name] — [Title] — [Relationship to A47] — [contact via]
...

### Warm Introduction Paths
Via [Intermediary Name] ([their relationship to A47]):
  → [Their connection to target]
  → Suggested approach: [email intro / call / event]

Via PE sponsor [Firm Name]:
  → We know [Contact] at [Firm] from [deal/context]
  → [Firm] is the sponsor of [target]

### No Direct Path — Cold Outreach Recommended
[If no warm path exists, suggest the best cold approach based on available info]
Suggested: [conference / LinkedIn / legal counsel intro / etc.]

### PE Firm Context
Sponsor: [Firm]  |  Hold period: [X] years  |  Expected exit: [window]
[Note on how that shapes relationship strategy]
```

7. **Log any new relationship intel** — if the user provides new contact information during this conversation, offer to log it via `a47-signal-logger` as a `relationship` signal type.

8. **Save relationship records** when new connections are identified:
   ```yaml
   # cross-domain/network/contacts/{contact-slug}.yaml
   contact_id: CON-001
   name: "Sarah Chen"
   title: "VP Business Development"
   affiliated_entities:
     - entity_id: TUL-C-004
       entity_name: Experic LLC
       relationship: current_employee
   relationship_to_a47: former_colleague
   introduced_by: null
   last_contacted: null
   notes: ""
   ```

## Cross-domain network advantage

The cross-domain network layer is one of the most powerful features. A contact met through an oil-and-gas deal (AimQC domain) may be the warm path into a pharma target (Tulevik domain). When searching, always check ALL domains' contact records, not just the active domain.

