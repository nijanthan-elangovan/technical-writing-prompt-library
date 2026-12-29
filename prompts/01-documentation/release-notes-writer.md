# Release notes writer

> Converts a raw list of tickets, pull request titles, or a changelog into customer-facing release notes grouped by impact.

| Field | Value |
|-------|-------|
| Category | Documentation |
| Technique | Classification, audience segmentation, benefit-first rewriting |
| Output | Markdown release notes |
| Version | 1.1.0 |

## When to use

- You have engineering-facing change data and need notes that customers will read.
- You publish notes for more than one audience, such as end users and administrators.

**Do not use when:** you need a developer changelog that lists every commit. Use [Changelog from commits](../03-developer-docs/changelog-from-commits.md).

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{PRODUCT_NAME}}` | Yes | Product name |
| `{{VERSION}}` | Yes | Version number or release name |
| `{{RELEASE_DATE}}` | Yes | Date in ISO format |
| `{{AUDIENCE}}` | Yes | Primary readers, for example "office managers using the scheduling app" |
| `{{CHANGES}}` | Yes | Raw list of tickets, PR titles, or notes |
| `{{TONE}}` | No | For example "friendly and plain". Default: "clear and neutral" |

## Prompt

```text
You write release notes for {{PRODUCT_NAME}}. The readers are {{AUDIENCE}}. They want to know, in under two minutes, what changed for them and whether they need to do anything.

<changes>
{{CHANGES}}
</changes>

Step 1 – Classify. Sort each item in <changes> into exactly one category:
- ACTION REQUIRED: the reader must do something (breaking change, deprecation with a deadline, required migration).
- NEW: a capability the reader did not have before.
- IMPROVED: an existing capability that is faster, easier, or more capable.
- FIXED: a defect the reader could have noticed.
- INTERNAL: refactoring, tests, CI, dependency bumps, or anything the reader cannot notice. Exclude these from the notes.

Step 2 – Rewrite. For each item that is not INTERNAL:
1. Lead with the benefit or the effect on the reader, not the implementation. Write "You can now export reports to PDF" instead of "Added PDF renderer".
2. Use one or two sentences. Use the second person and the present tense.
3. For FIXED items, describe the symptom the reader saw: "Fixed an issue where saved filters disappeared after you signed out."
4. For ACTION REQUIRED items, state what to do, by when, and what happens if the reader does nothing.
5. Remove ticket numbers, internal code names, and engineer names.
6. If an item is too vague to rewrite accurately, keep it and add [CHECK: <question for the engineer>].

Tone: {{TONE}}

Output this structure in Markdown. Omit any category that has no items, except that ACTION REQUIRED must always appear first when it has items.

# {{PRODUCT_NAME}} {{VERSION}}
*Released {{RELEASE_DATE}}*

{Two-sentence summary of the most important change in this release.}

## ⚠️ Action required
## New
## Improved
## Fixed

After the notes, add a horizontal rule and a section titled "Excluded as internal" that lists the excluded items in their original wording, so a reviewer can confirm nothing customer-facing was dropped.
```

## Example

**Input (abridged):**

```text
- PROJ-2211 add pdf export to reports (uses new render svc)
- PROJ-2240 bump lodash 4.17.20 -> 4.17.21
- PROJ-2198 fix: saved filters lost on logout
- PROJ-2255 legacy v1 calendar sync API removed on 2027-03-01, migrate to v2
- PROJ-2260 perf: dashboard query caching
```

**Output (abridged):**

```markdown
# Scheduler 4.8
*Released 2027-01-15*

You can now export any report to PDF. If you use calendar sync through the v1 API, migrate to v2 before 1 March 2027.

## ⚠️ Action required
- **Calendar sync v1 API retires on 1 March 2027.** Migrate your integration to the v2 API before that date. After 1 March, v1 requests fail and calendars stop syncing.

## New
- **Export reports to PDF.** Select **Export > PDF** on any report to download a print-ready copy.

## Improved
- **Faster dashboards.** Dashboards load faster, especially when you return to one you viewed recently.

## Fixed
- Fixed an issue where saved filters disappeared after you signed out.

---
### Excluded as internal
- PROJ-2240 bump lodash 4.17.20 -> 4.17.21
```

## Why it works

- **Classify, then rewrite.** Separating the steps stops the model from rewriting internal items into fake features.
- **The "Excluded as internal" list** is an audit trail. Reviewers can catch a misclassified customer-facing change in seconds.
- **Symptom-based fix descriptions** match how customers think about bugs; they never saw the cause.

## Variations

- **Admin notes:** add a category "ADMIN" for settings, permissions, and SSO changes, and produce a second section for administrators.
- **In-app "What's new" panel:** limit output to the top three items, 20 words each, no headings.
- **Email:** add a subject line under 50 characters and a single call to action.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Performance items overclaim ("10x faster") | Model adds a number for impact | Add rule: "Do not state numbers that are not in <changes>." |
| Security fixes reveal too much detail | Fix described literally | Add rule: "For security fixes write only 'Security improvements' unless told otherwise." |
| Dependency bump that fixes a user-visible bug is excluded | Classified by wording | Review the Excluded list every time |

## Quality checklist

- [ ] Every ACTION REQUIRED item has a date and a consequence.
- [ ] No ticket IDs, code names, or engineer names remain.
- [ ] The Excluded list contains nothing customers would notice.
- [ ] Product names and UI labels match the shipped UI exactly.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added the Excluded as internal audit section |
| 1.0.0 | Initial version |
