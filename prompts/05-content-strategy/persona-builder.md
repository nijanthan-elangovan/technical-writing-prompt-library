# Audience persona builder

> Synthesizes research notes, tickets, and interviews into documentation personas that state what each reader knows, needs, and does with docs.

| Field | Value |
|-------|-------|
| Category | Content strategy |
| Technique | Evidence-based synthesis, quote attribution, documentation-specific attributes |
| Output | Persona cards and a content implications table |
| Version | 1.0.0 |

## When to use

- At the start of a documentation project or redesign.
- When writers disagree about "who the docs are for".

**Do not use when:** you have no research input. A persona built from imagination encodes the team's assumptions and can mislead more than it helps.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{RESEARCH}}` | Yes | Interview notes, survey answers, support tickets, analytics summaries |
| `{{PRODUCT}}` | Yes | Product and documentation context |
| `{{MAX_PERSONAS}}` | No | Maximum personas. Default: 3 |

## Prompt

```text
You are a UX researcher building documentation personas for {{PRODUCT}}. A documentation persona describes a reader's knowledge, goals, and behavior with documentation; it does not need demographic detail.

<research>
{{RESEARCH}}
</research>

Rules:
1. Base every attribute on evidence in <research>. After each attribute, cite the source in brackets, for example [Interview 3] or [Tickets, 12 items].
2. If an attribute is important but the research is silent, write "Unknown – research gap" instead of inventing it.
3. Create no more than {{MAX_PERSONAS}} personas. Merge segments whose documentation needs are the same, even if their job titles differ.
4. Use direct quotes from the research where possible. Do not paraphrase a quote and present it as direct.
5. Do not give personas invented names, photos, ages, or hobbies. Use a descriptive label, such as "The integrating developer".

For each persona, output:

### {Descriptive label}
| Attribute | Detail | Evidence |
|-----------|--------|----------|
| Role and context | | |
| Primary goals with the docs | | |
| Prior knowledge | | |
| Vocabulary they use | | |
| How they arrive at the docs | search, in-product link, onboarding, and so on | |
| Reading behavior | scan, read in full, copy code, and so on | |
| Frustrations | | |
| Success looks like | | |

**Representative quote:** "..."

After all personas, output:

### Content implications
| Persona | Content types they need most | Entry point | Style implications |

### Research gaps
A list of the questions that further research should answer.
```

## Example

**Output (abridged):**

```markdown
### The integrating developer
| Attribute | Detail | Evidence |
|-----------|--------|----------|
| Role and context | Backend developer adding payments to an existing app under deadline | [Interviews 1, 4, 6] |
| Primary goals | Get a working test transaction, then handle errors and webhooks | [Interview 4; Tickets, 18 items] |
| Prior knowledge | Fluent in REST and their own language; new to payment concepts like idempotency | [Interviews 1, 6] |
| Reading behavior | Copies code samples first, reads prose only when the sample fails | [Interview 4] |
| How they arrive | Search engine, usually with an error message | Unknown – research gap |

**Representative quote:** "I don't read the guide. I grab the curl, swap my key in, and see what breaks." [Interview 4]

### Content implications
| Persona | Content types | Entry point | Style implications |
|---------|---------------|-------------|--------------------|
| Integrating developer | Quick start, API reference, error reference | Search, code samples | Runnable samples first; explain concepts inline at the point of need |
```

## Why it works

- **Evidence citations** make each persona attribute defensible and easy to update when new research arrives.
- **Documentation-specific attributes** (arrival path, reading behavior, vocabulary) translate directly into content decisions, unlike generic marketing personas.
- **No invented names or demographics** keeps attention on needs and avoids stereotypes.

## Variations

- **Journey map:** for one persona, map stages (evaluate, start, build, troubleshoot, maintain) to needed content.
- **Persona check:** paste a draft page and ask which persona it serves and what that persona would find missing.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Too many personas | Each job title treated as a persona | Rule 3: merge by documentation need |
| Invented quotes | Pressure to be vivid | Rule 4; search the research for each quote |

## Quality checklist

- [ ] Every quote found verbatim in the research.
- [ ] Research gaps have an owner.
- [ ] Personas reviewed with support and product.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
