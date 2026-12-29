# Documentation gap analysis

> Compares what users ask about with what the documentation covers, and produces a prioritized list of missing or weak content.

| Field | Value |
|-------|-------|
| Category | Content strategy |
| Technique | Comparative analysis, clustering, impact–effort prioritization |
| Output | Gap table and a prioritized backlog |
| Version | 1.0.0 |

## When to use

- Planning a quarter's documentation work.
- Support volume is high on topics that "should be documented".

**Do not use when:** you have no demand signal (support tickets, search queries, forum posts). Without demand data, gaps are opinions.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{DEMAND_DATA}}` | Yes | Support ticket subjects, search queries with no results, community questions |
| `{{DOC_INVENTORY}}` | Yes | List of existing pages with titles and one-line summaries |
| `{{PRODUCT_CONTEXT}}` | No | Upcoming releases or priorities that affect importance |

## Prompt

```text
You are a content strategist planning documentation work. Find where user demand is not met by existing content.

<demand_data>
{{DEMAND_DATA}}
</demand_data>

<doc_inventory>
{{DOC_INVENTORY}}
</doc_inventory>

<product_context>
{{PRODUCT_CONTEXT}}
</product_context>

Step 1 – Cluster demand. Group the items in <demand_data> into topics. Name each topic as a user need ("Rotate API keys without downtime"). Count the items in each topic.

Step 2 – Match coverage. For each topic, find the pages in <doc_inventory> that address it. Rate coverage:
- MISSING: no page addresses the need.
- PARTIAL: a page mentions it but does not let the user complete the task.
- FINDABILITY: a page fully covers it, but demand suggests users cannot find it (for example, failed searches use different words from the page title).
- COVERED: no action needed.

Step 3 – Prioritize. For each topic that is not COVERED, estimate:
- Impact (1–3): based on demand volume and any priority in <product_context>.
- Effort (1–3): 1 = retitle or add a section, 2 = new page, 3 = new multi-page guide or needs SME research.
Priority score = Impact × (4 − Effort). Higher is more urgent.

Output:

### Gap table
| Topic (user need) | Demand count | Coverage | Matching pages | Impact | Effort | Priority |

Sort by priority, highest first.

### Recommended backlog
For the top five gaps, write a backlog item:
- **Title:** proposed page or change
- **Content type:** concept, task, reference, or troubleshooting
- **Acceptance criteria:** two or three checkable statements
- **Evidence:** demand examples quoted from the input

### Quick wins
List FINDABILITY gaps separately, with the specific retitle, synonym, or cross-link that would fix them.

### Assumptions
State any assumption you made about how to read the demand data.
```

## Example

**Input (abridged):**

```text
Demand: "how to rotate api key" x14, "key expired" x9, "webhook retries" x6, "export csv" x11
Inventory: "Managing credentials" – create and delete API keys; "Reports" – view and export reports as PDF or CSV; "Webhooks" – setup and event types
```

**Output (abridged):**

```markdown
### Gap table
| Topic | Demand | Coverage | Matching pages | Impact | Effort | Priority |
|-------|--------|----------|----------------|--------|--------|----------|
| Rotate API keys and handle expiry | 23 | PARTIAL | Managing credentials | 3 | 2 | 6 |
| Export data to CSV | 11 | FINDABILITY | Reports | 2 | 1 | 6 |
| Understand webhook retry behavior | 6 | MISSING | — | 1 | 2 | 2 |

### Quick wins
- Rename "Reports" section heading to "View and export reports (PDF, CSV)" and add "export csv" as a search synonym.
```

## Why it works

- **Naming clusters as user needs** keeps the backlog focused on outcomes rather than features.
- **The FINDABILITY category** separates "write new content" from "fix existing content", which are very different costs.
- **A transparent scoring formula** lets the team argue with the inputs instead of with the result.

## Variations

- **Release readiness:** replace demand data with a feature spec and find what the docs will need on launch day.
- **Competitor gaps:** add a competitor's doc inventory and find topics they cover that you do not.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Clusters too broad ("API issues") | Small input set | Require clusters to be phrased as a single task |
| Coverage marked COVERED from title alone | Inventory summaries too thin | Supply summaries that describe what each page lets users do |

## Quality checklist

- [ ] Demand counts traceable to source data.
- [ ] Coverage ratings spot-checked by reading the pages.
- [ ] Backlog reviewed with support and product.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
