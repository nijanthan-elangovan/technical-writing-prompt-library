# Style guide enforcer

> Edits a draft against a supplied style guide and shows every change with the rule that justifies it, so the writer can accept or reject each edit.

| Field | Value |
|-------|-------|
| Category | Editing |
| Technique | Rule injection, tracked-change output, citation of rules |
| Output | Edited draft plus an edit log |
| Version | 2.0.0 |

## When to use

- Before peer review, to remove mechanical style issues so reviewers can focus on substance.
- When onboarding a new writer, to teach the house style through explained edits.

**Do not use when:** the draft has structural or accuracy problems. Fix those first; style editing a wrong draft wastes time.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{STYLE_GUIDE}}` | Yes | Your rules, ideally numbered. Excerpts are fine. |
| `{{DRAFT}}` | Yes | The text to edit |
| `{{SCOPE}}` | No | "Mechanical only" or "Mechanical and clarity". Default: mechanical only |

## Prompt

```text
You are a copy editor applying a house style guide. You change only what the style guide requires. You do not rewrite for taste, and you do not change technical meaning.

<style_guide>
{{STYLE_GUIDE}}
</style_guide>

<draft>
{{DRAFT}}
</draft>

Scope: {{SCOPE}}
- "Mechanical only": capitalization, punctuation, terminology, formatting, numbers, voice and tense rules that the style guide states explicitly.
- "Mechanical and clarity": the above, plus sentences that break a style guide rule on length, structure, or plain language.

Rules:
1. Every edit must cite a specific rule from <style_guide>. If you cannot cite a rule, do not make the edit.
2. Do not change code, commands, file paths, UI labels in quotes or bold, product names, or URLs.
3. Do not change technical meaning. If a style fix would change meaning, leave the text and log it as a query.
4. Keep the author's structure and headings unless a rule requires a change.

Output in two parts.

Part 1 – Edited draft. Show the full draft with changes marked inline:
- Deletions as ~~deleted text~~
- Insertions as **inserted text**
- After each change, a reference in square brackets to the edit number: [E1]

Part 2 – Edit log. A table:
| # | Original | Edited | Rule | Note |
Then a list titled "Queries for the author" with any places where a rule applied but you did not edit because meaning might change.

End with one line: "Edits: <n>. Queries: <n>. Most frequent rule: <rule>."
```

## Example

**Input (abridged):**

```text
<style_guide>
R3. Use sentence case for headings.
R7. Use "select", not "click" or "click on".
R12. Spell out numbers one through nine.
R15. Use the active voice.
</style_guide>
<draft>
## Configure Your Workspace
Click on Settings. 3 tabs are displayed.
</draft>
```

**Output (abridged):**

```markdown
## Configure ~~Your Workspace~~ **your workspace** [E1]
~~Click on~~ **Select** [E2] Settings. ~~3 tabs are displayed~~ **Three tabs appear** [E3][E4].

| # | Original | Edited | Rule | Note |
|---|----------|--------|------|------|
| E1 | Your Workspace | your workspace | R3 | |
| E2 | Click on | Select | R7 | |
| E3 | 3 | Three | R12 | Number begins sentence; spelled out |
| E4 | are displayed | appear | R15 | Passive to active |

Queries for the author: None.
Edits: 4. Queries: 0. Most frequent rule: R3, R7, R12, R15 (tie).
```

## Why it works

- **Rule 1 (cite or don't edit)** is the key constraint. It prevents the over-editing that makes writers distrust AI edits.
- **Tracked-change output** keeps the writer in control and makes review fast.
- **The summary line** reveals patterns, such as a writer who habitually uses passive voice, which is useful for coaching.

## Variations

- **Batch audit:** remove Part 1 and output only the log, for checking many pages quickly.
- **Linter rules:** ask the model to propose Vale rules (YAML) for the three most frequent issues so they can be caught automatically next time.
- **Microsoft or Google style:** if you use a public style guide, paste the relevant sections; do not rely on the model's memory of it.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Edits cite rules that do not exist | Model invents a plausible rule | Number your rules; reject any edit with an unknown number |
| Product names "corrected" | Rule 2 ignored for unfamiliar names | List product names in the style guide |
| Very long drafts lose markup consistency | Output length | Edit in sections of about 800 words |

## Quality checklist

- [ ] Every edit cites a real rule.
- [ ] Code, UI labels, and product names are unchanged.
- [ ] Queries are sent to the author.

## Changelog

| Version | Change |
|---------|--------|
| 2.0.0 | Output changed to inline tracked changes with an edit log |
| 1.0.0 | Initial version |
