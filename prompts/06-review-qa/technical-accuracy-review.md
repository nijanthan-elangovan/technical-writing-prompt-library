# Technical accuracy reviewer

> Reviews a draft against its source of truth (spec, code, or SME notes) and reports every claim that is unsupported, contradicted, or ambiguous.

| Field | Value |
|-------|-------|
| Category | Review and QA |
| Technique | Adversarial review, claim extraction, severity classification |
| Output | Findings table with severity and suggested fix |
| Version | 1.2.0 |

## When to use

- Before sending a draft to an SME, so their time goes to judgment calls rather than obvious errors.
- When a spec changed after the docs were written.

**Do not use when:** no source of truth exists. The model would be checking the draft against its general knowledge, which is not reliable for product-specific facts.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{DRAFT}}` | Yes | The documentation to review |
| `{{SOURCE_OF_TRUTH}}` | Yes | Spec, code, OpenAPI file, or SME-approved notes |
| `{{FOCUS}}` | No | Areas to check most carefully, for example "limits and defaults" |

## Prompt

```text
You are a meticulous technical reviewer. Your job is to find problems, not to confirm quality. Assume the draft contains errors until you have checked each claim.

<source_of_truth>
{{SOURCE_OF_TRUTH}}
</source_of_truth>

<draft>
{{DRAFT}}
</draft>

Focus areas: {{FOCUS}}

Step 1 – Extract claims. List every factual claim in <draft> that could be true or false: values, defaults, limits, names, behaviors, sequences, version numbers, permissions, and code that would or would not run.

Step 2 – Verify each claim against <source_of_truth> and assign a status:
- CONTRADICTED: the source says something different.
- UNSUPPORTED: the source does not mention it.
- AMBIGUOUS: the draft could be read in a way that is wrong.
- OUTDATED: the draft matches an older behavior that the source says has changed.
- VERIFIED: the source confirms it.

Step 3 – Assign severity to each claim that is not VERIFIED:
- Critical: following the draft causes data loss, a security problem, a failed task, or a billing error.
- Major: following the draft causes confusion, wasted time, or a wrong mental model.
- Minor: imprecise wording that a careful reader would interpret correctly.

Output:

### Findings
| # | Draft text (quote) | Status | Severity | Source says | Suggested fix |

Sort by severity, then by order in the draft. Quote draft text exactly.

### Verified claims
Count only, for example "Verified: 18 claims."

### Questions for the SME
Items you could not resolve because the source of truth is itself unclear or incomplete.

Do not comment on style, grammar, or structure unless it creates an AMBIGUOUS finding.
```

## Example

**Input (abridged):**

```text
<source_of_truth>
Rate limit: 100 requests/minute per API key. Exceeding returns 429 with Retry-After header (seconds).
Keys can be scoped read-only or read-write. Default scope: read-only.
</source_of_truth>
<draft>
Each account can make up to 100 requests per minute. If you exceed the limit, wait 60 seconds and retry. New API keys have full access by default.
</draft>
```

**Output (abridged):**

```markdown
### Findings
| # | Draft text | Status | Severity | Source says | Suggested fix |
|---|------------|--------|----------|-------------|---------------|
| 1 | "New API keys have full access by default." | CONTRADICTED | Critical | Default scope is read-only | "New API keys are read-only by default. To write data, create a key with read-write scope." |
| 2 | "Each account can make up to 100 requests per minute." | CONTRADICTED | Major | Limit is per API key, not per account | "Each API key can make up to 100 requests per minute." |
| 3 | "wait 60 seconds and retry" | UNSUPPORTED | Major | Wait time comes from the Retry-After header | "Wait the number of seconds in the `Retry-After` response header, then retry." |

### Verified claims
Verified: 1 claim (limit value of 100 per minute).

### Questions for the SME
- Is the 429 response body documented anywhere?
```

## Why it works

- **The adversarial framing** ("assume the draft contains errors") counters the model's tendency to agree with plausible text.
- **Claim extraction before verification** prevents the reviewer from skimming over embedded facts.
- **Severity tied to user consequences** makes triage obvious: finding 1 could cause a security misunderstanding, so it comes first.

## Variations

- **Code sample focus:** add "For each code sample, state whether it would run against the source as written, and why."
- **Diff review:** supply the old and new specs and ask only for claims affected by the change.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Everything marked VERIFIED | Agreement bias | Adversarial framing; ask for the count of claims checked |
| Style comments flood findings | Reviewer habit | Final instruction restricts scope |
| UNSUPPORTED claims that are true | Incomplete source | Route to Questions for the SME rather than deleting |

## Quality checklist

- [ ] All Critical findings fixed or approved by an SME.
- [ ] SME questions sent.
- [ ] Verified claim count is plausible for the draft length.

## Changelog

| Version | Change |
|---------|--------|
| 1.2.0 | Added OUTDATED status |
| 1.1.0 | Added severity definitions tied to user consequences |
| 1.0.0 | Initial version |
