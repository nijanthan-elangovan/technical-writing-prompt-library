# Terminology consistency checker

> Scans one or more documents for inconsistent terms, such as synonyms for the same concept or mixed capitalization, and outputs machine-readable findings.

| Field | Value |
|-------|-------|
| Category | Editing |
| Technique | Extraction, clustering, JSON output |
| Output | JSON findings and a proposed glossary |
| Version | 1.1.0 |

## When to use

- Several writers contributed to a doc set and terms have drifted.
- You are building or updating a termbase or glossary.
- Before translation, where every synonym multiplies cost.

**Do not use when:** you already have an enforced termbase and linter. Add rules to the linter instead.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{DOCUMENTS}}` | Yes | One or more documents, each wrapped in `<doc id="...">` tags |
| `{{GLOSSARY}}` | No | Existing approved terms, if any |
| `{{DOMAIN}}` | Yes | Product or subject area, to help judge whether two terms mean the same thing |

## Prompt

```text
You are a terminologist reviewing documentation for {{DOMAIN}}. Find places where the same concept is named in different ways, or where the same term is written inconsistently.

<documents>
{{DOCUMENTS}}
</documents>

<approved_glossary>
{{GLOSSARY}}
</approved_glossary>

Look for:
1. Synonyms: different words for the same concept ("workspace", "project", "space").
2. Form variants: capitalization, hyphenation, spacing, or abbreviation differences ("sign-in", "signin", "Sign In", "log-in").
3. Glossary violations: a term used where <approved_glossary> requires another.
4. Ambiguous terms: one word used for two different concepts.

Rules:
- Only report a synonym cluster when you are confident the terms refer to the same concept in context. If you are not sure, set "confidence" to "low" and explain.
- Count every occurrence and give its document ID.
- Recommend the term that the approved glossary requires. If there is no glossary entry, recommend the most frequent form, unless a less frequent form is clearer or matches the UI; explain your choice.
- Do not report differences inside code blocks, quoted UI strings, or URLs.

Output valid JSON only, with no text before or after it, matching this schema:

{
  "findings": [
    {
      "id": "T1",
      "type": "synonym | form_variant | glossary_violation | ambiguous",
      "concept": "short description of the concept",
      "variants": [
        { "term": "string", "count": 0, "doc_ids": ["string"], "example": "short quote" }
      ],
      "recommended_term": "string",
      "rationale": "string",
      "confidence": "high | medium | low"
    }
  ],
  "proposed_glossary_additions": [
    { "term": "string", "definition": "string", "do_not_use": ["string"] }
  ],
  "summary": { "total_findings": 0, "high_confidence": 0 }
}
```

## Example

**Input (abridged):**

```text
<doc id="setup">Create a workspace. Invite members to your Workspace.</doc>
<doc id="billing">Each project is billed separately. Sign-in as an owner.</doc>
<doc id="admin">Owners can delete a space. Users must sign in with SSO.</doc>
```

**Output (abridged):**

```json
{
  "findings": [
    {
      "id": "T1",
      "type": "synonym",
      "concept": "Top-level container that members are invited to",
      "variants": [
        { "term": "workspace", "count": 2, "doc_ids": ["setup"], "example": "Create a workspace." },
        { "term": "project", "count": 1, "doc_ids": ["billing"], "example": "Each project is billed separately." },
        { "term": "space", "count": 1, "doc_ids": ["admin"], "example": "Owners can delete a space." }
      ],
      "recommended_term": "workspace",
      "rationale": "Most frequent; confirm 'project' is not a separate billing entity.",
      "confidence": "medium"
    },
    {
      "id": "T2",
      "type": "form_variant",
      "concept": "Authenticating to the product (verb)",
      "variants": [
        { "term": "Sign-in", "count": 1, "doc_ids": ["billing"], "example": "Sign-in as an owner." },
        { "term": "sign in", "count": 1, "doc_ids": ["admin"], "example": "must sign in with SSO" }
      ],
      "recommended_term": "sign in",
      "rationale": "Verb form is two words; 'sign-in' is the noun or adjective form.",
      "confidence": "high"
    }
  ],
  "proposed_glossary_additions": [
    { "term": "workspace", "definition": "The top-level container for members, content, and billing.", "do_not_use": ["space", "project"] }
  ],
  "summary": { "total_findings": 2, "high_confidence": 1 }
}
```

## Why it works

- **JSON output** lets you load findings into a spreadsheet, a termbase import, or a script that applies replacements.
- **Confidence levels** stop the model from merging concepts that only look similar, such as "project" as a billing unit.
- **Noun/verb awareness** (sign in vs sign-in) catches a classic consistency error that simple search tools miss.

## Variations

- **Linter export:** add "Also output Vale `substitution` rules in YAML for each high-confidence finding."
- **Translation prep:** add a `"translator_note"` field to each glossary addition.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Invalid JSON | Commentary added before or after | Keep "Output valid JSON only"; validate with a parser |
| Counts are approximate on long inputs | Model counting limits | Verify counts with search; use the model for clustering, not exact counts |
| Distinct concepts merged | Similar vocabulary | Review all medium and low confidence findings with an SME |

## Quality checklist

- [ ] JSON validates.
- [ ] Counts spot-checked with search.
- [ ] Recommended terms match UI strings.
- [ ] Glossary additions approved by the content owner.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added confidence and ambiguous-term detection |
| 1.0.0 | Initial version |
