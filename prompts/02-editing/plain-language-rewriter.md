# Plain-language rewriter

> Rewrites dense technical, legal, or policy text for a non-specialist reader at a target reading level, without losing obligations or facts.

| Field | Value |
|-------|-------|
| Category | Editing |
| Technique | Readability targets, meaning-preservation check, before/after pairs |
| Output | Rewritten text plus a meaning check |
| Version | 1.1.0 |

## When to use

- Content written by engineers, lawyers, or compliance teams must reach a general audience.
- You must meet a plain-language standard such as the US Plain Writing Act or ISO 24495-1.

**Do not use when:** the text is a legally binding contract. Plain-language versions of binding text need legal review, and should usually sit beside the original, not replace it.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{AUDIENCE}}` | Yes | Who reads it and what they need to do |
| `{{READING_LEVEL}}` | Yes | Target, for example "US grade 8" |
| `{{SOURCE}}` | Yes | The text to rewrite |
| `{{KEEP_TERMS}}` | No | Terms that must stay unchanged, with a definition if needed |

## Prompt

```text
Rewrite the text in <source> in plain language for {{AUDIENCE}}, at about a {{READING_LEVEL}} reading level. The reader should understand on the first read what the text means for them and what, if anything, they must do.

<source>
{{SOURCE}}
</source>

Terms to keep exactly (define on first use if a general reader would not know them):
{{KEEP_TERMS}}

Rules:
1. Preserve every fact, number, date, condition, obligation, and exception. Shorter is better only if nothing is lost.
2. Put the most important information for the reader first.
3. Use "you" for the reader and "we" for the organization.
4. Use the active voice. Name who does each action.
5. Keep sentences to 20 words on average and no more than 30.
6. Replace jargon with everyday words. When a technical term is unavoidable, define it in plain words the first time.
7. Turn lists of conditions or steps into bulleted or numbered lists.
8. Use "must" for obligations and "can" for permissions. Do not use "shall".
9. Keep headings short and phrase them as questions or plain statements when that helps scanning.

Output three parts:

### Rewritten text
{The plain-language version.}

### Meaning check
A table that maps each fact, obligation, or condition in the source to where it appears in the rewrite:
| Source item | Where in rewrite | Changed? |
If any item could not be preserved without ambiguity, mark it "NEEDS REVIEW" and explain.

### Notes
- Approximate reading level of the rewrite.
- Any term you defined.
- Any ambiguity in the source that you had to interpret.
```

## Example

**Input (abridged):**

```text
Notwithstanding the foregoing, the Licensee shall, within thirty (30) days of the termination of this Agreement for any reason, cease all use of the Software and destroy all copies thereof in its possession or control, and shall certify such destruction in writing upon request of the Licensor.
```

**Output (abridged):**

```markdown
### Rewritten text
**When your license ends, for any reason:**
- You must stop using the software within 30 days.
- You must delete or destroy every copy you have or control within those 30 days.
- If we ask, you must confirm in writing that you destroyed all copies.

### Meaning check
| Source item | Where in rewrite | Changed? |
|-------------|------------------|----------|
| 30 days from termination | Bullets 1 and 2 | No |
| Termination for any reason | Heading | No |
| Cease all use | Bullet 1 | No |
| Destroy all copies in possession or control | Bullet 2 | "Delete" added for digital copies |
| Certify in writing on request | Bullet 3 | No |
| "Notwithstanding the foregoing" | Not included | NEEDS REVIEW: this clause overrides earlier sections; legal should confirm the reader needs to know this |
```

## Why it works

- **The meaning check** turns "trust me, it's the same" into something verifiable line by line. It is the most important part of the prompt.
- **Numeric sentence-length targets** are measurable, unlike "keep it simple".
- **"Must" and "can"** follow plain-language standards and remove the ambiguity of "shall".

## Variations

- **Side-by-side:** output a two-column table of original and plain version for each paragraph, for legal review.
- **Summary box:** add a three-bullet "What this means for you" box at the top.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Exceptions dropped | Shortening pressure | Rule 1 and the meaning check; reject any rewrite with a missing row |
| Tone becomes patronizing | Reading level set too low | Raise the target level; add "Do not oversimplify" |
| Reading level not met | Long technical terms | Accept slightly higher levels when terms are required |

## Quality checklist

- [ ] Every row of the meaning check is "No" or explained.
- [ ] A subject-matter or legal owner approved NEEDS REVIEW items.
- [ ] A readability tool confirms the target level.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added the meaning check table |
| 1.0.0 | Initial version |
