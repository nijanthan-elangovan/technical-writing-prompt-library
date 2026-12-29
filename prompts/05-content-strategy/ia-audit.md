# Information architecture audit

> Evaluates a documentation site's structure against defined criteria and proposes a reorganized navigation with a rationale for each move.

| Field | Value |
|-------|-------|
| Category | Content strategy |
| Technique | Step-by-step analysis, rubric scoring, structured recommendations |
| Output | Scored audit, proposed navigation tree, migration table |
| Version | 1.1.0 |

## When to use

- Users report that they cannot find content that exists.
- The docs grew organically and the navigation mirrors the org chart or release history instead of user tasks.

**Do not use when:** you have no information about users. Structure decisions without user evidence are guesses; run [Persona builder](persona-builder.md) first.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{NAV_TREE}}` | Yes | Current navigation as an indented list, with page titles |
| `{{USER_TASKS}}` | Yes | The top tasks users come to the docs to complete |
| `{{AUDIENCES}}` | Yes | Audience segments |
| `{{EVIDENCE}}` | No | Search logs, page analytics, support tickets, or feedback |

## Prompt

```text
You are an information architect auditing a documentation site.

<current_navigation>
{{NAV_TREE}}
</current_navigation>

<top_user_tasks>
{{USER_TASKS}}
</top_user_tasks>

<audiences>
{{AUDIENCES}}
</audiences>

<evidence>
{{EVIDENCE}}
</evidence>

Work through these steps in order and show your work for each.

Step 1 – Task walk-through. For each top user task, trace the path a first-time reader would take through <current_navigation>. Record the number of clicks, any point where two or more sections seem equally plausible, and whether the task can be completed at all.

Step 2 – Score the current structure from 1 (poor) to 5 (excellent) on each criterion, with one sentence of evidence:
| Criterion | Score | Evidence |
- Task orientation: sections match what users want to do, not internal teams or features.
- Findability: top tasks are reachable within three clicks.
- Labeling: section names use users' vocabulary and are mutually exclusive.
- Depth and balance: no section is very deep or very crowded (more than about 10 children).
- Content-type separation: concepts, tasks, and reference are distinguishable.
- Audience paths: each audience has a clear starting point.

Step 3 – Problems. List the five most important problems, ordered by impact on the top user tasks. Cite evidence from Step 1, Step 2, or <evidence>.

Step 4 – Proposed navigation. Output a new navigation tree as an indented list. Keep every existing page; you may rename, move, merge, or split. Mark new section headings with (new). Limit top-level sections to seven or fewer.

Step 5 – Migration table:
| Current location | New location | Action (keep / move / rename / merge / split) | Reason |

Step 6 – Risks. List what could get worse with the new structure, such as broken links or search ranking changes, and how to mitigate each.

Base recommendations on evidence. When you rely on general IA principles rather than supplied evidence, say so.
```

## Example

**Input (abridged):**

```text
Current navigation:
- Platform Team
  - Auth Service
  - Billing Service
- Releases
  - v3 Features
  - v2 Features
- API
Top tasks: 1. Get an API key  2. Make a first API call  3. Set up billing alerts
```

**Output (abridged):**

```markdown
### Step 1 – Task walk-through
| Task | Path | Clicks | Ambiguity | Completable? |
|------|------|--------|-----------|--------------|
| Get an API key | Platform Team > Auth Service? or API? | 2–4 | High: two plausible sections | Yes, if reader guesses Auth Service |
| Set up billing alerts | Releases > v3 Features | 3 | High: feature lives under release, not task | Only if reader knows the version |

### Step 2 – Scores
| Criterion | Score | Evidence |
|-----------|-------|----------|
| Task orientation | 1 | Top level mirrors teams and releases |
| Labeling | 2 | "Platform Team" means nothing to external developers |

### Step 4 – Proposed navigation
- Get started (new)
  - Get an API key
  - Make your first API call (new)
- Guides (new)
  - Billing
    - Set up billing alerts
- API reference
- Release notes
```

## Why it works

- **The task walk-through** grounds the audit in real user goals before any opinion is formed.
- **A rubric with evidence** makes scores comparable over time, so you can re-audit after changes.
- **The migration table** turns a recommendation into a plan that someone can implement and review.

## Variations

- **Card-sort prep:** ask for a list of 30–50 cards (page topics) and draft category names for an open card sort.
- **Competitive benchmark:** add the navigation of two comparable products and a comparison step.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Pages silently dropped from the proposal | Long nav trees | "Keep every existing page"; compare page counts |
| Generic structure ("Getting started, Guides, Reference") regardless of tasks | Common pattern | Require each section to map to at least one top task |
| Scores without evidence | Model shortcut | Reject rows with empty evidence |

## Quality checklist

- [ ] Page count before and after matches.
- [ ] Tree-test the proposed structure with five or more users.
- [ ] Redirects planned for every moved URL.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added Risks step |
| 1.0.0 | Initial version |
