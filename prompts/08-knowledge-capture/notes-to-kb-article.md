# Meeting notes to knowledge base article

> Transforms raw meeting notes, a transcript, or a chat thread into a structured knowledge base article, separating confirmed facts from opinions and open questions.

| Field | Value |
|-------|-------|
| Category | Knowledge capture |
| Technique | Transformation, fact/opinion separation, gap flagging |
| Output | Draft KB article plus a source-traceability appendix |
| Version | 1.1.0 |

## When to use

- After an SME interview or a decision meeting whose outcome must be documented.
- To turn a long support chat thread into reusable internal knowledge.

**Do not use when:** the notes contain personal or confidential information that should not be stored in the knowledge base. Redact first.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{NOTES}}` | Yes | Raw notes, transcript, or thread |
| `{{ARTICLE_TYPE}}` | Yes | "How-to", "Explanation", "Decision record", or "FAQ" |
| `{{AUDIENCE}}` | Yes | Who will read the article |
| `{{KB_TEMPLATE}}` | No | Your knowledge base's required sections, if any |

## Prompt

```text
You are a knowledge manager turning raw notes into a knowledge base article for {{AUDIENCE}}. Article type: {{ARTICLE_TYPE}}.

<notes>
{{NOTES}}
</notes>

<kb_template>
{{KB_TEMPLATE}}
</kb_template>

Step 1 – Sort the content (do not output this step). Classify each statement in <notes> as:
- FACT: stated as true by someone with authority, and not disputed in the notes.
- DECISION: something the group agreed to do or adopt.
- OPINION: a view, preference, or speculation.
- OPEN: a question, disagreement, or item marked for follow-up.
- NOISE: small talk, logistics, repetition.

Step 2 – Write the article.
1. Use FACT and DECISION items as the body. Do not present OPINION items as facts. Include an opinion only if it explains a decision, and attribute it to a role ("The security team preferred...").
2. Remove NOISE entirely.
3. Remove personal names unless the audience needs a contact; use roles or team names instead.
4. Restructure by topic. Do not follow the order of the conversation.
5. Follow <kb_template> if one is supplied. Otherwise use the default structure for {{ARTICLE_TYPE}}:
   - How-to: Summary, Before you begin, Steps, Troubleshooting
   - Explanation: Summary, Background, How it works, Related information
   - Decision record: Context, Decision, Alternatives considered, Consequences, Status
   - FAQ: question headings with short answers
6. Begin with a summary of no more than three sentences that would be useful on its own.

Output:

# {Title}
{Article}

---
## Open questions
Every OPEN item, written as a clear question, with the role that should answer it if the notes say so.

## Source traceability
| Article section | Supporting quote from notes |
One row per major claim, so a reviewer can confirm nothing was invented.
```

## Example

**Input (abridged):**

```text
standup notes 12/2 – Priya: ok so we're going with Postgres for the audit log, Mongo was too slow on range queries in the spike. Dev: I still think Mongo would be fine w/ better indexes tbh. Priya: noted but decision made. retention 400 days bc of compliance. Sam: who owns the migration? – nobody yet. also lunch is pizza
```

**Output (abridged):**

```markdown
# Decision record: Database for the audit log

## Context
The audit log needs fast range queries over time and must retain records for 400 days to meet compliance requirements.

## Decision
Store the audit log in PostgreSQL.

## Alternatives considered
- **MongoDB:** Rejected because it performed poorly on range queries during the evaluation spike. One engineer suggested that better indexing might close the gap; this was not tested.

## Consequences
- Retention is set to 400 days.

## Status
Accepted.

---
## Open questions
- Who owns the migration to PostgreSQL? (Owner not assigned.)

## Source traceability
| Article section | Supporting quote |
|-----------------|------------------|
| Decision | "we're going with Postgres for the audit log" |
| Alternatives | "Mongo was too slow on range queries in the spike" |
| Consequences | "retention 400 days bc of compliance" |
```

## Why it works

- **Explicit classification** keeps speculation out of the body of the article, which is the main risk when documenting conversations.
- **Restructuring by topic** produces an article people can use later, not a transcript.
- **Source traceability** makes review fast and protects against invented details.

## Variations

- **Weekly digest:** process several meetings and output a combined list of decisions and open questions.
- **Slack thread:** add "Treat emoji reactions as agreement only if the notes state that."

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Opinions presented as facts | Confident phrasing in notes | Step 1 classification; check traceability for each fact |
| Decision assumed when the group did not agree | Ambiguous notes | Treat unclear outcomes as OPEN |
| Personal names retained | Notes heavy with names | Rule 3; search output for names before publishing |

## Quality checklist

- [ ] Every claim has a traceability row.
- [ ] Open questions assigned to owners.
- [ ] Personal and confidential information removed.
- [ ] A meeting participant reviewed the article.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added the Decision record type |
| 1.0.0 | Initial version |
